## 2026-12-14 — Bilingual documentation and feature previews

- Added matching Indonesian/English README files with language links and the owner logo.
- Added three browser captures of actual feature screens with route, revision and SHA-256 evidence.
- Updated verification notes; production integrations and prior QA/legal status remain unverified.

# Changelog

## Unreleased - 2026-12-13

- Add a local UI preview, a manifest-based stack diagram, asset sources, and verification evidence to the commercial README.
- Keep deployment, ZIP packaging, remote push, and final commercial terms pending.

All notable changes to **Velora Inventory Management System** (`Inventory-Management-Sietem`) are documented in this file.

## [1.0.0] - 2026-12-13 (Commercial Release Preparation)

### Security Hardening
- Added explicit Spatie `permission:` middleware guards to all internal `/ajax/*` endpoints (`routes/web.php`) so unprivileged or customer accounts cannot query internal users, suppliers, customers, finance categories, or product cost prices.
- Added CSV formula injection sanitization (`=`, `+`, `-`, `@`, tab, CR) in `App\Services\ReportingService::exportCsv()` for `sales`, `stock`, `procurement`, and `sla` CSV exports.
- Hardened `Database\Seeders\UserSeeder` to skip seeding default `admin@admin.com` credentials in `production` unless `SEED_DEFAULT_ADMIN_PASSWORD` is explicitly provided.
- Hardened `config/log-viewer.php` so `opcodesio/log-viewer` defaults to disabled in `production` unless `LOG_VIEWER_ENABLED=true` is explicitly configured.
- Updated `.env.example` with `LOG_VIEWER_ENABLED=false` and `SEED_DEFAULT_ADMIN_PASSWORD=` placeholders.
- Added `bootstrap/cache/.gitignore` so `bootstrap/cache` exists on fresh clones and ZIP extractions for `composer install`.

### Documentation & Commercial Packaging
- Added `VERSION` (`1.0.0`), `CHANGELOG.md`, `COMMERCIAL-LICENSE.md` (draft pending owner approval), and `THIRD-PARTY-NOTICES.md`.
- Updated `README.md` with Velora ID branding, complete module overview (Inventory Ledger, Stock Opname, POS & Cash Shifts, Procurement 3-Way Match, Customer Portal, Work Management, Shipping/Tracking, Finance/AP/Refunds, Reports), testing instructions, and support contact.
