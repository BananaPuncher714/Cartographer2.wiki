Modules get access to Cartographer's locale system, and can easily add their own locales. A locale file must follow the format specified [here](https://github.com/BananaPuncher714/Cartographer2/wiki/Locales).

## Getting started
A basic module that adds different locales might look something like this:
```java
public class ExampleLocaleModule extends Module {
  @Override
  public void onEnable() {
    // Save locales from jar to file first
    FileUtil.savetoFile( getResource( "en_us.yml" ), new File( getDataFolder(), "locales/en_us.yml" ), false );
    FileUtil.savetoFile( getResource( "ru_ru.yml" ), new File( getDataFolder(), "locales/ru_ru.yml" ), false );

    registerLocales();

    System.out.println( translate( Bukkit.getConsoleSender(), "test" ) );
  }

  @Override
  public Collection< Locale > getLocales() {
    List< Locale > locales = new ArrayList< Locale >();
    locales.add( convertToDefaultLocale( loadLocale( getResource( "en_us.yml" ) ) ) );
    locales.addAll( loadLocale( new File( getDataFolder(), "locales" ) ) );
    return locales;
  }
}
```

### Example locale file
An module locale file follows the same format as a regular Cartographer locale file:
```yaml
name: "English (US)"
language: "American English"
locale-code: "en_us"
messages:
  a:
    locale:
      key: "Hello, world!"
```

The key to the message would be `a.locale.key`.

### Registering locales
You'll want to save your locale files somewhere that the user can easily edit. Once you have your locales saved, and you're ready to load them, you can call `Module#registerLocales`. You'll need to implement the `getLocales` method as well.
```java
  @Override
  public Collection< Locale > getLocales() {
    List< Locale > locales = new ArrayList< Locale >();
    locales.add( convertToDefaultLocale( loadLocale( getResource( "en_us.yml" ) ) ) );
    locales.addAll( loadLocale( new File( getDataFolder(), "locales" ) ) );
    return locales;
  }
```

First, the default locale file is fetched from the jar with `getResource` and loaded with `Module#loadLocale( InputStream )`. Then, it's changed to match Cartographer's default locale with `convertToDefaultLocale` and added to our collection of locales. Next, we load a directory of our saved locale files with `Module#loadLocale( File )` which returns a collection of the loaded locales.

### Translating messages
To get a translated message for a `CommandSender`, you can use the `Module#translate( CommandSender, String )` method. To get a translated locale for a specific locale and `CommandSender`, you can use `Module#translate( String, CommandSender, String )`.
```java
Player player;

String translatedMessage = translate( player, "key.to.message" );
String forcedLocaleMessage = translate( "en_us", player, "key.to.message" );
```

Translated messages automatically parse PlaceholderAPI placeholders, and accepts varargs if your message uses java string formatting.
```java
// 'key.to.special.message': "Message to %player_name% is, %s"
String parsed = translate( player, "key.to.special.message", "Hello, world!" );
```

---

# **[Next: Settings](https://github.com/BananaPuncher714/Cartographer2/wiki/Module-Settings)**