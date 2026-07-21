# Architecture

Four phases, each a complete shippable system. The store's architecture is governed by one constraint above all others: **cardholder data never touches this infrastructure, in any phase.**

## Phase 1 — Static catalog (current)

```mermaid
flowchart LR
    V[Visitor] -->|HTTPS| P[GitHub Pages CDN<br/>store.aarondavidge.com]
    P --> C[Static catalog<br/>concept products]
    C -->|NOTIFY ME| A[aarondavidge.com/contact]
    G[git push] -->|deploys| P
```

Static HTML sharing the main site's compiled theme. Products are concepts with projected prices, clearly labeled pre-launch. `noindex` until the real catalog lands. No forms, no payments, no cookies beyond the site-wide analytics pair (GA4 + Meta Pixel).

## Phase 2 — Stripe-hosted checkout

```mermaid
flowchart LR
    V[Visitor] --> P[Static catalog]
    P -->|BUY link| S[Stripe-hosted Checkout<br/>Payment Links]
    S -->|card data| ST[(Stripe<br/>PCI scope)]
    S -->|redirect| T[Static thank-you page]
```

Each product's button becomes a Stripe Payment Link. The site remains fully static; Stripe hosts the checkout page, handles cards, tax, and receipts. **This origin's attack surface does not grow.** Fulfillment is manual from the Stripe dashboard.

## Phase 3 — Dynamic store

```mermaid
flowchart LR
    V[Visitor] --> N[Next.js storefront]
    N --> D[(Postgres<br/>products, orders)]
    N -->|Checkout Session API| ST[(Stripe)]
    ST -->|webhook: payment events| W[Webhook handler] --> D
```

Arrives only when inventory management, customer accounts, or order history demand state. Security work lands here: webhook signature verification, input validation, rate limiting, secrets management. Checkout remains Stripe-hosted — the backend creates sessions and consumes webhooks; it still never sees a card.

## Phase 4 — Fulfillment & admin

Isolated admin origin (per the main site's ADR pattern), managed auth, scoped API tokens for order operations, audit logging. Mirrors the blog's phase-4 design; shares its justification.

## Cross-phase invariants

1. **No cardholder data on this origin, ever** — Stripe-hosted surfaces in every phase.
2. **Theme parity** with aarondavidge.com.
3. **Static until stateful** — the read path stays static/cacheable as long as possible.
4. **URL contract begins at phase 2** (see ADR-0004) — concept SKUs are explicitly not permanent.
