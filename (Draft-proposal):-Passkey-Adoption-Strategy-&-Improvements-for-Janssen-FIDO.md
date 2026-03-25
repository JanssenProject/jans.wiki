# 1. Overview

This document outlines proposed improvements to enhance passkey (FIDO2/WebAuthn) support in Janssen Server.

While Janssen already provides core FIDO2 capabilities (registration, authentication, credential management), large-scale deployments require additional features such as:

* Passkey rollout control
* Adoption tracking (analytics)
* Smart login routing
* Recovery workflows

The goal is to evolve Janssen from a FIDO server into a complete passkey adoption platform.

# 2. Current State (Jans FIDO)

## Janssen FIDO currently supports:

Passkey registration (WebAuthn attestation)
Passkey authentication (assertion)
Credential storage & management
Metadata validation (MDS)
Limitation

The system focuses mainly on low-level authentication APIs, but lacks:

* Adoption tracking
* Rollout strategies
* UX orchestration
* Recovery mechanisms

# 3. Problem Statement

## Organizations adopting passkeys face challenges:

* Low user adoption (typically stuck at 5–15%)
* Lack of visibility into usage
* Poor recovery experience
* No centralized rollout control

### Example:

* Total users: 100,000
* Passkey users: 8,000
* Adoption rate: 8%

## Without proper tools, organizations cannot:

* Increase adoption
* Measure success
* Reduce password/SMS usage

# 4. Goals
## Primary Goals
* Enable gradual passkey rollout
* Provide adoption analytics
* Improve user login experience
* Support secure recovery mechanisms
## Success Criteria
* Track adoption rate (target: >20%)
* Reduce password-based logins
* Reduce SMS OTP usage
* Improve login success rate

# 5. Proposed Enhancements
## 5.1 Passkey Rollout Control
### Description

Allow administrators to control how passkeys are introduced.

### Example Configuration

`passkey_enabled: true`
`rollout_percentage: 20`
`allowed_platforms: [iOS, Android, Desktop]`

Benefits
* Safe rollout
* Easy rollback (kill switch)
* Controlled experimentation
## 5.2 Passkey Analytics Dashboard
### Description

Provide metrics in Admin UI.

### Metrics
* Total users
* Users with passkeys
* Passkey login count
* Password login count
* SMS OTP usage
* Adoption rate (%)
### Example

`Total users: 100,000`
`Passkey users: 12,000`
`Adoption rate: 12%`
`Passkey logins today: 5,200`

### Benefits
* Measure rollout success
* Identify bottlenecks
* Support business decisions

## 5.3 Smart Login Routing (Identifier-first)
### Description

System decides login method dynamically.

### Flow
`User enters email`
`→ System checks passkey availability`
`→ If yes → Passkey login`
`→ Else → Password login`

### Benefits
* Better UX
* Higher passkey usage
* Reduced friction






