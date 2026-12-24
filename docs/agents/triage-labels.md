# Triage Labels

The skills use five canonical triage roles. Each is a Jira label of the same name.

| Role              | Label in Jira     | Meaning                                  |
| ----------------- | ----------------- | ---------------------------------------- |
| `needs-triage`    | `needs-triage`    | Maintainer needs to evaluate this issue  |
| `needs-info`      | `needs-info`      | Waiting on reporter for more information |
| `ready-for-agent` | `ready-for-agent` | Fully specified, ready for an AFK agent  |
| `ready-for-human` | `ready-for-human` | Requires human implementation            |
| `wontfix`         | `wontfix`         | Will not be actioned                     |

The category roles are issue types, not labels: `bug` is `Bug`, `enhancement` is `Task` or `Story`.

Triage labels are separate from Jira status. Changing one doesn't change the other, except that `wontfix` also moves the issue to Done.
