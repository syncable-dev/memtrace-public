---
title: "Switch From Sourcegraph Without Losing Code Search Power"
description: "Switch from Sourcegraph before Cody ends in 2027. Get a step by step migration plan for rules, prompts, and a local code graph over MCP today."
ogTitle: "Switch From Sourcegraph Without Losing Code Search Power in Your Workflow"
ogDescription: "Cody reaches end of life on January 31, 2027. Learn how to move rules and prompts, choose a replacement assistant, and rebuild code search context locally with an MCP code graph."
date: 2026-12-06
image: ./switch-from-sourcegraph-without-losing-code-search-power.webp
imageAlt: "Diagram of a code graph connecting a new AI coding assistant to repository symbols over MCP"
---

# Switch From Sourcegraph Without Losing Code Search Power

To switch from Sourcegraph, pick a replacement assistant (Cursor, Continue, Claude Code or Amp), move your coding standards into instruction files, then rebuild code understanding with a local code graph exposed over MCP. Chat history cannot be exported. Migrate your rules and prompts, not your conversations.

Swapping an editor plugin is the easy part. Keeping the context your agents relied on is harder: callers, symbols, and history. This guide walks through the migration in the order you do it.

## Is Sourcegraph Cody Being Discontinued, and What Does That Mean for You?

Yes. Sourcegraph Cody reaches end of life on January 31, 2027. The Free and Pro plans were already discontinued in July 2025, so Cody is now available only through Sourcegraph Enterprise contracts.

Sourcegraph shifted its focus to retrieval infrastructure instead of a standalone assistant plugin. If you use Cody today, the plugin is on a clock. Your replacement path depends on whether your team sits inside an Enterprise contract.

Three things need replacing, not one:

1. **The plugin.** The chat and autocomplete surface in your editor.
2. **The search-backed context.** Cody pulls files, symbols, and history into chat through Sourcegraph's code search.
3. **The workflow around it.** Saved prompts, repo lists, and team conventions.

Most teams plan for the plugin and forget the search-backed context. A new assistant with no structural context starts from zero on every repo, and quality drops there.

Cost adds pressure. Sourcegraph Enterprise starts at a minimum annual contract of $16,000, per codeindex.ai's vendor-reported figure. For individuals and small teams, that puts Cody out of reach.

## How Much Does Sourcegraph Enterprise Cost Compared With the Alternatives?

