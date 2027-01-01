---
name: to-spec
description: Turn a settled scope into a spec, filed as an issue.
disable-model-invocation: true
---

# To spec

Turn the **scope** settled earlier in this conversation into a **spec**: one issue that says what to build, why, and how. If no scope was settled in this conversation, tell the user to run `/scope` first and stop.

Work with issues, PRs, and labels through the `forge` skill.

Ask the user every question, including a confirmation, through your harness's interactive question tool when it has one (e.g. `AskUserQuestion` in Claude Code), with the likely replies as options; show anything they must review, such as an issue body, as text first. Only without such a tool, type the question as text.

## Steps

1. **Work out the approach.** Read the code the scope touches, then decide how to build it: the modules to change, the interfaces between them, the data that moves, and the interfaces where tests observe behaviour (the seams). Grill the user with the `grilling` skill on choices only they can make. Judge whether the spec fits one PR: a spec that fits one PR is built as its own task, with no `/to-tasks`. Done when every acceptance criterion maps to a part of the approach and you know whether it fits one PR.
2. **File the spec** as an issue, using [SPEC-FORMAT.md](SPEC-FORMAT.md), labelled `kind: spec` plus the type label from the project's conventions, if it defines one, and `status: ready` if it fits one PR. First show the user the title, body, and labels, naming any label that does not exist yet, and create the issue and missing labels only after they confirm. Done when the issue exists and you have given the user its link.
3. **Record what outlives the spec** with the `documenting` skill: new terms, decisions, and conventions settled along the way. Done when each is written or the user has said there are none.
4. **Ship the docs**, if step 3 wrote anything. If the spec fits one PR, they ship in its code PR: commit them on the branch `/to-pr` will build on, from the default branch, named per the project's conventions, or `<type>/<spec-number>/<title>` if it has none, push it without opening a PR, and add `Branch: <name>` to the spec issue body, as [SPEC-FORMAT.md](SPEC-FORMAT.md) shows. Otherwise open a docs PR: commit the docs on a `docs` branch from the default branch, named per the project's conventions, or `docs/<spec-number>/<title>` if it has none, and open a PR to the default branch, titled per the project's conventions, with `Refs #<spec>` in the body, not `Closes`, so its merge leaves the spec open. Add `Docs: #<pr>` to the spec issue body, as [SPEC-FORMAT.md](SPEC-FORMAT.md) shows. First show the user the branch and, for a docs PR, its title and body, and push only after they confirm. Done when the branch or PR exists, the spec links it, and you have given the user its link.

Then, if the spec fits one PR, tell the user to run `/to-pr <spec>` to build it. Otherwise tell them to run `/to-tasks` to split the spec into tasks, and to merge the docs PR before `/to-pr`: no task starts while it is open.
