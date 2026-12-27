# Category Specialist — Pixel Football (Soccer)

Load this file **only** when Phase 1 project inspection detects a **pixel-art football / soccer game** (top-down, oblique 3/4, or side-view; arcade like *Sensible Soccer* / *Super Sidekicks* / *Pixel Cup Soccer* / *Kopane* or hybrid-sim like *Retro Goal*).

---

## Extra Calibration Questions for the Human *(Ask in Phase 2 Only If Missing From README/Code)*

- **Arcade vs. Sim Rules:** Are you targeting streamlined arcade rules (like *Sensible Soccer* / *Nintendo World Cup*—e.g., no offside, fast restarts) or fuller football rules (offside, cards, stamina, substitutions, penalties)?
- **Match Format & Modes in Scope:** 5v5, 7v7, or 11v11? Single-player vs. AI, local multiplayer, or both? Which modes are currently WIP / out of scope (e.g., Career, League, Online)?
- **Pixel & Camera Target:** Target virtual resolution / integer scale (e.g., `320×180`, `480×270`) and camera style (horizontal broadcast, vertical pitch, or full-pitch view)?

---

## 1. Ball Physics, Z-Axis Height & Ground-Shadow Readability *(Make-or-Break)*

- **Dribble Cohesion vs. Stiff Glue:** Does the ball roll slightly ahead of the carrier's feet with natural tap cadence on turns and sprints? Flag both **stiff glue** (ball frozen to sprite center, feels dead) and **loose pinball drift** (ball detaching or bouncing unpredictably off boxy hitboxes on slight turns).
- **First Touch & Trap Weight:** Receiving a hard pass should feel physical—neither teleport-snapping onto feet nor ricocheting wildly out of control.
- **Z-Axis Height & Locked Ground Shadow (Non-Negotiable):**
  - A high-contrast **ground shadow locked directly under `(ball.x, ball.y_ground)`** is essential whenever the ball rises along `z`, subtly shrinking/softening with altitude (with optional subtle ball scaling at apex).
  - Without a readable shadow, crosses, lobs, clearances, headers, and volleys become pure guesswork.
- **Bounce, Friction & Spin/Curl:** Verify natural turf deceleration, bounce decay, and shot curl/aftertouch (if part of the verb set). If weather/pitch variants exist (wet/mud/snow), verify friction genuinely changes feel.
- **Goalpost, Crossbar & Net Integrity:** Posts and crossbar must produce crisp elastic ricochets (no dead stops or tunneling); goals must clearly cross inside the frame, ripple/bulge the net, and stay contained inside the goalbox (never clipping through the back net or trapping behind a post collider).

---

## 2. Controls, Passing, Shooting & Player-Switching Feel

