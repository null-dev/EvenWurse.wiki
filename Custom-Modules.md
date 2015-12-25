The EvenWurse client comes with support for custom modules.

Custom modules can contain commands or mods which are loaded at runtime from JARs without the need for modification of the actual client.

## Creating Custom Modules ##
1. Download the EvenWurse Client JAR.
2. Create a new project in your favourite Java IDE.
3. Import the EvenWurse Client JAR into the project as an external library.
4. Create a new command or mod that extends their respective classes.
Commands must extend `tk.wurst_client.commands.Cmd` and mods must extend `tk.wurst_client.mods.Mod`
5. Modules can override `onLoad()` and `onUnload()` to do stuff when they are loaded and when they are unloaded.
**NOTE:** Do not create constructors. Do **EVERYTHING** in the `onLoad()` instead!
6. Export the module as a JAR file (do **NOT** include the EvenWurse client in that JAR).
7. Drag the exported JAR file into: `{MINECRAFT_FOLDER}/wurst/modules` (or you can launch the EvenWurse client and click Module Folder to open the modules folder)
8. Launch EvenWurse (or if you are in-game, execute `.reload`)
9. EvenWurse will automatically scan the modules folder for modules and load them!

## Module Properties ##
You can specify module properties by adding the `@Module.ModuleInfo` annotation to your mod or command class(es).
* The `version` parameter specifies your module's version.
* The `minVersion` parameter specifies the minimum EvenWurse version that your module will run on.
* The `maxVersion` parameter specifies the maximum EvenWurse version that your module will run on.
* The `usesConfig` parameter specifies whether or not your module will be using the [configuration API](https://github.com/null-dev/EvenWurse/wiki/Configuration-API).

## FAQ ##
#### Can I include multiple commands and/or mods in a single JAR?
Yep!
#### Do I have to include some sort of config file?
Nope, EvenWurse scans the JAR file for all classes that extend `Mod` or `Cmd` and loads them automatically.
#### Can I load a module that is not a mod or a command?
Yep, just extend `Module` directly!
#### Can I reload modules while the client is active? 
Sure, you need to be in game though. Once you are in-game, execute the built in command: `.reload`.

**NOTE:** In order for this to work, you must not have any references to your module when it is about to be reloaded (so don't store an instance of your module in some static variable or something)
#### What happens when my module attempts to run on an unsupported version of EvenWurse?
The module will not be loaded. End of story. (Although if you have multiple modules in the same JAR file, the others will be loaded normally)