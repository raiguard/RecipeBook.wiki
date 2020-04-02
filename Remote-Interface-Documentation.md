The remote interface is named `RecipeBook`.

**HOW-TO:**

See the [Factorio documentation](https://lua-api.factorio.com/latest/LuaRemote.html) for instructions on using remote interfaces.

## Functions
### open_gui
```LUA
remote.call('RecipeBook', 'open_gui', player_index, category, object[, source_data])
```

Opens the recipe book to a given object.
#### Parameters
- player_index :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The player to open the GUI for.
- category :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The category to open to. Must be one of `crafter`, `material`, `recipe`, or 'recipe-quick-reference'.
- object :: _[InfoObject](#infoobject)_: The object to open.
- source_data :: _[SourceData](#sourcedata)_ (optional): Data to be provided when `reopen_source_event` is fired. Controls the behavior of the back button. See below for more information.

### version
```LUA
remote.call('RecipeBook', 'version')
```

Returns the current interface version. This number will increase if a backwards-incompatible change is made to the interface. Recommended usage is to check against this version number and disable compatibility if the version is higher than what you support, to avoid errors.
#### Returns
- version :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The current interface version.

## Events
Events are used by calling the remote interface when registering a handler. The call will return an event ID for that event:
```LUA
script.on_event(remote.call('RecipeBook', 'reopen_source_event'), handler)
```
As you can only call remote interfaces inside of events, unless you're registering it conditionally, the handler must be registered in `on_init` and `on_load`:
```LUA
script.on_init(function()
  if script.active_mods['RecipeBook'] and remote.call('RecipeBook', 'version') == 1 then
    script.on_event(remote.call('RecipeBook', 'reopen_source_event'), handler)
  end  
end)

script.on_load(function()
  if script.active_mods['RecipeBook'] and remote.call('RecipeBook', 'version') == 1 then
    script.on_event(remote.call('RecipeBook', 'reopen_source_event'), handler)
  end  
end)
```

### reopen_source_event
This event is called when the back button is clicked to reopen the "source" of the history. For example, when you click something in Recipe Book's search GUI and it opens the info GUI, the search GUI is marked as the "source", so when you click the back button, it will reopen that GUI. You can use this event to re-open your GUI in this manner.
#### Event table
- player_index :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The player whose GUI is being triggered.
- source_data :: _[SourceData](#sourcedata)_: The source_data table that you provided in [`open_info_gui`](#open_info_gui).

## Concepts
### InfoObject
For the `crafter`, `recipe`, and `recipe-quick-reference` GUI types, InfoObject consists of a string that is the internal prototype name of the object you want to open. For `material`, it is a two-member array:
- [1] :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The type of material - one of `fluid` or `item`.
- [2] :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The material's internal prototype name (e.g. `iron-plate`, `assembling-machine-1`).
#### Examples
Both of these are valid InfoObjects, depending on the GUI type:  
`'iron-plate'`  
`{'item', 'iron-plate'}`

### SourceData
For `crafter`, `material`, and `recipe` GUI types - a table with the following required members:
- mod_name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The name of your mod. This is for matching purposes, so that your mod only reacts to events concerning it.
- gui_name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: A name that you will use to identify which of your mod's GUIs to re-open (e.g. `main`, `quick-reference`).

Beyond these, you can include as much or as little data as you would like, as per your needs.

For each GUI that you use as a source, you will need to add a key to your mod's locale under the `[rb-remote]` section. Prefix it with `source-`, then your mod's name appended with `-`, then the gui name. Example:
```INI
[rb-remote]
source-FactoryPlanner-main=Factory Planner
source-FactoryPlanner-recipe_picker=recipe picker
```
The name that you provide in this manner will be shown in the tooltip of the back button:  
![](https://raw.githubusercontent.com/raiguard/Factorio-RecipeBook/master/screenshots/wiki/back-button-tooltip.png)

If you choose _not_ to include a `source_data` table, the back button will simply disable itself. This is appropriate when your mod's GUI does not actually close when the recipe book opens.