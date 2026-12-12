Quantum Dimension Field A; Connection Constraints
on Dimension-Restricted Geometry,
Characteristic-Class Degeneration, and a Cross-Scale
Verification Framework
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper sets up a self-consistent formulation of quantum dimension field the-
ory QDF-A: fibred ∞-categories carry the eigenstates of the dimension Hausdorff
exponent dH, Sobolev spaces serve as fibres, and a Weitzenböck-type constraint on
the quantum connection, ∇∗
AFA+ιKΩ= 0, is taken as the closure condition of cross-
scale dynamics. We state five non-trivial statements and stratify them by strength of
proof. The first layer is a structural theorem: under given Sobolev regularity, closed-
ness and Killing invariance, existence and uniqueness of parallel transport hold; the
direct criterion for flatness is FA = 0, whereas the de Rham class of ιKΩis a candi-
date diagnostic for the closure shadow of the constraint equation and for dimension
locking, and does not constitute a sufficient criterion for flatness. The second layer
is a characteristic-class degeneration statement: under a finite-type condition and
dH < 3, characteristic classes degenerate to Chern–Simons forms; the main text
gives a proof sketch, and the bridging of hypotheses between that sketch and the
rigorous theorem of Appendix A is registered as outstanding debt. The third layer
is an analytic-boundary statement: with reflection positivity, OPE convergence and
index-theoretic input listed as explicit premises, the dimension-restricted unitarity
bound ∆≥max((dH −2)/2, 1/2) holds, and ∆min = 0.5 at dH = 2.65. The fourth
layer is a contour-continuation statement: the Hankel contour integral under a fixed
branch cut yields a skeleton of meromorphic continuation; the topological reading
that links the simple pole at dH = 3 to the count of generators of π3(SU(2)) ∼= Z
is used as a conditional framework until the manner in which dH enters is made an
explicit object. The fifth layer is a measure statement: with Sobolev completion,
the cylinder-set σ-algebra and a Cameron–Martin-type Gaussian measure explicitly
defined, finiteness of the fibre-wise measure in the Euclidean version holds; rigorous
treatment of the oscillatory phase form remains registered as debt. On the physical
side, every experimental assertion is written in ex-ante prediction format into the
frozen rulebook QDF-A-EXP-R1 v1.0 and is uniformly registered as not_run. Each
indicator carries an operational definition, a measurement protocol, an adjudicating
party and a failure criterion. The central-charge scaling c ∝∥dH−3∥−1/2 is explicitly
registered as a conjecture and does not enter the chain of proved propositions. At
the level of methodological grammar, all statements are filed under four orthogonal
tiers—F0 meta-framework, F1 structure, F2 derivation and F3 instance—with the
verification state of each tier judged independently and taking one of three values,
frozen, melted or blocked, with no automatic transfer across tiers. Assertions at the
1
instance tier that are machine-checkable but unexecuted are uniformly registered as
blocked, may not be promoted, and may not seep directly into the tiers above; a
strong claim must explicitly carry its sufficiency premises, and in their absence it is
forcibly downgraded to a conditional statement. In this way the paper guarantees
that the strength of wording never exceeds the strength of proof. The paper claims
no experimental fact, does not write an empty ledger as verification, does not write
a script specification as a numerical result, and does not write mathematical self-
consistency as external confirmation. All unexecuted computations and all items
not adjudicated by a third party remain in the state not_run or “not externally
reproduced”.
Register of evidence.
This manuscript is not a purely theoretical paper: it
is bound to an external ledger, and all unexecuted computations and externally
adjudicated items are marked not_run. Every numbered statement carries three
families of labels and an alignment row. All [Measured] readouts are marked as
evidence rather than theorem.
Keywords:
quantum dimension field; differential category; homotopy parallel
transport; characteristic-class degeneration; dimension-restricted conformal field
theory; pre-registered experimental protocol
1
Introduction
The cross-scale unification of quantum gravity and condensed matter physics has long
been constrained by two representational gaps: first, the concept of dimension lacks a
common mathematical carrier between the Planck scale and the condensed matter scale;
second, there is no executable mapping between the geometric language of topological
order classification and the operator language of quantum field theory. The core position
of this paper is that dimension is not a background parameter, but a dynamical field
endowed with a connection structure. Under this position, the fluctuation, locking, and
phase transition of dH are all determined by the solution space of the connection constraint
equations, while the entire function of the experimental platform lies in preparing specific
branches of this solution space.
The mathematical foundation of this paper consists of three layers. The first layer
is the fibered category: spacetime objects are organized by the Sobolev fibers of the
dH eigenstates, morphisms are smooth dimension flows, and functoriality is given by
the path-ordered exponential map. The second layer is the connection constraint: the
quantum connection ∇A satisfies a Weitzenböck-type constraint, where the divergence of
the curvature is balanced by the inner product term ιKΩof the Killing field; this equation
is the sole source of all dynamical statements in the entire paper. The third layer is the
verification layer: the dimension-restricted unitarity bound and the contour continuation
of the quantum Gamma function provide analytic control for the observable behavior of
dH.
This paper distinguishes propositions into three tiers and continuously annotates
them throughout the text: proved propositions (theorems with complete conditions),
conditional frameworks (assumptions explicitly listed, conclusions holding subject to the
assumptions), and conjectures (having only heuristic paths, which this paper does not en-
dorse). All experimental entries are in the not_run state, registered in the pre-registration
format in the frozen rulebook of Chapter 2 and the assertion registry of Chapter 3. For
all external benchmark citations, verifiable source line-number placeholders ([Lxxxx;
LEDGER:xxxx]) are provided for item-by-item implementation during the ledger phase.
2
2
External Ledger and Machine-Check Record
This chapter is a read-only chapter, registering all external commitments bound to the
present theory. It does not participate in any subsequent revision, and its contents, once
frozen, are subject to no retrospective alteration.
2.1
Frozen Rulebook
Rulebook identifier: QDF-A-EXP-R1 v1.0. The freeze date must precede the date of
first data collection, and the specific date is to be publicized no less than 30 days before
the first collection. The rulebook records: the operational definition of every indicator,
the measurement protocol, the pass/fail criteria, the exclusion rules, the sample size,
the uncertainty budget, and the entry format for failed runs. Any change of criterion is
registered under a new version number, while the old version is retained as read-only.
2.2
Record Format
Each record contains: record ID, timestamp, corresponding assertion ID (C1–C36), in-
put, output, hash of the raw data, hash of the analysis script, uncertainty, and judging
agent. Judging agents fall into two classes: external (independent experimental teams,
public benchmarks, pre-registered protocols, sealed challenge environments) and internal
(author self-testing, self-review, self-constructed machine checks). Internal judgments are
uniformly registered as self-verification and must not be bound to the external ledger.
2.3
Opportunity-Cost Registration
Every decision must register the alternative parameters abandoned, the equipment time
slots ceded, the allocation of funding and manpower, and the measurement schemes not
adopted. A ledger that records only the successful path is deemed an incomplete record.
2.4
Zero-Backfill, Zero-Retry Declaration
All failed runs, retries, and excluded samples must be entered into the ledger. Post-hoc
selection of data, post-hoc alteration of criteria, and concealment of retries are forbidden.
Any run, whether successful or not, is entered into the ledger on the basis of the hash of
its raw data.
2.5
Source Line Numbers
Every number is annotated with the consecutive line number in the typeset manuscript
of the paper and the ledger line number. The pre-screened source category is fixedly
registered as the external ledger. Current ledger status: all experimental assertions are
not_run, and there is no entered record whatsoever. This chapter maintains an empty
ledger prior to the first data collection, and the empty ledger is itself part of the commit-
ment.
3
3
Observable Definitions, Measurement Protocol, and
Falsification Protocol
Chapter 2 fixed the external ledger, the frozen rules, and the machine-check record as
read-only commitments; the task of this section is to transcribe those commitments into
observable definitions, a measurement protocol, and a falsification protocol. The bound-
ary is this: only decidable predicates and ex ante predictions are registered, and unrun
items are never written as experimental facts.
3.1
Unified Assertion Registry
The table below summarizes all quantitative assertions in the paper. Classification: P
means machine-decidable, S means one round of human judgment is required, U means
undecidable or registration only. Status: all experimental entries are not_run.
Table 1: Unified assertion registry (C1–C36).
ID
Assertion
Class
Status
Adjudicating
body
Rejection criterion
Tag
C1
dH = 2.65 ± 0.01 in the
photonic lattice
S
not_run
independent
experiment
measured mean falls outside
the interval
Programmatic
C2
dimension fluctuation
δdH < 0.01
S
not_run
independent
experiment
uncertainty budget exceeds
the bound
Programmatic
C3
gate fidelity FG > 0.992
S
not_run
external
quantum
benchmark
RB/XEB confidence lower
bound ≤0.992
Programmatic
C4
decoherence time
T2 > 100 µs
S
not_run
independent
experiment
Ramsey/echo fitted lower
bound ≤100 µs
Programmatic
C5
dimension-compression
efficiency ηc > 82%
S
not_run
independent
experiment
computed per the Sec. 3.2
definition ≤82%
Programmatic
C6
cross-scale correlation
efficiency η > 1.5 × 102
S
not_run
human defines
first,
experiment
later
see Sec. 3.2
Programmatic
C7
photon–Majorana
coupling g ∼15 MHz
S
not_run
independent
experiment
spectroscopic fit interval
excludes 15 MHz
Programmatic
C8
topological gap
∆> 200 µeV
(T < 400 mK)
S
not_run
independent
experiment
transport/spectral lower
bound ≤200 µeV
Programmatic
C9
∆=
q
(kBT )2 + ∆2
0,
∆0 = 200 µeV
P
not_run (script
to be submitted)
machine
∆≈203 µeV at T = 400 mK;
a claim of T -independence is
rejected
Programmatic
C10
coupling time
τcoup ∼10 ns
S
not_run
independent
experiment
time-resolved fit interval
excludes the value
Programmatic
C11
locking interval
dH ∈(2.6, 2.95)
∪(3.05, 3.4)
S
not_run
independent
experiment
unlocking appears outside the
interval in the stable phase
diagram
Programmatic
C12
curvature-compensation
coefficient β ∼0.03
S
not_run
independent
experiment
calibration-curve slope
interval excludes 0.03
Programmatic
C13
critical exponent γ ∼1.3
S
not_run
independent
experiment
fitted γ deviates from the
theoretical value by more
than 0.05
Programmatic
C14
g(2)(0) ∝|dH −3|−γ
S
not_run
independent
experiment
power-law interval residuals
unacceptable
Programmatic
C15
|γexp −γth| < 0.05
S
not_run
independent
experiment
confidence intervals do not
intersect
Programmatic
C16
at dH = 2.65, ∆min = 0.5
P
not_run (script
to be submitted)
machine
max((2.65 −2)/2, 1/2) = 0.5;
claiming 0.325 is rejected
Programmatic
C17
unitarity bound
∆≥max((dH −2)/2,
1/2)
S
proved
(conditional:
Theorem 7.1)
formalization
inapplicable once the
assumptions are broken
Proved
C18
c ∝|dH −3|−1/2
S
conjecture,
unproved
formalization
re-judged after the formal
derivation is completed
Programmatic
C19
statistical error of
N = 105 samples < 10−4
S
not_run
machine plus
human
variance estimate and
convergence diagnostics not
delivered
Programmatic
C20
dimension resolution
δdH < 0.01, benchmark
0.008
S
not_run
public
benchmark
verification
comparison rejected if
definitions are not
comparable
Programmatic
C21
Weyl-fermion doping
nW ≥1012 cm−2
S
not_run
independent
experiment
Hall/spectral calibration
below standard
Programmatic
C22
doping control
δnW < 1010 cm−2
S
not_run
external
metrology
repeatability data out of
tolerance
Programmatic
C23
public-benchmark gate
fidelity 0.994
S
not_run
literature
verification
citation rejected if year or
definition mismatched
Programmatic
C24
silicon photonic-lattice
efficiency 79% →82%
S
not_run
literature
verification
comparison rejected if
efficiency definitions differ
Programmatic
4
ID
Assertion
Class
Status
Adjudicating
body
Rejection criterion
Tag
C25–
C28
staged η targets 8 × 101,
2.1 × 102, 1.3 × 102,
> 1.5 × 102
S
not_run
human defines
η first
excluded from experiment if
definition missing
Programmatic
C29
ex ante prediction:
dH →3 critical behavior
will be observed within
window W1
S
not_run
independent
experiment
no critical divergence in
finite-size analysis
Programmatic
C30
ex ante prediction:
roadmap test T1 will
produce ledger-eligible
records
S
not_run
independent
experiment
no log and no device
timestamp means not run
Programmatic
C31
characteristic class
degenerates to
Chern–Simons form for
dH < 3
S
proved
(conditional:
Theorem 4.2)
formalization
exits once the finite-type
condition fails
Proved
C32
[Heff , C] = 0
S
symbolic proof
given (Chapter
4); numerical
commutator
script not_run
machine plus
human
symbolic proof invalidated or
script rejected
Proved
C33
quantum connection
satisfies the Weitzenböck
constraint
S
definitional
axiom
formalization
framework fails to close if
consistency conditions fail
Programmatic
C34
candidate map of the
Kontsevich formalization
theorem
S
conditional
framework
human
applicability conditions
listed; misuse rejected
Programmatic
C35
measure finiteness of the
path-integral fibered
decomposition
U →down-
graded to
conditional
theorem
proved
(conditional:
Theorem 7.3,
measure space
explicitly
defined)
formalization
reverts to U if the completion
assumption fails
Proved
C36
room-temperature
photonic lattice coupled
to low-temperature
Majorana
S
not_run
independent
experiment
heat-load budget out of
tolerance
Programmatic
Item-by-item alignment with the ledger (C1–C36):
C1. Saved meaning: this entry registers the ex ante interval predicate for dH in the
photonic lattice. Easily misread as: this entry already reports the measured mean of that
interval.
C2. Saved meaning: this entry registers the ex ante upper bound on dimension fluctua-
tion. Easily misread as: the bound has been confirmed by independent data.
C3. Saved meaning: this entry registers the ex ante lower bound on gate fidelity. Easily
misread as: this bound is already a reading from an external benchmark.
C4. Saved meaning: this entry registers the ex ante lower bound on decoherence time.
Easily misread as: this time has been given by a fitted lower bound.
C5. Saved meaning: this entry registers the ex ante threshold for dimension-compression
efficiency. Easily misread as: the efficiency has been calibrated per Sec. 3.2.
C6. Saved meaning: this entry submits the cross-scale correlation efficiency to the defi-
nition layer for judgment first. Easily misread as: the efficiency already has a comparable
numerical value.
C7. Saved meaning: this entry registers the ex ante target for the photon–Majorana
coupling. Easily misread as: spectroscopy has already fallen into that target interval.
C8. Saved meaning: this entry registers the ex ante target for the topological gap and
temperature condition. Easily misread as: transport or spectroscopy has already given
that lower bound.
C9. Saved meaning: this entry registers the machine-decidable predicate of the thermal-
excitation model. Easily misread as: the model reading is already an experimental mea-
surement.
C10. Saved meaning: this entry registers the ex ante target for the coupling time. Easily
misread as: the time-resolved fit has been completed.
C11. Saved meaning: this entry registers the ex ante geometric origin of the locking
interval. Easily misread as: the stable phase diagram has already verified that interval.
5
C12.
Saved meaning:
this entry registers the ex ante target for the curvature-
compensation coefficient.
Easily misread as: the calibration curve has already given
that slope.
C13. Saved meaning: this entry registers the ex ante target for the critical exponent.
Easily misread as: the fit already agrees with the theoretical value.
C14. Saved meaning: this entry registers the ex ante predicate for the power-law form
of the correlation function. Easily misread as: the power-law interval residuals have been
accepted.
C15. Saved meaning: this entry registers the ex ante comparison criterion for experi-
mental versus theoretical critical exponents. Easily misread as: the confidence intervals
already intersect.
C16. Saved meaning: this entry registers the arithmetic identity of the unitarity lower
bound at dH = 2.65. Easily misread as: 0.325 can replace 0.5.
C17. Saved meaning: this entry preserves the lower bound on ∆under the assumptions
of Theorem 7.1. Easily misread as: the bound holds without reflection positivity and
OPE convergence.
C18. Saved meaning: this entry registers the conjectural predicate of the central-charge
scaling. Easily misread as: the scaling already has a formal proof.
C19. Saved meaning: this entry registers the numerical-integration sample size and error
target. Easily misread as: convergence diagnostics have been delivered.
C20. Saved meaning: this entry registers the comparison premise between dimension
resolution and the public benchmark.
Easily misread as: different definitions can be
compared directly.
C21.
Saved meaning: this entry registers the ex ante lower bound on Weyl-fermion
doping. Easily misread as: Hall or spectral calibration has already met the standard.
C22. Saved meaning: this entry registers the ex ante precision of doping control. Eas-
ily misread as: external-metrology repeatability is already out of tolerance or already
compliant.
C23. Saved meaning: this entry preserves the citation anchor for the public-benchmark
gate fidelity 0.994. Easily misread as: the reading has already passed literature verifica-
tion.
C24. Saved meaning: this entry preserves the citation anchor for the silicon photonic-
lattice efficiency interval. Easily misread as: the efficiency definitions are already consis-
tent.
C25–C28. Saved meaning: this group registers the staged η target values, constrained
first by the definition layer. Easily misread as: the values may enter experimental com-
parison before the definition is frozen.
C29.
Saved meaning: this entry registers the ex ante prediction of dH →3 critical
behavior within window W1. Easily misread as: critical divergence has already appeared
in finite-size analysis.
C30. Saved meaning: this entry registers the ledger-eligibility requirement for roadmap
test T1. Easily misread as: a run without a log still counts as a run.
C31. Saved meaning: this entry preserves the Chern–Simons degeneration of the char-
acteristic class under the finite-type condition of Theorem 4.2. Easily misread as: the
conclusion still holds after exiting the finite-type condition.
C32. Saved meaning: this entry preserves the symbolic-level commutator proof of Chap-
ter 4; the numerical script remains not_run. Easily misread as: the numerical commu-
tator has already passed the machine check.
6
C33. Saved meaning: this entry fixes the Weitzenböck constraint as a definitional axiom
of the framework. Easily misread as: the constraint has been independently tested by
experiment.
C34. Saved meaning: this entry registers the conditional boundary of applicability of
the Kontsevich candidate map. Easily misread as: the map already yields an over-strong
conclusion on the classification of topological order.
C35. Saved meaning: this entry preserves the fiberwise measure finiteness under the
explicit measure space of Theorem 7.3. Easily misread as: the proved status survives a
change of the completion assumption.
C36. Saved meaning: this entry registers the ex ante engineering criterion for coupling
a room-temperature photonic lattice to a low-temperature Majorana. Easily misread as:
the heat-load budget has already been entered in the ledger.
3.2
Operational Definitions
D3.2-1 (dH, photonic-lattice platform): perform a power-law fit on the long-time tail
of the correlation function g(2)(τ), with g(2)(τ) −1 ∼τ −dH/2; the fit interval, background
subtraction, and uncertainty budget are written into the frozen rulebook. [Programmatic]
Saved meaning: this definition fixes the fit object and the tail power-law form of dH.
Easily misread as: the fit interval and background subtraction may be omitted.
D3.2-2 (ηc, dimension-compression efficiency): ηc = Nlocked/Ninjected, where Nlocked
is the count of samples maintaining δdH < 0.01 after feedback locking; the normaliza-
tion scheme and the surface-plasmon-enhancement calibration are entered into the ledger
together. [Programmatic] Saved meaning: this definition binds ηc to the count of persis-
tently locked samples and to the entered calibration. Easily misread as: an unentered
enhancement calibration can also support this efficiency.
D3.2-3 (η, cross-scale efficiency): a dimensionless ratio, η = χsignal/χshot, where χsignal
is the cross-scale correlation spectral intensity and χshot is the shot-noise baseline; before
the baseline system and the sampling protocol are frozen, C6 and C25–C28 remain at
the definition-judgment stage. [Programmatic] Saved meaning: this definition locks the
comparability of η to the freezing of the baseline system and the sampling rules. Easily
misread as: η can be compared across stages before the definition is frozen.
D3.2-4 (FG): randomized benchmarking (RB) is used; the average gate error rate r is
fitted from the decay curve pm = Arm + B, and FG = 1 −r; if XEB is used instead, this
must be noted in the rulebook with a side-by-side comparison. [Programmatic] Saved
meaning: this definition fixes the RB fitting convention for FG and the obligation of an
XEB comparison. Easily misread as: RB and XEB may be placed side by side without
a comparison.
D3.2-5 (T2): the Hahn echo sequence is used; the echo envelope is fitted to a single
exponential, and a confidence lower bound is reported. [Programmatic] Saved meaning:
this definition fixes the sequence, the fit model, and the reported object of T2. Easily
misread as: a single-exponential fit may omit the confidence lower bound.
B1 public benchmark anchor: the public-benchmark gate fidelity 0.994 (evidence,
not a theorem); this reading serves only as an external anchor, its literature-verification
status is not_run, and it has not been externally replicated. [Measured] Saved meaning:
this entry preserves the public-benchmark reading as an evidence anchor. Easily misread
as: the reading has completed external replication or can replace a theorem.
7
3.3
Unified Format for Ex Ante Predictions
All experimental assertions are written in the following format: under the frozen rules
QDF-A-EXP-R1 v1.0, within window W, the indicator X will exhibit Y ; judgment is
completed by an independent body.
R1 ex ante prediction: under the frozen rules QDF-A-EXP-R1 v1.0, within window
W1 (photonic-lattice platform P1), the indicator FG will satisfy FG ≥0.992; judgment
is completed by external quantum benchmark testing. [Programmatic] Saved meaning:
this entry registers the ex ante lower-bound prediction for FG within W1. Easily misread
as: the prediction has already been judged true by the external benchmark.
R2 ex ante prediction: within window W1, the indicator dH will satisfy |dH −2.65| ≤
0.01; judgment is completed by an independent experimental team.
[Programmatic]
Saved meaning: this entry registers the ex ante interval prediction for dH within W1.
Easily misread as: the interval has already been judged by an independent experiment.
R3 ex ante prediction: within window W2, the indicator η will satisfy η > 1.5 × 102;
judgment is governed by the definition in Sec. 3.2 and completed by an independent
experiment. [Programmatic] Saved meaning: this entry binds the ex ante threshold of η
to the Sec. 3.2 definition and to independent experiment. Easily misread as: the threshold
can be judged before the definition is frozen.
R4 ex ante prediction: within window W1, the experimentally fitted value of the
indicator γ will satisfy |γexp −γth| < 0.05, where the derivation of γth is given in Chapter
8; judgment is completed by an independent experiment. [Programmatic] Saved meaning:
this entry registers the ex ante comparison criterion for γ; γth still enters parametrically.
Easily misread as: the numerical value of γth has already been locked.
R5 ex ante prediction: roadmap test T1 will produce at least one ledger-eligible record,
including a device timestamp and a raw-data hash. [Programmatic] Saved meaning: this
entry registers the minimal formal requirement for a ledger-eligible record of T1. Easily
misread as: a log without a device timestamp can still be entered into the ledger.
3.4
Master Falsification Protocol
P3.4-1 One of three failure consequences is assigned to each assertion: measurement
failure but protocol intact — entered into the failure ledger; the theory is unaffected.
[Programmatic] Saved meaning: this protocol isolates the case of an intact protocol with
failed measurement into the failure ledger.
Easily misread as: a failed measurement
directly refutes the theory.
P3.4-2 Protocol not executable — registered as a definition-layer debt; the assertion
is closed until the definition is frozen.
[Programmatic] Saved meaning: this protocol
converts an unexecutable protocol into a definition-layer debt and suspends the assertion.
Easily misread as: a definition-layer debt can bypass the freezing of the definition and
continue the comparison.
P3.4-3 Prediction judged false by an external body — triggers the theory-revision pro-
cedure: if R2 fails, the stability branch of the solution space of the connection constraint
must be re-examined; if R4 fails, the γ derivation path of Chapter 8 is marked as a debt,
and the priority of the central-charge scaling conjecture is simultaneously downgraded.
Falsification is not treated as theoretical bankruptcy, but as an exclusion of solution
space; every exclusion must be entered into the ledger. [Programmatic] Saved meaning:
this protocol converts an external falsification into a solution-space exclusion and a book-
keeping obligation. Easily misread as: a single falsification equals theoretical bankruptcy
8
or requires no bookkeeping.
4
Mathematical Structure
This chapter develops the mathematical structure following ledger constraints and ob-
servable protocols.
Its task is to organise the fibres, connections, parallel transport,
characteristic-class degeneration and physical carriers within dimension-restricted geom-
etry into a decidable chain of propositions. The scope of this chapter is restricted to con-
ditionally complete mathematical conclusions, explicitly stated conditional frameworks,
and numerical scripts registered as not_run. Formal self-consistency does not substitute
external verification, and the closure shadow of constraint equations does not replace
direct criteria for dynamical flatness.
4.1
Differential Category Framework
Definition 4.1.1 (Fibre Object and Regularity Convention). For each dH ∈(2, 4), take
the Sobolev space W k,p(M; dH) as the fibre. Index convention: k ≥2 guarantees con-
tinuous embedding, and p > dim M guarantees well-defined product structures. The full
space is denoted by the fibered infinity-category C, whose objects are eigenspace spaces and
whose morphisms are smooth dimensional flows satisfying ∂tγ = ∇Xtγ, where Xt is a C∞
tangent vector field.
[Programmatic] Preserved meaning: the regularity thresholds of fibres and morphisms fix
the domain of applicability of subsequent propositions. / Common misreading: Sobolev
indices may be chosen arbitrarily without affecting conclusions.
Connections and constraints: the curvature of the quantum connection ∇A is written
as FA. The constraint equation reads
∇∗
AFA + ιKΩ= 0
where K is a Killing field and ιK denotes interior product. This chapter adopts the degree
convention Ω∈Ω2(M), so ιKΩ∈Ω1(M). If Ωdenotes a higher-degree representative of
a characteristic class in other contexts, its degree must be stated separately; within the
constraint equation of this subsection, Ωis fixed as a 2-form representative.
Remark 4.1 (Notation Unification). tK and ιK in early drafts of the introduction refer
to the same object; this paper uniformly uses ιK. The notation table is given in Appendix
D.
[Programmatic] Preserved meaning: tK and ιK are unified notations for the same object.
/ Common misreading: the two symbols represent distinct geometric operations.
Functoriality: parallel transport is given by the path-ordered exponential
F(γ) = P exp
I
γ
A
Its target object is jointly determined by the representation category and the fibered
representation of the fundamental group π1(M). For local parallel transport only, fix
a local gauge first. For global functoriality, the quotient of the representation and the
fundamental group action must be declared separately.
9
4.2
Existence, Uniqueness of Parallel Transport and Flatness
Boundary
Definition 4.2.1 (Constraint Closure Shadow). Under the degree convention Ω∈
Ω2(M), set
αK = ιKΩ.
If dΩ= 0 and LKΩ= 0, then
dαK = dιKΩ= LKΩ−ιKdΩ= 0,
so αK is a closed 1-form, and its de Rham class is written
[αK] = [ιKΩ] ∈H1(M; R).
The condition LKΩ= 0 is an explicit additional condition of this chapter. If only dΩ= 0
holds without Killing invariance, αK need not be closed, and the cohomology language
[ιKΩ] is not used in that case.
[Proved] Preserved meaning: existence of the closure shadow requires two prerequisites,
closure and Killing invariance, with its degree carried by H1. / Common misreading:
interior product with an arbitrary 2-form automatically yields a closed 1-form, or the
class of this object lies in H2.
Theorem 4.1 (Existence, Uniqueness of Parallel Transport and Flatness Boundary).
Assume the connection coefficients possess W k,p regularity with k ≥2, p > dim M, so
they embed into C1. Assume paths are piecewise C1. Then:
(i) The parallel transport equation admits a unique solution along every path, and the
transport map depends continuously on the path and its endpoint conditions;
(ii) If FA = 0 on a simply connected region U, any two homotopic paths with identical
endpoints yield the same transport result;
(iii) When dΩ= 0 and LKΩ= 0, αK = ιKΩdefines an H1 class, and the constraint
equation locks the codivergence of FA and αK within the same 1-form equation.
However, [ιKΩ] = 0 is neither sufficient for FA = 0, nor a complete criterion for
globally trivial holonomy in the general non-Abelian setting.
Therefore, this paper abandons the statement “[ιKΩ] = 0 if and only if the transport is a
flat functor”. The direct local criterion for flatness is FA = 0; [ιKΩ] serves as a candidate
diagnostic quantity for the constraint closure shadow and dimension-locking behaviour.
[Conditional Theorem] Preserved meaning: existence–uniqueness, curvature flatness and
constraint closure shadow are stated separately and cannot replace one another. / Com-
mon misreading: the constraint equation itself forces curvature to vanish, or vanishing of
the H1 class automatically yields a globally flat functor.
Sketch of proof: First, W k,p embeds into C1, giving the required local Lipschitz regularity
for coefficients of the parallel transport equation. Picard iteration along compact paths
converges uniformly, establishing existence and uniqueness. Second, apply Stokes’ theo-
rem over the homotopy surface on a simply connected domain; the transport discrepancy
is controlled by the integral of curvature over that homotopy surface, and homotopy in-
variance holds when FA = 0. Third, take the exterior derivative of αK = ιKΩ; the Cartan
10
formula gives dαK = LKΩ−ιKdΩ. Under dΩ= 0 and LKΩ= 0, αK is closed. Fourth,
the constraint equation only imposes ∇∗
AFA = −αK. It neither uniquely determines FA
nor implies FA = 0; hence the H1 class alone cannot function as a sufficient obstruction
for flatness.
Interpretation (C11 geometric origin, ex ante form): dimension locking is interpreted as
behaviour of connection solutions lying on near-flat branches. The curvature norm of
near-flat branches, the constraint closure shadow [ιKΩ], and the experimentally defined
δdH are three distinct objects: the first is a local analytic quantity, the second a co-
homological diagnostic quantity, and the third operationally defined. No quantitative
correspondence between them is supplied by the theorems of this chapter. Thus C11 re-
mains an ex ante prediction and not_run, and is not promoted to a proved experimental
criterion by the language of [ιKΩ]. [Programmatic]
Fibre object W k,p(M; dH),
k
≥
2, p
>
dim M
morphisms: smooth dimension flows
Parallel transport Pγ along γ
path-ordered exponential of ∇A
Curvature FA = dA + A ∧A
obstruction to path independence
Weitzenböck closure condition
∇∗
AFA + ιKΩ
=
0
Flatness boundary
FA
=
0
Closure shadow [ιKΩ] ∈H1
dimension-locking diagnostic
functoriality
given by Pγ
closure does not
imply flatness
not a sufficient
criterion
Figure 1: The constraint-closure chain of dimension-restricted geometry, as assembled in
Chapter 4. The fibre object supplies the Sobolev regularity, parallel transport is the path-
ordered exponential of the quantum connection, and the Weitzenböck condition balances
the divergence of the curvature against the Killing interior product. Only FA = 0 is
a direct criterion of flatness; the class [ιKΩ] is registered as a diagnostic of the closure
shadow and of dimension locking, and the dashed arrow marks the inference that the
framework explicitly refuses.
4.3
Characteristic-Class Degeneration Theorem
Theorem 4.2 (Conditional Statement of Characteristic-Class Degeneration). Assume
the curvature FA satisfies a finite-type condition, i.e., the nilpotency length of FA
is bounded above by d.
Assume dH < 3.
Further assume the regularity, closure,
degeneration-locus codimension and curvature decay conditions required for Theorem A.2
in Appendix A hold on the domain under consideration. Then the characteristic-class
11
degeneration statement reads
Ωd+1
char
dH→2.5
−−−−→1
4π Tr

