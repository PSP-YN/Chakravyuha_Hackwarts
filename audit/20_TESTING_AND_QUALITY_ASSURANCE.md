# Testing and Quality Assurance — KRISHI CONNECT 360

## Repository test assets

The tree contains two Node test files: `tests/domain.test.cjs` and `tests/i18n.test.cjs`. Package scripts define typecheck, test, build, npm audit and separate PlatformIO Wokwi hardware build.

## Project-reported validation

`docs/07-qa-release.md` reports:
- Eight domain tests for paise arithmetic, net realisation, FPO allocation, transport state machine, storage scoring and role-appropriate offers.
- Temporary PostgreSQL 17 tests for FPO aggregation, role restrictions, transport job creation/state transitions, municipality district enquiries and signup consent trigger.
- Chrome and Firefox local browser smoke tests across routes, role signup, Kannada UI/audio, responsive 390px layouts and no console/network errors after serialized auth initialization.
- Deno typecheck/lint/format and local Edge Function preflight/method/JSON/auth/body-size rejection checks.
- PlatformIO builds for Wokwi and physical certificate-validated firmware targets.

These are project-authored build-phase reports, not rerun by this audit.

## Explicitly not verified according to project QA

- Real magic-link delivery with a new account.
- Live two-account buyer/seller transactions and all RLS denial cases after migrations.
- Real farmer/transporter accepted job and private evidence upload/download.
- Live FPO aggregation and municipality account workflow.
- Physical ESP32/DHT22/DS18B20 readings, Wi-Fi telemetry and key revocation on hardware.
- Backup restore, retention approval, incident exercise and fluent-speaker Kannada review.

## This audit session

- Tests run: 0.
- Build/lint/typecheck: not run.
- Supabase migration replay or live DB query: not run.
- Browser end-to-end run: not run.
- Hardware build or physical test: not run.

## Additional acceptance

Rerun all checks at exact current head; test concurrent offer acceptance, booking overlaps, transport cancellation/retry, FPO duplicate member allocations, cross-district municipal requests, Storage path escape, notification recipient scope, device replay and hourly rate limits.