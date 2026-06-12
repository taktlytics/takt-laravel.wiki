# Server-Side Events

Use the `Takt` facade to record events from controllers, jobs, listeners, or anywhere in your application.

```php
use Vskstudio\Takt\Laravel\Facades\Takt;
```

## API

```php
Takt::event(string $name, array $props = [], ?\Vskstudio\Takt\Revenue $revenue = null, ?string $url = null): void;
Takt::pageview(?string $url = null): void;
```

## Example

```php
namespace App\Http\Controllers;

use Vskstudio\Takt\Laravel\Facades\Takt;
use Vskstudio\Takt\Revenue;

final class CheckoutController
{
    public function store()
    {
        // ... process the order ...

        // Custom event with properties and revenue
        Takt::event('Purchase', ['plan' => 'pro'], new Revenue('29.00', 'EUR'));

        // A simple server-side pageview
        Takt::pageview();

        return redirect()->route('thanks');
    }
}
```

`Revenue` takes an amount and a currency code (`new Revenue('29.00', 'EUR')`) and can be attached to any `event()` call.

You may optionally pass an explicit `$url` as the last argument to either method.

## Request-scoped and auto-attribution

The `Takt` service is bound in the container as **`scoped`** (per request), not as a singleton. When resolved, it reads the current request and calls `withVisitor()` so every event is automatically attributed to that request's **IP address** and **User-Agent** — correlating server-side events with the visitor that triggered them.

Because the binding is request-scoped rather than a singleton, the instance does **not** survive across requests. This matters under long-lived workers such as **Laravel Octane**: each request gets a fresh `Takt` instance, so one visitor's IP/User-Agent cannot leak into another visitor's events.

## API key

Server-side events authenticate with `TAKT_API_KEY` (`api_key`). It must be an **ingest-scoped** key bound to the configured `TAKT_DOMAIN`, and it is kept server-side only — never exposed to the browser. See [[Configuration]].
