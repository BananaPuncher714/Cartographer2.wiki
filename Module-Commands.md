Modules do not handle commands like regular plugins. Instead, you need to create a [CommandBase](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/command/CommandBase.html), then register it through the `Module#registerCommand` method.

### Registering a command
You can add aliases and set the permission and description of the command.
```java
public class ExampleModule extends Module {
  @Override
  public void onEnable() {
    PluginCommand command = new CommandBase( "examplecommand" )
        .setPermission( "example.module.permission" )
        .setDescription( "An example command" )
        .build();
    
    command.setExecutor( this::executeCommand );

    registerCommand( command );
  }

  private boolean executeCommand( CommandSender sender, Command command, String label, String[] args ) {
    // Do whatever when your command gets ran
    return false;
  }
}
```

### Using the SubCommand Framework
Cartographer2 offers a command framework if you choose to. It provides automatic tab completion and follows a pattern similar to Mojang's Brigadier. Cartographer's [main command](https://github.com/BananaPuncher714/Cartographer2/blob/master/Cartographer2_Main/src/main/java/io/github/bananapuncher714/cartographer/core/command/CommandCartographer.java) utilizes this framework. Take a look at the [javadocs](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/command/SubCommand.html) for more information.

---

# **[Next: Permissions](https://github.com/BananaPuncher714/Cartographer2/wiki/Module-Permissions)**