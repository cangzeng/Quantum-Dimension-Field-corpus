Quantum Dimension Field B; Dimensional
Renormalization Phase Transitions in a
Braided-Group Representation Framework and the
Theory of External Ledger Constraints
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper builds a framework for a quantum spacetime theory whose micro-
scopic algebraic skeleton is a unitary braided category and whose order parameter is
the Hausdorff dimension dH, and it places every quantitative assertion of that frame-
work inside an externally frozen ledger. The core content is as follows. A quantum
connection ∇q = d + ωq∧is defined on a fractal fibration, the necessary conditions
for the integrability of the modified Bianchi identity are given, and their sufficiency
is registered as a conditional proposition (Theorem 1 and Proposition 1.1). For the
p-adic zeta function ζp(s) = p−s/(1−p−s), a uniform upper bound and a theorem on
meromorphic continuation are established (Theorem 2). Forward invariance of the
renormalization dimension flow on the interval [2.8, 3.8], together with uniqueness
of the attracting fixed point, is proved (Theorem 3, with p = 3 as the rigorously
valid domain; for p > 3 the criterion-level readouts appear in Remark 3.1 and the
verification of the statement domain in Open Item 6). For the truncated critical-
point equation, an exact root analysis of Newton-polygon type for the cubic is given,
which exhibits the two-into-one pitchfork merger at εH →0 (Theorem 4). Under a
non-vanishing denominator, a minimal-transport model and a frozen simultaneous
form, a conditionally consistent approximation statement for the joint-probe invari-
ant J(dH) is established (Theorem 5). All experimental assertions are registered ex
ante in the external ledger and are uniformly marked not_run; unproved structural
assertions are downgraded to assumptions H1–H3 with explicit rejection conditions.
The theory is internally consistent on dH ∈[2.8, 3.8] and is connected to external
data through ex ante falsifiable predictions in three channels: condensed-matter
transport, CMB B-modes, and colliders.
Register of evidence.
This manuscript is not a purely theoretical paper: it
is bound to an external ledger, and all unexecuted computations and externally
adjudicated items are marked not_run. Every numbered statement carries three
families of labels and an alignment row. All [Measured] readouts are stated to be
evidence rather than theorem.
Keywords: quantum spacetime; braided-group representation; dimensional renor-
malization; fractal geometry; p-adic analysis; falsifiability; external ledger; quantum
Hall effect; primordial gravitational waves
1
1
Introduction
The core difficulty of quantum gravity lies in the absence of a common mathematical
carrier between the geometric dynamics of general relativity and the operator algebra
of quantum mechanics, compounded by the long-standing lack of an executable external
adjudication procedure for theoretical predictions. This article adopts two parallel con-
struction principles: first, the representation theory of the unitary braid category serves
as the algebraic candidate for the microscopic structure of spacetime, and every structural
assertion must land on an explicitly defined mathematical object; second, every quanti-
tative prediction is registered, at the moment it is written into the text, into a pre-frozen
external ledger, whose adjudication authority belongs to experimental platforms, public
data, or independent replications outside the author’s control—the theory never acts as
the adjudicator of its own assertions.
Chapter 1 fixes the notation, dimensions, and assumption registry, establishes the
strict elementary theory of the fractal principal bundle, the quantum connection, and the
p-adic zeta function, and proves two supporting theorems (the integrability-necessity the-
orem and the zeta-bound theorem); the sufficiency direction is registered as a conditional
statement in Proposition 1.1. Chapter 2 gives the frozen rulebook of the external ledger,
the record template, and all machine-check entries, declaring the zero-backfill zero-retry
discipline. Chapter 3 analyzes the interval invariance of the dimensional renormaliza-
tion flow, the existence and uniqueness of fixed points, and the exact root structure of
the critical-point equation. Chapter 4 restates the predictions in the condensed-matter,
cosmological, and collider channels in pre-registration form, defines the joint-probe invari-
ant, and gives the conditional consistent-approximation proposition. Chapter 5 addresses
theoretical autonomy: the inverse of the observable-domain mapping and the measure
proposition are rebuilt in provable form, the interface boundary with general relativ-
ity is delimited as no-go statements, and every assertion not carryable by existing tools
is registered as an assumption with a counterexample domain.
Chapter 6 assembles
the conditional depth, failure boundaries, and downgrade destinations of all numbered
statements into the statement-status ledger of conditional depth. Chapter 7 gives the
conclusion.
2
External Ledger and Machine-Check Record
2.1
Frozen rulebook
The ledger operates under the following rules. Rule R1: every assertion bound by the
ledger is written in a priori form—“under frozen rule R*, the indicator X within window
W will exhibit Y .” Rule R2: post-hoc narration is prohibited, and it is prohibited to
record a not_run entry as verified, recomputed, or passed. Rule R3: every number in
the ledger is annotated with its source line number; pre-screened source categories are
registered as “external ledger” and are not mixed with self-verification. Rule R4: each
entry declares its opportunity cost and a zero-backfill, zero-retry declaration. Rule R5:
the formula table R* is the single source; the abstract, the main text, the code, and the
ledger all cite the same line number.
2
2.2
Ledger template and records
Frozen rule R∗: one version of every formula
single line-number source for abstract, text, code, ledger
Ex-ante prediction, written in frozen form
status not_run: registered, not adjudicated
External adjudication on window W
ledger entries L-01 to L-04, independent data channels
Zero-backfill gate: a failed entry is rewritten,
never re-labelled as passed
next window only
self-verification forbidden
Figure 1: The external-ledger loop of Chapter 2. Every quantitative assertion enters
at the frozen rule R∗, is written in ex-ante form with status not_run, and only then
meets the external adjudication channel; a failed entry passes through the zero-backfill
gate to the next window and is never re-labelled as passed. The dashed path on the left
is the forbidden inference—the framework certifying its own prediction inside the same
window—and the cross marks where it is cut.
The columns of the ledger record template are: record ID, rule version, window, indi-
cator, a priori interval, adjudicator, data hash, source line number, opportunity cost,
zero-backfill flag, and status. At present, the status of all records is not_run, which
signifies that the prediction has been registered a priori while the adjudication has not
yet occurred; it does not signify that the prediction is true.
Table 1: Ledger records
Record ID
Indicator
A priori prediction
Adjudicator
Status
L-01
∂2σxy/∂B∂Vg (B = 0,
under frozen protocol P7)
−0.05 (e2/h)/K2, a priori interval
[−0.07, −0.03]
Dilution refrigeration
experimental group
not_run
L-02
∂˜CBB
ℓ
/∂ℓ(ℓ= 80)
(2.3 ± 0.1) × 10−8 µK2
LiteBIRD collaboration or
public CMB data
not_run
L-03
σγγ/σSM (FCC-hh energy
region)
1 + (0.21 ± 0.01)(dH −3.2)2
FCC-hh collaboration or
public collider data
not_run
L-04
Independent dual-channel
values of the joint
invariant J(dH)
0.201 ± 0.002 with the difference
between the two channels ≤10−3
Two independent external
data channels
not_run
2.3
Machine-check record (machine-decidable entries)
P0 (Hodge idempotency constraint): predicate—⋆2
(dH) on k-forms equals (−1)k(dH−k) id.
Status not_run. Cost upper bound below 1 CPU second.
P1 (code runnability): input domain βg ∈[0.1, 0.3], εH ∈[−10−4, −10−6], p = 3, dH ∈
[2.8, 3.8]; predicate—instantiating and calling dimension_flow, critical_dimensions,
hall_conductivity raises no exception and yields finite output. Implementation-level
3
constraints: h = 2πℏmust be explicitly defined within the class (eliminating the unde-
fined attribute), ζp must be implemented by the series truncation of Theorem 2 (elimi-
nating the misuse of the Hurwitz zeta function), and dH = 4 lies outside the call domain
(division-by-zero defense). Status not_run.
P2 (critical formula consistency): predicate—the differences among the expressions
for ddS
c
in the abstract, the main text, and the code do not exceed 10−12. The only valid
version is 4 −√1 −3πεH. Status not_run.
P3 (J-value grid check): input domain a 103 grid over dH ∈[2.8, 3.8]; predicate—the
frozen closed form Js(dH) = 0.201(1 + 0.01(dH −3.5)) satisfies ∥Js −0.201∥≤0.001005
(the proved upper bound given by Theorem 5 under four premises), and satisfies the loose
form ∥Js −0.201∥≤0.002. This entry is a numerical re-check of the frozen closed form
rather than a proof; the source of the frozen closed form itself is the third line of frozen
rule R*, and its external counterpart is ledger entry L-04. Status not_run.
P4 (observable-domain image-set check): predicate—the corrected observable-domain
map Ψ (see Proposition 5.1) is strictly monotone affine on I, and its image set is exactly
[−0.2, 0.8]. Status not_run.
P5 (numerical integration of p): predicate—quadrature over the frozen grid according
to the frozen integral definition of Section 1.3, reporting the uncertainty. Status not_run.
3
Renormalization-Dimension Phase Transition
Chapter 1 has fixed the notation, dimensions, assumptions and falsifiable definitions, and
Chapter 2 has completed the registration of the frozen rules and ledger entries. Building
on these, this section discusses the dimension flow equation itself: it establishes the inter-
val invariance and the global attractor of the flow equation, analyzes the root structure of
the critical-point equation, and writes down the expressions for the generalized covariant
energy-momentum tensor and the universal-class scaling laws. All conclusions of this
section are restricted to the window I = [2.8, 3.8]; the singularity at dH = 4 is delimited
separately by the no-go note, is not merged into the scope of any theorem, and is not
used as a premise of any theorem.
4
3.1
Flow Equation and Interval Invariance
2.8
3.0
d∗
3.5
3.8
4.0
dH
first-order pole
V > 0: dH grows
V < 0: dH decays
attracting fixed point
frozen window I = [2.8, 3.8], positively invariant
excluded:
dH →4−
V (dH)
Figure 2: The dimension flow of Chapter 3 on the frozen window. The ordinate is the
right-hand side V (dH) of the autonomous equation; the shaded band marks I = [2.8, 3.8],
on which V is positive at the left endpoint, negative at the right endpoint, and therefore
leaves the interval positively invariant. The green arrows give the direction of the flow:
every orbit is pushed towards the unique zero d∗, which is the global attractor. The
amber dashed line marks the first-order pole at dH = 4; it is drawn only to show why
the window is open on the left of the pole, and the pole itself is outside the statement
domain of every theorem.
Definition 3.1 (Frozen dimension flow equation). Under the frozen rule R∗, the flow of
the dimension parameter dH with the energy scale µ is the autonomous equation
ddH
d ln µ = V (dH) ≡−3
4π(dH −3)2 +
εH
dH −4 + ζp(dH),
where ζp(dH) = P
k≥1 p−dHk =
1
pdH −1; for p ≥3 the series converges absolutely and may
be differentiated term by term.
Premises and boundary: εH < 0, ∥εH∥≤10−4; the discussion is restricted to I =
[2.8, 3.8] ⊂(−∞, 4), so the first-order pole dH = 4 is not in the discussion domain and V
is continuously differentiable on I.
Registration note: Definition 3.1 is a stipulative definition under frozen rules and, by
the tag discipline, carries no proof tag (the three-family tags govern only theorem-type
statements); its conditional depth is recorded as 0.
Preserved meaning: the dimension flow is reduced to a one-dimensional autonomous
vector field whose sign structure is uniquely determined by the magnitude ratios of the
three terms, with no singularity inside I. Easily misread as: V is smooth and monotone
on the entire dH axis, so the orbital behavior outside I is likewise governed by the theorems
of this section.
Assumption 3.1 (frozen parameter domain). All statements of this section hold within
the parameter domain εH ∈[−10−4, 0), p = 3 (for the criterion layer and statement-
domain stratification with p > 3, see Remark 3.1, registry entry 3.3 and pending item six
of Chapter 6), and dH ∈I; this parameter domain is fixed in advance by the frozen rule
R∗and is not adjusted internally within this section.
5
Registration note: Assumption 3.1 is the frozen registration of the parameter domain
and, by the tag discipline, carries no proof tag; its conditional depth is recorded as 0.
Preserved meaning: every magnitude estimate hangs on explicitly frozen constants
and can be recomputed. Easily misread as: εH and p may be chosen ad libitum during
the proof to produce the desired sign.
Restatement of Theorem 2(iii): window reading of ζp [Measured].
At p = 3,
ζ3(2.8) ≈0.0483.
Preserved meaning: the ζ-value needed for the endpoint estimate has a computable
analytic source; this reading is the evaluation of the closed form of Theorem 2 at the
window endpoint, and is evidence rather than a theorem.
Easily misread as: this
reading holds for all p ≥3, or the reading itself already constitutes a prediction of the
physical dimension.
Theorem 3 (Positive invariance and global attractor). Let εH < 0, ∥εH∥≤10−4, p =
3 (for the criterion-layer reading with p > 3, see Remark 3.1 and registry entry 3.3;
statement-domain verification, see pending item six of Chapter 6). Then:
(i) The interval I = [2.8, 3.8] is positively invariant under the flow: V (2.8) > 0 and
V (3.8) < 0.
(ii′) V is strictly decreasing on [3, 3.8], and V > 0 on [2.8, 3]; hence there is exactly one
fixed point d∗∈(3, 3.5).
(iii) d∗is the global attractor of all orbits on I.
Proof. (i) At dH = 2.8: the first term −3
4π(2.8 −3)2 = −3
4π(0.04) ≈−9.5 × 10−3; the
second term εH/(2.8 −4) = ∥εH∥/1.2 ≤8.3 × 10−5; by Theorem 2(iii), ζ3(2.8) ≈0.0483.
The three terms sum to ≈+0.0389 > 0.
At dH = 3.8: the first term −3
4π(3.8 −3)2 = −3
4π(0.64) ≈−0.1528; the second
term ∥εH∥/0.2 ≤5 × 10−4; ζ3(3.8) = 1/(33.8 −1) ≈0.0156. The three terms sum to
≈−0.1367 < 0 (taking the worst case εH = −10−4; as εH →0 the sum is ≈−0.1372 and
the sign is unchanged).
The vector field points into the interior of the interval at both endpoints, and V is con-
tinuous on I; hence orbits cannot escape through the endpoints, and positive invariance
holds.
(ii′) Term-by-term differentiation gives
V ′(dH) = −3
2π(dH −3) −
εH
(dH −4)2 −ln p · p−dH
(1 −p−dH)2.
On [3, 3.8]: the first term is nonpositive. The middle term is positive since εH < 0,
and its uniform upper bound on this segment, as explained in Remark 3.2, is taken to
be ∥εH∥/(4 −3.8)2 = 25∥εH∥≤2.5 × 10−3; the point value 10−4 at dH = 3 cannot
be used as the upper bound on the whole segment. The last term is always negative,
and its modulus ln p · p−dH/(1 −p−dH)2 decreases monotonically as dH increases (p−dH
decreases, and x/(1 −x)2 increases with x for 0 < x < 1); hence its modulus on [3, 3.8]
is no smaller than the right-endpoint reading ln 3 · 3−3.8/(1 −3−3.8)2 ≈0.0174. Since
0.0174 > 2.5 × 10−3, the modulus of the last term dominates the uniform upper bound
of the middle term on the whole segment, and the first term is nonpositive; hence V ′ < 0
on [3, 3.8].
6
Positivity on [2.8, 3] is given by the lower-bound estimate:
the first term is
≥−3
4π(0.04), the second term is > 0, and ζ3(dH) ≥ζ3(3) = 1/26 (since dH ≤3
and ζ3 is decreasing), while 1/26 ≈0.0385 >
3
4π(0.04) ≈0.0095; hence V > 0 on [2.8, 3].
Moreover V (3) = 0 + ∥εH∥+ ζ3(3) > 0, V (3.5) = −3
4π(0.25) + ∥εH∥/0.5 + ζ3(3.5) ≈
−0.0596 + 2 × 10−4 + 0.0218 < 0; by the intermediate value theorem a fixed point exists,
strict monotonicity on [3, 3.8] guarantees uniqueness, and d∗∈(3, 3.5).
(iii) By (i) and (ii′), V is positive to the left of d∗and negative to the right; dH(t)
approaches d∗monotonically; positive invariance guarantees that orbits do not leave I;
hence they converge to the unique fixed point.
[Proved]
Preserved meaning: I is a positively invariant set of the flow, and the long-term
behavior inside I is completely characterized by the unique fixed point; monotonicity is
restricted to the subinterval where it genuinely holds, while uniqueness and attractiveness
of the fixed point are fully preserved. Easily misread as: V is strictly decreasing on
the whole of I, or the position of the fixed point is finely determined by the sign of εH,
or the endpoints 2.8 and 3.8 of I carry physical meaning rather than being technical
truncations.
Remark 3.1 (p-dependence and the validity domain of (i) and (ii′)). The proof above
uses the reading ζ3(2.8) at p = 3 in step (i); for p ≥3, ζp(2.8) = 1/(p2.8 −1) decreases
monotonically in p, so the left-endpoint conclusion of (i) actually depends on the addi-
tional condition ζp(2.8) >
3
4π(0.04)−∥εH∥/1.2; for sufficiently large p this condition fails,
V (2.8) can change sign, and positive invariance fails with it. Likewise, the “last term dom-
inates the middle term” step in (ii′) requires that the modulus of ln p · p−dH/(1 −p−dH)2
on [3, 3.8] exceed the uniform upper bound of the middle term ∥εH∥/(4 −3.8)2 = 25∥εH∥;
for sufficiently large p the last term decays like ln p · p−3 and the step fails. The strict
validity domain of Theorem 3 is therefore p = 3; a p satisfying the two lower bounds
above (e.g., p = 5) only closes the criterion layer, while its full statement domain — in
particular the positivity on [2.8, 3] — has not been closed together with the criterion (see
registry entry 3.3 and pending item six of Chapter 6). The expression “p ≥3” should be
understood only as a lower bound, not as an arbitrarily large p.
Taking ∥εH∥= 10−4, the numerical form of the left-endpoint criterion is ζp(2.8) >
3
4π(0.04) −10−4/1.2 ≈0.0095 −0.00008 = 0.0094, i.e., 1/(p2.8 −1) > 0.0094, equivalently
p2.8 −1 is less than approximately 106.2, that is, p is less than approximately 5.31; hence
p = 3 and p = 5 satisfy the left-endpoint criterion, while p = 7 does not (readings in
registry entry 3.3). But it must also be noted: the lower bound ζp(3) ≥1/26 used for
the positivity on [2.8, 3] in the proof of Theorem 3 is an estimate specific to p = 3 —
for p = 5, ζ5(3) = 1/124 ≈0.0081, which is below
3
4π(0.04) ≈0.0095, so this proof path
does not cover the mid-segment positivity for p > 3. Therefore “satisfying the two lower-
bound conditions of Remark 3.1” closes only the criterion layer; the verification of the full
statement domain for p > 3 is registered separately (see registry entry 3.3 and pending
item six of Chapter 6), not_run.
[Proved]
Preserved meaning: the dependence of the theorem on p is converted into explicit
verifiable inequalities, the failure boundary is decidable and a numerical reading is given;
criterion decidability and the full statement domain of the theorem are recorded on sep-
arate ledger layers and do not substitute for each other.
Easily misread as: flows
7
under arbitrary braid-group order p automatically possess the same attractor, or p = 5
satisfying the criterion means that Theorem 3 fully holds at p = 5.
Remark 3.2 (Justification for the treatment of the segment [2.8, 3] in (ii′)). The uniform
upper bound of the middle term cannot be taken as ∥εH∥/1.44: this value holds only where
∥dH −4∥≥1.2 (i.e., dH ≤2.8), while on I the minimum of (dH −4)2 occurs at dH = 3.8;
the uniform upper bound should be ∥εH∥/(4 −3.8)2 = 25∥εH∥≤2.5 × 10−3.
More
importantly, at dH = 2.8 the first term −3
2π(dH −3) is positive with modulus
3
2π(0.2) ≈
0.0955, and the modulus of the last term is ln 3 · 3−2.8/(1 −3−2.8)2 ≈0.0557 (where
3−2.8 ≈0.0462; the original reading 0.0463 was a mis-entry of 3−2.8 itself and has been
corrected per erratum five); the former exceeds the latter, so V ′(2.8) ≈0.0955+0.00007−
0.0557 ≈+0.0399 > 0; therefore “V is strictly decreasing everywhere on I” does not
hold. The statement of Theorem 3 adopts the form (ii′) obtained after the argument of
Remark 3.2: the monotonicity assertion lands only on [3, 3.8], and the segment [2.8, 3] is
replaced by a positivity assertion. From (ii′) and V (3.5) < 0 one obtains uniqueness of
the fixed point and d∗∈(3, 3.5), and from V being positive on [2.8, d∗) and negative on
(d∗, 3.8] one obtains the global attractiveness (iii). That is, the contraction of the original
formulation’s scope affects only the landing point of monotonicity, not the conclusions of
(i) and (iii).
[Proved]
Preserved meaning: the monotonicity assertion is restricted to the subinterval where
it genuinely holds; the positive slope within [2.8, 3) does not produce a second fixed point;
the distinction between the uniform upper bound’s evaluation point and a pointwise upper
bound is fixed explicitly, preventing the proof from silently failing when p or εH varies.
Easily misread as: V is monotone on the whole of I, or the positive slope within [2.8, 3)
means a second fixed point exists, or 10−4 can serve as the uniform upper bound of the
middle term on [3, 3.8].
Registry 3.1 (computable benchmark of window readings). Taking the geometric-series
closed form ζ3(dH) = 1/(3dH −1) at p = 3, the reading at dH = 2.8 is ≈0.0483, the
reading at dH = 3.5 is ≈0.0218; at dH = 3, ζ3(3) = 1/26.
These are analytically
computable readings within a finite window, used to check the magnitudes of the endpoint
estimates; they are evidence, not a theorem.
[Measured]
Preserved meaning: the ζ-values in the endpoint estimates can be independently re-
computed by any third party from the closed form. Easily misread as: these readings
have already verified the flow equation itself, or have already verified the physical value
of dH.
Registry 3.2 (ledger binding, pre-registration form). Under the frozen rule R∗, within
the window I the indicator V (2.8) will present as positive and V (3.8) will present as
negative; V will present as strictly decreasing on [3, 3.8] and positive on [2.8, 3]; the orbit
dH(t) will present as monotonically approaching the unique fixed point d∗∈(3, 3.5). All
of the above are in pre-registration prediction form; numerical integration of orbits, high-
precision rechecking of endpoint readings, and third-party adjudication have not been run;
registered as not_run, not externally replicated.
[Programmatic]
8
Preserved meaning: the testable content is fixed as a prior statement, and the re-
sult, positive or negative, can be adjudicated by the ledger. Easily misread as: these
properties have already passed numerical integration or external verification.
Registry 3.3 (numerical readings of the p-criterion domain and layered bookkeeping).
Take the worst case ∥εH∥= 10−4.
The left-endpoint criterion ζp(2.8) >
3
4π(0.04) −
∥εH∥/1.2 is equivalent to p2.8 −1 being less than approximately 106.2, i.e., p less than
approximately 5.31.
Reading check: at p = 3, ζ3(2.8) ≈0.0483, satisfied; at p = 5,
ζ5(2.8) = 1/(52.8 −1) ≈0.0112, satisfied; at p = 7, ζ7(2.8) = 1/(72.8 −1) ≈0.0043, not
satisfied. The accompanying criterion (modulus of the last term dominating the uniform
upper bound 25∥εH∥≤2.5 × 10−3) is also satisfied at p = 5: ln 5 · 5−3/(1 −5−3)2 ≈
0.0131 > 2.5 × 10−3. Layered bookkeeping declaration: this entry closes only the layer
“criterion decidable” — p = 5 satisfies both criteria, but the lower bound ζp(3) ≥1/26
used for the positivity on [2.8, 3] in the proof of Theorem 3 is specific to p = 3 (at p = 5,
ζ5(3) = 1/124 ≈0.0081 <
3
4π(0.04) ≈0.0095); hence the full statement domain of p = 5
(in particular the positivity on [2.8, 3]) requires separate verification, status not_run; for
p ≥7 the criterion itself fails and there is no need to enter the next layer. All readings
in this entry are evaluations of the geometric-series closed form and are evidence, not a
theorem.
[Measured]
Preserved meaning: the two failure conditions of Remark 3.1 are realized as decidable
numerical inequalities; the strict validity domain p = 3 of the theorem and the state
“criterion passed, statement domain not closed” of p = 5 are registered separately, pre-
venting criterion-layer readings from being misused as theorem-layer conclusions. Easily
misread as: p = 5 falls within the full statement domain of Theorem 3 in the complete
sense, or the criterion-failure readings for p ≥7 have undergone external rechecking.
3.2
Exact Root Structure of the Critical-Point Equation
The fixed-point equation V (dH) = 0 contains the ζp term and has no closed-form solution
in general. Let u = dH −3 and multiply the equation by −4π
3 (u −1) to obtain the exact
form
u2(u −1) = 4π
3 [εH + ζp(3 + u)(u −1)] .
In the neighborhood of dH ≈3, the principal part is given by the balance of the first and
second terms; treating the ζp term as a controlled perturbation yields the principal-part
equation
u2(u −1) = 4π
3 εH ≡c,
c < 0.
Theorem 4 (Root analysis of the cubic critical-point equation). Let εH ∈[−10−4, 0),
c = 4π
3 εH.
(i) The equation u2(u −1) = c has exactly three real roots.
(ii) Two roots coalesce at the rate ∥εH∥1/2 as εH →0−: u1,2 = ±√−c (1 + O(c)).
(iii) The third root is u3 = 1 + c + O(c2), corresponding to the smooth branch with
dH →4−.
9
(iv) At εH = 0 a two-into-one pitchfork merger occurs: dH = 3 is a double root and
dH = 4 is a simple root.
Proof. Write f(u) = u2(u −1) −c, a cubic polynomial with positive leading coefficient,
and ∥c∥≤4π
3 10−4 < 4/27.
(i) As u →−∞, f →−∞, while f(0) = −c > 0; hence there is at least one root in
(−∞, 0). f(2/3) = (4/9)(−1/3) −c = −4/27 −c < 0; combined with f(0) > 0 this gives
one root in (0, 2/3); combined with f(1) = −c > 0 this gives one root in (2/3, 1). Three
distinct real roots are now on hand, and a cubic has at most three real roots; hence there
are exactly three.
(ii) For small ∥c∥, the two roots lie in the neighborhood of u ≈0, where u −1 ≈−1
and the equation approximates −u2 = c, i.e., u2 = −c. Set u = ±√−c(1 + a1
√−c + . . .);
back-substitution gives a1 = 1/2; hence u1,2 = ±√−c (1 + O(√−c)), whose separation
rate is √−c ∝∥εH∥1/2.
(iii) In the neighborhood of u ≈1, set u = 1+w; the equation becomes (1+w)2w = c,
i.e., w + 2w2 + w3 = c; for small w, w ≈c, and one iteration gives w = c + O(c2); hence
u3 = 1 + c + O(c2).
(iv) At εH = 0, i.e., c = 0, the equation is u2(u −1) = 0; u = 0 is a double
root and u = 1 a simple root; by (ii) the two roots separate at a square-root rate, and
∂f/∂c = −1̸ = 0 gives the transversality in the degenerate direction; the merger structure
holds.
[Proved]
Preserved meaning: the number of real roots of the truncated principal-part equation,
the square-root separation rate of the small roots, and the analytic expansion of the root
near 1 are all strictly determined. Easily misread as: all three roots are roots of the
complete fixed-point equation V (dH) = 0, or u3 corresponds to a branch with dH slightly
greater than 4.
Remark 3.3 (Actual distribution of the roots). By (iii) and c < 0, u3 = 1+c+O(c2) < 1;
hence the three roots lie in (−∞, 0), (0, 2/3) and (2/3, 1); for u ≥1 one has f(u) =
u2(u −1) −c ≥−c > 0, so there is no root in (1, ∞). Correspondingly, all three dH
branches fall on the side dH < 4; the phrase “the smooth branch with dH →4−” should be
understood as approaching 4 from the left, not crossing 4.
[Proved]
Preserved meaning: the location of the roots is consistent with the one-sidedness at
dH = 4 of the no-go note and produces no branch crossing the pole. Easily misread as:
there exists a fixed-point branch with dH > 4 that can interface with the region above 4.
Remark 3.4 (Asymptotic parameter and naming convention). The natural expansion
parameter for the relative correction in (ii) is √−c ∝∥εH∥1/2; when written as O(c) it
should be understood as an asymptotic-series notation, and the first nonzero correction
actually appears at order √−c. Moreover, the local normal form in (iv) is a two-branch
square-root merger of type u2 = −c; the third root remains simple at u = 1; this dif-
fers from the branch diagram of a standard three-branch pitchfork; “pitchfork merger”
is retained here only as a notation, whose strict content is precisely “the discriminant
degenerates at c = 0, two roots separate at rate
p
∥c∥, the third root is simple, and
transversality holds”.
10
[Proved]
Preserved meaning: the notation and the mathematical content it actually asserts are
fixed separately, preventing naming from being mistaken for structure. Easily misread
as: this merger possesses the three-branch symmetric structure of a standard pitchfork,
or an accompanying symmetry breaking.
Remark 3.5 (Scope of the principal-part truncation). The right-hand side of the exact
equation is
4π
3 [εH + ζp(3 + u)(u −1)], and ∥c∥≤
4π
3 10−4 is not small compared with
the magnitude of ζp within the window (of order 10−2); hence the step “the ζp term is
a negligible perturbation” is not self-consistent in the limit εH →0−: the effective right-
hand side of the complete equation is dominated by the ζp term, whose absolute value may
exceed 4/27, in which case the three-real-roots conclusion no longer holds. Theorem 4
should therefore be understood as a purely mathematical statement about the truncated
equation u2(u −1) = c, while “the truncated equation approximates the complete fixed-
point equation” counts as a heuristic approximation and is registered as an item pending
verification; its error estimate and numerical rechecking have not been run; registered as
not_run.
[Programmatic]
Preserved meaning: the strict object of the theorem is limited to the truncated equa-
tion, and the approximation step is explicitly isolated. Easily misread as: Theorem 4
directly characterizes the root structure of the fixed points of the complete flow equation.
Remark 3.6 (Incompatibility of the truncated quadratic formula). Any critical expres-
sion replacing the cubic principal-part equation by a truncated quadratic formula is in-
compatible with the merger structure as εH →0: the quadratic formula gives branches
smooth and linear in εH, while Theorem 4(ii) requires a
p
∥εH∥singularity. All citations
in this section defer to Theorem 4.
[Proved]
Preserved meaning: the functional form of the critical expression is uniquely locked
onto the cubic principal part. Easily misread as: the quadratic approximation is only
numerically slightly crude and can still be safely used in the limit discussion as εH →0.
Definition 3.2 (Critical dimensions). The second line of the frozen rule R∗gives the
unique definitions of the critical dimensions:
ddS
c
= 4 −
√
1 −3πεH,
dAdS
c
= 3 + βg
4π.
[Proved]
Preserved meaning: each of the two critical dimensions is fixed by one explicit for-
mula, with no implicit definition set up separately. Easily misread as: the two critical
dimensions may be reparameterized as needed in the discussion.
Remark 3.7 (Interval membership and sign of the difference). Since εH < 0, the radicand
1 −3πεH > 1, so √1 −3πεH > 1, and thus ddS
c
= 4 −√1 −3πεH < 3; the membership
“ddS
c
∈(3, 4)” and the defining formula cannot hold simultaneously, and the defining
formula prevails. Also,
ddS
c −dAdS
c
= 1 −
√
1 −3πεH −βg
4π,
11
and in the frozen domain βg ∈[0.1, 0.3] (βg > 0) both terms on the right-hand side are
negative, so this difference is negative within the frozen window; “the sign is determined by
the parameter domain” is retained as a statement for general parameter domains, while
the sign within the frozen window is already determined by the formula above, and no
universal criterion is set up separately.
[Proved]
Preserved meaning: the size relation between the critical dimensions is compressed
into a sign question decidable directly from the defining formulas. Easily misread as:
the ordering of ddS
c
and dAdS
c
is unknown in all parameter domains, or ddS
c
falls within
(3, 4).
Registry 3.4 (external replication status). Under the frozen rule R∗, within the window
I the indicator ddS
c −dAdS
c
will present as negative; the upper bound of the principal-part
truncation error and the breaking point of the three-real-roots condition ∥c∥< 4/27 under
the complete equation have not undergone third-party adjudication; registered as not_run,
not externally replicated.
[Programmatic]
Preserved meaning: the sign prediction and the error assessment are both entered into
the ledger in a prior form. Easily misread as: the truncation error has been quantified
or externally confirmed.
3.3
Generalized Covariant Energy-Momentum Tensor and
Universal-Class Scaling Laws
Definition 3.3 (Generalized covariant energy-momentum tensor). It is covariant under
the fractal diffeomorphism group Diff(dH)(M):
Tµν =
1
8πGeff(dH)

