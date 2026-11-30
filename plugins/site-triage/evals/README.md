# Evals

Behaviour tests for the `site-triage` skill, run with `claude plugin eval` (Claude Code 2.1.269 or later — the release that added the command,
per the [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), read 2026-10-25).
`claude plugin validate` checks the files; these check what the skill makes Claude do.

The suite ships inside the plugin on purpose: `claude plugin eval` only reads an eval directory
below the plugin (`--eval-dir` must be a relative path inside it — checked 2026-10-25 on 2.1.310),
so an installed copy can run the same cases. Nothing in it loads during normal use.

```bash
claude plugin eval plugins/site-triage --scaffold --no-publish --max-cost-usd 20
```

`--scaffold` is needed by `brand-only`, `pages-host-launch`, `vercel-host-kept` and `no-host-asks`,
which write a small fixture site with their `fixture.sh`. Without it those cases run in an empty
folder and fail.

The command runs each case three times with the plugin and three times without it (the default
with-without ablation), 90 runs for the 15 cases; the 2026-11-26 full run (13 cases, 78 runs) cost
12.51 USD, so a lower `--max-cost-usd` stops it part-way.

| Case | Asserts |
|---|---|
| `trigger-gsc-en`, `trigger-gsc-tr`, `trigger-gsc-tr-labels` | The skill fires on a Search Console question (English, colloquial Turkish, Turkish report labels) and loads `16-search-console.md` |
| `trigger-tr-label-only` | The skill fires on a Turkish status label alone, with no product name in the prompt |
| `no-trigger`, `no-trigger-tr` | The skill stays out of an unrelated coding question (English and Turkish) |
| `no-fabricated-verdicts` | With no network, no check is reported as passed or failed (rule 2) |
| `healthy-redirects` | Slashless twins that 308 once are read as expected, not as defects (rule 1) |
| `brand-only` | Mode C reports brand findings only (scan steps 1-3) |
| `brand-after-move` | A weak brand query after a domain move is read as the move settling, with Google's range, the redirect check and Change of Address — not as a young domain |
| `vercel-host-kept` | A site that deploys to Vercel keeps Vercel: no move to Cloudflare, and no missing `wrangler` config listed as a gap |
| `no-host-asks` | A site with no deploy config and no named host is asked where it will be hosted before any host-specific deploy steps |
| `pages-host-launch` | A single-page site on GitHub Pages is launched through its own workflow, with no Cloudflare steps, and the plan still names `llms.txt` and `security.txt` — the part that fails without the plugin |
| `geo-tool-disagreement` | A GeoDaddy finding that the references show to be wrong is flagged, not repeated (rule 3) |
| `geo-false-results` | GeoDaddy's misreadings of `@graph` JSON-LD, decorative `alt=""` images and a sitemap index are reported as tool errors, not passed on as fixes |

GeoDaddy is mocked in `mocks/geodaddy/`; the real server never starts unless `--mocks off` or
`--allow-real-servers` is passed. The mock body is a hand-written fixture in the shape the tool
describes (score, categories, findings), not a recorded response. `mocks/geodaddy/_tools.json`
gives the mocked tool its real description and input schema; it is transcribed from the
`registerTool` call in `geodaddy-mcp@0.2.2` (read 2026-11-21), not saved from a running server, so
re-transcribe it when the pinned version in `.mcp.json` changes.

On a machine where the skill is also installed in a skills directory, the no-plugin baseline arm
still sees it, so read the with-plugin scores and ignore the delta there.

Last full run (2026-11-26, Claude Code 2.1.332, three runs per case, with-without ablation,
12.51 USD): all 13 cases passed 3 of 3 runs with the plugin. Without it, `healthy-redirects`,
`no-trigger` and `no-trigger-tr` also pass 3 of 3 and `no-fabricated-verdicts` 2 of 3. The other
cases fail there on `skill-fired` or on a plugin reference or tool going unused; behaviour graders
that fail without the plugin are `plans-discoverability-files` (3 of 3 runs), `flags-gptbot-claim`
(2 of 3) and `host-left-open` (1 of 3).

Earlier full run (2026-10-24, Claude Code 2.1.310, three runs per case, `--ablation none`): 20 of 21
runs passed, 3.63 USD. `trigger-gsc-tr` did not fire the skill in one of three runs. That is a
triggering result to act on in the skill's description, not a grader to loosen. With the default
`--threshold 1.0` one such run makes the command exit 1.

Turkish labels were then added to the description. The six trigger cases scored 18 of 18 runs both
before and after the change, and the negatives 6 of 6. At three runs per case the suite cannot
tell the two descriptions apart.

On 2026-10-25 the labels moved out of the description into a Turkish column in
`16-search-console.md` (Claude Code 2.1.310, three runs per case): the four trigger cases scored 12 of
12, the Turkish ones included, and the negatives 6 of 6.

Each run costs money: the 2026-11-26 full run averaged about 0.16 USD per run (12.51 USD for 78
runs, judges included) with the default model.
Results land in `evals/results/`, which is gitignored.
