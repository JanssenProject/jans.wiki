### Project Classification
**OWASP Incubator Project**  
_Category: Application Security / Federated Governance / Continuous Assurance_

---

## 1. Mission Statement
Modern enterprises operate thousands of autonomous systems—identity providers, MCP servers, proxies, APIs, agents, and AI components—all making security decisions in real time.  
Yet most governance frameworks still inventory **identities** instead of **capabilities**, rely on quarterly access reviews, and provide only dashboards rather than real control.

**Matrix Cyber Governance (MCG)** proposes a new model for governing distributed systems:
- **Inventory capabilities, not identities**, to align governance with business operations and risk surfaces.  
- **Use formal reasoning** to reduce manual reviews and create **guardrails for AI and automation**.  
- **Declare the desired security state**, then continuously prove compliance through policy evaluation.  
- **Federate governance across domains**—so autonomous organizations can interoperate at a **policy level**.  
- **Integrate multiple layers**—from human to software to observability—to form one verifiable fabric of trust.  
- **Leverage data provenance and tokenization** to carry assurance forward.  
- **Respond in real time** to threats and observability events.  
- **Make governance actionable**, enabling enterprises to safely change policy centrally and understand the impact.

The **MCG Practitioner Guide & Toolkit** operationalizes these principles—starting with the governance of **Model Context Protocol (MCP) servers and proxies**, where distributed AI and software agents already require multi-domain, real-time, formalized oversight.

---

## 2. Objectives

1. Define a **capability-centric governance lifecycle** for MCP servers and proxies—covering discovery, evaluation, orchestration, and attestation of capabilities rather than identities.  
2. Publish a **practitioner-oriented guide** that describes how to declare, prove, and continuously govern the desired security state across federated systems.  
3. Provide **tool-agnostic templates** for defining capabilities, token schemas, assurance levels, and rollout checklists that enable real-time, risk-adaptive governance.  
4. Develop a **governance reference model** for federated MCP environments, showing how policy and trust data flow between domains.  
5. Deliver a **continuous governance playbook** that replaces static certification campaigns with automated policy validation pipelines tied to each code change.  
6. Prepare the groundwork for future **formal specifications and verification tooling** that extend MCG beyond MCP to other distributed authorization and observability systems.

---

## 3. Deliverables

| Deliverable | Description | Format | Target Version | Target Date |
|--------------|--------------|---------|----------------|--------------|
| **MCG Practitioner Guide v0.1 (MCP Edition)** | Initial guide defining governance lifecycle, core principles, and capability inventory model for MCP servers/proxies | Markdown/PDF | 0.1 | Month 2 |
| **Capability & Trust Templates** | Editable models describing capabilities, token formats (JWT), trust assertions, and real-time policy bindings | Markdown / JSON | 0.2 | Month 3 |
| **Continuous Governance Playbook** | Pipeline examples for governing each code change—integrating observability, threat signals, and automated policy proofs | Markdown / YAML | 0.3 | Month 3 |
| **Federated Policy Model (MCP Reference)** | Example showing multi-domain policy interoperability for autonomous agents and proxies | YAML / Diagram | 0.4 | Month 4 |
| **Practitioner Guide v1.0** | Finalized guide with integrated templates, playbook, and federated model | PDF / Web | 1.0 | Month 4 |
| **Launch Webinar & Slides** | Public presentation introducing MCG concepts and MCP governance toolkit | PPTX / Video | — | Month 5 |
| **Maintenance & Expansion Plan** | Roadmap for extending MCG to other domains (e.g., API, agentic AI, observability, DevSecOps) | Markdown | 1.1 | Month 6 |

---

## 4. Scope

**In Scope**
- Governance lifecycle for MCP servers and proxies  
- Capability inventory and policy modeling  
- Tokenized assurance and data provenance via JWTs  
- Real-time governance integrating observability and threat telemetry  
- Multi-domain, federated policy interoperability  
- Continuous governance pipelines tied to software change management  
- Use of formal reasoning to prove policy compliance or identify drift  
- Declarative policy models that describe and verify the desired security state  

**Out of Scope**
- Proprietary vendor integrations or product-specific code  
- Legal or HR identity governance processes  
- Full formal proof engines (future project under “MCG Spec”)  

---

## 5. Target Audience
- Application Security Architects  
- AI Security and Agent Governance Engineers  
- Platform & DevSecOps Teams managing MCP deployments  
- Governance, Risk, and Compliance (GRC) Engineers  
- CISOs designing cross-domain trust architectures  

---

## 6. Project Roles

| Role | Name / Placeholder | Responsibilities |
|------|--------------------|------------------|
| **Project Leader** | Michael Schwartz | Vision, authoring, coordination with OWASP community |
| **Co-Leader** | TBD | Manage GitHub issues, community operations |
| **Technical Writers** | Community volunteers | Documentation and editing |
| **Review Board** | AppSec, IAM, and AI Governance experts | Peer review and validation |
| **Design Lead** | TBD | Diagram and visual asset creation |

---

## 7. Licensing
All content released under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**, per OWASP project policy.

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
| **Phase 6: Maintenance & Expansion** | Month 5–6 | Plan next domain integrations (API, observability, AI) |

---

## 10. Success Metrics
- ≥ 3 active maintainers and ≥ 10 external contributors by Month 4  
- 1 complete release (v1.0) within 6 months  
- 2+ organizations piloting MCG governance for MCP deployments  
- ≥ 200 downloads/views within first quarter post-launch  
- Clear path toward **MCG Spec Project** and **Lab Project maturity**  

---

## 11. Relationship to Other OWASP Projects
- **OWASP SAMM** – Continuous governance alignment for DevSecOps  
- **OWASP ASVS** – Map capabilities and assurance levels to ASVS controls  
- **OWASP Top 10** – Extend risk governance to application runtime events  
- **OWASP Threat Modeling Project** – Integrate formal reasoning into threat analysis  
- **Future: MCG Spec Project** – Defines formal meta-model, schemas, and proofs  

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
