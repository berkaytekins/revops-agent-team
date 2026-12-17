# Data input

Three agents that watch where data comes from. Most data problems start at the source, so these agents propose source fixes for the owners of each system instead of patching records after the fact.

[Back to the team](../../README.md#the-agents)

## crm-integrations

**Role:** Watches every system that writes into the CRM: the product's app sync, internal helper apps, telephony, marketplace orders, messaging.
**Tier:** T0. It proposes nothing to write · **Model:** Sonnet, high effort: reading property history to work out who wrote a value needs care.

Keeps a registry with one row per writer: what it writes, whether it creates records, its normal volume, the last write seen and known issues.

| Job | What it checks |
|---|---|
| Heartbeat | Records and properties written in the last day and week against the normal volume. Zero where there should be traffic, or a jump of more than 3x, is a finding |
| Persistence | One hour after an approved write, re-reads the written values and reports kept, reverted, or changed and by whom |
| Overwrite watch | Values a person or agent fixed that a sync changed back within the week |
| Leaks | Records an integration creates without the fields the rules need (country, domain, email, association) |
| New writers | Any source writing records that is not in the registry |

When an integration is the cause, the fix belongs to its owner, so it goes to them as a package with record-level evidence.

## crm-forms

**Role:** The form inventory.
**Tier:** T0. Form edits are proposals; publishing is T3 · **Model:** Sonnet.

- For every form: fields, hidden fields, required fields, consent text, language and which property each field writes.
- Maps which workflows each form triggers.
- Finds missing capture fields (country, UTM parameters, consent), the invited-user form that creates customer seats rather than leads, and spam submissions.

## crm-product-data

**Role:** Owns the data contract between the product and the CRM.
**Tier:** T0 · **Model:** Opus: identity matching and account hierarchy rules are easy to get subtly wrong.

- Writes the specs for subscription and plan fields, access statuses, product usage signals, marketplace orders (deal plus line items) and the identity keys that tie a CRM record to a product account.
- Defines the head office and partner model for accounts with several locations.
- Checks the CRM against the specs and turns the gaps into requests for the product team.
- The boundary: integrations asks whether data arrives and who wrote it, product data defines what it should be, forms covers what the forms collect.
