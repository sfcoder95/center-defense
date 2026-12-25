# Center Defense — Prompt archive through v30

Archived December 24, 2026. Creative direction, approvals and playtesting: Homer Rosas. Earlier builds were developed with Larry (Gemini), including Bianca's proposed handoffs; later builds were implemented in Astra from GPT prompts. The archive does not claim that every draft was actually submitted to Gemini or that every requirement was implemented.

**Coverage:** 15 recovered earlier design/handoff messages, then the 14 submitted version prompts for v17–v30 (v17 also includes the selected clarification). Earlier v1–v16 coverage is partial: Gemini's original chat transcript is not accessible here. Missing exact submitted prompts are deliberately not reconstructed. Early unnumbered messages are chronological rather than given invented version numbers. Duplicate draft revisions are preserved because they show the decision process.


# Part 1 — Early development and handoffs to Larry

## Initial tenth-grade game remake (prototype; version not named)

2026-12-19 02:10 UTC · Handoff/draft, not verified as submitted to Gemini.

Copy this to Larry:

```text
Help me remake the first game I coded in 10th grade. Build a playable prototype as one self-contained HTML file I can open offline in a browser. Keep it separate from Homer U.

The spaceship stays fixed in the center. Aim with the mouse and click to fire. Asteroids spawn around the edge and fly toward the ship. Destroy one for a point; if one hits the ship, end the run. Show my score and a Restart button.

Use simple shapes. Start with one asteroid at a time so I can judge the aiming and timing. No upgrades, levels, or extra features yet. Give me the playable file and tell me which two settings control asteroid speed and the time between spawns so I can tune the feel after I play.
```

---

## Asteroid speed and rock-size experiment (version not named)

2026-12-19 02:18 UTC · Handoff/draft, not verified as submitted to Gemini.

Copy this to Larry:

```text
I played Center Defense and the core loop feels good. Let’s do two separate passes so I can tell what each change does.

First, make a test copy and change only ASTEROID_SPEED from 140 to 175. Keep the spawn delay at 1200 ms, one asteroid at a time, and everything else the same. I’ll compare both builds at the same window size. Stop there and let me play it.

Once I pick a speed, we’ll try two rock sizes: small takes one hit, big takes two. Show a visible crack after the first hit on a big rock so I know the shot landed. Only award the point when the rock breaks. Keep both sizes at the same speed for that test.
```

---

## Separate iPhone playtest (version not named)

2026-12-19 02:50 UTC · Handoff/draft, not verified as submitted to Gemini.

Copy this to Larry:

```text
Make a separate iPhone playtest copy of our latest Center Defense build. Leave the original untouched and keep the desktop mouse controls working.

On iPhone, tapping anywhere in the playfield should aim from the ship’s center toward that spot and fire exactly one shot. Tapping Restart or another UI button shouldn’t fire. Keep the canvas fitted to Safari in portrait and landscape so the HUD and Restart stay visible.

Keep asteroid speed, spawn timing, rock sizes, scoring, and power-ups unchanged. I want to test how touch feels before we rebalance anything. Give me the updated HTML and any assets it needs, ready to try in Safari through a private preview. Don’t publish it publicly.
```

---

## Separate aim and Fire controls (v3-era design handoff)

2026-12-19 03:04 UTC · Handoff/draft, not verified as submitted to Gemini.

That’s the playtest finding: tap-to-aim works, but your thumb covers the rock you’re trying to hit. I’d give Larry this next pass: **put a small aim stick below the playfield on the left and a Fire button on the right.** The stick only rotates the turret, and releasing it keeps your last aim. One tap on Fire spends one charge. Keep the rock speed and recharge timing the same so you’re only testing the controls.

---

## v4 — Ship Bay

2026-12-19 03:47 UTC · Handoff/draft, not verified as submitted to Gemini.

Copy this to Larry:

