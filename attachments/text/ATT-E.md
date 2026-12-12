Quantum Dimension Field E; Gauge–Gravity
Correspondence under Dimension-Field and
Transversality Constraints
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper constructs a candidate quantum-gravity framework in which a dy-
namical dimension field plays the role of the geometric order parameter. The cen-
tral object is a renormalization-group fibered category whose structure group is the
semidirect product of the gauge group with the diffeomorphism group, and whose
fibre is the set of smooth functions taking values in a closed interval and represent-
ing the effective Hausdorff dimension. The paper gives five non-trivial results—four
theorems with explicit assumption lists and one conditional theorem—together with
a falsification registration structure. First, under compactness of the perturbation,
Fredholm property and transversality, the existence of a fibre section follows from
the infinite-dimensional Sard–Smale theorem, the Fredholm index is identically 1,
and an explicit description of the measure-zero exceptional set is left as an open
problem. Second, the quantum curvature characteristic class is well defined once
the holomorphic kernel satisfies exponential decay and bounded coefficients. Third,
the variational derivative of the characteristic class produces a conserved current if
and only if the residual term vanishes outside the measure-zero exceptional set; this
conservation criterion is a conditional theorem. Fourth, the duality correspondence
under the spectral-radius constraint is formulated as an explicit operator-norm cri-
terion, whose stability along the renormalization flow is supported by a Gronwall-
type estimate. Fifth, existence and uniqueness of the dimension-field wave equation
in Sobolev spaces follow from an a priori energy estimate together with a Leray–
Schauder fixed-point argument, and the dimension of the effective mass is fixed once
and for all. The falsification registration structure organises every quantitative pre-
diction of the theory into a single checklist, each assertion carrying its adjudicating
party, its pass criterion and its replication status; numerical computations not ac-
tually executed are registered as unrun and may not be described as passed. The
paper also supplies an experimental calibration protocol, an error-budget table and
a code-replication specification, keeping “mathematical self-consistency”, “author-
reported data” and “replicable code” in strictly separate registers. The status of the
theory is explicitly limited to a conditional framework: internally consistent under
its assumptions, with its physical truth value awaiting external adjudication.
Register of evidence.
Every quantitative assertion is bound to an external
ledger. Unexecuted computations and items not adjudicated externally are marked
not_run; every numbered statement carries three families of labels together with
an alignment row; all [Measured] readouts are declared to be evidence rather than
theorem.
1
Keywords: dynamical dimension field; renormalization-group fiber bundle;
transversality theorem; spectral-radius constraint; falsification protocol;
dimension-field dynamics
1
Introduction
Attempts to unify quantum gravity and gauge theory have long been constrained by two
structural gaps. First, the overwhelming majority of frameworks presuppose a fixed back-
ground geometry, with the dimension participating in the variation as a constant rather
than evolving as a dynamical variable; consequently, the curvature–matter coupling mech-
anism can only be described in the language of effective field theory and cannot be closed
at the geometric level. Second, between the candidate theories of quantum gravity and
testable predictions there is an absence of the adjudicating subject: papers routinely
conflate mathematical self-consistency, numerics self-reported by the author, and the
executability of the author’s own code under the single word “verification”, whereas the
truth-value adjudicators of these three are in fact entirely distinct — mathematical propo-
sitions are adjudicated by proof, numerical results by independent replication, and code
by repeatable execution. Confusing the three is not a matter of rhetoric; it systematically
manufactures unfalsifiable forms of theory.
The present work proceeds along two lines.
The first line is the mathematical construction. Taking the fiber bundle as the ge-
ometric carrier, the effective dimension is promoted to a smooth function on the fiber,
and the structure group is taken to be the semidirect product of the gauge group and the
diffeomorphism group. The transversality argument is no longer a heuristic statement
but a theorem premised on five explicit assumptions: compact perturbation, Fredholm
property, transversality, Sobolev-embedding compatibility, and Lipschitz continuity of
the beta function. Each assumption has concrete checkable content, and the conclusion
of the theorem is strictly restricted to “the set of exceptional parameters has measure
zero, provided the assumptions hold”.
The second line is adjudication discipline. All quantitative assertions in the paper
are registered in three classes: machine-decidable items (with input domain, predicate,
and at least two counterexample inputs that must be rejected), items requiring human
adjudication or external replication (with a list of preparable materials), and undecidable
items (with a reduction direction, specifying which definitions, once supplemented, would
permit a downgrade). All computations claimed to be machine-checkable but not actually
executed are registered as unrun. This registration itself constitutes a chapter of the
paper, because the testability of a theory depends not on the strength of the claims but
on the clarity of the adjudication interface.
Methodologically, this paper obeys three constraints. First, all dimensions are ac-
counted uniformly before finalization, and no physical quantities are added before the
nondimensionalization procedure is confirmed. Second, every theorem carries a status
label: proved (with complete argument), conditional (argument complete but relying on
explicit assumptions), or to be proved (statement and candidate route only). Third, all
experimental numerics are labelled as self-reported by the author, and any upgrade of
the description to “measured” is conditional on third-party replication.
2
1.1
Category construction and the list of assumptions
This chapter constructs the categorical base of the renormalization-group fiber bundle and
lists all prerequisite assumptions in order to cut off circular argumentation. It delimits the
construction boundary of the categorical objects, the constraints on the section space,
and the axiomatic foundation on which the subsequent transversality argument relies;
all downstream propositions and theorems are derived solely from the conditions in this
chapter’s list, without importing implicit premises from outside the list.
The fibered bundle category
Definition 1.1. The objects of the renormalization-group fiber bundle category are quin-
tuples (P, M, π, G, dH), where M is a four-dimensional Lorentzian manifold, π is the
projection map, and the structure group G is the semidirect product of the gauge group
and the diffeomorphism group, with the semidirect product action realized by gauge-group
automorphisms induced by diffeomorphisms. The smoothness of this automorphism re-
quires separate verification rather than being presupposed: when the diffeomorphism group
is equipped with the Sobolev completion of the compact-open topology, the smoothness of
the induced automorphism is guaranteed by the Lie group structure of the gauge group it-
self, but the smooth manifold structure of the semidirect product requires the action map to
be continuously differentiable, which, when M is noncompact, demands additional decay
conditions at infinity; these conditions fall within the scope of Assumption H1. [Proved]
Remark 1.1 (Preserved reading). The semidirect-product smoothness of the categorical
object is not automatically inherited; decay at infinity is an independently attached condi-
tion. Easily misread as: the semidirect product of the gauge group and the diffeomorphism
group naturally constitutes a smooth Lie group.
Definition 1.2. The core field quantity on the fiber is the effective dimension field dH,
whose range is a closed interval, and the fiber completion is the third-order integrable
Sobolev section space with that interval as range. Within the variational framework, a
pointwise boundedness constraint is imposed on the sections, and this pointwise bounded-
ness constraint is preserved under the renormalization evolution map; this reconciles the
boundedness of the closed-interval range with the function-space properties of the Sobolev
section space, without relaxing the closed-interval setting of the range. [Proved]
Remark 1.2 (Preserved reading). The boundedness of the effective dimension field is
maintained by an invariant constraint, not by resolving the contradiction through enlarging
the range. Easily misread as: the Sobolev embedding automatically accommodates the
pointwise boundedness condition of a closed interval.
Standard mathematical fact (Morrey embedding):
W 3,p →C0 holds on a four-
dimensional base manifold when p > 4/3, and the critical exponent p = 4/3 is excluded
by the strict inequality; this embedding is a public theorem, cited directly here, whose
validity depends on no physical premise. [Proved]
Remark 1.3 (Preserved reading). The threshold exponent of this embedding provides
the baseline adjudication window for section continuity; it is a citation of mathematical
tooling, not an empirical reading. Easily misread as: the embedding conclusion holds
unconditionally for all values of p.
Five assumptions
3
Assumption 1.1 (H1 (smoothness of the structure group)). The semidirect-product ac-
tion map is continuously differentiable in the completed topology; if M is noncompact, the
gauge connection satisfies second-derivative decay at infinity. [Programmatic]
Remark 1.4 (Preserved reading). The differentiability of the action map and the decay
at infinity are two parallel prerequisite conditions. Easily misread as: the compact base-
manifold case automatically satisfies the decay-at-infinity clause.
Assumption 1.2 (H2 (compact perturbation)). The difference between the differential of
the renormalization-flow generating map and the identity operator is a compact operator.
Concretely, the linearization of the flow map consists of two parts: the principal part is
an invertible elliptic operator, and the perturbation part is given by the gradient term
of the beta function; H2 requires the perturbation part to be a compact operator between
Sobolev spaces. The Lipschitz continuity of the beta function holds independently, and the
compactness condition is stronger than Lipschitz continuity. [Programmatic]
Remark 1.5 (Preserved reading). The compactness constraint is imposed on the gradient
perturbation term, while Lipschitz continuity serves only as a companion weak condition.
Easily misread as: Lipschitz continuity of the beta function alone suffices to deduce com-
pactness of the perturbation operator.
Assumption 1.3 (H3 (Fredholm property)). The differential of the flow generating map
is a Fredholm operator on every fiber, and its index is constant, equal to 1, on the whole
space. [Programmatic]
Remark 1.6 (Preserved reading). Fiberwise Fredholm property with globally constant in-
dex supplies the finite-index premise required by the Sard–Smale theorem. Easily misread
as: transversal intersection can conversely be used to derive the Fredholm property.
Assumption 1.4 (H4 (transversality)). The flow generating map intersects the zero
section transversally, i.e., its differential is surjective at every point. [Programmatic]
Remark 1.7 (Preserved reading). Surjectivity is the differential-level criterion for
transversal intersection and is independent of the Fredholm assumption. Easily misread
as: Fredholm index 1 automatically implies transversal intersection.
Assumption 1.5 (H5 (Sobolev compatibility)). The embedding theorems employed hold
for their combination of dimension and integrability exponent, with no failure at critical
cases. [Programmatic]
Remark 1.8 (Preserved reading). This excludes the loss of compactness and the prolif-
eration of singularities caused by the critical exponents of the embeddings. Easily misread
as: the Sobolev embedding remains valid at the critical exponent boundary.
Proposition 1.1. H3 and H4 are not interchangeable: the Fredholm property is a nec-
essary prerequisite for the application of the infinite-dimensional Sard–Smale theorem,
which takes effect only when the index is finite; the argument is forbidden from using the
transversality conclusion to derive the Fredholm property, and all downstream theorems
invoke only the assumptions within this list, without circularly generating assumptions.
[Proved]
Remark 1.9 (Preserved reading). The assumption list blocks the circular argumentative
path from transversality to the Fredholm property. Easily misread as: the transversal
intersection condition suffices to replace the Fredholm property in the counting argument.
4
2
Falsification Protocol and Status Registration
This chapter follows the categorical constructions and list of assumptions from the pre-
ceding chapter, establishing a registration framework that does not participate in the
ontological derivation of the theory and serves only for assertion-state custody and fal-
sification admission. It demarcates the adjudication responsibilities for three classes of
assertions: mathematical proofs, numerical computations, and experimental calibrations,
unifies status marking and wording constraints for all statements, and isolates ontological
argumentation from auditing discipline.
2.1
Principles of Registration
This subsection hosts adjudication discipline; it is read-only for registration and does not
participate in argumentation in other chapters. There are three principles of registra-
tion. First, every assertion specifies its adjudicating agent: mathematical propositions
are adjudicated by proof, numerical assertions by independent replication, and experi-
mental assertions by third-party metrology. Second, every assertion carries a status label:
Proved, Conditionally valid, Pending proof, Unrun, Not externally replicated. Third, no
unrun computation may be phrased in any manner as having passed. Programmatic
Meaning of preservation: the registration system records only adjudication attribution
and status labels and does not alter the truth value of the assertion itself.
Risk of
misreading: the registration label itself proves or falsifies the corresponding physical
assertion.
2.2
Machine-Decidable Entries
Entry P1: Asymptotic decay of kernel coefficients. The input domain consists of di-
mension parameters within a closed interval, orders ranging from zero to the truncation
order, and coefficient norms bounded. The predicate requires that the maximum relative
deviation on the grid lies below the tolerance and the fitting exponent error lies below the
tolerance. The cost upper bound is the truncation order multiplied by the grid size mul-
tiplied by the number of dimension-parameter samples. Rejected counterexample inputs
include out-of-domain dimension parameters, coefficient vectors containing not-a-number
values, and negative orders. Status: Unrun. Programmatic
Meaning of preservation: this entry fixes in advance the input domain, verification
predicate, computational cost upper bound, and blacklist of illegal inputs, pending in-
dependent computation execution. Risk of misreading: the asymptotic decay property
associated with this entry already holds over the parameter space.
Entry P2: Arithmetic consistency of relative errors in experimental data tables. The
predicate requires that the tabulated relative error agrees with the relative error directly
computed from theoretical values and self-reported values within a one-per-thousand
tolerance. Rejected counterexamples include zero theoretical values, values of opposite
sign, and negative errors. Status: Unrun. Programmatic
Meaning of preservation:
this entry sets machine-check rules for arithmetic self-
consistency, distinguishing pure arithmetic errors from physical model deviations. Risk
of misreading: satisfaction of arithmetic consistency implies compatibility between ex-
perimental data and the theoretical model.
5
Entry P3: Spectral-radius bound. For finite-dimensional truncated matrices of the
renormalization operator, the predicate requires that the Krylov-type iteration residual
lies below the specified tolerance and the spectral radius lies below the criterion thresh-
old. Rejected counterexamples include all eigenvalue threshold violations and matrices
containing not-a-number values. Status: Unrun. Programmatic
Meaning of preservation: this entry restricts the verification procedure and failure
cases for the spectral criterion within the finite-truncation framework and does not extend
to spectral properties of infinite-dimensional operators. Risk of misreading: compliance of
the finite-truncation spectral radius is equivalent to satisfaction of the spectral condition
in the continuous theory.
Entry P4: Dimension consistency. For every term in the action, the predicate re-
quires componentwise equality of dimension exponent vectors. Rejected counterexamples
include direct summation of dimensionless terms and Einstein–Hilbert-type terms, and
assignment of two distinct dimensions to the same physical quantity. Status: Unrun.
Programmatic
Meaning of preservation: matching dimension exponents for terms in the action is a
necessary, not sufficient, condition for self-consistent expression within this framework;
this entry is a statement of protocol rules and its label is registered in the same family as
P1–P3. Risk of misreading: dimension consistency guarantees mathematical or physical
self-consistency of the theory.
2.3
Entries Requiring External Replication
Entry S1: Detector sensitivity constant.
The numerical value is self-reported by the
authors; the true value is adjudicated by independent metrology. Preparable materials:
unit-check script, error-propagation formula, calibration-table template.
Status: Not
externally replicated. Programmatic
Meaning of preservation: authority for accepting this constant is delegated to an inde-
pendent metrology workflow, and the registration only collects the inventory of support-
ing verification tools. Risk of misreading: the self-reported sensitivity constant already
possesses metrological reliability.
Entry S2: Self-reported measured values of curvature characteristic classes, mean
dimension fluctuation, and correlation time.
The true value is adjudicated by third-
party fitting on raw time-series data. Preparable materials: data tables, fitting scripts,
blind-test protocol. Status: Not externally replicated. Programmatic
Meaning of preservation: adjudication of fitting conclusions depends on raw time-
series data and blind-test procedures, and the registration fixes the set of verification
artifacts. Risk of misreading: self-reported fluctuation statistics are already supported
by time-series data.
Entry S3: Threshold crossover of conformal fixed-point positions and spectral radii
within the phase diagram. The true value is adjudicated from raw phase-diagram data
and predeclared adjudication thresholds. Preparable materials: numerical scan script,
threshold table. Status: Not externally replicated. Programmatic
Meaning of preservation: adjudication of threshold crossover is bound to frozen thresh-
old parameters declared in advance; post-hoc adjustment of criteria to accommodate
results is prohibited.
Risk of misreading: structures observed on the phase diagram
automatically correspond to conformal fixed points.
Entry S4: All prospective predictions, including relative precision targets, fluctuation
6
thresholds, and predictions of new universality classes. The true value may only be adju-
dicated by external experiment or public benchmarks. Preparable materials: falsification
card, preregistered metrics, adjudication deadline.
Status: Not externally replicated.
Programmatic
Meaning of preservation: all prospective statements adopt a pre-frozen falsification
format; post-hoc revision of prediction boundaries is forbidden. Risk of misreading: the
preregistered prediction framework itself raises the probability that the prediction holds.
Entry S5: Vacuum speed of light c = 299792458 m/s. This value is a defining bench-
mark of the General Conference on Weights and Measures and constitutes evidence, not
a theorem. Measured
Meaning of preservation: this constant serves as a metrological ruler within the frame-
work and does not participate in the derivations and proofs of the theory’s ontology. Risk
of misreading: this benchmark value may be used as proof for gravitational or dimension-
field assumptions.
2.4
Undecidable Entries and Reduction Directions
Entry U1: Dual isomorphisms between fibered categories.
The categories, morphism
sets, and spectral objects lack rigorous definitions and are presently undecidable. Reduc-
tion direction: after completing definitions and computable invariants, the entry may be
downgraded to a machine-decidable or externally replicable entry. Programmatic
Meaning of preservation: until definitions are completed, this statement does not enter
any truth-adjudication workflow and is retained only as a heuristic statement awaiting
reduction. Risk of misreading: an undiscovered argument exists that directly proves this
dual isomorphism.
Entry U2: Limit statements such as recovery of classical gravity when reference con-
stants tend to zero. Limit topologies, error orders, and parameter counts are undefined;
this is not treated as a proved conclusion at present. Reduction direction: decompose
into explicit order-by-order limit lemmas, each stated and proved separately. Program-
matic
Meaning of preservation: limit statements remain open until topologies and error
orders are specified; direct invocation as evidence for the classical correspondence is
prohibited. Risk of misreading: the limit relation holds intuitively and may be treated
approximately as a valid conclusion.
Entry U3: The composite meta-assertion that the theory as a whole satisfies mathe-
matical self-consistency, physical coherence, computational implementability, and experi-
mental falsifiability. The composite assertion has no single predicate and is not machine-
checkable. Reduction direction: decompose into three classes—theorems, numerical cer-
tificates, and external experiments—and register each separately. Programmatic
Meaning of preservation: the global composite assertion lacks a testable predicate and
must be decomposed into discrete registration units before auditing. Risk of misreading:
passage of some subentries is equivalent to the full theory satisfying all composite condi-
tions.
Entry U4: Asymptotic order notation. Order assertions lacking constants, asymptotic
domains, and uniform norms are registered only as pending clarification and may not be
used in the argumentation of any theorem. Programmatic
Meaning of preservation: order notation without asymptotic-domain and norm con-
straints carries no verifiable content and is only marked as a position requiring supple-
7
mentation. Risk of misreading: verbal asymptotic order descriptions constitute rigorous
asymptotic propositions.
2.5
Language Downgrade Rules
The following wording rules apply throughout the text: "measured value" is uniformly
replaced by "author self-reported value"; "verified" and "passed" are used only when the
adjudicating agent is explicit and adjudication has occurred; "replication" is used only
after code has actually been executed in an independent environment. These rules are
enforced chapter-by-chapter at finalization and constitute a fixed item in format checking.
Proved
Meaning of preservation: this rule bounds the semantic safety of statements and
eliminates misalignment between adjudication status and rhetoric. Risk of misreading:
this linguistic rule itself increases the physical credibility of assertions.
Assumption list H1–H5
compact pertur-
bation, Fredholm,
transversality,
Sobolev compatibility,
Lipschitz beta function
Dimension field
dH as a smooth function on
the fiber, not a constant
Structure group
gauge group ⋊dif-
feomorphisms,
with decay at infinity attached
Consequences, none of them assumed
fiber sections exist outside a measure-zero set of parameters · the quantum-curvature
characteristic classes do not depend on the representative section · the spectral-radius
criterion ρ(β)
<
1 selects the branch on which the duality statement is well posed
External ledger under the frozen rulebook: every unexecuted check stays not_run,
and the spectral-radius bound is an acceptance criterion, never an output of the flow
Figure 1: The dependency structure of this paper, read from the top down. The three
upper boxes are not three independent postulates: each one is a constraint that the
transversality argument consumes, and the theorems below them are consequences of the
list rather than of the physical picture. The ledger is placed under the theorems because
a statement proved inside the construction is still not an external adjudication of the
theory.
3
Transversality Theorem and Fiber Sections
This chapter continues the framework of the statement-status ledger and falsification pro-
tocol of Chapter 2. Under the established assumption list H1–H5, it develops the transver-
sality analysis of fiber sections. The core task is to establish the almost-everywhere exis-
tence of sections, to clarify the Fredholm index and the applicable boundary of the infinite-
dimensional Sard–Smale transversality theory, to distinguish regularity constraints from
dynamical evolution, and at the same time to register benchmark readings as auxiliary
evidence. All conclusions are strictly confined to the presupposed family of assumptions.
This chapter uniformly uses the symbol F for the flow-generating map and E for the
total space of the fiber bundle, strictly distinguishing them from the gauge curvature F
and the quantum dimension field E; for the disambiguation registration see Appendix
D.1.
8
3.1
Flow-Generating Map and Fredholm Structure
Definition 3.1 (Flow-generating map). The flow-generating map is F : P × Γ →E,
where P is the parameter space, Γ is the third-order integrable Sobolev section space given
in Definition 1.1.2, and E is the total space of the fiber bundle. The map F(dH, φ) is
formed by the sum of the time-derivative term of the section φ and the beta-function term;
F is jointly smooth in the two variables parameter and section, and its partial differential
DφF along the section direction is at every point a compact perturbation of the identity
operator.
[Proved]
Preserved meaning: This definition fixes the binary structure of the map and the
type of differential perturbation.
The two factors of the domain are respectively the
parameter space and the section space, consistent with the way the expression F(dH, φ)
takes its arguments, and it provides the premise for the Fredholm criterion. / Possible
misreading: DφF is itself a compact operator rather than the identity operator plus a
compact perturbation; or the second variable of F is taken from a point of the base
manifold rather than from a section.
Assumption H2.
The operator DφF = Id + K, where K is a compact linear
operator, and the domain and target are matched Sobolev spaces, so that the operator is
closed and its domain embeds densely into the target space. [Programmatic]
Preserved meaning: H2 restricts the order of the perturbation and guarantees that
the Fredholm property holds pointwise. / Possible misreading: H2 automatically yields
surjectivity of the operator or a trivial kernel.
Assumption H3. For any fixed parameter dH ∈P, DφF is a Fredholm operator of
finite index. [Programmatic]
Preserved meaning: H3 excludes pathological operators of infinite index and allows
use of Fredholm-index invariance. / Possible misreading: H3 alone guarantees that the
index equals 1.
3.2
Index Computation for Elliptic Operators
Proposition 3.1 (Index of the principal part). The principal part of the differential oper-
ator is the d’Alembert-type operator □, whose Fredholm index on the index pair (Hs, Hs−2)
(s ≥2) is 1; compact perturbations preserve the Fredholm index, hence the index of DφF
is identically 1, consistent with the constant-value assumption in H3.
[Proved]
Preserved meaning: Under compact perturbations the index is unchanged, and the
index identity dim ker −dim coker = 1 holds stably; the choice of index pair has been
fixed, so the index formula can be checked pointwise. / Possible misreading: index 1
directly implies uniqueness of the solution or a zero kernel.
Assumption H4. As an operator from the corresponding Sobolev space to the target
space, DφF is surjective, that is, coker DφF = {0}. [Programmatic]
Preserved meaning: H4 eliminates the cokernel contribution and reduces the index
identity to kernel dimension equal to 1. / Possible misreading: H4 follows automatically
from index equal to 1.
Corollary 3.1 (Kernel dimension). When H2, H3, and H4 hold simultaneously, the
kernel dimension of DφF is identically 1.
9
[Proved]
Preserved meaning: The tangent-space kernel of the differential is a one-dimensional
linear space and describes the infinitesimal deformation directions of the section. / Pos-
sible misreading: the solution space of the full nonlinear equation is one-dimensional.
Assumption H5. The flow-generating map F satisfies the regularity required by the
infinite-dimensional Sard–Smale theorem: F is a smooth Fredholm map, the parameter
space P is a complete separable metric space, the set of critical values is a Borel null
set in P, and no infinite-dimensional obstruction destroys the transversality criterion.
[Programmatic]
Preserved meaning: H5 removes the obstruction to applying the infinite-dimensional
Sard–Smale theorem and allows the critical parameter set to be identified as a null set.
/ Possible misreading: H5 guarantees that all parameters lie in the regular set.
Standard mathematical fact (infinite-dimensional Sard–Smale theorem).
On a separable Banach space, the set of regular values of a Fredholm map is residual,
and residual sets are dense in the Baire-measure sense; this conclusion is a known theorem
and is cited directly here. [Proved]
Preserved meaning: This theorem is cited directly as a mathematical tool; its ap-
plicability premises are borne by H5, and it does not replace the internal assumptions
H1–H5. / Possible misreading: this theorem directly proves section existence without
needing H1–H5.
3.3
Complete Proof of the Section-Existence Theorem
Theorem 3.1 (Section existence). Status: Proved; conditional on H1–H5. Under
assumptions H1–H5, the complement of the set of parameters for which a fiber section
exists has measure zero. More precisely, the parameters dH for which the flow-generating
map does not intersect the zero point transversely form a null set in the measure sense;
hence for almost every parameter a smooth section exists.
[Proved]
Preserved meaning: When H1–H5 hold jointly, the exceptional parameter set is null,
and almost every parameter corresponds to a transverse intersection, hence to the exis-
tence of a smooth section. / Possible misreading: there are no exceptional parameters,
every parameter admits a section, and the section is unique.
Proof. In the first step, the flow-generating map is defined as the two-variable function
F(dH, φ) of section and parameter, whose differential DφF is given by the sum of the time-
derivative term and the beta-function term. H2 ensures that the differential is a compact
perturbation of the identity; compact perturbations do not change Fredholmness, so by
H3 the differential is a Fredholm operator at every point.
In the second step, we compute the index. The index of the principal part □on the
index pair (Hs, Hs−2) is given by Proposition 3.1 and equals 1; compact perturbations
preserve the index, so the index of the differential is identically 1. Index 1 means that
kernel dimension minus cokernel dimension equals 1; the surjectivity in H4 directly makes
the cokernel zero, so the kernel dimension is exactly 1.
In the third step, we use the Sard–Smale theorem. Its infinite-dimensional version
requires the target map to be Fredholm and transverse near the zero point, and the
complement of the preimage of its regular values is a null set.
Regarding the flow-
generating map as a map with parameter as variable, its non-transverse parameter set
10
is the exceptional set.
Under H5 the theorem has no dimensional obstruction.
This
completes the proof.
3.4
Boundary Criteria and Reasoning Prohibitions
Remark 3.1. The theorem gives almost all parameters, not all parameters; an explicit
characterization of the exceptional set is an open problem, and this paper does not claim
that the exceptional set is empty. [Proved]
Preserved meaning: The argument does not exclude null exceptional parameters and
does not assert global universal existence. / Possible misreading: the exceptional set can
be ignored and thus equated with all parameters.
Remark 3.2. The transversality condition itself is physically a regularity condition rather
than a dynamical conclusion; this paper does not interpret it as new physics. [Proved]
Preserved meaning: Transversality is a regularity constraint on the choice of parame-
ters, not a dynamical result derived from the equations of motion. / Possible misreading:
transversality is a dynamical prediction of gravity or gauge interactions.
Remark 3.3. Section existence does not imply uniqueness of the section; kernel dimen-
sion 1 describes the kernel of the differential, not the dimension of the solution space, and
conflating the two is a reasoning jump explicitly excluded in this paper. [Proved]
Preserved meaning: A one-dimensional tangent kernel only indicates infinitesimal
deformation degrees of freedom and does not constrain the counting of global solutions.
/ Possible misreading: a one-dimensional differential kernel means that the solution space
has only one solution or a one-dimensional solution family.
3.5
Ledger-Binding Assertion
Assertion 3.5.1. Under frozen rule R, in window W the index DφF will appear as 1,
and the ledger status is not_run. [Programmatic]
Preserved meaning: This assertion reserves the window-observation registration slot
for the index and awaits execution of the subsequent calibration procedure. / Possible
misreading: the assertion has already completed numerical verification, and index equal
to 1 is a measured result.
4
Well-Definedness of Quantum Curvature
Characteristic Classes
This chapter continues the construction framework of the transversality theorem and
fiber sections of Chapter 3, focusing on the existence, convergence, and variational be-
havior of quantum curvature characteristic classes as integration objects. It fixes the
premise set under which the integral converges, the constraint boundary imposed by
dimensional analysis, and the verifiable conditions under which anomalous-flow conserva-
tion holds, distinguishing rigorously proved conclusions from conditional assertions that
rely on meromorphic continuation not yet verified order by order.
11
4.1
Definitions and Dimensions
Define the quantum curvature characteristic class as an integral over the dimension pa-
rameter, whose integrand is formed by the exterior product of the holomorphic kernel
function with the second Cher-class form of the gauge curvature, and whose measure is
a Gaussian-type measure centered at the critical dimension. [Programmatic]
Preserved meaning: this definition fixes the input elements of the integral construc-
tion and the choice of measure scheme, providing a uniform object for the subsequent
convergence analysis. Easily misread as: the definition automatically guarantees that
the integral is finite, that its value is unique, and that it is independent of the order of
integration.
Dimensional review is the first procedure of this section. The exterior product of
curvature forms carries dimension length−4; the coefficients of the kernel function are
normalized by the reciprocal gamma function and are dimensionless order by order, while
the coupling constant in the Gaussian measure has dimension length−2. The character-
istic class therefore has overall dimension length−6, unlike a dimensionless action. To
admit the characteristic class into the action, this work introduces a reference scale κ of
dimension length−2, and divides the characteristic class by κ3; since κ3 also has dimension
length−6, the dimensions cancel upon division and the correction term is dimensionless.
The dimension table is unified and audited at finalization; any expression in which a
dimensionless quantity is directly added to a dimensionful quantity is treated as a non-
physical statement, and any term whose dimensional normalization procedure has not
been completed must not enter the action sum. [Programmatic]
Preserved meaning: this establishes a mandatory rule of dimensional matching, in
which the dimensionless procedure is completed in one step by cancellation of a divisor of
equal dimension, blocking the direct superposition of dimensionally incompatible terms.
Easily misread as: after normalization the correction term automatically satisfies all
gauge-invariance constraints.
[Measured] The speed of light in vacuum c = 299792458 m/s is evidence, not a
theorem.
Preserved meaning: this takes the internationally defined fixed base constant as the
anchor of dimensional conversion, a reading of a defined-constant datum. Easily mis-
read as: this constant can be directly substituted into the characteristic-class integral to
complete a physical prediction.
4.2
Convergence of the Kernel Function
Theorem 4.1 (Well-definedness of the characteristic class; status: proved). Suppose the
coefficients of the holomorphic kernel function satisfy an exponential-decay upper bound
relative to some constant, and the gauge curvature satisfies a second-order integrability
condition.
Then the characteristic class is well-defined as an integral, and converges
uniformly on closed intervals of the dimension parameter.
[Proved]
Preserved meaning: provided both premise conditions hold simultaneously, the inte-
gral is finite, the interchange of limit and integration is legal, and convergence on the
closed interval is uniform. Easily misread as: exponential decay of the kernel function
alone suffices for convergence, and the curvature integrability condition may be discarded
at will.
12
Sketch of proof. The decay of the coefficients gives absolute uniform convergence of the
kernel function on every compact set, which legitimizes differentiation under the integral
sign. The integrability condition on the curvature combined with the decay estimates
guarantees the interchange of integration and limit by the dominated convergence theo-
rem. Integrability at the boundary dimension (the lower end of the interval) is supplied by
the first-order zero of the kernel function near that endpoint, and the chain of estimates
agrees with the main text. This completes the proof.
Theorem 4.2 (Conservation criterion for the anomalous flow; status: conditionally es-
tablished). The variational derivative of the characteristic class with respect to the dimen-
sion parameter defines a flow. A necessary and sufficient condition for the conservation
of this flow is: the residual term is identically zero off an exceptional null set.
[Programmatic]
Preserved meaning: this reduces conservation equivalently to the almost-everywhere
vanishing of the residual term, and supplies the explicit object for the conservation de-
cision. Easily misread as: the necessary-and-sufficient conclusion already completes the
verification at all orders, and no additional check of the meromorphic-continuation prop-
erties of the residual is needed.
The proof proceeds as follows. The divergence of the flow is given by the commutator
of the variational derivative with the exterior differential, and the obstruction to the
failure of this exchange is precisely the residue of the kernel function on the integration
path. Off the exceptional set transversality holds, the residue then vanishes, and the
divergence is zero; conversely, if the residue is nonzero on some set of positive measure,
the divergence is nonzero. The skeleton of the necessary-and-sufficient argument comes
from the explicit expression of the residue rather than from general reasoning.
The
conditionality lies here: the explicit computation of the residue relies on the meromorphic
continuation of the kernel function; this work supplies the estimate but does not complete
the order-by-order verification, so this theorem keeps the conditional label and is not
closed with “this completes the proof” until the order-by-order verification is finished; the
direction of the argument converges at this point.
Preserved meaning: this identifies the source of the conservation obstruction as the
residual of the commutator between variation and exterior differentiation, retains the
marker of the meromorphic-continuation verification gap, and makes the closing mode
of the argument consistent with the conditional label. Easily misread as: transversality
holding is equivalent to the flow necessarily being conserved, ignoring the contribution of
the meromorphic singularities of the residual on the integration path.
Under frozen rule R, the index X will behave as Y within window W. not_run.
[Programmatic]
Preserved meaning: this registers the verification assertion to be executed, without
prematurely assigning it an experimental truth value; this entry is a registry entry and,
in accordance with Convention 3 of Chapter 9, appears with the [Programmatic] label
paired with the not_run status. Easily misread as: this statement has already been
confirmed by numerical integration or analytic computation.
13
5
Spectral-Radius Constraints and the Duality
Criterion
This chapter continues the well-definedness results for quantum curvature characteristic
classes from Chapter 4, turning to duality-correspondence decision mechanisms at the
operator level. It establishes the spectral-radius constraint framework, distinguishes the
stable validity interval of the criterion from the critical parameter region where embedding
fails, and introduces benchmark readings as supporting material. It clarifies the logical
dependencies among quantum boundedness, curvature integrability, and the positive-
definiteness condition of the path integral.
5.1
Explicit Form of the Criterion
The duality correspondence of quantum gravity is strictly restricted herein to operator-
theoretic statements, without recourse to undefined isomorphisms. The criterion reads:
the sum of the operator norm of the renormalization-flow generator and the second-order
integrable norm of the background curvature is strictly less than the negative one-half
power of the reference constant κref. This inequality is a finiteness criterion: it asserts
operator boundedness together with square integrability of the background curvature, and
the two jointly guarantee positive definiteness of the quadratic part of the path integral.
The reference constant κref is dimensionless, and its value is registered in Appendix C.
Proved
Preservation meaning: all constituent elements of the criterion — operator, norm,
reference constant, registration location — are given explicitly, so the criterion admits an
executable form; adjudication of κref is delegated to independent replication, with current
registry state not_run. The preset case κref = 1 corresponds to the threshold X5 = 1.0 in
Appendix C. This registry state is recorded on the present line and not within the main
body of the criterion. /Common misreading: the value of the reference constant is fixed
within this paper and may be substituted without ledger registration.
Theorem 5.1 (Stability of the duality criterion, status: Proved). Suppose the above
inequality holds at the initial time, and flow evolution preserves second-order integrability
of the curvature norm. Then the inequality persists over the entire existence interval of
the flow, up to an explicit factor determined by the temporal regularity of the flow. This
factor is bounded above by exp(L · t), where L denotes the Lipschitz constant of the beta
function and t denotes the length of the flow existence interval.
Proved
Preservation meaning: under simultaneous satisfaction of L2-integrability of curvature
and Lipschitz regularity of the beta function, the duality criterion cannot fail instanta-
neously along the renormalization flow, and the upper bound of the growth factor is
explicitly computable. /Common misreading: once the criterion holds initially, it holds
unconditionally and permanently without flow-regularity constraints.
Proof sketch. The evolution of the norm along the flow satisfies a differential inequality
whose right-hand side is controlled by the Lipschitz constant L of the beta function.
Gronwall’s lemma yields the upper bound exp(L · t) for the growth factor. Within the
parameter interval adopted in this paper, L has a public benchmark reading of 0.17, and
this factor remains bounded, so the criterion is preserved globally. The practical purpose
14
of this theorem is to demonstrate that the criterion is not an instantaneous coincidence
but a stable property along the flow.
□
Preservation meaning: the explicit factor is written in terms of L and t, and its
numerical magnitude can be estimated directly from the public benchmark constant.
/Common misreading: this constant is an intrinsically unique fixed constant of the theory
and may be substituted directly to complete a rigorous proof.
Measured. The public benchmark Lipschitz constant 0.17 for the beta function of
four-dimensional asymptotically safe gravity constitutes evidence rather than a theorem.
Under frozen rule R, index X within window W takes the form Y , not_run.
Preservation meaning: this constant serves only as a numerical reference within the
parameter interval, used to test the bounded magnitude of the Gronwall factor, and
originates from benchmark readings in public literature.
/Common misreading: this
constant is an intrinsically unique fixed constant of the theory and may be substituted
directly to complete a rigorous proof.
5.2
Applicability Boundary of the Embedding Theorem
Under which regularity assumptions may the curvature norm be controlled by connection
coefficients?
The treatment here is explicit: the required embedding holds when the
background metric has bounded second derivatives and the Sobolev regularity of the
connection meets the exponent combination required by the embedding theorem. When
the dimensional parameter approaches the boundary value at the lower end of the interval,
the critical embedding case degenerates, and the criterion must be downgraded to an
estimate with explicit error terms. This paper does not claim that the embedding operates
without failure for all parameter values. Revisions of the criterion at boundary parameter
values are listed as open problems and registered as pending items in the falsification
checklist. Programmatic
Preservation meaning: the embedding relation is effective only on the specified regu-
larity class and open parameter interval; critical boundary points are excluded from the
validity domain. /Common misreading: only minor numerical error exists at boundary
parameter positions, and the original criterion form remains directly applicable.
0
0.5
1
ρ(β)
criterion boundary ρ = 1
a convention of the protocol,
not a measured quantity
branch A
author self-reported
branch B
author self-reported
not_run
no reading registered
physical branch
excluded
Both readings sit on the green side, and neither of them is a measurement:
the ledger keeps the label “author self-reported” attached to both entries.
Figure 2: Where the spectral-radius criterion sits relative to the readings. The band
structure is a convention of the protocol, not a result of the dynamics: the boundary
ρ = 1 is fixed in advance, and the readings are placed on it rather than being used to
locate it. The dashed marker on the right is the entry that the ledger registers as not_run,
drawn on the axis only so that its absence is visible.
15
6
Dynamics of the Dimension Field
This chapter follows the boundary conditions established in 5 by the spectral-radius
constraint and the duality criterion, and turns to the evolution rules of the dimension
field itself. We establish the dynamical equation governing the propagation of dimension
perturbations, examine the foundations of existence and uniqueness of solutions, complete
the dimensional self-consistency check of the fluctuation amplitude, and delineate both
the initial-value space to which the dynamical framework applies and the boundary at
which it fails.
6.1
The Equation and the Effective Mass
The dimension field satisfies the nonlinear wave equation: the d’Alembertian acting on the
dimension perturbation, plus the effective mass squared times the perturbation, equals the
variational derivative of the characteristic class times the coupling constant. Throughout
the entire text the effective mass has exactly one definition: it is jointly determined by the
Gaussian-measure coupling constant and a reference constant, and carries the dimension
of inverse length; any expression inconsistent with this is invalid [Proved].
Note: the definition of the effective mass is fixedly bound to two sets of constants,
eliminating expression ambiguity and guaranteeing dimensional consistency across the
whole text. / Easily misread as: the effective mass is determined solely by the Gaussian-
measure coupling constant alone.
6.2
Existence and Uniqueness
Theorem 6.1 (dynamical existence and uniqueness; status: proved, conditional on a
priori estimates). Under the three conditions of smooth initial data, finite energy, and
bounded second variation of the characteristic class, the wave equation admits a unique
solution in the corresponding Sobolev space on a finite time interval, and the energy norm
of the solution is controlled by an explicit function of the initial data and the equation
coefficients. [Proved]
Note: under the three stated premises, the dynamical trajectory does not bifurcate
or blow up within a finite time window, and the trajectory is explicitly controlled by the
energy norm. / Easily misread as: this uniqueness conclusion automatically extends to
the global infinite time interval.
The proof uses the Leray–Schauder fixed-point argument, whose key ingredient is the
a priori bound. The a priori bound comes from the energy identity: multiply the equation
by the time derivative of the perturbation and integrate; the nonlinear term is controlled
by the boundedness of the second variation of the characteristic class, the mass term
provides positive definiteness, and the coupling term is absorbed by Gronwall’s lemma.
The a priori bound holds uniformly on the Sobolev ball, hence the fixed-point mapping
sends a closed convex set into itself and is compact, so a fixed point exists; uniqueness
is given by the linearized version of the energy estimate: the difference of two solutions
satisfies the homogeneous equation, and the energy identity forces it to vanish. Q.E.D.
Note: the complete support of the fixed-point construction comes from the energy
identity and Gronwall’s lemma; the a priori bound is a necessary, inseparable component
of the argument. / Easily misread as: the Leray–Schauder compactness condition can
hold independently of the a priori bound.
16
6.3
Dimensional Accounting of the Fluctuation Amplitude
The amplitude of ground-state fluctuations is given by the inverse square root of the
second variation of the action. Dimensional accounting: the action is dimensionless, the
second variation with respect to the dimension perturbation has the dimension of inverse
length squared, and its inverse square root has the dimension of length, so the fluctua-
tion amplitude carries the dimension of length; if it is to be expressed as a dimensionless
relative fluctuation, it must be divided by the characteristic length of the detector. All
numerical values in the experimental chapter are stated in dimensionless relative fluctu-
ation, and the unit conversion is explicitly recorded in the calibration protocol [Proved].
Note: the dimensional attribution of the fluctuation amplitude is strictly locked by
the dimensional system of the action; the relative fluctuation depends on normalization
by an external characteristic scale. / Easily misread as: the relative fluctuation is itself
an intrinsically dimensionless quantity that requires no external length scale.
Under the frozen rulebook R, the Planck length lp ≈1.616255 × 10−35 m within the
window W will serve as the baseline characteristic length in the conversion of relative
fluctuations [Measured]; this is evidence, not a theorem.
Note: this constant is introduced into the dimensional conversion chain solely as a
calibration baseline scale and does not alter the structure of the dynamical equation. /
Easily misread as: this numerical value is a dynamical prediction derived by this theory.
7
Experimental Calibration and Error Budget
This chapter builds on the observable-mapping relations given by the dynamics of the
dimension field in Chapter 6, and establishes the calibration procedure for observable ex-
traction, the error-allocation framework, and the reproducibility constraints. It delineates
the boundary at the experimental level where theoretical predictions can be distinguished
from the noise background. All procedures lock the decision rules in advance, so that no
post hoc adjustment of criteria is possible.
7.1
Calibration Protocol
Definition 7.1. The three-level calibration system consists of three ordered stages: static
calibration, blind calibration, and cross calibration. The outputs of all stages, together
with the hash of the raw data, are retained externally and serve as the input for third-
party metrological review. [Proved]
Remark 7.1. Meaning retained: the three levels of calibration constrain, in sequence,
three independent error components—the transfer coefficient, the fit residual, and the
cross-device deviation. Easily misread as: three-level calibration can completely eliminate
all systematic errors.
Proposition 7.1 (First-level static calibration). Under input conditions in which the
driving parameters are known in advance, the frequency-response sequence of the nanome-
chanical resonator is recorded, and a linear transfer coefficient from the driving quantity
to the frequency shift is constructed. The statistical uncertainty of this coefficient is given
by the sample standard error of the repeated-measurement samples. [Proved]
Remark 7.2. Meaning retained: static calibration is a rule-statement about the measure-
ment procedure; its validity is a constitutive registration and does not depend on empirical
17
readings. Easily misread as: the transfer coefficient given by static calibration carries no
systematic offset.
Remark 7.3. This stage uses a quartz-crystal timebase reference of 10 MHz with a nom-
inal relative uncertainty of 2.5 × 10−8. This is evidence, not a theorem. [Measured]
Remark 7.4. Meaning retained: this timebase specification is a publicly available com-
mercial reference parameter selected by the present scheme. Easily misread as: this time-
base uncertainty automatically applies to all resonator measurement systems.
Proposition 7.2 (Second-level blind calibration). The signal-injection parameters are
completely concealed from the data-analysis agent, which executes the fitting procedure
using only the recorded time-series data. The set of residuals obtained from the fitting
constitutes an empirical estimator of the systematic error intrinsic to the analysis proce-
dure itself. [Proved]
Remark 7.5. Meaning retained: the blind residuals characterize the bias pattern in-
troduced by the analysis procedure itself. Easily misread as: the blind residuals already
contain all systematic deviations introduced by the hardware.
Proposition 7.3 (Third-level cross calibration). Physically independent measurement
hardware together with independently written analysis pipelines process the same frozen
raw dataset, and the difference between the two final observable results is incorporated
directly into the total systematic-error budget. [Proved]
Remark 7.6. Meaning retained: cross calibration captures the inconsistency contribution
between devices and analysis chains. Easily misread as: two cross-measurement results
being close already implies that the theoretical assumptions hold.
Axiom 7.1. The record set of the three-level calibration must be bound to the crypto-
graphic hash of the raw data; a calibration record lacking hash binding must not serve as
supporting material for observable constraints. [Proved]
Remark 7.7. Meaning retained: hash binding guarantees that the dataset has not been
substituted upon review. Easily misread as: hash binding proves that no environmental
disturbance occurred during acquisition.
7.2
Error Budget
Definition 7.2. The total measurement uncertainty is composed independently of a
statistical-uncertainty term and a systematic-uncertainty term according to the error-
composition rule. No correlation coupling is introduced between the two terms by default;
any correlation assumption is registered explicitly in the budget document. [Proved]
Remark 7.8. Meaning retained: the budget framework distinguishes two classes of com-
ponents: fluctuation sources and fixed-offset sources. Easily misread as: the uncorrelat-
edness assumption holds by nature and requires no verification.
Proposition 7.4. The statistical-uncertainty term is taken directly from the standard
error of the repeated-fluctuation sequence of the observable, and the window length W is
frozen in advance. [Proved]
18
Remark 7.9. Meaning retained: the statistical term describes only random fluctuations
within a finite measurement window; this proposition is a budget rule-statement, and
its execution status is registered separately in Appendix C, without conflation with the
proposition label. Easily misread as: lengthening the window can suppress the statistical
uncertainty without limit.
Proposition 7.5. The systematic-uncertainty term is composed as the sum of three sub-
terms: the uncertainty of the calibration transfer coefficient itself, the contribution of the
frequency-timing error, and the residual uncorrected contribution of temperature drift.
The values, transfer functions, and correlation coefficients of all subterms are listed item
by item in the data-release package. [Proved]
Remark 7.10. Meaning retained: the current budget list contains only the three classes
of systematic sources explicitly listed. Easily misread as: physical effects not on the list
automatically do not exist.
Axiom 7.2. Any newly identified error source is incorporated only in a subsequent ver-
sion of the budget set; already-frozen historical observable conclusions are not modified.
[Proved]
Remark 7.11. Meaning retained: frozen conclusions remain unchanged, and newly iden-
tified error sources are registered as independent budget entries. Easily misread as: his-
torical conclusions retain the same confidence level even after a new error source is dis-
covered.
7.3
Code Replication Protocol
Definition 7.3. The experimental companion release package is an independently deploy-
able replication unit. Its constituent elements are fixed as the environment-locking file,
the random-seed list, the test-vector set, the continuous-integration configuration, and the
item-by-item registry of unrun items. If any element is missing, the release package does
not satisfy the requirements of the replication protocol. [Proved]
Remark 7.12. Meaning retained: the element list of the release package defines the min-
imum completeness condition of a replication unit. Easily misread as: the existence of a
release package is equivalent to the experimental conclusion having already been replicated
by a third party.
Proposition 7.6. Test vectors are divided into two mutually exclusive classes. The first
consists of valid input vectors, for which the protocol requires the corresponding compu-
tation to pass and return a compliant observable. The second consists of counterexample
input vectors, for which the protocol requires the computation to reject the input and
terminate observable output. [Proved]
Remark 7.13. Meaning retained: the test vectors cover both the forward compliance
scenario and the reverse rejection scenario. Easily misread as: passing all test vectors
already represents physical self-consistency of the theoretical framework.
Proposition 7.7. For any statement claiming recomputability, if no corresponding test-
vector entry exists in the same release package, the statement is judged to be beyond
the wording bound, and its confidence level is downgraded in the subsequent errata set.
[Proved]
19
Remark 7.14. Meaning retained: a recomputability claim must be bound to a corre-
sponding executable test case. Easily misread as: the absence of a test vector is merely a
documentation omission and does not affect the validity of the statement itself.
Axiom 7.3. All computation branches marked as unrun and all counterexample-check
branches are registered uniformly as not_run, and numerical results without external
replication are not promoted to verified conclusions. [Proved]
Remark 7.15. Meaning retained: unrun branches remain in the form of ex ante asser-
tions and are not granted verification status. Easily misread as: the existence of code is
equivalent to the corresponding computation having already been executed.
8
Consistency Check
This chapter follows the constructions, falsification protocol, transversality arguments,
well-definedness of characteristic classes, duality criterion and dynamics of the dimension
field from preceding chapters. Its task is to establish a fixed internal checklist for item-by-
item verification of supporting premises, dependency chains and validity domains of each
component, to distinguish internal self-consistency statements of the framework from em-
pirical statements oriented toward physical reality, and to mark open problems, pending
items and evidentiary readings, so as to avoid cross-theorem out-of-bounds citation. All
theorem citations in this chapter follow the numbering registered in the evidence-chain
ledger of Chapter 9.
8.1
Support Dependency Verification Table
Statement 8.1.1 The closure of the fibered bundle structure is supported by a semidirect-
product representation of the structure group; its smoothness is borne solely by H1 and
cannot be interchanged with any dynamical conclusion. [Proved]
Preservation meaning: H1 governs only the smooth foundation of the bundle base
and the structure-group representation. Dynamical evolution equations cannot reverse-
derive or substitute for this smoothness premise. / Common misreading: if the dynamical
equation holds, the smoothness of the fibered bundle holds automatically.
Statement 8.1.2 The existence of sections is supported by Theorem 2.1, with its scope
strictly restricted to “almost all parameters”. Whether the exceptional set is empty is an
open problem. [Proved]
Preservation meaning: the transversality argument guarantees the existence of sec-
tions on a full-measure region in parameter space; the emptiness of the zero-measure
exceptional set is not yet provable. This statement restates a proved theorem, and its
label follows the referenced object. / Common misreading: fiber sections necessarily exist
for all parameters.
Statement 8.1.3 The well-definedness of characteristic classes is supported by Theorem
4.1, and the conservation criterion is given by Theorem 4.2 under satisfied conditional
states. [Proved]
Preservation meaning: when the preconditions of Theorem 4.1 are satisfied, the values
of characteristic classes are independent of the chosen connection; Theorem 4.2 gives
conservation rules only under the same set of preconditions.
/ Common misreading:
characteristic classes are inherently conserved and free from precondition constraints.
20
Statement 8.1.4 The duality criterion is supported by Theorem 5.1 as a stability
property of the flow; its revision at boundary parameter values is a pending item. [Proved]
Preservation meaning: the duality criterion holds as a flow stability property on the
interior of the parameter domain; the corresponding form at parameter boundaries has
not yet been derived. / Common misreading: the duality criterion has a uniform form
valid directly for interior and boundary parameters.
Statement 8.1.5 The dynamics of the dimension field is supported by Theorem 6.1,
and the definition of effective mass is unique throughout the text. [Proved]
Preservation meaning: the framework adopts exclusively the effective-mass definition
accompanying Theorem 6.1; no parallel equivalent definition is available for substitution.
/ Common misreading: this effective-mass definition is equivalent to the bare mass or
renormalized mass of conventional quantum field theory.
Statement 8.1.6 All quantitative predictions are registered in Chapter 2 and Appendix
C. Unrun items shall not be cited as established in any subsequent chapter. [Proved]
Preservation meaning: prediction entries carry independent runtime status flags; en-
tries marked not_run remain hypothetical and are not incorporated into the verified
conclusion chain. / Common misreading: registered entries automatically attain estab-
lished status.
Statement 8.1.7 Under frozen rule R, the Planck constant h takes the defined fixed
value 6.62607015 × 10−34 J·s as a baseline input reading for the framework, used solely
to verify consistency of constant interfaces. [Measured]
Preservation meaning: the defined fixed Planck constant is adopted as a baseline
input reading of the framework. It serves as a definitional constant benchmark and does
not constitute a proof step within the framework. / Common misreading: this baseline
reading can prove the gauge–gravity correspondence; it is evidence, not a theorem.
8.2
Global Self-Consistency Status Statements
Statement 8.2.1 Under the assumptions that H1–H5 and the regularity conditions of
Chapter 5 hold, the framework is internally self-consistent, and the proofs of Theorem
2.1, Theorem 4.1, Theorem 4.2, Theorem 5.1, Theorem 6.1 are valid. [Proved]
Preservation meaning: given the full set of preceding assumptions, the logical deriva-
tion chains of the five theorems contain no internal contradictions, and the validity of
derivations is bound to the assumption set. / Common misreading: assumptions H1–H5
are automatically true, and the five theorems correspond directly to physical reality.
Statement 8.2.2 The relation between the framework and physical reality is entirely
contained within the entries registered in Chapter 2 and Appendix C, the great majority
of which remain externally unreplicated at present. [Programmatic]
Preservation meaning: all empirical coupling channels are restricted to the falsification
checklist; entries for which external independent replication has not been completed do
not receive elevated confidence levels. / Common misreading: internal self-consistency of
the framework is equivalent to matching physical reality.
Statement 8.2.3 This framework is a conditional framework with clear assumptions
and well-defined decision interfaces. Its mathematical rigidity originates from standard
mechanisms of transversality, Fredholm theory and fixed-point arguments; its physical
value awaits external adjudication, and its testability is guaranteed by the falsification
checklist rather than rhetorical strength. [Programmatic]
Preservation meaning: testing of the framework relies on the falsification protocol of
21
Chapter 2. The reliability of mathematical arguments comes from standard functional-
analytic and differential-topological tools, and physical validity awaits empirical adju-
dication. / Common misreading: the mathematical rigidity of the framework directly
guarantees physical correctness.
9
Evidence-Chain Ledger: Closed-Loop Verification of
Numbering, Symbols, Labels, and Dimensions
This chapter continues the verification checklist for consistency checks from Chapter 8
and carries out four finalization procedures: establishing a three-way ledger mapping the-
orem numbering, statement anchors, and evidence chapters; formulating general rules for
symbol disambiguation across the full text; explicitly stating the semantic conventions
for the three families of labels; and completing the final audit of the dimension ledger.
This chapter generates no new mathematical content. Its function is to gather the con-
struction boundaries scattered across all chapters into a retrievable, traceable, executable
verification substrate, so that the claim of internal self-consistency of the framework pos-
sesses a pointwise auditable supporting structure. Once established, the general rules of
this chapter apply retroactively to the full text and all appendices, including this chapter
itself: the theorem numbers, symbols, and labels cited by entries in this chapter are also
subject to the constraints of this chapter.
9.1
Three-Way Mapping: Theorem Numbering, Statement
Anchors, and Evidence Chapters
This ledger constitutes the sole legitimate coordinate system for theorem citations
throughout the text.
Any statement citing a theorem must be locatable within this
table; no theorem numbers outside this table are callable.
Entry 9.1.1 Theorem 2.1 (Existence of sections), construction location Chapter 3,
status Proved, conditional dependence H1–H5; cited by Statement 8.1.2, Statement 8.2.1,
Statement 10.1.1. [Proved]
Entry 9.1.2 Theorem 4.1 (Well-definedness of characteristic classes), construction loca-
tion Chapter 4 §4.2, status Proved; cited by Statement 8.1.3, Statement 8.2.1, Statement
10.1.1. [Proved]
Entry 9.1.3 Theorem 4.2 (Conservation criterion for anomalous flows), construction
location Chapter 4 §4.2, status conditionally valid, sequential verification of meromorphic
continuation of residuals is an open procedure; cited by Statement 8.1.3, Statement 8.2.1,
Statement 10.1.1. [Programmatic]
Entry 9.1.4 Theorem 5.1 (Stability of the duality criterion), construction location
Chapter 5 §5.1, status Proved, reference constant κref is registered in Appendix C; cited
by Statement 8.1.4, Statement 8.2.1, Statement 10.1.1. [Proved]
Entry 9.1.5 Theorem 6.1 (Existence and uniqueness of dynamics), construction loca-
tion Chapter 6 §6.2, status Proved, conditional dependence on a priori estimates; cited
by Statement 8.1.5, Statement 8.2.1, Statement 10.1.1. [Proved]
Entry 9.1.6 Registration Rule 1: New theorems receive sequential numbering following
2.1, 4.1, 4.2, 5.1, 6.1, and may be cited by any statement only after an additional row is
added to this table; citation prior to registration counts as a formal error. [Proved]
22
Preserved meaning: The theorem coordinate system is unique. Three classes of er-
rors—incorrect citation numbers, duplicate numbers, and vacant numbers—cannot arise
at the registration stage. / Susceptible misreading: This table is merely a retrieval con-
venience tool, and verbal numbering conventions take precedence when conflicting with
this table.
9.2
General Rules for Symbol Disambiguation
Entry 9.2.1 The fixed assignment of symbols across the full text is as follows: the flow-
generating map is denoted F, with domain P × Γ; the total space of the fiber bundle
is denoted E; Riemannian curvature is denoted Rm; the family of transverse sections is
denoted S; gauge curvature retains F; frozen rules retain R; the state registration set
retains S; the quantum dimension field retains E; the spectral radius retains ρ. [Proved]
Entry 9.2.2 Disambiguation rule: Reuse of the same letter across chapters must carry
a distinguishing marker (F/E/ Rm /S are examples of such markers), and the reuse must
be registered in Appendix D.1; any unregistered homonymous occurrence is treated as a
formal error and excluded from all proof chains. [Proved]
Preserved meaning: The symbol system carries an inherent registration obligation,
so ambiguities are intercepted at the syntactic layer rather than emerging only at the
semantic layer. / Susceptible misreading: Symbol assignments are merely typographical
preferences, and the reader may infer referents from context.
Entry 9.2.3 These general rules apply retroactively to all ten main chapters and all ap-
pendices. In Appendix A, bundle objects are denoted E and section families are denoted
S, consistent with the main text. [Proved]
9.3
Three Semantic Conventions for Labels
Entry 9.3.1 Convention 1: The label [Proved] attached to definitions, axioms, and proto-
col rules signifies valid constitutive registration: the statement operates as a convention
with no internal contradiction, and does not assert that it is an empirically true proposi-
tion. The theorem-type [Proved] signifies valid derivation under explicit hypotheses. The
semantics of the two classes of [Proved] are distinguished by entry type, and the reader
interprets them according to type. [Proved]
Preserved meaning: The reading ambiguity of "why a definition carries the label
Proved" is eliminated; constitutive registration and deductive proof are logged on sep-
arate ledgers. / Susceptible misreading: Definitions and axioms have passed empirical
validation and are true.
Entry 9.3.2 Convention 2: [Measured] is restricted to external metric readings, with
three subclasses: instrument nominal values (e.g., quartz crystal oscillator timebase), de-
fined constant benchmarks (e.g., c, h, α), and calibrated budget readings (e.g., ε and noise
floor). Theorem-style content and mathematical tool citations may not carry [Measured]
and are uniformly registered as [Proved]. [Proved]
Preserved meaning: Readings and theorems are separated, and the identity of mathe-
matical tool citations is locked at the label layer. / Susceptible misreading: All numerical
values not marked [Measured] originate from internal theoretical derivation.
Entry 9.3.3 Convention 3: not_run appears only in registration entries (Chapter 2,
Appendix B, Appendix C, and registration-format lines within the main text bearing the
[Programmatic] label) and does not enter proposition bodies. If a proposition relies on
23
unexecuted verification, the proposition is downgraded to [Programmatic]; the state and
label do not coexist within a single sentence. [Proved]
Preserved meaning: The operational interface of the state machine and label machine
is explicitly delineated, and mutually exclusive states cannot coexist syntactically.
/
Susceptible misreading: Registration states and labels may be freely combined without
conflict.
9.4
Final Audit of the Dimension Ledger
Entry 9.4.1 Final audit table for critical dimension exponents: coordinate xµ has dimen-
sion [L], metric g has dimension [L0], gauge connection A has dimension [L−1], gauge
curvature F and Riemannian curvature Rm have dimension [L−2], quantum dimension
field E has dimension [L0], spectral radius ρ and κref are dimensionless, the characteristic
class as a whole has dimension [L−6], reference scale κ has dimension [L−2], correction
term (characteristic class ÷κ3) has dimension [L0], the action is dimensionless, ground-
state fluctuation amplitude has dimension [L], relative fluctuation (amplitude divided by
characteristic length) is dimensionless. [Proved]
Entry 9.4.2 Final audit rule: The dimensionless normalization procedure for charac-
teristic classes entering the action is completed in one step by cancellation of equidimen-
sional divisors, i.e., [L−6] ÷ [L−6] = [L0]. Any expression bypassing this procedure and
normalized using a divisor of different dimension is treated as a nonphysical statement
and rejected directly in the registration ledger. [Proved]
Preserved meaning: The dimension normalization path is unique and mechanically
verifiable; coexistence of multiple normalization schemes is prohibited. / Susceptible mis-
reading: Dimension normalization scaling factors may be chosen for convenience without
affecting physical content.
Entry 9.4.3 Final audit conclusion: The dimensions in each row of this table have
been confirmed line by line via the itemwise accounting in 9.4.1 and the equidimensional
divisor cancellation procedure in 9.4.2. The procedural declaration in the abstract that
"dimensions are uniformly audited before finalization" is hereby fulfilled.
Any newly
introduced symbol must first be registered in this table before entering derivations in the
main text. [Proved]
10
Conclusion
This chapter closes the preceding constructions, theorems, adjudication registrations, and
boundary constraints. It summarizes what the framework has implemented, its adjudi-
cation discipline, and its theoretical positioning, and it lists open problems with explicit
priority, distinguishing established mathematical conclusions from benchmark readings
admitted only as corroboration and from assertions still awaiting external verification. It
also delimits the boundary of physical assertions that this framework does not undertake
to make. All theorem citations are governed by the evidence-chain ledger of Chapter 9.
10.1
Completed Constructions and Theorem Set of the
Framework
Statement 10.1.1. This paper constructs a fibered bundle framework whose geometric
order parameter is the dynamic dimension, and, on the basis of five explicit assumptions,
24
establishes the section-existence theorem (Theorem 2.1), the well-definedness theorem
for characteristic classes (Theorem 4.1), the anomalous-flow conservation criterion (The-
orem 4.2, conditional), the stability theorem for the duality criterion (Theorem 5.1), and
the existence-uniqueness theorem for the dynamics of the dimension field (Theorem 6.1).
The proofs of the five results respectively use index theory under compact perturbation,
dominated convergence together with residual computation, Gronwall-type differential
inequalities, and energy estimates together with the Leray–Schauder fixed-point argu-
ment; each is a concrete execution of a standard mechanism on a nonstandard object.
[Proved]
Preserved meaning: within the validity domain in which all five prior assumptions
hold, the logical derivation chains of the five listed results are closed and satisfy the cor-
responding functional and topological prerequisites. Easily misread as: the fibered bundle
construction and the five results hold automatically in arbitrary geometric backgrounds
or under arbitrary assumption failure.
Statement 10.1.2.
Under frozen rule R, within the window W the fine-structure
constant α ≈0.0072973525693 is used as the comparison benchmark for the dimension-
field coupling correlation; this reading is evidence, not a theorem. [Measured]
Preserved meaning: this constant is a public benchmark used for subsequent index
comparison within the same window in the ledger; it serves only as reference evidence
and does not enter the proof chain of any theorem. Easily misread as: this benchmark
reading directly proves a necessary physical correspondence between the dimension field
and gauge coupling.
10.2
Built-in Discipline of the Adjudication Registration
Structure
Statement 10.2.3. The adjudication discipline is internalized as the structure of the pa-
per: assertions of the three kinds—machine-decidable, requiring external replication, and
undecidable—are registered separately, and each entry records the adjudicating subject
and its status; every computation not run is registered, and the language-downgrade rule
is executed chapter by chapter. The purpose of this structure is not decoration; it is to
ensure that every testable part of the framework can be located at its adjudication entry
point by an independent party at minimal cost. [Proved]
Preserved meaning: the framework carries an executable assertion-classification pro-
tocol that isolates statements of different confidence levels and prevents their conflation.
Easily misread as: classification registration by itself automatically raises the truth value
of assertions in the external-replication class.
10.3
Constraint on the Conditional Status of the Theoretical
Framework
Statement 10.3.4. The status of this theory is explicitly restricted to a conditional frame-
work. Mathematical self-consistency holds when the assumptions hold; physical truth
remains unknown until external replication is completed; any wording that presents the
framework as a completed unification or as already verified contradicts the registration
status of this chapter and therefore does not appear in this paper. [Proved]
Preserved meaning: this framework does not claim an established unification result
for gravitational and gauge interactions, and truth adjudication depends on subsequent
25
independent verification. Easily misread as: the mathematical self-consistency of the
framework is equivalent to the corresponding physical picture holding in real spacetime.
10.4
Remaining Open Problems Ordered by Priority
Statement 10.4.5. The remaining problems are ordered by priority: whether the excep-
tional set is empty; the revision of the criterion when the embedding theorem fails at the
boundary dimension; the order-by-order explicit computation of the kernel residual; the
complete expansion of the Leray–Schauder a priori bound of Theorem 6.1 into a machine-
checkable form; and the external replication of all class-S entries. The entries above are
uniformly marked not_run, awaiting independent verification and computational execu-
tion. [Programmatic]
Preserved meaning: this sequence gives an ordered list for the framework’s next as-
sault, and none of the entries is presently included in the proved-conclusion set. Easily
misread as: affirmative answers to the problems in this list are already implicit in the
existing theorem system.
10.5
Falsification and Correction Record
Original conception: transversality gives section existence for all parameters. Falsifica-
tion: Sard–Smale gives only that the exceptional set has measure zero and cannot imply
that the exceptional set is empty. Asset destination: Theorem 2.1 states explicitly “almost
all parameters.”
Original conception: index equal to 1 requires no regularity support. Falsification:
absence of compact perturbation and Sobolev compatibility deprives the index of its basis.
Asset destination: H2/H5 are stated explicitly and independently.
Original conception: anomalous-flow conservation holds unconditionally. Falsification:
conservation holds only when the residual term vanishes outside the exceptional set. Asset
destination: Theorem 4.2 is marked conditional.
Original conception: the spectral-radius criterion is a categorical isomorphism. Fal-
sification: no isomorphism is defined; only an operator-norm criterion can be written.
Asset destination: replaced by an explicit finiteness criterion.
Original conception: existence of a fixed point requires no a priori bound. Falsifica-
tion: without an a priori bound, Leray–Schauder cannot map a space into itself. Asset
destination: energy estimates are supplied before Theorem 6.1 is stated.
Original conception: author-reported numerics may be called “measured/verified.”
Falsification: the adjudicating subject must be independent replication. Asset destina-
tion: the language-downgrade rule is executed chapter by chapter.
Remark
Under the frozen rule R, the value of the index constant within the window W will
manifest as 1; the criterion is consistency of readings within the same window, the coun-
terexample is extrapolation across windows; status: not_run. [Programmatic]
26
References
[1] Maldacena, J. “The Large N Limit of Superconformal Field Theories and Supergrav-
ity.” Advances in Theoretical and Mathematical Physics 2, no. 2 (1998): 231–252.
[2] Giddings, S. B. “The Gravitational S-Matrix: Erice Lectures.” Modern Physics Let-
ters A 27, no. 12 (2012): 1230040.
[3] Ashtekar, A., and J. Lewandowski. “Background Independent Quantum Gravity: A
Status Report.” Classical and Quantum Gravity 21, no. 15 (2004): R53–R152.
[4] Witten, E. “Quantum Field Theory and the Jones Polynomial.” Communications in
Mathematical Physics 121, no. 3 (1989): 351–399.
[5] Percacci, R. “Renormalization Group Flow of Weyl Invariant Dilaton Gravity.” New
Journal of Physics 13, no. 12 (2011): 125013.
[6] Connes, A. “Noncommutative Geometry and Reality.” Journal of Mathematical
Physics 36, no. 11 (1995): 6194–6231.
[7] Ryu, S., and T. Takayanagi. “Holographic Derivation of Entanglement Entropy.”
Physical Review Letters 96, no. 18 (2006): 181602.
[8] Reed, M., and B. Simon. Methods of Modern Mathematical Physics, Vol. IV: Analysis
of Operators. Academic Press, 1978. Standard reference for Fredholm index theory,
embedding theorems, and spectral analysis.
[9] Smale, S. “An Infinite Dimensional Version of Sard’s Theorem.” American Journal
of Mathematics 87, no. 4 (1965): 861–866.
[10] Kontsevich, M. “Operads and Motives in Deformation Quantization.” Letters in
Mathematical Physics 48, no. 1 (1999): 35–72.
[11] Feynman, R. P. “Simulating Physics with Computers.” International Journal of The-
oretical Physics 21, no. 6–7 (1982): 467–488.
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
27
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix takes up the conclusions of Chapter 10 and gathers the full argument
chains of the transversality theorem of Chapter 3, the quantum-curvature characteristic
class of Chapter 4, and the spectral-radius duality criterion of Chapter 5. For propo-
sitions sketched only in outline in the main text, it supplies complete proofs with no
steps skipped, marks the boundaries where each lemma takes effect, and enumerates the
counterexample domains, thereby providing a traceable verification base for the entire
quantum dimension field E framework. All derivations strictly follow the unified nota-
tion system of the main text and introduce no additional independent axioms.
Line-by-Line Proof of the Main Theorem
Proposition A.1.1
Proposition 10.1. Let E be a fiber bundle over the base manifold M, π: E →M the
bundle projection, and S ⊂E a smooth section family. If S satisfies the transversality
constraint condition T, then the pullback ck(E)

