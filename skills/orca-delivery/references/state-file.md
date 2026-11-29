# Project state file template

Create it next to the tickets (for example `.scratch/<feature>/orquestracao.md`). Keep it short: a cold session reads it first.

```markdown
# Orchestration: <project>

## Resume

1. Compare open and merged PRs with the worktrees. If Orca Run `<run_id>` is still active on this machine, its Tasks and gates are the queue (`task-list --ready`, `gate-list`).
2. Otherwise, create a Run and recreate the Tasks with `--deps` from the map below, and the gates from the open-gates list.

## Map

| Ticket | PR | Stack / base | State |
|---|---|---|---|

## Environments

- Runtime: <version and how to select it>.
- Agents: <which agents and models implement and review>.
- Cloud: account <name/id>; token in keychain entry `<name>`; one resource prefix per test (`<project>-batchN-*`); resources of other projects in the same account: <list or "none">.
- Local: port ranges per worker.

## Process decisions

- <Rules learned in this project that repeat, one line each, with the reason when it is not obvious.>

## Open gates (mirror of Orca)

- <Question> — blocks <ticket>; owner: <person>. Provisional default: <what is used meanwhile>.

## State on <date>

- <What merged, what is in review, what is blocked and why.>
```
