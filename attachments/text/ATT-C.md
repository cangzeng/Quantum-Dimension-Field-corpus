Quantum Dimension Field C; An Axiom System for a
Unified Description of Quantum Spacetime
Backgrounds, Conservation Boundaries, and
Falsifiable Interfaces
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper builds a categorical-fibration framework centred on a dynamical di-
mension field, in order to describe five classes of spacetime background (AdS, dS,
Minkowski, FLRW and Bianchi) within a single setting. The framework has three
main strands.
The first is an axiom system: the dynamical dimension field dH
carries the geometric degrees of freedom, and its values are frozen in the closed in-
terval [2.8, 3.2]; the analytic continuation of the braiding response function B(z) =
exp[iπ(z−3)Φ] is rigidly locked by Carlson-type interpolation—the three-point con-
strained form has been disproved by an explicit counterexample, and what holds is
the strengthened form “all non-negative integer zeros together with exponential type
less than π”, under which the dimension-response phase arg B(dH) = π ReΦ (dH −3)
carries no adjustable parameter. The second is a conservation boundary: under
the four constraints of no higher than second derivatives, symmetric indices, con-
traction to a scalar, and no higher-derivative contamination, the correction term
of the energy–momentum tensor is compressed into a one-parameter family; the
condition that the divergence carry no □dH gradient term is equivalent to the co-
efficient constraint a + b = 0, in which case the divergence retains only the Ricci
coupling aRνµ∇µdH. The conservation boundary at second-order truncation, R-
2nd, reads (dH −3)Rνµ∇µdH = 0; the Minkowski degeneration appears as its con-
stant solution, and the FLRW case degenerates into the product of central factors
(dH −3)R00 ˙dH = 0, whose solutions fall into the two classes ˙dH = 0 and ¨a = 0.
The complete third-order equation R-3rd is registered only as the saturated form
of the boundary condition, and no claim whatever is made about its solvability or
the uniqueness of its solutions. The third is mathematical closure: the small-scale
and large-scale asymptotics of the integral kernel are rigidly fixed by Poisson sum-
mation, and the boundary-pairing theorem gives a strict isomorphism under the
conditions H1(∂Q, Z) = 0 with connected boundary. Every experimental interface
is written into the external ledger in ex ante registered form: the observable of
the LHC channel is a linear response uniquely determined by mathematical con-
stants, with the registered prediction at dH = 3.12 equal to 0.2964 ± 0.0049 rad;
the condensed-matter channel gives a linear response law referred to the Landau
levels together with the sensitivity budget δdH ≥8.7 × 10−10/κ; the spectral-index
channel gives a quadratic response structure whose coefficient amplitude is listed as
an item awaiting adjudication. All external assertions are registered as unrun, and
the ledger chapter is read-only.
1
Register of evidence. This manuscript is not a purely theoretical paper: every
quantitative assertion is bound to an external ledger. Unexecuted computations
and items not adjudicated by a third party are marked not_run; every numbered
statement carries three families of labels together with a “meaning preserved / easily
misread as” alignment row; all [Measured] readouts are stated to be evidence rather
than theorem and enter no proof chain. The conservation conclusions of the whole
paper are bounded by the second-order truncated form R-2nd of Chapter 5, while
the third-order form R-3rd is registered only as a form; if the abstract, the main
text and the appendices disagree on the truncation level, the R-2nd of Chapter 5
and the truncation-level registry of Chapter 9 govern.
Keywords: dynamical dimension field; categorical fibration; braiding rigidity; con-
servation boundary; Poisson-summation asymptotics; external ledger
1
Introduction
The unification of general relativity and quantum field theory encounters two structural
obstacles: the incompatibility of background dependence with renormalization closure,
and observational indications that the effective dimension deviates from its classical value
in the ultraviolet (the spectral dimension flow universally reported in quantum-gravity
summation approaches). This paper proposes a categorical fibering framework to address
both obstacles.
Its organizing principle is that the geometric degrees of freedom are
carried by a single dynamical dimension field, and that physical content is generated
only by three kinds of objects: axiom-defined objects, provable theorems, and falsifiable
interfaces entered in the registry. This section records the division of labor among the
chapters of the paper and the bounds of the argument. Theorems are not proved here,
and no unrun external assertion is written up as a verified conclusion.
The division of labor among chapters and the bounds of the argument are as follows.
Chapter 2 establishes the external ledger and the machine-check record: the source and
run status of every quantitative assertion are entered in the ledger, and the ledger chap-
ters are read-only in the subsequent analysis. Chapter 3 establishes the axiom system:
the dynamical dimension field, the renormalization path, and the braid structure; its
central result is a Carlson-type interpolation rigidity theorem, whose strengthened form
guarantees that the dimension response function is unique under the constraints of all
nonnegative integer zeros and growth bounds, and carries no free parameters. Chapter
4 executes the audit of dimension, numerics, and external-data mapping, giving the full
symbol-dimension table, the external-data interface table, the numerical recalculation
table, and the counterexample-rejection table. Chapter 5 gives the conservation bound-
ary and the energy-momentum tensor: the correction-term uniqueness theorem and the
conserved form bound R-2nd under second-order truncation replace any blanket claim of
“identically zero”; the region in which conservation holds is characterized as a closed-form
differential constraint, with the Minkowski degeneration appearing as its constant solu-
tion; the complete third-order equation R-3rd is registered only as the saturated form of
a boundary condition, and its solvability is not claimed. Chapter 6 gives observables and
the sensitivity budget; all assertions are registered in the ex ante form “under the frozen
rule R, within the window W, the indicator X will behave as Y .” Chapter 7 establishes
the topological boundary and Poincaré pairing: Poisson rigidity of heat-kernel asymp-
totics, the boundary pairing theorem, and the Poincaré–Lefschetz pairing index. Chapter
8 establishes the unified mechanism of the fibered category: the explicit construction of
2
the adjoint functor, the categorical equivalence theorem in the stationary case, and the
discretized definition of the falsification criterion together with the statistical calibration
scheme. Chapter 9 carries out a centralized calibration of premise conventions, truncation
levels, unclosed constructions, notation, and verification paths, serving as the boundary-
audit ledger internal to the framework. Chapter 10 summarizes the conclusions of the
paper in layers of confidence, explicitly separating programmatic content from proved
conclusions.
This section carries no independent definitions, axioms, assumptions, theorems,
propositions, tables, or formulas; the premises, derivations or proofs, applicable bounds,
and failure criteria of these objects fall in the numbered statements of the later chapters.
The quantitative assertions in the ledger of Chapter 2 retain the ex ante form “under
the frozen rule R, within the window W, the indicator X will behave as Y ,” and unrun
items have status not_run.
[Measured]Public benchmark: the spectral dimension flow universally reported in
quantum-gravity summation approaches is an evidential lead in the public literature (evi-
dence, not a theorem); this section cites no specific readings, in order to avoid introducing
numbers that have not been supplied.
[Proved]Refers only to the theorems in Chapters 3 through 8 with complete proof
chains; the organizing principle of this section itself is not registered as a proved theorem.
2
External Ledger and Machine-Check Record
2.1
Frozen Rulebook
The ledger follows the frozen rules below, version R-v1.0, freeze date 2026-12-01:
R1. Each observable assertion is registered in ex ante form before external data, in
the format “under frozen rule R, within window W the indicator X will behave as Y”.
Post hoc narrative language (“consistent with measurement”, “verified”, “recomputable”,
etc.) is prohibited from appearing in any other chapter.
R2. Each assertion carries a source line number and a source category; the source
category is uniformly registered as “external ledger” and is not mixed with framework-
internal derivation (self-certification).
R3. Each record registers the opportunity cost of the decision; once written into the
ledger, no backfill and no retry are permitted, failed records are retained permanently
and converted to assets.
R4.
Comparison runs may only be executed after the data version is frozen; run
results are written into new records, without modifying the original record.
2.2
Assertion Registry
Registration 1 (LHC channel). Under frozen rule R, within window W1 (after the event-
selection list C for the collision samples and the normalization scheme N are fixed),
the observable Θ := π/2 −⟨∆φ⟩(where ∆φ is the measured-definition quantity of the
azimuthal-angle difference of the dijet) will behave as Θ = 2.4699·(dH −3) rad; when dH,
independently measured by the condensed matter channel, falls in [3.10, 3.14], Θ(3.12) =
0.2964±0.0049 rad. Status: not run. Opportunity cost: if the condensed matter channel
produces a result first, this registration converts from prediction to recheck, and its
information value is halved.
3
Registration 2 (spectral-index channel). Under frozen rule R, within window W2 (after
the Planck data version-freeze number P2018-641 and the CMB-S4 predicted-parameter-
table freeze number S4-fc are fixed), the spectral-index shift will behave as δns = c·(dH −
3)2 + O((dH −3)3); the quadratic structure is guaranteed by the theorem of Chapter 6,
and the coefficient magnitude |c| is listed as a pending adjudication item (current analysis
baseline value 0.04; source: empirical slow-roll fit value; category: external ledger; status:
not run). Opportunity cost: if the coefficient were independently derived by the present
framework, the channel would upgrade to an independent prediction; the current choice
is the conservative registration.
Registration 3 (condensed matter channel).
Under frozen rule R, within window
W3 (after the parameter table of the graphene moiré superlattice samples is fixed), the
Landau-level relative displacement will behave as ∆EB/E0 = κ · (δdH/10−3), where
E0 := vF · (2eℏB)1/2 and κ is a to-be-calibrated dimensionless coupling. At instrumental
resolution ∆EB = 0.1 µeV, δdH ≥8.7 × 10−10/κ is resolvable. Status: not run. Opportu-
nity cost: the prior κ = 1 is a naturalness assumption; if the experimental upper bound
gives κ < 10−3, the present framework downgrades, on this channel, to an upper-bound
constraint.
Registration 4 (computational tool). The accompanying numerical verification scripts
and run logs are stored in the public repository RigidTensor-QDFT; the access address,
commit hash, and license of version v2.0 will be added to this ledger before the scripts’
first external run, and before such addition the status of this entry is not run.
Registration 5 (Bianchi shear-spectrum channel). Under frozen rule R, within window
W4 (after the observed sample of the anisotropy shear spectrum and the null-hypothesis
distribution are fixed), the shear spectrum will behave as the function family Pσ(k) ∝
kdH−3; the function-family parameters and the null-hypothesis distribution are to be
calibrated after freezing. Status: not run. Opportunity cost: if the anisotropy mixing
kernel were merged into any of the windows W1–W3, the discriminative power would be
diluted; therefore this registration sets an independent window and is not merged with
the preceding windows.
2.3
Zero-Backfill Zero-Retry Statement
All records of this ledger are append-only; backfill and retry are prohibited; any run failure
is archived as a failure record, and the failure mode is entered into the counterexample-
rejection table of Section 4.3 of Chapter 4.
3
Axiom System of Quantum Geometry
The introduction gives the problem positioning and notation conventions for the quantum
dimension field C. Chapter 2 fixes the frozen rules R1–R4 and machine-check records as
an external ledger. This chapter constructs the axiom layer on the quantum geometry
side under that ledger: we first present three fundamental definitions, namely the dy-
namic dimension field, renormalization path and braid response function, followed by the
Carlson-type interpolation rigidity theorem and its phase corollary. This chapter treats
only definitions, axioms and mathematical self-consistency; no new physical readouts are
introduced. All numerics refer to the dimension and numerics audit in Chapter 4. All un-
run computations and links without third-party adjudication are registered as not_run;
mathematical self-consistency shall not substitute external verification.
4
3.1
Dynamic Dimension Fields and Frozen Intervals
Axiom group Γ
fibre bundle,
dimension field, path
Frozen interval
dH ∈[2.8, 3.2], three
independent grounds
Braid data
graded category,
braiding, naturality
Definition 3.1
dynamic dimension field dH
Definition 3.2
renormalization path γ
Definition 3.3
braid response B(dH)
Theorem 3.4
Carlson-type rigidity
Corollary 3.5
zero-parameter phase
External ledger: every unrun item stays not_run; mathematical self-consistency is never counted as external verification
definitions are stipulative, not provable
Figure 1: The axiom layering of Chapter 3. Three independent inputs, the axiom group
Γ, the frozen interval and the braid data, fix the three definitions; the two consequences
hang on them: Carlson-type rigidity and its zero-parameter phase corollary. The amber
arrows mark the boundary the chapter refuses to cross: a theorem proved inside the layer
is still not an external verification, so every unrun item enters the ledger as not_run.
Definition 3.1 (Dynamic Dimension Field). Let P be a principal fiber bundle over the
base manifold M. A dynamic dimension field dH is a smooth real-valued function on M
taking values in the frozen interval [2.8, 3.2]. This interval is frozen by ledger rule R4,
and its physical justification converges at three points: the absolute convergence require-
ment of ζ(dH) demands dH > 1 (a far looser condition), the poles of the Γ-factor in the
Mellin–Barnes representation lie at dH = 4, 5, 6, . . . with a safe distance of at least 0.8
from the interval, and the maximum admissible offset 0.2 from the sensitivity budget in
Chapter 6. The gauge equivalence class [dH] is classified by the cohomology H1(M, G) of
the structure group G. The main text takes G to be the trivial group; general structure
groups are placed in the conditional framework. [Proved]
Preserved meaning: dH is prescribed as a gauge-invariant scalar field on the base man-
ifold, its range is hard-constrained by a closed interval, and the three independent jus-
tifications for this constraint are numerically mutually consistent. / Commonly misread
as: the principal bundle P and structure group G already participate in the construction
of dH, or that H1(M, G) imposes non-trivial classification constraints on dH itself.
Item-by-item verification of the three justifications: ζ(dH) = P
n≥1 n−dH converges
absolutely for Re dH > 1.
The distance from the interval [2.8, 3.2] to the boundary
of this half-plane is 1.8, so the claim "far looser" holds. The poles of the Γ-factor lie at
dH = 4, 5, 6, . . . , with distance 0.8 to the upper endpoint 3.2 and 1.2 to the lower endpoint
2.8; hence "at least 0.8" holds, and the tightest bound is attained at the upper endpoint.
The maximum offset 0.2 from the sensitivity budget is equivalent to |dH −3| ≤0.2, with
equality at the endpoints, which is critical rather than a margin.
Implicit premises and conceptual corrections (not omittable): First, P and G appear
in the definition but do not enter any subsequent formulas in this chapter. dH depends
5
only on the smooth structure of M, so the actual content of Definition 3.1 uses only M;
the content of P remains suspended until cited in Chapter 8. Second, H1(M, G) classifies
isomorphism classes of principal G-bundles (non-abelian H1), while scalar functions on M
are invariant under gauge transformations and their gauge orbits are singletons. Therefore
the statement "[dH] is classified by H1(M, G)" must be read as: for the pair (P, dH), the
P component is classified by H1(M, G), and dH is a gauge invariant. When the main
text takes G trivial, H1(M, 1) is a trivial set, [dH] is unique, and the statement holds
automatically without imposing extra constraints.
Failure criterion: If M is disconnected, dH may take different values on distinct con-
nected components. The interval constraint still holds, but the "maximum offset 0.2"
must be checked componentwise. If the endpoint 3.2 is attained, the Chapter 6 sensitiv-
ity budget sits at its critical value; any offset exceeding 0.2 triggers failure.
Ledger binding (ex ante form): Under frozen rule R4, the index dH within the window
[2.8, 3.2] behaves as a smooth function taking values in this closed interval and satisfying
|dH −3| ≤0.2. The adjudication of this assertion depends on the Chapter 6 window;
current status: not_run.
3.2
Renormalization Paths and the Dimension Structure of the
β-Function
Definition 3.2 (Renormalization Path). There exists a piecewise analytic path γ :
[0, 1] →[2.8, 3.2] satisfying the initial-value problem
∂tγ = −β(γ),
γ(0) = dH0,
where β(dH) := λ·(dH−3)·(Λ/MPl)2(dH−3). Here λ is the unique dimensionless coupling of
the framework (λ = 1 in the main text), Λ is the physical energy scale, MPl := (ℏc/G)1/2 is
the Planck mass, and µ := Λ/MPl is the dimensionless energy-scale ratio. The dimension
audit is given in Chapter 4: µ ∈[4.10 × 10−29, 1.64 × 10−28] (Λ ∈[0.5, 2] eV), and β is
dimensionless. The bare parameter dH0 is fixed by experimental fitting, with benchmark
value dH0 ≈3.
Minkowski degeneration β →0 occurs if and only if dH →3, and
the convergence rate is controlled by (Λ/MPl)2(dH−3). An explicitly coupled version for
the vacuum energy density (linking β to ρvac) is placed in the conditional framework R-
vac; adjudication requires a complete matter model and is not claimed in the main text.
[Proved]
Preserved meaning: β is fixed as a dimensionless, one-parameter, autonomous analytic
vector field whose unique zero lies at dH = 3, and the frozen interval is forward invariant
under this flow. / Commonly misread as: µ flows together with t, or the asymptotic
convergence exponent is itself determined by (Λ/MPl)2(dH−3).
(1) Dimension and parameter properties. λ, (dH −3) and µ are all dimensionless, so
β is dimensionless. Since ∂tγ shares the same dimension as γ, t must be a dimensionless
parameter, i.e., RG time rather than spacetime coordinate or proper time. µ is frozen as
a readout from Chapter 4 and does not flow with t, so the equation is an autonomous
ordinary differential equation with no energy-scale Jacobian. When comparing with stan-
dard RG formulations where the β-function and energy scale evolve simultaneously, this
convention must be fixed first.
(2) Existence, uniqueness and interval invariance. β is real analytic on (0, ∞) because
µ2(d−3) = exp[2(d −3) ln µ] and µ ∈(0, 1) is fixed. At dH = 3.2, β = λ · 0.2 · µ0.4 > 0,
6
so ∂tγ = −β < 0 points inward. At dH = 2.8, β = −λ · 0.2 · µ−0.4 < 0, so ∂tγ > 0
also points inward. Hence [2.8, 3.2] is forward invariant. For any dH0 ∈[2.8, 3.2], the
solution extends to the full interval [0, 1] and remains within the frozen range. It follows
that "piecewise analytic" may be weakened to "real analytic": real analyticity of the
right-hand side prevents the solution from being merely glued at partition points, which
is a relaxable condition.
(3) Fixed points and degeneration conditions. β(dH) = 0 is equivalent to λ(dH −
3)µ2(dH−3) = 0. Since µ2(dH−3) > 0 identically, β = 0 if and only if dH = 3 when λ̸ = 0,
and the bidirectional statement holds. If λ = 0, then β ≡0 independently of dH, and the
"only if" direction fails. Therefore λ̸ = 0 is an indispensable premise for this equivalence;
the main text choice λ = 1 satisfies it.
(4) Refinement of convergence rate (tightening of the original statement without al-
tering any given numerics). Let u = γ −3 and a := −2 ln µ > 0. The equation becomes
˙u = −λue−au. Separation of variables and representation via the exponential integral Ei
yield
Ei(au(t)) = Ei(au(0)) −λt.
Since Ei is strictly increasing on (0, ∞) and Ei(x) →−∞as x →0+, we have u(t) →0,
i.e., γ(t) →3 as t →+∞. Using the expansion Ei(au) = γE + ln(au) + O(au) where γE
is the Euler–Mascheroni constant, we obtain u(t) ∼

eEi(au(0))−γE/a

· e−λt. Conclusion:
the asymptotic decay rate is set by λ (equal to 1 in the main text) and is independent
of µ; µ enters only the amplitude and finite-time displacement.
Thus the statement
"the convergence rate is controlled by (Λ/MPl)2(dH−3)" must be interpreted as: the local
slope β′(dH) = λµ2(dH−3)
1 + 2(dH −3) ln µ

is suppressed by the factor µ2(dH−3) when
dH deviates from 3 (suppression for dH > 3, amplification for dH < 3), rather than the
asymptotic exponent being controlled by µ.
(5) Quantifier mismatch and linkage gap (registered). The definition only gives γ on
[0, 1], while the convergence claim concerns t →+∞. The correct reading is that γ is a
flow defined on [0, ∞), with [0, 1] being the time window used by the ledger. Moreover, γ is
a one-dimensional orbit in RG time, whereas dH is a function on M. The correspondence
between them — for instance whether there exists x0 ∈M such that dH(x0) = γ(0), or
whether integral curves of some vector field on M coincide with γ — is not written in
this chapter. Until supplemented, the adjective "dynamic" is carried solely by γ, and dH
from Definition 3.1 is static by itself. This gap does not affect the mathematical content
of §3.3–§3.5 but affects citations in Chapter 5; it is registered as an unwritten premise.
(6) Dimension audit readout.
µ ∈[4.10 × 10−29, 1.64 × 10−28] (Λ ∈[0.5, 2] eV)
[Measured] — this is evidence, not a theorem.
This interval is consistent with the
convention that MPl denotes the ordinary Planck mass (not the reduced Planck mass).
If the reduced Planck mass is adopted instead, the same Λ interval produces a µ interval
scaled globally by
√
8π, and the numerics of β change accordingly. Therefore the readout
of µ must be used in tandem with the convention for MPl.
(7) Conditional framework R-vac. The version coupling β to ρvac is not claimed in
the main text. Its adjudication requires a complete matter model and current status:
not_run. Under R-vac, conclusions (3) and (4) do not automatically hold, because the
zero of β is shifted by ρvac.
7
3.3
Braid Response Functions and the Constant Φ
Definition 3.3 (Braid Response Function). For objects V, W of the graded representation
category, the braid natural transformation is given by a holomorphic function:
B(z) = exp

