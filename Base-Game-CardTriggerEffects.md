# Base Game CardTriggerEffect subclasses

  * [CardTriggerBuffEffect](#cardtriggerbuffeffect)
  * [CardTriggerEffectBuffCharacterDamage](#cardtriggereffectbuffcharacterdamage)
  * [CardTriggerEffectBuffCharacterMaxHP](#cardtriggereffectbuffcharactermaxhp)
  * [CardTriggerEffectBuffSpellDamage](#cardtriggereffectbuffspelldamage)
  * [CardTriggerEffectDrawAdditionalNextTurn](#cardtriggereffectdrawadditionalnextturn)
  * [CardTriggerEffectGainEnergyNextTurn](#cardtriggereffectgainenergynextturn)

## CardTriggerBuffEffect
*This appears to be unused and has a bug* This effect appears to allow you to modify a CardEFfect (in CardData.Effects) when the card is played. The only modification that can be done is to ParamInt or ParamMinInt/ParamMaxInt.

The bug is that at the end of the battle, CardState.ResetEffects can potentially reorder the effects within a card if PersistenceMode is set to SingleBattle. The bug does not happen if the Card only has one effect.

Note that the CardEffectBase subclass is completely reset when CardState.ResetEffects is called so if you have any lingering data within the class it will be reset with a new instance.

* BuffEffectType: Type any CardEffect within CardData.Effects that match this class will be modified.
* ParamInt: Amount to Adjust by.

## CardTriggerEffectBuffCharacterDamage
## CardTriggerEffectBuffCharacterMaxHP
## CardTriggerEffectBuffSpellDamage
## CardTriggerEffectDrawAdditionalNextTurn
## CardTriggerEffectGainEnergyNextTurn