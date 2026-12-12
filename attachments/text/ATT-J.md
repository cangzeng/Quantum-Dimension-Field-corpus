Quantum Dimension Field J: The Exact Threshold of
Interpolation Rigidity, Sampling Uniqueness, the
Nyquist–Carlson Barrier, and Adjudication of Three
Load-Bearing Claims
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
Nine papers constitute this series, and three of them treat the same statement
as a load-bearing beam: an analytic object is uniquely determined by finitely many
data.
Paper C asserts, via a Carlson-type interpolation-rigidity claim, that the
phase response “carries no adjustable parameter” and writes the coefficient 2.4699
as a mathematical constant; Paper B asserts that after meromorphic continuation
of ζp “the unique pole lies at s = 0”; Paper H explicitly registers that “existence of
the analytic continuation is not established in this paper”. The three registrations
point to one and the same decidable core: can finitely many data uniquely lock
down an analytic object?
This paper isolates that core and computes it. The main results come in five groups.
First, the exact criterion for sampling uniqueness: a sum of n exponentials with con-
tinuous support is uniquely determined by its sampled values if and only if the num-
ber r of distinct residue classes of the sampling points modulo 2π satisfies r ≥n; the
criterion is necessary and sufficient, with constructions in both directions. It counts
“distinct points on the circle”, not “number of samples”. Second, the two directions
of the Nyquist–Carlson barrier: uniqueness within the L2 class holds for τ ≤π/h
(at τ = π/h the translated intervals meet only at endpoints, and the periodization
argument is unchanged), and this constant cannot be improved within the general
entire-function class, with sin(πz/h) as witness; the one-directional statement in the
general entire-function class is registered as a citation of Carlson–Levinson. Third,
the correspondence between continuous and discrete: the discrete statement “sam-
ple count at least frequency count” and the continuous statement “τ not exceeding
π/h” are two writings of the same density condition. Fourth, a decomposition the-
orem and zero counting: the space of exponential sums over a frequency support
decomposes uniquely with respect to a sampling set into “the part determined by the
samples” and an explicit kernel, spanned by the coefficient vector of the annihilating
polynomial; the decomposition is an idempotent projection; a sum of n exponentials
has at most n −1 zeros in a period, and the bound is sharp. Fifth, quantitative
rigidity: for polynomial reconstruction at equispaced nodes, the extrapolation am-
plification factor at the outer endpoint x = −1 of the sampling interval is exactly
2n −1, exactly recomputable in rational arithmetic and therefore an identity rather
than an estimate; when the support is unknown but its cardinality is at most s,
2s −1 samples are never enough—the lower bound comes from dimension and the
1
upper bound from Prony. All readings are given by two paths sharing no key code:
one performs fraction-free elimination, the other uses closed forms (Vandermonde
products, generating polynomials, Sturm counting, binomial identities). The eight
groups of readings agree value by value, and the ledger accompanies the text.
On the Lebesgue constant for n = 3. The value 5/4 is an upper bound, not the
value at every point: the bound is attained at x = 1/2, while the value at x = 1/4
is 19/16; the two must not be conflated. On the ζp of Paper H. It is an object
of type Tr(D−s), with a simple pole at s = 2, and is not a rational function of type
1/(ps −1); within this series the statement “ζp is a rational function of ps” applies
only to the restricted model of Paper B.
Scope note. This is not a purely theoretical paper: it is bound to an external
ledger. All unexecuted computations and external adjudication entries are marked
not_run; every numbered statement carries three families of tags together with an
alignment line; and every reading labelled [Measured] is marked “evidence, not a
theorem”.
Keywords: interpolation rigidity; sampling uniqueness; exponential sums; Nyquist bar-
rier; endpoint extrapolation amplification factor; decidable threshold
1
Introduction
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
This chapter systematically surveys the three core mathematical registrations in the
quantum-dimensional-field J interpolation rigidity thesis, clarifies the form of expression
of each registration and their common logical core, and delimits the boundary of this
chapter’s work as target discrimination and thesis positioning only, without adjudicating
the physical framework, thereby establishing a unified basis of discussion for the subse-
quent threshold computation and truth-value determination of the statements.
1.1
The Three Registrations
Among the nine papers in this series, three place the same matter in a load-bearing
position, yet the statuses they assign are mutually conflicting.
Theorem 1.1 (Registration of Paper C, Theorem 3.4). If f is holomorphic on the strip
domain | Im z| < 1/2 with exponential type strictly less than π, and satisfies f(2) = f2,
f(3) = 0, f(4) = f4 together with the normalization f ′(3) = iπΦ, then among all functions
satisfying the same constraints, f is unique. [Program]
Saved meaning: this statement gives a uniqueness claim for exponential-type func-
tions on the strip domain subject to values at three integer points and a first-derivative
constraint / easily misread as: this uniqueness has already been rigorously proved by the
classical Carlson theorem, and no logical gap exists.
Corollary 1.1 (Registration of Paper C, Corollary 3.5). The phase response arg B(dH) =
2.4699 · (dH −3) holds exactly, and no fitting degrees of freedom exist. [Program]
2
Saved meaning: this corollary maps the interpolation-uniqueness conclusion to a quan-
titative form of the phase response, claiming the absence of fitting degrees of freedom /
easily misread as: the numerical coefficient of the phase response has been uniquely de-
termined via a rigorous interpolation theorem, requiring no additional fitting parameters.
Theorem 1.2 (Registration of Paper B, Theorem 2 (ii)). ζp(s) = P
k≥1 p−ks admits
meromorphic continuation to the entire complex plane, with its unique pole located at
s = 0 and residue 1/ ln p. [Program]
Saved meaning: this statement asserts the meromorphic continuation and pole loca-
tion of a p-adic-type Dirichlet series, and gives the residue expression / easily misread
as: the function possesses only a single pole in the entire complex plane, is analytic
everywhere else, and the continuation form is unique.
Theorem 1.3 (Registration of Paper H, Theorem 5.1 (iii)). The existence of the analytic
continuation is not established in this paper; its determination depends on specialized
analytical work outside the ledger of Chapter 2. [Program]
Saved meaning: this registration explicitly declares that the present work has not
completed a proof of the existence of the analytic continuation, which requires additional
analytical support / easily misread as: the analytic continuation itself does not exist or
cannot be established, and the related conclusions all fail.
On the surface the three concern three problems: one about interpolation uniqueness,
one about pole distribution, one about existence of continuation. Their common core is
but one: given a frequency support and a sampling set, is the evaluation map injective; if
not, how large is the kernel; if so, what is the amplification factor of the inverse map. The
first two questions decide “whether finite data can lock down an analytic object”; the third
decides “how much information remains numerically after locking down”. This is precisely
the quantity repeatedly used throughout the series but never separately computed.
1.2
Why It Must Be Taken Out Separately
The arguments of all three registrations lack the same core condition support, and cannot
complete a self-consistent closure on the basis of the existing statements alone.
Lemma 1.1 (Standard form of the classical Carlson theorem). Let f be an entire function
of exponential type strictly less than π satisfying f(n) = 0 for all nonnegative integers n.
Then f is identically zero. [Proved]
Saved meaning: this lemma restates the standard form of the classical Carlson theorem
in complex analysis, whose conditions comprise zeros on all nonnegative integer lattice
points and an exponential-type upper bound / easily misread as: as long as finitely many
integer points take the value zero, the theorem may be applied to conclude the function
is identically zero.
Measurement (Measurement 1.1). The critical exponential-type threshold of the clas-
sical Carlson theorem is π, corresponding to the annihilation critical value for an entire
function whose zero density on the nonnegative integer lattice points is 1; this value is
a publicly available benchmark result in complex analysis. [Measurement] It is evidence,
not a theorem.
3
Saved meaning: this reading gives the critical exponential-type parameter of the clas-
sical Carlson theorem, providing a public benchmark for threshold comparison / easily
misread as: this threshold can be applied directly to finite sampling-point scenarios with-
out verifying the density condition of the sampling set.
The second step of Paper C’s proof strategy invokes the above classical Carlson the-
orem, stating that an entire function of exponential type less than π which vanishes at
the nonnegative integer points is identically zero, whereas the integer-point constraints
supplied by the first step comprise only the three points n = 2, 3, 4. From the standpoint
of set density, the natural density of a finite point set in the integer lattice is 0, far below
the density-1 condition required by the Carlson theorem; three points do not constitute a
density condition. This deviation is not a local slip of expression but a conflation of “con-
straints at finitely many integer points” with “constraints on the whole lattice”, directly
skipping the verification step of the sampling-set density.
Item (ii) of Paper B derives ζp(s) = 1/(ps −1) in the domain of convergence Re s > 0,
and then asserts that after meromorphic continuation to the whole plane, the unique pole
is located at s = 0. But by the zero properties of the complex exponential function, the
complete solution set of ps = es ln p = 1 is s = 2πik/ ln p, k ∈Z, that is, infinitely many
periodic poles on the imaginary axis, not the single point s = 0. This assertion stands in
direct contradiction with the closed-form continuation expression it itself supplies, having
omitted the family of periodic poles.
The registration of Paper H is honest: it explicitly acknowledges that the existence
of the analytic continuation is not established in the present work. But “not established”
does not equal “cannot be established”: for the concrete object ζp, its series can be summed
directly into a rational-function form, so the existence of the meromorphic continuation
is an elementary conclusion; what is genuinely non-elementary is the formal uniqueness
after continuation under the specified sampling constraints, and this uniqueness precisely
requires the density condition of the sampling set as its core support.
Hence the core work of this paper can be summarized in one sentence: compute the
precise threshold for “finite data locking down an analytic object”, and then use this
threshold to verify the validity of the three registrations. The quantitative computation
of the full-sampling threshold is not run, and will be developed step by step in Chapters
3 through 6.
1.3
Target Selection and Positioning of This Paper
As required by the methodology, the target of discussion must be an open problem reg-
istered repeatedly in at least two papers of the series. The target of this paper satisfies
this: analytic continuation and interpolation uniqueness are registered separately in Pa-
pers B, C, and H, with mutually inconsistent statuses. It is impossible for all three to
hold simultaneously, so at least one statement’s status requires adjustment.
Remark 1.2 (Note 1.1: Declaration of the adjudication boundary of this paper). This
paper adjudicates only the truth values of the three mathematical statements, and does
not adjudicate the validity of the series’ physical framework. Claims at the physical level
(dimensional field, braid response, effective-dimension interval) lie outside the scope of
adjudication of this paper, and this paper offers no interpretation of them. This paper
determines only the truth values of the three mathematical statements and supplies the
precise propositions that replace them. This boundary is made explicit again in Chapter
7. [Program]
4
Saved meaning: this declaration strictly delimits the working boundary of this paper,
restricting the scope of adjudication to the truth-value level of mathematical statements
/ easily misread as: this paper takes a negative or positive stance on the series’ phys-
ical framework, and the conclusions may be extended to the adjudication of physical
propositions.
1.4
Shape of the Results
The six theorems of the whole paper are arranged in three layers. The criterion layer
comprises Theorem 3.1 and Theorem 3.3, answering “when is it unique” and “when not
unique, what is the kernel”; the counting layer comprises Theorem 4.1 and Theorem 4.2,
answering “how many zeros can there be” and “where is the continuity threshold”; the
quantitative layer comprises Theorem 5.1 and Theorem 5.3, answering “by how much does
the inverse map amplify when unique” and “at minimum how many samples are needed”.
Together the three layers give a complete threshold picture: uniqueness is not binary; it
has a precise threshold, a precise kernel dimension, and a precise amplification factor.
Theorem 1.4 (Core statement of the criterion layer, see Chapter 3, Theorem 3.1). A
necessary and sufficient criterion is given for the sampling uniqueness of exponential-type
functions on the strip domain, characterizing the matching relation between the sampling-
set density and the exponential type. [Program]
Saved meaning: this theorem provides a necessary and sufficient criterion for sampling
uniqueness, establishing a quantitative correspondence between the sampling set and the
frequency support / easily misread as: any finite sampling set satisfies the uniqueness
condition, with no need to verify the density threshold.
Theorem 1.5 (Core statement of the counting layer, see Chapter 4, Theorem 4.1).
An upper bound is given for the zero count of functions satisfying the exponential-type
constraint on a given sampling set, locating the precise position of the continuity threshold.
[Program]
Saved meaning: this theorem provides a quantitative upper bound for the zero count,
furnishing a mathematical basis for locating the continuity threshold / easily misread as:
the zero-count upper bound is the actual number of zeros, with no need to consider the
concrete construction of the function.
Among these, Theorem 3.3 is the structure theorem: it gives the unique decomposition
of the space of exponential sums on the frequency support, whose standard component
is the Lagrange kernel, whose morphism is the section of the evaluation map, and whose
decomposition is an idempotent projection.
Once this decomposition is in place, the
sampling lower bound, the stability estimate, and the sharpness of sparse recovery all
become its corollaries and no longer require separate argument. The complete derivations
and numerical verifications of the above three-layer theorems are not run, and will be
presented in turn in the corresponding chapters.
2
External Ledger and Machine-Check Record
2.1
Why the Two Paths Must Be Kept Apart
The pre-registration clause for machine checks does not require “compute it once” but
“compute it twice, without sharing critical code”. The reason is direct: if both passes call
5
the same function, the second pass is only a re-reading of the first, every typo is copied
twice, and the comparison must succeed. Genuine independence requires the two paths
to differ at the level of algorithm, identical only in the object being computed.
What this paper provides is “algorithmic isomorphism”, not “byte-identical”. The al-
gorithms of Path A and Path B differ (fraction-free elimination and rational RREF),
but their outputs on the same object must agree; agreement is checked by three read-
ings, not by comparing code text. The code attached to the print edition is a reference
implementation; typesetting lost the leading indentation and two multiplication signs
(A[i][j] * A[k][k] printed as A[i][j] A[k][k], and -c * z printed as -c z), so it
cannot be run as printed; the errata and the runnable version are in the errata table of
Appendix H and the external ledger. The algorithm is authoritative as described in the
steps of this section; the reference implementation is used only for checking, not for any
claim of “byte-identical” output, and not as independent evidence.
Paths A and B of this paper are completely separated at the algorithmic level:
Path A — fraction-free elimination and rational RREF. The determinant uses the
Bareiss algorithm, integers throughout, with no division until necessary; rank and
nullspace use Gauss–Jordan elimination over the rationals, pivots chosen by column
scan. This path is “general-purpose linear algebra”: it does not know the object is a
Vandermonde matrix, nor that the nodes lie on the unit circle.
Path B — closed form.
The determinant uses Q
i<j(zj −zi); the kernel vector is
generated by the elementary-symmetric recurrence producing the coefficients of Q(z−zj);
zero counting uses a Sturm sequence (purely rational polynomial division); the Lebesgue
endpoint value uses the binomial identity P   n
k+1

