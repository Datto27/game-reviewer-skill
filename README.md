# Game Reviewer Skill

A brutally honest, evidence-backed AI game review skill that works for **any game genre, art style, and engine**—from pixel football games and 2D platformers to roguelikes, deckbuilders, RPGs, 3D shooters, and web prototypes.

Instead of dumping every genre into one giant prompt, `game-reviewer` enforces a disciplined 4-phase loop: **inspect the project first → ask the human only the necessary game-specific questions → load a deep specialist guide from `references/categories/` if one matches (or derive tailored criteria dynamically) → audit with hard evidence and skeptical false-positive pruning.**

---

## Core Philosophy (The 5 Laws)

1. **Never rubber-stamp green tests.** Passing automated checks proves the build didn't crash—not that it reads well, feels good, or makes sense.
2. **Blunt and calibrated, never polite.** No score inflation or burying real flaws behind generic praise.
3. **Cut before polishing.** Question whether a weak mechanic, redundant obstacle, or noisy UI panel belongs at all.
4. **Hard evidence only.** Every finding cites exact `file:line`, config/scene data, runtime logs, or directly inspected screenshots.
5. **Read-only during review.** Modifies zero game files and leaves zero temporary files inside your git repo.

---

## How It Works on Any Game

1. **Phase 1 — Silent Project Recon:** Runs `scripts/detect_project.py` (optional) and reads your game's `README.md`, design docs, engine config, and core gameplay/scene/UI files to understand engine, genre, art style, controls, and tests *before* talking.
2. **Phase 2 — Targeted Human Calibration:** Summarizes what it found in 2–4 lines and asks **only the 3–5 questions that code alone can't answer**—your 9/10 reference games, key design-intent tradeoffs for *your* specific game (e.g., arcade vs. sim rules), review scope/mode, intentional constraints or WIP exclusions, and launch/capture commands for Full Mode.
3. **Phase 3 — Tailored Audit:** Loads a matching deep specialist from `references/categories/` if one exists (zero token overhead on unrelated games!) or derives the 4–6 highest-impact craft checks dynamically, then audits code, scenes/data, runtime logs, and (in Full Mode) live gameplay screenshots.
4. **Phase 4 — Skeptical Verification & Report:** Cross-checks every `P0`/`P1` finding, prunes false positives, outputs a calibrated 1–10 report, and optionally saves `.agents/game-review-profile.md` so future reviews skip the questions.

---

## Specialist Categories (`references/categories/`)

Deep domain reviewers live as standalone files loaded **only** when Phase 1 detects a matching project:

| Category | File | Focus |
| :--- | :--- | :--- |
| **Pixel Football (Soccer)** | [`pixel_football.md`](skills/game-reviewer/references/categories/pixel_football.md) | Ball physics & locked Z-shadow, dribble/pass/shot buffering, player switching, anti-beehive team & GK AI, mixel-free pixel craft & kit contrast, camera lead/radar, set pieces & soft-locks. |

*Adding a new category later is drop-in:* create `skills/game-reviewer/references/categories/<category>.md` (with optional extra Phase 2 calibration questions, domain checks, live shot-list, and false-positive pruning) and list it in this table. Games without a dedicated category file still work seamlessly via the dynamic workflow in `rubric.md`.

---

## Installation

Works across **Claude Code**, **OpenAI Codex**, **Antigravity**, **Cursor**, and any agent supporting the open `SKILL.md` standard.

### Option 1 — Cross-Agent Skills CLI (`skills.sh`)
```bash
# Install into the current game project
npx skills add Datto27/game-reviewer-skill- --skill game-reviewer

# Or install globally for all projects
npx skills add Datto27/game-reviewer-skill- --skill game-reviewer -g
```

### Option 2 — Antigravity Plugin (CLI)
```bash
agy plugin install https://github.com/Datto27/game-reviewer-skill-
```

### Option 3 — Manual Copy (Claude Code, Codex, Antigravity)
```bash
git clone https://github.com/Datto27/game-reviewer-skill-.git /tmp/game-reviewer
```
Then copy `/tmp/game-reviewer/skills/game-reviewer` into your agent's skills folder:

| Agent | Project Path | Global Path | Trigger |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `.claude/skills/game-reviewer/` | `~/.claude/skills/game-reviewer/` | Auto or `/game-reviewer` |
| **OpenAI Codex** | `.agents/skills/game-reviewer/` *(or `.codex/skills/`)* | `~/.agents/skills/game-reviewer/` *(or `~/.codex/skills/`)* | Auto or `$game-reviewer` |
| **Antigravity** | `.agents/skills/game-reviewer/` | `~/.gemini/config/skills/game-reviewer/` | Auto or `/game-reviewer` |

---

## How to Use

Ask naturally in any game repository:
- **Quick Critical Audit:** `"Audit this build — what feels wrong?"`, `"Critique our match AI and ball feel"`, `"What other issues do we have?"`
- **Full Deep Review:** `"Run a full deep review with live screenshots and rate my game"`
- **Skip questions anytime:** `"Just review it now using your best judgment"`

### Make Your Game's `README.md` Review-Ready *(Optional)*

Add a short block like this to your game's own `README.md` so `game-reviewer` starts calibrated with minimal or zero questions:

```markdown
## Game Review Context
- **Genre & Style:** Top-down 2D Pixel Football (320×180 integer-scaled)
- **9/10 Benchmark Comps:** Sensible Soccer, Pixel Cup Soccer
- **Design Intent:** Fast 5v5 arcade flow (no offside, snappy set pieces, local 2P)
- **Run / Test Commands:** `godot --path . --audio-driver Dummy` | `godot --headless --script tests/run_all.gd`
- **WIP / Do Not Penalize:** Placeholder crowd SFX; Tournament mode not built yet
```

Or save a full profile to `.agents/game-review-profile.md` using [`skills/game-reviewer/references/profile_template.md`](skills/game-reviewer/references/profile_template.md).

---

## Repository Structure

```text
game-reviewer-skill/
├── plugin.json                             # Antigravity plugin manifest
├── README.md
├── LICENSE
├── assets/
│   └── logo.svg                            # Plugin icon (light & dark theme safe)
└── skills/
    └── game-reviewer/
        ├── SKILL.md                        # 5 Laws + Inspect-First -> Ask-Human -> Audit -> Verify workflow
        ├── scripts/
        │   └── detect_project.py           # Zero-dependency engine/docs/scenes/tests fingerprinter
        └── references/
            ├── rubric.md                   # Universal rubric, 1–10 anchors, P0–P2 & skeptical pruning
            ├── profile_template.md         # Optional `.agents/game-review-profile.md` template
            ├── report_template.md          # Standardized evidence-backed report format
            └── categories/                 # Drop-in specialist reviewers (loaded only when matching)
                └── pixel_football.md       # Deep specialist reviewer for pixel football/soccer games
```

---

## License

MIT — see [LICENSE](LICENSE).
