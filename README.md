# agent-setup

My agent setup, portable between machines.

- [`skills/orca-delivery`](skills/orca-delivery/SKILL.md): how I coordinate delivery of a spec as many PRs with Orca workers. It covers stacked PRs, self-review, batch validation, decisions for humans and token cost. Install it with `npx skills add lumamontes/agent-setup -g`.
- [`SETUP.md`](SETUP.md): a prompt to paste into an agent on a new Mac to reproduce this setup.
- [`skills.txt`](skills.txt) and [`claude-plugins.txt`](claude-plugins.txt): the third-party skills and Claude plugins I use, generated from my reference machine.

Each project keeps its own state (queue, environments, pending decisions) in its repo. The skill explains how.
