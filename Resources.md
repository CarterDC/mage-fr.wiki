TODO : make that part of character sheet page. also add gifs.

## BASE RESOURCES

[[/images/resources_01.png|Resources]]<br>
   ⮚ Base resources Health and Willpower are common to all actor Type (NPCs, sleepers, Mages, etc..).<br>
Default Health is maxed at 7 and default Willpower is maxed at 5, as per default human values.<br>
Both share the same concept of 3 severity levels : bashing, lethal and aggravated, respectively red, red with one tic, red with 2 crossed tics.<br>
   ⮚ Text under the health bar displays a 'status' and the typical health malus to the dice pool (whether or not it's actually used as per the system settings).<br>

> The rationale behind Health and Willpower functioning in a similar fashion is the following : <br>
> Though one could argue that Health/Wounds and Willpower have different concepts (ie: Willpower is supposed to be a reserve of points), the use of willpower point could be assimilated to a wound to the Willpower.<br>
> Also, there exists such a thing as permanent Willpower loss, for which the 'aggravated severity level' makes it pretty obvious on the sheet (and the system setting to prevent players from removing aggravated wounds comes in handy in this case ^^).<br>

***

### BASIC USE

#### ADDING / REMOVING WOUNDS :
   ⮚ Left-click adds a wound, right-click removes a wound.<br>
Left-clicking atop of a wound adds a higher severity wound (ie : adds bashing over nothing, lethal over bashing and aggravated over lethal).<br>
Basically right-clicking does the exact opposite, removing wounds one severity level after another.<br>

   ⮚ Successively clicking on a box will add/remove wounds up to that box, and then proceed to add/remove wounds of the next severity.<br>

#### ROLLING WILLPOWER :
   ⮚ Willpower trait can be highlighted like any trait and rolled with a click (or shit-click) on the Big Dice Button.
Roll will be made using the max willpower value, regardless of willpower points left in the reserve.

#### RESOURCE BARS ON TOKENS :
   ⮚ Both resources can be displayed as bars on the tokens.<br>
By default the health bar is always displayed on tokens for playable characters (can be modified in token/prototype-token config).<br>

### ADVANCED USE

   ⮚ As a GM you have access to context menus, specifically on the resources texts, in order to change the default values Max Health and Max Willpower.<br>
   ⮚ You can also change the dice pool penalty associated with each wound level (used by default if you have 'use health malus' checked in system setting). <br>
By default this value is `0, 1, 1, 2, 2, 5, 5` as per the pnp character sheet.<br>
You can change theses values per character, for instance to spread them more evenly on characters that have more than 7 HP, or just removing them altogether to have an overpowered NPC...<br>
⚠ Note that you might break things by not conforming to the coma separated values (might fix that at some point^^)<br>

***

## MAGE SPECIFIC RESOURCES

   ⮚ Both Quintessence and Paradox resources share a common UI. This is an in-line version of the Quintessence / Paradox circle present on the pen'n paper sheets. <br>
As a pair of values they are considered by the system as a single 'Magepower' resource.
As the tooltip explains, left-click adds a Quintessence point or removes a Paradox point, and right-clicking does the exact opposite.<br>
⚠ Unlike the original rule system, this does not allow for overlapping paradox points over quintessence ones, but still prevents having more Quintessence than what your Paradox permits.<br>

   ℹ A system setting allows the GM to **prevent players from seeing their Paradox points**.<br>
Be advised that if players can't see their paradox points, they'll also be forbidden to add/remove Quintessence by themselves !<br>

   ⮚ A feature for permanent Paradox point is envisioned and might make it at some point.<br>