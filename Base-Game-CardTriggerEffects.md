# Base Game CardTriggerEffect subclasses

  * [CardTriggerBuffEffect](#cardtriggerbuffeffect)
  * [CardTriggerEffectBuffCharacterDamage](#cardtriggereffectbuffcharacterdamage)
  * [CardTriggerEffectBuffCharacterMaxHP](#cardtriggereffectbuffcharactermaxhp)
  * [CardTriggerEffectBuffSpellDamage](#cardtriggereffectbuffspelldamage)
  * [CardTriggerEffectDrawAdditionalNextTurn](#cardtriggereffectdrawadditionalnextturn)
  * [CardTriggerEffectGainEnergyNextTurn](#cardtriggereffectgainenergynextturn)
  * [CardTriggerUpgradeEffect](#cardtriggerupgradeeffect)

These effects generally apply Permanent upgrades to cards. There is a parameter to restrict the upgrades to a SingleBattle, however, it doesn't generally work across these effect classes. I will make note of which ones work and which don't.

Another note you can't mix and match the PersistenceMode across trigger effects. You can't have a card with a TriggerEffect that is SingleRun and another that is SingleBattle since all of the trigger effects modify the Permanent CardStateModifiers object (CardState.cardModifiers) (this is likely a bug).

## CardTriggerBuffEffect
*This appears to be unused and has a bug* This effect appears to allow you to modify a CardEFfect (in CardData.Effects) when the card is played. The only modification that can be done is to ParamInt or ParamMinInt/ParamMaxInt.

The bug is that at the end of the battle, CardState.ResetEffects can potentially reorder the effects within a card if PersistenceMode is set to SingleBattle. The bug does not happen if the Card only has one effect.

Note that the CardEffectBase subclass is completely reset when CardState.ResetEffects is called so if you have any lingering data within the class it will be reset with a new instance.

  * BuffEffectType: Type any CardEffect within CardData.Effects that match this class will be modified.
  * ParamInt: Amount to Adjust by.

## CardTriggerEffectBuffCharacterDamage
This effect applies a damage upgrade to a card and its spawned monster. The upgrade can be temporary lasting a single battle or permanently.

  * ParamInt: Amount of attack damage to add (or subtract).

## CardTriggerEffectBuffCharacterMaxHP

## CardTriggerEffectBuffSpellDamage
This effect applies a damage upgrade to a spell card. The only difference between this and BuffCharacterDamage is that it doesn't check for and apply the  buff to a spawned monster.

  * ParamInt: Amount of spell damage to add (or subtract).

## CardTriggerEffectDrawAdditionalNextTurn
## CardTriggerEffectGainEnergyNextTurn

## CardTriggerUpgradeEffect
*This appears to be unused and has a bug* Applies an upgrade to a Card and if it is a Monster Card also applies the upgrade to all instances of the Monster that have been spawned by the card. The Upgrade appears to be permanent regardless of the PersistenceMode (the bug). PersistenceMode.SingleBattle is ignored here as the upgrade is applied to the permanent CardStateModifiers (CardState.cardModifiers) which isn't cleared.

If you need to apply an upgrade that lasts a single battle then one of the CardEffectAddTempCardUpgradeToXXX can be used.

This Trigger effect is useful if you only need to upgrade the Card that triggered this effect, permanently.

  * ParamUpgrade: CardUpgrade to apply.