## Notes
Before you start reading this guide, please remember that this is NOT a Lua or NLua programming tutorial.
If you don't know on how to program in these, please check out their documentation before reading this tutorial:

[Lua Docs](https://www.lua.org/pil/contents.html)

[NLua Docs](https://github.com/NLua/NLua/blob/main/README.md)

## Loading your plugin into the game
You technically can just start writing typical Lua code without anything additional, and the loader will still correctly run it, but it's sometimes simpler to just leave some tasks to the LuaPlugin class.

In short, you can just ignore the LuaPlugin class altogether, but I strongly recommend using it.

## Implementing the LuaPlugin class
A LuaPlugin's instance is by default added into the variables of your plugin, without any need for you to implement it yourself.

Let's start off with setting up the mod menu element.

```
LuaPlugin.ID = "PutIDHere"
LuaPlugin.Name = "Put the display name here"
LuaPlugin.Author = "The author of the plugin"
LuaPlugin.Version = "1.0"
LuaPlugin.Description = "Put your description here"
```

These five variables define the way your mod will appear in the mod menu. What do these do exactly?
* `LuaPlugin.ID` - This defines the ID of your mod. If not set, will default to Name with spaces removed. Must not be the same as any other plugin or normal mod.
* `LuaPlugin.Name` - The name your plugin will appear as in the mod menu. Can be anything. Note that when adding an element to the mod menu, the loader will put a `(Lua Plugin)` prefix before the name you set, so for example: The set name is `MyOwnPlugin`, while the name appearing in the mod menu will be `(Lua plugin) MyOwnPlugin`
* `LuaPlugin.Author` - The author of the mod. Set it to whatever nickname you use.
* `LuaPlugin.Version` - The version of the mod.
* `LuaPlugin.Description` - Describe what your plugin does in a few short sentences.

## Begin() and Loop()
All the code you put in the `Begin()` function, will be run once the game starts up. 

Example:
```
function Begin()
  -- Your code here
end
```

What you put in `Loop()`, will be run every in-game frame.

Example:
```
function Loop()
  -- Your code here
end
```

## Referencing C# namespaces
One of the ways to access namespaces and classes in them is to use `import`. This is its syntax:
```
import ('Assembly', 'Namespace')
```
So, if you want to import the UnityEngine namespace from the UnityEngine.CoreModule.dll assembly, this is the way to do that:
```
import ('UnityEngine.CoreModule', 'UnityEngine')
```
## Calling C# methods
With the above code example, everything that you have to do to call a method is:
```
Debug.Log('Hello, world!')
```
Keep in mind that to call a static method or to get/set any property, you have to use the `.` notation.

When calling instance methods, you have to use the `:` notation. In such case, the code will be like this:
```
example = SomeClass()
example:SomeMethod()
```
## Useful variables
`currentRocket` - Returns the currently/last controlled rocket. Using this out of World scene might result in a `nil` reference error and halt the execution of the entire plugin.

`controllingARocket` - A boolean value that is set to true when the player is controlling a rocket.

Both variables are checked and set by the loader on each frame.

Due to a minor flaw in the variable assigning system, changes to the original variables will be accessible by the script in the next frame. This is to be fixed in one of the next updates.