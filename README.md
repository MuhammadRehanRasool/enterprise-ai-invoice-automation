# Enterprise AI Invoice & Expense Automation

**Touchless Accounts Payable on n8n.** Invoices and receipts arrive in your inbox. Each one is read, validated against finance controls, routed for approval when needed and posted to your ledger, usually without anyone keying data in by hand.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-Mistral%20Document%20AI-FF7000)
![LLM](https://img.shields.io/badge/LLM-Gemini%202.5%20Pro-4285F4?logo=googlegemini&logoColor=white)
![Sheets](https://img.shields.io/badge/Ledger-Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Slack](https://img.shields.io/badge/Alerts-Slack-4A154B?logo=slack&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

> **Public template.** This is a public re-implementation built as a reusable n8n template. It is not any client's production workflow and contains no client data. No accuracy benchmark is published for it; test it on your own documents.

## What it does

Finance teams still re-type invoice data from PDFs into spreadsheets and ERPs. The work is slow, error-prone and costly to scale. Duplicate payments and missed early-payment discounts slip through because no one has time to check every document.

This workflow replaces that manual loop with a **six-stage, auditable pipeline**:

| Stage | What happens | Business control |
|---|---|---|
| **① Intake & Archive** | Watches a dedicated AP inbox, splits attachments and accepts PDFs and receipt photos | Every original is archived in Google Drive |
| **② OCR** | Mistral Document AI converts every page to structured Markdown, tables included | Automatic retries on transient API failures |
| **③ AI Extraction** | Gemini 2.5 Pro (temperature 0) returns a record **locked to a strict JSON schema** | No free-text output; missing data becomes `null` and is never invented |
| **④ Validation** | Required fields, line-item → subtotal → total reconciliation, date checks, confidence gate | Bad data never reaches the ledger silently |
| **⑤ Exceptions & Approval** | Duplicates blocked, exceptions emailed to AP, high-value invoices approved in Slack with one click | Segregation of duties and duplicate-payment prevention |
| **⑥ Ledger & Alerts** | Idempotent upsert of invoice header and line items to Google Sheets, Slack status, Gmail label | Full audit trail: who, what, when, plus a link to the original |

### Extracted data model

| Group | Fields |
|---|---|
| **Vendor** | Name · **Tax ID** (VAT / EIN / GSTIN / ABN) · Address · Email |
| **Invoice** | **Invoice #** · Invoice date · Due date · PO # · Currency (ISO 4217) · Payment terms |
| **Line items** | Description · SKU · Quantity · Unit price · Tax rate · Line total |
| **Totals** | **Subtotal** · Tax · Shipping · Discount · **Total** |
| **Classification** | GL expense category (12-category enum) · Document type · AI confidence · Warnings |

---

## Architecture

```mermaid
flowchart LR
    subgraph S1["① Intake & Archive"]
        A["📥 Gmail AP Inbox<br/>(trigger)"] --> B["⚙️ Config<br/>Pipeline Settings"]
        B --> C["✂️ Split Attachments"]
        C --> D{"PDF / Image?"}
        D -- yes --> E["🗄️ Archive Original<br/>Google Drive"]
    end

    subgraph S2["② OCR"]
        E --> F["⬆️ Upload to Mistral"]
        F --> G["🔗 Signed URL"]
        G --> H["🔍 Mistral Document AI<br/>all pages → Markdown"]
    end

    subgraph S3["③ AI Extraction"]
        H --> I["🤖 Gemini 2.5 Pro<br/>temperature 0"]
        J["📐 Strict JSON Schema<br/>Output Parser"] -.-> I
    end

    subgraph S4["④ Validation & Controls"]
        I --> K["✅ Business Rules<br/>required fields · reconciliation<br/>dates · confidence · duplicates"]
        K --> L{"Decision"}
    end

    subgraph S5["⑤ Exceptions & Approval"]
        L -- Duplicate --> M["🚨 Slack: Duplicate Blocked"]
        L -- Needs Review --> N["📧 Email AP Review Queue"]
        L -- "Total ≥ threshold" --> O["💰 Slack Approve / Reject"]
    end

    subgraph S6["⑥ Ledger & Notifications"]
        P["🧾 Prepare Ledger Record"]
        L -- Auto-Approved --> P
        L -- Needs Review --> P
        O --> P
        P --> Q["📊 Sheets: Invoices<br/>(upsert on invoice_key)"]
        P --> R["📊 Sheets: Line_Items<br/>(upsert on line_id)"]
        P --> S["💬 Slack Status Update"]
        P --> T["🏷️ Label Email Processed"]
        M --> T
    end
```

### Decision logic

| Decision | Condition | Outcome |
|---|---|---|
| `DUPLICATE` | Vendor + invoice # already processed | Slack alert, no ledger entry, email labelled |
| `NEEDS_REVIEW` | Any validation issue (missing field, totals don't reconcile, low confidence, credit note…) | Ledger row with status `NEEDS_REVIEW`, email to AP with the issue list |
| `APPROVAL_REQUIRED` | Clean extraction **and** total ≥ `approvalThreshold` | Slack Approve/Reject buttons (48 h window) → `APPROVED` / `REJECTED` / `APPROVAL_TIMEOUT` |
| `AUTO_APPROVED` | Clean extraction below threshold | Posted straight to the ledger as `APPROVED` |

---

## Repository Structure

```
├── workflows/
│   └── invoice_processing_pipeline.json   # Import this into n8n
├── .env.example                           # Reference config & credential checklist
├── .gitignore
└── README.md
```

---

## Setup & n8n Import

**Quick start:** import `workflows/invoice_processing_pipeline.json` into n8n, attach the six credentials, fill in `Config · Pipeline Settings`, send a test invoice to the inbox, then activate.

<details>
<summary><b>Full setup, step by step</b></summary>

### Prerequisites

- n8n **1.90+** (self-hosted or n8n Cloud). The instance must be reachable over HTTPS for the Slack approval buttons.
- Google Workspace account (Gmail, Drive, Sheets)
- [Mistral API key](https://console.mistral.ai/) (OCR)
- [Google Gemini API key](https://aistudio.google.com/app/apikey)
- Slack workspace with a bot token (`chat:write`, `channels:read`)

### Step 1: Prepare Google Workspace

1. **Gmail:** create the label `ai-invoice-processed`. Copy its label ID (open n8n → Gmail node → *Get Many Labels*, or use the Gmail API explorer).
2. **Drive:** create a folder such as `AP / Invoice Archive`. Copy the folder ID from its URL.
3. **Sheets:** create a spreadsheet with two tabs and these header rows:

   **`Invoices`**
   ```
   invoice_key | status | vendor_name | vendor_tax_id | invoice_number | invoice_date | due_date | po_number | currency | subtotal | tax_total | shipping_total | discount_total | total | expense_category | document_type | confidence | line_item_count | issues_text | warnings_text | drive_link | file_name | processed_at | execution_id | email_message_id
   ```

   **`Line_Items`**
   ```
   line_id | invoice_key | invoice_number | vendor_name | line_number | sku | description | quantity | unit_price | tax_rate | line_total | currency | expense_category
   ```

### Step 2: Import the workflow

1. In n8n, open **Workflows → Add workflow → ⋯ menu → Import from File**.
2. Select `workflows/invoice_processing_pipeline.json`.
3. The workflow opens as **Enterprise AI Invoice & Expense Automation** (inactive).

### Step 3: Create credentials

Create these credentials and select them on the matching nodes (names are pre-filled as placeholders):

| Credential name | n8n type | Used by |
|---|---|---|
| `Enterprise AI Invoice · Gmail (AP Inbox)` | Gmail OAuth2 | Trigger, review email, label |
| `Enterprise AI Invoice · Google Drive` | Google Drive OAuth2 | Archive nodes |
| `Enterprise AI Invoice · Google Sheets` | Google Sheets OAuth2 | Ledger nodes |
| `Enterprise AI Invoice · Mistral API` | **Header Auth** → Name `Authorization`, Value `Bearer <MISTRAL_API_KEY>` | 3 OCR nodes |
| `Enterprise AI Invoice · Google Gemini API` | Google Gemini (PaLM) API | Gemini model |
| `Enterprise AI Invoice · Slack` | Slack API (bot token) | Alerts & approvals |

### Step 4: Configure the pipeline

Open **`Config · Pipeline Settings`**. It is the only node you need to edit:

| Setting | Default | Purpose |
|---|---|---|
| `approvalThreshold` | `5000` | Totals at or above this need Slack sign-off |
| `confidenceThreshold` | `0.85` | Below this, the invoice goes to manual review |
| `amountTolerance` | `0.02` | Rounding tolerance for reconciliation (or 0.5% of amount, whichever is larger) |
| `requireTaxId` | `true` | Set `false` for receipt-heavy expense flows |
| `defaultCurrency` | `USD` | Used when the document has no currency |
| `slackChannel` | `#ap-invoices` | Alerts and approvals |
| `apTeamEmail` | `accounts-payable@…` | Exception queue |
| `googleSheetId` / `driveArchiveFolderId` / `processedLabelId` | placeholders | IDs from Step 1 |

### Step 5: Test, then activate

1. Send a sample invoice PDF to the AP inbox.
2. Click **Test workflow** and inspect each stage's output.
3. Toggle the workflow **Active**. Duplicate detection persists only in production executions (n8n workflow static data).

</details>

### Customising

- **Different LLM:** swap the Gemini node for OpenAI, Anthropic Claude or Azure OpenAI. The schema parser and prompts are model-agnostic.
- **ERP instead of Sheets:** replace the two ledger nodes with QuickBooks, Xero, NetSuite or SAP (HTTP) nodes. `Ledger · Prepare Record` already outputs a flat, ERP-ready object.
- **Stricter policies:** add rules in `Validate · Apply Business Rules`, e.g. vendor allow-list or PO matching. Each rule pushes a message to `issues`.

---
## Limits

- **Duplicate memory is local to the n8n instance.** Invoice keys (vendor tax ID or name + invoice number) are kept in n8n workflow static data: saved only for active (production) executions, capped at the last 10,000 keys, and not shared between instances. The key is recorded when the invoice is first seen, so a corrected re-send of an invoice that went to review is also reported as a duplicate.
- **Confidence is self-reported by the model.** The confidence gate catches low-confidence extractions, but the arithmetic reconciliation checks are the stronger control.
- **PDF and image attachments only.** Other attachment types are skipped.
- **Google Sheets is the ledger.** That suits a template or a small team; swap in your ERP for production volumes.
- **Approvals expire.** A Slack approval left unanswered for 48 hours is recorded as `APPROVAL_TIMEOUT`.
- **Paid APIs.** Each document makes Mistral OCR and Gemini calls on your own keys.

## Document AI family

Three public repos on the same theme, getting a document from inbox to ledger:

- **enterprise-ai-invoice-automation** (this repo): supplier invoices: Gmail inbox → OCR → LLM extraction → finance controls → Slack approval → Google Sheets ledger (n8n)
- [ai-expense-receipt-assistant](https://github.com/MuhammadRehanRasool/ai-expense-receipt-assistant): employee receipts: Telegram photo → vision LLM → policy engine → manager approval → PostgreSQL (n8n)
- [ReceiptLens-OCR-LLM](https://github.com/MuhammadRehanRasool/ReceiptLens-OCR-LLM): notebook experiment: open-weight OCR (PaddleOCR) + LLM (Zephyr-7B) → JSON, zero-shot

## Security & Compliance Notes

- No API keys live in the workflow JSON; all secrets sit in n8n's encrypted credential store.
- Document text is treated as untrusted. The system prompt tells the model to ignore instructions embedded in invoices (prompt-injection hardening).
- Original documents are retained in Drive for audit. Apply your retention policy to the archive folder.
- Run self-hosted n8n if invoices must stay within your infrastructure or region.

## License

[MIT](LICENSE)
