The remote interface is named `RecipeBook`.

The current interface version is `4`.

**HOW-TO:**

See the [Factorio documentation](https://lua-api.factorio.com/latest/LuaRemote.html) for instructions on using remote interfaces.

## Functions

### open_page
```lua
remote.call("RecipeBook", "open_page", player_index, class, name)
```

Opens the recipe book to a given page.

#### Parameters
- player_index :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The player to open the GUI for.
- class :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: One of `crafter`, `fluid`, `fuel_category`, `group`, `item`, `lab`, `mining_drill`, `offshore_pump`, `recipe`, `recipe_category`, `resource`, `resource_category`, or `technology`.
- name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The name of the object to open.

#### Returns
- was_opened :: _[boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: Whether or not the page was actually opened. If this is `false`, the page was not opened.
- error_message :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_ (optional): A short description of the problem, if `was_opened` is `false`.

### version
```lua
remote.call("RecipeBook", "version")
```

Returns the current interface version. This number will increase if a backwards-incompatible change is made to the interface. Recommended usage is to check against this version number and disable compatibility if the version is higher than what you support, to avoid errors.

#### Returns
- version :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The current interface version.