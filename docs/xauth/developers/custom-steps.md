# Custom Authentication Steps

Any step name placed in `register_chain` or `login_chain` in `xauthd.toml` that is not native (`register`, `password`, `totp`) is delegated to the game server plugin.

When `xauthd` returns `next_action = "require_<step_id>"`, XAuth invokes the registered `AuthenticationStep` whose `getId()` matches `<step_id>`. Once completed, the plugin sends `step_type = "<step_id>_complete"` with the active `flow_token`.

## 1. Configure `xauthd.toml`

```toml
[auth_flow]
register_chain = ["captcha", "register"]
login_chain = ["password", "my_step"]
max_attempts_per_step = 3
```

## 2. Implement the Step

=== "PocketMine-MP (`xauth-pmmp`)"
    ```php
    use Newlandpe\XAuth\Application\Auth\Pipeline\Steps\AuthenticationStep;
    use Newlandpe\XAuth\Main as XAuthMain;
    use pocketmine\player\Player;

    final class CaptchaStep implements AuthenticationStep {

        public function __construct(private XAuthMain $xauth) {}

        public function getId(): string {
            return 'captcha';
        }

        public function start(Player $player): void {
            $player->sendMessage("§eComplete the captcha to continue!");
            // Call $this->complete($player) when verified, or $this->skip($player) to bypass.
        }

        public function complete(Player $player): void {
            $this->xauth->getContainer()?->getAuthenticationFlowManager()->completeStep($player, $this->getId());
        }

        public function skip(Player $player): void {
            $this->xauth->getContainer()?->getAuthenticationFlowManager()->skipStep($player, $this->getId());
        }
    }
    ```

    Register in `onEnable()` (add `depend: [XAuth]` or `softdepend: [XAuth]` to `plugin.yml`):

    ```php
    $xauth = $this->getServer()->getPluginManager()->getPlugin("XAuth");
    if ($xauth instanceof \Newlandpe\XAuth\Main) {
        $xauth->getContainer()?->getAuthenticationFlowManager()->registerAuthenticationStep(new CaptchaStep($xauth));
    }
    ```

=== "Java (`xauth-java`)"
    ```java
    import com.chernegasergiy.xauth.common.XAuthCore;
    import com.chernegasergiy.xauth.common.auth.AuthenticationStep;
    import com.chernegasergiy.xauth.common.platform.PlatformPlayer;

    public final class CaptchaStep implements AuthenticationStep {

        private final XAuthCore xauth;

        public CaptchaStep(XAuthCore xauth) {
            this.xauth = xauth;
        }

        @Override
        public String getId() {
            return "captcha";
        }

        @Override
        public void start(PlatformPlayer player) {
            player.sendMessage("§eComplete the captcha to continue!");
            // After verification: xauth.flow().completeStep(player, getId());
            // To skip (e.g. player lacks 2FA): xauth.flow().skipStep(player, getId());
        }
    }
    ```

    Register in `onEnable()`:

    ```java
    // Paper / Spigot (use XAuthNukkitPlugin or XAuthCloudburstPlugin on Bedrock)
    var xauth = (com.chernegasergiy.xauth.paper.XAuthPaperPlugin) getServer().getPluginManager().getPlugin("XAuth");
    xauth.core().flow().registerAuthenticationStep(new CaptchaStep(xauth.core()));
    ```

## Design Tips

- **Timeout alignment:** Ensure `session.login-timeout` in the game plugin's `config.yml` covers your step's maximum duration (e.g., `BindingManager`'s `2fa-timeout-seconds`).
- **Disconnect cleanup:** Cancel pending timers, tasks, or in-memory prompts on `PlayerQuitEvent`.
- **Skip cleanly:** When a step is optional for a player (such as Telegram 2FA for unbound users), call `skipStep()` immediately so login proceeds smoothly.
