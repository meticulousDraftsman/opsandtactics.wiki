## Common Concepts
When owned by a character, a trash icon will be present in the item's own sheet in order to delete it.
### Physical Objects
Weapons, Objects, and some Armors are 'physical objects' with a common set of properties. They have a Quantity, Size, Weight, Cost, Quality, License, Container, and Note. Quantity can potentially be uses as a resource, and it also affects the total displayed weight when owned by a character. Weight can be toggled between pounds and tons by clicking the icon. Cost can be toggled between wealth points and capital by clicking the icon. Container determines where the item is sorted on the character's Gear tab, either inside one of the main categories or 'inside' another item.

Physical Objects also have Resources. Each icon adds a resource of the corresponding type, besides Quantity which is always present.
* Quantity will be spent directly, and can be made available.
* Consumable resources can have a value and maximum, and can be made available.
* Cartridge resources can have a value and maximum, and can be made available.
  * They can have multiple Bullets defined inside them that will impact the attacks and damage of weapons that use them.
* Coolant resources have a value, and can be made available
* Magic resources can have a value and maximum as well as a constant Mental Limit cost when their value is nonzero, and are always available.
* Generic resources can be non-numeric and are for reference only.
## Weapon
### Weapon Statistics
Resource type determines what the weapon's attacks use as ammunition, if anything.
* Unlimited ignores any resource needs
* Consumable uses consumable resources, which are simple numerical values.
* Cartridge uses cartridge resources, which allows selecting individual bullets within a resource to impact the weapon's attacks.
* Fusion uses coolant resources, which add heat up to the weapon's capacity instead of decrementing.

Weapon Range is just for reference. Critical Range and Error Range % are used to display potential critical strikes and jams when rolling attack checks.
* An Internal magazine looks for resources within the same item, ignoring availability and other items.
* An External magazine looks for resources within other items in the same actor, respecting availability.
* Both combines the options of Internal and External.

The transfer icon can be clicked to open the resource transfer window.

Empty Damage and type determine the base damage when not using cartridge ammo effects.
### Weapon Modifiers
'Weapon Mod' is a catch-all term for things that can effect the to-hit, damage, recoil, or combat point cost of a weapon's attack. They might be feats, weapon upgrades and attachments, ammunition, or even magical enchantments. They're made to be easy to copy from the source, simple to edit within a given weapon, and applicable selectively to each aspect of each attack in the weapon. A weapon attachment that only gives an attack bonus to single-shot attacks can be toggled for only those attacks, a cartridge's recoil penalty can be marked only for multi-shot attacks where it applies, and so on and so forth.

New weapon mods can be made from scratch, or a source of weapon mods can be selected followed by an individual mod from that source to copy it. Each weapon mod within the item is then listed with its name, to-hit impact, flat damage impact, extra damage dice, recoil impact, and CP impact along with its description for reference.

Journals can be right-clicked to check if they are a source or weapon mods, or to toggle them as such.
### Attacks
Here every attack in the weapon is listed.
* The Active checkbox determines whether the attack is displayed on the character sheet. The Details icon collapses the attack to make working with long attack lists easier. Ammo determines how much is consumed from whatever source the weapon is using.
* Ranged or Melee Attack determines what situational modifiers apply to it. A Message simply outputs a chat message rather than rolling anything, and Resources Only spends the ammo and CP without any further indication.
* To-Hit is clickable, opening the window for editing attack details on the To-Hit tab.
  * The From Attack input is for any modifiers inherent to the attack itself, and the ability score dropdown for what ability modifier applies to the attack's accuracy.
  * Ammunition Effects toggles whether the loaded ammo will affect to-hit.
  * Weapon mods with an impact on to-hit are listed and can be toggled on or off.
* Recoil is clickable, opening the window for editing attack details on the Recoil tab.
  * Recoil itself can be toggled on or off entirely. From attack is for the recoil inherent to the attack.
  * Ammunition Effects toggles whether the loaded ammo will affect recoil.
  * Weapon mods with an impact on recoil are listed and can be toggled on or off.
* CP is clickable, opening the window for editing attack details on the CP tab.
  * The From Attack input is for the base combat point cost of the attack.
  * Weapon mods with an impact on combat point cost are listed and can be toggled on or off.
