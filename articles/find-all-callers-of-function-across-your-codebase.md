---
title: "Find All Callers of Function Across Your Entire Codebase"
description: "Learn how to find all callers of function across your codebase: IDE Find Usages, text search, runtime tracing, and code graphs for hidden callers."
ogTitle: "Find All Callers of a Function: IDE, Search, Runtime, and Graphs"
ogDescription: "Static analysis misses string-based, dynamic, and cross-repo callers. Stack IDE Find Usages, text search, runtime tracing, and code graphs for a complete caller list."
date: 2026-12-22
image: ./find-all-callers-of-function-across-your-codebase.webp
imageAlt: "Call hierarchy tree showing a function and the callers found across a codebase"
---

# Find All Callers of Function Across Your Entire Codebase

To find all callers of a function, select it in your IDE and run Find Usages or Call Hierarchy for static callers. Then run a plain text search to catch string-based and dynamic references, and confirm the real caller at runtime with a debugger or stack trace. For cross-repository or cross-language lookups, query a code graph. Each layer catches what the previous one misses, so you stack them instead of trusting one.

## What does it mean to find all callers of a function?

A caller is any place in your code that invokes a function. That sounds simple until you count the ways a call can happen: a direct call, a call through an interface, a callback passed as an argument, a handler registered by name in a config file.

Two terms matter here. A **direct reference** is a spot where the function's name appears in source and the compiler can resolve it. A **call graph edge** is a relationship between two functions: A calls B. Edges include direct references, but they also include calls that only resolve at runtime, such as virtual dispatch or reflection.

Find Usages gives you references. A complete caller list needs edges.

The gap matters because a missed caller breaks a refactor quietly. You rename a parameter, change a return type, or delete a function that looked unused, and the failure shows up in production instead of at compile time.

It also costs time. One large-scale study found professional developers spend about 58% of their time on activities related to program comprehension. Separate research in IEEE Transactions on Software Engineering found developers spend an average of 35 percent of their work time navigating between source files. Treat these as general research findings, not current figures for your team. They still point the same direction: reading and navigating code takes a large share of the job, so a repeatable method for finding callers pays off.

## Step 1: Run Find Usages and Call Hierarchy in your IDE

Start in your IDE. It knows your language's syntax and scoping rules, so it resolves most direct calls faster and more precisely than any text tool.

1. **Select the function symbol.** Place your cursor on the function name, either at its definition or at any call site.
2. **Run Find Usages or Find All References.** In most editors this sits in the right-click menu or under a shortcut. The IDE returns a list of candidate call sites.
3. **Open Call Hierarchy.** This view shows callers of the function, then callers of those callers, so you see transitive impact. Expand it a few levels to see how far a change reaches.
4. **Filter the results.** Separate production code from tests, and note which hits are definitions, imports, or comments instead of calls.
5. **Save the list.** Copy the file and line of each caller somewhere you can check them off.

Read the output as a list of candidates, not a final answer. The IDE reports what static analysis can prove. It stays silent on anything it cannot resolve, and silence looks the same as "no callers." The next section covers what falls into that gap.

## Why does my IDE miss some function calls?

Your IDE misses calls because static analysis reads source text without running it. It reports only the links it can resolve before the program starts, and several common patterns break that.

- **Reflection.** Code that looks up a method by name at runtime leaves no reference for the IDE to follow.
- **Dynamic dispatch.** When a call goes through an interface, base class, or duck-typed object, the IDE often can't tell which implementation runs, or lists every possible one.
- **Callbacks registered by string name.** Event handlers, route tables, and plugin registries often bind a function through a string key.
- **Generated code.** Code produced at build time may not exist in the editor's index.
- **Config-driven wiring.** YAML, JSON, or XML files can name a function that source code never mentions directly.

Here is a worked example. You have a function `sendInvoiceEmail`. Find Usages reports zero callers, and it looks dead. But a job scheduler config contains the line `task: "sendInvoiceEmail"`, and the scheduler loads functions by name at startup. The function is live. Delete it on the IDE's word and the nightly billing job fails.

Static analysis shows what the code can say about itself. Runtime tracing shows what actually executed. Each answers a question the other can't, so the next steps add text search and runtime confirmation.

There is a second, quieter failure to watch for: too many results instead of too few. When a function is declared on an interface with many implementations, Find Usages may list every call site for every implementation, and you cannot tell which ones reach the code you plan to change. Narrow the search by starting from the specific implementation, not the interface, and check the result against a stack trace before you trust it.

## Step 2: Use text search to catch string-based references

Text search finds every literal occurrence of a function name, including the ones static analysis cannot resolve. Use it to surface callers that reach the function through strings, config, or templates.

1. **Search the whole repo for the exact name.** Run your editor's project-wide search or `grep -rn "sendInvoiceEmail".` from the repo root. Turn on whole-word matching so you skip partial hits.
2. **Include non-code files.** Search config files, templates, build scripts, docs, and fixtures. This is where string-based wiring lives.
3. **Compare against your IDE list.** Any hit that Find Usages did not return is a candidate dynamic caller. Open each one and read the surrounding lines.
4. **Search variants.** Try the name in snake_case, camelCase, and kebab-case, since a registry or route table may spell it differently.
5. **Add each real hit to your list.** Mark it as string-based so you remember it needs runtime confirmation.

Text search has hard limits. It returns false positives from comments, log messages, and unrelated functions that share the name. It also ignores scope and receiver, so `save` on one class looks identical to `save` on another.

