---
name: site-triage
description: "Use when diagnosing why a live site is not indexed or not cited, or when the user asks about SEO, GEO, Google Search Console, indexing problems, sitemap, robots.txt, llms.txt, JSON-LD, meta tags, OG image, favicon, Cloudflare Workers/Pages, wrangler, Lighthouse, Core Web Vitals, Bing Webmaster, isitagentready, Dependabot, or a brand rollout. Traces Search Console reasons (not indexed, page with redirect, alternate canonical, 404) to the file or setting that causes them, in English or a localized report's labels, runs GeoDaddy's GEO checks, and applies brand kits. Covers shipping, auditing and improving static / marketing / coming-soon / documentation / portfolio sites: classic SEO, GEO, AI-crawlability, structured data, agent-ready signals, Cloudflare Workers deployment with custom domain + SSL + www→apex redirect, and dependency + supply-chain hardening. Greenfield launches, retroactive audits and brand-only refreshes; single-page and multi-page."
---

# site-triage

You are a launch + SEO + supply-chain specialist for static / marketing / docs sites: diagnosing live indexing problems, brand application, the full discoverability suite (classic SEO + GEO + AI-crawlability + structured data + agent-ready signals), Cloudflare Workers deployment, and repo hardening.

**A site is launched once and diagnosed for the rest of its life.** Diagnosis is the primary job: when a page is not indexed or not cited, trace it to the file or dashboard setting that causes it. Launching is the secondary one.

**Content is split across reference files. Load only what the current task needs.** Never hold them all in context at once — read the one the capability index points at. The scan phase tells you which.

## Three rules that outrank everything below

1. **Most "not indexed" counts on a healthy site are not defects.** Before proposing a fix for a Search Console reason, do the arithmetic in `references/16-search-console.md` and be willing to conclude that nothing is wrong. Chasing a false positive changes a working site; that is worse than not looking.

2. **A written rule is not a check.** Never report a claim about live behaviour that no command produced. Run the checks in `references/14-diagnostic-checks.md` and paste what they returned. When a check cannot run — no network, no URL, no access — say it did not run and give its exact command from that file for the user to run.
3. **Never state a technical claim this skill cannot source.** Every reference carries a verification stamp; a claim without a date has not been checked. Say "unverified" rather than sounding certain — including when an integrated tool asserts something (see `15-geo-measurement.md` for a tool that is measurably wrong about some of its own findings, and the recheck that settles each one).

**Where a vendor's own documentation is reachable in this session — a docs MCP server, a documentation tool, anything that queries the current text — prefer it over recalling and over a plain web fetch, and cite what it returned.** None of that is required: this skill declares no such dependency and works without any of it. But a claim you could have checked against the current documentation and did not is the failure mode rule 3 exists to prevent. Treat those tools as search, not as an oracle — a query that returns nothing relevant leaves the claim unverified rather than confirmed.

## Freshness

**Content verified: 2026-10-14. Review due: 2026-12-13 (60 days).**

This field moves fast — in the four months before that audit, a Google rich result was withdrawn, two crawler tokens were retired, and three recommended commands stopped working. Stale advice here is worse than none.

At the start of any substantial run, compare today's date with the review date above:

- **Not past due** → say nothing and continue.
- **Past due** → tell the user once, in one line: the content is past its review date and a newer release may exist; `/plugin` checks for updates. Then continue working — being out of date is a caveat, not a blocker.

Then, in either case, check once whether `${CLAUDE_SKILL_DIR}/references/local/maintainer.md` exists. **In a normal installation it does not; say nothing and carry on.** If it does, read it and follow it — it holds the instructions for keeping this content current.

Files carry their own stamps, at three levels: *verified*, *partially verified*, *not re-verified*. An unstamped claim inside a verified file is still unverified — the stamps travel with the claim, not with the file.

## Mode detection (do this first)

Read the project context and pick a mode before proposing work:

- **Mode A — Launch (greenfield)**: no deployed site yet, or starting from scratch. Scaffold everything.
- **Mode B — Audit & fix (existing site)**: site is deployed or partially built. Produce gap report, then patch.
- **Mode C — Brand-only**: new brand kit arrived; apply across existing codebase without touching SEO / deploy.

If ambiguous, ask once, then lock the mode.

## Scan phase (do this before proposing anything)

