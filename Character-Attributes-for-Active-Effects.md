Attributes marked with (Mod) have a special behavior meant for use with Active Effects. Mod Attributes have a built in 'misc' property, and during calculation of derived stats the value of this misc property and any other sub-properties added by Active Effects are summed together.

As an example, `system.def.equip` is a Mod Attribute. `system.def.equip.misc` exists for editing through the sheet, but if an Active Effect were to add some value to `system.def.equip.shieldFocus` (which did not exist until the Active Effect created it) then it would be included in the total value.

If a malformed active effect is preventing you from opening an actor, right click them in the sidebar and disable their active effects.
***
* `system.health`
  * `xhp` and `chp`
    * `value`: What you apply incoming damage to
    * `formula` and `mods` (Mod): Used to calculate max
  * `temp` and `notes`: For tracking purposes, not used in calculation
  * `bleed`: Used to roll bleed dice
  * `incoming`: Used to apply damage to health pools
  * `damageReport`: Used to track damage application messages
* `system.cp`
  * `value`, `max`, and `temp`: For tracking purposes, not used in calculation
  * `armor` (Mod): Included when calculating CP loss from worn armor
* `system.def`
  * `equip` (Mod), `size`, `move`, `misc` (Mod), and `dodge` (Mod): Used to calculate Defense
* `system.stats`
  * `init` (Mod): Included when calculating initiative modifier
  * `bab` (Mod): Included when calculating base attack bonus
  * `recoil` (Mod): Included when calculating recoil reduction/penalty
  * `wager`: Included in both initiative and base attack modifiers
  * `armorPenalty` (Mod): Included when calculating check penalties from worn armor
  * `level`
    * `value`: Used to calculate base attack bonus, personal capital, and (by default) XHP and ML
    * `xp.value`: For tracking purposes
  * `carrying`
    * `formula` and `mods` (Mod): Used to calculate carrying capacities
* `system.details`
  * `biography`, `size`, `race`, and `occupation`: For tracking purposes
* `system.ml`
  * `formula`, `mods` (Mod), and `temp`: Used to calculate max
* `system.magic`
  * `psionFocus`: Used to determine ML spent by psionic focus
  * `memorizedSets`: Used to determine ML spent by memorizing incantation recipe sets
  * `mlCant`: For tracking ML used by invoking. What you apply mental resource usage and regain to
  * `mods` (Mod) For tracking any other sources of ML usage
* `system.abilities`
  * `str`
    * `score` and `modMods` (Mod): Used to calculate ability score modifier
    * `foc`: Used to calculate Power
  * `dex`
    * `score` and `modMods` (Mod): Used to calculate ability score modifier
    * `mrk`: Used to calculate Agility
  * `con`, `int`, `wis`, and `cha`
    * `score` and `modMods` (Mod): Used to calculate ability score modifier
* `system.saves`
  * `fortitude`, `reflex`, and `will`
    * `base` and `mods` (Mod): Used to calculate saving throw modifier
    * `mult`: Multiplies base by itself
* `system.wealth`
  * `description`: For tracking purposes
  * `wp`
    * `income`: Used to roll occupational wealth
    * `notes`, `cash`, `credit`, `check`: For tracking purposes
  * `capital`
    * `personal.hard`: For tracking purposes
    * `external.total` and `external.hard`: for tracking purposes