# AI Code Review With Call Graph Context Finds Hidden Bugs

![Diagram of a call graph showing a changed function with its callers and callees highlighted as the review blast radius](ai-code-review-with-call-graph-context-finds-hidden-bugs.webp)

AI code review with a call graph traces the callers and callees of every changed function. It then feeds the model that two-hop blast radius alongside the diff. The model sees the code a change can break, including files outside the pull request, not an isolated patch or a pile of noisy retrieved chunks. The examples below are illustrative, not case studies.

A diff-only reviewer misses bugs in callers and callees outside the pull request. Call graph context closes that gap and spends fewer tokens doing it. This guide covers the five-step slicing procedure, contrasts it with plain retrieval, and lists tools that set up a local graph.

## What is AI code review with call graph context?

AI code review with call graph context gives the model the changed code plus the functions that call it and the functions it calls. The call graph is a map of which function invokes which. Walking that map from a change tells you what the change can touch.

Blast radius is the set of functions and files a change can affect. If you rename a parameter in `parse_order()`, the blast radius includes every function that calls `parse_order()` and every function `parse_order()` calls. A reviewer who sees only the edited lines cannot tell whether those callers still pass the right arguments.

A diff shows what changed. It does not show who depends on it. Say a pull request makes `get_user()` return `None` instead of raising an error. The diff looks clean, but three callers in other modules still expect a user object, and none of them appear in the patch.

Graph context fixes this with structure. The reviewer gets the diff, the direct and indirect callers of the changed function, and the contracts of the functions it calls. Those are the places a regression hides.

The graph narrows the input to code connected to the change. You get the relevant callers, not every file that shares a word with the diff.

## How much does call graph context improve bug detection and cut token costs?

Shallow graph context can cut review token use by up to 95.1% while keeping review accuracy, according to IEEE SMC research from 2026. That figure is an upper bound from one study. Treat it as the ceiling, not a typical result on your repo.

The mechanism is simple. A graph slice sends the model the changed function, its callers, and its callee contracts, and skips unrelated files. Fewer irrelevant tokens means a smaller bill and less noise for the model to sort through.

