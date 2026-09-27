# Configuration

All configuration lives in `config/takt.php` and is environment-driven. Publish the file with:

```bash
php artisan vendor:publish --tag=takt-config
```

```php
<?php

return [
    'domain' => env('TAKT_DOMAIN', ''),
    'endpoint' => env('TAKT_ENDPOINT', 'https://taktlytics.com'),
    // First-party origin to serve the tracker + derive the endpoint from
    // ({origin}/api/event) — a custom domain you proxy through to dodge
    // ad-blockers (endpoint wins over it).
    'script_origin' => env('TAKT_SCRIPT_ORIGIN'),
    'api_key' => env('TAKT_API_KEY'),
    'mode' => env('TAKT_MODE', 'inline'),
    'outbound' => env('TAKT_OUTBOUND', false),
    'files' => env('TAKT_FILES', false),
    'tagged' => env('TAKT_TAGGED', false),
    'not_found' => env('TAKT_NOT_FOUND', false),
    // Comma-separated env, e.g. "pdf,zip,docx"; empty keeps the tracker's default list.
    'file_extensions' => array_filter(array_map('trim', explode(',', (string) env('TAKT_FILE_EXTENSIONS', '')))),
    'exclude_localhost' => env('TAKT_EXCLUDE_LOCALHOST', true),
    // CSP nonce for the inline <script>. Request-scoped — see notes below.
    'nonce' => env('TAKT_NONCE'),

    // --- Advanced options ---------------------------------------------------
    // Leave unset (null) to keep the tracker defaults; only a non-default value
    // is rendered.
    //
    // Sample a fraction of pageviews/events, e.g. 0.5 keeps ~50%.
    'sample_rate' => env('TAKT_SAMPLE_RATE'),
    // Keep the raw query string + hash in tracked URLs (default strips them).
    'track_query' => env('TAKT_TRACK_QUERY'),
    // Allowlist of query params to keep when track_query is off (comma-separated
    // env, e.g. "utm_source,utm_medium").
    'query_params' => array_filter(array_map('trim', explode(',', (string) env('TAKT_QUERY_PARAMS', '')))),
    // Comma-separated path prefixes never tracked, e.g. "/app,/account".
    // Requires 'mode' => 'sdk' — the minimal snippet can't express it.
    'exclude' => array_filter(array_map('trim', explode(',', (string) env('TAKT_EXCLUDE', '')))),
    // Set to false to stop honoring the browser Do-Not-Track header.
    'respect_dnt' => env('TAKT_RESPECT_DNT'),
    // Kill-switch: set to false to disable tracking entirely.
    'enabled' => env('TAKT_ENABLED'),
    // Raw JS function to rewrite URLs before they are sent, e.g.
    // "(u) => u.split('#')[0]". Requires 'mode' => 'sdk' and is DEV-CONTROLLED
    // ONLY — it is injected verbatim into the page; never build it from user input.
    'scrub_url' => env('TAKT_SCRUB_URL'),
    'redact_routes' => array_filter(array_map('trim', explode(',', (string) env('TAKT_REDACT_ROUTES', '')))),
    'route_templates' => (bool) env('TAKT_ROUTE_TEMPLATES', false),
];
```

## Keys

