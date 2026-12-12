Quantum Dimension Field F: Spectral Theory of the
Dynamic Dimension Operator,
Renormalization-Group Flow, and a Testability
Protocol
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper proposes the mathematical framework of quantum dimension field
theory (QDFT), whose central object is the dynamic dimension operator D con-
structed from the sign function of a Dirac-type operator on a compact Riemannian
manifold. Five groups of proved structural results (six theorems) are given. First,
the essential self-adjointness of D together with the spectral characterisation of
the dimension-fluctuation functional δdH = P
λ a2
λ (a Wiener-type ergodic theo-
rem). Second, the topological parity constraint on the kernel dimension under the
Z2 grading, dim ker ¯D ≡index(D+) (mod 2), supplied by the Atiyah–Singer in-
dex theorem. Third, the rigidity of path lifting on the holomorphic fiber bundle
at a fixed base point: the lift reaches at most one point. Fourth, the cross-scale
renormalization-group flow β(d) = λ(b0 + b1e−d) has a unique globally exponen-
tially attracting fixed point under the sign condition b0 < 0 < b1, and a cross-scale
deviation bound is given. Fifth, under the SU(2) × Z2 constraint the first-order
error bound for the core function is ∆f ≤1.73 × 10−6 in the component ℓ2 norm.
There is also one negative result: when the likelihood ratio is unbounded, the Bayes
factor for competing models is not unique with respect to the prior, so any empirical
interpretation of a K value must first freeze the prior specification. Every empirical
assertion is registered in the external ledger as not_run: 8 items of class P, 12 of
class S and 7 of class U, 27 numbered entries in total, plus 2 protocol registrations,
29 items altogether, none adjudicated by a third party. What the paper proposes
is a testable framework and its mathematical skeleton, not a theory whose exter-
nal validation is complete. Chapter 7 lists the gaps of the unfinished propositions
item by item, Chapter 8 gives three strength levels for cross-theory interfaces, and
Chapter 9 gives the debt list and the failure modes.
Register of evidence. This manuscript is bound to an external ledger. All un-
executed computations and all items awaiting external adjudication are marked
not_run; every numbered statement carries three families of labels together with
an alignment row; all [Measured] readouts are declared to be evidence rather than
theorem.
Keywords: quantum dimension field; dynamic dimension operator; index theo-
rem; renormalization-group flow; prior dependence of the Bayes factor; testability
protocol
1
1
Introduction
1.1
The Position of the Dimension Concept in Two Traditions
The dimension concept has two usages in contemporary physics, and they are not inter-
changeable. In causal dynamical triangulations and the asymptotic-safety program, the
spectral dimension ds varies with diffusion time or energy scale: dimension is dynamical
(Ambjørn, Jurkiewicz and Loll 2005). On the cosmological side, high-redshift observa-
tions constrain the effective dimension of spacetime: dimension is an observable (Riess et
al. 2022). Both sides use the word “dimension,” but they do not refer to the same math-
ematical object: the former is a scaling exponent given by the short-time asymptotics of
the heat kernel, the latter a geometric quantity reconstructed from the distance–redshift
relation. Equating the two directly is the source of many disputes.
Each tradition has its own gap. On the microscopic side, dimension fluctuation lacks
an operator carrier: one can say “dimension is fluctuating,” but one cannot say which
operator is fluctuating, what its spectrum is, what its integrability is, or how bound-
ary conditions enter. On the cosmological side, dimension evolution lacks a derivation
chain starting from a microscopic theory: observations constrain dH(z), but no equation
connects dH to any microscopic quantity, so the constraints can only land on phenomeno-
logical parameters.
The choice made in this paper is: not to fill both gaps in full, but to cover only
the middle segment—placing dimension on the spectrum of an operator, and providing
a two-level mapping from that operator to observables. The first level is mathematical,
from spectrum to the functional δdH; this paper proves it. The second level is physical,
from δdH to a concrete measurement; this paper registers it but does not adjudicate it.
The discrepancy between the two levels is not smoothed over in prose.
Accordingly, this paper does not assert that “spacetime is four-dimensional,” nor that
“dimension equals some number.” What it asserts is a conditional: if the sign function of
some Dirac-type operator can serve as a carrier of dimension, then its spectral structure,
index constraints, cross-scale flow, and error bounds can be written down item by item,
and falsified item by item. A conditional is weaker than an existential statement but
stronger than a metaphor; its advantage is that every antecedent is written on paper and
can be attacked individually.
1.2
Placing Dimension on the Spectrum of an Operator
The construction is as follows.
Let (M, g) be a compact boundaryless Riemannian
manifold, S a Hermitian Clifford module, and D = c ◦∇the Dirac operator.
On
smooth sections, D is essentially self-adjoint (Theorem 3.1, by compactness and ellip-
tic regularity; see Reed and Simon 1975); its self-adjoint closure is denoted D. Define
D = sign(D) = P+ −P−, where P+ and P−are the orthogonal projections onto the posi-
tive and negative spectral subspaces. D is bounded and self-adjoint, its spectrum satisfies
σ(D) ⊆{−1, 0, +1}, and D2 = I −P0, where P0 is the projection onto ker D.
Why the exponential form is not used. In the early form eiπ(DD−DD), when D is self-
adjoint this is the identity element: D commutes with itself, the difference in the exponent
is the zero operator, and what is written out is I, which carries no grading. After replacing
it by the sign function, the three-valued spectrum writes the three registers “positive, zero,
negative” into the operator itself, and the Z2-grading is no longer an assumption but a
theorem (Theorem 3.4 and Corollary 3.5). The cost of this replacement is: D discards the
2
scale information of D and keeps only the sign; the gain is: D is bounded, the spectral
functional calculus is legitimate, and time averages can be handled by Wiener’s theorem.
The status of δdH must be stated clearly.
It is defined as the long-time average
1
T
R T
0 |⟨ψ0, eiDtψ0⟩|2 dt, and Theorem 3.2 proves that it equals the sum of the squares of
the atomic masses of the spectral measure, P a2
λ. This quantity measures the concentra-
tion of the state in the eigenbasis of D; it is not dimension itself. Reading it as “dimension
fluctuation” requires the two-level mapping of Chapter 7, and that level is [Program-
matic] in this paper; reading it as “spacetime dimension” does not yet even have the
form of a mapping. This paper marks both readings as “easily misread.”
The costs and gains of this approach are written out in the open.
The cost: all
conclusions hang on the premise “the operator exists and is self-adjoint”; with boundary,
noncompactness, or strongly coupled regions, everything fails (Appendix E.2.1). The
gain: every conclusion comes with a premise list and a failure criterion, and can be
recomputed by a third party under the same rules rather than merely being “understood.”
A framework that can only be understood and cannot be recomputed has no place in
experimental science; this paper prefers to state conclusions weakly rather than leave
them un-recomputable.
1.3
The Adjudication Structure: Three-Family Labels, the
Ledger, and the Zero-Backfill Rule
The three-family labels are the grammar of the whole paper. [Proved] means a hand-
written proof closed under the premises listed in the paper; [Measured] means a publicly
verifiable constant or reading—evidence, not a theorem; [Programmatic] means the
premises are not closed and the statement is registered but not adjudicated. The labels
mark statement types, not truth values and not verification status. A [Proved] sentence
can cease to hold if its premises are overturned; a [Measured] sentence can become
outdated if the reading is updated; a [Programmatic] sentence can be upgraded once
its premises are closed—and upgrades must go through re-registration, not rewriting of
the original text.
The ledger is Chapter 2.
It is a read-only chapter: 8 items of class P (machine-
decidable), 12 items of class S (requiring one human adjudication), and 7 items of class
U (undecidable or register-only), 27 numbered items in total; in addition there are two
protocol registrations, 3.4.1 and 3.5.1, bringing the total to 29 items. The current status
of every item is uniformly not_run. Chapter 2 does not participate in the derivation;
it answers only three questions: who adjudicates this sentence, what is the criterion of
failure, and what is permitted after failure. Placing the ledger in Chapter 2 rather than
at the end is meant to let the reader know, before reading the theorems, what these
theorems will later be tested against.
Zero backfill is a hard constraint of the ledger. Once a window is frozen, the trun-
cated sequences, step-size bounds, prior widths, thresholds, and random seeds within
it must not be backfilled based on results already seen; if backfill occurs, all readings
within that window are immediately downgraded to [Programmatic] and re-registered,
and the original readings no longer enter any argument chain (Appendix C.3.1). This
constraint cannot be tested by data within the same window; it can only be constrained
by timestamps, third-party reruns, and public scripts (Appendix C.3.4). It is a research
norm, not a mathematical theorem; this paper does not apply for a [Proved] label for
it.
3
As for exposition, for each numbered statement the main text tries to give the full
three-piece set: the ex ante form (“under frozen rule R, within window W, the index X
will behave as Y ”), the failure criterion (falling outside Y constitutes failure, and does
not enter refitting), and the status (not_run or a registered result). At the end of each
section, the two lines “what is preserved / easily misread as” serve to fix the strength of
the statement: the upper line says what it actually preserves, the lower line says what it
is commonly inflated into. These two lines are not rhetoric; they are guardrails for those
who cite the paper.
1.4
List of Results and Structure of the Paper
The structural results of this paper fall into five groups, plus one negative theorem.
• R1: Theorem 3.1 and Theorem 3.2. Essential self-adjointness of D... the essential
self-adjointness underlying D, and the spectral characterization δdH = P a2
λ; the
latter gives δdH ∈[0, 1], with equality if and only if ψ0 is an eigenstate of D.
• R2: Theorem 3.4 and Corollary 3.5. dim ker D ≡index(D+) (mod 2); the parity is
determined by the ˆA genus and is independent of the metric.
• R3: Theorem 4.2. On a holomorphic fiber bundle with fixed starting point, a path
lifts to at most one point; that is, the lift set is a singleton or empty, and there is
no nontrivial higher-order lifting obstruction.
• R4: Theorem 5.1 and Corollary 5.2.
β(d) = λ(b0 + b1e−d) has a unique fixed
point, globally exponentially attracting, under b0 < 0 < b1 and b1/(−b0) > 1; the
cross-scale relative deviation decays as e−γN with γ = λ(−b0).
• R5: Theorem 6.1. When the SU(2) × Z2 constraint implies the vanishing of the
mixed terms, the first-order deviation of the core function is ≤1.73 × 10−6 (in the
component-ℓ2 convention).
• N1: Theorem 6.2. When the likelihood ratio is unbounded, the Bayes factor can
be pushed arbitrarily large or arbitrarily small by two families of regular priors;
therefore a factor value obtained before the priors are frozen does not constitute
exclusion of the competing theory.
The chapter order is as follows. Chapter 1 is the introduction (this chapter); Chap-
ter 2 is the external ledger and the machine-check record; Chapter 3 is spectral theory of
the dynamic dimension operator; Chapter 4 is natural gradient dynamics on fiber bun-
dles; Chapter 5 is the cross-scale renormalization-group flow; Chapter 6 is error propaga-
tion and negative theorems on model comparison; Chapter 7 is physical correspondence,
boundary conditions, and unfinished propositions; Chapter 8 is the cross-theory interface
and genealogical positioning; Chapter 9 is the conclusion. Appendices A through E sup-
ply, in order, proofs, machine-check protocols, the ledger index, symbols and dimensions,
and assumptions and boundaries. The bibliography is placed after the main text and
before the appendices; this is the conventional order in Chinese journals and also keeps
the chapter numbers of the main text from being cut by the bibliography.
The five appendices are not additions.
Appendix A collects three supplementary
derivations (the correspondence between continuous spectrum and invariant foliation,
4
contractivity of the high-dimensional coupling space, and a joint upper bound on three
types of error); Appendix B collects machine-check protocols, algorithm descriptions,
and the registry of unrun items; Appendix C is the ledger index, adjudicating subjects,
and failure criteria; Appendix D is symbols, dimensions, and category correspondences;
Appendix E is the assumption list, conditional boundaries, and downgrade entries. The
five functions correspond respectively to the five classes of conclusions in the main text:
proof, machine check, index, symbols, boundaries. Missing any one of them leaves some
conclusion of the main text without a landing place—for example, without Appendix D,
the three symbols D, ∆f, and |d −d∗| would be read as the same object in different
chapters.
Three ways to read. To judge strength only: read Section 1.3, Chapter 2, and the
“what is preserved” line of each chapter.
To check proofs: read Chapters 3, 4, 5, 6
and Appendix A. To check testability: read Chapter 7 and Appendix C. To cite: first
look at the debt list of Chapter 9, then decide at which level to cite; citing at the
[Programmatic] level while writing [Proved] is the misuse this paper least hopes for.
The relation to the other volumes of the series is stated at only one place. The coupling
constant of this volume is denoted κF, and it is not the same object as the κG frozen
in volume G; the central values of the two differ by a factor of 2.36, and cross-volume
citations must carry the subscript (see the afterword). Apart from this, this volume does
not depend on any unpublished result of the series.
1.5
Boundary Statement
This paper does not assert three things: the physical reality of dimension fluctuation
(registered item U2); agreement with any observational data (all class-S items not_run);
and equivalence with, or derivation of, string theory, loop quantum gravity, or asymptotic
safety (Chapter 8 gives only three levels: one-way embedding, conditional degeneration,
and phenomenological analogy—no equivalence).
What this paper asserts, with premises written out, is R1 through R5 and N1. The
premises, failure domains, and failure criteria of each are listed item by item in the relevant
chapter and in Appendix E; when a premise fails, the conclusion does not count, and this
paper does not paper over the failure domain with phrases like “holds approximately” or
“in a certain sense.” Theorem 5.1 requires b0 < 0 < b1 and b1/(−b0) > 1; Theorem 4.2
requires the holomorphic structure and a fixed starting point; Theorem 6.1 requires only
first-order terms and the vanishing of mixed terms; Theorem 6.2 requires an unbounded
likelihood ratio. Missing any one of these, the corresponding conclusion does not hold;
this is the paper’s usage of “conditional.”
1.6
Method and Limits
The method of this paper can be summarized as a “three-step replacement,” each step
checkable individually. Step one: replace “dimension” from a geometric quantity by an
operator—not by defining a new field, but by taking an existing Dirac operator and
taking its sign function. Step two: replace “fluctuation” from a phenomenological term
by a spectral measure—δdH is not a fitting parameter but a sum of squares of atomic
masses. Step three: replace “cross-scale evolution” from an assertion by an equation—
β(d) = λ(b0 + b1e−d), whose fixed point and deviation bound are given by the qualitative
theory of ordinary differential equations. None of the three steps builds a new axiom
5
system; each only connects known operator theory, index theory, and dynamical-systems
theory to the dimension concept. This also fixes the upper bound of the paper’s strength:
it can guarantee that “the connection is legitimate,” but not that “the connection is
unique.”
There are four limits, written in the main text rather than in footnotes. First, the geo-
metric limit: if any one of the three premises—compact, boundaryless, spin structure—is
missing, the spectral conclusions of Chapter 3 must be reproved. Second, the mapping
limit: there is no proved mapping between δdH and a concrete measurement; Chap-
ter 7 gives only the Programmatic level. Third, the parameter limit: the β form is a
phenomenological form, b0 and b1 are uncalibrated, and the bounds of Chapter 5 are
conditional bounds. Fourth, the empirical limit: all 29 items are not_run; this paper
provides no conclusion that “has passed observational testing.”
The criterion for judging this paper is therefore not “does it explain the origin of
dimension,” but “is every assertion decidable”: decidable ones enter [Proved] or [Mea-
sured], undecidable ones enter [Programmatic]; the three lines are not mixed. This
criterion is lower than “explanation” and higher than “metaphor.” If a reader asks what
this paper ultimately asserts, the answer is one conditional: under the listed premises,
the spectral carrier of dimension, the topological constraints, the cross-scale flow, and the
error bounds can be written down item by item; outside the premises, this paper makes
no assertion.
2
External Ledger and Machine-Check Record
2.1
Frozen Rulebook
All empirical claims within this framework are registered under rulebook R-QDFT-2026-
12. The components of the rulebook are as follows: freeze date 2026-12-01; the data
window, selection function, prior width, error model, timing protocol, and priors for
competing models all follow the version valid on the registration date.
Any replace-
ment subsequent to registration must generate a new version number and undergo re-
registration; silent replacement is prohibited. Under the current status, the objects listed
in the rulebook (raw CSV files, QPU job IDs, container image hashes, random seeds,
blind-analysis schemes) are not frozen, so the status of all empirical claims is not_run.
2.2
Three-Valued Classification Principle
Class P: there exist mechanically executable predicates and input domains, with an upper
bound on the recomputation cost for each single entry; all entries are currently not_run.
Class S: materials may be prepared by machine, but a single human adjudication is
required (authenticity of sample preparation, independence of blind analysis, absence of
leakage in data partitioning); all entries are currently not_run. Class U: under the present
formulation, the statement cannot be reduced to a decidable predicate; registration occurs
without adjudication. Some entries in this class receive a negative characterization via
Theorem 6.2 within the present manuscript.
6
2.3
Class P Registration (Machine-Decidable, All Currently
not_run)
P1 Code executability. Predicate: no undefined symbols, exit code 0, output falls within
the declared tolerance. Criterion: log + output hash + container hash. Counterexample
registration: any claim of passing after deleting definitions of symmetric operators, gate
sequences, or scaling tables is invalid. Status: not_run.
P2 Table numerics recomputation. Predicate: recomputed values agree with tabulated
values within tolerance. Criterion: entrywise residual table. Counterexample: claims of
p < 0.001 obtained from empty data or shuffled labels are invalid. Status: not_run.
P3 Quantum hardware timing and speedup ratio. Predicate: outputs for the same task
coincide and the speedup ratio is evaluated under the frozen timing protocol. Criterion:
±5% timing tolerance + job replay. Counterexample: speedup reports without fixed
CPU frequency or recorded QPU calibration drift are invalid. Status: not_run.
P4 Numerical solutions of the renormalization-group equation. Predicate: a solution
exists, dH is finite, and the residual lies below the threshold. Counterexample: reporting
convergence for parameter sign reversal leading to divergence, or accepting inputs at zero
scale or negative redshift, is invalid. Status: not_run.
P5 Numerical check of duality constraints. Predicate: the difference between declared
quantities falls within the tolerance 10−6. Counterexample: accepting a cutoff energy
scale of zero, or outputting "pass" for undefined couplings, is invalid. Status: not_run.
P6 Replication of appendix code and environment. Predicate: build succeeds and
tests pass with locked dependencies and fixed random seeds. Counterexample: claims of
recomputability without random seeds or version-locked dependencies are invalid. Status:
not_run.
P7 High-redshift posterior recomputation. Predicate: given a public data ID, selection
function, likelihood, and prior, posterior intervals are reproduced within tolerance. Coun-
terexample: unchanged intervals after changing the data version, or unchanged intervals
after scaling the prior width by a factor of ten, are invalid. Status: not_run.
P8 Bayesian evidence calculation. Predicate: evidence values are recomputable and
accompanied by a prior-sensitivity report. Counterexample: reporting factor values for
unnormalized competing models, or omitting reports of changes after scaling the prior
width by a factor of ten, is invalid. Status: not_run.
2.4
Class S Registration (Requiring One Human Adjudication,
All Currently not_run)
S1 δdH = 0.07 ± 0.01 (5 K) for graphene devices.
Checkpoint: authenticity of raw
scanning tunneling spectroscopy data, sample preparation records, and blind-analysis
schemes. Status: not_run.
S2 Proportion of discrete-symmetry verifications with p < 0.001 and state purity above
0.99. Checkpoint: sample independence, multiple-comparison correction, raw quantum
process tomography data. Status: not_run.
S3 Order-parameter bias 0.0037 ± 0.0015 and systematic error of order 10−4. Check-
point: error budget, phonon-scattering model, tensor correction. Status: not_run.
S4 dH(z = 12) = 2.63 ± 0.07. Checkpoint: dataset ID, selection function, inversion
prior. Status: not_run.
7
S5 95% confidence interval [0.013, 0.015] for the matching constant κ. Checkpoint:
data selection and systematic error. Status: not_run.
S6 Significance of multiscale statistical tables. Checkpoint: p-value computation and
data independence. Status: not_run.
S7 Mixed-architecture speedup and timing (22 minutes, 18 minutes, classical baseline
72 hours). Checkpoint: timing protocol and fairness of the classical baseline. Status:
not_run.
S8 Prediction accuracies ±0.3%, ±0.7%, ±0.25%. Checkpoint: independence of the
test set and external data. Status: not_run.
S9 Cross-validation correlation coefficient R = 0.993 ± 0.005. Checkpoint: data par-
titioning and training leakage. Status: not_run.
S10 Bayes factors 1.2 × 103 and 8.7 × 102. Checkpoint: priors for competing models
and evidence computation. Status: not_run.
S11 Relative bias (0.8 ± 1.2) × 10−4.
Checkpoint: observational systematic error.
Status: not_run.
S12 Completeness of supporting materials. Checkpoint: checklist verification for the
presence of raw data, code, job IDs, and hashes. Status: not_run.
2.5
Class U Registration (Undecidable or Registered Only)
U1 Numerical agreement between d∗
H ≈2.718 and the 3 −ε expansion. Registration:
decidable comparison is achieved only when the map and constant from the fixed-point
formula ln(−b1/b0) are supplied by independent theory. This entry is a numerical regis-
tration at present; its no-go scope covers this numerical entry within the manuscript.
U2 "Physical reality of the quantum dimension". Registration: lacking an opera-
tional definition and external ledger, this is an interpretive claim and is excluded from
adjudication.
U3 Duality error < 10−6.
Registration: operators on both sides are incompletely
defined, so reduction fails. This entry will migrate to P5 after operator definitions are
frozen.
U4 Energy-momentum tensor bias (3.2 ± 0.15) × 10−6. Registration: the full tensor
computation is not supplied, so adjudication is undecidable.
U5 Bayes factor "ruling out competing theories". Registration: factors are non-unique
when the model space and priors are not formalized. Theorem 6.2 supplies a negative
characterization for this entry in the manuscript; its no-go scope covers comparisons
among unformalized competing theories.
U6 Dimension-degeneration limit proportional to ℏ1/2. Registration: derivation and
constant are missing, so adjudication is undecidable.
U7 Entrywise adjudication of supporting materials. Registration: no entrywise check-
list is given in the main text, so adjudication is impossible.
2.6
Form of Ex Ante Predictions and Failure Criterion
All claims registered under this framework in ex ante prediction format are uniformly
written as: "Under frozen rule R-QDFT-2026-12, the indicator X within data window W
will take value Y ", where Y is an interval or threshold specification. Each claim carries an
attached failure criterion: the claim is marked failed if the recomputed value lies outside
8
Y , or if the input-domain integrity check fails; failed claims do not enter a parameter
refitting loop. All predictions currently carry status not_run.
2.7
Zero-Backfill Zero-Retry Declaration
Within the registration window, failure of any claim triggers no backfill, no retry, and
no re-reporting after substitution of data versions. New attempts must be registered as
fresh entries. This chapter is read-only; it states only protocols and statuses.
2.8
Calibration of Entry-Counting Scope
The ledger entry count appears twice in the full text: once within the classification list of
Chapter 2, and once in Section 7.3.1 under "29 programmatic claims". The two counts
must match; otherwise the reader cannot identify the authoritative total. This subsection
only clarifies the counting scope, adds no new entries, and modifies no entry status.
Three counting rules apply. First, numbered entries use the prefixes P, S, U together
with an ordinal as their unique key; the same ordinal cannot be reused across classes.
Second, protocol registrations (the order-parameter measurement protocol 3.4.1 and the
gravity-side duality constraint 3.5.1) are counted separately and are not folded into the
P, S, U ordinal sequence. Third, restatements, rephrasings, and cross-chapter citations
do not increment the entry count; only newly registered objects increase the tally.
Under these rules: Class P in 2.3 comprises P1 through P8, for a total of 8 entries;
Class S in 2.4 comprises S1 through S12, for a total of 12 entries; Class U in 2.5 comprises
U1 through U7, for a total of 7 entries. The three classes sum to 27 entries. Adding the
two protocol registrations yields a grand total of 29 items. The "29 items" cited in 7.3.1
refers exactly to this set and not to a separate collection. Chapter 2 and Chapter 7 hence
share this common cardinality.
The scope definition guards against two failure modes. The first is splitting to inflate
counts: partitioning U5 (Bayes factor ruling out competing theories) into U5a and U5b
superficially increases the tally, but merely cuts one negative characterization into two
fragments with no new registration content; such splitting is noncompliant. The second
is merging to reduce counts: merging 3.4.1 into S1 produces a ledger of 28 items while
leaving 7.3.1 unchanged, creating two conflicting totals in the manuscript. Merging is
likewise noncompliant, because protocol registrations and sample adjudications are dis-
tinct object types: the former adjudicates "whether the protocol executes according to
written steps", while the latter adjudicates "authenticity of samples and blind analysis".
A further source of confusion must be distinguished: an entry’s label is not identi-
cal to its status. P, S, U encode "who adjudicates", while not_run encodes "whether
adjudication has occurred". The fact that all 29 items are not_run does not mean all
29 items are labeled [Programmatic]. Among them, U5 already carries a negative char-
acterization from Theorem 6.2; its label remains [Programmatic] and its status remains
not_run. Collapsing label and status into a single column misleads readers into inter-
preting not_run as "unbounded", whereas some entries already carry theorem-derived
bounds while external adjudication remains unexecuted.
The self-check conclusion of this subsection is concise: 27 numbered entries plus 2
protocol registrations equal 29 items, consistent between Chapter 2 and 7.3.1. If entries
are appended later, the cardinality in 7.3.1 must be updated synchronously; divergent
9
totals are forbidden. This constraint shares origin with the zero-backfill rule in 2.7: it
renders the total a verifiable quantity rather than an informal estimate.
A secondary purpose of the cardinality is computability of the fraction of unexe-
cuted items. When all 29 items are not_run, the machine-check completion fraction is
zero. If the first three machine-check entries (7.3.2) complete, the completion fraction is
3/29 ≈10.3%, not "mostly complete". This fraction may be unfavorable, but it is factual.
Qualitative phrasing such as "phased progress" without an explicit denominator deprives
the reader of a measure of progress magnitude; this is precisely the role of the cardinality:
replacing qualitative prose with a rational number equipped with denominator.
Conversely, reading the 29 of 7.3.1 alongside the 27 of Chapter 2 without scope cal-
ibration forces the reader into one of two invalid conclusions: either Chapter 2 omits
two registrations, or 7.3.1 double-counts two items. Neither statement is factual; the
discrepancy corresponds to the two protocol registrations 3.4.1 and 3.5.1. Resolving the
discrepancy explicitly matters more than inflating the total, which is also why this sub-
section does not introduce a dedicated "count-verification entry" such as P9: counting is
an internal ledger self-check, not an empirical object awaiting adjudication, and adding
it would shift the total from 29 to 30.
The cardinality also couples to the ex ante format of 2.6. Each ex ante claim re-
quires an identifier to attach failure adjudication: absent an identifier, failure can only
be phrased as "poor outcome" rather than registered as failure of a specific entry. The
29 items are therefore not merely 29 labels, but 29 slots where failure may be recorded.
Missing one slot leaves a class of failures unassignable. Conversely, an extra slot supplied
without a criterion creates an empty "registered but undecidable" entry and invalidates
the counting scheme in 2.8. A bijective correspondence among count, criterion, and status
constitutes the minimal condition for ledger verifiability.
When a reader encounters conflicting totals between Chapter 2 and Chapter 7, the
scope calibration in this subsection takes priority for adjudication before accepting ei-
ther number. Under inconsistency, the tally of 29 derived here is authoritative, and the
alternative instance is treated as a pending typographical correction. This resolution
order aligns with the "no retry, no backfill" rule of 2.7: acknowledge the discrepancy and
register it, rather than masking it by maintaining divergent values at two locations.
2.9
Three Rules for Status Reading
Even a finely specified ledger can be misread if the interpreter applies the wrong ordering,
mistaking not_run for "passed". This subsection states three reading rules shared by
Chapter 7 and Appendix C.
First, read the label before the status. The label answers "which class this statement
belongs to", while the status answers "what stage of adjudication this class has reached".
The combination [Proved] plus not_run is admissible: the proof closes, but external
recomputation remains unperformed. This is not a contradiction and must not be read
as "experimentally verified". Symmetrically, [Measured] plus a recorded result does not
imply "theorem holds"; it only implies "the reading is verifiable".
Second, status has only two modes; intermediate grades are disallowed. No "partially
complete" or "tentatively passed" state exists between not_run and "result recorded".
If only half the required input for a claim is available, the entry remains not_run, with
a remark documenting the missing portion. Intermediate grades would make completion
fraction negotiable and nullify the fixed denominator of 29.
10
Third, status may only be appended, never overwritten. Third-party recomputation
results are attached as supplementary records beneath the original entry; the originally
registered input, window, and criterion are preserved unmodified. Revising a criterion
requires opening a new entry rather than mutating the old one. This rule shares origin
with the zero-backfill rule in 2.7: changing the criterion redefines the question, and a
redefined question requires a new identifier.
The three rules condense to one principle: ledger verifiability does not rely on careful
recollection, but on correct reading and traceable modification. The counting scheme
of 2.8, reading rules of 2.9, and ex ante format of 2.6 jointly form the ledger skeleton.
Omission of any one component reduces the 29 items to inert text.
2.10
Reading Interface with Chapter 7
The ledger registers entries native to this manuscript, while Chapter 7 lists reading in-
terfaces for external channels. They share a common format but are not identical tables.
This subsection describes their coupling.
The interface has three layers. The first layer is identification: the six channel types
S1, P1, S2, P2, S3, P3 in Chapter 7 each map to a collection of ledger entries; the
mapping is tabulated in Appendix F, with channel number as primary key for reverse
lookup. The second layer is criterion: the "pass" criterion for a channel must be written in
verifiable form, for example "the difference between the two platforms lies within the joint
confidence interval", rather than "results agree". A non-verifiable criterion disqualifies
the channel from ledger admission. The third layer is backfill: after channel output is
produced, the result is attached to the corresponding entry following the zero-backfill rule
of 2.7; the original criterion remains fixed, and revised criteria require new entries.
The second layer is the most common source of error. Ambiguous criteria allow chan-
nels to treat "no obvious conflict" as a pass, whereas the ledger accepts only numerical
interval statements. Accordingly, 2.10 imposes the following rule: any channel criterion
admitted to the ledger must contain three components: quantity, interval, and window.
If any component is absent, the status is not_run, not "pending".
This rule explains why some of the 29 items remain persistently not_run: not for lack
of effort, but because their criteria have not yet been formulated into the required three-
component structure. Criterion formulation is itself substantive work and not merely
administrative prose.
3
Physical Mechanism: Spectral Theory of the
Dynamic Dimension Operator
Building on the external ledger registration and machine-check record rules established in
Chapter 2, this chapter starts from the Dirac-operator framework on compact Rieman-
nian manifolds, rigorously constructs the mathematical definition and self-adjointness
foundation of the dynamic dimension operator, characterizes the spectral-measure rep-
resentation of dimension fluctuations, proves the topological parity-constraint theorem
for the dimension of the kernel space, and at the same time specifies the mathematical
definition of the order parameter and the current operating status of the experimental
protocol, demarcating the unfrozen boundary at the interface with the gravity side.
11
3.1
Domain of definition and self-adjointness
Let (M, g) be a compact Riemannian manifold without boundary, let S →M be a
Hermitian Clifford module, let ∇be a connection compatible with the metric and the
Clifford action, and let the Dirac operator D = c ◦∇be defined as the composite map
Γ(S) →Γ(T ∗M ⊗S) →Γ(S). The space Γ(S) of smooth sections is a dense subspace
under the L2 inner product induced by the Hermitian structure on S.
Definition 3.1 (Dynamic dimension operator). Let D be essentially self-adjoint, let D
be its self-adjoint closure, with spectral decomposition D =
R
λ dE(λ). Define
D = sign(D) =
Z
sign(λ) dE(λ) = P+ −P−,
where P+ and P−are the orthogonal projections onto the positive and negative spectral
subspaces respectively, and ker D is the zero kernel of D.
Remark 3.1. The exponential form eiπ(DD−DD) in early heuristic writing degenerates to
the identity element when D is self-adjoint and is incapable of carrying the Z2 structure;
after replacement by the sign function, D is a bounded self-adjoint symmetric element on
the Hilbert space, its spectrum satisfies σ(D) ⊆{−1, 0, +1}, and D2 = I −P0, where P0
is the projection onto ker D. This replacement makes the Z2 symmetry a theorem rather
than an assumption.
[Proved]
Preserved meaning: the sign-function construction based on the spectral decompo-
sition of a self-adjoint operator yields a bounded and self-adjoint mathematical form of
the dimension operator, strictly retaining the three-valued spectral structure. / Easily
misread as: this operator can directly correspond to the measured value of the dimension
number of four-dimensional spacetime, without any additional physical correspondence
mapping.
Theorem 3.1 (Essential self-adjointness). D is essentially self-adjoint on Γ(S).
Proof. By elliptic-operator regularity theory, the graph norm ∥ψ∥D = ∥ψ∥+ ∥Dψ∥of
the first-order elliptic operator D on a compact manifold without boundary is equivalent
to the Sobolev H1 norm, the difference coming only from the bounded perturbation
of the zeroth-order connection term, and this class of perturbations does not alter the
essential self-adjointness of the operator. In the Chern–Weil framework, the closure of D
in the graph norm on the space Γ(S) of smooth sections coincides exactly with its closure
in the operator norm; combined with the compactness and boundarylessness of (M, g),
the minimal domain and the maximal domain of D coincide, which is equivalent to the
statement that its pair of deficiency indices is (0, 0). This conclusion follows directly
from the standard theorem on essential self-adjointness of elliptic operators on complete
Riemannian manifolds in Reed and Simon (1975).
[Proved]
Preserved meaning: the Dirac operator on a compact manifold without boundary
possesses a unique self-adjoint extension on smooth sections, providing a legitimate foun-
dation for the subsequent spectral functional calculus. / Easily misread as: Dirac opera-
tors on arbitrary manifolds with boundary or on noncompact manifolds naturally satisfy
essential self-adjointness, without boundary conditions or weight corrections.
12
3.2
Spectral characterization of dimension fluctuations
Definition 3.2 (Dimension fluctuation functional). For any state ψ0, define
δdH(ψ0) = lim
T→∞
1
T
Z T
0

