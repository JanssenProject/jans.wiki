
# **Agama GovOps — Minimal Viable Product (MVP)**

This MVP outlines the **smallest set of features** that still provides **compelling, differentiated value** to customers by delivering real-time governance, provable policy correctness, and essential compliance visibility.

---

# ## **1. MVP Feature Set (Minimal but Valuable)**

These **three features** form the smallest coherent governance solution that still demonstrates Agama’s strength without overbuilding.

### **A. Real-Time Policy Enforcement (Cedarling + Hub)**

* Deploy policies to agents via GitHub Releases
* Enforce policies locally on AI agents
* Stream permit/deny/error decision logs

> **Value:** Customers gain immediate control over AI agent behavior.

---

### **B. Policy Authoring + Formal Validation**

* Web UI for Cedar policy editing
* Real-time syntax validation
* Formal reasoning to detect unsafe or conflicting rules

> **Value:** Prevents dangerous policies from ever reaching production.

---

### **C. Basic Compliance Visibility**

* Minimal OSCAL component-definition builder
* Simple mapping of controls → policies

> **Value:** Gives organizations demonstrable governance evidence.

---

# ## **2. MVP User Stories**

### **User Story 1 — Author and Validate Policies**

*As a Governance Officer, I want to author Cedar policies in a web UI and validate them, so that I can deploy correct policies with confidence.*

**Acceptance Criteria**

* Policy editing interface
* Real-time syntax checking
* Formal validation detecting conflicts, unsafe allow/deny patterns

---

### **User Story 2 — Deploy Policies to AI Agents**

*As an AI Developer, I want to push policy updates via GitHub so that agents receive and enforce the latest version automatically.*

**Acceptance Criteria**

* GitHub-based versioning
* GitHub Releases trigger distribution
* Agents update without downtime

---

### **User Story 3 — Enforce Policies in Real-Time**

*As a Governance Officer, I want policies enforced in real-time so I can ensure agents operate within governance boundaries.*

**Acceptance Criteria**

* Cedarling evaluates each action
* Logs decisions (permit/deny/error)
* Supports cached enforcement when offline

---

### **User Story 4 — Monitor Policy Decisions**

*As a Governance Officer, I want to view recent policy decisions so I can understand the effects of my governance rules.*

**Acceptance Criteria**

* Stream or table of recent decisions
* Filter by agent, action, resource
* Highlight errors

---

### **User Story 5 — Demonstrate Compliance Coverage**

*As a Compliance Manager, I want to map policies to compliance controls so that I can show which rules satisfy which requirements.*

**Acceptance Criteria**

* UI for mapping policies → OSCAL controls
* Export basic evidence (CSV/JSON)

---

# ## **3. MVP KPI**

### **Policy Enforcement Success Rate (PESR)**

**Definition:**

> The percentage of agent actions that receive a valid *permit* or *deny* decision without an error.

**Why it matters:**

* Direct indicator of governance health
* Reveals policy defects, agent misconfigurations, or distribution issues
* Simple and powerful for both technical and executive audiences

---

# ## **4. MVP Dashboard**

## **Real-Time Policy Decisions Dashboard (Minimal Edition)**

### **Components**

* **Live Decision Stream**
  List of permit/deny/error events in chronological order
* **Error Heatmap**
  Highlights agents generating decision errors
* **Top Policies Triggered**
  Shows which policies govern the most activity
* **Agent Filter**
  View decisions filtered by individual AI agent
* **Status Indicators**

  * *Policy Store Version:* current vs. latest
  * *Enforcement Status:* healthy / degraded

---

# ## **5. Summary: Minimum Valuable Agama GovOps**

**Included in MVP**

* Policy authoring + validation
* GitHub-based policy distribution
* Cedarling real-time enforcement
* Minimal compliance mapping
* One KPI and one dashboard

**Deferred to Later Versions**

* Full OSCAL CMS
* Schema Registry
* Audit analytics engine
* Drift detection
* Multi-store analysis
* Advanced dashboards
* Infrastructure discovery

