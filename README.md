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
5. Add a GitHub ruleset on `main` that requires the `check` status and lists
   Mergify as a bypass actor.
6. Keep Merge Queue disabled for rows 1-6, 8, and 9; enable it for row 7.
7. Set the repository default merge method to "Create a merge commit" so the
   direct auto-merge path is distinguishable from the Dependabot queue path.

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
