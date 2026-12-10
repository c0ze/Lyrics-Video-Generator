# CLAUDE.md

Global rules live in `~/.agents/AGENTS.md`, which every harness loads. This file holds only what
is specific to this repository. `AGENTS.md` is a symlink to it.

## Where knowledge lives

| Layer | File | Contains |
|---|---|---|
| 1. Rules | this file | Hard constraints and commands for this repo, nothing generic. |
| 2. Project | [PROJECT.md](PROJECT.md) | Architecture, constraints, key files, how to run and validate. |
| 3. Wiki | `llm-wiki/index.md` (if present) | Compiled decisions, entities and sources. |

Read the `PROJECT.md` sections the task touches before changing behaviour; it outranks what you
infer from the code. When you learn something that contradicts it, fix it in the same change.
A fact that took real work to establish goes in the wiki (`index.md` first, append to `log.md`).
