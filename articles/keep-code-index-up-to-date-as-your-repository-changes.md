---
title: "Keep Code Index Up to Date as Your Repository Changes"
description: "Learn how to keep code index up to date: hash files, re-parse only changes, re-embed edited chunks, and trigger updates with watchers or git hooks."
ogTitle: "How to Keep Your Code Index Up to Date as Your Repository Changes"
ogDescription: "Stop rebuilding from scratch. Hash every file, re-parse only what changed, re-embed edited chunks, and rescan dependents so your code index stays current after every edit."
date: 2026-12-20
image: ./keep-code-index-up-to-date-as-your-repository-changes.webp
imageAlt: "Diagram of hashed files flowing into an incremental code index that updates only changed entries"
---

# Keep Code Index Up to Date as Your Repository Changes

To keep a code index up to date, stop rebuilding it from scratch. Hash every file, re-parse only files whose hash changed, re-embed just the edited chunks, and rescan dependents. Trigger this with a file watcher for live edits, a git hook for commits, or both, so the index follows the repository.

A stale index fails without warning. It returns answers that were true last week, and you won't see the error until a bad edit lands.

## Why does a code index go stale, and how do you keep it up to date?

A code index is a searchable map of your repository. It stores file contents, symbols, embeddings, and often relationships such as which function calls which. Editors, search tools, and coding agents read it instead of scanning raw files on every question.

The index starts correct and decays with every change. You rename a function, move a file, or merge a branch, and the stored map no longer matches the code. Queries still return results. They just describe code that no longer exists.

