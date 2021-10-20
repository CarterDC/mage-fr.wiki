
# CREATING NEW ACTORS

## CREATION DIALOG
When creating a new character (or actor), you'll be prompted for some imputs :<br>
          [[/images/actor_creation_01.png|Actor Creation]]<br>
* The **name** of the new character (obviously otherwise Foundry won't create anything and even throw an error).<br>
* The **actor type**, atm 3 options 'Mage Character', 'Mage NPC' and 'Sleeper NPC'.<br>
Not much difference there. Mages have an extra 'Magick' tab, and NPCs lack the XP section as well as the 'creation mode' lock.<br>
* A choice of **base-abilities compendium** if any. <br>
If you have a module with one or multiple base abilities compendiums, you'll have the option to choose between one of them or none. In which case, the system will behave as if you have no compendium and create your actor with the default 33 abilities from Mage 20th using **information from the localization file**.

## NEW ACTORS
* New actors are created with their own [Traits](../wiki/Traits-and-stats) ( the 9 attributes ) 2 [resources](add link to resources!) ( health and willpower ) and a [Paradigm Item](../wiki/Paradigm-item), as well as a base set of Ability-type Items.<br>
In a 'standalone configuration' (without any compendium), theses items are created from scratch according to a list of 33 abilities from Mage 20th edition with the help of the localization file (that way, if you have an accurate localization file, your default abilities will be properly localized without resorting to using a compendium).<br>
* All attributes have a default value of 1.<br>
* All other [Stats (Traits with a rollable value)](../wiki/Traits-and-stats) have a default value of 0.<br>
* Mages actors also have an extra resource 'mage power'(used to represent Quintessence and Paradox points), as well 11 extra Stats (9 Spheres +  Arete + Resonance).

ℹ At some point in the future (when weapons are finalized), new actors should come equipped with a default 'Hand to Hand' rollable item.

## TOKENS
* When creating a new Player Character (ie: not an NPC), the system will configure it's default token (prototype token) with some custom values, most notably, the Tokens will be linked to the actor. Also some other features like, display name and friendly disposition among other things.<br>
* Theses settings can always be changed on an Actor basis afterwards, but are mainly meant to avoid classic beginner issue associated with a lack of knowledge about synthetic actors.<br>

# CREATING AND EDITING ITEMS