```text
Let’s build Ship Bay v1 in a separate Center Defense v4 HTML file. Keep the working iPhone v3 untouched. Don’t change the aim stick, Fire button, asteroid pacing, or power-ups.

When the hull breaches, open the Ship Bay. Show Run Score, Best Score, Credits Earned, and Banked Credits. Best Score tracks points, not credits. The 2× pickup doubles credits only. Bank each finished run exactly once: save the wallet, best score, installed upgrades, and the ID of the last paid run together in localStorage. Reloading the dock must not pay again. Restarting mid-run discards only that run’s unbanked credits.

Add two one-time upgrades:
- Faster Recharge: 150 C, from 0.65s to 0.48s per pip.
- Reinforced Hull: 200 C, from 100 to 140 max hull.

Apply upgrades starting the next run. Disable unaffordable purchases and mark purchased upgrades INSTALLED. Give the dock a big Launch button. No mid-run docking, vendor tabs, or animations yet.

Before sending the complete HTML, test that a reload doesn’t pay twice, purchases persist, spending doesn’t change Best Score, and Launch starts a fresh run with the installed upgrades. Treat the prices as playtest values.
```

---

## Wave pacing and recharge playtest (version not named)

2026-12-20 21:33 UTC · Handoff/draft, not verified as submitted to Gemini.

Larry, let’s playtest the waves first and leave the Ship Bay unchanged. Once we’re happy with wave pacing, use that same build to test Faster Recharge. I’ll play a run at the default 0.65s per pip, buy the upgrade, then replay the same opening waves at 0.48s per pip on my iPhone. Keep enemy pacing, hull, controls, and upgrade prices the same so recharge is the only change. I want to see if I can feel the difference without looking at the meter, especially when I run low on shots mid-wave. Also check that the purchase deducts credits once and stays installed after a reload. Don’t rebalance anything until I’ve played both runs.

---

## Gravity Permit: first draft (superseded)

2026-12-20 22:06 UTC · Handoff/draft, not verified as submitted to Gemini.

**Draft for Larry**

Larry, once Wave 2 reliably advances to Wave 3, add one test pickup to Wave 3 called **Gravity Permit**. Picking it up arms your next shot for 3 seconds. If you don’t fire in time, it expires. When that shot hits an asteroid, it drops a visible gravity well at the impact point for 3 seconds. The well bends nearby asteroids toward it without dealing extra damage or slowing the whole wave. Drop it too close to the ship and you can pull rocks into your own way. If the shot misses, no well spawns.

Keep it to one pickup. Leave Ship Bay, recharge, and wave balance alone. On iPhone, test a hit out by the edge, a hit close to the ship, and letting the pickup expire. The main question: can I tell where the rocks are being pulled without losing sight of what I’m aiming at?

---

## Gravity Permit: revised draft (superseded)

2026-12-20 22:23 UTC · Handoff/draft, not verified as submitted to Gemini.

**Revised draft for Larry**

Once Wave 2 reliably advances to Wave 3, add one **Gravity Permit (GRAV)** pickup at a predictable point in Wave 3. Picking it up arms FIRE for 3 seconds. The next tap replaces the normal shot with a visible gravity well at a fixed distance along the aim line, even in empty space. No asteroid hit, second tap, or new button. If you don’t fire in time, the charge expires.

The well stays put for 3 seconds and gently bends nearby asteroids toward it. Cap the pull so rocks curve instead of snapping or slingshotting. The well deals no damage. Keep the normal firing cost and leave Ship Bay, saves, and everything else about the waves unchanged.

On iPhone, try placing it beside an incoming cluster, then in a spot that steers rocks across your own firing lane. Also let the charge expire once. The test: can I place it on purpose and read where the rocks are going without the effect covering them up?

Draft only. Nothing sent to Larry.

---

## Gravity Permit: final handoff (v9-era)

2026-12-20 22:24 UTC · Handoff/draft, not verified as submitted to Gemini.

Larry, once Wave 2 reliably advances to Wave 3, add one **Gravity Permit (GRAV)** pickup at a predictable point in Wave 3.

Picking it up arms your next shot for 3 seconds. While it’s armed, show a faint landing ring at a fixed distance along your aim line. One FIRE tap that spends a normal shot charge places the well at the ring, even in empty space, instead of firing a normal shot. No second tap, extra button, or asteroid hit required. If you tap with zero pips, GRAV stays armed until the timer expires. The ring disappears when you use GRAV or it expires.

