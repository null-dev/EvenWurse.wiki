The configuration API allows module developers to use a single, unified API to store user-editable configuration settings.

The configuration API is accessible using the class `tk.wurst_client.api.ModuleConfiguration` and should be self explanatory.

Users can edit the configuration of modules in-game at: `Pause Menu -> Wurst Options -> Module Config`

##  Configuration API Quickstart ##
1. Add the `ModuleInfo` annotation to your module and set parameter `usesConfig` to `true`.

  **Example:** `@Module.ModuleInfo(usesConfig = true)`

2. Grab an instance of the configuration of your module like this: `ModuleConfiguration config = ModuleConfiguration.forModule(this);`

3. Now you can add `Strings` like this: `config.putString(key, value)` and get them like this: `config.getString(key, defaultValue)`

  **NOTE:** `defaultValue` is a `String` parameter which specifies what should be returned in the case that the config does not contain an entry with the specified key. It can also be another type if you are using `get[TYPE](key, defaultValue)` in which it will also return the default value if the entry in the config is not parse-able to the required type.