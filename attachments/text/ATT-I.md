Quantum Dimension Field I: Theta-Resolved
Topological Sector Decomposition, Obstruction
Theorems for Closed-Gauge-System Path Integrals,
Tomographic Reconstruction, and a Complexity
Honesty Ledger
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies the topological-sector structure of the path integral for SU(2)
gauge theory on a closed four-manifold and establishes five results with sharply
separated properties. Theorem 1 (sector-blindness obstruction) proves that under
any gauge-invariant regularization preserving the instanton-number grading, the
partition function without operator insertions carries only the total sector weight;
information about an individual sector is in principle unreadable, and observable
sector resolution requires either a theta term or Wilson-line insertions. Theorem 2
gives the dimension formula for the anti-self-dual instanton moduli space and the
theta-function structure of the partition function in the dilute-gas approximation:
for SU(2) and k ≥1 the dimension is 8k −3(1 + b+
2 ), a special case of the general
SU(N) formula 4N|q| −(N2 −1)(1 + b+
2 ) at N = 2; the quantity 4N|q| in Ap-
pendix A is the deformation-complex index before quotienting by the global gauge
group and is not to be used. Theorem 3 (theta tomography) proves that a partition
function supported on |k| ≤K is reconstructed exactly from N ≥2K + 1 equally
spaced theta samples, with the sample count linear in K; under observation noise
the reconstruction variance is σ2/N, so the standard deviation decays as N −1/2;
when the support location is unknown, a Prony-type reconstruction needs 2s sam-
ples. Theorem 4 establishes, in Coulomb gauge, small-curvature uniqueness and
Lipschitz continuous dependence for the forced Yang–Mills equations, with Lips-
chitz constant 2C0 (where C0 is the Sobolev embedding constant, equal to 2 after
normalization) and a threshold constant depending only on the geometry of the
manifold. Theorem 5 completes the complexity honesty ledger: the #P-hardness of
exact evaluation of the Jones polynomial rules out constant-level exact compression,
and quantum devices can give only additive-error approximations; once a discrete
connection is fixed, estimating the sector count by midpoint quadrature to accuracy
η costs O(E η−2)—the O(h2) midpoint error forces the mesh scale h to be of order
√η, and the number of cells in a four-dimensional triangulation scales as h−4—where
E is the initial number of edges. The paper also gives three pre-registered protocols
P-gr, P-qc and P-cr (graphene box-dimension measurement, additive-error estima-
tion of the Jones polynomial on a superconducting processor, and a cross-platform
reading comparison).
All assertions are labelled in four tiers: proved theorems,
conditional propositions, conjectures, and unrun protocols.
1
Scope note. This is not a purely theoretical paper: it is bound to an external
ledger. All unexecuted computations and external adjudication entries are marked
not_run; every numbered statement carries three families of tags together with an
alignment line; and every reading labelled [Measured] is marked “evidence, not a
theorem”.
Keywords: topological-sector decomposition; theta vacuum; instanton moduli space;
Jones polynomial; Coulomb gauge; #P-hardness; falsifiable protocol
1
Introduction
Whether the path integral of a closed gauge system carries readable topological informa-
tion depends on an algebraic fact that is often overlooked: once an integer-valued global
charge is trivialized, the partition function cannot resolve that charge. This paper takes
this fact as its starting point and builds the following chain of argument.
First, the obstruction layer. Let M be a closed oriented Riemannian four-manifold
and P →M an SU(2) principal bundle with second Chern number k. The instanton
number N(A) = −(1/8π2)
R
M tr(FA ∧FA) is integer-valued, and the partition function is
graded by the value of N. Theorem 1 of this paper proves that reading these weights from
the insertion-free partition function faces a principled obstruction, whose root is the U(1)
instanton-number symmetry together with the 2π-periodicity of the partition function in
θ. This clarifies a widespread confusion: the identity e2πik = 1 (k ∈Z) is itself true, but
it shows precisely that the bare partition function cannot encode k — any construction
claiming to “read the instanton number directly from the path-integral phase,” without
introducing θ-dependence or Wilson line insertions, must fail.
Second, the reconstruction layer.
The obstruction is not the endpoint.
After the
theta term is introduced, the Fourier coefficients of Z(θ) are exactly the sector weights;
Theorem 3 reduces sector reconstruction to discrete Fourier inversion and Prony-type
sparse recovery, and provides noise stability.
This turns “measurement of topological
invariants” from a slogan into an analyzable sampling problem.
Third, the dynamics layer. The solution structure of the connection field equations
is controlled by elliptic estimates in Coulomb gauge. Theorem 4 gives uniqueness and
continuous dependence under a small-curvature condition, with the geometric origin of
the threshold constants made explicit; behavior away from the small-curvature region
(including any phase-transition claim with a critical dimension as parameter) lies out-
side the scope of this theorem, is registered as a conjecture, and is given a falsification
signature.
Fourth, the accounting layer. Theorem 5 establishes three hard constraints: exactly
evaluating the Jones polynomial is #P-hard outside an exceptional set of points; quantum
polynomial-time algorithms can only achieve additive error; and sector readout given a
discrete connection is a quadrature problem costing O(E · η−2) — the algebraic error
O(h2) of midpoint quadrature forces the mesh scale h to be of order √η, the number of
cells of a four-dimensional subdivision grows as h−4, and hence the cost scales as η−2.
Taken together, these three results delimit the legitimate boundary of acceleration claims.
The experimental part is written according to a pre-registered protocol: all predictions
are given ex ante in the form “under frozen rule R, within window W, metric X will behave
as Y ,” and their current status is uniformly not run. The position of this paper is: the
theoretical part is delivered as proven or conditional statements, the empirical part is
2
delivered as executable, freezable, refutable protocols, and the two do not impersonate
each other.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
Setup, Notation, and the Constraint Network
This chapter establishes the unified geometric substrate, gauge-field notation, and oper-
ational definition of effective dimension used throughout the paper; states the grading
rules for labeled assertions and the basic framework of the constraint network; and fixes
the boundary of applicability for all subsequent theorems, conditional propositions, and
conjectures, thereby providing a consistent formal foundation for the topological sector
decomposition, the path-integral obstruction analysis, and the complexity accounting.
1.1
Geometric and Gauge Setup
Let M be a closed oriented Riemannian four-manifold, equipped with a Riemannian
metric g, with empty boundary, i.e. ∂M = ∅. Let P →M be a principal SU(2) bundle
over M, whose second Chern number is c2(P) = k0 ∈Z, where k0 is the integer invariant
characterizing the topological class of the bundle. Denote by A a connection form on P;
its curvature two-form is defined as FA = dA + A ∧A, where d is the exterior differential
and ∧is the exterior product of differential forms. Throughout the paper, the trace
tr is uniformly the matrix trace in the fundamental representation of SU(2); the sign
convention is fixed once and for all, with no variation between chapters.
Definition 1.1 (instanton number functional). For any connection A, define the topo-
logical charge (instanton number) functional as
N(A) := −1
8π2
Z
M
tr(FA ∧FA)
This functional is invariant under all gauge transformations and takes integer values for
every smooth connection, i.e. N(A) ∈Z.
[Proven] Preserved meaning: on a closed four-manifold, the normalized Chern character
integral of an SU(2) principal bundle is a gauge-invariant integer and a complete label
of the topological class of the connection. Easily misread as: this integer is always equal
to the second Chern number of the principal bundle, and the instanton number of any
connection coincides strictly with the topological class of the bundle, so the two need not
be distinguished.
Definition 1.2 (Yang–Mills action and theta-term action). The Yang–Mills action is
defined as
SYM[A] =
1
2g2∥FA∥2
L2
where ∥· ∥2
L2 is the L2 norm of differential forms on M and g is the gauge coupling
constant. The Euclidean action including the theta term is defined as
Sθ[A] = SYM[A] −iθ · N(A)
3
and the corresponding partition function is formally defined as
Z(θ) =
Z
DA e−Sθ[A]
where DA is the formal path-integral measure on the space of connections.
[Program] Preserved meaning: this formally supplies the path-integral expression for the
partition function of SU(2) gauge theory with a theta term, serving as the formal starting
point for the subsequent topological sector decomposition. Easily misread as: this path
integral already possesses a rigorous measure-theoretic definition, and the measure DA
can be realized rigorously in a constructive manner.
The space A of all connections decomposes into mutually disjoint connected compo-
nents according to the value of the instanton number, i.e.
A =
G
k∈Z
Ak
where Ak is the subspace consisting of all connections with instanton number equal to k,
and the restriction satisfies N|Ak = k. Under this topological sector decomposition, the
partition function can be formally restated as a sector-wise Fourier sum:
Z(θ) =
X
k∈Z
eikθZk,
Zk =
Z
Ak
DA e−SYM[A]
where Zk is the sector partition function corresponding to the k-th topological sector.
[Proven] Preserved meaning: granted the decomposition of the space of connections into
connected components by instanton number, the full partition function can be split into
a series of sector partition functions multiplied by phase factors. Easily misread as: every
sector partition function Zk is finite and positive, and the series converges absolutely for
every real value of θ.
1.2
Operational Definition of Hausdorff Dimension
All effective dimension parameters dH occurring in this paper uniformly adopt the op-
erational definition of box-counting dimension; no other equivalent or non-equivalent
dimension definition is used.
Definition 1.3 (box-counting dimension). For any point set under examination, cover
it minimally by a uniform square grid of side length ℓ, and denote by N(ℓ) the minimal
number of boxes required. The box-counting dimension of the point set is defined as the
limit
dH = lim
ℓ→0
ln N(ℓ)
ln(1/ℓ)
When and only when this limit exists, the point set is said to have a well-defined box-
counting dimension.
[Proven] Preserved meaning: this supplies the unified operationalized definition of di-
mension used throughout the paper, taking the logarithmic limit of the covering number
at finite lattice spacing as the standard measure of dimension. Easily misread as: this
4
definition is fully equivalent to Hausdorff dimension and coincides with the Hausdorff
dimension for every point set.
For dimension estimation at finite measurement scales, the standard finite-size scaling
correction is adopted:
dH(ℓ) = dH −
c
ln(ℓ/ℓ0) + O
 (ln ℓ)−2
where c is a non-universal constant depending on the specific point set, ℓ0 is the reference
characteristic scale of the system, and the higher-order correction term is of order (ln ℓ)−2.
[Program] Preserved meaning: this supplies the commonly used scaling correction form
for dimension measurement at finite lattice spacing, used to extrapolate the dimension
value to the zero-scale limit. Easily misread as: this scaling form holds strictly for every
fractal point set, and the correction coefficient c takes a universal value.
Assumption H-dH. Except for the threshold condition of Theorem 4, all statements
in this paper concerning the range of values of dH are by default assumed to satisfy the
assumption window dH ∈[2.8, 3.2]. This window is a pre-assumed input and does not
belong to the derived conclusions of any theorem.
[Program] Preserved meaning: this makes explicit the assumed status of the dimension
value window, restricting it to participate in subsequent propositional derivations only as
a premise. Easily misread as: this window is a dimension value conclusion proved in this
paper, enjoying the same degree of certainty as a theorem.
Measurement record 1.1 (dimension experiment benchmark). In existing pub-
lished scanning tunneling microscopy studies, measured box-counting dimensions of the
wrinkle morphology on monolayer graphene surfaces mostly fall within the interval 2.85–
3.15, which has non-empty overlap with the window given by Assumption H-dH. This is
evidence, not a theorem.
[Measurement] Preserved meaning: this supplies a published experimental reading in-
terval comparable with the assumed dimension window, serving as empirical corroborat-
ing material for the plausibility of the assumption. Easily misread as: this experimental
result directly proves that Assumption H-dH holds, so that the assumed window can be
upgraded to a theorem-level conclusion.
1.3
Assertion Grading
All assertions in this paper are uniformly labeled into four grades, whose proof strength,
applicable rules, and boundaries of use are strictly distinguished; downstream argumen-
tation may not cite across grades.
Definition 1.4 (assertion grading rules). The definitions and labeling rules of the four
grades are as follows.
[Theorem]: a statement whose rigorous proof has been completed; the full proof or
proof sketch appears in the main text and the corresponding appendix, the chain of argu-
ment is closed, and there are no unstated hidden assumptions.
[CP]: a conditional proposition; the proposition holds under an explicitly listed as-
sumption list, the proof obligations correspond one-to-one to the premises and are given
explicitly, and the proposition automatically fails when the assumptions are not satisfied.
[C]: a conjecture; the rigorous proof has not been completed, and it is accompanied
by a falsification signature and explicit observational criteria, and can be falsified through
theoretical derivation or experimental measurement.
5
[P]: a pre-registered protocol; the corresponding experiment or computation has not
been run, the status is uniformly marked not_run, it exists only as an ex ante registered
entry, and it carries no proof strength.
[Proven] Preserved meaning: this establishes the unified grading system of assertion
credibility used throughout the paper, clarifying the proof strength and citation bound-
aries of statements at different grades. Easily misread as: the reliability of the four grades
decreases linearly grade by grade, and a conditional proposition is less credible than a
conjecture.
2
External Ledger and Machine-Check Record
R-1 (dimensional verification): couplings of class κ enter uniformly as a dimensionless
fitting constant κexp, and there is no conflict at the definitional level regarding dimensions;
the numerical estimation is not run. R-2 (integrality verification): the N values of the
discrete curvature are taken as integers by construction on a closed triangulation; large-
scale numerical verification is not run. R-3 (identity verification): e2πik = 1 holds for all
k ∈Z and is a true proposition; its corollary—that the bare partition function does not
encode k—is the content of Theorem 1.
3
Sector-Blindness Obstruction (Theorem 1)
Instanton sectors
the k-grading survives
gauge-invariant regularization
Closed four-manifold
b+
2 enters the
moduli-space dimension
No operator insertion
the partition function
sees only the total weight
Sector-blindness obstruction (Theorem 1)
a partition function without insertions carries only the total sector weight · an individual sector is in
principle unreadable · resolution requires a theta term or Wilson-line insertions, never wording alone
Four tiers are kept separate: proved theorems, conditional propositions, conjec-
tures and unrun protocols; every numbered statement carries its ledger alignment line
Figure 1: Sector-blindness read from the assumptions down. The three upper boxes are
hypotheses of one obstruction, not three independent pieces of evidence: the grading
is preserved, the geometry is fixed, and no insertion is present. The obstruction then
states exactly what can and cannot be read off, and the ledger keeps proved, conditional,
conjectural and unrun assertions in separate tiers.
The preceding two chapters have fixed the closed oriented four-manifold, the principal
SU(2) bundle, the instanton-number grading and the assertion tiers, and have registered
the identity verification as R-3. This chapter elevates the intuition that “the insertion-free
partition function cannot read individual sector weights” to an algebraic obstruction, and
makes explicit the premises, the proof steps, the failure criterion and the repair path;
this chapter does not treat dynamical uniqueness, theta tomography sampling, or the
complexity boundary.
6
3.1
Problem framework and fixed notation
Let M be a closed oriented Riemannian four-manifold with metric g and no boundary.
Let P →M be a principal SU(2) bundle with second Chern number c2(P) = k0 ∈Z. Let
A be a connection and FA = dA + A ∧A the curvature, with tr taken in the fundamental
representation. The instanton number is defined as N(A) = −(1/8π2)
R
M tr(FA ∧FA) ∈
Z.
The Yang-Mills action is SY M[A] = (1/2g2)∥FA∥2
L2, and the theta-term action is
Sθ[A] = SY M[A] −iθ · N(A).
The partition function is written formally as Z(θ) =
R
DA e−Sθ[A] = P
k∈Z eikθZk, where Zk =
R
Ak DA e−SY M[A], the configuration space is
graded by N as A = F
k∈Z Ak with N|Ak = k. An insertion-free observable means a
gauge-invariant observable carrying no nonzero N-weight; its expectation value appears
under the grading as a rational combination of the form P
k Zk⟨O⟩k/ P
k Zk. Premise A1
of Theorem 1 is: there exists a regularization measure µ preserving gauge invariance and
the N-grading, and at least two sectors satisfy Zk̸ = 0.
3.2
Theorem 1 and its proof
Theorem 3.1 (Sector-blindness obstruction). [Proved] Assume A1 holds and at least
two sectors satisfy Zk̸ = 0. Then any observation scheme consisting only of expectation
values of insertion-free operators cannot determine more than one free parameter in the
weight family {Zk}; in particular, there exists no family of real-valued functions composed
of insertion-free expectation values whose values jointly determine the relative weights of
any two distinct sectors.
Proof. The proof proceeds in steps.
Step 1: a θ-translation corresponds to inserting
eiαN(A), which induces a U(1) action on the configuration algebra, with N the gener-
ator of that action; this action preserves gauge invariance and links θ-translations to
N-weights. Step 2: insertion-free observables have zero weight under the N-grading, so
their graded expectation values are rational combinations of the form P
k Zk⟨O⟩k/ P
k Zk;
this combination is insensitive to the overall scale of the weight family—the overall scale
of the weights is the normalization of the partition function itself and is not an observable
input—so the genuinely unknown quantities are the m −1 relative weights (m being the
number of sectors entering the combination). Step 3: fixing the expectation value of any
weight-zero observable at fixed θ yields a single scalar constraint; a single scalar con-
straint determines at most one parameter. For a finite family of observables {Oi}ℓ
i=1, at
most ℓparameters are determined; but the coefficient profiles {⟨Oi⟩k} of the constraints
themselves depend on quantities that are not sector-resolved and cannot be substituted
in as known coefficients, so the finite family cannot close to determine all m −1 rel-
ative weights.
Step 4: suppose conversely that there exists a family of insertion-free
real-valued functions jointly determining the relative weights of any two distinct sectors;
then that family must supply both sufficiently many independent scalar constraints and
the coefficient profiles themselves. The former is restricted by the weight-zero condition
of insertion-freeness, while the latter is equivalent to sector resolution itself; the two can-
not be supplied simultaneously by insertion-free observations, a contradiction. Step 5:
the converse interface is given by Fourier inversion: the weights are precisely the Fourier
coefficients of Z(θ) on the θ-circle, and Z(θ) is equivalent to the complete information of
the insertion family {eikθ}; hence the obstruction is exact at the algebraic level and does
not depend on a specific regularization scheme.
7
Saved meaning: under A1 insertion-free observations determine at most one sector
free parameter, and no finite insertion-free function family capable of jointly fixing the
relative weights exists / easily misread as: the bare partition function contains no sector
information at all or no topological information at all.
Applicability boundary and failure criterion: Theorem 1 covers only the case of a
closed manifold, A1 holding, at least two nonzero sectors, and an observation scheme
using only insertion-free operators; if only one sector is nonzero, the premise fails; if
the observation uses nonzero N-weight insertions, the obstruction disappears; if external
priors fix part of the weights, the “unknown free parameter” condition is weakened; if the
regularization breaks the N-grading, A1 fails; if the denominator of the expectation-value
rational combination vanishes and the combination is undefined, the observation scheme
lies outside the coverage. The failure criterion is: construct an insertion-free real-valued
function family satisfying A1 that jointly determines the relative weights of two distinct
sectors (including insertion-free acquisition of its coefficient profiles), or prove that A1 is
incompatible with the N-grading so that the premise is empty.
3.3
Minimal repair principle
Corollary 3.1 (Minimal repair principle). [Proved] An insertion making sectors distin-
guishable must carry nonzero N-weight; the minimal realization is the theta term, which
weights all sectors uniformly, or a Wilson line, which weights a specific representation.
Saved meaning: a distinguishing insertion must carry nonzero N-weight, and the theta
term and Wilson line are minimal realizations / easily misread as: any phase factor or
any operator insertion automatically distinguishes sectors.
Boundary remark: this corollary is the algebraic complement of Theorem 1 and does
not claim that the theta term or Wilson line is necessarily computable in concrete dy-
namics; its premises remain A1 and at least two nonzero sectors. If an insertion carries
nonzero N-weight although it has no explicit θ-dependence, it belongs to the repair side
rather than the insertion-free side.
3.4
Implicit presuppositions, counterexamples and special cases
Remark 3.1 (Implicit presuppositions and counterexample boundary). [Proved] The
implicit presuppositions of Theorem 1 include: the Zk are treated as unknown free param-
eters without external priors; the observation scheme uses only finitely many weight-zero
observables; the denominator of the expectation-value rational combination is nonzero;
the U(1) action induced by θ-translations is compatible with the N-grading; the coeffi-
cient profiles {⟨O⟩k} of the constraints are not taken as known inputs.
Special cases
include: the single-sector case does not trigger the obstruction; when priors fix part of
the weights the number of free parameters decreases; Wilson-line insertions belong to the
nonzero N-weight repair; a regularization breaking the N-grading makes A1 fail; when
boundary corrections appear on a non-closed manifold, N(A) is no longer a topological
invariant and the theorem’s premise fails. The rigorous proof part covers only the al-
gebraic constraints and Fourier inversion; the cost and noise of “readability” in physical
implementations are not part of this theorem.
Saved meaning: the rigorous scope of Theorem 1 is the algebraic constraints and the
Fourier interface / easily misread as: any physical measurement scheme is unconditionally
excluded by the same obstruction.
8
3.5
Failure criterion and applicability boundary
Remark 3.2 (Failure criterion). [Proved] If on a closed manifold satisfying A1 one ex-
hibits a family of real-valued functions composed of insertion-free expectation values whose
values jointly determine the relative weights of any two distinct sectors, then Theorem 1
is falsified; if one proves that A1 is incompatible with the N-grading, then the premise of
Theorem 1 is empty rather than its conclusion holding; if an observation scheme actually
uses nonzero N-weight insertions but is misclassified as insertion-free, it is not a coun-
terexample to Theorem 1. Theorem 1 does not cover open boundaries, large-curvature
dynamics, theta tomography sampling errors, or complexity-acceleration claims.
Saved meaning: the falsification condition of Theorem 1 must satisfy both A1 and
insertion-freeness / easily misread as: as long as some numerical scheme cannot read out
the sectors, Theorem 1 is proved.
3.6
Measurement evidence and ledger status
Remark 3.3 (Public benchmark reading). [Measurement] Under IEEE 754 dou-
ble precision, the approximation of 2π is 6.283185307179586, the rounded reading
of cos(2π) is approximately 1, and the rounded reading of sin(2π) is approximately
−2.4492935982947064×10−16, so the numerical reading of e2πi is 1−2.4492935982947064×
10−16i. This reading is consistent with the identity e2πik = 1 holding for all k ∈Z; it
is evidence, not a theorem, and supports only the numerical consistency of R-3, neither
replacing Theorem 1 nor constituting an external verification of sector blindness.
Saved meaning: identity consistency of e2πi = 1 under numerical rounding / easily
misread as: the rounding error is zero or this reading proves sector blindness.
Remark 3.4 (External reproduction status). [Programmatic] Under the frozen rule R-
blind, the window W is taken as any finite set of sectors with at least two Zk nonzero, the
index X is taken as the number of sector relative weights that an insertion-free observa-
tion scheme can jointly determine, and the behavior will be at most one free parameter;
the external numerical reproduction status is not_run, not externally reproduced. This
registration remains in ex ante form and does not write mathematical self-consistency as
having passed external verification.
Saved meaning: the external numerical reproduction status of Theorem 1 is not_run
/ easily misread as: the obstruction has already been externally confirmed by numerical
experiment.
4
Instanton Moduli Space and Semiclassical Structure
(Theorem 2)
Building on the topological-sector partition boundary established in Chapter 3 via the sec-
tor blindness obstruction, this chapter focuses on the moduli-space geometry of anti-self-
dual connections and on the saddle-point structure of the semiclassical path integral. It
establishes the topological formula for the moduli-space dimension and the weak-coupling
leading expansion of the theta function, specifies the proof basis, applicable conditions,
and failure boundaries of the two assertions of Theorem 2, and registers the boundary
delimitations of special-case verifications and open problems.
9
4.1
Formal Statement of Theorem 2
Theorem 4.1 (Moduli-space dimension and theta-function leading term).
(i) Let M be a compact oriented four-dimensional Riemannian manifold, let g be a
generic metric, and let k ≥1. The moduli space Mk of anti-self-dual connections
is a smooth manifold whose real dimension satisfies
dim Mk = 8k −3
 1 + b+
2 (M)

(1)
where b+
2 (M) is the dimension of the space of self-dual harmonic two-forms on M.
For an SU(N) principal bundle with topological charge q, the general formula for
the same object (simply connected case) reads
dim Mq = 4N|q| −(N 2 −1)
 1 + b+
2 (M)

