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

| Env variable             | Default                    |
| ------------------------ | -------------------------- |
| `TAKT_DOMAIN`            | `''`                       |
| `TAKT_ENDPOINT`          | `https://takt.example.com` |
| `TAKT_API_KEY`           | `null`                     |
| `TAKT_MODE`              | `inline`                   |
| `TAKT_OUTBOUND`          | `false`                    |
| `TAKT_FILES`             | `false`                    |
| `TAKT_EXCLUDE_LOCALHOST` | `true`                     |

Example `.env`:

```dotenv
TAKT_DOMAIN=example.com
TAKT_ENDPOINT=https://ingest.takt.io
TAKT_API_KEY=ingest_xxxxxxxxxxxxxxxx
TAKT_MODE=inline
```

See [[Configuration]] for the meaning of each key.
