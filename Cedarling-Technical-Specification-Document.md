# Technical Specification Document for `Cedarling`

## Product Scope

The `Cedarling` library is a performant local authorization service that runs the Rust Cedar Engine. It provides fine-grained and responsive policy management capabilities, allowing developers to create complex, contextual policies without cluttering application code with numerous conditional statements.

Key features of the `Cedarling` include:

- Local caching of policies and schemas
- Deterministic policy evaluation
- Support for RBAC and custom policies
- JWT token validation
- Audit logging of authorization decisions

## Modules

`Cedarling` consists of several modules as summarized below:

- `lib.rs`: Main entry for `Cedarling`.
- `http`: implementations for HTTP-related functionalities like `GET` and `POST` requests, along with flexible response handling.
- `startup`: core initialization logic for `Cedarling` application. It contains functionality that handles loading and persisting the policy store data.
- `authz`: core authorization logic for `Cedarling` like evaluation of authorization statements against the loaded policies and making decisions based on the given inputs.
- `crypto`: core cryptographic functionalities like initialization of supported algorithms, trust store management, and periodic refreshes of trusted issuer configurations.
- `lock_master`:  functionalities related to the Lock Master, which handles client registration, token acquisition, policy retrieval, and parsing of the policy store data.

## Main entry and initialization of `Cedarling`

Path: `/src/lib.rs`

```rust
#[wasm_bindgen(start)]
pub async fn start() {
    // Extract information on unexpected panics
    console_error_panic_hook::set_once();

    let msg = JsValue::from_str(concat!("Jans Cedarling; v", env!("CARGO_PKG_VERSION")));
    web_sys::console::log_1(&msg);
}

#[wasm_bindgen]
pub async fn init(config: JsValue) {
    let mut config = from_value::<startup::types::CedarlingConfig>(config).expect_throw("Unable to parse startup config");

    // Startup sequence
    startup::init(&mut config).await;

    // Initialize authz module
    authz::init(&config);
}
```

Function `start` which marked with `#[wasm_bindgen(start)]`, is the entry point for the `Cedarling`. It does the following:

1. Sets up error handling for unexpected panics.
2. Creates a log message with version information using `env!()` macro.

For function `init`, it is exposed to JavaScript via `wasm_bindgen`. It does the following:

1. Parses the input configuration using `from_value`.
2. Calls `init` function from module `startup` and passes the parsed configuration.
3. Calls `init` function from module `authz` to initializes the authorization module with the parsed configuration.
