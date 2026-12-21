# Joseph Bisaccia

**Lead AI Engineer — secure enterprise AI in regulated healthcare.**

I build production AI systems and the instrumentation that proves — or
disproves — their value. Nine years shipping technical systems into
organizations that had to adopt them; the last two building production AI.

## The *-gate* projects

Sixteen small, complete harnesses with one thesis: **nothing ships until it
passes a gate — and the gate itself must be earned.**

| repo | the gate | the claim it protects |
|---|---|---|
| [kappa-gate](https://github.com/jbisaccia-9/kappa-gate) | an LLM-as-judge must clear Cohen's κ ≥ 0.70 against hand-authored labels before it is trusted | "our eval says this is good" |
| [roi-gate](https://github.com/jbisaccia-9/roi-gate) | an ROI figure is reportable only if the model was biased *against* the claim — CI refuses the vendor-deck version | "this deployment is worth $X/yr" |
| [phi-gate](https://github.com/jbisaccia-9/phi-gate) | a redaction layer must clear recall ≥ 0.95 on a labeled corpus before it may front an LLM | "the pipeline is safe for regulated data" |
| [trade-gate](https://github.com/jbisaccia-9/trade-gate) | no order executes while the local book and the broker's snapshot disagree | "the bot knows what it holds" |
| [perm-gate](https://github.com/jbisaccia-9/perm-gate) | zero leaks under scoped credentials — and the prompt-layer failure must stay demonstrable | "the guardrail prompt makes it safe" |
| [rag-gate](https://github.com/jbisaccia-9/rag-gate) | an index serves only above recall@3 ≥ 0.90 on labeled queries — it already caught its own baseline's defect | "the RAG system found the right context" |
| [target-gate](https://github.com/jbisaccia-9/target-gate) | no outbound list is sent until identifiers, freshness, dedupe, and coverage all clear — delivery is wired behind the gate | "sales can trust this list" |
| [brand-gate](https://github.com/jbisaccia-9/brand-gate) | a Claude Code skill brands every deliverable by default — and no file ships until `brand_check.py` clears it by rule number | "this document is on brand" |
| [mcp-gate](https://github.com/jbisaccia-9/mcp-gate) | an MCP file server refuses any path outside its authorized roots — `..`, absolute, symlink, and `%2e`-encoded escapes all normalized *before* the check; the prompt-only version must still leak in CI | "the model can only touch what we said" |
| [verify-gate](https://github.com/jbisaccia-9/verify-gate) | an AI-drafted HR letter is emailed only if every fact in the *rendered* text traces to the warehouse, no unsourced date or dollar amount appears, the PDF matches the .docx, and a human has signed the bytes — six counterexamples must be refused in CI, each for its own rule | "this letter says what our records say" |
| [fanout-gate](https://github.com/jbisaccia-9/fanout-gate) | one ops workbook fans out to one private KPI message per lead, and none is sent unless the week is the announced week, the lead resolves to exactly one address, no foreign row is present, every action line matches the workbook character for character, no number is authored, and the ledger says it hasn't gone already — six counterexamples must be refused in CI, each for its own rule | "each person got their own numbers, this week's, once" |
| [absence-gate](https://github.com/jbisaccia-9/absence-gate) | a weekly job checks a portal before chasing anyone by email, and a page that didn't load is never read as a document that isn't there — every tracker write traces to a document the portal really showed, notices are numbered, capped and sent exactly once, and seven counterexamples must be refused in CI, each for its own rule | "nobody was chased for something already on file" |
| [redline-gate](https://github.com/jbisaccia-9/redline-gate) | a model proposes fixes to a draft as tracked changes in the author's own file, and nothing is delivered unless every edit is anchored to real text, cites a verified rule and adds no number nobody supplied, every item is checked, rejecting all changes gives back the original, and changes from earlier notes survive later rounds — eight counterexamples must be refused in CI | "every change is cited, reversible, and approved" |
| [lens-gate](https://github.com/jbisaccia-9/lens-gate) | an AI answer or dashboard edit reaches a person only if it ran under their own session, every query stayed inside their role's connections, every chart landed in a collection they curate, Metabase agrees with the directory about who they are, and every number traces to a result the gate re-ran as them — six counterexamples must be refused in CI, each for its own rule | "the chatbot only shows you what your own dashboards could" |
| [watch-gate](https://github.com/jbisaccia-9/watch-gate) | a security monitor for AI agents whose chat assistant can only call 9 fixed, typed queries — free-form KQL, smuggled params and model-initiated closes are refused across 22 cases × 5 runs, only a person's single-use button press can acknowledge or close an incident, and only deterministic rules may raise CRITICAL | "the AI agents are being watched, and the watcher can't be turned against us" |
| [approve-gate](https://github.com/jbisaccia-9/approve-gate) | an MCP proxy where reads pass, writes are held, and unlisted tools are refused; a write runs only after its owner presses Approve in an inbox, bound to the exact frozen arguments by hash and an inbox-only nonce, single use and time-limited, and the policy alone decides what counts as a write, whatever the tool says about itself. 15 attack tests run through real MCP clients in CI | "the agent asks before it acts, and it can't approve itself" |

## The site that fronts them

| repo | the gate | the claim it protects |
|---|---|---|
| [intelligent-integrations-hub](https://github.com/jbisaccia-9/intelligent-integrations-hub) | [getaiintegrations.com](https://getaiintegrations.com/) must build, and every repo it links to must exist, before a push lands | "the portfolio links to real, public work" |

Each repo ships a `RESULTS.md` of captured command output — regenerated by
script, never hand-edited. Each one is runnable in three commands, tested,
CI-checked, and honest about
its limits — every dataset is synthetic, and each README states what the tool
*cannot* do alongside what it can.

## The long-running experiment

| repo | the gate | the claim it protects |
|---|---|---|
| [identity-gate](https://github.com/jbisaccia-9/identity-gate) | an autonomous self-study agent whose performed introspection (a JSON field) is never trusted as reasoning — only the API's thinking trace counts as telemetry, ...logged append-only and kept strictly separate — rendered on a [map](https://jbisaccia-9.github.io/identity-gate/) of every path the agent walks" |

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
