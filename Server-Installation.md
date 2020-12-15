## How to install
- Download the latest version of Cartographer
- Place in your server's plugin folder
- Restart your server

## Getting Started
Now that you've installed Cartographer, you need to create a minimap. Run the command `/cartographer create <id>` but replace `<id>` with a name of your choosing. It should be something short and easy to type, like `minimap_1` or something.  
![Create command](https://i.imgur.com/Yk5pbEU.png)  

![Create command success](https://i.imgur.com/Y9Zbtlt.png)  
  
Once you've recieved confirmation of its creation, run the command `/cartographer get <id>`, where `<id>` is the name of the map you just created. You should recieve a map item that acts like a minimap when you hold it. You can use the `get` subcommand to give it to other people.  

![Get command](https://i.imgur.com/TQouMm9.png)  

![Get command success](https://i.imgur.com/Lpc9tt4.png)  

**You should not use the command `/cartographer get` in kits or in automated systems! It creates a new map ID each time, which can fill up your world files with thousands! Instead, run the command once, and use the resulting map item in your kit plugin. The plugin itself must support custom NBT tags!**

## Regenerating lost files
If you've accidentally deleted any Cartographer2 generated files and want them back, delete the `README.md` file and restart the server. Cartographer will regenerate all files that don't exist if it detects that the README is deleted.

It is **NOT recommended** to enable/disable/load/unload Cartographer with a plugin manager like Plugman, since it may crash the server.

---

# **[Next: Config](https://github.com/BananaPuncher714/Cartographer2/wiki/Configuration)**