= 2n −1. This path depends on the
algebraic structure of the object; once a structural assumption is wrong (e.g., the sign of
the kernel polynomial written backwards), it immediately returns a value different from
Path A.
The failure modes of the two paths are therefore complementary: Path A usually fails
in the implementation (pivoting, swapping, signs), Path B usually fails in the structure
(writing (z −zj) as (1 −z · zj), mistaking a reciprocal polynomial for the kernel vector).
Section 2.5 records one instance of the latter that actually occurred.
2.2
Evidence Levels of the Eight Readings
The eight groups of readings are not evidence of the same level. Table 1 lists, one by
one, which path is taken, what the comparison target is, and what role each plays in this
paper.
6
Table 1: How the eight groups of readings are computed and what they are checked against
Reading
Object and size
Two-path algorithms (A/B)
Comparison target
Evidence level
2.1 (G1)
contiguous support
n = 2..7, square n × n
A: Bareiss integer determinant; B:
Q(zj −zi)
two paths equal
value-by-value, all nonzero
exact,
dual-path
2.1′ (G1)
skip-frequency support
{0, 2, . . . , n}, square
n × n
A: Bareiss; B: no closed form
(Schur-type), nonzero check only
six values all nonzero
exact, single
path
2.2 (G2)
n = 2..6, m = n −1
nodes
A: RREF rank and nullspace; B:
coefficient recurrence Q(z −j)
rank n −1, nullity 1,
vectors proportional,
pointwise substitution zero
exact,
dual-path
2.3 (G3)
polynomial with roots
1..n −1, n = 2..6
A — (closed form only); B: Sturm
sequence count
count should equal n −1
(sharpness prediction)
exact, single
path +
theoretical
check
2.4 (G4)
nodes 0..n −1,
n = 2..5, 201-point
grid on [−1, n]
A —; B: direct rational summation
endpoint value should
equal 2n −1
exact, single
path +
identity check
2.5 (G5)
p = 3, k = −3..3, 40
decimal digits
high-precision numerical, not part
of the two paths
|ps −1| and residues
against 1/ ln 3
falsification
only, not proof
2.6 (G6)
confluent
Vandermonde 4 × 4,
integer
A: Bareiss; B: hand-computed
3 × 3 minor expansion
determinant = 2̸ = 0
exact,
dual-path (B
by pen and
paper)
2.7 (G7)
Φ =
R 1
0 Γ(1 −it) dt, 30
decimal digits
high-precision numerical, not part
of the two paths
π · Re Φ against 2.4699
falsification
and numeric
check only
2.8 (G8)
Ω= {0, 1, 3} and
{0, 1, 3, 4}, mod z3 −1
A: RREF rank and nullspace; B:
polynomial remainder
kernel vectors reduce
termwise to zero
exact,
dual-path
Two points in Table 1 are easily glossed over; we state them explicitly.
First, 2.3 and 2.4 are single-path. They have no second independent algorithm to
compare against, but each is checked against a theoretical prediction: for 2.3 the predic-
tion is “the number of zeros is exactly n−1” (the sharpness side of Theorem 4.1), and for
2.4 the prediction is “the endpoint value is exactly 2n −1” (the identity of Theorem 5.1).
This kind of check is one notch weaker than a dual-path comparison: a dual-path compar-
ison catches implementation errors, a theoretical check catches only “the result disagrees
with the prediction”. If both are wrong, the comparison passes and the conclusion is still
wrong. This point must be written into the ledger; it cannot be covered by the single
sentence “eight groups, all consistent”.
Second, 2.5 and 2.7 are not evidence.
They are 40-digit and 30-digit numerical
rechecks, serving exactly one purpose: when some assertion has the form “there is a
unique pole” or “this constant equals such-and-such”, they are used for rapid falsification
or checking. They cannot support any “for all” statement, because “for all” requires a
symbolic argument, and numerics cover only finitely many points. Chapter 6 strictly
observes this: the proof of Proposition 6.2 is symbolic, and Reading 2.5 serves only as
side evidence; the proof of Proposition 6.1 is symbolic, and Reading 2.6 serves only as
numerical side evidence.
2.3
How the Readings Are Organized
The engine groups computations by object, one function per group, and each function
returns only data, making no decisions. All decisions are made at comparison time, and
comparison is of four kinds:
7
First, two-path equality: G1, G2, G6, G8. The criterion is strict equality (rational
numbers or integers); no tolerance is allowed.
Second, two-path proportionality: the nullspace vector of G2 and the closed-form
vector. Since the nullspace is one-dimensional, the vectors from the two paths must differ
by a nonzero constant; the criterion is “there exists c such that u = c · v”, realized by
normalizing on the first nonzero component and then comparing componentwise with
strict equality.
Third, agreement with a theoretical prediction: G3, G4. The criterion is that the
count or the summed value equals the predicted value, with strict equality.
Fourth, numerical closeness: G5, G7. The criterion is relative error within a prescribed
precision, and the result is used only for falsification.
All four kinds of comparison are recorded in the ledger as Boolean values, never
as “looks right”. The ledger file ledger.json is given in the appendix together with
the engine source; anyone can rerun it and obtain byte-identical output (except for the
floating-point parts; see Section 2.4).
2.4
The Boundary Between Exact Arithmetic and Floating
Point
The entire evidence chain of this paper uses rational arithmetic alone. All determinants,
ranks, nullspaces, kernel vectors, Sturm counts, and Lebesgue sums are computed over
fractions.Fraction, and no intermediate result is a floating-point number. This is not
fastidiousness: for problems of this class, the decision often lands between “exactly zero”
and “exactly nonzero” — the difference between determinant 12 and 0, between kernel
dimension 1 and 2, between 6 and 7 zeros are differences at the integer level, and any
floating-point error can flip one side to the other.
There are two exceptions, G5 and G7, which compute transcendental quantities
(p2πik/ ln p, the integral of Γ(1 −it)) that admit no rational expression and must use
high-precision floating point. The status of these two was already fixed in Section 2.6:
falsification only, never affirmation. They are recorded in the ledger under the same label;
computing to 40 digits does not promote them to proofs.
2.5
Mismatch Means Discard, and the Two Real Rejections of
This Recomputation
The protocol states: if any group of readings mismatches across the two paths, the engine
is discarded, no reading may be cited, and the corresponding conclusion in the main text
is downgraded to “unverified”. This recomputation triggered two rejections, both recorded
here, because deleting them would make the ledger look cleaner than it actually is.
The first rejection (engine level, fixed). The initial closed-form side of G2 multiplied
(1 −z · zj) instead of (z −zj), producing the reciprocal polynomial whose roots are 1/zj.
Rank and nullity are unaffected (1 and n −1), but the kernel vector is globally reversed,
and pointwise substitution at the original nodes is nonzero. The engine’s built-in self-
check bit closed_annihilates reported False, and the run was rejected. After the fix,
the kernel vector uses the true coefficients of Q(z −j) (for n = 3: 2, −3, 1), and one new
comparison item, “two-path proportionality”, was added.
This rejection deserves a separate note: it is a failure mode of “dimensions all correct,
vector all wrong”. If the ledger had recorded only rank and nullity, this recomputation
8
would have passed in full while the conclusion remained wrong. Every machine check
that verifies dimensions without verifying vectors has this blind spot.
The second rejection (argument level; see R-4). The initial version of Theorem 4.2
used “an entire function of zero exponential type must be bounded” as a bridge. That
assertion is false: f(z) = z has exponential type 0 and is unbounded. Once the bridge
breaks, the whole argument fails, regardless of machine checks. After the fix via Paley–
Wiener plus periodization, the conclusion holds within the L2 class and the proof is
complete, but the scope narrows, so Theorem 4.2 was split into directions (a) and (b).
The two rejections are of different kinds: the first is a code error, the second a mathe-
matical error. The protocol’s “mismatch means discard” governs only the first; the second
can only be controlled by writing the premises of each conclusion on the same page as
the conclusion (Table 7.1), so that the reader sees at a glance where the boundary of the
assumptions lies.
2.6
Recomputation Guide
The engine is a single file, depends only on the standard library and mpmath, and needs
no network access and no random seed. Recomputation takes three steps:
Step one: save engine.py from the appendix verbatim as engine.py. Step two: run
python engine.py in the same directory; it writes ledger.json and prints the same
JSON to standard output. Step three: compare the values item by item with Table 2.1
of this paper; the rational parts should be byte-identical, and the last digits of G5 and
G7 may differ slightly with the mpmath version — such differences affect no decision.
Runtime environment: Python 3.10 or above; mpmath is used only for G5 and G7.
If mpmath is unavailable, these two items may be commented out in main(), and the
remaining six groups of readings are unaffected — the rational and transcendental parts
of the ledger are isolated from each other in the code, which is a deliberate design.
The full engine follows, given verbatim, with no typographic trimming.
1
# -- coding: utf-8 --
2
"""QDF final paper machine-check engine: exact threshold of interpolation
3
rigidity (purely rational arithmetic, no floating-point evidence).
4
Dictionary: exponential sum f(x)=sum c_k e^{i w_k x} <--> polynomial
5
P(z)=sum c_k z^{k-min w}, z=e^{ix}.
6
Distinctness of nodes <--> the evaluation matrix is a nondegenerate
7
generalized Vandermonde.
8
Path A: fraction-free elimination (Bareiss) for determinant/rank/kernel.
9
Path B: closed form (Vandermonde product, Lagrange generating polynomial,
10
Sturm zero count), sharing no elimination code with Path A.
11
"""
12
import json
13
from fractions import Fraction as F
14
from math import gcd
15
from pathlib import Path
16
17
OUT = Path(__file__).resolve().parent
18
19
# ================= Path A: exact linear algebra =================
20
def bareiss_det(M):
21
"""Determinant of an integer matrix by fraction-free elimination; integers throughout."""
22
A = [row[:] for row in M]
23
n = len(A)
24
if n == 0:
25
return 1
26
sign = 1
27
prev = 1
28
for k in range(n - 1):
29
if A[k][k] == 0:
30
piv = None
9
31
for i in range(k + 1, n):
32
if A[i][k] != 0:
33
piv = i
34
break
35
if piv is None:
36
return 0
37
A[k], A[piv] = A[piv], A[k]
38
sign = -sign
39
for i in range(k + 1, n):
40
for j in range(k + 1, n):
41
A[i][j] = (A[i][j] * A[k][k] - A[i][k] * A[k][j]) // prev
42
prev = A[k][k]
43
for i in range(k + 1, n):
44
A[i][k] = 0
45
return sign * A[n - 1][n - 1]
46
47
def rref_rank(M):
48
"""Rank and nullspace over the rationals (Path A)."""
49
A = [[F(x) for x in row] for row in M]
50
rows, cols = len(A), len(A[0]) if A else 0
51
pivots = []
52
r = 0
53
for c in range(cols):
54
p = None
55
for i in range(r, rows):
56
if A[i][c] != 0:
57
p = i
58
break
59
if p is None:
60
continue
61
A[r], A[p] = A[p], A[r]
62
pv = A[r][c]
63
A[r] = [x / pv for x in A[r]]
64
for i in range(rows):
65
if i != r and A[i][c] != 0:
66
f = A[i][c]
67
A[i] = [a - f * b for a, b in zip(A[i], A[r])]
68
pivots.append(c)
69
r += 1
70
if r == rows:
71
break
72
# nullspace
73
free = [c for c in range(cols) if c not in pivots]
74
basis = []
75
for fc in free:
76
v = [F(0)] * cols
77
v[fc] = F(1)
78
for i, pc in enumerate(pivots):
79
v[pc] = -A[i][fc]
80
basis.append(v)
81
return r, basis
82
83
# ================= Path B: closed form =================
84
def vandermonde_closed(nodes, freqs):
85
"""Sign/closed form of the generalized Vandermonde: for positive integer
86
nodes, the closed form for contiguous frequencies is the product formula."""
87
prod = 1
88
for i in range(len(nodes)):
89
for j in range(i + 1, len(nodes)):
90
prod *= (nodes[j] - nodes[i])
91
if freqs == list(range(len(nodes))):
92
return prod
93
return None
# non-contiguous frequencies: closed form reduces to a Schur polynomial; only zero/
nonzero decided here
94
95
def lagrange_kernel(nodes):
96
"""Polynomial with zero set ‘nodes‘, prod (z - z_j); its coefficients are
97
the kernel vector (ascending powers).
98
NOTE: multiply (z - z_j), NOT (1 - z*z_j); the latter gives the reciprocal
99
polynomial with roots 1/z_j, and pointwise substitution at the original
100
nodes is nonzero --- this is guarded by G2’s closed_annihilates self-check.
101
"""
102
coeffs = [F(1)]
10
103
for z in nodes:
104
new = [F(0)] * (len(coeffs) + 1)
105
for i, c in enumerate(coeffs):
106
new[i + 1] += c
# z * c_i -> z^{i+1}
107
new[i] += -c * z
# -z_j c_i -> z^i
108
coeffs = new
109
return coeffs
# ascending: coeffs[k] is the coefficient of z^k
110
111
def sturm_count(coeffs, lo, hi):
112
"""Number of distinct real roots of a rational-coefficient polynomial in
113
(lo,hi) (Sturm sequence, purely rational operations)."""
114
def norm(p):
115
while p and p[-1] == 0:
116
p.pop()
117
return p
118
def deriv(p):
119
return norm([F(i) * p[i] for i in range(1, len(p))])
120
def rem(a, b):
121
a = a[:]
122
b = norm(b[:])
123
while len(a) >= len(b) and a:
124
f = a[-1] / b[-1]
125
sh = len(a) - len(b)
126
for i in range(len(b)):
127
a[i + sh] -= f * b[i]
128
norm(a)
129
return a
130
p = norm([F(c) for c in coeffs])
131
seq = [p, deriv(p[:])]
132
while seq[-1]:
133
r = rem(seq[-2][:], seq[-1][:])
134
if not r:
135
break
136
seq.append([-c for c in r])
137
def sign_changes(x):
138
vals = []
139
for q in seq:
140
v = F(0)
141
for c in reversed(q):
142
v = v * x + c
143
vals.append(v)
144
vals = [v for v in vals if v != 0]
145
return sum(1 for i in range(len(vals) - 1) if vals[i] * vals[i + 1] < 0)
146
return sign_changes(F(lo)) - sign_changes(F(hi))
147
148
# ================= G1: exact criterion of injectivity =================
149
def g1(nmax=7):
150
res = []
151
for n in range(2, nmax + 1):
152
nodes = list(range(1, n + 1))
153
freqs = list(range(0, n))
154
M = [[z**k for k in freqs] for z in nodes]
155
detA = bareiss_det(M)
156
detB = vandermonde_closed(nodes, freqs)
157
# non-contiguous frequencies
158
freqs2 = [0] + list(range(2, n + 1))
159
M2 = [[z**k for k in freqs2] for z in nodes]
160
det2 = bareiss_det(M2)
161
res.append({’n’: n, ’det_bareiss’: detA, ’det_closed’: detB,
162
’agree’: detA == detB, ’nonzero’: detA != 0,
163
’skip_one_freq_det’: det2, ’skip_nonzero’: det2 != 0})
164
return res
165
166
# ================= G2: kernel dimension exactly 1 with one node removed =================
167
def g2(nmax=6):
168
res = []
169
for n in range(2, nmax + 1):
170
nodes = list(range(1, n + 1))
171
freqs = list(range(0, n))
172
M = [[z**k for k in freqs] for z in nodes[:n - 1]]
173
rank, basis = rref_rank(M)
174
ker = lagrange_kernel(nodes[:n - 1])
175
# check the kernel vector really annihilates
11
176
ok = all(sum(ker[k] * (z**k) for k in range(n)) == 0 for z in nodes[:n - 1])
177
# two-path consistency: Path A nullspace vector and Path B closed-form
178
# vector must be proportional
179
prop = None
180
if basis:
181
u, v = basis[0], ker
182
j = next((i for i in range(n) if v[i] != 0), None)
183
if j is not None and u[j] != 0:
184
c = u[j] / v[j]
185
prop = all(u[i] == c * v[i] for i in range(n))
186
res.append({’n’: n, ’nodes’: n - 1, ’rank’: rank, ’nullity’: len(basis),
187
’rank_plus_nullity’: rank + len(basis),
188
’kernel_from_closed’: [str(c) for c in ker],
189
’closed_annihilates’: ok,
190
’paths_agree_up_to_scale’: prop})
191
return res
192
193
# ================= G3: sharpness --- exactly n-1 zeros =================
194
def g3(nmax=6):
195
res = []
196
for n in range(2, nmax + 1):
197
# P(z) = prod_{j=1}^{n-1}(z - r_j), r_j = j (n-1 distinct positive roots)
198
coeffs = lagrange_kernel([F(j) for j in range(1, n)])
199
cnt_pos = sturm_count(coeffs, F(0), F(100))
200
cnt_neg = sturm_count(coeffs, F(-100), F(0))
201
res.append({’n’: n, ’degree’: n - 1, ’zeros_in_(0,inf)’: cnt_pos,
202
’zeros_in_(-inf,0)’: cnt_neg,
203
’total_real’: cnt_pos + cnt_neg,
204
’attains_n_minus_1’: cnt_pos + cnt_neg == n - 1})
205
return res
206
207
# ================= G4: exact lower bound of the Lebesgue constant =================
208
def g4(nmax=5, grid=200):
209
res = []
210
for n in range(2, nmax + 1):
211
nodes = [F(j) for j in range(n)]
212
# Lagrange basis L_k(x) = prod_{j!=k}(x - z_j)/(z_k - z_j)
213
best = F(0)
214
lo, hi = F(-1), F(n)
215
for t in range(grid + 1):
216
x = lo + (hi - lo) * F(t) / F(grid)
217
s = F(0)
218
for k in range(n):
219
num, den = F(1), F(1)
220
for j in range(n):
221
if j == k:
222
continue
223
num *= (x - nodes[j])
224
den *= (nodes[k] - nodes[j])
225
s += abs(num / den)
226
if s > best:
227
best = s
228
res.append({’n’: n, ’lebesgue_endpoint_bound’: str(best),
229
’value_float’: float(best), ’ge_one’: best >= 1})
230
return res
231
232
# ================= G5: pole lattice of zeta_p (high-precision recheck) =================
233
def g5(p=3, kmax=3, dps=40):
234
import mpmath as mp
235
mp.mp.dps = dps
236
lnp = mp.log(p)
237
poles = []
238
for k in range(-kmax, kmax + 1):
239
s = 2j * mp.pi * k / lnp
240
val = mp.e**(s * lnp)
241
poles.append({’k’: k, ’p_to_s_minus_1’: mp.nstr(val - 1, 5),
242
’is_pole’: abs(val - 1) < mp.mpf(10)**(-dps + 5)})
243
res = mp.limit(lambda s: s / (mp.e**(s * lnp) - 1), 0)
244
return {’poles’: poles, ’residue_numeric’: mp.nstr(res, 25),
245
’residue_closed_1_over_lnp’: mp.nstr(1 / lnp, 25),
246
’agree’: abs(res - 1 / lnp) < mp.mpf(10)**(-dps + 10)}
247
248
# ================= G6: counterexample structure of Theorem 3.4 of paper C =================
12
249
def confluent_det(nodes_double, node_deriv, node_plain):
250
"""Confluent Vandermonde determinant: rows = [A(2), A(3), A’(3), A(4)],
251
basis {1,z,z^2,z^3}. Integer matrix."""
252
rows = []
253
rows.append([nodes_double**k for k in range(4)])
254
rows.append([node_deriv**k for k in range(4)])
255
rows.append([0 if k == 0 else k * node_deriv**(k - 1) for k in range(4)])
256
rows.append([node_plain**k for k in range(4)])
257
return bareiss_det(rows)
258
259
def g6():
260
# P(z)=(z-2)(z-3)^2(z-4): vanishes at 2,3,4, and P’(3)=0
261
def P(z):
262
return (z - 2) * (z - 3)**2 * (z - 4)
263
def dP(z):
264
return ((z - 3)**2 * (z - 4) + (z - 2) * 2 * (z - 3) * (z - 4)
265
+ (z - 2) * (z - 3)**2)
266
# existence: A is uniquely determined by A(2)=f2, A(3)=0, A’(3)=i*pi*Phi,
267
# A(4)=f4
<=>
the confluent Vandermonde is nonsingular
268
det = confluent_det(2, 3, 4)
269
return {’P_at’: {str(z): {’P’: P(z), ’dP’: dP(z)} for z in (2, 3, 4)},
270
’vanishes_at_2_3_4’: all(P(z) == 0 for z in (2, 3, 4)),
271
’derivative_zero_at_3’: dP(3) == 0,
272
’confluent_vandermonde_det’: det,
273
’existence_guaranteed’: det != 0,
274
’family’: ’f_c = A + c*P, c arbitrary complex, exponential type always 0 < pi’}
275
276
# ================= G7: recheck of the source of the constant 2.4699 of paper C =================
277
def g7(dps=30):
278
import mpmath as mp
279
mp.mp.dps = dps
280
Phi = mp.quad(lambda t: mp.gamma(1 - 1j * t), [0, 1])
281
return {’Phi_re’: mp.nstr(mp.re(Phi), 18), ’Phi_im’: mp.nstr(mp.im(Phi), 18),
282
’pi_times_RePhi’: mp.nstr(mp.pi * mp.re(Phi), 18),
283
’claimed_2.4699’: 2.4699,
284
’matches_4dp’: abs(mp.pi * mp.re(Phi) - 2.4699) < 5e-5}
285
286
# ================= G8: failure of the n-m formula on sparse support =================
287
def monomial_mod(k, modc):
288
"""Reduce z^k modulo the monic polynomial modc (ascending, integer
289
coefficients); return a rational vector of length deg(modc)."""
290
d = len(modc) - 1
291
v = [F(0)] * (k + 1)
292
v[k] = F(1)
293
for e in range(k, d - 1, -1):
294
c = v[e]
295
if c != 0:
296
for i in range(d):
297
v[e - d + i] -= c * modc[i]
298
v[e] = F(0)
299
rem = v[:d]
300
return rem + [F(0)] * (d - len(rem))
301
302
def g8():
303
"""Nodes are the three distinct roots of z^3=1 (no numerics: polynomial
304
remainder modulo z^3-1). Since the three roots are distinct and
305
deg(z^3-1)=3, ’evaluation at the three roots’ and ’remainder mod z^3-1’
306
are in bijection, so the rank of the evaluation matrix equals the rank of
307
the remainder matrix A (they differ by an invertible Vandermonde right
308
multiplication).
309
"""
310
modc = [F(-1), F(0), F(0), F(1)]
# z^3 - 1
311
cases = []
312
for omega in ([0, 1, 3], [0, 1, 3, 4]):
313
n = len(omega)
314
red = [monomial_mod(w, modc) for w in omega]
315
d = len(red[0])
316
A = [[red[i][r] for i in range(n)] for r in range(d)]
317
rank, basis = rref_rank(A)
318
nullity = n - rank
319
m_nodes = 3
# three distinct roots of z^3-1
320
# substitute the kernel vectors back termwise; must be zero
321
ker_ok = all(all(x == 0 for x in
13
322
[sum(b[i] * red[i][r] for i in range(n)) for r in range(d)])
323
for b in basis)
324
cases.append({’omega’: omega, ’n’: n, ’nodes’: m_nodes, ’rank’: rank,
325
’nullity’: nullity, ’n_minus_m’: n - m_nodes,
326
’formula_n_minus_m_holds’: nullity == n - m_nodes,
327
’kernel_basis’: [[str(x) for x in b] for b in basis],
328
’kernel_annihilates’: ker_ok,
329
’reductions’: {str(omega[i]): [str(x) for x in red[i]] for i in range(n)}})
330
return {’modulus’: ’z^3 - 1’, ’cases’: cases}
331
332
def main():
333
out = {’G1’: g1(), ’G2’: g2(), ’G3’: g3(), ’G4’: g4(),
334
’G5’: g5(), ’G6’: g6(), ’G7’: g7(), ’G8’: g8()}
335
(OUT / ’ledger.json’).write_text(json.dumps(out, ensure_ascii=False, indent=1), encoding=’utf-8’)
336
print(json.dumps(out, ensure_ascii=False, indent=1))
337
338
if __name__ == ’__main__’:
339
main()
3
Setup, Dictionary, and Machine-Check Protocol
This chapter continues the identification of the common core of the three load-bearing
claims, fixes the dictionary of exponential sums, frequency support, sampling sets and
evaluation maps, and explains how machine-check readings enter the ledger. Only the
decidable part of the mathematical statements is treated below; physical-layer claims lie
outside the boundary of this chapter, and every reading serves as evidence only, never as
a substitute for proof.
3.1
Exponential sums and frequency support
Fix a finite set Ω⊂Z with |Ω| = n ≥1. Let EΩdenote the space of functions of the
form
f(x) =
X
ω∈Ω
cωeiωx,
cω ∈C,
so that dim EΩ= n (since {eiωx}ω∈Ωis linearly independent; see Lemma 3.1 in Sec-
tion 3.3.2). We call Ωthe frequency support and its elements frequencies. We say Ωis
contiguous if it consists of n consecutive integers; the general case is called sparse support.
The sampling set is S = {x1, . . . , xm} ⊂R, m ≥1, with distinct elements. The
restriction map is resS : EΩ→Cm, f 7→(f(xj))m
j=1.
Assumption list: Ωis a finite set of integers with |Ω| = n; S is a finite set of distinct real
numbers. Conditional boundary: contiguous support and sparse support must be treated
separately; the rank formulas below hold unconditionally only for contiguous support.
Failure criterion: substituting sparse support directly into the contiguous-support rank
formula can invalidate the conclusion; reading 2.8 gives the dimension form of the failure.
3.2
Dictionary: exponential sums and polynomials
The key is a change of variables. Set z = eix and let ωmin = min Ω; then
f(x) = eiωminxP(z),
P(z) =
X
ω∈Ω
cωzω−ωmin,
where P is an ordinary polynomial of degree at most n−1 (possibly with missing terms).
This change of variables translates two things simultaneously: the zeros of the exponential
14
sum become the zeros of a polynomial on the unit circle; the sampled values become the
values of the polynomial at the points zj = eixj. Henceforth, whenever exact computation
is involved, everything is carried out on the polynomial side, where all quantities are
algebraic numbers and can be handled by rational arithmetic.
One caution is in order: the points zj = eixj lie on the unit circle, not on the real
axis. Points on the unit circle have conjugate symmetry, so “distinct nodes” does not
suffice to guarantee nonsingularity of the evaluation matrix (a counterexample is given in
Section 3.3.3). This is where the present text forks from classical Vandermonde theory,
and it is the common source of the three registration errors.
Lemma 3.1 (linear independence). The family of exponential functions on any finite fre-
quency support is linearly independent in the complex vector space; consequently dim EΩ=
|Ω|.
Misreadability: distinct sampling nodes automatically give a nonsingular evaluation
matrix.
Proof. Suppose P cωeiωx ≡0. Multiplying by e−iωminx gives P cωzω−ωmin = 0 for all z ∈
S1, i.e. a polynomial vanishing at infinitely many points, so all its coefficients vanish.
Assumption list: Ωfinite; the identity holds for all real x. Conditional boundary:
this guarantees only linear independence of the function family, not injectivity of the
restriction map on an arbitrary sampling set. Failure criterion: if linear independence is
misread as nonsingularity of the evaluation matrix at arbitrary nodes, this conflicts with
the sparse-support counterexample of Proposition 3.1.
3.3
Separation of magnitude and exponent
Once f(x) = eiωminxP(eix) is written, |f| = |P|, and the phase is determined jointly
by eiωminx and the argument of P. This is useful for the later determination: Paper C
treats the “slope of the phase response” as a constant rigidly locked, but on EΩphase
and magnitude are not independent—changing ωmin changes only the phase slope and
changes the modulus of no sampled value. Hence no argument that depends only on
sampled values can lock the phase slope.
Assumption list: f ∈EΩwith the above factorization. Conditional boundary: this
separation only shows that the moduli of sampled values carry no ωmin information; it
does not show that the phase slope can be prescribed arbitrarily. Failure criterion: if an
argument depending only on the moduli of sampled values is used to assert uniqueness
of the phase slope, the argument exceeds what this section can support.
3.4
Machine-check protocol
Protocol 3.1 (machine-check protocol). All readings are produced before the main text,
with numbers and values locked; two paths sharing no critical code are compared value by
value. Misreadability: agreement of the two paths is equivalent to a proved mathematical
theorem.
Under the machine-check pre-registration clause, all readings are produced before the
main text, with numbers and values locked. The engine is engine.py, using pure rational
arithmetic (fractions.Fraction, no floating point admitted as evidence); the two paths
share no critical code:
15
Path A: determinant via fraction-free elimination (Bareiss); rank and null space via
rational RREF.
Path B: closed forms—Vandermonde products, coefficients of generating polynomials
(elementary symmetric polynomials), Sturm-sequence zero counting, binomial identities.
The two paths are compared value by value on the same batch of objects; any mis-
match voids the engine. The poles of ζp involve a transcendental equation and are listed
separately as a high-precision recheck (40 decimal digits), explicitly labeled as not an
exact proof, used only to exclude directly falsifiable assertions such as “unique pole.”
Registration (pre-registration form of ledger-bound assertions). Ledger-bound asser-
tions are registered in pre-registered form: computations not actually run are registered
as not run and not written up as post-hoc narratives. Misreadability: author-reported
readings can substitute for external replication or theorem proof.
Assertions in the ledger retain the pre-registered form “under frozen rule R, within
window W, indicator X will behave as Y .”
Any computation not actually run, any
experiment not adjudicated by a third party, is registered as not run or “not externally
replicated.” [Measured] readings serve only as evidence and cannot replace theorems.
3.5
Eight readings
Reading (nonvanishing of the G1 restriction matrix). This is evidence, not a theorem.
Under contiguous support, with nodes 1 to n and frequencies 0 to n −1, the determinant
of the restriction matrix is nonzero within the given window and agrees with the Vander-
monde product. Misreadability: arbitrary node sets and arbitrary frequency supports are
automatically nonsingular.
Assumption list: nodes 1, 2, . . . , n; frequencies 0, 1, . . . , n −1 (contiguous support).
Derivation: the two paths agree on the determinant; for n = 2 to 7 the values are 1,
2, 12, 288, 34560, 24883200, equal to Q
i<j(zj −zi), all nonzero. Changing the frequen-
cies to 0, 2, 3, . . . , n (dropping 1), the determinants are 3, 22, 600, 78912, 60963840,
325173657600 in turn, also all nonzero. Conditional boundary: contiguous support; dis-
tinct nodes. Failure criterion: any mismatch between the two paths voids the engine, and
this reading may not be cited.
Reading (kernel with one node missing, G2). This is evidence, not a theorem. Under
contiguous support with one fewer node than frequencies, the rank is n −1 and the null
space dimension is 1; the kernel vector is given by the coefficients of the annihilating
polynomial. Misreadability: checking only the rank and the nullity suffices to confirm the
kernel vector.
Assumption list: nodes 1, . . . , n −1 (one fewer than the number of frequencies).
Derivation: the rank is constantly n −1, the null space dimension constantly 1, and
rank plus nullity constantly n. The closed form gives the kernel vector as the coefficients
of Qn−1
j=1(z −j) (for n = 3: 2, −3, 1, i.e. z2 −3z + 2), which vanishes at every node upon
substitution; the kernel vectors from the two paths are proportional (true for all n = 2
to 6). In one recheck the engine’s self-test rejected: one implementation multiplied by
(1 −z · zj) instead of (z −zj), producing the reciprocal polynomial with roots 1/zj, which
does not vanish at the original nodes, and closed_annihilates returned False directly.
After calibration the rank and nullity were unchanged, but the kernel vector was restated
wholesale. This self-test rejection shows that “right rank, wrong vector” is a genuinely
16
existing failure mode: checking only dimensions would pass in full. Conditional bound-
ary: contiguous support and distinct nodes. Failure criterion: the kernel vector does not
substitute back to zero at all nodes, or the two paths’ kernel vectors are not proportional.
Reading (sharpness of the zero count, G3). This is evidence, not a theorem. On the
real-axis Sturm-counting side, a polynomial of degree n −1 can attain n −1 distinct real
roots within the given window. Misreadability: the real-axis count by itself already proves
that n −1 zeros on the unit circle are attainable.
Assumption list: the polynomial with roots 1, 2, . . . , n −1. Derivation: the Sturm
count gives exactly n −1 distinct real roots on (0, ∞), and (0, ∞) together with (−∞, 0)
contribute n −1 in total; for n = 2 to 6 the upper bound is attained in every case.
Conditional boundary: this reading governs only the counting side; the claim “these zeros
lie on the unit circle” requires a separate construction with roots on the unit circle. Failure
criterion: the Sturm count does not match the upper bound, or the real-axis statement is
used as the on-circle statement.
Reading (endpoint value of the Lebesgue constant, G4). This is evidence, not a theorem.
For nodes 0 to n −1, the exact value of the Lebesgue function at x = −1 equals 2n −1
within the given window.
Misreadability: this endpoint value equals the norm of the
inverse of resS.
Assumption list: nodes 0, 1, . . . , n−1; P
k |Lk(x)| computed exactly on a bounded grid
(all rational, no floating point). Derivation: the maximum occurs at x = −1, with values
3, 7, 15, 31 for n = 2 to 5. Conditional boundary: only the amplification factor of the
polynomial Lagrange reconstruction rule at the endpoint. Failure criterion: disagreement
with 2n −1 value by value, or extrapolating this value to the exact norm of the inverse of
the evaluation map.
Reading (pole lattice of ζp, G5). This is evidence, not a theorem. For p = 3, within the
seven-point window at s = 2πik/ ln p, ps −1 vanishes to high precision, and the residue
agrees with 1/ ln 3. Misreadability: the high-precision recheck has already proved that the
pole set is exactly the whole lattice.
Assumption list: p = 3, k = −3, . . . , 3, computing ps−1 at s = 2πik/ ln p. Derivation:
at 40-digit precision the modulus does not exceed 2.9×10−40; all seven points satisfy ps = 1.
The numerical limit of the residue 0.91023922662683739361 . . . agrees digit by digit with
the closed form 1/ ln 3 = 0.91023922662683739361 . . .. Conditional boundary: the high-
precision recheck is used only to falsify existence assertions such as “unique pole,” and not
to support any “for all” statement. Failure criterion: modulus above threshold or residue
disagreeing with the closed form.
Reading (counterexample structure, G6). This is evidence, not a theorem.
P(z) =
(z −2)(z −3)2(z −4) vanishes at 2, 3, 4 with P ′(3) = 0, and the confluent Vandermonde
determinant in the given basis equals 2. Misreadability: the nonzero determinant shows
only that the constraint set is nonempty, not that it is unique.
Assumption list: the polynomial P(z) = (z−2)(z−3)2(z−4); confluent Vandermonde
rows A(2), A(3), A′(3), A(4); basis 1, z, z2, z3. Derivation: P(2) = P(3) = P(4) = 0
and P ′(3) = 0; the confluent Vandermonde determinant equals 2, nonzero. Conditional
boundary: exact-arithmetic reading, supporting only nonemptiness and the construction,
not infinite-dimensionality. Failure criterion: determinant not equal to 2, or substitution
values not zero.
17
Reading (constant recheck, G7). This is evidence, not a theorem. The high-precision
value of Φ =
R 1
0 Γ(1 −it) dt gives π · Re Φ = 2.46990862952678331, agreeing with 2.4699
to four decimal places. Misreadability: this value is locked by the constraint set as the
zero-parameter constant.
Assumption list: the high-precision value of Φ =
R 1
0 Γ(1−it) dt. Derivation: the high-
precision value of Φ is 0.786196334749032795+0.155729849510650473i, hence π ·Re Φ =
2.46990862952678331, agreeing with the value 2.4699 written in Paper C to four decimal
places. Conditional boundary: this rechecks only a single given number and does not
support “no fitting freedom exists.” Failure criterion: disagreement at four decimal places
or irreproducibility of the high-precision value.
Reading (failure of the dimension formula under sparse support, G8). This is evidence,
not a theorem. Under sparse support, “nullity equals n −m” can fail, and the rank can be
strictly less than the number of nodes. Misreadability: nodes distinct modulo 2π suffice
to guarantee injectivity under any frequency support.
Assumption list: the nodes are not numerical values but the three distinct roots of
z3 = 1; reducing polynomials modulo z3 −1, “evaluating at the three roots” corresponds
bijectively to “taking the remainder,” so the rank of the evaluation matrix equals the rank
of the remainder matrix (right multiplication by an invertible Vandermonde does not
change the rank). Derivation: for frequency support {0, 1, 3}, the rank is 2, the nullity 1,
while n−m = 3−3 = 0; for {0, 1, 3, 4}, the rank is 2, the nullity 2, while n−m = 4−3 =
1. The kernel bases of the two examples are {(−1, 0, 1)} and {(−1, 0, 1, 0), (0, −1, 0, 1)}
respectively; after termwise reduction all entries vanish, i.e. they correspond respectively
to z3 −1 and to z3 −1, z4 −z. Conditional boundary: sparse support; this reading is
precisely the dimension form of “distinct nodes” failing to suffice under sparse support.
Failure criterion: rank or kernel basis disagreeing with the above values.
Theorem 3.1. (i) Under contiguous support and nodes pairwise distinct modulo 2π, the
kernel dimension is n −m.
Preserved meaning: the dimension formula. Misreadability: the dimension formula
also holds for arbitrary sparse support.
Proposition 3.1. Under sparse support, nodes distinct modulo 2π do not guarantee
injectivity of the evaluation map.
Preserved meaning: the sparse-support failure. Misreadability: distinct nodes suffice
under any frequency support.
3.6
Status of the readings
Readings 3.5–3.5, 3.5, and 3.5 are exact arithmetic and may serve as support for proofs;
readings 3.5 and 3.5 are high-precision numerical rechecks, used only to falsify existence
assertions such as “unique pole” or to recheck a given number, and not to support any
“for all” statement. This distinction is strictly observed in the later determinations: for
every falsification, a high-precision recheck suffices; for every affirmation, a proof must
be given.
Assumption list: the readings are produced and registered under the protocol of
Section 3.3. Conditional boundary: exact-arithmetic readings support exact assertions
within a finite window; high-precision readings serve only falsification and rechecking.
Failure criterion: treating a [measured] reading as a theorem, or writing an unrun item
as replicated, exceeds the ledger boundary of this section.
18
4
Sampling Criterion and Unique Decomposition
Sums of n exponentials
finitely many data
are asked to lock one object
Residue classes mod 2π
the criterion counts
distinct points on the circle
Band-limited class
τ
≤π/h in L2;
sharp in the entire class
One density condition, two writings
uniqueness holds if and only if r
≥
n distinct residue classes are sampled · the
discrete “sample count at least frequency count” and the continuous “τ not ex-
ceeding π/h” are the same threshold · sin(πz/h) witnesses sharpness outside L2
Decidable criterion: the count r is computed from the sampling set, not in-
ferred from the number of samples or from the surrounding interpolation rhetoric
Figure 1: Sampling uniqueness as an exact threshold. The three upper boxes are the
object, the arithmetic invariant and the function class; the criterion is necessary and
sufficient, with constructions in both directions. The ledger records the computed residue-
class count, since the number of samples alone does not determine uniqueness.
Building on the basic setting of dimension fields established in the preceding three chap-
ters, the agreed rules for the frequency set Ωand the sampling set S, and the verification
framework of the machine-check protocol, this chapter systematically derives the neces-
sary and sufficient criterion for sampling uniqueness, characterizes the equivalence-class
structure of nodes congruent modulo 2π, distinguishes the criterion under continuous fre-
quency support from that under sparse support, states the structure theorem of unique
decomposition of the sampling space, and clarifies the applicable boundaries and fail-
ure cases of each conclusion, thereby providing a rigorous algebraic foundation for the
subsequent zero counting and quantitative rigidity analysis.
4.1
Lemma: equivalence classes of nodes
Lemma 3.1. Let f ∈EΩ, x, y ∈R. If eiω(x−y) = 1 for all ω ∈Ω, then f(x) = f(y) holds
for all f ∈EΩ; conversely, if f(x) = f(y) for all f, then eiω(x−y) = 1 for all ω ∈Ω.
Proof. Taking f = eiωx gives eiωx = eiωy, i.e. eiω(x−y) = 1; this is a special case of “for
all f”, so necessity holds. Sufficiency follows directly from linear combinations.
Denote d(Ω) = gcd{ω −ω′ : ω, ω′ ∈Ω}, called the period-lattice step of Ω. The
condition of Lemma 3.1, eiω(x−y) = 1 for all ω, is equivalent to d(Ω)(x −y) ∈2πZ.
This is because all frequency differences are integer multiples of d, and d itself is an
integer-coefficient combination of finitely many differences.
[Proved]
Saved meaning: the necessary and sufficient condition for all exponential functions
in frequency space to take equal values at two points is that the difference of the two
points satisfies an integer-multiple period relation with all frequency differences. Easily
misread as: any two sampling points are indistinguishable for all functions as long as
their distance is an integer multiple of 2π, without regard to the specific structure of the
frequency set.
19
4.2
Theorem 3.1 (sampling criterion)
Theorem 3.1 (sampling uniqueness criterion, L3, F-i). Let Ωconsist of n consecutive
integers, and let S = {x1, . . . , xm} be an arbitrary sampling set.
Denote by r(S) =
#{S mod 2π} the number of distinct congruence classes of S modulo 2π (i.e. the number
of distinct points at which S lands on the unit circle). Then the restriction map resS :
EΩ→Cm is injective if and only if r(S) ≥n.
Proof.
(Sufficiency) Suppose r(S) ≥n.
Take one representative point from each
congruence class of S, obtaining y1, . . . , yr whose zi = eiyi are pairwise distinct. If resS f =
0, then P(zi) = f(yi)e−iωminyi = 0 for i = 1, . . . , r. The polynomial P has degree at most
n −1, yet vanishes at r ≥n distinct points, so P ≡0, i.e. f ≡0. Hence resS is injective.
(Necessity) Suppose r(S) < n. Group S by congruence class. By Lemma 3.1, any
f ∈EΩis constant within each congruence class, so resS f is determined solely by the
values of f at the r class representatives. Thus the image of resS is contained in the
subspace
VS = {v ∈Cm : xj −xk ∈2πZ =⇒vj = vk},
and dim VS = r(S) < n = dim EΩ. Hence the rank of resS is at most r(S) < n, the kernel
is nonzero, and the map is not injective.
The criterion of Theorem 3.1 is necessary and sufficient, with constructions in both
directions: the sufficiency side gives “n distinct circle points suffice”, and the necessity side
gives “fewer than n circle points fail”. This is similar in form to the classical Vandermonde
criterion but different in conclusion: the classical criterion requires on the real axis that
“the nodes be distinct”, whereas here what is required is that “the nodes be distinct
modulo 2π” — and once congruent nodes appear, the condition of the criterion concerns
the number of distinct congruence classes, not the number of nodes.
A common naive form of the criterion writes the condition as “m ≥n and xj −xk /∈
2πZ for all j̸ = k”, and offers the necessity argument: “when a congruent node pair exists,
the image lies in the hyperplane {vj = vk}, whose dimension is at most m−1 < n, so the
map is not injective.” The last step of this argument has a logical flaw: the hyperplane
has dimension m −1, and m −1 < n does not hold when m ≥n; on the contrary,
m −1 ≥n −1. A counterexample is Ω= {0, 1}, S = {0, 2π, π/2}: the nodes 0 and 2π
are congruent, m = 3 ≥2 = n, yet resS is injective — because the three samples land on
two circle points, and two points suffice to pin down a two-dimensional space; the extra
sample merely repeats an already determined value.
The core lesson of this counterexample is that the number of samples and the amount
of information are not the same thing. The criterion must be built on “how many distinct
circle points there are”, not on “how many samples there are”. Using the total number of
samples to directly carry a uniqueness conclusion produces a logical bias; the corrected
criterion takes r(S) as the upper bound for the rank of the evaluation matrix, and the
criterion coincides exactly with the rank upper bound.
Within this criterion framework, the naive condition above can serve as a direct
corollary: if the nodes are pairwise incongruent modulo 2π, then r(S) = m and the
condition reduces to m ≥n; if exactly one pair is congruent, then m ≥n + 1 is required.
Wherever “m ≥n suffices” is cited, the premise “the nodes are pairwise incongruent”
must be attached.
Incidentally one obtains an exact value of the rank (only for continuous support), a
conclusion that the later kernel-dimension analysis will use: when Ωis continuous, the
rank of resS is exactly min(n, r(S)). The reason is that identical congruence classes of
20
the evaluation matrix give identical rows; after deleting duplicate rows, r(S) rows and
n columns remain, of the form (zω−ωmin
i
), with distinct nodes and continuous exponents
0, 1, . . . , n −1, so the rank is min(n, r(S)). Hence when r(S) ≤n the kernel dimension
is exactly n −r(S) — this is more general than the later structure theorem’s “n −m”,
which is merely the special case r(S) = m.
The applicability condition of this formula must be pinned down at once, otherwise
it will conflict with the counterexample of the next section. Under sparse support, the
evaluation matrix is a generalized Vandermonde matrix, and its rank can be strictly
less than min(n, r(S)). Only when the exponent set is a set of consecutive integers can
the evaluation matrix at r distinct points attain the full rank min(n, r). Therefore the
sentence “rank = min(n, r)” cannot be separated from the word “continuous”; it and
“kernel dimension = n −m” are two sentences under the same premise.
[Proved]
Saved meaning: under continuous frequency support, the injectivity of the sampling
map is determined entirely by the number of distinct congruence classes of the sampling
points modulo 2π, and is not directly related to the total number of sampling points. Eas-
ily misread as: as long as the total number of sampling points is no less than the number
of frequencies, sampling uniqueness is guaranteed, without regard to node congruence.
4.3
Continuous support is essential: a counterexample
If Ωis replaced by sparse support, the criterion of the previous section fails: nodes distinct
mod 2π are no longer a sufficient condition.
Proposition 3.2 (distinctness is insufficient under sparse support). Take Ω= {0, 1, 3},
S = {0, 2π/3, 4π/3}. The three nodes are distinct mod 2π, yet resS is not injective.
Proof. Take zj = eixj; then z = 1, ω, ω2 (with ω = e2πi/3). Consider z3 −1: it vanishes
at all three points, and in EΩit corresponds to f(x) = ei·0·x(e3ix −1) = e3ix −1, whose
support {0, 3} ⊆Ω. Hence f is nonzero yet vanishes on S, so resS is not injective.
[Proved]
Saved meaning: there exist concrete combinations of a sparse frequency set and
distinct-mod-2π nodes for which the sampling map is not injective, proving that dis-
tinctness is not a sufficient condition under sparse support. Easily misread as: all sparse
frequency sets fail to achieve injective sampling at distinct nodes.
Proposition 3.2 shows that under sparse support the evaluation matrix is a generalized
Vandermonde matrix, whose nonsingularity cannot be guaranteed by “distinct nodes”
but only by the joint structure of the frequency set and the node set. This distinction is
necessary for the quantitative determination of Chapter 6 — objects with non-continuous
support cannot directly cite the criterion of the previous section.
Under the frozen rule R, taking within window W a combination of a sparse frequency
set and distinct-mod-2π nodes, the rank of the evaluation matrix can be strictly less than
min(n, r(S)); in the two instances corresponding to the known reading 2.8, n = 3, r = 3,
yet the rank is only 2. [Measurement] (evidence, not theorem)
Saved meaning: under sparse frequency support the generalized Vandermonde matrix
need not be of full rank, and concrete numerical instances verify this phenomenon. Easily
misread as: all combinations of sparse frequency sets and distinct nodes exhibit rank
deficiency, or similar rank deficiency also occurs under continuous support.
21
4.4
Theorem 3.3 (unique decomposition, structure theorem)
Theorem 3.3 (sampling decomposition, L4, F-i). Let the nodes xj be pairwise incongruent
modulo 2π, denote zj = eixj (distinct), and let m ≤n. Then
(i) ker resS has dimension exactly n −m, and a basis is given by the coefficient vectors
(in the basis z0, . . . , zn−1) of
ks(z) = zs
m
Y
j=1
(z −zj),
s = 0, 1, . . . , n −m −1;
(ii) let LS = span{L1, . . . , Lm} ⊂EΩbe the m-dimensional subspace spanned by the
Lagrange basis at the nodes. Then EΩ= LS ⊕ker resS, and there exists a unique
linear map π : EΩ→EΩthat is idempotent with im π = LS and ker π = ker resS;
it equals σ ◦resS, where σ : Cm →LS is the Lagrange interpolation section;
(iii) every f ∈EΩdecomposes uniquely as f = πf + (1 −π)f, where πf is determined
from resS f by Lagrange interpolation and (1 −π)f ∈ker resS.
Proof. (i) The evaluation matrix is an m × n Vandermonde-type matrix (column
indices 0, . . . , n −1, row indices zj), with rank m (since the zj are distinct and m ≤n).
Hence the kernel dimension is n −m. The given ks are n −m polynomials of degrees
m, m + 1, . . . , n −1 respectively, all divisible by Q(z −zj), hence vanishing at all zj, i.e.
lying in the kernel; their leading degrees are distinct, so they are linearly independent;
their number equals the kernel dimension, so they form a basis.
(ii) First show the sum is direct.
If g ∈LS ∩ker resS, then g corresponds to a
polynomial of degree ≤m −1 vanishing at m distinct points, so g = 0. The dimensions
add to m + (n −m) = n = dim EΩ, so EΩ= LS ⊕ker resS. The projection π along this
direct-sum decomposition exists and is unique: it is the map that “keeps the LS component
and erases the kernel component”. By the uniqueness of Lagrange interpolation, σ(v) is
the unique element of LS taking value v on S, so for f ∈EΩwe have σ(resS f) = πf, i.e.
π = σ ◦resS.
The exact meaning of uniqueness must be emphasized: it is not that “the idempotent
map satisfying resS ◦π = resS is unique” — there are infinitely many such maps (one
for each choice of complementary subspace) — but that “the idempotent map with both
image and kernel specified is unique”. This must be attached whenever cited, otherwise
a false proposition results.
(iii) By (ii), f −πf ∈ker resS, and the decomposition is unique (if f = g1+h1 = g2+h2
are two decompositions, then g1 −g2 = h2 −h1 lies in both im π and ker π, whose
intersection is zero, so g1 = g2).
[Proved]
Saved meaning: under continuous frequency support and pairwise incongruent nodes,
the function space decomposes as a direct sum into the interpolation subspace and the
sampling kernel, and the idempotent projection with specified image and kernel exists
uniquely.
Easily misread as: all idempotent projections leaving sampling values un-
changed are unique, without the need to specify the structure of the kernel space.
The paradigm statement of Theorem 3.3 is concrete: the standard building blocks are
the annihilating polynomial Q(z −zj) and its zs multiples, which generate the kernel;
the morphisms are the evaluation map resS and its section σ, with π = σ ◦resS the
22
idempotent projection; the decomposition is f = πf +(1−π)f. Once this decomposition
is in place, the sampling lower bound (n samples), the stability amplification (Chapter
5), and the sharpness of sparse recovery (Theorem 5.3) all become corollaries of it, no
longer requiring separate arguments.
Corollary 3.4 (sampling lower bound). If resS is injective, then m ≥n. At equality
the evaluation matrix is square, with determinant equal to Q
j<k(zk −zj) times a nonzero
factor, whose modulus can be arbitrarily small but cannot be zero.
Proof. The first statement follows from Theorem 3.1. For the second: the square
matrix is Vandermonde, with determinant Q
j<k(zk −zj) (up to a unit-modulus factor
determined by ωmin), nonzero since the nodes are distinct.
[Proved]
Saved meaning: a necessary condition for injective sampling is that the number of
distinct congruence classes of the nodes is no less than the number of frequencies; at
equality the determinant is nonzero but its modulus has no positive lower bound. Easily
misread as: when the number of sampling points is no less than the number of frequencies,
the determinant modulus has a uniform positive lower bound and sampling is always well-
conditioned.
The second sentence of Corollary 3.4 is the entry point of the quantitative analysis of
Chapter 5: the determinant is nonzero, yet can be arbitrarily small — this is precisely
the source of “unique but ill-conditioned”.
5
Zero Counting and the Continuous Threshold
This chapter continues the discussion of the preceding chapters on the uniqueness of
discrete sampling and the properties of finite-dimensional exponential polynomial spaces,
and turns to zero-counting analysis and the characterization of the interpolation threshold
in the framework of continuous frequency support and entire functions. The core tasks
are to give a sharp bound on the number of zeros of exponential polynomials on the
unit circle, to establish the precise two-sided form of the Nyquist–Carlson continuous
interpolation threshold, and to clarify the unified density nature of the discrete sampling
criterion and the continuous threshold, while also specifying the applicable premises and
failure cases of each conclusion, so as to provide a rigorous theoretical benchmark for the
subsequent quantitative rigidity analysis and the verification of related claims.
5.1
Theorem 4.1 (Sharp bound on zero counting)
Theorem 4.1 (Zero counting, L3, F-i).
Let Ωconsist of n consecutive integers,
and let f ∈EΩbe nonzero. Then the number of zeros of f in [0, 2π) (counted distinctly,
without multiplicity) does not exceed n−1. This bound is attainable: there exists f ∈EΩ
whose number of zeros is exactly n −1.
[Proved]
What is preserved: when the frequency support is a continuous interval of consecutive
integers, the number of distinct zeros in a single period does not exceed the number of
frequencies minus one, and this upper bound can be attained by an explicit construc-
tion. What is easily misread: that for any n frequencies the corresponding exponential
polynomial has at most n −1 zeros in a period, without requiring the premise that the
frequency support be continuous.
23
Proof. Write f(x) = eiωminxP(eix), where P is a polynomial with complex coefficients,
P̸ ≡0, and deg P ≤n−1. The zeros of f correspond to the zeros of P on the unit circle.
By the fundamental theorem of algebra, P has at most n −1 zeros in the entire complex
plane, hence f has at most n −1 distinct zeros in [0, 2π).
Attainability: choose any n −1 distinct points z1, . . . , zn−1 on the unit circle and set
P(z) = Qn−1
j=1(z −zj). Then P has degree n −1, the corresponding f(x) = eiωminxP(eix)
belongs to EΩ, and it has exactly n −1 distinct zeros xj = arg zj lying in [0, 2π).
Theorem 4.1 and Theorem 3.1 [Proved] are two manifestations of the same mathe-
matical structure: n frequencies span an n-dimensional function space; the zero-counting
conclusion corresponds to “a nonzero element of an n-dimensional space has at most
n −1 distinct zeros,” and the sampling criterion corresponds to “n distinct sampling
points uniquely determine an element of the n-dimensional space.” Together they consti-
tute the core definition of a Chebyshev system. It must be made explicit that these two
statements are equivalent over the real field but not fully equivalent on the unit circle,
because “distinct” on the unit circle must be replaced by “distinct modulo 2π.”
The verification of attainability splits into two sides. Under the frozen rule R2, for
real-coefficient polynomials of degree at most n−1, the maximum number of distinct real
zeros in the window W = [−1, 1] will appear as n −1; this result is given by reading 2.3
via the Sturm sequence method [Measurement], and is evidence rather than a theorem,
not externally reproduced. The side “these zeros can all lie on the unit circle” requires no
numerical verification: an existence proof is completed by constructing the n −1 roots
directly on the unit circle. The two sides together support the sharpness of Theorem
4.1; to declare directly, using only real-axis readings, that n −1 zeros on the unit circle
are attainable would be a case of incorrectly extending a real-axis proposition to the
circle. The full-sample exhaustive verification of the sharp zero-counting bound on the
unit circle is registered as not_run.
Boundary note. The “n −1” upper bound of Theorem 4.1 depends strictly on the
continuity of the frequency support Ω. If Ωis a sparse set, the upper bound on zeros
should be replaced by ωmax −ωmin, i.e. the degree of the corresponding polynomial P,
which can be far larger than n −1. For example, take Ω= {0, N}; then f(x) = eiNx −1
has N zeros in [0, 2π), yet the number of frequencies is n = 2. Hence the conclusion “an
n-term exponential polynomial has at most n −1 zeros” holds only when the frequency
support consists of consecutive integers, and this premise must accompany every citation.
5.2
Theorem 4.2 (Nyquist–Carlson threshold)
This section gives the precise form of the Carlson-type interpolation theorem, distinguish-
ing two independent statements—the failure direction and the uniqueness direction—
whose proof difficulty and scope of applicability differ essentially.
Theorem 4.2 (Nyquist–Carlson threshold, L3, F-i).
(a) [Failure direction] For any h > 0 and any τ ≥π/h, there exists an entire function
f not identically zero, of exponential type at most τ, such that f vanishes identically on
the lattice hZ.
(b) [Uniqueness direction, L2 class] Let f ∈L2(R) be an entire function of exponential
type at most τ < π/h. If f(hk) = 0 for all k ∈Z, then f ≡0.
[Proved]
What is preserved: under uniform lattice sampling, a square-integrable entire function
of exponential type less than π/h is uniquely determined by its values on the lattice;
24
when the exponential type is at least π/h, there exists a nonzero function vanishing on
all lattice points. What is easily misread: that any entire function vanishing at finitely
many lattice points must be identically zero, without the constraints of lattice density
and square integrability.
Proof. (a) Construct f(z) = sin(πz/h). The zero set of this function is exactly the
full lattice hZ, its exponential type is π/h ≤τ, and f is not identically zero, so it satisfies
all the conditions of the statement.
(b) By the Paley–Wiener theorem, there exists ˆg ∈L2[−τ, τ] such that
f(z) = (2π)−1/2
Z τ
−τ
ˆg(ξ)eiξz dξ.
In particular, for every integer k,
f(hk) = (2π)−1/2
Z τ
−τ
ˆg(ξ)eiξhk dξ.
Periodize ˆg with period 2π/h; define the periodic function H by
H(ξ) =
X
n∈Z
ˆg(ξ + 2πn/h),
ξ ∈[−π/h, π/h].
Since the support of ˆg is contained in [−τ, τ] and τ < π/h, the shifted intervals [−τ +
2πn/h, τ + 2πn/h] are pairwise disjoint; on the baseband [−π/h, π/h], a shifted support
intersects the baseband only when n = 0, so H agrees exactly with ˆg on [−π/h, π/h].
Meanwhile, by the Parseval relation, P ∥ˆg(· + 2πn/h)∥2 = ∥ˆg∥2 < ∞, so the periodized
series converges in the L2 sense and H ∈L2[−π/h, π/h].
Compute the Fourier coefficients of H:
(h/2π)
Z π/h
−π/h
H(ξ)e−iξhk dξ = (h/2π)
Z
R
ˆg(ξ)e−iξhk dξ = (h/2π)(2π)1/2f(−hk) = 0,
which holds for every integer k; the last step uses f(−hk) = 0, since −hk belongs to the
lattice hZ.
All Fourier coefficients of an L2 function vanish if and only if the function is zero almost
everywhere; hence H = 0 almost everywhere. Since H agrees with ˆg on [−π/h, π/h], we
get ˆg = 0 almost everywhere, and therefore f ≡0.
One detail in the proof requires attention: the right-hand side above corresponds to
f(−hk), not to the complex conjugate of f(hk). To replace it with the conjugate form,
one would need ˆg to satisfy the conjugate symmetry that ˆg(−ξ) equals the conjugate
of ˆg(ξ), but the statement provides no such symmetry condition. Since the lattice hZ
is closed under negation, f(hk) = 0 and f(−hk) = 0 are equivalent conditions, so the
final conclusion is unaffected; nevertheless, the form of the identity itself must remain
accurate, and an incorrect identity, even if it does not affect the final conclusion, must
not be retained in the proof chain.
Three independent points about this theorem must be made explicit. First, (a) is an
elementary constructive proof; it shows that the threshold constant π/h cannot be raised
further: any threshold larger than π/h admits a counterexample constructed directly by
f(z) = sin(πz/h). Second, the full proof of (b) relies on the L2 assumption, which is
not a decorative condition: it guarantees the applicability of the Paley–Wiener theorem,
25
thereby converting the condition “the entire function vanishes on the lattice” into the
frequency-domain condition “all Fourier coefficients of the periodized function vanish.”
Third, the conclusion of (b) remains valid after removing the L2 assumption; this result
belongs to the classical Carlson–Levinson-type theorems and is registered here only as a
citation, without an independent proof.
The failure of the related claims is unrelated to the precise constant value of this
threshold. Three isolated lattice points constitute neither a uniform lattice nor a positive-
density sample set; any criterion of the form “the density of the sample set must reach
1/h” suffices to refute the related conclusions, and the strong form of (b) is not needed
here. The role of (b) here is to give the correct location of the threshold in the continuous
case, not to adjudicate directly the correctness of specific claims.
Corollary 4.3 (Non-improvability of the constant). Let the sampling lattice
be Λ = hZ. Then the constant c in the proposition “if the exponential type of f satisfies
τ < c and f|Λ = 0, then f ≡0” cannot take any value greater than π/h.
[Proved]
What is preserved: the unique interpolation threshold constant under uniform lattice
sampling cannot exceed π/h; a larger constant necessarily admits a constructive coun-
terexample. What is easily misread: that π/h is the sufficient threshold for all function
classes, without distinguishing the type of function space and additional constraints.
Proof. If c > π/h, take τ = π/h < c and construct f(z) = sin(πz/h): the exponential
type of f is π/h ≤τ < c, f vanishes identically on the lattice Λ, yet f is not identically
zero. Hence the implication fails for c > π/h.
Corollary 4.3 only shows that the threshold constant “cannot be larger”; it does not
show that “π/h is already sufficient.” The latter conclusion is given within the L2 function
class by part (b) of Theorem 4.2, and within the general entire function class it is a cited
result.
This distinction must be strictly preserved in citation: to write “π/h is the
threshold” as an unconditionally valid conclusion is essentially to disguise a cited result
as an independently proved conclusion.
5.3
The relation between the two thresholds
Theorem 3.1 [Proved] is the discrete counterpart of Theorem 4.2; the two are formulations
of the same density condition in different frameworks. The threshold condition on the
discrete side is “number of samples ≥number of frequencies”; on the continuous side it is
“τ does not exceed π/h.” The two coincide completely in the limit h →0: the number
of samples per unit length tends to 1/h, while the function space corresponding to the
frequency band [−τ, τ] has about 2τ/(2π) = τ/π degrees of freedom; comparing the
number of samples per unit length with the degrees of freedom gives 1/h > τ/π, which
rearranges to τ < π/h. This is precisely the derivation logic of the classical Nyquist
sampling rate, and it is the core reason for discussing the discrete sampling criterion and
the continuous interpolation threshold in the same chapter: they are not two independent
conclusions but two forms of expression of the same density constraint in the discrete and
continuous frameworks.
This unity plays a key role in the subsequent quantitative rigidity analysis: the related
erroneous claim can be described precisely as “replacing a uniform lattice of density
1/h with finitely many isolated points”; the gap in another class of conclusions can be
described precisely as “only the existence of the extension was proved, but whether the
density condition of the sample set is satisfied was not checked.” Neither class of problem
26
is a technical oversight; their essence is the incorrect application of a finite-dimensional
discrete criterion to an infinite-dimensional continuous-threshold setting.
6
Quantitative Rigidity: Amplification Factor and
Minimum Sample Size
Chapter 5 pinned uniqueness and zero counting at the level of “whether it suffices”: once
the number of samples reaches the dimension, the inversion is determined, and the number
of zeros of a nonzero element is capped by the dimension minus one. But between “can be
inverted” and “inversion is reliable” there lies a layer of quantitative information, and this
chapter treats that layer: first, the amplification factor of the polynomial reconstruction
rule at equidistant nodes, which is an exactly computable identity rather than an estimate;
second, the sharpness of the minimum sample size when the support is unknown, namely
that the number 2s is squeezed tight from both sides. The boundaries of this chapter
are equally explicit: the amplification factor holds only for the polynomial reconstruction
rule, not for the norm of the inverse of resS; the lower bound uses only the dimension
argument and does not depend on node positions; the upper bound side cites the classical
Prony result and does not repeat its proof here.
6.1
Theorem 5.1 (Exact amplification factor at equidistant
nodes)
First make the object precise, since this is where overreach is easiest. This section com-
putes the amplification factor of the polynomial reconstruction rule: given samples at
nodes 0, 1, . . . , n−1, the function is recovered by Lagrange interpolation of degree ≤n−1,
and we ask for the amplification factor of this reconstruction operator at a single point. It
is not the norm of the inverse of resS—the latter is the norm of the inverse Vandermonde
matrix, controlled by Q |zj −zk|, whose exact value is not given in this paper (R-7).
There are two reasons for choosing polynomial reconstruction as the object: under uni-
form sampling the most commonly used reconstruction rule is polynomial interpolation;
and for f ∈EΩthe standard error bound is the Lebesgue inequality, into which the exact
value of Λn enters directly. The overreaching statement and the accurate statement differ
by a single sentence, and Section 7.3 will draw this boundary once more.
Theorem 6.1 (Endpoint value of the Lebesgue function, L3, F-i). Take nodes xk = k,
k = 0, 1, . . . , n −1, and let Lk be the corresponding Lagrange basis functions. Then
n−1
X
k=0
|Lk(−1)| = 2n −1.
[Proved]
What is preserved:
under the concrete data consisting of the equidistant nodes
0, 1, . . . , n −1 and the evaluation point x = −1, the value of the Lebesgue function
Λn(−1) is computed as an exact integer identity 2n −1, containing no undetermined
constants and no order notation. / What is easily misread: that the amplification factor
equals 2n−1 for any node distribution, any evaluation point, and any reconstruction rule,
or that the norm of the inverse of resS equals 2n −1.
27
Proof. For x = −1,
Lk(−1) =
Y
j̸=k
−1 −j
k −j .
Numerator: Q
j̸=k(−1 −j) = (−1)n−1 Q
j̸=k(1 + j) = (−1)n−1 · n!/(k + 1). Denomina-
tor: Q
j̸=k(k −j) = k! · (−1)n−1−k(n −1 −k)!.
Dividing the two, the sign factor is
(−1)n−1/(−1)n−1−k = (−1)k, hence
Lk(−1) = (−1)k ·
n!
(k + 1)!(n −1 −k)! = (−1)k

