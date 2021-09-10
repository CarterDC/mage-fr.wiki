WIP !!!<br>

_"Hey, I'm just starting a system for Foundry_... ..._for some reason my item's sheet doesn't update my item_"<br>
or "..._for some reason my sheet keeps resetting to blank_", etc...<br>
This has got to be the most common system-dev related question on the discord servers.<br>

While the fix is usually quick, we rarely take the time to answer the "_for some reason_" part of that question. As a result Foundry's data model might ended up even more arcane for the newcomers than it was beforehand.<br>

# Quick answer : 
Inside your HTML template, `{{log document}}` refers to your actual document, whether it is an instance of Actor, Item, ChatMessage, Macro, etc...<br>
And specific extensions of the DocumentSheet add references for convenience, ie: ItemSheet#getData() defines the property "item" as an other  reference to the same Document instance.<br>
BUT<br>
`{{log data}}` refers to a processed value which is under no obligation to refer to what you might think it should refer to.
As it turns out, if you did not override your getData(), `{{log data}}` should refer to a plain JS Object instance, populated from the properties of the PREPARED documentData (a bit like a deepClone, only smarter).

 For all intents and purposes it's an inert copy of actorData, itemData, etc...


What Handlebar receives from the getData() is not a reflection of your original document, it's data has been processed.

If you didn't override your getData(), you should be able to get away with 
```html
<input type="text" name="name" value="{{document.name}}" data-dtype="String"/>
<input type="text" name="data.myProperty" value="{{data.data.myProperty}}" data-dtype="String"/>
{{!-- or even --}}
<input type="text" name="data.myOtherProperty" value="{{document.data.data.myOtherProperty}}" data-dtype="Number"/> 
```
But you're not gonna be better off in the long run if you don't know why that is, and why it could also be even easier. 

```js
//in the context of a DocumentSheet instance
/** @inheritdoc */
getData(options) {
  const data = this.document.data.toObject(false);
  const isEditable = this.isEditable;
  const templateData = {
    cssClass: isEditable ? "editable" : "locked",
    editable: isEditable,
    document: this.document,
    data: data,
    limited: this.document.limited,
    options: this.options,
    owner: this.document.isOwner,
    title: this.title
  };

  return templateData;
}
```
The templateData returned by the default DocumentSheet#getData() defines 2 properties of interest in our context : 
`templateData.document` contains an instance of our Document. This object is of instance 'Actor', 'Item', etc... and can give us an access to every function this class offers.
`templateData.data` contains a plain JS Object instance, populated with all the properties of the PREPARED documentData. For all intents and purposes it's an inert copy of actorData, itemData, etc...

On top of that, specific extensions of the Document class add their own properties or shorthands : 
ItemSheet's getData defines a 'item' property as another reference to the document.

What you define in the template.json is actually the data structure for your documentData. (cf class ActorData, ItemData etc...).
actors and items don't contain much, just methods, some getters and a documentData instance in their 'data' property.
`item.data` is an instance of ItemData, it's the class containing everything that's stored in the database.
It contains a few basic properties like name, img, type, sort, permissions, effects etc... and a `data` property that's defined by your template.json according to the 'type' value you chose.
Your own properties will therefore always be in **item.data.data.myProperty**, or rather : 
```js
//in the context of an itemSheet
const itemData = this.item.data;
const itemType = itemData.type;
const myProperty = itemData.data.myProperty;
```
Of course you can still get your itemType with item.type, but that's merely a getter, and can be misleading in the beginning.
BTW, the update method, even when called from a document, still takes as parameter an object whose property key is a path relative to the documentData.
```js
//in the context of an itemSheet
await this.item.update({['data.myProperty']: newValue});
await this.item.update({['img']: newImgPath});
```

Now, you're gonna want to display and update these properties using a documentSheet. When you implement your own extension of ItemSheet or ActorSheet, you're going to get the benefits of what they already implement without you having to work too hard for it.

The default getData() function is what feeds your HTML (or handlebars) templates. You can override it in order to add your some new properties for convenience, but your entire document is already in there alongside some options.
Without overriding the getData(), your template would look like this : 
```html
<input name="name" type="text" value="{{document.name}}" data-dtype="String"/>
<input name="data.myProperty" type="text" value="{{document.data.data.myProperty}}" data-dtype="String"/> 
```
Since updates in foundry are always relative to the documentData, it's important at this point to note that **the 'name' attribute of your input elements must match a property path relative to the documentData** as well. 



Lots of tutorials/posts will have a getData() that's built on a weird model that defines `sheetData.actor = actorData`. That was mostly done to ensure a quick compatibility with older Handlebar templates after 0.8.x came out. This leads to even more confusion with Foundry's data model, but if you're starting fresh you don't have to do that anyway.



Datas... Datas, everywhere.

At some point in your development process, especially if you're designing a system, you're going to be confronted to Foundry's data model ; and though it makes a lot of sense once you figured it out, the first steps can be unintuitive, challenging and **outright misleading** at times.<br>
So rather than explaining the theory behind it, I'm gonna attempt to demonstrate it through a classic system building approach.

# Everything is a documentData.

Let's start with a very generic template.json :
```json
{
  "Actor": {
    "types": ["character"],
    "character":{
      "stats":{
        "strength": 1,
        "dexterity": 1,
        "stamina": 1
      },
      "description": ""
    }
  }
}
```
At this point you could be pretty confident that your actor instances are gonna have a type, stats and a description.<br>
Well no !<br>
As it turns out `actor.type` does return the correct value, but it's merely a 'getter' function pointing to `actor.data.type`.<br>
But neither `actor.description` or `actor.data.description` actually exist.


Least not really. What we defined in the template.json, are actually actorData templates.
Actors, like most documents, are just empty shells (with nice methods) that contain the real deal : the documentData !
DocumentData, like ItemData, ActorData, MacroData, ChatMessageData... are classes that actually contain, well, the data. They're the interesting bit that's stored in the database.
```js
console.log(actor.data.constructor.name);
// expected output: "ActorData"

console.log(Object.getPrototypeOf(actor.data));
// expected output: "DocumentData {constructor: f, ..."
```

Apparences can be misleading though, cuz `actor.type` does return our earlier defined type "character". But it's merely a getter defined in `class Actor` as ```js
  get type() {
    return this.data.type;
  }
```

getData()