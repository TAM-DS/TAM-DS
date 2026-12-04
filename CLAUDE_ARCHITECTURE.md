# Claude Architecture: Evidence

**Tracy Manning · Data & AI Solutions Engineering | Technical Sales & Advisory | Enterprise Delivery & Governance**

Anthropic's Claude Certified Architect – Foundations exam tests five areas: agentic architecture and orchestration, tool design and MCP integration, Claude Code configuration and workflows, prompt engineering and structured output, and context management and reliability. The exam is open only to people at Claude Partner Network organizations.

This page maps each of those areas to work you can open, run and check. Every claim links to the code or the raw result behind it.

One rule runs through all of it: **Claude proposes. Deterministic code decides what is authorized. A person decides what happens.**

---

## The five-minute check

| If you have | Do this |
| --- | --- |
| 1 minute | Click through a customer onboarding at **[firstsync-demo.fly.dev](https://firstsync-demo.fly.dev)**: Claude's proposed mappings, the dry-run, approval, migration |
| 2 minutes | Read the [held-out result](https://github.com/TAM-DS/firstsync#the-held-out-org-e): 29 of 29 fields correct on an org the prompt never saw, with 9 questions asked, 9 needed and 0 extra |
| 5 minutes | `pip install git+https://github.com/TAM-DS/jackline && jackline demo`. An agent hit by a prompt injection tries to read AWS credentials, send data out and place a $2.5M trade. Every attempt is denied, throttled or sent to a human. No API key needed |

## Results at a glance

All from [FirstSync](https://github.com/TAM-DS/firstsync), scored against answer keys for 29 target fields per org. Raw output is in [`results/`](https://github.com/TAM-DS/firstsync/tree/main/results).

| | Accuracy | Cost per org, per run |
| --- | --- | --- |
| Name-matching baseline, no model | 69.0% mean | — |
| Claude Haiku 5.5, 3 runs × 5 orgs | 430/435 (98.9%) | about $0.014 |
| Claude Sonnet 5.5, 3 runs × 5 orgs | 435/435 (100%) | about $0.16 |
| Claude Sonnet 5.5, **held-out org, run once** | **29/29 (100%)**, 0 extra questions | about $0.12 |

These numbers come from a reference implementation on six synthetic orgs, not customer data. Prompts and answer keys were tuned on orgs A–D and F. Org E was held out for the final run.

---

## 1 · Agentic architecture and orchestration

| What I built | Evidence | The decision |
| --- | --- | --- |
| **FirstSync:** a single Claude agent, run on the Claude Agent SDK, that inspects a customer's Salesforce org and proposes how each field maps into a B2B product | [`agent.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) · [design spec](https://github.com/TAM-DS/firstsync/blob/main/docs/SPEC.md) | **Approval and migration are not tools.** They are CLI commands a person runs. The model cannot approve, migrate, sync or delete, because there is no tool that does any of those |
| **Penumbra:** a multi-agent investigation. Triage, then Forensics and OSINT in parallel, then Deception, then a Lead Investigator that combines the findings | [`docs/ARCHITECTURE.md`](https://github.com/TAM-DS/penumbra/blob/main/docs/ARCHITECTURE.md) · [`agents/`](https://github.com/TAM-DS/penumbra/tree/main/penumbra/agents) | **No agent framework in the trust path.** It uses a plain manager-worker graph on `asyncio`, so each hop between a model and the outside world is short enough to read and audit |
| **Penumbra model tiers:** Haiku 5.5 for triage, Sonnet 5.5 for the specialists, Opus 5.5 for the lead | [Configuration](https://github.com/TAM-DS/penumbra#configuration) | The model is matched to the job. A fast, cheap model screens 854 events, and the most capable model is kept for combining evidence across agents |
| **Jackline:** a runtime that sits underneath LangGraph, CrewAI, the OpenAI Agents SDK or the Claude Agent SDK, at the moment a tool call is about to run | [README](https://github.com/TAM-DS/jackline#what-it-is) · [`runtime.py`](https://github.com/TAM-DS/jackline/blob/main/jackline/runtime.py) | **Govern at the one point every framework shares.** It does not replace the framework. It checks the grant, then policy, rate limits, human approval and budget, then records the call to a signed ledger |

## 2 · Tool design and MCP integration

| What I built | Evidence | The decision |
| --- | --- | --- |
| **FirstSync's MCP server:** 11 tools that read, test and propose, and nothing that writes | [`mcp_server.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/mcp_server.py) · [tool list](https://github.com/TAM-DS/firstsync#what-works-today) | **Tools take a connection handle such as `org_b`, never a credential.** Sampled records are masked before Claude sees them, and every call is logged with a hash of what it returned |
| **A tool description fixed because of an eval result:** Haiku misread what `rule_test` did and proposed a field it had seen fail | [Small model against large](https://github.com/TAM-DS/firstsync#small-model-against-large) | **The tool description is part of the interface.** Haiku's error traced partly to ambiguous wording, so the description now says outright that `rule_test` runs on real values |
| **Jackline's MCP proxy:** put it in front of any MCP server in Claude Desktop, Cursor or VS Code to govern it without code changes | [MCP section](https://github.com/TAM-DS/jackline#govern-any-mcp-server-without-changing-code) · [`mcp_proxy.py`](https://github.com/TAM-DS/jackline/blob/main/jackline/mcp_proxy.py) | **Hide tools the model can never use.** `tools/list` is filtered, and denials come back as MCP tool errors so the model can re-plan instead of crashing |
| **GuardRails-MCP:** a prompt-regression tracker with four local MCP tools, published to PyPI and the official MCP Registry | [README](https://github.com/TAM-DS/guardrails-mcp) · [registry notes](https://github.com/TAM-DS/guardrails-mcp/blob/main/docs/REGISTRY.md) | **The MCP surface can't spend money or approve a release.** Paid live runs need a human at the CLI with `--acknowledge-cost`. (Its live comparison currently calls an OpenAI model. The MCP design doesn't depend on the model.) |
| **DeadBolt:** 8 rules that audit MCP configs, including `claude_desktop_config.json`, for standing credentials, auto-approved shell tools, `/` filesystem roots and unpinned servers | [MCP rules](https://github.com/TAM-DS/deadbolt#2-mcp-and-agent-authority-auditing) | **MCP configs are an attack surface.** A shell tool exposed to the model turns a prompt injection into remote code execution, so DeadBolt flags it as critical |

## 3 · Claude Code configuration and workflows

| What I built | Evidence | The decision |
| --- | --- | --- |
| **FirstSync's Claude Code setup:** a project `CLAUDE.md`, shared permissions, four hooks and a skill, all committed so anyone who clones the repo gets the same limits | [`CLAUDE.md`](https://github.com/TAM-DS/firstsync/blob/main/CLAUDE.md) · [`.claude/settings.json`](https://github.com/TAM-DS/firstsync/blob/main/.claude/settings.json) · [overview](https://github.com/TAM-DS/firstsync#building-it-with-claude-code) · [PR #15](https://github.com/TAM-DS/firstsync/pull/15) | **The agent that builds FirstSync works under the rule FirstSync enforces.** Claude Code can change code, but it can't run approve, migrate or sync, can't read the held-out org and can't edit eval results by hand |
| **Hooks that enforce rules, not just advise:** a guard that blocks with a reason, a DeadBolt scan before every commit, ruff after each edit, and an invariant check before Claude finishes | [`.claude/hooks/`](https://github.com/TAM-DS/firstsync/tree/main/.claude/hooks) · [`tests/test_invariants.py`](https://github.com/TAM-DS/firstsync/blob/main/tests/test_invariants.py) | **Tested by breaking it on purpose.** Adding a fake `mapping_approve` tool made the Stop hook fail. A staged fake AWS key was blocked at commit |
| **A project skill for evaluations:** baseline first, ask before spending, never touch org E, read every miss | [`.claude/skills/run-eval`](https://github.com/TAM-DS/firstsync/blob/main/.claude/skills/run-eval/SKILL.md) | My evaluation method, written as steps Claude Code follows the same way every time |
| **FirstSync's agent is locked down at the SDK level:** no built-in tools, an explicit allowlist of the 11 MCP tools, strict MCP config, no inherited settings, a turn cap and a dollar cap | [`agent.py`, `ClaudeAgentOptions`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) | **Least privilege is set in configuration, not left to the prompt.** `tools=[]` and `setting_sources=[]` mean the agent has no file, shell or web access to fall back on |
| **Only the environment variables the server needs are passed to it** (`FIRSTSYNC_*`, `SF_*`) | same file | The MCP subprocess gets those variables and nothing else from the parent environment |
| **Jackline and DeadBolt were built with Claude as the build agent.** I set the design and the security boundaries. Jackline then went through adversarial review and runtime hardening with a second model | [Jackline: how it was built](https://github.com/TAM-DS/jackline#how-it-was-built) · [DeadBolt](https://github.com/TAM-DS/deadbolt) | I use the same pattern I build: the model proposes, I decide what ships. DeadBolt guards Jackline's own CI |
| **ads-measurement-lakehouse, built in three phases with Claude Code as the build agent.** A project `CLAUDE.md` lists the rules the agent may not break: billing matches ground truth, never weaken an audit, erasure is proven on disk, invoices are immutable, offsets are written last | [`CLAUDE.md`](https://github.com/TAM-DS/ads-measurement-lakehouse/blob/main/CLAUDE.md) · [PR #1](https://github.com/TAM-DS/ads-measurement-lakehouse/pull/1) · [PR #2](https://github.com/TAM-DS/ads-measurement-lakehouse/pull/2) · [PR #3](https://github.com/TAM-DS/ads-measurement-lakehouse/pull/3) | **Each rule is backed by a test or a demo check, and each phase shipped as a pull request I merged with CI green.** The checks caught real bugs during the build: a timezone bug that made snapshot expiry do nothing, a watermark that never counted late data, and 142 old manifests still holding an erased viewer's id |
| **A Claude Desktop config for Jackline** | [`examples/claude_desktop_config.json`](https://github.com/TAM-DS/jackline/blob/main/examples/claude_desktop_config.json) | Governance goes in as config, so teams don't have to rewrite their servers |

## 4 · Prompt engineering and structured output

| What I built | Evidence | The decision |
| --- | --- | --- |
| **FirstSync's mapping prompt** tells Claude to judge from values, not field names, and treats "nothing belongs here" as a correct answer | [`MAP_SYSTEM` in `agent.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) | **Asking is right when the evidence can't settle it. Guessing is wrong.** The scorer marks a correct source as wrong if a required question was skipped, and it counts every unnecessary question |
| **Proposals are data, not code.** A transformation rule is at most 8 steps drawn from 11 named operations. It is validated, then run by an engine | [Transformation rules](https://github.com/TAM-DS/firstsync#transformation-rules) · [`rules.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/rules.py) | Nothing Claude writes is ever executed as code. Anything off the list is rejected |
| **Every result is tied to the exact prompt.** The system prompt's SHA-256 is recorded with each eval run | `prompt_hash()` in [`agent.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) · [`results/`](https://github.com/TAM-DS/firstsync/tree/main/results) | A score with no prompt version attached can't be reproduced |
| **Penumbra puts untrusted text in an envelope.** Hidden channels are stripped, instruction-shaped text is redacted, and what remains is wrapped in `<untrusted_content>` | [`quarantine.py`](https://github.com/TAM-DS/penumbra/blob/main/penumbra/guardrails/quarantine.py) · [`agents/base.py`](https://github.com/TAM-DS/penumbra/blob/main/penumbra/agents/base.py) | **The prompt isn't the only defense.** The policy gate also refuses any action whose only justification comes from tainted content. FirstSync's org D plants an instruction in customer data, and neither Sonnet nor Haiku followed it |

## 5 · Context management and reliability

| What I built | Evidence | The decision |
| --- | --- | --- |
| **Masking keeps what a field looks like and drops what it contains.** A phone becomes `(999) 999-9999` and long text becomes `[text, 212 chars]` | [How masking works](https://github.com/TAM-DS/firstsync#how-masking-works) · [`masking.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/masking.py) | The model gets enough to map the field and no personal data. Text fields with a few repeating values pass through, because a mapping has to be built on them |
| **Penumbra's shared scratchpad** is the one structured state every agent reads and writes, and each finding must cite real event IDs | [`scratchpad.py`](https://github.com/TAM-DS/penumbra/blob/main/penumbra/memory/scratchpad.py) | Agents pass structured, cited state between them, not transcripts. Tool results are capped before they go back into context, and errors return as `is_error` results |
| **A dry-run before any write.** Every record is built the way the migration will build it, then graded clean, warning, needs decision or blocking | [`dryrun.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/dryrun.py) | **What the administrator previews is exactly what loads.** The dry-run and the migration share the same `build_row` |
| **Approval is bound to a hash, and migration is idempotent.** If a proposal changes after approval, the migration refuses to run. Running a migration twice is the same as running it once | [`approval.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/approval.py) · [`migrate.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/migrate.py) | Property-based tests (Hypothesis) check that N runs equal one run |
| **Failures are handled, not hidden.** Transient REST errors retry with exponential backoff and jitter. A record that crashes the engine goes to a dead-letter file and is counted | [FirstSync README](https://github.com/TAM-DS/firstsync#what-works-today) | Nothing is dropped silently |
| **Jackline budgets and crash safety:** caps on steps, tool calls, tokens, dollars and wall-clock time. A call interrupted mid-run comes back `uncertain` and is not retried automatically | [Guarantees and honest limits](https://github.com/TAM-DS/jackline#guarantees-and-honest-limits) | **An unknown outcome is reported, not guessed.** Retrying a trade or a refund that may already have gone through is worse than stopping |

---

## How I evaluate

- **A baseline first.** Plain name matching scores 69.0% on FirstSync. Any model result has to beat that floor.
- **One held-out org.** It was never looked at while prompts or answer keys were tuned, and it was run once at the end.
- **Decoys.** On org F, the field whose name fits best is wrong every time. Sonnet chose the right field in all three runs, citing the values.
- **Small model against large.** I read Haiku's five misses one by one. Three were a protocol slip and two were real, and the one it didn't flag traced partly to a tool description, which I then rewrote.
- **The history is written down.** The prompt was revised once and the answer keys twice after seeing results, and [the log is public](https://github.com/TAM-DS/firstsync/blob/main/docs/week2-first-eval.md).

## Data engineering, built the same way

[**ads-measurement-lakehouse**](https://github.com/TAM-DS/ads-measurement-lakehouse) is an ad measurement lakehouse, from Kafka to Apache Iceberg. Claude Code was the build agent; the system itself uses no model. Each phase reports a pass or fail on every claim, and CI runs all of it on every push.

| Phase | What it shows | Result |
| --- | --- | --- |
| [1 · Lakehouse](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-1-what-one-run-shows) | Event-time billing through a simulated connected-TV outage, write-audit-publish on Iceberg branches, compaction, an erasure proven by reading every file and manifest on disk | 7,212 impressions billed, 7,212 aired. A corrupted batch never reached `main` |
| [2 · Streaming](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-2-streaming-from-kafka) | Kafka with a registered Avro contract, event-time watermarks, offsets stored in Iceberg, invoices that close on the watermark, a consumer killed mid-batch | Every beacon landed once after the crash. Invoices matched what aired, and the same numbers came out against real Kafka (Redpanda) |
| [3 · Production stack](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-3-object-storage-a-rest-catalog-and-spark-on-the-same-tables) | An Iceberg REST catalog on S3-compatible storage, with Spark on the same tables PyIceberg wrote | A merge-on-read delete hid a viewer but left 9 data files holding them; Spark's maintenance procedures removed every trace |

Try it: `pip install git+https://github.com/TAM-DS/ads-measurement-lakehouse` then `adlake demo`. No Java, no cloud account, no API key.

## Honest limits

These are reference implementations, not products with customers. FirstSync's Salesforce REST client has been tested against mocked HTTP and not yet against a live org. Penumbra's CI runs its deterministic agents. Its Claude tool-use loop is tested against a fake client, and no Claude eval results for Penumbra are published yet. The limits for each project are listed in that project's README.

## Part of one governed-agent lifecycle

| Stage | Repo |
| --- | --- |
| Before commit | [DeadBolt](https://github.com/TAM-DS/deadbolt): leaked keys and over-broad agent authority |
| Before a prompt ships | [GuardRails-MCP](https://github.com/TAM-DS/guardrails-mcp): did the change make things better? |
| While the agent works | [Jackline](https://github.com/TAM-DS/jackline): is this action allowed right now, and can we prove it later? |
| Detection and response | [Penumbra](https://github.com/TAM-DS/penumbra): is a hijacked agent or an insider active? |
| A full deployment | [FirstSync](https://github.com/TAM-DS/firstsync): customer onboarding with Claude, approved by a person, live |
| The data underneath | [ads-measurement-lakehouse](https://github.com/TAM-DS/ads-measurement-lakehouse): billing that matches what aired, and an erasure you can prove |
