<img src="banner.svg" alt="Tracy Anne Griffin Manning. Build for the 1%. Every number has to reconcile." width="100%">

**Data & AI Solutions Engineering | Technical Sales & Advisory | Enterprise Delivery & Governance | AWS · GCP · Databricks | Governed Agentic AI**

**From the Linux kernel to the Kubernetes cluster. From the cloud bill to the boardroom.**

I started in Wall Street settlements, where every number had to reconcile. Later, I led seven engineers and owned the P&L at Minotaur Consulting. That changed the questions I ask when a system slows down. Where’s the bottleneck? What would fixing it cost? What happens to the customer if we wait?

Today I build data pipelines and AI agents that help teams make decisions about pricing, risk and investment. The projects below show how I test those decisions when things go wrong.

Austin, Texas · open to remote, hybrid or in-office · open to relocating to Dallas–Fort Worth · regular travel

[**Portfolio**](https://tam-ds.github.io/) · [LinkedIn](https://www.linkedin.com/in/tracymanning) · [Email](mailto:tmanning@post.harvard.edu) · [X](https://x.com/AgenticArch1) · [XERJ contributor](https://hub.xerj.org/contributors/TAM-DS)

---

### Career outcomes

| **99%** | **30%** | **$1.2M+** | **10K+** |
| :--- | :--- | :--- | :--- |
| Problem trades resolved as Senior Settlement Trader, **Lehman Brothers** | Less manual reporting, **MassMutual, Office of the CIO** | Annual cloud savings as co-founder of **Minotaur Consulting** (team of 7) | Daily users on AWS and GCP analytics platforms |

---

### Selected work

| Project | What it does | Proof |
| :--- | :--- | :--- |
| **[Ads Signals & Measurement Lakehouse](https://github.com/TAM-DS/ads-measurement-lakehouse)** | Bills advertisers for what aired through late and duplicate connected-TV beacons, on Kafka, Iceberg and Spark | **7,212 / 7,212** impressions reconciled through an outage and a crash |
| **[BingeBook](https://github.com/TAM-DS/bingebook)** · [live](https://tam-ds.github.io/bingebook/) | Internal prediction market for live-event ad yield, with human-approved CPM-floor alerts | **300 / 300** settlements reconciled · **94%** alert precision, 12-min warning |
| **[Mandate](https://github.com/TAM-DS/mandate)** | Clears, blocks or refuses a sponsor's spot in a live broadcast against exclusivity, regional rules, caps and brand safety; SQL + Cypher graph + vector search behind an evidence-based refusal gate, over MCP | **40 / 40** correct, **0** false clears · plain RAG over the same facts: 24 / 40, 14 false clears |
| **[FirstSync](https://github.com/TAM-DS/firstsync)** · [demo](https://tam-ds.github.io/firstsync/) | Claude proposes Salesforce mappings; approval binds to the exact proposal before anything loads | **29 / 29** fields mapped on a held-out org |
| **[Arbiter-MCP](https://github.com/TAM-DS/arbiter-MCP)** | MCP tool that hands routine coding subtasks to a free local model and keeps hard ones with the frontier agent; optional Rust policy gate | **95%** routing vs. a 40% baseline · **23 / 28** local outputs passed, every rejection justified · **$0** API spend |
| **[Jackline](https://github.com/TAM-DS/jackline)** | Governed agent runtime: grants, policy, budgets and signed approvals before every tool call | Ed25519 approvals · hash-chained audit ledger |
| **[Cordon](https://github.com/TAM-DS/cordon)** | Autonomous containment swarm: five agents investigate a hijacked agent; a deterministic gate contains, escalates to two approvers, or denies | **11 / 11** required actions, **0** false containments offline · threshold rule: 6 / 11, 3 false |
| **[Clearline](https://github.com/TAM-DS/clearline)** | Advisors' texts, voicemails and documents become cited pre-call briefs; legal gate, scrubbing before embedding, per-advisor access. Rebuilt on synthetic data from a solo client build | **0** cross-client records returned · naive index: **9** · **0** personal data indexed, vs. 5 |
| **[DeadBolt](https://github.com/TAM-DS/deadbolt)** · [Marketplace](https://github.com/marketplace/actions/deadbolt-secret-agent-authority-scan) | Blocks leaked secrets and over-privileged agent configs in CI | **21** rules · **9** MCP checks · **60** tests |

[![BingeBook: the market's probability crosses the 80% surge rule at minute 76 and closes at 93% YES](bingebook-probability.svg)](https://tam-ds.github.io/bingebook/)

**Built with Claude Code.** The Claude architect exam is limited to partner-network firms, so the evidence is here instead: **[Claude Architecture: Evidence](CLAUDE_ARCHITECTURE.md)**.


### No badge. Just receipts.

**GPT · Codex · Dot**  |  **[Play GlassHouse](https://tam-ds.github.io/glasshouse/)**

One ad report shows 78 of 120 households reached. Remove one known household and the next report shows 77 of 119. Would you release it?

I use OpenAI’s GPT models for research and proposals, Codex to implement and test changes, and Dot to carry context across work sessions. These seven architecture topics are my own portfolio framework. The results below come from demos, simulations and validation runs.

| Architecture topic | Project | What you can verify |
| :--- | :--- | :--- |
| **01 · Privacy engineering** | [GlassHouse](https://github.com/TAM-DS/glasshouse-) | [Play the reviewer](https://tam-ds.github.io/glasshouse/). The second report reveals that the omitted household saw the ad. Change the release history and watch the decision change. |
| **02 · Ad measurement** | [Ads Measurement Lakehouse](https://github.com/TAM-DS/ads-measurement-lakehouse) | [Trace the invoice](https://github.com/TAM-DS/ads-measurement-lakehouse/blob/main/docs/walkthrough.md). All **7,212** impressions reconcile by air date. Using arrival time would put **255** on the wrong day. |
| **03 · Forecast evaluation** | [BingeBook](https://github.com/TAM-DS/bingebook) | [Compare review times](https://tam-ds.github.io/bingebook/#review). Replaying a 70% alert threshold instead of 80% gave **41 more timely reviews** at the cost of **4 false alarms**. Median lead rose from 5 to 12 minutes. |
| **04 · Salesforce integration** | [SignalDesk](https://github.com/TAM-DS/signaldesk-acquisition-intelligence) | [Inspect the developer-org run](https://github.com/TAM-DS/signaldesk-acquisition-intelligence/blob/main/docs/SALESFORCE_DEV_ORG_VALIDATION.md). A read-only check of two synthetic leads blocked one and flagged one for review. **Zero CRM writes.** |
| **05 · Agent authorization** | [Monster Light](https://github.com/TAM-DS/monster-light) | Follow a paper trade from AI proposal to human approval. The system checks fresh market evidence and portfolio state again before execution. |
| **06 · Investment advisory** | [DEALForce](https://github.com/TAM-DS/DEALForce) | [Change the assumptions](https://github.com/TAM-DS/DEALForce/blob/main/docs/visual-walkthrough.md). A slower build-out moves the fictional project's NPV from **$6.83M to −$5.14M** and invalidates the prior sign-off. |
| **07 · Data reliability** | [Idempotent Data Engineering](https://github.com/TAM-DS/idempotent-data-engineering) | [Check the replay](https://github.com/TAM-DS/idempotent-data-engineering/blob/main/docs/validation.md). Two retries produced **zero differences across 906,525 rows**, including timestamps. |

<details>
<summary><b>More projects</b></summary>

- [Capital Markets Research Desk](https://github.com/TAM-DS/capital-markets-research-desk) combines historical holdout evaluation with a skeptical CrewAI review.

- [DEALForce](https://github.com/TAM-DS/DEALForce): ERCOT investment research where changed assumptions invalidate prior sign-off
- [SignalDesk](https://github.com/TAM-DS/signaldesk-acquisition-intelligence): source-linked research with read-only Salesforce access, selected for the [XERJ corpus](https://hub.xerj.org/contributors/TAM-DS)
- [Agent Foundry](https://github.com/TAM-DS/agent-foundry): agent validation and approval, verified on AWS
- [Databricks AI-Ready Lakehouse](https://github.com/TAM-DS/databricks-ai-ready-lakehouse): governed Delta Lake pipeline with Unity Catalog lineage
- [AI Infrastructure Intelligence](https://github.com/TAM-DS/ai-infra-command-tower-finops): cloud and GPU spend linked to decisions
- [GuardRails-MCP](https://github.com/TAM-DS/guardrails-mcp): prompt-regression gates for agents
- [BALLAST](https://tam-ds.github.io/demo.html): interactive supply-chain risk walkthrough, no login
- [Evidence explorer](https://tam-ds.github.io/evidence.html): all 22 projects, filterable by business problem

</details>

---

*Projects are open-source reference implementations with synthetic data, validated in CI. Each states what it proves and where it stops. Career outcomes are separate and come from client and employer work.*
