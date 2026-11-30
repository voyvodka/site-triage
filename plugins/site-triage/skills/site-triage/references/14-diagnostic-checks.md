# Diagnostic checks — runnable, one verdict line each

*Loaded by `site-triage` SKILL for any Mode B audit, and whenever a Search Console reason class
needs to be traced to a cause. Read this before writing a gap report about a live site.*

> **Verified 2026-10-14 · review by 2026-12-13.** Every check below was executed against two live
> production sites on 2026-08-14 and each one either caught a real defect or cleared a suspected
> one — except the C2 Content Signals Policy sub-check, added on 2026-10-14 from Cloudflare's
> documentation and not yet run against a live site, and C11, added on 2026-10-24 and run on one
> live zone whose setting only exercised its OK and WARN lines (its FAIL line is unobserved). They are measurements, not lint rules. The
> Search Console labels and vendor behaviour they cite were re-read on 2026-10-14.
>
> **Changed 2026-11-30:** C2 and C5–C9 and the C11 preamble now tell a fetch that failed (curl
> exited non-zero: DNS, TLS, timeout, or a body cut off mid-transfer) apart from a site that
> answered, and report it as not checked. A live audit that day read a timed-out page as "no
> canonical" and a connection that never opened as "not 200". The new branches were run against
> local fixtures that day, not yet against a live site that times out. C3's domain-move mode,
> added the same day, was run against local fixtures (clean and broken moves) and one live
> domain move, where it cleared all four old variants and a path with a query string; its FAIL
> and WARN lines are observed on fixtures only.

## Why this file exists

Every defect found in the audit that produced this file had the same shape: **the rule was written
down in the repository, and nothing verified that it held.**

| Defect | What the repo claimed | What was missing |
|---|---|---|
| Legacy aliases resolved in two hops | A config comment saying "no 2-hop chain" | Measuring the chain on the live site |
| CDN injected its own `robots.txt` block, reversing the stated AI policy | `public/robots.txt` declared the opposite | A diff of live against repo |
| apex→www used a temporary redirect | Nothing — it was never stated | Auditing the redirect *code*, not just that it redirected |
| `/index.html` served a thin SSR-less shell | `index: false` was assumed to prevent it | Fetching `/index.html` and looking at what came back |
| `/projects/*.html` produced 301→404 chains | Nothing | Verifying the redirect *target* returns 200 |

A comment is an intention. A check is a fact. **When a comment claims live behaviour — "single
hop", "no duplicates", "returns 404" — the check that proves it belongs in the same change.**

## How to use these

> **The URLs in C5, C7 and C9 come out of fetched content, not from you.** Sitemap `<loc>` entries
> and `og:image` values are whatever the site returned. On a site you fully control that is fine.
> When auditing a site you do not — a client's, one with user-generated content, a compromised CMS —
> those values can point at `localhost`, a LAN address or a cloud metadata endpoint, and these checks
> will dutifully request them from your machine. Nothing is exfiltrated (the status code prints to
> your own terminal), but do not run them against an untrusted origin from inside a network where
> reachability itself is information. Skim the sitemap first; it takes ten seconds.

All read-only. Set `BASE` to the canonical origin, with no trailing slash:

```bash
BASE="https://example.com"
```

Run them in the order below when diagnosing "why is this page not indexed": C1 and C7 explain most
404 and redirect reasons, C3 and C4 explain most signal-consolidation problems. On a Cloudflare
zone, run C11 when Google reports 403s or stops crawling — it is the last check because it is the
only one that reads an account API instead of live HTTP.

Every check prints a verdict line: `OK`, or `FAIL` with the offending URL; C3 can also print
`WARN` and C11 `SKIP`. Nothing prints on success except the `OK` line — silence means the check
did not run.

One more verdict, `?`, means the check could not judge: curl got no complete response. curl exits
non-zero when the connection, TLS or DNS fails and when `--max-time` cuts a transfer off — even
after a `200` status line has arrived, which leaves a page with half a body. That is a fact about
the path between this machine and the site, not about the site, so it is never a `FAIL` and never
a pass. Rerun those URLs on their own before reporting; if they keep failing, report them as
unreachable from here, not as a defect. The exception is a redirect loop: curl gives up on it with
exit code 47 (too many redirects), and that is the site's defect — C3 reports it as `FAIL`.

---

## C1 — Redirect targets must return 200 (301→404 chain hunter)

**Explains:** Search Console "Not found (404)" *and* "Page with redirect" appearing together. The
highest-value check in this file — a redirect issued before the target's existence is verified
produces exactly this pair.

