---
title: "Find Affected Tests for Code Change and Skip the Rest"
description: "Learn how to find affected tests for code change with git diff, dependency graphs, and a full suite fallback, so CI skips tests that can't break."
ogTitle: "Find Affected Tests for a Code Change and Skip the Rest of Your CI Suite"
ogDescription: "Use git diff, module mapping, and a reversed dependency graph to run only the tests a change can break, with a full suite fallback for config and build changes."
date: 2026-12-23
image: ./find-affected-tests-for-code-change-and-skip-the-rest.webp
imageAlt: "Diagram of a git diff feeding a reversed dependency graph that selects affected tests while skipping the rest"
---

# Find Affected Tests for Code Change and Skip the Rest

To find affected tests for a code change, list changed files with git diff, map them to modules, walk the reversed dependency graph to collect every transitive dependent, then run only the tests tied to those modules. Add a fallback that runs the full suite when config, build files, or unmapped paths change.

Running everything on every commit burns CI minutes. This guide starts with the do-it-yourself path, then covers ready-made tools.

## How to find affected tests for a code change: static vs dynamic selection

Affected test selection runs only the tests a change could plausibly break. You compare the change against a map of what depends on what, and you skip the rest. Building that map is the hard part.

There are two ways to build it.

**Static selection** reads your source. It parses imports and builds a dependency graph, so a change to a module flags every module that imports it, directly or through a chain. You need no test runs to build it, but it can over-select when imports are broader than actual use, and it can miss links created at runtime, such as reflection or dynamic imports.

**Dynamic selection** records what each test touches while it runs. A changed file then maps straight to the tests that loaded it. Ekstazi, a Java tool, works this way at file level. The map reflects real behavior, but you must keep the recorded coverage fresh as tests and code change.

Both approaches replace hand-labeled tests with tooling, so the map updates as the code does.

Research sets the expectations. A study of 11 large-scale open-source systems found that even with small daily commits of 3 to 28 files, around 50 percent or more of test cases remain impacted. Other work reports bigger skips: NameRTS skipped 69.90% of test files on average in Python projects (2026), and RTS++ cut executed tests by 88% on average in C++ projects. Your savings depend on how tangled your repo is.

## Step 1: Use git diff to find the changed files and map them to modules

Start with the list of files that changed. Diff against the merge base, not the tip of the target branch, so you see only what your branch introduced:

```bash
BASE=$(git merge-base origin/main HEAD)
git diff --name-only "$BASE" HEAD
```

On a pull request, this gives you the exact set a reviewer sees. Add `--diff-filter=ACMRD` if you want to include deletions and renames explicitly. A deleted file can break its dependents just as an edit can.

Next, map each path to its owning module or package [S1]. In most repos the directory prefix does the work:

```
src/billing/invoice.py   -> billing
src/auth/session.py      -> auth
packages/ui/button.tsx   -> ui
```

Keep the mapping in a small lookup table or derive it from your layout, such as one package per top-level folder. A short script can loop over the diff output, match each path against the longest prefix, and emit a set of changed modules.

Treat any path that matches no prefix as unmapped. Do not drop it. You will need it for the fallback policy in Step 3, because a file you cannot place is a file you cannot reason about.

Test files belong in this map too. If a changed file is itself a test, add it to the run list directly. Then pass the module set to Step 2.

## Step 2: How do you handle tests that don't directly import the changed code?

A test that never imports the changed file can still fail because of it. If `checkout` calls `billing`, and `billing` calls `tax`, a change in `tax` can break a `checkout` test that never mentions `tax`. You need transitive dependency analysis.

Start with your module dependency graph: for each module, the modules it imports. Then invert it [S2], so each module points to the modules that depend on it.

```python
from collections import deque

def affected_modules(changed, reverse_deps):
    seen = set(changed)
    queue = deque(changed)
    while queue:
        mod = queue.popleft()
        for dependent in reverse_deps.get(mod, ()):
            if dependent not in seen:
                seen.add(dependent)
                queue.append(dependent)
    return seen
```

That breadth-first walk [S3] collects the full transitive set: every module reachable by following dependents outward from the change. The `seen` check also keeps circular imports from looping forever.

Finally, select and run only the tests tied to modules in that set [S4]. If tests live beside their modules, collect each affected module's test directory. If they live in a separate tree, keep a second map from test file to the module it covers.

Build the forward graph from your import statements or your build tool's output, and rebuild it in CI so it never goes stale. A stale graph is worse than none, because it skips tests with confidence.

## Step 3: Is it safe to skip tests? Add a fallback policy

Skipping tests is safe only when your selection logic knows its limits. Every selector has blind spots, so you write a policy for the cases it cannot judge and run the full suite there [S5].

Run everything when a change touches any of these:

1. **Shared configuration.** Linter rules, test runner config, and shared fixtures can alter the behavior of every test.
2. **Build and dependency files.** Lockfiles, `package.json`, `pyproject.toml`, `pom.xml`, and CI definitions change what code runs at all.
3. **Unmapped paths.** Any changed file your path-to-module table cannot place (see Step 1) triggers a full run.
4. **Schema migrations.** A database change affects every test that reads or writes that table, and imports will not show it.
5. **Environment variables and feature flags.** Runtime settings sit outside the import graph entirely.

Code graphs only see code. Non-code changes like migrations, env vars, and infrastructure files need explicit rules, not inference.

Add a second layer: run the full suite on a schedule, such as nightly or on merge to main. Selection speeds up pull requests, and the scheduled run catches anything the selector missed before a release. Treat a failure that only the full run finds as a bug in your dependency map, and fix the map.

