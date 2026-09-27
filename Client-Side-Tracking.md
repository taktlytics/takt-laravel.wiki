# Client-Side Tracking

Client-side tracking is delivered through the `@takt` Blade directive. Place it in the `<head>` of your layout so it loads on every page:

```blade
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    @takt
</head>
<body>
    @yield('content')
</body>
</html>
```

The directive resolves the `SnippetRenderer` and echoes its rendered output. The renderer is configured from `config/takt.php` (`domain`, `endpoint`, `mode`, `outbound`, `files`, `file_extensions`, `tagged`, `not_found`, `exclude_localhost`, `nonce`, `redact_routes`, `route_templates`). Since 0.6.0 it is bound as `scoped` rather than `singleton`, so under long-lived workers such as Octane the rendered snippet follows the current request and its route.

## Delivery modes

`TAKT_MODE` (`mode`) controls what the directive renders:

- **`inline`** (default) — the tracking script is embedded directly in the rendered HTML. Zero extra network requests, nothing to host.
- **`cdn`** — renders a `<script>` referencing the script from the Takt CDN.
- **`asset`** — renders a `<script>` referencing a self-hosted copy served from your own application.
- **`sdk`**: loads the full SDK as an ES module and boots it with `init()`. It is the only mode that can express the `exclude`, `scrub_url`, `redact_routes` and `route_templates` options, which have no data-attribute equivalent. The `SnippetRenderer` throws if any of them is set in another mode.

```env
TAKT_MODE=sdk
TAKT_SCRUB_URL="(u) => u.split('#')[0]"
TAKT_EXCLUDE=/app,/account
```

## Options

- **`outbound`** (`TAKT_OUTBOUND`) — when enabled, clicks on outbound links are tracked.
- **`files`** (`TAKT_FILES`) — when enabled, file download clicks are tracked.
- **`file_extensions`** (`TAKT_FILE_EXTENSIONS`) — comma-separated extensions to count as downloads (e.g. `pdf,zip,docx`); empty keeps the tracker's default list.
- **`tagged`** (`TAKT_TAGGED`) — when enabled, elements marked in HTML with `data-takt-event` are tracked.
- **`not_found`** (`TAKT_NOT_FOUND`) — when enabled, 404 pageviews are tracked.
- **`exclude_localhost`** (`TAKT_EXCLUDE_LOCALHOST`) — when enabled (default), no events are sent while running on localhost, keeping development traffic out of your stats.

`outbound`, `files`, `tagged` and `not_found` are opt-in autocapture toggles, each adding a token to the single `data-auto` attribute the bundled `takt.auto.js` reads.

## Advanced options

Leave these unset to keep the tracker defaults — only a non-default value is rendered:

- **`sample_rate`** (`TAKT_SAMPLE_RATE`) — send only a fraction (0–1) of hits, e.g. `0.5` keeps ~50%.
- **`track_query`** (`TAKT_TRACK_QUERY`) — keep the raw query string + hash in tracked URLs (default strips them).
- **`query_params`** (`TAKT_QUERY_PARAMS`) — comma-separated allowlist of query params to keep when `track_query` is off (e.g. `utm_source,utm_medium`).
- **`respect_dnt`** (`TAKT_RESPECT_DNT`) — set to `false` to stop honoring the browser Do-Not-Track header.
- **`enabled`** (`TAKT_ENABLED`) — kill-switch: set to `false` to disable tracking entirely.
- **`exclude`** (`TAKT_EXCLUDE`) — comma-separated path prefixes never tracked (segment-bounded), e.g. `/app,/account`. **Requires `mode: sdk`.**
- **`scrub_url`** (`TAKT_SCRUB_URL`) — raw JS function rewriting URLs before they are sent, e.g. `(u) => u.split('#')[0]`. **Requires `mode: sdk`** and is dev-controlled only — injected verbatim into the page; never build it from user input.

## Route redaction

Query strings are stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. Since 0.6.0 (`vskstudio/takt-core-php` 0.6), two opt-in settings replace real paths with route templates, in the snippet and in [[server-side events|Server-Side-Events]] alike. In the snippet both **require `TAKT_MODE=sdk`**: the minimal snippet of the other modes cannot honor them, so the `SnippetRenderer` throws.

```env
TAKT_MODE=sdk
TAKT_REDACT_ROUTES=/verify/{token},/reset/{code}
```

`redact_routes` (`TAKT_REDACT_ROUTES`, comma-separated) lists the sensitive routes. A matching path is sent as the pattern, every other path keeps its real value. Patterns accept the Laravel syntax (`{token}`, `{page?}`) as well as `[param]`, `[[optional]]`, `[...rest]`, `(group)`, `:param`, `:param?`, `*` and `**`.

The browser SDK reads `{token}` as `[token]`, so a browser pageview reports `/verify/[token]` where a server event reports `/verify/{token}`. Write `/verify/[token]` if both must land on the same row.

```env
TAKT_MODE=sdk
TAKT_ROUTE_TEMPLATES=true
```

`route_templates` (`TAKT_ROUTE_TEMPLATES`) sends every page as its route template: `/users/42` becomes `/users/{id}`. The package reads it from the matched route of the current request with `Vskstudio\Takt\Laravel\RouteTemplate::of($request)` (`$request->route()->uri()`), renders it into the `@takt` snippet and uses it as the default `route` of every `Takt::pageview()` and `Takt::event()` sent during that request. That template is not translated to brackets, so browser and server both report `/users/{id}`. A request with no matched route keeps its real path, still subject to `redact_routes`.

It suits fully private apps; on a public site it merges every article into one row.

If you rebind the `SnippetRenderer` yourself (for a per-request nonce, for instance), carry the template over with `RouteTemplate::of()`:

```php
use Illuminate\Support\Facades\App;
use Vskstudio\Takt\Laravel\RouteTemplate;
use Vskstudio\Takt\Options;
use Vskstudio\Takt\SnippetRenderer;

App::bind(SnippetRenderer::class, fn () => new SnippetRenderer(Options::fromArray([
    'nonce' => $nonce,
    'route_template' => RouteTemplate::of(request()),
] + config('takt'))));
```

The WordPress plugin does not expose these options.

See [[Configuration]] for all keys, and [[Server-Side-Events]] for tracking from PHP.
