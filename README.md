# Autonomous Procurement & ERP Inquiry Agent (Copilot Studio + Dataverse)

An enterprise-grade **Autonomous AI Agent** built with **Microsoft Copilot Studio**, **Power Automate Agent Flows**, and **Microsoft Dataverse** designed to modernize Dynamics 365 Finance & Operations (D365 F&O) procurement workflows.

## 🎯 Business Problem & Purpose
In large ERP environments, finance and procurement teams lose hours every week answering two repetitive types of inquiries:
1. **Policy & Compliance Questions:** Employees asking about approval thresholds, delivery SLAs, and escalation rules.
2. **Live Requisition Status Checks:** Requesters asking who is currently holding up a pending Purchase Requisition (PR).

This solution eliminates manual Level-1 inquiries by combining **Retrieval-Augmented Generation (RAG)** over corporate policy documentation with **real-time Dataverse API orchestration**.

---

## 🏗️ Solution Architecture

```mermaid
flowchart LR
    User([Employee / Buyer]) -->|Natural Language Query| Agent[Copilot Studio Agent\nGenerative Orchestration]
    Agent -->|Policy / SLA Intent| RAG[(Knowledge Base\nProcurement_Policy.pdf)]
    Agent -->|PR Status Intent\nExtracts PR Number| Flow[Power Automate Agent Flow\nGet-PR-Details]
    Flow -->|OData \$filter Query| DV[(Microsoft Dataverse\nPurchaseRequisitions)]
    DV -->|Status & Approver| Flow
    Flow -->|Structured JSON| Agent
    RAG -->|Grounded Policy| Agent
    Agent -->|Synthesized Response| User
```

### Enterprise Scalability (D365 F&O Integration)
Because Dynamics 365 Finance & Operations connects natively to Dataverse via **Virtual Entities** and **Dual-write**, this architecture scales directly to live F&O tables (`PurchReqTable` and `WorkflowTrackingStatusTable`) without modifying the agent's orchestration layer.

---

## ⚙️ Key Technical Highlights
* **Generative Orchestration:** Configured system instructions and semantic tool descriptions so the LLM dynamically selects between unstructured document retrieval and transactional database actions—or combines both in a single turn.
* **Targeted OData Querying:** Engineered a loop-free 3-step Agent Flow utilizing lowercase logical column filtering (`cr028_pr_number eq '...'`) and direct JSON extraction (`first(outputs('List_rows')?['body/value'])`) for ~1.2s response latency.
* **Hallucination Guardrails:** Disabled public web search so all compliance and SLA answers remain strictly grounded in verified internal corporate documentation.

---

## 📸 Live Demo & Execution Trace
[demo-pr-lookup.png](https://github.com/attaullah-architect/d365-powerplatform-copilot-procurement/blob/115e9e0b347801baeedd0a1838fbff66a41eb758/demo-pr-lookup.png)
* **End-to-End Query:** User asks *"What is the status of PR-101 and who is the approver?"* → Agent extracts `PR-101`, invokes `Get-PR-Details`, and returns `Pending Manager Approval` / `Ahmed Al-Mansoori`.

---

## 🚀 Roadmap & Upcoming Enhancements
- [x] **Phase 1:** Copilot Studio RAG Knowledge Grounding & Live Dataverse OData Lookup
- [ ] **Phase 2:** Event-Driven PR Approval Escalation & Immutable Audit Trail (`PR Audit Log`)
- [ ] **Phase 3:** Unpacked Power Platform Solution Source Code (`src/`) & ALM Deployment Pipeline
