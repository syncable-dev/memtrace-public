# Detect Breaking Changes Before Merge Without Extra Tooling

![Terminal showing a git three dot diff of a branch against its fork point with changed function signatures highlighted](detect-breaking-changes-before-merge-without-extra-tooling.webp)

To detect breaking changes before merge without extra CI tooling, diff your branch against its fork point with git, review the changed public signatures in the GitHub PR file view, and check callers of every changed function. Text diffs miss structural and runtime breaks, so pair them with caller tracing and an API-spec diff.

This guide starts with what git and GitHub already give you. Each step adds one check and says where it stops working.

## Why you need to detect breaking changes before merge

A breaking change is any edit that makes existing callers fail or behave differently: a renamed function, a removed parameter, a tightened type, a changed default. The code compiles on your branch. The failure shows up somewhere else.

This happens often. A study of 317 real-world Java libraries found that 14.78% of API changes broke backward compatibility (IEEE, 2017). That is roughly one change in seven.

Most teams have no automated net underneath. A 2026 scan by SpecShield of repositories that publish OpenAPI specs found that 95.3% run without any automated breaking-change detection in CI ([SpecShield](https://specshield.io/blog/95-percent-no-compatibility-gate), vendor-reported).

Agent-authored changes add pressure. Preliminary 2026 research found that 13.0% of analyzed changes to OpenAPI specs in agent-authored pull requests contain at least one breaking change (Zenodo).

In a small repo you can read every changed line. In a large one you cannot. The steps below keep that effort bounded.

## How do you diff your branch against its fork point with git?

Compare your branch to the commit where it split from the base, not to the base's current tip. That commit is the fork point, the common ancestor. Diffing against it shows only what your branch changed.

Use the three-dot form:

```bash
git fetch origin
git diff origin/main...HEAD
```

Three dots tell git to diff from the merge base to your branch head. Two dots compare the two tips directly:

```bash
git diff origin/main..HEAD
```

The two-dot version also includes everything that landed on `main` after you branched, and those changes show up as if you removed them. That noise hides real breaks.

Narrow the output to the files that matter:

```bash
git diff --stat origin/main...HEAD
git diff origin/main...HEAD -- src/api/ src/lib/
```

`--stat` gives you a file-level summary first. Then read the diffs for public surfaces only.

To see the fork point itself:

```bash
git merge-base origin/main HEAD
```

If you review a detached branch or a long-lived feature branch, pin the range to that hash. Your review stays stable while `main` moves.

You can also save the diff to a file and read it in your editor, where you can search across it:

```bash
git diff origin/main...HEAD > /tmp/branch.diff
```

Searching that file for `-export`, `-def `, or `-function` lines quickly surfaces removed public symbols, which are the most common source of hard breaks.

Scan the output for these lines:

1. Removed or renamed exported functions, classes, and constants.
2. Changed parameter lists, return types, or thrown errors.
3. Edits to config schemas, environment variables, and CLI flags.

Three dots show only your branch's changes; two dots include everything that landed on main after you branched. Either way, you see text only. The diff does not tell you who calls what.

## Step 2: Review the pull request in GitHub for breaking changes

Your pull request is the second pass. GitHub's file comparison view shows the same merge-base diff as Step 1, with review tooling on top.

Follow this sequence:

1. Open the pull request in GitHub [S1].
2. Select the **Files changed** tab to open the file comparison view [S2].
3. Go through files one at a time and tick the **Viewed** checkbox on each as you finish it [S3].

The Viewed checkbox earns its place on a large diff. It collapses reviewed files and keeps a count, so you always see what you have not yet read.

Review order matters. Start with public surfaces: exported signatures, API route handlers, schema files, package manifests, and config. Read tests and internal helpers last. A test that changed alongside a signature often means the signature is a break.

Write down what you find as you go. A short list in the PR conversation, such as "`parseConfig` lost its second parameter; callers in `cli/` and `server/` need updating," gives the author something concrete to answer. It also leaves a record for the next reviewer, so nobody has to redo the same search.

For each changed public symbol, ask three things:

- Did a parameter get removed, reordered, or retyped?
- Did the return shape or error behavior change?
- Does the PR description admit the change, or stay silent about it?

Silent breaks are the risk. Manual review misses breaking changes that are not obvious in a text diff. GitHub's review interface can also lag on very large diffs, so split oversized PRs or review file groups separately.

This method works on GitHub with no setup. It relies on the reviewer noticing, and a line diff cannot show you the callers that will break. The next section covers why.

## Can git diff detect breaking changes on its own?

No. Git diff shows which lines changed. It does not know which of those lines belong to a public contract, and it cannot see who depends on them.

A line-based diff treats a renamed parameter and a reformatted comment the same way: as text. It misses structural changes. A function moved to another module looks like a deletion plus an addition. A type narrowed from `string | number` to `string` is a one-line edit with a wide effect. A default flipped from `true` to `false` touches one character.

It also cannot see the other side of the contract. The break happens in a caller outside the diff, so the diff never shows it.

Structure-aware diffing closes part of that gap. An AST-based diff compares the parsed syntax tree, so it reports "parameter removed from `parseConfig`" instead of a block of changed lines. It ignores formatting and recognizes moves.

Even automated approaches miss breaks. Research on JavaScript APIs found that detection tools identify between 43% and 80% of breaking changes ([TU Delft, 2017](https://repository.tudelft.nl/file/File_90e935e2-699d-4d17-a588-63a6a05498b0)). That study is from 2017 and covers JavaScript, so read the range as a rough ceiling, not a current benchmark for your language.

The Java findings point the same way: a diff alone does not flag the changes that break compatibility.

## Step 3: Diff API contracts with oasdiff

If your service publishes an OpenAPI spec, you can diff the contract itself. oasdiff compares two OpenAPI specifications and reports backward-incompatible changes with a human-readable changelog.

Check out the base spec next to your branch's spec, then run it:

```bash
git show origin/main:openapi.yaml > /tmp/base.yaml
oasdiff breaking /tmp/base.yaml openapi.yaml
```

The output lists removed endpoints, new required request fields, narrowed response types, and similar contract breaks. A non-empty result means you should stop and read before you merge.

Spec changes break often. Preliminary research on agent-authored pull requests found that 13.0% of analyzed OpenAPI changes contain at least one breaking change. And most projects that publish specs have no automated gate at all.

Two limits apply. Plan around both.

First, oasdiff is an added tool, not native git, so this step breaks the "no extra tooling" goal. Run it by hand from your terminal and you add nothing to CI, but you do add a binary to your machine.

Second, it only sees what the spec describes. It cannot detect behavioral changes where response content shifts while the schema stays the same. If your spec is out of date, it reports nothing at all. Step 4 covers what it misses.

## How do you check for behavioral breaking changes that schemas miss?

Behavioral breaks leave signatures and schemas untouched. The contract on paper is the same. The behavior is not. No diff shows these, so a reviewer has to look for them on purpose.

Walk the changed code with this checklist:

1. **Changed defaults.** A flag, timeout, page size, or retry count with a new default changes every caller that relied on the old one.
2. **Error behavior.** A function that returned `null` now throws, or a 404 became a 400. Callers with a narrow `catch` or status check fail silently.
3. **Ordering and shape.** Results sorted differently, a list that may now be empty, a field that may now be `null`.
4. **Side effects.** A function that now writes to disk, emits an event, or skips a cache invalidation it used to perform.
5. **Validation rules.** Input that was accepted and is now rejected, or the reverse.
6. **Dependency updates.** A bumped library can change behavior your code inherits. An analysis of Maven artifacts found that 11.58% of automated dependency updates led to breaking changes for client projects (Springer, 2024).

For each hit, find the tests that cover the old behavior. If none exist, the change has no safety net, and you should say so in the PR.

A useful habit is to read the changed code as a caller would. Pick one realistic call site, run through it in your head with the old behavior and then the new one, and note any step where the result differs. If the answer changes, the change is breaking, even if every type still lines up.

Then search for callers by hand. This works on a small repo and becomes slow on a large one, which is what Step 5 addresses.

## Step 5: Trace callers and blast radius before you merge

Every changed function has callers, and a break lives in the ones the diff does not show. Before you merge, list each caller and each test that exercises the changed symbol. Plain `grep` or your editor's find-references does this on a small repo. On a large one, it misses dynamic dispatch and indirect paths.

[Memtrace](https://memtrace.io/) is a local code graph tool that maps functions, callers, APIs, and tests across your repository for developers and coding agents. It keeps the graph current as the code changes, which automates the caller lookup. You or your coding agent query the graph through MCP before the next edit to see the blast radius and trace execution paths.

Memtrace answers one question: what depends on this?

Community is free: 1,000 graph queries per month, then 50 per day. Pro is $9 per month: 5,000 graph queries per month with no daily throttle.

## Which check catches which kind of breaking change?

Match the check to the kind of change.

| Change type | Best pre-merge check | Limit |
|---|---|---|
| Public signature | Fork-point diff plus caller trace (Steps 1, 2, 5) | Text diffs miss structural moves, and even dedicated detection tools leave gaps |
| API schema | oasdiff on the base and head specs (Step 3) | Sees only what the spec describes |
| Behavioral change | Reviewer checklist and covering tests (Step 4) | Depends on reviewer attention |
| Dependency bump | Read the changelog, run the client test suite | 11.58% of Maven updates broke clients |

Prices and plan limits verified as of December 2026.

## FAQs

### Can standard git diff detect breaking changes in an API?

No. Git diff reports changed lines, not changed contracts. It cannot tell a public signature from an internal helper, and it never shows the callers that will break. Use it to find candidates, then check each changed public symbol against its callers.

### How frequently do manual reviews miss breaking changes?

No study here measures reviewer miss rates directly. Silent breaks in a text diff are the ones reviewers miss most, such as a flipped default or a narrowed type, so a deliberate checklist helps.

### What are the benefits of AST-based diffing over line-based diffing?

An AST-based diff compares parsed syntax, not text. It reports "parameter removed from `parseConfig`" instead of a block of changed lines, ignores formatting-only edits, and recognizes a function moved between files. That makes signature-level breaks far easier to spot.

### Do I need a new CI step to catch breaking changes?

Not to start. Steps 1, 2, and 4 need only git, GitHub, and a checklist. You run oasdiff from your terminal, so it adds no CI step. Even a manual routine puts you ahead of most projects that publish OpenAPI specs.

### How do I catch behavioral breaking changes that no schema describes?

Review for them on purpose. Check changed defaults, error behavior, result ordering, side effects, and validation rules. Then confirm tests cover the old behavior. If a test does not exist, the change has no safety net, and the PR should say so.

### Should I diff against the fork point or the branch tip?

Diff against the fork point. The three-dot form, `git diff origin/main...HEAD`, shows only what your branch changed. Comparing against the base tip also shows everything that landed on `main` after you branched, which buries real breaks in noise.

## Conclusion

You can detect breaking changes before merge with git and GitHub alone, but text diffs only catch what shows up as changed lines. Signature, schema, behavioral, and dependency breaks each need a different check, and the callers of a changed function sit outside the diff.

Start with a fork-point diff on your next pull request. For each changed public function, list its callers and the tests that cover it before you approve.