# Battle Timing & Stacking Rules

## Battle Start Effects
Some titles pre-bake effects when battle begins:
- BattleStartFlat (flat stat for a number of turns)
- BattleStartShield (shield based on Max HP)

These are initialized on battle start. :contentReference[oaicite:20]{index=20}

## Turn-Based Stacking
TurnBooster stacks increase as turns advance and apply multiplicatively based on stacks (up to max). :contentReference[oaicite:21]{index=21}

## Event-Based Stacking
EventStacks increase when triggers occur (OnHitTaken / OnAttack / OnCrit). :contentReference[oaicite:22]{index=22}  
Stacks may also decay each turn depending on the Title settings. :contentReference[oaicite:23]{index=23}

## Clutch Threshold
Clutch titles apply only when HP% is at/below the configured threshold. :contentReference[oaicite:24]{index=24}
