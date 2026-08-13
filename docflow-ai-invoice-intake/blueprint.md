# Automation Blueprint — DocFlow AI (Invoice Intake & Extraction)

- **Workflow:** DocFlow AI — Invoice Intake & Extraction
- **n8n ID:** `ITfGo3qECwDXGIIG`
- **Status:** Inactive (review before activating)
- **Documented:** 2026-06-18
- **Redeployed:** 2026-07-03 — the original workflow (`8E6xMbIITSqV1HP1`) was gone from the
  instance (likely wiped in a reset); recreated from this folder's `workflow.json` with
  credentials remapped to the current instance's Gmail/OpenRouter/Sheets/Slack accounts.

> The first, highest-volume slice of the broader **DocFlow AI** document-processing
> system: turn invoices that arrive by email into validated, filed ledger rows with
> exceptions escalated to a human. Built to run end-to-end on the connected stack
> (Gmail · OpenRouter · Google Sheets · Slack) and designed so the destination node
> (Sheets) can be swapped for QuickBooks / Xero / HubSpot as those credentials are added.

---

## 1. Process Overview

**Manual process today:** a bookkeeper opens the inbox, downloads each PDF invoice,
reads it, retypes vendor / invoice # / dates / totals / line items into a spreadsheet
or accounting system, eyeballs it for errors, and chases approval on big-ticket items.
Repeat 50–300×/week.

**Pain points**
- 3–6 minutes of data entry per document; 20–45 hrs/week at volume.
- Transcription errors (transposed totals, wrong dates) flow straight into the books.
- No audit trail; doesn't scale without hiring.

**Goals & expected outcomes**
- Eliminate manual keying; reclaim ~20–45 hrs/week.
- An AI extraction + validation gate catches math/format errors before they're booked.
- Every document logged with extracted fields, status, and disposition.
- Volume becomes a cost line, not a headcount decision.

## 2. Workflow Blueprint

```mermaid
flowchart TD
    A([Gmail Trigger<br/>email w/ PDF attachment]):::trig --> B[Read PDF Text<br/>PDF → raw text]
    B -- text --> C{{Extract Invoice Fields<br/>Information Extractor}}:::ai
    B -- error --> X[Alert: Processing Failed<br/>Slack]:::out
    M[OpenRouter Chat Model<br/>LLM via OpenRouter]:::ai -. language model .-> C
    C --> D[Validate &amp; Normalize<br/>Code: math + required fields]
    D --> E[(Append to Ledger<br/>Google Sheets)]
    E --> F{Needs attention?<br/>status ≠ VALID}:::cond
    F -- yes --> G[Alert: Needs Review/Approval<br/>Slack]:::out
    F -- no --> H[Notify: Logged Successfully<br/>Slack]:::out
    classDef trig fill:#1f4e79,stroke:#14202e,color:#fff;
    classDef ai fill:#d9431f,stroke:#14202e,color:#fff;
    classDef cond fill:#f0a000,stroke:#14202e,color:#14202e;
    classDef out fill:#ece7da,stroke:#14202e,color:#14202e;
```

**Stages:** Trigger → Extract text → AI structure → Validate/Normalize → Record → Route → Notify, with a dedicated failure path off PDF extraction.

## 3. AI Integration Opportunities

| Step | What AI does | Model | Strategy |
|---|---|---|---|
| **Field extraction** | Raw PDF text → strict JSON (invoice #, vendor, dates, currency, subtotal, tax, total, line items) | **OpenRouter-hosted LLM** — model is configurable via the OpenRouter node (Claude / other frontier models included). | n8n **Information Extractor** node with a manual JSON schema + system prompt; `temperature: 0`; ISO dates, plain-number amounts, omit-don't-guess. |
| **Doc-type routing** *(phase 2)* | Classify invoice vs contract vs form and branch | Same | Cheap classifier before extraction. |
| **Validation reasoning** *(phase 2)* | Explain *why* a doc failed | Same | Only on failure, to enrich the alert. |

## 4. Recommended Tool

**n8n (self-hosted)** — native Gmail/Sheets/Slack nodes, a PDF text node, first-class AI
nodes, branching, and data residency (documents never leave the client's infrastructure —
a real selling point for accounting/legal/insurance). Zapier/Make are quicker for trivial
flows but cost more per task at document volume, handle branching awkwardly, and are
cloud-only.

## 5. Implementation Steps

1. **Gmail Trigger** — polls every minute, filter `has:attachment filename:pdf`,
   `downloadAttachments: true` → binary `attachment_0`.
2. **Read PDF Text** — extracts the text layer; `onError: continueErrorOutput` routes
   unreadable PDFs to a failure alert.
3. **Extract Invoice Fields** — Information Extractor + OpenRouter Chat Model, manual JSON schema.
4. **Validate & Normalize** (Code, per-item) — coerce numbers, check required fields and
   `subtotal + tax == total` (±0.02), set `status` (`VALID` / `NEEDS REVIEW` /
   `NEEDS APPROVAL`) and `requiresApproval` (total ≥ $5,000).
5. **Append to Ledger** (Google Sheets, append, auto-map) — one row per invoice, always logged.
6. **Needs Attention?** (IF, `status ≠ VALID`) — clean → success notify; everything else → alert.
7. **Notifications** — three Slack messages: success, needs-attention, and processing-failed.

## 6. Best Practices & Standards

- **Security:** self-hosted; n8n credentials (no inline keys).
- **Idempotency** *(phase 2):* dedupe on invoice # + vendor so a re-sent email doesn't double-post.
- **Resilience:** `retryOnFail` on the LLM/Sheets/Slack; PDF failures isolated to their own branch.
- **Maintainability:** descriptive node names, two sticky notes documenting setup + the validation gate.
- **Cost:** LLM (OpenRouter) token cost is the main variable; `temperature: 0` + a tight schema keeps it lean.

## 7. Success Metrics & Monitoring

- Docs/week processed · % straight-through (no human touch) · avg handling time ·
  extraction errors caught at the gate · invoicing-cycle time.
- **Alerting:** Slack on every needs-attention/failure; executions saved (success + error)
  for an audit trail.

---

## Known limitations & roadmap

- **Text-layer only.** Read PDF doesn't OCR scanned/image-only invoices — those route to the
  failure alert. *Phase 2:* add a vision-model / OCR step for image PDFs.
- **Notify-style approval.** High-value invoices are flagged and logged as `NEEDS APPROVAL`
  rather than blocking. *Phase 2:* Slack **Send & Wait for Response** for true approve/reject.
- **Destination = Google Sheets.** Swap the final node for QuickBooks / Xero / HubSpot /
  Airtable once those credentials exist.

## Deployment

Created **inactive** on the live instance (ID `ITfGo3qECwDXGIIG`). Before activating:
set a real Google Sheet ID on **Append to Ledger** (tab `Invoices` with the documented
header row), set the Slack channel on the three Slack nodes, and confirm the Gmail filter.
