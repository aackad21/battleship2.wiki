# Development and Testing

Battleship: Fleet Command is a dependency-free browser game built with HTML, CSS, and native JavaScript modules.

- **Production:** [battleship2-xne9.vercel.app](https://battleship2-xne9.vercel.app)
- **Source:** [github.com/aackad21/battleship2](https://github.com/aackad21/battleship2)
- **Fleet Command merge:** [`99ca797`](https://github.com/aackad21/battleship2/commit/99ca797945227dd5ff86dbc37d127e68610b0fe1)
- **Latest release commit:** [`3aa72b5`](https://github.com/aackad21/battleship2/commit/3aa72b56874b1a8fd6341d66c71a43e70c8b603c) (drag-and-drop deployment)

## Run locally

No dependency installation or build step is required.

```bash
git clone https://github.com/aackad21/battleship2.git
cd battleship2
python3 -m http.server 8000
```

Open <http://localhost:8000/index.html>. The repository also provides `npm start`.

Do not open `index.html` directly from the filesystem; serve the repository so JavaScript modules load normally.

## Project layout

```text
index.html                    UI structure and dialogs
css/styles.css                responsive layout, themes, effects, animation
js/constants.js               modes, variants, fleets, configuration
js/board.js                   placement, shots, sinking, repair
js/ai.js                      five AI strategies
js/game.js                    phases, quotas, outcomes, events, stats
js/powers.js                  abilities, power-ups, defenses
js/profile.js                 records, achievements, Daily data, replay
js/audio.js                   sound pooling and mute persistence
js/main.js                    DOM wiring and presentation
tests/simulate.mjs            engine, variant, AI, integration checks
tests/powers.mjs              Power-mode checks
tests/profile.mjs             persistence, Daily, achievement, replay checks
tools/generate_ships.py       ship SVG generator
```

Release documentation:

- [README](https://github.com/aackad21/battleship2/blob/3aa72b56874b1a8fd6341d66c71a43e70c8b603c/README.md)
- [Testing guide](https://github.com/aackad21/battleship2/blob/3aa72b56874b1a8fd6341d66c71a43e70c8b603c/TESTING.md)
- [Black-box acceptance plan](https://github.com/aackad21/battleship2/blob/3aa72b56874b1a8fd6341d66c71a43e70c8b603c/docs/acceptance-test-plan.md)

## Automated checks

```bash
npm test
npm run test:engine
npm run test:powers
npm run test:profile
node --check js/main.js
git diff --check
```

| Suite | Main coverage |
|---|---|
| `tests/simulate.mjs` | Placement, boundaries, rules, 500 complete games, variants, commanders, turn quotas, ammunition loss, rendering/accessibility invariants |
| `tests/powers.mjs` | Abilities, rewards, scans, Repair, Airstrike chronology, Decoy, Stealth, and variant/ammunition interactions |
| `tests/profile.mjs` | Persistence, career totals, six achievements, 20-match history, Daily bests, deterministic PRNG, and replay frames |

The rendering group in `tests/simulate.mjs` asserts source and stylesheet invariants — pointer-event wiring, the carried hull's `position: fixed` / `pointer-events: none`, the `touch-action` opt-outs, and the one-shot post-drop click guard. These are static greps, so a passing suite is not evidence that a drag behaves correctly in a browser; deployment still needs the drag items in the acceptance gate below.

## Browser acceptance gate

At minimum, test:

- Classic and Power happy paths;
- all seven variants and five commanders;
- fleet victory, fleet defeat, and ammunition defeat;
- placement edges, overlap, overflow, corners, and repeated targets;
- drag deployment: the carried hull tracks the pointer, tints red over an illegal drop, keeps the grabbed section under the pointer when repositioning, rotates mid-drag, cancels on `Escape` or an off-board release, places exactly one ship per drop, and leaves click-to-place working on the very next click;
- rapid input and action double-activation;
- Restart during AI and result delays;
- repeated play and reload boundaries;
- every ability and power-up;
- Daily determinism, stats, history, achievements, cosmetics, and replay;
- keyboard-only flows;
- 1280, 1024, 768, 390, and 320 CSS-pixel layouts; and
- Console errors, warnings, unhandled rejections, and asset 404s.

Record the commit, browser/version, OS, viewport, device-pixel ratio, local time zone, server command, and starting storage state.

## Failure-first workflow

Report and prioritize a failure before changing code:

```text
ID / priority:
Environment:
Configuration:
Reproduction:
Expected:
Actual:
Frequency:
Evidence:
Likely root cause:
Regression test:
```

- **P0:** data/security problem, app cannot load, or gameplay cannot complete.
- **P1:** incorrect rules/winner, inaccessible primary flow, stale async state, severe clipping, replay/profile corruption, or uncaught exception.
- **P2:** incorrect secondary behavior with a workaround.
- **P3:** cosmetic or wording inconsistency.

After a fix, rerun the smallest reproduction, new regression, related suite, Classic smoke test, and relevant browser check.

## Release guardrails

- Classic remains free of Power effects.
- Base mode and variant remain separate.
- Daily remains Classic + Limited ammo + Probability.
- AI respects bounds, fleet, quota, and resolved cells.
- Power actions cannot bypass quotas, ammunition, or outcomes.
- Restart clears timers and Power state but retains the profile.
- Records remain browser-local.
- Ranked, private, and social systems remain out of scope.

## Testing deployment drag

Deployment drag is pointer-driven (`pointerdown`/`pointermove`/`pointerup`), not mouse-driven, so a browser test must genuinely hold the button across several moves; a synthesized click never exercises it. Assert on `.drag-ghost` (plus `.vertical` / `.invalid`), `body.dragging-ship`, `.ship-sprite.lifted`, and `.preview-valid` / `.preview-invalid` counts. Never infer that a drag worked from the final ship position alone: the previous hover-preview build also placed ships correctly.

A drop leaves a short one-shot guard on the cell it landed on so the compatibility `click` that may follow `pointerup` cannot place a second ship. The guard is scoped to that cell and consumed on first use, so it can never swallow a genuine click elsewhere.

## QA console surface

```js
battleship.game
battleship.settings
battleship.powerState
battleship.profile
battleship.restart()
```

The first four expose current state. `battleship.restart()` resets the active match without erasing the profile.

## Persistence keys

```text
battleship.profile
battleship:muted
```

## Related pages

- [[FAQ and Troubleshooting|FAQ-and-Troubleshooting]]
- [[Strategy Guide|Strategy-Guide]]
- [[Daily, Stats and Achievements|Daily-Stats-and-Achievements]]