---
id: lsn_supabase_revoke_from_public_insufficient_default_privileges
title: "Diagnose anon executing a service_role-only RPC on Supabase — REVOKE FROM PUBLIC isn't enough"
type: debugging_lesson
tier: community
summary: "On Supabase, `REVOKE ALL … FROM PUBLIC; GRANT … TO service_role` does NOT make a function service_role-only: the long-standing default grants EXECUTE to anon+authenticated on every new public function, and REVOKE FROM PUBLIC leaves those grants intact. A SECURITY DEFINER function without its own auth gate is then anon-callable via PostgREST, bypassing RLS. Fix: REVOKE FROM PUBLIC, anon, authenticated and GRANT to service_role — the 2026-10-30 grant switch does not close this hole."
context:
  tools: []
  languages:
    - sql
    - typescript
  platforms:
    - postgres
    - supabase
  tags:
    - supabase
    - postgres
    - security
    - security-definer
    - grants
    - default-privileges
    - rls
last_validated_at: "2026-12-27"
version: 2
changed_at: "2027-01-01"
---

## Symptom

You wrote a privileged Postgres function meant to be called **only** by your backend (a cron job, a dispatcher route, an Edge Function) using the Supabase service key. You locked it down the way it looks correct:

```sql
REVOKE ALL ON FUNCTION public.get_secret_for_owner(uuid) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION public.get_secret_for_owner(uuid) TO service_role;
```

But anyone with your **public anon key** (it ships in your browser bundle) can call it directly through PostgREST:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST \
  "$SUPABASE_URL/rest/v1/rpc/get_secret_for_owner" \
  -H "apikey: $ANON_KEY" -H "Authorization: Bearer $ANON_KEY" \
  -H "Content-Type: application/json" -d '{"p_owner_id":"…"}'
# → 200, with the function's real result. NOT "permission denied".
```

If the function is `SECURITY DEFINER` (bypasses RLS) and has no internal auth check, that 200 means an unauthenticated caller just read a secret, leaked another tenant's data, or mutated state.

## Why — `REVOKE … FROM PUBLIC` is not `REVOKE … FROM anon, authenticated`

Supabase's long-standing default-privileges grant on the `public` schema:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT EXECUTE ON FUNCTIONS TO anon, authenticated, service_role;
```

Where it is in force, **every** new function in `public` gets EXECUTE granted to `anon` and `authenticated` automatically, as explicit role grants. `REVOKE ALL … FROM PUBLIC` only removes the `PUBLIC` pseudo-role grant — it does **not** remove the explicit `anon`/`authenticated` grants. The function stays callable by both. On this default the `GRANT … TO service_role` you added changes nothing and creates a false sense of lock-down; on the newer one it is required (see below).

Two access layers are in play, and neither the REVOKE-FROM-PUBLIC nor "service_role bypasses RLS" intuition closes the hole:

1. **RLS** — only relevant for `SECURITY INVOKER` functions and direct table access. A `SECURITY DEFINER` function runs as its owner and **bypasses RLS entirely**.
2. **Function EXECUTE privilege** — this is what actually gates RPC calls, and it is still granted to anon/authenticated.

A DEFINER function that derives its scope from a *parameter* (e.g. "give me the key for owner X") rather than from `auth.uid()` has no gate at all once anon can execute it.

### Since 2026-10-30: the switch does not close this hole

Supabase changelog #45329 changed what a new `public` object is born with: new
projects from 2026-05-30, existing projects from 2026-10-30. Objects that
already existed keep their grants. Which default a project is on today is
per-project state, so read it instead of inferring it from the date:

```sql
SELECT coalesce(defaclnamespace::regnamespace::text, 'GLOBAL') AS schema,
       defaclobjtype, defaclacl          -- r = tables, S = sequences, f = functions
FROM pg_default_acl
WHERE defaclrole = 'postgres'::regrole
ORDER BY 1, 2;
```

The changelog's opt-in SQL covers tables and sequences only. The API security
guide also revokes the function default for the three roles, as a separate
statement. So a project can be in either state for functions. Measured on
`supabase/postgres` 17.6 (2026-12-27), who can execute a new function:

| step | function default for the roles in force | function default for the roles revoked |
|---|---|---|
| after `CREATE FUNCTION` | anon, authenticated, service_role | anon, authenticated, service_role — through `PUBLIC` |
| after `REVOKE ALL … FROM PUBLIC` | anon, authenticated, service_role (**the leak**) | nobody, **not even service_role** |
| after also revoking `anon, authenticated` | service_role | nobody |
| after also granting `service_role` | service_role | service_role |

Two things follow. A new function is callable by `anon` in both states, because
Postgres itself grants `EXECUTE` to `PUBLIC`; revoking a default for one schema
cannot remove that. And a migration that relies on `service_role` keeping its
default grant locks out its own backend once the function default is gone.
Functions created earlier keep whatever they were stamped with.

## The fix — name every role, then assert

```sql
REVOKE ALL ON FUNCTION public.get_secret_for_owner(uuid) FROM PUBLIC, anon, authenticated;
GRANT EXECUTE ON FUNCTION public.get_secret_for_owner(uuid) TO service_role;
-- both lines are needed: together they end the same on either default.
```

