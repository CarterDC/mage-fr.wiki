_This article is focused on Mage-Fr specific compendium modules, there is no article regarding other modules or compatibility with other modules._

**TODO : Link to module repo when it's up ! **<br>
# GENERAL

* Though the Mage-Fr System can fully be used in a standalone configuration, it's still meant to take full advantage of Compendium Modules.<br>
* Basic idea behind this design decision is to have a lightweight and easy to maintain System and still provide some `non-copyright-infringing-localized-compendiums` inside separate modules.<br>
* As a result anyone can publish a localized compendium and people are also free to enhance their own version with whatever copyrighted material they wish for their personal use, without their work being overwritten by a later system update<br>
* Base compendiums are meant to evolve with new item types, journals an even actors at some point.<br>
* Modules can also enrich the system by providing some css rules of their own (especially in order to take advantage of the paradigm system).<br> 

# BASE

## LEGALITY
I understand that it's easier to create a new module of compendiums by just **copying and editing** the original ones (either fr or en). Bare in mind that if you were to **add copyrighted material and distribute your work**, I'll just appreciate that **my name not be mentioned as an author**. That's all. What you do with your module is none of my concern besides that point.<br>

## COMPATIBILITY 
⚠ Be mindful that, until the system goes V1, there might still be some ** breaking changes** to the template, either actor or item wise. Rushing to make your own Compendium Module might not be so wise if half of your material is not compatible 2 months down the road.<br>
⚠ In order for the system to correctly make use of your own compendiums (especially descriptions and base abilities) some requirements are needed ( see [advanced section](#advanced) for that).

## COLLABORATION 
* I'll gladly provide help if you need to, in order to create your own version of the default Compendium Modules.<br>
* A lot of content is already planed to be added in the default modules (backgrounds, merits and flaws from other books or earlier editions...). You can still remind me to 'do it now !' or **volunteer** to participate in their elaboration.<br>
* If you're missing some useful feature for your Compendium Module, I'd rather you ask for it rather than implementing your own way of doing things that no-one else will get to enjoy.<br>  

# ADVANCED

## BASE ABILITIES
* Nothing much regarding this topic except that in order to have your base abilities compendium be picked up and displayed in the [Actor Creation options](../wiki/Base-Knowledge#creation-dialog) it just has to contain the string `base-abilities` somewhere in its name (it's label can be whatever you want and will be displayed in the select options).<br>
* The list of base-abilities Compendium is constructed as follows : <br>
```js
//system specific : list of all base abilities compendiums
const baseAbilitiesPacks = [...game.packs.entries()].reduce((acc, [key, value]) => {
  return ( value.metadata.entity === 'Item' && value.metadata.name.includes('base-abilities') ) ?
    [...acc, {id: key, name: value.metadata.label}] : acc;
}, []);
```

## TRAIT DESCRIPTIONS
* In order to provide more accurate descriptions (at least a page number), the system can link some actor traits to a corresponding JournalEntry in a compendium named `trait-desc`.<br>
* It does so by searching the pack index (not the all compendium, for obvious performance reasons) for a flag matching the actor's trait (ie : `attributes.stre`, `spheres.corr` or `magick.resonance`).<br>
⚠ The flag is not 'scoped' and, as such, cannot be either set nor get with classic methods like `setFlag()` or `getFlag()`. However, a simple update can create the required property. <br>
```js
// can be used in a script macro
// with a JournalEntry as document
async function setPathFlag(journalEntry, newFlag) {
  await journalEntry.update({['flags.path']: newFlag});
  console.log(journalEntry);
}
const document = game.journal.get("5RRXL5UVQKpuzhcN");
setPathFlag(document, 'spheres.corr');
```

ℹ It is relevant to note at this point, that a future system will take advantage of this flag in order to provide alternate choices of Journal Entries for a single trait. Most notably this will be used for technocratic spheres, for which the flag will be suffixed with `-tech`. Some part of this system is already implemented via an option in the [Paradigm Item](../wiki/Paradigm-item).<br>