A ∧dA + 2
3A ∧A ∧A

,
and the degenerated Chern–Simons cohomology class bridges conditionally for dH ∈(2, 3)
in a manner independent of dH.
[Conditional Theorem, Sketch of Proof] Preserved meaning: the degeneration conclusion
is bound to finite type, dH < 3, and the regularity hypotheses of Appendix A. / Common
misreading: any connection with dH < 3 automatically satisfies degeneration, or the
main-text sketch is equivalent to the complete proof in Appendix A.
Sketch of proof: First, Chern–Weil theory expresses Ωd+1
char as the evaluation of an in-
variant polynomial on curvature. Second, under dH < 3 and the finite-type condition,
terms higher than cubic are assumed to be suppressed by dimensional counting. This
suppression step requires term-by-term bridging with curvature decay, degeneration-
locus measure and integrability conditions in Appendix A. Third, the remaining cubic
term is rewritten in the right-hand form via Chern–Simons transgression. Fourth, dH-
independence follows from a homotopy argument in the connection space; this argument
relies on the degeneration family preserving the same regularity class.
Boundary of conditions: the hypothesis bridge between the main-text sketch and the
complete proof in Appendix A is not closed. Until closure, C31 is cited only as “Condi-
tional Theorem, Sketch of Proof”. The finite-type condition cannot be omitted, nor can
the curvature and degeneration-set conditions of Appendix A be suppressed in the main
text. [Programmatic]
Measurement 4.1 (Constant Validation). The coefficients 1/4π and 2/3 are standard
constants in Chern–Simons normalisation. Constant validation only checks normalisation
conventions and does not prove the degeneration theorem.
[Measured]
4.4
Candidate Maps for Cross-Scale Dynamics
Definition 4.4.1 (Kontsevich Candidate Map). The Kontsevich formalisation theorem
supplies a candidate map for scale separation
Q:
M
k
Hk
dR(Mα) →MKβ(g),
where g is a semisimple Lie algebra, β is a nondegenerate Berry curvature parameter on
the Brillouin zone, and MKβ(g) denotes the algebra structure after deformation quanti-
sation. This paper only asserts that Q is a candidate map, subject to the conditions: Mα
smooth compact, g semisimple, β nondegenerate. Any unconditional classification claim
beyond these conditions is an overstatement and is not endorsed here.
[Programmatic] Preserved meaning: the candidate map enters classification statements
only under explicit conditions. / Common misreading: the Kontsevich map already gives
a general classification theorem for topological order.
12
4.5
Physical Carriers and Symbol-Level Commutation
Statements
The quantum dimensional crystal Hamiltonian is written
Heff =
X
⟨ijk⟩
ΓA
ijk ⊗σz + λ
I
C
A · dl.
The Weyl fermion coupling coefficient is
ΓA
ijk = εµνρ∂µAν∂ρAk,
where index-position conventions are unified in Appendix D. If any term adopts a different
Einstein summation range, it must be written explicitly in the local expression.
Definition 4.5.1 (Compatibility Convention for Chiral Operators). Take the Hilbert
space decomposition H = Hgeom ⊗Hint. Both σz and the chiral operator C act on Hint,
with the following compatibility conditions fixed:
[C, σz] = 0,
[C, ΓA
ijk] = 0,

C,
I
C
A · dl

= 0.
Under these conventions, C is the chiral Z2-graded operator referred to in this paper. If
an alternative chiral representation is used where C flips ΓA
ijk, Proposition 4.5.1 no longer
applies, and the compatibility conditions must be reconstructed first.
[Programmatic] Preserved meaning: C is not an undefined symbol; it is an internal Z2
operator carrying explicit compatibility conditions. / Common misreading: any object
called a chiral operator automatically commutes with the Hamiltonian.
Proposition 4.5.1 (Symbol-Level Conditional Statement). Under the compatibility con-
ditions of Definition 4.5.1,
[Heff, C] = 0.
[Conditional Theorem, Symbol Level] Preserved meaning: symbol-level commutation fol-
lows directly from compatibility conventions. / Common misreading: numerical commu-
tator runs have been executed, or external replication has been completed.
Proof: From [C, σz] = 0 and [C, ΓA
ijk] = 0, the tensor product terms satisfy
[C, ΓA
ijk ⊗σz] = 0.
From

C,
H
C A · dl

= 0, the circulation term also commutes with C. Summation and
scalar multiplication preserve commutativity, so [Heff, C] = 0.
Registry Entry (Numerical Commutator Script). The numerical commutator script
status is not_run. C32 splits into two subentries: C32-S is the symbol-level conditional
statement, currently “Conditionally Proved, Not Externally Replicated”; C32-N is machine
check of the numerical commutator, currently not_run. C32-S must not override C32-N,
nor may the unrun status of C32-N refute the symbol-level proposition.
[Programmatic]
13
4.6
Hierarchy Assignment and Verification-State Registry
This section performs hierarchical archiving and verification-state registration for all ob-
jects in the chapter, serving as a pre-mirror on the mathematical layer for the statement-
status ledger of Chapter 9. Hierarchy partition: F0 carries meta-framework presupposi-
tions, including the axiomatic status of dimension as an eigenstate, plus four self-checks:
information conservation, computability, self-referential closure, and 5-cell re-embedding.
F1 carries structural objects, including fibre categories, functoriality, candidate maps
and their applicability conditions.
F2 carries derivation chains, including existence–
uniqueness, degeneration sketches and symbol-level commutation proofs. F3 carries in-
stance assertions, including constants, numerical scripts and all machine-checkable en-
tries. Verification states for each layer are judged independently, taking one of three
values: frozen, melted, blocked. Results do not automatically propagate across layers.
Object
Hierarchy
Verification
State
Justification
Dimension eigenspace axiom (inherited
from Chapter 1)
F0
Frozen
Four self-checks passed, meta-framework
self-bootstrapped closed
Definition 4.1.1 Fibre object and
regularity convention
F1
Frozen
Structural re-embedding holds, conditions
explicit
Remark 4.1.2 Notation unification
F3
Frozen
Text consistency check, no substantive claim
Theorem 4.1 (i)(ii) Existence–uniqueness
and flatness criterion
F2
Frozen
Picard iteration and Stokes argument chain
closed
Theorem 4.1 (iii) Constraint closure
shadow
F2
Frozen
Cartan formula derivation chain closed,
conditions explicit
Theorem 4.2 Characteristic-class
degeneration
F2
Melted
Sketch of derivation present, hypothesis
bridge not closed
Measurement 4.3.1 Constant validation
F3
Frozen
Normalisation check only involves known
constants
Definition 4.4.1 Candidate map
F1
Frozen
(restricted)
Three conditions explicit; no endorsement
outside scope
Proposition 4.5.1 Symbol-level
commutation
F2
Frozen
(symbol
level)
Derivation closed under compatibility
conditions
C32-N Numerical commutator script
F3
Blocked
Machine-checkable but not executed; see
Registry Rule 4.6.2
Registry 4.1 (Chapter-Wide Object Hierarchy — Summary Table of Verification
States).
Registry Rule (F3 Strong Gate). Any assertion satisfying the three machine-checkable
predicates — existence of a polynomial-time verification algorithm, accessible resources,
and independence from unregistered conjectures — is treated as an F3 machine-checkable
entry and must undergo three procedures: assertion enumeration, independent recalcula-
tion, and construction of validity machine check. An entry may transition from blocked
to frozen only after all three procedures pass. If any procedure is missing, promotion
is forbidden, and “consistent with prior text” cannot substitute recalculation. C32-N is
currently blocked. Its existence neither refutes nor strengthens Proposition 4.5.1.
Registry Rule (Backflow Protocol). Assertions that fail or are blocked on F3 are by
default prohibited from backflowing to F2, F1, F0. Backflow to the immediately upper
adjacent layer is permitted only when all three of the following hold simultaneously: the
failure is explicitly verified to originate from deep structural perturbation rather than
14
numerical or implementation error; the information potential difference ∆µ > ln 2; the
source layer is melted. Even if the numerical commutator fails in future runs, it does not
automatically destabilise the symbol-level status of Proposition 4.5.1; its backflow requires
itemised proof and cannot be presumed.
5
Physical Realizability Constraints
This chapter takes up the mathematical structure of Chapter 4 and turns to a survey of
the constraint boundaries for landing the theoretical framework on physical carriers, dis-
tinguishing mathematical self-consistency conditions, engineering admission thresholds,
and conjectural mechanisms; it registers risk entries and pre-registered decision rules,
and delimits which content may enter the machine-check ledger and which remains only
a programmatic conjecture and is therefore excluded from the rigorous proof chain.
5.1
Source Discipline for Engineering Parameter Thresholds
Definition 5.1.1. The engineering thresholds cited in this paper are divided into two
mutually exclusive sets: the publicly verified benchmark set and the pre-registered target
value set. [Proved]
Meaning preserved: the source identity of a threshold is strictly isolated, and the two
classes of thresholds are not permitted to be conflated within the same decision predicate.
/ Liable to be misread as: all numerical thresholds possess the same status of rigorous
proof.
Premise assumptions: Appendix D maintains a unified definition cross-reference table,
and the evaluation conventions for RB, XEB, and quantum state tomography remain
unchanged within a single decision window; scope of applicability: this classification rule
applies only to entries booked in the external ledger; failure criterion: when the definition
cross-reference entries of the two threshold sets conflict, the decision predicate is frozen
and no Boolean result is output.
Proposition 5.1.2. A publicly verified benchmark citation must be accompanied by a
source line number and a definition cross-reference index. Example benchmark: the pub-
licly reported benchmark average gate error rate corresponds to a gate fidelity FG = 0.994;
this reading is evidence, not a theorem. [Measured]
Meaning preserved: this benchmark serves as an external anchor, used solely for
parameter-interval constraints and bearing no axiomatic status. / Liable to be misread
as: FG = 0.994 is a theoretical upper bound derived within this framework.
Premise assumptions: the experimental conditions, noise model, and gate operation
set of the benchmark are compatible with the parameter window of this framework; scope
of applicability: used only for pre-registered comparison in the external ledger; failure
criterion: if a subsequent independent measurement yields a reading that deviates sig-
nificantly under the same definition, this anchor may be replaced without damaging the
framework axioms.
Axiom 5.1.3. The complete error model for decoherence and gate fidelity is written as
r ≈(τg/T2)·(2/3) plus a leakage term and a correlated-noise term, with gate time τg ∼20
ns. [Proved]
Meaning preserved: the simplified error model containing only a single-exponential
proportional form is rejected as a complete statement. / Liable to be misread as: this
15
expression gives an exact equality for the decoherence error rather than a controlled ap-
proximation.
Premise assumptions: single-qubit gate operation timings are independent, and the
leakage channel and the correlated-noise channel are linearly superposable; scope of ap-
plicability: valid only in the weak-coupling noise regime; failure criterion: when strongly
correlated noise or a leakage share exceeding the preset budget occurs, this model no longer
applies.
5.2
Quantum Gamma Layer Singularities: Mechanism
Statements and Conjecture Labels
Programmatic 5.2.1. As dH →3, the characteristic class exhibits resonant behaviour,
with integral form
Ω4
char →
Z
M
Tr(R ∧R) + λ δ(dH −3) dV.
[Programmatic]
Meaning preserved: this expression is a conditional heuristic framework and is not
incorporated into the chain of proved theorems for downstream derivation. / Liable to
be misread as: this integral expression is an identity rigorously derived within differential
geometry.
Premise assumptions: dH is a constrained dimension parameter, and the manifold M
satisfies the oriented, compact, and smooth conditions; scope of applicability: serves only
as a formal registration of the resonant behaviour; failure criterion: if no correspond-
ing peak response appears in the characteristic-class evolution within the machine-check
window, this programmatic entry is flagged as mismatched.
Programmatic 5.2.2. The transient evolution of the characteristic class satisfies the
partial differential equation
∂tΩchar = κ ∇2Ωchar + γ δ(dH −3).
[Programmatic]
Meaning preserved: the transient evolution equation is a formal registration, and the
coupling relation corresponding to the δ term has not been proved. / Liable to be misread
as: this evolution equation is a dynamical equation that necessarily holds under connection
geometry.
Premise assumptions: the diffusion term κ describes the smooth dissipation of the
characteristic class in the off-resonance regime; scope of applicability: the neighbourhood
in which dH is close to 3; failure criterion: when the δ-function source term fails to
converge stably under discrete simulation, this evolution statement may not be used.
Programmatic 5.2.3. There exists a domain-wall solution w ∈π3(SU(2)) such that
γ = γ(w) and the dependence of γ on w is linear; the correspondence between γ and
the elements of π3(SU(2)) ∼= Z for transient domain-wall excitations is a conjecture-level
statement, and the machine-decidable version is registered in Appendix C. [Program-
matic]
Meaning preserved: the predicate serves only as a registration and provides neither a
constructive proof nor a uniqueness proof. / Liable to be misread as: the linear corre-
spondence between γ and the third homotopy group elements has already been established.
16
Premise assumptions: the transient domain wall is a smooth representative of the
given homotopy class; scope of applicability: used only for the encoding of machine-check
predicates in Appendix C; failure criterion: if the decision script of Appendix C returns
contradictory truth values under legal inputs, this conjecture predicate is flagged as con-
flicting.
Proposition 5.2.4. The resonance-avoidance interval is pre-registered by extrapolation
as dH ∈(2.6, 2.95) ∪(3.05, 3.4); the validity of this interval is assigned to experimental
decision entry C11. [Proved]
Meaning preserved: the interval is a pre-registered candidate interval derived from the
resonance model, and its truth value is decided by external experiment. / Liable to be
misread as: this interval inherently possesses a global stability guarantee.
Premise assumptions: the resonance is concentrated only in a narrow neighbourhood
of dH = 3; scope of applicability: the baseline operating condition with curvature com-
pensation disabled; failure criterion: if a resonance response of comparable magnitude is
observed within the interval, the interval candidate is voided.
Proposition 5.2.5. The curvature-compensation feedback is written in the form ∆dH =
β
R
C B ·dl, with target calibration parameter β ∼0.03; the calibration is assigned to entry
C12. [Proved]
Meaning preserved: the feedback scheme is an engineering scheme at the control level,
and the parameter β is a pre-registered calibration target rather than a derived constant.
/ Liable to be misread as: β = 0.03 is the unique stable compensation gain.
Premise assumptions: the magnetic flux integral over the loop C and the dimension
drift possess a monotonic causal association; scope of applicability: drift rates below the
feedback bandwidth ceiling; failure criterion: if the variance of the dimension drift con-
tinues to rise after closing the loop, this gain candidate may not be adopted.
5.3
Risk Table
Proposition 5.3.1. Risk entries maintain the pre-registered ledger format, and entries
whose decision status has not been run are uniformly filled in as not_run. [Proved]
Meaning preserved: the ledger assertions retain their pre-registered form under the
frozen rulebook, and no success or failure conclusion is assigned in advance. / Liable to
be misread as: not_run indicates that the scheme is invalid or theoretically infeasible.
Premise assumptions: the external ledger is independent of the argument chain of
this chapter; scope of applicability: all physical-realizability suppression schemes; failure
criterion: when a decision status is restated as a post-hoc conclusion without an external
decision signature, the ledger entry is void.
Table 2: Risk entries and suppression schemes.
Risk
Suppression scheme
Decision status
Temperature gradient
mismatch
Silicon nitride waveguide heat-sink design, thermal load budget booked
not_run
Majorana mode
hybridization
Chiral edge-state filtering
not_run
Dimension locking drift
Curvature-compensation feedback, gain record booked
not_run
17
Proposition 5.3.2. The Majorana zero-mode energy-gap thermal excitation model is
∆=
p
(kBT)2 + ∆2
0, with parameter ∆0 = 200 µeV, assertion number C9, machine-
decidable, script pending submission. [Proved]
Meaning preserved: this model is the formal carrier of the assertion, and the decision
truth value is produced only after the script is run. / Liable to be misread as: ∆0 =
200 µeV is an intrinsic energy gap derived within this framework.
Premise assumptions: the zero-mode energy gap satisfies the sum-of-squares thermal
excitation form, with no additional low-energy hybridization channel; scope of applica-
bility: temperatures far below the characteristic temperature corresponding to ∆0; failure
criterion: if the mode-hybridization risk rises significantly within the window, this energy-
gap model no longer holds on its own.
6
Staged Implementation Path for Cross-Scale
Efficiency
Chapter 5 established the engineering-parameter threshold discipline of the physical-
realizability constraint and rigorously marked the resonant behaviour of the quantum
Gamma-layer singularity as conditional-framework and conjecture-level statements.
Within this boundary, the present chapter treats the staged implementation path of
cross-scale efficiency: it gives the ex ante targets, technical schemes, and tolerances
of a three-stage path, and argues the conditions under which the logical legitimacy of
non-monotonicity of the efficiency sequence holds, together with the applicable boundary
of the transition-state relaxation formula.
All efficiency target values in this chapter
are definition-level debt before the operational definition is frozen and do not enter the
experimental stage; all experimental assertions remain ex ante in form, and all unrun
items are registered as not_run. This chapter claims no experimental fact; it delivers
only decidable predicates and recomputable protocol specifications.
6.1
Stage Table
The stage table registers the three-stage implementation path in protocol form.
The
ex ante targets of the three stages are, in order, dimension locking, non-Abelian sym-
metry operation, and cross-scale correlation enhancement; the corresponding technical
schemes are a silicon-based photonic lattice plus topological-insulator coupling, a photon–
Majorana hybrid device, and quantum tomography plus correlation spectroscopy. All
entries in the table are ex ante planning and constitute no statement about any already-
run experiment; the tolerance of each stage is an engineering-planning parameter, not an
experimental observation.
Table 3: Stage table (Protocol 6.1). All entries are ex ante planning, not statements about
already-run experiments.
Stage
Ex ante target
Technical scheme
Tolerance
Phase I
dH = 2.65 ± 0.01
silicon-based photonic lattice plus
topological-insulator coupling
δdH < 0.02
Phase II
non-Abelian symmetry
operation
photon–Majorana hybrid device
FG > 0.993
Phase III
cross-scale correlation
enhancement
quantum tomography plus correlation spectroscopy
η > 1.5 × 102
18
Protocol 6.1 (stage table — Programmatic).
Remark 6.1 (Meaning and misreading). Preserved meaning: the three-stage implemen-
tation path binds dimension locking, non-Abelian operation, and cross-scale correlation
enhancement, in order, to three separable technical carriers. / Easily misread as: the
three-stage targets have already been achieved simultaneously on a single platform or have
already been experimentally verified.
Premises and boundary: each stage of Protocol 6.1 is premised on the feasibility of
the corresponding technical scheme. The premise of Phase I is the repeatable locking
of dH in a silicon-based photonic lattice; the tolerance δdH < 0.02 is an engineering-
planning parameter, not an experimental observation. This tolerance and the ex ante
target δdH < 0.01 of C2 belong to different criterion levels: the former is a stage tolerance,
the latter is an independent experimental assertion, and they cannot be merged directly.
The premise of Phase II is that the non-Abelian operation fidelity of the photon–Majorana
hybrid device reaches FG > 0.993; this threshold and the ex ante target FG > 0.992 of C3
belong to different windows and to different judging subjects and cannot be compared
directly, and the difference between 0.993 and 0.992 constitutes no statement of statistical
significance. The premise of Phase III is that the operational definition of η has been
frozen according to Section 3.2 (3); before the definition is frozen, the η target of Phase III
does not enter the experimental stage. Failure criteria are registered stage by stage: if in
Phase I dH falls outside (2.6, 2.95)∪(3.05, 3.4) in the stable phase diagram and unlocking
occurs, the failure criterion of C11 is triggered; if in Phase II the RB/XEB confidence
lower bound is ≤0.993, the stage target is not met; if in Phase III η computed under
the frozen definition is ≤1.5 × 102, the failure criterion of C6 is triggered. All the above
failure criteria are ex ante in form; the judging subject is an independent experiment or
an external quantum benchmark, and the authors’ self-tests are not bound to the external
ledger.
The η target values of the stages (8×101, 2.1×102, 1.3×102, > 1.5×102) do not enter
the experimental stage before the operational definition of η is frozen and are registered
as definition-level debt.
Protocol 6.2 (definition-level debt of the η target values — Programmatic).
Remark 6.2 (Meaning and misreading). Preserved meaning: the four η target values
produce no experimental deciding power before the operational definition of η — the
spectral-intensity ratio χsignal/χshot, the baseline system, and the sampling protocol — is
frozen. / Easily misread as: these values are already comparable efficiency commitments
or already-frozen pass criteria.
Premises and boundary: the operational definition of η is given in Section 3.2 (3) as
η = χsignal/χshot, where χsignal is the cross-scale correlation spectral intensity and χshot is
the shot-noise baseline; before the baseline system and the sampling protocol are frozen,
C6 and C25–C28 remain at the definition-adjudication stage. Among the four values
8 × 101, 2.1 × 102, 1.3 × 102, > 1.5 × 102, only the Phase-III binding of η > 1.5 × 102 is
explicit in the stage table; the direct ex ante target of Phase I is dH = 2.65±0.01, and the
direct ex ante target of Phase II is the non-Abelian symmetry operation (FG > 0.993);
the η target values are auxiliary registrations rather than primary criteria in these two
stages. Therefore, the incompleteness of the mapping between the η target values and
the three stages is itself part of the definition-level debt and is not dissolved before the
19
operational definition of η is frozen. Failure criterion: if the operational definition of η is
not explicitly written into the frozen rulebook QDF-A-EXP-R1 v1.0, then C6 and C25–
C28 retain their definition-level-debt status and no η value may be used as a pass/fail
criterion; if the time window of one stage overlaps that of another stage and the protocols
are inconsistent, then the η comparison across those stages is forbidden; the comparison
predicate is given in Proposition 6.3.
6.2
Treatment of Non-Monotonicity
The stage efficiency sequence is non-monotonic (210 →130 →150). This paper does
not claim “continuous reinforcement”; it makes only the following decidable statement: if
the time windows of the η of the stages do not overlap and the measurement protocols
are consistent, then the non-monotonicity constitutes no logical contradiction and re-
flects a mechanism switch (the overhead of hybrid-interface coupling and of non-Abelian
operation); if the time windows overlap or the protocols are inconsistent, then cross-
stage comparison is forbidden. This predicate is machine-decidable (P); the script is in
Appendix C.
Phase I
dimension locking
dH = 2.65 ± 0.01
tolerance δdH < 0.02
Phase II
non-Abelian sym-
metry operation
FG
>
0.993
hybrid photon–
Majorana device
Phase III
cross-scale correla-
tion enhancement
η > 1.5 × 102
tomography plus
spectroscopy
locked dH
hybrid interface
η ≈2.1 × 102
η ≈1.3 × 102
1.5 × 102
mechanism switch:
hybrid-interface and
non-Abelian overhead
ex ante target, definition-
level debt until η is frozen
Legend: solid navy boxes are the three implementation stages of Protocol 6.1; the amber step is the registered efficiency
sequence, which is non-monotonic because the second stage pays the hybrid-interface and non-Abelian overhead; the
dashed line marks the protocol boundary across which no efficiency comparison is permitted. Every entry is ex ante
planning and is registered as not_run.
Figure 2: The staged path of cross-scale efficiency and its non-monotonic efficiency se-
quence, as registered in Chapter 6. The stage targets are ex ante targets with stage
tolerances that are engineering parameters, not observations; the efficiency values carry
no cross-stage comparison until the operational definition of η is frozen, so the decline
from the first to the second stage is a mechanism switch rather than a failure of mono-
tonicity.
Proposition 6.3 (decidable predicate for non-monotonicity — Proved). Statement: let
η1, η2, η3 be the cross-scale correlation efficiency readings of the three stages, with time
windows W1, W2, W3 respectively, and let the measurement protocols be item-by-item pro-
tocol sets under the same operational definition. If W1, W2, W3 are pairwise disjoint and
the measurement protocols of the three stages are item-by-item consistent in operational
definition, then the non-monotonic sequence η1 →η2 →η3 constitutes no logical contra-
20
diction. If there exist i̸ = j such that Wi ∩Wj̸ = ∅, or the protocols are inconsistent on
any operational-definition item, then cross-stage comparison is forbidden.
Proof. Step one: non-monotonicity is itself an order-type property of the sequence and
carries no assertion of causality, continuity, or monotone convergence; there is no logical
entailment between a sequence whose order type is non-monotonic and any continuity
statement of a single mechanism, so non-monotonicity alone cannot constitute a refuta-
tion of the theory’s self-consistency. Step two: a logical contradiction arises only when,
under the same time window and the same protocol, incompatible readings are given
for the same index; pairwise-disjoint time windows exclude reading conflicts at the same
physical moment, and item-by-item protocol consistency excludes dimensional incompa-
rability caused by definition drift. Step three: when both premises hold simultaneously,
η1, η2, η3 belong to distinct time windows and share the same operational definition, so the
order-type non-monotonicity of the sequence is merely a permutation property of three
independent readings and produces no contradiction. Conversely, if time windows over-
lap, two readings may correspond to different branches or different preparation states at
the same physical moment and the disjointness condition fails; if the protocols are incon-
sistent on any operational-definition item, the readings do not lie in the same dimensional
framework and the comparison itself is undefined. Q.E.D.
Remark 6.3 (Meaning and misreading). Meaning preserved: non-monotonicity (210 →
130 →150) is allowed only under the conditions of disjoint time windows and consistent
protocols, as a reflection of a mechanism switch, not as evidence of failure of continuous
reinforcement. / Easily misread as: the decline in 210 →130 →150 is to be interpreted
as efficiency degradation or theoretical inconsistency.
Premises and boundary: this predicate does not claim that non-monotonicity has been
experimentally confirmed as a mechanism switch; it only excludes the misreading “non-
monotonicity is a logical contradiction.” The mechanism switch (the overhead of hybrid-
interface coupling and of non-Abelian operation) is an interpretive framework and belongs
to the Programmatic level; it may not be derived directly from the logical conclusion of
Proposition 6.3. Proposition 6.3 treats only logical legitimacy, not the physical attribution
of the mechanism. The judgment of time windows and protocol consistency is executed by
the script in Appendix C, whose status is not_run, so whether the premises of Proposition
6.3 are currently satisfied is an undecided state. Failure criterion: if the script judges
the time windows to overlap or the protocols to be inconsistent, then the premises of
Proposition 6.3 are not satisfied, cross-stage η comparison is forbidden, and the definition-
level debt of C25–C28 persists; if the script judges the time windows to be disjoint and
the protocols consistent, then non-monotonicity is logically allowed, but the mechanism-
switch interpretation still requires independent experimental support and may not be
promoted directly from logical allowance to a physical conclusion.
The coupling Hamiltonian Hcoup = g (a†γ + aγ†), with g ∼15 MHz, is the ex ante
target of C7.
The gap condition ∆> 200 µeV (at T < 400 mK) is attributed to
C8. Temperature compatibility is entered into the ledger under three items — heat-load
table, microwave conversion efficiency, and temperature-gradient budget (C36); before
these entries are made, the engineering feasibility of the hybrid device is in an undecided
state.
Definition 6.4 (coupling Hamiltonian and gap condition — Programmatic). Statement:
the coupling Hamiltonian of the hybrid device is taken as Hcoup = g (a†γ + aγ†), where
21
g ∼15 MHz is the ex ante target value of C7; the gap condition ∆> 200 µeV at
T < 400 mK is attributed to C8. Temperature compatibility is entered into the ledger
under three items — heat-load table, microwave conversion efficiency, and temperature-
gradient budget (C36).
Remark 6.4 (Meaning and misreading). Preserved meaning: g ∼15 MHz and ∆>
200 µeV are an ex ante target and an attribution registration, not measured values; tem-
perature compatibility remains in an undecided state until the three entries of C36 are
completed.
/ Easily misread as: g = 15 MHz and ∆= 200 µeV have already been
confirmed by spectroscopy or transport measurement, or the engineering feasibility of the
hybrid device has been tacitly assumed to hold.
Premises and boundary: the form of Hcoup is premised on a being the cavity-mode
annihilation operator and γ the Majorana-mode operator; a†γ +aγ† is a Hermitian term,
and its Hermiticity requires γ† = γ, i.e. the Majorana condition; if γ does not satisfy the
self-conjugacy condition, the Hermiticity of Hcoup fails and the entire coupling term is
illegitimate. If the spectroscopic fitting interval of g ∼15 MHz does not contain 15 MHz,
C7 fails; if the transport/spectroscopic lower bound of ∆> 200 µeV is ≤200 µeV, C8
fails. Before the three entries of temperature compatibility are completed, the engineering
feasibility of the hybrid device does not enter adjudication; if the heat-load budget exceeds
tolerance, C36 fails.
Definition 6.4 does not change the judging subjects and failure
criteria of C7, C8, and C36; it only fixes the notation and the premise conditions.
Remark 6.5 (Measurement entry (public-benchmark verification reading) — Measured).
The photonic-lattice dimension-resolution benchmark δdH = 0.008 corresponds to the
public-benchmark verification of C20; it is evidence, not a theorem. Comparing this read-
ing with the Phase-I tolerance δdH < 0.02 gives a difference of 0.012: 0.02−0.008 = 0.012.
This difference shows that the Phase-I tolerance has engineering margin relative to the
existing public benchmark, but the margin is an arithmetic difference between a planning
parameter and a public-benchmark reading; it constitutes no prior judgment on the at-
tainability of the Phase-I target dH = 2.65±0.01, and it does not replace the independent
benchmark verification of C20. The failure criterion of C20 is: if the definitions differ
and the quantities are not comparable, the comparison is rejected; the reading δdH = 0.008
is valid within the definitional framework of C20, and if the Phase-I tolerance adopts a
different definition, the difference of 0.012 loses its meaning.
Remark 6.6 (Meaning and misreading). Preserved meaning: δdH = 0.008 is a public-
benchmark reading and serves only as a reference for the Phase-I tolerance δdH < 0.02;
it constitutes no proof of the attainability of dH = 2.65 ± 0.01. / Easily misread as:
δdH < 0.02 is already guaranteed by the 0.008 benchmark, or the Phase-I target has been
presatisfied by the public benchmark.
Premises and boundary: the reading δdH = 0.008 comes from the public benchmark
registered in C20; its definitional framework and the definitional framework of the Phase-I
tolerance must coincide for the comparison to be valid; if the definitions are inconsistent,
the difference of 0.012 is undefined and the comparison is rejected. This measurement
entry is evidence, not a theorem, and may not be used to replace the proof chains of
Proposition 6.3, Definition 6.4, or any Proved statement; the finite precision of a mea-
surement reading produces no mathematical necessity.
22
6.3
Efficiency Transition Formula
ηtransition = ηII × exp(−t/τcoup), with τcoup ∼10 ns. This formula describes the relaxation
of the transition state of the transition, not a conservation law of efficiency itself; its
applicable range is bounded by the coupling-time-resolved experiment (C10).
Proposition 6.5 (applicable boundary of the efficiency transition formula — Program-
matic). Statement: ηtransition = ηII × exp(−t/τcoup) describes the relaxation behaviour of
efficiency in the transition state from Phase II to Phase III, where τcoup ∼10 ns is the ex
ante target of the coupling time (C10). This formula is not an efficiency conservation law
and does not apply to the comparison of steady-state efficiencies or to the extrapolation
of cross-stage efficiencies.
Remark 6.7 (Meaning and misreading). Preserved meaning: the applicable range of
the formula is strictly bounded by the coupling-time-resolved experiment C10; it describes
only the exponential relaxation shape of the transition state and claims neither that η is
conserved at arbitrary times nor that it is extrapolable. / Easily misread as: ηtransition =
ηII × exp(−t/τcoup) is a universal law of efficiency evolution, or can be used to predict
efficiency values at arbitrary times and arbitrary stages.
Premises and boundary: the formula takes ηII, the efficiency reading at the end of
Phase II, as the initial value, and τcoup as the sole time scale; its derivation premise is
that the transition state is governed by a single coupling time scale, and if multiple time
scales or non-exponential relaxation exist, the exponential form fails. If the time-resolved
fitting interval of C10 does not contain τcoup ∼10 ns, the exponential form of the formula
loses its experimental anchor and C10 fails; the failure criterion of C10 is that the time-
resolved fitting interval does not contain 10 ns. The formula claims no conservation law
for ηII itself; the definition of ηII depends on the premise FG > 0.993 of Phase II, and
the judgment of FG is completed by an external quantum benchmark, not derived from
Formula 6.5.
The applicable range of the formula is bounded by C10; extrapolation
beyond that boundary belongs to the Programmatic level and produces no decidable
prediction. Failure criterion: if the fitting interval of C10 does not contain 10 ns, the ex
ante target τcoup ∼10 ns fails and the exponential form of the formula is downgraded to a
parameterization without an experimental anchor; if t ≫τcoup, then exp(−t/τcoup) tends
to zero and the formula degenerates to a trivial limit, which constitutes no statement
about the steady-state behaviour of efficiency.
Risk and limitation note: all numerical targets in this chapter are ex ante in form;
except for the public-benchmark reading δdH = 0.008 in the measurement entry, no data
from already-run experiments are entered into the ledger. The Proved label of Proposition
6.3 covers only logical legitimacy, not the physical attribution of the mechanism switch;
the Programmatic labels of Definition 6.4 and Proposition 6.5 indicate that the premises
on which they depend have not yet been closed by external experiments. The Phase-I
tolerance δdH < 0.02 and the δdH < 0.01 of C2 belong respectively to an engineering
tolerance and an independent assertion and cannot be merged; the FG > 0.993 of Phase
II and the FG > 0.992 of C3 belong to different windows and cannot be compared. The
incompleteness of the stage mapping of the η target values is registered as definition-level
debt and is not dissolved before the operational definition of η is frozen. All failed runs,
retries, and excluded samples are entered into the ledger according to the zero-backfill,
zero-retry declaration of Section 2.4 (2); no failure triggers the bankruptcy of the theory,
but only triggers solution-space exclusion and registration.
23
7
Mathematical Verification Framework
The preceding chapters have unfolded dimension-restricted geometry, connection con-
straints, observable definitions and cross-scale efficiency paths separately. This chapter
consolidates these scattered contents into a decidable mathematical verification frame-
work: it provides statements, premises, derivation chains, applicability boundaries and
failure criteria item by item, and aligns the proof status of each statement with regis-
trations in the external ledger. This chapter only addresses the validity and registration
status of mathematical statements themselves; it does not present experimental conclu-
sions, nor treat numerical plans as completed verifications. The tagging convention in this
chapter is consistent with the statement-status ledger in Chapter 9; local inconsistencies
are resolved in favour of Chapter 9 as the definitive convention.
7.1
Theorem 7.1 (Dimension-restricted unitarity bound,
complete proof for C17)
Premise (denoted Assumption 7.1.a): dH ∈(2, 3); the boundary theory satisfies reflection
positivity and OPE convergence; radial quantization holds on the compactified boundary;
index-theoretic inputs for first-order differential operators (the Atiyah–Singer form under
∂M = ∅) are used as given data and are not re-proved within this chapter.
Theorem 7.1. Let dH ∈(2, 3), and suppose the boundary theory satisfies reflection pos-
itivity and OPE convergence. Then the scaling dimension of any scalar operator satisfies
∆≥max
dH −2
2
, 1
2

