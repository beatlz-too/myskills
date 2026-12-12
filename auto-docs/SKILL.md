---
name: auto-docs
description: >
  Sets up and maintains self-documenting project docs: `docs/<type>/` folders (`biz`, `product`,
  `style`, `spec`, `flow`), a `directory.json` index in each, files named `<topic>.<type>.md`, and
  the matching rules block in `AGENTS.md`, with each type owned by a role (Lead, Designer,
  Engineer). Use when the user asks to add docs, auto-docs or a docs structure to a project, when
  writing or reorganising a project's docs in a repo that already has `docs/directory.json`, or
  when `project-init` runs.
---

# auto-docs

Ported from Designeer's self-documenting projects. The scaffold is in this folder: `docs/` (the
indexes) and `agents-block.md` (the rules). Agents read indexes, not every file: that is the point.

## Scaffold (writes only what is missing, never overwrites a doc)

1. **Indexes.** Copy every file under this skill's `docs/` into the project's `docs/`, skipping any
   that already exist:

   ```bash
   src="<this skill's folder>"
   mkdir -p docs && cp -Rn "$src/docs/." docs/
   ```

2. **Rules.** Put `agents-block.md` into the project's `AGENTS.md`:
   - it has `<!-- auto-docs -->` … `<!-- /auto-docs -->` → replace that block;
   - it exists without the block → append the block after a blank line;
   - there is no `AGENTS.md` → create it as `# Agents`, a blank line, then the block.

   If `CLAUDE.md` exists and does not point at `AGENTS.md`, add one line: ``Project docs: see
   `AGENTS.md` → Project docs.``
3. **Existing code.** If the project already holds code, offer (one line) to write the first docs:
   a `product/overview.product.md` from the README, the main `spec` docs (stack, features, API) and
   a `flow` doc per main path. Do it only if the user says yes.

Report the paths written, in one line.

## Writing docs

Follow the block in `AGENTS.md` — it is the standard. In short:

| Rule | Detail |
|---|---|
| Place | `docs/<type>/<topic>.<type>.md`, kebab-case topic |
| Index | Every new, renamed or deleted doc updates `docs/<type>/directory.json` in the same change: `{ "file", "title", "description" }`, one short line |
| Ownership | Write a type only as its owner role; contributors add, never rewrite |
| Flow | Mermaid `sequenceDiagram` or `flowchart`, high level; each node names file (with path) and function or class |
| Depth | Lowest-level detail goes in a comment above the function, never in a doc |
| Style | Short. Tables over paragraphs. Link biz rules from product docs |

A doc shape that works: `# <Topic>` · one line saying what it is · a table or diagram · links to
related docs.

To change what every project gets, edit `docs/` and `agents-block.md` here.
