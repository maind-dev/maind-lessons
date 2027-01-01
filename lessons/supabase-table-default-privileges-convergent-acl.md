---
id: lsn_supabase_table_default_privileges_convergent_acl
title: "Fix a lockdown migration that fails its own ACL assertion on db push — Supabase stamps new tables with ALL"
type: debugging_lesson
tier: community
summary: "A migration that creates an RLS-protected table, grants only SELECT and asserts its lockdown passes locally and fails on `db push`, on its own assertion: the old cloud DEFAULT PRIVILEGES hand ALL on new tables to anon/authenticated, and function-level hardening does NOT cover tables. Fix: convergent ACLs — REVOKE ALL first, then GRANT what you mean. Since 2026-10-30 new tables arrive with fewer grants, but the changelog's own SQL leaves TRUNCATE behind, so the REVOKE still matters."
context:
  tools: []
  languages:
    - sql
  platforms:
    - supabase
    - postgres
  tags:
    - supabase
    - postgres
    - grants
    - default-privileges
    - rls
    - local-cloud-drift
    - migrations
    - acl
last_validated_at: "2026-12-27"
version: 2
changed_at: "2027-01-01"
---
## Symptom

A migration creates a new RLS-protected table whose writes are meant to go
exclusively through `SECURITY DEFINER` RPCs. It grants `SELECT` to
`authenticated` (an INVOKER read path needs it) and ends with an assertion of
exactly that posture:

```sql
IF has_table_privilege('authenticated', 'public.new_table', 'INSERT')
   OR has_table_privilege('anon', 'public.new_table', 'SELECT') THEN
  RAISE EXCEPTION 'lockdown violated: writes only via DEFINER RPCs, anon reads nothing';
END IF;
```

Locally everything is green. On `supabase db push` the same file fails — on its
own assertion:

```
Applying migration 20260825230000_work_object_labels.sql...
ERROR: lockdown violated: writes only via DEFINER RPCs, anon reads nothing (SQLSTATE P0001)
```

## Cause: table default privileges, and why function hardening did not save you

