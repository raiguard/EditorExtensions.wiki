_WORK IN PROGRESS_

Editor Extensions includes various remote interfaces to listen for internal mod events, aid with compatibility, and invoke events within the mod.

Each heading is the interface name, and each function is explained.

## ee_infinity_loader
### create_loader
`remote.call('ee_infinity_loader', 'create_loader', type, mode, surface, position, direction, force, setup_loader)`

Creates a new infinity loader.

**Parameters**  
- type :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: Belt type of the new loader. You can get the belt type of a specific entity by using the `get_belt_type` interface. If you specify a nonexistent belt type, it will crash.
- mode :: _[string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)_: One of `input` or `output`.
- surface :: _[LuaSurface](https://lua-api.factorio.com/latest/LuaSurface.html)_: Surface to create the loader on.
- position :: _[Position](https://lua-api.factorio.com/latest/Concepts.html#Position)_: Position to create the loader at.
- direction :: _[defines.direction](https://lua-api.factorio.com/latest/defines.html#defines.direction)_: Direction the mouth of the loader will face.
- force :: _[ForceSpecification](https://lua-api.factorio.com/latest/Concepts.html#ForceSpecification)_: Force that the new loader will belong to.
- setup_loader :: _[boolean](https://lua-api.factorio.com/latest/Builtin-Types.html#boolean)_ (optional): If _true_, the loader's internals will be updated after creation so it can begin working. If not provided, `update_loader_inserters` and `update_loader_filters` must be called before the entity will actually work.
#### Returns
- loader :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The loader entity.
- inserters :: array of _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The invisible inserter entities.
- chest :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The invisible infinity chest entity.
- combinator :: _[LuaEntity](https://lua-api.factorio.com/latest/LuaEntity.html)_: The invisible constant combinator. This is the entity that players actually interact with.

_TODO: Write the rest of it..._

<!-- URL stub:  https://lua-api.factorio.com/latest/  -->