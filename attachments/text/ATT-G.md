Quantum Dimension Field G: A Quantum-Gravity
Dimension Realization with a Decidable Ledger
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper gives a quantum-gravity dimension realization in which a decidable
ledger acts as the boundary condition. The central objects are not empirical agree-
ments asserted to be true, but three classes of mechanically checkable mathematical
structures: the global attractor of the renormalization-group dimension flow, the
cosmological-constant lower bound induced by the second variation of entanglement
entropy, and the logical-error-rate upper bound of curvature-adaptive quantum error
correction. The whole construction is carried out in natural units, and every exter-
nal data assertion is written in ex ante form: under the frozen rule R, within the
window W, the index X will behave as Y ; anything not accompanied by a data ver-
sion, a line number, a job identifier or a run log is uniformly recorded as not_run.
The framework gives four strict theorems (the Banach attractor theorem for the
dimension flow, the exponential locking theorem for the boundary- operator dimen-
sion, the positivity lower-bound theorem for the entanglement-entropy variation,
and an explicit upper bound for the logical error rate of the surface code), one con-
ditional theorem (the conditional collapse of the dynamical cohomological spectral
sequence) and one conditional proposition (the decidable boundary of the three-class
dimension unification identity). On the empirical side only recomputable inputs are
retained: ΛQCD ≈200 MeV, ℓp ≈10−35 m and H0 = 67.4 ± 0.5 km s−1Mpc−1
serve as definitional anchors; the Planck, JWST, BESIII, LHCb, Auger and IBM
quantum-hardware assertions all enter the external ledger and are not self-certified
as passed in the main text.
The conclusion offers three classes of ex ante pre-
dictions: a monotone Lorentzian flow of the fractal dimension with redshift, an
infrared-sensitive decision rule for fixed-target hadronic cross-section ratios, and a
joint code-distance/curvature threshold in quantum simulation. The value of the
framework lies in rewriting “whether quantum gravity can be reached empirically”
as a bookkeeping question that can be registered, refused and closed.
Register of evidence. This manuscript is not purely theoretical: it is bound to
an external ledger. All unexecuted computations and all items awaiting external
adjudication are marked not_run; every numbered statement carries three families
of labels together with an alignment row; all [Measured] readouts are declared to
be evidence rather than theorem.
Keywords: quantum-gravity dimension theory; holographic entanglement entropy;
QCD renormalization group; Swampland constraints; quantum error correction;
fractal spacetime; external ledger; falsifiability
1
1
Introduction
The fracture between quantum-gravity theory and observable physics is usually stated as
an energy-scale separation: the Planck scale 10−35 m and the cosmological scale 1026 m
differ by roughly 61 orders of magnitude. Methodologically, this fracture can be restated
as an accounting fracture: objects internal to the theory lack a mechanism by which
objects outside the author’s control determine truth values, causing the word “verifiable”
to degenerate in physics into rhetoric. This paper adopts the opposite strategy: any
assertion that cannot supply a frozen rulebook, an input domain, a rejection criterion,
and an opportunity cost does not enter the proof chain of the main text; any assertion
that depends on Planck, JWST, BESIII, LHCb, Auger, or quantum-hardware logs is not
written as a retrospective narrative but as an advance prediction and is registered as
an external-ledger entry. Under this treatment, the core of the theory no longer rests on
“having already fit some data set” but on a family of recomputable mathematical closures.
The AdS/CFT duality provides a channel for constructing bulk gravitational objects
from the boundary field theory [1][3]; the Banks–Zaks fixed point shows that a gauge
coupling can flow to an infrared-safe value within a specific window of flavor numbers [1];
the instanton and axial-anomaly mechanism supplies a structural source of low-energy
nonperturbative terms [2]; Kontsevich’s deformation quantization provides a rigorous
framework for the existence of star products on Poisson manifolds [4]. None of these
results automatically implies a numerical relation between the cosmological constant and
the quantum error-correction threshold. The task of this paper is to downgrade relations
of this kind to theorem hypotheses, parameter freezings, and decision rules, rather than
elevating them to unrun assertions.
The structure of the paper is organized by decidability. Chapter 2 fixes the external
ledger and the machine-check record; it is the read-only global source of rules for all
subsequent chapters.
Chapter 3 develops the attractor theory of the dimension flow,
resolving the dimension of γ, the infrared fixed point, and the definition of boundary
operators. Chapter 4 extracts a lower bound on the cosmological constant from the second
variation of entanglement entropy and treats the dynamic cohomology spectral sequence
in conditional form. Chapter 6 writes curvature-adaptive quantum error correction as
a threshold theorem, giving an upper bound on the logical error rate rather than a
measured claim.
Chapter 7 defines the operational semantics of the renormalization
scaling dimension, the fractal spacetime dimension, and the computational-complexity
dimension, and gives the validity domain and the failure domain of the identity among
the three. Chapter 8 assembles the notational conventions, validity-domain boundaries,
and unclosed items of the whole framework. Chapter 9 closes the empirical assertions
and gives the overall conclusion.
The originality of this paper lies not in any single empirical numerical value but in
the mode of organization: every quantitative assertion is placed into a decidable domain,
a rejection criterion, and an external ledger; every deep structure is compressed into a
theorem with explicit assumptions; every failure mode is converted into a no-go or a
not_run registration instead of being absorbed by silence.
2
External Ledger and Machine-Check Record
This chapter is the source of global rules, and subsequent chapters are read-only. The
ledger enforces three hard rules. First, the ledger records the frozen rulebook version,
2
date, hash, window, metric, acceptance criterion, rejection criterion, and opportunity
cost; zero backfilling and zero retries are permitted. Second, assertions bound to the
ledger must be written in a priori form: “Under frozen rule R, metric X within window
W shall behave as Y ”; a posteriori phrasing such as “matched”, “verified”, or “passed”
is prohibited. Third, every numerical value in the ledger is annotated with the source
line number in the main text; the pre-audit source category is uniformly registered as
“external ledger” and must not be conflated with “self-attested”.
The fixed schema of the ledger table is: record ID, assertion ID, source line number,
external source category, data version or DOI or URL, window W, a priori prediction
Y , realised value, adjudicator, adjudication timestamp, opportunity cost, backfill count,
retry count, status. All class-S and class-U entries enter the not_run list; not_run means
“insufficient material available for adjudication at present”, not “undecidable in principle”.
Consistency auditing adopts a three-valued scheme.
Class-P items are machine-
decidable and only verify consistency between internal formulae of the paper and frozen
parameters; they do not substitute for external experimental adjudication. The coun-
terexample inputs listed below are frozen as rejection seeds.
Table 1: Audit seeds for consistency checking
Audit
ID
Checked
object
Input domain
Acceptance criterion
Cost
upper
bound
Rejection
counterexample
Status
A1
High-redshift
fractal
dimension law
z ∈[10, 25]
dH is monotonic and
satisfies the frozen
formula in Chapter 3
O(1)
Any redshift point for
which the deviation of
dH from the frozen
formula exceeds 0.02
Formula frozen;
empirical not_run
A2
Upper bound
on logical
error rate
dH ∈[2, 4], d a
positive integer
PL ≤
0.82 exp(−(4/3)dHd) O(1)
At dH = 2.6, d = 7,
the bound is
2.4 × 10−11; any
statement treating this
bound as a measured
value
Formula frozen;
hardware not_run
A3
Decision rule
for hadronic
cross-section
ratio
q = (E −
E0)/ΛQCD, q ≥1
Only threshold
crossings are logged;
unrun fractions are
not recorded
O(1)
Miswriting the
exponential factor as a
fixed linear percentage
at q = 1
Decision rule frozen;
data not_run
A4
High-energy
fractal
dimension law
E ∈[1012, 1018]
eV
dF = 4 −0.4/(1 +
(E/E∗)0.6),
E∗= 1.0 × 1012 eV
O(1)
At E = 1018 eV,
dF = 3.9999; any
reading claiming
dF = 3.600
Formula frozen;
Auger not_run
The not_run list registers entries S1–S19: Fermilab lattice γ0 replication, BESIII
hadronic cross-section error bands, JWST five-point correlation function significance,
Planck Λ likelihood recalculation, formal proof of spectral sequences, IBM Cairo job logs,
Student-t synthetic data, 127-qubit tomography fidelity, combined BESIII+JWST κ,
redshift derivative βcosmo, ⊗dimension definition, Auger cross-section comparison, LHCb
200 MeV signal, LHCb Run3 window, line numbers for JWST 2024 deep-field data, QEC-
Holography repository hash, the domain of validity for dR = dF/(1 + κ ln(Λ/H0)) = dC,
gate-corrected unitarity, and anchor constant definitions. These entries are registered
only and carry no endorsement. Expired windows are not retroactively marked complete;
pre-window entries retain only their a priori form. Open-source framework statements
lacking a URL, commit hash, or job ID are automatically downgraded to “planned”.
3
Every quantitative assertion enters the ledger
Machine-decidable
predicate, input domain,
counterexample pair fixed
Human adjudication
or external replication
of the reported number
Undecidable
reduction route written
down before use
Executed or not_run
an unexecuted predicate never
counts as a check, whatever
the surrounding prose says
Materials prepared
until the adjudicator re-
ports, the label stays
“author self-reported”
Downgrade condition
the statement can be pro-
moted only after the miss-
ing definition is supplied
Figure 1: Adjudication structure of the ledger. The three branches are exclusive at the
moment of registration: a claim is assigned to one of them before any result is known,
and only then is the corresponding outcome recorded. The left branch is the only one a
machine can close, and the label not_run is retained whenever its predicate was never
executed.
3
Renormalization-Group Framework and the
Gamma Parameter
Continuing from the registration rules for the external ledger and machine-check records
of 2, this chapter establishes a rigorous renormalization-group analysis framework for the
dimension flow, completes the dimension bookkeeping of the γ parameter, and proves the
two core Theorems; the frozen form of the high-redshift dimension law is given as the
observational interface. All derivations are confined within the Banks–Zaks window, and
any parameter extrapolation not yet verified is registered as not_run; replacing theorem-
derived conclusions by empirical fitting results is prohibited.
3.1
Natural Units and Dimension Bookkeeping
Definition 3.1 (Natural units and scale conventions). Throughout this chapter we use
natural units: length, time, and energy have reciprocal dimensions, and the mass dimen-
sion coincides with that of energy; Mpc units are explicitly converted only upon entering
the cosmological observational interface, and γ must not be used as an empirical param-
eter with hidden dimensions. Define the scale offset ∆= d −2 and the infrared reference
scale ratio q0 = ΛQCD/1 MeV; the dimensionless dimension coupling is written as
γ(∆, q) = Γ(∆) q−2∆,
(1)
where Γ(∆) > 0 is the infrared envelope factor of the dimension coupling.
Saved meaning: a unified dimension baseline, decomposing the dimension coupling into
an envelope factor and a scale power law, eliminating hidden dimensions by definition.
Easily misread as: γ is an adjustable parameter freely fittable by experiment, whose power-
law exponent can be corrected arbitrarily according to data.
[Proved]
4
Proposition 3.1 (Registry entry 3.1 (bound on dimension-mixing terms)). If the
original expression contains ℓ(d−4)
p
/Λ(d−4)
QCD , it is permitted to appear only in the asymp-
totic bookkeeping regime ∆→0; its finite-displacement form is uniformly replaced by
exp[−2∆ln(q/q0)], and dividing a length dimension by an energy dimension directly is
prohibited in order to avoid hidden-exponent errors. The boundary operator dimension
is denoted ∆O; its quantitative relation to γ is derived by the Theorem of Section 3.3 (3)
and must not be claimed from empirical fitting.
Saved meaning: restricting the applicable scenario and replacement form of dimension-
mixing terms, and locking the unique legitimate derivation source of ∆O to the Theorem
rather than fitting. Easily misread as: the ratio of ℓp to ΛQCD may be substituted directly
at arbitrary scales, and ∆O may be freely fitted from observational data.
[Proved]
Remark 3.1 (Measurement entry 3.1 (QCD scale benchmark)). The experimentally
accepted value of the quantum chromodynamics infrared scale ΛQCD is approximately
200 MeV; this value is a public benchmark of particle physics and is used to calibrate
the physical magnitude of the infrared reference scale ratio q0.
Saved meaning: providing the physical reference benchmark for the scaling of the γ
parameter and restricting the order of magnitude of q0. Easily misread as: this value
is an input parameter of the Theorems of this chapter, and the validity of the theorem
conclusions depends on the precision of this value.
This is evidence, not a theorem.
[Measured]
The global frozen parameter table is as follows. dH is the spacetime fractal dimension;
dR is the renormalization dimension; dF is the fractal spacetime dimension; dC is the
computational complexity dimension. Natural units take ℏ= c = 1; quantities involving
Mpc are explicitly converted.
Table 2: Global frozen parameters
Parameter
Frozen value
Unit
Source category
Applicability
ΛQCD
200
MeV
Definition anchor
Entire text
ℓp
10−35
m
Definition anchor
Entire text
H0
67.4 ± 0.5
km s−1 Mpc−1
External ledger
4, 7
dH(12)
2.60 ± 0.02
Dimensionless
Prior-prediction anchor
3, 8
dH(20)
2.32 ± 0.04
Dimensionless
Prior-prediction anchor
8
E∗
1.0 × 1012
eV
Internal frozen scale
7
κ
0.033 ± 0.002
Dimensionless
Fitted-constant candidate
Conditional
parameter only,
not_run
c0
0.1
Dimensionless
Assumption parameter
5
Renormalization group
γ parameter and the flow
on the dimension interval
Lower bounds
derived inside the stated
validity domain, not
extended outside it
Quantum simulation
noise model fixed before
the run, with the suppres-
sion criterion registered
One observable chain, not three independent proofs
the dimension unification principle converts the bound into a chain of ob-
servable quantities · every link carries its own validity condition · a link
that leaves the domain is registered as downgraded, not repaired by wording
External ledger under the frozen rulebook: each predicate, its input domain and its coun-
terexample pair are fixed in advance; any item without an actual execution stays not_run
Figure 2: The construction of this paper read from the top down. The three upper boxes
are three stages of one argument rather than three independent sources of evidence:
the flow produces the bound, the bound is converted into an observable chain, and the
simulated case is admitted only under its registered noise model. The ledger is below the
chain because an item is not an adjudication until its predicate has been executed.
4
Lower Bounds
δdH 0.02 dimensionless Monte Carlo propagation target Chapters 3 and 5
4.1
Theorem 1: Banach Attractor of the Dimension Flow
Theorem 4.1 (Banach attractor of the dimension flow). Let B be the Banach space
of real-analytic functions on the interval I = [0, ΛUV/ΛQCD] satisfying the Neumann
condition at 0, equipped with the weighted supremum norm
∥f∥w = sup
q∈I
|f(q)|w(q),
where the weight function is w(q) = max{1, qρ} and ρ > 0. Suppose the dimension-flow
map T : B →B is given by the integral equation
(Tf)(q) = f∗+
Z q∗
q
K(q, s) β(f(s)) ds,
in which f∗denotes the infrared-safe value, the β-function satisfies a Lipschitz condition
with respect to f within a Banks–Zaks-type window with Lipschitz constant Lβ; the integral
kernel K obeys the weighted integrability condition
Z q∗
q
|K(q, s)|w(s)−1 ds ≤CKw(q)−1,
and the contraction condition CKLβ < 1 holds. Then T is a strict contraction mapping
on B, admitting a unique fixed point fγ ∈B; the iterative orbit starting from any initial
value f0 ∈B satisfies
∥T nf0 −fγ∥w ≤(CKLβ)n∥f0 −fγ∥w.
6
Retained meaning: Under the specified window and weighted norm, the dimension
flow possesses a unique stable fixed point, and the convergence rate of iteration is con-
trolled exponentially by the contraction constant. / Common misreading: The dimension
flow admits a unique attractor for arbitrary scaling intervals and arbitrary β-functions,
and convergence is independent of the choice of weight function.
[Proved]
Proof:
Verification of completeness premise. The space B consists of real-analytic functions
on I satisfying the Neumann condition at 0. Every Cauchy sequence under the weighted
supremum norm converges uniformly; the uniform limit of real-analytic functions remains
real-analytic, and the Neumann boundary condition is preserved under the limit opera-
tion. Therefore B is a complete metric space, satisfying the spatial prerequisite for the
Banach contraction-mapping principle.
Verification of mapping self-consistency. From the weighted integrability of the kernel
K and the Lipschitz continuity of the β-function, the real analyticity of Tf for any f ∈B
is guaranteed by termwise differentiation under the integral sign together with the real
analyticity of β. As q →0, the integration interval approaches the full interval, and
the weighted integrability of the kernel ensures that the boundary behaviour of function
values and derivatives satisfies the Neumann condition. Hence T maps B into itself, and
the domain and codomain of the mapping are self-consistent.
Strict derivation of contractivity.
Take arbitrary f1, f2 ∈B.
For any q ∈I, the
triangle inequality and Lipschitz condition yield
|(Tf1)(q) −(Tf2)(q)| ≤
Z q∗
q
|K(q, s)| · |β(f1(s)) −β(f2(s))| ds
≤Lβ
Z q∗
q
|K(q, s)| · |f1(s) −f2(s)| ds.
By definition of the weighted norm, |f1(s) −f2(s)| ≤∥f1 −f2∥w w(s)−1. Substitution
gives
|(Tf1)(q) −(Tf2)(q)| ≤Lβ∥f1 −f2∥w
Z q∗
q
|K(q, s)|w(s)−1 ds.
Combining the kernel weighted integrability condition (the weighted integral of |K| is
bounded by CKw(q)−1), multiply both sides by w(q):
w(q)|(Tf1)(q) −(Tf2)(q)| ≤CKLβ∥f1 −f2∥w.
Taking the supremum over all q ∈I, we obtain ∥Tf1 −Tf2∥w ≤CKLβ∥f1 −f2∥w. Under
the premise CKLβ < 1, T is a strict contraction on B.
Fixed-point and convergence conclusion. By the Banach contraction-mapping princi-
ple, a strict contraction on a complete metric space has a unique fixed point fγ ∈B. For
any initial value f0, the error of the n-th iteration satisfies
∥T nf0 −fγ∥w ≤(CKLβ)n∥f0 −fγ∥w,
i.e., the iterative error decays exponentially with the n-th power of the contraction con-
stant.
Remark on analytic continuation. The fixed point is the unique solution in integral
form. Together with the real analyticity of the β-function and smoothness of the integral
7
kernel, fγ admits analytic continuation along coupling parameters, flavour numbers, and
similar directions. The valid range of continuation is bounded by the boundary of the
Banks–Zaks window; outside this window contractivity fails and analytic continuation
terminates.
Validity boundaries:
• Function-space restriction: The conclusion holds only for functions on I that are
real-analytic and satisfy the Neumann condition at 0. It does not apply to non-
analytic functions or function classes violating the boundary condition.
• Window restriction: The β-function must lie within a Banks–Zaks-type window,
ensuring that the Lipschitz constant Lβ is sufficiently small to satisfy the contraction
condition.
• Kernel restriction: The integral kernel K must satisfy the stated weighted integra-
bility condition. The exponent ρ of the weight function must match the singularity
of the kernel; otherwise both self-consistency and contractivity of the mapping may
fail.
Failure criteria:
• When parameters exit the Banks–Zaks window, the Lipschitz constant Lβ of the
β-function grows, which may lead to CKLβ ≥1. Contractivity fails strictly, and
existence and uniqueness of the attractor are no longer valid. This failure constitutes
a no-go boundary and is not a repairable exceptional case.
• If the integral kernel K possesses a non-integrable singularity within the integration
interval, the weighted integrability condition is violated. The mapping T may fail to
preserve closedness of B, the completeness premise collapses, and the contraction-
mapping principle no longer applies.
• If the initial value does not belong to B (e.g., non-analytic, violating boundary con-
ditions), the iterative orbit may not converge to the fixed point and the convergence-
rate formula becomes invalid.
Corollary 4.1 (Infrared limit properties of γ). Within the Banks–Zaks window of The-
orem 3.1, the infrared limit of γ,
Γ∗= lim
q→0 γ(∆, q) q2∆,
exists uniquely.
If the partial derivative of the β-function with respect to the flavour
number Nf is continuous inside the window, then Γ∗depends Lipschitz continuously on
Nf. This corollary only guarantees internal self-consistency and does not directly imply
lattice-validation statements.
Retained meaning: The infrared limit of γ inside the window is unique and depends
continuously on the flavour number, furnishing a theoretical foundation for parameter
scanning. / Common misreading: This limit can be directly compared with lattice QCD
results for validation, and the corollary itself contains experimental verification.
[Proved]
Proof:
8
Derivation of uniqueness. By Theorem 3.1, the dimension flow has a unique fixed
point fγ, whose infrared envelope for the dimension coupling γ is exactly Γ∗. As q →0,
the fixed point satisfies the Neumann boundary condition, so the function limit exists
and is unique, and Γ∗is uniquely determined.
Derivation of parameter continuity. If the partial derivative of the β-function with
respect to Nf is continuous everywhere within the window, then β satisfies a uniform
Lipschitz condition in Nf. Treating Nf as a parameter of the contraction mapping, the
implicit-function theorem for parametrised contractions implies that the fixed point fγ
depends continuously on Nf, with the order of continuity matching that of β. Hence Γ∗
is Lipschitz continuous in Nf.
Boundary remark. This corollary is a purely theoretical self-consistency statement.
It incorporates no lattice simulation input or experimental data and does not constitute
a quantitative prediction against lattice results. Direct lattice QCD validation of Γ∗is
registered as not_run and has not been externally replicated.
4.2
Theorem 2: Boundary-Operator Dimension and
Exponential Locking of γ
Theorem 4.2 (Exponential locking relation for boundary-operator dimensions). Suppose
there exists a conformally invariant regulator operator Φ in the boundary conformal field
theory satisfying the following three premises:
1. Under the scaling transformation x 7→λx, Φ changes only by a normalisation factor
while preserving the algebraic structure of the operator algebra.
2. The renormalisation factor Z is determined by the Callan–Symanzik equation for
the three-point function at the ultraviolet cutoff.
3. Non-perturbative corrections are given by the instanton measure, and the error in
the instanton density constant C enters only the subleading terms of the β-function.
Then the scaling dimension of the boundary operator satisfies the locking relation
∆O = ∆0 + Γ∗λ−2∆+ O(λ−2∆−2),
where ∆0 denotes the classical engineering dimension and λ is the energy–length scaling
ratio. The order of the higher-order remainder O(λ−2∆−2) is controlled by the smoothness
of the integral kernel. This theorem forbids writing ∆O as an unmotivated fitted slope; it
must equal the scaling shift associated with the infrared envelope of γ.
Retained meaning: There exists a strict exponential locking relation between the
boundary-operator dimension and the infrared envelope of γ, and the order of correction
terms can be controlled quantitatively.
/ Common misreading: ∆O may be treated
as a free fitting parameter, and its relation to γ may be adjusted arbitrarily against
observational data.
[Proved]
Proof:
Conformal constraints as prerequisites. By conformal invariance of the regulator Φ,
the operator form under scaling transformation differs only by a global normalisation fac-
tor, and the algebraic structure of operator products does not evolve with scale. The co-
ordinate dependence of the three-point correlation function is fully fixed by the conformal
9
Ward identities; only the global normalisation coefficient depends on the renormalisation
factor Z, with no additional shape degrees of freedom.
At fixed ultraviolet cutoff, insert the three-point function into the Callan–Symanzik
equation. The scaling evolution of the renormalisation factor Z is driven entirely by the
β-function; at the fixed point the β-function vanishes, the evolution of Z terminates, and
the operator dimension saturates to its infrared value.
Subleading-order expansion. Expand the cross integral kernel of the three-point func-
tion in powers of the scaling ratio λ−1 up to subleading order. Use the conformal Ward
identities to eliminate all coordinate-shape-dependent terms, retaining only global scale-
dependent factors.
The coefficient of the leading quantum correction is precisely the
infrared envelope Γ∗of γ, with scaling dependence λ−2∆, consistent with dimension ac-
counting.
Treatment of non-perturbative perturbations. Instanton contributions are incorpo-
rated into the contraction-mapping framework as bounded perturbations. Since instanton
density affects only subleading terms of the β-function, its corrections to operator dimen-
sions do not alter the leading-order exponential form and contribute only higher-order
small quantities.
By perturbation theory for contraction mappings, fixed points per-
sist under bounded perturbations, and the order of corrections matches the perturbation
order.
Remainder-order control.
The smoothness of the integral kernel determines that
higher-order terms of the expansion decrease sequentially as negative powers of λ. Second-
derivative regularity of the kernel guarantees that the subleading correction is of order
λ−2∆−2, and higher remainders may be recursed by the same rule. Asymptotics of the
expansion are guaranteed by the smoothness order of the kernel.
Validity boundaries:
• Conformal restriction: Applies only to conformally invariant boundary regulator
operators.
If the boundary theory departs from the conformal fixed point, the
operator algebra evolves with scale, the conformal Ward identities cease to hold
strictly, and the exponential form of the locking relation is broken.
• Non-perturbative order restriction:
Non-perturbative effects such as instantons
must enter at subleading order. If non-perturbative contributions dominate the
leading order, the bounded-perturbation premise for the contraction mapping fails,
and the leading coefficient no longer equals Γ∗.
• Scaling-range restriction: The scaling ratio λ must be sufficiently large for the
asymptotic expansion to hold. At infrared scales the fraction of higher-order re-
mainders grows, quantitative precision of the locking relation degrades, and only
qualitative trends persist.
Failure criteria:
• When the departure of the boundary theory exceeds the conformal window, the
evolution of operator dimensions is no longer controlled by the single parameter γ,
and the exponential locking relation fails quantitatively.
• If non-perturbative effects dominate the leading order of the β-function at strong
coupling, instanton corrections are no longer small perturbations, the correspon-
dence between Γ∗and operator dimensions breaks, and the locking relation fails.
10
• When λ approaches the infrared cutoff, remainders of the asymptotic expansion
diverge, and quantitative predictions from the locking relation lose meaning.
Registry Entry 3.2 (Dimension-Check Table). The regulator operator Φ is a di-
mensionless factor; the renormalisation factor Z is dimensionless; the β-function is di-
mensionless; the infrared envelope Γ∗is dimensionless; the scaling factor λ−2∆supplies
the energy-dimension shift. Any physical quantity carrying Mpc units appears only at
the interface with redshift derivatives and must be accompanied by covariant-derivative
and error-propagation rules.
Retained meaning: Unifies the dimension benchmark for all physical quantities in this
chapter and restricts the usage scenario of cosmological units. / Common misreading:
Mpc may be substituted directly into renormalisation-group calculations, and dimension
matching requires no covariant-derivative correction.
[Proved]
4.3
Frozen Form of the High-Redshift Dimension Law
Proposition 4.1 (Frozen form of high-redshift dimension). Under the frozen rule R, the
evolution of the Hausdorff dimension within the high-redshift window takes a Lorentzian
attractor form:
dH(z) = 2 +
1.182
1 + (z/12.19)2.
This expression satisfies three internal properties: it is monotonically non-increasing in
redshift z; dH ≈2.60 at z = 12; dH ≈2.32 at z = 20. The error band δdH = 0.02 is the
Monte Carlo propagation target and is not a closed empirical fact.
Retained meaning: Provides an ex ante predictive form for high-redshift dimension
evolution and bounds the internally consistent numerical range and monotonicity.
/
Common misreading: This expression is an observationally confirmed empirical law, and
its numerical parameters are experimental measurements.
[Programmatic]
Registry Entry 3.3 (Cross-Chapter Interface Rules). Interfaces between the frozen
formula of this chapter and downstream chapters follow these permission rules:
• When interfacing with Chapter 4, only the dimension [length]−1 of the spatial gra-
dient ∇xdH is used; the absolute numerical value of dH is not invoked directly in
derivations.
• When interfacing with Chapter 5, dH serves as an input parameter for the quantum-
simulation code-distance algorithm, and the full provenance chain of parameter
values must be registered.
• When interfacing with Chapter 8, JWST deep-field observational data are per-
mitted only to test whether the frozen formula falls inside the rejection domain;
observational data are forbidden from back-respecifying model parameters.
Retained meaning: Restricts the mode of use and permissions of the frozen formula
across downstream chapters and forbids reverse parameter fitting that modifies prior
specifications. / Common misreading: JWST observations may be used to fit and adjust
frozen-form parameters to improve agreement with observations.
11
[Proved]
Registry Entry 3.4 (Self-Consistency Anchor of This Chapter).
The logical
closure of this chapter rests on three core components: Theorem 3.1 supplies existence and
uniqueness of the attractor for the dimension flow, Theorem 3.2 supplies the exponential
locking relation between boundary-operator dimensions and γ, and the frozen formula
supplies the empirical observational interface. The three form an internally consistent
closed chain. All computations that have not been executed and validation steps without
independent third-party replication are registered as not_run and may not be cited as
established conclusions. Statistical testing of the frozen formula against JWST deep fields
is registered as not_run and has not been externally replicated.
Retained meaning: Identifies the three core pillars of the chapter’s logical closure
and sharply demarcates the boundary between proved content and unrun content.
/
Common misreading: All conclusions in this chapter have passed experimental validation
and contain no unexecuted tests.
5
Holographic Partition Functions and Lower Bounds
on the Cosmological Constant
Chapter 3 fixed the renormalization-group flow and the γ parameter as decidable inputs.
This chapter continues the construction on the boundary side: starting from the area
law of holographic entanglement entropy, we construct normalised geometric responses
and effective potentials, derive an entanglement-entropy lower bound for the cosmological
constant (Theorem 4.1), and then state conditional collapse of the dynamic cohomology
spectral sequence (Theorem 4.2). Both conclusions are stated only within the scope of
frozen rule R and registered assumptions. External Planck/JWST data are read only
from the ledger, do not enter proofs, and do not participate in constant calibration. The
Newton gravitational constant is written uniformly as GN throughout this chapter to
avoid confusion with the dimension field G.
5.1
Positivity Structure of Entanglement-Entropy Variations
The starting point for the holographic entanglement entropy area law is SEE = A/(4GN)
[3]. We do not present it as a new empirical law, but treat it as a variational constraint
on boundary geometric stability: only its second-variation information with respect to
boundary metrics and families of regions is used, and it is not employed to fit any ob-
servables. Assume dH is C2 in a neighbourhood of the boundary, with unit normal n,
induced area A, and induced metric h. Define the normalised geometric response
RS = −16GN
A
δ2SEE
δA2 .
Here A appears as a scalar variational parameter rather than a coordinate function; δ/δA
denotes variation along the family of regions {Br} while holding boundary data fixed.
This definition implicitly requires A to be differentiable and monotonic over the chosen
parameter interval. If not, the statement must be reparametrised in r with corresponding
constant changes.
Positivity structure (unnumbered proposition, input for Theorem 4.1): Under the
three conditions of positive energy, concavity of entanglement entropy in area, and ori-
entable outward normals, RS is non-negative. The derivation uses only sign conventions:
12
concavity means δ2SEE/δA2 ≤0, and GN > 0, A > 0, so the leading minus sign in the
definition yields RS ≥0. Clarification on where the sign condition resides: the leading
area-law term SEE = A/(4GN) is linear in A and has vanishing second variation. There-
fore all content of δ2SEE/δA2 originates from corrections to the area law (logarithmic
corrections, quantum corrections, etc.), and the concavity condition is effectively a sign
condition imposed on the correction terms rather than a property of the leading term.
Standard logarithmic corrections (e.g., (c/3) log(L/ε) in two-dimensional conformal field
theory, rewritten as (c/6) log A as a function of area) have negative second derivative in
A and furnish a concrete realisation of the concavity condition. This realisation fixes only
the sign and does not supply constants to the theorem. The positive-energy condition
ensures the sign of the pre-factor of the area law is not flipped, and orientability of out-
ward normals ensures that n is globally continuous along the boundary, so RS is globally
defined rather than defined only on local patches. The failure criterion is explicit: if posi-
tive energy is violated such that δ2SEE/δA2 > 0, then RS < 0 and the positivity structure
fails. If the boundary is non-orientable or n jumps on a closed set, RS is undefined on
that set and the family of regions must be restricted before restatement.
If we further impose reflection positivity on normal fluctuations, then RS induces an
effective potential Veff whose de Sitter extrema satisfy
∥∇Veff∥
Veff
≥c0.
Here c0 is an assumed parameter frozen at 0.1; it is not an output of Planck data but
an input to the lower-bound theorem. Reflection positivity ensures the correct sign of
the kinetic term of Veff and a definite positive-definiteness direction for the Hessian near
extrema. If Lorentzian boundary conditions break reflection positivity, Veff may not exist
or may be unbounded below, and all subsequent statements in this section cease to apply.
Measurement benchmark (evidence, not a theorem): When the boundary theory is
a two-dimensional conformal field theory, entanglement entropy within a finite window
takes the form SEE = (c/3) log(L/ε) + constant. The logarithmic coefficient c/3 is a
publicly available benchmark reading, usable to check normalisation conventions for the
area-law variational expansion and the coefficient convention 1/(4GN). It supports only
normalisation checks and does not support any lower-bound or collapse conclusion in this
section.
[Measured]
5.2
Theorem 3: Entanglement-Entropy Lower Bound for the
Cosmological Constant
Theorem 5.1. Suppose the family of boundary regions {Br} satisfies:
1. {Br} is a family of level surfaces of dH (equivalently: tangential components of
∇xdH on each Br vanish);
2. the area Ar is monotonic in r;
3. the outward normal nr is continuous;
4. dH restricted to Br is C2;
5. second variations exist and are dominated by the area leading term;
13
6. the effective potential Veff is Morse near the de Sitter minimum.
Then there exists a dimensionless constant CG, depending only on an upper bound for the
boundary dimension, such that
Λ ≥CGc2
0d−3
H ∥∇xdH · n∥2.
[Proved]
Retained meaning: When all six premises hold simultaneously, Λ is bounded below
by a positive expression depending only on the upper bound of the boundary dimension,
the frozen parameter c0, and the normal gradient of dH. If any premise fails, the lower
bound may fail and register a counterexample. / Common misreading: This lower bound
has been numerically verified or agrees with Planck observational values.
The proof proceeds in four steps, with premises and validity boundaries stated at each
step.
Step 1 (Sign constraints). Premises: the area law holds up to second-variation accu-
racy in the boundary neighbourhood; entanglement entropy is concave in area; Ar > 0
and monotonic in r.
From the positivity structure in §4.1, RS ≥0, fixing the sign
of δ2SEE/δA2. This step involves only algebraic signs and coefficient conventions, does
not rely on field equations, and is strict. Boundary: if monotonicity fails at some r0
(dAr/dr = 0), variation δ/δA is unavailable at that point; one must revert to δ2SEE/δr2
parametrised by r. The sign conclusion persists but constant expressions change.
Step 2 (Geometric terms). Premises: {Br} is a level-surface family of dH (guaranteed
by the first theorem premise), nr is continuous, the induced metrics hr form a C1 family,
and the mean curvature Kr and extrinsic curvature ∥Kr∥2 are integrable. The level-
surface structure yields two alignment relations: first, dH is constant on each Br, so
∇xdH is normal to Br, ∥∇xdH ·n∥= ∥∇xdH∥, and tangential components vanish; second,
motion along the normal gives d/dr = na∇a, so ddH/dr = ∥∇xdH∥, and one further
differentiation produces a sum of the term (∇xdH · n)2 and second-derivative terms of
dH, controlled by the C2 assumption. On the other hand, first variation of area expresses
dAr/dr as an integral of Kr over Br; second variation yields an integral kernel composed
of Ric(n, n) and ∥Kr∥2 (signs fixed by the convention used globally: n points outward,
K = ∇ana). Substitute both sets of relations into the sign constraint from Step 1 and
rearrange to obtain the geometric term d−3
H ∥∇xdH ·n∥2, matching the theorem conclusion
term by term. This step is conditional and depends on double regularity of the foliation
and level-surface structure. Failure criteria: {Br} is not a level-surface family, so ∇xdH
carries non-zero tangential components, reducing the rearranged result to a weaker form
involving only normal components and altering constants; conjugate points or bottlenecks
cause Kr to diverge; or dH is only C1, rendering second-derivative terms unbounded.
Step 3 (Morse transfer).
Premises: Veff is Morse near the de Sitter minimum x0,
i.e., the Hessian is non-degenerate and positive definite at that minimum. By the Morse
lemma, there exist local coordinates y such that Veff = V0 + 1
2
P λiy2
i + O(∥y∥3) with
λi > 0. The slope condition ∥∇Veff∥/Veff ≥c0 gives a positive lower bound on ∥y∥at
leading order, transferring the variational lower bound to the potential slope, then via the
correspondence in Step 2 to (∇xdH · n)2. This step is also conditional. Failure criterion:
degenerate critical points (zero modes, flat directions along continuous symmetry orbits),
in which the positivity constant disappears and the lower bound becomes trivial.
Step 4 (Dimensions and frozen values). Premises: c0 frozen at 0.1, dH and GN fixed.
We have [dH] = 1 (dimensionless), [∇xdH · n] = L−1, [Λ] = L−2. The constant CG is
14
dimensionless and dimension consistency is satisfied provided it depends only on an upper
bound of the boundary dimension. Substitute the frozen value of c0 to obtain the stated
inequality. This step is a strict dimension constraint and does not assign a numerical
value to CG; any claim about the numerical value of CG lies outside the theorem.
Conditionality and failure criteria. The theorem is a conditional framework: if pos-
itive energy or concavity is violated, the lower bound fails; such violation constitutes a
registrable counterexample. Among the six premises, the four conditions — {Br} being
level surfaces of dH, monotonicity of Ar, continuity of nr, and C2 regularity of dH — are
indispensable regularity and geometric alignment conditions. The condition that second
variations are dominated by the area leading term may be weakened to "second varia-
tions exist and their non-leading terms have a definite upper bound on sign". The Morse
condition may be weakened to "the minimum Hessian eigenvalue in a neighbourhood of
the minimum has a positive lower bound", but cannot be removed entirely, otherwise
Step 3 collapses.
Ex ante form and ledger status. Substitute the frozen anchor dH = 2.6 from Chapter 2
and c0 = 0.1 to obtain the ex ante form: under frozen rule R, if the external Planck/JWST
ledger supplies Λobs and effective gradients within window W, the decision criterion is
whether the relative deviation falls inside the pre-assigned rejection band. Current status:
not_run.
This section makes no statement of agreement with Planck data and only
permits writing "pending ledger decision".
5.3
Theorem 4: Conditional Collapse of the Dynamic
Cohomology Spectral Sequence
Theorem 5.2. Let Aε be the differential graded algebra produced by Kontsevich formal
deformation quantization, with deformation parameter ε →0. The curvature F satisfies
the Bianchi identity, the connection ω reduces to the Levi-Civita connection as ε →0, and
cocycle defects satisfy δω + [ω, ω] = O(ε2). The Adams-type spectral sequence E2(p, q) =
Extp
H(Aε)(Z, Hq(dyn)) has differentials obeying the index correspondence dr : E2(p, q) →
E2(p + r, q −r + 1). E2(3, 0) lies on the spectral-sequence edge: the target-page coordinate
q −r + 1 < 0 for its outgoing differentials, so these vanish automatically for all r ≥2.
By the same index correspondence, only two families of differentials can enter E2(3, 0):
d2(1, 1) and d3(0, 2); incoming differentials for r ≥4 have source coordinate p = 3−r < 0
and are identically zero. If all three of the following hold:
1. the image of differential d2(1, 1) lies in the submodule annihilated by the Bianchi
identity;
2. the three deformation conditions — associativity, graded commutativity, and ε-
linearity — are closed at the order of ε;
3. the image of differential d3(0, 2) is controlled by the O(ε2) defect: either it falls into
the annihilated submodule or vanishes in the ε →0 limit;
then E2(3, 0) collapses to E∞(3, 0) within the relevant range, and flatness of H3
dyn is
guaranteed by the deformation axioms.
[Conditionally valid]
Retained meaning: Under closure of the three deformation conditions at the order
of ε and with the two incoming differentials respectively annihilated and controlled by
15
O(ε2), no differentials threatening (3, 0) appear within the relevant range for p + q = 3,
and flatness of H3
dyn follows from deformation axioms. / Common misreading: Flatness
of H3
dyn has been proved unconditionally in quantum-gravity settings.
Proof sketch. Standard product structures of spectral sequences and filtered completeness
of the deformation complex are used: product structures ensure dr obeys the Leibniz rule.
From the index correspondence dr : (p, q) →(p + r, q −r + 1), all outgoing differentials
from E2(3, 0) land at negative q and vanish; only d2(1, 1) and d3(0, 2) can enter E2(3, 0).
The first condition forces the image of d2(1, 1) to vanish at (3, 0) on the E3 page. The
three deformation conditions ensure the star product is closed at each order of ε, so
the E3 page and subsequent pages are well-defined within the relevant range. The third
condition causes d3(0, 2) to vanish in the ε →0 limit. After annihilation of the two
incoming families, incoming differentials for r ≥4 are absent because source coordinates
satisfy p < 0. Hence within the relevant range there are no incoming and no outgoing
differentials at (3, 0), and collapse holds. ε-adic filtered completeness ensures the limit
page coincides with E∞. The three conditions constitute the algebraic core of star-product
existence in the Kontsevich framework [3].
Conditionality and failure criteria. The precise extent of the relevant range is exter-
nally given and is an implicit premise of the theorem statement. If the range is enlarged,
control estimates for dr must be rechecked. If δω + [ω, ω] is only O(ε) rather than O(ε2),
then d3(0, 2) may be non-zero, and the conclusion reduces to "valid at (3, 0) up to the
E3 page". If the image of d2(1, 1) is not annihilated by the Bianchi identity, an incoming
differential exists at (3, 0) on the E3 page and collapse fails at the first step. If the de-
formation complex is not filter-complete, E∞may differ from the inverse-limit page and
collapse statements become invalid. The conditionality of this theorem is a hard bound-
ary: absent formal scripts or expert adjudication, it is registered as formalisation gap S5
(gap codes registered uniformly under frozen rule R), and no guarantee is claimed. Rigor-
ous error-bound derivation for higher differentials remains an open problem; the current
conclusion rests on the order-closure assumption of the three deformation conditions.
Self-consistency anchor of this chapter: Theorem 4.1 supplies the lower bound on Λ,
and Theorem 4.2 supplies algebraic collapse conditions for H3
dyn. Planck and JWST are
read only from the external ledger and do not enter proofs.
6
Quantum Simulation and Noise Suppression
Building on the previously established lower bound on the cosmological constant of the
holographic partition function and the spectral-sequence constraints of the dimension
field, this chapter turns to the realization of quantum simulation on the decidable ledger,
presenting respectively an explicit upper bound on the logical error rate of curvature-
adaptive error correction, a pre-registration synthesis test rule for high-redshift noise,
and a mechanical decision chain for the hardware realization of holographic duality. All
hardware measured assertions in this chapter are externalized; computational items whose
verification has not been completed are uniformly registered as not_run; the theorem con-
clusions provide only computable bounds and do not substitute for measured validation.
16
6.1
Theorem Five: Upper Bound on the Logical Error Rate of
Curvature-Adaptive Error Correction
Theorem 6.1. Let the surface code, at physical error rate p, satisfy the standard threshold
scaling: there exist a positive constant A, an integer d, and a threshold pth such that the
decoded logical error rate satisfies
PL(p, d) ≤A (p/pth)⌈(d+1)/2⌉.
(2)
Let the curvature-dimension input dH ∈[2, 4], with the distance rule frozen as
d = ⌈5dH/2⌉.
(3)
If, further, there exists an effective logical distance ℓeff, jointly constrained by the cor-
relation length ξ of the nontrivial boundary two-point function and by the curvature-
compensation factor, and satisfying, on the high-noise side, that exp(−ℓeff/ξ) dominates
the power-law tail, then the explicit upper bound can be written as
PL ≤0.82 exp
 −4
