# BASH_REVIEW.md

Extra review gates for Bash scripts. This file is a checklist on top of the
Bash skill that the loop resolves. It does not restate that skill. On a
conflict, the skill wins.

## Scope

- In scope: `.sh` and `.bash` files in the diff.
- Out of scope: design (`CODE_ARCHITECTURE_REVIEW.md`), content that cannot be
  wrong (`TAUTOLOGY_REVIEW.md`) and comment voice (the `unslop` step).

## Gates

- Confirm the script passes `shellcheck` and `shfmt` as the Bash skill
  requires. Report a missing run under "Not verified" with the command.
- Check the script starts with `set -euo pipefail`, or that the file says why
  it does not.
- Check every variable expansion is quoted, unless the unquoted form is
  deliberate and commented.
- Check each `cd`, `rm` and `mv` fails loudly when its path is empty or
  missing.
- Check JSON and YAML are parsed with `jq` or `yq`, not `grep`, `sed` or
  `awk`.