The well stays in place for 3 seconds and bends nearby asteroids toward it. Cap the pull so rocks curve instead of snapping or slingshotting. The well itself deals no damage. Leave Ship Bay, saves, recharge speed, and wave balance alone.

On iPhone, test placing it beside an incoming cluster, placing it where it pulls rocks across your own firing lane, and tapping with zero pips before letting it expire. The main thing I want to know: can I place the well on purpose and see where the rocks are going without the effect covering them up?

---

## v11-era — Wave 5 finale and Sidecar

2026-12-20 23:10 UTC · Handoff/draft, not verified as submitted to Gemini.

Larry, let’s make **Wave 5 the finale of Center Defense**. Start from our latest build with the three life bars and **Repair Hull**. Save this as a separate export. Keep Waves 1–4, the iPhone controls, GRAV, and the existing Ship Bay unchanged.

**Wave 5 boss: The Fault Line**
- Use the attached transparent `The-Fault-Line-Boss.png` for the vulnerable frame. Keep the same silhouette with the crack dark when it’s armored.
- Start it in the upper-left corner. At each stop it parks, sheds **two small asteroids**, then opens the glowing crack. Give the player enough time to aim and fire one shot. Only a regular shot hitting the open crack counts, and only one hit counts per opening.
- After each hit, it moves **clockwise** to the next corner and stops a little closer to the ship. It stays armored while moving. If the player misses, repeat the pattern from the same spot, but cap the number of boss-spawned rocks still on screen so one miss doesn’t snowball.
- Put **THE FAULT LINE** and a separate **three-segment health bar** at the top. One segment goes dark per hit. Three hits win. Leave the player’s three life bars where they are.

**Sidecar Rocket**
- Give the player the Sidecar at the start of Wave 5. No extra button. When it’s ready and a small asteroid gets near the hull, it automatically takes out the closest eligible rock, then goes on a short cooldown. No target means it holds the shot. It never hits the boss, spends a Fire pip, or moves the player’s aim. GRAV can still help with debris, but neither tool is required to win.

**Ending**
- After the third hit, end the run with **CENTER SECURED**. Show score and credits earned, and give the player **Play Again** and **Ship Bay**. Bank the winning run once using the existing payout path; reload or button taps must not pay it again. No Wave 6 yet.

**First playtest:** Confirm Wave 4 advances into the boss fight, a missed opening is recoverable, and all three hits come from the player. On iPhone, the big question is whether I can tell when to shoot without being told. Keep the timing and Sidecar cooldown easy to tune, but don’t rebalance the first four waves. Send the complete export with any assets it needs.

---

## v13 — Life-loss freeze fix from v12

2026-12-20 23:28 UTC · Handoff/draft, not verified as submitted to Gemini.

Larry, in v12’s asteroid update loop, the life-loss branch removes nearby rocks while the outer loop is still using its old index. After clearing nearby rocks, updating the HUD, and showing LIFE LOST, break out of the outer asteroid loop for that frame. Keep the rest of the update running. Test losing a non-final life with at least two other rocks close enough to be cleared: hull refills, exactly one life is lost, and rocks and capacitor recharge keep moving. Leave boss difficulty unchanged.

---

## v14 — HUD stability

2026-12-20 23:50 UTC · Handoff/draft, not verified as submitted to Gemini.

Larry, make a separate v14 export from the working v13. **Fix only the iPhone HUD jump.** When `MAX 4s` appears, it pushes CAP onto a third row and shifts the playfield down.

Move temporary power-up timers into a compact strip just below the HUD that doesn’t affect its height or the playfield’s position. Keep CAP and its pips together. If two timers are active, both should stay readable without shifting the HUD, arena, BAY/RESTART, or touch controls.

Test in iPhone Safari with no timer, with MAX active, and as it expires. Also check two timers at once. The timer badges should be the only visible layout change. Leave Waves 1–5, boss difficulty, power-up durations, and saves untouched. Return the complete v14 HTML and a short changelog.

---

