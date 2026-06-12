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
    'api_key' => env('TAKT_API_KEY'),
    'mode' => env('TAKT_MODE', 'inline'),
    'outbound' => env('TAKT_OUTBOUND', false),
    'files' => env('TAKT_FILES', false),
    'exclude_localhost' => env('TAKT_EXCLUDE_LOCALHOST', true),
];
```

## Keys

| Key                | Env variable             | Default                    | Description                                                                                  |
| ------------------ | ------------------------ | -------------------------- | -------------------------------------------------------------------------------------------- |
| `domain`           | `TAKT_DOMAIN`            | `''`                       | The site/domain registered in Takt that data is attributed to.                               |
| `endpoint`         | `TAKT_ENDPOINT`          | `https://takt.example.com` | Base URL of your Takt ingest endpoint.                                                        |
| `api_key`          | `TAKT_API_KEY`           | `null`                     | Ingest-scoped API key used for server-side events. Server-side only — never sent to browsers.|
| `mode`             | `TAKT_MODE`              | `inline`                   | Client snippet delivery mode: `inline`, `cdn`, or `asset`. See [[Client-Side-Tracking]].     |
| `outbound`         | `TAKT_OUTBOUND`          | `false`                    | Track clicks on outbound links.                                                              |
| `files`            | `TAKT_FILES`             | `false`                    | Track file download clicks.                                                                  |
| `exclude_localhost`| `TAKT_EXCLUDE_LOCALHOST` | `true`                     | Skip tracking when running on localhost.                                                     |

## Notes

- `domain`, `endpoint`, `mode`, `outbound`, `files` and `exclude_localhost` feed the client-side `SnippetRenderer` (rendered by `@takt`).
- `endpoint`, `domain` and `api_key` feed the server-side `Takt` facade.
- `api_key` must be an **ingest-scoped** key bound to the configured `domain`.