```bash
check_redirect_targets() {
  local base="$1"; shift
  local fail=0 redirects=0 p first final
  for p in "$@"; do
    first=$(curl -sI --max-time 15 -o /dev/null -w '%{http_code}' "$base$p")
    final=$(curl -sIL --max-time 20 -o /dev/null -w '%{http_code}' "$base$p")
    # This check judges redirects, not paths. A probe path that answers 404 directly was never
    # redirected and is the correct answer for a path that does not exist; failing it made C1
    # fire on every healthy site. curl prints 000 when it never got a response at all (DNS,
    # TLS, timeout) — that is "not checked", never a pass.
    if [ "$first" = "000" ] || [ "$final" = "000" ]; then
      echo "?    $p  no response (dns/tls/timeout) — not checked"
      fail=1
    elif [ "$first" -ge 300 ] && [ "$first" -lt 400 ]; then
      redirects=$((redirects + 1))
      if [ "$final" != "200" ]; then
        echo "FAIL $p  $first -> final $final (redirect leads to a non-200)"
        fail=1
      fi
    elif [ "$first" -ge 500 ]; then
      echo "FAIL $p  $first (server error on a probe path)"
      fail=1
    fi
  done
  [ "$fail" -eq 0 ] && echo "OK   $redirects redirect(s) in $# probes, each ends at 200"
  return $fail
}

# Probe the shapes a router is most likely to mishandle: extensions, dots, casing. Add every
# legacy alias and every source in `_redirects` or the framework's redirects map — those are the
# paths that redirect, and a redirect is what this check judges.
check_redirect_targets "$BASE" \
  /index.html /foo.html /foo.php /a.b.c /nonexistent-xyz
```

A direct `404` on a probe path passes: it was never redirected. Only a redirect whose chain ends
anywhere but `200` fails. The OK line says how many probes actually redirected — `0 redirect(s)`
means the check had nothing to judge, so add real redirect sources before calling it clean.

**Root cause to look for in code:** a normalization redirect issued *before* the lookup that
decides whether the destination exists. The fix is ordering — resolve first, redirect only to
something that resolves.

## C2 — Live `robots.txt` and `llms.txt` must match the repository (edge-injection hunter)

**Explains:** a stated crawler policy that is not the one being served. CDNs with "managed
robots.txt" features prepend their own block, and their block can invert what the repository
declares. On Cloudflare the feature is now **Bot Preference Sync** under AI bot policies (Search,
Agent, Training): when a policy is set to block, Cloudflare prepends a block between
`# BEGIN Cloudflare Managed content` and `# END Cloudflare Managed Content`, including a
`Content-signal: search=yes, ai-train=no, use=reference` line. A Free-plan zone with **no**
robots.txt of its own and the feature off is served Cloudflare's *Content Signals Policy* text
instead — a CDN answering for a file the repo never shipped, though not a policy inversion. The
same policy text also precedes every managed block: Cloudflare *"includes the Content Signals
Policy whenever Bot Preference Sync adds managed directives"* (verified 2026-10-14 —
[robots.txt setting](https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/)).

```bash
# Written with a temp file rather than `diff <(...)`, which is bash-only.
live=$(mktemp); curl -s --max-time 20 "$BASE/robots.txt" > "$live"; rc=$?
# A transfer cut off mid-file leaves a partial copy that diffs as an edge injection.
if [ "$rc" -ne 0 ] || [ ! -s "$live" ]; then
  echo "?    live robots.txt is empty or unreachable — not checked"
else
  if diff "$live" ./public/robots.txt; then
    echo "OK   robots.txt matches repo"
  else
    echo "FAIL live robots.txt differs from repo — edge injection or stale deploy"
  fi
  # Cloudflare's Content Signals Policy text precedes every managed block, so it is reported
  # only on its own: a Free zone with no robots.txt and Bot Preference Sync off.
  if grep -qi 'managed content' "$live"; then
    echo "FAIL a CDN is injecting a managed robots.txt block"
  elif grep -qi 'agree to abide by the' "$live" \
     && ! grep -qi 'agree to abide by the' ./public/robots.txt 2>/dev/null; then
    echo "FAIL live robots.txt carries a CDN content-signals policy text the repo does not ship"
  else
    echo "OK   no CDN-managed block in live robots.txt"
  fi
fi
rm -f "$live"
```

Search Console may flag `Content-signal` lines as *"Syntax not understood"*; Cloudflare documents
the warning and reports no effect on crawling. It is not the defect — the mismatch with the
repository is.

