# GENERAL

* The system offers some more or less useful settings in order to modify it's default behavior.<br>
* They can be accessed similarly to other systems through the 'Configure Settings' side panel.<br>

# BASIC 

* Beside the 2 community buttons, there are a number of pretty explanatory system settings (each has a hint explaining in detail what it's meant to do), so let's go over them in even more detail!<br>

## BASE DIFFICULTY FOR DICE THROWS
Set to 6 by default, it's currently the only way to set the base difficulty for all dice rolls. If not otherwise overridden by a Throw option (TODO: insert link to dice rolls) this value will be used for all quick-rolls (TODO : link to quick rolls).<br>
* In order to count as a success, a die must roll a value superior or equal to this base difficulty.<br>

## UNTRAINED ABILITIES PENALTY
Set to `01X` by default, it's a string coding for the difficulty penalty of the 3 ability types when 'untrained' (having a value of 0).<br>
* Default Mage 20th edition rules states that untrained Talent should have no malus, untrained Skills a penalty of 1 and untrained Knowledges should be downright forbidden.<br>
* As a GameMaster you might not agree with that and decide your own penalties. First digit codes for the Talents penalty, second digit for the Skills and third digit codes for the Knowledges. Additionally, Using an alphabetical character in lieu of a numerical one renders the throw impossible (I'm using an X for convenience but might as well be a 'w', '@' or 'ö' that it would behave the same way).<br>
* If you're pretty lenient about untrained abilities you might just go with a `000` string. Or you might want a more punishing penalty while allowing untrained Knowledges with a `123` (that's actually my preferred setting, but it's downright 'illegal')<br>.

## SPECIALTY THROWS

 
```js
  /**
   * Display button to open a link to Mage-fr discord server
   * uses Dummy formApp
   */
  game.settings.registerMenu("mage-fr", "discordInvite", {
    name: "SETTINGS.discordInvite",
    label: "SETTINGS.discordInvite",
    hint: "SETTINGS.discordInviteHint",
    icon: "fab fa-discord",
    type: DummyDiscord,
    restricted: false
  });

  /**
   * Display button to open an ingame frame of the wiki
   * uses Dummy formApp
   */
   game.settings.registerMenu("mage-fr", "openWiki", {
    name: "SETTINGS.openWiki",
    label: "SETTINGS.openWiki",
    hint: "SETTINGS.openWikiHint",
    icon: "fab fa-github",
    type: DummyWiki,
    restricted: false
  });

  /**
   * Base roll difficulty
   */
  game.settings.register("mage-fr", "difficultyBase", {
    name: "SETTINGS.difficultyBase",
    scope: "world",
    config: true,
    default: 6,
    type: Number,
    onChange: (newValue) => onSettingChange(newValue, 'difficultyBase')
  });

  /**
   * Choice of 5 malus sets for untrained Talent, Skills and Knowledges
   * penalty to the Difficulty
   */
  game.settings.register("mage-fr", "untrainedMalus", {
    name: "SETTINGS.untrainedMalus",
    hint: "SETTINGS.untrainedMalusHint",
    scope: "world",
    config: true,
    default: "01X",
    type: String
  });

  /**
   * Whether specialisation rolls use the xs modifier
   */
  game.settings.register("mage-fr", "specialisationRule", {
    name: "SETTINGS.specialisationRule",
    hint: "SETTINGS.specialisationRuleHint",
    scope: "world",
    config: true,
    default: true,
    type: Boolean
  });

  /**
   * Whether specialisation rolls use the xs modifier
   */
  game.settings.register("mage-fr", "roteRule", {
    name: "SETTINGS.roteRule",
    hint: "SETTINGS.roteRuleHint",
    scope: "world",
    config: true,
    default: false,
    type: Boolean
  });

  /**
   * Whether to take into account the Health Malus to the dice pool
   */
  game.settings.register("mage-fr", "useHealthMalus", {
    name: "SETTINGS.useHealthMalus",
    hint: "SETTINGS.useHealthMalusHint",
    scope: "world",
    config: true,
    default: true,
    type: Boolean
  });

  /**
   * if useHealthMalus, should it also apply to magic rolls ?
   */
  game.settings.register("mage-fr", "useHealthMalusForMagic", {
    name: "SETTINGS.useHealthMalusForMagic",
    hint: "SETTINGS.useHealthMalusForMagicHint",
    scope: "world",
    config: game.settings.get('mage-fr', 'useHealthMalus'),
    default: false,
    type: Boolean,
    dependency: "useHealthMalus"
  })

  /**
   * Whether players can remove aggravated wounds
   */
  game.settings.register("mage-fr", "playersCanRemoveAggravated", {
    name: "SETTINGS.playersCanRemoveAggravated",
    hint: "SETTINGS.playersCanRemoveAggravatedHint",
    scope: "world",
    config: true,
    default: true,
    type: Boolean
  });

  /**
   * Whether players can see their paradox points(and interract with them)
   */
  game.settings.register("mage-fr", "playersCanSeeParadoxPoints", {
    name: "SETTINGS.playersCanSeeParadoxPoints",
    hint: "SETTINGS.playersCanSeeParadoxPointsHint",
    scope: "world",
    config: true,
    default: true,
    type: Boolean
  });

  /**
 * Whether players will see visual cues of effect Difficulty recommandations
 */
  game.settings.register("mage-fr", "displayDifficultyCues", {
    name: "SETTINGS.displayDifficultyCues",
    hint: "SETTINGS.displayDifficultyCuesHint",
    scope: "world",
    config: true,
    default: true,
    type: Boolean
  });

  /**
   * Whether actor names can use the aliases system
   */
  game.settings.register("mage-fr", "allowAliases", {
    name: "SETTINGS.allowAliases",
    hint: "SETTINGS.allowAliasesHint",
    scope: "world",
    config: true,
    default: true,
    type: Boolean
  });
```