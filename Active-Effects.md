# GENERAL

          [[/images/ae_04.png|Effect of Active Effects]]<br>
* As a GameMaster, you're allowed to 'See' and also 'Create', 'Edit', 'Disable' and 'Remove' Active Effects directly from the AE section on each ActorSheet (at bottom of the 'EXTRA' tab).
* Alternatively you can do the same on some Items, **limited to 1 Active Effect** (theses can have multiple overrides anyway) and only on specific types : **Backgrounds**,** Merits & Flaws**, and **Equipable Misc Items** (more item types might be eligible in the future).<br> 
          [[/images/ae_02.gif|Active Effect On Items]]<br>

# BASIC

## CREATION
* Creation procedure is coherent with other creation methods throughout the system. `Unlock edit mode => Click on the Add button => new thing is displayed along an Edit and a Remove Button.`<br>
* A dropdown box provides the default foundry methods (maybe just stick with 'add' at this point^^). If you wanted to, like, give a malus to some stat, that'd would still be 'add' but with a negative value.<br>
* Default stat will always be 'Strength', or rather `stats.attributes.stre.value`, hopefully clicking on the edit button will display a dynamic list of all available stats to chose from, without the need for typing anything and making typos.<br>
          [[/images/ae_03.gif|Active Effect On Items]]<br>
⚠ Be mindful that the whole list of Stats is dynamic and auto-generated, meaning that it only provides stats that actually exist on the actors of your world. If you got no actors, then you'll have an empty list of stats.<br>
* You can still input a value by typing it or even use the vanilla AE panel (see below). 

## MODIFICATION


# ADVANCED

* A link to a core `ActiveEffectConfig` application has been added to title bar for ActiveEffects, in order to allow for further 'at your own risks' customization of your active effects. 
* This vanilla panel is not restricted to available Stats, it also provides access to the 'time' settings of active effects (which don't work natively in Foundry-VTT but still).
* This really is at your own risks since it can basically break the default system behavior, but in theory you could even modify resources that way. But I clearly advise against it.
* Also, keys have to be typed manually, which is clearly a step down from what the system provides ^^.