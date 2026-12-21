## 1. Executive Summary

The Janssen Shibboleth IdP lets the Janssen platform act as a SAML 2.0 Identity Provider.
Admins provision **trust relationships** (relying parties) through a UI/TUI backed by the
Config API; the Shibboleth IdP server then authenticates users via Jans-auth and issues
SAML assertions.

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

**Main risk:** the provisioning path — without the plugin APIs and UI, admins cannot
configure trust relationships end-to-end, even though the runtime is nearly ready.

---

## 2. Front-Facing Components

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

---

## 3. What the Software Does

### Trust-relationship lifecycle

```
DRAFT ──(update: complete config)──► READY ──(activate)──► ACTIVATING ──(verified)──► ACTIVE
```

| State | Meaning | Entered when |
|-------|---------|--------------|
| DRAFT | Configuration incomplete | Created (name, description, nature) |
| READY | Ready to activate | Display name + metadata source + ≥1 active SSO profile + released attributes |
| ACTIVATING | Final verification in progress | Admin activates a READY relationship |
| ACTIVE | Live; users can authenticate | Verification succeeds |

Deactivation is possible **irrespective of state**.

### Operations

1. **Provisioning** (UI/TUI → Config API): create, update, activate, deactivate a trust
   relationship.
2. **Activation** — the Config API emits an event; a background sub-component in the IDP
   server picks **at most one** ACTIVATING relationship (spreading load across instances),
   runs costly final verification (metadata valid/loadable), and reports diagnostics back.
3. **Reconciliation** — a periodic sweep reconciles trust relationships with the IdP's
   live configuration: new+active → add; version-changed → reload or remove; removed → delete.
4. **Authentication** — the IdP redirects to Jans-auth; on success it injects the
   configured released attributes into the SAML response.

## 4. Goals & Success Criteria

| # | Goal | Success criterion (measurable) | Met? |
|---|------|-------------------------------|------|
| 1 | Provision trust relationships end-to-end | Admin creates → activates a relationship via UI/TUI | [] |
| 2 | Activate relationships reliably | Background activation verifies metadata and reports diagnostics | [] |
| 3 | Reconcile config with the IdP | Periodic sweep keeps IdP config in sync (add/reload/remove) | [] |
| 4 | Authenticate users via Jans-auth | SAML SSO with released attributes works end-to-end | [] |
| 5 | Implement the three APIs in the plugin | `trust-config`, `trust-activation`, `file-staging` live | [] |

---
