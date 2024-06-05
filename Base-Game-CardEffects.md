# Base Game CardEffects Reference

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

## CardEffectAddTempCardUpgradeToNextDrawnCard
 A card effect that applies a CardUpgrade to the next drawn card. This effect must be paired with CardEffectDrawType or a similar card effect which draws cards.

 * ParamCardUpgradeData: Card Upgrade to apply.

## CardEffectAddTempCardUpgradeToUnits
  A Basic card effect that applies a CardUpgrade to Units. The CardUpgrade lasts the rest of battle.

  * ParamCardUpgradeData: Card Upgrade to apply. (Note that the integral fields and StatusEffectUpgrades should only be set).
    That is BonusDamage, BonusHP, CostReduction, XCostReduction, BonusHeal, BonusSize, and StatusEffectUpgrades.
    Specifically for this effect during combat, applying an upgrade with any other parameters set will break the game as those fields (ex. CharacterTriggers) aren't cached. A CustomEffect that sets ApplyInPreviewMode = false and applies the upgrade can be a workaround.

## CardEffectAddTempSwapStats
  Applies a CardUpgrade to targets that swaps their Attack Damage (or Healing Amount) and Health.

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

## CardEffectSpawnMonster
  Spawns a monster. If used as a Card's Effect it marks the card as a Monster Spawner Card.
  If present in a Character's Triggers the Monsters spawned will be given the Cardless status effect.
  If TargetMode set to DropTargetCharacter will spawn the Character in the front of the room unless this effect is in an Extinguish trigger in which case it will spawn in the same location as the Character dying.

  * ParamCharacterData: CharacterData to spawn.
  * ParamAdditionalCharacterData: Another CharacterData to spawn.
  * ParamInt: Number of the units specified to summon.
  * ParamBool: If true Do not copy the Card's upgrades onto spawned units (Bog Chrysalis / Legion of Wax Essence spawns a basic unit). If false Do copy the Card's upgrades onto spawned units (ex. Bog Chrysalis Hatch / Legion of Wax Extinguish). 