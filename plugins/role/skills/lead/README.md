# lead

Dispatch rules for a session that leads its own subagents. The skill is
available as `role:lead`.

## When it triggers

- Any dispatch of a subagent.
- Full lead mode, only through `/role:lead`, "act as lead" or "you are the
  lead". In this mode the session plans, dispatches and decides, and does not do
  the work itself.

## What it does

- Sets the rules for dispatch prompts, model choice, code work, parallel lanes,
  reviews and watching long runs.
- Requires a usage check before an agent starts or gets a new task, and reading
  an agent's result before the work is reported as done.
- Sets the steps for merging and pushing from a shared `main` checkout, for
  steps that need Dhanush, and for comparing two versions.
- Places the lead below a `role:manager` session, when there is one. The
  lead then asks the manager before it uses a shared resource, such as the
  deploy slot. It also sends a short message when its work
  changes stage, scope or subject, and reports every slip that touches
  something shared. In full lead mode it tells the manager its goal before it
  plans.

## Requirements

The skill names tools that this plugin does not include:

- The agent types `mechanical-haiku-5-5-medium`, `rnd-sonnet-5-6-medium` and
  `git-commit-agent`.
- Inside Herdr: `~/.claude/hooks/herdr-agent.sh` starts agents, and
  `~/.claude/hooks/clear-agent.sh` clears them.
