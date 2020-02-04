The remote interface is named `RecipeBook`.

**HOW-TO:**

See the [Factorio documentation](https://lua-api.factorio.com/latest/LuaRemote.html) for instructions on using remote interfaces.

## Functions
### open_gui
```LUA
remote.call('RecipeBook', 'open_gui', type, category, object_name[, source_data])
```

Opens the recipe book to a given object.
#### Parameters
- type :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The type of GUI to open. Must be one of `search` or `info`.
- category :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The category to open to. Optional if type is `search`, in which case it will open to the default 
- object_name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The internal prototype name of the object to open to (e.g. `iron-plate` or `assembling-machine-3`).
- source_data :: _[source_data](#source_data-table)_ (optional): Data to be provided when `reopen_source_event` is fired. See below for more information.
#### Returns
- success :: _[boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: If the GUI was successfully opened.

### reopen_source_event
```LUA
remote.call('RecipeBook', 'reopen_source_event')
```

Returns an event ID for the [`reopen_source_event`](#reopen_source_event-1) event.

## Events
### reopen_source_event
This event is called when the back button is clicked to reopen the "source" of the history. For example, when you click something in Recipe Book's search GUI and it opens the info GUI, the search GUI is marked as the "source", so when you click the back button, it will reopen that GUI. You can use this event to re-open your GUI in this manner.
#### Event table
- player_index :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The player whose GUI is being triggered.
- source_data :: _[source_data](#source_data-table)_: The source_data table that you provided in [`open_gui`](##open_guitype-category-object_name-source_data).

## source_data table
The `source_data` table has a few required members:
- mod_name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The name of your mod. This is used purely for matching purposes.
- gui_name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: A name that you will use to identify which of your mod's GUIs to re-open (e.g. `main`, `quick-reference`).

Beyond these, you can include as much or as little data as you would like, as per your needs.

For each GUI that you use as a source, you will need to add a key to your mod's locale under the `[rb-remote]` section. Prefix it with `source-`, then your mod's name appended with `-`, then the gui name. Example:
```INI
[rb-remote]
source-FactoryPlanner-main=Factory Planner
source-FactoryPlanner-recipe_picker=recipe picker
```
The name that you provide in this manner will be shown in the tooltip of the back button:  
_TODO: ADD IMAGE_

If you choose _not_ to include a `source_data` table, the back button will simply disable itself. This is appropriate when your mod's GUI does not actually close when the recipe book opens.