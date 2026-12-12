---
title: "Code Graph for Large Monorepo: Keep Queries Fast at Scale"
description: "Build a code graph for large monorepo codebases with tree-sitter and SQLite, serve it over MCP, and keep queries scoped, incremental, and fast."
ogTitle: "Code Graph for Large Monorepo: Setup, Scoping, and Benchmark Evidence"
ogDescription: "Index once with tree-sitter and SQLite, expose the graph through MCP, scope queries, and keep the index incremental. See what the benchmarks show and where they fall short."
date: 2026-12-12
image: ./code-graph-for-large-monorepo.webp
imageAlt: "Diagram of a code graph for a large monorepo with linked nodes for functions, files, and calls"
---

# Code Graph for Large Monorepo: Keep Queries Fast at Scale

To use a code graph in a large monorepo, index once with tree-sitter into a local SQLite store, expose the graph to your agent through MCP, scope queries to the area you are changing, and keep the index incremental. Reported benchmarks show fewer tool calls and better first-file retrieval than plain grep.

Text search stops scaling before your repo does. A pre-built graph moves the work out of the agent loop and into an index you build once. This guide covers setup, practices for keeping the index lean and current, and what the benchmark evidence shows and what it doesn't. The scoping practices here are sound habits, not measured latency guarantees.

## Why a code graph for a large monorepo beats grep and glob

Grep and glob exploration breaks down in a large monorepo because every question starts from zero. Your agent searches for a symbol, opens a file, searches again, and repeats until it has enough context to act. Each hop is a tool call, and each one spends tokens and time.

With a pre-built graph, your agent stops discovering structure one file at a time and queries relationships that already exist: which functions call this one, which files define it, which modules depend on it.

