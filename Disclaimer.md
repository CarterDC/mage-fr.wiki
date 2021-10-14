### Note from author
> At the moment I'm writing this, it's nearing 6 month since I started developing a system for playing Mage with [Foundry VTT](https://foundryvtt.com/).<br>
> My main focus was to be able to have my old RL character sheet from way back in the mid 2000s.<br>
> The result is basically **what I want from a Mage system** from a Player's perspective as well as, nowadays, a GM's perspective too.<br>
> Development started mid April 2021 with no prior knowledge of either Foundry VTT nor JavaScript/CSS/HTML ; and a very basic knowledge of the Mage first to third editions rules.<br>
> Some old code/concepts still remain from that 'trial' period, some for the better some for the worst. In any case, if you're interested, this journey is chronicled (in french), with screenshots dating back April, on the [Mage-Fr discord server](https://discord.gg/3CC876Z2).<br>
> 
> At this point I just had tried 2 Mage/WOD related systems in order to run my online campaign and none of them were suited to my needs.<br>
> From Vampire 5e, I learned how to display bullets (who knew `border-radius: 50%;` was a thing, right ?).<br>
> From MTA, I kept the traits clicking approach to dice throwing.<br>
> Watched some tutorials and read a lot of code from Foundry VTT, Dnd5e, W3Schools and MDN... and that's basically it.<br>
> 
> Two months later I had a working prototype with half made up rules mashed together from V1 to V3 (thx to my GameMaster). And then decided to begin anew from scratch to have a 20th anniversary compliant system, cuz as we french ppl say : `"y a que les imbéciles qui ne changent pas d'avis."`. It's almost been four more months now and a beta release is nearing.<br> 
> 
> While I hope some other players and GameMasters will enjoy this piece of code, this still is **my own take** on the concept, and might not be suitable nor to the liking of everyone.<br>
> Whether you like it or not, you're welcome to let me know on the discord server.<br>
> Though I gave lots of thoughts on lots of points about this system, it can/should/will evolve, and you're also welcome to **pitch new ideas**, **report bugs** and, through **careful lobbying/constructive criticism**, get me to change my mind about some things.<br>

> Oh, and by the way, my main is a `Virtual Adept`, go figure...

***

### What Mage-Fr is and what it does
* Mage-Fr is a system for [Foundry VTT](https://foundryvtt.com/).<br>
* It's main purpose is to provide **character sheet** support for **Mage The Ascension 20th anniversary edition**.<br>
* It aims at staying compliant with the [Dark Pack](https://www.worldofdarkness.com/dark-pack) agreement while still offering a playable experience.<br>
* It's meant to be pretty easy (as much as Mage can be) and straight forward while playing. Setup is another story entirely.<br>
* It offers a fair level of automation, however, most of it is either optional (see system settings) or user activated (context menus and various buttons).<br>
* It tries not to enforce many rules, usually just presenting standard values and cues as a default/suggestion, while letting the user choose his own parameters should he prefer.<br>
* In addition to Foundry-VTT's base content, it adds some more free to use/distribute icons, and some original images/assets.<br>
* It also provides `features aimed at the roleplay side of things` rather than just the rules. ie : Personal descriptions/journal, notable achievements/events, contact list, aliases, and even a **paradigm system** that can override your whole sheet in one step.
* Does contain 2 functions stolen from stackoverflow.
* May contain traces of nuts.

***

### What Mage-Fr is not and what it doesn't do
* This is not a replacement for the core rule-book.<br>
* It does not provide any rule enforcement for character creation ; as a result these should be supervised by a GM or with the support of the MTA20e rule-book.<br>
* It's not meant to be easy to setup properly (does require a lot from the GM side at this point).<br>
* It **does not contain any compendium of any kind**, be it actors, items or journals ; however, support for compendium modules is provided (ie : any item compendium named "base-abilities-XXX" will be used to populate abilities on actor creation.)<br>
* It does not contain any pre-made backgrounds, merits and flaws, weapons, or equipment ; however, all of these can be made in-game, or be added by any outside compendium module.<br> 
* It does not contain any actual descriptions from any official rule-book ; however, it contains generic descriptions for attributes, spheres, talents, skills and knowledges, as well as template descriptions to help the end user make the most of it and create it's own as he sees fit.<br>
ℹ It is worth noting at this point that **a module containing non-copyright-infringing compendiums** might be already available by the time this system is officially released.<br>
* It does not enforce many rules. Though is has a fair level of automation, most of it is either optional (see system settings) or user activated (context menus and various buttons).<br>
* It **does not provide maps, nor music, nor copyrighted text/images.**<br>
* It is not a (cheap) ripoff of some other guy's system with some values changed in the code.<br>
* Aamof, it does not contain any code from any other system for Foundry VTT (it did contain 2 lines from DnD5e at some point).<br>
* It is not free of bugs.<br>
* Hasn't been proven beyond the shadow of a doubt not to contain any traces of nuts.