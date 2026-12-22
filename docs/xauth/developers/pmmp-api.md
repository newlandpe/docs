# PocketMine-MP Developer API (`xauth-pmmp`)

## `XAuthAPI` Facade

Access the public facade via `Newlandpe\XAuth\Main::getInstance()?->getApi()`:

```php
use Newlandpe\XAuth\Main as XAuthMain;

$api = XAuthMain::getInstance()?->getApi();
if ($api !== null) {
    $isAuth = $api->isAuthenticated($player);
    $isRegistered = $api->isRegistered($player->getName());
    $isLocked = $api->isLocked($player->getName());
    $onlineAuth = $api->getAuthenticatedPlayers();
}
```

## Events (`Newlandpe\XAuth\Domain\Event`)

| Event | Cancellable | Key Methods & Notes |
| --- | --- | --- |
| `PlayerPreAuthenticateEvent` | Yes (`disallow(?string $kickMessage = null)`) | `getPlayer()`, `getLoginType()` (`LOGIN_TYPE_MANUAL`, `LOGIN_TYPE_AUTO`, `LOGIN_TYPE_REGISTRATION`), `getKickMessage()`. Do **not** use for adding auth steps — use `AuthenticationStep` instead. |
| `PlayerAuthenticateEvent` | No | `getPlayer()`, `getLoginType()` (`'manual'`, `'auto'`, `'registration'`). Fired after session caching, state restore, and visibility update. |
| `PlayerRegisterEvent` | No | `getPlayer()`. Fired right before `PlayerAuthenticateEvent` on registration. |
| `PlayerAuthenticationFailedEvent` | No | `getPlayer()`, `getFailedAttempts()`. Fired on failed auth step or `xauthd` error status. |
| `PlayerDeauthenticateEvent` | No | `getPlayer()`, `isQuit()`. Fired on `/logout`, `/xauth status end`, or disconnect. |
| `PlayerAuthActionEvent` | Yes (see note below) | `getPlayer()`, `getActionType()`. **Inverted semantics for `ACTION_COMMAND`!** |
| `PlayerStateSaveEvent` | No | `getPlayer()`, `getState()` (read-only `PlayerState` clone). |
| `PlayerStateRestoreEvent` | Yes | `getPlayer()`, `getState()`. Cancelling skips restoring saved state. |
| `FetchScopesEvent` | No | `getUsername()`, `getPlayer(): ?Player`, `getRequestId()`, `getRequestedScopes()`, `hasRequestedScope()`, `setScopeValue()`, `resolveScopeAsync()`, `defer()`. 2.5s timeout. |

!!! warning "Inverted cancel semantics on `PlayerAuthActionEvent::ACTION_COMMAND`"
    - For `ACTION_COMMAND`: fires for commands **not** listed in `restrictions.allowed_commands`. **Cancelling** allows the command to run.
    - For all other actions: fires when the matching `restrictions.*` option is `true`. **Cancelling** blocks the action.

### `PlayerAuthActionEvent` Action Constants

`ACTION_MOVE`, `ACTION_COMMAND`, `ACTION_CHAT`, `ACTION_BLOCK_BREAK`, `ACTION_BLOCK_PLACE`, `ACTION_INTERACT`, `ACTION_ITEM_USE`, `ACTION_DROP_ITEM`, `ACTION_PICKUP_ITEM`, `ACTION_INVENTORY_CHANGE`, `ACTION_INVENTORY_TRANSACTION`, `ACTION_CRAFT`, `ACTION_DAMAGE_RECEIVE`, `ACTION_DAMAGE_DEAL`.