The reported numbers point the same direction. In AIFoss's review of official benchmarks across seven real repositories, CodeGraph cut tool calls by 58%. Separate testing on seven open-source repositories found a CodeGraph setup 16% cheaper on average for architecture-related queries, according to [zenn.dev's 2026 testing](https://zenn.dev/aoki_monpro/articles/6ea28ed4c73aa2?locale=en).

These come from different setups, so don't add them or assume they transfer to your repo.

CodeGraph also carries a caveat. Reviewers saw minimal improvement in repositories with fewer than 100 files, and results depend on how strict your naming and layout conventions are. A graph pays off when the repo is big and consistent enough to have structure worth indexing.

## How a local code graph is built with tree-sitter and SQLite

A local code graph starts with a parser. Tree-sitter reads each source file and produces a concrete syntax tree. An indexer then extracts nodes (functions, classes, files) and edges (calls, imports, definitions), and SQLite stores both in one file on disk.

CodeGraph follows this pattern: it indexes a codebase with tree-sitter and SQLite, then serves a semantic graph to agents over MCP. That cuts the repetitive file grepping that dominates agent sessions on large repos.

Why this stack works for monorepos:

1. **Tree-sitter parses fast and tolerates broken code.** It recovers from syntax errors, so a half-edited file doesn't break the index.
2. **SQLite needs no server.** Lookups are indexed reads against a local file, with no network hop and no service to run.
3. **One format spans languages.** Tree-sitter grammars exist for most languages in a typical monorepo, so one graph can cover them all.

Local-first storage also settles the security question for most teams. Your source never leaves the machine, so you have no third-party index to audit, no upload step, and no retention policy to read. The graph is a file you can inspect, back up, or delete.

Cloud-hosted storage trades that control for convenience. A shared remote index can serve a whole team without each developer building their own, and it can hold more than one laptop can. The cost: your code, or a structural map of it, sits on someone else's infrastructure. In regulated or air-gapped environments, that is often a deal-breaker.

Pick local-first by default. Move to hosted storage only when sharing one index across a team outweighs the exposure.

## How to set up an MCP-based code graph step by step

MCP, the Model Context Protocol, connects your agent to the graph. The agent calls a graph tool the way it calls any other tool, and the server answers from the index instead of from file reads. Setup takes three steps [S1][S2][S3].

1. **Install the tool globally.** Use your package manager so the command is available in every project. A global install means one binary serves every repo on your machine.
2. **Register the MCP server with your agents.** Add the server to each agent you use, such as Claude Code or Cursor. Registration tells the agent which graph tools exist and how to call them.
3. **Initialize the index in your project directory.** Run the init command from the repo root. The tool parses the repo with tree-sitter and writes the SQLite graph.

Run step 3 per project, not per machine. In a monorepo, start at the root, then scope later queries to the packages you change.

If you manage several MCP servers, a directory such as Mcpmarket lets you browse them and bundle tools from multiple sources into custom toolkits. It has limited independent coverage, so use it to discover servers, not as a recommendation.

After init, confirm the agent can see the graph. Ask it a structural question, such as "what calls this function?", and check that it answers through the graph tool instead of opening files one by one. If it falls back to grep, the server isn't registered correctly.

## Best practices for a code graph on a GitHub monorepo

A graph on a GitHub monorepo stays useful when the index stays small, current, and scoped to the code you touch. Four practices cover most of it.

1. **Scope the index to the packages you work on.** A monorepo rarely needs every service indexed for every task. Point the indexer at the directories in play, and widen it only when a change crosses a boundary.
2. **Keep indexing incremental.** Re-parse only the files that changed after a pull or merge, not the whole tree. A full rebuild on every `git pull` turns a fast lookup into a slow chore, so your index goes stale and your agent stops trusting it.
3. **Exclude generated and vendored code.** Build output, lockfiles, compiled bundles, and third-party directories add nodes without adding signal. They bloat the graph and push real callers down the result list.
4. **Scope each query before you send it.** Ask for callers of one function inside one package, not for every reference in the repo. Narrow questions return short answers, which also keeps response tokens down.

Rebuild from scratch only when something structural changes, such as a large rename or a new top-level package. Check index freshness after big merges. A graph that lags your branch answers confidently about code that no longer exists.

## Does a code graph improve code RAG accuracy?

Graph signals help most on structural questions: who calls this, what breaks if it changes, where it is defined. Plain vector search matches on meaning and misses these relationships. For code RAG, that gap is where a graph earns its place.

Here is the reported evidence:

1. PipesHub found that adding code graph signals raised the correct-file-first retrieval rate of hybrid search to 54.3%, according to [pipeshub.com's 2026 benchmark](https://pipeshub.com/blog/code-graph-benchmark). The vendor reported this itself.
2. Foundational reported that its code and data graph let an AI agent solve 18% more multi-repository tasks than baseline, per [foundational.io's 2026 benchmark](https://www.foundational.io/blog/code-data-graph-multi-repository-benchmark). This one is also vendor-reported.
3. The CodeGraph tests cited earlier measured tool calls rather than retrieval accuracy, so they answer a different question from the two results above.

Use this table to choose a retrieval method:

| Question type | Best fit | Why |
|---|---|---|
| Callers, dependents, blast radius | Graph | Relationships are stored, not inferred |
| Exact string or config key | Text search | A literal match is fastest and cheapest |
| "Where is auth handled?" | Hybrid | Meaning finds candidates, graph ranks them |
| Change spanning several repos | Graph plus hybrid | Cross-repo links need explicit edges |
| Repo under 100 files | Text search | Little structure for a graph to add |

When in doubt, run hybrid. Graph signals reorder results that text search already found.

## What a code graph cannot see: async boundaries and inflated claims

A static graph sees what the parser sees: direct calls, imports, and definitions. It misses a function that publishes an event and another that consumes it from a queue, because no call connects them in the source. Those links appear only if the tool models them, for example by matching publisher and subscriber on a topic name.

That blind spot matters in services built on queues and event buses. A graph query for callers can return an empty list for a handler that fires in production all the time. Before you trust a "no callers" answer on async code, search for the event or topic name directly. The same naming discipline that helps CodeGraph work well also helps here: strict conventions make event links easier to infer.

The second limit is marketing. Headline claims of near-total token reduction have no verified source in the research behind this guide, so this guide repeats none of them. The checkable figures are narrower, and they come from seven repositories under different setups.

Verify any savings claim with this checklist:

1. Does it name the dataset and the repositories?
2. Does it say which queries it measured?
3. Can you rerun it on your own repo?
4. Is the source independent, or the vendor itself?
5. Does it report cost and accuracy, not just token counts?

If a claim fails two of these checks, treat it as a pitch, not a result.

## Using Memtrace for blast radius and execution paths in a monorepo

[Memtrace](https://memtrace.io/) is a local code graph tool that maps functions, callers, APIs, and tests across a repository for AI coding agents. Your agent queries that graph over MCP before it edits, so it sees the blast radius first: every caller, every affected API, every test that covers the path. The graph stays current as your code changes, so answers don't lag your branch.

Query allowances matter on a large monorepo, because agents ask often. Pricing:

1. **Community:** free, with a monthly query allowance and a daily cap after it.
2. **Pro:** a low-cost paid tier with a larger monthly allowance and no daily throttle.
3. **Pro+:** a pricier tier with a still larger monthly allowance.
4. **Teams:** per-seat pricing with unlimited queries and self-hosted MemDB.
5. **Enterprise:** custom pricing with SSO and air-gapped MemDB.

Start on Community to test one package. Move up when the daily cap interrupts real work.

Running many agent sessions in parallel is a separate problem. Orchestrators such as AICoder manage parallel sessions across git worktrees, while a graph supplies context to each session.

Prices and plan limits verified as of December 2026.

## FAQs

### How much can a code graph reduce tool calls in a large monorepo?

AIFoss reported that CodeGraph cut tool calls by 58% across seven real repositories in its 2026 review. A separate test measured cost on architecture queries instead. The setups differ, so don't combine them. Your result depends on repo size and how consistent your conventions are.

### Does indexing improve accuracy for structural queries in complex codebases?

Reported results say yes. PipesHub found that adding code graph signals raised hybrid search's correct-file-first rate to 54.3%, and Foundational reported 18% more multi-repository tasks solved. Both sources are vendor-reported, so test on your own repo before you rely on them.

### Which tools support parallel agent sessions for large-scale tasks?

AICoder orchestrates parallel coding sessions across git worktrees and surfaces tasks that need human review in a decision-first inbox. It handles session management, not code context. Pair it with a graph tool so each parallel session starts with structural context instead of from zero.

### Should I store the code graph locally or in a cloud service?

Default to local. A tree-sitter and SQLite graph keeps your source on your machine, with no upload step and no third-party index to audit. Choose cloud storage only when sharing one index across a team outweighs sending a structural map of your code to someone else's infrastructure.

### Can a code graph follow events and queues across services?

Not by default. A static graph follows direct calls, imports, and definitions, and a publisher and its queue consumer share no call in the source. Some tools model those links by matching topic names. Before you trust a "no callers" result on async code, search for the event or topic name directly.

### Are claims like 99% token reduction trustworthy?

Treat them with caution. No source behind this guide verifies a near-total reduction figure, and the checkable results are much narrower. Ask for the dataset, the queries measured, and a way to rerun it. Weight independent sources over vendor posts.

## Conclusion

A pre-built graph beats grep and glob on a large monorepo when you scope the index, keep it incremental, and query it before each edit. Reported benchmarks show fewer tool calls and better first-file retrieval, but they come from varied setups, so read them as results, not guarantees.

Start by indexing one package you change often and compare tool calls on a real task against plain grep. Then check an async handler by hand, so you know where the graph stops seeing.