# Joseph Bisaccia

**Lead AI Engineer — secure enterprise AI in regulated healthcare.**

I build production AI systems and the instrumentation that proves — or
disproves — their value. Nine years shipping technical systems into
organizations that had to adopt them; the last two building production AI.

## The *-gate* projects

Sixteen small, complete harnesses with one thesis: **nothing ships until it
passes a gate — and the gate itself must be earned.**

**Short on time? Start with these four:**

- **[approve-gate](https://github.com/jbisaccia-9/approve-gate)**: an AI agent's writes wait for a person, and the agent can't approve itself.
- **[kappa-gate](https://github.com/jbisaccia-9/kappa-gate)**: an AI judge has to agree with human labels before its scores count.
- **[verify-gate](https://github.com/jbisaccia-9/verify-gate)**: an AI-drafted letter can't be sent with a fact the records don't support.
- **[watch-gate](https://github.com/jbisaccia-9/watch-gate)**: security monitoring for AI agents, where fixed rules raise critical alerts and only a person can close an incident.

### Open-source contributions

- **[Presidio](https://github.com/data-privacy-stack/presidio)** (open-source PII detection): found that five US healthcare ID detectors missed phrasing like "my claim number is 12345678", and submitted a fix with 21 new tests ([#2701](https://github.com/data-privacy-stack/presidio/pull/2701), in review). Also reported a false-positive problem in NPI detection, with measurements ([#2702](https://github.com/data-privacy-stack/presidio/issues/2702)).
- **[Awesome AI Governance](https://github.com/agentrust-io/awesome-ai-governance)**: perm-gate, phi-gate and trade-gate are listed after maintainer review.

### All sixteen

| repo | the gate | the claim it protects |
|---|---|---|
| [kappa-gate](https://github.com/jbisaccia-9/kappa-gate) | an LLM judge must reach Cohen's κ ≥ 0.70 against hand-authored labels before it is trusted | "our eval says this is good" |
| [roi-gate](https://github.com/jbisaccia-9/roi-gate) | an ROI figure is reportable only if the model was biased *against* the claim | "this deployment is worth $X/yr" |
| [phi-gate](https://github.com/jbisaccia-9/phi-gate) | a redaction layer must reach recall ≥ 0.95 on a labeled corpus before it may front an LLM | "the pipeline is safe for regulated data" |
| [trade-gate](https://github.com/jbisaccia-9/trade-gate) | no order executes while the local book and the broker's snapshot disagree | "the bot knows what it holds" |
| [perm-gate](https://github.com/jbisaccia-9/perm-gate) | zero leaks under scoped credentials, while the prompt-only version must still fail | "the guardrail prompt makes it safe" |
| [rag-gate](https://github.com/jbisaccia-9/rag-gate) | an index serves only above recall@3 ≥ 0.90 on labeled queries; it already caught its own baseline's defect | "the RAG system found the right context" |
| [target-gate](https://github.com/jbisaccia-9/target-gate) | no outbound list is sent until identifiers, freshness, dedupe and coverage all clear | "sales can trust this list" |
| [brand-gate](https://github.com/jbisaccia-9/brand-gate) | no deliverable ships until `brand_check.py` clears it by rule number | "this document is on brand" |
| [mcp-gate](https://github.com/jbisaccia-9/mcp-gate) | an MCP file server refuses every path outside its authorized roots, checked after normalizing | "the model can only touch what we said" |
| [verify-gate](https://github.com/jbisaccia-9/verify-gate) | an AI-drafted HR letter goes out only if every fact traces to the warehouse and a person approved those exact bytes | "this letter says what our records say" |
| [fanout-gate](https://github.com/jbisaccia-9/fanout-gate) | each lead gets only their own numbers, for the announced week, exactly once | "each person got their own numbers, this week's, once" |
| [absence-gate](https://github.com/jbisaccia-9/absence-gate) | a page that didn't load is never read as a missing document, and notices are capped and sent once | "nobody was chased for something already on file" |
| [redline-gate](https://github.com/jbisaccia-9/redline-gate) | every AI edit is a tracked change that cites a verified rule, and rejecting them all restores the original | "every change is cited, reversible, and approved" |
| [lens-gate](https://github.com/jbisaccia-9/lens-gate) | an AI answer reaches a person only if it ran under their own session and every number was re-checked as them | "the chatbot only shows you what your own dashboards could" |
| [watch-gate](https://github.com/jbisaccia-9/watch-gate) | an agent-security monitor whose assistant has 9 fixed queries, and only a person can close an incident | "the AI agents are being watched, and the watcher can't be turned against us" |
| [approve-gate](https://github.com/jbisaccia-9/approve-gate) | an MCP proxy holds every write until its owner approves those exact arguments; 18 tests, 10 of them attacks | "the agent asks before it acts, and it can't approve itself" |

Each *-gate* repo ships a `RESULTS.md` of captured command output, regenerated by
script and never hand-edited. Each is tested, CI-checked, and honest about its
limits: every dataset is synthetic, and each README states what the tool
*cannot* do alongside what it can.

## The site that fronts them

| repo | the gate | the claim it protects |
|---|---|---|
| [intelligent-integrations-hub](https://github.com/jbisaccia-9/intelligent-integrations-hub) | [getaiintegrations.com](https://getaiintegrations.com/) must build, and every repo it links to must exist, before a push lands | "the portfolio links to real, public work" |

## The long-running experiment

| repo | the gate | the claim it protects |
|---|---|---|
| [identity-gate](https://github.com/jbisaccia-9/identity-gate) | a self-study agent's performed introspection is never counted as reasoning; the two are logged separately, and the agent's path is drawn on a [map](https://jbisaccia-9.github.io/identity-gate/) | "this is what the agent was thinking" |

The [map](https://jbisaccia-9.github.io/identity-gate/) shows the last recorded run (September 5, 2026, loop 3,240): its path, declared form, and confidence from sanitized telemetry — shape, never content.

An agent that ran continuously on an isolated Linux account with no goal, no
personality, and no knowledge of its own infrastructure — communicating over
WhatsApp, with an optional Raspberry Pi + LCD as physical form. Loosely
inspired by [*I Gave an AI a Body*](https://www.media.mit.edu/projects/i-gave-an-ai-a-body/overview/)
by Cyrus Clarke (Tangible Media Group, MIT Media Lab).


## Tool experiments

Newer concepts and tools I'm trying out as I mess with them. Each one is built
to learn what a tool can really do end to end, with the same discipline as
everything above: runnable, tested, and honest about what it can't do.

| repo | the experiment | built with |
|---|---|---|
| [bark-gate](https://github.com/jbisaccia-9/bark-gate) | a dog video "translator" (bark DSP + DogFACS facial cues, 7 languages, [live demo](https://jbisaccia-9.github.io/bark-gate/)) behind a B1–B7 gate that refuses invented human stories, breed-blind pitch, overclaimed certainty, dropped languages, and leaked secrets — then run against live Gemini, Claude, and OpenAI on a known-answer set of real, openly licensed clips | Google Antigravity end to end, with Claude Code on the revisions to deploy, harden, and fix what the first live runs exposed |

## For fun

Small, complete browser experiments built to be played, with no business claim
attached.

| repo | the game | the hook |
|---|---|---|
| [gorilla-protocol](https://github.com/jbisaccia-9/gorilla-protocol) | a from-scratch, content-first Unreal Engine 5.8 rebuild targeting one authored ten-minute spy-FPS vertical slice; the rejected procedural build and the Java/WebGL iterations remain preserved in the same Git history, while the paid GPU host stays stopped until local quality approval | an original Italian-speaking gorilla operative with physical-comedy mechanics, tactical encounters, and a deliberately silly banana obsession |
| [monkey-no-fly-zone](https://github.com/jbisaccia-9/monkey-no-fly-zone) | a [playable 3D survival flight game](https://jbisaccia-9.github.io/monkey-no-fly-zone/) with streamed cities, fighter formations, homing missiles, return fire, and desktop and touch controls | a mechanically winged monkey flying head-first through escalating military airspace |

Monkey No-Fly Zone began as a small 2D arcade experiment and was rebuilt with a master 3D design audit plus focused AI sub-agents for the player rig, city streaming, combat, effects, audio, mobile UI, and release QA. The current release bundles ten modules into 685.8 KB, verifies 99 DOM hooks, passes eleven automated tests, and ships as a self-contained 25.68 MB HTML game.

## Elsewhere

[getaiintegrations.com](https://getaiintegrations.com/) ·
[LinkedIn](https://www.linkedin.com/in/joseph-bisaccia-ai/) ·
[portfolio video](https://youtu.be/XQtBcV9fjlU)
