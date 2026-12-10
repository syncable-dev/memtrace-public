# Self Hosted Code Intelligence: Setup Without Data Leaving

![Diagram of a self hosted code intelligence stack inside a private network with outbound traffic blocked](self-hosted-code-intelligence-setup-without-data-leaving.webp)

To run self hosted code intelligence without data leaving your network, host the model on your own hardware, run a completion engine like TabbyML, an agent like OpenCode or a workspace platform like Coder against it, and add a local code graph for context. You then need to block outbound traffic yourself, and this guide gives you the checks to confirm the block holds.

Sending proprietary code to a cloud AI vendor is a real risk for many teams. Self-hosting is now practical. This guide follows the order your team does the work: scope the requirement, pick tools, size hardware, deploy, connect clients, add repo context, and verify.

## What "data never leaves" means for self-hosted code intelligence

Data never leaves means four things stay inside your network: source code, prompts, model responses, and the metadata around them. That metadata includes file paths, repo names, and usage telemetry.

Start by writing the requirement down. Decide which repositories are in scope, which are regulated or contractual, and whether "inside the network" means a private cloud, an on-prem rack, or a fully air-gapped segment. Each answer changes later choices.

The market is moving fast. GMI reports the AI code tools market reached a valuation of USD 7 billion in 2025. Trust has not kept pace: Stack Overflow's 2025 developer survey found that 46% of developers do not trust AI tool output accuracy, up from 31% the year before.

Hosting the model locally fixes where code goes. It does not fix accuracy, and it does not stop leaks on its own. Telemetry, agent calls to external model providers, and update checks can all send data out. Treat each as its own line item in your requirement.

A short scoping list helps:

1. Name the repos that must never touch a third-party API.
2. Decide whether prompts and chat history count as sensitive. They usually do.
3. Decide whether the network is isolated or merely private.
4. Assign an owner for egress rules.

## Which self-hosted AI coding assistant fits your team: TabbyML, OpenCode or Coder?

These three tools do different jobs, so you may need more than one. TabbyML completes code, OpenCode runs as an agent, and Coder manages the environments where work happens.

TabbyML is a self-hosted completion engine. It runs on local GPUs or Apple Silicon and serves suggestions and chat without code leaving the network. OpenCode is an open-source terminal agent and desktop app. It connects to more than 75 model providers, including local models through Ollama. Coder is a self-hosted control plane that defines development environments with Terraform and runs AI coding agents on your own infrastructure.

| Tool | Primary job | Where it runs | Model sources |
|---|---|---|---|
| TabbyML | Code completion and chat | Your own GPU or Apple Silicon hardware | Local models such as StarCoder or CodeLlama |
| OpenCode | Terminal and desktop coding agent | Developer desktop or terminal | 75+ providers, including local models via Ollama |
| Coder | Workspace control plane with agents | Your own infrastructure | Models you connect to its agents |

For centralized governance, Coder fits best. It provisions workspaces from standardized templates and keeps the agent loop on infrastructure you control. Per hysenlabs.com, it also keeps API keys out of workspaces. It needs a PostgreSQL 13+ database for production, and its agent loop runs in the control plane, which can add latency compared with agents running locally.

OpenCode suits individual developers and small teams. Its defaults often allow file edits and shell commands without asking, so you must configure "ask" rules (per balazscsorba.com). Popularity does not signal quality: the OpenCode repository reached roughly 212.5k GitHub stars by October 2026, and Coder gained 3,480 stars over a 115-day period. Both numbers measure attention, not security.

On cost, Coder and OpenCode have paid plans. TabbyML's pricing is not publicly listed.

TabbyML reportedly delivers 85 to 90% of GitHub Copilot's completion quality, according to one third-party review at baeseokjae.github.io. Treat that as a single-source estimate, not a benchmark, and test it on your own code.

## What hardware does a self-hosted LLM for coding need?

