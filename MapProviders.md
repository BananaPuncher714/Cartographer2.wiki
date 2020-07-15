![map providers](https://i.imgur.com/5aRKWwv.png)

Map providers add content to the minimap itself. They can be used for things like showing objectives, quests or shading claims. There are 4 types:
- [MapCursorProvider](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/map/MapCursorProvider.html)
- [MapPixelProvider](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/map/MapPixelProvider.html)
- [WorldCursorProvider](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/map/WorldCursorProvider.html)
- [WorldPixelProvider](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/map/WorldPixelProvider.html)

### What they provide
- A `MapCursor` is Bukkit's interface for a cursor that gets placed directly on the map canvas.
- A [MapPixel](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/MapPixel.html) represents a pixel that covers a region of the map.
- A [WorldCursor](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/WorldCursor.html) is a cursor that represents a `Location`, and is automatically transformed to a `MapCursor` at render.
- A [WorldPixel](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/WorldPixel.html) is similar to a `MapPixel`, but also represents a region bound by 2 `Location` objects. It is converted to a `MapPixel` at render as well.

### Implementing a MapProvider
Cartographer comes with a basic `WorldCursorProvider` to display the player's current cursor. The latest version can be found [here](https://github.com/BananaPuncher714/Cartographer2/blob/master/Cartographer2_Main/src/main/java/io/github/bananapuncher714/cartographer/core/map/DefaultPlayerCursorProvider.java).
```java
public class DefaultPlayerCursorProvider implements WorldCursorProvider {
  @Override
  public Collection< WorldCursor > getCursors( Player player, Minimap map, PlayerSetting setting ) {
    Set< WorldCursor > cursors = new HashSet< WorldCursor >();
    
    MapViewer viewer = Cartographer.getInstance().getPlayerManager().getViewerFor( player.getUniqueId() );
    
    cursors.add( new WorldCursor( viewer.getSetting( MapViewer.SHOWNAME ) ? player.getName() : null, player.getLocation(), Type.WHITE_POINTER, true ) );
    return cursors;
  }
}
```
MapProviders should be lightweight and fast, since they are called *every* render for *every* player that's viewing a map, which can be up to every tick per player.

### How to register a MapProvider
Registering MapProviders is fairly simple. Call [Minimap#register](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/map/Minimap.html#register-io.github.bananapuncher714.cartographer.core.api.map.MapProvider-) with your provider to get it added.

You can get the minimaps easily, like so:
```java
Cartographer cartographer;
MapProvider provider;

for ( Minimap minimap : cartographer.getMapManager().getMinimaps().values() ) {
  minimap.register( provider );
}
```

Additionally, you can also listen to the [MinimapLoadEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/minimap/MinimapLoadEvent.html).
```java
@EventHandler
private void onEvent( MinimapLoadEvent event ) {
  MapProvider provider;
  event.getMinimap().registerProvider( provider );
}
```

---

# **[Next: Listeners, Schedulers and IO](https://github.com/BananaPuncher714/Cartographer2/wiki/Bukkit-Access)**