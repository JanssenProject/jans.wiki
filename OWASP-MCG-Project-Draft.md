## Project Name
**OWASP Matrix Cyber Governance (MCG) Practitioner Guide & Toolkit**

### Project Classification
**OWASP Incubator Project**  
_Category: Application Security / Federated Governance / Continuous Assurance_

---

## 1. Mission Statement

Enterprise application security governance has historically centered on **Identity Governance & Administration (IGA)**.  While this model has served compliance and workforce access control effectively, modern computing environments now exhibit characteristics that exceed its design assumptions.

- A majority of access decisions are now made by **software identities** — APIs, workloads, agents, and automated pipelines.  
- Authority is increasingly conveyed through **tokens**, not static entitlements.  
- Security posture depends on **real-time telemetry and inter-domain cooperation**, not periodic certification campaigns.

**Matrix Cyber Governance (MCG)** is an applied research effort within OWASP to define a **capability-centric governance framework** suitable for this environment. It aims to describe how enterprises can continuously govern systems that operate with distributed, token-based authority while maintaining provable assurance and interoperability.

This project begins with a practical goal: to create a **practitioner guide and toolkit** for governing large numbers of **Model Context Protocol (MCP) servers and proxies**, which often act autonomously and exchange tokens across domains.

---

## 2. Design Principles

MCG is grounded in several engineering principles:

1. **Inventory capabilities, not identities** — governance should model *what* can be done, not only *who* can act.  
2. **Use formal reasoning where possible** — declarative policies and proofs can reduce manual review and increase predictability.  
3. **Continuous governance** — integrate governance validation into the development and deployment pipeline, not after the fact.  
4. **Federation by policy, not directory** — enable cross-organization cooperation without shared identity infrastructure.  
5. **Multi-layer observability** — correlate policy, runtime, and threat data to adjust decisions dynamically.  
6. **Data provenance** — use signed tokens (e.g., JWTs) to carry trust assertions and verification context.  
7. **Actionability** — governance outputs should support policy change, rollback, and verification—not just reporting.

These principles seek to make governance measurable, testable, and adaptable to automation.

---

## 3. Objectives

1. Define a **capability-centric governance lifecycle** for MCP environments, focusing on continuous assurance of distributed components.  
2. Publish a **practitioner guide** explaining how to represent and verify desired security states declaratively.  
3. Provide **tool-agnostic templates** for capability models, token schemas, assurance tiers, and rollout checklists.  
4. Develop a **federated policy reference model** showing how governance can operate across autonomous domains.  
5. Produce a **continuous governance playbook** that embeds policy validation into code and configuration change pipelines.  
6. Establish a foundation for future **formal specifications and verification tooling** under the MCG umbrella.

---

## 4. Deliverables

| Deliverable | Description | Format | Target Version | Target Date |
|--------------|--------------|---------|----------------|--------------|
| **MCG Practitioner Guide v0.1 (MCP Edition)** | Initial draft describing governance lifecycle and capability inventory model for MCP servers/proxies | Markdown / PDF | 0.1 | Month 3 |
| **Capability & Trust Templates** | Editable examples of capabilities, token schemas, trust assertions, and policy bindings | Markdown / JSON | 0.2 | Month 4 |
| **Continuous Governance Playbook** | Examples of governance pipelines integrating observability and automated verification | Markdown / | 0.3 | Month 5 |
| **Federated Policy Model (MCP Reference)** | Reference showing multi-domain interoperability between MCP servers and proxies | Diagram | 0.4 | Month 6 |
| **Practitioner Guide v1.0** | Consolidated release with templates and reference models | PDF / Web | 1.0 | Month 7 |
| **Launch Webinar & Slides** | Community presentation introducing MCG concepts and toolkit | PPTX / Video | — | Month 8 |
| **Maintenance & Expansion Plan** | Roadmap for extending MCG to other systems (API gateways, AI agents, observability platforms) | Markdown | 1.1 | Month 9 |

---

## 5. Scope

**In Scope**
- Governance lifecycle for MCP servers and proxies  
- Capability and token-based policy modeling  
- Integration of runtime telemetry and threat data into governance logic  
- Federated policy exchange across trust domains  
- Declarative policy authoring and continuous validation  

**Out of Scope**
- Proprietary product integrations  
- Human identity access certification and entitlement review  
- Compliance frameworks outside application security governance  

---

## 6. Target Audience

- Application security and DevSecOps engineers  
- Platform and policy architects managing distributed authorization  
- AI and agent governance developers  
- GRC professionals evaluating continuous assurance models  
- Researchers exploring formal or federated governance mechanisms  

---

## 7. Project Roles

| Role | Name / Placeholder | Responsibilities |
|------|--------------------|------------------|
| **Project Leader** | [Michael Schwartz](https://www.linkedin.com/in/nynymike/) | Direction, documentation, community coordination |
| **Co-Leader** | [Manoj Kumar](https://www.linkedin.com/in/teampax/) | Direction, documentation, community coordination |
| **Community Manager** | [Ravindra Neriyanuri](https://www.linkedin.com/in/ravindra-neriyanuri-b45464) | Repository maintenance, contributor management |
| **Technical Writers** | Community volunteers | Editing and structure |
| **Review Board** | AppSec and Governance experts | Peer review for technical accuracy |
| **Design Lead** | TBD | Diagrams and presentation assets |

---

## 8. Licensing
All materials released under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**, per OWASP project policy.

---

## 9. Repository & Infrastructure

- **GitHub:** https://github.com/OWASP/MCG
