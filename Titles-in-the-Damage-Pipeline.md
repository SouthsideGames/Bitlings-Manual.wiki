# Titles in the Damage Pipeline

Titles can change damage in multiple ways.

## Incoming Damage Filter
DamageFilter titles can:
- Reduce damage by a flat amount
- Reduce remaining damage by a % multiplier
- Prevent critical hits entirely :contentReference[oaicite:25]{index=25}

## Incoming Type Effectiveness Control
Two mechanisms can affect incoming type effectiveness:
- EffectivenessNullify: multiply incoming effectiveness (0 can nullify type advantage) :contentReference[oaicite:26]{index=26}
- TypeResist: apply an additional multiplier for specific incoming attack types :contentReference[oaicite:27]{index=27}

## Outgoing Effectiveness Modifiers
EffectivenessMod can modify outgoing effectiveness:
- Multiply mode scales existing effectiveness
- Add mode adds a flat value :contentReference[oaicite:28]{index=28}
