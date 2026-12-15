# Task execution protocol

1. Read the complete task and all linked requirements and decisions.
2. Confirm the task is `ready` or obtain owner approval to start it from another state.
3. Inspect the repository and identify relevant code, tests, and conventions.
4. Describe the user scenario this task serves: user intent, entry point, required choices, authoritative outcome, visible feedback, and recovery path. For backend-only work, name the user journey enabled by the contract.
5. Apply **one gameplay task — one clear user scenario**. Compose existing capabilities into a coherent journey where practical; do not add commands merely to mirror endpoints. Keep optional choices optional only when unambiguous, and never weaken authorization or source-of-truth rules.
6. Restate the objective and acceptance criteria internally; ask if they conflict or are not testable.
7. Work only within the approved scope and declared file ownership. Keep unrelated user changes untouched.
8. Implement the smallest coherent solution. Add or update tests alongside behavior.
9. Run focused checks, then broader checks when practical. Record exact commands and outcomes; distinguish not-run from failed.
10. Review the diff for accidental changes, secrets, generated artifacts, scope creep, and whether the user scenario is actually complete.
11. Update task status and progress log. A task enters `review` when implementation is ready for independent review; it enters `done` only after its completion contract is satisfied.
12. Synchronize `state/current.yaml` and `state/HANDOFF.md` when the next action or project state materially changes.