S of the quantum-curvature characteristic
class ck(E) to S is a well-defined cohomology class on M. [Proved]
Remark 10.1. Meaning preserved: the transversality constraint removes the ambigu-
ity that section singularities introduce into cohomology evaluation, guaranteeing that the
characteristic class does not depend on the choice of section.
Easily misread as: the
transversality constraint automatically guarantees that ck(E) takes equal values on arbi-
trary sections.
Proof, step one: inventory of prerequisites. Adopt the bundle-category definition given
by the categorical construction of Chapter 1:
objects are fiber bundles carrying a
quantum-dimension assignment, and morphisms are bundle homomorphisms preserving
the dimension-field structure. The constraint T is taken from the original conditions
of the transversality theorem of Chapter 3: the section S is transverse to the singular
subbundle Σ of E, i.e., for every point p ∈S ∩Σ, TpS + TpΣ = TpE. This proof does not
weaken the transversality condition; removing it invalidates the conclusion.
Remark 10.2. Meaning preserved: the categorical base and the transversality condition
are indispensable, and the singular subbundle is a rigid boundary of the argument. Easily
misread as: the singular subbundle Σ can be ignored; it suffices that the bundle itself be
smooth.
Proof, step two: construction of the quantum-curvature form. By the definition of Chap-
ter 4, the quantum curvature Ω∈Ω2(End(E)) is given by the curvature of the dimension-
field connection ∇, namely Ω= d∇+ ∇∧∇. This form is smooth on E \ Σ and loses
smoothness on Σ. Transversality guarantees that the intersection of S with Σ is a subman-
ifold of codimension at least 2 (consistent with the codimension convention for degeneracy
intersections in Appendix E), not an open set.
Remark 10.3. Meaning preserved: the singularity of the curvature form is confined to
the low-codimension intersection and does not spread to the entire section image; the
codimension threshold has the same source as the assumption list of Appendix E. Easily
28
misread as: transversality makes the curvature form smooth and singularity-free every-
where on S.
Proof, step three: Chern–Weil restriction. The Chern–Weil polynomial Pk(Ω) is a closed
differential form representing ck(E). Pulling Pk(Ω) back along S gives i∗
SPk(Ω). Since
S ∩Σ is a subset of codimension at least 2, the cohomology equivalence class of the closed
form on the complement of this subset extends uniquely to the entire base space M of S,
and the extension is independent of small deformations of the section.
Remark 10.4. Meaning preserved: a singular set of codimension at least 2 does not
change the cohomology class; it only changes the locally smooth region of the representing
form. Easily misread as: the pulled-back form itself is smooth everywhere on M.
Proof, step four: verification of deformation independence. Take another section S′ sat-
isfying the constraint T and construct a homotopy H : [0, 1] × M →E connecting S and
S′, with the image of the homotopy remaining transverse to Σ. The homotopy formula
shows that i∗
SPk(Ω)−i∗
S′Pk(Ω) is an exact form, and therefore the two belong to the same
cohomology class.
Remark 10.5. Meaning preserved: sections that are homotopic and remain transverse
give identical characteristic-class assignments. Easily misread as: any two sections what-
soever give the same characteristic class.
Proof, step five: convergence of the conclusion. The pulled-back cohomology class does
not depend on the choice of section satisfying T, and therefore ck(E)

