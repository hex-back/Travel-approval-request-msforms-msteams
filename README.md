# ✈️ Travel Request – 3-Stage Sequential Approval (Power Automate)

A production-grade Microsoft Power Automate flow that automates the full lifecycle of a corporate travel request — from form submission to a Teams notification — through a strictly sequential 3-stage approval chain.

---

## 📌 Overview

| Item | Detail |
|---|---|
| **Platform** | Microsoft Power Automate (Cloud Flow) |
| **Trigger** | Microsoft Forms submission |
| **Approval Pattern** | Sequential (Stage 1 → 2 → 3, any rejection short-circuits) |
| **Data Store** | SharePoint Online List |
| **Notifications** | Microsoft Teams (Flow bot DM) |
| **File Handling** | OneDrive → SharePoint attachments forwarded to approvers |

---

## 🔄 Flow Architecture

```
[Microsoft Forms Submission]
        │
        ▼
[Get Response Details]
        │
        ▼
[Create SharePoint List Item]  ←── Status: "Pending"
        │
        ▼
[Loop: Copy OneDrive Attachments → SharePoint]
        │
        ▼
[Loop: Build Attachment Array for Approvers]
        │
        ▼
[Initialize Variables]
(Decisions, Comments, Names, Emails x3)
        │
        ▼
┌─────────────────────────────────────┐
│         APPROVAL STAGE 1            │
│  Assigned To: submitter's manager   │
│  (pulled from form response)        │
└──────────────┬──────────────────────┘
               │
        Approve?
       /        \
     YES         NO ──► FinalStatus = "Rejected" ──► END
      │
      ▼
┌─────────────────────────────────────┐
│         APPROVAL STAGE 2            │
│  Assigned To: Approver2Email var    │
│  Includes: Stage 1 comment          │
└──────────────┬──────────────────────┘
               │
        Approve?
       /        \
     YES         NO ──► FinalStatus = "Rejected" ──► END
      │
      ▼
┌─────────────────────────────────────┐
│    APPROVAL STAGE 3 (FINAL)         │
│  Assigned To: Approver3Email var    │
│  Includes: Stage 1 & 2 comments     │
└──────────────┬──────────────────────┘
               │
        Approve?
       /        \
     YES         NO
      │           │
      ▼           ▼
  "Approved"  "Rejected"
      │           │
      └─────┬─────┘
            ▼
[PATCH SharePoint Item — Final Status + Full Audit Trail]
            │
            ▼
[Teams DM to Requester — Full Approval Trail Summary]
```

---

## 🗂️ Repository Structure

```
📁 travel-approval-flow/
├── flow-definition.json     # Sanitized Power Automate flow definition
├── README.md                # This file
└── docs/
    └── setup-guide.md       # Step-by-step configuration instructions
```

---

## ⚙️ Configuration (Placeholders to Replace)

Before importing this flow, replace all placeholders in `flow-definition.json`:

### 🔷 Tenant & Identity
| Placeholder | Description |
|---|---|
| `YOUR_TENANT_ID` | Azure AD Tenant ID |
| `YOUR_AAD_USER_ID` | Object ID of the flow creator/owner |
| `YOUR_FLOW_ID` | Unique GUID for the flow (auto-assigned on import) |

### 🔷 Microsoft Forms
| Placeholder | Description |
|---|---|
| `YOUR_MICROSOFT_FORMS_ID` | The ID from your Form's URL |

### 🔷 SharePoint
| Placeholder | Description |
|---|---|
| `YOUR_TENANT` | Your SharePoint tenant subdomain (e.g. `contoso`) |
| `YOUR_SITE` | SharePoint site name (e.g. `automation`) |
| `YOUR_SHAREPOINT_LIST_ID` | GUID of the target SharePoint list |

### 🔷 Form Field IDs
| Placeholder | Description |
|---|---|
| `YOUR_TITLE_FIELD_ID` | Forms response field ID for request title |
| `YOUR_REASON_FIELD_ID` | Forms response field ID for travel reason |
| `YOUR_ASSIGNTO_FIELD_ID` | Forms response field ID for Approver 1 |
| `YOUR_DESTINATION_FIELD_ID` | Forms response field ID for destination |
| `YOUR_STARTDATE_FIELD_ID` | Forms response field ID for travel start date |
| `YOUR_ENDDATE_FIELD_ID` | Forms response field ID for travel end date |
| `YOUR_AIRFARE_FIELD_ID` | Forms response field ID for airfare estimate |
| `YOUR_HOTEL_FIELD_ID` | Forms response field ID for hotel cost estimate |
| `YOUR_HOTEL_NAME_FIELD_ID` | Forms response field ID for hotel name |
| `YOUR_ATTACHMENT_FIELD_ID` | Forms response field ID for file attachments |

> 💡 **How to find Form Field IDs:** Open your Form in edit mode → right-click a question → Inspect Element. The field ID appears as the `id` attribute (e.g. `r2eaf811d6...`).

### 🔷 Approvers
| Placeholder | Description |
|---|---|
| `APPROVER2_EMAIL@YOUR_DOMAIN.com` | Email address for Stage 2 approver |
| `APPROVER3_EMAIL@YOUR_DOMAIN.com` | Email address for Stage 3 approver |

> ℹ️ Approver 1 is dynamic — pulled from the form submission itself.

### 🔷 Connections
| Placeholder | Description |
|---|---|
| `YOUR_CONN_ID_1` through `YOUR_CONN_ID_7` | Power Automate connection GUIDs (auto-assigned when you authorize connectors) |

---

## 🚀 How to Import

1. Go to [make.powerautomate.com](https://make.powerautomate.com)
2. **My Flows → Import → Import Package (Legacy)**
3. Upload the `.json` (wrap it in a `.zip` if required by your tenant)
4. Map each connector to your authorized connections
5. Replace all `YOUR_*` placeholders with your actual values
6. Save and test with a form submission

---

## 🧩 Connectors Used

| Connector | Purpose |
|---|---|
| Microsoft Forms | Trigger + fetch response details |
| SharePoint Online | Create list item, manage attachments, PATCH final status |
| OneDrive for Business | Read uploaded files from Forms |
| Approvals | Send and wait for each stage decision |
| Microsoft Teams | Send final summary DM to requester |

---

## ✅ Key Features

- **Sequential gate logic** — Stage 2 only runs if Stage 1 approves; Stage 3 only runs if Stage 2 approves
- **Short-circuit rejection** — any rejection immediately sets `FinalStatus = Rejected` and skips remaining stages
- **Full audit trail** — all approver names, decisions, and comments are written back to SharePoint and surfaced in the Teams notification
- **Attachment forwarding** — files uploaded in the form are copied to SharePoint and attached to every approval request
- **Dynamic Approver 1** — first approver is driven by the form submission, making the flow reusable across departments

---

## 👤 Author

Built as part of a Power Platform automation portfolio.  
Feel free to fork, adapt, and use in your own environment.
