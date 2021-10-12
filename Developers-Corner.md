# GENERAL

So you came to this dreaded place after all, I sorry for you.<br>
I guess a disclaimer is needed at this point :<br>
* I am in no way a professional developer, merely an enlightened amateur.<br>
* I started JavaScript, HTML and CSS along with Foundry, in april 21.<br>
* Though this system has seen multiple iterations at this point, some code still remains from my difficult beginnings.<br>
* Not all files and functions are properly commented at this point (more should be in the near future).<br>
* My way of coding might not be up to your personal standards (but then again, where is your mage 20th system for Foundry ?).<br> 


# BASIC

# ADVANCED

Some core functions of Foundry are overridden plain and simple in this module. In the near future I'll most likely use a libwrapper stub in order to lessen some compatibility issues with random modules.<br>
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

Other than that shit should be pretty standard and compatible.<br>