A self-hosted LLM for coding needs a GPU or Apple Silicon machine with enough memory to hold the model and serve your developers at once. Model size drives memory. Developer count drives concurrency.

TabbyML runs on local GPUs or Apple Silicon, and it needs dedicated GPU hardware for acceptable performance. Its notes cite a consumer card like an RTX 3060 as a floor, not a target for a team. Completion quality depends heavily on the model you pick, whether StarCoder, CodeLlama, or another coding model.

Size in three steps. Pick the model first: a larger model needs more GPU memory and gives better output. Then count concurrent users, because ten developers typing at once load the host differently than two. Finally, choose between one shared host and several. One host is simpler to secure and patch. Several hosts add capacity and fault tolerance but multiply the machines you must lock down.

Start small and measure. Run a pilot with a handful of developers, watch response times during working hours, and add capacity only where requests queue. Don't size from vendor marketing numbers.

Cost matters too. One third-party review reports that for teams with 25+ developers, Tabby's hardware costs pay back in under seven months. That figure comes from a single source and applies only to larger teams. Smaller teams should compare against per-seat SaaS pricing themselves, including power, maintenance, and the staff time to keep the host patched.

## How to set up a self-hosted copilot step by step

A self-hosted copilot setup follows one sequence: provision the host, deploy the completion engine, point it at local weights, join it to the internal network, and prove it works offline.

1. **Provision the host.** Stand up the GPU or Apple Silicon machine from the sizing step. If your team uses Coder, create the workspace from a standardized template so every developer starts from the same environment.
2. **Deploy the completion engine.** Install TabbyML on that host. It runs entirely on local hardware, so no code goes to a vendor API.
3. **Load local weights.** Download your chosen model, such as StarCoder or CodeLlama, to internal storage. For an air-gapped segment, transfer the files through an approved internal path and check their hashes. Completion quality depends heavily on this choice.
4. **Connect it to the internal network.** Bind the service to an internal address, put it behind your reverse proxy or VPN, and require authentication. Do not expose it to the public internet.
5. **Index your repositories.** Point Tabby at the repos in scope. Indexing may need manual updates or a cron job to stay current.
6. **Verify offline operation.** Cut the host's outbound route and confirm completions and chat still work. If anything fails, something is calling out.

Run this sequence on a pilot group first. Fix what breaks, then widen access.

## How to connect your IDE and a self-hosted coding agent like OpenCode

Editors and agents connect to the local model through an internal endpoint, so completions, chat, and agent edits all run on infrastructure you control. Set the endpoint once, then verify each client.

For editors, install the TabbyML extension in VS Code or your JetBrains IDE. Set the server URL to your internal Tabby address and add the access token. Every suggestion now goes to your host, not a vendor.

For an open source AI coding agent, OpenCode is the common pick. It is a terminal agent and desktop app that connects to more than 75 model providers, including local models through Ollama or private API keys. Pick a local provider only. One config line pointing at a cloud provider breaks the self-hosted setup.

Lock down the agent before anyone uses it. OpenCode's defaults often allow file edits and shell commands without asking, so add "ask" rules for both (per balazscsorba.com). The desktop app was still beta as of late 2026. Each enabled MCP server also adds to your token context costs, so enable only what you need.

Adoption is still early. Stack Overflow's 2025 survey found only 31% of developers currently use AI agents. You are not behind, and a small pilot is reasonable.

If you run Coder, the agent loop executes in the control plane on your infrastructure, which keeps API keys out of workspaces. Check config files in version control for any external model URL before rollout.

## Give your self-hosted assistant memory with a local code graph

A self-hosted model keeps code private, but it does not know your repo's structure. Completion and agent loops still guess at callers, APIs, and tests they cannot see.

That gap shows up as broken callers and missed tests. An agent edits a function without knowing what depends on it.

