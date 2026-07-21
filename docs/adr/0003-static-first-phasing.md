# ADR-0003: Static-first phasing under a payment-security constraint

**Status:** Accepted · 2026-07-21

## Context

The store's end state (Next.js, Postgres, fulfillment tooling) implies significant standing infrastructure. Building it before there are products or customers front-loads attack surface and maintenance for zero revenue — the same anti-pattern the blog's phasing avoids, made worse here because the store's eventual surface includes money.

## Decision

Ship phases in order of earned capability: static catalog (framing, zero surface) → Stripe Payment Links (revenue, still zero backend) → dynamic store (only when inventory/accounts demand state) → admin/fulfillment (isolated origin). Each phase upgrade requires a concrete trigger, recorded in this repo when it fires.

## Consequences

- The store can sell real products at phase 2 while remaining as attack-resistant as a brochure site.
- Backend security work (webhooks, validation, secrets, rate limits) is deferred until a revenue-bearing catalog justifies it.
- Some phase-2 → 3 rework is accepted (Payment Links → Checkout Sessions) as the cost of not building a backend speculatively.
