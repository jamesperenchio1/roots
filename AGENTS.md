# Roots: agent guide

Thai plant marketplace with QR-code provenance. Next.js App Router, TypeScript, Tailwind, shadcn/ui,
TanStack Query, hosted Supabase (auth, Postgres, storage, edge functions), Sentry.

Pushing to `main` deploys to production. `README.md` covers setup and features, but its description
of the data layer is out of date: follow this file and the code.

## Commands

```bash
npm run dev
npm run typecheck && npm run lint && npm run i18n:check && npm test   # what CI checks first
npm run build && npm run test:e2e                                     # Playwright, second CI job
```

## Where things live

| Area | Path |
|---|---|
| Routes (thin) and page bodies | `src/app/`, `src/page-components/` |
| Reads: Supabase rows to app types | `src/lib/api.ts` (`fetch*`, `map*`), `src/lib/messaging.ts` |
| Query hooks and cache keys | `src/hooks/queries/`, `src/lib/queryKeys.ts` |
| Supabase clients | `src/lib/supabase/{client,public,server}.ts` |
| Types, validation | `src/types/`, `src/lib/validation.ts` |
| Translations | `src/i18n/locales/{en,th}` |
| Schema, security checks, edge functions | `supabase/migrations/`, `supabase/tests/rls/`, `supabase/functions/` |

`src/data/mockData.ts` is an in-memory cache left over from the prototype. Its arrays start empty.
Don't add new features to it, and don't treat an empty array in it as "no data".

## Rules

- **The database enforces security, not the UI.** Every table has row-level security. Users can't
  write order or payment rows directly: those changes go through database functions (`create_order`,
  `order_action`, `confirm_direct_payment`).
- **Never select every column of `profiles`.** Use `PUBLIC_PROFILE_COLUMNS` from
  `src/lib/profile-columns.ts`. Private fields come only from the `get_my_profile` function.
- **Never edit an applied migration.** Add a new timestamped one. Applying it changes the live
  database, so ask first.
- **Every visible string needs English and Thai.** `npm run i18n:check` fails otherwise.
- Keep public pages server-rendered: they carry the SEO. See `docs/ssr-migration.md`.

## Topic docs

`docs/security-hardening.md`, `docs/PROVENANCE.md`, `docs/MARKET_DATA.md`, `docs/PLANT_IDENTIFIER.md`,
`docs/messaging.md`. `AUDIT.md` is historical.
