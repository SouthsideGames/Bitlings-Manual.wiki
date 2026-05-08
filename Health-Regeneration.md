Bitlings recover HP automatically over real time, both while the app is open and while the player is away.

## Overview

Passive health regeneration runs continuously in the background.

Every Bitling that is not at full HP slowly recovers over time without any player input. This ensures that teams recover between sessions naturally, reducing the need to rely on the Clinic for routine healing.

## How Regen Works

Regeneration accumulates based on real-world time elapsed.

The default recovery rate is 6 HP per real-world hour. Some Bitlings may have a higher regeneration rate defined by their species, which can be checked in the Directory.

When the app is open, regen ticks every 30 seconds. When the player returns after time away, offline regen is calculated and applied automatically when the game loads.

## Full HP Behavior

Regen pauses once a Bitling reaches full HP.

The internal timer does not continue accumulating while a Bitling is at maximum HP. Monsters do not store extra regen to apply after taking damage in a future battle.

## Passive Regen vs the Clinic

Passive regen and the Clinic operate independently of each other.

- Passive regen works automatically at a steady rate over time
- The Clinic provides on-demand healing using Wellness Vouchers

For light damage between battles, passive regen is usually sufficient on its own. For heavy damage that would take many hours to recover naturally, the Clinic is more efficient.

## Key Mechanics

- Default regen rate is 6 HP per real-world hour
- Regen applies offline and is calculated when the game is opened
- Regen pauses when a Bitling is at full HP
- Individual species may have different regen rates

## Related Pages

- Clinic
- Resources
- Jobs
- Encounters