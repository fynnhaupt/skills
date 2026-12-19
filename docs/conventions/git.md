# Git

- Commit and push only when asked.
- Commit messages: short, imperative, lowercase, no prefix (e.g. `add readme`).
- On a PR, you may merge updates from the base branch into it. Merge the PR itself only when asked.

## Branches, PRs, and labels

Every branch has one type:

| Type    | For                                      | Label           |
| ------- | ---------------------------------------- | --------------- |
| `fix`   | Something isn't working                  | `bug`           |
| `feat`  | New feature or request                   | `enhancement`   |
| `chore` | Maintenance work                         | `chore`         |
| `docs`  | Improvement or addition to documentation | `documentation` |

- Branch name: `<type>/<title>`, type lowercase (e.g. `feat/add-grill-me-skill`). For an issue: `<type>/<issue-id>/<title>` (e.g. `feat/12/add-grill-me-skill`).
- PR title: `<Type>: <title>`, type capitalized (e.g. `Feat: add grill-me skill`). For an issue: `<Type> #<issue-id>: <title>` (e.g. `Feat #12: add grill-me skill`).
- Give issues and PRs the label matching their type.
- Assign a new PR to its creator (`gh pr create --assignee @me`).

## Workflow labels

Specs and tasks are issues; workflow labels carry a prefix so they sort together and don't collide with a project's own labels.

| Label                   | On         | Meaning                                 |
| ----------------------- | ---------- | --------------------------------------- |
| `kind: spec`            | issue      | The issue is a spec.                    |
| `kind: task`            | sub-issue  | The issue is a task of its parent spec. |
| `status: ready`         | task issue | The task is filed and not started.      |
| `status: in-progress`   | task issue | The task has started and is not merged. |
| `status: in-review`     | PR         | The PR waits for review.                |
| `status: rework-needed` | PR         | Review asked for changes.               |

- The task issue says the task has started; review status lives on the PR only (see [0003](../decisions/0003-track-review-status-in-pr-labels.md)).
- Filing a task: add `status: ready` to the issue; a spec that fits one PR gets it too, and loses it if it is later split into tasks.
- An open task issue with `status: ready`, no linked PR, and no open "blocked by" issue can be started once its spec's docs PR, if the spec names one (`Docs: #<pr>`), is merged.
- A spec that fits one PR gets no task sub-issues and is its own task: it is started, labelled, and closed by its PR like a task, and its docs ship in that PR, on the branch its body names (`Branch: <name>`), instead of a docs PR (see [0004](../decisions/0004-build-one-pr-specs-without-tasks.md)).
- A spec's docs PR carries `Refs #<spec>`, not `Closes`, so its merge leaves the spec open.
- Starting a task: swap the issue's `status: ready` for `status: in-progress`.
- Its PR stays a draft while the task is built. Marking it ready for review: add `status: in-review` to the PR; the issue keeps `status: in-progress` until the merge closes it.
- Asking for changes: swap the PR's `status: in-review` for `status: rework-needed`; after the rework, swap it back.
- Merging the PR closes the task issue; no status label is needed for done. Cleaning up afterwards removes the `status:` labels from the task issue and its PR.
- Close a spec once all its tasks are closed and its docs PR, if any, is merged.
- Mark a task that waits on another with GitHub's "blocked by" dependency, not a label.
- Ask the user before creating an issue or a missing label.
