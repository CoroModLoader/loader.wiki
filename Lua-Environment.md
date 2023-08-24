This page describes available APIs and special methods you can implement in your `init.lua`.

# Special Functions

The following functions can be implement in your `init.lua` and are called by the <kbd>loader</kbd> if they exist.

## `ready`

This function is called after all game classes have loaded.  

<table>
<tr>
<th>Example (init.lua)</th>
</tr>
<tr>
<td>

```lua
function ready()
  -- code to run on ready
end
```

</td>
</tr>
</table>

## `unload`

This function is called when your mod is unloaded from the mod-manager.  
You should clean up all changes your mod made to the game here.

<table>
<tr>
<th>Example (init.lua)</th>
</tr>
<tr>
<td>

```lua
function unload()
  -- restore any changes made to the game here
end
```

</td>
</tr>
</table>

> It is recommended to make use of this function when implementing a mod that does not require a restart to be loaded/unloaded.  

## `load`

There is no special function that is called when the mod is loaded, instead all the code inside of the `init.lua` that is not inside a function will be called.

<table>
<tr>
<th>Example (init.lua)</th>
</tr>
<tr>
<td>

```lua
function ready()
  -- not called on load
end

print("Im called on load!")
```

</td>
</tr>
</table>

# require

The `require()` call when used from a mod differs from lua's default implementation.  

First off, all calls to `require()` are partially sandboxed by default, meaning you can only require files that are in the same directory of the directory your `init.lua` resides in. 

> Sub-Directories are also supported: `<mod-folder>/a/b.lua` would become `require('a.b')`.

## Game Files

In case you want to require files used by the game (i.e. `classes.modules.interface.menuBuilder`) you should prefix the module name with `:`.

<table>
<tr>
<th>Example</th>
</tr>
<tr>
<td>

```lua
local menu_builder = require(":classes.modules.interface.menuBuilder")
```

</td>
</tr>
</table>

### Bypassing Hooks

In some cases other mods might intercept your call to require the game file and modify it in such a way that you can't properly work with it.  
To circumvent this, prefix the require with `!`.

<table>
<tr>
<th>Example</th>
</tr>
<tr>
<td>

```lua
local menu_builder = require(":!classes.modules.interface.menuBuilder")
```

</td>
</tr>
</table>

## Utility Mods

Some mods are "utility" mods, meaning they don't actively modify the game but are instead intended to be used by other mods.  
In case you depend on such a mod, you can access it's files by writing your require as `@<name>:<file>`.

<table>
<tr>
<th>

`<Game-Dir>/mods/util_mod/util.lua`

</th>
<th>

`<Game-Dir>/mods/your_mod/init.lua`

</th>
</tr>
<tr>
<td>

```lua
local T = {}

function T:some_util_func()
  -- ...
end

return T
```

</td>
<td>

```lua
local util = require("@util_mod:util")

util:some_util_func()
```

</td>
</tr>
</table>