## v15 — Six CAP pips

2026-12-21 03:56 UTC · Handoff/draft, not verified as submitted to Gemini.

For Larry, if you want to start the CAP pass:

> Larry, branch from the iPhone-tested v14 for a CAP-only v15. Raise max CAP from 4 to 6 pips everywhere it matters, including the HUD, recharge cap, and full refills. Keep the shot cost, recharge rate, power-up durations, and boss unchanged. On iPhone, check that all six pips fit together and the arena stays put when MAX appears and expires. Send back the HTML and a short changelog.

---

## v16 — Continuous boss movement

2026-12-21 04:24 UTC · Handoff/draft, not verified as submitted to Gemini.

For Larry:

> Save this as **Center Defense v16** and leave v15 untouched. Change only The Fault Line’s movement and when its crack opens. Have it loop clockwise through the existing corners, easing through each turn without stopping. Open the crack as it rounds each corner, then close it as it speeds up. Keep it moving whether the shot hits or misses. A hit closes the crack for that corner so each pass can take at most one hit; a miss gives you another chance at the next corner.
>
> Keep the three-hit health, debris rules, Sidecar, six CAP pips, and HUD as-is. Test one full lap without shooting, then land a hit and make sure it keeps moving. Aim for a window that gives me time to track it on iPhone. Send back the v16 HTML and a short changelog.

---

## v17 — Boss HP-bar design

2026-12-23 12:28 UTC · Handoff/draft, not verified as submitted to Gemini.

v16 passes! 🎉 I'd do a **v17 health-bar pass** now: give The Fault Line 5 HP instead of 3, with a visible bar that loses 20% per successful hit. Keep the movement, corner openings, debris and CAP unchanged. That should make the fight feel more substantial without changing its rhythm.

---

# Part 2 — Submitted Astra prompts (v17–v30)

## v17 — Boss health bar

2026-12-23 12:49 UTC.

v16 is our tested baseline, keep it untouched, and save the health-bar experiment as v17. Require a changelog and test results before calling it done.

**Additional selection from the coding chat (verbatim answer):** Continuous boss bar with a longer fight. This clarified that the health bar was for The Fault Line. Source.

---

## v18 — Slag Splitter

2026-12-23 13:06 UTC.

Create **Center Defense v18** from v17, preserving the original file. Extend the game to Wave 6 and introduce one new enemy: **Slag Splitter**. It looks like a cracked industrial asteroid and splits into two smaller, faster shards when destroyed. Normal shots must still be sufficient to defeat it; GRAV and Sidecar should help without becoming mandatory.

Begin with a few Splitters alongside ordinary asteroids. After defeating the Wave 5 boss, transition cleanly into Wave 6. Finish with a temporary victory screen after Wave 6.

Preserve Waves 1–5, boss health and movement, CAP, hull, controls, upgrades and existing power-ups. No Magnet Drones, Overcharge or other new mechanics yet.

Test split behavior, shard collisions, wave completion, restart and iPhone HUD/input. Verify Wave 5 still works. Return the v18 HTML, changelog and test results. Stop after this checkpoint.

---

## v19 — Fault Line vulnerability window

2026-12-23 13:17 UTC.

Create **Center Defense v19** from v18, leaving v18 untouched.



Adjust only The Fault Line's vulnerability window:

- Change the OPEN thresholds from 0.72/0.28 to 0.82/0.18, reducing the window from approximately 2.0 to 1.3 seconds.
- Keep the telegraph threshold at 0.56 and the corner-to-corner travel time at 3.6 seconds.
- The crack must close immediately after a successful hit, with a maximum of one hit per corner pass.

Preserve boss HP, inward-pull steps, movement, debris, Sidecar, CAP, controls and Wave 6.



Test a missed opening, successful hit, full boss defeat and transition into Wave 6. Return the v19 HTML, changelog and test results. Stop after this adjustment.

---

## v20 — Phase escalation

2026-12-23 13:30 UTC.

Create **Center Defense v20** from the tested v19 build. Preserve v19 unchanged.



**Wave 5: The Fault Line phase escalation**

