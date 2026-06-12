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

The directive resolves the shared `SnippetRenderer` and echoes its rendered output. The renderer is configured from `config/takt.php` (`domain`, `endpoint`, `mode`, `outbound`, `files`, `exclude_localhost`).

## Delivery modes

`TAKT_MODE` (`mode`) controls what the directive renders:

- **`inline`** (default) — the tracking script is embedded directly in the rendered HTML. Zero extra network requests, nothing to host.
- **`cdn`** — renders a `<script>` referencing the script from the Takt CDN.
- **`asset`** — renders a `<script>` referencing a self-hosted copy served from your own application.

## Options

- **`outbound`** (`TAKT_OUTBOUND`) — when enabled, clicks on outbound links are tracked.
- **`files`** (`TAKT_FILES`) — when enabled, file download clicks are tracked.
- **`exclude_localhost`** (`TAKT_EXCLUDE_LOCALHOST`) — when enabled (default), no events are sent while running on localhost, keeping development traffic out of your stats.

See [[Configuration]] for all keys, and [[Server-Side-Events]] for tracking from PHP.
