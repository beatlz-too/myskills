# Claude Code — __PROJECT__

Canonical rules for this repository live in **`AGENTS.md`**. Read it and follow it.

This file holds no independent rules. Anything that contradicts `AGENTS.md` is a bug in this file.

Load-bearing enough to restate:

- **Find the docs first.** Start at `docs/directory.json`, then `docs/<type>/directory.json`; open
  only the docs they point to. Docs follow the Project docs block in `AGENTS.md` (`auto-docs`):
  `docs/<type>/<topic>.<type>.md`, types `biz`, `product`, `style`, `spec`, `flow`.
- **The layered architecture is a hard rule.** Invoke a skill before writing any source file —
  `architecture`, or the layer's own: `endpoint`, `handler`, `service`, `db-service`, `util`,
  `constant`, `type`. Endpoints call handlers, never services; handlers never touch storage.
- **No source file over 150 lines.** Composition over inheritance. Single responsibility.
- **Stack:** <!-- FILL: one line naming package manager, runtime, language, framework, and the
  check / lint / test commands. -->
- **No tests unless asked.** Do not write or run tests unless the user specifically asks. This
  overrides the skills' "has a test beside it" lines.
- **Git follows the global `git` skill.** Never commit on `main`; emoji commit format.
