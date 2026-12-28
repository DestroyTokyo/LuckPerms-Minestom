# Create Custom Player

```json
Examples ported from https://github.com/LooFifteen/LuckPerms

Its just minimal classes for fast start. 
Please read the original examples in this directory
Or in original repo > LooFifteen/LuckPerms > minestom/src/test
```

## Player Class
```java
public class TokyoPlayer extends Player {

    private final @NotNull LuckPerms luckPerms;
    private final @NonNull PlayerAdapter<Player> playerAdapter;

    public TokyoPlayer(@NotNull LuckPerms luckPerms, @NotNull GameProfile profile, @NotNull PlayerConnection connection) {
        super(connection, profile);
        this.luckPerms = luckPerms;
        this.playerAdapter = this.luckPerms.getPlayerAdapter(Player.class);
    }
    
    // Then u can make magic.. ... IDK what I can say more

    // Just for no-boilerplate
    private @NotNull User getLuckPermsUser() {
        return this.playerAdapter.getUser(this);
    }
    
    // Also
    private @NotNull CachedMetaData getLuckPermsMetaData() {
        return this.getLuckPermsUser().getCachedData().getMetaData();
    }

    // Add permission to player
    public @NotNull CompletableFuture<DataMutateResult> addPermission(@NotNull String permission) {
        User user = this.getLuckPermsUser();
        DataMutateResult result = user.data().add(Node.builder(permission).build());
        return this.luckPerms.getUserManager().saveUser(user).thenApply(ignored -> result);
    }

    // Remove permission
    public @NotNull CompletableFuture<DataMutateResult> removePermission(@NotNull String permissionName) {
        User user = this.getLuckPermsUser();
        DataMutateResult result = user.data().remove(Node.builder(permissionName).build());
        return this.luckPerms.getUserManager().saveUser(user).thenApply(ignored -> result);
    }
    
    // Check permission
    public boolean hasPermission(@NotNull String permissionName) {
        return this.getPermission(permissionName).asBoolean();
    }
    
}

```

## Connect it into Main Class

```java
// Ur cool project ...

MinecraftServer.getConnectionManager().setPlayerProvider((connection, profile) -> 
        new TokyoPlayer(luckPerms, profile, connection));

// Ur cool project ...
```