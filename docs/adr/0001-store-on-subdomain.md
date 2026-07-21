# ADR-0001: Store lives on a subdomain

**Status:** Accepted · 2026-07-21

## Context

The blog component chose a path (`aarondavidge.com/blog/`) over a subdomain to consolidate SEO authority (blog ADR-0001). The store faces the same choice with different facts: it will have payments and sessions from phase 2, an independent backend by phase 3, and its content (product pages) competes on brand searches rather than the informational queries that build domain authority.

## Decision

The store is its own origin at `store.aarondavidge.com`. The apex page `aarondavidge.com/store.html` becomes a themed redirect at launch.

## Consequences

- Origin isolation from day one: store cookies, storage, and future sessions share nothing with the main site or its analytics surface.
- Independent hosting and deployment — the store can migrate from GitHub Pages to a dynamic platform without touching the main site.
- The SEO cost accepted by this decision is small: product pages convert on brand/direct traffic, not domain authority.
- Documents the reasoning inversion explicitly: same author, same criteria, opposite conclusion from the blog — because the inputs differ.
