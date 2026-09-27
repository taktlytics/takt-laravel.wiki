# Server-Side Events

Use the `Takt` facade to record events from controllers, jobs, listeners, or anywhere in your application.

```php
use Vskstudio\Takt\Laravel\Facades\Takt;
```

## API

```php
Takt::event(string $name, array $props = [], ?\Vskstudio\Takt\Revenue $revenue = null, ?string $url = null, ?string $referrer = null, ?string $route = null): void;
Takt::pageview(?string $url = null, ?string $referrer = null, ?string $route = null): void;
Takt::withRoute(string|\Closure|null $route): \Vskstudio\Takt\Takt;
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

You may optionally pass an explicit `$url` to either method.

## Route templates

With `redact_routes` set, the page URL and same-origin referrer of every call are sent as the matching pattern (`/verify/abc123` becomes `/verify/{token}`). With `route_templates` on, the template of the current Laravel route becomes the default `route` of every call. Any call can pick its own template, which wins over that default:

```php
Takt::event('Verified', url: url()->current(), route: '/verify/{token}');

Takt::withRoute('/invoices/{id}')->pageview(url()->current());
```

`withRoute()` returns a client whose calls are all sent under that template; it also accepts a closure, resolved at send time. With a template, a same-origin referrer is reduced to the site origin. See [[Client-Side-Tracking#route-redaction]] for the patterns.

## Request-scoped and auto-attribution

The `Takt` service is bound in the container as **`scoped`** (per request), not as a singleton. When resolved, it reads the current request and calls `withVisitor()` so every event is automatically attributed to that request's **IP address** and **User-Agent** — correlating server-side events with the visitor that triggered them.

Because the binding is request-scoped rather than a singleton, the instance does **not** survive across requests. This matters under long-lived workers such as **Laravel Octane**: each request gets a fresh `Takt` instance, so one visitor's IP/User-Agent cannot leak into another visitor's events.

## API key

Server-side events authenticate with `TAKT_API_KEY` (`api_key`). It must be an **ingest-scoped** key bound to the configured `TAKT_DOMAIN`, and it is kept server-side only — never exposed to the browser. See [[Configuration]].