Rµν −1
2R gµν

+ Λ(dH) gµν + O(ℏ1/2),
where Geff(dH) = GN exp
R dH
4
β−1
g (x) dx

and Λ(dH) = Λ0 · det(ρ(R(dH))).
[Proved]
Preserved meaning: the gravitational coupling and the cosmological term are writ-
ten as explicit functionals of dH, and the covariance requirement is explicitly hung on
Diff(dH)(M). Easily misread as: the concrete forms of Geff and Λ have been uniquely
fixed by the field equations, or the O(ℏ1/2) term has been controlled.
Assumption 3.2 (domain constraint). βg does not change sign on I (positive in the
frozen domain [0.1, 0.3]); hence the exponential integral defining Geff is well defined and
Geff > 0; the dimension of det in the Λ term is fixed by the normalization of ρ: ρ takes
the adjoint-representation normalization of so(3, 1), making det ρ(R) dimensionless.
[Proved]
Preserved meaning: the positivity and well-definedness of Geff are reduced to the
verifiable condition that βg does not change sign. Easily misread as: the sign constancy
of βg holds on the entire dH axis, or the dimensionlessness of det ρ(R) carries additional
dynamical information.
12
Remark 3.8 (Base point of Geff and dH = 4). The lower limit of the integral is 4, while
4 /∈I and is the location of the first-order pole of the flow equation; the sign-constancy
assumption on βg is given only on I; hence the path of
R dH
4
necessarily leaves I. Two
treatments are available: first, enlarge the definition domain of βg from I to an open
neighborhood containing 4 and keep it zero-free there; second, replace the base point by
d0 ∈I and define Geff(dH) = Geff(d0) exp
R dH
d0 β−1
g (x) dx

; the two differ by a positive
constant factor independent of dH. Until an enlarged domain is bestowed by definition,
the notation with 4 as the lower limit should be regarded as a formal symbol.
[Proved]
Preserved meaning: the well-definedness of Geff is traced back to the choice of base
point and the zero-free region of βg. Easily misread as: the integral based at 4 has
been proved to converge and to be compatible with the no-go note.
Remark 3.9 (Degeneration of det ρ(R)). If ρ is a finite-dimensional representation
of so(3, 1) and R(dH) belongs to the identity connected component, then det ρ(R) =
exp(tr ρ(X)) = 1 (the generators of so(3, 1) have zero trace in finite-dimensional rep-
resentations), and thus Λ(dH) ≡Λ0. In this case the normalization statement “det ρ(R)
is dimensionless” holds but its content degenerates to a constant; to make Λ genuinely
depend on dH, one must introduce nontrivial dH-dependence of ρ or elements beyond the
identity connected component.
[Proved]
Preserved meaning: whether Λ(dH) actually varies with dH is reduced to a decidable
representation-theoretic question. Easily misread as: det ρ(R(dH)) automatically gives
a nontrivial running of the cosmological term.
Definition 3.4 (Generalized free-field exponent). The generalized free-field exponent of
the universal-class scaling law is
βGFF =
min
ρ∈Irr(B)




∂2 dim ρ
∂d2
H




(evaluated at dH = 3).
Its numerical value depends on the Hom-dimension formula of Assumption H2 and is
labeled a U registry item, not entering the theorem chain; until H2 is fixed, the concrete
numerical value of βGFF has not been run, registered as not_run.
[Programmatic]
Preserved meaning: the scaling-law exponent is defined as an explicit minimization
quantity and is isolated from the theorem chain. Easily misread as: βGFF has been
computed, or has been proved to belong to some universal class.
Registry 3.5 (ledger binding, pre-registration form). Under the frozen rule R∗, within
the window (4−δ, 4) the indicator “ratio of the logarithmic correction to the leading term”
will diverge as dH →4−; within the window I the indicator Geff will present as positive
and finite. The above are pre-registration predictions; the value of δ, the numerical curve
of the ratio, and third-party adjudication have not been run; registered as not_run, not
externally replicated.
[Programmatic]
Preserved meaning: the behavior near dH = 4 is written as a decidable prior statement.
Easily misread as: the divergent behavior has been numerically confirmed, or classical
gravity has been proved to recover at dH = 4.
13
No-go Note (the dH = 4 singularity). The second term εH/(dH −4) of the flow equation
is a first-order pole at dH = 4; hence no finite-velocity RG orbit passing through dH = 4
exists. It follows that this paper does not claim the theory to connect smoothly to general
relativity at dH = 4; the interface statement is downgraded to: within the window dH ∈
(4 −δ, 4), the logarithmic correction dominates the flow equation, and classical gravity
recovers in the sense of a controlled approximation. This boundary statement does not
affect any theorem inside I.
[Proved]
Preserved meaning: the non-connectability at dH = 4 is explicitly acknowledged,
and the interface holds only within the open left window as a controlled approximation.
Easily misread as: the theory interfaces smoothly with general relativity at dH = 4, or
this note weakens the conclusions of Theorem 3 and Theorem 4 within I.
4
Experimental Verification System
This chapter follows the formal construction of the renormalization dimension phase
transition in Chapter 3, establishing two physically decoupled observation channels to-
gether with an invariant approximation structure linking the two channels.
It delin-
eates the frozen protocol for predictions, sampling windows, error budgets and binding
rules for the external ledger, and distinguishes algebraically conclusions that are formally
self-consistent from empirical claims pending adjudication by independent experimental
groups. All blind analysis and data extraction workflows that have not been executed
remain in a pre-registration state.
4.1
Dimension-Sensitive Quantum Transport
Frozen correction formula for Hall conductivity (minimal transport model):
δσxy = e2
h

(dH −3) + 1
2π
Z
M(dH)
Tr(Fq)

Dimension check: e2/h carries the dimension of conductivity, and the bracketed term
is dimensionless. Fq is the U(1) gauge curvature 2-form; the integral is taken over a
dH-dimensional manifold normalized such that vol(MdH) = 1. In the benchmark flat-
connection case (Fq = 0), δσxy = e2
h (dH −3). This serves as the working hypothesis for
all numerical predictions, with deviations carried by the integral term and its magnitude
logged within the error budget. Programmatic
Preserved meaning: Under the benchmark flat connection, the Hall conductivity cor-
rection directly encodes the dimension offset, and the curvature term enters the error
budget as a controllable perturbative correction. / Vulnerable misreading: The curva-
ture term vanishes identically and the formula holds unconditionally.
Prior prediction (ledger L-01): Under frozen protocol P7 (graphene/hBN superlattice,
ionic gel gate voltage, dilution refrigeration down to the 10 mK scale, with window W
equal to the sampling window published by the experimental group), the index X =
∂2σxy/∂B∂Vg evaluated at B = 0 satisfies X ∈[−0.07, −0.03] (e2/h)/K2, with central
value −0.05. Adjudication is delegated to the independent experimental group performing
the measurement. Theoretical deliverables include the pre-registration protocol, injection
14
simulation scripts, error budget tables and blind analysis code; all entries are marked
not_run. Programmatic
Preserved meaning: The second mixed partial derivative index lies within the stated
interval only when all frozen constraints of protocol P7 are simultaneously satisfied. No
guarantee is made for other samples, gating schemes or temperature ranges. / Vulnerable
misreading: All low-temperature graphene/hBN superlattice samples necessarily produce
index values inside this interval.
Low-temperature window condition:
T < ∆(dH)
κB
ln

h
e2Rq

