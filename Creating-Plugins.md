[WIP]
## Notes
Before you start reading this guide, please remember that this is NOT a MoonSharp/Lua programming tutorial.
If you don't know on how to program in these, please check out their documentation before reading this tutorial:

[Lua Docs](https://www.lua.org/pil/contents.html)

[MoonSharp docs](https://www.moonsharp.org/getting_started.html)

## Loading your plugin into the game
You technically can just start writing typical Lua code without anything additional, and the loader will still correctly run it, but it's sometimes simpler to just leave some tasks to the LuaPlugin class.

In short, you can just ignore the LuaPlugin class altogether, but I recommend using it.

## Implementing the LuaPlugin class
LuaPlugin is by default added into the variables of your plugin, without any need for you to implement it yourself.

I'll start off with setting up the mod menu element and initializing the LuaPlugin.

```
LuaPlugin.ID = "PutIDHere"
LuaPlugin.Name = "Put the display name here"
LuaPlugin.Author = "The author of the plugin"
LuaPlugin.Version = "1.0"
LuaPlugin.Description = "Put your description here"
```

These five variables define the way your mod will appear in the mod menu. What do these do exactly?
* `LuaPlugin.ID` - This defines the ID of your mod. If not set, will default to Name with spaces removed (this will be implemented in the next update). Must not be the same as any other plugin or normal mod.
* `LuaPlugin.Name` - The name your plugin will appear as in the mod menu. Can be anything. Note that when adding an element to the mod menu, the loader will put a `[LUA]` prefix before the name you set, so for example: The set name is `MyOwnPlugin`, while the name appearing in the mod menu will be `[LUA] MyOwnPlugin`
* `LuaPlugin.Author` - The author of the mod. Set it to whatever nickname you use on the internet!
* `LuaPlugin.Version` - The version of the mod.
* `LuaPlugin.Description` - Describe what your plugin does in a few short sentences.

After you are done initializing all of these variables, call the `Init()` function, like this:
```
LuaPlugin:Init()
```
This will initialize the class and add your plugin to the mod menu.

## Begin() and Loop()
All the code you put in the `Begin()` function, will be run once the game starts up. 

Example:
```
function Begin()
  -- Your code here
end
```

What you put in `Loop()`, will be run every in-game frame. Useful if you have to check a variable (checking variables coming soon!) and/or call a method.

Example:
```
function Loop()
  -- Your code here
end
```

## CallMethod()
`CallMethod` is located in the LuaPlugin class and takes two (three in the next update) arguments: Path to the C# method you want to invoke (as a string), and the arguments for the method (as an array).
Example:
```
LuaPlugin:CallMethod("UnityEngine.Debug.Log", {"Hello, world!"})
```
Now, I'll explain what it does:
The first argument will tell the loader that you are trying to access a method `Log()` from class `Debug` in the namespace `UnityEngine`. As `Log()` in this case only takes one argument, we are passing an array with only one argument, with it being `Hello, world!`. After running, this will output `Hello, world!` in the SFS' console, available after pressing F1.