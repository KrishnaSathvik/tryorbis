# Dynamic Showcase Reports

Replace hardcoded mock data on Landing and Examples pages with real validation reports fetched from the database via a public edge function.

## Problem

Both `Landing.tsx` and `Examples.tsx` display hardcoded mock report data. This undermines credibility — the landing page says "Real Output" but shows fabricated numbers. Fetching actual Orbis reports proves the tool works.

## Constraints

- Landing and Examples pages are public (unauthenticated visitors).
- `validation_reports` table has RLS scoped to `user_id` — anonymous reads are blocked.
- Must not degrade page load performance or break if the DB is unreachable.

## Design

### 1. Database Migration

Add a boolean flag to `validation_reports`:

```sql
ALTER TABLE validation_reports
  ADD COLUMN is_showcase boolean NOT NULL DEFAULT false;
```

No RLS policy changes. The edge function bypasses RLS via the service role key.

After deploying, flag reports manually:

```sql
UPDATE validation_reports SET is_showcase = true WHERE id IN ('...', '...', '...');
```

Pick one Build, one Pivot, one Skip report that represent good output.

### 2. Edge Function: `showcase-reports`

Location: `supabase/functions/showcase-reports/index.ts`

- Public endpoint (`verify_jwt = false` in `config.toml`)
- Uses `SUPABASE_SERVICE_ROLE_KEY` to create a service-role Supabase client
- Queries: `SELECT * FROM validation_reports WHERE is_showcase = true ORDER BY created_at DESC LIMIT 5`
- Strips `user_id` from each row before returning
- Returns `{ reports: [...] }` with full report data (scores, verdict, pros, cons, all intelligence layers, market_sizing, evidence_links)
- CORS headers for cross-origin access

### 3. Frontend: Shared Fetch Helper

New file: `src/lib/showcase.ts`

- `fetchShowcaseReports()`: calls the edge function, caches result in a module-level variable so repeated calls don't re-fetch
- Returns `Report[]` or empty array on failure
- Type definition for the showcase report shape matching the DB row (minus `user_id`)

### 4. Frontend: Landing.tsx

- On mount, call `fetchShowcaseReports()`
- Pick the first report with verdict `"Build"` for the hero showcase
- Map DB fields to the existing 10-dimension grid:
  - `wtp_signals` -> "Willingness to Pay"
  - `competition_density` -> "Competition Density"
  - `market_timing` -> "Market Timing"
  - `icp` -> "ICP Precision"
  - `workaround_detection` -> "Workarounds"
  - `feature_gap_map` -> "Feature Gaps"
  - `platform_risk` -> "Platform Risk"
  - `gtm_strategy` -> "GTM Strategy"
  - `pricing_benchmarks` -> "Pricing Benchmark"
  - `defensibility` -> "Defensibility"
- Map evidence from `evidence_links` or extract quotes from intelligence layer summaries
- Keep current `exampleReport` constant as fallback if fetch fails or no Build report exists
- Show skeleton pulse on the report card while loading

### 5. Frontend: Examples.tsx

- On mount, call `fetchShowcaseReports()`
- Map up to 3 reports into the existing card format: idea, verdict, scores, pros, cons, TAM/SAM/SOM from `market_sizing`
- Keep current `exampleReports` constant as fallback
- Show skeleton pulse on cards while loading

## Fallback Strategy

Both pages render immediately with a loading skeleton. If the fetch fails (network error, empty result, edge function down), they fall back to the existing hardcoded mock data. The user never sees an error state — they see either real data or the mock data.

## Files Changed

- `supabase/config.toml` — add `[functions.showcase-reports]` entry
- `supabase/functions/showcase-reports/index.ts` — new edge function
- `supabase/migrations/<timestamp>_add_is_showcase.sql` — new migration
- `src/lib/showcase.ts` — new shared fetch + cache helper
- `src/pages/Landing.tsx` — replace static `exampleReport` with dynamic fetch
- `src/pages/Examples.tsx` — replace static `exampleReports` with dynamic fetch

## Out of Scope

- Admin UI for toggling `is_showcase` (use Supabase dashboard for now)
- Auto-selecting showcase reports based on quality score
- Caching at the edge function level (reports change rarely, client-side cache is sufficient)