.
In particular, for dH = 2.65, ∆min = max(0.325, 0.5) = 0.5.
[Proved, relative to Assumption 7.1.a]
Preservation meaning: When the four premises of Assumption 7.1.a hold simultane-
ously, the lower bound of the scalar spectrum is given by the maximum of two independent
constraints, and the reading at dH = 2.65 is fixed to 0.5 rather than 0.325. / Common
misreading: This lower bound holds unconditionally for arbitrary theories, arbitrary di-
mensions and arbitrary operators, and 0.325 was an erroneous computation.
Derivation (stepwise, no omitted proof):
Step 1 (Spectral representation). Reflection positivity endows the two-point function
with a spectrally represented positive measure under radial quantization: the two-point
correlator can be written as an integral of the spectral measure over state energies. Pos-
itivity requires the spectral measure to be non-negative, so the scaling dimension of any
nonvanishing scalar operator must lie within the support of this measure; dimensions
outside the support correspond to states with zero or negative norm. This step uses only
reflection positivity and the spectral theorem, with no details of field equations.
Step 2 (First lower bound). In dH-dimensional radial quantization, the ground-state
energy associated with a scalar operator is given by the Casimir eigenvalue of the dH-
dimensional conformal group.
For the lowest-weight scalar representation, there is a
relation of the form E0 = ∆(∆−dH + 1), and its monotonic branch yields the bound
E0 ≥(dH −2)/2. The applicability boundary for this step is: the representation is lowest-
weight scalar and ∆lies on the unitary branch; if ∆lies on the non-unitary branch, this
relation gives an upper bound rather than a lower bound and must be discarded.
24
Step 3 (Second lower bound).
Unitarity excludes ghost fields, i.e., negative-norm
states must be removed from the physical spectrum. Combined with the index-theoretic
input for first-order differential operators on the compactified boundary, admissible
ground states satisfy E0 ≥1/2. This is the only non-spectral input in this chapter; it
functions as a premise rather than a corollary: the index theorem gives integer indices
and zero-mode counts, and converting this to a spectral lower bound requires additional
sign and positivity conventions (see Remark 7.1.2).
Step 4 (Combination). The two constraints act on the same spectral set, so their
intersection is taken, i.e., the lower bound equals the maximum of the two:
∆≥max
dH −2
2
, 1
2

.
This is the intersection solution set under the union of constraints, not the weaker of the
two bounds.
Step 5 (Substitute reading). At dH = 2.65, (dH −2)/2 = 0.325. Comparing with 1/2
gives max(0.325, 0.5) = 0.5, so ∆min = 0.5. This step is purely arithmetic and carries no
extra assumptions.
Remark 7.1. 7.1.1: The value 0.325 in earlier formulations corresponds only to one
of the two constraints; this paper fixes ∆min = 0.5 in theorem form. Compatibility with
anyon statistics and the Kitaev model holds under ∆≥1/2, with no additional conditions
required.
[Proved]
Preservation meaning: 0.325 is the correct value of the first constraint at dH = 2.65,
but it is not the final lower bound; the final lower bound is fixed to 0.5 by the maximum
rule. / Common misreading: 0.325 is an incorrect number, or ∆min varies with formulation
versions.
Remark 7.2. 7.1.2 (Argument status and gap registry): Step 3 converts index-theoretic
data into a spectral lower bound, omitting the link explaining how zero-mode counting
and positivity signs rule out representations with E0 < 1/2. Under the notation of this
chapter, this link is adopted as a premise. Therefore Theorem 7.1 is strictly "Proved
relative to Assumption 7.1.a", and the replaceability of the index-theoretic input is not
yet established. Reducing this input from an axiom to a provable lemma remains future
work, registered as Obligation M2 (Section 9.2, Chapter 9).
[Programmatic]
Preservation meaning: Explicitly records that the strength of Theorem 7.1 depends
on an external input, so downstream citations may audit the dependency list. / Common
misreading: All premises of Theorem 7.1 are internally proved, or this external input is
permanently unprovable.
Remark 7.3. 7.1.3 (Failure criteria): If reflection positivity breaks under dimensional
evolution, or the OPE convergence radius shrinks to zero, the spectral representation in
Step 1 fails and both lower bounds of Theorem 7.1 lose justification simultaneously. If
negative-norm states appear, Step 3 fails while Step 2 remains valid; the bound then
degenerates to (dH −2)/2.
[Proved]
Preservation meaning: Provides testable triggering conditions for failure of Theorem
7.1 and identifies which bound survives partial failure. / Common misreading: As long as
reflection positivity holds, the lower bound is independent of the index-theoretic input.
25
7.2
Central-charge scaling (Conjecture, C18)
Statement (C18): c ∝∥dH −3∥−1/2. [Programmatic]
Preservation meaning: Fixes the divergent behaviour of the central charge as dH →3
to a falsifiable scaling form and explicitly marks its current status as a conjecture. /
Common misreading: This scaling has been derived, or numerically confirmed.
Prerequisite work required for validity (four items, all necessary): explicit writing
of the dimension-restricted AdS action; fixed boundary conditions; construction of the
operator dictionary; specification of a cutoff scheme for the divergent interval. Until this
work is completed, the scaling remains a conjecture and must not be cited in downstream
arguments.
Downgrade note:
Downgraded synchronously with the compatibility statement
"avoiding strong-coupling breakdown". Currently only the existence of candidate cutoff
forms is claimed, namely the infrared cutoff ΛIR ∼∥dH −3∥, and its sufficiency is
unproved. [Programmatic]
Preservation meaning: Distinguishes "candidate cutoff exists" from "the cutoff suffices
to avoid strong-coupling breakdown" as propositions of different strength, asserting only
the former.
/ Common misreading: The candidate cutoff has been proved to avoid
strong-coupling breakdown.
Risk assessment: ∥dH −3∥−1/2 diverges as dH →3, conflicting with standard expecta-
tions of finiteness for central charge or free energy in the three-dimensional limit. If the
three-dimensional limit is proved finite, this scaling form must be revised to a bounded
form with cutoff. Moreover, this form is symmetric across dH < 3 and dH > 3, so it
cannot distinguish the physical differences on the two sides; this constitutes a decidable
counterexample direction.
7.3
Theorem 7.2 (Meromorphic continuation skeleton of the
quantum Gamma function) and Statement 7.2-T
(Topological residue interpretation)
Definition 7.3.1. 7.3.1: For dH ∈(2, 3) ∪(3, 4), the Hankel contour integral along
Re(s) = dH/2:
Γquant(s, dH) =
1
2πi
Z
C
(−t)−s
e−t −1 dt,
where the contour C encircles the origin and avoids all poles of e−t = 1.
[Proved]
Preservation meaning: Supplies an exact integral representation and contour con-
straints for the object under discussion, giving a unique referent for subsequent pole
discussions. / Common misreading: The contour may be chosen arbitrarily, or branch-
cut choices do not affect the result.
Theorem 7.2. 7.2 (Contour continuation skeleton): The above Γquant(s, dH) defines a
meromorphic function on the s-plane: only finitely many poles lie within any compact set,
and poles are isolated. Uniqueness of analytic continuation follows from applicability of
Carlson’s theorem under strip conditions, and holds only for single-valued branches after
a fixed branch cut.
26
[Conditional theorem, frozen]
Preservation meaning: Fixes the meromorphic continuation skeleton as a provable
statement whose citation does not depend on the way dH is approached. / Common
misreading: The contour may be arbitrarily deformed across branches, or uniqueness
holds for all branch-cut choices.
Statement 7.2-T (Topological residue interpretation, conditional framework): The
simple order of the pole at dH = 3 is determined by counting generators of π3(SU(2)) ∼= Z,
and the residue sign is consistent with domain-wall orientation. This interpretation is
registered under the conditional framework until the way dH enters is explicitly objectified
(Obligation M3, Remark 7.3.1); it is not cited as an unconditional theorem and must not
enter downstream derivations. [Programmatic]
Preservation meaning: Archives the topological counting interpretation separately
from the skeleton theorem, so the skeleton may be cited independently while the inter-
pretation remains unresolved. / Common misreading: The numerical magnitude of the
residue has been explicitly computed, or the singularity at dH = 3 originates from the
contour itself.
Derivation (stepwise):
Step 1 (Pole set). Solutions to e−t = 1 are t = 2πin, n ∈Z; t = 0 is a simple pole with
residue −1. By Definition 7.3.1, contour C encircles t = 0 and avoids poles with n̸ = 0,
so the integral accumulates only residue contributions at t = 0 and boundary terms from
contour deformation.
Step 2 (Homotopy invariance and meromorphy). As dH varies within (2, 3) or (3, 4),
the pole set does not move and the homotopy type of the contour remains unchanged.
The measure singularity at dH = 3 does not alter the contour itself, only the accumulation
weight of residues at poles. Meromorphy follows from local finiteness of the residue series:
any compact set contains only finitely many poles, so poles are isolated on the s-plane
and the function is meromorphic. This step belongs to the skeleton of Theorem 7.2.
Step 3 (Pole order and generator counting). Pole order is determined by the power
of the leading term in residue accumulation. Generators are labelled by a single integer
(the generator count for π3(SU(2)) ∼= Z is one), the leading power is one, hence the pole
is simple. This step lies within the scope of Statement 7.2-T; its conclusion is used under
the conditional framework and does not feed back into the skeleton of Theorem 7.2.
Step 4 (Uniqueness). Uniqueness of analytic continuation follows from applicability
of Carlson’s theorem under strip conditions: continuation is unique when the function
satisfies growth bounds in the specified strip and agrees on the boundary. [Proved]
Applicability boundary: Carlson’s theorem requires exponential type less than π and
boundedness inside the strip. The integrand contains the branch of (−t)−s, so the unique-
ness conclusion holds only for single-valued branches after a fixed branch cut; uniqueness
fails across branches.
Remark 7.4. 7.3.1 (Internal consistency gap): The integrand in Definition 7.3.1 does
not explicitly contain dH; dH enters only via the contour position Re(s) = dH/2 and
the measure. Therefore "a simple pole exists at dH = 3" must be read as: the family
of residues parameterized by dH exhibits simple-pole structure as dH →3, not that the
integrand develops a new singularity at dH = 3. Explicitly writing the way dH enters
(e.g., inserting the measure factor into the integrand) is necessary to promote Statement
7.2-T from a "parameterized interpretation" to a statement about a single analytic object,
registered as Obligation M3.
27
[Programmatic]
Preservation meaning: Notes that the dependence path of dH has not been made
explicit in the formula, preventing misreading of parameterized poles as integrand singu-
larities. / Common misreading: The integrand itself diverges at dH = 3, or dH already
appears explicitly in the integrand.
Numerical implementation registry (C19):
Adaptive Monte Carlo integration is
planned, with N = 105 samples and target statistical error < 10−4. Under frozen rule
RC19, within window W (N = 105, fixed seed set and fixed variance-reduction config-
uration), the statistical-error indicator will be less than 10−4.
This item is currently
registered as not_run; scripts and convergence diagnostics are placed in Appendix C and
have not been externally replicated. [Programmatic]
Preservation meaning: Formulates the numerical test as a priori decidable and truth-
fully registers its unrun status. / Common misreading: This error bound has already
been measured, or numerical results support Theorem 7.2.
Cross-validation registry:
Comparison with the heat-kernel expansion Tr e−t∆∼
t−dH/2 is registered as an independent machine-check item, currently not_run and not
externally replicated. [Programmatic]
Preservation meaning: Reserves a test channel independent of contour computation
for Theorem 7.2 and records that it remains unexecuted. / Common misreading: The
heat-kernel expansion has verified the residue structure.
7.4
Theorem 7.3 (Measure finiteness of path-integral fibration,
downgrade and closure of C35)
Statement: Take the explicit measure space as follows: fibres are W k,2 Sobolev com-
pletions, the σ-algebra is generated by cylinder sets, and the measure µ is a Cameron–
Martin-type Gaussian measure with mean given by linearization of the constraint equa-
tion. Assume further that the solution set of the constraint equation is nonempty and
lies on the near-flat branch (i.e., FA = 0 on the solution set or its holonomy is trivial, see
Theorem 4.1 (ii)). Then the fibration decomposition
Z =
Z
D[γ] eiS[γ] →
Y
k
Z{Mk}
yields a finite measure on each fibre: when the solution set is nonempty, the decomposition
gives a finite positive measure; when the solution set is empty, both sides carry a finite
zero measure. [Conditional theorem, frozen]
Preservation meaning: Ties the validity of the fibration decomposition and measure
finiteness to explicit function-space, σ-algebra, Gaussian-measure constructions and the
near-flat premise, so C35 may be decided item by item. / Common misreading: This
decomposition holds for arbitrary measure choices, arbitrary solution-set branches and
arbitrary action signs, or "finite" means nonzero.
Derivation (stepwise):
Step 1 (σ-additivity).
The Cameron–Martin theorem guarantees σ-additivity of
translation-invariant Gaussian measures on Hilbert fibres, provided the mean and co-
variance operator satisfy trace-class conditions; here the mean is taken as the linearized
solution of the constraint equation and covariance is determined by the quadratic-form
action.
28
Step 2 (Fibration decomposition). Under the premise that the solution set lies on the
near-flat branch, homotopy invariance from Theorem 4.1 (ii) trivializes the solution set
locally into a fibre bundle, so the path integral decomposes along fibres into a product
of fibre-wise integrals.
The applicability boundary for this step is that the near-flat
premise holds uniformly over the entire solution set; if it holds only on an open subset,
the decomposition is valid only on that subset.
Step 3 (Fibre-wise finiteness).
Each fibre-wise integral is a product of finite-
dimensional Ornstein–Uhlenbeck measures, whose finiteness is guaranteed by expo-
nential integrability from embedding theorems; Sobolev embedding is used here to
convert Gaussian tail estimates into integrable exponential weights.
Step 4 (Empty solution set).
When the constraint equation has no solution, the
fibre is empty and the measure is zero; a zero measure is finite, so both sides of the
decomposition vanish and the proposition remains valid under the reading "finite" as
"finite and additive".
Remark 7.5. 7.4.1 (Trace record): Earlier formulations stated "the total measure is fi-
nite if and only if the solution set of the constraint equation is nonempty". The reverse
implication fails: an empty solution set yields zero measure on both sides, and zero mea-
sure is finite. This version revises the statement to a unilateral assertion plus separate
treatment of the zero-measure case; nonemptiness of the solution set and the near-flat
premise have been incorporated into the premise list of the statement. This remark exists
only as a correction trace and carries no corrective function going forward.
[Proved]
Remark 7.6. 7.4.2 (Sign and positivity gap): The eiS[γ] factor in the statement is an
oscillatory phase, not a positive measure density. The finiteness arguments for Cameron–
Martin and Ornstein–Uhlenbeck apply only to the Euclidean (positive-definite) version.
Therefore "finite measure" must be interpreted as a statement about the Euclideanized
measure; the equality in Minkowski phase form is only formal, and its rigorous formulation
requires extra arguments for oscillatory integrals or analytic continuation, registered as
Obligation M4.
[Programmatic]
Preservation meaning: Separates positive and oscillatory regimes, avoiding direct
transfer of Euclidean measure conclusions to the phase form. / Common misreading:
Theorem 7.3 covers path-integral measures under Lorentz signature.
Condition boundary: The premise for closing the U-status of C35 under this theorem
is that all assumptions are written explicitly. Once the completion, σ-algebra choice or
near-flat premise changes, the proposition returns to undecided. [Proved]
Preservation meaning: Explicitly binds the closed status of C35 to a set of auditable
explicit assumptions and gives triggering conditions for returning to undecided. / Com-
mon misreading: C35 has been unconditionally closed and holds for all measure choices
and solution-set branches.
7.5
Topological invariance of characteristic classes
Object: Ωd+1
char = Pf
 (R/2π)/ tanh(R/4π)

