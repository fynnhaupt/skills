---
name: forge
description: Work with issues, PRs, and labels on the repo's forge, GitHub through gh or Forgejo through fj. Use when another skill reads or changes an issue, PR, or label, or when the repo is hosted on Forgejo.
---

# Forge

The **forge** is the service that hosts the repo's issues and PRs. Skills say what to do there; this skill says how on each forge.

## Pick the forge

Take the host of the repo's remote (`git remote -v`), `origin` if there are several:

- **GitHub**: `github.com`, or a host `gh auth status` lists. Use the `gh` CLI.
- **Forgejo**: a host `fj auth list` lists, or a remote for which `fj whoami --remote <remote>` succeeds, since the SSH host can differ from the web host. Use the `fj` CLI.

If neither fits, or the forge's CLI is missing or not logged in, tell the user what to install or log in to (`gh auth login`, `fj -H <host> auth login`) and stop.

## Operations

Only what differs or is easy to get wrong; for anything else, read the CLI's `--help`.

| Operation                      | GitHub                                                                                                 | Forgejo                                                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Create an issue                | `gh issue create --title --body-file --label`                                                          | `fj issue create "<title>" --no-template --body-file <file>`, then set its labels                                                |
| List issues by label           | `gh issue list --label "<label>" --state <open\|closed> --limit 1000`                                  | `fj issue search --labels "<a>,<b>" --state <open\|closed> --all`                                                                |
| Create a label                 | `gh label create "<label>"`                                                                            | `fj repo labels create "<label>" <hex-color>`                                                                                    |
| Swap labels                    | `gh issue edit <n> --add-label --remove-label`, same for `gh pr edit`                                  | `fj issue edit <n> labels --add "<label>" --rm "<label>"`, same for `fj pr edit`                                                 |
| Assign to the user             | `--add-assignee @me` on `gh issue edit`, `--assignee @me` on `gh pr create`                            | `fj issue assign <n> <user>`, `fj pr assign --pr <n> <user>`, with the name from `fj whoami`                                     |
| Add a sub-issue                | `gh api repos/{owner}/{repo}/issues/<parent>/sub_issues -F sub_issue_id=<id>`                          | `fj issue depend add <spec> <task>`                                                                                              |
| List sub-issues                | `gh api repos/{owner}/{repo}/issues/<n>/sub_issues`                                                    | the `kind: task` issues in `fj issue depend list <spec>`                                                                         |
| Find the parent                | `gh api repos/{owner}/{repo}/issues/<n>/parent`, a 404 means none                                      | the `kind: spec` issue in `fj issue block list <task>`                                                                           |
| Mark "blocked by"              | `gh api repos/{owner}/{repo}/issues/<n>/dependencies/blocked_by -F issue_id=<id>`                      | `fj issue depend add <task> <blocker>`                                                                                           |
| List "blocked by"              | `gh api repos/{owner}/{repo}/issues/<n>/dependencies/blocked_by`                                       | `fj issue depend list <task>`                                                                                                    |
| Find the PR linked to a task   | `gh pr list --state all --limit 1000 --search "<n> in:body"`, keep those whose body says `Closes #<n>` | `fj pr search "<n>" --state all --all`, keep those whose body says `Closes #<n>`                                                 |
| Open a PR                      | `gh pr create`, with `--draft` for a draft                                                             | `fj pr create "<title>" --head <branch> --body-file <file>`, titled `WIP: <title>` for a draft, then set its labels and assignee |
| Mark a PR ready for review     | `gh pr ready <n>`                                                                                      | `fj pr edit <n> title "<title>"`, without the `WIP: `                                                                            |
| Read reviews and line comments | `gh pr view <n> --json reviews` and `gh api repos/{owner}/{repo}/pulls/<n>/comments`                   | `fj pr review <n> list --comments --all`                                                                                         |
| Reply to a line comment        | `gh api repos/{owner}/{repo}/pulls/<n>/comments/<comment-id>/replies -f body="<reply>"`                | no command: `fj pr comment <n> "<reply>"`, quoting the comment and naming its file                                               |
| Close an issue as completed    | `gh issue close <n> --reason completed`                                                                | `fj issue close <n>`                                                                                                             |

On GitHub, sub-issues and "blocked by" take the issue's `id` (`gh api repos/{owner}/{repo}/issues/<n> --jq .id`), not its number.

Forgejo has no sub-issues, so there a spec depends on each of its tasks. An open task then also keeps its spec from being closed.

## Traps in `fj`

- Without a body, title, or comment text, `fj` opens an editor and hangs. Always pass it.
- With several remotes, `fj` does not default to `origin`. Name it: `fj issue -R origin …`, `fj pr -R origin …` (before the subcommand), `fj whoami --remote origin`, and `fj repo labels <host>/<owner>/<repo> …`.
- Setting a label that does not exist only prints a note and still exits successfully. Create it first, and check the labels with `fj issue view <n>` or `fj pr view <n>` after setting them.
- Searching for a label that does not exist ignores it and returns unrelated issues. Check first that it is in `fj repo labels view`.
- `create` prints only the number and title. The link is `https://<host>/<owner>/<repo>/issues/<n>`, or `/pulls/<n>` for a PR.
- `fj issue depend list` and `fj issue block list` show no labels; view each issue to tell its kind.
- `view` puts `> ` before every body line. Strip it before you write a body back with `edit`.
- `fj issue depend remove` can fail with `unexpected status code 201` although it worked. List the dependencies to check.
