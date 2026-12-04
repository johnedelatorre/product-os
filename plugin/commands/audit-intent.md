---
description: "Audit code against documented intent: find gaps between what docs promise and what code enforces."
argument-hint: "--scope <path> --docs <path>"
---
# /jdlt-product-os:audit-intent

> Audit code against documented intent: find gaps between what docs promise and what code enforces.

This command's full instructions are in the `product-os` skill, in `references/commands/audit-intent.md`. This file only points to them.

1. Load the `product-os` skill.
2. Read `references/commands/audit-intent.md` in that skill, from the first line to the last.
3. Run the command as that file says, with the arguments given to this command.

That file names other Product OS files by their path in the Product OS repo (`.claude/...`, `templates/...`, `docs/reference/...`). The skill's "Where the files are" table says where each one is.
