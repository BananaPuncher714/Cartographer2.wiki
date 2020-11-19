## Frequently asked questions about Cartographer2
### How do I remove/replace the bamboo overlay on the minimap?
* You need to replace `/plugins/Cartographer2/overlay.gif` with a 128x128 transparent image, or an overlay of your choice.

### Is Cartographer compatible with other map plugins?
* Yes, in-game minimaps will not affect other map plugins since Cartographer uses only certain map ids.

### Do Cartographer minimaps work with vanilla maps?
* Yes, Cartographer minimaps will not overwrite existing maps unless you edit the config to do so.

### Is it possible to make the minimaps appear in the top left/right of the player's screen?
* No, that would require a clientside mod.

### Do minimaps work with kits and other item saving plugins?
* Yes, as long as the kit or vault preserves item NBT data.

### My server is lagging a lot
* View the [config](https://github.com/BananaPuncher714/Cartographer2/wiki/Configuration) section for more detail.

### Why does my minimap show up as black or have incorrect color?
* You may need to change palettes, since the colors and materials change over time.

### Why can't I access certain cursors like MANSION or TEMPLE?
* Those cursors came out in Minecraft versions newer than your server version.

### Why does my minimap not show the name under the cursor?
* That feature came out in Minecraft 1.13

### I'm getting strange errors about Bukkit missing methods
* Is your server version at the latest patch? Ex. 1.14.4 instead of 1.14.1 or 1.12.2 instead of 1.12

### How do I install modules?
* Add them to the `/plugins/Cartographer2/modules/` folder. View the [modules](https://github.com/BananaPuncher714/Cartographer2/wiki/Modules) section for more detail.