Treat every hit as a lead to read, not a confirmed call. Text search widens your list. It does not prove anything about execution.

A few habits make the search more useful. Exclude vendored folders, build output, and minified bundles, because they bury real hits under copies of the same name. Search test directories on purpose, since tests often call a function in ways production code does not, and they show you which behaviors the team already relies on. If your repo mixes languages, run the search once per language convention, because a Python function exposed to a JavaScript client may appear under a different spelling on each side.

## Step 3: How can you verify the real caller at runtime?

A debugger or stack trace shows which function called yours on a real run. Use it to confirm the candidates from steps 1 and 2, and to settle any hit you could not classify.

1. **Set a breakpoint at the function's first line.** Alternatively, add a temporary log statement that prints the current stack trace on entry.
2. **Exercise the code path.** Run the app, a test, or the scheduled job that should reach the function.
3. **Read the call stack.** The frame directly below your function is its immediate caller. The frames beneath it show the full chain that led there.
4. **Repeat for each trigger.** Run the happy path, the error path, and any background or scheduled path you found in your text search.
5. **Remove the temporary logging.** Don't commit debug output.

If you cannot attach a debugger, a logged stack trace works in most languages. Print the trace on entry, run the scenario, and read the lines above your function. In a service you cannot pause, log the trace behind a sampling flag so you capture a few real calls without flooding the logs. For code that only runs in production, a short-lived trace in a staging environment with realistic traffic is safer than guessing from the source.

Back to `sendInvoiceEmail`: the breakpoint fires when the nightly job runs, and the stack shows the scheduler loading it by name. That confirms the string-based hit is a real caller.

Runtime tracing proves this path happened, not that no other path exists. A caller that runs only at quarter end, or only under a feature flag, stays invisible until something triggers it. Treat a runtime result as confirmation of a caller, not proof that your list is complete.

## How do you find callers across multiple repositories?

IDE search stops at the boundary of the project you have open. If a function is called from a service in another repo, or from code in another language, Find Usages never sees it. Text search can reach those repos only if you clone and search each one by hand.

A code graph solves this by indexing functions, callers, APIs, and tests into one structure you can query. Instead of scanning text, you ask the graph who calls a function and get edges back, across repos and languages once they are indexed together.

[Memtrace](https://memtrace.io/) is a local code graph tool that connects functions, callers, APIs, and tests across a repository for developers and their coding agents. You and your coding agents query it before making edits, so you see the blast radius before the next change. It connects to your existing coding tools via MCP and keeps the graph current as the codebase evolves, so the answer reflects the code as it stands now.

A graph still has limits. It reflects what was indexed, so a caller that exists only as a runtime string can still need the text search and tracing steps above. Use the graph for breadth and the earlier steps for dynamic cases.

To try it, the Community tier is free and includes 1,000 graph queries per month, then 50 per day.

## Which method should you trust for which situation?

Match the method to the situation, and note the failure mode for each.

| Situation | Method to trust | Failure mode to watch |
|---|---|---|
| Single repo, static language | IDE Find Usages and Call Hierarchy | Silent on reflection and string-based calls |
| Dynamic dispatch | Call Hierarchy, then runtime trace | Lists every implementation, or none |
| String-based wiring | Text search, then runtime trace | False positives from comments and same-named functions |
| Monorepo | Code graph, then text search | Stale index, generated code |
| Multi-repo | Code graph | Repos missing from the index |
| Legacy or less common language | Text search plus runtime confirmation | Weak or absent IDE tooling |

Language-specific tooling varies. In dynamic or unusual setups, lean on text search and runtime confirmation.

Before any refactor, run this checklist:

1. Run Find Usages and Call Hierarchy.
2. Text search the name, including config and templates.
3. Confirm every string-based hit at runtime.
4. Query a code graph if callers could live in other repos.

## FAQs

### Can I find all callers of a function without an IDE?

Yes. Run a project-wide text search with `grep -rn "functionName".` from the repo root, then read each hit to separate real calls from comments and same-named functions. It covers string-based references well but ignores scope, so confirm important hits with a stack trace.

### How do I find callers of a function in a monorepo?

Start with your IDE if the whole monorepo is open in one project, then add a text search across every package. For callers spread across services or languages, a code graph that indexes the full repository returns caller edges without you opening each package.

### Does Find Usages work for interface or virtual method calls?

Partly. Most IDEs list the call sites that reference the interface method, and some list every implementation. They often cannot tell which implementation runs, so confirm the real target with a breakpoint or stack trace on the implementation you care about.

### How do I find callers of a function that is called through a callback or event handler?

Search for the string or key the handler is registered under, since the function name may never appear at the call site. Check event bus registrations, route tables, and config files. Then set a breakpoint inside the handler and trigger the event to see the real caller.

### What is the difference between callers and callees?

Callers are the functions that invoke your function. Callees are the functions your function invokes. Callers tell you what a change might break. Callees tell you what your function depends on. Call Hierarchy views usually let you switch between the two.

### How do I find unused functions that have no callers?

Find Usages returning zero results is a candidate, not a verdict. Text search the name for config and string-based references, then check whether an exported or public function is called from other repos. Confirm at runtime before you delete anything.

## Conclusion

No single method returns a complete caller list. Your IDE gives you static callers, text search adds string-based references, runtime tracing confirms which ones execute, and a code graph covers other repos and languages.

Before your next refactor, run the first three layers on the function you plan to change, and note every hit you could not confirm. If any caller could live outside the open project, check a code graph before you delete or rename anything.