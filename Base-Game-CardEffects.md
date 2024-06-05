# Base Game CardEffects Reference

## CardEffectDamage
  The most basic of CardEffects. Deals damage.

  1. Deals ParamInt base damage
      * UseIntRange: False
      * ParamInt: Amount of damage
  2. Deals Random MinInt - MaxInt * Multiplier base Damage [Bugged Doesn't disable itself in PreviewMode]
      * UseIntRange: True
      * ParamMinInt: Minimum Random Damage
      * ParamMaxInt: Maximum Random Damage
      * ParamMultiplier: Multiplier
  * [Optional] Multiply Base Damage based on status effects (Must be used part of a CharacterTrigger)
      * UseStatusEffectStackMultipler: True
      * StatusEffectStackMultiplier: Base Damage is multiplied by the triggered Character's number of status effects stacks of the status provided.