# Fishing Minigame

The Fishtastic fishing minigame replaces vanilla fishing whenever you use the **Copper Fishing Rod**. It is a skill-based reflex game where you keep a falling bobber over moving targets to reel them in.

---

## Triggering the Minigame

1. Cast the Copper Fishing Rod into water normally.
2. Wait for a bite — the server generates a loot pool at the moment the fish bites.
3. The minigame screen opens automatically. The fishing hook stays cast until the session ends.

---

## Screen Layout

The minigame renders as an overlay on your game screen (you keep full movement control):

- A **vertical bar** in the center of the screen.
- A **bobber** (green zone) that you control with right-click.
- One or more **targets** (icons) that drift up and down the bar.
- A small **progress bar** beneath each target.

---

## Controls

| Action | Default |
|---|---|
| Push bobber up | Right-click (same key as casting) |
| Push bobber up (alternate) | `Fishing Minigame Impulse` keybind (configurable) |

Each press applies an upward impulse. Gravity pulls the bobber down continuously, so you need to tap repeatedly to keep it elevated.

---

## Physics

The bobber behaves like a small weight on a spring:

- **Gravity** pulls it downward each tick.
- **Friction** gradually damps velocity.
- **Bounce** — if the bobber hits the top or bottom wall it bounces with 60% velocity retained.
- Each right-click impulse adds a fixed upward velocity increment.

Finding a rhythm — tapping at regular intervals — is more effective than mashing.

---

## Targets

Each target has:

- A **position** on the bar (0 = bottom, 1 = top) that drifts toward random new positions every 1–6 seconds.
- A **speed** that varies randomly each time it picks a new destination.
- A **progress bar** starting at 50%.

**Catching:** When the bobber overlaps a target, its progress bar fills. It drains at a slower rate when the bobber is elsewhere.  
**Success:** Progress reaches 100% → the target is caught, items are awarded.  
**Failure:** Progress drains to 0% → the target escapes, no reward.

### Target Icons

Targets are hidden during play to preserve suspense:

| Icon | Reward type |
|---|---|
| Generic fish | A fish from the fish loot pool |
| Chest | Treasure (vanilla fishing treasure loot) |

Once you catch a target, its actual reward item is revealed before the success animation plays.

---

## Session Details

- Sessions can have **1–5 targets** (Gaussian-distributed around 2).
- Each target's difficulty (target movement speed) is randomly chosen from a set of presets, scaled by a difficulty modifier.
- The server generates all loot **before** the minigame starts. Client-side play cannot manipulate which items drop.
- The server validates catch time — sessions completed in under 1 second are flagged in the log.
- Sessions expire after **5 minutes** (6000 ticks) of inactivity.
- Only one session per player at a time.

---

## Rewards

At session end, the server awards caught items directly to your inventory (or drops them at your feet if full). Each fish catch is also recorded to the persistent leaderboard database.

Vanilla Luck enchantments on your rod influence the treasure loot pool the server samples from.
