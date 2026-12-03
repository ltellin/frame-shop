# 0015 — Design's component structure is a layered stack

Type: Domain Design Decision

Status: accepted (first pass — Phase 8/9). Date: 2026-12-03.

## Context

Phase 8 (`Design`) and Phase 9 ("relationship between a Design and its
multiple framing components") had both been unspecified placeholders.
Two concrete open questions blocked them: how multiple components in one
Design (DesignMoulding, and future siblings — mats, backing, glazing,
spacer, strainer, float board) express their spatial / structural
relationship (`OPEN_QUESTIONS.md` #15), and how that structure can derive
*both* an outward-to-inward representation and an exploded technical
schematic without being locked to one (#16) — without resorting to a
generic node/edge graph, which `AGENTS.md` explicitly forbids.

The owner worked out a concrete model, building it up from a worked
example: a floated, mat-mounted piece of art, with a window mat, backing,
and glazing added on top, then generalized to cover auto-sizing and float
frames.

This decision depends on ADR 0014 (`float_reveal`, and the FLOAT-rabbet
fact) for its float-board formula to be well-defined.

## Decision

**A Design's component structure is a layered stack:
`DesignStack` → `DesignLayer` → `Occupant`.**

- A **`DesignStack`** is an ordered sequence of `DesignLayer`s, indexed by
  depth from the back (the wall side, index `0`) toward the front.
- A **`DesignLayer`** holds one or more `Occupant`s sharing that depth
  index, sub-positioned (`.0`, `.1`, …) when multiple things sit
  side-by-side in-plane at the same depth (e.g. a window mat and the art
  it frames). A layer's thickness is `max(occupant thicknesses)`. The
  stack's total thickness is the sum of every layer's thickness — this is
  what gets checked against the frame's rabbet height.
- An **`Occupant`** is either the framed subject (Artwork, or none at all
  for an empty frame or a Product-centered Design — see ADR 0013) or a
  **`DesignComponent`**: Mat, Backing, Glazing, Spacer, Strainer,
  FloatBoard/SolidPanel, and other future siblings already named in
  `design.md` (fillets, fabric, mounting).
- Each `DesignComponent` carries a **`thickness`** and a **`footprint`**
  that is either:
  - **explicit** — stated outer dimensions, plus an opening for a window
    mat, or
  - **derived** — every layer's footprint *except the artwork layer*
    automatically matches the stack's largest outer footprint established
    so far, unless the designer explicitly overrides it.
- A **Spacer** auto-positions at the **outermost** layer, regardless of
  where it's added.
- A **frame moulding** (STANDARD or FLOAT) is **not** itself a
  `DesignLayer` inside the main stack — it **wraps the stack's
  perimeter**, offset outward by `float_reveal` (zero for a STANDARD
  frame — carried here as a working assumption, not separately
  confirmed).
- **For FLOAT frames specifically:** the float board (or a solid panel,
  if the designer substitutes one) is the **bottommost** `DesignLayer`
  (depth index `0`) of the main stack. Its footprint extends beyond the
  rest of the stack's footprint by `float_reveal + rabbet_depth`, in both
  directions — sized so it reaches under the reveal gap and seats fully
  in the float frame's rabbet (see ADR 0014).

### Worked example

Starting from a 12"×12" piece of art, building outward:

1. Art alone: `layer 0` = art (12"×12").
2. A float mat is added beneath the art: `layer 0` = float mat, `layer 1`
   = art.
3. A window mat is added on top of the float mat, around the art's
   border (bringing the outer footprint to 14"×14"): `layer 1` now has
   two occupants — `layer 1, position 0` = art, `layer 1, position 1` =
   window mat. `layer 0` (float mat) auto-matches the new 14"×14"
   footprint.
4. Backing and glazing are added: `layer 0` = backing (14"×14",
   auto-matched), `layer 1, position 0` = float mat, `layer 2, position
   0` = art, `layer 2, position 1` = window mat, `layer 3` = glazing. The
   frame wraps the whole stack's perimeter.

## Alternatives considered

- **Option B — a flat `StackEntry` list**, each entry addressed by a
  `(depth_index, position_index)` pair, with no separate `Layer` object.
  Fewer classes, and maps directly onto the `L<n>.<m>` notation used while
  thinking this through out loud. Rejected in favor of the three-tier
  shape above: layer-level derived values (max thickness, the matched
  footprint) need a stored home, not a value recomputed by grouping every
  time they're needed.
- **A generic node/edge graph.** Not seriously considered — explicitly
  excluded by `AGENTS.md`'s domain guardrails regardless of its fit.

## Consequences

- Resolves `OPEN_QUESTIONS.md` #15 and #16 (first pass).
- `design.md` moves from "not yet specified" to "specified (first pass)."
- `design-moulding.md`'s own mirrored open question ("how do multiple
  DesignMouldings express their spatial relationship") is resolved by this
  general, Design-level mechanism — it is not something DesignMoulding
  needs to solve on its own.
- **Not addressed by this decision:** `OPEN_QUESTIONS.md` #17 (the base
  reference a Design's structure is built around — piece / sight / glass
  / rabbet size, fixed or switchable) remains explicitly open.
- **Not confirmed:** whether a STANDARD frame gets the same
  zero-offset perimeter-wrap treatment as a FLOAT frame — carried as a
  working assumption only.
- **Not decided here:** the exact FLOAT-rabbet field shape — that's ADR
  0014's open item.
- **Explicitly deferred:** any visualizer / rendering mechanism. This ADR
  settles the data representation only; the owner does not want to design
  the cross-section / head-on visualizer until the representation is
  solid.
- **Not implemented.** No code changes — this is a SPECIFY-phase decision
  only.