* Damage is clickable, opening the window for editing attack details on the Damage tab.
  * The From Attack input is for any flat damage inherent to the attack itself, the ability score dropdown for what ability modifier is added to that flat damage, and a multiplier for the ability score.
  * The Ammo Scaling inputs determine how extra dice are granted based on the amount of dice from the ammunition or weapon base damage.
  * Ammunition Effects toggles whether the loaded ammo will provide its damage.
  * Weapon mods with an impact on damage are listed and can be toggled on or off. Flat damage and extra dice can be toggled separately.

Flavor text inputs are displayed for the attack check roll/message and damage roll in the editing window.
## Armor
### Armor Statistics
* The Active checkbox determines whether the armor's defense impacts should be applied to the character.
* Defense Bonus, Max Agility, Armor Penalty, and CP Loss all contribute to the character's defense impacts if the armor is active. Note: A max agility of 0 is not the same as a max agility of none! Note: If a character is not proficient in armor they're wearing, delete the defense bonus.
* The Physical checkbox determines whether the armor is a physical object that should be shown with the rest of the character's gear, or something like a plasma shield or magical effect.
* Layer determines which category the armor is sorted into on the character sheet, as well as how it responds to applied damage.
* Armor Points/Shield Soak determines the 'health' of the armor's protection. Leave blank for flat damage reduction.
* Proficient/Non-Proficient Penalty determines which skills the armor's armor penalty applies to.
### Protection
An editable list of what damage types the armor protects against and how much damage reduction it applies to each.
## Skill
### Total Modifier
An Unfocused skill costs two skill points for every rank. Focused and Double-Focused skills costs one skill point for each rank, and Double-Focused skills receive a +1 to their Occupation bonus. The Ability dropdown selects which ability score applies to the skill, Ranks is how many skill ranks the character has in the skill, and the Armor Penalty checkbox determines whether the total modifier should be impacted by the character's Armor Penalty. Non-Proficient means the penalty only applies from non-proficient armors.
### Equipment, Miscellaneous, Occupational, and Synergy Modifiers
Each category is a list of skill impacts with a name, modifier, and whether the modifier is active or not. This can be useful for a character with different sets of tools; they can toggle whether to apply the bonus from their handheld first aid kit or the surgery tools they have back at home base, for example.

Occupational bonuses must be created manually here.

Synergy bonuses are pre-populated where relevant, but must be input manually.

## Object
### Object Actions
Objects can have a variety of action types defined, both for attack and utility. Like weapons they can have a critical threat range. Unlike weapons, their choices for action resources are simplified.
* Unlimited Uses or Consumable determines whether the object uses resources or not.
* An Internal magazine looks for resources within the same item, ignoring availability and other items.
* An External magazine looks for resources within other items in the same actor, respecting availability.

Object Actions are similar to weapon attacks but lack weapon mods or recoil, and their modifiers are almost all manually input.
* The Active checkbox determines whether the attack is displayed on the character sheet. CP cost is a manual input, and Cost determines how much is consumed from whatever source the object is using.
* The check types labeled (Attack) behave the same as on weapons, and will make the action display on the Offense tab. The other check types will display the action on the Utility tab.
* Skill Checks select a Skill item on the character to roll when the check is performed.
* Generic Checks are exactly that, a plain 3d6 roll plus the action modifier and ability modifier.
* Other Rolls just roll what's input with no preceding 3d6.
* The (Utility) versions of Message and Resources work the same as for attacks.
## Feature
Features are mainly vehicles for reference text and potentially Active Effects that passively alter the character. Things like overriding the racial CHP formula, or the CHP and XHP bonuses from Toughness.
## Magic
Like Objects, Magics can have a variety of action types defined and have their own choices for resource expenditure.
* Unlimited Use is, again, exactly what it sounds like
* Charges selects a Magic resource from an object the character owns, and deducts its cost from it.
* Mental Limit on Use adds its cost to the character's Mental Limit Spent Invoking when used.

Its actions are identical to Object actions in every way except for the lack of Skill Checks as an action type. Attack type actions are displayed on the Offense tab, everything else is displayed on the Utility Tab.