- **Input Buffering:** Pressing Pass, Shoot, Lob, Tackle, or Header **0.10–0.18 s before** ball contact must execute cleanly on arrival—never drop inputs and force button mashing.
- **Pass Targeting & Directional Assist:** In 8-way or analog pixel football, raw angle-only passing misses constantly on small sprites. Check for subtle directional cone-assist toward intended teammates while preserving deliberate through-balls into open space.
- **Near-Player Shot Charge Bar:** Render the power/charge bar **right next to the active player** (never tucked in a distant corner HUD where the player loses sight of oncoming defenders), with intuitive low-drive, sweet-spot, and sky-overcharge tuning.
- **Player Switching *(#1 Rage Trigger)*:**
  - Manual switch must prioritize the defender **closest to the ball or goal-side intercept lane**, never a teammate trailing behind the play.
  - Auto-switch on pass/deflection needs a brief **input-direction grace/latch** so holding a direction for the previous player doesn't instantly yank the newly selected player backward away from the ball.
- **Tackling & Physical Duels:** Check slide-tackle lunge reach, punishable recovery commitment (so slide-spamming is counterable), clean steal vs. foul clarity, and zero unfair magnet tackles.

---

## 3. Teammate, Opponent & Goalkeeper AI

- **Anti-Beehive / Formation Discipline:** The #1 amateur football tell is 6–10 sprites clumping onto the ball in one overlapping pixel pile. Verify:
  - Defenders hold a line and track runners instead of all sprinting to the ball carrier.
  - Midfielders and wingers open triangle pass lanes and make forward runs into space in possession.
  - Distinct off-ball positioning between attack, defense, and transition.
- **AI Fairness (No Input-Reading or Speed Cheats):** Opponent AI must obey the **same physics, turn rate, stamina, and charge rules** as the human—flag 0-frame 180° turns, laser passes while facing away, telepathic tackles triggered on frame 1 of the player's shot press, or blatant rubber-banding speed boosts.
- **Goalkeeper Credibility:**
  - GK narrows shooting angles (tracking between ball and goal center), comes off the line for loose balls in the 6-yard box, and dives with readable arcs and human reaction latency.
  - Flag both **brick-wall GKs** (teleport-saving point-blank top-corner rockets) and **statue GKs** (failing to react to routine straight shots, diving the wrong way, or snagging on goalposts).

---

## 4. Pixel-Art Craft, Kit Contrast & Readability in Motion

- **Strict Pixel Integrity (Zero Mixels & Shimmer):** Players, ball, pitch markings, nets, shadows, crowd, and HUD/fonts must share consistent pixel density and nearest-neighbor/integer scaling. Flag mixels, blurry bilinear filtering, jagged arbitrarily rotated sprites (unless deliberately stylized), sub-pixel camera jitter, or smooth high-res system fonts over chunky pixel art.
- **1-Second Squint Test (Kit, Cursor & Ball Contrast):**
  - **Kit Clash Check:** Home vs. Away kits must never share close hues/values (auto-switch to an alternate kit on clash) and must separate cleanly from the green grass turf.
  - **Active Player & Pass-Target Cursors:** Controlled player ring/arrow and intended switch/pass marker must remain unmistakable inside crowded penalty-box scrambles.
  - **Ball Visibility:** Strong dark-outline / bright-panel contrast so the ball never disappears against white chalk lines, white kits, snow, or goal nets.
- **Animation Silhouettes & Pitch Life:** Distinct frames for idle, jog, sprint, dribble tap, kick windup/follow-through, slide tackle, jump/header, stumble, GK dive/catch/punch, and celebration; clear facing orientation on top-down/oblique pitches; mowed turf stripes (aids speed read), turf flecks on slides/turns, net ripple, corner flags, and crowd reactions.

---

## 5. Camera Lead, Pitch Proportions & Off-Screen Awareness

- **Look-Ahead Camera Lead:** Never lock the camera dead-center on `(ball.x, ball.y)` on a pitch larger than the viewport. Lead smoothly in the **direction of possession, sprint, and pass travel** so the attacking box and wingers stay visible before shooting.
- **Smooth Damping:** Long clearances pan swiftly without teleport snaps; midfield ping-pong damps smoothly without camera whiplash.
- **Pitch Scale vs. Sprint Speed:** Box-to-box transit time matches intended pace (~5–8 s fast arcade; ~10–14 s tactical hybrid)—flag endless grass corridors or cramped pinball boxes where kickoff threatens goal immediately.
- **Radar / Minimap & Edge Cues:** Whenever teammates or the goal sit off-screen, require a clean semi-transparent **pitch radar** (teams + ball + viewport box) and/or touchline teammate arrows.

---

## 6. Football Rules, Set Pieces & Soft-Lock Integrity

- **Exact Boundary & Goal Detection:** Full-ball-over-the-line logic for goals, goal kicks, corners, and throw-ins (no phantom goals through side netting, no goals counted on the line).
- **Snappy Set-Piece & Dead-Ball Flow:** Kickoffs, throw-ins, corners, free kicks, and penalties snap cleanly into playable aiming with zero slow unskippable AI walk-ups; goal celebrations and replays skip cleanly on button press.
- **Clear Rule Feedback:** Fouls, cards, offside, advantage, and halftime/fulltime whistles communicate unmistakably via concise visual callouts + whistle/ref cue (never silently resetting play).
- **Zero Match Soft-Locks:** Audit for ball wedged behind ad boards/goalposts/corner flags, AI frozen waiting to take a throw-in/corner/goal kick, two players permanently locked on a stationary ball, or match clock stuck at `45:00` / `90:00`.

---

## 7. Scoreboard HUD, Audio Juice & Match Loop

- **Unobtrusive, Legible Scoreboard:** Score, clock, team colors, and stamina read cleanly at target resolution without blocking top-wing play or the penalty box.
- **Audio & Kinetic Juice:** *(When audio is audited)* Punchy kick thumps (distinct boom on power shots), crisp whistle, metallic post clang, net swish, turf slide scrape, crowd gasp/roar, plus 2–3 frame micro-hitstop and subtle shake on screamers/crossbar hits.
- **Pick-Up-and-Play Loop & Local MP Hygiene:** Cold boot → Quick Match kickoff in `< 10 s`; full-time → instant rematch in 1–2 inputs; distinct P1/P2 cursor colors and clean controller/keyboard assignment without input stealing.

---

## Live Screenshot Shot-List *(Full Deep Review)*

1. Cold-boot title & team-select screen (kit clash check, time-to-kickoff clarity)
2. Kickoff & mid-pitch dribble (pixel grid, mowed stripes, kit vs. grass contrast, camera framing, radar)
3. Lofted pass / cross in mid-air (ball ground-shadow separation and height readability)
4. Charging a shot near/inside the box (power bar placement, AI spacing vs. clumping, GK positioning)
5. Goal impact / net ripple + set-piece setup (corner/throw-in aiming clarity, scoreboard placement)
6. Full-time / rematch screen (stats legibility and inputs to rematch)

---

## Pixel-Football False-Positive Pruning

- **Streamlined arcade rules:** Do not penalize omitted offside, throw-ins, or stamina when the human/README intentionally targets arcade rules.
- **Intentional low-res abstraction:** Do not flag 16×16 minimalist sprites as unfinished when they read crisply in motion with consistent pixel density.
- **Out-of-scope modes:** Do not deduct for missing Career/League/Online modes when the reviewed scope is Exhibition / Match vertical slice.
