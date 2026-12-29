# manager

Engineering manager for several `lead-*` Claude sessions that work in one repo.
The skill is available as `role:manager`.

## When it triggers

`/role:manager`, "engineering manager" or "manage the leads".

## What it does

- Asks each lead what it owns, and tells leads where their work overlaps.
- Lets the work that is done and reviewed first merge first. It sets a merge
  order only when one change depends on another.
- Hands out one deploy slot at a time. Deploys come only from `main`.
- Keeps a status panel current for the user.
- Stays out of technical detail. The leads own their plans and designs.

The leads follow `role:lead`, which tells them when to ask the manager.

## Requirements

The status panel needs Herdr and its `atc` mod (Agent Traffic Control), which
this plugin does not include. Without Herdr, the skill skips the panel and still keeps the status
file. [status-format.md](status-format.md) describes that file.
