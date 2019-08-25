# Using the Cartographer 2 API
This tutorial will guide you through on how to integrate Cartographer 2 with your plugin.
## First steps
Add `Cartographer2` as a dependency in your plugin.yml.

## References
* [MinimapManager](https://github.com/BananaPuncher714/Cartographer2/blob/master/io/github/bananapuncher714/cartographer/core/MinimapManager.java)
* [Minimap](https://github.com/BananaPuncher714/Cartographer2/blob/master/io/github/bananapuncher714/cartographer/core/map/Minimap.java)
* [LocalCursorProvider](https://github.com/BananaPuncher714/Cartographer2/blob/master/io/github/bananapuncher714/cartographer/core/api/map/LocalCursorProvider.java)
* [WorldCursorProvider](https://github.com/BananaPuncher714/Cartographer2/blob/master/io/github/bananapuncher714/cartographer/core/api/map/WorldCursorProvider.java)
* [MapPixelProvider](https://github.com/BananaPuncher714/Cartographer2/blob/master/io/github/bananapuncher714/cartographer/core/api/map/MapPixelProvider.java)
* [Events](https://github.com/BananaPuncher714/Cartographer2/tree/master/io/github/bananapuncher714/cartographer/core/api/events)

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
![local cursor demo](https://i.imgur.com/TOqnLdG.png)  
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
![world cursor demonstration](https://i.imgur.com/YjqN2E1.png)  
This will detect all entities near the player and show them on the map as blue pointers.

## Creating pixels
With `MapPixelProviders`, you can add pixels directly onto the map as well.
```Java
minimap.registerPixelProvider( new MapPixelProvider() {
    @Override
    public Collection< MapPixel > getMapPixels( Player player, Minimap map ) {
        Set< MapPixel > pixels = new HashSet< MapPixel >();
				
        for ( int x = 0; x < 256; x++ ) {
            for ( int y = 0; y < 256; y++ ) {
                int rgb = ( x + y ) / 2;
                pixels.add( new MapPixel( x, y, new Color( rgb, rgb, rgb, 85 ) ) );
            }
        }
				
        return pixels;
    }
} );
```
![map pixel demonstration](https://i.imgur.com/wWx1vju.png)  
This will create a semi transparent gradient across the entire minimap.

## Events
Cartographer 2 adds two events for whenever chunks get loaded, the `ChunkProcessedEvent` and the subclass `ChunkLoadedEvent`. The `ChunkProcessedEvent` is called whenever a chunk gets processed and stored in memory while the `ChunkLoadedEvent` is only called whenever a chunk has been loaded from file. You can access the `ChunkData` and modify the data, but it is not recommended unless you know what you are doing. Additionally, you can access the `MapDataCache` of a minimap and set a `ChunkNotifier`, which listens for chunk loading directly or set a `ChunkDataProvider`, which is what processes raw ChunkSnapshots and converts it into a `ChunkData` object.

## MapSettings
You can edit the settings of a minimap through their `MapSettings`, which allows you to change options such as rotation, and zoom management.