| Key                | Env variable             | Default                    | Description                                                                                  |
| ------------------ | ------------------------ | -------------------------- | -------------------------------------------------------------------------------------------- |
| `domain`           | `TAKT_DOMAIN`            | `''`                       | The site/domain registered in Takt that data is attributed to.                               |
| `endpoint`         | `TAKT_ENDPOINT`          | `https://taktlytics.com`   | Base URL of your Takt ingest endpoint. Defaults to the hosted Takt origin.                    |
| `script_origin`    | `TAKT_SCRIPT_ORIGIN`     | `null`                     | First-party origin to serve the tracker + derive the endpoint from (`{origin}/api/event`) — dodge ad-blockers (`endpoint` wins over it). |
| `api_key`          | `TAKT_API_KEY`           | `null`                     | Ingest-scoped API key used for server-side events. Server-side only — never sent to browsers.|
| `mode`             | `TAKT_MODE`              | `inline`                   | Client snippet delivery mode: `inline`, `cdn`, `asset`, or `sdk` (full ES-module `init()`, required for `exclude` and `scrub_url`). See [[Client-Side-Tracking]]. |
| `outbound`         | `TAKT_OUTBOUND`          | `false`                    | Track clicks on outbound links (the `outbound` token in `data-auto`).                        |
| `files`            | `TAKT_FILES`             | `false`                    | Track file download clicks (the `downloads` token in `data-auto`).                           |
| `file_extensions`  | `TAKT_FILE_EXTENSIONS`   | `''`                       | Comma-separated extensions to count as downloads (e.g. `pdf,zip,docx`), emitted as `data-downloads-ext`. Empty keeps the tracker's default list. |
| `tagged`           | `TAKT_TAGGED`            | `false`                    | Track elements tagged in HTML with `data-takt-event` (the `tagged` token).                   |
| `not_found`        | `TAKT_NOT_FOUND`         | `false`                    | Track 404 pageviews (the `404` token).                                                       |
| `exclude_localhost`| `TAKT_EXCLUDE_LOCALHOST` | `true`                     | Skip tracking when running on localhost.                                                     |
| `nonce`            | `TAKT_NONCE`             | `null`                     | CSP nonce for the inline `<script>`. Request-scoped — see notes below.                       |

### Advanced options

Leave these unset (`null` / empty) to keep the tracker defaults — only a non-default value is rendered.

| Key            | Env variable          | Default | Description                                                                                   |
| -------------- | --------------------- | ------- | --------------------------------------------------------------------------------------------- |
| `sample_rate`  | `TAKT_SAMPLE_RATE`    | `null`  | Sample a fraction of pageviews/events, e.g. `0.5` keeps ~50%. Unset tracks everything.        |
| `track_query`  | `TAKT_TRACK_QUERY`    | `null`  | Keep the raw query string + hash in tracked URLs (default strips them).                        |
| `query_params` | `TAKT_QUERY_PARAMS`   | `''`    | Comma-separated allowlist of query params to keep when `track_query` is off (e.g. `utm_source,utm_medium`). |
| `exclude`      | `TAKT_EXCLUDE`        | `''`    | Comma-separated path prefixes never tracked (segment-bounded), e.g. `/app,/account`. **Requires `mode: sdk`** — core-php throws in other modes rather than silently dropping the paths. |
| `respect_dnt`  | `TAKT_RESPECT_DNT`    | `null`  | Set to `false` to stop honoring the browser Do-Not-Track header.                              |
| `enabled`      | `TAKT_ENABLED`        | `null`  | Kill-switch: set to `false` to disable tracking entirely.                                     |
| `scrub_url`    | `TAKT_SCRUB_URL`      | `null`  | Raw JS function to rewrite URLs before sending, e.g. `(u) => u.split('#')[0]`. **Requires `mode: sdk`** and is dev-controlled only — injected verbatim into the page; never build it from user input. |
| `redact_routes` | `TAKT_REDACT_ROUTES` | `''` | Comma-separated sensitive routes sent as their pattern instead of the real path, e.g. `/verify/{token},/reset/{code}`. Snippet **requires `mode: sdk`**. See [[Client-Side-Tracking#route-redaction]]. |
| `route_templates` | `TAKT_ROUTE_TEMPLATES` | `false` | Send every page as its Laravel route template (`/users/{id}`), in the snippet and in the `Takt` facade. Snippet **requires `mode: sdk`**. |

## Notes

- Every key except `api_key` feeds the client-side `SnippetRenderer` (rendered by `@takt`) via `Options::fromArray()`.
- `outbound`, `files`, `tagged` and `not_found` are opt-in autocapture toggles — each adds a token to the single `data-auto` attribute the bundled `takt.auto.js` reads; `file_extensions` narrows which downloads count.
- `exclude` and `scrub_url` live only in the full SDK, so they are expressible only in `mode: sdk`. The `SnippetRenderer` fails fast (throws) in the other modes rather than silently dropping them.
- `endpoint`, `domain` and `api_key` feed the server-side `Takt` facade.
- `redact_routes` and `route_templates` feed both: the snippet (where they require `mode: sdk`, the `SnippetRenderer` throws otherwise) and the `Takt` facade.
- `api_key` must be an **ingest-scoped** key bound to the configured `domain`.
- `nonce` is request-scoped. Set a static value here only if your CSP uses one; otherwise rebind the `SnippetRenderer` per request with a fresh nonce.
