---
title: "How to Sync Stripe Subscriptions into HubSpot Deals (Step-by-Step, 2027)"
date: 2026-12-31
author: "Omniroo Team"
description: "Turn every Stripe subscription into a HubSpot deal that moves with its lifecycle — trial, active, past due, churned. Exact setup steps, stage-mapping rules by status and price ID, and a verification checklist."
categories: ["SaaS RevOp"]
tags: ["Stripe", "HubSpot", "Subscriptions", "Deals", "Integration", "Deal Stage Mapping"]
---

{{< toc >}}

HubSpot's native Stripe integration syncs customers and invoices — but subscriptions only sync on Enterprise, into custom objects. If you're on Free, Starter or Professional and want every subscription to appear as a **deal that moves through your pipeline as its lifecycle changes**, this guide shows you exactly how to set it up.

We'll use [Omniroo](https://omniroo.com) (free up to 1,000 sync events/month; works on every HubSpot tier). The same concepts apply to any deals-based sync.

## What you'll end up with

- One HubSpot **deal per Stripe subscription**, associated to the right contact.
- Deal **amount** = the subscription's plan price.
- Deal **stage** driven by rules you control: subscription status (`trialing`, `active`, `past_due`, `canceled`…) and price IDs — so trials, paid plans, failed payments and churn each land where your team expects them.
- **Invoices and line items** synced and associated, so payment history sits on the same record.
- Everything updating in real time as Stripe events fire.

## Before you start

- A Stripe account (you'll connect it via OAuth — read/write).
- A HubSpot portal where you have **admin access** (the OAuth install needs it).
- ~10 minutes.

## Step 1 — Create the sync project

1. Sign up at [app.omniroo.com/signup](https://app.omniroo.com/signup) (name, email, password).
2. Choose the **Free** plan to start (1,000 sync events/month; no card).
3. Name your project — e.g., "Stripe → HubSpot".

## Step 2 — Connect Stripe (source)

1. Open **Sources → Add New Source → Stripe**.
2. Click **Connect** and complete Stripe's OAuth flow.
3. The source shows **Connected** and is enabled automatically.

## Step 3 — Connect HubSpot (destination)

1. Open **Destinations → Add New Destination → HubSpot**.
2. Click **Connect**, sign in to HubSpot, pick the portal, approve the permissions (contacts, deals, invoices, line items).
3. You're redirected back; the destination shows **Connected**.

## Step 4 — Create your pipeline stages (in HubSpot)

In HubSpot → **Settings → Pipelines**, create (or reuse) a pipeline with stages that match your lifecycle, e.g.:

`Trial → Customer — Free → Customer — Pro → Customer — Business → Payment Failed → Churned`

Copy each stage's **internal ID** (and the pipeline's internal ID) — you'll paste them into the mapping rules.

## Step 5 — Map subscription states to stages

In the HubSpot destination, open **Subscription to Deal Stage Mapping** and add rules. Rules are evaluated **top to bottom; first match wins** — so order most-specific first:

| Order | Stripe status | Price IDs | → Stage |
|---|---|---|---|
| 1 | active | your Pro price ID (Any) | Customer — Pro |
| 2 | active | your Business price ID (Any) | Customer — Business |
| 3 | trialing | None | Trial |
| 4 | past_due | None | Payment Failed |
| 5 | active | None | Customer — Free |
| 6 | canceled / unpaid | None | Churned |

Notes:

- **Price-ID matching** supports *None* (any price), *Any* (subscription includes at least one listed price) and *All* (includes every listed price). Separate multiple IDs with commas.
- Cover every status you use — unmapped states won't move deals.
- Because plan changes fire `customer.subscription.updated`, an upgrade re-evaluates the rules and **moves the deal to the new plan's stage automatically**. That movement is your expansion/churn reporting signal.

## Step 6 — Verify with a real event

1. In Stripe (test mode is perfect for this), create a customer and a subscription on one of your mapped prices.
2. Within moments you should see in HubSpot:
   - a **contact** for the customer (matched by email),
   - a **deal** in the mapped stage, amount = plan price,
   - the **invoice** and line items associated to the deal.
3. Change the subscription (upgrade, or let a test payment fail) and confirm the deal moves stage.
4. Check the Omniroo dashboard's sync activity and usage counters.

### Verification checklist

- [ ] Contact created with correct email (dedup key — don't edit it manually).
- [ ] Deal created in the right pipeline/stage; amount matches plan price.
- [ ] Invoice + line items present and associated.
- [ ] Upgrade moves the deal to the higher-plan stage.
- [ ] Failed payment moves the deal to "Payment Failed".
- [ ] Cancellation moves the deal to "Churned".

> **Dedup keys — hands off.** Omniroo keys contacts by email, deals by Stripe subscription ID, invoices by invoice ID, line items by item ID. Editing those fields manually breaks dedup and creates duplicates. (Deals are named with the subscription ID by design — it's the stable key; rename via custom properties if you need friendlier labels.)

## Step 7 — Put the stages to work

Now that lifecycle states are deal stages, HubSpot workflows do the rest:

- **Payment Failed** → dunning email sequence + task for the owner (Stripe Smart Retries re-attempt the charge in parallel).
- **Trial** with end date approaching → upgrade nurture.
- **Churned** → win-back sequence after a cooldown.
- Plan-stage movements → expansion/downgrade reports for your NRR/GRR dashboard.

## Limits to know (honesty section)

- **No historical backfill** — the sync is event-driven from connection onward. Import existing customers once if you need them in the pipeline.
- **Deal amount = plan price**, not metered usage; usage shows on synced invoices.
- **Free plan pauses at 1,000 events/month** until the next cycle; paid plans keep syncing with overage billing ($0.01/event Pro, $0.005 Business).
- One invoice can generate several sync events (`created`, `finalized`, `paid` each count).

## FAQ

**Does this need HubSpot Enterprise?** No — it uses standard deals, contacts and invoices, available on every tier.

**Can I map by plan instead of status?** Yes — price-ID rules let each plan have its own stage, combined with status rules.

**What if a customer has multiple subscriptions?** Each subscription is its own deal, associated to the same contact.

**Can I do this with Zapier?** You can build parts of it, but dedup, ordering and lifecycle logic are yours to maintain, and there's no historical sync. A purpose-built sync is less work at any real volume.

---

*Related: [Complete Stripe→HubSpot integration guide](/how_it_works/) · [Field-mapping reference](/docs/stripe-hubspot-data-mapping/) · [Live NRR & GRR dashboard](/blog/live-nrr-grr-dashboard-stripe-hubspot/). Start free at [app.omniroo.com/signup](https://app.omniroo.com/signup).*