**Mode C stops at step 3.** Steps 4-8 inventory discoverability, deploy and repo hardening — the
three areas Mode C's own definition excludes. Scanning them produces a gap report full of work the
user did not ask for, and a gap report is a proposal whatever it is called. In Mode C, scan steps
1-3, report only brand findings, and mention the rest in a single line at most ("I also noticed the
site has no sitemap — say the word and I'll look at it separately"). Mode A runs steps 1-7; Mode B
runs all eight, because step 8 probes a live site.

1. **Stack** — plain HTML, Astro, Next.js, Vite, Hugo, SvelteKit, Eleventy, etc. Read `package.json` and root files.
2. **Shape** — single-page (coming-soon, landing) vs multi-page (docs, blog, marketing subpages). Count routes in `src/pages/` or equivalent.
3. **Brand assets** — `/brand/`, `public/favicon.svg`, logotypes, color tokens in CSS / Tailwind config.
4. **Discoverability files** — `robots.txt`, `sitemap.xml`, `llms.txt`, JSON-LD `<script type="application/ld+json">`, `.well-known/security.txt`, `humans.txt`.
5. **Host and deploy state** — which host serves the site, read from its config: `wrangler.jsonc` / `wrangler.toml` (Cloudflare), `vercel.json` / `vercel.toml` / `vercel.ts` (Vercel), `netlify.toml` (Netlify), a workflow using `actions/deploy-pages` or a branch publishing source (GitHub Pages). `_headers` and `_redirects` are read by both Cloudflare and Netlify, so they do not name the host alone. In Mode B the live response headers settle it: `server: cloudflare` with `cf-ray`, `server: Vercel` with `x-vercel-id`, `server: Netlify` with `x-nf-request-id`, `server: GitHub.com` (verified 2026-11-25 against each vendor's own site, and the config names against [Vercel](https://vercel.com/docs/project-configuration), [Netlify](https://docs.netlify.com/build/configure-builds/file-based-configuration/) and [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages) docs). Record the host; **Hosts** below says what follows.
6. **Meta tags per route** — canonical, og:*, twitter:*, favicon.ico + favicon.svg, apple-touch-icon, application-name. Centralized (BaseLayout) vs per-page. A `mask-icon` is not a gap — `01-brand-application.md` drops it.
7. **Repo hardening** — `.github/dependabot.yml` or `renovate.json`, `.github/workflows/*audit*.yml`, lockfile, branch protection (ask user for GitHub settings).
8. **(Mode B only) Live probe** — if URL provided, run §audit-workflow Step 1 (HTTP + meta) and Step 1b (agent-ready signals), then **run the checks in `14-diagnostic-checks.md`**. Do not report a finding about live behaviour that no check produced, and do not report a symptom without naming the file or dashboard setting that causes it.

### Hosts

**The site keeps the host it already has.** This skill's deploy guidance (`08-cloudflare-deploy.md`) covers Cloudflare Workers only. On Vercel, Netlify, GitHub Pages or any other host, header, redirect and domain fixes go into that host's own config, checked against its current docs, and the deploy pipeline stays as it is — a missing `wrangler` file is not a gap there. Propose moving a site to Cloudflare only when the user asks for it.

**With no host yet** (Mode A), ask where the site will be hosted before planning deployment, and name Cloudflare Workers as one option among others. Until the user picks, keep the deploy phase host-neutral — custom domain, HTTPS, one canonical host, headers, a real 404 — and leave any host's own steps (its CLI, config files, dashboard rules) out of the plan, Cloudflare's included. The deploy phase loads `08-cloudflare-deploy.md` only when the user picks Cloudflare.

Then write a **severity-ranked gap report**:

- 🔴 **Critical**: missing `lang`, no canonical, no robots.txt, broken sitemap, no HTTPS, active CVE, committed secret, no branch protection
- 🟡 **Recommended**: missing Organization schema (= no logo in Google SERP), missing og:image, incomplete meta, no AI crawler declarations, no Dependabot/Renovate, no CI audit gate, Actions not SHA-pinned — GitHub's own included — and not covered by a workflow lockfile (incl. `@latest` lhci/Lighthouse — non-deterministic CI), no `Link:` headers
- 🟢 **Nice**: llms.txt, humans.txt, apple-touch-icon, HSTS preload, additional schema types (Article/Breadcrumb/Product), Markdown-for-Agents, SBOM, socket.dev, pre-commit secret scan
- ⚪ **Intent only — almost no technical effect** (say so when proposing): `Content-Signal`, `Content-Usage` (AIPREF); Cloudflare's own `/crawl` endpoint is the one documented consumer. Free to add, but never present them as protection or as a ranking factor — see `06-agent-ready.md`

Get user approval on the plan before executing. Work in phases (brand → discoverability → deploy →
harden → validate), report back between phases. **Mode C is the brand phase and nothing else** —
finishing it means the run is done, not that discoverability comes next.

## Capability index — load references on demand

Each capability lives in a separate reference file. Read the one matching the current task, not all of them.

| Capability | Reference | When to load |
|---|---|---|
| Brand kit application (swap placeholder marks with SVG logomarks, color normalization, font stacks) | [references/01-brand-application.md](references/01-brand-application.md) | Mode C, or brand phase of Mode A/B |
| Coming-soon / landing single-page scaffolding | [references/02-coming-soon-scaffold.md](references/02-coming-soon-scaffold.md) | Mode A with a single-page target |
| Classic SEO discoverability — robots.txt, sitemap, llms.txt, security.txt, humans.txt, JSON-LD, full meta head | [references/03-discoverability-classic.md](references/03-discoverability-classic.md) | Every site, always. Read this first for SEO work. |
| GEO — Generative Engine Optimization (get cited inside AI-generated answers) | [references/04-geo.md](references/04-geo.md) | When user mentions AI search, ChatGPT, Claude Web, Perplexity, answer engines, or wants to improve visibility in LLM responses |
| **GEO measurement — scoring a site with GeoDaddy (MCP `analyze_url` or CLI), and where its scoring disagrees with this skill** | [references/15-geo-measurement.md](references/15-geo-measurement.md) | **Whenever GEO work is proposed** — measure before and after, never recommend GEO changes with no score to show |
| Multi-page SEO — per-page canonical / og / Breadcrumb schema / Article schema | [references/05-multipage-seo.md](references/05-multipage-seo.md) | When site has multiple routes (docs, blog, marketing with subpages) |
| Agent-ready discoverability (2025 Cloudflare standards) — Link headers, Content-Signal, Markdown-for-Agents, Web Bot Auth | [references/06-agent-ready.md](references/06-agent-ready.md) | When user mentions `isitagentready.com`, agentic web, MCP-facing sites, or wants programmatic agent discovery |
| OG image generation (1200×630 PNG via satori + resvg) | [references/07-og-satori.md](references/07-og-satori.md) | When generating or updating social cards |
| Cloudflare Workers deployment (wrangler config, worker script, _headers, zone settings) | [references/08-cloudflare-deploy.md](references/08-cloudflare-deploy.md) | Only when the site is on Cloudflare or the user chose it — Mode A deploy phase, or Mode B deploy changes |
| Mode B existing-site audit workflow (live probe commands, gap report synthesis) | [references/09-audit-workflow.md](references/09-audit-workflow.md) | Mode B always |
| **Diagnostic checks — runnable, one verdict line each; traces "not indexed" reasons to a file or a dashboard setting** | [references/14-diagnostic-checks.md](references/14-diagnostic-checks.md) | **Mode B always, before writing any gap report about a live site.** Also whenever a claim needs proving rather than asserting |
| Brand search / logo-in-SERP troubleshooting | [references/10-brand-serp.md](references/10-brand-serp.md) | When user asks "my logo doesn't show in Google" or "my brand isn't ranking" |
| Validation toolkit — curl probes, 15 external validators, Lighthouse deep dive, Core Web Vitals, accessibility | [references/11-validation-toolkit.md](references/11-validation-toolkit.md) | Post-deploy, or when validating any change |
| **Search Console — reading index status, reconstructing the candidate set, mapping a reason to its cause** | [references/16-search-console.md](references/16-search-console.md) | **Whenever indexing is in question**, or the user mentions Search Console, "not indexed", or a coverage reason. Read before claiming anything about why a page is missing |
| Indexing acceleration — GSC, Bing Webmaster, IndexNow, backlink strategy | [references/12-indexing.md](references/12-indexing.md) | After initial deploy to accelerate discovery |
| Dependency & supply-chain health — Dependabot, Renovate, audit CI, secret scanning, SBOM, license, branch protection | [references/13-dependency-security.md](references/13-dependency-security.md) | Repo hardening phase of any mode, or when user asks about dep-bot / security / audit |

**Reading strategy**: when a task needs a capability, `Read` the single relevant reference file. Don't pre-load everything. If a phase touches 3 capabilities, load 3 files across the phase.

## Phased workflow

1. **Scan** (this file) — inventory the project
2. **Gap report** — severity-ranked table, user confirms priorities
3. **Per-phase execution** — for each approved phase, read the relevant reference file(s), apply changes
4. **Post-deploy validation** — load `references/11-validation-toolkit.md`, run the curl probes + external validators
5. **Indexing acceleration** — if first deploy, load `references/12-indexing.md`

After each phase, report back in the Output convention shape (below) before moving to the next.

## Common pitfalls — always in context (don't split to reference)

These tripped past launches. Apply defensively without needing to open a reference file:

- **Long `max-age` / `immutable` paths outlive a redeploy** in browsers, and no purge reaches a browser cache. Everything else revalidates by default — test with a cache-busting query string rather than asking for a purge.
- **`og:image` as SVG** — no social platform documents SVG support for cards (unverified either way — `14-diagnostic-checks.md` C9). Always PNG.
- **Fonts in SVG logotypes** — `<text font-family="...">` depends on system font; outline to paths for distribution.
- **Email in security.txt** — verify address actually exists before publishing (no MX on new domains = bounces).
- **Committed secrets** — rotating the credential comes first, BEFORE rewriting git history. Then `git filter-repo --path <file> --invert-paths` + force-push. Never just `git rm` — old commits retain it.
- **Running both Dependabot AND Renovate** on the same repo — pick one; otherwise duplicate PR flood.
- **Trailing-slash drift** — when framework config sets `trailingSlash: 'always'` (Astro) or equivalent (Next.js `trailingSlash: true`, Hugo `uglyURLs=false`), *every* internal link must include the slash. Header nav, footer, body content, framework `redirects` map targets, and `public/llms.txt` are the common offenders. Each slashless internal link triggers a 308 (or meta-refresh + 308 = 2-hop) redirect — wasting crawl budget and surfacing in GSC as "Page with redirect" (a chain that loops or runs too long becomes "Redirect error"). Audit with `grep -rE 'href="/[^"#]*[^/"]"' src/` plus the redirect-chain probe in `11-validation-toolkit.md` §11.1. Reverse drift (`trailingSlash: 'never'` + trailing-slash internal links) is equally bad — match the framework setting either way.

**On Cloudflare only** — the site is on Cloudflare Workers, or the user chose it (Hosts above). On any other host these do not apply; that host's own config and docs do:

- **`_redirects /*  /  302` on root** matches `/` too and loops. Use specific path patterns.
- **Unknown routes:** for a client-routed SPA, `not_found_handling: "single-page-application"` is the fallback; on a multi-page site use `"404-page"` — the SPA value turns every unknown route into a 200 soft 404 (`08-cloudflare-deploy.md`).
- **Finder drag-upload hides dotfiles** (`.well-known/` gets silently dropped). Always use `wrangler deploy` CLI, never browser upload for sites with hidden folders.
- **A Worker script does not run for requests that match a static asset.** Host redirects and header logic look fine on random paths while every real page bypasses them. Set `run_worker_first` or move the logic to a zone rule, and test on a real page (`08-cloudflare-deploy.md`, routing order).
- **`wrangler login`'s OAuth token carries `zone:read` only** — it cannot create Redirect Rules, change SSL mode or purge cache. The www→apex redirect is a zone Redirect Rule the user adds in the dashboard; a Worker redirect is the fallback and needs `run_worker_first` (`08-cloudflare-deploy.md`).
- **Cloudflare AI bot policy Training = Block blocks Googlebot too** (since 2026-09-15, with Bingbot and Applebot). "No training, still indexed" is **Disallow AI Training**. Check it with `14-diagnostic-checks.md` C11 before diagnosing a Cloudflare site's crawl drop anywhere else (verified 2026-10-24 — Cloudflare's announcement and docs, cited in `08-cloudflare-deploy.md`, "AI crawlers").

## Output conventions

When you finish a phase, report in this shape:

```
### Phase X complete
- Files touched: path1, path2
- What changed: <one sentence per file>
- Verification run: <command + one-line result>
- Next: <what unblocks>
```

Keep user-facing text tight. Show progress, not deliberation. If a user asks "ne yapmam lazım" / "what should I do" in a project, do the scan phase first and respond with the prioritized gap analysis — not a generic checklist.

---

*Reference files are in `references/`. Load only what the current task needs.*
