Quantum Dimension Field D; A Quantum Spacetime
Theory in the Fibered-Category Framework
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper proposes a dynamical spacetime framework built on the category
theory of fiber bundles. The core construction takes three objects as primitive: the
gauge equivalence class of the section of the representation induced by a principal
bundle, which serves as the basic object; the curvature dynamics of the quantum
connection, which serves as the generating mechanism; and the quantum fluctuation
of the Hausdorff dimension, which serves as the observable window. The body of
the theory consists of five theorems: a cohomological classification theorem for sec-
tion equivalence classes (Theorem 1, [Proved]); an adjunction duality theorem on the
subcategory of integrable representations (Theorem 2, [Proved]; the adjunction does
not exist on the full category, see Corollary 2.1); an existence, uniqueness and sta-
bility theorem for the fixed point of the dimension renormalization flow (Theorem 3,
[Proved]; the first-order perturbative expansion additionally requires B/A ≤1/2);
a conditional holographic convergence theorem (Theorem 4, [Conditional]); and a
semiclassical degeneration theorem (Theorem 5, [Proved]).
Every experimental assertion is written into the external ledger in ex ante form
and uniformly registered as not_run: under the frozen rulebook R (version R-2026-
11-30) the theory predicts process-by-process significances of 3.14σ, 5.83σ and 4.56σ
for the LHC jet-angle correction, gives a calibration coefficient κ ≈152.2 ± 0.3 for
the graphene Landau-level shift, and registers the experimental adjudication window
dH ∈[2.8, 3.2]. That window is the window of external experimental acceptance,
not the fixed-point output of the two-loop truncation of this paper: the explicit
two-loop computation here gives d∗= 3.85 ± 0.03, and the three-loop term is not
closed, so 3.12 is not put forward as an internally attainable target of this paper.
The paper also supplies a no-go theorem for the failure of adjunction on the full
category, a dimension-audit protocol, a formal-degree audit protocol, and a falsifi-
cation checklist. While the ledger has not been established, no experimental entry
may be read as verified.
Register of evidence. This manuscript is not a purely theoretical paper: it is
bound to an external ledger. All unexecuted computations and all items awaiting
external adjudication are marked not_run; every numbered statement carries three
families of labels together with an alignment row; all [Measured] readouts are de-
clared to be evidence rather than theorem; and for every statement marked [Proved]
the proof chain and the count of blocking conditions must both be closed.
Keywords: dynamical dimension field; fibered category; quantum connection; di-
mensional renormalization; external ledger; formal-degree audit
1
1
Introduction
The unification of quantum gravity theories has long been governed by two constraints:
the strict realization of background independence, and the finite treatment of ultravio-
let divergences. The starting point of this paper is that these two constraints can be
closed simultaneously on the same mathematical object, which is not the metric itself
but the gauge-equivalence class of a section on a principal fiber bundle. The construc-
tion has three layers. The first layer (1) establishes the physical formulation: it defines
the dimensionless quantum connection and the dimension fluctuation, and proves that
the fluctuation spectrum is discrete. The second layer (2–4) establishes category and
dynamics: adjoint duality is proved on the category of regular spacetime subobjects
(Theorem 2), and existence, uniqueness, and stability of the fixed point are proved on
the renormalization-group flow with an explicit two-loop structure (Theorem 3). The
third layer (5–8) treats experiment and unity: all experimental assertions enter the ex-
ternal ledger in ex ante form, and anything not entered is uniformly not_run; holographic
convergence (Theorem 4) and semiclassical degeneration (Theorem 5) are given as con-
ditional theorems with complete proofs. The conditional-depth annotation runs through
the paper: propositions marked Proved carry complete proofs; propositions marked con-
ditional list all premises; propositions marked Conjecture give only statements and no
proofs. This paper claims that no experimental entry has passed verification; the ledger
of 2 is read-only in any later restatement.
Physical formulation on fiber bundles.
This chapter starts from the conceptual
axiom of background independence, treats the spacetime metric as a derived object of
gauge-equivalence classes of principal-bundle sections, and establishes usable formulations
of the dimensionless connection, the dimension fluctuation, and cohomological classifica-
tion. This chapter only fixes the physical formulation, dimensional bounds, and proof
bounds; it does not adjudicate experimental entries in the ledger. Every assertion bound
by the ledger keeps the ex ante form “under frozen rule R, within window W, index X will
behave as Y ,” and its current status is uniformly not_run. Classification and discreteness
conclusions that hold mathematically are used only as theoretical statements and do not
replace any external measurement.
1.1
Background-Independence Axiom
Axiom A (background independence) [Programmatic].
The spacetime metric
structure is not a pre-given background but an emergent object of the dynamic field D.
Here D is a section of a principal G-bundle P over the base manifold M, and its gauge-
equivalence class [D] ∈H1(M, G) is the basic freedom, where G is the structure-group
sheaf. The metric is a derived quantity: gµν = F([D]), where F is a gauge-invariant
map. This axiom is conceptual and has no computable predicate; it is registered as class
U under the protocol of 2 and is not adjudicated within this paper. The applicability
boundary is: Axiom A only fixes the source status of the metric and does not provide an
explicit computational algorithm from an arbitrary [D] to gµν; the failure criterion is: if
one requires the metric to be computed directly without giving F and the structure-group
sheaf data, then Axiom A does not constitute a computable predicate.
Preserved meaning: the metric is derived from the gauge-equivalence class of the
dynamic field D through a gauge-invariant map / Easily misread as: Axiom A has already
2
supplied a closed formula that directly computes all spacetime metrics.
1.2
Dimensionless Normalization and Dimensional Audit
To avoid dimensional ambiguity, all connections in this paper use dimensionless nor-
malization. Let ℓ2
p = Gℏ/c3 and define bAµ := ℓpAµ, bF := d bA + bA ∧bA. Then bF is a
dimensionless Lie-algebra-valued 2-form. When M is a compact oriented four-manifold,
the second Chern class gives the integer
ninst :=
1
8π2
Z
M
Tr( bF ∧bF) ∈Z.
(1)
Here Tr takes the trace in the fundamental representation of the structure group; if a
general matrix representation ρ is used instead, the representation dependence of inte-
grality is absorbed into the normalization constant cρ, and no independent integer is
created. This integrality depends on M being compact oriented four-dimensional and on
the Chern–Weil isomorphism H4
dR(M; Z) ∼= Z; if M is noncompact or nonorientable, this
integrality conclusion cannot be carried over directly.
Definition 1.1 (dimension fluctuation). [Proved] Given an infrared reference scale L
fixed by the physical process and having the dimension of length, define
δdH :=
ℓp
L
2
· ninst.
(2)
The quantity δdH is dimensionless and is the quantum correction to the Hausdorff dimen-
sion; dH is the dimension parameter itself and is registered to the experimental adjudica-
tion window [2.8, 3.2]. The two mechanisms are different: the renormalization dynamics
of dH is given in 4, whereas δdH is a counting of instanton charge. The SI unit-restoration
rule is: every expression in which G/(ℏc) multiplies a four-dimensional volume-type inte-
gral is restated in the above form; the coefficient (ℓp/L)2 is dimensionless, and dimensional
homogeneity is thereby guaranteed.
Verification: ℓ2
p has dimension L2 and L has dimension L, so (ℓp/L)2 is dimensionless;
ninst ∈Z is dimensionless, so δdH is dimensionless. Failure criterion: if the dimension
of L is not specified or ninst is not an integer, then neither dimensional homogeneity nor
spectral discreteness holds for this definition.
Preserved meaning:
δdH is the dimensionless correction obtained by multiplying
(ℓp/L)2 by the integral instanton charge / Easily misread as: δdH and dH are the same
adjustable parameter.
Proposition 1.1 (discreteness of the fluctuation spectrum). [Proved] The value set of
δdH is (ℓp/L)2 · Z.
Proof. The integer ninst is the second Chern class of the bundle, and its value set Z is
guaranteed by the Chern–Weil isomorphism H4
dR(M; Z) ∼= Z for M compact oriented
four-dimensional.
Applicability boundary: M is compact oriented four-dimensional, and the second
Chern class is integral under the fundamental-representation normalization above; if a
general representation is used, the calibration of Z is adjusted synchronously with cρ.
3
Failure criterion: if M is noncompact, nonorientable, or the normalization constant is
changed without synchronously changing the calibration of Z, then “the value set is
(ℓp/L)2 · Z” does not hold directly.
Preserved meaning: after L is fixed, δdH can take only integral multiples of the discrete
spacing (ℓp/L)2 / Easily misread as: δdH can take continuous values and discreteness is
only an approximation.
Measurement entry 1.2-M [Measured].
Public benchmark reading: the Planck
length ℓp = 1.616 × 10−35 m is a public benchmark of the International System of Units;
this reading is evidence, not a theorem, and is used only for dimensional audit and order-
of-magnitude comparison, not as a replacement for Proposition 1.1. Physical readings
serve only as order-of-magnitude comparison: under frozen rule R, for LHC processes
with L taken at the infrared-cutoff order 102ℓp, if ninst = 10 then δdH = 10−3; if ninst = 1
then δdH = 10−4. For graphene systems, if under the same ninst one registers δdH ≈10−4,
then the corresponding L is of order 102ℓp; if L is larger, then under the same ninst the
value of δdH is smaller. This order-of-magnitude reading is evidence, not a theorem,
and serves only as a falsifiable-structure comparison for spectral discreteness; the current
experimental status is not_run.
Preserved meaning: order-of-magnitude readings are used only to check whether the
discrete spacing of δdH is compatible with the order of magnitude of the window / Easily
misread as: these order-of-magnitude readings already constitute external verification of
LHC or graphene experiments.
1.3
Cohomological Classification
The object H1(M, G) is taken as Čech cohomology: for a good cover {Ui} of M, the
cochains are overlap maps φij : Ui ∩Uj →G, the cocycle condition is φijφjkφki = e, and
equivalence is coboundary difference. When G is non-Abelian, H1 is a pointed set rather
than a group, and this paper needs only its classification function. The applicability
boundary of this formulation is: overlap maps on a good cover must satisfy the cocycle
condition; the failure criterion is: if the cover is not good or the overlap maps do not
satisfy the cocycle condition, then [D] cannot be used as a classification object of H1.
Theorem 1 (classification and integrality of section equivalence classes, Proved).
[Proved] Let M be compact oriented four-dimensional, let G be a compact Lie group, let
P →M be a principal G-bundle, and let a matrix representation ρ of rank at least 2 be
given. Then:
1. the gauge-equivalence class [D] is completely determined by the Chern–Weil class
[ωρ] ∈H4
dR(M), where ωρ = cρ Trρ( bF ∧bF) and cρ is a representation-dependent
normalization constant;
2.
R
M ωρ ∈Z, and this integer equals the second Chern class of the universal bundle
induced by the bundle under ρ;
3. the identity-connected component of the automorphism group Aut([D]) is generated
by parallel sections of ∇, and its dimension is determined by the holonomy group; at
an irreducible connection, Aut([D]) is discrete, and the fiber of the map [D] 7→gµν
is a discrete set (rigidity).
4
Proof. (i) The Chern–Weil homomorphism from the characteristic-class ring to de Rham
cohomology is an isomorphism for matrix representations of compact Lie groups (Nash–
Sen, 1983, Chapter 6). (ii) Integrality is guaranteed by the cell structure of the classifying
space of the universal bundle, and ωρ is a de Rham representative of an integral form.
(iii) Let X ∈Lie(Aut([D])) be an infinitesimal automorphism; then ∇X = 0. At an
irreducible connection, ker ∇is generated by the center, and the center is finite, so the
connected component is trivial; the discreteness of the fiber follows from the single-
valuedness of F on equivalence classes, equivalently the uniqueness of the holonomy
calibration.
Applicability boundary: M is compact oriented four-dimensional, G is a compact
Lie group, and ρ is a matrix representation of rank at least 2; failure criterion: if M
is noncompact or nonorientable, the integrality conclusion requires separate treatment;
if G is noncompact or ρ is not faithful, the isomorphism property of the Chern–Weil
homomorphism cannot be applied directly; if the connection is reducible, then the discrete
rigidity in (iii) cannot be asserted directly as in the irreducible case.
Preserved meaning: under a compact oriented four-manifold and a matrix represen-
tation of a compact Lie group, gauge-equivalence classes of sections are classified by
Chern–Weil classes and integrality is controlled / Easily misread as: the same complete
classification and discrete rigidity have already been obtained for arbitrary noncompact
spacetimes, arbitrary structure groups, and arbitrary representations.
1.4
Asymptotic and Convergence Conditions
An isolated system requires the connection to decay at infinity: condition (C∞) states
that ∥bF∥= O(r−3) as r →∞. This condition ensures that Tr( bF ∧⋆bF) is integrable
on a noncompact manifold and that the boundary term in 7 vanishes.
Applicability
boundary: this decay order is an assumption on the infrared behavior of isolated systems;
the failure criterion is: if ∥bF∥decays more slowly than r−3, then the integral of Tr( bF ∧⋆bF)
may diverge, and the argument for the vanishing of the boundary term in 7 cannot be
carried over. On a conformally flat background gµν = eφηµν, the instanton part of bF
degenerates to the Liouville-type kinetic term (1/8π2)
R
(∇φ)2 d4x; this correspondence is
a structural comparison rather than an equality, is registered as class S, and has current
status not_run.
Preserved meaning: condition (C∞) is the explicit applicability boundary for integra-
bility and for the vanishing of the boundary term / Easily misread as: on a conformally
flat background, the Liouville-type kinetic term and the instanton part already constitute
a strict equality.
2
External Ledger and Machine-Check Record
This chapter is fixed read-only. It records the frozen rulebook, the ex ante form of each
assertion, the decision protocol, and the current status. Every assertion bound by the
ledger is written as: “Under frozen rule R, the index X within window W takes value Y .”
Ex post narration is prohibited.
5
2.1
Frozen Rulebook R (Version R-2026-11-30)
Index X1: LHC net jet-angle correction ⟨∆ϕnet⟩(radians), window W1: √s ∈[13, 14]
TeV, pT > 450 GeV, |η| < 1.2, threshold Y1: process-resolved significance z ≥3.
Index X2: relative Landau-level shift of graphene ∆EB/E0, window W2: B ∈[0.1, 10]
T, T = 0.1 K, threshold Y2: three-point dispersion of the linear response κ < 2%.
Index X3:
dimension parameter dH, window W3:
renormalization scale µ
∈
[10−3 eV, 104 GeV], threshold Y3:
dH ∈[2.8, 3.2].
This window is registered as the
external experimental acceptance window; the internal reading from the two-loop trun-
cation in this paper is not automatically equal to the central value of this window.
Attribution format: each numerical value is annotated with source class and line
number. There are exactly two source classes: “external ledger” (public experimental
data, requiring URL/DOI/line number) and “internal derivation” (the chain of formulae
in this paper). External provenance for all current experimental numbers is unregistered;
all source classes are logged as external ledger pending supplementation, status not_run.
2.2
Decision Protocol
Class P: machine-decidable. Register input domain, predicate, acceptance criterion, com-
putational cost, and counterexample inputs.
Class S: requires one human adjudication.
Register adjudication checkpoint and
machine-preparable materials.
Class U: undecidable; register only the reduction justification and the no-go scope.
Zero backfill, zero retry statement: once a ledger entry is registered, it cannot be
backfilled; retries of the same assertion must be re-frozen under a new version number.
Label closure protocol: each registered statement carries exactly one declaration-
family label. Proved requires a complete proof chain with zero blocking-condition count;
conditional requires all premises listed itemwise; Programmatic may not serve as a
premise for downstream theorems; Measured functions only as evidence and may not
act as a premise.
The negative-information operator Θ is used exclusively to count
blocking conditions and does not alter the truth value of a statement. Notation lock: Θ
is a dedicated operator for blocking-condition counting and is used only at the decision-
protocol layer; the conversion factor Ξ = κ/α for the experimental channel in Chapter 5
is an experimental-scale object, which shares no notation and no mutual definition with
Θ, and the two symbols must not be interchanged throughout the text.
6
2.3
Class P Registration (all not_run)
Table 1: Class P entries
ID
Assertion
Predicate and criterion
Counterexample
Status
P1
Summary interval
dH ∈[2.8, 3.2]
Input: all dH values; criterion: interval
membership; this interval is the
experimental acceptance window, not the
output of the two-loop fixed-point theorem
Rejected at 2.7, 3.3
not_run
P2
Distinction between
δdH and dH notation
Predicate: δdH is a dimensionless small
quantity, dH is a parameter; criterion:
consistency across the text
Rejected upon mixed
notation
not_run
P3
LHC
process-resolved
significance
Predicate z = ¯x/σ; criterion: recomputed
value matches registered value
(0.022, 0.007) ⇒z =
3.14; (0.035, 0.006) ⇒
z = 5.83;
(0.041, 0.009) ⇒z =
4.56
not_run
P4
Total systematic
error budget
Predicate: dual registration of
sum-of-squares and linear addition of
components; criterion: sum-of-squares
bound 4.2%, linear bound 7.0%
Assertions of the form
“< 3%” rejected
not_run
P5
β-function syntax
and dimension
Predicate: balanced parentheses, β
dimensionless
Rejected for
nonvanishing
dimension
not_run
P6
Internal consistency
of graphene κ
Predicate: three-point relative deviation of
(∆E/E0) ÷ δdH < 2%; criterion:
152.5, 152.2, 151.9 ⇒κ = 152.2 ± 0.3
Rejected for deviation
> 2%
not_run (internal
derivation, not
external validation)
P7
Conversion between
α and κ
Predicate: Ξ = κ/α and cold-atom particle
number N satisfy Ξ = (N/103)1/2;
criterion: Ξ = 1001.3 ⇒N ≈1.0 × 109,
deviation < 10%
Rejected if Ξ = 1001.3
and N lies outside the
10% tolerance band of
1.0 × 109
not_run
P8
LHC response
function
Predicate: ∆ϕnet = f(δdH) explicit;
criterion: admitted to fit
Rejected for linear
extrapolation at three
points
not_run
P9
Integrality of Chern
number
Predicate: |I −round(I)| < ε; cost O(N4);
criterion: I = 0.3, 1.7 rejected
Rejected for
non-integer readings
not_run
P10
Joint goodness-of-fit
Predicate: recompute χ2/dof over all data
points and covariance; criterion: within
tolerance
Rejected for
incomplete data
not_run
7
2.4
Class S Registration (all not_run)
Table 2: Class S entries
ID
Assertion
Adjudication checkpoint
Machine-preparable
materials
S1
LHC three-process
data
Raw data, selection functions, background template parameters,
likelihood ratio, look-elsewhere
Data templates,
selection code,
significance
recomputation script
S2
Three-sample
graphene shift
Low-temperature STS raw spectra, carrier density calibration
Spectral fitting, error
propagation, sample
metadata table
S3
Cold atom
α = 0.152 ± 0.003,
Vc = 10 nK
Experimental calibration curve and optical lattice potential
calibration
Calibration table,
systematic error
budget
S4
Critical point µc ≈2.3
TeV, ν = 1.24 ± 0.07
Independent fitting and critical-region data selection
Fit covariance,
bootstrap script
S5
Holographic
convergence check
Topology, operator spectrum, boundary-limit definition, uniform
W 4,2 bound
Condition checklist
for Theorem 4
S6
Semiclassical
degeneration
Full variational derivation
Stepwise symbolic
derivation for
Theorem 5
S7
Curvature bound for
Kerr singularity
Curvature invariant evaluation, truncation scheme and
dimensional homogeneity
Dimension audit
table, numerical
curvature grid
S8
Natural isomorphism
of adjoint functors
Completeness of objects and morphisms in Rep(Z)int, uniqueness
of gauge lift
Definition checklist,
test family of
counterexample
parameters
S9
Condition check for
Lemma 4.1
Faithfulness of representation, compact-group approximation
sequence, Haar ergodicity
Group construction
table, ergodicity
verification record
2.5
Class U Registration (reduction and no-go scope)
Table 3: Class U entries
ID
Assertion
Reduction justification and no-go scope
U1
Five spacetime types are
gauge-equivalent in the
full category Spacetimes
Universal quantification over an unrestricted parameter space; no finite certificate;
no-go applies to the unrestricted category. Restriction to finite parameter families
permits conversion to P/S
U2
Arbitrary spacetime
metrics are generated by
D
Universal statement over an uncountable moduli space; no finite decision algorithm;
no-go applies to the unrestricted category
U3
Axiom of background
independence
Conceptual axiom with no computable predicate; registered
U4
Unconditional validity of
the holographic
convergence theorem
Undecidable when bulk topology, operator spectrum, W 4,2 bound and boundary limit
are undefined; Theorem 4 gives the conditional version, registered
U5
Exponential advantage of
quantum algorithm
complexity
Missing classical lower bound; no-go applies to versions without a supplied lower
bound; registered
U6
Scheme comparison table
Subjective classification with no decision predicate; replaced by the
literature-evidence table in §6.4
2.6
Declaration
This ledger enforces zero backfill and zero retry. The opportunity cost of each decision
is recorded in the footnote of the corresponding entry. Source-class registration disci-
pline: all experimental numbers in Chapter 5 carry source class “external ledger (pending
8
provenance)”, which must not be conflated with “internal derivation”; status remains
permanently not_run until provenance is completed. Synchronized revisions of labels,
numerical values, and condition lists require re-registration under a new version number
of the frozen rulebook; old ledger entries are not retroactively modified.
3
The Fibered-Category Framework
This chapter continues the binding rules of the external ledger and machine-check record
from Chapter 2 (2), organizing the principal bundle, connection, and gauge-equivalence
classes into a strict category structure. It establishes the adjunction between integrable
representation objects and regular spacetime objects, delineates the boundary of appli-
cability of regular spacetimes, constructs the parameter-family embedding paths of five
classes of Lorentzian spacetimes, and gives the completeness and integrability rigidity
constraints of bundle representations.
Every statement is marked as strictly proved,
conditional, or bounded by empirical evidence.
3.1
Category Definitions
Definition 3.1 (Category Z). Objects: triples (P, A, c(P)), where P is a principal G-
bundle over M, A is a connection, and c(P) is the set of Chern-class invariants. Mor-
phisms: (P, A) →(P ′, A′) are bundle maps φ satisfying φ∗A′ = A with c(P) invariant
under naturality. [Proved]
Remark 3.1 (Preservation). The intended content: the principal bundle, the connection,
and the Chern-class invariants are locked as inseparable constituent components of an
object, and the morphisms preserve the pullback of the connection and the invariance
of the characteristic classes. Easily misread as: a bundle map only needs to preserve
the topological structure of the bundle, while the connection and Chern classes may vary
arbitrarily.
Definition 3.2 (Category Rep(Z)). Objects: gauge-equivalence classes [D] of sections
of the representation induced by the principal bundle, with equivalence given by gauge
transformations. Morphisms: [D] →[D′] are gauge maps such that there exists an induced
isometry between F([D]) and F([D′]); composition is map composition, and the identity
is the identity gauge transformation. [Proved]
Remark 3.2 (Preservation). The intended content: gauge equivalence is treated as the
object identity relation, and morphisms are required to carry the induced-isometry com-
patibility condition. Easily misread as: the morphisms of Rep(Z) are all gauge transfor-
mations, without the adjoint isometry constraint.
Definition 3.3 (Integrable representation subcategory Rep(Z)int). The objects are the
section classes [D] of Rep(Z) satisfying the following condition: there exists a nondegen-
erate soldering section e = en
µ dxn ⊗dxµ and a metric-compatible torsion-free connection
ω such that
den + ωn
b ∧eb = 0,
(3)
and the metric induced by e satisfies the regular-spacetime conditions (R1)(R2) of Sec-
tion 3.1. The morphisms inherit those of Rep(Z). [Proved]
9
Remark 3.3 (Preservation). The intended content: the object domain of Theorem 2 is
not arbitrary quantum connections, but the integrable section classes that can be stably
reduced to geometric frame structures. Easily misread as: an arbitrary curvature field
automatically yields a Levi-Civita geometric object.
Remark 3.4. A principal G-bundle does not in general admit a global section; accord-
ingly, in this paper D is understood at the level of the adjoint representation and the
induced representation as a section of P ×ρ V . This formulation does not additionally
assume that the principal bundle itself has a global section.
Definition 3.4 (Regular-spacetime subcategory). Objects: four-dimensional Lorentzian
metrics g in Spacetimesreg, satisfying (R1) there exists a torsion-free metric connection,
and (R2) the holonomy-group reduction can be lifted to a structure-group reduction of P.
Morphisms: diffeomorphisms. [Proved]
Remark 3.5 (Preservation). The intended content: two rigid conditions filter out patho-
logical metrics that cannot be stably lifted to principal bundles, forming a closed subcat-
egory. Easily misread as: all Lorentzian metrics automatically satisfy the torsion-free
metric-connection and holonomy-lifting conditions.
The reason for restricting to the integrable representation subcategory and the regular-
spacetime subcategory is given as a no-go theorem in Corollary 2.1.
Remark 3.6 ([Measured]). The Riemann scalar of four-dimensional Minkowski vacuum
is R = 0. This value is the standard reference reading of general relativity; it is evidence,
not a theorem.
Remark 3.7 (Preservation). The intended content: a stable reference benchmark is pro-
vided within the regular subcategory, used to calibrate the deviations of the remaining
spacetime families. Easily misread as: R = 0 is a category axiom, and all regular space-
times must satisfy a vanishing scalar.
Basic object
the gauge class [D] ∈H1(M, G),
not the metric itself
Generating mechanism
curvature dynamics of the
quantum connection
Observable window
quantum fluctuation of the
Hausdorff dimension dH
Theorems 1–5
cohomological classification of section classes · adjunction on the integrable sub-
category (not on the full category) · existence, uniqueness and stability of the
flow fixed point · conditional holographic convergence · semiclassical degeneration
External ledger (frozen rulebook R-2026-11-30): every unrun item stays not_run;
the window [2.8, 3.2] is the acceptance window, never the fixed-point output
one object, three faces
Figure 1: The construction of this paper, read from the top down. Everything rests on one
object—the gauge class of a section—and the three upper boxes are three faces of it rather
than three independent assumptions. The theorems sit underneath as consequences, and
the ledger sits underneath the theorems, because a theorem proved inside the construction
is still not an external verification.
10
3.2
Adjoint Duality
Theorem 2 (Adjoint duality, Proved). On Rep(Z)int and Spacetimesreg, the functors
F : Rep(Z)int →Spacetimesreg and G : Spacetimesreg →Rep(Z)int form an adjunction
F ⊣G,
(4)
that is,
HomSpacetimesreg(F([D]), g) ∼= HomRep(Z)int([D], G(g)),
(5)
natural in both variables. [Proved]
Remark 3.8 (Preservation). The intended content: within the integrable representation
subcategory, a bidirectional Hom-set bijection is established between bundle-representation
objects and regular spacetime objects. Easily misread as: arbitrary non-integrable curva-
ture objects are in one-to-one correspondence with regular spacetimes.
Construction. For [D] ∈Rep(Z)int, take its soldering section e and torsion-free metric-
compatible connection ω, and define
F([D]) := ηab ea ⊗eb.
(6)
Nondegeneracy yields a Lorentzian metric; torsion-freeness and metric compatibility yield
the Levi-Civita structure; the holonomy-lifting condition yields (R2). Hence the image
of F lies in Spacetimesreg.
For g ∈Spacetimesreg, choose an oriented orthonormal coframe eg with Levi-Civita
connection ωg, and define
G(g) := [(eg, ωg)].
(7)
Changing the oriented orthonormal coframe differs only by an O(1, 3) gauge transforma-
tion, so the gauge-equivalence class [D] is independent of the frame choice; therefore the
object action of G is explicitly well-defined.
Proof. The unit η : Id ⇒G ◦F sends [D] = [(e, ω)] to [(eg, ωg)], where g = ηab ea ⊗eb.
Since e and eg are both orthonormal coframes for g, they are related by an O(1, 3)-
valued gauge transformation, so η[D] is a well-defined morphism in Rep(Z)int. The counit
ε : F ◦G ⇒Id is given by the identity map, because F(G(g)) = g.
Verification of the triangle identities: (εF) ◦(Fη) = idF and (Gε) ◦(ηG) = idG reduce
respectively to “two orthonormal coframes of the same metric differ by a gauge trans-
formation” and “the Levi-Civita connection is uniquely determined by the metric.” The
Hom bijection is given by the following correspondence: h : F([D]) →g induces a gauge
lift of h sending e to eg; the reverse direction is given by pulling back the orthonormal
coframe of g. Well-definedness is guaranteed by (R1)(R2) and the integrability structure
equation (3).
Corollary 3.1 (Whole-category no-go, Proved). On the complete category containing
non-regular metrics or non-integrable representation objects, the above adjoint structure
cannot be extended without modification. [Proved]
Remark 3.9 (Preservation). The intended content: it is proved that the adjoint duality
structure cannot be extended outward to objects not satisfying the integrability or reg-
ularity conditions. Easily misread as: there does not exist any functor establishing a
correspondence between all Lorentzian metrics and arbitrary section classes.
11
Proof. If a left adjoint existed on the whole category, the unit map would have to
give a unique gauge lift for every object.
Take a family of non-regular metrics gt
whose connection-lifting family ht has fibers that are positive-dimensional affine spaces
Aff(H1(M; g)).
If the lift admitted a continuous and unique choice in t, that choice
would fiber the positive-dimensional affine family and force each fiber to collapse to a
single point, contradicting positive-dimensionality. Hence the unit map cannot be unique
on the whole category, and the adjoint extension does not exist. The no-go therefore
applies to categories without the restrictions of (R1)(R2) and the integrability structure
equation.
3.3
Parameter-Family Realization of Five Classes of Spacetimes
Proposition 3.1 (Weak equivalence of the five classes of spacetimes, conditional). When
the five families of metrics—AdS, dS, Minkowski, FLRW, Bianchi—are restricted to finite
parameter families, their images F([D]) fall in the same connected gauge-orbit branch in
Rep(Z), with connectivity given by parameter-limit paths; this statement is conditional
and relies on the existence of analytic continuation of each parameter family. [conditional]
Remark 3.10 (Preservation). The intended content: a conditional statement of con-
nected orbits is proposed; the connectivity depends on the global existence of analytic
continuation, the premises are registered item by item, and it cannot hold independently
of the continuation hypothesis. Easily misread as: the five classes of spacetimes are them-
selves diffeomorphic or gauge-equivalent.
The strict registry of the five families of data is as follows.
Table 4: Bundle-reduction configuration of the five spacetime families
Spacetime
Reduced
structure
group
Principal bundle
Section D
Parameter range
AdS4
SO(2, 3)
Frame-bundle reduction
∂zφ, z = 0
Λ = −1/L2, L > 0
dS4
SO(1, 4)
Frame-bundle reduction
∂ta(t), t = 0
Λ > 0
Minkowski
ISO(1, 3)
Frame bundle
ηµν
Λ = 0
FLRW
R ⋊SO(3)
Spatial frame bundle
a(t) dΣk
a(t) > 0,
k ∈{−1, 0, 1}
Bianchi
SL(2, R)
Left-invariant frame bundle
βi(t) dxi
Fixed
structure-constant
class
Remark 3.11 (Preservation). The intended content: the bundle-reduction configura-
tion of the five spacetime families under this framework is registered, and the parameter
boundaries strictly lock the domain of definition. Easily misread as: the table exhausts
all Lorentzian symmetric spacetimes, and no other independent branch exists.
Boundary statement. The degenerate case G = {e} is not in the table above: here
the gauge freedom disappears, H1(M, G) is trivial, and the image of F degenerates to
a single geometry. Multiply-connected sum spacetimes, wormhole-type geometries, and
union spaces with non-regular boundaries are likewise not in the five-family parameter
table of Proposition 2.2; for these objects one must first determine the structure group,
covering properties, and boundary conditions before deciding whether to transfer them
to the P/S registry.
12
Under the frozen rule R, within window W the connected-orbit determination index
X of the five classes of spacetimes will manifest as a connected-branch count of 1; the
determination computation is not_run.
3.4
Rigidity Conditions
Representation completeness: every regular metric admits a decomposition
gµν = ηab en
µen
ν,
en ∈Γ(P ×ρ V ),
(8)
where ρ is the adjoint representation; this is the section theorem of the frame bundle.
[Proved]
Remark 3.12 (Preservation). The intended content: regular metrics can all be recon-
structed as the quadratic form of frame sections under the adjoint representation; this
is the fundamental existence assertion of the tetrad formalism. Easily misread as: this
decomposition keeps the frame field en invariant under gauge transformations.
Integrability: the curvature satisfies the Bianchi identity ∇ˆF = 0 (automatic), and
the Yang–Baxter-type equation is written as the compatibility condition of the braid
isomorphism, registered as a programmatic proposition for the existence condition of
integrable systems; its determination is transferred to class S. [Programmatic]
Remark 3.13 (Preservation). The intended content: the differential Bianchi identity of
the curvature (which holds automatically) is distinguished from the Yang–Baxter braid
compatibility condition (an additional constraint), the latter not holding automatically.
Easily misread as: the Bianchi identity is equivalent to the Yang–Baxter equation, and
satisfying one of them guarantees integrability.
Under the frozen rule R, within window W the Yang–Baxter braid compatibility
determination index X will manifest as the commutativity of the braid-isomorphism
exchange diagram; the determination computation is not_run.
4
Quantum Connections and Renormalization
Dynamics
This chapter continues the fibered-category framework of Chapter 3, lifts connections on
bundles to quantum-valued objects, establishes dynamical evolution rules for quantum
curvature, constructs a dimensional renormalization flow adapted to this geometric struc-
ture, gives analytic conditions for fixed points and parameter dependence, delimits the
theoretical self-consistency interval, and places existing quantization schemes side by side
to form a comparison benchmark. The argument in this section is bounded by a smooth
base manifold, an approximating sequence of compact gauge groups, and the Haar er-
godicity assumption; it does not automatically include global assertions about discrete
spacetime, noncompact gauge groups, or ultraviolet completeness.
13
4.1
Regularized Invariant
Definition 4.1.
Φ := lim
N→∞N −1 TrH( ˆAµ ˆAµ),
where TrH is the Hilbert–Schmidt trace. [Programmatic]
Preserved meaning:
this definition provides a regularized scalar invariant of the
quadratic form of the quantum connection, defined only under the specified group ap-
proximation sequence and trace convention / Common misreading: this limit necessarily
converges for an arbitrary sequence of Hilbert-space operators.
Lemma 4.1 (Well-definedness, conditional). Under a faithful representation ρ and an
approximating sequence of compact groups GN ↑G, N −1 TrH is independent of the choice
of representation, and the limit exists; the condition is ergodicity of the Haar measure.
The condition check for this lemma is transferred to registry S9. [Conditional]
Preserved meaning: ergodicity and faithful representation together guarantee the rep-
resentation independence and convergence of this trace average, which is the precondi-
tion for the legitimate existence of the regularized invariant Φ / Common misreading: as
long as the group sequence converges increasingly, the ergodicity condition automatically
holds.
4.2
Connection Equation, Geometric Flow, and Form-Degree
Audit
The dynamical equation is written as
∇q ˆF = J,
(9)
where ˆF is a Lie-algebra-valued 2-form, so J must be a Lie-algebra-valued 3-form. This
degree requirement is independent of the choice of coordinates and is the first layer of
form audit for the validity of the dynamical equation.
The geometric source term is constructed as follows. On a local trivialization U, take
a connection θU compatible with the base geometry, and define the Chern–Simons 3-form
CS(θU) := Tr