Adjust the repo path per framework (`public/`, `static/`, `assets/`). Run the same diff for
`llms.txt` and `security.txt`.

**Cannot be fixed in code.** Turn the managed feature off at the CDN dashboard (Cloudflare: Bot
Preference Sync), or accept its policy and align the repo to it — but never leave two conflicting
declarations live. After the change, the Search Console robots.txt report can request a recrawl of
the file (`16-search-console.md`).

## C3 — Host and scheme consolidation must be permanent

**Explains:** split authority, and "Page with redirect" that never consolidates. Google's indexing
pipeline uses a `301`/`308` as *"a signal that the redirect target should be canonical"*; for `302`/`307` it
*"doesn't use the redirect as a signal that the redirect target should be canonical"* (verified
2026-10-14 — [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)). Exactly one of the four host/scheme variants
may answer `200` — the canonical origin in `BASE`. The other three must redirect permanently and
land on it. Two variants both answering `200` is the defect itself, not two passes. Every hop in
the chain must be permanent, not only the first: a `301` to a `302` is still a temporary move. A
chain of five or more hops fails — Google asks for *"fewer than 5"* (C3 domain-move mode quotes
it) — and a loop, or a chain past the 10 hops Google's crawlers follow, fails as a redirect error.

```bash
# Prints "<status of each hop> | <final URL>", e.g. "301 200 | https://example.com/".
# --max-redirs 10 matches the hop limit Google's crawlers follow (C4).
redirect_chain() {
  local out rc
  out=$(curl -sIL --max-redirs 10 --max-time 20 -w 'FINAL %{url_effective}\n' "$1"); rc=$?
  if [ "$rc" -ne 0 ]; then echo "curl exit $rc"; return 1; fi
  printf '%s\n' "$out" | tr -d '\r' \
    | awk '/^HTTP\//{c = c $2 " "} /^FINAL /{f = $2} END {print c "| " f}'
}

# judge_redirect URL EXPECTED_FINAL [move] — one verdict line. Returns 2 when URL answers 200
# itself, so the caller can count serving variants, and 1 when it could not be checked.
judge_redirect() {
  local u="$1" want="$2" mode="$3" r codes final first last hops temp
  if ! r=$(redirect_chain "$u"); then
    # curl exit 47 is "too many redirects": a loop, or a chain Google would abandon too. That is
    # the site's defect (Search Console: Redirect error), not a network failure.
    if [ "$r" = "curl exit 47" ]; then echo "FAIL $u  redirect loop or more than 10 hops (curl exit 47)"; return 0; fi
    echo "?    $u  no response ($r) — not checked"; return 1
  fi
  codes=${r%%|*}; final=${r##*| }
  first=$(echo "$codes" | awk '{print $1}');  last=$(echo "$codes" | awk '{print $NF}')
  hops=$(echo "$codes" | awk '{print NF - 1}')
  temp=$(echo "$codes" | awk '{for (i = 1; i < NF; i++) if ($i != "301" && $i != "308") {print $i; exit}}')
  if [ "$hops" -eq 0 ] && [ "$first" = "200" ]; then
    if [ "$u" = "$want" ]; then echo "OK   $u -> 200 (canonical)"
    elif [ "$mode" = "move" ]; then echo "FAIL $u -> 200 (the old host still serves content; must 301/308 to $want)"
    else echo "FAIL $u -> 200 (serves content; must 301/308 to $want)"; fi
    return 2
  fi
  if [ -n "$temp" ]; then
    echo "FAIL $u -> ${codes}(a $temp hop is not permanent; every hop must be 301/308)"
  elif [ "$last" != "200" ]; then
    echo "FAIL $u -> ${codes}(the chain ends at $final with $last, not 200)"
  elif [ "$final" != "$want" ] && [ "$mode" = "move" ] && [ "$final" = "${want%%://*}://$(echo "$want" | cut -d/ -f3)/" ]; then
    echo "FAIL $u -> ${codes}lands on the home page $final, not $want (Google may treat it as a soft 404)"
  elif [ "$final" != "$want" ]; then
    echo "FAIL $u -> ${codes}(the chain ends at $final, not $want)"
  elif [ "$hops" -ge 5 ]; then
    echo "FAIL $u -> ${codes}-> $want ($hops hops; Google asks for fewer than 5)"
  elif [ "$mode" = "move" ] && [ "$hops" -gt 1 ]; then
    echo "WARN $u -> ${codes}-> $want ($hops hops; Google advises redirecting to the final URL directly)"
  else
    echo "OK   $u -> ${codes}-> $want"
  fi
}

host="${BASE#http*://}"; apex="${host#www.}"; canon="$BASE/"; n200=0; unk=0
for u in "http://$apex/" "https://$apex/" "http://www.$apex/" "https://www.$apex/"; do
  judge_redirect "$u" "$canon"; v=$?
  [ "$v" -eq 2 ] && n200=$((n200 + 1)); [ "$v" -eq 1 ] && unk=$((unk + 1))
done
if   [ "$n200" -gt 1 ]; then echo "FAIL $n200 variants answer 200 — host/scheme not consolidated"
elif [ "$n200" -eq 0 ] && [ "$unk" -gt 0 ]; then
  echo "?    no variant answered 200, but $unk could not be checked — rerun before judging"
elif [ "$n200" -eq 0 ]; then echo "FAIL no variant answers 200 — $canon itself is not serving"
fi
```

