Quantum Dimension Field H: Formal Construction of
the Quantum Dynamic Dimension Field, Noise
Constraints, and Testable Predictions
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper constructs the mathematical skeleton of a quantum dynamic dimen-
sion field theory (FQDFT) and connects all of its quantitative assertions to an
external adjudication ledger. On the mathematical side it establishes four theorems
with explicitly graded conditional depth and one pure algebraic identity.
First,
the entropy-weighted quantization lemma for verification structures proves that the
assertion "the weight is identically one" holds only for a uniform verification distri-
bution, and gives a Fannes–Audenaert-type continuity bound under perturbation.
Second, the standard Bianchi identity for objects with connection in the represen-
tation category of a braid group, together with a solvability characterization of the
core curvature constraint: a nontrivial solution exists if and only if the cohomolog-
ical obstruction class of a twisted de Rham complex vanishes. Third, an absolute-
convergence theorem for the p-adic spectral zeta function in a half-plane, under
the condition that the spectral counting function satisfies Weyl-type polynomial
growth. Fourth, an orbit-uniqueness theorem for Hilbert-space-valued noise evolu-
tion equations under a dissipative generator and a Hilbert–Schmidt diffusion coef-
ficient. Fifth, a residue-expansion theorem for the quantum–classical degeneration
path, which under pole-structure and contour-position constraints on the integrand
yields the residue-dominated leading term; the exponentially small remainder holds
for a constructed kernel containing an exponential factor and is currently registered
as a condition to be completed. On the physical side, the cold-atom dimension-
locking protocol, the LiteBIRD noise optimization protocol and the finite-element
degeneration benchmark are all stated in pre-registered form; every numerical asser-
tion carries a ledger identifier and the status not_run, and no experiment is claimed
to have been executed. The position of the paper is that computability comes from
construction rather than declaration, and that the truth value of an experiment is
determined by the external ledger rather than by the author’s narrative.
Scope note. This is not a purely theoretical paper: it is bound to an external
ledger. All unexecuted computations and external adjudication entries are marked
not_run; every numbered statement carries three families of tags together with an
alignment line; and every reading labelled [Measured] is marked “evidence, not a
theorem”.
Keywords: representation category of the braid group; Bianchi identity; p-adic spectral
zeta function; Berkovich analytic space; dissipative semigroup; pre-registered experimen-
tal protocol
1
1
Introduction
This chapter serves as the general introduction to the entire article. It systematically
reviews the existing problems of statement structure in the field of quantum gravity,
establishes the evidence stratification rules uniformly followed throughout the article,
outlines the core construction ideas and empirical verification framework of the quan-
tum dimensional field H, and clarifies that this chapter undertakes only a programmatic
explanatory function, containing no specific theorem proofs or experimental operational
details.
1.1
Research Background and the Root of the Problem
Quantum gravity research has long faced two structural difficulties: mathematical ob-
jects lack machine-check-friendly complete definitions, and experimental assertions lack
external adjudication channels. The common root of both lies not in technical details
but in statement habits—placing definitions, theorems, simulations, and measurements
on the same evidence level, so that readers cannot distinguish whether a number is a
product of construction or a verdict of nature.
Statement (Statement 1.1). The two core difficulties in the field of quantum gravity
essentially originate from the mixed arrangement of evidence levels, rather than from the
absence of any single technical link. [Programmatic]
What is preserved: it only points out that confusion of statement levels is an impor-
tant source of cognitive obstacles, without presupposing the correctness of any particular
quantum gravity scheme. / What is easily misread: that all existing quantum gravity
approaches have been proven to contain irreparable logical defects.
This difficulty has three typical forms.
First, equations appearing side by side in
the same text may respectively be definitions, theorems, and fitting results—their truth
sources are completely different, yet they are typographically indistinguishable. Second,
numerical assertions often carry undeclared premise windows: an estimate valid within a
certain parameter interval is narrated as a universal conclusion, and the failure outside the
interval has no place to be stated. Third, narrative time is folded: post-hoc readings are
written as ex-ante predictions, and the distinction between pre-registration and post-hoc
explanation is erased in the final draft. This article does not assume that the above forms
can be eradicated once and for all; rather, it adopts an executable minimum discipline,
so that each statement carries an explicit label of its evidence level, and readers need not
trust the author’s restraint—they need only check the labels.
1.2
Evidence Stratification Discipline
This article adopts a strict evidence stratification discipline. All objects in the text are
divided into three classes. The first class is proven objects: under the assumptions explic-
itly listed in the text, a complete proof or a proof sketch coverable by standard literature
is given. The second class is conditional frameworks: the definitions are complete and
the derivation chain is reviewable, but at least one step depends on input not yet proven
in this article, and whether it holds is made explicit through conditional annotation. The
third class is registered assertions: quantitative predictions pointing to external objects,
whose truth can only be determined by ledger records; this article uniformly labels them
as not_run or Class U, and does not substitute narration for adjudication.
2
Definition 1.1 (Definition 1.1). All evidence objects in the text are uniformly divided
into three classes: proven objects, conditional frameworks, and registered assertions, each
following corresponding truth-determination and annotation rules. [Proven]
What is preserved: it establishes the classification criteria and truth-determination
boundaries for statements throughout the text, without changing the logical proof
strength of any specific conclusion. / What is easily misread: that the threefold division
itself can raise the proof level or empirical credibility of specific propositions.
The operational meaning of the threefold division is as follows. Refutation of a proven
object can fall only on its explicit premises: negating a proven theorem without negating
any of its assumptions is an invalid refutation. Refutation of a conditional framework falls
on its unclosed input: pointing out that some step depends on an unproven construction
constitutes a complete refutation of that framework, without touching the already closed
parts. The refutation channel for registered assertions is the ledger: neither the asserter
nor the refuter possesses its truth; only the records within the frozen window possess it.
This asymmetric arrangement is intentional: it makes objects of different evidence levels
bear different kinds of failure, thereby avoiding the two symmetric distortions of “partial
failure narrated as total collapse” or “overall survival narrated as locally risk-free.”
1.3
Overview of Core Mathematical Constructions
Under this discipline, the core mathematical constructions of this article are as follows.
Taking the semisimple rigid braided monoidal category given by the group algebra of
the Artin braid group and its Hecke quotient as the carrier (Jones 1987), this article
treats the constraint equation d∇FB =
1
2[ωB ∧⋆{dH}FB] for the curvature object FB
as a constraint rather than an identity—what holds identically on any object with a
connection is the standard Bianchi identity d∇F∇= 0, which is purely algebraic. The
solvability of the constraint is characterized by the obstruction class of the twisted de
Rham complex (Theorem 3.2).
Statement (Statement 1.2). The solvability of the curvature constraint equation can be
characterized by the obstruction class of the twisted de Rham complex, with the corre-
sponding conclusion fully proven in Theorem 3.2. [Proven]
What is preserved: it only declares that the conclusion has a complete proof chain in
Chapter 3; this chapter does not unfold the specific derivation steps and premise details.
/ What is easily misread: that this chapter has completed the entire proof process and
condition verification of Theorem 3.2.
The dimension parameter dH enters the theory through spectral geometry on
Berkovich analytic spaces:
under the condition that the spectral counting function
satisfies a Weyl-type upper bound, the spectral zeta function ζp(s) = Tr(D−s) converges
absolutely in the half-plane Re(s) > m, and its dimension-response map Φ(dH) satisfies
an explicit Lipschitz bound (Theorem 5.1).
Statement (Statement 1.3). Under the premise that the spectral counting function sat-
isfies a Weyl-type upper bound, the convergence of the spectral zeta function and the
Lipschitz bound of the dimension-response map are guaranteed by Theorem 5.1. [Proven]
What is preserved: the conclusion holds strictly depending on the Weyl-type upper
bound premise of the spectral counting function; the boundary condition cannot be ar-
bitrarily removed or weakened. / What is easily misread: that for any form of spectral
3
counting function, the spectral zeta function satisfies the stated convergence property
and Lipschitz bound.
The noise evolution dN = L(FB) dt + σdust dWt has a pathwise unique solution under
dissipative generator conditions (Theorem 5.2).
Statement (Statement 1.4). Given a dissipative generator satisfying regularity condi-
tions, the dimensional field noise evolution equation has a pathwise unique solution, with
the corresponding conclusion given by Theorem 5.2. [Proven]
What is preserved: the uniqueness of the solution strictly depends on the regular-
ity conditions satisfied by the dissipative generator, and does not cover general non-
dissipative, non-regular cases. / What is easily misread: that any form of noise evolution
equation possesses a pathwise unique solution.
The quantum–classical degeneration exhibits a residue-dominated structure under the
degeneration parameter λ = ℏ1/2|dH−4|, and the remainder term is of exponentially small
order under the construction choice where the contour kernel contains an exponential
factor, currently registered as a condition to be supplemented (Theorem 5.3).
Statement (Statement 1.5). The residue-dominated structure of the quantum–classical
degeneration is given by Theorem 5.3; the exponentially small order of the remainder
term depends on the construction choice of the contour kernel, which is registered as a
condition to be supplemented. [Proven] + pending registration
What is preserved: the residue-dominated leading term is proven under the assump-
tions of differential analyticity and pole structure; the exponentially small order of the
remainder term is a conditional conclusion, and is not cited as proven content before
its constructional premise is explicitly formalized. / What is easily misread: that all
quantum–classical transition processes naturally satisfy residue dominance and exponen-
tial decay characteristics.
Measurement 1.1 (Measurement Item 1.1). The first-peak multipole moment reading of
the cosmic microwave background temperature anisotropy power spectrum publicly released
by the Planck satellite in 2018 is l = 220.1 ± 0.5. [Measurement]
This is evidence, not a theorem.
What is preserved: it only records the numerical result of a public experimental
benchmark, serving as a reference anchor for subsequent cross-verification protocols. /
What is easily misread: that this reading can directly prove or falsify the dimensional
field constraint equation and spectral geometry conclusions of this article.
1.4
Physical Interface and Empirical Adjudication Principles
At the physical interface layer, this article does not claim to complete any experi-
ment. The cold atom protocol, the LiteBIRD optimization protocol, the Planck cross-
verification, and the finite element benchmark are given in the form of pre-registered
criteria, with all numerical targets bound to ledger numbers, placed under the read-only
ledger of Chapter 2.
Registration (Registration Item 1.1). The cold atom dimensional field detection pro-
tocol, the LiteBIRD optimization protocol, the Planck cross-verification, and the finite
element benchmark are all bound in pre-registered form to an external read-only ledger,
with current status not_run. [Programmatic]
4
What is preserved: all experimental assertions remain in ex-ante registered form and
have not yet entered the actual data collection and adjudication process.
/ What is
easily misread: that the above protocols have completed experimental runs and obtained
corresponding results supporting the conclusions of this article.
The entire empirical content of the theory can be summarized in one sentence: if
the external ledger confirms the pre-registered criteria within the frozen data window,
then the solvability of the constraint equation, the convergence of the spectral zeta, and
the uniqueness of the noise equation simultaneously acquire empirical carriers; if the
ledger negates the criteria, the mathematical skeleton of this article still stands indepen-
dently, and what is lost is the physical correspondence rather than the logical structure.
This asymmetry is intentionally designed: the validity of the mathematical part does
not depend on the adjudication of the experimental part, yet the adjudication of the
experimental part can reversely select the physical interpretation of the mathematical
framework.
The further meaning of this asymmetry deserves explicit statement.
The “reverse
selection” of the mathematical skeleton by experimental adjudication is not a vote on
mathematical truth, but a selection of “which mathematical framework carries the physi-
cal correspondence”: the same ledger negation can negate the physical correspondence of
framework A without touching the mathematical structure of framework B; in this case
what framework A loses is the empirical carrier, not the logical content. Correspondingly,
ledger confirmation likewise does not produce mathematical proof: the confirmation of a
pre-registered criterion only indicates that the construction bound to that criterion pos-
sesses empirical correspondence, not that any construction not covered by that criterion
likewise holds. Neither confirmation nor negation is permitted in this article to overflow
its bound object.
Statement (Statement 1.6). The logical self-consistency of the mathematical construc-
tions in this article and the results of experimental adjudication are mutually independent;
experiments can only screen physical correspondence relations and cannot negate the va-
lidity of the mathematical skeleton itself. [Programmatic]
What is preserved: it clarifies the separation principle between mathematical truth
and empirical applicability, distinguishing the different adjudication criteria of logical
self-consistency and physical reality. / What is easily misread: that the mathematical
constructions of this article necessarily possess physical correspondence and observable
empirical value.
1.5
Organization of the Full Text
The remainder of this article is organized as follows. Chapter 2 establishes the external
ledger and machine-check records, which is the root of the evidence structure of the
entire text. Chapter 3 gives the algebraic constructions on braided categories and weight
quantization. Chapter 4 states the experimental protocols, with all assertions given in
pre-registered form. Chapter 5 gives three analytical theorems and their conditional depth
annotations. Chapter 6 gives the integration framework and registered-class predictions.
Chapter 7 systematically reviews the conditional depth spectrum and constructions to be
completed. Chapter 8 concludes the full text and clarifies the pending adjudication list.
Statement (Statement 1.7). The full text arranges the content of each chapter in the
logical order of “ledger foundation – mathematical constructions – experimental proto-
5
cols – analytical theorems – integration predictions – conditional spectrum – conclusion.”
[Programmatic]
What is preserved: it only explains the chapter arrangement logic of the full text and
the core functional positioning of each chapter, and does not represent a ranking of the
proof strength of the conclusions of each chapter. / What is easily misread: that the
proof strength of the conclusions of subsequent chapters increases sequentially, or that
they depend on all conclusions of all preceding chapters.
Entropy-weighted quantization
the weight is identically one
only for a uniform distribution
Curvature constraint
solvability is equivalent to
a twisted de Rham obstruction
Spectral and noise evolution
p-adic zeta convergence
and orbit uniqueness
One formal skeleton, four graded theorems
each theorem carries its own conditional depth · a statement whose condition is
not closed is registered as such, never promoted by wording · the quantum–classical
residue expansion keeps its exponential remainder as a condition to be completed
External ledger under the frozen rulebook: every cold-atom, LiteBIRD and finite-
element reading is pre-registered with predicate, window and status not_run
Figure 1: The formal construction of this paper read from the top down. The three
upper boxes are three mathematical layers of one skeleton rather than three independent
sources of evidence: the quantization lemma fixes the entropy weighting, the curvature
constraint reduces solvability to an obstruction class, and the spectral and noise layers
supply convergence and uniqueness. The ledger is below the skeleton because a physical
assertion is not an adjudication until its registered predicate has actually been executed.
2
External Ledger and Machine-Check Record
This chapter is the root node of the evidentiary structure of the whole text; each subse-
quent chapter cites only the adjudication status registered in this chapter and does not
itself declare any completeness. The content of this chapter is read-only from the moment
of registration.
2.1
Freezing Rules
Ledger rulebook version R-FQDFT-v1.0, freezing date 2026-12-01. Rule points:
(1) Each machine-check record contains: assertion number, execution command, input
hash, output digest, exit code, runtime environment fingerprint, execution time.
(2) Pre-registered criteria are locked before data contact. No run result may trigger
adjustment of the criteria; if the criteria themselves are suspected of mismatch, they
may only be re-registered under a new version of the rulebook, and the original record is
retained.
(3) Zero backfill, zero retry: runs that fail after registration are retained as-is; deletion
or overwriting with a successful run is not permitted.
(4) Each record is accompanied by an opportunity-cost entry: the abandoned alter-
native model, the abandoned parameter range, and their estimated computational cost.
6
(5) The source category of all quantitative assertions is uniformly registered as “ex-
ternal ledger”, strictly separated from constructive statements.
The structural functions borne by the five rules are as follows. Rule (1) makes each
record independently reproducible: the input hash excludes the ambiguity of “a different
object was run”, the environment fingerprint excludes the ambiguity of “the result differs
on another machine”, and together they turn the record from narrative into data. Rule
(2) protects the ex-ante identity of the criteria: the force of the criteria comes from
their locked state before data contact; once run results are allowed to write back to
the criteria, the distinction between ex-ante and ex-post disappears, and pre-registration
degenerates into ex-post narrative. Rule (3) protects the right to existence of negative
records: failed runs are a component of the falsification channel; deleting failed records
is equivalent to deleting the failure channel of the theory, and the explicitization of the
failure channel is one of the sources of the hardness of this text (see Proposition 6.4.1).
Rule (4) prevents silent selection bias: if an abandoned computation is not registered,
its reason for abandonment cannot be audited; the opportunity-cost entry makes “what
was not run” an auditable fact. Rule (5) maintains the purity of source classification:
the readings of the external ledger and the truth source of constructive statements are
different, and mixing them returns to the statement-habit problem identified in Section
1.1.
The five rules together constitute a closed bookkeeping cycle: records are reproducible
(1), criteria cannot be written back (2), failures cannot be deleted (3), abandonments
cannot be silent (4), sources cannot be mixed (5).
If any one is removed, the cycle
develops a one-way valve, allowing some class of information to enter but not leave, and
the read-only nature of the ledger thereby fails.
7
2.2
Assertions — Ledger Master Table
Table 1: Ledger master table of assertions.
Number
Assertion
Adjudicator
Status
A1
Coq script compiles and the axiom list is
empty
Fixed-version coqc and
dependency libraries
not run
A2
χ2/dof ≤1.10 within the LiteBIRD
window (pre-registered criterion)
LiteBIRD DR1 frozen hash and
frozen pipeline
not run
A3
Noise-model optimization rate ≥30%
(pre-registered criterion, training/test split
frozen)
Same as above
not run
A4
∆dH = 0.0047 ± 0.0003
Sensitivity — variance propagation
recomputation
not run
A5
Planck cross-check residual spectrum falls
within 2σ
Planck public data fixed version
not run
A6
Under mesh refinement the residual
decreases at the expected order; the
nonzero-source-term benchmark holds
Containerized FEniCS fixed
version
not run
A7
p-adic response map Lipschitz constant
K ∈(0.081, 0.089)
Sampling script and parameters
frozen
not run
A8
Data repository DOI, code repository, and
JWST proposal number are resolvable
HTTP/DOI/API resolution
not run
A9
Main program exits with code zero inside
the container and produces output files
Container and dependency
manifest
not run
A10
Cold-atom dimension reading
dH = 2.65 ± 0.005
Raw interference fringes and error
budget
not run, contains manual
adjudication items
A11
Student-t degrees-of-freedom calibration
ν ∈(2.9, 3.1)
MLE recomputation on frozen data
not run
U1
JWST deep-field dimension perturbation
δdH < 0.005
No observational data currently
available
U-class registration, record
only
U2
Qualitative claims of the
“first”/“paradigm” type
Literature space not exhaustible
U-class registration,
author’s claim
Usage discipline for the master table: when an entry of the above table is cited anywhere
in the main text, only its status field and criterion text may be cited; its “expected result”
may not be cited. Specifically, “A10 status not run” is a legal citation, whereas “A10 is
expected to give dH = 2.65” constitutes no argument. The numerical values in the above
table are uniformly adjudication targets, not readings; readings can only be produced by
records within the frozen window.
2.3
Minimal Machine-Check Batch
The first batch adjudicates only existence and runnability, not the truth of content: re-
solvability of links, DOIs, and proposal numbers; Coq script compilation; Python syntax
check; data file hash registration. For entries that fail the first batch, their associated as-
sertions remain not run and the blocking reason is noted; the narrative is not downgraded
and nothing is deleted.
The separation between existence adjudication and content adjudication in the first
batch is necessary: a link that resolves successfully only proves that the object exists,
not that the object’s content supports any assertion; but a link that fails to resolve is
sufficient to block its associated assertion from entering the content-adjudication stage.
The blocking reason must be registered with the record, for the same reason as rule (3):
blocking is part of the adjudication history, and deleting the blocking record would leave
the subsequent not run status unexplained. The design intent of the minimal batch is
8
to split “whether it can be adjudicated” and “what the adjudication result is” into two
independent records; the former carries no truth value, and the latter does not bypass
the former.
2.4
Pre-Registered Statements in Ex-Ante Form
Assertions bound to the ledger take the ex-ante form, for example: under the freezing
rule R-FQDFT-v1.0, within the window W = LiteBIRD DR1@<frozen hash>, the metric
χ2/dof will not exceed 1.10. Ex-post narrative of the form “the model reduced 1.41 to
0.97” has no place in this ledger: 1.41 and 0.97 can only be registered as the comparison
baseline and the target reading, and the meaning of their difference is adjudicated by the
pre-registered criteria, not by narrative.
The key point of the ex-ante form lies in the fixing of tense: criteria are stated in the
future tense, readings are registered in the past tense, and the transition point between
the two is the moment of data contact. Before the transition point, the assertion has no
truth value, only form; after the transition point, the form can no longer be changed,
and only records can be added. Any narrative that writes readings back into the criteria
violates the principle of fixed tense; the way to correct it is not to polish the wording,
but to re-register a new version of the criteria, with the original criteria retained together
with its violation record.
2.5
Debt Location and Read-Back Discipline of the Ledger
The ledger simultaneously serves as a debt list: each not run entry is a location coordinate
on the list of theoretical debts, and its debt content is not “the assertion is unproven”
but “the interface between the assertion and the rest of the theory has not yet undergone
adjudication”. The location rules for debts are as follows: when a proven conclusion is
negated, the negation must fall on the premises explicitly listed by that conclusion, and
the scope of the affected debts is then determined by the downstream citation table of
those premises; when a registered assertion is negated, the negation falls within the frozen
window of the ledger, and what the theory then loses is the empirical carrier bound to
that assertion, while the proven part of its mathematical skeleton is unaffected. The
two kinds of negation act on different levels, and the function of the ledger debt list is
precisely to keep the two from ever settling accounts for each other.
Read-back discipline constrains the way subsequent chapters cite the ledger: when
Chapters 3 through 8 and all appendices cite ledger entries, they may cite only the status
field and the criterion text, and may not in any way draw on the adjudication result in
advance; any argumentative step that depends on the expected content of an entry rather
than its registration status is automatically downgraded to a conditional framework. The
test of read-back discipline is mechanical: retrieve every ledger citation in the whole text
and check whether the field cited belongs to the two classes of status and criterion;
compliance is thereby decided.
9
3
Formal Mathematical Framework: Braided
Categories, Curvature Constraints, and Weight
Quantization
The preceding text has established evidence stratification and the read-only ledger as the
root nodes of the whole paper; within this boundary, the present chapter supplies the al-
gebraic foundation on braided categories, the solvability characterization of the curvature
constraint, and entropy weight quantization, and registers the functorial construction of
the noise model as a conditional framework. The existence of all physical inputs is not
adjudicated in this chapter, and unrun items remain not_run.
3.1
Algebraic Foundation of the Representation Category of the
Braid Group
Take the group algebra kBn of the Artin braid group Bn over a field k of characteristic
zero; its Hecke quotient is semisimple under generic parameters (Jones 1987), thereby
giving a semisimple rigid braided monoidal category Rep(B) over k. Rigidity endows
every object X with left and right duals X∗, and the braiding cX,Y : X ⊗Y →Y ⊗X
is induced by the representation of the generators σi. All algebraic constructions in this
paper are carried out inside this category.
Let E be an object over Rep(B), let ∇: E →E ⊗Ω1 be a connection, and define the
curvature as F∇= ∇2 ∈End(E) ⊗Ω2. The following identity is purely algebraic.
Proposition 3.1 (Standard Bianchi identity). On any object with connection, d∇F∇= 0.
Proof sketch. d∇F∇= ∇◦∇2 −∇2 ◦∇acts on sections; after expanding by the Leibniz
rule the terms cancel to zero, and the rigid structure guarantees sign compatibility. This
is a standard second-order covariant derivative computation and depends on no analytic
assumption.
[Established]
Preserved meaning: d∇F∇= 0 is a purely algebraic identity on any object with
connection.
/ Liable to be misread as: it implies that the core curvature constraint
equation holds automatically on any object; or, equivalently, the fact that d2
∇α = [F∇∧α]
is nonzero under general background curvature is misrecorded as d2
∇= 0.
The corollary of Proposition 3.1 is crucial to the evidence discipline of this paper: the
core equation
d∇FB = 1
2[ωB ∧⋆dHFB]
does not hold on general objects; it is a constraint condition. Any statement claiming
that this equation is “proved to hold” confuses an identity with a constraint. The position
of this paper is: this equation defines the candidate object class of the theory, and its
solvability is handled by the characterization theorem below.
Theorem 3.1 (Solvability characterization of the curvature constraint). Let (E, ∇) be an
object with connection over Rep(B), let ωB be a given 1-form valued in the endomorphism
bundle, and let ⋆dH be a linear operator depending on a real parameter dH. Define the
first-order differential operator
Dω,dH(α) = d∇α −1
2[ωB ∧⋆dHα]
10
acting on End(E) ⊗Ωk. Then the following stratified conclusions hold:
(i) The second composite of the operator D has an explicit closed form on the Ω2 layer:
for any α ∈End(E) ⊗Ω2,
D2α = [F∇∧α] + cross term1 + cross term2 + 1
4[ωB ∧⋆dH(ωB ∧⋆dHα)],
where the first term [F∇∧α] is the background curvature contribution (the standard
action of d2
∇on valued quadratic forms, with graded signs), the two middle terms are
the first-order cross terms of d∇with [ωB ∧⋆dH·], and the last term is the quadratic
composite of ωB. In particular: when the background connection is flat (F∇= 0)
and the two cross terms satisfy, on quadratic forms, the additional hypothesis of
antisymmetric cancellation (a sufficient condition for this cancellation is registered
as pending verification and placed on the to-be-completed list of Section 7.2.1), D2
vanishes trivially on that layer; when F∇̸ = 0 the first term does not vanish and
closure on the Ω2 layer fails. Hence “the Ω2 layer is always closed” is a stratified
conclusion whose layer-internal premises are background flatness and cancellation
of the cross terms, not an unconditional identity; in general backgrounds, whether
D2 vanishes is adjudicated uniformly by the compatibility condition of (ii).
(ii) D constitutes a global chain complex (that is, D2 = 0 for all degrees k) if and only
if the compatibility condition C(ωB, dH) = 0 holds, where C(ωB, dH) is a polynomial
valued in End(E) ⊗Ωk+3 whose first-order explicit expansion is
C(ωB, dH)(α) = [F∇∧α]+[d∇ωB ∧⋆dHα]+[ωB ∧⋆dHd∇α]−1
2[ωB ∧⋆dH(ωB ∧⋆dHα)].
The first term is precisely the principal background-curvature term; its first-order
cross terms take the form of curvature commutators. The complete explicit construc-
tion of the second-order cross terms is registered as a condition pending completion.
Since the first term [F∇∧α] does not depend on ωB or dH, global complexness nec-
essarily involves background flatness (or curvature cancelled by the ωB structure;
see the second-order term criterion).
(iii) When the compatibility condition holds and D constitutes a chain complex, the
solution set of the equation d∇FB = 1
2[ωB ∧⋆dHFB] is the affine space F0 + H0(C•),
where F0 is any particular solution and H0 is the zeroth cohomology of the complex;
a nontrivial solution exists if and only if the obstruction class of the right-hand
side in the complex, [1
2(ωB ∧⋆dHFB)] ∈H1(C•), vanishes. The zero solution of the
homogeneous equation always exists and does not depend on whether the obstruction
class vanishes.
Proof sketch. (i) Substitute an element of the Ω2 layer directly into D2: d2
∇α = [F∇∧
α] (with graded signs); this step is precisely the dual statement of Proposition 3.1 —
Proposition 3.1 asserts d∇F∇= 0, not d2
∇= 0, so [F∇∧α] does not vanish when F∇̸ = 0
and must be retained explicitly in the closed form. The two first-order cross terms arise
from expanding by the Leibniz rule and take an antisymmetric combination, and the
quadratic composite of ωB is given by definition; in the flat background with cross terms
cancelled, all four terms vanish. (ii) Expand D2α for general degree k to obtain four
terms: d2
∇α, the cross term of d∇with the bracket, the cross term of the bracket with
d∇, and the quadratic composite of the bracket; the d2
∇term is incorporated into the
compatibility condition in the form [F∇∧α], and merging the remaining three terms
11
gives the first-order expansion of C(ωB, dH); hence global complexness is equivalent to
C(ωB, dH) = 0. (iii) The affine structure follows from the linearity of the equation: the
difference of two solutions is annihilated by D; the obstruction class is the standard
lifting-obstruction argument and concerns only nontrivial solutions; the zero solution can
be verified directly to satisfy the homogeneous equation identically.
Conditional depth: conclusion (i) is an established object (a stratified statement whose
layer-internal premises are background flatness and cancellation of cross terms); the first-
order expansion of conclusion (ii) is established, while the second-order terms are condi-
tions pending completion; conclusion (iii) is an established object, but its applicability
depends on the compatibility condition of conclusion (ii) holding. This paper does not
claim any specific (ωB, dH) for which the global compatibility condition holds — that is a
matter for the physical input layer, whose existence question is registered as a conditional
framework and is partially undertaken by the spectral construction of Chapter 5 under
additional assumptions.
Applicability boundary and failure criterion: if C(ωB, dH) is nonzero, then D does
not constitute a global complex and the language of global cohomology fails; in particu-
lar, since the first-order expansion of C contains the principal term [F∇∧α], a non-flat
background automatically gives C̸ = 0, so global complexness is possible only under a
flat background or a parameter combination in which curvature is cancelled by ωB, and
whether the latter is feasible falls within the scope of the second-order term criterion.
In that case only the stratified conclusion on the Ω2 layer holds, and that layer conclu-
sion presupposes flatness and cancellation of the cross terms. If the obstruction class is
nonzero, the constraint equation has no nontrivial solution and the candidate object class
contains only the zero solution. This failure criterion is explicit and depends on neither
the analytic layer nor the experimental layer.
[Established]
Preserved meaning: the truth condition for nontrivial solutions of the core equation
is compressed into whether the first-order cohomology obstruction class of the twisted
complex (the compatibility condition containing the full form of the principal curvature
term [F∇∧α]) vanishes, with the zero solution always holding independently of the
obstruction class; the stratified closure of the Ω2 layer presupposes background flatness.
/ Liable to be misread as: the standard Bianchi identity has already proved that the core
curvature equation has nontrivial solutions on any object; or the closure of the Ω2 layer
is unconditional and independent of background curvature.
3.2
Weight Quantization: A Corrective Theorem
A common narrative practice is to define a “global confidence” and assert that it is
identically equal to one. This paper proves in theorem form: under the standard entropy
definition, the assertion of identical equality to one holds only for degenerate distributions,
and we give a computable weight definition that is honest to the data.
Suppose the theory depends on n underlying lemmas, the i-th lemma undergoes vi
independent verifications, the total number of verifications is V = P vi, and the nor-
malized frequency is pi = vi/V .
Define the verification entropy of the lemma graph
H(p) = −P pi ln pi, and define the entropy weight
w = H(p)/ ln n.
12
Theorem 3.2 (Range, characterization, and perturbation stability of the entropy
weight). (i) Range: w ∈[0, 1], and w = 1 if and only if p is the uniform distribution
(all lemmas equally verified).
(ii) Stability: let a perturbation move p to q, with total variation distance TV(p, q) ≤ε.
Then
|w(p) −w(q)| ≤ε ln(n −1)/ ln n
+ h(ε)/ ln n,
where h(ε) = −ε ln ε −(1 −ε) ln(1 −ε). In particular, for fixed n, w is a continuous
function of the verification count distribution: the right-hand side of the bound consists
of the first-order term ε ln(n −1)/ ln n and the binary entropy term h(ε)/ ln n, both of
which tend to zero as ε →0, so an arbitrarily small perturbation of the verification counts
induces an arbitrarily small drift of the weight.
(iii) Lower-bound rigidity: if some lemma has zero verifications (pi = 0 for some
i), then w ≤ln(n −1)/ ln n, with equality if and only if the remaining verifications are
uniformly distributed.
Proof sketch. (i) is a direct corollary of Gibbs’ inequality, the uniform distribution
uniquely maximizing entropy. (ii) is the Fannes inequality and its Audenaert sharpening,
substituted into the definition. (iii) follows from a maximum-entropy computation on
the support set.
Applicability boundary: w is a function of the verification count distribution, not a
probability of the theory’s truth; Theorem 3.3 guarantees only the range, unique maxi-
mum, and perturbation stability of the entropy weight, not the completeness of the lemma
set itself. If n = 1, the denominator ln n is zero and the definition requires a separate
convention; this paper does not include this degenerate case in its scope of use.
[Established]
Preserved meaning: the range, unique maximum, and perturbation stability of the
entropy weight w are controlled by explicit inequalities. / Liable to be misread as: w = 1
can be declared by narrative without relying on a uniform verification distribution.
Example (Finite readings of the entropy weight). Take n = 4. If p = (1/4, 1/4, 1/4, 1/4),
then H(p) = ln 4 = 1.386294361 . . . and w = 1; if under the same n the support con-
sists of three equally weighted items, that is, p = (1/3, 1/3, 1/3, 0), then H(p) = ln 3 =
1.098612289 . . . and w = ln 3/ ln 4 ≈0.792481. The above readings are evidence, not
theorems.
[Measurement]
Preserved meaning: the finite uniform example gives w = 1, and the zero-verification
support example gives the reading w ≤ln(n −1)/ ln n. / Liable to be misread as: the
finite example replaces the proof of Theorem 3.3.
The evidential function of Theorem 3.3 lies in cutting the circular argument: w = 1
is no longer a “proved property” but a constructed value under a uniform verification
structure. The weight of a lemma graph is a computable bookkeeping quantity, and its
sensitivity to verification perturbations is given by an explicit formula. This provides an
algebraic-side counterpart to the robustness statement of the spectral theorem in Chapter
5: robustness at the algebraic layer is a corollary of entropy continuity, while robustness
at the analytic layer is a corollary of spectral perturbation; the two are structurally
isomorphic but mutually independent.
13
3.3
Algebraic Construction of the Noise Model (Conditional
Framework)
The construction of the noise object begins with a category mapping. Define the target
category Noise: objects are random modules equipped with covariance operators, and
morphisms are covariance-preserving linear maps. Define the functor F : Rep(B) →
Noise: on the object layer, F(X) = Sym2(X) equipped with a Student-t heavy-tailed
covariance structure; on the morphism layer, F(f) = Sym2(f). The mixed noise is written
as
Nκ = F(Sym2(B)) ⊕(K ⊗Tψ),
where ⊕is the direct sum, ⊗is the tensor product, K is the dust component, and Tψ is the
wavelet component (the wavelet basis of Daubechies 1992 serving as the representation
basis for instrumental noise).
Remark 3.1 (Conditional depth of the noise functor). The well-definedness of the func-
tor F depends on the cocompleteness details of the “random module” category, and the
functoriality of its morphism layer has not yet passed a complete type check; this paper
registers it as a conditional framework, and Chapter 7 gives the type-check list. The cor-
respondence between the degrees of freedom ν and the representation dimension (Sym2
acts on the representation space rather than on the group itself; the quotient structure
of dim Sym2(B) gives ν = 3) is a constructive choice, and its empirical calibration is
bound to assertion A11, which is not_run.
Under the frozen rule R-FQDFT-v1.0, a
recomputation of the frozen data for A11 will give ν ∈(2.9, 3.1); the current status is
not_run.
[Program]
Preserved meaning: the well-definedness of the noise functor and ν = 3 are registered
only as a conditional construction and bound to not_run. / Liable to be misread as: the
Student-t heavy-tailed covariance and ν = 3 have been calibrated by data.
Applicability boundary and risk: Remark 3.1 does not treat the cocompleteness of the
random module category as an established conclusion; if the cocompleteness details fail,
the object-layer and morphism-layer mappings of F can be used only as formal notation.
ν = 3 is a constructive choice, not a fixed value inverted from observations; its empirical
content enters the ledger only through the ex ante criterion of A11, and is currently
not_run.
14
4
Experimental Verification Protocol (Pre-Registered
Statements)
Three pre-registered protocols, one frozen rulebook
Cold-atom locking
dimension-locking predicate
and observation window
LiteBIRD noise
optimization target and
null hypothesis fixed
Finite-element benchmark
degeneration residual and
preset tolerance
Ledger entry CA
status not_run;
no executed locking reading
is claimed
Ledger entry LB
status not_run;
the reported optimum is
evidence, not a theorem
Ledger entry FE
status not_run;
a missing condition stays
registered as a condition
Figure 2: Pre-registration structure of the three physical protocols. Each branch fixes
its predicate, input domain and observation window before any reading is taken; only
then can a ledger entry be adjudicated. All three entries remain not_run here: the paper
supplies the registration, not an executed measurement, and a reading is never promoted
into a theorem by surrounding prose.
Building on the preceding formal construction of the quantum dimension field H, the
braided category curvature constraints, and the weight quantization system, this chap-
ter presents three independent experimental and numerical verification protocols in fully
pre-registered form. All criterion thresholds, parameter values, and error budgets are
pre-registered settings; final adjudication authority rests with the external ledger sys-
tem. This chapter reports no completed experimental results and no post-hoc analytical
conclusions.
4.1
Cold Atom Dimension Locking Protocol
Definition 4.1 (Dimension-modulated optical lattice potential). In a
87Rb Bose–
Einstein condensate system, a one-dimensional optical lattice potential is loaded in
the form V (x) = V0| cos(kLx · Γ(dH))|2, where the dimension modulation function
is Γ(dH) =
R
MdH ωB dµp, with µp a measure on the Berkovich analytic space MdH
(Berkovich 1990).
Preserved meaning: the spatial period of the optical lattice potential is uniquely
determined by the spectral measure integral of the dimension field, providing a physical
coupling interface for dimension observation.
/ Commonly misread as: this integral
has been rigorously proved to be well defined for all values of dH and can be directly
substituted into arbitrary experimental parameters to complete the calculation.
[Programmatic]
Remark 4.1 (Precondition for integral well-posedness). The well-definedness of the above
dimension modulation function integral depends on the spectral construction result of Sec-
tion 5.1; this protocol registers it as a conditional framework. If the spectral construction
does not hold, the dimension locking mechanism of this protocol fails entirely.
15
Preserved meaning: the validity of this protocol is preconditioned on the spectral
construction theorem of Chapter 5 holding, and belongs to a conditional experimental
design scheme. / Commonly misread as: the well-posedness of the integral has been
proved in this chapter, and the protocol is unconditionally executable.
[Programmatic]
Theorem 4.1 (Spectral dimension–correlation decay correspondence for fractal lattices).
Within the harmonic analysis framework of regular self-similar fractal lattices, the spatial
decay exponent of the second-order density correlation function G(2)(∆x) and the spectral
dimension dH have a unique one-to-one mapping relation; this conclusion has a complete
functional-analytic proof chain (Kigami 2001).
Preserved meaning: at the pure mathematics level, the correspondence between spec-
tral dimension and correlation decay has a rigorous proof, providing a theoretical mapping
basis for dimension observation. / Commonly misread as: this correspondence has been
experimentally verified in cold atom physical systems, and the measured dimension value
can be directly output.
[Established]
Proposition 4.1 (Adaptability assumption for cold atom systems). Applying the above
fractal lattice correspondence to the 87Rb optical lattice condensate system, the effective
spectral dimension dH can be inverted by measuring the density correlation function; this
adaptability is registered as a conditional assumption, depending on the dimension mod-
ulation mechanism of the optical lattice potential holding.
Preserved meaning: this protocol assumes the mathematical correspondence can be
transferred to the cold atom optical lattice system; the adaptability itself has not received
empirical support. / Commonly misread as: the correspondence in the cold atom system
has been rigorously proved, and there is no possibility of adaptability failure.
[Programmatic]
Definition 4.2 (Total dimension measurement error decomposition). The total dimen-
sion measurement error is ∆dH = σfit + δph, where σfit is the 95% confidence half-width
of the least-squares fit, and δph is the phonon residual scatter of five independent repeated
experiments.
Preserved meaning: the total error is linearly decomposed into statistical fitting and
systematic residual sources, providing a verifiable splitting rule for the error budget. /
Commonly misread as: this decomposition covers all possible error sources, and there are
no unaccounted systematic error terms.
[Programmatic]
Pre-registered criterion (Cold atom protocol precision threshold). When σfit ≤0.002
and δph ≤0.003, the measurement precision of this protocol is judged to meet the standard;
the composite criterion is bound to assertion A10, current status not_run.
Preserved meaning: only when both error terms simultaneously satisfy the thresholds
does the measurement result possess the statistical credibility required by pre-registration.
/ Commonly misread as: this threshold is the optimal precision achievable in experiment,
and breaking the threshold proves the dimension field theory holds.
[Programmatic]
16
Proposition 4.2 (Theoretical prediction of interference filtering gain). The signal-to-
noise ratio gain of Mach–Zehnder interference filtering is expected to fall in the interval
[38%, 42%]; this interval is a theoretical prediction value, with the source of the proposition
given in Chapter 6; its true value is adjudicated from the raw interference fringes, and
the ledger contains a manual adjudication step.
Preserved meaning: the gain interval is a pre-registered prediction based on dimension
field theory, and the final true value is subject to the raw experimental fringe data. /
Commonly misread as: this gain interval has been experimentally confirmed and can be
directly cited as an established performance indicator.
[Programmatic]
Protocol rule (Data freeze integrity requirement). Raw interference fringes, the Boot-
strap resampling script, and the error budget table must be frozen together with the raw
data; files stored only in the author-controlled repository are registered for existence only,
not for content truth value.
Preserved meaning: core experimental data and analysis code must be frozen in ad-
vance to avoid post-hoc parameter tuning and to safeguard the rigor of the pre-registration
process. / Commonly misread as: all analysis code and intermediate files must be made
public, and any undisclosed data is treated as invalid results.
[Programmatic]
4.2
LiteBIRD Noise Optimization Protocol
Pre-registered criterion (LiteBIRD protocol binding rules). Under the frozen rule R-
FQDFT-v1.0, within the window W = LiteBIRD DR1@⟨frozen hash⟩, the training set
and test set split is frozen with a fixed random seed; this criterion is bound to assertions
A2, A3, A4, A11.
Preserved meaning: the data split and processing rules are completely frozen before
touching the data, and all criteria are pre-set fixed standards. / Commonly misread as:
the LiteBIRD DR1 data has been processed and actual results meeting the criteria have
been obtained.
[Programmatic]
Baseline reading (Conventional processing pipeline comparison baseline). The χ2/dof
readings of the conventional cosmic microwave background processing pipeline on three
noise sources—instrumental thermal noise, cosmic dust, and dimension response
residual—are registered as the comparison baseline; this baseline is the standard output
reference value of a public pipeline, and is evidence, not a theorem.
Preserved meaning: the baseline values come from the standard performance of an
existing public processing pipeline, serving as a reference for optimization effectiveness.
/ Commonly misread as: this baseline is the theoretical threshold proposed in this paper,
used to directly adjudicate whether the dimension field exists.
[Measurement]
Pre-registered criterion (LiteBIRD protocol acceptance thresholds). The noise pro-
cessing pipeline proposed in this paper must simultaneously satisfy four conditions on the
frozen test set: χ2/dof not exceeding 1.10; optimization rate relative to the baseline not
17
less than 30%; the recomputed dimension error propagation value falling in the inter-
val 0.0047 ± 0.0003; and the Student-t degrees-of-freedom maximum likelihood calibration
value falling in the interval (2.9, 3.1).
Preserved meaning: only when all four conditions are simultaneously satisfied can the
noise optimization protocol be judged to meet the standard; if any one condition is not
satisfied, the entire batch of criteria does not hold. / Commonly misread as: satisfying
this criterion directly proves that the quantum dimension field possesses physical reality.
[Programmatic]
Defense rule (Overfitting prevention mechanism). The test set does not participate in
any parameter tuning process; any parameter selection behavior based on test set perfor-
mance automatically triggers invalidation of the entire batch of criteria.
Preserved meaning: strictly isolate training and testing stages to eliminate overfitting
false positives caused by data leakage. / Commonly misread as: the number of parameter
tuning iterations on the training set is unlimited, and as long as the test set is not touched,
the standard is met.
[Programmatic]
Algorithm 4.1 (Expectation-maximization parameter estimation). The expectation-
maximization algorithm maximizes the likelihood L(θ) = exp(−1
2∥W −1( ˆC BB
ℓ
) −FB∥2
H1)
over θ = (ν, σdust, ψ).
The forward model forward_model and the EM convergence
criterion must have their source-code hashes frozen before data contact.
Preserved meaning: the algorithm structure and convergence rules are frozen in ad-
vance to avoid post-hoc algorithm adjustment to fit the data distribution. / Commonly
misread as: this algorithm has been proved to converge to the global optimum for all
noise distributions.
[Programmatic]
Cross-validation rule (Planck independent dataset validation). This rule is bound to
assertion A5; the residual spectrum is recomputed on an independent public Planck data
release, with the criterion that the recomputed residual falls within the 2σ confidence
interval; when the conclusions from the two data sources conflict, they are presented as
separate ledger records, without reconciliation and without averaging.
Preserved meaning: independent datasets are used for cross-validation, and when
results conflict, dual records are retained rather than forcibly unified.
/ Commonly
misread as: the results from the two datasets must agree, and disagreement indicates an
error in the dimension field theory.
[Programmatic]
4.3
Finite Element Degradation Benchmark (Pre-Registered)
Benchmark design rule (Manufactured solution false-positive defense). All benchmark
runs employ a manufactured solution with nonzero source term and nontrivial boundary
conditions, for which the exact analytical solution is known; residuals are computed using
the exact error metric, and the operator norm is not used as the error metric standard.
18
Preserved meaning: manufactured test cases with known exact solutions avoid false
passes by the zero solution, and the error metric is directly benchmarked against the exact
analytical solution. / Commonly misread as: the operator norm metric is completely
unreliable, and all numerical computations must not use the operator norm.
[Programmatic]
Convergence requirement (Algebraic convergence order of grid sequences). On the
uniform grid sequence 16/32/64/128, the numerical solution error must exhibit algebraic
convergence order; numerical implementations that do not satisfy algebraic convergence
order are deemed to fail the benchmark.
Preserved meaning: algebraic convergence under grid refinement is a necessary crite-
rion for the correctness of the numerical method. / Commonly misread as: as long as
the convergence order meets the standard, the absolute error of the numerical solution is
guaranteed to satisfy the preset precision requirement.
[Programmatic]
Definition 4.3 (Dimension degradation path). The dimension degradation path is taken
as g(ℏ) = 4 −cℏ1/2, where c = 0.48 is a pre-registered fixed parameter; the parameter
source is given in Chapter 6.
Preserved meaning: the functional form and parameter values of the degradation path
are pre-registered settings and must not be adjusted or modified post hoc. / Commonly
misread as: this degradation path is the only physically feasible path for dimension field
evolution.
[Programmatic]
Pre-registered criterion (Degradation path residual adjudication targets). The nu-
merical residual target values at the two characteristic points ℏ= 10−2 and ℏ= 10−3 are
registered as adjudication targets; current status not_run.
Preserved meaning: the residual thresholds at the two characteristic scales are pre-set
acceptance criteria. / Commonly misread as: the residual target values at these two
points have been verified by numerical computation to be stably achievable.
[Programmatic]
Residual reporting rule (Tensor norm specification). The energy–momentum tensor
residual is reported using the tensor norm ∥∆Tµν∥; the L2 norm of the components must
not be used in place of the tensor norm.
Preserved meaning: the residual metric employs the covariant tensor norm, ensuring
coordinate independence of the results. / Commonly misread as: the result of the com-
ponent L2 norm is necessarily identical to the tensor norm, differing only in reporting
form.
5
Internal Consistency: Three Analytic Theorems
This chapter continues the formal framework of braided categories and curvature con-
straints in Chapter 3 and the pre-registered experimental protocol of Chapter 4.
It
examines the internal consistency of the theory from three independent mathematical
19
directions: spectral convergence, well-posedness of stochastic evolution, and degenerate
asymptotic expansion. All theorems are stated with a graded conditional depth and hold
only within the explicitly listed assumptions; the physical sufficiency of the assumptions
themselves and their correspondence to reality are outside the adjudication scope of this
chapter.
5.1
p-adic spectral zeta convergence and regularity of the
response map
Setup. Let M be a compact Berkovich analytic space, and let D be the self-adjoint
positive operator on M obtained by p-adic completion of a Laplace-type operator. The
spectral counting function N(λ) = #{j : λj ≤λ} satisfies the Weyl-type upper bound
N(λ) ≤C0(1+λ)m (denoted Assumption H, i.e., the H-Weyl spectral bound assumption,
m > 0). The spectral zeta function is defined as
ζp(s) = Tr(D−s) =
X
j
λ−s
j .
(1)
The dimension response map is defined as Φ(dH) = ζp(s0; DdH), where DdH is a family
of operators depending on dH ∈(2.6, 3.4) and s0 is a fixed complex number.
Here
“self-adjoint positive” relies on the existence of a spectral measure on M; the complete
construction of this measure-theoretic premise is outside the scope of this chapter and is
registered as a conditional framework, of the same provenance as the to-be-constructed
entry for the p-adic measure µp in Chapter 8. Its existence is not implied by any theorem
of this chapter.
Theorem 5.1 (Half-plane convergence and Lipschitz bound). Under Assumption H:
(i) ζp(s) converges absolutely and locally uniformly in the half-plane Re(s) > m, and
is therefore holomorphic in that half-plane.
(ii) If the operator family DdH satisfies the relative bound ∥D−1
dH −D−1
d′
H∥≤L0|dH −d′
H|
in the parameter, then when Re(s0) > m+1, Φ is Lipschitz continuous on (2.6, 3.4)
with constant K ≤C0 · L0 · |s0| · ζ(Re(s0) −m) (expressed explicitly in terms of the
convergent value). If only an order-of-magnitude estimate is required, Re(s0) > m
yields a boundedness conclusion, but does not guarantee a finite Lipschitz constant.
(iii) (Extension channel, conditional.) If ζp further admits analytic continuation to the
region Re(s) > 2.8, then by the identity theorem this continuation is unique on
the connected domain, and any identity determination based on values within the
same bound is independent of the choice of continuation path. The role of Carlson’s
theorem in this channel is to provide a tool for deciding vanishing identically via
exponential-type growth constraints on the imaginary axis: if the continued function
satisfies an exponential-type growth-order constraint in the corresponding region,
then a candidate identity difference that is analytic in that region, exponentially
controlled, and bounded in the right half-plane can be decided to vanish identically
via Carlson’s theorem. The existence of the analytic continuation itself is not es-
tablished in this paper.
[Proven]: (i), (ii); [Programmatic]: (iii).
20
Proof sketch. (i) From λj ≥cj1/m (integral inversion of H-Weyl) one obtains P
j λ−Re(s)
j
≤
C P
j j−Re(s)/m, which converges for Re(s) > m; the Weierstrass M-test gives local uni-
formity and holomorphy. (ii) For the difference quotient, use the spectral decomposition
and |λ−s0 −µ−s0| ≤|s0| · max(λ, µ)−Re(s0)−1 · |λ −µ|, then sum by parts against the
counting function; H-Weyl compresses the series to ζ(Re(s0)−m), which converges if and
only if Re(s0) −m > 1, i.e., Re(s0) > m + 1. (iii) The first half is a standard applica-
bility statement of the identity theorem, and the second half is a standard applicability
statement of Carlson’s theorem; the growth-order condition is a hypothesis of Carlson’s
theorem, not its conclusion.
Scope of applicability. Conclusion (i) applies only to self-adjoint positive operator
families satisfying an H-Weyl-type spectral bound; the Lipschitz continuity of conclusion
(ii) strictly relies on the strong condition Re(s0) > m+1, while the weak condition yields
only boundedness; in conclusion (iii), uniqueness of the continuation follows directly
from the identity theorem, and the Carlson-type vanishing determination applies only
to spectral zeta function candidates that can be analytically continued to Re(s) > 2.8,
satisfy an exponential-type growth constraint, and are bounded in the right half-plane.
Failure criteria. If the spectral counting function breaks the degree-m polynomial
Weyl bound, the half-plane convergence and holomorphy conclusions fail; if Re(s0) ≤m+
1, the series expression for the Lipschitz constant diverges and the continuity conclusion
loses quantitative support; if the growth order of the continued function exceeds the
exponential constraint, the Carlson-type vanishing determination fails, but this case does
not affect the uniqueness of the continuation itself given by the identity theorem.
Conditional depth. (i) and (ii) are proven (under the stated assumptions); (iii)
is a conditional framework: the existence of the analytic continuation is not established
in this paper, and its determination depends on specialized analytical work outside the
ledger of Chapter 2.
Preserved content. Under the stated Weyl-type spectral bound and the relative
Lipschitz condition on the operators, the convergence domain of the spectral zeta func-
tion and the regularity of the response map can be strictly delimited; uniqueness of the
continuation follows directly from the identity theorem, and the vanishing determination
holds via Carlson’s theorem when the growth constraint is satisfied. Misread risk: it
is easily misread as having proven that the p-adic spectral zeta function admits global
analytic continuation to Re(s) > 2.8 and that this continuation has physical necessity.
The ledger interface of Theorem 5.1 is assertion A7: under the frozen rule R-A7,
sampled values of the constant K within the window (0.081, 0.089) will fall in the pre-
registered interval; its recomputation is bound to the frozen script, status not run. For the
baseline verification case Re(s0)−m = 3, the value ζ(3) ≈1.20205690316 of the Riemann
zeta function is a public mathematical benchmark [measurement]: it is evidence, not a
theorem, and can be used for order-of-magnitude consistency checks of the Lipschitz
constant.
5.2
Pathwise uniqueness of the noise evolution equation
Setup. Let H be a separable Hilbert space, L : dom(L) →H a densely defined closed
operator, and σdust ∈L2(H) the diffusion coefficient (Hilbert–Schmidt class). The noise
evolution equation is
dN = L(FB) dt + σdust dWt,
(2)
21
where Wt is an H-valued cylindrical Wiener process. Denote by Assumption L the fol-
lowing: the operator L satisfies dissipativity Re⟨Lx, x⟩≤0 on dom(L), and the range
condition rng(I −L) = H holds.
Theorem 5.2 (Pathwise uniqueness). Under Assumption L, for every initial value N0 ∈
H, the equation admits a mild solution and is pathwise unique; the mean-square estimate
E∥Nt∥2 ≤et·ωL∥N0∥2 + t · Tr(σσ∗)
(3)
holds, where ωL ≤0 is the semigroup type (the semigroup type is denoted ωL, to distinguish
it from the 1-form ωB valued in the endomorphism bundle in Chapter 3); in particular,
the solution does not blow up.
[Proven]
Proof sketch. Dissipativity and the range condition give that L is an m-dissipative gener-
ator; Hilbert–Schmidt diffusion guarantees that the distributional values of the stochastic
convolution are a well-defined H-valued process; the deterministic part of the difference
of two mild solutions is controlled by semigroup contractivity, the stochastic part by the
Itô isometry, and Gronwall’s lemma gives zero difference. This is the standard uniqueness
argument in the Da Prato–Zabczyk framework, whose only inputs are the assumptions
above.
Scope of applicability. Applies only to linear stochastic evolution equations on a
separable Hilbert space driven by a Hilbert–Schmidt diffusion coefficient, with determin-
istic semigroup generated by a densely defined m-dissipative operator.
Failure criteria. If the operator fails the dissipativity or range condition, existence
and uniqueness of the mild solution cannot be guaranteed and finite-time blowup may
occur; if the diffusion coefficient fails the Hilbert–Schmidt condition, the stochastic con-
volution cannot be defined as a regular process valued in H, and the pathwise uniqueness
statement loses meaning.
Conditional depth. Proven (under the stated assumptions). The interface with the
theory consists of two explicitly registered conditions: (C-Fredholm) the spectral con-
straint ρ(D) < ℏ−1/2 suffices to supply the dissipativity bound required by the theorem
— this is a conditional framework, whose derivation depends on the concrete relation
between D and L; this paper provides the formal channel but does not claim the veri-
fication to be complete [programmatic]; (C-dust) the Hilbert–Schmidt property of σdust
follows from the trace-class property of the dust covariance, likewise a conditional frame-
work [programmatic]. The role of the Fredholm condition ρ(D) < ℏ−1/2 in this paper is
thereby clarified: it is not a cited external conclusion, but a candidate sufficient condition
ensuring the well-posedness of the noise equation; whether it holds is a physical modeling
question, not a mathematical proof question.
Preserved content. Under the standard assumptions of an m-dissipative generator
and Hilbert–Schmidt diffusion, the mild solution of the infinite-dimensional stochastic
equation exists and is pathwise unique, and the mean-square norm satisfies a linear growth
upper bound. Misread risk: it is easily misread as having proven that the dimension-field
noise equation necessarily satisfies the dissipativity condition and that no physical system
will exhibit any form of blowup behavior.
22
5.3
Residue expansion of degenerate paths
Setup. Let the degeneracy parameter be λ = ℏ1/2|dH −4| ∈R+, with range 0 < λ < R,
where R is a fixed convergence radius. By the definition of the degeneracy parameter
and the window dH ∈(2.6, 3.4), the magnitude of λ over the entire window is far below
2, and the residue denominator 2 −λ stays away from zero; the amplified region λ ≥2
is outside the scope of this theorem, and extrapolation into that region requires separate
registration. Suppose the difference ∆T(λ) = T (FQDFT)
µν
(λ) −T (GR)
µν
(λ) is analytic in the
punctured disk 0 < |λ| < R, and that there exists a function ζp holomorphic in the region
Re(s) > 2 −δ with a first-order pole at s = 2 of residue r0, such that
∆T(λ) =
1
2πi
I
γ
ζp(s)
s −λ ds + E(λ),
(4)
where γ is a positively oriented Jordan closed curve encircling s = 2, and λ always lies in
the exterior region of γ. Suppose further the Carlson-type growth condition: there exist
A, τ > 0 such that |ζp(σ + it)| ≤Aeτ|t| holds uniformly in the left half-plane.
Theorem 5.3 (Residue dominance and exponential remainder). Under the above as-
sumptions:
∆T(λ) =
r0
2 −λ + E(λ),
(5)
and the degenerate limit is completely dominated by the residue term; the leading term of
the difference is a simple pole rather than a continuous spectrum. If the contour kernel
further adopts the constructive choice containing an exponential factor of type es/λ, then
there exists c > 0 such that E(λ) = O(e−c/λ) as λ →0+; under the currently registered
kernel (s −λ)−1, this exponentially small estimate is registered as a to-be-supplemented
condition, see the conditional depth paragraph.
[Proven] (residue dominance); [Programmatic] (exponentially small remainder, pending
registration).
Proof sketch. Extraction of the residue term does not depend on the exponential structure
of the kernel: the contour γ encircles s = 2 and λ lies outside γ; the integrand has only
the pole s = 2 inside γ, and the residue theorem gives ∆T(λ) =
r0
2−λ + E(λ), where
E(λ) is the registered remainder from contributions outside the pole. The closure of the
exponentially small estimate depends on a contour deformation mechanism: when γ is
continuously deformed into the line Re(s) = σ1 in the left half-plane, exponential control
of the horizontal truncations and the line segment requires the kernel to carry a factor of
type es/λ to produce decay; under the current kernel (s −λ)−1, the Carlson-type growth
condition eτ|t| instead obstructs moving the contour to the left, the exponentially small
estimate does not close, and it is registered as a to-be-supplemented condition.
Scope of applicability. The residue dominance conclusion applies only to quantum–
classical difference functions analytic in a neighborhood of the degeneracy parameter,
whose corresponding spectral zeta function has a first-order pole at s = 2 and for which
λ always lies outside the initial contour; the applicable window implicitly requires λ far
below 2 (see Setup); at λ ≥2 the residue denominator 2 −λ changes sign and crosses
through the singularity, the leading-term structure changes, and this theorem does not
apply. The exponentially small remainder carries an additional constraint: it applies only
to constructive choices of the contour kernel containing an exponential factor of type es/λ.
23
Failure criteria. If the difference has a non-isolated singularity or a failure of an-
alyticity in the neighborhood of λ →0+, the residue dominance conclusion fails; if λ
enters the interior of the contour, the residue term requires additionally accounting for
the contribution of the denominator pole and the leading-term structure changes; if the
contour kernel contains no exponential factor and the growth condition prevents mov-
ing the contour to the left, the exponentially small estimate of the remainder fails —
this channel is currently in the triggered state, the corresponding to-be-supplemented
registration is given in the conditional depth paragraph, and the case in which the de-
generate limit may be dominated by continuous-spectrum contributions thereby receives
an explicit localization.
Conditional depth. Analyticity and the contour structure are a conditional frame-
work; their physical source is the Carlson channel of Theorem 5.1(iii) together with the
path family jointly defined by the instanton action constraint Sinst = 8π2/g2 [program-
matic]; the growth condition is an explicit assumption. The exponentially small estimate
of the remainder is registered as a to-be-supplemented condition: its closure requires
the kernel to carry a factor of type es/λ or an equivalent contour construction, and the
explicitization of this constructive choice is included in the pending list of Section 7.2;
until it is completed, the conclusion of Theorem 5.3 contains only the residue dominance
structure. The coefficient c = 0.48 is a pre-registered parameter; its derivation chain
(curvature solution →instanton action →degenerate path) is registered as a conditional
framework, and the numerical determination is bound to the baseline batch containing
A6, status not run. The evidential function of Theorem 5.3 is that it converts “quantum–
classical consistency” from rhetoric into a falsifiable formal proposition: once the contour
structure or the residue input is negated, the proposition fails without ambiguity.
Preserved content. Under difference analyticity and the simple-pole structure of
the zeta function, the leading term of the degenerate limit is strictly dominated by the
residue at s = 2; the exponentially small remainder holds under constructive choices of
the kernel with an exponential factor and is currently registered as to-be-supplemented.
Misread risk: it is easily misread as having proven that the observable difference between
the quantum dimension field and general relativity necessarily exhibits simple-pole de-
generate behavior and that the exponential remainder coefficient has been experimentally
confirmed.
6
Integrated Framework and Registered Predictions
The preceding five chapters have fixed, in layers, the algebraic constraints, analytic the-
orems, and pre-registered protocols; the task of this chapter is to connect these layered
objects into a single table of conditional maps and failure channels, and to make explicit
which interfaces possess only registered status and which readings serve only as evidence.
The boundary is: this chapter introduces no new analytic theorems, and does not promote
not-run ledger items to empirical conclusions. The acceptance criterion for all entries in
this chapter is internal: every term appearing in the maps and protocols of this chapter
must find a definitional location or a registration location in Chapters 3 through 5; any
term that cannot be found has no license for use in this chapter.
24
6.1
Theory-to-experiment map (conditional framework)
Registration 6.1.1 (object-level commutative diagram of the dimension-response functor)
[programmatic] The dimension-response functor W : Rep(B) →Meas is characterized
at the object level by the commutative diagram: Hom(ρ, σ) ⊗RdH enters the second
cohomology of MdH via the curvature deformation map F∇, and is then projected by
the Fourier transform to ˜CBB
ℓℓ
= W(dH) · CBB
ℓℓ,0. The precondition is that the categorical
objects, morphisms, and projection chain all have explicit definitions; the applicable
boundary is that the object-level commutative diagram yields only a candidate projection
and does not guarantee that functoriality has passed type checking; the failure criterion
is that the naturality equation fails object-by-object verification, or that the Fredholm
truncation is inconsistent with the spectral constraint. Status: not run. [programmatic]
Preserved meaning: the dimension-response functor yields a candidate projection at
the object level only via the commutative diagram, and does not guarantee that functo-
riality has passed type checking. / Liable to be misread as: the commutative diagram
already constitutes a strict functor from the braided category to the measurement cate-
gory.
Registration 6.1.2 (type-checking checklist for the dimension-response functor) [pro-
grammatic] The strictness of the map requires that the following objects all have explicit
definitions and pass type checking: the quant-flux operator, the Fredholm truncation
of the projection operator, and the functorial natural transformation of W. The type-
checking checklist is: the object/morphism mapping tables of the category and functor,
object-by-object verification of the naturality equation W(g◦f) = W(g)◦W(f), and con-
sistency checking of the Fredholm truncation with the spectral constraint ρ(D) < ℏ−1/2.
Until the checklist is completed, all uses of W appear in the capacity of a conditional
framework.
The precondition is that the checklist items are machine-checkable; the
boundary is that an incomplete checklist does not negate the definitional status of the
object-level commutative diagram; the failure criterion is that any item fails type checking
or the spectral-constraint check is inconsistent. Status: not run. [programmatic]
Preserved meaning: the license to use W is controlled item by item by the type-
checking checklist, and incomplete items can appear only as a conditional framework. /
Liable to be misread as: the object-level commutative diagram already suffices to use W
as a strict functor.
The internal relation between the two registrations merits explicit statement: Regis-
tration 6.1.1 gives the candidate map, and Registration 6.1.2 gives the check gate that
the candidate must pass to acquire strict status; the former is a definition-level act, the
latter a qualification-level act, and this distinction ensures that “the candidate exists”
and “the candidate qualifies” never impersonate each other in the text. This distinction
is isomorphic to the separation of existence judgment from content judgment in Chapter
2: existence does not imply qualification, just as a link being resolvable does not imply
that its content holds.
6.2
Parameter inversion protocol
Protocol 6.2.1 (maximum-likelihood channel for parameter inversion) [programmatic]
The channel from observation to parameter is defined by maximum likelihood: θ∗=
arg max
R
MdH L(θ) dµp, with the error given by the inverse diagonal of the Fisher infor-
mation matrix Iij = −∂2 ln L/∂θi∂θj. The precondition is that the likelihood function
25
is definable on the parameter domain and the Fisher information matrix is invertible;
the applicable boundary is that this channel defines only the inversion protocol and as-
serts that no observational window has yet yielded θ; the failure criterion is that the
Fisher information matrix is singular or that the parameter-domain boundary makes the
maximum nonexistent. Status: not run. [programmatic]
Preserved meaning: parameter inversion is formally defined by maximum likelihood
and the Fisher information matrix, and produces no parameter reading before it is run.
/ Liable to be misread as: θ has already been determined by existing data and can be
cited as an empirical conclusion.
Proposition 6.2.2 (orthogonal three-term decomposition of the error) [proved] Let
the total error vector decompose as e = ecomp + einst + ephon, where ecomp is the
completeness-term vector, einst the instrument-noise-term vector, and ephon the phonon-
term vector, and the three terms are pairwise orthogonal. Expanding the inner prod-
uct gives ∥e∥2 = ∥ecomp∥2 + ∥einst∥2 + ∥ephon∥2, i.e. ∆d2
H = (completeness term)2 +
(instrument-noise term)2 + (phonon term)2.
The precondition is that the orthogonal
three-term decomposition holds; the applicable boundary is that only a constructive
identity is given and no numerical values are filled in; the failure criterion is that the
three terms are not pairwise orthogonal or that an unregistered cross term exists. Q.E.D.
[proved]
Preserved meaning: the three-term structure of the sum of squared errors follows
directly from the orthogonal decomposition and is a constructive identity. / Liable to be
misread as: the numerical magnitudes of the three terms have already been determined
by ledger readings.
Registration 6.2.3 (ledger dependence and sampling seed of the error decomposition)
[programmatic] The numerical filling of the error decomposition depends on ledgers A4
and A10; the Monte Carlo sampling step for estimating K carries a fixed-seed pre-
registration. Under the freeze rule R-FQDFT-v1.0, windows A4 and A10 correspond
to within-frozen-data windows, and the numerical filling of the error decomposition will
be given according to the registered ledger values; the current status is not run. The
precondition is that A4 and A10 retain not-run registration and the seed is frozen; the
boundary is that the algebraic identity of Proposition 6.2.2 does not depend on ledger
readings; the failure criterion is that the ledger windows are not frozen, the seed is not
frozen, or the numerical filling conflicts with the ledger registration. Status: not run.
[programmatic]
Preserved meaning: the numerical filling of the three-term decomposition is adjudi-
cated only by ledgers A4 and A10 and the frozen seed, and is currently not run. / Liable
to be misread as: the identity of the three-term decomposition already yields a citable
numerical error budget.
The way Proposition 6.2.2 and Registration 6.2.3 cooperate is an instance of the debt-
location rule of Section 2.5: the identity itself owes nothing, what owes is its numerical
filling, and the owing part is isolated within the registration entry and does not contami-
nate the proved status of the identity. This is the same device used repeatedly throughout
the text: “proved” and “to be filled” are stored separately in the textual structure.
6.3
JWST predictions (U-class registrations)
Registration 6.3.1 (JWST deep-field dimension-perturbation prediction U1) [program-
matic] For deep fields at redshift z > 8, the theoretically registered prediction is δdH =
26
(4π)−1 R
S2 W −1(∆CBB
ℓℓ) dΩ, with accuracy target ∆dH < 0.005. Within the current ob-
servational window there is no data by which to decide this assertion, and it is registered
as U1: not “verified”, not “pending run”, but “no decidable input”. The existence of the
proposal number is decided by the minimal machine check of A8; the content of the pre-
diction receives no truth-value increment whatsoever from the existence judgment. The
precondition is that W −1 and ∆CBB
ℓℓ
are definable in the registered form; the boundary
is that U1 records only the absence of decidable input and produces no empirical truth
value; the failure criterion is that a future frozen window yields |δdH| ≥0.005, or that
the definition chain of W −1 does not hold. Status: U1. [programmatic]
Preserved meaning: the JWST deep-field dimension perturbation is registered only
as U-class, and there is currently no decidable input. / Liable to be misread as: the
prediction has entered a pending-run experiment or has acquired a truth-value increment
beyond the existence judgment.
The registered status of U1 merits distinction from ordinary not-run items: not run
means the decision channel exists but has not yet been activated, whereas U-class means
the decision channel itself does not yet exist. Confusing the two would narrate “no data”
as “data pending”, thereby injecting a spurious progress of affairs into the registration;
this paper explicitly blocks this narrative slide with the U-class label.
6.4
Summary of falsifiability
Proposition 6.4.1 (summary of failure channels) [proved] Each load-bearing beam of the
theory corresponds to an explicit failure channel: if the obstruction class is nonzero, the
curvature constraint has no nontrivial solution (Theorem 3.1); if the spectral count vio-
lates the Weyl bound, the Zeta diverges (Theorem 5.1); if the generator loses dissipation,
the noise equation loses uniqueness (Theorem 5.2); if the residue input is negated, the
degenerate leading-term structure changes, and if the contour kernel does not contain the
exponential factor, the exponential-small order of the remainder does not hold (Theorem
5.3); if the ledger negates the pre-registered criterion, the physical correspondence does
not hold (Chapter 2). The explicit rendering of failure channels is part of the hardness
of the theory: a theory that cannot state clearly how it would fail has no content in
its “self-consistency” claim. The precondition is that the condition lists of Theorem 3.2,
Theorem 5.1, Theorem 5.2, and Theorem 5.3 are checked item by item; the applicable
boundary is that failure channels locate only logical negation points and do not replace
experimental adjudication; the failure criterion is that any condition is negated while the
corresponding downstream argument is still cited. Q.E.D. [proved]
Preserved meaning: the condition negation of each load-bearing theorem corresponds
to a locatable failure channel, and downstream citations must be governed by the condi-
tion status. / Liable to be misread as: the failure channels have already been triggered
or excluded one by one by external experiments.
Measurement 6.4.2 (series-convergence comparison reading) [measurement] Public
benchmark reading: P
j≥1 j−2 = π2/6 ≈1.644934, which is evidence, not a theorem;
it serves only to illustrate the convergence comparison for series of the type ζ(Re(s)−m)
in Weyl-type counting comparisons, and does not replace the proof of Theorem 5.1.
The precondition is that the comparison serves only as convergence-scale calibration; the
applicable boundary is that mathematical-constant readings are not bound to any exper-
imental window; the failure criterion is that the comparison is mistaken for a sufficient
condition for spectral Zeta convergence. The status is a public benchmark reading, not
27
an external experimental reproduction. [measurement]
Preserved meaning: the numerical value of π2/6 serves only as a comparison for the
convergence scale of the series, and is evidence, not a theorem. / Liable to be misread as:
this reading has already verified all assumptions of Theorem 5.1 on a concrete operator
family.
7
Conditional Hierarchy and Constructions to Be
Completed
The preceding five chapters established the layered formal construction and experimental
protocols, and Chapter 6 completed the cross-layer integration and prediction registra-
tion. This chapter systematically sorts out the conditional depth hierarchy of the entire
theory, explicitly listing all mathematical constructions awaiting completion, structural
assumptions awaiting verification, and machine-check items awaiting execution, so that
the validity boundary and unfinished status of the theory can be precisely retrieved.
Every unfinished item in this chapter corresponds to an explicit failure criterion, and
unfinished status does not negate the local validity of already proved conclusions. The
sorting in this chapter itself obeys a reverse constraint: the wording of every entry in
the hierarchy must find a corresponding object in the preceding text, and any entry for
which no corresponding object can be found is not permitted to enter the list—the list
is an index, not a hiding place for new statements.
7.1
Conditional Depth Hierarchy
According to the evidence-layering discipline, all statements in this article are divided by
conditional depth into four levels, with conditional strength increasing from bottom to
top:
Level 1: Proved objects. Conclusions that, under the explicitly listed axioms, def-
initions, and assumptions, possess a complete proof sketch or can be derived directly
from standard literature. These include: Proposition 3.1 (Bianchi identity), Theorem 3.2
(i)(iii) (layered closure at the Ω2 level and the affine structure of solutions), Theorem 3.3
(entropic weight quantification), Theorem 5.1 (i)(ii) (spectral convergence and Lipschitz
bounds), Theorem 5.2 (orbital uniqueness of the noise equation), the residue-dominated
conclusion of Theorem 5.3, Proposition 6.2.2 (orthogonal decomposition of errors), and
Proposition 6.4.1 (summary of failure channels). The truth of such conclusions depends
only on their explicitly listed premises and is independent of whether they correspond to
physical reality. References among proved objects are also subject to discipline: when
a proved conclusion is cited, the citing party inherits all of its premises and may not,
without checking the premises, use the conclusion in a position where the premises are
not satisfied.
Level 2: Conditions awaiting completion. Conclusions for which a first-order con-
struction and the core idea have been given, but for which higher-order terms or global
generalizations have not yet been explicitly proved. These include: the explicit construc-
tion of the second-order term of the compatibility condition in Theorem 3.2 (ii), the proof
of global complex property of the twisted de Rham complex, the construction of the nat-
ural transformation of the dimension response functor, and the explicit construction of
the exponentially small order of the remainder in Theorem 5.3 under a kernel containing
28
an exponential factor. The core framework of such conclusions is in place, but the detail
is insufficiently complete, and the strong global claim does not yet hold; citing its strong
form before completion triggers the failure criterion of Proposition 6.4.1.
Level 3: Conditional frameworks.
Constructive schemes that depend on external
mathematical structures or physical assumptions not yet proved in this article. These
include: the well-definedness of the noise functor, the complete construction of the p-
adic measure, the analytic continuation of the spectral Zeta function, the functoriality of
the dimension response functor, and the existence of the spectral measure on which the
self-adjointness of the spectral operator depends. Such schemes possess self-consistent
formal definitions but lack rigorous existence proofs and are registered only as candidate
frameworks.
Level 4: Registered assertions. Quantitative predictions pointing to external obser-
vations or numerical computations, whose truth is determined entirely by the external
ledger; this article makes no truth claim whatsoever. These include all ledger entries in
the not_run state in Chapter 2, all pre-registered criteria in Chapter 4, and all class-
U registered predictions in Chapter 6.
Such entries possess only ex ante registration
significance and do not constitute support for the theory before empirical evidence is
obtained.
The direction of flow among the four tiers is one-way: conditions awaiting completion
may rise to proved objects after completion; conditional frameworks may rise, after the
existence proof is completed and passes type checking, to a status above conditional
framework; registered assertions obtain readings after ledger adjudication but still do
not automatically become constructive statements. Reverse flow also exists and must
be explicitly recorded: if one of the premises of a proved object is falsified, its status
is not quietly downgraded, but rather it enters the falsification record together with
all downstream citations (see Section 7.3). The explicitization of downgrading prevents
“silent shrinkage of scope of applicability”, which is a statement state more dangerous
than error itself.
7.2
List of Core Constructions Awaiting Completion
Completion of Compatibility Conditions for the Twisted Complex
Current status: it has been proved that the quadratic composition of the operator
D at the Ω2 level has an explicit closed form containing the curvature principal term
[F∇∧α], and that this level closes when the background is flat and the cross term
satisfies the antisymmetric vanishing assumption; the first-order explicit expansion of the
compatibility condition C(ωB, dH) has been given (the leading term being [F∇∧α]), while
the second-order cross term has not yet been explicitly constructed; sufficient conditions
for the cross-term vanishing assumption to hold are registered as awaiting verification.
Content awaiting completion:
1. Expand term by term the complete expression for D2 acting on differential forms
of arbitrary degree, and give an all-order explicit formula for C(ωB, dH);
2. Determine the role of the background curvature term [F∇∧α] in the compatibility
condition: if global complex property is required, is flatness a necessary condition,
or do there exist parameter combinations in which ωB and F∇cancel nontrivially;
this determination is an integral part of the complete construction of the second-
order term;
29
3. Give sufficient conditions for the antisymmetric vanishing assumption of the cross
term on quadratic forms, or falsify the assumption and rewrite the premise list of
Theorem 3.2 (i);
4. Construct a concrete instance of the ⋆dH-type map and verify whether there ex-
ist nontrivial parameter combinations (ωB, dH) for which global complex property
holds;
5. If no global complex solution exists, then strictly restrict the scope of Theorem 3.2
to the single-layer operator equation at the Ω2 level (and with flat background as
premise), removing all higher-cohomology formulations.
Failure criterion: if it can be proved that C(ωB, dH)̸ = 0 for all nontrivial parameter
combinations, then the global cohomology framework of the twisted complex fails, and
the theory degenerates to a constraint-equation theory at the Ω2 level.
Type Checking of the Dimension Response Functor
Current status: the commutative diagram construction of the dimension response
functor has been given at the object level; the functoriality at the morphism level has
not been verified, and the natural transformation has not been explicitly constructed.
Content awaiting completion:
1. Complete the strict definitions of the quant-flux operator and the Fredholm trun-
cation of the projection operator;
2. Verify object by object whether the naturality equation W(g ◦f) = W(g) ◦W(f)
holds;
3. Check the consistency of the Fredholm truncation with the spectral constraint
ρ(D) < ℏ−1/2.
Failure criterion: if the naturality equation fails for some class of morphisms, then the
functoriality claim of the dimension response functor fails, and only the projection map
at the object level is retained.
Categorical Foundations of the Noise Functor
Current status: the objects and morphisms of the noise category have been defined, a
constructive description of the functor F has been given, but the cocompleteness of the
category and the well-definedness of the functor have not been proved.
Content awaiting completion:
1. Verify the existence of finite limits and colimits in the stochastic module category;
2. Prove that the Sym2 construction preserves the covariance-preserving property of
morphisms, and confirm the functoriality of F;
3. Complete the proof of invariance of the Student-t heavy-tailed covariance structure
under the braid representation.
Failure criterion: if cocompleteness does not hold, then the noise functor is merely a
formal notation and does not possess well-definedness in the sense of category theory.
Contour Construction for the Exponentially Small Remainder
30
Current status: the residue-dominated conclusion of Theorem 5.3 has been proved; the
exponentially small order estimate for the remainder does not close under the currently
registered kernel (s −λ)−1 and is registered as a condition awaiting completion.
Content awaiting completion:
1. Give a contour kernel construction containing an exponential factor of the form
es/λ, so that the horizontal cut segments and straight segments produce explicit
decay, and complete the full derivation of the exponentially small order estimate;
2. Or prove that under the (s −λ)−1 kernel there exists an alternative mechanism
(such as limit control of a family of truncated contours) achieving a conclusion of
the same order;
3. If both fail, then permanently restrict the conclusion of Theorem 5.3 to the residue-
dominated structure, delete the exponentially small order target, and correspond-
ingly update the failure-channel statement of Proposition 6.4.1.
Failure criterion: if it can be proved that the (s −λ)−1 kernel together with the Carlson-
type growth condition prevents any contour left-shift scheme, then the exponentially small
remainder channel is closed, and the applicability statement of Theorem 5.3 contracts
according to the third branch of the preceding item.
7.3
Falsification and Correction Record
During the construction process, this article has falsified several original conceptions and
correspondingly adjusted the strength of conclusions; all corrections have been written
back into the theorem conditions of the corresponding chapters, summarized as follows:
Original conception: the curvature constraint d∇FB = 1
2[ω ∧⋆dHFB] is an identity.
Falsification conclusion: only the standard Bianchi identity holds identically; the intro-
duction of ⋆dH requires the vanishing of an obstruction class. Corresponding adjustment:
Theorem 3.2 explicitly distinguishes the existence conditions for solutions and positions
the equation as a constraint rather than an identity.
Original conception: the verification structure weight is identically equal to one. Fal-
sification conclusion: it holds only for the uniform verification distribution; under per-
turbations a Fannes–Audenaert-type continuity bound must be used. Corresponding ad-
justment: Theorem 3.3 gives the complete range and perturbation bounds of the weight
quantification and explicitly states the degenerate condition under which the weight is
identically one.
Original conception: the spectral Zeta function converges unconditionally. Falsifi-
cation conclusion: the spectral counting function must satisfy Weyl-type polynomial
growth. Corresponding adjustment: Theorem 5.1 explicitly lists the Weyl upper bound
as assumption H, and the convergence conclusion holds only under this assumption.
Original conception: orbital uniqueness of the noise evolution equation is uncondi-
tional. Falsification conclusion: it depends on the dissipative generator and the Hilbert–
Schmidt diffusion coefficient. Corresponding adjustment: Theorem 5.2 explicitly lists
assumption L, and the uniqueness conclusion holds only under this assumption.
Original conception: exponential decay of the remainder in the quantum–classical de-
generate residue holds universally. Falsification conclusion: under the registered kernel
(s −λ)−1 the exponentially small order does not close, and a contour kernel construction
containing an exponential factor is required. Corresponding adjustment: the conclusion
31
of Theorem 5.3 is restricted to residue dominance, and the exponentially small order is
downgraded to a conditional registration, listed in the awaiting-completion list of Sec-
tion 7.2.4.
Original conception: the compatibility condition C(ωB, dH) = 0 of the twisted com-
plex can be explicitly given by an ellipsis expansion, and the Ω2 level closes uncondi-
tionally. Falsification conclusion: the leading term of the expansion is not an ellipsis but
the background curvature action term [F∇∧α] (d2
∇α = [F∇∧α] does not vanish when
F∇̸ = 0); its first-order cross term takes the form of a curvature commutator, the second-
order term is not explicitly written, and the necessary and sufficient condition cannot be
checked; the “identically closed” property at the Ω2 level holds only under the flat back-
ground and cross-term vanishing assumptions. Corresponding adjustment: Theorem 3.2
(i)(ii) explicitly writes in the [F∇∧α] principal term, the Ω2-level conclusion is changed to
a layered statement with flatness and the vanishing assumption as intra-layer premises,
flatness is registered as a necessary component of the global compatibility condition, and
the second-order term remains registered as awaiting completion.
Original conception: using the standard Hodge type for ⋆dH suffices to make the
complex close for all degrees. Falsification conclusion: under the standard Hodge star,
Dα = d∇α −1
2[ω ∧⋆α] closes only at the single degree of the Ω2 level (and with flat
background and cross-term vanishing assumptions as premises); the k = 0, 1 levels do
not close. Corresponding adjustment: Theorem 3.2 gives conclusions by layers, explicitly
stating the layered closure condition at the Ω2 level; global closure requires the compati-
bility condition.
Original conception: the Lipschitz convergence threshold Re(s0) > m suffices. Falsifi-
cation conclusion: summation by parts gives P j−(Re(s0)+1)/m, requiring Re(s0) > m + 1;
written as ζ(Re(s0) −m), it requires Re(s0) > m + 1. Corresponding adjustment: Theo-
rem 5.1 (ii) corrects the convergence threshold to Re(s0) > m + 1, noting that the weak
condition Re(s0) > m yields only boundedness and does not provide a Lipschitz constant.
Original conception: the counterexample domains in the appendix can exist indepen-
dently of their object theorems. Falsification conclusion: the validity of a counterexample
domain is entirely guaranteed by whether its object theorem holds; retaining a coun-
terexample domain in suspension after the object is withdrawn is equivalent to keeping
an ownerless debt on the ledger, violating the debt-location rule of Section 2.5. Corre-
sponding adjustment: Appendix A.3 withdraws the two original counterexample domains
A.3.2 (non-regular isotopy counterexample) and A.3.3 (correlated noise counterexample),
and their valid lessons are compressed and merged into the scope-of-applicability remarks
of A.3.1; the applicability boundary of Lemma A.2.2 remains unchanged, for invocation
when the weight topology line is re-registered in the future; the independence premise of
Lemma A.2.3 remains a rigid condition for the registration of subsequent noise entries.
7.4
Computational Debt and Machine-Check Items Awaiting
Execution
All unexecuted independent recomputations, numerical verifications, and machine-check
items are uniformly registered as computational debt. The difference between computa-
tional debt and theoretical debt lies in their location: theoretical debt lies at the construc-
tion layer (e.g., the second-order term of the compatibility condition is not expanded),
while computational debt lies at the adjudication layer (a closed construction has not yet
been subjected to external adjudication). The two types of debt also differ in how they
32
are settled: theoretical debt is closed by completing proofs, computational debt is closed
by running the ledger, and the two do not substitute for each other—completing a proof
cannot close computational debt, and running the ledger cannot close theoretical debt.
The consequences of conflating the two types of debt have been explained in Section 2.5:
a negation settles the wrong account, partial failure of the theory is narrated as global
falsification, or partial completion of a run is narrated as closure of the construction.
The computational debt list includes:
Third-party independent recomputation of all theorems: every step of the derivations
of Proposition 3.1, Theorem 3.2, Theorem 3.3, Theorem 5.1, Theorem 5.2, Theorem 5.3
(residue-dominated part), Proposition 6.2.2, Proposition 6.4.1, and Theorem A.1 of Ap-
pendix A is subject to step-by-step recomputation, with recomputation records entered
into the ledger of Chapter 2;
Numerical computation and experimental verification corresponding to assertions A1–
A11: among them A1, A8, A9 belong to the minimal machine-check batch, A2, A3,
A4, A5, A11 belong to the LiteBIRD protocol batch, A6 belongs to the finite-element
benchmark batch, A7 belongs to the sampling-script batch, and A10 belongs to the cold-
atom protocol batch and contains a manual adjudication item; the blocking reasons and
opportunity costs of each batch are registered with the records according to rules (3) and
(4);
8
Conclusion
This chapter, building on the preceding algebraic characterization of curvature constraints
on braided categories, the three analytic theorems, the pre-registered experimental proto-
col, and the integration framework, systematically reviews the constructive results com-
pleted so far in quantum dimensional field theory, clarifies its effective boundaries of ap-
plicability and its layered self-contained logic, and marks all unfinished items and pending
adjudication assertions, thereby providing a precisely locatable reference framework for
subsequent falsification tests and theoretical extensions. Every “completed” judgment in
this chapter has a counterpart in the preceding chapters, and every “unfinished” judgment
has locatable coordinates in the ledgers and checklists that follow; this chapter assumes
no new constructive function.
The theory completes three core constructions. First, it establishes an algebraic char-
acterization of curvature constraints on braided categories, in which Proposition 3.1 gives
a purely algebraic proof of the standard Bianchi identity, and Theorem 3.2 provides, in
stratified form, a solvability criterion for the curvature constraints: the operator equation
at the Ω2 level is always defined, the existence of nontrivial solutions is decided by the
first cohomology obstruction class of the twisted complex, and the zero solution always
holds regardless of the obstruction class [proved]. Preserved meaning: whether the core
equation admits nontrivial solutions can be strictly decided by whether the obstruction
class vanishes; there is no ambiguous rhetorical space. / Easily misread as: the core
equation has been proved to admit nonempty nontrivial solutions in arbitrary braided
categories.
The evidential function of this construction goes beyond algebra itself. By down-
grading “the core equation holds” from an identity to a constraint, the theory’s class of
candidate objects acquires, for the first time, a decidable boundary: if the obstruction
class vanishes, the object is constructible; if the obstruction class is nonzero, the object
33
class is empty; there is no third narrative state between the two. This forces any discus-
sion of “whether the theory is self-consistent” to specify the level at which it operates —
whether it concerns the identity level, the constraint-solvability level, or the obstruction-
class level; the conflation of these three levels is precisely the final line of defense, inside
this paper, of the statement-habit problem identified in Section 1.1.
Second, the theory establishes three analytic theorems, giving analytic properties of
the dimensional field from different constraint dimensions.
Theorem 5.1 gives a con-
vergence conclusion for the spectral sequence of the dimensional field under the Weyl
spectral counting condition, where Lipschitz continuity strictly depends on the strong
premise Re(s0) > m + 1 [proved]. Preserved meaning: under the Weyl counting hypothe-
sis and the strong convergence condition, the parameter response of the spectral sequence
admits quantitative estimates. / Easily misread as: the spectral sequence of an arbitrary
dimensional field naturally possesses a Lipschitz-continuous parameter response without
any precondition.
Theorem 5.2 proves, under regularity conditions on the dissipative generator, that
the noise evolution equation admits a mild solution with pathwise uniqueness [proved].
Preserved meaning: within the parameter neighborhood where the dissipative generator
satisfies the given regularity, the solution is unique and depends continuously on the
initial data. / Easily misread as: throughout the entire parameter space, solutions are
globally unique, with no bifurcation or multiple-solution situations.
Theorem 5.3 gives, under constraints on the pole structure and the contour location,
the residue-dominated structure of degenerate paths [proved]; its exponentially small
remainder holds under the constructive choice of a kernel containing an exponential factor
of type es/λ, and is currently registered as a pending condition, listed in the checklist of
Section 7.2.4. Preserved meaning: under the pole and contour setup, the leading term of
the degenerate limit is strictly dominated by the residue; the validity of the exponentially
small remainder depends on the constructive choice of the contour kernel and must not
be cited as proved content before completion. / Easily misread as: all dimensional fields
necessarily exhibit this single-pole degenerate behavior and the exponential remainder
has been experimentally confirmed.
The common structure of the three analytic theorems deserves to be made explicit
here: the conclusion of each theorem consists of two parts — a proved part and a condi-
tional part — and the two parts are stratified locally within the theorem number itself,
rather than across separate chapters. This style of “local stratification” lets the reader
see the strength of what is being cited at every citation point, without having to consult
the registration status of other chapters; it is the form taken by the conditional-depth
discipline at the level of theorem writing.
Third, all experimental validation content is set as pre-registered criteria and con-
nected to a read-only external ledger, so that the theory’s empirical fate is decided by
external independent records rather than narrative text [program]. Preserved meaning:
all experimental assertions are ex ante frozen testable statements, whose outcomes are
independently adjudicated by third-party records and cannot be adjusted by ex post sup-
plementary narrative. / Easily misread as: the relevant experiments have been completed
and produced measured results supporting the theory.
The theory’s explicit boundaries likewise constitute a necessary component of its self-
consistency. Theorem 3.3 completes the strict proof of weight quantization, pointing out
that a common class of naive weight narratives is mathematically untenable, with the
positive replacement being explicit accounting of entropy weights [proved]. Preserved
34
meaning: a specific class of naive weight assignments has an intrinsic mathematical con-
tradiction, and entropy-weight accounting is the currently known self-consistent alter-
native path. / Easily misread as: all weight quantization schemes are untenable, and
entropy weighting is the only feasible quantization scheme.
The second-order term of the global compatibility condition of the twisted de Rham
complex has not yet been explicitly constructed; only the first-order expansion is currently
given, and global complexness is a pending condition [program]. Preserved meaning: the
completeness of the higher-order compatibility conditions remains to be proved, and the
global cohomology language applies only when the condition holds. / Easily misread as:
the global complexness of the twisted complex has been strictly proved and cohomology
tools can be used without restriction.
The type-check checklist for the noise functor and the dimension-response functor is
not yet complete and is currently only a constructive assumption [program]. Preserved
meaning: the type consistency of the two functors has not undergone complete formal
verification, and their legitimacy remains to be proved. / Easily misread as: the type
matching of the two functors has been strictly proved and they can be used directly
without restriction.
The existence of analytic continuation has not been established; properties of the di-
mensional field on complex parameter domains are only tentative conjectures [program].
Preserved meaning: the analytic continuation of the dimensional field to complex pa-
rameter domains has no strict existence proof, and the related derivations are tentative
extensions. / Easily misread as: analytic continuation has been proved to exist and can
be used directly for numerical computation on the complex plane.
The construction of the p-adic measure µp depends on measure-theoretic work beyond
spectral Theorem 5.1, and the complete construction is currently unfinished [program].
Preserved meaning: the p-adic measure is only a to-be-constructed theoretical object,
and its existence requires a supplementary strict proof at the measure-theoretic level. /
Easily misread as: the p-adic measure has been constructed and can be used directly for
numerical computation on non-Archimedean fields.
The status of all experimental assertions is not run, with no external runs and no third-
party adjudication records [program].
Preserved meaning: none of the pre-registered
experiments have actually been executed, the outcomes are unknown, and they exist only
as ex ante statement entries. / Easily misread as: the experiments have been completed
and the measured results agree with the theoretical expectations.
The JWST-related predictions are registered as U-type registered entries, without
supporting observational data [program]. Preserved meaning: these predictions are reg-
istered statements only and have not been compared against actual observational data.
/ Easily misread as: JWST observational data have verified the correctness of these
predictions.
The CODATA 2018 recommended value of the Planck constant h is 6.62607015 ×
10−34 J·s, providing a public benchmark reference for the dimensional calibration of the
dimensional field’s energy scale [measurement]; it is evidence, not a theorem. Preserved
meaning: this constant is an internationally recognized physical benchmark constant that
can be used for aligning the theory’s dimensions and calibrating experimental indicators.
/ Easily misread as: this numerical value directly proves the physical existence of the
quantum dimensional field.
Within these boundaries, the logical structure of the theory is self-contained: the
algebraic layer does not cite conclusions of the analytic layer, the analytic layer does not
35
cite conclusions of the experimental layer, and the experimental layer receives independent
adjudication through the external ledger; all interfaces between the three layers are one-
way conditional channels [proved].
Preserved meaning: the three layers are logically
independent, the negation of any one layer does not directly cause the wholesale collapse
of the remaining two, and a negative result can be precisely located to the corresponding
layer. / Easily misread as: the three layers are completely disconnected and cannot form
a unified physical theory.
The narrative constraint of this layered structure is: all constructive results may
only be stated as “constructed and pending adjudication,” and must not be stated as
“established.” The cost of this narrative restraint is limited expressive strength; its payoff
is that any future negation lands precisely on a locatable level, and negation itself becomes
an explicit entry in the theory’s debt list rather than causing the theory to collapse as a
whole [program]. Preserved meaning: the theory completes only the formal construction,
its empirical validity is not yet adjudicated, and the narrative strength matches the
theory’s actual degree of proof. / Easily misread as: the theory has passed all logical and
empirical tests and possesses full physical validity.
With this falsifiable layered self-containedness, the theory stands as the minimal solid
form of the fractal spacetime quantization program [program]. Preserved meaning: the
current framework is the minimal construction satisfying the self-consistency requirements
of this research program, and can serve as a base platform for subsequent extension and
testing. / Easily misread as: the theory has completed all core work of fractal spacetime
quantization and meets the standard of a complete physical theory.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
References
[1] Jones, V. F. R. Hecke algebra representations of braid groups and link polynomials.
Annals of Mathematics 126(2), 335–388 (1987).
[2] Connes, A. Noncommutative Geometry. Academic Press, San Diego (1994).
[3] Berkovich, V. G. Spectral Theory and Analytic Geometry over Non-Archimedean
Fields. Mathematical Surveys and Monographs 33, American Mathematical Society,
Providence (1990).
[4] Daubechies, I. Ten Lectures on Wavelets. CBMS-NSF Regional Conference Series in
Applied Mathematics 61, SIAM, Philadelphia (1992).
[5] Bertot, Y., Castéran, P. Interactive Theorem Proving and Program Development:
Coq’Art. Springer, Berlin (2004).
36
[6] Gross, C., Bloch, I. Quantum simulations with ultracold atoms in optical lattices.
Science 357(6355), 995–1001 (2017).
[7] Hazumi, M. et al. (LiteBIRD Collaboration). LiteBIRD: a small satellite for the
study of cosmic inflation and the early Universe. Journal of Astronomical Telescopes,
Instruments, and Systems 5(4), 044007 (2019).
[8] Falconer, K. J. The Geometry of Fractal Sets. Cambridge University Press, Cam-
bridge (1985).
[9] Kigami, J. Analysis on Fractals. Cambridge University Press, Cambridge (2001).
[10] Da Prato, G., Zabczyk, J. Stochastic Equations in Infinite Dimensions. Cambridge
University Press, Cambridge (1992).
[11] Witten, E. Quantum Field Theory and the Jones Polynomial. Communications in
Mathematical Physics 121, no. 3 (1989): 351–399.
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
[18] zhou, C., & ziqing, . zhou . (2026). Quantum Dimension Field G: A Quantum-
Gravity Dimension Realization with a Decidable Ledger. Zenodo. https://doi.
org/10.5281/zenodo.24766391
37
Appendix A. Formal Verification of Complete Proofs:
A.1 to A.3
Translate the derivations into machine-checkable scripts; the verification targets are lim-
ited to syntax and logical structure and do not verify physical correspondence. Container-
ized execution of the finite-element degeneracy benchmark: the run may proceed only
after the input array values are locked by the pre-registered protocol of Chapter 4, and
the run record is bound to the batch containing item A6. All computational debts are
bound to the external ledger of Chapter 2; upon completion, the ledger status is updated
directly, without modifying the theoretical constructions in the main text. The existence
of computational debts does not negate the logical consistency of the existing construc-
tions; it merely records the unfinished state of empirical verification and formal checking.
The criterion for debt closure is mechanical: the status field of a ledger entry changes
from not_run to a verdict value, and that verdict value is referenced only through the
status field itself (the read-back discipline, Section 2.5).
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix takes up the closing statement “verifiability depends on machine adju-
dication” in the conclusion of Chapter 8, and consolidates into an executable protocol
the provisions scattered across Chapters 3 through 6 that require adjudication by me-
chanical processes; it also gives algorithm-level descriptions, input-encoding conventions,
and cost upper bounds. Every computation not actually run is uniformly registered as
not_run, and every experiment lacking third-party adjudication is uniformly marked as
not externally replicated. This appendix introduces no new reading, claims that no ex-
ternal verification has been completed, and has the sole purpose of making, in principle,
independently reviewable the pre-registered protocol of Chapter 4 and the registry-type
predictions of Chapter 6.
Machine-Decidable Entries Protocol
Definition 8.1 (Machine-check triple). A body provision is called machine-decidable if
and only if there exists a triple (R, W, X), where R is a frozen adjudication rule set, W
a finite parameter window, and X a real-valued index computable effectively on W, such
that the question “under R, does X satisfy the pre-set threshold” is decided by a finite-step
mechanical process. Once R has been used for a given prediction it is regarded as frozen
and must not be adjusted within the window. [proved]
Meaning preserved: machine-decidability is a statement about the existence of the
triple, not about the outcome of any run. / Easily misread as: writing down an algorithm
automatically confers truth value on the associated physical assertion.
Protocol 8.1 (M-1: braid-relation consistency check). The input is a finite word over
the braid-word alphabet given by the definition in Chapter 3; the adjudication content is
whether, in Garside normal form, the braid relations and commutation relations required
38
by the body hold verbatim; the output is a Boolean value together with the first failure posi-
tion. This protocol corresponds to the algebraic construction of Chapter 3 and introduces
no new algebraic structure. [proved]
Meaning preserved: M-1 only adjudicates the equivalence of words in the given alge-
braic system, a purely algebraic fact. / Easily misread as: passing M-1 shows that the
algebraic system describes a real physical process.
Protocol 8.2 (M-2: curvature-constraint residual check). The input is the sequence of
metric and connection approximations posited in Theorem 3.2 of Chapter 3; the adjudica-
tion content is whether the upper bound of the residual of the curvature tensor components
within the window W is below the pre-set tolerance tol; the tolerance is anchored by the
reading of B.1.5. [programmatic]
Meaning preserved: M-2 supplies the decidable predicate “is the residual below the
tolerance”, whose truth value depends on the input sequence. / Easily misread as: the
tolerance itself is determined by theoretical derivation rather than anchored by imple-
mentation precision.
Protocol 8.3 (M-3: weight-quantization spectrum check). The input is the table of
values of the weight function defined in Chapter 3; the adjudication content is whether
the spectral values lie on the prescribed discrete lattice points, and whether the lattice
spacing is consistent with the weight-quantization condition. [programmatic]
Meaning preserved: M-3 adjudicates the two arithmetic properties of discreteness
and consistency. / Easily misread as: the spectrum landing on lattice points proves the
quantization condition.
Remark 8.1 (Tolerance anchoring reading). The lower bound of the floating-point toler-
ances of protocols M-2 and M-3 is anchored to the IEEE 754 double-precision machine ep-
silon 2.220446049250313e−16, a deterministic reading of a public standard; this appendix
takes it as evidence of the minimal resolvable relative spacing. Any residual difference
below this magnitude has no adjudicative significance. This reading is evidence, not a
theorem. [measured]
Meaning preserved: the tolerance lower bound is given by the numerical representation
system relied upon, an external public fact. / Easily misread as: taking this constant as
a precision indicator of a theoretical prediction or a fit result.
Remark 8.2 (Adjudication boundary). For any fixed R and W, protocols M-1 through M-
3 all halt within finitely many steps; but as W ranges over all finite windows, the quantifier
pattern “does there exist a window on which X violates the threshold” is undecidable in
general. Hence the registry-type predictions of Chapter 6 can be supported only in the form
of finite window families, and cannot be fully established by finitely many runs. [proved]
Meaning preserved: there is an irreducible gap between finite-window adjudication
and universally quantified propositions. / Easily misread as: passing a large number of
finite windows suffices to infer the universal conclusion.
39
Algorithm-Level Descriptions and Input Encoding
Definition 8.2 (Input encoding). A braid word is encoded as an integer sequence: the
generator σi is written as +i, its inverse as −i, the empty word as the empty sequence,
and the sequence length is written L. Metric and connection approximations are encoded
as arrays of fixed-point-decimal triples, and the weight table as an array of rational pairs
(p, q) with q > 0. All encodings are finite objects containing no symbolic placeholders.
[proved]
Meaning preserved: the encoding compresses body objects into mechanically pro-
cessable finite byte strings, and decoding is unique. / Easily misread as: the choice of
encoding has no effect on the adjudication result and can therefore be changed at will.
Algorithm 8.1 (A-1: normal-form reduction). The input is a braid word encoded per
B.2.1, of length L. The steps are: repeatedly apply the complement and commutation
relations to perform left reduction, then extract the Garside power factor, and output the
sequence of normal-form factors. Termination is guaranteed by the finite generation of
the Garside structure; the number of reduction steps is bounded by a polynomial in L, the
specific exponent depending on the normal-form version used. [proved]
Meaning preserved: A-1 outputs a unique normal form within finitely many steps
for every input, which is the technical prerequisite for the decidability of M-1. / Easily
misread as: a polynomial upper bound means the actual running time can be ignored.
Algorithm 8.2 (A-2: curvature residual computation). The input is the array of metric
and connection approximations encoded per B.2.1, a window W, and a tolerance tol.
The steps are: compute the curvature componentwise according to the expression given in
Theorem 3.2 of Chapter 3, take the maximum of the absolute values of the components as
the residual index X, and compare it with tol. This algorithm performs only arithmetic
operations and no parameter fitting. [proved]
Meaning preserved: the output of A-2 is a deterministic arithmetic result on the
given input. / Easily misread as: the algorithm implicitly contains an optimal selection
of theoretical parameters.
Algorithm 8.3 (A-3: weight lattice comparison). The input is the weight-table array
and the lattice parameters. The steps are: for each spectral value compute the distance to
the nearest lattice point, and output the maximum distance together with the correspond-
ing index; if the maximum distance is less than tol, the check is adjudicated as passed.
[proved]
Meaning preserved: A-3 is a pure comparison procedure, whose conclusion has the
form “passes or does not pass under the given tol”. / Easily misread as: passing A-3 rules
out all continuous-spectrum alternatives.
Remark 8.3 (Error propagation). Let the upper bound on the componentwise condition
number in A-2 be κ; then the relative error magnitude of the residual index does not
exceed κ times the machine epsilon; when κ approaches 1/tol, the adjudication result is
not robust against perturbations in the last digit, and in this case M-2 should be recorded
as “undecidable” rather than “passed” or “failed”. [proved]
Meaning preserved: the adjudication result carries a robustness precondition, and
the adjudication fails when the condition number is too large. / Easily misread as: any
numerical output can be directly binarized into pass or fail.
40
Registry of Unrun Items and Cost Upper Bounds
Registry entry (N-1: large-scale window family for M-1). The status is not_run. The
plan is to run A-1 and M-1 in batch over a family of windows whose length L does not
exceed the prescribed upper bound; as of this appendix, no run record has been produced
and there is no third-party adjudication, hence the item must not be cited as evidence by
any downstream argument. [programmatic]
Meaning preserved: this entry registers only the plan and its status, carrying no
outcome information. / Easily misread as: not_run means the item was run but did not
pass.
Registry entry (N-2: numerical execution of M-2, M-3). The status is not_run, not
externally replicated. The plan is to execute A-2 and A-3 under the tolerance of B.1.5;
because the concrete values of the input arrays have not yet been locked by the pre-registered
protocol of Chapter 4, this appendix provides no numbers. [programmatic]
Meaning preserved: the registry explicitly identifies the missing ingredient as input
locking, not the algorithm itself. / Easily misread as: the algorithm was never written,
or the results were concealed.
Proposition 8.1 (Cost upper bound). Let the per-word cost of A-1 be O(Lc), the per-
window cost of A-2 be O(|W|d), and that of A-3 be O(m); then the cost of the full
batches N-1 and N-2 does not exceed the sum of the three, multiplied by the scale of
the window family, and this upper bound does not depend on any unregistered external
resource. [proved]
Meaning preserved: the resource requirements of unrun items are explicitly bounded
and can be independently estimated. / Easily misread as: the cost upper bound consti-
tutes a guarantee of the run outcome.
Remark 8.4 (Epistemic status of registry entries). All not_run entries in this appendix
serve only reproducibility and do not constitute supporting evidence for the registry-type
predictions of Chapter 6; the truth status of the corresponding provisions of Chapter 6
remains “pending adjudication” until N-1 and N-2 receive actual runs and third-party
adjudication. [proved]
Meaning preserved: there is a strict separation between registry and evidence, and
unrun items do not participate in the argument chain. / Easily misread as: registration
itself raises the credibility of the prediction.
Remark 8.5 (Interface with Chapter 4). The rule set R and window W frozen by the
pre-registered protocol of Sections 4.1 through 4.3 are the sole legitimate source of inputs
for the protocols of B.1; if R or W is inconsistent with Chapter 4, then the adjudication
results of B.1 and B.2 are invalid for Chapter 4 and must be re-registered. [proved]
Meaning preserved: the validity of the protocols presupposes verbatim consistency
with the pre-registered content. / Easily misread as: similar rules and windows can be
treated as the same adjudication.
41
Appendix C. External Ledger and Falsification
Checklist Index
Following the conclusions of Chapter 8 concerning the convergence and applicability
boundary of the quantum dimension field H overall framework, this appendix provides
a unified register of all assertion entries that can be verified by the external ledger, the
qualification of adjudicating subjects, and the boundaries of falsification failure, so as
to furnish a searchable structured index for third-party independent reproduction and
falsification operations. All entries for which actual measurement and independent ac-
counting remain incomplete are marked with the status not_run, strictly distinguishing
formal self-consistency arguments from empirical confirmation conclusions.
C.1 External Assertion Index
C.1.1 Observability assertion for the dimension fluctuation spectrum within
the pre-registered experimental window
Under frozen rule R1 (the system noise threshold rule defined by the experimental
verification protocol of Chapter 4), within window W1 (the time window from 10−9 s to
10−6 s), the peak of the fluctuation power spectrum of the dimension field H will fall
within the interval 1.2 × 1014 Hz ± 5%. [Programmatic]
What is preserved: this assertion restricts only the interval of the in-window spectral
peak position under controlled conditions in which frozen rule R1 is fully in force; it does
not promise that the corresponding signal is observable under arbitrary noise environ-
ments and time scales. / Liable to be misread as: this spectral peak position has already
been experimentally confirmed and may be used directly as a universal physical constant
in downstream device design and engineering computation.
C.1.2 Externally checkable form of the curvature upper bound
On the premise that the object set of the braided category satisfies the finite generation
condition, the residual index of the curvature tensor upper bound of the dimension field
H (Theorem A.1 of Appendix A) can be mechanically rechecked by the ledger of Chapter
2; the compatibility check between this upper bound and the weight quantization rule
of Chapter 3 is registered as a to-do item and does not constitute a proven equivalence
relation. [Proven] + check item registered
What is preserved: what is currently checkable is the arithmetic property of the
residual index of Theorem A.1 of Appendix A; the compatibility of curvature and weight
is merely a to-do check item on the register and does not possess the status of a conclusion.
/ Liable to be misread as: the curvature upper bound and weight stability have been
proven to constitute a two-way equivalence relation.
C.1.3 Baseline reading of the low-temperature detection background noise
The typical background noise baseline value taken from a publicly available commer-
cial low-temperature superconducting SQUID detection system is 2.3×10−19 m/
√
Hz; this
value is a publicly disclosed industry technical baseline, used for order-of-magnitude com-
parison with the fluctuation amplitude predicted by the present theory. [Measurement],
evidence rather than theorem
What is preserved: this value serves only as a baseline reference for the detection
capability of existing technology and does not constitute a confirmation or falsification
judgment of the predictions of the present theory. / Liable to be misread as: this baseline
42
reading has indirectly verified the existence of dimension field fluctuations and may be
used directly as experimental supporting evidence for the validity of the theory.
C.1.4 Registration status of the higher-order coupling correction entry
Among the registered class of predictions in Chapter 6, the entry for the third-order
radiative correction calculation of the coupling cross-section between the dimension field
H and Standard Model fermions is registered as not_run, and no third-party independent
reproduction accounting has been completed. [Programmatic]
What is preserved: this entry is merely in a pre-registered status, no valid calculation
result is available for verification, and it may not be used as a basis for any downstream
argument. / Liable to be misread as: a preliminary self-consistent calculation result for
this coupling cross-section correction already exists, and its physical validity need only
await experimental verification for confirmation.
C.2 Adjudicating Subjects and Failure Criteria
C.2.1 Qualification requirements for the adjudicating subject of falsification
Only an independent third-party laboratory possessing mK-level low-temperature
quantum noise detection capability and having completed calibration of standard vac-
uum fluctuation measurements at the same precision may undertake the falsification
adjudication of the assertions of the present theory. [Programmatic]
What is preserved: this restricts only the technical capability and calibration threshold
that the adjudicating subject must possess; it does not designate specific institutions,
teams, or a list of laboratories. / Liable to be misread as: a designated official adjudicating
institution has already completed preliminary verification work and issued a tendentious
conclusion.
C.2.2 Failure criterion for a single assertion
When all preconditions of the corresponding frozen rule R are strictly satisfied, the
independently measured values of indicator X within window W exceed the boundary
of the predicted interval Y on three consecutive occasions, and systematic errors and
environmental interference can be completely excluded, then the corresponding assertion
is declared failed. [Proven]
What is preserved: the failure criterion applies only to controlled situations in which
the preconditions are fully satisfied; numerical deviations when conditions are not sat-
isfied do not constitute valid falsification.
/ Liable to be misread as: any deviation
whatsoever between the measured value and the predicted interval suffices to declare the
corresponding theoretical assertion definitively invalid.
C.2.3 Failure boundary of the overall framework
If the core mathematical premise of any one of the three analytical theorems of Chap-
ter 5 is proven incompatible with physical reality, and no substitutable weakened-premise
scheme exists, then the overall formalized framework of the dimension field H loses its
physical empirical correspondence. [Programmatic]
What is preserved: failure of the overall framework holds only when the premises are
incompatible with reality and no substitute exists; a single experimental counterexample
does not directly overturn the entire theoretical construction. / Liable to be misread
as: a single experiment falsifying one specific prediction suffices to thoroughly negate the
entire theoretical system and formalized construction of the quantum dimension field.
43
C.3 Zero Backfilling and Opportunity Cost
C.3.1 Zero backfilling rule
All assertions registered in the external ledger have their content frozen in pre-
registered form; after a falsification result arises, no supplementary assumptions may
be appended, no predicted intervals adjusted, and no frozen rule parameters modified, so
that the ex ante form of the assertion is always maintained unchanged. [Programmatic]
What is preserved: the rule prohibits ex post corrective supplementation and pa-
rameter backfilling of registered assertions, ensuring that the falsifiability principle of
falsification operations is not eroded. / Liable to be misread as: the theoretical frame-
work itself may not undergo any subsequent revision or extension and must remain fixed
at the initial pre-registered version.
C.3.2 Opportunity cost baseline for verification computing power
For all higher-order correction calculation entries in not_run status, the opportu-
nity cost per entry, estimated according to publicly disclosed current general computing
market baselines, is 1200 core-hours; this value is a publicly disclosed industry order-of-
magnitude estimate of computing cost. [Measurement], evidence rather than theorem
What is preserved: this value is merely an order-of-magnitude estimate of the comput-
ing investment in the verification stage, used to assess the resource scale of reproduction
work, and does not represent an actual expenditure amount. / Liable to be misread as:
this cost is the precise budget for completing all theoretical verification work and may be
used directly as a basis for funding applications in research project establishment.
C.3.3 Accounting boundary of opportunity cost
Opportunity cost accounting covers only the computing resources and experimental
consumables input required for external reproduction; it does not include any valuation
of the intellectual labor of the theoretical construction itself, nor may it be used as a
metric of the academic value of the theory. [Programmatic]
What is preserved: cost accounting is restricted solely to the resource input dimension
of the verification stage and does not involve judgment of the academic value or scientific
significance of the theory itself. / Liable to be misread as: the higher the opportunity
cost input, the higher the academic value of the corresponding theory, and the scale of
resource input is positively correlated with the reliability of the conclusion.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
This appendix continues the systematic organization task of the concluding part of Chap-
ter 8. It uniformly organizes the cross-chapter correspondence relations among the core
symbols, physical dimensions, and category-theoretic objects appearing throughout the
volume, providing a standardized reference for external ledger verification, machine-check
record comparison, and symbol-consistency checks in theorem derivations. All entries are
strictly aligned with the original definitions in the main-text chapters, and no independent
assertions beyond the scope of the main text are introduced.
44
Core Notation Table
Principal Notation of the Dimensional Field, H
The overall field quantity of the quantum dynamical dimensional field is denoted H,
defined as a section field on the base manifold M taking values in the set of objects of
a braided category, corresponding to the fundamental field quantity in the formalization
framework of Chapter 3. [Proved]
Preserved meaning: the value space of the field quantity H and the mathematical
boundary of the section definition. Easily misread as: a tensor field or classical scalar
field on ordinary four-dimensional spacetime.
Intrinsic Curvature Form FH
The intrinsic curvature form of the dimensional field H is denoted FH, satisfying
the braided-structure curvature constraint equation given in Chapter 3, and is the core
curvature term in the weight quantization process. [Proved]
Preserved meaning: the field curvature corresponding to the non-commutativity of
morphism composition in the braided category. Easily misread as: the Ricci curvature
or Weyl curvature tensor in Riemannian geometry.
Spectral Weight Factor wλ
The spectral weight factor in weight quantization is denoted wλ, where the index λ
corresponds to the irreducible representation label of the braided category, and its range
of values is restricted by the positive-definiteness condition of Chapter 3. [Proved]
Preserved meaning:
the spectral distribution constraint on the field-component
weights corresponding to irreducible representations. Easily misread as: a probability
amplitude or normalized wave-function coefficient in quantum mechanics.
Resolvable Noise Threshold ε
The resolvable noise threshold in the experimental verification protocol is denoted ε,
corresponding to the upper bound on systematic error in the pre-registered statement of
Chapter 4, and is the decision boundary for the registered class of predictions of Chapter
6. [Program]
Preserved meaning: the upper-bound boundary on systematic error for the experimen-
tal determination of the dimensional-field signal. Easily misread as: an actual noise-level
value already measured experimentally.
Quantum Scale Benchmark ℏ
The reduced Planck constant ℏserves as the common benchmark reference quantity
for quantum-scale accounting throughout the volume, with value 1.054571817×10−34 J · s.
[Measurement] It is evidence, not a theorem.
Preserved meaning: the internationally recognized benchmark value of the physical
constant for the scale of quantum effects. Easily misread as: a natural constant or fitting
parameter independently defined by this theory.
Dimensional Accounting Table
Dimension of the Dimensional Field H
The physical dimension of the dimensional field H is [length]−1, consistent with the
standard dimensional level of the curvature form, and a dimensionally self-consistent
check can be completed on both sides of the curvature constraint equation of Chapter 3.
[Proved]
45
Preserved meaning: the dimensional-consistency requirement on the field quantity in
inverse-length dimensions. Easily misread as: a dynamical field quantity or action density
possessing energy dimensions.
Dimension of the Spectral Weight Factor wλ
The spectral weight factor wλ is a dimensionless pure number; the spectral normal-
ization condition guarantees dimensional neutrality, and no additional physical scale pa-
rameter is introduced. [Proved]
Preserved meaning: the property that the weight factor represents only a relative
proportion and has no independent dimension. Easily misread as: a coupling constant or
dynamical parameter possessing action dimensions.
Dimension of the Noise Threshold ε
The dimension of the noise threshold ε is consistent with that of the dimensional
field H, namely [length]−1, corresponding to the amplitude resolution upper bound of the
experimental signal. [Program]
Preserved meaning: the requirement that the amplitude dimension of the experimen-
tally resolvable signal match the field quantity. Easily misread as: a dimensionless relative
error rate or the reciprocal of a signal-to-noise ratio.
Planck Length Benchmark lP
The Planck length lP, as a natural length-scale reference, has dimension [length]
and value 1.616255 × 10−35 m, and is the characteristic quantum-gravity benchmark for
dimensional comparison. [Measurement] It is evidence, not a theorem.
Preserved meaning: the internationally recognized benchmark value of the character-
istic length of quantum gravity. Easily misread as: a new-physics characteristic scale or
cutoff parameter predicted by this theory.
Categorical and Cross-Chapter Correspondence
Correspondence between the Braided Category of Chapter 3 and Field Quan-
tities
The braided monoidal category B introduced in Chapter 3 corresponds to the value
category of the dimensional field H; its objects correspond to local states of the field,
its morphisms correspond to local transformations of the field, and the braided structure
corresponds to the non-commutative ordering of dimensional fluctuations. [Proved]
Preserved meaning: the mathematical correspondence between the braided-category
structure and the dynamics of the dimensional field. Easily misread as: category objects
directly corresponding to physical particles or fundamental interaction vertices.
Categorical Foundation of the Analytic Theorems of Chapter 5
The three analytic theorems of Chapter 5 are all built on the strict exactness and
curvature constraints of the braided category B: Theorem 5.1 corresponds to the half-
plane convergence of the spectral zeta and the regularity of the dimension-response map,
Theorem 5.2 corresponds to the well-posedness of the noise-evolution equation, and The-
orem 5.3 corresponds to the residue-dominated structure and boundary behavior of the
degenerate path. [Proved]
Preserved meaning: the binding relation between the premises for the validity of the
three theorems and their category-theoretic foundation. Easily misread as: the theorem
46
conclusions being generalizable to arbitrary field-theory frameworks independently of the
braided-category assumption.
Categorical Mapping of the Experimental Protocol of Chapter 4
The pre-registered experimental verification protocol of Chapter 4 corresponds to a
functor mapping from the braided category B to the measurement-algebra category M,
and the registered class of predictions corresponds to invariant decisions under the action
of the functor. [Program]
Preserved meaning: the functorial correspondence logic between experimental design
and categorical structure. Easily misread as: existing experimental results having com-
pleted the empirical test of this functor.
Cross-Categorical Connection of the Integration Framework of Chapter 6
The integration framework of Chapter 6 realizes, via a natural transformation, the
connection between the braided category B and the external-ledger record category R,
and the verifiability of the registered class of predictions is guaranteed by the universal
property of this natural transformation. [Program]
Preserved meaning: the formalized connection rules between the theoretical frame-
work and the ledger records. Easily misread as: the external ledger having completed a
full verification of the integration framework.
Categorical Positioning of the Machine-Check Records of Chapter 2
The external ledger and machine-check records of Chapter 2 correspond to the object
set of the record category R; the not_run status corresponds to isolated objects not
connected by morphisms, and does not participate in the theorem-proof chain. [Proved]
Preserved meaning: the positioning of machine-check records within the categorical
framework and the boundary of the not_run status. Easily misread as: not-run records
being able to serve as supporting evidence for the validity of theorems.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix continues the overall theoretical framework of the conclusions of Chapter 8,
and systematically sorts out all explicit assumptions, applicable conditional boundaries,
and theoretical downgrade trigger rules on which the quantum dimension field H system
depends. It is intended for use in external verification to quickly locate the premise set
and failure thresholds, to clearly distinguish the hierarchical boundaries among proved
propositions, measurement evidence, and programmatic conjectures, and to provide an
executable criterion for falsification operations.
E.1 Item-by-item list of assumptions
E.1.1 Local braid structure assumption
For the quantum dimension field H in local regions above the Planck scale, the evolu-
tion operations of dimension fluctuations satisfy the unitarity and tensor product closure
of the braided category, and the braiding transformations of dimension degrees of freedom
do not change the value of the global topological charge. [Programmatic]
Preserved meaning: local dimension fluctuations can be handled within the algebraic
framework of the braided category, and global topological quantities remain invariant
47
under braiding operations.
/ Easily misread as: the dimension field satisfies braided
category rules at any scale, and there is no critical scale for topological phase transitions.
E.1.2 Curvature–weight linear mapping assumption
The effective curvature of the dimension field and the weight factor of weight quan-
tization satisfy a first-order linear mapping relation in the low-energy regime, and the
weight deviation corresponding to curvature fluctuations does not exceed the curvature
constraint threshold given in Chapter 3. [Programmatic]
Preserved meaning: under the low-energy approximation, a first-order linear corre-
spondence can be established between curvature and weight, and the constraint threshold
limits the theoretical upper bound of the deviation. / Easily misread as: curvature and
weight have a strictly linear relation over the entire energy range, and there are no higher-
order nonlinear correction terms.
E.1.3 Ledger freezing rule assumption
Under the constraints of the pre-registered freezing rule R, the machine-check records
within the experimental window W are not affected by post hoc data filtering, and all
registered entries preserve the pre-declared form and acceptance criteria. [Programmatic]
Preserved meaning: experimental data acquisition and registration follow pre-agreed
rules, and post hoc adjustment of acceptance criteria and filtering logic is not permitted.
/ Easily misread as: the freezing rule itself is self-validating and requires no external
third-party verification of the rule execution process.
E.1.4 Finite-window noise baseline assumption
The noise baseline values adopted in the experimental verification protocol of Chap-
ter 4 correspond to the statistical mean of environmental fluctuations within a finite win-
dow under standard measurement conditions, and noise drift outside the window does not
change the determination interval settings of registered-type predictions. [Measurement]
This is evidence, not a theorem.
Preserved meaning: the noise baseline within a given window can serve as a reference
benchmark for prediction determination, and its values come from the statistical results
of a finite sample. / Easily misread as: this noise baseline is a universal physical constant
and remains fixed under any measurement environment and window length.
E.1.5 Survival assumption for theorem premises
The three analytical theorems of Chapter 5 all take all axioms of the formalized
mathematical framework of Chapter 3 as preconditions, and any change in the axiom set
causes the scope of application of the theorems to contract correspondingly. [Proved]
Preserved meaning: the validity of the theorems depends strictly on the preceding
axiom system, and the boundary of the axioms is the effective boundary of applicability
of the theorems. / Easily misread as: the three theorems hold in any dimension field
model and can be used independently of the original formalized framework.
E.2 Conditional boundaries and no-go ranges
E.2.1 Observable scale boundary
The dynamical fluctuation effects of the quantum dimension field H have observable
weight contributions only in the interval from the Planck scale to the Fermi scale; below
the Planck scale the algebraic structure of the braided category fails, and above the
Fermi scale dimension fluctuations are completely smoothed out by the classical geometric
average. [Programmatic]
48
Preserved meaning: the observable effects of the theory have clear upper and lower
scale boundaries, and beyond the interval the effects are not detectable. / Easily misread
as: the dimension field itself does not exist outside the boundaries and possesses physical
reality only within the observable interval.
E.2.2 No-go condition for topological defects
If nontrivial topological defects exist in a local region, including dimensional singu-
larities and non-closed braid lines, then the curvature constraint formula of Chapter 3 no
longer holds, and the weight quantization result exhibits an irreducible divergent term.
[Proved]
Preserved meaning: topological defects destroy the applicable conditions of the curva-
ture constraint, leading to divergence in the weight quantization result. / Easily misread
as: under topological defects the dimension field theory fails completely, and no modified
quantifiable description scheme exists.
E.2.3 No-go range for experimental tests
When the noise baseline of the measurement environment exceeds 3 times the pre-
registered threshold of Chapter 4, the determination signal-to-noise ratio of registered-
type predictions falls below the testable lower limit, and the corresponding experimental
results have no evidential force for falsification or confirmation. [Measurement] This is
evidence, not a theorem.
Preserved meaning: when noise exceeds the threshold, experimental data cannot be
used for theoretical determination and can only be retained as environmental parameter
records. / Easily misread as: in high-noise environments the dimension field effect itself
does not exist and is merely masked by noise and thus unmeasurable.
E.2.4 Boundary of theorem applicability domain
The three analytical theorems of Chapter 5 apply only to pure-state dimension fields
within the unitary braided category; for mixed-state dimension fields and non-unitary
evolution scenarios, the theorem conclusions must be re-derived, and the original propo-
sitional form is not guaranteed to remain valid. [Proved]
Preserved meaning: the effective domain of the theorems is strictly limited to unitary
pure-state systems, and non-unitary mixed states are not covered by the conclusions. /
Easily misread as: the theorems can be directly generalized to arbitrary mixed states and
non-unitary scenarios and hold with only minor parameter adjustments.
E.3 Downgrade entries and rejection conditions
E.3.1 First-level downgrade: program degenerates into heuristic conjecture
If the tensor product closure of the braided category is falsified by an independent
experimental counterexample, then the entire formalized framework degenerates from a
computable program into a heuristic conjecture, and all theorems depending on the braid
structure lose the support of strict proof. [Programmatic]
Preserved meaning: after falsification of the core structure, the theoretical level is
lowered, and the original theorems no longer possess strict mathematical proof validity.
/ Easily misread as: the theory as a whole is completely overturned, and all related
conclusions have no reference or exploratory value whatsoever.
E.3.2 Second-level downgrade: registered prediction degenerates into candi-
date statement
49
If the window reading of a single pre-registered experiment exceeds the 3σ interval
of the registered prediction, and after verification there is no operational error or sys-
tematic error, then the corresponding registered-type prediction is downgraded from a
testable prediction to a candidate statement, and the pre-registration procedure must be
performed again after adjusting parameters. [Programmatic]
Preserved meaning: deviation in a single experiment leads to a downgrade of the
corresponding prediction level, and re-registration is required before it can re-enter the
testing process. / Easily misread as: deviation in a single experiment is sufficient to falsify
the entire theoretical system, without the need for repeated experiments and verification
of error sources.
E.3.3 Rejection condition for the core framework
The core framework of the quantum dimension field H is judged invalid when the
following two conditions are simultaneously satisfied: first, the common precondition
axioms of the three analytical theorems of Chapter 5 are strictly falsified; second, the
registered predictions of three independent pre-registered experiments all persistently
exceed the 5σ determination interval and cannot be reasonably explained by systematic
errors. [Programmatic]
Preserved meaning: only when the dual determination conditions are simultaneously
satisfied is the core framework judged invalid; a single condition does not constitute a
final veto. / Easily misread as: satisfaction of any one condition is sufficient to reject the
entire theory, without the need for cross-validation by multiple pieces of evidence.
E.3.4 Validity rule for not_run entries
All computational processes marked not_run and experimental results not externally
reproduced may not serve as valid evidence for or against the theory, and may only be
retained in the external ledger as internal exploration records. [Programmatic]
Preserved meaning: results that are not run and not reproduced have no eviden-
tial force and are retained only as internal exploration references. / Easily misread as:
not_run entries indicate that the result is erroneous, or that future runs will necessarily
be inconsistent with theoretical predictions.
Appendix F. Residual Risks and Quantitative
Acceptance
This appendix continues from the overall judgment of the conclusion in Chapter 8, ad-
dresses the terminal verification stage in which the quantum dimension field H framework
moves from theoretical self-consistency verification toward experimental realization, sys-
tematically reviews the residual-risk entries arising from three paths—theoretical deriva-
tion, experimental design, and ledger registration—establishes executable quantitative
acceptance criteria, and clarifies the priority ordering of the different risks together with
their subsequent assetization destinations, thereby providing a standardized verification
basis for the compliant realization of the entire framework.
Residual Entries
Non-injectivity residual risk for the braid-category morphism and dimension-
field map
50
Under the formal mathematical framework of Chapter 3, the same set of generators
in the braid category may correspond to multiple local curvature configurations in the
dimension field H; no one-to-one map exists between the two, and this ambiguity cannot
be fully eliminated by the weight quantization rule. [Proven]
Preserved meaning: the correspondence between the dimension field and the braid
category permits a many-to-one map, and theoretical self-consistency does not require a
unique representation / easily misread as: the braid-category description of the dimension
field contains an essential error, and the entire formal framework does not hold.
UV-cutoff residual deviation of the curvature constraint
The curvature constraint condition given in Chapter 3 holds within the agreed finite
energy window; when the energy scale approaches the cutoff boundary, the higher-order
correction terms of the constraint equation are not incorporated into the formal system,
and the magnitude of the residual deviation is positively correlated with the inverse square
of the cutoff scale. [Proven]
Preserved meaning: the curvature constraint is valid only within the agreed energy
window, and higher-order correction terms must be added beyond the boundary / easily
misread as: the curvature constraint holds strictly at all energy scales and can be directly
extrapolated to the UV limit.
Systematic noise-floor residual in the experimental verification protocol
In the pre-registered experimental protocol of Chapter 4, the joint floor of environmen-
tal thermal noise and detector intrinsic noise still leaves a relative residual of 1.2 × 10−3
after the standard subtraction procedure; this value comes from public benchmark read-
ings of standard cryogenic detection systems. [Measurement] Evidence, not theorem.
Preserved meaning: the existing experimental scheme cannot fully eliminate the sys-
tematic noise floor, and the residual lies within the public benchmark interval / easily
misread as: this residual is an intrinsic component of the dimension-field signal and can
be directly counted into the effective observational data.
Insufficient-sample-size risk for registration-type predictions
The registration-type predictions proposed in Chapter 6 currently cover only 3 classes
of observational windows; the single-window sample size has not reached the minimum
threshold required for statistical significance, and the statistical power of cross-window
correlation conclusions carries residual uncertainty. [Program]
Preserved meaning: the existing prediction sample size is insufficient to support strong
statistical conclusions and can serve only as a preliminary observational guide / easily
misread as: the registration-type predictions already possess full statistical significance
and can be directly used as a basis for adjudging the theory established.
Long-range correlation verification of cross-scale dimension fluctuations (not
run)
Under the freezing rule R, whether the long-range correlation function of dimension
fluctuations within the window W satisfies scale invariance has not yet undergone external
reproduction computation or experimental adjudication; the current registration status
is not run. [Program]
Preserved meaning: the long-range correlation property is only a theoretical con-
jecture, not yet verified by actual computation or experiment / easily misread as: the
scale invariance of the long-range correlation has been confirmed and can serve as an
established premise for downstream argumentation.
51
Quantitative Acceptance Criteria
Theoretical self-consistency acceptance threshold
The theoretical self-consistency acceptance of the entire quantum dimension field H
framework requires that all three analysis theorems of Chapter 5 hold, that the formal
system contain no internal logical contradiction, that all unresolved residual entries be
explicitly marked with their applicable boundaries and failure conditions, and that all
boundary extrapolation items be registered as program-type entries. [Proven]
Preserved meaning: theoretical acceptance only adjudicates internal consistency and
boundary clarity; it does not guarantee that the theory corresponds completely to objec-
tive reality / easily misread as: passing theoretical self-consistency acceptance is equiva-
lent to the theory being confirmed as an objective physical law.
Experimental signal acceptance threshold
The quantitative acceptance criterion for experimental verification is: the signal-to-
noise ratio of the characteristic dimension-field signal is no less than 3σ; the goodness of
fit R2 ≥0.95 between the signal morphology and the pre-registered theoretical prediction
curve of Chapter 4; and the systematic noise residual does not exceed 1.5 times the public
benchmark. [Program]
Preserved meaning: meeting this threshold only indicates that the experimental result
is compatible with the theoretical prediction and does not constitute ultimate confirma-
tion of the theory / easily misread as: reaching this threshold completely proves the
physical reality of the quantum dimension field H.
External-ledger consistency acceptance threshold
The acceptance criteria for the external ledger and the machine-check record of Chap-
ter 2 are: the status of every registered entry is fully consistent with the actual execution
record; not run entries have not been cited as facts by downstream argumentation; all
measurement-type readings are marked as evidence rather than theorems; and the number
of unauthorized ledger modifications is 0. [Proven]
Preserved meaning: ledger acceptance only checks registration norms and status con-
sistency; it does not verify the objective truth of entry content / easily misread as: passing
ledger acceptance means the content of all entries has been externally confirmed.
Priorities and Assetization Destinations
High-priority residual risks
The two residual risks—UV cutoff deviation and experimental systematic noise floor—
are classified as high priority; their corresponding assetization destination is entry into
the priority reproduction and completion queue, with computational resources and ex-
perimental slots preferentially scheduled in subsequent window iterations for reduction
verification. [Program]
Preserved meaning: high-priority risks require priority handling, and the handling
results directly affect the practical realizability of the framework / easily misread as:
high-priority risks indicate a fatal flaw in the framework and the entire theory has been
falsified.
Medium-priority residual risks
52
The two residual risks—non-injectivity of the braid-category map and insufficient
sample size of registered predictions—are classified as medium priority; their correspond-
ing assetization destination is inclusion in the theoretical extension and sample expansion
plan, with the ambiguity gradually dissolved and the statistical power raised as the re-
search advances. [Program]
Preserved meaning: medium-priority risks do not affect the core self-consistency of
the current framework and can be gradually improved with the research process / easily
misread as: medium-priority risks are insignificant and need no dedicated follow-up in
subsequent research.
Low-priority residual risks
Entries of the not run type, such as the verification of cross-scale long-range correla-
tions, are classified as low priority; their corresponding assetization destination is entry
into the observational archive, with the corresponding verification process and resource
allocation to be initiated only after all core-window verifications have passed. [Program]
Preserved meaning: low-priority risks do not currently affect the core conclusions
and their verification can be deferred to prioritize the advancement of the core path /
easily misread as: low-priority risks have been excluded by default and carry no actual
possibility of occurring.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
This appendix continues the overall argumentative framework of the conclusions of Chap-
ter 8. It classifies and registers the references and supporting literature involved through-
out the text according to their argumentative use, and at the same time completes the
numbering and thematic correspondence of the volumes in the same series, clarifying the
position of each reference in the argumentative chain and the boundaries within which it
may be extrapolated, so as to provide a unified index entry point for subsequent verifi-
cation and reproduction work.
G.1 Literature-Use Index
G.1.1 Foundational category-theory reference entries [proved]
These correspond to the formal constructions relating to braided categories, curva-
ture constraints, and weight quantization in Chapter 3. The standard category-theory
literature cited is used to support the definitions, the symbol system, and the axiomatic
basis, and does not contain any originality claim of this paper.
Preserved meaning: this class of literature provides only general mathematical axioms
and notational conventions and does not participate in the truth determination of the
original theorems / likely misreading: the existing conclusions of the literature can be
directly equated with an external proof of the original theorems of this paper.
G.1.2 Experimental benchmark literature entries [measurement]
These correspond to the public metrological benchmark literature cited in the exper-
imental verification protocol of Chapter 4. The standard noise thresholds and interfer-
ometer precision constants it provides are public benchmark readings within window W;
they are evidence, not theorems.
53
Preserved meaning: this class of literature provides reproducible public metrological
benchmarks used to calibrate the lower parameter bounds of the experimental protocol
/ likely misreading: these benchmark readings can directly confirm the physical reality
of the quantum dimension field hypothesis of this paper.
G.1.3 Conjecture-inspired literature entries [programmatic]
These correspond to the relevant frontier conjecture literature mentioned in the intro-
duction of Chapter 1 and the integrative framework of Chapter 6, and are used only to
explain the research motivation and the tracing of ideas; unless otherwise marked, they
may not be cited by any downstream argument.
Preserved meaning: this class of literature provides only intellectual background and
research context and does not constitute logical support for the propositions of this paper
/ likely misreading: research progress on the relevant frontier conjectures can be directly
used as corroboration of the conclusions of this paper.
G.2 Series-Volume Correspondence
G.2.1 Correspondence of core theory volumes [proved]
Volume 01 corresponds to the content of Chapters 1 to 3 and undertakes the func-
tions of formal construction and mathematical-foundation argumentation; Volume 02
corresponds to the content of Chapters 4 to 5 and undertakes the functions of experi-
mental protocol design and proof of theoretical self-consistency; Volume 03 corresponds
to the content of Chapters 6 to 8 and undertakes the functions of framework integration
and conclusion output.
Preserved meaning: each volume carries content segmented according to argumenta-
tive logic, and together they form a closed theoretical chain / likely misreading: a single
volume can independently support all conclusions without depending on the premise
constraints of the remaining volumes.
G.2.2 Correspondence of appendix-type volumes [programmatic]
Appendices A to F respectively undertake the functions of symbol table, proof ad-
denda, numerical examples, protocol details, ledger samples, and glossary; this Appendix
G is an index-type volume used to link the correspondence between all appendices and
the main-text chapters.
Preserved meaning: each appendix provides supplementary support and indexing
tools for the main text and adds no new original core theorems / likely misreading: the
appendix content contains new core conclusions not disclosed in the main text.
G.3 Non-Extrapolation Boundaries
G.3.1 Literature applicability extrapolation boundary [proved]
The conclusions of all indexed literature hold only within their own presupposed
axiomatic systems and experimental windows and may not be extrapolated to physical
scales, categorical structures, or noise intervals not explicitly declared in this paper.
Preserved meaning: the scope of applicability of the literature is limited by its original
constraints, and cross-domain extension requires completing a full proof anew / likely
misreading: the fact that the literature holds within its native domain suffices for it to
apply unconditionally to the dimension-field framework of this paper.
54
G.3.2 Series-volume coverage boundary [measurement]
The argumentative window covered by the current series volumes is the low-energy-
scale, finite-dimensional braid-structure interval; the energy-threshold reading corre-
sponding to the public benchmark is of order 1.02 × 10−3 eV; this is evidence, not a
theorem, and all assertions beyond this interval are registered in the not_run state.
Preserved meaning: the series conclusions are valid only within the bounded energy
and dimension window, and assertions beyond the interval have not completed verification
/ likely misreading: the conclusions of this paper can be unconditionally generalized to
physical scenarios of arbitrary energy scale and arbitrary dimension.
G.3.3 Extrapolation boundary of programmatic content [programmatic]
All statements marked [programmatic] are only research plans and conjectures, have
no theorem force, may not serve as determinate premises for subsequent empirical re-
search, and may not be extrapolated as confirmed physical laws.
Preserved meaning: programmatic content only indicates research directions and does
not carry determinate falsifiable assertions / likely misreading: programmatic conjectures
are equivalent to propositions whose argumentation has been completed and can be used
directly for downstream derivation.
55