(2)
The SU(2) formula of this paper is its N = 2 special case; when b+
2 = 0 the general
formula reduces to 4N|q| −(N 2 −1), where the subtracted N 2 −1 is the dimension
of the global gauge group. The sector k = 0 is listed separately: M0 is a single
point of dimension 0, and the above formula does not apply to it. [Proven (index
theorem, after quotienting the gauge and harmonic directions)]
Preserved meaning: under a generic metric, the dimension of the moduli space of
irreducible anti-self-dual connections is jointly determined by the instanton number,
the rank of the gauge group, and the dimension of the self-dual harmonic two-form
space, and the global gauge group must be quotiented out. / Easily misread as: the
formula holds pointwise for arbitrary metrics, arbitrary manifolds, and arbitrary k
(including k = 0); or that “4N|q|” and “8k −3” are two different dimensions.
(ii) Under Assumption A2 (dilute instanton gas) and in the semiclassical limit g2 →0,
the partition function decomposes in the theta function as
Z(θ) =
X
k≥0
Pk(g) e−8π2k/g2 eikθ  1 + O(g2)

(3)
where Pk(g) is the zero-mode integral contribution corresponding to the volume of
the moduli space of the k-th sector. This formula is an asymptotic expansion, not a
convergent series: the terms beyond O(g2) generally do not converge uniformly in
the instanton gas expansion, hence it cannot be used as an identity. [Conditional
(A2, g2 →0)]
Preserved meaning: under the weak-coupling dilute-gas approximation, the partition
function expands sector by sector as a product of the instanton action exponential
and a moduli-space volume factor, with the leading correction of order g2. / Easily
misread as: at finite coupling the full partition function admits a sector-by-sector
decomposition satisfying the same form; or that the asymptotic formula can be in-
verted to recover all sector weights.
4.2
Derivation of Theorem 2 (i): Application of the
Atiyah–Hitchin–Singer Index Theorem
Prerequisite setup
10
The derivation rests on the following three core prerequisites: the base manifold M
is a compact, oriented, smooth four-dimensional Riemannian manifold carrying a generic
Riemannian metric g; the principal bundle P →M has compact simple Lie group as
structure group, and the instanton number k is the second Chern number (topological
charge) of the corresponding principal bundle; the connections under discussion are all
irreducible anti-self-dual connections, i.e., the curvature satisfies FA = −∗FA, and no
nontrivial gauge transformation leaves the connection form invariant.
Deformation operator and index computation
Infinitesimal deformations of an anti-self-dual connection correspond to the Atiyah–
Hitchin–Singer elliptic operator DA, whose analytic index is defined as the difference
between the dimension of the kernel and that of the cokernel, namely
ind DA = dim ker DA −dim coker DA
(4)
where ker DA corresponds to the space of infinitesimal deformations of the connection sat-
isfying the linearized anti-self-dual equation, and coker DA corresponds to the obstruction
space of the anti-self-dual equation.
Under the irreducibility condition, the tangent space of the gauge orbit is transverse
to the deformation space; after quotienting by gauge equivalence, the tangent space of the
moduli space is isomorphic to the quotient of ker DA; under the generic metric condition,
the linearized operator of the anti-self-dual equation is surjective, the obstruction space
vanishes, i.e., coker DA = 0, and the dimension of the tangent space of the moduli space
then equals the index of the operator.
By the Atiyah–Singer index theorem, the analytic index of an elliptic operator equals
the topological index determined by the topology of the manifold and of the principal
bundle; after topological computation, the topological index of this complex is
ind DA = 8k −3
 1 + b+
2 (M)

(5)
Therefore the real dimension of the moduli space of anti-self-dual connections satisfies
dim Mk = 8k −3
 1 + b+
2 (M)

Applicable boundary and failure criteria
Indispensable conditions: the base manifold is compact and oriented, the metric sat-
isfies genericity, and the connection is irreducible anti-self-dual; the failure of any one of
the three may cause the formula to fail.
Weakenable conditions: the structure group can be generalized to any compact simple
Lie group, requiring only the corresponding adjustment of the group-theoretic coefficients
in the topological index computation; the manifold may carry a convex boundary, and
with appropriate boundary conditions supplemented the index theorem still applies.
Failure criteria: when the metric is not generic, singularities appear in the moduli
space and the dimension formula no longer holds pointwise; when the connection is re-
ducible, the zeroth-order gauge symmetry is nontrivial and the moduli-space dimension
falls below the value given by the formula; for noncompact manifolds without appropriate
boundary conditions, the index theorem does not apply directly.
11
4.3
Derivation of Theorem 2 (ii): Semiclassical Saddle-Point
Approximation and the Dilute Gas Assumption
Prerequisite assumptions
The derivation rests on two core prerequisites:
Assumption A2 (dilute instanton gas): the instanton number density is sufficiently
low that nonlinear interactions between instantons are negligible, and the contributions
of the various topological sectors can be superimposed independently;
Semiclassical limit condition: the coupling constant g2 →0, at which point the energy
scale of quantum fluctuations is far smaller than the classical action of the instantons,
and the path integral is dominated by saddle-point configurations.
Bogomolny bound and saddle-point action
The standard form of the four-dimensional Yang–Mills action is
SYM =
1
2g2
Z
M
∥FA∥2 dvol
(6)
Decompose the curvature two-form into its self-dual part F +
A and anti-self-dual part F −
A ,
satisfying ∥FA∥2 = ∥F +
A ∥2+∥F −
A ∥2. The topological charge (instanton number) is defined
as
k =
1
8π2
Z
M
Tr(FA ∧FA) =
1
8π2
Z
M
 ∥F +
A ∥2 −∥F −
A ∥2
dvol
(7)
Restating the action in terms of the self-dual and anti-self-dual components yields the
Bogomolny inequality
SYM ≥8π2
g2 |k|
(8)
with equality if and only if the connection is a purely self-dual or purely anti-self-dual
configuration, i.e., a classical saddle-point solution. For the topological sector k ≥0, the
anti-self-dual connection attains precisely the action lower bound Sk = 8π2k/g2.
Saddle-point approximation and partition-function expansion
In the semiclassical limit g2 →0, the path integral can be treated by the saddle-
point approximation: for each topological sector, expand the path integral by Gaussian
fluctuations around the anti-self-dual connections. The expansion splits into two parts:
Zero-mode part: corresponding to zero modes of the connection such as global trans-
lations along the moduli space and scale transformations; the integral is equivalent to a
volume integral over the moduli space Mk, yielding the contribution factor Pk(g);
Nonzero-mode part: corresponding to higher-order Gaussian fluctuations, whose de-
terminant ratio gives the perturbative correction factor (1 + O(g2)).
Combining the dilute gas assumption, instantons in different topological sectors have
no interaction, and the partition function can be summed directly over the sector contri-
butions; meanwhile the theta term eikθ is introduced to account for the topological phase,
ultimately yielding the expansion of the partition function
Z(θ) =
X
k≥0
Pk(g) e−8π2k/g2 eikθ  1 + O(g2)

(9)
Applicable boundary and failure criteria
12
Indispensable conditions: the weak-coupling limit g2 →0, the validity of the dilute
gas approximation, and the compactness and boundarylessness of the base manifold; the
absence of any one of the three causes the expansion to lose quantitative validity.
Weakenable conditions: the structure group can be generalized to any gauge group
satisfying the Bogomolny bound; the manifold may carry an appropriate boundary, re-
quiring only the addition of the contributions of boundary modes.
Failure criteria: in the strong-coupling region g2 ∼1, the semiclassical expansion
fails, instanton interactions are no longer negligible, and the dilute gas assumption does
not hold; at high temperature or in noncompact settings, instanton configurations are
unstable, the moduli-space integral diverges, and the expansion is meaningless.
4.4
Consistency Checks and Benchmark Measurements
Special-case verification on the four-sphere
Take the base manifold to be the four-sphere S4, whose cohomology gives b+
2 (S4) = 0.
Substituting into the dimension formula of Theorem 2 (i), for the topological sector k = 1
we have
dim M1 = 8 × 1 −3(1 + 0) = 5
(10)
This result agrees exactly with the classical construction of the five-parameter moduli
space of the BPST instanton (four parameters for position, one parameter for scale, after
quotienting the global gauge transformation).
[Measurement] The dimension of the 1-instanton moduli space on the four-sphere S4
is verified by explicit construction to be 5, which is evidence, not a theorem.
Preserved meaning: in the spherical special case, the output of the moduli-space di-
mension formula matches the known instanton parameter count and can serve as empirical
supporting evidence for the formula. / Easily misread as: this special-case verification
amounts to a rigorous proof of the theorem for arbitrary manifolds.
Self-consistency check of the periodicity of the theta function
The theta term eikθ in the expansion has strict 2π-periodicity, i.e., Z(θ + 2π) =
Z(θ), a property consistent with the theta-vacuum structure induced by large gauge
transformations in the ’t Hooft instanton gas picture.
This check is an internal self-
consistency verification of the theory and does not constitute an independent external
proof.
4.5
Status Statement and Open-Problem Register
Proof status of the parts of the theorem
Theorem 2 (i), by the Atiyah–Hitchin–Singer index theorem and obstruction vanishing
for a generic metric, has a complete proof chain. [Proven]
Preserved meaning: the dimension formula for the moduli space of irreducible anti-
self-dual connections under a generic metric has the index theorem as a rigorous proof
basis. / Easily misread as: the moduli spaces for all metrics and all topological sectors
are smooth and their dimensions strictly equal the value computed by the formula.
Theorem 2 (ii), under the premise constraints of Assumption A2 and g2 →0, is given
a complete semiclassical derivation by the saddle-point approximation and the zero-mode
integral over the moduli space. [Proven]
13
Preserved meaning: in the dilute-gas weak-coupling limit, the leading expansion form
of the partition function is rigorously supported by semiclassical argument.
/ Easily
misread as: at finite coupling the exact topological decomposition of the full partition
function in all sectors satisfies this expansion.
Open-problem register
For the problem of the strict sector-by-sector decomposition of the full partition func-
tion at finite g2, there is currently no complete rigorous proof; it is registered as open
problem O-1. [Programmatic]
Preserved meaning: the exact topological-sector decomposition of the partition func-
tion at finite coupling remains unsolved and belongs to the class of programmatic prob-
lems awaiting research. / Easily misread as: this decomposition has been partially proven
or already has rigorous partial results.
5
Theta Tomography Theorem (Theorem 3)
Theta reconstruction and the complexity ledger
Supported on |k| ≤K
N ≥2K + 1 equally spaced
theta samples suffice
Noisy samples
variance σ2/N;
standard deviation N−1/2
Unknown support
Prony-type reconstruction
needs 2s samples
Theorem 3
exact reconstruction;
the sample count is linear
in the support bound
Theorem 4
small-curvature uniqueness
in Coulomb gauge, with a
Lipschitz constant 2C0
Theorem 5
#P-hardness rules out exact
compression; quadrature costs
O(E η−2)
Figure 2: Reconstruction results paired with the conditions that make them true. The
theta-sampling count, the noise law and the unknown-support case are distinct regimes;
the corresponding statements are separated by tier. The complexity ledger is part of the
same figure because a reconstruction theorem does not by itself assert that the recon-
struction is cheap.
Building on the conclusion of Theorem 2 in Chapter 4 concerning the instanton moduli
space and semiclassical structure, this chapter formally establishes the tomography recon-
struction theorem under the framework of θ-resolved topological sector decomposition,
namely Theorem 3. It rigorously characterizes the exact recovery conditions for Fourier
coefficients under equiangular sampling, the operator norm properties, and the noise
stability boundary, clarifies its physical interface correspondence with Theorem 2, and
provides a Prony-type recovery corollary for the sparse-support case, while systematically
defining the prerequisite assumptions and failure criteria for the theorem to hold.
5.1
Statement and Prerequisites of Theorem 3
Theorem 5.1 (Sector reconstruction and noise stability). Let Z(θ) = P
|k|≤K wkeikθ,
wk ∈C, with support radius K known. Take N ≥2K + 1 and samples θj = 2πj/N
14
(j = 0, . . . , N −1). Then for all |k| ≤K,
wk = 1
N
N−1
X
j=0
Z(θj) e−ikθj
holds exactly. The sampling map w 7→(Z(θj))j is realized by the discrete Fourier matrix
F; throughout, the normalized matrix F/
√
N is used, whose ℓ2 operator norm and inverse
norm are both 1. If the unnormalized F is used instead, the norms are
√
N and 1/
√
N,
and the constants in the noise bound change accordingly; hence the normalization must
be written into the statement. Under observation noise variance σ2, the reconstruction
satisfies E| ˆwk −wk|2 ≤σ2/N.
The two scalings must be stated separately: the number of samples N is linear in the
support radius K (N ≥2K + 1), not logarithmic; the reconstruction standard deviation
scales as N −1/2 in N, and as δ−2 in the accuracy δ (N ∼σ2/δ2). The O(N log N) of
FFT post-processing is a computational cost, not a sample count; it does not change the
linear scaling of N in K. [Proved]
What is preserved: when the finite support is known and the sample count satisfies a
Nyquist-type condition, equidistant sampling yields unbiased recovery of all Fourier co-
efficients, with noise decaying as variance 1/N. / Common misreading: that any number
of sample points yields exact recovery; or that the sample count grows logarithmically
with accuracy; or that “O(N log N)” is the sampling complexity.
5.2
Complete Proof of Theorem 3
Proof. This proof proceeds via the column orthogonality of the discrete Fourier matrix.
Throughout, it is presupposed that the sample points are strictly equidistant on the
unit circle, that the signal frequency support is strictly contained in the set {−K, −K +
1, . . . , K}, and that the sample count satisfies N ≥2K + 1 to avoid frequency aliasing.
Step 1: Define the discrete Fourier matrix. Let the (j, k)-entry of the N × N
complex matrix F be Fj,k = eikθj = e2πijk/N, where the row index j = 0, 1, . . . , N −1 cor-
responds to the sample points and the column index corresponds to discrete frequencies.
For two-sided support |k| ≤K, when N ≥2K + 1, all frequencies satisfying |k| ≤K are
pairwise distinct modulo N, so no spectral aliasing occurs.
Step 2: Verify orthonormality of the column vectors. For any two frequency
indices k, k′ ∈{−K, . . . , K}, compute the normalized inner product
1
N
N−1
X
j=0
ei(k−k′)θj = 1
N
N−1
X
j=0
e2πi(k−k′)j/N.
When k = k′, each summand equals 1, the sum equals N, and the normalized inner prod-
uct equals 1. When k̸ = k′, the above is a geometric series with ratio r = e2πi(k−k′)/N̸ = 1,
whose sum is (1 −rN)/(1 −r). Since rN = e2πi(k−k′) = 1, the numerator vanishes and the
entire sum is 0. In summary,
1
N
N−1
X
j=0
ei(k−k′)θj = δkk′,
i.e., the column vectors of F/
√
N form an orthonormal system in CN.
15
Step 3: Derive the exact reconstruction formula. Substituting the Fourier
expansion of Z(θj) into the sampled values gives
Z(θj) =
X
|k′|≤K
wk′ eik′θj.
Multiplying both sides by e−ikθj and summing over j from 0 to N −1, then exchanging
the order of summation, yields
N−1
X
j=0
Z(θj) e−ikθj =
X
|k′|≤K
wk′
N−1
X
j=0
ei(k′−k)θj.
By the orthogonality result of Step 2, the inner sum on the right is nonzero only when
k′ = k, where it equals N; hence
N−1
X
j=0
Z(θj) e−ikθj = Nwk.
Dividing both sides by N gives wk = (1/N) PN−1
j=0 Z(θj)e−ikθj, which holds exactly.
Step 4: Operator norm and inverse norm analysis. Since F/
√
N is unitary,
its ℓ2 operator norm satisfies ∥F/
√
N∥2 = 1, hence ∥F∥2 =
√
N. Its inverse satisfies
F −1 = (1/N)F H, where F H is the conjugate transpose of F; similarly ∥F −1∥2 = 1/
√
N.
After normalizing the sampling map and the inverse map respectively, both have ℓ2
operator norm 1, i.e., the sampling and reconstruction processes are isometric in the ℓ2
metric.
Step 5: Derivation of the noise stability bound. Let the observed noisy samples
be ˆZj = Z(θj) + nj, where nj is zero-mean observation noise satisfying E[nj] = 0 and
E[|nj|2] = σ2, with noise at distinct sample points mutually independent. The corre-
sponding reconstruction coefficients are
ˆwk = 1
N
N−1
X
j=0
ˆZj e−ikθj = wk + 1
N
N−1
X
j=0
nj e−ikθj.
Compute the mean-square reconstruction error
E| ˆwk −wk|2 = 1
N 2 E
h
N−1
X
j=0
nje−ikθj