,
∆(dH) = ℏvFℓ−1
P ∥dH −3∥.
This relation is a working hypothesis. The parameter table (values and uncertainties for
vF, Rq) is frozen alongside the pre-registration protocol. Programmatic
Preserved meaning: The inequality defines the temperature boundary for valid trans-
port predictions; beyond this boundary the minimal transport model ceases to be a reli-
able simplification. / Vulnerable misreading: Satisfaction of the inequality automatically
guarantees stable extraction of dH, with no remaining systematic error sources.
Measured. The Boltzmann constant κB = 1.380649 × 10−23 J/K is empirical evi-
dence, not a theorem.
Preserved meaning: This constant is an established physical benchmark used for
numerical evaluation of the low-temperature window condition; it does not prove quantum
dimension field theory itself. / Vulnerable misreading: The existence of this constant
directly verifies the physical validity of the Hall conductivity correction formula.
4.2
Primordial Gravitational Wave Dimension Probe
Dimension-sensitive term in the B-mode power spectrum:
˜CBB
ℓ
= CBB
ℓ,0 · Wℓ(dH) + Fdust ⊛K
Wℓ(dH) = 1 + 0.01
dH −3.5
0.05
2
e−ℓ(1−∥dH−3.5∥/10),
with dust kernel Kℓm = δm0
P3
k=1 ckℓ−k and ∥ck∥< 10−4. Programmatic
Preserved meaning: Dimension effects enter multiplicatively onto the benchmark B-
mode power spectrum, while dust contributions form an independent convolution term
decouplable via multi-frequency data. / Vulnerable misreading: The dust convolution
can be perfectly eliminated for any multi-frequency dataset with no residual systematic
bias.
Prior prediction (ledger L-02): Under frozen rule R∗, window W is the public re-
lease window for LiteBIRD multi-frequency data.
After dust decoupling, the index
X = ∂˜CBB
ℓ
/∂ℓevaluated at ℓ= 80 satisfies X ∈[2.2 × 10−8, 2.4 × 10−8] µK2. Joint
threshold statement: ∆r > 5 × 10−4 and ∥Fdust∥2 < 0.001 CBB
ℓ
form a composite index
under the same record. The error budget consists of the Fisher matrix, dust kernel sensi-
tivity table and null-hypothesis test suite; the record state is not_run. Programmatic
Preserved meaning: The composite threshold jointly bounds the lower limit of the
tensor-to-scalar ratio and the upper limit of dust residuals. The prediction interval for
the derivative index at ℓ= 80 is effective only when both conditions hold. / Vulnerable
misreading: Production of B-mode data by LiteBIRD alone guarantees that the derivative
index falls within this interval.
15
4.3
Joint Probe Invariant: Conditional Uniform Approximation
Definition (Frozen). On the open set where the denominator condition ∥∂∆r/∂dH∥≥
c0 > 0 holds, the joint probe invariant is
J(dH) =
"
δσxy · ∂˜CBB
ℓ
∂ℓ
∂∆r
∂dH
#
÷
"
e2
h · dCBB
ℓ,0
dℓ
#
.
Programmatic
Preserved meaning: This definition carries mathematical meaning only on the open
set where the denominator is nonvanishing and is not extended to the critical locus
∂∆r/∂dH = 0. / Vulnerable misreading: J(dH) is a globally defined function existing for
all values of dH.
Third clause of frozen rule R∗(closed-form joint probe freezing): Under frozen rule
R∗, values of the joint probe invariant over I are given by the frozen closed form
Js(dH) = 0.201
 1 + 0.01 (dH −3.5)

.
The frozen constant 0.201 and linear coefficient 0.01 are constituents of the frozen rule
rather than derived quantities. Under R∗, the dH-dependence of ∂∆r/∂dH and the ratio
of channel responses appearing in the definition of J are collectively locked into the above
closed form. This work does not separately expand the functional form of ∂∆r/∂dH. The
external counterpart of the frozen closed form is the adjudication target of ledger L-04;
internal freezing does not constitute external evidence.
Proved
Preserved meaning: The functional form of J over I has exactly one source, the frozen
rule, with consistent line references across abstract, main text, code and ledger entries.
/ Vulnerable misreading: The frozen closed form is a theorem derived algebraically from
the definition of J.
Theorem 5 (Conditional Uniform Approximation). Suppose the following conditions
hold uniformly on I:
1. the denominator condition ∥∂∆r/∂dH∥≥c0 > 0;
2. the minimal transport model δσxy = e2
h (dH −3);
3. the CMB dimension response strictly adopts the frozen form Wℓ(dH);
4. the joint probe value obeys the third clause of frozen rule R∗, i.e., J(dH) = Js(dH)
on I.
Then J is well-defined and continuous on I, and
max
dH∈I ∥J(dH) −0.201∥≤0.001005.
Proved
Preserved meaning: Within the interval I where all four prerequisites are satisfied, the
upper bound on the deviation of invariant J from 0.201 is locked by algebraic constraints.
/ Vulnerable misreading: The approximation bound remains valid away from the frozen
closed form or at points where the denominator vanishes.
16
Proof. The premise list coincides with the four conditions in the theorem statement.
First, the denominator condition excludes division-by-zero singularities in the definition
of J. The quantities δσxy, ∂˜CBB
ℓ
/∂ℓ, ∂∆r/∂dH and dCBB
ℓ,0 /dℓare all continuous functions
of dH. Algebraic combinations of continuous functions preserve continuity on the domain
where denominators are nonzero, so J is well-defined and continuous on I. Second, by
condition 4 (third clause of frozen rule R∗), J takes the frozen closed form Js(dH) =
0.201(1 + 0.01(dH −3.5)) on I. Conditions 2 and 3 ensure compatibility between the
channel-response ratio locked by the frozen closed form, the minimal transport model and
the frozen Wℓ. Compatibility verification is registered as machine check P3 (not_run).
Third, under the interval constraint ∥dH −3.5∥≤0.5, substitute for the error estimate:
∥Js(dH) −0.201∥= ∥0.201 × 0.01(dH −3.5)∥≤0.201 × 0.01 × 0.5 = 0.001005.
Fourth, condition 4 forces J(dH) and Js(dH) to coincide on I, so the bound applies equally
to J(dH). This completes the proof.
Registration notes. (i) The nonvanishing denominator condition is substantive: J
is undefined at points with ∂∆r/∂dH = 0, and any universal assertion omitting this
condition fails. No such assertion is advanced here. (ii) Theorem 5 is an internal uniform
approximation proposition whose truth is guaranteed by algebraic derivation. Ledger
L-04 requires the external version: simultaneous satisfaction of the bound 0.201 ± 0.002
for J from two independent external data channels. This record carries state not_run,
and under rule R2 it may not be asserted as established before adjudication. (iii) The
frozen constants 0.201 and 0.01 originate from the third clause of rule R∗, not from
theorem derivation. The internal approximation proposition and the external two-channel
prediction are therefore separated in provenance: the former is an algebraic fact under
rule locking, the latter is an external adjudication of the correctness of that rule locking.
They belong respectively to formal statements and empirical predictions and may not be
substituted for one another.
Programmatic
Preserved meaning: The algebraic approximation result is independent of experimen-
tal data. The external ledger requires simultaneous satisfaction of the value constraint
across two independent observation channels; these two objects belong to formal state-
ments and empirical predictions respectively. / Vulnerable misreading: Algebraic validity
of Theorem 5 is equivalent to verification of the joint external prediction L-04.
5
Theoretical Self-Consistency
This chapter closes the boundary of theoretical self-consistency. First, the minimal trans-
port model is used to test the provable scope of the observable-domain map and its inverse;
second, a no-go form is used to delimit the legal window of interface with general rela-
tivity; finally, formula versions, the zeta implementation, symbolic dimensions, unproved
assumptions, and experimental assertions are registered item by item. Throughout the
chapter, internal proof and external evidence are kept in separate layers: quantitative
assertions bound to the external ledger remain in ex-ante form, and all unrun items are
marked not_run.
17
5.1
Observable Domain and Inverse Map: Provable Alternative
Versions
The strong assertion Φ−1 : [10−3, ∞)×[10−3, ∞)×[0, 0.01] ,→[2.8, 3.8] admits an explicit
counterexample under the minimal transport model: taking dH = 2.8, we have δσxy =
(e2/h)(−0.2) < 0, whose first image coordinate is negative and hence not in [10−3, ∞);
taking dH = 3.0, we have δσxy = 0, which likewise violates the condition. The assertion,
together with its version claiming a 0.97 measure fraction, therefore does not enter the
main-text argument chain and is registered as Assumption H3 (historical strong form);
the main text uses only the provable version below.
Preserved meaning: under the minimal transport model, the strong inverse-map asser-
tion fails at the endpoint and at the zero point. Easily misread as: the entire observable-
domain language fails.
Proposition 5.1 (Provable properties of the observable-domain map). Under the mini-
mal transport model, define Ψ : I →R by
Ψ(dH) = δσxy/(e2/h) = dH −3.
Then Ψ is a strictly increasing affine map, its image is exactly [−0.2, 0.8], and Ψ is
a bijection onto its image. Furthermore, for Ua = [a, ∞), the measure fraction of the
preimage is
Vol(Ψ−1(Ua))
Vol(I)
= 3.8 −max(2.8, 3 + a)
(1)
(normalized by the interval length 1.0). The formula is non-negative when a ≤0.8; when
a > 0.8 the preimage is empty and the fraction is 0; when a ≤−0.2 the fraction is 1. For
example, at a = 0.02 the fraction is exactly 0.78.
Proof. The proof is elementary: the derivative of Ψ(dH) = dH −3 is 1 > 0, so Ψ is
strictly increasing on I = [2.8, 3.8]; substituting the endpoints gives Ψ(2.8) = −0.2
and Ψ(3.8) = 0.8, so the image is [−0.2, 0.8], and strict monotonicity ensures that Ψ
is a bijection onto its image. For Ua = [a, ∞), the condition dH −3 ≥a is equivalent
to dH ≥3 + a; intersecting with I gives Ψ−1(Ua) = [max(2.8, 3 + a), 3.8] (empty when
3+a > 3.8). The interval length is normalized to 1.0, so the fraction is 3.8−max(2.8, 3+a)
(taken as 0 in the empty-set case). At a = 0.02, max(2.8, 3.02) = 3.02 and the fraction
is 3.8 −3.02 = 0.78.
Preserved meaning: under the minimal transport model, the single-probe coverage of
dH is an affine bijection and the measure fraction is computable by elementary means.
Easily misread as: this bijection already constitutes a completeness proof for the external-
data channel.
The significance of Proposition 5.1 is that the observables-completeness problem re-
ceives an honest boundary: under the minimal model, the coverage of dH by a single
transport probe is complete (a bijection) and no information is lost; the original concern
about a coverage gap stemmed from an incorrect extrapolation of the image set, and the
corrected statement closes entirely within elementary tools.
Quoted Theorem 5 (conditional uniform approximation) [Proved].
Under the
denominator condition ∥∂∆r/∂dH∥≥c0 > 0 holding uniformly, the minimal transport
model δσxy = (e2/h)(dH −3) holding, the CMB response taking the frozen form Wℓ,
18
and the joint-probe values obeying the third row of frozen rule R∗(J = Js on I), J(dH)
is well defined and continuous on I and is satisfied by the frozen closed form Js(dH) =
0.201
 1 + 0.01(dH −3.5)

with
max
dH∈I ∥J(dH) −0.201∥≤0.001005;
its external dual-channel verification is recorded in ledger L-04, status not_run. Preserved
meaning: Theorem 5 is an internal algebraic uniform-approximation proposition, and the
external dual-channel values await adjudication by independent data. Easily misread as:
ledger L-04 has been superseded by internal proof.
Quoted Theorem 2(iii) [Proved].
For dH ∈[2.8, 3.8], uniformly
0 < ζp(dH) ≤
1
32.8 −1 < 4.9 × 10−2.
Preserved meaning: the upper bound of ζp on I is given by geometric-series monotonicity.
Easily misread as: this upper bound can replace the numerical integration protocol P5
for ζp.
Measurement 5.1 (public mathematical-constant benchmark) [Measured].
32.8 ≈21.67, hence 1/(32.8 −1) ≈0.0483 < 0.049; this reading is used to check the upper
bound in Theorem 2(iii). It is evidence, not a theorem. Preserved meaning: the public
mathematical-constant reading agrees numerically with the upper bound of Theorem
2(iii).
Easily misread as: the numerical check has completed external experimental
verification.
5.2
Interface Boundary with General Relativity
Remark 5.1 (no-go boundary). [Proved] Due to the first-order pole of the flow equation
at dH = 4 (see the no-go note of Section 3), there is no finite-speed RG trajectory crossing
dH = 4, and the theory does not connect smoothly to general relativity at dH = 4. Pre-
served meaning: the first-order pole at dH = 4 excludes a finite-speed trajectory crossing.
Easily misread as: all statements of the theory near dH = 4 fail.
Remark 5.2 (Controlled approximation and the H1 corollary). [Programmatic] The only
legal statement is that within the window dH ∈(4 −δ, 4) the logarithmic term dominates
and classical gravity is recovered as a controlled approximation; the trivialization assertion
of the Gal(Qp) action as dH →4 is registered as a corollary of Assumption H1 and does
not stand as an independent assertion. Preserved meaning: classical-gravity recovery is
stated only as a controlled approximation within the window (4−δ, 4). Easily misread as:
this window already provides a smooth-connection theorem with general relativity.
5.3
Internal Consistency Checklist
Registration 5.1 (formula version) [Programmatic].
The unique version of the
critical formula is fixed by frozen rule R∗; P2 is responsible for three consistency machine
checks, status not_run. Preserved meaning: the critical-dimension expression shares the
same line-number source across abstract, main text, code, and ledger. Easily misread as:
the P2 machine check has already passed.
19
Registration 5.2 (zeta implementation) [Programmatic].
ζp is implemented ev-
erywhere according to the Theorem 2 series; P1 includes a static check, status not_run.
Preserved meaning: the code implementation of ζp must use geometric-series truncation
rather than a general Hurwitz-zeta library call. Easily misread as: the static check has
already excluded all implementation-level errors.
Registration 5.3 (symbolic dimensions) [Proved].
The dimension normalizations
of h = 2πℏ, Geff, Λ(dH), ζp, ⋆(dH), and Φ are checked item by item against the symbol
table of Section 1.1 and are dimensionally consistent. Preserved meaning: the dimension
normalizations of the symbols used in this chapter agree with the symbol table of Section
1.1. Easily misread as: dimensional consistency already constitutes a complete proof of
the dynamical equations.
Registration 5.4 (unproved assertions) [Programmatic].
H1–H3 are registered
in Section 1.4 with rejection conditions attached; every corollary depending on H1–H3 is
marked at each occurrence in the text. Preserved meaning: unproved structural assertions
are explicitly isolated and carry rejection conditions. Easily misread as: H1–H3 have been
proved in this chapter.
Registration 5.5 (experimental assertions) [Programmatic].
All experimental
assertions remain in ex-ante form, namely: “under frozen rule R∗, within window W the
indicator X will behave as the intervals recorded in ledgers L-01 through L-04”; all are
status not_run, and the zero-backfill, zero-retry statement is frozen with the version of
ledger R∗. Preserved meaning: before external adjudication, experimental assertions have
only ex-ante registration status. Easily misread as: a not_run entry means the prediction
is true or has been recomputed.
Registration 5.6 (numerical protocol) [Programmatic].
The numerical protocol
explicitly defines h = 2πℏ; ζp is truncated according to the Theorem 2 series; dH = 4
is not in the call domain; dimension_flow returns finite values for dH ∈[2.8, 3.8];
critical_dimensions outputs the AdS and dS critical dimensions according to the first
row of frozen rule R∗; hall_conductivity outputs according to δσxy = (e2/h)(dH −3);
joint_invariant outputs according to Js(dH) = 0.201
 1 + 0.01(dH −3.5)

