Modules do not handle commands like regular plugins. Instead, you need to create a [CommandBase](https://bananapuncher714.github.io/Cartographer2/io/github/bananapuncher714/cartographer/core/api/command/CommandBase.html), then register it through the `Module#registerCommand` method.

## Cartographer SubCommmand Framework
Cartographer2 offers a command framework that features flexible command trees with lots of customization and automatic tab completion. It is heavily inspired by Mojang's Brigadier framework.

### Registering a command
The first thing that you'll want to do is to create a `CommandBase` object. It contains information about the command, such as any alises, the description, and permission.
```java
CommandBase base = new CommandBase( "examplecommand" )
    .setPermission( "example.module.permission" )
    .setDescription( "An example command" );
```

You can then turn it into a `PluginCommand` with the `CommandBase#build()` method, and then register it in your module like so:
```java
PluginCommand command = base.build();
registerCommand( command );
```

Now when you load the module, you can run the command normally(`/examplecommand`) or directly with `/Cartographer2:<module_id>:examplecommand`. It doesn't do anything, because no subcommand has been assigned yet.

### Creating a SubCommand
You can create a `SubCommand` and set it to the `CommandBase` like so:
```java
SubCommand subCommand = new SubCommand( "examplecommand" ).defaultTo( this::execute );

base.setSubCommand( subCommand );
```

The `defaultTo` method accepts a function like this:
```java
private void execute( CommandSender sender, String[] args, CommandParameters parameters ) {
  // Command logic here
}
```

Naturally, you'd probably want it to do a bit more such as adding multiple arguments.
```java
SubCommand subCommand = new SubCommand( "examplecommand" )
    .add( new SubCommand( "argument1" ).defaultTo( this::executeArg1 ) )
    .add( new SubCommand( "argument2" ).defaultTo( this::executeArg2 ) )
    .add( new SubCommand( "argument3" ).defaultTo( this::executeArg3 ) )
    .whenUnknown( this::unknownArgument )
    .defaultTo( this::execute );
```

Running the command with any of the specified arguments will call the corresponding method, or the default/unknown argument otherwise. Cartographer2 will also automatically generate the tab completes as well, so it's a lot easier to navigate large command trees. If you want to add a dynamic argument, such as a player's name, you can use an `InputValidator` in place of a string when creating a `SubCommand`.
```java
SubCommand subCommand = new SubCommand( "examplecommand" )
    .add( new SubCommand( new InputValidatorPlayer() ).defaultTo( this::executeWithPlayerArgument ) )
    .whenUnknown( this::unknownArgument )
    .defaultTo( this::execute );
```

If you want to restrict certain subcommands based on who is running the command, you can use `SenderValidator` objects to control who has access.
```java
SubCommand subCommand = new SubCommand( "examplecommand" )
    .addSenderValidator( new SenderValidatorPlayer() )
    .addSenderValidator( new SenderValidatorPermission( "example.permission" ) )
    .add( new SubCommand( new InputValidatorPlayer() ).defaultTo( this::executeWithPlayerArgument ) )
    .whenUnknown( this::unknownArgument )
    .defaultTo( this::execute );
```

### Command Executables
Now that you know how to build complex command trees, you're probably wondering how to get and use the arguments. A `CommandExecutable` can be passed to the `SubCommand#defaultTo` and `SubCommand#whenUnknown` methods to be executed upon successful command parsing. You can make a function that looks like this:
```java
private void executeWithPlayerArgument( CommandSender sender, String[] args, CommandParameters parameters ) {
  Player player = parameters.getLast( Player.class );
  // Do something with the player
}
```

The `sender` is the one who sent the command, `args` is the remaining arguments that were sent, and `parameters` are the parsed objects from the subcommand's input validators. In the example above, it is assumed one of the `SubCommand` had an input validator that returned a Player, such as an `InputValidatorPlayer`. You can use multiple input validators and get multiple objects, especially if you have a command with many arguments, such as Cartographer's setting subcommand.

## Other command frameworks
If you'd rather not use Cartographer's command framework, you can ignore it. If you need a `PluginCommand` object, then you can get it with a `CommandBase` object, but you *must* register it with `Module#registerCommand` or else it will not work!

---

# **[Next: Permissions](https://github.com/BananaPuncher714/Cartographer2/wiki/Module-Permissions)**