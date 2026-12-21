## Progress at a Glance 

### Front-facing (business) components 

**Overall:** ~**45%** — gated by the Config API plugin and UI/TUI (the provisioning path)

| Front-facing component | Status | Completion |
|------------------------|--------|------------|
| Shibboleth IDP Server | 🟡 | ~85% |
| Config API Shibboleth Plugin | 🟠 | ~15% |
| UI/TUI Frontends | 🟠 | ~10% |

### Sub-components (internal building blocks)

| Sub-component | Status | Completion |
|---------------|--------|------------|
| shib-kernel | 🟢 | 100% |
| shib-adapter-kernel | 🟢 | 100% |
| trust-domain: config | 🟢 | 100% |
| trust-domain: activation | 🟡 | ~90% |
| trust-domain: shared | 🟢 | 100% |
| trust-adapters | 🟡 | ~90% |
| file-staging-domain | 🟡 | ~80% |
| file-staging-adapters | 🟡 | ~80% |
| shib-addons | 🟡 | ~80% |
| idp-webapp-overlay | 🟡 | ~90% |
| static-assets | 🟢 | 100% |
| openapi | 🟢 | 100% |
| docs | 🔴 | <10% |

---

## Front-Facing Components

_These are the deliverables that deliver business value. Each is built from the
sub-components, and its progress is the roll-up of those sub-components._

### Overview

| Component | What it delivers | Status | Completion |
|-----------|------------------|--------|------------|
| **Shibboleth IDP Server** | SAML SSO entry point; hosts activation + reconciliation | 🟡 | ~85% |
| **Config API Shibboleth Plugin** | Implements the two provisioning and one M2M APIs | 🟠 | ~15% |
| **UI/TUI Frontends** | Admin interface for provisioning trust relationships | 🟠 | ~10% |

### The three APIs (contracts)

| Contract | Purpose | Consumed by | Implemented by |
|----------|---------|-------------|----------------|
| `trust-config-api.yaml` | Trust-relationship core configuration | UI/TUI, `shib-addons` (reconciliation) | Config API plugin |
| `trust-activation-api.yaml` | M2M activation | `shib-addons` (activation) | Config API plugin |
| `file-staging-api.yaml` | Metadata (file) provisioning, out-of-band | UI/TUI | Config API plugin |


### How they interact

```mermaid
flowchart LR
    subgraph Admin["Admin"]
        UI[UI/TUI]
    end
    subgraph Mgmt["Config API"]
        PLUGIN[Config API Shibboleth Plugin]
    end
    subgraph Runtime["Shibboleth IDP Server"]
        ADDONS[shib-addons]
        AUTHN[Custom authn]
    end
    DOCSTORE[(Document store)]
    JANSAUTH[Jans-auth]

    UI -- "trust-config + file-staging" --> PLUGIN
    ADDONS -- "trust-activation + trust-config (M2M)" --> PLUGIN
    ADDONS -- "metadata (direct, faster)" --> DOCSTORE
    AUTHN -- "redirects auth" --> JANSAUTH
```

- **UI/TUI** is a *client* of `trust-config` + `file-staging` (via the Config API).
- **Config API plugin** *implements* all three APIs; its modeling/persistence lives in
  `trust-domain`, `trust-adapters`, `file-staging-*`, `kernel`, `adapter-kernel`.
- **Shibboleth IDP Server** aggregates `static-assets` (config overrides), `shib-addons`
  (Java customization), `idp-webapp-overlay` (WAR). `shib-addons` is an M2M client of
  `trust-activation` + `trust-config`, and reads metadata directly from the **document
  store** (`document-store`) for speed.

### Sub-component → front-facing component mapping

| Front-facing component | Sub-components | Relationship |
|------------------------|----------------|--------------|
| **Shibboleth IDP Server** | static-assets, shib-addons, idp-webapp-overlay, shib-jans-authn, keygenerator, idp-conf, webapp | composed-of |
| **Config API Shibboleth Plugin** | trust-domain, trust-adapters, file-staging-*, kernel, adapter-kernel, openapi | composed-of (models to be wired) |
| **UI/TUI Frontends** | (none — external client) | consumes contracts |


