The master config contains most of the important options that will help you fine tune performance on your server. The most up to date config can be found [here](https://github.com/BananaPuncher714/Cartographer2/blob/master/Cartographer2_Main/src/main/resources/config.yml).

### Config
- `skip-ids` - A list of map IDs that will not be used as a minimap. You can use this to reserve map ids for other plugins or such.  
- `rotate-by-default` - Whether or not a default player's minimap will rotate so the player is always facing north.  
- `blacklisted-inventories` - A list of inventories that the minimap will not be placeable in by a player, unless opped. Find the latest list of inventories [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html). Note that not all the inventories will be available in older versions.  
- `palette-debug` - If enabled, the server will print out debug information about missing materials, or invalid colors in the console when loading the palettes.  
- `render-delay` - The delay in ticks for each render of the minimap. A value of 1 means the minimap gets rendered every tick, or 20 times a second. Increasing this value may decrease load on the server.  
- `tick-limit` - How low the server can get until Cartographer pauses certain functions, like minimap rendering and chunk loading. A value of 18 means Cartographer will keep operating until the tps drops *below* 18.  
- `block-update.tick-delay` - The delay in ticks between block physics updates. Setting this to 0 or -1 will disable updating whenever a block physics event gets called. Increasing this value may decrease load on the server.
- `block-update.update-amount` - The amount of blocks that get updated per update tick. Setting this to 0 will disable updating whenever a block physics event gets called. Decreasing this value may decrease load on the server.   
- `prevent-drop` - If enabled, the players will not be able to drop the minimap.  
- `use-drop-packet` - If enabled, Cartographer will listen to the drop packet, and only prevent dropping the minimap through `Q` and `Ctrl+Q`.  
- `chunk.update-delay` - Delay in ticks for loading chunks for processing.  
- `chunk.cache-per-update` - Amount of chunks that get cached per update, if they're loaded.  
- `chunk.force-load` - If enabled, Cartographer will attempt to force-load *all* areas visible on a player's minimap, that have not been cached. This can be extremely intensive on the server.  
- `chunk.load-per-update` - The amount of chunks that will get loaded per update, if they exist on file but are not loaded.  
- `chunk.generate-per-update` - The amount of chunks that get generated per update, if the chunk does not exist.  
- `dither-missing` - If enabled, the missing map image will get dithered when rendering. Dithering will increase visual quality of images that contain gradients, but may make a simple image look worse.  
- `default-locale` - The default locale to use for the server. `default` is always available.  

### Lag optimization
If your server is lagging, and you'd like to decrease Cartographer's effect, you can try doing the following:
- Increase `render-delay` to something like `4` or `5`.
- Increase `block-update.tick-delay` to `20`, or set it to `0`.
- Decrease `block-update.update-amount` to `10`, or set it to `0`.
- Increase `chunk.update-delay` to something higher, like `40`.
- Set `chunk.force-load` to false if it isn't already.
- Decrease `chunk.cache-per-update` to something like `10`.
- Decrease `chunk.load-per-update` to something like `2`.
- Decrease `chunk.generate-per-update` to `1`.

### Cartographer Files
In addition to the config, Cartographer comes with 4 images. The `overlay`, `background`, `missing` and `disabled` images. The overlay appears over the terrain and is generally the top most element of the display. The background is what appears behind the terrain, and can be seen when the chunks are missing. The images should be **128x128** and support image formats `gif`, `png`, `jpg` and `bmp`. If you do not want to have a specific image, you can delete the picture, or replace it with a completely transparent image.  
**The overlay and background:**  
![Elements](https://i.imgur.com/KGvxypf.png)  
**The missing map**  
![Missing map](https://i.imgur.com/oNJTJUG.png)  
**The disabled map**  
![Disabled map](https://i.imgur.com/6svXSzd.png)  

---

# **[Next: Commands](https://github.com/BananaPuncher714/Cartographer2/wiki/Commands)**