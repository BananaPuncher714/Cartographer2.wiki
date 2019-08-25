# Using the Cartographer 2 API
This tutorial will guide you through on how to integrate Cartographer 2 with your plugin.
## First steps
Add `Cartographer2` as a dependency in your plugin.yml.

## Getting started with minimaps
In Cartographer, the `Minimap` is the basic object that controls what players see, and what gets displayed. You can access the minimaps through the `MinimapManager`. Here is a basic demo showing how to create a new minimap:
```Java
Cartographer cartographerMain = Cartographer.getInstance();
MinimapManager minimapManager = cartographerMain.getMapManager();
Minimap minimap = minimapManager.constructNewMinimap( "test_map" );
ItemStack mapItem = minimapManager.getItemFor( minimap );
```
Through this method, you can create new minimaps and get the items for them. You can also get existing minimaps like so:
```Java
Minimap minimap = minimapManager.getMinimaps().get( "test_map" );
```

## Customizing the minimap
Now that you have a minimap, we can start customizing it to show things such as custom markers, or color in certain areas.

### Creating cursors
There are 2 different type of cursor providers, a `LocalCursorProvider` and a `WorldCursorProvider`. The `LocalCursorProvider` adds cursors directly onto the map itself, while the `WorldCursorProvider` adds cursors that are bound to the world.
`LocalCursorProviders` are simple and can be created then registered like this:
```Java
minimap.registerLocalCursorProvider( new LocalCursorProvider() {
    @Override
    public Collection< MapCursor > getCursors( Player player, Minimap minimap ) {
        Set< MapCursor > cursors = new HashSet< MapCursor >();
        cursors.add( new MapCursor( ( byte ) 10, ( byte ) 10, MapUtil.getDirection( 90 ), Type.WHITE_CIRCLE, true, "Local cursor" ) );
        return cursors;
    }
} );
```
The `MapCursor` is a bukkit object and can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/map/MapCursor.html). The `MapUtil#getDirection` method is a utility class to convert degrees into a byte for the `MapCursor` constructor.

As for the WorldCursorProvider, you can create them like so:
```Java
minimap.registerWorldCursorProvider( new WorldCursorProvider() {
    @Override
    public Collection< RealWorldCursor > getCursors( Player player, Minimap map ) {
        Set< RealWorldCursor > cursors = new HashSet< RealWorldCursor >();

        for ( Entity entity : player.getNearbyEntities( 10, 10, 10 ) ) {
            RealWorldCursor entityCursor = new RealWorldCursor( entity.getName(), entity.getLocation(), Type.BLUE_POINTER, true );
            cursors.add( entityCursor );
        }

        return cursors;
    }
} );
```
This will detect all entities near the player and show them on the map as blue pointers.