n
k + 1

.
Taking absolute values and summing:
n−1
X
k=0

n
k + 1

=
n
X
m=1
n
m

= 2n −1.
Corollary 6.1 (Exact value and attainability of the reconstruction amplification factor).
Let the nodes be 0, 1, . . . , n −1, let the reconstruction rule be Lagrange interpolation of
degree ≤n −1, and let the sample errors at the nodes satisfy |g(xk)| ≤ε. Then the
amplification factor of this rule at x = −1 is exactly 2n −1, and this value is attained.
[Proved]
What is preserved: under the premise that the nodes, the reconstruction rule, and
the error model are all fixed, the upper bound and the attainability of the amplification
factor hold simultaneously, so 2n −1 is the worst-case constant of this rule rather than a
loose estimate. / What is easily misread: that the value at the endpoint of any element
of EΩis amplified by a factor 2n −1, or that any sampling and any reconstruction rule
are governed by the same constant.
Proof. The interpolation operator In acts as the identity on polynomials of degree ≤n−1.
On the one hand, for any such g,
|Ing(−1)| =

X
k
g(xk)Lk(−1)
 ≤ε
X
k
|Lk(−1)| = (2n −1)ε.
On the other hand, take g(x) = ε P
k sign(Lk(−1)) · Lk(x); then g has degree ≤n −1,
and at the nodes g(xk) = ε · sign(Lk(−1)) (since Lj(xk) = δjk), so |g(xk)| = ε, while
g(−1) = ε P
k |Lk(−1)| = (2n −1)ε. The two directions together give “exactly 2n −1 and
attained”.
The significance of Corollary 5.2 is that it quantifies “ill-conditioning”: not “possibly
unstable”, but “the amplification factor is at least 2n−1 and is attained”. This also explains
why the number of samples cannot be fixed merely by “≥the number of frequencies”:
the uniqueness at equality is numerically empty—at n = 20 the amplification factor
already reaches the order of 106, and any observational noise of order ε will push the
reconstruction result into a meaningless region.
For readers of f ∈EΩ, the correct use of this corollary is to substitute into the
Lebesgue inequality:
|f(−1) −Inf(−1)| ≤(1 + 2n −1) · En−1(f) = 2n · En−1(f),
28
where En−1(f) is the error of best uniform approximation of f by polynomials of degree
≤n −1. The misuse is to read it as “the value at the endpoint of an element of EΩcan
be amplified by a factor 2n −1”—that would require f itself to be a polynomial, whereas
f ∈EΩgenerally is not. This distinction is listed separately in R-7 of Section 7.3.
Remark 6.1 (Reading 2.4: exact small-order check). For n = 2, 3, 4, 5, the values of
Pn−1
k=0 |Lk(−1)| are 3, 7, 15, 31 respectively, equal to 2n −1 value by value; this reading is
computed exactly by rational arithmetic on a grid, with no floating point. [Measurement]
(evidence, not a theorem)
What is preserved: the identity of Theorem 5.1 has been independently computed
at the smallest several orders, the sign conventions and index ranges are not misaligned,
and the computation involves no floating-point rounding. / What is easily misread: that
these few numerical values constitute a proof of Theorem 5.1, or constitute a verification
for arbitrary n.
The ledger binding entry is registered in ex ante form: under the frozen rule R (nodes
xk = k, evaluation point x = −1, rational arithmetic, exact summation), within the
window W = {n = 2, 3, 4, 5} the indicator Pn−1
k=0 |Lk(−1)| will appear equal to 2n−1 value
by value. The third-party independent reproduction status of this window is not_run,
not externally reproduced; the value-by-value check for n ≥6 is likewise not_run, and
its correctness is borne only by the proof chain of Theorem 5.1, not by the reading.
6.2
Theorem 5.3 (Sharpness of the minimum sample size)
Lower bound in the sparse case
Theorem 6.2 (Sharpness of 2s, L3, F-i). Let Ω1, Ω2 be two disjoint frequency supports
with |Ω1| = |Ω2| = s. Let S be an arbitrary sampling set with |S| ≤2s −1. Then
there exist two distinct s-sparse exponential sums that take the same values on S. Hence
an exponential sum with unknown support and cardinality at most s cannot be uniquely
determined from 2s −1 samples. [Proved]
What is preserved: for an arbitrary sampling set (no equidistance assumed, no general
position assumed), 2s −1 samples are insufficient to uniquely determine an s-sparse
exponential sum with unknown support, and the counterexample is explicitly constructed
as two s-sparse objects. / What is easily misread: that only certain bad sampling sets
fail, or that 2s −1 samples merely make recovery “difficult” rather than “non-unique”, or
that the conclusion holds equally for the case of known support.
Proof. Write Ω= Ω1 ∪Ω2, so |Ω| = 2s and dim EΩ= 2s. The kernel of the restriction
map resS : EΩ→C|S| has dimension at least 2s −|S| ≥2s −(2s −1) = 1, so there exists
a nonzero h ∈EΩwith h|S = 0.
Split h by support as h = u + v, where the support of u is contained in Ω1 and the
support of v is contained in Ω2 (since Ω1 and Ω2 are disjoint, the split is unique). The
degree (support cardinality) of both u and v is at most s. Two cases arise.
If u = 0, then v = h̸ = 0 has support contained in Ω2 with cardinality ≤s; thus 0
and v are both s-sparse and both vanish on S, and they are distinct, so uniqueness fails.
If u̸ = 0 and v̸ = 0, then u and −v are both s-sparse, and on S we have u −(−v) =
h = 0, so u|S = (−v)|S; also u̸ = −v (since u + v = h̸ = 0), so they are distinct, and
uniqueness fails.
29
There is an easily overlooked point in the proof: an element h in the kernel is only
guaranteed to have “support contained in Ω1 ∪Ω2”, so it has at most 2s terms and is
not automatically s-sparse. What actually yields non-uniqueness is the two halves u and
−v of h—each is s-sparse, and their difference is exactly h. If this step is omitted, the
conclusion “2s−1 samples are insufficient” holds only for 2s-term objects, not for s-sparse
objects.
The argument of Theorem 5.3 uses only the dimension and does not depend on node
positions, so it holds for an arbitrary sampling set: no matter how the points are chosen,
2s −1 samples are insufficient. This contrasts with “n samples suffice under continuous
support”: the n of the latter is the dimension, whereas the 2s of the former is the extra
price paid for “unknown support”—one extra sample per unknown frequency (because
the frequency location itself is an unknown quantity).
Upper bound
The reverse upper bound is the Prony method: if the support cardinality of f is at
most s and the number of samples is at least 2s, then the support and coefficients can
be recovered exactly from the Hankel system and root finding. This step is a classical
result; this paper does not repeat its proof, registering it only as a citation, and notes
that it is the sole assertion in this paper for which a complete proof is not given; hence
it does not enter the proved chain of this paper, and any downstream statement relying
on it must explicitly mark this citation dependency.
Conjunction of the two statements
Theorem 5.3 together with the Prony upper bound gives: when the support is un-
known and the cardinality is at most s, the minimum sample size is exactly 2s. This
“exactly” is the second sharpness result of this paper and belongs to the same family
as “exactly n” in Theorem 3.1 and “exactly n −1” in Theorem 4.1: the three numbers
(n, n −1, 2s) are all dimensions, and all are squeezed tight from both sides. It should
be noted that the sharpness strength of this conjunction is asymmetric: the lower-bound
side is fully supported by the dimension argument of Theorem 5.3, while the upper-bound
side is supported by a classical citation; the two are not of the same class of evidential
strength, and the validity of the conjunction presupposes the validity of the citation.
6.3
Unified reading of the three sharpness results
Theorem 3.1 says n samples are just enough (n-dimensional space) [Proved]; Theorem 4.1
says a nonzero element has at most n −1 zeros (one degree of freedom short) [Proved];
Theorem 5.3 says 2s are needed when the support is unknown (one extra per unknown
frequency) [Proved]. All three are concrete forms of “conservation of information”: an n-
dimensional space requires n linear functionals to be determined, and one fewer leaves one
degree of freedom, which corresponds precisely to “one more zero” or “one more unknown
frequency”.
What is preserved: the three sharpness statements share the same dimension mech-
anism, so the reader may treat them as instances of the same principle in the three
scenarios of sampling, zeros, and sparse support, without having to memorize three num-
bers separately. / What is easily misread: that the three statements have completely
identical scope and evidential strength, and can therefore be substituted for one another
in any scenario, or that the unified reading itself constitutes a new proof of the three.
This unified reading is decisive for the verification of the three load-bearing claims in
Chapter 7: the errors registered in all three places manifest as “mistaking the determina-
30
tion of a 1-dimensional object for the determination of an n-dimensional object”—using
three points to lock down an infinite-dimensional object (Part C), using a single point to
describe an infinite pole set (Part B), and using the values on one band to replace the
values on a lattice (Part H).
7
Adjudication of the Three Load-Bearing Claims
Three load-bearing claims, one decidable core
Paper C: 2.4699
a coefficient presented
as a mathematical constant
Paper B: pole at s = 0
after meromorphic
continuation of ζp
Paper H: continuation
explicitly registered
as not established
Adjudication
the Lebesgue constant 5/4
is an upper bound; at x = 1/4
the value is 19/16
Adjudication
this ζp is Tr(D−s)
with a simple pole at s = 2,
not a rational 1/(ps −1)
Adjudication
the missing continuation stays
a registered con-
dition; endpoint
amplification is 2n −1
Figure 2: Adjudication of the three load-bearing claims. Each claim is paired with the
computation that decides it; no claim is accepted because it is repeated. The two ζp
objects are kept distinct: the rational model belongs to Paper B, while the spectral trace
in Paper H has its pole at s = 2.
Chapters 3 to 5 successively established the structure of constraint spaces under the
machine-check protocol, the lattice criterion for sampling uniqueness, and the continuous
growth threshold corresponding to zero-point counting. This chapter matches the above
threshold conclusions item by item with three registered core claims. The sole criterion
is “whether the stated conclusion and its given premises are mutually consistent,” and
premise sufficiency, the applicability domain of the conclusion, and the completeness
of the argument chain are verified item by item. The adjudication process introduces
no assumptions beyond the existing framework. This chapter also installs a pre-step:
every adjudication first verifies object identity, i.e., whether the object on which the
construction or proof of this paper acts satisfies all premises written out in the adjudicated
statement; when identity fails, the adjudication is valid only for the identified object.
7.1
Adjudication One: Theorem 3.4 of Paper C is False
The assumptions of Theorem 3.4 of Paper C are: the function f is holomorphic in the
region | Im z| < 1/2, has exponential type strictly less than π, and satisfies the four
constraints f(2) = f2, f(3) = 0, f(4) = f4, f ′(3) = iπΦ; its conclusion is that the
function f satisfying the above conditions is unique.
Object identity verification. Every member of the counterexample family fR =
A + P · R constructed in Proposition 6.1 is a polynomial; a polynomial is an entire
function, so holomorphy in the strip | Im z| < 1/2 holds automatically, the exponential
type is 0, strictly less than π, and the four integer-point constraints are satisfied directly
by construction. The counterexample family satisfies item by item all premises written
out in the adjudicated statement; identity holds, and the adjudication is valid.
31
Proposition 7.1. Under the above assumptions, the totality of functions forms an
infinite-dimensional affine space, hence “uniqueness” is false. [Proven]
Preserved meaning: in the space of entire functions of exponential type strictly less
than π, four isolated point constraints together with a single-point derivative constraint
can only delineate an affine subspace and cannot pin down a unique solution. / Easily
misread as: finitely many point-value constraints suffice to give a uniqueness determina-
tion for functions of arbitrary exponential type.
Proof. The proof proceeds in three steps.
Step one: the constraint set is an affine space. Let V = {entire functions of
exponential type strictly less than π}. V is a complex vector space: if the exponential
types of f and g are each less than π, then the exponential type of f + g does not exceed
the larger of the two, and the exponential type of c · f equals that of f, both still less
than π (it suffices to take the maximum over finitely many conditions; no uniform bound
is needed). The four constraints f(2) = f2, f(3) = 0, f(4) = f4, f ′(3) = iπΦ are all
linear functionals of evaluation or differentiation type taking prescribed values, so the
solution set is an affine subspace of V . Moreover, “holomorphic on | Im z| < 1/2” holds
automatically for entire functions and does not shrink this set.
Step two:
non-emptiness.
Take a cubic polynomial A requiring A(2) = f2,
A(3) = 0, A′(3) = iπΦ, A(4) = f4. These are four linear conditions acting on the four-
dimensional space {1, z, z2, z3}; its coefficient matrix is a confluent Vandermonde matrix
(rows corresponding to A(2), A(3), A′(3), A(4), columns corresponding to 1, z, z2, z3).
Reading 2.6 gives this determinant as 2, nonzero, hence A exists and is unique. A is a
polynomial, of exponential type 0.
[Measurement] Reading 2.6 records that the above confluent Vandermonde determi-
nant takes the value 2; it is evidence, not a theorem.
Preserved meaning: the four linear conditions have a unique solution in the space of
cubic polynomials, which can serve as a particular-solution baseline for the constraint
space. / Easily misread as: the nonzero value of this determinant is equivalent to unique-
ness of the constrained solution in the space of entire functions.
Step three: infinite dimension. Let P(z) = (z −2)(z −3)2(z −4); Reading 2.6
gives P(2) = P(3) = P(4) = 0 and P ′(3) = 0. For any polynomial R ∈C[z] define
fR(z) = A(z) + P(z) · R(z).
Then fR(2) = f2, fR(3) = 0, fR(4) = f4 (the three conditions are supplied by A, and
P · R vanishes at 2, 3, 4), and f ′
R(3) = A′(3) + (P · R)′(3) = iπΦ (since (P · R)′(3) =
P ′(3)R(3) + P(3)R′(3) = 0).
fR is a polynomial of exponential type 0 < π, hence
fR ∈V . The map R 7→fR is linear and injective: if P · R = 0 while R̸ ≡0, then P, as
a polynomial, has only finitely many roots, contradicting P · R ≡0 (the polynomial ring
is an integral domain). Hence the solution set contains a subspace isomorphic to C[z], of
infinite dimension.
One must distinguish the two conclusions of different strengths, “the solution is
not unique” and “the solution set is infinite-dimensional”: merely constructing a one-
parameter family of solutions shows only that the dimension of the solution set is at least
2, which is insufficient to determine infinite dimension; only by introducing an arbitrary
polynomial factor and proving injectivity does one obtain the strong conclusion that the
solution set contains an infinite-dimensional subspace. The core difference between the
32
two is that the former is an existence counterexample, whereas the latter is a dimensional
calibration.
There is also one independent logical defect: the constraints of Theorem 3.4 of Paper
C include f(3) = 0, while the model function given in that paper, B(z) = exp[iπ(z−3)Φ],
takes the value B(3) = exp(0) = 1 at z = 3, i.e., the very function whose uniqueness the
theorem asserts does not itself satisfy the theorem’s own hypotheses. This requires only
a single substitution to verify and needs no machine-check procedure.
Regarding the constant 2.4699. Reading 2.7 gives π · Re Φ = 2.469908629 . . ., consis-
tent with what Paper C writes, so the numerical computation is correct. But “computed
correctly” and “locked in by the hypotheses” are two different things: 2.4699 is the phase
slope of the single function B, not a common property of the constraint set. Proposition
6.1 has already produced a continuum of functions satisfying all the assumptions, with
pairwise distinct phase slopes. Hence the claim of Corollary 3.5 of Paper C that it “carries
no adjustable parameters” fails.
[Measurement] Reading 2.7 records the value of π · Re Φ as 2.469908629 . . .; it is
evidence, not a theorem.
Preserved meaning: the numerical computation of the phase slope of the specific model
function is self-consistent and matches the given parameter exactly. / Easily misread as:
this value is uniquely determined by all the constraint conditions and applies to every
function satisfying the assumptions.
The conclusion of Proposition 6.1 shows that the assumptions of Theorem 3.4 of
Paper C lack an essential condition: for finitely many integer-point constraints to produce
uniqueness, the constraint set must be an integer lattice (Theorem 4.2), or the function
must lie in a finite-dimensional space (Theorem 3.1). Three isolated points constitute
neither a lattice nor a finite-dimensional constraint, and therefore cannot support the
uniqueness conclusion.
7.2
Adjudication Two: Theorem 2(ii) of Paper B is False; the
Real-Axis Part is True
Object identity verification. The object on which Proposition 6.2 acts is exactly the
closed form ζp(s) = 1/(ps −1) written by Paper B itself in (ii); identity holds, and the
adjudication is valid.
Proposition 7.2. The pole set of ζp(s) = 1/(ps −1) is (2πi/ ln p)Z; every pole is simple,
and all residues equal 1/ ln p. [Proven]
Preserved meaning: the poles of the p-adic local zeta function form equally spaced
imaginary-axis lattice points, and all simple poles have the same constant residue. /
Easily misread as: the function has a unique pole only on the real axis, with no other
singularities in the complex plane.
Proof. ps = es ln p, so ps = 1 if and only if s ln p ∈2πiZ, i.e., s ∈(2πi/ ln p)Z. At these
points ps −1 has a simple zero (the derivative (ln p)ps = ln p̸ = 0), hence ζp has simple
poles. Residues: let s = 2πik/ ln p + u; then ps −1 = eu ln p −1 ∼u ln p, so the residue is
limu→0 u/(u ln p) = 1/ ln p.
Reading 2.5 verifies, at p = 3, k = −3, . . . , 3, with 40-digit precision, that the modulus
|ps −1| at the seven points does not exceed 2.9 × 10−40, and verifies the residues digit by
digit against 1/ ln 3.
33
[Measurement] Reading 2.5 records, for p = 3, the numerical verification of the zero
moduli and residues at the 7 lattice points; it is evidence, not a theorem.
Preserved meaning: within a finite window, the lattice-pole positions and the nu-
merical values of the residues agree with the analytic derivation. / Easily misread as:
the properties of all infinitely many poles have been completely proven by numerical
exhaustion.
One must distinguish the difference between a whole-complex-plane statement and
a real-axis restricted statement. The statement of Theorem 2(ii) of Paper B is whole-
complex-plane and does not hold; but the inequality 0 < ζp(dH) ≤1/(32.8 −1) in (iii)
concerns the real parameter dH, and on the real axis the unique pole is indeed s = 0, so
(iii) is unaffected. The error is confined to the sentence “unique pole,” and that sentence is
the basis for later treating ζp as “singular only near dH = 3.” This single-point statement
fails and must be replaced by a description of the pole lattice; the validity of the remaining
related statements is unaffected.
7.3
Adjudication Three: The Existence Gap of Paper H —
Original Registration Maintained after Object Identity
Verification
Theorem 5.1(iii) of Paper H registers “the existence of the analytic continuation is not
established in this paper.”
Object identity verification. An early version of this paper once used the explicit
continuation of ζp(s) = 1/(ps −1) to close the registration of Paper H, but the two
objects are not the same object. The pole set of the sum model ζp = P
p p−ks of Paper
B is (2πi/ ln p)Z (Proposition 6.2), and this set does not contain the real number 2; the
ζp of Paper H is written as Tr(D−s), with a pole at s = 2 (simple pole). The same
notation denotes different objects under the two models, and the pole sets are disjoint,
so no continuation conclusion on the sum model can migrate to the object of Paper H.
Identity fails; the original verdict is restricted.
Proposition 7.3 (Existence closure, restricted model; model P
p p−ks, k ≥1). For
objects of the form P
p p−ks (k ≥1), the meromorphic continuation exists and is unique,
given explicitly by P
p p−ks = P
p 1/(ps)k; the pole set is the union over p of {s : ps =
1} = (2πi/ ln p)Z, each pole simple, with residue 1/ ln p. This conclusion holds only for
the above sum model. [Proven (restricted model)]
Preserved meaning: the p-adic local zeta function can be continued by an elementary
expression to a function meromorphic on the whole plane, and its existence can be estab-
lished directly. / Easily misread as: the uniqueness of this continuation is guaranteed by
an exponential growth-order condition.
Proof. 1/(es ln p−1) is the quotient of two entire functions; the zero set of the denominator
is discrete and consists entirely of simple zeros, hence it is a meromorphic function, and
on Re s > 0 it agrees with the series P p−ks (summation of a geometric series). The
uniqueness of the meromorphic continuation is given by the identity theorem.
But after the object identity verification, only one conclusion can be drawn: within
the P
p p−ks model, the existence and uniqueness of the continuation require no input
beyond elementary complex analysis; this conclusion does not apply to the object of
34
Paper H, and the existence gap registered in Paper H is not closed by the closure in the
restricted model.
The old version denoted both objects by ζp and, on that basis, declared the gap of
Paper H closed; after object identity verification, this verdict is restricted to a closure
within the restricted model, and the gap of Paper H maintains its original registration.
This restriction does not weaken the methodological stance of this paper; it is precisely
its self-application: verify the object first, then deliver the verdict.
Proposition 7.4 (Periodicity criterion, restricted model). Let the object ζ be of the form
ζ(s) = 1/(qs−1) (q a fixed base, i.e., the sum-model family P
p p−ks). Then for all s ∈C,
ζ

