# NurtureFlow AI — Smart Follow-up & Sequence Engine

**Automation Blueprint** · Gerheart Automations · documented 2026-06-21

> Target clients: coaches, consultants, agencies, B2B sales teams.
> Value proposition: *"Never lose a warm lead again. AI-personalized, behavior-aware
> follow-up across email + SMS that feels human and lifts close rates."*

---

## 1. Process Overview

**The manual process today.** A warm lead arrives. Someone is *supposed* to follow up,
but follow-up is manual, inconsistent, and usually dies after the first attempt. Reps
forget, paste generic templates, miss replies, and keep messaging people who've gone cold
or asked to stop. Warm leads quietly rot.

**Pain points**
- Follow-up depends on a human remembering → leaked revenue.
- Generic templates → low reply rates.
- No reaction to behavior (a reply, an open, silence) → wrong message at the wrong time.
- No data on what actually converts.

**Goals & expected outcomes**
- Zero dropped follow-ups — every enrolled lead gets the full sequence automatically.
- Personalized at scale — each message written from that lead's history & pain points.
- Behavior-aware — replies pause/stop the sequence; silence escalates it.
- Multi-channel — email + SMS, channel chosen per step.
- Measurable — every send, open, reply, and conversion logged to a dashboard with A/B results.

---

## 2. Workflow Blueprint

**Architecture decision — state machine, not long-lived Waits.** Rather than one workflow
holding multi-day `Wait` nodes (which tie up executions for days and lose state on restart),
each lead row carries `current_step`, `next_action_at`, and `status`. A scheduled engine
wakes every 30 minutes, picks the leads that are *due*, acts, advances the state, and
reschedules. Idempotent, restart-safe, and scales to thousands of leads.

Three cooperating workflows + one error handler:

```mermaid
flowchart TD
    subgraph WF1["① Enrollment (webhook / manual)"]
      A[Lead scored / form / CRM] --> B{Eligible?<br/>not active, not opted-out}
      B -- yes --> C[Assign A/B variant] --> D[(Lead Ledger — Sheets<br/>status=active, step=0,<br/>next_action_at=now)]
      B -- no --> Z[Skip + reason]
    end

    subgraph WF2["② Sequence Engine (every 30 min)"]
      E[Schedule] --> F[Read ledger + sequence config]
      F --> G[Select due leads]
      G --> H{End of sequence?}
      H -- yes --> I[status=completed]
      H -- no --> J[Build context] --> K[[Gemini: personalized message]]
      K --> L{Channel?}
      L -- email --> M[Gmail send + tracking pixel]
      L -- sms --> N[Twilio SMS]
      M --> O[Advance step + reschedule + log]
      N --> O
    end

    subgraph WF3["③ Engagement Listener"]
      P[Reply / open / STOP] --> Q[Match to lead]
      Q --> R{Type?}
      R -- reply --> S[status=replied, pause, Slack alert]
      R -- open --> U[log open, return 1x1 GIF]
      R -- opt-out --> T[status=opted_out]
    end

    subgraph WF4["④ Error Handler"]
      ERR[Error Trigger] --> AL[Slack #alerts + log row]
    end

    D -.feeds.-> F
    O -.writes.-> DASH[(Dashboard: sends / opens /<br/>replies / conversion by variant)]
    S -.writes.-> DASH
```

---

## 3. AI Integration Opportunities

| Step | What AI does | Model | Prompt strategy |
|---|---|---|---|
| **Message generation** (core) | Writes each follow-up from the lead's name, company, pain points, prior interactions and the *intent of this step* (warm re-open → value-add → stronger CTA → breakup). | **Gemini 2.5 Flash** (native node). Swap to Claude via the OpenRouter credential for higher-quality copy. | System rules set tone/length/channel constraints (SMS ≤ 300 chars, no subject); a **Structured Output Parser** forces clean `{subject, body}` JSON so raw model chatter never reaches an inbox. |
| **Conversation memory** | Per-lead interaction history fed inline so message #4 knows what #1–3 said. | — | **v1 (shipped):** history stored in the ledger and passed in the prompt — durable, free. **v2:** vector store (Qdrant/Pinecone + embeddings) for semantic recall at high volume. |
| **A/B variant angle** | Each lead is assigned variant A or B at enrollment; the prompt is given a different creative angle per variant; replies-by-variant are tracked on the dashboard. | Gemini | Same schema, different `angle` injected per step. |

---

## 4. Recommended Tool

**n8n** (house default), and the right call here: the state-machine pattern, mixed
Gmail/Twilio channels, a Sheets ledger, and custom AI prompts need the control n8n gives.
*Zapier/Make* could fire a single delayed follow-up but make multi-step, behavior-aware,
A/B-logged sequences expensive and brittle.