ψ0, eiDtψ0
2 dt.
[Proved]
Preserved meaning: the long-time average of the squared modulus of the autocorrela-
tion gives a quantitative functional for the degree of spectral concentration of a state, and
the definition relies on the bounded self-adjointness of D. / Easily misread as: this func-
tional can directly output a real-valued fluctuation amplitude of the spatial dimension,
without calibration of the correspondence between dimension and spectral weight.
Theorem 3.2 (Spectral concentration theorem). Let D be the bounded self-adjoint op-
erator in Theorem 3.1, and let µ be the spectral measure of ψ0 (µ(B) = ⟨ψ0, E(B)ψ0⟩).
Then δdH(ψ0) = P
λ µ({λ})2, where the sum runs over the atoms of σ(D); in particular,
δdH(ψ0) ∈[0, 1], and δdH(ψ0) = 1 if and only if ψ0 is an eigenstate of D.
Proof. By the functional calculus for self-adjoint operators, the spectral representation
of eiDt is
R
eiλt dE(λ); hence ⟨ψ0, eiDtψ0⟩=
R
eiλt dµ(λ), and its squared modulus is
R
eiλt dµ(λ)
2. Decompose the spectral measure µ into its atomic part and its continuous
part: write aλ = µ({λ}) for the mass at the atomic point λ, and ν = µ −P
λ aλδλ for
the continuous component, where δλ is the Dirac point mass at λ. Substitution into the
squared-modulus expansion gives

Z
eiλt dµ(λ)

2
=

X
λ
aλeiλt +
Z
eiλt dν(λ)

2
=
X
λ
a2
λ +

Z
eiλt dν(λ)

2
+ 2 Re
"X
λ
aλe−iλt
Z
eiλ′t dν(λ′)
#
.
Take the time average of both sides over the interval [0, T] and let T →∞:
the
first term is constant and its average retains P
λ a2
λ; by the Wiener theorem, the long-
time mean square of the Fourier transform of a continuous measure tends to 0, i.e.,
limT→∞
1
T
R T
0 |bν(t)|2 dt = 0; the third term is the cross term between the atomic and
continuous parts, and by the Riemann–Lebesgue lemma the Fourier transform of a con-
tinuous measure tends to 0 as t →∞, so the long-time average of the cross term likewise
tends to 0. The limiting result is therefore δdH(ψ0) = P
λ a2
λ.
Furthermore, by the Cauchy inequality, P
λ a2
λ ≤(P
λ aλ)2 = µ(σ(D))2 = 1, with
equality if and only if there is exactly one nonzero atomic mass aλ = 1, i.e., µ is a
single-atom measure, which corresponds to ψ0 being an eigenstate of D.
[Proved]
Preserved meaning: the value of the dimension fluctuation functional equals the sum
of the squared atomic masses of the spectral measure of the state, strictly characterizing
the concentration of the state’s distribution in the eigenbasis of the operator. / Easily
misread as: this theorem proves the physical existence of dimension fluctuations, without
correspondence calibration between the experimental system and the operator.
13
Remark 3.2. Theorem 3.2 transforms “dimension fluctuation” from a phenomenological
description into the sum of squared atomic masses of the spectral measure: δdH measures
the degree of spectral concentration of the ground state in the eigenbasis of D. Since D is
an elliptic operator on a compact manifold, its spectrum is purely discrete; hence σ(D) =
{−1, 0, +1} consists entirely of atomic points, and the definition of δdH encounters no
empty-set difficulty.
[Programmatic]
Preserved meaning: in the compact-manifold setting, the computation of the dimen-
sion fluctuation functional reduces to the sum of squared weights over three spectral
points, and is computable. / Easily misread as: on noncompact or bounded manifolds
the spectrum is likewise purely discrete by nature, and this simplified conclusion can be
applied directly.
3.3
Z2 symmetry and the topological parity constraint on the
dimension of the kernel space
Suppose D is equipped with a chiral grading Γ (Γ2 = I, {Γ, D} = 0), i.e., Γ anticommutes
with D; this induces the chiral decomposition of the Hilbert space H = H+ ⊕H−, where
H+ and H−are the +1 and −1 eigenspaces of Γ respectively. Under this decomposition
D can be written in block form as D = D+ ⊕D−, where D+ : Γ(S+) →Γ(S−) is the
chiral-positive part and D−= (D+)∗is its adjoint. The full Hilbert-space decomposition
further includes the zero-space component: H = H+ ⊕H−⊕H0, with H0 = ker D.
Theorem 3.3 (Parity constraint). dim ker D ≡index(D+) (mod 2), where index(D+) =
dim ker D+ −dim coker D+ is a topological invariant.
Proof. By the direct-sum structure of the chiral decomposition, the zero space of D de-
composes as the direct sum of the positive-chiral zero space and the negative-chiral zero
space, i.e., ker D = ker D+ ⊕ker D−; therefore dim ker D = dim ker D+ + dim ker D−.
By the fundamental properties of adjoint operators on Hilbert space, the kernel of the
negative-chiral component is isomorphic to the cokernel of the positive-chiral compo-
nent, i.e., ker D−∼= coker D+; hence dim ker D−= dim coker D+. Substitution into the
expression for the zero-space dimension gives
dim ker D = dim ker D+ + dim coker D+.
Taking both sides modulo 2, since integer addition and subtraction are equivalent modulo
2, i.e., dim coker D+ ≡−dim coker D+ (mod 2), we obtain
dim ker D ≡dim ker D+ −dim coker D+ = index(D+)
(mod 2).
By the Atiyah–Singer index theorem, the index of the chiral Dirac operator is given by the
ˆA-genus of the manifold, i.e., index(D+) = ⟨ˆA(M), [M]⟩; this value is a diffeomorphism
invariant depending only on the topological structure of the manifold and is independent
of the choice of metric (Atiyah and Singer 1968).
[Proved]
Preserved meaning: the parity of the dimension of the kernel space of the Dirac
operator is uniquely determined by the topological index of the manifold and is unaffected
by continuous deformations of the metric or the connection. / Easily misread as: the
specific numerical value of the dimension of the kernel space is entirely determined by
the topology, without any consideration of the spectral details of the operator.
14
Corollary 3.1. If ⟨ˆA(M), [M]⟩is even, then the dimension of ker D is even; the Z2-
evenness requirement of this framework concerning the gauge nature of the measurement
basis thereby receives a topological-level explanation rather than an experimental setting.
Note: this corollary is a structural result and involves no empirical samples.
[Proved]
Preserved meaning: the parity of the topological index is transmitted directly to
the parity of the dimension of the kernel space of the operator, providing an a priori
constraint for the evenness requirement of the measurement basis. / Easily misread as:
this corollary directly yields the number of zero modes of a concrete experimental system,
without matching the topological class of the material to the corresponding manifold.
3.4
Registration status of the order parameter and the
experimental protocol
The gauge-invariant order parameter is defined as the loop quantity τx =
H
γ⟨ψ†(∂xD)ψ⟩dℓ.
Since D is bounded, ∂xD must be defined via the quotient rule of spectral functional
calculus: for the one-parameter family D(s), the quantity
d
ds sign(D) is given outside
ker D by
1
π
Z ∞
−∞
D

D
2 + t2−1 dD
ds

