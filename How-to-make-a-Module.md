# What makes up a module?
A module is a jar which server owners can put inside their `/plugins/Cartographer2/modules/` folder. It acts as an addon that provides integration with Cartographer2 and can provide new features or add support for other plugins.
## File Structure
A module has a similar structure to a plugin, except instead of the `plugin.yml`, it uses a `module.json`, and instead of having a `JavaPlugin` as an entry point, a module has a `Module`.
### module.json
The module.json contains the name, main, description, version, author, website, and dependencies of a module. The website and dependencies are optional. An example `module.json` looks like this:
```json
{
    "name": "EventDisplay",
    "main": "io.github.bananapuncher714.cartographer2.module.eventdisplay.EventDisplayModule",
    "version": "1",
    "author": "BananaPuncher714",

    "description": "Debug BlockPhysicsEvents",
    "website": "aaaaahhhhhhh.com",
    "depend": []
}
```
You can include a website, and a list of dependencies, much like a regular plugin.yml. The `main` should point to the entry class that extends `Module`.
## Extending the Module
An example module looks like this:
```java
public class EventDisplayModule extends Module {
	@Override
	public void onEnable() {
	}
}
```
All modules *must* override the `onEnable` method, and *must* have an empty constructor. Modules also have a list of useful methods:
* `Cartographer getCartographer()` - Get the main `Cartographer` instance
* `File getDataFolder()` - Get the folder where all data can be stored
* `ModuleDescription getDescription()` - Get the `ModuleDescription` which contains info stored in the `module.json`
* `void registerListener( Listener listener )` - Register a `Listener` to listen for events
* `InputStream getResource( String mrl )` - Get a resource from the jar of the module. You can save it using the [FileUtil.saveToFile()](https://github.com/BananaPuncher714/Cartographer2/blob/38bb39bc5ea14d0255407fe7cfedea4eb4cdb158/io/github/bananapuncher714/cartographer/core/util/FileUtil.java#L31) method.
* `PluginCommand getCommand( String id )` - Get a `PluginCommand`. This may be an existing command. If none is found, then a new one will be created and registered.

## Examples
* [EventDisplay](https://github.com/BananaPuncher714/UpdateDisplayModule)