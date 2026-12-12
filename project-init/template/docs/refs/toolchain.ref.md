# Toolchain — Reference

> **Design reference.** What __PROJECT__ is built and checked with: who installs, who runs, where
> configuration comes from, and the gates every change passes. There is no `.flow.md`: each command
> is one tool invoked once, with nothing to sequence.

---

## Overview

<!-- FILL: one paragraph on the tools and their one job each, then a table
`| Concern | Tool | Where it is set |` covering installing dependencies, running, type/compile
checking, testing, linting, formatting, the 150-line limit (`scripts/…`), and the environment. -->

---

## Files

<!-- FILL: a table `| File | Owns |`: the manifest, the lockfile (committed), the tool config(s),
the 150-line script, the config module (the only reader of the environment), `.env.example`. -->

---

## Commands

<!-- FILL: a table `| Command | Runs | Fails when |` for install, check, test, lint, fmt,
serve/dev, then one line on formatting style and any lint rule that commonly bites. -->

---

## Tests

Tests are written and run **only when the user asks** (`AGENTS.md`, Tests). When they are:
<!-- FILL: where a test lives relative to its subject, the built-in runner and assertion style, and
how network dependencies are faked (every service takes its HTTP client as an argument). -->

---

## Environment

`.env` may hold live keys and is gitignored; `.env.example` lists the names.
<!-- FILL: how the environment is loaded in this stack (runtime flag, framework, or loader). -->

A missing key switches off what needs it rather than stopping the project.

---

## Key rules / Invariants

1. **One manifest.** Dependencies change through the package manager and nowhere else.
2. **No source file over 150 lines.** `lint` is the gate, not review.
3. **Only the config module reads the environment.** Everything else takes values as arguments,
   which is what lets tests run with no `.env` at all.
4. **No extra build step.** Anything beyond what the stack requires is a decision for the user, not
   a default.
