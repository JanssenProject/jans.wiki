## Basic introductory notions

- https://pages.nist.gov/OSCAL/about/
- https://pages.nist.gov/OSCAL/learn/concepts/terminology/
- https://pages.nist.gov/OSCAL/learn/concepts/layer/
- https://pages.nist.gov/OSCAL/learn/tutorials/

## Presentations

- [**Awesome!**] Introduction to oscal and compass: https://www.youtube.com/watch?v=wC9QEUoCcuol 
- [KubeCon '25: OSCAL in Action](https://colocatedeventsna2025.sched.com/event/28D4Y/oscal-in-action-real-world-examples-of-automating-policy-compliance-jennifer-power-hannah-braswell-red-hat)
- Trestle: Compliance-as-Code Orchestrator and Automation Workflows: https://csrc.nist.gov/csrc/media/Presentations/2022/oscal-mini-workshop-2-ibm-s-trestle/IBM_Trestle.pdf
- Compass end-to-end demo (silent): https://www.youtube.com/watch?v=zCPwhTKDs6Q

## Relevant repos and mapping to MVP requirements

- https://github.com/oscal-compass/#learn-about-the-projects

With `compliance-trestle` and `compliance-trestle-agile-authoring`, the following [OSCAL MVP](https://github.com/JanssenProject/jans/wiki/GovOps:-MVP-‐-OSCAL-Compass) requirements can be covered:
- REQ-COMP-001: Component Definition Builder
- REQ-COMP-002: Agile Authoring Integration
- REQ-COMP-003: Profile and Catalog Management
- REQ-COMP-005: GitHub Integration for OSCAL Artifacts

`compliance-to-policy` can help to aggregate the results from PVPs (Policy Validation Points), e.g. Tarp by means of plugins, and also produce compliance assessment results. Note C2P is not used in this case to generate policies - these originate from Agama Lab authoring tool. However, it is interesting to evaluate if automatic policy generation (Cedar) can fit into the MVP.

`compliance-to-policy` can help cover: 
- REQ-COMP-004: Evidence Export
- Feature 4 (Continuous Compliance)/User Story 5 from global [MVP](https://github.com/JanssenProject/jans/wiki/GovOps-MVP-2)
