Palettes are what controls the coloring for the blocks. A palette consists of a list of transparent materials, and a list of blocks with their color that should appear on the minimap.

### Color Format
Palettes support colors in 3 different formats. Hex, RGB and Integer.
- Hex: `#ABCDEF` - A hashtag followed by 6 hex characters, `0-9a-fA-F`.
- RGB: `( 255, 0, 126 )` - 3 numbers separated by non digits.
- Integer: `16147430` - Any number between `0` and `16777215` inclusive.

### Material Format
Materials can be specified by their name or id, for older versions. Additionally, for older versions that use data values, you can add a comma and a number after to specify a data value.
- `WHITE_TERRACOTTA` - Current materials
- `STONE,-1` - Material with a data value. -1 applies to all data values.
- `3:1` - Material and data value as a number. `3:1` corresponds to coarse dirt.


### Palette Format
Each palette file contains a `default-color`, `transparent` and `colors` section. The default color represents what color is used for unknown blocks, and is normally `TRANSPARENT`. This is the only option that `TRANSPARENT` is valid. The `transparent` section is a list of material. The `colors` section consists of a material as a key, and a color as the value. All the available palettes can be found [here](https://github.com/BananaPuncher714/Cartographer2/tree/master/Cartographer2_Main/src/main/resources/data/palettes). When the server starts up, Cartographer will also generate a `vanilla` palette, which will be saved if it doesn't exist, to the palettes folder. Lastly, the `default` palette is always available, and cannot be changed, which relies on internal block colors, but is not always accurate.

To create your own palette, copy one of the palettes in the repository, edit the values to your liking, and place in `/plugins/Cartographer2/palettes/`. Then, reload the plugin, and add the palette to the config of any minimaps you want. Next, reload the minimap and the changes should appear whenever the minimap updates the blocks or loads new chunks. It is recommended to enable the `palette-debug` option in the master config, and removing any unwanted palettes to help determine what materials are missing or misspelled.

---

# **[Next: Settings](https://github.com/BananaPuncher714/Cartographer2/wiki/Settings)**