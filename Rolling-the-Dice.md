# GENERAL

# BASIC

# ADVANCED

ℹ The whole code for the dice throwing system in a state of flux, being stuck at the moment between two **very different** iterations of the system. As such it might not be a pleasant read for the time being. <br>

## INITIATIVE 
⚠ In the current release state, the special case of `Initiative` is barely implemented. Only way to have an init throw at this point is to get your actor into combat (see [Foundry-VTT encounter system](https://foundryvtt.com/article/combat/)) and have it roll it's initiative (or do an init roll for all combatants at the same time). <br>
Results are still accurate, using the 20th edition rule `1D10 + Dext + Wits`, and also takes into account modifiers to theses attributes (Active Effects). Still, the system doesn't yet allow for tie breakers based on theses attributes, nor does it displays the roll result in a prettier (custom) manner than vanilla Foundry. Theses features are still planned for V1 release, though.<br>

## CUSTOM XS MODIFIER
Mage-Fr also brings a custom `xs` dice modifier that can be used in roll formulas. A bit like the 'xo' modifier in that it 'explodes' on a given score, it doesn't however roll another dice (at the risk of getting a 1 for instance), instead it adds a dice of the same type (that's d10 for us) with the highest possible value, so that it should be considered a success (at least with our WOD way of rolling dice).<br>
Such a modifier is automatically added to the roll formulas for **specialty rolls**, and might be used for rote rolls as well (according to [your own settings](../wiki/System-settings).<br>
* Please note that when using such a modifier in a formula, that it should always be placed before the 'cs' (count success), that's obvious but still, I failed that one on occasion ^^.

Additional success obtained in this manner are displayed in the chatMessage with an "S" inside a corresponding dice shape, and the system has also been made compatible with DiceSoNice (details on how to achieve this are not pretty), so that Success dice are rolled along the rest of the dice. (also enabling using custom DsN feature, like effects, on theses dice ^^).<br>

## ROLL COMMANDS
Vanilla rolls and roll commands still works the same and with their default output (chatMessage).<br>
However, you can also use commands to get 'M20eRolls' (they're the nicely displayed ones). You can use the commands `/mr` or `/mroll` with classic FoundryVTT formulas.<br>
⚠ Any `mroll` done via the chat is considered as 'botchable'. There's not inline parameter to allow for having a negative result not being considered a critical failure. Dice Panel does offer that option though.<br>
Roll formulas usually used within the system are constructed thusly : <br>
`/mr 5d10cs>=6df=1` : rolls 5 d10, counts as a success any die that score 6 or higher, and deduct failures for rolling a 1.<br>
`/mroll 4d10xs=10cs>5df=1` : rolls 4 d10, add an additional success for rolling a natural 10, counts as a success any die that score 6 or higher, and deduct failures for rolling a 1.<br>
`/mr 5d10cs>=6df=1+2-5` : same as first roll, additional parameters in the end of the formula add or remove successes as per Foundry's core behavior, but, in the case of `mrolls` all positive values are displayed towards **previous successes** and all negative values are displayed as being part of the **success Threshold**.<br>
TODO : add images !<br>