# Java Developer API (`xauth-java`)

## `XAuthAPI` Facade

```java
import com.chernegasergiy.xauth.common.api.XAuthAPI;

// Paper / Spigot
XAuthAPI api = com.chernegasergiy.xauth.paper.XAuthPaperPlugin.getInstance().getApi();

// PowerNukkitX
XAuthAPI api = com.chernegasergiy.xauth.nukkit.XAuthNukkitPlugin.getInstance().getApi();

// Cloudburst Nukkit
XAuthAPI api = com.chernegasergiy.xauth.cloudburst.XAuthCloudburstPlugin.getInstance().getApi();

if (api != null && api.isAuthenticated("Steve")) {
    var online = api.getAuthenticatedPlayers();
    api.lookup("Steve").thenAccept(info -> { /* inspect player status */ });
}
```

`XAuthAPI` also exposes `registerAuthenticationStep(step)`, `completeAuthenticationStep(player, stepId)`, and `skipAuthenticationStep(player, stepId)`.

## Adapter Event Packages

| Platform | Package |
| --- | --- |
| Paper / Spigot | `com.chernegasergiy.xauth.paper.event` |
| PowerNukkitX | `com.chernegasergiy.xauth.nukkit.event` |
| Cloudburst Nukkit | `com.chernegasergiy.xauth.cloudburst.event` |

## Events

| Event | Cancellable | Notes |
| --- | --- | --- |
| `PlayerPreAuthenticateEvent` | Yes (`disallow(kickMessage)`) | Fires after `xauthd` finishes the chain, before marking authenticated. |
| `PlayerAuthenticateEvent` | No | `getLoginType()` returns `MANUAL`, `AUTO`, or `REGISTRATION`. |
| `PlayerRegisterEvent` | No | Fires right before `PlayerAuthenticateEvent`. |
| `PlayerAuthenticationFailedEvent` | No | `getFailedAttempts()` counts failures in the current flow. |
| `PlayerDeauthenticateEvent` | No | `isQuit()` distinguishes disconnect from `/logout` or `/xauth status end`. |
| `PlayerAuthActionEvent` | Yes | Same inverted `COMMAND` cancel rule as `xauth-pmmp`. **Async on Paper chat.** |
| `FetchScopesEvent` | No | Fires for online & offline players (`getUsername()`, nullable `getPlayer()`). `setScopeValue(scope, value)` / `setScopeValueAsync(scope, future)` with 2.5s timeout. |

Unlike `xauth-pmmp`, `xauth-java` does not currently emit `PlayerStateSaveEvent` or `PlayerStateRestoreEvent`.