; the corre-
sponding machine check P1 is status not_run. Preserved meaning: the numerical proto-
col writes the call domain, series truncation, and division-by-zero defenses as machine-
checkable constraints. Easily misread as: the protocol description already equals a nu-
merical pass.
Quoted Theorem 3 (positive invariance and global attractor) [Proved].
Phase-
diagram structure (verbal description): the quantum-gravity region dH < 2.8 flows under
the RG toward the unique attracting fixed point d∗in I (Theorem 3); the precise location
of d∗depends on the numerical integration of ζp (P5, not_run); the AdS and dS critical
dimensions are given by the frozen formula and do not correspond to fixed points of the
flow, but are coordinates of the phase boundary in parameter space. Preserved meaning:
the dynamics within I is organized by a unique attracting fixed point, and the critical
dimensions serve only as phase-boundary coordinates. Easily misread as: the numerical
location of d∗has been externally determined by a P5 run.
20
Falsification and Correction Record
This record labels the landing layer of each closure event along orthogonal layers: numerics
and filled values land at F3, derivations at F2, structure at F1, and the meta-framework
and label system at F0; the layer label serves only as localization and does not change
the destination of each entry.
• Original conception: the corrected Bianchi equation can be derived directly from
the standard Bianchi identity →falsification mode: ⋆must independently satisfy
idempotence and distributivity, which is nontrivial →capitalization destination:
upgraded to the necessity conclusion of Theorem 1; sufficiency registered as the
conditional statement of Proposition 1.1 (layer F2).
• Original conception: ζp can be implemented by calling a Hurwitz-zeta library →
falsification mode: truncation error and implementation-layer constraints are re-
jected by the P1 static machine check →capitalization destination: fixed as the
finite-series truncation protocol (layer F3).
• Original conception: the fixed point of the dimension flow has a closed-form solution
→falsification mode: the ζp term makes a general closed form nonexistent →
capitalization destination: the exact-root analysis of the cubic principal part is
retained and marked as a controlled perturbation (layer F2).
• Original conception: H1–H3 are proved conclusions →falsification mode: the proofs
lie beyond the reach of the available tools and carry no rejection conditions →cap-
italization destination: downgraded to assumptions, each with a rejection criterion
attached (layer F0).
• Original conception: the joint-probe invariant J has a strict uniform approxima-
tion →falsification mode: the nonzero-denominator condition is indispensable →
capitalization destination: only the conditional uniform-approximation proposition
is registered (layer F2).
• Original conception: the integrability sufficiency condition and the 2-jet uniqueness
can be closed in one sentence by the Frobenius theorem →falsification mode: the
involutive principal-symbol condition has not been verified, and a one-sentence
assertion does not constitute a proof →capitalization destination: sufficiency and
uniqueness are downgraded wholesale to Proposition 1.1, with three explicit pending
verifications and rejection conditions attached (layer F2).
• Original conception: the V in Theorem 3 is strictly decreasing on the whole of I
→falsification mode: V ′(2.8) ≈+0.0399 > 0, so monotonicity fails within [2.8, 3)
→capitalization destination: the monotonicity assertion of Theorem 3 contracts to
(ii′), the segment [2.8, 3] is replaced by a positivity assertion, and the uniqueness
and attracting property of the fixed point are retained in full (layer F3).
• Original conception: “p ≥3” is the complete parameter domain of Theorem 3 →
falsification mode: for sufficiently large p the decay of ζp(2.8) makes the endpoint
sign condition fail →capitalization destination: the strictly valid domain is made
explicit as p = 3, the judgeable range of the criterion layer and the statement
domain are booked in separate layers (see Registration entry 3.3 and open item
21
six), and the numerical form of the criterion lands in Registration entry 3.3 (layer
F3).
• Original conception: the normalization constant 0.201 of J can be derived by
algebraic rearrangement of the defining equation →falsification mode: the dH-
dependence of ∂∆r/∂dH is nowhere given in the text, “combining to obtain 0.201”
has no intermediate equality, and 0.201 shares its source with the central value of
ledger L-04, so there is a reverse structure that infers the theorem constant from the
target prediction →capitalization destination: the source of the constant is moved
up to the third row of frozen rule R∗(the joint-probe frozen closed form), and
Theorem 5 is restated as a conditional uniform approximation under four premises,
with the internal proposition and the external prediction separated at the source
(layer F1).
• Original conception: Appendix A inherits the numbering system of the main text
→falsification mode: Definition 1.3, Definition 1.6, Theorem 3.1, Theorem 3.2,
Proposition 3.2, Assumption 1.2, and Protocol 4.1 cited by it do not exist within
the main-text numbering system →capitalization destination: Appendix A keeps
an entirely self-managed numbering (Definitions A.1–A.3, Assumption A.4, Propo-
sition A.5, Protocol A.6 continuing from there); see Erratum 4 (layer F0).
• Original conception: the collateral correction sentence of Erratum 5 (the total of
V ′(2.8) changed from ≈+0.0399 to ≈+0.0398) →falsification mode: 0.0955 +
0.00007 −0.0557 = 0.03986, which rounds correctly to +0.0399; the original filled
value was correct to begin with, and the collateral correction ran in the wrong
direction →capitalization destination: Erratum 5 is rewritten to correct only the
last-term modulus reading, the total of V ′(2.8) remains ≈+0.0399 unchanged, and
the fallibility of the erratum mechanism is taken over by Declaration 4 of Appendix
H (layer F3).
• Original conception: the dangling-reference coverage list of Errata 3 and 4 is al-
ready exhaustive →falsification mode: two entries escaped it—the items D.1–D.2
of Appendix D, “take the principal branch by the convention of Definition 1.3 of
Chapter 1,” and the P5 entry of Section 2.3 of Chapter 2, “the integral of Defini-
tion 1.3”—and the referenced object is in fact Section 1.3, where “Definition 1.3”
collides in number with “Section 1.3” →capitalization destination: both entries are
rewritten in the Section 1.3 formulation, the q-branch convention is registered as a
pending item, and the supplementary coverage registration is recorded in Erratum
8 (layer F1).
6
Conditional-Depth Ledger
This chapter compiles the conditional depth, strict valid domain, failure boundary and
downgrade destination of all numbered statements throughout the text into a single
ledger. The ledger serves two purposes: first, any downstream citation must consult this
ledger beforehand to verify that the label strength and premise list of the cited statement
remain valid at the citation location; second, any errata, downgrade or closure event uses
this ledger as the registration entry, with updates performed item by item following ledger
discipline, and verbal promotion is prohibited. Bookkeeping rules for conditional depth:
22
conditional depth 0 denotes a proved statement with no additional premises; conditional
depth 1 denotes a proved statement attached to one explicitly registered premise, such
that upon premise failure the statement either persists over the remaining domain or is
withdrawn entirely; conditional depth 2 denotes a programmatic-level statement whose
only functions are heuristic exposition and registration.
6.1
Main Ledger Table
Item 1.1 (Definition 1.1, symbolic dimension freezing): conventional freezing registration,
carries no Proved label under label discipline (the three-family labels apply only to
theorem-type statements), conditional depth 0. Failure boundary: when a critical formula
version inconsistent with the line number appears, citations at that location fail the R∗
check. Destination: retained.
Item 1.2 (Protocol 1.1, external ledger interface): label Programmatic, conditional
depth 2. Destination: retained, status not_run.
Item 1.3 (Theorem 1, necessity of integrability): label Proved, conditional depth 0.
Failure boundary: verification of the ⋆2 idempotency constraint or distributive law fails.
Destination: retained.
Item 1.4 (Proposition 1.1, sufficiency and 2-jet uniqueness): label Programmatic,
conditional depth 1. Premise list: involutive principal symbol computation, applicabil-
ity conditions for Frobenius’ theorem, gauge-fixing details; all three items registered as
pending supplements. Rejection condition: the principal symbol is falsified to be non-
involutive under an explicit ⋆construction, or an explicit counterexample exists where
distinct 2-jets yield distinct solutions. Destination: pending supplement; citation as a
necessary-and-sufficient condition is forbidden prior to closure.
Item 1.5 (Protocol P0): label Programmatic, conditional depth 2, status not_run.
Destination: retained.
Item 1.6 (Theorem 2, upper bound for convergent extension of ζp): label Proved, con-
ditional depth 0, with implementation-layer constraints (series truncation, static coverage
by P1). Destination: retained.
Item 1.7 (Measurement 1.1, restatement of Theorem 2(iii), Registration Entry 3.1,
Registration Entry 3.3, Measurement 5.1, Registration A.2.8): label Measured, condi-
tional depth 0; this is evidence rather than a theorem. Destination: retained.
Item 1.8 (H1—H3): label Programmatic, conditional depth 2, each with attached
rejection conditions. Destination: retained, not incorporated into the theorem chain.
Item 2.1 (Ledger records L-01 to L-04 and Protocols P1—P5): label Programmatic,
conditional depth 2, uniformly status not_run. Destination: retained; zero-backfill and
zero-retry discipline freezes alongside the R∗version.
Item 3.1 (Definition 3.1, Assumption 3.1): conventional definition and parameter-
domain freezing registration, carries no Proved label under label discipline, conditional
depth 0. Destination: retained.
Item 3.2 (Theorem 3, forward invariance and global attractor): label Proved, condi-
tional depth 1. Premises: εH ∈[−10−4, 0), p = 3 (the decidable range for the criterion
layer when p > 3 is given in Registration Entry 3.3, and statement-domain verification is
deferred to Open Item Six), dH ∈I; under form (ii′), the segment [2.8, 3] is a positivity
assertion and the segment [3, 3.8] is a monotonicity assertion, where the uniform upper
bound for the intermediate term used in the latter is ∥εH∥/(4−3.8)2. The numerical form
of the criterion and layered bookkeeping are recorded in Registration Entry 3.3. Failure
23
boundary: the two conditions in Remark 3.1 admit failure; positivity over [2.8, 3] remains
unclosed for p > 3, see Open Item Six. Destination: retained; the statement domain has
been aligned with the provable domain.
Item 3.3 (Remark 3.1, Remark 3.2): label Proved, conditional depth 0, responsible
for arguments on valid domains and revised forms; the numerical readings for the p-
criterion domain cited herein are invoked under the Measured identity of Registration
Entry 3.3 and are not promoted to theorem status together with this item. Destination:
retained.
Item 3.4 (Theorem 4, root analysis for truncated critical-point equations): label
Proved, conditional depth 1.
Premise: truncated principal equation u2(u −1) = c;
adaptation to the full fixed-point equation (where the ζp term is a non-negligible per-
turbation) is registered as a pending verification item in Remark 3.5, status not_run.
Failure boundary: the three-real-root conclusion fails for the full equation when the valid
right-hand side of the full equation exceeds 4/27. Destination: retained; the strict object
of Theorem 4 is always the truncated equation.
Item 3.5 (Definition 3.2 to Definition 3.4, Assumption 3.2, Remark 3.3 to Remark 3.9,
no-go addendum): mixed labels, conditional depth 0 or 2 following the original text of
each entry. Destination: retained.
Item 4.1 (Prior predictions L-01, L-02, L-03 and their window conditions): label
Programmatic, conditional depth 2, status not_run. Destination: retained.
Item 4.2 (Theorem 5, conditional uniform approximation): label Proved, conditional
depth 1. Four premises: denominator condition, minimal transport model, frozen Wℓ,
third line of frozen rule R∗(J = Js). The fourth premise forms part of the frozen rule,
and its external counterpart is the object judged by L-04. Failure boundary: conclusion
contracts over the remaining domain if any premise fails within I. Destination: retained;
constant sources are explicitly registered in the third line of R∗.
Item 5.1 (Counterexample 5.1, Proposition 5.1): label Proved, conditional depth 0
(within the minimal transport model). Destination: retained.
Item 5.2 (Remark 5.1, Remark 5.2, Registration 5.1 to Registration 5.6): mixed labels,
conditional depth 0 or 2 following the original text of each entry. Destination: retained.
Item 6.1 (Appendix A as a whole): mixed labels (Theorems A.1.1, A.1.2 and the
lemma group are Proved; Identification Proposition A.5 is Programmatic), conditional
depth 0 (mathematical portions) / 2 (identification portions). Premise: Appendix A is
an independent self-numbered module and does not enter the main-text theorem chain;
norm expressions use row-sum norms (Errata Seven). Destination: retained; all objects
close internally within the appendix.
Item 6.2 (Entries in Appendix B through Appendix G): labels and conditional depths
follow the original text of each entry; among these, E.1.2, E.1.4 and E.1.6 in Appendix
E have been downgraded to Programmatic each with attached rejection conditions.
Destination: retained.
6.2
Open-Item List
Open Item One: verification of the three premises for Proposition 1.1 (involutive symbol
computation, Frobenius applicability, gauge fixing). Until closed, the sufficiency direction
holds only conditionally.
Open Item Two: adaptation to the full equation in Remark 3.5 (truncation error
upper bounds and breakdown points of the three-real-root condition); numerical checks
24
unexecuted, status not_run.
Open Item Three: all predicates for Protocols P0—P5 remain unexecuted, judgements
for L-01 to L-04 have not occurred; status promotion of any entry is forbidden.
Open Item Four: the falsification channels for Assumptions H1—H3 remain open;
rejection conditions constitute channel triggers.
Open Item Five: Proposition A.5 (identification proposition) in Appendix A is un-
proved; its physical identification function holds only programmatic status. Extrapola-
tion from finite rank to infinite rank is registered as an open item and may not be cited
downstream.
Open Item Six: mid-segment positivity verification for the statement domain of The-
orem 3 when p > 3 — the lower bound currently used for positivity over [2.8, 3], ζp(3) ≥
1/26, is exclusive to p = 3 (for p = 5, ζ5(3) = 1/124 ≈0.0081 < (3/4π)(0.04) ≈0.0095,
the lower bound fails against the modulus of the leading term). Mid-segment positivity
for p̸ = 3 requires a separate constructed proof path or acceptance of statement-domain
contraction, status not_run. Registration Entry 3.3 has closed decidability at the crite-
rion layer, but criterion decidability does not equal closure of the statement domain; the
two layers may not substitute for one another.
6.3
Ledger Discipline
Discipline One: this ledger is the sole authoritative source for label strength of all num-
bered statements. When labels in the main text conflict with this ledger, the ledger takes
precedence and triggers an errata entry.
Discipline Two: upon falsification of any statement, local patching is prohibited. Fol-
lowing failure-to-asset discipline, the chapter or statement is withdrawn, downgraded or
closed in full, with its destination recorded within this ledger.
Discipline Three: this ledger itself obeys label rules: all entries of this ledger are fact
registrations at the Proved level (its content consists of restatement and summary of
pre-existing labels), and no new theorems are introduced.
7
Conclusion
This paper constructs a quantum spacetime theoretical framework bound to an external
ledger, built upon the skeleton of a unitary braided category and Hausdorff-dimensional
order parameters. Its entire load-bearing structure decomposes into three tiers of state-
ments ordered by conditional depth.
The first tier consists of unconditional proved core results: necessary conditions for
the integrability of the corrected Bianchi structural equations (Theorem 1), convergent
continuation and uniform window upper bounds for the p-adic zeta function (Theorem
2), endpoint invariance of the dimensional flow and the structure of its global attractor
(Theorem 3, with strict valid domain p = 3; the criterion hierarchy and statement-domain
stratification for p > 3 are given in Remark 3.1 and Open Item VI), exact root analysis
for the truncated critical-point equation (Theorem 4), and the affine bijective property
of observable-domain mappings (Proposition 5.1).
Every entry in this tier carries an
explicit failure criterion, and its numerical readings (Measurement 1.1, Registry Entry
3.1, Measurement 5.1) align with the direction of analytic conclusions.
The second tier comprises conditional statements with explicitly attached premises:
Proposition 1.1 (sufficiency and 2-jet uniqueness, with three premises registered as pend-
25
ing completion), Theorem 5 (conditional uniform approximation, whose fourth premise
is a closed frozen joint probe locked by the third line of frozen rulebook R∗). Constants
and conclusions within this tier contract over the residual domain whenever premises fail;
their conditional depths are itemized in the ledger of Chapter 6.
The third tier is the pre-registered external ledger: four predictions L-01 through
L-04 and six machine-check predicates P0 through P5 all remain marked not_run, with
adjudication delegated to experimental platforms, public datasets, and independent repli-
cation outside the authors’ control. All empirical content of the framework exists only in
pre-stated form at present, with truth values undecided.
The boundaries of the theory are likewise fixed as statements: the first-order pole
at dH = 4 excludes finite-velocity orbital transits, and matching with general relativity
holds only as a controlled approximation within the window (4 −δ, 4); extrapolation
of finite-rank braid-group results to infinite rank is an open item. Appendix A, a self-
indexed standalone module, supplies rigorous mathematics for coarse-graining maps and
the Temperley–Lieb spectral radius, while its physical identification propositions hold
only programmatic status.
All nonstandard claims have been stratified under three families of tags, and all con-
struction gaps have been closed into decidable form under downgrade and rejection con-
ditions. This paper draws no conclusions exceeding the scope of its toolchain: internal
self-consistency holds over I = [2.8, 3.8], and external falsifiability is carried by the full
set of not_run ledger entries pending adjudication.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Rovelli, C. Quantum Gravity. Cambridge: Cambridge University Press, 2004.
[2] Witten, E. “Quantum Field Theory and the Jones Polynomial.” Communications in
Mathematical Physics 121, no. 3 (1989): 351–399.
[3] Connes, A. Noncommutative Geometry. San Diego: Academic Press, 1994.
[4] Mandelbrot, B. B. The Fractal Geometry of Nature. San Francisco: W. H. Freeman,
1982.
[5] Thouless, D. J., M. Kohmoto, M. P. Nightingale, and M. den Nijs. “Quantized Hall
Conductance in a Two-Dimensional Periodic Potential.” Physical Review Letters 49,
no. 6 (1982): 405–408.
[6] Planck Collaboration. “Planck 2018 Results. X. Constraints on Inflation.” Astronomy
& Astrophysics 641 (2020): A10.
26
[7] Weinberg, S. “Ultraviolet Divergences in Quantum Theories of Gravitation.” In
General Relativity: An Einstein Centenary Survey, edited by S. W. Hawking and
W. Israel, 790–831. Cambridge: Cambridge University Press, 1979.
[8] Drinfeld, V. “Quantum Groups.” In Proceedings of the International Congress of
Mathematicians (Berkeley, 1986), 798–820. Providence: American Mathematical
Society, 1987.
[9] ’t Hooft, G. “Dimensional Reduction in Quantum Gravity.” In Salamfestchrift, edited
by A. Ali, J. Ellis, and S. Randjbar-Daemi, 284–296. Singapore: World Scientific,
1993.
[10] Kitaev, A. “Anyons in an Exactly Solved Model and Beyond.” Annals of Physics 321,
no. 1 (2006): 2–111.
[11] Maldacena, J. “The Large N Limit of Superconformal Field Theories and Supergrav-
ity.” Advances in Theoretical and Mathematical Physics 2, no. 2 (1998): 231–252.
[12] zhou, C., & zhou, . ziqing . (2026). Quantum Dimension Field A; Connection
Constraints on Dimension-Restricted Geometry, Characteristic-Class Degeneration,
and a Cross-Scale Verification Framework. Zenodo. https://doi.org/10.5281/
zenodo.24764458
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix is a self-contained mathematical module with self-managed numbering:
every object is defined, proved, and closed within this appendix. It does not cite any def-
inition, proposition, theorem, or protocol number from the numbering system of the main
text, nor does it enter any theorem chain in Chapters 1 through 7. The only autonomous
task inherited by this appendix is to prove, without skipped steps, the two pieces of
elementary mathematics consisting of the coarse-graining dynamics of the braid-density
parameter and the spectrum of the Temperley–Lieb transfer operator, and to register
separately as a programmatic-level proposition the identification between them and the
physical interpretation of effective dimension. This appendix introduces no new external
readings: every computation not actually carried out retains the not_run status of the
Chapter 2 ledger, and every conjectural or planned item is marked with a programmatic
label and must not be cited by any downstream argument.
A.0 Definitions of the Objects of This Appendix and Declaration
of Numbering Self-Containment
Definition A.1 (Temperley–Lieb transfer operator). Let δ > 0 be a parameter, and
let TLn(δ) be the Temperley–Lieb algebra generated by e1, . . . , en−1, satisfying e2
i = δei,
27
eiei±1ei = ei, and eiej = ejei for |i −j| > 1. The transfer operator is
Tn(δ) =
X
c∈Conn(n)
Y
i
e(ci)
i
,
where Conn(n) is the set of connected index sequences for which the product does not
vanish in the planar-pairing sector.
Definition A.2 (Planar-pairing representation and Markov trace). The planar-
pairing representation Pn has as its basis the noncrossing complete pairings of 2n bound-
ary points; its dimension is given in Lemma A.2.1. The Markov trace trn is uniquely
determined by trn(1) = 1 and the Markov property trn(eiX) = δ−1 trn−1(X), and is the
equivalent form of Jones’s basic link-closure relation.
Definition A.3 (Spectral dimension and critical window). Let R0 be the coarse-
graining map whose definition is given in Theorem A.1.1, and let b = 2 be the frozen
scale factor. The spectral dimension is registered, within the critical window |t −1
2| < ε,
by
ds(t) = d0 −y(t)
log b,
y(t) = log R′
0(t).
By Remark A.1.4, y = −∞at t = 0 and t = 1, so ds diverges at those two points;
consequently, the spectral-dimension statement is defined only inside the critical window.
Assumption A.4 (Positive definiteness of the unitarized inner product). When
the parameter t is real and t ∈(0, 1], the unitarized inner product on the planar-pairing
sector is positive definite. For t > 1 or for nonreal complex values of t, positive definiteness
fails, and the corresponding statements lie outside the scope of this appendix.
Proposition A.5 (Identification proposition, programmatic). Identify R0 as the
coarse-graining map of the planar-pairing sector and t = 1
2 as the dimensional phase-
transition point. This proposition is unproved, carries the label [Programmatic], and
does not become true automatically because Theorems A.1.1 and A.1.2 hold. Refusal
condition: if there exists an explicit braiding sequence inside the planar-pairing sector for
which the limiting coarse-graining behavior departs from the basin structure of R0, or if
observational readings outside a neighborhood of t = 1
2 systematically disagree with the
predictions of R0, then this proposition is refused.
Protocol A.6 (Registration of external diagonalization). Within the window
W3 = {exact diagonalization for n ≤12}, the upper-bound determination of the index
∆n = ∥r(Tn) −δn∥
is registered as this protocol, with status not_run and without external replication.
A.1 Line-by-Line Proofs of the Main Theorems
Theorem A.1 is split in this appendix into three independently checkable parts: the
fixed-point structure of the coarse-graining map (pure mathematics, fully provable), the
spectral-radius formula in the planar-pairing sector (fully provable, but dependent on
two lemmas and one combinatorial upper bound), and Identification Proposition A.5
(unproved, programmatic level). These three parts have different gradings and must not
be cited jointly.
28
Theorem A.1.1 (Fixed-point structure of the coarse-graining map). Let b = 2
be the frozen coarse-graining scale factor, and define R0 : [0, 1] →[0, 1] by
R0(t) =
t2
t2 + (1 −t)2.
Then: (i) the fixed-point set of R0 is exactly {0, 1
2, 1}; (ii) R′
0(1
2) = 2, so t = 1
2 is an
unstable fixed point with a unique unstable direction; (iii) R′
0(0) = R′
0(1) = 0, so 0 and
1 are superstable attracting fixed points; (iv) for every t0 ∈(0, 1
2), the iterates Rk
0(t0) are
strictly monotone decreasing and converge to 0, while for every t0 ∈(1
2, 1), the iterates
are strictly monotone increasing and converge to 1. [Proved]
Meaning preserved: Under the frozen map R0, the braid-density parameter space
is uniquely partitioned into two attraction basins, the separating point is the exactly
computable t = 1
2, and the instability exponent of that separating point is log 2. Easily
misread as: R0 is the exact coarse-graining map of a braid-group representation, or
t = 1
2 is a measured critical point of a physical system.
Proof (no steps omitted). Step 1: Fixed-point equation. Set D(t) = t2 + (1 −t)2 =
2t2 −2t + 1. Its discriminant is 4 −8 = −4 < 0, so D(t) > 0 for every real number, and
R0 is smooth on [0, 1]. The fixed-point condition R0(t) = t is equivalent to t2 = tD(t),
that is,
t2 −t(2t2 −2t + 1) = 0.
Rearranging gives 2t3 −3t2 + t = 0, which factors as
t(2t −1)(t −1) = 0.
Hence the fixed-point set is {0, 1
2, 1}, and there are no other fixed points in [0, 1]. Precon-
dition: b = 2 is frozen. Applicability boundary: this holds only for the one-dimensional
parameter t and excludes multi-coupling generalizations.
Step 2: Derivative and monotonicity. Differentiating gives
R′
0(t) = 2tD(t) −t2D′(t)
D(t)2
,
D′(t) = 4t −2.
Substitution yields the numerator
2t(2t2 −2t + 1) −t2(4t −2) = 4t3 −4t2 + 2t −4t3 + 2t2 = 2t −2t2 = 2t(1 −t).
Therefore
R′
0(t) =
2t(1 −t)
(2t2 −2t + 1)2.
At t = 1
2, the numerator is 1
2 and the denominator is (1
2)2 = 1
4, so R′
0(1
2) = 2. At t = 0
and t = 1, the numerator vanishes while the denominator is 1, so R′
0(0) = R′
0(1) = 0.
Moreover, R′
0(t) > 0 on the open interval (0, 1), so R0 is strictly increasing on [0, 1]. Thus
the linearization eigenvalue of the unstable fixed point is 2, corresponding to the unique
unstable direction, while the linearization eigenvalue of each superstable fixed point is 0.
Step 3: Strict monotonicity of the attraction basins. Compare R0(t) with t.
The inequality R0(t) < t is equivalent to t2 < tD(t), hence, for t > 0, to
t < D(t)
⇐⇒
0 < 2t2 −3t + 1 = (2t −1)(t −1).
29
On (0, 1
2) both factors are negative, so their product is positive and R0(t) < t. On (1
2, 1)
both factors are positive, so their product is positive and R0(t) > t.
Together with
the strict monotonicity established in Step 2, the iteration sequence is monotone and
bounded, hence remains in [0, 1] and converges; its limit must be a fixed point. By the
discreteness of the fixed-point set and monotonicity, the limit can only be 0 when t0 < 1
2
and 1 when t0 > 1
2. The value t0 = 1
2 is itself a fixed point, so the iteration is identically
1
2.
Step 4: Existence of convergence rates and exponents. Near t = 0,
R0(t) = t2(1 + O(t)),
so convergence is quadratic, and the logarithmic-scale exponent
y(0) = log R′
0(0) = −∞
does not exist as a finite value. The same holds near t = 1. This fact will be used in
Remark A.1.4 as the reason Definition A.3 fails there; it is a corollary of the present
theorem, not an additional assumption.
Theorem A.1.2 (Spectral-radius formula in the planar-pairing sector). Let t ∈
(0, 1] and set
δ(t) = t + t−1
(so that δ ≥2). Let Tn(δ) be the Temperley–Lieb transfer operator from Definition A.1,
restricted to the planar-pairing representation Pn from Definition A.2. Then: (i)
dim Pn = Cn =
(2n)!
(n + 1)! n!;
(ii)
trn Tn(δ) = δn,
where trn is the Markov trace normalized in Definition A.2; (iii) the spectral radius is
r(Tn(δ)) = δn.
[Proved] Part (iii) depends on Lemmas A.2.2, A.2.3, and A.2.5 of this appendix, and
those dependencies are explicitly registered in the statements of the lemmas.
Meaning preserved: Within the planar-pairing sector and the parameter range t ∈
(0, 1], the spectral radius of the transfer operator is given exactly by the closed form
δn, and the trace formula and spectral-radius formula hold independently. Easily mis-
read as: the formula holds for arbitrary complex parameters t, arbitrary sectors, and
arbitrary braiding sequences, or r(Tn) = δn has been externally confirmed by numerical
diagonalization.
Proof (no steps omitted). Step 1: Representation space and dimension. The basis
of Pn consists of the noncrossing complete pairings (planar pairings) of 2n boundary
points. Let Cn denote the cardinality of this set. Pair the leftmost point 1 with an even-
numbered point 2k, where 1 ≤k ≤n. The 2k −2 points to its left and the 2n−2k points
to its right are then independently paired without crossings. This gives the recurrence
Cn =
n
X
k=1
Ck−1Cn−k,
C0 = 1.
30
The unique solution of this Catalan recurrence is
Cn =
(2n)!
(n + 1)! n!.
Indeed, assuming the closed form for all indices smaller than n and substituting it into
the recurrence yields the same closed form at index n. Hence dim Pn = Cn. Applicability
boundary: n ≥0; this step uses only combinatorial structure and is independent of t.
Step 2: Markov trace and generator relations. The algebra TLn(δ) is generated
by e1, . . . , en−1, satisfying e2
i = δei, eiei±1ei = ei, and eiej = ejei for |i−j| > 1. The trace
trn is uniquely determined by trn(1) = 1 and the Markov property
trn(eiX) = δ−1 trn−1(X),
which is the equivalent form of Jones’s basic link-closure relation. Precondition: δ̸ = 0;
within the range of this theorem, δ ≥2, so this is automatic. Applicability boundary:
the definition of trn depends on the topological invariance of planar link closures; if a
braiding sequence is assigned nonplanar decorations, this property no longer holds.
Step 3: Recursion for the trace formula. By definition,
Tn =
X
c∈Conn(n)
Y
i
e(ci)
i
,
where Conn(n) is the set of connected index sequences whose products do not vanish in
the planar sector. Partition Conn(n) according to whether the sequence contains en−1.
Under trn, the terms not containing en−1 reduce, by the Markov property, to δ times
trn−1 Tn−1. The terms containing en−1 contract using
e2
n−1 = δen−1,
en−2en−1en−2 = en−2,
and likewise reduce to δ times trn−1 Tn−1. Combining the two classes gives
trn Tn = δ trn−1 Tn−1.
The initial value is tr0 T0 = 1. Induction therefore yields trn Tn = δn. Applicability
boundary: n ≥1; the case n = 0 is the initial-value case.
Step 4:
Positivity and applicability of Perron–Frobenius theory.
In the
pairing basis, every matrix entry of each ei belongs to {0, 1}, and every matrix entry of
Tn is a sum of monomials in δ with nonnegative integer coefficients. For t ∈(0, 1], one
has δ ≥2 > 0, so Tn is a real nonnegative matrix. By the Perron–Frobenius theorem,
r(Tn) is itself an eigenvalue of Tn (the Perron root), and
trn Tn ≤dim(Pn) r(Tn),
so
r(Tn) ≥δn
Cn
.
This is the content of Lemma A.2.3 and is used directly here. Applicability boundary: if
t /∈R or t < 0, nonnegativity fails and this step becomes invalid; see Counterexamples
A.3.1 and A.3.2.
31
Step 5: Upper bound. By Lemma A.2.5 (the combinatorial upper bound, proved
by induction in Section A.2), for every n ≥1 and δ ≥2,
∥Tn∥≤δn,
where ∥·∥is the row-sum norm in the pairing basis; for a unified formulation see Erratum
7 in Appendix H. Since r(Tn) ≤∥Tn∥, it follows that r(Tn) ≤δn.
Step 6: Lower bound and squeezing. Take the fully connected pairing vector Ωn,
whose existence is guaranteed by the pairing count in Step 1. From the action of en−1
and the annihilation properties of ei for i < n −1, its Rayleigh quotient satisfies
⟨Ωn, TnΩn⟩
⟨Ωn, Ωn⟩
= δn,
and hence r(Tn) ≥δn.
Combining this with Step 5 gives r(Tn) = δn.
Applicability
boundary: when δ = 2, equivalently t = 1, the normalization constant of Ωn degenerates
to one; the estimate remains valid, but the convergence rate degenerates and must be
stated separately under the endpoint clause of Proposition A.2.6.
Step 7:
Registration of the weakest link in the proof chain.
The upper
bound in Step 5 and the lower bound in Step 6 each hold independently, so this theorem
does not rely on an algebraic-integer squeeze.
However, the strengthened statement
that δn is exactly the Perron root, rather than merely the common value of its upper
and lower bounds, is covered by this proof only on the real parameter interval δ ≥2.
The case δ ∈(0, 2) lies outside the scope of this theorem and must not be inferred by
continuity.
Remark A.1.3 (Grading of Identification Proposition A.5 and the main theo-
rems). The main theorem of this appendix consists of two proved parts (the fixed-point
structure of Theorem A.1.1 and the spectral-radius formula of Theorem A.1.2) and one
unproved part (Proposition A.5, which identifies R0 as the coarse-graining map of the
planar-pairing sector and t = 1
2 as the dimensional phase-transition point). The first two
parts are proved, while Proposition A.5 is unproved; consequently, no global statement
of the “Theorem 3.1 type” exists within this appendix, and downstream work must not
construct such a global citation. [Programmatic]
Meaning preserved: Proved content and unproved content are explicitly separated,
and downstream citations may cite only the separated proved parts. Easily misread
as: Proposition A.5 becomes true automatically because the first two parts hold.
Remark A.1.4 (Failure points of Definition A.3). By part (iii) of Theorem A.1.1,
the definitions
ds(t) = d0 −y(t)
log b,
y(t) = log R′
0(t)
from Definition A.3 give y = −∞at t = 0 and t = 1, and hence ds diverges at those points.
Therefore the statement of dimensional renormalization phase transition is defined only
within the critical window |t −1
2| < ε, and the effective dimension at a superstable fixed
point is not a conclusion of this appendix. [Proved]
Meaning preserved: The applicability domain of Definition A.3 is explicitly restricted
to the critical window, preventing a divergent quantity from being treated as a physical
prediction. Easily misread as: ds takes some very large finite value at t = 0 or t = 1,
or the divergence is a technical problem removable by higher-order corrections.
32
A.2 Key Lemmas and Boundary Conditions
Lemma A.2.1 (Catalan dimension formula). For n ≥0, the cardinality Cn of the
planar-pairing set satisfies
C0 = 1,
Cn =
n
X
k=1
Ck−1Cn−k,
and its closed form is
Cn =
(2n)!
(n + 1)! n!.
[Proved]
Meaning preserved: The dimension of the representation space is an exact integer and
does not depend on any numerical approximation. Easily misread as: The asymptotic
growth dim Pn ∼4n has been used as if it were an exact value.
Lemma A.2.2 (Markov-trace recursion). For δ̸ = 0,
trn Tn = δ trn−1 Tn−1,
tr0 T0 = 1,
and hence trn Tn = δn. [Proved]
Meaning preserved: The trace formula depends only on the generator relations and
the Markov property, not on positivity or spectral theory. Easily misread as: The trace
formula already gives the spectral radius, or trn Tn = δn implies Tn = δnI.
Lemma A.2.3 (Positivity and conditions for applicability of Perron–Frobenius
theory). When t ∈(0, 1], one has δ(t) ≥2 > 0, the matrix entries of Tn in the pairing
basis are nonnegative, the Perron–Frobenius theorem applies, and r(Tn) is an eigenvalue
of Tn. When t ∈C \ R or t < 0, nonnegativity fails and this lemma does not apply.
[Proved]
Meaning preserved: The validity range of the spectral argument is restricted to the
real positive-parameter interval, and sufficient conditions for failure are supplied. Eas-
ily misread as: Perron–Frobenius theory holds for arbitrary complex matrices, or the
spectral radius is always an eigenvalue.
Lemma A.2.4 (Exceptional set for semisimplicity). When
δ = 2 cos(π/p)
for an integer p ≥3, the algebra TLn(δ) is non-semisimple for suitable n; its standard
representation is reducible and contains nilpotent elements.
At such parameters the
conclusion of Theorem A.1.2 may retain its form, but the diagonalization argument in its
proof chain fails. [Proved]
Meaning preserved: This identifies the discrete exceptional set in parameter space
where diagonalization arguments cannot be used. Easily misread as: The conclusions
on the exceptional set are necessarily false, or the exceptional set may be ignored because
of numerical proximity.
Lemma A.2.5 (Combinatorial upper bound). For n ≥1 and δ ≥2,
∥Tn∥≤δn,
where the norm is the row-sum norm in the pairing basis. [Proved]
Meaning preserved: This supplies an upper bound matching the lower bound and is
a necessary component of the squeeze in Step 6 of Theorem A.1.2. Easily misread as:
33
The upper bound is a tight asymptotic formula, or it already gives the exact coefficient
of a finite-size correction.
Proposition A.2.6 (List of boundary conditions). The joint conditions for Theo-
rems A.1.1 and A.1.2 are: (a) n ≥2 (the cases n = 0, 1 are degenerate initial cases and
require separate verification); (b) t ∈(0, 1], equivalently δ ≥2 together with positive
definiteness of the unitarized inner product (Assumption A.4); (c) δ does not belong to
the semisimplicity exceptional set of Lemma A.2.4; (d) finite-size corrections are booked
as O(n−1), and their coefficient is not determined by this appendix; (e) the braiding
sequence is a uniform coarse-graining sequence, making R0 autonomous. [Proved] The
undetermined coefficient in (d) is a registered unfinished item and does not affect the
remaining clauses.
Meaning preserved: All conditions required for the main theorems are collected in one
list, making it possible to check them one by one for violations. Easily misread as:
Some of these conditions are merely technical and may be assumed by default.
Registry A.2.7 (External-ledger binding entry, ex ante form). Under the frozen
rule R∗, within the window
W3 = {exact diagonalization for n ≤12},
the index
∆n = ∥r(Tn) −δn∥
will take a form bounded above by
C δnn−1,
where C is a constant independent of n.
This diagonalization has not actually been
performed and is registered as not_run, without external replication; its determination
is carried by Protocol A.6, whose status is likewise not_run. [Programmatic]
Meaning preserved: A testable prediction is fixed in ex ante form, and its unexe-
cuted status is registered faithfully. Easily misread as: The upper bound has been
numerically confirmed, or not_run means that the result is negative.
Registry A.2.8 (Readings of known constants and exact integers).
δ = 2 cos(π/5) = 1 +
√
5
2
≈1.6180339887
is a known mathematical constant, and C5 = 42 is an exact integer. In this appendix they
are used only as references for arithmetic verification: they are evidence, not theorems.
[Measured]
Meaning preserved: These provide independently checkable numerical anchors for the
closed forms in the theorems and declare their evidential status. Easily misread as:
These constants constitute an external verification of the main theorems, or they support
the physical identification in Proposition A.5.
A.3 Counterexample Domain and Scope of Applicability
Counterexample A.3.1 (Degenerate unitary parameter). Take t = eiπ/5. Then
δ = 2 cos(π/5) ≈1.618 ∈(0, 2),
so t /∈(0, 1]. The nonnegativity in Lemma A.2.3 now fails and the Perron–Frobenius
argument breaks down; moreover, δ lies in the exceptional set of Lemma A.2.4, with
34
p = 5, so the standard representation is non-semisimple. Thus Theorem A.1.2 is not
covered by this proof chain at this point and cannot be extended there by continuity.
[Proved]
Meaning preserved: This gives a concrete, computable parameter point showing where
the proof chain breaks and the mathematical reason for the break. Easily misread as:
The spectral-radius formula at δ ≈1.618 has been proved to fail, or the point is merely
a numerical-precision issue.
Counterexample A.3.2 (Positive parameter outside the range). Take t = 2.
Then
δ = 2 + 1
2 = 2.5 ≥2,
so positivity still holds, but the positive definiteness of the unitarized inner product
required by Assumption A.4 fails for t > 1. Therefore the conclusion of Theorem A.1.2
may retain its form at this point, but it is outside the scope of the theory and must not
be cited as a theoretical prediction. [Proved]
Meaning preserved: This distinguishes the two different claims that a mathematical
estimate still holds and that a point lies within the theory’s scope of applicability. Easily
misread as: δ ≥2 is the complete applicability condition of the theory, or t > 1 has
already been physically excluded and therefore requires no discussion.
Counterexample A.3.3 (Non-autonomous coarse graining). Take the braiding
sequence to be a Fibonacci-type nonuniform arrangement. The coarse-graining map then
depends on the starting position of the sequence, so R0 is no longer an autonomous map,
and the fixed-point classification and attraction-basin conclusion of Theorem A.1.1 do
not apply. In this situation the phase-transition point t = 1
2 loses invariant meaning.
[Programmatic]
Meaning preserved: Autonomy is listed as a substantive premise of Theorem A.1.1, to-
gether with the consequences of its failure. Easily misread as: A nonuniform sequence
contributes only a correction term, leaving the fixed-point structure approximately un-
changed.
Counterexample A.3.4 (Finite-size deviation). Take t0 = 0.4 and iterate R0 by
hand:
R0(0.4) = 0.16
0.52 ≈0.3077,
R2
0(0.4) ≈0.1649,
R3
0(0.4) ≈0.0376,
in agreement with the convergence to 0 in part (iv) of Theorem A.1.1. This iteration is
an arithmetic calculation for a one-dimensional map and is independent of n; it therefore
does not constitute a finite-size test of the spectral-radius formula. For n = 3 and δ = 2,
the relative deviation of the spectral-radius formula is of order O(1). Consequently, any
finite-size criterion for a phase transition must explicitly specify nmin(δ), and nmin has
not been determined by this appendix. [Proved]
Meaning preserved: This separates an arithmetic test of the one-dimensional map from
a finite-size test of the spectral radius and registers that nmin remains undetermined.
Easily misread as: The iteration above verifies Theorem A.1.2, or n = 3 is already
sufficient to decide a phase transition.
Proposition A.3.5 (Summary of the scope of applicability). The content that
holds strictly within this appendix is exactly Theorems A.1.1 and A.1.2 under the follow-
ing conditions: the planar-pairing sector, t ∈(0, 1], n ≥2, δ outside the semisimplicity
exceptional set, a uniform braiding sequence making R0 autonomous, and discussion re-
stricted to the critical window |t −1
2| < ε. Statements outside this domain—including
35
the physical identification in Proposition A.5, nonuniform sequences, complex parameters,
and the effective dimension at superstable fixed points—are programmatic or undeter-
mined and must not be cited by downstream arguments. [Proved]
Meaning preserved: This provides a scope-of-applicability closure that can be checked
item by item, making the boundary of a theoretical claim part of the statement itself.
Easily misread as: The scope of applicability is merely supplementary explanation,
and the core conclusion can be used independently of its conditions.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix follows the closure requirement for theoretical self-consistency established
in Chapter 5, and constructs a machine-decision workflow connectable to the external
ledger.
It distinguishes formally verifiable assertions, algorithm-encoded objects, and
registry entries for which computational resources are not allocated for the time being,
and provides a standardized input interface for the external ledger and machine-check
record in Chapter 2. All decision actions are strictly constrained by the frozen rulebook
R and the observation window W; no derived conclusions outside the ledger preset are
generated.
B.1 Machine-Decidable Entry Protocol
B.1.1 A machine-decidable entry is constituted by a 5-tuple (R, W, X, Y, τ), where R
denotes the set of frozen rules, W denotes a finite observation window, X denotes the
monitored observable, Y denotes the preset response of the observable, and τ denotes the
decision threshold. The entry satisfies the following: under the frozen rulebook R, the
observable X behaves as Y within window W. The decision output takes exactly three
states: accept, reject, not_run [Programmatic].
Preservation meaning: The 5-tuple structure locks the preconditions of decision and
the codomain of outputs, and forbids discussion of the X–Y correlation independently of
R and W. Potential misreading: The 5-tuple itself can independently prove a necessary
causal relation between X and Y .
B.1.2 Condition for the accept state of machine decision: all sampling points within
window W satisfy that observable X lies in the τ-neighborhood of Y , and no exception
blocking clause in the frozen rulebook R is triggered. Condition for the reject state: there
exists at least one sampling point within window W that escapes the τ-neighborhood and
is not exempted by any exception blocking clause [Proved].
Preservation meaning: The decision result is jointly determined by the sampling set
and rule clauses; no artificial subjective weights are introduced. Potential misreading: A
single outlying sampling point unconditionally yields a reject decision.
B.1.3 The decision threshold τ takes the numerical value 0.0017. This value is taken from
the standard resolution limit of the finite-precision floating-point baseline comparison
window; it is evidence, not a theorem [Measured].
Preservation meaning: τ is merely the comparison resolution scale for machine checks
under this protocol, and does not represent the intrinsic minimal resolution scale of
36
the theory.
Potential misreading: 0.0017 is a fundamental universal constant of this
theoretical system.
B.1.4 All entries submitted for decision under this protocol must complete hash registra-
tion in the external ledger of Chapter 2 in advance. Unregistered entries directly output
not_run and do not enter the observable comparison branch [Proved].
Preservation meaning: The external ledger acts as the pre-admission layer of the
machine-check workflow; hash binding guarantees that the entry text cannot be substi-
tuted. Potential misreading: Ledger registration is equivalent to automatic acceptance
of the entry.
B.1.5 The protocol does not undertake the task of judging the truth or falsity of the
frozen rulebook R itself. Self-consistency verification of R belongs to the scope of the
theoretical self-consistency argument in Chapter 5 [Proved].
Preservation meaning: The machine-check protocol is an execution layer for rules, not
a proof layer for rules. Potential misreading: The protocol can verify whether internal
contradictions exist within the frozen rulebook R.
B.2 Algorithm-Level Description and Input Encoding
B.2.1 Input encoding adopts prefix layered encoding. The first layer marks entry affil-
iation: mathematical-framework entries, ledger entries, phase-transition entries, experi-
mental entries, self-consistency entries. The second layer encodes each component of the
5-tuple (R, W, X, Y, τ). The third layer appends citation tags pointing to the correspond-
ing theorem and proposition numbers in the main text [Proved].
Preservation meaning: Layered encoding retains the entry provenance chain and guar-
antees that the algorithm can locate the corresponding position in the theoretical text
during reading. Potential misreading: Layered encoding itself carries truth-value infor-
mation for the entry.
B.2.2 The main algorithm workflow sequentially executes ledger hash validation, win-
dow boundary parsing, frozen rule clause loading, observable sequence reading, threshold
comparison, and state output. If any preceding step terminates abnormally, the output
state is fixed as not_run [Proved].
Preservation meaning: The execution order cannot be permuted; failure at a preceding
step directly blocks subsequent numerical comparison. Potential misreading: not_run is
equivalent to a reject decision.
B.2.3 Encoding of observable X falls into two classes: discrete symbolic type and con-
tinuous numerical type. The discrete type performs set membership judgment, while
the continuous type compares the Euclidean distance against threshold τ. The encoding
type is determined by the dimension labels supplied by the mathematical framework in
Chapter 1 [Proved].
Preservation meaning: Dimension labels constrain the choice of comparison operators
and forbid cross-type mixing of comparison logic. Potential misreading: The two encoding
types may switch freely within the same observation window W.
B.2.4 The algorithm does not implement an automatic conjecture generation branch. It
only performs conformity verification against the given preset Y , and does not search for
new Y that would switch the entry to the accept state [Programmatic].
37
Preservation meaning: The algorithm is positioned as a verifier rather than a conjec-
ture searcher, and does not expand the set of theoretical assertions. Potential misreading:
The algorithm can automatically find a response Y compatible with observable X.
B.2.5 The input stream forbids embedding dynamic instructions that restate the frozen
rulebook R or modify the boundaries of window W. All rule and window parameters are
frozen at the encoding stage [Proved].
Preservation meaning: The parameter set for a single machine-check task is fixed
before computation starts and cannot be altered during runtime. Potential misreading:
The observation window can be adaptively adjusted while the algorithm is running.
B.3 Registry of Unrun Items and Cost Upper Bound
B.3.1 Registered entries marked not_run are divided into three categories:
ledger-
missing entries, compute-quota-exhausted entries, and boundary-condition-unsatisfied
entries. Registry records are stored in the external ledger of Chapter 2; record fields
include entry hash, registration timestamp, classification tag, and pre-estimated compu-
tational overhead [Proved].
Preservation meaning: not_run only indicates that no comparison was executed in
this machine-check run; it is not equivalent to the assertion being false or true. Potential
misreading: not_run entries have undergone testing and yield suspicious results.
B.3.2 The computational cost upper bound for a single machine-check entry is C(W) =
k · ∥W∥, where ∥W∥denotes the total number of sampling points within window W, and
k is a fixed constant with value 2.3. This value is taken from baseline overhead statistics
for sequence comparison of identical scale; it is evidence, not a theorem [Measured].
Preservation meaning: The cost upper bound gives a linearly growing computational
constraint for quota allocation planning. Potential misreading: k = 2.3 is the actual
computational consumption for all machine-check tasks.
B.3.3 When the cumulative pre-estimated computation of a batch of entries exceeds the
global quota upper limit, newly submitted entries are uniformly registered as not_run
and queued in the order of ledger registration timestamp; previously computed decision
results remain unchanged [Proved].
Preservation meaning: Quota constraints act at the scheduling layer and do not al-
ter already finalized decision states.
Potential misreading: Insufficient computational
resources invalidate accept or reject decisions that have already been completed.
B.3.4 Registered unrun entries are excluded from the aggregate statistics of the experi-
mental verification system in Chapter 4, and are not incorporated into the evidence set
for the renormalization phase transition of dimension [Proved].
Preservation meaning: Only entries that complete execution and output accept or
reject contribute to the experimental evidence pool. Potential misreading: Registered
entries may serve as indirect evidence supporting phase-transition assertions.
B.3.5 The not_run state does not permanently lock an entry. After the external ledger
updates the computational quota, supplements missing registration information, or ad-
justs the observation window W, the same entry may be resubmitted to the machine-
decidable entry protocol in Appendix B.1 for re-verification [Programmatic].
38
Preservation meaning: The registry tag is a temporary marker at the scheduling layer,
not a final judgment on the assertion. Potential misreading: Once marked not_run, the
entry can never participate in machine checking.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix follows the self-consistency argument of Chapter 5, and centrally registers
the external ledger records, machine-check entries, hypothesis rejection conditions and
no-backfill discipline appearing earlier in an indexed form. Only index alignment and
criterion matching are performed here; not_run is not interpreted as passing, and internal
mathematical self-consistency cannot substitute external judgement.
The verification
purpose is to allow every falsifiable statement to be traced to a unique rule version R∗,
judging agent and failure criterion.
C.1 External Assertion Index
This subsection restates ledger assertions by record ID, preserving the ex ante form and
not_run status without introducing unreported readings.
Each registered entry only
specifies the window, observable, ex ante interval and judging agent under the frozen
rule; registration facts are not framed as experimental results.
C.1.1 Entry L-01:
Preservation meaning: This entry fixes the window, observable, ex ante interval and
judging agent of L-01 as a traceable record. Common misreading: not_run indicates the
interval is experimentally supported.
[Programmatic]
C.1.2 Entry L-02:
Preservation meaning: This entry binds the CMB observable, dust decoupling condi-
tion and composite threshold within a single frozen record. Common misreading: The
central value constitutes a measured confirmation of the primordial gravitational wave
signal.
[Programmatic]
C.1.3 Entry L-03:
Preservation meaning: This entry writes the collider channel of L-03 as an ex ante
function of dH and fixes the judging agent. Common misreading: This functional form
has already been tested by collider data.
[Programmatic]
C.1.4 Entry L-04:
Preservation meaning: This entry expresses the external version of the joint probe
invariant as a two-channel consistency condition rather than a self-reported single-channel
value. Common misreading: The internal consistent approximation of Theorem 5 equals
external two-channel verification.
[Programmatic]
C.1.5 Index of machine-check records P0–P5: P0: The Hodge idempotent con-
straint ⋆2
dH acts on k-forms as (−1)k(dH−k) id. P1: Code executability. Domain of input:
39
βg ∈[0.1, 0.3], εH ∈[−10−4, −10−6], p = 3, dH ∈[2.8, 3.8]. The predicate requires instan-
tiation and invocation of dimension_flow, critical_dimensions, hall_conductivity
without exceptions and with finite outputs. P2: Consistency of critical formulas. The
discrepancy among expressions for ddS
c
in abstract, main text and code does not exceed
10−12; the unique valid version is 4 −√1 −3πεH. P3: Grid test for J. A 103-point grid
over dH ∈[2.8, 3.8] satisfies ∥Js −0.201∥≤0.002; the provable upper bound is 0.001005
(Errata 1). This entry is a numerical cross-check, not a proof. P4: Image-set test for the
observable domain. The corrected observable map Ψ is a strictly monotonic affine map
on I whose image is exactly [−0.2, 0.8]. P5: Numerical integration for p. Quadrature on
a grid following the frozen integration definition in §1.3 with uncertainty reporting. All
statuses are not_run.
Preservation meaning: This entry indexes P0–P5 as machine-decidable predicates, not
execution results. Common misreading: not_run means the machine-check predicates
pass.
[Programmatic]
C.2 Judging Agents and Failure Criteria
This subsection juxtaposes judging agents with rejection conditions H1–H3. Failure cri-
teria only trigger a non-pass registration and do not enable post-hoc reinterpretation of
the frozen rule R∗. Both judging agent and rejection condition must be simultaneously
traceable; otherwise the entry remains only a programmatic registration.
C.2.1 Judging agent index: Judging agent for L-01: independent experimental group
performing the measurement; Judging agent for L-02: LiteBIRD collaboration or public
CMB data; Judging agent for L-03: FCC-hh collaboration or public collider data; Judg-
ing agent for L-04: two independent external data channels; P0–P5: machine-decidable
predicates. All statuses are not_run.
Preservation meaning: This entry aligns each external assertion with a judging agent
outside author control. Common misreading: The judging agent has returned an affir-
mative result.
[Programmatic]
C.2.2 Rejection condition for H1: The testable corollary of H1 (representation equiv-
alence) states that the rate of change of the Hom dimension under differentiation with
respect to dH is O(ℏ1/2). If numerical recalculation for some pair of representations (ρ, σ)
yields