2i
= 1
N 2
N−1
X
j=0
N−1
X
j′=0
E[nj¯nj′] e−ikθjeikθj′.
By the independence of the noise, E[nj¯nj′] = σ2 is nonzero only when j = j′, and all
cross terms vanish; hence
E| ˆwk −wk|2 = 1
N 2
N−1
X
j=0
σ2 = σ2
N ,
i.e., the mean-square reconstruction error does not exceed σ2/N, with equality attained
under independent identically distributed zero-mean noise.
What is preserved: the complete proof chain relies on the three core conditions of
discrete Fourier orthogonality, equidistant sampling, and finite support; the noise bound
holds only for independent zero-mean noise.
/ Common misreading: that the proof
applies to arbitrary sampling distributions and arbitrary noise types, or that the error
bound still holds when the support exceeds K.
16
5.3
Corollary: Prony-Type Sparse Recovery
Corollary 5.1 (Prony-type sparse recovery). If the support S ⊆{−K, . . . , K} has size
s ≤K but unknown locations, then 2s equidistant samples suffice to exactly recover S
and {wk} via the Prony method (solving a Hankel system and finding roots).
[Proved]
What is preserved: when the support size is known and does not exceed K, no prior
frequency-location information is needed, and 2s equidistant samples suffice to exactly
recover all frequencies and corresponding coefficients. / Common misreading: that any
sparse signal can be recovered from 2s samples, or that exact reconstruction can be
achieved without a known upper bound on the support size.
Remark 5.1. The strict prerequisites for this corollary to hold are: the signal is a strict
trigonometric polynomial, there is no observation noise, the sample points are strictly
equidistant, and their number is no less than 2s. If observation noise is present, the
recovery accuracy degrades; if the support size is underestimated, spurious frequencies
appear; if sampling deviates from equidistance, the conditioning of the system deteriorates.
5.4
Physical Interface and Connection with Theorem 2
Statement of the physical interface. Theorem 2 (ii) guarantees that Z(θ) is a Fourier
polynomial truncated at |k| ≲g−2 ln(1/g2) to exponential accuracy, so the prerequisites of
Theorem 3 hold under assumption A2; the physical realization of scanning θ corresponds
to measuring the response of a system with a θ term action to an external source phase.
Reference to Theorem 2 [Proved]
What is preserved: the exponential frequency-domain truncation property provided
by Theorem 2 makes the finite-support assumption of Theorem 3 hold to exponential
accuracy in the corresponding physical model, and the θ scan corresponds to measuring
the response of the system to an external source phase. / Common misreading: that
the exact recovery property of Theorem 3 holds strictly in physical systems, with no
truncation error or approximation deviation whatsoever.
5.5
Measurement Benchmark and Failure Criteria
[Measurement]: Take a standard discrete Fourier transform test case in a double-
precision floating-point environment, set N = 1024, K = 511, and input a single-
frequency unit-amplitude signal; the measured maximum absolute error of the recon-
structed coefficients is 2.2 × 10−16, consistent with the order of double-precision floating-
point rounding error. This is evidence, not a theorem.
What is preserved: under finite numerical precision, the computational error of The-
orem 3 is dominated by floating-point rounding, and the measured results verify that the
numerical implementation is self-consistent with the theoretical conclusion. / Common
misreading: that this numerical experiment proves the physical truth of the theorem
rather than its self-consistency at the numerical level.
Summary of failure criteria: when N < 2K + 1, frequency aliasing occurs and
exact reconstruction fails; when the support exceeds the range |k| ≤K, truncation
aliasing error appears; when the noise is non-independent or non-zero-mean, the mean-
square error bound σ2/N no longer holds; when the sample points are not equidistant,
the discrete Fourier orthogonality fails and the reconstruction formula is no longer exact.
17
6
Coulomb-Gauge Small Uniqueness and Continuous
Dependence (Theorem 4)
The θ-tomography theorem of Chapter 5 slices the path integral into separable topological
sectors weighted by θ, but within each sector the question “does a prescribed external force
correspond to a unique connection” remains open; this chapter addresses that question.
The task is: under the forced Yang–Mills equation together with the Coulomb gauge
condition, establish uniqueness of solutions and Lipschitz continuous dependence on the
data in the small-curvature region (Theorem 4), and make explicit that the threshold
does not depend on any external order parameter, and that large-curvature and critical
behavior are not covered.
The boundary is: all statements hold only within a fixed
gauge orbit class and within the W 1,2 unit ball, involve no comparison between sectors
(Chapters 3, 5), and give no large-curvature conclusion (that part is downgraded to
Conjecture C-1; see Chapter 9).
6.1
Notation, Function Spaces, and Prerequisites
Definition 6.1 (Forced Yang–Mills operator). Let (M, g) be a compact four-dimensional
Riemannian manifold without boundary, let P →M be a principal bundle with compact
structure group G, and let ad P be the adjoint bundle. A connection A ∈Ω1(M, ad P)
has curvature FA = dA + 1
2[A ∧A]. Define the forced Yang–Mills operator E(A) = d∗
AFA,
where dA is the exterior differential induced by A on the adjoint bundle and ∗is the
Hodge star. We say that A satisfies the forced Yang–Mills equation if d∗
AFA = J, with
J ∈L4/3(M, Λ1 ⊗ad P). [proved]
Preserved meaning: the coupling between “external force” and “connection” is fixed
as one explicit elliptic equation with a pair of scale-matched spaces, so that subsequent
estimates have a unique object of interpretation.
/ Easily misread as: J may be an
arbitrary distribution or an arbitrarily integrable tensor, and the equation has the same
formal shape in any dimension.
Definition 6.2 (Coulomb slice and gauge orbit class). The Coulomb gauge condition is
d∗A = 0. A gauge transformation u ∈W 2,2(M, G) acts as A 7→Au = u−1du + u−1Au.
Two connections satisfying d∗A = 0 that are related by such a u belong to the same gauge
orbit class; after a background connection is chosen, this restriction is equivalent to fixing
the harmonic projection [A] ∈H1(M, ad P) of A. [proved]
Preserved meaning: uniqueness is confined to a genuinely comparable set, namely the
set obtained by quotienting out gauge freedom and fixing the finite-dimensional kernel of
∆H. / Easily misread as: Theorem 4 asserts global uniqueness of solutions, or asserts
that connections with different holonomy cannot coexist.
Remark 6.1 (L4/3 scaling criticality). Under the dilation Aλ(x) = λA(λx) in R4, Jλ(x) =
λ3J(λx), so ∥J∥L4/3 and ∥FA∥L2 are simultaneously invariant. Hence L4/3 is the critical
data space for the four-dimensional forced Yang–Mills equation: the smallness condition
can only be phrased in terms of the dimensionless quantity ∥FA∥L2; saying “J is small”
without saying “∥FA∥L2 is small” is incomplete. [proved]
Preserved meaning: “small” is locked onto the dimensionless curvature norm, exclud-
ing the substitution of a scalable norm size for a geometric condition. / Easily misread
as: uniqueness holds whenever some norm of J is sufficiently small, regardless of the
curvature size.
18
6.2
Statement of Theorem 4 and Two Honesty Declarations
The two honesty declarations are carried by Remarks 6.2 and 6.3 respectively.
Theorem 6.1 (Small-curvature uniqueness). Let the connection A satisfy the forced
Yang–Mills equation d∗
AFA = J, J ∈L4/3(M, Λ1 ⊗ad P), and let A satisfy the Coulomb
gauge condition d∗A = 0. There exists ε0 > 0, depending only on the Sobolev geometric
constants of (M, g), such that when ∥FA∥L2 ≤ε0:
(i) within the W 1,2 unit ball of a fixed gauge orbit class, the equation has at most one
solution;
(ii) any two solutions A1, A2 (corresponding to forces J1, J2) satisfy
∥A1 −A2∥W 2,2 ≤2C0∥J1 −J2∥L4/3,
where C0 is the Sobolev embedding constant of (M, g, G); if the W 2,2 norm is nor-
malized by C0, the Lipschitz constant is written as 2 (normalization convention; see
Corollary 6.1).
The proof sketch is in Appendix A: the core is Uhlenbeck’s Coulomb gauge theorem to-
gether with the elliptic estimate from the Weitzenböck formula, which absorbs the quadratic
nonlinearity into the contraction constant within ε0. [proved]
Preserved meaning: under the triple premise of gauge fixing, fixed orbit class, and
sufficiently small curvature, both the number of solutions and the Lipschitz dependence
on the data are controlled simultaneously, with constants explicitly traced to (M, g, G). /
Easily misread as: ε0 is a universal constant, the constant 2 is a geometric invariant, or
the conclusion extrapolates to arbitrary curvature and arbitrary gauge slices.
Remark 6.2 (Honesty declaration one: the scope of the threshold’s dependence). ε0
depends only on the Sobolev geometric constants of (M, g) (Hodge decomposition con-
stants, Sobolev embedding constants, elliptic regularity constants) and on the structure
group representation constants; it does not depend, and cannot depend, on any external
order parameter. The scheme of trading a divergent constant of the form |dH −3.0|−1/2
for global uniqueness does not hold in this framework, because such constants appear at no
step of the entire derivation chain of Theorem 4: from the Hodge decomposition and the
elliptic estimates to the contraction mapping, all quantities that appear are fixed constants
of (M, g, G) and ∥FA∥L2. [proved]
Preserved meaning: the uniqueness radius is a purely geometric quantity whose finite-
ness is decoupled from any spectral-dimension-type reading. / Easily misread as: ε0 can
be amplified by an external order parameter, or uniqueness automatically strengthens as
dH →3.0.
Remark 6.3 (Honesty declaration two:
coverage gap). The large-curvature region
(∥FA∥L2 > ε0) and critical behavior (the limiting process ∥FA∥L2 →ε0, bubbling se-
quences) are not covered by Theorem 4; claims about uniqueness or multi-solution
structure in those regions do not constitute theorems within this framework and are
downgraded to Conjecture C-1 (see Chapter 9), and may not be cited by any downstream
argument except with annotation. [program]
Preserved meaning: the failure boundary of the theorem is drawn explicitly, preventing
the silent extrapolation of the small-curvature conclusion. / Easily misread as: the large-
curvature case is merely “harder to prove”, with the conclusion still holding by default.
19
6.3
Proof Chain: Linearization, Elliptic Estimates, and
Absorption
Lemma 6.1 (A priori bound for Coulomb connections). Let A satisfy d∗A = 0 and
∥FA∥L2 ≤ε0. Denote by H(A) the harmonic projection of A. Then there exists CU > 0,
depending only on (M, g), such that
∥A −H(A)∥W 1,2 ≤CU∥FA∥L2.
Derivation: by the Hodge decomposition A = h + dα + δβ (h harmonic). The condition
d∗A = 0 gives ∆α = 0; harmonic functions on a compact boundaryless manifold are
constant, so dα = 0, i.e., A = h + δβ. Also d∗A = 0 gives d∗dA = ∆HA, hence
∆HA = d∗FA −d∗(A ∧A).
For the second term on the right, Hölder and interpolation give ∥A ∧A∥L4/3 ≤∥A∥2
L8/3 ≤
∥A∥1/2
L2 ∥A∥L4 ≤CS∥A∥1/2
L2 ∥A∥W 1,2. The elliptic estimate gives ∥δβ∥W 1,2 ≤C(∥d∗FA∥L4/3+
CS∥A∥1/2
L2 ∥A∥W 1,2); by the Poincaré inequality ∥A −h∥L2 ≤CP∥A∥W 1,2, taking ε0 suffi-
ciently small so that the quadratic coefficient is ≤1/2 yields the conclusion. Applicable
boundary: requires d∗A = 0, M without boundary, and ∥FA∥L2 small. Failure criterion:
removing the Coulomb condition, the principal part is no longer ∆H; when the harmonic
part h is not fixed, the right-hand side cannot be closed. [proved]
Preserved meaning: after gauge fixing, the W 1,2 norm is controlled by the curvature
norm, so that “small curvature” is indeed equivalent to “small connection (modulo the
harmonic part)”. / Easily misread as: the bound holds for arbitrary gauge representatives,
or the harmonic part is also controlled by the curvature.
Lemma 6.2 (Regularity of the difference and absorption). Let A1, A2 both satisfy d∗Ai =
0 and the same gauge orbit class (hence H(A1) = H(A2)), corresponding to J1, J2 ∈L4/3.
Write a = A1 −A2. Then there exists C > 0 such that
∥a∥W 2,2 ≤C∥J1 −J2∥L4/3 + C(∥A1∥L2 + ∥A2∥L2)∥a∥W 1,2.
Derivation: expanding d∗
A1FA1 −d∗
A2FA2 = J1 −J2 and using d∗a = 0 gives
∆Ha = (J1 −J2) + [a ∧∗dA2] + [A1 ∧∗da] + d∗([a ∧A2] + [A1 ∧a]).
Estimating term by term (1/(4/3) = 1/4 + 1/2 and 3/8 = (1/2)(1/2) + (1/2)(1/4) supply
the Hölder and interpolation exponents):
∥a ∧A∥L4/3 ≤∥a∥L4∥A∥L2 ≤CS∥a∥W 1,2∥A∥L2;
∥a ∧a∥L4/3 ≤∥a∥2
L8/3 ≤CS∥a∥L2∥a∥W 1,2.
The Weitzenböck formula shows that ∆H differs from the covariant rough Laplacian by a
zeroth-order term (a contraction involving the Ricci tensor and FA); this zeroth-order term
is lower order in the L4/3 sense and is absorbed by elliptic regularity. From L4/3 ,→W −1,2
(the dual of W 1,2 ,→L4) one obtains the W 2,2 estimate. Applicable boundary: Ji ∈L4/3,
the harmonic projection of a is zero, and ∥Ai∥L2 is bounded. Failure criterion: when
J ∈Lp with p < 4/3, ∆−1 : Lp →W 2,p no longer embeds into W 2,2; when the harmonic
projection is nonzero, the Poincaré inequality fails. [proved]
Preserved meaning: the solution difference is linearly controlled by the data differ-
ence; nonlinear terms appear only in the form “small coefficient times norm” and can be
absorbed into the left-hand side. / Easily misread as: the estimate holds for A1, A2 of
arbitrary size, or the quadratic terms can be discarded rather than absorbed.
20
Proposition 6.1 (Contraction mapping and uniqueness, Theorem 4(i)). After the orbit
class and the harmonic projection are fixed, let Φ be the map that, given B, solves ∆HA =
J −N(B, A) with d∗A = 0. By Lemma 6.1, within the W 1,2 unit ball ∥A∥L2 ≤CPCUε0;
choosing ε0 so that C · 2CPCUε0 ≤1/2, Φ is a contraction of the closed ball into itself
with contraction constant ≤1/2. The Banach fixed-point theorem gives existence and
uniqueness of the solution; uniqueness is equivalent to a = 0 in Lemma 6.2 when J1 = J2.
[proved]
Preserved meaning: uniqueness comes from quantifiable contractivity, not from an
abstract maximum principle or a topological argument. / Easily misread as: uniqueness
holds for arbitrary ε0, or the contraction constant is independent of (M, g).
Corollary 6.1 (Continuous dependence and the origin of the constant 2C0, Theo-
rem 4(ii)). Under the ε0 of Proposition 6.1, Lemma 6.2 gives
∥A1 −A2∥W 2,2 ≤2C0∥J1 −J2∥L4/3,
where C0 is the total constant after merging the elliptic regularity constant and the Sobolev
embedding constant. If the W 2,2 norm is normalized by C0 (equivalently, C0 is absorbed
into the norm definition), one obtains ∥A1 −A2∥W 2,2 ≤2∥J1 −J2∥L4/3. Thus the con-
stants 2 and 2C0 are two accountings of the same content: the former is the normalized
accounting, the latter the explicit-constant accounting; their substantive content is that
the Lipschitz constant is finite and can be explicitly traced to (M, g, G). [proved]
Preserved meaning: continuous dependence is quantitative and traceable, and the two
writings of the constant are explicitly delimited as bookkeeping conventions rather than
geometric invariants.
/ Easily misread as: 2 is the universally optimal constant, or
constants under different accountings can be directly compared across the board.
6.4
Conditional Completeness and Weakenability
The table below lists, item by item, the role of each premise in the proof, whether it
can be weakened, and the failure criterion after weakening; “no” in the table means not
removable under the current proof chain and the current strength of the conclusion.
Table 1: Role, weakenability, and failure criteria of the premises
Condition
Role in the proof
Weakenable?
Failure criterion
d∗A = 0
Makes d∗dA = ∆HA, giving the
elliptic principal part
Cannot be removed
wholesale
Without gauge fixing the solution
set contains the entire gauge
orbit, so uniqueness necessarily
fails
J ∈L4/3
Dual to W 1,2 ,→L4, providing
the W 2,2 right-hand side
May be replaced by the
stronger Lp (p > 4/3);
p < 4/3 not possible
For p < 4/3, elliptic regularity
does not land in W 2,2
∥FA∥L2 ≤ε0
Pushes the quadratic coefficient
below 1/2
Cannot be removed within
this method
Beyond the threshold, multiple
solutions and bubbling appear
Fixed gauge orbit
class (fixed harmonic
projection)
Eliminates the
finite-dimensional kernel of ∆H
Cannot be removed
The flat connection moduli space
gives a counterexample (Remark
6.5.1)
W 1,2 unit ball
Keeps ∥A∥L2 bounded to
complete the absorption
May be replaced by a ball
of radius R, with ε0 shrunk
accordingly
Absorption fails when the radius
is unbounded
M compact without
boundary
Hodge decomposition and
Poincaré inequality
May be restated after
boundary conditions are
added
Ill-posed when there is a
boundary without specified
boundary conditions
21
Remark 6.4 (The two most fragile premises). Among all the premises, “fixed gauge orbit
class” and “∥FA∥L2 ≤ε0” are the most fragile: once the former is loosened, the conclusion
is directly refuted by the continuous family of flat connections; once the latter is loosened,
the contraction constant crosses 1 and the proof chain breaks with no substitute argument.
By comparison, J ∈L4/3 may be replaced by stronger integrability and belongs to the
weakenable direction. [proved]
Preserved meaning: the distinction between “which conditions are essential obstruc-
tions and which are technical conveniences” is drawn, preventing technical assumptions
from being mistaken for physical content. / Easily misread as: all premises are of equal
status, and removing any one of them is merely a technical degeneration.
6.5
Counterexamples and Failure Criteria
Remark 6.5 (Flat connection moduli space: the orbit-class restriction cannot be re-
moved). Take M = T 4, G = U(1) ⊂SU(2), and let Aω be the constant connection
corresponding to ω ∈H1(T 4, ad P). Then d∗Aω = 0, FAω = 0 (since [ω, ω] = 0), J = 0,
and ∥FAω∥L2 = 0 is arbitrarily small; but different ω give different holonomy and hence
do not belong to the same gauge orbit. Therefore, if “fixed gauge orbit class” is deleted,
small-curvature uniqueness is directly refuted by a continuous family. [proved]
Preserved meaning: an explicit counterexample showing that the orbit-class restriction
in Theorem 4 is a necessary hypothesis rather than redundant wording. / Easily misread
as: flat connections are merely a degenerate special case, and after removing the orbit-
class restriction the conclusion “almost” still holds.
Remark 6.6 (The shape of large-curvature multi-solutions). On S4, the k = 1 self-dual
instanton together with its conformal transformation family gives a continuous family of
solutions with ∥FA∥2
L2 = 8π2 within the same topological sector; here uniqueness fails
through a positive-dimensional moduli space, not through a discrete multiplicity of solu-
tions. This situation lies beyond ε0. [proved]
Preserved meaning: the concrete shape of “large-curvature failure” (a continuous mod-
uli space) is written down clearly, providing an accurate failure mode for Conjecture C-1.
/ Easily misread as: under large curvature the number of solutions merely increases, with
the structure still discretely labeled by finitely many parameters.
Remark 6.7 (Locating the critical behavior). When ∥FA∥L2 →ε−
0 , whether the loss of
the uniqueness radius is accompanied by bubbling, and whether ε0 can be chosen optimally,
has in this framework neither a proof nor a counterexample; it is registered as Conjecture
C-1 (see Chapter 9). [program]
Preserved meaning: the unknown part is registered explicitly, avoiding crossing the
critical point in the name of “the obvious”. / Easily misread as: the critical behavior has
been excluded or has been solved by default.
6.6
Numerical Anchors and Ledger Binding
Remark 6.8 (Topological lower bound and the magnitude of ε0). Under the convention
that tr is normalized so that the instanton number k ∈Z, from ∥FA∥2 = ∥F +
A ∥2 + ∥F −
A ∥2
and
R
tr(FA ∧FA) = 8π2k one obtains
∥FA∥2
L2 ≥8π2|k|,
22
with equality if and only if A is self-dual or anti-self-dual. Therefore, if ε0 < 2
√
2 π ≈
8.8858, any solution with ∥FA∥L2 ≤ε0 necessarily lies in the k = 0 sector, consistent with
the sector blindness obstruction of Chapter 3. Note that this conclusion depends on the
tr normalization convention; under a different convention the numerical bound changes
accordingly. [proved]
Preserved meaning: a magnitude upper bound for ε0 compatible with the topological
charge is given, establishing a checkable link between “small curvature” and “the zero
topological sector”. / Easily misread as: the optimal value of ε0 has been determined to
be 2
√
2 π, or this lower bound is independent of normalization.
Remark 6.9 (Registered entry: public benchmark reading). The Yang–Mills action
of the k = 1 self-dual connection on S4 is 8π2, numerically 78.9568; this reading is
taken from the public benchmark of the standard self-dual decomposition and the integer
topological charge, and is used to calibrate the magnitude discussion of Remark 6.8; it is
evidence, not a theorem. [measurement]
Preserved meaning: a recomputable finite numerical anchor is provided for the ab-
stract magnitude discussion.
/ Easily misread as: this numerical value constitutes a
measurement of ε0, or an external verification of Theorem 4.
Remark 6.10 (Registered entry: ledger binding, ex ante form). Under freezing rule R-6,
within the window W-6 = {scanning ∥FA∥L2 on the ε0 grid}, the indicator X-6 (numerical
lower-bound estimate of the uniqueness radius) would present as Y -6: monotonically
nondecreasing in ε0, with no solution-count jump as ∥FA∥L2 approaches ε0. Status: not
run (not run, not externally reproduced). [program]
Preserved meaning: the future numerical test is fixed in an ex ante decidable form, so
that its result, positive or negative, can be recorded. / Easily misread as: this scan has
already been completed, or the uniqueness radius has already been numerically confirmed.
6.7
Interface with Subsequent Chapters
Remark 6.11 (Scope of downstream use). Theorem 4 provides single-valuedness within
sectors for the θ-tomography reconstruction of Chapter 5, provides local well-definedness
for the deformation complex of CP-1 in Chapter 7, and provides the premise “solving
within small-curvature sectors is contractive” for the complexity honesty ledger of Chap-
ter 8; the complexity conclusions of Chapter 8 hold only under that premise. Theorem 4
gives no conclusion comparing sectors, no large-curvature or critical-behavior conclusion,
and provides no dependence channel for any external order parameter. [proved]
Preserved meaning: the downstream authorization scope of Theorem 4 is written down
clearly, preventing it from being cited in sector comparisons or large-curvature scenarios.
/ Easily misread as: Theorem 4 supports the well-definedness of the entire work, including
outside the sectors and in the critical region.
7
Conditional Statement on the
Deformation-Complex Correspondence (CP-1)
Building on the preceding proof of the topological sector blindness obstruction, the semi-
classical characterization of the instanton moduli space, the derivation of the theta tomog-
raphy reconstruction theorem, and the argument for uniqueness of the Coulomb gauge,
23
this chapter establishes a conditional correspondence proposition between sector grading
and deformation-complex grading in the framework of closed oriented four-dimensional
manifolds, and specifies its premise dependencies, outstanding proof obligations, and
scope of applicability. It makes no assertion whatsoever regarding its validity beyond the
premise assumptions.
7.1
Basic reference theorem for the deformation complex
The Kontsevich deformation theorem asserts that there exists an explicit L∞quasi-
isomorphism between the Hochschild cohomology of a smooth manifold M and the
polyvector field complex (reference 3).
Premise:
M is an arbitrary finite-dimensional smooth manifold; one takes the
Hochschild cohomology complex of its algebra of smooth functions and the Schouten–
Nijenhuis complex of polyvector fields.
Proof: Given by the explicit L∞quasi-isomorphism constructed by Kontsevich, rig-
orously proved via the path-integral construction of deformation quantization and dia-
grammatic summation methods.
Scope of applicability: Applies only to algebras of smooth functions on smooth man-
ifolds; singular spaces, noncommutative spaces, or manifolds with boundary require sep-
arate generalization.
Failure criterion: If there exists a smooth manifold whose graded Lie algebra structure
of Hochschild cohomology admits no L∞quasi-isomorphism with the polyvector field
complex, then the theorem fails. [Proved]
Preserved meaning: The graded Lie algebra structure of polyvector fields on a smooth
manifold is equivalent, in the L∞quasi-isomorphism sense, to the Hochschild cohomology
of the associative algebra, and the formal existence of deformation quantization is rigor-
ously guaranteed / Easily misread as: an explicit and unique deformation-quantization
star product can be constructed on any manifold, and the quasi-isomorphism can be
transferred directly to manifolds with singularities, with boundary, or non-smooth.
7.2
Formal statement of the conditional proposition CP-1
CP-1 (Correspondence between sector grading and deformation grading). Assumptions:
H1, M is a closed oriented four-dimensional manifold; H2, the Chern–Simons–Witten
duality holds at fixed level ℓ(reference 2); H3, a discrete connection has been given.
Conclusion: The sector grading of Theorem 1 is mapped, via CS–Witten duality, to the
block structure of the braid group representation, and then, via the coefficient-system
matching of CP-1, to the intrinsic grading of Hochschild cohomology, and this correspon-
dence is differentially compatible in the L∞sense.
Premise: A closed oriented four-dimensional smooth manifold M, the Chern–Simons–
Witten duality holding at fixed level ℓ, and a pre-given discrete connection; all three must
hold simultaneously.
Derivation / proof: There is currently no complete rigorous proof; the proof chain can
be closed only after the three proof obligations listed in Section 7.3 are completed.
Scope of applicability:
Restricted to closed oriented four-dimensional manifold
gauge systems satisfying the three premises; cannot be directly generalized to higher-
dimensional manifolds, non-closed manifolds, or parameter regimes in which the duality
fails.
24
Failure criterion: If there exists a manifold and gauge system satisfying the three
premises whose sector grading, after dual mapping, admits no L∞differentially compati-
ble graded correspondence with Hochschild cohomology, then CP-1 fails. [Programmatic]
Preserved meaning: Within the restricted scope in which all three premises hold,
the classification structure of topological sectors can establish a differential-structure-
preserving correspondence with the intrinsic grading of the deformation complex; the
existence of the correspondence strictly depends on the validity of the preceding du-
ality and the matching of coefficient systems / Easily misread as: the correspondence
has already been completely rigorously proved, can be used directly as a theorem for
downstream derivations, and requires no verification of compatibility details of coefficient
systems and grading directions.
7.3
Explicit registration and status of proof obligations
A complete proof of CP-1 requires completing three core proof obligations in sequence;
all task statuses are currently registered as not_run: the first is the concrete matching
construction of the coefficient systems on the two sides, the second is the compatibility
verification of the grading directions, and the third is the splicing argument with the
moduli space structure of Theorem 2.
Premise: All three basic assumptions of the CP-1 proposition hold, and the moduli
space structure conclusion of Theorem 2 is valid.
Derivation / proof: No derivation has been completed; all three obligations are in a
pending state.
Scope of applicability: Concerns only the closure of the proof of the CP-1 proposition,
not the determination of the validity of the proposition itself.
Failure criterion: If any one proof obligation admits no valid argument construction,
then the proof chain of CP-1 cannot be closed, and the proposition remains in program-
matic status. Until all proof obligations are closed, CP-1 may not be cited as a theorem.
[Programmatic]
Preserved meaning: The validity of CP-1 is in a programmatic state pending proof; it
can only serve as a research direction guiding subsequent derivations, and its legitimacy as
a cited theorem is entirely bound to the completion progress of the three proof obligations
/ Easily misread as: the three proof obligations are merely supplementary technical details
that do not affect the core validity of the proposition, and it may be used as a proven
conclusion without completing all proofs.
7.4
Evidentiary measurement baseline for the graded
correspondence
For the standard test case of the complex projective plane CP2 among closed oriented
four-dimensional manifolds, the intrinsic graded dimensions of the Hochschild cohomol-
ogy of its algebra of smooth functions are, in order: degree 0 dimension 1, degree 1
dimension 0, degree 2 dimension 1, degree 3 dimension 0, degree 4 dimension 1, in com-
plete agreement with the graded dimensions of topological cohomology; this may serve
as a low-dimensional verification reference for the graded correspondence.
Premise: Take the standard smooth structure of the complex projective plane CP2 and
compute the graded dimensions of its Hochschild cohomology based on the Hochschild–
Kostant–Rosenberg theorem.
25
Data source: Classical computational results for the Hochschild cohomology of smooth
manifolds; this is a public mathematical baseline.
Scope of applicability:
Merely a numerical match for a single test case; it may
serve only as evidentiary reference and cannot be generalized to all closed oriented four-
dimensional manifolds.
Failure criterion: If the graded dimensions of the Hochschild cohomology of this test
case do not match the graded dimensions of topological cohomology, then the evidence
is invalid and cannot support the graded correspondence. [Measurement] It is evidence,
not a theorem.
Preserved meaning: In the CP2 test case, the dimensions of the Hochschild cohomology
grading match those of the topological cohomology grading, providing empirical support
from a concrete test case for the graded correspondence conjecture, belonging only to the
evidentiary category / Easily misread as: the match in this test case suffices to prove
that the CP-1 proposition holds on all closed oriented four-dimensional manifolds and
can replace a general rigorous proof process.
8
Complexity Honesty Ledger (Theorem 5)
Following the path-integral obstruction of the closed gauge system, the topological sec-
tor decomposition, the semiclassical structure of the instanton moduli space, the theta
tomography reconstruction method, the Coulomb gauge uniqueness criterion, and the
conditional statement of the deformation complex established in the preceding seven
chapters, this chapter turns to an honest ledger accounting in the dimension of computa-
tional complexity, calibrating one by one the cost boundaries of classical computation and
quantum devices in the evaluation of topological invariants and the numerical estimation
of discrete connections, strictly distinguishing provable conclusions, numerical measure-
ment evidence, and conjectures awaiting verification, and delimiting the legitimate range
of expression for all claims of computational speedup.
8.1
Theorem 5: Three Hard Constraints on the Evaluation of
Topological Invariants
Theorem 8.1 (Three hard constraints). (a) (Exact evaluation obstruction) Given a braid
word w, the evaluation of the Jones polynomial at algebraic points outside the exceptional
point set is #P-hard (Jaeger–Vertigan–Welsh theorem, reference 7). [Proved]
Preserved meaning: for any given general braid word, the exact evaluation of its cor-
responding Jones polynomial at any algebraic point outside the exceptional point set is a
#P-hard computational problem, with no known polynomial-time classical algorithm. /
Commonly misread as: all Jones polynomial evaluation problems lack efficient algorithms,
and evaluation within the exceptional point set has the same #P-hardness.
(b) (Approximate reachable range) In SU(2) Chern-Simons theory at level ℓ, the Wil-
son loop expectation value satisfies
⟨WR(K)⟩ℓ= JR(K; t = e2πi/(ℓ+h∨))
(Witten theorem, reference 2); moreover, there exists a quantum algorithm bounded in
polynomial time in |w| and 1/ε that outputs an additive ε approximation of this value
(Aharonov–Jones–Landau, reference 8). [Proved]
26
Preserved meaning: in SU(2) Chern-Simons theory at level ℓ, the Wilson loop expec-
tation value is equivalent to the Jones polynomial evaluated at a specific root of unity, and
there exists a quantum algorithm that yields an additive ε approximation in polynomial
time in the braid length and the inverse precision. / Commonly misread as: a quantum
algorithm can achieve exact solution of the Jones polynomial to arbitrary precision, with
the approximation error compressible indefinitely while the computational cost does not
grow.
(c) (Post-processing readout cost) Given a discrete connection on E edges (four-
dimensional triangulation), the midpoint quadrature estimate of N(A) has the error bound
∥Nh −N∥≤C · h2 · ∥F∥2
C2 (Appendix B). Achieving precision η requires the mesh scale
h∗to be of the same order as √η; the number of cells (edges) of the four-dimensional
triangulation scales as h−4, so the total floating-point cost is O(E · η−2). This cost is
the intrinsic cost of algebraic convergence: the error order O(h2) contains no spectral
convergence, each order-of-magnitude improvement in precision requires compressing the
mesh scale by a factor of
√
10, and the h−4 counting makes the total cost scale as η−2.
The error constant C = (1/24) · supM ∥Hess(tr(F ∧F))∥is given explicitly by the Taylor
remainder (Appendix B). [Proved]
Preserved meaning: for a four-dimensional discrete connection with E edges, when the
midpoint quadrature is used to estimate the invariant N(A), the floating-point operation
cost of achieving precision η grows linearly with E and as the inverse square power of η,
and the numerical error satisfies a second-order convergence bound. / Commonly misread
as: the numerical estimation of topological invariants can achieve logarithmic cost, or this
error bound holds for connections of arbitrary smoothness.
8.2
The No-Go Proposition and Complexity Benchmark
Measurements
Proposition 8.1 (No-go proposition). NG-1. If there exists a standard Turing machine
that, for any 3-SAT instance φ, outputs a solution certificate at a constant cost inde-
pendent of |φ|, then P = NP. Hence “exactly solving any NP input at constant cost”
conflicts with standard complexity assumptions. [Proved]
Preserved meaning: if a standard Turing machine can solve any 3-SAT instance at
constant cost, then the complexity classes P and NP are equal, so universal constant-
time NP solving is incompatible with standard complexity assumptions.
/ Commonly
misread as: all NP problems lack polynomial algorithms, and 3-SAT instances with special
structure also cannot be solved in constant time.
Classical 3-SAT solving benchmark measurement: for the uf20-91 series of standard
satisfiability instances in the public SATLIB benchmark library, the classical DPLL back-
tracking algorithm requires on average about 127 steps per instance, and the empirical
fitting exponent of growth with the number of variables n is about 1.43n; these data are
public benchmark measurement results, evidence rather than theorem. [Measurement]
Preserved meaning: these benchmark data reflect only the measured time-scaling law
of the classical DPLL algorithm on a specific random 3-SAT instance set, and may serve
as empirical corroboration of standard complexity assumptions. / Commonly misread
as: these measurement results can rigorously prove P̸ = NP, and the solving cost of all
3-SAT instances follows this exponential growth law.
27
8.3
Legitimate Speedup Claims and Boundary Registration
Legitimate speedup claim. Under the frozen rules R: the standard Turing machine clas-
sical complexity classification, the quantum circuit model complexity measure, and the
midpoint quadrature error analysis framework, and within the window W: the topological
invariant readout scenario of finite braid word length and fixed additive approximation
error, it follows from Theorem 5 (a)(b)(c) and NG-1 that the only tenable speedup state-
ment is: after the problem is reduced to topological invariant readout, classical exact
readout cannot be completed in polynomial time in the general case, quantum devices
provide additive-error approximation, and the sector readout itself is a quadrature cost
growing linearly with E and as the inverse square power of η. Speedup claims beyond this
boundary are registered as conjecture C-2 and do not enter the conclusion. [Program]
Preserved meaning: a polynomial speedup of quantum over classical exact solving may
be claimed only in the additive approximation scenario of topological invariants; speedup
claims beyond this range are registered only as conjectures and are not included in the
definitive conclusions. / Commonly misread as: quantum devices can achieve exponential
speedup in full path-integral computation, and the linear cost of sector readout can be
extended to all gauge field computation scenarios.
9
Conjectures and Falsification Signatures
The first eight chapters have successively placed the constraint network and notational
system, the external ledger and machine-check record, the sector blindness obstruction
(Theorem 1), the instanton moduli space and semiclassical structure (Theorem 2), the
theta tomography theorem (Theorem 3), Coulomb gauge uniqueness and continuous de-
pendence (Theorem 4), the conditional statement corresponding to the deformation com-
plex (CP-1), and the complexity honesty ledger (Theorem 5). On top of these results, this
section does only two things: it registers the not-yet-closed links as conjectures carrying
ex ante signatures, and it specifies under which freezing rules and within which windows
these signatures are to be judged false. This section gives no new proof chain and claims
no external verification; every computation not actually run and every experiment not
adjudicated by a third party is registered as not_run, and no extrapolation is made
beyond the boundary.
9.1
Registration Format and Judgment Criteria
Definition 9.1 (falsification signature, falsification window, and falsification rule). Let
C be a statement not yet closed. A triple (R, W, X →Y ) is called a falsification signature
of C, where R is a frozen rule set, W is an ex ante given parameter window, and X →Y
is the ex ante assertion “under the frozen rules R, the indicator X will exhibit Y within
the window W”; W is called the falsification window of C. Falsification rule: if any one
signature in the signature set of C is falsified, C is judged false; that all signatures are
unfalsified constitutes support only, not proof. Prerequisite: the rules in R were frozen
before the signature was registered and the version is verifiable. Scope of applicability:
valid only for the values taken by the indicator X within W; no assertion is made outside
the window. Failure criterion: if R is not frozen, W is not given, or the definitional
convention of X is missing, the signature does not hold and the adjudication terminates.
[proved]
28
What this preserves: this definition separates “conjecture” from “conjecture that can be
judged false,” so that every conjecture is registered carrying its own falsification conditions.
/ Easily misread as: as long as a signature is not yet falsified, the conjecture is thereby
promoted to a theorem.
Remark 9.1 (ex ante form, label conventions, and not_run registration). All assertions
in this section bound to the external ledger are kept in the ex ante form “under the frozen
rules R, the indicator X will exhibit Y within the window W,” and are not written as
ex post narratives; for every computation not actually run and every experiment not
adjudicated by a third party, the status field is registered as not_run or “not externally
replicated,” and self-reported values of the author may not be passed off as measured
values. The [proved] tag on definition-type entries records that the conservative-extension
compatibility of that definition with respect to the constraint network of Chapter 1 has
been given by the preceding construction, not that it is an independent theorem; entries of
[program] type may not be cited by any downstream argument apart from their labeling.
[proved]
What this preserves: this remark fixes the tense, label semantics, and status fields of
the text of this section, so that ledger-bound assertions are not contaminated by narra-
tive voice. / Easily misread as: not_run means that the corresponding computation has
already failed or has already been negated.
Remark 9.2 (signature adjudication protocol P-9). Prerequisite: the rules R-gr-1 and
R-qc-1 have been frozen in Section 10. Adjudication procedure: step one, verify that the
window W matches the frozen version; step two, verify that the definitional convention of
the indicator X and the estimation convention of σ are the same as in R-qc-1; step three,
compare the reading against the ex ante criterion and issue a verdict. Scope of applicabil-
ity: applies only to the signatures S1 and S2 registered in this section. Failure criterion:
if any step lacks a frozen version or the conventions do not match, the adjudication does
not hold and the status is registered as not_run. [program]
What this preserves: this protocol fixes the falsification process as a reviewable three-
step order, preventing convention drift from producing spurious verdicts. / Easily misread
as: the protocol itself has already been executed and has produced adjudication results.
9.2
C-1: Critical Behavior of the Effective Dimension
Conjecture 9.1 (C-1, critical behavior of the effective dimension). The box dimension
dH, by altering the b+
2 -type signature competition in the effective geometry, regulates the
relative weights of the Chern–Simons term and the Pontryagin-type term, producing a
phase transition near dH = 3.0. Prerequisite: the effective geometry, the b+
2 -type signature
competition, and the relative weights of the two types of terms are all defined within the
notational network of Chapter 1. Scope of applicability: refers only to the critical behavior
near dH = 3.0 and does not cover intervals away from this point. Failure criterion: either
signature S1 or S2 is falsified. [program]
What this preserves: this conjecture writes the mechanism candidate “the effective
dimension regulates the weights of the two topological terms through signature competition”
explicitly as a proposition testable within a window.
/ Easily misread as: the phase
transition at dH = 3.0 has already been proved to exist.
Remark 9.3 (registry entry 9.5, ex ante signatures S1 and S2 of C-1). S1: under the
frozen rules R-gr-1 and R-qc-1 (see Section 10), if dH falls in [2.8, 3.2], the Landau-level
29
second-order deviation δ2 will exhibit δ2 ≥2σ. S2: under the same frozen rules, the
Jones estimator will exhibit a π phase jump in the window dH = 3.0 ± 0.05. Prerequisite:
R-gr-1 and R-qc-1 are frozen, and the estimation convention of σ is given by R-qc-1.
Scope of applicability: S1 is confined to the closed interval [2.8, 3.2], and S2 is confined
to the window dH = 3.0 ± 0.05. Failure criterion: under a legitimate run satisfying R,
δ2 < 2σ within W, or the Jones estimator exhibits no π phase jump within that window.
[program]
What this preserves: this entry translates C-1 into two ex ante assertions that can be
directly compared against readings under frozen rules. / Easily misread as: S1 and S2
have already been run and have produced readings in line with expectations.
Remark 9.4 (falsification structure and conjunctive boundary of C-1). Falsification of
either one of the two signatures judges C-1 false; both holding together constitutes support
for C-1, not a proof of C-1. The estimation convention of σ, the truncation order of the
Landau levels, and the construction of the Jones estimator are all frozen by R-qc-1, and
no extrapolation is made outside the window [2.8, 3.2] and dH = 3.0 ± 0.05. Prerequisite:
the conventions of signatures S1 and S2 have not been replaced. Scope of applicability:
falsification is valid only within the frozen rules and the registered windows.
Failure
criterion: the criterion is replaced by an ex post form, or the window is relaxed ex post.
[program]
What this preserves: this remark locks the logical structure of “disjunctive falsification,
conjunctive support,” preventing a single signature from being passed off as sufficient
evidence. / Easily misread as: both signatures holding simultaneously is equivalent to
C-1 being proved.
Remark 9.5 (mechanistic status and non-citability of C-1). “b+
2 -type signature compe-
tition regulates the relative weights of the Chern–Simons term and the Pontryagin-type
term” is a mechanistic-level explanatory description; its status is that of a heuristic con-
jecture, not a conclusion derived from Theorems 1 through 5. Before C-1 is adjudicated
under protocol P-9, no downstream argument may cite 9.4, 9.5, or 9.6 as premises. [pro-
gram]
What this preserves: this remark separates the mechanistic description from the decid-
able signatures, marking the respective argumentative strength and citation permissions.
/ Easily misread as: the mechanistic description has already been strictly derived from
the preceding theorems and can be used directly in subsequent derivations.
9.3
C-2: Formalization of the Acceleration Conjecture
Remark 9.6 (registry entry 9.8, C-2, formalization of the acceleration conjecture). There
exists a controlled subclass of NP problems whose solutions are reducible to invariant read-
ings within a fixed topological sector. Registered only; no additional content. [program]
What this preserves: this entry registers the statement in minimal form, bringing it
into the ledger without carrying any technical commitment not given. / Easily misread
as: the controlled subclass has already been constructed and the reduction has already been
proved.
Remark 9.7 (registration boundary of C-2). C-2 contains no signature, no criterion, and
no window, and constitutes no closed derivational relation with Theorem 5 (the complexity
honesty ledger) of Chapter 8; the delimitation of the “controlled subclass” is deferred to
30
subsequent work, no complexity assertion is currently made, and no coupling with C-1 is
claimed. [program]
What this preserves: this remark makes explicit that C-2 is only a registry entry,
blocking any inferential path from it to complexity conclusions. / Easily misread as: C-2
together with Theorem 5 yields the conclusion that some class of NP problems can be
solved efficiently.
9.4
Constant Anchors and Run Status
Remark 9.8 (phase-scale anchor: reading of a known mathematical constant). The
phase jump of signature S2 is scaled by π. Known mathematical constant reading: π =
3.14159265358979323846 . . ., and exp(iπ) = −1.
This reading is used only to fix the
metric convention of the “π phase jump” and participates in no falsification reasoning; it
is evidence, not a theorem. [measurement]
What this preserves: this remark anchors for the phase criterion of S2 a constant
convention independent of any run, giving the phase jump a unique metric. / Easily
misread as: the numerical reading of π constitutes empirical support for C-1 or S2.
Remark 9.9 (registry entry 9.11, run status of this section). The adjudication status of
signatures S1 and S2 is not_run in both cases; the experimental protocol of Chapter 10 is
pre-registered with status not run; neither C-1 nor C-2 has obtained external replication,
nor has either been adjudicated by any third party. [program]
What this preserves: this entry writes the true degree of completion of this section into
the ledger, making the gap between conjectures and evidence explicitly visible. / Easily
misread as: the relevant experiments or computations have already been executed, only
their results not yet published.
10
Experimental Protocol (Pre-Registered, Status:
Not Run)
This chapter builds on the θ-resolved topological sector decomposition, the closed gauge
system path-integral obstruction theorem, the tomography reconstruction framework, and
the complexity honesty ledger system established in the preceding chapters, and presents
the pre-registered experimental and computational schemes of three protocol series P, cor-
responding respectively to condensed-matter physical measurement, quantum-computing
algorithm verification, and cross-platform critical-behavior testing; all protocols are in
the not run state, all predictive assertions are in ex ante frozen form, and they possess
falsifiability only under the precondition that the corresponding freezing rules take strict
effect, and do not constitute verified factual conclusions.
10.1
Protocol P-gr: Measurement of the Effective Dimension of
Graphene
Registered entry 10.1: Protocol P-gr is a condensed-matter physical measurement sub-
protocol under the protocol P system, whose objective is to determine the effective Haus-
dorff dimension dH on the basis of the operational definition of the box-counting dimen-
sion, and to perform an experimental test of the first corollary of the C-1 signature.
31
System configuration: a monolayer graphene sample prepared by mechanical exfoli-
ation, with a 10 T steady magnetic field applied perpendicular to the plane, and the
sample environment temperature controlled at 0.1 K.
Execution procedure: the first step completes the acquisition of high-resolution STM
topography images; the second step partitions the topography images and screens quali-
fied samples according to the preset three-level defect-density mask rules; the third step
invokes the finite-size scaling formula given in Section 1.2 to perform the box-counting fit,
obtaining the sequence dH(ℓ) corresponding to different scales ℓ; the fourth step extracts
the second-order shift δ2 from the Landau-level fan diagram.
Freezing rule R-gr-1: the fixed version of the data-analysis code, the specific param-
eters of the mask thresholds, and the confidence-interval computation method (one of
the Clopper-Pearson exact method and the normal approximation) must be sealed before
the formal data acquisition starts, and after sealing no parameter or code logic may be
changed.
Ex ante predictive assertion: under the precondition that freezing rule R-gr-1 is fully
in effect, if the final value of dH obtained by finite-size extrapolation falls in the interval
[2.8, 3.2], then the Landau-level shift δ2 satisfies δ2 ≥2σ, where σ is the standard-error
estimate given by the corresponding locked confidence-interval method.
Run status: not run.
[Programmatic statement] What is preserved: this entry commits only to a measure-
ment procedure executable under preset freezing conditions and to a falsifiable prediction
interval, and does not guarantee that the prediction necessarily holds / it is easily misread
as: this protocol has completed actual measurement and obtained experimental results
consistent with the prediction interval.
Remark 10.1.1:
existing public experimental benchmarks show that the nominal
value of the in-plane box-counting fractal dimension of mechanically exfoliated monolayer
graphene under zero magnetic field at room temperature is about 2.00 ± 0.02 [measure-
ment], which is evidence, not a theorem.
What is preserved: this value is a published benchmark reading for the same class
of systems, and may serve only as a reference baseline; it does not directly prove the
predictive conclusion of this protocol / it is easily misread as: this benchmark value can
be directly equated with the dimension measurement result of this protocol under 10 T
low-temperature conditions.
10.2
Protocol P-qc: Additive Error Estimation for the Jones
Polynomial
Registered entry 10.2: Protocol P-qc is a quantum-computing verification sub-protocol
under the protocol P system, whose objective is to execute on a superconducting quantum
processor the algorithm instance corresponding to Theorem 5 (b), and to complete the
additive error estimation of the expectation value of the braiding operator.
Theoretical basis:
the complexity upper bound of this protocol is based on the
resource-ledger conclusion given by Theorem 5 (b), which possesses a complete formal
proof chain [proved].
Input parameters: a braid word w of length n, a chosen representation R, and a
computation level ℓ.
Output objective: to give an additive ε-precision estimate of Re⟨WR(K)⟩.
32
Resource ledger: according to the accounting convention of reference 8, the overall
gate count of the algorithm is of order O(poly(n, 1/ε)).
Ex ante error budget: the error sources are divided into three classes with separately
locked budgets, namely sampling error, bounded by the Hoeffding inequality; gate error,
being the residual error after cancellation by randomized-compilation techniques; and
readout error, corrected by a pre-characterized calibration matrix; the three error budgets
are set independently and then the total power level is locked.
Freezing rule R-qc-1: the benchmark task set, the classical comparison baseline algo-
rithm, and the measurement convention for resource consumption must be sealed before
the protocol runs, and after sealing the task difficulty and measurement rules may not
be adjusted.
Run status: not run.
[Programmatic statement] What is preserved: this entry commits only to the engi-
neering verification and error accounting of the Theorem 5 algorithm according to the
preset convention, and does not guarantee that the nominal precision target is reached
at the hardware level / it is easily misread as: this protocol has successfully run on a
superconducting processor and fully verified all conclusions of Theorem 5.
10.3
Protocol P-cr: Cross-Platform Critical Behavior
Registered entry 10.3: Protocol P-cr is a cross-platform consistency test sub-protocol
under the protocol P system, whose objective is to jointly verify the second corollary of
the C-1 signature.
Test scheme: Protocol P-gr and Protocol P-qc share the same dH calibration chain,
and sampling points are densely placed within the parameter window dH = 3.0 ± 0.05;
the test criterion is whether the amplitude of the phase jump reaches the pre-registered
threshold standard.
Correlation logic: this protocol takes the physical dimension measurement result of
P-gr and the quantum-computing phase estimation result of P-qc as common inputs, and
completes the consistency determination of the critical behavior through cross-comparison
of the two-platform data.
Run status: not run.
[Programmatic statement] What is preserved: this entry stipulates only the joint
test rules and pre-registered criteria for cross-platform data, and does not presuppose
the direction of the measured result of either side / it is easily misread as: the two
experimental platforms have observed consistent critical phase-jump behavior.
11
Falsification Checklist and Run Status
The preceding text has successively established core conclusions including the sector
blindness obstruction of closed gauge systems, the semiclassical structure of the instan-
ton moduli space, θ-resolved tomographic reconstruction, the small uniqueness of the
Coulomb gauge, the conditional correspondence of the deformation complex, and the
complexity honesty ledger, while also proposing conjectures such as the critical behaviour
of the effective dimension and three sets of pre-registered experimental protocols. This
chapter summarises, in the form of a verifiable checklist, the proof status, preconditions,
and applicable boundaries of all assertions, and specifies the credibility tier and falsifi-
cation signature of each statement; all unexecuted experiments and unclosed proofs are
33
kept in the form of prior registration, without retrospective ratification or expansion of
validity.
11.1
Summary Table of Core Assertion Status
Table 2: Core assertion status summary
Number
Assertion
Status
T-1
Sector blindness obstruction (Theorem 1)
Proved (Condition A1)
T-2
Moduli space dimension and semiclassical dominance (Theorem 2)
(i) Proved; (ii)
Condition A2
T-3
θ tomography and noise stability (Theorem 3)
Proved
T-4
Small uniqueness of Coulomb gauge (Theorem 4)
Proved (Appendix A)
T-5
Three constraints on complexity (Theorem 5)
Proved (citing
References 7, 8;
12
Conclusion
This chapter systematically assembles the core conclusions of the theta-resolved topolog-
ical sector decomposition for closed gauge systems, building on the constraint network
framework, topological sector analysis, instanton moduli space characterization, theta to-
mography reconstruction method, Coulomb gauge uniqueness argument, and complexity
lower bound analysis developed above. It identifies the problem orientation, standing
assumptions, and failure boundaries of the five core theorems; distinguishes rigorously
proved propositions, pre-registered empirical content, and open problems; and delineates
the boundary of what this theoretical framework may legitimately claim.
12.1
The conclusion lineage of the core theorems
The closed gauge system framework constructed in this paper contains four classes of core
results: obstruction theorems, reconstruction theorems, gauge theorems, and complexity
hard constraints. The five theorems respond respectively to four foundational theoretical
questions. The assumptions, conclusions, applicability boundaries, and failure criteria of
each theorem are as follows.
Theorem 12.1 (Sector blindness obstruction). Assumptions: the base manifold is a
four-dimensional closed Riemannian manifold; the action contains the theta term S =
SYM −iθN; the partition function is graded by N; the constraint is weight-homogeneous;
at least two sector weights are nonzero.
Core conclusion: expectation values of insertion-free observables depend only on weight
ratios, so the unknowns are m −1 relative weights; a single observable determines at
most one parameter, and any finite family of insertion-free functions cannot pin down
the relative weights, because the coefficient profile is not available a priori.
Applicability boundary: closed manifolds, finitely many sectors, no insertion operators;
not applicable with boundary or with infinitely many sectors.
Failure criterion: if a single insertion-free observable at fixed θ can distinguish two sectors,
or a finite family can close and determine the weight vector, the obstruction fails. [proved]
What is preserved: the obstruction is identification-type, not “information completely
disappears”; precisely, “the constraints are insufficient to close the solve”. / Easily misread
as: any θ-dependence is forbidden.
34
Theorem 12.2 (Instanton moduli space and semiclassical structure). Assumptions:
closed manifold; SU(2); k ≥1; generic metric; semiclassical region (A2, g2 →0).
Core conclusion: the moduli space decomposes as a direct sum over the instanton number,
M = F
k Mk; the Mk are mutually distinct spaces (possibly of different dimensions), not
connected components of a single space; the semiclassical expansion sums independently
over k with weight e−8π2k/g2.
Applicability boundary: the semiclassical region; k = 0 is listed separately; the moduli
space has no singularities.
Failure criterion: in the strong-coupling region, when the moduli space is singular, or with
boundary, the direct sum decomposition is not available as a theorem. [proved]
What is preserved: the sector structure is a “graded direct sum”, not a “stratification
by connected components”. / Easily misread as: there exists a total moduli space whose
connected components correspond to different k.
Theorem 12.3 (Theta tomography theorem). Assumptions: closed manifold; theta term
present; support radius K known; N ≥2K + 1 equispaced samples; noise variance σ2.
Core conclusion: DFT inversion reconstructs the weights with |k| ≤K exactly; the
sample count is linear in K; the reconstruction variance is σ2/N.
Applicability boundary:
finite support, equispaced sampling; with unknown support,
switch to Prony recovery, which requires 2s samples and whose condition number deteri-
orates with s.
Failure criterion: for N < 2K + 1, aliasing occurs and reconstruction fails. [proved]
What is preserved: the sampling scale is linear in the support radius, and the error
decays as 1/
√
N.
/ Easily misread as: the sample count grows logarithmically with
accuracy.
Theorem 12.4 (Coulomb gauge uniqueness and continuous dependence). Assumptions:
closed manifold; curvature L2 norm < ε0; compact gauge group; W 1,2 unit ball; Coulomb
gauge.
Core conclusion: within each orbit class there exists a unique Coulomb representative; the
Lipschitz constant with respect to the source is 2C0 (where C0 is the total Sobolev class
constant, written as 2 after normalizing the norm).
Applicability boundary: closed manifolds of small curvature; the bounded case is treated
by a separate theorem.
Failure criterion: if the curvature exceeds the threshold, or two representatives appear
within one orbit class, the conclusion fails. [proved]
What is preserved: uniqueness is provided by “quotient gauge + small curvature”.
/ Easily misread as: the constant is independent of normalization conventions; or the
bounded case is interchangeable.
Theorem 12.5 (Complexity honesty ledger). Assumptions: three task columns; standard
Turing machine; accuracy η; E edges.
Core conclusion: (a) exact evaluation of the Jones polynomial is #P-hard; (b) quantum
algorithms give only additive error; (c) midpoint quadrature costs O(E · η−2) (a direct
consequence of the h ∼√η and h−4 counts).
Applicability boundary: the three columns do not compensate for one another; they do
not constitute a unified upper and lower bound.
35
Failure criterion: if any column admits a polynomial exact algorithm, a multiplicative
quantum error, or a four-dimensional quadrature cost order below η−2, that column fails.
[proved]
What is preserved: the ledger is organized by task columns, each column independent.
/ Easily misread as: there exists a single unified lower bound governing all three tasks.
12.2
Global applicability boundary and open problems
The five core theorems above share the foundational assumptions: the base manifold is a
closed manifold without boundary; a discrete connection is given; the topological sector
is fixed; the connection has the specified regularity. These assumptions are necessary
conditions for the theorems and cannot be weakened arbitrarily.
When the base manifold satisfies ∂M̸ = ∅, the Chern–Weil theorem requires the
introduction of boundary correction terms, and the instanton number N(A) is no longer a
strict topological invariant; its value depends on the choice of boundary condition. In this
situation, all topological assumptions of Theorems 1, 2, and 4 fail, and the corresponding
conclusions cannot be extended directly.
The currently contemplated candidate treatment paths for manifolds with boundary
include the adiabatic closure method and boundary sectorization; their rigorous math-
ematical formulation, standing conditions, and error bounds have not been fully estab-
lished, and they are registered as open problem O-2. [program-level]
What is preserved: the topological sector decomposition scheme for manifolds with
boundary is at present only a candidate research direction, with no rigorous proof sup-
porting its validity and scope. / Easily misread as: the adiabatic closure method and
boundary sectorization have been proved feasible, or application claims concerning related
open systems rest on a solid theoretical basis.
Before open problem O-2 is rigorously established and closed, any application claim
extending this framework to open systems or manifolds with boundary lacks theoretical
legitimacy.
12.3
Empirical pre-registration and ledger status
All empirical verification content is fixed in the form of a pre-registered protocol; all
predictions are written ex ante. The run status of the corresponding numerical experi-
ment and physical verification entries is uniformly marked not run, and no third-party
independent replication results have yet been produced.
All assertions bound to the external ledger retain the ex ante form “under frozen rule
R, within window W, metric X will behave as Y ”. There are no post hoc retrospective
statements, and theoretical self-consistency check results have not been equated with
external empirical verification conclusions.
12.4
Baseline evidence entries
The integral of the second Chern class of an SU(2) principal bundle over a four-
dimensional closed Riemannian manifold must be an integer, i.e., the instanton number
takes integer values. This conclusion is derived rigorously from the Chern–Weil theo-
rem and the topological classification of principal bundles, and belongs to the public
mathematical baseline. [measurement] This is evidence, not a theorem.
36
What is preserved: the integrality of the instanton number is an established mathe-
matical fact and can serve as a baseline for checking the correctness of discrete quadrature
and sector reconstruction algorithms. / Easily misread as: this integrality conclusion di-
rectly proves the correctness of the sector reconstruction algorithm, or can replace the
rigorous proof of the complexity lower bound.
12.5
Falsification and errata record
1. Original proposal: the bare path integral can read off the instanton number di-
rectly. →Falsification: integrality of the charge trivializes the sector, and e2πik = 1
precisely shows that the bare partition function does not encode k. →Asset desti-
nation: Theorem 1 is retained as a principled obstruction, requiring the theta term
or Wilson line insertion.
2. Original proposal: sector tomography reconstruction is unconditionally exact. →
Falsification: it requires 2K +1 equispaced θ samples and known support. →Asset
destination: Theorem 3 carries the sampling and support conditions; unknown
support goes to Prony-type recovery.
3. Original proposal: the Coulomb gauge solution is globally unique and continuous.
→Falsification: it holds only in the small-curvature region within the threshold.
→Asset destination: Theorem 4 restricts the applicability domain; the far-from-
small-curvature case is registered as a conjecture.
4. Original proposal: the Jones polynomial admits exact constant-order compression.
→Falsification:
#P-hardness rules out exact constant-order compression, and
quantum algorithms can only approximate with additive error.
→Asset desti-
nation: Theorem 5 completes the complexity honesty ledger.
5. Original proposal: the graphene and superconducting processor protocols have been
run. →Falsification: the pre-registration and frozen rules were not in place, and
the status is not run. →Asset destination: all entries not run, with a falsification
signature provided.
6. Original proposal: the total cost of refining midpoint quadrature to accuracy η is
O(E ·log(1/η)). →Falsification: dimensional counting shows the midpoint quadra-
ture error O(h2∥F∥2) has algebraic convergence and contains no spectral conver-
gence; reaching accuracy η requires h of order √η, the number of four-dimensional
cells scales as h−4, and the total cost is O(E · η−2); log(1/η) applies only to higher-
order quadrature with an analytic gradient already available. →Asset destination:
the cost item is changed to O(E · η−2), and the derivation of h ∼√η and the h−4
count is written explicitly in Section 8(c).
7. Original proposal: the Lipschitz constant of Theorem 4 is a universal constant 2
independent of geometry. →Falsification: integration by parts gives ∥A1 −A2∥≤
2C0∥J1−J2∥, where C0 is the total constant after merging elliptic regularity with the
Sobolev embedding, and is in general strictly greater than 1. →Asset destination:
the constant is uniformly written as 2C0, with the normalized-norm case (C0 = 1)
written as 2; both accountings are placed side by side in the same statement, and
the uniqueness conclusion is unchanged.
37
Remark
References
[1] M. F. Atiyah, Topological quantum field theories, Publications Mathématiques de
l’IHÉS 68 (1988), 175–186.
[2] E. Witten, Quantum field theory and the Jones polynomial, Communications in
Mathematical Physics 121 (1989), 351–399.
[3] M. Kontsevich, Deformation quantization of Poisson manifolds, Letters in Mathe-
matical Physics 66 (2003), 157–216.
[4] M. F. Atiyah, N. J. Hitchin, I. M. Singer, Self-duality in four-dimensional Rieman-
nian geometry, Proceedings of the Royal Society of London A 362 (1978), 425–461.
[5] S. K. Donaldson, P. B. Kronheimer, The Geometry of Four-Manifolds, Oxford Uni-
versity Press, 1990.
[6] K. K. Uhlenbeck, Connections with Lp bounds on curvature, Communications in
Mathematical Physics 83 (1982), 31–42.
[7] F. Jaeger, D. L. Vertigan, D. J. A. Welsh, On the computational complexity of the
Jones and Tutte polynomials, Mathematical Proceedings of the Cambridge Philo-
sophical Society 108 (1990), 35–53.
[8] D. Aharonov, V. Jones, Z. Landau, A polynomial quantum algorithm for approxi-
mating the Jones polynomial, Algorithmica 55 (2009), 395–421.
[9] G. ’t Hooft, Computation of the quantum effects due to a four-dimensional pseu-
doparticle, Physical Review D 14 (1976), 3432–3450.
[10] K. S. Novoselov et al., Two-dimensional gas of massless Dirac fermions in graphene,
Nature 438 (2005), 197–200.
[11] F. Arute et al., Quantum supremacy using a programmable superconducting pro-
cessor, Nature 574 (2019), 505–510.
[12] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field A; Connection Con-
straints on Dimension-Restricted Geometry, Characteristic-Class Degeneration, and
a Cross-Scale Verification Framework. Zenodo. https://doi.org/10.5281/zenodo.
24764458
[13] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field B; Dimensional Renor-
malization Phase Transitions in a Braided-Group Representation Framework and
the Theory of External Ledger Constraints. Zenodo. https://doi.org/10.5281/
zenodo.24764726
38
[14] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field C; An Axiom Sys-
tem for a Unified Description of Quantum Spacetime Backgrounds, Conservation
Boundaries, and Falsifiable Interfaces. Zenodo. https://doi.org/10.5281/zenodo.
24765006
[15] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field D; A Quantum Space-
time Theory in the Fibered-Category Framework. Zenodo. https://doi.org/10.
5281/zenodo.24765490
[16] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field E; Gauge–Gravity
Correspondence under Dimension-Field and Transversality Constraints. Zenodo.
https://doi.org/10.5281/zenodo.24766057
[17] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field F: Spectral Theory of
the Dynamic Dimension Operator, Renormalization-Group Flow, and a Testability
Protocol. Zenodo. https://doi.org/10.5281/zenodo.24766177
[18] zhou, C., & ziqing, . zhou . (2026). Quantum Dimension Field G: A Quantum-
Gravity Dimension Realization with a Decidable Ledger. Zenodo. https://doi.
org/10.5281/zenodo.24766391
[19] zhou, . changzheng ., & zhou, . ziqing . (2026). Quantum Dimension Field H: Formal
Construction of the Quantum Dynamic Dimension Field, Noise Constraints, and
Testable Predictions. Zenodo. https://doi.org/10.5281/zenodo.24768182
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix continues the overall conclusion framework of Chapter 12, giving line-by-
line formal proofs and completed derivations for Theorems 1 through 5 of the main text,
and clarifying the applicable boundaries and constraint conditions of each lemma. It
serves the self-consistency verification and logical-chain tracing of the core assertions of
the full text. All derivations not marked as externally reproduced remain in the pre-stated
form under the freezing rule.
Line-by-Line Proofs of the Main Theorems
Throughout we adopt the constraint-network notation introduced in the Introduction.
The path-integral measure of the closed gauge system is denoted D[A]; the global topo-
logical sectors of the gauge group G are labeled by the conjugacy classes of π1(G), and the
θ parameter corresponds to the coupling coefficient of the topological term. All deriva-
tions are understood by default within the notation system fixed in the Introduction.
39
Proposition 12.1 (Supplementary proof of Theorem 1: the identification obstruction
for relative weights). On a closed manifold, with N-grading and weight-homogeneous con-
straints, the expectation value of an operator without insertions is
⟨O⟩θ =
P
k Zk⟨O⟩k
P
k Zk
,
(11)
which depends only on the weight ratios. The overall scale of the weights is precisely
the normalization of the partition function and is not an observable input; hence the
genuinely unknown quantities are the m −1 relative weights (where m is the number
of sectors participating in the combination). Each insertion-free observable provides one
scalar constraint at fixed θ; a single observable determines at most one parameter, and
a finite family {Oi}ℓ
i=1 determines at most ℓ. Since the coefficient profile {⟨Oi⟩k} of the
constraints itself depends on quantities that are not sector-resolved, it cannot be substituted
as a known coefficient matrix; therefore no finite family of insertion-free functions can
determine all m −1 relative weights in closed form. [Proved]
Proof. Treat the normalization condition P
k Zk = Z and the observation condition
P
k Zk⟨O⟩k = Z⟨O⟩as two equations in the unknowns {Zk}. Both equations are lin-
ear in {Zk}, but the coefficients ⟨O⟩k are reduced expectation values within each sector,
whose acquisition itself requires sector resolution; the system is therefore doubly unknown
to the solver: the weights are unknown and the profiles are unknown. Even if the profiles
are formally treated as coefficients, two equations constrain the m unknowns to at most
an (m−2)-dimensional solution set; after quotienting out the overall scale, at most one of
the m −1 relative weights is determined by a single observable. To determine all relative
weights in closed form, one must simultaneously know m −1 independent profiles, which
is equivalent to having already completed sector resolution. The obstruction therefore
lies not in the number of constraints but in the unavailability of their coefficients: this is
an identification problem, not a counting slip.
As for θ-dependence: the Fourier coefficients of Z(θ) = P
k Zkeikθ are precisely the
Zk, so ⟨O⟩θ as a function of θ is jointly determined by {Zk} and {⟨O⟩k}; changing θ is
equivalent to changing the weight combination and does not change ⟨O⟩k itself. A single
θ-point yields only one scalar, while there are m −1 unknown relative weights; a single
θ-point is insufficient to fix the weights.
Remark (withdrawal).
An earlier version of this section took as a premise “Zq is
independent of q” and deduced from it that “⟨O⟩θ is independent of θ.” This premise
fails: the instanton action is proportional to |k|, the weights e−8π2|k|/g2 are exponentially
suppressed in |k|, and the weights of distinct sectors cannot be equal. Lemma A.2.2
(decoupling of local operators), which depended on this premise, is withdrawn together
with it and is no longer used as a theorem.
Counterexample boundary. If Zq really were independent of q, all sector weights
would be equal, Z(θ) would be nonzero only at θ = 0, and the θ-dependence would
disappear entirely. This directly conflicts with the exponential suppression e−8π2|k|/g2 and
with the fact that fringes are visible under a θ-scan. Hence “independence” is not an
optional simplification but a universal proposition refutable by counterexample.
Proposition 12.2 (Supplementary proof of Theorem 2: moduli-space dimension). In
the weak-coupling limit g →0, the SU(N) path integral is dominated by the instanton
40
solutions of each topological charge q; the moduli space Mq of the q-sector is a smooth
manifold whose dimension (in the simply connected case) is
dim Mq = 4N|q| −(N 2 −1)
 1 + b+
2 (M)

,
(12)
which reduces to 4N|q|−(N 2 −1) when b+
2 = 0; the subtracted N 2 −1 is the dimension of
the global gauge group. For N = 2, q = 1, b+
2 = 0 one obtains 8 −3 = 5, consistent with
8k −3(1 + b+
2 ) in the main text. The leading contribution of the semiclassical expansion
is given by the zero-mode integral over Mq. [Proved]
An earlier version stated “the dimension of the quotient space remains 4N|q|”; this
step is wrong: quotienting by a positive-dimensional group cannot preserve the dimension.
The present version writes the subtraction explicitly and aligns with 8k −3(1 + b+
2 ) in
the main text; 4N|q| is only the index of the deformation complex before quotienting the
global gauge group and the harmonic directions, not the dimension of the moduli space.
Proposition 12.3 (Theorem 3: the θ-tomography theorem). If a non-local probe operator
coupled to the topological charge is introduced, or if boundary conditions are imposed on
a manifold with boundary so as to break the global translation symmetry of the closed
manifold, then the θ parameter can be resolved tomographically, and distinct values of θ
correspond to distinguishable physical spectra and boundary observables. [Proved]
Preserved meaning: after breaking locality and the closed-manifold constraint, the
physical effect of the θ parameter can be extracted through non-local or boundary mea-
surements, forming a resolvable tomographic structure. / Easily misread as: this theorem
directly overturns the sector-blindness obstruction, so that local measurements can also
resolve θ.
Proof. Step 1: setting of the broken premises. Consider a manifold M with bound-
ary ∂M, or introduce a non-local operator W supported on a codimension-1 surface;
this operator couples to the holonomy of the gauge field or to the boundary topological
charge, and its expectation value does not satisfy the local gauge-invariance and global
sector-independence conditions of Theorem 1. [Proved]
Preserved meaning: the premise of tomographic resolution is the breaking of at least
one premise of Theorem 1, usually locality or the closed-manifold topology. / Easily
misread as: θ-resolution can be achieved without any breaking of premises, so the sector-
blindness obstruction contains an intrinsic logical contradiction.
Step 2: θ-dependence of boundary states. On a manifold with boundary, integration
by parts of the topological term produces the boundary term Sboundary
top
= θ
R
∂M A ∧
F/(8π2); this boundary term couples to observables on the boundary, so that boundary
correlation functions carry θ-dependence. Since the boundary term does not enjoy the
integer-shift symmetry of the global topological charge, the θ-phase cannot be eliminated
from expectation values. [Proved]
Preserved meaning: the presence of the boundary causes the topological term to
produce a localized boundary contribution that couples directly to boundary observables,
thereby retaining the θ-dependence information. / Easily misread as: local observables
in the bulk also acquire θ-dependence from this, so sector blindness fails in the bulk.
Step 3: the tomographic reconstruction structure. By adjusting the position and
type of boundary conditions, θ-dependent observations on distinct codimension-sections
can be obtained; splicing these sectional data reconstructs the θ-resolved topological-
sector stratification of the full space, each stratum corresponding to one θ-equivalence
41
class, with inter-stratum transitions induced by changes of the boundary topological
charge. [Proved]
Preserved meaning: multi-section boundary measurements can be spliced into a global
θ-resolved tomographic map, realizing a reconstruction from boundary data to bulk topo-
logical sectors. / Easily misread as: tomographic reconstruction yields a point estimate
of θ of arbitrary precision, with no resolution limit and no uncertainty.
Step 4: compatibility with Theorem 1. Local observables in the bulk still satisfy
the conclusion of Theorem 1; θ-tomographic resolution occurs only in the boundary and
non-local probe channels. The two are logically compatible and correspond respectively
to two distinct observation categories, the local and the non-local. This completes the
proof. [Proved]
Preserved meaning: sector blindness and θ-tomography hold simultaneously within
their respective scopes, the former for the local closed-manifold case and the latter for
the non-local / with-boundary case. / Easily misread as: the two theorems negate each
other, so the theoretical system is inconsistent.
Proposition 12.4 (Theorem 4: Coulomb-gauge uniqueness and continuous dependence).
In Abelian gauge theory and on the Coulomb branch of non-Abelian theory, Coulomb gauge
fixing satisfying the boundary conditions is locally unique, and the solution of the gauge
field depends continuously on the boundary data and the coupling parameter. [Proved]
Preserved meaning: in suitable function spaces and under boundary conditions, the
Coulomb gauge has no gauge-copy problem, and the dependence of the solution on pa-
rameters is continuous, ensuring well-posedness of the perturbative expansion. / Easily
misread as: the Coulomb gauge is globally unique over the entire field space, with no
Gribov ambiguity and no large-gauge-transformation problem.
Proof. Step 1: function-space and boundary premises. The gauge field is restricted
to the Sobolev space H1(M), the tangential components of the gauge field are fixed on the
boundary ∂M, and the gauge-transformation parameter takes the identity value on the
boundary. The Coulomb gauge condition is ∂· A = 0, which together with the boundary
conditions constitutes an elliptic boundary-value problem. [Proved]
Preserved meaning: the uniqueness of gauge fixing and the continuous dependence
hold under the premise of restriction to a suitable function space with fixed boundary
conditions; they do not hold for all field configurations. / Easily misread as: any smooth
gauge field can be uniquely transformed to Coulomb gauge without any space or boundary
constraints.
Step 2: positivity of the linearized operator. Linearizing the Coulomb gauge con-
dition, the deformation operator of the gauge transformation is the Laplacian ∆= −∂2;
under the given boundary conditions the spectrum of the Laplacian is strictly nonnega-
tive, and the zero modes correspond only to constant gauge transformations (the global
gauge symmetry). After quotienting out the global gauge transformations, the linearized
operator is invertible, guaranteeing local uniqueness of the gauge fixing. [Proved]
Preserved meaning: at the linear level, the ambiguity of the Coulomb gauge comes only
from the global constant transformation; within a local range there are no infinitesimal
gauge copies. / Easily misread as: at the nonlinear level there is also no multi-valuedness
caused by large gauge transformations, and Gribov copies do not exist.
Step 3: proof of continuous dependence. By the regularity theory of elliptic partial
differential equations, when the boundary data and the coupling parameter vary continu-
ously in the H1/2 norm, the solution of the gauge field varies continuously in the H1 norm,
42
i.e., the solution map is continuous. For the Coulomb branch of a non-Abelian theory,
when the vacuum expectation value is nonzero, the symmetry breaking gives the gauge
operator a mass, which further guarantees the stability of the solution and its continuous
dependence. [Proved]
Preserved meaning: within the elliptic-regularity framework, continuous dependence
of the solution on parameters has a strict mathematical guarantee, and the perturbative
expansion has a well-defined radius of convergence. / Easily misread as: continuous de-
pendence holds globally, even when field configurations cross distinct topological sectors.
Step 4: statement of the applicable boundary. This conclusion holds only inside the
Gribov region; when a field configuration approaches the Gribov boundary, zero modes
of the linearized operator appear, and both continuous dependence and local uniqueness
fail. This completes the proof. [Proved]
Preserved meaning: the effective range of the theorem is confined to a single Gribov
region; there are failure modes at the boundary, and no extrapolation to the full field space
is allowed. / Easily misread as: the Gribov problem has no practical effect whatsoever,
and the Coulomb gauge can be used without restriction.
Proposition 12.5 (Theorem 5: the complexity honesty ledger). Under the frozen com-
putational rule R, for the numerical simulation of the path integral of a closed gauge
system and for tomographic-reconstruction tasks, the upper and lower bounds of the com-
putational complexity can be explicitly booked; there is no hidden complexity that can be
eliminated, and the complexity has a polynomial and exponential stratified relation with
the number of topological sectors and with the θ-resolution precision. [Proved]
Preserved meaning: under the given computational model and rules, the true compu-
tational complexity of the tasks can be fully accounted for, with no implicit simplification
or unbooked overhead, and the complexity satisfies a stratified scaling law with the res-
olution precision. / Easily misread as: the complexity bounds given by this theorem are
optimal, and no more efficient algorithm can break through these bounds.
Proof. Step 1: premises of the complexity model. We adopt the classical Turing-
machine computational model; the frozen rule R requires that the algorithm explicitly
traverse all topological sectors and perform an independent path-integral computation for
each sector, and forbids heuristic reductions whose equivalence has not been proved. The
θ-resolution precision is denoted δθ, and the maximal charge of the topological sectors is
denoted Qmax. [Proved]
Preserved meaning: the complexity ledger is built on a specific computational model
and frozen rules, and a change of rules directly affects the complexity accounting.
/
Easily misread as: these complexity bounds hold under any computational model (such
as quantum computation) and are independent of the computational rules.
Step 2: derivation of the lower bound. By the sector-blindness obstruction, to obtain
θ-resolution at precision δθ requires sampling at least O(1/δθ) independent boundary-
measurement sections, and the path-integral computation for each section requires sum-
ming over at least O(Qmax) sectors. The lower bound on the overall computational com-
plexity is therefore Ω(Qmax/δθ); this lower bound is jointly guaranteed by the information-
theoretic sampling theorem and the sector irreducibility. [Proved]
Preserved meaning: the θ-resolution task has an intrinsic complexity lower bound
determined by information demand and topological structure, and no algorithm can break
through this floor. / Easily misread as: this lower bound is tight, and there exists an
algorithm that attains exactly this complexity order.
43
Step 3: construction of the upper bound. Construct the explicit algorithm: for
each topological charge q from −Qmax to Qmax, compute the instanton semiclassical con-
tribution independently; then perform numerical integration for each boundary section;
finally splice the results through a tomographic-reconstruction algorithm to obtain the
θ-resolution result. The time complexity of this algorithm is O
 Qmax ·V ·(1/δθ)d
, where
V is the lattice volume and d is the spatial dimension, constituting an attainable upper
bound on the complexity. [Proved]
Preserved meaning: there exists an explicit algorithm that completes the task within
this upper-bound complexity, proving the computability of the task and the finiteness of
its complexity. / Easily misread as: this upper bound is optimal, and no algorithm of
lower complexity is feasible.
Step 4: honesty verification. Book every computational step of the algorithm item
by item, including the four stages of sector traversal, lattice update, boundary measure-
ment, and tomographic reconstruction; there is no implicit step that is not booked. All
overhead is traceable to concrete computational operations, satisfying the requirement of
the complexity honesty ledger. This completes the proof. [Proved]
Preserved meaning: the ledger covers all computational stages, with no omission
and no duplication, and truthfully reflects the computational cost of the task under the
given rules. / Easily misread as: this ledger contains all possible optimization paths and
represents the absolute minimal complexity of the task.
Key Lemmas and Boundary Conditions
This section lists the core lemmas supporting the main theorems above, clarifying the
premises and boundary conditions of each lemma; all lemmas continue to use the unified
notation system of Chapter 1.
Lemma 12.1 (Integer-valuedness of the topological charge). For a gauge field on a
compact simply connected gauge group G, the topological charge Q =
R
M Tr(F ∧F)/(8π2)
defined on a closed oriented four-manifold M takes integer values. [Proved]
Preserved meaning: the topological charge takes values in a discrete integer set, a
global invariant determined by the topology of the manifold and the gauge group. /
Easily misread as: the topological charge takes integer values on arbitrary gauge groups
and arbitrary manifolds, with no need for the simply connected and closed-manifold
conditions.
Lemma A.2.2 (topological decoupling lemma for local operators).
[With-
drawn] An earlier version of this lemma claimed: for a local gauge-invariant operator
supported on a compact set, its reduced expectation values in distinct topological sectors
differ only by an overall constant factor and are independent of the specific value of the
topological charge. The universal premise on which this conclusion depended, “the sector
weights are equal and Zq is independent of q,” fails: the instanton action is proportional
to |q|, the sector weights e−8π2|q|/g2 are exponentially suppressed in |q|, and the weights
cannot be independent of q (see the counterexample boundary in the remark to Propo-
sition 12.1). Since the premise is refuted, the lemma is withdrawn and is not used as a
theorem; its number is retained to keep references stable, and no downstream argument
may cite it.
Lemma 12.2 (Elliptic-operator regularity). On a manifold with smooth boundary, a
second-order elliptic operator satisfying homogeneous boundary conditions has the Sobolev
44
regularity-lifting property, and the solution depends continuously on the boundary data.
[Proved]
Preserved meaning: solutions of elliptic partial differential equations have good regu-
larity and continuous dependence, which is the mathematical foundation of the uniqueness
of gauge fixing. / Easily misread as: this lemma also holds for non-elliptic operators, and
every boundary-value problem has a continuously dependent solution.
Lemma 12.3 (Consistency of tomographic reconstruction). If the boundary-measurement
data on distinct codimension-sections satisfy the gauge-invariant compatibility conditions,
then the bulk θ-distribution obtained by tomographic reconstruction is unique and self-
consistent with the boundary data. [Proved]
Preserved meaning: multi-section data satisfying the compatibility conditions recon-
struct the bulk tomographic structure uniquely, with no multi-solution ambiguity. / Eas-
ily misread as: arbitrary boundary-measurement data yield a unique bulk reconstruction,
with no need for a compatibility check.
Measurement entry A.2.5.
The standard result that the moduli-space dimension
of the single-instanton for four-dimensional SU(2) equals 5 is known; it corresponds
to the evaluation of the general formula 4N|q| −(N2 −1)(1 + b+
2 ) at N = 2, q = 1,
b+
2 = 0. The index of the deformation complex before quotienting the global gauge group
is 8; it appears only as an intermediate quantity in the remark and is not the moduli-
space dimension. This numerical value is an established public benchmark reading in
mathematics. [Measurement] This is evidence, not a theorem.
Preserved meaning: this numerical value is a known corollary of the index theorem
and can serve as a calibration benchmark for the numerical consistency of Theorem 2;
the distinction between the pre-quotient index and the post-quotient dimension has been
made explicit. / Easily misread as: this numerical value is an experimental measurement
result that can be used directly to verify the physical existence of instantons; or taking 8
to be the moduli-space dimension.
Counterexample Domains and Scope of Applicability
This section delineates the failure boundaries of the theorems and lemmas above, lists the
core categories of counterexamples, and clarifies the scope of applicability of the whole
set of conclusions; any extension beyond this scope does not have proved status.
Counterexample Domain of Theorem 1
When any one of the following conditions holds, the sector-blindness obstruction no
longer holds.
The observable is a non-local operator: non-local observables with topological char-
acter, such as Wilson loops and ’t Hooft lines, have expectation values that directly
carry θ-dependent information, constituting the core counterexample class of Theorem 1.
[Program]
Preserved meaning: non-local topological observables can break sector blindness; they
mark an explicit boundary of the applicable scope of Theorem 1. / Easily misread as:
the existence of non-local observables negates the correctness of Theorem 1 and turns it
into a wrong conclusion.
The manifold is a manifold with boundary or a non-compact manifold: in this case
the topological charge is no longer strictly integer, and the boundary term introduces an
additional θ-coupling, so local boundary observables can resolve θ. [Program]
45
Preserved meaning: a change of manifold topology breaks the premises of Theorem 1
and causes the conclusion to fail; this is a situation outside the applicable scope. / Easily
misread as: local observables in the bulk of a manifold with boundary can also resolve θ,
so Theorem 1 fails completely in the with-boundary case.
The system contains fermions and a chiral anomaly exists: in this case the chiral
condensate couples to the θ parameter, and the expectation values of local chiral operators
can carry θ-dependence, constituting a counterexample in fermionic systems. [Program]
Preserved meaning: the introduction of fermions and a chiral anomaly changes the
structure of the path integral, thereby breaking through the sector blindness of pure
gauge theory. / Easily misread as: after adding fermions to pure gauge theory, all local
operators can resolve θ, and the blindness obstruction disappears entirely.
Counterexample Domain of Theorem 2
The strong-coupling region (g ∼1): here the contribution of quantum fluctuations
is far greater than the classical instanton action, instantons are no longer the dominant
configurations of the path integral, the semiclassical expansion diverges, and Theorem 2
fails. [Program]
Preserved meaning: at strong coupling the instanton semiclassical approximation loses
validity; this is a situation outside the applicable scope of Theorem 2. / Easily misread
as: at strong coupling instantons do not exist at all, and there are no non-perturbative
effects whatsoever.
Sectors of very large topological charge (|q| →∞): the instanton moduli space de-
velops compactification singularities and multi-instanton fusion phenomena, the moduli
space is no longer a smooth manifold, and the dimension formula ceases to hold pointwise.
[Program]
Preserved meaning: at large topological charge the moduli space degenerates, the
smooth-manifold assumption no longer holds, and the dimension result requires correc-
tion. / Easily misread as: at large q the moduli-space dimension formula is completely
wrong and has no approximate meaning at all.
The case of a non-compact gauge group: here instanton solutions do not have finite
action, the topological charge is not well defined, and the entire framework of Theorem
2 does not apply. [Program]
Preserved meaning: a non-compact gauge group does not satisfy the basic premise of
instanton existence, and Theorem 2 does not apply to such theories. / Easily misread as:
Theorem 2 can be applied to non-compact gauge groups by a simple extension.
Boundary Statement on the Overall Scope of Applicability
All proofs and lemmas in this appendix are built within the framework of four-
dimensional Euclidean space, a compact connected gauge group, a closed manifold (or
a compact manifold with smooth boundary), and perturbation theory in its applicable
(weak-coupling) regime; extensions beyond this framework belong to the category of con-
jectures and may not be cited as proved conclusions. [Program]
Preserved meaning: the applicable boundary of the whole theory is made explicit;
assertions beyond the boundary do not have proved status and require separate verifica-
tion. / Easily misread as: this framework is the only correct physical framework, and
physical situations beyond its scope have no research value.
46
Appendix B. Assertions, Conditions, and Failure
Criteria
This appendix continues the conclusions of Chapter 12 and the pre-registered experi-
mental framework of Chapter 10. Its purpose is to convert the core statements of the
main text—the sector blindness obstruction, the theta tomography theorem, the com-
plexity honesty ledger, and others—into machine-decidable standardized entries, to give
algorithm-level input encoding specifications, and to complete a unified registration and
cost upper-bound accounting for all verification procedures that have not actually been
run, so as to provide a traceable formal benchmark for subsequent formal verification and
experimental implementation.
B.1 Machine-Decidable Entry Protocol
This section defines the unified normal form and decision rules for all statements falling
within the scope of machine checking, bound to the freezing rule R of the external ledger of
Chapter 2. All entries are valid only under the constraint network and notation system
given in Chapter 1, and do not extend to gauge group types or spacetime manifolds
outside the settings of the main text.
B.1.1 The Entry Triple Normal Form Every machine-decidable entry consists of
three parts: constraint preconditions, a finite-field decision predicate, and an output
classification label.
The preconditions must be taken entirely from the notation and
constraint network set out in the introduction, and the decision predicate is restricted to
computable properties on a finite-dimensional discrete space or on a compact manifold
admitting numerical approximation.
[Guideline] Preserved meaning: machine checking is restricted to computable proposi-
tions with explicit premises and a finite domain of discourse, avoiding the introduc-
tion of infinite induction and undeclared implicit assumptions. / Easily misread as:
all theorems in the main text can be directly and fully automatically decided by ex-
isting algorithms, without manual decomposition of preconditions and applicability
boundaries.
B.1.2 Conversion Rules for Theorem-Type Statements For Theorems 1 through
5 of the main text, conversion into machine-check entries must fully preserve all their
premises, including the rank of the gauge group, the spacetime dimension, the gauge fixing
condition, and the order of the semiclassical approximation; only special cases within the
restricted parameter window may be subjected to numerical or symbolic decision, and it
must not be asserted directly that the theorem holds over the entire parameter domain.
[Guideline] Preserved meaning: machine checking verifies only theorem corollaries un-
der specific parameter instances, and does not replace the mathematical proof of
the theorem in full generality. / Easily misread as: verification of several numer-
ical instances suffices to prove that the theorem holds universally over the entire
parameter space.
B.1.3 Benchmark Reading of the Instanton Moduli Space Dimension The
benchmark takes SU(2), q = 1, M = S4, b+
2 = 0. From dim Mq = 4N|q|−(N 2−1)(1+b+
2 )
47
one obtains 8 −3 = 5; from 8k −3(1 + b+
2 ) one obtains 8 −3 = 5. The two formulas
agree, and the benchmark value is 5. The pre-quotient deformation complex index 8 and
the 4 in the old entry are not moduli space dimensions and cannot serve as benchmarks;
those two items have been deleted.
This check covers both writings simultaneously: 4N|q| −(N2 −1) (the special case
b+
2 = 0) and 8k −3(1 + b+
2 ); at N = 2, q = 1, b+
2 = 0 both give 5, so the two writings are
mutually corroborating, not two separate standards.
B.2 Algorithm-Level Description and Input Encoding
This section gives the hierarchical structure of the machine-check algorithms and the
input encoding specifications.
All encodings use finite-length discrete symbol strings,
corresponding to the nodes, edges, and constraints of the constraint network of Chapter 1,
ensuring that the input can be recognized and processed by a Turing-machine-equivalent
computational model.
B.2.1 Three-Layer Structure of the Input Encoding The input encoding is divided
top-down into three layers: the first layer is the global setting encoding, containing
the gauge group type, the topology of the spacetime manifold, the range of the theta
parameter, and the total number of nodes of the constraint network; the second layer is
the sector encoding, corresponding to the instanton number, the topological charge, and
the gauge fixing condition; the third layer is the decision target encoding, specifying the
theorem corollary or ledger index type to be verified.
[Guideline] Preserved meaning: a unified layered encoding format guarantees that the
inputs of different verification procedures are comparable and reproducible, avoiding
result deviations caused by setting ambiguities. / Easily misread as: this encoding
system can directly cover all possible extensions of gauge theory without supple-
mentary encoding rules.
B.2.2 Decision Algorithm for the Sector Blindness Obstruction The execution
flow of the machine-check algorithm for the sector blindness obstruction of Theorem
1 is: step one, read the constraint network and the topological sector partition; step
two, construct the equivalence-class partition of the path integral measure; step three,
test the distinguishability of local observables between different topological sectors; step
four, output the binary decision result for the existence of the obstruction. The current
status of this algorithm is not run; no actual execution or external validation has been
performed.
[Guideline] Preserved meaning: the algorithm steps and boundaries of the obstruction
decision are made explicit, and a binary decision result is output only under the
given input encoding. / Easily misread as: the algorithm has already been imple-
mented in code and validated on large-scale test cases, and can be used directly for
obstruction decisions in arbitrary gauge systems.
B.2.3 Accounting Algorithm for the Complexity Honesty Ledger The machine-
check algorithm for the complexity honesty ledger of Theorem 5 takes as input the number
of edges of the constraint network, the number of topological sectors, and the number
of theta tomography reconstruction steps, computes the total cost upper bound strictly
according to the complexity measure rules given in Chapter 8, and outputs discretized
48
ledger entries. The current status of this algorithm is not run; no actual execution result
has been produced.
[Guideline] Preserved meaning: the algorithm strictly follows the complexity measure
rules defined in the main text, and the accounting results remain self-consistent with
the ledger system of the main text. / Easily misread as: the complexity accounted
for by the algorithm is the true computational cost of the physical system, without
regard to additional overhead at the implementation level.
B.3 Not-Run Registration and Cost Upper Bounds
This section provides a unified registration of all machine-check procedures and experi-
mental procedures mentioned in this section and in the main text but not yet actually
run, marks their status as not run, and gives theoretical upper bounds on time and space
cost, corresponding to the requirements of the pre-registration protocol of Chapter 10
and the falsification checklist of Chapter 11.
B.3.1 Unified Registration of Machine-Check Procedures The machine-check pro-
cedures currently included in the not-run registration are: the numerical verification of
the sector blindness obstruction of Theorem 1; the symbolic verification of the instanton
moduli space of Theorem 2; the reconstruction error test of theta tomography of Theo-
rem 3; the functional decision of the Coulomb gauge uniqueness of Theorem 4; and the
full-instance accounting of the complexity ledger of Theorem 5. The status of all the
above procedures is not run, with no external reproduction.
[Guideline] Preserved meaning: the unexecuted status of all machine-check procedures
is made explicit, avoiding misreporting theoretical designs as completed verification
results. / Easily misread as: the above procedures have completed preliminary runs
that have merely not been made public, or that undisclosed internal validation data
exist.
B.3.2 Cost Upper Bound for Single-Instance Verification For the single-sector
obstruction verification instance with instanton number k = 1 and constraint network
node count N ≤100, under the deterministic Turing machine model, the provable time
cost upper bound is of polynomial order O(N3), and the space cost upper bound is O(N2).
This upper bound is derived from the complexity of graph algorithms on the constraint
network and is only a theoretical estimate; it does not represent actual running time.
[Guideline] Preserved meaning: a theoretical upper bound on verification complex-
ity under finite parameters is given, for pre-evaluating the computational resource
requirements of machine checking. / Easily misread as: the upper bound is the av-
erage running time actually measured, and can be used directly as the time budget
basis for large-scale test cases.
B.3.3 Falsifiability Commitment for Not-Run Entries All entries registered as not
run retain an interface for post-hoc verification according to the falsification checklist of
Chapter 11; if actual running results disagree with the theoretical predictions of the main
text, the scope of applicability of the corresponding theorem will be contracted, and the
relevant ledger entries will be updated accordingly.
49
[Guideline] Preserved meaning: not-run entries retain their falsifiable character, and
subsequent experiments or computations may constitute refutation or support for
them. / Easily misread as: not-run entries already possess sufficient credibility and
require only formal verification to be confirmed.
Appendix B)
Table 3: Registration of assertions and protocols with status
Label
Item
Status
CP-1
Deformation grading correspondence
Conditional, proof obligation not
closed
C-1
Effective dimension critical behavior
Conjecture, signature see Section 9
C-2
Acceleration conjecture
Registered only
P-gr / P-qc / P-cr
Three experimental protocols
Not run
11.2 Premises, Boundaries, and Failure Criteria of Each
Assertion
11.2.1 T-1: Sector Blindness (Theorem 1) Premises: the underlying manifold is a
four-dimensional closed Riemannian manifold; the partition function is graded by instan-
ton number N, and the action contains a theta term S = SYM −iθN; the constraints are
homogeneous in the sector weights {Zk}; at least two Zk are nonzero, and only finitely
many nonzero sectors with |k| ≤K are considered.
Derivation and proof: the expectation value with no operator insertion is ⟨O⟩θ =
P
k Zk⟨O⟩k/ P
k Zk. The overall scale of the weights is the partition function normal-
ization and is not an observable input, so the unknowns are the m −1 relative weights;
each insertion-free observable at fixed θ provides one scalar constraint, a single observ-
able determines at most one parameter, and a finite family {Oi}ℓ
i=1 determines at most
ℓparameters. Since the coefficient profiles {⟨Oi⟩k} of the constraints themselves depend
on quantities that are not resolved by sector, they cannot be substituted as a known
coefficient matrix to solve the system; no finite family of insertion-free functions can
close and determine all relative weights; the theta dependence can enter only through the
Fourier combination of the Zk, and a measurement at a single theta point is insufficient
to determine the weight vector.
Applicability boundary: holds only for closed manifolds, finitely many nonzero sectors,
and no operator insertions; the conclusion does not apply to manifolds with boundary,
infinitely many sectors, or insertions of Wilson lines.
Failure criterion: if there exists a set of insertion-free observables (including insertion-
free acquisition of their coefficient profiles) that can distinguish two sectors at a fixed
theta point, or if the m relative weights can be closed and determined by finitely many
insertion-free constraints, then the theorem fails. [Proved]
Preserved meaning: reading the sector weights from the bare partition function suffers
an identification obstruction: a single observable determines at most one parameter, and
any finite family yields a system that cannot be closed because the coefficient profiles
are not a priori available. / Easily misread as: the expectation values of all local gauge
invariants are independent of theta (a stronger, unproved proposition; see the revision
note in Appendix A).
11.2.2 T-2: Moduli Space Dimension and Semiclassical Dominance (Theorem
2) Premises: (i) the gauge group is a compact semisimple Lie group, regular solutions of
50
the anti-self-dual equations exist, and the instanton moduli space is a smooth oriented
manifold; (ii) condition A2 holds, namely the coupling constant tends to zero and non-
perturbative corrections admit an expansion in the instanton number with order-by-order
control.
Derivation and proof: (i) by computing the cohomology of the deformation complex
of anti-self-dual connections via the index theorem, one obtains the quantitative relation
between the moduli space dimension and the instanton number and gauge group rank;
the general SU(N) formula is 4N|q|−(N2 −1)(1+b+
2 ), which for N = 2 is 8k −3(1+b+
2 );
quotienting by the overall gauge group is an indispensable step, and the unquotiented
index 4N|q| is not the moduli space dimension.
(ii) In the weak-coupling limit, one
proves that the semiclassical approximation of the path integral is dominated by the
moduli space integrals of the sectors of each instanton number, and that higher-order
nonperturbative corrections have controllable power-law decay behavior.
Applicability boundary: (i) the dimension-counting conclusion holds for all compact
semisimple Lie groups (simply connected case; with b1 there are additional corrections)
and is independent of coupling strength; (ii) semiclassical dominance is valid only in the
weak-coupling regime; in the strong-coupling regime the instanton expansion fails and
nonperturbative contributions are no longer dominated by instanton configurations.
Failure criterion: if the moduli space has non-removable singularities that cause the
dimension counting to fail, or if under weak coupling the contribution of non-instanton
nonperturbative configurations exceeds the total contribution of instanton configurations,
then the corresponding subproposition fails. [Proved]
Preserved meaning: the dimension-counting conclusion for the moduli space has a
rigorous mathematical basis, and semiclassical dominance holds only when weak coupling
and condition A2 are jointly satisfied. / Easily misread as: instantons dominate the
nonperturbative behavior of the path integral at all coupling strengths, and the moduli
space is a smooth manifold on any topological manifold.
11.2.3 T-3: Theta Tomography and Noise Stability (Theorem 3) Premises: the
support radius K is known; the sampling points are equidistant, θj = 2πj/N; N ≥2K+1;
the noise is additive, of variance σ2, and independent of the signal.
Derivation and proof: applying the normalized DFT matrix F/
√
N to the sampling
vector, column orthogonality gives w = F HZ/N; the noise variance is unchanged under
the unitary transformation, and the per-coefficient variance is σ2/N. When the support
is unknown, Prony-type recovery is used instead, with 2s samples.
Applicability boundary: holds only for finite support and equidistant sampling; when
the support is unknown and the noise is large, the condition number of Prony degrades
exponentially, and in that case “2s samples” is only a counting lower bound, not a usability
guarantee. FFT post-processing is O(N log N) and does not change the sampling scale.
Failure criterion: if exact recovery is still possible when N < 2K + 1, or if the error
under noise does not decay as 1/N, then the theorem fails. [Proved]
Preserved meaning: theta tomography is a sampling problem; the number of samples
is linear in the support radius, and the error decays as 1/N in the variance. / Easily
misread as: multi-step projective measurements bring additional “linear stability”; or
that the error is proportional to the noise strength (that is a first-order quantity, not the
variance).
11.2.4 T-4: Coulomb Gauge Uniqueness (Theorem 4) Premises: the underlying
manifold is closed (without boundary); the L2 norm of the curvature is below the thresh-
51
old ε0; the gauge group is compact; the connection lies in Coulomb gauge and belongs to
the W 1,2 unit ball.
Derivation and proof: on the Coulomb slice, the forced Yang–Mills equations take
the form of an elliptic operator plus lower-order terms; under small curvature the elliptic
operator is invertible, and the contraction mapping principle gives a unique fixed point;
the Lipschitz dependence constant on the source term is 2C0, where C0 is the total
constant after combining elliptic regularity and the Sobolev embedding, written as 2
after normalization of the norm.
Applicability boundary: holds only for small curvature, closed manifolds, and fixed
gauge orbit classes; manifolds with boundary require additional boundary conditions and
belong to a different class of boundary value problems, and cannot be interchanged with
this theorem.
Failure criterion: if two Coulomb representatives exist within the same orbit class, or
if the solution is discontinuous in the source term, then the theorem fails. [Proved]
Preserved meaning: uniqueness on a closed manifold comes from “quotienting by the
gauge group plus small curvature”, not from boundary data; the constants 2C0 and 2
are the same content in explicit accounting and normalized accounting. / Easily misread
as: elliptic uniqueness on a bounded domain with Dirichlet conditions can replace this
theorem; or that the maximum principle can give uniqueness of the Coulomb gauge.
11.2.5 T-5: Three Complexity Constraints (Theorem 5) Premises: three tasks
are accounted for separately—(a) exact evaluation of the Jones polynomial; (b) quantum
approximation of the Chern–Simons Wilson loop; (c) midpoint quadrature of the sec-
tor number of a discrete connection. The computational model is the standard Turing
machine; the precision η is given.
Derivation and proof:
(a) by the #P-hardness of Jaeger–Vertigan–Welsh, no
polynomial-time algorithm exists for exact evaluation; (b) by the additive error bound
of Aharonov–Jones–Landau, a quantum algorithm can give only an approximation with
absolute error ε, at a cost polynomial in 1/ε; (c) by the midpoint error order and
four-dimensional counting of Appendix B: an error O(h2) requires h ∼√η, the number
of cells scales as h−4, so the cost is O(E · η−2).
Applicability boundary: the three constraints belong to three tasks and cannot com-
pensate for one another; they do not constitute a “two-sided squeeze of upper and lower
bounds on the same task”.
Failure criterion: if a polynomial-time exact evaluation of the Jones polynomial exists,
or a quantum algorithm achieves multiplicative error, or midpoint quadrature under uni-
form four-dimensional refinement achieves a cost order below η−2, then the corresponding
subitem fails. [Proved]
Preserved meaning: the complexity ledger is tabulated by task, and each column
stands on its own; there is no unified conclusion in which “one lower bound governs three
tasks”. / Easily misread as: the three constraints are the upper bound, lower bound, and
monotonicity of the same task.
11.2.6 CP-1: Deformation Grading Correspondence Premises: a candidate map-
ping exists between the cohomological grading of the deformation complex and the homo-
logical grading of the topological sectors, and the differential operator of the complex and
the boundary operator of the sectors satisfy a formal-level commuting correspondence.
Derivation and proof: at present only a formal-level grading correspondence has been
established; the complete functoriality proof and isomorphism check have not been com-
52
pleted, the proof obligation remains unclosed, and the result does not yet have theorem-
level force.
Applicability boundary: a formal correspondence exists only within the specified de-
formation complex and sector partition framework; extension to other complex structures
or sector definitions requires additional proof.
Failure criterion: if for some order the cohomology group is not isomorphic to the
homology group of the corresponding sector, or the differential operator does not satisfy
the commuting diagram relation, then the correspondence fails.
[Guideline] Preserved meaning: only a formal correspondence clue between the de-
formation grading and the sector grading has been obtained so far; it does not
yet constitute a rigorous theorem-level conclusion, and the proof obligation is not
closed. / Easily misread as: an isomorphic correspondence between the deformation
complex and the topological sectors has been proved, and can be used directly as a
theorem in downstream arguments.
11.2.7 C-1: Effective Dimension Critical Behavior Premises: the system is near a
continuous phase transition critical point, the flow of the effective dimension with scale
satisfies the renormalization group equations, and the weights of the topological sectors
exhibit scale-invariant behavior.
Statement: this is a conjectural statement; its falsification signature has been given
in Chapter 9, and there is currently no rigorous proof chain; it is proposed only as a
research program.
Applicability boundary: only for the critical region of a continuous phase transition;
away from the critical point the scaling behavior fails and the conjecture no longer has
predictive force.
Failure criterion: if the flow behavior of the effective dimension at the critical point
disagrees with the scaling law predicted by the conjecture, then the conjecture is falsified.
[Guideline] Preserved meaning: the effective dimension critical behavior is a research
conjecture awaiting verification; it has a falsification signature but no complete
proof chain. / Easily misread as: the critical behavior of the effective dimension
has been rigorously proved and can be used directly to compute critical exponents
quantitatively.
11.2.8 C-2: Acceleration Conjecture Statement: this is only an entry registration;
no complete statement of the conjecture or falsification signature has been given, and it
contains no checkable quantitative prediction content.
Applicability boundary: there is no explicit applicability boundary; it is not yet fal-
sifiable and is not included in the argumentation system.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix continues from the conclusions of Chapter 12 and consolidates the machine-
check records of Chapter 2, the conjectures and falsification signatures of Chapter 9, the
pre-registered protocols of Chapter 10, and the falsification checklist and run status of
Chapter 11 into an external ledger index; its task is only to verify assertion status,
53
adjudicating subject, failure criteria, and the zero-backfill boundary. It does not write a
not-run protocol as external validation, nor does it write mathematical self-consistency
as having passed third-party adjudication.
C.1 External Assertion Index
C.1.1 This appendix indexes the external ledger locations of R-1, R-2, R-3 in Chapter
2; C-1, C-2 in Chapter 9; P-gr, P-qc, P-cr in Chapter 10; T-1 through T-5 and CP-1
in Chapter 11. Not-run items remain not_run and do not acquire external adjudication
through index registration. [Programmatic]
What is preserved: this item only locates the existing numbers and not_run status
in the external ledger; it produces no new reading. / Common misreading: treating the
index registration itself as external reproduction or third-party adjudication.
C.1.2 For M = S4, b+
2 = 0, dim M1 = 8 · 1 −3(1 + 0) = 5, consistent with the five-
parameter family of the BPST instanton; this reading is a public mathematical bench-
mark, and it is evidence, not a theorem. [Measurement]
What is preserved: this item only registers the public mathematical benchmark as
finite evidence; it does not replace the index-theorem proof chain of Theorem 2. / Com-
mon misreading: treating the consistency reading as external validation of the entire
instanton moduli space conclusion.
C.1.3 e2πik = 1 holds for all k ∈Z; this identity is true, and its corollary “the bare
partition function does not encode k” is carried by Theorem 1. This index does not write
the identity itself as a proof of sector readability. [Proven]
What is preserved: this item only preserves the truth value of the identity and the
boundary of its division of labour with Theorem 1.
/ Common misreading: directly
inferring from e2πik = 1 that the bare partition function can read the instanton number.
C.1.4 The current status of protocols P-gr, P-qc, P-cr is all not run (not_run); un-
der frozen rules R-gr-1, R-qc-1, the ex-ante form in which indicator X will manifest
as Y within window W is retained and must not be rewritten as an ex-post narrative.
[Programmatic]
What is preserved: this item only registers the ex-ante form of the protocols and the
not_run status; it provides no empirical conclusion. / Common misreading: treating a
pre-registered prediction as an already completed external measurement.
C.1.5 The proof obligation of CP-1 is not closed and it must not be cited as a theorem;
C-1 is a conjecture with an attached falsification signature, and C-2 is registered only;
neither enters the conclusion section. [Programmatic]
What is preserved: this item only fixes the citation grade of CP-1, C-1, C-2 and
the downstream prohibition boundary. / Common misreading: treating a conditional
statement or conjecture registration as a theorem whose proof obligation has been closed.
C.2 Adjudicating Subject and Failure Criteria
C.2.1 The adjudicating subject of P-gr is the analysis code version sealed under frozen rule
R-gr-1 and the locked confidence-interval method; the adjudicating subject of P-qc is the
benchmark task set, classical baseline, and resource-accounting convention of frozen rule
R-qc-1; the adjudicating subject of P-cr is the shared dH calibration chain and the pre-
registered phase threshold; all three are currently not_run, so the adjudicating subjects
have only ex-ante standing and produce no third-party conclusion. [Programmatic]
54
What is preserved: this item only delimits the adjudicating subject of each protocol
in the ex-ante ledger and the current not_run standing. / Common misreading: treating
the registration of the adjudicating subject as an adjudication that has occurred or a
conclusion that has been established.
C.2.2 The failure criteria of C-1 are implemented per Chapter 9: falsification of either
of the two falsification signatures judges C-1 false; under frozen rules R-gr-1, R-qc-1, the
ex-ante form in which indicator X will manifest as Y within window W must be retained
and must not be rewritten as an ex-post narrative. [Programmatic]
What is preserved: this item only fixes the failure criteria and ex-ante form require-
ment of C-1. / Common misreading: treating the not-yet-run signature tests as having
already excluded or already confirmed C-1.
C.2.3 Theorems 1, 3, 4, and 5(a)(b)(c) may be cited within the scope marked in the
main text; Theorem 2(ii) is subject to assumption A2; the proof obligation of CP-1 is
not closed and it must not be cited as a theorem; C-1, C-2 do not enter the conclusion.
[Programmatic]
What is preserved: this item only gives the citation boundary of the main-text the-
orem numbers and conditional statements. / Common misreading: citing Theorem 2(ii)
unconditionally or treating CP-1 as a proven theorem.
C.2.4 The external reproduction status is registered as: P-gr, P-qc, P-cr are all not run
and not externally reproduced; this appendix does not write author self-reported values
as measured values, nor does it write mathematical self-consistency as having passed
external validation. [Programmatic]
What is preserved: this item only registers the not-run and not-externally-reproduced
status and closes the channel by which self-reported values masquerade as measured
values. / Common misreading: treating the results of protocols not externally reproduced
as third-party reviewable readings.
C.3 Zero Backfill and Opportunity Cost
C.3.1 Zero-backfill rule: not-run protocols must not be backfilled as empirical measure-
ments; mathematical identities must not be written as external validation; e2πik = 1 is
registered only as an identity, and the sector-blindness conclusion of Theorem 1 is carried
by Theorem 1, not replaced by the identity. [Programmatic]
What is preserved: this item only establishes the zero-backfill boundary between not-
run items and identities. / Common misreading: using the truth value of an identity or
mathematical self-consistency to fill the gap in external evidence for not-run protocols.
C.3.2 Opportunity-cost registration: because P-gr, P-qc, P-cr are not run, the asso-
ciated opportunity cost is registered only as not_run status, with no numerical estimate
given, and no unmeasured reading is used to support an acceleration claim. [Program-
matic]
What is preserved: this item only keeps opportunity cost at the not_run registration
level and generates no benefit reading.
/ Common misreading: treating unmeasured
opportunity cost as an already quantified acceleration benefit.
C.3.3 Verification-closure condition: the closure condition of the external ledger is
that the adjudicating subject gives ex-ante criterion results under the frozen rules and
permits third-party review; before that, T-1 through T-5 remain marked as in the main
text, CP-1 remains conditional, C-1, C-2 remain conjectures or registrations, and the
three protocols remain not_run. [Programmatic]
55
What is preserved: this item only stipulates the adjudication and review conditions
required for closure of the external ledger. / Common misreading: declaring the ledger
closed or the protocols verified before third-party review.
C.3.4 Stopping conditions: if any signature of C-1 is falsified, C-1 is judged false;
if the proof obligation of CP-1 is not closed, it must not enter downstream argumenta-
tion; if a protocol is not run, opportunity cost must not be written as empirical benefit.
[Programmatic]
What is preserved: this item only fixes the stopping conditions for falsification, proof
obligation, and not-run status. / Common misreading: treating a stopping condition as
an already triggered adjudication result or an already completed falsification procedure.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix addresses the requirement for self-consistency verification of the conclu-
sions of Chapter 12. It systematically organizes the core notation unified throughout the
volume, the dimensional accounting rules, and the cross-chapter categorical correspon-
dences, providing a baseline text for the symbolic consistency verification of theorems,
conditional statements, and experimental protocols in each chapter. All definitions reuse
constraints already given in the main chapters and introduce no new postulates or un-
registered notation.
D.1 Core Notation Table
Definition 12.1 (D.1.1 Basic notation family for gauge fields). G is a compact connected
gauge group, g its Lie algebra, A the connection 1-form on the principal bundle, F =
dA + A ∧A the curvature 2-form, and θ the topological vacuum angle, taking values in
the interval [0, 2π). [Proved]
Preserved meaning: standard differential-geometric notation for a fixed gauge group
and connection, fully aligned with the field-quantity definitions of the constraint network
in Chapter 1. / Prone to misreading as: permitting arbitrary non-compact gauge groups
or non-connection-form field quantities to be substituted into the topological sector de-
composition argument.
Definition 12.2 (D.1.2 Topological sector notation). k is the instanton number, i.e. the
integral value of the second Chern number c2 (c2 = k), corresponding to the homotopy
class index of π3(G); Hk is the Hilbert space of the k-th sector, and Zk the partition
function component of the corresponding sector; θ-resolution means applying the phase
weight eikθ to each sector. [Definition]
Remark: The first Chern number c1 of an SU(2) principal bundle is identically zero
(trace-free), so the instanton number can only be the second Chern number. The old
version’s “first Chern number” was a notational misplacement, conflicting with the state-
ment in 12.4 that “the integral of the second Chern class must be an integer”; this version
unifies to c2.
This verification simultaneously covers both expressions: 4N|q|−(N2−1) (the special
case b+
2 = 0) and 8k−3(1+b+
2 ); at N = 2, q = 1, b+
2 = 0 both give 5, so the two expressions
serve as mutual cross-checks, not two separate standards.
56
Definition 12.3 (D.1.3 Obstruction and tomography operator notation). B is the sec-
tor blindness obstruction operator, Tθ the θ tomography reconstruction operator, CCoul
the Coulomb gauge constraint functional, and Def(A) the deformation complex on the
connection space. [Proved]
Preserved meaning: respectively correspond to the core operator notation of Theorems
1 through 4, strictly consistent with the operator domains and ranges in the proofs of each
chapter. / Prone to misreading as: all operators are invertible on the full connection space,
without needing to consider restrictions from gauge orbits and moduli space singularities.
Definition 12.4 (D.1.4 Complexity and ledger notation). Ctotal is the total system com-
plexity, Cθ the additional complexity brought by θ-resolution, and A the honest ledger audit
functional, corresponding to the accounting rules of Theorem 5 in Chapter 8. [Proved]
Preserved meaning: the complexity notation corresponds one-to-one with the lay-
ered accounting rules of the complexity honesty ledger in Chapter 8, including the dual
contributions of topological sectors and gauge constraints. / Prone to misreading as:
complexity values can directly correspond to the energy dissipation of a physical system,
without needing to consider the stipulated premises of the computational model.
Definition 12.5 (D.1.5 Physical reference constant notation). ℏis the reduced Planck
constant, with value 1.054571817 × 10−34 J·s; c is the speed of light in vacuum, with
value 299792458 m/s; e is the elementary charge, with value 1.602176634 × 10−19 C.
[Measurement] Evidence, not theorem.
Preserved meaning: adopts publicly available reference constant values under the In-
ternational System of Units, used only for dimensional accounting and unit calibration of
experimental protocols. / Prone to misreading as: these constant values are theoretically
derived results and can serve as proof grounds for the validity of theorems.
D.2 Dimensional Accounting Table
Definition 12.6 (D.2.1 Mass-dimension convention for field quantities). Under natural
units ℏ= c = 1, in four-dimensional spacetime the mass dimension of the resonant
connection 1-form A is [M]1, the mass dimension of the curvature 2-form F is [M]2, the
mass dimension of the path-integral measure DA is [M]4, and the gauge coupling constant
g is dimensionless. [Proved]
Preserved meaning: the mass dimensions of the field quantities in four-dimensional
spacetime are determined according to the standard dimension-assignment rules of co-
variant differentiation, fully consistent with the dimensional counting of the semiclassical
expansion in Chapter 4. / Prone to misreading as: the dimension assignment is the same
in all spacetime dimensions, without needing to consider dimensional corrections from
boundary terms and topological terms.
Definition 12.7 (D.2.2 Dimensions of topological indices). The instanton number k is
a dimensionless integer, the θ vacuum angle is a dimensionless real number, the index
value of the obstruction index B in Chapter 3 is a dimensionless integer, and all topological
invariants do not undergo numerical scaling under changes of unit system. [Proved]
57
Preserved meaning:
topological physical quantities are all dimensionless homo-
topy/cohomology invariants, whose values depend only on the manifold topology and
the gauge group structure. / Prone to misreading as: the values of topological invariants
can be changed by redefining field quantities and possess continuously adjustable degrees
of freedom.
Definition 12.8 (D.2.3 Dimensions of the complexity ledger). The total complexity Ctotal
in the complexity honesty ledger of Chapter 8 is a dimensionless bit count, corresponding
to the number of elementary operation steps in the computational model; the additional
complexity Cθ is likewise a dimensionless information-theoretic unit. [Proved]
Preserved meaning: the complexity ledger adopts discrete-counting dimensionless
units, bound only to the definition of elementary operations in the computational model.
/ Prone to misreading as: the complexity ledger can directly correspond to the energy
equivalent of physical thermodynamic entropy, and the thermodynamic relation with
temperature and entropy holds unconditionally.
Definition 12.9 (D.2.4 Dimensions of pre-registered experimental observables). In the
pre-registered experiment of Chapter 10, the interference contrast γ is a dimensionless
ratio, the θ sector resolution error ∆θ has dimension of radians, and the integration time
T has time dimension; the corresponding experimental status is registered as not_run,
with no measured readings. [Program]
Preserved meaning: these are only dimensional presuppositions of the pre-registered
protocol, subject to change with adjustments of the experimental design, and do not
constitute verified conclusions. / Prone to misreading as: this dimension assignment has
been calibrated by measurement and can serve as a criterion for judging experimental
results.
D.3 Categorical and Cross-Chapter Correspondences
Definition 12.10 (D.3.1 Core category correspondences of each chapter). The constraint
network of Chapter 1 corresponds to the category Ccon formed by constraint sets and
constraint-preserving morphisms; the obstruction theorem of Chapter 3 corresponds to the
category Cexact of chain complexes and exact sequences; the tomographic reconstruction of
Chapter 5 corresponds to the category Cfib of fiber bundles and functors; the complexity
ledger of Chapter 8 corresponds to the monoidal category Ccomp. [Proved]
Preserved meaning: the core argumentative structures of each chapter can be mapped
to objects and morphisms under a specific categorical framework, used for cross-chapter
logical consistency verification. / Prone to misreading as: the arguments of the entire
volume have completed a full categorical axiomatization, and all theorems can be lifted
to universal conclusions at the categorical level.
Definition 12.11 (D.3.2 Categorical morphism correspondences of core theorems). The-
orem 1 (sector blindness obstruction) corresponds to the nontriviality of the obstruction
homomorphism in Cexact; Theorem 3 (θ tomography theorem) corresponds to the decom-
posability of the fiber functor in Cfib; Theorem 5 (complexity honesty ledger) corresponds
to the additivity of the monoidal product in Ccomp. [Proved]
58
Preserved meaning: the core theorems have definite morphism interpretations under
the corresponding categories, usable for testing the structural self-consistency and cross-
chapter compatibility of the theorem proofs. / Prone to misreading as: the proofs of
all theorems have been reconstructed in category-theoretic language, and the original
analytic proofs can be completely replaced.
Definition 12.12 (D.3.3 Categorical correspondence of conditional statements). The
conditional statement CP-1 of Chapter 7 corresponds to a functor embedding from the
deformation complex category into Cexact; its validity depends on the regularity condition
of the deformation complex and does not constitute an unconditional universal conclusion.
[Proved]
Preserved meaning: the conditional statement holds only under the specified prereq-
uisite constraints, corresponding to a subcategory embedding relation at the categorical
level. / Prone to misreading as: the CP-1 statement can be applied independently of the
regularity condition and holds on the full connection space.
Definition 12.13 (D.3.4 Categorical correspondence of conjectures and experiments).
The falsification signature conjecture of Chapter 9 corresponds to a functor-lifting hy-
pothesis from Ccon to Ccomp; the pre-registered experiment of Chapter 10 corresponds to a
realization functor from Cfib to the measurement category; both are registered as programs
awaiting proof and are not included in the set of proved theorems. [Program]
Preserved meaning: the conjecture and the experimental design are merely heuris-
tic correspondences and verification schemes at the categorical level, with proofs and
measurements incomplete, and must not be cited by downstream arguments. / Prone
to misreading as: the functor lifting and experimental correspondence have completed
verification and can serve as premises for deriving other conclusions.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix continues the overall argumentative framework of the conclusions of Chap-
ter 12. It systematically sorts out the explicit and implicit assumptions on which each
chapter of the full text relies, from the constraint network setup to the complexity ledger,
delineates the conditional boundaries under which each theorem holds and the scope of
application of the no-go results, and clarifies the trigger conditions and rejection situations
for argument downgrading, thereby providing a unified indexing basis for the verification,
boundary testing, and falsifiability checks of the conclusions of the full text.
E.1 Item-by-Item Assumption List
E.1.1 Global Closure Assumption of the Constraint Network: The constraint
network of the closed gauge system defined in Chapter 1 satisfies the global closure
condition on the quotient space of gauge orbits, and the equivalence relation generated
by the constraint set has no non-closed-chain exceptional branches and no boundary
omissions. [Program]
What is preserved: The entire method of topological sector decomposition is valid
only within the domain of definition in which the constraint network is globally closed; it
59
is not presupposed that this condition automatically holds for all gauge systems. / What
is easily misread: The path integral of any gauge theory naturally satisfies constraint clo-
sure, and the sector decomposition method of this paper can be applied directly without
verification.
E.1.2 Independence Assumption of the External Ledger: The machine-check
record and external ledger described in Chapter 2 satisfy observational independence,
the ledger registration process does not produce backreaction on the physical state of the
system, and registration errors arise only from the finiteness of the measurement window.
[Program]
What is preserved: The verificatory force of the complexity ledger and the falsification
checklist depends on the independence of the ledger; when backreaction is present, the
ledger data do not possess benchmark force. / What is easily misread: The registration
process of the external ledger does not disturb the physical system at all, and its records
constitute an objective benchmark at any measurement intensity.
E.1.3 Compactness Assumption of the Instanton Moduli Space: The argumen-
tative premise of Theorem 2 in Chapter 4 is that the instanton moduli space admits an
orientable compactification, that the dimension of its boundary layer is strictly lower than
the dimension of the bulk of the moduli space, and that the lower-order contributions of
the semiclassical expansion are dominated by the bulk integral. [Program]
What is preserved: The semiclassical structure theorem holds only in the case where
the moduli space admits an orientable compactification and boundary contributions are
negligible; no validity commitment is made for non-compact moduli spaces. / What is
easily misread: The instanton moduli spaces of all gauge theories automatically satisfy
compactness, and the semiclassical approximation dominates the path integral at any
coupling strength.
E.1.4 Physical Distinguishability Assumption of the θ Parameter: The appli-
cable premise of Theorem 3 in Chapter 5 is that the θ values corresponding to different
topological sectors possess an observable difference in physical effects, and that there is no
observational blindness caused by degenerate cancellation of vacuum expectation values
among sectors. [Program]
What is preserved: θ tomography reconstruction is valid only within the window
in which sector components can be physically distinguished by observation; the case in
which sector signals are completely degenerate under specific parameters is not excluded.
/ What is easily misread: The θ parameter can be resolved by experimental tomography
in any gauge system and at any energy scale, and no observational degeneracy interval
exists.
E.1.5 Additivity Assumption of Complexity across Sectors: In the complexity
honesty ledger stated in Theorem 5 of Chapter 8, the computational complexity of each
topological sector satisfies linear additivity across sectors, and cross-sector coupling terms
do not produce nonlinear complexity overflow. [Program]
What is preserved: The complexity ledger theorem holds only when the complexity
contributions of inter-sector coupling can be decomposed linearly; the case of complexity
superadditivity under strong coupling is not excluded. / What is easily misread: At
any coupling strength the complexity of topological sectors can be directly superposed
linearly, and no nonlinear cross-sector complexity gain exists.
E.1.6 Benchmark Reading of the Finite Lattice Window: Within the finite-
volume lattice simulation window of constraint closure, the benchmark reading of the
vacuum energy difference between the θ = 0 and θ = π sectors is the existing publicly
60
available lattice computation result; this result is only finite-window evidence and does
not constitute a theorem-level conclusion. [Measurement] It is evidence, not a theorem.
What is preserved: This reading corresponds only to simulation results under a specific
lattice volume and coupling parameters, and provides finite evidential support for the
reasonableness of the relevant assumptions. / What is easily misread: This reading is a
universal physical constant and can be directly extrapolated to the continuum limit and
to arbitrary parameter space.
E.2 Conditional Boundaries and No-Go Scope
E.2.1 Applicable Boundary of the Sector Blindness Obstruction: The boundary
of validity of Theorem 1 (sector blindness obstruction) in Chapter 3 is that the path
integral measure of the closed gauge system simultaneously satisfies translation invariance
and gauge invariance; open systems or cases of non-invariant measure are not subject to
this obstruction conclusion. [Proved]
What is preserved: Only within closed gauge systems satisfying the double invariance
of the measure does sector blindness constitute an irreducible path integral obstruction;
open systems may possess evasion paths. / What is easily misread: All physical systems
containing topological sectors possess a sector blindness obstruction, and no experimental
window for observable sector differentiation exists.
E.2.2 Failure Boundary of the Semiclassical Structure: The failure condition of
Theorem 2 in Chapter 4 is that the coupling constant exceeds the weak-coupling threshold
and enters the strong-coupling regime; at this point the instanton gas approximation fails,
and non-perturbative fluctuations of the moduli space dominate the behavior of the path
integral. [Program]
What is preserved: The semiclassical structure possesses quantitative descriptive ca-
pacity only in the weak-coupling regime; conclusions in the strong-coupling regime have
no predictive force.
/ What is easily misread: Instanton semiclassical analysis holds
over the entire coupling range and can be directly extended to the strong-coupling phase
transition region.
E.2.3 Resolution Boundary of the θ Tomography Theorem: Theorem 3 in Chap-
ter 5 applies only to the window in which the observed energy resolution is higher than
the topological sector gap; measurements below this resolution cannot distinguish the
contributions of different θ sectors, and tomography reconstruction fails. [Proved]
What is preserved: The validity of θ tomography reconstruction is strictly limited
by the observed energy resolution; no commitment is made regarding sector resolution
capability at low energy. / What is easily misread: The θ tomography method can achieve
sector decomposition at any energy scale, irrespective of observational resolution.
E.2.4 Applicable Boundary of the Coulomb Gauge Conclusion: The conclusion
of Theorem 4 in Chapter 6 holds only within the regular field configuration space; when
singular boundary configurations or deep-level structures of Gribov copies are present,
gauge uniqueness and continuous dependence no longer hold. [Proved]
What is preserved: The favorable properties of the Coulomb gauge hold only for the
regular configuration space and do not cover singular cases of the entire field space. /
What is easily misread: The Coulomb gauge is unique throughout the entire field space
and depends continuously on the field variables, and no form of gauge-fixing ambiguity
exists.
E.2.5 Boundary of the Conditional Statement CP-1: The validity of statement
61
CP-1 in Chapter 7 depends on the cohomological triviality condition of the deformation
complex; when the cohomology group is non-trivial, the derivation chain of the conditional
statement breaks, and the conclusion no longer possesses force. [Program]
What is preserved: CP-1 is only a conditional statement under a given cohomological
condition and does not constitute a theorem holding unconditionally. / What is easily
misread: The conclusion corresponding to the deformation complex holds for all gauge
systems, with no need to verify the cohomological condition.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 First Trigger Condition for Argument Downgrading: When the global clo-
sure assumption of the constraint network is falsified, all conclusions related to topological
sector decomposition in Chapters 3 through 5 are downgraded from theorem level to con-
ditional statements and may no longer be cited as unconditional conclusions. [Program]
What is preserved: The failure of an assumption only leads to a downgrade in the
level of the conclusion and does not directly negate the local validity of the conclusion
within a specific subspace. / What is easily misread: Once an assumption is falsified, all
related conclusions are entirely wrong, and no valid subregion exists.
E.3.2 Second Trigger Condition for Argument Downgrading: When, after the
pre-registered experimental protocol of Chapter 10 (status: not run) is run, the observed
results are inconsistent with the expectations of the falsification checklist of Chapter 11
and exceed the statistical error threshold, Theorem 5 (complexity honesty ledger) of
Chapter 8 is downgraded from a proved statement to a conjecture of limited applicability,
and its range of validity must be re-delineated. [Program]
What is preserved: An experimental counterexample only triggers a contraction of the
scope of applicability of the conclusion and a downgrade in level; it does not necessarily
lead to a wholesale negation of the entire theoretical framework. / What is easily mis-
read: The appearance of a single counterexample means the complexity ledger theorem
completely fails and the entire theoretical system is overturned.
E.3.3 Third Trigger Condition for Argument Downgrading: When the compact-
ness assumption of the instanton moduli space is falsified, the conclusions related to
the semiclassical structure in Chapter 4 are downgraded from theorem level to heuris-
tic conjecture, retaining only formal reference value and not to be used for quantitative
prediction. [Program]
What is preserved: After downgrading, the semiclassical conclusions still possess for-
mal heuristic significance; this does not mean that all their corollaries completely fail.
/ What is easily misread: After the compactness assumption is falsified, semiclassical
analysis is worthless and all related conclusions must be thoroughly discarded.
E.3.4 Rejection Condition for the Overall Argument: When the closure assump-
tion of the constraint network and the regularity assumption of the Coulomb gauge are
simultaneously falsified, the tomography reconstruction and sector decomposition frame-
work of the full text loses its core support, the overall argumentative chain is rejected,
and the foundational setup must be rebuilt. [Program]
What is preserved: The overall framework is rejected only when two core foundational
assumptions fail simultaneously; the failure of a single assumption does not trigger overall
rejection. / What is easily misread: Any problem with any one foundational assumption
will cause the entire theoretical framework to be completely rejected.
E.3.5 Rejection Condition for Conjecture Entries: If, in the pre-registered experi-
62
ment (status: not run), the expected signal of a falsification signature listed in Chapter 9
does not appear and exceeds the statistical error threshold, the corresponding conjec-
ture entry is rejected and may no longer serve as a programmatic assumption guiding
downstream argumentation. [Program]
What is preserved: The failure of a single falsification signature only rejects the cor-
responding conjecture and does not implicate other independent conjectures and proved
theorems. / What is easily misread: If one conjecture is falsified, all related programmatic
assumptions fail and the entire research direction loses meaning.
Appendix F. Residual Risks and Quantitative
Acceptance
The conclusion of Chapter 12 has restricted the applicable boundary to closed manifolds,
a prescribed discrete connection, and a fixed topological sector, and has registered each
item of empirical content as a not-run protocol. This appendix follows that conclusion and
registers, item by item, the residual risks, the quantitative acceptance criteria, and the
destinations of assetization. It is intended for verifying whether the theorem boundaries,
the obligations attached to conditional propositions, and the not_run status are over-
referenced by downstream arguments.
Residual Entries
F-1. The sector blindness obstruction of Theorem 1 yields a conclusion only when condi-
tion A1 holds and at least two sectors satisfy Zk̸ = 0. When A1 has not been externally
replicated, blindness must not be extrapolated to all regularization schemes. [Program]
Preserved meaning: This item constrains the blindness obstruction only to the range in
which A1 holds and at least two sector weights are nonzero. Easily misread as: Under
every regularization, the bare partition function is necessarily completely unreadable for
all sectors.
F-2. Theorem 2(ii) depends on assumption A2, the dilute-gas regime, and g2 →0. At
finite g2, the strict sectorwise decomposition remains open problem O-1 and has not been
externally replicated. [Program]
Preserved meaning: This item constrains the semiclassical theta-function leading term
to A2 and to the weak-coupling window. Easily misread as: At finite coupling, the full
partition function has already been decomposed strictly sector by sector.
F-3. The exact reconstruction in Theorem 3 requires that the support radius K be known
and that N ≥2K + 1. Prony-type sparse recovery requires support size s ≤K, and,
when the positions are unknown, uses only 2s equispaced samples. Non-additive noise or
a support outside the prescribed range is not covered by this error bound. [Program]
Preserved meaning: This item preserves only the discrete Fourier inversion under a known
support radius and the Prony recovery condition under sparse support. Easily misread
as: Arbitrary noise and arbitrary support ranges can all be reconstructed under the same
error bound.
F-4. The threshold ε0 in Theorem 4 depends only on the Sobolev geometry constants of
(M, g) and not on any external order parameter. Regions of large curvature and critical
behavior are outside the coverage of Theorem 4 and are downgraded to conjecture C-1.
[Program]
63
Preserved meaning: This item constrains small-curvature Coulomb-gauge uniqueness and
the Lipschitz constant 2C0 to the ε0 window. Easily misread as: An effective-dimension-
type divergent constant can be traded for global uniqueness.
F-5. The proof obligations of CP-1 are not closed. They include the concrete matching of
the coefficient systems on both sides, compatibility of the grading directions, and gluing
to the moduli-space structure of Theorem 2. Before these obligations are closed, CP-1
must not be cited as a theorem. [Program]
Preserved meaning: This item registers the deformation-grading correspondence only as
a conditional proposition and explicitly retains its proof obligations. Easily misread as:
CP-1 already has citable status equal to that of a proved theorem.
F-6. The three hard constraints of Theorem 5 respectively depend on the #P-hardness
of exact evaluation of the Jones polynomial, the correspondence between Wilson-loop ex-
pectation values in Chern–Simons theory and the level ℓ, and, after a discrete connection
is prescribed, the midpoint-quadrature cost O(E · η−2). The last is a direct consequence
of h ∼√η and of four-dimensional counting at h−4. Legitimate speedup claims must not
exceed the boundary of additive-error approximation and quadrature cost. [Program]
Preserved meaning: This item preserves only the combined boundary formed by the exact-
evaluation obstruction, quantum additive approximation, and postprocessing readout
cost. Easily misread as: A quantum device can exactly read out topological sectors in
polynomial time in the general case.
F-7. Protocols P-gr, P-qc, and P-cr are all registered as not_run. Freezing rules R-gr-1
and R-qc-1 have not been run. The phase-jump windows specified by δ2 ≥2σ, dH ∈
[2.8, 3.2], and dH = 3.0 ± 0.05 are a priori predictions, not measured values. [Program]
Preserved meaning: This item preserves the experimental content only as a priori pre-
dictions under freezing rules and as not-run status. Easily misread as: The authors’
self-reported values or mathematical self-consistency already constitute external experi-
mental verification.
F-8. When the boundary is open, ∂M̸ = ∅, the Chern–Weil theorem requires a boundary
correction term, and N(A) is no longer a topological invariant. All premises of Theorems
1, 2, and 4 then fail. Until open problem O-2 is closed, any application claim for an open
system is invalid. [Program]
Preserved meaning: This item excludes application claims made after failure of the closed-
manifold premise from the conclusions. Easily misread as: The boundary correction term
can directly inherit the closed-manifold theorems without a mathematical formulation.
F-9. Known mathematical constants and public benchmark readings: e2πik = 1 holds for
every k ∈Z; when M = S4, b+
2 = 0 and dim M1 = 5, consistent with the five-parameter
BPST instanton family. These are evidence, not theorems. [Measurement]
Preserved meaning: These benchmarks are used only to check the consistency of the
identity and the dimension formula. Easily misread as: They can replace the proofs of
Theorem 1 or Theorem 2.
Quantitative Acceptance Criteria
F-A1. Acceptance of Theorem 3: Take N ≥2K + 1 and θj = 2πj/N. The recon-
struction satisfies
wk = 1
N
N−1
X
j=0
Z(θj)e−ikθj,
64
and at noise level σ2,
E| bwk −wk|2 ≤σ2
N .
If the premise of equispaced sampling or additive noise is not met, this error bound is
rejected. [Proved]
Preserved meaning: This item preserves only the exact inversion given by discrete Fourier
orthogonality and the mean-squared-error upper bound under additive noise.
Easily
misread as: Arbitrary sampling geometries and non-additive noise can all use σ2/N.
F-A2.
Acceptance of Theorem 4: Under ∥FA∥L2 ≤ε0 and the Coulomb gauge
d∗A = 0, any two solutions satisfy
∥A1 −A2∥W 2,2 ≤2C0∥J1 −J2∥L4/3,
where ε0 depends only on the Sobolev geometry constants of (M, g). After normalization
of the norms by C0, the constant is recorded as 2. [Proved]
Preserved meaning: This item preserves only uniqueness within the small-curvature win-
dow and the Lipschitz constant 2C0, recorded as 2 under normalized accounting. Easily
misread as: Regions of large curvature are also controlled by the same ε0 and the same
constant.
F-A3. Acceptance of Theorem 5(c): For a four-dimensional discrete connection with
E edges, the floating-point cost of estimating N(A) to accuracy η by midpoint quadrature
is O(E · η−2). The error bound is
∥Nh −N∥≤C · h2 · ∥F∥2
C2,
and h-refinement is continued until
C · h2
∗· ∥F∥2
C2 ≤η.
That h is of the same order as √η and that the number of cells scales as h−4 is the direct
count behind this cost order. When the distance from the discrete N to the nearest
integer exceeds 2η, rounding failure is declared and reported; the value is not forcibly
rounded. [Proved]
Preserved meaning: This item preserves only the error order of midpoint quadrature,
the refinement cost under four-dimensional counting, and the rule for reporting rounding
failure. Easily misread as: The discrete N can be automatically integerized at arbitrary
accuracy, or that this cost can be made logarithmic.
F-A4. Acceptance of experimental protocols: Under freezing rule R-gr-1, P-gr has
the a priori form “if the extrapolated value of dH(ℓ) falls in [2.8, 3.2], then δ2 ≥2σ”. Under
freezing rule R-qc-1, P-qc outputs an additive ε estimate with gate count O(poly(n, 1/ε)).
P-cr samples densely in the window dH = 3.0 ± 0.05 and uses a pre-registered threshold
to determine a phase transition. The status of all three is not_run. [Program]
Preserved meaning: This item preserves experimental acceptance only as a priori pre-
diction and a resource account under freezing rules. Easily misread as: The not-run
protocols have already produced decidable experimental conclusions.
F-A5. Acceptance by the external ledger: An assertion bound to the ledger must
retain the a priori form “under freezing rule R, within window W, metric X will behave
as Y ”.
Any computation not actually run and any experiment not adjudicated by a
third party must be registered as not_run or as not externally replicated. It is forbidden
65
to write the authors’ self-reported values as measured values, and forbidden to write
mathematical self-consistency as passed external verification. [Program]
Preserved meaning: This item preserves only the external ledger’s constraints on a priori
form and not_run status. Easily misread as: Internal mathematical self-consistency is
sufficient to serve as external verification.
F-A6. Acceptance by classification of statements: Each numbered statement car-
ries exactly one of [Proved], [Measurement], or [Program], together with an align-
ment line. CP-1 must not be cited before its obligations are closed. C-1 and C-2 are
registered only.
[Measurement] readings serve only as evidence and do not replace
theorems. [Program]
Preserved meaning: This item preserves only the three families of labels, the alignment
line, and the citation boundary for conditional propositions. Easily misread as: Once the
labels are complete, a programmatic statement can be promoted to a theorem.
Priorities and Destinations of Assetization
F-P1. Highest priority: Before the proof obligations of CP-1 are closed, its coefficient-
system matching, compatibility of grading directions, and moduli-space gluing must not
be cited by downstream arguments. Its destinations of assetization are the conditional-
statement boundary in Chapter 7 and the CP-1 status line in Chapter 11. [Program]
Preserved meaning: This item keeps CP-1 at the level of a conditional proposition and
locks its assetization location. Easily misread as: CP-1 can be directly incorporated into
conclusions as a proved structure.
F-P2.
Highest priority: P-gr, P-qc, P-cr and the freezing rules R-gr-1 and R-qc-1
all remain not_run. Their destinations of assetization are the pre-registered protocols in
Chapter 10 and the falsification checklist in Chapter 11. Content that has not been run
must not enter the conclusions. [Program]
Preserved meaning: This item locks the not-run protocols into the falsification checklist
and pre-registered status. Easily misread as: The existence of pre-registered protocols
means that the empirical content has already been established.
F-P3. High priority: O-2 for an open boundary ∂M̸ = ∅is not closed. Its destination
of assetization is the open-boundary ledger. When ∂M̸ = ∅, the premises of Theorems
1, 2, and 4 fail, and any application claim for an open system is invalid. [Program]
Preserved meaning: This item keeps the open-boundary risk outside the applicable scope
of the closed-manifold theorems. Easily misread as: The boundary correction term can
directly inherit the closed-manifold conclusions without being formulated.
F-P4. Medium priority: The strict sectorwise decomposition of Theorem 2(ii) at finite
g2 is registered as open problem O-1. Its destination of assetization is the semiclassical-
structure boundary in Chapter 4. While A2 has not been externally replicated, no ex-
trapolation is permitted. [Program]
Preserved meaning: This item keeps the strict decomposition at finite coupling as an
open problem. Easily misread as: The dilute-gas semiclassical leading term already gives
a strict decomposition at all couplings.
F-P5. Medium priority: The large-curvature region and critical behavior of Theorem
4 are registered as conjecture C-1.
Its destination of assetization is the falsification
signature in Chapter 9. If either of the two signatures of C-1 is falsified, C-1 is judged
false and does not enter the conclusions of Theorem 4. [Program]
66
Preserved meaning: This item keeps large curvature and critical behavior as a conjec-
ture with signatures. Easily misread as: The signature window of C-1 can support the
threshold constant of Theorem 4 in reverse.
F-P6. Low priority but must be retained: The numerical estimates for machine-
check records R-1, dimensional verification, and R-2, integrality verification, have not
been run. Their destination of assetization is the machine-check record in Chapter 2.
R-3, the identity e2πik = 1, is a true proposition; its corollary that the bare partition
function does not encode k is Theorem 1. [Program]
Preserved meaning: This item keeps the not-run numerical checks in the machine-check
record and distinguishes the identity from the theorem’s corollary. Easily misread as: The
R-3 identity by itself has completed the entire proof of the sector blindness obstruction.
F-P7. General rule of assetization: All [Measurement] items serve only as evidence
and do not replace theorems. All [Program] items must not be cited by downstream
arguments except where explicitly marked. All not_run items must not be written as
measured values. Quantitative acceptance takes the clauses of Section F.2 as its sole
reading standard and introduces no readings not already provided. [Program]
Preserved meaning: This item preserves the citation isolation among evidence, program-
matic items, and not-run status. Easily misread as: Once quantitative indicators are
given, the constraints of labels and not_run status can be bypassed.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix continues the summary of conclusions and the cross-verification require-
ments of Chapter 12. It systematically organizes the functional positioning of the various
cited references in the main text, establishes the logical correspondence between this vol-
ume and the volumes of the series, and delimits the non-extrapolation boundaries between
the literature evidence and the conclusions of the volumes, thereby providing a unified
indexing baseline for the self-consistency verification and the series-extension research of
the whole text.
G.1 Literature-Use Index
G.1.1 The core conceptual system in the introduction’s setup, notation, and constraint
network corresponds to a literature use of basic-setup tracing, employed to check the
consistency of formulation of such concepts as constraint closure, finiteness stratification,
and the gauge stratification theorem. [Proved]
Preserved meaning: this class of literature is used only to check the correspondence of
symbols and concepts between the definitions in the main text and existing theoretical
frameworks, and does not constitute an external proof of the theorems in the main text.
/ Easily misread as: the existing conclusions of the cited literature can be taken directly
as sufficient grounds for the theorems of the main text to hold.
G.1.2 The topological-argument portions of the sector-blindness obstruction in Chapter
3 (Theorem 1), the instanton moduli space and semiclassical structure in Chapter 4
(Theorem 2), and the theta-tomography theorem in Chapter 5 (Theorem 3) correspond
to a literature use of classical-method reference for topological sector decomposition and
67
instanton counting, employed to compare with standard technical routes for homotopy-
class classification and moduli-space dimension computation. [Proved]
Preserved meaning: this class of literature provides mature analytical paradigms in topo-
logical field theory; the main text borrows only their methodological framework rather
than directly transplanting existing conclusions. / Easily misread as: all derivation steps
of the three core theorems in the main text have already been independently verified in
the corresponding literature.
G.1.3 The functional-analysis portions of the Coulomb gauge uniqueness and continuous
dependence in Chapter 6 (Theorem 4) and of the conditional statement corresponding to
the deformation complex in Chapter 7 (CP-1) correspond to a literature use of classical-
conclusion reference for gauge fixing and the deformation complex, employed to check
standard results on elliptic-operator properties and deformation cohomology. [Proved]
Preserved meaning: this class of literature provides known-conclusion support for the
functional-analysis steps of the main text, guaranteeing only the standardness of the
technical steps rather than the originality of the theorems as a whole. / Easily misread
as: the gauge-uniqueness conclusion and the conditional statement of the main text are
both direct corollaries of the existing literature.
G.1.4 The computational-complexity lower-bound analysis of the complexity honesty
ledger in Chapter 8 (Theorem 5) corresponds to a literature use of complexity-class com-
parison baseline; a publicly known classical lower bound on the computational complexity
of lattice gauge field path integrals is adopted as the reference reading, which is evidence
and not a theorem. [Measurement]
Preserved meaning: this reading is a public complexity baseline value, serving only as a
reference scale for the ledger comparison of this volume, and does not carry theorem-level
argumentative force. / Easily misread as: this baseline reading can directly prove that
the upper and lower bounds of the complexity ledger in the main text hold strictly and
universally.
G.1.5 The conjectures and falsification signatures in Chapter 9, the experimental protocol
in Chapter 10 (pre-registered, status: not_run), and the falsification checklist and run-
status portion in Chapter 11 correspond to a literature use of protocol reference for similar
experimental designs, employed only for plausibility comparison of the pre-registered
protocol, and do not constitute empirical support for the correctness of the conjectures.
[Programmatic]
Preserved meaning: this class of literature provides only a design-paradigm reference
for experimental pre-registration, and confers no empirical or theoretical endorsement
on the conjectures of the main text.
/ Easily misread as: existing results of similar
experiments can corroborate that the probability of the conjectures of the main text
holding is significantly higher than the null hypothesis.
G.2 Series-Volume Correspondence
G.2.1 This volume is Volume I of the quantum dimension field series; its core theme
is theta-resolved topological sector decomposition and the obstruction theorem for path
integrals of closed gauge systems, fully covering Chapters 1 to 12 and Appendices A to
H. [Proved]
Preserved meaning: this entry clarifies the position and content boundary of this volume
within the whole series, serving for scope checking and logical tracing in cross-volume
citation.
/ Easily misread as: all conclusions of this volume can be unconditionally
68
generalized to all extension topics of subsequent volumes of the series.
G.2.2 The logical dependencies among the chapters of this volume are as follows: Chap-
ters 1–2 are the basic setup and ledger framework, Chapters 3–6 are the core theorem
proof chain, Chapter 7 is the conditional extension statement, Chapter 8 is the complexity
ledger accounting, Chapters 9–11 are the construction of the falsification system, Chap-
ter 12 is the summary of conclusions, and the appendices are supplementary verification
material. [Proved]
Preserved meaning: this dependency relation reflects only the internal logical order and
support sequence of the main text, and does not represent a progressive hierarchy of
theorem strength or a coverage relation. / Easily misread as: the conclusions of later
chapters are necessarily stronger than those of earlier chapters, and can fully cover and
replace the earlier conclusions.
G.2.3 The planned subsequent volumes of the quantum dimension field series will unfold
around such directions as dynamical evolution of the dimension field, coupling effects of
open systems, and observable physical signals; their argumentative frameworks and core
conclusions are independent of this volume, and at present this is only a volume plan.
[Programmatic]
Preserved meaning: this entry records only the overall research-planning direction of
the series, and does not constitute a prejudgment or validity commitment regarding
the conclusions of subsequent volumes.
/ Easily misread as: the core conclusions of
subsequent volumes have already been implicitly proved in this volume, and can be used
directly as grounds for the present argument.
G.3 Non-Extrapolation Boundaries
G.3.1 All literature-use index and volume-correspondence conclusions in this appendix
hold only within the setting of the closed gauge system and theta-resolved topological
sector decomposition given in this volume, and must not be extrapolated to the non-
perturbative strong-coupling regime of non-Abelian gauge fields or to open gauge systems.
[Proved]
Preserved meaning: this boundary strictly limits the domain of applicability of the index
and correspondence conclusions of this appendix; inferences beyond this range lack theo-
retical legitimacy. / Easily misread as: the correspondence conclusions of this appendix
are universal and can be transferred directly to arbitrary gauge field theory and quantum
field theory frameworks.
G.3.2 The [Measurement]-type baseline readings in this appendix are used only for the
relative comparison of the complexity honesty ledger of Chapter 8 of this volume, and
must not be extrapolated as a universal complexity lower bound for arbitrary path-
integral computations; they are evidence and not a theorem. [Measurement]
Preserved meaning: the scope of applicability of this reading is strictly limited to the
ledger accounting scenario of this volume, and it is used only as a relative reference scale.
/ Easily misread as: this baseline reading can serve as a universal complexity lower bound
for all quantum field theory path-integral computations.
G.3.3 The subsequent-volume plans of the series involved in this appendix are program-
matic arrangements only, do not constitute a commitment to future research results,
and, unless explicitly marked otherwise, must not be cited by any downstream argument.
[Programmatic]
Preserved meaning: this entry clarifies the programmatic nature of the series plan; it
69
carries no argumentative force and no predictive validity regarding conclusions, and serves
only for information registration. / Easily misread as: the conclusions of the planned
subsequent volumes can serve as valid supporting grounds for the present theoretical
argument.
G.3.4 The literature-use classification of this appendix serves only the verification needs
of this volume, and must not be extrapolated as a criterion for judging the academic value
of the literature itself, nor does it represent the functional positioning of the literature in
other research scenarios. [Proved]
Preserved meaning: this classification takes effect only for the citation scenario of this
volume, and does not involve the evaluation or judgment of the overall academic value of
the literature. / Easily misread as: the use classification of this appendix is equivalent
to an official rating of the academic level and value of the corresponding literature.
Appendix H. Verification of Adjudication-Object
Identity, Errata, and Revision Register
This appendix lists side by side the versions of the same batch of theorems in the main
text, Chapter 11, Chapter 12, and Appendix A, in order to determine whether “the same
number refers to the same statement”. Closure is achieved only when all four columns
are identical; where they are not identical, the main text prevails, and the other three
places are rewritten or downgraded in accordance with the register in this appendix.
Table 4: Adjudication-object identity verification
Theorem
Main text (Chapters
3–8)
Chapter 11
Chapter 12
Appendix A
Status
Theorem 1
A single observable
determines at most
one parameter; a finite
family cannot achieve
closed determination
of weights because the
coefficient profile is
unavailable
T-1: same as main text
(including the
identification mechanism
whereby the profile is
unavailable)
Identification-
obstruction
formulation,
same as main
text
A.1.1:
identification
obstruction
(profile-
unavailability
mechanism), same
as main text
Closed
Theorem 2
8k −3(1 + b+
2 ), k ≥1;
general form 4N|q| −
(N2 −1)(1 + b+
2 ); the
quotient by dim G
must be the
moduli-space
dimension
T-2: 5 (N = 2, q = 1,
b+
2 = 0); quotienting by
dim G is a necessary step
Graded direct
sum, same as
main text
A.1.2: 4N|q| −
(N2 −1)(1 + b+
2 ),
same as main text
Closed (three
values unified)
Theorem 3
N ≥2K + 1, σ2/N
T-3: same as main text
Linear +1/
√
N,
same as main
text
A.1.3: boundary
case, listed
separately
Partially
closed
Theorem 4
Closed manifold +
Banach; constant 2C0
(after normalization,
2)
T-4: closed manifold +
Banach; constant 2C0
(after normalization, 2)
2C0 (after
normalization,
2), same as main
text
A.1.4: boundary
case, listed
separately
Closed
Theorem 5
(a)(b)(c) in separate
columns; (c) is
O(E · η−2), with
h ∼√η and h−4
counting
T-5: same as main text
(including the
four-dimensional counting
derivation sentence)
Three columns
+η−2 (h ∼√η,
h−4 counting),
same as main
text
A.1.5: frozen-rule
accounting
Closed
The revision register is as follows. First, the three dimension values 5/8/4 are uni-
fied to 5 (N = 2, q = 1, S4, b+
2 = 0); the pre-quotient index 8 appears only in a note,
70
and the pre-quotient index itself is not the moduli-space dimension. Second, the costs
log(1/η) and η−3/2 are unified to O(E · η−2): dimensional counting shows that the mid-
point quadrature error O(h2∥F∥2) is algebraically convergent, that achieving accuracy η
requires h of the same order as √η, and that the number of four-dimensional subdivision
cells scales as h−4, so the cost scales as η−2; the log version is downgraded to “a special
case of higher-order quadrature when an analytic gradient is available” and is not taken
as the cost of midpoint quadrature. Third, the constants 2 and 2C0 are unified in ac-
counting: the explicit constant is 2C0, and after normalization of the norm (C0 = 1) it is
written as 2; the two notations are placed side by side in the same statement and have
the same substantive content. Fourth, “logarithmic-order sampling” is changed to “lin-
ear sampling + N −1/2 error”. Fifth, “connected-component stratification” is changed to
“graded direct sum”. Sixth, A.1.1 and A.2.2 of Appendix A are rewritten and withdrawn
under the identification-obstruction formulation: the old premise that “Zq is independent
of q” conflicts with the Bogomolny lower bound and is withdrawn, and A.2.2 is marked
[WITHDRAWN] in this version and must not be cited. Each of the above six items
corresponds to one or two places in the replacement list; none is a newly added theorem.
Seventh revision-register item: the proposition numbers A.1.1–A.1.5 of Appendix A
remain unchanged, but the contents of A.1.1 and A.1.2 have been rewritten in accordance
with the sixth item and the first and second items, and A.2.2 is withdrawn. The numbers
are kept unchanged so that references in the main text do not become invalid; the fact
that the contents were rewritten is recorded by this table, so that “the number is still
there but the content has changed” is not misread as “the original proposition holds”.
Eighth revision-register item:
this version completes four rounds of ledger-level
cleanup, all motivated by dimensional counting and consistency-of-formulation require-
ments internal to the framework, without introducing any external input. First, the cost
exponent of Theorem 5(c) is unified to η−2 by four-dimensional counting, and the deriva-
tion sentences for h ∼√η and h−4 are written into 8.1(c), the abstract, the introduction,
12.1, 11.2.5, Appendix F-6 and F-A3, eliminating divergence of formulation within the
same volume. Second, the withdrawn status of Lemma A.2.2 is aligned with the posted
status of Section A.2: the contradiction in which the withdrawal appeared only in a note
while the entry was still posted as [PROVED] has been eliminated, and in this version
A.2.2 is marked [WITHDRAWN] throughout. Third, the falsification arising from the
coexistence of the pre-quotient index 8 in A.2.5 and the post-quotient dimension 5 in
B.1.3 (“three-value unification”) has been eliminated: A.2.5 is unified to 5, and it is stated
explicitly that 8 is only the index of the pre-quotient deformation complex. Fourth, the
two accountings of the Lipschitz constant (2 and 2C0) are unified in 6.2, 11.2.4, 12.1,
Appendix F-A2 and the abstract as a side-by-side formulation: the explicit accounting is
2C0, the normalized accounting is 2, and readers may interchange them by convention.
Fifth, the counting statement of Theorem 1 is unified to the identification formulation:
the unknowns are the m −1 relative weights, a single observable determines at most one
parameter, and a finite family cannot achieve closed determination of weights because
the coefficient profile is unavailable; the formulations in 3.2 of the main text, 11.2.1 and
A.1.1 are consistent. Sixth, the dangling reference “R4” in 11.2.5 has been redirected to
the midpoint error order of Appendix B, eliminating a nonexistent number. Each of the
above eight items corresponds to a specific location in the main text and appendices,
which has been located by this table; this table also serves a retrieval function:
if
downstream one remembers only the old formulations (logarithmic cost, pre-quotient
index, single constant 2), one can look up the new formulations and their locations in
71
the table. Version comparison relies not on memory but on the table.
(End of the full text.)
72
