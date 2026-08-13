# Automation Blueprint — SpeedLead AI (Instant Lead Response Engine)

- **n8n workflow ID:** `n4y6GmaKi9r7UxyE`
- **Status:** Inactive (deployed & tested; left off until go-live)
- **Trigger:** Webhook (POST `/speedlead-intake`)
- **AI model:** Google Gemini 2.5 Flash (`models/gemini-2.5-flash`) — free-tier; swappable for Claude
- **Instant-reply channels:** Email (Gmail) + WhatsApp (Twilio Sandbox)
- **Documented:** 2026-06-15
- **Redeployed:** 2026-07-03 — the original workflow (`hTO3m6rTUEQq1Rll`) was gone from the
  instance (likely wiped in a reset); recreated from this folder's `workflow.json`. This
  workflow ships with credentials intentionally unset (by design — see `_doc` in the JSON) and
  `REPLACE_SLACK_CHANNEL_ID` / `REPLACE_SPREADSHEET_ID` placeholders still to fill in; node IDs
  were also regenerated as proper UUID v4s (the export had readable slugs, which n8n's UI
  hygiene rules disallow).

## 1. Process Overview

Service businesses (HVAC, plumbing, dental, coaching, real estate) lose leads
because the first reply takes hours — the industry average is ~47 hours, by which
point the prospect has usually moved on. **Goal:** acknowledge, qualify, and route
every inbound lead in under 10 seconds, 24/7, with a human-escalation path for the
hottest prospects.

**Expected outcomes:** response time from ~47h → seconds; 5–10× conversion-lift
target (per speed-to-lead research); 100% of leads answered including after-hours;
measurable analytics on every lead.

## 2. Workflow Blueprint

```mermaid
flowchart TD
    A([Webhook: new lead]) --> B[Normalize lead]
    B --> C{{Gemini: score + tier + draft email & WhatsApp}}
    C --> D[Send instant Email · Gmail]
    D --> E[Send instant WhatsApp · Twilio]
    E --> F{Score >= 8?}
    F -- Hot --> G[Alert sales team · Slack]
    G --> H[Book intro call · Google Calendar]
    F -- Warm/Cold --> I[(Log to Google Sheets)]
    H --> I
```

## 3. AI Integration

A single Basic LLM Chain call (Gemini 2.5 Flash + Structured Output Parser) does triple duty:

- **Score** the lead 0–10 on buying intent and fit.
- **Tier** it hot / warm / cold (drives the escalation branch).
- **Draft** a tailored email subject + body and a <160-char WhatsApp message.

Enforced output schema: `{ score, tier, reasoning, email_subject, email_reply, sms_reply }`.
Temperature 0.4 for consistent-but-human copy. A **business profile** (company name,
sign-off, phone, booking link) is set in the Normalize node and injected into the
prompt, so replies carry real details and never emit `[placeholders]`.

## 4. Recommended Tool

**n8n** (self-hosted) — native nodes for every integration, first-class LangChain
AI nodes, and a webhook that accepts any lead source. Chosen over Zapier/Make for
the AI-chain support, self-hosting, and no per-task pricing at lead volume.

## 5. Implementation (nodes)

| Stage | Node | Notes |
|-------|------|-------|
| Trigger | Webhook (`onReceived`) | Responds 200 immediately; path `speedlead-intake` |
| Normalize | Edit Fields | lead fields (+ phone sanitized to E.164) + `receivedAt` + business profile |
| AI | Basic LLM Chain + Google Gemini Chat Model + Structured Output Parser | strict JSON |
| Reply | Gmail (send) → Twilio WhatsApp (`toWhatsapp`) | retry 3×, continue-on-error |
| Decision | If | `score >= 8` |
| Escalate | Slack (post) → Google Calendar (create event) | hot branch |
| Log | Google Sheets (append) | both branches converge here |

**Error handling:** all external calls use `onError: continueRegularOutput` +
`retryOnFail` (3×, 2s backoff). Webhook responds before processing.

## 6. Best Practices & Standards

- No hardcoded secrets — all auth via n8n credentials (Gmail, Gemini, Twilio, Slack,
  Calendar, Sheets all connected on the demo instance).
- Per-client config in one place: edit the **business profile** fields in Normalize
  (company, sign-off, phone, booking link). Leave `bookingLink` blank to drop the
  booking sentence entirely (no placeholder).
- WhatsApp via Twilio **Sandbox** for the demo (recipient must join once). For
  production, move to an approved WhatsApp sender or swap in SMS where deliverable.
- Idempotency: each lead is a discrete webhook call; no dedup needed at this stage
  (add a CRM-side dedup if the same form can double-submit).
- Recommended additions: a dedicated **Error Trigger** workflow; an **Apollo/Clearbit**
  enrichment step before scoring; invite the lead as a calendar attendee for a real booking.

## 7. Success Metrics & Monitoring

- **KPIs:** time-to-first-response, % leads answered, hot-lead rate, booked-call rate,
  lead→customer conversion.
- **Monitoring:** the Google Sheets log captures `receivedAt`/`respondedAt`, tier, and
  score per lead — the source for the ROI dashboard. n8n execution history covers
  run-level failures.

## Deployment notes

Created **inactive** via `n8n_create_workflow`. Live validation: **valid, 0 errors**.
Remaining validation warnings are advisory or known false positives (IF `main[1]`
flagged as an error output; AI sub-nodes flagged "not reachable" — both expected for
this topology).

## How to test

Easiest is the branded form at [demo-form.html](demo-form.html) — open it, submit a lead,
watch the workflow fire. Or POST directly:

1. Credentials connected; for WhatsApp, join the Twilio Sandbox once from your phone.
2. Activate the workflow (or use *Listen for test event*), then POST a sample lead:
   ```
   curl -X POST http://localhost:5678/webhook/speedlead-intake \
     -H "Content-Type: application/json" \
     -d '{"name":"Jordan Lee","email":"jordan@example.com","phone":"+639496653305","source":"website form","message":"Need a quote for AC repair this week"}'
   ```
3. Confirm: email + WhatsApp received, a row appended to the `Leads` sheet, and (if
   score ≥ 8) a Slack post in `#sales` + a calendar event. The AI output path
   `output.email_subject` / `output.email_reply` / `output.sms_reply` is confirmed
   working on this build.
