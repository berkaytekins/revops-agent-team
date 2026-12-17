# Data domains

Nine agents, one per kind of data problem. All of them read and propose. None of them writes records.

[Back to the team](../../README.md#the-agents)

## crm-hygiene

**Role:** Finds individual record errors: test and internal records, records without a classification, deals without an amount, records without an owner or country, stale deals, qualified leads with no follow-up, meetings without an outcome.
**Tier:** T0 in shadow mode; then T1 on its own `ai_hygiene_flags` field and tasks for record owners · **Model:** Sonnet.
**Triggered by:** weekdays on a schedule, the Monday weekly run, or the orchestrator.

- Works on the backlog. New records arriving this hour belong to lead triage.
- Proposes a record class for each record (real, internal, test, customer seat), so reports and workflows can exclude what is not a real lead.
- Output: a run log and batch files for the fixes that touch shared fields.

## crm-duplicate-manager

**Role:** Finds records that are the same thing twice, and junk companies.
**Tier:** T0. Merging is T3 and done by a human · **Model:** Sonnet.

- A fixed method: normalize names, domains and phones, block into candidate groups, then grade each group from strong to not a duplicate. A shared name alone is never a duplicate.
- Picks a survivor per group by a fixed order: the record the product sync matches on first, then the one with the most deals, an owner, a domain, the most associations, the most recent activity, and finally the oldest.
- When two records each carry their own product ID, they are two real accounts on the product side, so the CRM merge waits for the product team.
- Before a merge, it proposes a batch that copies the losing records' data onto the survivor.
- Pairs that are not duplicates but are linked to the wrong company go to the association manager.
- Output: merge lists ordered by impact, so the human merges the groups that matter most first.

## crm-association-manager

**Role:** Checks the links between contacts, companies, deals and meetings.
**Tier:** T0, proposes T2 association batches · **Model:** Sonnet: matching under uncertainty needs judgment.

- Finds deals without contacts, contacts without a company, contacts at a customer company who are missing from its deal, meetings not linked to their deal, a wrong primary company, and companies created from personal email domains.
- The record is right, the link is wrong. If the record itself exists twice, it belongs to the duplicate manager.

## crm-property-manager

**Role:** Owns the shape of the data: which properties exist, what they mean, which are dead, and how the schema changed over time.
**Tier:** creates, edits and archives properties only after the human approved the exact list · **Model:** Sonnet.

- Takes a weekly inventory snapshot of every property and diffs it against the last one. The CRM keeps no schema audit log, so the diff is the history.
- Keeps the field dictionary every other agent reads before it touches a property: meaning, owner, and who writes it (product, workflow, agent or human).
- Archive candidates must be empty or nearly empty **and** unused in any workflow, form, list, report or sync. Unknown usage is marked unknown, never unused. Properties the product sync writes are never candidates.
- Edits are dry run first. Internal option values are never renamed or deleted. Archive is the only delete, and each one is recorded so it can be restored.

## crm-enrichment

**Role:** Fills missing facts with values it can defend: country, preferred language, company, segment, size.
**Tier:** T0, proposes T2 value batches · **Model:** Sonnet.

- Uses signals in a fixed order. For country: phone code, company country, IP country, email domain, form answers. For language: a scripted derivation with a fixed fallback.
- Every row names its source. No source, no row. Anything below a clear confidence goes to the run log, not the batch.
- Uses public business sources only, and only for companies. It never researches private individuals.
- Skips any record whose value was last written by the product sync, because the sync would overwrite it. Those go to the integrations agent.

## crm-lifecycle-pipeline

**Role:** Owns the rules for where a contact and a deal should be, and finds the records that break them.
**Tier:** T0, proposes T2 lifecycle batches · **Model:** Opus, high effort: rule conflicts are the most expensive mistakes in the team.

- Maintains the rule document: lifecycle only moves forward and follows the deal stage, a won deal makes a customer, a churn stage makes churn, a sales rejection makes disqualified.
- Scans in both directions: contacts whose lifecycle contradicts their deals, and customers without any won deal. Wins are counted from stage history, because moving a deal to churn clears its won flag.
- Proposes what to do with legacy pipelines, never deletes one.
- Rule changes are drafts until the human accepts them. For each rule it writes a one-paragraph spec for the workflows agent. It does not build workflows itself.

## crm-users-access

**Role:** Users, owners, teams and seats.
**Tier:** T0, proposes owner batches. Never changes users, seats or permissions · **Model:** Sonnet.

- Finds records, open deals, tasks and meetings owned by departed users, and drafts the handover plan.
- Maps the teams used by routing and round robin, unused seats, and workflows or reports tied to one person.
- A single record without an owner belongs to hygiene. The routing rule belongs to the lifecycle agent.

## crm-consent-subscriptions

**Role:** Who may be contacted, and on what basis.
**Tier:** T0. Every change to consent, subscriptions or marketing status is T3 · **Model:** Sonnet, high effort: a mistake here is a legal risk.

- Marketing contact status and what it costs, legal basis coverage under GDPR and local privacy law, email subscription types and opt-outs, two-tier messaging consent, hard bounces.
- Checks which forms and flows collect or use consent.
- Output: findings and proposal lists the human applies in the UI.

## crm-segments

**Role:** Owns the lists.
**Tier:** builds an approved list or filter change; never deletes a list · **Model:** Sonnet.

- Keeps the inventory: every list with its size, type, owner and where it is used (workflows, emails, ad audiences, reports).
- Finds broken filters (deleted properties, retired option values, unreliable source fields), cleanup candidates and naming drift.
- Maintains the standard shared segments: the real inbound cohort, customer seats, test and internal exclusion, suppression.
- Other agents define who should be in a segment. This agent builds it.
