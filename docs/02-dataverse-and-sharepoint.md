# 02 — Dataverse Schema & SharePoint RBAC Architecture

This document defines the data layer and knowledge-source access boundaries for the **Enterprise Ops Agent** (`Sand PL-200`), covering the **Microsoft Dataverse** `Service Request` schema and the **SharePoint Online** document library permission matrix used for delegated security trimming.

---

## 1. SharePoint Online Knowledge Architecture & RBAC Matrix

The agent grounds policy responses across two isolated SharePoint Online document libraries. Because the agent runs under **Microsoft Entra ID delegated authentication**, SharePoint permissions are evaluated at query time using the signed-in user's token rather than an elevated service account.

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
flowchart LR
    classDef headerCard fill:#2B5B45,stroke:#2B5B45,color:#FFFFFF,font-weight:bold
    classDef bodyCard fill:#FFFFFF,stroke:#6B9080,stroke-width:1.5px,color:#1B2E24
    classDef denyCard fill:#F4F8F6,stroke:#6B9080,stroke-width:1.5px,stroke-dasharray: 5 5,color:#354F52

    subgraph Users["MICROSOFT ENTRA ID IDENTITIES"]
        ADMIN["<b>Admin / Maker</b><br/>archangel@fourthar.onmicrosoft.com"]:::bodyCard
        USER["<b>Unprivileged User (CJ)</b><br/>ChiranJay@fourthar.onmicrosoft.com"]:::bodyCard
    end

    subgraph Agent["COPILOT STUDIO"]
        BOT["<b>Enterprise Ops Agent</b><br/>Delegated User Token"]:::headerCard
    end

    subgraph SharePoint["SHAREPOINT ONLINE LIBRARIES"]
        PUB[("<b>Public IT HR Policies</b><br/>SOP-IT-204 | SOP-HR-112")]:::bodyCard
        RES[("<b>Restricted HR Executive</b><br/>Comp Bands | Project Falcon")]:::denyCard
    end

    ADMIN --> BOT
    USER --> BOT
    BOT -->|"Read / Write (Admin)<br/>Read (User)"| PUB
    BOT -->|"Read / Write (Admin)"| RES
    BOT -.->|"Access Denied / 0 Results (User)"| RES

    style Users fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Agent fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style SharePoint fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