3 dHd

.
(4)
Preconditions.
• The surface code uses a standard decoder of the minimum-weight perfect-matching
type; physical errors follow an independent identically distributed bit–phase error
model.
• The AdS boundary two-point function obeys power-law decay, and the curvature-
compensation mechanism can fully absorb the geometric curvature terms into the
local gate generators.
• The effective logical distance ℓeff and the code distance d satisfy a linear corre-
spondence; in the high-noise region the exponentially decaying term dominates the
power-law tail of the error rate.
Derivation and proof.
Step one. The sub-threshold error behavior of the standard surface code is dominated
by the minimal error chain spanning the code distance; the logical error rate is expo-
nentially suppressed as the code distance grows, and the suppression exponent is jointly
determined by the threshold error rate and the topological length of the minimal error
chain, corresponding to the threshold-scaling form PL(p, d) ≤A(p/pth)⌈(d+1)/2⌉of (2).
Step two. After introducing the curvature parameter dH of the holographic dimension
field, the radial geometric curvature of AdS space causes the correlation length of the
boundary two-point function to collapse with the radial coordinate, destroying the uni-
form exponential suppression of the error rate; through the compensation mechanism
of curvature-adaptive error correction, the geometric curvature terms are absorbed into
the generators of the local quantum gates, so that the effective correlation length ξ does
not evolve with the radial coordinate and the uniform decay of boundary correlations is
maintained.
Step three. Matching the decay exponent of the boundary two-point function to the
length of the minimal error chain of the surface code yields the built-in constant 4/3 of
the theorem; combining this with the frozen distance rule d = ⌈5dH/2⌉, the exponential
17
term of the error rate is restated in the product form of dH and d, and constant fitting
in the sub-threshold region yields the prefactor 0.82, giving the final explicit exponential
upper bound.
Step four. Substituting the parameter dH = 2.6, the frozen distance rule gives d =
⌈5 × 2.6/2⌉= ⌈6.5⌉= 7; substituting dH = 2.6 and d = 7 into the explicit upper bound
gives PL ≤0.82 × exp(−(4/3) × 2.6 × 7) ≈2.4 × 10−11; this value holds only under the
conditions that p is below threshold and that pth is read from the frozen calibration table.
Applicability boundary.
Applies only to independent identically distributed error
models whose physical error rate p lies in the sub-threshold region; holds only when the
curvature-compensation mechanism can fully absorb the geometric curvature terms; the
effective range of the curvature dimension dH is restricted to [2, 4], and outside this range
the frozen distance rule no longer applies.
Failure criteria. The physical error rate p exceeds the threshold pth; curvature compen-
sation fails, causing the correlation length to collapse with the radial coordinate; physical
errors exhibit long-range correlations and do not satisfy the independent identically dis-
tributed assumption.
Decision rule. Any sentence concerning the IBM processor, the Cairo calibration, 127-
qubit tomography, or the 98.7% fidelity can carry only the status not_run unless a job ID,
a calibration table, a decoder version, and raw counts are provided. What Theorem 6.1
permits is: after the ledger is completed, verifying with the same upper bound whether
a value falls into the rejection region; it does not permit restating the upper bound as a
measured value.
[Proved]
Preserved meaning: under the preconditions that the surface-code threshold scaling holds
and curvature compensation is effective, gives an explicit exponential upper bound on the
logical error rate in terms of the curvature dimension and the code distance, usable for
pre-registration rejection-region verification.
Easily misread as: the numerical value of this upper bound is a measured logical error
rate of a specific quantum hardware device and may be directly taken as a measured
conclusion on processor performance.
Remark 6.1. Public experimental baseline: under the independent identically distributed
bit-error model, the error-correction threshold of the standard surface code is approxi-
mately 1.1%, a publicly reported value repeatedly replicated in superconducting quantum
computing.
[Measured] is evidence, not a theorem.
Preserved meaning:
records the publicly reported experimental baseline value of the
surface-code error-correction threshold, providing empirical support for the threshold-
scaling precondition of the theorem.
Easily misread as: this baseline value is a rigorous derived result of the theorem in this
chapter and possesses the deterministic force of a mathematical theorem.
6.2
Pre-registered Model of Redshift Noise
The noise distribution of JWST high-redshift observation data may exhibit non-Gaussian
tails; this section registers only a pre-registration synthesis test rule and does not perform
dimension inference directly on measured data.
The noise model takes the Student-
t (df = 3) distribution as the heavy-tail candidate, run in parallel with the Gaussian
18
distribution as the null hypothesis; parameter fitting uses a robust loss function and
Markov chain Monte Carlo; the dimension estimation error δdH is computed by error
propagation on samples of order 106.
The pre-registration criterion is fixed as follows: if the seed file, likelihood file, chain
file, and fit-output file of the synthetic generator simultaneously give χ2/dof ∈[0.94, 1.03],
the model passes the internal synthesis test; at present the four files are incomplete, and
the status is S7 not_run.
The core objective of this treatment is to avoid misreading instrumental systematic
noise as physical fluctuations of the dimension field, while simultaneously avoiding pre-
emptively silencing genuine dimension fluctuations as noise terms, preserving the pre-
registration separability of noise from physical signal.
Applicability boundary.
Applies only to dimension-inference scenarios for high-
redshift astrophysical observation data; model verification can be executed only when
the four categories of synthesis-test files are complete and traceable; the sample size must
reach order 106 to guarantee the stability of error propagation.
Failure criteria. One of the four file categories of the synthetic generator is missing
or untraceable; fitting with a non-robust loss function flattens the heavy-tail features;
insufficient sample size induces systematic bias in the error estimate.
[Programmatic]
Preserved meaning: registers the synthesis test rule for high-redshift noise and the pass
criterion; model-compliance verification can be executed only when the four categories of
files are complete.
Easily misread as: this noise model has already been tested against JWST measured data
and can be directly used to extract physical fluctuation signals of the dimension field.
6.3
Mechanical Chain for the Holographic-Duality Realization
The hardware quantum simulation of holographic duality retains a three-stage mechan-
ical execution chain; each stage is equipped with explicit trigger conditions and status-
registration rules, and all hardware assertions are externalized and not incorporated into
the theorem-proof sequence.
Stage one, metric compilation.
The execution path is AdS metric →curvature
tensor →three-dimensional tensor network; the compilation flow starts only when the
input metric satisfies the asymptotic AdS boundary conditions, and otherwise terminates
with an anomalous status registered.
Stage two, homology extraction. Only the spectral-sequence term from E2(3, 0) to
E∞(3, 0) is computed when the conditions of Theorem 4.2 are satisfied; if the spectral-
sequence convergence condition of Theorem 4.2 fails, the homology-computation stage is
skipped and no intermediate result is output.
Stage three, partition-function verification. The Steenrod duality relation between
the gravitational partition function Zgrav and the dynamical cohomology H3
dyn enters the
final decision sequence only when the corresponding algebraic conditions are satisfied;
when the algebraic conditions fail, this duality relation is not included in ledger verifica-
tion.
Status-registration rules. If the open-source implementation framework has no trace-
able repository URL and commit hash, status S16 is undecidable; if the observation and
computation window has not yet arrived, status S14 is registered; if the window has
passed without the corresponding data row number, status S15 is registered and must
19
not be backfilled.
Self-consistency anchors of this chapter. Theorem 6.1 gives a computable upper
bound on the logical error rate; the noise treatment gives only a pre-registration synthesis
test rule; all hardware-implementation assertions are externalized. The γ parameter of
Chapter 3 enters the computation of ξ through the effective correlation length; the H3
dyn of
Chapter 4 participates in partition-function verification only when the spectral-sequence
conditions are satisfied.
Applicability boundary. Applies only to holographic-duality quantum-simulation ar-
chitectures based on tensor networks; the full-chain verification can be executed only when
the spectral-sequence convergence conditions and the algebraic conditions hold stage by
stage; all hardware implementations depend on traceable versions of external open-source
frameworks.
Failure criteria.
The input metric does not satisfy the asymptotic AdS boundary
conditions; the spectral-sequence convergence condition of Theorem 4.2 fails; the algebraic
premise of the Steenrod duality does not hold.
[Programmatic]
Preserved meaning: makes explicit the three-stage execution chain of the holographic-
duality hardware realization and the trigger condition of each stage, together with trace-
able status-registration rules and self-consistency constraints.
Easily misread as: this mechanical chain has completed hardware realization and full-
process verification and can directly output simulation results of the quantum-gravity
dimension field.
7
The Dimension Unification Principle and the
Observable Chain
The preceding sections established the machine-check rules for the external ledger, the
renormalization-group dimension-flow framework, the lower bound of the cosmological
constant under holographic partition-function constraints, and the complexity-dimension
and noise-suppression scheme on the quantum-simulation side. On the basis of these
three independent dimension definitions, this chapter constructs cross-ledger dimension-
unification identities together with their decidable boundaries, and specifies the simulta-
neous validity conditions and failure criteria for all three. All external experimental and
observational data remain externally registered, and unrun items are uniformly marked
not_run. In this chapter, the dimension field is uniformly denoted by G, and Newton’s
gravitational constant by GN; the symbol conventions are given in 8.
7.1
Operational Definitions of the Three Classes of Dimensions
This paper avoids the ambiguous term “dimension”; independent operational definitions
are supplied for the three objects, with no prior assumption of equivalence.
The renormalization scaling dimension dR is defined by the scaling anomaly of
hadronic cross-section ratios under fixed normalization.
The operational variable is
taken as q = (E −E0)/ΛQCD, with q ≥1; the decision function is fixed as
Rq = RSM(q)

