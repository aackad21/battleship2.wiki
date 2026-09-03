# FAQ and Troubleshooting

Play the current release at **[battleship2-xne9.vercel.app](https://battleship2-xne9.vercel.app)**.

> Two Vercel projects deploy this repository, so `battleship2-gray.vercel.app` currently serves the same build. `battleship2-xne9.vercel.app` is the canonical address used across the repository and this wiki; the duplicate is being retired.

## Why can’t I select Power mode?

Mode settings can only be changed during fleet setup.

1. Open the [current production game](https://battleship2-xne9.vercel.app).
2. Select **Restart** if a match is already underway.
3. Exit the Daily operation if it is active.
4. Select **Power** before deploying the fleet.
5. Deploy every required ship or select **Randomize**.
6. Select **Start battle**.

The Power panel appears during setup, but its actions remain disabled until the battle begins and it is your turn.

Daily operations intentionally force **Classic + Limited ammo + Probability**. Power mode is unavailable until you exit Daily.

## Why is a ship ability disabled?

A ship ability is available only when:

- the match is in Power mode;
- the battle has started;
- it is your turn and no enemy action is resolving;
- the associated ship is still afloat; and
- that ship’s one ability charge has not already been used.

**Battleship Salvo** also needs unused ammunition capacity. In Limited ammo, it cannot add shots beyond the remaining allowance.

## Why are all my power-ups at zero?

Power-ups are earned during a Power battle; none are provided at the start. You receive the next reward for every three confirmed hits and every enemy ship sunk.

The rotation is **Radar Scan → Airstrike → Repair → Decoy → Extra Shot**, then repeats. A sinking hit can satisfy both a three-hit threshold and the ship-sink reward.

## Why is a power-up disabled even though I own one?

All power-ups require your active turn. Some have additional rules:

- **Repair** requires a damaged section on an unsunk ship.
- **Decoy** cannot be armed again while one is already waiting to block a hit.
- **Extra Shot** needs spare ammunition capacity.
- **Airstrike** needs spare ammunition and at least one unresolved cell in its cross.

Radar Scan and Airstrike are targeted actions: select the action, then choose a cell in enemy waters. Carrier Recon, Cruiser Radar, and Destroyer Sonar work the same way. Press **Escape** to cancel.

## Why can’t I change the mode, variant, or commander?

Mission settings lock when battle begins. Select **Restart** to return to setup, then choose new settings. Restart clears the active match but retains career records and cosmetics.

## Why is Start battle disabled?

The complete fleet must be legally deployed:

- Standard: five ships occupying 17 cells.
- Armada: six ships occupying 19 cells.

Ships may touch, but cannot overlap or extend beyond the board. Select **Randomize** for an immediate legal deployment.

## Why won’t my ship drop where I want it?

A carried hull is placed only where the whole ship fits legally. While dragging, the hull tints red and the destination coordinates highlight as invalid whenever the ship would overlap another ship or run off the board — releasing there leaves the fleet unchanged, as does releasing away from the board or pressing `Escape`.

When repositioning a placed ship, the section you grabbed stays under the pointer, so the hull may extend further back than expected: grab the Carrier by its third section, release on C2, and it occupies A2 to E2. Rotate first with `R` if the ship needs the other orientation; rotation works mid-drag.

## The card with my scan result disappeared

Ability and power-up results appear on a translucent heads-up card over the board and also as a permanent Combat Log line, so scroll the log to re-read anything the card already faded out. Cards expire after a few seconds by design, show at most three at a time, and are cleared when you Restart or start a new match.

## Why can’t I fire?

Enemy cells are unavailable during setup, the computer’s turn, action resolution, and after the match ends. A normal shot also cannot target an already-resolved cell. Rapid clicks are guarded so they cannot create duplicate shots or bypass the turn quota.

## Why does Daily lock my settings?

Daily is a deterministic local-calendar challenge using:

- Classic mode;
- Limited ammo;
- Probability commander; and
- the same date-seeded enemy fleet and AI sequence for that local date.

Randomizing your own fleet does not change the day’s opponent. Exit Daily during setup to restore ordinary controls.

## Where are my records stored?

Career totals, achievements, history, Daily records, cosmetics, and sound preference are stored locally in the browser. There is no online account or cloud synchronization.

Records may appear missing if you use another browser/device, browse privately, clear site data, or switch deployment hostnames. The profile retains up to 20 matches; the dashboard shows eight. If storage is unavailable, play continues with temporary in-memory data.

## Why is Replay disabled?

Replay is available only during setup and after at least one completed match. Finish a match, choose **Play again**, then review the latest or an older stored battle.

## Why is there no sound?

Check **Sound: On/Off**. Browsers may block audio until the first user gesture, so activate any game control and try again. Sound preference is stored locally for that deployment hostname.

## How do I reset local progress?

This permanently removes the profile and sound preference for the current game hostname:

```js
localStorage.removeItem('battleship.profile');
localStorage.removeItem('battleship:muted');
location.reload();
```

**Restart** and **Play again** do not erase career data.

## Dragging scrolls the page on my phone instead of moving the ship

Deployment uses pointer events, so touch dragging is supported and the ship tray and your board suppress touch scrolling during setup. If a drag still scrolls, the page is likely running an older cached build — reload with the cache bypassed.

## The layout looks wrong on my phone

The release was tested without horizontal overflow at 320, 390, 768, 1024, and 1280 CSS pixels. Confirm you are using the [current production game](https://battleship2-xne9.vercel.app), reload, and restore default browser zoom.

## How should I report a bug?

[Open a GitHub issue](https://github.com/aackad21/battleship2/issues/new) with:

- browser/version, operating system, viewport, local date/time zone, and game URL;
- storage state, mode, variant, commander, and Daily state;
- exact numbered reproduction steps;
- expected and actual behavior;
- frequency, such as `3/3 attempts`;
- screenshots or video; and
- relevant Console or Network output.

## Related pages

- [[Getting Started|Getting-Started]]
- [[Classic vs Power|Classic-vs-Power]]
- [[Abilities and Power-Ups|Abilities-and-Power-Ups]]
- [[Variants and AI Commanders|Variants-and-AI-Commanders]]
- [[Daily, Stats and Achievements|Daily-Stats-and-Achievements]]
- [[Strategy Guide|Strategy-Guide]]
- [[Development and Testing|Development-and-Testing]]