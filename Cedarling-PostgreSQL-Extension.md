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
- **Flexible Resource Mapping**: Convert PostgreSQL column data into Cedarling-compatible resource attributes.
- **High Performance**: Optimized with Cedarling instance caching and minimal per-row overhead.
- **Robust Error Handling**: Gracefully handle malformed tokens and authorization failures.
- **Connection Pooling Safe**: Designed to work safely with connection pooling environments.
- **Dual Operation Modes**: Support both enforcement and instrumentation modes.
- **Data Masking**: Option to mask sensitive data instead of filtering rows.

## Installation

1. **Install Dependencies**:

   - Ensure Rust and pgrx are installed.
   - Install PostgreSQL with development libraries.

2. **Create the Extension**:

   ```bash
   cargo pgrx new cedarling_pg
   cd cedarling_pg
   ```

3. **Add Cedarling Dependency**: Update `Cargo.toml`:

   ```toml
   [dependencies]
   cedarling = { path = "../path/to/cedarling" }
   ```

4. **Build and Install**:

   ```bash
   cargo pgrx install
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

### 4. Operation Modes

The extension supports two operation modes that can be configured globally or per-session:

#### Enforcement Mode (Default)

Filters or masks data based on authorization decisions:

```sql
-- Set enforcement mode
SET cedarling.mode = 'enforcement';

-- Rows are filtered or masked based on authorization
SELECT * FROM documents;
```

#### Instrumentation Mode

Logs authorization decisions without enforcing them:

```sql
-- Set instrumentation mode
SET cedarling.mode = 'instrumentation';

-- All rows are returned, but decisions are logged
SELECT * FROM documents;
```

### 5. Data Handling Strategies

#### Row Filtering (Default)

Completely removes unauthorized rows from results:

```sql
-- Filter mode (default)
SET cedarling.strategy = 'filter';

-- Only authorized rows are returned
SELECT * FROM documents;
```

#### Data Masking

Returns all rows but masks sensitive data for unauthorized access:

```sql
-- Mask mode
SET cedarling.strategy = 'mask';

-- All rows returned, but sensitive columns are masked
SELECT * FROM documents;
-- Result: id=1, title="Public Doc", classification="public"
-- Result: id=2, title="[MASKED]", classification="[MASKED]"
```

## Security Considerations

### Token Security

- **Per-Query Tokens**: Pass tokens as query parameters to avoid connection pooling issues
- **Transaction Scope**: Use `SET LOCAL` for transaction-level token storage
- **No Session Persistence**: Avoid storing tokens in session variables that persist across requests
- **Connection Pooling**: Reset tokens after each connection checkout in pooled environments

### Authorization Security

- **Default Deny**: Fail-safe authorization approach
- **Token Validation**: Verify token integrity and expiration
- **Resource Isolation**: Prevent unauthorized resource access
- **Policy Enforcement**: Ensure consistent policy application

## Usage Patterns

### For Connection Pooling Environments

```sql
-- Use query parameters to pass tokens per request
SELECT * FROM documents
WHERE cedarling_authorized(classification, $1);  -- Bind token as parameter
```

### For Transaction-Based Security

```sql
-- Set token for current transaction only
BEGIN;
SET LOCAL cedarling.tokens = '{"access_token": "..."}';
SELECT * FROM documents;
COMMIT;  -- Token automatically cleared
```

### For Stateless APIs

```sql
-- Always pass tokens explicitly in each query
SELECT * FROM documents
WHERE cedarling_authorized(classification, '{"access_token": "..."}');
```

## Technical Details

### Function Signatures

The extension provides multiple functions for different use cases:

#### Basic Authorization Function

```rust
fn cedarling_authorized(resource_value: &str, token_bundle: &str) -> bool
```

- **Input**:
  - `resource_value`: The column value (e.g., `classification = 'top_secret'`) to evaluate.
  - `token_bundle`: A JSON string containing tokens (e.g., `access_token`, `id_token`).
- **Output**: `true` (allow row) or `false` (deny row).

#### Advanced Authorization Function

```rust
fn cedarling_authorize_advanced(
    resource_value: &str,
    token_bundle: &str,
    mode: &str,
    strategy: &str
) -> jsonb
```

- **Input**:
  - `resource_value`: The column value to evaluate.
  - `token_bundle`: JSON string containing tokens.
  - `mode`: Operation mode ('enforcement' or 'instrumentation').
  - `strategy`: Data handling strategy ('filter' or 'mask').
- **Output**: JSON object with authorization decision and metadata.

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
  { "type": "Document", "classification": "top_secret" }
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

  - Configure operation mode and strategy:

    ```sql
    SET cedarling.mode = 'enforcement';        -- 'enforcement' or 'instrumentation'
    SET cedarling.strategy = 'filter';         -- 'filter' or 'mask'
    SET cedarling.log_level = 'info';          -- 'debug', 'info', 'warn', 'error'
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
- **Mode-Specific Handling**: Different error handling based on operation mode.
- **Logging**: Comprehensive logging for instrumentation mode analysis.

## Implementation Steps

1. **Create Extension**: Use `cargo pgrx new` to create extension project
2. **Write Authorization Function**: Implement `cedarling_authorized()` function in Rust
3. **Handle Token Bundles**: Accept tokens as JSON string from SQL
4. **Map Row Data to Resources**: Convert PostgreSQL row columns to Cedarling resource format
5. **Integrate with PostgreSQL**: Register function with PostgreSQL and work with RLS policies
6. **Add Operation Modes**: Implement enforcement and instrumentation modes
7. **Add Data Strategies**: Implement filtering and masking strategies
8. **Add Logging**: Implement comprehensive logging for instrumentation mode

## Next Steps

1. Create extension project structure
2. Implement basic authorization function
3. Test with simple row filtering
4. Add RLS integration
5. Implement operation modes (enforcement/instrumentation)
6. Implement data strategies (filter/mask)
7. Add comprehensive logging
8. Document usage patterns

## Use Cases

### Enforcement Mode

- **Production Environments**: Enforce strict access control
- **Compliance Requirements**: Meet regulatory data protection standards
- **Multi-tenant Applications**: Isolate data between tenants

### Instrumentation Mode

- **Policy Development**: Test policies without affecting production data
- **Audit and Compliance**: Gather data about access patterns
- **Legacy Systems**: Monitor access in databases that can't be modified
- **Performance Analysis**: Measure authorization overhead without enforcement

### Data Masking vs Filtering

- **Filtering**: Use when complete row removal is acceptable
- **Masking**: Use when row count or structure must be preserved
- **Compliance**: Masking may be preferred for audit trails
- **Performance**: Filtering is generally faster than masking
