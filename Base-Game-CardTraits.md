# Base Game CardTraits

  * [CardTraitAllowUpgradeOnCardType](#cardtraitallowupgradeoncardtype)
  * [CardTraitCopyOnPlay](#cardtraitcopyonplay)
  * [CardTraitCorruptRestricted](#cardtraitcorruptrestricted)
  * [CardTraitCorruptState](#cardtraitcorruptstate)
  * [CardTraitCostReduceCharactersInTowerState](#cardtraitcostreducecharactersintowerstate)
  * [CardTraitExhaustState](#cardtraitexhauststate)
  * [CardTraitFreeze](#cardtraitfreeze)
  * [CardTraitIgnoreArmor](#cardtraitignorearmor)
  * [CardTraitIntrinsicState](#cardtraitintrinsicstate)
  * [CardTraitJuice](#cardtraitjuice)
  * [CardTraitLevelMonsterState](#cardtraitlevelmonsterstate)
  * [CardTraitLimitedRange](#cardtraitlimitedrange)
  * [CardTraitMagneticState](#cardtraitmagneticstate)
  * [CardTraitMultiplyDamageStatusEffectState](#cardtraitmultiplydamagestatuseffectstate)
  * [CardTraitPermafrost](#cardtraitpermafrost)
  * [CardTraitRetain](#cardtraitretain)
  * [CardTraitScalingAddCards](#cardtraitscalingaddcards)
  * [CardTraitScalingAddDamage](#cardtraitscalingadddamage)
  * [CardTraitScalingAddEnergy](#cardtraitscalingaddenergy)
  * [CardTraitScalingAddStatusEffect](#cardtraitscalingaddstatuseffect)
  * [CardTraitScalingBuffDamage](#cardtraitscalingbuffdamage)
  * [CardTraitScalingByConsumedTempCardUpgradeToCard](#cardtraitscalingbyconsumedtempcardupgradetocard)
  * [CardTraitScalingFeederRules](#cardtraitscalingfeederrules)
  * [CardTraitScalingHeal](#cardtraitscalingheal)
  * [CardTraitScalingHealTrain](#cardtraitscalinghealtrain)
  * [CardTraitScalingReduceCost](#cardtraitscalingreducecost)
  * [CardTraitScalingReturnConsumedCards](#cardtraitscalingreturnconsumedcards)
  * [CardTraitScalingRewardGold](#cardtraitscalingrewardgold)
  * [CardTraitScalingTempCardUpgradeToCard](#cardtraitscalingtempcardupgradetocard)
  * [CardTraitScalingUpgradeUnitAttack](#cardtraitscalingupgradeunitattack)
  * [CardTraitScalingUpgradeUnitHealth](#cardtraitscalingupgradeunithealth)
  * [CardTraitScalingUpgradeUnitSize](#cardtraitscalingupgradeunitsize)
  * [CardTraitScalingUpgradeUnitStatusEffect](#cardtraitscalingupgradeunitstatuseffect)
  * [CardTraitSelfPurge](#cardtraitselfpurge)
  * [CardTraitShowCardTargets](#cardtraitshowcardtargets)
  * [CardTraitSpellAffinity](#cardtraitspellaffinity)
  * [CardTraitStrongerMagicPower](#cardtraitstrongermagicpower)
  * [CardTraitTreasure](#cardtraittreasure)
  * [CardTraitUnplayable](#cardtraitunplayable)
  * [CardTraitUnpurgable](#cardtraitunpurgable)


## CardTraitAllowUpgradeOnCardType
Allows the card to only upgrade cards matching a type. (Though with CardUpgradeMaskData filters I don't see the need for this).

* ParamCardType: Can only be set to Monster or Spell.

## CardTraitCopyOnPlay
AKA Spellchain. Though not reusable since the TooltipText isn't overridable (Will always say +1 ember and Purge)

In a general sense, this Trait causes the card to generate copies of itself when played potentially applying a CardUpgrade to the generated cards.

This trait is best used with StackMode.ParamInt

* ParamInt: Number of copies.
* ParamCardUpgradeData: Optional upgrade to apply.

## CardTraitCorruptRestricted
Extract

This trait prevents the card from being played unless the Charged Echoes on the floor is above a threshold.
After being played the trait removes the amount of Charged Echoes from the floor.

* ParamInt: Number of Charged Echoes required.

## CardTraitCorruptState
Infused.

## CardTraitCostReduceCharactersInTowerState
Consumer of Crowns special card ability.

Specifically what this does is modify the cost of the card depending on the number of **Monster** subtypes that exist on the train (not on the current floor). It then multiples that number by a multiplier and that is the cost reduction.

* ParamInt: Multiplier. (Can be negative to increase cost).
* ParamSubtype: Subtype.

## CardTraitExhaustState
Consume, when played the card goes to the Consume pile.

## CardTraitFreeze
**TEMPORARY**
Frozen the card stays in your hand at the end of the turn. It removes itself from the card when played.

## CardTraitIgnoreArmor
Piercing damage from this card ignores armor, damage shield, and spell shield.

## CardTraitIntrinsicState
This trait is the Intrinsic effect. The card will appear in hand at the start of battle (up to Max hand size).

## CardTraitJuice
This trait is the Doublestack effect. 

No parameters, the status effect doubling is hardcoded into the trait.

## CardTraitLevelMonsterState
Unused and does nothing. This seems to be part of a card level-up system that was scrapped.

## CardTraitLimitedRange
Pyrebound if you aren't playing this card in the room below the Pyre then it isn't playable.

## CardTraitMagneticState
*Unused in base game* Magnetic. Appears to be similar to Holdover, except you always draw the card even if you didn't play it. (I guess from reading the code).

Appears to be in use in the Sweetkin clan.

## CardTraitMultiplyDamageStatusEffectState
*Unused by any cards in the game* This trait appears to multiply damage if the target has any of the status effects listed.
It does not consider the number of stacks of the status effect, just if they have the status effect listed.

* ParamFloat: Multiplier applied to damage if the target has any of the status effects listed (can apply multiple times).
* ParamStatusEffects: Status effects to check.

## CardTraitPermafrost
Permafrost. The card gains CardTraitFreeze when drawn (applied as a TemporaryTrait)

## CardTraitRetain
Holdover

## CardTraitScalingAddCards
The Awoken's Rail Spike trait. The exact effect of this trait is that if you play this card (and when it is discarded from being played) you draw cards. (The CardEffectDraw in Awoken's Rail Spike does nothing this trait is what is drawing the cards. In summary, this trait doesn't interact with CardEffectDraw).

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

* ParamInt: Multiplier.

## CardTraitScalingAddDamage
This Trait interacts with Damaging CardEffects and adds scaling damage. The base damage is given in the CardEffect(s) and this trait adds damage on top of that value. This trait can be added to a Monster card to adjust their attack damage as well.

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

* ParamInt: Multiplier
* ParamFloat: Second Multiplier

## CardTraitScalingAddEnergy
The exact effect of this trait is that if you play this card (and when it is discarded from being played) you gain energy. It doesn't interact with the CardEffects of the same name.

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

* ParamInt multiplier 

## CardTraitScalingAddStatusEffect

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingBuffDamage

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingByConsumedTempCardUpgradeToCard

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingFeederRules

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingHeal

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingHealTrain

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingReduceCost

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingReturnConsumedCards

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingRewardGold

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingTempCardUpgradeToCard

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingUpgradeUnitAttack
**WARNING** Do not use this CardTrait on a monster card. Or you will create a Kinhost Carapace.
This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingUpgradeUnitHealth
**WARNING** Do not use this CardTrait on a monster card. Or you will create a Kinhost Carapace.

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingUpgradeUnitSize
**WARNING** Do not use this CardTrait on a monster card. Or you will create a Kinhost Carapace.

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitScalingUpgradeUnitStatusEffect
**WARNING** Do not use this CardTrait on a monster card. Or you will create a Kinhost Carapace.

This is a scaling CardTrait for parameters see the section of ScalingCardTrait parameters.

## CardTraitSelfPurge
Purge

## CardTraitShowCardTargets
The only use of this card trait is for showing the number of targets the Card's effects can get as text at the bottom of the card.

It causes the text "(# available)" to show up.

A Good example is Channelsong.

## CardTraitSpellAffinity
*Unused* Spell Affinity.

It appears this one restricts you from playing the card unless you have another Spell card in your hand at the time

This may be bugged though depending on if this Trait is present on a Spell Card itself since it checks all cards currently in the hand and it doesn't explicitly remove the card with this trait.

## CardTraitStrongerMagicPower
Attuned

## CardTraitTreasure
Offering. Plays itself when discarded (but not by the end of turn discard).

## CardTraitUnplayable
Unplayable. Gives card a special look.

## CardTraitUnpurgable
Unpurgebale.


## Generic Scaling Card Trait Parameters

ParamTrackedValue:
ParamEntryDuration:
ParamCardType:
ParamSubtype:
ParamStatusEffects:
ParamTeamType: