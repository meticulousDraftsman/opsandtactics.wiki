## Common Concepts
### Delta Inputs
Some inputs will parse a number with a + or - sign as a difference, and add or it to the current value rather than replacing it. To replace the value in these kinds of inputs, begin your entry with =. These inputs will automatically highlight their content when selected to help enter these delta inputs.
### Clickable Elements
Parts of the sheet that 'do something' when clicked will highlight when moused over and generally be bold.
### Embedded Items
Anywhere you can click to edit an item, you can right-click for additional options. You can create a duplicate of the item inside the actor, or copy it to the world sidebar itself. This is useful when setting up multiple similar items or ones that can be used by multiple characters.
### Checks, Effects, and Resource Consumption
Available actions on the character sheet are often divided between a 'check' and an 'effect' roll. If the action consumes resources, the check will be what actually consumes them. To avoid consuming resources, hold alt when clicking on the check roll. To ignore any warnings about insufficient resources and potentially end up with negative numbers, hold ctrl when clicking on the check roll. To skip the dialog for adding/modifying situational modifiers, hold shift when clicking on the check roll.
## Sheet Header
### Name and Token Image
Newly-created actors will have a randomly-assigned icon for their image. So long as the token image is one of the random possibilities, updating it will update the prototype token image just like the default behavior in other systems.
### Health
XHP and CHP are both Delta Inputs. They can also be altered by applying damage to them on the Defense tab. The Temp field is for reference and not used in calculations.
### Combat Points
CP is a Delta Input. It can also be altered by the resource consumption of actions. The Max field is for reference and not used in calculations. The Temp field is used to determine how many Combat Points past zero can be spent without warning. Loss is derived from active Armor and can be deducted from the current value.
### Defense
Defense, Flat-Footed Defense, and Touch Defense are all derived from other properties and shown here for easy reference.
## Character
### Ability Scores
The ability modifier for the six core abilities is calculated and displayed on the right. For the two ability scores with split modifiers, Strength and Dexterity, inputting the modifier for the Focus and Marksmanship will allocate the rest of the ability's modifier to Power and Agility, respectively. The labels are all rollable as generic ability checks.
### Saving Throws
By expanding each display, you can edit the multiplier applied to each base save or input an arbitrary modifier. The main labels themselves are rollable.
### Skills
Total spent skill points are displayed alongside total gained skill points. Each Skill item the character has is displayed can be edited, reordered, and its skill check rolled.
## Traits
### Formulae
Here is where the calculations are defined for maximum CHP, XHP, ML, and basic Encumbrance. These are usually modified by active effects from Feature items, but they can be manually adjusted as well.
### Modifiers
Here is where the total modifiers for BAB, Initiative, and Recoil Reduction are displayed alongside the corresponding inputs for miscellaneous modifiers. The dropdown for Initiative Wagering is also present here, and automatically applies to initiative and attack.
### Character Option Point Results
Here is where the player applies the effects from their spent C.O.P.s during character creation and leveling up. Each input field is for the total effect of any spent points, not for the points themselves.
### Traits and Feats
Each Feature item the character has is displayed with its summary for reference and can be edited or reordered.
## Offense
### Weapons, Objects, and Magic
All Weapons are displayed, and any Objects or Magics with attack-type actions are also shown. All display mostly the same information for the three different item types. Within each category the items can be edited, reordered, or minimized.

Error range is displayed for Weapons, and the percentile chance for jamming potential can be rolled. Items that use ammunition or other consumable resources can choose their consumption source and open the resource transfer window.

Each displayed action lists its check, effect (if applicable), and any resources consumed by the check. Clicking on the check will open the dashboard to configure it before execution, and clicking the effect will simply roll it.
## Defense
### Defense Modifiers
The various factors that contribute to defense are editable here. Dodge, Equipment, and Miscellaneous are shown as totals alongside their miscellaneous inputs since they rely on other properties and can be targeted by active effects.
### Defense Impacts
The total penalties incurred by every active piece of Armor present on the character. Max Agility automatically applies to the ability modifier, Armor Penalty is referenced by skills marked as sensitive to it, and CP Loss is available to deduct in the header.
### Extremity Damage
A set of simple clickable toggles to mark whether a given limb is wounded or not. Purely for reference.
### Damage and Hit Points
The number of bleed dice is a Delta Input and can be rolled, applying it to the incoming damage. Incoming Damage itself is a Delta Input, and by right clicking a roll message with a token selected you can add its value to the incoming damage as well. The notes field is for reference.
### Magical Protection, Plasma Shielding, Armor Plates, Worn Armor, Other Protection, and Inactive Protection
Each Armor item the character has is displayed here in its relevant category and can be edited or reordered. Their current Armor Points or Soak can also be edited, and for armors with different kinds of protection the currently-applicable Damage Reduction can be selected.
### Applying Damage
The icons accompanying XHP, CHP, and each Armor will take the incoming damage amount and apply it to the associated value depending on its type.
* XHP can't be negative, but CHP can.
* Any Armor without a defined Armor Point/Soak maximum is treated as simple Damage Reduction, reducing the incoming damage.
* Plasma Shielding applies its DR to the incoming damage first, potentially diffusing it entirely before starting to lose Soak.
* All other Armors with defined pools of Armor Points spend their AP to reduce the incoming damage using their DR.
* A dialog may pop up asking if the attacker is doing something special that would impact the damage application. Hold shift when clicking the icon to skip these.

Each 'step' of applying the same chunk of damage will output its result to a chat message. Until the incoming damage is reduced entirely or another chat message interrupts it, the same message is updated with each step.
## Utility
### Mental Limit
The various factors that contribute to Mental Limit usage and capacity are displayed here. Miscellaneous costs can come from active effects or the provided input. Whether a character is psionically focused or memorizing a set of incantation recipes can be toggled. Temporary ML from drugs or other sources can be input. ML spent by invoking can be manually edited but will usually be altered by actions that spend it, and the icon will refund the amount that an invoker naturally regains every round. Mental limit from objects is derived from all objects with a magic resource that has an ML cost and nonzero uses remaining.
### Resources
Items with available resources will be listed here for easy reference and editing.
* Quantity is displayed if marked as available for use.
* Consumable, Cartridge, and Coolant resources can be marked available for use.
* Magic resources are always available for use, and can optionally incur a ML cost when they have nonzero uses.
* Generic resources are for reference only.
### Character
A list of general actions a character can perform along with their Combat Point costs and an arbitrary multiplier. Clicking the icon will deduct the total CP cost from the character.
### Objects
Objects with utility actions will be listed here in much the same fashion as on the Offense tab.
### Magic
All Magic items will be listed here in much the same fashion as on the Offense tab.
## Gear
### Money
Three fields are included for tracking wealth points if a single number isn't enough. All three are Delta Inputs, and the labels are simply suggestions. The notes are for reference. The income formula can be rolled by clicking the accompanying icon.
### Encumbrance
Displays the light, medium, and heavy load capacity based on the formulae and any other effects.
### Capital
Displays how much Personal Capital the character would have based on their Charisma score and Level, as well as inputs for any External Capital and how much each of those are tied up in hard assets.
### Loose Items, Worn Items, Carried Items, and Stored Items
Each organizational category tallies the total weight of objects inside it. Items are displayed with their icons and any items that are nested within them, and can be edited or reordered.

Dragging an item onto a category label will move it to that category. Holding shift or control while dragging an item onto another item will set the latter as its parent.
## Biography
Race and Size are often set by Active Effect but can be manually set. Everything except Level is purely for reference; Level is used to calculate the character's Base Attack Bonus.
## Active Effects
### Temporary Effects, Passive Effects, and Inactive Effects
Displays Every Active Effect present on the Character, as well as where it comes from. Each can be toggled active or inactive, edited, or deleted
### Unfiltered Item List
Provided as a failsafe in case a misbehaving item isn't showing up anywhere else or can't be opened to delete it.