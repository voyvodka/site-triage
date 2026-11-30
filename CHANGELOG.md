# Changelog

All notable changes to the `site-triage` plugin (named `web-launcher` before 1.0.0) are
documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Content carries verification dates; a release that only re-verifies claims still gets an entry.
Entries end with the pull request that made them. Those in 0.3.1 and earlier carry none: their
releases each bundled several pull requests or direct commits, and no single number would be exact.

## [Unreleased]

## [1.4.1] - 2026-11-30

### Fixed

- The GeoDaddy recheck strips comments, scripts and `<noscript>` in linear time: on a server-rendered page with 6,000 comments it took 54 s and could outlast a tool timeout before printing its image line; it now takes under 2 s with the same verdicts. A closing tag with blanks before its `>` (`</script >`) now closes the element, and the rule for unclosed elements is marked as reasoned, not reproduced with the tool. The 1.4.0 entry left out that a CR before a key or a top-level array now counts as whitespace (#47)

## [1.4.0] - 2026-11-30

### Added

- C3 has a domain-move mode for a site that moved to a new domain: all four variants of the old domain must redirect with every hop permanent and land on the new canonical origin, none may still answer 200, and an old page must land on its own new page rather than the new home page, which Google may treat as a soft 404. A chain of two to four hops prints `WARN`, five or more `FAIL`. Run against the old domain, C3 had failed every correct redirect (#38, #41)
- Eval `geo-false-results`: GeoDaddy's misreadings of `@graph` JSON-LD, decorative `alt=""` images and a sitemap index are reported as tool errors; the GeoDaddy mock now returns those three results (#39)
- Eval `brand-after-move`: a weak brand query after a domain move is read as the move settling, with Google's range, the redirect check and Change of Address, not as a young domain (#40)

### Changed

- `10-brand-serp.md` covers a site that moved domains: Google's range for results switching ("a few weeks or more" for a medium-sized site) and its ranking fluctuation during a move, the Change of Address tool's three prerequisites, how long to keep the redirects (the two Google pages give one year and 180 days), and that brand rank after a move is measured from the move, not from the new domain's age. Platform pages that took the new name at the same time are noted as unverified. C3's domain-move mode links to it (#40, #41)
- C3 checks every hop of a redirect chain, not only the first, so a `301` followed by a `302` fails; a chain of five or more hops, a redirect loop or a chain past the 10 hops Google's crawlers follow is a `FAIL`, and when no variant answers `200` but some could not be reached, it prints `?` instead of failing; an `http://` `BASE` is read correctly (#38, #41, #43)

### Fixed

- Diagnostic checks tell a fetch that failed apart from a site that answered. C6 reported a timed-out page as "no canonical", C5 counted a connection that never opened (`000`) as "not 200", and C8, C9 and the C11 preamble read a dead fetch as a missing header, a missing `og:image` or "not on Cloudflare"; C2 and C7 could misjudge a file or page cut off mid-transfer. These now print `?` (not checked), keyed on curl's exit status so a body cut off after a `200` is caught too, including the sitemap that C5, C6 and C9 read; C5 and C9 count unchecked URLs and no longer print `OK` while any remain. C6 reports a non-200 URL with its code instead of "no canonical". C8's `Link` example is commented out: it asserted a header the site may never declare (#37, #41)
- `15-geo-measurement.md` lists three GeoDaddy false results, read in its source at `v0.2.2` and `v0.8.0` and reproduced with the MCP tool: `cont-json-ld` fails JSON-LD that wraps its nodes in `@graph`, `cont-alt-text` counts decorative `alt=""` images as missing, and `tech-sitemap-xml` passes a sitemap index as "0 URLs". A recheck block prints one verdict line for each, so a false result is named in the report instead of passed on as a fix. Like the tool, it follows redirects; it tells a block with no top-level `@type` apart from one using `@graph`, reads gzipped sitemaps (the index and its children), counts `@type` only as a key, ignores images inside `<noscript>` as the MCP tool did on a fixture page (reading comments, scripts and `<noscript>` in document order, so a `<noscript` string in a script or comment opens nothing), and leaves a missing or unreadable sitemap — including a gzipped one that does not decompress and a child that is not a readable `<urlset>` — unjudged (#39, #41, #43, #44, #46)

## [1.3.0] - 2026-11-26

### Added

- Evals `vercel-host-kept` and `no-host-asks`: a Vercel site keeps its host, and a site with no host is asked where it will be hosted (#26)
- Eval `pages-host-launch`: a single-page site that deploys through a GitHub Pages workflow is launched there, with no Cloudflare steps (#28)

### Changed

- The scan names the host — Cloudflare, Vercel, Netlify or GitHub Pages — from its config, or in Mode B from the live response headers. A site keeps the host it has, with fixes in that host's own config; a site with no host is asked where it will be hosted, and Cloudflare deployment is planned only when the user picks it (#26)
- With no host chosen, the deploy plan stays host-neutral until the user picks one; replies had listed Cloudflare-only steps (`wrangler`, Redirect Rules) ahead of the choice (#31)
- `vercel-host-kept` eval: saying Cloudflare config is not needed passes; judges had read it as a missing-config gap (#31)
- The Cloudflare pitfalls in `SKILL.md` (`_redirects` loop, `not_found_handling`, dashboard upload, `run_worker_first`, `wrangler login` scope, AI bot policy) apply only to a site on Cloudflare; the Mode A scaffold's file tree and deploy checklist no longer assume Cloudflare (#28)
- `brand-only` eval: the judge separates a short note on what was left out from non-brand work proposed for this pass; three judges had split on the same compliant replies (#28)
- README Limitations: the scaffold is host-neutral apart from `_headers`; only the deploy guidance is Cloudflare-only. It still said scaffolding targets Cloudflare Workers (#35)
- The eval README lists every case, names the four cases that need `--scaffold`, and sets the example cost cap for the default with-without run, which costs about 12.5 USD (#34)

### Fixed

- Header checks no longer assume Cloudflare: `14-diagnostic-checks.md` C8, `11-validation-toolkit.md`, `09-audit-workflow.md` and `06-agent-ready.md` name each host's header config, and the humans.txt template no longer says the site runs on Cloudflare Workers. `pages-host-launch` also checks that the plan names `llms.txt` and `security.txt`, which runs without the plugin do not (#30)
- The remaining host-specific lines in the validation toolkit, audit workflow, brand-SERP, indexing and dependency references name Cloudflare only as one host; the scaffold says GitHub Pages headers are not configurable, and C8 lists `vercel.toml` (#32). C4's two-hop note and the audit's `_redirects` line no longer assume Cloudflare (#33)
- When a check cannot run (no network, no URL), the answer says so and gives the check's command from `14-diagnostic-checks.md`; the skill had not said what to do then, and some replies gave neither verdict nor command (#27)
- `11-validation-toolkit.md`: the DNS cache flush before the browser check gives the Linux and Windows commands beside the macOS one (#25)

## [1.2.0] - 2026-11-21

### Added

- `plugin.json` declares `engines` (`claude-code >=2.1.310`) and `network.hosts` for the hosts the GeoDaddy server is fetched from. Claude Code 2.0.15 through 2.1.75 reject a manifest with `engines`; the README says so (#22).
- The plugin folder has its own README, so an installed copy carries one (#22).
- `evals/mocks/geodaddy/_tools.json`: the mocked `analyze_url` shows its real description and input schema (#22).
- CI runs weekly as well as on push, so a new Claude Code release that stops loading the plugin is noticed (#22).

### Changed

- The maintainer-file check in `SKILL.md` uses `${CLAUDE_SKILL_DIR}` (#22).
- The README states how long a failed GeoDaddy connection is skipped (15 minutes), with its source (#22).

## [1.1.2] - 2026-10-25

### Changed

- The skill description no longer lists Turkish report labels; `16-search-console.md` gains a Turkish column for every Page indexing reason, sourced (#20).
- C11 moved after C10, starts with a `cf-ray` check that the site is proxied by Cloudflare, and marks the `disabled` OK line as inferred (#20).

### Fixed

- `14`'s header names C11 among checks not fully observed live; C4's 10-hop limit, the AI-policy pitfall and the eval README now carry dates and sources (#20).

## [1.1.1] - 2026-10-24

### Changed

- The skill now also triggers on the Turkish Search Console labels, such as "Tarandı: Şu anda dizine eklenmiş değil" and "Yönlendirmeli sayfa" (#18)

## [1.1.0] - 2026-10-24

### Added

- Diagnostic check C11 reads a Cloudflare zone's AI Training policy and fails when it also blocks Googlebot, Bingbot and Applebot (#14)
- Eval suite for `claude plugin eval`: triggering in English and Turkish, the three core rules, brand-only scope, and a mocked GeoDaddy run (#15)

### Fixed

- Dependabot advice now covers npm 12 and pnpm 11–12, and warns that two-document pnpm 12 lockfiles get no security alerts (#13)
- Corrected the CodeQL action pin, Socket's free-plan seats, Bing's submission-quota quote and the ChatGPT URL; narrowed the `rel="me"` claim to the fediverse profile link it verifies (#13)
- Cloudflare AI bot advice now says Training = Block also blocks Googlebot and recommends Disallow AI Training instead (#14)

## [1.0.0] - 2026-10-14

### Changed

- **`web-launcher` is renamed to `site-triage`.** BREAKING: install with
  `/plugin install site-triage@voyvodka` and run `/site-triage`. Claude Code 2.1.193+ rewrites
  `enabledPlugins` automatically; expect one `plugin-cache-miss` and a reinstall. No content changed (#11)

## [0.4.0] - 2026-10-14

### Added

- **AI-search visibility reports.** Bing Webmaster Tools' AI Performance and Search Console's
  Generative AI performance report are covered, with a first check for zero AI impressions (`04`,
  `15`, `16`) (#10)
- Release-age gates for npm, pnpm, Bun and Yarn, and npm 12's blocking of dependency install
  scripts unless `allowScripts` allows them (`13`) (#10)
- Cloudflare's AI bot policies (Search, Agent, Training), Bot Preference Sync and the managed
  robots.txt `use=reference` line (`06`, `08`, C2 in `14`) (#10)
- User-triggered fetchers such as ChatGPT-User are no longer listed as robots.txt controls;
  Meta-WebIndexer, Amzn-SearchBot and OAI-AdsBot are added (`03`, `15`) (#10)
- The live probes in `08`, `09` and `11` print a verdict for every check, including
  `000`/`NO RESPONSE` and `MISSING:` lines (#10)
- `08` covers Workers Builds, `wrangler-action` v4, Worker Previews, the `cf` CLI beta, cache
  Invalidate, redirect status codes per mechanism, and an `http://` probe (#10)

### Changed

- **Content re-verified on 2026-10-14; review due 2026-12-13.** Claims that could not be re-read
  keep their older stamp or a ⚠️ (#10)
- Search Console's reason table (`16`) uses Google's current labels and adds the missing reasons,
  including Redirect error, Server error (5xx), 401, 403, Duplicate without user-selected canonical,
  Discovered – currently not indexed, and the warnings "Indexed, though blocked by robots.txt" and
  "Page indexed without content" (#10)
- Google's published timings for crawling after a request and for duplicate clusters replace
  "Google publishes no timing" (#10)
- `07` covers satori 0.56.1's breaking layout changes: `@vercel/og` 1.0.3 still runs satori
  0.33.5, direct satori does not (#10)
- `06` covers isitagentready's 22 checks and API, and scopes the plugin to four of its signals (#10)
- GitHub Actions guidance pins every action by SHA and covers the workflow lockfile; the `13`
  §13.11 pin check reads more ref formats and ends in an OK/FAIL line (#10)
- Dependabot's default 3-day cooldown and per-ecosystem limits are documented, and that pnpm 12 and
  npm 12 fall outside its documented versions (`13`) (#10)
- Versions re-resolved on 2026-10-14: wrangler `4.151.0`, satori `0.56.1`, svelte-sitemap
  `4.1.2`, `setup-node` v7.1.0, `codeql-action` v4.38.3, `pnpm/setup` v3.1.1, pnpm `12.11.2`,
  TruffleHog `v3.99.2`, Syft `v1.54.1` (#10)
- `08` and `13` match current vendor docs on Pages versus Workers, `--use-keyring`, Automatic
  SSL/TLS, Secret Protection, Node 20 runners and npm trusted publishing (#10)
- README leads with the one-step install, `/plugin install web-launcher --marketplace
  voyvodka/claude-plugins` (Claude Code 2.1.275 or later) (#10)

### Fixed

- **SVG logos are allowed** for `Organization.logo`; Search favicons still need an ICO (`01`,
  `03`, `10`) (#10)
- `12` and `16` list the Search Console API's other writes (`sitemaps.delete`, `sites.add`,
  `sites.delete`), which the plugin never calls (#10)
- Web Bot Auth uses the correct directory media type and a signed response; the advice to publish
  an empty key set is withdrawn (`06`, `09`, `13`, `SKILL.md`) (#10)
- The baseline `Permissions-Policy` no longer ships the deprecated `browsing-topics=()` (`08`) (#10)
- The Markdown-for-Agents middleware no longer sets the dropped `X-Markdown-Tokens` header and adds
  `Vary: Accept` (`06`) (#10)
- `llms.txt` is linked with `rel="describedby"`, not `alternate` (`03`, `06`, `08`) (#10)
- A single trailing-slash redirect reports as "Page with redirect", not "Redirect error", and
  Googlebot follows up to ten hops (`09`, `14`, `SKILL.md`) (#10)
- The SoftwareApplication template is marked ineligible for the rich result without
  `aggregateRating` or `review`, which must never be invented (`03`, `09`) (#10)
- `security.txt` `Expires` is under a year, per RFC 9116, and the sitemap template drops
  `<changefreq>` and `<priority>` (`03`) (#10)
- 302/307 are a weak canonical signal, not none (`14`); `sizes` on `<link rel=icon>` is optional
  (`01`); theme-color applies only to installed web apps in desktop Chrome and Safari 26 (`01`,
  `02`, `03`) (#10)

## [0.3.3] - 2026-09-25

### Added

- README: what to do when GeoDaddy fails to connect, including `MCP_TIMEOUT` for the slow first
  `npx` start and a failed analyzer download that breaks only `analyze_url` (#9)

### Changed

- Versions re-resolved on 2026-09-25: satori `0.33.5`, `@vercel/og` `1.0.3`, `astro-og-canvas`
  `0.13.2`, `@astrojs/sitemap` `3.7.4`, wrangler `4.140.0`, Lighthouse `13.5.0`, `codeql-action`
  `v4.38.2`, TruffleHog `v3.97.9`, Syft `v1.52.0`, CycloneDX spec `1.7.2` (#9)
- **pnpm 12 in `13-dependency-security.md`.** The example pins the `pnpm/action-setup` `v6.1.0`
  SHA with `version: 12`, and notes that `pnpm/setup` `v3` installs pnpm 11+ only and runs
  `pnpm install` by default (#9)
- `11` lists all seven Lighthouse 13.5.0 Agentic Browsing audits, including the new `ard-schema`
  (`ai-catalog.json`) audit (#9)
- `06` names AIPREF's provisional `ai-use` category (`draft-ietf-aipref-vocab-08`) as the
  counterpart to `Content-Signal`'s `ai-input` (#9)

### Removed

- Every unsourced indexing and logo timeline in `10` and `12`; they now say "days to weeks,
  depending on crawl frequency" and point to Search Console (#9)

### Fixed

- **C1 passes a correct `404`.** A redirect ending anywhere but `200` fails, a `5xx` fails, and the
  OK line counts how many probes redirected (#9)
- **C3 requires consolidation:** exactly one variant may answer `200`; the others must 301/308 into
  it (#9)
- `09`'s action-pin check now runs `13.11` check 4 (#9)
- The baseline CSP no longer carries `script-src 'unsafe-inline'` (#9)
- **`SKILL.md`'s always-loaded pitfalls match `08`**: no unconditional SPA fallback, no unsourced
  field observations, and a zone rule instead of a Worker redirect (#9)
- `08`'s Worker-redirect variant no longer hardcodes the SPA fallback or expects random paths to
  answer `200`, and `11.1` no longer tests www→apex only on a random path (#9)
- `09` and `11` take the probe address from DNS instead of a hardcoded Cloudflare IP (#9)
- **`15`'s citation check resolves each token to its governing robots.txt group** and now sees a
  `Disallow` under `User-agent: *`; GeoDaddy's training-crawler count is corrected to five (#9)
- `16` maps "Blocked by robots.txt" to `robotsTxtState` and `pageFetchState` instead of the
  retired `indexingState: BLOCKED_BY_ROBOTS_TXT` (#9)
- `13.11` no longer runs `yarn outdated` on Yarn Berry, and the `13.3` workflow SHA-pins its
  third-party actions (#9)
- `06` no longer calls `sitemap` and `security-txt` IANA-registered or recommends the empty JWKS
  placeholder, and points to `14` C2 for the live-vs-repo diff (#9)
- `Content-Signal` and the empty JWKS placeholder are intent-only everywhere, no longer proposed
  as fixes or rated 🟡 (`09`, `13.11`) (#9)
- `mask-icon` is gone everywhere, and `02` and `03` include the `favicon.ico` that `01` requires (#9)
- `02` no longer states as verified two iOS claims that lack a primary source (#9)
- `05`'s orphan check no longer reports every page as an orphan (#9)
- `11` drops retired Lighthouse font-size and tap-target audits and counts the WebMCP audits
  correctly (#9)
- `03`'s humans.txt template and `13`'s examples no longer carry a real project's stack or a real
  timezone (#9)
- `01`'s emoji search no longer uses `grep -P`, so it works with macOS grep (#9)
- `14`: C2 prints a result on success, C5 handles a sitemap index, and C6/C9 match tags whose
  attributes come in either order (#9)
- `03`'s `llms.txt` claim cites Google's documentation update and marks the crawler-traffic claim
  as secondary (#9)
- `SKILL.md` no longer runs the Mode-B-only live probe in Mode A, counts 15 validators, and leads
  its description with the trigger keywords (#9)

## [0.3.2] - 2026-09-08

### Fixed

- The 0.3.0 and 0.3.1 entries in this changelog no longer list the same fixes twice under two
  `### Fixed` headings (#8)

## [0.3.1] - 2026-08-28

### Fixed

- **C4 and C7 no longer pass an unreachable origin**: both detect the `000` sentinel first and
  print `?  not checked`.
- **`13-dependency-security.md` runs one audit tool**: the Mode B sweep picks the package manager
  from the lockfile, with `bun` and `yarn` branches, instead of `pnpm audit || npm audit`.
- The `@vercel/og` row in `07-og-satori.md` says `1.0.2` (published 2026-08-24, pinning
  `satori@0.33.3`), matching the prose.
- The claim that Workers has no "deployment finished" event is marked partly verified; the advice
  to add a step after `wrangler deploy` is unchanged.

## [0.3.0] - 2026-08-28

### Changed

- `16-search-console.md` defaults to the `webmasters.readonly` scope, widening only when the user
  asks and confirms the sitemap URL, and states it is a procedure, not client code.
- `14-diagnostic-checks.md` warns that C5, C7 and C9 request URLs taken from the audited site's
  content.

### Fixed

- **Diagnostic checks no longer report a skipped or failed run as healthy** (`14`): C1 passes only
  a final `200` and flags a host that never answered, C5 and C7 flag zero URLs read, and C9 prints a
  counted OK line.
- **The baseline `wrangler.jsonc` no longer ships an SPA fallback to every site**;
  `not_found_handling: "single-page-application"` now depends on the site shape.
- `03`'s meta template uses raster images for `apple-touch-icon` and `Organization.logo`, matching
  `01` and `10`.
- **The checks run in a POSIX shell**: every block in `14`, `09` and `11` passes `dash -n` as well
  as `bash -n`.
- **Audits run exactly one scanner**: `pnpm audit … || npm audit …` is replaced with
  `packageManager`-then-lockfile detection, `bun` included.
- `09-audit-workflow.md` no longer says "Commit logically"; commit, push, deploy, cache purge,
  sitemap submit and DNS changes each need their own named approval.
- **`15-geo-measurement.md` classifies `ClaudeBot` as a training crawler**, explains the
  `GoogleOther` check GeoDaddy runs, and adds a `curl` check against the tokens that decide
  citation.
- `10-brand-serp.md`'s canned user message no longer reports "Requested indexing via GSC" as done.
- `SKILL.md`'s Mode C stops at step 3 instead of running a full-scope scan.
- `08-cloudflare-deploy.md` no longer justifies CSP `'unsafe-inline'` by inline JSON-LD.
- `01-brand-application.md` matches the icons its `site.webmanifest` references, and its
  verification checklist uses per-category placeholder searches.
- **`og:url` is set per route**: `03`'s meta template no longer hardcodes the site root, `05` lists
  it among per-route overrides, and `03` says when to load `05`.
- `06-agent-ready.md`'s section header no longer says to "ship the top two always".
- `02-coming-soon-scaffold.md`'s skeleton loads all three font families its typography section
  specifies.
- `11-validation-toolkit.md` requests reindexing once per URL per content change, not on every
  meaningful change.
- `12-indexing.md` describes IndexNow automation as a deploy-pipeline step, not a "wrangler deploy
  event".
- `13-dependency-security.md` says how to choose when a repo runs both Dependabot and Renovate, and
  that deleting the config alone does not stop Renovate.

## [0.2.0] - 2026-08-28

### Changed

- `.mcp.json` pins `geodaddy-mcp@0.2.2` instead of running the registry's `latest`.
- Version claims refreshed on 2026-08-28: satori `0.29.0` → `0.33.4`, `codeql-action` →
  `v4.37.9`, TruffleHog → `v3.97.1`, Syft → `v1.51.1`, pnpm → `11.24.0`; satori's CSS-support
  claims are marked not re-verified.

### Fixed

- **Two action pins in `13-dependency-security.md` resolve**: `github/codeql-action` v4 and
  `pnpm/action-setup` v6 point at real commits, and the file gives a one-step resolution command.
- **`06-agent-ready.md` reports AIPREF status correctly**: `draft-ietf-aipref-attach` is live as
  `-05` until 2027-02-20, `vocab` is at `-07`, and `Content-Usage` stays intent-only.
- `$schema` added to `plugin.json`, pointing at the SchemaStore entry.

[Unreleased]: https://github.com/voyvodka/site-triage/compare/v1.4.1...HEAD
[1.4.1]: https://github.com/voyvodka/site-triage/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/voyvodka/site-triage/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/voyvodka/site-triage/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/voyvodka/site-triage/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/voyvodka/site-triage/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/voyvodka/site-triage/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/voyvodka/site-triage/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/voyvodka/site-triage/compare/v0.4.0...v1.0.0
[0.4.0]: https://github.com/voyvodka/site-triage/compare/v0.3.3...v0.4.0
[0.3.3]: https://github.com/voyvodka/site-triage/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/voyvodka/site-triage/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/voyvodka/site-triage/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/voyvodka/site-triage/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/voyvodka/site-triage/releases/tag/v0.2.0