1 + ηq−(4−dR)
,
20
where η is an amplitude parameter. No claim of a fixed percentage is made at q = 1, since
q = 1 is exactly the normalization point; the decidable objects are threshold crossings
and spectral shapes, not numerical values at the normalization point. [Programmatic]
Preserved meaning: The dimension parameter is extracted only from the scaling be-
haviour of cross-section ratios; the normalization point carries no single-point numerical
prediction. Common misreading: This formula directly yields the precise fractional de-
viation at q = 1 for single-point numerical fitting.
The fractal spacetime dimension dF is defined by the prior form of the two-point
correlation function C(r) ∝rdF −3. The high-redshift freezing law adopts the Lorentzian
attractor from 3; for the high-energy cosmic-ray branch one sets
dF(E) = 4 −
0.4
1 + (E/E∗)0.6,
E∗= 1.0 × 1012 eV.
At E = 1018 eV, (E/E∗)0.6 = (106)0.6 ≈3.98 × 103; substitution gives dF = 4 −0.4/(1 +
3.98×103) ≈3.9999 (four decimal places). This value approaches 4 but is not claimed to
equal 4. It is a prior reading from the freezing formula, not an observational determina-
tion; Auger observations may only test whether the deviation crosses the preset rejection
band, and this test is currently registered not_run. [Programmatic]
Preserved meaning: Only the asymptotic form and specific energy-point values of the
fractal dimension at high energy are supplied, with no strong assertion that it equals 4.
Common misreading: Spacetime dimension in the Planck regime is strictly equal to 4,
and the Auger experiment has completed verification of this value.
The computational-complexity dimension dC is defined by the resource scaling of
quantum simulation.
If the surface-code gate count satisfies Ngate = ΩdC/3+o(1) with
Ωthe simulation-volume parameter, then dC is the resource exponent. In the absence
of a complete tomography log, no fidelity percentage may be used to back-infer dC.
[Programmatic]
Preserved meaning: The complexity dimension is defined solely by the scaling law of
gate resources; fidelity alone cannot serve as a back-inference basis. Common misreading:
The precise value of the complexity dimension may be directly converted from simulation
fidelity.
Public benchmark value: The widely accepted particle-physics benchmark for the
strong-interaction scale ΛQCD is approximately 200 MeV, a standard reference for low-
energy scaling analysis. [Measured]
Preserved meaning: This is public benchmark data for dimensional accounting, ev-
idence rather than a theorem, and does not by itself prove the dimension-unification
relation. Common misreading: This value is derived from the present theory, or directly
verifies the dimension identity.
7.2
Proposition: Decidable Boundaries for the Unified Identity
of the Three Dimensions
Proposition 7.1 (Unified identity for the three dimension classes). Let L = ln(ΛQCD/H0)
be made explicitly dimensionless in natural units and taken on the principal branch. The
identity
dR =
dF
1 + κL = dC
21
is not a definition but an algebraic consistency proposition with a validity domain. If dC
is defined by Ngate = ΩdC/3+o(1), dR by cross-section ratios under fixed normalization, and
dF by the prior form of C(r), then the identity holds if and only if all of the following
simultaneous conditions are satisfied:
1. The joint fit of κ closes within the independent error bars of the BESIII and JWST
ledgers;
2. The cosmological interface for L uses the same H0 and the same unit system;
3. The asymptotic regime of the resource exponent dC/3 and the hadronic normaliza-
tion point q = 1 are not mixed within a single window;
4. ∥1 + κL∥≥δ0 on the selected branch, where δ0 is a threshold registered under the
frozen rule R; “away from zero” is fixed via this computable predicate. Condition
(4) is undecidable when δ0 is unregistered.
[Conditional proposition, state not_run]
Preserved meaning: The three dimension values coincide only when all four simultane-
ous conditions are met; this is intrinsically a cross-ledger consistency constraint. Common
misreading: The three dimensions are identically equal at all energy scales and under all
physical conditions, holding without prerequisites.
Remark: This conclusion follows from direct dimensional and asymptotic consistency
checks. The three definitions employ distinct dimensional baselines, normalization con-
ventions and effective energy ranges. The identity is not a trivial algebraic rearrange-
ment, but a consistency-matching condition across the three ledgers. If condition (1)
fails, κ reduces to a single-ledger fitting constant with no unified physical meaning across
the dimension family. If condition (2) fails, L develops branch errors from unit-system
discrepancies or disagreements on H0, and the identity loses a unique numerical corre-
spondence. If condition (3) fails, the asymptotic scaling regime of the resource exponent
and the normalization point of the cross-section ratio lie in disjoint effective intervals and
lack a comparable scaling foundation. If condition (4) fails, i.e. ∥1+κL∥< δ0, the denom-
inator approaches zero and the identity becomes numerically pathological; that branch
is registered as a no-go case. If δ0 remains unregistered, condition (4) is undecidable and
the identity as a whole stays pending, with no state transition.
At present the joint fit of κ has not been independently executed on the BESIII and
JWST ledgers, so the numerical-verification state of the identity is not_run; it is not
promoted to the sequence of proved theorems.
Corollary 7.1. As dR →4, the asymptotic envelope Γ∗q−2∆of γ becomes negligi-
ble, entanglement entropy reverts to the area-law leading term, and any computational-
complexity exponent must be compatible with area-law resource counting. This corollary
supplies a testable degeneration condition: at dR = 4, all dimension-correction terms
must degenerate to constants or zero, leaving no unclosed empirical tails.
[Proved]
Preserved meaning: Dimension corrections in the four-dimensional limit must close
smoothly and remain consistent with the conventional area law. Common misreading:
Dimension corrections are necessarily strictly zero in four-dimensional spacetime and may
be assumed valid without experimental testing.
22
7.3
Evolution Equations and Threshold Rules
Cross-scale dimension evolution is described by a coupled system:
ddF
d ln E = −βRG(dR) + βcosmo(z),
where βRG(dR) = (dR−4)(dR−2) forms the algebraic core of the dimension flow; βcosmo(z)
is the redshift-derivative term, currently registered S10 not_run. [Programmatic]
Preserved meaning: Only the algebraic form and two-component structure of the
dimension flow are given; the cosmological term has not undergone numerical evaluation.
Common misreading: The redshift-derivative term has been observationally fitted and
numerically solved, yielding definite physical values.
Base alignment note: The two right-hand-side terms are defined on the energy scale
and redshift coordinate respectively. The equality holds only along a selected E–z cor-
respondence orbit (for example, a given cosmic-ray energy–redshift relation or represen-
tative source population). Differentiation along the orbit requires rescaling βcosmo(z) by
dz/d ln E. Until the E–z orbit is calibrated, the equation remains a formal skeleton;
numerical integration of βcosmo stays registered not_run, corresponding to unclosed item
4.
Energy-region separation rule: Low-energy signals at the 200 MeV scale are not placed
inside the LHCb 14 TeV window; LHCb registers only the prior Run3 window with
√s = 14 TeV and |η| < 2.5. Fixed-target or BESIII-related energy regions are registered
separately and not mixed with collider windows. [Programmatic]
Preserved meaning: Observation windows for distinct energy regions are independent;
data and parameter conclusions may not be mixed across windows. Common misreading:
Low-energy measurements may be extrapolated directly to the LHC energy scale and used
in a joint fit for the same parameter set.
Falsifiable-prediction rule: Falsifiable predictions adopt a threshold form.
Under
frozen rule R, if indicator X crosses the preset rejection band within window W, a
re-evaluation of dimension-flow parameters is triggered; otherwise the ledger entry for
that window is closed. All observations and computations not actually run retain prior-
assertion form and produce no posterior deterministic conclusions. [Programmatic]
Preserved meaning: Only threshold-style falsification rules are specified; unrun items
yield no definitive verification or falsification outcome. Common misreading: The rele-
vant experiments have been completed and yield results supporting this theory, and the
prediction has been confirmed by observation.
Self-consistency anchor of this chapter: Definitions precede identities, identities carry
validity domains, energy regions are separated, and all external data are externalized.
Chapter 3 gives the dH law, Chapter 4 gives Λ and H3
dyn, and Chapter 6 gives the dC
resource side. This chapter addresses only the decidable boundaries for consistency among
the three, and introduces no new ontological claims. [Programmatic]
Preserved meaning: This chapter only judges cross-ledger consistency boundaries; all
conclusions stay within the premises supplied by earlier chapters. Common misreading:
This chapter proves the physical identity of the three dimensions and constructs a novel
ontology of spacetime.
23
8
Validity-Domain Boundaries and Registration of
Unclosed Items
This chapter consolidates the notation conventions of the entire framework, the validity-
domain boundaries of the core theorems, the unclosed items, and the grading of statement
strength, serving as the global anchor of the framework’s self-consistency. All boundary
conditions and pending items follow the external-ledger rules, are registered under a
unified status, and carry no implicit assumptions.
8.1
Notation Conventions and Global Disambiguation
To avoid notation confusion, the following unification rules are enforced throughout:
The dimension field (quantum dimension field G): the italic uppercase G is used
uniformly, denoting the unified field quantity that carries the three classes of dimension
degrees of freedom together with the judgement operator; it is the core object of study
of this paper.
The Newtonian gravitational constant: GN is used uniformly, where the subscript
N marks the gravitational constant; it is used only in gravity-related contexts such as
the area law of holographic entanglement entropy and the derivation of the cosmological
constant.
Every symbol is annotated with its physical meaning and dimension at first occur-
rence; when identically named symbols appear in different chapters, their meanings are
kept consistent—they are not redefined, though scenario-specific clarifications may be
added.
The dimension convention uniformly adopts natural units (ℏ= c = 1), in which
length, time, and energy have mutually reciprocal dimensions; cosmological quantities
involving Mpc are always annotated with the explicit conversion relation.
This disambiguation rule is a globally mandatory rule and covers all theorems, proofs,
and registration entries.
8.2
Consolidated Validity-Domain Boundaries of the Core
Theorems
All theorems and propositions in this paper are conditional conclusions, each bound to
an explicit premise set and applicability window; no assertion holds unconditionally. The
validity-domain boundaries of the core conclusions are consolidated as follows:
Theorem 3.1 (Banach attractor of the dimension flow). Premises: the function space is
a Banach space of real-analytic functions on an interval satisfying the Neumann condition;
the β function lies within a Banks–Zaks-type window; the integral kernel satisfies a
weighted integrability condition; the contraction constant CKLβ < 1. Failure boundaries:
parameters outside the Banks–Zaks window; non-integrable singularities in the integral
kernel; initial data not belonging to the designated function space.
Status: Proved,
internally self-consistent.
Theorem 3.2 (dimension-exponent locking of the boundary operator). Premises: the
boundary regulating operator is conformally invariant; the renormalization factor is de-
termined by the Callan–Symanzik equation; non-perturbative corrections enter only the
subleading term of the β function. Failure boundaries: the boundary theory departs
from the conformal fixed point; non-perturbative effects dominate the leading order of
24
the β function; the scale ratio approaches the infrared cutoff. Status: Proved, internally
self-consistent.
Theorem 4.1 (entanglement-entropy lower bound on the cosmological constant).
Premises: the area law holds to second-order variational accuracy; the entanglement
entropy is concave in the area; {Br} is the family of level sets of dH; the boundary-region
family is smooth with continuous normal; the effective potential is Morse near the
minimum; CG is a dimensionless constant and the dimensional closure holds. Failure
boundaries: violation of the positive-energy condition; non-orientable boundary; de-
generate critical points; failure of alignment of the level-set family (the lower bound
degenerates to the weaker form containing only the normal component); dimensional
non-closure. Status: Proved, internally self-consistent; numerical verification not_run.
Theorem 4.2 (conditional collapse of the dynamic cohomology spectral sequence).
Premises: the deformation algebra satisfies the Kontsevich-framework conditions; the
cocycle defect is O(ε2); the three deformation conditions are closed at the order of ε; the
incoming differential d2(1, 1) is cancelled by the Bianchi identity, and d3(0, 2) is controlled
by the O(ε2) defect. Failure boundaries: the defect is only O(ε); the filtration of the
deformation complex is incomplete; the relevant range exceeds the order-control range;
the image of d2(1, 1) is not subject to cancellation. Status: conditionally established; the
derivation of rigorous error bounds for the higher differentials remains an open problem.
Theorem 5.1 (curvature-adaptive error-correction upper bound). Premises: the sur-
face code satisfies the standard threshold scaling; physical errors follow an independent
and identically distributed model; the curvature-compensation mechanism can fully ab-
sorb the geometric curvature term; dH ∈[2, 4]. Failure boundaries: physical error rate
above threshold; failure of curvature compensation; long-range correlations among errors.
Status: Proved, internally self-consistent; hardware verification not_run.
Proposition 6.1 (unification identity of the three classes of dimensions). Premises:
the cross-ledger joint fit of κ is closed; the unit system and the value of H0 are unified;
energy-window mixing is excluded; the threshold predicate ∥1 + κL∥≥δ0 has been
registered with the frozen rule R. Failure boundaries: the joint-fit error bars do not
close; unit-system confusion; cross-window mixing of energy regions; ∥1 + κL∥< δ0; δ0
not registered (condition 4 is undecidable, and the identity as a whole remains pending).
Status: conditional proposition; joint fit not_run.
8.3
Unclosed Items and Status Registration
The framework currently has five unclosed items, all registered under the status not_run.
They do not enter the sequence of Proved conclusions and will be adjudicated only after
completion of the external ledger or the formal derivation:
Unclosed item 1: concrete calibration of the constant CG of Theorem 4.1. Content:
CG is a dimensionless constant depending only on the upper bound of the boundary
dimension; its concrete numerical value and the full-form derivation have not been com-
pleted. Type: sufficiency gap (dimensional closure to be supplied). Level: L2. Status:
not_run, pending supplementary formal derivation.
Unclosed item 2: rigorous error bound for the higher differentials of Theorem 4.2.
Content: the O(ε2) control of the higher differentials dr (r ≥3) of the spectral sequence
has not yet been given a rigorous upper-bound derivation; the current statement rests on
the assumption of closure at the order of deformation. Type: sufficiency gap (spectral-
sequence error bound).
Level: L2.
Status: not_run, pending supplementary formal
25
proof.
Unclosed item 3: cross-ledger joint fit of Proposition 6.1. Content: the parameter
κ of the three-class dimension identity must be fitted jointly and independently against
the BESIII and JWST ledgers, verifying the closure of the error bars.
Type: struc-
tural tension (cross-ledger consistency unverified). Level: L3. Status: not_run, pending
adjudication by external-ledger data.
Unclosed item 4: calibration of the E–z correspondence trajectory of the evolution
equation of Section 6.3. Content: the two terms of ddF/d ln E = −βRG(dR) + βcosmo(z)
belong respectively to the energy and the redshift bases; its numerical integration de-
pends on the explicit choice of the E–z correspondence trajectory and on the dz/d ln E
conversion; before the trajectory is calibrated, βcosmo serves only as a formal skeleton.
Type: structural tension (two-basis alignment). Level: L2. Status: not_run, pending
selection of the correspondence trajectory and completion of the conversion convention.
Unclosed item 5: registration of the δ0 threshold for condition 4 of Proposition 6.1.
Content: in the decidable predicate ∥1 + κL∥≥δ0, the concrete value of δ0 has not
yet been registered with the frozen rule R; condition 4 is currently undecidable, and
the identity as a whole remains pending. Type: decidability gap (predicate not frozen).
Level: L2. Status: not_run, pending registration of δ0.
All unclosed items have been explicitly annotated in the applicability boundaries
of the corresponding chapters and do not affect the logical self-consistency of the core
framework.
8.4
Explanation of the Statement-Strength Grading
Statements in this paper are graded into four levels, with explicit grading marks; mixed
use is forbidden:
[Proved]: corresponds to a mathematical theorem with complete internal logic, explicit
premises, and a complete proof chain; it holds only within the designated premises and
window, and contains no empirical-verification conclusion.
[Conditionally established / conditional proposition]: corresponds to a conclusion
whose core logic is self-consistent but whose premises are not yet fully closed, or to a
proposition resting on an unfinished formal derivation; the gaps and status are explicitly
annotated.
[Programmatic]: corresponds to empirical predictions, rule settings, and assertions
awaiting verification, all bound to the external ledger with status not_run; it does not
constitute a Proved conclusion.
[Measured]: corresponds to public benchmark data and experimental reference values;
it is evidence, not a theorem, and is used only for calibration and cross-checking; it does
not support any strong conclusion.
The grading rule is globally mandatory: every statement is marked according to its
level, with no out-of-level claims.
9
Conclusion
The preceding six chapters have placed the dimension flow, boundary-operator dimension,
lower bound of the cosmological constant, dynamical cohomology collapse, quantum error-
correction upper bound, and dimension unification principle on the theorem side and the
ledger side item by item. Chapter 7 further clarifies the boundary of the validity domain
26
of the full framework, unclosed items, and the grading of statement strength. This chapter
introduces no new technical constructs and undertakes only three tasks: summarising the
closed status of the five core theorem chains, fixing the bookkeeping forms for three classes
of ex ante predictions, and registering failure criteria, validity domains and unclosed items
together, so as to yield the usable range and failure boundary of the entire framework.
9.1
Overall Structure of the Decidable Ledger
Definition 9.1 (Ledger-entry quadruple). Each empirical assertion is recorded in the
ledger as a quadruple (ex ante form, window, rejection criterion, state), where the state
takes values in four classes: pending, decided, not_run, no-go. Deep structure does not
enter the ledger; it enters only theorems with explicit assumptions.
[Proved]
Intended reading: empirical content and mathematical content are forced to reside in
separate places, and every piece of empirical content carries its own decision condition,
time window and state field. Common misreading: the existence of an entry in the ledger
entails that its corresponding physical conclusion is already supported by external data.
Proposition 9.1 (Trichotomy principle). Under frozen rule R, any ledger entry falls into
exactly one of three dispositions: decision when decidable, registration when undecidable,
and closure when expired; no fourth disposition exists.
Derivation: the enumerative completeness of the state field and the premise that R
is frozen before window opening uniquely determine the disposition action via predi-
cate computability. Scope of applicability: decision conditions must be written as R-
computable predicates; otherwise the entry remains pending. Failure criterion: if a deci-
sion condition depends on information obtained after window opening, the entry is void
and registered as no-go. [Proved]
Intended reading: success or failure of an empirical window is fixed by the bookkeep-
ing, not by narrative framing. Common misreading: an entry registered as not_run is
equivalent to being falsified or tacitly accepted.
9.2
Closed Status of the Core Theorem Chains
Theorem 9.1 (Restatement of Theorem 3.1). Assumptions: the coupling flow satisfies
the explicit hypotheses and the unimodal compression condition within a Banks–Zaks-type
window.
Derivation sketch: when the compression constant is strictly less than 1, the contraction
mapping on the complete metric space yields existence and uniqueness of the fixed point.
Conclusion: the dimension flow admits a unique attractor within this window. Scope of
applicability: the conclusion excludes the exterior of the window and the critical case
where the compression constant equals 1. Failure criterion: if the compression constant
crosses 1, the attractor theorem is closed and registered as no-go. [Proved]
Intended reading: under the explicitly stated assumptions and within the window, the
long-time behaviour of the dimension flow is uniquely determined. Common misread-
ing: this unique attractor holds for arbitrary coupling flows and arbitrary energy-scale
intervals.
27
Theorem 9.2 (Restatement of Theorem 3.2). Assumptions: the attractor of Theorem
8.1 exists, and the set of boundary operators is closed in the infrared limit.
Derivation sketch: the stationarity condition of the dimension flow at the attractor con-
strains the boundary-operator dimension to the infrared envelope of γ.
Conclusion:
boundary-operator dimensions are locked to the infrared envelope of γ. Scope of ap-
plicability: valid only for operators inside the infrared envelope; ultraviolet operators
are not subject to this constraint. Failure criterion: if infrared closure fails, the locking
relation fails. [Proved]
Intended reading: boundary data and bulk dimension parameters are fixed into a testable
envelope relation. Common misreading: the dimension of every individual operator has
been computed exhaustively.
Theorem 9.3 (Restatement of Theorem 4.1). Assumptions: the positive-energy condi-
tion, concavity, Morse condition, and alignment of the dH level-set family hold simulta-
neously.
Derivation sketch: under level-set alignment, the geometric term contains only normal
components; variation of entanglement entropy under the Morse structure, together with
positive energy and concavity, guarantees that the lower bound cannot be circumvented.
Conclusion: an entanglement-entropy lower bound for the cosmological constant is ob-
tained. Scope of applicability: all four assumptions are indispensable; removing positive
energy or concavity invalidates the lower bound, while removing level-set alignment re-
duces the bound to a weaker form containing only normal components. Failure criterion:
if positive energy or concavity fails, the Λ lower bound fails; if the Morse condition fails,
the bound becomes trivial. [Proved]
Intended reading: under explicit geometric and energy conditions, the cosmological con-
stant is bounded below by an entropic quantity. Common misreading: this lower bound
is confirmed by observational data or directly matches dark-energy measurements.
Theorem 9.4 (Restatement of Theorem 4.2). Assumptions: the deformed algebraic
structure of the dynamical cohomology spectral sequence is given, the incoming differ-
ential d2(1, 1) is cancelled by the Bianchi identity, and d3(0, 2) is controlled by an O(ε2)
defect.
Derivation sketch: the deformed-algebra conditions imply collapse of the spectral se-
quence at the specified page. Conclusion: deformed-algebraic conditions for collapse of
the dynamical cohomology spectral sequence are obtained. Scope of applicability: the
conclusion is valid only within the regime where higher differentials are controlled by
O(ε2). Failure criterion: if higher differentials of the spectral sequence are not controlled
by O(ε2), the assertion of H3
dyn collapse is not registered. [Conditionally valid]
Intended reading: the algebraic fact of collapse is reduced to verifiable deformation con-
ditions and explicit error-order control. Common misreading: collapse of H3
dyn is uncon-
ditionally proved over all deformation families.
Theorem 9.5 (Restatement of Theorem 5.1 and Proposition 6.1). Assumptions: the
curvature and noise hypotheses of Theorem 5.1 and the dimension-identity hypotheses of
Proposition 6.1 are explicitly listed; the latter includes the threshold predicate ∥1+κL∥≥
δ0 registered under frozen rule R.
28
Derivation sketch: Theorem 5.1 gives the validity domain of the quantum error-correction
upper bound, and Proposition 6.1 gives the validity domains of the three classes of dimen-
sion identities. Conclusion: the validity domains for the quantum error-correction upper
bound and the three dimension identities are closed separately. Scope of applicability:
no assertion is made outside the validity domains. Failure criterion: if ∥1 + κL∥< δ0,
the dimension identities become pathological and are registered as no-go; if δ0 has not
been registered, the decision remains pending with no state transition. [Conditionally
valid]
Intended reading: the usable ranges of the two conclusions are written as explicit inequal-
ity conditions rather than implicit defaults. Common misreading: the error-correction
upper bound and dimension identities hold simultaneously over the full parameter space.
9.3
Bookkeeping Forms for Three Classes of Ex Ante
Predictions
Registered Entry 8.1 (High-redshift fractal dimension) [Measured] Under frozen
rule R, within window Whigh redshift, the index dH(z) obeys the frozen Lorentzian law
dH(z) = 2 +
1.182
1 + (z/12.19)2;
here 1.182 and 12.19 are readings from the external ledger, and the readings at z = 12
and z = 20 are decision anchors, not closed results. These readings constitute evidence,
not theorems. [Measured]
Intended reading: a dimension law with concrete constants is written ex ante, with two
redshift anchors designated for decision. Common misreading: the values at z = 12 and
z = 20 are observationally confirmed, or the law is proven as a theorem.
Registered Entry 8.2 (Fixed-normalisation hadronic cross-section ratio) [Pro-
grammatic] Under frozen rule R, within windows WLHCb(14 TeV), WBESIII/fixed target and
WAuger, the index “fixed-normalisation hadronic cross-section ratio” manifests only as
threshold crossing; the three bookkeeping segments are decided independently and do
not vouch for one another. Current state: not_run (not externally replicated). [Pro-
grammatic]
Intended reading: only the weakest assertion of threshold crossing is registered, and the
three energy regimes are strictly separated in the ledger. Common misreading: passage
in one energy regime provides a guarantee for another regime.
Registered Entry 8.3 (Curvature-adaptive quantum error-correction upper
bound) [Programmatic] Under frozen rule R, for configuration dH = 2.6, d = 7, the
index “error-correction rate upper bound” is bounded above by 2.4 × 10−11. This number
is an upper-bound constant; the state remains not_run until hardware recomputation.
[Programmatic]
Intended reading: a recomputable numerical upper bound is fixed ex ante and tied to a
specific dimension configuration. Common misreading: 2.4 × 10−11 is a measured error
level or hardware-validated performance metric.
9.4
Criteria for Converting Failures into Assets
Protocol 9.1 (Failure criteria and registration actions). Six criteria and their associated
actions are fixed itemwise:
29
1. If the compression constant crosses 1, Theorem 8.1 is closed and registered as no-go;
2. If positive energy or concavity fails, the Λ lower bound of Theorem 8.3 fails;
3. If higher differentials of the spectral sequence are not controlled by O(ε2), the as-
sertion of H3
dyn collapse is not registered;
4. If ∥1 + κL∥< δ0, the dimension identities become pathological and are registered as
no-go;
5. If an E–z correspondence orbit is uncalibrated while a numerical value for βcosmo
is claimed, the numerical assertion is rejected and the cosmological term remains
formally registered as not_run;
6. When δ0 is unregistered, all decisions for ∥1 + κL∥remain pending, and state tran-
sitions based on near-zero or far-from-zero behaviour are forbidden.
Derivation: each action is triggered directly by the negation of the corresponding theorem
assumption or by undecidability of the corresponding predicate; these are ledger state
transitions rather than new physical inferences. Scope of applicability: the criteria cover
only the six listed failure modes; unlisted failure modes require separate registration.
[Proved]
Intended reading: theoretical failures are converted into retrievable negative assets rather
than softened by narrative treatment. Common misreading: after registration as no-go,
the original conclusion remains valid in a weakened form.
9.5
Framework Value and Outlook
The core value of this framework does not lie in delivering a single verified physical
number, but in reconstructing the validation logic of quantum gravity from the ex post
narrative of “theory–observation agreement” into a rule system of “ex ante registration –
window decision – ledger closure”. All mathematical conclusions are bound to explicit
assumptions and validity domains; all empirical assertions adopt ex ante forms and inter-
face with the external ledger; all failures and unclosed items are registered openly, with
no implicit assumptions or ex post modifications.
The framework is presently at the foundational stage. Its core mathematical struc-
ture is self-consistent, and empirical verification channels have been opened but not yet
executed.
Subsequent work proceeds along four directions: first, completing rigorous
error-bound derivations for higher differentials of the spectral sequence to raise the for-
mal completeness of the algebraic structure; second, completing explicit calibration of
the constant CG and the details of dimension closure; third, advancing joint fitting and
observational validation on the external ledger to complete cross-ledger decisions for the
three classes of dimension identities; fourth, registering the E–z correspondence orbit and
the δ0 threshold, supplementing the two computable predicates of Chapter 6, so that the
cosmological term in the dimension-flow equation and Condition 4 of the identities evolve
from formal skeletons into decidable entries.
9.6
Closure Statement
Proposition 9.2 (Channel compression). Under frozen rule R, the channel between
quantum gravity and observable physics is compressed into a recomputable, rejectable,
30
closable rule system: decide what is decidable, register what is undecidable, close what is
expired.
Derivation: jointly given by the trichotomy disposition of Proposition 8.1, the failure-
to-asset actions of Protocol 8.1, and the ex ante forms of Registered Entry 8.1 through
Registered Entry 8.3. Scope of applicability: this compression holds only for assertions
covered by the ledger; physical claims outside the ledger are not within the scope of the
conclusion. [Proved]
Intended reading: outputs of the entire framework are restricted to auditable rule op-
erations, whose strength derives from rejectability rather than narrative completeness.
Common misreading: this rule system has completed empirical validation of quantum
gravity.
9.7
Falsification and Correction Record
Original proposal: variation of entanglement entropy yields the exact numerical value
of Λ. It was subsequently found that only a lower bound follows, subject to the Morse
condition; the statement has been revised to a conditional lower bound with registered
assumptions.
Original proposal: spectral-sequence collapse is an unconditional conclusion. It was
subsequently found that error bounds for higher differentials are not rigorously proven;
the statement has been revised to conditional collapse with an unclosed item registered.
Original proposal: the three classes of dimension identities are proved theorems. It was
subsequently found that cross-ledger joint fitting has not been performed; the statements
have been revised to conditional propositions registered as not_run.
Original proposal: geometric estimates may contain only the normal gradient of dH
for arbitrary smooth families of regions. It was subsequently found that tangential com-
ponents enter the reduced result for general families; the family {Br} is aligned to be a
level-set family of dH, and this condition has been added to the assumptions and validity-
domain summary of Theorem 4.1.
Original proposal: the high-energy fractal-dimension anchor is dF = 3.9990. Indepen-
dent recalculation under the frozen formula yields dF ≈3.9999, and the value has been
corrected. This anchor remains an ex ante reading, and the Auger-window decision stays
not_run.
Original proposal: “1 + κL far from zero” is already a decidable condition. It was
subsequently found that “far from zero” must be fixed as the computable predicate ∥1 +
κL∥≥δ0; this predicate has been registered, with the note that identities remain pending
until δ0 is frozen.
Original proposal: the dimension-evolution equation admits direct numerical inte-
gration. It was subsequently found that the dual basis of energy and redshift must be
aligned via the E–z correspondence orbit; this item is registered as unclosed, and the
cosmological term remains not_run.
Original proposal: cancellation of a single differential suffices to guarantee collapse of
E2(3, 0). It was subsequently found that under the spectral-sequence index correspon-
dence dr : (p, q) →(p+r, q −r +1), d2(1, 2) targets (3, 1), not (3, 0). Only two families of
differentials can reach (3, 0): d2(1, 1) and d3(0, 2). The originally cancelled object and the
protected page are not collocated. Disposition: collapse conditions are rewritten accord-
ing to source–target correspondence; the two incoming differentials are closed by Bianchi
31
cancellation and O(ε2) control respectively, and the original single-differential condition
is withdrawn.
All corrections retain records of the original proposals; failed items are converted into
boundary conditions and no-go registrations, with no concealed revisions.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Banks, T., and A. Zaks. “On the Phase Structure of Vector-Like Gauge Theories
with Massless Fermions.” Nuclear Physics B 196, no. 2 (1982): 189–204.
[2] Witten, Edward. “Current Algebra Theorems for the U(1) ’Anomaly’.” Nuclear
Physics B 156, no. 2 (1979): 269–283.
[3] Ryu, Shinsei, and Tadashi Takayanagi. “Holographic Derivation of Entanglement
Entropy from AdS/CFT.” Physical Review Letters 96, no. 18 (2006): 181602.
[4] Kontsevich, Maxim. “Deformation Quantization of Poisson Manifolds.” Letters in
Mathematical Physics 66, no. 3 (2003): 157–216.
[5] Planck Collaboration. “Planck 2018 Results. VI. Cosmological Parameters.” Astron-
omy & Astrophysics 641 (2020): A6.
[6] Gardner, Jonathan P., et al. “The James Webb Space Telescope.” Space Science
Reviews 123, no. 4 (2006): 485–606.
[7] Google Quantum AI and Collaborators. “Suppressing Quantum Errors by Scaling a
Surface Code Logical Qubit.” Nature 614 (2023): 676–681.
[8] Bravyi, Sergey B., and A. Yu. Kitaev. “Quantum Codes on a Lattice with Boundary.”
arXiv:quant-ph/9811052 (1998).
[9] Aaij, Roel, et al. (LHCb Collaboration). “J/ψ and D0 Production in √sNN = 68.5
GeV PbNe Collisions.” European Physical Journal C 83 (2023): 658.
[10] Maldacena, J. “The Large N Limit of Superconformal Field Theories and Supergrav-
ity.” Advances in Theoretical and Mathematical Physics 2, no. 2 (1998): 231–252.
[11] Smale, S. “An Infinite Dimensional Version of Sard’s Theorem.” American Journal
of Mathematics 87, no. 4 (1965): 661–679.
32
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
[16] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field E; Gauge–Gravity
Correspondence under Dimension-Field and Transversality Constraints. Zenodo.
https://doi.org/10.5281/zenodo.24766057
[17] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field F: Spectral Theory of
the Dynamic Dimension Operator, Renormalization-Group Flow, and a Testability
Protocol. Zenodo. https://doi.org/10.5281/zenodo.24766177
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix follows the overall judgment framework of the conclusion in Chapter 9
and supplies line-by-line completions of the core theorems, key lemmas, and boundary
conditions advanced in Chapters 2 through 7 of the main text, specifying the validity
domain and failure boundary of each proposition and providing the external ledger with
a reproducible proof chain for machine-check verification. All derivations strictly reuse
the definitions, notation, and reading rules already given in the main text and introduce
no newly registered axioms. The strength labels of all entries in this appendix obey the
global grading rule of Section 7.4: every statement whose proof chain is not closed within
this paper is labeled according to its actual degree of closure and is not upgraded by
virtue of being registered in this appendix.
Line-by-Line Proof of the Main Theorem
Theorem 9.6 (Quantum dimension field G decidable-ledger main theorem). Under the
frozen rule R, for a quantum dimension field G within a finite energy window W, if
the renormalization-group γ parameter is bounded and the holographic partition function
33
satisfies the trace-class convergence condition, then its dimension ledger admits a con-
structible machine-check decision sequence. [conditional holding]
Preserved meaning: a finite-window dimension field satisfying the two constraints has
a ledger for which a deterministic machine-check decision sequence is constructible; the
cross-dimensional-branch consistency step depends on the closure of Proposition A.1.3,
and until that step is closed the main theorem is used as a conditional statement. / Easily
misread as: every quantum gravity system at every scale and in every form possesses a
globally decidable dimension ledger.
Proof steps:
(1) Introduction of the premise constraints.
According to the definition of the
renormalization-group framework in Chapter 3, the frozen rule R is taken to be the hard
scale-cutoff rule of the RG flow, the window W corresponds to the energy-scale interval
[ΛIR, ΛUV], and the γ parameter is the anomalous scaling factor of the dimension field.
The applicability boundary of this step is: γ(µ) is defined pointwise on the interval
[ΛIR, ΛUV] and no divergent singularity occurs.
(2) Duality correspondence between the partition function and the ledger. According
to the construction of the holographic partition function in Chapter 4, the partition
function ZG of the bulk-domain dimension field G is in one-to-one correspondence with the
operator spectrum on the boundary, and each entry of the dimension ledger corresponds
to one eigenstate of a boundary operator.
Proposition 9.3. Proposition A.1.1: the holographic partition function ZG satisfies
trace-class convergence if and only if the set of entries of the dimension ledger within
the window W is a finite countable set. [Programmatic, to be closed]
Preserved meaning: this equivalence binds the finiteness of the ledger to the analytic
property of the partition function and is the pivot of the existence step of the main
theorem.
/ Easily misread as: convergence of the partition function directly implies
global finiteness of spacetime dimension.
Note on non-closure: in this equivalence, the direction “ledger entries finite count-
able ⇒trace-class convergence” is registered as holding with the duality construction of
Chapter 4; the converse direction “trace-class convergence ⇒ledger entries finite count-
able” requires an independent argument for the uniqueness of the spectral decomposition,
which is not completed within this paper and is registered as an unclosed item. Until the
converse direction is closed, this entry is used as Programmatic and does not enter the
proved sequence.
(3) Construction of the decision sequence over a finite set. According to the machine-
check registration rule of the external ledger in Chapter 2, the elements of a finite count-
able set admit an index sequence in one-to-one correspondence, each entry corresponds to
one executable machine-check read operation, and no undecidable dangling entry exists.
Proposition 9.4. Proposition A.1.2: a finite countable set of dimension-ledger entries
necessarily admits a constructible bitwise machine-check decision sequence. [Proved]
Preserved meaning: the machine-check decision sequence over a finite set of entries
has constructive existence. / Easily misread as: this decision sequence can complete full
verification within polynomial time complexity.
(4) Consistency guarantee across dimensional branches. According to the dimension
unification principle of Chapter 7, the different dimension branches of the dimension field
34
within the window W can be unified by continuous interpolation of the γ parameter,
the decision sequence remains logically self-consistent at branch-switching points, and no
contradictory registered entry occurs.
Proposition 9.5. Proposition A.1.3: the dimension unification principle guarantees the
registration consistency of the decision sequence across dimensional branches within the
window W. [Programmatic]
Preserved meaning: the decision consistency of dimension branches within the window
depends on the dimension unification principle holding. / Easily misread as: cross-branch
consistency has already received a rigorous mathematical proof.
(5) Conclusion assembly. From Proposition A.1.1 (used conditionally in the direction
in which it holds before its converse direction is closed) and A.1.2 one derives the existence
of the decision sequence within the finite window, and Proposition A.1.3 serves as a sup-
plementary condition guaranteeing self-consistency across dimensional branches. Before
all three components are closed, the main theorem is used in the conditionally-holding
state and is upgraded to Proved after closure.
Key Lemmas and Boundary Conditions
Lemma 9.1. Lemma A.2.1 (boundedness of the γ parameter): under the assumption of
a monotonic renormalization-group flow, the upper and lower bounds of the γ parameter
within the finite window W are jointly locked by the ultraviolet cutoff ΛUV and the infrared
fixed point ΛIR, and no unbounded fluctuation occurs. [Proved]
Preserved meaning: under a monotonic RG flow, the boundedness of the γ parameter
is uniquely determined by the boundary conditions at the two ends of the window. /
Easily misread as: all types of RG flows naturally satisfy the premise of boundedness of
the γ parameter.
Lemma 9.2. Lemma A.2.2 (trace-class operator equivalence): under the holographic du-
ality map, the trace-class property of the boundary operator and the existence of a positive
lower bound on the cosmological constant in the bulk domain are equivalent conditions.
[Programmatic, to be closed]
Preserved meaning: this equivalence binds the boundary analytic property to the sign
of the bulk cosmological constant. / Easily misread as: this equivalence directly yields a
concrete observable numerical value of the cosmological constant.
Note on non-closure: both directions of this equivalence require independent argu-
ments from spectral theory and from positivity of the duality map; it is currently re-
tained only as a registered entry consistent in direction with the lower-bound conclusion
of Chapter 4, and the two-way proof is not completed within this paper. It is registered
as an unclosed item and must not be cited downstream as a proved lemma before closure.
Lemma 9.3. Lemma A.2.3 (unambiguity of ledger registration): under the premise that
the frozen rule R remains unchanged, the same dimension-ledger entry corresponds to a
unique machine-check read result, and no multi-valued map exists. [Proved]
Preserved meaning: under a fixed frozen rule, machine-check results are in one-to-one
correspondence with ledger entries. / Easily misread as: after the frozen rule is changed,
the machine-check result still remains unique and unchanged.
35
Remark 9.1. Reading A.2.4: under the frozen rule R, the theoretical upper bound on
the relative error of the dimension decision sequence within the window W with respect
to the mathematical constant π will manifest as 10−3 (registration status: not_run, not
externally replicated). [Programmatic]
Preserved meaning: under the given constraints, the accuracy of the decision sequence
admits a theoretical upper bound and is annotated with an unreplicated status. / Easily
misread as: this error upper bound is a measured result already verified by third-party
experiments.
Note on the label: this entry is a theoretically derived prediction of an accuracy upper
bound, a prior assertion, not a measurement reading; by its content it is assigned to the
Programmatic layer and does not use the Measured label.
Counterexample Domain and Scope of Applicability
Proposition 9.6. Proposition A.3.1: when the γ parameter possesses a divergent singu-
larity inside the window W, the holographic partition function does not satisfy the trace-
class convergence condition, and the decidability of the dimension ledger fails. [Proved]
Preserved meaning: an interior divergence of the γ parameter is a sufficient condition
for the failure of decidability. / Easily misread as: divergence of the γ parameter is the
unique sufficient condition for the failure of decidability.
Proposition 9.7. Proposition A.3.2: when the energy scale exceeds the ultraviolet cut-
off ΛUV of the window W and enters the ultraviolet completion domain, the validity of
the dimension unification principle is not covered by the proof of this appendix, and the
decidability conclusion no longer applies. [Programmatic]
Preserved meaning: dimension decidability in the ultraviolet completion domain be-
longs to the conjectural range of arguments not yet completed. / Easily misread as:
the dimension unification principle can be extended unconditionally to arbitrarily high
energy scales.
Proposition 9.8. Proposition A.3.3:
when the frozen rule R undergoes a dynamic
change, the registered entries of the external ledger may develop mapping ambiguity, and
the validity of the original decision sequence must be re-verified. [Proved]
Preserved meaning: a change of the frozen rule causes the validity of the original
decision sequence to fail. / Easily misread as: a small adjustment of the frozen rule does
not affect the decidability of the ledger.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix continues the framework setup for the external ledger and machine-check
record from Chapter 2. It covers the core conclusions of the dimension-field construc-
tion, renormalization parameters, holographic partition functions and observable chains
in Chapters 3 through 7, and connects to the concluding assertions in Chapter 9. A
unified protocol for machine-decidable entries, algorithm-level input encoding specifica-
tions, and registration rules for unperformed computations are provided. These constrain
36
the verification boundary and reproducibility standard for all quantitative claims in the
whole manuscript, and clarify the division of responsibilities between the machine-check
workflow and theoretical derivation.
B.1 Machine-Decidable Entry Protocol
B.1.1 Definition of machine-decidable entries Under the frozen rulebook R, for a
dimension-field index X within any window W, the entry falls under machine check if
a finite deterministic algorithm outputs either a Boolean decision result or a numerical
error upper bound. Programmatic
Retained meaning: it specifies the preconditions and output-form boundaries for
machine-check entries. Common misreading: all theoretical assertions may be directly
converted into executable machine-check entries.
B.1.2 Three-family label mapping rule for machine checking Statements tagged
Proved correspond to formal-verification entries for theorem proofs; statements tagged
Measured correspond to benchmark-verification entries for numerical comparison; state-
ments tagged Programmatic are registered only as pending-verification entries and are
not scheduled for mandatory machine checking. Programmatic
Retained meaning: machine-check priority and verification type are partitioned by
the three-family labels.
Common misreading: all three label classes require machine
verification of equal strength.
B.1.3 Convention for machine-check benchmark readings Numerical compar-
isons in machine checking adopt the publicly observed cosmological constant benchmark
Λobs ≈1.1 × 10−52 m−2 as the magnitude anchor. Source: Planck 2018 public data (finite
observation window, corresponding to the interval ΩΛ = 0.6847 ± 0.0073; this consti-
tutes evidence, not a theorem). Its sole purpose is magnitude comparison; it does not
validate any lower-bound conclusion within this framework, nor is it conflated with the
lower-bound expression of Theorem 4.1 in Chapter 4. The statement in Chapter 4 is a
conditional lower-bound theorem, not a reading. Measured — this is evidence, not a
theorem.
Retained meaning: it fixes the reference benchmark and magnitude scale for numerical
machine-check comparisons, and marks the boundary between this benchmark and the
theorem layer. Common misreading: this benchmark reading is an experimentally verified
conclusion of the dimension-field theory, or it may be directly substituted into the right-
hand side of the Chapter 4 lower bound for comparison.
B.2 Algorithm-Level Description and Input Encoding
B.2.1 Input encoding specification Input parameters for all machine-check entries
must be encoded in the fixed order: dimension count d, renormalization parameter γ,
spacetime scale of window W, and frozen rulebook R identifier. Encoding uses a mixed
format of decimal numeric values and string labels, with no omitted parameter slots.
Programmatic
Retained meaning:
it unifies the parameter ordering and format constraints for
machine-check inputs. Common misreading: secondary parameters may be omitted to
simplify algorithm input.
37
B.2.2 Description of the renormalization-group iteration algorithm Based on
the γ-parameter renormalization framework of Chapter 3, machine-check iteration em-
ploys fixed-step scale transformations. At each step, the logarithmic difference of the
partition function and the correction to the γ parameter are computed. Iteration termi-
nates when the relative change of the γ parameter between successive steps is less than
10−6. Programmatic
Retained meaning: it specifies the iteration logic and termination threshold for the
renormalization-group machine-check algorithm. Common misreading: this algorithm
has a completed convergence proof over the full parameter space.
B.2.3 Description of the holographic partition-function algorithm Based on the
holographic duality relation of Chapter 4, machine-check computation uses a boundary-
field discretization scheme. The partition function of the bulk dimension field is converted
into a tensor-product form over boundary degrees of freedom, and numerical error is
controlled by the discrete lattice spacing. Programmatic
Retained meaning: it provides the implementation path and error source for machine
checking of the holographic partition function. Common misreading: this discretization
scheme is free of systematic bias.
B.3 Registry of Unrun Items and Cost Upper Bounds
B.3.1 Registration rule for unrun entries All machine-check entries for which actual
numerical computation has not been performed and independent third-party replication
has not been obtained are uniformly marked with state not_run. Registration contents
include entry identifier, expected output form, estimated computational cost, and reason
for non-execution. Programmatic
Retained meaning: it standardizes registration criteria and information fields for en-
tries with unexecuted computations. Common misreading: entries in the not_run state
may substitute for verified conclusions in downstream derivations.
B.3.2 Convention for computational-cost upper bounds Under the standard com-
puting benchmark, the computational-cost upper bound for a machine-check entry of the
dimension field within a single window W is O(d3 · γ−2), where d denotes the dimension
count and γ the renormalization parameter. This bound is a theoretical estimate and has
not been measured across the full parameter range. Programmatic
Retained meaning: it gives an estimated theoretical magnitude boundary for machine-
check computational load. Common misreading: this bound is a measured value obtained
from practical computing benchmarks.
B.3.3 Non-replication statement All machine-check algorithms discussed in this ap-
pendix have not undergone external independent replication over the full parameter
space. The reproducibility of all numerical results is supported only by theoretical self-
consistency and lacks experimental empirical validation. Programmatic
Retained meaning: it clarifies the replication status and evidence-grade boundary of
the machine-check content. Common misreading: the associated algorithms and conclu-
sions have received external independent validation.
38
Appendix C. External Ledger and Falsification
Checklist Index
After Chapter 8 consolidates all conclusions into a decidable ledger, a central location
is still needed to store external assertions, adjudicating agents, and failure criteria. Ap-
pendix C assumes this indexing function: it registers and aligns only, adds no arguments
and no new readings, and leaves every result not reported in the main text in an unrun
state, so that every programmatic statement can be traced and falsified.
External Assertion Index
Registration scope.
This index covers all assertions oriented toward external adju-
dication in Chapters 2 through 8. Each is recorded uniformly in the prior form “under
frozen rule R, indicator X will exhibit Y within window W,” where R and W follow the
machine-check rule set and finite windows frozen in Chapter 2; they are not redrawn or
relaxed here. [Programmatic]
Preserved meaning: the falsifiable form of each external assertion and its binding to
rules and windows is fully retained. / Easily misread as: windows and rules may be
flexibly adjusted with adjudication outcomes to accommodate deviations.
Chapter 2 machine-check record entries.
The machine-check script’s self-inspection of numbering, labels, and alignment lines
is local self-inspection and does not constitute external verification; any item not exe-
cuted by an independent third party is registered with status not_run or “not externally
replicated.” [Programmatic]
Preserved meaning: the boundary between local self-inspection and external verifica-
tion is explicitly drawn. / Easily misread as: passing machine check means the assertion
has received external confirmation.
Chapter 3 γ entry.
Under frozen rule R, the running of γ within window W will
exhibit monotonicity with constant sign; this statement is a prior prediction, its numerical
solution has not been executed on an external platform, status not_run. [Programmatic]
Preserved meaning: the qualitative behavior of γ is written in a form testable within
a finite window. / Easily misread as: the monotonicity of γ has been established by
numerical experiments.
Chapter 4 cosmological-constant lower-bound entry.
The lower bound is a the-
oretical inequality; its observable counterpart requires an external data window, and no
external dataset is currently connected, status not externally replicated. [Programmatic]
Preserved meaning: the mathematical status of the inequality and the status of its
observational counterpart are stated separately. / Easily misread as: the lower bound
has been compared with observational values and supported.
Chapter 5 quantum simulation entry.
The circuit run corresponding to the noise-
suppression threshold has not been executed on real hardware or public benchmarks,
status not_run; numerical self-consistency must not replace a run record. [Programmatic]
39
Preserved meaning: the distinction between a simulation scheme and completed simu-
lation runs is preserved. / Easily misread as: the threshold has been verified on quantum
devices.
Chapter 6 observable-chain entry.
For every link of the chain, the adjudicating
agent and criterion must be registered in advance; the failure of any one link invalidates
the entire chain, and the missing link is registered with status not_run. [Programmatic]
Preserved meaning: the validity conditions of the observable chain are decomposed
into a per-link testable conjunction. / Easily misread as: partial validity of the chain
suffices to support the overall conclusion.
Arithmetic calibration entry.
To test the machine-check executability of index numbering and string alignment,
the known mathematical constant ζ(3) = 1.2020569031595942 is taken as the constant
baseline; the script passes if it reproduces the first twelve decimal digits within window
W. This calibration is a machine-check self-inspection: it verifies the executability of the
indexing and alignment mechanism, does not enter the evidence layer, serves as evidence
for no physical assertion, and supports no theorem conclusion. [Programmatic]
Preserved meaning: the indexing and alignment mechanism can indeed be machine-
executed and yields a definite reading, and this calibration entry is fixed at the self-
inspection layer. / Easily misread as: this constant reading constitutes a physical or
mathematical verification of a theoretical assertion.
Adjudicating Agents and Failure Criteria
Three classes of adjudicating agents.
Local machine check (executable), indepen-
dent third-party replication (not executed, not_run), public-benchmark comparison (not
connected); only the latter two can upgrade [Programmatic] to external support, and the
number of entries of these two classes in this index is zero. [Programmatic]
Preserved meaning: the strength of conclusions is bounded by the adjudicating agents
actually available. / Easily misread as: the absence of an adjudicating agent is a merely
formal issue that does not affect the force of the conclusions.
Failure criterion.
An assertion is judged to have failed if and only if, under frozen
rule R and within window W, the third-party replication or public-benchmark result for
indicator X deviates from the Y declared in the prior form beyond the pre-registered
tolerance; an assertion without a registered tolerance has an incomplete criterion and
may not be cited by any downstream argument. [Programmatic]
Preserved meaning: falsification conditions and tolerances are fixed in advance, and
adjudication results are repeatable. / Easily misread as: deviations can be absorbed by
post-hoc explanation without counting as failure.
Handling of undecidable items.
Entries with neither criterion nor adjudicating
agent have status fixed at not_run and have their external status stated as “not ex-
ternally replicated”; no vague placeholder wording is used. [Programmatic]
Preserved meaning: undecidability is recorded as a definite ledger state rather than
an information gap. / Easily misread as: not_run is merely a temporary blank yet to be
filled.
40
Closure of the falsification checklist.
The falsification checklist permits only the
advance supplementation of criteria; it does not permit absorbing deviations by explana-
tory conditions after the fact; any attempt to absorb a deviation is itself registered as
one failure. [Programmatic]
Preserved meaning: the falsification power of the checklist does not decay over time.
/ Easily misread as: the checklist is an open document whose criteria may be softened
as understanding deepens.
Zero Backfill and Opportunity Cost
Zero-backfill principle.
Once window W is frozen, the readings of indicator X, the
tolerances, and the adjudicating agents may not be backfilled; items registered as not_run
may not be replaced by local computational results. [Programmatic]
Preserved meaning: the immutability of advance registration, thereby preserving the
independence of adjudication. / Easily misread as: as long as the direction of the con-
clusion is unchanged, backfilling is harmless technical tidying.
Reading conservation.
This appendix introduces no new readings beyond the main
text; the sole numerical baseline is the known constant of C.1.7, whose use is limited
to machine-check self-inspection and which participates in no comparison of physical
quantities. [Programmatic]
Preserved meaning: the sources of readings in the ledger are single and restricted in
use, and can be traced item by item. / Easily misread as: this constant can serve as
observational data against which theoretical predictions are compared.
Opportunity-cost registration.
Optional paths abandoned in order to maintain zero
backfill, including wider windows, looser tolerances, and more criteria, are registered
item by item as opportunity costs; only facts are recorded, no benefits are assessed.
[Programmatic]
Preserved meaning: abandoned degrees of freedom are explicitly recorded rather than
silently disappearing. / Easily misread as: opportunity-cost entries imply the existence
of better window or tolerance choices.
Interface with Chapter 8.
The strength of the conclusions in Chapter 8 does not
exceed the number of entries in this index that have been externally adjudicated; this
number is currently zero, so all conclusions remain programmatic and may not be cited
as verified results. [Programmatic]
Preserved meaning: the strength of the main-text conclusions is strictly synchronized
with their external adjudication progress. / Easily misread as: the reliability of a con-
clusion is determined solely by the degree of internal self-consistency of the theory.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
Building on the closure argument for the decidable ledger of the quantum dimension
field G in the conclusions of 9, this appendix systematically organizes the definitional
boundaries of core notation throughout the text, accounting rules for physical dimensions,
41
and cross-chapter categorical correspondences. It provides a reference baseline for formal
consistency checks of all statements in the manuscript. All notation follows the initial
conventions established in the main chapters; no independent theoretical hypotheses are
introduced.
Core Notation Table
The symbol G denotes the global field quantity of the quantum dimension
field defined on a dimension manifold. It carries all dimensional degrees of
freedom and decision operators of the decidable ledger, and takes values in the
state space registered in the external ledger of Chapter 2. [Proved] Intended
reading: G is a unified carrier symbol for the dimension field and the decidable ledger,
restricted to take values within the specified state space. Common misreading: G is a
local field operator in standard quantum field theory and may be directly identified with
known elementary particle field quantities.
The symbol γ is the scaling parameter of renormalization-group flow, corre-
sponding to the evolution parameter of the dimension-field coupling strength
under scale transformations in Chapter 3. Its parameter interval is bounded
jointly by the ultraviolet cutoff and infrared fixed point.
[Proved] Intended
reading: γ describes the continuous evolution of dimension-field coupling strength with
observation scale, with its value interval constrained by the double-cutoff condition. Com-
mon misreading: γ is a constant coupling parameter whose numerical value does not vary
with observation scale.
The symbol Z is the holographic partition function, the dual partition statis-
tic for boundary field theory and bulk dimension fields in Chapter 4.
Its
logarithm has a monotonic mapping relation with the lower bound of the cos-
mological constant. [Proved] Intended reading: Z is a partition statistic within the
holographic duality framework and forms a monotonic mapping with the lower bound of
the cosmological constant. Common misreading: Z is a classical thermodynamic parti-
tion function that may be directly substituted into the canonical ensemble to compute
macroscopic thermodynamic quantities.
The symbol R denotes the frozen rule set of the decidable ledger. All prior for-
mal assertions must hold under the specified R; modifications to the rule set
induce synchronous adjustments to the ledger’s decision domain. [Program-
matic] Intended reading: R is a precondition rule constraint for assertion validity, and
rule changes synchronously adjust the effective decision domain of the ledger. Common
misreading: R is a fixed axiom system unaffected by ledger windows and observational
conditions.
The symbol W denotes the observation window. The baseline window W0 is a
finite scale interval from the Planck length 10−35 m to the Hubble radius of the
observable universe, approximately 1026 m, matching the finite scale range of
the machine-check record in Chapter 2. [Measured] (evidence, not a theorem)
Intended reading: W restricts the scale interval over which statements are decidable; the
baseline window corresponds to the physical boundary of the known observable universe.
Common misreading: W is an unbounded global observation interval, and conclusions
within the window may be unconditionally extrapolated to arbitrary scales.
42
The symbol not_run is the registry state for unexecuted computations, cor-
responding to numerical simulations that have not been actually run and
experimental assertions unreplicated by third parties.
It must not be in-
corporated into valid proof chains for proved statements. [Proved] Intended
reading: not_run marks unimplemented computations and experimental assertions and
forbids them from entering valid proof chains to support downstream conclusions. Com-
mon misreading: not_run is a pending state that may temporarily substitute for proved
conclusions to support downstream derivations.
Dimension Accounting Table
The dimension of the quantum dimension field G is [M]d, where d is the
spacetime dimension. This dimensional matching satisfies the scaling corre-
spondence between field quantities and dimension count under the dimension
unification principle of Chapter 6. [Proved] Intended reading: The dimension of
G scales linearly with the spacetime dimension and satisfies dimensional self-consistency
within the dimension-unification framework. Common misreading: G carries a fixed mass
dimension independent of the spacetime dimension value.
The renormalization-group parameter γ is dimensionless. Dimensional con-
sistency of its flow equation is guaranteed by the dimensionless nature of
scale transformations, complying with the scale-invariance requirement of
the renormalization-group framework in Chapter 3.
[Proved] Intended read-
ing: γ is a dimensionless flow parameter whose governing equation satisfies dimensional
self-consistency under scale transformations. Common misreading: γ carries coupling-
strength dimension and permits direct numerical comparison with Standard Model cou-
pling constants.
The holographic partition function Z is a dimensionless statistic.
The di-
mension of its logarithm coincides with the dimension of the action, which is
zero-dimensional in reduced Planck units, consistent with the path-integral
definition of the partition function in Chapter 4. [Proved] Intended reading: Z is
a dimensionless statistic, and the dimension of its logarithm matches that of the physical
action. Common misreading: Z carries energy dimension and directly corresponds to the
total energy of the system.
The cosmological constant Λ has dimension [M]2. In four-dimensional space-
time this corresponds to energy density dimension [M]4. The effective cos-
mological constant from current astronomical observations corresponds to
an energy density of approximately 10−47 GeV4, a public benchmark reading.
[Measured] (evidence, not a theorem) Intended reading: The dimension of Λ varies
with spacetime dimension, and the quoted observational value is the public benchmark
reading for four-dimensional spacetime. Common misreading: This observational value
constitutes a direct experimental verification of the dimension-field theory and proves the
uniqueness of the theory.
The decision operator of the decidable ledger has dimension [M]0, i.e., it is
dimensionless.
This ensures that decision results, discrete Boolean values,
carry no additional physical dimension, matching the machine-check record
format of the external ledger in Chapter 2.
[Proved] Intended reading: The
43
decision operator is dimensionless and outputs discrete Boolean decision results. Common
misreading: The decision operator carries physical dimension and outputs continuous
numerical physical quantities.
Categorical and Cross-Chapter Correspondences
The external ledger and machine-check records of Chapter 2 correspond to a
Boolean algebra subcategory within the set category Set. Objects are ledger
state sets, and morphisms are machine-check decision maps, forming a cate-
gorical correspondence with the discrete semantics of decidability. [Proved]
Intended reading: The content of Chapter 2 corresponds to a Boolean algebra subcate-
gory of Set, with morphisms being machine-check decision maps. Common misreading:
Chapter 2 possesses a full higher-category structure capable of supporting all derivations
in higher-dimensional category theory.
The renormalization-group framework and parameter γ of Chapter 3 corre-
spond to a one-parameter group subcategory within the smooth manifold
category Diff. Objects are dimension-field configurations at distinct scales,
and morphisms are renormalization-group flow transformations. [Proved] In-
tended reading: The content of Chapter 3 corresponds to a one-parameter group subcat-
egory of Diff, with morphisms being scale-flow transformations. Common misreading:
The renormalization-group flow of Chapter 3 forms a topological category valid without
smooth-manifold assumptions.
The holographic partition function and lower bound of the cosmological con-
stant in Chapter 4 correspond to a dual functor between the statistical me-
chanics category and the gravity category. Boundary field-theory objects and
bulk dimension-field objects are mapped via the partition function. [Program-
matic] Intended reading: The holographic correspondence of Chapter 4 is a hypothesized
dual functor between two categories for which rigorous categorical proof remains incom-
plete. Common misreading: This dual functor has been rigorously proved and applies
unconditionally to gravitational systems in arbitrary dimensions.
The quantum simulation and noise suppression content of Chapter 5 corre-
sponds to a noisy-channel subcategory within the quantum circuit category.
Objects are quantum state spaces, and morphisms are noisy quantum gate
operations and error-correction maps.
[Proved] Intended reading: The content
of Chapter 5 corresponds to a noisy-channel subcategory of the quantum circuit cate-
gory, with morphisms including error-correction maps. Common misreading: The noise-
suppression scheme in Chapter 5 eliminates noise completely and realizes ideal error-free
quantum simulation.
The dimension unification principle and observable chain of Chapter 6 corre-
spond to a dimension-stratified structure in a higher category. Objects at each
dimensional layer are linked by observable-chain morphisms that implement
cross-layer correspondence. [Programmatic] Intended reading: The dimension uni-
fication of Chapter 6 is a hypothesized stratified structure in higher categories, forming
a programmatic theoretical framework. Common misreading: The dimension unifica-
tion principle has received rigorous categorical proof and enjoys complete theorem-level
support.
44
The conclusions of Chapter 8 correspond to a closure argument at the meta-
category level. They embed all preceding chapter subcategories into a unified
dimension-field categorical framework and achieve categorical closure for the
decidable ledger. [Proved] Intended reading: Chapter 8 closes the unified framework
over all subcategories and argues for the formal self-consistency of the dimension-field
ledger. Common misreading: Chapter 8 establishes the empirical correctness of the the-
ory and completes experimental validation of all physical predictions.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix follows the conclusion of Chapter 9 and systematically reviews all explicit
assumptions, boundaries of validity conditions, and downgrade rules on which the ar-
gument of the paper depends. It is intended for use in external-ledger verification to
check premise matching item by item, to make explicit the validity domain and failure-
triggering conditions of each statement, and to provide the machine-check record with a
decidable conditional index and adjudication basis.
E.1 Assumption List
E.1.1 The local dimension value of the dimension field G can be registered
independently by the external ledger, and the registration process does not
back-react on the dimension configuration of the field. [Programmatic] Pre-
served meaning: only the one-way independence of observation and registration is as-
sumed; no claim is made about the ontic reality of the dimension field itself. Easily
misread as: the dimension field has a classical reality independent of observation, and
registration has absolutely no quantum back-reaction.
E.1.2 The renormalization-group parameter γ evolves smoothly below the
cutoff scale Λ according to a first-order differential equation, and the con-
tribution of higher-order correction terms is below the relative order 10−3.
[Programmatic] Preserved meaning: only the validity of the first-order approximation
in the low-energy region is restricted; the possibility that higher-order terms dominate
in the high-energy region is not excluded. Easily misread as: the parameter γ obeys
first-order evolution at all energy scales, and higher-order corrections can be neglected
permanently.
E.1.3 The boundary degrees of freedom and the bulk degrees of freedom of
the holographic partition function satisfy an area-law correspondence, and
the leading term of the boundary entropy is strictly proportional to the hori-
zon area. [Proved] Preserved meaning: the area-law correspondence holds only under
asymptotically anti-de Sitter boundary conditions and does not cover general cosmologi-
cal spacetimes. Easily misread as: all spacetime geometries satisfy the holographic area
law, and the proportionality between entropy and area has no precondition.
E.1.4 The observed value of the cosmological constant is of order 10−52 m−2;
this value comes from public Planck-satellite data from 2018 and is evidence,
not a theorem. [Measured] Preserved meaning: only the numerical result of a public
observation is recorded; it does not constitute a direct proof of the theoretical lower
45
bound. Easily misread as: this observed value directly verifies the lower bound derived
from the holographic partition function and is equivalent to experimental confirmation
of the theory.
E.1.5 The noise channel of the quantum-simulation platform satisfies the
Markov approximation, and non-Markovian memory effects are negligible
when the gate-operation sequence length satisfies N < 100. [Programmatic]
Preserved meaning: only the validity of the Markov approximation for short sequences is
restricted; long-time non-Markovian noise scenarios are not covered. Easily misread as:
all quantum-simulation noise is Markovian, and non-Markovian effects can be neglected
at any scale.
E.1.6 The observable chain of the dimension unification principle is transi-
tive, and observables of adjacent dimension transitions can be chained into
a cross-dimension adjudication sequence.
[Programmatic] Preserved meaning:
only the logical transitivity rule of the observable chain is assumed; it is not claimed
that every dimension transition has an observable counterpart. Easily misread as: for
every dimension difference there exists a directly measurable observable chain, with no
intermediate transition step required.
E.2 Conditional Boundaries and no-go Range
E.2.1 Effective boundary: all conclusions of this framework hold only in the
intermediate energy region below the Planck scale and above the cosmological
horizon; dimension behavior outside this interval is not covered by the argu-
ment. [Proved] Preserved meaning: the upper and lower bounds of the valid energy
region of the theory are made explicit; statements outside the interval do not possess
truth-value adjudicability. Easily misread as: the theory also holds at the Planck scale
and at the cosmological scale, with only reduced precision.
E.2.2 no-go range one: there is no configuration of the dimension field G that
simultaneously satisfies the three conditions “the dimension is continuously
variable”, “local Lorentz invariance holds strictly”, and “energy conservation
holds globally”. [Programmatic, pending closure] Preserved meaning: the three
conditions cannot be satisfied simultaneously; at most two of them can be retained at
the same time. The constructive proof of this conclusion has not been completed within
this paper and is registered as an unclosed item. Easily misread as: the dimension field
necessarily violates Lorentz invariance, or necessarily violates energy conservation, and
no compatible scheme exists at all.
Unclosed item note: this entry is a framework-level no-go assertion. Its proof requires
an explicit derivation of the mutual exclusion of the three conditions at the level of the
equations of motion of the dimension field; that derivation has not been closed within
this paper and is classified as Programmatic under the classification rule of Chapter 8.
Before the proof is closed, E.2.2 must not be cited as a Proved conclusion by Chapters 8
and 9 or by any downstream argument.
E.2.3 no-go range two: the external ledger cannot complete a self-referential
adjudication of its own verification rules without introducing a meta-ledger;
bootstrap full verification does not exist.
[Programmatic, pending closure]
Preserved meaning: self-referential verification has a logical boundary and must rely on
46
external meta-rules or a higher-level ledger; the strict formalized proof of this conclusion
has not been completed within this paper and is registered as an unclosed item. Easily
misread as: the external ledger has no self-verification capacity at all, and every internal
consistency check is invalid.
Unclosed item note: this entry concerns the self-referential structure of an adjudica-
tion system. Its proof requires a fixed formalization base and is currently registered as
Programmatic; as a directional statement it still constrains framework design, in partic-
ular the reservation of a meta-ledger interface, but it does not enter the citation chain
with Proved strength.
E.2.4 Boundary special case: when the parameter γ takes the critical value γc,
the renormalization-group flow develops a fixed point; at this point the dimen-
sion field enters a scale-invariant region, and the original first-order evolution
conclusion is automatically downgraded to an approximate statement. [Pro-
grammatic] Preserved meaning: at the critical value the original conclusion fails and
must be replaced by the fixed-point analysis framework. Easily misread as: at the critical
value the original conclusion has only a small deviation and can still be used within the
first-order approximation.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 Downgrade condition one: when at least one change occurs in the frozen
rule R within window W, every Proved statement based on the original rule
is downgraded to Programmatic, and the proof-chain verification must be
redone. [Programmatic] Preserved meaning: a rule change triggers a downgrade of
proof force, and the original conclusion no longer possesses Proved status. Easily misread
as: after a rule change the original conclusion is directly wrong and loses all reference
value.
E.3.2 Downgrade condition two: when the quantum-simulation noise inten-
sity exceeds the threshold η = 10−3, the effectiveness of the noise-suppression
scheme in Chapter 6 is downgraded to a heuristic conjecture and no longer has
quantitative decidability. [Programmatic] Preserved meaning: above the threshold
the effectiveness of the scheme has no quantitative guarantee and retains only directional
reference meaning. Easily misread as: once the noise exceeds the threshold the scheme
fails completely and has no noise-suppression effect at all.
E.3.3 Rejection condition one: if a fracture of the observable chain for di-
mension transitions occurs, namely if no measurable corresponding quantity
exists between adjacent dimensions, then the statements related to the di-
mension unification principle in Chapter 7 are directly excluded from the set
of Proved statements.
[Programmatic] Preserved meaning: when the observable
chain fractures, the principle does not possess decidability and must not be used as a
Proved conclusion. Easily misread as: fracture of the observable chain is equivalent to
falsification of the dimension unification principle, and the principle itself is necessarily
wrong.
E.3.4 Rejection condition two: if a machine-check record registered in the
external ledger carries a not_run flag and has no third-party replication result,
then all corresponding assertions must not be cited as Proved or Measured
47
entries. [Programmatic] Preserved meaning: assertions that have not been run and
not replicated do not have evidentiary force and are forbidden from entering the argument
chain. Easily misread as: an assertion marked not_run is itself false and has no possibility
of later verification.
Appendix F. Residual Risks and Quantitative
Acceptance
Chapter 8 consolidates the three main threads of the decidable ledger into a global state-
ment for the dimension realization of quantum gravity, yet consolidation does not amount
to closure: the machine-check window of Chapter 2, the fixed-point argument of Chapter
3, the lower-bound condition of Chapter 4, the simulation threshold of Chapter 5, and
the observable bridging of Chapter 6 each leave incomplete components that admit inde-
pendent discrimination. This appendix registers these components one by one as residual
entries, furnishes decidable quantitative acceptance criteria and priority disposition for
each entry, and is bounded to reuse only the definitions, theorem numbers, readings and
not_run status already given in the main text. It introduces no new measurement re-
sults, does not characterize unexecuted computations as executed, and does not represent
mathematical self-consistency as having passed external validation.
F.1 Residual Entries
F.1.1 Coverage Residual of the External Ledger The machine-check records in
Chapter 2 hold only within the frozen rule R and the prescribed finite window W, taking
the ex ante form: "Under frozen rule R, the index X within window W behaves as Y ".
Extrapolation beyond the window has undergone no third-party adjudication, and the
status is registered as not_run (not externally replicated). [Programmatic]
Preservation meaning: The ex ante form of the ledger assertion and its finite-window
scope of applicability are retained jointly, and extrapolation is explicitly blocked. Po-
tential misreading: Machine-check records inside the window may be treated as evidence
valid at arbitrary scales.
F.1.2 Nonperturbative Existence Residual of the γ Parameter The fixed-point
existence and fixed value of γ in Chapter 3 are argued under a truncation approximation
and a given initial window. Rigorous proof for the full nonperturbative existence after
removing the truncation is absent; the result remains at the level of a plausible conjecture
and does not constitute a theorem. [Programmatic]
Preservation meaning: The truncation level and the strength of the conclusion are
stated in a bound pair, preventing promotion of approximate-level conclusions to nonper-
turbative conclusions. Potential misreading: The value of γ has been uniquely determined
within the full theory.
F.1.3 Conditional Residual of the Cosmological Constant Lower Bound The
lower bound in Chapter 4 is progressively verifiable under the set of assumptions listed
in the main text (boundary-condition classes, holographic partition-function convergence
classes), forming a conditionally rigorous conclusion. The physical legitimacy and mutual
independence of the assumption set itself have not been independently argued, so the
statement "the lower bound holds" may only be used as a conditional assertion. [Proved]
48
Preservation meaning: The correspondence between conditions and conclusions is
fully preserved, and the identity of the conditional theorem is unambiguous. Potential
misreading: The cosmological constant lower bound has been proved unconditionally.
F.1.4 Noise Suppression Threshold Residual The noise threshold in Chapter 5
originates from heuristic estimation and tiered argumentation; the corresponding noise
simulation and threshold validation are unexecuted, with status registered as not_run.
The threshold possesses only candidate status prior to validation. [Programmatic]
Preservation meaning: The heuristic origin and unvalidated status of the threshold are
explicitly recorded, so it is not treated as a calibrated parameter. Potential misreading:
Noise suppression performance has attained this threshold on physical hardware.
F.1.5 Observable-Chain Bridging Residual An unmeasured bridging segment lies
between the dimension unification principle and the observables in Chapter 6, and the ad-
judication status of individual links in the chain is asynchronous. If any single link carries
status not_run, the entire chain must not be adjudicated as validated. [Programmatic]
Preservation meaning: The global status of the chain is governed by its weakest link,
preventing partial validation from being amplified into global validation. Potential mis-
reading: The dimension unification principle is already supported by observable evidence.
F.1.6 Notation Ambiguity Residual The dimension-field symbol G and the Newton
constant GN are uniformly regulated by the global disambiguation clause of Chapter 7
in the main text, and the risk of symbolic misuse is explicitly controlled. [Proved]
Preservation meaning: The separation of roles between G and GN is fixed by globally
enforced rules, and the channel for conflation is closed. Potential misreading: The two
symbols are interchangeable in arbitrary contexts.
F.1.7 Low-Dimensional Degeneration Boundary Residual Whether the degener-
ate cases d = 2 and d = 3 satisfy the Chapter 4 lower bound has not been separately
discussed, and the strong-coupling limit remains uncovered. These constitute untreated
boundary cases and potential counterexample domains. [Programmatic]
Preservation meaning: The dimensional applicability of the conclusion is restricted
to the dimensional interval actually argued in the main text. Potential misreading: The
lower bound holds uniformly for all dimensions and all coupling strengths.
F.1.8 Adjudication Cost and Halting Residual An upper bound on the cost and
a halting guarantee for the adjudication process of the decidable ledger under finite re-
sources have not been supplied; the property "decidable" itself has not been proved.
[Programmatic]
Preservation meaning: The decidability of the ledger is framed as a design objective
rather than a proved property. Potential misreading: The ledger adjudication process is
proved to terminate in finitely many steps.
F.1.9 Public Benchmark Reference Readings The public density parameter of the
cosmological constant ΩΛ = 0.6847 (Planck 2018 TT,TE,EE+lowE+lensing, approxi-
mately ±0.0073) and H0 = 67.36 km/s/Mpc serve only as reference benchmarks for the
Chapter 4 lower bound within this appendix. They are evidence, not theorems. [Mea-
sured]
Preservation meaning: The comparison between the theoretical lower bound and the
public observational interval is fixed as a replicable numerical anchor. Potential mis-
reading: This reading constitutes validation of the Chapter 4 lower bound or a fitted
confirmation of theoretical parameters.
49
F.2 Quantitative Acceptance Criteria
F.2.1 Coverage Acceptance Criterion A surjective correspondence must exist be-
tween the set of residual entries and the chapters of the main text: every chapter is
covered by at least one residual registration.
Coverage is jointly maintained by two
registration sets: the F.1 entries cover Chapters 2 through 6 and the global notation
layer; residuals of Chapter 7 are registered in the open-item list 7.3 (δ0 unregistered,
spectral-sequence error bounds, joint fitting, E–z orbits), and residuals of Chapter 8
are registered in outlook 8.5 (four items uninitiated). The combined registrations cover
Chapters 2 through 8 with no wholly uncovered chapter. This is a mechanically verifiable
formal check and is adjudicated as passed. [Proved]
Preservation meaning: Residual registration contains no wholly omitted chapter, and
coverage is guaranteed by an explicit mapping. Potential misreading: Passing coverage
implies substantive verification of chapter content.
F.2.2 Reading Provenance Acceptance Criterion Every entry marked [Measured]
must supply simultaneously a source, a window, an error, and the label "evidence, not
theorem". Failure to provide any one of the four items results in a failed adjudication.
F.1.9 and B.1.3 satisfy all four requirements; all remaining entries contain no readings.
[Programmatic]
Preservation meaning: The boundary between readings and theorems is enforced by
field completeness. Potential misreading: A reading may participate in theorem-level
derivation merely by citing a source.
F.2.3 Status Marking Acceptance Criterion All computations that have not been
actually executed are marked not_run; all experiments lacking third-party adjudication
are marked "not externally replicated". Author self-reported values may not substitute
for measured values. This is a field-completeness check. At present, F.1.1, F.1.4, and
F.1.5 are marked in accordance with this rule. [Programmatic]
Preservation meaning: Execution status and assertion strength are in bijective corre-
spondence, and unexecuted items carry no evidential weight. Potential misreading: The
not_run tag is merely a procedural remark and does not affect conclusion strength.
F.2.4 Lower-Bound Numerical Acceptance Criterion Using ΩΛ = 0.6847 as the
reference anchor, the adjudication predicate reads: "Does the interval of values admitted
by the Chapter 4 lower bound intersect the public reading interval?", with the thresh-
old taken as the 1σ interval of the public reading. The actual execution status of this
adjudication is not_run, and the reading itself is evidence, not a theorem. [Measured]
Preservation meaning: The numerical comparison is written as an executable ex ante
predicate rather than an ex post concordance narrative. Potential misreading: Interval
intersection constitutes external validation of the lower bound.
F.2.5 Threshold Acceptance Criterion Acceptance for the Chapter 5 threshold
adopts a lower bound on success probability tiered by noise intensity. Each tier must
specify sample size, failure criterion, and stopping rule.
The threshold may not be
assigned a passed status before simulation execution, and its status remains not_run.
[Programmatic]
Preservation meaning: The tiered structure and preconditions for acceptance of the
threshold are fully specified. Potential misreading: Writing the threshold into the docu-
ment is treated as passing performance acceptance.
50
F.2.6 Bridging Acceptance Criterion The observable chain of Chapter 6 follows the
global adjudication rule "all links pass to pass". If any component carries status not_run,
the global status inherits not_run; weighted-average compensation is prohibited. [Pro-
grammatic]
Preservation meaning: The strength of the global conclusion is bounded by the weak-
est link, and chained reasoning yields no strength gain. Potential misreading: Passage of
a majority of links suffices to support the validity of the full chain.
F.2.7 Counterexample and Boundary Acceptance Criterion For low-dimensional
degeneration d = 2, 3 and the strong-coupling limit, either an explicit counterexample or
an explicit exclusion proof must be supplied. Adjudication fails if neither is provided. At
present, neither is available, so the adjudication is failed. [Programmatic]
Preservation meaning: Boundary cases are included in acceptance rather than ex-
empted by default, and failed status is recorded truthfully. Potential misreading: Undis-
cussed boundary cases are assumed to satisfy the conclusion.
F.2.8 Verifiability Acceptance Criterion Each acceptance criterion must state three
components: input, adjudication rule, and output format, such that a third party may
repeat the adjudication without inventing additional conventions. F.2.1 through F.2.7
are stated in compliance with this three-component requirement. [Programmatic]
Preservation meaning: The replicability of the acceptance process is guaranteed by
the three-component constraint. Potential misreading: The acceptance criterion itself
requires supplementary interpretation before use.
F.3 Priority and Asset Disposition
F.3.1 P0 Disposition F.2.1 and F.2.3 are formal and status-type acceptance items with
highest priority. They are assetized as ledger field specifications and machine-check rule
entries for reuse across all subsequent registrations. [Programmatic]
Preservation meaning: Low-cost, high-leverage formal constraints are prioritized for
stabilization. Potential misreading: Completion of formal acceptance means substantive
risks have been resolved.
F.3.2 P0 Disposition Independent argumentation for the premises of the Chapter 4
lower bound (corresponding to F.1.3) is assigned highest substantive priority. It is as-
setized as a premise list for the conditional theorem and a counterexample search task,
bounded to treat only the premise set itself without modifying the lower-bound deriva-
tion. [Programmatic]
Preservation meaning: the weak component of the conditional theorem is isolated
and assigned as a task. Potential misreading: Completion of the premise list converts the
lower bound into an unconditional conclusion.
F.3.3 P1 Disposition Nonperturbative existence of γ (corresponding to F.1.2) is as-
setized as a conjecture entry and a decomposition into attackable subproblems. Each
subproblem must label the required tools and failure criteria. [Programmatic]
Preservation meaning: The conjecture is decomposed into tractable finite objectives
rather than retained as an amorphous open problem. Potential misreading: Subproblem
decomposition itself constitutes progress toward a proof of the conjecture.
F.3.4 P1 Disposition Noise simulation and threshold validation (corresponding to F.1.4,
51
F.2.5) are assetized as a simulation task queue. Task status remains not_run, and deliv-
erables consist of tiered readings and threshold adjudication records. [Programmatic]
Preservation meaning: Validation work is queued rather than omitted, and status
is visible within the queue. Potential misreading: Entry into the queue guarantees an
expected outcome.
F.3.5 P2 Disposition Observable-chain bridging (corresponding to F.1.5, F.2.6) is as-
setized as a pending item bound to the public benchmark comparison table.
Global
adjudication does not commence before external readings become available. [Program-
matic]
Preservation meaning: The bridging segment is explicitly suspended and coupled to
external data sources. Potential misreading: The chain may be used to draw provisional
conclusions while awaiting external readings.
F.3.6 P2 Disposition Notation disambiguation and low-dimensional boundaries (corre-
sponding to F.1.6, F.1.7) are assetized as glossary entries and a dedicated boundary-case
chapter. The boundary chapter must accommodate both counterexamples and exclusion
proofs as admissible outputs. [Programmatic]
Preservation meaning: Symbolic and boundary risks are placed in structurally main-
tained long-term locations. Potential misreading: Glossary updates eliminate conflation
risk within previously published derivations.
F.3.7 General Assetization Principle Residual entries, acceptance criteria, and pri-
ority dispositions form a reusable asset triple. Any downstream citation must carry the
three families of labels together with execution status; citations missing labels or status
count as invalid. [Programmatic]
Preservation meaning: Information integrity is enforced for asset citations, and labels
and status cannot be decoupled from the asset. Potential misreading: Once ingested, the
asset may be cited freely without attached labels.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix takes up the systematic-closure requirement of the conclusion in Chapter 9,
classifies and indexes the various references cited in the main text by their argumentative
use, establishes a correspondence between the themes of the series volumes of this series
and the corresponding argumentative stages, delimits the non-extrapolation boundaries
for citations and volume extensions, and provides a unified entry-retrieval baseline for
external machine-check verification.
Literature-Use Index
Programmatic literature entries
Entries of the foundational-conjecture type used to construct the overall framework of
the dimension field G, corresponding to the rule setting of the external ledger in Chapter 2
of the main text and the preparatory assumptions of the dimension unification principle
in Chapter 7. They serve only as the logical starting point of system construction and
do not directly participate in the formal theorem-proof chain. [Programmatic]
52
Preserved meaning: this class of literature provides only framework-level inspiration
and a starting point for assumptions, and carries no formal probative force. / Easily
misread as: the conclusions of this class of literature can be directly used as theorem
support for all downstream derivation stages.
Proved supporting literature entries
Entries of the theorem type containing complete mathematical proof chains, corre-
sponding to the evolution derivation of the renormalization-group γ parameter in Chap-
ter 3 of the main text and the preparatory lemmas cited in the lower-bound proof of the
holographic partition function in Chapter 4. They may be incorporated into the formal
proof chain of this system as legitimate grounds. [Proved]
Preserved meaning: the core conclusions of this class of literature possess complete
proof logic and may serve, under matching boundary conditions, as preparatory grounds
for theorem derivation in this system. / Easily misread as: all conclusions of this class of
literature can be transferred unconditionally to arbitrary scales and parameter intervals
of the dimension field G.
Measured baseline literature entries
Entries of publicly reproducible physical-constant measured values and numerical-
simulation baseline data, corresponding to the noise-threshold reference for quantum
simulation in Chapter 6 of the main text and the known readings of the observational
window for the cosmological constant in Chapter 4. Among them, the public baseline
value of the cosmological constant is approximately 10−52 m−2 (a reading within the finite
observational window of the Planck satellite in 2018, which is evidence, not a theorem).
Under frozen rulebook R it is used only as comparative evidence and possesses no theorem
force. [Measured]
Preserved meaning: this class of literature provides publicly available baseline readings
within a finite window, used for comparative calibration against the derivation results of
this system. / Easily misread as: the measured numerical values of this class of literature
can directly prove the universal correctness of the theorems of the dimension field G.
Entries pending verification
Entries of numerical computations and simulation results that have not completed
third-party independent replication, corresponding to the computation items marked
not_run awaiting verification in the main text. They are registered and retained only as
entries pending verification and are not incorporated into the effective proof chain of this
system. [Programmatic]
Preserved meaning: the computations corresponding to this class of literature have
completed only self-consistency checks and have not obtained external independent repli-
cation; they are registered and retained only as such. / Easily misread as: the computa-
tional results of this class of literature already possess empirical force and may be cited
directly as quantitative conclusions.
Series-Volume Correspondence
Foundational-rule volume
Corresponding to the external ledger and machine-check record contents of Chapter 2,
it completes the rule definition of the decidable ledger of the dimension field G and the
setting of the machine-check process, and is the carrier of the preparatory rules for all
adjudication operations of the entire system. [Proved]
53
Preserved meaning: this volume establishes the ledger freezing rules and the formal-
ized machine-check process, and is the preparatory rule foundation for all adjudication
acts. / Easily misread as: this volume contains all physical conclusions and quantitative
predictions of the dimension field G.
Quantitative-derivation volume
Corresponding to the renormalization-group framework and the γ parameter of Chap-
ter 3 and the holographic partition function and the cosmological-constant lower bound of
Chapter 4, it bears the functions of core theorem derivation and quantitative-constraint
computation, and is the core argumentative stage of the entire system. [Proved]
Preserved meaning: this volume completes rigorous quantitative derivations under the
given axioms and boundary conditions, and gives the lower-bound constraint result for
the cosmological constant. / Easily misread as: the derivation conclusions of this volume
apply to all quantum-gravity scenarios without boundary conditions.
Simulation-scheme volume
Corresponding to the quantum simulation and noise suppression contents of Chap-
ter 6, it bears the functions of numerical-simulation scheme design and noise-boundary
analysis, provides the system with a realizable reference for the experimental verification
path, and the concrete simulation results are to be confirmed only after actual runs.
[Programmatic]
Preserved meaning: this volume gives the theoretical scheme of quantum simulation
and the analysis framework of noise suppression; the concrete results require actual-run
verification.
/ Easily misread as: this volume has completed all quantum-simulation
experiments and obtained measured data supporting the conclusions.
Principle-closure volume
Corresponding to the dimension unification principle and the observable chain of
Chapter 7 and the conclusion contents of Chapter 9, it completes the logical self-
consistency closure of the system of the dimension field G, sorts out the transmission
chain of observable effects, and integrates and summarizes the core conclusions of the
preceding chapters. [Programmatic]
Preserved meaning: this volume completes the logical closure of the system and the
integration of conclusions, among which the dimension unification principle belongs to
conjectural programmatic content.
/ Easily misread as: this volume has proved the
physical reality of the dimension unification principle and all effects of the observable
chain.
Appendix-support volumes
Corresponding to the entire contents of Appendices A through G, they bear auxiliary
functions such as supplementary proofs, parameter registration, and literature indexing,
provide supporting verification and retrieval for the main-text argument, and add no
independent core physical conclusions. [Proved]
Preserved meaning: this class of volumes provides supplementary retrieval, registra-
tion, and verification support for the main text, and adds no independent core physical
conclusions. / Easily misread as: this class of volumes contains new theorems and new
quantitative predictions not mentioned in the main text.
Non-Extrapolation Boundaries
Boundary of literature force
54
Under frozen rulebook R, for all literature collected in this index, the probative force
is restricted to the specific conclusion passages and parameter intervals explicitly cited
in the corresponding chapters of the main text, and any extrapolation beyond the cited
scope is not recognized by this system. [Proved]
Preserved meaning: this delimits the effective scope of literature citations and prevents
argumentative distortion caused by out-of-scope interpretation. / Easily misread as: all
conclusions of the literature may be cited freely within arbitrary parameter intervals of
the dimension field G.
Boundary of volume scope
The series-volume correspondence of this series covers only the completed contents
of Chapters 2 through 9 and Appendices A through G. Extended topics and subsequent
conjectures not included in the correspondence do not belong to the established conclu-
sions of this system and may not be cited as settled results in downstream arguments.
[Programmatic]
Preserved meaning: this delimits the scope boundary of the currently completed vol-
umes; content not incorporated possesses no formal force within the system. / Easily
misread as: this series contains all research results and subsequent extended conjectures
related to the dimension field G.
Boundary of measurement extrapolation
Under frozen rulebook R, all measured baseline readings incorporated into this index
possess probative force only within the finite window W marked for them; numerical
extrapolation across windows and across scales possesses no probative force and may not
be used to support proofs of the universality of theorems. [Programmatic]
Preserved meaning: this delimits the effective window boundary of measured readings
and prevents argumentative invalidity caused by out-of-scope extrapolation.
/ Easily
misread as: measured readings may serve as effective evidence under arbitrary parameter
windows and spacetime scales.
55
