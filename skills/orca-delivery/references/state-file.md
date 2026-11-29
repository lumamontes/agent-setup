# Project state file template

Create it next to the tickets (for example `.scratch/<feature>/orquestracao.md`). Keep it short: a cold session reads it first.

```markdown
# Orchestration: <project>

## Resume

1. Compare open and merged PRs with the worktrees. Read the last reports of Orca Run `<run_id>` if it is still active.
2. Tickets in `<path>/issues/` and the dependency table below are the queue.

## Map

| Ticket | PR | Stack / base | State |
|---|---|---|---|

## Environments

- Runtime: <version and how to select it>.
- Cloud: account <name/id>; token in keychain entry `<name>`; one resource prefix per test (`<project>-batchN-*`); resources of other projects in the same account: <list or "none">.
- Local: port ranges per worker.

## Process decisions

- <Rules learned in this project that repeat, one line each, with the reason when it is not obvious.>

## Pending human decisions

- <Decision> — owner: <person>. Provisional default: <what is used meanwhile>.

## State on <date>

- <What merged, what is in review, what is blocked and why.>
```
