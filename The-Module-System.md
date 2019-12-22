# Cartographer2's Module System
## What is this?
The module system is a way for developers to create "modules", or plugins for Cartographer2. This allows server owners to add exactly what features they want, and avoid having to include unnecessary bits and pieces. Installing a module is extremely simple. Drop the jar or zip in the `/plugins/Cartographer2/modules/` folder and restart the server. Each module may add their own commands, permissions and individual folders for configs and data. They may also depend on other plugins, as to ensure full integration. Note that modules are *not* plugins, although it *is* possible to make a jar which functions as a plugin or a module.

## Cool, so where do I download these?
Here are a list of publicly available modules (Message me if you want yours to be added):
* [EventDisplay](https://github.com/BananaPuncher714/UpdateDisplayModule)

## I'm a developer. How do I make one of these modules?
* [How to make a module](https://github.com/BananaPuncher714/Cartographer2/wiki/How-to-make-a-Module)

## What are the downsides to this module system?
It isn't a full plugin, so the permissions and commands may not be picked up by other plugins like LuckPerms. Apart from that, there isn't really anything that prevents the module from doing anything a regular plugin can.