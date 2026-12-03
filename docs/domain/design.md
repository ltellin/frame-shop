# Design

> Status: **specified (first pass)** — Phase 8/9. Its component structure
> (the layered stack below) is settled (first pass); other aspects of
> Design (lifecycle states, base reference, snapshot mechanism) remain
> unspecified. Do not implement from it. See
> [`overview.md`](overview.md), [`../OPEN_QUESTIONS.md`](../OPEN_QUESTIONS.md),
> and [`../decisions/0015-design-component-stack.md`](../decisions/0015-design-component-stack.md).

# Definition

The editable framing specification being explored or developed — how a piece
should be framed. A Design is an **independently meaningful domain object**: it
can exist anonymous and unattached, be saved as a draft with no customer, or be
discarded without ever becoming an Order.

# Responsibilities

- Hold the framing structure being designed, as a **layered stack** of
  design-specific components (see "Structure" below) — **settled (first
  pass)**, see ADR 0015. The first component type is
  [`DesignMoulding`](design-moulding.md); future siblings include glazing,
  mounting, mats, fillets, backing, fabric.
- Preserve enough structure to derive multiple representations
  (outward-to-inward like traditional framing software; exploded technical
  schematic; possibly others) without being locked to one — the layered
  stack is designed to support this.
- Support being worked on over time — saved, reopened, revised.

# Structure: the component stack

**Settled (first pass)** — see
[`../decisions/0015-design-component-stack.md`](../decisions/0015-design-component-stack.md).
A Design's components are organized as `DesignStack` → `DesignLayer` →
`Occupant`:

- A **`DesignStack`** is an ordered sequence of `DesignLayer`s, indexed by
  depth from the back (wall side, index `0`) toward the front.
- A **`DesignLayer`** holds one or more `Occupant`s sharing that depth
  index, sub-positioned (`.0`, `.1`, …) when they sit side-by-side in-plane
  at the same depth (e.g. a window mat and the art it frames). A layer's
  thickness is `max(occupant thicknesses)`; the stack's total thickness is
  the sum of every layer's thickness.
- An **`Occupant`** is either the framed subject (Artwork, or none at all
  for an empty frame / Product-centered Design — see ADR 0013) or a
  **`DesignComponent`** (Mat, Backing, Glazing, Spacer, Strainer,
  FloatBoard/SolidPanel, and other future siblings named above).
- Each `DesignComponent` carries a **`thickness`** and a **`footprint`**
  that is either **explicit** (stated outer dimensions, plus an opening for
  a window mat) or **derived** — every layer's footprint *except the
  artwork layer* automatically matches the stack's largest outer footprint
  established so far, unless explicitly overridden.
- A **Spacer** auto-positions at the **outermost** layer, regardless of
  where it's added.
- A **frame moulding** (STANDARD or FLOAT) is **not** itself a
  `DesignLayer` — it wraps the stack's perimeter, offset outward by
  `float_reveal` (zero for STANDARD — a working assumption, not separately
  confirmed).
- **For FLOAT frames:** the float board (or a solid panel, if substituted)
  is the stack's **bottommost** `DesignLayer`, its footprint extending
  beyond the rest of the stack by `float_reveal + rabbet_depth` in both
  directions — see
  [`../decisions/0014-float-rabbet-and-float-reveal-rename.md`](../decisions/0014-float-rabbet-and-float-reveal-rename.md).

**Worked example**, building outward from a 12"×12" piece of art:

1. Art alone: `layer 0` = art (12"×12").
2. A float mat added beneath the art: `layer 0` = float mat, `layer 1` =
   art.
3. A window mat added on top of the float mat, around the art's border
   (outer footprint now 14"×14"): `layer 1, position 0` = art, `layer 1,
   position 1` = window mat; `layer 0` auto-matches the new footprint.
4. Backing and glazing added: `layer 0` = backing (14"×14"), `layer 1,
   position 0` = float mat, `layer 2, position 0` = art, `layer 2,
   position 1` = window mat, `layer 3` = glazing. The frame wraps the
   whole stack's perimeter.

**Not addressed by this pass:** the base reference question (below), the
exact FLOAT-rabbet field shape (ADR 0014), whether STANDARD frames use the
same zero-offset wrap (working assumption only), and any visualizer /
rendering mechanism (explicitly deferred — the data representation comes
first).

# Possible Attributes

Tentative. Not a schema.

- some identifier
- lifecycle state (draft / held / quoted / accepted / discarded / archived — the
  exact set is an open question)
- a base reference the structure is built around (open question)
- base dimensions
- the **`DesignStack`** (see "Structure" above) — **settled (first pass)**
- optional artwork association / metadata — or another framed object (a mirror)
- optional customer association
- **`quantity`** — **settled**: lives here, not on any individual component
  (e.g. `DesignMoulding`). Multiplies the Design's whole computed total — see
  [`pricing.md`](pricing.md). Still open: default value, and whether it means
  "N identical copies" or something more nuanced.
- timestamps

# Relationships

- **`DesignStack`** (and the `DesignComponent`s within it, e.g.
  `DesignMoulding`) — a Design contains one. Structural, core. See
  "Structure" above.
- **Artwork** — optional while designing. Some Designs frame a mirror or other
  product with no customer artwork at all. May become required at a later
  boundary (open question).
- **Customer** — optional while designing; may become required at the commercial
  boundary.
- **Pricing** — a Design can be priced given a pricing context; price is not
  stored as authoritative.
- **Order** — a later commercial relationship; a draft Design does not belong to
  an Order.
- **Work Order** — produced from an accepted Design at the production boundary.

Do not infer creation order from any of these.

# Derived Values

- finished / outer dimensions
- opening / sight dimensions
- the visual representations (outward-to-inward and exploded schematic) — pure
  functions of the `DesignStack` + base (mechanism settled first-pass; the
  actual rendering is explicitly deferred)
- price (given a pricing context)
- material requirements

# Business Rules / Invariants

- A Design must be valid on its own, with no Customer, Artwork, Order, or Work
  Order.
- Structure is flexible: no fixed `outer_moulding` / `mat_1` / `mat_2` fields, no
  fixed maximum number of layers or occupants per layer.
- The domain model is not a generic node/edge graph — the `DesignStack` /
  `DesignLayer` / `Occupant` shape uses framing concepts (depth position,
  layer, footprint), not generic nodes and edges.

# Historical / Snapshot Concerns

- When a Design is accepted, the specifics its components depend on (geometry,
  material, finish, extras, offering, pricing inputs) must be snapshotted so
  later catalog/price changes do not alter accepted work. Mechanism not decided.

# Open Questions

Tracked in [`../OPEN_QUESTIONS.md`](../OPEN_QUESTIONS.md) under "Design &
framing components". **Settled** this round: how multiple components
express their spatial/structural relationship, and how that structure
derives both representations — see
[`../decisions/0015-design-component-stack.md`](../decisions/0015-design-component-stack.md).
Still open: the base reference question, lifecycle states, and the rest of
the items tracked there.

# Pseudocode Sketch

_None yet — the visualizer / rendering mechanism is explicitly deferred._
