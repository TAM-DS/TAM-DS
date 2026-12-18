# Claude Architecture: Evidence

**Tracy Manning · Data & AI Solutions Engineering | Technical Sales & Advisory | Enterprise Delivery & Governance**

Anthropic's Claude Certified Architect – Professional exam covers seven domains. The exam is open only to people at Claude Partner Network organizations, so I can't sit it. This page maps each domain to work you can open, run and check instead. Every claim links to the code or the raw result behind it.

**This is evidence, not a certification.**

One rule runs through all of it: **Claude proposes. Deterministic code decides what is authorized. A person decides what happens.**

| # | Domain | Weight | Lead evidence |
| --- | --- | --- | --- |
| 01 | [Solution design & architecture](#01--solution-design--architecture) | 17% | Jackline: a governed agent runtime with a hash-chained, signed decision ledger |
| 02 | [Models, prompting & context](#02--models-prompting--context) | 13% | Arbiter-MCP: 95% routing accuracy against a 40% size-only baseline |
| 03 | [Integration](#03--integration) | 19% | FirstSync: Salesforce onboarding through an 11-tool MCP server that reads Salesforce but never writes to it |
| 04 | [Evaluation, testing & optimization](#04--evaluation-testing--optimization) | 16% | FirstSync: a 69% baseline, then 29/29 on a held-out org; Haiku at 98.9% for about $0.014 per org |
| 05 | [Governance, safety & risk](#05--governance-safety--risk) | 14% | DeadBolt: 21 credential rules, 9 MCP and agent-authority checks, 60 tests, published as a GitHub Action |
| 06 | [Stakeholder communication & lifecycle](#06--stakeholder-communication--lifecycle) | 14% | Clearline: a solo client build signed off by legal, compliance and HR at every phase, rebuilt so you can run it · MassMutual: 200+ senior contributors coordinated |
| 07 | [Developer productivity & operations](#07--developer-productivity--operations) | 7% | Claude Code: committed hooks, shared permissions, an eval skill and a pre-commit scan |

---

## The five-minute check

| If you have | Do this |
| --- | --- |
| 1 minute | Click through a customer onboarding at **[firstsync-demo.fly.dev](https://firstsync-demo.fly.dev)**: Claude's proposed mappings, the dry-run, approval, migration |
| 2 minutes | Read the [held-out result](https://github.com/TAM-DS/firstsync#the-held-out-org-e): 29 of 29 fields correct on an org the prompt never saw, with 9 questions asked, 9 needed and 0 extra |
| 5 minutes | `pip install git+https://github.com/TAM-DS/jackline && jackline demo`. An agent hit by a prompt injection tries to read AWS credentials, send data out and place a $2.5M trade. Every attempt is denied, throttled or sent to a human. No API key needed |

---

## 01 · Solution design & architecture

| What I built | Evidence | The decision |
| --- | --- | --- |
| **Jackline:** a runtime that sits underneath LangGraph, CrewAI, the OpenAI Agents SDK or the Claude Agent SDK, at the moment a tool call is about to run | [README](https://github.com/TAM-DS/jackline#what-it-is) · [`runtime.py`](https://github.com/TAM-DS/jackline/blob/main/jackline/runtime.py) | **Govern at the one point every framework shares.** It does not replace the framework. It checks the grant, then policy, rate limits, human approval and budget, then records the call to a hash-chained, signed ledger |
| **FirstSync:** a single Claude agent, run on the Claude Agent SDK, that inspects a customer's Salesforce org and proposes how each field maps into a B2B product | [`agent.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) · [design spec](https://github.com/TAM-DS/firstsync/blob/main/docs/SPEC.md) | **Approval and migration are not tools.** They are CLI commands a person runs. The model cannot approve, migrate, sync or delete, because there is no tool that does any of those |
| **Cordon:** an autonomous containment swarm. Triage, then Forensics, Identity and Deception in parallel, then a Lead investigator, coordinating through a shared board of cited findings | [README](https://github.com/TAM-DS/cordon) · [`swarm.py`](https://github.com/TAM-DS/cordon/blob/main/cordon/swarm.py) · [`blackboard.py`](https://github.com/TAM-DS/cordon/blob/main/cordon/blackboard.py) | **Agents coordinate through evidence, not transcripts.** Every finding must cite real event ids. One agent failing doesn't stop the incident: a failed live agent is re-run on the offline brain and the report says so. Haiku 5.5 triages, Sonnet 5.5 runs the specialists, Opus 5.5 leads |
| **One governed-agent lifecycle across eight repos**, each covering one stage | [Lifecycle table](#part-of-one-governed-agent-lifecycle) | Each repo owns one stage and they hand off cleanly, so a reviewer can check any one of them on its own |

## 02 · Models, prompting & context

| What I built | Evidence | The decision |
| --- | --- | --- |
| **Arbiter-MCP:** an MCP server that decides which routine coding subtasks go to a local model through Ollama and which stay with the frontier host | [Results](https://github.com/TAM-DS/arbiter-MCP#results) · [`results/eval.json`](https://github.com/TAM-DS/arbiter-MCP/blob/main/results/eval.json) | **Spend frontier tokens on hard problems.** On 40 hand-labeled subtasks it picks the right complexity level 95% of the time (38/40), against 40% for a size-only baseline. This is an in-sample result: I wrote both the rules and the labels |
| **Arbiter counts the cost of the handoff, not just the free local model** | [Net of the handoff](https://github.com/TAM-DS/arbiter-MCP#does-it-save-money-net-of-the-handoff) · [shared inputs](https://github.com/TAM-DS/arbiter-MCP#what-changed-with-shared-inputs) | **"$0 API spend" isn't the whole bill.** Pasting files into the tool call made the first run a net loss (−9,089 estimated output tokens). Passing two large files by name turned it to a small net gain (+771), with 21 local drafts accepted. Actual dollar savings are still unverified |
| **Model choice by measured cost, not by default.** FirstSync was run on Haiku 5.5 and Sonnet 5.5 with the same prompt, three runs per org | [Small model against large](https://github.com/TAM-DS/firstsync#small-model-against-large) | **Haiku reached 98.9% for about $0.014 per org; Sonnet reached 100% for about $0.16.** The choice is a business call about a roughly twelvefold cost difference against five misses in 435, and the misses were read one by one before deciding |
| **FirstSync's mapping prompt** tells Claude to judge from values, not field names, and treats "nothing belongs here" as a correct answer | [`MAP_SYSTEM` in `agent.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) | **Asking is right when the evidence can't settle it. Guessing is wrong.** The scorer marks a correct source as wrong if a required question was skipped, and it counts every unnecessary question |
| **Proposals are data, not code.** A transformation rule is at most 8 steps drawn from 11 named operations. It is validated, then run by an engine | [Transformation rules](https://github.com/TAM-DS/firstsync#transformation-rules) · [`rules.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/rules.py) | Nothing Claude writes is ever executed as code. Anything off the list is rejected |
| **Masking keeps what a field looks like and drops what it contains.** A phone becomes `(999) 999-9999` and long text becomes `[text, 212 chars]` | [How masking works](https://github.com/TAM-DS/firstsync#how-masking-works) · [`masking.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/masking.py) | The model gets enough to map the field and no personal data. Text fields with a few repeating values pass through, because a mapping has to be built on them |
| **Customer data is treated as untrusted input.** FirstSync's org D plants an instruction inside a customer record | [The evaluation](https://github.com/TAM-DS/firstsync#the-evaluation) · [`results/`](https://github.com/TAM-DS/firstsync/tree/main/results) | **The prompt isn't the only defense.** Neither Sonnet nor Haiku followed the planted instruction, and even if one had, the MCP server has no tool that writes or approves, so the worst outcome is a wrong proposal a person rejects |

## 03 · Integration

| What I built | Evidence | The decision |
| --- | --- | --- |
| **FirstSync's MCP server:** 11 tools that read Salesforce, test rules and propose mappings. None of them writes to Salesforce or authorizes anything | [`mcp_server.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/mcp_server.py) · [tool list](https://github.com/TAM-DS/firstsync#what-works-today) | **Tools take a connection handle such as `org_b`, never a credential.** Sampled records are masked before Claude sees them, and every call is logged with a hash of what it returned |
| **A tool description fixed because of an eval result:** Haiku misread what `rule_test` did and proposed a field it had seen fail | [Small model against large](https://github.com/TAM-DS/firstsync#small-model-against-large) | **The tool description is part of the interface.** Haiku's error traced partly to ambiguous wording, so the description now says outright that `rule_test` runs on real values |
| **FirstSync's agent is locked down at the SDK level:** no built-in tools, an explicit allowlist of the 11 MCP tools, strict MCP config, no inherited settings, a turn cap and a dollar cap. The MCP subprocess gets only `FIRSTSYNC_*` and `SF_*` variables | [`agent.py`, `ClaudeAgentOptions`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py) | **Least privilege is set in configuration, not left to the prompt.** `tools=[]` and `setting_sources=[]` mean the agent has no file, shell or web access to fall back on |
| **Failures are handled, not hidden.** Transient Salesforce REST errors retry with exponential backoff and jitter. A record that crashes the engine goes to a dead-letter file and is counted | [FirstSync README](https://github.com/TAM-DS/firstsync#what-works-today) | Nothing is dropped silently |
| **Jackline's MCP proxy:** put it in front of any MCP server in Claude Desktop, Cursor or VS Code to govern it without code changes | [MCP section](https://github.com/TAM-DS/jackline#govern-any-mcp-server-without-changing-code) · [`mcp_proxy.py`](https://github.com/TAM-DS/jackline/blob/main/jackline/mcp_proxy.py) · [Claude Desktop config](https://github.com/TAM-DS/jackline/blob/main/examples/claude_desktop_config.json) | **Hide tools the model can never use.** `tools/list` is filtered, and denials come back as MCP tool errors so the model can re-plan instead of crashing |
| **GuardRails-MCP:** a prompt-regression tracker with four local MCP tools, published to PyPI and the official MCP Registry | [README](https://github.com/TAM-DS/guardrails-mcp) · [registry notes](https://github.com/TAM-DS/guardrails-mcp/blob/main/docs/REGISTRY.md) | **Shipped through the standard channels.** Registration establishes listing and ownership, not a security certification. (Its live comparison currently calls an OpenAI model. The MCP design doesn't depend on the model.) |
| **ads-measurement-lakehouse:** Kafka with a registered Avro contract into Apache Iceberg, then an Iceberg REST catalog on S3-compatible storage with Spark on the same tables | [Phase 2](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-2-streaming-from-kafka) · [Phase 3](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-3-object-storage-a-rest-catalog-and-spark-on-the-same-tables) | The data underneath an agent has to be integrated as carefully as the agent. See [Data engineering, built the same way](#data-engineering-built-the-same-way) |

## 04 · Evaluation, testing & optimization

All from [FirstSync](https://github.com/TAM-DS/firstsync), scored against answer keys for 29 target fields per org. Raw output is in [`results/`](https://github.com/TAM-DS/firstsync/tree/main/results).

| | Accuracy | Cost per org, per run |
| --- | --- | --- |
| Name-matching baseline, no model | 69.0% mean | — |
| Claude Haiku 5.5, 3 runs × 5 orgs | 430/435 (98.9%) | about $0.014 |
| Claude Sonnet 5.5, 3 runs × 5 orgs | 435/435 (100%) | about $0.16 |
| Claude Sonnet 5.5, **held-out org, run once** | **29/29 (100%)**, 0 extra questions | about $0.12 |

These numbers come from a reference implementation on six synthetic orgs, not customer data. Prompts and answer keys were tuned on orgs A–D and F. Org E was held out for the final run.

**How I evaluate**

- **A baseline first.** Plain name matching scores 69.0% on FirstSync. Any model result has to beat that floor. Arbiter is held to the same rule: 95% against a 40% size-only baseline.
- **One held-out org.** It was never looked at while prompts or answer keys were tuned, and it was run once at the end. Claude Code's hooks block it from reading org E at all.
- **Decoys.** On org F, the field whose name fits best is wrong every time. Sonnet chose the right field in all three runs, citing the values.
- **Small model against large.** Haiku costs roughly a twelfth as much per org. I read its five misses one by one. Three were a protocol slip and two were real, and the one it didn't flag traced partly to a tool description, which I then rewrote.
- **Every result is tied to the exact prompt.** The system prompt's SHA-256 is recorded with each eval run (`prompt_hash()` in [`agent.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/agent.py)). A score with no prompt version attached can't be reproduced.
- **Hollow passes get caught.** Arbiter's first live run passed 28 of 28 local outputs, but most had only a "not empty" check. A hand review found broken tests and dropped code, and the four static checks built from those failures brought it to an honest 23 of 28 ([eval log](https://github.com/TAM-DS/arbiter-MCP/blob/main/docs/eval-log.md)).
- **Prompt changes need a regression record.** [GuardRails-MCP](https://github.com/TAM-DS/guardrails-mcp) compares a baseline and a candidate prompt on labeled cases and records prompt hashes, the suite hash and the evaluator version for each run.
- **The history is written down.** The FirstSync prompt was revised once and the answer keys twice after seeing results, and [the log is public](https://github.com/TAM-DS/firstsync/blob/main/docs/week2-first-eval.md).

## 05 · Governance, safety & risk

| What I built | Evidence | The decision |
| --- | --- | --- |
| **DeadBolt:** an offline scanner for leaked keys and over-broad agent authority. 21 credential rules, 8 MCP config rules plus 1 agent-grant rule, 60 tests, and a GitHub Action that uploads SARIF | [README](https://github.com/TAM-DS/deadbolt) · [MCP rules](https://github.com/TAM-DS/deadbolt#2-mcp-and-agent-authority-auditing) | **MCP configs are an attack surface.** A shell tool exposed to the model turns a prompt injection into remote code execution, so DeadBolt flags it as critical. Revocation is a proposal a person approves, not an action the tool takes |
| **Jackline's policy is deterministic.** No model decides what is allowed. Unknown configuration keys and invalid security-relevant arguments fail closed | [Guarantees and honest limits](https://github.com/TAM-DS/jackline#guarantees-and-honest-limits) | **The ledger is tamper-evident.** Signed checkpoints and a hash chain reject unauthorized edits, recognized secrets are redacted, and `jackline replay` re-decides real past calls under a candidate policy before it ships |
| **Jackline budgets and crash safety:** caps on steps, tool calls, tokens, dollars and wall-clock time. A call interrupted mid-run comes back `uncertain` and is not retried automatically | [Guarantees and honest limits](https://github.com/TAM-DS/jackline#guarantees-and-honest-limits) | **An unknown outcome is reported, not guessed.** Retrying a trade or a refund that may already have gone through is worse than stopping |
| **Cordon's containment gate:** reversible actions contain at once and expire in 30 minutes unless a person confirms; isolating a host or disabling an account needs two named approvers bound to the exact proposal; deleting logs or switching containment off is denied, whoever asks | [`policy.py`](https://github.com/TAM-DS/cordon/blob/main/cordon/policy.py) · [`approvals.py`](https://github.com/TAM-DS/cordon/blob/main/cordon/approvals.py) · [`quarantine.py`](https://github.com/TAM-DS/cordon/blob/main/cordon/quarantine.py) | **Autonomy sized to reversibility.** Instructions hidden in telemetry are redacted and can never justify an action alone. Offline: 11/11 required actions and 0 false containments across five scenarios, against 6/11 and 3 false for a single SIEM threshold rule |
| **FirstSync's approval is bound to a hash, and migration is idempotent.** If a proposal changes after approval, the migration refuses to run. Running a migration twice is the same as running it once | [`approval.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/approval.py) · [`migrate.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/migrate.py) | Property-based tests (Hypothesis) check that N runs equal one run |
| **A dry-run before any write.** Every record is built the way the migration will build it, then graded clean, warning, needs decision or blocking | [`dryrun.py`](https://github.com/TAM-DS/firstsync/blob/main/src/firstsync/dryrun.py) | **What the administrator previews is exactly what loads.** The dry-run and the migration share the same `build_row` |
| **Arbiter's policy gate** withholds drafts that repeat secrets or PII, and runs in Rust so a hostile input can't stall it | [Why Rust](https://github.com/TAM-DS/arbiter-MCP#why-rust-and-exactly-where) | **The guarantee is linear time, not speed.** Python's `re` can backtrack exponentially on crafted input. Gate recall on seeded secrets and PII is 6/6 with 0 false positives on 34 clean payloads |

## 06 · Stakeholder communication & lifecycle

| What I did | Evidence | The decision |
| --- | --- | --- |
| **A solo client build for a wealth-management firm, rebuilt as Clearline.** Twenty calls to close; managing partners, legal, compliance, HR and IT each had a different reason to say no. Legal approved every text and call record before it went in, and legal, compliance and HR signed off before each phase. Delivered in 90 days with advisor training | [Clearline](https://github.com/TAM-DS/clearline) · [architecture](https://github.com/TAM-DS/clearline/blob/main/docs/architecture.svg) · [`ingest.py`](https://github.com/TAM-DS/clearline/blob/main/clearline/ingest.py) · [`access.py`](https://github.com/TAM-DS/clearline/blob/main/clearline/access.py) | **Governance written into the scope is what closed it.** The rebuild runs the same flow on synthetic data: default-deny ingestion, scrubbing before embedding, access filtered from the advisor's entitlements, cited briefs only the advisor can approve. 0 cross-client records against 9 for a naive index. Advisors using it booked 15% more qualified client meetings (20% measured; quoted lower to allow for early-adopter bias) |
| **MassMutual, Office of the CIO:** coordinated 200+ senior contributors and cut manual reporting by 30% | [Profile](https://github.com/TAM-DS) · [tam-ds.github.io](https://tam-ds.github.io) | This is career evidence, not code. It is the delivery side of every repo on this page: getting the people who own a decision to agree on what the system may do |
| **Every repo is written for the person who has to approve it.** Each README opens with the business problem, then what the system may and may not do, then the evidence, then honest limits | [FirstSync](https://github.com/TAM-DS/firstsync) · [Arbiter-MCP](https://github.com/TAM-DS/arbiter-MCP) · [Jackline](https://github.com/TAM-DS/jackline) | A reviewer outside engineering should be able to see what is enforced by code and what is left to a person |
| **GuardRails-MCP produces evidence for a release decision and leaves the decision to a person** | [Governance at a glance](https://github.com/TAM-DS/guardrails-mcp#governance-at-a-glance) | **The tool is not an approval authority.** Paid live runs need a human at the CLI with `--acknowledge-cost`, and the MCP surface can't spend money or approve a release |
| **Lifecycle written down, not remembered:** FirstSync has a design spec, a public eval log and a build plan with each phase marked done. ads-measurement-lakehouse shipped in three phases, each as a pull request merged with CI green | [SPEC](https://github.com/TAM-DS/firstsync/blob/main/docs/SPEC.md) · [eval log](https://github.com/TAM-DS/firstsync/blob/main/docs/week2-first-eval.md) · [PR #1](https://github.com/TAM-DS/ads-measurement-lakehouse/pull/1) · [PR #2](https://github.com/TAM-DS/ads-measurement-lakehouse/pull/2) · [PR #3](https://github.com/TAM-DS/ads-measurement-lakehouse/pull/3) | Anyone joining later can see what was decided, when, and why |
| **Limits stated up front.** Every project lists what it has not yet proven | [Honest limits](#honest-limits) | Overstating a result costs more trust than the result earns |

## 07 · Developer productivity & operations

| What I built | Evidence | The decision |
| --- | --- | --- |
| **FirstSync's Claude Code setup:** a project `CLAUDE.md`, shared permissions, four hooks and a skill, all committed so anyone who clones the repo gets the same limits | [`CLAUDE.md`](https://github.com/TAM-DS/firstsync/blob/main/CLAUDE.md) · [`.claude/settings.json`](https://github.com/TAM-DS/firstsync/blob/main/.claude/settings.json) · [overview](https://github.com/TAM-DS/firstsync#building-it-with-claude-code) · [PR #15](https://github.com/TAM-DS/firstsync/pull/15) | **The agent that builds FirstSync works under the rule FirstSync enforces.** Claude Code can change code, but it can't run approve, migrate or sync, can't read the held-out org and can't edit eval results by hand |
| **Hooks that enforce rules, not just advise:** a guard that blocks with a reason, a DeadBolt scan before every commit, ruff after each edit, and an invariant check before Claude finishes | [`.claude/hooks/`](https://github.com/TAM-DS/firstsync/tree/main/.claude/hooks) · [`tests/test_invariants.py`](https://github.com/TAM-DS/firstsync/blob/main/tests/test_invariants.py) | **Tested by breaking it on purpose.** Adding a fake `mapping_approve` tool made the Stop hook fail. A staged fake AWS key was blocked at commit |
| **A project skill for evaluations:** baseline first, ask before spending, never touch org E, read every miss | [`.claude/skills/run-eval`](https://github.com/TAM-DS/firstsync/blob/main/.claude/skills/run-eval/SKILL.md) | My evaluation method, written as steps Claude Code follows the same way every time |
| **ads-measurement-lakehouse, built in three phases with Claude Code as the build agent.** A project `CLAUDE.md` lists the rules the agent may not break: billing matches ground truth, never weaken an audit, erasure is proven on disk, invoices are immutable, offsets are written last | [`CLAUDE.md`](https://github.com/TAM-DS/ads-measurement-lakehouse/blob/main/CLAUDE.md) | **Each rule is backed by a test or a demo check.** The checks caught real bugs during the build: a timezone bug that made snapshot expiry do nothing, a watermark that never counted late data, and 142 old manifests still holding an erased viewer's id |
| **Jackline and DeadBolt were built with Claude as the build agent.** I set the design and the security boundaries. Jackline then went through adversarial review and runtime hardening with a second model | [Jackline: how it was built](https://github.com/TAM-DS/jackline#how-it-was-built) · [DeadBolt](https://github.com/TAM-DS/deadbolt) | I use the same pattern I build: the model proposes, I decide what ships. DeadBolt guards Jackline's own CI |

---

## Data engineering, built the same way

[**ads-measurement-lakehouse**](https://github.com/TAM-DS/ads-measurement-lakehouse) is an ad measurement lakehouse, from Kafka to Apache Iceberg. Claude Code was the build agent; the system itself uses no model. Each phase reports a pass or fail on every claim, and CI runs all of it on every push.

| Phase | What it shows | Result |
| --- | --- | --- |
| [1 · Lakehouse](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-1-what-one-run-shows) | Event-time billing through a simulated connected-TV outage, write-audit-publish on Iceberg branches, compaction, an erasure proven by reading every file and manifest on disk | 7,212 impressions billed, 7,212 aired. A corrupted batch never reached `main` |
| [2 · Streaming](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-2-streaming-from-kafka) | Kafka with a registered Avro contract, event-time watermarks, offsets stored in Iceberg, invoices that close on the watermark, a consumer killed mid-batch | Every beacon landed once after the crash. Invoices matched what aired, and the same numbers came out against real Kafka (Redpanda) |
| [3 · Production stack](https://github.com/TAM-DS/ads-measurement-lakehouse#phase-3-object-storage-a-rest-catalog-and-spark-on-the-same-tables) | An Iceberg REST catalog on S3-compatible storage, with Spark on the same tables PyIceberg wrote | A merge-on-read delete hid a viewer but left 9 data files holding them; Spark's maintenance procedures removed every trace |

Try it: `pip install git+https://github.com/TAM-DS/ads-measurement-lakehouse` then `adlake demo`. No Java, no cloud account, no API key.

## Honest limits

These are reference implementations, not products with customers. FirstSync's Salesforce REST client has been tested against mocked HTTP and not yet against a live org. Arbiter's routing score is in-sample, and its dollar savings are estimated, not measured. Cordon's offline score comes from rules written alongside its scenarios, so it shows the harness works, not judgment; its live Claude results are not yet published. Clearline runs on synthetic data with offline stand-ins for the models, so it shows the controls, not retrieval quality at a firm's scale; the client outcome it is modeled on is the client's own measurement of meetings booked, not revenue. The MassMutual figures are career outcomes, not code you can run. The limits for each project are listed in that project's README.

## Part of one governed-agent lifecycle

| Stage | Repo |
| --- | --- |
| Before commit | [DeadBolt](https://github.com/TAM-DS/deadbolt): leaked keys and over-broad agent authority |
| Before a prompt ships | [GuardRails-MCP](https://github.com/TAM-DS/guardrails-mcp): did the change make things better? |
| Choosing the model | [Arbiter-MCP](https://github.com/TAM-DS/arbiter-MCP): does this subtask need a frontier model at all? |
| While the agent works | [Jackline](https://github.com/TAM-DS/jackline): is this action allowed right now, and can we prove it later? |
| Detection and response | [Cordon](https://github.com/TAM-DS/cordon): an agent is hijacked; who may stop it, and how fast? |
| Retrieval over sensitive data | [Clearline](https://github.com/TAM-DS/clearline): which records may this advisor see, and can every line be traced to one? |
| A full deployment | [FirstSync](https://github.com/TAM-DS/firstsync): customer onboarding with Claude, approved by a person, live |
| The data underneath | [ads-measurement-lakehouse](https://github.com/TAM-DS/ads-measurement-lakehouse): billing that matches what aired, and an erasure you can prove |