Keep the policy in code, as a list of glob patterns that force a full run. Reviewers can read it, and you can extend it each time a miss teaches you something. Research on imprecision backs the cautious stance: file-level tools can over-select, and enhanced techniques have chosen 41.7% fewer tests than the Ekstazi baseline (2023). That gap shows how much slack a coarse selector carries, not how safe a fine one is.

## Ready-made tools for Python, JavaScript and Java

If you would rather not maintain the graph yourself, each major ecosystem has options. The table covers the two carded tools. Python and Jest appear as categories below it.

| Ecosystem | Selection approach | How it picks tests |
|---|---|---|
| JavaScript / TypeScript (Vitest) | Git-based or time-based | `--changed` uses git changes; `--since-last-run` uses a local cache of the previous run |
| Java (Ekstazi) | Dynamic, file-level | Tracks loaded classes and reruns tests that touched changed ones |

**Vitest.** The `--changed` flag selects tests related to files that git reports as changed, so it works with no prior run. The `--since-last-run` flag compares against the previous run instead. It needs a local cache, and it may miss files that the previous run never loaded (per berrybox.io). Use `--changed` in fresh CI checkouts, where no cache exists, and `--since-last-run` for local watch loops.

**Ekstazi.** This Java tool records which classes each test loads, then reruns only tests whose dependencies changed. It can be imprecise: it selects all tests in a class if any method in that class's dependencies changes (per users.ece.utexas.edu). That is the file-level trade-off from the first section. Research on finer-grained techniques reports selecting 41.7% fewer tests than the Ekstazi baseline (2023), which tells you the coarseness has a real cost.

**Python and Jest.** Python has coverage-based selection plugins for pytest, with pytest-testmon the best known, and the Jest runner has its own changed-files options. Check their documentation for current behavior before you rely on either.

Whichever tool you pick, wrap it in the Step 3 fallback. None of them know about your migrations or environment variables. Treat the savings reported for any tool as a ceiling from one study, not a promise for your repo.

## How much time does test selection actually save?

Savings depend on three things: how many tests you skip, how long the analysis takes, and how connected your code is.

The research spans a wide range. MIT CSAIL's TAO system reduced unit test execution time by over 96% in two large Python projects. RTS++ reduced executed tests by 88% on average in C++ projects. NameRTS skipped 69.90% of test files in Python (2026). These studies use different languages, test suites, and setups, so none of them guarantees a result for your project.

The 11-system study is the counterweight: even with small daily commits of 3 to 28 files, around 50 percent or more of test cases remained impacted (2020). If your modules are tightly coupled, a small edit reaches a large share of the suite, and selection skips less than you hoped.

To judge your own case, measure two numbers:

1. **Analysis time.** How long the diff, graph load, and walk take. A git diff plus a cached graph walk is typically quick next to a real test run, but measure it. If you rebuild the graph from scratch on every commit, that cost can eat the gain.
2. **Impact ratio.** Over a sample of recent commits, what share of tests the selector picks. A high ratio means small savings, whatever the tool.

Selection pays off when analysis time is small and the impact ratio is low. It pays off least on fast suites, where the analysis costs about as much as the tests it skips.

## When a code graph beats a hand-built dependency map

A hand-built map works until your repo outgrows it. [Memtrace](https://memtrace.io/) is a local code graph tool that connects functions, callers, APIs, and tests across your repository for developers and coding agents.

You or your coding agent query that graph through MCP before the next edit and see the blast radius up front. Memtrace does not run or skip tests itself. It answers which callers and tests a change touches, so you can feed that answer into your selection step. The Community tier is free, and Pro is $9/month; see the [plans page](https://memtrace.io/plans) for query limits.

Prices and plan limits verified as of December 2026.

## FAQs

### Is it safe to skip tests in a production CI/CD pipeline?

Yes, if you pair selection with a fallback. Run the full suite when shared config, build files, migrations, environment variables, or unmapped paths change, and schedule a periodic full run on main. A failure that only the full run catches means your dependency map has a gap. Fix the map, and selection stays safe.

### Can I use test impact analysis for end-to-end (E2E) tests?

Only with a coarser map. An E2E test crosses many modules, so import-level selection picks nearly all of them or misses real links. Map E2E tests to features or services instead, and run the complete E2E set on merge or on a schedule. Use fine-grained selection for unit and integration tests.

### What is the difference between --changed and --since-last-run in Vitest?

`--changed` selects tests related to files git reports as changed, so it works on a fresh checkout. `--since-last-run` compares against the previous run and needs a local cache. It may miss files the previous run never loaded. Use `--changed` in CI and `--since-last-run` for local watch loops.

### How do I handle tests that don't directly import the changed code?

Invert your module dependency graph so each module points to its dependents, then run a breadth-first walk from the changed modules. The walk collects every transitive dependent, including modules several import levels away. Select the tests tied to that full set. Track visited modules so circular imports do not loop forever.

### How much time does the analysis itself add compared to the tests saved?

Measure it on your repo. A git diff plus a cached graph walk is usually small next to a real test run, but rebuilding the graph on every commit can erase the gain. Compare analysis time against the time of the tests you skip across a sample of recent commits. On fast suites, selection pays off least.

## Conclusion

Finding affected tests comes down to four moves: diff the change, map files to modules, walk the reversed dependency graph, and run only the tests tied to the result. A fallback to the full suite covers config, build files, migrations, and anything you cannot map.

Start by measuring your impact ratio on a sample of recent commits. If most changes touch half your suite, fix coupling before you invest in selection. If the ratio is low, wire up the diff-and-walk script first, then add the fallback policy before you trust it in CI.