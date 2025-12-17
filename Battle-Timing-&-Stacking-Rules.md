# Battle Timing & Stacking Rules

## Battle Start Effects
Some titles pre-bake effects when battle begins:
- BattleStartFlat (flat stat for a number of turns)
- BattleStartShield (shield based on Max HP)

These are initialized on battle start.

## Turn-Based Stacking
TurnBooster stacks increase as turns advance and apply multiplicatively based on stacks (up to max). 

## Event-Based Stacking
EventStacks increase when triggers occur (OnHitTaken / OnAttack / OnCrit). 
Stacks may also decay each turn depending on the Title settings. 

## Clutch Threshold
Clutch titles apply only when HP% is at/below the configured threshold. 
