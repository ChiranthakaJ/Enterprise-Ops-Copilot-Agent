# 04 — Workflows, Agent Flows & Approval Routing

This document defines the automation layer for the **Enterprise Ops Agent** (`Sand PL-200`), covering the three active **Power Automate** cloud flows packaged inside the unmanaged solution: **`OPS Create Service Request`**, **`OPS Check Ticket Status`**, and **`OPS Approval Routing`**.

---

## 1. End-to-End Orchestration & Approval Flow

The diagram below illustrates how **Microsoft Copilot Studio** invokes the two interactive Agent Flows synchronously and how **Microsoft Dataverse** triggers asynchronous manager approval routing when a request requires sign-off (such as paid SaaS licenses exceeding `$50.00 USD/month` under `SOP-IT-204`).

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
    classDef storeCard fill:#FFFFFF,stroke:#2B5B45,stroke-width:2px,color:#1B2E24

    subgraph Agent["COPILOT STUDIO ACTION LAYER"]
        CS["<b>Enterprise Ops Agent</b><br/>Tool Orchestrator"]:::headerCard
    end

    subgraph SyncFlows["SYNCHRONOUS AGENT FLOWS"]
        F1["<b>OPS Create Service Request</b><br/>Validate inputs • Set ApprovalRequired • Insert row"]:::bodyCard
        F2["<b>OPS Check Ticket Status</b><br/>Query by TicketNumber or RequesterUPN"]:::bodyCard
    end

    subgraph Data["MICROSOFT DATAVERSE"]
        DV[("<b>Service Request Table</b><br/>TicketNumber | TicketStatus | ApprovalRequired")]:::storeCard
    end

    subgraph AsyncFlow["ASYNCHRONOUS APPROVAL ROUTING"]
        F3["<b>OPS Approval Routing</b><br/>Trigger: Row Added (ApprovalRequired = Yes)<br/>Send Adaptive Card • Update TicketStatus"]:::bodyCard
        MGR["<b>Manager / Approver</b><br/>Approve or Reject via Teams / Email"]:::bodyCard
    end

    CS -->|"Create Ticket Tool Call"| F1
    CS -->|"Check Status Tool Call"| F2
    F1 -->|"Create record"| DV
    F1 -.->|"Return TicketNumber, TicketStatus, ApprovalRequired"| CS
    F2 -->|"Filter Dataverse rows"| DV
    F2 -.->|"Return current status"| CS
    DV -->|"ApprovalRequired = Yes"| F3
    F3 -->|"Approval Card"| MGR
    MGR -->|"Decision"| F3
    F3 -->|"Update TicketStatus"| DV

    style Agent fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style SyncFlows fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Data fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style AsyncFlow fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
