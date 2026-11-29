# Set up a new Mac

Paste the prompt below into Claude Code or Codex on the new machine. It inventories first, shows the plan, and asks before deleting anything.

---

Set up my agent tooling on this Mac to match my reference setup in https://github.com/lumamontes/agent-setup. Work in this order and stop to show me the plan after step 2.

1. **Inventory.** List what exists in `~/.agents/skills`, `~/.claude/skills`, `~/.codex/skills`, the Claude Code plugins (`claude plugin list`) and marketplaces, and the skills lock (`~/.agents/.skill-lock.json`). Note duplicates (same skill in several folders), broken symlinks, and skills not in my lists.
2. **Plan.** Compare with `skills.txt` and `claude-plugins.txt` from the repo. Target layout:
   - every third-party skill installed once, globally, in `~/.agents/skills` with `npx skills add <source> -g -y --skill <name>`;
   - Codex and most agents read `~/.agents/skills` directly; `~/.claude/skills/<name>` is a symlink into it (the `skills` CLI creates it). A `~/.codex/skills` copy of the same skill is a duplicate. Ignore install errors for agents I don't use (e.g. PromptScript);
   - Claude plugins from `claude-plugins.txt` via `claude plugin marketplace add` and `claude plugin install`;
   - my own skills from this repo: `npx skills add lumamontes/agent-setup -g -y`.
   Show me what you will install, link, and remove. Removing means duplicates and broken links only, and only after I confirm. Skills that this machine has and my lists don't stay unless I say otherwise; this may be a work machine with its own skills.
3. **Apply** what I approved. Use the Node version the repo's tooling needs if `npx` fails.
4. **Tools for orchestration.** Check: `gh` ≥ 2.90 (`brew upgrade gh`) and `gh extension install github/gh-stack`; Orca CLI on PATH (`orca skills get orchestration` works); `nvm` available. Report what's missing instead of installing system-wide things without asking.
5. **Identity check, no changes.** Show `git config --global user.email` and `gh auth status`. If this is a work machine, remind me to set a per-repository email before committing to personal or public repos (`git -C <repo> config user.email <personal>`), and to use `gh auth switch` for personal repos.
6. **Verify.** In a fresh session the skills list shows `orca-delivery` and the third-party skills, with no duplicates. Report the result per step.

Don't copy secrets, tokens or project files from anywhere. Credentials are created per machine and kept in the keychain.