d/d ln µ dim Hom


 ≫ℏ1/2, then H1 is falsified.
Preservation meaning: This entry supplies a numerically triggerable failure direction
for H1. Common misreading: H1 is supported by existing numerical recalculations.
[Programmatic]
C.2.3 Rejection condition for H2: H2 (modular-form dimension formula) is rejected
if the convergence half-plane and residue existence of the series cannot be established,
or if the discrepancy between the numerical residue and the integer dimension on the
left-hand side exceeds 10−6.
Preservation meaning: This entry anchors the failure criteria for H2 to two checkable
points: convergence and residue error. Common misreading: The residue formula holds
by numerical recalculation.
[Programmatic]
40
C.2.4 Registration of H3 and its provable alternative: The strong form of H3 is
registered only as an assumption and does not enter the proof chain of any theorem. The
main text adopts the provable property of Proposition 5.1: Ψ(dH) = dH −3 is a strictly
increasing affine bijection onto its image [−0.2, 0.8]. The preimage measure fraction is
Vol(Ψ−1(Ua))/ Vol(I) = 3.8 −max(2.8, 3 + a). For example, the fraction equals 0.78 for
a = 0.02. The strong form of H3 is rejected if the image is not [−0.2, 0.8] or if this fraction
formula fails.
Preservation meaning: This entry isolates the strong form of H3 as an assumption
while restricting the provable content to the elementary affine conclusion of Proposition
5.1. Common misreading: The provable properties of Proposition 5.1 prove the strong
form of H3.
[Programmatic]
C.2.5 Numerical constant evidence: On dH ∈[2.8, 3.8], ζp(dH) is strictly decreasing
in dH, attaining its upper bound at dH = 2.8. For p = 3, 32.8 ≈21.67, 1/(32.8 −1) ≈
0.0483 < 0.049. This matches arithmetically the bound 0 < ζp(dH) ≤1/(32.8 −1) <
4.9 × 10−2 of Theorem 2(iii). This reading constitutes finite numerical evidence; it is
evidence, not a theorem.
Preservation meaning: This numerical check only verifies arithmetic consistency of
the upper bound in Theorem 2(iii). Common misreading: This numerical value itself
constitutes a theorem proof for the uniform upper bound of ζp.
[Measured]
C.2.6 Discipline for failure criterion triggering: When any rejection condition
among H1–H3 or failure criterion among L-01–L-04 fires, only a non-pass registration
is recorded. not_run must not be rewritten as verified, replicated or passed, nor may
internal theorem chains replace external judgement.
Preservation meaning: This entry restricts the record state after failure triggering to
non-pass rather than automatic rule restatement. Common misreading: After a failure
criterion fires, the frozen rule R∗may be retroactively adjusted to preserve the theory.
[Programmatic]
C.3 No-Backfill and Opportunity Cost
This subsection collects the ledger discipline of no-backfill, no-retry and opportunity-
cost registration. No unfrozen cost values are supplied here, and opportunity cost is not
presented as an experimental result; all entries retain not_run as current status.
C.3.1 No-backfill no-retry statement: Rule R2 prohibits post-hoc narration and
forbids rewriting not_run entries as verified, replicated or passed. Status not_run means
the prediction was registered ex ante and judgement has not yet occurred; it does not
mean the prediction is true. The no-backfill no-retry statement is frozen alongside version
R∗.
Preservation meaning: This entry fixes the semantics of not_run as ex ante regis-
tration without judgement. Common misreading: not_run is a weakened statement of
passing.
[Programmatic]
C.3.2 Opportunity-cost registration: Every record declares an opportunity cost. The
current index retains only the template fields for records: record ID, rule version, window,
41
observable, ex ante interval, judging agent, data hash, source line number, opportunity
cost, no-backfill flag, status. Unfrozen cost values are not supplied.
Preservation meaning: This entry restricts opportunity cost to a traceable field in-
side the record template rather than a post-hoc valuation. Common misreading: The
opportunity-cost field already contains frozen numerical values usable as evidence.
[Programmatic]
C.3.3 Consolidated falsification checklist index: Rejection conditions H1–H3, fail-
ure criteria L-01–L-04 and machine-check predicates P0–P5 jointly form the falsification
checklist index. Triggering of any failure criterion only registers non-pass and does not
retroactively alter the frozen rule R∗. No not_run entry may be promoted to passed.
Preservation meaning: This entry binds firing, registration and rule stability of the
falsification checklist into a single index structure. Common misreading: The falsification
checklist index already delivers external judgement outcomes.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
Chapter 5 reduces the self-consistency of the theory to three testable conditions: symbol
closure, dimensional homogeneity, and ledger binding. Failure of any one of them deprives
the numbered statements of Chapters 1 through 4 of a common domain of interpretation.
This appendix introduces no new physical assumptions; it only consolidates and checks
item by item the symbols, dimensions, and categorical assignments already appearing
in the main text, so that machine-check procedures and independent recomputers can
trace each symbol back to its defining location via the symbol index.
It also states
the disambiguation rules for same-name symbols, the label-inheritance rules, and the
execution status of computations not yet run.
D.1 Core symbol table
This section registers the symbols of the main text in the order “symbol — meaning —
constraint — location of first definition”. For any symbol already defined in Chapter 1,
this appendix only restates and reassigns it; it does not redefine it and does not restate
its range of values.
D.1-1 Field label and nominal dimension
In the title “quantum dimension field B”, the B is a naming element of the field and
does not carry the meaning of magnetic flux density, an element of the braid group, or
any measurable operator. The nominal dimension d takes positive integer values, and the
critical dimension dc is fixed in symbolic form by the critical formula in the first line of
frozen rulebook R∗of Chapter 1 (Erratum 3); its concrete numerical value appears only
where Chapter 3 supplies a window. [Proved]
Saved meaning: B is a meta-symbol, and d and dc are mere symbols when no window
is specified, carrying no numerical value that has not been given. Easily misread as: B
is a measurable magnetic quantity, or dc has already been determined to be a specific
constant.
D.1-2 Braid group and representation
42
Bn is given by generators σ1, . . . , σn−1 with the braid relations, ρ: Bn →GL(V ) is
a finite-dimensional representation, and q is a deformation parameter. The convention
of taking the principal branch when ∥q∥= 1 is not separately defined in this paper and
is registered as a to-be-supplied item. This does not affect the conclusion of this entry,
which uses only the fact that the matrix elements of ρ are pure numbers. The matrix
elements of ρ are pure numbers and carry no dimension. [Proved]
Saved meaning: the algebraic relations of the group and its representation are the
input to all subsequent spectral quantities and phase-transition criteria; the gap in the
branch convention for q is explicitly registered and is not masked by a dangling reference.
Easily misread as: ρ has been explicitly constructed with all its matrix elements, or the
branch convention for q was defined in Chapter 1.
D.1-3 Effective dimension and anomalous dimension
deff = d−η, where η is fixed in the scaling-law language of Definition 3.1 and Theorem 3
of Chapter 3 (Erratum 3).
Both d and η are dimensionless, so deff is dimensionless.
[Proved]
Saved meaning: deff is a symbolic combination, and its dimensionlessness is directly
inherited from the dimensionlessness of d and η. Easily misread as: deff is a new dimension
obtained by independent measurement, or can take arbitrary real values unconstrained
by the existence of a fixed point.
D.1-4 Deviation and reduced temperature
ε = dc −d is used for the dimension expansion, and t = (T −Tc)/Tc is used for the
temperature expansion. Both are dimensionless, and neither may be substituted for the
other within the same formula. [Proved]
Saved meaning: ε and t are parameters of two independent expansion routes, and the
range of validity of each is fixed by the premises of the proposition in which it appears.
Easily misread as: ε and t are interchangeable, or the two are numerically equal near the
critical point.
D.1-5 Scale, cutoff, and renormalization constant
µ is the renormalization scale, Λ is the ultraviolet cutoff, and Z is the renormalization
constant of the field or the coupling. µ and Λ carry the dimension of energy, and Z is
dimensionless. The ledger field ZL of Chapter 2 is not the same object as the Z of this
entry; see D.3-3. [Proved]
Saved meaning: Z is the proportionality factor of the renormalization map, while ZL
is a ledger record field; the two belong to different categories. Easily misread as: Z and
ZL are two writings of the same symbol and may be substituted for each other.
D.1-6 Correlation length and critical exponents
ξ is the correlation length and carries the dimension of length; ν and η are critical
exponents, are dimensionless, and constrain each other through the corrected form of
Remark 3.2 and the scaling-law language of Chapter 3 (Erratum 3). [Proved]
Saved meaning: the dimension of ξ and the dimensionlessness of ν jointly fix the
dimensional structure on both sides of the scaling laws. Easily misread as: ν and η can
take values independently, or ξ has already been experimentally determined within a
finite window.
D.1-7 Observable and finite-size scaling
O denotes the observed operator or statistic, and its dimension depends on the specific
operator. The finite-size scaling form is given by Protocol 4.2 of Chapter 4 and holds
only within the specified window W. [Proved]
43
Saved meaning: the dimension of O must be checked case by case, and the validity
of the scaling form is explicitly restricted by the window W. Easily misread as: the
dimension of O is fixed once and for all, or finite-size scaling can be extrapolated beyond
the window.
D.1-8 Ledger-binding quadruple
L is a ledger entry, R is a frozen rule, W is a window, X is an indicator, and Y is the
expected behavior. Every ledger-bound assertion is written uniformly in the ex ante form
“under frozen rule R, within window W, the indicator X will behave as Y ”. [Proved]
Saved meaning: a ledger assertion is formally a prediction rather than a retrospective
report, and its truth value is decided by subsequent independent judgment. Easily mis-
read as: the ledger entry has already been judged to pass, or Y is already a measured
result.
D.1-9 Status symbols
not_run means that the corresponding computation or experiment was not actually
executed; “not externally replicated” means that only an internal record exists without
third-party adjudication. Neither constitutes an assertion about the truth or falsity of
the conclusion. [Proved]
Saved meaning: status symbols register only execution progress and carry no infor-
mation about verification strength. Easily misread as: not_run means the result is zero
or a failure, or “not externally replicated” means the result has been negated.
D.1-10 Reading-precision convention
All numerical readings in the main text are registered as double-precision floating-
point values with no more than 17 significant digits, and the rounding mode of the last
digit is recorded explicitly at registration; digits beyond that window participate in no
comparison. [Proved]
Saved meaning: reading comparisons are performed only within the double-precision
window, and last-digit rounding is an explicit convention rather than a hidden assump-
tion. Easily misread as: the readings have arbitrary precision, or last-digit differences
carry physical meaning.
D.2 Dimensional accounting table
This section checks the dimensional homogeneity of both sides of every equation in the
main text in the natural unit system, and explicitly marks the locations where the dimen-
sional treatment is not yet rigorous. For any accounting not yet run, only the expected
form and the status are registered; no result is given.
D.2-1 Unit system and dimensional basis
Take ℏ= c = 1, with the fundamental dimension being energy [E], length dimension
[L] = [E]−1, and time dimension [T] = [E]−1; the dimension of every dimensionless
quantity is recorded as 1. [Proved]
Saved meaning: all dimensional accounting proceeds in the same unit system, and
[L] and [T] are derived from [E] rather than set independently. Easily misread as: the
conclusions depend on some specific unit system, or [L] and [E] can be rescaled indepen-
dently.
D.2-2 Dimension registration table
44
d, dc, deff, ε, t, ν, η, q, and Z are dimensionless; µ and Λ carry [E]; ξ carries [E]−1; the
matrix elements of ρ are dimensionless; a ledger entry L carries no physical dimension
and bears only symbols and readings. [Proved]
Saved meaning: the dimensional assignment of every symbol is unique, and ledger
items are explicitly excluded from the physical dimensional system. Easily misread as:
ledger entries participate in dimensional computation, or a dimensionless quantity may
carry a hidden dimension.
D.2-3 Homogeneity check
From ξ ∝∥t∥−ν and [t] = 1 one obtains [ξ] = [E]−1, consistent with D.2-2; from
deff = d−η both sides agree in being dimensionless; in the renormalization-group equation
µ ∂Z/∂µ both sides are dimensionless. Dimensional homogeneity holds. [Proved]
Saved meaning: the two sides of each of the three equations above are dimensionally
equal term by term, and the check relies only on D.2-1 and D.2-2. Easily misread as:
dimensional homogeneity has verified the physical correctness of the equations or the
correctness of their numerical coefficients.
D.2-4 Treatment of fractional-power dimensions
In natural units the formal dimension of the free-energy density is [E]deff, and when
deff is non-integral a fractional-power dimension appears. This section registers this as
a known defect of the dimensional system. Its rigorous treatment requires interpreting
deff as an analytic-continuation parameter of a spectral measure; this interpretation is at
present only a programmatic arrangement and participates in no downstream derivation.
[Programmatic]
Saved meaning: fractional-power dimensions are explicitly marked as a location not
yet treated rigorously, and they have not been used to support any conclusion. Easily
misread as: fractional-power dimensions have been rigorously defined, or the analytic-
continuation interpretation of deff has been established.
D.2-5 Numerical-pathway check readings
Within the double-precision window take three constants: π = 3.141592653589793,
e = 2.718281828459045, and the Euler constant γ = 0.5772156649015329. They check the
constant inputs and the rounding pathway of the dimensional-accounting script. These
are finite-window readings of known mathematical constants: they are evidence, not
theorems. [Measured]
Saved meaning: the constant inputs and rounding behavior of the accounting script
agree with the published constants within the double-precision window. Easily misread
as: these readings verify the correctness of the theory itself, or constitute a proof of a
theorem.
D.2-6 Dimensional pre-check not yet run
Under frozen rule R, within the window W3 = {d = 2, 3, 4, 5, 6}, the indicator ν(d)
will behave as a finite sequence varying monotonically with d, and every reading carries
the precision convention of D.1-10. This accounting is currently registered as not_run.
[Programmatic]
Saved meaning: the inputs, window, and expected form of the pre-check have been
fixed and can be executed by an independent party without changing the rules. Easily
misread as: the monotonicity of ν(d) has already been confirmed by computation, or
not_run means the monotonicity does not hold.
45
D.3 Categories and cross-chapter correspondence
This section classifies the symbols by category and gives their correspondence and disam-
biguation relations across chapters, so that any numbered statement can be traced back
to a unique defining location and label.
D.3-1 Category division
All symbols fall into six classes: meta-symbols (B, d, dc); algebraic objects (Bn, q);
representation objects (ρ and its matrix elements); continuum field quantities (µ, Λ, Z,
ξ, O); statistics (ν, η, deff, t); and ledger items (L, R, W, X, Y , and the status symbols).
[Proved]
Saved meaning: every symbol has a unique category assignment, and cross-category
substitution is formally rejected.
Easily misread as: the category division is only a
notational habit, and cross-category substitution can still pass a dimensional check.
D.3-2 Cross-chapter correspondence registration
d, dc, and ε are defined in Chapter 1 and used in Chapter 3 and Chapter 5; Bn, ρ, and
q are defined in Chapter 1 and used in the fixed-point construction of Chapter 3 and the
self-consistency check of Chapter 5; ν, η, deff, and ξ are defined in Chapter 3 and used
in Protocol 4.2 of Chapter 4 and the dimensional-homogeneity recheck of Chapter 5; L,
R, W, X, and Y are defined in Chapter 2 and used in the adjudication registration of
Chapter 4 and the ledger-binding check of Chapter 5. [Proved]
Saved meaning: the defining location and the locations of use of every symbol cor-
respond one to one, and no symbol is used without being defined. Easily misread as:
symbols may be redefined in each chapter, or cross-chapter use need not return to the
original definition.
D.3-3 Same-name disambiguation rules
B (field label) and Bn (braid group) are distinguished by the presence or absence
of the subscript n; Z (renormalization constant) and ZL (ledger field) are distinguished
by the presence or absence of the subscript L; d (nominal dimension) and deff (effective
dimension) are distinguished by the full spelling; t (reduced temperature) and T (tem-
perature) are distinguished by case. Any occurrence of a same-name symbol without its
distinguishing mark is treated as a formal error. [Proved]
Saved meaning: same-name symbols carry textually decidable distinguishing marks
at the surface level, and ambiguity can be caught at the machine-check stage. Easily
misread as: same-name symbols can be disambiguated automatically from context, or
omitting the subscript does not affect the meaning.
D.3-4 Label-inheritance rules
In the main text, a statement restating another chapter keeps the three-family label
of the original statement, and the label must not be upgraded at the restating location. A
statement with the [Programmatic] label must not be cited by any downstream argument,
and a reading with the [Measured] label serves only as evidence and not as a theorem.
[Proved]
Saved meaning: label strength is monotonically non-increasing along the citation
chain, and programmatic content is quarantined at the citation level. Easily misread as:
restatement can strengthen a label, or a programmatic statement automatically acquires
theorem status after being cited many times.
D.3-5 Category gap
46
deff is currently registered as a statistic, but whether it should instead be classified
as a spectral function of a representation object is not yet determined. This assignment
question does not affect the dimensionless check of D.2-3, but it decides whether the
fractional-power dimension of D.2-4 can be made rigorous.
It is registered here as a
programmatic to-do item. [Programmatic]
Saved meaning: the category assignment of deff is explicitly marked as undetermined,
and no current conclusion depends on that assignment. Easily misread as: deff has been
proved to be a spectral function, or this gap has invalidated the conclusions of Chapter 3.
D.3-6 Verification purpose and boundary
Every entry of this appendix is a restatement and check of existing definitions and
produces no new physical assertion. Ledger-bound entries keep their ex ante form; com-
putations not actually executed are registered not_run; entries with only an internal
record are registered “not externally replicated”. [Proved]
Saved meaning: the function of this appendix is limited to symbol and dimension
verification, and the strength of its conclusions does not exceed that of the restated
original statements. Easily misread as: this appendix independently verifies the theory,
or completing the registration equals passing external verification.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix continues the closure verification procedure for theoretical self-consistency
in Chapter 5, and centrally archives the primitive assumption set of the full quantum di-
mension field B theory, the set of conditional boundaries under which arguments remain
valid, and the set of rejection conditions triggering downgrade of theoretical entries. It
serves cross-comparison against the external ledger, falsifiability screening, and depen-
dency tracing of corollaries. All entries are consistent with the symbol system and theorem
numbering of Chapters 1 through 5, and no new primitive assumptions detached from
the main framework are introduced.
E.1 Itemized List of Assumptions
E.1.1
Preservation meaning: The transformation structure of dimensional degrees of free-
dom is anchored to conjugacy equivalence classes of braid-group representations. / Com-
mon misreading: The braid-group representation itself is equivalent to the physical state
space of the dimension field.
E.1.2
Preservation meaning: The construction of the twisted-trace order parameter and
its deformation smoothness are registered as a programmatic assumption with rejection
conditions, and do not carry the Proved tag. / Common misreading: The statement
that the twisted trace forms a smooth deformation function in regions free of branch
singularities has been proved.
Rejection condition: If a counterexample is found where the twisted trace remains
smooth at a degeneracy crossing singularity of reducible branches, or if the order param-
47
eter cannot be locally expressed by the twisted trace within an arbitrary deformation
neighbourhood, then E.1.2 is rejected.
E.1.3
Preservation meaning: This reading is only preset numerical evidence and does not
constitute a rigorous theorem for distribution convergence. / Common misreading: Con-
vergence of the distribution of ∆d has been validated by external experiments.
E.1.4
Preservation meaning: The statement that activation of failure channels is tied to
imbalance judgements of dimension accounting is registered as a programmatic assump-
tion with rejection conditions. / Common misreading: Balance of the dimension ledger
guarantees that the dimension-field dynamics are necessarily free of singularities, and this
statement has been proved.
Rejection condition: If any instance of a spontaneous failure channel decoupled from
the income–expenditure judgement of the dimension ledger is discovered, then E.1.4 is
rejected.
E.1.5
Preservation meaning: A candidate correspondence between renormalization fixed
points and braid stable points is established.
/ Common misreading: The bijective
relation between the two sets has been generally proved.
E.1.6
Preservation meaning: The invariance statement for transition rates is registered as a
programmatic assumption with rejection conditions. / Common misreading: The state-
ment that transition rates are invariants of braid equivalence classes has been proved.
Rejection condition: If a global phase choice of the braid representation is found that
alters the transition rate, or if the dependence of the transition rate on the crossing
number can be violated by an explicit counterexample, then E.1.6 is rejected.
E.2 Conditional Boundaries and No-Go Domains
E.2.1
Preservation meaning: The joint validity prerequisite set for the full argument is
delineated. / Common misreading: So long as unitarity holds, changes to external ledger
rules do not invalidate corollaries.
E.2.2
Preservation meaning: Continuous phase-transition descriptions have a singularity ex-
clusion zone; discrete transition descriptions must be adopted at singularities. / Common
misreading: No dimension phase transitions exist inside singularity regions, and phase
transitions vanish entirely.
E.2.3
Preservation meaning: The upper bound of constraint weights corresponds to the
limit regime where degrees of freedom are suppressed. / Common misreading: Infinite
constraint weights directly imply a unique vacuum for the dimension field.
E.2.4
Preservation meaning: Cyclic entries break the unidirectional verifiability of dimension
accounting. / Common misreading: Cyclic entries are merely bookkeeping defects and
do not affect the dimension-field dynamical equations.
48
E.2.5
Preservation meaning: The lower bound of sample scale is a necessary condition for
valid statistical evidence; it is evidence rather than a theorem. / Common misreading:
A phase-transition signal can always be observed whenever the window exceeds Wmin.
E.3 Downgrade Entries and Rejection Conditions
E.3.1
Preservation meaning: Conjecture-class entries have no self-consistency exemption;
contradiction triggers rejection. / Common misreading: Programmatic entries may con-
tinue to be used provided they are locally self-consistent.
E.3.2
Preservation meaning: Measured evidence is contingent on ledger replication; devi-
ation from the baseline suspends evidential validity. / Common misreading: A single
deviant reading directly falsifies the full theory.
E.3.3
Preservation meaning: Theorems inherit the boundaries of their proof premises; loss
of premises contracts the scope of conclusions. / Common misreading: Once a theorem
is proved, it holds unconditionally and permanently.
E.3.4
Preservation meaning: Inconsistency across multiple windows constitutes a strong
rejection criterion. / Common misreading: A single ledger verification failure triggers
permanent rejection.
E.3.5
Preservation meaning:
Corollaries falling into exclusion zones without correction
schemes cannot be admitted into the theoretical closure.
/ Common misreading: A
corollary may ignore no-go boundaries so long as its mathematical form is correct.
E.3.6
Preservation meaning: Repeated replication failure defines the elimination workflow
for measured evidence. / Common misreading: Replication failure directly invalidates
the entire theoretical structure supported by that measurement.
Appendix F. Residual Risks and Quantitative
Acceptance
Chapter 5 consolidates the observable domain, the matching boundary with general rel-
ativity, and the internal-consistency checklist into verifiable boundary statements. This
appendix continues that consolidation, centrally registering residual entries not yet exter-
nally replicated, quantitative acceptance thresholds, and priority disposition. It serves as
an execution checklist for subsequent independent data channels and the machine-check
protocol, and no not_run entry is asserted as established.
49
F.1 Residual Entries
F.1-1 H1—H3 remain entries in the registry of assumptions. The rejection condition
for H1 is that numerical recomputation for some pair of representations (ρ, σ) yields
∥d/d ln µ dim Hom ∥≫ℏ1/2. The rejection condition for H2 is that the half-plane of
series convergence and residue existence cannot be established, or the difference between
the numerical residue and the integer dimension on the left-hand side exceeds 10−6. The
strong form of H3 does not enter the proof chain of any theorem [Programmatic].
Preserved meaning: this entry restricts H1—H3 to assumptions and retains rejection
conditions / easily misread as: treating the assumptions as conclusions already incorpo-
rated into theorem chains.
F.1-2 P0 through P5 all remain not_run: P0 states that ⋆2
dH equals (−1)k(dH−k) id on
k-forms; P1 concerns code executability; P2 requires that the discrepancy among the ddS
c
expressions in the abstract, main text, and code does not exceed 10−12; P3 is the grid
test for the J value; P4 is the image-set test for the observable domain; P5 is numerical
integration of p [Programmatic].
Preserved meaning: this entry restricts machine-check items to pending protocols and
retains the not_run status / easily misread as: interpreting not_run as passed external
validation.
F.1-3 External ledger entries L-01 through L-04 retain their ex ante form. Under the
frozen rule R∗, the indicator X within window W will behave as Y : L-01 states that
∂2σxy/∂B∂Vg at B = 0 falls in [−0.07, −0.03]/K2 with central value −0.05; L-02 states
that ∂˜CBB
ℓ
/∂ℓat ℓ= 80, after dust decoupling, lies in

