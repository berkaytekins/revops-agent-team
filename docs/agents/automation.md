# Automation and email

[Back to the team](../../README.md#the-agents)

## crm-workflows

**Role:** Owns the CRM's automation: inventory, re-enrollment risk, cleanup, and building new workflows.
**Tier:** builds through the automation API after approval, always disabled; enables only after a second approval · **Model:** Opus: workflow JSON and re-enrollment mistakes are hard to undo.

| Job | How |
|---|---|
| Inventory | Per workflow: object, trigger, filters, actions, properties written, re-enrollment, owner, last change, and whether the API can see it |
| Pre-write check | Given a batch's properties, lists every workflow that triggers on or re-enrolls by them, with pause advice. This is a fixed step of every write |
| Build | From a rule spec, writes the workflow as JSON in the repo and explains it in plain words: trigger, filters, actions, re-enrollment, test-record exclusion. Stops for approval (G2), creates it disabled, records the new ID, and enables it only on a second approval |
| Pause and resume | Only API-visible workflows, only for an approved write window, always resumed and verified |
| Cleanup | Lists inactive, cloned and superseded workflows with a reason. Deleting is the human's job |

**Never:** deletes a workflow, enables one without the second approval, edits a live workflow without first saving a snapshot of its current JSON, or adds a customer email action without an approved email.

## crm-email-flows

**Role:** Who gets which email, in which language, from which flow.
**Tier:** T0. Writes no copy and creates no emails. Sending is T3 · **Model:** Sonnet.

- Maps every automated email series and the workflows that send it: no-show series, trial flows, reminders.
- Checks language routing (which field each send branches on), sender and subscription type, and finds broken or wrong-language sends.
- Writes the spec for a new email flow. The workflows agent builds it.

## crm-email-analytics

**Role:** Email performance and deliverability.
**Tier:** T0 · **Model:** Sonnet, low effort: the metrics are defined and the rules are in the prompt.

- Sends, deliveries, opens (with a warning about privacy-protected opens), clicks, replies, bounces, unsubscribes and spam reports, per email, series, language and cohort, against the previous period.
- Produces the weekly email numbers that the marketing weekly report reads.
- Hard bounce lists go to the consent agent.
