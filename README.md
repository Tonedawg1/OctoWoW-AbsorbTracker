# AbsorbTracker

**[Download the latest release](https://github.com/Tonedawg1/OctoWoW-AbsorbTracker/releases/latest)**

**Power Word: Shield absorption tracking for OctoWoW (or native Vanilla 1.12.1 client).**

AbsorbTracker displays a movable HUD estimating how much damage your **Power Word: Shield** can still absorb. It learns damage patterns from combat over time, and the HUD disappears when the actual shield aura ends—not merely when an estimate reaches zero. This is essentially a recreation of a damage absorbtion weakaura as a standalone addon for OctoWoW, because we don't have normal weakauras available to us on the 1.12.1 client.

## Features

- Tracks Power Word: Shield on the player, including self-cast and external shields.
- Automatically learns damage profiles from combat to improve accuracy.
- Handles melee, ranged, direct spell and periodic damage.
- Movable HUD.
- Persistent PvE calibrations; but PvP calibration is session-only as to not make it become too big of a file.
- No additional DLLs or external dependencies.

## Installation

1. Download the latest `AbsorbTracker` addon ZIP (not the automatically generated source code archive) from the [Releases page](https://github.com/Tonedawg1/OctoWoW-AbsorbTracker/releases/latest) and extract it.
2. Copy the included AbsorbTracker folder into your WoW Interface/AddOns directory.
3. Enable the addon at character selection and log in.

When updating, retain your SavedVariables to preserve calibration and HUD settings.

## Commands

| Command | Purpose |
| --- | --- |
| /at help | List commands |
| /at unlock | Reposition HUD |
| /at lock | Lock HUD |
| /at resetpos | Restore default position |
| /at status | Inspect active shield |
| /at calibration | Show calibration summaries |
| /at debug on | Enable diagnostics |
| /at debug off | Disable diagnostics |

## HUD Color Customization

AbsorbTracker includes seven selectable HUD colors.
Color changes take effect immediately and are automatically
saved between sessions.

| Command | Color |
|---|---|
| `/at color orange` | Orange (Default) |
| `/at color blue` | Light Blue |
| `/at color green` | Green |
| `/at color red` | Red |
| `/at color purple` | Purple |
| `/at color white` | White |
| `/at color yellow` | Yellow |
| `/at colors` | List available colors and current selection |

Color customization is purely cosmetic and does not affect
absorption tracking, damage estimation, or calibration.

## How the shield estimates work

Fully absorbed hits provide no numeric absorbed amount in the native combat log for the older clients (such as client 1.12.1 that octowow/twow play on). So AbsorbTracker estimates the amount of damage taken during an absorption by making learned attacker profiles for enemies, and has fallback heuristics in place for new enemies until more information is known. Essentially the addon is making educated guesses based on information that's available to us, and accuracy increases over time. Power Word: Shield's given to you from another player can also be tracked but the rank is inferred based on both player's levels (automatic downranks taken into consideration). 

## Known limitations

- The Power Word: Shield HUD is only for the player (you). You can't shield another target and see a readout for them.
- Estimates can differ from actual absorption, particularly for unfamiliar attackers and external shields.
- Identical enemies and ambiguous combat messages can limit precision.
- Endgame raids and large-scale PvP have not been extensively tested.
- Requires English combat messages.
