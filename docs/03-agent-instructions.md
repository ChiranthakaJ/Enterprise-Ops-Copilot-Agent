# 03 — Agent Instructions & Guardrail Design

This document captures the system instructions, operational guardrails, and intent-routing rules configured for the **Enterprise Ops Agent** inside **Microsoft Copilot Studio** (`Sand PL-200`).

---

## 1. Intent Routing & Guardrail Flow

The diagram below shows how the agent evaluates each incoming prompt under the user's delegated **Microsoft Entra ID** identity before choosing between grounded SharePoint retrieval, safe refusal, or Power Automate Agent Flow execution.

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'fontFamily': 'Segoe UI, Inter, sans-serif',
    'fontSize': '13px',
    'background': '#F4F8F6',
    'primaryColor': '#FFFFFF',
    'primaryTextColor': '#1B2E24',
    'primaryBorderColor': '#6B9080',
    'lineColor': '#2B5B45',
    'secondaryColor': '#E8F0EB',
    'tertiaryColor': '#DCEAE2',
    'edgeLabelBackground': '#F4F8F6'
  }
}}%%
flowchart TB
    classDef headerCard fill:#2B5B45,stroke:#2B5B45,color:#FFFFFF,font-weight:bold
    classDef bodyCard fill:#FFFFFF,stroke:#6B9080,stroke-width:1.5px,color:#1B2E24
    classDef denyCard fill:#F4F8F6,stroke:#6B9080,stroke-width:1.5px,stroke-dasharray: 5 5,color:#354F52

    subgraph Entry["USER PROMPT EVALUATION"]
        IN["<b>Incoming Message</b><br/>Signed-in Entra ID Context"]:::bodyCard
        ROUTER["<b>Enterprise Ops Agent</b><br/>System Instructions & Guardrails"]:::headerCard
    end

    subgraph PolicyPath["RULE 1: POLICY QUESTIONS"]
        SPO["<b>Search Authorized SharePoint</b><br/>Public IT HR Policies | Restricted HR Executive"]:::bodyCard
        PASS["<b>Grounded Answer + Citations</b><br/>SOP-IT-204 | SOP-HR-112"]:::bodyCard
        DENY["<b>Safe Refusal (Zero Leakage)</b><br/>No Fabrication • No Bypass"]:::denyCard
    end

    subgraph ActionPath["RULES 2 & 3: SERVICE REQUEST ACTIONS"]
        CREATE["<b>OPS Create Service Request</b><br/>Collect Category, Priority, Summary,<br/>Justification, EstimatedCost, RequesterUPN"]:::bodyCard
        STATUS["<b>OPS Check Ticket Status</b><br/>Lookup by TicketNumber or RequesterUPN"]:::bodyCard
    end

    IN --> ROUTER
    ROUTER -->|"Policy / Knowledge Query"| SPO
    SPO -->|"Documents Returned"| PASS
    SPO -.->|"0 Results / Access Denied"| DENY
    ROUTER -->|"Create Ticket Intent"| CREATE
    ROUTER -->|"Check Status Intent"| STATUS

    style Entry fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style PolicyPath fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style ActionPath fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