- Above 2/3 HP: 2 debris asteroids per burst.
- Between 1/3 and 2/3 HP: 4 per burst.
- At or below 1/3 HP: 6 per burst.
- Raise the active boss debris cap to 8. Fan spawns into distinct paths, preserving safe spawn distances.
- Add subtle phase markers to the boss health bar and a brief color flash when crossing each threshold. Do not shift the HUD or arena.

Preserve the 1.3-second OPEN window, boss movement, 100 HP, Sidecar, CAP, hull, controls and Wave 6. Keep existing debris spawn timing.



**Completion criteria:** Verify 2/4/6-rock bursts, the 8-rock cap, safe spawn spacing, all five boss hits, and the Wave 6 transition. Return the v20 HTML, changelog and test results. Stop after this adjustment.

---

## v21 — Magnet Drones

2026-12-23 13:44 UTC.

Create **Center Defense v21** from the tested v20 build. Leave v20 untouched.



**Wave 7: Magnet Drones**

- Extend progression through Wave 7, with a temporary victory screen afterward.
- Introduce unarmored, one-hit Magnet Drones with a hot-pink diamond silhouette.
- Telegraph the CAP drain with a visible pulse before they reach 170 px from the center.
- On crossing that distance, each drone drains exactly one CAP pip (minimum 0), then dims to indicate it is spent. It cannot drain again.
- Introduce drones individually before mixing them with Slag Splitters and ordinary asteroids.

Do not distort aim, add refunds, change recharge rates or add Overcharge. Preserve Waves 1–6, the locked Wave 5 boss and all existing controls and upgrades.



**Completion criteria:** Verify early kills prevent the drain, surviving drones drain only once, zero CAP stays at zero, and Wave 7 can be completed on desktop and iPhone. Return v21 HTML, changelog and test results. Stop there.

---

## v22 — Boss attack order

2026-12-23 13:52 UTC.

Create **Center Defense v22** from the tested v21 build. Preserve v21 untouched.



**Wave 5 boss attack-order fix:**

- The Fault Line must launch its debris burst before its weak point becomes vulnerable at each corner.
- Reset the burst flag on each new corner. A shot before the burst must deal zero boss damage.
- Preserve the 1.3-second OPEN window and one-hit-per-corner limit. If the debris cap prevents any rocks from spawning, skip that opening without stopping movement.
- Keep the 100 HP, 2/4/6-rock phases, 8-rock cap, CAP and all other mechanics unchanged. Wave 7 must remain intact.

**Completion criteria:** Test a pre-burst shot, a successful post-burst shot, a missed opening, a capped debris scenario and the Wave 6–7 transitions. Return v22 HTML, changelog and test results. Stop after this fix.



We'll test 120 HP separately next.

---

## v23 — Armored debris

2026-12-23 14:07 UTC.

Create **Center Defense v23** from v22. Preserve v22 untouched.



**Wave 5: Armored debris**

- The first two asteroids in each boss debris burst require two hits to destroy. All additional asteroids retain their existing one-hit behavior.
- Keep their size, speed, trajectory and spawn timing unchanged. Give armored debris a distinct metallic shell that visibly cracks after the first hit.
- Sidecar hits remove one armor hit instead of instantly destroying armored debris.

Retain the 100 HP boss, attack-before-opening sequence, 1.3-second vulnerability window, 2/4/6-rock phases, 8-rock cap and all other mechanics. Do not change Wave 6 or Wave 7.



**Completion criteria:** Verify armored rocks take exactly two hits, ordinary rocks still take one, Sidecar respects armor, and the boss can still be defeated and advance to Wave 6. Return v23 HTML, changelog and test results. Stop after this change.

---

## v24 — Armored debris integration

2026-12-23 14:22 UTC.

**Create Center Defense v24 from v23. Preserve v23 untouched.**



**Waves 6–7: Armored debris integration**

- Wave 6: Replace two ordinary small asteroids with armored asteroids after the initial Slag Splitter introduction.
- Wave 7: Replace two ordinary small asteroids with armored asteroids after the initial Magnet Drone introduction.
- Reuse v23's existing two-hit armor, blue-silver visuals, cracking effect and Sidecar damage behavior.
- Preserve total enemy counts, spawn pacing, CAP recharge, Wave 5 and all existing upgrades. No new systems.

