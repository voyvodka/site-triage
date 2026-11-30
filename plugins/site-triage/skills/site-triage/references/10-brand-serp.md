# Brand search / logo-in-SERP troubleshooting

*Loaded by `site-triage` SKILL when user asks "my logo doesn't show in Google" or "my brand isn't ranking #1".*

> **Verified 2026-10-14 · review by 2026-12-13.** Claims that can rot carry their own date and
> source inline. A claim without one has not been checked — treat it as unverified, not as fact.
>
> Google publishes no timings for the signals in this file — logo, brand rank, sitelinks, rich
> snippets — so this file quotes none for them. The one exception is a site that moved domains:
> Google gives a general range for its results switching to the new URLs, quoted in "A site that
> moved domains" below. Apart from that, its only published ranges are for crawling after a request,
> for canonical clusters, and for Validate Fix in Search Console (*"typically takes up to about two
> weeks"*) — all three in `12-indexing.md`, "Realistic timeline"; do not stretch them to cover a
> logo. Tell the user "days to weeks, depending on how often the site is crawled" and point
> at Search Console for the actual signal — the same rule as `09-audit-workflow.md` Step 6.

## Reality check (set expectations honestly before promising anything)

| Signal | How to provide | What gates the timing |
|---|---|---|
| Organization logo in Knowledge Panel / SERP | `Organization` schema with absolute `logo` URL (≥112×112 px, in a format Google Images supports — PNG or SVG both qualify) | Google re-crawling the page that carries the markup |
| Brand query rank #1 | Indexed + canonical + `sameAs` profile linking + external backlinks | Domain age and competing sites on the same name — not configuration. After a domain move, the move settling first (below) |
| Sitelinks (sub-page list below main result) | Clear site structure + sitemap + strong internal linking + age | Google's own choice; no markup requests them |
| Rich snippets (Product, Review, Article, Event) | Corresponding schema.org type on the page + valid content | Re-crawl, then Google's eligibility decision |

**Key lesson**: brand query ranking is a TIME problem, not a configuration problem. A 1-day-old domain can't out-rank a 10-year-old authoritative site on brand queries — even with perfect SEO. Set honest user expectations. A site that moved from an older domain is not a 1-day-old domain: read "A site that moved domains" before quoting domain age.

## A site that moved domains

When the brand changed its domain and the old one now redirects, a weak brand query on the new
domain is first a question about the move, not about domain age. Verified 2026-11-30 against
Google's [Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
(last updated 2026-08-20) and the [Change of Address tool](https://support.google.com/webmasters/answer/9370220)
help page (no date shown):

- **Timing.** *"Expect temporary fluctuation in site ranking during the move."* And, on results
  switching: *"for medium-sized websites, it can take a few weeks or more for Google to gradually
  start showing the new URLs instead of the old ones (and for larger sites, even longer)."* Measure from the day the redirects went live, not from the new domain's registration date.
- **Signals carry over through the redirects.** *"301 and other permanent redirects don't cause a
  loss in PageRank."* That only holds when the redirects are right, so verify them first with
  `14-diagnostic-checks.md` C3 in domain-move mode: every variant of the old domain, every hop
  permanent, each old page landing on its own new page.
- **Change of Address in Search Console.** Prerequisites: *"Implement a 301 redirect from your old
  homepage to your new homepage"*, and *"You must be an owner of both the old and new properties
  in Search Console"*, and *"You must use the same Google account to manage both properties."* The
  tool works only on domain-level properties. Google's site-move page asks
  for it *"for all verified variants of the old domain (including subdomains and www/non-www
  versions)"*. Submitting it is a manual action in the Search Console UI; the Search Console API
  has no resource for it (`16-search-console.md` lists the four it has) — tell the user, and do not report it as done unless they confirm it.
  Once submitted, Search Console shows the move notice: *"You will see these notifications for 180
  days."*
- **How long to keep the redirects.** The two pages differ: the site-move guide says *"generally at
  least 1 year"*, the Change of Address page *"at least 180 days--longer if you still see any
  traffic to them from Google Search"*. Recommend the longer one.
- **The new domain carries the identity.** Point `Organization.sameAs` and `url` on the new domain
  at the profiles, and update the profiles' own website links to the new domain (tactic #2 below).
  Google states no timing for this.
- ⚠️ **Platform pages that took the new name at the same time** — an app-store listing, social
  profiles — can hold the first page for the brand query while the move settles. That is an
  observation from a real move, not something Google documents. Look at who holds the first page:
  if it is the brand's own profiles, they are on the brand's side; link them from the site and in
  `sameAs` rather than treating them as competitors.

Tell the user the range Google gives (*"a few weeks or more"* for a medium-sized site, longer for
a large one), set a dated re-check — the brand query and Search Console's Performance report two and
four weeks after the redirects went live — and say what was verified (C3 output) and what is
waiting on Google.

## Acceleration tactics (all legitimate)

1. **GSC URL Inspection → "Request Indexing"** on top 3-5 URLs (not just homepage). See `12-indexing.md`.

2. **`Organization.sameAs` completeness** — list every profile you own:
   ```json
   "sameAs": [
     "https://github.com/USER",
     "https://twitter.com/USER",
     "https://x.com/USER",
     "https://linkedin.com/in/USER",
     "https://bsky.app/profile/USER.bsky.social",
     "https://mastodon.social/@USER",
     "https://www.producthunt.com/@USER",
     "https://discord.gg/INVITE_CODE"
   ]
   ```
   Google uses this to consolidate entity identity.

3. **Logo hygiene** — Google's stated requirements, verified 2026-10-14
   ([Google — Organization structured data, `logo`](https://developers.google.com/search/docs/appearance/structured-data/organization);
   the old `/structured-data/logo` page now redirects there):
   - **Minimum 112×112 px.** That is the documented floor, not a target — go larger.
   - **The image URL must be crawlable and indexable.** A logo behind a `Disallow` or a `noindex`
     header is the most common reason a correct-looking `Organization` block renders nothing.
   - **Format must be one Google Images supports**: BMP, GIF, JPEG, PNG, WebP, SVG, AVIF (verified
     2026-10-14 — [Google Images best practices](https://developers.google.com/search/docs/appearance/google-images)).
     SVG is therefore allowed. The templates in this skill ship PNG, which is equally valid; Google
     documents no preference between the two.
   - Absolute URL (`https://DOMAIN/logo.png`, not `/logo.png`).
   - Google also advises checking that the logo "looks how you intend it to look on a purely white
     background".
   - The Search *favicon* is a separate image whose format list has no SVG — keep an ICO or PNG
     there (`03-discoverability-classic.md`).

4. **Backlinks from authoritative sources**:
   - GitHub repo README prominently links to site with quality screenshot
   - Hacker News (Show HN), Product Hunt launch, relevant subreddit launch post
   - Personal site using `rel="me"` bidirectional link to brand site — verifies the profile link on the fediverse; no search effect is documented (`12-indexing.md`)

5. **Wikidata entry** (if notable) — feeds structured facts that Google's Knowledge Graph draws on.
   Takes weeks for curation. Do not call it the *strongest* entity signal — see `12-indexing.md`.

6. **Bing Webmaster Tools** — ⚠️ often said to be more permissive with new domains and faster to a first ranking than Google; no Bing source states it. See `12-indexing.md`.

7. **IndexNow protocol** (Amazon, Bing, Naver, Seznam.cz, Yandex, Yep — not Google) — notifies participants of URL changes immediately; crawling is still their call. Participant list and sources in `12-indexing.md`.

## Failure modes — diagnose first

Rule these out BEFORE blaming "time":

- **`Organization` schema missing** or `logo` URL is relative → no logo rendered, even months after index
- **Canonical conflict** — `/` and `/index.html` both indexed as separate URLs → Google confused, split rank signal. Fix with consistent `<link rel="canonical">`.
- **Staging `noindex` meta left in production** — grep for `<meta name="robots" content="noindex"` or missing meta with `noindex` baked into SSR
  ```bash
  curl -s https://DOMAIN/ | grep -E 'meta.*robots.*noindex'
  ```
- **`robots.txt` blocks Googlebot specifically** — check for `User-agent: Googlebot\nDisallow: /` leftover from staging config
- **No HTTPS redirect** — http:// and https:// indexed as duplicates, authority split. Fix with the host's HTTPS redirect setting (on Cloudflare, "Always Use HTTPS" = On).
- **Brand name collides with common word** — entity disambiguation (see `04-geo.md`)
- **Hreflang conflict** (multi-region sites) — wrong hreflang tags confuse Google's region targeting

## Specific diagnostic curl suite

```bash
# 1. JSON-LD present and parseable?
curl -sL https://DOMAIN/ | grep -A 50 'application/ld+json' | head -60

# 2. Organization schema present with absolute logo URL?
curl -sL https://DOMAIN/ | grep -A 30 '"@type": "Organization"'

# 3. Canonical consistent?
curl -sL https://DOMAIN/ | grep 'rel="canonical"'
curl -sL https://DOMAIN/index.html | grep 'rel="canonical"'  # should be same

# 4. noindex anywhere?
curl -sL https://DOMAIN/ | grep -E 'robots.*noindex'

# 5. robots.txt allows Googlebot?
curl -s https://DOMAIN/robots.txt | grep -iA 2 'googlebot'

# 6. HTTPS redirect?
curl -sI http://DOMAIN/ | head -3  # expect 301 → https://DOMAIN/
```

## What to tell the user

If brand query rank is a concern and the site is <6 weeks old (a site that moved from another domain
gets the move's own range and checks instead — "A site that moved domains" above):

**Every numbered line is a claim about work that was done — say only the ones you actually did.**
Requesting indexing in Search Console is a manual, authenticated UI action (Acceleration tactic #1);
unless you performed it in this session, line 3 is a false report, and a user who believes it will
not do it themselves. Drop any line you cannot point at, or rewrite it as the instruction it is
("next step for you: request indexing in Search Console").

> "Your site is freshly deployed. Google prioritizes older, authoritative sites first for any brand query — even yours. Here's what's in our control:
> 1. Organization schema is in place (the logo can show once Google re-crawls the page — typically days to weeks; Google publishes no timing)
> 2. I've applied sameAs with all your profile links (helps entity consolidation)
> 3. Indexing requested via GSC — *only if you did it; otherwise: "next step for you: request indexing in Search Console"*
> What's out of our direct control: time + backlinks. Each Hacker News / Product Hunt mention / authoritative backlink accelerates ranking. Google publishes no timing for this; Search Console will show when it happens."
