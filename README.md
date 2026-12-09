# Mergify Merge Protections test

Test repository for migrating os-autoinst Mergify Workflow Automation rules to
Merge Protections with `auto_merge_conditions`. The config mirrors
`openqa-logwarn`: two-approval auto-merge, `merge-fast`, Dependabot bump, and
Dependabot changes that need review.

## Setup

1. Install the Mergify GitHub App on this repository.
2. In the Mergify dashboard, enable Merge Protections for this repository.
3. Create the `merge-fast` label.
4. Add a second reviewer with write access for the two-approval rows.
5. Import `ruleset.json` as a branch ruleset on `main`; it requires `check`
   from GitHub Actions and lets Mergify bypass with `exempt`.
6. Keep Merge Queue disabled for rows 1-6, 8, and 9; enable it for row 7.
7. Keep merge commits, squash, and rebase allowed; the default is a merge
   commit, which exposes the direct-path method loss in row 10.

## Ruleset import

1. Open the repository's Settings, then Rules, then Rulesets.
2. Choose New ruleset, then Import a ruleset.
3. Select `ruleset.json` and create it.
4. Confirm the required check is `check` with source GitHub Actions, and that
   Mergify is a bypass actor with the `exempt` mode.
5. For row 9, edit the ruleset and add `Mergify Merge Protections` with source
   Mergify (app ID 10562), test the direct merge, then remove the check again.
   Keeping it out matches today's `merge` action, which gates only Mergify
   merges.

## Test matrix

| # | Scenario | Expected |
| - | -------- | -------- |
| 1 | Dependabot bump PR, `check` green | auto-merges without approval |
| 2 | Human PR, 2 approvals, `check` green | auto-merges |
| 3 | Human PR, 1 approval | stays open |
| 4 | Human PR + `merge-fast`, 0 approvals | auto-merges |
| 5 | Matching PR with a failing `check` | stays open |
| 6 | Matching PR with a pending `check` | stays open |
| 7 | Merge Queue on, matching PR | enters the queue and merges |
| 8 | Fork PR, 2 approvals | same result as row 2 |
| 9 | Direct human merge, `Mergify Merge Protections` required vs not | blocked when required, allowed when not |
| 10 | Merge method with queue off/on | direct auto-merge uses the repository default; queue rules keep `squash` for Dependabot and `merge` for everything else |

Record the result of each row, the dashboard toggles, and the reviewer on the
tracking issue before rolling the config out to a real repository.
