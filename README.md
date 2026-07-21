# store.aarondavidge.com

The e-commerce component of [aarondavidge.com](https://aarondavidge.com) — the 44R0N mech line, built in the open with the same phased, security-first approach as the [blog component](https://github.com/44r0nd4vidg3/blog.aarondavidge.com).

**Phase 1 (this repo):** static pre-launch catalog at `store.aarondavidge.com`. No payments, no backend, no data collected — attack surface is static file serving.

## Design philosophy

Same rule as the blog: capability is added only when it pays rent — but the store's phases are shaped by a different constraint, **payment security**. The core strategy is to keep cardholder data off this infrastructure entirely for as long as possible (ideally forever) by delegating checkout to Stripe-hosted surfaces.

| Phase | Trigger | Stack | Payment surface | Status |
|-------|---------|-------|-----------------|--------|
| 1 — Static catalog | Launch framing | Static HTML on GitHub Pages | None — no payments | ✅ Built |
| 2 — Real checkout | First real product | Static + Stripe Payment Links / hosted Checkout | Entirely Stripe's — zero backend here | Planned |
| 3 — Dynamic store | Inventory, accounts, order history | Next.js + Postgres (per main-site roadmap) | Stripe Checkout via API, server-side sessions | Planned |
| 4 — Fulfillment & admin | Editorial/ops workflow | Isolated admin origin, scoped tokens | Unchanged — still Stripe-hosted | Planned |

The punchline worth stating plainly: **phase 2 adds real purchases with zero increase in this site's attack surface.** A static page linking to Stripe-hosted checkout means Stripe carries PCI compliance, card handling, and fraud tooling; this origin never sees a card number in any phase.

## Decision records

| ADR | Decision |
|-----|----------|
| [0001](docs/adr/0001-store-on-subdomain.md) | Store lives on a subdomain — the inverse of the blog's call, and why |
| [0002](docs/adr/0002-stripe-hosted-checkout.md) | Checkout is Stripe-hosted in every phase |
| [0003](docs/adr/0003-static-first-phasing.md) | Static-first phasing under a payment-security constraint |
| [0004](docs/adr/0004-deferred-url-contract.md) | Product URL contract deferred to phase 2 — a deliberate inversion of the blog's ADR-0003 |

## Author

Aaron Davidge — AI engineer & security researcher · [aarondavidge.com](https://aarondavidge.com) · [@44r0nd4vidg3](https://github.com/44r0nd4vidg3)
