---
name: project-init
description: >
  Scaffolds the current (empty) directory as a new project on any runtime and stack, with the
  author's conventions: AGENTS.md/CLAUDE.md rules, auto-docs (`docs/<type>/`), a 150-line gate and,
  for backends, the layered architecture with one skill per layer. The stack's own scaffolder makes
  the code; this skill adds the conventions on top. Use only when the user runs /project-init or
  explicitly asks to initialise a project this way. For bun + Deno, /deno-init is the faster path.
argument-hint: "[stack, e.g. 'go api', 'python fastapi', 'nuxt'] [-- project description]"
disable-model-invocation: true
---

# project-init

Stack-agnostic sibling of `deno-init`. The stack-neutral files are in `template/` next to this file;
the stack-specific parts are written by you, following the steps below. Placeholders in the
template: `__PROJECT__`, `__PACKAGE__`, `__DESCRIPTION__`, plus the `<!-- FILL: … -->` blocks in
`AGENTS.md`, `CLAUDE.md` and `docs/spec/toolchain.spec.md`, which you write for the chosen stack.

## 1. Check the directory

Run `ls -A`. If it already holds a project (a manifest, `src/`, `AGENTS.md`, `CLAUDE.md`, `docs/`,
`.agents/`), stop and ask before going on. Overwrite only when the user says so.

## 2. Settle the stack

From the arguments, or by asking (one `AskUserQuestion`, only for what is missing):

| Decide | Default when the user has no preference |
|--------|------------------------------------------|
| Language + runtime | none — must come from the user |
| Package manager / build tool | the ecosystem's standard (`uv` for Python, `go mod`, `cargo`, `bun` for JS/TS) |
| Framework | none — plain runtime, standard library HTTP if it serves |
| Kind | `backend` if there is no UI, `frontend` or `fullstack` otherwise |
| Layered architecture | on for `backend`; for `fullstack`, on for the server part only; off for `frontend` |
| Description | `TODO: describe in one paragraph what this project is and does.` |

Check the toolchain is installed (`command -v …`). If it is missing, tell the user how to install
it and stop — do not install global toolchains yourself.

## 3. Scaffold the code with the stack's own tool

Use the official non-interactive scaffolder when one exists (`uv init`, `go mod init`,
`cargo init`, `bun init -y`, `npm create … -- --yes`, `npx nuxi init`…), in the current directory.
No scaffolder → write the minimum: manifest, entry point, config module. Add no dependency beyond
what the framework needs; any other dependency is a question for the user.

## 4. Copy the conventions

```bash
src="<this skill's folder>/template"
cp -r "$src"/. .
```

`cp -r` of the directory keeps the dotfiles; never copy with a `*` glob. If the layered
architecture is **off**, delete `.agents/skills/architecture`, `docs/spec/code-architecture.spec.md`
and its entry in `docs/spec/directory.json`, and the "Layered architecture" sections of
`AGENTS.md` and `CLAUDE.md`.

Then run the global **`auto-docs`** skill's scaffold (`~/.claude/skills/auto-docs`, or `auto-docs/`
beside this skill in `myskills`). It adds the missing `docs/<type>/directory.json` indexes, keeps
the template's `docs/spec/` ones, and appends the Project docs block to `AGENTS.md`. Skip its
"existing code" offer.

## 5. Fill the placeholders

- `__PROJECT__` → directory name; `__PACKAGE__` → that name lowercased, every character outside
  `a-z 0-9 . _ -` replaced by `-`, leading `.`, `_`, `-` stripped (or the language's identifier
  rules, e.g. `_` for Python); `__DESCRIPTION__` → the description.
- Every `<!-- FILL: … -->` block: replace it with the content it asks for, for this stack.
- Afterwards `grep -rn '__[A-Z]*__\|FILL:' --exclude-dir=node_modules --exclude-dir=.git .` prints
  nothing.

## 6. Write the stack-specific pieces

1. **Commands.** One entry point per job — `check` (type/compile check), `lint`, `fmt`, `test`,
   `serve`/`dev` — through the ecosystem's task runner (`package.json` scripts, `Makefile`,
   `justfile`, `pyproject` scripts, `cargo` aliases). Same names everywhere.
2. **The 150-line gate.** A small script in the project's own language, under `scripts/`, that
   fails listing every source file over 150 lines under the source and scripts roots, longest
   first. `lint` runs it after the linter.
3. **Config.** One module reads the environment; nothing else does. `.env.example` lists every
   variable with no value; `.env` is created from it and gitignored.
4. **Layer skills** (layered architecture only). For each layer in `layers.md`, write
   `.agents/skills/<layer>/SKILL.md`: the frontmatter and rules from `layers.md` with
   `__PROJECT__` filled, the location and naming in the language's own conventions, and a short
   **Shape** code block in the chosen language showing the layer's example. Keep each skill's
   checklist. Map the layers onto the framework's own folders when it imposes some (e.g. Nuxt
   `server/api/` is the endpoint layer) and say so in `architecture`.
5. **`.gitignore`**: merge the scaffolder's with `.env` and the build/dep folders, one line each.
6. **Link the skills** so Claude Code sees the same files as other agents:

   ```bash
   mkdir -p .claude/skills
   for skill in .agents/skills/*/; do
     ln -sfn "../../.agents/skills/$(basename "$skill")" ".claude/skills/$(basename "$skill")"
   done
   ```

## 7. Check, then git

Run `fmt`, `check`, `lint` in that order, stopping at the first failure and fixing your own files.
Do not write or run tests. Then `git rev-parse --is-inside-work-tree >/dev/null 2>&1 || git init -q -b main`.
Never commit.

## 8. Report

A few lines: stack chosen, what was created, whether the checks passed (or the exact failure), and
— when no description was given — that the `TODO` paragraph at the top of `AGENTS.md` needs filling.
Do not summarise the generated files.

To change what every new project gets, edit `template/` and `layers.md`, not the steps above.
