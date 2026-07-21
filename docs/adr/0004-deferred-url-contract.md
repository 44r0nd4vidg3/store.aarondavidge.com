# ADR-0004: Product URL contract deferred to phase 2

**Status:** Accepted · 2026-07-21

## Context

The blog locked its URL contract at phase 1 (blog ADR-0003) because posts published on day one are permanent content. The store's phase-1 catalog is different in kind: concept products with placeholder SKUs, explicitly marked pre-launch, expected to change or disappear when the real product line lands. Locking URLs to placeholder SKUs would preserve links to products that never existed.

## Decision

Phase 1 makes no URL promises: the catalog is a single page with anchor IDs, `noindex`, and concept SKUs. The permanent product URL scheme (`/product/<slug>/`) is defined at phase 2, when the first real product ships — from that moment the blog's permanence rule applies in full.

## Consequences

- No dead permalinks to concept products; search engines never index the placeholder catalog.
- Phase 2 must ship the URL scheme alongside the first real product — deferred is not forgotten.
- Deliberately inverts the blog's day-one contract and records why: permanence applies to real content, and phase 1's catalog isn't yet real.
