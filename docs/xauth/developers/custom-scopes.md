# Custom Dynamic Scopes (`FetchScopesEvent` / `ScopePlugin`)

When `xauthd` serves `GET /user` with custom scopes, it broadcasts `FETCH_SCOPES` to every connected game server. Both `xauth-pmmp` and `xauth-java` expose `FetchScopesEvent` for online **and offline** players (`getUsername()` is always set; `getPlayer()` may be `null`).

## Timeouts & Rules

- **Plugin deadline:** `2.5s` (fits inside `xauthd`'s `3s` HTTP wait).
- **Empty answers:** If your plugin does not resolve any requested scope (or the player has no record), omit it so another server's response is not shadowed.
- **Configurable names:** Allow server owners to rename scopes in `config.yml` so overlapping plugins across servers can coexist.

## Implementation Examples

=== "PMMP: `ScopePlugin` (Recommended)"
    Extend `Newlandpe\XAuth\Presentation\Scope\ScopePlugin` — it loads `<scopes.<key>.enabled>` / `<scopes.<key>.name>` from `config.yml`, registers the listener, and calls `resolveScopes()` only when at least one mapped scope is requested.

    ```php
    use Closure;
    use Newlandpe\XAuth\Domain\Event\FetchScopesEvent;
    use Newlandpe\XAuth\Presentation\Scope\ScopePlugin;

    final class Main extends ScopePlugin {

        protected function getDefaultScopes(): array {
            return [
                'economy' => 'economy',
                'balance' => 'economy:balance',
            ];
        }

        protected function resolveScopes(FetchScopesEvent $event): void {
            $username = $event->getUsername();

            $event->defer(function (Closure $finish) use ($event, $username): void {
                $this->db->getBalance($username, function (float $balance) use ($event, $finish): void {
                    $this->scopes->set($event, 'balance', $balance);
                    $this->scopes->set($event, 'economy', ['balance' => $balance]);
                    $finish();
                });
            });
        }
    }
    ```

=== "PMMP: Low-Level `Listener`"
    ```php
    use Closure;
    use Newlandpe\XAuth\Domain\Event\FetchScopesEvent;
    use pocketmine\event\Listener;

    class EconomyScopeListener implements Listener {
        public function onFetchScopes(FetchScopesEvent $event): void {
            $username = $event->getUsername();

            if ($event->hasRequestedScope('economy:balance')) {
                $event->resolveScopeAsync('economy:balance', function (Closure $resolve) use ($username): void {
                    $this->db->getBalance($username, static fn (float $balance) => $resolve($balance));
                });
            }
            if ($event->hasRequestedScope('guilds:name')) {
                $event->setScopeValue('guilds:name', 'Warriors');
            }
        }
    }
    ```

=== "Java (`xauth-java`)"
    ```java
    // Import FetchScopesEvent from .paper.event, .nukkit.event, or .cloudburst.event
    @EventHandler
    public void onFetchScopes(FetchScopesEvent event) {
        String username = event.getUsername();
        if (event.hasRequestedScope("economy:balance")) {
            event.setScopeValueAsync("economy:balance", database.loadBalanceAsync(username));
        }
        if (event.hasRequestedScope("guilds:name")) {
            event.setScopeValue("guilds:name", "Warriors");
        }
    }
    ```
