# Executors

The two agents that change things. Both do exactly what their brief says and nothing more.

[Back to the team](../../README.md#the-agents)

## crm-batch-writer

**Role:** The only agent that writes CRM records. Applies one approved batch, logs every write and verifies the result.
**Tier:** executes T1 and T2 rows from an approved batch; writes nothing outside it · **Model:** Sonnet, low effort: a script does the work, the agent checks the preconditions and the result.
**Triggered by:** the orchestrator, after QA and G1.

### Preconditions (all must hold, otherwise it stops)
1. The brief names one batch file and says the human approved it, and the file has approved rows.
2. The brief says which workflows were paused, or that none needed pausing.
3. No other write is running.

### Steps
1. Count the approved rows by object and property. If the count differs from the brief, stop.
2. Dry run. If drift or missing records are above 5% of rows, stop and report the counts.
3. Apply, 100 rows per call. Each write is appended to the day's write log with its before and after value.
4. Verify by re-reading a sample of the written rows. Every one must show the new value.
5. Report written, drift, not found, already linked and unsupported counts, and the verification result.

Rows the bulk script cannot apply (some association types, notes, tasks) go through the CRM connector in small calls, still only from the approved batch, still logged. If that is not possible either, they come back as human work.

### Never
Writes a row that is not approved, changes an `after` value, retries a failed row with a different value, deletes or merges anything.

## crm-ui-operator

**Role:** The fallback for what the APIs cannot do: reading and pausing workflows the API cannot see, chat app actions inside workflows, form settings, property history, required and read-only field settings.
**Tier:** does exactly the briefed steps; never deletes or merges · **Model:** Sonnet, low effort.
**Triggered by:** the orchestrator, with step-by-step instructions.

- Drives a headless browser worker. Only one browser job runs at a time.
- The API is always tried first. This agent is the slow path, used only when the API cannot see or do the job.
- Reports what it saw and every step it took.
