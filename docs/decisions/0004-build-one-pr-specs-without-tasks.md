# Build one-PR specs without tasks

A spec that fits one PR skips `/to-tasks` and goes straight to `/to-pr`, which takes the spec issue as its task, and its docs ship in that code PR instead of a docs PR merged first. A single task sub-issue would only repeat the spec, and a docs PR to merge before the code starts is a second review for a small change. Specs with several tasks keep the docs PR, so every task builds on reviewed docs. The cost: `to-pr`, `rework-pr`, and `cleanup` accept a `kind: spec` issue wherever they accept a task.
