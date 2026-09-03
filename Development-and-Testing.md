# Development and Testing

Battleship: Fleet Command is a dependency-free browser game built with HTML, CSS, and native JavaScript modules.

- **Production:** [battleship2-xne9.vercel.app](https://battleship2-xne9.vercel.app)
- **Source:** [github.com/aackad21/battleship2](https://github.com/aackad21/battleship2)
- **Fleet Command merge:** [`99ca797`](https://github.com/aackad21/battleship2/commit/99ca797945227dd5ff86dbc37d127e68610b0fe1)
- **Latest release commit:** [`f932d8b`](https://github.com/aackad21/battleship2/commit/f932d8b) (v1.0.0 groundwork: GitHub Actions CI, MIT license, changelog, rewritten README, settings documentation)
- **Version:** `1.0.0`, tracked in [`CHANGELOG.md`](https://github.com/aackad21/battleship2/blob/master/CHANGELOG.md)
- **CI:** the `CI` workflow (`.github/workflows/ci.yml`, job `test`) runs `npm test`, a `node --check` pass over every module, and `git diff --check` on every push and pull request
- **Debug report:** [`TESTING.md`](https://github.com/aackad21/battleship2/blob/master/TESTING.md) holds the defect register, the standard entry format, and the validation state of every fix.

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

- [README](https://github.com/aackad21/battleship2/blob/master/README.md)
- [Debug and testing report](https://github.com/aackad21/battleship2/blob/master/TESTING.md)
- [Black-box acceptance plan](https://github.com/aackad21/battleship2/blob/master/docs/acceptance-test-plan.md)

## Validated fixes

Every defect raised against this build, and how its fix is protected today. "Browser-validated" means the fixed behavior was retested through the UI on the listed commit; "statically guarded" means only a Node/source assertion covers it. Full entries — reproduction, expected, actual, root cause, fix, regression, validation — are in the [debug report](https://github.com/aackad21/battleship2/blob/master/TESTING.md).

| ID | Priority | Defect | Fix | Validation |
|---|---|---|---|---|
| P-01 | P3 | Clipped Radar/Sonar scans reported the nominal sector size | [#2](https://github.com/aackad21/battleship2/pull/2) | Browser-validated on `0c10f4f`; label asserted in `tests/powers.mjs` |
| D-01 | P2 | First board click after a drag drop was swallowed | [#3](https://github.com/aackad21/battleship2/pull/3) | Browser-validated on `3aa72b5` at 1280×800 and 390×844; guard asserted in `tests/simulate.mjs` |
| H-01 | P1 | Hit/miss markers painted below ship sprites | Classic baseline | Browser-validated; layer order statically guarded |
| H-02 | P2 | Missing favicon produced a `/favicon.ico` 404 | Classic baseline | Browser-validated; every run re-asserts zero asset 404s |
| H-03 | — | Rapid clicking suspected to grant two turns | No change needed | Not a defect: the phase/busy guard rejects a click burst |
| F-01 | P1 | Delayed result overlay could appear after Restart | `99ca797` | Browser-validated on `99ca797` |
| F-02 | P1 | Ship selection was not keyboard-accessible | `99ca797` | Browser-validated on `99ca797` via keyboard-only deployment |
| F-03 | P1 | 320 px layout overflowed horizontally | `99ca797` | Browser-validated on `99ca797` (`scrollWidth === clientWidth` at 320/390/768/1024 px) |
| F-04 | P2 | Enemy cells were focusable during setup | `99ca797` | Statically guarded only; focus order not re-enumerated since |

No defect in the register is currently open.

## Automated checks

```bash
npm test
npm run test:engine
npm run test:powers
npm run test:profile
node --check js/main.js
git diff --check
```

The same commands run in GitHub Actions on every push and pull request; see the [CI workflow runs](https://github.com/aackad21/battleship2/actions/workflows/ci.yml).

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
- every ability and power-up, including its heads-up card;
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

## Testing the heads-up cards

Ability and power-up results raise a transient card in `#hud-feed` in addition to the combat-log entry. Assert on `.hud-card` (plus `.reward` for an earned power-up) and its `.hud-title` / `.hud-detail` text, and check that the card text agrees with the log and with the fleet oracle.

The feed is `position: fixed` and `pointer-events: none`, so a card must never intercept a grid click; the cards expire on their own, cap at three at a time, and are cleared by Restart and Play again. The result dialog and the replay dialog both draw above the feed. Replay is disabled during a battle and the feed is cleared on returning to setup, so a card and the replay dialog cannot legitimately overlap through the UI — that layering can only be checked with an injected card.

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