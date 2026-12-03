# 0014 — FLOAT mouldings have a rabbet after all; `float gap` renamed to `float_reveal`

Status: accepted (first pass — Phase 1 revision). Date: 2026-12-03.

## Context

ADR 0001 settled FLOAT mouldings as having **no rabbet at all** — only
`internal height` (float board to moulding face) and `float board
thickness`. While specifying the Design component-stack model (ADR 0015),
working out exactly how a float frame's float board/panel relates to the
stack surfaced a gap in that model: float frames do, physically, have a
small rabbet that the float board (or a solid panel, if the designer
substitutes one) sits in. Its exact depth is a fact the woodshop needs at
production time to size the float board/panel correctly — it's not
something the existing fields let you compute.

Separately: the gap between the edge of the artwork/mat and the inside of
the float moulding has so far been called `float gap`. Renaming it to
`float_reveal` describes the dimension more precisely — it's literally the
reveal seen around the floated piece.

## Decision

**A FLOAT moulding does have a rabbet.** The float board, or a **solid
panel** used in its place, sits in this rabbet. This revises ADR 0001's "no
rabbet" invariant — it does not merely reinterpret it.

**The rabbet's exact depth is primarily a production / work-order fact**,
not a day-to-day design concern: the woodshop needs it to size the float
board or panel correctly once a Design is accepted.

**At design time, the dimensions that actually matter remain:**

- **`internal height`** (unchanged field, clarified anchor) — the distance
  from the **top of the rabbet** (where the float board's top surface
  sits once installed) to the face of the moulding. Determines how far the
  float frame stands proud of the floated stack.
- **`float_reveal`** (renamed from `float gap`) — affects the frame's
  overall finished size.

**`float gap` is renamed to `float_reveal` everywhere it appears** —
`DesignMoulding`, `Moulding`, `overview.md`. Same concept, same 1/4"
default, no behavior change — just a better name.

**Left open, not decided by this ADR:** the exact shape of the new
FLOAT-rabbet field — a single `rabbet_depth`-style field, or a depth +
height pair paralleling STANDARD's `rabbet depth` / `rabbet height`? Does
it replace, relate to, or sit independently alongside the existing `float
board thickness` and `internal height` fields? Flagged for a later pass.

## Alternatives considered

- **Keep "no rabbet" and treat float-board sizing as a derived value.**
  Rejected — it's a real, per-Moulding fact the shop needs recorded (how
  deep the rabbet is cut), not something computable from `internal height`
  or `float board thickness` alone.
- **Keep the name `float gap`.** Rejected — `float_reveal` names the
  dimension (the visible reveal gap around the floated piece) more
  precisely, with no change in meaning or default.

## Consequences

- `moulding.md`'s FLOAT-only attributes section gains the rabbet fact
  (field shape marked open); its Business Rules section loses the absolute
  "a FLOAT moulding has no rabbet" claim.
- `float gap` → `float_reveal` in `moulding.md`, `design-moulding.md`, and
  `overview.md`.
- `docs/decisions/0001-moulding-geometry-and-tooling-work.md` gets a
  trailing correction note pointing here, per the existing convention (see
  the corrections already appended to 0004 and 0007) — its original body is
  left as historical record, not rewritten.
- **Not implemented.** `backend/frameshop_pricing/geometry.py`'s "FLOAT
  mouldings have no rabbet" comment and the underlying model are now stale
  relative to this decision; reconciling the implementation is a future
  IMPLEMENT-phase follow-up, explicitly out of scope here.
- This ADR is a prerequisite for ADR 0015 (the Design component-stack
  model), which uses `float_reveal` and the FLOAT rabbet fact in its
  float-board footprint formula.
