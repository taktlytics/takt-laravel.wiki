# Takt for Laravel

Laravel integration for [Takt](https://github.com/vskstudio) — privacy-friendly analytics. Drop one `@takt` Blade directive in your layout for client-side tracking, and use the `Takt` facade to send server-side events from your application code.

Built on the framework-agnostic core, [`vskstudio/takt-core-php`](https://github.com/taktlytics/takt-core-php).

## Install

```bash
composer require vskstudio/takt-laravel
```

PHP 8.1+ · Laravel 10, 11, or 12.

## Auto-discovery

There is nothing to wire up. The `TaktServiceProvider` and the `Takt` facade alias are registered automatically through Laravel package auto-discovery — no manual provider registration or `config/app.php` edits required.

Add the directive to your layout `<head>`:

```blade
<head>
    @takt
</head>
```

That is enough to start collecting client-side analytics.

## Pages

- [[Installation]] — requirements, publishing config, env vars.
- [[Configuration]] — every config key and its env variable.
- [[Client Side Tracking|Client-Side-Tracking]] — the `@takt` Blade directive and delivery modes.
- [[Server Side Events|Server-Side-Events]] — the `Takt` facade, `event()`, `pageview()`, `Revenue`.
