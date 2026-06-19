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

The directive resolves the shared `SnippetRenderer` and echoes its rendered output. The renderer is configured from `config/takt.php` (`domain`, `endpoint`, `mode`, `outbound`, `files`, `file_extensions`, `tagged`, `not_found`, `exclude_localhost`, `nonce`).

## Delivery modes

`TAKT_MODE` (`mode`) controls what the directive renders:

- **`inline`** (default) — the tracking script is embedded directly in the rendered HTML. Zero extra network requests, nothing to host.
- **`cdn`** — renders a `<script>` referencing the script from the Takt CDN.
- **`asset`** — renders a `<script>` referencing a self-hosted copy served from your own application.

## Options

- **`outbound`** (`TAKT_OUTBOUND`) — when enabled, clicks on outbound links are tracked.
- **`files`** (`TAKT_FILES`) — when enabled, file download clicks are tracked.
- **`file_extensions`** (`TAKT_FILE_EXTENSIONS`) — comma-separated extensions to count as downloads (e.g. `pdf,zip,docx`); empty keeps the tracker's default list.
- **`tagged`** (`TAKT_TAGGED`) — when enabled, elements marked in HTML with `data-takt-event` are tracked.
- **`not_found`** (`TAKT_NOT_FOUND`) — when enabled, 404 pageviews are tracked.
- **`exclude_localhost`** (`TAKT_EXCLUDE_LOCALHOST`) — when enabled (default), no events are sent while running on localhost, keeping development traffic out of your stats.

`outbound`, `files`, `tagged` and `not_found` are opt-in autocapture toggles, each adding a token to the single `data-auto` attribute the bundled `takt.auto.js` reads.

See [[Configuration]] for all keys, and [[Server-Side-Events]] for tracking from PHP.