[Memtrace](https://memtrace.io/) is a code graph and memory layer for AI coding agents that gives them structural context about a repository. It builds and maintains a local code graph that connects functions, callers, APIs, and tests across a repository. Your agents query the graph before the next edit to see blast radius, trace execution paths, and recall why code was written a certain way. It connects to your existing coding tools through MCP, so it works alongside OpenCode or an editor setup like the one above. It keeps the graph current as the codebase changes.

Memtrace does not replace Tabby, OpenCode, or Coder. It adds structural context to them.

Deployment depends on your plan:

- **Community, Pro, and Pro+:** these plans are not self-hosted.
- **Teams, $29/seat/month:** unlimited graph queries with self-hosted MemDB, an organization workspace, and seat pool enforcement.
- **Enterprise, custom pricing:** SSO, air-gapped MemDB, and deployment support.

Include maintenance in your cost comparison. Self-hosting adds hardware, patching, and staff time, while a SaaS subscription bundles them. A graph layer on the Teams plan adds a per-seat cost on top of that infrastructure. Weigh both against how often your agents currently break things they could not see.

## How do you verify nothing leaves your network?

Verify it with tests, not trust. Self-hosting the model does not stop telemetry, agent calls to external providers, or update checks from sending data out, so check each path:

1. **Block egress by default.** Deny all outbound traffic from the model host, workspaces, and developer machines. Allow only the internal destinations you name. In practice, that means a default-deny firewall rule on the model host's subnet, a forward proxy with an allowlist for anything that must reach out, and internal DNS that does not resolve public domains for these hosts.
2. **Turn off telemetry.** Check the config of every tool for usage reporting and disable it.
3. **Audit provider settings.** Search agent config files for any external model URL or API key. OpenCode connects to 75+ providers, so one stray line can route prompts to the cloud.
4. **Watch DNS and proxy logs.** Look for lookups or connections to unfamiliar domains during normal use.
5. **Run an offline test.** Cut the outbound route and confirm completions, chat, and agent edits still work.
6. **Handle updates by hand.** In air-gapped segments, move new model weights and tool versions through an approved internal path and check their hashes.

Prices and plan limits verified as of December 2026.

## FAQs

### Is a self-hosted AI coding assistant as good as GitHub Copilot?

It can come close, depending on the model you run. One third-party review at baeseokjae.github.io estimates Tabby delivers 85 to 90% of Copilot's completion quality. That is a single-source estimate, not an independent benchmark. Test your chosen model on your own repositories before you commit.

### Does OpenCode send my code to the cloud?

Only if you point it at a cloud provider. OpenCode connects to more than 75 providers, including local models through Ollama. Configure a local provider, add "ask" rules for file edits and shell commands, and check your config files for any external URL.

### Can I run these tools in a fully air-gapped environment?

Yes, with planning. TabbyML runs entirely on local hardware, and Coder runs agents on your own infrastructure. You must move model weights and updates in through an approved internal path. Memtrace offers air-gapped MemDB on its Enterprise plan.

### Do I need a GPU to run a self-hosted LLM for coding?

For a team, yes in practice. TabbyML needs dedicated GPU hardware for acceptable performance, though it also runs on Apple Silicon. Model size and the number of concurrent developers set how much memory you need, so pilot first and measure.

### How do I know no code is leaving my network?

Block outbound traffic by default, disable telemetry, and review DNS and proxy logs for unknown destinations. Then cut the outbound route and confirm everything still works. If a tool fails offline, it was calling out.

### Which self-hosted tool fits a team that needs centralized governance?

Coder fits best. It provisions workspaces from standardized templates and keeps the agent loop on infrastructure you control. It needs a PostgreSQL 13+ database for production. Pair it with a local completion engine and a code graph layer.

## Conclusion

Self-hosted code intelligence works when you treat it as a stack. Run the model on hardware you control, pick a completion engine, agent, or workspace platform for each job, and add repo structure so agents stop guessing. Then block outbound traffic and test that the block holds.

Start with a scoping list of repos that must stay inside the network, then pilot one tool with a few developers behind a default-deny egress rule. Run the offline test before you widen access.