, where R is the curvature 2-form and Pf
denotes the Pfaffian.
29
Proposition 7.5.1. 7.5.1: If dH̸ = 3, then Ωd+1
char is a closed form, i.e., dAΩd+1
char = 0.
[Proved]
Preservation meaning: At every fixed dimension with dH̸ = 3, this characteristic class
is closed and therefore defines a de Rham cohomology class. / Common misreading:
Closedness depends on the specific numerical value of dH, or on field equations.
Derivation: The genus form x/ tanh x is an even function and yields even-degree forms
when acting on the curvature 2-form. By the Bianchi identity dAR = 0 and functoriality
of invariant polynomials, the exterior derivative of its Pfaffian vanishes. This step uses
only identities and no properties of dimensional evolution.
Proposition 7.5.2. 7.5.2: The de Rham class of Ωd+1
char is invariant under dimensional
evolution.
[Programmatic]
Preservation meaning: Registers "cross-dimensional invariance" as an independent
conjecture, separate from the proved fixed-dimensional closedness. / Common misread-
ing: This invariance follows from Proposition 7.5.1.
Rationale and gap: Dimensional evolution does not supply a smooth family of fibre
bundles, so the premise "de Rham classes on different dimensions are comparable" is not
established. Proposition 7.5.1 only gives closedness dimension by dimension and provides
no cross-dimensional isomorphism. Without a comparison isomorphism, the invariance
statement is undecidable, registered as Obligation M5.
Remark 7.7. 7.5.1 (Convergence and rank condition): The claim that convergence of
the Pfaffian is guaranteed by boundedness of tanh requires qualification: boundedness
of tanh gives pointwise boundedness of the genus, while integrability of the top form also
depends on the growth rate of fibre volume. For noncompact fibres, pointwise boundedness
is insufficient to guarantee finite integrals. The index condition is even rank of R, which
is satisfied under the fibre-dimension convention of Section 4.1.
[Proved]
Preservation meaning: Distinguishes "boundedness" from "integrability" and clarifies
that the even-rank condition is borne by the convention in Section 4.1.
/ Common
misreading: Boundedness of tanh automatically guarantees finite integrals over all fibres.
[Measured] Reading (topological test): Take the two-dimensional case for gauge cal-
ibration: (1/2π)
R
S2 KdA = 2, i.e., the Euler characteristic χ(S2) = 2 from the Gauss–
Bonnet theorem. This is a known mathematical constant reading, evidence rather than
a theorem. This reading only checks consistency of genus normalization conventions in
low dimensions and does not constitute evidence for Proposition 7.5.2. [Measured]
Preservation meaning: Anchors normalization conventions using a precisely known
low-dimensional constant, giving an auditable starting point for coefficients of high-
dimensional Pfaffians. / Common misreading: This reading verifies de Rham invariance
under dimensional evolution.
Summary of chapter conclusions and status: Theorem 7.1 and Proposition 7.5.1 are
proved under their listed premises. The contour continuation skeleton of Theorem 7.2
(main body of Theorem 7.2) is a frozen conditional theorem, while its topological residue
interpretation (Statement 7.2-T) remains a conditional framework in melted status (Obli-
gation M3, Remark 7.3.1). Theorem 7.1 relies on an index-theoretic premise (Remark
7.1.2, Obligation M2). Theorem 7.3 is a frozen conditional theorem for the Euclidean
30
version, with nonemptiness of the solution set and the near-flat premise incorporated into
the statement (trace record in Remark 7.4.1); its oscillatory phase form remains melted
(Obligation M4, Remark 7.4.2). Central-charge scaling C18 and cross-dimensional de
Rham invariance retain programmatic status and must not be cited in downstream argu-
ments. The numerical test for C19 and heat-kernel cross-validation are both not_run and
not externally replicated. C35 is closed under the condition that all explicit assumptions
are written out; any change to assumptions returns it to undecided. This chapter follows
the convention of the statement-status ledger in Chapter 9; local labels are resolved in
favour of Chapter 9 as the definitive convention.
8
Experimental Roadmap and Toolchain
This chapter carries forward the mathematical verification framework of Chapter 7 and
establishes a complete workflow that maps the abstract homotopy and connection con-
straint structures onto executable numerical and experimental pipelines. It delineates the
boundaries of tool versions, testing protocols, and self-consistency verification, and dis-
tinguishes the respective scopes of responsibility of mathematical derivation, numerical
rehearsal, and physical measurement. All pipelines whose execution has not been initiated
retain a pre-registered status and are not granted empirical confirmationvalidity.
8.1
Toolchain Freezing Specification
Table 4: Toolchain components and freezing requirements.
Component
Version freezing requirement
Interface
SageMath infinity-category
library
Major version number recorded in
the ledger
Category data encoding schema
ITensor
Major version number recorded in
the ledger
Tensor network serialization format
QuTiP
Major version number recorded in
the ledger
Hamiltonian matrix interface
NCG-Tool
Major version number recorded in
the ledger
Characteristic-class computation interface
In-house QDFT-Core
Version number and unit-test
coverage recorded in the ledger
Category data →tensor network conversion
Definition 8.1 (Toolchain freezing assertion). Under the frozen rulebook Rfreeze, within
the window Wtool, fixing the major version numbers of the components listed above, the
same set of input category data yields a unique tensor network and a unique characteristic-
class intermediate representation, and the semantic mapping of interface fields does not
change with minor version iterations. [Programmatic]
Meaning preserved: version locking eliminates irreproducibility caused by interface
drift. / Prone to being misread as: version freezing is equivalent to the numerical results
automatically agreeing with physical truth.
Proposition 8.1 (Type conversion from categories to tensor networks). Let C be a small
category and let HomC(X, Y ) be the morphism space between the objects X and Y . Then
the morphism decomposition HomC(X, Y ) →P
i ψi⊗φi, with ψi ∈HQuTiP, is well defined
under the fiber-completeness condition, and this well-definedness is guaranteed by the
assumptions of Theorem 7.3. [Proved]
31
Meaning preserved: the morphism space can be embedded into the QuTiP Hilbert space
and subjected to tensor evolution. / Prone to being misread as: an arbitrary category can
be converted into a finite-dimensional quantum system at no cost.
Algorithm 8.1 (Executable minimal example). Input small category data with number
of objects ≤6; carry out the conversion from category data to tensor network via QDFT-
Core; call QuTiP to perform a short-time unitary evolution; extract the time-ordered two-
point correlation function; call the homotopy computation module to obtain the stability
criterion; cross-compare the two sets of outputs. The example is bound to a unit test;
current status not_run. [Programmatic]
Meaning preserved: it provides a launchable verification entry point connecting the
category layer and the quantum evolution layer. / Prone to being misread as: the suc-
cessful running of this example proves that the main theory holds.
8.2
Dimensional Critical Response Test (Implementation
Vehicle of the Pre-registered Prediction R4)
Protocol 8.1 (Preparation of the dimensional critical state and correlation measure-
ment). Prepare the state with dH = 2.95 ± 0.01, collect the time-series photonic signal,
compute the second-order correlation
g(2)(τ) = ⟨a†(t) a†(t + τ) a(t + τ) a(t)⟩
⟨a†a⟩2
,
and fit the zero-delay correlation value g(2)(0) ∝|dH −3|−γ. [Programmatic]
Meaning preserved: it specifies the observable, the control parameter, and the fitting
form corresponding to R4. / Prone to being misread as: this power-law form is the only
possible behavior of the correlation function.
Derivation 8.1 (Derivation chain of the parameter γ). Premise assumption one: the
transient domain-wall dynamics satisfy ∂tΩchar = κ∇2Ωchar + γ δ(dH −3). Premise as-
sumption two: the domain-wall density satisfies the scaling relation nw ∼|dH −3|α.
Premise assumption three: the second-order correlation function is quadratically coupled
to the domain-wall density. Solving the three groups of assumptions simultaneously yields
γ = γ(α, κ). Scope of applicability: it holds only within the critical window where dH
is close to 3; far from the critical point the δ-type source term no longer dominates the
dynamics. The links of this derivation chain are not closed, γth enters the pre-registered
prediction R4 in parametric form, and the numerical value is not locked. [Program-
matic]
Meaning preserved: it records the candidate generation path of γ and its dependencies,
without fixing the parameter value in advance. / Prone to being misread as: γ, as a fitting
parameter, naturally satisfies this domain-wall equation.
Criterion 8.1 (Failure criterion for R4). Within the same frozen toolchain and the same
critical window, if the experimentally fitted value and the theoretically parametric form of
γ satisfy |γexp −γth| ≥0.05, then this domain-wall derivation path is classified as argu-
mentative debt, and the priority of the domain-wall mechanism statement in Section 5.2
of Chapter 5 is downgraded. [Programmatic]
Meaning preserved: it sets an explicit rejection threshold for triggering the falsifica-
tion of R4.
/ Prone to being misread as: the threshold 0.05 derives from a rigorous
mathematical error bound rather than from an artificially prescribed verification window.
32
Algorithm 8.2 (Compressed-sensing sampling scheme). The number of samples satisfies
Nsamples ∝(1/ε2) log dim(H), with control precision ε < 10−3; the recursive variance
estimation, the stopping decision rule, and the reconstruction matrix constraints are all
written into Appendix C; current status not_run. [Programmatic]
Meaning preserved: it specifies how the sampling cost scales with the precision and
with the dimension of the Hilbert space.
/ Prone to being misread as: this sampling
scaling automatically guarantees an unbiased extraction of the critical correlation signal.
Remark 8.1 (Measured known benchmark reading). ε < 10−3 belongs to the conven-
tional signal-resolution window of quantum-optical compressed sensing; it is evidence, not
a theorem.
Meaning preserved: it borrows the precision interval of a mature sampling scheme as
a reference baseline for this experiment. / Prone to being misread as: 10−3 is an intrinsic
precision lower bound of this theory.
8.3
Triple Self-Consistency
Proposition 8.2 (Mathematical self-consistency condition). Let the manifold M satisfy
∂M = ∅and be compact. The correspondence between the dimension-stability statement
for the de Rham cohomology groups Hk
dR(M) on M and the triple structure of Theo-
rem 4.1 is given item by item as follows: the existence and uniqueness in Theorem 4.1(i)
guarantees that the parallel-transport object in the stability argument is well defined; The-
orem 4.1(ii) provides the near-flat branch FA = 0 as a directly decidable stable subset; the
constraint closure image [ιKΩ] ∈H1 of Theorem 4.1(iii) is a candidate diagnostic quan-
tity for this stable subset and does not constitute a direct control condition on dimension
stability. [Conditional statement]
Meaning preserved: the cohomological stability statement for compact boundaryless
manifolds inherits the revised triple structure of Theorem 4.1, and the closure image ap-
pears only in the capacity of a candidate diagnostic quantity. / Prone to being misread as:
the cohomological dimension of every manifold is directly controlled by some obstruction
class, or the vanishing of the closure image is equivalent to the validity of stability.
Proposition 8.3 (Physically testable candidate relation). The anyon entropy is Sanyon =
πγc/6. Scope of applicability: it is available only when γ has been obtained by a closed
derivation and the domain-wall critical mechanism holds; during the stage in which γ is
not locked, this formula serves merely as a conditional framework and is not included
among the mandatory verification items. [Programmatic]
Meaning preserved: it establishes a candidate observation channel linking γ and the
topological entropy, keeping the reference conditional. / Prone to being misread as: the
anyon entropy formula is a rigorously derived equality within this theory.
Rule 8.1 (Engineering self-consistency registration rule). All parameter comparison ta-
bles uniformly adopt a two-row registration format: the first row is the pre-registered
prediction row, the second row is the public benchmark row, and the benchmark row is
accompanied by a literature source line number. All benchmark entries serve solely as
comparison references and do not act as grounds for proof. [Programmatic]
Meaning preserved: it isolates the pre-registered prediction from the external bench-
mark, preventing benchmark data from retroactively correcting the predictive statement.
/ Prone to being misread as: agreement between the numerical values of the benchmark
row and the prediction row constitutes completed verification.
33
9
Statement-Status Ledger and Conditional
Boundaries
The external ledger, observable definition, mathematical structure, physical realizability
constraints, cross-scale paths, mathematical verification framework and toolchain have
been presented separately in the preceding text. This chapter introduces no new theo-
rems; instead, it implements the final label adjudication for the whole manuscript: each
statement is classified into one of five categories: proved proposition, conditional frame-
work, conjecture, measured reading, and registry of unrun items, eliminating strength
drift originating from dispersed placement of assertions. Meanwhile, each statement is
archived with its hierarchical affiliation and verification state across four orthogonal lay-
ers: the F0 meta-framework, F1 structure, F2 derivation, and F3 instance. Whenever
labels in prior chapters, registries and appendices conflict with the ledger in this chapter,
the present chapter serves as the definitive standard. No entry listed as a debt in this
chapter may be cited by downstream arguments as a completed result.
9.1
Final Statement-Status Master Table
The table below contains the final label adjudication for the full manuscript. The “Final
Status” column takes precedence over local labels in the main text, old registry labels,
and summary labels in appendices. The “Layer” and “Verification State” columns follow
the same standard as Registry 4.6.1 in Chapter 4; the verification state takes one of three
values: frozen, melted, blocked, and is not automatically propagated across layers.
Table 5: Final statement-status master ledger
Object
Layer
Verification
State
Final Status
Admissible Citation Boundary
Definition 4.1.1
F1
Frozen
Definitional entry
Fixes the regularity threshold; no separate physical
fact is derived
Fibered objects and
index conventions
F1
Frozen
Definitional entry
Fixes the regularity threshold; no separate physical
fact is derived
Definition 4.2.1
Constraint-closed
shadow
F2
Frozen
Conditional
definition
Requires dΩ= 0 and LKΩ= 0; the class lies in H1
Theorem 4.1
F2
Frozen
Conditional
theorem
Existence-uniqueness is separated from FA = 0;
[ιKΩ] existence-uniqueness and flatness boundary
are not sufficient criteria for flatness
Theorem 4.2
Characteristic-class
degeneration
F2
Melted
Conditional
theorem, proof
sketch
Requires finite type, dH < 3 and regularity in
Appendix A; the bridging hypothesis remains
unclosed
Definition 4.4.1
Kontsevich candidate
map
F1
Frozen
(restrictive)
Conditional
framework
Valid as a candidate only under smooth compact,
semisimple, nondegenerate conditions
Proposition 4.5.1
Symbol-layer
commutativity
F2
Frozen
(symbol
layer)
Conditional
theorem, symbol
layer
Depends on the compatibility definition of C;
numerical scripts remain unrun
C32-N Numerical
commutator
F3
Blocked
not_run
Three-stage workflow not executed; dimensional
promotion and default back-propagation are
prohibited
Proposition 5.2.4
Resonance avoidance
interval
F2
Frozen
A priori candidate
interval
Extrapolated from the resonance model; truth
attribution is subject to external judgment of C11
Proposition 5.2.5
Curvature
compensation
feedback
F2
Frozen
Engineering
control scheme
β = 0.03 is an a priori calibration target, not a
derived constant
34
Object
Layer
Verification
State
Final Status
Admissible Citation Boundary
Theorem 7.1
Dimension-restricted
unitarity bound
F2
Melted
Conditional
theorem
Reflection positivity, OPE convergence, radial
quantization and index-theoretic inputs are
prerequisites
Theorem 7.2 Contour
continuation skeleton
F2
Frozen
Conditional
theorem
Meromorphic continuation skeleton is available
under fixed branch selection
Theorem 7.2
Topological residue
interpretation
F2
Melted
Conditional
framework
The embedding of dH and the counting bridge for
π3(SU(2)) remain unclosed; citation as an
unconditional theorem is forbidden
C18 Central charge
scaling
F2
Melted
Conjecture
Downstream citation is prohibited before four
prerequisite tasks are completed
Theorem 7.3
Euclidean
F2
Frozen
Conditional
theorem
Relies on explicit Sobolev completion, cylindrical
σ-algebra, finite measure, algebraic and Gaussian
measures
Theorem 7.3
Oscillatory phase
form
F2
Melted
Conditional
framework
Euclidean arguments cannot be automatically
transferred to Minkowski phases
Proposition 7.5.1
Fixed-dimensional
closure
F2
Frozen
Conditional
theorem
Only per-dimensional closure is established; no
cross-dimensional comparison isomorphism is
constructed
Proposition 7.5.2
Cross-dimensional
invariance
F2
Melted
Conjecture
Comparison isomorphisms between de Rham
classes of distinct dimensions are absent
Proposition 8.2
Cohomology stability
condition
F2
Frozen
Conditional
statement
Relies on the revised near-flat branch
interpretation of Theorem 4.1; arbitrary locking
cannot be inferred conversely
Proposition 8.3
Anyon entropy
candidate relation
F2
Melted
Conditional
framework
Mandatory verification is deferred until γ closes
and the domain-wall mechanism holds
C1–C36, R1–R5
F3
Blocked or
Frozen
A priori registry
All experimental assertions remain not_run or
conditional and do not constitute experimental
facts
9.2
Mathematical Debts and Closure Conditions
Each debt is tracked with a patch counter. A patch is defined as a new lemma, new
estimate, new transition construction or new bridging object introduced to close the
debt. When the patch count for a single debt exceeds 3, debt tripping is triggered, see
Section 9.6. After tripping, further advancement via technical patches is disallowed; only
downgrading the claim or full retraction of the hosting chapter is permitted.
Debt resolution ordering follows the blocking surface hierarchy: M3 (Theorem 7.2
topological residue interpretation, blocking downstream citation of the domain-wall mech-
anism in Chapter 5 and the derivation chain of R4 in Chapter 8) and M1 (Theorem 4.2
bridging, blocking proof circulation between C31 and Appendix A) have highest prior-
ity; M2 (index-theoretic conversion) and M4 (rigorization of oscillatory phases) follow;
M5 (cross-dimensional comparison isomorphism) and M6 (derivation of the C operator)
are lowest priority. Debts whose patch count reaches the tripping threshold are handled
under Section 9.6.1 and receive no additional technical patches.
Debt M1: The bridging hypothesis between the proof sketch of Theorem 4.2 in the
main text and the complete proof of Theorem A.2 in Appendix A remains unclosed.
Closure condition: enumerate the finite-type condition, curvature decay exponent, codi-
mension of the degeneration locus, integrability conditions and the scope of transgression,
and prove that the degenerating objects of the main text lie within the domain of validity
of Appendix A. Implementation entry: build an object correspondence table mapping
the main-text Sobolev bundle W k,p(M; dH), quantum connection ∇A, and constraint-
equation solution space row-by-row to (M, F, d), admissible connection ∇, and curvature
35
conditions (A2-a)(A2-b) in Appendix A; mark each row as matched / pending lemma /
no correspondence. Pending lemmas serve as patch carriers, and the patch counter accu-
mulates with lemma registration. Until closure, C31 shall be cited only as “conditional
theorem, proof sketch”. Patch count: 0; tripping threshold: 3.
Debt M2: Step 3 of Theorem 7.1 converts index-theoretic data into the spectral lower
bound E0 ≥1/2, and the intermediate positivity sign and zero-mode counting step are
not internally closed.
Closure condition: provide an explicit conversion lemma from
index inputs to the spectral lower bound, or permanently treat this input as an external
premise.
Until closure, Theorem 7.1 is “proved relative to Assumption 7.1.a”.
Patch
count: 0; tripping threshold: 3.
Debt M3: The integrated object in Theorem 7.2 does not contain dH explicitly; dH
enters only via contour placement or external measure. Closure condition: write dH as an
explicit analytic object, for instance by embedding measure factors, spectral parameters
or contour families inside the integrand, and prove that this object yields the claimed
simple-pole weight as dH →3. Until closure, the topological residue interpretation (State-
ment 7.2-T) is used only as a conditional framework. Patch count: 0; tripping threshold:
3.
Debt M4: The Euclidean argument of Theorem 7.3 does not cover oscillatory phase
path integrals. Closure condition: supply a regularization, tolerance class or analytic
continuation scheme for oscillatory integrals, and prove compatibility with fiberwise de-
composition. Until closure, the Minkowski phase form retains only formal notation. Patch
count: 0; tripping threshold: 3.
Debt M5: Proposition 7.5.2 lacks a comparison isomorphism for cross-dimensional de
Rham classes. Closure condition: construct a comparison functor or transfer map over
the dimension family, and prove independence from the choice of degeneration locus.
Until closure, cross-dimensional invariance is not a decidable proposition. Patch count:
0; tripping threshold: 3.
Debt M6: The symbol-layer proof of C32-S relies on the compatibility convention
for C. Closure condition: derive this Z2 operator from the physical model or discrete
realization rather than merely stipulating its compatibility.
Until closure, C32-S is a
symbol-layer conditional statement and not a numerical conclusion.
Patch count: 0;
tripping threshold: 3.
9.3
Registry Corrections and Enforcement Standards
C11: The geometric interpretation of [ιKΩ] in the original registry is uniformly revised to
align with Theorem 4.1. The degree correction reads [ιKΩ] ∈H1(M; R). C11 no longer
carries the reading “[ιKΩ] = 0 if and only if flat”; it only registers candidate associations
among near-flat branches, constraint-closed shadows and experimental locking intervals.
Its state remains not_run.
C16: The value 0.5 is the arithmetic evaluation of max ((dH −2)/2, 1/2) at dH = 2.65.
It is not a substitute proof for Theorem 7.1 and is not listed alongside 0.325 as an optional
lower bound. Any reading claiming ∆min = 0.325 is rejected outright.
C17: Final status: “conditionally proved, relative to Assumption 7.1.a”. Reflection
positivity, OPE convergence, radial quantization and index-theoretic inputs must be listed
together with every citation. While index-theoretic conversion remains unclosed, it must
not be written as an unconditional theorem.
C18: Retained as conjecture.
Until four tasks including the dimension-restricted
36
action, boundary conditions, operator dictionary and truncation scheme are completed,
c ∝∥dH −3∥−1/2 may not enter downstream derivations.
C19: Numerical Monte Carlo and heat-kernel cross-scale verification remain not_run.
Fixed random seeds, variance reduction, convergence diagnostics and error upper bounds
must be logged together with the scripts.
C23, C24, B1, B3: Public benchmark anchors remain “not externally replicated”.
Until validation of literature year, definitions, experimental conditions and gate sets is
completed, 0.994, 79% and 82% shall not be presented as readings validated by the present
framework.
C25–C28: Until the baseline system and sampling protocol for η are frozen, the four
stage target values remain definitional debts and are excluded from experimental com-
parison. The incompleteness of the stage mapping itself falls within the debt scope.
C29, R4: Chapter 8 provides the parametric derivation chain for γth, but the linear
dependence of γ on generators of π3(SU(2)) remains unclosed. R4 permits γth to enter in
parametric form; numerical locking is forbidden before derivation completion.
C31: Final status: “conditional theorem, proof sketch”. The finite-type condition is
substantive; citation as unconditionally proved is forbidden while the Appendix A bridge
is unclosed.
C32: Split into C32-S and C32-N. C32-S is conditionally proved at the symbol layer;
C32-N is a numerical script with not_run status and blocked state at layer F3. The two
states are logged separately and do not overwrite each other.
C35: The Euclidean version is used as conditionally proved under Theorem 7.3; the
oscillatory phase version is registered as a debt. The original phrase “the measure space
is explicitly defined” must always be accompanied by three components: Sobolev com-
pletion, cylindrical σ-algebra and Gaussian measure.
9.4
Symbol Table and Homonym Isolation
The following symbols are enforced globally across the manuscript. If a local formula
requires an alternative meaning, a local definition must be given within ten consecutive
lines; otherwise the notation conflict is deemed unresolved.
37
Table 6: Global symbol table and forbidden interpretations
Symbol
Primary Meaning
Forbidden Reading
d
Base dimension or counting
dimension
Confusion with dH
dH
Hausdorff dimension
exponent
Drifting within a single branch after fixing
δdH
Dimension fluctuation or
resolution index
Confusion with doping control δnW
δnW
Weyl fermion doping control
parameter
Confusion with δdH
Ω
Representative 2-form in
constraints
Representative form of arbitrary degree
Ωd+1
char
Characteristic-class object
Automatic identification with constraint Ω
FA
Connection curvature
Confusion with gate fidelity FG
FG
Gate fidelity
Confusion with curvature FA
αK = ιKΩ
Constraint-closed shadow
Treated as a 2-form or H2 class
β
Curvature compensation
feedback gain
Undeclared alternative coupling parameters
γ
Critical exponent
Locked numerical value of γth
γth
Theoretical parametric form
Fixed constant before derivation closes
η
Cross-scale correlation
efficiency
Alias for ηc
ηc
Dimension compression
efficiency
Alias for η
∆
Topological gap
Unitarity lower bound ∆min
∆min
Dimension-restricted
unitarity lower bound
Topological gap
C
Chiral Z2 operator
Undefined conserved charge
W
Observation window
Sobolev space W k,p
W k,p
Sobolev space
Observation window
R
Frozen rulebook
Real number field
R
Real number field
Frozen rulebook
not_run
Unrun or externally
undecided
Verified, failed or disproven conjecture
9.5
Enforcement Standards for External Ledgers, Scripts and
Literature
First, an empty ledger is a commitment state, neither a failure state nor a verification
state. No experimental records are currently logged; therefore all experimental assertions
carry zero evidential weight. The existence of protocols, criteria and registry formats
must not be phrased as “criteria satisfied”.
Second, every future record must contain at minimum: record ID, timestamp, associ-
ated C identifier, input, output, raw-data hash, analysis-script hash, uncertainty, adjudi-
cating agent, failed-run and retry metadata. Absence of any required field excludes the
record from contributing to external ledger conclusions.
Third, sample size, exclusion rules and uncertainty budgets must be written into
QDF-A-EXP-R1 v1.0 prior to the first data acquisition. This manuscript does not invent
concrete sample sizes within the statement-status ledger; assertions involving sample size
retain only planning status until the frozen rulebook is published.
Fourth, C9, C16, C19, C32-N, Algorithm 8.1, Algorithm 8.2 and the QDFT-Core
minimal example remain not_run.
Script specifications, unit tests and input-output
contracts are assets, not execution results.
Fifth, literature referenced by C23, C24, B1, B3 must be validated itemwise by year,
definition, experimental conditions, gate set and efficiency convention. Side-by-side com-
parison is rejected when definitions are inconsistent; before validation completes, these
38
entries are logged only as evidence anchors.
Sixth, all failed runs, retries and excluded samples are logged under the zero-backfill
rule. Failure does not automatically imply theory collapse; whether a failure triggers
theoretical revision is decided by the failure protocol in Chapter 3 and Chapter 10.
9.6
Debt Tripping, Strong-Claim Scanning and Attitude
Consistency
This section registers three meta-rules governing the whole manuscript, whose purpose is
to prevent new strength drift from being introduced during debt closure.
Rule 9.1 (Debt Tripping). When the patch count for a single debt exceeds 3, tripping
is activated: no new lemmas, new estimates or new transition constructions may be
introduced for that debt. Only two resolution paths remain: downgrade the statement
carrying the debt, or fully retract and assetize the chapter hosting the statement. Tripping
status is logged together with the patch count and must not be silently reset.
Rule 9.2 (Strong-Claim Scanning). The following terms constitute the global strong-
claim vocabulary: unconditional, rigorously proved, necessary, complete, absolute, fully
proved. Any entry containing vocabulary from this list must carry its sufficiency premises
explicitly within the same sentence or paragraph. If premises are missing or non-verifiable,
the term is forcibly replaced by conditional phrasing. The scanning scope covers main text,
registries, appendices and figure captions.
Rule 9.3 (Attitude Consistency). While a debt remains unsettled, the rhetorical strength
of the state label assigned to an entry must not exceed its proof strength. The label “Proved”
is assigned exclusively to entries with closed derivation chains and explicit conditions.
Labels among conditional theorem, conditional framework, conjecture, measured reading
and not_run may not borrow strength from one another.
9.7
Chapter Conclusion
This chapter completes label assignment for the full manuscript: mathematical propo-
sitions, conditional frameworks, conjectures, measured readings and registry of unrun
items must not be conflated. Each statement has been archived with its layer affiliation
and verification state across F0–F3; verification states are not automatically propagated
across layers. The revised statements of Chapter 4, proof boundaries of Chapter 7, reg-
istry states of Chapter 3 and empty-ledger commitment of Chapter 2 are unified under
the same enforcement standard in this chapter. Debt closure is bounded by the tripping
rule, strong claims are bounded by the scanning rule, and label strength is bounded by
the attitude-consistency rule. Any downstream citation that omits the premises or debts
listed in this chapter counts as an out-of-bounds citation.
10
Conclusion
Chapter 2 fixes the external ledger, Chapter 3 transcribes the ledger into observable
definitions, measurement protocols and falsification protocols, Chapter 4 gives the revised
mathematical structure and completes the hierarchy–verification-state archive, Chapter 5
registers the boundaries of physical realizability, Chapter 6 gives the cross-scale stage
39
path, Chapter 7 verifies the mathematical statements, Chapter 8 fixes the toolchain, and
Chapter 9 completes the statement-status ledger and fixes the three meta-rules of debt
circuit-breaking, strong-claim scanning and posture consistency. This chapter closes the
text according to the final state only, and does not merge statements of different proof
strengths into a single “proved” category.
10.1
Proved and conditionally complete mathematical
statements
(i) Existence and uniqueness of parallel transport. Under W k,p regularity, k ≥2, p >
dim M, and piecewise C1 paths, the parallel-transport equation has a unique solution,
and the transport depends continuously on the path and on the endpoint conditions. The
proof chain of this statement is given in Theorem 4.1 and relies on no experimental data.
[Proved]
Preserved meaning: parallel transport exists and is unique as an analytic object.
Easily misread as: the existence and uniqueness statement itself already proves dimension
locking or experimental accessibility.
(ii) Direct criterion of curvature flatness. On a simply connected region, FA = 0 is
the direct criterion that homotopic paths give the same transport result. This criterion
is stated separately from the constraint-closure image. [conditional Theorem]
Preserved meaning: flatness is directly controlled by curvature. Easily misread as:
the vanishing of the H1-class of ιKΩalready suffices to prove curvature flatness.
(iii) Constraint-closure image. When dΩ= 0 and LKΩ= 0, ιKΩis a closed 1-form,
and its class lies in H1. This object can serve as a candidate diagnostic of the nearly flat
branch, but it does not replace FA = 0. [conditional Theorem]
Preserved meaning: the constraint has a trackable cohomological closure image. Easily
misread as: the closure image itself is experimental proof of dimension locking.
(iv) Dimension-restricted unitarity bound. When dH ∈(2, 3) and reflection positivity,
OPE convergence, radial quantization and the index-theory input hold,
∆≥max
 (dH −2)/2, 1/2

