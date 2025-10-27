# wwWallet Frontend — Phishing-Resistant Cedar Policies (syntax-checked)

> Wallet-side Cedar policies you can run in Cedarling (WASM) **before** building/sending a VP. These avoid verifier-only checks (e.g., FIDO MDS, federation chain resolution) and use only data the wallet can derive locally. Policy syntax follows Cedar’s rules for `principal`, `action`, `resource`, `context`, `when`/`unless`, entity scoping with `is`, and action entities like `Action::"..."`. fileciteturn3file0

---

## Assumed (minimal) schema/contracts

- **Actions**: `Action::"StartPresentation"`, `Action::"PresentCredential"`, `Action::"UseWebAuthn"`, `Action::"LinkVerifier"`
- **Resources**:  
  - `PresentationRequest` with attrs: `nonce: String`, `iat_sec: Long`, `batch_size: Long`  
  - `Credential` with attrs: `issuer_anchor: String`, `format: String`, `parse_ok: Bool`, `disclosures: Set<String>`, `assurance_class: String`, `signature_age_sec: Long`, `subject: String`  
  - `Device` with attrs: `isPlatform: Bool`, `prf_supported: Bool`, `userVerification: String`
- **Context** (wallet-computed, no network lookups):  
  ```
  context.security.is_https: Bool
  context.security.top_level_frame: Bool
  context.security.no_mixed_content: Bool
  context.security.userPresence: Bool
  context.security.userVerification: String   // "required"|"preferred"|"discouraged"
  context.security.gesture_age_sec: Long

  context.page.origin_domain: String
  context.webauthn.rpId: String
  context.request.tld_match: Bool

  context.verifier.domain_allowlisted: Bool
  context.verifier.first_seen: Bool

  context.rate.used_nonces: Set<String>
  context.rate.presentations_per_min: Long
  context.rate.max_presentations_per_min: Long

  context.presentation.required_disclosures: Set<String>
  context.presentation.expected_aud: String
  context.presentation.aud: String
  context.presentation.clock_tolerance_sec: Long

  context.issuance.max_batch: Long
  ```

> **Why integers for time?** Cedar doesn’t provide `now()`; it’s cleanest to compute seconds in the app and pass `*_sec` numbers via `context`.

---

## 1) Secure UI context (HTTPS, top-level, no mixed content)

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when {
  !context.security.is_https ||
  !context.security.top_level_frame ||
  !context.security.no_mixed_content
};
```

---

## 2) RP-ID ↔ page origin binding (blocks fake origins)

```cedar
forbid (
  principal,
  action == Action::"UseWebAuthn",
  resource is Device
)
when { !context.request.tld_match };

permit (
  principal,
  action == Action::"UseWebAuthn",
  resource is Device
)
when { context.request.tld_match && (context.webauthn.rpId == context.page.origin_domain) };
```

---

## 3) Fresh user gesture required (anti-clickthrough)

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when { !context.security.userPresence || (context.security.gesture_age_sec > 10) };
```

---

## 4) Enforce User Verification (UV) for presentation

```cedar
forbid (
  principal,
  action == Action::"PresentCredential",
  resource is Credential
)
when { context.security.userVerification != "required" };
```

---

## 5) “First-seen verifier” step-up (platform + PRF + UV)

```cedar
forbid (
  principal,
  action == Action::"PresentCredential",
  resource is Credential
)
when {
  context.verifier.first_seen &&
  !(
    (context.security.userVerification == "required") &&
    context.device.isPlatform &&
    context.device.prf_supported
  )
};
```

---

## 6) Local allow-list of verifier domains

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when { !context.verifier.domain_allowlisted };
```

---

## 7) Nonce replay & audience binding (local only)

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when {
  resource.nonce in context.rate.used_nonces ||
  (context.presentation.aud != context.presentation.expected_aud)
};

permit (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when {
  !(resource.nonce in context.rate.used_nonces) &&
  (context.presentation.aud == context.presentation.expected_aud)
};
```

---

## 8) Block headless/automation contexts

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when { context.device_is_headless == true };
```

> Model `context.device_is_headless` from your JS/TS heuristics (e.g., WebDriver flags).  

---

## 9) Exact selective disclosure (no over-sharing bait)

```cedar
forbid (
  principal,
  action == Action::"PresentCredential",
  resource is Credential
)
when {
  !(
    resource.disclosures.containsAll(context.presentation.required_disclosures) &&
    context.presentation.required_disclosures.containsAll(resource.disclosures)
  )
};

permit (
  principal,
  action == Action::"PresentCredential",
  resource is Credential
)
when {
  resource.disclosures.containsAll(context.presentation.required_disclosures) &&
  context.presentation.required_disclosures.containsAll(resource.disclosures)
};
```

---

## 10) Short request freshness window (limits delayed replay)

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when { resource.iat_sec + context.presentation.clock_tolerance_sec < 0 };
```

> Compute `iat_sec` as “issued_at – now” on the client (so it’s negative if in the past). Alternatively, pass `request_age_sec` and compare directly:
>
> ```cedar
> forbid (principal, action == Action::"StartPresentation", resource is PresentationRequest)
> when { resource.request_age_sec > context.presentation.clock_tolerance_sec };
> ```

---

## 11) Local batch/rate limits (anti-automation)

```cedar
forbid (
  principal,
  action == Action::"StartPresentation",
  resource is PresentationRequest
)
when { resource.batch_size > context.issuance.max_batch };

forbid (
  principal,
  action == Action::"PresentCredential",
  resource is Credential
)
when { context.rate.presentations_per_min > context.rate.max_presentations_per_min };
```

---

## 12) Trust-anchor preflight (local allow-list)

```cedar
permit (
  principal,
  action == Action::"StartPresentation",
  resource is Credential
)
when { resource.issuer_anchor in context.trust.approved_anchors };
```

---

### Implementation notes

- **Single source of truth**: Call Cedarling once per step (pre-flight for `StartPresentation`, then again for `PresentCredential`) and treat any satisfied `forbid` as an immediate stop. Cedar’s “forbid overrides permit” and “default deny” semantics align well with phishing-resistant guardrails. fileciteturn3file0  
- **Time & versions**: Prefer passing **numeric** fields (e.g., `*_sec`, parsed versions) from JS; avoid string comparisons for versions inside policies.  
- **State**: Maintain `used_nonces`, `first_seen`, and `domain_allowlisted` in the wallet’s secure storage.  
- **Analysis**: Add CI checks for “never errors/always allows”, and disjointness between “first-seen step-up” vs “allow-listed fast path” to prevent policy overlap as you evolve rules. fileciteturn3file0

--- 

**Copy-paste ready.** Adjust attribute names in your Cedar **schema** to match these fields, then load this pack into your wallet’s Cedarling evaluator.
