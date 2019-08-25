# Where to get started
Cartographer 2 is always expanding and may change in the future! Be sure to check back on this page for any reference!
## Creating a minimap
Once you have Cartographer 2 installed, go into your game and run the command `/cartographer create <id>` where `<id>` is an id you chose to identify your minimap. It should send you a success message saying a minimap with your id has been created and registered.

Now that you've created your map, you need to get an item so you can actually see it. Run the command `/cartographer give <id>` where `<id>` is the id of the map you just created. This will give you a special map that will only show the minimap. You can zoom in and out using left/right click.

## Editing a minimap
```YAML
# The display name of the map
name: "&aDefault Minimap"

# A list of palettes that this minimap will use
palettes:
- "palette-1.13.2"

# The default zoom level
default-zoom: ONE
# Whether or not you can cycle through all the zooms
circular-zoom: false
# The zoom scales allowed
allowed-zooms:
#- SIXTY_FOURTH
#- THIRTY_SECONDTH
#- SIXTEENTH
- EIGHTH
- FOURTH
- HALF
- ONE
- TWO
- FOUR
- EIGHT
- SIXTEEN
```
The minimap config can be found inside your `/plugins/Cartographer2/maps/<id>/` folder. 

## Permissions
* `cartographer.admin` - Allows the player to run the commands

## Commands
* `/cartographer create <id>` - Create a new minimap with the given id
* `/cartographer get <id>` - Get an item for the minimap with the given id