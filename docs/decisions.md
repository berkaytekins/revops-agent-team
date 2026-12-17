# Design decisions

## ADR-1: One agent writes records
- **Context:** Many agents find problems in the same records. If each fixed its own findings, two agents could race on one record, and there would be no single place to audit or stop writes.
- **Decision:** Only `crm-batch-writer` writes records and associations, and only rows a human approved. The other write surfaces each have one owner too: workflows, property schema, lists, the queue and the changelog.
- **Trade-off:** Every fix waits for a batch and a gate. Small fixes are slower, but nothing reaches the CRM without passing the same path.

## ADR-2: The orchestrator cannot do the work
- **Context:** A coordinator with data tools tends to answer from its own analysis and skip the specialists.
- **Decision:** The orchestrator has no CRM, shell, browser or file-writing tools. It can only read the plan files and the queue, brief agents, and ask the human. A hook blocks it if it tries anything else.
- **Trade-off:** Even a one-line question goes through an agent. In return, every answer comes with evidence from the agent that owns that domain.

## ADR-3: Every batch is verified blind, on a different model
- **Context:** A producer agent reviewing its own batch repeats its own mistakes, often a query filter that the CRM API silently ignores.
- **Decision:** `crm-qa-verifier` gets only the batch path and a one-line purpose. It rebuilds the population with its own query first, and reads the producer's method only after that. It runs on Opus while most producers run on Sonnet. It never edits the batch. It returns PASS, PASS_WITH_REMOVALS (fewer than 10% of rows) or FAIL.
- **Trade-off:** Each batch costs a second full query. The cost is small compared with writing a wrong batch to shared fields.

## ADR-4: Workflows are built through the API, created disabled
- **Context:** Workflows built by hand in the UI leave no history and no review.
- **Decision:** New workflows are written as JSON in the repo, explained in plain words, approved, created through the automation API with `enabled: false`, and turned on only after a second approval. The UI operator is a fallback for what the API cannot see.
- **Trade-off:** Two gates per workflow. In return every workflow has a diff, a snapshot before each edit and a clear owner.

## ADR-5: Hooks are a safety net, not the boundary
- **Context:** Hooks defined in agent files only load in trusted interactive sessions. Scheduled headless runs do not count as trusted, so the guard would silently not run there.
- **Decision:** Three layers: the tool list per agent, the prompt rules, and the hook. Every scheduled run also starts with explicit deny rules for write credentials, write tools and git push, which apply regardless of hooks.
- **Trade-off:** The same rule is written in more than one place. That redundancy is the point.

## ADR-6: Subagents cannot ask the human
- **Context:** If every agent could ask questions, approvals would be scattered across sessions.
- **Decision:** Only the orchestrator talks to the human. A subagent puts its questions under `Needs decision` and stops. The orchestrator asks one self-contained question and resumes the same agent with the answer.
- **Trade-off:** A subagent may stop where a quick question would have been enough. In return, every approval is in one place and easy to review.

## ADR-7: The queue and the changelog are separate agents
- **Context:** Both write to the same workspace, so merging them looked simpler.
- **Decision:** Keep them apart. The todo agent needs CRM read access to investigate requests. The changelog agent does not, and merging them would give it access it has no use for.
- **Trade-off:** One more agent to maintain, for least privilege.

## ADR-8: Model versions are pinned
- **Context:** A model alias silently changes when a new version ships, which changes behavior without a review.
- **Decision:** Every agent names an exact model ID. Upgrades are deliberate and recorded in the team plan.
- **Trade-off:** Upgrades are manual.