On bug detection, Eidon claims its structural graph compression lets AI surface 4.5× more bugs than manual file browsing, per its [2026 study](https://eidon.dev/study). This is a vendor-reported claim, not an independent benchmark. Weigh it accordingly, and run your own comparison on a few past pull requests where you know the bugs.

A model reviewing a two-hop slice sees the code that matters and little else.

To test this yourself:

1. Pick five merged pull requests with a known post-merge bug.
2. Run your reviewer on the diff alone and record what it flags.
3. Run it again with the graph slice and record the token count and findings.
4. Compare both runs.

Your own numbers tell you more than any published figure.

## Step 1 and 2: Find the changed lines and extract the calls they touch

The first two steps turn a pull request into a short list of changed functions and the calls inside them. Every later step depends on getting this list right.

**Step 1: Identify the modified lines.** Parse the git diff to find exactly which lines changed. Run `git diff --unified=0 base...head` to get hunks with no surrounding context. Each hunk header, such as `@@ -42,3 +42,5 @@`, gives you the file and the new line range. Collect those ranges per file.

**Step 2: Extract the calls from those segments.** Use the changed line numbers to pull out only the function or class calls inside the modified code. Parse each file into a syntax tree, find the nodes that fall within your line ranges, and record two things:

1. The functions and classes that were edited.
2. The calls those edited sections make to other functions.

Limit extraction to the changed segments. A 2,000-line module with a 6-line edit should yield a handful of symbols, not hundreds.

Resolve each call to its definition. A call to `validate(order)` should map to the specific `validate` in your repo, not a same-named function in a vendored package, or the callers you trace will be wrong. A language server or a tree-sitter based indexer handles this well.

You now hold a set of changed symbols and the calls they touch. That set seeds the backward trace in the next steps.

## Step 3 and 4: Trace callers backward and limit the blast radius to two hops

Tracing backward from a change finds the functions that depend on it, and that is where bugs outside the pull request live. AI can find bugs in files the PR never touched, but only if you hand it those files.

**Step 3: Trace the call graph backward.** Start from each changed symbol in your seed set. Walk the call graph in reverse to find every function that calls it directly. Then find who calls those functions. Those are your indirect callers.

Take `get_user()` again. Direct callers might be `render_profile()` and `check_permissions()`. An indirect caller is `handle_request()`, which calls `render_profile()`. If `get_user()` now returns `None`, a bug can surface in any of the three.

**Step 4: Filter to a two-hop blast radius.** Keep only functions within two hops of the change:

1. Hop 0: the changed function itself.
2. Hop 1: its direct callers, plus the functions it calls.
3. Hop 2: the callers of those callers.

Stop there. Past two hops, the link to the change weakens and the context grows fast. A widely shared utility can pull in a large share of the codebase after a few more hops. Two hops keeps the slice small enough to review and wide enough to catch the usual regressions.

Match the technique to the diff size. The outside-diff slicing approach is tuned for pull requests of roughly 10 to 50 modified lines, according to [opendatascience.com's 2025 write-up](https://opendatascience.com/context-engineering-for-ai-code-reviews-fix-critical-bugs-with-outside-diff-impact-slicing/). On very large diffs, the slice balloons. Split the work by directory or by commit instead.

## Step 5: Build the context block for the LLM, and how it differs from RAG

The context block is the single prompt payload the model reads. It holds three things: the diff, the identified callers, and the callee contracts. A contract is a callee's signature, its documented behavior, and what it returns or raises.

**Step 5: Assemble the block.** Keep the layout fixed so the model learns where to look:

```
## Diff
(the unified diff)

## Callers (hop 1 and 2)
(function body or signature + the line that calls the changed code)

## Callee contracts
(signature, return type, raised errors for each function the change calls)
```

Add one instruction above it: flag any caller that breaks under the new behavior, and name the file and line. Send callers as short excerpts around the call site, not whole files. That keeps the block lean.

**How this differs from RAG.** Retrieval-augmented generation fetches chunks by text similarity. It embeds the diff, then pulls the chunks that read most like it. That finds code that looks related, not code that is related.

A caller of `get_user()` may share no vocabulary with the diff. Similarity search ranks it low or drops it. A call graph follows the actual invocation edges, so that caller lands in the slice every time. Structure finds the dependency. Similarity guesses at it.

RAG also returns near-duplicates and unrelated files that happen to match, which spends tokens on noise. The hop limit bounds a graph slice, so its size stays predictable. This bounded, structural approach is what keeps the token count low.

## Which MCP tools set up a local code graph for your repository?

You can build the graph by hand with a parser and a script, but an indexer saves the work. Two options connect to coding agents over MCP.

**code-review-graph** indexes a repository into a local SQLite graph and serves blast radius and call chain context to AI clients. It needs Python 3.10+ and a manual build step, and its pricing is not publicly listed. One caveat: for very small diffs, the query result can occasionally be larger than the original diff text. For tiny changes, check the output size before you send it.

[Memtrace](https://memtrace.io/) is an adjacent option. It builds and maintains a local code graph that connects functions, callers, APIs, and tests across your repo. Your agents query it over MCP before the next edit to see blast radius, trace execution paths, and recall why code was written a certain way. It keeps the graph current as the codebase changes, so you skip the manual rebuild.

Memtrace does not review pull requests or post comments. It supplies the graph your reviewer or agent queries. You still run the five-step slice and the model call yourself.

Memtrace plans, per:

1. Community: free, with a capped number of graph queries per month, then a daily limit.
2. Pro: a paid tier with a higher monthly query allowance and no daily throttle.
3. Pro+: a pricier tier with a larger monthly query allowance.
4. Teams: a per-seat plan with unlimited queries and self-hosted MemDB.
5. Enterprise: custom pricing with SSO and air-gapped MemDB.

To set up either tool, index the repo once, point your MCP client at the server, and query for callers of a changed symbol. Then check that the callers it returns match a manual search.

## How do you run graph-based review in a CI/CD pipeline?

Moving the five steps into CI means running them on every pull request, with no manual work from the author. Build the job in this order:

1. **Index on checkout.** Check out the PR head and the base branch, then build or refresh the graph before anything else runs. A graph built on the wrong commit gives you callers that no longer exist.
2. **Slice on diff.** Run `git diff --unified=0 base...head`, extract changed symbols, trace callers backward, and cut to two hops.
3. **Call the model.** Send the context block with your review instruction. Set a token ceiling on the block and fail the step cleanly if the slice exceeds it.
4. **Post comments.** Map each finding to a file and line from the callers section, then post it through your CI provider's pull request review API.
5. **Cache the graph.** Reuse the index between runs and update only the files the diff touched.

Two pitfalls cause most failures. A stale graph reports callers that no longer exist and misses new ones, so rebuild it or verify the commit hash on every run. An oversized diff blows past the 10 to 50 line range the technique targets, so detect it early and split the review by directory or skip it.

Prices and plan limits verified as of December 2026.

## FAQs

### Can AI find bugs in files not included in the current pull request?

Yes, if you give it those files. A call graph traces the callers and callees of each changed function, so the context block includes code outside the diff. A caller that breaks when a return value changes shows up in the slice even though the pull request never touched it. Without the graph, the model sees only the patch and cannot flag what it never received.

### How much can I save on AI tokens by using a code graph?

One 2026 IEEE SMC study reports large token savings from shallow graph context with review accuracy kept intact. That is an upper bound from one study, not a typical result. Your savings depend on repo size and diff shape, so measure token counts on a few past pull requests with and without the slice before you commit to a number.

### Does call graph context work for large pull requests, or only small ones?

It works best on small to mid-size changes. The outside-diff slicing technique is tuned for pull requests of roughly 10 to 50 modified lines, per opendatascience.com's 2025 write-up. On large diffs the two-hop slice grows quickly and loses its token advantage. Split big pull requests by directory or commit, then review each piece on its own.

### How do I run graph-based review in a CI/CD pipeline instead of locally?

Run the same five steps as a job on each pull request. Index the repo on checkout, slice the graph from the diff, send the context block to the model, and post findings through your CI provider's review API. Cache the index between runs and check that it matches the PR commit. Cap the block size so one huge change cannot stall the job or inflate your bill.

### Is a call graph the same as retrieval-augmented generation for code?

No. Retrieval-augmented generation pulls chunks by text similarity to the diff, which finds code that reads like the change. A call graph follows actual invocation edges, which finds code that depends on the change. A caller can share no vocabulary with the diff and still break. The graph includes it every time, and its size stays bounded by the hop limit.

### What does a two-hop blast radius include, and why stop at two hops?

It includes the changed function, its direct callers and callees, and the callers of those callers. Past two hops the link to the change weakens and the context grows fast, since a widely shared utility can pull in hundreds of functions by hop four. Two hops keeps the slice small enough to review and wide enough to catch most regressions.

## Conclusion

AI code review with a call graph catches bugs that a diff alone hides, because it hands the model the callers and callee contracts within two hops of every change. It also sends far fewer tokens than dumping files by similarity, with large savings reported in one study.

Start by testing it on five of your own merged pull requests with known bugs. Compare token counts and findings with and without the slice, then move the steps into a CI job once the numbers hold up on your repo.