# WASD + Mouse Controls Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace tank-style controls with twin-stick WASD movement + instant mouse aim, and remove every other key.

**Architecture:** All changes in `triangle-game.html` (single-file canvas game, fixed 60Hz `update()`). Input state stays in the `keys` object; mouse/touch write `keys.Fire` / `keys.Missile`.

**Tech Stack:** Vanilla JS, Canvas 2D. No test framework; verification is a browser playtest.

**Spec:** `docs/superpowers/specs/2026-12-02-controls-wasd-mouse-design.md`

## Global Constraints
- Inputs: W A S D, mouse move, left click (fire, hold), right click (missile). No other keys.
- Drag/accel fixed at DRAG_EASY 0.93 / ACC_EASY 0.56 on all waves.
- Black hole keeps pulling the ship. Max pull ≈ 0.30/frame < thrust 0.56, so G stays as is.

## Review Focus
- Diagonal input (W+D) must not be faster than a single direction: normalize the vector.
- Muted from a previous session: the MUTED flag must be clickable to unmute.
- Mouse released outside the window: Fire/Missile must not stick (`blur` clears them).
- Mouse held during pause: keys cleared on pause (existing `setPaused`).
- Touch: ▲▼ now mean up/down, ● fire, ◆ missile. Out of scope beyond keeping them working.

---

### Task 1: Movement, aim, fire (`update()`, input handlers, constants)
- [ ] keydown/keyup record only `KeyW/A/S/D`.
- [ ] Mouse: button 0 → `keys.Fire`, button 2 → `keys.Missile`; blur clears both. Touch ● → `Fire`, ◆ → `Missile`.
- [ ] `ship.angle = atan2(my - ship.y, mx - ship.x)` every frame. Delete `ROT`, `MOUSE_ROT`, `angleDelta` if unused.
- [ ] Thrust = normalized (D−A, S−W) × ACC_EASY; flame from the tail opposite the move direction. Delete `ACC`, `REV`, `DRAG`, `DRAG_ORBIT`, `shipAcc`, `shipDrag`.
- [ ] Verify: playtest waves 1 and 3. Moving feels the same on both waves, and diagonals aren't faster.

### Task 2: Remove prediction line and other keys; clickable flags
- [ ] Delete `predictPath`, `drawPrediction`, `PRED_STEPS` and the call in `render()`.
- [ ] Delete the Enter/Esc/P/I/V/M keydown handler.
- [ ] `.flag` always visible (dim when off, lit when on), `pointer-events:auto; cursor:pointer`; click `#mute` → `toggleMute()`, `#motion` → toggle `reduceMotion`.
- [ ] Update the start-screen help text and the pause text (no Esc).
- [ ] Verify: in the browser, clicking MUTED / REDUCED MOTION toggles them, and pressing Space/F/Esc does nothing.
- [ ] Commit and push.
