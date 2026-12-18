# Architecture

## Run loop

```mermaid
sequenceDiagram
  participant H as Human
  participant O as Orchestrator
  participant T as crm-todo
  participant S as Specialists
  participant Q as QA verifier
  participant WF as crm-workflows
  participant W as Batch writer
  participant I as crm-integrations
  participant C as crm-changelog

  H->>O: request or bug
  O->>T: intake
  T-->>O: queue item with a first investigation
  O->>S: briefs (read-only agents in parallel)
  S-->>O: findings and a batch file
  O->>Q: batch path and one-line purpose only
  Q-->>O: PASS / PASS_WITH_REMOVALS / FAIL
  O->>WF: which workflows trigger on these properties?
  WF-->>O: pause list
  O->>H: G1: rows, before and after, QA verdict, pause list
  H->>O: approve
  O->>WF: pause
  O->>W: apply the approved batch
  W-->>O: written, drift, not found, verified sample
  O->>WF: resume
  Note over I: one hour later
  O->>I: persistence check
  O->>T: update the item
  O->>C: log the delivered work
  O->>H: final report
```

## Standard write flow

1. A domain agent produces the batch (a dry run, nothing is written).
2. `crm-qa-verifier` checks it independently. FAIL goes back to the producer.
3. `crm-workflows` lists the workflows that trigger on or re-enroll by the batch's properties.
4. G1: the human sees the summary, the QA verdict and the workflows to pause.
5. The workflows are paused: API-visible ones by `crm-workflows`, the rest by `crm-ui-operator`.
6. `crm-batch-writer` applies the batch and logs every write.
7. The workflows are resumed the same way.
8. `crm-integrations` checks one hour later that the values held.
9. `crm-changelog` records the delivered work.

## The batch file

One CSV per proposal, named `<date>-<agent>-<topic>.csv`:

```
object,record_id,property,before,after,reason,source,approved
```

- Record IDs only. No names, emails or phone numbers.
- `source` is the signal behind the value. No source, no row.
- `approved` is filled by the human, never by an agent.
- A short header file next to it states the purpose in one sentence, the row count, the query used and the workflows that trigger on these properties.

## Components

| Component | Responsibility |
|---|---|
| Orchestrator | Plans, briefs, checks returns against the contract, holds gates. Has no CRM, shell or file-writing tools |
| Specialist agents | Read the CRM, write findings and batch files. Never write records |
| QA verifier | Rebuilds every batch from its purpose before a human sees it |
| Batch writer | The only path for record writes |
| Bulk script | Reads in bulk, applies batches 100 rows per call, logs each write, refuses rows whose live value drifted |
| Pre-tool hook | Blocks write credentials, secret printing, git commits and recursive deletes for the wrong roles |
| Single source of truth files | Property inventory and history, field dictionary, integration registry, segment inventory, rule documents. Agents read these before touching a property |
| Queue | One database for every CRM request, owned by the todo agent |
| Changelog | One page per area with weekly sections, owned by the changelog agent |

## Who owns what

Clear boundaries stop two agents from doing the same job in different ways.

| If the question is | It belongs to |
|---|---|
| The same thing exists twice | duplicate manager |
| The record is right, but linked wrong | association manager |
| A single record has an error | hygiene |
| What the rule is, and who breaks it | lifecycle pipeline |
| A new record arrived this hour | lead triage |
| Is the data arriving, and who wrote it | integrations |
| What the data should be | product data |
| What the forms collect | forms |
| Filling a missing value afterwards | enrichment |
| Who gets which email | email flows |
| How the email performed | email analytics |
| Who may be contacted at all | consent and subscriptions |
| Which lists exist and how they are built | segments |
| Measuring | reporting |
| Checking another agent's numbers | QA verifier |

## Triggers and schedule

| When | What runs |
|---|---|
| On demand | Any agent, through the orchestrator |
| Hourly | Lead triage |
| Every two hours | Pre-meeting briefs |
| Daily | No-show follow-up, meetings without an outcome |
| Weekdays | Hygiene |
| Monday | The weekly run: hygiene, duplicates, associations, enrichment backlog, integration heartbeat, email numbers, form and segment inventories, reporting snapshot, all in parallel. Then one batch list, QA, G1 and the write flow |
| First Monday of the month | Departed users and seats, consent and legal basis, product data conformance |
| Friday | Changelog weekly close, short week summary |

## Parallelism rules

- Read-only agents run in parallel in one step.
- Never two batch writers or two UI operators at the same time.
- No write while an agent that reads the same properties is still measuring.

## Failure handling

- **Return contract.** Every agent ends with the same block (task, result, findings, batch, human work, needs decision, next agent, evidence). A return that misses a field or cites no evidence is sent back to the same agent with what is missing. The orchestrator never fixes it itself.
- **Stop early.** A count that moves more than 50% against the last log, empty or failing queries, a job that needs a human-only action or another agent's surface, or a record last written by the product sync: the agent stops and says why.
- **Drift.** The writer skips rows whose live value changed. Above 5% drift in the dry run, it stops before writing anything.
- **Verification.** After writing, the writer re-reads a sample. One hour later the integrations agent re-reads the values to catch silent reverts.
- **Rollback.** Every row keeps its before value, so a batch can be applied in reverse.
