---
title: "Map Code Dependencies Across Services Without Guesswork"
description: "Learn how to map code dependencies across services: name modules, extract imports, add runtime links, and query one graph for blast radius before changes."
ogTitle: "Map Code Dependencies Across Services Without Guesswork or Hunches"
ogDescription: "Name your module boundaries, extract imports and build order, add runtime links from traced requests, and store every edge in one queryable graph for blast radius checks."
date: 2026-12-16
image: ./map-code-dependencies-across-services-without-guesswork.webp
imageAlt: "Graph diagram of services linked by import, build, and runtime dependency edges"
---

# Map Code Dependencies Across Services Without Guesswork

To map code dependencies, list your module boundaries and give each one a canonical name. Extract explicit imports and build order with language-aware tools. Add runtime links from deployment configs and traced request paths. Then store every edge in one graph you can query for blast radius before any change.

On a small system, you can do the whole job in an afternoon. On a large one, you do it once, then keep the graph current. The steps below follow the order you work in, and they end with a template you can copy.

## What does it mean to map code dependencies?

To map code dependencies means to record, as explicit edges, which parts of a system rely on which other parts. A code dependency is any link where one unit needs another to build, run, or behave correctly. A function calls another function. A package imports a library. A service sends requests to a database.

Each unit becomes a node. Each reliance becomes an edge. The result is a graph you can read, search, and query.

Guessing at that graph costs time. Research involving 78 developers across seven projects indicated that roughly 58% of their time goes to understanding programs, not writing them. A separate Atlassian State of Developer Experience 2024 report, covering 2,100 developers, found that 69% lose at least 8 hours a week to inefficiencies such as technical debt and documentation gaps. Both are secondary-source figures, so read them as signals, not exact universal numbers.

The pattern holds. Time disappears when nobody knows what touches what.

A written map changes that. Before a refactor, you check which nodes sit downstream of the one you plan to edit. During onboarding, you read the graph, not the whole repository. During an incident, you see which services share a failing dependency.

## Which types of dependencies should you map?

Map four kinds of dependency, and know which step captures each. The split that matters most is static versus runtime. Static edges exist in the source and you can extract them without running anything. Runtime edges only appear when the system runs or is deployed.

| Dependency type | What it means | Static or runtime | Where you find it |
|---|---|---|---|
| Import | One file or module loads another | Static | Import and require statements |
| Call | One function invokes another | Static (mostly) | Call sites in source |
| Build | One package must build before another | Static | Manifests, lockfiles, build configs |
| Runtime | One service reaches another over a network, queue, or shared store | Runtime | Deployment configs, traced requests |

Imports and calls tell you how code fits together inside a repository. Build edges tell you the order things compile or package, which matters when a change in a shared library forces rebuilds elsewhere.

Runtime edges are the ones imports cannot show. Service A may never import service B, yet it fails the moment B goes down, because it calls B over HTTP. A static scan sees nothing there.

That is why a diagram built only from imports misleads. It shows the shape of the code and hides the shape of the system.

Steps 1 and 2 define the nodes. Step 3 collects the static edges. Steps 4 and 5 add the runtime edges. Label the two edge families separately, since you trust them differently: a parsed import is a fact, while a traced request path is an observation from one run.

## Step 1 and 2: List module boundaries and normalize names

Start by deciding what counts as a node. A node is a boundary you would reason about on its own: a service, a library, or a package.

Step 1 is to identify and list your major module boundaries. Walk the repository and write down every deployable service, every internal library, and every package that other code imports. Use directory layout, workspace files, and build manifests as your guide. In a monorepo, each workspace entry is usually a node. In a multi-repo setup, each repository is a candidate, and some repositories hold several nodes.

Stay at one level of detail. If you list "billing service" in one row and "billing/invoice.py" in the next, your graph mixes scales and the edges stop meaning anything. Start coarse. Split a node only when a question demands it.

