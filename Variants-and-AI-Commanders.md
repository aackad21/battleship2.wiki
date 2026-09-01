# Variants and AI Commanders

[[Home]] · [[Getting Started|Getting-Started]] · [[Classic vs Power|Classic-vs-Power]] · [[Abilities and Power-Ups|Abilities-and-Power-Ups]] · [[Strategy Guide|Strategy-Guide]]

Base mode, rule variant, and enemy commander are separate setup choices. Every listed variant works with either Classic or Power. Daily fixes its own configuration.

> **Classic rules** is the standard rule variant. It is separate from the **Classic** base mode and can also be played in Power mode.

Selections lock when battle begins.

## Rule variants

| Variant | Board and fleet | Turn and victory rules |
|---|---|---|
| **Classic rules** | 10×10; standard five-ship fleet | Each side fires one shot per turn. |
| **Salvo** | Standard board and fleet | Each side receives one shot per surviving ship at turn start. |
| **Rapid fire** | Standard board and fleet | Each side receives three shots per turn. |
| **One-shot** | Standard board and fleet | One hit immediately sinks the complete ship. |
| **Compact 8 × 8** | 8×8 with the standard fleet | One shot per side per turn. |
| **Armada fleet** | 10×10; standard fleet plus a two-section Patrol Boat | Six ships occupy 19 cells. |
| **Limited ammo** | Standard board and fleet | The player has 32 shots. Failing to destroy the fleet with the last round is an immediate loss. |

In Power mode, Salvo and Extra Shot add to the active quota, while Airstrike launches bonus attacks without consuming the quota already showing. Every attack still consumes Limited ammunition.

Stealth duration is measured in complete enemy turns, so a multi-shot volley consumes one Stealth turn rather than one per incoming shot.

## Enemy commanders

| Commander | Behaviour |
|---|---|
| **Random · Easy** | Chooses uniformly from unresolved cells without deliberately pursuing hits. |
| **Hunter · Medium** | Searches parity, tests orthogonal neighbors after a hit, then follows the discovered line. |
| **Probability · Hard** | Scores plausible placements for remaining ship sizes and fires at a highest-scoring cell. |
| **Aggressive · Hard** | Uses Hunter logic but favors central parity cells while searching. |
| **Deceptive · Hard** | Uses Hunter logic but alternates perimeter and diagonal pressure, then returns to parity. |

Every commander respects board size, fleet, quota, and resolved cells; updates after a ship sinks; and can revisit cells made unresolved by Repair or a defensive effect.

## Choosing a matchup

- Start with **Random** to learn placement and firing.
- Use **Hunter** for a predictable hunt-and-finish opponent.
- Use **Probability** for the strongest density search.
- Expect early center pressure from **Aggressive**.
- Expect edge and diagonal pressure from **Deceptive**.

See the [[Strategy Guide|Strategy-Guide]] for matchup tactics.