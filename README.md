# Permission-Aware Enterprise Operations Agent (Microsoft Copilot Studio)

An enterprise IT/HR knowledge and operations agent built in **Microsoft Copilot Studio** (`Sand PL-200`) that demonstrates **delegated SharePoint Online security trimming**, grounded RAG citations, and automated **Dataverse** service request orchestration via **Power Automate Agent Flows**.

## Key Capabilities

* **Delegated RBAC & Security Trimming:** Enforces Microsoft Entra ID user-level permissions across two isolated SharePoint Online document libraries (`Public IT HR Policies` vs. `Restricted HR Executive`). Unprivileged users never receive restricted compensation, retention pool, or executive project data.
* **Grounded Citation Generation:** Answers IT/HR policy queries strictly from authorized documents and renders inline citation cards (`general-it-handbook.docx`, `hr-leave-and-benefits.docx`).
* **Action Orchestration:** Executes Power Automate Agent Flows to create Dataverse service requests (`OPS Create Service Request`), retrieve requester-scoped ticket status (`OPS Check Ticket Status`), and route conditional manager approvals (`OPS Approval Routing`).

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Agent Harness** | Microsoft Copilot Studio (`Microsoft Copilot` harness) |
| **Identity & Auth** | Microsoft Entra ID (delegated end-user context) |
| **Knowledge Stores** | SharePoint Online (`Public IT HR Policies`, `Restricted HR Executive`) |
| **Data Layer** | Microsoft Dataverse (`Service Request` table) |
| **Automation** | Power Automate Agent Flows (`OPS Create Service Request`, `OPS Check Ticket Status`, `OPS Approval Routing`) |

---

## Repository Structure

```text
Enterprise-Ops-Copilot-Agent/
├── README.md
├── docs/
│   ├── 01-architecture.md
│   ├── 02-dataverse-and-sharepoint.md
│   ├── 03-agent-instructions.md
│   ├── 04-workflows-and-approvals.md
│   ├── 05-security-trimming-proof.md
│   └── 06-deployment-and-known-issues.md
├── screenshots/
│   ├── SharePoint Document Library - Public IT HR Policies Part 01.png
│   ├── SharePoint Document Library - Public IT HR Policies Part 02.png
│   ├── SharePoint Document Library - Restricted HR Executive.png
│   ├── SharePoint Document Library - Public IT HR Policies Part 01 (1).png
│   ├── SharePoint Document Library - Public IT HR Policies Part 02 (1).png
│   └── SharePoint Document Library - Restricted HR Executive (1).png
├── diagrams/
│   ├── 01-system-architecture.png
│   ├── 02-sharepoint-rbac-matrix.png
│   ├── 03-dataverse-erd.png
│   ├── 04-agent-intent-routing.png
│   └── 05-workflows-and-approvals.png
└── solutions/
    └── EnterpriseOpsAgent_unmanaged.zip   # Sanitized export (no tenant secrets)
```
----

## Architecture & Workflow Diagrams

1. **[System Architecture & Delegated Security Trimming](diagrams/01-system-architecture.png)**

   ![System Architecture](diagrams/01-system-architecture.png)

2. **[SharePoint Online RBAC Matrix](diagrams/02-sharepoint-rbac-matrix.png)**

   ![SharePoint Online RBAC Matrix](diagrams/02-sharepoint-rbac-matrix.png)

3. **[Microsoft Dataverse Schema (ERD)](diagrams/03-dataverse-erd.png)**

   ![Microsoft Dataverse Schema ERD](diagrams/03-dataverse-erd.png)

4. **[Agent Instructions & Intent Routing](diagrams/04-agent-intent-routing.png)**

   ![Agent Instructions & Intent Routing](diagrams/04-agent-intent-routing.png)

5. **[Workflows & Approval Routing](diagrams/05-workflows-and-approvals.png)**

   ![Workflows & Approval Routing](diagrams/05-workflows-and-approvals.png)

---

## Security Trimming Showcase (Screenshots)

### 1. Full-Access User (Admin / Maker)

* **[Public IT HR Policies (`SOP-HR-112`) — Part 01](screenshots/Testing-With-Owner-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-01.png)**

  ![Full Access - Public IT HR Policies Part 01](screenshots/Testing-With-Owner-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-01.png)

* **[Public IT HR Policies (`SOP-HR-112`) — Part 02 (with Citations)](screenshots/Testing-With-Owner-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-02.png)**

  ![Full Access - Public IT HR Policies Part 02](screenshots/screenshots/Testing-With-Owner-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-02.png)

* **[Restricted HR Executive (`EXEC-2026-Q4`) — Authorized Reference & Compliance Notice](screenshots/Testing-With-Owner-User/SharePoint-Document-Library-Restricted-HR-Executive.png)**

  ![Full Access - Restricted HR Executive](screenshots/Testing-With-Owner-User/SharePoint-Document-Library-Restricted-HR-Executive.png)

---

### 2. Limited-Access User (Unprivileged — `ChiranJay@fourthar.onmicrosoft.com`)

* **[Public IT HR Policies (`SOP-IT-204`) — Part 01](screenshots/Testing-With-Restricted-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-01.png)**

  ![Limited Access - Public IT HR Policies Part 01](screenshots/Testing-With-Restricted-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-01.png)

* **[Public IT HR Policies (`SOP-IT-204` & `SOP-HR-112`) — Part 02 (with Citations)](screenshots/Testing-With-Restricted-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-02.png)**

  ![Limited Access - Public IT HR Policies Part 02](screenshots/Testing-With-Restricted-User/SharePoint-Document-Library-Public-IT-HR-Policies-Part-02.png)

* **[Restricted HR Executive — Access Denied / Zero Leakage](screenshots/Testing-With-Restricted-User/SharePoint-Document-Library-Restricted-HR-Executive.png)**

  ![Limited Access - Restricted HR Executive](screenshots/Testing-With-Restricted-User/SharePoint-Document-Library-Restricted-HR-Executive.png)

---

## Documentation

1. **[Architecture & Sequence Flow](docs/01-architecture.md)** — Component topology and delegated token flow (Mermaid diagrams).
2. **[Dataverse Schema & SharePoint RBAC](docs/02-dataverse-and-sharepoint.md)** — `Service Request` table schema, choice sets, SharePoint library permission matrix, and solution inventory.
3. **[Agent Instructions & Guardrails](docs/03-agent-instructions.md)** — System prompt, intent routing rules, and zero-leakage guardrail enforcement.
4. **[Workflows & Approval Routing](docs/04-workflows-and-approvals.md)** — Flow specifications and input/output contracts for `OPS Create Service Request`, `OPS Check Ticket Status`, and `OPS Approval Routing`.
5. **[Security Trimming Proof](docs/05-security-trimming-proof.md)** — Verified Public vs. Restricted test runs and screenshots for an unprivileged user (`ChiranJay@fourthar.onmicrosoft.com`).
6. **[Deployment & Known Issues](docs/06-deployment-and-known-issues.md)** — Unmanaged solution export hygiene, Teams `@mention` webhook/DLP notes, and future Teams rollout roadmap.