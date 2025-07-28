# Cedarling PostgreSQL Extension

A robust PostgreSQL extension written in Rust that leverages Cedarling to provide fine-grained row-level access control. This extension enables secure row filtering based on authorization tokens, ensuring sensitive data (e.g., `classification = 'top_secret'`) is only accessible to authorized users.

## Overview

The Cedarling PostgreSQL Extension integrates Cedarling's policy-based authorization with PostgreSQL's row-level security (RLS) to control data access dynamically. It evaluates SQL queries against provided tokens, allowing or denying row access based on Cedarling's authorization decisions.

**Authorization Flow:**

```
SQL Query → Cedarling Extension Function → Cedarling Policy Engine → Allow/Deny Row
```

## Features

- **Dynamic Row Filtering**: Restrict row access based on token-based authorization.
- **Row-Level Security (RLS) Integration**: Seamlessly integrate with PostgreSQL RLS policies.
- **Session-Based Token Management**: Store and manage tokens within PostgreSQL sessions.
- **Flexible Resource Mapping**: Convert PostgreSQL column data into Cedarling-compatible resource attributes.
- **High Performance**: Optimized with Cedarling instance caching and minimal per-row overhead.
- **Robust Error Handling**: Gracefully handle malformed tokens and authorization failures.

## Installation

1. **Install Dependencies**:

   - Ensure Rust and pgx are installed.
   - Install PostgreSQL with development libraries.

2. **Create the Extension**:

   ```bash
   cargo pgx new cedarling_pg
   cd cedarling_pg
   ```

3. **Add Cedarling Dependency**: Update `Cargo.toml`:

   ```toml
   [dependencies]
   cedarling 
   ```

4. **Build and Install**:

   ```bash
   cargo pgx install
   ```

5. **Enable in PostgreSQL**:

   ```sql
   CREATE EXTENSION cedarling_pg;
   ```

## Usage

### 1. Basic Row Filtering

Filter rows based on a specific column (e.g., `classification`) and token bundle:

```sql
SELECT * FROM documents 
WHERE cedarling_authorized(classification, '{"access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}');
```

### 2. Row-Level Security (RLS)

Enable RLS and apply a Cedarling policy to a table:

```sql
-- Enable RLS on the table
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Create a policy using the Cedarling extension
CREATE POLICY cedarling_policy ON documents
    USING (cedarling_authorized(classification, current_setting('cedarling.tokens')));
```

### 3. Session-Based Token Management

Set tokens for the session and query with automatic filtering:

```sql
-- Set tokens for the session
SET cedarling.tokens = '{"access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "id_token": "..."}';

-- Query with RLS enforcement
SELECT * FROM documents;
```

## Technical Details

### Function Signature

The core authorization function in Rust:

```rust
fn cedarling_authorized(resource_value: &str, token_bundle: &str) -> bool
```

- **Input**:
  - `resource_value`: The column value (e.g., `classification = 'top_secret'`) to evaluate.
  - `token_bundle`: A JSON string containing tokens (e.g., `access_token`, `id_token`).
- **Output**: `true` (allow row) or `false` (deny row).

### Token Bundle Format

Tokens are passed as a JSON object:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "id_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "userinfo_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Resource Mapping

PostgreSQL column values are mapped to Cedarling resource attributes:

- Example: `classification = 'top_secret'` becomes:

  ```json
  {"type": "Document", "classification": "top_secret"}
  ```

### Configuration

- **Cedarling Setup**:
  - Load configuration from environment variables (e.g., `CEDARLING_POLICY`).
  - Initialize the Cedarling instance during extension startup.
- **PostgreSQL Setup**:
  - Configure session variables for token storage:

    ```sql
    SET cedarling.tokens = '{"access_token": "..."}';
    ```
  - Enable RLS and define policies as needed.

## Performance Optimization

- **Cedarling Instance Caching**: Reuse the Cedarling instance across function calls.
- **Authorization Result Caching**: Cache results for repeated queries to reduce overhead.
- **Minimal Overhead**: Optimized for per-row authorization efficiency.

## Error Handling

- **Cedarling Failures**: Return `false` (deny) if authorization fails.
- **Malformed Tokens**: Gracefully handle invalid token bundles and log errors.
- **Debugging**: Detailed error logging for troubleshooting.

## Development Steps

1. Set up the extension project using `cargo pgx new`.
2. Implement the `cedarling_authorized` function in Rust.
3. Test basic row filtering with sample data.
4. Integrate with PostgreSQL RLS policies.
5. Document usage patterns and edge cases.