### C3, domain-move mode — the old domain must hand everything to the new one

**Explains:** a site that moved to a new domain and still shows the old one in results, or loses
pages in the move. Run the block above with `BASE` set to the **new** origin; never set `BASE` to
the old one — that check expects `BASE` to serve, so every correct redirect off the old domain
would read as a FAIL. Then run this block, which needs the functions above, with `OLD_BASE` set
to the origin the site moved from.

What Google asks of a domain move (verified 2026-11-30 —
[Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes),
last updated 2026-08-20): *"server side permanent redirects from the old URLs to the new URLs"*;
*"Don't redirect many old URLs to one irrelevant single URL destination, such as the home page of
the new site"*, which *"might be treated as a soft 404 error"*; and on chains, *"we advise
redirecting to the final destination directly"*. So all four variants of the old domain must
redirect, every hop permanent, and land on the new canonical origin; none may answer `200`; and
an old page must land on its own new page, not on the new home page. A chain of two to four hops
prints `WARN`, five or more `FAIL`: Google's limit for a chain is *"ideally no more than 3 and
fewer than 5"*. A loop, or a chain past the 10 hops Google's crawlers follow, is a `FAIL` in both
modes.

```bash
OLD_BASE="https://old.example"
old="${OLD_BASE#http*://}"; old_apex="${old#www.}"
for u in "http://$old_apex/" "https://$old_apex/" "http://www.$old_apex/" "https://www.$old_apex/"; do
  judge_redirect "$u" "$BASE/" move
done
# move_path OLD_PATH [NEW_PATH] — an old URL must land on its own new URL. NEW_PATH defaults to
# OLD_PATH, for a move that kept its paths. Take real paths from the old site's sitemap or Search
# Console, and include one with a query string.
move_path() { judge_redirect "$OLD_BASE$1" "$BASE${2:-$1}" move; }
move_path "/some-page?ref=1"
```

The old domain's own sitemap, if it is still served, should not be fed to C5: every URL in it
redirects by design. The Search Console side of a move — the Change of Address tool, how long to
keep the redirects, and how long results take to switch — is in `10-brand-serp.md`, "A site that
moved domains".

## C4 — No more than one hop, counting meta-refresh

**Explains:** crawl budget waste and "Page with redirect" on URLs that do eventually resolve —
and "Redirect error" when the chain grows too long or loops. Google's crawlers follow up to 10 redirect hops by default (verified 2026-10-25 — [HTTP status codes and Google's crawlers](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes), page last updated 2026-02-04); this
check fails at two because every hop past the first is waste, not because Google gives up.
`curl -L` does **not** count meta-refresh, so an HTTP hop followed by a meta-refresh reads as one
hop while actually being two. Framework-level `redirects` maps often emit exactly this shape.

```bash
hop_count() {
  local u="$1" hops final code
  code=$(curl -sIL --max-time 20 -o /dev/null -w '%{http_code}' "$u")
  # Without this, an unreachable host returns 0 redirects and reads as a clean single hop —
  # the same 000 trap C1 carries. A dead alias is exactly what this check exists to find.
  if [ "$code" = "000" ]; then
    echo "?    $u  no response (dns/tls/timeout) — not checked"
    return 1
  fi
  hops=$(curl -sIL --max-time 20 -o /dev/null -w '%{num_redirects}' "$u")
  final=$(curl -sIL --max-time 20 -o /dev/null -w '%{url_effective}' "$u")
  if curl -s --max-time 15 "$final" | grep -qi 'http-equiv="refresh"'; then
    hops=$((hops + 1))
    echo "FAIL $u -> $hops hops (last step is a meta-refresh: $final)"
  elif [ "$hops" -gt 1 ]; then
    echo "FAIL $u -> $hops hops"
  else
    echo "OK   $u -> $hops hop"
  fi
}

# Feed it every legacy alias and every entry in the framework's redirects map.
hop_count "$BASE/old-path"
```