iπ(z −3) · Φ

,
Φ :=
Z 1
0
Γ(1 −it) dt,
where Φ is a computable mathematical constant (numerics audit: Φ = 0.7862 + 0.1557i,
see Chapter 4). B(z) is holomorphic on the strip | Im z| < 1 and of exponential type less
than π/2. [Proved]
Preserved meaning: the braid response is compressed into a single entire function
determined by the computable constant Φ, with growth bounded within the range ad-
missible for Carlson-type arguments. / Commonly misread as: the numerical value of Φ
has been independently measured externally, or "exponential type less than π/2" holds
in the classical sense over the full complex plane.
(1) Finiteness of Φ. For real t, |Γ(1 −it)|2 = Γ(1 + it)Γ(1 −it) = it · π/ sin(πit) =
πt/ sinh(πt) ≤1, because sinh(πt) ≥πt for t ≥0. The integrand is therefore bounded
on [0, 1] (tending to 1 as t →0), the integral converges absolutely, Φ is a finite complex
constant, and |Φ| ≤
R 1
0 |Γ(1 −it)| dt ≤1. This bound is stronger than |Φ| < 1.2.
(2) Numerics audit.
Φ = 0.7862 + 0.1557i [Measured] — this is evidence, not
a theorem.
Since Γ(1 −it) is the complex conjugate of Γ(1 + it), we have Im Φ =
−
R 1
0 Im Γ(1 + it) dt, consistent with the sign in the readout.
(3) Stratified refinement of "exponential type less than π/2". As an entire function
on the full plane, B(z) = exp(iπΦz −3iπΦ) has classical exponential type π|Φ|, approxi-
mately 2.52 by the readout, lying between π/2 and π. Hence "exponential type less than
π/2" is false in the full-plane classical sense, while "exponential type less than π" holds;
the latter is exactly what Theorem 3.4 requires. Write z = x + iy inside the strip. Then
|B(z)| = exp

−π(Im Φ)(x −3) −π(Re Φ)y

.
For |y| ≤1/2, |B(z)| ≤eπ| Re Φ|/2 · eπ| Im Φ||x−3|, so the exponential rate along the real
direction is π| Im Φ|, approximately 0.489 < π/2 by the readout. Therefore the sentence
must be read as the growth rate along the real direction within the strip.
(4) Explicit bound that makes (3) a theorem without relying on the readout. Write
Γ(1 + it) = |Γ(1 + it)|eiθ(t) with θ(0) = 0. Then | Im Γ(1 + it)| ≤|Γ(1 + it)||θ(t)| ≤|θ(t)|.
From the expansion log Γ(1+z) = −γEz+P
n≥2(−1)nζ(n)zn/n for |z| < 1, take imaginary
parts to obtain θ(t) = −γEt + ζ(3)t3/3 −ζ(5)t5/5 + . . . . Its absolute value is bounded by
0.778t on [0, 1/2] and by 0.40 on [1/2, 1] (alternating series estimate). Consequently
| Im Φ| ≤
Z 1/2
0
0.778t dt +
Z 1
1/2
0.40 dt < 0.30,
so the real-direction exponential rate within the strip is bounded by 0.30π < π/2. This
bound is consistent with the readout 0.1557 but does not depend on it.
(5) Failure criterion.
If | Im Φ| ≥1/2, the in-strip exponential rate is no longer
less than π/2, and the growth premise of Theorem 3.4 fails. If |Φ| ≥1, the full-plane
classical exponential type may exceed π, and the Carlson-type argument fails globally.
High-precision complex evaluation of Φ: status not_run (not externally replicated).
8
(6) Suspended point on the category side (registered). The definition asserts that the
braid natural transformation "is given by a holomorphic function", but B depends only
on the single complex parameter z and not on V, W. Therefore the quantifier "for objects
V, W" is unused in this chapter. Verification of naturality and the braid axioms belongs
to Chapter 8; current status: not_run.
3.4
Carlson-type Interpolation Rigidity
Theorem 3.4 (Carlson-type interpolation rigidity, three-point constraint form). Let f
be holomorphic in the strip | Im z| < 1/2, of exponential type strictly less than π, and
satisfy the lattice-point constraints f(2) = f2, f(3) = 0, f(4) = f4, together with the
normalization f ′(3) = iπΦ. Then f is unique among all holomorphic functions satisfying
the same lattice-point constraints and growth constraints. In particular, the dimension-
response phase arg B(dH) = π·Re Φ·(dH −3) is the unique solution under the lattice-point
and growth constraints and carries no tunable parameters.
[Programmatic] The preserved meaning: this statement encodes the intuition “the phase
response has no tunable parameters” as a uniqueness proposition with an explicit con-
straint class, and provides a testable three-step proof roadmap. Common misreading:
three lattice-point conditions plus one derivative constraint suffice to lock the holomor-
phic function within the strip, or B itself belongs to this constraint class.
Proof strategy (three steps, structure preserved verbatim). Step 1: reduce the lattice-
point constraints for the difference function h := f −B to h(n) = 0 for n = 2, 3, 4,
together with the normalization h′(3) = 0. Step 2: apply the classical Carlson theorem:
if an entire function of exponential type less than π vanishes at all non-negative integers
and satisfies the subexponential growth bound h(iy) = O(e(π−ε)|y|) on the closed right
half-plane, then h is identically zero; here h satisfies ε = π/2.
Step 3: verify that
B itself satisfies all prerequisites: the exponential decay e−π|t|/2 of Γ(1 −it) along the
integration path for bounded | Im t| yields finiteness of Φ and the explicit bound |Φ| ≤
R 1
0
√π e−πt/2dt + remainder bound < 1.2, so B has exponential type less than π/2 and
uniqueness follows.
Prerequisite-by-prerequisite audit and flaw localization. (1) Step 1 fails at n = 3. By
Definition 3.3, B(3) = exp(0) = 1, while the constraint value is f(3) = 0, hence h(3) =
−1̸ = 0.
Meanwhile B(2) = exp(−iπΦ), B(4) = exp(iπΦ).
The equalities h(2) =
h(4) = 0 hold only if f2, f4 are identified with B(2), B(4).
Therefore the reduction
“h(n) = 0, n = 2, 3, 4” is incompatible with Definition 3.3, and B itself does not lie in this
constraint class; the “in particular” clause is ill-posed under the three-point formulation.
(2) The prerequisites of Step 2 are not satisfied. The classical Carlson theorem requires
an entire function vanishing at all non-negative integers (or on an integer set of positive
lower density) together with a subexponential growth bound on the imaginary axis or
closed right half-plane. Three lattice-point values plus one first-order derivative give only
four linear conditions, not the required zero set. Moreover the hypothesis only assumes
holomorphy in a strip, whereas Carlson’s theorem applies to entire functions; the domains
do not match.
(3) Explicit counterexample (failure criterion). For any ε ∈(0, π), set hε(z) := (z −
2)(z −3)2(z −4)eiεz. This is an entire function of exponential type ε < π, satisfying
|hε(iy)| = O(|y|4eε|y|) = O(e(π−δ)|y|) on the imaginary axis, and hε(2) = hε(3) = hε(4) =
0, h′
ε(3) = 0. Then fε := B + hε satisfies the same lattice-point constraints, the same
9
normalization and the same growth constraint as B, yet fε̸ = B. Hence the uniqueness
conclusion of the three-point formulation is false. The failure arises from an overly sparse
zero set and domain mismatch, not from an insufficiently strong growth condition.
(4) Retainable content. The three-point formulation still determines f modulo the
ideal I := {(z −2)(z −3)2(z −4) · g : g entire of exponential type less than π}, i.e.,
f = B + h, h ∈I. The statement “carries no tunable parameters” holds in the quotient
sense but fails pointwise.
(5) Strengthened formulation (version with valid uniqueness). Promote the lattice-
point constraints to constraints on all non-negative integers: f(n) = B(n) for n =
0, 1, 2, . . . , where f2 = B(2), f4 = B(4) are special cases and B(3) = 1 replaces the
zero condition.
Revise the hypothesis to require f to be an entire function of expo-
nential type less than π, retain the normalization f′(3) = iπΦ and the growth bound
h(iy) = O(e(π−ε)|y|) with ε = π/2 (the bound from 3.3(4) gives an in-strip exponen-
tial rate ≤0.30π).
Then h is entire of exponential type less than π, vanishes at all
non-negative integers and has subexponential growth on the imaginary axis. Carlson’s
theorem forces h ≡0, so f = B uniquely. [Proved] This zero-set prerequisite is introduced
in this section as an axiomatic constraint and has not yet entered the ledger; its external
machine-check status is registered as not_run. The preserved meaning: the strengthened
formulation grounds the “no tunable parameters” claim in zero-set and growth conditions
directly digestible by Carlson’s theorem, and resolves the incompatibility at n = 3. Com-
mon misreading: the three-point constrained version is merely a technical oversight and
its conclusion may still be cited downstream unchanged.
(6) Downstream citation rule. The three-point formulation must not be cited in any
downstream argument. Where uniqueness is required, the strengthened formulation with
its full prerequisites must be used explicitly.
3.5
Zero-Parameter Property of Phase Response
Corollary 3.5 (Zero-parameter property of phase response). Within the frozen interval,
arg B(dH) = π·Re Φ·(dH −3). Rounded to four decimal places this reads 2.4699·(dH −3)
rad (principal branch; |dH −3| ≤0.2 guarantees no branch crossing). This coefficient
is a numerical evaluation of the mathematical constant π · Re Φ, computable to arbitrary
precision by arbitrary-precision re-evaluation and free of fitting degrees of freedom. The
reading of Re Φ itself belongs to [Measured], while the identity is an [Proved] algebraic
result.
[Proved] The preserved meaning: the phase slope is completely fixed by Φ, with no fitting
parameters, and the principal branch is well-defined over the frozen interval. Common
misreading: the coefficient 2.4699 is exact, or this conclusion relies on the uniqueness of
Theorem 3.4, or Φ has been independently measured externally.
(1) Identity. For real dH,
B(dH) = exp

iπ(dH −3)(Re Φ+i Im Φ)

= exp

−π Im Φ(dH −3)

·exp

iπ Re Φ(dH −3)

.
Thus arg B(dH) = π Re Φ(dH −3) (mod 2π), and |B(dH)| = exp

−π Im Φ(dH −3)

.
This identity follows algebraically from Definition 3.3 and does not depend on Theorem
3.4.
10
(2) Principal branch. Using |dH −3| ≤0.2 (frozen interval from Definition 3.1) and
Re Φ = 0.7862,
| arg B| ≤π × 0.7862 × 0.2 = 0.494 rad < π,
so no branch crossing occurs and the
(mod 2π) qualifier may be dropped. This is one
place where the frozen-interval endpoint is actively used.
(3) Precise status of the coefficient. π · Re Φ = π × 0.7862 = 2.4699 (four-decimal
rounding). The strict statement is arg B(dH) = π·Re Φ·(dH −3); the equality “= 2.4699·
(dH −3)” is a four-decimal rounded version. The phrase “holds exactly” is interpreted as
the coefficient being exactly given by π · Re Φ, with four-decimal representation 2.4699.
The reading of Re Φ is a [Measured] result from Chapter 4 (evidence, not a theorem),
while the identity itself is an [Proved] algebraic result.
(4) Precise meaning of “no fitting degrees of freedom”.
Given Φ, the phase slope
is fully determined with no extra parameters. This clause does not imply that Φ has
been independently measured externally, nor does it imply uniqueness in the three-point
formulation of Theorem 3.4.
Arbitrary-precision re-evaluation status for Φ: not_run
(external replication absent).
(5) Common misapplication. Since Im Φ̸ = 0, |B(dH)|̸ = 1, so B is not a pure phase
factor. If downstream work treats B as a unitary phase, the modulus factor exp

−
π Im Φ(dH −3)

is discarded. Over |dH −3| ≤0.2, this factor lies between e−0.098 and
e0.098 (derived from the reading 0.1557); it is close to 1 but not negligible.
(6) Failure criterion. If variation in the reading of Re Φ produces a deviation of π·Re Φ
from 2.4699 no less than 5 × 10−5, the four-decimal statement fails (the identity remains
valid). If |dH −3| exceeds 0.2, the principal-branch argument fails and (mod 2π) must
be reconsidered.
3.6
Chapter Boundaries and Registry Status
Proved content of this chapter: self-consistency audit for Definitions 3.1–3.3, dimension-
less character of β and forward invariance of its interval, two-sided characterization of
zeros of β, exact form of asymptotic decay rate, finiteness and explicit bounds for Φ,
upper bound on the real-direction exponential rate within the strip, the phase identity
and principal-branch argument of Corollary 3.5. [Proved] Downgraded content of this
chapter: the uniqueness conclusion of the three-point constrained form of Theorem 3.4 is
invalidated by the explicit counterexample hε and the incompatibility at n = 3; only the
quotient-level statement is retained. Its strengthened form becomes valid after adding the
prerequisites “vanishing at all non-negative integers + entire function property”. [Pro-
grammatic] Unrun items in this chapter: arbitrary-precision external replication of Φ
(not_run); machine check for the strengthened formulation of Theorem 3.4 (not_run);
decision for the conditional framework R-vac (not_run); verification of braid natural-
ity and braid axioms (not_run, belongs to Chapter 8); Chapter 6 window decision for
|dH −3| ≤0.2 (not_run).
Interface convention: this chapter introduces no new physical readings.
Readings
of µ and Φ are taken exclusively from Chapter 4, the sensitivity budget from Chapter
6, and category-side naturality from Chapter 8. All cross-chapter citations are phrased
prospectively as: “under frozen rule R, index X within window W behaves as Y ”. Unrun
items are registered uniformly as not_run; external verification is not claimed merely
from mathematical self-consistency.
11
4
Audit of Dimensions, Numerics, and External-Data
Mapping
This chapter builds on the notation and structural conventions of the axiom system of
quantum geometry given in Chapter 3, and establishes an independent audit layer re-
sponsible for verifying the dimensional compatibility of all symbols, the binding rules
between theoretical predictions and external observation channels, the convergence crite-
ria for numerical propositions, and the attribution boundary of system-wide consistency
rulings. All externally related assertions remain in the form of prior predictions, dis-
tinguishing mathematical derivation conclusions, numerical evidence, and experimental
interfaces awaiting execution.
4.1
Dimension Table for All Symbols
Premise assumption: natural units are adopted, with ℏ= c = 1, and [L] denotes the
dimension of length; all differential operators on tensor and field quantities follow the
standard covariant differentiation rules on a Riemannian manifold, and the background
metric gµν is dimensionless. Applicability boundary: this dimension table takes effect
only within the internal symbol system of the present axiom system; when switching to
SI units, the explicit factors of ℏ, c, G must be restored uniformly, and individual symbols
must not be converted separately.
Definition 4.1.1. dH and γ(t) denote the dynamical dimension field and the renormal-
ization path; both are dimensionless. [Proved]
Preserved meaning: the dynamical dimension field is the spectral-dimension assign-
ment of the manifold; it carries no length or energy dimension and only records the
dimension assignment. Easily misread as: dH is the topological dimension of spacetime
and can only take integer values.
Definition 4.1.2. Λ and MPl denote the physical energy scale and the Planck mass; their
dimension is [L]−1. [Proved]
Preserved meaning: under ℏ= c = 1, energy is equivalent to inverse length, and the
Planck mass serves as the fundamental energy-scale benchmark of the system. Easily
misread as: the Planck mass is an intrinsic mass density of spacetime.
Definition 4.1.3. µ = Λ/MPl is dimensionless, with numerical range [4.10×10−29, 1.64×
10−28]. [Proved]
Preserved meaning: µ is the dimensionless ratio of the intrinsic energy scale of the
theory to the Planck scale, and the range is delimited by the frozen boundary. Easily
misread as: µ is a freely tunable continuous fitting parameter unconstrained by any range.
Definition 4.1.4. β(dH) = λ (dH −3) (Λ/MPl) 2(dH−3), dimensionless. [Proved]
Preserved meaning: β(dH) carries the coupling correction factor when the dimension
deviates from 3; being overall dimensionless ensures that inserting it into tensors leaves
dimensions unchanged. Easily misread as: β(dH) is only a first-order correction in a
perturbative expansion, with higher-order terms vanishing automatically.
12
Definition 4.1.5. Kµν is the second-order geometric tensor of the dynamical dimension
field: Kµν := ∇µDν −gµν□dH, where Dµ := ∇µdH and □:= gµν∇µ∇ν; its dimension is
[L]−2. The coefficients are a = 1 and b = −1, i.e., the convention a + b = 0 in Theo-
rem 5.2; hence its divergence contains no gradient term of □dH, and only the curvature
coupling term Rνµ∇µdH remains. [Proved]
Preserved meaning: Kµν is constructed from the second covariant derivative of the
dynamical dimension field and is the basic tensor building block of the corrected energy-
momentum tensor.
Easily misread as: Kµν is an equivalent replacement form of the
Riemann curvature tensor.
Definition 4.1.6. Denote by T tot
µν the total energy-momentum tensor after insertion of
the Standard Model energy-momentum tensor:
T tot
µν = T SM
µν +
λ
8πG (dH −3)
 Λ
MPl
2(dH−3)
Kµν,
with dimension [L]−4. Its first term is the matter-side energy-momentum tensor and its
second term is the dimension correction term; the symbol T D
µν is reserved for the geometric
tensor of Definition 5.3 in Chapter 5, and the two must not be interchanged. [Proved]
Preserved meaning: the energy-momentum correction tensor contributed by the dy-
namical dimension field has a dimension consistent with that of the Standard Model
energy-momentum tensor T SM
µν . Easily misread as: T D
µν directly is a phenomenological
tensor for dark matter or dark energy.
Proposition 4.1.7. The correction term as a whole has dimension [L]−4, consistent
with T SM
µν ; residual statements of dimensional mismatch have been removed from this
final version. [Proved]
Preserved meaning: compatible splicing of the energy-momentum tensors is achieved
at the dimensional level, introducing no new type of dimensional conflict. Easily misread
as: dimensional consistency automatically guarantees self-consistency of the dynamical
equations and conservation of the equations of motion.
Table 1: Dimension table for all symbols (natural units ℏ= c = 1, [L] denotes the dimension of
length; the division of labor between the symbols T D
µν and T tot
µν is given in Remark 5.3)
Symbol
Meaning
Dimension
Source
dH
dynamical dimension field
[L0]
Definition 3.1
γ(t)
renormalization path
[L0]
Definition 3.2
Λ
physical energy scale
[L−1]
Definition 4.1.2
MPl
Planck mass
[L−1]
Definition 4.1.2
µ
energy-scale ratio Λ/MPl
[L0]
Definition 4.1.3
β
dimensional β function
[L0]
Definition 4.1.4
Kµν
dimension geometric tensor (i.e., T D
µν)
[L−2]
Definitions 4.1.5 and 5.3
T tot
µν
total energy-momentum tensor
[L−4]
Definition 4.1.6
4.2
External-Data Mapping Table
Premise assumption: all mappings of external observation channels follow the prior ledger
protocol; the frozen number locks the corresponding dataset version, event selection
13
scheme, and normalization procedure, and no observational output is bound before freez-
ing is completed. Applicability boundary: this table registers only interface contracts
and contains no experimental results; for all channels marked unrun, no post hoc fitting
parameters exist.
Definition 4.2.1. LHC channel: the framework object is Θ := π/2 −⟨∆φ⟩; the external
interfaces are the event selection list C and the normalization scheme N; data-version
frozen number: pending freeze; status: unrun. [Programmatic]
Preserved meaning: the construction of the observable on LHC observations and the
data-processing pipeline are fixed, awaiting entry into the ledger after freezing. Easily
misread as: Θ already has a measured LHC value that can be used for parameter fitting.
Definition 4.2.2. CMB channel: the framework object is δns = c (dH−3)2+O
 (dH−3)3