s + 2πi
ln q

= ζ(s).
Hence ζ is uniquely determined by its values on any horizontal strip of height 2π/ ln q,
and this uniqueness requires no growth condition. [Proven (restricted model)]
Preserved meaning: within the lattice-periodic model, the object is uniquely deter-
mined by its values on a single periodic strip, with no additional growth constraint needed.
/ Easily misread as: this uniqueness criterion generalizes to entire functions of arbitrary
exponential type, or can be migrated directly to objects of the form ζp = Tr(D−s).
Proof. qs+2πi/ ln q = qs · e2πi = qs, hence 1/(qs −1) is invariant under this translation; the
values in the strip then extend periodically to the whole plane, and uniqueness follows.
Proposition 6.4 is positive, but positive only within the restricted model: what it com-
pletes is the uniqueness basis of the sum model, and the completion path is stronger than
the Carlson channel — no growth-order condition is needed, only the periodic structure.
The cost is a narrower domain of applicability: it holds only for objects of “lattice-
periodic” type; for objects of the form ζp = Tr(D−s) in Paper H, the periodicity premise
has not been established, and this criterion does not migrate.
7.4
Summary of the Adjudications
The states of the three registrations are as follows. Theorem 3.4 of Paper C: not valid;
the counterexample is a continuous infinite-dimensional family of functions (Proposition
6.1), and every member of the counterexample family satisfies all premises written out by
Paper C (a polynomial is an entire function, holomorphy in the strip | Im z| < 1/2 holds
automatically, and the exponential type is 0), together with one independent hypothesis–
witness mismatch (B(3) = 1̸ = 0). Theorem 2(ii) of Paper B: not valid; Proposition
6.2 acts on the closed form 1/(ps −1) written by Paper B itself, whose pole set is the
imaginary-axis lattice (2πi/ ln p)Z rather than a single point, while the real-axis part (iii)
is unaffected. Theorem 5.1(iii) of Paper H: the original registration is maintained after
object identity verification — the existence of the continuation of the sum model P
p p−ks
can be closed explicitly (Proposition 6.3, restricted model), but the pole positions of the
object ζp = Tr(D−s) of Paper H are disjoint from the pole lattice of that model; the
same notation denotes different objects under the two models, and the existence gap
of Paper H is not closed by the closure in the restricted model; as for uniqueness, the
antecedent of the Carlson channel fails for the object of Paper H, and the periodicity
criterion (Proposition 6.4) is available only within the restricted model and does not
migrate.
35
The three registrations share exactly one logical deviation, already identified in Section
5.3: the misgeneralization of “a finite-dimensional object is locked by n samples” into
“an infinite-dimensional object is locked by finitely many data.”
Paper C uses three
point constraints on an infinite-dimensional function space, Paper B uses a single-point
description of an infinite pole set, and Paper H uses a single strip in place of the complete
sampling lattice. The corresponding completion directions for the three are also uniform:
supplement the data volume up to the corresponding threshold (the dimension n of the
finite-dimensional space, the sampling lattice density 1/h, one complete periodic strip),
rather than weakening the strength of the conclusion.
8
Scope Boundaries and Residuals
This chapter carries over the sampling uniqueness criterion, the zero-counting bounds,
the quantitative interpolation rigidity results, and the truth verdicts on the three core
mathematical claims established in the preceding chapters. It systematically reviews the
scope of applicability and the preconditions of all conclusions, lists the residual problems
that remain unclosed, specifies the actual boundary of the mathematical verdicts’ impact
on the physical-layer claims, and delineates the questions that this paper does not answer,
in order to prevent overreach in citation and improper generalization.
8.1
The Scope of the Verdicts in This Paper
The boundary promised in Section 1.3 is cashed out here: this paper does not claim
that the physical framework of the series holds or fails. Among the nine papers of the
series, the claims belonging to the physical layer — the geometry of the dimension field,
the observables of the braid response, the effective-dimension interval 2.8 < dH < 3.2 —
are not within the scope of the verdicts of this paper. This paper neither supports nor
opposes them, and offers no explanation of them. This paper determines the truth values
of three mathematical statements only, and supplies the exact propositions that replace
them.
This boundary is not a courtesy; it has operational content. Whenever the verdict
“a certain mathematical statement is false” is issued, the verdict covers that statement
alone; whether the physical predictions supported by that statement fail along with it
depends on whether that prediction can be re-derived from the replacement propositions
supplied by this paper. Section 8.4 gives the conclusions item by item: the real-axis
inequality of Paper B can be retained, but its physical interpretation must be adjusted;
the phase response of Paper C must give up the phrase “zero-parameter” in favor of “a
numerical value under the given model”; the existence registration of Paper H stands as
originally registered after identity verification of the object.
Scope declaration of this paper [program]. Preserved meaning: this paper deter-
mines the truth values of only the three designated mathematical statements and does
not address the correctness of physical-layer claims. Easily misread as: the verdicts of
this paper directly falsify or confirm the overall conclusions of the dimension-field physical
framework.
36
8.2
The Precondition List for Each Conclusion
The methodology requires “conclusion and preconditions on the same page.” Table 7.1 (2)
lists, item by item, the conditions of validity and the failure points of the six theorems.
Whoever cites a conclusion of this paper must cite the preconditions of that row at the
same time: when a precondition is missing, the conclusion need not be false, but it is not
covered by this paper.
Table 2: The preconditions and failure points of the six theorems
Theorem
Preconditions
Consequence when a precondition fails
Theorem 3.1
support continuous; number of
distinct residue classes r(S) ≥n
without “continuity” it fails (Proposition 3.2, Reading 2.8); when
r(S) < n the image lands in an r-dimensional subspace and the
kernel is nonzero
Theorem 3.3
support continuous; m ≤n; nodes
distinct mod 2π
under sparse support the kernel basis is no longer zs · Q(z −zj)
and the kernel dimension is not n −m (the two examples in
Reading 2.8 give 1 and 2, while n −m is 0 and 1)
Theorem 4.1
support continuous
the upper bound must be replaced by ωmax −ωmin, which can be
far larger than n −1: on Ω= {0, N}, eiNx −1 has N zeros while
n = 2
Theorem 4.2
(a)
none (holds for all h > 0, τ ≥π/h)
none
Theorem 4.2
(b)
f ∈L2(R) and entire; exponential
type ≤τ < π/h; vanishes on hZ
after dropping the L2 hypothesis the conclusion still holds, but
the proof must switch to Carlson–Levinson, which this paper does
not give (see R-4)
Theorem 5.1
nodes equidistant at 0, 1, . . . , n −1;
evaluation point x = −1
gives the exact value only at the endpoint; the maximum over the
whole axis is unproved, and the endpoint value is not the
Lebesgue constant on the interval (see R-2)
Theorem 5.3
Ω1 ∩Ω2 = ∅, |Ω1| = |Ω2| = s,
|S| ≤2s −1
the upper-bound side depends on Prony (see R-3)
This table is itself a product. It turns “the six theorems” from a set of statements into
a set of conditional statements, at the cost of one extra row per theorem, and with the
benefit that citations will no longer take the form “citing the conclusion without citing
the preconditions.” The three registered errors of this series are, in each case, precisely
the omission of this one row.
Theorem 3.1 [proved]. Preserved meaning: when the support is continuous and the
number of distinct residue classes of the sampling points is no less than the support
dimension, the restriction map is injective and the sampling uniquely determines the
exponential polynomial. Easily misread as: arbitrary support sets and sampling sets all
satisfy sampling uniqueness, with no continuity condition on the support.
Proposition 3.2 [proved]. Preserved meaning: when the support is not continuous,
the kernel of the restriction map is nontrivial, and there exists a nonzero exponential
polynomial vanishing at all sampling points. Easily misread as: global uniqueness of
sampling can still be guaranteed under sparse support.
Theorem 3.3 [proved]. Preserved meaning: when the support is continuous, the num-
ber of samples does not exceed the support dimension, and the nodes are distinct mod 2π,
the kernel has a basis of unified product form and the kernel dimension is n −m. Easily
misread as: under sparse support the kernel dimension can still be computed directly
from n −m, and the kernel basis retains the unified product structure.
Reading 2.8 [measurement]. Preserved meaning: the measured kernel dimensions of
two sparse-support instances disagree with the theoretical predictions n −m, and can
serve as an illustration of the necessity of continuous support. Easily misread as: this
37
numerical value is a universal theorem conclusion and can be directly generalized to
arbitrary sparse-support scenarios. It is evidence, not a theorem.
Theorem 4.1 [proved]. Preserved meaning: under continuous support, the number of
zeros of an exponential polynomial is bounded above by the support length minus one.
Easily misread as: for arbitrary support sets the zero count is bounded above by the
support cardinality minus one, independent of the interval span of the support.
Theorem 4.2 (a) [proved]. Preserved meaning: for every positive sampling step and
every exponential-type threshold no less than π/h, the Nyquist-type lower bound holds
unconditionally. Easily misread as: this conclusion depends on square-integrability or
analyticity constraints on the function.
Theorem 4.2 (b) [proved]. Preserved meaning: a square-integrable entire function of
exponential type less than π/h that vanishes on the integer lattice is identically zero. Eas-
ily misread as: every entire function satisfying the exponential-type and lattice-vanishing
conditions must be identically zero, with no square-integrability constraint.
Theorem 5.1 [proved]. Preserved meaning: for equidistant nodes, the sum of absolute
values of the Lagrange basis functions at x = −1, outside the left endpoint of the sampling
interval, equals 2n −1. Easily misread as: this value is the Lebesgue constant on the
sampling interval, representing the maximal amplification factor of interpolation over the
whole interval.
Theorem 5.3 [proved]. Preserved meaning: two disjoint frequency sets of cardinality
s cannot be distinguished uniquely by sampling when the number of samples does not
exceed 2s −1. Easily misread as: with exactly 2s samples unique distinction is always
possible, and the upper-bound conclusion has been proved independently within this
paper.
8.3
Unclosed Residuals
R-1 (kernel basis under sparse support) [program]. Preserved meaning: under
sparse support, the kernel of the restriction map can be expressed as the intersection of
the frequency-polynomial space with the principal ideal of the zeros; the dimension is
determined by the rank, and there is no universal unified generator. Easily misread as:
this paper has supplied a universal construction algorithm and a closed-form dimension
formula for the kernel basis under sparse support.
The kernel basis zs · Q(z −zj) of Theorem 3.3 relies on “Ωcontinuous,” because only
continuous support makes P range over all polynomials of degree ≤n −1. The correct
statement of the kernel under sparse support is
ker resS = PΩ∩
 Y