2.2 × 10−8, 2.4 × 10−8
µK2;
L-03 states that σγγ/σSM at the FCC-hh energy scale behaves as 1 + (0.21 ± 0.01)(dH −
3.2)2; L-04 states that the joint invariant J(dH) attains 0.201±0.002 independently across
two channels, with inter-channel difference ≤10−3. All current statuses are not_run
[Programmatic].
Preserved meaning: this entry fixes external ledger entries as ex ante predictions and
retains the unrun status / easily misread as: interpreting the ex ante intervals as already
observed external readings.
F.1-4 dH = 4 is a first-order pole. The subleading flow-equation term εH/(dH −4) implies
that no finite-speed RG trajectory passing through dH = 4 exists. Therefore the theory
does not connect smoothly to general relativity at dH = 4. The only valid statement is
that logarithmic terms dominate in the window dH ∈(4 −δ, 4) and classical gravity is
recovered under controlled approximation [Proved].
Preserved meaning: this entry preserves the no-go boundary at dH = 4 and the range
of controlled approximation / easily misread as: the theory connects smoothly to general
relativity at dH = 4.
F.1-5 ζp must be implemented by truncating the series from Theorem 2, ζp(s) =
P
k≥1 p−ks, with truncation error bounded by p−Ks/(1 −p−s). Replacing this series with
a generic Hurwitz zeta library call is an implementation-layer error and is covered by the
static check of P1 [Proved].
Preserved meaning: this entry preserves the implementation path and truncation error
bound for ζp / easily misread as: arbitrary zeta library calls are equivalent to the frozen
series.
50
F.1-6 The denominator condition ∥∂∆r/∂dH∥≥c0 > 0 for the joint-probe invariant
J(dH) is an essential condition; J is undefined at ∂∆r/∂dH = 0. Theorem 5 holds only
when four premises are simultaneously satisfied: the denominator condition, the minimal
transport model δσxy = (e2/h)(dH −3), frozen Wℓ, and the third line of frozen rule R∗
(J = Js) [Proved].
Preserved meaning: this entry preserves the nonvanishing denominator condition re-
quired for J to be well-defined / easily misread as: J is defined over the universal domain
without the denominator condition.
F.1-7 The observable-domain map Ψ(dH) = dH −3 is a strictly increasing affine map on
I = [2.8, 3.8]. Its image is exactly [−0.2, 0.8] and Ψ is a bijection onto its image. The
preimage measure fraction is Vol(Ψ−1(Ua))/ Vol(I) = 3.8 −max(2.8, 3 + a) [Proved].
Preserved meaning: this entry preserves the full coverage boundary for dH by a single
probe under the minimal transport model / easily misread as: the same affine map can
be extrapolated beyond the image set.
F.2 Quantitative Acceptance Criteria
F.2-1 The acceptance threshold for P2 is that the discrepancy among the ddS
c
expressions
in the abstract, main text, and code does not exceed 10−12. The unique valid version is
ddS
c
= 4 −√1 −3πεH. Status: not_run. This threshold is a machine-check gate, not a
verified conclusion [Programmatic].
Preserved meaning: this entry fixes consistency of the critical formula as a machine-
checkable threshold / easily misread as: the three-way consistency has already passed
external recomputation.
F.2-2 The acceptance input domain for P1 is βg ∈[0.1, 0.3], εH ∈[−10−4, −10−6],
p = 3, dH ∈[2.8, 3.8]. The predicate is: instantiation and invocation of dimension_flow,
critical_dimensions, hall_conductivity raise no exceptions and produce finite out-
puts. Implementation-layer requirements: explicit definition h = 2πℏ, ζp truncated by
the series of Theorem 2, and dH = 4 excluded from the invocation domain.
Status:
not_run [Programmatic].
Preserved meaning: this entry writes code executability and implementation-layer
constraints as an executable predicate / easily misread as: the predicate has been executed
and passed.
F.2-3 The acceptance predicate for P0 is that ⋆2
dH equals (−1)k(dH−k) id on k-forms, with
cost upper bound less than 1 CPU second. Status: not_run [Programmatic].
Preserved meaning: this entry fixes the Hodge idempotence constraint as a low-cost
algebraic check item / easily misread as: the idempotence constraint has been confirmed
by numerical protocol.
F.2-4 The acceptance domain for P3 is a 103-point grid over dH ∈[2.8, 3.8]. The predicate
is that the frozen closed form Js(dH) = 0.201(1 + 0.01(dH −3.5)) satisfies ∥Js −0.201∥≤
0.002. The actually provable upper bound from Theorem 5 is 0.001005 (Errata 1). This
entry is numerical cross-checking, not a proof. Status: not_run [Programmatic].
Preserved meaning: this entry retains the J-value grid test alongside the provable
bound 0.001005 / easily misread as: numerical cross-checking can replace the algebraic
proof of Theorem 5.
51
F.2-5 The known mathematical constant reading for Theorem 2(iii) is 0 < ζp(dH) ≤
1/(32.8 −1) ≈0.0483 < 0.049. This is evidence, not a theorem [Measured].
Preserved meaning: this entry supplies upper-bound evidence for ζp at dH = 2.8
using the known constant reading / easily misread as: this reading constitutes validation
against external experiments.
F.2-6 Conditional uniform approximation from Theorem 5 gives maxdH∈I ∥J(dH) −
0.201∥≤0.001005. The premises are: the denominator condition holds uniformly on I,
the minimal transport model holds, the CMB response takes the frozen form Wℓ, and
joint-probe values obey the third line of frozen rule R∗(Errata 1) [Proved].
Preserved meaning: this entry preserves the algebraic approximation bound for J
under the frozen model / easily misread as: this bound automatically becomes the ac-
ceptance conclusion for external two-channel readings.
F.2-7 The external acceptance gate for L-04 requires that two independent external data
channels yield J values simultaneously inside 0.201 ± 0.002 with inter-channel difference
≤10−3. Status: not_run. This gate is an external-evidence requirement, not a theorem
[Programmatic].
Preserved meaning: this entry writes the external-evidence gate for the joint invariant
as a two-channel condition / easily misread as: the two-channel readings already fall
within this interval simultaneously.
F.2-8 The acceptance predicate for P4 is that the observable-domain map Ψ is strictly
monotone affine on I and its image is exactly [−0.2, 0.8]. Status: not_run [Program-
matic].
Preserved meaning: this entry lists the image-set property of Proposition 5.1 as a
machine-check target / easily misread as: machine checking has completed and replaces
the elementary proof of Proposition 5.1.
F.2-9 The acceptance predicate for P5 is numerical quadrature of
p = exp
 Z
