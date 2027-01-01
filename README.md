# Ororo · Reviewing AI replies at BDLeads

**A seller says a duplex has rental potential. What should the buyer record as current rent?**

Leave the field blank. The seller hasn’t said whether either unit is occupied or how much a tenant pays.

I built **Ororo**, the review desk for a real estate acquisitions team at BDLeads. **Forge** reads incoming messages and drafts replies. A buyer can follow the conversation, check where a claim came from and take over when a decision needs a person.

## One exchange from the handoff queue

> **Forge** — How many units does it have?
>
> **Seller** — 2, it's a duplex side-by-side apartments A and B. […] there is a lot of rental income potential. Let me know if you have any more questions.
>
> **Forge** — Got it. Are both units rented, and what are they bringing in?

[View the redacted transcript in Ororo’s conversation layout](https://jimpopoola-website.vercel.app/work#production). The excerpt runs oldest first. Names, addresses, dates and financial details are omitted. Spacing has been normalized.

The first question established the unit count. The second asks for the two pieces of information a buyer would need before estimating current income. The distinction matters because a claim in a text message can influence later negotiation and underwriting.

## What happens between a message and a draft

1. **Match the thread.** The system checks the campaign and sender line. Ambiguous matches wait for review.
2. **Show the evidence.** Rules and a model read the conversation independently. The buyer sees the claims they found and the messages behind them.
3. **Recheck the draft.** A seller can reply again while the model is writing. The system checks the conversation again after generation and retires drafts that have gone stale.
4. **Keep the buyer in control.** Sending requires human authorization. The workflow checks contact restrictions and active cases. When a buyer selects **Take over**, Forge pauses until the buyer returns the conversation.

## Moving a live workflow safely

I ran the new workflow alongside the old one so I could compare records before switching writers. The first question was whether the new system agreed with the existing record. The next was whether it could surface useful work without contacting anyone.

| Check | Evidence |
| --- | --- |
| Database changes | Tested **46 schema migrations** in an isolated schema. |
| Reconciliation | Compared record counts across **647 deals**. |
| Review pass | Flagged **167 possible expressions of interest** and left **119 awaiting classification**. The pass sent zero messages. |
| Message delivery | Ran **9 dispatch tests** against a simulated SMS provider. |
| Handoffs | Used synthetic conversations to exercise the decisions between workflow stages. |

The 167 candidates are a review workload. Counting them as confirmed leads would skip the buyer’s decision.

## The rest of the desk

Ororo brings calls, approvals, negotiation terms, deadlines and exceptions into one queue. A buyer can trace a draft back to the conversation and see why a case is waiting. The question I care about over time is how much operator attention it takes to bring a deal to completion.

**Built with** PostgreSQL, Python, Node.js, local and hosted models, SMS and voice services, REISift and Apple push notifications.

This is a production case study. Customer records, prompts and application source remain private.

[Agent execution and retries](https://github.com/bdrazn/forge-agents) · [Web and iOS clients](https://github.com/bdrazn/forge-web-ios) · [Jimmy Popoola](https://github.com/bdrazn/bdrazn)