**Fix:** move aliases from the framework's HTML-emitting redirect map to platform-level rules
(`_redirects`, edge redirect rules) so they resolve in a single HTTP hop.

**Not for the host/scheme variants.** C4 is for content aliases and redirect-map entries. The four
`http(s)://(www.)DOMAIN/` variants belong to C3, which checks where the chain ends and fails only a chain of five or more
hops (or a loop), not a second hop: `http://www.DOMAIN/` taking two hops (the HTTP → HTTPS redirect, then the www rule) is accepted on
any host, or collapsed to one by a www rule that matches both schemes (on Cloudflare:
`08-cloudflare-deploy.md`, www → apex). Do not feed
those URLs to `hop_count` and report a second verdict on them.

## C5 — Every sitemap URL must return 200

**Explains:** "Page with redirect" and "Not found (404)" on URLs the site itself submitted. A
sitemap listing a redirecting URL is the site contradicting its own canonical choice.

```bash
sitemap_all_200() {
  sm="$1"
  # A pipe into `while` runs the loop in a subshell, so counters go to a file.
  # Written this way rather than `done < <(...)`, which is bash-only.
  body=$(mktemp); curl -s --max-time 30 "$sm" > "$body"; rc=$?
  # A sitemap cut off mid-transfer still parses — into the URLs that arrived, judged as the whole.
  if [ "$rc" -ne 0 ]; then
    echo "?    $sm  no complete response (curl exit $rc) — not checked"; rm -f "$body"; return 1
  fi
  # An index lists child sitemaps, which answer 200 themselves — checking them as pages prints
  # a clean OK for a site whose real URLs were never read.
  if grep -qi '<sitemapindex' "$body"; then
    echo "?    $sm is a sitemap index — not checked; run this against each child:"
    grep -o '<loc>[^<]*</loc>' "$body" | sed -e 's|<loc>|       |' -e 's|</loc>||'
    rm -f "$body"; return 1
  fi
  tmp=$(mktemp); printf '0 0 0' > "$tmp"
  grep -o '<loc>[^<]*</loc>' "$body" | sed -e 's|<loc>||g' -e 's|</loc>||g' \
  | while read -r u; do
      read -r n bad unk < "$tmp"; n=$((n+1))
      code=$(curl -sI --max-time 15 -o /dev/null -w '%{http_code}' "$u"); rc=$?
      # 000 is curl's placeholder when no response arrived; counting it as "not 200" turned a
      # flaky connection into hundreds of sitemap defects.
      if [ "$rc" -ne 0 ] || [ "$code" = "000" ]; then
        echo "?    $u  no response (curl exit $rc) — not checked"; unk=$((unk+1))
      elif [ "$code" != "200" ]; then
        echo "FAIL $u -> $code (listed in sitemap, not 200)"; bad=$((bad+1))
      fi
      printf '%s %s %s' "$n" "$bad" "$unk" > "$tmp"
    done
  read -r n bad unk < "$tmp"; rm -f "$tmp" "$body"
  # Zero URLs is not a pass. The sitemap may have 404'd, timed out, or parsed to nothing —
  # printing OK here is how a missing sitemap gets reported as a healthy one.
  if [ "$n" -eq 0 ]; then
    echo "?    0 URLs read from $sm — sitemap missing, empty or unparseable"; return 1
  fi
  if [ "$unk" -gt 0 ]; then
    echo "?    $unk of $n URLs got no response — neither 200 nor FAIL; rerun them on their own"
  fi
  if [ "$bad" -eq 0 ] && [ "$unk" -eq 0 ]; then
    echo "OK   all $n sitemap URLs return 200"
  elif [ "$bad" -gt 0 ]; then
    echo "FAIL $bad of $n sitemap URLs are not 200"
  fi
}

# Resolve the real sitemap first — robots.txt names it, and it is often not /sitemap.xml.
curl -s "$BASE/robots.txt" | grep -i '^sitemap:'
sitemap_all_200 "$BASE/sitemap.xml"
```

Where a sitemap index is used, the function says so and lists the children; run it against each.
C6 and C9 below also read `$BASE/sitemap.xml` — on an index, point them at a child sitemap.

## C6 — Canonical must equal the URL that served it

**Explains:** "Alternate page with proper canonical tag", "Duplicate without user-selected
canonical" and "Duplicate, Google chose different canonical than user".
A trailing-slash mismatch between the served URL and its canonical is the usual cause.

