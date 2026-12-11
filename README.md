# Groundwork

**Ticket-first blast radius: the files, people and risks a ticket will reach, answered from an embedded Relate graph before the first line of code.**

**Try it in your browser, nothing to install: https://farouk1901.github.io/groundwork/**
(The `hono#2550` Replay view renders in **133 ms median** with zero `> 200 ms` main-thread long tasks, measured with `npm run bench:instant`, while Relate compiled to WebAssembly builds the live graph in a Web Worker.)

**What we measured, with the data in the repo:**
- **703 held-out tickets** on three repositories: a file the real fix changed is in the top 5 for **69.7%** (95% CI 66.2–73.0) of tickets with Groundwork + `grep`, against 51.5% (47.8–55.2) for `grep` alone. Every ticket in the date-held-out window counts: no hand-picked benchmark set, and the ticket does not need a stack trace or a file name ([`docs/data`](docs/data)).
- **A/B with Claude Code on 30 tickets written as users report bugs:** with Groundwork the agent found the test file the real fix changed in **16 of 25** tickets, against 7 of 25 without; it picked the main file first slightly less often (23 vs 26) ([`docs/data/agent-ab.json`](docs/data/agent-ab.json)).
- **617 forecasts sealed on 24 Nov** for open issues, plus daily seals for new ones (737 so far), scored every day against the fixes merged after each seal. 49 have been fixed so far: a fixed file is in the top 5 for 46.9% of them, against 28.6% for the most-changed-files baseline (a small sample, still growing) ([`docs/predictions/score.json`](docs/predictions/score.json)).

## How we use Relate, and why *(Relate Hackathon Quick Summary)*

- **Why Relate:** predicting a ticket's files before any file is opened needs two things in one embedded engine: **hybrid retrieval** (vector + full-text over past tickets and merged PRs, `SEARCH … COMBINE … USING WRRF`) to find similar history, and **multi-hop Cypher** (`Issue ←[:FIXES]- PR -[:TOUCHES]→ File -[:CO_CHANGED]- File`, `Person -[:AUTHORED]→ PR`) to turn it into ranked files, people, risks and the paths behind them. There is no server and no API key, and the same logic runs in the browser via `@relate/relate-wasm`.
- **Storage mode:** **Single file** (`.rl`).
- **Where the persistent Relate store lives in this repo:**
  - **[`examples/relatedb__relate.rl`](examples/relatedb__relate.rl)**: a single-file Relate graph of **`relatedb/relate` itself** (3,581 nodes, 15,469 relationships, 644 PRs, 19 issues, 2,880 files, 4,119 co-change links, with 384-d embeddings). Inspect it in 1 second without ingesting anything:
    ```bash
    GROUNDWORK_DB=examples/relatedb__relate.rl npx tsx src/cli.ts stats
    GROUNDWORK_DB=examples/relatedb__relate.rl npx tsx src/cli.ts plan relatedb/relate "Full-text index ignores accented characters"
    ```
  - Running `npm run demo` builds a local single-file store at `.groundwork/graph.rl` from `docs/data/honojs__hono.json.gz` (~30 s, no GitHub token needed).
- **What distinguishes Groundwork:** it forecasts, from the ticket alone, the code a change will reach. It is measured on **703 held-out historical replays** across 3 real repositories (fused with `grep`, it beats `grep` alone on every repo, including **`relatedb/relate` itself: 68.2% vs 60.4%**) and on **617 SHA-256 sealed future forecasts** scored daily against real GitHub merges.

You get a ticket: "Support the `__Http-` and `__Host-Http-` cookie prefixes" (hono#5601, open). Before you (or your
coding agent) open a single file, Groundwork tells you:

- **which files will most likely change**, and *why*, as a path in the graph:
  `your ticket ─SIMILAR→ hono#5581 ←FIXES─ PR #5608 ─TOUCHES→ src/utils/cookie.test.ts`
- **who knows that code** (who merged the most changes to those files, and when),
- **what to watch**: open tickets about the same thing (duplicates), and recent bug fixes in the same files (regressions),
- and, when you are done, **whether your diff is missing something** that similar fixes always changed (usually the test).