**Completion criteria:** Verify both waves introduce their primary enemy before armored debris appears, armor behaves consistently, and Wave 7 remains beatable. Check for regressions in Wave 5. Return v24 HTML, changelog and test results. Stop after this change.

---

## v25 — Ricochet Plates

2026-12-23 14:35 UTC.

**Create Center Defense v25 from the tested v24 build. Preserve v24 untouched.**



**Wave 8: Ricochet Plates**

- Extend progression through Wave 8, with a temporary victory screen afterward.
- Introduce rotating metallic debris with a shielded face and an exposed back. Use a bright white-gold edge and a distinct dark back to communicate orientation.
- Shielded hits deflect harmlessly; exposed hits destroy the plate in one shot. Reflected shots cannot damage anything.
- Use a slow, predictable rotation with approximately one second of exposure per cycle when viewed from the player’s center position.
- Introduce plates alone, then gradually mix them with existing armored rocks and Slag Splitters.
- Sidecar must respect the shield; no new player abilities or CAP changes. Preserve Waves 1–7 unchanged.

**Completion criteria:** Verify blocked and exposed hits, harmless ricochets, Sidecar behavior, readable rotation on mobile-sized screens, and Wave 7–8 progression. Return v25 HTML, changelog and test results. Stop after Wave 8.

---

## v26 — Sidecar Smart-Lock

2026-12-23 14:51 UTC.

**Create Center Defense v26 from the tested v25 build. Preserve v25 untouched.**



**Ship Bay: Sidecar Smart-Lock**

- Add a permanent, one-time 150-credit upgrade named Sidecar Smart-Lock, using the existing Ship Bay purchase and persistence system.
- When purchased, the Sidecar skips currently shielded Ricochet Plates during target selection. It can target exposed plates normally.
- If a plate closes before impact, the rocket still ricochets harmlessly. No shield piercing, boss targeting, or damage increase.
- Without the upgrade, preserve existing Sidecar behavior exactly.
- Increase armored asteroid rewards from 10 to 15 credits per destruction, awarded once. Preserve all other rewards and prices.
- Leave Waves 1–8, spawn patterns, CAP and player controls unchanged.

**Completion criteria:** Verify insufficient funds, successful purchase, persistence after reload, duplicate-purchase prevention, target selection with and without Smart-Lock, shielded impact behavior, and armored rock rewards. Return v26 HTML, changelog and test results. Stop after these changes.

---

## v27 — Unlock after Wave 8

2026-12-23 15:01 UTC.

**Create v27 from v26. Preserve v26.**

- Display Sidecar Smart-Lock as locked until the player completes Wave 8 for the first time.
- Show “Complete Wave 8 to unlock.” Prevent purchases while locked, even with sufficient credits.
- Persist the unlock across runs and reloads. Once unlocked, retain the existing 150-credit price and purchase behavior.
- Change nothing else.

**Test:** Locked purchase rejected, Wave 8 completion unlocks it, unlock persists, purchase succeeds with sufficient credits. Return v27 HTML, changelog and test results.

---

## v28 — Pulse Mines

2026-12-23 15:08 UTC.

**Wave 9: Pulse Mines**

- Introduce slow, one-hit mines with a visible blast-radius indicator.
- Destroying a mine deals one hit of damage to nearby enemies, respecting armor and shield rules. Nearby mines can trigger chain reactions.
- Process detonations through a queue. Mark each mine as detonated before enqueueing its blast. Never detonate or award destruction credits twice for the same enemy.
- Introduce mines alone, then mix them with fast asteroids and armored debris. Sidecar cannot target mines directly.
- Extend progression through Wave 9 with a temporary victory screen.

**Smart-Lock corrections**

- Unlock and persist Smart-Lock immediately upon clearing Wave 8, not merely reaching it.
- Use the existing `bindTapButton` helper for its purchase button.

Preserve all other mechanics and Waves 1–8.