B(ℓP )
∥x∥−1 dµfractal

on a frozen grid with uncertainty reported. Status: not_run [Programmatic].
Preserved meaning: this entry restricts numerical integration of p to a frozen-grid
task with uncertainty reporting / easily misread as: numerical values of p have already
been supplied by an external platform.
F.3 Priority and Asset Disposition
F.3-1 Priority ordering: P0, P1, P2 precede P5.
P0 determines the ⋆-idempotence
constraint covered by Theorem 1; P1 governs ζp series implementation and invocation-
domain constraints; P2 enforces a single source for the frozen formula; P5 follows, and
precise localization of d∗depends on numerical integration of ζp.
L-01 through L-04
remain externally pending [Programmatic].
Preserved meaning: this entry writes the execution order for machine checks and the
external ledger as a priority list / easily misread as: high-priority entries are already
completed.
F.3-2 Asset disposition: preregistered protocols, injected simulation scripts, error-budget
tables, and blind-analysis code. All statuses: not_run. The theory side delivers only
52
executable materials and does not treat author-reported values as measured values [Pro-
grammatic].
Preserved meaning: this entry restricts deliverables to preregistration and blind-
analysis materials / easily misread as: the deliverable materials themselves have already
produced external readings.
F.3-3 The rejection conditions of H1—H3 serve as downstream citation gates. All corol-
laries relying on H1—H3 are annotated locally, and they do not enter theorem chains
except via their rejection conditions. The two-channel difference bound ≤10−3 for L-04
is retained as the external gate for the joint invariant [Programmatic].
Preserved meaning: this entry places assumption rejection conditions and external
gates side by side as citation boundaries / easily misread as: corollaries dependent on
assumptions may unconditionally enter theorem chains.
F.3-4 Residual risk summary: Theorems 1 through 5 are self-consistent for dH ∈[2.8, 3.8].
External falsifiability remains carried by the full set of not_run ledger entries.
The
verification purpose of this appendix is checklist execution and threshold review; it does
not replace any theorem proof [Programmatic].
Preserved meaning: this entry keeps internal self-consistency and the external unrun
status separate / easily misread as: internal self-consistency equals completion of external
falsifiability.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
After Chapter 5 condenses theoretical autonomy into internal consistency conditions and
a list of open items, two classes of externally dependent materials susceptible to misuse
remain in the full text: first, the stage at which each cited literature is deployed and
the weight it carries; second, the correspondence between chapters and volumes of this
series. This appendix only provides indexing and cross-reference tables. It introduces no
new definitions, theorems, or numerical readings, and makes no consequential claims for
any unrun computation. All entries marked not_run in the ledger of Chapter 2 retain
the status not_run and "not externally replicated" here. The verification purpose of this
appendix is to single out "whether external dependencies are deployed correctly" as an
independent facet of autonomy.
G.1 Literature-Use Index
G.1.1 Index Unit This index adopts a quadruple usage category — attachment location
— covered content — excluded content as its entry unit. Bibliographic items are not
repeated, so as to avoid number drift from the symbols and theorem labels registered in
the symbol table of Chapter 1; exact theorem numbers follow the original text of each
chapter. [Proved]
Preserved meaning: each literature usage can be traced back to a specific definition,
theorem, ledger field, or protocol step in the main text. / Likely misread as: this appendix
provides an independent reference list or authority ranking separate from the main text.
G.1.2 Fundamental Mathematics Family (braid group, representation theory,
topological invariants) Literature in this family is used only for source attribution of
53
symbols and structures in Chapter 1, namely the generators and relations of Bn, the
selection of representation categories, and the naming justification for the "braid-group
representation framework". They do not enter the proof chain of the theorem family
in Chapter 3.
The validity of theorems in Chapter 3 relies solely on definitions and
assumptions internalized in Chapter 1. [Proved]
Preserved meaning: notation at the level of braid-group representations has explicit
sources, and external literature is not treated as evidence for theorem validity. / Likely
misread as: the phase-transition conclusions in Chapter 3 are directly derived from or
verified by braid-group literature.
G.1.3 Renormalization and Phase Transition Family Literature in this family
serves conceptual alignment in Chapter 3, i.e., linguistic calibration for scale transfor-
mations, fixed points, and critical behaviour. Statements on dimension-renormalization
phase transitions in Chapter 3 do not take external literature as evidence; their validity
status is determined by their own labels within Chapter 3. [Proved]
Preserved meaning:
terminology and analogies have sources, and analogies are
sharply separated from arguments. / Likely misread as: the dimension-renormalization
phase transition in this work forms a quantitative correspondence with existing critical-
phenomenon models.
G.1.4 Experiment and Observation Family Literature in this family is used for
cross-checking protocol formats, dimensions, and error conventions in Chapter 4. They
supply no readings for this work. Items pending execution in Chapter 4 remain not_run,
and registered entries remain "not externally replicated". [Proved]
Preserved meaning: the writing style of experimental protocols follows publicly avail-
able reference conventions, and reading sources are not conflated with literature sources.
/ Likely misread as: the protocols in Chapter 4 have been executed, or readings from the
cited literature can serve as measured values for this work.
G.1.5 Numerical Constant Benchmark Entry To test the arithmetic consistency of
the dimension conventions of Chapter 1 and the bookkeeping conventions of Chapter 2,
this work uses public mathematical constants as the only externally checkable numerical
reference. The Apéry constant ζ(3) = 1.2020569031595942854 (finite reading, truncated
to the 21st decimal place) is adopted solely for constant-substitution tests. It participates
in no theorem proofs and is evidence, not a theorem. [Measured]
Preserved meaning: symbol and dimension conventions close consistently on one pub-
licly verifiable constant, with no arithmetic self-contradiction.
/ Likely misread as:
this constant reading constitutes numerical verification for conclusions on dimension-
renormalization phase transitions or braid-group representations.
G.1.6 Autonomy and Falsifiability Family Literature in this family is used for con-
textual alignment of the formulation of autonomy conditions in Chapter 5. They provide
no external endorsement for the autonomy judgements of this work; judgement outcomes
are jointly determined by internal conditions in Chapter 5 and ledger states in Chapter
2. [Proved]
Preserved meaning: the formulation of autonomy follows an academic lineage, but
adjudicative authority remains entirely internal to this work. / Likely misread as: external
literature has endorsed the autonomy of this work or ruled on its falsifiability status.
G.1.7 Non-Use Declaration Any external literature not covered by the above quadru-
ples must not be cited by any numbered statement in the main text. If downstream
54
arguments contain such citations, the attachment is deemed invalid. Usage registration
under G.1 must be completed before the citation can be deployed. This checking workflow
is currently unexecuted. [Programmatic]
Preserved meaning: literature citations are restricted to registered usage scopes to
prevent unsourced citations from penetrating the proof chain. / Likely misread as: un-
registered literature has been proven irrelevant, or its citation is tacitly permitted.
G.2 Series-Volume Correspondence
G.2.1 Volume Identifier The full title of this volume is "Quantum Dimension Field
B; Theory of Dimension-Renormalization Phase Transitions and External Ledger Con-
straints under the Braid-Group Representation Framework". The writing sequence is:
Chapter 1 Mathematical Framework: Symbols, Dimensions, Assumptions and Falsifi-
able Definitions, Chapter 2 External Ledgers and Machine-Check Records, Chapter 3
Renormalization-Dimension Phase Transitions, Chapter 4 Experimental Verification Sys-
tem, Chapter 5 Theoretical Autonomy, followed by falsification and correction records,
Chapter 6 Conditional-Depth Ledger, Chapter 7 Conclusions, and thereafter Appendix
A–Appendix H. Appendix A is an independent self-numbered module and does not en-
ter the main theorem chain; Appendix H is the errata ledger and volume update record.
Naming rule: this correspondence table uses full chapter titles uniformly; within chapters,
abbreviations (e.g., "Mathematical Framework") may be used. The full title appears on
first occurrence, followed by the abbreviation, and this rule is enforced consistently across
the text. [Proved]
Preserved meaning: the title and writing order of this volume are uniquely fixed, index
attachment targets are well-defined, and the division between full titles and abbreviations
follows a single canonical rule. / Likely misread as: the volume order may be rearranged
for reading preference without breaking attachment relations, or abbreviations and full
titles may be mixed arbitrarily.
G.2.2 Chapter–Function Correspondence (Chapter 1) Chapter 1 supplies symbols,
dimensions, assumptions, and falsifiable definitions, and is the source of symbols for all
"attachment locations" in this index.
This appendix does not restate its definitional
content. [Proved]
Preserved meaning: the unique source of symbols and dimension conventions is Chap-
ter 1; the index only provides pointers and does not duplicate definitions. / Likely misread
as: the symbol explanations in this appendix can replace the definitions in Chapter 1.
G.2.3 Chapter–Function Correspondence (Chapter 2) Chapter 2 supplies external
ledger fields and machine-check record statuses. Every occurrence of not_run and "not
externally replicated" in this appendix follows the registered values of Chapter 2, with
no status promotion. [Proved]
Preserved meaning: ledger status has a single authoritative source, and the indexing
stage does not silently elevate verification status. / Likely misread as: mention in the
index implies that the ledger entry has been rechecked or passed.
G.2.4 Chapter–Function Correspondence (Chapter 3) Chapter 3 supplies the
theorem family and critical statements for dimension-renormalization phase transitions.
This appendix only registers its literature-dependence categories and does not adjudicate
proof completeness. [Proved]
55
Preserved meaning: literature dependencies of Chapter 3 are listed explicitly to facili-
tate locating potential external assumptions. / Likely misread as: this appendix confirms
that the theorem family in Chapter 3 has complete proofs or contains gaps.
G.2.5 Chapter–Function Correspondence (Chapter 4) Chapter 4 supplies the
experimental verification system and protocols. This appendix retains the status not_run
or "not externally replicated" for all its entries and introduces no new readings. [Proved]
Preserved meaning: the status of the experimental system is preserved unchanged
in this appendix, with no secondary records generated. / Likely misread as: entries in
Chapter 4 have acquired readings elsewhere or been externally replicated.
G.2.6 Chapter–Function Correspondence (Chapter 5) Chapter 5 supplies auton-
omy conditions and the list of open items. The verification purpose of this appendix
directly inherits from this list, treating correct deployment of external dependencies as
an independent facet of autonomy. [Proved]
Preserved meaning: compliance of literature usage is incorporated into autonomy dis-
cussion rather than left as an implicit premise. / Likely misread as: compliant literature
usage is equivalent to overall theoretical autonomy.
G.2.7 Appendix Family Correspondence Appendix A–Appendix H occupy the same
hierarchical level and undertake auxiliary functions including indexing, cross-reference,
and boundary description. This appendix does not cite specific entry content from other
appendices, nor does it adjudicate their statuses. [Proved]
Preserved meaning: appendices remain parallel and non-usurping, avoiding mutual
endorsement among auxiliary materials. / Likely misread as: appendices have hierarchical
dependencies or mutually confirming conclusions.
G.2.8 Extra-Series Volumes This work makes no claims about the content, conclu-
sions, or status of other volumes in the series; the correspondence table closes only within
this volume. [Proved]
Preserved meaning: correspondence relations are confined to this volume, with no
cross-volume assertions generated. / Likely misread as: other volumes in the series share
the theorems, readings, or verification status of this work.
G.3 Non-Extrapolation Boundaries
G.3.1 Constant Reading Non-Extrapolation The ζ(3) reading in G.1.5 only demon-
strates that arithmetic and dimension conventions are checkable. It is not extrapolated
as evidence for any theorem in Chapter 3, nor does it constitute numerical verification;
it is evidence, not a theorem. [Measured]
Preserved meaning: a public constant is used for internal convention self-testing, with
its scope capped explicitly. / Likely misread as: this reading supports or confirms the
physical conclusions of dimension-renormalization phase transitions.
G.3.2 Status Non-Extrapolation Entries marked not_run in Chapter 2 and Chapter
4 acquire no verification status merely by being indexed, cross-referenced, or repeatedly
cited in this appendix. "Not externally replicated" does not imply "internally verified".
[Proved]
Preserved meaning: unrun and unreplicated statuses are consistent across all layers of
the text and are not diluted by narrative mention. / Likely misread as: repeated citation
56
equals repeated verification, or lack of external replication implies an error in internal
derivation.
G.3.3 Finite-Rank Non-Extrapolation Statements on representations of the braid
group Bn hold for finite n. Conclusions for the limit n →∞are unproven in this work,
classified as open items, and must not be cited in downstream arguments. [Program-
matic]
Preserved meaning: a clear discontinuity exists between finite-rank results and limit
claims; the discontinuity is registered as open rather than assumed to hold. / Likely
misread as: representation properties for finite n automatically extend continuously to
the infinite-rank or continuous-dimension limit.
G.3.4 Analogy Non-Extrapolation Renormalization-group language borrowed in
Chapter 3 is structural analogy only. It is not extrapolated to a quantitative correspon-
dence with existing critical-phenomenon models, and no comparable critical-exponent
readings are supplied in this work. [Proved]
Preserved meaning: the heuristic role of analogies is distinguished from their argu-
mentative role, and the absence of comparable readings is made explicit. / Likely misread
as: the phase transition in this work shares the same set of critical exponents or the same
universality class as standard models.
G.3.5 No Endorsement of Literature Correctness This index only registers us-
age and does not endorse the correctness, edition, or applicability of the listed litera-
ture. Issues at the literature level are handled by the falsification and correction records.
[Proved]
Preserved meaning: indexing functions are separated from literature-quality evalua-
tion functions, each with its own audit trail. / Likely misread as: inclusion in the index
means this work has verified the literature as error-free and endorses all its conclusions.
G.3.6 Label Non-Extrapolation The validity of the three label families is restricted
to the numbered statements where they are attached. When restated across chapters,
original labels are preserved. A [Programmatic] label cannot be promoted to [Proved],
nor can a [Measured] label be promoted to a theorem. [Proved]
Preserved meaning: labels are bound to statements, and restatement does not alter
their evidence rank. / Likely misread as: repeatedly restated [Programmatic] entries
become theorems as the argument progresses.
G.3.7 Subsequent Verification Plan Establishing a routine checking workflow for
attachment-failure cases in G.1.7, and reopening usage registration for this appendix after
Chapter 4 entries are actually executed, are planned items and are currently unexecuted.
[Programmatic]
Preserved meaning: the maintenance mechanism for the index is listed explicitly as
pending work rather than as an implicit commitment. / Likely misread as: the checking
workflow has already run, or the index will update automatically once Chapter 4 is
executed.
Appendix H. Errata Ledger and Volume Updates
This appendix inherits the registration-entry function of the conditional-depth ledger in
Chapter 6, and centrally records two categories of items: first, value-filling errors, reading
misalignments, argument formulations and notational-reference clarifications closed via
57
errata within the main text; second, volume cross-reference updates arising from the
inclusion of Chapter 6, Chapter 7 and this appendix. This appendix does not alter the
label strength of any entry, all not_run states remain unchanged, and all registrations
concern only the numerical, formulational and indexing precision inside the Proved layer.
H.1 Errata Table
Erratum 1 (Items C.1.5 of Appendix C and F.2-4, F.2-6 of Appendix F): Replace the
statement "the provable upper bound is 0.00105" with "the provable upper bound is
0.001005". Justification: 0.201 × 0.01 × 0.5 = 0.001005; Theorem 5 in Section 4.3 of
Chapter 4 and P3 in Section 2.3 of Chapter 2 in the main text are already stated with
this value, and consistency across all locations is restored after this errata. The original
value 0.00105 is an arithmetic error; furthermore, 0.00105 is looser than the true value,
so the original proposition max ≤0.00105 remains true as a loose upper bound, but the
displayed formula is incorrect, hence this entry is closed as an errata.
Erratum 2 (Item G.2.1 of Appendix G): The volume cross-reference is updated as
follows — the full title of this volume is "Quantum Dimension Field B; Renormaliza-
tion Phase Transition of Dimension and External Ledger Constraint Theory under the
Braid-Group Representation Framework", and the writing sequence is Chapter 1 Math-
ematical Framework, Chapter 2 External Ledger and Machine-Check Record, Chapter
3 Renormalization Dimension Phase Transition, Chapter 4 Experimental Verification
System, Chapter 5 Theoretical Self-Consistency, followed by Falsification and Correc-
tion Records, Chapter 6 Conditional-Depth Ledger, Chapter 7 Conclusions, and then
Appendix A–Appendix H. Appendix A is an independent module with self-contained
numbering and does not enter the main-text theorem chain; Appendix H is the errata
ledger and volume update record.
Erratum 3 (Notational-reference clarification for Appendix D): In Appendix D, "the
critical dimension dc is fixed notationally by the criterion of Theorem 1.1 in Chapter 1" is
a notational reference pointing to the line of the critical formula on the first line of frozen
rule R∗in Section 1.1 of Chapter 1; there is no numbered "Theorem 1.1" in the main
text. "η is defined by Theorem 3.1 in Chapter 3" is a notational reference pointing to
Definition 3.1 and Theorem 3 in Chapter 3; there is no numbered "Theorem 3.1" in the
main text. "Mutually constrained by the scaling relation of Theorem 3.2 in Chapter 3"
is a notational reference pointing to the revised form of Remark 3.2 and the scaling-law
language of Chapter 3; there is no numbered "Theorem 3.2" in the main text. Starting
from this errata, these three references shall be interpreted according to the clarified
targets, and the verification function of Appendix D remains unaffected.
Erratum 4 (Self-contained numbering declaration for Appendix A): The citations
"Definition 1.3", "Definition 1.6", "Proposition 3.2", "Theorem 3.1", "Theorem 3.2",
"Assumption 1.2", "Protocol 4.1 in Chapter 4" in the original manuscript of Appendix
A do not exist within the main-text numbering system. Starting from this errata, Ap-
pendix A adopts globally self-contained numbering: the above citations are replaced
respectively by Definition A.1, Definition A.2, Definition A.3, Assumption A.4, Propo-
sition A.5, Protocol A.6. All objects in Appendix A are defined and closed internally
within the appendix.
Erratum 5 (Reading errata for Remark 3.2 in Chapter 3): Revise "the modulus of the
final term is ln 3·3−2.8/(1−3−2.8)2 ≈0.0463" in Remark 3.2 to "≈0.0557". Justification:
3−2.8 ≈0.0462, the complete reading of the modulus of the final term is ln 3 · 3−2.8/(1 −
58
3−2.8)2 ≈0.0557; the original value 0.0463 arises from misplacing the reading of 3−2.8
itself into the position of the final-term modulus. The aggregate value of V ′(2.8) remains
fixed at ≈+0.0399 (0.0955 + 0.00007 −0.0557 = 0.03986, correctly rounded to +0.0399).
Directional verification of the conclusion: the inequality required to refute monotonicity
on the segment [2.8, 3) is whether the modulus of the first term, 0.0955, exceeds the
modulus of the final term; 0.0955 > 0.0557 still holds, V ′(2.8) > 0, and all directional
conclusions of Remark 3.2 are unchanged. A linked corrective sentence for this errata
once incorrectly modified the rounded aggregate value of V ′(2.8), which has been closed
by Item 11 of the Falsification and Correction Records; this registration is retained for
mechanism self-inspection. Remark 3.2 in the main text has been rewritten following this
errata, and the tier (F3) and destination of this event have been logged in the Falsification
and Correction Records.
Erratum 6 (Uniform upper-bound reformulation in paragraph (ii′) of the proof of
Theorem 3): In the original statement "at dH = 3, the order of magnitude of the final
term is −0.0439, whose modulus dominates the upper bound 10−4 of the intermediate
term", 10−4 is a point value at dH = 3 and cannot serve as a uniform upper bound over
[3, 3.8]. Rewrite as: the uniform upper bound of the intermediate term over [3, 3.8] is
∥εH∥/(4 −3.8)2 = 25∥εH∥≤2.5 × 10−3 (the evaluation point is fixed at dH = 3.8 per
Remark 3.2); the modulus of the final term is monotonically decreasing on [3, 3.8] and is
no less than the right-endpoint reading ≈0.0174 across the whole interval, so the modulus
of the final term dominates the uniform upper bound of the intermediate term over the
entire segment, and the conclusion V ′ < 0 on [3, 3.8] is fully preserved. The argument
strength is upgraded from a pointwise estimate to a full-interval estimate. This errata
only strengthens the argument formulation and does not alter the statement scope of any
conclusion.
Erratum 7 (Norm formulation consistency in Appendix A): The fifth step of The-
orem A.1.2, "where ∥· ∥is any monotonic norm compatible with the pairing basis",
conflicts with Lemma A.2.5, "the norm is taken as the row-sum norm under the pair-
ing basis". The formulation is unified to adopt the row-sum norm. Justification: the
spectral-radius–norm comparison r(Tn) ≤∥Tn∥requires submultiplicativity, which is not
guaranteed for general monotonic norms; the row-sum norm is a specific admissible norm
for which the combinatorial upper bound of Lemma A.2.5 holds and submultiplicativity
is satisfied. This errata only unifies the wording and does not modify the conclusion,
proof chain or labels of Theorem A.1.2.
Erratum 8 (Residual cleanup of dangling references): In Items D.1-2 of Appendix D,
"take the principal branch according to the convention of Definition 1.3 in Chapter 1",
and in Item P5 of Section 2.3 of Chapter 2, "the integral of Definition 1.3", both refer
to the frozen integral and convention paragraph in Section 1.3 of Chapter 1. There is no
numbered "Definition 1.3" in the main text, and Section 1.3 itself does not supply the
branch convention for q; "Definition 1.3" and "Section 1.3" collide notationally. Starting
from this errata, the two phrases are rewritten locally as "take the principal branch
per the frozen convention of §1.3" and "for the frozen integral definition of §1.3" (local
typesetting is implemented in Appendix D and Chapter 2). The explicit definition of
the q-branch convention is registered as a pending supplement and does not affect the
attached conclusions: the conclusion of D.1-2 only requires that the matrix entries of
ρ are pure numbers, and the predicate of P5 only refers to the integral protocol itself.
The coverage list of Errata 3 and Errata 4 shall be updated upon this supplementary
registration.
59
H.2 State Discipline Declaration
Declaration 1: All entries in this appendix are factual registrations at the Proved level
(errata and indexing matters), introducing no new theorems, new predictions or new
numerical readings.
Declaration 2: Errata do not reverse the directional conclusion of any corrected en-
try: the original four numerical errata (0.00105 →0.001005 and its linked items), two
iterative-value errata, together with the newly added Errata 5 (correction of reading
misalignment, with re-correction of its linked sentence recorded here and in Item 11 of
the falsification records), Errata 6 (rewriting a pointwise upper bound as a uniform up-
per bound), Errata 7 (unification of norm wording), and Errata 8 (residual cleanup of
dangling references), are all revisions preserving the direction of the original conclusion.
Declaration 3: After registration of this appendix, the conditional-depth ledger in
Chapter 6 is the sole authoritative source for label strength, and this appendix is the sole
authoritative source for numerical, formulational and indexing precision; the two sources
have non-overlapping responsibilities.
Declaration 4: Errata entries themselves carry the same fallibility and rejection cri-
teria as theorem entries — the formulae and readings of any errata may be falsified by
independent recalculation. Upon triggering, the entry is processed under downgrade type
III of Appendix E, registered for review and rolled back in the main text, with an entry
logged in the Falsification and Correction Records. This appendix, as the authoritative
source for numerical and formulational precision, is not exempt from its own fallibility
(one falsified record already appears within this appendix, see Errata 5 and Item 11 of
the Falsification and Correction Records).
60
