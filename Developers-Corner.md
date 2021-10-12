# GENERAL

So you came to this dreaded place after all, I sorry for you.<br>
I guess a disclaimer is needed at this point :<br>
* I am in no way a professional programmer, merely an enlightened amateur.<br>
* I started JavaScript, HTML and CSS along with FoundryVTT back in april 21.<br>
* Though this system has seen multiple iterations at this point, some code still remains from my difficult beginnings.<br>
* Not all files and functions are properly commented at this point (more should be in the near future).<br>
* Hell,some comments actually describe a previous version of the function that doesn't even use the same parameters anymore !!.<br>
* My way of coding might not be up to your personal standards (but then again, where is **your** mage 20th system for FoundryVTT ?).<br> 
* I should also note at this point that, while the whole code is licensed under MIT's and anyone is free to use portions or totality of it, it'll still be **bad manners** (perfectly legal though) to rip-off my work and release some half-assed version of like 'Vampire 20th' without me even knowing about it.<br>
* Yeah, programmers are both overconfident, egotistic and insecure at the same time, and you still wonder why they're such assholes ?<br>

# BASIC

## FILE SYSTEM
The file system is pretty standard as templates are concerned : 'actors', 'apps', 'items' each with their respective 'parts' folder containing reusable `.hbs` partials.<br>
`.js` files are organized a bit differently though, since I use multiple Document extensions for actors and items, I found more convenient to store all `Document` extensions in one place, by opposition to the `Application` extensions.<br>
Other than that, shit should be pretty standard or at least straight forward.<br>

## ACTOR AND ITEM CLASSES
Actors as well as items use a 'base-class' prefixed 'M20e' that extends either `Actor` or `Item`.<br>
Thanks to a trick derived from the Pf2e system and ported to JS, Mage-Fr can use 'subClasses' for either actors and items, that allows for cleaner code and, most of all, overrides of base functions for specific actorTypes or itemTypes without the need for nasty `switch/case` in each function that should provide specific behavior.<br>

### The trick goes like this : <br>
An object is created in the main, that links an itemType to a specific Class, in this instance `M20eRoteItem `is itself an extension of the `M20eRollableItem`, because, why not ! <br>
```js
  CONFIG.Item.documentClasses = {
    "paradigm": M20eParadigmItem,
    "rote": M20eRoteItem,
    "weapon": M20eRollableItem
  };
```
Then in the constructor for the base type (the one officially declared as the `documentClass`), When we **first** get in the constructor, as defined by the absence of the `isExtendedClass` flag in the 'context' parameter, we check if the particular type is associated with a specific class.<br>
If needed, a new instance is then created with the desired class, and the flag set to true. The constructor for the new class will, in turn, call it's `super(data, context);`, thus coming back here, with a `isExtendedClass` true and resuming the end of the base constructor with the default behavior.<br>
```js
  constructor(data, context) {
    if (data.type in CONFIG.Item.documentClasses && !context?.isExtendedClass) {
      // instanciate our custom item subclass here
      return new CONFIG.Item.documentClasses[data.type](data, { ...{ isExtendedClass: true }, ...context });
    }
    //default behavior, just call super and do all the default Item inits.
    super(data, context);
  }
```

## Traits and Stats
TODO : write that ! 


# ADVANCED

Some core functions of Foundry are overridden plain and simple in this System. In the near future I'll most likely use a libwrapper stub in order to lessen some compatibility issues with random modules.<br>
This includes but not limited to : <br>
* `CompendiumCollection.prototype.constructor.INDEX_FIELDS`<br>
* `CompendiumCollection.prototype.indexDocument()`<br>
* `Combatant.prototype._getInitiativeFormula()`<br>
* `Hotbar.prototype._onClickMacro()`<br>
* `ChatLog._setRollMode()`<br>

Some Document classes are also overridden with custom ones, obviously actors and items along with their sheets, but also :<br>
* `CONFIG.ChatMessage.documentClass = M20eChatMessage;`<br>
* `CONFIG.ActiveEffect.sheetClass = M20eAeSheet;`<br>
New new roll class is also used but default one is still present and default.<br>
* `CONFIG.Dice.rolls.push(dice.M20eRoll);`<br>

Other than that, shit should be pretty standard and compatible.<br>