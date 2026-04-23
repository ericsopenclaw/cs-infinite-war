# Project Context

**Before any work, read `DESIGN.md`.** It is the single source of truth for
game vision, current implementation, and improvement backlog.

## Key rules

1. **This is an existing game, not a redesign.**
   Current code lives in the single file `index.html` (~12,600 lines). All
   changes are incremental — add/tune/fix within the existing architecture.
   Do NOT propose rewrites or new game concepts.

2. **Respect what exists.**
   8 characters (CHAR_ROSTER), 5 scenes (SCENE_DEFS), Bot AI state machine,
   BOSS system, merit economy, weapon shop, squad mode — all implemented.
   See DESIGN.md §3, §4, §8 for inventory.

3. **Branch and sync.**
   - Develop directly on `main` (single-branch, two-machine workflow).
   - Start every session with `git pull origin main`.
   - End every task with `git add <files>`, `git commit -m "..."`, `git push origin main`.
   - Do not create feature branches unless the user explicitly asks.

4. **Commit messages.**
   Format: `type: short description`
   Types: `feat` / `fix` / `docs` / `refactor` / `balance` / `content`.

5. **Keep DESIGN.md in sync.**
   If a change alters something listed in DESIGN.md (character stats, new
   scene, new system), update DESIGN.md in the same commit.

## Starting a task

When the user requests work, your first actions:
1. Read DESIGN.md fully.
2. If the task references a backlog item (§9), confirm the item ID (e.g. "A3").
3. Before editing code, grep `index.html` for the relevant system to
   understand the existing pattern.
4. Make the change. Commit. Push.
