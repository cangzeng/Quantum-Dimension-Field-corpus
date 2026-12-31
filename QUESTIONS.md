# QUESTIONS.md — Quantum-Dimension-Field, candidate questions

This file lists candidates only. Status is in the register, not here.

**This repository is read as a constraint-failure corpus**: the eighteen papers all build "dimension-field"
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

## K–R candidate questions (math)

The eight items below are mined from the open-problem sections of papers K–R. All eight pass the
math court test: the objects are finite matrices, polynomials, or finite abelian groups; closure is
an exact computation or proof, with no unobserved measurement and no future observation window.
They are registered in `agent-math-ledger` as bounded-calibration rows, not as solved claims.

### QDF-K1 (K, math) — arbitrary subgrid rank and character-set pairs on Z2 × Z2 and Z2 × Z4
Locator: K §7.4 O-5. For an arbitrary sample subset `T ⊂ G` and character set `Ω` on `G = Z2 × Z2`
or `Z2 × Z4`, enumerate the rank types of all `(T, Ω)` pairs and separate them from the subgroup
case of Theorem 6.3. Receipt: a finite exact rank census over Q(i), with ranks recomputable.

### QDF-L1 (L, math) — repeated-node confluent exponential sums
Locator: L §7 Table 7 O-2 and Example 6.2. Standard Prony accepts an invertible Hankel matrix but
the resulting node polynomial has a repeated root; determine the Hankel factorization and
certificate for Jordan-block repeated roots. Receipt: exact Hankel determinants and repeated-root
certificates over Q for `μ_k = k·1^k`, or a counterexample.

### QDF-M1 (M, math) — exact interior maximum of the Lebesgue function
Locator: M §6.4 O-2. The bound `2n − 1` is only an upper bound; find the exact interior maximum
`max_{x∈[0,n−1]} Λ_n(x)` or a recurrence/inequality proving its structure. Receipt: certified
rational enclosures of all interior extrema for a registered range of `n`, or a recurrence proof.

### QDF-N1 (N, math) — confluent nodes and derivative evaluation
Locator: N §6.5 O-3. Replace nodes by multiplicity nodes and ordinary evaluation by Hermite
derivative evaluation; derive the confluent gap Toeplitz matrix and its rank formula. Receipt: the
confluent gap matrix and exact rank checks on finite multiplicity-node instances.

### QDF-O1 (O, math) — zero geometry for non-equal-multiplicity grids
Locator: O §5.4 O-3. For root-of-unity grids with unequal multiplicities `k_j`, classify the zero
pattern `q_r = 0` and the kernel-basis shape beyond Theorem 3.1's rank formula. Receipt: an exact
coefficient census of `Q(t)=∏(t−ζ_j)^{k_j}` and the induced zero-pattern classes for small `n`.

### QDF-P1 (P, math) — rank spectrum and minimal positive rank as gap positions vary
Locator: P §5.4 O-3. For fixed `n,k,D`, let the gap set `G` range over all `D`-subsets; determine
the full rank spectrum, the minimal positive rank and the number of gap sets per rank. Receipt:
an exact rank census on registered small `(n,k,D)` instances.

### QDF-Q1 (Q, math) — non-equal-multiplicity grids
Locator: Q §5.4 O-1 / Y-2. For unequal multiplicities `k_1,…,k_a`, decide whether each Schur block
still admits a full-rank determinant as a Schur dimension times a node factor. Receipt: exact
determinants/ranks for registered unequal multiplicity vectors, or a counterexample.

### QDF-R1 (R, math) — intra-block rank and Schur block decomposition for non-equal weights
Locator: R §7 R-1. For `n≤4` and `κ_j∈{1,2}`, compute determinants/ranks of Toeplitz submatrices
of each descending block and test a generalized Schur-function value, or construct the first
counterexample with the forcing coefficient `q_u`.

## Measurement note (not a row)

The QQ-01..QQ-05 items above were seeded from README's table only and retain `[TBD]` quote-prefixes;
they are not promoted by this update. The K–R items are anchored to the added text tracks
`attachments/text/ATT-K.md` … `ATT-R.md` in this commit. Every quote must be checked in both tracks
before a candidate is promoted, and the paper's own label
(`proved | measured | programmatic | not_run`) travels with the quote.
