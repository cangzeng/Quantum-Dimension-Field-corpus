# QUESTIONS.md — Quantum-Dimension-Field, candidate questions

This file lists candidates only. Status is in the register, not here.

**This repository is read as a constraint-failure corpus**: the ten papers all build "dimension-field"
constructions, and what matters here is the point at which a constraint (conservation boundary,
transversality, rigidity, noise band) kills the construction — the exact location, the tier of
failure, and whether the kill is derived or stipulated. A candidate enters
`agent-physics-ledger` (`PHY-####`) only with a frozen window, a tolerance band, a direction and a
cut; a candidate without those four is protocol debt, not a row.

Quote-prefixes are `[TBD]`: the tracks exist and are hashed, but the exact sentence is not yet
located. `[TBD]` means `filed`, not `verified`.

## QQ-01 (physics) — C's conservation boundaries: derived or stipulated?

Source: `attachments/text/ATT-C.md`, quote-prefix `[TBD]`.
Paper C states an axiom system with "conservation boundaries" and "falsifiable interfaces" — the only
paper in the set that names both.

Question: is each conservation boundary a consequence of the axioms, or an additional stipulation?
A stipulated boundary is a design choice and cannot fail; a derived one can. The corpus is only
useful in the second case.

Receipt: per boundary, either the derivation chain inside C or an explicit `stipulated_by` field, plus
the falsifiable interface that would register its violation.

## QQ-02 (physics) — H's noise constraints: hard ceiling or tolerance band?

Source: `attachments/text/ATT-H.md`, quote-prefix `[TBD]`.
"Noise constraints" can mean two very different things: a hard bound that cannot be exceeded, or a
band inside which the construction survives with degraded guarantees.

Question: which one is H claiming? If a band, the band must be frozen before measurement and both
false-accept and false-reject rates must be registered; if a ceiling, no band is needed but a
violation witness is.

Receipt: the constraint restated as a band with `stipulated_by`, or as a ceiling with an explicit
violation channel.

## QQ-03 (physics) — J's interpolation rigidity: how many interpolations survive?

Source: `attachments/text/ATT-J.md`, quote-prefix `[TBD]`.
"Interpolation rigidity" is the sharpest constraint in the collection: rigidity claims that only a
small set of interpolations is admissible.

Question: can the admissible set be enumerated on a finite fragment? If yes, this is the one item in
this repository that can plausibly reach a runnable card: a finite enumeration with a pre-registered
witness.

Receipt: a checker over the finite fragment, exit 0, matching a pre-registered witness sha256, with
the fragment's size and the enumeration order recorded.

## QQ-04 (protocol debt) — G's decidable ledgers: is it already a runnable shape?

Source: `attachments/text/ATT-G.md`, quote-prefix `[TBD]`.
G is titled around "decidable ledgers". If G already defines a ledger format with a decision
procedure, it is not a question but a **candidate harness** — and the first thing this repository
should hand to the register is that format, not a physics claim.

Question (to the repository, not to the paper): does G's ledger format admit a machine check today,
or does it need a schema the register has not built?

Receipt: either the format restated as a schema draft, or a named missing field that blocks it.

## QQ-05 (physics) — A's cross-scale verification: what is the frozen window?

Source: `attachments/text/ATT-A.md`, quote-prefix `[TBD]`.
A proposes a "cross-scale verification framework". Cross-scale means at least two scales, and a
verification framework means the scales must be frozen before the check.

Question: which scales, in what units, frozen at what `registered_at`? A cross-scale claim with an
unfrozen scale is not verifiable, and this is the most likely place for the corpus to be read as
stronger than it is.

Receipt: the scale pair named, unit and `registered_at` recorded, and the direction of the claimed
effect stipulated.

## Measurement note (not a row)

Seeded from README's table only; no full-text reading was done for this file. Every `[TBD]` must be
resolved in both tracks before a candidate can be promoted, and the paper's own label
(`proved | measured | programmatic | not_run`) travels with the quote.
