All commands have their respective tab completes. For more information about the setting properties, go [here](https://github.com/BananaPuncher714/Cartographer2/wiki/Settings).  

**Ⓟ** - Player command only
**₵** - Command line only
- `/cartographer  <help|create|get|delete|reload|unload|load|module|settings> ...` - Requires `cartographer`.
  - `/cartographer help` - View all the commands relating to maps and base Cartographer. Requires `cartographer.help`.
  - `/cartographer create <id>` - Create a minimap with the given id. Minimaps can span worlds, so normally one is enough. Requires `cartographer.map.create`.
  - `/cartographer delete <id>` - Delete the minimap with the given id. Removes it from the server and from disk. Requires `cartographer.map.delete`.
  - **Ⓟ** `/cartographer get <id>` - Get a map item for the minimap with the given id. Requires `cartographer.map.get`.
  - `/cartographer get <id> <player> [slot]` - Give a map item for the minimap with the given id to the specified player with an optional slot. Requires `cartographer.map.give`.
  - `/cartographer reload` -  Reload Cartographer2's config. Requires `cartographer.reload`.
  - `/cartographer reload <id>` -  Reload a minimap. Requires `cartographer.map.reload`.
  - `/cartographer unload <id>` - Unload a minimap with the given id. Requires `cartographer.map.unload`.
  - `/cartographer load <id>` - Load an unloaded minimap with the given id. Requires `cartographer.map.load`.
  - `/cartographer module <help|list|reload|enable|disable> ...` Requires `cartographer.module`.
    - `cartographer module help` - View all commands related to modules. Requires `cartographer.module.help`.
    - `/cartographer module list` - List all the modules, regardless if they are disabled. Requires `cartographer.module.list`.
    - `/cartographer module reload` - Reload all the modules. Requires `cartographer.module.reload`.
    - `/cartographer module enable <id>` - Enable the specified module. Requires `cartographer.module.enble`.
    - `/cartographer module disable <id>` - Disable the specified module. Requires `cartographer.module.disable`.
    - `/cartographer module load <file>` - Load the specified file. Requires `cartographer.module.load`.
    - `/cartographer module unload <id>` - Unload the specified module. Requires `cartographer.module.unload`.
  - `/cartographer settings <help|set|get|setother|getother> ...` - Requires `cartographer.settings`.
    - `/cartographer settings help` - View all commands related to settings. Requires `cartographer.settings.help`.
    - **Ⓟ** `/cartographer settings set <property> <value>` - Set a setting to a given property. Requires `cartographer.settings.set.<property>`.
    - **Ⓟ**  `/cartographer settings get <property>` - Get the value of the property. Requires `cartographer.settings.get.<property>`.
    - **Ⓟ** `/cartographer settings setother <player> <property> <value>` - Set the given property of another player. Requires `cartographer.settings.setother.<property>`.
    - **Ⓟ** `/cartographer settings getother <player> <property>` - Get the value of the property of another player. Requires `cartographer.settings.getother.<property>`.
    - **₵** `/cartographer settings set <player> <property> <value>` - Set the property of another player from the console. Requires `cartographer.settings.setother.<property>`.
    - **₵** `/cartographer settings get <player> <property>` - Get the property of another player from the console. Requires `cartographer.settings.getother.<property>`.

---

# **[Next: Permissions](https://github.com/BananaPuncher714/Cartographer2/wiki/Permissions)**