# Artwork / Piece

> Status: **specified (first pass)** — Phase 7. Not implemented. See
> [`../decisions/0013-artwork-optional-and-non-artwork-framed-objects.md`](../decisions/0013-artwork-optional-and-non-artwork-framed-objects.md).

# Definition

The physical thing being framed, or its stand-in (a photo to be printed, an
object destined for a shadowbox) — specifically, **customer-supplied** artwork.
Many Designs have no artwork at all — an empty frame, a wholesale moulding
order, or a standard framed **Product** such as a mirror sold with no customer
artwork and no bespoke design consultation. Artwork must not be a prerequisite
for Design.

**Resolved:** when a Design's framed object is not customer artwork (a mirror,
for example), that object is represented as a **Product** — the existing
bought-in-catalog-good concept — not as Artwork and not as some third concept.
See ADR 0013.

# Responsibilities

- Identify/describe the piece.
- **Record where it's physically stored at the shop** — the piece is dropped
  off and held until it's fit into the finished frame; the shop needs to know
  where it is. This is the concrete reason Artwork is its own concept rather
  than folding into Design.

Still tentative: dimensions and nature, handling notes, an image — see
Possible Attributes.

# Possible Attributes

- **storage location** — settled as a real responsibility (see above);
  representation (free text, a bin/shelf code, something else) not decided.

Tentative. Not a schema.

- description / title
- kind (paper, canvas, photo, textile, object, …)
- dimensions
- condition / handling notes
- image(s)

# Relationships

- **Design** — a Design *for customer artwork* may be about an artwork,
  optional while designing. A Design for an empty frame, wholesale moulding,
  or a Product-centered sale (a mirror) has no Artwork at all — it may
  reference a `Product` instead. See ADR 0013.
- **Customer** — the piece belongs to someone, but that association may arrive
  late.

# Derived Values

_TBD._

# Business Rules / Invariants

- A Design can exist with no Artwork.
- **Artwork is never required, at any business boundary** — not at draft, not
  at acceptance, not at production. Empty-frame, wholesale, and
  Product-centered Designs are produced with no Artwork at all.
- Artwork can be attached to a Design at any point; nothing gates on its
  presence.

# Historical / Snapshot Concerns

_TBD._

# Open Questions

Tracked in [`../OPEN_QUESTIONS.md`](../OPEN_QUESTIONS.md). Resolved this pass:
whether Artwork is ever required (never), and what represents a non-artwork
framed object (`Product`) — see ADR 0013. Still open: the rest of Artwork's
attribute shape (kind, dimensions, condition, images).

# Pseudocode Sketch

_None yet._