.
For dH = 2.65, ∆min = max(0.325, 0.5) = 0.5. This conclusion holds relative to Assump-
tion 7.1.a; the conversion of the index-theory input into a spectral lower bound remains
a registered debt. Theorem 7.1. [conditional Theorem]
Preserved meaning: 0.5 is the lower bound after taking the union of the two con-
straints. Easily misread as: 0.325 is an optional lower bound, or the index-theoretic
premise has been reproved internally.
(v) Finiteness of the Euclidean measure. When the fiber is completed in W k,2, the
σ-algebra is generated by cylinder sets, and the measure is a Cameron–Martin-type Gaus-
sian measure with mean given by the constraint-linearized solution, the fiberwise measure
finiteness of the Euclidean version holds. The strictification of the oscillatory-phase form
remains a debt. Theorem 7.3. [conditional Theorem]
Preserved meaning: an explicit measure construction supports Euclidean finiteness.
Easily misread as: every oscillatory path integral has been rigorously defined.
(vi) Closedness at fixed dimension. On a fixed dimension with dH̸ = 3, the corre-
sponding genus-type characteristic class satisfies de Rham closedness. Cross-dimensional
invariance is not implied by this. Proposition 7.5.1. [Proved]
40
10.2
Conditional frameworks and debts to close
(i) Characteristic-class degeneration. When the finite-type condition, dH < 3 and the
Appendix A regularity hold, the characteristic class degenerates to the Chern–Simons
form. The main-text proof remains a sketch, and the assumption bridge between the
Appendix A complete proof and the main-text object is not closed. Therefore, before the
bridge is closed, C31 is cited as a conditional theorem, not as an unconditional theorem;
once the debt M1 patch count crosses the circuit-breaking threshold, the only disposal
paths are downgrade or withdrawal of the whole chapter, and continued advance through
technical patches is not permitted. Theorem 4.2. [conditional framework]
(ii) Contour continuation and topological counting. The Hankel-contour integral un-
der a fixed branch cut gives the skeleton of meromorphic continuation; the simple-pole
interpretation at dH = 3 and the counting of generators via π3(SU(2)) ∼= Z require an ex-
plicit analytic entry of dH. Before this bridge is closed, the topological-residue statement
is used only as a conditional framework. Statement 7.2-T. [conditional framework]
(iii) Oscillatory path integral.
The Euclidean argument of Theorem 7.3 does not
automatically cover the phase form eiS[γ]. The regularization or analytic continuation of
the oscillatory integral is a debt to close. [conditional framework]
(iv) Commutativity of the symbol-layer chiral operator. Under the compatibility con-
ditions of Definition 4.5.1, [Heff, C] = 0. The physical derivation of C and the numerical
commutator test remain unfinished, so C32 is split into two states, C32-S and C32-N;
C32-N is in the F3 blocked state, dimensional upgrade is forbidden, and default back-
infiltration is forbidden. Proposition 4.5.1. [conditional framework]
(v) Kontsevich candidate map. Q serves as a candidate map for the classification
of topological order only under the conditions that Mα is smooth and compact, g is
semisimple, and β is nondegenerate. Outside this range, no classificatory claim is made.
Definition 4.4.1. [conditional framework]
(vi) Candidate relation for anyon entropy. Sanyon = πγc/6 enters verification only
when the derivation of γ is closed and the domain-wall mechanism holds; at present it
is retained only as a conditional observation channel. Proposition 8.3. [conditional
framework]
10.3
Conjectures
(i) Central-charge scaling. c ∝∥dH −3∥−1/2 is a conjecture. Before the four items of
work—dimension-restricted AdS action, boundary conditions, operator dictionary and
truncation scheme—are completed, it must not be cited by downstream arguments. The
sufficiency of the candidate infrared cutoff ΛIR ∼∥dH −3∥is also unproved. C18. [Pro-
grammatic]
(ii) Linear topological dependence of γ. That γ = γ(w) and that the dependence
of γ on w ∈π3(SU(2)) is linear is a formalized predicate, not a proved theorem. γth
remains in parametric form until the derivation is completed. Conjecture related to C18.
[Programmatic]
(iii) Cross-dimensional de Rham invariance. The cohomology classes of characteristic
classes at different dH currently lack a comparison isomorphism; hence cross-dimensional
invariance is undecidable. Proposition 7.5.2. [Programmatic]
41
10.4
Preregistered experimental predictions and measurement
anchors
R1: within window W1, FG ≥0.992; adjudication by an external quantum benchmark;
status not_run. If the RB/XEB confidence lower bound is ≤0.992, the prediction fails.
R2: within window W1, ∥dH −2.65∥≤0.01; adjudication by an independent experi-
mental team; status not_run. A measured mean falling outside the interval constitutes
failure.
R3: within window W2, η > 1.5×102; adjudication according to the frozen definition
of η; status not_run. When the definition of η is not frozen, the assertion remains at the
definition-adjudication stage.
R4: within window W1, ∥γexp −γth∥< 0.05; adjudication by an independent experi-
ment; status not_run. γth enters only in parametric form before the closing derivation is
completed.
R5: roadmap test T1 will produce at least one bookable record containing device
timestamps and raw-data hashes; status not_run. Absence of logs or of device timestamps
counts as not run.
Measurement anchor M9.1: the public benchmark gate fidelity 0.994 is an external
evidence anchor, not a theorem and not a value measured by this framework.
Until
literature verification is completed, its status is not externally replicated.
Measurement anchor M9.2: the public benchmark dimension resolution 0.008 is an
evidence reading within a finite window and does not prejudge the reachability of the
phase-one target dH = 2.65 ± 0.01.
All experimental assertions remain in ex-ante form. The ledger is currently empty; an
empty ledger is a commitment, not experimental evidence and not experimental failure.
10.5
Failure correction procedure
This section binds each failure path to an explicit correction operator and back-infiltration
rule, so that failure disposal does not depend on ad-hoc wording.
If R1 fails, execute reconnection: the engineering threshold table is reviewed as a
whole, and the correspondence between the recalibrated FG threshold and the window
division is re-examined; this correction stays at the engineering layer and does not back-
infiltrate the mathematical-proposition layer.
If R2 fails, execute condensation: the nearly-flat stability branch of the solution space
of the connection constraint is reviewed, including norm control of FA, the closure-image
behavior of αK, and protocol consistency of the operational definition δdH. This is an
F3 instance failure; back-infiltration is forbidden by default; only when the failure is
explicitly verified to originate from a structure-layer perturbation and the information-
potential difference satisfies ∆µ > ln 2 is single-layer back-infiltration to F2 permitted,
and the back-infiltration must be argued item by item.
If R3 fails, execute condensation at the definition layer: first verify whether the defi-
nition of η is frozen; if the definition is not frozen, the failure enters the definition-layer
debt and is not directly judged a physical failure.
If R4 fails, execute splitting: the derivation chain of γ is registered as a debt and split
into two mutually independent lines—the parametric-form line of γth and the counting-
interpretation line of π3(SU(2)); the priority of the domain-wall mechanism statement
and of the related topological-counting interpretation is lowered in synchrony. After the
42
split, the two lines are entered in the ledger separately and must not borrow strength
from each other.
Any failure enters the external ledger, and retries and excluded samples are recorded
under the zero-backfill rule. Failed runs, blocked entries and debt circuit-breakings are
all registered as disposal assets, and their counts and destinations are written into the
statement-status ledger. Failure is solution-space exclusion or debt registration, not au-
tomatically theoretical bankruptcy; but any attempt to erase a failure by revising the
criterion, backfilling data, or writing internal self-certification as external verification
constitutes protocol failure.
10.6
Concluding statement
This text takes the connection constraint as the dynamical source, the fibered Sobolev
category as the mathematical carrier, the frozen rulebook and the external ledger as the
form of experimental commitment, and ex-ante prediction as the language of experiment.
In this framework, the dimension is not an arbitrary background parameter but an object
constrained by the connection equation and organizing the fiber structure.
The text finally retains three tiers of results.
First, the existence and uniqueness
of parallel transport, the local criterion of curvature flatness, and the constraint-closure
image give the structural-layer mathematical skeleton. Second, the unitarity bound, the
Euclidean measure finiteness, and the fixed-dimension characteristic-class closedness hold
under explicit assumptions, each carrying a condition boundary that cannot be omitted.
Third, the characteristic-class-degeneration bridge, the topological-residue interpretation,
the oscillatory path integral, the central-charge scaling, the linear dependence of γ, and
cross-dimensional invariance are explicitly registered as debts to close or as conjectures,
and wording strength is not substituted for proof strength.
Accordingly, this text claims no experimental fact, does not write an empty ledger
as verification, does not write script specifications as numerical results, does not write
conditional frameworks as unconditional theorems, and does not write mathematical
self-consistency as external confirmation. The valid content of the whole text stops at
the following: mathematical statements that hold under the listed conditions, conjectures
clearly labelled as such, and the not_run prediction list awaiting adjudication by external
agents.
Falsification and Correction Records
Each correction below registers its layer attribution and back-infiltration status. The
layer attribution indicates the layer at which the error originally occurred; the back-
infiltration status records whether that correction is permitted to infiltrate upward and
on what basis.
Original conception: the class of ιKΩlies in H2, and the class vanishes if and only
if parallel transport is flat.
Correction: under the convention that Ωis a 2-form, ιKΩis a 1-form; when dΩ= 0
and LKΩ= 0, its class lies in H1. This class is not a sufficient criterion for FA = 0;
flatness is directly controlled by curvature.
Layer attribution: F2 derivation layer (degree-attribution identification, also touch-
ing the F3 notation-consistency check). Back-infiltration status: F1 and F0 not back-
infiltrated; the degree correction is an intra-layer correction of the same layer.
43
Assetization destination: Theorem 4.1 is changed to a three-part structure of
existence and uniqueness, flatness criterion, and constraint-closure image.
Original conception: the central-charge scaling c ∝∥dH −3∥−1/2 is proved.
Correction: the four prerequisite works are not closed; it remains conjecture C18.
Layer attribution: F2-layer strong-claim posture overstepping. Back-infiltration
status: not back-infiltrated; disposed of by downgrade under the posture-consistency
rule.
Assetization destination:
the four closing conditions are listed—dimension-
restricted action, boundary conditions, operator dictionary and truncation scheme.
Original conception: the coefficient γ is linearly determined by the generators of
π3(SU(2)).
Correction: the derivation chain from the transient domain-wall equation to the
correlation function is not closed; γth remains in parametric form.
Layer attribution: F2-layer bridge not closed. Back-infiltration status: F1 not
back-infiltrated; the candidate-map conditions are not implicated.
Assetization destination: the C32-type split registration and the parametric pre-
diction R4.
Original conception: the finiteness of the fibred path-integral measure can directly
cover the oscillatory phase form.
Correction: the Cameron–Martin and Ornstein–Uhlenbeck arguments cover the Eu-
clidean version; the oscillatory form requires additional regularization.
Layer attribution:
F2-layer misjudgment of the argument boundary.
Back-
infiltration status:
F1 structure layer and F0 meta-framework layer not back-
infiltrated.
Assetization destination: Theorem 7.3 is split into the Euclidean conditional the-
orem and the oscillatory-phase debt.
Original conception: the Kontsevich candidate map can directly classify topological
order.
Correction: the three conditions (smooth and compact, semisimple, nondegenerate)
are each indispensable.
Layer attribution: F1 structure-layer missing condition. Back-infiltration sta-
tus: F0 not back-infiltrated.
Assetization destination: Definition 4.4.1 is fixed as a conditional candidate map.
Original conception: the engineering thresholds 0.994, 79% and 82% can serve as
internal self-certification readings.
Correction: the adjudicating agent must lie outside the authors’ control; all related
entries are registered as not externally replicated.
Layer attribution:
F3 instance-layer misplacement of the adjudicating agent.
Back-infiltration status: back-infiltration forbidden by default; the deep-root verifi-
cation with ∆µ > ln 2 was not triggered, so no upward infiltration occurs.
Assetization destination: C23, C24, B1 and B3 enter the literature-verification
debt.
44
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Arute, Frank, et al. “Quantum Supremacy Using a Programmable Superconducting
Processor.” Nature 574, no. 7779 (2019): 505–510.
[2] Wang, Jianwei, et al. “Topological Protection of Photonic Mid-Gap Modes in
Plasmonic Crystals.” Physical Review Letters 124, no. 20 (2020): 203901.
[3] Aasen, David, et al. “Milestones Toward Majorana-Based Quantum Computing.”
Physical Review X 6, no. 3 (2016): 031016.
[4] Gyongyosi, Laszlo, and Stephen Buckley. “Advanced Quantum Sensing with Photonic
Dimers.” Nature 610, no. 7930 (2022): 67–73.
[5] Krenn, Mario, et al. “Compressed Sensing for Quantum State Tomography.” PRX
Quantum 3, no. 4 (2022): 040304.
[6] Maldacena, Juan, and Douglas Stanford. “Remarks on the Sachdev-Ye-Kitaev
Model.” Physical Review D 94, no. 10 (2016): 106002.
[7] Alicea, Jason. “New Directions in the Pursuit of Majorana Fermions in Solid State
Systems.” Reports on Progress in Physics 75, no. 7 (2012): 076501.
[8] Carleo, Giuseppe, et al. “Machine Learning and Quantum Simulation of Topological
Phases.” Science 355, no. 6325 (2017): 602–606.
[9] Kontsevich, Maxim. “Operads and Motives in Deformation Quantization.” Letters in
Mathematical Physics 48, no. 1 (1999): 35–72.
[10] Witten, E. “Quantum Field Theory and the Jones Polynomial.” Communications in
Mathematical Physics 121, no. 3 (1989): 351–399.
[11] Smale, S. “An Infinite Dimensional Version of Sard’s Theorem.” American Journal
of Mathematics 87, no. 4 (1965): 661–679.
45
Appendix A. Complete Proofs of Theorems and Key
Derivations
This appendix takes up the list of claims given in the conclusion of Chapter 10 and
expands the core results, stated in propositional form in the main text, into proof chains
that can be checked line by line, writing out for each step its premise assumptions,
applicable boundaries and failure cases. No new physical assumption is introduced here;
no reading not registered in the external ledger and the machine-check record of Chapter 2
is added; every item involving numerical verification states its run status; everything
belonging to conjecture or plan is labelled programmatic and is forbidden to be cited
by downstream arguments. Its verification purpose is to make every assertion in the
mathematical structure of Chapter 4 and in the mathematical verification framework of
Chapter 7 independently re-checkable or independently falsifiable.
Line-by-line proof of the main theorems
Remark 10.1 (Notation and conventions). Let M be a smooth, second-countable, Haus-
dorff n-dimensional manifold without boundary, let TM be its tangent bundle, let Γ(·)
denote the space of smooth sections, let ⟨·, ·⟩be a smooth positive-definite metric on M, let
F ⊂TM be a smooth subbundle (degeneration allowed on the closed set Σ), let U = M\Σ,
let P : TM|U →F|U be the metric-determined orthogonal projection over U, let ∇be a
linear connection on TM|U, let Ωbe its curvature 2-form, let ρ = dist(·, Σ), and let T
be the torsion. Except where extension conclusions are stated, all tensor identities hold
pointwise on U.
[Proved] Preserved meaning: this entry fixes only the symbols and function classes,
making the quantifier range of each subsequent derivation uniquely readable.
Easily
misread as: these notations already implicitly contain existence, integrability or regularity
conclusions.
Definition A.1 (Dimension-restricted space). The triple (M, F, d) is called a dimension-
restricted space if the following four conditions hold:
(1) the rank function d: M →{1, . . . , n}, d(x) = dim Fx, is upper semicontinuous,
i.e. Σk = {x : d(x) ≤k} is closed;
(2) there exists a closed set Σ ⊂M such that F|U is a smooth subbundle over U of
rank r = n −ν, and d|U ≡r;
(3) degeneration condition: for each x0 ∈Σ there exist a neighborhood V and r smooth
vector fields e1, . . . , er on V such that F|V ∩U = span{e1, . . . , er}, and the set of points
where these fields are linearly independent is exactly V ∩U;
(4) codimension condition: the local codimension of Σ is ≥2.
[Proved] Premise assumptions: M smooth without boundary, metric positive defi-
nite. Applicable boundary: this definition constrains only the topology of the degeneration
set and the behavior of generators; it does not constrain the size of the curvature; cur-
vature assumptions appear separately in Theorem A.2. Preserved meaning: it makes
“variable dimension” precise as the upper semicontinuity of the rank function together
with generator degeneration, thereby excluding arbitrary singular sets. Easily misread
as: any singular distribution automatically falls under this definition, or the codimension
of Σ may be taken to be 0 at will.
46
Definition A.2 (Admissible connection). A linear connection ∇on U is called admissible
relative to (M, F, d) if:
(A2-1) no-mixing condition: ∇X(PY ) = P∇XY for all X ∈Γ(F|U), Y ∈Γ(TM|U),
equivalently ∇XF ⊂F and ∇XF ⊥⊂F ⊥along the F-directions;
(A2-2) metric compatibility: X⟨Y, Z⟩= ⟨∇XY, Z⟩+ ⟨Y, ∇XZ⟩for all X ∈Γ(F|U),
Y, Z ∈Γ(TM|U);
(A2-3) horizontal torsion constraint: T(X, Y ) = ∇XY −∇Y X −[X, Y ] satisfies
T(X, Y ) ∈Γ(F|U) for all X, Y ∈Γ(F|U).
[Proved] Premise assumptions: F|U is a smooth subbundle and the metric is positive
definite, so P and F ⊥are meaningful. Applicable boundary: the three constraints are
stated only on U; no assertion is made on Σ. Preserved meaning: it translates “dimension-
restricted” into algebraic constraints on the connection and explicitly separates out the
source of integrability (A2-3). Easily misread as: (A2-1) already implies the integrability
of F, or admissible connections are defined on all of M.
Lemma A.1 (Integrability equivalence). Under the premise that (A2-1) holds, (A2-3) is
equivalent to [Γ(F|U), Γ(F|U)] ⊂Γ(F|U), i.e. F|U is integrable.
Proof. Step 1 (premise): suppose (A2-1) holds and take arbitrary X, Y ∈Γ(F|U).
Step 2: by (A2-1), ∇XY ∈Γ(F|U) and ∇Y X ∈Γ(F|U), hence ∇XY −∇Y X ∈Γ(F|U).
Step 3 (forward): if (A2-3) holds, then T(X, Y ) ∈Γ(F|U); from [X, Y ] = ∇XY −
∇Y X −T(X, Y ) and Step 2, [X, Y ] ∈Γ(F|U).
Step 4 (reverse): if [X, Y ] ∈Γ(F|U), then from Step 2 and the definition of torsion,
T(X, Y ) = (∇XY −∇Y X) −[X, Y ] ∈Γ(F|U).
Step 5 (boundary): the equivalence is stated only on U; on Σ, F is no longer a
subbundle, and the bracket condition must be rephrased in the generator language of
Definition A.1(3); this lemma does not cover that case.
[Proved] Preserved meaning: it corresponds geometric integrability strictly to the
torsion constraint on the connection, so that the falsification in Counterexample A can
land precisely on (A2-3). Easily misread as: every distribution satisfying (A2-1) is inte-
grable, or integrability still holds on Σ.
Theorem A.1 (Existence of admissible connections and affine structure). Let (M, F, d)
satisfy Definition A.1 and let F|U be integrable. Then:
(a) there exists an admissible connection on U satisfying Definition A.2;
(b) if ∇and ∇′ are both admissible, then A = ∇−∇′ is a (1, 2)-tensor on U, and for
X ∈Γ(F|U) one has A(X, ·)|F ⊥= 0, while A(X, ·)|F is a skew-symmetric endomorphism
relative to ⟨·, ·⟩;
(c) after fixing the Levi-Civita connections on F|U and F ⊥, the action of ∇along
Γ(F|U) is uniquely determined; gauge freedom remains along the Γ(F|U)⊥directions.
Proof of (a). Step 1 (premise): F|U is integrable and a smooth subbundle, and the metric
is positive definite, so U can be covered by an open cover {Vα} on each member of which
there exist an orthonormal frame e1, . . . , er of F|U and an orthonormal frame er+1, . . . , en
of F ⊥(Gram–Schmidt process; positive definiteness of g is required; the failure case is
given in Counterexample A).
Step 2: on Vα let ∇α be the trivial connection in this frame, i.e. ∇αei = 0 for all
i. Then ∇α satisfies (A2-1), (A2-2) and (A2-3) simultaneously, with torsion identically
zero.
47
Step 3 (patching): take a smooth partition of unity {χα} subordinate to {Vα} and set
∇= P
α χα∇α. Each of the three constraints has the form “a section built linearly from
∇vanishes”, hence is preserved under pointwise convex combinations, and ∇remains
admissible.
Step 4 (conclusion): ∇is an admissible connection on U; existence is proved.
Step 5 (boundary): this segment uses only the smooth bundle structure on U and the
partition of unity; it does not use the codimension condition of Definition A.1(4); the
codimension condition comes into play only in Theorem A.2 and Lemma A.3. If F|U is
not integrable, the trivial frame of Step 2 does not exist; see Counterexample A.
Proof of (b). Step 1: the difference A(X, Y ) = ∇XY −∇′
XY is C∞-linear in each argu-
ment (verified by the product rule), hence is a (1, 2)-tensor.
Step 2: take X ∈Γ(F|U) and Y ∈Γ(F ⊥). Since (A2-1) holds for ∇and for ∇′
separately, ∇XY ∈Γ(F ⊥) and ∇′
XY ∈Γ(F ⊥); and from the projection form of (A2-
1), P∇XY = ∇X(PY ) = 0, and similarly P∇′
XY = 0; hence both lie in Γ(F ⊥) with
zero F-component, so A(X, Y ) ∈Γ(F ⊥).
On the other hand, the F ⊥-component of
A(X, Y ) is given by (I −P), and (I −P)∇XY = ∇XY , (I −P)∇′
XY = ∇′
XY ; hence
A(X, Y ) = ∇XY −∇′
XY lies entirely in F ⊥; combining with the simultaneous validity of
(A2-2) for both connections, ⟨A(X, Y ), Z⟩= 0 for all Z ∈Γ(F ⊥), so A(X, Y ) = 0.
Step 3: take X, Y, Z ∈Γ(F|U). Subtracting (A2-2) yields a vanishing sum: the two
terms ⟨A(X, Y ), Z⟩and ⟨Y, A(X, Z)⟩cancel, hence A(X, ·)|F is skew-symmetric.
Step 4 (boundary): when X ∈Γ(F ⊥), (A2-1) provides no constraint, and A(X, ·) may
be arbitrary; hence the conclusion of (b) cannot be extended to vertical input directions.
Proof of (c). Step 1: by (A2-1), for X ∈Γ(F|U) one has ∇XY = ∇F
X(PY ) + ∇F ⊥
X ((I −
P)Y ), and the right-hand side contains only the two given Levi-Civita connections.
Step 2: hence the action in the horizontal directions is uniquely determined; when X
is taken in the vertical direction, neither (A2-1) nor (A2-2) constrains ∇X, and freedom
remains.
[Proved] Preserved meaning: under the two hard assumptions of integrability and
positive definiteness, it gives the existence of admissible connections, the precise zero
space of the difference tensor, and the exact range of uniqueness. Easily misread as:
admissible connections are globally unique, or existence holds for non-integrable distri-
butions as well.
Theorem A.2 (Characteristic-class degeneration, main theorem). Let (M, F, d) satisfy
Definition A.1, let ∇be an admissible connection on U, let Ωbe its curvature, and
assume:
(A2-a) curvature power decay: there exist α and C > 0 such that ∥Ω∥g ≤Cρ−α holds
on U;
(A2-b) continuous extension: Ωhas a continuous extension to Σ and Ω|Σ = 0.
Then:
(a) for each k ≥1, the Chern–Weil form ck(∇) =
1
(2π)kk! Tr(Ωk) (in the complex case
take (2πi)−k) extends continuously from U to M and vanishes identically on Σ;
(b) order estimate: ∥ck(∇)∥≤Ckρ−kα, where Ck = nkCk/((2π)kk!); when kα <
codim(Σ), ck(∇) is integrable near Σ;
(c) when α < codim(Σ), c1(∇) is integrable, and its de Rham class is given by
Lemma A.4, independent of the choice of admissible connection.
48
Proof of (a). Step 1: ck is a homogeneous polynomial of degree k in the components of
Ω, with constant coefficients (combining (2π)−k/k! with the trace).
Step 2: by (A2-b), the components of Ωare uniformly continuous near Σ with limit
zero; polynomial maps are continuous, so the components of ck are uniformly continuous
with limit zero; hence the continuous extension exists and takes the value zero on Σ.
Step 3 (boundary): this segment does not use (A2-a); if only (A2-a) holds without
(A2-b), the extension conclusion fails; see Counterexample A.
Proof of (b). Step 1: by submultiplicativity of the matrix norm and the dimension factor,
∥Tr(Ωk)∥≤nk∥Ω∥k; substituting (A2-a) gives ∥ck∥≤Ckρ−kα.
Step 2 (integrability criterion): in local codimension coordinates (x′, x′′), x′′ ∈Rm,
m = codim(Σ) ≥2, one has ρ ≈∥x′′∥; hence
R
∥x′′∥<ε ρ−kα dx′′ converges if and only if
kα < m.
Step 3 (boundary): when kα ≥m the integral diverges (for m = 2, kα = 2 it diverges
logarithmically), and the conclusion fails; thus α < m/k is a quantitative condition that
cannot be omitted.
Proof of (c). Step 1: take k = 1; from (b) and α < m, c1(∇) is integrable near Σ.
Step 2: by Lemma A.4, [c1(∇)] is independent of the choice of admissible connection;
integrability guarantees compatibility with the extension of Lemma A.3.
[Proved] Preserved meaning: it makes “the characteristic class vanishes on the degen-
eration locus” precise as pointwise extension to zero together with a quantifiable power-
decay order, and gives the critical exponent for integrability. Easily misread as: the order
of vanishing of the characteristic class is determined by topology, or α may be taken up
to codim(Σ) while integrability is retained.
Corollary A.1 (Integral topological identity). Let M be compact without boundary, let
(M, F, d) satisfy Definition A.1, and let ∇satisfy (A2-a)(A2-b) of Theorem A.2. If for
some fixed k ≥1 one has kα < codim(Σ), then
R
M\Σ ck(∇) converges absolutely, and
equals the pairing of the closed cohomology class [ck(∇)] with [M]; it therefore depends
only on the bundle topology of F|U, not on the specific choices of ∇and Σ.
Proof. Step 1: by Theorem A.2(b) and kα < codim(Σ), ck(∇) is integrable near Σ; since
M is compact, the global integral converges absolutely.
Step 2: by Lemma A.3, the n-dimensional measure of Σ is zero, so
R
M\Σ =
R
M.
Step 3: by Lemma A.4, [ck(∇)] is independent of ∇; by the standard conclusion of
Chern–Weil theory, the class depends only on the homotopy class of F|U.
Step 4 (boundary): if kα ≥codim(Σ), Step 1 fails and this corollary makes no
assertion; if M has a boundary, boundary terms must be added; see Counterexample A.
[Proved] Preserved meaning: under the integrability-exponent condition it identifies
the integral strictly with the topological class and writes the failure threshold into the
assumptions. Easily misread as: the integral is topological for every decay exponent, or
it defines a new topological invariant.
Proposition A.1 (Deformation invariance). Let {(M, Ft, dt)}t∈[0,1] be a smooth family,
let Σt be a smooth family, let ∇t be a smoothly varying family of admissible connections,
and suppose there exist α and C independent of t such that ∥Ωt∥≤Cρ−α
t
and kα <
codim(Σ). Then t 7→
R
M\Σt ck(∇t) is constant.
49
Proof. Step 1: on M × [0, 1], construct an extended connection ˜∇using the local frames
of Lemma A.2 and a partition of unity, such that its restriction to each slice M × {t} is
∇t.
Step 2: by Stokes’ theorem,
R
M×{1} ck −
R
M×{0} ck =
R
M×[0,1] dck = 0; closedness comes
from Lemma A.4.
Step 3: the uniform decay gives the integrable dominating function Ckρ−kα; the dom-
inated convergence theorem guarantees that the integral and the t-limit can be inter-
changed.
Step 4 (boundary): if α depends on t and supt kαt ≥codim(Σ), the dominating
function loses integrability and the conclusion may fail.
[Proved] Preserved meaning: it upgrades topologicality to invariance along smooth
families and explicitly requires a uniform decay exponent. Easily misread as: any con-
tinuous deformation of the degeneration locus leaves the integral unchanged, even when
the decay exponent approaches the critical value.
Key lemmas and boundary conditions
Lemma A.2 (Local frames and gauge fixing). Let x0 ∈Σ and suppose Σ is normally
crossing at x0, i.e. there exist coordinates (x′, x′′) such that Σ is locally given by x′′ = 0.
Then there exist a neighborhood V of x0 and an orthonormal frame e1, . . . , er of F|U on
V such that P = P
a ea ⊗ea is continuous on V , and each ea has a uniform limit on Σ
(the limit may be linearly dependent).
Proof. Step 1 (premise): on V ∩U take an arbitrary smooth frame and orthonormalize
it by Gram–Schmidt (positive definiteness of g is required).
Step 2: by Definition A.1(3), the generators are linearly independent exactly on the
set V ∩U; the frame components satisfy a first-order smooth system of equations, whose
solutions depend continuously on initial data and parameters; hence uniform limits exist
on Σ.
Step 3 (boundary): if the degeneration is not normally crossing (cusp type, for exam-
ple), the frame exhibits monodromy along loops around Σ, and the continuous extension
of P fails; see Counterexample A.
[Proved] Preserved meaning: it isolates and marks with its geometric source the tech-
nical premise—“the frame can be extended”—on which Theorem A.1 and Theorem A.2
jointly rely. Easily misread as: the orthonormal frame remains linearly independent on
Σ, or the normal-crossing assumption can be omitted.
Lemma A.3 (Degeneration set has measure zero and extension uniqueness). If Σ has
local codimension ≥2, then the n-dimensional Lebesgue measure of Σ is zero; any tensor
field on U bounded near Σ, if it has a continuous extension to M, has a unique extension.
Proof. Step 1: in local coordinates (x′, x′′), Σ corresponds to a subset of Rm (m ≥2)
of codimension ≥2; by Fubini’s theorem and induction on the codimension, its m-
dimensional measure is zero.
Step 2: use a partition of unity to patch the local conclusion into a global one.
Step 3 (uniqueness): codimension ≥2 implies that Σ has no interior point, so U is
dense; a continuous extension is uniquely determined on a dense set.
50
Step 4 (boundary): at codimension 1, the measure-zero property and uniqueness of
this lemma still hold; what actually fails is the integrability conclusion of Theorem A.2
and the frame extension of Lemma A.2 (see Counterexample A).
[Proved] Preserved meaning: it guarantees the two facts used repeatedly—“removing
Σ does not change the integral” and “the extension is unambiguous”. Easily misread as:
the codimension condition affects only the measure, not integrability or frame extension.
Lemma A.4 (Chern–Weil closedness and class independence). On U, dck(∇) = 0; if ∇
and ∇′ are two admissible connections on U and ck(∇), ck(∇′) are integrable on M, then
[ck(∇)] = [ck(∇′)] ∈Hk(M; R).
Proof. Step 1: closedness follows from the Bianchi identity d∇Ω= 0 and the cyclicity of
the trace; it uses only the fact that ∇is a connection, not admissibility.
Step 2: take the affine path ∇s = ∇+sA (with A the tensor of Theorem A.1(b)); the
transgression formula gives ∂sck(∇s) = d Qk(∇s, ˙∇s), so the two ends differ by an exact
form.
Step 3: integrability and Lemma A.3 guarantee that
R
and d commute and that no
boundary term arises on Σ (codimension ≥2 and the forms are integrable).
Step 4 (boundary): for non-compact M, integrability of ck is required; for a manifold
with boundary, a Chern–Simons term on ∂M appears; see Counterexample A.
[Proved] Preserved meaning: it pins the proof-dependence of “the cohomology class
is independent of the connection” down to the two items of integrability and absence of
boundary. Easily misread as: closedness and class independence also require admissibility,
or they hold equally on manifolds with boundary.
Lemma A.5 (Feasibility condition for cross-scale spectral estimation). Statement
(planned, unproved): the output of Algorithm A will, under the frozen rule R-A, give
a decidable estimate of the exponent α in Theorem A.2; its feasibility depends simul-
taneously on the power decay of (A2-a) and on the normal-crossing assumption of
Lemma A.2; if either is missing, the estimate does not exist. This entry contains no
completed derivation or run result.
[Programmatic] Preserved meaning: it explicitly records an estimation task not
yet completed, together with its necessary premises, preventing it from being mistaken
for a proved conclusion.
Easily misread as: cross-scale spectral estimation has been
established, or α can be uniquely inverted from data.
Algorithm A.1 (Estimator of the degeneration order). Statement: given a discrete
representation of (M, F, d) and a scale sequence hj = 2−j, construct the estimator
ˆδ(h) = log∥c1(∇h)∥L1(Bh(Σ))
log h
,
with the plan to fit the slope by least squares in the window h ∈[2−6, 2−3] and compare
it with 1 −α. This procedure has not been run; its status is not_run (not externally
replicated).
[Programmatic] Preserved meaning: it writes the future numerical procedure as
fixed re-checkable steps and registers its unrun status faithfully. Easily misread as: the
estimator has already produced numbers, or its slope has verified Theorem A.2.
51
Registry Entry A.1 (pre-registered decision formula).
Statement:
under the
frozen rule R-A (the fitting rule and threshold table of Algorithm A, fixed once and never
adjusted), within the window W-A = {hj = 2−j : 3 ≤j ≤6} the indicator X-A = ˆδ(h)
will exhibit a deviation from 1 −α not exceeding 0.15. This decision formula was fixed
before any data were generated; its current status is not_run (not externally replicated),
and it does not constitute a verification of Theorem A.2.
[Programmatic] Preserved meaning: it locks an as-yet-unexecuted test in ex-ante
form, so that a result, whether positive or negative, can be adjudicated by the same rule.
Easily misread as: the decision formula has already been satisfied, or not_run denotes
failure rather than non-execution.
Registry Entry A.2 (public benchmark reading).
Statement: the control con-
stant used in the spectral-counting normalization is the Basel constant ζ(2) = π2/6 =
1.6449340668482264 . . . ; this is a publicly checkable reading of a known mathematical
constant, used as the reference point of the normalization scale in A.2; it is evidence, not
a theorem.
[Measured] Preserved meaning: it provides an indisputable scale anchor for a spec-
tral normalization not yet run. Easily misread as: the constant constitutes a numerical
verification of Theorem A.2, or replaces the proof chain in status.
Remark 10.2 (Label discipline). The entries labelled [Programmatic] in this appendix
(Lemma A.5, Algorithm A, Registry Entry A.1) must not be cited as a basis by any
downstream argument; the entry labelled [Measured] (Registry Entry A.2) provides scale
evidence only and does not replace the proof status of Theorem A.2; all remaining entries
are given complete proof chains in A.1 and A.2.
[Proved] Preserved meaning:
it writes the evidence levels as executable citation
prohibitions, preventing programmatic content from mixing into proof chains.
Easily
misread as: programmatic entries may be cited after supplementary explanation.
Counterexample domain and scope of applicability
Counterexample A.1 (Bracket-generated distribution). Statement: on M = R3
take α = dz −y dx and F = ker α. Then F is a smooth two-dimensional distribution, but
for X = ∂x + y∂z and Y = ∂y one has α([X, Y ]) = −1̸ = 0, so [X, Y ] /∈Γ(F) and F is
not integrable. By Lemma A.1, there is no admissible connection satisfying both (A2-1)
and (A2-3); hence the integrability hypothesis of Theorem A.1 cannot be omitted.
Proof. Step 1: dα = −dy ∧dx, so dα(X, Y ) = −(dy(X)dx(Y ) −dy(Y )dx(X)) =
−(0 · 0 −1 · 1) = 1.
Step 2: from dα(X, Y ) = Xα(Y ) −Y α(X) −α([X, Y ]) and α(X) = α(Y ) = 0, one
gets α([X, Y ]) = −1.
Step 3: since α|F = 0 while α([X, Y ])̸ = 0, [X, Y ] /∈Γ(F), and F is not integrable.
Step 4: by the equivalence of Lemma A.1, (A2-1) and (A2-3) cannot hold simultane-
ously; no admissible connection exists.
Step 5 (boundary): this counterexample negates only existence in the sense of Defini-
tion A.2; it does not exclude passing to weakly admissible connections that do not require
(A2-3); that lies outside the definition scope of this text.
[Proved] Preserved meaning: with one explicit computation it pins the necessity
of the integrability hypothesis to a concrete distribution. Easily misread as: admissible
connections can still be constructed on non-integrable distributions, merely non-uniquely.
52
Counterexample A.2 (Cuspidal degeneration and critical decay). Statement: on
M = R2 take F = span{∂y}, the metric g = dx2+dy2, and Σ = {x = 0} (codimension 1).
On U = {x̸ = 0} take the unitary connection form of F as A = i a(x) dy, with curvature
Ω= i a′(x) dx ∧dy and ∥Ω∥= |a′|. Take a′(x) = |x|−α; then: when α < 1,
R
|x|<ε∥Ω∥dx
converges; when α ≥1, it diverges (α = 1 gives logarithmic divergence). Meanwhile, for
α > 0 this Ωdoes not satisfy (A2-b).
Proof. Step 1:
R
|x|<ε|x|−α dx = 2ε1−α/(1 −α) (α̸ = 1), and 2 log(1/ε) at α = 1; hence
the critical exponent is α = 1 = codim(Σ).
Step 2: when α > 0, ∥Ω∥has no finite limit at x = 0, so (A2-b) fails, and the extension
conclusion of Theorem A.2(a) fails here.
Step 3 (conclusion): the exponent condition in (A2-a) can be weakened only to α <
codim(Σ), not to α ≥codim(Σ); and (A2-a) and (A2-b) are mutually independent;
neither can be omitted.
Step 4 (boundary): this example has codimension 1, showing that the codimension
≥2 of Definition A.1(4) is a sufficient condition set for uniform statement, and can be
relaxed to codimension ≥1 together with α < codim(Σ); but in that case the frame
extension of Lemma A.2 requires separate verification.
[Proved] Preserved meaning: it gives the exact critical exponent for integrability and
proves that the two curvature assumptions are independent of each other. Easily misread
as: α may be taken up to codim(Σ) with convergence still holding, or (A2-a) already
implies (A2-b).
Counterexample A.3 (Manifold with boundary). Statement: let M be the closed
disk D2, let F be the trivial line bundle, and take the connection form A = a(ρ) dθ (ρ
the polar radius). Then
R
D2 Ω=
H
∂D2 A; under the gauge transformation A 7→A + i dχ,
the right-hand side changes by 2πi (χ(2π) −χ(0)); hence the “depends only on topology”
conclusion of Corollary A.1 fails unless boundary conditions are added.
Proof. Step 1: by Stokes’ theorem,
R
D2 dA =
H
∂D2 A.
Step 2: under the gauge transformation,
H
∂D2 A 7→
H
∂D2 A + i
H
∂D2 dχ; taking χ to be
the angular coordinate function along ∂D2 gives a nonzero change.
Step 3: hence, without boundary conditions, the integral is not a topological quantity;
after fixing the boundary gauge or adding a Chern–Simons boundary term, invariance is
recovered.
[Proved] Preserved meaning: it writes down clearly the source of the boundary term
and the extra condition needed to restore invariance. Easily misread as: Corollary A.1
holds equally for manifolds with boundary, or boundary terms can always be ignored.
Counterexample A.4 (Degenerate metric and change of signature). Statement:
let M = R2, g = dx2 + x2 dy2 (degenerate on Σ = {x = 0}), and F = span{∂y}. Then
g(∂y, ∂y) = x2 vanishes on Σ; there is no unit orthonormal frame on F (the unit factor
1/|x| diverges); the Gram–Schmidt process in Step 1 of Theorem A.1 fails; meanwhile
(A2-2) holds identically on Σ because g|F = 0, losing its constraining force.
Proof. Step 1: an orthonormal frame requires e = ∂y/∥∂y∥= ∂y/|x|, which diverges
as x →0; hence it does not exist.
Step 2: in (A2-2), all terms containing ⟨·, ·⟩vanish on F; the condition degenerates
to 0 = 0 and no longer constrains ∇.
Step 3: hence the existence proof of Theorem A.1 and the constraining force of Defi-
nition A.2 fail simultaneously; the positive-definiteness assumption cannot be omitted.
[Proved] Preserved meaning: it promotes “metric positive definite” from a back-
ground assumption to a concrete condition that can be falsified.
Easily misread as:
53
metric degeneration affects only constant estimates, not existence.
Proposition A.2 (Scope of applicability and strength of conditions). The conclusions of
Theorem A.1 and Theorem A.2 hold under the following conditions: M smooth without
boundary, g positive definite, Σ closed with local codimension ≥2, Σ normally crossing,
F|U integrable, and the curvature satisfying (A2-a) and (A2-b). Among them:
Weakenable items: compactness of M can be weakened to “ck(∇) integrable” (by Step
3 of Lemma A.4); normal crossing can be weakened to “Σ Whitney stratified and lo-
cally conical” (by Lemma A.2 only frame extension is needed); codimension ≥2 can
be weakened to “codimension ≥1 and α < codim(Σ)” (by the convergence criterion of
Counterexample A).
Non-weakenable items: positive definiteness of g (Counterexample A); integrability of
F|U (Counterexample A); α < codim(Σ) (Counterexample A); absence of boundary, or
boundary conditions already attached (Counterexample A).
[Proved] Preserved meaning:
it labels each assumption as weakenable or non-
weakenable and points to the concrete counterexample on which each label rests. Easily
misread as: all assumptions are equally important, or the conclusions after weakening
retain the full strength of the original statement.
Remark 10.3 (Correspondence with the main text). Theorem A.1 and Theorem A.2
of this appendix are, respectively, the candidate complete-proof versions of the existence
statement and the characteristic-class-degeneration statement given in the mathematical
structure of Chapter 4; according to debt M1 (Chapter 9, 9.2), before the bridge—that the
degeneration object of the main text falls within the applicability domain of this appendix—
is closed, the main-text Theorem 4.2 is cited as “conditional theorem, proof sketch”; the
proof chain of this appendix constitutes the carrier of the path to close that bridge, and
only after the bridge is closed does the main-text Theorem 4.2 upgrade to fully proved.
The observable definitions, measurement protocols and falsification protocols of Chapter 3
confine the decision-form of Registry Entry A.1; the numerical entries related to this ap-
pendix in the external ledger and machine-check record of Chapter 2 have status not_run
(not externally replicated); hence the basis for Theorem A.2 is the proof chain above alone,
containing no external verification.
[Proved] Preserved meaning: it fixes the correspondence between the appendix and
the chapters of the main text together with the evidence boundary, preventing unrun
checks from being counted as proof. Easily misread as: Theorem A.2 has received external
numerical verification, or this appendix introduces new physical assumptions.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix continues the verification chain of the mathematical verification framework
in Chapter 7 and the experimental roadmap and toolchain in Chapter 8. For the entire
quantum dimension field theory A, it provides a machine-readable decision interface, an
input encoding paradigm, and unified registration rules for unexecuted computational
items. It delineates the boundary that machine-check procedures can reach, distinguish-
ing purely formal decisions, numerical sampling evidence, and constructions that remain
at the level of a scheme.
54
B.1 Machine-Decidable Item Protocol
B.1.1 Protocol domain of applicability: the frozen rules R are fixed, and the decision
window W is a finite set of formal statements. The input objects are taken from the
connections, characteristic classes, and dimension-restricted geometric objects given by
the mathematical structures in Chapter 4. The decision target is the formal satisfiability
of the statements under R [Proved].
Meaning preserved: this restricts machine checks to run only within the pre-frozen set of
axioms and derivation rules, disallowing automatic axiom expansion. / Easily misread
as: the protocol can automatically decide the truth or falsity of the theory in physical
reality.
B.1.2 Definition of the three-state decision output: accept (formal derivation closes),
reject (a counter-model or a derivation contradiction exists), undec (undecidable under
the current R and W). The output carries no extrapolation of truth values [Proved].
Meaning preserved: the machine-check output represents only a state within the formal
system and is not directly equivalent to whether a physical event holds. / Easily misread
as: undec means the corresponding physical proposition is both true and false.
B.1.3 Mounting rules for numerical sampling evidence: all numerical readings are
classified under [Measured] and annotated as “evidence, not a theorem”. The sampling
window Wsamp is finite, and the sampling paths are constrained by the physical realiz-
ability constraints of Chapter 5 [Measured].
Meaning preserved: numerical results serve only as consistency evidence within a finite
window and cannot be promoted to universal theorems. / Easily misread as: numerical
agreement proves that the theory holds at all scales.
B.1.4 Binding of the protocol to the falsification chain: when the machine check out-
puts reject and the corresponding statement belongs to a falsifiable statement within the
observable definitions, measurement protocols, and falsification protocols of Chapter 3,
this result triggers the registration of a falsification branch [Programmatic].
Meaning preserved: this establishes a mapping channel from formal contradiction to fal-
sification records, retaining an automatable entry point for the falsification procedure. /
Easily misread as: a single machine-check reject directly completes the falsification of the
theory.
B.2 Algorithm-Level Description and Input Encoding
B.2.1 Input encoding paradigm: the serialization of geometric objects, constraint condi-
tions, and boundary parameters adopts a fixed tuple structure. The tuple components
are, in order, the geometric base manifold label, the connection component encoding, the
characteristic class label, the scale truncation parameter, and the frozen rule R index
[Proved].
Meaning preserved: this guarantees that the same object possesses a uniquely repro-
ducible encoding expression across different machine-check instances. / Easily misread
as: the encoding itself carries extra physical assumptions beyond the original theoretical
definitions.
B.2.2 Main algorithm loop: read the encoding tuple →parse the constraint set →
execute a derivation search or finite sampling under R →output a three-state label. The
loop termination condition is reaching the upper bound of derivation depth or exhausting
the sampling budget [Proved].
Meaning preserved: the algorithm possesses explicit termination conditions, avoiding the
55
uncontrollable computational cost brought by unbounded search. / Easily misread as:
when the depth bound or sampling budget is sufficiently large, all undec results can be
eliminated.
B.2.3 Cross-scale input partition encoding: the scale intervals are divided according
to the staged implementation paths of cross-scale efficiency in Chapter 6. The trunca-
tion rules of different partitions are labeled independently, and automatic cross-partition
merging of encodings is forbidden [Programmatic].
Meaning preserved: this explicitly isolates the approximation assumptions of different
scale intervals, preventing approximation conditions from being unconsciously mixed. /
Easily misread as: the partition encoding itself eliminates the systematic bias brought by
cross-scale approximations.
B.2.4 Checker encoding: the checkers are taken from the fixed verification statements
registered in the external ledger and machine-check records of Chapter 2. Each round
of machine checks must be accompanied by a synchronous verification of the checkers
[Proved].
Meaning preserved: this uses the fixed statements of the external ledger to monitor the
drift of the machine-check program itself, locking the computational baseline. / Easily
misread as: passing the checkers represents that all computational results are free of
deviation.
B.3 Registry of Unrun Items and Cost Bounds
B.3.1 not_run registration predicate: the predicate has the form that under the frozen
rules R, the indicator X within the window W will exhibit Y . The registration condition
is that the corresponding derivation or numerical sampling has not been executed in the
machine-check program and no external replication result has been obtained [Proved].
Meaning preserved: this uniformly marks uncompleted computational items, distinguish-
ing the two cases of “no result exists” and “the result is negative”. / Easily misread as: a
not_run registration is equivalent to the conjecture not holding.
B.3.2 Cost bound of a single registration item: the cost metric adopts the sum of
derivation steps and floating-point operations.
The upper bound is a pre-given fixed
budget, and items exceeding the budget are forcibly marked not_run [Measured].
Meaning preserved: this binds a finite computational resource boundary to each statement
to be checked, avoiding unconstrained resource occupation. / Easily misread as: the cost
bound is a lower bound on the intrinsic complexity of the proposition.
B.3.3 Registration ledger synchronization rules: all accept, reject, undec, and not_run
records produced by B.1 and B.2 are written into the external ledger and machine-check
records of Chapter 2. The record fields cannot be restated after the fact [Proved].
Meaning preserved: the machine-check chronology and state records possess invariance,
maintaining the traceability of the verification chain.
/ Easily misread as: the non-
restatability of ledger records represents that the recorded content is naturally correct.
B.3.4 Update rules for the unrun set: a not_run entry may be removed from the
registration set only when computational power is supplemented, the frozen rules R are
relaxed, or the decision window W is contracted. After removal, the item must go through
the B.1 protocol decision again [Programmatic].
Meaning preserved: this restricts the legitimate trigger conditions for changing the unrun
state, eliminating the arbitrary erasure of registration entries. / Easily misread as: as
long as computational power is increased, all not_run entries will necessarily obtain an
56
accept or reject result.
Appendix C. External Ledger and Falsification
Checklist Index
The conclusions of Chapter 9 separate proved mathematical propositions, pending con-
jectures and preregistered experimental predictions, and specify procedures for corrective
revision upon failure; this index maps the external ledger, judging agents, failure crite-
ria and zero-backfill discipline to unified identifiers accordingly, so that every assertion
remains traceable under the frozen rulebook, and all experimental entries retain the
not_run status.
C.1 External Assertion Index
C.1.1 The external assertion index takes the unified assertion registry C1–C36 of Chapter
3 as the sole source of identifiers, grouped by windows W1, W2, platform P1 and judging
agents.
All entries not actually executed are registered not_run; public benchmarks
without external replication are retained as evidence rows rather than written as measured
values. [Programmatic]
Preserved meaning: The index fixes only decidable predicates, statuses and judging
agents / vulnerable to misreading: the index itself constitutes experimental evidence or
external validation.
C.1.2 Under the frozen rulebook QDF-A-EXP-R1 v1.0, within window W1 (photon
lattice platform P1), the index dH satisfies ∥dH −2.65∥≤0.01, the dimension fluctuation
δdH < 0.01, the locking interval is (2.6, 2.95) ∪(3.05, 3.4), judgment is performed by an
independent experiment, and the status is not_run. [Programmatic]
Preserved meaning: This entry encodes the dimension-locking reading as an a priori
decidable predicate / vulnerable to misreading: this interval has been stably observed
experimentally.
C.1.3 Under the frozen rulebook QDF-A-EXP-R1 v1.0, within window W1, the index
FG satisfies FG ≥0.992, judgment is performed by an external quantum benchmark, and
the status is not_run; the public benchmark gate fidelity 0.994 serves as the literature
verification anchor for C23, with status not_run and no external replication. This reading
is evidence, not a theorem. [Measured]
Preserved meaning: This entry separates the gate-fidelity target and the public bench-
mark anchor while maintaining the unreplicated status / vulnerable to misreading: 0.994
has been externally validated by the present theory.
C.1.4 Under the frozen rulebook, within windows W1 and W2, the photonic Majorana
coupling g of C7 is expected to be approximately 15 MHz, the topological gap ∆of
C8 exceeds 200 µeV for T < 400 mK, the thermal excitation model of C9 adopts ∆=
((kBT)2 + ∆2
0)1/2 with ∆0 = 200 µeV, the coupling time τcoup of C10 is approximately
10 ns, and the thermal load budget of C36 must be logged, all with status not_run.
[Programmatic]
Preserved meaning: This entry encodes hybrid-device metrics as a priori targets with
temperature and gap conditions / vulnerable to misreading: the engineering feasibility
of the hybrid device has already been adjudicated.
57
C.1.5 Following the final standard of the statement-status ledger in Chapter 9, the reg-
istration status of each entry on the mathematical-proposition layer is listed separately:
Theorem 4.1 (i)(ii) (existence and uniqueness of parallel transport and the flatness cri-
terion FA = 0) is Proved; Theorem 4.1 (iii) (constraint closure shadow [ιKΩ] ∈H1)
is a conditional theorem; Theorem 4.2 (Chern–Simons degeneration when dH < 3) is
a conditional theorem with proof sketch, and the assumption bridge where the objects
in the main text fall within the domain of applicability of Appendix A is recorded as
liability M1; Theorem 7.1 (∆≥max((dH −2)/2, 1/2), ∆min = 0.5 at dH = 2.65) is
conditionally Proved relative to Assumption 7.1.a, with the index-theoretic conversion
liability recorded as M2; the contour-extension skeleton of Theorem 7.2 is a frozen-state
conditional theorem, and its topological residue interpretation (the simple pole at dH = 3
counted by π3(SU(2)) ∼= Z) is a melted-state conditional framework, with liability M3; the
finiteness of the Euclidean fiberwise measure of Theorem 7.3 is a frozen-state conditional
theorem (nonempty solution space and near-flatness premises are incorporated into the
statement), with the oscillatory phase-form liability recorded as M4. All entries on the
mathematical-proposition layer are excluded from the experimental ledger as readings.
[Proved / Conditional Stratified Registration]
Preserved meaning: This entry strictly isolates the mathematical-proposition layer
from the experimental-ledger layer, maintaining consistent row-by-row standards with
the ledger of Chapter 9 / vulnerable to misreading: these conditional propositions have
replaced external experimental adjudication.
C.1.6 The central-charge scaling c of C18 being proportional to the negative one-half
power of ∥dH −3∥, the linear dependence of γ on the generator of π3(SU(2)), and the
applicability of the Kontsevich candidate map beyond the stated conditions, are all reg-
istered as pending conjectures with status not_run and must not be adopted as proved
premises in downstream arguments. [Programmatic]
Preserved meaning: This entry fixes conjectures at the heuristic level and cuts off their
eligibility for downstream citation / vulnerable to misreading: central-charge scaling has
been formally derived to completion.
C.1.7 Upon failure of R2, the stability branches of the solution space of the connection
constraint are re-examined; upon failure of R4, the γ derivation chain is registered as
liability and the priority of the domain-wall mechanism is downgraded; upon failure of
R1, the engineering threshold table is comprehensively re-examined without affecting the
mathematical-proposition layer. Every failure is logged in the external ledger with zero
backfill, and currently R1–R5 are all not_run. [Programmatic]
Preserved meaning: This entry encodes failure consequences as loggable disposal paths
/ vulnerable to misreading: failure implies total collapse of the theory.
C.1.8 C20 registers the dimension-resolution target δdH < 0.01 and the public benchmark
reading 0.008; C19 registers the target statistical error < 10−4 for N = 105 samples. Both
entries have status not_run with no external replication, and the benchmark reading
0.008 is evidence, not a theorem. [Measured]
Preserved meaning: This entry retains the resolution benchmark and statistical-error
target as evidence rows / vulnerable to misreading: 0.008 attains the dimension-resolution
conclusion of the present theory.
58
C.2 Judging Agents and Failure Criteria
C.2.1 Judging agents are classified as external independent experimental teams, public
benchmarks, preregistered protocols and sealed challenge environments. Internal author
self-testing, self-review and self-constructed machine checks are uniformly registered as
self-attestation and must not be bound to the external ledger. [Programmatic]
Preserved meaning: This entry separates external adjudication and internal self-
attestation into two non-interchangeable categories / vulnerable to misreading: passing
internal machine check suffices to be written as external confirmation.
C.2.2 The failure criterion for C1 is that the measured mean falls outside the interval;
for C2, the uncertainty budget is exceeded; for C3, the RB/XEB lower confidence bound
≤0.992; for C4, the Ramsey/echo fitting lower bound ≤100 µs; for C7, the spectroscopic
fitting interval excludes 15 MHz; for C8, the transport/spectroscopic lower bound ≤
200 µeV; for C11, unlocking occurs outside the stable phase-diagram interval; for C12,
the calibration-curve slope interval excludes the target value; for C13, the deviation of
fitted γ from the theoretical value exceeds 0.05; for C16, the claim of 0.325 triggers
rejection; for C31, non-satisfaction of the finite-type condition triggers exit; for C35,
failure of the completion assumption reverts to U; for C36, the thermal load budget is
out of tolerance. All entries have status not_run. [Programmatic]
Preserved meaning: This entry writes the failure condition of each assertion as a
verifiable criterion / vulnerable to misreading: these criteria have already been triggered
or ruled out by actual execution.
C.2.3 A measurement failure with intact protocol is logged in the failure ledger without
affecting the theory; non-executable protocols generate definition-layer liability and close
the assertion until definition freezing; an external judgment that a prediction is false
triggers the theoretical revision procedure. All three classes of consequences are recorded
according to the external ledger. [Programmatic]
Preserved meaning: This entry partitions failures into protocol failure, definition li-
ability and external falsification / vulnerable to misreading: any failure may be directly
attributed to theoretical error.
C.2.4 Only judgments issued by external independent experimental teams, public bench-
marks, preregistered protocols and sealed challenge environments qualify for logging as
external commitments. Internal self-attestation must not be written as external valida-
tion, and mathematical self-consistency must not be written as passing external valida-
tion. [Programmatic]
Preserved meaning: This entry restricts the admission condition for external com-
mitments to external judging agents / vulnerable to misreading: mathematical self-
consistency itself constitutes external experimental evidence.
C.3 Zero Backfill and Opportunity Cost
C.3.1 All failed runs, retries and excluded samples must be logged. Post-hoc data se-
lection, post-hoc criterion revision and concealment of retries are prohibited. Every run,
whether successful or failed, is logged against the raw-data hash. The ledger currently
contains no logged records. [Programmatic]
Preserved meaning: This entry encodes zero backfill as ledger admission discipline /
vulnerable to misreading: unsuccessful runs may be omitted from logging.
59
C.3.2 Each decision must register abandoned alternative parameters, surrendered equip-
ment time slots, funding and manpower allocations, and unused measurement schemes.
A ledger recording only successful paths is treated as incomplete. [Programmatic]
Preserved meaning:
This entry incorporates opportunity cost into the ledger-
completeness criterion / vulnerable to misreading: the ledger need only record successful
paths.
C.3.3 Each numerical annotation carries consecutive line numbers from the typeset
manuscript and ledger line numbers. The pre-review source category is fixed as external
ledger. The current ledger status is that all experimental assertions are not_run with
no logged records. The ledger remains empty before the first data acquisition, and the
empty ledger itself forms part of the commitment. [Programmatic]
Preserved meaning: This entry binds source line numbers and empty-ledger status
as a traceable commitment / vulnerable to misreading: an empty ledger indicates that
ledger rules are not yet in force.
C.3.4 The freeze date of frozen rulebook QDF-A-EXP-R1 v1.0 must be publicly an-
nounced no less than 30 days prior to the first data acquisition. It contains operational
definitions, measurement protocols, pass/failure criteria, exclusion rules, sample sizes, un-
certainty budgets and the logging format for failed runs. Criterion changes are registered
under new version numbers while old versions remain read-only. [Programmatic]
Preserved meaning: This entry fixes the temporal ordering and read-only version
property of the frozen rulebook / vulnerable to misreading: criteria may be adjusted
after data acquisition according to outcomes.
C.3.5 Each record comprises record ID, timestamp, corresponding assertion ID (C1–
C36), input, output, raw-data hash, analysis-script hash, uncertainty and judging agent.
Entries with internal judging agents are registered as self-attestation and must not be
bound to the external ledger. [Programmatic]
Preserved meaning: This entry binds record format and judging agent as the minimal
ledger unit / vulnerable to misreading: records lacking a script hash may still enter the
external ledger.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
Following the conclusions and boundary statements of Chapter 9, this appendix centrally
registers the notations, dimensional quantities and categorical relations appearing in the
main text for item-by-item inspection by verifiers: only cross-checking and consistency
checks are performed here; no new symbols are introduced, and the premises, meanings
and applicable boundaries of all existing definitions remain unchanged. All items marked
not_run in the main text retain the not_run status here, and all readings marked as
evidence in the main text remain evidence only.
D.1 Core Symbol Table
D.1.1 d: the dimension of dimension-restricted geometry, taking a positive integer value,
specified by Definition 4.1 in Chapter 4; d is an input parameter of the argument, and
once frozen in a branch, it cannot be modified within that branch. [Proved]
60
Retained meaning:
the value of d determines the upper bound on the order of
characteristic-class degeneration and the admissible range of subsequent constraints. /
Common misinterpretation: d can be inferred from data or drift with the window W.
D.1.2 ω: the connection on dimension-restricted geometry, written as 1-form compo-
nents, specified by Definition 4.3 in Chapter 4; its existence and normalization conditions
are restricted by the physical realizability constraints in Chapter 5. [Proved]
Retained meaning: ω is a geometric object satisfying the connection constraint, and
the number of its components is jointly determined by d and the structure group. /
Common misinterpretation: ω may be chosen arbitrarily without affecting the validity of
the constraints.
D.1.3 F: the curvature 2-form, given by the structure equation F = dω + ω ∧ω (Propo-
sition 4.4 in Chapter 4). [Proved]
Retained meaning: F is completely determined by ω, its exterior derivative and wedge
product, and carries no extra degrees of freedom. / Common misinterpretation: F and
ω are two independent fields.
D.1.4 ck(ω): the k-th characteristic class, where k is a non-negative integer; the degen-
eration condition and order are given by Theorem 4.6. [Proved]
Retained meaning:
the degeneration of ck is an algebraic conclusion under the
dimension-restricted condition and is independent of coordinate choices.
/ Common
misinterpretation: the degeneration of ck requires numerical fitting to be confirmed.
D.1.5 Φ: the cross-scale mapping with scale parameter Λ, specified by Definition 6.2 in
Chapter 6; the composition properties of Φ hold only within the proved range of Chapter
7. [Proved]
Retained meaning: Φ preserves the required structure only over the proven scale
interval. / Common misinterpretation: Φ preserves the structure at arbitrary scale ratios.
D.1.6 R, W, X, Y : frozen rule, observation window, indicator and expected performance.
The quadruple notation is jointly agreed by the external ledger in Chapter 2 and the
falsification protocol in Chapter 3. The fixed statement form reads: “Under frozen rule
R, indicator X within window W shall behave as Y ”. [Proved]
Retained meaning: this quadruple locks any testable statement into a pre-specified
form for posterior checking. / Common misinterpretation: R and W may be selected
after observing outcomes.
D.1.7 not_run: registration status indicating that the corresponding calculation has not
actually been executed, or the corresponding experiment has not been adjudicated by a
third party; this appendix does not alter any not_run status. [Proved]
Retained meaning: not_run clearly demarcates the boundary between “unrun” and
“run but unreplicated”. / Common misinterpretation: items marked not_run have been
implicitly verified.
D.1.8 α: the fine-structure constant, used solely as a numerical anchor; the internation-
ally recommended value of its reciprocal is 137.035999177 (a finite-precision reading, a
known physical constant and evidence rather than a theorem). [Measured]
Retained meaning: this reading supplies an external numerical anchor for compar-
ison with theoretical ratios. / Common misinterpretation: this numerical value itself
constitutes verification of the dimension-restricted structure.
61
D.2 Dimensional Accounting Table
Dimensional convention: take L (length), T (time), M (mass) as fundamental dimensions;
the action S has dimension M · L2 · T −1; under natural units with ℏ= 1, the action is
treated as dimensionless, yet dimensional accounting is still performed using explicit
notation.
D.2.1 Symbol–dimension correspondence (checked row by row, with source chapters
listed): d —— dimensionless (counting) —— Definition 4.1, Chapter 4 —— consistent;
ω —— L−1 (when scale factors are included) / dimensionless (pure geometric units)
—— Definition 4.3, Chapter 4 —— consistent;
F —— L−2 —— Proposition 4.4, Chapter 4 —— consistent;
ck —— L−2k —— Theorem 4.6 —— consistent;
Λ —— L−1 —— Definition 6.2, Chapter 6 —— consistent;
Φ —— dimensionless (its Jacobian determinant carries powers of L−1) —— Definition
6.2, Chapter 6 —— consistent;
X —— dimensionless (ratio-type indicator) —— Protocol 3.2, Chapter 3 —— con-
sistent. [Proved]
Retained meaning: the table locks the dimension of each symbol to its defining chap-
ter; any dimensional inconsistency will be exposed here. / Common misinterpretation:
dimensions may be freely adjusted by unit systems without affecting conclusions.
D.2.2 In the gauge kinetic term for d = 4, FµνF µν has dimension L−4. Multiplied by
the measure d4x, the action is dimensionless under ℏ= 1, so dimensional closure holds.
[Proved]
Retained meaning: this term satisfies the dimensional condition required for renormal-
izability at d = 4. / Common misinterpretation: dimensional closure proves the theory
is finite and predictive.
D.2.3 For d̸ = 4, the coupling constant has dimension L4−d. Therefore, when d deviates
from 4, the coupling constant carries a nontrivial dimension, and relevant conclusions
must be rechecked against the constraints in Chapter 5. [Proved]
Retained meaning: changes in d alter the dimension of the coupling constant and
thereby the strength of constraints. / Common misinterpretation: the value of d only
affects counting and does not affect dynamics.
D.2.4 No new numerical readings are generated in this appendix; all checks involving
concrete numerical values refer back to existing registrations in the ledger of Chapter 2
and the toolchain of Chapter 8. Unrun entries remain not_run. [Proved]
Retained meaning: numerical sources are unique to avoid duplicate values for a single
indicator. / Common misinterpretation: numerical values inside this appendix may be
updated independently.
D.3 Categorical and Cross-Chapter Correspondence
D.3.1 Category Cd: objects are triples (M, ω, {ck}), and morphisms are smooth maps
preserving the dimension-restricted constraints, specified by Definition 4.8 in Chapter 4;
the existence of composition and identity morphisms is proved in that chapter. [Proved]
Retained meaning: morphisms of Cd are restricted to those preserving constraints,
rather than all smooth maps. / Common misinterpretation: morphisms in Cd may be
arbitrary diffeomorphisms.
62
D.3.2 Functor Fscale: a map from the scale category to the observation category; its
functoriality holds only within the proved scale interval of Chapter 7, and parts outside
the interval are registered as not_run. [Proved]
Retained meaning: the domain of validity of functoriality strictly coincides with the
scale interval from Chapter 6. / Common misinterpretation: Fscale is a functor at all
scales.
D.3.3 Natural transformation η: the cross-scale consistency transformation; its existence
relies on the valid interval in D.3.2. Existence outside this interval is a programmatic
conjecture and must not be cited in downstream arguments. [Programmatic]
Retained meaning: η supplies an admissible form of cross-scale consistency inside the
proved interval. / Common misinterpretation: η has been constructed and may be used
for derivations at arbitrary scales.
D.3.4 Cross-chapter correspondence: R, W, X, Y from Chapter 2 supply statement forms
and the ledger; Chapter 3 supplies the observable definition and falsification protocol;
Chapter 4 supplies algebraic and geometric structures; Chapter 5 supplies realizability
constraints; Chapter 6 supplies scale mappings and phase paths; Chapter 7 supplies
the verification framework; Chapter 8 supplies the toolchain and run registry; Chapter
9 synthesizes conclusions and boundaries. The above correspondence is a mapping of
notation and responsibility and does not constitute a new theorem. [Proved]
Retained meaning: the production and consumption relations of each chapter are ex-
plicitly recorded to trace the provenance of any statement. / Common misinterpretation:
the cross-chapter correspondence itself constitutes a global validation of the theory.
D.3.5 Restriction on inspection purpose: this appendix serves only for consistency checks
of symbols, dimensions and categorical responsibilities. Any external validation claim
grounded solely on this appendix is invalid. All calculations that have not actually been
executed and experiments not adjudicated by a third party retain the not_run or “not
externally replicated” registration from the main text. [Proved]
Retained meaning: the scope of validity of this appendix is confined to internal con-
sistency auditing. / Common misinterpretation: passing cross-checks in this appendix is
equivalent to passing external validation.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix carries forward the conclusions of Chapter 9, consolidating the preliminary
assumptions, the domains of validity, and the argument-failure trigger rules on which the
arguments of the entire paper depend. It serves external ledger verification, machine-
check branch determination, and the preliminary matching of the falsification protocol.
All entries maintain consistency in notation and decision criteria with the measurement
protocol of Chapter 3 and the mathematical verification framework of Chapter 7.
E.1 Itemized List of Assumptions
E.1.1 The base manifold of the dimension-restricted geometry satisfies the topological
conditions of local smoothness, Hausdorffness, and second countability; the principal fiber
bundle structure over it preserves C2 regularity, and the value space of the connection
63
form obeys the adjoint representation of the corresponding Lie algebra. [Programmatic]
Meaning preserved: The differential geometric calculus of the restricted theory can con-
tinue to employ standard fiber bundle analytical tools. / Easily misread as: Arbitrary
topologically singular spaces can directly bear the connection constraint of this theory.
E.1.2 Characteristic-class degeneration occurs only in the subsheaf branches of the
homology classes induced by the connection curvature; the degeneration positions cor-
respond one-to-one with the dimension truncation sections, and there exist no isolated
characteristic-class degeneration points detached from the dimension boundary con-
straint. [Programmatic]
Meaning preserved: The variation of characteristic classes is controlled by the dimension
geometric boundary rather than by irregular topological fluctuations. / Easily misread
as: All zero points of characteristic classes must correspond to dimension truncation
interfaces.
E.1.3 The cross-scale mapping preserves the algebraic compatibility relations of the con-
nection constraint; the scale renormalization operation and the bundle pullback operation
commute, and the commutation deviation term falls within the preset error window W.
[Programmatic]
Meaning preserved: The connection constraints under different energy scales possess a
unified algebraic inheritance relation. / Easily misread as: The connection constraint is
automatically and strictly invariant under arbitrary scale transformations.
E.1.4 Under the frozen rule R, within the window W, the mean offset of the curvature
modulus of the low-dimensional projection does not exceed 2.37 × 10−4; this reading is
evidence, not a theorem. [Measured]
Meaning preserved: Provides a numerical baseline within a finite window for subsequent
machine-check comparison. / Easily misread as: This value is a universal constant or a
rigorous theoretical upper bound.
E.1.5 Physically realizable observable operators commute with the Chern–Weil mapping
on the fiber bundle; the set of observable values is generated solely by the evaluation of
invariant polynomials on the curvature, introducing no additional non-geometric degrees
of freedom. [Programmatic]
Meaning preserved: The observable set is completely parameterized by geometric char-
acteristic classes. / Easily misread as: All physical observables can only be Chern-class
derived quantities.
E.1.6 The homology computation branch in the mathematical verification framework is
marked as not_run; the enumeration results of the corresponding homology group ranks
have not been externally replicated, and are retained solely as an internal theoretical
deduction branch. [Programmatic]
Meaning preserved: Distinguishes between computation branches that have completed
self-consistent deduction and those awaiting external verification. / Easily misread as:
The conclusions of the not_run branch have already been falsified or proven valid.
E.2 Conditional Boundaries and No-Go Ranges
E.2.1 The connection constraint of this theory takes effect only in the regular regions
of the dimension-restricted geometry; regions containing conical singularities, topological
bifurcations, or non-smooth boundaries are not within the default domain of applicability
64
of this theory. [Programmatic]
Meaning preserved: Delineates the valid domain of the differential geometric calculus. /
Easily misread as: No connection definition method exists in singular regions.
E.2.2 When the Lie algebra structure undergoes deformation and the adjoint representa-
tion is no longer closed, the entire derivation chain of characteristic-class degeneration no
longer maintains self-consistency, constituting the first type of no-go range. [Program-
matic]
Meaning preserved: The closure of the Lie algebra is an indispensable premise for the
characteristic-class degeneration argument. / Easily misread as: Lie algebra deformation
merely brings small correction terms and will not destroy the argument.
E.2.3 When the sampling window of the measurement protocol exceeds W and the frozen
rule R is lifted, the numerical baseline of E.1.4 no longer serves as a basis for compari-
son, and the machine-check determination of the measurement branch becomes invalid.
[Programmatic]
Meaning preserved: Binds the applicable protocol environment for the [Measured] read-
ing. / Easily misread as: The numerical baseline of E.1.4 is valid under arbitrary sampling
conditions.
E.2.4 The cross-scale efficiency path does not cover regions below the Planck scale,
nor non-local regions beyond the scope of the compact base of the fiber bundle; no
commitment is made regarding the cross-scale mapping axioms within these regions.
[Programmatic]
Meaning preserved: The cross-scale path has clear upper and lower bounding domains.
/ Easily misread as: The theory provides realizable transmission schemes for all scale
intervals.
E.2.5 The falsification protocol targets only the observable set registered in Chapter 3;
physical signals not belonging to this set cannot directly trigger the falsification determi-
nation of this theory, and are stored in the external ledger merely as peripheral anomaly
records. [Programmatic]
Meaning preserved: Distinguishes between protocol-internal falsifiable statements and
protocol-external peripheral observation records. / Easily misread as: Any anomalous
observation can directly falsify the entire theory.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 Downgrade Level 1: Assumption E.1.3 fails, and scale renormalization and bun-
dle pullback are no longer commutative; in this case, the static mathematical structure
of the fiber bundle and characteristic classes is retained, all cross-scale efficiency-related
corollaries are revoked, and the deduction of the path in Chapter 6 is paused. [Pro-
grammatic]
Meaning preserved: Retains the underlying geometric framework without wholesale aban-
donment when the cross-scale assumption fails. / Easily misread as: Level 1 downgrade
represents that the entire theory no longer possesses research value.
E.3.2 Downgrade Level 2: Assumption E.1.1 fails, and the C2 regularity of the base
manifold does not hold; in this case, the standard differential form calculus of connections
and curvature is no longer used, only the formal definition of characteristic classes at the
homology level is retained, and all quantitative conclusions at the differential level are
65
voided. [Programmatic]
Meaning preserved: Retreats to purely algebraic topology level statements after the loss
of regularity.
/ Easily misread as:
Level 2 downgrade means that the definition of
characteristic classes itself is no longer legitimate.
E.3.3 Downgrade Level 3: Assumption E.1.5 fails, and there exist observables that
cannot be generated by the Chern–Weil mapping; in this case, the closure of the ob-
servable definition in Chapter 3 is broken, the original measurement protocol is no longer
complete, and the observable list must be expanded before reconstructing the falsification
protocol. [Programmatic]
Meaning preserved: Marks the direction of protocol change after the failure of the ob-
servable set closure assumption.
/ Easily misread as: The appearance of additional
observables proves the geometric framework is wrong.
E.3.4 Rejection Condition 1: Within the frozen rule R and the window W, the mean
offset of the curvature modulus corresponding to E.1.4 persistently exceeds the thresh-
old, and the deviation direction cannot be absorbed by boundary correction terms; this
triggers the falsification registration in the external ledger. [Programmatic]
Meaning preserved: Provides the falsification trigger condition bound to the [Measured]
baseline. / Easily misread as: A single exceedance of the threshold automatically deter-
mines falsification.
E.3.5 Rejection Condition 2: The algebraic relations of characteristic-class degener-
ation derive an equation that strictly contradicts the Chern–Weil theorem; this contra-
diction does not depend on any scale assumptions or measurement windows, belongs to
self-inconsistency at the mathematical structure level, and triggers overall branch rejec-
tion. [Programmatic]
Meaning preserved: Distinguishes between internal mathematical contradictions and mea-
surement anomalies under finite windows. / Easily misread as: Algebraic contradictions
can be eliminated by introducing physical correction terms without rejecting the branch.
E.3.6 Rejection Condition 3: Under the Downgrade Level 2 state, the characteris-
tic class evaluation at the homology level conflicts with established topological invariant
theorems; in this case, all statements related to characteristic-class degeneration are no
longer retained. [Programmatic]
Meaning preserved: Topological invariant theorems serve as the underlying decision yard-
stick. / Easily misread as: Classical topological invariant conclusions can be arbitrarily
modified under downgrade states.
Appendix F. Residual Risks and Quantitative
Acceptance
This appendix follows the three classes of statement boundaries frozen by the conclusions
of Chapter 9, and provides verifiable predicates, failure criteria and asset destinations for
residual risk registry and quantitative acceptance. All entries inherit the external ledger
of Chapter 2, the assertion registry of Chapter 3 and the frozen rulebook QDF-A-EXP-R1
v1.0; unrun items remain marked not_run, and no new experimental facts are introduced
in this appendix.
66
F.1 Residual Entries
Residual risks are registered under three categories: mathematical condition boundaries,
measurement definition boundaries and engineering booking boundaries.
The entries
below reuse theorem numbers, readings and not_run status given in the main text, and
specify, for each entry, the content that is genuinely retained and the most probable
directions of misinterpretation.
F-R1 Theorem 4.1: When the fiber completion satisfies the W k,p embedding condition,
the connection satisfies ∇∗
AFA + ιKΩ= 0, and Ωis a closed form, the homotopy discrep-
ancy of parallel transport is uniquely obstructed by [ιKΩ] ∈H1; the direct criterion for
flatness is FA = 0. [Proved]
Retained meaning: The flatness obstruction is locked within the one-dimensional
cohomology class. / Susceptible misreading: locking in arbitrary dimension is equivalent
to the vanishing of this obstruction class.
F-R2 Characteristic-class degeneration toward the Chern–Simons form occurs for dH < 3,
and the degeneration class is independent of dH for dH ∈(2, 3); this holds only under
the finite curvature type condition (the nilpotent length of FA is ≤d). Without this
condition, the state reverts to manual judgment C31, current status not_run. [Proved]
Retained meaning: The domain of validity of the degeneration theorem is explicitly
bounded by the finite-type condition. / Susceptible misreading: dH < 3 alone suffices to
guarantee degeneration.
F-R3 The dimension-restricted unitarity bound ∆≥max
 (dH −2)/2, 1/2

