# Pull Request Blast Radius: Measure Impact Before Merging

![Diagram showing a code change radiating outward to dependent features, services, and users](pull-request-blast-radius-measure-impact-before-merging.webp)

- [What Is Pull Request Blast Radius?](#what-is-pull-request-blast-radius)
- [Why Measure Impact Before Merging?](#why-measure-impact-before-merging)
- [Steps 1 and 2: List the Changes and Trace the Dependency Chain](#steps-1-and-2-list-the-changes-and-trace-the-dependency-chain)
- [Steps 3 to 5: Check Shared State, Audit Outputs, and Rank Severity](#steps-3-to-5-check-shared-state-audit-outputs-and-rank-severity)
- [How Can You Visualize Blast Radius With a Code Graph on GitHub?](#how-can-you-visualize-blast-radius-with-a-code-graph-on-github)
- [Pull Request Blast Radius in Python and When a Local Code Graph Helps](#pull-request-blast-radius-in-python-and-when-a-local-code-graph-helps)
- [Static vs. Runtime Analysis, Monorepos, and Feature Flags: Limits and Fixes](#static-vs-runtime-analysis-monorepos-and-feature-flags-limits-and-fixes)
- [FAQs](#faqs)
  - [What does blast radius mean in AI-assisted code review?](#what-does-blast-radius-mean-in-ai-assisted-code-review)
  - [How is blast radius different from diff size or lines changed?](#how-is-blast-radius-different-from-diff-size-or-lines-changed)
  - [How do you calculate the blast radius of a code change?](#how-do-you-calculate-the-blast-radius-of-a-code-change)
  - [Can a CI bot measure pull request blast radius automatically?](#can-a-ci-bot-measure-pull-request-blast-radius-automatically)
  - [How do feature flags reduce the blast radius of a merge?](#how-do-feature-flags-reduce-the-blast-radius-of-a-merge)
  - [Does blast radius analysis work across multiple repositories?](#does-blast-radius-analysis-work-across-multiple-repositories)
- [Conclusion](#conclusion)


To measure a pull request's blast radius, list every changed file and function, trace all direct and indirect callers up to user-facing features, check shared state like database columns, audit data leaving the codebase, then rank the affected users and systems by failure severity. Diff size alone never tells you this.

A ten-line change can break checkout. A thousand-line change can touch nothing anyone uses. This guide walks through a five-step method you can run on any pull request, then covers tooling and what static analysis cannot see.

## What Is Pull Request Blast Radius?

Pull request blast radius is the set of features, users, and systems that could break if a change ships with a defect. It measures reach, not size. Diff size counts lines changed. Blast radius counts what those lines connect to.

Take a one-line edit to a date-parsing helper. The diff looks trivial. But if that helper feeds invoicing, reporting, and an export job, one bug fails three features at once. A large diff that renames variables inside a private function may reach nothing outside it.

One historical case shows the extreme: a software failure traced to a single changed character reportedly cost 1.6 billion dollars. Treat it as one dramatic example, not a typical outcome. A tiny diff can still carry a huge reach.

The gap between size and reach is widening. In 2026 LinearB benchmarks covering 8.1 million pull requests, AI-assisted pull requests held 408 changed lines at the 75th percentile, against 157 for those written without AI. Larger diffs make it harder to eyeball what a change touches. You need a method, not a hunch.

## Why Measure Impact Before Merging?

Measuring before you merge costs less than finding out in production, and review attention is the scarce resource. Larger diffs arrive faster, and fewer get a careful human read. Faros AI data shows that in organizations with high AI adoption, pull requests merged with no human review rose 31.3% in 2026.

A blast radius check tells you where to spend limited review time. Run a quick pre-check first. A pull request deserves a deeper look when it has any of these signals:

1. It edits a function with many callers, or one called from several modules.
2. It changes a database column, schema, or migration.
3. It touches a shared utility, base class, or configuration default.
4. It alters an API response, event payload, or file format that other teams consume.
5. It modifies authentication, billing, or data-deletion paths.
6. It has no test coverage on the changed lines.

If none of these apply, a standard review is probably enough. If two or more do, work through the full method below.

## Steps 1 and 2: List the Changes and Trace the Dependency Chain

The first two steps turn a diff into a map of what depends on it. Start from the changes, then walk outward through the callers.

**Step 1: Identify the primary changes.** List every file and every specific function modified in the pull request. Work at the function level, not the file level. A file with one edited function and nine untouched ones has a much smaller starting set than the file name suggests. Include renamed, deleted, and signature-changed functions, since those break callers directly.

**Step 2: Trace the dependency chain.** For each changed function, find all direct callers. Then find the callers of those callers. Keep going until the path reaches a user-facing feature: an endpoint, a UI action, a scheduled job, or a message consumer. Direct callers show immediate exposure. Indirect callers show how far the effect travels.

A worked example:

1. The pull request changes `normalize_currency()` in a shared utilities module.
2. Direct callers: `calculate_invoice_total()` and `format_price_label()`.
3. `calculate_invoice_total()` is called by the checkout endpoint and the monthly billing job.
4. `format_price_label()` is called by the product page and the order-confirmation email.

One edited function now reaches four user-facing features. That is the real size of the change, and no line count would have shown it.

## Steps 3 to 5: Check Shared State, Audit Outputs, and Rank Severity

Callers only cover code paths. The last three steps cover what code shares and what it sends out, then turn the map into a ranking.

**Step 3: Check shared state.** Look for database columns, global variables, caches, and config values that the changed code reads or writes. Other features may rely on them without ever calling your function. If the pull request changes how `orders.status` is written, every report, webhook, and dashboard that reads that column is in the radius, even if no call path links them.

**Step 4: Audit data outputs.** Find anything that leaves the codebase: API responses, events on a queue, exported files, webhooks, log formats that a parser reads. Ask who consumes each one. Another team's service or a customer's integration will not show up in your call graph, and it will break without a stack trace on your side.

**Step 5: Rank by severity.** Map every reached feature back to the users and systems behind it, then rank by how bad a failure would be. A broken admin report and a failed payment are not equal.

A reviewer checklist and severity table:

| Severity | Typical reach | Review response |
|---|---|---|
| High | Payments, auth, data deletion, external consumers | Second reviewer, targeted tests, staged rollout |
| Medium | Core user flows, shared utilities with many callers | Full review, confirm test coverage on callers |
| Low | Internal tools, single-caller helpers | Standard review |

Write the ranked list in the pull request description. It gives the reviewer a place to start.

## How Can You Visualize Blast Radius With a Code Graph on GitHub?

A code graph stores functions, callers, and dependencies as nodes and edges, so steps 1 and 2 become a query instead of a manual search. You select a changed symbol and read off its reverse paths: every caller and every transitive consumer.

On GitHub, the usual pattern is a pull request check. A CI job runs on each pull request, finds the symbols touched by the diff, and posts the blast radius summary as a comment or status check. For example, a GitHub Actions job can post a comment listing the affected endpoints and jobs, so the reviewer sees the affected features before opening a single file. That makes pull request blast radius on GitHub visible at review time, not after a rollback.

Speed matters if this is going to run in CI. One experiment testing a pull request-based change impact analysis approach returned results in 7.4 to 22.43 seconds. That was a single study on its own set of repositories, so read it as a sign that automated checks can be fast, not a promise for your codebase.

Graphify is one example of a graph-based tool. It builds a code graph to trace reverse paths, callers, and transitive consumers of changed symbols, then generates a blast radius summary. It runs in the cloud, and its pricing is not publicly listed. Other options exist, including scripts you write yourself, and the right pick depends on where your code can live.

Read the output with care. Graph edges are impact candidates, not proof of runtime behavior. Per graphify.homes, such graphs may miss dynamic dispatch, runtime registrations, and feature-flag behavior. Use the graph to narrow the search, then confirm the risky paths by reading the code or running tests.

## Pull Request Blast Radius in Python and When a Local Code Graph Helps

A lightweight Python script can cover small repos. Parse each module with the `ast` module, record imports and function call sites, then build a reverse map from each function to its callers. Take the functions changed in the diff and walk that map upward until you reach entry points like route handlers or job runners. That is steps 1 and 2 in about a hundred lines.

The script has limits. It resolves names by string match, so it struggles with dynamic calls, decorators, and methods on inherited classes. It rebuilds from scratch on every run. And it knows nothing about tests, APIs, or shared state unless you add each by hand.

A persistent local code graph fixes the rebuild problem and links functions to their APIs and tests without hand-written wiring. [Memtrace](https://memtrace.io/) is a local code graph tool that connects functions, callers, APIs, and tests across a repository for developers and their coding agents. You and your coding agents query it before an edit to see blast radius, trace execution paths, and recall why code was written a certain way. It connects to your existing coding tools via MCP and keeps the graph current as the codebase changes.

Memtrace queries a graph before edits. It does not score pull requests or post CI comments, so treat it as the lookup layer behind your review, not a replacement for the checklist above. The [Memtrace codemap](https://memtrace.io/codemap) page shows how the graph models a repo.

The Community tier is free: 1,000 graph queries per month, then 50 per day. That is enough to try the approach on one repository before you decide whether a script or a persistent graph fits your team.

## Static vs. Runtime Analysis, Monorepos, and Feature Flags: Limits and Fixes

Static analysis shows what the code can reach. It cannot show what the code does at runtime. Dynamic dispatch, runtime registrations, and feature-flag branches hide edges from any graph, so treat static output as candidates and confirm the risky paths with runtime traces or tests. Reading a graph also takes judgment: a caller that appears in the graph may sit behind a condition that never runs in production, and a consumer that matters may not appear at all.

Scope changes the method. In a monorepo, one graph covers every consumer, so a reverse-caller query finds them all. That also means a single shared package can have a very wide radius, so rank any change to a widely imported module higher by default. Across repositories, a change to a shared library or API contract reaches consumers your graph never indexed. Search each dependent repo for the changed symbol, and check published API schemas.

Feature flags shrink the radius after the fact. Ship the change dark, expose it to a small cohort, and a defect reaches a fraction of your users. Rank flagged changes lower only if the flag works and you can switch it off fast.

AI-generated pull requests raise the stakes. At the 75th percentile they carry 408 changed lines, and in organizations with high AI adoption, pull requests merged with no human review rose 31.3%, so run the checks before merge.

| Situation | Technique |
|---|---|
| Hidden dynamic calls | Runtime tracing plus targeted tests |
| Monorepo change | Reverse-caller query on one graph |
| Shared library or API | Search dependent repos and schemas |
| High-severity change | Feature flag and staged rollout |
| Large AI-assisted diff | Full five-step pass before approval |

## FAQs

### What does blast radius mean in AI-assisted code review?

It means the features, users, and systems a change could break if it ships with a defect. With AI-assisted pull requests, diffs run larger, so reviewers can't judge reach by eye. Measuring blast radius shows where a reviewer should spend limited attention before approving.

### How is blast radius different from diff size or lines changed?

Diff size counts how many lines changed. Blast radius counts what those lines connect to: callers, shared state, and outputs other systems consume. A one-line edit to a shared helper can reach more features than a thousand-line change inside a private function.

### How do you calculate the blast radius of a code change?

List every changed function, trace direct and indirect callers up to user-facing features, check shared state such as database columns, audit data leaving the codebase, then rank affected users and systems by failure severity. The result is a ranked list a reviewer can act on.

### Can a CI bot measure pull request blast radius automatically?

Yes. A CI job can build a code graph, find the symbols touched by a diff, and post a summary of affected callers on the pull request. The output lists candidates only, so a reviewer still confirms the risky paths.

### How do feature flags reduce the blast radius of a merge?

A feature flag lets you ship a change to a small cohort first, so a defect reaches fewer users. If something breaks, you switch the flag off instead of rolling back a deploy. The flag only helps if it is tested and quick to disable.

### Does blast radius analysis work across multiple repositories?

It works, with more effort. A single repository's graph can't see consumers in other repos. For shared libraries or APIs, search each dependent repository for the changed symbol and check published schemas, or index several repositories into one graph.

## Conclusion

A pull request's blast radius is the reach of its changes, and you measure it by tracing callers, shared state, and outputs, then ranking by failure severity. Diff size is a poor stand-in. Static graphs narrow the search but cannot confirm runtime behavior.

On your next pull request, run the six-signal pre-check first. If two or more signals fire, list the changed functions and trace their callers to a user-facing feature before you approve.
