---
tags:
  - Cedar
  - Cedarling
  - PostgreSQL
  - Row Level Security
  - Deprecated
---

# Cedarling PostgreSQL Extension (cedarling_pg)

> **Status: Deprecated, still usable.** `cedarling_pg` is frozen at Cedarling **2.3.0**. It is no longer developed further and will be removed from the Jans repository, but the 2.3.0 build remains available for teams that still need it. This page is the reference for that build.

## What it is

`cedarling_pg` is a PostgreSQL extension that embeds a Cedarling Policy Decision Point inside the database backend. A Cedar authorization check becomes a SQL function call, so policy enforcement can be expressed inside Row-Level Security policies or plain `WHERE` clauses without sending rows to an application tier.

The extension is built with [pgrx](https://github.com/pgcentralfoundation/pgrx) `0.18.0` and depends on the in-tree `cedarling` crate for JWT verification, JWKS rotation, status-list checks, and trusted-issuer health.

## Compatibility

| Component | Version |
| --- | --- |
| Cedarling | 2.3.0 (frozen) |
| PostgreSQL | 13, 14, 15, 16, 17, 18 |
| pgrx | 0.18.0 |
| Platform | linux x86_64 (prebuilt tarballs) |

Prebuilt tarballs are published per PostgreSQL major because a `cedarling_pg.so` compiled against one major cannot load into another.

### Feature parity with Cedarling core

The last feature added to cedarling_pg is **batch authorization**. Upstream changes to Cedarling merged after that point are not surfaced in the extension:

| Upstream change | Reflected in cedarling_pg? |
| --- | --- |
| Batch authorize APIs (unsigned and multi-issuer) | Yes |
| Policy testing framework with validation | Yes |
| Auto cleanup via `Drop` (internal to core) | Yes (inherited transparently) |
| **Custom token processor** (custom issuers, custom claim mapping) | **No** |
| JavaScript SDK | Not applicable (binding-specific) |

If your deployment needs the custom token processor or any feature added after Cedarling 2.3.0, stay on 2.3.0 for the extension and integrate the newer Cedarling directly from your application tier.

## Feature summary

- **Row-level authorization**: `cedarling_authorized_row`, `cedarling_authorized_row_jwt`, and JSONB / unsigned variants for use inside RLS policies.
- **Predicate pushdown**: `cedarling_where` lowers matching Cedar policies into a SQL `WHERE` fragment (optimization hint only, always paired with a per-row check).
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

Full GUC list: see the [pinned operator docs](https://github.com/JanssenProject/jans/blob/v2.3.0/docs/cedarling/integrations/postgres.md#configuration-gucs).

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

- JWTs are never written to logs, traces, status, or error messages. A dedicated unit test guards the invariant.
- Every error path in `enforcement` mode returns `false`. `shadow` mode always returns `true` and records a trace.
- `fail_mode = open` is a deliberate escape hatch and is superuser-gated. `cedarling.audit_fail_open` (default `on`) emits a `WARNING` audit line whenever an error is converted into an allow, regardless of `cedarling.log_level`.
- JWT signature validation lives in Cedarling itself; the extension does not implement its own JWT parser.
- Authorization functions are `VOLATILE` and `PARALLEL UNSAFE` because they mutate per-backend counters and traces.

## Deprecation

`cedarling_pg` is being removed from the Jans monorepo. The last Cedarling release it targets is **2.3.0**, and no further versions, packages, or CI artifacts will be published.

If you are running `cedarling_pg` in production:

- Pin Cedarling to 2.3.0 for as long as you keep the extension loaded.
- Plan a migration to an application-tier Cedarling integration (see the main [Cedarling docs](https://docs.jans.io/head/cedarling/)) before you need any feature added upstream after 2.3.0 (for example, the custom token processor).
- The 2.3.0 release tarballs remain downloadable from GitHub (see below).

## Downloads (v2.3.0)

Prebuilt tarballs for linux x86_64, one per PostgreSQL major. Each `.tar.gz` has a matching `.tar.gz.bundle` (cosign signature) alongside it, and the SLSA provenance file covers all six tarballs.

| PostgreSQL | Tarball | Cosign bundle |
| --- | --- | --- |
| 13 | [`cedarling_pg-2.3.0-pg13-linux-x86_64.tar.gz`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg13-linux-x86_64.tar.gz) | [`.bundle`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg13-linux-x86_64.tar.gz.bundle) |
| 14 | [`cedarling_pg-2.3.0-pg14-linux-x86_64.tar.gz`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg14-linux-x86_64.tar.gz) | [`.bundle`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg14-linux-x86_64.tar.gz.bundle) |
| 15 | [`cedarling_pg-2.3.0-pg15-linux-x86_64.tar.gz`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg15-linux-x86_64.tar.gz) | [`.bundle`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg15-linux-x86_64.tar.gz.bundle) |
| 16 | [`cedarling_pg-2.3.0-pg16-linux-x86_64.tar.gz`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg16-linux-x86_64.tar.gz) | [`.bundle`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg16-linux-x86_64.tar.gz.bundle) |
| 17 | [`cedarling_pg-2.3.0-pg17-linux-x86_64.tar.gz`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg17-linux-x86_64.tar.gz) | [`.bundle`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg17-linux-x86_64.tar.gz.bundle) |
| 18 | [`cedarling_pg-2.3.0-pg18-linux-x86_64.tar.gz`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg18-linux-x86_64.tar.gz) | [`.bundle`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling_pg-2.3.0-pg18-linux-x86_64.tar.gz.bundle) |

SLSA provenance for all six tarballs: [`cedarling-pg.intoto.jsonl`](https://github.com/JanssenProject/jans/releases/download/v2.3.0/cedarling-pg.intoto.jsonl).

Full release page: [github.com/JanssenProject/jans/releases/tag/v2.3.0](https://github.com/JanssenProject/jans/releases/tag/v2.3.0).

Install with the `install.sh` helper (linked below under Historical links) or by hand:

```bash
TAG=v2.3.0
PG=16
ARCHIVE="cedarling_pg-2.3.0-pg${PG}-linux-x86_64.tar.gz"

curl -fSLO "https://github.com/JanssenProject/jans/releases/download/${TAG}/${ARCHIVE}"
curl -fSLO "https://github.com/JanssenProject/jans/releases/download/${TAG}/${ARCHIVE}.bundle"

cosign verify-blob \
  --bundle "${ARCHIVE}.bundle" \
  --certificate-identity-regexp "https://github.com/JanssenProject/jans/.github/workflows/build-packages\\.yml@refs/tags/.*" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  "${ARCHIVE}"
```

## Historical links (pinned pre-removal)

All links below point at the [`v2.3.0`](https://github.com/JanssenProject/jans/releases/tag/v2.3.0) release tag (commit `f7c6e34`), the last Cedarling release in which `cedarling_pg` shipped. Tags are immutable, so these references keep resolving after the crate is removed from `main`.

- Crate source: [`jans-cedarling/cedarling_pg`](https://github.com/JanssenProject/jans/tree/v2.3.0/jans-cedarling/cedarling_pg)
- Codegen helper: [`jans-cedarling/cedarling_pg_codegen`](https://github.com/JanssenProject/jans/tree/v2.3.0/jans-cedarling/cedarling_pg_codegen)
- Operator docs: [`docs/cedarling/integrations/postgres.md`](https://github.com/JanssenProject/jans/blob/v2.3.0/docs/cedarling/integrations/postgres.md)
- Extension SQL: [`sql/cedarling_pg--0.1.0.sql`](https://github.com/JanssenProject/jans/blob/v2.3.0/jans-cedarling/cedarling_pg/sql/cedarling_pg--0.1.0.sql)
- Control file: [`cedarling_pg.control`](https://github.com/JanssenProject/jans/blob/v2.3.0/jans-cedarling/cedarling_pg/cedarling_pg.control)
- Install script: [`scripts/install.sh`](https://github.com/JanssenProject/jans/blob/v2.3.0/jans-cedarling/cedarling_pg/scripts/install.sh)
- CI test job: [`postgres_extension_tests`](https://github.com/JanssenProject/jans/blob/v2.3.0/.github/workflows/test-cedarling.yml#L419)
- CI packaging job: [`build_cedarling_pg`](https://github.com/JanssenProject/jans/blob/v2.3.0/.github/workflows/build-packages.yml#L2055)