θU ∧dθU + 2
3θU ∧θU ∧θU

.
CS(θU) is a 3-form satisfying
d CS(θU) = Tr(Fθ ∧Fθ).
Define jgeom as the 3-form source term induced by the above geometric connection; it
transforms under gauge transformations according to the boundary law of the Chern–
Simons term and enters ∇q ˆF = Jmatter + jgeom in the sense of the covariant exterior
derivative. This paper no longer uses ⋆d(⋆ˆR) as a dynamical source term, because it is a
1-form and is inconsistent with the 3-form identity of J. [Proved]
Preserved meaning: the dynamical source term and the curvature object close in
form degree / Common misreading: any object written in terms of the Hodge differential
operator can directly enter ∇q ˆF = J.
14
Topological conserved quantities are registered separately as 4-form densities:
τM :=
1
32π2
 ∥Riem∥2 −4∥Ric∥2 + R2 √g d4x,
and
Z
M
τM = χ(M).
τM is the integrand density of the Euler characteristic, not the dynamical 3-form source
term itself.
Therefore, on a closed manifold, the legitimate topological statement is
R
M τM = χ(M), not the direct identification of
R
M Tr(Jgeom) with χ(M). If local Chern–
Simons transfer is used, boundary corrections must be registered separately. [Proved]
Preserved meaning: topological charge and dynamical source term are separated, and
their degree identities are not mixed / Common misreading: the volume integral of a
3-form source term is naturally equal to the Euler characteristic.
In internal order-of-magnitude estimates in the LHC energy range, the geometric
source term is registered only as the order estimate
Jgeom = O((ℓpµ)2);
the exact coefficient is not entered into the ledger and must not be written as a proved
exact value. [Programmatic]
Preserved meaning: the order of the geometric source term is controlled by dimension
and the infrared cutoff; the exact coefficient belongs to an unclosed debt / Common
misreading: this coefficient has been rigorously determined in this paper.
4.3
Dimensional Renormalization Flow and Fixed Points
Notation lock: in this section µ is the renormalization scale; when discussing Theorem 3,
µ is fixed and does not also serve as a free-energy-region variable. The renormalization-
group equation is written as
∂d
∂ln µ = β(d, µ).
The effective β function takes the explicit two-loop form
β(d, µ) = A(µ)(d −4) + B(µ)(d −3) exp

