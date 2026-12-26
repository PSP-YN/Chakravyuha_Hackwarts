# File Inventory — KRISHI CONNECT 360

Recursive tree at observed main source baseline: 225 paths, `truncated=false`.

Key paths:
- `app/`: landing, login/signup, workspace, storage guardian, market-price proxy, health/legal routes.
- `components/`: role dashboards, market, machinery, FPO, operations, storage guardian, simulator and language UI.
- `lib/`: domain models, error handling, storage simulation and Supabase client.
- `content/voice-guides/`: English/Kannada role scripts.
- `supabase/migrations/`: 42 timestamped SQL migrations.
- `supabase/functions/storage-guardian/`: Deno Edge Function and risk heuristic.
- `hardware/krishi-guard/`: ESP32 firmware, secrets example, certificates, PlatformIO, Wokwi diagrams and scenarios.
- `docs/`: CTO charter, PRD, business model, architecture, data/security, workflows, operations, QA, risk, pilot, data evidence, startup plan, roadmap and trust workflows.
- `tests/domain.test.cjs`, `tests/i18n.test.cjs`.
- `.github/workflows/ci.yml`.

Not every source file or migration was opened; inventory is not a complete code audit.