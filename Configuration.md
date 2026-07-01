# Configuration

All configuration lives in `config/takt.php` and is environment-driven. Publish the file with:

```bash
php artisan vendor:publish --tag=takt-config
```

```php
<?php

return [
    'domain' => env('TAKT_DOMAIN', ''),
    'endpoint' => env('TAKT_ENDPOINT', 'https://takt.example.com'),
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
    // Comma-separated path prefixes never tracked, e.g. "/app,/account"; requires 'mode' => 'sdk'.
    'exclude' => array_filter(array_map('trim', explode(',', (string) env('TAKT_EXCLUDE', '')))),
    'nonce' => env('TAKT_NONCE'),
];
```

## Keys

| Key                | Env variable             | Default                    | Description                                                                                  |
| ------------------ | ------------------------ | -------------------------- | -------------------------------------------------------------------------------------------- |
| `domain`           | `TAKT_DOMAIN`            | `''`                       | The site/domain registered in Takt that data is attributed to.                               |
| `endpoint`         | `TAKT_ENDPOINT`          | `https://takt.example.com` | Base URL of your Takt ingest endpoint.                                                        |
| `script_origin`    | `TAKT_SCRIPT_ORIGIN`     | `null`                     | First-party origin to serve the tracker + derive the endpoint from (`{origin}/api/event`) — dodge ad-blockers (`endpoint` wins over it). |
| `api_key`          | `TAKT_API_KEY`           | `null`                     | Ingest-scoped API key used for server-side events. Server-side only — never sent to browsers.|
| `mode`             | `TAKT_MODE`              | `inline`                   | Client snippet delivery mode: `inline`, `cdn`, or `asset`. See [[Client-Side-Tracking]].     |
| `outbound`         | `TAKT_OUTBOUND`          | `false`                    | Track clicks on outbound links (the `outbound` token in `data-auto`).                        |
| `files`            | `TAKT_FILES`             | `false`                    | Track file download clicks (the `downloads` token in `data-auto`).                           |
| `file_extensions`  | `TAKT_FILE_EXTENSIONS`   | `''`                       | Comma-separated extensions to count as downloads (e.g. `pdf,zip,docx`), emitted as `data-downloads-ext`. Empty keeps the tracker's default list. |
| `tagged`           | `TAKT_TAGGED`            | `false`                    | Track elements tagged in HTML with `data-takt-event` (the `tagged` token).                   |
| `not_found`        | `TAKT_NOT_FOUND`         | `false`                    | Track 404 pageviews (the `404` token).                                                       |
| `exclude_localhost`| `TAKT_EXCLUDE_LOCALHOST` | `true`                     | Skip tracking when running on localhost.                                                     |
| `exclude`          | `TAKT_EXCLUDE`           | `''`                       | Comma-separated path prefixes never tracked (segment-bounded), e.g. `/app,/account`. **Requires `mode: sdk`** — core-php throws in other modes rather than silently dropping the paths. |
| `nonce`            | `TAKT_NONCE`             | `null`                     | CSP nonce for the inline `<script>`. Request-scoped — see notes below.                       |

## Notes

- `domain`, `endpoint`, `script_origin`, `mode`, `outbound`, `files`, `file_extensions`, `tagged`, `not_found`, `exclude_localhost` and `nonce` feed the client-side `SnippetRenderer` (rendered by `@takt`).
- `outbound`, `files`, `tagged` and `not_found` are opt-in autocapture toggles — each adds a token to the single `data-auto` attribute the bundled `takt.auto.js` reads; `file_extensions` narrows which downloads count.
- `endpoint`, `domain` and `api_key` feed the server-side `Takt` facade.
- `api_key` must be an **ingest-scoped** key bound to the configured `domain`.
- `nonce` is request-scoped. Set a static value here only if your CSP uses one; otherwise rebind the `SnippetRenderer` per request with a fresh nonce.