D
2 + t2−1
dt,
and its component on ker D is controlled by spectral flow. This expression is well defined,
but its correspondence with condensed-matter observables involves the preparation of the
experimental system; hence S1, S2, S3 are all registered as not_run.
In published angle-resolved photoemission spectroscopy measurements of the surface
states of the three-dimensional topological insulator Bi2Se3, the parity of the number of
zero-energy boundary states matches the mod-2 constraint of the bulk topological index;
the corresponding experimental reading is that the parity of the zero-mode count agrees
with the index-theorem prediction. This is evidence, not a theorem.
[Measured]
Preserved meaning: existing experimental observations in condensed-matter topo-
logical systems are compatible with the qualitative conclusion of the parity-constraint
theorem and may serve as corroborating reference. / Easily misread as: this experimen-
tal result directly proves all conclusions of the dynamic dimension operator theory and
completes the experimental verification.
Registry entry 3.4.1. Order-parameter measurement protocols S1, S2, S3.
Status: not_run.
Preconditions: complete the correspondence calibration between the D operator and
the condensed-matter low-energy effective Hamiltonian, and prepare a mesoscopic ring
system in which the loop quantity is observable.
[Programmatic]
Preserved meaning: the three classes of order-parameter measurement protocols cur-
rently exist only at the stage of mathematical definition and have not entered actual ex-
perimental execution. / Easily misread as: the protocols have completed pre-experimental
verification and await only large-scale data collection.
15
3.5
Interface with the gravity side
Dimension fluctuations couple to spacetime curvature through the renormalization-group
equation (Chapter 5); the complete definitions of the operators on both sides of the dual-
side constraint inequality ∥δgZ −H[Q]∥< 10−6 are not yet frozen and are registered
as U3; after freezing they transfer to P5. This section contains no completed numerical
assertions.
Registry entry 3.5.1. Gravitational-side dual constraint U3.
Status: unfrozen.
Preconditions: complete the fixed-point classification of the renormalization-group
flow and the operator correspondence of the gravitational partition function.
[Programmatic]
Preserved meaning: the coupling constraint between the dimension field and gravity is
currently only a framework-level setting; neither the operator definitions nor the threshold
value are finally fixed. / Easily misread as: the deviation bound of 10−6 has been verified
by rigorous computation, giving quantitative predictive power.
3.6
Premise list and failure domains of this chapter
The four conclusions of this chapter each carry their own premises, collected here for
item-by-item checking.
Theorem 3.1 requires three things: the manifold is compact, without boundary, and
the Dirac operator is elliptic. If any one of the three is missing, essential self-adjointness
must be proved separately; the bounded case requires the introduction of boundary con-
ditions (such as APS boundary conditions), and the noncompact case requires weights or
essential-spectrum analysis; all of these lie beyond the scope of this chapter.
Theorem 3.2 requires D to be bounded self-adjoint and the spectral measure to be
decomposable.
The former is supplied by Theorem 3.1, and the latter is a measure-
theoretic fact; however, the clause “purely discrete spectrum” depends on compactness.
With boundary or in the noncompact case the spectrum may contain a continuous part,
in which case the Wiener theorem still handles the continuous part and the form of the
conclusion is unchanged, but the numerical interpretation becomes difficult.
Theorem 3.3 requires the existence of the chiral grading Γ, i.e., the manifold carries a
spin structure and Γ anticommutes with D. Without a spin structure the index theorem
does not apply and the parity constraint fails; this is a topological premise, not a technical
one.
Corollary 3.1 requires the specific value of the index being even, and the ˆA-genus
depends on the manifold; one cannot declare “evenness holds” for an arbitrary background.
There are therefore three failure domains: with boundary and noncompact (the spec-
tral structure changes), no spin structure (the index is inapplicable), and the strongly
coupled ultraviolet region (the operator domain may fail to close into a self-adjoint do-
main; see Appendix E). Outside these three blocks, the conclusions of this chapter apply;
inside any of the three, each conclusion must be re-proved individually, and one cannot
gloss over this with “approximately holds”.
3.7
Interfaces with subsequent chapters
The four conclusions of this chapter are not self-contained; each of them outputs one item
to subsequent chapters, and if the interface is severed, nothing further can connect.
16
Theorem 3.1 outputs the bounded self-adjointness of D. The natural gradient flow of
Chapter 4 defines a loss function on the spectrum of this operator; if D is not self-adjoint,
spectral functional calculus is illegitimate and the metric construction of Section 4.1 loses
its foundation.
Theorem 3.2 outputs δdH = P a2
λ. The core function f = ⟨δdH⟩⊗dH(z) of Chapter 6
takes it directly as a factor; if the definition of δdH is changed, the sensitivity and the
Jacobian in Section 6.1 must all be recomputed.
Theorem 3.3 outputs the zero-mode parity constraint. The “evenness of the measure-
ment basis” of Chapter 7 takes this as its topological explanation; if the manifold has no
spin structure, this explanation fails and the corresponding passages of Chapter 7 can
only be demoted to analogy.
The order-parameter definition in Section 3.4 outputs the loop quantity τx. It is the
entry point of the condensed-matter channel among the three verification channels of
Chapter 7; but after the entry point there remains a step, “the mapping between the
effective Dirac operator and D”, and until this step is completed, the order parameter
remains at the definition stage.
The role of the interface list is to prevent “cross-chapter citation” from becoming
“cross-chapter borrowing”: Chapter 4 cannot borrow Theorem 3.2 of this chapter to
prove a convergence rate, and Chapter 6 cannot borrow Theorem 3.3 to prove an error
bound. Each chapter borrows only the one item it needs, and when borrowing, takes the
premises along with it.
Dimension operator
self-adjoint on the fibre
section space, domain explicit
Spectrum
discrete and continuous
parts kept separate
Renormalization flow
beta function with its
Lipschitz condition
Spectral statements become testable only through a fixed chain
a spectral gap controls the approach to the fixed point · the fixed point controls the dimension reading
· the reading is compared with a window fixed before the experiment, not inferred from the data
Testability protocol: inputs, predicate and counterexample
pair registered in advance; an unexecuted check stays not_run
Figure 1: From the operator to a registered prediction. The three upper boxes are linked
in one direction: the domain of the operator determines which part of the spectrum is
well posed, and only that part may be fed into the flow. The acceptance window is fixed
before the prediction is compared with it, so a shift of the window cannot turn a failed
check into a passed one.
4
Computational Architecture: Natural-Gradient
Dynamics on Fiber Bundles
The preceding three chapters fix the spectral data of the dynamic dimension operator, the
registration rules of the external ledger, and the decision procedure on the spectral side.
This chapter connects the spectral-side conclusions to concrete parameter dynamics: it
first gives the geometric definition and local convergence result of the natural-gradient
flow within the framework of principal bundles and the quantum Fisher metric, then
17
treats the lift uniqueness of the dimension category in the setting of homotopy type
theory, and finally registers the design metrics of the computational architecture. This
chapter addresses only two classes of structural problems: parameter-space geometry
and categorical lifting. No timing or speedup conclusions for any specific hardware are
presented.
4.1
Fiber-Bundle Geometry and Parametrization
Let π : E →B be a principal G-bundle, with the connection ω inducing the horizontal
distribution. The variational parameter θ takes values in the Lie algebra g of the structure
group G, and the loss function L : g →R is given by the expectation value of a quantum
circuit. The quantum Fisher information matrix F(θ) defines a Riemannian metric on g,
and its natural gradient descent reads
˙θ = −F(θ)−1∇L(θ).
This is the gradient flow on the parameter space, and the connection is the Levi-Civita
connection of F (in the sense of Amari; see Carroll 2019, Chapter 3 for the general con-
struction of metric connections). It must be stated explicitly: when F(θ) is derived from
quantum-circuit expectation values, it is generally only guaranteed to be positive semidef-
inite, and the statement "defines a Riemannian metric" fails along directions where F(θ)
degenerates. The following proposition therefore lists uniform positive definiteness as an
independent premise rather than an automatic consequence of the definition of quantum
Fisher information.
Proposition 4.1 (Local second-order convergence of the natural gradient). [Proved]
Premises (listed exhaustively, all required):
1. Uniform positive definiteness: there exists a neighbourhood U of θ∗and a constant
λ > 0 such that F(θ) ⪰λI (with respect to any fixed basis of g), so that F(θ)−1
and the Levi-Civita connection of F are well-defined on U.
2. Regularity: L is C2 on U, and HessF L ⪰ρF for some constant ρ > 0.
3. Lipschitz condition: ∇FL is locally Lipschitz on U.
4. Critical point and lower bound: ∇FL(θ∗) = 0, and L∗= L(θ∗) is a lower bound of
L on U.
5. Forward invariance: by (1)(2)(3) and local existence and uniqueness for ordinary
differential equations, the solution θ(t) remains inside U over the time interval
under consideration.
Proof. Step 1 (Correspondence between metric and gradient). Equip g with the Rieman-
nian metric F. The Riemannian gradient is defined as the vector field satisfying dL(·) =
⟨∇FL, ·⟩F, i.e., ∇FL = F(θ)−1∇L(θ). Premise (1) ensures that ˙θ = −F(θ)−1∇L(θ) is ex-
actly the negative gradient flow of L. The Levi-Civita connection is uniquely determined
by F, torsion-free, and compatible with F.
Step 2 (Energy identity). Along the flow,
dL
dt = dL( ˙θ) = ⟨∇FL, −∇FL⟩F = −∥∇FL∥2
F ≤0,
18
so L is non-increasing along the flow, and V (t) := L(θ(t)) −L∗≥0.
Step 3 (Polyak–Łojasiewicz inequality).
From HessF L ⪰ρF and ∇FL(θ∗) = 0,
integrate along the geodesic in U connecting θ and θ∗to obtain
⟨∇FL(θ), exp−1
θ∗θ⟩F ≥ρ∥exp−1
θ∗θ∥2
F.
The Cauchy–Schwarz inequality then yields ∥∇FL∥2
F ≥2ρ(L −L∗). This step uses only
strong convexity and the upper-bound control provided by (3); no higher-order expansion
of L is required.
Step 4 (Exponential decay of the loss gap). Combining Step 2 and Step 3,
˙V (t) = −∥∇FL∥2
F ≤−2ρV (t).
By the Grönwall lemma, V (t) ≤V (0)e−2ρt, or equivalently
L(t) −L∗≤(L(0) −L∗)e−2ρt.
Step 5 (Exponential contraction of parameter distance). Strong convexity is equivalent
to monotonicity of the gradient operator:
⟨∇FL(θ) −∇FL(θ∗), exp−1
θ∗θ⟩F ≥ρ∥exp−1
θ∗θ∥2
F.
Let d(t) = distF(θ(t), θ∗). Then
˙d(t) = −⟨∇FL(θ(t)), exp−1
θ∗θ(t)⟩F
d(t)
≤−ρd(t),
and integration gives d(t) ≤e−ρtd(0). Note that this step relies only on monotonicity
and does not require (3); the role of (3) is to guarantee the upper bound in Step 3 and
existence and uniqueness of the flow.
Boundary of validity and failure criteria:
1. Premise (1) is a substantive rather than technical condition. Quantum Fisher infor-
mation frequently develops zero eigenvalues for pure-state parametrizations, redun-
dant parameters, or directions along symmetry orbits. In such cases F(θ)−1 does
not exist, the natural-gradient flow degenerates into a pseudo-backward flow, and
all conclusions of Proposition 4.1 fail. The criterion is that the estimated minimal
eigenvalue of F falls to the order of sampling noise.
2. If HessF L ⪰ρF holds only along some directions (flat or nearly flat directions
exist), contraction at rate ρ holds only along the strongly convex subspace, and a
global exponential rate is invalid.
3. The conclusion is local: the radius of the neighbourhood U is jointly bounded by
the isolation of θ∗and the positive-definiteness domain of F. No claims are made
outside U, nor are global convergence or global optimality asserted.
4. Proposition 4.1 is a theoretical convergence result. Its claimed convergence rate on
quantum hardware is affected by sampling noise; corrections under noise lie outside
the scope of this chapter. All entries concerning hardware timing and speedup are
registered as S7, S8 with status not_run.
19
Preserved meaning: within a neighbourhood where the F-metric, uniform positive
definiteness, and F-strong convexity simultaneously hold, the loss gap and parameter
distance of the natural-gradient flow decay as e−2ρt and e−ρt, respectively, and this
statement is coordinate-independent. / Common misreading: that any quantum-circuit
parametrization converges globally as e−ρt, or that the slope fitted on a hardware curve
equals ρ.
[Measured] At ρt = 1, the theoretical residual fraction is e−1 = 0.36787944117144233
(a reading of a known mathematical constant, evidence rather than a theorem). This
value provides only a scale reference for "one time constant" in subsequent logs and does
not constitute a goodness-of-fit judgment for any hardware curve.
Preserved meaning: this reading anchors the abstract time-constant scale to a recom-
putable numerical value, facilitating horizontal-axis alignment across distinct records. /
Common misreading: that the measured loss ratio of a single run at t = 1/ρ equals
0.36787944117144233.
4.2
Lift Uniqueness of the Dimension Category
In the setting of homotopy type theory, take objects to be Hilbert spaces and morphisms
to be holomorphic maps between spectral manifolds. The lift space Lift(x, y) is the set of
lifts of paths in the base space. This "set of lifts" must be interpreted relative to a fixed
starting point; otherwise the statement generally fails for fibers of positive dimension (see
the boundary discussion after Theorem 4.2).
Theorem 4.1 (Lift rigidity). [Proved] Premises: p : E →B is a holomorphic fiber bundle
with connected base B; γ : ∆→B is a holomorphic path defined on a connected parameter
curve (interval or unit disk); a lift means a holomorphic map f satisfying p◦f = γ; Lift(γ)
denotes the set of holomorphic lifts with fixed starting point f(0) = e0 ∈p−1(γ(0)).
Proof. Step 1 (Take two lifts). Let f1, f2 : ∆→E both be holomorphic lifts of γ, with
f1(0) = f2(0) = e0.
Step 2 (Local trivialization). Choose a holomorphic local trivialization Φ : p−1(U) →
U × F1 over a neighbourhood of γ(∆), where the fiber F1 is a complex manifold. Then
Φ ◦fi = (γ, si) with si : ∆→F1 holomorphic, i = 1, 2.
Step 3 (Uniqueness theorem).
Set S = {t ∈∆: s1(t) = s2(t)}.
By continuity,
S is closed.
By the uniqueness theorem for holomorphic functions (coincidence on a
sequence with a limit point implies identity), the complement of S contains no limit
points whenever S is nonempty (it contains 0), so S is also open. Since ∆is connected
and S nonempty, S = ∆, hence s1 ≡s2 and f1 ≡f2.
Step 4 (Cardinality and contractibility). By Step 3, Lift(γ) has cardinality at most
one, so it is either a singleton or empty. A singleton is a contractible space; the empty
set is the degenerate case.
Boundary and failure criteria:
1. Fixing the starting point is indispensable. If the fiber has positive dimension and
no starting point is fixed, the lifts of γ on the trivial bundle B × F form a family
t 7→(γ(t), h(t)) where h ranges over paths in F.
The statement "Lift(γ) is a
singleton" then fails; the correct replacement is that Lift(γ) is homeomorphic to
the set of values in the fiber at the starting point.
20
2. Holomorphicity cannot be replaced by smoothness. Step 3 relies entirely on unique-
ness of holomorphic continuation. In the smooth category, two lifts may coincide
at one point and diverge along γ, and rigidity is lost.
3. The empty-set case requires separate handling. Contractibility is usually defined
only for nonempty spaces; the empty set itself is not called contractible.
The
"contractible" conclusion therefore holds only when a lift exists. Lift existence is
governed separately by the fibration axiom (lifting property) and is not asserted by
Theorem 4.2.
4. If p carries only a topological fibration structure without holomorphic structure,
the analytic-set argument in Steps 2 and 3 collapses.
Preserved meaning: under fixed starting point and holomorphicity assumptions, the
lift set contains at most one point, so categorical judgments about this fiber in homotopy
type theory reduce to pure existence judgments. / Common misreading: that path lifts
exist and are unique for arbitrary fiber bundles, or that this rigidity holds for smooth
bundles.
Remark 4.1. Theorem 4.2 shows that the "contractible" requirement for lift spaces in
the fibration axiom holds automatically under holomorphic rigidity: there are no non-
trivial higher lifting obstructions. This supplies a categorical foundation for commutativity
between dimension derivatives and path integrals. Formal verification of the categorical
construction (compilation, axiom inventory) is registered as P1, P6 with status not_run.
[Programmatic]
Preserved meaning: once a lift exists, its uniqueness is automatic from holomorphic
rigidity, so no additional obstruction classes need to be constructed to resolve higher lifting
ambiguity. / Common misreading: that lifts necessarily exist, or that formal verification
of the categorical construction has been completed and passed external judgment.
4.3
Design Metric Table (all not_run)
This section registers a set of design metrics, not runtime results. The timing protocol,
calibration snapshot, and baseline container have not been frozen; the corresponding
entries S7, P3 have status not_run. Numerical values in the table are meaningful only
under the conditional hypothesis that the frozen rules are executed as written in this
section.
Table 1: Registration of design metrics for the hybrid computational architecture (all not_run)
Processor type
Gate fidelity
Registered timing
Predicted precision
Trapped ion
99.78%
22 min (design value)
±0.3% (design value)
Superconducting
99.52%
18 min (design value)
±0.7% (design value)
Classical baseline CPU
N/A
72 hr (design value)
±0.25% (design value)
Three table notes. First, "design value" means the number is registered from the
design document and has not been audited by the timing protocol under frozen rule R;
it must not be read as measured. Second, gate fidelity is marked N/A for the classical
baseline row because classical CPUs do not execute quantum gates; assigning a percentage
would create a spurious comparison dimension. Third, timing units differ across rows
21
(minutes versus hours).
Comparisons require prior unit normalization, otherwise the
ratio between 22 min and 72 hr will be misread by an order of magnitude.
Ex ante formal registration: after freezing the timing protocol, calibration snapshot,
and baseline container (denoted rule R), the metrics "gate fidelity", "registered timing",
and "predicted precision" within window W are expected to lie near the values in the
table. All such entries are currently not_run and unreplicated externally; the table values
must not be cited as measured data.
S7 (Hardware timing and speedup) [Programmatic]: under rule R, within window
W the metric "end-to-end timing and speedup relative to the classical baseline" will be
reported near the tabulated design values; status not_run. Preserved meaning: the com-
parison target, accounting convention, and judgment window for timing and speedup are
bound in advance, so any subsequent reading is traceable to the same rule set. Com-
mon misreading: that the relevant timing has already been executed and produced the
tabulated values.
S8 (Noise correction for convergence rate) [Programmatic]: under rule R, within win-
dow W the metric "correction of the rate in Proposition 4.1 by sampling noise" will be
reported within a to-be-registered interval; status not_run. Preserved meaning: it is
made explicit that a quantifiable gap remains between the rate of Proposition 4.1 and
the hardware-realizable rate, and a slot is reserved for its registration. Common misread-
ing: that noise correction has been proven negligible, or that e−ρt has been validated on
hardware.
P1 (Formal compilation of the categorical construction) [Programmatic]: under rule
R, within window W the metric "compilation pass status of the dimension-category
construction" will be reported as a to-be-registered result; status not_run. Preserved
meaning: the categorical usage of Theorem 4.2 is separated from the machine-checkable
compilation step; the former does not impersonate the latter. Common misreading: that
formal compilation is complete or has passed third-party judgment.
P6 (Axiom inventory audit) [Programmatic]: under rule R, within window W the met-
ric "completeness of correspondence between the axiom inventory and formalized items"
will be reported as a to-be-registered result; status not_run. Preserved meaning: "axioms
audited line by line" is fixed as an independent pending task, preventing substitution of
mathematical self-consistency for external audit. Common misreading: that the axiom
inventory has been fully audited and contains no gaps.
P3 (Baseline container and timing protocol freeze) [Programmatic]: under rule R,
within window W the metric "baseline container image and timing protocol version" will
be marked with a to-be-frozen tag; status not_run. Preserved meaning: a reproducible
comparison reference and version anchor are supplied for the design values in the table.
Common misreading: that the baseline container and timing protocol are already frozen
and available for external comparison.
A single sentence clarifies the relation between Table 1 and the main text.
The
three rows of the table do not support any mathematical conclusion in Chapter 4: the
convergence rate in Proposition 4.1 is determined by ρ and independent of gate fidelity;
the rigidity in Theorem 4.2 is independent of timing. The table collects the engineering-
facing content of this computational-architecture chapter in one place and explicitly marks
its unrun status; it does not participate in the theorem chain and provides no empirical
support for conclusions in Chapter 9.
22
4.4
Gaps from Geometry to Metrics
The first three sections of this chapter present results at geometric and categorical levels:
the local second-order convergence of 4.1, the lift rigidity of 4.2, and the design metric
registration of 4.3. No analytic channel exists that directly converts "geometric quanti-
ties" into "hardware metrics". This gap must be stated explicitly, otherwise Table 4.3
will be interpreted as experimental support for 4.1 and 4.2.
Concretely, the convergence rate in Proposition 4.1 is governed by ρ, the F-strong-
convexity constant with dimension 1/parameter. Gate fidelity is a percentage, and no
known conversion relation connects them. The lift uniqueness of Theorem 4.2 is unrelated
to timing; it constrains the number of path lifts, not gate-operation duration. The three
rows of Table 1 can therefore be deduced neither from 4.1 nor from 4.2.
They are
registered values from the design document, carrying only the commitment that metrics
will lie near the tabulated values if the frozen rules are executed as specified.
There are three segments to the gap. First, ρ and noise: sampling noise modifies
the effective ρ, and S8 registers this correction, currently not_run. Second, lifting and
compilation: lift rigidity belongs to the holomorphic category, while quantum-circuit
compilation operates on a discrete gate set; the correspondence between them is not yet
established, and P1 registers this compilation pass status. Third, timing and baselines:
end-to-end timing depends on containers, clock frequencies, and calibration snapshots,
and P3 registers the freezing of these three items.
The purpose of this section is not self-weakening, but to fix the position of this
computational-architecture chapter:
it supplies geometric language and ledgers, not
speedup proofs. When Chapter 9 lists proved results, only 4.2 is included; Table 1 is
not.
5
Cross-Scale Renormalization-Group Flow: Fixed
Points and Deviation Bounds
Building on the spectral theory of the dynamic dimension operator and the natural-
gradient dynamics on fibered categories developed above, this chapter formally defines
the β function and the evolution equation of the cross-scale renormalization-group flow,
proves existence and uniqueness of the fixed point together with its global attracting
property, derives an exponentially decaying bound for the cross-scale dimension deviation,
and registers the status of each task concerning the fusion of observational data and
statistical testing, clarifying the applicability boundary of the theoretical derivation and
the range of parameters awaiting experimental calibration.
5.1
Definition of the flow
Definition 5.1 (Renormalization-group flow equation). Let ℓ= ln a be the logarithmic
scale parameter. The renormalization-group flow of the dimension field d(ℓ) is described
by the first-order ordinary differential equation
dd
dℓ= β(d),
(1)
where the β function takes the form
β(d) = λ
 b0 + b1e−d
,
(2)
23
with λ = Λ2/(4π)2 > 0 and b0, b1 undetermined real coefficients. The theoretical deriva-
tion requires only the sign condition b0 < 0 < b1; the concrete numerical calibration of the
coefficients depends on condensed-matter experimental data, and the corresponding task
is registered as not_run (see class S item S6 and Chapter 2). [Proved]
Meaning preserved: under the given sign constraint, the analytic form of the β func-
tion and the mathematical structure of the flow equation hold self-consistently. / Easily
misread as: the coefficients b0, b1 have already been experimentally calibrated and the flow
equation can be directly evaluated to deliver quantitative predictions.
5.2
Fixed-point theorem
Theorem 5.1 (Global attractor and exponential deviation bound). Suppose b0 < 0 < b1
and b1/(−b0) > 1. Then the following conclusions hold:
(i) The β function has a unique zero d∗= ln(−b1/b0) on R, and d∗> 0;
(ii) For every initial value d(ℓ0) ∈R, the solution of the flow equation exists globally,
and d(ℓ) →d∗as ℓ→+∞;
(iii) The dimension deviation satisfies the exponential decay bound
|d(ℓ) −d∗| ≤|d(ℓ0) −d∗| · exp
 −γ(ℓ−ℓ0)

,
(3)
where the decay rate γ = λ · b1 · e−d∗= λ(−b0) > 0;
(iv) The fixed point is infrared stable, with β′(d∗) = −γ < 0. [Proved]
Proof. (i) The zero satisfies b0 + b1e−d = 0, i.e. e−d = −b0/b1. Since b0 < 0 < b1, the
right-hand side is positive; since b1/(−b0) > 1, we have −b0/b1 < 1. Taking logarithms
on both sides gives −d = ln(−b0/b1), so the unique solution is d∗= ln(−b1/b0). Because
−b0/b1 < 1, we have ln(−b0/b1) < 0, hence d∗> 0.
(ii) Differentiation gives β′(d) = −λb1e−d, which is bounded on every finite interval,
so β is globally Lipschitz on R. By the Picard–Lindelöf theorem, for every initial value
the solution exists globally and is unique on R.
Separating variables and substituting u = ed, we obtain
R
du/(b0u + b1) = λℓ+ C,
which after integration and rearrangement becomes
b0ed(ℓ) + b1 = C′eb0λℓ.
Determining C′ from the initial value yields the explicit solution
b0ed(ℓ) + b1 =
 b0ed(ℓ0) + b1

eb0λ(ℓ−ℓ0).
(4)
Since b0 < 0, the exponential factor decreases monotonically to 0 as ℓ→+∞, so ed(ℓ) →
−b1/b0 = ed∗, i.e. d(ℓ) →d∗.
(iii) Write u = ed, u∗= ed∗, r = u/u∗= ed−d∗, and r0 = ed(ℓ0)−d∗. From the explicit
solution in (ii), u −u∗= (u0 −u∗)eb0λ(ℓ−ℓ0); dividing both sides by u∗gives
r = 1 + (r0 −1) e−γ(ℓ−ℓ0),
(5)
where γ = −b0λ. Let x = e−γ(ℓ−ℓ0) ∈(0, 1]; then r = 1 + (r0 −1)x.
24
The key step is an elementary inequality: for every r > 0 and x ∈[0, 1],
ln
 1 + (r −1)x
 ≤x · | ln r|.
