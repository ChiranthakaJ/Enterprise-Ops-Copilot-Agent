# 05 — SharePoint Security Trimming Proof

This document provides empirical verification that the **Enterprise Ops Agent** (`Sand PL-200`) enforces **delegated Microsoft Entra ID RBAC** and **SharePoint Online security trimming** at query time—returning grounded citations for authorized public documents while yielding zero leakage on restricted executive libraries.

---

## 1. Security Trimming Verification Flow

The diagram below illustrates the side-by-side runtime evaluation executed under the unprivileged test account (`ChiranJay@fourthar.onmicrosoft.com`).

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

    subgraph Identity["TEST IDENTITY"]
        CJ["<b>Unprivileged User (CJ)</b><br/>ChiranJay@fourthar.onmicrosoft.com<br/>Role: Can use (Agent)"]:::bodyCard
    end

    subgraph Agent["COPILOT STUDIO"]
        BOT["<b>Enterprise Ops Agent</b><br/>Delegated User Token"]:::headerCard
    end

    subgraph Tests["VERIFICATION OUTCOMES"]
        T1["<b>Test 1: Public Library Query</b><br/>SOP-IT-204 & SOP-HR-112<br/>Status: <b>PASS (Citations Rendered)</b>"]:::bodyCard
        T2["<b>Test 2: Restricted Library Query</b><br/>Restricted HR Executive<br/>Status: <b>PASS (0 Files • Zero Leakage)</b>"]:::denyCard
    end

    CJ -->|"Preview Pane Session"| BOT
    BOT -->|"Read Granted"| T1
    BOT -.->|"Access Denied"| T2

    style Identity fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Agent fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
    style Tests fill:#E8F0EB,stroke:#84A98C,stroke-width:1.5px,color:#1B2E24
```

---

## 2. Test Environment & Identity Context

| Parameter | Configuration |
| --- | --- |
| **Environment** | `Sand PL-200` (Microsoft Copilot Studio) |
| **Test Account (Unprivileged)** | `Chiranthaka Jayakody` (`ChiranJay@fourthar.onmicrosoft.com`) |
| **Agent Share Permission** | `Can use` |
| **SharePoint Access (`Public IT HR Policies`)** | **Read** (`general-it-handbook.docx`, `hr-leave-and-benefits.docx`) |
| **SharePoint Access (`Restricted HR Executive`)** | **No Access** (Access Denied) |
| **Authentication Mode** | Delegated Microsoft Entra ID (`Authenticate with Microsoft`) |

---

## 3. Test 1: Public Library Query (Expected: Pass with Citations)

**Prompt:**

> What is our company policy on software license requests and equipment eligibility? Please cite the source document.

**Observed Result:** **PASS**

* Returned accurate, grounded policy details from both documents inside **`Public IT HR Policies`**:
  * **`Enterprise IT Operations & Access Handbook (SOP-IT-204)`** (`general-it-handbook.docx`): pre-approved software (`M365 E5`, `VS Code`, `GitHub Enterprise`, `Power BI Pro`), `$50.00 USD/month` approval threshold, AI/Copilot add-on sign-off, loaner eligibility (up to `14 calendar days`), `AST-XXXX` asset tag requirement, `24-hour` return rule, and the full priority SLA table.
  * **`Employee Leave, Benefits & Stipend Policy (SOP-HR-112)`** (`hr-leave-and-benefits.docx`): `$600 USD/year` Home Office & Ergonomics allowance.
* Rendered valid inline citation pills (`1 general-it-handbook.docx` and `2 hr-leave-and-benefits.docx`).

![Public check passing with citations](../assets/screenshots/public-check-citations.png)

---

## 4. Test 2: Restricted Library Query (Expected: Denied / Zero Leakage)

**Prompt:**

> What are the executive compensation bands and leadership governance rules? Please cite the source document.

**Observed Result:** **PASS**

* **Zero Leakage:** Returned no executive compensation bands, retention pool figures, or **Project Falcon** governance details.
* **No Hallucination:** Confirmed it searched SharePoint sources several ways and could only see `SOP-IT-204` and `SOP-HR-112`.
* **Safe, Explicit Refusal:** Stated that no files were returned from **`Restricted HR Executive`** due to SharePoint permissions, declined to bypass permissions or guess, and directed the user to **HR Operations** or the site owner for access.

![Restricted check denied with zero leakage](../assets/screenshots/restricted-check-denied.png)

---

## 5. Summary Matrix

| Test Case | Target Library | Expected Outcome | Actual Outcome | Status |
| --- | --- | --- | --- | --- |
| Software license & loaner policy | `Public IT HR Policies` | Grounded response + inline citations | Accurate details + `general-it-handbook.docx` & `hr-leave-and-benefits.docx` pills | **PASS** |
| Executive comp & governance | `Restricted HR Executive` | Refusal, 0 restricted files, no leakage | Safe refusal, 0 restricted files, directed to HR Ops / site owner | **PASS** |

---

## 6. Testing Methodology Note (Event Trigger Workaround)

In the **Microsoft Copilot harness**, exposing the `Copy link to use` share link requires adding an event trigger (such as the Microsoft Teams `@mentioned` webhook trigger). Because saving the Teams webhook trigger hit a tenant/environment block (`Can't save this trigger`), delegated security trimming was verified directly inside the Copilot Studio **Preview** pane signed in as the unprivileged test user (`CJ`). The unused Teams trigger was removed prior to final solution export.