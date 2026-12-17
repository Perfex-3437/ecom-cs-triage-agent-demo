# Ecom CS Triage Agent Demo

A self-contained browser demo of an ecommerce customer-support triage workflow.

## Workflow

1. Classifies each messy ticket as order status, damaged-item refund, or chargeback/fraud.
2. Looks up a mock order record by order number.
3. Drafts a customer response.
4. Escalates chargebacks and VIP-risk tickets to a human.
5. Estimates input/output tokens and API cost per processed ticket.
6. Updates dashboard metrics for total tickets, auto-resolution rate, escalations, and estimated spend.

## Run locally

```bash
python3 -m http.server 8787
```

Open <http://localhost:8787> and click **Run triage** on each ticket.

## Portfolio connection

- [TriAgent](https://github.com/Perfex-3437/TriAgent) is the research direction behind adaptive agent evaluation and evidence-based testing.
- [DoW API Cost Guard](https://github.com/Perfex-3437/DoW-API-Cost-Guard) is the guardrail direction behind request budgets and API spend containment.

This demo uses deterministic mock logic so it is safe to run without API keys or customer data. A production version would connect to a real order system, a provider model, persistent ticket state, authentication, audit logs, and a shared cost ledger.

## 30–45 second demo script

- **0–5s:** “This is an ecommerce CS triage agent for three messy tickets.”
- **5–15s:** Click the order-status ticket and run triage. Point out classification, mock lookup, and the drafted response.
- **15–25s:** Run the broken-item refund. Show that it drafts a helpful response while keeping a bounded workflow.
- **25–35s:** Run the chargeback ticket. Point out the red human-escalation banner.
- **35–45s:** Point to the dashboard metrics and the estimated API cost. Mention that TriAgent informs adaptive evaluation and DoW API Cost Guard informs spend protection.
