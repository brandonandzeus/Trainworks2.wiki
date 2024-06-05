# Base Game CardEffects Reference

## CardEffectAddTempSwapStats
  Applies a CardUpgrade to targets that swaps their Attack Damage (or Healing Amount) and Health.

## CardEffectAddStatusEffect
  Another basic CardEffect. Applies a status effect.

  1. Applies a status effect.
    * ParamStatusEffects: **Must be size 1**. Status Effect and number of stacks to apply
    * ParamInt: Percent Chance to apply status effect (100% if ParamInt = 0)
  2. Applies a random status effect from a list
    * ParamStatusEffects: **If size is > 1**.  The list of Status effects that can be applied at random. Each entry is equally likely.
    * ParamInt: Percent Chance to apply status effect (100% if ParamInt = 0)
  * [Optional] Multiply Status Effect Stacks added based on status effects (Must be used part of a CharacterTrigger)
      * UseStatusEffectStackMultipler: True
      * StatusEffectStackMultiplier: Status effect stacks applied are multiplied by the triggered Character's number of status effects stacks of the status provided.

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