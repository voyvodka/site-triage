# GEO measurement — scoring a site with GeoDaddy

*Loaded by `site-triage` SKILL whenever GEO work is proposed, and in any Mode B audit that touches
AI-search visibility. This is the measurement half of `04-geo.md`, which is the advice half.*

> **Verified 2026-10-14 · review by 2026-12-13.** Versions, tool names and check IDs were read
> from the tool's own repository and the npm registry on that date.

## Why this exists

`04-geo.md` recommends GEO work. Two first-party outcome reports now exist — Bing's AI Performance
and Search Console's generative AI report, both covered under "Outcome data" below — but they cover
Microsoft and Google surfaces only and say nothing about which input moved the number. ⚠️ No
site-owner report from ChatGPT, Claude or Perplexity was found in this pass — their crawler pages
document none; nothing else was searched. A recommendation nobody can score is a
recommendation nobody can defend.

[GeoDaddy](https://geodaddy.dev/) closes the input side of that gap. It is an **open-source (MIT),
fully local** analyzer — no account, no API key, no cloud round-trip — that returns a scored JSON
report with fix recommendations. How many checks it runs depends on which path you use: the MCP
path's `0.2.2` analyzer defines **22 checks** in three categories plus five Core Web Vitals checks
behind `--vitals`; the `v0.8.0` CLI defines **56 checks** in four categories — the extra one is
`agent-` — plus the same five vitals checks (verified 2026-10-14 — check IDs counted in the
[source](https://github.com/borabiricik/geodaddy-cli) at tags `v0.2.2` and `v0.8.0`). The `v0.8.0`
README still says "4 categories"; the source scores five.

**What it actually measures: the inputs, not the outcome.** It scores whether a page carries the
signals believed to drive AI citation. It cannot tell you whether ChatGPT cites you. Say that to
the user before showing a score, or the number will be read as visibility.

## Two ways in — pick per task

| Path | Use when | Cost |
|---|---|---|
| **MCP server** — this plugin declares `geodaddy` in its `.mcp.json` | Interactive audits. The `analyze_url` tool returns a structured report the model can reason over directly | First run pulls `geodaddy-mcp@0.2.2` via `npx` — the version is **pinned** in `.mcp.json`, so a new upstream publish does not silently change what runs; the wrapper then downloads the binary from GitHub releases |
| **CLI** — `geodaddy <URL>` | CI, scripted runs, anything reproducible. Single binary, no runtime dependency | One-time install |

```bash
# install (macOS/Linux)
curl -fsSL https://raw.githubusercontent.com/borabiricik/geodaddy-cli/main/install.sh | sh
geodaddy --version

geodaddy https://example.com --beauty              # human-readable
geodaddy https://example.com                       # JSON, for CI
geodaddy https://example.com --max-pages 50        # crawl the site
geodaddy https://example.com --vitals              # + Core Web Vitals (downloads Chromium ~150 MB)
geodaddy compare https://mysite.com https://rival.com --beauty
```

**Version drift — measured, not assumed.** The standalone CLI is `v0.8.0` (released 2026-07-06,
still the latest release and the latest commit on 2026-10-14 — `gh release list`). The npm wrapper
`geodaddy-mcp` is `0.2.2` (published 2026-03-25), still `latest` and one of only two versions ever
published (verified 2026-10-14 — `npm view geodaddy-mcp`), and **the analyzer binary it downloads
reports `geodaddy 0.2.2`** — checked by running the bundled binary directly (2026-08-14). The MCP
path returned 21 results for `https://example.com` on 2026-10-14 — the missing one was
`tech-heading-hierarchy`, on a page with no headings. So the MCP path runs an analyzer more than three months and
over thirty checks behind the CLI. When a number matters, prefer the CLI and say which path
produced the score — the two are not comparable.

## Scoring model — read this before quoting a number

- Severity → points: **Critical 10 · Medium 5 · Minor 2**. Pass earns full, **warn earns half,
  rounded down** — the points are integers, so a 5-point Warn earns 2 and a 2-point Warn earns 1 —
  and fail earns zero (verified 2026-10-14 — `Status::Warn => pts / 2` on `u32` in
  `src/scoring.rs` at `v0.8.0`).
- Category score = points earned ÷ points possible × 100.
- Overall = mean of the category scores, so it depends on the path: **MCP `0.2.2`** averages
  Technical, Content, GEO; **CLI `v0.8.0`** averages Technical, Content, GEO **and Agent**. Either
  adds Performance only when `--vitals` ran (verified 2026-10-14 — `src/scoring.rs` at `v0.8.0`).
- **A category with no applicable checks scores 100.** A site can post a high overall while a whole
  category was never exercised. Always report which categories actually ran.

The categories: `tech-` (meta, headings, HTTPS, redirects, robots, sitemap, broken links), `cont-`
(heading structure, alt text, JSON-LD, semantic HTML), `geo-` (listicle formatting, AI bot access,
schema stacking — and in `v0.8.0` also citations, entities, freshness, FAQ/HowTo, `llms.txt`,
AI-blocking meta/header directives, query-shaped content), `agent-` (`v0.8.0` only: Link headers, markdown negotiation, Content
Signals, Web Bot Auth, MCP server card, OAuth discovery, commerce protocols — the ground
`06-agent-ready.md` covers), `perf-` (Core Web Vitals, `--vitals` only).

## Where this tool and this skill disagree

**Treat these as known divergences, not as findings.** Do not "fix" a site to raise a score when
the fix contradicts a sourced position — say which one you are optimizing for and let the user
choose.

| Check | GeoDaddy expects | This skill's position |
|---|---|---|
| `geo-schema-stacking` (Medium, 5 pts) | `Article` **+ `ItemList` + `FAQPage`** all present | `FAQPage` was dropped: Google removed the rich result 2026-05-07 and deleted the documentation page. See `04-geo.md`. **Following this skill costs points here.** |
| `geo-faq-quality` (Minor, 2 pts — `v0.8.0` only) | `FAQPage` JSON-LD with 40–60-word answers | Same divergence. With no `FAQPage` the check returns **Warn**, so it earns 1 of its 2 points, not zero (verified 2026-10-14 — `src/analyzers/geo_citations.rs`, `src/scoring.rs` at `v0.8.0`) |
| `geo-howto-schema` (Medium, 5 pts — `v0.8.0` only) | `HowTo` JSON-LD; its recommendation claims HowTo *"enables rich results"* | `HowTo` is absent from Google's Search Gallery (see `04-geo.md`). Absence returns **Warn** — 2 of its 5 points, since a Warn's half is rounded down (verified 2026-10-14 — `src/analyzers/geo_freshness.rs`, `src/scoring.rs` at `v0.8.0`). Do not add markup for steps a page does not have |
| `geo-ai-bot-*` (Critical, 10 pts each) | `GPTBot`, `ClaudeBot`, `PerplexityBot`, `GoogleOther`, `Bytespider`, `CCBot` not blocked | Right that a catch-all `Disallow` is expensive — six critical checks, 60 points. **But five of the six tokens it checks — all but `PerplexityBot` — are training or generic crawlers, not the retrieval crawlers that decide citation** (verified 2026-10-14 — the same six tokens in `src/analyzers/geo.rs` at both `v0.2.2` and `v0.8.0`). See below |
| `geo-llms-txt` (Critical, 10 pts — `v0.8.0` only) | A `/llms.txt` with an H1 and at least 50 bytes; a missing file — any non-2xx response reads as an empty body — **fails**, losing all 10 points | Ship it, as `04-geo.md` says — but as cheap agent infrastructure, not a ranking lever: Google says it does not affect Search visibility (see `03-discoverability-classic.md`). The divergence is in weight: GeoDaddy makes it as heavy as an HTTPS failure (verified 2026-10-14 — `src/analyzers/geo_llms.rs`, `fetch_text_capped` in `src/crawling.rs`, `src/scoring.rs` at `v0.8.0`) |
| `geo-ai-meta-directives`, `geo-ai-header-directives` (Medium, 5 pts each — `v0.8.0` only) | No `noai`, `noimageai` or `nosnippet` in `<meta name="robots">` / `X-Robots-Tag`; any of them returns **Warn**, earning 2 of 5 (verified 2026-10-14 — `src/analyzers/geo_directives.rs` at `v0.8.0`) | Partly right. Google says `nosnippet` *"will also prevent the content from being used as a direct input for AI Overviews and AI Mode"* — but it also removes the classic text snippet, so it is not an AI-only control. `noai` and `noimageai` appear nowhere on Google's robots meta page; treat them as an unsourced convention, not a control (verified 2026-10-14 — [Google: robots meta tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag), last updated 2026-03-24) |
| `geo-listicle` (Medium) | Numbered headings, "Top N" patterns, ordered lists, comparison tables | Reasonable as a formatting heuristic. It scores *shape*, not usefulness — do not restructure good prose into a listicle purely for this |
| `agent-*` (`v0.8.0` only; 16 checks, 2–5 pts each) | Link headers, markdown negotiation, MCP server card, Content Signals, Web Bot Auth, OAuth discovery, A2A card, WebMCP, x402/MPP/UCP/ACP/AP2 | `06-agent-ready.md` rates most of these as declarations with no measured effect, and WebMCP and the commerce protocols are out of this plugin's scope. Report the Agent score; do not build surfaces to raise it |

The `FAQPage` conflict is the one that will come up. Both positions are defensible: GeoDaddy scores
for AI extraction across engines, this skill declines markup Google no longer renders. **Report the
score, name the divergence, and let the user decide** — do not silently re-add `FAQPage` to chase a
number, and do not hide that the number is lower because of a deliberate choice.

### The training-vs-retrieval error — do not act on this one

When `geo-ai-bot-gptbot` fails, GeoDaddy reports: *"GPTBot is blocked in robots.txt. This prevents
your content from appearing in ChatGPT search results."* (verified 2026-10-14 — the message
template in `src/analyzers/geo.rs`, unchanged between `v0.2.2` and `v0.8.0`). **That sentence is
wrong**, and acting on it reverses a policy the site may hold deliberately.

OpenAI's own documentation, verified 2026-10-14
([Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots)):

| Token | What it actually does |
|---|---|
| `GPTBot` | **Training only.** *"Disallowing GPTBot indicates a site's content should not be used in training generative AI foundation models."* |
| `OAI-SearchBot` | **Search.** *"Sites that are opted out of OAI-SearchBot will not be shown in ChatGPT search answers"* — they can still appear as navigational links |
| `ChatGPT-User` | User-initiated fetches; *"not used to determine whether content may appear in Search"*, and *"Because these actions are initiated by a user, robots.txt rules may not apply."* |
| `OAI-AdsBot` | **Ads only.** *"used to validate the safety of web pages submitted as ads on ChatGPT"*; visits only pages submitted as ads, and its data is not used for training. Irrelevant to citation |

So **blocking `GPTBot` costs you nothing in ChatGPT search** — that is `OAI-SearchBot`'s job.

The same split exists for Anthropic and for Google, and the tokens are easy to mix up. Verified
2026-10-14 against each vendor's own documentation:

| Token | What it actually does | Source |
|---|---|---|
| `ClaudeBot` | **Training.** *"collecting web content that could potentially contribute to their training"* | [Anthropic crawler support article](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| `Claude-User` | User-initiated fetches — *"When individuals ask questions to Claude, it may access websites using a Claude-User agent"* | same |
| `Claude-SearchBot` | **Search.** *"navigates the web to improve search result quality for users"* | same |
| `Google-Extended` | **Training + grounding opt-out** for Gemini/Vertex. *"does not impact a site's inclusion in Google Search nor is it used as a ranking signal"* | [Google's common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) (moved from `/search/docs/crawling-indexing/`; the old URL 301s) |
| `GoogleOther` | **Neither.** A generic agent *"used by various product teams for fetching publicly accessible content… one-off crawls for internal research and development"* | same |

### Crawlers that honour `robots.txt` and fetchers that may not

A `Disallow` only governs the crawlers that read it. Every vendor below now documents the difference
between its automatic crawlers and the fetchers a user's request triggers. Verified 2026-10-14
against each vendor's page:

| Vendor | Search / citation crawler | User-triggered fetcher — and what the vendor says about `robots.txt` | Source |
|---|---|---|---|
| OpenAI | `OAI-SearchBot` | `ChatGPT-User` — *"robots.txt rules may not apply"* | [OpenAI crawlers](https://developers.openai.com/api/docs/bots) |
| Anthropic | `Claude-SearchBot` | `Claude-User` — the article states Anthropic's bots *"respect 'do not crawl' signals by honoring industry standard directives in robots.txt"*, with no exception for `Claude-User` | [Anthropic article](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) |
| Perplexity | `PerplexityBot` — *"designed to surface and link websites in search results on Perplexity"* | `Perplexity-User` — *"this fetcher generally ignores robots.txt rules"* | [Perplexity Crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) (the old `/guides/bots` URL 308s here) |
| Meta | `Meta-WebIndexer` — *"navigates the web to improve Meta AI search result quality"*; allowing it *"helps us cite and link to your content in Meta AI's responses"* | `Meta-ExternalFetcher` — *"this crawler may bypass robots.txt rules"* | [Meta Web Crawlers](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers) (updated 2026-05-21) |
| Amazon | `Amzn-SearchBot` — *"your content is eligible to appear in search experiences such as Alexa"*; *"does not crawl content for generative AI model training"*. If `robots.txt` does not name it but allows other search bots, it follows *"the robots.txt directives given to other search bots"* | `Amzn-User` — *"it may not follow all robots.txt directives"* | [Amazonbot](https://developer.amazon.com/amazonbot) (no last-updated date on the page) |
| Google | `Googlebot` — the common-crawlers page lists no separate AI-search token | Google's user-triggered fetchers, which *"generally ignore robots.txt rules"* — `Google-Agent` among them, *"used by agents hosted on Google infrastructure to navigate the web and perform actions upon user request"* and experimenting with Web Bot Auth as `https://agent.bot.goog` | [Google user-triggered fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers) (last updated 2026-08-19) |

Two consequences. Blocking a user-triggered fetcher in `robots.txt` states a preference that five
of these six vendors say they may not honour — Anthropic is the exception — so enforcement needs a
WAF rule, not a `Disallow`. And allowing it is not the same as being citable: citation in search
answers runs through the crawler in the second column. The one vendor that ties its fetcher to
visibility is Anthropic: *"Disabling Claude-User on your site prevents our system from retrieving
your content in response to a user query, which may reduce your site's visibility for
user-directed web search."*

Two things follow, and GeoDaddy gets both wrong:

- **`ClaudeBot` is the training crawler, not the retrieval one.** Allowing it does not make a site
  citable in Claude; that is `Claude-SearchBot`, plus `Claude-User`, which Anthropic says affects
  *"visibility for user-directed web search"* (quoted above). A site that blocks `ClaudeBot` and
  allows those two is opted out of training and fully available for citation — GeoDaddy scores
  it as a failure anyway.
- **`GoogleOther` is not a training control at all**, so blocking it neither protects the site from
  training use nor costs it Search visibility. The Gemini opt-out is `Google-Extended` — training
  *and* grounding — which GeoDaddy does not check.

A site that allows the search crawlers (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`,
`Meta-WebIndexer`, `Amzn-SearchBot`) and `Claude-User`, while blocking training crawlers
(`GPTBot`, `ClaudeBot`, `CCBot`, `Bytespider`), holds a coherent position: *cite me, do not train
on me.* GeoDaddy scores exactly that as multiple critical failures, because it checks the training
tokens and calls them citation blockers. `ChatGPT-User` is left off the allow list on purpose:
OpenAI says it is *"not used to determine whether content may appear in Search"* and that
`robots.txt` rules *"may not apply"* to it, so a rule for it is neither a citation lever nor a
control. Two training-side tokens cost more than training when blocked:

- **`Google-Extended`** governs training *and* grounding — Google's page says it manages use
  *"for training future generations of Gemini models"* and *"for grounding (providing content from
  the Google Search index to the model at prompt time…) in Gemini Apps and Grounding with Google
  Search on Vertex AI"* (verified 2026-10-14 — [Google's common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers),
  last updated 2026-07-14). Blocking it also removes the site from Gemini's grounded answers, a
  citation surface; it does not affect Google Search.
- **`Meta-ExternalAgent`** *"crawls the web for use cases such as training foundation AI models or
  improving products by indexing content directly"* (verified 2026-10-14 — [Meta Web
  Crawlers](https://developers.facebook.com/documentation/sharing/webmasters/web-crawlers)). It is
  mixed-purpose: blocking it opts out of Meta's training and of that indexing; Meta AI search
  citation runs through `Meta-WebIndexer`.

**What to do:** report the lost points, state that the failures are a stated policy rather than a
misconfiguration, and then check the tokens that actually decide citation — none of which GeoDaddy
scores. A `grep` for the token names cannot answer this: it prints `User-agent:` lines, never the
`Disallow:` under them, and it prints nothing at all when a `User-agent: *` group blocks
everything. Resolve each token to the group that governs it — its own group if one names it,
otherwise `*` — and read that group's root rule:

```bash
robots=$(mktemp)
if ! curl -sf --max-time 20 "https://DOMAIN/robots.txt" > "$robots"; then
  echo "?    robots.txt unreachable or not 200 — check did not run"
else
  for bot in OAI-SearchBot Claude-SearchBot Claude-User PerplexityBot Meta-WebIndexer Amzn-SearchBot; do
    awk -v bot="$bot" '
      BEGIN { b = tolower(bot) }
      { line = $0; sub(/#.*/, "", line); gsub(/\r/, "", line); l = tolower(line) }
      l ~ /^[ \t]*user-agent[ \t]*:/ {
        ua = l; sub(/^[^:]*:[ \t]*/, "", ua); sub(/[ \t]+$/, "", ua)
        if (!run) { mine = 0; star = 0 }
        run = 1
        if (ua == b) { mine = 1; named = 1 }
        if (ua == "*") star = 1
        next
      }
      l ~ /^[ \t]*disallow[ \t]*:[ \t]*\/[ \t]*$/ { if (mine) md = 1; if (star) sd = 1 }
      l ~ /^[ \t]*allow[ \t]*:[ \t]*\/[ \t]*$/    { if (mine) ma = 1; if (star) sa = 1 }
      l ~ /[^ \t]/ { run = 0 }
      END {
        blocked = named ? (md && !ma) : (sd && !sa)
        printf "%s %s — %s group\n", blocked ? "FAIL" : "OK  ", bot, named ? "own" : "\"*\""
      }' "$robots"
  done
fi
rm -f "$robots"
```

`OK` on all six means no root-level `Disallow` reaches the search crawlers or `Claude-User`,
regardless of the score. Path-level rules (`Disallow: /private/`) are not judged here — they block
pages, not the site. `ChatGPT-User` is not in the loop: a rule for it is neither citation nor
control (see above). `Amzn-SearchBot` is resolved like the rest, but Amazon says an unnamed
`Amzn-SearchBot` follows the rules *"given to other search bots"*, not necessarily `*` — when it
reports `"*" group`, also read the groups the site gives other search bots (Amazon names none;
`Googlebot` and `Bingbot` are the likely ones). Report this result, not the
score, when the user asks whether they are visible to AI search. Only recommend unblocking training crawlers
if the user actually wants to be trained on, and say that is what the change means.

Bytespider is a related case: GeoDaddy treats blocking it as critical, while `03-discoverability-classic.md`
notes it is widely reported to ignore `robots.txt` anyway. Allowing it earns the points and denies
nothing in practice; just do not describe blocking it as a control.

## False results — where the tool misreads the page

The table above is about positions. These are **misreadings**: the tool reports something about the
page that the page does not say. Never pass one on as a finding — rerun the check below, report its
verdict, and name the GeoDaddy line as a false result. Verified 2026-11-30 by reading
`src/analyzers/content.rs` and `src/analyzers/technical.rs` at both
[`v0.2.2` and `v0.8.0`](https://github.com/borabiricik/geodaddy-cli) (the misreading logic is the
same at both tags; `v0.8.0` only caps the sitemap body's size), and by running the MCP `analyze_url` (`0.2.2`) on a fixture page that
reproduced all three. Both versions fetch with reqwest's default client, which *"will automatically
handle HTTP redirects, having a maximum redirect chain of 10 hops"* ([reqwest
`redirect`](https://docs.rs/reqwest/latest/reqwest/redirect/index.html), read 2026-11-30), so the
recheck below follows redirects too.

| Check | What GeoDaddy reports | What the page actually has |
|---|---|---|
| `cont-json-ld` (FAIL) | *"JSON-LD block is missing required @type property"* | Nodes wrapped in `@graph`, or a top-level array. The analyzer reads `@type` only on the block's top-level object, so a `@graph` block always fails. `@graph` is standard JSON-LD: *"The @graph keyword collects such nodes in an array and allows the use of a shared context"* ([JSON-LD 1.1](https://www.w3.org/TR/json-ld11/), W3C Recommendation 2020-07-16, read 2026-11-30). Its own `geo-schema-stacking` check does read `@graph` |
| `cont-alt-text` (FAIL) | *"N of M image(s) are missing alt text"* | `alt=""` on decorative images. The analyzer counts an empty `alt` as missing. An empty `alt` is the correct markup for a decorative image: *"a null (empty) alt text should be provided ( alt="" ) so that they can be ignored by assistive technologies"* ([W3C WAI, Decorative Images](https://www.w3.org/WAI/tutorials/images/decorative/), updated 2019-07-27, read 2026-11-30). Writing text for them adds noise for screen-reader users. Whether each such image really is decorative is a judgement the count cannot make |
| `tech-sitemap-xml` (PASS) | *"sitemap.xml is valid and contains 0 URLs"* | A sitemap index. The analyzer parses `/sitemap.xml` as a `<urlset>`; an index has none, so it counts zero and still passes. Google: *"A sitemap index file can only list individual sitemaps"* ([Large sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps), last updated 2026-11-27, read 2026-11-30). The reverse also holds: a real `<urlset>` with zero URLs passes too. C5 treats zero URLs as not a pass. The recheck reads gzipped children too: *"You can optionally compress your sitemap files using gzip (for example, sitemap.xml.gz)"* ([Build a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), last updated 2026-11-27, read 2026-11-30) |

One run, three verdict lines. Set `PAGE` to the URL GeoDaddy scored:

```bash
PAGE="https://DOMAIN/"
origin=$(echo "$PAGE" | cut -d/ -f1-3); html=$(mktemp); sm=$(mktemp)
# GeoDaddy's HTTP client follows redirects (reqwest's default), so these fetches follow them too.
code=$(curl -sL --max-time 20 -o "$html" -w '%{http_code}' "$PAGE"); rc=$?
if [ "$rc" -ne 0 ]; then
  echo "?    $PAGE  no complete response (curl exit $rc) — JSON-LD and alt not checked"
elif [ "$code" != "200" ]; then
  echo "?    $PAGE  answered $code — JSON-LD and alt not checked"
else
  # cont-json-ld: the analyzer reads @type only on the block's top-level object.
  tr '\n' ' ' < "$html" | awk '
    # Walks the JSON: top = @type at the top level, graph = top-level @graph, any = @type anywhere.
    function judge(body,   i, n, c, d, ins, esc, tok, m) {
      top = 0; graph = 0; any = 0; d = 0; ins = 0; esc = 0; tok = ""
      arr = (body ~ /^[ \t\r]*\[/); n = length(body)
      for (i = 1; i <= n; i++) {
        c = substr(body, i, 1)
        if (ins) {
          if (esc) { esc = 0; tok = tok c }
          else if (c == "\\") esc = 1
          else if (c == "\"") {
            ins = 0
            # Only a key counts: the next non-blank character must be a colon.
            for (m = i + 1; m <= n && substr(body, m, 1) ~ /[ \t\r]/; m++) ;
            if (substr(body, m, 1) == ":") {
              if (tok == "@type") { any = 1; if (d == 1 && !arr) top = 1 }
              if (tok == "@graph" && d == 1) graph = 1
            }
          } else tok = tok c
        }
        else if (c == "\"") { ins = 1; tok = "" }
        else if (c == "{" || c == "[") d++
        else if (c == "}" || c == "]") d--
      }
    }
    { n = split($0, part, /<\/[sS][cC][rR][iI][pP][tT]>/)
      for (i = 1; i <= n; i++) {
        # Judge the opening tag itself: framework payloads (Next.js flight data) quote the
        # string application/ld+json inside ordinary scripts.
        low = tolower(part[i]); j = 0
        while ((k = index(substr(low, j + 1), "<script")) > 0) j += k
        if (j == 0) continue
        body = substr(part[i], j)
        if (tolower(body) !~ /^<script[^>]*type=.?application\/ld\+json/) continue
        sub(/^<[^>]*>/, "", body); b++; judge(body)
        if (top) typed++
        else if (any && (graph || arr)) wrapped++
        else if (any) nested++
        else untyped++
      } }
    END {
      if (b == 0) print "?    no JSON-LD block on the page"
      else if (untyped + nested > 0)
        print "FAIL " untyped + nested " of " b " JSON-LD block(s) have no top-level @type (" untyped + 0 " none at all, " nested + 0 " only inside a value) — cont-json-ld is right"
      else if (wrapped > 0)
        print "OK   " b " JSON-LD block(s) carry @type; " wrapped " hold it on nodes under @graph or in an array — a cont-json-ld FAIL is a false result"
      else print "OK   " b " JSON-LD block(s), each with a top-level @type"
    }'
  # cont-alt-text: no alt attribute vs. an empty or blank one (decorative) vs. alt text. Blank
  # (alt=" ") is grouped with empty, as the analyzer trims it. Comments, scripts and <noscript>
  # are dropped first, in document order: the analyzer's parser reads noscript content as text
  # (the MCP analyzer 0.2.2 did not count images inside it on a fixture page, 2026-11-30), and a
  # "<noscript" inside a comment or script string opens nothing. An element left unclosed is
  # dropped to the end of the page — reasoned from how HTML is tokenized, not reproduced with
  # the tool. Each opener's next position is cached and pieces are printed as they are found, so
  # a server-rendered page with thousands of comments stays linear.
  tr '\n' ' ' < "$html" | awk '
    BEGIN { o[1] = "<!--"; c[1] = "-->"; o[2] = "<script"; c[2] = "</script"; o[3] = "<noscript"; c[3] = "</noscript" }
    { s = $0; L = tolower(s); n = length(s); pos = 1
      for (t = 1; t <= 3; t++) nx[t] = index(L, o[t])
      while (1) {
        a = 0
        for (t = 1; t <= 3; t++) {
          if (nx[t] > 0 && nx[t] < pos) { q = index(substr(L, pos), o[t]); nx[t] = q ? pos + q - 1 : 0 }
          if (nx[t] > 0 && (a == 0 || nx[t] < a)) { a = nx[t]; w = t }
        }
        if (a == 0) break
        printf "%s", substr(s, pos, a - pos)
        st = a + length(o[w]); q = index(substr(L, st), c[w])
        if (q == 0) { pos = n + 1; break }
        pos = st + q - 1 + length(c[w])
        # A closing tag may carry blanks before its ">" (</script >).
        if (w > 1) { g = index(substr(L, pos), ">"); pos = g ? pos + g : n + 1 }
      }
      print substr(s, pos) }' \
    | grep -oiE '<img[^>]*>' | awk -v sq="'" '
    BEGIN { emptyval = "[[:space:]]alt[[:space:]]*=[[:space:]]*(\"[[:space:]]*\"|" sq "[[:space:]]*" sq ")" }
    { low = tolower($0); n++
      if (low ~ /[[:space:]]alt[[:space:]]*=/) { if (low ~ emptyval) empty++; else text++ }
      else if (low ~ /[[:space:]]alt([[:space:]>\/]|$)/) empty++
      else none++ }
    END {
      if (n == 0)        print "?    no <img> on the page"
      else if (none > 0) print "FAIL " none + 0 " of " n " image(s) have no alt attribute (" empty + 0 " decorative alt=\"\", " text + 0 " with text)"
      else if (empty > 0) print "OK   " n " image(s) all carry alt: " text + 0 " with text, " empty + 0 " decorative alt=\"\" — a cont-alt-text count of " empty + 0 " missing is a false result"
      else               print "OK   " n " image(s), each with alt text"
    }'
fi
# tech-sitemap-xml: an index read as an empty urlset, or a urlset that really is empty
# Sitemaps may be gzipped; checking the magic bytes is portable where `gzip -dcf` pass-through
# is not (BusyBox rejects plain input).
ungz() { if [ "$(head -c 2 "$1" | od -An -tx1 | tr -d ' \n')" = "1f8b" ]; then gzip -dc < "$1" 2>/dev/null; else cat "$1"; fi; }
code=$(curl -sL --max-time 30 -o "$sm" -w '%{http_code}' "$origin/sitemap.xml"); rc=$?
if [ "$rc" -ne 0 ]; then
  echo "?    $origin/sitemap.xml  no complete response (curl exit $rc) — not checked"
elif [ "$code" != "200" ]; then
  echo "?    $origin/sitemap.xml answered $code — GeoDaddy reports that as \"not found\" (Warn), not as 0 URLs; nothing to recheck"
elif ! { ungz "$sm" > "$sm.x" && mv "$sm.x" "$sm"; }; then
  echo "?    $origin/sitemap.xml is gzipped but does not decompress — not checked"
elif grep -qi '<sitemapindex' "$sm"; then
  k=0; urls=0; unread=0; child=$(mktemp)
  while read -r c; do
    [ -n "$c" ] || continue; k=$((k + 1))
    # A child that is not a readable <urlset> (after ungzipping) is counted as unread, never as
    # zero URLs.
    if curl -sfL --max-time 30 -o "$child" "$c" && x=$(ungz "$child") \
       && printf '%s' "$x" | grep -qi '<urlset'; then
      urls=$((urls + $(printf '%s' "$x" | grep -o '<loc>' | wc -l)))
    else unread=$((unread + 1)); fi
  done <<EOF
$(grep -o '<loc>[^<]*</loc>' "$sm" | sed -e 's|<loc>||' -e 's|</loc>||')
EOF
  if [ "$urls" -gt 0 ]; then
    [ "$unread" -gt 0 ] && echo "?    $unread of $k child sitemap(s) could not be read — the count below is a floor"
    echo "OK   sitemap.xml is an index of $k sitemap(s) listing $urls URLs — tech-sitemap-xml's \"0 URLs\" is a false result; run C5 on each child"
  elif [ "$unread" -gt 0 ]; then
    echo "?    sitemap.xml is an index of $k sitemap(s); $unread could not be read and the rest list 0 URLs — not judged"
  else
    echo "FAIL sitemap.xml is an index of $k sitemap(s), but they list 0 URLs"
  fi
else
  n=$(grep -o '<loc>' "$sm" | wc -l | tr -d ' ')
  if [ "$n" -eq 0 ]; then echo "FAIL sitemap.xml lists 0 URLs — a tech-sitemap-xml PASS here is wrong"
  else echo "OK   sitemap.xml lists $n URLs"; fi
fi
rm -f "$html" "$sm" "$sm.x" "$child"
```

Report the GeoDaddy score as it came, then each false result beside the verdict above — do not
recompute the score. A misreading is reason to correct the report, never to change the page: adding
a top-level `@type` beside `@graph` or writing alt text for decorative images only feeds the tool.

## Where it overlaps `14-diagnostic-checks.md`

`tech-redirect-chains`, `tech-robots-txt`, `tech-sitemap-xml`, `tech-https` cover ground the
diagnostic checks also cover — but as **pass/fail scores, not as diagnoses.** GeoDaddy says a
redirect chain exists; C1/C4 say which URL, how many hops, and which file causes it.

**Order of operations:** GeoDaddy first for the scored picture, `14-diagnostic-checks.md` for
anything it flags that needs a cause. Never report a GeoDaddy failure as a finding without tracing
it to a file or a dashboard setting.

## Outcome data — what Bing and Google now report

GeoDaddy scores inputs. Two vendors now report outcomes for their own AI surfaces. Neither covers
ChatGPT, Claude or Perplexity, and neither says which change moved a number — read them alongside
the GeoDaddy delta, never instead of it.

**Bing Webmaster Tools — AI Performance** (public preview since 2026-02-10). Covers citations in
Microsoft Copilot, AI-generated summaries in Bing and select partner integrations. Reports total
citations, average cited pages per day, page-level citation counts, grounding queries (*"the key
phrases the AI used when retrieving content that was referenced in AI-generated answers"*) and
trends over time. It does not
measure ranking, placement or a page's role in an answer, and the announcement mentions no clicks
or traffic. Grounding queries are *"a sample of overall citation activity"*, not a full log
(verified 2026-10-14 — [Introducing AI Performance in Bing Webmaster Tools Public Preview](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/)).
Preview additions since: Intents, Topics, Citation Share (your site's percentage of all citations
shown across all sites for the same grounding query — per query, not site-wide) and Compare
(verified 2026-10-14 — [New AI Visibility Insights in Bing Webmaster Tools](https://blogs.bing.com/search/2026/6/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare/),
2026-06-16), and **Topics Portfolio (beta)**, which groups grounding queries into themes with
demand and competition, and appears only *"If there is sufficient data for your site"* — small
sites may see nothing (verified 2026-10-14 — [Introducing Topics Portfolio (Beta) in AI Performance](https://blogs.bing.com/webmaster/2026/10/introducing-topics-portfolio-beta-in-ai-performance/),
2026-10-13). The announcement documents no API for this data. It is the only first-party citation report
this pass found; use it as the outcome measure for GEO work where the site is verified in Bing
Webmaster Tools.

**Google Search Console — Generative AI performance report** (launched 2026-06-03, rolled out to
all sites 2026-08-31). **Impressions only** — *"how often URLs from your site appeared in
generative AI features"* — for AI Overviews and AI Mode, with a separate Discover report, broken
down by page, country, device and date. No clicks and no citation position (verified 2026-10-14 —
[Introducing Search Generative AI performance reports](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports);
[help: generative AI performance report](https://support.google.com/webmasters/answer/16984139)).
The help page documents an export button in the report; whether the data is reachable through the
Search Console API is owned by `16-search-console.md` — read it there rather than assuming.

## Reporting

Report the category scores that actually ran, and which path produced them, then **what changed
since the last run** if there is a previous report — a single score is a number, a delta is
evidence. Re-run after every fix and show both. Where the user has Bing Webmaster Tools or Search
Console access, put the citation or impression trend for the same period beside the delta.

Never present the overall score as AI-search visibility. It is a signal checklist, and it says so.