Step 2 is to normalize identifiers so each module has one canonical name. This step looks trivial and breaks more maps than any other. The same service shows up as `payments`, `payments-svc`, `PaymentsService`, and `payments_api` across configs, imports, and docs. Record each spelling and one node becomes four, so your blast-radius answers come back wrong.

Pick one primary name per node. Keep a short alias list beside it, then map every alias back to that name before you record an edge.

1. Choose the name that appears in your build manifest or deployment config.
2. Write each alias you find in code, docs, and dashboards next to it.
3. Reject any edge whose endpoint does not resolve to a canonical name.

Do this once, and every later edge points at one unambiguous node.

## Step 3: Extract imports and build order with code mapping tools

Automate this step. Tools that read your source parse imports far more reliably than a person scanning files, and they rerun in seconds. Pick tools that understand your language, not a generic text search.

For JavaScript and TypeScript, Madge reads your imports and reports the module graph. These are generic commands you can run in a project root:

```
npx madge --extensions js, ts src/
npx madge --circular --extensions js, ts src/
npx madge --image graph.svg --extensions js, ts src/
```

The first lists each module and what it imports. The second prints circular dependencies. The third renders the graph as an image.

To map code dependencies in Python, pydeps does the same job for a package:

```
pip install pydeps
pydeps mypackage --max-bacon=2
pydeps mypackage --show-deps
```

The second flag prints the dependency data as JSON, which you can load into your own store.

If you want control over what counts as an edge, write a short script with Python's `ast` module. Walk each file's syntax tree, collect every `Import` and `ImportFrom` node, and resolve each name to a canonical node from Step 2. Then write one row per edge: source node, target node, and the file that proves it. Drop standard-library and third-party imports unless you want them as nodes.

For build order, read your manifests and lockfiles. Workspace files, `package.json`, `pyproject.toml`, and build configs state which package must build before which. Record each as an edge with kind `build`.

Whatever tool you use, keep the raw output. Every edge needs evidence you can inspect and rerun.

## Step 4 and 5: Add runtime edges from deployment configs and request paths

Imports stop at the process boundary. Two services can share no code and still fail together. Steps 4 and 5 capture those edges.

Step 4 is to read your deployment configs for external boundaries. Open each Dockerfile and Kubernetes manifest and look for what the service reaches outside itself:

1. Environment variables holding URLs, hostnames, or connection strings.
2. Service names in Kubernetes manifests, plus declared ports and ingress rules.
3. Compose or manifest entries that list dependencies, such as `depends_on` or init containers.
4. Queue, topic, and bucket names passed in as settings.

Each hit is a candidate runtime edge. A service whose config holds `BILLING_URL` depends on billing, even though no import says so. Resolve each target to a canonical name from Step 2, then record the edge with kind `runtime` and the config file as evidence.

Step 5 is to trace common user actions through the system. Pick the three to five actions that matter most, such as signing in, placing an order, or exporting a report. For each, follow the request from the entry point to the last service it touches.

You can trace by reading code, by reading gateway and service logs, or by using distributed traces if you already collect them. Write the path as an ordered list of nodes, then add an edge for each hop that is missing from your graph.

A traced path is an observation from one run, so mark it that way. A path exercised only on a rare branch will not show up until someone triggers it. Label these edges `traced` and revisit them when behavior changes.

## A dependency mapping template and worked example

A dependency mapping template keeps every edge in the same shape, which makes the whole map queryable. Use one row per edge, with these columns:

| Column | Holds |
|---|---|
| node | The canonical name of the source |
| type | service, library, or package |
| depends on | The canonical name of the target |
| edge kind | import, build, runtime, or traced |
| source of evidence | The file, config, or trace that proves it |
| owner | The team that answers questions about the node |

Here is a map code dependencies example for a small app with a web frontend, an orders service, a payments service, and a shared utilities library:

| node | type | depends on | edge kind | source of evidence | owner |
|---|---|---|---|---|---|
| web | service | orders | runtime | `web/config.yaml` (`ORDERS_URL`) | storefront |
| orders | service | payments | runtime | `orders/deploy.yaml` (`PAYMENTS_HOST`) | commerce |
| orders | service | shared-utils | import | `orders/app.py` line 4 | commerce |
| payments | service | shared-utils | import | `payments/main.py` line 2 | commerce |
| shared-utils | library | (none) | n/a | n/a | platform |