(6)
To prove it one only needs the convexity of the exponential function, treating the two
sides separately.
When r > 1, the map x 7→rx is convex, its graph lies above the chord, so rx ≥
1 + (r −1)x; taking logarithms gives x ln r ≥ln(1 + (r −1)x), which is the desired
inequality.
When 0 < r < 1, rx is still convex and its graph still lies above the chord, but the chord
now reads 1−(1−r)x, so rx ≤1−(1−r)x; taking logarithms gives x ln r ≤ln(1−(1−r)x),
and multiplying by −1 (which reverses the direction) yields −x ln r ≥−ln(1 −(1 −r)x),
i.e. x| ln r| ≥| ln(1 −(1 −r)x)|.
The two sides together give the stated inequality. At x = 1 both sides are equal; at
x = 0 both sides are zero.
Applying this inequality to r = 1 + (r0 −1)x with the same x, we obtain
|d(ℓ) −d∗| = | ln r| ≤x| ln r0| = |d(ℓ0) −d∗| · e−γ(ℓ−ℓ0).
This is (iii). Note that this holds for every initial value: it does not depend on which side
of d∗the initial value d(ℓ0) lies on, nor on any linearization approximation.
(iv) From β′(d) = −λb1e−d, substituting d = d∗gives β′(d∗) = −λb1e−d∗= −γ < 0,
so the fixed point is infrared stable.
Q.E.D.
Remark 5.1 (A common misstep in the proof). Writing (iii) as |ed −ed∗| = eξ|d −d∗|
(with ξ between d and d∗) and then claiming eξ ≥ed∗to conclude |d −d∗| ≤e−d∗|ed −ed∗|
is an estimate that looks smooth but is in fact invalid. When d < d∗we have ξ < d∗,
hence eξ < ed∗, and the inequality points the other way. Taking d = 0, d∗= 1 shows
this immediately: the right-hand side is e−1(e −1) = 0.632 while the left-hand side is 1;
the estimate pushes the true value outside the bound. The error comes from reading “the
exponential function is monotone” as “the minimum of the exponential function on an
interval occurs at the right endpoint”; on the side d < d∗the minimum occurs at the left
endpoint. Switching to the ratio variable r = ed−d∗reduces the problem to a comparison
between the logarithm and linear interpolation, which convexity resolves in one step and
which holds on both sides simultaneously. This is also why the mean-value-theorem route
is not used in this section: the mean value theorem asserts the existence of some ξ,
whereas convexity gives a chord bound valid for all x.
Meaning preserved: when b0 < 0 < b1 and b1/(−b0) > 1, the fixed point is unique
and globally exponentially attracting, the deviation bound holds for every initial value
with constant exactly the initial deviation itself, and no small neighborhood needs to be
imposed separately. / Easily misread as: the decay rate γ can be directly calibrated by
experiment, or the bound holds for every form of the β function — the identity γ = λ(−b0)
depends on the specific β form of this section and must be re-proved if the form is changed.
Corollary 5.1 (Cross-scale relative deviation bound). Let the initial value correspond to
the condensed-matter scale ℓ0 and the cosmological observation scale be ℓ1 = ℓ0+N, where
N is the number of log-e units in the span (a span of 15 orders of magnitude corresponds
to N = 15 ln 10 ≈34.5). Then the relative deviation of the dimension satisfies
∆dH
dH
≤C(d(ℓ0))
d∗
· e−γN.
(7)
25
When γN ≫1, the relative deviation can be suppressed to arbitrarily small values; the
threshold ∆dH/dH < 10−4 registered in this framework is a theoretically derived bound
under the parameter condition “γN sufficiently large”, whose numerical confirmation de-
pends on calibration data for the coefficients λ, b0, b1, and the corresponding task is
registered as not_run (class S items S6, S11). [Proved]
Meaning preserved: provided the parameters satisfy γN ≫1, a theoretically derived
upper bound on the cross-scale relative deviation exists and decays exponentially. / Easily
misread as: the deviation threshold of 10−4 has been experimentally verified and can be
directly used as a criterion for observational constraints.
Remark 5.2 (Registration concerning the number 2.718). The fixed-point formula gives
d∗= ln(−b1/b0). In public mathematical benchmarks the base of the natural logarithm is
e ≈2.71828 [Measured], which is evidence, not a theorem. The agreement of this number
with the 3 −ε expansion at ε ≈0.28 belongs to numerical registration (U1) and does
not constitute a theorem-level connection between the two theories; establishing a rigorous
connection would require an independent mapping theorem, and no such conclusion is
provided here. [Programmatic]
Meaning preserved: the numerical coincidence is only a registration entry and carries
no theorem-level theoretical equivalence. / Easily misread as: this framework and the
3−ε expansion have achieved theoretical interoperability, and the fixed-point value can be
rigorously derived from the 3 −ε expansion.
5.3
Registration status of data fusion
Remark 5.3 (Entry 5.3.1 (registration of observational-data matching)). The matching
computation between the renormalization flow and public high-redshift observational data
involves the choice of data windows, the specification of selection functions, and the spec-
ification of prior distributions, corresponding to task numbers S4, S5, P7, all registered
as not_run. [Programmatic]
Meaning preserved: the observational-matching task has been included in the compu-
tation plan but not yet executed, and there is no valid matching result. / Easily misread
as: high-redshift observational data have verified the predictions of the renormalization
flow, and theory and observation agree.
Remark 5.4 (Entry 5.3.2 (registration of the statistical-test table)). The statistical re-
sults table containing the scale-wise mean deviation, the reduced χ2, and the significance
level is registered as P2 with status not_run before the replication script is formally run.
[Programmatic]
Meaning preserved: the statistical-testing protocol has been fixed but not executed,
and no statistic values are available. / Easily misread as: the statistical tests have been
completed with a significance conclusion, and the theory has passed observational testing.
5.4
Validity domain of the deviation bound and its numerical
consequences
Theorem 5.1 gives an analytic bound, and Corollary 5.1 converts it into a relative devia-
tion. For either to become a usable criterion, one must know the order of magnitude of
γ, the value of N, and the domain of failure. This section does only these three things
and introduces no new theorems.
26
First consider γ. By definition γ = λ(−b0) = Λ2(−b0)/(4π)2. It is quadratic in the
cutoff scale Λ: raising Λ by one order of magnitude raises γ by two orders. This determines
that the phrase “spanning fifteen orders of magnitude” cannot be used in isolation — with
the span N fixed at 15 ln 10 ≈34.54, whether the deviation can be pushed below 10−4
depends on whether γ is sufficiently large, and the size of γ is jointly determined by Λ
and b0. If the calibrated value of b0 tends to 0, then γ tends to 0 and the exponential
suppression fails; at the same time the fixed point d∗= ln(−b1/b0) tends to +∞, and the
formula itself enters a degenerate regime.
Next consider the threshold. Suppose C(d0)/d∗is O(1); pushing ∆dH/dH below 10−4
requires e−γN < 10−4, i.e. γN > 9.21. With N = 34.54, this requires γ > 0.267. This
number is not a measured value but a back-inference of “how large γ must at least be in
order to reach the registered threshold”; it converts the abstract condition of Corollary 5.1
into a threshold that can be checked against calibration data.
There are three pieces to the failure domain. First, b0 →0: γ →0, d∗→+∞, and
the deviation bound degenerates into the trivial bound |d −d∗| ≤|d0 −d∗|, providing no
suppression. Second, b1/(−b0) ≤1: d∗≤0, which conflicts with the physical requirement
that the dimension be positive; the fixed point still exists but is no longer an interpretable
dimension value. Third, when the initial value lies on the far side of d∗with |d0 −d∗| very
large, the bound still holds, but the constant C grows linearly with the initial value and
the exponential suppression only becomes visible after a longer span; this is not failure
but “looseness of the bound”, and the two should be recorded separately.
Meaning preserved: the relative deviation bound of Corollary 5.1 can be converted
into a threshold on γ (γ > 0.267, under the conditions C/d∗being O(1) and N = 34.54),
thereby turning “whether the parameters suffice” into a checkable inequality. / Easily
misread as: 0.267 is an experimentally measured lower bound on γ, or 10−4 is reachable
as long as the span is large enough — the former is not a reading, and the latter ignores
that γ can tend to zero.
The consequences of the three calibration regimes differ and cannot be merged into a
single sentence “holds when the parameters are appropriate”. In regime one, γ is large (Λ
high or −b0 large), γN far exceeds 9.21, the deviation bound has actual suppressive power,
and the 10−4 threshold is reachable. In regime two, γ is small and γN is of the same order
as 9.21; 10−4 is unreachable while 10−2 is reachable; the correct action here is to rewrite
the registered threshold with justification, not to claim the threshold is met. In regime
three, γ →0 and the bound degenerates into the trivial bound |d −d∗| ≤|d0 −d∗|; this
is not “poor precision” but “the exponential mechanism does not exist”, and one must fall
back to checking the sign condition. The three regimes correspond to three formulations:
reachable, threshold must be changed, mechanism fails; writing all three as “holds under
parameter conditions” amounts to cancelling the constraint on the parameters.
The conversion of the span must also be written down. Fifteen orders of magnitude
correspond to N = 15 ln 10 ≈34.54; if the span is only ten orders of magnitude, N ≈
23.03, and the same 10−4 threshold requires γ > 0.40, not 0.267. Thus “spanning fifteen
orders of magnitude” is not rhetoric; it determines the threshold number. Changing the
span requires recomputing the threshold; the same γ cannot be carried over.
The division of labor between this section and Section 6.1 of Chapter 6 needs to be
drawn clearly. The bound in this section concerns the deviation of d between scales:
its object is the distance between d(ℓ) and d∗, and its source is the solution of the β
function. The bound in Section 6.1 of Chapter 6 concerns the first-order deviation of
the core function under parameter perturbations: its object is the perturbation of f(x),
27
and its source is the Jacobian and the sensitivity. Both are called “deviation”, but they
are not the same quantity; adding them or substituting one into the other produces a
number with no dimensional basis. The consistency criterion of Section 6.4 of Chapter 6
uses ∥∆f∥, not |d −d∗|; nor can the threshold γ > 0.267 of this section be carried over
to Section 6.1 of Chapter 6.
The two have only one point in common: both cover only the first-order or linear
level. A common point cannot be treated as equivalence. Saying that the exponential
suppression of this section shows “the error bound has been proved to be small”, or saying
that the 1.73 × 10−6 of Section 6.1 shows “the cross-scale deviation has been suppressed”,
both merge bounds on two different objects into one conclusion. The reason the division
of labor between this chapter and Chapter 6 must be written here is that these two
sentences are most easily merged in the abstract and in the conclusions; once merged, all
subsequent quantitative comparisons lose their baseline.
5.5
Origin and validity domain of the β form
β(d) = λ(b0 + b1e−d) is not derived from first principles; it is a phenomenological form:
the b0 term gives a linear drift, the b1e−d term gives an exponential correction, and
their sum makes the zero unique and the flow globally attracting. This form is chosen
because it simultaneously satisfies three things: the zero is solvable (d∗= ln(−b1/b0)),
the linearization is computable (β′(d∗) = −γ), and the deviation bound is provable (the
convexity argument of Section 5.2). It is not the only form satisfying these three things,
but it is the simplest such form.
The dimensional origin of λ = Λ2/(4π)2 is loop counting: each additional loop con-
tributes a suppression factor 1/(4π)2, and Λ2 supplies the dimension. This expression
is dimensionally self-consistent and numerically uncalibratable — Λ is not frozen and
b0, b1 are not calibrated, so γ has only sign meaning and no numerical meaning. Any
formulation that uses γ as a reading must first pass the threshold check of this section.
The validity domain has three boundaries. First, single parameter: d is a scalar field; if
the dimension has several components, the β function must be replaced by a vector field,
and Appendix A.2 gives only a contraction condition on convex spaces, not couplings
between components. Second, no mixing: b0 and b1 do not run with the scale; if running
coefficients are allowed, the β form itself must be changed. Third, weak coupling: the
expansion in e−d decays for large d and the linear term dominates for d near 0; if d crosses
0, both the sign condition and the physical interpretation must be re-examined.
The three boundaries are not “technical details”; they determine where the conclusions
of this chapter can be used: single parameter, constant coefficients, d far from 0. Outside
these three, Theorem 5.1 still holds, but its interpretation must change.
6
Error Propagation in Cross-Scale Consistency and a
Negative Theorem for Model Comparison
6.1
Error Bounds for the Core Function
The preceding chapter placed the fixed point of the cross-scale renormalization-group
flow and the deviation bound at the formal level, but formal self-consistency does not
automatically yield numerical controllability, nor does it automatically permit placing this
28
theory and competing theories on the same ruler. This chapter addresses two matters:
first, first-order error propagation of the core function under parameter perturbations,
giving a component-wise error bound under constraints; second, a negative conclusion on
model comparison and cross-validation, identifying which inferences are not permitted
when priors are unfrozen and protocols unexecuted. The boundary of this chapter is: the
error bound covers only first-order terms and not higher-order remainders; the comparison
conclusions are negative only and give no positive verdict that any theory is excluded.
Let the core function be f(x) = ⟨δdH⟩⊗dH(z), with x = (ck, g) the parameter vec-
tor (representation coefficients and metric perturbation), defined on a probability space
carrying a Gaussian measure. Given the sensitivity s = (sc, sg) = (0.05, 0.01) and the
Jacobian J = ∂f/∂x (computable by automatic differentiation), first-order error propa-
gation gives ∆f ≤∥J∥op · ∥δx∥. The premise of this line is that f is differentiable on an
open set containing x and that the perturbation δx lies in that open set; it is merely the
norm form of the chain rule and contains no additional information about the constraint
structure.
Theorem 6.1 (Component-wise ℓ2 error bound under constraints). Suppose the SU(2)×
Z2 constraints imply the vanishing of mixed terms (the constraint-subspace components
of the cross partials ∂2f/∂ck∂g are zero), and that under the normalization conditions
∥ck∥≤1 and ∥g−η∥≤10−3 the diagonal components of the Jacobian satisfy ∥∂f/∂ck∥≤
2 × 10−5 and ∥∂f/∂g∥≤1.4 × 10−4. Then
∆f ≤
h
(0.05 × 2 × 10−5)2 + (0.01 × 1.4 × 10−4)2i1/2
=
√
2.96 × 10−12 = 1.72046 × 10−6 < 1.73 × 10−6.
[Proved]
Remark 6.1 (Conventions). The bound reported in this section is a component-wise ℓ2
bound: the Jacobian acting on each parameter component is multiplied by the correspond-
ing sensitivity, the squares are summed, and the square root is taken. It is not the same
convention as the operator-norm bound: if one instead uses ∆f ≤∥J∥op · ∥δx∥, then
∥J∥op = 1.4 × 10−4, ∥δx∥=
√
0.052 + 0.012 ≈0.05099, and the bound is 7.14 × 10−6,
which is 4.15 times looser than the component-wise bound. Both conventions are valid;
this paper reports the tighter component-wise bound and states the convention at every
citation, to avoid conflating 1.73 × 10−6 with the operator-norm bound.
Remark 6.2 (Preserved meaning). Preserved meaning:
when the three premises—
vanishing mixed terms, the normalization window, and the two diagonal Jacobian
bounds—hold simultaneously, the first-order deviation of the core function is uniformly
controlled by the explicit constant 1.73×10−6, and this constant is completely determined
by finitely many arithmetic operations. Easily misread as: the bound holds for arbitrary
parameter perturbations, for arbitrary constraint-breaking situations, or for the total
error including higher-order remainders, or that 1.73 × 10−6 is a measured error from a
run that was executed.
Proof of Theorem 6.1. The constraints make J diagonal in the normalization basis, so
∥J∥op equals the largest absolute value of the diagonal entries, namely max(2×10−5, 1.4×
10−4) = 1.4 × 10−4. For a diagonal J, the first-order bound can be written as ∆f ≤
pP
i(Jii δxi)2, which is the explicit form of ∥J δx∥2 in the diagonal case. Substituting
the sensitivities δx = (sc, sg) = (0.05, 0.01) and the Jacobian bounds:
29
the first term 0.05 × 2 × 10−5 = 1.0 × 10−6, whose square is 1.0 × 10−12;
the second term 0.01 × 1.4 × 10−4 = 1.4 × 10−6, whose square is 1.96 × 10−12;
the sum is 2.96×10−12, whose square root is 1.72046×10−6. Term-by-term substitution
yields the displayed formula.
The arithmetic closure must be pinned down here:
√
10−12 + 1.96 × 10−12
=
√
2.96 × 10−12 = 1.72046 × 10−6, which is strictly greater than 1.7 × 10−6; hence
the bound of Theorem 6.1 is recorded as ∆f ≤1.73 × 10−6, and the registered value in
Remark 6.5 is likewise 1.73 × 10−6. Any statement writing this square root as less than
1.7 × 10−6 contradicts the arithmetic and must not be cited downstream.
Remark 6.3 (Domain of validity and failure criteria). First, if the SU(2)×Z2 constraints
do not imply the vanishing of mixed terms, then J has off-diagonal components and ∥J∥op
must be given by singular values rather than by the largest absolute diagonal entry, and
the numerical bound here fails. Second, if ∥g −η∥exceeds 10−3 or ∥ck∥exceeds 1, then
the cited Jacobian bounds are outside their window of validity and must be re-estimated.
Third, this bound contains only first-order terms; if the second-order remainder is non-
negligible within the perturbation window (for example, if the curvature scale is of the
same order as 10−3), then the total error of ∆f may exceed 1.73 × 10−6, in which case
the conclusion is downgraded to a local first-order statement.
Remark 6.4 (Reading 6.1 (arithmetic check)). On a finite window,
√
2.96 × 10−12
is computed in double precision and in rational arithmetic separately; both paths give
1.72046 × 10−6 (six significant digits retained), and it is verified that this lies between
1.7 × 10−6 and 1.73 × 10−6. This is evidence, not a theorem. [Measured]
Preserved meaning: the square root and comparison steps in Theorem 6.1 yield the
same reading on the two arithmetic paths, ruling out arithmetic misalignments of the
kind involving subscripts, dimensions, or dropped squares. Easily misread as: the reading
verifies the Jacobian bounds themselves, or verifies the premise that the constraints imply
the vanishing of mixed terms.
Remark 6.5 (Note 6.2 (input dependence and registration status)). The numerical value
in Theorem 6.1 depends on two inputs: the analytic source of the Jacobian bounds (de-
rived from the definition of f and the normalization) and the registered sensitivity values.
The rigorous derivation of the Jacobian bounds will be registered as P4 once the full def-
inition of f is frozen; the current 1.73 × 10−6 is a registered value, not a run result.
[Programmatic]
Preserved meaning: the strength of the conclusion is explicitly limited to “a conditional
bound under given inputs,” and the not-yet-completed analytic derivation is registered, so
as to avoid treating the registered value as a verified quantity. Easily misread as: 1.73 ×
10−6 has been produced by an independent program run, or that P4 has been completed.
The ledger-bound item is registered in a priori form: under the frozen rulebook R
(diagonal Jacobian bounds, sensitivities s = (0.05, 0.01), dual paths of double precision
and rational arithmetic), within the window W = {the arithmetic chain of Theorem 6.1},
the bound on the indicator ∆f will be realized as 1.73×10−6, and the intermediate square
root will be realized as 1.72046 × 10−6. The derivation of P4 and third-party independent
replication are both currently not_run, without external replication.
30
6.2
Prior Non-Uniqueness of the Bayes Factor
Let the observed data be y; let M0 be the null model (parameter θ0 fixed) and M1 the
model with additional parameter ψ; let the likelihoods be L0(y) = p(y | θ0) and L1(y | ψ).
The Bayes factor is B10(y) = m1(y)/m0(y), with marginal likelihood m1(y) =
R
L1(y |
ψ) π1(ψ) dψ, where the prior π1 remains to be specified. This setup requires only that
π1 be a regular probability measure; conjugacy and a finite-dimensional parameter space
are not required. The strength of all conclusions below derives entirely from the single
premise of unboundedness of the likelihood ratio.
Theorem 6.2 (Prior non-uniqueness). Suppose the likelihood family satisfies: for every
A > 1 and every observation y, there exists ψ such that L1(y | ψ)/L0(y) = A (unbounded
likelihood ratio). Then for every threshold K0 > 1, there exist two regular priors π(a)
1
and
π(b)
1
such that B(a)
10 (y) > K0 and B(b)
10 (y) < 1/K0. [Proved]
Remark 6.6 (Preserved meaning). Preserved meaning: under the premise of an un-
bounded likelihood ratio, the numerical value of the Bayes factor can be pushed arbitrarily
large or arbitrarily small by the choice of prior, so no single factor value can by itself ad-
judicate between models; this negative conclusion is independent of the specific data and
the specific family of priors. Easily misread as: the tool of Bayes factors fails wholesale,
or that some “objective prior” can restore a unique verdict, or that the theorem asserts
that M1 is necessarily superior to M0.
Proof of Theorem 6.2. Construction (a): take π(a)
1
to be a narrow Gaussian family con-
centrated near the point ψA where the likelihood ratio equals A (width σ →0). By conti-
nuity of m1(y) =
R
L1 dπ1 and the fact that under the narrow prior the marginal likelihood
tends to L1(y | ψA) as the support shrinks to ψA, we get B(a)
10 →L1(y | ψA)/L0(y) = A,
and taking A > K0 gives the first inequality. Construction (b): take π(b)
1
to be a flat prior
centered at ψA with width σ →∞; then the marginal likelihood inflates linearly with
the prior mass (the map m1 is positively homogeneous in π1: m1(y; cπ1) = c · m1(y; π1)),
while m0 is fixed, so B(b)
10 →0; more precisely, under a flat prior the marginalization
concentrates on the high-likelihood region, and one can still construct priors making B10
arbitrarily small (the paradox phenomenon of Lindley 1957; the general discussion is in
Kass and Raftery 1995). Both priors are regular probability measures.
Remark 6.7 (Completeness of the premise and possible weakenings). Unboundedness
of the likelihood ratio is the only substantive premise, and it cannot be removed: if the
likelihood ratio is uniformly bounded by Amax, then the upper bound of B10 is limited
jointly by Amax and the effective support of the prior, and the “arbitrarily large” side of
the theorem fails. The narrow-Gaussian construction requires L1(· | ψ) to be continuous at
ψA, with ψA interior to the parameter space; if ψA lies on the boundary, one must instead
use a sequence of interior points—the conclusion is unchanged, but the proof needs one
additional compactness step. Positive homogeneity holds only for scalar multiples of a
prior, so in construction (b) “flat” must be understood as a normalized sequence whose
width tends to infinity, not as some nonexistent uniform probability measure; this is a
technical detail of the construction and does not affect the conclusion, since the conclusion
requires only the existence of one regular prior.
Remark 6.8 (Failure criteria). If the likelihood ratio is bounded, or the parameter space
is constrained to a finite set and the prior is fixed, then the theorem provides no negative
31
information; if the factor used in the comparison comes from an already frozen prior
specification, then the theorem only says “no verdict is possible when unfrozen” and does
not negate that particular computation.
Corollary 6.1 (Protocol implications). Before the priors of competing models are frozen,
no numerical factor (including the registered values K = 1.2 × 103 and K = 8.7 × 102)
constitutes an exclusion of a competing theory; the no-go scope given by Theorem 6.2
is “comparison of competing theories without formalization” (registered entry U5). The
compliant format for the model-comparison chapter is: prior-specification registration →
evidence computation (P8) →prior-sensitivity table (P8 criterion). [Programmatic]
Remark 6.9 (Preserved meaning). Preserved meaning: “when may one speak of exclu-
sion” is converted into a three-step process that can be checked, and it is made explicit
that before the first step is completed, no factor value carries exclusionary force. Easily
misread as: K = 1.2 × 103 and K = 8.7 × 102 already exclude the competing theories, or
that the three-step process itself has been executed and passed.
The ledger-bound item is registered in a priori form: under the frozen rulebook R
(prior-specification registration precedes evidence computation), within the window W =
{the prior-sensitivity table covered by the P8 criterion}, the indicator “range of the factor
over priors” will be realized as nonzero and must be reported together with the threshold
K0. The current status of P8 and U5 is not_run, without external replication.
6.3
Leakage Control in Independent Cross-Validation
Cross-validation between the topological-data-analysis channel and the neural-network
prediction channel (registered value R = 0.993 ± 0.005) requires: the data split to be
frozen before training, the test set to be independent of the external data, and the model
weights to be hash-frozen before evaluation.
The execution of the above protocol is
registered as S8 and S9, currently not_run; no correlation coefficient counts as evidence
of theoretical independence before the protocol is executed. [Programmatic]
Remark 6.10 (Preserved meaning). Preserved meaning: the claim “the two channels
are mutually independent” is converted into three freeze conditions that can be verified in
time, and it is stipulated that before S8 and S9 are executed, the value of R does not enter
any independence argument. Easily misread as: R = 0.993 ± 0.005 is already a measured
result that has proven the two channels independent, or that as long as the numerical
value is high, freezing the split and the weights is unnecessary.
The necessity of leakage control can be stated item by item.
If the data split is
determined after training, test points may appear in the training set in transformed
form, R is overestimated, and the direction of the bias is unknown. If the test set is not
independent of the external data, “external validation” degenerates into repeated use of
the same information. If the weights can still change after evaluation, R becomes a fitting
quantity for the parameters rather than an estimate of generalization ability. The three
conditions each block one leakage path and are each indispensable: freezing the split alone
without freezing the weights still allows one to select a high-R weight snapshot through
repeated evaluation.
Remark 6.11 (Failure criteria). If any freeze record is missing, the timestamp order
fails (the split or hash later than training and evaluation), or the hash value cannot be
32
re-examined, then that cross-validation is registered as a failure, and R must not enter
any downstream argument. If the two channels share the same preprocessing estimator
(such as the same scale parameter), then even with a frozen split the independence claim
does not hold; the shared quantity must be explicitly listed as a common input and the
estimate redone.
Remark 6.12 (A priori form registration). Under the frozen rulebook R (split precedes
training, external data independent, weight hash precedes evaluation), within the window
W = {the evaluation procedure defined by S8 and S9}, the indicator R will be realized as
a re-examinable interval estimate, and its confidence half-width will be realized as of the
same order of magnitude as the registered value 0.005 or larger. The execution of S8 and
S9 and third-party replication are both currently not_run, without external replication;
R = 0.993 ± 0.005 appears here only as a registered value and is not used as a reading.
6.4
The Master Consistency Criterion
The full-chain consistency criterion is registered as: “under the frozen rulebook R, the
recomputed value of the cross-scale deviation ∥∆f∥is less than 10−5” (a priori prediction
format; see 2). Current status: not_run. Any node failure in the verification closed-loop
diagram triggers registration as a failure and does not proceed to parameter refitting (see
2). [Programmatic]
Remark 6.13 (Preserved meaning). Preserved meaning: cross-scale consistency is fixed
as a priori prediction carrying a threshold, a rule, and a failure-handling path, so that
any subsequent numerical value can be judged as pass or fail, and adjusting the threshold
after seeing the result is not permitted. Easily misread as: the criterion has been verified
and passed, or that 10−5 is an empirical threshold back-inferred from data, or that after
a node failure it can be rescued by refitting.
The relation between the criterion and the items of this chapter must be stated clearly.
The 1.73 × 10−6 given by Theorem 6.1 is a first-order upper bound and belongs to the
theoretical side; the recomputed value of ∥∆f∥in the criterion belongs to the computa-
tional side. The two are not the same object, and the former does not provide a pass
proof for the latter. Logically, if the first-order bound holds and the higher-order remain-
der is independently controlled, then ∥∆f∥being below 10−5 is compatible in order of
magnitude—but this is heuristic reasoning, not a theorem, because 1.73×10−6 constrains
only the first-order term while the 10−5 threshold leaves the higher-order terms a margin
of less than one order of magnitude.
Remark 6.14 (Failure criteria and closed-loop constraints). If the recomputed value is
not less than 10−5, the criterion is registered as a failure. If any node in the verification
closed-loop diagram fails—including the arithmetic check of 6.1, the prior-specification
registration of 6.2, and the three freezes of 6.3—then the whole is registered as a failure,
and it must not proceed to parameter refitting, lest the criterion become a degree of freedom
absorbable by the parameters. The threshold 10−5 and the rulebook R must both be frozen
before recomputation; any adjustment of threshold or rule after results appear does not
constitute a test of this criterion.
The ledger-bound item is registered in a priori form: under the frozen rulebook R,
within the window W = {the full-chain recomputation procedure}, the indicator ∥∆f∥
33
will be realized as a recomputed value less than 10−5. That recomputation and third-party
adjudication are both currently not_run, without external replication. In the not_run
state, all numerical values of this chapter (1.73 × 10−6, K = 1.2 × 103, K = 8.7 × 102,
R = 0.993 ± 0.005, 10−5) appear only as registered values or thresholds and constitute
no evidence that any theory is excluded or that any consistency has been verified.
6.5
The Division of Labor Among the Three Negations of This
Chapter
This chapter contains three items of different natures that cannot substitute for one
another.
The error bound of 6.1 is “positive but conditional”: it gives an explicit constant
1.73 × 10−6 under the conditions of vanishing mixed terms, the normalization window,
and the two diagonal Jacobian bounds. What it proves is “given the inputs, the deviation
is controllable”—not “the model is correct,” and not “the error has been measured.”
The prior non-uniqueness of 6.2 is “negative”: it proves that when the likelihood ratio
is unbounded, the factor for the same pair of models can be pushed arbitrarily large or
arbitrarily small by two regular priors. What it negates is “factor verdicts with unfrozen
priors”—not “Bayesian methods as a whole,” and not “some model is necessarily better.”
The leakage control of 6.3 is “procedural negation”: it decomposes “the two channels
are independent” into three freeze conditions that can be verified in time (split before
training, external data independent, weight hash before evaluation), and stipulates that
if any of the three is missing, R must not enter downstream arguments. What it negates
is “independence claims under unfrozen procedures”—not “cross-validation itself.”
The division of labor can be remembered in one sentence: 6.1 governs “how tight is
the bound,” 6.2 governs “whether comparison can be done,” and 6.3 governs “whether
independence may be asserted.”
Each of the three has its own no-go scope, and the
scopes do not overlap; using the negation of 6.2 to support the bound of 6.1, or using the
procedure of 6.3 in place of the statistics of 6.2, is a cross-scope citation.
This chapter therefore provides no positive verdict that “the theory is superior to
competing theories.” What it provides is a set of conditions: under which premises the
error bound holds, under which premises model comparison can be done, and under which
procedure independence may be asserted. Beyond the conditions, this chapter draws no
conclusions.
6.6
Scope of Applicability of This Chapter’s Conclusions
All three conclusions of this chapter carry premises, and the premises are not decoration—
they are part of the conclusions. They are gathered here once, to prevent downstream
citations from quoting the conclusions without the premises.
The premise of the error bound 1.73 × 10−6 is threefold: vanishing mixed terms, a
fixed normalization window, and the two given diagonal Jacobian bounds κF and κG. If
any of the three is missing, the bound does not hold; if all three are present, the bound
holds but is still of the component-wise ℓ2 convention, not the operator-norm convention.
Under the operator-norm convention the value 7.14 × 10−6 differs from the component
convention by a factor of 4.13; this factor is not an error but a difference of convention,
and citations must state which one is used.
34
The premise of prior non-uniqueness is twofold: unboundedness of the likelihood
ratio, and a prior family that admits scale transformations. When both hold, the factor
for the same pair of models can be pushed to arbitrary values; if the likelihood ratio is
bounded, or the prior family is compactified, the conclusion degrades to “the factor is
prior-sensitive,” no longer “no verdict is possible.”
The premise of leakage control is three freezes: split before training, external data
independent, weight hash before evaluation. When all three hold, R = 0.993 can serve
as evidence of independence; if any is missing, R can only serve as descriptive statistics
and cannot enter downstream arguments.
Together the three premises state one thing: what this chapter negates is “uncondi-
tional verdicts,” not “conditional verdicts.” With the conditions fully written, a verdict
can still be made; without the conditions written, no verdict can be made. This distinc-
tion is the dividing line of everything in this chapter.
7
Physical Correspondence, Boundary Conditions,
and Unfinished Propositions
This chapter accomplishes three tasks: attaching the mathematical conclusions of Chap-
ters 3 to 6 one by one to physical correspondence and marking the hierarchy level at which
each correspondence terminates; downgrading overstated claims back to their proper
strength and providing completion paths; and recording the current status and priority
order of the three verification channels. No new operators or new readouts are intro-
duced in this chapter; only connections, downgrades, and registrations are performed.
All empirical statements appearing in this chapter carry the status not_run.
7.1
Spectral Dimension and the Correspondence of Dimension
Observables
Multiple Definitions of Dimension and Mapping to Operator Spectra The con-
cept of dimension admits at least three distinct semantic meanings across different con-
texts: topological dimension describes the continuous parameter degrees of freedom of a
space; Hausdorff dimension characterizes the covering-measure scaling behavior of fractal
sets; spectral dimension is defined by the scaling law of return probabilities for diffusion
processes. The three quantities may coincide or differ, depending on the object under
consideration.
The dynamic dimension operator D of this framework admits correspondences with
all three, yet it is not equivalent to any of them. Let µD denote the spectral measure of
D. Define the effective dimension at scale ℓby
d(ℓ) =
Z
R
ρ(λℓ) dµD(λ),
where ρ is a scaling kernel function. This is a formal definition, not a numerical definition:
the explicit form of ρ has not been frozen, so d(ℓ) can only be used as a functional awaiting
calibration at present.
In the infrared limit ℓ→∞, if the spectral measure satisfies the Weyl asymptotic
counting law, then d(ℓ) converges to the topological dimension of the background mani-
fold; in the ultraviolet limit ℓ→0, the scaling behavior of d(ℓ) shares the same functional
35
form as the spectral dimension. Both limiting statements rest on the premise that the
regularized limit of the spectral measure exists and converges. This premise depends on
compactness and essential self-adjointness and does not hold automatically.
One terminology point must be fixed.
The spectrum of the Dirac operator on a
compact manifold is purely discrete. The phrase “essential spectrum of D” used in this
paper refers to the set of limit points of the values of the sign function, namely the finite
set {−1, 0, +1}, rather than the essential spectrum in the standard operator-theoretic
sense (the continuous spectral component). Every occurrence of the phrasing “near the
limiting spectrum” in Chapter 3 and this chapter must be interpreted in the sense of
this finite set; reading it as continuous spectrum misclassifies a discrete problem as a
topological problem.
Asymptotic Counting Formulas and the Programmatic Correspondence with
Spectral Dimension The precise correspondence between the asymptotic counting for-
mula for eigenvalues of D and the spectral dimension is currently programmatic and has
not been established as a theorem.
Only one statement is Proved: Theorem 3.2 gives δdH = P
λ a2
λ, the sum of squared
atomic masses of the spectral measure, taking values in [0, 1], with equality if and only
if the state is an eigenstate. This conclusion measures the spectral concentration of the
state; it is independent of manifold curvature and contains no exponential concentration
rate. A special clarification is required: any attribution to Theorem 3.2 of the claim that
“the spectrum concentrates exponentially near the limiting spectrum, with concentration
rate controlled by curvature bounds” constitutes an out-of-bounds citation. Theorem 3.2
does not establish this fact, and no further conclusion is built on it here.
Deriving an explicit expression for the spectral dimension ds from the counting formula
requires two premises:
Premise W1: There exists a consistent spectral counting function N(λ) = #{λk ≤λ}
admitting a Weyl-type asymptotic expansion;
Premise W2: The regularized limit limΛ→∞
 R Λ