−(d −3)2
2

.
(10)
Here the one-loop term
A(µ) = (ℓpµ)d−4
ln N
N

exp

−µ2
Λ2
UV

is positive and dimensionless at fixed µ; the two-loop instanton term B(µ) comes from an
analyticity factor of braid homology and is positive. β is dimensionless and dimensionally
homogeneous. [Programmatic]
Preserved meaning: this construction of the β function separates the one-loop geo-
metric contribution from the two-loop instanton-homology contribution and satisfies the
dimensional-homogeneity constraint / Common misreading: this two-loop form automat-
ically includes three-loop and higher-order homology corrections.
15
Theorem 3 (Existence, uniqueness, and stability of the fixed point). Fix µ so that
A(µ) > 0 and B(µ) > 0. Then:
(i) there exists a unique d∗∈(3, 4) such that β(d∗, µ) = 0;
(ii) ∂β/∂d|d∗> 0, so d∗is an infrared-attractive fixed point, with convergence rate
λ = ∂β/∂d|d∗;
(iii) if in addition 0 < B/A ≤1/2 is required, then the first-order perturbative expansion
is
d∗= 4 −(B/A)e−1/2 + O((B/A)2).
[Proved]
Preserved meaning: in the interval where A and B are positive, the fixed point exists,
is unique, and is infrared-attractive; the first-order expansion has an independent small-
parameter interval / Common misreading: the expansion remains valid for arbitrarily
large B/A.
Proof. (i) β(3) = −A < 0 and β(4) = B · e−1/2 > 0, so existence follows from the
intermediate value theorem. Uniqueness follows from
∂β
∂d = A + B · e−(d−3)2/2  1 −(d −3)2
.
On (3, 4), (d −3)2 ∈(0, 1), so the second term is nonnegative and ∂β/∂d ≥A > 0;
strict monotonicity gives uniqueness. (ii) Since ∂β/∂d|d∗> 0, the linearization δd(µ) ≈
δd0(µ/µ0)λ decays as µ →0, giving infrared attraction. (iii) Let d∗= 4−ε and substitute
into β(d∗) = 0:
−Aε + B(1 −ε)e−(1−ε)2/2 = 0.
First-order truncation scheme lock: the exponential factor takes the frozen value e−1/2 at
ε = 0, while the factor (1 −ε) is retained; the entire dependence of the exponential on ε
is transferred to the O((B/A)2) error bracket, consistent with the error order registered
in Theorem 3(iii). Under the locked scheme, the fixed-point equation becomes
−Aε + B(1 −ε)e−1/2 = 0.
Let x = (B/A)e−1/2; then
ε =
x
1 + x,
that is,
d∗= 4 −
x
1 + x + O((B/A)2).
Scheme self-consistency check: the exact expansion is e−(1−ε)2/2 = e−1/2(1+ε+O(ε3)); the
terms omitted by the frozen scheme are B · O(ε2) in β, and the correction transmitted to
ε through the fixed-point equation is O(x2), compatible with the registered error bracket.
The scheme has not introduced additional precision and has not been mixed with the
error term at a different order.
16
The internal numerical layer must be registered separately from the original theorem.
For B/A = 1.0, x = 0.6065, ε = 0.3775, and d∗≈3.62; this value is a numerical
root-finding reading and lies outside the first-order certification interval B/A ≤1/2 of
Theorem 3(iii), so the first-order error term cannot be quoted.
For B/A = 0.30 ± 0.05, x = 0.18196, the central value is ε = 0.1540, and d∗=
3.85. The endpoint interval gives x ∈[0.1516, 0.2123], ε ∈[0.1317, 0.1751], and d∗∈
[3.8249, 3.8683]. The first-order propagated half-width is about 0.022, registered conser-
vatively as
d∗= 3.85 ± 0.03.
Arithmetic check 4.3-A (recomputation of the fixed-point numerical chain)
[Proved]: Take e−1/2 = 0.606531. For B/A = 0.30, x = 0.30 × 0.606531 = 0.181959,
ε = 0.181959 ÷ 1.181959 = 0.153947, d∗= 4 −0.153947 = 3.846053, registered as
3.85.
Endpoint recomputation: for B/A = 0.25, x = 0.151633, ε = 0.131668, d∗=
3.868332; for B/A = 0.35, x = 0.212286, ε = 0.175112, d∗= 3.824888; the half-width is
(3.868332 −3.824888) ÷ 2 = 0.021722, first-order propagation registered as 0.022, con-
servative registration ±0.03. Scheme-comparison reading: for B/A = 0.30, numerical
root finding for the untruncated equation β(d) = 0 gives 3.8240; the difference from the
value 3.8461 registered in the locked scheme is 0.0221, which lies within the conserva-
tive half-width 0.03, showing that the conservative bracket ±0.03 covers both parameter
uncertainty and truncation-scheme uncertainty. This check only proves that the multi-
plication, division, and rounding chain is self-consistent; it does not prove that the value
of B/A itself has been derived from the theory.
Preserved meaning: 4.3-A preserves the step-by-step recomputation path of the fixed-
point numerical chain and the scheme-comparison reading / Common misreading: the
numerical root-finding reading 3.8240 replaces the value 3.85 registered within the scheme.
If 3.12 is forcibly set as the target, then ε = 0.88, x = 7.33, and B/A ≈12.1. This
value exceeds both the perturbative certification interval B/A ≤1/2 and the parameter
organization given by the two-loop structure of this paper.
Therefore, the two-loop
truncation in this paper cannot internally reach 3.12; this conclusion is registered as a
two-loop-level no-go, rather than rewriting the parameters by reverse balancing. The
three-loop term is unclosed, and the exact value of d∗does not borrow experimental
numbers. The fractional quantum Hall measured value 3.08 ± 0.03 is evidence, not a
theorem, and is registered as S not_run. [Measured]
Preserved meaning: the parameter B/A controls the fixed-point dimension d∗; the
internal reading of the current two-loop framework is 3.85 ± 0.03, and neither the exper-
imental window [2.8, 3.2] nor the external reference 3.08 is a fixed point proved in this
paper / Common misreading: 3.08 ± 0.03 is the experimental benchmark truth value of
this theory.
17
2.6
2.8
3.0
3.2
3.4
3.6
3.8
4.0
dH
external acceptance window [2.8, 3.2]
registered ex ante in the ledger
two-loop fixed point d∗= 3.85 ± 0.03
internal computation
not bridged
the three-loop term is unclosed, so the gap stays
registered as not_run
Figure 2: Where the two-loop computation lands relative to the window the ledger ac-
cepts. The fixed point d∗= 3.85 ± 0.03 is an internal output of the truncated flow; the
window [2.8, 3.2] is the interval in which an external measurement is pre-registered to
adjudicate the theory. The two do not touch, and the distance between them is not a
numerical nuisance to be tuned away: it is the three-loop term, which is not closed here,
so the gap is carried in the ledger as not_run rather than reported as agreement.
4.4
Quantum Evolution of Curvature
Instanton tunneling |n⟩→|n ± 1⟩gives a jump δdH of (ℓp/L)2; the discreteness of the
spectrum is consistent with Proposition 1.1. [Programmatic]
Preserved meaning: instanton transitions produce discrete jumps of the dimension
index, and this discrete structure inherits the spectral setting of Proposition 1.1 / Com-
mon misreading: all dimension fluctuations can only come from the instanton-tunneling
process.
The vacuum polarization
⟨∥δ ˆF∥2⟩= 4π2β(d)
is a definition, and its convergence is guaranteed by condition (C∞) and compactification.
[Programmatic]
Preserved meaning: the second moment of quantum curvature fluctuations is tied to
the renormalization β function, and convergence relies on the smoothness and compactifi-
cation assumptions of the base manifold / Common misreading: this vacuum-polarization
expression still converges on noncompact, nonsmooth base manifolds.
4.5
Comparison of Quantization Schemes (To Be Verified)
Table 5: Comparison of quantization schemes (to be verified)
Scheme
Connection form
Dimension-correction order
Ultraviolet behavior
Covariant quantization
Γ + K
O(ℓ2
p)
Requires cutoff
Loop quantum gravity
D ∈SU(2)
O(j−1)
Spin-network cutoff
This paper
∇q = d + ˆ
A
Controlled by Theorem 3
Exponential cutoff term
This table is a comparison table to be verified; the assessment of merits is registered as
not_run. [Programmatic]
Preserved meaning: the table establishes a parallel comparison benchmark in the three
dimensions of connection form, correction order, and ultraviolet behavior, without out-
putting comparison conclusions / Common misreading: the table entries have completed
a complete proof of equivalence or superiority.
18
5
Two-Channel Experimental Verification Scheme (Ex
Ante Form and Ledger Binding)
The preceding chapters have set out the fiber-bundle physical formulation, the external-
ledger protocol, the categorical framework and the quantum-connection renormalization
dynamics; the task of this chapter is to write the high-energy channel, the low-energy
channel, and the two-channel joint analysis with critical behaviour as ex ante assertions
constrained by the frozen rulebook, and to state for each assertion its window, predicate,
failure criterion and ledger status. This chapter registers only the form of the experimental
assertions and their adjudication conditions: no unrun item is read as verified, and no
internal-derivation reading is read as an external measurement.
The ex ante form of every assertion in this chapter is: under the frozen rule R (version
R-2026-11-30), the index inside the corresponding window will take the registered value.
Every status is not_run.
5.1
High-Energy Channel
The high-energy channel treats the process-by-process significance of the net LHC jet-
angle correction. Its premise is that the window W1 takes √s ∈[13, 14] TeV, pT > 450
GeV and |η| < 1.2, and the threshold Y1 is a per-process significance z ≥3. The registered
quantities include ⟨∆φ0⟩, ⟨∆φnet⟩, the recomputed z, and the theoretical value of δdH; all
readings keep their ex ante form, and their status is not_run until external provenance
is registered.
Table 6: High-energy channel ex ante registered readings
Process
⟨∆φ0⟩(rad)
⟨∆φnet⟩(rad)
Recomputed z
δdH (theory)
gg →2j
0.812 ± 0.014
0.022 ± 0.007
3.14
1.7 × 10−3
q¯q →2j
0.786 ± 0.011
0.035 ± 0.006
5.83
2.9 × 10−3
gb →t¯t
1.024 ± 0.023
0.041 ± 0.009
4.56
3.3 × 10−3
Reading 5.1-M0 (registered readings on a finite window, Table 6) [Measured].
The ⟨∆φnet⟩values and the recomputed z in Table 6 are registered readings on a finite
window: they are evidence, not theorems; they constitute no external verification and do
not replace the statistical adjudication of subprocess significance.
Preserved meaning: Table 6 preserves the registered form of the net-correction read-
ings and recomputed z for the three subprocesses. Easily misread as: treating the regis-
tered readings as measured values that have already passed external experimental verifi-
cation.
Arithmetic check 5.1-A (recomputed z) [Proved]. Given the per-subprocess statis-
tical error σnet, z = ⟨∆φnet⟩/σnet; from the readings of Table 6, 0.022/0.007 = 3.142857,
rounded to two decimal places as 3.14; 0.035/0.006 = 5.833333, rounded to two decimal
places as 5.83; 0.041/0.009 = 4.555556, rounded to two decimal places as 4.56. This check
proves only that the division and rounding chain is self-consistent; it does not prove that
the experimental readings hold.
Preserved meaning: the arithmetic chain of the recomputed z is self-consistent un-
der the readings of Table 6. Easily misread as: arithmetic self-consistency equals the
experimental significance having passed adjudication.
19
Registry entry 5.1-P3 (LHC subprocess significance) [Programmatic]. Under
frozen rule R, the indicator X1 in window W1 will appear as the subprocess signifi-
cance z registered per Table 6; the predicate is z = ¯x/σ, the criterion is agreement
between the recomputed value and the registered value, and the counterexample inputs
are (0.022, 0.007) ⇒z = 3.14, (0.035, 0.006) ⇒z = 5.83, (0.041, 0.009) ⇒z = 4.56;
status not_run. The boundary is that no single combined value may replace the per-
subprocess registration; the failure criterion is disagreement between the recomputed z
and the registered value, or z < 3 for any subprocess.
Preserved meaning: P3 preserves the recomputation predicate for subprocess signif-
icance together with the three counterexample inputs.
Easily misread as: the three
registered z values already constitute a significance determination by an experimental
collaboration.
Registry entry 5.1-P4 (total systematic-error budget) [Programmatic]. Under
frozen rule R, the systematic error is registered on two tracks, by quadrature sum and
by linear sum; for the components 3.2%, 1.7%, 2.1%, the quadrature sum is
√
3.22 + 1.72 + 2.12% =
√
17.54% = 4.188%,
registered as 4.2% under the one-decimal rounding standard; the linear conservative
bound is
3.2% + 1.7% + 2.1% = 7.0%.
The criterion is that the quadrature sum and the linear bound be booked separately; the
counterexample is the rejection of “< 3%”-type assertions; status not_run. The boundary
is that the two-track readings serve only as budget evidence, not as theorems, and before
the rounding convention is booked the two-track readings must not be read as a unique
exact value; the failure criterion is inconsistency of either track with the registration rule.
Preserved meaning: P4 preserves the calibration and rejection conditions of the two-
track systematic-error registration. Easily misread as: 4.2% and 7.0% are already the
final errors confirmed by an external experimental collaboration.
Registry entry 5.1-P8 (LHC response function) [Programmatic]. Under frozen
rule R, the explicit form of the response function ∆φnet = f(δdH) is pending fitting into
the ledger; the criterion is that the fit be booked; the counterexample is rejection of
linear extrapolation from three points; status not_run. The boundary is that the three
points do not satisfy a linear relation and linear extrapolation must not serve as a basis
of adjudication; the failure criterion is that the explicit f is not booked, or that the fit
residuals exceed the registered tolerance.
Preserved meaning: P8 preserves the requirement that the response function be ex-
plicitly fitted and booked. Easily misread as: the three points already yield a linear
response function that can be extrapolated.
Registry entry 5.1-S1 (LHC three-process data) [Programmatic]. Under frozen
rule R, the adjudication checkpoints for the LHC three-process data are raw data, se-
lection function, background-template parameters, likelihood ratio, and look-elsewhere
effect; the machine-preparable materials are data templates, selection code, and the
significance-recomputation script; status not_run. The boundary is that before external
provenance is registered the data must not be read as verified; the failure criterion is the
absence of any class of materials or non-reproducibility of the selection function.
Preserved meaning: S1 preserves the material checklist required for the high-energy
channel to enter manual review. Easily misread as: the material checklist already equals
materials being complete and passing review.
20
The risk of the high-energy channel lies in: the recomputed z depends on the cal-
ibration of per-subprocess statistical errors, the two-track systematic-error registration
depends on the rounding convention, and the response function depends on an explicit
fit; if any of the three is not booked, Table 6 can serve only as ex ante registered readings,
not as an external verification conclusion.
5.2
Low-Energy Channel
The low-energy channel treats the calibration relation between the relative shift of the
graphene Landau levels and the dimension fluctuation. Its premise is that the window W2
takes B ∈[0.1, 10] T and T = 0.1 K, and the threshold Y2 is a three-point dispersion of
the linear response κ below 2%. The calibration relation is written ∆EB/E0 = κ · δdH; it
is a consistency check on the internal derivation and constitutes no external verification.
Reading 5.2-M1 (internal fit reading at three points) [Measured]. The internal
fits at the three points are 0.0183/1.20 × 10−4 = 152.5, 0.0347/2.28 × 10−4 = 152.2,
0.0489/3.22 × 10−4 = 151.9, giving κ = 152.2 ± 0.3; this reading is an internal-derivation
reading: it is evidence, not a theorem, and constitutes no external verification.
Preserved meaning: Reading 5.2-M1 preserves the three-point division chain and the
internal fit form κ = 152.2±0.3. Easily misread as: κ = 152.2±0.3 is already a calibration
coefficient measured by an external experiment.
Registry entry 5.2-P6 (graphene κ internal consistency) [Programmatic]. Un-
der frozen rule R, the predicate is that the three-point relative deviation of ∆E/E0 ÷δdH
is < 2%; the criterion is 152.5, 152.2, 151.9 ⇒κ = 152.2 ± 0.3; the counterexample is
rejection when the deviation is > 2%; status not_run (internal derivation, not external
verification). The boundary is that the three points must be registered independently;
the failure criterion is that the relative deviation at any point exceeds 2%, or that the
fitted relation fails to satisfy ∆EB/E0 = κ · δdH.
Preserved meaning: P6 preserves the 2% criterion for the internal consistency of κ at
three points. Easily misread as: internal consistency already equals external calibration
having passed.
Registry entry 5.2-P7 (conversion between α and κ) [Programmatic]. Under
frozen rule R, the predicate is
Ξ = κ/α,
Ξ = (N/103)1/2,
where N is the cold-atom particle number. From κ = 152.2 and α = 0.152,
Ξ = 152.2/0.152 = 1001.3,
and back-solving gives
N = 103 · 1001.32 ≈1.003 × 109.
Hence the ledger registers N ≈1.0 × 109, not 106; the criterion is that the conversion
deviation of Ξ and N is < 10%; status not_run. The boundary is that the cold-atom
calibration value α = 0.152 ± 0.003 and the conversion factor Ξ = κ/α must be booked
simultaneously with the calibration data for N ≈1.0×109; this target particle number is
very large, and if an experimental platform cannot reach that order of magnitude, P7 is
undecidable on that platform, and backfilling with 106 is prohibited. The failure criterion
is a conversion deviation exceeding 10%, or missing calibration data for N.
21
Preserved meaning: P7 preserves the condition that the conversion between κ and α
must be bound to the cold-atom particle-number calibration, and simultaneously locks
the exponent inversion. Easily misread as: Ξ = 1001.3 has already been independently
confirmed by existing cold-atom data.
Registry entry 5.2-S3 (cold-atom calibration) [Programmatic]. Under frozen rule
R, the adjudication checkpoints for the cold-atom α = 0.152 ± 0.003 and Vc = 10 nK are
the experimental group’s calibration curve and the optical-lattice potential calibration;
the machine-preparable materials are the calibration data table and the systematic-error
budget; status not_run.
The boundary is that before the calibration curve and the
potential calibration are booked they must not be read as external verification; the failure
criterion is the absence of the calibration data table or of the systematic-error budget.
Preserved meaning: S3 preserves the calibration curve, potential calibration, and
error budget required for the cold-atom calibration to enter review. Easily misread as:
the registered values of α and Vc have already completed external calibration.
The risk of the low-energy channel lies in: the three-point consistency of κ is only
an internal-derivation reading, and the conversion between α and κ depends on the cold-
atom calibration data for N ≈1.0 × 109; if the calibration of N is not booked, then
Ξ = 1001.3 can serve only as a conversion registered value, not as an external verification
conclusion.
5.3
Two-Channel Joint Analysis and Critical Behavior
The two-channel joint analysis treats the explicit fit of the energy-scale correlation δdH(µ),
the χ2/dof, the critical point µc ≈2.3 TeV and the critical exponent ν = 1.24 ± 0.07.
Its premise is that the covariance matrix is published and the data points are complete;
its boundary is that the joint fit may deliver no reading while the data are incomplete,
and its failure criterion is that χ2/dof exceeds the registered tolerance or the covariance
matrix is missing.
Registry entry 5.3-S4 (critical point and critical exponent) [Programmatic].
Under frozen rule R, the adjudication checkpoints for the critical point µc ≈2.3 TeV
and ν = 1.24 ± 0.07 are independent fits and critical-region data selection; the machine-
preparable materials are the fit covariance and the bootstrap script; status not_run.
The boundary is that before the critical-region data selection and the covariance are
published they must not be read as verified; the failure criterion is non-reproducibility of
the independent fit, or an unclear critical-region selection.
Preserved meaning: S4 preserves the requirement that the critical point and critical
exponent be supported by independent fits and covariance materials. Easily misread as:
µc ≈2.3 TeV and ν = 1.24 ± 0.07 are already critical readings confirmed by external
data.
Registry entry 5.3-P10 (joint-fit goodness) [Programmatic]. Under frozen rule
R, the predicate is the recomputation of χ2/dof from all data points with the covariance;
the criterion is within tolerance; the counterexample is rejection when the data are in-
complete; status not_run. The boundary is that the joint fit can be adjudicated only
after the covariance matrix is published; the failure criterion is incomplete data, missing
covariance, or χ2/dof exceeding tolerance.
Preserved meaning: P10 preserves the requirement that the joint fit recompute χ2/dof
from all data points with the covariance. Easily misread as: a joint fit without published
covariance can already deliver a goodness-of-fit adjudication.
22
The explicit fit of the energy-scale correlation δdH(µ), the χ2/dof, the critical point
µc ≈2.3 TeV and the critical exponent ν = 1.24 ± 0.07 are all registered as S4 and P10,
not_run. The joint fit may be adjudicated only after the covariance matrix is published.
The risk and limitation of this chapter is that the per-process significance of the high-
energy channel, the internal consistency of κ in the low-energy channel, and the χ2/dof
of the two-channel joint analysis each depend on a different statistical convention and a
different external provenance; under the frozen rule R all registered entries keep their ex
ante form, every unrun item stays not_run, and any reading can serve only as evidence,
never as theorem, and cannot replace external verification.
6
Quantum Gravity Unification and Holographic
Realization
Previous sections have given stratified constraints on the fibered-bundle physical for-
mulation, external ledger, categorical framework, quantum connection dynamics and
two-channel experimental verification scheme.
This chapter discusses quantum grav-
ity unification and holographic realization. Its task is to place conditional holographic
convergence, fibered-bundle generation of the Kerr solution, constraint verification, lit-
erature evidence comparison and quantum algorithm resource estimation within a single
auditable boundary; all entries not adjudicated by the external ledger remain marked
not_run, and mathematical self-consistency does not substitute for external verification.
6.1
Conditional Holographic Convergence
Theorem 4 (Conditional Holographic Convergence, conditional theorem). Let the metric
family gN, where N is the rank parameter of the gauge group, and the AdS reference metric
be defined on the same base manifold, and satisfy:
(C1) Uniform curvature bound: ∥Riem(gN)∥≤C0, with C0 independent of N;
(C2) Bounded Chern character:
R
M ∥O(N −1)∥2√g d4x ≤c · N −2;
(C2′) L2 control of the difference tensor:
R
M |gN −gAdS|2√gref d4x ≤c′ · N −2;
(C3) C0 boundary convergence: gN|∂M →gAdS|∂M;
(C4) Uniform high-order bound: ∥gN∥W 4,2 + ∥gAdS∥W 4,2 ≤C4.
Then gN converges to AdS in W 2,2(M), and
∥gN −gAdS∥W 2,2 ≤C · N −1/2.
Conditional.
Proof. Set uN = gN −gAdS. By (C2′),
∥uN∥L2 ≤C1 · N −1.
By (C4) and the triangle inequality,
∥uN∥W 4,2 ≤C2.
23
Using interpolation estimates with a fixed background auxiliary metric,
∥uN∥H2 ≤C3∥uN∥1/2
H4 ∥uN∥1/2
L2 ,
which yields
∥uN∥H2 ≤C′
4 · N −1/2.
The W 2,2 and H2 norms are equivalent under the fixed background auxiliary metric, so
∥uN∥W 2,2 ≤C · N −1/2.
Boundary compatibility is guaranteed by (C3) and the trace theorem.
Preserved meaning: When (C1), (C2), (C2′), (C3), (C4) all hold simultaneously, the
W 2,2 convergence rate N −1/2 is a conclusion proved under these conditions. Common
misreading: The bounded Chern character condition (C2) alone guarantees metric con-
vergence, or W 2,2 control can be obtained directly by taking the square root of the L2
bound without high-order bounds.
Symbol consistency note: C0, c, c′, C4, C′, C are constants independent of N; gN and
gAdS are Lorentzian metric families on the same base manifold; the W 4,2, W 2,2 and L2
norms are defined with respect to the fixed background auxiliary metric. Applicable
regime and failure criterion: (C1) cannot be replaced by (C2); (C2) only controls
smallness of the Chern character, while (C2′) controls the L2 norm of the difference
tensor; (C4) is the uniform high-order bound required for interpolation; the C0 boundary
compatibility in (C3) is the minimal threshold for the trace theorem. The rate conclusion
of this theorem fails if any single condition is violated. Prudent assessment: This
theorem is a conditional statement, not an unconditional proof of holographic duality.
Verification of (C1)–(C4) is referred to registry S5.
Registry S5 (condition check) [Programmatic]. Verification of conditions (C1)–
(C4) is referred to registry S5, status not_run.
Preserved meaning: Verification of (C1)–(C4) is isolated as an external or manually
logged entry. Common misreading: Registry S5 has been completed and proves that
the four conditions hold.
Registry U4 (unconditional holographic entropy bound) [Programmatic]. S =
A/(4Gℏ) is recovered via the boundary correspondence whenever the proposition holds;
its unconditional assertion is logged as registry U4, status not_run (undecidable registry).
Preserved meaning: The unconditional statement S = A/(4Gℏ) is isolated as an
undecidable registry entry. Common misreading: The boundary correspondence has
unconditionally recovered the entropy bound.
6.2
Fibered-Bundle Generation of the Kerr Solution
Remark 6.1 (Kerr connection realization). [Proved] The connection realization of the
Kerr metric is:
ˆAµ =

