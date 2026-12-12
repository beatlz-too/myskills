# __PROJECT__ — Agent Rules

__DESCRIPTION__

**This project is independent.** It shares conventions with other repos by the author, and nothing
else: it imports nothing from them and assumes no checkout of them exists.

---

## Stack

Deliberately small. **Adding a dependency is a decision to raise with the user, not a default.**

<!-- FILL: a table `| Concern | Choice | Notes |` with rows for package manager, runtime, language,
framework (if any), tests (the stack's built-in runner, no extra library; written and run only when
the user asks), and database ("not chosen yet — raise with the user before the first DB service").
Then a code block listing every command (install, check, test, lint, fmt, serve/dev) with a
one-line comment each. -->

Config comes from the environment, read in <!-- FILL: the config module's path --> and nowhere
else. `.env` is gitignored and may hold live credentials — **never commit it, never echo a secret
into logs, chat, or a commit message.** Every variable is listed, without a value, in
`.env.example`.

---

## Find the docs before you do anything (HARD RULE)

**Every prompt starts at `docs/directory.json`**, then the matching `docs/<type>/directory.json`;
open only the docs those indexes point to. **Never open a doc to find out what is in it.** The full
standard — types, owners, file names, flow diagrams — is the **Project docs** block at the end of
this file (the global `auto-docs` skill). Code docs (stack, architecture, APIs) are `.spec.md`;
runtime paths are `.flow.md`.

---

## Layered architecture (HARD RULE)

**`docs/spec/code-architecture.spec.md` and the skills in `.agents/skills/` are binding.** Invoke a
skill before writing any source file: `architecture` when the layer is in question, otherwise the
layer's own — `endpoint`, `handler`, `service`, `db-service`, `util`, `constant`, `type`.

<!-- FILL: the table `| Layer | Location | Job |` with this stack's paths for endpoint, handler,
service, DB service, util, constant/type (see `.agents/skills/architecture/SKILL.md`). -->

The three rules violated most:

- **An endpoint never imports a service** — it calls a handler, even a pass-through one.
- **A handler never touches storage** and never imports the DB services.
- **Only the endpoint layer imports a transport library.**

<!-- FILL: the composition root's path --> is the composition root, the only file that knows the
whole picture.

---

## Principles (HARD RULES)

- **No source file longer than 150 lines.** The `lint` command fails on one. Split by
  responsibility.
- **Composition over inheritance.** No subclassing without a one-sentence justification (usually
  "the framework demands it"). No abstract bases, no template methods, no `super` chains. Do not
  reach for a class where a function and a type would do.
- **Single responsibility.** One module, one reason to change. If its name needs "and", split it.
- **Reusability and composition.** A module never knows who calls it. Take inputs, return outputs:
  keys, HTTP clients, clocks and registries arrive as arguments. Objects (or named arguments) in,
  objects out — `my_service(prop_one=…)` / `myService({ propOne })` returning a result object. One
  public unit per file where the language allows it. Write for the *second* caller.

---

## Tests (HARD RULE)

**Do not write or run tests unless the user specifically asks for them.** This applies across the
whole project, and it overrides every skill and doc that says a file "has a test beside it". With
no such request, add no test file, change no existing test, and do not run the `test` command.
When a change breaks one, say so rather than fixing it unasked. `check` and `lint` are not tests
and still run.

When tests are asked for, they use the stack's built-in runner, sit beside (or mirror) their
subject as the ecosystem expects, and never touch the network.

---

## Git (HARD RULE)

**The global `git` skill is binding.** Read it before any git operation.

- **Never commit on `main`. Never push to `main`.** Check the branch first.
- **Commit messages:** `ActionEmoji Topic(Subtopic) : imperative verb brief description` — e.g.
  `🌟 Services(payments) : charge a reserved order`.
- **Branches:** `feat/`, `fix/`, `hotfix/`, `release/`, `chore/`, `docs/`.
- **Never rewrite published history** unless the user explicitly asks.

---

## Shared agent assets

Canonical skills live in `.agents/skills/`; `.claude/skills/*` are symlinks to them. `CLAUDE.md`
points here and holds no independent rules — the two must never contradict each other.