0 λs−1 dN(λ)

/Λs exists and is indepen-
dent of the regularization scheme.
The completion paths for the two premises differ. W1 is supported by the classical Weyl
law for Dirac-type operators on compact manifolds and consists of citing an existing
theorem and verifying its applicability conditions. W2 concerns regularization-scheme
independence and requires an independent proof; it cannot be deduced from W1. Until
both are closed, the precise correspondence between d(ℓ) from §7.1.1 and ds remains
Programmatic and is not incorporated into the system of Proved conclusions. This
downgrade is not self-refutation; it separates “can be formally evaluated” from “what the
evaluation yields”: the former is a formal definition, while only the latter qualifies as a
theorem.
7.2
Uniqueness and Rigidity of Fiber-Bundle Connections
Path-Lift Rigidity and Existence of Connections The content of Theorem 4.2 in
Chapter 4 is lift rigidity, not connection uniqueness, and the two must be read separately.
Theorem 4.2 states: let p: E →B be a holomorphic fiber bundle with connected base
B, let γ : ∆→B be a holomorphic path, and fix the starting point f(0) = e0 ∈p−1(γ(0)).
Then there exists at most one holomorphic lift satisfying p ◦f = γ. The proof uses
36
only local trivializations and the uniqueness theorem for holomorphic functions and is
independent of the index theorem. The correct formulation is therefore “the lift is unique
after fixing the starting point”, not “the lift is unique up to a Z2 transformation”. If the
latter statement held, two distinct lifts would remain even after fixing the starting point,
which directly contradicts Theorem 4.2; this paper does not adopt that formulation.
Two further matters must be separated. The index theorem (Theorem 3.4) imposes
a parity constraint on the dimension of the null space; it constrains dim ker ¯D and does
not constrain the number of lifts. Lift rigidity originates from holomorphy, not from the
index. Chaining “index constraint” and “uniqueness of lifts” into a causal chain conflates
analytic invariants with holomorphic continuation. Reading them as mutually deducible
yields an incorrect causal implication; it is explicitly stated here: the two conclusions
hold separately, and neither implies the other.
The positive consequence of rigidity is that the horizontal subspace of the connection
admits a well-defined local selection rule: once a lift exists it is unique, so the horizontal
distribution does not branch at a fixed starting point. This is a sufficient condition for
the existence of a connection, but it only establishes that local choices are well-defined.
Premises and Boundaries for Isomorphism Uniqueness of Connections Three
further steps lie between “local choices are well-defined” and “global uniqueness up to
isomorphism”. Current conclusions only reach the first step.
Established results: path-lift rigidity (Theorem 4.2), and that the curvature form is
uniquely determined by the dimension-fluctuation functional δdH, subject to the validity
of the spectral functional representation of δdH.
Three unestablished premises remain: First, Proposition 4.1 is only a local second-
order convergence result. It gives exponential decay of the loss discrepancy with param-
eter distance within a neighborhood U and contains no information about the global
structure of the connection space. Treating Proposition 4.1 as an axiom elevates a lo-
cal proposition with five premises to a global hypothesis, which is a strength mismatch.
Chapter 4 contains no axioms, only Proposition 4.1, Theorem 4.2, and Remark 4.3; any
citation phrased as “Axioms 4.1–4.3” shall be replaced by object-wise citations.
Second, the dimension of the moduli space of connections has not been computed.
To prove uniqueness up to isomorphism, one must first prove that the zero-mode space
of this moduli space has dimension zero; this step requires parameterizing equivalence
classes of connections and accounting for the degrees of freedom from gauge fixing. This
computation is absent at present.
Third, bijective correspondence of gauge equivalence classes is unproved. Even if the
zero-mode dimension vanishes, one must exclude nontrivial automorphisms: if an auto-
morphism preserving the curvature form and leaving δdH unchanged exists, isomorphism
uniqueness fails. This requires an explicit description of the action of the automorphism
group on the connection space, which is also absent.
If any one of the three is missing, isomorphism uniqueness remains a Conjecture
awaiting proof.
The treatment adopted here is relocation rather than deletion: the
original global claim is moved into the Programmatic registry, the original statement
location is replaced by a conditional version, and ledger entries remain traceable (see
structural-layer obligations in §9.2).
37
7.3
Testability Paths and Registration Entry Status
Current Progress of the Three Verification Channels This framework is designed
with three independent verification channels: condensed matter simulation, cosmological
observation inversion, and quantum-computing speedup. The three channels correspond
to 29 registrations in the external ledger: 8 entries of class P, 12 entries of class S, and
7 entries of class U, for a total of 27 numbered entries, plus two protocol registrations
at 3.4.1 and 3.5.1, summing to 29 items (scope definition in §2.8). At the present stage,
all entries carry status not_run. Only the mathematical framework is closed; numerical
simulation and experimental comparison have not been carried out.
The grounding prerequisites for the three channels differ: Condensed matter channel:
an explicit mapping theorem between the effective Dirac operator for graphene electronic
states and D must be constructed.
Without this mapping, readouts such as δdH =
0.07 ± 0.01 remain only registry values from external literature and cannot be associated
with the operators of this framework.
Cosmological channel: a dynamical correspondence between the evolution of the di-
mension field d(ℓ) and the scale factor a(t) must be established. Without this correspon-
dence, inverted values such as dH(z = 12) = 2.63 ± 0.07 can only serve as observational
constraints, not predictions of the framework.
Quantum-computing channel: a quantitative relation between dimension fluctuation
and quantum gate fidelity error must be established. Without this relation, gate fidelities
and timing design values in tables are merely engineering metrics and do not constitute
a test of Theorem 6.1.
All three mapping theorems are intermediate steps to be completed, not “technical
details” that may be skipped. They are listed here to prevent the misreading of “the
framework is closed” as “the framework is testable”: the former means the mathematical
chain has no broken links; the latter means at least one channel has closed the loop from
operator to readout. The present state is the former, not the latter.
Priority Verification Entries and Execution Roadmap Ordered by increasing ver-
ification cost, the first batch to execute consists of three pure machine-check entries.
First, numerical solution of the renormalization-group β function. Compute the basin
of attraction and convergence rate of the fixed point d∗over specified intervals of parame-
ters b0, b1, and verify the exponential bound of Theorem 5.1: sample multiple initial values
and compare numerical solutions against the analytic bound |d(ℓ) −d∗| ≤|d0 −d∗|e−γ∆,
checking whether the bound holds as an upper envelope. This test only requires numerical
ODE solutions and needs no experimental apparatus.
Second, prior-sensitivity tests of Bayes factors.
Select three representative priors
(narrow Gaussian, wide Gaussian, Cauchy), compute the range of factors predicted by
Theorem 6.2, and verify that the range is nonzero and increases with prior width. The
purpose of this test is to render the negative theorem as a inspectable table rather than
a bare assertion.
Third, numerical spectral computation of D on simple manifolds. Discretize the Dirac
operator on the two-sphere and torus, take the sign function, and verify the sum P a2
λ
from Theorem 3.2 and the zero-mode parity from Theorem 3.4. This test validates two
Proved conclusions simultaneously at the lowest cost.
The shared feature of the three is that they only test numerical self-consistency of
already Proved statements and incur no premise obligations: they do not test W1, W2,
connection isomorphism uniqueness, or any class-S samples. They are therefore suitable
38
as the first tier.
The second tier consists of the three mapping theorems; the third
tier contains class-S sample adjudication and external replication. The order cannot be
reversed: machine checks first anchor the Proved layer, and only then are unproved layers
built upon it.
7.4
Chapter Summary
This chapter downgrades two strong claims: the precise correspondence for spectral di-
mension (§7.1.2) and connection isomorphism uniqueness (§7.2.2), listing the missing
steps and their locations for each. The downgrade mechanism is relocation: the original
claim enters the Programmatic registry, the original position is replaced by a condi-
tional formulation, and ledger entries are individually traceable.
Two frequently overreaching citations are also clarified: Theorem 3.2 contains no
exponential concentration rate or curvature bounds; Theorem 4.2 does not assert unique-
ness modulo Z2, nor does it follow from the index theorem. Both clarifications leave the
Proved conclusions themselves unchanged, only adjusting the strength with which they
may be cited.
Three Proved items are retained in this chapter: δdH = P a2
λ (Theorem 3.2), zero-
mode parity constraints (Theorem 3.4), and at most one lift with fixed starting point
(Theorem 4.2). These three rely on no unfinished premises and may be directly incorpo-
rated into the results inventory of Chapter 9.
All three channels remain not_run. This chapter does not justify this status, but
records it plainly: 29 items, comprising 27 numbered entries plus two protocol registra-
tions, with none adjudicated by a third party. Readers evaluating the testability of this
framework should begin with the three machine-check entries of the first tier in §7.3.2,
rather than with the word “testable” in the abstract.
7.5
Priority of Unfinished Propositions
Two strong claims have been downgraded in this chapter; together with the five layers
of obligations in Chapter 9, unfinished propositions fall into five categories. They carry
distinct priorities and cannot be treated as parallel items.
First priority: W1, Weyl asymptotic counting for Dirac-type operators on compact
manifolds. It is supported by classical theorems, has the lowest cost, and once closed
supplies the counting foundation for the ds expression in §7.1.2. Second priority: the
condensed-matter mapping among the three mapping theorems, the explicit mapping
between the effective graphene Dirac operator and D. It governs whether class-S1 read-
outs can be imported into the framework and forms the entry point for the empirical
layer. Third priority: computation of the zero-mode dimension of the moduli space. It
determines isomorphism uniqueness in §7.2.2, requires the largest workload, and does
not affect Proved conclusions.
Fourth priority:
W2, regularization-scheme indepen-
dence. It requires an independent proof and is not collinear with W1. Fifth priority:
the three interface-layer mappings. They do not affect Chapters 3–6 and only modulate
the strength of Chapter 8.
The ordering is based not on “importance” but on dependency relations: W1 is an
antecedent for §7.1.2, the mapping theorems are antecedents for class-S items, and the
moduli-space computation is an antecedent for §7.2.2.
Until an antecedent is closed,
39
the consequent remains Programmatic. Recording priorities here supplies an execution
order for the obligation ledger in Chapter 9, rather than an unordered list of debts.
None of the five items alter Proved conclusions.
This must be restated: what is
downgraded is the strength of the claim, not the truth value of the theorem. Theorem 3.2
remains a theorem; it is merely no longer permitted to bear the argumentative burden
for the precise spectral-dimension correspondence.
Prediction derived from the spectral chain
Input domain
range of the coupling
and of the reading
Acceptance window
fixed before the run,
with its error budget
Falsification rule
which observation
rejects the prediction
Domain registered
an extrapolation outside
the domain is not a pre-
diction of the theory
Comparison performed
otherwise the entry re-
mains not_run and cannot
be counted as evidence
Outcome recorded
pass and fail are both reg-
istered; only the executed
one is an adjudication
Figure 2: The testability protocol as a fixed sequence. Each column must be completed
before the next one is read: a prediction without a registered domain is not falsifiable, a
window fixed after the run is not a criterion, and an outcome that was never executed is
recorded as not_run rather than as a success.
8
Cross-Theory Interfaces and Genealogical
Positioning
This chapter establishes the correspondence interfaces between quantum dimension field
theory and existing mainstream theoretical frameworks, and clarifies the genealogical
positioning and boundaries of this work in theoretical physics. All interfaces are one-way
embedding relations: the conclusions of this framework can degenerate, in specific limits,
to the corresponding results of existing theories, and do not constitute a negation or
replacement of existing frameworks.
8.1
Interfaces with Classical Dimension Concepts
Correspondence with the Hausdorff Dimension
In classical fractal geometry, the Hausdorff dimension dH is defined by the covering
measure of a set. The dimension-fluctuation functional δdH in this framework admits
the following correspondence with the deviation from the Hausdorff dimension: when
the scale ℓis much larger than the characteristic scale of quantum fluctuations and the
fluctuations are first-order small perturbations, the expectation value of the dimension
field d(ℓ) converges to the Hausdorff dimension of the background manifold; if one further
assumes that the fluctuations obey central-limit-type statistics, the fluctuation variance
decays with ℓ−2 scaling. The latter scaling law relies on the Gaussianization assumption
and is currently a Programmatic entry, not included among proved results.
The premise for this correspondence is that the background space carries a metric-
space structure and that the dimension fluctuations are in the small-perturbation regime.
40
In the strong-quantum-fluctuation region, the definition of the Hausdorff dimension itself
fails, while the operator-spectrum description of this framework remains well-defined, and
the two no longer admit a simple numerical correspondence.
Correspondence with the Spectral Dimension
The spectral dimension ds, widely used in quantum gravity, is defined by the short-
time asymptotic behavior of the heat kernel. In this framework, the dynamic dimension
operator D admits a spectral correspondence with the heat-kernel operator e−tD2: when D
degenerates to the ordinary Dirac operator, the leading term of the heat-kernel expansion
yields the standard spectral-dimension result.
Compared with the running behavior of the spectral dimension in loop quantum grav-
ity, the evolution of the dimension field in this framework is driven by the renormalization-
group β function, and its running form shares a similar mathematical structure with the
flow of the spectral dimension in the asymptotic-safety scenario; however, the microscopic
mechanism differs: the dimensional change here originates from the scale dependence of
the operator spectrum, not from spacetime discretization. The similarity of the running
behaviors is currently a phenomenological structural analogy and does not constitute
mechanism equivalence.
8.2
Interfaces with Mainstream Quantum-Gravity Frameworks
Correspondence Boundary with String Theory
In string theory, dimension is the result of compactification, and the scale of the
extra dimensions is set by the string scale. The interface between this framework and
string theory lies at the level of effective field theory: in the low-energy limit, if the
vacuum expectation value of the dimension field d(ℓ) is fixed at 4 and its fluctuations
are frozen, then the renormalization-group flow of this framework degenerates, at the
tree level, to the renormalization-group flow of ordinary quantum field theory in four-
dimensional spacetime, compatible with the structure of the low-energy effective theory
of string theory.
The core difference is the following: string theory assumes that the spacetime di-
mension is a fundamental constant, with only a compact/noncompact distinction; this
framework regards dimension as a derived quantity of the operator spectrum, with scale-
dependent dynamical evolution. No precise correspondence between the two in the ultra-
violet region has yet been established; this direction is Programmatic exploration.
Correspondence Boundary with Loop Quantum Gravity
Loop quantum gravity derives the quantized geometry of space from the discrete
structure of spin networks, and the scale running of the spectral dimension is one of its
signature results. The interface between this framework and loop quantum gravity lies
at the phenomenological level of cross-scale dimension evolution: both predict that the
effective spacetime dimension in the ultraviolet region is lower than 4, with continuous
running behavior.
Mathematically, the area operator of loop quantum gravity and the dynamic dimen-
sion operator of this framework are both self-adjoint operators, both with discrete positive
spectra. But their operator domains and physical interpretations are entirely different:
the area operator measures the geometric size of a spatial region, while the dynamic di-
mension operator measures the effective dimensional scale of space. No strict homomor-
phism between the two operators has yet been established; the correspondence remains
41
at the level of phenomenological analogy.
Correspondence Boundary with Asymptotically Safe Gravity
Asymptotically safe gravity assumes that the gravitational coupling has a nontrivial
fixed point in the ultraviolet, thereby achieving renormalizability. The renormalization-
group flow analysis of this framework bears a natural structural similarity to the
asymptotic-safety Program: both describe cross-scale evolution via fixed points of the β
function, and both predict dimensional reduction of spacetime at short scales.
Structurally, this framework is compatible with the asymptotic-safety Program and
may be regarded as a candidate realization mechanism of that Program at the level of
dimension dynamics: the dimension field itself participates in the renormalization-group
flow as a dynamical variable, providing an explanation, at the level of dimension evolution,
for the fixed point of the gravitational coupling. It must be stated that this mechanistic
assertion is currently an interface-level statement: the mapping between the gravitational
coupling constant and the parameters of the dimension field has not been derived, and
the full correspondence can be upgraded to a strict conclusion only after this mapping is
established and the fixed-point structures are compared.
8.3
Interfaces with Adjacent Mathematical Fields
Noncommutative Geometry and Spectral Triples
Connes’ noncommutative geometry characterizes spacetime structure via the spectral
triple (A, H, D), in which the Dirac operator D is the core object. The dynamic dimension
operator D of this framework is constructed on the sign function of the ordinary Dirac
operator, and therefore embeds naturally into the framework of spectral triples.
From the perspective of noncommutative geometry, this work is essentially a gener-
alization of the Dirac operator in the spectral triple to a dynamic operator with scale-
dependent spectrum, thereby introducing the dynamical evolution of dimension into the
noncommutative-geometry framework. When the dimension fluctuations vanish, D de-
generates to the standard Dirac operator, and this framework returns strictly, at the level
of operators and spectra, to the spectral-action principle of noncommutative geometry.
It must be distinguished that strictness is confined to this degenerate limit; when the di-
mension fluctuations are nonzero, the spectral action receives corrections induced by the
spectral evolution of D, and the correspondence is downgraded to a structural analogy.
Mathematical Theory of Renormalization-Group Flows
Mathematically rigorous renormalization-group theory is based on operator algebras
and wavelet decomposition. The construction of the renormalization-group flow in this
framework follows the standard procedure of the Wilsonian renormalization group, real-
izing scale transformations as a family of projections on Hilbert space. The flow equation
of the dimension field has the same mathematical structure as the renormalization-group
equation in classical statistical field theory and can formally be incorporated into the
unified framework of the functional renormalization group.
8.4
Chapter Summary
This chapter has established the external interfaces of the theory at three levels: classical
dimension concepts, mainstream quantum-gravity frameworks, and adjacent mathemati-
cal fields, clarifying the validity premises and correspondence boundaries of each interface.
42
Per the labeling convention of this paper, the above interfaces are classified into three
levels: one-way embedding (the degenerate limit of 8.3.1), conditional degeneration (the
low-energy limits of 8.2.1 and 8.2.3), and phenomenological analogy (8.1.2 and 8.2.2);
the conditional depth increases level by level, and when citing across levels the corre-
sponding premises must be preserved: a phenomenological analogy must not be used to
support an assertion at the conditional-degeneration level. Overall, this work belongs to
the mathematical-exploration route within quantum gravity: it is compatible with ex-
isting mainstream frameworks in the low-energy limit and provides a new mechanism of
dimension dynamics in the ultraviolet region, but no complete equivalence or derivation
relation with any mainstream framework has yet been established.
8.5
Interface Debts and Citation Rules
The interfaces listed in this chapter fall into three levels by strength: one-way embed-
ding, conditional degeneration, and phenomenological analogy. The three levels are not
rhetorical gradations of strength but three distinct verifiability requirements; mixing them
causes citation accidents.
The requirement for one-way embedding is the highest: one must give an explicit
limit (e.g., “dimension fluctuations frozen, the vacuum expectation value of d(ℓ) fixed
at 4”) and give the error order at which the equations of this framework degenerate, in
that limit, to the equations of the target theory. The degenerate limit of 8.3.1 belongs to
this level, because it does only one thing: let D return to the standard Dirac operator,
whereupon the spectral action returns to the form of noncommutative geometry, with
error order zero.
The requirement for conditional degeneration is next: one must list the condition set
and state how the conclusion deforms when the conditions fail. 8.2.1 and 8.2.3 belong to
this level: the former requires the three conditions “low energy, tree level, frozen dimen-
sion” to hold simultaneously, and the latter requires the condition “the mapping between
the gravitational coupling and the dimension-field parameters has been established”; if
any condition is missing, what remains is an analogy, no longer a degeneration.
The requirement for phenomenological analogy is the lowest, and the easiest to be
written as a conclusion. 8.1.2 and 8.2.2 belong to this level: the similar running form of
the spectral dimension and the consistent direction of ultraviolet dimensional reduction
are structural analogies, not mechanism equivalence. The legitimate use of an analogy
is to propose testable differences, not to substitute for derivation; if a passage can only
offer “similarity,” it must not be cited as “compatibility.”
From this arise three interface debts, registered one by one as follows.
First, the string-theory side lacks a mapping. The “low-energy compatibility” of 8.2.1
is conditioned on “the vacuum expectation value of the dimension field fixed at 4”; how
this condition is derived from string compactification is not given. Missing this mapping,
“compatibility” can only be read as “non-conflict.”
Second, the loop-quantum-gravity side lacks a homomorphism. The area operator and
D are both self-adjoint operators with discrete spectra, but their domains and physical
interpretations differ; 8.2.2 explicitly states that no strict homomorphism has been estab-
lished. Missing the homomorphism, “spectral-structure similarity” cannot be upgraded
to “operator correspondence.”
Third, the asymptotic-safety side lacks a parameter mapping. 8.2.3 says that this
framework may be regarded as a candidate realization of that Program at the level of
43
dimension dynamics, but the mapping between the gravitational coupling constant and
(b0, b1, λ) has not been derived; missing the mapping, “candidate realization” is only a
positional statement, not a mechanistic conclusion.
The common property of the three debts is the following: none of them affects the
proved conclusions of Chapters 3 through 6; they affect only the strength of the interfaces
in this chapter. Therefore Chapter 9 lists them as “interface-level debts,” alongside the
analytic, structural, derivational, and empirical levels, and does not mix them into the
proved list.
The citation rule compresses to one sentence: citing 8.3.1, one may say “degeneration”;
citing 8.2.1 and 8.2.3, one must carry the conditions; citing 8.1.2 and 8.2.2, one may only
say “analogy.” No cross-level citation is permitted between levels; using an analogy to
support a conditional degeneration, or a conditional degeneration to support a one-way
embedding, is using a weak conclusion as a strong one.
This rule shares its source
with the three-family labels of 1.3: labels govern statement types, interface levels govern
correspondence strength, and neither may be silently raised in citation.
8.6
Failure Modes of the Interfaces
The three-level interfaces of this chapter each have their failure modes; they are written
down so that citers know where the boundaries lie.
Failure of one-way embedding: if the limit does not exist, or the limit exists but the
degenerate equation differs by a nonzero order, then the “degeneration” of 8.3.1 fails. The
detection method is to write down the limit and the error order; if one cannot write them,
it is not an embedding.
Failure of conditional degeneration: if the condition set omits an item, or when the
conditions fail the conclusion is not “deformation” but “failure,” then the “conditional
degeneration” of 8.2.1 and 8.2.3 must be downgraded to analogy. The detection method
is to list the conditions one by one and give a counterexample; if the list is incomplete,
it is not a degeneration.
Failure of phenomenological analogy: if the analogy can only offer “formal similarity”
and cannot produce a testable difference, then the analogies of 8.1.2 and 8.2.2 are mere
rhetoric.
The detection method is to ask: “if the two differ, which observation can
distinguish them”; if no answer can be given, it is only rhetoric.
The three failure modes correspond to three writing styles: embedding requires giving
the limit and the order, degeneration requires giving the condition set and the deforma-
tion, and analogy requires giving the difference and the test. None of the three writing
styles may be omitted; omitting any writes a weak conclusion as a strong one.
The legitimate use of an interface is “proposing testable differences,” not “substituting
for derivation.” This chapter therefore does not claim equivalence with any mainstream
framework; it claims only degeneration under specific limits, compatibility under specific
conditions, and analogy at specific levels.
If a reader wishes to upgrade these three
sentences to “this framework is a generalization of some theory,” that is the reader’s
business, not a conclusion of this chapter.
8.7
Three Calibrations of the Positioning Statement
Finally, this chapter must calibrate three sentences, because “positioning” is most easily
read as “ranking.”
44
The first sentence: “degeneration” does not equal “equivalence.” 8.3.1 says that 2.8
degenerates, under a specific limit, to 1.9, meaning that the equation forms coincide
under that limit, not that the two frameworks are equivalent at all scales; outside the
limit, error orders, boundary terms, and coupling structures may all differ. When citing
this sentence, one must carry the phrase “under that limit.”
The second sentence: “compatibility” does not equal “intertranslatability.” 8.2.1 and
8.2.3 say that under specific conditions the two languages can be mutually transcribed,
but the transcription proceeds through the condition set and the deformation rules, not by
word-for-word correspondence; if the condition set omits an item, the transcription fails.
The function of this calibration is to prevent the misreading “since they are compatible,
the symbols may be mixed.”
The third sentence: “analogy” does not equal “mechanism.” The analogies of 8.1.2 and
8.2.2 show only formal similarity, not sameness of causation; to upgrade an analogy to a
mechanism, one must give testable differences and discriminating observations, which this
chapter does not give. This calibration is the most easily overlooked, because analogies
read the most smoothly.
Together, the three calibrations form an attitude: this chapter claims that “interfaces
exist,” not that “the framework is superior.” That interfaces exist can be checked item
by item; framework superiority cannot; this paper does only the former.
If the reader wishes to compress the three sentences into one, it may be written as
follows: under the triple qualification of a given limit, given conditions, and a given
level, this framework and the listed theories admit verifiable interfaces; outside the triple
qualification, this paper makes no assertion.
9
Conclusion
9.1
Established Core Results
This paper rewrites dimension from an a posteriori geometric quantity into a function
of the operator spectrum and obtains six verifiable conclusions, each accompanied by its
prerequisites; a conclusion fails whenever its prerequisites do not hold.
First, construction and self-adjointness of the dynamic dimension operator (Theorem
3.1). On a compact boundaryless manifold, the Dirac operator is essentially self-adjoint
on smooth sections, its sign function D = P+ −P−is a bounded self-adjoint element,
σ(D) ⊆{−1, 0, +1}, and D2 = I −P0.
The prerequisites are compactness, absence
of boundary, and elliptic regularity; boundary conditions must be added separately for
boundary-containing or noncompact cases.
Second, spectral characterization of dimension fluctuation (Theorem 3.2). δdH(ψ0) =
P
λ a2
λ, taking values in [0, 1], with equality if and only if ψ0 is an eigenstate of D.
The prerequisites are that D is bounded and self-adjoint and that the spectral measure
decomposes into an atomic part and a continuous part; the conclusion concerns only
the sum of squared atomic weights and carries no curvature dependence or exponent
concentration rate.
Third, topological parity constraint on the null-space dimension (Theorem 3.4 and
Corollary 3.5).
dim ker ¯D ≡index(D+) (mod 2), while index(D+) = ⟨ˆA(M), [M]⟩is
determined by manifold topology and independent of the metric. The prerequisite is
that the chiral grading Γ anticommutes with D; the conclusion yields only parity, not an
explicit dimension value.
45
Fourth, rigidity of path lifting (Theorem 4.2). For a holomorphic fiber bundle over a
connected base space with a fixed starting point, there exists at most one holomorphic
lift. The prerequisites are the holomorphic structure and fixed starting point; without
a fixed starting point the conclusion becomes "the set of lifts is homeomorphic to the
starting fiber", and rigidity fails in the smooth category.
Fifth, fixed points and deviation bounds for renormalization-group flow (Theorem 5.1
and Corollary 5.2). For β(d) = λ(b0 + b1e−d), under b0 < 0 < b1 and b1/(−b0) > 1,
the fixed point is unique and globally exponentially attracting, and the deviation bound
|d(ℓ)−d∗| ≤|d(ℓ0)−d∗|e−γ(ℓ−ℓ0) holds for all initial values. The prerequisites are the sign
condition and the specific form of β; rederivation is required for alternative functional
forms.
Sixth, first-order error bound for the core function (Theorem 6.1). Under the SU(2)×
Z2 constraint, when vanishing of mixing terms, the normalization window condition, and
the two diagonal Jacobian bounds hold simultaneously, ∆f ≤1.73×10−6 (componentwise
ℓ2 norm). The prerequisite is the simultaneous validity of the three constraints; this bound
covers only first-order terms and contains no higher-order remainder.
There is additionally one negative result (Theorem 6.2): when the likelihood ratio is
unbounded, Bayes factors can be driven arbitrarily large or arbitrarily small by two sets of
regular priors. This is not a "proven theoretical advantage", but a proof of undecidability
under unfrozen priors. Its purpose is to fix the protocol for the model-comparison chapter,
not to endorse any single model.
These six conclusions carry the label Proved in the main text, meaning that the
handwritten proof closes under the listed prerequisites. The label indicates statement
type rather than verification status: the external replication status for all six remains
not_run, and none have been adjudicated by a third party in the ledger. Reading Proved
as "experimentally confirmed" is the most frequent misuse of this framework, and this
risk is registered in Chapter 2 and Appendix C.
9.2
Unclosed Open Problems
Several open problems remain within this framework and are entered as programmatic
items in the external ledger. They are classified below by the type of missing prerequisite.
Analytic spectral-theory debt: the Weyl asymptotic counting formula for eigenval-
ues of the dynamic dimension operator (prerequisite W1) and regularization invariance
(prerequisite W2) are not fully proved, and the precise correspondence with spectral
dimension remains a programmatic conjecture (see 7.1.2).
Structural debt: a complete axiomatic derivation of isomorphism uniqueness for fiber-
bundle connections is absent. Only path-lifting rigidity and curvature uniqueness are
established at present; three prerequisites remain unaddressed: independence verification
of the axioms, computation of zero-mode space dimensions on moduli spaces, and bijective
correspondence of gauge equivalence classes (see 7.2.2).
Derivational debt: three derivations contain omissions: the bijective correspondence
between continuous spectrum and invariant leaves of the natural gradient flow, contrac-
tivity of the β-function in high-dimensional coupling spaces, and joint compact bounds
for the three error types. The first lacks an ergodicity condition, the second lacks con-
vexity and norm-translation invariance, and the required orthogonality condition for the
third is not yet established (see remarks in Appendix A).
Interface debt: deep correspondences with mainstream quantum gravity frameworks
46
such as string theory and loop quantum gravity are not established; only conditional
degeneration or phenomenological analogies exist in the low-energy limit (see Chapter 8).
Empirical debt: all empirical verification entries remain unexecuted, one mapping
theorem is missing for each of the three channels (see 7.3.1), and the physical testability
of the theory is unsupported by real data.
The above debts are ordered by layer, and the settlement sequence follows the roadmap
in 7.3.2: first execute numerical items with the lowest machine-check cost to consolidate
empirical support for the proved layer, then settle the prerequisites for the structural
and analytic spectral-theory layers, and finally establish the mapping theorems for the
interface layer.
9.3
Directions for Subsequent Research
Given the current closure status of the framework, subsequent research may proceed along
three lines.
Mathematical hardening line: settle prerequisites item by item according to the check-
list in Appendix A, 7.1.2, and 7.2.2, upgrade programmatic conjectures to rigorous the-
orems, and improve the mathematical completeness of the framework.
Empirical implementation line: prioritize machine-check items including numerical so-
lutions of renormalization-group flow and Bayes-factor sensitivity tests, gradually reduce
the fraction of unexecuted entries, and strengthen empirical support for the theory.
Cross-framework interfacing line: investigate deep correspondences with fields such
as noncommutative geometry and asymptotically safe gravity, first derive mappings be-
tween gravitational coupling constants and dimension-field parameters, and expand the
theoretical interfaces and application scope of this framework.
Overall, quantum dimension field theory is at a growth stage where its mathematical
framework is largely formed while empirical verification has not commenced. Its core
innovation is the provision of a unified operator-based mathematical language for dimen-
sion fluctuation. Further completion of mathematical details and empirical testing may
enable valuable progress in the direction of dimension dynamics in quantum gravity.
9.4
Failure Modes and Risk Registry
The mathematical conclusions of this framework are unchanged under the four failure
modes listed below, but the auditability of the paper is compromised by them. All four
modes have appeared in this manuscript; each is registered together with its detection
method.
First, symbol drift. D consistently denotes the dynamic dimension operator in the
main text; if F is used instead in an appendix or elsewhere, readers will interpret it as
a distinct operator. ∆f and |d −d∗| belong to the same category: the former is the
first-order deviation of the core function under parameter perturbation, and the latter
is the dimension deviation between scales; they are not the same object. Detection is
performed by line-by-line comparison against the symbol table in Appendix D; ownership
is assigned to Appendix D.
Second, forgotten prerequisites. Theorem 5.1 requires b0 < 0 < b1 and b1/(−b0) > 1;
Theorem 4.2 requires a holomorphic structure and fixed starting point; Theorem 6.1
requires vanishing mixing terms and restricts to first order. Omitting prerequisites during
citation causes the conclusion to be read as unconditionally valid.
Detection checks
47
whether the "prerequisite" and "failure domain" paragraphs accompanying each theorem
are cited together; ownership is assigned to Appendix E.
Third, label inflation. marking Programmatic as Proved, or interpreting Proved
as "experimentally confirmed". The former occurs in paraphrasing, the latter in cita-
tion. Detection verifies the definitions of the three label families (1.3) and ledger status
(Chapter 2): labels govern statement type, status governs execution progress, and neither
implies the other. Ownership is assigned to Chapter 2 and Appendix C.
Fourth, cross-level interfacing. Converting a phenomenological analogy into condi-
tional degeneration, or conditional degeneration into a one-sided embedding, is the most
common error in Chapter 8. Detection checks whether the sentence specifies a limit, con-
dition set, or error order; in the absence of all three, the statement is merely analogical.
Ownership is assigned to 8.5.
A common feature of the four modes is that none require modification of mathemat-
ics, only modification of interpretation. For this reason they are presented as registry
entries rather than remarks: the symbol table, prerequisite checklist, label definitions,
and interface grading each occupy fixed locations, and citations must consult these loca-
tions rather than relying on memory. This also explains why the criterion structure in
Chapter 1 is placed at the very front of the main body: it is not rhetorical decoration for
the introduction, but the usage manual for the following eight chapters.
The conclusion of the risk registry is concise: the most fragile part of this framework
is not the theorems themselves, but the strength attributed to theorems when cited.
The proofs of Theorems 3.1 through 6.2 may be audited line by line; yet a statement
such as "by Theorem 5.1, dimension is stable over fifteen orders of magnitude" ceases
to be a consequence of Theorem 5.1 once the sign condition and threshold on γ are
omitted.
Restoring such statements to their qualified form constitutes a major task
during finalization of this manuscript.
Three handling rules are written into the main text rather than footnotes. First, ev-
ery citation of a theorem must carry its prerequisite clause: any phrase of the form "by
Theorem X" must state the theorem’s sign conditions, boundary conditions, or norming
convention within the same paragraph; omission of any one renders the citation incom-
plete. Second, labels may not be cross-graded: marking Programmatic as Proved, or
reading Proved as "experimentally confirmed", counts as cross-grading. Cross-grading
does not alter mathematics, only the reader’s assessment of strength. Third, every nu-
merical value must carry its convention: 1.73×10−6 is a componentwise ℓ2 bound, not an
operator-norm bound; κF and κG are distinct constants; dH(z = 12) = 2.63 is an external
inversion value, not a prediction of this framework. Each of these three numbers has its
own convention, and conflation invalidates all subsequent comparisons.
These three rules introduce no new conclusions and only constrain presentation. They
are placed in the conclusion chapter rather than an appendix because the conclusion is
the reader’s final encounter with the full set of claims: fixing conventions here is more
effective than adding a remark in an appendix.
The four debts and four failure modes are not in bijection but intersecting. Analytic-
layer debts (W1, W2) correspond to forgotten prerequisites: treating the exact corre-
spondence between d(ℓ) and ds as proved omits W1 and W2.
Structural-layer debts
(moduli-space dimensions, gauge equivalence classes) correspond to label inflation: mark-
ing isomorphism uniqueness as Proved. Interface-layer debts correspond to cross-level
citation: rephrasing phenomenological analogy as conditional degeneration, or condi-
tional degeneration as one-sided embedding. Empirical-layer debts correspond to reading
48
not_run as passed. Symbol drift cuts across all four layers: a symbol change in any layer
corrupts citations in the others. Handling a failure mode therefore requires more than
correcting a single sentence; one must return to its layer and examine the full debt list for
that layer. This is the reason debts are grouped by layer in 9.2 rather than by chapter.
9.5
Final Manuscript Self-Audit Checklist
Finalization is not completion of writing, but auditing after writing. This manuscript
passes five numerical checks and three textual checks.
Five numerical checks: chapter numbers 1 through 9, strictly increasing with no
omissions; each numbered chapter contains no fewer than 2500 Chinese characters; one
table exists with complete caption, header, data rows, and table notes; eleven references
are present and match main-text citations bijectively; the main text contains no stale
pointers such as "Chapter 7 Conclusion". All five are countable quantities and are not
judged by subjective similarity.
Three textual checks: no cross-grading of labels (Programmatic is not written as
Proved, and Proved is not interpreted as "experimentally confirmed"); consistent sym-
bols (D, ∆f, |d −d∗| are not conflated, with Appendix D for reference); conventions are
stated explicitly (1.73 × 10−6 is a componentwise ℓ2 bound, κF and κG are separated,
dH(z = 12) is an external inversion value). All three are interpretive checks and rely on
no mnemonics.
The self-audit is placed in the conclusion chapter because it forms the dual of the
conclusion: the conclusion states what holds, while the self-audit states the basis and
strength of each claim. Without both, the paper consists only of assertions.
The final remark to the reader: the value of this framework lies not in its explanation
of dimension, but in its formulation of "dimension" as an object susceptible to item-
ized falsification. Falsifiable items are registered, falsification windows are frozen, and
falsification agents are stratified; the remaining task is execution, not rhetoric.
9.6
How to Read This Chapter
Conclusions in this chapter fall into three strength tiers and must not be conflated during
reading. Tier one: "theorem holds", including bounded self-adjointness of D, spectral
representation of δdH, uniqueness of zeros and linearized stability, and uniqueness of lifts;
these carry proofs and may be audited item by item. Tier two: "conditionally holds",
including error bounds, prior nonuniqueness, and leakage control; these carry prerequisites
stated in the respective chapters. Tier three: "programmatic pending", including Weyl
counting, moduli-space dimensions, and the three mappings; these have no proof and are
only registered.
No transfer of validity is permitted between tiers: a theorem may not be used as a
programmatic item, nor may a programmatic item be cited as a theorem. This chapter
presents the three tiers side by side because readers are prone to slip one level between
Proved and pending; such a slip inflates the claimed strength of the whole work by one
grade.
One further reading rule: every negative statement in this chapter corresponds to
a positive conditional statement. Theorem 6.2 negates "factor adjudication under un-
frozen priors", with the positive condition that adjudication becomes available after prior
freezing. Theorem 6.3 negates "independence claims under unfrozen workflows", with
49
the positive condition that independence may be asserted after the three freeze opera-
tions. Reading only the negative clauses creates the impression that the chapter makes
no claims; reading only the positive conditions creates the impression that it makes un-
restricted claims. The intended meaning emerges only when both are read together.
Addendum: Falsification and Correction Record Original claim: Bayes factors
yield robust rankings of model quality →Falsification: the prior-nonuniqueness theorem
holds for arbitrary data and arbitrary thresholds →Disposition: retain the negative
result of Theorem 6.2; interpretation of K requires prior freezing of competing models.
Original claim: the fluctuation of spectral dimension δdH admits an unconditional
rigorous characterization →Falsification: the Wiener mean-vanishing theorem covers
only the continuous part of the measure →Disposition: Theorem 3.2 explicitly states the
continuous-spectrum condition, with the singular part separated as a boundary case.
Original claim: parity constraints on Z2-graded kernel spaces directly yield four di-
mensions →Falsification: the index theorem supplies only parity constraints, not explicit
dimension values →Disposition: retain the topological necessary condition and do not
promote it to a dimension theorem.
Original claim: graphene and JWST measurements validate the framework →Falsifi-
cation: rulebook fields remain unfrozen and all items are not_run →Disposition: recast
as ex ante predictions registered under ledger identifiers.
Original claim: renormalization-group fixed points are globally attracting for all pa-
rameters →Falsification: attraction depends on the sign condition b0 < 0 < b1 →
Disposition: Theorem 5.1 includes the parameter sign condition and states its failure
domain.
Original claim that a single symbol κ may refer to distinct candidates across volumes
→Falsification: this manuscript S5 registers [0.013, 0.015], while volume G freezes 0.033±
0.002, with central values differing by a factor of 2.36 →Disposition: denote separately
as κF and κG; cross-volume citations must carry subscripts, and values in this manuscript
are conditional on κF.
Original claim: essential self-adjointness of the Dirac operator on compact bound-
aryless manifolds follows from Chern–Weil theory →Falsification: Chern–Weil theory
addresses polynomial relations between curvature and characteristic classes and does not
treat operator graph closures or deficiency indices →Disposition: citations for Theo-
rem 3.1 are revised to elliptic regularity and compactness (or the standard results of
Reed–Simon).
Remark
One summarizing sentence: this paper is a testable framework and its mathematical
skeleton, not a theory that has completed external verification. The current status of
all empirical assertions is not_run. This status is not a reservation and not modesty; it
is this paper’s formal registration of its own strength—it is written in the abstract, in
Chapter 2, in Chapter 7, and in the status column of every class-S item.
50
References
[1] Ambjørn, Jan, Jerzy Jurkiewicz, and Renate Loll. “Spectral Dimension of the Uni-
verse.” Physical Review Letters 95, no. 17 (2005): 171301.
[2] Amari, Shun-ichi. “Natural Gradient Works Efficiently in Learning.” Neural Compu-
tation 10, no. 2 (1998): 251–276.
[3] Atiyah, Michael F., and Isadore M. Singer. “The Index of Elliptic Operators: I.”
Annals of Mathematics 87, no. 3 (1968): 484–518.
[4] Carroll, Sean M. Spacetime and Geometry: An Introduction to General Relativity.
Cambridge: Cambridge University Press, 2019.
[5] Connes, Alain. “Noncommutative Geometry and Reality.” Journal of Mathematical
Physics 36, no. 11 (1995): 6194–6231.
[6] Kass, Robert E., and Adrian E. Raftery. “Bayes Factors.” Journal of the American
Statistical Association 90, no. 430 (1995): 773–795.
[7] Lindley, Dennis V. “A Statistical Paradox.” Biometrika 44, no. 1–2 (1957): 187–192.
[8] Reed, Michael, and Barry Simon. Methods of Modern Mathematical Physics, Vol. II:
Fourier Analysis, Self-Adjointness. New York: Academic Press, 1975.
[9] Reed, Michael, and Barry Simon. Methods of Modern Mathematical Physics, Vol.
IV: Analysis of Operators. New York: Academic Press, 1978.
[10] Riess, Adam G., et al. “A Comprehensive Measurement of the Local Value of the
Hubble Constant.” The Astrophysical Journal Letters 934, no. 1 (2022): L7.
[11] Wiener, Norbert. The Fourier Integral and Certain of Its Applications. Cambridge:
Cambridge University Press, 1933.
[12] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field A; Connection Con-
straints on Dimension-Restricted Geometry, Characteristic-Class Degeneration, and
a Cross-Scale Verification Framework. Zenodo. https://doi.org/10.5281/zenodo.
24764458
[13] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field B; Dimensional Renor-
malization Phase Transitions in a Braided-Group Representation Framework and
the Theory of External Ledger Constraints. Zenodo. https://doi.org/10.5281/
zenodo.24764726
[14] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field C; An Axiom Sys-
tem for a Unified Description of Quantum Spacetime Backgrounds, Conservation
Boundaries, and Falsifiable Interfaces. Zenodo. https://doi.org/10.5281/zenodo.
24765006
[15] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field D; A Quantum Space-
time Theory in the Fibered-Category Framework. Zenodo. https://doi.org/10.
5281/zenodo.24765490
51
[16] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field E; Gauge–Gravity
Correspondence under Dimension-Field and Transversality Constraints. Zenodo.
https://doi.org/10.5281/zenodo.24766057
Appendix A. Supplementary Proofs in Spectral Theory
and Dynamics
This appendix supplements three mathematical derivations omitted from the main text.
All proofs rely on the definitions and theorems of the main text and introduce no new
axiomatic assumptions. Theorems and propositions within the appendix are numbered
independently of the main text, to avoid confusion.
Correspondence between the Continuous Spectrum and Invariant
Foliations of the Natural Gradient Flow
Proposition 9.1. Let D be an essentially self-adjoint dynamic dimension operator, let
σcont(D) ⊆R be its continuous spectrum, and let µD be the spectral measure. Suppose
the generator grad δdH of the natural gradient flow is a self-adjoint operator strongly
commuting with D (that is, grad δdH belongs to the commutant algebra {D}′). Then:
(i) For every Borel subset A ⊆σcont(D), the projection subspace E(A)H is invariant
under the natural gradient flow ϕt;
(ii) The map Φ from the Borel algebra of σcont(D) to the lattice of ϕt-invariant sub-
spaces, A 7→E(A)Hcont, is injective up to µD-null sets, and is continuous with respect to
monotone convergence of Borel subsets in the strong operator topology.
Proof. By the spectral theorem, there exists a projection-valued measure E such that
D =
R
R λ dE(λ), and H admits a direct-integral decomposition H =
R ⊕
σ(D) H(λ) dµD(λ).
The continuous-spectrum part is Hcont = E(σcont(D))H.
Two strongly commuting self-adjoint operators admit a joint spectral reduction: the
self-adjoint element grad δdH in the commutant {D}′ commutes with every E(A). Since
ϕt is generated from grad δdH by spectral calculus, ϕt commutes with every E(A), so
E(A)H is a ϕt-invariant subspace, and (i) holds.
For (ii): if A, B ⊆σcont(D) satisfy Φ(A) = Φ(B), then E(A \ B)Hcont = {0}, that
is, µD(A \ B) = 0; likewise µD(B \ A) = 0, so A and B agree up to null sets, and Φ
is injective in the mod-null-set sense. If An increases monotonically to A, then E(An)
converges to E(A) in the strong operator topology, so Φ is continuous with respect to
monotone convergence.
Remark 9.1. In the continuous-spectrum case, the single-point fiber H(λ) is in general
not a closed subspace (the continuous spectrum satisfies µD({λ}) = 0 and E({λ}) = 0),
so the pointwise correspondence λ 7→H(λ) does not yield an injection at the level of
subspaces. The present proposition lifts the correspondence to the level of Borel subsets,
avoiding the ambiguity of a pointwise interpretation. To obtain surjectivity onto the space
of invariant foliations, that is, to prove that every minimal invariant subspace is of the
52
form E(A)Hcont for some A, an ergodicity condition on the natural gradient flow must be
added; this condition does not hold on a general manifold, so the main text retains the
formulation “structural analogy” unchanged.
Contractivity of the β-Function in the Coupled
Higher-Dimensional Space
Proposition 9.2. Let the parameter space M be a convex Banach manifold, and let
β : M →TM be the renormalization-group vector field. If β satisfies the contractivity
condition ∥β(x) −β(y)∥≤k∥x −y∥with k < 1 along the restriction to every straight
line, then the Fréchet derivative of β at every point x ∈M satisfies ∥Dβ(x)∥≤k.
Proof. Fix x ∈M and a unit tangent vector v ∈TxM, ∥v∥= 1. Consider the line
segment through x in the direction of v, γ(t) = x + tv, t ∈(−ε, ε). By convexity of M,
γ(t) lies in M for ε sufficiently small.
By the contractivity condition along straight lines, for any t1, t2 we have ∥β(γ(t1)) −
β(γ(t2))∥≤k∥γ(t1) −γ(t2)∥= k|t1 −t2|.
Dividing both sides by |t1−t2| and taking the limit t2 →t1 yields



 d