---

## 5. Implementation Steps

- **Ledger (Google Sheets)** — one row per lead with the full state machine columns, plus
  **Sequences** (step config as data), **Activity Log** (every event), and a formula-driven
  **Dashboard** tab.
- **WF① Enrollment** — public webhook (`/webhook/nf-enroll`) for CRM/form, plus a manual
  test trigger; normalize → assign variant → dedupe (skip active/opted-out) → append.
- **WF② Engine** — schedule → read → select due → Gemini + parser → channel switch →
  Gmail/Twilio → advance state + log. Retries on AI/send/Sheets nodes.
- **WF③ Listener** — Gmail trigger (replies), open-pixel webhook (returns a real 1×1 GIF),
  email unsubscribe webhook, Twilio inbound STOP webhook. Each updates state + logs.
- **WF④ Error** — Error Trigger → Slack `#alerts` + error row; set as the Error Workflow
  for ①–③.
- **Resilience** — retries, idempotent state writes (advance only after a confirmed send),
  opt-out honored on every channel.

---

## 6. Best Practices & Standards

- **No hardcoded secrets** — Gmail/Twilio/Gemini/Slack via n8n credentials.
- **Compliance** — every SMS honors STOP; every email carries an unsubscribe link. Matters
  legally (TCPA / CAN-SPAM).
- **Maintainability** — sequence cadence lives in data, not nodes; named nodes; sticky notes
  on the state logic.
- **Cost** — Gemini Flash is cheap; AI is called only for *due* leads, not on a timer per lead.

---

## 7. Success Metrics & Monitoring

- **KPIs (Dashboard tab):** reply rate, conversion rate, replies-by-variant (A/B winner),
  sequence completion rate, open rate, messages sent.
- **Alerting:** Slack on every lead reply (rep takes over) + Slack on any workflow error.

> ROI figures in the case study are **illustrative targets** for a typical SMB pipeline,
> not measured results — this is a newly deployed system.

---

## Deployment

| # | Workflow | ID | Status |
|---|----------|----|--------|
| ① | NurtureFlow AI — Enrollment | `as4neg5NJO4EXiVk` | Inactive |
| ② | NurtureFlow AI — Sequence Engine | `QFSYGSZ7cYTZD7PV` | Inactive |
| ③ | NurtureFlow AI — Engagement Listener | `UM4mc91tr8qQeprV` | Inactive |
| ④ | NurtureFlow AI — Error Handler | `1DtuTLDljtcCMXyl` | Inactive |

**Lead Ledger spreadsheet:** `1HwuPZkpDIX3uyUqqMFWP38Xm4DJ4XXKfXfIs5AAIOZo` ("Lead Ledger",
tabs: Leads, Sequences, Activity Log, Dashboard). All Google Sheets nodes reference tabs
**by name** (not gid) for resilience.

**Redeployed:** 2026-07-03 — the original 4 workflows (IDs `fqAawVlHNdk8hHHu`,
`5ANaWWzyVU9RAhHm`, `bVAqLNTYfj6xbWzQ`, `IOfTzZuE3Ft8vG62`) were gone from the instance
(likely wiped in a reset); recreated from this folder's `workflow.json`, with credentials
remapped to the current instance's Gmail/Sheets/Gemini/Slack accounts and ①–③'s
`errorWorkflow` setting repointed at the new Error Handler ID. No Twilio credential exists
on this instance — reconnect it on the **Send SMS (Twilio)** node in ② before activating.

**Spreadsheet swap (2026-07-12):** the original Lead Ledger spreadsheet
(`1sCE97DdXvnjEmzndu3_ohUdv7KiqYY64ff72nysl0BU`) was never re-shared with the
`mcautomation09@gmail.com` account the redeployed credentials use, so every Google Sheets
node returned `403 Forbidden`. All 17 Google Sheets nodes across the 4 workflows were
repointed to the accessible `1HwuPZkpDIX3uyUqqMFWP38Xm4DJ4XXKfXfIs5AAIOZo` spreadsheet
(same Leads/Sequences/Activity Log/Dashboard structure) and switched to by-name tab
references. If you'd rather use the original spreadsheet, share it as Editor with
`mcautomation09@gmail.com` and repoint the nodes back.

**Before activating:**
1. In WF② *Prepare Send + Next State*, set `BASE` to your public n8n URL (used by the
   tracking pixel + unsubscribe links).
2. In WF② *Send SMS (Twilio)*, set the `From` number to your Twilio sender.
3. Point Twilio's inbound SMS webhook at `/webhook/nf-sms` for STOP handling.
4. Confirm the Slack channels (`#leads`, `#alerts`) exist or adjust the nodes.
5. Activate ① → ② → ③ (④ runs automatically as the error workflow).
