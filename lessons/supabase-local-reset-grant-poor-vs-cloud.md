---
id: lsn_supabase_local_reset_grant_poor_vs_cloud
title: "Fix a SECURITY INVOKER function that fails locally but serves production — local Supabase is grant-poor"
type: debugging_lesson
tier: community
summary: "A SECURITY INVOKER function fails locally with `permission denied for table X` while the same code serves users in the cloud. The table grants came from permissive project DEFAULT PRIVILEGES, never from a migration; newer local stacks revoke those defaults. Rewriting to SECURITY DEFINER trades RLS for a hand-written predicate; grant explicitly instead. Since 2026-10-30 the cloud drops the default for new tables too, so those fail in both places until a migration grants."
context:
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
    - security-invoker
    - rls
    - local-cloud-drift
    - migrations
last_validated_at: "2026-12-27"
version: 2
changed_at: "2027-01-01"
---

## Symptom

A read path that works for real users fails the moment you exercise it against a
freshly reset local stack:

```
ERROR:  permission denied for table indexed_repo
HINT:   Grant the required privileges to the current role with:
        GRANT SELECT ON public.indexed_repo TO authenticated;
CONTEXT: SQL function "get_nav_capabilities" statement 1
```

The shape is specific: a `SECURITY INVOKER` function (or a direct table read)
that runs under `SET LOCAL ROLE authenticated`, against tables that carry RLS
policies and that the deployed app demonstrably reads every day.

The asymmetry is the tell. A permission bug normally fails everywhere. This one
fails **only** where you just built the database from scratch.

**First check when the table was created.** The gap described here belongs to
tables the cloud stamped under the old default. A table created after the
project switched to the new one (see below) is missing the grant in production
too, and then this is an outage, not a local artifact.

## The two wrong turns

**"Rewrite it as SECURITY DEFINER."** It makes the error disappear, which is
why it is tempting, and it is the expensive mistake: DEFINER bypasses RLS, so
the row filter becomes whatever predicate you write by hand. You have replaced
a database-enforced boundary with an application-shaped one — to satisfy an
environment that no user ever touches. Worse, for any table whose visibility is
non-trivial (team scoping, sharing, org hierarchies) you now have to *reimplement*
that policy in the function body, and the two will drift.

**"Grant the schema and move on."** `GRANT SELECT ON ALL TABLES IN SCHEMA public
TO authenticated` clears the error and silently reverts every deliberate `REVOKE`
a hardening migration ever made. A blanket grant is not a smaller version of a
targeted grant; it is a different change.

## Cause: the grants were never in your migrations

Supabase projects used to ship default privileges along the lines of

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT ALL ON TABLES TO anon, authenticated, service_role;
```

so for years every new table in `public` arrived with `SELECT` for
`authenticated` already attached. Nobody wrote a `GRANT` because nobody had to.
RLS did the row filtering and the setup worked.

Newer local stacks harden that default (the Supabase CLI revokes it on start and
reset): tables created by the migration role no longer hand `SELECT` to
`anon`/`authenticated`. An **existing** cloud project kept its original,
permissive project defaults — those are per-project state, not per-CLI-version —
and its tables keep the grants they were stamped with.

The result is a divergence with a direction that surprises people:

| | cloud table stamped by the old default | same table after a fresh local reset |
|---|---|---|
| `authenticated` SELECT | present | **absent** |
| RLS policies | present | present |
| INVOKER function reading those tables | works | `permission denied` |

RLS policies without a table grant are dead letters — they exist, they look
correct in every review, and they gate nothing because the caller never gets far
enough to be filtered.

This is the mirror image of the better-known drift where a migration passes
locally and fails on first cloud push. Here the *cloud* is the permissive side,
so production keeps working and only reproducibility is broken. That direction
is easier to ignore for far longer.

### Since 2026-10-30: the gap closes for new tables only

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

What that does to this symptom:

| table created in the cloud | cloud | fresh local reset | what you are looking at |
|---|---|---|---|
| under the old default | works | `permission denied` | the reproducibility gap this entry describes |
| under the new default, no `GRANT` in the migration | `permission denied` | `permission denied` | a missing grant, in production too |
| either, with an explicit `GRANT` | works | works | the target state |

The creation time that counts is when the migration ran in the cloud, not the
timestamp in its file name. Dropping and re-creating an old table moves it from
the first row to the second: the inherited grants go with the old table. The
new default also covers `service_role`, so backend code that uses the service
key needs its own `GRANT` on new tables.

A local stack can be on either side. Supabase CLI v2.106.0 and later revoke the
defaults on start and reset, while the bare `supabase/postgres` 17.6 image still
carries the permissive ones (checked 2026-12-27). Run the query above locally
as well.

### The diagnostic that actually decides it

Do not reason from application behaviour. "The dashboard reads this table, so
the grant must exist" is circular: it establishes that *something* reads it, not
that `authenticated` holds a privilege. Ask the catalog instead.

```sql
SELECT c.relname,
       coalesce(string_agg(DISTINCT g.privilege_type, ',' ORDER BY g.privilege_type), '—')
         AS authenticated_privs
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
LEFT JOIN information_schema.role_table_grants g
       ON g.table_name = c.relname
      AND g.table_schema = 'public'
      AND g.grantee = 'authenticated'
WHERE n.nspname = 'public'
  AND c.relname IN ('table_a','table_b','table_c')