```bash
canonical_matches() {
  local u c code rc body
  body=$(mktemp)
  for u in "$@"; do
    code=$(curl -s --max-time 15 -o "$body" -w '%{http_code}' "$u"); rc=$?
    # A page that never arrived has no canonical tag either; without this branch a timeout
    # reads as "no canonical". A timeout can also land after a 200 status line, with the <head>
    # half-read, which is why the exit status decides and not the code.
    if [ "$rc" -ne 0 ] || [ "$code" = "000" ]; then
      echo "?    $u  no complete response (curl exit $rc) — not checked"; continue
    fi
    if [ "$code" != "200" ]; then
      echo "FAIL $u -> $code (not 200, so its canonical is not what Google reads; C1/C5 trace it)"
      continue
    fi
    c=$(grep -oiE '<link[^>]*rel="canonical"[^>]*>' "$body" | head -1 \
      | grep -oE 'href="[^"]*"' | sed 's/href="//;s/"//')
    if   [ -z "$c" ];    then echo "FAIL $u -> no canonical"
    elif [ "$u" != "$c" ]; then echo "FAIL $u -> canonical=$c (differs)"
    else echo "OK   $u"
    fi
  done
  rm -f "$body"
}

n=0; sm=$(mktemp)
if ! curl -s --max-time 30 -o "$sm" "$BASE/sitemap.xml"; then
  echo "?    $BASE/sitemap.xml  no complete response — check did not run"
else
  for u in $(grep -o '<loc>[^<]*</loc>' "$sm" | sed -e 's|<loc>||g' -e 's|</loc>||g'); do
    canonical_matches "$u"; n=$((n+1))
  done
  [ "$n" -eq 0 ] && echo "?    0 URLs read from sitemap.xml — check did not run"
fi
rm -f "$sm"
```

## C7 — Shell leak: an SSR-less thin copy served at a real URL

**Explains:** duplicate content and soft-404 candidates. On an SSR site, `/index.html` may bypass
the render path entirely and serve the raw client shell — same `<title>` as the homepage, empty
body, frequently no canonical and `index,follow`.

```bash
shell_leak_check() {
  local base="$1" root idx root_code idx_code rc1 rc2 root_size idx_size
  root=$(mktemp); idx=$(mktemp)
  root_code=$(curl -s --max-time 20 -o "$root" -w '%{http_code}' "$base/"); rc1=$?
  idx_code=$(curl -s --max-time 20 -o "$idx" -w '%{http_code}' "$base/index.html"); rc2=$?
  root_size=$(wc -c < "$root" | tr -d ' '); idx_size=$(wc -c < "$idx" | tr -d ' ')
  # A dead origin makes every size 0 and every code 000, which reads as "no leak"; a body cut
  # off by the timeout is small, which reads as a leak.
  if [ "$rc1" -ne 0 ] || [ "$rc2" -ne 0 ]; then
    echo "?    $base  no complete response (curl exit $rc1/$rc2) — not checked"
    rm -f "$root" "$idx"; return 1
  fi
  if [ "$root_size" -eq 0 ]; then
    echo "?    $base/ answered $root_code with an empty body — nothing to compare against; not checked"
    rm -f "$root" "$idx"; return 1
  fi
  if [ "$idx_code" = "200" ] && [ "$idx_size" -lt $((root_size / 4)) ]; then
    echo "FAIL $base/index.html returns 200 at $idx_size bytes (root: $root_size) — SSR bypassed"
    grep -qi 'rel="canonical"' "$idx" || echo "     and: no canonical"
    grep -qi 'noindex'         "$idx" || echo "     and: indexable (no noindex)"
  else
    echo "OK   no shell leak at /index.html"
  fi
  rm -f "$root" "$idx"
}
shell_leak_check "$BASE"
```

**Root cause to look for in code:** a static-file middleware mounted ahead of the SSR handler.
Disabling directory-index resolution does not stop a direct request for the file itself.

## C8 — Declared headers must actually be served