Bake a guard into the migration so a later `DROP FUNCTION + CREATE` (which re-applies default privileges) can't silently re-open it:

```sql
DO $$
BEGIN
  IF has_function_privilege('anon', 'public.get_secret_for_owner(uuid)', 'EXECUTE')
  OR has_function_privilege('authenticated', 'public.get_secret_for_owner(uuid)', 'EXECUTE') THEN
    RAISE EXCEPTION 'SECURITY: anon/authenticated still hold EXECUTE';
  END IF;
  IF NOT has_function_privilege('service_role', 'public.get_secret_for_owner(uuid)', 'EXECUTE') THEN
    RAISE EXCEPTION 'service_role lost EXECUTE: the backend cannot call this function';
  END IF;
END $$;
```

Note: bare `CREATE OR REPLACE` keeps existing grants, but `DROP FUNCTION … ; CREATE FUNCTION …` resets to the defaults → anon/authenticated can execute again, through the role grants or through `PUBLIC`. The assertion catches that regression as long as it runs in the migration that re-creates the function.

To stop new functions from being callable by default, revoke the global `PUBLIC` default as well (no `IN SCHEMA`), and from then on grant every function explicitly:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE postgres REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC;
ALTER DEFAULT PRIVILEGES FOR ROLE postgres IN SCHEMA public
  REVOKE EXECUTE ON FUNCTIONS FROM anon, authenticated, service_role;
```

### Sibling gotcha — the reverse direction also bites

The same default-privilege machinery is why a function granted **only** to `authenticated` is still uncallable from a `service_role` client when the function is `SECURITY INVOKER`: its body re-checks EXECUTE for every nested helper it calls, and those helpers are authenticated-only too. Don't fix that by granting the whole call tree to service_role — wrap it in a thin `SECURITY DEFINER` shim granted only to service_role, so nested calls run as the owner. Keep that shim service_role-only with the explicit `REVOKE … FROM PUBLIC, anon, authenticated` above, or you reopen this exact leak.

## Detection

Ask the catalog; it sees the end state whatever the migrations say:

```sql
-- SECURITY DEFINER functions in public that anon can execute
SELECT p.oid::regprocedure
FROM pg_proc p
WHERE p.pronamespace = 'public'::regnamespace
  AND p.prosecdef
  AND has_function_privilege('anon', p.oid, 'EXECUTE')
ORDER BY 1;
```

As a first pass over the files alone:

```bash
# Migrations that grant to service_role but never revoke from anon:
grep -rl 'TO service_role' supabase/migrations \
  | xargs grep -LE 'REVOKE (ALL|EXECUTE).*FROM.*anon'
```

Then behaviorally confirm, calibrating against a non-existent function (real 404):

```bash
# nonexistent → 404 PGRST202; your fn → 200 means anon executed it (leak)
for fn in __nope_fn your_service_only_fn; do
  curl -s -o /dev/null -w "$fn %{http_code}\n" -X POST "$SUPABASE_URL/rest/v1/rpc/$fn" \
    -H "apikey: $ANON_KEY" -H "Authorization: Bearer $ANON_KEY" \
    -H "Content-Type: application/json" -d '{}'
done
```

Prioritise `SECURITY DEFINER` functions whose scope comes from a parameter (owner_id, workflow_id, org_id) and that have no `auth.uid()`/`is_admin`/`can_*` gate — those are the ones that leak or mutate when reached by anon.

## When this does NOT apply

- The function already has an internal gate (`auth.uid()` null-check, `is_admin()`, `can_edit_*()`, a `verify_api_key()` capability check). Anon reaching it gets an empty/`permission denied` result — the gate, not the grant, is the boundary.
- The function is intentionally anon-callable by design (public analytics ingest, status dashboards, capability-token resolvers, API-key-verified RPCs the MCP server calls with the anon key). Revoking would break it — verify the caller's key before revoking.
- You are not on Supabase / not exposing the schema via PostgREST, and no role mirrors the default-privileges grant.

## Related

- [[lsn_supabase_data_api_grant_switch_checklist]] — the per-project checklist for the 2026-10-30 switch.
- [[lsn_postgres_security_definer_auth_uid_null]] — DEFINER bypasses RLS and `auth.uid()` is NULL inside it; pass ids explicitly. The reason parameter-scoped DEFINER functions have no gate.
- [[lsn_rls_fails_for_caller_knows_secret]] — when a DEFINER RPC is the right tool; pair it with this REVOKE so it isn't world-callable.
- [[lsn_defense_in_depth_rls_eq_filter]] — defense-in-depth filters; same mindset, different layer.
- [[lsn_supabase_authenticated_statement_timeout]] — another "same RPC, different role, different behavior" surprise.

Surface this from a session with:

```js
search_lessons({ query: "supabase service_role only function anon execute revoke from public", platforms: ["supabase"] })
get_lesson({ id: "lsn_supabase_revoke_from_public_insufficient_default_privileges" })
```

Sources: https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically and https://supabase.com/docs/guides/api/securing-your-api (both read 2026-12-27).