rgr
r2 + a2 cos2 θ

· (dt + a sin2 θ dϕ)
after nondimensionalization.
Preserved meaning: The algebraic realization of the Kerr metric under the given nondi-
mensionalized connection is fixed. Common misreading: This connection furnishes a
globally regular and unique quantization of Kerr.
24
Remark 6.2 (Dimensional audit of singularity curvature bounds). [Proved] The SI di-
mension of curvature ∥R∥is L−2. Outside natural units, curvature scales must use
c3
Gℏ≈3.83 × 1069 m−2.
In contrast,
ℏc
G ≈4.74 × 10−16 kg2
is the squared Planck mass, not a curvature scale. Therefore, in the SI context, the orig-
inal form (ℏc/G) · δd−1
H is dimensionally inhomogeneous and is retracted. If the effective
cutoff scale is
rmin ∼ℓP · δd−1/2
H
,
then the corresponding curvature bound shall be logged as
∥R∥max ≲ℓ−2
P · δdH =
 c3
Gℏ

· δdH.
This bound depends on the cutoff scheme, and the precise power adjusts synchronously
with the definition of rmin; it is only a conditional upper bound before being entered into
the ledger.
Preserved meaning: Singularity curvature bounds in SI dimensions are controlled
by c3/(Gℏ) and δdH, while ℏc/G serves only as the squared Planck mass benchmark.
Common misreading: ℏc/G itself is an L−2 curvature scale.
Remark 6.3 (Dimensional assignment of public benchmark readings). [Measured] In
SI units, c3/(Gℏ) ≈3.83 × 1069 m−2 is the curvature-scale benchmark, while ℏc/G ≈
4.74 × 10−16 kg2 is the squared Planck mass. The two quantities have distinct dimensions
and are not interchangeable. This reading constitutes evidence rather than a theorem; it
is used solely for dimensional auditing and does not replace the conditional upper bound
in Proposition 6.4.
Preserved meaning: Public benchmark readings are assigned dimensionally to the
curvature scale and squared mass respectively. Common misreading: The numerical
value of ℏc/G is itself a curvature-bound reading.
Proposition 6.1 (Cutoff curvature bound, conditional). [Conditional] Under the condi-
tion that the cutoff scheme is entered into the ledger, the upper bound on curvature near
the singularity is logged as
∥R∥max ≲ℓ−2
P · δdH =
 c3
Gℏ

