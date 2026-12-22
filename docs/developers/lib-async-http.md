# `libAsyncHttp` Virion

Asynchronous HTTP client and lightweight embedded HTTP/1.1 server for PocketMine-MP plugins built on `SOFe\AwaitGenerator`.

- **Repository:** [newlandpe/libAsyncHttp](https://github.com/newlandpe/libAsyncHttp)
- **Antigen:** `Newlandpe\AsyncHttp`

## Architecture

- **`HttpClient`** runs each request inside an `AsyncTask` (`HttpRequestTask`). Only thread-safe scalars/arrays cross the thread boundary; `Await` closures remain on the main thread via `storeLocal()` / `fetchLocal()`.
- **`HttpServer`** runs entirely on the **main thread** via a repeating `ServerPollTask` with zero-second socket timeouts (`accept`, `select`, `read`), incremental `Content-Length` buffering (`ClientConnection`), HTTP/1.1 Keep-Alive, and onion-style middleware (`process($req, $res, $next)`).

!!! note "Known limitations"
    No `Transfer-Encoding: chunked` support for request/response bodies. Client retries use fixed attempts rather than exponential backoff. Put a reverse proxy (Nginx / Caddy) in front of `HttpServer` for TLS termination and bind `127.0.0.1` in production.

## Installation

Inject via Poggit / `pmmp-phar-action` (antigen `Newlandpe\AsyncHttp`). For local IDE autocompletion, optionally add PSR-4 mapping in `composer.json`:

```json
{
  "autoload": {
    "psr-4": {
      "YourPlugin\\": "src/",
      "Newlandpe\\AsyncHttp\\": "virions/libAsyncHttp/src/Newlandpe/AsyncHttp/"
    }
  }
}
```

## HTTP Client Example

```php
use Newlandpe\AsyncHttp\libAsyncHttp;
use SOFe\AwaitGenerator\Await;

$this->http = libAsyncHttp::create($this);

Await::f2c(function (): \Generator {
    $client = $this->http->getClient();
    $client->setBaseUrl('https://api.example.com');

    $response = yield from $client->get('/users/1');
    if ($response->isSuccess()) {
        $data = $response->json();
    }
});
```

## HTTP Server Example

```php
use Newlandpe\AsyncHttp\Server\Middleware\AuthMiddleware;
use Newlandpe\AsyncHttp\Server\Request;
use Newlandpe\AsyncHttp\Server\Response;

$server = $this->http->createServer('127.0.0.1', 8080);
$server->addMiddleware(new AuthMiddleware('your-secret-api-key'));

$server->getRouter()->get('/users/{id}', function (Request $req, Response $res): void {
    $res->json(['id' => $req->getRouteParam('id')]);
});

$server->start();
```

Always call `$server->stop()` in `onDisable()` to close open sockets cleanly.

## Testing

```bash
composer install
composer test
```
