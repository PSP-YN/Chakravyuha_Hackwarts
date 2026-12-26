# Implementation Status — KRISHI CONNECT 360

| Area | Status | Evidence / caveat |
|---|---|---|
| Product requirements and operating model | Detailed documentation | Extensive CTO, PRD, workflow, trust and pilot docs exist. |
| Web application | Implemented in repository | Next.js App Router and role dashboards present; build not run in this audit. |
| Supabase schema/RLS | Extensive migration set | 42 timestamped migration files are present; no deployed migration replay/ACL query run. |
| Auth and participant roles | Implemented in repository | Role authority intended from trusted app_metadata; real magic-link/signup acceptance remains open. |
| Market listings/offers | Implemented in code/SQL | Triggers and state guards exist; no live two-account transaction rerun. |
| Machinery booking | Implemented in SQL | Capacity and overlap guards documented; no concurrency test run here. |
| FarmLoop quality | Implemented in code/SQL | Participant-supplied moisture/contamination not independently certified. |
| Transport lifecycle | Implemented in SQL | Job snapshot and actor-specific transitions documented; no live job run. |
| FPO attribution | Implemented in SQL | Aggregate quantity equality/member snapshots documented; no live FPO test. |
| Municipality workflow | Implemented in SQL | District restrictions and verified-role response documented; contact freshness is time-sensitive. |
| Market price proxy | Implemented in repo | AGMARKNET source documented; endpoint freshness/current behavior not checked. |
| Storage Guardian | Prototype | Simulation and code paths present; actual physical node and grain-condition efficacy unverified. |
| QA | Project-reported integration work | 8 domain tests and several temporary Postgres/browser/Deno/PlatformIO checks are documented; not rerun in this audit. |
| Production readiness | Controlled beta / gates open | Repo docs list real-account RLS, magic link, backup/restore, support, retention and hardware gates as not yet verified. |
| Commercial adoption | Not validated | No paid users, completed transaction outcomes or partner agreements verified. |