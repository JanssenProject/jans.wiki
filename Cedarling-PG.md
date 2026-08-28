---
tags:
  - Cedar
  - Cedarling
  - PostgreSQL
  - Row Level Security
  - Deprecated
---

# Cedarling PostgreSQL Extension (cedarling_pg)

> **Status: Deprecated.** `cedarling_pg` is compatible with Cedarling **2.3.2**. It is not maintained for later Cedarling releases and will be removed from the Jans repository. This page is kept as a historical reference for operators still running the extension against Cedarling 2.3.2.

## What it was

`cedarling_pg` is a PostgreSQL extension that embedds a Cedarling Policy Decision Point inside the database backend. A Cedar authorization check can be executed as a SQL function call, so policy enforcement can be expressed inside Row-Level Security policies or plain `WHERE` clauses without sending rows to an application tier.

The extension was built with [pgrx](https://github.com/pgcentralfoundation/pgrx) `0.18.0` and depended on the in-tree `cedarling` crate for JWT verification, JWKS rotation, status-list checks, and trusted-issuer health.

## Compatibility

| Component | Version |
| --- | --- |
| Cedarling | 2.3.2 (last supported) |
| PostgreSQL | 13, 14, 15, 16, 17, 18 |
| pgrx | 0.18.0 |
| Platform | linux x86_64 (prebuilt tarballs) |

Prebuilt tarballs were published per PostgreSQL major because a `cedarling_pg.so` compiled against one major cannot load into another.

## Feature summary

- **Row-level authorization**: `cedarling_authorized_row`, `cedarling_authorized_row_jwt`, and JSONB / unsigned variants for use inside RLS policies.
- **Predicate pushdown**: `cedarling_where` lowered matching Cedar policies into a SQL `WHERE` fragment (optimization hint only, always paired with a per-row check).
- **Batch authorization**: `cedarling_authorize_unsigned_batch` and `cedarling_authorize_multi_issuer_batch` with a stable row contract on success and failure.
- **Session tokens**: `cedarling_set_tokens`, `cedarling_clear_tokens`, `cedarling_current_tokens` for transaction-scoped JWT bundles.
- **Policy lifecycle**: named policy versions in `cedarling.policy_versions`, per-backend swaps via `cedarling_use_policy`, and `cedarling_diff_policies` for review.
- **Masking**: rule catalog in `cedarling.mask_rules` plus `cedarling_mask_row` for column-level redaction.
- **Observability**: per-backend trace ring, `cedarling_status`, `cedarling_last_trace`, `cedarling_recent_traces`, `cedarling_explain`.
- **Schema validation**: `cedarling_validate_schema` against a real `cedar_policy::Schema` with `pg_attribute` type checks.

## Architecture (high level)

```mermaid
flowchart LR
  Client[psql / ORM] --> RLS[Postgres RLS]
  RLS --> Pgrx[cedarling_pg]
  Pgrx --> Row[resource row]
  Pgrx --> Cache[decision cache]
  Pgrx --> Bridge[authz bridge]
  Bridge --> CL[cedarling::blocking::Cedarling]
  CL --> JWT[JWT + JWKS + status]
  CL --> Cedar[cedar_policy engine]
  Pgrx --> Where[where-clause lowering]
  Pgrx --> Obs[observability]
```

Flow: an RLS policy calls a `cedarling_*` function, the extension materializes the row as a Cedar entity, attaches the transaction-local token bundle (`cedarling.tokens`), and asks the embedded Cedarling engine for a decision. The decision is returned to RLS; a trace is written to the per-backend ring buffer.

## Key configuration (GUCs)

| GUC | Type | Default | Purpose |
| --- | --- | --- | --- |
| `cedarling.bootstrap_config` | text (superuser) | none | Path to the Cedarling bootstrap YAML. Required. |
| `cedarling.mode` | enum (superuser) | `enforcement` | `enforcement`, `instrumentation`, or `shadow`. |
| `cedarling.strategy` | enum (superuser) | `filter` | `filter` (drop rows) or `mask` (keep row, redact columns). |
| `cedarling.fail_mode` | enum (superuser) | `closed` | `closed` denies on engine errors; `open` allows (break-glass). |
| `cedarling.tokens` | text | none | Transaction- or session-scoped JWT bundle. |
| `cedarling.cache_ttl` | int | `300` | Decision cache TTL in seconds. |
| `cedarling.cache_size` | int | `8192` | Max cached decisions per backend (`0` disables). |
| `cedarling.policy_version` | text (superuser) | none | Pinned policy version; part of the cache key. |
| `cedarling.where_partial_fallback` | enum (superuser) | `deny` | Fallback fragment when a matched policy cannot be lowered. |
| `cedarling.mask_hash_salt` | text (superuser) | none | Salt for `MaskType::Hash`. |

Full list: see the operator docs shipped with the 2.3.2 release.

## Minimal example

```sql
CREATE EXTENSION cedarling_pg;

ALTER SYSTEM SET cedarling.bootstrap_config = '/etc/cedarling/bootstrap.yaml';
SELECT pg_reload_conf();

CREATE TABLE students (
    id        int PRIMARY KEY,
    name      text NOT NULL,
    grad_year int  NOT NULL
);

ALTER TABLE students ENABLE ROW LEVEL SECURITY;
ALTER TABLE students FORCE ROW LEVEL SECURITY;

CREATE POLICY students_rls ON students
    FOR SELECT
    USING (cedarling_authorized_row_jwt(students, 'Read'));

SELECT cedarling_set_tokens('[
  {"mapping":"Acme::Access_Token","payload":"<jwt>"},
  {"mapping":"Acme::Id_Token","payload":"<jwt>"}
]'::jsonb);

SELECT * FROM students;
```

## Security posture

- JWTs were never written to logs, traces, status, or error messages. A dedicated unit test guarded the invariant.
- Every error path in `enforcement` mode returned `false`. `shadow` mode always returned `true` and recorded a trace.
- `fail_mode = open` was a deliberate escape hatch and was superuser-gated. `cedarling.audit_fail_open` (default `on`) emitted a `WARNING` audit line whenever an error was converted into an allow, regardless of `cedarling.log_level`.
- JWT signature validation lived in Cedarling itself; the extension did not implement its own JWT parser.
- Authorization functions were `VOLATILE` and `PARALLEL UNSAFE` because they mutated per-backend counters and traces.

## Deprecation

`cedarling_pg` is being removed from the Jans monorepo. The last Cedarling release it is known to work against is **2.3.2**. No further versions, packages, or CI artifacts will be published after removal.

If you are running `cedarling_pg` in production:

- Pin Cedarling to 2.3.2 for as long as you keep the extension loaded.
- Plan a migration to an application-tier Cedarling integration (see the main [Cedarling docs](https://docs.jans.io/head/cedarling/)) before upgrading Cedarling past 2.3.2.
- The 2.3.2 release tarballs remain downloadable from the Janssen GitHub releases page for the tag they were attached to.

## Historical links (pre-removal)

- Crate root (until removed): `jans-cedarling/cedarling_pg`
- Operator docs (until removed): `docs/cedarling/integrations/postgres.md`
- CI job (until removed): `postgres_extension_tests` in `.github/workflows/test-cedarling.yml`
- Packaging job (until removed): `build_cedarling_pg` in `.github/workflows/build-packages.yml`
