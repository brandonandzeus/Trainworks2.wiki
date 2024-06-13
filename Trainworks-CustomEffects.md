# Trainworks CustomEffects Reference.

## Card Traits

### CardTraitScalingUpgradeUnitAttackSafely
A safe version of [CardTraitScalingUpgradeUnitAttack](Base-Game-CardTraits#cardtraitscalingupgradeunitattack) intended to be used on Monster Cards. This Card Trait completely avoids the issue that Kinhost Carapace has by restricting the effects of the CardTrait to a single CardUpgrade type that is specified within the CardTrait.

This is a scaling CardTrait for parameters see the section of [ScalingCardTrait parameters](Base-Game-CardTraits#generic-scaling-card-trait-parameters).

* ParamInt: Multiplier
* ParamCardUpgradeData: CardUpgrade that should be scaled.

### CardTraitScalingUpgradeUnitHealthSafely
A safe version of [CardTraitScalingUpgradeUnitHealth](Base-Game-CardTraits#cardtraitscalingupgradeunithealth) intended to be used on Monster Cards. This Card Trait completely avoids the issue that Kinhost Carapace has by restricting the effects of the CardTrait to a single CardUpgrade type that is specified within the CardTrait.

* ParamInt: Multiplier
* ParamCardUpgradeData: CardUpgrade that should be scaled.

### CardTraitScalingUpgradeUnitSizeSafely
A safe version of [CardTraitScalingUpgradeUnitSize](Base-Game-CardTraits#cardtraitscalingupgradeunitsize) intended to be used on Monster Cards. This Card Trait completely avoids the issue that Kinhost Carapace has by restricting the effects of the CardTrait to a single CardUpgrade type that is specified within the CardTrait.

* ParamInt: Multiplier
* ParamCardUpgradeData: CardUpgrade that should be scaled.

### CardTraitScalingUpgradeUnitStatusEffectSafely
A safe version of [CardTraitScalingUpgradeUnitStatusEffect](Base-Game-CardTraits#cardtraitscalingupgradeunitstatuseffect) intended to be used on Monster Cards. This Card Trait completely avoids the issue that Kinhost Carapace has by restricting the effects of the CardTrait to a single CardUpgrade type that is specified within the CardTrait.

* ParamInt: Multiplier
* ParamCardUpgradeData: CardUpgrade that should be scaled.
* ParamStatusEffects: Status effects to append to the CardUpgrade to the unit. Note that the count of each StatusEffectStackData is ignored and replaced with the scaled value from the tracked value.


## Target Modes
* As of Trainworks 2.4.0*

### Character Target Modes.
* Strongest: The unit with the most attack from the list of valid targets is selected. If multiple targets fit the condition then the frontmost is selected.
* StrongestExcludingSelf: Like the above, but selfTarget (The character who triggered the effect) can not be selected. This TargetMode is only valid within a CharacterTriggerData's Effects.

* Invert: Any previous TargetMode (including the ones above) can be inverted. In this case the following happens.

   * We take the list of all characters selected by Team Type. Lets call this Set A
   * Any targets from the original target mode  This is Set B.
   * The set difference between A - B will be the targets selected.

Any TargetMode can be inverted by calling the Invert() function on the TargetMode.

Example: TargetMode.DropTargetCharacter.Invert() with Team.Type.Monsters will target any Monster unit that wasn't selected when the card was played.


### Card Target Modes.
  * SelfCard: Returns the card currently playing effects. Like self, but for cards.