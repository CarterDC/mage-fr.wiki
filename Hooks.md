# Hooks : Listening & Calling.
a guide on how to piggyback on Foundry's API

The Foundry API provides it's own hooking system for us to take advantage of.<br/>
Most of the time, it's used to piggyback on a variety of runtime events, ranging from a simple `'hoverToken'` (the mouse entering/exiting a token area) to any Document update sent to the database, through every rendering of any Application.<br/>
But, like anything Foundry, it can be daunting at first, and there's definitely more than meets the eye. 

# The Hooks class
Although the Foundry API mentions a constructor to get new instances of the [Hooks](https://foundryvtt.com/api/Hooks.html) class, it's only used as a global constant, providing a set for static methods (and some private attributes), hence the use of a capital 'H' in the syntax `Hooks.once('init', ...` that most of us declared at some point.

Some Foundry 'events' use a `Hooks.call()` or a `Hooks.callAll()`, with a hard-coded or dynamic hookName as well as a various number of arguments.<br/>
ie :
```javascript
Hooks.callAll("init");
``` 
called at the beginning of the initialize sequence of a Game, or<br/>
```javascript
Hooks.callAll(`update${doc.documentName}`, doc, change, options, userId);
``` 
that will trigger for any document type, giving us a wide range of hookNames to deal with like 'updateActor', 'updateMacro', 'updateChatMessage'...
 
 
# Knowing what to hook
debug hooks + macro
 
<details>
  <summary>todo : list of hooks as of 0.8.8</summary>
  
  Hooks.callAll():  
  ```javascript
  //blabla
  ```
  Hooks.call()
  ```javascript
  //blabla
  ```
  Hooks.call() with interruption  
  ```javascript
  //blabla
  ```
</details>

# Listening : Where there's a hook, there's a way
declaring a hook : different syntaxes
on, once (args no args)

removing a hook, by index, by function


# Calling : When there's no hook
creating a call (dynamic calling ?)