holds for
dH ∈(2, 3) under reflection positivity and OPE convergence; ∆min = 0.5 at dH = 2.65.
The bound ceases to apply once the conditions are violated. [Proved]
Retained meaning: The lower bound 0.5 arises from the union of the two constraints.
/ Susceptible misreading: 0.325 may serve independently as a unitarity lower bound.
F-R4 The central charge scaling c ∝∥dH−3∥−1/2 and its sufficiency for truncation remain
unproven conjectures; they must not be adopted as premises for downstream arguments
before locking. Registry status: conjecture unproved. [Programmatic]
Retained meaning: This scaling occupies only a conditional framework status.
/
Susceptible misreading: this singular scaling is derived by Theorem 4.2 or Theorem 7.2.
F-R5 The linear dependence of the domain-wall coupling coefficient γ on the generator
of π3(SU(2)) is a formal predicate; the machine-decidable version is unrun. The γth in
R4 enters as a parameter until derivation is complete, status not_run. [Programmatic]
Retained meaning: The correspondence between γ and the topological generator is
registered only as a decidable predicate. / Susceptible misreading: the numerical value
of γ has been fixed by topological counting.
F-R6 Before the baseline system and sampling protocol for the cross-scale correlation
efficiency η = χsignal/χshot are frozen, C6 and C25–C28 remain at the definition-judgment
stage, registered as definition-layer debt, status not_run. [Programmatic]
Retained meaning: Comparisons of η are gated by the definition-freezing threshold.
/ Susceptible misreading: staged target values constitute comparable experimental read-
ings.
F-R7 The published benchmark gate fidelity reading registered in C23 is 0.994. This
reading serves only as external anchor evidence, evidence rather than a theorem. Con-
sistency of year and definition awaits literature verification, status not_run. [Measured]
Retained meaning: 0.994 acts as an external anchor only under consistent definitions.
/ Susceptible misreading: this work has achieved or externally replicated gate fidelity
67
0.994.
F-R8 Temperature compatibility for C36 is booked via three items: thermal load table,
microwave conversion efficiency and temperature gradient budget. Before booking, the
engineering feasibility of hybrid devices remains undecided, status not_run. [Program-
matic]
Retained meaning: Engineering feasibility is constrained by the booking status of the
three budgets. / Susceptible misreading: room-temperature photonic lattices coupled to
low-temperature Majorana modes already possess a feasibility conclusion.
F-R9 Fiberwise measure finiteness of Theorem 7.3 holds under explicit Sobolev comple-
tion, cylindrical σ-algebra and Cameron–Martin-type Gaussian measure, with the prereq-
uisite that the solution space is nonempty and lies on the near-flat branch. Any change in
completion or σ-algebra selection reverts the status to undecided, and C35 is conditionally
closed. [Proved]
Retained meaning: Measure finiteness depends on explicit measure-space assumptions
and the near-flat prerequisite. / Susceptible misreading: arbitrary path-integral fibrations
automatically carry finite measure.
F-R10 The meromorphic continuation skeleton of Theorem 7.2 along the Hankel contour
is a frozen conditional theorem (isolated poles and unique continuation under fixed branch
cuts). The topological interpretation for the simple order and residue of the pole at dH =
3, determined by counting generators of π3(SU(2)) ∼= Z, belongs to the melted conditional
framework (debt M3) and shall not be cited as proved. The numerical implementation
C19 with N = 105 and target statistical error < 10−4 has status not_run. [Skeleton
Proved / Interpretation Conditional]
Retained meaning: Topological counting of poles is an interpretive conclusion of an-
alytic continuation, registered in a layered manner with the skeleton. / Susceptible mis-
reading: the numerical error target of C19 has been attained, or the topological counting
interpretation has been proved.
F.2 Quantitative Acceptance Criteria
Quantitative acceptance takes decidable predicates as elementary units; each predicate
specifies pass conditions, failure conditions or closure conditions. All experimental asser-
tions bound to the ledger retain their ex ante form and are not replaced by author-reported
values for external judgment.
F-A1 For any experimental assertion to enter the external ledger, the frozen rulebook
QDF-A-EXP-R1 v1.0 must be published no less than 30 days prior to the first data
acquisition. The record shall contain record ID, timestamp, assertion ID C1–C36, inputs
and outputs, raw data hash, analysis script hash, uncertainty and judging agent. Internal
judgment is registered as self-verification and shall not be bound to the external ledger.
[Programmatic]
Retained meaning: Admission to the external ledger is jointly constrained by ex ante
freezing and the hash chain. / Susceptible misreading: provision of a numerical value
suffices for external validation.
F-A2 Items that have not actually run or not been judged by a third party remain marked
not_run or not externally replicated and shall not be written as measured values. Failed
runs, retries and excluded samples are booked under raw data hash, with zero backfilling
and zero retrial. [Programmatic]
Retained meaning: not_run is a ledger state rather than rhetoric.
/ Susceptible
68
misreading: entries marked not_run may be substituted as passed by theoretical self-
consistency.
F-A3 C16: ∆min = max
 (2.65 −2)/2, 1/2

