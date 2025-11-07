### Project Classification
**OWASP Incubator Project**  
_Category: Application Security / Federated Governance / Continuous Assurance_

---

## 1. Mission Statement

For over a decade, enterprises have invested heavily in Identity Governance & Administration (IGA).  
It worked — for its time. But the world has changed.  

Today, **autonomous agents, machine identities, and token-based authority** move faster than quarterly access reviews ever could.  
Governance designed for static directories can no longer defend a dynamic, federated, and AI-augmented enterprise.

**Matrix Cyber Governance (MCG)** defines a new model — one designed for this era of real-time, cross-domain, tokenized power.  
Where legacy IGA counted *who* had access, MCG governs *what* can be done, *under what proof*, and *in what context.*

MCG is built on eight foundational principles:

1. **Inventory capabilities, not identities** — if you catalog the wrong thing, you govern the wrong risk. Capabilities align governance with business operations and threat surfaces.  
2. **Formal reasoning over human review** — replace subjective certification with provable assurance and guardrails for AI and automation.  
3. **Declarative control** — assert the desired security state and continuously prove it through formal policy evaluation.  
4. **Continuous governance** — govern at the speed of change; every code commit, configuration, or deployment is a governance event.  
5. **Multi-domain federation** — design for interoperability across autonomous organizations through shared policy semantics, not shared directories.  
6. **Multi-layer integration** — unify the human, software, observability, and threat layers into one governance fabric.  
7. **Data provenance** — leverage signed tokens (e.g., JWTs) to carry verifiable trust across systems.  
8. **Actionability** — governance must not end in dashboards; it must empower organizations to change policy safely and understand the consequences in real time.

This project delivers a practical guide and toolkit to help practitioners implement these principles — starting with **governance of Model Context Protocol (MCP) servers and proxies**, where thousands of autonomous components already act with delegated authority inside and across enterprises.

---

## 2. Objectives

1. Define a **capability-centric governance lifecycle** for MCP environments, modeling governance around actions and resources rather than identities and entitlements.  
2. Publish a **practitioner-oriented guide** describing how to declare and prove security states through formal reasoning and continuous validation.  
3. Provide **tool-agnostic templates** for capability definitions, token schemas, assurance levels, and rollout checklists that support real-time, risk-adaptive control.  
4. Develop a **federated policy model** demonstrating cross-domain interoperability between MCP servers, proxies, and autonomous agents.  
5. Produce a **continuous governance playbook** that replaces manual reviews and quarterly certifications with automated pipelines triggered by each code or configuration change.  
6. Establish the foundation for future **MCG specifications and reference implementations** that integrate policy verification and formal proofs.

---

## 3. Deliverables

| Deliverable | Description | Format | Target Version | Target Date |
|--------------|--------------|---------|----------------|--------------|
| **MCG Practitioner Guide v0.1 (MCP Edition)** | Defines governance lifecycle, formal reasoning concepts, and capability inventory model for MCP servers/proxies | Markdown / PDF | 0.1 | Month 2 |
| **Capability & Trust Templates** | Models for defining capabilities, token formats (JWT), trust assertions, and dynamic policy bindings | Markdown / JSON | 0.2 | Month 3 |
| **Continuous Governance Playbook** | Pipelines and examples for governing each code change, integrating observability, risk telemetry, and automated proofs | Markdown / YAML | 0.3 | Month 3 |
| **Federated Policy Model (MCP Reference)** | Illustrates multi-domain interoperability across autonomous systems | YAML / Diagram | 0.4 | Month 4 |
| **Practitioner Guide v1.0** | Consolidated publication with guide, playbook, and templates | PDF / Web | 1.0 | Month 4 |
| **Launch Webinar & Slides** | Public presentation introducing MCG and its first reference use case (MCP governance) | PPTX / Video | — | Month 5 |
| **Maintenance & Expansion Plan** | Roadmap for extension to other domains (e.g., API, observability, AI, SaaS federation) | Markdown | 1.1 | Month 6 |

