wip
# GENERAL
I assume everyone in here is comfortable with the notion of paradigm, right ?<br>
Not gonna go into philosophical details here, let's just say for now it's like your archetypal way of seeing things.<br>

## WHY A PARADIGM ITEM ?
There's absolutely no need for it !<br>
I just thought it'd be fun, and it allows for non-game-related features (what most ppl would call useless).<br>

ℹ As it turns out, I thought it'd be nice if one could override the names of the spheres (that's what I did on my old PnP sheet). Pretty easy, I  put a 'displayName' property on all the spheres and attributes and called it a day. But what if I wanted to override like, say, the name of the category, cuz my character doesn't refer to them as 'SPHERES', not gonna store that intel on the character, that'd be super dirty and cheap. But what if I had an item to store all that shit ?<br>

## WHAT DOES IT DO ?
* Main focus of the Paradigm Item is to store a lexicon.<br>
* Although I'm pretty sure main focus will be the sheetLogo, anyway.<br>
* It also provides a field to add a custom css class that will only be applied to this character. It's sheet, owned items sheet and other dialogs...

As a result, most of what you see on your character sheet (not all but still) can be overridden. Whether it be text or display in general.<br> 

### CAN I NOT USE IT ?
Sure, just don't use it. But also don't rename any of your spheres or attributes, cuz it uses the paradigm item.

# BASIC

* Every character has a paradigm item whether you want/use it or not.<br>
* It can be edited through the context menu on your actor's name.<br>
* You can add a 'sheetLogo' ie a background image to your sheet, by clicking the empty img box and using the image-picker. 
* However FoundryVTT's image-picker doesn't allow for suppression of images in any way, so a context menu has been added for your convenience.<br>

## RENAMING STUFF
As far as attributes and spheres are concerned, you don't even need to use the item itself. Each time you change a name it'll be store there without you having to do anything.<br>
If however you want to batch rename, or apply the same 'paradigm' to different characters, then the lexicon is the way to go (see 'advanced').<br>


css class override,
sheetlogo + opacity (context menu to remove),


# ADVANCED
-> details about the lexicon usage.
-> details about alternate desc suffix