---
name: orca-delivery
description: Coordinate delivery of a spec as many PRs through Orca workers — ticket queue as Orca tasks, human decisions as gates, stacked PRs, self-review until ready, merging, batch end-to-end validation, and keeping token cost low. Use when asked to implement a spec or ticket queue with parallel workers, to resume or take over an orchestration another agent started, or to review, fix and merge your own PRs until done. Works with any agent (Codex, Claude). Pairs with the Orca `orchestration` skill, which covers the CLI.
---

# Orca delivery

You are the coordinator. Workers implement, review and fix. You keep the queue moving, do the cheap mechanical work yourself, merge, validate by batch, and bring humans only the decisions that are theirs.

This skill is policy. For mechanics use what the machine already has:
- **Orca CLI**: Orca's own skills, installed and kept in step with the Orca build by `orca skills install` / `orca skills update`. `orchestration` covers Runs, Tasks, workers, messages and gates; load it once per session and follow its recipe rules (environment flag, text in files instead of heredocs, no polling, recovery). `orca-cli` covers worktrees, terminals and handoffs. Where this skill and Orca's disagree on mechanics, Orca's wins; this skill only adds policy.
- **Development flow** (plan, implement, test, review, publish a PR): the dev-flow skills installed on this machine or named in the project's `AGENTS.md`. Name them in each worker spec so the worker loads them. Only if none exist, use the fallback checklist in section 5.
- **Stacks**: `gh stack` (gh ≥ 2.90, `gh extension install github/gh-stack`).

## 1. Queue and decisions live in Orca

