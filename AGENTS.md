# AGENTS.md — Space Trader

> **Keep token use to a minimum.** Read only what the task needs (search before opening big files), keep outputs short, no recaps or narration. Never trade away correctness, safety or required checks to save tokens.

Public repo, GPL-2.0. Unofficial browser adaptation of Pieter Spronck's Palm OS Space Trader; the long-term goal is an iPhone game. `main` deploys `docs/` to GitHub Pages: https://seanericknight.github.io/SpaceTrader/. Shared by Claude, ChatGPT/Codex and other assistants Sean authorizes. Name: "Space Trader" / `SeanEricKnight/SpaceTrader` (no other name).

## Start
1. [STATE.md](STATE.md) (current version, open items, questions for Sean, who has what), then `git log --oneline -10`. Claim the work in STATE.md "Who has what" before editing.
2. As needed: [README.md](README.md), [GAMEPLAY.md](GAMEPLAY.md), [BACKLOG.md](BACKLOG.md), [CHANGELOG.md](CHANGELOG.md) (top = newest), [DECISIONS.md](DECISIONS.md).
3. Design work: Sean's game-design rules live in the private `SeanEricKnight/shared-mind` repo (route in its AGENTS.md). Record each design decision in DECISIONS.md.

## Sean's rules
- **The game must explain itself;** Sean should never have to ask how something works.
- Decide rather than ask on small things; batch small fixes into one release; short replies.

## Release routine (every change)
1. `git pull --rebase` before editing and before pushing (two sessions have collided here). Take the next version after the CHANGELOG top and commit it before building.
2. Edit `SpaceTrader-browser.html` (root), then `npm run sync` (copies to `docs/`).
3. Update GAMEPLAY.md, CHANGELOG.md, and the README/BACKLOG version lines; bump `package.json` and the in-game `GAME_VERSION`.
4. `npm run simulate`, then `npm test` (`scripts/run-checks.cjs`). Canvas-dependent checks need Chrome/Playwright; say which checks you skipped.
5. Regenerate `SHA256SUMS.txt` (same file list, `sha256sum`). Repeat steps 4–5 after every rebase.
6. Update STATE.md, commit signed as yourself (`[Claude]`, `[ChatGPT]`, `[Gemini]`, `[Sean]`; dated `YYYY-MM-DD [Name]` in STATE/CHANGELOG lines), push to `main`. Tell Sean to pull and reload.

## Boundaries
- Public repo: no personal details and nothing from Sean's private repos beyond file pointers.
- Keep the original source and licence files (`Original-*`, `LICENSE`, `NOTICE.md`, `licenses/`) intact.
- The SwiftUI project is parked; browser and SwiftUI are not in feature parity.
