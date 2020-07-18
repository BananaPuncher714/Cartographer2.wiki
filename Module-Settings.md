Cartographer has an internal system to manage player settings across server restarts, and also lets the settings be changed through the settings subcommand. View the [commands](https://github.com/BananaPuncher714/Cartographer2/wiki/Commands) page for more information.

### Adding custom settings
If you're using a module:
```java
public class ExampleModule extends Module {
  private SettingState setting = SettingStateBoolean.of( "some_setting", false, true );

  @Override
  public void onEnable() {
    registerSettings();
    // Startup stuff
  }

  @Override
  public SettingState< ? >[] getSettingStates() {
    return new SettingState< ? >[] { setting };
  }
}
```

If you're not using a module
```java
SettingState setting = SettingStateBoolean.of( "some_setting", false, true );
MapViewer.addSetting( setting );
```

### Accessing custom settings
To get the setting of a player, you must get the [MapViewer](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/map/MapViewer.html) of the player.
```java
Cartographer cartographer;
Player player;
MapViewer viewer = cartographer.getPlayerManager().getViewerFor( player.getUniqueId() );

String locale = viewer.getSetting( MapViewer.LOCALE );

viewer.setSetting( MapViewer.LOCALE, "en_pt" );
```

### Creating a custom setting
Your setting must extend [SettingState](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/setting/SettingState.html). [Here](https://github.com/BananaPuncher714/Cartographer2/blob/master/Cartographer2_Main/src/main/java/io/github/bananapuncher714/cartographer/core/api/setting/SettingStateBoolean.java) is a simple example. You can register it like a regular setting.

### Permissions
Cartographer automatically sets up the permissions for your settings when you register them, so you don't have to worry about that. It creates these permissions:
- `cartographer.settings.get.<setting>` - Child of `cartographer.settings.user`
- `cartographer.settings.set.<setting>` - Child of `cartographer.settings.user`
- `cartographer.settings.getother.<setting>` - Child of `cartographer.settings.admin`
- `cartographer.settings.setother.<setting>` - Child of `cartographer.settings.admin`

---

# **[Next: Events](https://github.com/BananaPuncher714/Cartographer2/wiki/Cartographer-Events)**