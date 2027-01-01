# BDLeads & Ororo — an AI operator for a real-estate acquisition business

BDLeads is a real-estate acquisition business: seller leads come in, get contacted, get talked to, get qualified, get negotiated — and only a small fraction become a deal. **Ororo** is the operator's desk. **Forge** is the AI layer between them.

The operating rule the system was built to satisfy: **minimise operator time per collected dollar.**

> Most Forge source is private. This page describes the system and its outcomes, not a schema or a build map.

## The loop

1. **Outreach → reply.** Campaigns send SMS. Seller replies are captured, attributed to the right campaign and sender line, and classified (interest, price, question, stop, …). Ambiguous attribution is held, not guessed.
2. **Assessment → draft.** Rules and a model read the conversation separately; the operator sees the union of their evidence, not one black-box answer. Drafts are queued, retired if the conversation moves on, and re-checked after inference.
3. **Qualification → compliance.** Before anything can send, the system checks do-not-contact, existing threads and active cases. Sending is a hard `false` that only a human path can turn on — automation never grants itself permission.
4. **Handoff → Ororo.** Cases the model should not own are handed to a buyer in Ororo with the full timeline. The buyer can **Take over** or **Return to Forge**; while they own it, Forge pauses and keeps watching.
5. **Negotiation → underwriting → buyer match.** Negotiation terms, asking-price claims, margin screens, and buyer/offer reconciliation sit in shadow tables first. A matcher writes ranked dry-run results; it refuses to run if a send queue is non-empty.
6. **Disposition.** Accepted handoffs push to REISift, notes the campaign and links the property — only after a verified match.

## Outcomes

| What | Evidence |
| --- | --- |
| One operator queue for calls, negotiation, approvals, deadlines and exceptions | Ororo + Seller Desk share one handoff ledger; the operator never hunts across tools |
| Shadow-first migration off a legacy pipeline | 46 schema migrations in an isolated schema; append-only events with a reject trigger; outbox with claim/finish leases |
| A real reconciliation pass | counts reconciled across **647 deals**; one review run surfaced **167 interest candidates** and **119 awaiting classification** without sending anything |
| Reliability of the reply loop | two concurrent drafting workers plus an independent dispatch loop; missed-opportunity detection for stalled rows after 15 min and missed reviews after 24 h |
| Guardrails held in the database, not in prose | append-only `operator_log` with revision + evidence fingerprint; `send_allowed` hardcoded false; `deed_verified` / `ownership_verified` / `boundaries_verified` / `cleared` hardcoded false until a human verifies |
| Tested before live | 9 automatic-dispatch unit tests against a fake SMS provider; listener suite on a disposable Postgres; synthetic conversations for every phase gate |

## Why it's an AI-engineering story

- **Two extractors, one view.** Rule-based extraction and model extraction are kept separate and unioned with provenance, so the operator can see where a claim came from and disagree with it.
- **Shadow mode everywhere.** Every stage writes to a shadow schema before it writes to the record of truth. One writer is switched at a time.
- **The model is allowed to be wrong, not allowed to send.** Automation proposes; a verified gate disposes.
- **Evaluation is on the business metric.** The system's job is not "reply quality" in a sandbox — it is collected dollars per operator minute.

## Stack

Postgres · Python · Node · LLM providers + local models · SMS/voice provider · REISift · APNs · Ororo

## Status

Live on a production VPS with real traffic. Schema, prompts, scoring and the operator UI are private.
