# Test Evidence — KRISHI CONNECT 360

## Project-reported checks

The repository's QA document reports eight domain tests; temporary PostgreSQL integration tests; Chrome/Firefox browser smoke tests; Deno Edge Function typecheck/lint/format and negative request tests; and PlatformIO builds for both Wokwi and physical firmware compile targets.

The same QA document explicitly lists live magic-link, post-migration two-account RLS, real participant transaction, FPO/municipality live workflow, physical sensor telemetry, backup restore and fluent Kannada review as NOT YET VERIFIED.

## This audit session

- Tests executed: 0.
- Typecheck/build/lint: NOT RUN.
- Dependency audit: NOT RUN.
- Supabase migration replay/live ACL: NOT RUN.
- Live browser acceptance: NOT RUN.
- Physical firmware compile/flash/telemetry: NOT RUN.

## Required rerun

Execute current scripts at current HEAD in an isolated environment; then perform live staging acceptance with two distinct accounts and no production data. Keep hardware tests bench-only and document real sensor calibration separately.