# Just Lite

[![CI/CD](https://github.com/Mohamadkabalan/just-lite/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/Mohamadkabalan/just-lite/actions/workflows/ci-cd.yml)

The production website of **Just Lite**, a nutrition and diet clinic: [just-lite.com](https://just-lite.com). It is bilingual (Arabic and English) and covers services, diet packages, weekly meal plans, a blog, online appointment booking and a contact form. Clinic staff manage all of it through a Voyager admin panel.

This repository is also a **legacy-modernisation case study**: a Laravel 8 site with only the framework's example tests, `vendor/` committed and no pipeline, brought up to Laravel 13 with static analysis, a security-focused test suite and a gated CI/CD pipeline with automatic rollback.

## What changed

| Area | Before | After |
|---|---|---|
| Framework | Laravel 8 (PHP 7.3+), Laravel Mix | **Laravel 13** (stepped through 9 → 10 → 11 → 12 → 13), **Vite** |
| Admin | Voyager from Packagist | Voyager 1.8 vendored as a local package (`packages/voyager`), with its BREAD-builder 500 fixed and Compass disabled |
| Static analysis | none | **Larastan level 5** |
| Tests | framework example tests only | **~70 feature tests** across 13 suites (below), run against a MariaDB copy of the real schema |
| Delivery | no pipeline; `vendor/` committed to git | **GitHub Actions**: audit → analyse → test → build → deploy over SSH with backup, health check and rollback |
| Local environment | Sail | Docker Compose mirroring production (PHP 8.4, MariaDB 11.8, phpMyAdmin) |
| Security | framework defaults | security headers, CSP (report-only), rate limits, upload guard, role hardening, `composer audit` in CI |
| Performance | full CSS/JS bundles, original images | trimmed bundles with long-lived caching, WebP images with explicit sizes, lazy loading |
| Compliance | no privacy policy or consent | privacy policy, cookie consent, self-hosted fonts, data-retention clean-up |
| SEO and i18n | one URL per page | per-language URLs, per-page titles and canonicals, sitemap |
| Operations | default single log file | daily log files, email alert on errors, branded bilingual error pages |

Each upgrade step is its own commit, so the history can be followed one framework version at a time.

## Test suite

| Suite | Tests | What it guards |
|---|---|---|
| `SecurityTest` | 10 | Security headers, rate limiting, XSS escaping, upload guard rejecting disguised scripts, admin access by role |
| `BugFixTest` | 17 | Regressions found in the post-upgrade bug scan |
| `SeoTest` | 8 | Titles, canonicals, per-language URLs, sitemap |
| `SmokeTest` | 7 | Every public page and the admin render |
| `FormTest` | 6 | Booking and contact validation, spam check, notifications |
| `PrivacyTest` | 5 | Privacy page, cookie consent, retention clean-up |
| `MonitoringTest` | 3 | Log channels and error alerts |
| `ImageTest` | 3 | WebP variants and image dimensions |
| `AccessibilityTest`, `CspTest`, `ErrorPageTest`, `AssetTest` | 2 each | Landmarks and labels, CSP header, error pages, built assets |

CI loads `tests/fixtures/ci-database.sql`, the production schema and public content with every table that holds personal data dumped as schema only, and then runs the migrations on top. New migrations are therefore always tested against the real schema. See [tests/fixtures/README.md](tests/fixtures/README.md).

## Pipeline

```mermaid
flowchart LR
    Push[Push to any branch] --> Test["Tests & static analysis<br/>composer validate + audit<br/>migrations on MariaDB 11.8<br/>Larastan, PHPUnit"]
    Push --> Assets[Vite build]
    Test --> Gate{master?}
    Assets --> Gate
    Gate -->|yes| Deploy["SSH deploy<br/>scripts/deploy.sh"]
    Deploy --> Steps["maintenance mode → fast-forward<br/>→ composer install --no-dev<br/>→ DB backup → migrate<br/>→ cache → health check"]
    Steps -->|failure| Rollback[Reset code and vendor/<br/>to previous commit]
    Steps -->|success| Live[Health check from outside:<br/>/ and /admin/login render HTML]
```

The deploy key on the server is restricted to `scripts/deploy.sh` (no shell, no forwarding). Full setup and recovery steps are in [DEPLOYMENT.md](DEPLOYMENT.md).

## Run it locally

Requires Docker with Compose v2.

```bash
cp .env.docker.example .env
docker compose up -d --build
```

| URL | What |
|---|---|
| http://localhost:8080 | The site |
| http://localhost:8080/admin | Voyager admin |
| http://localhost:8081 | phpMyAdmin |

Put a database dump in `docker/mariadb/initdb/` before the first start to import it. To re-import, run `docker compose down -v && docker compose up -d`. Local mail is written to `storage/logs/laravel.log` and is never sent.

Run the checks inside the container:

```bash
docker compose exec app php artisan test
docker compose exec app vendor/bin/phpstan analyse
```

## Stack

PHP 8.4 · Laravel 13 · Voyager 1.8 · MariaDB 11.8 · Vite · Bootstrap · PHPUnit 12 · Larastan · GitHub Actions · Docker · Hostinger (LiteSpeed)