GROUP BY c.relname
ORDER BY c.relname;
```

Output like `table_a | REFERENCES,TRIGGER,TRUNCATE` — privileges nobody grants on
purpose, with `SELECT` conspicuously absent — is the fingerprint of the hardened
default. (On its own `TRUNCATE` is not harmless: RLS does not apply to it, so
revoke it along the way.) A table that *does* carry `SELECT` usually got it from
an explicit migration, and finding one such table among many is a strong hint
that somebody already hit this and fixed a subset.

Run the same query against the cloud before concluding anything about
production. If cloud shows `SELECT` and local does not, you have this problem
and **not** a production incident. If both lack it, production is affected.

## Fix: explicit grants, scoped, and gated on RLS

Grant exactly the tables the code path needs. On cloud tables stamped by the old
default these statements are idempotent no-ops; locally, and on every table
created under the new default, they are what makes the migration self-sufficient.

```sql
GRANT SELECT ON public.table_a TO authenticated;
GRANT SELECT ON public.table_b TO authenticated;

DO $do$
DECLARE t text;
BEGIN
  FOREACH t IN ARRAY ARRAY['table_a', 'table_b'] LOOP
    IF NOT has_table_privilege('authenticated', 'public.' || t, 'SELECT') THEN
      RAISE EXCEPTION '%: authenticated SELECT missing', t;
    END IF;
    -- Without RLS the grant is an open door, not a repair.
    IF NOT (SELECT relrowsecurity FROM pg_class
             WHERE oid = ('public.' || t)::regclass) THEN
      RAISE EXCEPTION '%: RLS is off — refusing to grant', t;
    END IF;
    -- With RLS on but no SELECT policy, readers get zero rows and no error.
    IF NOT EXISTS (
      SELECT 1 FROM pg_policy
       WHERE polrelid = ('public.' || t)::regclass
         AND polcmd IN ('r', '*')
    ) THEN
      RAISE EXCEPTION '%: no SELECT policy — refusing to grant', t;
    END IF;
  END LOOP;
END
$do$;
```

The RLS check is the load-bearing one. A grant on an RLS-protected table restores
the intended design; the identical grant on a table with RLS disabled publishes
every row, whatever policies exist on it. The policy check catches the quieter
failure: with RLS on and policies only for `INSERT`/`UPDATE`, the grant removes the
error and the function returns nothing.

Keep `SECURITY INVOKER`. It is the whole point: RLS stays the row filter, and
your function's own `WHERE user_id = (SELECT auth.uid())` is a second,
independent barrier rather than the only one.

### Verification

Exercise the function the way the app does — as `authenticated`, with a JWT
claim. Called as the migration superuser, `auth.uid()` is NULL and a green run
proves nothing:

```sql
BEGIN;
SET LOCAL ROLE authenticated;
SET LOCAL request.jwt.claims = '{"sub":"<user-uuid>","role":"authenticated"}';
SELECT public.your_function();
ROLLBACK;
```

Two traps worth naming:

- **A skipped gate is not a passed gate.** Test harnesses that need a local
  database commonly *bail open* when it is unreachable, so the run is reported as
  skipped and the pipeline stays green. That is the correct design — a stale
  schema would be worse than no run — but it means the check you were counting on
  may never have executed. Read the skip lines, not just the exit code.
- **Discovery is not coverage.** A gate that auto-discovers `test-*.sql` will
  happily report green for a function nobody wrote a test for. Auto-discovery
  removes the risk of a test being forgotten by the *runner*, never the risk of a
  test not existing.

## When this does NOT apply

- **Both environments deny.** Then the grant is genuinely missing everywhere. For
  a table created after the project's switch that is the expected result of a
  migration without a `GRANT`; the fix above still applies, the local/cloud story
  does not.
- **Your project deliberately routes all reads through `SECURITY DEFINER` RPCs**
  and revoked table access on purpose. Granting `SELECT` would undo that posture;
  a DEFINER function with an explicit `auth.uid()` filter is then the right shape,
  and the local failure was telling you the truth.
- **A cloud project created since 2026-05-30.** New projects start on the hardened
  defaults, so cloud and local agree from the first table.
- **The table has no RLS.** Do not grant. Reach for a DEFINER function or add the
  policy first — the assertion above exists to stop exactly this.

## Related

```js
search_lessons({ query: "supabase local reset permission denied authenticated grants differ from cloud", platforms: ["supabase"] })
get_lesson({ id: "lsn_supabase_local_reset_grant_poor_vs_cloud" })
```

- [[lsn_supabase_data_api_grant_switch_checklist]] — the per-project checklist for
  the switch.
- [[lsn_supabase_table_default_privileges_convergent_acl]] — writing a table's ACL so
  that it ends the same on every default.
- [[lsn_pgcrypto_extensions_schema_prefix]] — the same local-vs-cloud mental model
  running the other way (green locally, fails on first cloud push). Reading both
  together stops you from assuming drift always points one direction.
- [[lsn_postgres_view_security_invoker_default]] — argues, correctly, that you must
  check the app role's base-table grants before choosing `security_invoker`. It
  assumes the deployed environment is the strict one; this entry is the case where
  the deployed environment is the permissive one.
- [[lsn_supabase_revoke_from_public_insufficient_default_privileges]] — the same
  default-privileges machinery at the FUNCTION level, where it grants too much
  instead of too little.
- [[lsn_postgres_security_definer_auth_uid_null]] — read before accepting DEFINER
  as the fix.
- [[lsn_local_vs_cloud_db_environment_check]] — the hygiene layer: know which
  database you are talking to before drawing any conclusion from an error.

Sources: https://supabase.com/changelog/45329-breaking-change-tables-not-exposed-to-data-and-graphql-api-automatically
and https://github.com/supabase/cli/releases/tag/v2.106.0 (local defaults).
