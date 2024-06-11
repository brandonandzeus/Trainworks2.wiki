# Base Game RoomModifiers

  * [RoomStateBuffModifier](#roomstatebuffmodifier)
  * [RoomStateDamageCostModifier](#roomstatedamagecostmodifier)
  * [RoomStateEnergyModifier](#roomstateenergymodifier)
  * [RoomStateFirstSpellCostModifier](#roomstatefirstspellcostmodifier)
  * [RoomStateFriendlyDamageMultiplierModifier](#roomstatefriendlydamagemultipliermodifier)
  * [RoomStateFriendlyDamagePerCorruptionModifier](#roomstatefriendlydamagepercorruptionmodifier)
  * [RoomStateHandSizeModifier](#roomstatehandsizemodifier)
  * [RoomStateHealCostModifier](#roomstatehealcostmodifier)
  * [RoomStateMagicalPowerModifier](#roomstatemagicalpowermodifier)
  * [RoomStateRegenModifier](#roomstateregenmodifier)
  * [RoomStateSelfDamagePerCorruptionModifier](#roomstateselfdamagepercorruptionmodifier)
  * [RoomStateSelfDamageWhenCorruptionModifier](#roomstateselfdamagewhencorruptionmodifier)
  * [RoomStateSpawnUnitOnUnitSpawnModifier](#roomstatespawnunitonunitspawnmodifier)
  * [RoomStateSpellCostModifier](#roomstatespellcostmodifier)
  * [RoomStateSpikesDamageModifier](#roomstatespikesdamagemodifier)
  * [RoomStateStatusEffectDamageModifier](#roomstatestatuseffectdamagemodifier)
  * [RoomStateStatusEffectOnSpawnModifier](#roomstatestatuseffectonspawnmodifier)
  * [RoomStateUnitCostModifier](#roomstateunitcostmodifier)

## RoomStateBuffModifier
Deranged Brute's special effect. Increases (or decreases) the amount of attack gained from rage.

* ParamInt: Rage buff modifier

## RoomStateDamageCostModifier
Tethy's Conduit spell upgrade effect. Increases (or reduces) the cost of Damage spells in hand. The exact effect is described as follows.

1. If the Card's Effects has any effect with CardEffectDamage.
2. If the Card has an upgrade with a CardTriggerEffect with Trigger being OnCast and the effects of that trigger is CardEffectDamage.
3. [???] So a card that Spawns a Monster. Which has a CharacterTrigger of type OnSpawn, for which has an effect that contains CardEffectAddStatusEffect which has to apply regen.

Will have their cost modified by the parameter.

* ParamInt: Cost modifier

## RoomStateEnergyModifier
Modifies the amount of ember the player has either increasing or decreasing.

* ParamInt: Energy modifier.

## RoomStateFirstSpellCostModifier
*Unused* Modifies the cost of the first Spell cast this turn.

* ParamInt: Cost modifier.

## RoomStateFriendlyDamageMultiplierModifier
## RoomStateFriendlyDamagePerCorruptionModifier
## RoomStateHandSizeModifier
## RoomStateHealCostModifier
## RoomStateMagicalPowerModifier
## RoomStateRegenModifier
## RoomStateSelfDamagePerCorruptionModifier
## RoomStateSelfDamageWhenCorruptionModifier
## RoomStateSpawnUnitOnUnitSpawnModifier
## RoomStateSpellCostModifier
## RoomStateSpikesDamageModifier
## RoomStateStatusEffectDamageModifier
## RoomStateStatusEffectOnSpawnModifier
## RoomStateUnitCostModifier