Rebuilding everything fixes this, but the cost adds up. Traditional full SCIP indexing for large projects can take 30+ seconds, according to [Code Knowledge Backend](https://www.codeknowledge.dev/docs/Incremental-Indexing). GitHub says Copilot's initial background indexing can take up to 60 seconds for larger repositories. One wait is fine. Repeating it after every save is not.

Detect the change, update the affected entries, and leave the rest alone. Four steps build that pipeline.

## Step 1: Hash every file and skip what has not changed

Change detection starts with a baseline. Compute a content hash for every file in the repository and store it next to the index entry for that file.

Use a hash of the file contents, not the modified timestamp. Timestamps change on checkout, copy, and branch switch even when the text is identical. A content hash changes only when the bytes change. SHA-256 or a fast non-cryptographic hash both work. You need fidelity, not security.

On each update run, re-hash the working tree and compare against the stored values. Three outcomes matter:

1. **Hash matches.** The file is unchanged. Skip it.
2. **Hash differs.** The file changed. Queue it for re-parsing.
3. **Hash is missing from the tree.** The file was deleted or renamed. Remove its entries from the index.

The skip is where the savings come from. Parsing and embedding are the expensive operations. Hashing a file costs almost nothing by comparison, so you pay a small price on every file to avoid a large one on most of them.

The payoff is measurable. In ByteAsk Research's 2026 internal testing, a build-aware system re-indexed a source-file edit in 5.8 seconds, against more than 100 seconds for a full index. That is one vendor's setup, so your times will differ. The shape holds: one edited file costs seconds, not a rebuild.

Store the hashes in the same database as the index so the two never drift apart.

## Step 2: Chunk with the AST and re-embed only edited chunks

Once you know which files changed, parse them. Use a source code parser to generate an Abstract Syntax Tree (AST) for each changed file. The AST gives you the logical structure: functions, classes, methods, and their boundaries.

Chunk along those boundaries. Partition the code into semantically coherent units, such as a function or a class, rather than fixed line counts. A 50-line window can slice a function in half and embed two meaningless fragments. An AST chunk keeps each function whole, so each vector represents one idea.

Now hash each chunk, the same way you hashed files. Compare the new chunk hashes to the stored ones. Re-embed only the chunks that contain edits, and keep the existing vectors for adjacent, unchanged chunks.

Embedding is the costliest model call in the pipeline. A one-line fix in a 400-line file changes one chunk, not twenty. Research published via arXiv in 2026 found that skipping re-embedding for unchanged code units can cut total embedding costs by nearly half in some repositories. The result depends on your repo and edit patterns, but the principle holds.

Handle three cases explicitly:

- **Edited chunk:** re-embed and replace the old vector.
- **New chunk:** embed and insert.
- **Removed chunk:** delete its vector so it never surfaces in results.

Skip the third case and your index keeps returning code that no longer exists.

## Step 3: Rescan the files that depend on your change

Edit a function and its callers can break without a single character changing in their own files. Their hashes stay identical, so the hash check from Step 1 skips them. Your call graph is now wrong.

Fix this with transitive invalidation. When a file changes, find every file that depends on it, queue those files, and rescan them. Rescan means re-extracting relationships, not re-embedding text. A caller whose body never changed keeps its vectors. Only its edges to the changed code get refreshed.

The mechanics:

1. Look up the changed file's symbols: functions, classes, exports.
2. Query the stored graph for files that import or call those symbols.
3. Queue those files for relationship extraction.
4. If a rescanned file's own exports changed, repeat from its dependents.

Stop where exports stop changing. A renamed function ripples outward. A rewritten body with the same signature usually touches only direct callers.

Deletions need the same treatment. Remove a file and every edge that pointed at it must go, or your index keeps answering "who calls this?" with callers of code that is gone.

Without this step, the index looks fresh and text search works, but impact questions return stale edges. Any answer to "what breaks if I change this?" depends on it.

## Step 4: Automate updates with a file watcher or git hook

Manual runs fail the first time you forget. Wire the pipeline to a trigger instead. Three options cover most setups.

A file watcher fires on save. It gives the freshest index and keeps a background process running. A git hook fires on commit, merge, or checkout, which costs nothing between commits but leaves the index behind your working tree. CI runs on push and suits shared or team-wide indexes.

| Tool | Where it runs | Update trigger | Staleness handling |
|---|---|---|---|
| Graphify | Cloud | Git hooks or a file watcher. The open-source version needs a local hook install or a watcher terminal. | Rebuilds the whole code graph after branch switches or merges. |
| CodeGraph | Desktop app | Debounced file watcher. | Shows a staleness banner when an agent reads pending files. Background processes share indexing resources across connected editors and terminals. |

A watcher spends a little on every save and stays resident. A hook spends nothing until it fires, then spends all at once.

Most teams combine them. Run the watcher for live edits, and add post-checkout and post-merge hooks to catch changes the watcher missed. The hook is your safety net after branch switches.

Two notes for editors. In VS Code, you can keep a code index up to date by running the watcher alongside the editor, though CodeGraph's native watcher may be disabled automatically on WSL for specific mount points. In Visual Studio, rely on commit-time hooks or a build step if no watcher is available. Either way, a per-edit trigger is what makes ByteAsk's 5.8 seconds re-index possible.

## Which indexing approach fits your language and build system?

Match the indexer to how your language resolves symbols.

Compiled languages like C++ depend on build configuration: include paths, macros, and compile flags decide what a symbol means. A plain parser guesses. A build-aware indexer reads your build system, so its answers match what the compiler sees. A build-aware indexer reads the same flags your compiler uses, so incremental updates stay correct for macros and conditional code. In ByteAsk Research's testing, a stale index failed every query, while the current index answered 9 of 10 questions right after a code edit. Both figures come from the vendor's own tests.

Web languages like JavaScript, TypeScript, and Python resolve most symbols from source alone. A parser-based indexer is enough, and Step 2's AST chunking works without build integration. The tradeoff is weaker handling of generated code and dynamic imports.

Initial index time is the other variable. It depends on the tool, the language, and the size of the repository, so time a full index and an incremental update on your own code before you choose.

A practical rule: build-aware for C++ and other build-driven languages, parser-based for web languages, and incremental updates in both. Graphify and CodeGraph both maintain a graph incrementally, so check each against your language before you commit.

## How do you keep the index current in a monorepo?

In a monorepo, one edit can trigger a global reindex unless you scope hashing and invalidation per package. Scope each stage to the package that changed, not the whole tree.

1. **Watch per package.** Point the watcher at each package directory, not the repo root. Ignore build output and `node_modules` so generated files never trigger a run.
2. **Hash per package.** Store hashes by package path. A change in `packages/billing` leaves `packages/auth` untouched.
3. **Read the package manifest.** Use workspace configs (`package.json`, `pnpm-workspace.yaml`, Bazel targets) to map which packages depend on which.
4. **Invalidate along that map.** Run Step 3's transitive invalidation across package boundaries only where a changed export is actually imported.
5. **Cap the blast radius.** A shared utility package will touch many dependents. Queue them in batches so one edit doesn't stall the index.

One change should never trigger a global reindex.

## Keeping a local code graph fresh for AI agents with Memtrace

[Memtrace](https://memtrace.io/) is a local code graph for developers and AI coding agents that connects functions, callers, APIs, and tests across your repo, and keeps it current as the code changes. It connects to your existing coding tools via MCP, so your agents query the graph before the next edit. The same graph shows you blast radius and execution paths.

Freshness separates a useful graph from a misleading one, because agents act on whatever the index tells them.

Verify freshness with this checklist:

1. Edit a function signature, then ask the graph for its callers.
2. Rename a file and confirm the old path no longer appears.
3. Switch branches and rerun the same query.
4. Delete a function and check that no edges point to it.

Prices and plan limits verified as of December 2026.

## FAQs

### What is an index in code?

A code index is a searchable map of your repository. It stores file contents, symbols, embeddings, and often call relationships. Editors, search tools, and coding agents read it instead of scanning raw files on every question, which makes lookups fast.

### How long does it typically take to index a large codebase?

It varies by tool, language, and repository size. Treat any published figure as an example, not a prediction for your repo, and measure one full index and one incremental update on your own code.

### How do I update the code index in Visual Studio?

Without a native watcher, use commit-time git hooks or a build step that triggers incremental indexing. Hash files, re-parse only the changed ones, and re-embed only edited chunks. Add a post-merge hook so branch changes get picked up too.

### Can I keep a code index up to date without re-embedding everything?

Yes. Parse changed files into an AST, chunk by function or class, and re-embed only the chunks whose hashes changed. Research published via arXiv in 2026 found that skipping unchanged units can cut embedding costs by nearly half in some repositories.

### What happens when an index goes stale and an AI agent queries it?

The agent gets answers that describe code as it used to be. It may cite deleted functions or miss new callers, then edit with a wrong picture of impact. In ByteAsk Research's 2026 testing, a stale index failed every query, while a current one answered 9 of 10 right after an edit.

### Does a code index need to be rebuilt after switching branches?

Not fully. A branch switch changes many files at once, but unchanged files keep their hashes. Run a hook on checkout, re-hash the tree, and process only the differences. Some tools do rebuild the whole graph after switches, so check how yours behaves.

## Conclusion

You keep a code index current by never rebuilding it. Hash files, chunk changed ones along the AST, re-embed only edited chunks, and rescan dependents so the call graph stays accurate. A watcher plus git hooks runs the whole pipeline for you.

Start by timing one edit on your own repo, from save to updated index. If it takes longer than a few seconds, check hashing and chunk reuse first, then add a post-merge hook to cover branch switches.