---

## 4. Scope

**In Scope**
- Governance lifecycle for MCP servers, proxies, and federated components  
- Capability inventory and formal reasoning-based policy modeling  
- Tokenized assurance and data provenance via JWT and verifiable claims  
- Integration with observability and threat detection for adaptive enforcement  
- Federation across trust domains using policy-level interoperability  
- Continuous governance pipelines that validate governance at commit-time  
- Declarative configuration and formal verification of the desired state  

**Out of Scope**
- Vendor-specific integrations or productized enforcement engines  
- Compliance-specific frameworks unrelated to cybersecurity governance  
- Human identity access certification (addressed by traditional IGA)  

---

## 5. Target Audience

- CISOs and security architects rethinking governance beyond IGA  
- DevSecOps and platform engineering teams managing MCP deployments  
- AI and agent governance engineers designing safe automation  
- GRC professionals modernizing assurance models  
- Researchers exploring continuous or formalized governance frameworks  

---

## 6. Project Roles

| Role | Name / Placeholder | Responsibilities |
|------|--------------------|------------------|
| **Project Leader** | Michael Schwartz | Vision, authoring, coordination with OWASP community |
| **Co-Leader** | TBD | Repository management, community contributions |
| **Technical Writers** | Community volunteers | Documentation and editing |
| **Review Board** | AppSec, AI, and Governance experts | Peer review and validation |
| **Design Lead** | TBD | Visuals, diagrams, and web presentation |

---

## 7. Licensing
All content will be released under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**, per OWASP policy.

---

## 8. Repository & Infrastructure

- **GitHub:** `https://github.com/OWASP/MCG-Practitioner-Guide`  
- **Website:** `https://owasp.org/www-project-mcg-practitioner-guide`  
- **Community Chat:** OWASP Slack → `#mcg-project`  
- **Issue Tracking:** GitHub Issues & Discussions  
- **Documentation Format:** Markdown (MkDocs)

---

## 9. Roadmap & Timeline

| Phase | Duration | Milestones |
|--------|-----------|------------|
| **Phase 1: Initiation** | Month 0–1 | Charter approval, repo setup, MCP governance scope defined |
| **Phase 2: Drafting** | Month 1–2 | Practitioner Guide v0.1 and capability inventory draft |
| **Phase 3: Templates & Playbook** | Month 2–3 | Capability & Trust Templates + Continuous Governance Playbook |
| **Phase 4: Federation Model** | Month 3–4 | Multi-domain policy reference for MCP |
| **Phase 5: Launch & Outreach** | Month 4–5 | Release Guide v1.0 + webinar |
| **Phase 6: Maintenance & Expansion** | Month 5–6 | Plan next domain integrations (API, AI, observability) |

---

## 10. Success Metrics
- ≥ 3 active maintainers and ≥ 10 community contributors by Month 4  
- 1 complete release (v1.0) within 6 months  
- 2+ organizations piloting MCG for MCP governance  
- ≥ 200 downloads/views within first quarter post-launch  
- Documented roadmap toward **MCG Spec Project** and **Lab Project** maturity  

---

## 11. Relationship to Other OWASP Projects
- **OWASP SAMM** – Continuous governance maturity alignment  
- **OWASP ASVS** – Map capabilities and assurance levels to ASVS controls  
- **OWASP Threat Modeling Project** – Embed formal reasoning into threat models  
- **OWASP Top 10** – Extend governance to runtime and pipeline risks  
- **Future: MCG Spec Project** – Defines formal meta-models and verification proofs  

---

## 12. Contact

**Primary Contact:**  
Michael Schwartz  
Project Leader, OWASP Matrix Cyber Governance Practitioner Guide  

**Project Page:**  
[https://owasp.org/www-project-mcg-practitioner-guide](https://owasp.org/www-project-mcg-practitioner-guide)

**GitHub Repository:**  
[https://github.com/OWASP/MCG-Practitioner-Guide](https://github.com/OWASP/MCG-Practitioner-Guide)

---
