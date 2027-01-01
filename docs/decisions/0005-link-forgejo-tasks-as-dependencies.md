# Link Forgejo tasks as dependencies of their spec

Forgejo has no sub-issues, so there a spec depends on each of its tasks. Unlike a `Parent: #<spec>` line in the task's body, a dependency can be listed from both sides with `fj`, and Forgejo itself refuses to close a spec while a task is open. The cost: a task's parent and the tasks waiting for it share one list, told apart only by their `kind:` label, and the repo must have issue dependencies enabled.
