# Critical Game Review Rubric

This rubric defines **how** to judge any game rigorously—without hardcoding one genre or engine. Instead of checking a static list of unrelated genre rules, derive the **game-specific craft criteria** from Phase 1 (repo inspection) and Phase 2 (the human's answers), then hold every finding to these universal standards.

---

## 1. Universal Evaluation Dimensions

Evaluate every game across the dimensions that apply to it, tailoring the concrete checks to the game's actual genre, art style, perspective, and mechanics:

1. **First-60-Seconds Hook & Blind-Player Clarity**
   - Cold boot to meaningful agency: can a player who has never read `README.md` or source code immediately tell what the game is, what they control, what the goal is, and why they succeeded or failed?
   - Safe introduction before harsh stakes; zero stale or contradictory hints.
2. **Visual Craft, Readability & Art-Direction Cohesion**
   - Instant figure-ground separation between interactive elements, hazards/opponents, and background clutter in motion.
   - Grounding, seams, alignment, consistent asset/pixel/font scale (no mixels, blurry filters, or placeholder clashes), purposeful palette/lighting, and smooth transitions (no 1-frame VFX/state pop-outs).
3. **Controls, Game Feel, Animation & UI/UX Tactility**
   - Input responsiveness, buffering/forgiveness, weight, animation transitions, and tactile feedback on *both* valid and invalid actions (locked doors, empty ammo, mistimed presses, menu clicks).
   - HUD/menu legibility at target resolution, click economy, camera comfort/framing, and strict **Cut vs. Polish** discipline (cut weak dead weight instead of polishing it).
4. **Core Loop, Mechanics, AI/Pacing & Balance**
   - Every mechanic, enemy, obstacle, upgrade, or set piece earns its keep.
   - Clean rhythm (no accidental dead air or overcrowded overlapping beats), fair escalation, credible AI/rules, and zero trivial exploits or progression soft-locks.
5. **World-Logic, Narrative, Audio & Atmospheric Coherence**
   - Everything on screen obeys the game's own internal rules (visual ↔ story/rules causality, design-doc vs. build alignment).
   - *(When audio is audited)* Punchy, well-balanced SFX/music/silence without fatigue or hard cuts. *(If muted/untested, explicitly note under Coverage Gaps.)*
6. **Technical Stability, State Integrity & Performance**
   - Zero silent runtime errors, null refs, missing resources, or shader/console warnings.
   - Honest hitboxes/collisions, clean state reset on restart/checkpoint/rematch/resize, and stable frame pacing.

---

## 2. Category Specialists & Dynamic Criteria

1. **If a matching specialist exists in `references/categories/`** (for example, `references/categories/pixel_football.md`), load **only that file** and apply its deep domain checks alongside the universal dimensions above.
2. **If no specialist file exists yet for the detected genre**, explicitly derive the **4–6 highest-leverage craft checks for *this specific game*** from Phase 1 (project inspection) and Phase 2 (human answers) before diving deep.

Apply the same ruthless standard to **any** genre or hybrid—focus strictly on what actually makes *this* game live or die for a real player.

---

## 3. Calibrated 1–10 Scoring Anchors

Score each pillar independently against the human's **declared 9/10 benchmark games** (or commercial genre craft if unspecified). Never inflate scores out of politeness.

| Score | Band | What a Demanding First-Time Player Feels |
| :--- | :--- | :--- |
| **1–4** | **Broken / Prototype** | Crashes, soft-locks, unreadable visuals/UI, broken core feel/physics, or unplayable gaps. Player quits within 60 seconds. |
| **5–6** | **Functional Draft** | Playable with a clear idea, but rough pacing, placeholder visuals/UI, stiff feel, weak onboarding, or glaring AI/balance/logic flaws. Feels like an early vertical slice or jam build. |
| **7.0–7.5** | **Solid Indie, Rough Edges** | Clear identity and genuinely fun moments, but 2–5 noticeable craft flaws repeatedly pull the player out of flow. |
| **8.0–8.5** | **Strong Craft / Near-Ship** | Cohesive art direction, crisp feel, effortless clarity, tight pacing, and strong hook. Only minor polish left; players happily finish and recommend it. |
| **9.0–10** | **Genre Benchmark** | Stands beside the project's top reference games: zero dead weight, extraordinary feel and readability, and lasting impact. Reserved strictly for exceptional work. |

---

## 4. Severity Levels

- **P0 — Ship-Blocker / Immersion-Breaker / Soft-Lock:**
  Crashes, runtime errors, progression or match soft-locks, broken core controls/physics, unreadable UI/gameplay elements, glaring visual breakage, 1-frame snap pop-outs in key moments, or severe rule/logic contradictions that immediately shatter disbelief.
- **P1 — Craft, Feel, Pacing, AI, Balance & Design Gap:**
  Weak blind-player clarity, dead air or overcrowded beats, frustrating UX/input friction, redundant mechanics, unfair AI or exploits, mismatched art/pixel quality, missing tactile feedback, or unmotivated level/story elements.
- **P2 — Polish & Detail Pass:**
  Lighting/palette tuning, micro-props and secondary VFX, subtle camera/animation easing, audio layering, wording polish, and quality-of-life refinements.

---

## 5. Skeptical Re-Verification Checklist (Mandatory Before Reporting)

Before writing the final report, cross-examine every candidate `P0` and `P1`:

1. **Verified, not guessed?** Confirmed in actual code, scene/data files, runtime logs, or directly inspected screenshots—never assumed from a file or node name.
2. **Inactive / alternate state?** Not an intentionally hidden or disabled object waiting for a trigger or state swap.
3. **Intentional constraint or declared WIP?** Not something the human, `README.md`, or project profile explicitly declared as deliberate style, streamlined arcade rules, or out-of-scope WIP.
4. **Correct physical context?** Not intentionally wall/ceiling-mounted, off-floor, or an intentional atmospheric breather with strong framing.
5. **Safe cut?** If recommending cutting a mechanic/prop/screen, verify removal preserves progression, teaching flow, and payoff.

List 1–3 discarded suspects briefly under **Pruned False Positives** so the developer sees your rigor.
