Cartographer comes with a few events if you want to catch or cancel anything.

### Cartographer events
- [CartographerEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/CartographerEvent.html) - Parent event for all Cartographer events.

### Chunk events
- [ChunkLoadEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/chunk/ChunkLoadedEvent.html) - Called after a chunk has been loaded from the file or externally.
- [ChunkPreProcessEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/chunk/ChunkPreProcessEvent.html) - Called before a task gets submitted to the executor service to render a chunk.
- [ChunkProcessedEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/chunk/ChunkProcessedEvent.html) - Called whenever a chunk has been finished processing, not when loaded from file.

### Player events
- [MapViewerEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/player/MapViewerEvent.html) - Parent event for all MapViewer events.
- [MapViewerCreateEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/player/MapViewerCreateEvent.html) - Called when a MapViewer gets created or loaded from file.
- [MapViewerChangeSettingEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/player/MapViewerChangeSettingEvent.html) - Called whenever a MapViewer changes a setting, either programmatically or through user commands.

### Minimap events
- [MinimapEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/minimap/MinimapEvent.html) - Parent event for all minimap events.
- [MinimapLoadEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/minimap/MinimapLoadEvent.html) - Called after a minimap gets completely loaded.
- [MinimapUnloadEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/minimap/MinimapUnloadEvent.html) - Called before a Minimap gets unloaded.
- [MinimapDeleteEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/minimap/MinimapDeleteEvent.html) - Called before a Minimap is about to be deleted.
- [MapUpdateBlockEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/minimap/MapUpdateBlockEvent.html) - Called before updating of a block starts for a given Minimap with the MapPalette provided.

### Renderer events
- [CartographerRendererEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/renderer/CartographerRendererEvent.html) - Parent event for all Cartographer renderer events.
- [CartographerRendererCreateEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/renderer/CartographerRendererCreateEvent.html) - Called whenever a new CartographerRenderer has been created.
- [CartographerRendererActivateEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/renderer/CartographerRendererActivateEvent.html) - Called whenever a map is in a player's hand and gets activated.
- [CartographerRendererDeactivateEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/renderer/CartographerRendererDeactivateEvent.html) - Called whenever a map is no longer in a player's hand and gets deactivated.
- [CartographerRendererInteractEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/renderer/CartographerRendererInteractEvent.html) - Called whenever a player attempts to interact with a CartographerRenderer when there is a menu active.
- [CartographerRendererDisabledEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/renderer/CartographerRendererDisabledEvent.html) - Called whenever the renderer is attempting to render a disable map, such as when the player is in a blacklisted world.

### Locale events
- [DefaultLocaleChangeEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/locale/DefaultLocaleChangeEvent.html) - Called when the default locale changes, either in the config or programmatically.
- [LocaleFinishReloadEvent](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/events/locale/LocaleFinishReloadEvent.html) - Called after the [LocaleManager](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/locale/LocaleManager.html) finishes reloading all locales from file and modules.