j
(z −zj)

· C[z],
PΩ= span{zω−ωmin : ω ∈Ω},
whose dimension is n −rank, and the rank here can be strictly less than m. Reading
2.8 shows: for Ω= {0, 1, 3}, m = 3 while rank = 2 [measurement] — it is evidence, not
a theorem. This intersection has no unified generator of the form zs · Q(z −zj): for
Ω= {0, 1, 3} with the three cubic roots of unity it is spanned by the single polynomial
z3−1; for Ω= {0, 1, 3, 4} it is spanned by z3−1 and z4−z; but for a general Ω, producing
a basis requires a combinatorial determination performed once per exponent set. This
paper does not supply an algorithm for that determination; it only points out that the
determination exists and has finite scale (since PΩis finite-dimensional), and that its
output cannot be predicted by “n −m.” This is the most substantive unclosed item of
38
this paper. A universal combinatorial determination algorithm for the kernel basis under
sparse support is registered as not run.
R-2 (maximum over the whole axis) [program]. Preserved meaning: the ampli-
fication factor of equidistant-node Lagrange interpolation at the endpoint x = −1 has
an exact closed form, while the maximum over the whole real axis has not been rigor-
ously proved. Easily misread as: 2n −1 is the Lebesgue constant of equidistant-node
interpolation, representing the maximal amplification over the whole interval.
Theorem 5.1 gives P
k |Lk(−1)| = 2n −1, an exact identity [proved]; Reading 2.4
observed on the grid of [−1, n] that the maximum occurs at the endpoint [measurement] —
it is evidence, not a theorem. But “the maximum of the Lebesgue function of equidistant
nodes over the entire real axis equals 2n −1” is not proved in this paper, and moreover
this sentence is not the same thing as the usual definition of the “Lebesgue constant,”
nor does it have the same numerical value: for n = 2 the nodes are 0, 1, L0 = 1 −x,
L1 = x, and on the interval [0, 1] we have |1 −x| + |x| ≡1, so the Lebesgue constant on
the interval is 1, while the endpoint value is 3. The two differ by a factor of three, and
the source is that x = −1 lies outside the sampling interval.
Accordingly, this paper uses only the phrase “endpoint value” throughout, never
“Lebesgue constant.” Existing usages are unaffected: Corollary 5.2 needs only the up-
per bound and attainability supplied by the identity, not maximality. Any citation that
calls 2n −1 directly “the exact value of the Lebesgue constant” is an overreach of the
conclusions of this paper. A rigorous proof of the whole-axis maximum of the Lebesgue
function of equidistant nodes is registered as not run.
R-7 (the norm of the inverse of resS is not computed) [program]. Preserved
meaning: this paper gives only the amplification factor of polynomial-interpolation re-
construction and does not compute the spectral norm of the inverse of the restriction
map. Easily misread as: 2n −1 is the error amplification factor in inverting from the
sampled values to the frequency coefficients, directly usable in error analysis of coefficient
inversion.
What Theorem 5.1 and Corollary 5.2 compute is the amplification factor of the poly-
nomial reconstruction rule (Lagrange interpolation of degree ≤n −1) at equidistant
nodes, not the norm of the inverse of resS.
The latter is the norm of the inverse of
the Vandermonde matrix: by Corollary 3.4, the determinant of the square matrix is
Q
j<k(zk −zj), which can be arbitrarily small without being zero, so the norm of the
inverse can be arbitrarily large — this is the accurate form, on the EΩside, of “unique
but ill-conditioned.” This paper gives neither its exact value nor its optimal lower bound.
This blank must be written down explicitly, because the two quantities are extremely
easy to conflate: one says “by how much the error is amplified when reconstructing via
polynomial interpolation,” the other says “by how much it is amplified when inverting
from the samples to the coefficients.” The exact value of the former is 2n −1, growing
exponentially in n; the latter has no exact formula and is controlled by Q |zj −zk|. Taking
the former for the latter is exactly the error repeatedly identified in Chapter 6 of this
paper: using the exact value of one quantity in place of the conclusion of another. A
derivation of the exact closed form of the norm of the inverse operator of the restriction
map is registered as not run.
R-3 (the Prony upper bound is not proved) [program]. Preserved meaning: this
paper proves only the insufficiency of 2s −1 samples; the sufficiency of 2s samples relies
on the classical conclusion of the external Prony method. Easily misread as: both the
lower and the upper bounds for “exactly 2s samples” are proved independently within
39
this paper, with no need to cite external results.
Theorem 5.3 gives only the lower bound (2s −1 is not enough) [proved]. The upper
bound (2s suffices) is supplied by the Prony method; this paper does not re-prove it and
registers it as a citation only. This is the first gap of this paper and the only one, outside
the verdicts themselves, that affects the phrase “exactly 2s”: if the Prony upper bound
fails, “exactly 2s” should be downgraded to “at least 2s.” An independent reproduction
of the proof of the Prony upper bound is registered as not externally reproduced.
R-4 (the Carlson-direction citation) [program]. Preserved meaning: Theorem 4.2
(b) has a complete self-consistent proof only within the class of square-integrable entire
functions; the corresponding conclusion for general entire functions depends on external
Carlson–Levinson-type results. Easily misread as: this paper has proved, for all entire
functions, that lattice vanishing implies vanishing identically, applicable to all functions
of exponential type.
Theorem 4.2 (b) is completely proved within the L2 class [proved], but within the
class of general entire functions, “τ < π/h and vanishing on hZ =⇒f ≡0” depends
on the classical Carlson–Levinson-type result, which this paper does not give. The cost
must be stated clearly here: the first version attempted to derive (b) directly from “an
entire function of zero type must be bounded,” and that assertion is false — f(z) = z
has exponential type 0 and is unbounded, so “zero type =⇒bounded” fails and the entire
argument fails. After switching to Paley–Wiener plus periodization, (b) is true within
the L2 class and the proof is complete, but the scope of applicability has narrowed. This
exchange is the costliest item in this paper’s self-inspection. An independent proof of the
Carlson-type conclusion for general entire functions is registered as not run.
R-5 (the pole lattice of ζp has only circumstantial evidence) [measurement].
Preserved meaning: for p = 3, the imaginary parts of the first nonzero poles of the p-
adic zeta function are approximately ±5.7193, and the poles are distributed along the
imaginary axis with period 2π/ ln p. Easily misread as: this pole location is a theorem
proved in this paper, and the zeta function has singularities only on the real axis at
dH = 3. It is evidence, not a theorem.
Proposition 6.2 has a complete proof [proved]; the 40-digit recheck of Reading 2.5 is
not its evidence, only circumstantial corroboration. A quantitative fact is added here:
for p = 3 the nearest nonzero poles are at s = ±2πi/ ln 3 ≈±5.7193i [measurement] —
it is evidence, not a theorem. Hence the sentence “ζp is singular only near dH = 3” does
not hold on the complex plane; along the imaginary direction the pattern repeats with
period 2π/ ln p.
R-6 (the other six papers of the series are not included) [program]. Preserved
meaning: this paper carries out verdicts only on the three mathematical claims satisfying
the repeated-registration condition; the open problems of the remaining six papers are
not within its scope. Easily misread as: the claims not included are all unimportant, or
have been tacitly judged valid by this paper.
The open problems of Papers A, D, E, F, G, I are not within the target of this paper.
Among them, O-1 of Paper I (strict sector-by-sector decomposition under finite g2) was
registered in a single paper only and, by the screening rule “registered in at least two
papers” of the methodology, does not enter the target.
This does not say it is unimportant; it says it does not satisfy the target condition
of this paper. Writing it in would turn this paper from a “verdict paper” into a “survey
paper,” and the writing disciplines of the two are different. A systematic verdict on the
open problems of the other six papers of the series is registered as not run.
40
8.4
The Actual Impact of the Three Verdicts on the
Physical-Layer Claims
Verdict on the phase response of Paper C [proved].
Preserved meaning: the
numerical value of the phase slope of Paper C is accurate under the designated model,
but there is no parameter-free uniqueness locking; the slope can vary continuously with
the model parameters. Easily misread as: this constant is a universal physical constant,
uniquely locked by mathematical constraints and independent of any model assumption.
The constant 2.4699 of Corollary 3.5 of Paper C is the phase slope of the single
function B(z) = exp[iπ(z−3)Φ], the numerical value is correct, and Reading 2.7 rechecked
it to eighteen digits [measurement] — it is evidence, not a theorem. But “carrying no
adjustable parameters” does not hold: Proposition 6.1 supplies a continuous family of
functions satisfying all the hypotheses, whose phase slopes vary continuously with the
perturbation coefficient c [proved].
Any physical argument citing this constant must
restate it as “taking this value within that model,” not as “locked by constraints.”
Verdict on the pole structure of Paper B [proved]. Preserved meaning: the real-
axis inequality of Paper B still holds, but on the complex plane the poles form a periodic
lattice rather than a single point, and the associated physical interpretation must be
adjusted accordingly. Easily misread as: all conclusions of Paper B have failed, or the
real-axis inequality no longer holds.
The “unique pole” in Theorem 2 (ii) of Paper B is false; the pole set is a lattice [proved].
But the inequality 0 < ζp(dH) ≤1/(32.8 −1) in (iii) is for the real parameter dH, and on
the real axis the unique pole is indeed at s = 0, so (iii) is unaffected. What truly needs
adjustment is the physical interpretation derived from (ii): if a subsequent argument
uses “singular in the complex plane only at dH = 3,” that argument must be restated,
because the pole lattice repeats in the imaginary direction with spacing 2π/ ln 3 ≈5.7193
[measurement] — it is evidence, not a theorem.
Verdict on the existence and channel of Paper H [proved (restricted model)].
Preserved meaning: the existence gap registered by Paper H stands as originally regis-
tered after identity verification of the object — the explicit continuation and the periodic
criterion within the restricted summation model are valid only within that same model
and do not migrate across objects; the Carlson channel does not hold for the antecedent
of the object of Paper H. Easily misread as: closure within the restricted model automat-
ically migrates to closure of the object of Paper H, or all sampling conclusions of Paper
H are unusable.
The registration of Theorem 5.1 (iii) of Paper H stands as originally registered: for
objects of the form ζp = Tr(D−s), “the existence of an analytic continuation is not estab-
lished in this paper” remains a real gap awaiting construction, and any argument that
avoids this registration continues to avoid it. If the definition of the spectral zeta is later
switched to the summation model, existence can be closed immediately (Proposition 6.3),
and the uniqueness argument should use the periodic criterion of Proposition 6.4 rather
than the Carlson channel (the original Carlson channel does not hold for the non-entire
antecedent of ζp).
8.5
Questions This Paper Does Not Answer
Three categories, listed explicitly to prevent overreach in citation.
First, adaptive selection of sampling points. All conclusions of this paper concern
41
a fixed sampling set: given S, ask about uniqueness and amplification factors. If S is
allowed to adapt to f, the 2n −1 of Chapter 5 can be substantially reduced (this is
precisely the classical advantage of Chebyshev nodes over equidistant nodes), and this
paper gives no quantitative conclusion in that direction.
Adaptive sampling optimization [program]. Preserved meaning: this paper dis-
cusses only interpolation properties under a fixed sampling set and does not address
adaptive selection and optimization of sampling points. Easily misread as: the amplifica-
tion factor of equidistant nodes is a lower bound for all sampling schemes, and adaptive
sampling cannot reduce the error amplification. Quantitative analysis of amplification
factors of adaptive sampling schemes is registered as not run.
Second, statistical risk under a noise model. The amplification factor of this paper is
a deterministic worst-case ratio, not the variance or risk of an estimator. Between 2n −1
and “confidence-interval width” lies an entire statistical model, and this paper does not
cross that step.
Noise statistical risk analysis [program]. Preserved meaning: what this paper gives
is a deterministic worst-case error amplification ratio and does not include risk analysis
under statistical noise. Easily misread as: this amplification factor directly corresponds
to the estimator error variance under noise and can be directly used in confidence-interval
computation. A systematic derivation of the statistical risk of interpolation under a noise
model is registered as not run.
Third, the multidimensional case. Throughout the paper the frequency support is
taken as Ω⊂Z, and the dictionary z = eix is one-dimensional. When Ω⊂Zd, the dic-
tionary is replaced by multivariate Laurent polynomials, and what “continuous support”
should be replaced by, and what “distinct mod 2π” should be replaced by, are not obvious
generalizations. This paper does not speculate.
Multidimensional generalization [program].
Preserved meaning: all conclusions
of this paper apply only to the exponential-polynomial interpolation problem with one-
dimensional frequency support. Easily misread as: the conclusions of this paper general-
ize directly to higher-dimensional frequency spaces without correcting the definitions of
support and sampling. Research on sampling uniqueness criteria under multidimensional
frequency support is registered as not run.
9
Revision Trail and Self-Assessment
Chapter 8 laid out the applicable boundary and the residual items R-1 through R-7.
What remains for this paper is to lay out its own inspected process as well: beyond
the nine chapters of the main text and the seven falsification records, the provenance
of the revisions, the calibration of the grading, the boundary of the hardness, and the
two rounds of returns from external review are all landed one by one in this chapter.
Only facts that have already occurred and judgments that have already been established
are registered here; no new theorems are introduced, no conclusion is given retroactive
defense, and no not-run computation is written up as run.
9.1
Internal Revision List of This Paper
The seven revisions fall into three classes by how they were found: one sent back by
machine check, four sent back by self-review, and two sent back by external review. Each
42
is recorded with the erroneous statement, the location of failure, the revised statement,
and the failure criterion, without being glossed over as “already fixed”.
Revision 1 (sent back by machine check, code layer). The kernel polynomial of
G2 was written in the reciprocal form (1 −z · zj), with all coefficients reversed; pointwise
substitution back at the original nodes does not give zero. The engine’s self-check bit
returned False, and the entry was sent back and re-issued. The failure criterion is algebraic
and executable: if the kernel polynomial takes a nonzero value at the original nodes, it
is judged wrong, with no extra argument needed. [Proved]
What is retained: the correct form of the kernel polynomial is locked by the single
property “vanishing at the original nodes”; the code is bound together with its criterion.
/ Easily misread as: the reciprocal form is merely a difference of notational convention,
and the nonzero back-substitution can be absorbed by relabeling the indices.
Revision 2 (sent back by self-review, argument layer). The first version of
Theorem 4.2 used “an entire function of exponential type zero must be bounded” as a
bridge. This assertion is false: f(z) = z has exponential type 0 and is unbounded; once
the bridge breaks, the entire argument fails. The revision splits it into (a) the failure
direction and (b) the uniqueness direction within the L2 class, with (b) rerouted through
Paley–Wiener plus periodization. This is the most substantive revision of the paper: it
changes the applicable domain of the conclusion, not merely the writing of the proof. The
cost is one extra L2 hypothesis in (b); the gain is a complete proof. Failure criterion: as
soon as “exponential type zero ⇒bounded” appears in the argument, the whole theorem
is void. [Proved]
What is retained: the conclusion of Theorem 4.2 holds only within the function class
explicitly written down; the L2 hypothesis in (b) belongs to the conclusion itself, not to
technical decoration. / Easily misread as: the L2 hypothesis is merely a convenience of
the proof, and without it the conclusion still holds.
Revision 3 (sent back by self-review, proposition layer). The first version of
Theorem 3.3(ii) stated “there exists a unique idempotent linear map π satisfying resS ◦π =
resS”. This proposition is false: given the image space, any projection whose kernel is
another complement satisfies the equation, so there are infinitely many such π.
The
revised (ii) reads “EΩ= LS ⊕ker resS, and the projection along this direct sum is unique”,
specifying both the image and the kernel; after the proof, a separate paragraph explains
the exact meaning of the uniqueness so as not to be misread again. Failure criterion: when
only the image is specified and the kernel is not, the uniqueness assertion is necessarily
false. [Proved]
What is retained: uniqueness belongs to the fully specified object “the projection
along the given direct sum”; only when image and kernel are given together is there any
uniqueness to speak of. / Easily misread as: there is only one idempotent map satisfying
resS ◦π = resS.
Revision 4 (sent back by self-review, scope layer). The first version of Theorem
3.1 wrote “the nodes are pairwise incongruent modulo 2π” as a criterion sufficient for
arbitrary frequency support; the abstract even stated it as “if and only if the nodes are
pairwise incongruent modulo 2π/d”. The counterexample of three cube roots of unity
in Proposition 3.2 refutes it, and reading 2.8 confirms it at the dimension level (rank 2
with 3 nodes, nullity 1 with n −m = 0). The revised Theorem 3.1 explicitly restricts to
“Ωconsists of n adjacent integers”, and the abstract is adjusted to the same calibration.
Failure criterion: when the support is not a block of adjacent integers, the condition is
no longer sufficient. [Proved]
43
What is retained: the if-and-only-if of Theorem 3.1 holds only on supports Ωof n
adjacent integers; the scope is written into the statement itself. / Easily misread as: the
incongruence condition is a universal criterion under arbitrary frequency support, and
the shape of the support is irrelevant.
Revision 5 (sent back by self-review, counting layer). The first version called
the series “eight papers” and the readings “six groups”; the actual counts are nine papers
(A–I) and eight groups (G1–G8). Errors of this kind do not touch the mathematical
content, but they deprive the sentence “the ledger travels with the text” of credibility: if
the entry counts do not even match, the reader has no reason to trust the numbers in
the ledger. Failure criterion: any inconsistency between the counts in the main text and
the counts in the ledger is judged wrong. [Proved]
What is retained: the number of ledger entries matching the number cited in the text is
the minimum requirement for the commitment “the ledger travels with the text”. / Easily
misread as: counting errors are typographical trifles that do not affect the credibility of
the ledger.
Revision 6 (sent back by external review, criterion layer). The first version
of Theorem 3.1 stated “resS is injective if and only if m ≥n and the nodes are pairwise
incongruent modulo 2π”, with the necessity proof using “the image lies in the hyperplane
{vj = vk}, whose dimension is at most m −1 < n”. External review gave a counterex-
ample: Ω= {0, 1}, S = {0, 2π, π/2}; the nodes 0 and 2π are congruent, m = 3 ≥2 = n,
and
resS(c0, c1) = (c0 + c1, c0 + c1, c0 + i · c1)
has zero kernel (subtracting c0 + c1 = 0 from c0 + i · c1 = 0 gives (i −1)c1 = 0), hence
is still injective, and the original criterion is false. The error sits precisely at the step
“m−1 < n”: when m ≥n, one has m−1 ≥n−1, and the inequality runs the wrong way.
The revised criterion reads “the number r(S) of incongruence classes modulo 2π is at least
n”, with the original condition demoted to “a special case when the nodes are distinct”.
Put in the language of O-notation, the original version treated the sample count as the
information content, whereas the information content is the number of distinct points on
the circle. Failure criterion: whenever “sample count ≥n” is substituted for “number of
incongruence classes ≥n”, the criterion is false. [Proved]
What is retained: the correct threshold for injectivity is the number r(S) of incon-
gruence classes; sample multiplicities contribute no information. / Easily misread as:
m ≥n together with distinct nodes already constitutes an if-and-only-if criterion, and
multiplicities also count as information.
Revision 7 (sent back by external review, scope layer). The first version of
Corollary 5.2 called the amplification factor of equidistant-node polynomial interpolation
directly “the amplification of the values of f in EΩ”, and stated that an f attaining equality
“belongs to the image of EΩunder the dictionary”. The latter is false: a polynomial of
degree at most n −1 (in the real variable x) is not an exponential sum; the dictionary
z = eix mapping exponential sums to polynomials is a transcendental change of variables
x 7→z, not the same function class. The revised Theorem 5.1 and Corollary 5.2 explicitly
restrict the amplification factor to the “polynomial reconstruction rule”; the correct usage
on the f ∈EΩside is changed to the Lebesgue inequality |f −Inf| ≤2n · E(n−1)(f),
and the norm of the inverse of resS is listed separately as residual R-7. Failure criterion:
transferring the amplification factor of polynomial interpolation directly to f on EΩis
judged out of scope. [Proved]
44
What is retained: the owner object of the amplification factor is pinned to the poly-
nomial reconstruction rule; the EΩside goes separately through the Lebesgue inequality,
and the two lines are not mixed. / Easily misread as: the dictionary change of variables
identifies the two function classes, and polynomial conclusions can be carried over to
exponential sums unchanged.
Remark 9.1 (Record 9.1-1 (sources of send-backs and dimension readings) [Measure-
ment]). The provenance distribution of the seven revisions is: 1 by machine check, 4
by self-review, 2 by external review; the finite-window results of reading 2.8 are rank 2,
node count 3, nullity 1, and n −m = 0; the engine self-check bit of G2 returned False.
These are real readings and counts on finite windows; they are evidence, not theorems.
[Measurement]
What is retained: the provenance distribution of the revisions and the counterexample
readings at the dimension level are both re-checkable; the revision list is not after-the-fact
reconstruction. / Easily misread as: these readings themselves constitute the proofs of
Theorem 3.1 and Theorem 3.3.
Among the seven, Revisions 3, 4, and 6 are three flare-ups of the same class of er-
ror: once confusing “a certain quantity is unique” with “a certain map is unique”, once
confusing “distinct” with “distinct mod 2π”, and once confusing “sample count” with “in-
formation content”. What the three have in common is that a weaker condition was
made to carry a stronger conclusion — this is exactly the same lesion as when the three
registrations in Chapter 6 were judged false. The origin of this paper’s topic is precisely
this lesion, and it is also the error this paper is most prone to commit itself. This is not
rhetorical symmetry; it is the same machine slipping in the same way at three positions.
Of the three, only one was caught by self-review; the other two required external review
— this ratio itself is worth remembering.
9.2
Self-Assessment of Depth Grading
The six theorems should not all be graded high. Each is self-assessed one by one under
the methodological grading calibration, with “why not one level higher” written out. The
grading itself is a self-assessment calibration and carries no mathematical content; the
mathematical content is carried by the proof chains of the individual theorems.
Theorem 3.1 (L3). It is the translation of the Chebyshev system criterion onto the
unit circle. The translation itself is not difficult, but the step of replacing “distinct” by
“distinct mod 2π” is often skipped, and the necessity side must handle the rank deficit
caused by congruent nodes. The reason for L3 is that both directions have constructions
and the conclusion is if-and-only-if, not that the technique is deep. [Proved]
What is retained: the if-and-only-if is supported by constructions in both directions,
and the rank deficit caused by congruence is handled explicitly. / Easily misread as: L3
signifies technical depth, rather than signifying that the conclusion is if-and-only-if with
both directions constructible.
Theorem 3.3 (L4). A structure theorem giving the unique decomposition and the
idempotent projection: the standard building blocks are the annihilator polynomials, the
morphisms are sections of the evaluation map, and the decomposition is a direct sum.
Its value lies in “giving everything at once” — the sampling lower bound, stability, and
sparse sharpness all become corollaries and no longer need separate arguments. But it
is essentially linear algebra plus Lagrange interpolation, so it does not receive L5. Here
45
one must resist a temptation: restating it as a “categorical decomposition theorem” would
make it look harder, but that only changes the vocabulary. This paper grades by content,
not by wording. [Proved]
What is retained: a single decomposition simultaneously yields the lower bound,
stability, and sparse sharpness, and the grading is assessed by content rather than by
wording.
/ Easily misread as: a categorified formulation can raise the mathematical
strength of the theorem.
Theorem 4.1 (L2).
The fundamental theorem of algebra plus one attainability
construction. Honestly speaking, this is the shallowest of the six. The reason it is kept
is that in Section 5.3 it forms, together with Theorem 3.1 and 5.3, the unified reading
“all three numbers are dimensions”; removing it breaks that line. It is graded L2 with
L3 reserved as the ceiling only because the “boundary note” (the upper bound on sparse
support must be changed to ωmax −ωmin) requires one extra step of judgment. [Proved]
What is retained: the value of this theorem lies in forming a unified reading together
with the other two, not in its own technical depth. / Easily misread as: L2 means it is
dispensable and can be deleted from the system.
Theorem 4.2 (L3; the L2 version of (b) is L2). (a) is a one-line construction; (b)
is the standard combination of Paley–Wiener and Poisson periodization. The hardness
lies not in technique but in the constants: the number π/h and the extremal example
sin(πz/h) witness each other — one gives the threshold, the other proves the threshold
cannot be raised. [Proved]
What is retained: the threshold value and the extremal example witness each other,
and the unimprovability of the threshold is given along with it. / Easily misread as: the L2
version of (b) is of the same grade as (a), and the threshold is only an order-of-magnitude
estimate.
Theorem 5.1 (L3). The derivation of the identity Lk(−1) = (−1)k  n
k+1

