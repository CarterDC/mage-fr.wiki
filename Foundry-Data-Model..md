Datas... Datas, everywhere.

At some point in your development process, especially if you're designing a system, you're going to be confronted to Foundry's data model ; and though it makes a lot of sense once you figured it out, the first steps can be unintuitive, challenging and outright misleading at times.
So rather than explaining the theory behind it, I'm gonna attempt to demonstrate it through a classic system building approach.

# Everything is a documentData.

template.json :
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

getData()