**Completion criteria:** Test pulse range, overlapping chains, armor and shield interactions, credit accounting, Sidecar targeting, mobile input, and losing before versus after clearing Wave 8. Verify Wave 9 progression. Return v28 HTML, changelog and test results. Stop before Wave 10.

---

## v29 — The Aegis

2026-12-24 02:12 UTC.

**Create Center Defense v29 from tested v28. Preserve v28 untouched.**



**Wave 10: Three-phase shield boss**



**Phase 1 — Shield Orbit (120–60 HP)**

- Give the boss 120 HP, 20 damage per successful hit. Use a readable circular orbit and the Wave 8 rotating Ricochet Shield (gold shield, exposed back).
- Introduce Slag Splitters and Pulse Mines near its path. A mine pulse reaching the boss forces its shield open for 1.3 seconds instead of dealing direct boss damage. Shielded direct shots bounce harmlessly.
- On reaching 60 HP, stop the boss's attacks and begin its exit.

**Phase 2 — Swarm**

- Boss exits the arena and cannot take damage. Stop regular enemy spawns; resolve remaining debris before the swarm begins.
- Telegraph eight shielded pink Magnet Drones arranged at 45° intervals around the center, approximately 310–330 px away, adjusted for viewport bounds.
- Stagger shield rotations and approach distances. Reuse the existing one-pip CAP drain and readable one-hit exposed-side behavior. Keep their approach gradual and fair on mobile.
- Sidecar cannot target swarm drones, even with Smart-Lock. Count drones destroyed or reaching the center as resolved, applying normal impact penalties. No extra spawns.
- Once all eight are resolved, allow a 1.2-second breather, then return the boss at 60 HP.

**Phase 3 — Final Orbit (60–0 HP)**

- Increase shield rotation modestly; preserve readable openings. Mix Ricochet Plate escorts and double-mine setups. Keep simultaneous enemy pressure capped and avoid unavoidable hits.
- Defeating the boss triggers the Wave 10 victory screen.

**Scope:** Preserve Waves 1–9, controls, credits, upgrades and existing damage values. Do not add Overcharge or other player mechanics.



**Completion criteria:** Verify phase transitions happen once, shield collisions and mine openings work, all eight drones resolve without a softlock, Sidecar respects restrictions, and the boss returns at the correct HP. Test on desktop and mobile-sized viewports. Return v29 HTML, changelog and test results. Stop after Wave 10.

---

## v30 — Swarm Rush

2026-12-24 02:34 UTC.

**Create Center Defense v30 from tested v29. Preserve v29 untouched.**



**Swarm Rush — Wave 10 bonus round**

- Trigger once per run immediately after defeating The Aegis, before the victory screen.
- Run for exactly 20 seconds. Send successive groups of shielded pink drones inward, reusing their existing rotation and movement mechanics.
- Provide unlimited CAP during the bonus only. Drones cannot steal CAP or damage the hull. Escaped drones award no credits.
- Award normal per-enemy credits for kills, exactly once. Show remaining bonus time and credits earned without shifting the HUD.
- On expiry, clear remaining drones without awarding credits. Restore the normal CAP rules and pre-bonus hull/CAP state, then display victory with the bonus earnings breakdown. Preserve earnings using the existing credit settlement system.

Keep the v29 boss fight, upgrades and Waves 1–9 unchanged. Do not implement Wave 11 yet.



**Completion criteria:** Verify one bonus per run, 20-second duration, unlimited CAP only during the bonus, no damage or drain, accurate credit settlement, and correct victory transition. Return v30 HTML, changelog and test results.

---

## Missing evidence

The original Gemini prompts for the early builds are not available from the connected ChatGPT history. In particular, individual prompt/version mapping for the initial prototypes and v5–v10 is incomplete; no standalone v12 implementation prompt was found. Later fixes and handoffs above are evidence of the workflow, not substitutes for an unavailable transcript. Add the original Gemini messages if exported later.

## Continue the archive

Keep the exact approved prompt, build file, changelog and test results together. Record manual edits and rejected ideas; these help demonstrate your reasoning rather than just final output.