Until the switch described below, Supabase cloud projects carried default
privileges along the lines of

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT ALL ON TABLES TO anon, authenticated, service_role;
```

so the moment your `CREATE TABLE` completes, `authenticated` holds `INSERT`
and `anon` holds `SELECT` — before your own `GRANT SELECT` line ever runs.
Your additive grant changed nothing about that; the assertion then told the
truth.

Two details make this easy to mispredict:

- **Function-level hardening does not cover tables.** If the project already
  ran `ALTER DEFAULT PRIVILEGES FOR ROLE postgres REVOKE EXECUTE ON FUNCTIONS
  FROM PUBLIC, anon;`, that fixed *functions only*. `ON TABLES` is a separate
  default-ACL entry, and the permissive table default keeps stamping every new
  relation regardless.
- **Local does not reproduce it.** Newer local stacks are grant-poor: the Supabase
  CLI revokes the default on start and reset (the opposite failure: an INVOKER
  read dies with `permission denied` until you grant explicitly — see
  [[lsn_supabase_local_reset_grant_poor_vs_cloud]]). So the permissive starting
  state exists only in the environment you test last.

### Since 2026-10-30: the same bug, three possible starting states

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

Measured on `supabase/postgres` 17.6 (2026-12-27), a table created by `postgres`
arrives with:

| default in force | `anon`, `authenticated` | `service_role` |
|---|---|---|
| old | everything | everything |
| changelog opt-in SQL (revokes the four CRUD privileges) | `TRUNCATE, REFERENCES, TRIGGER, MAINTAIN` | the same four |
| `REVOKE ALL` on the defaults (the docs' form) | nothing | nothing |

Consequences for a lockdown migration:

- **The symptom above now needs the old default.** You still meet it in a
  project that has not switched and in one that re-granted the old default.
  Tables created before the switch still carry the grants they got then.
- **The middle state is quieter and still wrong.** An assertion that checks only
  `INSERT` and `SELECT` passes, while `anon` holds `TRUNCATE` — and `TRUNCATE`
  is not subject to RLS. PostgREST offers no `TRUNCATE`, so this is reachable
  only over a direct SQL connection or through a function that runs it, but it
  is not the posture the migration claims.
- **The backend can be the one locked out.** On both newer defaults
  `service_role` gets no `SELECT`. Code that reads the table with the service
  key fails with `42501` until the migration grants it.

## Fix: convergent ACLs — cut first, then grant what you mean

```sql
REVOKE ALL ON public.new_table FROM PUBLIC, anon, authenticated;
GRANT SELECT ON public.new_table TO authenticated;   -- and nothing else
-- only if server code reads the table with the service key:
-- GRANT SELECT, INSERT, UPDATE, DELETE ON public.new_table TO service_role;
```

On a grant-poor side the `REVOKE` is a no-op; on a grant-rich side it strips
the default `ALL`, and in between it strips the leftover `TRUNCATE`. All three
starting states land on the identical, asserted end state for `anon` and
`authenticated`. Keep the assertion — it is what turned a silent,
security-relevant drift (an anon-readable table) into a loud push failure.

The general rule: **a migration that both creates a relation and asserts its
ACL must write that ACL convergently (REVOKE + GRANT), never additively.**
Additive grants encode an assumption about the starting state, and the
starting state is precisely what differs between local and cloud, and between a
project before and after its switch.

## Verification and cleanup

Simulate the grant-rich default before pushing:

```sql
-- fake the old cloud default on the freshly created table:
GRANT ALL ON public.new_table TO authenticated, anon;
-- re-run the migration file end to end:
--   the REVOKE must strip the fake grants, the assertion must pass.
```

Then confirm the end state from the catalog, not from app behaviour:

```sql
SELECT has_table_privilege('authenticated','public.new_table','INSERT'),  -- f
       has_table_privilege('anon','public.new_table','TRUNCATE'),         -- f
       has_table_privilege('anon','public.new_table','SELECT'),           -- f
       has_table_privilege('authenticated','public.new_table','SELECT');  -- t
```

On the failed push itself: the migration applies in one transaction, so the
assertion failure rolled back atomically — the remote ledger records nothing,
and the file can be fixed **in place** and re-pushed. No repair migration, and
no phantom risk in this scenario (see [[lsn_supabase_phantom_migrations]] for
the cases where the ledger does lie).

## When this does NOT apply

- **The table is meant to be client-writable** (RLS policies govern INSERT/
  UPDATE directly). Then `authenticated` holding `INSERT` is the design, not a
  violation — there is no lockdown to assert, and the default grant is merely
  broader than the policies allow through.
- **Cloud and local are both on the fully revoked default.** Additive grants
  then behave identically everywhere — the convergent form costs nothing and
  still protects you against the next project, and against a restore or
  migration that brings the old default back.
- **`service_role`** is deliberately left out of the REVOKE above: it bypasses
  RLS by design and the lockdown assertions do not constrain it. That leaves its
  grants to the default in force, so they differ between projects. To make them
  identical too, name it in the REVOKE and grant back what server code needs.

## Related

- [[lsn_supabase_data_api_grant_switch_checklist]] — the per-project checklist for
  the switch itself.
- [[lsn_supabase_local_reset_grant_poor_vs_cloud]] — the same divergence seen
  from the other side: grant-poor local breaks INVOKER reads while the
  permissive cloud keeps serving. Read both directions together.
- [[lsn_supabase_revoke_from_public_insufficient_default_privileges]] — the
  FUNCTION-level sibling: default privileges silently re-grant EXECUTE to
  anon/authenticated, and `REVOKE FROM PUBLIC` alone does not remove direct
  grants.
- [[lsn_postgres_view_security_invoker_default]] — why table grants and RLS
  interact the way they do for INVOKER relations.

```js
search_lessons({ query: "supabase table default privileges lockdown revoke grant convergent acl", platforms: ["supabase"] })
```

Sources: https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically
and https://supabase.com/docs/guides/api/securing-your-api (both read 2026-12-27).
