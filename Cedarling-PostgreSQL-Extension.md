# Cedarling PostgreSQL Extension

A PostgreSQL extension that provides fine-grained row-level access control using Cedarling policy engine and JWT tokens.

## Overview

The extension integrates Cedarling authorization with PostgreSQL's Row-Level Security (RLS) to automatically filter database rows based on JWT token claims and Cedar policies.

**Flow**: SQL Query → RLS Policy → Cedarling Extension → Cedar Policy Engine → Allow/Deny Row

## Installation

```bash
# Install dependencies (Rust, pgrx, PostgreSQL dev libraries)
cargo pgrx new cedarling_pg
cd cedarling_pg

# Add dependency to Cargo.toml
[dependencies]
cedarling = { path = "../path/to/cedarling" }

# Build and install
cargo pgrx install

# Enable in PostgreSQL
CREATE EXTENSION cedarling_pg;
```

## Usage

### Production Setup (Recommended)

Use Row-Level Security for automatic enforcement:

```sql
-- 1. Enable RLS on table
ALTER TABLE students ENABLE ROW LEVEL SECURITY;

-- 2. Create policy using Cedarling
CREATE POLICY student_access ON students
    USING (cedarling_authorized(
        json_build_object('type', 'Student', 'grad_year', grad_year)::text,
        current_setting('cedarling.tokens')
    ));

-- 3. Set tokens per transaction
BEGIN;
SET LOCAL cedarling.tokens = '{"access_token": "...", "id_token": "..."}';
SELECT * FROM students;  -- Automatically filtered
COMMIT;
```

### Development/Testing

**Not secure for production** - requires manual WHERE clauses:

```sql
SELECT * FROM students
WHERE cedarling_authorized(
    json_build_object('type', 'Student', 'grad_year', grad_year)::text,
    '{"access_token": "..."}'
);
```

## Example

### Sample Data

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    grad_year INTEGER
);

INSERT INTO students (name, grad_year) VALUES
('Jim', 2022),
('Joe', 2023),
('Jude', 2026);
```

### Cedar Schema

```json
{
  "Student": {
    "type": "Record",
    "attributes": {
      "grad_year": { "type": "Long" }
    }
  }
}
```

### Cedar Policy

```cedar
@id("allow_student_access")
permit(
    principal in Jans::Role::"AdmissionsCounselor",
    action == Jans::Action::"Read",
    resource is Jans::Student
) when {
    resource.grad_year < 2026
};
```

### Token Claims

```json
{
  "sub": "user123",
  "role": "AdmissionsCounselor",
  "exp": 1640995200
}
```

### Result

Users without `AdmissionsCounselor` role only see:

```json
[
  { "name": "Jim", "grad_year": 2022 },
  { "name": "Joe", "grad_year": 2023 }
]
```

## Configuration

```sql
-- Required: Set tokens per transaction
SET LOCAL cedarling.tokens = '{"access_token": "...", "id_token": "..."}';

-- Optional: Configure behavior
SET cedarling.mode = 'enforcement';      -- 'enforcement' or 'instrumentation'
SET cedarling.strategy = 'filter';       -- 'filter' or 'mask'
SET cedarling.log_level = 'info';
```

## Security Best Practices

- **Use RLS**: Automatic enforcement regardless of developer queries
- **Transaction Scope**: Use `SET LOCAL` to limit token lifetime
- **Connection Pooling**: Reset tokens after each request
- **Fail-Safe**: Extension denies access by default on errors

## Function Reference

```rust
fn cedarling_authorized(resource_data: &str, token_bundle: &str) -> bool
```

- `resource_data`: JSON string representing the database row
- `token_bundle`: JSON string with JWT tokens
- Returns: `true` (allow) or `false` (deny)

## Performance

- Cedarling instance cached across function calls
- Authorization results cached for repeated queries
- Minimal per-row overhead