Sourcegraph Enterprise requires a minimum annual contract starting at $16,000, according to [codeindex.ai's 2026 pricing breakdown](https://codeindex.ai/blog/cody-pricing) (vendor-reported). This guide relies on no other Sourcegraph figure. The alternatives sit in different cost bands, and none of them require an annual contract to start.

| Tool | Where it runs | Relative price tier | Best fit |
|---|---|---|---|
| Sourcegraph Cody | Cloud | Budget tier, but Enterprise contract only | Organizations already under a Sourcegraph Enterprise agreement |
| Cursor | Desktop app | Premium tier | Developers who want multi-file agentic edits in a VS Code fork |
| Continue | Editor extension | Budget tier | Teams that want to bring their own model |
| Claude Code | Official API, terminal | Mid tier | Developers comfortable working in a CLI session |
| Amp | Cloud | Premium tier | Former Cody users who want the Sourcegraph-recommended path |

The table understates one point. Cody's budget-tier price came bundled with an Enterprise contract, so the contract was the real cost. Amp adds per-minute Orb compute fees on top of its tier, and Claude Code requires a paid Claude Pro or Team plan.

For scale, one market report put Greptile's average contract value at about $2K. That is a different product category, but it shows how far below an Enterprise search contract most code tools price.

## Which Assistant Should You Switch To? Cursor, Continue, Claude Code or Amp

Match the assistant to your team profile, not to a ranking. No third-party tool is officially sanctioned as a Cody replacement, and adoption is already broad: 91% of engineering organizations use AI coding assistants, per DX data. Daily users report saving 4.1 hours per week.

1. **Amp: for teams that want the closest lineage.** Amp is an independent agentic product spun out from Sourcegraph, and Sourcegraph recommends it for former Cody Free and Pro users. It is not a drop-in Cody successor. It runs changes in hosted Orbs, charges per-minute compute, and supports bring-your-own-key. This is the switch from Sourcegraph Amp path.
2. **Cursor: for developers who want everything in the editor.** Cursor is a VS Code fork with multi-file edits and native indexing. It relies on semantic embeddings rather than a full code graph, and it does not support JetBrains IDEs directly.
3. **Continue: for teams that want to pick their own model.** The extension supports VS Code and JetBrains with local or API models. One caution: Cursor acquired the project in June 2026, and the repository went read-only with no further bug fixes or security patches. The open-source version still runs, but you maintain the risk.
4. **Claude Code: for terminal-first developers.** It reads code, edits files, and runs commands in an interactive CLI session. Adoption reached 24% in the US and Canada by January 2026, per [JetBrains Pulse survey data](https://blog.jetbrains.com/research/2026/04/which-ai-coding-tools-do-developers-actually-use-at-work/).

None of them replaces Sourcegraph's structural search on its own, whichever you pick. That gap comes up later in this guide.

## Can You Export Sourcegraph Chat History and Prompts? A Pre-Migration Checklist

Can you export Sourcegraph chat history and prompts? No. Sourcegraph Cody has no documented export path for chat history, so treat those conversations as gone. Migrate what made them useful: your prompts, rules, and team conventions.

Work through this checklist before your Cody access ends:

1. **Collect saved prompts.** Copy every custom prompt into a single file in your repo. Name each one by task, such as "write tests for this module."
2. **Capture snippets you reused.** If a chat produced a pattern your team adopted, paste it into your docs with a one-line note on when to use it.
3. **List your repositories.** Record which repos Cody indexed, so you can rebuild context for the same set.
4. **Write down team conventions.** Naming, error handling, test layout, review rules. If it lived in people's heads or in chat answers, put it in a file.
5. **Note your search habits.** For example, record the queries you ran most often: "who calls this function" or "where is this config read." You will rerun those against the new setup to check parity.

The last item pays off most. A saved list of real queries gives you a test set, so you can run old and new tooling against the same questions.

## How to Set Up Your New Editor and Carry Over Your Coding Standards

Install the editor, import your profile, then write your standards into an instruction file. This is one workable approach, not a standard method, and it fits any assistant that reads project-level instructions. Start with Cursor and the setup takes two steps.

1. **Install Cursor and import your VS Code profile.** Cursor is a VS Code fork, so your existing extensions and settings come across on first launch [S1]. Keybindings and themes carry over with them.
2. **Map your coding standards to `.github/copilot-instructions.md`.** Put your always-on guidance in this file: naming rules, preferred libraries, test conventions, and the do-not-touch list [S2]. The file gives the assistant your standards on every request, which replaces the saved prompts you collected in the checklist above.

Keep the file short and concrete. "Use named exports; never default exports" gives the assistant a rule it can follow. "Write clean code" does not.

To keep your instructions next to the code, use this switch from Sourcegraph GitHub pattern: the file lives in the repo, goes through pull requests, and gives every teammate the same rules.

JavaScript and TypeScript repos need no special handling. The assistant reads them like any other project, and your lint and format configs keep working.

Test on one repository first. Practitioner threads on Reddit give the same advice: move a single repo, run your saved query list against it, then roll the setup out to the rest. Searches for switch from Sourcegraph Reddit mostly turn up this pattern, so a staged move is the safe default.

The editor now knows your rules. It still does not know how your code connects. That is the next problem.

## How Do You Switch From Sourcegraph and Keep Code Search Power?

You keep it by adding structure back. Sourcegraph Cody pulled files, symbols, and history into chat through code search. Most replacement assistants retrieve differently, and each method drops something.

**Search-backed retrieval** finds text. Zoekt-style text search works as a baseline: fast, exact, and good for "where does this string appear." It returns matches, not relationships. It cannot tell you who calls a function or what breaks when you change it.

**Agentic RAG** lets an agent search, read files, and search again. Cursor leans on semantic embeddings rather than a full code graph, and Claude Code reads code and runs commands in a CLI session. Both can find relevant files. Both can miss three things:

1. **Callers.** The function you edit may be called from places the agent never opened.
2. **Blast radius.** Without a map of dependents, the agent cannot size a change before it makes it.
3. **Tests.** The tests that cover a function are often named nothing like it, so retrieval skips them.

Sourcegraph's Deep Search and agentic RAG both answer questions by reading code. The difference is how much connected structure each starts with before the next edit.

To close the gap, give your agents a graph of the repo, not more text to read. The next section shows how to build one.

## Rebuild Code Context With a Local Code Graph Over MCP

[Memtrace](https://memtrace.io/) is a local code graph tool that gives AI coding agents structural context for your repository. It builds and maintains a graph that connects functions, callers, APIs, and tests. Your assistant queries that graph over MCP before it edits, so it sees blast radius and traces execution paths instead of guessing from text matches. It connects to your existing coding tools and sits alongside Cursor, Continue, Claude Code, or Amp.

1. **Connect Memtrace to your assistant over MCP.** Add it as an MCP server in the editor or terminal agent you chose.
2. **Run the BGI scan.** Build a behavioral graph of your codebase with the BGI scan command [S3]. Expect the first scan to take longer than later ones, since it maps every function, caller, API, and test in the repo before the graph starts tracking edits.
3. **Rerun your saved queries.** Ask "who calls this function" and "what covers this module," then compare the answers against your old Cody results. A text search returns every file that mentions the name. The graph returns the actual callers and the tests that cover them, which is the structural answer text search could not give.

Memtrace keeps the graph current as the repo changes. You scan once, and the graph tracks your edits.

For a concrete check, take one query from your saved list, such as "who calls this function." A text search answers with every file that contains the function name, including comments and unrelated matches. The graph answers with the functions that call it and the tests that cover it, so you can size a change before you make it.

Memtrace pricing scales with query volume, and the Community tier is free to start with.

Prices and plan limits verified as of December 2026.

## FAQs

### Is Sourcegraph Cody being discontinued?

Yes. Cody reaches end of life on January 31, 2027, and its Free and Pro plans were already discontinued in July 2025. It is now available only through Sourcegraph Enterprise contracts. If you still use it, plan your move before the end date so you have time to test a replacement on a single repository first.

### What is the best alternative to Cody for individuals?

It depends on how you work. Cursor suits developers who want everything inside a VS Code fork. Claude Code suits terminal-first work. Amp is the path Sourcegraph recommends for former Free and Pro users. Pair whichever you pick with a code graph so you keep caller and test context.

### Can I still use the open-source version of Continue?

You can run it, but it is no longer maintained. The repository went read-only in June 2026 after Cursor acquired the project, and it receives no bug fixes or security patches. Pin your version, watch for vulnerabilities yourself, and weigh that risk before standardizing a team on it.

### Is there a way to export my Sourcegraph chat history or saved prompts?

No export path exists for chat history. Copy your saved prompts, reused snippets, repo lists, and team conventions into files in your repository instead. Those files, plus a list of your most common search queries, carry the real value of your Cody workflow into the new setup.

### How is Sourcegraph Deep Search different from standard agentic RAG?

Both answer questions by reading code. The difference is the structure each starts with. Standard agentic RAG searches, reads files, and searches again, so it can miss callers, blast radius, and tests that share no keywords with the target. A code graph supplies those relationships directly before the agent acts.

### Does Amp work for teams that are not on Sourcegraph Enterprise?

Amp is an independent agentic product spun out from Sourcegraph, not an Enterprise add-on. It runs on cloud-hosted Orbs, charges per-minute compute fees, and supports bring-your-own-key. Sourcegraph points former Cody Free and Pro users to it, so an Enterprise contract is not the entry requirement.

## Conclusion

Leaving Sourcegraph costs you chat history, which cannot be exported, and structural context, which you can rebuild. Pick an assistant that fits your team, move your standards into instruction files, and add a local code graph so your agents see callers, tests, and blast radius before they edit.

Start with one repository. Run your saved query list against the new setup, and expand only once the answers match what Cody gave you.