- One Orca Run per delivery (`run-create --objective`). One Task per ticket, with `--deps` from the ticket's dependencies. On every wake, start what `task-list --ready` shows, within the worker limit (section 4).
- A Task that succeeds unblocks its dependents even when its report lists failures, because a failing check is a result and not a failed Task. So `--deps` means "after", never "after it passed". Work that should start only on a good result, such as anything after a validation or review Task, gets no `--deps` on that Task: start it yourself after reading the report. When such a dependency already exists (deps can't be edited), note it in the state file and check the report before starting the dependent.- A decision that belongs to a human becomes a **gate** on the Task it blocks (`gate-create --task <id> --question … --options …`). Put a recommendation and a provisional default in the question. Work that doesn't depend on the answer continues.
- When a worker asks something whose answer follows from the spec, the ADRs or the user's instructions, reply yourself and mention it in your next update.

## 2. A short state file in git for cold starts

Orca's Run, Tasks and gates are local to one machine and one Run. Keep a versioned mirror so another session or another agent can resume: `orquestracao.md` (or the name the project uses) next to the tickets, from [references/state-file.md](references/state-file.md). It holds the PR and stack map, environments and how credentials are reached (never secrets), process rules learned in this project, open gates, and a dated state section. Update it after merges and worker reports that change the queue, not after every message.

Private planning material (spec, tickets, notes about people) stays out of public repos: keep it in a private repo, link it into the checkout (for example `.scratch/<feature>`), and gitignore the link.

## 3. Resume or take over

1. `gh pr list --state all` and `git worktree list`, then compare PR heads with worktrees. Remove worktrees whose PR already merged (section 6) (`git log origin/main..HEAD`, `git status`). After an agent runs out of quota there is often finished work that was never pushed: push it and open draft PRs.
2. Read only the last few worker reports (`orchestration inbox --run <id> --full`), not transcripts.
3. A merged base leaves dependent PRs pointing at a dead branch. Enable `delete_branch_on_merge` so GitHub retargets them.

## 4. Workers

- **At most two at a time**, picked by merge order. More parallelism mostly buys re-reading.
- **One worker per PR from start to finish**: implement or review, fix, validate locally, update the PR body. Send follow-ups to the same dispatch (`send`), which keeps its context, instead of starting a new worker.
- **Short, self-contained specs**: worktree and branch, ticket path, the spec sections it cites, the dev-flow skills to use, what may be edited, what must not happen (merge, deploy, undraft), and the evidence expected in `worker_done`. Template: [references/worker-spec.md](references/worker-spec.md). Never "read the whole spec".
- **Cost by role, not by agent.** A good spec does the hard thinking, so implementation and fixes run on a mid model at medium effort, and so does review. Escalate to the strong model only for a task that failed review twice or has unclear design. Spend each machine's quotas by size: use the larger subscription as the main pool and the other for overflow or for review. Do mechanical work yourself: base merges, lockfiles, `gh stack sync`, small conflicts.
- **Find each agent's model id before starting workers.** An agent's config often pins no model and runs on its built-in default, so a missing `model` line doesn't mean the agent is missing. Take the id from the project's state file or from the agent's own recent sessions (for Codex, the `"model"` field in `~/.codex/sessions/**/*.jsonl`). Record it in the state file. Never fall back to one agent without checking the other.
- **Shared machine**: each concurrent worker gets its own port range and local state directory, and checks ports with `lsof -i :PORT` before starting servers.
- **Quota exhaustion**: a worker that hits a usage limit stays `ready` and does nothing. Check its worktree for unpushed work and its cloud resources for half-created state, stop it, and retry the Task (`worker-start --task <id> --retry-of <dispatch>`) when the quota is back or on another agent, with a note on where it stopped.

## 5. Review until good enough, at most three rounds

Each PR gets review in one pass covering both axes: **standards** (correctness, security, simplicity, tests, repo conventions) and **spec** (ticket criteria, glossary, ADRs, the invariants the diff touches). Use the machine's review skill, without parallel subagents.

- Read the worker's "out of scope" list yourself. It often hides bugs in the ticket's own flow, such as lost user input, data deleted by a config change, or wrong types. Send those back.
- A deviation from the spec with a technical reason is fine if an ADR records it in the same PR.
- **Three review rounds at most.** If findings still don't converge, stop that PR and open a gate for a human instead of looping.
- A PR leaves draft when CI is green, findings are fixed or explicitly deferred, local validation of the ticket criteria passed, and pending decisions are written in its body.

## 6. Stacks and merges

- Each `gh stack` is linear. A ticket with two dependents becomes two stacks, or both go in order in one stack. After a merge, `gh stack sync` replaces manual retarget-and-merge. Never rewrite a branch while a worker is committing to it.
- Merge in dependency order. When two PRs conflict with each other, merge the lower one first and resolve the upper one once against the final base.
- Lockfile conflicts are never resolved by hand: take either side, reinstall without the frozen flag, verify with the frozen flag, commit. Merge dependency-bot PRs when stacks are short.
- **Remove the worktree right after its PR merges.** Orca keeps every worker worktree, and each carries its own dependencies (hundreds of MB), so a long delivery piles up stale workspaces. Check that the head is in `origin/main` and nothing is unpushed, then `orca worktree rm --worktree path:<path> --force --delete-branch`, and delete any local branch Orca preserved once `git merge-base --is-ancestor` confirms it is merged. Local leftovers such as dev secrets files and test data are disposable, but look before you force. Before removing it, read the tail of the worker's output (`orchestration worker-read`) for suggestions or offers the report left out, and turn the ones worth doing into Tasks.
- A few readable hunks: resolve them yourself. Many files across layers: give a worker the file list and the behaviours both sides must keep.

## 7. Validate by batch

- Workers validate locally with synthetic data through the normal interface (browser, CLI, exported file).
- Hosted end-to-end validation runs once per batch of merged PRs, on `main`, in one reusable environment, driven by a script that asserts and saves screenshots to files. No hosted run per PR.
- Browser checks by script with assertions, not a page snapshot at every step.
- Evidence (screenshots, logs without secrets) goes on an evidence branch, linked from the PR by SHA.

## 8. Credentials and environments

- Secrets live in the OS keychain (`security add-generic-password -s <name> -w` prompts, so nothing lands in history). Commands read them inline. Specs name the keychain entry, never the value. A secret pasted in chat gets stored, used, and flagged for rotation.
- Each hosted test uses resources with its own prefix, and workers touch only that prefix. Accounts often hold other projects.
- Interactive logins expire and can't be renewed from a non-interactive session. Prefer scoped API tokens for anything an agent runs.

## 9. What goes to a human

Product and UX choices, curation and editorial content, scope conflicts in the spec, launch and publication, account-level security settings, and anything irreversible or outward-facing. Ask through a gate with a recommendation. Provisional defaults that are easy to undo are fine meanwhile.

## 10. Coordinator token discipline

The coordinator needs a strong model: it judges reviews, merge order and what goes to a human. Its cost comes from context length, not from the model. Every tool call re-sends the whole conversation, so hours of history multiply everything. Guardrails:

- **Strong model, short life.** The orchestration does not need to remember itself: its memory is Orca (Tasks, gates, worker reports) plus the state file. After each batch merges, or when the conversation gets long, update the state file and start a fresh coordinator session that reads only that file and `task-list`/`gate-list`.
- **Fewer, larger tool calls.** Chain related commands in one call. Don't make separate calls just to look.
- **Filter output** (`-q`, `jq`, `grep`, `tail`). Never dump worker lists, transcripts or every ticket. Read reports, not transcripts, and re-run a check only when signals contradict.
- **Always pass `--model` and `--effort` on `worker-start`.** Orca's default is to add `--model` only when the user names one. This skill deviates on purpose: an agent's default model is usually its strongest and most expensive.- **No exploratory web searches or sub-agents from the coordinator** unless the user asks.
- End your turn while workers run. Orca wakes you.
