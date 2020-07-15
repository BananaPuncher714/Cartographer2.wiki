All opped players get `cartographer.admin` by default. All regular users get `cartographer.settings.user` by default.  


### General permissions
- `cartographer` - Allows access to the cartographer command.
- `cartographer.admin` - Master permission.
- `cartographer.reload` - Reload Cartographer2's settings and images.
- `cartographer.help` - View all the map and regular commands.

### Map permissions
- `cartographer.map` - Allows access to the map related commands.
- `cartographer.map.admin` - Master permission for maps.
- `cartographer.map.list` - List all minimaps.
- `cartographer.map.reload` - Reload a minimap.
- `cartographer.map.unload` - Unload a minimap.
- `cartographer.map.load` - Load a minimap.
- `cartographer.map.give` - Give a minimap to someone. Inherits `cartographer.map.get`
- `cartographer.map.get` - Get a minimap for yourself.
- `cartographer.map.create` - Create a new minimap.
- `cartographer.map.delete` - Delete a minimap.

### Module permissions
- `cartographer.module` - Allows access to the module sub-command.
- `cartographer.module.admin` - Master permission for modules.
- `cartographer.module.help` - View all the commands relating to modules.
- `cartographer.module.list` - List all modules.
- `cartographer.module.reload` - Reload all modules. Inherits `cartographer.module.load` and `cartographer.module.unload`
- `cartographer.module.load` - Load a given module.
- `cartographer.module.unload` - Unload a given module.
- `cartographer.module.disable` - Disable a given module.
- `cartographer.module.enable` - Enable a given module.

### Setting permissions
- `cartographer.settings` - Allows access to the settings sub-command.
- `cartographer.settings.admin` - Master permission for settings
- `cartographer.settings.user` - Inherits `cartographer.settings.get.<property>` and `cartographer.settings.set.<property>` for Cartographer properties. Does not inherit properties set by modules.
- `cartographer.settings.help` - View all the commands related to settings.
- `cartographer.settings.set` - Set and get the values for properties of yourself. Inherits `cartographer.settings.get`
- `cartographer.settings.get` - Get the values for properties of yourself.
- `cartographer.settings.setother` - Set and get values for properties of other people and yourself. Inherits `cartographer.settings.getother` and `cartographer.settings.set`
- `cartographer.settings.getother` - Get the values for properties of others and yourself. Inherits `cartographer.settings.get`

### Setting properties
A list of all the cartographer setting permissions.
- `cartographer.settings.set.cursor` - Set the value for the cursor property of yourself. `true` by default. Inherits `cartographer.settings.get.cursor`.
- `cartographer.settings.get.cursor` - Get the value for the cursor property of yourself. `true` by default
- `cartographer.settings.setother.cursor` - Set the value of the cursor property for another player. Inherits `cartographer.settings.getother.cursor`.
- `cartographer.settings.getother.cursor` - Get the value of the cursor property for another player. Inherits `cartographer.settings.getother`.
- `cartographer.settings.set.rotate` - Set the rotate property for yourself. `true` by default. Inherits `cartographer.settings.get.rotate`.
- `cartographer.settings.get.rotate` - Get the value for the rotate property of yourself. `true` by default
- `cartographer.settings.setother.rotate` - Set the value of the rotate property for another player. Inherits `cartographer.settings.getother.rotate`.
- `cartographer.settings.getother.rotate` - Get the value of the rotate property for another player. Inherits `cartographer.settings.getother`.
- `cartographer.settings.set.showname` - Set the showname property for yourself. `true` by default. Inherits `cartographer.settings.get.showname`.
- `cartographer.settings.get.showname` - Get the value for the showname property of yourself. `true` by default
- `cartographer.settings.setother.showname` - Set the value of the showname property for another player. Inherits `cartographer.settings.getother.showname`.
- `cartographer.settings.getother.showname` - Get the value of the showname property for another player. Inherits `cartographer.settings.getother`.
- `cartographer.settings.set.locale` - Set the locale for yourself. `true` by default. Inherits `cartographer.settings.get.locale`.
- `cartographer.settings.get.locale` - Get the locale for yourself. `true` by default
- `cartographer.settings.setother.locale` - Set the locale for another player. Inherits `cartographer.settings.getother.locale`.
- `cartographer.settings.getother.locale` - Get the locale for another player. Inherits `cartographer.settings.getother`.

---

# **[Next: Minimaps](https://github.com/BananaPuncher714/Cartographer2/wiki/Minimaps)**