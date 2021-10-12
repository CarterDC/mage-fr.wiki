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

Some core functions of Foundry are overridden plain and simple in this module. In the near future I'll most likely use a libwrapper stub in order to lessen some compatibility issues with random modules.
This includes but not limited to : 
`CompendiumCollection.prototype.constructor.INDEX_FIELDS`
`CompendiumCollection.prototype.indexDocument()`
`Combatant.prototype._getInitiativeFormula()`
`Hotbar.prototype._onClickMacro()`
`ChatLog._setRollMode()`

Some Document classes are also overridden with custom ones, obviously actors and items along with their sheets, but also 
`CONFIG.ChatMessage.documentClass = M20eChatMessage;`
`CONFIG.ActiveEffect.sheetClass = M20eAeSheet;`
New new roll class is also used but default one is still present and default.
`CONFIG.Dice.rolls.push(dice.M20eRoll);`

Other than that shit should be pretty standard and compatible.