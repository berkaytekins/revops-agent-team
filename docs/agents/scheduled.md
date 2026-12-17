# Scheduled operations

Two agents that run on their own schedule. Both are in a staged rollout: shadow mode first, then writes to their own fields, notes and tasks.

[Back to the team](../../README.md#the-agents)

## crm-lead-triage

**Role:** Classifies every new inbound contact within the hour and suggests a disqualification reason for sales to confirm.
**Tier:** shadow (run log only), then T1 on its own `ai_triage_*` fields · **Model:** Haiku: frequent, high-volume classification. If agreement in shadow mode stays low, it moves up to Sonnet.
**Triggered by:** hourly, or the orchestrator.

### Inputs → Outputs
- In: contacts created since the last run in the real inbound cohort; the form they filled, email domain, company, country, UTM parameters and first referrer, existing deals and companies, product account fields.
- Out: a class, a short reason and a confidence per contact. For a rejection, one of the existing reason values.

### Classes
Product signup · marketplace buyer · marketplace seller · existing customer · customer seat (an invited user, not a lead) · end consumer · competitor · spam or test.

### Never
Changes lifecycle, owner or deal stage. Sends an email. Repeats what an existing routing workflow already does; it reports the records where it disagrees with one.

### Promotion
Two weeks or more in shadow, with every classification logged next to what sales decided. At 85% agreement or higher it starts writing its own fields.

## crm-meetings

**Role:** Prepares reps for meetings and keeps meeting records honest.
**Tier:** shadow (run log only), then T1 notes and tasks · **Model:** Sonnet: reps read the brief, so quality is visible.
**Triggered by:** every two hours for briefs, daily for no-shows and outcomes.

| Job | What it does |
|---|---|
| Pre-meeting brief | For meetings in the next 24 hours: the channel the contact came from, forms and visits, earlier deals and meetings, product usage, a short public company summary and talking points. Written as a note the customer never sees |
| No-show follow-up | An automated email series already goes to the customer, so the agent never sends a second message. It creates a reschedule task for the owner with a personal message draft in the contact's language, and measures whether the series went out and the meeting was rebooked |
| Outcome discipline | Meetings more than 48 hours old with no outcome get a task for their owner |

Filling in the outcome itself from evidence is the job of a separate rule engine in the [sales meeting intelligence](https://github.com/berkaytekins/sales-meeting-intelligence) repo.
