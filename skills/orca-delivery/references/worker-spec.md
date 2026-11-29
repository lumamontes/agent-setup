# Worker spec template

Copy, fill in, and pass with `--spec-file`. Keep it under a page.

```markdown
# <Verb> PR #<n> (ticket <NN>, <short name>)

Worktree: `<absolute path>`, branch `<branch>`, PR #<n> against `<base>`.
Ticket: `<path to ticket>`. Spec sections: <list>. Also read `AGENTS.md` and the ADRs the ticket names.
Skills: <the dev-flow skills to use for this step, e.g. the machine's implement / review / PR skills>.
Environment: <runtime version and how to put it on PATH>. Checks: <install --frozen, typecheck, test, diff --check>.
Local ports: <range>, own local state directory. Check with `lsof -i :PORT` first.

## Do

1. <Review the diff (`gh pr diff <n>`) in one pass on standards and spec / implement the ticket / resolve the merge with main…>
2. Fix every important finding inside the ticket's scope, with a test. Out-of-scope findings go in the report and the PR body.
3. Validate the ticket criteria locally with synthetic data through the normal interface. Browser checks by script with assertions; screenshots to files, pushed to the evidence branch.
4. Commit in the repo's style and push to the PR branch. Update the PR body: what it delivers, findings and status, local evidence (SHA, commands, results, links), what is pending.

Attention points: <the 3–6 criteria or risks that matter most here>.

## Don't

Merge, change the base, undraft, deploy, or touch other worktrees or cloud resources outside `<prefix>`. Ask (`orchestration ask`) instead of deciding product, UX or curation questions.

## Report (`worker_done`)

Final SHA and CI, findings per axis with status (fixed / out of scope / needs decision), ticket criteria met and not met with evidence, whether it can leave draft, and any improvement you suggested or offered along the way (in the report, not only in the chat).
```
