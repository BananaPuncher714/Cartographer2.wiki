If you are making a module, since it is not a plugin, you'll need a different way to run tasks and register listeners. It's also crucial that you use the Module methods, since it will allow Cartographer to easily disable your module without causing issues, like locking your jar or having repeated code run each time your module gets reloaded.

### Registering listeners
```java
public class ExampleModule extends Module {
  @Override
  public void onEnable() {
    Listener listener;
    registerListener( listener );
  }
}
```

### Registering tasks
```java
public class ExampleModule extends Module {
  @Override
  public void onEnable() {
    int tickDelay = 0;
    int tickInterval = 1;
    runTask( this::someTask, tickDelay );
    runTaskTimer( this::someRepeatingTask, tickDelay, tickInterval );
  }

  private void someTask() {
    // Task code here
  }

  private void someRepeatingTask() {
    // Task code here
  }
}
```

### Saving and loading files from the jar
You can use [Module#getResource()](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#getResource-java.lang.String-) to get InputStreams of files from within your jar, then save them using [FileUtil#saveToFile()](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/util/FileUtil.html#saveToFile-java.io.InputStream-java.io.File-boolean-). Each module is also assigned their own data folder, like plugins. It can be accessed with [Module#getDataFolder()](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#getDataFolder--).
```java
public class ExampleModule extends Module {
  private File configFile;

  @Override
  public void onEnable() {
    configFile = new File( getDataFolder(), "config.yml" );
    FileUtil.saveToFile( getResource( "config.yml" ), configFile, false );
    loadConfig();
  }

  private void loadConfig() {
    FileConfiguration config = YamlConfiguration.loadConfiguration( configFile );
    // Read whatever settings from the config.
  }
}
```

### Extra
Each module comes with a [getLogger](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#getLogger--) method too, and getters for their module description.

---

# **[Next: Commands](https://github.com/BananaPuncher714/Cartographer2/wiki/Module-Commands)**