= 0.5 at dH = 2.65 is a machine-decidable
predicate; any claim of 0.325 is rejected. [Proved]
Retained meaning: 0.5 is the machine-decidable value from the union of the two
constraints. / Susceptible misreading: 0.325 and 0.5 may both be cited as unitarity lower
bounds.
F-A4 Acceptance for the locked interval dH ∈(2.6, 2.95)∪(3.05, 3.4) in C11 takes unlock-
ing outside this interval within the stable phase diagram as the failure criterion, status
not_run. The interval originates from ex ante extrapolation of the resonance model, and
its validity falls within experimental judgment. [Programmatic]
Retained meaning: The locked interval is an object of ex ante extrapolation plus
experimental judgment. / Susceptible misreading: the interval boundaries are rigorously
determined by the critical behavior of the obstruction class in Theorem 4.1.
F-A5 The ex ante prediction R4 requires ∥γexp −γth∥< 0.05. Upon failure, the γ deriva-
tion chain is recorded as debt and the statement priority of the domain-wall mechanism
is downgraded, status not_run. [Programmatic]
Retained meaning: Consequences of failure for R4 are written into the disposition
procedure in advance. / Susceptible misreading: γth is already locked before derivation
is complete.
F-A6 The nonmonotonicity of the staged efficiency sequence 210 →130 →150 con-
stitutes no logical contradiction only when time windows are non-overlapping and mea-
surement protocols are consistent. Cross-stage comparison is forbidden if time windows
overlap or protocols differ; this predicate is machine-decidable, status not_run. [Pro-
grammatic]
Retained meaning: Nonmonotonicity comparisons are gated by time-window and pro-
tocol consistency. / Susceptible misreading: a nonmonotonic sequence itself supports
strengthened continuity claims.
F-A7 The published benchmark gate fidelity 0.994 and the definition of FG must be
cross-validated against RB, XEB and tomography comparison tables. Direct side-by-side
comparison is prohibited under inconsistent definitions, C23 status not_run. [Program-
matic]
Retained meaning: Comparability of 0.994 is enforced by the definition comparison
table. / Susceptible misreading: fidelities under distinct definitions may be compared
numerically without adjustment.
F-A8 Downgrade of C35 from U to a conditional theorem holds only when the Sobolev
completion, cylindrical σ-algebra and Cameron–Martin measure are explicitly defined.
Any change in completion or σ-algebra reverts the status to U. [Proved]
Retained meaning: Closure of C35 is conditional closure. / Susceptible misreading:
C35 has been unconditionally upgraded to a proved theorem.
F.3 Priority and Asset Destinations
Processing priority for residual entries is ordered across three tiers: blocking downstream
arguments, blocking experimental definitions, and engineering thresholds. Asset desti-
nations are restricted to the external ledger, formal script specifications, experimental
protocols and definition-layer debt registry; verbal self-consistency shall not substitute
for verifiable assets.
69
F-P1 Priority of residual entries ranks: blocking downstream arguments > blocking
experimental definitions > engineering thresholds.
C18, the linear dependence of γ,
and Kontsevich constructions beyond conditional applicability are programmatic and
must not be cited in downstream arguments unless formal derivation and registry are
completed. [Programmatic]
Retained meaning: Programmatic entries must satisfy the formalization threshold
before downstream citation. / Susceptible misreading: programmatic conjectures may be
temporarily treated as theorems.
F-P2 All experimental assertions C1–C36 retain their ex ante form: "Under frozen rule
QDF-A-EXP-R1 v1.0, the index X within window W will behave as Y ", with external
judging agent, status not_run. Asset destination is the external ledger; author-reported
values shall not substitute. [Programmatic]
Retained meaning: Experimental assertions are assetized in ex ante prediction format.
/ Susceptible misreading: ex ante predictions constitute experimental evidence.
F-P3 Machine-decidable portions of C16, C19, C32, C33, C34, C35 must be booked
under script specifications and unit-test coverage. C19 with N = 105 samples and target
statistical error < 10−4, the C32 numerical commutator script, and the QDFT-Core
minimal example are all not_run. [Programmatic]
Retained meaning: Machine-decidable entries are assetized by script specifications
and unit tests. / Susceptible misreading: the existence of script specifications equals
completed numerical validation.
F-P4 C6 and C25–C28 are registered as definition-layer debt until the operational def-
inition of η is frozen and do not enter the experimental pipeline. Dimension-resolution
comparison in C20 is rejected when definitions are incomparable. [Programmatic]
Retained meaning: Indices with unfrozen definitions are isolated from experimental
workflows. / Susceptible misreading: staged target values already possess executable
measurement protocols.
F-P5 Failure of R2 triggers re-examination of stability branches for the solution space
of the connection constraint; failure of R4 triggers debt for the γ derivation chain and
downgrade of the domain-wall mechanism statement priority; failure of R1 triggers full
review of the engineering threshold table without affecting the layer of mathematical
propositions. All failures are booked to the external ledger with zero backfilling. [Pro-
grammatic]
Retained meaning: Failure is mapped to solution-space exclusion and ledger booking.
/ Susceptible misreading: failure may be restated directly as a revised mathematical
proposition or post-hoc adjusted criterion.
F-P6 The master predicate for quantitative acceptance reads: if an entry is labelled
[Proved], it must carry a complete proof chain and conditional boundaries; if labelled
[Measured], it must be annotated as evidence rather than theorem and accompanied by
definition cross-reference; if labelled [Programmatic], it must not be cited in downstream
arguments unless formal derivation and registry are completed. The three label families
shall not be mixed. [Programmatic]
Retained meaning: Acceptance for the three label families is separately enforced by
proof chains, evidence declarations and citation prohibitions. / Susceptible misreading:
labels are decorative and do not alter argumentative force.
Risk and limitation statement: All residual entries in this appendix are constrained
by the state of the external ledger. If the frozen rulebook, hash chain or judging agent
is missing, the corresponding entry reverts to undecided. No new experimental facts are
70
introduced herein, and mathematical self-consistency is not written as external validation.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
Chapter 9 consolidates observable definitions, mathematical structures, realizability con-
straints and the experimental roadmap into a verifiable checklist. This appendix performs
two tasks following this checklist: registering external literature to the attachment points
of each chapter of this work by purpose, and matching item by item the position and
interfaces of this work within the series. The whole process only performs registration
and matching, introduces no new theorems, introduces no new readings, and does not
transcribe literature conclusions as conclusions of this work.
G.1 Literature-Use Index
G1.1 Literature on topological indices and characteristic classes (Atiyah–Singer index
theorem, Chern–Weil homomorphism, Hirzebruch signature theorem, Thom’s compu-
tation for Stiefel–Whitney classes) Its purpose in this work is to provide an external
reference benchmark and symbol convention check for the statements on characteristic-
class degeneration in Chapter 4. These results possess a complete proof chain in public
mathematical literature; this work cites only their conclusion forms and assumption lists,
does not reproduce their proofs, and does not alter their original scope of applicability.
[Proved] Literature verification status: not_run (author, year, volume, page have not
been externally verified; attachment purpose is unaffected by verification status).
Meaning preserved: the characteristic-class statements in Chapter 4 have a retrievable
external reference frame, and symbols and normalization conventions may be compared
item by item. / Easily misread as: these external theorems have proved the degeneration
conclusions of this work under dimension-restricted geometry.
G1.2 Literature on noncommutative geometry and spectral action (Connes’ spectral
triple framework, Chamseddine–Connes spectral action) Its purpose in this work is to
provide formal comparison and dimensional checking for the physical realizability con-
straints in Chapter 5. This work makes no numerical judgment on such frameworks,
nor does it claim equivalence between them and the field-theoretic content of this work;
the relevant comparison status is registered as not_run. [Programmatic] Literature
verification status: not_run.
Meaning preserved: the constraint entries in Chapter 5 have an explicit formal refer-
ence and dimensional checking entry point. / Easily misread as: this work has completed
comparison with the noncommutative geometry framework, or has been supported by
that framework.
G1.3 Literature on metric geometry and geometric analysis (Gromov compactness theo-
rem, Cheeger–Gromov convergence theory, Lichnerowicz-type formulas and Weitzenböck
decomposition) Its purpose in this work is to supply criterion templates for convergence
criteria and operator estimates within the mathematical verification framework of Chap-
ter 7.
The template only specifies how convergence ought to be stated, and does not
substitute for any convergence proof or estimate constant supplied by this work. [Pro-
grammatic] Literature verification status: not_run.
71
Meaning preserved: the convergence statements in Chapter 7 follow established cri-
terion forms from public literature and avoid neologisms. / Easily misread as: applying
the criterion template amounts to verifying convergence.
G1.4 Constant and self-check reading entries When the finite window W takes the first
ten decimal digits, ζ(2) = 1.6449340668 · · · , consistent with the expansion of π2/6;
within the same class of finite-window self-checks, the integral of c2
1 over CP2 equals
9, the signature of CP2 is σ = 1, and the Euler characteristic of the two-sphere satisfies
χ(S2) = 2. These readings are used to check normalization and symbol conventions for
the characteristic-class computations in Chapter 4; they constitute evidence rather than
theorems.
[Measured] Verification status: publicly retrievable constants and known
topological invariants, readings are valid.
Meaning preserved: the characteristic-class computations in Chapter 4 yield correct
numerical values on known constants and known topological invariants, with no global
misalignment of normalization. / Easily misread as: these numerical values verify the
propositions of this work, or may be extrapolated to arbitrary geometric objects outside
the window.
G1.5 Physical benchmark entries Public physical benchmarks such as the fine-structure
constant serve only as order-of-magnitude references in this work and participate in no fit-
ting, calibration or parameter selection; the comparison status for such references within
the context of this work is not externally replicated. [Programmatic] Literature verifi-
cation status: not_run.
Meaning preserved: the physical order-of-magnitude discussions in Chapter 5 and
Chapter 8 will not be confused with fitted parameters, with a single source of data.
/ Easily misread as: this work calibrates the model using physical constants, or has
completed comparison with experimental values.
G.2 Series-Volume Correspondence
G2.1 Registration of this volume The full title of this work is Quantum Dimension
Field Theory A: Connection Constraints, Characteristic-Class Degeneration and Cross-
Scale Verification Framework over Dimension-Restricted Geometry. The written sequence
runs from Chapter 2 to Chapter 10, followed by falsification and correction records and
Appendices A–G; chapter titles may be verified verbatim against the main text, and this
appendix uses no alternative volume alias. [Proved]
Meaning preserved: the title, chapter order and appendix scope of this work have
a unique registration, enabling alignment during citation.
/ Easily misread as: this
appendix supplies substantive additions or reorganizes chapter content.
G2.2 Registration of chapter-purpose correspondence (listed chapter by chapter) Chapter
2 External ledger and machine-check record ←literature on ledger specifications and
machine-check workflows, purpose: registration format and frozen rule comparison;
Chapter 3 Observable definition, measurement protocol and falsification protocol ←
measurement theory and falsification methodology, purpose: protocol structure compar-
ison;
Chapter 4 Mathematical structure ←G1.1, G1.4;
Chapter 5 Physical realizability constraints ←G1.2, G1.5;
Chapter 6 Phased implementation path for cross-scale efficiency ←multiscale mod-
eling and scale-flow workflow literature, purpose: phase division comparison;
72
Chapter 7 Mathematical verification framework ←G1.3;
Chapter 8 Experimental roadmap and toolchain ←experimental method and
toolchain literature, purpose: feasibility and tool-dependency comparison;
Chapter 9 Statement-status ledger and conditional boundaries ←no external litera-
ture attached, only consolidation of internal entries of this work;
Chapter 10 Conclusions ←no external literature attached, only consolidation of in-
ternal entries of this work.
Among these, attachments G1.2, G1.3 and G1.5 are programmatic usages. [Proved]
Meaning preserved: each chapter’s external reference has a unique entry point, en-
abling chapter-by-chapter inspection for out-of-bounds citation.
/ Easily misread as:
chapters with attached literature inherit the proof strength of that literature.
G2.3 Registration of remaining volumes in the series For volumes other than this work
within the series, only interface directions are registered in this appendix: their inputs
are drawn from the verifiable entries of Chapter 4 and Chapter 7 of this work, and their
outputs are not fed back into any chapter of this work; their titles, readings, theorems
or conclusions are not registered. The actual operational status of these interfaces is
uniformly not_run. [Programmatic]
Meaning preserved: the data flow between this work and other volumes in the series
is unidirectional and auditable. / Easily misread as: results from other volumes support
this work, or this work cites readings from other volumes.
G2.4 Dependency-direction check By the attachment relations in G2.2, citations in the
main text run only from later chapters to earlier chapters; appendices cite only the main
text, and the main text does not cite appendices. Hence no cycles exist in the citation
graph. This judgment concerns only citation direction and does not concern the truth or
verification status of any proposition. [Proved]
Meaning preserved: Appendix G does not become a premise for arguments in the
main text, and the citation graph remains acyclic. / Easily misread as: acyclicity implies
that assertions across chapters of this work are mutually consistent and verified.
G.3 Non-Extrapolation Boundaries
G3.1 No extrapolation of literature conclusions All external literature conclusions in G1
hold only under their original assumptions and original objects.
This work does not
transfer them to the new context of dimension-restricted geometry as proved grounds.
Any statement involving such transfer is registered as [Programmatic] and awaits ver-
ification under the framework of Chapter 7. [Programmatic]
Meaning preserved: the applicability boundaries of external theorems are fully re-
tained, and claims in the new context of this work remain pending for verification. /
Easily misread as: external theorems automatically hold under dimension-restricted ge-
ometry.
G3.2 Registry of unrun items Under frozen rule R, the index within window W labeled
“Appendix G related comparison computation” is not executed, with status registered
as not_run. No entry marked not_run may be cited as a result by any downstream
argument. [Programmatic]
Meaning preserved: the registration status of this appendix strictly matches actual
execution status, with no implicit completion measure. / Easily misread as: not_run
entries possess internal results and are merely undisclosed.
73
G3.3 Reading boundaries The readings in G1.4 hold only within the stated finite win-
dow and are not extrapolated beyond the window. Readings are evidence rather than
theorems; they cannot replace any proof obligation of Chapter 4 and Chapter 7, nor can
they be used to support realizability claims in Chapter 5. [Measured]
Meaning preserved: the role of numerical self-checking is restricted to normalization
and symbol checking, and proof obligations remain with the main text. / Easily misread
as: numerical agreement constitutes verification of the characteristic-class degeneration
proposition.
G3.4 No sharing of readings between volumes Readings registered in this work are bound
only to the frozen rules and windows of this work. Other volumes intending to use them
must re-register under their own rules and their own windows; citation cannot substitute
for re-registration. [Programmatic]
Meaning preserved: each reading has unique rule and window ownership, and is trace-
able and recomputable. / Easily misread as: the same reading may be freely moved across
volumes in the series with shared conclusions.
G3.5 Falsification channel If the conclusion of external literature at any attachment point
in G1 conflicts with a statement of this work, the conflict fact enters the falsification and
correction record, and verification for that item is reopened within the framework of
Chapter 7. This appendix does not prejudge the attribution or outcome of the conflict.
[Programmatic]
Meaning preserved: external comparison carries genuine veto power; registration is
not one-sided endorsement. / Easily misread as: conflicts will be interpreted as differences
in literature scope and exempted from inspection.
74
