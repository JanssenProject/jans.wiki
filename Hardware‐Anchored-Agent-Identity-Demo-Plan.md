## Goal and scope

Demonstrate that an Auth Server can bind an agent identity to an attested hardware-protected key, issue a short-lived JWT-SVID bound to that key, and let an independent service verify continued key possession.

The current README demonstrates CIMD login and ID-JAG issuance. Those tests do not establish hardware anchoring. The proposed demonstration uses the enrollment, JWT-SVID issuance, bundle publication and DPoP features described in the SPIFFE design, which is explicitly a design plan. It does not require a recurring-attestation endpoint for its initial version.

## Initial demo flow

| Step | Demonstration | Assurance |
| --- | --- | --- |
| Generate key | Generate a non-exportable key on one selected hardware platform; display its public-key thumbprint. | The durable credential is a hardware-protected key. |
| Enroll | Submit the public key and fresh attestation through DCR. Verify the challenge, key binding, trusted verifier and accepted measurements. | This key is associated with an accepted hardware environment. |
| Assign identity | Display the assigned client ID, derived SPIFFE ID and registered key thumbprint. | The Auth Server binds the agent identity to the attested key. |
| Issue token | Request a JWT-SVID using hardware-signed `private_key_jwt` authentication, DPoP and an explicit `resource`. | Issuance requires use of the enrolled key. |
| Inspect token | Display `sub`, `aud`, `exp`, `jti` and `cnf.jkt`; compare the binding with the enrolled key. | The token carries the agent identity and its key binding. |
| Access service | A separate service validates the token with the published SPIFFE bundle and requires fresh DPoP. | The service verifies identity and key possession locally. |

Use one real hardware platform and document its precise guarantees. A TPM, secure element and confidential VM are not interchangeable. Evidence containing a public-key hash does not by itself establish that the private key is non-exportable; the selected attestation mechanism must establish the claimed relationship.

Keep CIMD as a client-discovery example and ID-JAG as a user identity assertion exchange example. Neither should be presented as proof of agent hardware anchoring without an explicit, verified key binding.

## Failure demonstrations

- **Copied token:** Copy the JWT-SVID to another machine. Access fails without a valid proof from the bound key.
- **Wrong issuance key:** Request a token using another key. The Auth Server rejects the enrolled-key mismatch.
- **Replayed enrollment evidence:** Registration fails when evidence does not match the fresh enrollment challenge.
- **Replayed request proof:** The service rejects a reused DPoP proof.
- **Disabled client:** New issuance fails. Existing tokens can remain valid at offline verifiers until expiry, subject to proof requirements.

The resource service must check the DPoP signature, key thumbprint, `htu`, `htm`, freshness, replay protection and `ath` access-token hash. Client authentication must be validated separately from DPoP.

## What the initial demo proves

> The Auth Server verified the agent's hardware key at enrollment. Each token request and protected request proves continued possession of that same key.

This does not establish a fresh assessment of the agent's runtime at every issuance. Non-exportability also does not prevent a compromised process from using an accessible hardware signing interface. Short token lifetimes cannot stop abuse while an attacker can continue obtaining signatures and tokens.

## Extension: Auth Server attestation endpoint

Add an endpoint that establishes a recent attestation result, and require that result at `/token`:

1. Issue a short-lived, single-use challenge associated with the registered client.
2. Obtain fresh hardware evidence binding the challenge and enrolled key to the attested environment.
3. Validate the evidence, or a signed verifier result, against current measurement and platform-security policy.
4. Record the assessment with a bounded validity period and correlation identifier.
5. Issue a token only when client authentication, DPoP and the recent attestation requirement all pass for the same client and key.

The endpoint adds issuance security only when the token endpoint enforces its result. Start with a configurable maximum attestation age; require a new assessment for every issuance where the additional assurance justifies the operational cost.

## Security and evidence improvement

| Enrollment-only attestation | Recent attestation required for issuance |
| --- | --- |
| Key and environment passed policy at registration. | Key and environment passed policy recently enough for this issuance. |
| Later proofs establish continued key possession. | Later proofs establish possession, with a recent assessment as an additional issuance condition. |
| Changed platform state can go unchecked. | Reported unacceptable measurements or platform security status can block new tokens. |
| Issuance evidence refers back to enrollment. | Each issuance can refer to a specific recent assessment. |

Preserve the signed hardware evidence or verifier result, its digest, challenge correlation, assessed key thumbprint, assessment time, policy version and verdict. Link each issuance record's token `jti` to the assessment that justified it.

If exported to Lock Server, keep the underlying hardware or verifier assertion independently identifiable. The Auth Server should assert what it verified and decided, rather than claim to have directly observed hardware facts.

The resulting evidence supports this statement:

> This token was issued after this key and environment passed this policy at this time.

More frequent attestation narrows the gap between assessment and issuance. Its benefit depends on the claims and measurements the hardware actually reports; it does not establish correct agent behavior or detect every runtime compromise. It also adds latency, verifier availability dependencies and hardware operations. It does not automatically invalidate previously issued tokens.

## Standards references

- [RFC 9449: DPoP](https://www.rfc-editor.org/rfc/rfc9449.html)
- [RFC 9711: Entity Attestation Token](https://www.rfc-editor.org/rfc/rfc9711.html)