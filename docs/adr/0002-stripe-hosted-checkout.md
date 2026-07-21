# ADR-0002: Checkout is Stripe-hosted in every phase

**Status:** Accepted · 2026-07-21

## Context

Payment processing is the highest-risk capability this project will ever ship. Self-hosted checkout means PCI DSS scope, card-data handling, and a standing target on infrastructure run by one person. Stripe offers hosted surfaces (Payment Links, hosted Checkout) where the buyer leaves for a Stripe-controlled page and returns after payment; Stripe carries PCI compliance, card storage, fraud detection, and 3-D Secure.

## Decision

Checkout is delegated to Stripe-hosted surfaces permanently. Phase 2 uses Payment Links from a static page. Phase 3's backend creates Checkout Sessions via API and consumes signed webhooks — it processes payment *events*, never payment *instruments*. No phase self-hosts a card form.

## Consequences

- Cardholder data never touches this origin; PCI scope stays minimal (SAQ A) in all phases.
- Checkout UX is partially ceded to Stripe (their page, their design system) — accepted trade.
- Phase 2 delivers real revenue capability with a static site: the cheapest secure checkout that exists.
- Phase 3 webhook handlers must verify Stripe signatures and be idempotent — the security work moves to event integrity, which is tractable.