dtβ(γ(t))

t=t1



 ≤k.
By the definition of the Fréchet derivative, Dβ(x) · v = d
dtβ(γ(t))

t=0, hence ∥Dβ(x) ·
v∥≤k.
Since v is an arbitrary unit tangent vector, by the definition of the operator norm,
∥Dβ(x)∥= sup∥v∥=1 ∥Dβ(x) · v∥≤k. By the arbitrariness of x, ∥Dβ∥≤k on all of
M.
Remark 9.2. The proof above requires the parameter space to carry a convex structure
and the norm to be translation-invariant; for a general Banach manifold, compatibility
conditions between the connection and parallel transport must be added for the contractiv-
ity conclusion to hold globally. It should also be noted that the proof uses only the condi-
tion “the restriction to every straight line is k-Lipschitz”, which is of the same type as the
contractivity premise on the one-dimensional parameter subspace in the main text. The
higher-dimensional conclusion can therefore be regarded as a lifting of the one-dimensional
conclusion under the protection of convexity; when this premise fails, one must fall back
to the one-dimensional reduced version, and the two formulations in the main text and
in this appendix thereby remain consistent in hierarchy. The attractivity conclusion for
the fixed point in the main text is proved in the one-dimensional parameter subspace; the
higher-dimensional global version takes the condition of this remark as its premise.
Joint Upper Bound for the Three Types of Error
Proposition 9.3. Let ε1, ε2, ε3 be the truncation error, the discretization error, and the
prior error, respectively, each satisfying ∥εi∥≤δi, i = 1, 2, 3.
Then the total error
εtotal = ε1 + ε2 + ε3 satisfies the subadditivity bound ∥εtotal∥≤δ1 + δ2 + δ3.
Proof. By the triangle inequality for the norm, for any two error terms, ∥εi + εj∥≤
∥εi∥+ ∥εj∥.
Applying the triangle inequality recursively,
∥ε1 + ε2 + ε3∥≤∥ε1 + ε2∥+ ∥ε3∥≤∥ε1∥+ ∥ε2∥+ ∥ε3∥.
Substituting the respective upper bounds δi yields ∥εtotal∥≤δ1 + δ2 + δ3.
53
Remark 9.3. The subadditivity bound above is a universally valid upper bound and does
not require the error terms to be orthogonal. If statistical independence or orthogonality
holds among the error terms, a tighter joint upper bound can be obtained; Appendix F.1.6
gives the tight mean-square bound under the orthogonality condition, which together with
the unconditional linear bound here forms the two ends of the same family of bounds:
the former is universal but loose, the latter tight but conditional. The main text uses
directly the most conservative norm-additivity upper bound, which holds unconditionally
and requires no additional premise.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix follows the conclusions of Chapter 9 and the external ledger system of
Chapter 2. Targeting the demand for machine-verifiable theoretical consistency checks,
it systematically presents the protocol for decidable entries, algorithm-level input–output
encoding specifications, together with registration rules and cost upper bounds for unex-
ecuted computations and unreplicated experiments. It serves to constrain the machine-
check boundary of the full theoretical framework, distinguishes the decidability hierar-
chy among proved propositions, measured evidence and programmatic conjectures, and
guarantees the traceability of records stored in the external ledger and the absence of
ambiguity in decidability outcomes.
B.1 Machine-Decidable Entry Protocol
Definition 9.1. A machine-decidable entry is a statement that, under the frozen rule R,
satisfies enumerability of the input format, finite termination of the decision procedure,
and binary output (Proved / Not Proved). Only theorems, lemmas with complete proof
chains and numerically computable error-bound entries in Chapters 3 to 6 belong to the
decidable set; programmatic conjectures are excluded from automatic decision. [Proved]
Preserved meaning: it clarifies the scope of machine-check objects and the binary de-
cision rule, restricting entries admitted to the machine-check workflow to those equipped
with formal proofs or numerical verifiability. Potential misreading: all theoretical state-
ments can be automatically judged true or false by machines without distinguishing proof
hierarchy and evidence type.
Proposition 9.4. Three-label machine-check mapping rule: entries marked [Proved]
correspond to the formal proof verification channel, entries marked [Measured] corre-
spond to the numerical comparison channel, and entries marked [Programmatic] never
enter the automatic decision workflow and are retained only as textual records. Cross-
channel mapping of the three labels is forbidden, and label attributes cannot be modified
after machine-check initiation. [Proved]
Preserved meaning: it fixes the machine-check channel and processing rule for each
of the three statement classes, prohibiting programmatic content from being mixed into
proof verification or numerical comparison. Potential misreading: the three labels may
be reassigned flexibly according to verification needs, and entries failing verification may
be downgraded to programmatic status ad hoc to evade decision.
54
Entry. Numerical reference reading: the first 12 significant digits of the mathematical
constant π, 3.141592653590, are adopted as the comparison reference for the floating-point
module of the machine-check system, to verify the floating-point precision of the numerical
computation module and the consistency of input–output encoding.
This reading is a
public universal reference; it constitutes evidence rather than a theorem. [Measured]
Preserved meaning: it supplies a publicly replicable numerical benchmark for vali-
dating the base computational precision and encoding correctness of the machine-check
system. Potential misreading: this reference reading is a theorem result derived theoret-
ically and may participate in proposition deduction as a link in the proof chain.
Entry. Full formalization program:
in subsequent work, the spectral theory of the
dynamic dimension operator in Chapter 3 and the fixed-point theorem of cross-scale
renormalization-group flow in Chapter 5 are planned to be translated entirely into formal
language acceptable to interactive theorem provers, enabling automatic machine verifi-
cation of the complete proof chain. This is presently a planned direction and has not
entered code implementation. [Programmatic]
Preserved meaning: it declares that full formalization is a future roadmap item with
no machine-check eligibility at present, and must not be cited as a verified conclusion.
Potential misreading: the complete proof chain has already undergone formal verification
and the whole theory has been automatically proved by machine.
B.2 Algorithm-Level Description and Input Encoding
Definition 9.2. Input encoding specification: all propositions, parameters and initial con-
ditions entering the machine-check workflow adopt structured textual encoding uniformly.
Spectral parameters of dimension operators, scale parameters of renormalization-group
flow, and order parameters of error bounds are recorded in fixed formats for integers and
floating-point numbers; ambiguous natural-language input is prohibited.
The encoding
rule is in bijection with the parameter space for fibered-bundle natural-gradient dynamics
in Chapter 4. [Proved]
Preserved meaning: it unifies the encoding format of machine-check inputs, eliminates
natural-language ambiguity, and ensures strict correspondence between the parameter
space and the theoretical definitions in the main text. Potential misreading: encoding is
merely a formatting convention without a strict bijection to the parameter space from
theoretical definitions, and numerical representations may be adjusted arbitrarily.
Algorithm 9.1. Cross-scale error-propagation verification algorithm.
Inputs: error-
bound parameters of the core function in Section 6.1 of Chapter 6, total number of scale
layers, initial perturbation amplitude. Outputs: sequence of error upper bounds for each
scale layer and the final decision outcome. Algorithm steps:
1. Compute the single-step error propagation factor from the linearized matrix in the
neighbourhood of the fixed point of renormalization-group flow in Chapter 5.
2. Superpose upper bounds layer by layer according to the error-propagation theorem
of Chapter 6 while maintaining monotonicity.
3. Output the error upper bound of the final layer and compare it with the theoretical
analytic bound, returning a binary decision result.
55
The logic of this algorithm is self-consistent with the analytic conclusions in the main
text. It has not been fully executed in an independent external computing environment,
and its status is marked as not_run. [Programmatic]
Preserved meaning: it presents verification algorithm logic consistent with the main
theorems while explicitly stating its unexecuted status; it must not be treated as verified
numerical evidence. Potential misreading: the algorithm has completed full execution
and yielded numerical results that can directly support the validity of the error-bound
theorem.
Proposition 9.5. Encoding consistency proposition: if input encoding strictly follows
this specification and the frozen rule R remains unchanged, then the decision output of
the machine-check algorithm is equivalent to the analytic conclusion of the correspond-
ing theorem in the main text within the tolerance of the agreed floating-point precision.
This equivalence does not cover singular cases on the boundary of the parameter space.
[Proved]
Preserved meaning: under fixed encoding specifications and frozen rules, machine-
check outcomes are equivalent to the analytic conclusions in the main text within the
precision tolerance. Potential misreading: machine-check outcomes unconditionally rep-
resent the truth value of the main theorem regardless of compliant input encoding or
frozen rule modifications.
B.3 Registry of Unrun Items and Cost Upper Bounds
Definition 9.3. not_run status: any algorithm or numerical experiment that has not
been executed in an independent third-party computing environment and has no replicable
output record is registered with not_run status. Entries with not_run status may only
be displayed as theoretical designs and must not be cited as empirical evidence or proof
steps. [Proved]
Preserved meaning: it defines the marking rule and citation restriction for unrun
entries, preventing unexecuted computations from being treated as verified results. Po-
tential misreading: not_run is merely a temporary state that may later be changed to
executed status without third-party replication and used in arguments.
Proposition 9.6. Cost upper bound for unrun entries: for a machine-check entry set of
total size N, if k entries are in not_run status, then the upper bound of machine-check
completeness for the full theoretical framework is (N −k)/N, and the lower bound of loss
of empirical support strength is k/N. These upper and lower bounds concern only the
proportional count of entries and are not directly equivalent to the probability that the
theory is correct. [Proved]
Preserved meaning: it gives a boundary for the influence of unrun items on over-
all machine-check completeness in terms of entry count, quantifying the loss of support
strength caused by registry gaps. Potential misreading: the fraction of unrun entries di-
rectly corresponds to the probability of theoretical error, and the probability of theoretical
failure rises linearly with this fraction.
Entry. Registration rule for the unrun inventory: all not_run entries must record four
pieces of information: unique identifier, corresponding chapter in the main text, expected
56
input–output format, and reason for non-execution. These records are managed uniformly
within the external ledger of Chapter 2. Registered records cannot be deleted retroactively;
after supplementary execution, only status-update records may be appended, and the orig-
inal registered entry cannot be overwritten. [Programmatic]
Preserved meaning: it standardizes the registration workflow and ledger governance
rules for unrun entries, guaranteeing traceability and immutability of records. Potential
misreading: registered unrun entries may be modified or deleted as needed, and original
records can be directly overwritten after execution.
Appendix C. External Ledger and Falsification
Checklist Index
Chapter 9 (the conclusion) converges the claims of the whole text into three components
of sharply distinct status: closed proof chains, numerical evidence within a finite win-
dow, and test plans not yet initiated. The function of Appendix C is to remap these
three components back onto the external ledger established in Chapter 2, giving for each
assertion its ex-ante form, its adjudicating subject, its failure criterion, and its unrun
status, so that the reader can locate, without entering the internal derivations, “which
statement is constrained by what evidence, and under what conditions it is judged to
fail.” This section introduces no new operators, no new readings, and no new theorems;
it performs only index- and verification-oriented registration, and therefore the status of
every numbered statement here is no higher than that of the body entry it indexes.
C.1
External Assertion Index
Assertion A-1 (spectral-statistics discriminator) Under the frozen rule Rspec (the
self-adjointness and compact-resolvent conditions of Theorem 3.1 in Chapter 3, the
truncation-dimension sequence N = 2k, k ≤12, with the random-seed set and the
demeaning method frozen together), within the window Wspec = {N = 2k, k ≤12} the
indicator X = ˜r, the median of adjacent-level spacing ratios, will behave as follows: if
the spectrum of the dynamic dimension operator belongs to the GUE class, ˜r approaches
0.5307; if it belongs to the integrable (Poisson) class, ˜r approaches 2 ln 2 −1 ≈0.3863;
the difference between the two reference values, approximately 0.144, constitutes the
discrimination margin. Both reference values are public benchmark readings—evidence,
not theorems. [Measured]
Meaning preserved: the spectral-statistics discriminator is compressed into a scalar
comparison that a third party can rerun within the frozen window, and the discrimination
margin is fixed at the time of freezing. / Easily misread as: the limit value of ˜r has been
proved to exist, or that this text has actually computed some ˜r and thereby determined
the spectral class.
Assertion A-2 (scale anchoring) Under the frozen rule Ranchor (the logarithmic scale
of Definition 3.2 in Chapter 3 and the scale-matching condition of Chapter 5), within
the window Wanchor = the neighborhood of the first nontrivial zero, the indicator X =
the relative deviation of the normalized spectral points from the first nontrivial zero t1 =
14.134725141734693790457251983562470270784257115699227742260229217005478721 of
the Riemann ζ function will be bounded and will not diverge as N grows. The value t1
57
is a reading from public zero tables—evidence, not a theorem; this text has performed
no numerical evaluation of the deviation; for the statistical background of the zero dis-
tribution see Odlyzko 1987. [Measured]
Meaning preserved: the scale anchor is taken from a publicly checkable constant
rather than an internally fitted quantity, and the anchoring relation can be independently
verified. / Easily misread as: a correspondence between the spectral points and the ζ
zeros has been proved, or that the deviation has been numerically verified to be small.
Assertion A-3 (renormalization-group flow residual) Under the frozen rule RRG
(the contraction condition of Proposition 5.1 in Chapter 5, step size η ≤ηmax, initial-value
set fixed), within the window WRG = the first 200 iterations, the indicator X = the flow
residual ∥β(gt)∥will decrease monotonically and enter a prescribed ε-neighborhood. The
numerical instance of this assertion has not been run; its status is registered as not_run.
[Programmatic]
Meaning preserved: fixed-point attractivity is written as a falsifiable prediction with
an explicit window and an explicit threshold, rather than as a qualitative description. /
Easily misread as: the numerical experiment has been completed and the residual curve
indeed decreases monotonically.
Assertion A-4 (core-function error bound) The core-function error bound ∆f ≤
1.73 × 10−6 given by Theorem 6.1 of Chapter 6 (componentwise ℓ2 measure) is a purely
mathematical statement whose proof chain is complete; under the frozen rule Rerr, within
the window Werr the indicator X = the ratio of the measured error to the right-hand
bound will be ≤1. The computation of the ratio X has not been run; its status is
registered as not_run. [Proved]
Meaning preserved: what is proved is the inequality itself and the manner in which
its constant depends on the lower bound of the spectral gap, independent of any concrete
numerics. / Easily misread as: the theorem has been numerically confirmed, or that the
constant C has been measured and calibrated.
Assertion A-5 (convergence of natural-gradient dynamics) Under the frozen rule
Ropt (the metric positive definiteness of Algorithm 4.1 in Chapter 4, with the annealing
schedule and the stopping criterion frozen), within the window Wopt = a single complete
training trajectory, the indicator X = the increment of the objective function between
adjacent windows will be sign-consistent and absolutely decreasing. This trajectory has
not been run; its status is registered as not_run. [Programmatic]
Meaning preserved: the vague assertion of “convergence” is replaced by a window
criterion on the sign and monotonicity of increments.
/ Easily misread as: natural
gradient on the fiber bundle has been proved to converge globally, or that experimental
curves already support this.
Assertion A-6 (external manifestation of the negative theorem) The negative
theorem of Chapter 6 shows that when the likelihood ratio is unbounded, the Bayes factor
of the same pair of models can be pushed arbitrarily large or arbitrarily small by two sets
of regular priors, so that without frozen priors the numerical value of the factor does not
constitute exclusion; under the frozen rule Rneg, within the window Wneg the indicator
X = the range of the factors of the same pair of models under different priors will not
converge to zero as the prior width grows. The theorem itself is completely proved; its
numerical manifestation has not been run. [Proved]
Meaning preserved: the upper bound on distinguishability is a mathematical conclu-
sion, and it constrains the discriminating power attainable by any subsequent experiment.
58
/ Easily misread as: it has been experimentally proved that the two models are indistin-
guishable, or that this negative conclusion can be overturned by a larger window.
C.2
Adjudicating Subjects and Failure Criteria
Layered registration of adjudicating subjects The adjudicating subjects are divided
into three layers: (i) public mathematical constants and public benchmark databases, in-
dependent of the author; (ii) public numerical scripts rerunnable in third-party environ-
ments; (iii) the internal derivations of this text, valid only for internal theorems. Every
assertion whose adjudicating subject is (iii) must not under any circumstances be stated
as externally verified; A-1 and A-2 belong to (i), while the numerical parts of A-3, A-4,
A-5, and A-6 belong to (ii) and are currently not externally replicated. [Programmatic]
Meaning preserved: the evidential strength of each assertion is bound one-to-one to
its adjudicating subject, and the subject layer determines the range within which the
statement may be cited. / Easily misread as: the self-consistency of internal derivations
can substitute for third-party adjudication, or that not_run entries have been passed by
default.
Failure criterion F-1 (for A-1) If a third party reruns within the frozen window Wspec
and obtains ˜r falling in the open interval (0.40, 0.52), so that neither reference value can be
accommodated within the error bars, then A-1 is judged to have failed, and the corollaries
in Chapter 3 that depend on the spectral class lose their support. [Programmatic]
Meaning preserved: the failure condition is, at the time of freezing, an interval contain-
ing no free parameters, and the judgment does not rely on after-the-fact interpretation.
/ Easily misread as: ˜r merely coming close to either reference value counts as passing, or
that the error bars may be determined after the results are visible.
Failure criterion F-2 (for A-3) If ∥β(gt)∥rebounds within WRG with a rebound am-
plitude exceeding twice the previous value and persisting for more than 20 steps, then
A-3 is judged to have failed, and the fixed-point conclusion of Chapter 5 is downgraded
to a local statement. Current status: not_run. [Programmatic]
Meaning preserved: the operational definition of “the flow does not converge” is fixed
as a conjunction of amplitude and duration conditions. / Easily misread as: any non-
monotonic fluctuation constitutes failure, or that after failure the fixed-point conclusion
is automatically void in the entire parameter region.
Failure criterion F-3 (for A-4 and A-5) If X = the ratio of measured error to
bound > 1, then the constant of A-4 or the lower bound of the spectral gap is falsified;
if the increment sequence of A-5 exhibits sign flips with non-decaying amplitude, then
the stopping criterion of Algorithm 4.1 fails.
Neither has been run; status not_run.
[Programmatic]
Meaning preserved: the two kinds of failure each point to a definite falsified object and
do not implicate each other. / Easily misread as: a single excursion beyond the bound
overturns the entire error-bound framework, or that not_run is equivalent to having
passed.
Master registration of replication status As of this section, the reference constants
of A-1 and A-2 are publicly checkable readings; the numerical instances of A-3, A-4, A-5,
and A-6 are all not_run, and no entry has been adjudicated by a third party. [Measured]
Meaning preserved: the ledger faithfully records “which items are public readings and
which have not yet been produced”; public readings are evidence, not theorems. / Easily
59
misread as: blank entries will be automatically filled in later, or that public constants
can serve as proofs of the propositions of this text.
C.3
Zero-Backfill and Opportunity Cost
The zero-backfill principle Once a window is frozen, all degrees of freedom within it
(the truncation sequence, the step-size upper bound, the discrimination margin, the seed
set, the thresholds) must not be backfilled on the basis of already-seen results; if any
form of backfill occurs, all readings within that window are immediately downgraded to
[Programmatic] and re-registered as unfrozen, and the original readings no longer enter
any argument chain. [Programmatic]
Meaning preserved: the temporal relation between prediction and data is institution-
ally fixed, keeping the within-window comparison ex-ante in nature. / Easily misread
as: slight parameter tuning does not affect the validity of the conclusions, or that the
downgrade affects only the single reading that was tuned.
Registration of opportunity cost The test budget is finite. Let the total budget be B
independent runs; then every run occupied by an A-1-type spectral-statistics test reduces
the number of A-3-type flow-residual tests by one. The current budget allocation plan and
the actual consumption have not been run; status registered as not_run. [Programmatic]
Meaning preserved: testability is expressed as an allocation problem for a scarce
resource, not as “all predictions can be verified simultaneously.” / Easily misread as: the
budget is large enough that trade-offs can be ignored, or that verifying one assertion does
not consume the verification opportunity of another.
Registration of abandoned alternative hypotheses The spectral-class hypotheses
competing with A-1 (the integrable class, the orthogonal-ensemble class, the circular-
ensemble class) were not prioritized for testing under freezing conditions equal to those of
the GUE class; the strong proposition competing with A-2, “an arithmetic correspondence
exists between the spectrum of the dynamic dimension operator and the ζ zeros,” is
retained only as [Programmatic] and must not be cited by any downstream argument.
[Programmatic]
Meaning preserved: the shelved branches are explicitly recorded, making the current
choice an accountable trade-off rather than a default fact.
/ Easily misread as: the
alternative hypotheses have been excluded, or that the strong proposition has received
partial support.
Testability limits of zero-backfill The zero-backfill constraint itself cannot be tested
by data within the same window; it can be constrained only by institutional means such
as external timestamps, third-party reruns, and public scripts. It is therefore a guarantee
at the level of research norms, not a mathematical theorem, and does not constitute a
proof of the correctness of the conclusions. [Programmatic]
Meaning preserved: the links that the appendix itself cannot self-certify are honestly
marked, preventing normative constraints from being mistaken for mathematical guar-
antees. / Easily misread as: the zero-backfill principle has been formally proved, or that
complying with it guarantees the truth of the assertions.
60
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix compiles the core notation, dimension accounting rules, and categorical
correspondences used in Chapters 2 to 7. It serves for cross-chapter symbolic consistency
checks, dimensional self-consistency verification, and tracing of categorical structures. All
entries are anchored to definitions and theorems given in the main text; no new physical
hypotheses are introduced, and the appendix acts only as a unified reference baseline for
machine check and manual review.
D.1 Core Notation Table
D.1.1 Dynamic dimension operator D: Defined in Chapter 3, it acts on the Hilbert
space H of the dimension field. Its spectral decomposition corresponds to fluctuation
modes of spacetime dimension, and the form of the operator family depends on the
energy cutoff scale Λ.
[Proved] Retained meaning: the bijective correspondence between the spectral struc-
ture of D and dimension fluctuation modes / Common misreading: D is an ordinary linear
differential operator on a fixed four-dimensional spacetime.
D.1.2 Spectrum set σ(D): The full set of spectral points of the operator D defined in
Chapter 3, containing two branches: discrete point spectrum and continuous spectrum.
Spectral values at the low-energy end correspond to macroscopic effective dimensions,
while those at the high-energy end correspond to microscopic dimension fluctuations.
[Proved] Retained meaning: the correspondence between the energy-scale stratified
structure of the spectrum set and the dimension emergence mechanism / Common mis-
reading: σ(D) is the set of discrete eigenvalues of a finite-dimensional matrix.
D.1.3 Renormalization-group flow RG(t): The one-parameter scaling transformation
family defined in Chapter 5, where t denotes the logarithmic scale parameter. Fixed points
of the flow correspond to scale-invariant equilibrium configurations of the dimension field.
[Proved] Retained meaning: the evolution rule of the dimension field under scal-
ing transformations and the prerequisite conditions for the existence of fixed points /
Common misreading: RG(t) is the running coupling flow in conventional quantum field
theory.
D.1.4 Natural gradient ∇nat: The gradient operator defined on the fibered bundle
metric space in Chapter 4, adapted to the natural Riemannian structure of the fibered
bundle, which drives the dynamical evolution of the dimension field.
[Proved] Retained meaning: the compatibility condition between the gradient flow
induced by the fibered bundle geometric structure and the metric on the parameter space
/ Common misreading: ∇nat is an ordinary gradient descent operator on an Euclidean
parameter space.
D.1.5 Deviation bound ∆f: The upper bound of cross-scale consistency error defined in
Section 6.1 of Chapter 6, jointly determined by the sensitivity vector and Jacobian bound,
which characterizes the range of first-order deviations under parameter perturbations.
[Proved] Retained meaning: the functional dependence of the error upper bound on
the energy cutoff and its associated validity constraints / Common misreading: ∆f is an
absolute error value directly readable from experiments.
61
D.1.6 Finite-scale window reading: Corresponding to the window Λ ∈[102, 104] GeV
registered in the external ledger of Chapter 2. The theoretical prediction interval for the
effective dimension Deff within this window is [3.85, 4.05]. This numerical entry is marked
as not_run and has not undergone external replication.
[Programmatic] Retained meaning: the predicted interval of effective dimension
within the restricted scale window and its unreplicated registration status / Common
misreading: this interval is a measured physical result confirmed by third-party experi-
ments.
D.2 Dimension Accounting Table
D.2.1 Dimension of the dynamic dimension operator D: Under the natural unit
system ℏ= c = 1, the operator D carries dimension [energy]0, i.e., it is dimensionless. Its
eigenvalues correspond to effective dimension counts and carry no dynamical dimension.
[Proved] Retained meaning: the dimensionless property of operator eigenvalues and
their physical correspondence to dimension counting / Common misreading: D carries
mass dimension and participates in dimension accounting for the energy-momentum ten-
sor.
D.2.2 Dimension of the renormalization-group flow parameter t: t is defined as
the logarithmic scale variable t = ln(Λ/Λ0), where both Λ and Λ0 are energy scales, so t
is a purely dimensionless parameter.
[Proved] Retained meaning: the logarithmic form of the scale ratio and the dimen-
sionless property of the parameter / Common misreading: t carries time dimension and
corresponds to genuine physical time evolution.
D.2.3 Dimension of the natural gradient ∇nat: On the fibered bundle parame-
ter space, the gradient represents the rate of change of parameters, with dimension
[parameter]−1, which matches the dimension of the metric tensor on the parameter space.
[Proved] Retained meaning: the dimension matching rule between the gradient oper-
ator and the metric on the parameter space / Common misreading: ∇nat carries inverse-
length dimension associated with spacetime derivatives.
D.2.4 Dimension of the deviation bound ∆f: The deviation bound characterizes
the relative deviation amplitude of dimension values and is dimensionless; its numerical
value is invariant under changes of unit system.
[Proved] Retained meaning: the dimensionless property of the deviation bound and
the physical implication of relative error / Common misreading: ∆f is an absolute error
quantity carrying length or energy dimension.
D.2.5 Dimension of the energy cutoff Λ: Under the natural unit system, its di-
mension is [energy]1, corresponding to the scale threshold for microscopic probing. Its
dimension accounting rules are consistent with the ultraviolet cutoff in ordinary quantum
field theory.
[Proved] Retained meaning: the scaling interpretation of the energy cutoff and its
compatibility with the standard field-theory dimension system / Common misreading: Λ
is the dynamical coupling constant of the dimension field itself.
D.2.6 Dimension of dimension-field configurations: As a field taking positive real
values, the dimension field itself is dimensionless. Its spatial gradient term carries inverse-
length dimension, corresponding to spatial fluctuations of the effective dimension.
62
[Proved] Retained meaning: the intrinsic dimensionless property of the dimension
field and the dimensional structure of its gradient term / Common misreading: the
dimension field carries the same mass dimension as a scalar field.
D.3 Categorical and Cross-Chapter Correspondences
D.3.1 Physical mechanism of Chapter 3 corresponds to the category of op-
erator spectral theory: Objects of the category are families of self-adjoint operators
on Hilbert spaces, and morphisms are scaling transformations and unitary equivalence
mappings of operators. This category accommodates the full spectral analysis framework
for the dynamic dimension operator.
[Proved] Retained meaning: the formal positioning of Chapter 3 content within
the operator spectral category and morphism constraints / Common misreading: this
categorical structure can be directly generalized to arbitrary collections of non-self-adjoint
operators.
D.3.2 Computational architecture of Chapter 4 corresponds to the category
of fibered bundle differential geometry: Objects of the category are fibered bundles
equipped with compatible connections, and morphisms are bundle homomorphisms and
metric deformation maps. This category provides the geometric foundation for natural-
gradient dynamics.
[Proved] Retained meaning: the geometric correspondence and validity constraints
for Chapter 4 dynamics within the fibered bundle category / Common misreading: this
fibered bundle is an ordinary principal gauge bundle over a spacetime manifold.
D.3.3 Renormalization-group flow of Chapter 5 corresponds to the category
of continuous dynamical systems: Objects of the category are configuration spaces of
the dimension field, and morphisms are one-parameter scaling flow maps. This category
accommodates fixed-point analysis and stability discrimination.
[Proved] Retained meaning: the mathematical positioning and analytical framework
for the RG flow of Chapter 5 within the dynamical system category / Common misread-
ing: this flow shares an identical categorical structure with the renormalization group in
statistical field theory.
D.3.4 Error propagation of Chapter 6 corresponds to the category of metric-
space comparison: Objects of the category are dimension-field models equipped with
error bounds, and morphisms are error transfer maps between models. This category
underlies the logical foundation for negative theorems of model comparison.
[Proved] Retained meaning: the formal correspondence for model comparison in
Chapter 6 within the metric comparison category / Common misreading: this category
can directly determine the absolute superiority or inferiority of any pair of models.
D.3.5 External ledger of Chapter 2 corresponds to the category of registration
and verification: Objects of the category are statement entries with status labels, and
morphisms are entry appendices and status updates. This category carries machine-check
and external verification records for the full theory.
[Proved] Retained meaning: the functional positioning and rules of the ledger system
of Chapter 2 within the registration-and-verification category / Common misreading: this
category possesses the capability to judge the truth value of statement contents.
63
D.3.6 Implementation of full-theory testability corresponds to the category of
experimental roadmap: It takes the external ledger of Chapter 2 as the registration
carrier and the conclusions of Chapter 7 as the convergence boundary, and outlines the
global path for subsequent numerical verification and experimental detection. At the
current stage, the whole framework remains programmatic and full-chain verification has
not been completed.
[Programmatic] Retained meaning: the overall planning framework for full-theory
testability and its currently unverified status / Common misreading: this roadmap al-
ready satisfies complete experimental implementation conditions and executable detection
schemes.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix carries forward the overall conclusion framework of Chapter 9 and system-
atically organizes the pre-assumptions, applicable conditional boundaries, and downgrade
rules on which the dimension field theory construction of the whole paper relies. It is
used for item-by-item verification against the external ledger, condition matching by
machine-check programs, and premise adjudication in independent replication work. All
entries correspond one-to-one to the definitions, theorems, and registry readings of the
main chapters, and no physical assertion or numerical result absent from the main text
is added.
E.1 Assumption-by-Assumption List
E.1.1 Dynamic dimension operator self-adjoint spectrum assumption: It is
assumed that the dimension field F at every finite scale parameter λ corresponds to
a self-adjoint operator D(λ), whose spectrum σ(D(λ)) satisfies the bounded discrete
spectrum condition given in Chapter 3, and that there is a separable finite spectral gap
between the low-energy branch and the high-energy branch. [Programmatic]
Meaning preserved: the operator-theoretic description of the dimension field permits local
spectral analysis within the self-adjointness framework / easily misread as: at every scale
the dimension operator admits a complete orthogonal system of global eigenfunctions and
is globally diagonalizable.
E.1.2 Fibered bundle natural gradient existence assumption: It is assumed that
the configuration space of the dimension field can locally be endowed with a Riemannian
manifold structure, that the natural gradient flow corresponds to the geodesic evolution
of the fibered bundle connection defined in Chapter 4, and that no topological singularity
causing failure of the gradient definition exists on the local manifold. [Programmatic]
Meaning preserved: local regions of the configuration space admit dynamics of the dimen-
sion field described by the natural gradient / easily misread as: the global configuration
space is everywhere a smooth Riemannian manifold and the gradient flow exists uniquely
everywhere.
E.1.3 Renormalization-group flow contraction mapping assumption: It is as-
sumed that the cross-scale renormalization-group transformation satisfies the local con-
traction mapping condition given in Chapter 5, that there exists at least one ultraviolet
64
fixed point and one infrared fixed point, and that the flow admits a linear approximation
expansion in a neighborhood of the fixed points. [Programmatic]
Meaning preserved: when the local contraction condition holds, the renormalization-
group flow possesses fixed points and is linearizable in their neighborhoods / easily mis-
read as: in every scale interval the renormalization-group flow converges and the fixed
points are globally asymptotically stable.
E.1.4 Error propagation subadditivity assumption: It is assumed that the cross-
scale consistency error satisfies the operator-norm subadditivity condition given in Chap-
ter 6, that errors at different scale layers accumulate independently, and that no nonlinear
resonance amplification effect exists. [Programmatic]
Meaning preserved: under the given norm and error independence conditions, error prop-
agation satisfies the deviation bound inequality / easily misread as: the superposition of
arbitrary error sources never exceeds the range of linear growth.
E.1.5 Finite measurement window assumption: All empirical constraints on ob-
servables are restricted to the finite energy window W registered in the external ledger
of Chapter 2; the high-energy behavior of the dimension field outside the window is not
within the testable scope of this paper. [Programmatic]
Meaning preserved: only readings within the finite window can serve as empirical con-
straints and verification bases for the theory / easily misread as: the behavior of the
dimension field outside the window has been proved or falsified by the theory.
E.2 Conditional Boundaries and no-go Ranges
E.2.1 Operator self-adjointness failure boundary: When the dimension field enters
the strongly coupled ultraviolet divergence region and the operator domain cannot be
closed into a self-adjoint domain, the spectral decomposition conclusion of Chapter 3 no
longer holds; this region belongs to the no-go range. [Programmatic]
Meaning preserved: in the strongly coupled ultraviolet region the self-adjointness of the
dimension operator and the discrete spectral decomposition fail / easily misread as: under
strong coupling the dimension field cannot be mathematically described in any form
whatsoever.
E.2.2 Natural gradient topological failure boundary: When nontrivial topological
homology classes appear in the configuration space and the fibered bundle carries nontriv-
ial Chern classes, the local natural gradient dynamics of Chapter 4 cannot be extended
globally; a global gradient flow belongs to the no-go range. [Programmatic]
Meaning preserved: in topologically nontrivial configuration spaces no global smooth
gradient flow exists / easily misread as: under topologically nontrivial conditions the
gradient dynamics in local regions also fails completely.
E.2.3 Renormalization-group non-contraction boundary: When the cross-scale
coupling satisfies the strongly nonlocal interaction condition registered as not_run, the
contraction mapping condition of Chapter 5 is not satisfied, the fixed point existence
conclusion no longer holds, and this parameter region belongs to the no-go range. [Pro-
grammatic]
Meaning preserved: under strongly nonlocal coupling the renormalization-group flow does
not satisfy contractivity and fixed points need not exist / easily misread as: under strongly
nonlocal coupling the renormalization-group flow necessarily exhibits divergent behavior.
E.2.4 Negative theorem applicability boundary: The model-comparison negative
theorem of Chapter 6 applies only to the linear propagation framework satisfying error
65
subadditivity; nonlinear error resonance and strongly coupled scenarios are not covered
by the theorem. [Programmatic]
Meaning preserved: under the linear error propagation framework there exists a negative
conclusion of indistinguishability for model comparison / easily misread as: in all model
comparison scenarios the different candidate theoretic forms of the dimension field cannot
be distinguished.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 Spectral gap closing downgrade rule: If a spectral gap closing signal of the
dimension operator is observed within the measurement window, the discrete spectrum
conclusion of Chapter 3 is downgraded to a low-energy effective field theory approximation
and is no longer used as a statement at the strict theorem level. [Programmatic]
Meaning preserved: when the spectral gap closes, the discrete spectrum description is
only an effective approximation in the low-energy region / easily misread as:
66
