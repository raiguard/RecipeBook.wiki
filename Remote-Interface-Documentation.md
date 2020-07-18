The remote interface is named `RecipeBook`.

**HOW-TO:**

See the [Factorio documentation](https://lua-api.factorio.com/latest/LuaRemote.html) for instructions on using remote interfaces.

## Functions

### check_obj_valid
```lua
remote.call("RecipeBook", "check_obj_valid", class, name)
```

Checks to see if the provided object exists in the recipe book. _ALWAYS_ call this function before using `open_page`. If you provide an invalid object to `open_page`, the mod will crash!

#### Parameters
- class :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: One of `fluid`, `item`, or `recipe`.
- name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The name of the `fluid`, `item`, or `recipe` to check.

#### Returns
- valid :: _[boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: Whether or not the object is valid. If it is not valid, _do not_ call `open_page`!
- error_message :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: A short description of the problem.

### open_page
```lua
remote.call("RecipeBook", "open_page", player_index, class, name)
```

Opens the recipe book to a given page.

#### Parameters
- player_index :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The player to open the GUI for.
- class :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: One of `fluid`, `item`, or `recipe`.
- name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The name of the `fluid`, `item`, or `recipe` to open.

### version
```lua
remote.call("RecipeBook", "version")
```

Returns the current interface version. This number will increase if a backwards-incompatible change is made to the interface. Recommended usage is to check against this version number and disable compatibility if the version is higher than what you support, to avoid errors.

#### Returns
- version :: _[int](https://lua-api.factorio.com/latest/Builtin-Types.html#int)_: The current interface version.