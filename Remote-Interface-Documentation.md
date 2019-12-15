_WORK IN PROGRESS_

Editor Extensions includes various remote interfaces to listen for internal mod events, aid with compatibility, and invoke events within the mod.

**HOW-TO:**

See the [Factorio documentation](https://lua-api.factorio.com/latest/LuaRemote.html) for instructions on using remote interfaces.

**Event Interfaces**

Every interface that begins with `E:` is an event interface, which are used a little differently from regular interface functions. These interfaces are used to listen for internal mod events. To listen for an event interface, add the following code to your `script.on_init` and `script.on_load` functions:

```
if remote.interfaces['ee_infinity_loader'] then
  script.on_event(remote.call('ee_infinity_loader', 'on_loader_snapped'), handler_func)
end
```
(Change the names to match the interface you're actually using)

In this example, `handler_func` will be called every time a loader snaps. Here is what the full code should look like:

```
local function handler_func(e)
  -- do stuff...
end

script.on_init(function()
  if remote.interfaces['ee_infinity_loader'] then
    script.on_event(remote.call('ee_infinity_loader', 'on_loader_snapped'), handler_func)
  end
end)

script.on_load(function()
  if remote.interfaces['ee_infinity_loader'] then
    script.on_event(remote.call('ee_infinity_loader', 'on_loader_snapped'), handler_func)
  end
end)
```
PS: I personally recommend using my [event library](https://github.com/raiguard/SmallFactorioMods/blob/master/EventLibrary/event.lua) to make handling these far easier.

## ee_infinity_loader
### get_loader_entities
`remote.call('ee_infinity_loader', 'get_loader_entities', entity)`

Gets all of the entities for a specific loader.

#### Parameters
- surface :: _[LuaSurface](https://lua-api.factorio.com/latest/LuaSurface.html)_: The surface that the loader is on.
- position :: _[LuaSurface](https://lua-api.factorio.com/latest/LuaSurface.html)_: The position of the loader. 

#### Returns
- loader :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The loader entity.
- inserters :: array of _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The invisible inserter entities.
- chest :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The invisible infinity chest entity.
- combinator :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The invisible constant combinator entity. This is the entity that players actually interact with.

### get_belt_type
`remote.call('ee_infinity_loader', 'get_belt_type', entity)`

Gets the belt type of a specific entity.

#### Parameters
- entity :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The entity to check.

#### Returns
- belt_type :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The detected belt type. If it cannot determine the belt type, it will print an error message to the console with instructions on how to report the error.

### add_to_blacklist
`remote.call('ee_infinity_loader', 'add_to_blacklist', name)`

Adds the specified entity to the snapping blacklist. Infinity loaders will not snap to entities with this name.

#### Parameters
- name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The entity name to blacklist.

### remove_from_blacklist
`remote.call('ee_infinity_loader', 'remove_from_blacklist', name)`

Removes the specified entity from the snapping blacklist. Infinity loaders will be able to snap to them again.

#### Parameters
- name :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: The entity name to un-blacklist.

### get_blacklist
`remote.call('ee_infinity_loader', 'get_blacklist')`

Returns the entity blacklist.

#### Returns
- blacklist :: dictionary _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_ -> _true_: The entity blacklist.

### E: on_loader_snapped
`remote.call('ee_infinity_loader', 'on_loader_snapped')`

Event that is called when a loader snaps.

#### Contains
- loader :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The loader that was snapped.
- snapped_to :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The entity that the loader snapped to.

<!-- URL stub:  https://lua-api.factorio.com/latest/  -->