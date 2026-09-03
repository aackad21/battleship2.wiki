# Abilities and Power-Ups

[[Home]] · [[Getting Started|Getting-Started]] · [[Classic vs Power|Classic-vs-Power]] · [[Variants and AI Commanders|Variants-and-AI-Commanders]] · [[Strategy Guide|Strategy-Guide]]

Power mode adds match-scoped ship abilities and earned power-ups without changing the basic placement, turn, or victory rules.

## Enabling tactical systems

1. Select **Power** during Mission setup.
2. Deploy the complete fleet.
3. Select **Start battle**.

Abilities remain disabled during setup and enemy turns. Mode selection locks after battle begins. Daily always uses Classic mode, so tactical systems are unavailable there.

Each ship begins a Power match with one ability charge. An unused ability becomes unavailable if its ship sinks. Abilities and inventory reset on Restart or Play again.

Targeted actions use two steps: select the action, then select a cell in enemy waters. Select the same action again—or press <kbd>Esc</kbd>—to cancel.

## Reading results

Every ability, power-up, and earned reward reports twice: as a Combat Log line, and as a translucent heads-up card over the board so a scan result is not buried in the log. Earned power-ups use a gold card that names the reward and why it was granted.

The cards fade on their own after a few seconds, at most three show at once, and they never block a click on the grid beneath them. Restart and Play again clear them.

## Ship abilities

| Ship | Ability | Exact effect |
|---|---|---|
| Carrier | **Recon** | Select any cell in a row. Reports how many unhit enemy ship sections remain in that full row. |
| Battleship | **Salvo** | Adds up to two shots to the current turn without exceeding remaining Limited ammunition. |
| Cruiser | **Radar** | Scans a 5×5 area centered on the selected cell and reports unhit contacts. Clips at edges. |
| Submarine | **Stealth** | Protects the Submarine from hits for the next two complete enemy turns. |
| Destroyer | **Sonar** | Scans a 3×3 area centered on the selected cell and reports unhit contacts. Clips at edges. |

Scan results count unhit occupied sections, not distinct ships, and never reveal exact contact cells.

Stealth applies only to the Submarine. A protected hit causes no damage and can be targeted again later.

## Earning power-ups

A power-up is awarded:

- at 3, 6, 9, and every subsequent multiple of three confirmed player hits; and
- whenever the player sinks an enemy ship.

Awards repeat in this order:

1. Radar Scan
2. Airstrike
3. Repair
4. Decoy
5. Extra Shot

A hit that reaches a three-hit threshold and sinks a ship earns two consecutive rewards. Inventory can hold multiple copies. In One-shot, automatically completed sections do not count as separate hit events.

## Power-ups

| Power-up | Exact effect |
|---|---|
| **Radar Scan** | Scans a selected 3×3 area and reports unhit enemy ship sections. |
| **Airstrike** | Attacks the selected cell and its four orthogonal neighbors. Off-board and resolved cells are skipped. Each launched attack counts as a shot and consumes Limited ammunition. |
| **Repair** | Restores one damaged section of the most-damaged unsunk friendly ship. The restored cell can be targeted again. |
| **Decoy** | Converts the next enemy hit—not merely the next shot—into a miss. Ordinary misses do not consume it. |
| **Extra Shot** | Adds one shot to the current turn, subject to remaining Limited ammunition. |

If Decoy and Stealth are both active when the Submarine is targeted, Decoy blocks the hit first and Stealth remains active.

## Why is an action disabled?

An action is unavailable when:

- battle has not started or it is not the player’s turn;
- Classic or Daily mode is active;
- its charge was used;
- the ability’s ship sank;
- power-up inventory is zero;
- Repair has no damaged unsunk ship;
- Decoy is already armed; or
- Salvo, Extra Shot, or Airstrike has no remaining ammunition capacity.

Ship-ability use accumulates toward **Full Arsenal**. See [[Daily, Stats and Achievements|Daily-Stats-and-Achievements]].