**Explains:** security and caching headers that the site's config declares but never reach a
client — usually because the file is in the wrong directory, or a rule earlier in the chain wins.
Where the declarations live depends on the host (`SKILL.md`, Hosts): `_headers` on Cloudflare or
Netlify, `[[headers]]` in `netlify.toml`, `headers` in `vercel.json`, `vercel.toml` or `vercel.ts`, middleware or
the framework config elsewhere. GitHub Pages documents no way to set response headers, so report
headers there as not configurable rather than missing (verified 2026-11-25 —
[Vercel project configuration](https://vercel.com/docs/project-configuration), whose static formats share the same properties,
[Netlify custom headers](https://docs.netlify.com/manage/routing/headers/), and the
[GitHub Pages docs](https://docs.github.com/en/pages), which have no headers article).

```bash
assert_header() {
  local url="$1" name="$2" expect="$3" hdrs got rc
  hdrs=$(curl -sI --max-time 15 "$url"); rc=$?
  # No response has no headers at all; that is not "header absent".
  if [ "$rc" -ne 0 ] || [ -z "$hdrs" ]; then
    echo "?    $url  no response (curl exit $rc) — $name not checked"; return 1
  fi
  got=$(printf '%s\n' "$hdrs" | grep -i "^$name:" | head -1)
  case "$got" in
    *"$expect"*) echo "OK   $name @ $url" ;;
    "")          echo "FAIL $name header absent @ $url" ;;
    *)           echo "FAIL $name is not '$expect': $got" ;;
  esac
}
# One line per header the site's config declares — copy the name and value from that config.
# The second line is an example for a config that declares a sitemap Link header, as this
# skill's scaffold does (`06-agent-ready.md`); leave it out when the site declares none, or it
# fails on a header nobody promised.
assert_header "$BASE/" "strict-transport-security" "max-age="
# assert_header "$BASE/" "link" 'rel="sitemap"'
```

Assert one line per header the site's config declares, and nothing else: a header the config
never declared is not a C8 finding. A declaration nobody checks is a comment.

## C9 — `og:image` must exist and resolve

**Explains:** social cards that render blank. Also catches SVG cards. ⚠️ That the major platforms
do not render SVG `og:image` has no primary source here (X's card docs refused an automated fetch
on 2026-10-14) — treat an SVG hit as a strong warning, not a proven blank card.

```bash
# The pipeline runs in a subshell, so the counters are written to a file rather than
# to shell variables — otherwise they are lost when the `while` loop exits.
tmp=$(mktemp); page=$(mktemp); sm=$(mktemp); printf '0 0 0' > "$tmp"
# A sitemap cut off mid-transfer would be judged by the URLs that happened to arrive.
curl -s --max-time 30 -o "$sm" "$BASE/sitemap.xml" || { echo "?    $BASE/sitemap.xml  no complete response"; : > "$sm"; }
grep -o '<loc>[^<]*</loc>' "$sm" \
  | sed -e 's|<loc>||g' -e 's|</loc>||g' | while read -r u; do
      read -r n bad unk < "$tmp"; n=$((n+1))
      # A page that never arrived has no og:image either — that is "not checked", not a FAIL.
      curl -s --max-time 15 -o "$page" "$u"; rc=$?
      if [ "$rc" -ne 0 ]; then
        echo "?    $u  no complete response (curl exit $rc) — not checked"; unk=$((unk+1))
        printf '%s %s %s' "$n" "$bad" "$unk" > "$tmp"; continue
      fi
      # Attribute order is free in HTML; matching `property` before `content` missed half the
      # sites that set the tag correctly.
      og=$(grep -oiE '<meta[^>]*property="og:image"[^>]*>' "$page" | head -1 \
           | grep -oE 'content="[^"]*"' | sed 's/content="//;s/"$//')
      if [ -z "$og" ]; then
        echo "FAIL $u -> no og:image"; bad=$((bad+1))
      else
        case "$og" in *.svg|*.svg[?#]*)
          echo "FAIL $u -> og:image is SVG (not rendered by social platforms)"; bad=$((bad+1));;
        esac
        code=$(curl -sI --max-time 15 -o /dev/null -w '%{http_code}' "$og"); rc=$?
        if [ "$rc" -ne 0 ] || [ "$code" = "000" ]; then
          echo "?    $u -> og:image $og  no response (curl exit $rc) — not checked"; unk=$((unk+1))
        elif [ "$code" != "200" ]; then
          echo "FAIL $u -> og:image $og => $code"; bad=$((bad+1))
        fi
      fi
      printf '%s %s %s' "$n" "$bad" "$unk" > "$tmp"
    done
read -r n bad unk < "$tmp"; rm -f "$tmp" "$page" "$sm"
if [ "$n" -eq 0 ]; then echo "?    no URLs read from sitemap.xml — check did not run"
else
  [ "$unk" -gt 0 ] && echo "?    $unk fetch(es) got no response — not checked; rerun those URLs"
  if [ "$bad" -eq 0 ] && [ "$unk" -eq 0 ]; then
    echo "OK   $n URLs, every og:image present and resolving"
  fi
fi
```

Every check in this file prints a line. A clean run that printed nothing would be
indistinguishable from a check that never executed, which is the failure mode this file's
own contract exists to prevent.

## C10 — Find behavioural claims that nothing verifies (meta-check)

The most generalizable check here. In the audit that produced this file, a config comment asserting
"no 2-hop chain" was **wrong, and had been wrong for months**, because nothing tested it.

```bash
grep -rnE '(no|zero|avoids?|prevents?|without) .*(2-hop|double.hop|redirect chain|duplicate|404)' \
  --include='*.mjs' --include='*.ts' --include='*.js' --include='*.json' . \
  | grep -v node_modules
```

Each hit is a claim about live behaviour. Either it has a check in this file, or write one, or
delete the comment. An unverified claim in a config file is worse than no comment — it stops the
next person from looking.

## C11 — Cloudflare's AI Training policy must not block Googlebot

**Explains:** a Cloudflare zone that Google stops crawling — "Blocked due to access forbidden
(403)" or pages dropping out — with nothing wrong in the repository. Since 2026-09-15 a Training
policy of Block or Block on pages with ads also blocks Googlebot, Bingbot and Applebot; **Disallow
AI Training** does not (verified 2026-10-24 — sources in `08-cloudflare-deploy.md`, "AI crawlers").
Cloudflare zones only; diagnosis elsewhere skips it. Tell from live HTTP first: a response
proxied by Cloudflare carries a `cf-ray` header naming the data centre that handled it (verified
2026-10-25 — [Cloudflare HTTP headers](https://developers.cloudflare.com/fundamentals/reference/http-headers/),
page last updated 2026-10-09). No `cf-ray` means Cloudflare's proxy did not serve the response, so its bot policies are not in
the path and C11 does not apply.

```bash
hdrs=$(curl -sI --max-time 15 "$BASE/"); rc=$?
if [ "$rc" -ne 0 ] || [ -z "$hdrs" ]; then
  echo "?    $BASE/ no response (curl exit $rc) — cannot tell whether Cloudflare proxies it"
elif printf '%s\n' "$hdrs" | grep -qi '^cf-ray:'; then
  echo "OK   cf-ray present: Cloudflare proxies $BASE, run C11"
else
  echo "SKIP no cf-ray: $BASE is not proxied by Cloudflare"
fi
```

Needs a Cloudflare API token with **Bot Management Read** on the zone (the permission the endpoint
lists in Cloudflare's API schema, read 2026-10-24); `wrangler login` does not carry it. Without a
token, read **Security Settings** > **Configure AI bot policies** in the dashboard instead and apply
the same verdict.

```bash
ZONE_ID="..."; CF_API_TOKEN="..."   # never paste the token into a file you commit
cfg=$(curl -s --max-time 15 -H "Authorization: Bearer $CF_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/bot_management")
train=$(printf '%s' "$cfg" | grep -o '"ai_training": *"[a-z_]*"' | sed 's/.*"\([a-z_]*\)"$/\1/')
legacy=$(printf '%s' "$cfg" | grep -o '"ai_bots_protection": *"[a-z_]*"' | sed 's/.*"\([a-z_]*\)"$/\1/')
case "$train" in
  block|only_on_ad_pages) echo "FAIL Training=$train also blocks mixed-use crawlers (Googlebot, Bingbot, Applebot)" ;;
  disallow)               echo "OK   Training=$train: mixed-use crawlers are not blocked" ;;
  disabled)               echo "OK   Training=$train (inferred: read as Allow, see 08): mixed-use crawlers are not blocked" ;;
  *) echo "?    ai_training not readable (token scope or ZONE_ID): $(printf '%s' "$cfg" | head -c 200)" ;;
esac
case "$legacy" in ""|disabled) ;; *) echo "WARN legacy ai_bots_protection=$legacy is still set; its effect next to the policies is undocumented" ;; esac
```

⚠️ Added 2026-10-24. The endpoint was read on a real zone that day (it returned Training =
`disallow` with the legacy field still `block`: the OK and WARN lines), and the parsing was run
against that response shape and against an authentication error. The FAIL branch was not observed
on a live zone: no setting was changed to provoke it.

---

## Reporting

Report per finding: **the check that failed, the URL, the code path or dashboard setting that
causes it, and the fix.** A finding without a location is a symptom, not a diagnosis.

Then re-run the same check after deploying and paste both outputs. The before/after pair is the
only evidence that something was actually closed — see `09-audit-workflow.md` for the report shape.
