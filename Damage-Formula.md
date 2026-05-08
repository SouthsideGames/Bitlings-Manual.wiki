This page explains how damage is calculated in battle, including how type effectiveness, critical hits, and Defense interact with each other.

## Overview

Damage in Bitlings goes through several stages before a final value is applied to the target.

Understanding how each stage works helps players build teams that deal more damage, take less damage, or both.

## How Damage Is Calculated

When a Bitling attacks, damage is calculated in the following order:

1. The attacker's damage value is multiplied by the type effectiveness modifier
2. If the hit is a critical hit, the result is multiplied by the critical hit multiplier
3. The pre-mitigation damage is reduced by a factor based on the defender's Defense stat
4. The final result is rounded to a whole number with a minimum value of 1

Damage is never reduced to zero. Every hit deals at least 1 damage regardless of Defense.

## Type Effectiveness

Type effectiveness modifies how much damage is dealt based on the attacker's type against the defender's type.

See the Type Effectiveness page for the full matchup chart.

The minimum effectiveness multiplier is 0.25. No matchup results in less than 25 percent of normal damage.

## Critical Hits

Critical hits multiply damage by the critical hit multiplier before Defense is applied.

Rock-type Bitlings cannot be critically hit. All other types can be critted normally.

See the Critical Hits page for details on how critical hit chance works.

## Defense and Mitigation

Defense reduces incoming damage using a diminishing returns formula.

Higher Defense reduces more damage, but each additional point of Defense is less effective than the last.

| Defense value | Damage received as percentage |
| --- | --- |
| 0 | 100 percent |
| 25 | 80 percent |
| 50 | 67 percent |
| 100 | 50 percent |
| 200 | 33 percent |
| 400 | 20 percent |

There is no Defense cap. Very high Defense values provide strong protection but cannot reduce damage to zero.

## Key Mechanics

- Damage always has a minimum of 1
- Type effectiveness is applied before Defense mitigation
- Critical hits are also applied before Defense mitigation
- Rock types cannot be critically hit
- The minimum type effectiveness multiplier is 0.25

## Related Pages

- Advanced Damage Mitigation
- Type Effectiveness
- Critical Hits
- Status Effects
- Stat Scaling