---
name: roots-persistent-feature
description: Use when adding or changing anything Roots saves or loads, such as a new table, column, form field, list, filter or order step, or when data disappears on refresh, shows stale or empty, or a write fails with "permission denied" or a row-level security error.
---

# Data-backed feature in Roots

Work from the database outwards. `README.md` still describes an older "hydrate" design: don't copy it.

1. **Migration.** New `supabase/migrations/<YYYYMMDDHHMMSS>_<name>.sql`, later than the newest one.
   Enable row-level security and add a policy per operation in the same file. Grant only the columns
   each role needs.
2. **Security check.** Extend `supabase/tests/rls/` in the style of `security_1a.sql`: prove the
   wrong user is refused.
3. **Type and mapping.** Type in `src/types/`, then `map*` and `fetch*` in `src/lib/api.ts`
   (`src/lib/messaging.ts` for chat). Throw on error so the hook can show it.
4. **Cache key.** Add it to the matching group in `src/lib/queryKeys.ts`. Never write a key inline.
5. **Hook.** In `src/hooks/queries/`. If you seed `initialData`, return `undefined` when empty (see
   `nonEmpty` in `useUserData.ts`): an empty array counts as fresh data and hides the real result.
6. **Write.** After it succeeds, invalidate every key that shows the data, including public lists.
7. **UI.** Body in `src/page-components/` or `src/components/`. Handle loading, empty and error.
   Strings in both `en` and `th`.
8. **Check.** `npm run typecheck && npm run lint && npm run i18n:check && npm test && npm run build`

**Orders and payments:** never insert or update `transactions` from the client. Extend the database
function (`create_order`, `order_action`, `confirm_direct_payment`) and re-run `orders_rpc_1b.sql`.

**Applying the migration** (`supabase db push`) changes the live database, and the code that needs it
deploys on push. Ask first, apply the migration before pushing, and keep it compatible with the
version already live.

| Symptom | Look at |
|---|---|
| Saves, then gone on refresh | The write never reached Supabase, or its error was swallowed |
| Empty until you navigate away and back | Empty `initialData`, or a key that isn't invalidated |
| `permission denied for column` | A `profiles` select outside `PUBLIC_PROFILE_COLUMNS` |
| Works for the seller, empty for others | Missing public read policy |