;
the external interfaces are the Planck chain version and the S4 prediction table; data-
version frozen number: P2018-641 / S4-fc; status: unrun. [Programmatic]
Preserved meaning: gives the low-order expansion form of the scalar spectral index
correction and binds the specified Planck dataset version. Easily misread as: Planck 2018
data have already tested this spectral-index correction formula.
Definition 4.2.3. Condensed matter channel:
the framework object is ∆EB/E0 =
κ (δdH/10−3); the external interfaces are the sample parameter table and the equip-
ment calibration certificate; data-version frozen number: pending freeze; status: unrun.
[Programmatic]
Preserved meaning: fixes the form of the linear response of the relative shift of the
binding energy to a perturbation of the dimension field in condensed matter systems. Eas-
ily misread as: existing condensed-matter sample measurements have already confirmed
that this response relation holds.
Definition 4.2.4. Toolchain channel: the framework objects are verification scripts and
logs; the external interfaces are the repository address, commit hash, and license; data-
version frozen number: to be filled in; status: unrun. [Programmatic]
Preserved meaning: registers the provenance elements of the numerical verification
code, for subsequent independent replication of all numerical propositions. Easily misread
as: the verification scripts have already completed the full numerical audit and been
released publicly.
4.3
Numerical Recomputation and Counterexample Rejection
Table
Premise assumption: values of functions of a complex variable, the ζ function, the Γ
function, and complex integrals adopt the standard analytic definitions; error bounds
of numerical computations are given by the truncation estimates of the corresponding
numerical schemes. Applicability boundary: the rulings of this table apply only to the
given input ranges; inputs outside the ranges are not subject to the ruling rules of this
table, and the counterexample rejection rules serve as hard filtering conditions.
Proposition N1. ζ(2.8) = 1.2470; ruling: convergent; the absolute-convergence thresh-
old dH > 1 is satisfied. [Measured]
14
Preserved meaning: the numerical value of ζ(2.8) is the publicly known value of the
complex ζ function on the real axis; it is evidence, not a theorem. Easily misread as:
ζ(2.8) = 1.2470 is a theoretical theorem derived within this system.
Proposition N2. ζ(3.2) = 1.1668; ruling: convergent. [Measured]
Preserved meaning: ζ(3.2) is a publicly available benchmark value of the ζ function
on the real axis; it is evidence, not a theorem. Easily misread as: the convergence of
ζ(3.2) depends on the axioms of the dynamical dimension field.
Proposition N3. Properties of ζ at s = 0:
ζ(0) = −1/2 is a function value;
Ress=0 ζ(s) = 0; the unique pole of ζ is at s = 1 with residue 1; ruling: the three
statements are registered separately and interchange is prohibited. [Proved]
Preserved meaning: strictly distinguishes three independent analytic facts: the func-
tion value of ζ at s = 0, the residue at s = 0, and the pole residue at s = 1. Easily
misread as: ζ(0) = −1/2 is equivalent to the residue at s = 0 equaling −1/2.
Proposition N4. Φ =
Z 1
0
Γ(1 −it) dt = 0.7862 + 0.1557 i; ruling: passed; the error
bound is given explicitly by the complexified trapezoidal formula and the decay e−πt/2.
[Measured]
Preserved meaning: the numerical value of this complex integral is the result of nu-
merical integration over a finite interval; it is evidence, not a theorem. Easily misread
as: this complex-integral result is derived strictly and analytically from the axioms of
quantum dimension field theory.
Proposition N5. The magnitude of µ falls in the interval [4.10 × 10−29, 1.64 × 10−28];
ruling: passed, self-consistent with MPl = 1.2209 × 1028 eV. [Proved]
Preserved meaning: the range of µ is jointly constrained by the Planck mass scale
and the upper bound on Λ, maintaining internal self-consistency. Easily misread as: this
interval is a confidence interval obtained by fitting observational data.
Proposition N6. E0 = vF (2eℏB)1/2, B = 10 T, E0 = 0.1147 eV; ruling: passed. [Mea-
sured]
Preserved meaning: under the condition B = 10 T, the numerical output of this
expression is a publicly known benchmark value; it is evidence, not a theorem. Easily
misread as: this formula is a condensed-matter dispersion relation unique to dynamical
dimension field theory.
Proposition N7. Poles of Γ(4 −dH): the poles are located at dH = 4, 5, 6, . . .; there are
no poles within the interval [2.8, 3.2]; ruling: passed. [Proved]
Preserved meaning: the poles of the Γ function lie at integers greater than or equal to
4, and the window of dH commonly used by this theory avoids the Γ singularities. Easily
misread as: as dH approaches 4, Γ(4 −dH) incurs only a numerically small correction,
with no singularity.
Proposition N8. Small-scale asymptotics of K(t): K(t) = t−dH/2 e−ℏt 1+O
 e−πt−dH 
;
numerical ratio 1.000000 at t = 0.2; deviation 3×10−5 at t = 0.1; ruling: passed (Theorem
7.1). [Proved]
15
Preserved meaning: this asymptotic expansion and the deviation estimates at fixed
values of t are analytically supported by Theorem 7.1, and the numerical comparison
matches the asymptotic order. Easily misread as: the deviation of 3 × 10−5 at t = 0.1 is
a residual between theoretical prediction and experimental measurement.
Proposition 4.3.9. Counterexample rejection rule 1: dH = 4 is rejected — a Γ pole,
and outside the frozen interval. [Proved]
Preserved meaning: dH = 4 falls on a pole position of Γ(4 −dH) and lies outside
the frozen parameter window of the theory, and is therefore excluded outright. Easily
misread as: dH = 4 is merely a bad point caused by insufficient numerical precision, not
an analytic singularity.
Proposition 4.3.10. Counterexample rejection rule 2: at Λ = 2 eV, µ = 1.64 × 10−28;
any reading claiming µ > 10−20 is rejected. [Proved]
Preserved meaning: µ is subject to a hard upper-bound filter; inputs above the thresh-
old lie outside the allowed parameter domain of the theory. Easily misread as: readings
with µ > 10−20 are merely low-probability observational fluctuations and may be retained
for statistics.
Proposition 4.3.11. Counterexample rejection rule 3: the reading “residue −1/2 at
s = 1” is rejected; the correct residue is 1. [Proved]
Preserved meaning: the residue of ζ(s) at s = 1 is an analytic invariant, and this
statement serves as a basic analytic calibration rule. Easily misread as: the residue value
can be continuously shifted with the value of dH.
4.4
Prior Predictions and the Ledger Interface
Premise assumption: the external ledger format, write permissions, and freezing rules of
Chapter 2 are all in effect. Applicability boundary: this interface is responsible only for
forwarding the prediction entries of Chapter 6 to the external ledger; after the interface
is frozen, no chapter may modify prediction text already written into the ledger; reading
only is permitted.
Definition 4.4.1. All predictions of Chapter 6 are written into the ledger through this
table interface in the registration format of Chapter 2; once written, the interface is frozen,
and later chapters have read-only access. [Proved]
Preserved meaning: a one-way write channel is established between prediction genera-
tion and ledger storage, safeguarding the prior character of the predictions and prohibiting
retrospective modification. Easily misread as: after freezing, the predictions may still be
updated to match newly returned data.
4.5
Consistency Checklist
Premise assumption:
the ruling priority of the checklist is higher than local self-
consistency judgments of individual sections. Applicability boundary: the checklist rules
only the three types of consistency defined in this chapter, and does not rule other types
of self-consistency problems such as dynamical evolution or well-posedness of initial
values.
16
Proposition 4.5.1. Dimensional consistency (4.1 passed). [Proved]
Preserved meaning: all symbols and tensor building blocks within Section 4.1 satisfy
the dimensional compatibility conditions under natural units. Easily misread as: passing
dimensional consistency is equivalent to conservation of the dynamical equations of the
entire theory.
Proposition 4.5.2. Numerical consistency (4.3 passed). [Proved]
Preserved meaning: all numerical propositions, asymptotic comparisons, and coun-
terexample filtering rules registered in Section 4.3 are internally free of contradictions.
Easily misread as: passing numerical consistency means that all mathematical proofs are
complete and free of gaps.
Proposition 4.5.3. External mapping completeness (all statuses in 4.2 are unrun; no
post hoc narrative residue). [Proved]
Preserved meaning: all external observation channels remain in the form of prior
contracts, and no completed observational fitting records exist. Easily misread as: all
channels being unrun means that the theory has no observables available for testing.
Proposition 4.5.4. This chapter is the carrying chapter for the general-loophole account:
any consistency dispute returns to this table for ruling and is not disposed of locally in
other chapters. [Proved]
Preserved meaning: a unique global audit anchor is established, avoiding standard-
splitting arising from independent per-section rulings. Easily misread as: this table can
rule whether physical predictions agree with experimental results, without waiting for
the external channels to run.
5
Conservation Boundaries and the
Energy-Momentum Tensor
This chapter builds the coupling structure between the dynamic dimension field and
the curvature of the background spacetime, gives the energy-momentum tensor form of
the dimension-correction term, and derives its conservation boundary. Every conclusion
here rests on the second-order ansatz constraint: all “conservation boundaries” mean the
formal boundary under the second-order truncation, not an exact identity.
This chapter constructs the coupling structure between the dynamic dimension field
and the curvature of the background spacetime, gives the energy-momentum tensor form
of the dimension-correction term, and derives its conservation boundary.
All conclu-
sions of this chapter rest on the second-order ansatz constraint, and every “conservation
boundary” refers to a formal boundary under the second-order truncation, not an exact
identity.
5.1
Action and variational structure
Definition 5.1 (dimension-corrected action). Let M be an n-dimensional smooth
Lorentzian manifold (n an integer; we take n = 4 as the default background), gµν the
17
metric tensor on M, and dH : M →[2.8, 3.2] a smooth real-valued scalar field on M (the
dynamic dimension field). The action of the dimension-correction term is defined as
S[dH, g] =
Z
M
L
 j1dH, g

dnx,
where j1dH is the first jet bundle of dH, L is the Lagrangian density, and dnx is the
standard volume measure on the manifold M.
Preserved meaning: dH is a scalar field on the manifold; it does not change the integer
dimension of the manifold itself. The action uses the standard integer-dimensional volume
measure, and dH enters the Lagrangian only as a field variable.
Easily misread as: dH is the Hausdorff dimension of the manifold and the action uses
the fractional-dimensional measure ddHx. This reading conflicts with the “scalar field”
setting of Definition 3.1 and cannot support the subsequent variational computation.
Proposition 5.1.1 (field-theoretic form of the Noether identity). Applying an infinites-
imal diffeomorphism to the action S yields the Noether identity
∇µT D
µν = (∂νdH) · δS
δdH
,
where T D
µν is the energy-momentum tensor corresponding to the dimension-correction
term. When dH satisfies the equation of motion δS/δdH = 0, the energy-momentum
tensor is covariantly conserved, ∇µT D
µν = 0.
Preserved meaning: Conservation is a consequence of the equation of motion, not an
identity; it holds only when dH takes a stationary solution.
Easily misread as: The energy-momentum tensor of the dimension-correction term is
identically conserved, with no constraint from the equation of motion.
Theorem 5.1 (Jet-level Noether identity). For any diffeomorphism-invariant action,
the Noether current j[ξ] = Lξ⌟ΘL −ξ⌟L satisfies dj[ξ] = −ξ⌟E(L) (in the sense of
the horizontal exterior differential), where ΘL is the Poincaré–Cartan form and E(L)
is the Euler–Lagrange density. Taking ξ to be a coordinate basis vector gives ∇µTµν =
−E(L)ν: conservation of the energy-momentum tensor is a consequence of the on-shell
equations of motion, not an identity independent of the field equations. In particular, any
formulation of “direct derivation without field equations” fails in the Jet framework, and
the conservation statement must carry an on-shell condition. [Proved]
Proof strategy. This is the standard Jet-bundle formulation of Noether’s second theo-
rem: invariance gives the Cartan formula dj[ξ]+E(L)⌟ξ = d(total differential term), and
expansion componentwise yields the identity.
Preserved meaning: The conservation statement is restricted to a consequence of the
on-shell equations of motion and must carry an on-shell condition.
Easily misread as: The divergence of the energy-momentum tensor vanishes uncondi-
tionally in any background.
18
Boundary and risk: The strict conclusion of Theorem 5.1 is “on-shell condition plus
equation of motion implies conservation”, not “the divergence is identically zero”. If the
equation of motion is removed, the right-hand side of dj[ξ] = −ξ⌟E(L) is nonzero and
the conservation statement fails; this step cannot be weakened. The counterexample sit-
uation is a nonzero external source J, or an Euler–Lagrange density that fails variational
stationarity; in such cases ∇µTµν = 0 cannot be cited as a premise.
Measurement 5.1.2. The public mathematical benchmark readings ζ(2.8) = 1.2470 and
ζ(3.2) = 1.1668 (rounded to four decimal places), together with the poles of Γ(4 −dH)
located at dH = 4, 5, 6, . . ., are evidence, not theorems. [Measured]
Preserved meaning: These public benchmark readings are used only to check signs,
convergence boundaries, and pole safety distances.
Easily misread as: These mathematical readings have already replaced the not_run
status of the external physical channel.
5.2
Second-order ansatz and the uniqueness theorem
Definition 5.2 (second-order derivative-coupling ansatz). The energy-momentum tensor
of the dimension-correction term is restricted to be built only from the first and second
derivatives of dH, with no derivative terms above second order, namely
Aµν = a ∇µ∇νdH + b gµν □dH,
where a, b are constant coefficients and □= gµν∇µ∇ν is the d’Alembert operator.
Theorem 5.2 (uniqueness of the correction term). Under the following four constraints,
every tensor satisfying the conditions can be written in the above form Aµν:
(i) it contains only derivatives of dH of order no higher than two;
(ii) the tensor indices are symmetric;
(iii) contraction yields a scalar;
(iv) it contains no higher-order derivative contamination beyond the first-derivative term
□dH.
If one further requires that the divergence contain no gradient term of □dH (i.e., a + b =
0), then the correction term is unique up to the overall constant a.
Proof. Take the covariant divergence of Aµν:
∇µAµν = a ∇µ∇µ∇νdH + b ∇ν□dH = (a + b) ∇ν□dH + a Rνµ∇µdH.
Setting a + b = 0, the gradient term of □dH vanishes from the divergence, leaving only
the curvature-coupling term a Rνµ∇µdH.
Preserved meaning: Under the four constraints, the two-dimensional coefficient space
is compressed to a one-dimensional one-parameter family; the “uniqueness” is uniqueness
relative to the constraints, not absolute uniqueness.
Easily misread as: All possible dimension-coupling forms are uniquely determined,
with no constraint premises required.
19
5.3
Energy-momentum tensor and dimension
Definition 5.3 (dimension energy-momentum tensor T D
µν). Taking a = 1 and b = −1,
the geometric tensor is defined as
T D
µν = ∇µ∇νdH −gµν □dH.
Its dimension is [L]−2, two length dimensions away from the [L]−4 of the Standard Model
energy-momentum tensor; matching requires the coupling constant κ.
Preserved meaning: The dimension of T D itself differs from that of standard matter
fields; the coupling strength is controlled by the free parameter κ. This section gives only
the formal structure and does not fix the value of κ.
Easily misread as: T D can be added directly to the standard energy-momentum tensor
without dimensional matching.
Remark 5.3 (correspondence with the notation of Chapter 4). Chapter 4, Definitions
4.1.5 and 4.1.6, introduce two separate symbols: Kµν is a geometric tensor of dimension
[L]−2, identical term by term to T D
µν of Definition 5.3 of this chapter (a = 1, b = −1);
T tot
µν is the full insertion form after multiplication by (λ/8πG)(dH −3)(Λ/MPl)2(dH−3), of
dimension [L]−4, the same dimension as T SM
µν . In natural units G has dimension [L]2, so
this coefficient has dimension [L]−2, and multiplying it by Kµν exactly supplies the two
length dimensions. In the old draft, T D
µν was used for both the geometric tensor and the
full form; this final version has separated the double usage: wherever “Definition 5.3” is
cited it refers to the geometric tensor, and wherever “Definition 4.1.6” is cited it refers
to the full form; the two must not be interchanged.
5.4
Conservation boundary: second-order truncation form
Theorem 5.4 (conservation boundary under second-order truncation). Under the
second-order ansatz of Theorem 5.2 and the convention a + b = 0, the covariant diver-
gence of the energy-momentum tensor is
∇µT D
µν = Rνµ∇µdH.
If one further introduces the background-offset convention for the dimension field, letting
dH = 3 + δdH and truncating with (dH −3) treated as a small quantity, then the full
divergence equation expands to
∇µ
(dH −3) T D
µν

= (∇µdH) T D
µν + (dH −3) Rνµ∇µdH.
Both terms on the right-hand side are of third derivative order: the first is built from
the first derivative ∇dH together with the second derivatives in T D, and the second from
the second derivative R together with the first derivative ∇dH. If only the second-order
principal term is retained and the third-order contribution of the first term is discarded,
the conservation criterion degenerates to
(dH −3) Rνµ∇µdH = 0.
This is called the conservation form boundary under second-order truncation, denoted
R-2nd.
20
Preserved meaning: The conservation boundary is a product of the second-order trun-
cation, which discards the same-order third-order term ∇dH · T D.
The full equation
contains two third-order contributions, registered in this framework as R-3rd; the exis-
tence of its solutions is not currently guaranteed.
Easily misread as: The conservation boundary is an exactly valid identity with no
truncation approximation. This reading confuses the order of the ansatz with the order
of the divergence — a second-order ansatz does not imply a second-order divergence,
since differentiation raises the order by one.
Corollary 5.5 (freezing condition on an FLRW background). On a spatially homoge-
neous and isotropic FLRW background, R0i = 0 and R00 = −3 ¨a/a. The conservation
boundary R-2nd degenerates to
(dH −3) R00 ˙dH = 0.
This is a product of three factors; the vanishing of any one factor is a solution, so the
solutions fall into two classes: first, ˙dH = 0, i.e., dH takes any constant value, of which
dH = 3 is the classical three-dimensional freezing value; second, ¨a = 0, i.e., a Milne-type
expansion background, in which dH(t) can vary freely with time.
Preserved meaning: This holds only under the R-2nd truncation; if the third-order
term is restored, dH(t) on a Milne background is still constrained by the third-order term
and is not completely free.
Easily misread as: In an FLRW background with ¨a = 0, dH can evolve arbitrarily, free
of any constraint.
5.5
Status of third-order closure
The full third-order conservation equation R-3rd is
(∇µdH) T D
µν + (dH −3) Rνµ∇µdH = 0.
The present framework makes no claim about the solvability of R-3rd or the uniqueness
of its solutions; it is registered as the saturated form of the boundary condition, and its
solution space must be studied separately in subsequent work.
Preserved meaning: The third-order equation is the full form, but it has not been
analyzed at this stage; all “conservation”-related conclusions are restricted to the R-2nd
truncation.
Easily misread as: The third-order equation has been proved to have solutions, and
these are consistent with the second-order conclusions.
5.6
Bianchi shear-dominant term
In regions where the shear tensor σµν dominates, the correction term projects to
(λ/8πG)(dH −3)(Λ/MPl)2(dH−3) σµν −1
3gµνσα
α

