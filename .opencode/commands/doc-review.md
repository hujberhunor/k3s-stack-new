---
description: Review a documentation record before it is final
agent: docs
---

Review this documentation record: $ARGUMENTS

Check and report, one finding per line:

1. **Facts:** Each claim, command, version, and output is supported, not
   invented. Unknowns are marked `Not captured` or `Unknown`.
2. **Commands:** Each important command states Run from, Target, Access
   (RO or Write), and Scope (local or cluster).
3. **Reasoning:** The author's reasoning is separate from an agent's assessment.
4. **Links:** Wikilinks use the vault root and point at notes that exist.
5. **Duplication:** No content is duplicated that should be a link instead.
6. **Secrets:** No secrets, tokens, keys, or passwords.
7. **ASD-STE100:** Report `Rule | Original | Simplified` rows for each style
   violation.

Do not edit files unless I ask. Report pass or fail per check, then stop.
