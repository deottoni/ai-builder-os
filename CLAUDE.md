# AI Builder OS — Router

This repo holds three frameworks. Each one has its own `CLAUDE.md` with a guided setup — your job at the root is only to send the user to the right one.

Ask: **"What are you working on — knowing whether your AI works, writing or improving prompts, or deciding what your AI sees and remembers?"**

| Answer | Framework | Then |
|---|---|---|
| Testing, scoring, quality, "is it working?" | `evals/` | Read `evals/CLAUDE.md` and follow it |
| Writing, auditing, versioning prompts or skills | `prompts/` | Read `prompts/CLAUDE.md` and follow it |
| Instruction files, memory, session sprawl, client/customer isolation | `context/` | Read `context/CLAUDE.md` and follow it |
| Not sure | Start with `context/` if they have no instruction files yet, `evals/` if they've already shipped something | |

If they want ready-made agents, product specs, or a first-time Claude setup, point them to the related repos listed in `README.md` — those aren't in this repo.

Suggest opening Claude Code directly in the chosen framework folder next time; the folder's `CLAUDE.md` then loads automatically.
