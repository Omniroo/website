---
title: "How to Build a Live NRR & GRR Dashboard from Stripe + HubSpot (No Manual Data Pulls)"
date: 2026-12-31
author: "Omniroo Team"
description: "Stop exporting CSVs for your board deck. Build a net and gross revenue retention dashboard that updates itself from Stripe subscription events into HubSpot — formulas, architecture and step-by-step setup."
categories: ["SaaS RevOp"]
tags: ["NRR", "GRR", "Revenue Retention", "Stripe", "HubSpot", "SaaS Metrics", "Dashboards"]
---

{{< toc >}}

If your CS or ops team is pulling Stripe exports into spreadsheets every month to compute retention, you have three problems: the numbers are stale the moment they're exported, the definitions drift between decks, and the people doing the pulling should be talking to customers instead.

This guide shows how to make NRR and GRR update themselves, using Stripe as the source of truth and HubSpot as the place your team already works.

## The definitions (pin these down first)

For a cohort of customers at the start of a period:

- **GRR (Gross Revenue Retention)** = (Starting MRR − churn MRR − downgrades) ÷ Starting MRR. Caps at 100%; never counts expansion. Measures how well you *keep* revenue.
- **NRR (Net Revenue Retention)** = (Starting MRR − churn − downgrades + expansion) ÷ Starting MRR. Can exceed 100%. Measures how well you *grow* revenue within the base.

Decide up front: monthly or annual cohorts; whether trials count; how you treat pauses and failed payments (a past-due account is not churned until Stripe cancels it). Write the definitions into the dashboard itself — future you will thank you.

## Why manual pulls fail (and what "live" requires)

A live dashboard needs three things:

1. **Event-level subscription changes** — upgrades, downgrades, cancellations, reactivations — captured as they happen, not reconstructed from end-of-month snapshots.
2. **A stable customer/subscription key** so the same subscription isn't double-counted when it changes.
3. **A reporting layer** your team can filter by segment, plan and cohort without SQL.

Stripe has #1 natively (its events and subscription objects). HubSpot can be #3. The missing piece is almost always the pipe between them — which is why teams fall back to CSVs.

## Architecture

```
Stripe (billing truth)
  │  subscription.created / updated / deleted
  │  invoice.paid / payment_failed
  ▼
Real-time sync (Omniroo or similar)
  ▼
HubSpot
  • contacts (customers, matched by email)
  • deals (one per subscription; stage = lifecycle state; amount = plan price)
  • invoices + line items (payment history)
  ▼
HubSpot reports / dashboards
  • MRR by plan & stage
  • churn & downgrade counts per period
  • expansion from plan-change deals
```

Two honest notes before you build:

- **Omniroo (our product) syncs the subscription lifecycle into standard HubSpot deals on any HubSpot tier** — status and price-ID rules map trials, active, past-due and churned into your pipeline stages. It's event-driven from connection onward (no historical backfill), so connect before you need the history, or import your opening cohort once.
- **HubSpot's native Stripe sync puts subscriptions in custom objects and requires Enterprise.** If you're already there, you can build the same dashboards on custom objects; the steps below translate.

## Step-by-step

### 1. Connect Stripe → HubSpot (10 minutes)

Create an [Omniroo account](https://app.omniroo.com/signup) (Free: 1,000 sync events/mo), connect Stripe and HubSpot via OAuth, and map deal stages:

| Stripe state | Suggested stage |
|---|---|
| trialing | Trial |
| active (per plan price ID) | Customer — Free / Pro / Business |
| past_due | Payment Failed |
| canceled / unpaid | Churned |

Because stages are mapped **by price ID**, an upgrade from Pro to Business moves the deal between plan stages — that movement *is* your expansion signal.

### 2. Add the properties your formulas need

On the deal (or a synced custom property set), make sure you can report:

- plan price ID / plan name (from the stage mapping),
- deal amount (the subscription's plan price),
- created date and last-stage-change date,
- associated contact → company (your cohort/segment key).

### 3. Build the four base reports

1. **MRR by plan** — sum of deal amount, grouped by plan stage, filtered to active stages. This is your living MRR number.
2. **Churn events** — deals entering "Churned" per period, with amount. (Keep churned deals; don't delete them — they're your denominator history.)
3. **Downgrades** — deals moving from a higher-price stage to a lower-price stage per period. HubSpot stage-history reporting or a small workflow that logs stage transitions to a property makes this reportable.
4. **Expansion** — the mirror image: lower→higher stage moves, plus new subscriptions from existing contacts.

### 4. Compute NRR/GRR on a cohort

For each monthly cohort (contacts whose first paid subscription started in month M):

- Starting MRR = sum of their plan amounts at cohort start.
- GRR = (start − churn − downgrades within the window) ÷ start.
- NRR = (start − churn − downgrades + expansion) ÷ start.

In HubSpot, build this as a dashboard with the four reports above filtered by cohort date; or schedule a small script/warehouse query if you outgrow native reporting. The key property: **the inputs update themselves** because every Stripe event lands in HubSpot in real time.

### 5. Add the early-warning layer

The same sync that feeds the dashboard feeds your interventions:

- `past_due` → "Payment Failed" stage → HubSpot workflow: dunning email + task to the owner (Stripe Smart Retries handle the re-attempts).
- Downgrade → CS follow-up task.
- Trial nearing end with no upgrade → nurture sequence.

Retention dashboards tell you what happened; these workflows change what happens next. See our [failed-payment recovery playbook](/blog/proactive_management_of_failed_payments_minimizing_churn_in_saas/).

## What you can and can't expect

- ✅ Live MRR by plan, churn/downgrade/expansion counts, cohort NRR/GRR — without manual exports.
- ✅ Works on any HubSpot tier (standard deals), no Enterprise custom objects needed.
- ⚠️ Event-driven from connection: no historical backfill — import your opening cohort once if you need history.
- ⚠️ Usage-based revenue: deal amounts reflect the subscription's plan price; metered usage appears on synced invoices, not in the deal amount. If usage is a big share of your revenue, report it from invoices.
- ⚠️ Definitions are yours to pin down — the pipe guarantees freshness, not semantics.

## FAQ

**Can I do this with Zapier instead?** Yes for simple counts; you'll own dedup, ordering and lifecycle logic yourself, and there's no historical sync. Fine at low volume, fragile at scale.

**Do I need HubSpot Enterprise?** Not with a deals-based sync. Native subscription sync does require Enterprise.

**What about Stripe's own Sigma/Revenue Recognition?** Excellent sources of truth — if you have Sigma, you can compute cohorts in SQL directly. The HubSpot layer is for teams that live in the CRM and want the numbers next to the customer record.

**How fresh is "live"?** Seconds to minutes from Stripe event to HubSpot record, depending on the sync tool.

---

*Start free: [Omniroo](https://app.omniroo.com/signup) — 1,000 sync events/month, no card required. Related: [Stripe→HubSpot integration guide](/how_it_works/) · [Sync subscriptions to deals](/blog/sync-stripe-subscriptions-to-hubspot-deals/).*