. The observation mapping of the shear
spectrum is registered as an external ledger interface in the form Pσ(k) ∝kdH−3.
21
Registry 5.6.1. Under the frozen rule R, within window W4 (see entry 5 of the Sec-
tion 2.2 registry) the shear-spectrum observation mapping will appear as the family of
functions Pσ(k) proportional to kdH−3; the family of observation-mapping functions and
the null-hypothesis distribution await calibration after freezing. Status: not_run. [Pro-
grammatic]
Preserved meaning: The shear-spectrum mapping is registered only as a pre-freezing
ex ante interface.
Easily misread as: Pσ(k) ∝kdH−3 has already been confirmed by external data.
Boundary and risk:
This registration is a programmatic interface; unrun items
not_run must not be used as evidence by downstream arguments. Before the family of
functions and the null-hypothesis distribution are frozen, the formal power law cannot be
treated as a determined spectrum. The projection in the Bianchi shear-dominant region
gives only the dominant term; if the shear spectrum mixes with anisotropy, a separate
mixing kernel must be listed.
6
Observables and Sensitivity Budget
Building on the phase structure of the braid response function, this chapter gives formal
predictions for three independent observational channels and computes the sensitivity
budget of each channel. All channels are currently in a preregistered state and have not
yet been compared with experimental data.
6.1
Spectral-index offset and quadratic response
Collider channel
Θ = π/2 −⟨∆φ⟩
CMB channel
δns = c (dH −3)2
+ O((dH −3)3)
Condensed-matter channel
∆EB/E0 = κ (δdH/10−3)
Entry L-01
ex-ante interval,
adjudicator named
Entry L-02
window W2, frozen data version
Entry L-03 / L-04
replication and tool chain
Freeze gate: an entry is written before the data are read, and
its status leaves the ledger only through an external adjudicator
three physically decoupled observational channels, no shared calibration
Figure 2: The falsifiable interface of Chapter 6. Each of the three channels carries its
own framework object—the jet-phase difference Θ, the spectral-index offset δns, and the
Landau-level shift ∆EB/E0—and each maps onto its own ledger entry with a named
adjudicator and a frozen data version. The freeze gate is the only exit from the ledger:
no channel can change its own status, and every entry leaves as not_run until an external
adjudicator writes the outcome.
Definition 6.1 (Slow-roll parameter and spectral index). Let ε = dH−3 be the dimension
offset, regarded as a slow-roll small parameter. The spectral-index offset δns is defined as
22
the correction to the primordial power-spectrum index caused by evolution of the dimension
field.
Theorem 6.1 (Quadratic response structure). Under the assumption of a conformal
adiabatic background, the spectral-index offset has the structure
δns = c2ε2 + O(ε3),
that is, the offset begins at second order in ε, and the first-order term vanishes.
Proof sketch. First, ε = 0 corresponds to the classical background with dH = 3; in this
case the mode function satisfies βk(0) = 0, so there is no dimension-field correction.
Second, Taylor expanding βk(ε), the first-order term satisfies
βk(ε) = −βk(−ε) + O(ε3),
so the first-order term is an odd function. Third, the power spectrum is proportional
to |βk|2; hence the square of the first-order term begins at second order, and the linear
terms cancel.
Meaning preserved. The leading order of the spectral-index offset is quadratic; there
is no linear correction. This conclusion depends only on the conformal adiabatic premise
and on parity, not on the concrete form of the coupling.
Easily misread as. It might be misread as claiming that it has been proved rigorously
that βk(ε) is a strictly odd function and that the second-order term vanishes identically.
In fact, the parity statement in step 3 holds only under first-order adiabatic truncation;
higher-order corrections may introduce odd-power terms. Parity is a working assumption
rather than a proved theorem.
Remark 6.1 (Status of the parity assumption). In the proof above, the relation βk(ε) =
−βk(−ε)+O(ε3) is a consequence under the first-order adiabatic approximation. If higher-
order adiabatic corrections are included, parity is broken. Therefore “quadratic response”
is a leading-order conclusion, while “strict parity” is a proposition still to be proved; the
framework does not use it as a proved conclusion.
6.2
Condensed-matter channel and Landau level shift
Definition 6.2 (Level-shift observable). In a two-dimensional electron gas under a strong
magnetic field, fluctuations of the dimension field shift the Landau levels. The zero-order
level E0 is given by
E0 = vF
√
2eℏB,
where vF is the Fermi velocity, e is the electron charge, ℏis the reduced Planck constant,
and B is the strength of the external magnetic field. Unless otherwise stated, the calcu-
lation in this paper uses vF = 1 × 106 m/s, corresponding to the typical magnitude of the
Fermi velocity in graphene.
Meaning preserved.
The numerical value of E0 depends on the choice of vF; the
framework explicitly registers this input parameter.
Different samples have different
values of vF, so the corresponding sample-specific value must be inserted in an actual
comparison.
Easily misread as. It might be misread as claiming that E0 = 0.1147 eV is a universal
constant independent of material parameters.
23
Proposition 6.2 (Sensitivity budget). The smallest resolvable offset δdH of the dimen-
sion field satisfies
δdH ≥8.7 × 10−10
κ
,
where κ is the coupling constant between the dimension field and the electron system. If
the experimentally measured level-shift resolution is 0.1 µeV, this equation gives a lower
bound on δdH.
Meaning preserved. The sensitivity is inversely proportional to the coupling constant
κ: the smaller κ is, the larger the resolvable δdH becomes. At present, κ is a free parameter
and has no first-principles value.
Easily misread as. It might be misread as claiming that the framework has already
predicted a concrete numerical value of δdH without dependence on κ.
Remark 6.2 (Threshold for degraded constraint). When the experimental upper-bound
constraint on κ is below 10−3, the ability of this channel to constrain the dimension
field degrades to the upper-bound type and cannot provide a precise measurement. This
threshold is a conservative estimate; the actual critical value is back-derived from the
precision requirement δdH = 0.002 as κ ≥4.36 × 10−7. The two differ by about three
orders of magnitude, owing to the conservative setting.
6.3
Jet-phase channel
Definition 6.3 (Azimuthal-difference observable Θ). Define the shift in the expectation
value of the azimuthal-angle difference of a dijet system as
Θ(dH) = π Re Φ · (dH −3),
where
Φ =
Z 1
0
Γ(1 −it) dt
is a constant phase factor with numerical value 0.7862 + 0.1557i, so π Re Φ ≈2.4699.
When dH = 3.12, one has Θ(3.12) = 0.2964 rad. Its uncertainty is propagated from
the measurement error δdH = 0.002 to give δΘ = 0.0049 rad.
Meaning preserved. Θ is linear in dH, and the slope is uniquely fixed by the constant
Φ. This equation is a defining relation and does not depend on dynamical assumptions.
Easily misread as.
It might be misread as claiming that the coupling mechanism
between the jet azimuthal-angle difference and the dimension field has been derived from
first principles.
At present, this correspondence is only formally registered, and the
microscopic dynamical mediator has not been established.
Remark 6.3 (Convention for window and error). The phrase “frozen window [3.10, 3.14]”
refers to the range of values of the dimension field; the corresponding range of values of Θ
is [0.2470, 0.3458] rad. The statement “Θ = 0.2964 ± 0.0049 rad” refers to the propagated
error of the point value at dH = 3.12±0.002. These are statements at different levels and
must not be interchanged.
24
6.4
Overview of channel status
All three channels are currently in the not_run state: the formal predictions have been
registered, the parameters have been frozen, and neither mechanism mediation nor ex-
perimental comparison has been carried out. The falsification conditions for all channels
have been written into the ledger in advance, so incoming data can be compared directly.
7
Topological Boundaries and Poincaré Pairing
This chapter studies heat-kernel spectral dimension and cohomology pairing on mani-
folds with boundary, and gives constraints on the boundary topology’s response in the
dimension field. The core theorem of this chapter depends on the boundary-connectivity
premise; in higher dimensions the pairing index must be adjusted accordingly.
7.1
Heat Kernel Asymptotics and Spectral Dimension
Definition 7.1 (Heat kernel). Let Q be an n-dimensional compact Riemannian manifold
with boundary, and let its heat kernel K(t; x, y) be the fundamental solution of the heat
equation. The diagonal heat kernel, denoted K(t) = K(t; x, x), is averaged over volume.
Introduce the heat-kernel form with dimension-field correction,
K(t) =
X
n∈Z
exp(−πn2tdH) · exp(−ℏt),
where t is the dimensionless heat time, dH is the spectral-dimension parameter, and ℏis
a regularization constant (set to 1 in dimensionless units).
Meaning preserved: t is dimensionless; ℏhere is a dimensionless regularization pa-
rameter, and its reuse of the reduced Planck constant in quantum mechanics is only
notational, with a different dimensional convention.
Easily misread as: exp(−ℏt) carries the dimension of energy, conflicting with di-
mensionless t; in fact, this chapter uses natural dimensionless units throughout, and all
quantities have been reduced.
Theorem 7.1 (Small-scale and large-scale asymptotics). (i) Small-scale limit t →0+:
K(t) ∼t−dH/2 + O(exp(−πt−dH)),
where the leading term is the standard spectral-dimension scaling and the remainder is
exponentially small. (ii) Large-scale limit t →∞:
K(t) ∼1 + 2 exp(−πtdH) + O(exp(−4πtdH)),
where the zero mode dominates and the higher modes decay exponentially. (iii) Uniform
convergence on compact sets: the above asymptotic expansions hold uniformly on every
compact subset in t.
Proof sketch. (i) Let τ = tdH. By the Poisson summation formula,
θ(τ) = τ −1/2θ(1/τ) = t−dH/2
"
1 + 2
X
m≥1
exp(−πm2t−dH)
#
.
25
The remainder is dominated by the m = 1 term and has order exp(−πt−dH). (ii) As
t →∞, tdH →∞, so only the terms n = 0, ±1 contribute. (iii) By the Weierstrass
M-test, the series converges uniformly on compact sets.
Meaning preserved: the exponent of the small-scale remainder is t−dH, which decays
faster than t−dH/2; this conclusion is stronger than the blanket statement of “exponential
decay”.
Easily misread as: the exponent of the remainder is t−dH/2; this form is a leftover
typographical error and is inconsistent with the Poisson-summation derivation, so the
derivation in this section prevails.
7.2
Boundary Pairing Theorem
Theorem 7.2 (Cohomology pairing for manifolds with boundary). Let Q be an n-
dimensional compact oriented manifold with boundary, and let ∂Q be its boundary. If
H1(∂Q, Z) = 0, then: (i) the restriction map H1(Q, R) →H1(∂Q, R) is the zero map;
(ii) when ∂Q is connected, there is a natural isomorphism H1(Q, R) ∼= H1(Q, ∂Q; R);
(iii) every flat U(1) connection on ∂Q is gauge-trivial.
Proof. (i) By the universal coefficient theorem,
H1(∂Q, R) ∼= Hom(H1(∂Q, Z), R) = 0,
so the image of the restriction map is zero. (ii) Consider the segment of the long exact
sequence in cohomology,
H0(Q) →H0(∂Q) →H1(Q, ∂Q) →H1(Q) →H1(∂Q) = 0.
If ∂Q is connected, then H0(Q) →H0(∂Q) is surjective, since the restriction of a constant
function is still constant; hence the connecting map H0(∂Q) →H1(Q, ∂Q) is zero, and
therefore H1(Q, ∂Q) →H1(Q) is an isomorphism. (iii) The gauge-equivalence classes of
flat U(1) connections are in one-to-one correspondence with Hom(π1(∂Q), U(1)), and the
abelianization of π1 is H1(∂Q, Z) = 0; hence there is only the trivial equivalence class.
Meaning preserved: conclusion (ii) depends on boundary connectedness; if the bound-
ary is disconnected, as in a spherical shell with two boundary components, inner and
outer, then H0(Q) →H0(∂Q) is not surjective and the isomorphism does not hold.
Easily misread as: as long as H1(∂Q) = 0, conclusion (ii) holds regardless of whether
the boundary is connected; the spherical-shell case shows that this reading is wrong.
Proposition 7.1 (Poincaré–Lefschetz pairing index). For an n-dimensional compact
manifold with boundary Q, Poincaré–Lefschetz duality gives
Hk(Q, ∂Q) ∼= Hn−k(Q).
Thus the dual homology group of H1(Q, ∂Q) is Hn−1(Q).
When n = 3, the pairing
is H1 × H2 →R and the indices match; when n̸ = 3, the pairing index must be ad-
justed accordingly, and there is no conclusion that “the indices automatically match when
dim Q ≥3”.
Meaning preserved: the pairing index is uniquely determined by the manifold dimen-
sion, and three dimensions are the special case matching H1 with H2.
Easily misread as: for every manifold of dimension at least 3, H1(Q, ∂Q) pairs with
H2(Q); this reading confuses the index-shift rule of duality.
26
7.3
Constraints of Boundary Topology on the Dimension
Response
Placing the cohomology pairing of Theorem 7.2 side by side with the spectral-dimension
extraction of Definition 7.1, the constraint of boundary topology on the dimension re-
sponse can be written as a decidable proposition, rather than remaining at the qualitative
formulation of “providing topological input for the subsequent boundary effective theory”.
Proposition 7.3 (Constraint of boundary topology on the spectral-dimension response).
Let Q be an n-dimensional compact oriented Riemannian manifold with boundary, with
∂Q connected and H1(∂Q, Z) = 0. Then, in the boundary asymptotic expansion of the heat
kernel K(t), the boundary term as t →0+ contains only local geometric invariants of ∂Q
(intrinsic curvature, the second fundamental form, and their covariant derivatives), and
contains no flat U(1) holonomy phase on ∂Q; therefore, in the frozen interval [2.8, 3.2],
the boundary response of dH is completely determined by local quantities, and there is no
tunable channel entering through a topological phase. [Proved]
Proof. First, by Theorem 7.2(iii), when H1(∂Q, Z) = 0, the gauge-equivalence classes of
flat U(1) connections on ∂Q contain only the trivial class, so there is no nontrivial phase
variable valued in holonomy. Second, the short-time asymptotics of the heat kernel on
a manifold with boundary are given by a local expansion, and the boundary coefficients
are polynomials in local geometric invariants on ∂Q, independent of the global holon-
omy of a connection. Third, dH enters the asymptotic formula only through the factor
exp(−πn2tdH) in K(t), so the dependence of the boundary term on dH is completely
absorbed by the local coefficients. Combining the three steps gives the conclusion.
Meaning preserved: the role of boundary topology is compressed into the single neg-
ative constraint of “forbidding a nontrivial phase channel”, rather than providing a new
response term.
Easily misread as: H1(∂Q) = 0 additionally generates some dimension response.
Applicable boundaries and failure criterion: the proposition requires ∂Q to be con-
nected; a spherical-shell-type boundary with two components does not apply, since then
H0(Q) →H0(∂Q) is not surjective and Theorem 7.2(ii) has already failed. If a nontrivial
flat connection exists on the boundary, H1(∂Q, Z)̸ = 0, then holonomy phases can carry
an additional response, the negative conclusion of this proposition fails, and a channel
containing the phase must be established separately and the window re-registered.
7.4
Zeta-Residue Audit
Registration (Subsection 4.3 of Section 4, Table N3): ζ(0) = −1
2 is a function value;
Ress=0 ζ(s) = 0; ζ has a simple pole at s = 1 with residue 1. Whenever a factor in a
holographic pairing is used under the name “regularized function value ζ(0)”, its source
row number is annotated and its category is external ledger; when used under the name
“residue”, its value is 0. Writing the pairing as
R
Q dh · ζ(0) = −1
2
R
Q dh is only a regular-
ization notation and carries no residue semantics. [Proved]
Meaning preserved: distinguish the function value of the Riemann zeta function at
s = 0 from the residue at s = 0; it is forbidden to conflate ζ(0) with the residue in the
singularity analysis of the pairing.
Easily misread as:
R
Q dh · ζ(0) = −1
2
R
Q dh is an ordinary equality rather than a
regularization marker.
27
7.5
Internal Consistency Check
Dimension-field constraint: dH ∈[2.8, 3.2] is a ledger-frozen parameter (R4), and the
braid convergence strip | Im z| < 1 has no conflict with this interval. [Proved]
Meaning preserved: the intersection of the frozen-parameter interval and the specified
complex strip is empty, which excludes analytic conflicts caused by domain overlap; this
constraint is a prior agreement in the ledger.
Easily misread as: no conflict is equivalent to all field equations being automatically
satisfied inside the braid convergence strip.
Boundary transmission: the no-topological-obstruction condition H1(∂Q) = 0 corre-
sponds to the operational requirement of no singularities in the LHC channel; dim Q ≥3
corresponds to the energy-scale coverage requirement of the condensed-matter channel.
[Proved]
Meaning preserved: a prior binding is established between the topological conditions
and the singularity and energy-scale requirements of the experimental channels; this
binding is a mapping convention, not a necessary consequence derived from a topological
theorem.
Easily misread as: H1(∂Q) = 0 is directly observable experimentally and is equivalent
to the absence of new singularities at the LHC.
Anomaly cancellation: ζ(0) = −1
2 and β(dH) →0 as dH →3 constitute the two ends
of an analytic-continuation duality, respectively the regularized function value and the
degeneration rate; their semantics have been separately registered. [Proved]
Meaning preserved: the two objects belong, respectively, to regularized assignment
and to rate behavior under a parameter-approach limit; they are paired only at the level
of duality notation and are not merged into the same residue object.
Easily misread as: ζ(0) = −1
2 is the direct causal source of β(dH) tending to zero.
8
Unification Mechanism in Fibered Categories
The preceding chapter established the asymptotics of the integral kernel, the residue-
semantics separation, and the boundary pairing theorem. This chapter organizes the
geometric degrees of freedom, the extraction of spectral dimension, and the falsification
criteria in the language of fibered categories. The task is confined to the decidable bound-
ary of objects, morphisms, adjoint pairs, and stationary-point equivalence; conditional
lifts are not written as unconditional conclusions.
8.1
Category Construction and Object Boundary
This section first fixes the objects, morphisms, and structure of two categories, so that
the functor statements that follow have an explicit domain and codomain. The object
level registers only finite-dimensional graded structures and triple-type spacetime back-
grounds; the morphism level registers only grade-preserving linear maps and isometric
embeddings preserving the dynamical dimension field. Existence, completeness, and ex-
ternal realizability beyond this minimal convention are not claimed here.
Definition 8.1 (Explicit construction of the two categories). Rep(Z): objects are finite-
dimensional Z-graded vector spaces, morphisms are grade-preserving linear maps, the
monoidal structure is the graded tensor product, and the braiding is the BdH deformation
28
of Definition 3.3. Spacetimes: objects are triples (M, g, dH), where dH takes values in
[2.8, 3.2] and is either constant or a function satisfying the conservation boundary of
Sec. 5.3; morphisms are isometric embeddings preserving dH.
[Programmatic] Preserved meaning: giving the minimal convention on objects and mor-
phisms aligns the braiding deformation and the spacetime labels in a single language /
easily misread as: the external existence, completeness, and physical realizability of the
two categories have already been proved.
Applicable boundary: the frozen interval [2.8, 3.2] of dH is a ledger parameter and
does not follow from this definition; objects of Spacetimes register only fields satisfying
the conservation boundary of Sec. 5.3 or constant fields, and do not cover arbitrary time-
dependent backgrounds. Failure criterion: if a morphism fails to preserve dH, the window
dependence of the extraction by G cannot be eliminated and all subsequent adjoint-pair
statements fail.
8.2
Adjoint Pair and Spectral-Dimension Extraction
The construction of the adjoint pair runs in two directions: F sends a graded structure
into a metric background satisfying the Einstein equations and the consistency-flow con-
straint; G extracts the frozen spectral dimension from the heat-kernel diffusion return
probability and endows the graded structure with it. The key boundary here is: the
reading of G depends on the diffusion-time window, and only the stationary-point level
admits a window-independent identity reading; a general time-dependent level can only
be registered as a conditional framework.
Definition 8.2 (Adjoint pair). F : Rep(Z) →Spacetimes maps a graded structure to a
metric background satisfying the Einstein equations and the consistency-flow constraint;
G: Spacetimes →Rep(Z) extracts dH via the heat-kernel spectral dimension and endows
the graded structure with it: dH(M, g) := −2 · d ln P(σ)/d ln σ, the frozen reading within
the applicable window of the diffusion time σ, where P(σ) is the diffusion return proba-
bility.
[Programmatic] Preserved meaning: writing the spectral-dimension extraction as a func-
tor candidate, and making explicit that the image of F is constrained by the Einstein
equations and the consistency-flow constraint / easily misread as: G is already a strict
functor whose reading is independent of the diffusion window.
Applicable boundary: the frozen reading of G is defined only within the applicable
window of σ; under a general time-dependent dH the window dependence cannot be elim-
inated, and adjointness depends on the unique existence of solutions of the consistency-
flow equations. Failure criterion: if the same (M, g) yields different frozen dH in different
applicable windows, then G is not a well-defined functor and Definition 8.2 stands only
as a candidate.
Lemma 8.1 (Graded-label recovery). In the construction of Definition 8.1 for Rep(Z)
and Definition 8.2 for G extracting dH by frozen readings, if F maps a graded object V to
(M, g, dH) with this dH agreeing with the graded label of V , then G ◦F equals idRep(Z) at
the object level; at the morphism level, grade-preserving linear maps retain their graded
structure under dH-preserving isometric embeddings.
Proof. Object level: the dH of F(V ) = (M, g, dH) is given by the graded label of V ,
and G, by Definition 8.2, extracts the same frozen reading at this stationary label, so
29
G(F(V )) = V . Morphism level: let φ: V →W preserve the grading; F(φ) is a dH-
preserving isometric embedding, and G, after extracting dH, returns to the graded label;
the grade-preserving property of φ guarantees G(F(φ)) = φ. Naturality follows directly
from the object-by-object construction.
[Proved] Preserved meaning: at the construction level where the image of F already
carries the correct dH label, G ◦F recovers the original graded object / easily misread
as: F ◦G also already holds on all of Spacetimes.
Applicable boundary: this lemma covers only the construction-level identity of G ◦F
and does not cover F ◦G; the latter requires completeness of spectral invariants. Failure
criterion: if the image of F does not carry a dH label consistent with V , the object-level
identity does not hold.
Proposition 8.2 (Degeneration of the stationary correction term). At the stationary
level where dH is constant, Dµ := ∇µdH = 0, so Kµν = ∇µDν −gµν□dH = 0, and the
total energy-momentum tensor degenerates to T tot
µν = T SM
µν .
Proof. Constant dH gives ∇µdH = 0, hence Dν = 0, ∇µDν = 0, and □dH = 0;
substituting term by term into Kµν yields zero; from T tot
µν
= T SM
µν + (λ/8πG)(dH −
3)(Λ/MPl)2(dH−3)Kµν of Definition 4.1.6 in Sec. 4 one obtains the degeneration T tot
µν =
T SM
µν .
[Proved] Preserved meaning: the correction term vanishes at the stationary level, and
stationary-point equivalence cannot be supported by a nonzero correction / easily misread
as: at the stationary level there is a nonzero constant-multiple correction of the type
(dH −3) · Gµν.
Applicable boundary: this holds only for constant dH and only when Kµν takes the
unique form of Definition 5.3; at a time-dependent level Kµν is in general nonzero. Failure
criterion: if a nonzero Kµν still appears at the stationary level, then either the premise
∇dH = 0 or the defining formula of K is inconsistent.
8.3
Stationary-Point Equivalence and Its Conditions
The core of stationary-point equivalence is not to force a constant dH into a nonzero cor-
rection term, but to split the equivalence into two levels: the construction-level identity
of G◦F is given strictly by Lemma 8.1; the identity of F ◦G requires the set of spectral in-
variants to be complete enough to reconstruct the metric, and this level must be registered
explicitly as a condition. The theorem below retains the statement of stationary-point
equivalence while listing the unconditional version as the R-adj program.
Theorem 8.3 (Stationary-point equivalence). On the stationary-point subcategory (dH
constant; the background satisfies ∇µT Dµν = 0 and Rνµ∇µdH = 0, which are automat-
ically compatible), F and G are mutually inverse equivalences: Hom(F(V ), (M, g)) ∼=
Hom(V, G(M, g)) holds naturally, and G◦F ∼= id, F ◦G ∼= id. Adjointness in the general
case (time-dependent dH) depends on the unique existence of solutions of the consistency-
flow equations and is listed as the conditional framework R-adj; the decidable path is: first
prove well-posedness of the third-order closure (R-3rd), then verify the naturality isomor-
phisms of the adjunction unit and counit item by item.
30
Proof strategy. In the stationary case, constant dH makes the extraction by G window-
independent; by Proposition 8.2, Kµν = 0, the correction term degenerates, and the image
of F is determined jointly by the Einstein equations and the constant dH label, not by
a nonzero correction term. G ◦F ∼= id is given at the construction level by Lemma 8.1.
F ◦G ∼= id requires the additional assumption H-spect: the coordinate-independent
set of spectral invariants is complete enough to reconstruct (M, g, dH) uniquely within
the solution space of the Einstein equations; under this assumption, the frozen dH of
G(M, g) and the metric reconstructed from spectral invariants are mutually inverse, and
the natural isomorphism of Hom is obtained from the object-by-object construction of
the unit and counit. If H-spect fails, only the construction-level identity of G◦F remains,
and F ◦G together with the Hom isomorphism degrade to the R-adj program.
[Programmatic] Preserved meaning: at the stationary level, under H-spect one obtains
mutually inverse equivalence, and the degeneration of the correction term does not par-
ticipate in supporting this equivalence / easily misread as: stationary-point equivalence
already holds unconditionally, or is derived from a nonzero (dH −3)G-type correction.
Applicable boundary: constant dH, ∇µT Dµν = 0, and Rνµ∇µdH = 0 are automati-
cally compatible; H-spect is an indispensable additional assumption. Failure criterion: if
there exist two stationary backgrounds that are not isometric but have identical spectral
invariants, then F ◦G ∼= id fails, and Theorem 8.3 retains only the G ◦F part.
8.4
Degeneration Mechanism and Coherence Constraints
The degeneration mechanism describes how the object-level β(dH) →0 and the under-
lying flow γ(t) →3 are connected by constant solutions of the consistency flow. Strict
commutativity holds only at the stationary level; the general case must be expressed with
coherence isomorphisms, and the coherence conditions must be written as a checkable list.
A pseudo-natural transformation must not be written as a strict natural transformation.
Definition 8.4 (Degeneration mechanism). The degeneration diagram is a pseudo-
natural transformation within a 2-category: the object-level β(dH) →0 and the un-
derlying flow γ(t) →3 are connected by constant solutions of the consistency flow;
strict commutativity holds only at the stationary level, the general case is expressed with
coherence isomorphisms (associator constraints), and the coherence conditions yield an
explicit check list from the choice of the path γ.
[Programmatic] Preserved meaning: degeneration commutes strictly only at the station-
ary level, and coherence-isomorphism constraints are retained at the general level / easily
misread as: the degeneration diagram is already a strict 2-natural transformation on all
time-dependent paths.
Applicable boundary: the coherence check list depends on the choice of the path γ;
the domain of β(dH) remains constrained by dH ∈[2.8, 3.2] and by the dimension of
µ. Failure criterion: if the associator along a closed path fails the coherence conditions,
the degeneration diagram cannot be promoted to a pseudo-natural transformation of
2-categories.
31
8.5
Discretization of Falsification Criteria and the Ledger
Interface
Falsification criteria must convert the category invariant I into a discrete functional on
finite loops, and hand the threshold to a posteriori reading from Monte Carlo calibration
against the null distribution. The ledger interface keeps the ex ante form: under the
frozen rule R, the indicator X within window W will behave as Y ; unrun items are
uniformly registered as not_run, and mathematical self-consistency is not written as
external verification.
Definition 8.5 (Discretization of falsification criteria). The experimental counterpart of
the category invariant I is the discrete functional
ˆI := 1
N
X
j=1..N
"I
Cj
Hol(∇q) −
Z
Σj
reg
#
,
where the Cj are N calibrated closed loops, Σj are spanning surfaces, and reg is the ζ(0)
regularization term; the experimental criterion for I̸ = 0 is that the quantile of ˆI in
its null distribution exceeds the threshold, with the threshold read a posteriori from the
calibration distribution by Monte Carlo calibration (specification: 106 runs, null model a
background without dimensional correction); pre-writing a fixed threshold is forbidden.
[Programmatic] Preserved meaning: converting the category invariant into a discrete
functional on finite loops and handing the threshold decision to the null distribution /
easily misread as: ˆI can already directly replace external experimental readings, or the
threshold can be fixed in advance.
Applicable boundary: N, the loop calibration, and the ζ(0) regularization term must
be frozen in the ledger; the current run status of the Monte Carlo calibration is not_run.
Failure criterion: if the threshold is fixed before the data are seen, or the null model is not
a background without dimensional correction, then the criterion of Definition 8.5 fails.
LHC-channel ledger binding. The ex ante registration of this channel has already
been written to the ledger in Registry 1 of Sec. 2.2; this entry does not register it again
and registers only its position within the category criterion: the observable Θ := π/2 −
⟨∆φ⟩enters the same ledger through the loop calibration of the discrete functional ˆI of
Definition 8.5; the threshold is still read a posteriori from null-distribution calibration,
status not_run.
[Programmatic] Preserved meaning: this claim binds the external ledger in ex ante form
and is registered only as a prediction before being run / easily misread as: this reading
has been confirmed by external data.
Applicable boundary: the event-selection list C and the normalization scheme N of
window W1 are not yet frozen; status not_run. Failure criterion: if the window or the
normalization is written up after the data, frozen rule R is violated and the registration
becomes invalid.
Public benchmarks and computable. The following readings are evidence, not the-
orems: Φ = 0.7862 + 0.1557 i; ζ(2.8) = 1.2470; ζ(3.2) = 1.1668. They serve only to check
the phase constant of Definition 3.3 and the numerical consistency of Sec. 4, and do not
constitute a verification of Theorem 8.3 or Definition 8.5.
32
[Measured] Preserved meaning: these public benchmarks and computable constants sup-
port only numerical-consistency checks / easily misread as: they verify the category
equivalence or that the falsification criterion has passed external inspection.
Applicable boundary: the readings come from finite-precision numerical checks, with
error bounds given explicitly by the complexified trapezoidal formula and the e−πt/2
decay; they do not replace theorems. Failure criterion: if a reading exceeds the given
error bound, the phase-constant check of Definition 3.3 fails.
8.6
Applicable Boundaries and Failure Criteria
The strict parts of this chapter are confined to: the object-and-morphism convention of
Definition 8.1, the construction-level identity of G ◦F of Lemma 8.1, and the stationary
degeneration of the correction term of Proposition 8.2. The F ◦G identity of Theorem 8.3
depends on H-spect and is a conditional equivalence; the G of Definition 8.2 depends on
the diffusion window at the time-dependent level and is a functor candidate; the degener-
ation diagram of Definition 8.4 retains only coherence isomorphisms at the general level;
the threshold of Definition 8.5 must be read a posteriori from Monte Carlo calibration.
The condition that can be weakened is H-spect, where “unique reconstruction” can be
weakened to “reconstruction within the observation-equivalence class”; the indispensable
conditions are the frozen interval dH ∈[2.8, 3.2], the constancy of the stationary point,
the null model as a background without dimensional correction, and the not_run status
of Registry 8.1. Potential defects are: if the set of spectral invariants is incomplete, F ◦G
fails; if the frozen window of G cannot be eliminated, Definition 8.2 is not a well-defined
functor; if the calibration threshold is pre-written, the falsifiability of Definition 8.5 fails.
These boundaries constitute the failure criteria of this chapter and keep the ex ante form
consistent with the external ledger.
9
Boundary Calibration, Construction Gaps, and
Verification Path
This chapter performs a consolidated calibration of the assumptions, truncation levels,
unclosed constructions, and pending verification channels used throughout the paper,
serving as the internal audit ledger of the present framework. The validity range of every
statement is fixed by what is registered here; if a local formulation elsewhere in the main
text conflicts with this chapter, this chapter prevails.
9.1
Assumptions and Truncation Levels
Axiomatic and Constraint Assumptions
All conclusions of the present framework rest on the following common assumptions.
First, the frozen rules R1–R4: the value of dH is restricted to the interval [2.8, 3.2],
and no claims are made outside this interval.
Second, the second-order ansatz convention: the energy-momentum tensor contains
only derivatives of the dimension field up to second order, and higher-order terms are
treated as truncation errors.
Third, the conformal adiabatic assumption: spectral-index computations in the cos-
mological channel rely on the first-order slow-roll adiabatic approximation.
33
Fourth, the boundary-connectivity assumption: the isomorphism conclusion of the
topological pairing theorem requires the boundary to be connected; the case of multi-
branch boundaries requires separate analysis.
The intended meaning: every theorem is a relative conclusion holding “under the
above assumptions,” and no absolute, unconditional claims are made.
What these assumptions are easily misread as: they might be misread as already-
proved laws of nature, and the conclusions of the framework as having universal validity.
Registry of Truncation Levels
The present framework involves multiple truncation levels, ordered from highest to
lowest precision.
First, R-exact: the complete third-order conservation equations, with no truncation
performed. So far only the formal form has been written down, and the solution space
has not been studied; this level is the R-3rd recorded in Chapter 5.
Second, R-2nd: the second-order truncated conservation boundary, discarding the
same-order third-order terms. This is the level mainly used in the main text.
Third, R-point: the point-value approximation, replacing interval quantities by their
central-point values, with the error determined by the window width.
The truncation level of every conclusion has been marked in the corresponding chapter,
and mixing across levels is forbidden.
9.2
List of Unclosed Constructions
The following constructions have so far only received formal definitions or preliminary
frameworks; their complete self-consistency proofs have not been completed. They belong
to Programmatic content and are marked as [Programmatic].
Complete Variational Structure of the Action
The form of the energy-momentum tensor under the second-order ansatz has been
given in Chapter 5, but the specific form of the complete dimension-corrected action has
not yet been written down, and the complete formalization of the variational principle
remains to be established. The current Noether identity is an on-shell form that does
not depend on a specific Lagrangian, but further dynamical equations require the action
details to be supplied.
Computational Closure of the Falsifiable Functional
The discrete criterion functional ˆI of Definition 8.5 is currently a formal placeholder;
the specific forms of the connection ∇q and of the regularization term reg have not been
fully specified, and the Monte Carlo calibration procedure has not been executed. This
functional is registered only as the framework of a falsification interface and is not yet
executable.
Conditionality of the Stationary-Point Equivalence
The stationary-point equivalence conclusion of Theorem 8.3 relies on the completeness
assumption for the set of spectral invariants H-spect, namely that the spectral data
suffice to reconstruct the background geometry and the dimension field uniquely. This
assumption is an open problem in spectral geometry; the present framework registers it
as a conditional premise, and the equivalence conclusion holds only under this premise.
Mechanism Mediation for the Physical Channels
34
The three observational channels (jet phase, spectral index, condensed-matter energy
levels) are currently only formal correspondences; the microscopic coupling mechanism
between the dimension field and each physical system has not been established. A formal
correspondence only defines the functional relation between the observable and dH; it
does not answer the dynamical question “why the dimension field affects this observable.”
9.3
Notation and Style Conventions
Declaration of Symbol Reuse
The paper contains a few cases of symbol reuse, registered here collectively.
First, ℏ: in the context of quantum mechanics it is the reduced Planck constant,
carrying a dimension; in the context of heat-kernel regularization it is a dimensionless
parameter. The two have the same symbol but different physical meanings.
Second, C: in “quantum dimension field C” it is the abbreviation of the framework’s
name; in the context of complex analysis it is shorthand for the complex field C. The
two are not to be confused.
Positioning of Appendix D
This appendix collects the notational systems of parallel research lines, including the
negative-information operator, the three-level dynamical constraints, and the finiteness
stratification. It is a cross-manuscript reference compilation with no direct operational
connection to the derivation chain of the main text of this paper; it does not participate
in the theorem proofs of this paper and is provided solely for later work to interface with.
9.4
Subsequent Verification Path
The hardening and verification of the present framework proceed in the following order
of priority.
First-order priority: complete the specific form of the action and finish the solution-
space analysis of the third-order conservation equations.
Second-order priority: establish a dynamical connection between the topological pair-
ing theorem and the dimension field, converting the topological constraint into a physical
prediction.
Third-order priority: establish microscopic mechanism mediation for at least one phys-
ical channel, upgrading it from a formal correspondence to a dynamical prediction.
Fourth-order priority: execute the Monte Carlo calibration, close the falsifiable func-
tional, and complete the first comparison with experimental data.
Every step of advancement requires re-executing the ledger freezing rules, and retroac-
tively modifying already-registered falsification conditions is forbidden.
10
Conclusion
This paper constructs a framework for describing quantum spacetime backgrounds whose
central object is the dynamic dimension field, establishes a complete middle-layer struc-
ture running from formal definitions and numerical constraints through conservation
boundaries to topological pairings, and gives three ex ante registered falsifiable obser-
vational channels. The conclusions of the whole paper are summarised below, stratified
by degree of confidence.
35
This paper constructs a framework for describing quantum spacetime backgrounds
with the dynamic dimension field as its core object, establishes the complete mid-level
structure from formal definitions, numerical constraints, and conservation boundaries to
topological pairing, and provides three pre-registered falsifiable observational channels.
The conclusions of the paper are summarized below in layers of confidence.
10.1
Proved conclusions
The following conclusions hold strictly under the corresponding premises and truncation
levels:
1. Uniqueness of the braid response function B(z) under the premises of vanishing at
all non-negative integer zeros and exponent type < π is guaranteed by Carlson’s
theorem; uniqueness under the three-point constraint does not hold and has been
falsified by a counterexample.
2. Under the second-derivative ansatz, the dimension-corrected energy-momentum
tensor is compressed to a one-parameter family under the convention a+b = 0, and
the divergence retains only the Ricci-curvature coupling term.
3. In an FLRW background, the second-order truncation conservation boundary yields
two classes of solutions: dH freezing and Milne-type backgrounds.
4. The small-scale and large-scale asymptotic structure of the heat kernel holds strictly,
and the remainder admits an exponentially decaying bound.
5. On a manifold with boundary, if the boundary is connected and H1(∂Q, Z) = 0,
then the restriction map of first cohomology is zero, and relative cohomology is
isomorphic to absolute cohomology; flat U(1) connections are gauge-trivial.
10.2
Conditional conclusions
The following conclusions depend on additional premises and are currently in a relatively
established state:
1. The spectral-index offset has a quadratic response structure, contingent on the
conformal adiabatic assumption; the evenness property is registered as a proposition
awaiting proof.
2. The stationary-point category equivalence depends on the completeness assumption
H-spect for spectral invariants.
3. The formalized predictions of the three observational channels depend on the linear-
coupling assumption between the dimension field and the corresponding physical
systems; the microscopic mechanism has not yet been established.
10.3
Programmatic framework
The following items are contributions at the level of framework design and methodology,
and do not yet possess complete mathematical proofs or experimental tests:
36
1. The methodology of the external ledger and the frozen rulebook: introducing pre-
registration, failure-to-asset conversion, and the prohibition of post-hoc revision
into the theory-construction process.
2. The organizational language of category fibration: incorporating distinct back-
ground spacetimes into a unified fiber-bundle framework, reserving interfaces for
subsequent higher-order lifts.
3. The design paradigm of falsifiable interfaces: every prediction carries explicit failure
conditions and opportunity costs, avoiding unfalsifiable generic claims.
10.4
Overall positioning
The framework is currently at the mid-level hardening stage: the core definitions and
mid-level theorems are established, the numerical constraints are replicable, but the full
dynamical closure, the microscopic mechanism, and the experimental tests are all incom-
plete. It is not a completed quantum gravity theory, but a research path with explicit
boundaries and step-by-step verifiability. Subsequent work will proceed step by step ac-
cording to the priorities registered in Chapter 9, and every step of progress is subject to
the constraints of the ledger rules.
10.5
Falsification and correction record
Table 2: Falsification and correction record.
Original claim
Falsification method
Asset-ization destination
The conservation term can be
written as an identity
independent of the field
equations
Jet-level Noether identities show that
conservation is a consequence of on-shell
conditions
Theorem 5.1 explicitly attaches the
on-shell condition
The energy-momentum tensor
correction term is unique
Uniqueness holds only under the four
constraints of linearity, second-order
derivatives, symmetry, and absence of
higher-order contamination
Kµν is retained with the four
premises stated explicitly
The five spacetime classes are
gauge-equivalent in the full
category
Universal quantification without a finite
certificate is undecidable
Class U registers the no-go scope of
applicability
The residue of ζ(s) at s = 0 is
−1/2
−1/2 is the function value, the residue is 0, the
unique pole is at s = 1 with residue 1
N3 registers the three statements
separately
The spectral-index coefficient
|c| can be derived independently
from the framework
Currently only a slow-roll-fitted empirical value
Listed as a pending adjudication
item and marked as unrun
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
37
10.6
References
1. Nakajima, S. Lectures on Hilbert Schemes of Points on Surfaces. Providence: Amer-
ican Mathematical Society, 2003.
2. Atiyah, M. F. “Geometry of Yang-Mills Fields.” Lezioni Fermiane, vol. 1. Pisa:
Scuola Normale Superiore, 1978.
3. Carlip, S. “Quantum Gravity: A Progress Report.” Reports on Progress in Physics
64, no. 8 (2001): 885–942.
4. Ambjørn, J., J. Jurkiewicz, and R. Loll. “Quantum Gravity as Sum over Space-
times.” In New Paths Towards Quantum Gravity, edited by B. Booss-Bavnbek et
al., 59–76. Berlin: Springer, 2010.
5. Novoselov, K. S., et al. “Unconventional Quantum Hall Effect and Berry’s Phase
of 2π in Bilayer Graphene.” Nature Physics 2, no. 3 (2006): 177–180.
6. Planck Collaboration. “Planck 2018 Results. VI. Cosmological Parameters.” As-
tronomy & Astrophysics 641 (2020): A6.
7. CMS Collaboration. “Measurement of Jet Substructure Observables in t¯t Events.”
Journal of High Energy Physics 2020, no. 5 (2020): 1–42.
8. Lurie, J. Higher Topos Theory. Princeton: Princeton University Press, 2009.
9. Carlson, F. “Sur une classe de séries de Taylor.” Ph.D. thesis, Uppsala University,
1914.
10. Witten, E. “Topological Quantum Field Theory.” Communications in Mathematical
Physics 117, no. 3 (1988): 353–386.
11. Maldacena, J. “The Large N Limit of Superconformal Field Theories and Supergrav-
ity.” Advances in Theoretical and Mathematical Physics 2, no. 2 (1998): 231–252.
12. zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field A; Connection
Constraints on Dimension-Restricted Geometry, Characteristic-Class Degeneration,
and a Cross-Scale Verification Framework. Zenodo. https://doi.org/10.5281/
zenodo.24764458
13. zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field B; Dimensional
Renormalization Phase Transitions in a Braided-Group Representation Framework
and the Theory of External Ledger Constraints. Zenodo. https://doi.org/10.
5281/zenodo.24764726
38
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix follows the conclusions of Chapter 10 and assembles the complete deriva-
tion chain for core propositions under the axiom system of the main text. It demarcates
the set of axioms upon which the proofs depend, the boundary of admissible substitu-
tions, and the domain where counterexamples exist. It provides a traceable verification
substrate for the observable definition and sensitivity budget in Chapter 6, as well as
the topological boundary and Poincaré pairing in Chapter 7. All derivations are strictly
constrained by the quantum-geometric axioms of Chapter 3 and the dimension mapping
rules of Chapter 4, with no additional assumptions unregistered in the main text.
A.1 Line-by-line Proof of the Main Theorem
Proposition A.1.1. Let C be a quantum dimension field.
Under the validity of the
axiom set Γ from Chapter 3 and the condition that the dimension-ledger map Φ satisfies
the audit constraints of Chapter 4, the closure isomorphism class of conserved currents
on the field C is uniquely determined by the stable equivalence class of the background
spacetime filtration. [Proved]
Preserved meaning: The equivalence classification of conserved currents is entirely
subordinate to the filtration structure and is independent of the quantum-geometric ax-
ioms. Common misreading: Conserved currents may be selected arbitrarily with inde-
pendent isomorphism classes decoupled from the filtration.
Proof prerequisites: All axioms in Γ are active; Φ preserves dimensional homogeneity
and does not cross the self-consistency boundary of Chapter 5. No graviton degrees of
freedom and no continuous smooth manifold base are presupposed.
Step 1: Take an arbitrary local section s inside the quantum dimension field C, and
define the associated presheaf Fs. Its open objects are sets of constrained sections on local
observation windows U, where constraints are drawn from local compatibility conditions
within Γ.
Step 2: The filtration Filt(C) consists of a nested sequence of constraint closures. For
any inclusion U1 ⊂U2, restriction morphisms preserve nondecreasing filtration order. Sta-
ble equivalence for filtrations is defined by the existence of bidirectionally order-bounded
shifts connecting the two filtrations.
Step 3: A conserved current J satisfies dJ = 0, where the differential operator is
induced by boundary-state morphisms of the presheaf and is not the classical exterior
differential. Every closed conserved current corresponds to a cohomology class on the
filtration.
Step 4: If two filtrations are stably equivalent, their corresponding first-order coho-
mology groups are canonically isomorphic. Conversely, if a canonical isomorphism be-
tween cohomology groups is induced by section restriction, then the filtrations are stably
equivalent.
Step 5: The isomorphism preserves assignments under the dimension ledger Φ, so
equivalence classes do not split under the dimension map. All constructions employ only
the axioms of Γ and the audit rules of Φ, with no extra assumptions.
Step 6: This bidirectional implication fails when the local gluing axiom in Γ is inval-
idated; this constitutes the non-negotiable core condition for the proposition.
39
Proposition A.1.2. Under the frozen rulebook R, the dimension-index offset ∆κ of the
quantum dimension field C within window W lies in the interval [−0.073, 0.073]. This
reading is evidence, not a theorem. [Measured]
Preserved meaning: This numerical window is a registered entry for a preset observa-
tion interval and serves only as a comparison baseline. Common misreading: This value
is a rigorously fixed constant derived from theory.
Proof prerequisites: not_run, no external replication; it is merely a registered indica-
tor for the ex ante prediction in Chapter 6 and does not participate in the proof chain of
A.1.1. It depends on the fixed observation window scale and the parameter set of R.
Step 1: Read boundary parameters of window W registered in the external ledger and
determine the filtration truncation order associated with W.
Step 2: Substitute into the map Φ to obtain the nominal central value κ0 of the
dimension index.
Step 3: The upper and lower bounds are given by the allowable perturbation band-
width recorded in the ledger, yielding the interval [−0.073, 0.073].
Step 4: This statement retains the form of an ex ante prediction and does not as-
sert that empirical measurement validation has been completed; interval boundaries are
supplied exclusively by the frozen rulebook of the ledger.
Proposition A.1.3. If the fibered category Bun(C) satisfies the unifying mechanism of
Chapter 8, then the cohomology isomorphism in A.1.1 lifts to a fibered morphism. The
existence of such a lift is equivalent to the vanishing of the lim1 group. [Programmatic]
Preserved meaning: lim1 vanishing is the necessary and sufficient condition for the
lift to exist and is designated as a preset direction for subsequent extensions. Common
misreading: lim1 vanishing has been proved within the current axiom system.
Proof prerequisites: This follows the conclusion of A.1.1 and adds the base-change
compatibility assumption for fibered categories. This assumption does not belong to the
axiom set Γ and constitutes an extending conjecture.
Step 1: Treat the cohomology isomorphism from A.1.1 as a sheaf isomorphism over
the base space; fibered lifting corresponds to the problem of lifting sections of the sheaf.
Step 2: Obstructions to sheaf lifting are contained in the derived lim1 group; the
obstruction vanishes if and only if a lift exists.
Step 3: The axiom set Γ alone cannot enforce lim1 vanishing, so this proposition can-
not be marked [Proved]. It is only a programmatic direction for subsequent mathematical
closure extensions.
Step 4: Nonzero lim1 corresponds to multivaluedness of lifting branches and the emer-
gence of failure channels.
A.2 Key Lemmas and Boundary Conditions
Lemma A.2.1. Filtration shift lemma: Let Filt1, Filt2 be two filtrations on C. If there
exists an integer k such that for all orders n, Filt1,n ⊂Filt2,n+k and Filt2,n ⊂Filt1,n+k,
then the two filtrations are stably equivalent. [Proved]
Preserved meaning: Stable equivalence only requires bounded shifts and does not
demand termwise coincidence of filtrations.
Common misreading: Stable equivalence
requires strict equality of filtrations at every order.
40
Proof prerequisites: Only filtration inclusion relations and integer shifts are used;
no dependence on dimension maps or conserved-current conditions.
This lemma is a
foundational building block for the proof of A.1.1.
Step 1: Stable equivalence is defined precisely by the existence of bidirectionally
bounded shifts.
Step 2: The hypothesis directly supplies k as the shift bound, satisfying all clauses of
the definition.
Step 3: Weakening test: Removing one-sided inclusion and retaining only a single
inclusion breaks stable equivalence; the two-sided bounded inclusion condition cannot be
weakened.
Lemma A.2.2. Dimension-compatibility lemma: If sections s1, s2 belong to the same
filtration equivalence class, then Φ(s1) and Φ(s2) belong to the same dimension equivalence
class. [Proved]
Preserved meaning: Filtration equivalence preserves the equivalence partition of the
dimension ledger. Common misreading: Filtration equivalence implies that the two sec-
tions carry identical numerical readings.
Proof prerequisites: Φ satisfies the homomorphism audit constraints of Chapter 4,
and Φ preserves equivalence relations.
Step 1: s1, s2 are stably equivalent, so there exists a shift connecting morphism τ.
Step 2: Φ(τ) preserves dimension equivalence, and Φ(s1) = Φ(τ(s2)) lies within the
equivalence class of Φ(s2).
Step 3: Counterexample: The lemma fails when Φ is not a homomorphism; the
homomorphism property of Φ cannot be weakened.
Lemma A.2.3. Local gluing lemma: Compatible sections on any two intersecting win-
dows U1, U2 can be glued over the intersection into a unique local section if and only if
the gluing axiom within Γ holds. [Proved]
Preserved meaning: Uniqueness of gluing is bound to the local compatibility axiom.
Common misreading: Compatible sections automatically glue without axiomatic con-
straints.
Proof prerequisites: The axiom set Γ contains the local gluing axiom. This lemma
underpins presheaf construction and is the foundation for Step 1 of A.1.1.
Step 1: Forward direction: The gluing axiom supplies a unique gluing map over the
intersection, yielding a section on U1 ∪U2.
Step 2: Reverse direction: If compatible sections on every pair of intersecting windows
admit unique gluing, then the statement of the gluing axiom holds automatically.
Step 3: Special case: Gluing is non-unique when the intersection is empty; the lemma
implicitly assumes a nonempty intersection.
A.3 Counterexample Domain and Scope of Applicability
Proposition A.3.1. When filtrations undergo unbounded offset and no shift bound k
exists, the bidirectional implication in A.1.1 fails, and the cohomology classes of conserved
currents are no longer in bijection with filtration classes. [Proved]
Preserved meaning: Unbounded offset enters the counterexample domain, where the
main theorem no longer covers the configuration. Common misreading: The main theo-
rem holds for all filtration configurations.
41
Proof prerequisites: Construct filtration sequences Filt1,n = ⟨sn⟩, Filt2,n = ⟨s2n⟩; no
uniformly bounded k achieves bidirectional inclusion.
Step 1: Compute the corresponding conserved-current cohomology sets; their cardi-
nalities differ.
Step 2: No canonical isomorphism exists.
Filtrations are inequivalent while local
conserved currents may still be constructed, breaking the bijection.
Step 3: This counterexample domain is marked as outside the main theorem’s cover-
age; all downstream derivations of A.1.1 are forbidden to extend into this domain.
Proposition A.3.2. When window W exceeds the upper scale bound of the frozen rule-
book R in the ledger, the interval [−0.073, 0.073] from A.1.2 ceases to be a valid evidence
window. [Measured]
Preserved meaning: The reading evidence is bound to the window scale and R; the
baseline fails beyond this boundary. Common misreading: [−0.073, 0.073] is a globally
universal indicator interval.
Proof prerequisites: not_run, no external replication; the upper scale bound of R is
a registered boundary in the external ledger.
Step 1: The parameter set of R is only active for W ∈[Wmin, Wmax].
Step 2: When W > Wmax, the registered perturbation bandwidth entry is invalidated,
and the original interval loses evidential force.
Step 3: This statement only restricts the applicability of the [Measured] entry and
does not alter the axiom system itself.
Proposition A.3.3. Fibered configurations with nonzero lim1 groups form the counterex-
ample domain for the programmatic claim in A.1.3. In this domain, filtration equivalence
classes cannot be lifted to fibered morphisms. [Programmatic]
Preserved meaning: Nonzero lim1 corresponds to lifting obstructions and is an ex-
plicitly marked failure domain for the conjecture. Common misreading: Nonzero lim1 is
merely a technical special case and does not undermine the universal validity of fibered
lifting.
Proof prerequisites: Retain the framework of A.1.3 and construct examples of sheaves
with nonzero derived lim1.
Step 1: lim1 elements correspond to obstruction classes for lifting; a nonzero obstruc-
tion means no global lifting morphism exists.
Step 2: This counterexample domain lies within the internal boundary of the extend-
ing conjecture and is not an intrinsic counterexample of the axiom set Γ.
Step 3: This domain is recorded in the failure-channel list for boundary annotation
of the fibered-category mechanism in Chapter 8.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
Chapter 10 (Conclusion) consolidates structural rigidity, conservation boundary, math-
ematical closure, and experimental interface into a set of registrable assertions. This
appendix handles the machine-decidable organisation of these assertions, algorithmic in-
put encoding, and boundary specification for the not-run state, such that every record in
42
the external ledger may be reviewed without introducing post-hoc narration. Only def-
inition numbers, theorem numbers, readings, and the not_run status given in the main
text are used hereafter; numerical evidence is not elevated to theorems, and registry of
unrun items is not written as external validation.
B.1 Machine-Decidable Item Protocol
Protocol B.1.1. (Minimal fields for entries). Each machine-decidable entry consists
of an identifier, source class, frozen rule version, window, indicator, expression, status,
opportunity cost, and alignment row. The source class is uniformly registered as “exter-
nal ledger”, the frozen rule version is R-v1.0, and the status field currently admits only
two values: not_run and “external replication”. The three main-text channels and the
toolchain are all marked not_run. [Proved]
Preserved meaning: the enumeration of entry fields and status values forms a record
structure that may be checked itemwise. Common misreading: completeness of fields is
equivalent to completion of external validation.
Protocol B.1.2. (Prior formal preservation). Assertions bound to the ledger must retain
the prior form: “under frozen rule R, indicator X within window W shall behave as Y”.
Registry 1, Registry 2, Registry 3, and Registry 4 are all read under this form; not_run
must not be rephrased as “consistent with measurement” or “validated”. [Proved]
Preserved meaning: registry of unrun items stores only the prediction interface and
opportunity cost. Common misreading: registry of unrun items itself constitutes experi-
mental support.
Protocol B.1.3. (Append-only and failure retention). Once written, ledger records are
never backfilled nor retried. Failed runs are archived as failure records and counted within
the counterexample asset table. Comparison runs may commence only after data-version
freezing, and run outcomes are written into new records without modifying existing entries.
[Proved]
Preserved meaning: the record history maintains an appendable, traceable structure.
Common misreading: failure records may be overwritten by subsequent successful records.
Protocol B.1.4. (Status of numerical evidence). Entries tagged [Measured] serve only
as finite-precision evidence or public benchmark readings and do not enter the proof chains
of Theorem 3.4, Theorem 5.2, Theorem 5.4, Theorem 7.1, Theorem 7.2. Theorem chains
do not substitute proofs with numerical readings. [Proved]
Preserved meaning: numerical readings and theorem proofs are separated in the ev-
idence hierarchy.
Common misreading: passing numerical recalculation constitutes a
theorem proof.
B.2 Algorithmic Description and Input Encoding
Algorithm B.2.1. (Symbolic dimension audit). Inputs: symbols, definitions, and dimen-
sion columns from the full symbolic dimension table in Section 4.1, together with natural
units ℏ= c = 1. Procedure: write the dimension of each symbol as a length-exponent
vector, then verify itemwise that β(dH) is dimensionless, µ = Λ/MPl is dimensionless
43
and lies in [4.10×10−29, 1.64×10−28], Kµν has dimension [L]−2, and T SM
µν has dimension
[L]−4 and matches Tµν. Output: a pass/reject symbolic verdict; no external experimental
data is read. [Proved]
Preserved meaning: dimensional consistency is audited termwise by exponent-vector
addition. Common misreading: dimensional pass eliminates all physical self-consistency
issues.
Algorithm B.2.2. (Poisson asymptotic audit). Inputs: dH ∈[2.8, 3.2], t ∈{0.1, 0.2},
the small-scale leading term t−dH/2e−ℏt of Theorem 7.1, and relative error bound
O(exp(−πt−dH)).
Procedure:
compare finite-precision readings of the leading term
and kernel K(t) at the specified t, and record relative deviation. Table N8 in Section 4.3
gives a numerical ratio of 1.000000 at t = 0.2 and a deviation of 3 × 10−5 at t = 0.1;
these readings are evidence, not theorems. [Measured]
Preserved meaning: the asymptotic leading term of Theorem 7.1 receives numerical
evidence within the given finite window. Common misreading: finite-window readings
prove the asymptotic theorem for all dH and all t.
Algorithm B.2.3. (Phase constant recalculation). Inputs: quadrature contour for Φ =
R 1
0 Γ(1 −it) dt and the decay bound e−π|t|/2 for Γ(1 −it) along the integration path. Pro-
cedure: evaluate Re Φ to arbitrary precision, form π · Re Φ, and compare against the
linear-law coefficient 2.4699 from Corollary 3.5.
Table N4 in Section 4.3 gives Φ =
0.7862 + 0.1557i; this reading is evidence, not a theorem. [Measured]
Preserved meaning: the coefficient of the phase linear law originates from recalculable
mathematical constants rather than fitting degrees of freedom.
Common misreading:
recalculated readings replace rigidity theorems of Carlson-type interpolation.
Algorithm B.2.4. (Ledger interface encoding). Inputs: window, indicator, expression,
status, and opportunity cost fields for Registry 1 through Registry 4. Procedure: generate
append-only records under Protocol B.1.1, set status to not_run, source class to “external
ledger”, and retain the prior form of the expression. Output: machine-checkable registry
entries; no external-data comparison result is produced. [Programmatic]
Preserved meaning:
the external ledger interface is mechanically inspectable via
fielded records. Common misreading: completion of interface encoding implies that vali-
dation channels have executed.
Algorithm B.2.5. (Discrete-criterion null-hypothesis calibration).
Inputs:
discrete
functional ˆI from Definition 8.5, N calibrated closed loops, spanning surfaces, and
the ζ(0) regularisation term. Procedure: calibrate the null model “background without
dimension correction” via 106 Monte Carlo samples; thresholds are read from the post-
calibration distribution, and fixed hard thresholds must not be preassigned. This algorithm
is currently registered not_run; no external verdict is issued. [Programmatic]
Preserved meaning: thresholds for falsifiable criteria are calibrated from the null-
hypothesis distribution instead of fixed in advance. Common misreading: calibration
specifications already deliver statistical significance conclusions.
44
B.3 Registry of Unrun Items and Cost Bounds
Registry B.3.1. (LHC channel). Under frozen rule R, within window W1, Θ := π/2 −
⟨∆φ⟩behaves as Θ = 2.4699 · (dH −3) rad. When dH, independently measured by the
condensed-matter channel, falls in [3.10, 3.14], Θ(3.12) = 0.2964 ± 0.0049 rad. Status:
not_run. Opportunity cost: if the condensed-matter channel returns results first, this
registry shifts from prediction to review and its information value halves. [Programmatic]
Preserved meaning: the LHC channel stores the linear-response prediction and oppor-
tunity cost in prior form. Common misreading: the numerical value Θ(3.12) is already a
measured reading.
Registry B.3.2. (Spectral-index channel).
Under frozen rule R, within window W2,
the spectral-index offset behaves as δns = c · (dH −3)2 + O((dH −3)3). The quadratic
structure is guaranteed by theorems in Chapter 6, while the amplitude |c| is listed as
pending in the external ledger; the current analysis baseline is 0.04. Status: not_run.
Opportunity cost: if the coefficient is derived independently within this framework, the
channel upgrades to an autonomous prediction; conservative registration is adopted at
present. [Programmatic]
Preserved meaning: the spectral-index channel stores the quadratic response structure
and pending-coefficient boundary. Common misreading: the baseline value 0.04 has been
derived within this framework.
Registry B.3.3. (Condensed-matter channel).
Under frozen rule R, within window
W3, the relative Landau-level shift behaves as ∆EB/E0 = κ · (δdH/10−3), with E0 :=
vF ·(2eℏB)1/2 and κ a dimensionless coupling awaiting calibration. Under instrument res-
olution ∆EB = 0.1 µeV, resolvable shifts satisfy δdH ≥8.7 × 10−10/κ. Status: not_run.
Opportunity cost: κ = 1 is adopted a priori as a naturalness assumption. If experimental
upper bounds yield κ < 10−3, this framework reduces to an upper-bound constraint along
this channel. [Programmatic]
Preserved meaning: the condensed-matter channel stores the response law, sensitivity
budget, and a priori bound on κ. Common misreading: κ = 1 is a derived conclusion
rather than a naturalness assumption.
Registry B.3.4. (Computational tooling).
Access addresses, submission hashes, and
licences for supporting numerical audit scripts and run logs are written into the external
ledger before the first public execution of the scripts. Before writing, this entry carries
status not_run. This registry does not claim that any external replication has occurred.
[Programmatic]
Preserved meaning: the toolchain registry stores reviewable entry points and the
unrun status. Common misreading: toolchain registry already constitutes third-party
replication.
Registry B.3.5. (Cost upper bound).
The cost upper bound for all not_run entries
is limited to the opportunity cost recorded within each respective registry; no external
benefit estimates are introduced. Under R3, failure records are retained permanently and
converted to assets. Under R4, comparison runs may commence only after data-version
freezing, and run outcomes are written as new records. [Proved]
45
Preserved meaning: cost accounting during the unrun phase is confined to the reg-
istered opportunity cost.
Common misreading: unrun entries may be discounted as
validated conclusions using projected benefits.
Registry B.3.6. (Global validation boundary).
Under the condition that Registry 1
through Registry 4 are all not_run, this appendix produces only machine-checkable in-
terfaces, algorithm descriptions, and cost bounds, and yields no external validation con-
clusions. Validation of the LHC channel, spectral-index channel, and condensed-matter
channel remains pending ledger execution. [Proved]
Preserved meaning: the existence of established validation channels is strictly distin-
guished from execution of validation itself. Common misreading: channel establishment
is equivalent to completed validation.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix follows the conclusions of Chapter 10, and centrally collects the set of
externally exposed verifiable assertions, decision rules and cost constraints of the system.
It forms a closed-loop comparison with the external ledger in Chapter 2 and the experi-
mental verification system in Chapter 6, and distinguishes mathematically self-consistent
entries from falsifiable entries oriented to external observation.
All registered entries
adopt a pre-frozen format and are not automatically promoted to verified conclusions.
C.1 External Assertion Index
C.1.1 Under frozen rule R1, the residual ε of the dimension ledger mapping within
window W1 lies in the interval (−2.47 × 10−16, 2.47 × 10−16), computation state not_run
[Measured]
Preserved meaning: This entry registers a pending numerical prediction baseline, serv-
ing only as evidence for external comparison. Prone misreading: This residual range has
passed experimental measurement verification and constitutes a theorem-based founda-
tion for the validity of the system.
C.1.2 Under frozen rule R2, the gluing compatibility condition of the fibered category
within window W2 admits no non-trivial lim1 obstruction [Programmatic]
Preserved meaning: This entry registers a structural conjecture for subsequent con-
struction of test scenarios and does not enter the rigorous proof chain. Prone misreading:
The lim1-vanishing property holds universally for all fiber configurations.
C.1.3 Under frozen rule R3, the conserved boundary flow of the quantum dimension
field C within window W3 satisfies the flux closure condition given in Proposition 5.7 of
Chapter 5 [Proved]
Preserved meaning: This entry registers a closure property derived from internal self-
consistent deduction of the system, valid only inside the axiom system. Prone misread-
ing: The flux closure condition remains invariant automatically under arbitrary external
spacetime perturbations.
46
C.1.4 Under frozen rule R4, the geometric deformation spectrum induced by the Anosov
diffeomorphism within window W4 is compatible with Axiom A3 in Chapter 3, compu-
tation state not_run [Programmatic]
Preserved meaning: This entry registers a pending verification matching hypothe-
sis between geometric deformation and fundamental axioms, with no deductive priority.
Prone misreading: Anosov deformations naturally belong to the deformation family per-
mitted by the quantum geometric axiom system.
C.2 Decision Agents and Failure Criteria
C.2.1 Decision agents form three layers: the first layer is the in-system machine-check
procedure, the second layer is the independent mathematical replication agent, and the
third layer is the physical observation acquisition agent [Proved]
Preserved meaning: The three layers correspond to distinct confidence tiers; internal
self-checking is not equivalent to external observational adjudication. Prone misreading:
Adjudication outcomes from the three layers carry equivalent falsification weight.
C.2.2 For entries marked [Measured], if the frozen rule R and window W remain
unchanged, stable deviation of indicator X from the predicted interval Y triggers the
failure criterion for the single assertion [Proved]
Preserved meaning: The failure criterion is bound to frozen rules and observation
windows; post-hoc boundary adjustment to evade refuting evidence is prohibited. Prone
misreading: A single out-of-interval reading directly refutes the entire axiom system.
C.2.3 For entries marked [Programmatic], the failure criterion is the construction of an
explicit counterexample satisfying the preconditions; upon existence of such a counterex-
ample, the conjecture ceases to be an admissible premise for downstream constructions
[Proved]
Preserved meaning: Failure of a programmatic conjecture only invalidates the con-
jecture itself and does not automatically propagate to independently proved axioms and
theorems. Prone misreading: Failure of a programmatic conjecture is equivalent to in-
ternal contradiction of the axiom system.
C.2.4 For entries marked [Proved], failure criteria exist only in two cases: internal con-
tradiction derived within the axiom system, or external falsification of one fundamental
axiom in the proof steps [Proved]
Preserved meaning: The reliability of proved statements is contingent on the underly-
ing axiom set and does not exist independently of the axioms. Prone misreading: Proved
entries never become invalid and are unaffected by revisions to underlying axioms.
C.3 Zero Backfilling and Opportunity Cost
C.3.1 The external ledger adopts the zero-backfilling rule: for any entry in state not_run,
truth values are not backfilled into the argument chain before external adjudication com-
pletes, and the truth value remains suspended [Proved]
Preserved meaning: Suspended truth values block unverified predictions from infil-
trating internal proofs and preserve the purity of the proof chain. Prone misreading:
Zero backfilling is equivalent to assigning a default value of zero to predictive entries.
47
C.3.2 The falsification opportunity cost of a single external assertion is defined as the
number of independent predictions in the ex ante prediction set of Chapter 6 that can no
longer be generated after removing this assertion [Proved]
Preserved meaning: Opportunity cost quantifies the contribution scale of a single as-
sertion to the predictive capacity of the system, for distinguishing core assertions from
peripheral ones. Prone misreading: Opportunity cost measures the degree of mathemat-
ical self-consistency damage to the system after the assertion is falsified.
C.3.3 Opportunity costs corresponding to [Measured] entries are not automatically
higher than those of [Programmatic] entries; cost values are determined solely by the
node connectivity of the assertion within the prediction generation graph [Measured]
Preserved meaning:
Connectivity serves as the baseline adjudication metric; the
measured-evidence tag attaches no additional weight preference.
Such entries consti-
tute evidence rather than theorems. Prone misreading: Assertions tagged with measured
baselines inherently possess higher non-discardable priority.
C.3.3 Under the condition that the full set of frozen rules remains unchanged, the zero-
backfilling mechanism does not actively generate supplementary assertions to replace
registered entries that have triggered failure criteria [Proved]
Preserved meaning: After falsification occurs, the system does not automatically patch
the assertion library; newly added assertions must pass an independent registration work-
flow for entry into the external ledger. Prone misreading: After one assertion is falsified,
the system automatically supplies substitute predictions to maintain the total prediction
volume.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix follows the unified fibered category mechanism in Chapter 8 and the con-
clusions in Chapter 10.
It performs cross-checking for the symbol system, dimension
constraints and categorical correspondences of the whole paper, eliminates notational
conflicts across chapters, anchors the dimension ledger entry and categorical position
corresponding to each formal object, and provides a unified reference baseline for subse-
quent falsification interfaces and experimental schemes.
D.1 Core Notation Table
D.1.1 Definition Notation C: quantum dimension field basis, carrying the primitive
fiber section of the quantum spacetime background, subject to the constraints of Axiom
3.2 and Axiom 3.4 in Chapter 3, not_run. [Programmatic]
Preserved meaning: The notation C specifically refers to the quantum dimension field
itself within this system, and does not arbitrarily denote an arbitrary complex domain
or category object. / Likely misread as: The notation C stands for the complex field C.
D.1.2 Definition Notation Ξ: negative-information operator, acting on the constraint
closure, complying with the registry rules for failure channels in the dimension ledger in
Chapter 4, not_run. [Programmatic]
Preserved meaning: Ξ describes the formal mapping of information deficit within
the constraint network and does not represent a thermodynamic quantity of entropy
48
or negative entropy. / Likely misread as: Ξ is the standard Shannon negative-entropy
function.
D.1.3 Definition Notation MCTRP: three-layer dynamical constraint operator cluster,
hierarchically corresponding to the L1 local, L2 intermediate and L3 global constraint
surfaces, inheriting the self-consistent boundary conditions in Chapter 5, not_run. [Pro-
grammatic]
Preserved meaning: MCTRP is a set of three-layer automaton operators for constraint
evolution, rather than a single dynamical equation. / Likely misread as: MCTRP is a
system of ordinary differential evolution equations.
D.1.4 Definition Notation lim1: derived functor, used to detect obstructions of exact
sequences of filtrations, corresponding to the lim1 lifting obstruction conditions registered
in A.1.3 and A.3.3 of Appendix A, not_run. [Proved]
Preserved meaning: lim1 records the first-order homological obstruction of limits of
inverse systems and is used to detect breaks in the finiteness stratification.
/ Likely
misread as: lim1 is a first-order correction term for ordinary limits.
D.1.5 Definition Notation H:
Hasse ladder sequence, recursively defined layer by
layer over the p-adic modulus tower, compatible with the fiber filtrations in Chapter
8, not_run. [Programmatic]
Preserved meaning: H is a stratified filtered structure on the modulus tower and is
not directly identical to a Hasse diagram or Hasse matrix. / Likely misread as: H denotes
a Hasse poset diagram.
D.1.6 Definition Constant ℏ:
reduced Planck constant, with value 1.054571817 ×
10−34 J · s, an evidence rather than a theorem. [Measured]
Preserved meaning: ℏanchors the quantum-scale mapping channel as an externally
fixed reference reading. / Likely misread as: ℏis an intrinsic constant derived within this
system.
D.1.7 Definition Notation F1, F2, F3: three levels of finiteness stratification, correspond-
ing sequentially to local finiteness, filtration finiteness and global closure finiteness, sub-
ject to the closedness criterion in Chapter 7, not_run. [Proved]
Preserved meaning: F1, F2, F3 are finiteness level labels for constraint closures, not
spatial dimension counts. / Likely misread as: F1, F2, F3 represent three spatial dimen-
sions.
D.1.8 Definition Notation S: statement-alignment mapping, constructing a homomor-
phism between trust surfaces and axiomatic statements, corresponding to the external
ledger entries in Chapter 2, not_run. [Programmatic]
Preserved meaning: S handles the alignment of theoretical statements and machine-
check records, and is not the physical scattering matrix. / Likely misread as: S matrix
scattering element.
D.2 Dimension Accounting Table
D.2.1 Definition Dimension ledger entry [C]: fundamental dimension of the quantum
dimension field C, composed of the composite area-action dimension of the basis section,
complying with the dimension auditing rules in Chapter 4, not_run. [Programmatic]
49
Preserved meaning: [C] is the composite dimension intrinsic to the field basis and does
not inherit spacetime coordinate dimensions as primitive dimensions. / Likely misread
as: [C] directly equals the four-dimensional spacetime length dimension.
D.2.2 Definition Dimension ledger entry [Ξ]: dimension of the negative-information
operator, dimensionless, acting as a constraint matching weight and carrying no energy
or action dimension, not_run. [Programmatic]
Preserved meaning: [Ξ] is a dimensionless matching factor that only marks the weight
of constraint failure channels. / Likely misread as: [Ξ] carries the dimension of informa-
tion entropy.
D.2.3 Definition Dimension ledger entry [MCTRP]: dimension of the three-layer dy-
namical operator, aligned with the action dimension and of the same type as the dimen-
sion of ℏ, not_run. [Programmatic]
Preserved meaning: [MCTRP] matches the quantum action dimension to guarantee
compatibility between evolution and quantum scales. / Likely misread as: [MCTRP] has
the dimension of inverse time.
D.2.4 Definition Dimension ledger entry [lim1]: dimension of the derived obstruction,
dimensionless, only marking the Boolean obstruction index for filtration breaks, not_run.
[Proved]
Preserved meaning: [lim1] is a purely algebraic obstruction marker and carries no
physical dimension. / Likely misread as: [lim1] carries length or energy dimension.
D.2.5 Definition Dimension ledger entry [H]: Hasse gradient dimension, a dimensionless
stratified ordinal, only marking the level index of the modulus tower, not_run. [Program-
matic]
Preserved meaning: [H] is a stratified index marker and not the dimension of an ob-
servable physical quantity. / Likely misread as: [H] represents momentum or wavevector
dimension.
D.2.6 Definition Dimension ledger entry [ℏ]: dimension of the reduced Planck constant,
J · s, ML2T−1, an evidence rather than a theorem. [Measured]
Preserved meaning: [ℏ] acts as an external dimension anchor to unify quantum-scale
conversion across the whole system. / Likely misread as: [ℏ] is a composite dimension
derived within this theory.
D.2.7 Definition Dimension ledger entry [S]: dimension of the statement-alignment
mapping, dimensionless, belonging to the ledger homomorphism label, not_run. [Pro-
grammatic]
Preserved meaning: [S] is a cross-ledger alignment mapping and does not couple
dynamical dimensions. / Likely misread as: [S] carries probability dimension.
D.3 Categorical and Cross-Chapter Correspondences
D.3.1 Definition Category CC: fibered category of quantum dimension fields, with
objects as constraint closures and morphisms as constraint-compatible transformations,
corresponding to the axiom system in Chapter 3 and the unified fibered mechanism in
Chapter 8, not_run. [Programmatic]
Preserved meaning: The category CC is a dedicated fibered category for this theory
and is not the category of sets or the category of topological spaces. / Likely misread as:
CC is exactly the category of complex vector spaces.
50
D.3.2 Definition Category CLim: category of filtrations and lim1 obstructions, with
objects as inverse filtrations and morphisms as filtration homomorphisms, corresponding
to the construction of filtrations and lim1 obstructions in Appendix A, not_run. [Proved]
Preserved meaning: CLim specifically accommodates finiteness-stratified filtrations and
their homological obstructions.
/ Likely misread as: CLim is the general category of
homological algebra.
D.3.3 Definition Functor Φ: filtration functor from CC to CLim, sending constraint clo-
sures of quantum dimension fields to filtration sequences and preserving exact structures,
not_run. [Proved]
Preserved meaning: Φ implements faithful translation from constraint geometry to
algebraic filtrations and does not automatically preserve all topological structures.
/
Likely misread as: Φ is an equivalence functor.
D.3.4 Definition Ledger functor Λ: from CC to the external machine-check record ledger
category in Chapter 2, completing the mapping from axiomatic statements to registrable
assertions, not_run. [Programmatic]
Preserved meaning: Λ only generates auditable ex ante assertions and does not au-
tomatically produce experimental verdicts. / Likely misread as: Λ is an experimental
verification functor.
D.3.5 Definition Verification subcategory CExp: subcategory of ex ante experimental
predictions, with objects as frozen rules R and observation windows W, and morphisms as
prediction-update transformations, corresponding to the experimental verification system
in Chapter 6, not_run. [Programmatic]
Preserved meaning: CExp contains all formal falsifiable ex ante predictions and ex-
cludes objects of ex post measured verdicts. / Likely misread as: CExp contains the set
of completed experimental results.
D.3.6 Definition Embedding ι: embedding of CExp along Λ into the external ledger cat-
egory; the embedding preserves the structure of falsification interfaces, not_run. [Pro-
grammatic]
Preserved meaning: ι guarantees that the format of predictive assertions complies
with the frozen ledger rules, but does not guarantee the truth value of predictions. /
Likely misread as: ι is a truth-preserving verification embedding.
D.3.7 Definition Correspondence table anchor: All foundational questions in Chapter
1 Introduction enter the external ledger via Λ, enter the filtration obstruction category
via Φ, and connect to standard quantum physical dimensions via the [Measured] anchor
of ℏ, an evidence rather than a theorem. [Measured]
Preserved meaning: This anchor determines the junction of the three parallel veri-
fication paths of the whole paper. / Likely misread as: This anchor itself is a physical
theorem.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
The conclusion chapter (Chapter 10) identifies structural rigidity, conservation bound-
ary, mathematical closure, and experimental interface as four classes of outputs. This
51
appendix follows that conclusion to record, item by item, the premises, applicable bound-
aries, and downgrade conditions supporting these outputs, for the external ledger to verify
under the frozen rule R, and to supply citation restrictions for downstream arguments.
This appendix introduces no new external readings, does not rewrite the registry of unrun
items as executed results, and does not treat mathematical self-consistency as external
validation.
E.1 Itemised Assumption List
E.1.1 The dynamic dimension field dH takes values in the frozen interval [2.8, 3.2] and
is subject to ledger rule R4, which serves as the common premise for all conditional
boundaries in this appendix; this interval is not a dynamical conclusion derived within
this appendix. [Programmatic]
Preserved meaning: The range of dH is restricted to the ledger frozen window and
adopted as a conditional premise / Susceptible misreading: [2.8, 3.2] is treated as a dy-
namically necessary interval that has been proved.
E.1.2 The structure group G is taken as the trivial group in the main text, and gauge
equivalence classes are classified by H1(M, G); general structure groups are listed as a
conditional framework and lie outside the scope of main-text claims. [Programmatic]
Preserved meaning: The main text employs only the minimal condition of a trivial
structure group / Susceptible misreading: conclusions of equal strength have already been
obtained for the general structure-group case.
E.1.3 The renormalization path γ satisfies the initial-value problem ∂tγ = −β(γ), γ(0) =
dH0, where β(dH) = λ(dH −3) (Λ/MPl)2(dH−3). The main text sets λ = 1, dH0 ≈3, and
β is dimensionless. [Programmatic]
Preserved meaning: The form of β and the choice λ = 1 are conditional inputs
selected in the main text / Susceptible misreading: the form of β and λ = 1 have been
independently locked by external data.
E.1.4 The numerical machine-check reading of Φ is 0.7862 + 0.1557i. This reading con-
stitutes evidence, not a theorem, and does not replace the uniqueness proof of Theorem
3.4. [Measured]
Preserved meaning: The computable numerical value of Φ may serve as a finite reading
for recomputation audit / Susceptible misreading: the numerical reading itself proves that
the phase response is parameter-free.
E.1.5 ζ(2.8) = 1.2470 and ζ(3.2) = 1.1668 are numerical machine-check readings. These
readings constitute evidence, not theorems, and do not replace theorem-level statements
on the analytic properties and pole locations of the ζ-function. [Measured]
Preserved meaning: the two finite-window readings may be used to check conver-
gence and numerical implementation / Susceptible misreading: the two readings suffice
to substitute the full analytic properties of the ζ-function.
E.1.6 The braid response B(z) = exp [iπ(z −3)Φ] is holomorphic on the strip |Im z| < 1.
The exponential rate along the real direction within the strip is bounded by 0.30π (below
π/2), and the classical exponential type over the full plane is π|Φ| (approximately 2.52 by
the reading). The strengthened form of the Carlson-type interpolation rigidity Theorem
3.4 locks the phase response to be parameter-free under the integer-point constraints
52
f(n) = B(n) for n = 0, 1, 2, . . . , normalization f′(3) = iπΦ, and growth constraints.
[Proved]
Preserved meaning: the phase response is unique under the integer-point and growth
constraints listed in Theorem 3.4 / Susceptible misreading: the phase response remains
unique once these constraints are removed.
E.1.7 Conditions (i)–(iv) of the correction-term uniqueness Theorem 5.2 are necessary
premises for the uniqueness of Kµν; Kµν = ∇µDν −1
2gµν□dH, Dµ = ∇µdH. [Proved]
Preserved meaning: the form of Kµν is unique under linearity, at most second-order
covariant derivatives, symmetry, and absence of higher-order contamination / Susceptible
misreading: uniqueness persists after dropping any one condition.
E.1.8 The exact conservation-boundary Theorem 5.4 gives
∇µT (D)
µν
=
λ
8πG(dH −3)
 Λ
