---
name: verify-and-stop
description: Prove that completed work meets its acceptance criteria without expanding scope. Use for validation-only checks, phase gates, and last-mile proof before documenting.
---

# Verify and stop

Prove that work meets its acceptance criteria. Do not add scope. Do not fix new
things you find. Report, then stop.

## When to use

Use this before you record work with an implementation record, or when the user
asks you to confirm that a phase is done.

## Workflow

1. **Find the criteria.** Read the acceptance criteria for the task. For phase
   work, use the phase table in `docs/plans/cluster.md` section 4 or
   `docs/plans/base-layer.md` section 10 ("Done when"). State the exact criteria
   you will check.
2. **Run only the relevant checks.** Run read-only checks that prove each
   criterion. Do not change state. Respect the `git-readonly` skill.
3. **Record evidence.** For each check, capture the command, where it ran, and
   the result. Use Run from, Target, Access (RO or Write), and Scope (local or
   cluster). Mark anything you could not check `Not captured`.
4. **Report.** List each criterion as pass, fail, or not checked, with its
   evidence. Name what is not yet verified.
5. **Stop.** Do not start follow-up work. If a check fails, report it and let
   the user decide.

## Phase gate examples

- Phase 1a: `ifquery vmbr1` shows the config, `ip -br a` lists `vmbr1`,
  `ip_forward` is still `0`, no new iptables rules.
- Phase 3: all nodes `Ready`, pod-to-pod networking works, `local-path` is absent.
- Phase 4: a Git commit deploys a test workload on a static PV; the Postgres
  `kill -9` and restart test passes.

## Output

Keep the report short and scannable. Lead with pass or fail. End with the single
next step the user should take.
