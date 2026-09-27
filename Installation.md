# Installation

## Requirements

- PHP 8.1+
- Laravel 10, 11, or 12

## Install

```bash
composer require vskstudio/takt-laravel
```

The package pulls in the framework-agnostic core `vskstudio/takt-core-php`.

## Auto-discovery

The service provider and the `Takt` facade are registered automatically via Laravel package auto-discovery. No manual registration is needed.

## Publish the config (optional)

The package ships with working defaults sourced entirely from the environment. To customise the config file:

```bash
php artisan vendor:publish --tag=takt-config
```

This writes `config/takt.php`.

## Environment variables

| Env variable             | Default                  |
| ------------------------ | ------------------------ |
| `TAKT_DOMAIN`            | `''`                     |
| `TAKT_ENDPOINT`          | `https://taktlytics.com` |
| `TAKT_API_KEY`           | `null`                   |
| `TAKT_MODE`              | `inline`                 |
| `TAKT_OUTBOUND`          | `false`                  |
| `TAKT_FILES`             | `false`                  |
| `TAKT_EXCLUDE_LOCALHOST` | `true`                   |

This is only the common subset. See [[Configuration]] for the full list, including the autocapture toggles (`TAKT_TAGGED`, `TAKT_NOT_FOUND`, `TAKT_FILE_EXTENSIONS`), the advanced options (`TAKT_SAMPLE_RATE`, `TAKT_TRACK_QUERY`, `TAKT_QUERY_PARAMS`, `TAKT_EXCLUDE`, `TAKT_RESPECT_DNT`, `TAKT_ENABLED`, `TAKT_SCRUB_URL`) and route redaction (`TAKT_REDACT_ROUTES`, `TAKT_ROUTE_TEMPLATES`).

Example `.env`:

```dotenv
TAKT_DOMAIN=example.com
TAKT_ENDPOINT=https://taktlytics.com
TAKT_API_KEY=ingest_xxxxxxxxxxxxxxxx
TAKT_MODE=inline
```

`TAKT_ENDPOINT` is Takt's address (the same hosted service for everyone), defaulting to `https://taktlytics.com` — override it only if you run a first-party proxy or a custom collector.

See [[Configuration]] for the meaning of each key.
