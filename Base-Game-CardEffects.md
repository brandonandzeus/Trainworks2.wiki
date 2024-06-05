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

## CardEffectHeal
  The most basic of CardEffects. Heals a Character.

  1. Heals for ParamInt
      * UseIntRange: False
      * ParamInt: Amount of healing
  2. Heals Random MinInt - MaxInt * Multiplier base healing [Bugged Doesn't disable itself in PreviewMode]
      * UseIntRange: True
      * ParamMinInt: Minimum Random Damage
      * ParamMaxInt: Maximum Random Damage
      * ParamMultiplier: Multiplier

## CardEffectRemoveStatusEffect
  Removes stacks of a **single** status effect.

  * ParamStatusEffects: **Must be size 1**. The status effect and number of stacks to remove.
  * [Optional] TargetCharacterSubtype: Can restrict targets to those having the subtype given. (Defaults to the None Subtype which matches all targets).