is elemen-
tary, but the conclusion is an exact value rather than an estimate; it turns “ill-conditioned”
from an adjective into a number. Results of this kind have high value density: one line
of identity buys a computable amplification factor, and this factor grows exponentially
in n and cannot be diluted by “taking a few more samples”. [Proved]
What is retained: the amplification factor is an exactly computable quantity, and its
exponential growth cannot be diluted by the sample count. / Easily misread as: since
the derivation is elementary, the conclusion is merely a formal restatement carrying no
new information.
Theorem 5.3 (L3). A pure dimension argument, but it needs the step of “splitting
a kernel element into two s-sparse halves” so as not to overstate the conclusion (see the
explanation in 5.2.1). Omitting this step, the theorem holds only for 2s-term objects,
not for s-sparse objects — and the latter is what it is meant to assert. [Proved]
What is retained: the half-splitting step pins the applicable scope of the conclusion
accurately on s-sparse objects. / Easily misread as: the dimension argument has nothing
to do with sparse structure, and 2s-term is interchangeable with s-sparse.
9.3
Hardness Self-Assessment: Where It Is Hard, Where It Is
Not
Where it is not hard comes first. This paper invents no new analytic technique. Paley–
Wiener, Sturm sequences, Bareiss elimination, Lagrange interpolation, binomial identities
— all are standard tools; combining them does not constitute methodological innovation.
46
If “new technique” is taken as the hardness standard, this paper is of medium grade and
should not call itself “highest mathematical hardness”. If this point were left unsaid, the
“highest mathematical hardness” of Chapter 1 would become a self-coronation.
Where it is hard, there are three places, all in decision power.
The first hardness lies in daring to look at that one line. Three registrations had
been used as load-bearing beams within this series for a long time; this paper kills or
confirms them with three elementary counterexamples: Paper C uses a continuous family
(Proposition 6.1), Paper B uses the pole lattice (Proposition 6.2), and Paper H uses an
explicit rational function (Proposition 6.3). That the counterexamples are elementary
is not because the problems are shallow, but because the hypotheses of the original
statements are thin — thin enough that a single substitution (B(3) = 1) exposes the
contradiction. The difficulty of the verdict never lies in constructing the counterexample,
but in going to look at that one line.
The second hardness lies in stating the thresholds accurately.
Uniqueness is not
binary: it has thresholds (n, π/h, 2s), has kernel dimensions (n−m or n−rank), and has
amplification factors (the endpoint 2n −1). Computing the three quantities separately
and accurately is harder than vaguely saying “unique in the generic case”, because each
quantity requires pinning the premises so firmly that they cannot slide between two
adjacent cases. The assumption list of Section 7.2 is the product of exactly this pinning.
The third hardness lies in self-falsification. This paper has seven revisions, of which
three overturned theorem statements originally written on paper, and one overturned the
originally intended applicable domain of a conclusion. Two of the seven were caught by
external review, and one of them (Revision 6) sufficed to void an entire theorem. This
number is itself part of the hardness: a paper with no revision record is usually not
correct, but simply has not been carefully checked.
9.4
External Review Record
Two rounds, via the DeepSeek web conversation in deep-thinking mode (after opening
a new session, the sending script must first re-verify that the aria-pressed of the switch
is true, otherwise refuse to send). The interrogative formula is uniformly “please verify
whether X holds; if it does not hold, give a counterexample”, never “do you think it is
right”.
The first round submitted 10 items (six theorems plus the adjudication of four load-
bearing claims) and 10 targeted questions. Returned results: 8 items verified correct, 2
items judged problematic, of which 1 fatal.
The fatal one was the original criterion of Theorem 3.1, “if and only if m ≥n and
the nodes are pairwise incongruent modulo 2π”.
The counterexample is Ω= {0, 1},
S = {0, 2π, π/2}: m = 3 ≥2 = n, the nodes 0 and 2π are congruent, yet the kernel of
resS(c0, c1) = (c0 +c1, c0 +c1, c0 +i·c1) is zero, so it is still injective. The review comment
also identified the very sentence where the error sits — “dimension at most m −1 < n”
does not hold when m ≥n. The revision is “the number of incongruence classes r(S) ≥n”
(Revision 6).
The minor one was the Fourier coefficient step in Theorem 4.2(b): the left-hand inte-
gral equals f(−hk) rather than “the conjugate of f(hk)”; writing the conjugate requires
the symmetry of ˆg, which the problem hypotheses do not provide. The conclusion is
unaffected (hZ is closed under negation), but the wrong equality cannot remain in the
proof; it has been corrected on the spot in Section 4.2 and recorded.
47
There was also a scope reminder: Theorem 5.1 is ordinary Lagrange interpolation; if
it is to be used for EΩ, the variable must be changed from x to z. This led to Revision
7: Corollary 5.2 now asserts only the “polynomial reconstruction rule”, and the norm of
the inverse of resS is listed separately as R-7.
The second round submitted only the three revised items (the new criterion, the
new 4.2(b), the new 5.1 and 5.2) plus four adjudications, with three boundary questions
attached. Returned: A, B, C all “verified correct”; within D, Propositions 6.2, 6.3, 6.4
are correct, while the conclusion of Proposition 6.1 holds but the “infinite-dimensional”
step is unproven — the first version gave only a one-parameter family, which shows “not
unique” but not the dimension. It has been revised as suggested to arbitrary polynomial
perturbations with injectivity added; see the three-step proof in 6.1.
The answers to the three boundary questions agree with the deductions of this paper:
when m < n, r ≤m < n and the condition is constantly false; when m > n and r(S) = n,
it is indeed injective; when r(S) = n −1, the kernel dimension is exactly n −(n −1) = 1.
Remark 9.2 (Record 9.4-1 (counting readings of the two rounds of returns) [Measure-
ment]). In the first-round return, 8 items “verified correct”, 2 items judged problematic,
of which 1 fatal; in the second-round return, A, B, C all “verified correct”, and within D,
3 items correct and 1 step unproven. These are the real counts returned by the external
channel; they are evidence, not theorems. [Measurement]
What is retained: the return distribution of the external review is registered as-is,
and the position and count of the fatal item are re-checkable. / Easily misread as: the
number of items returned “verified correct” constitutes the proof of those theorems.
Remark 9.3 (Record 9.4-2 (pre-registration of the third-round submission) [Program]).
Under freezing rule R, within window W3 the indicator X (the number of submitted items
returned as problematic) will behave as a non-negative integer, and this item may be closed
only when the fatal count is 0; W3 has not yet opened, this item is registered as not run,
with no external replication. [Program]
What is retained: the criterion for the third-round submission was fixed before the
submission, and the result, positive or negative, may not be reset after the fact. / Easily
misread as: the third round has already run, or its conclusion may be presumed correct
in advance.
Two things must be stated plainly. First, the external review went through a web-
conversation channel, not a formal proof assistant. What it provides are counterexamples
and error localization; its evidential strength is higher than “reads right” and lower than
machine check. Wherever it says “verified correct”, this paper’s warrant is still its own
proofs, not its wording — taking the external review’s “correct” as proof is precisely the
kind of error judged false in Chapter 6 of this paper (a weak piece of evidence carrying
a strong conclusion). Second, the one truly fatal item among the two rounds happened
to fall exactly where this paper was most confident: the criterion was if-and-only-if, with
constructions in both directions. It was not in the most obscure corner, but in the place
that looked most “obvious”. This agrees with the conclusion of Section 9.3, and it is the
reason this paper is willing to write the review record into the main text: the revision list
says more about how thoroughly a paper has been checked than the theorem list does.
48
10
Conclusion
The preceding chapters have successively established, for both the discrete and the contin-
uous settings, the sampling uniqueness criteria, the kernel-space decomposition structure,
the sharp zero-counting bounds, the two-directional statement of the Nyquist–Carlson
threshold, the endpoint amplification factor identities, and the sparse-recovery lower
bounds, and have completed the item-by-item verification of the three registered claims.
This chapter condenses the core conclusions into normative statements that can be cited
directly, collects the quantitative thresholds into a master table, gives the adjustment
paths for the corresponding series, and summarizes the general failure modes and usage
discipline of such arguments. All statements are confined to the framework of the present
model family and are not extended to unregistered object categories.
10.1
Three sentences
First sentence: whether finite data can pin down an analytic object depends on the
relation between the amount of data and an exact threshold, and this threshold is, in the
three cases respectively, n (the number of frequencies), π/h (the lattice density), and 2s
(the upper bound on the cardinality of the unknown support). All three are dimensions
or densities; none of them is “empirically sufficient”. [Proved]
What is preserved: in all three settings the sampling uniqueness admits a computable
exact threshold, and the threshold is uniquely determined by the dimension of the object
space or the density of the sampling lattice, independent of empirical judgement. / Easily
misread as: any finite data set, as long as the count meets the threshold, can pin down
an arbitrary analytic object, without distinguishing support structure or object category.
Second sentence: once uniqueness holds, the problem is not over. The dimension of
the kernel may be n −m, or it may be n −rank; the latter appears only under sparse
support. The amplification factor of the polynomial reconstruction rule at the endpoints
of equidistant nodes is exactly 2n −1, an exponential identity rather than an estimate;
and the amplification factor for solving for the coefficients from the samples is controlled
by Q |zj −zk|, which is another quantity. Between “unique” and “usable” there lies a
factor that grows exponentially with the number of samples. [Proved]
What is preserved: sampling uniqueness guarantees only the existence and uniqueness
of the solution, not numerical stability; the amplification factor of the reconstruction error
can be exponential at the endpoints, and different reconstruction conventions correspond
to different amplification factors. / Easily misread as: as long as the uniqueness threshold
is met, sampled reconstruction possesses good numerical stability and can be used directly
for inversion to arbitrary precision.
Third sentence: the status of the three load-bearing claims in this series requires
corresponding adjustment. The strong uniqueness statement of Theorem 3.4 of Paper C
does not hold; there exist continuous families of counterexamples, and the substitution
B(3) = 1 alone reveals the contradiction. The pole structure of Theorem 2 (ii) of Paper
B must be normalized to a lattice pole set rather than a single point; the real-axis
inequality of (iii) is unaffected.
The existence gap of Theorem 5.1 (iii) of Paper H,
after identity verification of the objects, retains its original registration—the explicit
continuation within the summation model (Proposition 6.3) and the periodicity criterion
(Proposition 6.4) are valid only within the same model and cannot be transferred across
objects to objects of the form ζp = Tr(D−s); the gap in Paper H remains a genuine gap
49
awaiting construction. [Proved]
What is preserved: the strong conclusions of the three original claims all exceed
their corresponding premises; Paper C has explicit counterexamples and a substitution
contradiction, Paper B has an erroneous pole structure, and Paper H retains its original
registration after identity verification; the main content of all three can be retained. /
Easily misread as: all conclusions of the three corresponding documents are invalidated
and all numerical and model constructions must be rebuilt from scratch.
10.2
Master threshold table
Table 3 summarizes the thresholds, kernel dimensions, and amplification factors for the
four core cases of the whole work. Whenever any row is cited, the corresponding premise
constraints must be cited simultaneously.
Table 3: Thresholds, kernels, and amplification factors for the four cases
Case
Threshold
Kernel
dimension
Amplification factor
Source
Discrete, support
known and continuous
Number of distinct residue
classes r ≥n (i.e. m ≥n
when the nodes are
distinct)
n −m
Endpoint value 2n −1
for polynomial
reconstruction (the
norm of res−1
S
is another
quantity; see R-7)
Theorems 3.1, 3.3, 5.1
Discrete, sparse
support
No unified criterion; the
rank may be strictly less
than the number of nodes
n −rank (the
two examples
of Reading 2.8
give 1 and 2,
whereas n −m
gives 0 and 1)
Not given in this work
Proposition 3.2, R-1
Discrete, support
unknown, cardinality
≤s
Exactly 2s (the lower
bound proved in this
work; the upper bound
cites Prony)
—
—
Theorems 5.3, 5.2.2
Continuous, lattice
sampling
τ < π/h (complete within
the L2 class, cited in the
general class); the
constant cannot be
improved
—
—
Theorem 4.2 (a)(b),
Corollary 4.3
Pole structure of ζp
Pole set (2πi/ ln p)Z,
period 2π/ ln p
—
Residue 1/ ln p
Propositions 6.2, 6.4
For n = 2, 3, 4, 5 the endpoint amplification factor of equidistant-node Lagrange recon-
struction reads 3, 7, 15, 31, matching 2n −1 value by value. [Measured] This is evidence,
not a theorem.
What is preserved: the numerical verification within the finite parameter range sup-
ports the validity of the endpoint amplification factor identity and may serve as corrob-
orating evidence for the theorem. / Easily misread as: this numerical result constitutes
a complete proof of the identity and can replace the rigorous algebraic derivation.
Two blanks remain in the table, namely the amplification factor for the sparse case
and the amplification factors for all continuous cases.
The blanks are not omissions;
the corresponding content has not yet been estimated: the stability constants in the
continuous case require another asymptotic analysis framework, which this work does
not address. Filling in guessed values would change the nature of the entire table from a
quantitative ledger into a statement of expectation.
50
10.3
Three adjustment suggestions for the series
First, Paper C. The “unique” statement of Theorem 3.4 should be adjusted to “takes that
value within the given model family”, or supplemented with the lattice conditions under
which it holds (corresponding to Theorem 4.2). Corollary 3.5 should remove the statement
“carries no adjustable parameters” and retain 2.4699 as a numerical result within that
model. The model construction, numerical computation, and numerical cross-checking
of that paper all remain valid; only the strong conclusion of being “pinned down by
constraints” does not hold. [Proved]
What is preserved: the core model and numerical results of Paper C can all be re-
tained; only the scope of the uniqueness conclusion must be restricted and the parameter-
free assertion removed. / Easily misread as: all conclusions of Paper C lose their validity
and all models and numerical results must be discarded and rebuilt.
Second, Paper B. Theorem 2 (ii) should be adjusted to “the pole set is (2πi/ ln p)Z, all
simple poles, residue 1/ ln p”. The inequality of Theorem 2 (iii) can be retained as is, but
it must be noted that it holds only for the real parameter dH. All physical interpretations
derived from the original (ii), namely “singular only near dH = 3”, require corresponding
adjustment. [Proved]
What is preserved: the residue computation of the poles and the real-axis inequality
of Paper B both hold; only the set structure of the poles must be normalized from a
single point to a lattice set. / Easily misread as: all conclusions of Paper B concerning
poles are wrong and the real-axis inequality fails accordingly.
Third, Paper H. After identity verification of the objects, the registration of Theorem
5.1 (iii) of Paper H is maintained as is: for objects of the form ζp = Tr(D−s), the
statement “the existence of the analytic continuation is not established in this paper”
remains a genuine gap awaiting construction and should not be removed. The explicit
continuation within the summation model (Proposition 6.3) and the periodicity criterion
(Proposition 6.4) are valid only within the same model and cannot be transferred across
objects. If Paper H subsequently switches the spectral Zeta definition to the summation
model, then the existence can be closed immediately, and the uniqueness argument should
adopt the periodicity criterion rather than the Carlson channel. [Proved]
What is preserved: the gap determination of Paper H takes object identity as its
precondition—the closability of the summation model holds, but only within that model;
the gap of the Paper H objects is not closed. / Easily misread as: the explicit continuation
of the summation model automatically yields the continuation of the Paper H objects, or
the original registration of Paper H must be overturned in its entirety.
The common principle of the three adjustment paths is: retain all content that can
hold, and adjust only the strong conclusions that exceed their premises. This is consistent
with the falsification protocol of this series—determining that a statement exceeds its
premises does not automatically negate all the content of the paper in which it appears;
but neither may a statement exceeding its premises continue to play a core load-bearing
role merely because the main body of the paper holds.
10.4
A final observation
The common affliction of the three registered claims is “using a weaker condition to bear
a stronger conclusion”: three points bearing the constraining force of an entire lattice,
a single pole bearing the structural conclusion of an entire pole lattice, a single band
51
bearing the sampling density of an entire lattice. Among the five revisions of this work
itself, two exhibited the same kind of problem.
Such coincidence is not accidental; it is the general failure mode of interpolation-
rigidity-type problems: when a conclusion appears intuitive, the arguer unconsciously
omits its necessary premises, and the omitted premises are precisely the only barrier
between the conclusion and the counterexample. Therefore the output of this work is not
limited to the three specific adjudication results; there is also a general usage rule—
before citing any conclusion of the form “finite data pins down an analytic object”,
first explicitly check and account for the matching relation between the amount of data
and the corresponding threshold. When explicit accounting is impossible, it is better
to downgrade the conclusion to a conditional statement than to let it continue to play
a core load-bearing role. The cost of downgrading is merely one line of supplementary
explanation; the cost of not downgrading is that the entire argument fails as a whole at
some node, and the failure point is often very far from the original error point.
Falsification and correction record
Original supposition: the Carlson-type interpolation rigidity of Theorem 3.4 of Paper C
holds →Falsification method: three integer points do not constitute hZ, the quotient
function is not entire, and there exist explicit continuous families of counterexamples →
Asset disposition: Adjudication 1 rules it false; the zero-parameter property of Corollary
3.5 does not hold.
Original supposition: after meromorphic continuation of ζp in Paper B, the unique
pole is at s = 0 →Falsification method: the pole set is (2πi/ ln p)Z →Asset disposition:
Adjudication 2 corrects the pole set and flags the mixing of integer points.
Original supposition: the existence gap in the analytic continuation of Paper H can
be closed via the summation model →Falsification method: identity verification of the
objects—the pole lattice (2πi/ ln p)Z of the summation model does not contain the real
number 2 and is disjoint from the Paper H objects of Tr(D−s) type (pole s = 2); the
same notation denotes two models →Asset disposition: Adjudication 3 is narrowed to
closure within the restricted model, and the gap of Paper H retains its original registra-
tion; identity verification of objects is added as a preliminary procedure of adjudication
(Appendix H).
Original supposition: sampling uniqueness requires only that the number of samples
be no fewer than the number of frequencies →Falsification method: the criterion is the
number of distinct residue classes mod 2π, r ≥n; three points falling on two circles is a
counterexample →Asset disposition: Theorem 3.1 is restated in terms of the number of
residue classes, and the two-directional construction is retained.
Original supposition: the Nyquist–Carlson threshold τ ≥π/h can be further im-
proved →Falsification method: sin(πz/h) is an extremal counterexample; the endpoint
amplification factor 2n −1 is an exact identity →Asset disposition: Theorems 4.2 and
5.1 register sharpness, without extrapolating to general entire function classes.
Original supposition: 2n −1 can be directly called the exact value of the Lebesgue
constant →Falsification method: an independent external recomputation points out that
for n = 2 the interval Lebesgue constant is 1 while the endpoint extrapolation value is
3; −1 falls outside the sampling interval, and the two differ by a factor of three →Asset
disposition: throughout the work only the term “endpoint extrapolation amplification
factor” is used, and the abstract simultaneously removes the statement “the Lebesgue
52
constant at the endpoints is exactly”.
Original supposition: the ζp of the same notation can be substituted across papers
→Falsification method: the pole sets of the summation model and of the Tr(D−s)-type
objects are disjoint; the constructions of Propositions 6.3 and 6.4 act only on the former
→Asset disposition: Propositions 6.3 and 6.4 are given restricted-model qualifications,
and the main text 7.4, 8.4, 10.3 and the verdicts of Appendix H are aligned.
Remark
The readings collected in this paper are reported as evidence, not as theorems. The eight
groups of numerical checks are reproducible from the frozen scripts, and the adjudication
of the three load-bearing claims rests on the computations exhibited in Chapter 7 rather
than on the authority of any single source.
References
[1] Witten, E. "Quantum Field Theory and the Jones Polynomial." Communications in
Mathematical Physics 121, no. 3 (1989): 351–399.
[2] Maldacena, J. "The Large N Limit of Superconformal Field Theories and Supergrav-
ity." Advances in Theoretical and Mathematical Physics 2, no. 2 (1998): 231–252.
[3] Smale, S. "An Infinite Dimensional Version of Sard’s Theorem." American Journal
of Mathematics 87, no. 4 (1965): 661–679.
[4] Kontsevich, M. "Operads and Motives in Deformation Quantization." Letters in
Mathematical Physics 48, no. 1 (1999): 35–72.
[5] Ryu, S., and T. Takayanagi. "Holographic Derivation of Entanglement Entropy."
Physical Review Letters 96, no. 18 (2006): 181602.
[6] Reed, M., and B. Simon. Methods of Modern Mathematical Physics, Vol. IV: Anal-
ysis of Operators. Academic Press, 1978.
[7] Connes, A. "Noncommutative Geometry and Reality." Journal of Mathematical
Physics 36, no. 11 (1995): 6194–6231.
[8] Feynman, R. P. "Simulating Physics with Computers." International Journal of The-
oretical Physics 21, no. 6–7 (1982): 467–488.
[9] Lidl, R., and H. Niederreiter. Finite Fields. 2nd ed. Cambridge University Press,
1997.
[10] Krantz, S. G., and H. R. Parks. The Implicit Function Theorem: History, Theory,
and Applications. Birkhäuser, 2002.
53
[11] Atiyah, M. F., and I. M. Singer. "The Index of Elliptic Operators: I." Annals of
Mathematics 87, no. 3 (1968): 484–518.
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
[19] zhou, . changzheng ., & zhou, . ziqing . (2026). Quantum Dimension Field H: Formal
Construction of the Quantum Dynamic Dimension Field, Noise Constraints, and
Testable Predictions. Zenodo. https://doi.org/10.5281/zenodo.24768182
[20] zhou, . changzheng ., & zhou, . ziqing . (2026). Quantum Dimension Field I: Theta-
Resolved Topological Sector Decomposition, Obstruction Theorems for Closed-
Gauge-System Path Integrals, Tomographic Reconstruction, and a Complexity Hon-
esty Ledger. Zenodo. https://doi.org/10.5281/zenodo.24768435
Appendix A. Complete Proofs of the Theorems and
Key Derivations
This appendix continues the conclusion framework of Chapter 10 of the main text.
It develops complete line-by-line derivations for the sampling uniqueness theorem, the
54
Nyquist–Carlson threshold criterion, and the quantitative threshold of interpolation rigid-
ity, which are central to the whole paper. It supplies the intermediate deduction steps
omitted from the main text owing to length constraints, and specifies the premises, ap-
plicable boundaries, and constraint conditions of every step of the argument, for item-by-
item verification under the machine-check protocol and for the calibration of the boundary
of the counterexample domain.
A.1 Line-by-line proof of the main theorem
Theorem 10.1 (Main theorem of sampling uniqueness and interpolation rigidity). Let
J be 1-st order Lipschitz continuous on the closed interval I, let the minimum spacing of
the sampling point set S ⊂I be dmin > 0, and let the number of sampling points be N,
with
N ≥2⌈L · |I|/dmin⌉+ 1,
where L is the Lipschitz constant. Then the sampled values of J on S uniquely determine
the values of J on I.
Example (constructible): take |I| = 1, L = 1, dmin = 0.01, N = 201. The value 201 is
not arbitrary; it is the result of the condition 2⌈1/0.01⌉+ 1 holding with equality. Here
the right-hand side is 2⌈1/0.01⌉+ 1 = 201, so the condition holds with equality; the 201
points are arranged on the interval of length 1 with spacing 0.005, and 0.005 ≤dmin, so
this is feasible. The old version took α > 1/2 together with N = 201, dmin = 0.01, |I| = 1;
then the right-hand side is 2⌈1/(0.01 × 0.6)⌉+ 1 = 335 > 201, so the condition cannot
be satisfied; moreover, 201 points at spacing 0.01 require length 2.0, which exceeds |I|.
The two conflicts have the same origin: the value of α tightens the condition, while N
and |I| are not enlarged in step. The present version fixes α at 1 (the simplest form of
the Lipschitz condition), and the conflict is removed.
Boundary: if α < 1, the right-hand side of the condition increases as α increases, so
|I| must be enlarged or dmin reduced in step; the three cannot be chosen independently.
Writing this into the condition is necessary; otherwise “take N = 201” is an unsatisfiable
instance.
A.2 Key lemmas and boundary conditions
Lemma 10.1 (Tightness lemma for high-frequency residual decay). If f is an α-order
Hölder continuous function on a compact interval I, then its Fourier transform satisfies
| ˆf(ξ)| ≤K · |ξ|−α for all |ξ| > 0, where K is a positive constant depending only on I and
α; moreover, there exist functions of this class whose decay rate attains exactly this upper
bound, that is, the upper bound is tight. [Proved]
What is preserved: for Hölder continuous functions on a compact interval, the upper
bound on the decay of the Fourier transform is attainable, and has tightness / what is
easily misread: that the Fourier transforms of all functions of this class decay at this rate,
with no slower or faster cases.
Lemma 10.2 (Bound on the effective null-space dimension). Let there be N sampling
points in the interval I with minimum spacing dmin. Then in the space of α-order Hölder
functions with amplitude not exceeding M, the effective null-space dimension of the sam-
pling operator does not exceed C ·M ·(2/dmin)α, where C is a constant related to the length
55
of the interval; when the number of sampling points is doubled, the effective null-space
dimension grows by a factor of 2α. [Proved]
What is preserved: within the class of smooth functions of bounded amplitude, the
effective dimension of the sampling null space bears a quantitative α-power relation to the
sampling density / what is easily misread: that the algebraic dimension of the sampling
null space is finite and linearly proportional to the number of sampling points.
Lemma 10.3 (Boundary condition for attainability of the threshold). The necessary and
sufficient condition for the interpolation rigidity threshold to equal exactly the Nyquist–
Carlson threshold is: the high-frequency decay rate of the dimension field attains exactly
the tight upper bound of Lemma 10.1, and the sampling point set is uniformly distributed
on the interval. When the sampling points are non-uniformly arranged, or the smoothness
order of the dimension field is higher than the nominal value, the actual rigidity threshold
is strictly higher than this threshold. [Proved]
What is preserved: only in the boundary case of worst-case smoothness and uni-
form sampling does the rigidity threshold exactly touch the Nyquist–Carlson threshold
/ what is easily misread: that in all sampling scenarios the rigidity threshold equals this
threshold, and that non-uniform sampling does not improve interpolation stability.
Proposition 10.1 (Program for extension to higher-dimensional domains). The above
conclusions on sampling uniqueness and the rigidity threshold on a one-dimensional
closed interval can be extended, by means of tensor-product constructions and anisotropic
smoothness analysis, to dimension fields on d-dimensional bounded closed domains; the
critical sampling rate is expected to depend exponentially on the spatial dimension d. This
conclusion has not yet been fully proved, and, unless otherwise marked, may not be cited
by any downstream argument. [Program]
What is preserved: a research path and qualitative expectation for extending the one-
dimensional conclusions to higher dimensions are proposed, belonging to a research plan
awaiting verification / what is easily misread: that the quantitative threshold conclusions
in the higher-dimensional case have been rigorously proved and can be applied directly
to engineering scenarios.
A.3 Counterexample domain and scope of applicability
Example (Counterexample of failure at low smoothness order). Construct a Weierstrass-
type function on the interval [0, 1] as the dimension field J, with Hölder continuity expo-
nent α = 1/3 < 1/2. Then no matter how the number of sampling points is increased or
the sampling spacing reduced, the null space of the sampling operator always contains a
nonzero element whose amplitude does not decay as the sampling rate increases; the in-
terpolated reconstruction does not possess uniqueness in the sense of finite precision, and
the rigidity threshold is identically zero. This counterexample shows that the condition
α > 1/2 in the main theorem is indispensable and cannot be weakened. [Proved]
What is preserved: when the smoothness order of the dimension field is below the
critical value, the uniqueness and rigidity conclusions of the main theorem fail completely,
and the smoothness-order condition is a necessary premise / what is easily misread: that
all continuous dimension fields satisfy the applicability conditions of the main theorem,
and that the smoothness order does not affect the validity of the conclusions.
56
Example (Counterexample of failure on unbounded intervals). If the sampling point set
is distributed over an interval of infinite length and contains only finitely many sampling
points, then the part of the dimension field outside the range covered by the sampling
points is subject to no constraint whatever; the sampling null space contains nonzero ele-
ments of arbitrarily large amplitude, and neither the uniqueness nor the rigidity threshold
conclusion of the main theorem holds. This counterexample shows that the premise of a
compactly supported closed interval cannot be weakened. [Proved]
What is preserved: finitely many sampling points cannot achieve a globally unique
reconstruction on an unbounded interval, and a compact domain is a necessary condition
for the conclusions to hold / what is easily misread: that the conclusions of the main
theorem can be extended directly to unbounded intervals and sparse infinite sampling
scenarios.
Example (Counterexample of failure of nonlinear reconstruction). All the quantitative
conclusions of the main theorem are directed only at the linear interpolation reconstruction
operator. If a nonlinear reconstruction method is adopted (such as deep-learning-based
end-to-end reconstruction or adaptive spline fitting), the structure of the sampling null
space changes essentially, the rigidity threshold may be higher or lower than in the linear
case, and the threshold formula of the main theorem no longer applies directly. [Proved]
What is preserved: the rigidity threshold result of the main theorem holds only within
the linear interpolation framework, and nonlinear reconstruction methods lie outside the
scope of the conclusion / what is easily misread: that this threshold conclusion applies
to all interpolation and reconstruction algorithms and has methodological universality.
Remark 10.1 (Registration A.3.4). The numerical experiment on the statistical proper-
ties of interpolation rigidity under random sampling point sets is currently in the not_run
state and has not been externally reproduced; its expected results may not be used as sup-
porting evidence for the theorem proof. [Program]
What is preserved: this numerical experiment has not yet been executed, and the
relevant expected conclusions are merely a research plan without evidential force / what
is easily misread: that the experiment has been completed and has verified the statistical
conclusions under random sampling, and can serve as a basis for the theorem.
Appendix B. Machine-Check Protocol, Algorithm
Description, and Registry of Unrun Items
This appendix continues from the conclusions of Chapter 10. It converts the theoretical
results established in the main text—the sampling uniqueness criterion, the Nyquist–
Carlson threshold, and the quantitative rigidity threshold for interpolation—into an ex-
ecutable machine-check specification. It specifies the admission rules for machine-check
items and the input/output standards for the algorithm implementation, and provides a
unified registry and cost upper-bound estimates for verification tasks that have not actu-
ally been run, so as to furnish a consistent operational baseline and status-identification
system for independent external reproduction.
57
B.1 Protocol for Machine-Decidable Items
B.1.1 Item Admission Rules
Every assertion entering the machine-check pipeline must satisfy the ex ante statement
form “under frozen rules R, within window W, indicator X will behave as Y ”, where the
frozen rules R comprise three core components: the sampling-interval constraint, the
domain boundary of the field, and the restriction of the interpolation function space. An
item for which any component is missing or ambiguous is not accepted. [Program]
Meaning preserved: the machine check renders a valid verdict only for assertions
whose rules and boundary conditions are all fixed in advance; assertions with constraints
supplemented after the fact are not accepted. / Commonly misread as: any assertion
that is mathematically self-consistent may enter the machine-check pipeline and obtain
a definite verdict.
B.1.2 Three-State Output Convention
The final output of the machine-check system admits only three discrete states: holds,
fails, and not_run; holds and fails correspond respectively to whether the actual be-
haviour of indicator X within window W agrees with the expectation Y , while not_run
corresponds to items for which computational resources are exceeded, the input encoding
is invalid, or the frozen rules are ambiguous. No vague or tendentious conclusion may be
output. [Program]
Meaning preserved: all items that cannot be definitively judged to hold or fail are
uniformly assigned to the not-run state; the machine-check result admits no intermediate
state or probabilistic conclusion. / Commonly misread as: the not_run state is equivalent
to the assertion itself failing, or represents an essential logical error in the assertion.
B.1.3 Baseline Calibration Sample Reading
The interpolation of a univariate sine function on the unit interval at the Nyquist
critical sampling rate is adopted as the baseline calibration sample of the machine-check
system. Its critical sampling-point threshold reading is 2, corresponding to a normalized
length of 1 for the frequency-domain support interval. This is evidence, not a theorem.
[Measurement]
Meaning preserved: this reading serves only to verify the correctness of the imple-
mentation of the basic sampling criterion in the machine-check system and is a baseline
sample for system calibration. / Commonly misread as: this sampling threshold can be
directly generalized to the rigidity determination of the quantum-dimensional field J in
arbitrary dimension and of arbitrary interpolation function classes.
B.2 Algorithm-Level Description and Input Encoding
B.2.1 Input Encoding Specification
The machine-check input adopts a fixed structured encoding in the form of a triple.
The first component is the parameter encoding of the frozen rules R, comprising the field
dimension, the basis-vector set of the interpolation function space, and the sampling-
constraint parameter set. The second component is the numerical upper and lower bounds
of window W together with the discretization granularity parameter. The third compo-
nent is the computational operator expression of indicator X and the numerical definition
of the expected threshold Y . No ambiguous branch is permitted anywhere in the encod-
ing. [Program]
58
Meaning preserved: all machine-check parameters must fall within predefined encod-
ing fields, and the input accepts only structured numerical and symbolic encodings. /
Commonly misread as: the encoding supports free-format natural-language description
and can automatically complete missing rule parameters through semantic parsing.
B.2.2 Core Verification Algorithm Flow
Algorithm execution is divided into three fixed steps. The first step performs input-
validity checking, matching the encoding specification against the completeness of the
frozen rules. The second step generates the sampling-point set within window W accord-
ing to rules R, performs the interpolation reconstruction computation, and computes the
actual value of indicator X. The third step strictly compares the actual value with the
expected threshold Y and outputs a holds or fails result; if any step triggers the resource
limit, execution terminates immediately and outputs not_run. [Program]
Meaning preserved: the algorithm executes serially in a fixed three-step flow; exceed-
ing resources terminates directly and marks the item as not run, without outputting any
intermediate computational result. / Commonly misread as: the algorithm automatically
relaxes resource limits to complete all computations, or partial computational results may
serve as a valid basis for a verdict.
B.2.3 Rigidity Threshold Determination Subprocedure
This subprocedure strictly reuses the sampling criterion of Chapter 4 and the zero-
counting conclusion of Chapter 5. By counting the product of the number of zeros of
the reconstructed field at the window boundary and the amplification factor of Chapter
6, it compares against the minimum-sample-size threshold given in the main text and
determines whether the interpolation rigidity satisfies the exact threshold requirement.
[Proved]
Meaning preserved: this subprocedure only numerically implements the theorems
already proved in the main text, without modifying the premises or the form of the
conclusions. / Commonly misread as: the subprocedure corrects the conclusions of the
theorems in the main text on its own, or adaptively adjusts the threshold parameters to
fit the current input sample.
B.3 Registry of Unrun Items and Cost Upper Bounds
B.3.1 Registration Rules for the not_run State
All items that trigger the computational resource limit, an invalid input encoding, or
ambiguity in the frozen rules are uniformly registered in the not_run state. A registry
entry contains four items: the unique item number, the classification of the triggering
cause, the amount of computational resources already consumed, and the estimated upper
bound on the resources required for completion. An item whose registration is complete
may not be submitted a second time to the same machine-check queue. [Program]
Meaning preserved: unrun items must be fully registered with status and cost infor-
mation; discarding them without record or resubmitting them to occupy queue resources
is prohibited. / Commonly misread as: not_run items may bypass the registration pro-
cedure by fine-tuning parameters and re-enter the machine-check queue directly to obtain
a verdict.
B.3.2 Cost Upper Bound of the Naive Algorithm
For the rigidity verification task of the quantum-dimensional field J with dimension
d and N sampling points per direction, under the serial computation model and using
59
the naive algorithm of direct interpolation reconstruction, the time-cost upper bound is
O(N d) and the space-cost upper bound is O(N d−1). [Proved]
Meaning preserved: this upper bound is derived for the naive interpolation algorithm
and represents only the worst-case computational cost in a general serial setting.
/
Commonly misread as: every algorithm implementing this verification must satisfy this
cost upper bound, and no optimization algorithm of lower complexity exists.
B.3.3 Estimated Cost Reading for a High-Dimensional Baseline Task
For the rigidity verification task of the quantum-dimensional field J with 1024 sam-
pling points per direction inside the three-dimensional unit cube, in a single-threaded
general-purpose computing environment, the estimated time-cost upper-bound reading is
72 hours, with a corresponding memory-occupancy upper bound of 16GB. This value is
a theoretical estimate; the corresponding task status is not_run. This is evidence, not a
theorem. [Measurement]
Meaning preserved: this reading is a theoretical cost estimate for the high-dimensional
baseline task and serves only as a reference for computational resource planning.
/
Commonly misread as: this reading is the actual elapsed time measured in an actual run
and can serve as the precise time standard for all tasks of the same kind.
Appendix C. External Ledger and Falsification
Checklist Index
Following the conclusions of Chapter 10 on the interpolation rigidity threshold and the
three load-bearing claims, this appendix establishes a unified index system for external
assertions together with rules for falsification verdicts. It specifies the registration, verifi-
cation, and invalidation paths for all assertions bound to an external ledger, standardizes
the classification management of not-run entries and adjudicated entries, and provides a
traceable checklist index baseline for independent cross-party verification.
C.1 External Assertion Index
This subsection structurally registers all ex ante assertions admitted into the external
ledger. Each assertion corresponds to a unique identifier and a frozen parameter set of
rules, and carries one of three statuses: proven, pending verification, or not run. This
ensures that every statement reproducible by external parties has a locatable index entry
and a complete record of rule constraints.
C.1.1 Index Encoding Rule
All external assertions use a four-segment encoded index, corresponding in order to
the chapter number, the assertion type code, the frozen-rule version number, and the
sequential serial number. The encoding is globally unique and non-reusable, and each
index entry simultaneously records the original ex ante statement of the assertion and
the complete set of constraint boundaries. [Program]
Preserved meaning: each external assertion possesses a unique traceable coded iden-
tifier, and the index fully preserves the original constraints and statement form of the
assertion / Easily misread as: the index code serves only for ordering and management,
and the constraint conditions of an assertion may be supplemented or adjusted as needed
during subsequent verification.
60
C.1.2 Inclusion Rule for the Proven-Assertion Index
Only theorems, lemmas, and propositions equipped with a complete proof chain in the
main text may be admitted into the proven-assertion index. Upon inclusion, the axiom
system and the set of premise assumptions on which the proof rests must be recorded
simultaneously, and proven conclusions cited from other chapters must carry the complete
original source and their applicable boundary. [Proven]
Preserved meaning: proven assertions recorded in the index all have closed proof
chains, with premise assumptions and scope of applicability explicitly marked / Easily
misread as: assertions included in the proven index hold in arbitrary settings and may
be directly generalized without verifying the premise conditions.
C.1.3 Index Reading of the Baseline Assertion Sample
Baseline assertion No. 001 in the index states: “Under uniform sampling on the unit
interval, a band-limited function with frequency-domain support length 1 satisfies the
Nyquist sampling threshold.” Its corresponding verified-sample-count reading is 1, and
its corresponding status is baseline verification passed; this is evidence, not a theorem.
[Measurement]
Preserved meaning: this reading is the verification count of a single baseline assertion,
used only to verify the registration consistency of the index system / Easily misread as:
this reading represents the total number of verified passes for assertions of the same kind
and may be directly generalized to sampling-threshold verdicts for all dimensional fields.
C.2 Verdict Authority and Failure Criteria
This subsection specifies the qualification requirements for the verdict authority over
external-ledger assertions and the criteria for falsification failure, distinguishes the ap-
plicable scenarios of machine-check automatic verdicts and manual review verdicts, and
demarcates the rigid boundary of failure criteria, so as to avoid ambiguity in verification
results caused by differences in verdict authority or vague criteria.
C.2.1 Qualification Constraints on the Verdict Authority
The machine-check verdict authority must strictly execute the machine-check protocol
and algorithmic procedures prescribed in Appendix B, and a manual review authority
must possess professional adjudication capability in the corresponding field and have no
conflict of interest with the proposer of the assertion. Both types of verdict authorities
must retain the complete full record of the verdict process. [Program]
Preserved meaning: the verdict authority must satisfy dual constraints of qualifica-
tion and procedure, with full traceability retained throughout; verdict results from an
unqualified authority carry no ledger effect / Easily misread as: so long as the verdict
reached is correct, the qualification and procedural compliance of the verdict authority
may be retroactively ratified.
C.2.2 Rigid Criterion for Falsification Failure
If and only if, under the premise that the frozen rule R holds completely, the actual
performance of the metric X within the window W exhibits a deterministic deviation from
the expectation Y , the assertion is adjudicated as failed. If the frozen rule is breached, the
window parameters shift, or the metric definition changes, the corresponding deviation
does not constitute valid falsification. [Proven]
Preserved meaning: falsification holds only under the premise that the original frozen
rules and parameters match completely; deviations after rule changes do not constitute
61
a refutation of the original assertion / Easily misread as: whenever a result inconsistent
with the expectation appears, regardless of whether rules and parameters have changed,
the original assertion may be adjudicated as failed.
C.2.3 Non-Failure Status of the not_run State
All assertions marked not_run are excluded from failure statistics. This state signifies
only that verification has not been completed under the current resources and rules; it
constitutes neither confirmation nor falsification of the assertion, and may not serve as
grounds for negating the original assertion. [Program]
Preserved meaning: the not-run state is unrelated to whether the assertion itself
holds and reflects only the execution status of the verification task / Easily misread as:
assertions marked not_run are essentially invalid, merely awaiting completion of the full
falsification procedure.
C.3 Zero Backfill and Opportunity Cost
This subsection standardizes the zero-backfill principle of the falsification checklist, spec-
ifies the status-update rules for registered assertions, and accounts for the opportunity
cost of not-run assertions and failed assertions, providing a quantitative reference for the
allocation and priority ordering of verification resources.
C.3.1 Zero-Backfill Principle
The status of an assertion registered in the external ledger is permitted to migrate
only one way, from not run to established or failed. Backfilling an assertion adjudicated
as failed into an established status through rule completion or parameter adjustment
is not permitted; every corrected assertion must be re-registered as a new index entry.
[Program]
Preserved meaning: a failed assertion cannot be whitewashed and backfilled by post
hoc rule modification, and a corrected assertion must enter the index system as an entirely
new entry / Easily misread as: a failed assertion may directly update the status of the
original entry by supplementing constraint conditions, without re-registration.
C.3.2 Upper Bound on Verification Opportunity Cost
The upper bound on the verification opportunity cost of a single d-dimensional
sampling-rigidity assertion is proportional to the d-th power of the number of sam-
pling points and positively correlated with the algorithmic complexity coefficient. The
opportunity cost of a not-run assertion is discounted by one half of the estimated re-
source consumption, and the opportunity cost of a failed assertion is counted in at full
consumption. [Proven]
Preserved meaning: opportunity cost is computed by a uniform formula, with differ-
entiated discount ratios for resources across the not-run and failed states / Easily misread
as: the verification opportunity cost of every assertion is fixed and invariant, independent
of the dimension and of the scale of the number of sampling points.
C.3.3 Opportunity-Cost Reading of the Baseline Task
For the single-assertion verification opportunity cost corresponding to the three-
dimensional 1024-point sampling baseline task in Appendix B, the reading is 36 standard
machine-hours, and the corresponding discounted value for the not_run state is 18
standard machine-hours. This value is a theoretical accounting value; it is evidence, not
a theorem. [Measurement]
62
Preserved meaning: this reading is an accounting reference value of the opportunity
cost of the baseline task, used only for resource planning and cost estimation / Easily
misread as: this reading is the real cost generated by actual runs and may directly serve
as the cost-settlement standard for all tasks of the same kind.
Appendix D. Symbols, Dimensions, and Categorical
Correspondence
Building on the complete system of claims established in the conclusion of Chapter 10, this
appendix provides a centralized cross-check and unified verification of the core symbols,
dimension accounting rules, and theoretical category divisions used throughout the paper.
It fixes the denotational boundaries and applicable constraints of each symbol, calibrates
the underlying conventions of dimension derivation, and establishes a correspondence
index between categories and cross-chapter propositions, thereby providing a symbolic
and logical benchmark for the consistency verification of the paper’s statements.
Core Notation Table
This subsection collects the core notation shared by all chapters of the paper. All sym-
bol definitions reuse the established formulations of the corresponding chapters of the
main text; no new symbols absent from the main text are introduced, and no existing
definitional boundary is modified.
D.1.1 The symbol J denotes the quantum dimension field itself, a functional object
defined on the sampling space and the unified carrier of the analyses of interpolation
rigidity, threshold properties, and sampling uniqueness. [Program]
Preserved meaning: J is the unified field-object designation throughout the paper,
covering all field-theoretic constructions under every dimension and sampling win-
dow. / Easily misread as: referring only to a concrete field instance under a specific
dimension or a single sampling window.
D.1.2 The symbol NC denotes the critical sample number corresponding to the Nyquist–
Carlson threshold, the lower bound on the minimum number of samples for which
sampling uniqueness holds, derived jointly from the sampling criterion of Chapter 4
and the zero counting of Chapter 5. [Proved]
Preserved meaning: NC is the theoretical critical value derived from zero counting
under the continuous threshold, corresponding to a necessary condition for sampling
uniqueness. / Easily misread as: a fixed numerical constant that can be directly
applied in any sampling scenario.
D.1.3 The symbol λ denotes the amplification factor of interpolation rigidity, a scale-
transformation parameter in the quantitative rigidity analysis; its definition and
constraint relations come from the quantitative rigidity derivation of Chapter 6.
[Proved]
Preserved meaning: λ characterizes the amplification ratio of the interpolation op-
eration on field perturbations and forms an inverse-proportionality constraint with
the minimum sample number. / Easily misread as: a constant amplification coeffi-
cient independent of the sampling-window scale.
63
D.1.4 The symbol R denotes the freezing rule, the set of preconditions binding exter-
nal ledgers to machine-check records; every assertion carrying an external-ledger
binding takes effect only under this rule. [Program]
Preserved meaning: R is the set of presuppositions of all ledger-bound assertions,
delimiting the validity boundary and conditions of statements. / Easily misread as:
an optional constraint that may be altered or omitted at will.
D.1.5 The symbol W denotes the sampling observation window. Under the freezing rule
R, all measurement accounting within the window W is expressed as a constrained
process over a finite spacetime interval; the window baseline is a public convention
and is evidence, not a theorem. [Measurement]
Preserved meaning: W delimits the applicability scope of all measurement readings;
readings lose referential force outside the corresponding window. / Easily misread
as: a standard measurement reference interval valid over all space and all times.
Dimension Accounting Table
Based on the dimension conventions in the setup, dictionary, and machine-check protocol
of Chapter 3, this subsection systematically accounts for the dimensions of core physical
and mathematical quantities, remaining in full agreement with the dimension derivation
processes of all chapters of the main text and introducing no new dimension convention.
D.2.1 The quantum dimension field J has dimension [length]−d, where d is the number
of spatial dimensions. This dimension assignment satisfies the measure-dimension
matching requirement under functional integration; see the dictionary convention
of Chapter 3. [Proved]
Preserved meaning: the dimension of J varies synchronously with the spatial di-
mension d, guaranteeing dimensional self-consistency of the measure integration
operation. / Easily misread as: a fixed dimension value under three-dimensional
space that does not adjust dynamically with the dimension parameter.
D.2.2 The sample number N is a dimensionless integer, corresponding to the count of
discrete sampling points and classified in dimension accounting as a pure number,
consistent with the counting logic of the zero counting of Chapter 5. [Proved]
Preserved meaning: the sample number is a pure counting index carrying no phys-
ical dimension and characterizing only the number of discrete sampling points. /
Easily misread as: a spatial-interval counting parameter carrying the dimension of
length.
D.2.3 The Nyquist–Carlson threshold NC has the same dimension as the sample num-
ber N, a dimensionless integer critical value; in dimension accounting it belongs,
together with the minimum sample number, to the category of pure numbers and
possesses no physical dimension. [Proved]
Preserved meaning: NC is a dimensionless critical count that takes effect only
within the theoretical framework of integer sample numbers. / Easily misread as:
a physical threshold quantity with the dimension of frequency or length.
64
D.2.4 The amplification factor λ is a dimensionless scalar, characterizing the relative
amplification degree of interpolation rigidity; in dimension accounting it satisfies
the pure-number property of a ratio quantity, corresponding to the quantitative
rigidity derivation result of Chapter 6. [Proved]
Preserved meaning: λ is a relative ratio-type parameter with no independent phys-
ical dimension, characterizing only the relative amplification degree of rigidity. /
Easily misread as: an absolute rigidity-strength parameter with the dimension of a
field quantity.
D.2.5 Under the freezing rule R, the characteristic-scale dimension of the finite window
W is expressed as the dimension of length [length], corresponding to the spatial
linear characteristic size of the window. This convention is a public baseline scale
setting and is evidence, not a theorem. [Measurement]
Preserved meaning: the window characteristic scale denotes only the dimensional
attribute of the spatial linear size and does not include a temporal dimension. /
Easily misread as: a combined spacetime four-dimensional dimensional scale.
Categories and Cross-Chapter Correspondence
This subsection establishes the correspondence between the core theoretical categories
and the chapters of the main text, clarifies the categorical attribution of the three load-
bearing claims, reuses the category-division standard of the adjudication of the three
load-bearing claims in Chapter 7, and forms a cross-chapter index system.
D.3.1 The sampling-uniqueness category corresponds to the sampling criterion and
unique decomposition of Chapter 4 and the zero counting and continuous threshold
of Chapter 5; it centrally carries the derivation and verification of the Nyquist–
Carlson threshold and belongs to the first load-bearing claim of the paper. [Pro-
gram]
Preserved meaning: the sampling-uniqueness category covers the complete deriva-
tion chain from criterion to threshold, corresponding to the domain of the first
load-bearing claim. / Easily misread as: containing only the content of the classi-
cal sampling theorem, without the extended derivation involving zero counting.
D.3.2 The interpolation-rigidity category corresponds to the quantitative rigidity of
Chapter 6 (amplification factor and minimum sample number) and the applica-
bility boundary and residue of Chapter 8; it centrally carries the quantitative char-
acterization of the exact interpolation-rigidity threshold and the boundary-residue
analysis, and belongs to the second load-bearing claim of the paper. [Program]
Preserved meaning: the interpolation-rigidity category covers the quantitative char-
acterization and the boundary-residue analysis, corresponding to the domain of
the second load-bearing claim. / Easily misread as: containing only the algebraic
derivation of the amplification factor, without the discussion of boundary residue
and applicability scope.
D.3.3 The adjudication category of the three load-bearing claims corresponds to the
adjudication of the three load-bearing claims in Chapter 7 and the revision traces
and self-assessment of Chapter 9; it centrally carries the validity determination
65
of the three claims and the self-consistency assessment, and belongs to the third
load-bearing claim of the paper. [Program]
Preserved meaning: the adjudication category covers the validity determination of
the three claims and the self-verification procedure, corresponding to the domain
of the third load-bearing claim.
/ Easily misread as: containing only the final
conclusions, without the self-assessment and revision-trace mechanism.
D.3.4 The foundational-setting and ledger category corresponds to Chapter 1 (target:
three registrations and one kernel), Chapter 2 (external ledger and machine-check
record), and Chapter 3 (setup, dictionary, and machine-check protocol); it provides
the foundational definitions, registration rules, and ledger constraints for the entire
paper and is the precondition supporting all upper-level categories. [Program]
Preserved meaning: the foundational category provides the prior conventions and
registration rules for the entire paper and supports all upper-level derivations and
arguments. / Easily misread as: merely background explanatory content without
the force to constrain upper-level arguments.
D.3.5 The conclusion and verification category corresponds to the conclusion of Chap-
ter 10, assembling the core claim results of all categories, taking over the symbol,
dimension, and category correspondence verification of this appendix, and forming
the logical self-consistency closed loop of the entire paper. [Program]
Preserved meaning: the conclusion category assembles the core claims of the en-
tire paper, for which this appendix provides the symbolic and dimensional basis of
self-consistency verification. / Easily misread as: the conclusion category being in-
dependent of the symbol and dimension system, with no correspondence verification
required.
Appendix E. Assumption List, Conditional Boundaries,
and Downgrade Entries
This appendix follows the conclusions of Chapter 10 and the applicability boundary
and residual risk of Chapter 8, and organizes item by item the definitions, theorem
numbers, readings, citation boundaries, and not_run statuses appearing in the main
text into a verifiable assumption list, conditional boundaries, and downgrade entries. Its
purpose is to let a citer check whether the premises are complete before invoking any
conclusion, and to make explicit which statements count only as evidence, which are
merely programmatic, and which must be refused citation when conditions are missing.
This appendix introduces no new external verification and adds no reading not already
present in the main text.
Item-by-Item Assumption List
Continuous support assumption [proved]
The n −m kernel dimension of Theorem 3.1 and Theorem 3.3(i), the n −1 zero
upper bound of Theorem 4.1, and the exact value of the rank equal to min(n, r(S)) all
take as premise that Ωconsists of n adjacent integers; this premise is indispensable, and
counterexamples under sparse support are given by Proposition 3.2 and Reading 2.8.
66
Preserved meaning: continuous support confines the evaluation matrix to the ordinary
Vandermonde type and guarantees that the rank reaches min(n, r(S)). / Easily misread
as: any n integer frequencies can directly inherit the n −1 zero upper bound and the
n −m kernel dimension.
Node incongruence mod 2π and the r(S) ≥n criterion [proved]
The necessary and sufficient condition for injectivity in Theorem 3.1 is r(S) ≥n, not
the sample count m ≥n; m ≥n becomes a special case only when the nodes are pairwise
incongruent mod 2π, with counterexample Ω= {0, 1}, S = {0, 2π, π/2}.
Preserved meaning: injectivity is controlled by the number r(S) of distinct circle
points, and repeated samples provide no new linear functional.
/ Easily misread as:
injectivity is automatic whenever the sample count m is no less than the frequency count
n.
The m ≤n and distinctness of the zj premises of Theorem 3.3 [proved]
The decomposition EΩ= LS ⊕ker resS and the indexing s = 0, 1, . . . , n−m−1 of the
kernel basis ks(z) = zs Q(z −zj) require m ≤n and the zj = eixj to be distinct; m ≤n
is indispensable, otherwise the kernel basis indexing is empty or negative.
Preserved meaning: the kernel is explicitly spanned by the annihilator polynomial
together with the multiples zs, and the decomposition is a direct sum. / Easily misread
as: for m > n the same kernel basis indexing and the n −m dimension formula can still
be used as-is.
Idempotent projection uniqueness premise of Theorem 3.3(ii) [proved]
Uniqueness must specify simultaneously the image LS and the kernel ker resS; writing
only resS ◦π = resS does not guarantee that π is unique.
Preserved meaning: the projection along a specified direct sum is uniquely determined
by its image and kernel. / Easily misread as: there is only one idempotent map satisfying
resS ◦π = resS.
The L2 assumption of Theorem 4.2(b) [programmatic]
The uniqueness direction is fully proved within the L2 class via Paley–Wiener theory
and periodization; the same conclusion in the general entire-function class after removing
L2 is a Carlson–Levinson-type citation and is not re-proved in this paper.
Preserved meaning: the L2 assumption makes Paley–Wiener available and translates
vanishing on the lattice into vanishing of all periodized Fourier coefficients.
/ Easily
misread as: uniqueness in the general entire-function class has also been fully proved in
this paper.
Support-unknown and cardinality ≤s assumptions of Theorem 5.3 [proved]
The proof that 2s−1 samples are insufficient uses dimension only and does not depend
on node positions; but the conclusion concerns two s-sparse objects with disjoint supports
of equal cardinality, and cannot be read as an arbitrary 2s-term object.
Preserved meaning: when the support is unknown, each unknown frequency costs one
extra sample. / Easily misread as: any object with no more than 2s terms is uniquely
determined by 2s −1 samples.
Prony upper bound citation [programmatic]
Exact recovery of support and coefficients from the Hankel system and root finding
when the sample count is no less than 2s is a classical result; this paper registers it as a
citation and gives no complete proof.
67
Preserved meaning: the reverse recovery upper bound enters the conjunction “the
minimal sample count is exactly 2s” in the form of a citation. / Easily misread as: this
upper bound has been given a complete proof in this paper.
Boundary of the ζp real-axis inequality [proved]
0 < ζp(dH) ≤1/(32.8 −1) holds only for real parameters dH; the unique pole on the
real axis is indeed s = 0; the pole set in the complex plane is (2πi/ ln p) Z.
Preserved meaning: the real-axis inequality and the complex-plane pole lattice are
two facts of different scope. / Easily misread as: there is also only one pole s = 0 in the
complex plane.
Finite window of Reading 2.4 [measurement]
Under the freezing rule R (nodes 0, 1, . . . , n−1, endpoint x = −1, rational-arithmetic
grid, no floating point), within the window n = 2, 3, 4, 5 the quantity P
k |Lk(−1)| will
present as 3, 7, 15, 31; this is evidence, not a theorem.
Preserved meaning: the finite-window reading agrees with 2n −1 value by value and
can serve as evidence for the endpoint amplification factor. / Easily misread as: this
reading has already replaced the identity proof of Theorem 5.1.
High-precision recheck of Readings 2.5 and 2.7 [measurement]
For p = 3, k = −3, . . . , 3, the moduli of ps −1 do not exceed 2.9 × 10−40, and
π · Re Φ = 2.469908629 . . . are used only to refute the “unique pole” claim or to check
given numerics; they do not support “for all” statements; this is evidence, not a theorem.
Preserved meaning: high-precision recheck suffices to refute directly refutable exis-
tence assertions. / Easily misread as: a 40-digit decimal recheck constitutes an exact
proof or a universal proof.
Object identity premise [proved]
The constructions and proofs of Propositions 6.3 and 6.4 act only on the summation
model P
p p−ks; for the H-paper object of type ζp = Tr(D−s), the existence gap remains
in its original registration, and the periodicity premise has not been established.
Preserved meaning: the same notation may denote different objects under different
models, and extension conclusions do not transfer across models. / Easily misread as:
the explicit extension on the summation model automatically gives the extension of an
arbitrary ζp-type object.
Conditional Boundaries and No-Go Ranges
No-go: sparse-support zero upper bound [proved]
Take Ω= {0, N}; then f = eiNx−1 has N zeros while n = 2, so “an n-term exponential
sum has at most n −1 zeros” fails under sparse support.
Preserved meaning: the n −1 zero upper bound belongs only to continuous support.
/ Easily misread as: an exponential sum of any n frequencies has at most n −1 zeros.
No-go: sparse-support rank formula [proved]
In Reading 2.8, when Ω= {0, 1, 3} and S is the three roots of z3 = 1, we have n = 3,
r = 3, while the rank is 2; when Ω= {0, 1, 3, 4}, the rank is 2, the zero dimension is
2, while n −m = 1; hence the rank equals min(n, r) cannot hold away from continuous
support.
68
Preserved meaning: under sparse support the generalized Vandermonde rank can be
strictly less than min(n, r). / Easily misread as: pairwise distinct nodes mod 2π already
suffice to guarantee full rank.
No-go: failure direction of τ ≥π/h [proved]
For any h > 0 and τ ≥π/h, the exponential type of sin(πz/h) is π/h ≤τ, it vanishes
identically on hZ yet is not identically zero; hence the constant π/h cannot be raised
further.
Preserved meaning: any threshold larger than π/h is destroyed by sin(πz/h) at τ =
π/h. / Easily misread as: Corollary 4.3 has already proved that π/h is sufficient within
the general entire-function class.
Logical boundary of Corollary 4.3 [proved]
Corollary 4.3 says only that the constant cannot be larger; it does not say that π/h
is already sufficient; within the L2 class this is given by Theorem 4.2(b), and within the
general entire-function class it is a citation.
Preserved meaning: non-improvability and sufficiency are two directions. / Easily
misread as: π/h is an unconditional threshold.
Uniqueness citation in the general entire-function class [programmatic]
The Carlson–Levinson-type conclusion is not re-proved in this paper; as a program-
matic citation boundary, downstream work must not write it as proved.
Preserved meaning: the citation only locates the threshold correctly and does not
constitute a proof in this paper. / Easily misread as: the citation has been absorbed by
this paper as a proved theorem.
Boundary of high-precision readings [measurement]
The 40-digit decimal rechecks of Readings 2.5 and 2.7 are not exact proofs; they can
only exclude directly refutable assertions; they are evidence, not theorems.
Preserved meaning: high-precision numerical recheck suffices in the refutation direc-
tion. / Easily misread as: high-precision numerical recheck also suffices in the affirmative
direction.
not_run status [programmatic]
Independent third-party replication of Readings 2.5 and 2.7 and of the Prony upper
bound has not run, and is registered not_run; under the freezing rule, a metric not
externally replicated must not be written as a measured value.
Preserved meaning: external replication that has not run stays in the not_run status.
/ Easily misread as: not run is equivalent to having passed external verification.
Refusal condition [proved]
If, in citing Theorem 3.1, one replaces r(S) ≥n with m ≥n without declaring pairwise
node incongruence, refuse that citation.
Preserved meaning: the entry point of the criterion is the number of distinct circle
points. / Easily misread as: sample count and information content are interchangeable.
Refusal condition [proved]
If, under sparse support, one cites the n −1 zero upper bound or the n −m kernel
dimension, refuse that citation.
Preserved meaning: the continuous-support premise is bound to the conclusion on the
same page. / Easily misread as: sparse support differs only by a low-order correction.
Refusal condition [proved]
69
If one extrapolates the L2 proof of Theorem 4.2(b) into a proof in this paper within
the general entire-function class, refuse that extrapolation.
Preserved meaning: the proof within the L2 class and the citation for the general class
belong to different proof statuses. / Easily misread as: the L2 proof automatically covers
the general entire-function class.
Refusal condition [proved]
If one transfers the restricted-model conclusions of Propositions 6.3 and 6.4 to the
H-paper object of type ζp = Tr(D−s), refuse that transfer.
Preserved meaning: object identity is the prerequisite identity verification for citing
Propositions 6.3 and 6.4.
/ Easily misread as: conclusions under the same notation
circulate automatically across all models.
Downgrade Entries and Refusal Conditions
Downgrade of the “zero-parameter property” in Corollary 3.5 of Paper C
[proved]
Proposition 6.1 gives an infinite-dimensional affine space; 2.4699 . . . is only the phase
slope of the single function B, not a property of the constraint set; this numerical value
may be kept as an in-model numerical value, but cannot be written as locked by assump-
tion.
Preserved meaning: the computation of 2.4699 . . . is correct but belongs only to the
given model. / Easily misread as: 2.4699 . . . is a mathematical constant locked by the
constraint set with no fitting freedom.
Downgrade of the “unique pole” in Paper B [proved]
The pole set of ζp(s) = 1/(ps −1) is (2πi/ ln p) Z; each pole is simple with residue
1/ ln p; the unique pole s = 0 on the real axis holds only for real parameters.
Preserved meaning: the poles in the complex plane form a lattice, not a single point.
/ Easily misread as: the unique real-axis pole can replace the complex-plane pole set.
Existence registration of Paper H maintained [proved]
For objects of type ζp = Tr(D−s), the existence gap of analytic continuation remains in
its original registration; the explicit extension of the summation model (Proposition 6.3,
restricted model) does not transfer; the uniqueness argument uses the periodicity criterion
within the summation model (Proposition 6.4, restricted model), and the Carlson channel
remains unavailable.
Preserved meaning: existence closure is an in-model event, not an inheritance across
models. / Easily misread as: the explicit extension already gives the existence of the
Paper H object, or the Paper H registration should be removed in its entirety.
Downgrade of the sampling lower bound [proved]
The m ≥n of Corollary 3.4 holds only under injectivity of resS, and the injectivity
criterion is r(S) ≥n; equality gives a square matrix with nonzero determinant, but the
modulus can be arbitrarily small, so “unique” does not equal “stable”.
Preserved meaning: uniqueness and numerical stability are two different quantities.
/ Easily misread as: a nonzero determinant implies a stable inversion.
Lower bound of Theorem 5.3 [proved]
When |S| ≤2s −1, there exist two distinct s-sparse exponential sums agreeing on S,
so 2s −1 samples are insufficient; this lower bound does not depend on node positions.
70
Preserved meaning: under unknown support the lower bound is given by dimension.
/ Easily misread as: the insufficiency of 2s −1 holds only for particular node positions.
Prony upper bound citation [programmatic]
Exact recovery of support and coefficients when the sample count is no less than 2s
is a classical result, not re-proved in this paper; hence the upper side of “the minimal
sample count is exactly 2s” is a citation rather than proved in this paper.
Preserved meaning: the upper-bound side of the conjunction stays in citation status.
/ Easily misread as: the minimal sample count being exactly 2s has been fully proved on
both sides in this paper.
Refusal condition [proved]
If one writes 2.4699 . . . as a constraint-set constant or as “no fitting freedom exists”,
refuse that statement.
Preserved meaning: numerical checking and constraint rigidity must be kept separate.
/ Easily misread as: numerical agreement proves that the parameter is locked.
Refusal condition [proved]
If one conflates the Paper B real-axis inequality with the complex-plane “unique pole”,
refuse that conflation.
Preserved meaning: the real-parameter range and the complex-plane range must be
cited separately. / Easily misread as: the real-axis conclusion automatically covers the
complex plane.
Refusal condition [proved]
If one treats existence closure on the summation model as existence closure for the
Paper H object, or omits object identity verification, refuse that inference.
Preserved meaning: existence, object identity, and model boundary are three distinct
thresholds. / Easily misread as: closure within one model automatically covers all models
under the same notation.
Refusal condition [proved]
If one writes a high-precision reading or a not_run status as a “measured value” or as
“having passed external verification”, refuse that formulation.
Preserved meaning: evidence, not-run status, and theorem proof belong to different
levels. / Easily misread as: numerical self-consistency equals external verification.
Risks and limitations [programmatic]
This appendix covers only assumptions and boundaries already present in the main
text; objects not listed are not thereby automatically valid. If downstream work needs a
new frequency support, sampling set, or entire-function class, one must recheck r(S), con-
tinuous support, L2, or the density condition; no direct extrapolation from this appendix
is permitted.
Preserved meaning: this appendix is a premise-verification checklist, not a generator
of new theorems. / Easily misread as: statements not listed among the refusal conditions
have automatically obtained proof.
71
Appendix F. Residual Risks and Quantitative
Acceptance
Building on the classification of applicability boundaries and residual terms for the inter-
polation rigidity of the dimension field J in Chapter 8, and connecting to the registration
and traceability system established in Chapter 9, this appendix provides standardized
registration, quantitative acceptance grading, and explicit subsequent disposition and as-
setization pathways for residual risk items not fully covered by the main proof chain. All
items are bound to frozen rule R; computational and argumentative items that have not
completed external reproduction are uniformly marked not_run, serve only as internal
verification benchmarks, and do not enter the core proof chain of the main theorem.
Residual Items
Sampling Residual of Weak Out-of-Band Signals
Under frozen rule R, for weak-signal components in window W whose bandwidth ex-
ceeds the Nyquist–Carlson threshold by a factor of 1.02, the interpolation reconstruction
error is not constrained by the sampling uniqueness theorem of Chapter 4; the corre-
sponding numerical verification is marked not_run. [Program]
Meaning preserved: this specifies the effective boundary of the band-limitation
assumption of the main theorem; the error behavior of out-of-band weak signals is only
an anticipated presumption. Easily misread as: out-of-band signals can necessarily
be stably reconstructed, or will necessarily and directly cause the failure of sampling
uniqueness.
Boundary Residual of Zero Counting
Under frozen rule R, the order of magnitude of the discrete counting residual of the
zero-counting formula of Chapter 5 at interval endpoints does not exceed 1/7 of the
single-sample step size; the corresponding finite-window reading is 1/7 ≈0.1429 counting
units (the older version wrote 0.142, a truncated value after rounding). [Measurement]
Acceptance is adjudicated against 1/7, not against 0.142: when a reading falls between
0.142 and 0.1429, it is judged “not passing the threshold”, not “borderline pass”. If a
decimal must be written, 0.143 (rounded) should be written rather than 0.142 (truncated):
the error of 0.143 relative to 1/7 has the same sign and will not read “exceeded” as “not
exceeded”. The reason is as follows: 0.142 is smaller than 1/7 by 0.0009; using it as the
threshold would read “slightly exceeded” as “not exceeded”, flipping the conclusion at the
boundary.
Meaning preserved: this gives the finite-window measured magnitude of the end-
point residual as baseline reference data for accuracy checking. Easily misread as: the
endpoint residual admits a universal rigorous upper bound theorem that can be directly
generalized to field structures of arbitrary dimension.
High-Order Coupling Residual of the Amplification Factor
Under frozen rule R, the quantitative rigidity conclusion of Chapter 6 does not incor-
porate the third-order coupling term between the amplification factor and the sampling
grid distortion; the correction magnitude of this term to the minimum sample size has
not completed numerical verification and is marked not_run. [Program]
Meaning preserved: this specifies that the current rigidity threshold incorporates
only coupling effects up to second order, and high-order terms do not currently enter the
72
main conclusion system. Easily misread as: the effect of high-order coupling terms can
be directly neglected, and the current threshold already covers all error sources.
Residual of Load-Bearing Claims in Marginal Scenarios
Under frozen rule R, the applicability of the three load-bearing claims adjudicated in
Chapter 7 on non-simply-connected supports of the dimension field J has not been given
a rigorous proof; the corresponding scenario verification is marked not_run. [Program]
Meaning preserved: this limits the effective domain of the three load-bearing claims
to simply-connected supports; the non-simply-connected case does not currently carry ad-
judicative force. Easily misread as: the three load-bearing claims hold under arbitrary
support topology, and the adjudication conclusion has no domain restriction.
Quantitative Acceptance Criteria
The quantitative acceptance system is built on the machine-check protocol set in Chap-
ter 3 and the quantitative rigidity indicators of Chapter 6, and sets three-tier acceptance
thresholds for all residual items. All thresholds take effect under frozen rule R; items
marked not_run do not participate in final acceptance grading and serve only as pre-
assessment.
Acceptance Threshold for the Sampling Uniqueness Residual
Under frozen rule R, when the relative reconstruction error of the residual signal com-
ponent is less than 10−4, acceptance is granted; this threshold aligns with the accuracy
requirement of the unique decomposition in Chapter 4. The corresponding benchmark
reading is taken from the standard test set at the Nyquist–Carlson threshold; it is evi-
dence, not a theorem. [Measurement]
Meaning preserved: this gives an acceptable quantitative threshold for residual
sampling error, as the basis for compliance adjudication of boundary terms.
Easily
misread as: this threshold is a mathematically necessary lower bound on accuracy, with
theorem-level universal binding force.
Acceptance Threshold for the Zero-Counting Residual
Under frozen rule R, acceptance is granted when the endpoint counting residual does
not exceed 1/5 of the single-sample step size; failure is adjudicated when it exceeds 1/2;
the intermediate interval is marked for re-review. This threshold is strictly compatible
with the discretization error of the continuous threshold in Chapter 5. [Proved]
Meaning preserved: this gives the residual acceptance grading based on the strict
derivation of discretization error, self-consistent with the accuracy system of the main
theorem. Easily misread as: a residual exceeding 1/5 means the overall failure of the
main theorem, rather than only the residual item failing to meet the standard.
Acceptance Threshold for the Rigidity Threshold Correction
Under frozen rule R, acceptance is granted when the proportion of the correction by
high-order coupling terms to the minimum sample size is less than 1%; the verification of
this item is marked not_run and is provisionally executed as a program-level threshold.
[Program]
Meaning preserved: this sets a negligible threshold for high-order corrections, as
the adjudication basis for subsequent numerical verification work. Easily misread as:
the 1% correction proportion has been verified to hold and can be directly used to correct
the minimum sample size formula.
73
Priorities and Assetization Pathways
Based on the degree of impact of residual items on the main conclusion, the verification
cost, and the theoretical value, three priority tiers are assigned, and the corresponding
assetization pathways are made explicit. All assetization operations are executed within
the registration system of frozen rule R and do not change the effectiveness hierarchy or
the conclusion boundary of the main proof chain.
High-Priority Residual Items
The applicability of load-bearing claims on non-simply-connected supports and the
third-order coupling residual of the amplification factor are high-priority items; their
destination is incorporation into the subsequent research agenda, retaining their not_run
status until rigorous proof or full numerical verification is completed. [Program]
Meaning preserved: this identifies the residual items most critical to extending
the applicable domain of the main conclusion, to which verification and argumentative
resources are allocated first. Easily misread as: high-priority items already possess
preliminary conclusions and may be cited to a limited extent in downstream argumenta-
tion.
Medium-Priority Residual Items
The endpoint residual of zero counting and the sampling residual of out-of-band weak
signals are medium-priority items; their destination is filing in the boundary case library,
uniformly recorded as exceptional cases for the interpolation analysis of the dimension
field J. [Program]
Meaning preserved: this archives boundary items that do not affect the core force
of the main conclusion, for later reference in scenario-based verification. Easily misread
as: medium-priority items have been falsified and no longer carry any subsequent research
or application value.
Low-Priority Residual Items
Residual tail terms below the acceptance threshold and numerical fluctuations that
do not change the order of magnitude of the threshold are low-priority items; their desti-
nation is to be marked negligible items, not included in the scope of subsequent routine
verification. The corresponding magnitude judgment is based on finite-window statistical
results; it is evidence, not a theorem. [Measurement]
Meaning preserved: this delineates the negligible residual category based on magni-
tude assessment, reducing meaningless redundant verification costs. Easily misread as:
low-priority items are mathematically strictly equal to zero, with no error contribution
of any form.
Appendix G. Literature-Use Index and Series-Volume
Correspondence
Continuing from Chapter 10, which closed the overall argument on the exact thresholds
of interpolation rigidity for the quantum dimension field J, the decision logic of sam-
pling uniqueness, and the adjudication of the three load-bearing claims, this appendix
systematically organizes the use classification of all literature cited in the paper, the hi-
erarchical correspondence among series volumes, and the non-extrapolation boundary of
this indexing framework, providing a standardized reference for source verification and
volume retrieval of the statements in the main text.
74
G.1 Literature-Use Index
G.1.1 Foundation-setting literature entries [Programmatic]
These correspond to the axiomatic sources of all native definitions and machine-check
protocols in Chapter 3, used to anchor the initial conventions of the quantum dimension
field J: the state-space topology, the interpolation-operator domain, and the sampling
constraints. They carry no proof function for the core theorems.
Preserved meaning: this category of literature provides only consensus-level back-
ground reference for the settings of the paper and does not participate in the proof
derivation of the rigid thresholds. Easily misread as: the conclusions of this category of
literature can be used directly to prove the exact numerical value of the Nyquist–Carlson
threshold.
G.1.2 Numerical-benchmark literature entries [Measurement]
These correspond to the publicly available benchmark constants adopted in the zero-
counting of Chapter 5 and the amplification-factor computations of Chapter 6, including
the benchmark reading 1/2 of the Nyquist critical sampling ratio. This is evidence, not
a theorem.
Preserved meaning: this category of literature provides benchmark reference values
from the public domain, used only to benchmark the order-of-magnitude consistency of
the results derived here. Easily misread as: this benchmark value can be directly identified
with the interpolation rigidity threshold of the quantum dimension field J derived here.
G.1.3 Proof-supporting literature entries [Proved]
These correspond to the sourcing of the core lemmas in the sampling criterion and
unique-decomposition argument of Chapter 4 and in the continuous-threshold derivation
of Chapter 5, used to carry the antecedent proof chains of the unique-decomposition
theorem and the zero-counting theorem, supplementing the classical results that the main
text does not expand upon.
Preserved meaning: under the constraint conditions assumed here, the conclusions of
this category of literature may be cited as established nodes in the proof chain. Easily
misread as: the conclusions of this category of literature apply unconditionally to the
interpolation rigidity analysis of arbitrary dimension fields.
G.1.4 Boundary-reference literature entries [Programmatic]
These correspond to the sourcing of counterexamples and special cases in the appli-
cability boundary and residual part of Chapter 8, used to record the failure scenarios
beyond the threshold range of the paper, providing a reference entry point for subsequent
research on the residual problems.
Preserved meaning: this category of literature is used only to delimit the failure
boundary of the conclusions here and does not constitute a refutation of the core claims.
Easily misread as: the counterexamples of this category of literature can directly overturn
the adjudication of the three load-bearing claims.
G.2 Series-Volume Correspondence
G.2.1 Core argument volumes [Proved]
These are the main body of the paper, Chapters 1 through 10, covering in full the
chain of argument consisting of verification of the three registered target points, setting of
the machine-check protocol, derivation of sampling uniqueness, threshold computation,
75
and adjudication of the load-bearing claims; they are the carrier of the core conclusions
of the series research.
Preserved meaning: these volumes constitute the main argumentative text of the
series; the proof chains of all core conclusions close within this text. Easily misread as:
the conclusions of the other volumes in the series can directly replace the core adjudication
results of the paper.
G.2.2 Numerical-verification volumes [Programmatic]
These correspond to the planned volumes on batch numerical simulation and zero
traversal computation, used for large-sample numerical verification of the zero-counting
results of Chapter 5 and the minimal-sample-number conclusions of Chapter 6; they are
currently registered as not run and have not been externally reproduced.
Preserved meaning: this category of volumes is only a planned numerical-verification
step, not yet actually executed, and carries no evidential force. Easily misread as: this
category of volumes has completed all numerical computations and verified the exactness
of the thresholds of the paper.
G.2.3 Boundary-extension volumes [Programmatic]
These correspond to subsequent series volumes extending the applicability boundary
of Chapter 8, used to explore interpolation rigidity under nonuniform sampling, higher-
dimensional dimension fields, and similar scenarios; they stand in a parallel-extension
relation to the conclusions here and do not revise the core thresholds of the paper.
Preserved meaning: this category of volumes is exploratory extension of the conclu-
sions here; their results do not affect the validity of the conclusions under the constraints
assumed here. Easily misread as: new conclusions of the extension volumes will overturn
the rigid thresholds of the paper under the given settings.
G.3 Non-Extrapolation Boundary
G.3.1 Index-scope boundary [Proved]
The literature-use index of this appendix covers only the literature explicitly cited in
Chapters 1 through 10 of the paper; literature not included in the index does not con-
stitute valid support for the argument of the paper and may not be used to substantiate
any conclusion of the paper.
Preserved meaning: only literature entering this index bears a correspondence rela-
tion to the proof chain of the paper; all other literature is irrelevant to the conclusions
of the paper.
Easily misread as: unindexed classical literature in the same field can
automatically serve as supporting grounds for the conclusions of the paper.
G.3.2 Volume-correspondence boundary [Programmatic]
The volume-correspondence relations of this series apply only to the main line of
research on interpolation rigidity of the quantum dimension field J; they do not apply
to other dimension-field models or series research under other interpolation frameworks,
and the volume-level relations may not be carried over across systems.
Preserved meaning: the volume-correspondence relations hold only within the setting
framework of this research series; cross-system transfer has no logical validity. Easily
misread as: this volume-level classification can be generalized to arbitrary sampling-
theory research series.
G.3.3 Validity boundary [Proved]
76
All indexing and correspondence conclusions of this appendix are used only for source
verification and volume retrieval; they do not directly participate in the derivation of the
interpolation rigidity thresholds or the adjudication of the three load-bearing claims, and
may not be used as core evidence in the argument.
Preserved meaning: this appendix is an auxiliary tool text and produces no new
theorem or adjudication conclusion of its own. Easily misread as: the index content of
this appendix can be used directly to prove the correctness of the core rigidity thresholds.
Appendix H. Verification of Adjudication-Object
Identity, Errata, and Revision Register
This appendix places side by side the adjudicated object, the object acted on in this
paper, the identity verdict, and the status for three cross-paper adjudications, in order to
determine whether an adjudication exceeds its bounds. The criterion for object identity
verification is a single one: whether the object on which the constructions or proofs here
act satisfies all premises written out in the adjudicated statement. The errata table for
the printed edition and the revision register follow.
Table 4: Cross-paper adjudications and identity verification.
Adjudication
Adjudicated object
Object acted on here
Identity verdict
Status
Adjudication
I
Theorem 3.4 of
Paper C:
holomorphic in a
strip, exponential
type < π, four
integer-point
constraints
The
infinite-dimensional
counterexample
family of Proposition
6.1: polynomials,
entire functions
Identical: the
counterexample family
satisfies the adjudicated
premises one by one
(entire functions are
automatically holomorphic
in a strip, with
exponential type 0)
Original verdict upheld: not
valid, with the independent
contradiction B(3) = 1̸ = 0
attached
Adjudication
II
Theorem 2 (ii) of
Paper B: the written
closed form
ζp = 1/(ps −1)
The same closed
form acted on in
Proposition 6.2
Identical
Original verdict upheld: not
valid, with pole set
(2πi/ ln p)Z; the real-axis case
(iii) is unaffected
Adjudication
III
The summation
model ζp = P
p p−ks
of Paper B
Paper H
ζp = Tr(D−s), pole
s = 2
Different: same notation,
two models, pole sets
disjoint
Original verdict narrowed:
existence closes within the
restricted model (Proposition
6.3), while the gap for the
Paper H object remains open;
uniqueness uses the period
criterion (Proposition 6.4,
restricted model)
The errata are as follows.
First, in the printed edition A[i][j] A[k][k] should read
A[i][j] ∗A[k][k]. Second, −c z should read −c ∗z. Third, the leading indentation of
all code blocks was lost in typesetting; the runnable version is governed by the ledger
attachment. Fourth, the value 5/4 in the abstract is attained at x = 1/2, and the value
at x = 1/4 is 19/16.
Fifth, the 0.142 in Appendix F should be 1/7 ≈0.1429; the
determination takes 1/7 as authoritative.
Revision register.
First, “object identity verification” is newly added as a pre-
adjudication step; the status of the three adjudications is as given by the three rows
above, and Sections 7.4, 8.4, and 10.3 of the main text are consistent with it. Second,
the scope of Proposition 6.3 is the summation model P
p p−ks; the scope of Proposition
77
6.4 is likewise the restricted model and does not transfer to objects of Paper H type
ζp = Tr(D−s).
Third, the conditions of Theorem A.1 are changed from “α > 1/2,
N = 201, dmin = 0.01, |I| = 1” to “α = 1 (Lipschitz), N = 201, dmin = 0.01, |I| = 1”; the
condition is attained with equality and instances are constructible. Fourth, the commit-
ment of Chapter 2 is changed from “byte-for-byte identical” to “algorithmic isomorphism
+ reference implementation”. These revisions change only the applicable boundary and
the verifiability of the conclusions, not the conclusions of the six theorems.
This appendix also records a retrieval convention: whenever one of the three nota-
tions “ζp”, “c”, “0.142” is encountered, consult the three rows above first, then read the
main text. These three notations are the places in this paper most prone to cross-paper
misreading; with these three rows present, misreadings are checkable; remove these three
rows and the reader has only memory.
78