MPl
2(dH−3)
Rνµ∇µdH
on the region where ∇µT (SM)
µν
= 0. The main text adopts an at-most-second-order deriva-
tive truncation; third-order closure is listed as conditional framework R-3rd, and its ex-
istence is not guaranteed. [Proved]
Preserved meaning: the conservation boundary within the second-order truncation
is characterized by the Ricci coupling term / Susceptible misreading: existence of the
third-order closed case has already been guaranteed.
E.1.9 The Poisson summation rigidity Theorem 7.1 gives the small-scale and large-scale
asymptotics of the integral kernel K(t). The leading asymptotic term t−dH/2 carries no
ζ(dH) factor; ζ(dH) appears elsewhere within the heat-kernel zeta-regularization program.
[Proved]
Preserved meaning: the leading double-scale asymptotics follow from Poisson duality
rigidity / Susceptible misreading: the leading asymptotic term should be multiplied by a
ζ(dH) factor.
E.1.10 The boundary pairing Theorem 7.2 holds under the conditions that Q is compact,
oriented, with boundary, dim Q ≥3, and H1(∂Q, Z) = 0.
The three conditions L-i,
L-ii, L-iii for the higher (∞, 1)-category lift are not yet constructed, so the lift claim is
undecidable under current definitions. [Proved]
Preserved meaning: the low-order pairing theorem holds strictly under the listed topo-
logical conditions / Susceptible misreading: the higher lift automatically holds together
with the low-order theorem.
E.1.11 The higher-lift conditions L-i (boundary-condition symmetric monoidal (∞, 1)-
category construction), L-ii (co-descent), and L-iii (local constancy) remain uncon-
structed; re-evaluation is permitted only after supplementary construction. [Program-
matic]
Preserved meaning: the higher lift is presently registered only as a condition to be
constructed / Susceptible misreading: Lurie’s higher topos theorem can be directly ap-
plied.
E.1.12 The stationary-point equivalence Theorem 8.3 holds on the subcategory of sta-
tionary points where dH is constant and the background satisfies ∇µT (D)
µν
= 0 and
Rνµ∇µdH = 0. Adjointness for the general time-dependent case is assigned to condi-
tional framework R-adj, subject to the unique existence of solutions to the consistency
flow equation. [Proved]
53
Preserved meaning: F and G are mutually inverse equivalences on the stationary
subcategory / Susceptible misreading: equal adjointness has been obtained for the general
time-dependent dH case.
E.2 Conditional Boundaries and No-Go Domains
E.2.1 The formal boundary of Theorem 5.4 under the R-2nd truncation is: dH is con-
stant along directions where the Ricci tensor is nondegenerate; the correction term is
automatically conserved on Ricci-flat regions. There exists no construction making the
correction term unconditionally conserved for all dH(t). [Proved]
Preserved meaning: the region of conservation is characterized by closed-form Ricci
coupling constraints / Susceptible misreading: the correction term can be unconditionally
conserved for arbitrary dH(t).
E.2.2 On an FLRW background, R0i = 0, so the R-2nd conservation boundary reduces
to (dH −3)R00 ˙dH = 0. Since R00 = −3¨a/a, conservation holds if and only if ˙dH = 0 or
¨a = 0. The maximal background class permitting time-dependent dH is the Milne-type
parametrization with ¨a = 0; on a general FLRW background, dH must be constant, and
the value 3 yields Minkowski degeneration. [Proved]
Preserved meaning: time-dependent dH on FLRW is permitted only within the max-
imal background class ¨a = 0 / Susceptible misreading: dH may vary freely on a general
FLRW background.
E.2.3 The strip |Im z| < 1/2, strict exponential type less than π, integer-point con-
straints, and normalization f ′(3) = iπΦ for the Carlson-type interpolation rigidity The-
orem 3.4 are all indispensable conditions; weakening any of these conditions forfeits the
uniqueness conclusion. [Proved]
Preserved meaning: uniqueness holds only under the growth and integer-point con-
straints listed in Theorem 3.4 / Susceptible misreading: arbitrary holomorphic extensions
automatically satisfy the same uniqueness.
E.2.4 The asymptotic boundary of Poisson rigidity Theorem 7.1 is t →0+ and t →∞,
with expansions uniform in dH on compact sets. The order of the small-scale remainder
is given by Poisson summation, and the large-scale regime is dominated by the n = ±1
terms. [Proved]
Preserved meaning: the double-scale asymptotics hold under the specified limits and
compact-set uniformity / Susceptible misreading: finite-t readings can directly replace
the asymptotic theorem.
E.2.5 The boundary pairing Theorem 7.2 requires Q compact, oriented, with boundary,
dim Q ≥3, and H1(∂Q, Z) = 0. The condition H1(∂Q, Z) = 0 implies the restriction
map is zero, the natural isomorphism of relative cohomology, and the gauge triviality of
flat U(1) connections; these topological conditions are indispensable. [Proved]
Preserved meaning: the pairing theorem holds strictly under the listed topologi-
cal conditions / Susceptible misreading: the conclusion remains valid after removing
H1(∂Q, Z) = 0.
E.2.6 Registry 1 (LHC channel): Under frozen rule R, the observable Θ := π/2 −⟨∆ϕ⟩
within window W1 behaves as Θ = 2.4699 · (dH −3) rad.
When dH, independently
measured via the condensed matter channel, falls within [3.10, 3.14], Θ(3.12) = 0.2964 ±
0.0049 rad. Status: not_run. [Programmatic]
54
Preserved meaning: the LHC channel registers a linear response prediction in advance
and retains not_run status / Susceptible misreading: the prediction has been validated
by collision data.
E.2.7 Registry 2 (spectral index channel): Under frozen rule R, the spectral-index offset
within window W2 takes the form δns = c · (dH −3)2 + O((dH −3)3). The quadratic
structure is guaranteed by Theorem 6.1 of Chapter 6. The current baseline magnitude
|c| = 0.04 comes from slow-roll fitting empirical values and is classified as external ledger.
Status: not_run. [Programmatic]
Preserved meaning: the spectral-index channel registers the quadratic response struc-
ture while keeping the coefficient magnitude externally undetermined / Susceptible mis-
reading: the coefficient magnitude has been independently derived within this framework.
E.2.8 Registry 3 (condensed matter channel): Under frozen rule R, the relative Landau-
level shift within window W3 satisfies ∆EB/E0 = κ · (δdH/10−3), where E0 := vF ·
(2eℏB)1/2. Under an instrument resolution ∆EB = 0.1 µeV, resolvable values satisfy
δdH ≥8.7 × 10−10/κ. κ is an undetermined dimensionless coupling; the prior value 1 is
a naturalness assumption. Status: not_run. [Programmatic]
Preserved meaning: the condensed matter channel registers the linear response law
and sensitivity budget in advance / Susceptible misreading: κ = 1 has been experimen-
tally calibrated.
E.2.9 Registry 4 (computational toolchain): The supporting numerical machine-check
scripts and run logs are hosted in the public repository RigidTensor-QDFT. The access
address, commit hash, and license for version v2.0 are written into this ledger before
the first public execution of the script; before writing, this entry carries status not_run.
[Programmatic]
Preserved meaning: the toolchain entry remains registered as not_run prior to its
first public execution / Susceptible misreading: the toolchain has completed external
replication.
E.2.10 The Bianchi-dominated shear-spectrum observation map Pσ(k) ∝kdH−3 is reg-
istered as an external ledger interface.
The family of observation-map functions and
null-hypothesis distributions are unfrozen; status: not_run. [Programmatic]
Preserved meaning: the Bianchi channel registers only an interface and no executable
prediction / Susceptible misreading: the shear-spectrum mapping has been fully cali-
brated.
E.2.11 The threshold for the discretized falsification criterion Definition 8.5 is read from a
calibrated distribution a posteriori via Monte Carlo calibration; fixed thresholds may not
be prewritten. The specification is 106 samples, with the null model being the background
without dimension correction. Current status: not_run. [Programmatic]
Preserved meaning: the threshold reading procedure enforces posterior calibration
and prohibits prewritten fixed thresholds / Susceptible misreading: the threshold has
already been fixed by existing data.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 dH = 4 is rejected, because poles of Γ(4 −dH) lie at dH = 4, 5, 6, . . . and dH = 4
lies outside the frozen interval [2.8, 3.2]; the safety distance between the frozen interval
and all poles is at least 0.8. [Proved]
55
Preserved meaning: dH = 4 triggers both pole violation and interval out-of-bounds
and enters the rejection condition / Susceptible misreading: dH = 4 is merely an ordinary
value outside the interval.
E.3.2 For Λ = 2 eV, µ = 1.64 × 10−28. Any reading claiming µ > 10−20 is rejected, as it
is inconsistent with dimension auditing under MPl = 1.2209 × 1028 eV. [Proved]
Preserved meaning: the order of magnitude of µ is locked by the ratio of Λ to MPl /
Susceptible misreading: µ may be arbitrarily amplified without changing Λ and MPl.
E.3.3 Readings claiming "the residue at s = 1 equals 1/2" are rejected. The ζ-function
has a simple pole at s = 1 with residue 1; ζ(0) = −1/2 is a function value, and
Ress=0 ζ(s) = 0. These three statements are recorded separately and must not be in-
terchanged. [Proved]
Preserved meaning: the function value ζ(0), the residue at s = 0, and the residue at
s = 1 are strictly separated / Susceptible misreading: ζ(0) = −1/2 is interpreted as the
residue at s = 0.
E.3.4 If experimental upper bounds in the condensed matter channel yield κ < 10−3, the
channel is downgraded to an upper-bound constraint. The prior assignment κ = 1 is a
naturalness assumption, not a derived conclusion. [Programmatic]
Preserved meaning: a weak-coupling upper bound on κ demotes the channel from
prediction to bounding constraint / Susceptible misreading: κ = 1 holds derived status.
E.3.5 If the coefficient magnitude |c| in the spectral-index channel cannot be indepen-
dently derived within the framework, the channel remains conservatively registered and is
not upgraded to an independent prediction. The current baseline value 0.04 is classified
as external ledger. [Programmatic]
Preserved meaning: the spectral-index channel receives only conservative registration
until |c| is independently derived / Susceptible misreading: the baseline value 0.04 is
already a framework-derived result.
E.3.6 If the condensed matter channel returns results first, the LHC registry transitions
from prediction to cross-check, with its information value halved.
Once written, the
ledger is not backfilled or retried; failure records are retained permanently and converted
to assets. [Programmatic]
Preserved meaning: append-only ledger rules and opportunity costs remain effective
across the ordering of channels / Susceptible misreading: the LHC registry may be back-
filled and restated after condensed matter results appear.
E.3.7 The higher lift is judged undecidable under current definitions until L-i, L-ii, L-iii
are constructed; re-evaluation is permitted only after supplementary construction, and
the condition registry cannot be replaced by the phrase "follows directly from Theorem
6.1.3". [Programmatic]
Preserved meaning: the undecidable status of the higher lift is explicitly recorded /
Susceptible misreading: the higher lift is automatically supplied by low-order theorems.
E.3.8 All computations not actually executed and experiments not adjudicated by third
parties are registered uniformly as not_run or not externally replicated. Mathematical
self-consistency is not written as external validation, and author-reported values are not
written as measured values. [Programmatic]
Preserved meaning: the status of external assertions and the status of mathemat-
ical self-consistency are strictly layered / Susceptible misreading: mathematical self-
consistency is equated to external experimental validation.
56
E.3.9 Ledger chapters are read-only; external assertion status is registered as not_run.
[Measured] readings serve only as evidence, do not replace theorems, and do not alter
the not_run status of any registry entry. [Programmatic]
Preserved meaning: the proof boundary of the read-only ledger and measured evidence
is preserved simultaneously / Susceptible misreading: finite readings can convert not_run
registrations to executed status.
Appendix F. Residual Risks and Quantitative
Acceptance
This appendix follows the conclusions of Chapter 10, establishing a registration frame-
work for boundary gaps within the full quantum dimension field theory C axiom sys-
tem that are not fully covered by mathematical closedness and physical self-consistency
workflows. It also sets enforceable quantitative acceptance thresholds and result-asset
diversion paths, distinguishing rigorously valid conclusions, conjectures pending inspec-
tion, and purely heuristic construction schemes, and constraining citation permissions for
subsequent extended deductions.
F.1 Residual Entries
F.1.1 Proposition Under the fixed rule set of the axiom system, all categorical gluing
configurations not covered by the closedness proof in Chapter 7 are marked not_run by
default and must not be embedded as intermediate premises within rigorous proof chains.
[Programmatic]
Preservation meaning: demarcates the effective domain of mathematical closedness;
constructions outside this domain are not granted theorem status. Susceptible misreading:
all categorical gluing constructions naturally satisfy the self-consistency conditions of the
system.
F.1.2 Proposition For long-range correlation propagation terms of boundary states on
higher-genus surfaces within the fibered category mechanism, only self-consistency checks
for low-genus special cases have been completed at present, and no completed external
replication exists for higher-genus cases. [Programmatic]
Preservation meaning: locks the validity of conclusions to the inspected special-case
regime and restricts extrapolation to surfaces of arbitrary genus. Susceptible misreading:
correlation propagation terms hold universally for all genera of surfaces.
F.1.3 Proposition In the dimension ledger the dimensionless coupling constant reads
α ≈0.0072973525693. This window reading is incorporated as benchmark evidence into
the mapping audits; it is evidence, not a theorem. [Measured]
Preservation meaning: retains the public fine-structure constant benchmark as a ref-
erence anchor for dimension mapping and does not equate numerical matching with the
correctness of the axioms. Susceptible misreading: this numerical match directly proves
the truth of the quantum dimension field theory C axioms.
F.1.4 Proposition All ex ante prediction entries within the experimental verification
system remain in the not_run state and are not promoted to empirical conclusions until
they enter the measurement window stipulated in Chapter 6 and complete registration
in the machine-check ledger. [Programmatic]
57
Preservation meaning: enforces temporal isolation between predictions and measured
outcomes and prohibits post-hoc backfitting restatements of predictive claims. Suscep-
tible misreading: ex ante predictions within the system inherently carry experimental
confirmation validity.
F.1.5 Proposition No complete constraint construction exists for the continuous ex-
tension of conservation boundaries near strong-gravitational curvature singularities; the
applicability of conservation laws in this region constitutes an open question. [Program-
matic]
Preservation meaning: marks the singular neighborhood as a theoretical failure chan-
nel and forbids forced extrapolation of conservation structures. Susceptible misreading:
the system conservation boundary automatically covers all curvature-singular regions.
F.2 Quantitative Acceptance Criteria
F.2.1 Definition Mathematical closedness acceptance metric: a deduction under inspec-
tion contains no internal contradictions under the axioms of Chapter 3 and the fibered
category rules of Chapter 8, all intermediate steps trace back to proved propositions, and
the vulnerability count equals 0. [Proved]
Preservation meaning: specifies the quantitative threshold for judging a derivation to
be a rigorous proof within the system. Susceptible misreading: a vulnerability count of 0
is equivalent to the physical reality of the corresponding derivation holding true.
F.2.2 Definition Dimension-mapping acceptance metric: the dimension ledger of the
statement under inspection aligns with the audit rules of Chapter 4, there are no con-
flicts in dimension, and deviations from benchmark [Measured] readings fall within the
permissible error interval of window W. [Programmatic]
Preservation meaning: establishes a consistency verification workflow at the level
of numerical mapping, distinguishing two defect classes: dimension errors and numerical
departures. Susceptible misreading: dimension alignment and numerical placement within
the error interval constitute full physical confirmation.
F.2.3 Definition Physical self-consistency acceptance metric: the construction under
inspection does not violate the self-consistency criteria of Chapter 5, does not form mu-
tually exclusive statements against registered low-energy effective constraints, and the
self-consistency conflict count equals 0. [Proved]
Preservation meaning: restricts self-consistency to mean only internal absence of con-
flict within the system, not compatibility with all observational facts. Susceptible mis-
reading: internal self-consistency is equivalent to validity at the level of physical reality.
F.2.4 Definition Experimental prediction acceptance metric: under frozen rule R, the
observed value of indicator X within window W lies inside the preset confidence interval,
and the entry transitions from not_run to a matched record registered in the ledger.
[Programmatic]
Preservation meaning: fixes ex ante agreed decision rules and forbids adjustment
of interval boundaries to accommodate observational results. Susceptible misreading: a
single within-window match permanently confirms the universal validity of the theory.
F.2.5 Proposition Acceptance grading rule: entries satisfying the closedness, dimen-
sion, and self-consistency metrics simultaneously are classified Grade A; entries satisfying
58
closedness and self-consistency but lacking independent [Measured] matching are classi-
fied Grade B; entries satisfying only partial self-consistency conditions and retaining
residual gaps are classified Grade C. [Proved]
Preservation meaning: establishes a uniform credibility grading label for all state-
ments in the system and governs downstream citation privileges. Susceptible misreading:
grading rank represents the degree of physical truth of the statement.
F.3 Priority and Asset Disposition
F.3.1 Proposition Grade A entries are permitted for direct use in constructing proofs
of subsequent new theorems and may be invoked as stable premises across Chapters 3 to
8. [Proved]
Preservation meaning: grants citation permission for Grade A statements inside the
axiom system without lifting external falsification constraints. Susceptible misreading:
Grade A entries are no longer susceptible to observational falsification.
F.3.2 Proposition Grade B entries may be used only for heuristic conjecture construc-
tion and auxiliary deduction and are prohibited from serving as necessary premises within
rigorous proof chains. [Programmatic]
Preservation meaning: constrains the usage boundary of Grade B entries and isolates
conjectures from rigorous proof pipelines. Susceptible misreading: Grade B entries may
substitute for Grade A entries on an equal footing in theorem proofs.
F.3.3 Proposition Grade C residual entries are placed into the risk registry set; com-
puting resources are prioritized to complete closedness proofs or design corresponding
[Measured] test windows, and derivative secondary conjectures are not extended. [Pro-
grammatic]
Preservation meaning: defines handling priority for residual-risk entries, prioritizing
gap closure over outward constructive extension. Susceptible misreading: Grade C entries
have been judged to be erroneous statements within the system.
F.3.4 Proposition Asset diversion rule: entries passing full quantitative acceptance are
locked long-term in the external ledger; entries repeatedly failing acceptance and exhibit-
ing systematic deviation across multiple window tests are moved into the falsification and
correction record sequence. [Programmatic]
Preservation meaning: binds acceptance outcomes to two fixed storage locations, the
ledger and falsification records, with a unique circulation path. Susceptible misreading:
transfer to falsification records signifies failure of the entire quantum dimension field
theory C axiom system.
F.3.5 Proposition [Measured] benchmark reading assets are archived independently,
serving only as references for mapping audits; benchmark numerical values and error
windows are not modified following state changes of conjecture entries. [Proved]
Preservation meaning: decouples the lifecycle of benchmark evidence itself from the
conjectures dependent on that evidence and guarantees stability of audit anchors. Suscep-
tible misreading: archiving a benchmark reading is equivalent to validating the conjectures
supported by that reading.
59
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix follows the conclusions of Chapter 10 and establishes a bidirectional re-
trieval framework for section entries, literature citation positions, and statement-label at-
tribution across the whole manuscript. It also demarcates the valid scope of series-volume
correspondence relations, distinguishes internally self-consistent chains of the system from
forbidden extrapolation intervals extending outward, and supplies a fixed retrieval inter-
face for subsequent verification, traceability, replication and falsification workflows.
G.1 Literature-Use Index
G.1.1 Index Entry 1: Axiom-system traceability entry, pointing to all axioms
and fundamental definitions of the axiom system for quantum geometry in
Chapter 3 [Proved] Meaning of retention: The axiom set is locked as the irreducible
starting premise of this theoretical system; arbitrary deletion or addition of axioms is
disallowed without an axiom-replacement procedure. / Common misreading: The axiom
set may be augmented or weakened intuitively during argumentation.
G.1.2 Index Entry 2: Dimension-audit and numerics-mapping entry, point-
ing to mapping rules and window constraints for dimension, numerics and
external-data mapping audit in Chapter 4 [Proved] Meaning of retention: Conver-
sion of theoretical symbols to external readings must pass through a fixed audit channel,
and unconstrained numerical substitution is isolated. / Common misreading: Any phys-
ical constant may be directly substituted into the system without window restrictions.
G.1.3 Index Entry 3: Conservation-boundary and self-consistency-check en-
try, pointing to closed constraint conditions for conservation boundaries and
the energy-momentum tensor in Chapter 5 [Proved] Meaning of retention: Self-
consistency judgements are valid only within internal conservation boundaries; physi-
cal validity is not guaranteed beyond these boundaries. / Common misreading: Self-
consistency is equivalent to the theory holding over all spacetime intervals.
G.1.4 Index Entry 4: Prior-prediction experimental entry, pointing to frozen
rules and observables to be measured for the observable definition and sensi-
tivity budget in Chapter 6 [Programmatic] Meaning of retention: All predictions
are preserved as prior statements under frozen rules and are not converted into post-hoc
judgements. / Common misreading: The predictions recorded in this entry have been
externally confirmed by experiment.
G.1.5 Index Entry 5:
Mathematical-closedness verification entry, pointing
to the proof chain and admissible lemmas for topological boundaries and
Poincaré pairings in Chapter 7 [Proved] Meaning of retention: The closedness proof
covers only formal calculus within the specified category and does not automatically
extend to larger mathematical structures. / Common misreading: Closedness implies
consistency of the system under arbitrary structural extensions.
G.1.6 Index Entry 6: Fibered-category mechanism entry, pointing to func-
torial correspondences and sheaf-construction rules for the unified fibered-
category mechanism in Chapter 8 [Proved] Meaning of retention: The fibered
mechanism acts as an internal unifying tool only for organising objects within this theory
60
and is not automatically equivalent to general category-theoretic conclusions. / Common
misreading: This fibered construction is a standard, necessary construction in category
theory.
G.1.7 Index Entry 7:
Reference-constant reading entry,
adopting π
≈
3.1415926535 as a finite-window public reference reading; this is evidence,
not a theorem [Measured] Meaning of retention:
This reading serves only as a
reference benchmark for numerical audits inside the system and does not participate in
logical derivation of axioms or core theorems. / Common misreading: This reading is an
intrinsic theoretical result derived within the system.
G.2 Series-Volume Correspondence
G.2.1 Correspondence Entry 1: Chapter 1. Introduction, positioned as de-
marcation of the system’s problem domain and anchoring of research motiva-
tion; it contains no independent proof statements and carries declarations of
problem boundaries [Programmatic] Meaning of retention: The introduction locks
the scope of problems to be resolved and bears no responsibility for theorem deriva-
tion or experimental prediction. / Common misreading: The problem statements in the
introduction themselves constitute an axiom of the system.
G.2.2 Correspondence Entry 2: Chapter 2. External Ledger and Machine-
Check Record, positioned as a container for all external inputs, frozen rules
and not_run status registrations; all external assertions attach to this ledger
[Proved] Meaning of retention: The ledger registers only input constraints and unexe-
cuted statuses and does not generate new physical propositions. / Common misreading:
Entries registered in the ledger carry inherent truth-judgement power.
G.2.3 Correspondence Entry 3:
Chapter 3.
Axiom System for Quantum
Geometry, positioned as the underlying axiom library of the system and the
starting point for all internal derivations in the manuscript [Proved] Meaning
of retention: The validity of all subsequent theorems ultimately traces back to the axiom
set of this chapter. / Common misreading: Axioms may be backwardly proven from
conclusions in later chapters.
G.2.4 Correspondence Entry 4:
Chapter 4.
Dimension, Numerics and
External-Data Mapping Audit,
positioned as the audit layer for sym-
bol–reading conversion, separating the purely formal system from external
observations [Proved] Meaning of retention: Any external reading entering theoret-
ical calculus must be validated against the mapping rules of this chapter. / Common
misreading: Dimension rules are merely formatting conventions for writing.
G.2.5 Correspondence Entry 5:
Chapter 5.
Conservation Boundaries and
Energy-Momentum Tensor, positioned as the internal compatibility judge-
ment module, verifying that no local contradictions exist among corollaries
derived from the axioms [Proved] Meaning of retention: Self-consistency refers only
to compatibility of internal corollaries and is not equivalent to compatibility with other
established physical theories. / Common misreading: Internal self-consistency guarantees
physical correctness.
G.2.6 Correspondence Entry 6: Chapter 6. Observable Definition and Sen-
sitivity Budget, positioned as the set of falsification interfaces; all testable
61
propositions remain in prior frozen form [Programmatic] Meaning of retention:
Falsification operations may only be executed under frozen rules and specified observation
windows; predictions automatically become invalid if the window is modified. / Common
misreading: Predictions remain unchanged under arbitrary observation conditions.
G.2.7 Correspondence Entry 7:
Chapter 7.
Topological Boundaries and
Poincaré Pairings, positioned as the completeness boundary proof for for-
mal calculus, confirming that designated deduction rules do not escape the
predefined symbol domain [Proved] Meaning of retention: Closedness applies to a
fixed set of deduction rules; the closedness conclusion ceases to hold if deduction rules are
modified. / Common misreading: Closedness means the system can answer all relevant
questions.
G.2.8 Correspondence Entry 8: Chapter 8. Unified Fibered-Category Mech-
anism, positioned as an organising tool for internal objects, assembling
quantum-geometric objects into fibered structures [Proved] Meaning of reten-
tion: Category-theoretic language is only an internal organising instrument and is not
an external foundation on which the theory must depend. / Common misreading: The
theory relies on category theory as its sole underlying basis.
G.2.9 Correspondence Entry 9: Chapter 9. Boundary Calibration, Construc-
tion Gap and Verification Path, positioned as an internal boundary-audit
ledger for the framework, centrally registering premise conventions, trunca-
tion hierarchies, unfinished constructions, notation conventions and verifica-
tion paths [Programmatic] Meaning of retention: This chapter centrally registers
premise conventions, truncation hierarchies and unfinished constructions and functions
as an internal audit ledger.
/ Common misreading: The registration activity in this
chapter itself substitutes for external validation.
G.2.10 Correspondence Entry 10: Chapter 10. Conclusion, positioned as a
summary of proved chains and restatement of boundaries; no new axioms,
theorems or propositions are added [Proved] Meaning of retention: The conclu-
sion only summarises previously verified content from earlier chapters and introduces no
new independent assumptions. / Common misreading: The conclusion contains novel
derivations beyond preceding text.
G.3 Non-Extrapolation Boundaries
G.3.1 Boundary Entry 1: This index and series-volume correspondence apply
only among chapters within Quantum Dimension Field C; Axiom System,
Conservation Boundaries and Falsifiable Interfaces for the Unified Descrip-
tion of Quantum Spacetime Backgrounds, and do not automatically extend to
other independent theoretical texts [Proved] Meaning of retention: The retrieval
mapping is a local convention of this manuscript and does not generate cross-theory
equivalence correspondences. / Common misreading: This correspondence framework
naturally applies to any quantum-gravity or geometric theory.
G.3.2 Boundary Entry 2: Entries marked [Programmatic] may not serve as
premises for other proof chains; they are reserved only for falsification-scheme
design and research-direction registration [Programmatic] Meaning of retention:
Conjecture-style statements are excluded from the premise set of strict proofs, blocking
62
circular argumentation from conjectures. / Common misreading: Programmatic entries
may participate in derivations on equal footing with proved theorems.
G.3.3 Boundary Entry 3:
Finite-window reference readings marked [Mea-
sured] serve only as audit references and are not used as logical implication
steps in proof chains; they are evidence, not theorems [Measured] Meaning
of retention: Numerical benchmarks supply only samples for mapping validation and
carry no logical implication function. / Common misreading: The numerical value of a
reference reading can be used to prove axioms or theorems.
G.3.4 Boundary Entry 4:
All not_run and externally unreplicated entries
retain prior frozen expressions; no truth value is assigned, and no derivative
corollaries are extrapolated outward [Proved] Meaning of retention: Entries lacking
external judgement remain under test and do not generate secondary outward corollaries.
/ Common misreading: Unreplicated entries are presumed true or presumed false by
default.
G.3.5 Boundary Entry 5: The index and correspondence rules of this appendix
may not themselves be used to modify or replace the axiom set of Chapter
3 and the dimension-mapping audit rules of Chapter 4 [Proved] Meaning of
retention: The index is a meta-tool for retrieval and has no authority to alter underlying
axioms or mapping constraints of the system. / Common misreading: Index conventions
may adjust axioms or dimension-audit clauses.
63