It does this with one embedded [Relate](https://github.com/relatedb/relate) graph built from the repository's own
history: tickets, the pull requests that fixed them, the files they changed, the people who changed them, and the
files that move together. The core retrieval is **hybrid search inside Relate** (vector + full-text, fused with
WRRF in a single Cypher `SEARCH … COMBINE` clause) over tickets and PRs that were already resolved, followed by graph
hops from those matches to the files their fixes touched.

## Does it work? Measured on three repositories

The backtest replays history: for each closed ticket that a merged PR fixed, it rebuilds the graph **as it was the
moment the ticket was opened** (the fix, and everything merged later, hidden), predicts the files from the ticket
alone, and compares them with the files the real fix changed. The two weights were chosen once, on the **older half
of hono's tickets**; every number below is on data that never influenced them.

| Repository | Cases | **Groundwork Hit@5** | `grep` alone Hit@5 | **Groundwork + grep Hit@5** | Baseline Hit@5 (most-changed) | Groundwork MRR | `grep` MRR | **Fused MRR** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| [honojs/hono](https://github.com/honojs/hono), newer half | 200 tickets | **78.0%** | 58.5% | **79.5%** | 15.5% | 0.634 | 0.390 | **0.654** |
| [vitest-dev/vitest](https://github.com/vitest-dev/vitest), newer half, *never tuned on* | 220 tickets | **62.7%** | 33.6% | **62.7%** | 16.8% | **0.461** | 0.244 | **0.442** |
| [relatedb/relate](https://github.com/relatedb/relate), newer half, *PR title alone* | 283 PRs | **50.9%** | 60.4% | **68.2%** | 18.4% | 0.406 | 0.418 | **0.531** |
| **Weighted total (all 3 repos)** | **703 cases** | **62.3%** | **51.5%** | **69.7%** | **17.1%** | **0.488** | **0.356** | **0.538** |

*Hit@k: at least one file the real fix changed is among the first k suggestions. All numbers come from the same held-out `--split newer` run (`docs/data/*.eval.json`).* Relate's own repository has only 19 tickets, so each merged PR's **title alone** stands in for a ticket (replayed as of its merge, with the PR itself hidden). Relate's PR titles often quote exact code symbols, so `grep` beats standalone Groundwork there (`60.4%` vs `50.9%`). Confidence-weighted WRRF fusion (`fuseWithGrep`, tuned on `--split older` only) beats `grep` alone on **every repository**: Relate Hit@5 rises to **68.2%** (+7.8 pp over `grep`) and MRR to **0.531** (vs `0.418`).

**What each part of the graph adds (ablation, same held-out cases, Hit@5):**

| Variant | hono (200) | vitest (220) | relatedb/relate (283) |
|---|---:|---:|---:|
| Groundwork (full: vector + full-text WRRF, then graph hops) | **78.0%** | **62.7%** | 50.9% |
| without the hop through similar PRs to the files they changed | 68.5% | 50.0% | 3.5% |
| vector only (no full-text index) | 74.0% | 56.4% | 43.1% |
| full-text only (no vector index) | 79.0% | 60.5% | 52.3% |
| without similar tickets | 77.5% | 63.6% | 56.9% |
| without co-change edges | 78.0% | 63.2% | 50.9% |

The graph hop from a similar PR to the files it touched carries most of the result: without it, Hit@5 drops by 9.5 to 47.4 points. The full-text index matters on every repository (vector alone loses 4 to 8 points). The vector index helps on `vitest`, the repository we never tuned on, and is neutral elsewhere; similar tickets and co-change edges are close to neutral at Hit@5. Full results with Hit@10 and MRR: [`docs/data/ablation.json`](docs/data/ablation.json); reproduce with `npx tsx src/cli.ts eval <repo> --split newer` (without `--fast`).

**Estimated ROI (from first-hit rank on 703 held-out cases):**
Taking `1 / MRR` as the files opened before reaching one the fix changed, `grep` alone averages **~2.81 files** and misses the top 5 on **48.5%** of cases. **Groundwork + grep** averages **~1.86 files** (**~34% fewer files opened before first hit**) and misses on **30.3%**; on `vitest` tickets, misses drop from `66.4%` to `37.3%`. At ~1,500 tokens per source file, that is an estimated **~1,400 tokens per ticket** (~1.4M input tokens per 1,000 tickets).

**Does it help a coding agent? A/B test with Claude Code (70 tickets, 140 runs).**
The same agent (Claude Sonnet through `claude -p`; read-only tools: Read, Grep, Glob, `git log/show/blame/grep`) gets each ticket in a checkout of the code as it was before the fix, and lists up to five files it would change. **A** works alone. **B** also has Groundwork's `plan_ticket` over MCP, the graph frozen at the moment the ticket was opened (`GROUNDWORK_AS_OF`), and a `CLAUDE.md` line asking it to start there. Tickets are every 10th/11th held-out case of `hono` and `vitest`; no run saw the fix (checked in every transcript).

| 30 tickets written the way users report bugs (symptoms only, no code names) | Agent alone | Agent + Groundwork |
|---|---:|---:|
| **Found the test file the real fix changed** (25 tickets whose fix changed one) | 7 | **16** |
| **Listed every file of the real fix** in its top 5 | 7 | **13** |
| Share of the fix's files listed | 51.8% | **65.5%** |
| A fixed file anywhere in the top 5 | 28 | 28 |
| A fixed file **first** | **26** | 23 |
| Precision of the listed files | **56.4%** | 46.0% |
| Cost / mean time per ticket | $0.059 / 44 s | $0.065 / 47 s |

The agent finds the main file on its own almost every time; what Groundwork adds is **the rest of the change**: the test and the sibling files that the real fix also touched. It costs some precision, and on 3 tickets it pushed the agent's first pick off the main file. On 40 tickets as filed on GitHub, which usually name the code, the first pick is the same (37 vs 37) and Groundwork still adds the test file (18 vs 12 of 35) and the whole fix (20 vs 15). The symptom-only tickets were rewritten by Claude from the ticket text alone, never from the fix. Every run, prompt and score: [`docs/data/agent-ab.json`](docs/data/agent-ab.json); method and scripts: [`bench/agent-ab`](bench/agent-ab).

**Sealed forecasts scored on the future:** on 24 Nov 2026 (`f9e4c54`), Groundwork sealed **617 forecasts**, one for every open, unfixed issue in `hono`, `vitest` and `relatedb/relate` (`docs/predictions/sealed.json`, SHA-256 in `docs/predictions/sealed.sha256`). A daily GitHub Action scores them, and the append-only `daily/*.json` seals, against fixes merged after each seal. It also seals issues opened since the last seal that are unfixed and have no linked PR (open PRs are never sealed), and freezes the score with one last run right after the contest deadline (`2026-12-12T02:00:00Z` / Dec 11, 2026 6:00 PM PT).

**See it for yourself:** open [hono#2550](https://farouk1901.github.io/groundwork/?repo=honojs%2Fhono&q=2550&replay=1) in the live demo (it opens in **Replay** mode): the graph rewinds to the day the ticket was opened, the fix disappears, and `src/adapter/aws-lambda/handler.ts` ranks #1 with a ✓. That is the file PR #2585 fixed 12 days later.

Full held-out comparison on `honojs/hono` (200 held-out tickets):

| Method | Hit@5 | Hit@10 | Recall@5 | Recall@10 | MRR |
|---|---:|---:|---:|---:|---:|
| **Groundwork + grep (fused)** | **79.5%** | **83.5%** | **59.6%** | **66.6%** | **0.654** |
| **Groundwork (full)** | **78.0%** | **82.5%** | **57.4%** | **65.7%** | **0.634** |
| Baseline: grep the code for the ticket's words | 58.5% | 74.5% | 36.7% | 54.7% | 0.390 |
| Baseline: the repository's most-changed files | 15.5% | 21.5% | 8.2% | 12.2% | 0.106 |
| Ceiling: fixed files that any earlier PR had touched | – | – | – | 95.2% | – |

What the numbers say:

- **Starting from the ticket works on repositories it was not tuned on**: **2.8× to 5.0×** the hit rate of the file-first baseline on its own (**3.7× to 5.1×** fused with `grep`).
- **It adds to `grep`**: coding agents already use `grep`, and adding Groundwork (`--code`) beats `grep` alone on every repo (`58.5% → 79.5%` on `hono`, `33.6% → 62.7%` on `vitest`, `60.4% → 68.2%` on `relatedb/relate`) and lifts weighted MRR across all 703 cases from `0.356` to **`0.538`**.
- **Co-change brings the test next to the source file**, which is what `check` relies on before a PR is opened.

Every result is in [`docs/data/*.eval.json`](docs/data). Reproduce them:

```bash
npx tsx src/cli.ts eval honojs/hono --split newer --fast --clone /path/to/hono
npx tsx src/cli.ts eval vitest-dev/vitest --split newer --fast --clone /path/to/vitest
npx tsx src/cli.ts eval relatedb/relate --mode prs --split newer --fast --clone /path/to/relate
```

## Why "before the code"

Tools that analyse impact from code or from a diff (call graphs, co-change, ownership) need a starting file. When
work starts from a ticket, nobody has that file yet: finding it is the actual work. Groundwork starts from the
words of the ticket, finds the past tickets and PRs that meant the same thing, and follows the graph from there.
Co-change and ownership are still used, as a second hop, once the first files are known.

## Quick start

**In the browser:** https://farouk1901.github.io/groundwork/ (hono, vitest and Relate itself, no install).

**Locally** (Node.js 20 or newer, no GitHub token needed):

```bash
git clone https://github.com/Farouk1901/groundwork && cd groundwork
npm install
npm run demo          # builds the hono graph from docs/data (about 30 s), then serves http://127.0.0.1:7474
```

The snapshots in `docs/data/` are the public histories of the three repositories, with their embeddings, so building
a graph needs no token and no model. Then, from another terminal (stop `serve` first: a Relate store is opened by one
process at a time):

```bash
npx tsx src/cli.ts plan honojs/hono 5601                    # an open ticket: cookie prefixes
npx tsx src/cli.ts plan honojs/hono "JWT middleware should read the token from a cookie with a custom name"
npx tsx src/cli.ts check honojs/hono 5601 --files src/utils/cookie.ts      # forgot the test?
npx tsx src/cli.ts ingest --from docs/data/vitest-dev__vitest.json.gz      # add another repository
npm test                                                    # 21 tests, on in-memory Relate stores (native and WebAssembly)
```

The first question written in words downloads the embedding model (all-MiniLM-L6-v2, about 25 MB) once.

## Your own repository

```bash
export GITHUB_TOKEN=...          # any token with public read access, or just be logged in with `gh`
npx tsx src/cli.ts ingest your-org/your-repo --prs 1500 --issues 2000
npx tsx src/cli.ts plan your-org/your-repo 123
npx tsx src/cli.ts eval your-org/your-repo                  # how well it works on your history
```

Raw GitHub responses are cached in `.groundwork/cache/`, so a re-run, or a demo on a plane, works offline.

### Jira (optional)

Teams that track work in Jira usually put the ticket key in the PR title or body (`SHOP-142: keep = in cookies`).
Groundwork links each Jira ticket to the PRs that mention its key, and from there to files and people:

```bash
export JIRA_EMAIL=you@example.com JIRA_API_TOKEN=...   # read-only search
npx tsx src/cli.ts jira your-site.atlassian.net SHOP --repo your-org/your-repo
npx tsx src/cli.ts plan your-org/your-repo SHOP-142
```

A JSON export of `/rest/api/3/search` results works too: `npx tsx src/cli.ts jira export.json SHOP --repo …`.

## For coding agents

### MCP server

```bash
claude mcp add groundwork -- npx tsx /path/to/groundwork/src/cli.ts mcp
```

| Tool | What it answers |
|---|---|
| `plan_ticket` | Files and modules most likely to change, the reasons (graph paths), experts, risks, similar past work |
| `check_diff` | Given the ticket and the changed files: covered, probably missing, outside the usual footprint |
| `similar_work` | Hybrid search over past tickets and merged PRs |
| `who_knows` | People who merged the most changes to a file or folder |
| `graph_query` | Read-only Cypher over the graph, with the schema in its description; writes are rejected |

### Claude Code skill

[`skill/SKILL.md`](skill/SKILL.md) tells Claude Code (or Cursor, or Codex) to call `plan_ticket` before opening files
for a ticket and `check_diff` before committing. Copy the folder to `~/.claude/skills/groundwork/`.

### GitHub Action (auto-comment on new issues)

[`action.yml`](action.yml) comments Groundwork's ranked files, experts and risks on every newly opened GitHub issue, and caches the Relate graph between runs.

### Pre-commit or CI

```bash
npx tsx src/cli.ts check your-org/your-repo 123 --staged --strict    # exit code 1 when likely files are missing
```

## The graph

```
(Person)-[:AUTHORED]->(PR)-[:FIXES]->(Issue)<-[:OPENED]-(Person)
(PR)-[:TOUCHES {additions, deletions}]->(File)-[:IN]->(Module)
(File)-[:CO_CHANGED {count}]->(File)      (Issue)-[:NAMES]->(File)
(Issue)-[:MENTIONS]->(Issue)              (Issue)-[:LABELED]->(Label)
```

Every Issue and PR also stores its text and a 384-dimension embedding. Four Relate indexes sit on top:
`issue_text` and `pr_text` (full-text), `issue_embed` and `pr_embed` (vector, filtered by repository).

`FIXES` comes from GitHub's closing references *and* from "fixes #12" written in the PR body (GitHub links only
those that target the default branch). `NAMES` comes from file paths or unique file names written in the ticket.
`CO_CHANGED` counts PRs (with at most 30 files) that changed both files at least twice.

## How a plan is computed

1. **Seeds.** Files the ticket names. Then hybrid search over past tickets and over merged PRs:

   ```cypher
   MATCH (n:Issue) SEARCH n IN (COMBINE (
       VECTOR INDEX issue_embed FOR $vec WHERE n.repo = $repo LIMIT $k WEIGHT 0.5,
       FULLTEXT INDEX issue_text FOR $kw LIMIT $k WEIGHT 0.5) USING WRRF WITH CONSTANT 60 LIMIT $k) SCORE AS score
   RETURN n.key, n.title, score, vector.similarity.cosine(n.embedding, $vec) AS cos
   ```

   WRRF gives the order; the cosine similarity gives the weight, because fused rank scores are almost flat and say
   nothing about how close a match really is. Matches below cosine 0.3 are dropped. Each similar ticket is followed
   through `(Issue)<-[:FIXES]-(PR)-[:TOUCHES]->(File)`, each similar PR through `(PR)-[:TOUCHES]->(File)`.
2. **Expand** along `CO_CHANGED` from the strongest seeds: the test next to the source, the sibling adapter.
3. **Rank.** Lockfiles, manifests and changelogs are damped; a test ranks just below the source file it covers.
4. **People and risks** come from the same graph: `AUTHORED` PRs that touch the ranked files; open tickets that
   name them or look alike; bug-labelled tickets recently fixed in them.

Every score keeps the reasons that produced it, so the CLI prints them, the web view draws them (click a file to
light up its path), and an agent can quote them.

## The same code in the browser

The online demo opens in **133 ms median** (measured locally with `npm run bench:instant` over the Chrome DevTools Protocol: 92 ms FCP, 133 ms plan render, zero `> 200 ms` main-thread long tasks). It starts from a pre-baked view of `hono#2550` (Replay) plus samples from `vitest` and `relatedb/relate` (`docs/data/instant.json`), while `docs/worker.js` runs `@relate/relate-wasm` (`1.2.0`) in a Web Worker, off the main thread. Once it is warm, every ticket lookup, diff check and free-text query runs live Cypher in the tab. One difference from native `@relate/relate` (`1.0.1`): the WebAssembly build cannot switch on the `hybrid-search` preview through environment variables, so the worker queries the vector and full-text indexes separately and fuses them in TypeScript with the same WRRF. A test in `test/blast.test.ts` runs both `@relate/relate` and `@relate/relate-wasm` in Node.js and checks that they give the same plan.

Build it yourself: `npm run site` (builds `docs/` and serves it on http://127.0.0.1:8080).

## The backtest, and why it is honest

- **No leakage.** `planTicket(…, { asOf })` filters every hop by merge date: the fixing PR, every PR merged later and
  every ticket opened later are invisible, and co-change is recounted from earlier PRs only. A test pins this.
- **Tuned on one half, reported on the other.** The two weights (vector vs. full-text, and co-change) were picked
  from nine combinations on hono's older half; hono's newer half, vitest and Relate never influenced them.
- **Truth** is the files the fix changed, without manifests and changelogs. **Baseline** ranks the files changed most
  often before that moment: the best any file-first tool can do when there is only a ticket. **Ceiling** is the
  share of fixed files that any earlier PR had touched: a brand-new file cannot be predicted from history.

## Project layout

| Path | |
|---|---|
| `src/github.ts` | GitHub GraphQL: merged PRs with files and closing references, tickets; cached on disk |
| `src/ingest.ts` | Builds the Relate graph (embeddings computed locally, or taken from a snapshot) |
| `src/analyze.ts` | `planTicket`: hybrid search, graph hops, ranking, people, risks, explanation graph; `asOf` replay |
| `src/check.ts` | Diff vs. ticket |
| `src/eval.ts` | Backtest (tickets or PR titles), ablations, baselines, older/newer split |
| `src/jira.ts` | Optional Jira import |
| `src/mcp.ts` | MCP server |
| `src/web.ts`, `public/index.html` | Local web view (Cytoscape.js) |
| `web/`, `scripts/build-site.mjs`, `docs/` | The in-browser demo on Relate WebAssembly, and its data |
| `skill/SKILL.md` | Claude Code skill |

## Built with

TypeScript on Node.js, **Relate** (`@relate/relate` 1.0.1 embedded, with the `hybrid-search` preview;
`@relate/relate-wasm` 1.2.0 in the browser), Transformers.js (all-MiniLM-L6-v2, local), the MCP TypeScript SDK,
Cytoscape.js, esbuild, and the GitHub GraphQL API.

Developed with the help of an AI coding assistant (Claude Code). The design decisions, testing and final review are
the author's.

**Prior work:** none. The first commit is 14 Nov 2026, inside the Contest Period, and everything in this repository was
built during it. Open-source libraries are listed above.

## Licence

MIT. The snapshots in `docs/data/` contain public data from github.com/honojs/hono (MIT), github.com/vitest-dev/vitest
(MIT) and github.com/relatedb/relate (Apache-2.0), used to demonstrate and evaluate the tool.
