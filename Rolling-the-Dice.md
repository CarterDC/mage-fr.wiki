WIP
# GENERAL
⚠ Mages are inherently rule breakers, that's pretty much the whole point. As such, lots of rolls are 'allowed' in this System, that wouldn't make sense in the Good Book. Rolling dice without hard-coded rules still serves as a good indicator that can allow a GameMaster to take an educated decision.<br>
When my GM asks me to roll Wits + Avatar, this might not be by the book, but who cares, he obviously needs that information and the system allows for it, so roll with it!<br>
Rolling for 'Jean-Mich' `●●●` , a dealer in your contact list in order to see if he's even gonna pick up the phone, might not be OK to you or your GameMaster, in which case, just don't do it ^^.<br>
  
ℹ As a result you can have up to 9 indiscriminate [Stats](../wiki/Traits-and-stats) in a single roll, that includes **everything that has a bullet displayed value**.<br>

# BASIC

## VERY BASIC
-> point and click / shift-click
## BASIC WITH A TWIST
-> rolling effects by selecting the spheres rather than the arete 
## BORDERLINE ADVANCED
-> drag-drop + shift click macros
-> the throw panel ?

# ADVANCED

ℹ The whole code for the dice throwing system in a state of flux, being stuck at the moment between two **very different** iterations of the system. As such it might not be a pleasant read for the time being. <br>

## INITIATIVE 
⚠ In the current release state, the special case of `Initiative` is barely implemented. Only way to have an init throw at this point is to get your actor into combat (see [Foundry-VTT encounter system](https://foundryvtt.com/article/combat/)) and have it roll it's initiative (or do an init roll for all combatants at the same time). <br>
Results are still accurate, using the 20th edition rule `1D10 + Dext + Wits`, and also takes into account modifiers to theses attributes (Active Effects). Still, the system doesn't yet allow for tie breakers based on theses attributes, nor does it displays the roll result in a prettier (custom) manner than vanilla Foundry. Theses features are still planned for V1 release, though.<br>

## DICE SO NICE INTEGRATION
This system takes full advantage of DiceSoNice features, and since Success Die are a separate kind of dice (the extra success that are awarded when rolling a natural 10 while using a specialty for instance), you can even add special effects to them separately in the DiceSoNice settings. (I like the particles effects but that's a personal choice ^^).<br>
Since they always roll a 10 (when using a specialty roll, not when `/r 4ds` obviously), you can add a special touch with this configuration : <br>
[[/images/dsn_success_01.png|DiceSoNice Settings]]<br>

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