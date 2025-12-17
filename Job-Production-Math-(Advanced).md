# Job Production Math (Advanced)

Job production in Bitlings is calculated using a layered multiplier system. This page explains **exactly how job output is determined** and why some Bitlings generate far more resources than others.

This information is primarily useful for mid- to late-game optimization.

---

## 1) Base Job Output

Each job site has a **base output per hour**.

Examples:
- Gym: 6 units/hour
- Quarry: 80 units/hour
- Forge: 120 units/hour
- Power Plant: 20 units/hour
- Sanctum: 0.25 units/hour

This base value is the starting point for all calculations.

---

## 2) Type Affinity Multiplier

Each job has **one correct Bitling type**.

| Worker Type | Multiplier |
|-----------|-----------|
| Correct type | **1.5×** |
| Neutral type | **1.0×** |
| Off type (very rare) | **0.9×** |

Examples:
- Fire working at Forge → 1.5×
- Water working at Forge → 1.0×
- Grass working at Quarry → 0.9×

> Most jobs only allow the correct type. Off-type penalties only apply where explicitly allowed.

---

## 3) Rarity Multiplier

Higher-rarity Bitlings produce more resources.

| Rarity | Multiplier |
|------|-----------|
| Common | 1.0× |
| Uncommon | 1.10× |
| Rare | 1.25× |
| Epic | 1.50× |
| Legendary | 1.80× |
| Mythic | **2.20×** |

Rarity scaling is one of the strongest long-term multipliers.

---

## 4) Evolution Stage Multiplier

Evolved Bitlings generate more output.

| Evolution Stage | Multiplier |
|--------------|-----------|
| Stage 1 | 1.0× |
| Stage 2 | 1.15× |
| Stage 3 | **1.35×** |

This stacks multiplicatively with rarity and type.

---

## 5) Full Production Formula

The simplified production formula:

