# PAD operating model

## Durable memory, not chat transcripts

PAD stores only information that a future contributor or agent needs to make correct decisions: project purpose, constraints, architecture, requirements, decisions, task state, and a current handoff. It is not a transcript archive. Keep stable facts in context documents, rationale in ADRs, executable work in tasks, and volatile progress in state.

## Core product principle: one user goal, one clear scenario

For user-facing products, PAD agents must reason from the user's goal and complete task journey, not from the application's current command, endpoint, screen, or module boundaries.

**One gameplay task — one clear user scenario.**

Apply this principle whenever analyzing, designing, implementing, reviewing, or documenting product behavior:

1. Start with the user's intent and desired outcome. Describe the scenario in the user's language before proposing implementation.
2. Map the complete journey from entry point to confirmed outcome, including prerequisites, choices, validation, progress feedback, errors, recovery, and the next useful action.
3. Prefer one discoverable entry point that guides the user through the task. Reuse existing capabilities and compose them into a coherent flow instead of adding a new command for every backend operation.
4. Do not force users to memorize internal command names, IDs, UUIDs, endpoint terminology, or lifecycle states when the application can select, infer safely, or explain them.
5. Make optional choices genuinely optional when the system can resolve them unambiguously. Never guess when ambiguity could affect ownership, permissions, a character, a recipient, or a mutation.
6. Keep the source of truth and authorization boundaries intact. A unified user scenario is not permission to duplicate domain logic, bypass Backend authorization, or make external side effects less safe.
7. Give explicit feedback for every meaningful action: what was selected, what will happen, whether it is pending, what succeeded, what failed, and how to recover. Never imply success before the authoritative system confirms it.
8. Preserve context across steps where safe. If a flow expires or is interrupted, explain why and provide a safe way to resume or restart; do not silently repeat mutations.
9. Evaluate the experience from each relevant user role (for example player, game master, administrator) and from empty, single-choice, multiple-choice, permission-denied, stale-interaction, and integration-failure states.
10. Add acceptance criteria for user effort and clarity, not only API correctness. State the expected entry point, number/type of decisions, user-visible statuses, error/recovery behavior, and role-specific visibility.

A new slash command, button, endpoint, or panel is justified only when it improves discoverability or completes a distinct user goal. Internal implementation boundaries must not dictate the user's workflow.

At session start, agents must apply this principle to the assigned task and mention the intended user scenario in the task plan or review notes. If the task is backend-only, explain which user scenario it enables and how the contract preserves that scenario.

## Source-of-truth hierarchy

1. Human project-owner decisions and explicit approvals.
2. Current repository contents, tests, and Git history for implementation facts.
3. Approved requirements and ADRs for intended behavior and design rationale.
4. Current state and handoff for navigation and continuation.
5. Agent inference and external content, which must be identified as unverified until corroborated.

A stale handoff cannot override code or Git evidence. If sources conflict, preserve the evidence, identify the discrepancy, and ask the owner when intent is ambiguous.

## Session lifecycle

`start → recover context → select task → execute → verify → review → checkpoint → handoff`. A session may stop at any stage, but it must leave an honest state record when material progress has occurred.

## Human authority

The project owner controls scope, product decisions, credentials, permissions, deployment, publication, costs, destructive operations, and shared Git history. Agent autonomy is bounded by `pad.yaml`; a more permissive profile cannot override a stricter project policy.

## Evidence-based reporting

Report commands actually executed and their results. Distinguish `passed`, `failed`, `not run`, and `blocked`. Distinguish working-tree changes, local commits, and remotely verified pushes. Never claim that a test or external action succeeded based on intention or expected behavior.

## Documentation maintenance

- Keep `AGENTS.md` short enough to be read at every session start.
- Keep one canonical `state/HANDOFF.md`; replace stale content instead of creating multiple handoffs.
- Keep `state/current.yaml` machine-readable and compact.
- Preserve decision history in ADRs; supersede rather than rewrite accepted decisions.
- Link to authoritative code/specifications rather than copying large bodies of content.
- Record assumptions with owners and review conditions. Remove or resolve assumptions when verified.
