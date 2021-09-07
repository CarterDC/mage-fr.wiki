Datas... Datas, everywhere.

At some point in your development process, especially if you're designing a system, you're going to be confronted to Foundry's data model ; and though it makes a lot of sense once you figured it out, the first steps can be unintuitive, challenging and outright misleading at times.
So rather than explaining the theory behind it, I'm gonna attempt to demonstrate it through a classic system building approach.

# Everything is a documentData.

Let's start with a very generic template.json, no gonna dive here into resources with {value, max} pairs, nor the fact that you'll want to avoid camelCase in your types for later localization :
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
At this point you could be pretty confident that your actor instances are gonna have a type, stats and a description. 
Well no !
Least not really. What we defined in the template.json, are actually actorData templates.
Actors, like most documents, are just empty shells (with nice methods) that contain the real deal : the documentData !
DocumentData, like ItemData, ActorData, MacroData, ChatMessageData... are classes that actually contain data. They're interesting bit that's stored in the database.
```js
console.log(typeof actor.data);
// expected output: "ActorData"
```


getData()