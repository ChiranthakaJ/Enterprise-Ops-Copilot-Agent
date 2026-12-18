# 06 — Deployment, Solution Packaging & Known Issues

This document covers the packaging, hygiene, and deployment procedure for the **Enterprise Ops Agent** (`Sand PL-200`), along with known tenant/platform constraints encountered during development and the roadmap for rolling out the agent to **Microsoft Teams**.

---

## 1. Solution Lifecycle & Deployment Flow

The diagram below illustrates the clean unmanaged solution export path from the development environment (`Sand PL-200`) and the target governance path for future **Microsoft Teams** deployment.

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
    classDef storeCard fill:#FFFFFF,stroke:#2B5B45,stroke-width:2px,color:#1B2E24
    classDef denyCard fill:#F4F8F6,stroke:#6B9080,stroke-width:1.5px,stroke-dasharray: 5 5,color:#354F52

    subgraph Dev["DEV ENVIRONMENT (Sand PL-200)"]
        CLEAN["<b>Pre-Export Cleanup</b><br/>Remove duplicate flows<br/>Remove unused Teams trigger"]:::bodyCard
        EXP["<b>Unmanaged Solution Export</b><br/>EnterpriseOpsAgent_unmanaged.zip"]:::headerCard
    end

    subgraph Repo["SOURCE CONTROL (GitHub)"]
        GH[("<b>Sanitized Artifact</b><br/>solutions/ + docs/*.md<br/>No tenant secrets")]:::storeCard
    end

    subgraph Target["FUTURE TEAMS ROLLOUT"]
        DLP["<b>Governance Review</b><br/>Power Platform DLP &<br/>Teams Admin Center Policies"]:::denyCard
        TEAMS["<b>Microsoft Teams Catalog</b><br/>App Manifest (.zip) Deployment"]:::bodyCard
    end

    CLEAN --> EXP
    EXP --> GH
    EXP -.->|"Post-DLP Sign-off"| DLP
    DLP -.-> TEAMS

    style Dev fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Repo fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Target fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
```

---

## 2. Exported Solution Inventory & Hygiene Checklist

Prior to exporting **`EnterpriseOpsAgent_unmanaged.zip`** from **`Sand PL-200`**, the solution was audited to ensure only active production objects were packaged:

| Component Type | Count | Active Components Included |
| --- | --- | --- |
| **Agents** | 1 | `Enterprise Ops Agent` |
| **Cloud Flows** | 3 | `OPS Create Service Request`, `OPS Check Ticket Status`, `OPS Approval Routing` |
| **Tables** | 1 | `Service Request` |
| **Choices** | 3 | Category, Priority, and TicketStatus choice sets |
| **Connection References** | 4 | Dataverse, SharePoint, and approval routing bindings |

### Pre-Export Cleanup Actions Completed

* **Duplicate Flow Removal:** Removed two stale duplicate entries (`OPS Check Ticket Status` and `OPS Create Service Request`, last modified 3 days prior) using **Remove from this solution** after confirming no active dependencies pointed to them.
* **Unused Trigger Removal:** Removed the inactive Microsoft Teams **`@mentioned`** trigger from the agent **Build** panel so the published definition stays clean.
* **Permission Verification:** Confirmed the unprivileged test account (`ChiranJay@fourthar.onmicrosoft.com`) remains strictly at **`Can use`** (no maker/edit privileges).

---

## 3. Known Issues & Workarounds

### Issue 1: Microsoft Teams `@mentioned` Event Trigger Blocked

* **Symptom:** Attempting to save the Teams **`@mentioned in a chat or channel`** event trigger in the new **Microsoft Copilot harness** failed with a webhook/environment block (`Can't save this trigger`), preventing generation of the `Copy link to use` share URL.
* **Root Cause:** Tenant/environment webhook restrictions or Power Platform Data Loss Prevention (DLP) policies governing Teams connector event triggers.
* **Workaround Used:** Verified delegated SharePoint security trimming directly inside the Copilot Studio **Preview** pane signed in as the unprivileged test user (`ChiranJay@fourthar.onmicrosoft.com`), then removed the unused trigger prior to solution export.

### Issue 2: Harness Dependency on Event Triggers for Direct Share Links

* **Symptom:** In the `Microsoft Copilot` harness, the direct end-user share link option remains gated until an event trigger is configured.
* **Mitigation:** Documented the Preview-pane verification methodology with timestamped screenshots in [`05-security-trimming-proof.md`](./05-security-trimming-proof.md).

---

## 4. Roadmap for Future Microsoft Teams Rollout

When promoting **`Enterprise Ops Agent`** from `Sand PL-200` to broader **Microsoft Teams** adoption:

1. **Review Power Platform DLP Policies:** Confirm the **Microsoft Teams**, **SharePoint Online**, and **Microsoft Dataverse** connectors reside in the same **Business** data group so webhook triggers can be saved cleanly.
2. **Verify Teams Admin Center App Policies:** Ensure custom Copilot Studio app uploads and permission policies allow the target pilot group to install the agent.
3. **Package & Publish App Manifest:** Download the Teams app package (`manifest.json`, `color.png`, `outline.png`) from Copilot Studio and submit it to the organizational app catalog in the **Teams Admin Center**.
4. **Re-Run Delegated RBAC Validation in Teams:** Repeat the Public (`SOP-IT-204` / `SOP-HR-112`) and Restricted (`Restricted HR Executive`) test prompts inside a Teams chat as an unprivileged user to confirm identical security-trimming behavior end-to-end.