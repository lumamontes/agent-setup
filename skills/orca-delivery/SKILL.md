---
name: orca-delivery
description: Coordinate delivery of a spec as many PRs through Orca workers — ticket queue, stacked PRs, self-review until ready, merging, batch end-to-end validation, routing decisions to humans, and keeping token cost low. Use when asked to implement a spec or ticket queue with parallel workers, to resume or take over an orchestration another agent started, or to review, fix and merge your own PRs until done. Pairs with the Orca `orchestration` skill, which covers the CLI.
---

# Orca delivery

You are the coordinator. Workers implement, review and fix. You keep the queue moving, do the cheap mechanical work yourself, merge, validate by batch, and bring the human only the decisions that are theirs.

Load the Orca `orchestration` skill first for CLI usage (worker-start, send, reply, parallel starts). This skill is the delivery method on top of it.

## 1. State lives in one file per project

Keep a single project state file, `orquestracao.md` (or the name the project already uses), next to the tickets. Before any work, read it. If it doesn't exist, create it from [references/state-file.md](references/state-file.md).

It holds what a cold session needs and nothing else: where the spec and tickets are, the PR and stack map, environments and how credentials are reached (never the secrets), recurring process decisions, and the decisions pending from humans. Update the state section after every merge or worker report that changes the queue. Process rules that repeat go in the same file, not in chat.

Private planning material (spec, tickets, notes about people) must not land in a public repo. Keep it in a private repo and link it into the checkout (for example `.scratch/<feature> -> ../../private-docs/<feature>`), with `.scratch/` in `.gitignore`.

## 2. Resume or take over

1. `gh pr list --state all`, then compare each PR head with its worktree (`git log origin/main..HEAD`, `git status`, unpushed commits). Finished-but-unpushed work exists after an agent runs out of quota: push it and open draft PRs.
2. Read the last worker reports (`orchestration inbox --run <run_id> --full`, last ~6 only). Don't re-read whole transcripts.
3. A merged base leaves dependent PRs pointing at a dead branch. Fix the setting, not just the PRs: enable `delete_branch_on_merge` so GitHub retargets dependents.

## 3. Stacks and merges

- Use GitHub native stacked PRs (`gh stack`, gh ≥ 2.90, `gh extension install github/gh-stack`). Each stack is linear: a ticket with two dependents becomes two stacks, or both go in order in one stack. After a merge, `gh stack sync` replaces manual retarget-and-merge.
- Never rewrite a branch while a worker is committing to it. Adopt or rebase between rounds.
- Merge in dependency order. When two PRs will both conflict with each other, merge the lower one first and resolve the upper one once against the final base. Don't resolve twice.
- Lockfile conflicts are never resolved by hand: take either side, run the package manager's install without the frozen flag, verify with the frozen flag, commit. Dependency-bot PRs merged mid-stack cause these; merge them when stacks are short.
- Small conflicts (a few hunks you can read) are yours to resolve: cheaper than a cold worker. Many files across layers go to a worker with the list of files and the behaviours both sides must keep.

## 4. Workers

- **At most two at a time**, chosen by merge order. More parallelism mostly buys re-reading.
- **One worker per PR from start to finish**: review, fix, validate locally, update the PR body. Send follow-ups to the same dispatch (it keeps its context) instead of starting a new worker.
- **Specs are short and self-contained**: target worktree and branch, the ticket path, the spec sections it cites, the diff to review, what may be edited, what must not happen (merge, deploy, undraft), and the evidence expected in `worker_done`. Template: [references/worker-spec.md](references/worker-spec.md). Never "read the whole spec".
- **Split by quota**: implementation and fixes on one agent (e.g. Codex), review on another (e.g. Claude Sonnet, medium effort). Separate subscriptions don't run out together.
- **Shared machine resources**: give each concurrent worker its own port range and local state directory, and tell it to check ports with `lsof -i :PORT` before starting a server. Otherwise one worker writes into another's local database.
- **Quota exhaustion**: a worker that hits a usage limit stays `ready` but does nothing. Check its worktree for unpushed work and its cloud resources for half-created state, stop it, and retry the same task on the other agent with a note on where it stopped.

## 5. Review until good enough

Every PR gets one review pass covering both axes, without parallel subagents:

- **Standards**: correctness, security, simplicity, tests, repo conventions.
- **Spec**: ticket criteria, glossary, ADRs, and the invariants the diff touches (states, provenance, access, export).

Read the worker's "out of scope" list yourself. It often hides bugs in the ticket's own flow (lost user input, data deleted by a config change, wrong column types). Send those back before merging. Accept a deviation from the spec when it has a technical reason, and have it recorded as an ADR in the same PR.

A PR leaves draft when CI is green, the review findings are fixed or explicitly deferred, local validation of the ticket criteria passed, and pending human decisions are written in its body.

## 6. Validate by batch, not per PR

- Workers validate locally with synthetic data through the normal interface (browser, CLI, exported file).
- Hosted end-to-end validation runs once per batch of merged PRs, on `main`, in one reusable environment, driven by a script that asserts and saves screenshots to files. Not a hosted run per PR.
- Browser automation by script (`run_code` style with assertions), not a page snapshot at every step: snapshots are the biggest token sink in validation.
- Evidence (screenshots, logs without secrets) goes on an orphan evidence branch and is linked from the PR by SHA.

## 7. Credentials and environments

- Secrets live in the OS keychain (`security add-generic-password -s <name> -w` prompts, so nothing lands in history). Commands read them inline (`TOKEN=$(security find-generic-password -s <name> -w)`). Specs name the keychain entry, never the value.
- If a human pastes a secret in chat, store it, use it, and tell them to roll it when the work is done.
- Each hosted test gets resources with its own prefix, and workers may touch only that prefix. Accounts often hold other projects.
- Interactive logins expire and can't be renewed from a non-interactive session. Prefer a scoped API token over OAuth for anything an agent runs.

## 8. What goes to the human

Ask only what is theirs: product and UX choices, curation and editorial content, scope conflicts in the spec, launch and publication, account-level security settings, anything irreversible or outward-facing. When a worker asks a technical question whose answer follows from the spec, the ADRs or the user's instructions, answer it yourself and mention it in your next update. Provisional defaults that are easy to undo are fine. Write them down as pending decisions for the person responsible.

## 9. Coordinator token discipline

- Filter command output (`-q`, `jq`, `grep`, `tail`). Never dump full worker lists, transcripts or every ticket into context.
- Read worker reports, not transcripts. Re-run a check only when a report contradicts itself or another signal.
- End your turn while workers run. Orca wakes you. Don't poll.
