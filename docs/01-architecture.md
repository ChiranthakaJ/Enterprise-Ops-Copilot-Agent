# 01 — Architecture & Sequence Flow

## High-Level Architecture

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

    subgraph Client["CLIENT & IDENTITY LAYER"]
        U["<b>End User</b><br/>Microsoft Entra ID Token"]:::bodyCard
        CS["<b>Enterprise Ops Agent</b><br/>Microsoft Copilot Studio"]:::headerCard
    end

    subgraph Knowledge["SHAREPOINT ONLINE KNOWLEDGE STORES"]
        SPO_PUB[("<b>Public IT HR Policies</b><br/>SOP-IT-204 | SOP-HR-112<br/><i>Read: All Users</i>")]:::storeCard
        SPO_RES[("<b>Restricted HR Executive</b><br/>Comp Bands | Project Falcon<br/><i>Read: Admins Only</i>")]:::storeCard
    end

    subgraph Automation["POWER AUTOMATE AGENT FLOWS"]
        F1["<b>OPS Create Service Request</b><br/>Create Ticket + Set Flag"]:::bodyCard
        F2["<b>OPS Check Ticket Status</b><br/>Lookup by ID / RequesterUPN"]:::bodyCard
        F3["<b>OPS Approval Routing</b><br/>Conditional Manager Approval"]:::bodyCard
    end

    subgraph Data["MICROSOFT DATAVERSE"]
        DV[("<b>Service Request Table</b><br/>TicketNumber | Priority | Status")]:::storeCard
    end

    U -->|"Authenticated Session"| CS
    CS -->|"Delegated User Token"| SPO_PUB
    CS -->|"Delegated Token (RBAC)"| SPO_RES
    CS -->|"Tool Call"| F1
    CS -->|"Tool Call"| F2
    F1 --> DV
    F2 --> DV
    DV -->|"ApprovalRequired = Yes"| F3

    style Client fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Knowledge fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Automation fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Data fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24

