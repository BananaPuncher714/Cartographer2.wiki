Modules get access to Cartographer's locale system, and can easily add their own locales. A locale file must follow the format specified [here](https://github.com/BananaPuncher714/Cartographer2/wiki/Locales).

### Parsing locale files
You can create locales from locale files with [Module#loadLocale(File)](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#loadLocale-java.io.File-) and [Module#loadLocale(InputStream)](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#loadLocale-java.io.InputStream-).

```java
public class ExampleModule extends Module {
  @Override
  public void onEnable() {
    InputStream jarResource = getResource( "en_us.yml" )
    File localeFile = new File( getDataFolder(), "en_us.yml" );

    Locale internalLocale = loadLocale( jarResource );
    Locale externalLocale = loadLocale( localeFile );
  }
}
```

### Registering locales
Your module must override the [Module#getLocales](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#getLocales--) method. Next, it must call [Module#registerLocales](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#registerLocales--) within its `onEnable`, or whenever you choose to update your locales. Additionally, you should include a default locale, which you can create with [Module#converToDefaultLocale](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#convertToDefaultLocale-io.github.bananapuncher714.cartographer.core.locale.Locale-) which will create a copy, but under the default locale code.

```java
public class ExampleModule extends Module {
  @Override
  public void onEnable() {
    // Save locales to file before registering locales

    // Register locales
    registerLocales();

    // Additional stuff goes here
  }

  @Override
  public Collection< Locale > getLocales() {
    Set< Locale > locales = new HashSet< Locale >();
    InputStream jarResource = getResource( "en_us.yml" )
    File localeFile = new File( getDataFolder(), "en_us.yml" );

    Locale internalLocale = loadLocale( jarResource );
    Locale externalLocale = loadLocale( localeFile );

    // Add the internal local to the default locales
    locales.add( converToDefaultLocale( internalLocale ) );

    // Add any additional locales
    locales.add( externalLocale );

    return locales;
  }
}
```

### Using locales
Now that you've registered your locales, you can use [Module#translate](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#translate-org.bukkit.command.CommandSender-java.lang.String-java.lang.Object...-) and [Module#translateAndSend](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/module/Module.html#translateAndSend-org.bukkit.command.CommandSender-java.lang.String-java.lang.Object...-) to send translated messages to users.

```yaml
name: "English (US)"
language: "American English"
locale-code: "en_us"
messages:
  a:
    locale:
      key: "Hello, world!"
```

```java
public class ExampleModule extends Module {
  @Override
  public void onEnable() {
    // Startup stuff
  }

  public void doSomething() {
    Player player;
    translateAndSend( player, "a.test.key" );
  }
}

```

The translated message will not send if it doesn't exist, or is empty. The translate methods also take varargs, if your translated message uses string formatting. Lastly, it will also translate any placeholders if PlaceholderAPI is installed.

---

# **[Next: Settings](https://github.com/BananaPuncher714/Cartographer2/wiki/Module-Settings)**