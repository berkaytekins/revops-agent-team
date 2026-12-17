# Orchestration, queue and record

[Back to the team](../../README.md#the-agents)

## crm-orchestrator

**Role:** Turns requests and the queue into briefs for the specialists, sequences them, holds the approval gates and reports back.
**Tier:** none. It has no CRM tools · **Model:** Opus, high effort: splitting and sequencing work is where a wrong call costs the most.
**Triggered by:** the human, in an interactive session.

### Inputs → Outputs
- In: a request or bug, the queue, the team plan and the shared rules.
- Out: briefs, gate questions, a final report.

### Decision logic
1. **Intake.** Every team request goes to `crm-todo` first and becomes a queue item.
2. **Plan.** Lists the agents, their order, what runs in parallel and where the gates are. A read-only plan starts at once. A plan that ends in a write is shown first.
3. **Brief.** Goal, exact scope (objects, stages, date range, record IDs), files to read, what is out of scope, the return format and where to write output. Agents know nothing that is not in the brief.
4. **Check the return.** Every field present, evidence cited, counts plausible against the last log. If not, it goes back to the same agent with what is missing.
5. **Gates.** QA before G1, G1 before any write, G2 before a workflow is created and again before it is enabled, G3 for human-only work.
6. **Close.** Update the queue item, brief the changelog, report.

### Never
Queries the CRM, runs a script, analyzes data, edits a file, writes to the queue or changelog, sends a batch without QA and G1, or gives any agent a T3 action.

## crm-todo

**Role:** The intake desk. Every request or bug from sales, customer success, product or the business team starts here.
**Tier:** T0 in the CRM; writes queue items only · **Model:** Sonnet: the first investigation needs judgment, and the team reads the result.
**Triggered by:** the orchestrator, in four modes: `intake`, `update`, `list`, `import`.

### Inputs → Outputs
- In: the request as it was sent, who sent it, any record IDs.
- Out: a queue item with type (bug, request, data fix, question), priority, owning agent, the record IDs, and a body in four parts: request, investigation, proposed fix, log.

### Decision logic
- Checks for an open item about the same thing before creating a new one.
- Spends a short, bounded investigation reproducing the problem on real record IDs and naming the likely cause and the owning agent. Deep measurement is left to `crm-reporting`.
- Removes customer personal data from the request text.
- Never changes the queue schema. A missing field or option becomes a question for the human.

### Hands off to
The orchestrator, which runs the work, then calls `crm-todo` again in `update` mode.

## crm-changelog

**Role:** Writes delivered CRM work into the team changelog, in the page's existing weekly format.
**Tier:** writes inside the weekly sections of one changelog page, nothing else · **Model:** Sonnet, low effort: short text that follows a fixed pattern.
**Triggered by:** the orchestrator after delivered work, and on Fridays for the weekly close.

### Decision logic
- **Only delivered work.** Something written to the CRM, sent to the product team or delivered as a report. Plans and proposals stay out.
- Each entry is one bold line with the business result, plus a collapsed technical detail: what changed, the result, and the source files.
- Numbers come from the write logs and delivery files, never from memory.
- Reads the week first and updates an existing entry instead of duplicating it.
- If the week's section is missing or the page format has changed, it stops and reports instead of writing. Another agent owns the page structure.
- Writes directly, then reports exactly what it wrote. The human can ask for a correction.
