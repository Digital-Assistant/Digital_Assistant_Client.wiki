# Agent backend journey: opencode-cli → pi SDK → opencode SDK

*How agentic-tdd's agent backend evolved, why the fastest option wasn't the best option, and the decision to mandate code-indexing.*

---

## Where we started: `opencode-cli`

The pipeline's first backend shelled out to the opencode CLI once per pass, via `execa`. It was the most obvious way to get the 8 passes running: transparent, easy to debug, and it used opencode's own agent config, tools, and MCP support as-is.

During regular usage, we realised that shelling out opencode has too much overhead. Every pass paid a full process boot — runtime start, config load, model resolution, tool and MCP initialisation — then threw it all away. Eight passes meant eight cold starts. We were planning more passes - maker-checker patterns for some agents, speciallised additional passes for security etc. Each additional pass will just add more It was an acceptble first step and a good POC, but it was too cumbersome for regular use.

I did some research for low overhead options i.e. if there was an SDK I could use. We quickly found out that 'pi' was a good fit given its native TS and excellent SDK. We also researched goose as we expected goose too to be widely adopted.

### Here we made some mistakes:
1. While we confirmed that 'pi' supported MCP, we did not look too deeply into it. It is only during implementation, we realised that MCPs integration is not as straight forward as we wanted.
2. We neglected going deeper into 'oh-my-pi' - https://omp.sh/ which looks very interesting in hindsight.
3. We missed looking to see if opencode itself had an SDK. 
> We missed this research due to a combination of factors: 
> 1. Low-friction of agentic development - i.e. cost of throwing away is minimal.
> 2. Cognitive fatigue and Cognitive surrender: genAI never suggested me to looking into opencode-sdk as the most obvious next step and neither did I consider opencode as in my mind, it registered as a 'heavy' tool. 
> 
> This neglect cost us extra time and effort to getting to the current optimal solution.  
> Anyway, lesson's learnt - never really skip in-depth research. *Measure twice and cut once even when you have agents and genAI.*  

## The speed win: pi SDK

We moved the agent *into* the harness process: `@earendil-works/pi-coding-agent`'s SDK creates a
session per pass in memory, exposes a typed event stream, and never forks a process. Fixed overhead collapsed from seconds to **tens of milliseconds** — measured at ~45 ms for a full eight-session run.

By every measure that mattered at the time, pi was the right default: lightest, fastest, cleanest to test, and fully in-process. It became the default backend.

We then started realising the struggles of integrating **MCP**.

Pi deliberately ships without MCP support — its design philosophy is a minimal core plus TypeScript extensions. That's a defensible stance, but for us it meant building a bridge by hand: we registered our indexer's tools as pi SDK `customTools`, each one shelling out to
`codebase-memory-mcp`'s one-shot CLI mode. It worked, and we guarded it properly (a mandatory indexer gate that proves the tools are reachable before any pass runs), but it was bespoke glue serving exactly one server.

## Why we kept looking: native MCP, not just this MCP

The bridge solved today's problem and none of tomorrow's. As the harness evolves we want *more* MCP, not less: other knowledge sources, docs, issue trackers, browser tooling, whatever a given project needs. Every one of those would have needed its own bridge — its own tool-name mapping, its own schema handling, its own error semantics.

That's a maintenance nightmare. We wanted a backend where **MCP is a first-class citizen**: declare a server in config, get its tools in every session.

That is when we re-examined opencode for **SDK** and MCP support and reliased that we wasted time and effort implementing 'pi' when the opencode solution was staring at us all along. It had exactly the shape we wanted: an embedded server (`createOpencode()`) that the harness starts once and talks to over
a local API, sessions bound per agent with their own model and permissions, a live event stream, and MCP as plain configuration. MCP tools arrive as `<server>_<tool>` — without any messy glue.

The trade-off was quantified before we committed: one server boot per run costs **~0.9 s** versus pi's ~45 ms. Since that's paid once per run — not per pass — and passes take minutes, this is absolutely acceptable.
Much smaller than the per-pass cost we started with, and in exchange the hand-written bridge is no longer required.

## Where we landed

| Backend | Shape | MCP | Fixed cost per run |
|---|---|---|---|
| **opencode SDK** *(default)* | One embedded server per run; a fresh session per pass, bound to that pass's agent | **Native** — servers declared in config | ~0.9 s (once) |
| **pi SDK** *(backup)* | Fully in-process; a session per pass | Bridged via `customTools` + one-shot CLI | ~45 ms |
| `opencode-cli` *(legacy)* | Process fork per pass | Via opencode's own config | Seconds × passes |

> We will eventually drop support for 'opencode-cli' and probably 'pi' too.

The default backend is now the **opencode SDK**. The **indexer gate starts the server** — once, before Pass 0 — hands it to the pipeline, and guarantees it's torn down on abort or when the run completes. Each pass gets a fresh session on that server, scoped to its own agent with its own model and permissions, so per-pass context isolation is preserved.

**pi stays as the backup backend** (`--backend pi`). It remains the lightest and fastest option, and it's the right fallback where the opencode server can't run. We didn't delete it (yet).

## The assumption underneath all of this: index by default

The harness assumes the target repository **is indexed** before any pass runs — the code knowledge graph is the baseline and no longer an optional accelerator.

We treat indexing as a general best practice - we think this is a no-brainer for agents. Agents orient themselves by querying structure, symbols, call chains, and change detection, rather than reading whole files. This translates to less token spend, better context, and answers grounded in the actual graph of the code resulting in significantly lower hallucinations.

That assumption is why the indexer gate has been made mandatory: it verifies the indexer is installed and reachable, that the repository's index is current, and that the MCP tool surface is connected — *before* Pass 0 dispatches. If any of that fails, the run stops with a remediation message. We would rather refuse to start than quietly run agents without the knowledge graph.

## What this journey taught us

1. **In-process was the right instinct, but not sufficient.** Startup economics pointed at pi; the tool ecosystem pointed at opencode. Both were real constraints.
2. **Don't skimp on the research.** Double check your assumptions as genAI will not do this for you. While we know this as a general principle, wasting a couple of days and a few million tokens was a suitable price for negligence. We thank our lucky stars that we researched goose-sdk enough to realise that it was not at all a good fit for our harness. 
3. **Keep backends behind a factory.** Our insistence on good architecture principles ensured that we could swap the default three times without touching the core engine, the pass definitions, or the pipeline state machine. 
