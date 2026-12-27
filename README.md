<p  align="center" >
	<img src=".github/Cool_Monkey.png">
</p>

```txt
Minestom port of LuckPerms
Build for Tokyo (By DestroyTokyo) only.
Sorry. If u need another Minestom version - U can for it.

Description may be not full.
```

```json
Thanks:
LooFifteen (For original Minestom port)
https://github.com/LooFifteen/LuckPerms

LuckPerms (For LuckPerms)
https://github.com/LuckPerms/LuckPerms
```

## Build

#### Requirements
```
Java 25 JDK
```

```sh
./gradlew applyLicenses

./gradlew build
```

You can find the output jars in the `loader/build/libs` or `build/libs` directories.

## Usage

### Install
```kt
repositories {
    maven("https://tokyo.citory.net/")
}

dependencies {
    implementation("delta.cion.luckperms:luckperms-minestom:5.5-SNAPSHOT")
}
```

### Use in your server
```java
Path directory = Path.of("luckperms");
LuckPerms luckPerms = LuckPermsMinestom.builder(directory)
        .commandRegistry(CommandRegistry.minestom()) // enables registration of LuckPerms commands
        .contextProvider(new DummyContextProvider()) // provide additional custom contexts
        .configurationAdapter(plugin -> new MultiConfigurationAdapter(plugin, // define the configuration
                new EnvironmentVariableConfigAdapter(plugin), // use MultiConfigurationAdapter to load from multiple sources, in order
                new HoconConfigurationAdapter(plugin)
        )).permissionSuggestions("test.permission", "test.other") // add permission suggestions for commands and the web editor
        .dependencyManager(true) // automatically download and classload dependencies
        .enable();
```

## Tests

```
Deleted lol
```

## License
LuckPerms is licensed under the permissive MIT license. Please see [`LICENSE.txt`](https://github.com/LuckPerms/LuckPerms/blob/master/LICENSE.txt) for more info.