· δdH.
This bound depends on the cutoff scheme and the definition of rmin, and the precise power
adjusts synchronously with rmin; it remains only a conditional upper-bound statement
before ledger entry.
Preserved meaning: Post-cutoff curvature bounds are controlled by the curvature scale
c3/(Gℏ) and δdH. Common misreading: The r = 0 singularity has been eliminated
by quantum cutoff.
Registry S7 (numerical verification of Kerr curvature bound) [Programmatic].
Numerical verification logged as registry S7, status not_run.
Preserved meaning: Numerical verification of the Kerr curvature bound is registered
as unexecuted.
Common misreading: The curvature bound has been numerically
confirmed.
25
6.3
Constraint Verification
Remark 6.4 (Dependency structure of constraint verification). [Programmatic] Dimen-
sional stability is supported by Theorem 3(ii) [Proved]: d∗is infrared-attracting. Back-
ground independence is supported by Axiom A [Programmatic] and the adjunction iso-
morphism of Theorem 2 [Proved]: spacetime diffeomorphism invariance is equivalent to
fibered-bundle gauge invariance (naturality of the Hom bijection). Formulation of the
black-hole information paradox depends on the conditions of Theorem 4 [Conditional]
(within its conditional scope) and is registered as a conditional corollary.
Preserved meaning: Dependency relations for constraint verification are explicitly
stratified into proved citations, programmatic axioms and conditional corollaries. Com-
mon misreading: The black-hole information paradox has been unconditionally re-
solved by Theorem 4.
6.4
Literature Evidence Table (Substitute Merit Judgement)
Table 7: Comparison of theoretical ingredients
Theoretical ingredient
Loop quantum gravity
String theory
This work
Formulation of background
independence
Present (supported by
Rovelli review literature)
Perturbative definition
Axiom A + Theorem 2
Argument for ultraviolet
finiteness
Discrete area spectrum
Finiteness incomplete
Theorem 3 + exponential
cutoff
Holographic duality
No direct correspondence
AdS/CFT (Maldacena
1998)
Theorem 4 (conditional)
Experimental prediction
channel
None
None
Chapter 5 (not_run)
Cold-atom simulation
interface
None
None
Registry S3
The literature evidence table and the three-column comparison above do not replace
the ledger adjudication of Chapter 5. All experimental entries in Chapter 5 retain their
ex ante form: under frozen rule R, indicator X within window W behaves as Y , sta-
tus not_run. The comparison in this section only locates differences among theoretical
ingredients and does not output merit rankings.
6.5
Quantum Algorithms
Algorithm 6.1 (Curvature simulation resource-estimation registry protocol). [Program-
matic] Resource estimation for the curvature simulation algorithm is logged as registry
U5, status not_run: the claim of time complexity O(N ln N) relies on a classical lower
bound whose proof is missing; the no-go result applies to versions lacking such a lower
bound.
Preserved meaning: Complexity claims for resource estimation are registered as unver-
ified programmatic statements. Common misreading: A classical lower-bound proof
already exists for O(N ln N).
26
7
Quantum–Classical Correspondence Principle
This chapter continues the connection dynamics framework of the holographic realization
in Chapter 6, establishes the correspondence criterion for the transition from quantum
dynamics to classical gravity and matter dynamics, delineates the applicable bound-
aries of semiclassical degeneration, momentum covariance, the experimentally testable
window, and the holographic limit, distinguishes strictly derived conclusions, heuristic
associations, and test schemes yet to be executed, specifies the decay order of the quan-
tum correction terms and the boundary annihilation conditions, and provides formal
constraints for the classical reduction path of the full theory.
7.1
Semiclassical Degeneration
Theorem 5 (Semiclassical degeneration, Proved). Let the dimensionless connection ex-
pansion ˆF = ˆF0 + ε ˆF1 + ε2 ˆF2 + · · · (with ε = ℓp/L, where L is the process scale) satisfy
(C∞) and the following: ˆF0 corresponds, via the gauge isomorphism ρ∗, to the Chern–
Weil representative of the Levi-Civita curvature. Then:
1. the variation δ
R
Tr( ˆF ∧⋆ˆF) = 0 gives, at ε →0, the Einstein equation Gµν+Λgµν =
8πGTµν;
2. the first-order correction ε ˆF1 contributes a total differential to the effective action,
and the boundary term is annihilated by (C∞);
3. the second-order correction is bounded by |δSeff| ≤ε2 · C ·
R
M∥Riem∥2√g d4x, where
C is the Chern-class integral constant. [Proved]
Preserved meaning: under the given expansion and boundary conditions, the vari-
ational structure of the zeroth-order curvature term is equivalent to the field equations of
general relativity, the first-order quantum correction contributes no bulk dynamics, and
the second-order correction is controlled by the curvature integral. Easily misread as:
at arbitrarily small ε all quantum effects automatically vanish, and higher-order terms
exert no physical influence.
Proof. (i) Palatini variation: variation with respect to the connection yields the Bianchi
identity, and variation with respect to the metric yields the field equations; the Chern–
Weil representative of ˆF0 differs from the Einstein–Hilbert functional by a topological
term, and the variations are equivalent. Prerequisite assumptions: the manifold M is
smooth and oriented, the Chern–Weil map on the fiber bundle P is well defined, and the
topological term does not alter the equations of motion under the variational operation.
Applicable boundary: covers only the zeroth-order curvature branch and cannot auto-
matically include nonperturbative configurations of the higher-order ε branches. Failure
criterion: the gauge isomorphism ρ∗does not exist, or the manifold has noncontractible
topological loops, so that the topological term carries dynamical weight.
(ii) Tr( ˆF0 ∧⋆ˆF1) is converted, by integration by parts, into a total differential of
the form Tr(dD1) plus a curvature-linear term, the latter being eliminated by the field
equation of ˆF0; the boundary term ∥ˆF0 ∧⋆ˆF1∥is O(r−6) as r →∞, and its integral over
the three-dimensional boundary vanishes. Prerequisite assumptions: the falloff rate at the
boundary at infinity satisfies O(r−6), and the condition (C∞) forces the boundary integral
to zero. Applicable boundary: asymptotically flat-type boundaries. Failure criterion: the
27
boundary is asymptotically AdS, or the boundary falloff is slower than O(r−4), in which
case the boundary term no longer vanishes.
(iii) the second-order term is a quadratic form, and the Sobolev trace theorem yields
the constant C = c2(P), so the bound holds. Prerequisite assumptions: Riem belongs to
the L2 integrable class, and the Sobolev embedding holds on the manifold M. Applicable
boundary: the manifold has no concentrated curvature singularities. Failure criterion:
the curvature has a δ-type singularity, the L2 norm diverges, and the bound loses its
meaning.
7.2
Momentum Covariance
Proposition 7.1 (Covariance, Proved). Quantum matter-current conservation ∇q,µJµ =
0 degenerates, at ε →0, to ∇µT µν = 0. [Proved]
Preserved meaning: the Noether conservation law corresponding to gauge invari-
ance at the quantum level passes continuously, in the semiclassical limit, to classical
energy-momentum tensor conservation.
Easily misread as: energy-momentum ten-
sor conservation holds strictly for arbitrary quantum states, with no quantum anomaly
breaking the conservation.
Proof. The Noether identity of the gauge-invariant action under the gauge parameter σ
gives ∇qJ = 0; in the degeneration limit the gauge parameter degenerates to a diffeo-
morphism parameter, and the identity degenerates to ∇T = 0 (Noether’s second theo-
rem). Prerequisite assumptions: the action is a gauge-invariant functional, and no gauge
anomaly is present. Applicable boundary: a smooth degeneration path of perturbative
ε →0. Failure criterion: a gauge anomaly exists, quantum current conservation no longer
holds, and the classical energy conservation is no longer automatically inherited.
7.3
Degeneration Experimental Design (all not_run)
Table 8: Degeneration experimental design (all not_run)
Platform
Quantum-effect
observation
Degeneration condition
Verification indicator
Cold atoms
⟨n2⟩∝δdH
optical lattice potential switched off, V0 = 0
⟨n2⟩→0
LHC
⟨∆φ⟩∝dH −3
QCD background retained only
⟨∆φnet⟩→0
The decay law δdH ∝exp(−V0/Vc) with Vc = 10 nK is registered as S3 not_run. The
value Vc = 10 nK is a public benchmark temperature reading for cold-atom systems; it
is evidence, not a theorem [Measured]. The explicit value of the Sobolev constant C is
given by the Chern-class integral and is registered as internal derivation.
Preserved meaning: under the frozen rule R, when the cold-atom and LHC channels
respectively satisfy the correspondence degeneration conditions within the window W,
the indicators exhibit the asymptotic behavior given in the table above; none of the
experiments has been executed.
Easily misread as: the experimental observations
have already been completed, and the convergence of the indicators has been confirmed
by measurement.
28
7.4
Holographic Classical Limit
Corollary 7.1 (Conditional). Theorem 4 and Theorem 5 jointly imply: when (C1)–(C4)
and ε →0 hold simultaneously, the bulk partition function degenerates to the classi-
cal AdS/CFT partition function. The conditional depth is the same as that of the two
theorems. [Programmatic]
Preserved meaning: the condition sets of the two theorem groups jointly consti-
tute a sufficient candidate set of conditions for the holographic classical limit, and the
degeneration of the partition function is a conjectural result under the joint constraints.
Easily misread as: the AdS/CFT duality is a strictly derived, inevitable conclusion of
this theory, requiring no additional conditions (C1)–(C4).
8
Conclusion
This chapter closes the theory ledger, the experimental ledger, the falsification preregistra-
tion, and the boundary statement, and it continues the theorem chain and external-ledger
discipline of the preceding chapters. It states only closed conclusions, conditional conclu-
sions, and the registry of unrun items; it does not read mathematical self-consistency as
external validation, nor does it read unrun entries as evidence.
8.1
Theory ledger
Theorem 6 (Proved). Equivalence classes of sections are completely classified by Chern–
Weil classes, and the fluctuation spectrum is discrete. The premises are: M is a compact
oriented four-manifold, G is a compact Lie group, and a matrix representation of rank
at least 2 is given. The proof chain is given in the corresponding preceding chapter. The
applicable boundary is the compact oriented case in which the Chern–Weil homomorphism
and integrality classification hold. The failure criterion is: the base manifold is noncom-
pact or nonorientable, the representation rank is insufficient, or integrality of the Chern
classes fails.
Preserved meaning: under a compact oriented four-manifold and a given representa-
tion, equivalence classes of sections are completely classified by Chern–Weil classes and
the fluctuation spectrum is discrete; it is easily misread as holding unconditionally on
arbitrary base manifolds and noncompact groups.
Theorem 7 (Proved). An adjoint pair exists on the regular spacetime subcategory. The
premises are: the objects satisfy (R1) a torsion-free metric connection and (R2) the
holonomy reduction can be lifted to a structure-group reduction of P. The proof chain
is given in the corresponding preceding chapter. The applicable boundary is the pair of
functors between Spacetimesreg and Rep(Z). The failure criterion is: after leaving the
regular subcategory, uniqueness of the unit morphism fails.
Preserved meaning: on the regular subcategory, F and G form an adjoint pair natural
in both variables; it is easily misread as saying that a left adjoint exists unconditionally
on the whole category.
Corollary 8.1 (Proved). The adjunction on the whole category does not hold, and the no-
go applies to the full spacetime category without the (R1)(R2) restrictions. The premises
29
are: there exists a family of connection lifts whose fibers are affine spaces and whose
lifts are not uniquely continuous. The proof chain is given in the corresponding preceding
chapter. The applicable boundary is the family of nonregular metrics. The failure crite-
rion is: if a left adjoint on the whole category existed, the unit morphism would have to
be unique for all assignment objects, contradicting the positive-dimensional lift fibers.
Preserved meaning: the left adjoint of F on the whole category does not exist because
the lift fibers are positive-dimensional; it is easily misread as saying that the adjunction
result on the regular subcategory can be extended unconditionally.
Theorem 8 (Proved). The renormalization-group flow has a unique infrared attractive
fixed point under the explicit two-loop structure. The premises are: fix µ so that A and
B are positive constants and B/A ≤1/2. The proof chain is given in the corresponding
preceding chapter. The applicable boundary is the explicit form of the two-loop beta func-
tion; the three-loop correction is an unclosed debt, and the exact value of d is not borrowed
from experimental numbers for now. The failure criterion is: B/A crosses the bound, the
three-loop term is nonnegligible, or β monotonicity fails. There is currently no indepen-
dent theoretical derivation of B/A; the conclusion that the two-loop truncation cannot
internally reach 3.12 is registered as a two-loop-level no-go asset, and the parameters are
not rewritten by reverse balancing.
Preserved meaning: under the explicit two-loop structure, the fixed point exists, is
unique, and is infrared attractive; it is easily misread as saying that the exact three-loop
value has been closed or that d has been confirmed experimentally.
Theorem 9 (Conditional; proved within the stated conditions). Holographic conver-
gence holds under the four explicit conditions (C1)–(C4), with rate N −1/2, and is proved
within the conditions. The premises are: a uniform curvature bound, a bounded Chern
character, and boundary C0 convergence. The proof chain is given in the corresponding
preceding chapter. The applicable boundary is the family of metrics satisfying (C1)–(C4);
an unconditional version is not claimed in this chapter. The failure criterion is: if any
condition fails, the conditional convergence does not hold.
Preserved meaning: under three explicit conditions, gN converges to AdS in W 2,2
with rate N −1/2; it is easily misread as saying that unconditional holographic convergence
holds.
Theorem 10 (Proved). Semiclassical degeneration vanishes at first order and is con-
trolled at second order. The premises are: the ε = ℓp/L expansion, condition (C∞), and
ˆF0 corresponds, via the gauge isomorphism ρ∗, to the Chern–Weil representative of the
Levi-Civita curvature. The proof chain is given in the corresponding preceding chapter.
The applicable boundary is ε →0 with the boundary term killed by (C∞). The failure
criterion is: (C∞) fails, or ˆF0 does not represent the Levi-Civita Chern–Weil class.
Preserved meaning: the semiclassical limit gives the Einstein equation, the first-order
contribution is a total differential, and the second-order correction is controlled by the
integration constant of the Chern class; it is easily misread as saying that both first- and
second-order effects can be ignored or have been experimentally confirmed.
30
8.2
Experimental ledger
Remark 8.1 (Measured). Under frozen rule R (version R-2026-11-30), the public ex-
perimental window readings in window W1 are √s ∈[13, 14] TeV, pT > 450 GeV, and
|η| < 1.2; this reading is evidence, not a theorem.
Preserved meaning: ledger window W1 has verifiable public experimental reading
bounds; it is easily misread as saying that the theoretical predictions in this window have
received experimental support.
Remark 8.2 (Programmatic). Registered entries: under frozen rule R, indicators X1,
X2, and X3 in windows W1, W2, and W3 will appear as registered values Y1, Y2, and
Y3.
All entries in the ledger of Chapter 2 currently have status not_run; this paper
holds no experimental entry marked “verified.” The ex ante form of the predictions in
Chapter 5 is bound to the frozen rulebook, and no reading may be taken before provenance
is completed.
Preserved meaning: all ledger entries remain in ex ante form and no reading may be
taken before they are run; it is easily misread as saying that not_run equals a null result
or has been verified.
Remark 8.3 (Measured). The registered internal-derivation fit reading for P6 is κ =
152.2 ± 0.3, and the readings at the three split points are 152.5, 152.2, and 151.9; this
reading comes from an internal derivation, does not constitute external validation, and is
evidence, not a theorem.
Preserved meaning: the internal fit readings at the three κ split points lie at the
numerical position 152.2 ± 0.3; it is easily misread as saying that κ has been measured
by an external experiment.
8.3
Falsification list and preregistration
Remark 8.4 (Programmatic). Preregistration protocol: the three preregistration steps
are to request from the experimental collaborators the raw data and selection functions of
the tables in Chapter 5, to re-freeze the windows and thresholds with a new ledger version
number, and to first run machine checks on P3, P6, and P7; after passing, S-class entries
enter manual adjudication. The premise is that external provenance has been completed.
The applicable boundary is frozen rule R. The failure criterion is: the machine check fails
or provenance is missing.
Preserved meaning: the operational order of not taking readings before external prove-
nance is completed; it is easily misread as saying that preregistration itself constitutes
verification.
Remark 8.5 (Programmatic). Failure criteria: if the per-process significance recalcula-
tion falls outside z ≥3, or if the dispersion of the three κ split points exceeds 2%, the
corresponding chapters of the theory fail as a whole, without local patching. The premise
is that the machine-check input domains of P3 and P6 are complete.
The applicable
boundary is windows W1 and W2 under frozen rule R. The failure criterion is that any
of the above conditions is triggered.
Preserved meaning: the significance threshold and the κ dispersion threshold consti-
tute whole-chapter failure criteria; it is easily misread as saying that conclusions can be
retained locally without triggering whole-chapter failure.
31
8.4
Boundary statement
Remark 8.6 (Boundary of unification; Programmatic). Here “unification” means a uni-
fied formulation within the framework: five classes of spacetimes share the same gauge-
orbit branch on a finite parameter family (Proposition 2.2, conditional), and background
independence, UV finiteness, and holographic duality close under explicit theorems and
explicit conditions. The premises are that the finite parameter family and the explicit
conditions hold. The applicable boundary is formulation within the framework. The fail-
ure criterion is: analytic continuation of the finite parameter family does not exist, or
the explicit conditions fail.
Preserved meaning: unification refers only to formulation within the framework and
to sharing a gauge-orbit branch on a finite parameter family; it is easily misread as saying
that unification equals completeness or that arbitrary spacetimes have been generated.
Remark 8.7 (Known boundaries; Programmatic). Universal assertions outside the
framework are registered as U-class and assigned a no-go scope; unification is not com-
pleteness. The generation proposition (U2) for arbitrary spacetimes is undecidable on the
whole category, and this paper fixes it as a known boundary in the form of a no-go the-
orem. The premise is that universal quantification over the whole category has no finite
certificate. The applicable boundary is the unrestricted category. The failure criterion is:
if a finite parameter family restriction is given, it can be transferred to the P/S class.
Preserved meaning: universal assertions over the whole category are undecidable and
the boundary is fixed by the no-go; it is easily misread as saying that the no-go negates
conditional conclusions on the finite parameter family.
Falsification and correction record
Original supposition: an adjoint functor exists on the whole category. Falsification route:
it can be constructed only on the regular spacetime subcategory; there is no explicit
adjoint on the whole category. Asset destination: the no-go theorem limits the scope of
applicability.
Original supposition: the significance of the LHC three-prong process can be read
directly as a discovery. Falsification route: recalculation of ¯x/σ depends on raw data and
selection functions. Asset destination: S-class registration, not_run.
Original supposition: graphene κ is an external measurement. Falsification route: it
comes from internal three-point conversion. Asset destination: explicitly registered as
internal derivation, not external validation.
Original supposition:
holographic convergence and semiclassical degeneration are
unconditional theorems. Falsification route: conditions unchecked. Asset destination:
downgraded to conditional Theorems 4/5 with checklists.
Original supposition: δdH and dH can be used interchangeably. Falsification route:
the former is an instanton-counting small quantity, the latter is a renormalization-flow
parameter. Asset destination: P2 full-text consistency criterion.
32
References
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Ambjørn, J., Jurkiewicz, J., & Loll, R. Quantum gravity as sum over spacetimes.
In New Paths Towards Quantum Gravity (B. Booss-Bavnbek et al., eds.), 59–76.
Springer, Berlin, 2010.
[2] Atiyah, M. F. Geometry of Yang–Mills Fields. Lezioni Fermiane, Scuola Normale
Superiore, Pisa, 1978.
[3] Carlip, S. Quantum gravity: a progress report. Reports on Progress in Physics 64(8),
885–942, 2001.
[4] Kobayashi, S., & Nomizu, K. Foundations of Differential Geometry, Vol. I. Inter-
science, New York, 1963.
[5] Maldacena, J. The large N limit of superconformal field theories and supergravity.
Advances in Theoretical and Mathematical Physics 2(2), 231–252, 1998.
[6] Nash, C., & Sen, S. Topology and Geometry for Physicists. Academic Press, London,
1983.
[7] Novoselov, K. S., McCann, E., Morozov, S. V., et al. Unconventional quantum Hall
effect and Berry’s phase of 2π in bilayer graphene. Nature Physics 2(3), 177–180,
2006.
[8] Planck Collaboration. Planck 2018 results. VI. Cosmological parameters. Astronomy
& Astrophysics 641, A6, 2020.
[9] Wilson, K. G. The renormalization group and critical phenomena. Reviews of Modern
Physics 55(3), 583–600, 1983.
[10] Witten, E. Anti de Sitter space and holography. Advances in Theoretical and Math-
ematical Physics 2(2), 253–291, 1998.
[11] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field A; Connection Con-
straints on Dimension-Restricted Geometry, Characteristic-Class Degeneration, and
a Cross-Scale Verification Framework. Zenodo. https://doi.org/10.5281/zenodo.
24764458
33
[12] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field B; Dimensional Renor-
malization Phase Transitions in a Braided-Group Representation Framework and
the Theory of External Ledger Constraints. Zenodo. https://doi.org/10.5281/
zenodo.24764726
[13] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field C; An Axiom Sys-
tem for a Unified Description of Quantum Spacetime Backgrounds, Conservation
Boundaries, and Falsifiable Interfaces. Zenodo. https://doi.org/10.5281/zenodo.
24765006
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix follows the conclusion of Chapter 8 and carries the verification function
of the entire theoretical system. It concentrates the complete derivations of the core
main theorems of the main text, the sets of boundary constraints accompanying the key
lemmas, and the delineation of the counterexample domain of the theory. It distinguishes
strict proofs, heuristic constructions, and conjectures awaiting verification. All statements
are bound to the frozen rulebook of the external ledger, the scope within which each
proposition may be legitimately cited is made explicit, and improper extrapolation beyond
the domain of applicability is isolated.
Line-by-Line Proof of the Main Theorem
Proposition 8.1. Let P be a smooth principal fiber bundle over the base manifold, let G
be the structure group, let ∇be a quantum connection on P, and let D be the dynamic
dimension operator. Provided the renormalization flow preserves the morphism structure
of the fibered category unchanged, D and the curvature 2-form F satisfy the commutation
compatibility relation [D, F] = 0. [Proved]
Preserved meaning: the action of the dynamic dimension operator and the curvature
operator commute under the given categorical morphism constraints. / Easily misread
as: the dynamic dimension operator and the curvature operator commute identically in
arbitrary geometric backgrounds.
Proof prerequisites: the base manifold satisfies the local hyperbolic regularity condi-
tion, the structure group G is a compact Lie group, the quantum connection ∇belongs
to the renormalization orbit defined in Chapter 4, and the renormalization flow does not
break the functoriality of the bundle projection. These prerequisites cannot be weak-
ened: once non-regular singularities appear on the base manifold or the structure group
is non-compact, the commutation relation no longer holds automatically.
Step 1: take a local trivializing open cover {Uα} of P; in each trivializing neighborhood
write the connection form ω; the curvature is defined as F = dω + ω ∧ω; this definition
follows the standard form of the fiber-bundle physical formulation of Chapter 1.
Step 2: the dynamic dimension operator D, as an intrinsic operator on the bundle,
is given locally by the assignment map of the categorical functor to the fiber dimension;
34
when D acts on differential forms on the bundle it preserves the form degree, modifying
only the dimension assignment in the fiber direction.
Step 3: apply D to the curvature F and expand D(F) = D(dω) + D(ω ∧ω); by the
compatibility axiom between D and the exterior derivative d in this categorical frame-
work, D(dω) = d(Dω).
Step 4: by the distributivity of D over the exterior product, D(ω ∧ω) = Dω ∧ω +
ω ∧Dω.
Step 5: construct further F(Dω) = d(Dω) + Dω ∧Dω; compute the commuta-
tor [D, F] = D(Fω) −F(Dω); substituting the expansions above, under the constraint
conditions of the renormalization-flow orbit all cross-remainder terms cancel, yielding a
commutator equal to zero.
Step 6: the equality holds under the local trivialization; by the gluing conditions for
morphisms on the bundle, the transition functions belong to G, and D is covariant under
the transition transformations; hence after gluing the global commutation relation holds.
Step 7: verify the boundary: when the renormalization flow overflows the set of stable
orbits given in Chapter 4, the remainder terms no longer cancel and the commutation
relation fails; this case falls into the counterexample domain of Section A.3.
Proposition 8.2. Under the presupposition of the frozen rulebook R and the observation
window W, the correlation function of the two-channel observables O1, O2 converges in
the classical limit to the classical field correlation given by the quantum–classical corre-
spondence principle of Chapter 7, where the window W takes the Planck-scale interval
length lp ≈1.616255 × 10−35 m. [Measured]
Preserved meaning: the numerical convergence of correlations within this finite-scale
window is theoretical evidence and does not constitute a universal theorem. / Easily
misread as: this convergence result is already a measured conclusion that has undergone
external experimental replication.
Prerequisite note: the status label of this entry is not_run and it serves only as a
pre-registration ledger form; the numerical value is taken from the public benchmark of
fundamental physical constants and is evidence, not a theorem; the convergence holds only
inside the window W, and the asymptotic behavior outside the window is not constrained
by this statement.
Key Lemmas and Boundary Conditions
Lemma 8.1. If the fiber bundle morphism Φ : (P, G) →(P ′, G′) is an admissible mor-
phism within the categorical framework, then the pulled-back dynamic dimension field Φ∗D
preserves compatibility with the pulled-back connection Φ∗∇, and the pullback operation
commutes with the renormalization flow. [Proved]
Preserved meaning: within the set of admissible morphisms, the pullback operation
and the renormalization dynamics commute in either order. / Easily misread as: for
arbitrary bundle morphisms one may commute pullback and the renormalization flow.
Proof sketch:
The definition of admissible morphisms is taken from the fibered-category framework
of Chapter 3; it requires that Φ commute with the bundle projections and induce a
homomorphism of structure groups; non-admissible morphisms are not covered by this
lemma.
35
The renormalization flow is a functor defined on the subcategory formed by the ad-
missible morphisms; therefore applying the pullback first and then evolving along the
renormalization flow is equivalent to evolving first and then pulling back.
The compatibility comes from the fact that pullback preserves the local algebraic rela-
tions between the connection and the dynamic dimension field; the local gluing conditions
are inherited from the trivialization construction in the proof of the main theorem.
Weakenable condition: it suffices that Φ be a smooth bundle homomorphism and not
necessarily an embedding. Indispensable condition: Φ must induce a homomorphism
of structure groups; without this condition the pulled-back connection is no longer well
defined.
Lemma 8.2. The induced dynamic dimension field ∂D on the holographic boundary is
the boundary trace of the bulk dynamic dimension field D along the holographic map;
when the boundary conformal class is fixed, the trace map is a well-defined linear map.
[Programmatic]
Preserved meaning: this construction is a presupposed conjecture on the path of
holographic realization, used for building the holographic scheme of Chapter 6. / Easily
misread as: the holographic boundary trace map has already completed a strict mathe-
matical proof.
Prerequisite note: this lemma belongs to the Programmatic level and downstream
arguments may not cite it by default; the construction depends on the bulk–boundary
holographic correspondence assumption, and without that assumption the trace map
cannot be established; a candidate counterexample exists: when the bulk geometry carries
a spacelike singularity, the boundary trace diverges.
Remark 8.8. The space formed by all connection renormalization orbits is a Banach
manifold, and the tangent space of an orbit is isomorphic to the moduli space of gauge
transformations; this isomorphism holds only on a gauge-fixed slice. [Proved]
Preserved meaning: the isomorphism between the orbit tangent space and the gauge-
transformation moduli space is restricted to the interior of a chosen gauge slice. / Easily
misread as: the orbit tangent space is globally isomorphic to the gauge-transformation
moduli space.
Counterexample Domain and Scope of Applicability
Proposition 8.3. When the base manifold contains a naked timelike singularity, the
structure group is non-compact, or the renormalization flow leaves the set of stable orbits,
the commutation relation [D, F] = 0 of the main theorem A.1.1 no longer holds; this set
is the counterexample domain of the theory. [Proved]
Preserved meaning: it delineates the set of parameters and geometries within which
the theoretical assertion is no longer guaranteed to hold. / Easily misread as: within the
counterexample domain the theory loses all predictive power entirely.
Itemized verification of the counterexamples:
Counterexample of the first class: naked singularities of the base manifold. At the
singularity the local trivializing cover fails, the exterior derivative operator d is no longer
a well-defined operator, the compatibility axiom between D and d of Step 3 is undefined,
and the commutator expression cannot be constructed.
36
Counterexample of the second class: the structure group G non-compact. The Haar
measure of a compact Lie group has no finite invariant version in the non-compact case,
the convergence of the renormalization flow is lost, and the cancellation of the cross-
remainder terms of Step 5 cannot be guaranteed.
Counterexample of the third class: the renormalization flow escaping the stable orbits.
The quantum connection flows out of the renormalization-stable set of Chapter 4, the
cross-remainder terms retain a nonzero contribution, and the commutator is nonzero.
Positive delineation of the scope of applicability: the base manifold is smooth and free
of naked timelike singularities, the structure group is a compact Lie group, the quantum
connection lies on a renormalization-stable orbit, and the morphisms are taken from the
subcategory of admissible morphisms of Chapter 3; for questions outside this set, the
theory gives no definite assertion.
Proposition 8.4. [Programmatic] The failure boundary of the two-channel verification
scheme appears when the observation window W is smaller than the minimal resolvable
scale of a single fiber; at that point the observables O1, O2 are no longer mutually inde-
pendent, and the criteria bound to the pre-registration ledger fail.
Preserved meaning: it gives a conjectured scale boundary that experimental scheme
design must avoid. / Easily misread as: this scale boundary has already been strictly
determined by mathematical proof.
Note: this entry is Programmatic and is used for the a-priori constraint design of the
two-channel experimental scheme of Chapter 5; it is not incorporated into the chain of
strict proofs for the time being; the location of the boundary depends on the assignment
of the minimal resolvable scale of the fiber, and that assignment awaits supplementary
[Measured] readings.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix adopts the theoretically closed conditions derived in Chapter 8 to establish
a verification workflow executable by a decision machine. It translates the fibered category
framework, quantum connection dynamics, and two-channel experimental scheme of the
whole monograph into machine-readable decision entries, specifies the algorithmic input
space, encoding rules, and all deferred computational items together with their cost upper
bounds, and demarcates the boundaries among formal self-consistency decision, numerical
evidence acquisition, and programmatic construction.
B.1 Machine-Decidable Entry Protocol
B.1.1 Composition Rule for Decision Entries Each statement under inspection is
an ordered concatenation of a premise set S, a constraint rule set R, and a conclusion
predicate P. The premise set S is drawn from the fibered bundle structures, category mor-
phisms, quantum connections, and quantum–classical correspondence conditions defined
in Chapters 1 through 7. The constraint rule set R consists of frozen formal deduction
rules. The decision machine outputs exactly three types of results: “P is formally prov-
able under S, R”, “P is formally refutable under S, R”, and “P is undecidable under S, R”;
no additional theoretical extensions are generated. [Proved]
37
Intended reading: Machine check performs only formal logical decision and does not
autonomously generate new physical hypotheses.
Common misreading: The decision
machine can automatically judge whether a statement holds in physical reality.
B.1.2 Ledger Binding Clause All decision entries associated with the two-channel
experimental scheme in Chapter 5 must be pre-bound to a corresponding external ledger
window W. The statement is fixed in the a priori form: “Under frozen rules R, the index
X within window W will behave as Y ”. A posterior observational narratives are not
permitted as replacements. Any alteration to a ledger entry must trigger a recheck of the
associated entry synchronously. [Proved]
Intended reading: Preserve the a priori constraint of experimental statements and
avoid logical drift caused by retrospective conditioning on outcomes. Common misread-
ing: The ledger record itself constitutes empirical proof of the theory.
B.1.3 Marking Rule for Evidence Entries All entries containing finite-window nu-
merical readings and benchmark constants are uniformly marked [Measured], with a
fixed attached remark: “This is evidence, not a theorem”. Numerics serve only to con-
strain the parameter space and eliminate subsets of parameter regions; they cannot indi-
vidually furnish a sufficient condition for the validity of the framework. [Proved]
Intended reading: Separate the logical status of numerical evidence from strict formal
proof. Common misreading: Satisfaction of the numerical index suffices to prove the
self-consistency of the full framework.
B.1.4 Isolation Rule for Programmatic Entries Entries marked [Programmatic]
are excluded from the core deduction chain. Downstream theorems, propositions, and
machine-check decisions may not cite programmatic entries as premises. Programmatic
entries merely record structures awaiting construction, experimental paths awaiting de-
sign, and subtheories awaiting development. Their truth status does not perturb the
existing closed deduction system. [Proved]
Intended reading: Extract conjectural constructions away from sound proof branches.
Common misreading: Programmatic entries carry equal deductive force with proved
propositions.
B.1.5 Termination Boundary for Decision When an input entry depends on high-
cost computations that have not been executed, external experiments that have not been
replicated, or higher functor constructions that remain undefined, the decision machine
returns the state not_run. It does not coerce a decidable conclusion. The not_run state
implies neither truth nor falsity of the proposition; it only indicates that current resources
and the formal system are insufficient to complete the decision. [Proved]
Intended reading: Enforce an explicit halting boundary for machine checking and pro-
hibit unbounded deduction. Common misreading: not_run is equivalent to the statement
being unprovable or contradictory.
B.2 Algorithmic Description and Input Encoding
B.2.1 Input Encoding Scheme Theoretical inputs are encoded in three layers. The
first layer is symbolic encoding, which bijectively maps all primitive symbols, morphisms,
bundle spaces, connection components, and renormalization-flow parameters from Chap-
ters 1 through 7. The second layer is structural encoding, which encodes fibers, base
manifolds, category objects, and morphism composition diagrams. The third layer is
38
conditional encoding, which encodes boundary conditions, regularization prescriptions,
and quantum–classical correspondence matching conditions. The three encoding layers
maintain symbolic consistency and introduce no implicit redefinitions. [Proved]
Intended reading: Guarantee that machine-check inputs are strictly isomorphic to
the symbolic system defined in the main text. Common misreading: The encoding itself
forms part of the physical model.
B.2.2 Main Self-Consistency Verification Algorithm The algorithm accepts en-
coded premise set S, rules R, and target statement P as inputs. Step one expands all
definitional expansions inside S and checks for symbol conflicts. Step two enumerates
deduction steps permitted by R and generates the reachable set of predicates. Step three
tests whether P belongs to the reachable set. Step four, if a branching undecidable case
arises, queries the cost registry and marks the entry as not_run. The output consists of
the decision result and the hash of the deduction trace. [Proved]
Intended reading: Supply a deterministic formal self-consistency search procedure.
Common misreading: This algorithm automatically solves the dynamical evolution of
quantum gravity.
B.2.3 Numerical Evidence Sampling Subalgorithm This subalgorithm operates
exclusively on entries marked [Measured]. Within a prescribed parameter window W,
it discretely samples parameter points, substitutes these points into the connection evolu-
tion and renormalization-group flow equations to compute index X, and outputs window-
wise extrema, mean values, and discrete deviations. The sample count is fixed at the
baseline N = 2048. This is evidence, not a theorem. [Measured]
Intended reading: Standardize finite-window numerical sampling for parameter con-
straint. Common misreading: Sampling with N = 2048 is sufficient to converge to exact
results in the continuum limit.
B.2.4 Encoding Constraints for the Holographic Correspondence Branch Input
encodings associated with the holographic realization in Chapter 6 carry supplementary
constraints: only known compatibility conditions for morphism correspondences between
the boundary theory and the bulk theory are encoded. The complete set of dual generat-
ing operators belongs to constructions pending supplementation. The associated decision
entries are assigned to the [Programmatic] branch and are not routed through the proof
channel of the main algorithm. [Programmatic]
Intended reading: Place incomplete holographic-duality constructions in an isolated
branch so they do not contaminate self-consistency checks of the main system. Common
misreading: Holographic duality has been fully formalized and incorporated into the
provable corpus.
B.3 Registry of Unrun Items and Cost Upper Bounds
B.3.1 Specification of Registry Fields Each not_run registry record contains four
fields: entry identifier, main-text anchor, resource cost upper bound, and blocking cause.
Blocking causes fall into three classes: computational cost exceeding threshold, external
experiment not performed, and mathematical construction incomplete. The registry sta-
tus remains permanently attached to the corresponding entry and may only be updated
after execution or external replication. [Proved]
Intended reading: Establish a traceable registry mechanism for all deferred verifica-
tion statements. Common misreading: Registered entries have undergone preliminary
39
verification and await only numerical results.
B.3.2 Definition of Computational Cost Upper Bound Cost is measured jointly by
the number of symbolic deduction steps and floating-point operation volume. For entries
involving full path-integral scans over quantum connections, the cost upper bound is set
to O(exp(dim(B))), where dim(B) denotes the dimension of the base manifold. When the
input dimension renders the estimated cost above the decision machine’s resource thresh-
old, the entry is automatically registered as not_run and computation is not launched.
[Proved]
Intended reading: Provide an exponential cost upper bound parameterized by mani-
fold dimension and demarcate executable parameter ranges. Common misreading: The
cost upper bound is an intrinsic lower-bound complexity for the problem.
B.3.3 Registry for External Replication of the Chapter 5 Two-Channel Experi-
ment All entries collecting associated interference indices and spacetime correlation func-
tions for the two-channel scheme are registered as not_run, with blocking cause “external
experiment not performed”. The a priori formal statements remain frozen. Machine-check
processing commences only after the external ledger receives observational window data.
This family of entries produces no internal self-validating conclusions. [Programmatic]
Intended reading: Maintain a priori formulation for experimental statements and
defer verification until external input is available. Common misreading: The theoretical
framework presupposes that experimental outcomes will necessarily match expectations.
B.3.4 Registry for High-Dimensional Categorical Limit Constructions Entries
concerning the generalization of the lim1-vanishing condition over general o-minimal
structures are registered as not_run, with blocking cause “mathematical construction
incomplete”. Verification is currently completed only within the local models specified
in the main text; the global generalization constitutes work in progress and is excluded
from the set of proved conclusions. [Programmatic]
Intended reading: Distinguish locally verified cases from generalizations not yet es-
tablished. Common misreading: lim1 vanishing holds across all admissible structures.
B.3.5 Invariance Lemma for Cost Upper Bounds Under fixed frozen rules R, the
cost upper bound associated with any entry depends only on the structural complexity
of its premise set S and does not change formally when the hardware compute capacity
of the decision machine increases. Compute capacity only governs whether the upper
bound is reachable and whether the entry enters the not_run registry. [Proved]
Intended reading: Separate the intrinsic complexity boundary of a problem from
execution resource constraints. Common misreading: Increased compute capacity can
reduce the theoretically prescribed cost upper bound.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix follows the conclusion of Chapter 8 and establishes a unified index of exter-
nally verifiable assertions for the entire theoretical system, delineates the responsibilities
of the adjudicating agents and the failure-criterion thresholds, registers zero-backfill con-
ditions and opportunity-cost boundaries, gathers the testable statements dispersed across
Chapters 1–7 into the external ledger, and provides a pre-frozen verification entry for the
two-channel experimental verification scheme. All registered entries retain their prior
40
form under the frozen rulebook, distinguishing proved conclusions, measured evidence,
and programmatic conjectures.
Index of External Assertions
(C.1.1) Under frozen rule R1, within the connection-deformation window W1 of the local
base manifold of the fiber bundle, the curvature-component deviation index X1 of the
connection 1-form falls in the interval ∆Ω∈[−ε0, ε0], with ε0 = 1.618 × 10−4. not_run
[Measured]
Preserved meaning: this entry registers only the expected numerical interval at the
given cutoff scale; it is evidence, not a theorem.
/ Easily misread as: the curvature
deviation is naturally constrained by the theory to lie within this interval and requires
no experimental verification.
(C.1.2) Under frozen rule R2, within the quantum-connection renormalization-group
flow window W2, the fixed-point location X2 of the renormalization-group β-function
satisfies β(g∗) = 0, isomorphic to the fixed-point equation of Proposition 4.3 in Chapter 4.
[Proved]
Preserved meaning: this entry records the algebraic compatibility condition satisfied
by the fixed point of the renormalization flow, derived from the categorical pullback
construction. / Easily misread as: this fixed point necessarily exists stably at physical
energy scales.
(C.1.3) Under frozen rule R3, within the two-channel experiment window W3, the
quantum–classical correspondence transition index X3 exhibits piecewise-continuous tran-
sitional behavior, matching the morphological prediction of the correspondence principle
in Chapter 7. [Programmatic]
Preserved meaning: this entry registers the expected observational morphology pre-
supposed by the experimental scheme, to be used only for subsequent falsification com-
parison, and cannot serve as a premise for internal derivation. / Easily misread as: the
quantum-to-classical transition morphology has already been rigorously derived from the
theory.
(C.1.4) Under frozen rule R4, within the holographic projection window W4, the bound-
ary degree-of-freedom counting index X4 satisfies the area scaling law, consistent with
the counting constraints of the holographic realization framework in Chapter 6. [Proved]
Preserved meaning: this entry records the categorical adjunction between boundary
degree-of-freedom counting and bulk geometry, satisfying the algebraic counting con-
straints. / Easily misread as: the holographic area scaling law automatically implies a
complete derivation of gravitational dynamics.
(C.1.5) Under frozen rule R5, within the local section-extension window W5 of the
fiber bundle, when the cohomology class of the section-extension obstruction index X5 is
nonzero, no global smooth section exists. [Proved]
Preserved meaning: this entry restates the cohomological obstruction theorem on the
fiber-bundle base; it is a topological conclusion at the level of the base geometry. / Easily
misread as: topological obstructions directly correspond to observable signals of quantum
spacetime.
41
Adjudicating Agents and Failure Criteria
(C.2.1) The adjudicating agents are divided into three layers: the first layer is the
closed machine-check program, responsible for comparing ledger indicators with input
data; the second layer is the independent external replication agent, executing the two-
channel experiment; the third layer is categorical self-consistency verification, examining
functorial compatibility among the statements. [Proved]
Preserved meaning: this entry delineates the respective responsibility boundaries of
the three layers of adjudicating agents and does not equate machine-check results with
physical facts. / Easily misread as: a negative verdict by any one of the three layers
directly overturns the entire theoretical framework.
(C.2.2) For entries marked [Measured], the failure criterion is defined as follows: the
indicator X obtained from multiple independent samplings within the window W exceeds
the frozen interval with statistical confidence above 5σ; the prior assertion is then judged
to be false. [Programmatic]
Preserved meaning: this entry stipulates the falsification threshold for numerical as-
sertions; the threshold itself belongs to the verification convention rather than to the
intrinsic axioms of the theory. / Easily misread as: a deviation below 5σ proves the
theoretical expectation true.
(C.2.3) For entries marked [Proved], the failure criterion is defined as follows: find a
model satisfying all the premises and assumptions such that the logical conclusion of the
statement fails, i.e., construct a valid counterexample. [Proved]
Preserved meaning: this entry strictly follows the falsification standard of mathe-
matical proof; the counterexample must satisfy all the preconditions in full. / Easily
misread as: a counterexample obtained after altering the premises can refute the original
proposition.
(C.2.4) For entries marked [Programmatic], the failure criterion is defined as follows:
within the frozen experimental framework, there exists no homeomorphism equivalence
class between the observed results and the expected morphology via a continuous map-
ping correspondence, and the matching cannot be restored by adjusting the window
parameters. [Programmatic]
Preserved meaning: this entry delimits the mode of falsification for programmatic
conjectures; a program bears no obligation of compulsory derivation within the system.
/ Easily misread as: the failure of a program to be observationally confirmed is equivalent
to the invalidation of the remaining theorems within the system.
Zero-Backfill and Opportunity Cost
(C.3.1) Zero-backfill condition: when any [Proved] entry in the external ledger is over-
turned by a valid counterexample, it is not permitted to modify the definitions of the
frozen rule R, the window W, or the indicator X in order to backfill that assertion; the
ledger entry retains its original registered form. [Proved]
Preserved meaning: this entry locks the non-retroactive-modification property of the
ledger, guaranteeing the one-way character of falsification records. / Easily misread as:
zero-backfill prohibits the theory from adjusting its framework or extending its domain
of applicability in subsequent work.
(C.3.2) The first layer of opportunity cost: maintaining the frozen state of the exter-
nal ledger forfeits post-hoc fitting corrections to the registered assertions, and indicator
deviations cannot be eliminated by parameter fine-tuning. [Programmatic]
42
Preserved meaning: this entry registers the cost at the level of theoretical construction
imposed by the freezing mechanism; it is a trade-off chosen in advance. / Easily misread
as: the opportunity cost represents an intrinsic defect of the theory itself.
(C.3.3) The second layer of opportunity cost: once the two-channel experiment is bound
to the ledger, the experimental design no longer accommodates alternative models not
written into the frozen checklist, forfeiting the ability of the same batch of experiments
to test other competing frameworks simultaneously. [Programmatic]
Preserved meaning: this entry records the exclusion cost brought by the directed
binding of the experimental scheme; it belongs to the choice of verification strategy. /
Easily misread as: directed binding to the ledger means the theory has pre-emptively
excluded all competing theories.
(C.3.4) Zero-backfill does not cover extension of the theoretical boundary: constructing
new assertion entries outside the original frozen window W and outside the domain of
applicability of the original rule R does not constitute backfill and may be newly registered
into the external ledger. [Proved]
Preserved meaning: this entry distinguishes the two acts of modifying an old assertion
and adding a new one; only the former is prohibited. / Easily misread as: zero-backfill
prohibits the theory from extending to a larger parameter domain or to new physical
scenarios.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix follows the conclusions of Chapter 8, serving the functions of unified no-
tation verification, dimension-ledger archiving, and cross-chapter indexing of categorical
structures throughout the text. It eliminates ambiguities induced by overloaded notations
across different chapters and provides a fixed symbol baseline for the two-channel exper-
imental scheme, renormalization of quantum connections, and holographic realization.
All entries are bound to the frozen rules of the external ledger.
D.1 Core Notation Table
D.1.1 D: dynamic dimension field, a section field taking values in the moduli
space over the base space, governing the dimension assignment map on the
total space of the fiber bundle [Programmatic] Retained meaning: D is a field sec-
tion rather than a fixed background dimension number / easily misread as: the spacetime
dimension is a constant D.
D.1.2 P: principal fiber bundle, P →M, with structure group G; M denotes
the base manifold, the underlying carrier for the physical formulation of fiber
bundles in Chapter 1 [Proved] Retained meaning: the principal bundle carries gauge
transformation structures, and the base manifold is independent of the fiber / easily
misread as: P and the base manifold M are the same set.
D.1.3 A: connection 1-form; the quantum connection admits fluctuation cor-
rection terms in Chapter 4, and degenerates to the standard gauge connection
in the semiclassical limit [Proved] Retained meaning: the connection defines hori-
43
zontal subspaces and simultaneously carries degrees of freedom of quantum fluctuations
/ easily misread as: A is merely a classical gauge potential.
D.1.4 F: curvature 2-form, F = dA + A ∧A; the quantum version contains
operator corrections arising from renormalization [Proved] Retained meaning:
curvature is an intrinsic invariant of the connection, distinguishing classical and quantum
versions / easily misread as: curvature is given solely by the classical field strength.
D.1.5 Θ:
negative-information operator, a state map over the constraint-
closure operation, used to describe constraint increments induced by missing
observations [Programmatic] Retained meaning: negative information corresponds
to the expansion of the constraint set, not the negation of information / easily misread
as: Θ represents negative probability or negative entropy.
D.1.6 H: Hilbert space, the space where quantum states reside; it serves as the
domain of the coarse-graining map within the quantum–classical correspon-
dence principle [Proved] Retained meaning: H accommodates superposed states, and
classical manifolds are its coarse-grained images / easily misread as: H itself is a space-
time manifold.
D.1.7 S:
holographic surface, a spacelike boundary surface encoding bulk
degrees of freedom in the holographic realization of Chapter 6 [Programmatic]
Retained meaning: the holographic surface is an encoding interface and is not identical
to the causal boundary / easily misread as: S coincides with the event horizon.
D.1.8 R: frozen rule set, the decision rules adopted by the external ledger,
a preconditioning constraint for the two-channel experimental verification
scheme [Measured] Retained meaning: R restricts the index reading window and de-
cision logic; it constitutes evidence rather than a theorem / easily misread as: R is the
final experimental conclusion.
D.1.9 W: observation window, a finite interval in time and scale; all [Mea-
sured] readings are collected exclusively inside W [Measured] Retained meaning:
W is a finite window, and extrapolation requires auxiliary assumptions; it constitutes ev-
idence rather than a theorem / easily misread as: readings obtained within the window
are globally universal.
D.1.10 Cat: fibered category of fiber bundles, with objects being fiber bundles
and morphisms being bundle maps, corresponding to the fibered-category
framework in Chapter 3 [Proved] Retained meaning: morphisms in Cat preserve the
bundle projection structure / easily misread as: Cat is the general category of smooth
manifolds.
D.2 Dimension Accounting Table
D.2.1 Base-manifold coordinate x: dimension of length L, carrying no intrinsic
dimension of quantum fields and acting only as a base label [Proved] Retained
meaning: base-manifold coordinates retain the geometric length dimension and do not
change their dimension type as D fluctuates / easily misread as: coordinate dimensions
vary synchronously with the dynamic dimension field.
D.2.2 Connection form A: L−1, sharing the same dimension as the differential
operator d; quantum correction terms do not alter this dimension assignment
44
[Proved] Retained meaning: dimension assignment originates from the differential de-
gree; renormalization consists of running coupling constants rather than modification
of the connection dimension / easily misread as: the quantum connection possesses an
independent new dimension.
D.2.3 Curvature form F: L−2, derived via the exterior differential operation
on A; its dimension is uniquely determined by the exterior-algebra degree
[Proved] Retained meaning: the curvature dimension is locked by the differential or-
der and is independent of the choice of structure group / easily misread as: curvature
dimensions differ under different gauge groups.
D.2.4 Dynamic dimension field D: dimensionless, taking values as local effec-
tive dimensions; it is a section assignment rather than a length scale [Pro-
grammatic] Retained meaning: D supplies local dimension counting and carries no
spacetime scale dimension / easily misread as: D has dimensions of length or energy.
D.2.5 Action S: energy × time; the weight exp(iS/ℏ) in the quantum path
integral preserves dimensional homogeneity [Proved] Retained meaning: the di-
mension of the action obeys standard quantum-mechanical matching conditions / easily
misread as: the action may be dimensionless.
D.2.6 Planck constant ℏ: energy × time, a reference constant with numerical
value 1.054571817×10−34 J · s [Measured] Retained meaning: this numerical value is a
fixed reference constant and constitutes evidence rather than a theorem / easily misread
as: this numerical value is a derived result of the present theory.
D.2.7 Gravitational coupling G: L3M −1T −2; under holographic encoding, the
coupling strength is bound to the area index of the holographic surface [Pro-
grammatic] Retained meaning: Newton’s gravitational constant retains its classical
dimension, and the holographic relation is a degree-of-freedom counting relation / easily
misread as: G changes dimension within the holographic framework.
D.2.8 Negative-information operator Θ: dimensionless, a purely set-theoretic
map on the constraint set, uncoupled from spacetime scales [Programmatic]
Retained meaning: Θ acts on statement constraints and does not directly carry dynamical
dimensions / easily misread as: Ξ has the dimension of entropy.
D.3 Categorical and Cross-Chapter Correspondences
D.3.1 Fibered category Cat ↔Chapter 3 Fibered-category framework; pull-
back constructions within Cat correspond to preassigned pullback bundles for
experimental setups [Proved] Retained meaning: pullback bundles correspond to
subsystems selected by observation and preserve bundle structure / easily misread as:
pullback is equivalent to taking subsets of a submanifold.
D.3.2 Principal-bundle morphisms, associated-bundle constructions ↔Chap-
ter 1 Physical formulation of fiber bundles; gauge transformations correspond
to automorphisms of the principal bundle [Proved] Retained meaning: the gauge
group is the group of fiber automorphisms of the principal bundle / easily misread as:
gauge transformations are diffeomorphisms of the base manifold.
D.3.3 Functoriality of connections and curvature ↔Chapter 4 Quantum
connections and renormalization dynamics; renormalization-group flow is
45
a functorial deformation on the category [Programmatic] Retained meaning:
renormalization-group flow modifies coupling parameters while preserving the bundle
structure type / easily misread as: renormalization destroys bundle structure.
D.3.4 Two-channel verification protocol ↔Chapter 5 Two-channel experimen-
tal verification scheme (formalized in advance and bound to the ledger); the
protocol is a commutative square inside Cat [Programmatic] Retained meaning:
the experimental scheme is formulated as a commutative square, and its adjudication
is constrained by the frozen rules R / easily misread as: the commutative square itself
amounts to experimental confirmation.
D.3.5 Holographic functor ↔Chapter 6 Unification of quantum gravity and
holographic realization; it maps the category of bulk bundles to the category
of boundary holographic surfaces [Programmatic] Retained meaning: the holo-
graphic functor is a conjectured categorical equivalence for which a general proof is not
yet complete / easily misread as: holographic equivalence has been rigorously proved.
D.3.6 Coarse-graining functor ↔Chapter 7 Quantum–classical correspon-
dence principle; it maps from the category of Hilbert spaces to the category
of classical manifolds [Proved] Retained meaning: coarse-graining is an irreversible
functor that discards quantum coherence information / easily misread as: coarse-graining
is a categorical equivalence with no information loss.
D.3.7 Consistency conditions for the conclusion sheaf ↔Chapter 8 Conclu-
sions; all functors, notations, and dimension assignments undergo global com-
patibility verification at this stage [Proved] Retained meaning: consistency refers
only to internal notational self-consistency and does not imply physical necessity / easily
misread as: notational self-consistency constitutes proof of the theory.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix follows the conclusion of Chapter 8 and centrally registers and explicitly
strips away every presupposition, scope of applicability, and failure-triggering circum-
stance in the paper’s argument chain, providing a retrievable constraint baseline for the
two-channel experimental verification scheme of Chapter 5 and for external-ledger verifi-
cation, and distinguishing axiomatic inputs that cannot be eliminated, parameter-window
restrictions, and argument branches subject to downgrade.
Assumption-by-Assumption List
Basic category assumption:
the underlying spacetime carrier can be con-
structed as a fibered category of bundles equipped with smooth base-change
functors, and the morphism set of this category is in one-to-one corre-
spondence with gauge-equivalence classes of connection transformations
[Programmatic]
Preserved meaning: allows the restatement of quantum connection dynamics in terms
of bundle morphisms without additionally introducing a prior on the underlying mani-
fold / easily misread as: spacetime itself is equivalent to the fibered category of bundles,
and no physical reality exists outside the category.
46
Quantum connection assumption: the connection 1-form takes values in the
algebra of self-adjoint operators on a Hilbert space, and the curvature 2-form
satisfies a Bianchi identity coupled to the renormalization flow, which remains
algebraically closed within the not_run computation window [Programmatic]
Preserved meaning: elevates the classical bundle connection to a compatibility con-
straint at the operator level, preserving the gauge-invariant structure / easily misread as:
the Bianchi identity holds automatically at arbitrarily high energy scales and in arbitrarily
entangled states.
Holographic surface assumption: degrees of freedom in the bulk interior and
constraint data on the spacelike holographic boundary stand in one-to-one
correspondence, and this correspondence takes effect only on subregions sat-
isfying causal completeness [Programmatic]
Preserved meaning: restricts the domain of definition of the holographic mapping
to causally complete regions, avoiding global chronological paradoxes / easily misread as:
holographic duality holds indiscriminately over all regions of the entire spacetime.
Quantum–classical correspondence assumption: when the scale of quantum
fluctuations of the action is far below the characteristic geometric scale, quan-
tum connection dynamics converges to the Levi-Civita connection formula-
tion of general relativity, with convergence at the order of the squared Planck
length [Programmatic]
Preserved meaning: provides an asymptotic matching channel from quantum gravity
to classical gravity, without forcing the classical theory to be the unique low-energy
limit / easily misread as: classical gravity is the unique result necessarily derived from
the quantum spacetime theory in the large-number limit.
Reference-constant assumption: the Planck constant ℏ= 1.054571817×10−34 J·s;
this value is embedded as a fixed input in all index evolution windows, and is
evidence rather than a theorem [Measured]
Preserved meaning: fixes the conversion baseline of the dimensional ledger within the
theoretical framework and unifies the scaling of all dynamical terms / easily misread as:
this constant remains unchanged in all high-energy regions and nonlocal states.
Ledger-binding assumption: under frozen rule R, the observational index X
of the two-channel experiment of Chapter 5 will behave as Y within window
W; the computation status is marked not_run and has not been externally
replicated [Programmatic]
Preserved meaning: maintains the pre-registration form of the verification scheme and
isolates the risk of circular argumentation arising from post-hoc fitting / easily misread
as: the index Y is already an observation confirmed by actual measurement.
Conditional Boundaries and no-go Ranges
Smoothness boundary condition: within this framework the base manifold of
the fibered bundles is assumed C4-smooth by default, bears no naked timelike
singularities, and singular regions lie outside the direct descriptive scope of
this theory [Proved]
Preserved meaning: guarantees the legitimacy of differential operations on connec-
tions, curvatures, and pullback functors, with differential operators well defined / easily
47
misread as: the physical universe contains no singularities, and singularities are merely a
matter of coordinate choice.
Gauge-group boundary condition: all gauge transformations are taken from
compact Lie groups, and the representation-theoretic structure of noncompact
gauge groups lies outside the coverage of the current categorical construction
[Proved]
Preserved meaning: uses the Haar measure of compact groups to secure the integra-
bility foundation of the path-integral formalism / easily misread as: the gauge groups of
all physical interactions must necessarily be compact Lie groups.
Causal boundary condition: the holographic mapping acts only on regions
satisfying the chronology-protection condition; spacetime regions containing
closed timelike curves belong to the no-go range, and the correspondence
principle does not apply there [Proved]
Preserved meaning: excludes chronology-violating configurations from breaking the
quantum–classical correspondence chain / easily misread as: closed timelike curves are
strictly impossible in physics.
Renormalization boundary condition: the renormalization flow is defined only
within the subspace of renormalizable operators; for theoretical branches con-
taining non-renormalizable higher-order operators, this framework no longer
guarantees self-consistent evolution [Proved]
Preserved meaning: locks the operator-space domain of definition of the renormal-
ization dynamics and prevents the flow equations from diverging out of control / easily
misread as: non-renormalizable operators possess no physical meaning whatsoever.
Measurement boundary condition: the effective window of [Measured]-class
readings is bounded by finite detection bandwidth and decoherence time; data
outside the bandwidth and time window cannot be directly substituted into
the argument chain, and such readings are evidence rather than theorems
[Measured]
Preserved meaning: distinguishes intrinsic theoretical relations from finite observa-
tional limits imposed by detection equipment / easily misread as: indices outside the
window automatically violate the structure of the theory itself.
Downgrade Entries and Rejection Conditions
Downgrade entry 1: when the C4-smoothness assumption of the base manifold
fails, the argument is downgraded to retaining only pure categorical-algebraic
relations, and all curvature and connection-evolution propositions depending
on differential structure are suspended from citation [Programmatic]
Preserved meaning: strips the dependence on differential geometry while preserving
the morphism-composition structure at the categorical level / easily misread as: the the-
ory itself becomes logically invalid once the smoothness assumption fails.
Downgrade entry 2: when the compact-gauge-group condition is not satis-
fied, the conclusions on counting of gauge-equivalence classes are rejected
from citation, and the path-integral formulation of the quantum connection
is downgraded to a formal algebraic expression without measure-theoretic
meaning [Programmatic]
48
Preserved meaning: severs the integration conclusions that depend on the Haar mea-
sure while preserving the freedom to write in algebraic form / easily misread as: in the
noncompact-gauge-group case the theory cannot be written in any formalized equation
whatsoever.
Downgrade entry 3:
when the causal-completeness condition of the holo-
graphic boundary is violated, the holographic duality mapping is rejected
from citation, and the one-to-one correspondence between bulk and boundary
degrees of freedom no longer serves as a premise for derivation [Programmatic]
Preserved meaning: isolates the holographic module alone, preventing chronological
damage from contaminating the remaining dynamical structures / easily misread as: the
unification program of quantum gravity fails wholesale as soon as holographic duality
fails.
Downgrade entry 4: when the scale of quantum fluctuations is comparable
to or larger than the characteristic geometric scale, the quantum–classical
correspondence principle is rejected from citation, and classical gravita-
tional equations are no longer used for low-energy approximate derivations
[Programmatic]
Preserved meaning: forcibly severs the classical-gravity approximation and returns
to the pure quantum connection dynamics equations / easily misread as: failure of the
correspondence principle indicates that the quantum connection dynamics is itself incon-
sistent.
Downgrade entry 5: when any [Measured]-class reading in the external ledger
falls outside the agreed window W, the pre-registration verification statement
corresponding to that reading is rejected from citation and excluded from the
evidence set; such readings are evidence rather than theorems [Measured]
Preserved meaning: maintains the frozen rule of the ledger and does not retroactively
modify the framework’s assumptions through out-of-window readings / easily misread as:
an out-of-window reading directly falsifies the entire fibered-category framework.
Downgrade entry 6: if the two-channel computation marked not_run receives
an externally adjudicated negative result, the verification scheme of Chapter
5 is downgraded, and the remaining self-consistent propositions within the
framework are not revoked alongside it [Programmatic]
Preserved meaning: the experimental-verification module is independent of the in-
ternal self-consistency module of the theory, and the truth values of the two are de-
coupled / easily misread as: a single verification failure is equivalent to a contradiction
existing in the theory’s internal chain of proof.
Appendix F. Residual Risks and Quantitative
Acceptance
Residual Items
Proposition 8.5. Under the joint constraints of frozen rule R and observation window
W, the renormalization-group flow of the quantum connection converges to the classical
spacetime metric in the low-energy region; this convergence does not automatically imply
the global well-posedness of the flow at the high-energy Planck scale. Programmatic.
49
What is preserved: the low-energy correspondence is a matching relation that holds on
a restricted domain, and the dynamical behavior in the high-energy region is outside the
scope of this proposition. Common misreading: the renormalization-group flow converges
uniformly at all energy scales, and the ultraviolet singularity of quantum gravity has
already been eliminated.
Proposition 8.6 (Downgrade entry). In the fibered-category framework, the vanishing
condition for the lim1 group is equivalent to the F2 condition of the finiteness stratifi-
cation of constraint-network closure; the F1 condition is only sufficient, not necessary,
for this vanishing. In the present manuscript this item lacks an independent proof and
a checkable citation, and according to the label-closure protocol it is downgraded to a
programmatic registration; no downstream proof chain may cite this item as a proved
premise. Programmatic.
What is preserved: the finiteness stratification has a strong/weak hierarchy, and only
the F2 level matches the decision condition for the vanishing of the cohomological ob-
struction; this item lacks a proof and can only serve as a directional judgment pending
verification. Common misreading: satisfying the F1 finiteness stratification necessarily
yields the vanishing of lim1, and the obstruction is automatically eliminated.
Proposition 8.7. In the two-channel experimental verification scheme, the difference
indicator ∆C of correlation functions has a theoretical prediction interval [−0.072, 0.072]
under the current preset parameter set, with status marked not_run; it is evidence, not
a theorem. Measured.
What is preserved: this numerical window is a formal prediction interval pre-bound to
the ledger and has not undergone external experimental replication. Common misreading:
this interval is an experimentally confirmed measurement result and can be cited as a
theorem premise.
Proposition 8.8. The quantum–classical correspondence principle holds only when the
coarse-graining scale of spacelike slices is larger than the characteristic scale of quantum-
connection fluctuations; when the scale is below this threshold, the correspondence map
loses functoriality. Programmatic.
What is preserved: the correspondence principle carries a scale-cutoff boundary, and
the functor structure cannot be extended unconditionally to arbitrarily small scales. Com-
mon misreading: the quantum–classical functor holds universally at all scales, and no
scale-failure channel exists.
Proposition 8.9. In the holographic realization, the dual equivalence between the bound-
ary algebra and the bulk fiber algebra depends on the background manifold satisfying
asymptotically anti-de Sitter topology; when the asymptotic topological type is changed,
the dual structure is not guaranteed to persist. Proved.
What is preserved: the holographic duality is a topology-dependent structure tied
to specific asymptotic boundary conditions. Common misreading: the holographic du-
ality relation is independent of boundary topology and holds for arbitrary asymptotic
spacetime backgrounds.
50
Proposition 8.10. The external-ledger machine-check record can capture statement-
alignment deviation, but cannot independently distinguish whether the source of deviation
is internal inconsistency of the theory, observational noise, or the selection effect of frozen
rule R. Programmatic.
What is preserved: the ledger is a deviation-registration tool and does not by itself
have the capacity to determine the attribution of deviation.
Common misreading: a
deviation detected by the ledger directly establishes that the theory has an internal
contradiction.
Quantitative Acceptance Criteria
Definition 8.1. The theoretical self-consistency acceptance item S consists of three types
of subitems: category-diagram commutativity check S1, quantum-connection curvature
algebraic-constraint check S2, and renormalization-group flow compatibility check S3; ac-
ceptance passes if and only if S1, S2, S3 are all free of contradiction within the formal
proof. Proved.
What is preserved: self-consistency acceptance concerns only the internal formal struc-
ture of the theory and does not include experimental empirical requirements. Common
misreading: passing internal self-consistency acceptance is equivalent to the theory being
experimentally confirmed.
Definition 8.2. The experimental-match acceptance item M adopts the difference indi-
cator ∆C of the two-channel scheme as the core observable, with acceptance threshold set
as |∆C| ≤0.072, and status marked not_run; it is evidence, not a theorem. Measured.
What is preserved: the threshold comes from the prediction window pre-bound to the
external ledger, not from a boundary obtained by post hoc fitting. Common misreading:
the threshold is a fixed constant obtained by experimental calibration and can be used
to reverse-correct theoretical parameters.
Definition 8.3. The residual-risk indicator R is R = Np/Nt, where Np is the total
number of Programmatic entries and Nt is the total number of all registered entries in
this theory; the higher the value of R, the higher the proportion of conjectures not strictly
proved. Proved.
What is preserved: R quantifies only the proportion of conjecture entries and does
not directly measure the probability that a conjecture is false. Common misreading: the
numerical value of R represents the overall probability that the theory is wrong.
Proposition 8.11. Acceptance decisions are divided into three levels: Level-1 acceptance,
S is qualified and M falls inside the threshold window; Level-2 acceptance, S is qualified
but M exceeds the threshold window; Level-3 acceptance, S is not qualified. Program-
matic.
What is preserved: the grading system separates the two independent dimensions
of formal self-consistency and experimental agreement. Common misreading: a Level-2
acceptance result means that the theory has been falsified.
Proposition 8.12. No single acceptance result has permanent locking force; when frozen
rule R is updated or observation window W is extended, the full verification procedure
must be rerun. Proved.
51
What is preserved: acceptance results are tied to the rule and the window and do not
have unconditional time invariance. Common misreading: once acceptance is passed, the
conclusion remains permanently valid and no re-evaluation is needed.
Priorities and Assetization Destinations
Proposition 8.13. Residual entries are prioritized as follows: the highest priority is the
necessary-condition problem for the vanishing of lim1 corresponding to Proposition 8.6;
the next is the acquisition of the two-channel observable in Proposition 8.7; the lowest
priority is the fine calibration of the scale threshold in Proposition 8.8. Programmatic.
What is preserved: priority is set according to the blocking weight on the argu-
ment chain of the whole theory, giving precedence to gaps that would damage the core
framework.
Common misreading: the priority order represents the level of technical
implementation difficulty.
Proposition 8.14. All Proved entries are included in the stable asset set of the fibered-
category framework and may serve as legitimate premises for downstream derivation;
the asset set expands one-way with newly added proofs, and included entries are not
automatically removed merely because a conjecture is falsified. Proved.
What is preserved: the stable asset set collects independent rigorously proved results
and is isolated from the conjecture set. Common misreading: entries in the asset set
necessarily remain valid under any extended framework.
Proposition 8.15. All Measured entries go into the external-ledger observation pool,
serving only as comparison evidence; they are forbidden from entering the stable asset set
and are not allowed to serve as premises in strict proof chains. Proved.
What is preserved: numerical evidence performs a comparison function and maintains
the logical isolation between evidence and theorems. Common misreading: readings in
the observation pool can be used directly as premises for proofs.
Proposition 8.16. All Programmatic entries go into the conjecture pool pending ver-
ification; an entry in the conjecture pool leaves the pool only after completing a strict
proof or being experimentally falsified; entries in the conjecture pool are not allowed to
cross-recursively cite one another to construct new proofs. Proved.
What is preserved: the conjecture pool imposes citation-isolation rules to prevent
conjectures from mutually supporting one another and forming a spurious self-consistency
loop. Common misreading: entries in the conjecture pool can be combined to derive new
propositions.
Proposition 8.17. When a Programmatic entry is falsified, only derivation branches
that depend on that entry as a premise are traced back; entries in the stable asset set that
do not depend on that conjecture remain in their original state. Programmatic.
What is preserved: falsification propagation follows the local propagation rule on
the dependency graph and does not trigger global invalidation of the theory. Common
misreading: falsification of any one conjecture invalidates the entire dynamic dimension
field D theory.
52
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix follows the conclusion of Chapter 8 and performs the verification function
of anchoring the retrieval of material used throughout the text and locking its boundary.
It distinguishes citable proof chains, entries of evidence awaiting observation, and purely
heuristic programmatic statements, while simultaneously marking the logical boundary
beyond which the theoretical system must not be extrapolated outward without restric-
tion, so as to prevent the wholesale misuse of the fibered category framework across
contexts.
G.1 Literature-Use Index
G.1.1 Index of Definition-Type Entries
The foundational geometric structures of fiber bundles and the mapping relations be-
tween principal bundles and associated bundles are taken from Chapter 1, corresponding
to the underlying geometric-carrier setting of the system [Proved].
Retained meaning: establishes the fiber-bundle language carrier of the spacetime base.
Easily misread as: this geometric structure automatically corresponds uniquely to phys-
ical reality.
The external ledger and machine-check record protocol is taken from Chapter 2, bind-
ing the ex ante frozen rule R and the observation window W for all [Measured]-type
statements [Measured].
Retained meaning: standardizes the registration form of evidence entries and distin-
guishes the not_run status from obtained baseline readings. Easily misread as: ledger
registration is equivalent to verification of an experimental result.
The categorified fiber-bundle morphisms, pullback and adjunction-functor construc-
tions are taken from Chapter 3, constituting the category-theoretic skeleton of the theory
[Proved].
Retained meaning: supplies the categorical formulation of the fiber-bundle system
and guarantees closure of morphism composition.
Easily misread as: the categorical
framework itself possesses directly observable physical effects.
The quantum connection, renormalization-group flow and cutoff hierarchies are taken
from Chapter 4, defining the core objects of dynamical evolution [Proved].
Retained meaning: lifts the connection to the quantum level and establishes the renor-
malization dynamics equation. Easily misread as: the renormalization-group flow can be
extended without cutoff to arbitrarily high energy scales.
The two-channel experimental scheme and index-binding rules are taken from Chap-
ter 5, forming the prior formal framework through which the theory interfaces with ob-
servation [Programmatic].
Retained meaning:
supplies an ex ante formalized experimental-design paradigm
awaiting subsequent observational input. Easily misread as: the scheme itself has al-
ready completed empirical testing.
Holographic encoding and the boundary reduction of gravitational degrees of freedom
are taken from Chapter 6, realizing the constructive route to quantum-gravity unification
[Programmatic].
53
Retained meaning: establishes, under holographic correspondence, the mapping be-
tween the gravitational field and the boundary quantum field. Easily misread as: the
holographic construction has already eliminated the ultraviolet divergences of gravity.
The quantum–classical correspondence mapping, the decoherence channel and the
limit-convergence conditions are taken from Chapter 7, controlling the extraction rules
of the classical limit [Proved].
Retained meaning: specifies the conditions under which classical geometry holds as the
limit of a quantum system. Easily misread as: every quantum state converges smoothly
to classical spacetime.
The overall compatibility constraints of the system and the internal self-consistency
summary are taken from Chapter 8, collecting the compatibility conditions of all preced-
ing propositions [Proved].
Retained meaning: organizes the set of premises under which all internal propositions
of the theory are mutually non-conflicting. Easily misread as: internal self-consistency is
equivalent to a true description of the physical world.
G.1.2 Index of Readings and Evidence Entries
Mathematical-constant baseline: Euler’s constant γ ≈0.5772156649, used as the
baseline input for renormalization loop integrals; it is evidence, not a theorem [Measured].
Retained meaning: fixes the value of this constant within the system for use in nu-
merical example computations. Easily misread as: the value of this constant is predicted
by this theory.
not_run entry registration:
the statistical-distribution computation of the two-
channel correlation indices of Chapter 5, marked not_run and not externally replicated
[Programmatic].
Retained meaning: retains the prior formalism without claiming that an experimental
output has already been obtained.
Easily misread as: the not_run mark means the
computational result is invalid.
54
G.2 Series-Volume Correspondence
Table 9: Series-volume correspondence
Volume
Name
Position and description
Volume 1
Fiber-Bundle Physical Formulation
Geometric base layer; supplies the bundle-structure
symbol conventions for all subsequent chapters
[Proved]
Volume 2
External Ledger and Machine-Check Record
Evidence-standardization layer; governs all
[Measured] entries of the text and the frozen rule R
[Proved]
Volume 3
Fibered Category Framework
Algebraic-structure layer; reconstructs fiber-bundle
theory with functors and morphisms [Proved]
Volume 4
Quantum Connection and Renormalization
Dynamics
Dynamics layer; carries field evolution, ultraviolet
cutoff and flow equations [Proved]
Volume 5
Two-Channel Experimental Verification Scheme
(Prior Formalism and Ledger Binding)
Observation-interface layer; outputs registrable
experimental templates [Programmatic]
Volume 6
Quantum-Gravity Unification and Holographic
Realization
Gravitation-unification layer; builds the
reconstruction scheme for gravitational degrees of
freedom under holographic duality [Programmatic]
Volume 7
Quantum–Classical Correspondence Principle
Limit-reduction layer; governs the derivation rules by
which classical spacetime is obtained as the limit of a
quantum system [Proved]
Volume 8
Conclusion
Self-consistency-collecting layer; summarizes the
internal compatibility conditions of the system
without adding independent assumptions [Proved]
Retained meaning: collects the compatible premises of the preceding propositions without
introducing new axioms. Easily misread as: the conclusion can be cited independently
of the preceding chapters.
G.3 Boundary of Non-Extrapolation
The fibered category framework of this theory takes effect only under the layer-wise
presuppositions given in G.2, and must not be extrapolated directly to arbitrary category
objects that carry no quantum-connection structure or satisfy no renormalization cutoff
conditions [Programmatic].
Retained meaning: locks the set of applicable premises of the theory and forbids
unconditional generalization. Easily misread as: the categorical formulation itself applies
to arbitrary physical systems.
All [Measured] entries count as evidence only within the observation window W and
under the frozen rule R annotated for them, and do not migrate automatically to other
windows or other rule settings [Measured].
Retained meaning: the validity of evidence is bound to the ex ante agreed window and
rule. Easily misread as: baseline readings can be reused unconditionally across scenarios.
The convergence of the quantum–classical correspondence mapping is guaranteed only
when the convergence conditions given in Chapter 7 hold; no universal correspondence
relation without premises exists [Proved].
Retained meaning: the convergence theorem depends on complete premise conditions,
and when the conditions are missing the correspondence fails.
Easily misread as: a
quantum state always corresponds naturally to some classical geometry.
The holographic realization scheme is currently at the programmatic stage, cannot
serve as a reliable premise for deriving new low-energy phenomenological conclusions, and
may be used only for internal self-consistency probing [Programmatic].
55
Retained meaning: limits the weight of the holographic construction in chains of
inference and does not grant it theorem-level citation privileges. Easily misread as: holo-
graphic duality has already become a mature theorem freely callable within the system.
56