Read the table and the blast radius is plain. Change `shared-utils` and both `orders` and `payments` are affected, and `web` follows through `orders`.

To map code dependencies on GitHub, commit the template as a CSV file in a `docs/` folder of your repository, next to the code it describes. Reviewers then see edge changes in the same pull request that changes the code. A small CI job can regenerate the import rows from Step 3 and fail the build when the committed file drifts.

## How do you keep the map current and check blast radius?

Blast radius is every node reachable from the one you plan to edit, following edges toward the things that depend on it. In the example above, start at `shared-utils` and walk to `orders` and `payments`, then on to `web`. With the CSV in a repository, a short script that loads the rows and walks them gives you that list in seconds.

Visuals help when you need to show the result. Render the graph as an image, color nodes by owner, and shade the affected set. Code maps built this way read faster than a table, though the table stays your source of truth.

Freshness is the hard part. A one-off diagram goes stale the first week. Regenerate import edges in CI, and revisit runtime and traced edges whenever deployment configs change. Maintenance and technical debt already consume an estimated 33% of developer time, according to studies cited in 2024. A map nobody updates adds to that load.

[Memtrace](https://memtrace.io/) is a local code graph tool that connects functions, callers, APIs, and tests across your repository for developers and their coding agents. It keeps the graph current as the code changes, and you can query it through MCP before the next edit.

Agents gain from this structure. Research on Repository Intelligence Graphs showed that giving AI agents a deterministic map improved their mean accuracy by 12.2%. That result comes from the RIG research, not from Memtrace.

## FAQs

### What are code dependencies?

A code dependency is any link where one unit of code needs another to build, run, or behave correctly. A function calls another function, a module imports a library, or a service sends requests to a database. Mapping code dependencies means recording each of these links as an edge between named nodes so you can search and query them.

### What are the four types of dependencies?

This guide maps four kinds: import dependencies, where one module loads another; call dependencies, where one function invokes another; build dependencies, where one package must build before another; and runtime dependencies, where one service reaches another over a network, queue, or shared store. The first three are mostly static. The last appears only when the system runs or is deployed.

### How do you show dependencies on a roadmap?

Keep the roadmap to the nodes and edges that affect scheduling. List each work item, mark which other items or services it needs finished first, and draw those as arrows between items. Pull the underlying edges from your dependency map so the roadmap reflects the real system, not a recollection of it. Update both when the map changes.

### What is the difference between static and dynamic dependency mapping?

Static mapping reads source files, manifests, and lockfiles without running anything, so it captures imports, calls, and build order. Dynamic mapping observes the running system through deployment configs, logs, or traces, so it captures network calls between services. Static edges are parsed facts. Dynamic edges are observations from specific runs, and you should label them that way.

### How often should a dependency map be refreshed?

Regenerate static edges on every change, ideally in CI, since the cost is seconds. Revisit runtime and traced edges whenever you change a deployment config, add a service, or alter a request path. If a human has to remember to refresh the map, it will go stale, so automate whatever you can and review the rest on a fixed schedule.

### Can AI coding agents use a dependency map?

Yes. An agent that can query a dependency graph before it edits knows which callers, services, and tests sit downstream of its change, instead of guessing from whatever files fit in its context window. Research on Repository Intelligence Graphs found that a deterministic map improved agent accuracy by 12.2%. The map has to stay current to help.

## Conclusion

Mapping code dependencies comes down to a short sequence: name your nodes, extract the static edges with tools, add the runtime edges that imports cannot show, and store everything in one queryable graph. You get a fast, concrete answer to what a change will touch, in place of an afternoon of guessing.

Start small. Pick one service, fill in the template for it and its neighbors, and run a blast-radius check on a change you already planned. Then automate the import extraction so the map stays current.