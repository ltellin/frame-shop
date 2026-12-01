# 0013 — Artwork is never required; non-artwork framed objects are Product

Status: accepted (first pass — Phase 7). Date: 2026-11-30.

## Context

Phase 7 (Artwork) was started and paused mid-SPECIFY back in September, to
prioritize implementing Phases 1–6. Resuming it, two open questions blocked
`artwork.md` from moving past its lightweight template:

1. Can a Design describe a product with no customer Artwork at all (a
   mirror), and if so, what concept represents "the thing presented by the
   frame" in that case?
2. Does Artwork need to exist before acceptance, or only before production?

## Decision

**A mirror (and similar no-customer-artwork framed products) is a
`Product`** — the existing, not-yet-implemented Phase 15 concept for a
bought-in catalog good — not a new concept, and not Artwork. It carries its
own SKU (likely) and is priced by **area**: a square-footage rate with a
minimum-square-footage charge, the same shape expected for glazing. Exact
rates are not set now — this only settles the *shape* of the pricing, not
the numbers.

**Artwork is never required, at any business boundary** — not at draft, not
at acceptance, and not at production. Empty frames, wholesale moulding
orders, and Product-centered Designs (mirrors) are produced with no Artwork
at all. Artwork can be attached to a Design at any point; nothing gates on
its presence.

**Artwork's defining new responsibility is a storage location.** For Designs
that *are* about customer artwork (as opposed to wholesale/empty-frame/
Product-centered Designs), the piece is physically dropped off and held at
the shop until it's fit into the finished frame — Artwork needs to record
where it's physically stored so the shop can find it. This is the concrete
reason Artwork exists as its own concept rather than folding into Design.

## Alternatives considered

- **A new concept for "the non-artwork thing being framed."** Rejected —
  `Product` already exists for exactly this (bought-in good, vendor data,
  SKU), just not yet implemented. No need to invent a second concept that
  would overlap it.
- **Requiring Artwork to exist before production.** Rejected — contradicts
  real cases (wholesale mouldings, mirrors) that are produced with no
  artwork at all, confirmed by the owner.

## Consequences

- `artwork.md` moves from a lightweight template to a first-pass spec:
  storage location becomes a confirmed attribute; the "what represents a
  non-artwork framed object" question is resolved; "never required" becomes
  a stated invariant.
- `product.md` gets a forward note (still Phase 15, not implemented) that a
  `mirror` category exists and that area + minimum-area pricing is the
  expected shape — same spirit as `finish.md`'s two-rate-per-foot model, but
  per square foot instead of per linear foot.
- `overview.md`'s relationship map names `Product` explicitly as the
  alternative to Artwork, rather than the vaguer "or another framed object."
- **Still open, not addressed by this decision:** Artwork's other tentative
  attributes (kind, dimensions, condition/handling notes, images) remain
  TBD in `artwork.md` — this decision only settled requiredness and the
  non-artwork-object question, not the rest of Artwork's shape.
