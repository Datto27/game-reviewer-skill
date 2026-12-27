# Project Calibration Profile — <Game Title>

> Optional: save this file in your game repo at `.agents/game-review-profile.md` (or `.claude/game-review-profile.md`). `game-reviewer` loads it automatically in Phase 1 so repeat reviews skip the calibration questions.

---

## 1. Identity & Target Quality Bar

- **Game Title:** `<Title>`
- **Engine & Version:** `<e.g., Godot 4.3 / Unity 6 / Phaser 3 / Pygame / Bevy>`
- **Genre, Perspective & Art Style:** `<e.g., Top-down 2D Pixel Football / 3D First-Person Horror / Turn-Based Deckbuilder>`
- **Target Platform & Resolution:** `<e.g., PC 1080p (720p min) + Gamepad / Keyboard+Mouse>`
- **9/10 Benchmark Comps:** `<1–3 released games representing your craft bar>`

---

## 2. Authoritative Docs & Core Files

- **Overview & Controls:** `README.md`
- **Design / Rules / Story Docs:** `<e.g., docs/DESIGN.md, or N/A>`
- **Core Gameplay / Physics / AI / UI Files:** `<e.g., src/ball.gd, src/ai.gd, src/match_hud.gd>`
- **Outdated Docs to Ignore:** `<e.g., docs/old_notes.md>`

---

## 3. Core Metrics & Game-Specific Craft Rules

List the exact physical, spatial, visual, or balance invariants *this* game must obey:

| Metric / Rule | Exact Target | Review Red Flags |
| :--- | :--- | :--- |
| `<e.g., Pixel grid / scale>` | `<e.g., 320×180 integer-scaled, 16×16 sprites>` | `<e.g., Mixels, blurry scaling, smooth system fonts>` |
| `<e.g., Core movement / transit>` | `<e.g., Box-to-box sprint in ~6 s>` | `<e.g., Feels sluggish or cramped>` |
| `<e.g., Key mechanic / balance>` | `<e.g., Input buffer 150 ms; auto-switch goal-side>` | `<e.g., Dropped kicks or switching behind the ball>` |

---

## 4. Intentional Constraints & WIP Exclusions

- **Intentional Design / Aesthetic Rules:** `<e.g., Streamlined arcade rules (no offside); strict retro palette; wordless UI>`
- **Currently WIP / Out of Scope (Do Not Penalize):** `<e.g., Placeholder SFX; Career mode not built yet; Level 4 greyboxed>`

---

## 5. Run, Test & Visual Capture Recipes

- **Run Command (Muted):** `<e.g., godot --path . --audio-driver Dummy / npm run dev>`
- **Automated Test Command:** `<e.g., godot --headless --script tests/run_all.gd / npm test>`
- **Debug Warp / Quick-Start Shortcut:** `<e.g., --quick-match / F2 level select>`
- **Known Test Blind Spots:** `<e.g., Headless tests do not verify camera feel, pixel clarity, or audio>`