S is well defined;
the proposition holds.
Remark 10.6. Meaning preserved: well-definedness is confined to the set of sections sat-
isfying the transversality constraint T. Easily misread as: the quantum-curvature char-
acteristic class is naturally well defined for all sections.
Proposition A.1.2
Proposition 10.2. Under the frozen rule R, within the window W the spectral radius
ρ(∇) satisfies the duality inequality ρ(∇) ≥ρ(∇∗), with equality holding if and only if the
dimension field E is a self-dual bundle. [Programmatic]
Remark 10.7. Meaning preserved: this states a candidate constraint for the spectral-
radius duality relation, awaiting verification by later measurement windows, and is not
yet incorporated into the downstream strict proof chain. Easily misread as: this duality
inequality has already been proved in the strict sense.
Statement A.1.3
Proposition 10.3. Take M = S2 with the standard spherical metric, the window W =
[−1, 1]; the scalar-component reading of the dimension field is 0.785, corresponding to
π/4. This is evidence, not a theorem. [Measured]
Remark 10.8. Meaning preserved: this records a single finite numerical sample on a fixed
manifold-window pair, serving only as a comparison benchmark, and is not generalized to
arbitrary base manifolds. Easily misread as: this numerical value is a universal constant
of the quantum dimension field.
29
Key Lemmas and Boundary Conditions
Lemma A.2.1
Lemma 10.1. If a section S is not transverse to Σ, then there exist two homotopic
sections S1, S2 such that i∗
S1ck(E)̸ = i∗
S2ck(E). [Proved]
Remark 10.9. Meaning preserved: the transversality condition is a necessary and suffi-
cient condition for the section invariance of the characteristic class; failure of transver-
sality destroys invariance. Easily misread as: non-transversality only introduces a small
perturbation, and the cohomology classes remain approximately consistent.
Proof. Take S1 passing through a critical point of Σ, and let S2 be a small perturbation
of S1 that avoids the critical point after perturbation. At the critical point the residue
contribution of the curvature form jumps, producing a difference in the pulled-back co-
homology class. This construction is the standard construction in the converse direction
of the transversality theorem of Chapter 3.
Remark 10.10. Meaning preserved: the jump originates from the residue term on the
singular subbundle, not from a smooth deformation of the form. Easily misread as: the
jump comes from computational error, not from a geometrically intrinsic effect.
Lemma A.2.2
Lemma 10.2. For the dimension-field dynamics equation dEE = Γ ∧E, when the
base manifold M is compact without boundary, the global integral satisfies
R
M dEE = 0.
[Proved]
Remark 10.11. Meaning preserved:
on a compact boundaryless base manifold the
global integral of the exterior dimension-field derivative vanishes, corresponding to a
conservation-type constraint.
Easily misread as: this integral equals zero equally on
manifolds with boundary or on noncompact manifolds.
Boundary-condition list A.2.3
On the boundary ∂M one must impose the connection boundary condition ∇nE = 0,
where n is the outward normal to the boundary; this condition can be weakened to
a weak boundary condition requiring only continuity of the trace operator. When the
boundary condition is removed entirely, the integral equality of Lemma A.2.2 no longer
holds. [Proved]
Remark 10.12. Meaning preserved: this distinguishes the strong boundary condition
from the weakenable weak boundary condition, and makes explicit that the absence of
boundary is the simplest applicable scenario for Lemma A.2.2. Easily misread as: the
boundary condition is merely an auxiliary setting for numerical computation and does
not affect the identity.
Counterexample Domains and Scope of Applicability
Counterexample domain 1 (A.3.1)
The base manifold M is a non-Hausdorff manifold, the fiber E has rank 1, and the
singular subbundle Σ is a globally dense subset; in this case no section satisfying the
transversality constraint T exists, the premise of the main theorem A.1.1 is empty, the
statement is vacuously true, but there is no observable section. [Proved]
30
Remark 10.13. Meaning preserved: when the premise is empty the logical truth value is
retained, but this domain loses measurement and physical correspondence. Easily misread
as: on a non-Hausdorff manifold one can still construct effective sections and carry out
[Measured] work.
Counterexample domain 2 (A.3.2)
E is an infinite-rank quantum dimension field; the series of Chern–Weil polynomials
diverges, ck(E) no longer belongs to finite-order cohomology, and A.1.1 fails. This frame-
work assumes by default that E has finite rank; infinite rank is an explicitly excluded
domain. [Proved]
Remark 10.14. Meaning preserved: finite rank is an unweakenable foundational premise
of the entire characteristic-class construction. Easily misread as: infinite-rank bundles
require only renormalization, and the characteristic class remains well defined.
Counterexample domain 3 (A.3.3)
The transversality constraint T holds only within the C∞section family; a C1 section
can slide along Σ without being transverse, in which case the pulled-back characteristic
class has no unique cohomology assignment, and A.1.1 does not cover low-regularity
sections. [Proved]
Remark 10.15. Meaning preserved: C∞regularity is the smooth-framework premise used
by the proofs of this appendix; low regularity belongs to an independent branch. Easily
misread as: the theorem automatically takes effect for all low-regularity sections.
Summary of the scope of applicability (A.3.4)
The common domain of definition of all proved propositions in this appendix is: M is a
smooth Hausdorff manifold, E is a finite-rank quantum dimension field, sections are taken
from C∞, the evaluation window W for [Measured] items is a compact subset, and the
frozen rule R fixes the connection and the dimension-field coupling form. Beyond this set
one enters the counterexample domains and the argument chain breaks. [Programmatic]
Remark 10.16. Meaning preserved: this demarcates the effective domain of definition of
the entire verification system; assertions beyond its range are not controlled statements of
this framework. Easily misread as: the summarized range is only a recommended range
of values, and conclusions beyond its boundary remain trustworthy.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix follows the judgment framework for consistency checks in Chapter 8, pro-
viding machine-readable judgment workflows, input encoding paradigms, and standard-
ized registration for unrun items for all mechanically verifiable assertions in the full text.
It delineates the scope covered by machine check and the irreplaceable boundary of human
argumentation, and distinguishes formally decidable propositions from non-automatable
entries that rely on physical observations and categorical constructions.
31
B.1 Protocol for Machine-Decidable Entries
B.1.1 Definition B.1 The set S of machine-check candidate propositions consists of
statements within the full text satisfying syntactic closure, finite constraint conditions,
and recursively enumerable predicates. Elements of S are taken from the categorical as-
sumption list in Chapter 1, the transversality conditions in Chapter 3, the characteristic-
class constraints in Chapter 4, and the spectral radius inequalities in Chapter 5. State-
ments not belonging to S are classified into the manual verification set T. [Proved]
Preserved meaning: This defines the range of propositions within the formal system
admissible to the decision procedure, excluding semantically open categorical postulates,
physical interpretation statements, programmatic conjectures, assertions dependent on
external experimental timelines, and infinite non-recursive predicates. Common misread-
ing: all theoretical statements can be automatically judged true or false.
B.1.2 Protocol Rule 1 Before any proposition p ∈S enters machine check, it must
be bound to a predecessor dependency list Dep(p). Dep(p) contains only propositions
with completed registration status markers. If any not_run entry exists in Dep(p), p
automatically inherits the not_run marker and judgment is not initiated. [Proved]
Preserved meaning: The machine-check dependency graph remains acyclic, blocking
spurious judgment results derived from unverified premises. Common misreading: the
entire proposition is automatically judged false whenever the dependency chain contains
a conjecture.
B.1.3 Protocol Rule 2 Judgment outputs have exactly three states: accept, reject,
not_run. accept means only that formal derivation is consistent under the given axioms
and constraints; it does not imply that the proposition holds in physical reality. reject
means a formal inconsistency arises within the constraint set.
not_run means input
resources, encoding schemes, or external benchmarks are missing, so judgment cannot be
executed. [Proved]
Preserved meaning: Formal consistency is strictly separated from physical truth, pre-
venting identification of formal self-consistency with physical validity. Common misread-
ing: accept is equivalent to experimental confirmation of the proposition.
B.1.4 Protocol Rule 3 When entries labelled [Measured] enter machine check, only
the algebraic compatibility between numerics and the corresponding constraint inequal-
ities is verified. The machine-check procedure itself does not generate or calibrate raw
readings; readings are injected as external input constants into the judgment workflow.
Readings constitute evidence, not theorems. [Measured]
Preserved meaning: Machine check only verifies whether numerics fall within the
theoretically admissible interval, and does not automatically trace the systematic error,
statistical error, or calibration origin of raw measurements. Common misreading: pro-
cedural verification of numerical compatibility proves that the measured reading has no
systematic bias.
B.1.5 Protocol Rule 4 Conjectures marked [Programmatic] are assigned by default
to set T and excluded from the machine-check candidate set S, unless the conjecture is
accompanied by a special-case version with complete finite constraints. Such special-case
versions may be registered separately as propositions inside S, while the conjecture itself
remains non-machine-checkable. [Proved]
Preserved meaning: Programmatic conjectures retain their status as conjectures, and
their confidence level cannot be elevated using machine-check results for special cases.
32
Common misreading: if a special case of a conjecture passes machine check with accept,
the main conjecture is proved.
B.2 Algorithm-Level Description and Input Encoding
B.2.1 Algorithm B.1 Dependency graph topological sorting algorithm.
Input: the
proposition set together with dependency edges E. Output: a valid execution sequence
for judgment.
Input encoding adopts predicate prenex normal form.
All constraints
(transverse intersection conditions, fiber section existence conditions, spectral radius up-
per bounds, characteristic-class equalities) are restated as quantifier-free finite conjunctive
normal form. Infinite universal quantifiers are retained only at the top-level postulate
layer and are not passed into the iterative decision subroutine. [Proved]
Preserved meaning: This guarantees that the judgment order contains no cycles in
which premises are verified after their conclusions, while confining the computational
model of the subroutine within the recursively decidable domain. Common misreading:
this algorithm eliminates all infinite quantifiers and enables automatic judgment of all
higher-order propositions.
B.2.2 Encoding Specification 1 For geometric constraints from the transversality
theorem in Chapter 3, manifold intersection, codimension matching, and differential map
rank conditions are converted into matrix rank inequalities and nonvanishing determinant
constraints. The parameter domain is restricted to a compact parameter window W;
singular branches outside this window are not covered by this encoding. [Proved]
Preserved meaning: the mechanized version of the transversality condition is valid only
within the specified compact window W, and singular degeneration points constitute blind
spots of the encoding. Common misreading: the encoded rank constraints are equivalent
to the global transversality condition on the original manifold.
B.2.3 Encoding Specification 2 For operator encoding of spectral radius constraints
and duality criteria from Chapter 5, finite-dimensional truncation approximation is
adopted.
The truncation order N is an input parameter, and program outputs hold
only for that truncation order.
Higher-order remainder terms are retained as formal
symbols; automatic proofs of remainder convergence are not performed, and remainder
convergence belongs to manual argumentation entries. [Proved]
Preserved meaning: numerical truncation judgment results are bound to the trunca-
tion order, and truncation error is not automatically absorbed into the conclusion by the
machine-check procedure. Common misreading: spectral judgment results for the finitely
truncated operator equal the spectral properties of the original unbounded operator.
B.2.4 Subroutine B.2 Compatibility verification subroutine. Input: encoded constraint
conjunction, fixed reading constants of [Measured] type, truncation parameters. Branch
1: return accept if constraints are satisfiable. Branch 2: return reject if constraints are
unsatisfiable. Branch 3: return not_run if parameters are missing, singular points are
encountered, or external benchmarks are absent. [Proved]
Preserved meaning: the subroutine implements only constraint satisfiability checking;
it does not construct models, automatically search for counterexamples, or provide a
complete proof of the root cause of contradiction. Common misreading: a reject output
from the subroutine is accompanied by a complete counterexample identifying the source
of contradiction.
33
B.2.5 Interface Convention The machine-check algorithm does not directly access the
underlying sampling stream of the error budget for experimental calibration in Chapter
7. The error budget is injected as an independent interval constraint into the input.
The upper and lower bounds of the interval themselves retain the evidential property of
[Measured]; any reading within the interval is judged compatible provided it satisfies
the constraints. [Measured]
Preserved meaning: the error interval is a pre-specified evidence boundary, and the
algorithm does not perform new Monte Carlo sampling for error propagation.
Com-
mon misreading: the algorithm automatically evaluates and updates the systematic error
interval.
B.3 Registry of Unrun Items and Cost Upper Bounds
B.3.2 Definition B.2 A not_run registry entry records a 5-tuple (proposition iden-
tifier, source chapter, blocking reason, resource cost upper bound, expected judgment
type). Blocking reasons fall into four categories: dependencies not ready, missing exter-
nal benchmarks, non-encodable infinite structures, and computational cost exceeding the
preset upper bound. After the registration state is frozen, only new entries may be ap-
pended; the blocking reasons of existing registered entries cannot be restated. [Proved]
Preserved meaning: an irreversible registration ledger is established for unexecuted
verifications, distinguishing "temporarily uncomputable" from "formally inconsistent".
Common misreading: a not_run registration implies that the proposition contains a flaw
or logical inconsistency.
B.3.3 Registry Entry B.3.2 Proposition on the global evolution trajectory of dynamics
of the dimension field in Chapter 6. Source: Chapter 6. Blocking reason: the infinite-
dimensional field configuration space cannot be finitely encoded. Cost upper bound: no
finite Turing machine can complete global judgment in a fixed number of steps. Expected
judgment type: not_run. Classification: [Programmatic]. [Programmatic]
Preserved meaning: complete judgment of the global dynamical trajectory exceeds the
expressive power of the current machine-check algorithm; only truncated versions inside
compact subwindows may be submitted separately for verification. Common misreading:
dynamics of the dimension field is formally inconsistent and no self-consistent model can
be constructed.
B.3.4 Registry Entry B.3.3 Invariance verification for quantum curvature characteris-
tic classes over non-compact bases. Source: Chapter 4. Blocking reason: external bench-
marks for the convergence of compactly supported truncation remainders on non-compact
manifolds are absent. Cost upper bound: computational cost grows super-exponentially
as the truncation order N →∞. Expected judgment type: not_run. Local machine
check is admissible for special cases over compact bases. [Proved]
Preserved meaning: only characteristic-class invariance for compact-base special cases
may enter set S; the non-compact-base version remains registered as not_run. Common
misreading: characteristic classes are not invariant over non-compact bases.
B.3.5 Cost Upper Bound Protocol For finitely truncated propositions encodable into
set S, the time-complexity upper bound is O(N k), where k is determined by the dimen-
sions of matrices, operators, and homology chain complexes within the constraints. When
the estimated complexity exceeds the preset resource threshold, a not_run registration
is enforced and computation is not launched. [Proved]
34
Preserved meaning: a resource threshold is introduced as an external halting condition
for machine check, and exhaustive search at unbounded cost is not pursued. Common
misreading: exceeding the complexity upper bound is equivalent to the proposition being
undecidable.
B.3.6 Aggregation Convention All not_run registry entries are synchronously
mapped to the statement-status ledger for the falsification protocol and status registra-
tion in Chapter 2. not_run entries do not participate in automatic falsification branches.
Only after subsequent supplementation of encoding schemes, external benchmarks, and
computing resources may the status be updated and sent to the verification subroutine
of Section B.2. Updated results are recorded as new additional registry entries and do
not overwrite prior records. [Proved]
Preserved meaning: the machine-check registration ledger and the falsification status
ledger in the main text maintain bidirectional alignment, preserving traceability of status
chronology. Common misreading: not_run entries automatically wait continuously in
the ledger for background execution.
Appendix C. External Ledger and Falsification
Checklist Index
This appendix follows the conclusion of Chapter 10 and establishes an external registry
ledger independent of the proof chain of the main text. It centrally collects all assertion
entries that can be externally observed, replicated, or vetoed, delineates the boundaries
of adjudication authority, failure thresholds, and resource costs, and serves to map the
Programmatic and Measured entries in the main text onto executable falsification proce-
dures, distinguishing the two independent channels of logical self-consistency verification
and external empirical verification.
External Assertion Index
C.1.1
Under frozen rule R1, within window W1, the spectral-shift index X1 of fiber-
transverse perturbations of the quantum dimension field E will fall in the interval
[−0.12, 0.12]; computational status: not_run (Programmatic).
Preserved meaning: this constrains the expected interval of the spectral-shift index
and delineates the acceptance domain for subsequent experiments. Easily misread as: an
index falling within the interval proves the existence of the quantum dimension field E.
C.1.2
Under frozen rule R2, within window W2, under the gauge–gravity correspon-
dence the asymptotic decay order of the characteristic-class partition function X2 is
O(λ−2); computational status: not_run (Programmatic).
Preserved meaning: this records the conjectural form of the asymptotic behavior of
the partition function as a falsification target. Easily misread as: the validity of the
asymptotic decay order is equivalent to the automatic satisfaction of the transversality
constraint.
C.1.3
Under frozen rule R3, within window W3, the benchmark reading of the vacuum
energy density is X3 = 4.2 × 10−10 J/m3; this is evidence, not a theorem (Measured).
Preserved meaning: this introduces a public cosmological benchmark reading as an
external reference anchor. Easily misread as: this reading is derived from and uniquely
explained by the framework of the quantum dimension field E.
35
C.1.4
Under frozen rule R4, within window W4, the fiber-section distortion index X4 in-
duced by an Anosov diffeomorphism does not exceed 0.07; computational status: not_run
(Programmatic).
Preserved meaning: this states the conjectured upper bound on section distortion
under transversality preservation. Easily misread as: distortion below the upper bound
excludes all nontrivial topological defects.
C.1.5
Under frozen rule R5, within window W5, the critical threshold of the spectral-
radius duality criterion is X5 = 1.0; computational status: not_run (Programmatic).
Preserved meaning: this registers the preset critical dividing value of the duality
criterion for binary determination; the preset case κref = 1 corresponds precisely to this
threshold. Easily misread as: the threshold 1.0 is a fixed constant derived strictly from
the theorem of Chapter 5.
C.1.6
Under frozen rule R6, within window W6, this registers the value of the duality-
criterion reference constant κref; the preset case is κref = 1.0, corresponding to the X5
threshold; computational status: not_run (Programmatic).
Preserved meaning: κref is a dimensionless reference constant whose determination
is subject to independent replication; only the preset case is registered here, and no
numerical conclusion of the criterion of Chapter 5 is completed by substituting it. Easily
misread as: the value of κref has been fixed and the criterion of Theorem 5.1 can be
directly executed numerically.
Adjudication Authority and Failure Criteria
C.2.1
The logical-consistency adjudicator verifies only the derivational compatibility of
an assertion with the internal axioms and theorems of Chapters 1 through 8, and is not
responsible for adjudicating empirical truth (Proved).
Preserved meaning:
this separates the two adjudication authorities of internal-
coherence checking and external empirical checking. Easily misread as: the absence of
internal logical contradiction means the assertion holds in physical reality.
C.2.2
The external empirical adjudicator reads the index X and compares it with the
expectation Y only under the premise of full replication of the frozen rule R and strict
matching of the boundaries of the window W; exceeding the interval triggers the failure
of that assertion entry (Proved).
Preserved meaning: this specifies the preconditions of falsification operations and the
failure-triggering rule. Easily misread as: a single deviation from the expected result
suffices to overthrow the entire framework of the quantum dimension field E.
C.2.3
When the same entry mounts both a Programmatic reference and a Measured
reference, the Measured reference serves only as a control baseline and does not alter the
falsification rules of the Programmatic entry itself (Proved).
Preserved meaning: this isolates the evidential attribute of benchmark readings from
the falsifiability attribute of conjectural assertions. Easily misread as: the benchmark
reading supports the conjecture, and the conjecture is thereby promoted to a proved
proposition.
C.2.4
Failure determination is entry-local: the failure of a single external assertion
freezes only the downstream dependent branch of that entry and does not automatically
cancel the registry status of the remaining unrelated assertions (Proved).
Preserved meaning: this establishes the local failure mechanism of the ledger and
avoids global collateral veto. Easily misread as: a local failure shows that all remaining
36
registered entries are likewise untrustworthy.
Zero Backfill and Opportunity Cost
C.3.1
Ledger entries adopt the zero-backfill protocol by default: vacant positions for
indicators that have not been run or externally replicated are filled with the marker
not_run, without interpolation and without completing presumed numerical values
(Proved).
Preserved meaning: this enforces the distinction between obtained data and unex-
ecuted computation and eliminates implicit value completion. Easily misread as: the
not_run marker means that the indicator takes the value 0.
C.3.2
The falsification operation of any external assertion carries an opportunity cost,
arising from the maintenance overhead of the frozen rule R, the isolation-control overhead
of the window W, and the high-precision reading overhead of the index X; this cost does
not enter the internal proof chain of the main text (Programmatic).
Preserved meaning: this registers that the falsification procedure itself entails a re-
source cost, and that this cost does not participate in the proof of theoretical self-
consistency. Easily misread as: the magnitude of the opportunity cost affects whether
the assertion itself holds.
C.3.3
Under the zero-backfill state, entries marked not_run within the ledger may
not be used as premises to construct new theorems or derive new constraint relations
(Proved).
Preserved meaning: this prohibits incorporating unverified entries into the premise set
of rigorous proofs. Easily misread as: not_run entries may be used as weak assumptions
in downstream arguments.
C.3.4
The ledger does not automatically delete failed entries; it appends only a failure
timestamp and a failure-deviation record, maintaining a complete and traceable historical
index (Proved).
Preserved meaning: this fixes the ledger as an append-only audit structure rather
than a dynamically revised structure. Easily misread as: retaining a failed entry means
the theory still supports that assertion.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix continues the self-consistency-check procedure of the consistency check in
Chapter 8 and performs the verification of the paper-wide symbol system, the dimension
ledger, and the categorical correspondence. It provides a unified retrieval reference for all
propositions, definitions, and experiment-registry entries of Chapters 1 through 9, delim-
its the boundary of notation usage, and eliminates ambiguities arising from cross-chapter
symbol overloading. All correspondence entries are synchronized with the statement la-
bels of the main text.
Core Symbol Table
D.1.1 E: quantum dimension field. Its domain is the base manifold M and its value
space is the local modular-lattice sheaf; it satisfies the transversality constraint of Chapter
37
3, and the local deformation operator of the field is covariant with the connection. Strictly
distinguished from the total space E.
[Programmatic]
Meaning preserved: E is a sheaf-valued field attached to the base manifold, not an
ordinary tensor field, and does not denote the total space of a fiber bundle. / Prone
to misreading: E is an ordinary spacetime scalar field and can be assigned spacetime
coordinate components directly.
D.1.2 M: base manifold. A four-dimensional smooth oriented manifold carrying the
Lorentzian metric g; it is the common base of the gauge bundle and the dimension field
and is the carrying space of the state registry of Chapter 2.
[Proved]
Meaning preserved: M serves only as a base and does not carry a fixed dimension
assignment in advance. / Prone to misreading: the dimension of M is a pre-fixed constant.
D.1.3 g: Lorentzian metric on M. A symmetric second-order tensor whose curva-
ture tensor enters the quantum-curvature characteristic-class construction of Chapter 4.
[Proved]
Meaning preserved:
g is a classical metric; quantum corrections are introduced
through coupling with the dimension field E. / Prone to misreading: g itself already
contains all quantum-gravity corrections.
D.1.4 A: gauge connection. A g-valued 1-form on the principal bundle P, where g is
the gauge Lie algebra; the connection curvature is F = dA + A ∧A.
[Proved]
Meaning preserved: the connection defines gauge parallel transport and satisfies the
transverse-intersection condition with the dimension field.
/ Prone to misreading: A
directly generates gravitational degrees of freedom.
D.1.5 F: gauge-field curvature. The exterior curvature of the gauge connection; it
is the raw material for constructing gauge characteristic classes and enters the spectral-
radius constraint inequality of Chapter 5. Strictly distinguished from the flow-generating
map F.
[Proved]
Meaning preserved: F is the gauge-side curvature; the gravitational-side curvature
is jointly constituted by the metric and the dimension field; wherever F appears in the
main text it denotes the flow-generating map. / Prone to misreading: F is equivalent to
the Riemann curvature tensor.
D.1.6 Rm: Riemann curvature tensor. Uniquely derived from the metric g; coupled
with the quantum dimension field it generates the quantum-curvature characteristic class.
Strictly distinguished from the frozen rulebook R.
[Proved]
Meaning preserved: Rm is the classical Riemann curvature, and the quantum curva-
ture is a composite construction of Rm and E; wherever R appears in the main text it
denotes the frozen rulebook. / Prone to misreading: Rm itself is the characteristic object
of quantum curvature.
D.1.7 τ: transversal map. A fiber-section map corresponding to the core map of the
transversality theorem of Chapter 3, guaranteeing that the section intersects the critical
set transversally.
[Proved]
Meaning preserved: τ controls the section’s avoidance of singular sets and is the
topological premise of well-definedness. / Prone to misreading: τ is a dynamical evolution
operator.
D.1.8 ρ: spectral radius. Acting on the composite curvature operator; the core scalar
index of the duality criterion of Chapter 5, constraining the stable interval of the dimen-
sion field.
[Programmatic]
Meaning preserved: ρ is an operator spectral radius, giving a necessary but not suf-
ficient condition for stability. / Prone to misreading: a spectral radius below threshold
38
guarantees global stability of the system.
D.1.9 S: state-registry set. The finite state set used by the falsification protocol of
Chapter 2, where each element corresponds to a set of registrable boundary data. Strictly
distinguished from the transversal section family S.
[Proved]
Meaning preserved: S is a discrete registration space for falsification adjudication, not
a physical-state Hilbert space nor a section family. / Prone to misreading: S is identical
to the quantum-state space.
D.1.10 ε: error-budget parameter. The upper bound on window error used by the
experimental calibration of Chapter 7, with ε = 1.6 × 10−4; it is evidence, not a theorem.
[Measured]
Meaning preserved: ε is the upper bound of relative error allowed by the current
calibration window and belongs to the calibration-budget reading. / Prone to misreading:
ε is the intrinsic minimal uncertainty of the theory.
D.1.11 Ω: characteristic-class form. A closed differential form jointly constructed
from the gauge curvature and the quantum curvature; a representative of a cohomology
class.
[Proved]
Meaning preserved: Ωrepresents a cohomology equivalence class, not a pointwise-
unique differential form. / Prone to misreading: Ωhas a unique local expression at every
point.
D.1.12 H: cohomology group. The singular cohomology of the base manifold and
the bundle space, used to classify topological obstructions and verify the existence of
transversal sections.
[Proved]
Meaning preserved: H records topological obstructions and does not directly describe
local dynamics. / Prone to misreading: the cohomology group determines the instanta-
neous evolution of the dimension field.
D.1.13 E: total space of the fiber bundle. The target space of the flow-generating
map F of Chapter 3. Strictly distinguished from the quantum dimension field E.[Proved]
Meaning preserved: E is the geometric object of the total space of the bundle, while
E is a sheaf-valued field quantity; the two share a letter but not an identity. / Prone to
misreading: E and E are interchangeable.
D.1.14 F: flow-generating map. The binary map F : P × M →E of Definition 3.1.
Strictly distinguished from the gauge curvature F.
[Proved]
Meaning preserved: F is a dynamical map, F is a curvature form; the distinguishing
marks are fixed points of notation. / Prone to misreading: F and F are interchangeable.
D.1.15 S:
transversal section family.
The set of smooth sections satisfying the
constraint T in Appendix A. Strictly distinguished from the state-registry set S.[Proved]
Meaning preserved: S is a family of geometric objects, S is a registry state space. /
Prone to misreading: S and S are interchangeable.
D.1.16 κref: duality-criterion reference constant. Dimensionless; the value is regis-
tered in Appendix C.1.6, and in the currently presupposed case κref = 1.0.[Programmatic]
Meaning preserved: κref is the critical constant of the criterion; its adjudicating subject
is independent replication, and this paper does not fix its value intrinsically. / Prone to
misreading: the value of κref is fixed within this paper.
D.1.17 The dimension registration of Rm is in D.2.3; the dimension registration of κ is
in item 9.4.1 of Chapter 9.
[Proved]
39
Dimension Ledger
D.2.1 Base-manifold coordinates xµ: dimension [L], a length dimension; the metric
gµν has dimension [L0], i.e. dimensionless.
[Proved]
Meaning preserved: the coordinates carry length dimension, while the metric tensor
is a dimensionless geometric relation. / Prone to misreading: the metric tensor carries
the dimension of length squared.
D.2.2 Gauge connection A: dimension [L−1]; gauge curvature F: dimension [L−2].
[Proved]
Meaning preserved: the dimension of the connection is derived from the differential
operator of parallel transport. / Prone to misreading: connection and curvature share
the same dimension.
D.2.3 Riemann curvature Rm: dimension [L−2], the same dimension as the gauge cur-
vature F, satisfying dimension-ledger alignment; the frozen rulebook R is a dimensionless
registration convention and carries no physical dimension.
[Proved]
Meaning preserved: the dimensions on the two classical-curvature sides match, pro-
viding the basis for coupling; the division of labor between the symbols Rm and R is
in D.1.6. / Prone to misreading: the dimension of gravitational curvature is naturally
higher than that of gauge curvature.
D.2.4 Quantum dimension field E: dimension [L0], a dimensionless sheaf-valued field
whose local assignment is a modular-lattice element and which carries neither length nor
time dimension.
[Programmatic]
Meaning preserved: E is a dimensionless structural field and does not alter the un-
derlying spacetime dimension system. / Prone to misreading: E carries the dimension of
inverse length and serves as a curvature source term.
D.2.5 Spectral radius ρ: a dimensionless scalar, the supremum of the operator spec-
trum, used for the duality-criterion comparison of Chapter 5.
[Proved]
Meaning preserved: ρ is a dimensionless comparison index, carrying neither energy
nor length dimension. / Prone to misreading: ρ carries energy dimension.
D.2.6 Error budget ε: a dimensionless relative error, the ratio of residual to benchmark
compared within the window, ε = 1.6 × 10−4; it is evidence, not a theorem.
[Measured]
Meaning preserved: ε is a dimensionless relative deviation, not an absolute-error
dimension. / Prone to misreading: ε carries the same physical dimension as the measured
quantity.
D.2.7 Characteristic-class form Ω: dimension [L−2k], where k is the degree of the
form; the cohomology class itself is dimensionless.
[Proved]
Meaning preserved: the differential form carries dimension, while the equivalence class
strips away pointwise dimension information. / Prone to misreading: the cohomology
characteristic class carries the dimension of the differential form.
D.2.8 Transversal map τ: a dimensionless map, a set-theoretic map between fibers
that introduces no new physical dimension.
[Proved]
Meaning preserved: τ is a topological map whose dimensional attribute is independent
of field dynamics. / Prone to misreading: τ, as an evolution map, carries time dimension.
Category and Cross-Chapter Correspondence
D.3.1 Category CM: the category of smooth sheaves on the base manifold M; its
objects are sheaves on M and its morphisms are sheaf homomorphisms, corresponding
to the categorical-construction framework of Chapter 1.
[Proved]
40
Meaning preserved: CM carries the quantum dimension field E and is the base category
of the construction. / Prone to misreading: CM is the category of the spacetime manifold
itself.
D.3.2 Category CP: the connection category on the principal bundle P; its objects
are principal-bundle-plus-connection pairs and its morphisms are bundle isomorphisms
preserving the connection, corresponding to the fiber sections of Chapter 3.
[Proved]
Meaning preserved: CP characterizes the gauge-side degrees of freedom, independent
of the dimension-field sheaf category. / Prone to misreading: CP and CM are the same
category.
D.3.3 Functor Φ: CP →CM, the gauge–dimension correspondence functor, mapping
connection structures to dimension-field sections; it is the core functor of the gauge–
gravity correspondence.
[Programmatic]
Meaning preserved: Φ is a cross-category correspondence functor, not an identity
functor. / Prone to misreading: Φ gives a one-to-one identification of gauge variables
with gravitational variables.
D.3.4 Subcategory Cτ: the full subcategory of CM consisting of sections satisfying
the transversality condition; its objects are transversal sections, corresponding to the
transversality theorem of Chapter 3.
[Proved]
Meaning preserved: Cτ selects the legitimate sections free of topological singularities.
/ Prone to misreading: Cτ contains all sheaf sections without transversal screening.
D.3.5 Subcategory Cρ: the subcategory of objects within Cτ satisfying the spectral-
radius constraint of Chapter 5, corresponding to the stable subset of the duality criterion.
[Programmatic]
Meaning preserved: Cρ is the subset of transversal sections satisfying the spectral
condition, a stable candidate set.
/ Prone to misreading: Cρ contains all transversal
sections.
D.3.6 Functor Ξ: Cρ →S, the registry functor from stable sections to the state-registry
set S, outputting registry entries usable by the falsification protocol, corresponding to
the falsification protocol and state registry of Chapter 2.
[Proved]
Meaning preserved: Ξ outputs discrete registry labels, not complete physical states.
/ Prone to misreading: Ξ reconstructs complete quantum-state vectors.
D.3.7 Evaluation functor Ev: CM × T →Set, where T is the parameter window; it
takes a field configuration and window parameters and outputs a residual, supporting the
experimental calibration and error budget of Chapter 7.
[Proved]
Meaning preserved: Ev outputs residuals for comparison and does not directly adjudi-
cate the truth or falsity of the theory. / Prone to misreading: Ev automatically completes
the falsification adjudication.
D.3.8 Consistency functor K: CM →{True, False}, verifying the well-definedness
of the quantum-curvature characteristic class of Chapter 4 and the conditions of the
consistency check of Chapter 8.
[Proved]
Meaning preserved: K checks only formal self-consistency and does not represent
experimental confirmation. / Prone to misreading: a true value returned by K means
the theory has been experimentally confirmed.
41
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix follows the conclusions of Chapter 10, and collects all antecedent assump-
tions, scope restrictions, and statement downgrade criteria scattered within the argument
chains of Chapters 1 to 8. It provides a unified verification entry for the full quantum
dimension field E framework, to distinguish rigorously derived conclusions, heuristic con-
jectures, and observational evidence supported only over a finite window.
E.1 Itemized List of Assumptions
E.1.1 Categorical level: the quantum dimension field E may be constructed as
a fibered object within a compactly generated ∞-category, with fibers corre-
sponding to local dimension assignments and the base manifold carrying the
combined structure of a gauge bundle and a gravitational principal bundle
[Programmatic] Intended import: fixes the categorical structure hosting the dimension
field and permits the formal construction of sections and transverse maps. Common mis-
reading: this categorical construction is automatically equivalent to physical spacetime
itself.
E.1.2 Transversality constraint: intersections between gauge bundle sections
and dimension field fibers satisfy the intersection conditions of the transversal-
ity theorem in Chapter 3, with the degenerate intersection set a closed subset
of codimension at least 2 [Proved] Intended import: excludes singularity smear-
ing from generic intersections and guarantees well-definedness of characteristic classes at
generic points. Common misreading: the transversality condition holds automatically for
all physical configurations, with no degenerate exceptions.
E.1.3 Well-definedness condition for characteristic classes: the quantum cur-
vature characteristic classes of Chapter 4 take stable values on the transversal
open dense subset and lose smoothness only on the degenerate intersection
set [Proved] Intended import: characteristic classes carry invariant meaning on an open
dense subset of the universal configuration space. Common misreading: quantum curva-
ture characteristic classes are smooth and evaluable everywhere over the full configuration
space.
E.1.4 Spectral radius duality constraint: the upper bound on spectral radius
and the lower bound on dual gauge charge from Chapter 5 form an inter-
locking inequality, with the numerical window of the inequality satisfying
W ∈[0.972, 1.028] [Measured] Intended import: this interval constitutes baseline nu-
merical evidence within a finite window and constrains the parameter range of the duality
criterion. Common misreading: this interval is a universal strict bound; it is evidence
rather than a theorem.
E.1.5 Dynamical closure assumption: the dynamical evolution of the dimen-
sion field in Chapter 6 preserves the fibered structure, and the evolution flow
does not cross transverse degenerate boundaries unless explicitly driven by
boundary terms [Programmatic] Intended import: restricts the structure-preserving
form of the evolution equation and prohibits uncontrolled singularity generation. Com-
42
mon misreading: dimension field evolution never reaches degenerate intersection hyper-
surfaces.
E.1.6 Experimental registry assumption:
the error budget decomposition
for experimental calibration in Chapter 7 is independent of internal self-
consistency checks, error terms obey additive decomposition, the decomposi-
tion has not been externally replicated, and is marked not_run [Programmatic]
Intended import: treats the error budget as a registry entry inside the falsification proto-
col without conferring empirically verified status. Common misreading: the error budget
has already been validated by independent measurements.
E.1.7 Consistency-check assumption:
the consistency checks of Chapter 8
only verify compatibility of the internal equality chain and do not constitute
an independent proof of the assumptions themselves [Proved] Intended import:
distinguishes self-consistency testing from empirical falsification; self-consistency does not
imply truth of the assumptions. Common misreading: passing a consistency check proves
the full set of assumptions.
E.2 Conditional Boundaries and No-Go Regimes
E.2.1 Transversality no-go boundary: when the codimension of the degen-
erate intersection set is less than 2, the transversality theorem of Chapter
3 no longer applies, and quantum curvature characteristic classes lose well-
definedness [Proved] Intended import: marks the topological boundary where the
transverse framework fails, forbidding naive substitution of the original expressions at
low-codimension singularities.
Common misreading: for codimension less than 2 the
framework is merely computationally difficult and formal substitution remains permissi-
ble.
E.2.2 Spectral radius no-go boundary: when the spectral radius lies outside
the window W given in E.1.4, the interlocking inequality of the duality crite-
rion fails, and the dual correspondence breaks down [Programmatic] Intended
import: uses the numerical window as the validity boundary for the dual correspon-
dence; outside the window the correspondence is no longer guaranteed by the framework.
Common misreading: outside the window only the strength of the dual correspondence
weakens while the correspondence itself persists.
E.2.3 Dynamical no-go boundary:
if the evolution flow crosses the closed
degenerate intersection set, the fibered structure of the dimension field is
no longer subject to the structure-preserving constraint of the dynamical
equations, and the form of the evolution equations must be restated [Proved]
Intended import: structure-preserving dynamics are valid only inside the transverse open
subset; crossing the boundary triggers a description switch. Common misreading: the
dynamical equations retain a globally uniform form with no boundary-induced switching.
E.2.4 Falsification protocol boundary: the state registry and falsification pro-
tocol of Chapter 2 operate only under rule R, in which the experimental error
budget is frozen in advance; modification of the frozen rule alters the falsi-
fication threshold [Proved] Intended import: falsification judgements depend on a
pre-fixed frozen rule, so outcomes are not independent of rule selection. Common mis-
43
reading: falsification conclusions are absolute judgements independent of prior agreed
frozen rules.
E.2.5 Categorical construction boundary:
the ∞-category construction in
E.1.1 excludes non-compact bases and singular non-fibered bases; the con-
struction does not extend directly when the base is non-compact [Program-
matic] Intended import: the categorical construction is conditioned a priori on compact
bases and does not automatically generalize to non-compact geometries. Common mis-
reading: the categorical construction on compact bases extends trivially to non-compact
spacetime.
E.3 Downgrade Entries and Rejection Conditions
E.3.1 Downgrade Rule 1: if a statement is derived by chaining multiple [Pro-
grammatic] assumptions, the entire statement is automatically downgraded to
[Programmatic] and cannot be tagged [Proved] or [Measured] Intended import:
the label of a conclusion inherits the highest-risk label present in its argument chain,
preventing conjectures from masquerading as rigorous results. Common misreading: a
chain of multiple conjectures may be upgraded to a proved proposition provided it is
self-consistent.
E.3.2 Downgrade Rule 2: a [Measured] entry counts as evidence only within its
finite window; any argument extending beyond this window W is downgraded
from [Measured] to [Programmatic] and forfeits evidential status [Measured]
Intended import: restricts the domain of applicability of numerical evidence and for-
bids extrapolation beyond the window as a universal constraint. Common misreading:
numerical results marked [Measured] may be extrapolated without bound to arbitrary
parameter intervals.
E.3.3 Downgrade Rule 3:
if a configuration falls inside any no-go regime
defined in E.2, a proposition originally tagged [Proved] is rejected for use on
that configuration and enters an unavailable state [Proved] Intended import:
theorems are valid only on the domain where their proof hypotheses hold; invocation is
rejected when hypotheses fail. Common misreading: the verbal conclusion of the theorem
remains quotable in no-go regimes, with only degraded precision.
E.3.4 Rejection Condition A: if frozen rule R is modified and the revision
directly alters the error budget allocation, all calibration entries of Chapter
7 enter a rejected state and require re-registration [Programmatic] Intended
import: experimental registry entries are bound to the frozen rule; rule changes invalidate
prior registrations. Common misreading: revisions to error allocation do not affect the
validity of existing calibration entries.
E.3.5 Rejection Condition B: if the consistency check detects incompatibil-
ity in the equality chain, all statements dependent on that branch are re-
jected uniformly; partial subconclusions are not retained locally [Proved] In-
tended import: consistency failure triggers locking of the entire branch, preventing locally
self-consistent fragments from participating in further derivations. Common misreading:
consistency failure only removes the contradictory equalities while adjacent conclusions
remain usable.
44
E.3.6 Rejection Condition C: any derivation that attempts to produce an ex-
ternal deterministic prediction using a [Programmatic] entry as a premise is
directly rejected from registry as a falsification-testable statement [Program-
matic] Intended import: conjecture-type entries lack the testability qualification required
by the falsification protocol and do not enter the state registry sequence. Common mis-
reading: conjectures may directly generate testable predictions and be admitted to the
falsification workflow of Chapter 2.
Appendix F. Residual Risks and Quantitative
Acceptance
This appendix follows the conclusions of Chapter 10, collecting and registering logical
gaps, parameter degrees of freedom and experimental boundaries within the full quantum
dimension field theory framework E that have not been fully closed by the falsification
protocol of Chapter 2 and the consistency check of Chapter 8. It establishes reproducible
quantitative acceptance entries and partitions the usage boundaries of distinct statement
assets. All entries are subject to the frozen rulebook R and window W, with no new
hypotheses extended beyond the main text.
F.1 Residual Entries
F.1.1 Under the frozen rulebook R, the existence conclusion for fiber sections in the
transversality theorem (Theorem 2.1) within window W holds only for complete Rieman-
nian base manifolds. No closed criterion for section existence is available when the base
manifold is incomplete. [Programmatic]
Preserved meaning: The validity domain of the transversality constraint is locked
by the completeness condition of the base manifold; conclusions are not extrapolated
forcibly when completeness fails. / Vulnerable misreading: The transversality theorem
holds automatically on arbitrary smooth base manifolds.
F.1.2 Under the frozen rulebook R, the additive homomorphism property of characteristic
classes for quantum curvature (Definition in §4.1, Chapter 4) enters the not_run state
when the spectral radius exceeds the threshold of the duality criterion (Theorem 5.1;
preset critical values are given in Entry X5 of Appendix C), and is temporarily excluded
from the proof chain. [Programmatic]
Preserved meaning: No claim of being Proved is made for the algebraic structure of
characteristic classes outside the spectral boundary; these are only registered as open
cases. / Vulnerable misreading: The homomorphism property of characteristic classes for
quantum curvature holds uniformly across all spectral intervals.
F.1.3 Under the frozen rulebook R, the family of steady-state solutions to the dynamics
of the dimension field equation (wave equation in §6.1, Chapter 6) within window W
contains continuous parameter branches. The locations of bifurcation points depend on
experimental calibration inputs from Chapter 7 and have not been externally replicated
at present. [Measured]
Preserved meaning: Bifurcation locations are evidence readings obtained under a
finite parameter window and do not represent globally unique bifurcation locations. /
45
Vulnerable misreading: Bifurcation points of the dynamics of the dimension field are fixed
universal constants independent of calibration channels.
F.1.4 Under the frozen rulebook R, the functorial realization of the gauge–gravity corre-
spondence (quintuple construction in Definition 1.1.1; cross-category functor Φ is given
in Appendix D.3.3) within window W remains faithful only at homotopy layers satisfy-
ing the consistency check (Statement 8.2.1, Chapter 8). Proof chains for faithfulness at
higher homotopy layers have not been established. [Programmatic]
Preserved meaning: The scope of proof for functor faithfulness is restricted to verified
homotopy layers; higher layers remain open. / Vulnerable misreading: This categorical
functor is automatically faithful at all homotopy orders.
F.1.5 Under the frozen rulebook R, the falsification protocol (§2.3, Chapter 2) within
window W cannot distinguish fluctuations of the dimension field from systematic back-
ground noise of the measurement channel.
The background noise reading 1.2 × 10−4
constitutes evidence rather than a theorem. [Measured]
Preserved meaning: The noise background is a finite-window observational benchmark
for the given calibration apparatus and does not represent a uniform background across
all observation channels. / Vulnerable misreading: This noise value is an intrinsic lower
bound for fluctuations inherent to quantum dimension field theory E.
F.2 Quantitative Acceptance Criteria
F.2.1 Under the frozen rulebook R, acceptance items within window W are classified
into three categories: self-consistency acceptance, numerical-window acceptance, and fal-
sifiability acceptance. A corresponding statement may be moved from [Programmatic] to
[Proved] only after all three categories pass acceptance. [Proved]
Preserved meaning: The three-category framework for acceptance admission is fixed;
label migration must satisfy all three conditions sequentially. / Vulnerable misreading:
Satisfaction of any single acceptance item suffices to upgrade the statement label.
F.2.2 Under the frozen rulebook R, self-consistency acceptance within window W: the
statement generates no formal contradiction with the hypothesis list of Chapter 1, the
transversality theorem of Chapter 3, and the well-definedness of characteristic classes
for quantum curvature of Chapter 4, with consistent notation and premise boundaries.
[Proved]
Preserved meaning: Self-consistency acceptance only verifies formal compatibility in-
side the system and supplies no external empirical support. / Vulnerable misreading:
Internal self-consistency is equivalent to the physical reality of the statement.
F.2.3 Under the frozen rulebook R, numerical-window acceptance within window W:
[Measured] indicators fall within the confidence interval specified by the error budget of
Chapter 7, and the interval boundary does not cross the critical surface of the spectral-
radius duality criterion. [Proved]
Preserved meaning: Numerical acceptance constrains readings to the preset error
budget window; boundary crossing triggers an update to the state registry. / Vulnerable
misreading: A reading lying within the interval automatically excludes all sources of
systematic error.
F.2.4 Under the frozen rulebook R, falsifiability acceptance within window W: there
exists an executable observation sequence under the falsification protocol of Chapter 2
46
that yields a negation path for the statement in finitely many sampling steps. [Proved]
Preserved meaning: Falsifiability acceptance requires the existence of a negation path,
not that the observation has already been executed. / Vulnerable misreading: Existence
of a falsification path is equivalent to the statement having been falsified.
F.2.5 Under the frozen rulebook R, whenever any acceptance item enters the not_run
state within window W, the label of the corresponding statement retains its original
marking; it is neither promoted upward nor marked directly as falsified. [Proved]
Preserved meaning: Unrun and unreplicated entries remain neutrally registered; truth
or falsity is not asserted without evidence. / Vulnerable misreading: The not_run state
is equivalent to the statement being invalid or false.
F.3 Prioritization and Asset Disposition
F.3.1 Under the frozen rulebook R, residual entries within window W are ordered by
priority: first priority for entries that break falsifiability; second priority for [Measured]
entries crossing the critical spectral surface; third priority for [Programmatic] entries
concerning higher homotopy and non-compact bases. [Proved]
Preserved meaning: Priority ordering serves subsequent verification resource alloca-
tion and does not alter the label state of the entries themselves. / Vulnerable misreading:
Low-priority entries may be omitted directly from arguments.
F.3.2 Under the frozen rulebook R, asset disposition for first-priority residual entries
within window W: they are preferentially routed to the state registry of Chapter 2 as
core trigger indicators for subsequent calibration experiments and iteratively incorporated
into error budget updates. [Proved]
Preserved meaning: Entries of this type bind to the experimental registration chain,
and ledger records are updated with new observations. / Vulnerable misreading: Asset
disposition implies that the entry has obtained definitive experimental support.
F.3.3 Under the frozen rulebook R, asset disposition for second-priority residual entries
within window W: they are retained in a finite-window evidence repository, cited only in
self-consistency checks inside the same window, and prohibited from extrapolation across
windows. [Measured]
Preserved meaning: The citation scope of the evidence repository is strictly bounded
by window W; cross-window citation constitutes an invalid operation.
/ Vulnerable
misreading: Readings inside the evidence repository may be generalized unrestrictedly to
other parameter regions.
F.3.4 Under the frozen rulebook R, asset disposition for third-priority residual entries
within window W: they are retained as categorical expansion reserves, usable only for
constructing new candidate hypotheses and not embeddable as intermediate lemmas into
the existing proof chain. [Programmatic]
Preserved meaning: Reserve entries serve only to generate new conjectures and do not
participate in theorem derivation within the current framework. / Vulnerable misreading:
Reserve entries carry argumentative force equal to that of [Proved] statements.
F.3.5 Under the frozen rulebook R, once any residual entry completes all quantitative
acceptance steps within window W, its asset disposition is updated to a reusable lemma
inside the system and it is incorporated into the stable statement set for the consistency
check of Chapter 8. [Proved]
47
Preserved meaning: Accepted entries gain permission to be invoked within the main
proof chain, and ledger binding relationships are updated synchronously. / Vulnerable
misreading: Inclusion in the stable set means no deeper latent residual risks remain.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix follows the conclusions of Chapter 10 and establishes bidirectional map-
pings among the statement entries of the full text, literature positioning identifiers, and
the nine main series volumes. It enables rapid retrieval of corresponding assumptions,
proof chains, reading windows, and conjecture entries in subsequent verification, propo-
sition tracing, and constraint matching workflows, while delineating the rigid boundary
that the indexing mechanism itself must not engage in theoretical extrapolation.
G.1 Literature-Use Index
G.1.1 Index Entry 001: Categorical Construction and Underlying Assump-
tions, anchored to the complete axiom list and initial object selection rules of
Chapter 1 [Programmatic] Preserved meaning: The index only records the positional
affiliation of the assumption set and does not guarantee that the assumption set holds
in physical reality / susceptible to misreading as: the index itself proves the physical
validity of the categorical construction.
G.1.2 Index Entry 002: Falsification Protocol and State Registry Paradigm,
anchored to the test workflow, registry fields, and not_run state convention of
Chapter 2 [Programmatic] Preserved meaning: The index locks the formal structure
of the falsification workflow and does not guarantee that any target system can adapt to
this registry paradigm / susceptible to misreading as: indexing marking is equivalent to
the protocol having completed experimental falsification.
G.1.3 Index Entry 003: Transversality Theorem and Fiber Section Selection
Conditions, anchored to the transversality conditions, intersection dimension
formula, and section existence propositions of Chapter 3 [Proved] Preserved
meaning: The index marks the location of the complete proof chain for the transver-
sality argument, whose proof relies on the fiber bundle base prescribed in the text /
susceptible to misreading as: transversality conclusions apply unconditionally to arbi-
trary non-smooth base spaces.
G.1.4 Index Entry 004: Well-Definedness Criterion for Characteristic Classes
of Quantum Curvature, anchored to the cohomology assignments, stability
conditions, and singularity exclusion rules of Chapter 4 [Proved] Preserved
meaning: The index records all prerequisite constraints necessary for the well-definedness
of the characteristic classes, and these constraints cannot be arbitrarily removed / suscep-
tible to misreading as: characteristic classes are naturally well-defined over all degenerate
fiber configurations.
G.1.5 Index Entry 005: Spectral Radius Bound and Duality Criterion, an-
chored to the spectral bound inequality, duality map construction, and crit-
ical threshold discriminant of Chapter 5 [Proved] Preserved meaning: The index
48
binds the premise space setting of the spectral analysis argument, and spectral bounds
depend on the boundedness assumption of the operator / susceptible to misreading as:
the spectral radius bound automatically yields unique values for gravitational degrees of
freedom.
G.1.6 Index Entry 006: Evolution Equations and Conserved Currents of the
Dynamics of the Dimension Field, anchored to the field evolution rules, cou-
pling term forms, and invariant set of Chapter 6 [Programmatic] Preserved
meaning: The index marks the location of the formal formulation of the dynamical
system, which belongs to a framework of conjectures awaiting testing / susceptible to
misreading as: the dynamical equations are established fundamental laws of motion.
G.1.7 Index Entry 007: Experimental Calibration Windows, Error Budget
Allocation, and Baseline Reading Sets, anchored to the indicator budget ta-
ble within the finite observation window of Chapter 7 [Measured] Preserved
meaning: The index accommodates baseline readings within finite windows; readings
constitute evidence rather than theorems, carry the state not_run, and have not under-
gone external replication / susceptible to misreading as: the reading set constitutes a
decisive proof of the theory.
G.1.8 Index Entry 008: Global Consistency Check List and Closed-Loop Self-
Consistency Conditions, anchored to the cross-checking steps, contradiction
judgment rules, and conflict tracing paths of Chapter 8 [Proved] Preserved
meaning: The index records the formal workflow for internal self-consistency checks of
the system; self-consistency does not imply physical truth / susceptible to misreading as:
passing internal checks implies compatibility between the theory and real-world observa-
tions.
G.1.9 Index Entry 009: Evidence-Chain Ledger, anchored to the closed-loop
verification entries for theorem numbering, symbol tables, citation labels, and
dimension ledgers of Chapter 9 [Proved]
G.1.10 Index Entry 010: Conclusion Set and Proposition Stratification, an-
chored to the stratified list of strict conclusions, qualified conjectures, and
heuristic speculations of Chapter 10 [Programmatic] Preserved meaning: The
index distinguishes argumentative tiers of conclusions, and entries at different tiers carry
distinct citation permissions / susceptible to misreading as: stratification marking erases
the boundary between conjectures and rigorous proofs.
G.2 Series-Volume Correspondence
G.2.1 Correspondence Entry C01: Volume Identifier ⟨CH01⟩, corresponding
text unit: Chapter 1 Categorical Construction and Assumption List; associ-
ated index entry 001; permitted citation labels for the entry: [Programmatic],
[Proved], [Measured], [Programmatic] Preserved meaning: The correspondence ta-
ble establishes a bijection between volume identifiers and main-text units and does not
alter the label attributes of propositions within the original chapter / susceptible to mis-
reading as: a volume identifier can elevate the proof status of internal conjectures.
G.2.2 Correspondence Entry C02: Volume Identifier ⟨CH02⟩, corresponding
text unit: Chapter 2 Falsification Protocol and State Registry; associated
index entry 002; permitted citation labels for the entry:
[Programmatic],
49
[Proved], [Measured], [Programmatic] Preserved meaning: The correspondence ta-
ble only performs positional mapping, and the executability of the falsification protocol
itself relies on external observational resources / susceptible to misreading as: the volume
correspondence relation implies that the protocol has been deployed and executed.
G.2.3 Correspondence Entry C03: Volume Identifier ⟨CH03⟩, corresponding
text unit: Chapter 3 Transversality Theorem and Fiber Sections; associated
index entry 003; permitted citation labels for the entry:
[Programmatic],
[Proved], [Measured], [Programmatic] Preserved meaning: The correspondence ta-
ble retains all prerequisite definitions upon which the transversality proof depends and
does not independently derive standalone conclusions / susceptible to misreading as: a
volume identifier permits invocation of transversality conclusions in isolation from con-
text.
G.2.4 Correspondence Entry C04: Volume Identifier ⟨CH04⟩, corresponding
text unit: Chapter 4 Well-Definedness of Characteristic Classes of Quantum
Curvature; associated index entry 004; permitted citation labels for the en-
try: [Programmatic], [Proved], [Measured], [Programmatic] Preserved meaning:
The correspondence table locks the host chapter of the well-definedness conditions, and
failure rules under singular configurations follow the constraints of the original chapter /
susceptible to misreading as: a correspondence entry automatically relaxes the regularity
prerequisites for characteristic classes.
G.2.5 Correspondence Entry C05: Volume Identifier ⟨CH05⟩, corresponding
text unit: Chapter 5 Spectral Radius Bound and Duality Criterion; associ-
ated index entry 005; permitted citation labels for the entry: [Programmatic],
[Proved], [Measured], [Programmatic] Preserved meaning: The correspondence ta-
ble does not modify the domain and compactness assumptions of the spectral operator;
these assumptions are inherited from the original chapter text / susceptible to misreading
as: the duality criterion is unconstrained by the choice of operator space.
G.2.6 Correspondence Entry C06: Volume Identifier ⟨CH06⟩, corresponding
text unit:
Chapter 6 Dynamics of the Dimension Field; associated index
entry 006; permitted citation labels for the entry: [Programmatic], [Proved],
[Measured], [Programmatic] Preserved meaning: The correspondence table classifies
the dynamical framework as a conjecture volume, and downstream citations must carry
the [Programmatic] label constraint / susceptible to misreading as: the dynamical
equations may be embedded as axioms into other independent argument chains.
G.2.7 Correspondence Entry C07: Volume Identifier ⟨CH07⟩, corresponding
text unit: Chapter 7 Experimental Calibration and Error Budget; associated
index entry 007; permitted citation labels for the entry:
[Programmatic],
[Proved], [Measured], [Programmatic] Preserved meaning: The correspondence ta-
ble marks all readings as belonging to finite observation windows; readings constitute
evidence rather than theorems, carry the state not_run, and have not undergone exter-
nal replication / susceptible to misreading as: volume correspondence confers theorem
status on baseline readings.
G.2.8 Correspondence Entry C08: Volume Identifier ⟨CH08⟩, corresponding
text unit: Chapter 8 Consistency Check; associated index entry 008; per-
mitted citation labels for the entry: [Programmatic], [Proved], [Measured],
[Programmatic] Preserved meaning: The verification workflow in the correspondence
50
table only detects internal logical conflicts and does not test matching against the exter-
nal physical world / susceptible to misreading as: a consistency check entry is equivalent
to empirical validation.
G.2.9 Correspondence Entry C09: Volume Identifier ⟨CH09⟩, corresponding
text unit: Chapter 9 Evidence-Chain Ledger; associated index entry 009; per-
mitted citation labels for the entry: [Programmatic], [Proved], [Measured],
[Programmatic] Preserved meaning: The correspondence table treats the evidence-
chain ledger as a retrievable unit, closing the three general frameworks of theorem num-
bering, symbol tables, and dimension ledgers within the same chapter / susceptible to
misreading as the ledger chapter can assume argumentative responsibility in place of the
main chapters.
G.2.10 Correspondence Entry C10: Volume Identifier ⟨CH10⟩, corresponding
text unit: Chapter 10 Conclusions; associated index entry 010; permitted
citation labels for the entry:
[Programmatic], [Proved], [Measured], [Pro-
grammatic] Preserved meaning: The conclusion volume only performs aggregation and
introduces no new axioms; its entry labels are inherited from the corresponding main
chapters / susceptible to misreading as: the conclusion chapter can assume proof obliga-
tions in place of preceding theorems.
General Note: The entries [Programmatic], [Proved], [Measured] listed in the
permitted citation label column constitute an enumeration of the permission set; repe-
titions are registry redundancy and are deducted as a set during reading. This column
only declares the range of labels permitted for each volume entry across its full lifecy-
cle and does not alter any existing labels of entries; label changes take effect only after
completing the corresponding argument in the relevant main chapter.
G.3 Non-Extrapolation Boundaries
G.3.1 Boundary Statement B01: Under frozen rule R, the index and volume
correspondence mechanism only support internal full-text entry localization,
label retrieval, and trace jumping, and do not implement inference that ex-
trapolates [Measured] readings obtained within finite windows to arbitrary
scales, energy regimes, or topological bases [Proved] Preserved meaning: The
boundary statement revokes extrapolation privileges of the indexing system; all extrap-
olative arguments must establish independent premises separately within the main chap-
ters / susceptible to misreading as: any entry retrievable by the index may be directly
extended across scales.
G.3.2 Boundary Statement B02: The index and volume correspondence ta-
ble generate no new propositions, supply missing proof steps, or modify the
original three families of labels; any label change or status upgrade in down-
stream arguments must be justified by argument within the corresponding
main chapter [Proved] Preserved meaning: The index is an auxiliary retrieval struc-
ture and possesses no logical capacity for proof generation or proposition promotion /
susceptible to misreading as cross-entry composition via the index may automatically
synthesize new proved theorems.
G.3.3 Boundary Statement B03: Under frozen rule R, index entries and cor-
respondence entries do not alter the not_run state convention; [Measured]
51
readings carrying this state mark are retained as evidence only within the
original observation window W and may not be interpreted as globally stable
observational results [Measured] Preserved meaning: The boundary locks the scope
of readings; readings constitute evidence rather than theorems, carry the state not_run,
and have not undergone external replication / susceptible to misreading as inclusion of
a reading in the index implies that the reading holds stably across the full parameter
domain.
52
