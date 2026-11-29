# Set up a new Mac

Paste the prompt below into the agent on the new machine (Codex or Claude Code). It inventories first, shows the plan, and asks before deleting anything. The goal is the orchestration setup. The new machine keeps its own development-flow skills.

---

Set up my agent tooling on this Mac to match my reference setup in https://github.com/lumamontes/agent-setup. Work in this order and stop to show me the plan after step 2.

1. **Inventory.** List what exists in `~/.agents/skills`, `~/.codex/skills`, `~/.claude/skills` and the skills lock (`~/.agents/.skill-lock.json`), plus Claude Code plugins (`claude plugin list`) only if Claude Code is installed. Note duplicates (same skill in several folders), broken symlinks, and skills not in my lists.
2. **Plan.** Required: `orca-delivery` from this repo and Orca's own `orchestration` and `orca-cli` skills, installed with `orca skills install --skill orchestration --skill orca-cli` (`--dry-run` first), never copied by hand. Other bundled Orca skills (`orca skills list`) only if they fill a gap, such as `orca-linear` or `orca-jira` when a project uses them. Optional: anything from `skills.txt` and `claude-plugins.txt`, which list my personal machine's set. Propose only what fills a gap, for example no skill for code review or PR writing. Otherwise list what this machine already has for implement / review / PR so I can name them in project `AGENTS.md`. Target layout:
   - every third-party skill installed once, globally, in `~/.agents/skills` with `npx skills add <source> -g -y --skill <name>`;
   - Codex and most agents read `~/.agents/skills` directly; `~/.claude/skills/<name>` is a symlink into it (the `skills` CLI creates it). A `~/.codex/skills` copy of the same skill is a duplicate. Ignore install errors for agents I don't use (e.g. PromptScript);
   - Claude plugins only if Claude Code is used here;
   - the same remote MCP servers in every agent I use, so no agent lacks a tool another one has. Cloudflare in Claude Code: `claude mcp add --transport http --scope user cloudflare https://mcp.cloudflare.com/mcp`, then log in with `/mcp` in an interactive session;
   - my own skills from this repo: `npx skills add lumamontes/agent-setup -g -y`.
   Show me what you will install, link, and remove. Removing means duplicates and broken links only, and only after I confirm. Skills that this machine has and my lists don't stay unless I say otherwise; this may be a work machine with its own skills.
3. **Apply** what I approved. Use the Node version the repo's tooling needs if `npx` fails.
4. **Tools for orchestration.** Check: `gh` ≥ 2.90 (`brew upgrade gh`) and `gh extension install github/gh-stack`; Orca CLI on PATH (`orca skills get orchestration` works); `nvm` available. Report what's missing instead of installing system-wide things without asking.
5. **Identity check, no changes.** Show `git config --global user.email` and `gh auth status`. If this is a work machine, remind me to set a per-repository email before committing to personal or public repos (`git -C <repo> config user.email <personal>`), and to use `gh auth switch` for personal repos.
6. **Verify.** `orca skills update --dry-run` reports no change, and `orca skills installed` lists `orchestration` and `orca-cli`. In a fresh Codex session the skills list shows `orca-delivery`, `orchestration` and `orca-cli`, with no duplicates. After every Orca upgrade, run `orca skills update`. `orca orchestration worker-start --help` lists `codex` as an agent. Report the result per step.

Don't copy secrets, tokens or project files from anywhere. Credentials are created per machine and kept in the keychain.
