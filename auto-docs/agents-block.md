<!-- auto-docs -->
## Project docs

Docs live in `docs/<type>/`, one folder per type. File names: `<topic>.<type>.md`, for example `docs/flow/auth.flow.md`.

| Type | Folder | Owner (writes) | May contribute | Holds |
|---|---|---|---|---|
| `.biz.md` | `docs/biz/` | Lead | - | Business rules of the project. Everyone reads them; only the Lead writes them. |
| `.product.md` | `docs/product/` | Lead | Designer, Engineer | The project at a high level: market, users, scope, product decisions. |
| `.style.md` | `docs/style/` | Designer | - | Design rules and patterns: palette, fonts, grid, animations, UI/UX rules, component libraries. |
| `.spec.md` | `docs/spec/` | Engineer | - | High-level engineering: feature descriptions, stack, architecture, API docs. |
| `.flow.md` | `docs/flow/` | Engineer | - | How data flows through systems and features at runtime and compile time, as Mermaid sequence or flow diagrams. Each node names its file (with path) and function or class. |

Access: everyone reads `biz` and `product`. The Designer reads `style`; the Engineer reads `style`, `spec` and `flow`. The Lead reads the directories, `biz` and `product`, never code.

### How to read
1. Read `docs/directory.json`: the folders.
2. Read `docs/<type>/directory.json`: each doc's title and one-line description.
3. Open only the docs you need. Never read every file to find out what is there.

### How to write
- Write only the types your role owns; add to the ones it may contribute to.
- Every new, renamed or deleted doc updates its folder's `directory.json` in the same change: `{ "file", "title", "description" }`, description in one short line.
- Flow docs use a Mermaid `sequenceDiagram` or `flowchart`. Stay high level: each node names the file (with path) and the function or class. Never describe the lowest level in a doc: that goes in a comment above the function, in its file. A flow node may name the function.
- Keep docs short. Tables over paragraphs.

### Roles
One agent may wear every role; it writes a type only while wearing that type's owner role.

| Role | Does |
|---|---|
| Lead | Talks to the user, owns `biz` and `product`, never reads code. Reads the directories, then hands work to the right role. |
| Designer | Design lead. Owns `style`. |
| Engineer | Builds the app. Owns `spec` and `flow`, writes in-code docs. |
<!-- /auto-docs -->
