# AI Automation Portfolio — May Cadalig

A few production n8n workflows I've designed and built, showing how I approach
automation architecture: real trigger sources, AI validation gates, and human
escalation paths — not just "connect app A to app B."

Each folder contains the original blueprint (problem, architecture, key decisions)
and the exported workflow JSON. Credentials are stripped for public sharing; each
workflow is built to run on Gmail/Slack/Sheets/OpenRouter-Claude and is easily
retargeted to other providers.

## Projects

### [NurtureFlow AI — Smart Follow-up & Sequence Engine](./nurtureflow-ai-followup-engine)
A multi-day, multi-channel (email + SMS) lead follow-up system.

**Key technical decision:** multi-day sequences are usually built with long-running
`Wait` nodes, but those tie up executions for days and lose state on a restart. I
designed it instead as a **state machine** — each lead carries `current_step`,
`next_action_at`, and `status`; a scheduler wakes every 30 minutes, picks up
whoever's due, acts, and reschedules. Idempotent, restart-safe, and scales to
thousands of leads without extra infrastructure.

### [SpeedLead AI — Instant Lead Response Engine](./speedlead-ai-instant-lead-response)
Acknowledges, scores, and routes inbound leads in under 10 seconds, 24/7.

**Key technical decision:** a single AI call does triple duty — scoring the lead,
assigning a tier, and drafting both the instant email and WhatsApp replies — to
keep latency and cost down instead of chaining multiple LLM calls. Hot leads get
an immediate Slack alert and calendar booking; everything is logged for analytics.

### [DocFlow AI — Invoice Intake & Extraction](./docflow-ai-invoice-intake)
Turns invoices arriving by email into validated, filed ledger rows.

**Key technical decision:** AI extraction is never trusted blindly — a validation
step re-checks math and required fields after extraction, and anything that fails
(or looks like a high-value/edge case) is routed to a human via Slack instead of
being auto-booked. The destination ledger (currently Sheets) is intentionally
swappable for QuickBooks/Xero/HubSpot without touching the extraction logic.

## How I use AI in development

I use AI coding tools (Claude Code) to prototype and debug faster, but I don't ship
AI output — human or model-generated — without validation. Every AI response in
these workflows is checked against a structured schema; anything malformed,
incomplete, or low-confidence is routed to manual review rather than silently
processed or dropped. Architecture decisions (like the state-machine design above)
are made and owned by me, not delegated to the AI.

## Stack

n8n · Claude (via OpenRouter) · Gmail · Slack · Google Sheets · Twilio (WhatsApp)

---

Portfolio: https://maycadalig.github.io/portfolio/
