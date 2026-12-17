<!-- Layer: Operate -->
# RevOps Agent Team

> **TL;DR:** A 24-agent team that keeps a CRM clean and running. Specialists find problems and propose fixes, an independent verifier checks every change, a human approves, and a single writer applies it.

`24 agents` · `1 writer` · `3 approval gates` · `3 model families` · part of the [AI Growth Stack](https://github.com/berkaytekins/ai-growth-stack)

```mermaid
flowchart LR
  Q[Request or weekly run] --> O[Orchestrator]
  O --> D[Specialist agents<br/>find and propose]
  D -->|batch file| V[QA verifier<br/>rebuilds it blind]
  V --> G1{Human approves}
  G1 -->|approved rows| W[Batch writer<br/>the only writer]
  W --> CRM[(CRM)]
  W --> L[(Write log)]
  CRM --> P[Persistence check<br/>after one hour]
  P --> C[Changelog]
```

## Why I built it

A CRM decays quietly. Duplicates pile up, contacts end up on the wrong company, lifecycle stages stop matching the deal, owners leave, and integrations overwrite values a person just fixed. One-off cleanups drift back within weeks. I wanted a team that inspects the CRM continuously, explains what is wrong with record IDs and evidence, and changes nothing until a human says yes.

## The approach

**Finders do not write.** It is the separation of duties you find in finance, applied to agents. The agents that find problems only produce a batch file. An independent verifier rebuilds every batch from its one-line purpose, without reading how the producer built it. A human approves the rows. One executor writes them, and only if each record still holds the value the batch expected. The orchestrator on top only coordinates: it has no CRM tools at all.

## Architecture

```mermaid
flowchart TB
  H((Human)) <--> O[crm-orchestrator<br/>plans, briefs, holds the gates]
  O --> ORG[Queue and record<br/>todo · changelog]
  O --> DATA[Data domains<br/>hygiene · duplicates · associations · properties<br/>enrichment · lifecycle · users · consent · segments]
  O --> IN[Data input<br/>integrations · forms · product data]
  O --> AUTO[Automation and email<br/>workflows · email flows · email analytics]
  O --> MEAS[Measurement and control<br/>reporting · QA verifier]
  O --> SCH[Scheduled operations<br/>lead triage · meetings]
  O --> EX[Executors<br/>batch writer · UI operator]
```

The orchestrator splits a request into briefs, runs read-only agents in parallel, sends every batch through QA, asks the human at the gates and closes the loop. Each write surface has one owner: records belong to the batch writer, workflows to the workflows agent, the property schema to the property manager, lists to the segments agent, the queue to the todo agent and the changelog to the changelog agent. Details in [docs/architecture.md](docs/architecture.md).

## The agents

| Agent | Role | Tier | Model |
|---|---|---|---|
| [crm-orchestrator](docs/agents/orchestration.md#crm-orchestrator) | Splits requests into briefs, sequences agents, holds the approval gates. Never does the work | none (no CRM tools) | Opus |
| [crm-todo](docs/agents/orchestration.md#crm-todo) | Intake for team requests and bugs: dedupe, first investigation, queue item | T0, writes queue items | Sonnet |
| [crm-changelog](docs/agents/orchestration.md#crm-changelog) | Writes delivered work into the team changelog | writes the changelog only | Sonnet |
| [crm-hygiene](docs/agents/data.md#crm-hygiene) | Test and internal records, missing amounts, owners and countries, stale deals | T0, shadow then T1 | Sonnet |
| [crm-duplicate-manager](docs/agents/data.md#crm-duplicate-manager) | Duplicate contacts and companies, junk companies, a survivor per group | T0 (merges are T3) | Sonnet |
| [crm-association-manager](docs/agents/data.md#crm-association-manager) | Links between contacts, companies, deals and meetings | T0, proposes T2 | Sonnet |
| [crm-property-manager](docs/agents/data.md#crm-property-manager) | Owns the property schema, its history and the field dictionary | schema writes after approval | Sonnet |
| [crm-enrichment](docs/agents/data.md#crm-enrichment) | Country, language, company facts, each with a source | T0, proposes T2 | Sonnet |
| [crm-lifecycle-pipeline](docs/agents/data.md#crm-lifecycle-pipeline) | Lifecycle and deal stage rules, and who breaks them | T0, proposes T2 | Opus |
| [crm-users-access](docs/agents/data.md#crm-users-access) | Records owned by departed users, owner handover, routing teams | T0, proposes T2 | Sonnet |
| [crm-consent-subscriptions](docs/agents/data.md#crm-consent-subscriptions) | Who may be contacted: marketing status, legal basis, opt-outs | T0 (changes are T3) | Sonnet |
| [crm-segments](docs/agents/data.md#crm-segments) | List inventory, usage map, standard segments | builds lists after approval | Sonnet |
| [crm-integrations](docs/agents/input.md#crm-integrations) | Every system that writes into the CRM: heartbeat, leaks, overwrites | T0 | Sonnet |
| [crm-forms](docs/agents/input.md#crm-forms) | Form inventory, field mapping, capture gaps, spam | T0 | Sonnet |
| [crm-product-data](docs/agents/input.md#crm-product-data) | The product to CRM data contract | T0 | Opus |
| [crm-workflows](docs/agents/automation.md#crm-workflows) | Workflow inventory, re-enrollment risk, new workflows built disabled | builds after approval | Opus |
| [crm-email-flows](docs/agents/automation.md#crm-email-flows) | Who gets which email, in which language, from which flow | T0 | Sonnet |
| [crm-email-analytics](docs/agents/automation.md#crm-email-analytics) | Email performance and deliverability | T0 | Sonnet |
| [crm-reporting](docs/agents/measurement.md#crm-reporting) | Counts, cohorts, audits, the weekly management report | T0 | Sonnet |
| [crm-qa-verifier](docs/agents/measurement.md#crm-qa-verifier) | Rebuilds every batch independently before a human sees it | T0 | Opus |
| [crm-lead-triage](docs/agents/scheduled.md#crm-lead-triage) | Classifies every new inbound contact, hourly | shadow, then T1 | Haiku |
| [crm-meetings](docs/agents/scheduled.md#crm-meetings) | Pre-meeting briefs, no-show follow-up, outcome discipline | shadow, then T1 | Sonnet |
| [crm-batch-writer](docs/agents/executors.md#crm-batch-writer) | Applies one approved batch, with drift checks and a write log | executes T2 | Sonnet (low effort) |
| [crm-ui-operator](docs/agents/executors.md#crm-ui-operator) | Fallback for what the API cannot do, through a headless browser | as briefed, never deletes | Sonnet (low effort) |

The model choice follows one rule: rule design and verification get Opus, defined analysis gets Sonnet, mechanical executors get Sonnet at low effort, and frequent classification gets Haiku. The verifier deliberately runs on a different model from the producers it checks.

## Guardrails

The team applies the [stack-wide governance model](https://github.com/berkaytekins/ai-growth-stack/blob/main/docs/guardrails.md) like this:

- **Tiers.** T0 read and propose. T1 agent-owned `ai_*` fields, notes and tasks, after shadow mode, at most 50 records per run. T2 shared fields (lifecycle, owner, deal stage, amount, country, language, associations) only through an approved batch applied by the writer. T3 (delete, merge, message a customer, publish, delete a workflow, change consent) is never given to any agent.
- **Three gates.** G1 before any batch is written. G2 before a workflow is created, and again before it is enabled. G3 lists the T3 and UI-only work for the human.
- **Three protection layers.** Each agent only has the tools its job needs. Its prompt states its tier and stop conditions. A pre-tool hook blocks the wrong role from using write credentials, printing secrets, committing to git or deleting recursively. Scheduled headless runs, where agent hooks do not load, start with explicit deny rules instead.
- **Drift check.** A row is written only if the live value still equals its `before`. Anything else is reported, never overwritten.
- **Workflows paused around writes.** Before a bulk write, the workflows agent lists every workflow that triggers on or re-enrolls by those properties, and they are paused during the write window.
- **Persistence check.** One hour after a write, the integrations agent re-reads the values to catch a sync that silently reverted them.
- **Staged rollout.** The scheduled agents (hygiene, lead triage, meetings) start in shadow mode. They log their proposals next to what the team actually decided, and move to T1 only at 85% agreement or higher.

## Walkthrough

A fake example, start to finish.

1. **Request.** Sales reports that some new contacts get emails in the wrong language. The orchestrator sends it to `crm-todo`, which reproduces it on a few record IDs, finds no open duplicate item, and opens a queue item.
2. **Plan.** The orchestrator runs three read-only agents in parallel: `crm-forms` (which forms do not capture country), `crm-integrations` (which system creates contacts without a language, and whether it overwrites the field) and `crm-email-flows` (which field each email series branches on).
3. **Proposal.** `crm-enrichment` derives the language for contacts that have none, from signals in a fixed order, skips every record the product sync owns, and writes a batch:

   ```
   object,record_id,property,before,after,reason,source,tier,approved
   contact,1001,preferred_language,,de,no language; phone and company country agree,phone:+49,T2,
   contact,1002,preferred_language,,it,no language; form locale,form:it,T2,
   ```

4. **QA.** `crm-qa-verifier` gets only the file path and the purpose: "set a language for contacts that have none, excluding records the product sync owns". It rebuilds the population on its own, compares, samples live values and returns `PASS_WITH_REMOVALS` with two IDs that the sync wrote in the meantime. The producer removes them.
5. **Gate.** `crm-workflows` lists the workflows that branch on language. The orchestrator asks the human one question: the before and after summary, the QA verdict and the workflows to pause. Approved.
6. **Write.** The workflows are paused. `crm-batch-writer` does a dry run, applies the batch, logs every write, verifies a sample and reports written, drift and not-found counts. The workflows are resumed.
7. **Close.** An hour later `crm-integrations` confirms the values held. `crm-todo` updates the item, and `crm-changelog` writes one line in the team changelog. The form and sync fixes go to their owners as human work, because the real fix is at the source.

## Stack

Claude Code (subagents, hooks, headless runs) · Claude Opus, Sonnet and Haiku · HubSpot (MCP connector and REST API) · Python scripts for bulk reads and batch writes · Notion (queue and changelog) · headless Chrome worker · scheduled automations · git

---
*Tool showcase. The code is private; this repo explains what the tool does and how it works.*
