# Cloud and Infrastructure — KRISHI CONNECT 360

## Topology documented by repository

- Web: Vercel, Mumbai region (`bom1`), production URL in README.
- Identity/data/storage: Supabase project in ap-south-1 per deployment docs.
- Device API: Supabase Edge Function `storage-guardian`.
- Mandi reference data: cached Next.js server route to AGMARKNET.
- Hardware: ESP32 HTTPS telemetry to Edge Function.
- CI: GitHub Actions workflow for typecheck/tests/build/dependency audit; no workflow run triggered by this audit.

These are repository-documented environment details, not independently live-checked current service state.

## Release process

Docs require feature-branch freeze, clean working tree, tests, pre-release backup, timestamp-ordered migrations, Edge Function deployment with verify_jwt=false, auth redirect and email checks, reviewed merge to main, Vercel READY check and two-account acceptance.

## Open operations work

- Current Supabase migration state and Vercel deployment commit/alias not checked.
- Email magic-link delivery/redirect not verified.
- Backup indicator is not a restore drill; RPO/RTO and encrypted off-site backup process need sign-off.
- Retention, account export/deletion, support and incident response need operational owners.
- CI workflow exists but no run executed in this audit; do not activate account Actions without separate approval.
- Physical hardware telemetry/credential rotation and update process need field SOP.