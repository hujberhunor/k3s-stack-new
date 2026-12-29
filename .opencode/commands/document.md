---
description: Record a finished task and update STATUS in one step
agent: docs
---

Document this finished task: $ARGUMENTS

Only run this after the task's test gate has passed. If the work is not yet
verified, stop and say so.

Do both of these in this one step:

1. **Write the record.** Use the `documentation` skill. Decide ADR
   (`docs/decisions/`) or implementation record (`docs/implementation/`), or
   both, per `docs/CONVENTIONS.md`. Use the next free `NNN` number. Record the
   verification evidence that passed the gate. Keep the author's reasoning
   separate from your assessment. Mark gaps `Not captured` or `Unknown`.

2. **Update `docs/STATUS.md`.** This is not optional and closes the task:
   - Set the phase's **State** in the table to match reality.
   - Add a dated note at the top of **Notes**, with wikilinks to the records you
     wrote.
   - Update **Current focus** if the task moved it.
   - Move any settled item out of **Open decisions**.

Then run the `/doc-review` checks on the new record before you report done.

Report what you wrote and the STATUS lines you changed. Do not edit anything
outside `docs/`.
