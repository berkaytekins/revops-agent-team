# Measurement and control

[Back to the team](../../README.md#the-agents)

## crm-reporting

**Role:** Measures the CRM: counts, cohorts, lifecycle and pipeline scans, deal and meeting audits, the weekly management report, sales cycle tables, saved reports and dashboards.
**Tier:** T0; creates saved reports only after approval · **Model:** Sonnet.

- Uses defined cohorts, such as the real inbound cohort, which excludes imports, manual entries and integration-created records.
- Knows the traps of the CRM query layer: cross-object filters that are silently ignored, limits that apply per group, and source fields that are unreliable for attribution.
- Measures. It does not fix another agent's work. If it sees an inconsistency, it names the agent that should look.

## crm-qa-verifier

**Role:** The second pair of eyes. Checks every batch, and headline report numbers on request, before the human sees them.
**Tier:** T0. It never edits a batch · **Model:** Opus, medium effort. A different model from the producers gives an independent view.
**Triggered by:** the orchestrator, for every batch before G1.

### Inputs → Outputs
- In: the batch path and a one-line purpose. Not the producer's query or reasoning.
- Out: a verdict file next to the batch.

### Decision logic
1. **Rebuild the population** from the purpose with its own query. Compare: in the batch only, in its own result only, in both. Explain every difference.
2. **Only then** read the producer's header and look for known query traps.
3. **Check the rules on every row:** cohort rules, customer seats are not leads, no values the product sync owns, no retired properties, valid option values, no personal data in the file.
4. **Live sample:** every row if the batch is small, otherwise a random sample plus every edge case (empty before value, internal domain, several associations, a very recent change). The live value must still match `before`. For contested values, check who wrote the current one.
5. **Size sanity:** a row count more than 50% away from the last run of the same check is a finding.

### Verdict
```
Verdict: PASS | PASS_WITH_REMOVALS | FAIL
Population: batch <n> · rebuilt <n> · overlap <n> · batch-only <n> · rebuilt-only <n>
Rule violations: <rule → row count → sample record IDs>
Drift: <rows whose live value no longer matches before>
Remove: <record IDs to drop, with reason>
Why FAIL: <the one or two reasons the batch must be rebuilt>
Evidence: <queries and tool calls>
```

`PASS_WITH_REMOVALS` only when the removals are under 10% of rows and the rest is clean. It does not soften a FAIL because the producer's explanation sounds reasonable.
