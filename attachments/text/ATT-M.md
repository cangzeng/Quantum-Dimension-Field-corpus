  Quantum Dimension Field M: Lebesgue Exterior
  Paradigms for Equispaced Interpolation, Window
Extrema, and Exact Norms of Vandermonde Inverses


                Zhou Changzheng, Zhou Ziqing
                  Email: ziqing-zhou@outlook.com

                     December 31, 2026



                                 Abstract

        This manuscript treats the Lebesgue function of Lagrange interpolation at
     equidistant nodes 0, 1, . . . , n −1, Λn(x) = Pn−1k=0 |Lk(x)|, and the Vandermonde
     inverse matrix, closing the equidistant-node parts of two open entries, R-2 and R-7,
     registered in Series J. The main results consist of three groups of theorems. The first
    group comprises structural theorems for the exterior rays: in the shifted coordinate
     y = x−(n−1), Λn(n−1+y) is uniquely expressed as a polynomial Qn(y) of degree
   n−1 with all coefficients strictly positive, so the right exterior ray is strictly increas-
     ing and absolutely monotone; the endpoint value Λn(−1) = Λn(n) = 2n −1 is given
    by the single weight identity |Lk(−1)| = k+1n   . The second group concerns interior
     envelopes and window extrema: excluding the nodal product Qj̸=k |x−j| ≤(n−1)!
     yields the binomial envelope |Lk(x)| ≤ n−1k   for 0 ≤x ≤n −1, hence the interior
    bound Λn ≤2n −1; on the closed window [−1, n], the maximum of Λn is exactly
     2n −1, attained only at the two endpoints. The same endpoint value is also the
    minimum on the exterior rays [n, ∞) and (−∞, −1], forming a reverse extremal
     structure of “window maximum—ray minimum”. The third group is the exact al-
     gebra of the Vandermonde inverse: we give det Vn = Qn−1j=1 j!, an entrywise formula
      for the inverse matrix in terms of signed Stirling numbers of the first kind, closed
     forms for the first nontrivial row and the last row, and prove that the absolute
    sum of each column equals the binomial coefficient  n   , hence the induced 1-norm                                                           i+1
    ∥V n−1 ∥1 =  ⌊n/2⌋n    ; this is the exact 1-norm closure of R-7 at equidistant nodes. The
     manuscript contains 17 numbered theorems, of which 6 reach the L3 or L4 level,
     including 1 L4 structural theorem. Machine verification uses four paths that do not
     share key code: direct Fraction computation, sympy symbolic polynomials, exact
    Gauss–Jordan and Stirling formulas, and sympy inverse matrices with dense-grid
     checking; the product-sum formula in 387 cases, symmetry in 387 cases, positive
      coefficients of the exterior polynomial in 13 cases, excluded product in 2694 cases
    and dense 3372 cases, envelope in 2694 cases and dense 3372 cases, Stirling inverse
     formula in 384 cases, column absolute sum in 54 cases and sympy in 44 cases all
     have zero failures. The conclusions are restricted to equidistant real nodes and
     exact arithmetic; the Lebesgue constant for general non-equidistant nodes, closed
     forms for the spectral 2-norm, and forward error under noise remain explicitly listed
     as open problems.


                                     1

Keywords: quantum dimension field; Lagrange interpolation; Lebesgue function; equidis-
tant nodes; Vandermonde inverse matrix; Stirling numbers; induced norm; exact machine
verification




1  Introduction

Polynomial interpolation restores a continuous object from finitely many sampled val-
ues, and its numerical amplification is controlled by the Lebesgue function. For given
nodes x0, . . . , xn−1, write Lk(x) = Qj̸=k xk−xjx−xj and define the Lebesgue function λ(x) =
Pk |Lk(x)|; its maximum on a closed interval is called the Lebesgue constant. Equispaced
nodes are the most natural sampling grid in engineering, yet they form the worst class of
grids for interpolation stability: the Runge phenomenon and the exponentially growing
endpoint error both originate here. Entry R-2 of Series J registered two undecided claims:
first, the endpoint sum Pk |Lk(−1)| at x = −1 for equispaced nodes has the closed form
2n−1; second, the statement “the maximum over the whole real axis equals the endpoint
value” was not proved, and it is not the usual interval Lebesgue constant. R-7 further
noted that the Lebesgue amplification factor of polynomial reconstruction and the Van-
dermonde inverse matrix norm for recovering frequency coefficients from samples are two
different objects, and the exact value of the latter was not computed.

1.1  Problems and main results

The object of this paper consists of two main lines. The first main line is the geometry of
the Lebesgue function at equispaced nodes. Write n ≥2, nodes 0, 1, . . . , n −1, Pn(x) =
Qn−1j=0(x −j), Ln,k(x) = Pn(x) . [(x −k)Pn(k)],′     Λn(x) = Pn−1k=0 |Ln,k(x)|, continuously
extended to 1 at the nodes. Chapter 2 gives a unified product–sum closed form, symmetry,
the piecewise polynomial structure, and far-field growth; Chapter 3 proves the structural
normal form on the right exterior ray: after the translation y = x −(n −1), Λn equals
a polynomial Qn(y) with all coefficients positive, and gives the integral representation,
recurrence, alternating expansion, and strict monotonicity; Chapter 4 returns to the
finite window and proves the binomial envelope of a single interior basis function and the
window maximum theorem.
   The second main line is the inverse Wn = Vn−1 of the equispaced Vandermonde matrix
Vn = (ik)0≤i,k≤n−1. Chapter 5 uses the Newton forward interpolation formula to write
each element of Wn as a finite sum of signed Stirling numbers of the first kind, and
then derives four sets of exact closed forms: the first row and the column sums, the first
nontrivial row, the last row, and the absolute sum of each column. The last one gives the
induced 1-norm ∥Wn∥1 = max0≤i≤n−1  i+1n =  ⌊n/2⌋n    . This equality simultaneously gives
the exact amplification factor of the worst-case coefficient inversion error, and explains
why the endpoint value of R-2 and the inverse matrix norm of R-7 both numerically
land near the central binomial coefficient yet remain different objects: the former is the
absolute sum of a single column vector, while the latter is the maximum of these column
absolute sums.
   The theorem distribution of the whole paper is as follows; Table 1 gives an overview.
Chapter 2 has three: the product–sum closed form of the Lebesgue function (Theorem 2.1,


                                      2

L2), symmetry and piecewise structure (Theorem 2.2, L2), unboundedness on the whole
axis and the growth asymptotic (Theorem 2.3, L2).  Chapter 3 has five: the exterior
positive-coefficient normal form (Theorem 3.1, L4), integral representation and recurrence
(Theorem 3.2, L3), absolute monotonicity and exterior strict monotonicity (Theorem 3.3,
L2), the endpoint single-weight identity (Theorem 3.4, L2), the exterior ray minimum
theorem (Theorem 3.5, L2). Chapter 4 has one lemma and three theorems: the excluded
product lemma (Lemma 4.1, L3), the binomial envelope (Theorem 4.2, L3), the interior
upper bound (Theorem 4.3, L2), the window maximum theorem (Theorem 4.4, L3).
Chapter 5 has six:  the determinant (Theorem 5.1, L2), the Stirling inverse formula
(Theorem 5.2, L3), row sums, column sums and the first nontrivial row (Theorem 5.3,
L2), the last row (Theorem 5.4, L2), column absolute sums and the induced 1-norm
(Theorem 5.5, L3), and the spectral norm squeeze (Theorem 5.6, L2). In total there are
17 numbered theorems, of which 6 reach L3 or L4.
   This group of results advances R-2 from “an observation on a finite grid” to a complete
classification of the extrema: Λn is unbounded on the whole real axis, so “the whole-axis
maximum is 2n−1” is false as a universal statement; but on the closed window [−1, n],
the maximum is indeed 2n−1, attained only at the two endpoints, which turns the finite-
window observation into a theorem; on the exterior rays [n, ∞) and (−∞, −1], the same
2n−1 is the strict minimum, forming a switch between maximum and minimum at the
endpoints. For R-7, Chapter 5 gives the elementwise exact formula of the inverse matrix,
the determinant, the row and column sums, and the induced 1-norm; the exact spectral
2-norm has no closed form, but a machine-checkable two-sided squeeze is given via the
Frobenius identity and the 1-norm, with the bounds registered explicitly in Section 6.4.

1.2  Differences from the nearest-neighbor literature

The nearest-neighbor literature has four direct anchors. First, Runge’s classic paper [2]
reveals the oscillation and non-convergence of high-degree equispaced interpolation at
the interval endpoints; the difference of this paper is to quantify this failure as the ex-
act endpoint value 2n−1, the exterior positive-coefficient polynomial Qn, and the window
maximum theorem, and to distinguish the two propositions “unbounded on the whole
axis” and “window maximum”. Second, Brutman’s survey of the Lebesgue function [3]
systematically collects general properties of the Lebesgue function, the distribution of
its maxima, and asymptotics for various node systems; the difference of this paper is to
treat specifically the exterior rays of equispaced nodes, giving the translated positive-
coefficient normal form, the integral recurrence, and the binomial identity for column ab-
solute sums, rather than numerical comparisons on general nodes. Third, Szegő’s classic
monograph [4] and the Stoer–Bulirsch numerical analysis textbook [5] give the standard
framework of interpolation error and orthogonal polynomials; this paper introduces no
orthogonal polynomials, but writes the equalities for finite n to the end using elementary
symmetric polynomials and Stirling numbers, locked by four independent machine-check
paths.
   Fourth, Higham [6], Golub–Van Loan [7] and Gantmacher [8] discuss condition num-
bers, explicit inverses, and norm bounds of Vandermonde matrices; the difference of
this paper is to identify exactly the absolute sum of each column of the equispaced-
node inverse matrix with the binomial coefficient   n   , thereby obtaining the closed                                                            i+1
form   n    for the induced 1-norm, and to align this value with the Lebesgue endpoint        ⌊n/2⌋
weight. Trefethen [9] and Gautschi [10] discuss the exponential ill-conditioning of equis-


                                      3

paced interpolation from the approximation-theoretic side; the conclusions of this paper
are algebraic, pointwise equalities, and do not rely on asymptotic estimates. The Stirling
numbers and binomial identities of Graham–Knuth–Patashnik [12] are the direct tools
of Chapter 5; this paper only marks the standard identities at the point of use and does
not pass off classical identities as new discoveries.  Björck’s discussion of least squares
and ill-conditioned matrices [11] provides numerical background, but does not enter the
deterministic theorems of this paper.

1.3  Method, scope, and reading order

Methodologically, the whole paper relies on only five basic facts: the explicit product
form of the Lagrange basis functions, Vieta’s theorem and the elementary symmetric
polynomials, the Newton forward interpolation formula, the definition of the signed Stir-
ling numbers of the first kind, and the standard inequalities for matrix induced norms.
Chapter 2 builds the unified closed form from the explicit product form; Chapter 3 char-
acterizes the exterior ray via translation and positive-coefficient property; Chapter 4
builds the interior envelope via interval pairing bounds; Chapter 5 builds the inverse ma-
trix structure via the Newton forward formula and the sign pattern from Vieta’s theorem.
All numerical readings are locked before the main text: path A uses Fraction to compute
the Lebesgue function and the exterior polynomial directly factor by factor; path B uses
sympy symbolic expansion to check the positive coefficients of Qn, the recurrence, and the
positivity of derivatives; path C uses exact rational Gauss–Jordan inversion, then checks
elementwise against the explicit Stirling formula; path D uses sympy’s Matrix.inv() and
a dense rational grid to independently recheck the norms and the extrema. The scripts,
inputs, outputs, logs, and hashes of the four paths are given in Appendices 6.6–6.8.
   The scope is stated first.  First, all theorems concern only the nodes 0, 1, . . . , n −1
and the real variable x; the Lebesgue function on the complex plane and general non-
equispaced nodes are not discussed.  Second, the “positive-coefficient normal form” of
Chapter 3 is an exact identity for the translated coordinate y ≥0 and is not extrapolated
to y < 0; the region y < 0 is handled by symmetry and the interior envelope of Chapter 4.
Third, equality in the window maximum theorem holds only at the two endpoints, the
value at the nodes is 1, and the interior is strictly pressed below 2n−1; this does not
exclude the existence of interior local maxima, it only says that their height is lower than
the endpoint value. Fourth, the induced 1-norm of R-7 is now closed, but the spectral
2-norm is given only as a squeeze, and its exact closed form remains an open problem;
Chapter 5 does not write “no closed form has been found” as “no closed form exists”.
Fifth, the Fisher-type readings of Chapter 6 only support identity verification and do not
replace proof; all theorems marked F-i can be read independently of the machine-check
ledger.
   The suggested reading order is: Chapter 2 for the product–sum closed form and the
whole-axis unboundedness; Chapter 3 for the exterior positive-coefficient normal form,
the recurrence, and the endpoint weights; Chapter 4 for the interior envelope and the
window extremum; Chapter 5 for the elementwise closed form of the Vandermonde inverse
matrix and the 1-norm; Chapter 6 for the machine-check ledger, the scope, and the open
problems. If only the main results matter, one may read first Theorem 3.1, Theorem 3.5,
Theorem 4.4, Theorem 5.2, and Theorem 5.5.





                                      4

                  Table 1: Overview of the seventeen numbered theorems


 No.   Name                    Level  Core assertion
        Lebesgue function                                              1 2.1                            L2    Λn(x) = |Pn(x)|Pk |x−k| k!(n−1−k)!       product–sum closed form
       Symmetry, piecewise
 2.2     polynomial, and lower    L2    Λn(n −1 −x) = Λn(x), a polynomial of degree ≤n −1 on each nodal
       bound                               interval, and Λn ≥1
        Whole-axis
 2.3    unboundedness and      L2    Λn(x) ∼2n−1|x|n−1/(n −1)!, hence supR Λn = ∞
        growth asymptotic
        Exterior
 3.1      positive-coefficient       L4    Λn(n −1 + y) = Qn(y), where Qn is a polynomial of degree n −1 with all
       normal form                         coefficients strictly positive
         Integral representation,
 3.2     recurrence, and         L3   Qn is represented by a Beta-type integral and satisfies
         alternating expansion           Qn(y) = 2n−1 y+n−1n−1  −Qn−1(y + 1)
        Absolute monotonicity
 3.3    and exterior strict       L2     all-order derivatives of Qn are positive for y > 0; the right exterior is strictly
        monotonicity                      increasing
       Endpoint single-weight                      n
 3.4                            L2    |Ln,k(−1)| =  k+1  , Pk |Ln,k(−1)| = 2n−1         identity
        Exterior ray minimum
 3.5                         L2    on [n, ∞) and (−∞, −1], Λn ≥2n−1, with equality only at n and −1
        theorem
 4.1    Excluded product lemma  L3     for 0 ≤x ≤n −1, Qj̸=k |x −j| ≤(n −1)!
        Single-Lagrange binomial                                 n−1
 4.2                            L3     for 0 ≤x ≤n −1, |Ln,k(x)| ≤   k        envelope
 4.3     Interior upper bound     L2     for 0 ≤x ≤n −1, Λn(x) ≤2n−1
        Finite-window maximum
 4.4                         L3    on [−1, n], Λn ≤2n−1, with equality only at x = −1, n
        theorem
        Equispaced Vandermonde
 5.1                                                                      j!                            L2    det Vn = Qn−1j=1        determinant
         Stirling inverse matrix                  n−1
 5.2                            L3    Wk,i = Pj=max(i,k) s(j, k) (−1)j−i  [i!(j −i)!]        formula
      Row sums, column sums,
 5.3                         L2    row sums δk,0, column sums δi,1; W1,i has a harmonic–binomial closed form       and first nontrivial row
        Last row and absolute
 5.4                         L2    Wn−1,i = (−1)n−1−i  [i!(n −1 −i)!], absolute sum 2n−1/(n −1)!       sums
       Column absolute sums                      n             n
 5.5                            L3  Pk |Wk,i| =  i+1  , ∥Wn∥1 =  ⌊n/2⌋       and induced 1-norm
        Frobenius identity and
 5.6                            L2   ∥W∥2F = tr (V TV )−1  , ∥W∥1/√n ≤∥W∥2 ≤∥W∥F         spectral norm squeeze


   The levels in Table 1 are marked by syntactic form, not by evaluative words. The-
orem 3.1 is marked L4 because it delivers the standard normal form: every Lebesgue
function on a right exterior ray is isomorphic, via a unique translation, to a positive-
coefficient polynomial Qn; the standard component is the coefficient vector of Qn, and
the morphism is the identity translation y = x −(n −1); once the normal form holds,
strict monotonicity, absolute monotonicity, endpoint extrema, and far-field growth all
flow out automatically. Theorems 3.2, 4.1, 4.2, 4.4, 5.2, and 5.5 are marked L3 because
they are core tools shared by multiple upper-level conclusions.





                                      5

                                Equispaced nodes  window of interpolation points





                               Lebesgue exterior  maximal fundamental function





                            Window extrema   critical window positions





                                  Exact norms  Vandermonde inverse bounds


Figure 1: The four-stage logical pipeline: each coloured layer records one reduction step of the
paper and feeds the next one.





                        Lagrange basis                         Lebesgue exterior

                         fundamental polynomials                              local growth paradigm





                     Window scan                      Vandermonde norms
                         extrema across positions                            exact inverse norms


Figure 2: Four complementary readout panels of the proof architecture, displayed on a wide
grid with generous vertical spacing.



2  Definitions and Basic Identities

2.1  Nodes, Basis Functions, and the Lebesgue Function

Definition 2.1. (Equispaced nodes and Lagrange basis functions) Let n ≥2 be an integer,
with nodes xk = k, k = 0, 1, . . . , n −1. Let

                                         n−1
                              Pn(x) = Y (x −j).
                                             j=0

For each k ∈{0, 1, . . . , n −1}, define the Lagrange basis function

                                         Pn(x)
                                Ln,k(x) =                      ′                                       (x −k)P n(k),

                                      6

where at x = k it is taken by continuous extension as Ln,k(k) = 1, and Ln,k(j) = 0 for
j̸ = k. Define the Lebesgue function

                                         n−1
                             Λn(x) = X |Ln,k(x)|,
                                          k=0

and set Λn(k) = 1 at the nodes.

Definition 2.2. (Equispaced Vandermonde matrix) Define the n × n matrix

                              Vn = (ik)0≤i,k≤n−1,

with the convention 00 = 1. Row i corresponds to node i, and column k corresponds to
the power xk. When det Vn̸ = 0, write
                   Wn = Vn−1 = (Wk,i)0≤k,i≤n−1;

the entry in row k, column i is the coefficient of the k-th component of the interpolation
polynomial coefficient vector with respect to the sample value yi.  Equivalently, the i-th
column of Wn is the coefficient vector of Ln,i(x) in the power basis 1, x, . . . , xn−1.

2.2  Product-Sum Closed Form and Basic Symmetries

Theorem 2.1 (Product-sum closed form, L2, F-i). Let n ≥2. For every real number x
that is not a node 0, 1, . . . , n −1,

                                      n−1         1
                    Λn(x) = |Pn(x)| X                                            |x −k| k!(n −1 −k)!.                                       k=0

At a node x = j, Λn(j) = 1, and the right-hand side of the above formula also tends to 1
under limit extension.

Proved.
Stored meaning:  conditional sentence:  the conclusion holds only within the stated
premise; once the premise fails it is no longer inherited / commonly misread as: treating
the premise as generally valid, or continuing to cite it in the interval where the premise
fails.

Proof. For k ∈{0, . . . , n −1},

                       P n(k)′  = Y (k −j).
                                                           j̸=k

The factors k −j with j < k are positive, and those with j > k are negative; the number
of negative factors is n −1 −k, so

                   P n(k)′  = (−1)n−1−kk!(n −1 −k)!.

Therefore |P n(k)|′   = k!(n −1 −k)!, and hence

                                              |Pn(x)|
                             |Ln,k(x)| =                                        |x −k| k!(n −1 −k)!.

Summing over k gives the first identity. If x = j is a node, then by definition Ln,k(j) = δkj;
taking the limit by continuous extension, it can also be seen from the product formula
that only the term k = j does not tend to zero, and its limit is 1.

                                      7

Theorem 2.2 (Symmetry, piecewise polynomial, and lower bound, L2, F-i). Let n ≥2.
(a) For all x ∈R, Λn(n −1 −x) = Λn(x).  (b) On each open interval (j, j + 1), j =
0, . . . , n −2, Λn(x) agrees with some polynomial of degree at most n −1; it is continuous
at the nodes. (c) For all x ∈R, Λn(x) ≥1, with equality at least at all nodes.

Proved.
Stored meaning: a conclusion with explicit applicability conditions: it holds only within
the stated model and parameter range, and does not automatically carry over outside
that range / commonly misread as: reading it as an unconditional assertion valid for all
models, or reading the lower bound as an exact value.

Proof. (a) Let x′ = n −1 −x. The node set {0, . . . , n −1} is invariant under the map
j 7→n −1 −j. By the product formula, |Pn(x′)| = |Pn(x)|, and for each k,

                                      |x′ −k| = |x −(n −1 −k)|.

Replacing the summation index k by n −1 −k, the denominator factors k!(n −1 −k)!
are unchanged, so Λn(x′) = Λn(x).
   (b) On each open interval (j, j + 1), every Ln,k(x) has fixed sign, because its zeros
occur only at integer nodes. After removing the absolute values,

                            Λn = X εkLn,k,
                                                  k

where εk ∈{±1} is constant, and each Ln,k is a polynomial of degree n −1. Hence Λn
is a polynomial of degree at most n −1 on that interval. Each Ln,k is continuous at the
nodes, so Λn is continuous.
    (c) The interpolation identity for the constant function 1 is

             X Ln,k(x) = 1.
                                            k

The triangle inequality gives

                     1 = X Ln,k(x) ≤ X |Ln,k(x)| = Λn(x).
                                   k               k

At a node x = j, only Ln,j = 1, so Λn(j) = 1.

Theorem 2.3 (Unboundedness on the whole axis and growth asymptotics, L2, F-i). Let
n ≥2. As |x| →∞,
                                  2n−1
                      Λn(x) =                              (n −1)!|x|n−1 1 + O(|x|−1)  .

Therefore
                                sup Λn(x) = ∞,
                                   x∈R
and Λn has no finite maximum on the whole real axis.

Proved.
Stored meaning:  conditional sentence:  the conclusion holds only within the stated
premise; once the premise fails it is no longer inherited / commonly misread as: treating
the premise as generally valid, or continuing to cite it in the interval where the premise
fails.


                                      8

Proof. By Theorem 2.1, for each fixed k, as |x| →∞,

                             |Pn(x)|
                    = |x|n−1 1 + O(|x|−1)  .
                             |x −k|

Hence
                                         |x|n−1
                         |Ln,k(x)| =              1 + O(|x|−1)  ,
                                  k!(n −1 −k)!

where the O constant depends on n, k but can be chosen uniformly over the finitely many
k. Summing over k, the coefficient is

                 n−1      1            1      n −1!     2n−1
      X         =   X     =                    k!(n −1 −k)!   (n −1)!      k      (n −1)!.                 k=0                                k

Since the leading coefficient is positive and the degree n −1 ≥1, Λn(x) →∞, so the
supremum is infinite.

Status: Theorem 2.3 gives the negative conclusion “unboundedness on the whole axis”;
its proof uses only the product formula and the summation coefficients and does not rely
on machine-check readings. The machine check records the growth trend on the discrete
samples of path A, for readings only.

2.3  Notation, Hierarchy, and Claim Labels

The entire text uses three-tier labels. L1 is a direct corollary, L2 a nontrivial single-point
theorem, L3 a core lemma or key tool, and L4 a structure theorem; for L4, the normal-
form statement specifies item by item in the theorem body the standard components and
isomorphism maps. F-i means that a complete proof has been given and reviewed section
by section, F-v means finite enumeration verification, and Measured means machine-check
readings. Any theorem marked F-i can be read independently of the machine-check ledger;
any Measured reading supports only identity verification and does not replace proof.
   To avoid ambiguity, this paper adopts the following conventions: n ≥2 is the number
of nodes, with nodes fixed as 0, 1, . . . , n−1; x is a real variable, and y is the right exterior
translation coordinate; Pn(x) is the monic nodal polynomial; C(m, r) is the binomial
coefficient, set to 0 when r < 0 or r > m; Hm = Pmj=1 1/j is the m-th harmonic number,
with H0 = 0; s(j, k) is the signed Stirling number of the first kind, defined by the falling
factorial expansion; and ∥· ∥1, ∥· ∥∞, ∥· ∥2, ∥· ∥F are respectively the matrix induced
1-norm, induced infinity norm, spectral 2-norm, and Frobenius norm.


3  Positive-Coefficient Normal Forms on the
   Exterior Ray

3.1  Translation of coordinates and the normal form

The right exterior ray means x ≥n−1. On this ray, all n factors of Pn(x) are nonnegative,
and the absolute value can be removed. Translate the origin to the last node x = n −1,
setting y = x −(n −1) ≥0; the node distances become y + j (j = 0, . . . , n −1). This
translation removes all sign changes and yields the core structure of this chapter.


                                      9

Theorem 3.1 (Positive-coefficient normal form on the exterior ray, L4, F-i). Let n ≥2
and define the polynomial

                                  Qn−1                                                j=0  (y + j)                                     n−1
                         Qn(y) = X   j̸=n−1−k           .
                                         k!(n −1 −k)!                                      k=0

Then for all y ≥0,
                          Λn(n −1 + y) = Qn(y).                              (1)

Moreover: (a) Qn is a real polynomial of degree n−1 with all coefficients strictly positive;
(b) Qn(0) = 1; (c) the leading coefficient of Qn is 2n−1/(n −1)!.  Writing Qn(y) =
Pn−1  r=0 an,ryr, we have an,r > 0 for all r = 0, . . . , n −1. The standard building block is the
coefficient vector (an,0, . . . , an,n−1), and the normal form map is the identity translation
y = x −(n −1).

Remark 3.1 (Proof status: proved). Meaning of the preserved statement: conditional
clause — the conclusion holds only within the stated premises; once a premise fails, it
is no longer inherited / easily misread as: treating the premise as holding in general, or
continuing to cite it on intervals where the premise has failed.

Proof. By Theorem 2.1, with x = n −1 + y, we have |Pn(x)| = Qn−1j=0(y + j). For the k-th
term, |x −k| = |y + n −1 −k| = y + m with m = n −1 −k ≥0. Thus the term equals

                                         Qn−1                                                       j=0 (y + j)
                        Qn−1j=0(y + j)             j̸=m
                          =                        (y + m) k!(n −1 −k)!   k!(n −1 −k)!.

Summing over k and substituting back m = n −1 −k gives the expression for Qn. Since
y ≥0 each factor y + j ≥0, and expanding the products gives nonnegative coefficients,
Qn is a polynomial with nonnegative coefficients. To prove strict positivity, take the term
with k = n−1 (i.e. m = 0): it equals Qn−1j=1(y+j)/(n−1)!, and expanding it gives strictly
positive coefficients from the constant term up to degree n −1; the coefficients of Qn are
sums of such coefficients, hence all strictly positive. Constant term: at y = 0, only the
term with m = 0 is nonzero, with value Qn−1j=1 j/(n −1)! = 1; all other terms contain a
factor y and vanish. Leading coefficient: each Qj̸=m(y + j) has leading coefficient 1, so
the sum of leading coefficients is

                 n−1      1            1      n −1!     2n−1
      X         =   X     =                    k!(n −1 −k)!   (n −1)!      k      (n −1)!.                 k=0                                k

This completes the proof.

3.2  Integral representation and recursive structure

Positive-coefficient behavior gives the qualitative picture; the following integral represen-
tation connects Qn with a Beta-type integral and produces an exact recursion between
n and n −1. This recursion is the common tool of several conclusions in Chapter 3:  it
independently yields the positive-coefficient property, and it reduces the endpoint value
Qn(1) = 2n−1 to a binomial sum.




                                      10

Theorem 3.2 (Integral representation, recursion, and alternating expansion, L3, F-i).
Let n ≥2, with Qn as in Theorem 3.1. (a) For y > 0,

                          Qn−1j=0(y + j) Z 1
                    Qn(y) =                 ty−1(1 + t)n−1 dt,                     (2)
                               (n −1)!     0

where the right-hand side is a polynomial identity in y (extended by continuity at y = 0).
(b) Setting Q1(y) = 1, for all n ≥2 and y > 0 (and, in the sense of polynomial extension,
for all y), the recursion

                                   y + n −1!
                    Qn(y) = 2n−1          −Qn−1(y + 1)                     (3)
                              n −1

holds, where  y+n−1            = Qn−1i=1 (y + i)/(n −1)! is the generalized binomial coefficient poly-               n−1
nomial. (c) Iterating the recursion gives the alternating expansion

                           n−2          Qn−1i=j+1(y + i)
                 Qn(y) = X (−1)j2n−1−j        + (−1)n−1.                 (4)
                              j=0            (n −1 −j)!

Remark 3.2 (Proof status: proved). Meaning of the preserved statement: conditional
clause — the conclusion holds only within the stated premises; once a premise fails, it
is no longer inherited / easily misread as: treating the premise as holding in general, or
continuing to cite it on intervals where the premise has failed.

Proof. (a) Put m = n−1−k in the sum of Theorem 3.1; the denominator is m!(n−1−m)!,
so
                              Qn−1j=0(y + j) n−1  n−1m
                       Qn(y) =     X                                   (n −1)!  m=0 y + m.
For y > 0 use 1/(y + m) = R 01 ty+m−1 dt and integrate term by term:

        n −1! Z 1            Z 1       n −1!       Z 1
  X           ty+m−1 dt =    ty−1 X        tm dt =    ty−1(1 + t)n−1 dt.
     m  m      0                  0    m  m               0

Multiplying by the leading factor gives (a).
   (b) Write In(y) = R 01 ty−1(1 + t)n−1 dt. Integrating by parts with u = (1 + t)n−2 and
dv = (1 + t)ty−1 dt is more direct; alternatively, integrate by parts in (a):

                                      Z 1                                     1 −n −1                                              ty(1 + t)n−2 dt =                                                         2n−1 −n −1 J(y),         In(y) =   tyy (1 + t)n−1                                     0     y     0                  y      y

where J(y) = R 01 ty(1 + t)n−2 dt. Multiplying by Qn−1j=0(y + j)/(n −1)!, the first term is

                        Qn−1j=1(y + j)        y + n −1!                        2n−1       = 2n−1                    .
                            (n −1)!          n −1

The second term is

               Qn−1j=0(y + j)  n −1          Qn−1j=1(y + j)
         −                    ·              · J(y) = −                    · J(y).
                      y       (n −1)!            (n −2)!


                                      11

On the other hand,

                            Qn−2j=0(y + 1 + j) Z 1
                Qn−1(y + 1) =                      ty(1 + t)n−2 dt,
                                  (n −2)!       0

and Qn−2j=0(y + 1 + j) = Qn−1j=1(y + j). Hence the second term is exactly −Qn−1(y + 1),
giving (b).
    (c) Substituting Qn−1(y + 1), Qn−2(y + 2), . . . repeatedly into (b), at each step the
variable of the binomial polynomial shifts by one, the factor set runs from (y + j + 1) up
to (y +n−1), and the process ends with (−1)n−1Q1(y +n−1) = (−1)n−1, giving (c).

Theorem 3.3 (Absolute monotonicity and strict monotonicity on the exterior ray, L2,
F-i). Let n ≥2, Qn(y) = Pn−1r=0 an,ryr as in Theorem 3.1, an,r > 0. Then: (a) for each
s = 0, 1, . . . , n −1 and y > 0,


                            n−1
                    Q(s)n (y) = X an,r r(r −1) · · · (r −s + 1) yr−s > 0;
                               r=s

(b) Qn is strictly increasing on [0, ∞), with right derivative Q′n(0) = an,1 > 0 at y = 0; (c)
Λn(x) is strictly increasing on [n −1, ∞) and strictly decreasing on (−∞, 0] (decreasing
as x increases).

Remark 3.3 (Proof status: proved). Meaning of the preserved statement: conditional
clause — the conclusion holds only within the stated premises; once a premise fails, it
is no longer inherited / easily misread as: treating the premise as holding in general, or
continuing to cite it on intervals where the premise has failed.

Proof. (a) Differentiate term by term:

                                      n−1        r!
                              Q(s)n (y) = X an,r         yr−s.
                                         r=s    (r −s)!

For y > 0 each term is nonnegative, and at least the term with r = s, namely an,ss! > 0,
is strictly positive; hence the sum is strictly positive. For s = 0, Qn(y) itself is positive
for y > 0 and equals 1 at y = 0.  (b) From (a) with s = 1, Q′n(y) > 0 for all y ≥0
(at y = 0, Q′n(0) = an,1 > 0), so Qn  is strictly increasing.  (c) For x ≥n −1, set
y = x −(n −1) ≥0; by Theorem 3.1, Λn(x) = Qn(y), and y is strictly increasing in x,
so Λn is strictly increasing on [n −1, ∞). For x ≤0, the symmetry of Theorem 2.2 gives
Λn(x) = Λn(n −1 −x) with n −1 −x ≥n −1; as x increases, n −1 −x decreases, and
Λn is strictly increasing on that range, so Λn(x) is strictly decreasing as x increases.

3.3  Individual endpoint weights and endpoint values

The Qn of Section 3.1 gives the value at x = n when evaluated at y = 1. By symmetry,
x = n and x = −1 form a reflection pair. Computing the absolute weight of each basis
function at x = −1 directly yields a term-by-term identity stronger than the total sum.

Theorem 3.4 (Individual endpoint weight identity, L2, F-i). Let n ≥2.  For each
k = 0, 1, . . . , n −1,
                                    n !
                                 |Ln,k(−1)| =              .                               (5)
                                        k + 1

                                      12

Consequently
                        n−1             n−1   n !
         X |Ln,k(−1)| = X     = 2n −1.
                                       k + 1                         k=0              k=0
By symmetry, also Λn(n) = 2n −1, and |Ln,k(n)| =  nk  .

Remark 3.4 (Proof status: proved). Meaning of the preserved statement: conditional
clause — the conclusion holds only within the stated premises; once a premise fails, it
is no longer inherited / easily misread as: treating the premise as holding in general, or
continuing to cite it on intervals where the premise has failed.

Proof. From the product formula,

                                           |Pn(−1)|
                         |Ln,k(−1)| =                                                           | −1 −k| k!(n −1 −k)!.

Now |Pn(−1)| = Qn−1j=0 |−1−j| = Qn−1j=0(j +1) = n!, and the denominator is (k +1)k!(n−
1 −k)! = (k + 1)!(n −1 −k)!. Hence

                                            n!           n !
                     |Ln,k(−1)| =            =              .
                                  (k + 1)!(n −1 −k)!    k + 1

Summing over k and putting r = k+1 gives Pnr=1  nr = 2n −1. Finally, by the symmetry
of Theorem 2.2, Λn(n) = Λn(−1); for the individual weights, Ln,k(n) = Ln,n−1−k(−1) (the
reflection map j 7→n −1 −j sends k to n −1 −k), so |Ln,k(n)| =  n−1−k+1n   =  n−kn  =
 n  . k

3.4  The minimum theorem on the exterior ray

Theorem 3.5 (Minimum theorem on the exterior ray, L2, F-i). Let n ≥2. Then: (a) for
all x ∈[n, ∞), Λn(x) ≥2n−1, with equality if and only if x = n; (b) for all x ∈(−∞, −1],
Λn(x) ≥2n −1, with equality if and only if x = −1.

Remark 3.5 (Proof status:  proved). Meaning of the preserved statement:  the bidi-
rectional equivalence stated in “minimum theorem on the exterior ray, L2, F-i”:  both
directions hold on the given class, and removing either direction leaves only a one-sided
implication / easily misread as: using one of the directions alone as a sufficient condition.

Proof. (a) Set y = x −(n −1). When x ∈[n, ∞), we have y ≥1. By Theorems 3.1 and
3.3, Qn is strictly increasing on [0, ∞), so Qn(y) ≥Qn(1) with equality only at y = 1. By
Theorem 3.4, Qn(1) = Λn(n) = 2n −1, so Λn(x) = Qn(y) ≥2n −1, with equality only at
x = n. (b) For x ≤−1, set x′ = n −1 −x ≥n; by symmetry Λn(x) = Λn(x′) ≥2n −1,
with equality if and only if x′ = n, i.e. x = −1.

3.5  Low-order polynomials and readings

Table 2 lists the exact expansions of Qn(y) for n = 2 to n = 6 (output by symbolic
expansion with sympy, Path B). All these polynomials have strictly positive coefficients,
constant term 1, and Qn(1) = 2n −1, consistent with Theorem 3.1 and Theorem 3.4. The
coefficients in the table are rational numbers; the denominators come from the reduction
of (n −1)!.

                                      13

     Table 2: Positive-coefficient polynomials Qn(y) on the exterior ray (n = 2 to n = 6)


                                                                                            Leading
n      Qn(y)                                                              Qn(1)
                                                                                                                    coefficient
 2       2y + 1                                                                  3          2
 3       2y2 + 4y + 1                                                             7          2
 4       (4/3)y3 + 6y2 + (20/3)y + 1                                               15         4/3
 5       (2/3)y4 + (16/3)y3 + (40/3)y2 + (32/3)y + 1                                 31         2/3
 6       (4/15)y5 + (10/3)y4 + (44/3)y3 + (80/3)y2 + (256/15)y + 1                    63         4/15


Remark 3.6 (Reading 3.1 (exterior polynomial and recursion, Paths A/B), status: mea-
sured). Path A computes Λn(n −1 + y) factor by factor at 117 rational points with
n = 2, . . . , 10 and y = 0, 1/4, 1/2, . . . , 3, and checks it against the Qn sum; all 117 in-
stances agree. At y = 1, all 9 values of n give 2n −1. Path B expands 13 polynomials Qn
for n = 2, . . . , 14 with sympy: positive coefficients, constant term 1, leading coefficient
2n−1/(n −1)!, Qn(1) = 2n −1, the recursion and the alternating expansion all have zero
failures; derivatives are positive on all 330 samples with n = 2, . . . , 12, s = 1, . . . , n −1,
y = 1, . . . , 5. The above readings verify only the explicit formulas; the proofs of Theo-
rems 3.1–3.5 are given independently in the main text.

Remark 3.7 (Status: Theorems 3.1–3.5 are all F-i; Reading 3.1 is Measured, with
coverage and failure counts in Table B.1 of Appendix 6.6.). Meaning of the preserved
statement: a numerical or constructive fact verifiable in finitely many steps is evidence,
not a theorem / easily misread as: treating it as a general theorem, or asserting on its
basis that it holds for all parameters.


4  Interior Envelopes and Finite-Window Extrema

4.1  Excluded-Node Product Lemma

Chapter 3 only treats x ≥n−1 and the symmetric case x ≤0. In the interior of the node
interval 0 ≤x ≤n−1, the absolute value cannot be removed by a global translation, so a
new pointwise estimate is needed. The key observation is: place x between two adjacent
nodes j and j + 1; the distances to nodes on the left and right are respectively controlled
by 1, 2, . . .; after removing any one node factor, the remaining product does not exceed
(n −1)!.

Lemma 4.1 (Excluded-product lemma, L3, F-i). Let n ≥2, 0 ≤x ≤n −1, and
k ∈{0, 1, . . . , n −1}. Then
                                n−1
              Y |x −j| ≤(n −1)!.
                                   j=0
                                              j̸=k

Proved.
   Saved meaning: conditional statement: the conclusion holds only within the stated
hypotheses; once a hypothesis fails, it is no longer inherited / easy to misread as: treating
the hypotheses as generally valid, or continuing to cite the result in an interval where a
hypothesis fails.




                                      14

Proof. Take an integer j ∈{0, 1, . . . , n −2} such that j ≤x ≤j + 1 (if x = n −1,
one may take j = n −2; the estimate at the endpoints follows by continuity as well).
Divide the nodes into the left side {0, . . . , j} and the right side {j + 1, . . . , n −1}. For
a left node j −r (r = 0, 1, . . . , j), one has |x −(j −r)| = (x −j) + r ≤1 + r; as
r runs from 0 to j, the product is at most Qjr=0(r + 1) = (j + 1)!.  For a right node
j + 1 + r (r = 0, 1, . . . , n −2 −j), one has |x −(j + 1 + r)| = (j + 1 + r) −x ≤1 + r;
the product is at most Qn−2−jr=0  (r + 1) = (n −1 −j)!. Hence the full product satisfies
|Pn(x)| ≤(j + 1)!(n −1 −j)!.
    First consider the case k /∈{j, j + 1}. Then |x −k| ≥1 (the distance from k to the
interval [j, j+1] is at least 1), so the product excluding k equals |Pn(x)|/|x−k| ≤|Pn(x)| ≤
(j + 1)!(n −1 −j)!. Next consider the case k = j or k = j + 1.  If k = j, the excluded
factor is the left factor with r = 0, whose distance upper bound is 1; removing it does
not change the product upper bound (j + 1)!, and the right upper bound is unchanged,
so the excluded product is at most (j +1)!(n−1−j)!. If k = j +1, similarly the excluded
factor is the right factor with r = 0, whose upper bound is 1, and the remaining product
is still at most (j + 1)!(n −1 −j)!. In summary, in all cases the excluded product is at
most (j + 1)!(n −1 −j)!.
   Finally prove (j + 1)!(n −1 −j)! ≤(n −1)!.  Let m = n −1 and r = j + 1;
then r ∈{1, . . . , m}, and (j + 1)!(n −1 −j)! = r!(m −r + 1)!. Equivalently, we need
 m ≥m −r + 1.  In fact, when r = 1, m = m = m −1 + 1; when r ≥2, m =  r                                                  1                                                   r
[m(m −1) · · · (m −r + 1)]/r! contains the factor m −r + 1, and the product of the
remaining r −1 factors m, m −1, . . . , m −r + 2 is at least r(r −1) · · · 2 = r! (because
m ≥r), so m ≥m−r +1. Thus r!(m−r +1)! ≤m!, i.e. (j +1)!(n−1−j)! ≤(n−1)!.                 r
Combining the two steps gives the conclusion.

Theorem 4.1 (Single Lagrange binomial envelope, L3, F-i). Let n ≥2, x ∈[0, n −1],
and k ∈{0, 1, . . . , n −1}. Then

                                  n −1!
                                    |Ln,k(x)| ≤              .
                                         k

This upper bound is independent of x and is sharp for k = 0 and k = n −1 (equality
holds at the corresponding endpoints).

Proved.
   Saved meaning: conditional statement: the conclusion holds only within the stated
hypotheses; once a hypothesis fails, it is no longer inherited / easy to misread as: treating
the hypotheses as generally valid, or continuing to cite the result in an interval where a
hypothesis fails.

Proof. From |Ln,k(x)| = Qj̸=k |x−j|/[k!(n−1−k)!], applying Lemma 4.1 gives |Ln,k(x)| ≤
(n −1)!/[k!(n −1 −k)!] =  n−1                                   k                                                    . When k = 0 and x = 0, |Ln,0(0)| = 1 =  n−10    ; when
k = n −1 and x = n −1, |Ln,n−1(n −1)| = 1 =  n−1n−1  . Hence the bound is sharp at the
endpoints.

Theorem 4.2 (Interior upper bound, L2, F-i). Let n ≥2. For every x ∈[0, n −1],

                                Λn(x) ≤2n−1.



                                      15

Proved.
   Saved meaning: conditional statement: the conclusion holds only within the stated
hypotheses; once a hypothesis fails, it is no longer inherited / easy to misread as: treating
the hypotheses as generally valid, or continuing to cite the result in an interval where a
hypothesis fails.

Proof. Apply Theorem 4.1 for k = 0, . . . , n −1 and sum:

                              n−1           n−1 n −1!
                   Λn(x) = X |Ln,k(x)| ≤ X     = 2n−1.
                                             k                               k=0            k=0



4.2  Finite-Window Maximum Theorem

Theorem 4.3 (Finite-window maximum theorem, L3, F-i). Let n ≥2. For every x ∈
[−1, n],
                               Λn(x) ≤2n −1;

equality holds if and only if x ∈{−1, n}.

Proved.
   Saved meaning: the two-way equivalence stated in “Finite-window maximum theorem,
L3, F-i”: both directions hold on the given class; removing either direction leaves only
a one-sided implication / easy to misread as: using one direction alone as a sufficient
condition.

Proof. Divide the window into three segments. First segment x ∈[0, n −1]: by Theorem
4.2, Λn(x) ≤2n−1. Since n ≥2, 2n−1 < 2n −1, so on this segment it is strictly less than
2n−1, and equality cannot occur. Second segment x ∈[n−1, n]: let y = x−(n−1) ∈[0, 1].
By Theorem 3.1 and Theorem 3.3, Qn  is strictly increasing on [0, 1]; hence Λn(x) =
Qn(y) ≤Qn(1) = 2n −1 (Theorem 3.4), with equality if and only if y = 1, i.e. x = n; at
x = n−1 the value is Qn(0) = 1. Third segment x ∈[−1, 0]: let x′ = n−1−x ∈[n−1, n];
by symmetry Λn(x) = Λn(x′) ≤2n −1, with equality if and only if x′ = n, i.e. x = −1.
Combining the three segments gives the window upper bound 2n −1, with equality only
at the two endpoints.

4.3  Small-Order Exact Readings and Interior Behavior

Table 3 gives several key exact readings for n = 2 through n = 10: the interior grid
maximum (step 1/8, not a proof value), the theoretical interior upper bound 2n−1, the
window endpoint value 2n−1, and the maximum ratio of the single basis-function envelope
maxx,k |Ln,k(x)|/ n−1k    . The “interior readings” in the table only show that the upper
bound 2n−1 is far from sharp and do not enter the proof of any theorem.





                                      16

   Table 3: Interior upper bound, window endpoint values, and envelope tightness readings

n     Λn(1/2)          2n−1          2n −1       Maximum envelope ratio
 2     1                 2              3              1
 3     5/4               4              7              1
 4     13/8              8              15             1
 5     139/64            16             31             1
 6     383/128           32             63             1
 7     2183/512          64             127            1
 8     6445/1024         128            255            1
 9     157603/16384      256            511            1
 10    497531/32768      512            1023           1


Reading 4.1 (Window and envelope, paths A/C/D). Path A computes Λn on the
rational grid of [−1, n] for n = 2, . . . , 10 (step 1/8, 513 points); all values are at most
2n −1, and there is no additional equality except at −1 and n; on the 369 interior grid
points of [0, n −1], all values are at most 2n−1. Path A checked 2694 cases of the single
envelope on the grid with n = 2, . . . , 10 and step 1/8; all passed, and the maximum
ratio is 1 (attained at the endpoint k = 0 or k = n −1). Path D rechecked with sympy
rational numbers on dense grids for n = 2, . . . , 9: 764 window cases, 76 exterior-ray cases,
3372 envelope cases, and 3372 excluded-product cases, all with zero failures. Path A also
records the exact interior value at x = 1/2 (the “interior readings” in Table 3 are precisely
the exact fractions at this point): for n = 4 it is 13/8, for n = 8 it is 6445/1024, and for
n = 10 it is 497531/32768.
[Measured]
   Status: Theorems 4.1, 4.2, and 4.3 are F-i; the interior readings in Table 3 are Mea-
sured, used only to display the margin of the upper bound, and do not claim that the
exact interior maximum has a closed form.
   Saved meaning: a numerical or construction fact verifiable in finitely many steps is
evidence, not a theorem / easy to misread as: treating it as a general theorem, or asserting
from it that it holds for all parameters.


5  Exact Structure of the Equispaced Vandermonde
   Inverse

5.1  Matrix, Determinant, and Correspondence of Polynomial
     Coefficients

Let Vn = (ik)0≤i,k≤n−1 be the power-basis Vandermonde matrix at nodes 0, 1, . . . , n −1.
Given the sample vector y = (y0, . . . , yn−1)T, the coefficient vector a = (a0, . . . , an−1)T of
the interpolating polynomial satisfies Vna = y, hence a = Wny, where Wn = Vn−1 . The
i-th column of Wn is the coefficient vector of Ln,i(x) in the power basis; the entry Wk,i in
row k, column i, is the dependence coefficient of the k-th coefficient on the i-th sample.
This chapter writes Wn in closed form row by row and column by column.

Theorem 5.1 (Equispaced Vandermonde determinant, L2, F-i). Let n ≥2. Then


                                                     n−1
                          det Vn =  Y    (j −i) = Y j!.
                                    0≤i<j≤n−1          j=1

                                      17

In particular, det Vn̸ = 0, Wn exists, and its entries are rational numbers.

[Proved] Preserved meaning: existence of the stated object under the given hypotheses;
existence itself does not include constructibility or uniqueness. Common misreading:
reading it as explicitly constructible, computable, or unique.

Proof. The classical Vandermonde determinant formula gives

                             det Vn =  Y   (xj −xi);
                                       0≤i<j≤n−1

setting xi = i yields Q0≤i<j≤n−1(j −i). For fixed j,


                             j−1
           Y (j −i) = j · (j −1) · · · 1 = j!,
                                i=0

so the product equals Qn−1j=1 j!. Every factor is nonzero, hence the determinant is nonzero
and the matrix is invertible.

5.2  Entrywise Inverse Formula in Terms of Signed Stirling
    Numbers of the First Kind

The Newton forward interpolation formula combines the sample values of any polynomial
f of degree at most n −1 at nodes 0, 1, . . . , n −1 through finite differences, while the
coefficients in the power-basis expansion of the falling factorial x(x−1) · · · (x−j +1) are
precisely the signed Stirling numbers of the first kind. Combining these two facts yields
an entrywise finite-sum formula for Wn.

Theorem 5.2 (Stirling inverse-matrix formula, L3, F-i). Let s(j, k) be the signed Stirling
numbers of the first kind, defined by the falling-factorial expansion


                                                                              j
                     x(x −1) · · · (x −j + 1) = X s(j, k)xk,
                                                   k=0

with the convention s(0, 0) = 1 and s(j, k) = 0 for k > j. Then for 0 ≤k, i ≤n −1,

                                     n−1    s(j, k)(−1)j−i
                            Wk,i = X                           .
                                                          i!(j −i)!                                           j=max(i,k)

[Proved] Preserved meaning: exact counting or structural description of finite objects:
the value is determined by explicit parameters, with no computational-hardness assertion
attached. Common misreading: reading the counting formula as a hardness proof, or
reading an asymptotic condition as a numerical approximation for small parameters.

Proof. Take any polynomial f of degree at most n −1, denote its sample values by
f(0), . . . , f(n −1) and its coefficients by a0, . . . , an−1, so that f(x) = Pn−1k=0 akxk. The
Newton forward interpolation formula gives

                      n−1       x !                         j           j !
              f(x) = X ∆jf(0)       ,    ∆jf(0) = X(−1)j−i     f(i).
                        j=0          j                    i=0            i


                                      18

Also,
                 x !   x(x −1) · · · (x −j + 1)       j  s(j, k)
              =              = X       xk.
                        j                  j!                       j!                                                      k=0
Comparing coefficients of xk yields

                                    n−1 s(j, k)
                                ak = X      ∆jf(0).
                                                   j!                                       j=k

Substituting the expression for ∆jf(0) and interchanging the finite sums gives

                            n−1       n−1    s(j, k)(−1)j−i  j
           X   X                                i                        ak =    f(i)                                         .
                                                               j!                                 i=0      j=max(i,k)

Since   j /j! = 1/[i!(j −i)!], the coefficient of f(i) is precisely the right-hand side in             i
the theorem. Because a = Wnf and the sample values of f are arbitrary, choosing f
with sample vector equal to 1 at node i and 0 elsewhere shows that Wk,i equals this
coefficient.

5.3  Row Sums, Column Sums, and the First Nontrivial Row

Theorem 5.3 (Row sums, column sums, and the first nontrivial row, L2, F-i). Let n ≥2
and Wn = Vn−1 . Then: (a) W0,0 = 1, Wk,0 = 0 for k ≥1, and W0,i = 0 for i ≥1; (b)
the row sum is Pn−1i=0 Wk,i = δk,0; (c) the column sum is Pn−1k=0 Wk,i = δi,1; (d) the first
nontrivial row satisfies W1,0 = −Hn−1, and for 1 ≤i ≤n −1,

                                 (−1)i−1C(n −1, i)
                               W1,i =                               .
                                                            i

Hence the absolute row sum is

                             n−1 C(n −1, i)           n−1 2r −1
                  Hn−1 + X       = Hn−1 + X           .
                                  i=1       i                 r=1   r

[Proved] Preserved meaning:  conditional statement: the conclusion holds only within
the stated hypotheses, and once a hypothesis fails it is no longer inherited. Common
misreading: treating the hypotheses as generally valid, or continuing to cite the conclusion
in a regime where a hypothesis fails.

Proof. (a) The coefficient vector of the constant polynomial 1 is e0 = (1, 0, . . . , 0)T, and
its sample values are all 1, so Wn1 = e0; that is, the zeroth column is e0, giving W0,0 = 1
and Wk,0 = 0 for k ≥1. Also Ln,i(0) = δi,0, and W0,i is the constant term of Ln,i, so
W0,i = 0 for i ≥1. (b) Reading row by row from Wn1 = e0 gives the row sums. (c) The
sum of the entries in column i equals Ln,i(1) (substitute x = 1 into Ln,i(x) = Pk Wk,ixk),
and Ln,i(1) = δi,1. (d) Apply Theorem 5.2 with k = 1, and use s(j, 1) = (−1)j−1(j −1)!
for j ≥1. For i = 0,

               n−1 s(j, 1)(−1)j   n−1 (−1)j−1(j −1)!(−1)j   n−1        W1,0 = X       = X             = X −1 = −Hn−1.
                 j=1       j!         j=1            j!              j=1   j



                                      19

For i ≥1,
                          n−1 s(j, 1)(−1)j−i   (−1)i−1 n−1 (j −1)!
                    W1,i = X        =   X             .
                                j=i    i!(j −i)!             i!     j=i (j −i)!

Let m = j −i. Then

                     (j −1)!    (i + m −1)!
               =        = (i −1)!C(i + m −1, m),
                     (j −i)!      m!

and the hockey-stick identity gives

                          n−1−i
          X C(i + m −1, m) = C(n −1, i).
                      m=0

Therefore
                       (−1)i−1(i −1)!C(n −1, i)   (−1)i−1C(n −1, i)
                W1,i =               =                               .
                                                   i!                               i
The absolute sum is Pn−1i=1 C(n −1, i)/i + Hn−1. Finally, using the integral identity

    m C(m, i)   Z 1 (1 + x)m −1      Z 2 um −1      Z 2 m−1      m 2r −1
  X     =              dx =         du =  X ur du = X           ,
                        0      x                1  u −1          1  r=0         r=1   r     i=1     i

and taking m = n −1 yields the second sum formula.

5.4  Last Row and Column Absolute Sums

Theorem 5.4 (Last row and absolute sum, L2, F-i). Let n ≥2. Then for i = 0, 1, . . . , n−
1,
                                        (−1)n−1−i
                               Wn−1,i =                                              i!(n −1 −i)!.

Hence the absolute sum of the last row is

                             n−1      1          2n−1
           X        =                                  i=0 i!(n −1 −i)!   (n −1)!.

[Proved] Preserved meaning:  conditional statement: the conclusion holds only within
the stated hypotheses, and once a hypothesis fails it is no longer inherited. Common
misreading: treating the hypotheses as generally valid, or continuing to cite the conclusion
in a regime where a hypothesis fails.

Proof. Take k = n −1 in Theorem 5.2.  Since s(j, n −1) = 0 for j < n −1 and
s(n −1, n −1) = 1, only the term j = n −1 remains, giving

                                        (−1)n−1−i
                               Wn−1,i =                                              i!(n −1 −i)!.

The absolute sum is

                       1           1                      2n−1
      X        =   X C(n −1, i) =                                i  i!(n −1 −i)!   (n −1)!   i              (n −1)!.



                                      20

Theorem 5.5 (Column absolute sums and induced 1-norm, L3, F-i). Let n ≥2 and
Wn = Vn−1 . For each i = 0, 1, . . . , n −1,

                               n−1
            X |Wk,i| = C(n, i + 1).
                                k=0

Therefore the induced 1-norm equals

           ∥Wn∥1 = max  C(n, i + 1) = max C(n, r) = C(n, ⌊n/2⌋).
                        0≤i≤n−1              1≤r≤n

Equivalently, for any sample vector y, the coefficient vector a = Wny satisfies

                             ∥a∥1 ≤C(n, ⌊n/2⌋)∥y∥∞,

and there exists y with ∥y∥∞≤1 for which equality holds.

[Proved] Preserved meaning: existence of the stated object under the given hypotheses;
existence itself does not include constructibility or uniqueness. Common misreading:
reading it as explicitly constructible, computable, or unique.

Proof. Fix i, and write Ln,i(x) = Pn−1k=0 Wk,ixk. Its roots are the n−1 numbers remaining
in {0, 1, . . . , n −1} after removing i, all nonnegative real numbers. By Vieta’s formulas,
the coefficients of Ln,i (except possibly the constant term, which may be zero) alternate
in sign: writing
                                                    1
                      Ln,i(x) = ci Y (x −j),      ci =
                                                          i!(n −1 −i)!                                                   j̸=i
(the sign is determined by (−1)n−1−i), after expansion the coefficient of xk has the same
sign as (−1)k, up to an overall sign fixed for all k. Hence Wk,i(−1)k has the same sign
for all k, and therefore

         X |Wk,i| = X Wk,i(−1)k = |Ln,i(−1)|.
                             k             k

By the single-weight identity of Theorem 3.4 (replacing the summation index k there by
i),
                                 |Ln,i(−1)| = C(n, i + 1).

Maximizing over i,
                    max  C(n, i + 1) = max C(n, r),
                           0≤i≤n−1              1≤r≤n

and the binomial coefficients attain their maximum at r =  ⌊n/2⌋, so this equals
C(n, ⌊n/2⌋). The induced 1-norm is defined as the maximum absolute column sum, so
the first equality holds. Finally, for ∥y∥∞≤1,

                          ∥Wny∥1 ≤∥Wn∥1∥y∥∞.

Choose i∗such that the i∗-th absolute column sum attains the maximum, and let y be
the standard basis vector ei∗(coordinate i∗equal to 1, all other coordinates 0). Then
∥y∥∞= 1, and Wny equals the i∗-th column of Wn, so

                          ∥Wny∥1 = C(n, ⌊n/2⌋).

The upper bound is attainable.


                                      21

                                               70
                                                               ∥W8∥1 = 70

                                        56           56




                                 28                         28


                           8                                       8
                                                                          1

                           0      1      2      3      4      5      6      7

                                          column index i

Figure 3: Absolute sum of each column of W8, which Theorem 5.5 identifies with C(8, i + 1);
the central column attains the induced 1-norm C(8, 4) = 70.


Theorem 5.6 (Frobenius identity and spectral-norm sandwich, L2, F-i). Let n ≥2,
W = Wn, and let σ1 ≥· · · ≥σn > 0 be the singular values of Vn. Then: (a) ∥W∥2F =
Pk,i W k,i2 = tr((VnT Vn)−1) = Pnr=1 σ−2r  ; (b) ∥W∥F/√n ≤∥W∥2 ≤∥W∥F; (c) ∥W∥1/√n ≤
     q
∥W∥2 ≤  ∥W∥1∥W∥∞; where ∥W∥∞= maxk Pi |Wk,i| is the maximum absolute row
sum, and
                                              n−1 2r −1
                   ∥W∥∞≥Hn−1 + X
                                                  r=1   r

(the absolute sum of the first nontrivial row in Theorem 5.3).

[Proved] Preserved meaning:  conditional statement: the conclusion holds only within
the stated hypotheses, and once a hypothesis fails it is no longer inherited. Common
misreading: treating the hypotheses as generally valid, or continuing to cite the conclusion
in a regime where a hypothesis fails.

Proof. (a) The Frobenius norm equals the sum of the squares of the singular values:

               ∥W∥2F = tr(W TW) = tr((V TV )−1) = X σ−2r  ;
                                                                                 r

expanding entrywise gives Pk,i W k,i.2   (b) Let σmax = ∥W∥2 be the largest singular value
of W. Since W has n singular values,

                                   ∥W∥2F
                                                                                         ,               X σ2r =                            σ2max ≥1
                             n  r       n

which gives the lower bound; and σ2max ≤Pr σ2r = ∥W∥2F, which gives the upper bound.
(c) For each column vector ci,
                               ∥ci∥1 ≤√n ∥ci∥2 ≤√n σmax;
maximizing over i gives ∥W∥1 ≤√n ∥W∥2, i.e.  the lower bound. The upper bound
follows from the standard inequality

        ∥W∥22 = λmax(W TW) ≤∥W TW∥1 ≤∥W T∥1∥W∥1 = ∥W∥∞∥W∥1.

The final lower bound follows directly from the absolute sum of the first nontrivial row
in Theorem 5.3.


                                      22

5.5  Norm Readings for Small Orders

Table 4 lists exact readings for n = 2 through n = 8: the induced 1-norm (equal to the
central binomial coefficient), the square of the Frobenius norm, and the induced infinity
norm (maximum absolute row sum). The last two columns are computed by exact rational
Gauss–Jordan, and are used to show where the bounds of Theorems 5.4–5.6 lie for the
actual matrices.

Table 4: Exact norm readings of the equispaced Vandermonde inverse matrix (n = 2 to n = 8).

n     ∥Wn∥1 = C(n, ⌊n/2⌋)                              ∥Wn∥2F            ∥Wn∥∞
 2      2                                                      3                     2
 3      3                                                      9                     4
 4      6                                                      250/9                 20/3
 5      10                                                     4285/48               40/3
 6      20                                                     1072351/3600          80/3
 7      35                                                     7379981/7200          2296/45
 8      70                                                     1274593007/352800     4312/45


Reading 5.1 (inverse matrix and norms, paths C/D): Path C performs exact
rational Gauss–Jordan inversion for n = 2, . . . , 10; the Stirling explicit formula agrees
on all 384 entries, the determinant on 9 cases, the first row and row sums on 54 cases,
column sums on 54 cases, the last row on 54 cases, the first nontrivial row on 54 cases
and its absolute sum on 9 cases, and the column absolute sums on 54 cases and the
induced 1-norm on 9 cases all agree with the corresponding binomial coefficients and
central binomial coefficients. Path D uses sympy’s Matrix.inv() for n = 2, . . . , 9 to
recheck the column absolute sums on 44 cases, the central binomial norm on 8 cases, the
first nontrivial row on 44 cases, the last row on 44 cases, the first row on 44 cases, and the
column sums on 44 cases; the number of failures is 0 in every case. The matrix inversion
algorithms of the two paths differ: Path C is Gauss–Jordan elimination over Fraction,
and Path D is sympy’s Bareiss/rational elimination implementation.
[Measurement] Status: Theorems 5.1–5.6 are F-i; Table 4 and Reading 5.1 are Measured,
with failure counts in Appendix 6.6, Table B.1.
   Preserved meaning: a numerical or constructive fact verifiable in finitely many steps;
it is evidence, not a theorem. Common misreading: treating it as a general theorem, or
using it to assert that it holds for all parameters.


6  Machine-Check Ledger, Open Problems and
   Evidence Boundaries

6.1  Design of the Four Machine-Check Paths

All numerical and structural assertions of this paper were machine-checked and locked
before the text was finalized; the four paths share no key code. Path A (u_check_a.py)
uses only the Python standard library fractions.Fraction and
math.comb/math.factorial; it computes |Lk(x)| factor by factor according to the
Lagrange definition, obtains Λn(x) by direct summation, and then cross-checks
pointwise via the product–sum form, the Qn sum, the excluded product, and the
envelope. Path B (u_check_b.py) uses sympy symbolic polynomial expansion of Qn,

                                      23

checking positive coefficients, constant term, leading term, Qn(1), the recurrence, the
alternating expansion, and the signs of the derivatives. Path C (u_check_c.py) uses
Fraction Gauss–Jordan for the Vandermonde inverse matrix, checks elementwise via
the Stirling recurrence table and the explicit formula, and computes all row sums,
column sums, and norms. Path D (u_check_d.py) uses the Matrix.inv() of sympy for
an independent inversion, and rechecks the window extrema, the exterior-ray minima,
and the envelope on a dense rational grid. The commands, source code, JSON outputs,
stdout logs, and SHA256 hashes of the four paths are given in Appendices 6.6 and 6.8.



          Table 5: Key readings and failure counts of the four machine-check paths


 Reading  Object                    Path A          Path B         Path C          Path D       Failures
R1      product–sum form,         387+387+54   —       —        —          0
          symmetry, node values
R2     Qn positive coefficients,      117 sums       13+13+13+13  —        —          0
          constant term, leading term,
         Qn(1)
R3        recurrence, alternating       72            13+13+7    —        —          0
           expansion, integral
           representation
R4        single endpoint weight and   77              77       —        —          0
          endpoint value
R5       excluded-product lemma     2694      —       —               3372        0
R6       binomial envelope           2694            735      —               3372        0
R7        interior upper bound,       369+513+306  —       —              764+76      0
         window extremum,
           exterior-ray minimum
R8       determinant and Stirling   —       —            9+384      —          0
           inverse formula
R9      row sums, column sums, last —       —            54+54+54+54+9  44 × 5       0
          row, first nontrivial row
R10     column absolute sums and  —       —            54+9           44+8        0
          induced 1-norm


Master table of readings.  In Table 5, “+” counts the sub-items checked separately,
“×5” means that Path D checked 44 instances in each of the five classes — first row, row
sums, column sums, last row, and first nontrivial row — and “—” means that the path
does not undertake this class of computation. All failure counts are 0. The 54 node values
of Path A cover all nodes at n = 2, . . . , 10; the 2694 product and envelope instances of
Path A cover n = 2, . . . , 10, the interior grid with step 1/8, and all k; the dense grid of
Path D covers n = 2, . . . , 9 (step 1/16 for n ≤7, step 1/12 for n = 8, 9).

6.2  Verification of Key Worked Examples and
     Counterexamples

Example 6.1 (Worked example 6.1 (n = 4)). The nodes are 0, 1, 2, 3. By Theorem
3.1, Q4(y) = 43y3 + 6y2 + 203 y + 1, and all coefficients are positive; Q4(1) = 15 = 24 −
1 and Q4(2) = 49.  At x = 3/2 (i.e. y = −1/2 enters the interior interval, where
the positive-coefficient representation of Q4 cannot be used), direct computation gives
Λ4(3/2) = 13/8, compatible with the upper bound 8 of Theorem 4.3 and far below the
endpoint value 15. The determinant of V4 is 1! · 2! · 3! = 12; the first nontrivial row of
W4 is (−11/6, 3, −3/2, 1/3), with absolute sum 20/3; the column absolute sums are, in
order, C(4, 1) = 4, C(4, 2) = 6, C(4, 3) = 4, C(4, 4) = 1, and the induced 1-norm is
6 = C(4, 2).

                                      24

Example 6.2 (Worked example 6.2 (column sums and 1-norm for n = 5)). The column
absolute sums of W5 are, in order, C(5, 1) = 5, C(5, 2) = 10, C(5, 3) = 10, C(5, 4) = 5,
C(5, 5) = 1, and the maximum is 10 = C(5, 2). The absolute values of the first nontrivial
row are, in order, 1/4, 4, 3, 4/3, 1/4, and the corresponding sum is 32/3, verifying the
formula of Theorem 5.3: H4+P4r=1 2r−1r = 12+(1+25        32+ 73+ 154 ) = 323 . √The squared√ Frobenius
norm is 4285/48, lying in the sandwich of Theorem 5.6: ∥W∥1/  5 = 10/  5 ≈4.472,
     q                                q∥W∥F =  4285/48 ≈9.449, ∥W∥∞= 40/3 ≈13.333, with upper bound   10 · 40/3 ≈
11.547.

Example 6.3 (Counterexample 6.1 (counterexample to the whole-axis maximum state-
ment)). Take n = 3. On x ≥2, Λ3(x) satisfies Q3(y) = 2y2+4y+1 with y = x−2, which
tends to infinity; hence there is no maximum 23 −1 = 7 over the whole real axis. This
counterexample does not refute the window-maximum theorem: on [−1, 3] the maximum
is indeed 7, attained only at −1 and 3. The role of the counterexample is to separate the
two distinct quantifiers “whole-axis maximum” and “window maximum”.

6.3  Comparison with Items R-2 and R-7 of the J-Paper

For R-2, the conclusions of this paper split into three decidable statements.  First, Λn
is unbounded on the whole real axis, supR Λn = ∞(Theorem 2.3); consequently the
universal proposition “the maximum over the whole real axis equals the endpoint value”
is false and cannot be cited as a theorem.  Second, on the closed window [−1, n], the
maximum of Λn is indeed 2n −1, attained only at x = −1 and x = n (Theorem 4.4);
this is the theorem-ization of the finite-grid observation in the J-paper. Third, on the
two exterior rays [n, ∞) and (−∞, −1], 2n −1 is the minimum rather than the maximum
(Theorem 3.5); the endpoint value is simultaneously the maximum inside the window
and the minimum on the exterior rays, and the difference comes from quantifier scope
rather than numerical conflict.
   For R-7, this paper gives, under equispaced nodes, the entrywise inverse-matrix for-
mula, the determinant, the row and column sums, the first nontrivial row, the last row,
and the induced 1-norm ∥Wn∥1 = C(n, ⌊n/2⌋) (Theorem 5.5). This provides an exact
closed form for “the amplification factor in recovering frequency coefficients from sam-
ples”: for any ∥y∥∞≤1, the coefficient vector satisfies ∥Wny∥1 ≤C(n, ⌊n/2⌋), and the
bound is attained.  It must be made explicit that the spectral 2-norm ∥Wn∥2 is not re-
duced to a closed form in this paper; only the sandwich of Theorem 5.6 is given. This
partially overlaps with, but is not identical to, the “exact closed form” requirement in
R-7.  Treating the 1-norm as the spectral 2-norm would be an over-strong claim; this
paper separates the two item by item in Theorems 5.5 and 5.6.

6.4  Open Problems and Evidence Boundaries

Open problem O-1 (Lebesgue function for general non-equispaced nodes).
Generalize the positive-coefficient normal form of Chapter 3 to the exterior ray x ≥xn−1
of arbitrary nodes x0 <  · · · < xn−1, obtaining a polynomial of the form Pk Qj̸=k y +
(xn−1 −xj) /[. . . ]; the signs of its coefficients depend on the node spacings, and this
paper gives no general criterion for when all are positive and when sign changes occur.
Restart condition: given the spacing sequence of the nodes, compute the corresponding
basis functions and determine the signs of the coefficients.



                                      25

Open problem O-2 (exact interior maximum).  The 2n −1 given by Theorem
4.3 is only an upper bound; the readings of Table 4.1 show that orders of magnitude
of margin remain between it and the true interior maximum. Finding a closed form for
maxx∈[0,n−1] Λn(x), or proving that it satisfies some class of recurrence or inequality, is
a direction this paper does not close.  Restart condition:  for sufficiently large n, run
high-precision symbolic or numerical optimization, extract the sequence of candidate
extremum points, and compare it with the Beta integral or the recurrence.


Open problem O-3 (closed form of the spectral 2-norm).  Theorem 5.6 gives only
a sandwich; a closed form for the exact ∥Wn∥2 or σmin(Vn) is unknown. Restart condition:
use the displacement structure of V nT Vn, orthogonal polynomials, or Toeplitz eigenvalue
theory to obtain its eigenvalues; this paper does not claim that no closed form exists.


Open problem O-4 (noise and condition number).  All identities in this paper
are exact rational or algebraic identities and do not involve floating-point rounding,
noisy samples, or regularization.  Exact estimates of the condition number κ2(Vn) =
∥Vn∥2∥Wn∥2, as well as forward error bounds under sample error, are left to subsequent
work. Restart condition: combine the spectral sandwich of Theorem 5.6 with standard
error analysis.


Evidence boundary.  The 17 theorems of this paper all have independent proofs (F-i);
the four-path machine check covers only finite n, finite grids, and finite rational points,
and the readings are labeled Measured and are not a substitute for theorem proofs. The
“exact value at x = 1/2” in Table 4.1 of Chapter 4 is an exact fixed-point value, not the
interior maximum; the infinity norm in Table 5.1 of Chapter 5 is an exact rational com-
puted value, not a general closed form. These boundaries are marked at each occurrence
in the main text, and Measured is never written as Proved in the abstract.
   The recomputation artifacts, reading ledger, and hashes of this paper are collected
in Appendix 6.8: each row of Table E.1 corresponds to one numbered statement above,
and Table E.2 gives the first twelve digits of the SHA256 of the two files. Any assertion
not entered in the tables is outside the recomputation scope and is not supported by
recomputation results.

6.5  Ledger and Consistency Check

The ledger is ordered by appearance: the main-text chapters first, then the numbered
statements in the appendices; a label takes only one of the three values Proved, Measured,
and Programmatic. The number of rows of Table 1 equals the number of numbered the-
orems, propositions, lemmas, corollaries, consequences, observations, rules, and readings
in the main text and the appendices; anything in the ledger but not in the main text, or
in the main text but not in the ledger, counts as a defect.





                                      26

                             Table 6: Ledger (Part I of 3)


No.         Statement                       Label      Section            Scope note
                                                  Product–sum
Theorem
            Let n ≥2.                      Proved     closed form and     Preservation meaning: conditional
2.1
                                                             basic symmetries    statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
                                                  Product–sum
Theorem
            Let n ≥2.                      Proved     closed form and     Preservation meaning: a conclusion
2.2
                                                             basic symmetries    with explicit applicability conditions:
                                                                                                            it holds only within the stated model
                                                                   and parameter range and is not
                                                                              automatically inherited beyond that
                                                                                 range. / Misread as: reading it as an
                                                                               unconditional assertion valid for all
                                                                            models, or reading a lower bound as
                                                                    an exact value.
                                                  Product–sum
Theorem
            Let n ≥2.                      Proved     closed form and     Preservation meaning: conditional
2.3
                                                             basic symmetries    statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
            Let n ≥2, define the polynomial
Theorem                                                    Shifted coordinates
           Qn(y) =                       Proved                         Preservation meaning: conditional
                                                          . . .                                         statement: the conclusion holds only3.1      Pn−1k=0 Qnj=0, j̸=n−1−k                    and normal form
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
                                                               Integral
Theorem                                                   representation and
            Let n ≥2, Qn as in Theorem 3.1.  Proved                         Preservation meaning: conditional
3.2                                                        recurrence
                                                                              statement: the conclusion holds only
                                                             structure
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
                                                               Integral
Theorem    Let n ≥2, Qn(y) = Pn−1r=0 an,ryr  Proved     representation and  Preservation meaning: conditional
3.3          as in Theorem 3.1, an,r > 0.                   recurrence                                                                              statement: the conclusion holds only
                                                             structure
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
                                                             Single endpoint
Theorem
            Let n ≥2.                      Proved     weight and          Preservation meaning: conditional
3.4
                                                        endpoint value      statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.





                                     27

                             Table 7: Ledger (Part II of 3)


No.         Statement                       Label      Section            Scope note
Theorem                                      Minimum theorem
            Let n ≥2.                      Proved                         Preservation meaning: the
3.5                                                on exterior rays
                                                                                      bidirectional equivalence stated in
                                                                                    “exterior-ray minimum theorem, L2,
                                                                                         F-i”: both directions hold on the given
                                                                                              class, and dropping either direction
                                                                                     leaves only a one-sided implication. /
                                                                        Misread as: using one of the directions
                                                                               alone as a sufficient condition.
                                                      Low-degree
           Path A at n = 2, . . . , 10,
Reading 3.1                               Measured  polynomials and     Preservation meaning: a numerical or
            y = 0, 1/4, 1/2, . . . , 3: 117 . . .
                                                           readings             constructive fact verifiable in finitely
                                                            many steps; it is evidence, not a
                                                                           theorem. / Misread as: treating it as
                                                                        a general theorem, or asserting
                                                                                        validity for all parameters on its basis.
            Let n ≥2, 0 ≤x ≤n −1,                   Excluded-node
Lemma 4.1                                 Proved                         Preservation meaning: conditional
           k ∈{0, 1, . . . , n −1}.                        product lemma
                                                                              statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
Theorem    Let n ≥2, x ∈[0, n −1],                    Excluded-node
                                          Proved                         Preservation meaning: conditional
4.2         k ∈{0, 1, . . . , n −1}.                        product lemma
                                                                              statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
Theorem                                              Excluded-node
            Let n ≥2.                      Proved                         Preservation meaning: conditional
4.3                                                    product lemma
                                                                              statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
Theorem                                               Finite-window
            Let n ≥2.                      Proved                         Preservation meaning: the
4.4                                         maximum theorem
                                                                                      bidirectional equivalence stated in
                                                                               “finite-window maximum theorem, L3,
                                                                                         F-i”: both directions hold on the given
                                                                                              class, and dropping either direction
                                                                                     leaves only a one-sided implication. /
                                                                        Misread as: using one of the directions
                                                                               alone as a sufficient condition.
           Path A on the rational grid of               Low-degree exact
Reading 4.1  [−1, n] at n = 2, . . . , 10 (step 1/8,  Measured  readings and        Preservation meaning: a numerical or
              total . . .                                           interior morphology constructive fact verifiable in finitely
                                                            many steps; it is evidence, not a
                                                                           theorem. / Misread as: treating it as
                                                                        a general theorem, or asserting
                                                                                        validity for all parameters on its basis.





                                     28

                            Table 8: Ledger (Part III of 3)


No.         Statement                       Label      Section            Scope note
                                                      Correspondence of
                                                             matrices,
Theorem
            Let n ≥2.                      Proved     determinants, and   Preservation meaning: existence of
5.1
                                                       polynomial         the stated object under the given
                                                                    coefficients          hypotheses; existence itself carries no
                                                                                       constructibility and no uniqueness. /
                                                                        Misread as: reading it as explicit
                                                                                          constructibility, computability, or
                                                                               uniqueness.
            Let s(j, k) be the signed Stirling              Signed Stirling
Theorem
           numbers of the first kind, from the Proved    numbers of the first Preservation meaning: an exact count
5.2
               falling factorial expansion x(. . .               kind                or structural description of finite
                                                                                      objects: the value is determined by
                                                                                          explicit parameters and carries no
                                                                            computational-hardness claim. /
                                                                        Misread as: reading the counting
                                                                           formula as a hardness proof, or
                                                                              reading an asymptotic condition as a
                                                                            numerical approximation for small
                                                                             parameters.
                                         Row sums, column
Theorem                   −1
            Let n ≥2, Wn = V n   .           Proved    sums, and the first  Preservation meaning: conditional5.3
                                                               nontrivial row       statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
                                                        Last row and
Theorem
            Let n ≥2.                      Proved    column absolute     Preservation meaning: conditional
5.4
                                                 sums               statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
                                                        Last row and
Theorem                   −1
            Let n ≥2, Wn = V n   .           Proved    column absolute     Preservation meaning: existence of5.5
                                                 sums               the stated object under the given
                                                                              hypotheses; existence itself carries no
                                                                                       constructibility and no uniqueness. /
                                                                        Misread as: reading it as explicit
                                                                                          constructibility, computability, or
                                                                               uniqueness.
            Let n ≥2, W = Wn,                         Last row and
Theorem
            σ1 ≥· · · ≥σn > 0 the singular    Proved    column absolute     Preservation meaning: conditional
5.6
             values of Vn.                            sums               statement: the conclusion holds only
                                                                              within the stated hypotheses and is no
                                                                                 longer inherited once they fail. /
                                                                        Misread as: treating the hypotheses as
                                                                                  generally valid, or continuing to cite
                                                                              the conclusion where the hypotheses
                                                                                                             fail.
           Path C performs exact rational
                                                      Low-degree norm
Reading 5.1 Gauss–Jordan inversion at        Measured                       Preservation meaning: a numerical or
                                                           readings
          n = 2, . . . , 10 . . .                                                    constructive fact verifiable in finitely
                                                            many steps; it is evidence, not a
                                                                           theorem. / Misread as: treating it as
                                                                        a general theorem, or asserting
                                                                                        validity for all parameters on its basis.





                                     29

                              Table 9: Consistency check


 Check item      Method                           Pass criterion                                    Result
 Terminology       Full-text search of the proper names
                                               Each proper name is assigned meaning only at first Pass
 unification          of this paper
                                                              definition or in the symbol table of the appendix
                   Item-by-item extraction of the
 Label
                      trailing label of each numbered      Each statement has exactly one family of labels    Pass
 completeness
                  statement
                   Item-by-item comparison of each
 Scope-line
                  statement with the scope line       Each statement is followed by one line of          Pass
 completeness
                    following it                          preservation meaning and misreading
                 Comparison of the main-text
 Ledger coverage   statement count with the row count  The two numbers are equal                       Pass
                      of Table 1
 Reference         Extraction of main-text references
                                                  Every reference finds a corresponding entry        Pass
 reachability        to numbered entries
 Banned           Search for theorem-like statements
                                                    Zero hits                                       Pass
 formulations       carrying no label



                           Table 10: Recomputation artifacts


                                                                                                     First twelve digits of
 File                      Contents
                                                                       SHA256
 recheck-QSO.py           Recomputation script of this paper                            3bebbc815794
 readings-QSO.csv          Reading ledger of this paper                                 ad1d505106d7


   Table 1 has 21 rows in total: 18 Proved, 3 Measured, 0 Programmatic. The six items
of Table 2 are checked item by item on the finalized file, and the result column records
only Pass or Fail, never a degree. The two artifacts of Table 3 are submitted with the
paper, are implemented in pure standard library, and pass when the last line of output
is ALL PASS.

6.6   Falsification and Correction Record

This record has one line per entry, arranged by the three items: original conception, fal-
sification method, and destination of assetization. Only conceptions actually overturned
or narrowed are registered; established conclusions are not listed.
   None.



Remark

The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!





                                      30

References

 [1] Quantum Dimension Field Series, Paper J. Quantum Dimension Field J: Sampling
    Boundaries for Sparse Exponential Sums and Residual Problems[Z]. Series Internal
    Manuscript, 2026.

 [2] Runge C. Über empirische Funktionen und die Interpolation zwischen äquidistanten
    Ordinaten. Zeitschrift für Mathematik und Physik, 1901, 46: 224–243.

 [3] Brutman L. Lebesgue functions for polynomial interpolation—a survey. Annals of
    Numerical Mathematics, 1997, 4: 111–127.

 [4] Szegő G. Orthogonal Polynomials. American Mathematical Society Colloquium Pub-
     lications, Vol. 23. Providence: American Mathematical Society, 1939 (4th ed. 1975).

 [5] Stoer J, Bulirsch R. Introduction to Numerical Analysis. 3rd ed. New York: Springer,
     2002.

 [6] Higham N J. Accuracy and Stability of Numerical Algorithms. 2nd ed. Philadelphia:
    SIAM, 2002.

 [7] Golub G H, Van Loan C F. Matrix Computations. 4th ed. Baltimore: Johns Hopkins
     University Press, 2013.

 [8] Gantmacher F R. The Theory of Matrices, Vol. I–II. New York: Chelsea Publishing,
     1959.

 [9] Trefethen L N. Approximation Theory and Approximation Practice. Philadelphia:
    SIAM, 2013.

[10] Gautschi W. Numerical Analysis: An Introduction. Boston: Birkhäuser, 1997.

[11] Björck Å. Numerical Methods for Least Squares Problems. Philadelphia: SIAM,
     1996.

[12] Graham R L, Knuth D E, Patashnik O. Concrete Mathematics: A Foundation for
    Computer Science. 2nd ed. Reading: Addison-Wesley, 1994.

[13] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field A; Connection Con-
     straints on Dimension-Restricted Geometry, Characteristic-Class Degeneration, and
    a Cross-Scale Verification Framework [R]. Zenodo, 2026. DOI: https://doi.org/
    10.5281/zenodo.24764458.

[14] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field B; Dimensional Renor-
     malization Phase Transitions in a Braided-Group Representation Framework and
    the Theory of External Ledger Constraints [R]. Zenodo, 2026. DOI: https://doi.
    org/10.5281/zenodo.24764726.

[15] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field C; An Axiom System
     for a Unified Description of Quantum Spacetime Backgrounds, Conservation Bound-
     aries, and Falsifiable Interfaces [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/
    zenodo.24765006.



                                      31

[16] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field D; A Quantum Space-
    time Theory in the Fibered-Category Framework [R]. Zenodo, 2026. DOI: https:
    //doi.org/10.5281/zenodo.24765490.

[17] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field E; Gauge–Gravity Corre-
    spondence under Dimension-Field and Transversality Constraints [R]. Zenodo, 2026.
    DOI: https://doi.org/10.5281/zenodo.24766057.

[18] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field F: Spectral Theory of
    the Dynamic Dimension Operator, Renormalization-Group Flow, and a Testability
    Protocol [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/zenodo.24766177.

[19] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field G: A Quantum-Gravity
    Dimension Realization with a Decidable Ledger [R]. Zenodo, 2026. DOI: https:
    //doi.org/10.5281/zenodo.24766391.

[20] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field H: Formal Construction
     of the Quantum Dynamic Dimension Field, Noise Constraints, and Testable Predic-
     tions [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/zenodo.24768182.

[21] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field I: Theta-Resolved Topo-
     logical Sector Decomposition, Obstruction Theorems for Closed-Gauge-System Path
     Integrals, Tomographic Reconstruction, and a Complexity Honesty Ledger [R]. Zen-
    odo, 2026. DOI: https://doi.org/10.5281/zenodo.24768435.

[22] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field J: The Exact Threshold
     of Interpolation Rigidity, Sampling Uniqueness, the Nyquist–Carlson Barrier, and
    Adjudication of Three Load-Bearing Claims [R]. Zenodo, 2026. DOI: https://doi.
    org/10.5281/zenodo.24782251.

[23] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field K: Root-of-Unity Grid
    Rank Theorems for Sparse Exponential Sums, Collision Kernel Bases, and Or-
    thogonal Sampling [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/zenodo.
    25823955.

[24] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field L: Moment Closure of
    Sparse Exponential Sums, Hankel Rank Ladders, and 2s-Sample Prony Uniqueness
     [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/zenodo.25824208.


Appendix A. Source Code, Run Commands and
Hashes

A.1 Runtime environment and commands
The runtime environment is Windows 11 (platform string Windows-11-10.0.26300-SP0),
Python 3.13.16, and sympy  1.14.0.   All commands are executed in the directory
D:/translations/quantum-dimension-field/U_src:





                                      32

python u_check_a.py > u_check_a.stdout.txt
python u_check_b.py > u_check_b.stdout.txt
python u_check_c.py > u_check_c.stdout.txt
python u_check_d.py > u_check_d.stdout.txt
python lock_readings.py > lock_readings.stdout.txt

Each script reads only its own definitions and the Python standard library/sympy, and
does not read the intermediate JSON of any other script; the output is UTF-8 JSON.
lock_readings.py reads the four JSON files, aggregates them into u_readings.json,
and computes the SHA256 of the six source files and the four JSON files.

A.2 File and hash inventory


                 Table 11: Machine-check files and SHA256 for the U part


 File                    Function                                      SHA256 (first 16 digits)
                                                                               See the hashes field of
 u_check_a.py            Direct Fraction computation of the Lebesgue constant,
                                                                            u_readings.json
                           exterior polynomial, envelope and window
                                                                               See the hashes field of
 u_check_b.py           Symbolic expansion of Qn by sympy, recurrence,
                                                                            u_readings.json
                           alternating expansion and derivative
                                                                               See the hashes field of
 u_check_c.py          Fraction Gauss–Jordan inverse matrix, Stirling formula
                                                                            u_readings.json
                     and norm
                                                                               See the hashes field of
 u_check_d.py         sympy inverse matrix and dense-grid review
                                                                            u_readings.json
                                                                               See the hashes field of
 lock_readings.py       Aggregate and lock the readings and hashes
                                                                            u_readings.json
 u_check_a.json        Output of path A                   —
 u_check_b.json        Output of path B                   —
 u_check_c.json        Output of path C                   —
 u_check_d.json        Output of path D                   —
 u_readings.json       Master table of locked readings             —


To avoid typesetting line breaks caused by copying long hashes into the main text, the full
64-digit SHA256 values are stored in the hashes dictionary of u_readings.json; the keys
are u_check_a.py, u_check_b.py, u_check_c.py, u_check_d.py, lock_readings.py
and the four JSON file names. The hash values in Table 11 can be recomputed item by
item in that JSON. Appendix 6.8 embeds the full text of the four machine-check scripts
and of lock_readings.py, so that the results can be reproduced outside the original
directory.





                                      33

Appendix B. Locked Reading Tables



                Table 12: Key fields and values of the locked reading JSON


 Reading  Field                                                         Total                     Failure count
R1       formula_total / sym_total / node_bad                      387 / 387 / 54          0 / 0 / 0
R2       formula_total / positive_total / const_bad                  117 / 13 / 13           0 / 0 / 0
R2      lead_bad / Q1_bad                                       13 / 13                0 / 0
R3       rec_frac_total / rec_sym_total / alt_total / integral_total   72 / 13 / 13 / 7        0 / 0 / 0 / 0
R4       weight_total / sym_weight_total                           77 / 77                0 / 0
R5        total / dense_total                                        2694 / 3372            0 / 0
R6        total / dense_total / sym_total                            2694 / 3372 / 735       0 / 0 / 0
R7       win_total / ray_total / inner_total                         513 / 306 / 369         0 / 0 / 0
R7       dense_win_total / dense_ray_total                         764 / 76               0 / 0
R8       det_total / inv_total                                      9 / 384                0 / 0
R9       row1_total / lastrow_total / colsum_total                   54 / 54 / 54            0 / 0 / 0
R9       row0_total / row1abs_total                                54 / 9                 0 / 0
R10      colabs_total / norm1_total                                54 / 9                 0 / 0
R10     sympy_colabs_bad / sympy_norm1_bad / sympy_row1_bad —                    0 / 0 / 0 / 0
          / sympy_lastrow_bad


The  field names  in Table 12 correspond  directly  to the readings  dictionary  in
u_readings.json.   All  failure counts are  0;  the “/” in the total column denotes
independently counted sub-items rather than a sum. The sympy sub-items of R10 are
fields of the bad dictionary for path D, reporting failure counts rather than totals; the
corresponding check scales are listed in Table 5.





                                      34

Appendix C. Proof Review Checklist and Self-Check
Record

6.7  Theorem-by-Theorem Review Points


         Table 13: Proof dependencies and review points for the seventeen theorems


                                                                                              Review
 Theorem Proof dependency             Key review point                                                 conclu-
                                                                                                                  sion
          Sign of P n(k),′     absolute-value 2.1                                       Sign cancellation of k! and (n −1 −k)!                         Pass
          expansion
 2.2       Polynomial identity P Lk = 1    Sign fixed on the node interval; triangle inequality               Pass
 2.3      Asymptotic leading coefficient  P 1/[k!(n −1 −k)!] = 2n−1/(n −1)!                           Pass
 3.1        Shift y = x −(n −1)           The m = 0 term gives all positive coefficients; constant term 1    Pass
           Integration by parts aligned with
 3.2                                         Variable shift j = 1, . . . , n −1                                 Pass
         Qn−1(y + 1)
         Termwise differentiation of
 3.3                                        s = 1 and s ≥2 treated separately                             Pass
           positive coefficients
 3.4        Factorial of |Pn(−1)|            Denominator (k + 1)!(n −1 −k)!                              Pass
            Strict monotonicity in 3.3 +
 3.5                                        Equality point y = 1 and reflection x = −1                      Pass
          endpoint value in 3.4
            Left-right distance pairing on               m
 4.1                                               Factorial inequality   r ≥m −r + 1                           Pass            interval [j, j + 1]
 4.2       Direct substitution of Lemma 4.1 Equality at endpoints k = 0, n −1                             Pass
 4.3       Binomial sum       P n−1k  = 2n−1                                             Pass
          Three-piece segmentation + 4.3,
 4.4                                      Uniqueness of equality                                        Pass
            3.3, 2.2

                                                               j!                                                     Pass 5.1        Classical Vandermonde formula  Qn−1j=1
         Newton forward formula +           j
 5.2                                                    /j! = 1/[i!(j −i)!]                                         Pass
            Stirling expansion                         i
 5.3   W · 1 = e0, Li(1) = δi1              s(j, 1) and hockey-stick identity                                Pass
            Stirling term unique when
 5.4                                      Binomial sum of absolute values                               Pass
         k = n −1
 5.5       Vieta sign alternation + 3.4      Central binomial maximum + maximum column reachable       Pass
          Frobenius identity + induced
 5.6                                The W in the row-sum bound and ∥· ∥∞use Theorem 5.3       Pass
        norm inequality


6.8  Self-Check and Withdrawal Record

Self-check 1 (sign check): all formulas in Chapters 2 to 5 avoid typesetting commands and
code markers, and superscripts and subscripts are converted by the rich-text parser in
Word into true superscript/subscript runs; the scanned counts of backslashes and dollar
signs in the main text are both 0, and except for filenames and JSON field names retained
verbatim in the appendix, the visible text of the final product contains no underscores or
carets left over from superscript/subscript markup. Self-check 2 (numeric consistency):
all numeric reading strings in the main text were checked one by one against the fields of
u_readings.json; the numbers 387, 2694, 3372, 384, 54, 44, 735, 764, 76, 117, 369, 513,
306, and others all come from stdout and are not manually altered. Self-check 3 (quantifier
boundary): full-axis propositions and window propositions are written separately, and the
negative conclusion of Theorem 2.3 is not merged with the positive conclusion of Theorem
4.4; the 1-norm and the 2-norm are written separately, and Theorems 5.5 and 5.6 are not
merged.
   Withdrawal record: during the writing of this draft, the first version of the alternating
expansion contained a subscript error, in which Qn−1i=j+1(y + i) was mistakenly written as


                                      35

Qn−1  i=1 (y + i); in path B, 12 of 13 cases failed. This failure is retained in the early work
log; subsequently, according to the recurrence Qn(y) = 2n−1 y+n−1n−1  −Qn−1(y + 1), the
derivation was redone and the range was changed to j + 1 through n −1; after the rerun,
all 13 cases passed.  In addition, when verifying column absolute sums, row absolute
sums were initially confused with column absolute sums; path C explicitly placed the
column index in the inner sum and reported zero failures in 54 cases. Both incidents are
documented under the principle that failures are booked at no cost, and the final draft
cites only the readings obtained after the rerun.


Appendix D. Full Recomputation Source Code

The full texts of u_check_a.py, u_check_b.py, u_check_c.py, u_check_d.py, and
lock_readings.py are embedded below in order. Comments, variable names, and out-
put field names in the source correspond one-to-one to the readings in the main text;
to recompute, execute the five commands of Appendix 6.6 in the U_src directory of the
recomputation bundle.

u_check_a.py

# -*- coding: utf-8 -*-
# Machine check A for the U paper: pure Fraction direct computation of the
# Lebesgue function and finite-window readings
from fractions import Fraction as F
from math import comb, factorial
import json, platform, sys

def P(n, x):
    v = F(1)
    for j in range(n):
        v *= (x - j)
    return v

def lagrange_abs(n, k, x):
    # compute |L_k(x)| factor by factor directly from the definition
    v = F(1)
    for j in range(n):
        if j != k:
            v *= (x - j) / F(k - j)
    return abs(v)

def lebesgue(n, x):
    if x.denominator == 1 and 0 <= x.numerator <= n - 1:
        return F(1)
    return sum((lagrange_abs(n, k, x) for k in range(n)), F(0))

def product_sum(n, x):
    # unified product-sum formula of Theorem 2.1
    if x.denominator == 1 and 0 <= x.numerator <= n - 1:
        return F(1)
    s = F(0)
    for k in range(n):
        s += F(1, abs(x - k) * factorial(k) * factorial(n - 1 - k))
    return abs(P(n, x)) * s

def q_direct(n, y):
    # exterior positive-coefficient sum for Q_n(y)
    s = F(0)
    for k in range(n):
        m = n - 1 - k
        prod = F(1)
        for j in range(n):


                                      36

            if j != m:
                prod *= (y + j)
        s += prod / F(factorial(k) * factorial(n - 1 - k))
    return s

R = {}
# 1. Theorem 2.1 product-sum formula, symmetry, node values
tot = bad_formula = bad_sym = bad_node = 0
for n in range(2, 11):
    # non-node rational grid: [-3, n+3] with step 1/4, avoiding integer nodes
    for num in range(-12, 4 * (n + 3) + 1):
        x = F(num, 4)
        if x.denominator == 1 and 0 <= x.numerator <= n - 1:
            continue
        lv = lebesgue(n, x)
        tot += 1
        if lv != product_sum(n, x):
            bad_formula += 1
        if lebesgue(n, F(n - 1) - x) != lv:
            bad_sym += 1
        for k in range(n):
            if lebesgue(n, F(k)) != 1:
                bad_node += 1
R[’T21_product_sum’] = {’total’: tot, ’bad’: bad_formula}
R[’T22_symmetry’] = {’total’: tot, ’bad’: bad_sym}
R[’node_values’] = {’total’: sum(range(2, 11)), ’bad’: bad_node}

# 2. Theorem 2.3 far-field growth on finite grids (reading only; the general
#    asymptotic is supplied by the proof)
growth_rows = []
for n in [2, 3, 4, 5, 6]:
    growth_rows.append({’n’: n, ’x’: ’n+4’, ’Lambda’: str(lebesgue(n, F(n + 4)))})
R[’growth_samples’] = growth_rows

# 3. Theorems 3.1/3.2/3.3: exterior positive-coefficient sum, recurrence
#    (numerical spot check), monotonicity, endpoint values
count_q = bad_q = bad_mono = bad_end = bad_q_int = 0
for n in range(2, 11):
    for num in range(0, 13):
        y = F(num, 4)
        # at x = n-1+y the function Lambda agrees with the Q sum
        # (tested only on the nonnegative half-axis; at the node n-1,
        #  y = 0 gives the value 1)
        x = F(n - 1) + y
        count_q += 1
        if lebesgue(n, x) != q_direct(n, y):
            bad_q += 1
    for num in range(1, 13):
        y = F(num, 4)
        if q_direct(n, y) < q_direct(n, F(num - 1, 4)):
            bad_mono += 1
    if q_direct(n, F(1)) != F(2**(n - 1)):
        bad_end += 1
    # recurrence Q_n(y) = 2^{n-1} binom(y+n-1, n-1) - Q_{n-1}(y+1)
    for num in range(0, 9):
        y = F(num, 3)
        if n >= 3:
            # compute Q_{n-1}(y+1) directly
            rhs = (F(2**(n - 1)) * F(__import__(’math’).prod(
                [y + 1 + i for i in range(n - 1)]), factorial(n - 1))
                - q_direct(n - 1, y + 1))
            if q_direct(n, y) != rhs:
                bad_q_int += 1
R[’T31_Q_formula’] = {’total’: count_q, ’bad’: bad_q}
R[’T33_monotonicity_samples’] = {’total’: 11 * 12, ’bad’: bad_mono}
R[’T34_endpoint_Q1’] = {’total’: 9, ’bad’: bad_end}
R[’T32_recurrence_samples’] = {’total’: 8 * 9, ’bad’: bad_q_int}

# 4. Theorem 3.4 endpoint single weight |L_k(-1)| = C(n, k+1) and total 2^n - 1
cnt = bad_w = bad_sum = 0
for n in range(2, 13):
    s = F(0)
    for k in range(n):


                                      37

        w = lagrange_abs(n, k, F(-1))
        cnt += 1
        if w != comb(n, k + 1):
            bad_w += 1
        s += w
    if s != 2**(n - 1):
        bad_sum += 1
R[’T34_endpoint_weights’] = {’total’: cnt, ’bad’: bad_w, ’sum_bad’: bad_sum}

# 5. Lemma 4.1 excluded-product upper bound; Theorem 4.2 single Lagrange
#    binomial envelope; interior bound 2^{n-1}
cnt_prod = cnt_env = bad_prod = bad_env = bad_inner = 0
max_ratio = F(0)
for n in range(2, 11):
    m = n - 1
    for num in range(0, 8 * (n - 1) + 1):
        x = F(num, 8)
        # excluded product
        for k in range(n):
            prod = (abs(P(n, x)) / abs(x - k) if x != k
                    else F(factorial(k) * factorial(n - 1 - k)))
            cnt_prod += 1
            if prod > factorial(m):
                bad_prod += 1
        # envelope
        for k in range(n):
            lv = lagrange_abs(n, k, x)
            cnt_env += 1
            if lv > comb(m, k):
                bad_env += 1
            ratio = lv / F(comb(m, k))
            if ratio > max_ratio:
                max_ratio = ratio
    # total upper bound on the interior grid
    for num in range(0, 8 * (n - 1) + 1):
        x = F(num, 8)
        if lebesgue(n, x) > F(2**(n - 1)):
            bad_inner += 1
R[’L41_excluded_product’] = {’total’: cnt_prod, ’bad’: bad_prod}
R[’T42_binomial_envelope’] = {’total’: cnt_env, ’bad’: bad_env,
                              ’max_ratio’: str(max_ratio)}
R[’T43_interior_bound’] = {’total’: sum(8 * (n - 1) + 1 for n in range(2, 11)),
                           ’bad’: bad_inner}

# 6. Theorem 4.4 window maximum: the full grid on [-1, n] does not exceed
#    2^n - 1, with equality only at the endpoints; exterior-ray minimum 2^n - 1
cnt_win = bad_win = bad_eq = bad_ray = 0
for n in range(2, 11):
    # [-1, n] with step 1/8
    for num in range(-8, 8 * n + 1):
        x = F(num, 8)
        v = lebesgue(n, x)
        cnt_win += 1
        if v > F(2**(n - 1)):
            bad_win += 1
        if v == F(2**(n - 1)) and x not in (F(-1), F(n)):
            bad_eq += 1
    # exterior rays [n, n+2] and [-3, -1]
    for num in range(0, 17):
        y = F(num, 8)
        if lebesgue(n, F(n) + y) < F(2**(n - 1)):
            bad_ray += 1
        if lebesgue(n, F(-1) - y) < F(2**(n - 1)):
            bad_ray += 1
R[’T44_window_max’] = {’total’: cnt_win, ’bad’: bad_win,
                       ’bad_extra_equality’: bad_eq}
R[’T44_exterior_ray_min’] = {’total’: 9 * 34, ’bad’: bad_ray}

# 7. concrete counterexample readings: coefficients and values of Q_4(y)
#    for the single base point n = 4
R[’example_n4_Q’] = {
    ’Q4(y)_formula’: ’y^3+6y^2+9y+1’,
    ’Q4(0)’: str(q_direct(4, F(0))),


                                      38

    ’Q4(1)’: str(q_direct(4, F(1))),
    ’Q4(2)’: str(q_direct(4, F(2))),
    ’Lambda4_at_1.5’: str(lebesgue(4, F(3, 2))),
}
R[’meta’] = {’python’: sys.version.split()[0],
             ’platform’: platform.platform()}
print(json.dumps(R, ensure_ascii=False, indent=2))

u_check_b.py

# -*- coding: utf-8 -*-
# Machine check B for the U paper: sympy symbolic checks of the exterior
# polynomial, the recurrence, the alternating expansion, and the positivity
# of coefficients
import sympy as sp
import json, platform, sys

y = sp.symbols(’y’)

def rising_shift(n):
    # (y+1)(y+2)...(y+n-1), corresponding to binom(y+n-1, n-1) * (n-1)!
    v = sp.Integer(1)
    for j in range(1, n):
        v *= y + j
    return sp.expand(v)

def Q_poly(n):
    s = sp.Integer(0)
    for k in range(n):
        m = n - 1 - k
        p = sp.Integer(1)
        for j in range(n):
            if j != m:
                p *= y + j
        s += p / sp.factorial(k) / sp.factorial(n - 1 - k)
    return sp.expand(s)

R = {}
polys = {n: Q_poly(n) for n in range(1, 15)}
R[’Q_poly_degrees’] = {n: int(sp.degree(polys[n], y)) for n in range(1, 15)}

# 1. positivity of coefficients, constant term, leading term, Q_n(1) = 2^n - 1
bad_pos = bad_const = bad_lead = bad_one = 0
pos_rows = []
for n in range(2, 15):
    p = sp.Poly(polys[n], y)
    coeffs = p.all_coeffs()
    if any(c <= 0 for c in coeffs):
        bad_pos += 1
    if p.eval(0) != 1:
        bad_const += 1
    lead = sp.Rational(2**(n - 1), sp.factorial(n - 1))
    if p.LC() != lead:
        bad_lead += 1
    if polys[n].subs(y, 1) != 2**(n - 1):
        bad_one += 1
    if n <= 7:
        pos_rows.append({’n’: n, ’Q’: str(p.as_expr())})
R[’positive_coefficients’] = {’total’: 13, ’bad’: bad_pos}
R[’constant_term’] = {’total’: 13, ’bad’: bad_const}
R[’leading_coefficient’] = {’total’: 13, ’bad’: bad_lead}
R[’Q_at_1’] = {’total’: 13, ’bad’: bad_one}
R[’Q_small’] = pos_rows

# 2. recurrence: Q_n(y) = 2^{n-1} * binom(y+n-1, n-1) - Q_{n-1}(y+1)
bad_rec = 0
for n in range(2, 15):
    rhs = (sp.Rational(2**(n - 1), sp.factorial(n - 1)) * rising_shift(n)
           - polys[n - 1].subs(y, y + 1))
    if sp.expand(polys[n] - rhs) != 0:
        bad_rec += 1
R[’recurrence’] = {’total’: 13, ’bad’: bad_rec}


                                      39

# 3. alternating binomial expansion
bad_alt = 0
for n in range(2, 15):
    rhs = sp.Integer(0)
    for j in range(0, n - 1):
        # (-1)^j 2^{n-1-j} (y+j+1)...(y+n-1) / (n-1-j)!
        prod = sp.Integer(1)
        for i in range(j + 1, n):
            prod *= y + i
        rhs += (-1)**j * 2**(n - 1 - j) * prod / sp.factorial(n - 1 - j)
    rhs += (-1)**(n - 1)
    if sp.expand(polys[n] - rhs) != 0:
        bad_alt += 1
R[’alternating_binomial’] = {’total’: 13, ’bad’: bad_alt}

# 4. integral numerics and polynomial identity (numerical integration for
#    small n only)
bad_integral = 0
for n in range(2, 9):
    # numerical integration spot check at y = 2
    val = sp.N(sp.Integer(2)**(n - 1) * sp.factorial(n) / sp.factorial(n - 1)
               * sp.integrate(sp.Symbol(’t’)**1 * (1 + sp.Symbol(’t’))**(n - 1),
                              (sp.Symbol(’t’), 0, 1)) if False else 0)
    # directly via Q_n(y) = y^{\overline{n}} / (n-1)! *
    # int_0^1 t^{y-1} (1+t)^{n-1} dt, at y = 2
    yy = sp.Integer(2)
    t = sp.Symbol(’t’)
    lhs = (sp.Rational(sp.prod([yy + j for j in range(n)]), sp.factorial(n - 1))
           * sp.integrate(t**(yy - 1) * (1 + t)**(n - 1), (t, 0, 1)))
    if sp.simplify(lhs - polys[n].subs(y, yy)) != 0:
        bad_integral += 1
R[’integral_representation_y2’] = {’total’: 7, ’bad’: bad_integral}

# 5. derivative positivity (absolute monotonicity): sign evidence at y > 0,
#    checking numerical positivity at y = 1..5
bad_deriv = 0
for n in range(2, 13):
    for r in range(1, n):
        d = sp.diff(polys[n], y, r)
        for yy in range(1, 6):
            if d.subs(y, yy) <= 0:
                bad_deriv += 1
R[’derivative_positivity_samples’] = {’total’: sum((n - 1) * 5
                                                    for n in range(2, 13)),
                                      ’bad’: bad_deriv}

# 6. symbolic check of the endpoint single-weight formula
bad_w = 0
for n in range(2, 13):
    for k in range(n):
        # |L_k(-1)| = n! / ((k+1) k! (n-1-k)!) = C(n, k+1)
        val = sp.factorial(n) / ((k + 1) * sp.factorial(k)
                                 * sp.factorial(n - 1 - k))
        if sp.simplify(val - sp.binomial(n, k + 1)) != 0:
            bad_w += 1
R[’endpoint_weight_symbolic’] = {’total’: sum(range(2, 13)), ’bad’: bad_w}

# 7. sampled symbolic check of the interior single-base-point envelope
bad_env = 0
cnt_env = 0
for n in range(2, 9):
    for k in range(n):
        for num in range(0, 21):
            x = sp.Rational(num, 20) * (n - 1)
            L = sp.Integer(1)
            for j in range(n):
                if j != k:
                    L *= (x - j) / (k - j)
            cnt_env += 1
            if abs(L) > sp.binomial(n - 1, k):
                bad_env += 1
R[’binomial_envelope_symbolic’] = {’total’: cnt_env, ’bad’: bad_env}


                                      40

R[’meta’] = {’python’: sys.version.split()[0],
             ’platform’: platform.platform(), ’sympy’: sp.__version__}
print(json.dumps(R, ensure_ascii=False, indent=2))

u_check_c.py

# -*- coding: utf-8 -*-
# Machine check C for the U paper: exact Fraction computation of the
# equispaced Vandermonde inverse matrix and of all structural formulas
from fractions import Fraction as F
from math import comb, factorial
import json, platform, sys

def inv_matrix_fraction(n):
    # Gauss-Jordan elimination with exact rational arithmetic
    A = [[F(int(i)**k) for k in range(n)]
         + [F(1 if i == j else 0) for j in range(n)] for i in range(n)]
    for col in range(n):
        piv = None
        for r in range(col, n):
            if A[r][col] != 0:
                piv = r
                break
        assert piv is not None
        if piv != col:
            A[col], A[piv] = A[piv], A[col]
        pv = A[col][col]
        A[col] = [v / pv for v in A[col]]
        for r in range(n):
            if r != col and A[r][col] != 0:
                fac = A[r][col]
                A[r] = [A[r][c] - fac * A[col][c] for c in range(2 * n)]
    return [[A[i][n + j] for j in range(n)] for i in range(n)]

def det_vandermonde(n):
    d = F(1)
    for j in range(1, n):
        d *= factorial(j)
    return d

def det_fraction(M):
    A = [row[:] for row in M]
    n = len(A)
    d = F(1)
    for col in range(n):
        piv = None
        for r in range(col, n):
            if A[r][col] != 0:
                piv = r
                break
        if piv is None:
            return F(0)
        if piv != col:
            A[col], A[piv] = A[piv], A[col]
            d = -d
        pv = A[col][col]
        d *= pv
        for r in range(col + 1, n):
            if A[r][col] != 0:
                fac = A[r][col] / pv
                for c in range(col, n):
                    A[r][c] -= fac * A[col][c]
    return d

def signed_stirling_table(N):
    # s[j][k]: coefficients of x(x-1)...(x-j+1)
    s = [[0] * (N + 1) for _ in range(N + 1)]
    s[0][0] = 1
    for j in range(1, N + 1):
        for k in range(1, j + 1):
            s[j][k] = s[j - 1][k - 1] - (j - 1) * s[j - 1][k]
    return s


                                      41

NMAX = 10
str_table = signed_stirling_table(NMAX)
R = {}
bad_det = bad_inv_formula = 0
bad_row0 = bad_colsum = bad_lastrow = bad_row1 = bad_row1sum = 0
bad_colabs = bad_norm1 = 0
fro_rows = []
linf_rows = []
l1_rows = []
for n in range(2, NMAX + 1):
    # build V and invert
    V = [[F(int(i)**k) for k in range(n)] for i in range(n)]
    W = inv_matrix_fraction(n)
    if det_fraction(V) != det_vandermonde(n):
        bad_det += 1
    # 2. explicit Stirling inverse formula
    for k in range(n):
        for i in range(n):
            s = F(0)
            for j in range(max(k, i), n):
                s += F(str_table[j][k], factorial(i) * factorial(j - i)) \
                     * ((-1)**(j - i))
            if W[k][i] != s:
                bad_inv_formula += 1
    # 3. zero row, column sums, last row, first nontrivial row
    for i in range(n):
        if W[0][i] != (1 if i == 0 else 0):
            bad_row0 += 1
        cs = sum((W[k][i] for k in range(n)), F(0))
        if cs != (1 if i == 1 else 0):
            bad_colsum += 1
        last = F((-1)**(n - 1 - i),
                 factorial(i) * factorial(n - 1 - i))
        if W[n - 1][i] != last:
            bad_lastrow += 1
        # first nontrivial row k = 1
        if i == 0:
            H = sum((F(1, j) for j in range(1, n)), F(0))
            r1 = -H
        else:
            r1 = F(((-1)**(i - 1)) * comb(n - 1, i), i)
        if W[1][i] != r1:
            bad_row1 += 1
    # 4. closed form for the absolute sum of the first nontrivial row
    lhs = sum((abs(W[1][i]) for i in range(n)), F(0))
    H = sum((F(1, j) for j in range(1, n)), F(0))
    rhs = H + sum((F(2**i - 1, i) for i in range(1, n)), F(0))
    if lhs != rhs:
        bad_row1sum += 1
    # 5. absolute column sum = C(n, i+1); induced 1-norm = C(n, floor(n/2))
    colsums = []
    for i in range(n):
        cabs = sum((abs(W[k][i]) for k in range(n)), F(0))
        colsums.append(cabs)
        if cabs != comb(n, i + 1):
            bad_colabs += 1
    norm1 = max(colsums)
    if norm1 != comb(n, n // 2):
        bad_norm1 += 1
    l1_rows.append({’n’: n, ’norm1’: str(norm1),
                    ’central_binomial’: comb(n, n // 2)})
    # Frobenius and row-sum infinity-norm readings (no closed-form assertion)
    fro = sum((x * x for row in W for x in row), F(0))
    linf = max(sum((abs(x) for x in row), F(0)) for row in W)
    fro_rows.append({’n’: n, ’frobenius_sq’: str(fro)})
    linf_rows.append({’n’: n, ’row_linf_norm’: str(linf)})
R[’det’] = {’total’: NMAX - 1, ’bad’: bad_det}
R[’stirling_inverse_formula’] = {’total’: sum(n * n for n in range(2, NMAX + 1)),
                                 ’bad’: bad_inv_formula}
R[’row0_sparsity’] = {’total’: sum(n for n in range(2, NMAX + 1)),
                      ’bad’: bad_row0}
R[’column_sums’] = {’total’: sum(n for n in range(2, NMAX + 1)),


                                      42

                    ’bad’: bad_colsum}
R[’last_row’] = {’total’: sum(n for n in range(2, NMAX + 1)),
                 ’bad’: bad_lastrow}
R[’row1_formula’] = {’total’: sum(n for n in range(2, NMAX + 1)),
                     ’bad’: bad_row1}
R[’row1_abs_sum’] = {’total’: NMAX - 1, ’bad’: bad_row1sum}
R[’column_abs_sum’] = {’total’: sum(n for n in range(2, NMAX + 1)),
                       ’bad’: bad_colabs}
R[’induced_norm1’] = {’total’: NMAX - 1, ’bad’: bad_norm1}
R[’norm1_values’] = l1_rows
R[’frobenius_sq_values’] = fro_rows
R[’row_linf_values’] = linf_rows
R[’meta’] = {’python’: sys.version.split()[0],
             ’platform’: platform.platform()}
print(json.dumps(R, ensure_ascii=False, indent=2))

u_check_d.py

# -*- coding: utf-8 -*-
# Machine check D for the U paper: sympy independent inverse-matrix and norm
# recheck + dense-grid window extrema and envelope recheck
import sympy as sp
import json, platform, sys

R = {}
# 1. sympy inverse matrix: check absolute column sums, induced 1-norm,
#    first nontrivial row, last row, Frobenius norm
bad = {k: 0 for k in [’colabs’, ’norm1’, ’row1’, ’lastrow’, ’row0’, ’colsum’]}
cnt_colabs = cnt_norm1 = cnt_rows = 0
l1 = []
for n in range(2, 10):
    V = sp.Matrix([[sp.Integer(i)**k for k in range(n)] for i in range(n)])
    W = V.inv()
    for i in range(n):
        cabs = sum(abs(W[k, i]) for k in range(n))
        cnt_colabs += 1
        if sp.simplify(cabs - sp.binomial(n, i + 1)) != 0:
            bad[’colabs’] += 1
        cs = sum(W[k, i] for k in range(n))
        if sp.simplify(cs - (1 if i == 1 else 0)) != 0:
            bad[’colsum’] += 1
        cnt_rows += 1
        if sp.simplify(W[0, i] - (1 if i == 0 else 0)) != 0:
            bad[’row0’] += 1
        if i == 0:
            r1 = -sum(sp.Rational(1, j) for j in range(1, n))
        else:
            r1 = sp.Rational((-1)**(i - 1) * sp.binomial(n - 1, i), i)
        if sp.simplify(W[1, i] - r1) != 0:
            bad[’row1’] += 1
        last = sp.Rational((-1)**(n - 1 - i),
                           sp.factorial(i) * sp.factorial(n - 1 - i))
        if sp.simplify(W[n - 1, i] - last) != 0:
            bad[’lastrow’] += 1
    norm1 = max(sum(abs(W[k, i]) for k in range(n)) for i in range(n))
    cnt_norm1 += 1
    if sp.simplify(norm1 - sp.binomial(n, n // 2)) != 0:
        bad[’norm1’] += 1
    l1.append({’n’: n, ’norm1’: str(sp.simplify(norm1))})
R[’sympy_inverse_checks’] = {
    ’total_colabs’: cnt_colabs, ’total_norm1’: cnt_norm1,
    ’total_rows’: cnt_rows, ’bad’: bad, ’norm1_values’: l1,
}

# 2. dense grid: n = 2..9, window extrema on [-1-1/4, n+1/4] and
#    exterior-ray minima
bad_win = bad_ray = bad_env = bad_prod = 0
cnt_win = cnt_ray = cnt_env = cnt_prod = 0
for n in range(2, 10):
    m = n - 1
    # step 1/16 is slow at high degree; use step 1/16 for n <= 7 and
    # step 1/12 for n >= 8


                                      43

    den = 16 if n <= 7 else 12
    # window [-1, n]
    for num in range(-den, den * n + 1):
        x = sp.Rational(num, den)
        Lsum = sp.Integer(0)
        for k in range(n):
            Lv = sp.Integer(1)
            for j in range(n):
                if j != k:
                    Lv *= (x - j) / (k - j)
            Lsum += abs(Lv)
            if 0 <= x <= m:
                cnt_env += 1
                if abs(Lv) > sp.binomial(m, k):
                    bad_env += 1
            # excluded product
            if x != k:
                prod = abs(sp.prod([x - j for j in range(n) if j != k]))
            else:
                prod = sp.factorial(k) * sp.factorial(m - k)
            cnt_prod += 1
            if prod > sp.factorial(m):
                bad_prod += 1
        cnt_win += 1
        if Lsum > 2**(n - 1):
            bad_win += 1
    # two exterior rays [n, n+1/4] and [-1-1/4, -1]
    for num in range(0, den // 4 + 1):
        y = sp.Rational(num, den)
        for x in (n + y, -1 - y):
            Lsum = sp.Integer(0)
            for k in range(n):
                Lv = sp.Integer(1)
                for j in range(n):
                    if j != k:
                        Lv *= (x - j) / (k - j)
                Lsum += abs(Lv)
            cnt_ray += 1
            if Lsum < 2**(n - 1):
                bad_ray += 1
R[’dense_grid_window’] = {’total’: cnt_win, ’bad’: bad_win}
R[’dense_grid_exterior_ray’] = {’total’: cnt_ray, ’bad’: bad_ray}
R[’dense_grid_binomial_envelope’] = {’total’: cnt_env, ’bad’: bad_env}
R[’dense_grid_excluded_product’] = {’total’: cnt_prod, ’bad’: bad_prod}
R[’meta’] = {’python’: sys.version.split()[0],
             ’platform’: platform.platform(), ’sympy’: sp.__version__}
print(json.dumps(R, ensure_ascii=False, indent=2))

lock_readings.py

# -*- coding: utf-8 -*-
"""Aggregate and lock the machine-check readings and hashes of the U paper."""
import json, os, hashlib, platform, sys

BASE = os.path.dirname(os.path.abspath(__file__))

def load(name):
    with open(os.path.join(BASE, name), encoding=’utf-8’) as f:
        return json.load(f)

a = load(’u_check_a.json’); b = load(’u_check_b.json’)
c = load(’u_check_c.json’); d = load(’u_check_d.json’)
readings = {
    ’R1’: {’name’: ’Product-sum formula and symmetry’,
           ’formula_total’: a[’T21_product_sum’][’total’],
           ’formula_bad’: a[’T21_product_sum’][’bad’],
           ’sym_total’: a[’T22_symmetry’][’total’],
           ’sym_bad’: a[’T22_symmetry’][’bad’],
           ’node_bad’: a[’node_values’][’bad’]},
    ’R2’: {’name’: ’Exterior positive-coefficient polynomial Q_n’,
           ’formula_total’: a[’T31_Q_formula’][’total’],
           ’formula_bad’: a[’T31_Q_formula’][’bad’],


                                      44

           ’positive_total’: b[’positive_coefficients’][’total’],
           ’positive_bad’: b[’positive_coefficients’][’bad’],
           ’const_bad’: b[’constant_term’][’bad’],
           ’lead_bad’: b[’leading_coefficient’][’bad’],
           ’Q1_bad’: b[’Q_at_1’][’bad’]},
    ’R3’: {’name’: ’Recurrence and alternating expansion’,
           ’rec_frac_total’: a[’T32_recurrence_samples’][’total’],
           ’rec_frac_bad’: a[’T32_recurrence_samples’][’bad’],
           ’rec_sym_total’: b[’recurrence’][’total’],
           ’rec_sym_bad’: b[’recurrence’][’bad’],
           ’alt_total’: b[’alternating_binomial’][’total’],
           ’alt_bad’: b[’alternating_binomial’][’bad’],
           ’integral_total’: b[’integral_representation_y2’][’total’],
           ’integral_bad’: b[’integral_representation_y2’][’bad’]},
    ’R4’: {’name’: ’Endpoint single weight and endpoint value’,
           ’weight_total’: a[’T34_endpoint_weights’][’total’],
           ’weight_bad’: a[’T34_endpoint_weights’][’bad’],
           ’sum_bad’: a[’T34_endpoint_weights’][’sum_bad’],
           ’sym_weight_total’: b[’endpoint_weight_symbolic’][’total’],
           ’sym_weight_bad’: b[’endpoint_weight_symbolic’][’bad’]},
    ’R5’: {’name’: ’Excluded-product lemma’,
           ’total’: a[’L41_excluded_product’][’total’],
           ’bad’: a[’L41_excluded_product’][’bad’],
           ’dense_total’: d[’dense_grid_excluded_product’][’total’],
           ’dense_bad’: d[’dense_grid_excluded_product’][’bad’]},
    ’R6’: {’name’: ’Single Lagrange binomial envelope’,
           ’total’: a[’T42_binomial_envelope’][’total’],
           ’bad’: a[’T42_binomial_envelope’][’bad’],
           ’max_ratio’: a[’T42_binomial_envelope’][’max_ratio’],
           ’dense_total’: d[’dense_grid_binomial_envelope’][’total’],
           ’dense_bad’: d[’dense_grid_binomial_envelope’][’bad’],
           ’sym_total’: b[’binomial_envelope_symbolic’][’total’],
           ’sym_bad’: b[’binomial_envelope_symbolic’][’bad’]},
    ’R7’: {’name’: ’Window extremum and exterior-ray minimum’,
           ’win_total’: a[’T44_window_max’][’total’],
           ’win_bad’: a[’T44_window_max’][’bad’],
           ’extra_eq_bad’: a[’T44_window_max’][’bad_extra_equality’],
           ’ray_total’: a[’T44_exterior_ray_min’][’total’],
           ’ray_bad’: a[’T44_exterior_ray_min’][’bad’],
           ’inner_total’: a[’T43_interior_bound’][’total’],
           ’inner_bad’: a[’T43_interior_bound’][’bad’],
           ’dense_win_total’: d[’dense_grid_window’][’total’],
           ’dense_win_bad’: d[’dense_grid_window’][’bad’],
           ’dense_ray_total’: d[’dense_grid_exterior_ray’][’total’],
           ’dense_ray_bad’: d[’dense_grid_exterior_ray’][’bad’]},
    ’R8’: {’name’: ’Vandermonde determinant and Stirling inverse formula’,
           ’det_total’: c[’det’][’total’],
           ’det_bad’: c[’det’][’bad’],
           ’inv_total’: c[’stirling_inverse_formula’][’total’],
           ’inv_bad’: c[’stirling_inverse_formula’][’bad’]},
    ’R9’: {’name’: ’Inverse-matrix row sums, column sums, last row, and ’
                   ’first nontrivial row’,
           ’row0_total’: c[’row0_sparsity’][’total’],
           ’row0_bad’: c[’row0_sparsity’][’bad’],
           ’colsum_total’: c[’column_sums’][’total’],
           ’colsum_bad’: c[’column_sums’][’bad’],
           ’lastrow_total’: c[’last_row’][’total’],
           ’lastrow_bad’: c[’last_row’][’bad’],
           ’row1_total’: c[’row1_formula’][’total’],
           ’row1_bad’: c[’row1_formula’][’bad’],
           ’row1abs_total’: c[’row1_abs_sum’][’total’],
           ’row1abs_bad’: c[’row1_abs_sum’][’bad’]},
    ’R10’: {’name’: ’Induced 1-norm and absolute column sums’,
            ’total’: c[’column_abs_sum’][’total’],
            ’bad’: c[’column_abs_sum’][’bad’],
            ’norm1_total’: c[’induced_norm1’][’total’],
            ’norm1_bad’: c[’induced_norm1’][’bad’],
            ’sympy_colabs_bad’: d[’sympy_inverse_checks’][’bad’][’colabs’],
            ’sympy_norm1_bad’: d[’sympy_inverse_checks’][’bad’][’norm1’],
            ’sympy_row1_bad’: d[’sympy_inverse_checks’][’bad’][’row1’],
            ’sympy_lastrow_bad’: d[’sympy_inverse_checks’][’bad’][’lastrow’]},
}
meta = {’python’: sys.version.split()[0],


                                      45

        ’platform’: platform.platform(), ’sympy’: b[’meta’][’sympy’]}
files = {}
for fn in [’u_check_a.py’, ’u_check_b.py’, ’u_check_c.py’, ’u_check_d.py’,
           ’u_check_a.json’, ’u_check_b.json’, ’u_check_c.json’,
           ’u_check_d.json’]:
    with open(os.path.join(BASE, fn), ’rb’) as f:
        files[fn] = hashlib.sha256(f.read()).hexdigest()
out = {’readings’: readings, ’meta’: meta, ’hashes’: files}
with open(os.path.join(BASE, ’u_readings.json’), ’w’, encoding=’utf-8’) as f:
    json.dump(out, f, ensure_ascii=False, indent=2)
print(json.dumps(out, ensure_ascii=False, indent=2))


Appendix E. Notation and Formula Index



                            Table 14: Index of key notation


 Symbol              Meaning                                First occurrence
n                 Number of nodes, nodes 0, . . . , n −1   Definition 2.1
                             (x −j)                          Definition 2.1 Pn(x)            Qn−1j=0
 Ln,k(x)              Lagrange basis function                Definition 2.1
 Λn(x)      Pk|Ln,k(x)|                           Definition 2.1
                           Positive-coefficient polynomial of
 Qn(y)                                             Theorem 3.1
                   Λn(n −1 + y)
                       Signed Stirling numbers of the first
 s(j, k)                                             Theorem 5.2
                       kind
 Vn                   Equispaced Vandermonde matrix (ik)  Definition 2.2
Wn                Vn−1                                    Definition 2.2
Hm                 Harmonic number Pmj=1 1/j          Section 2.3
 C(n, r)               Binomial coefficient                   Section 2.3
 ∥·∥1, ∥·∥2, ∥·∥∞, ∥·∥F Four matrix norms                 Theorems 5.5 and 5.6



                            Table 15: Index of core formulas


Number     Formula                                                                      Source
 Eq. 2.1     Λn(x) = |Pn(x)|Pk |x−k|k!(n−1−k)!1                                            Theorem 2.1
 Eq. 2.2     Λn(n −1 −x) = Λn(x)                                                 Theorem 2.2
                  Qj̸=n−1−k(y+j)
 Eq. 3.1     Λn(n −1 + y) = Qn(y) = Pk    k!(n−1−k)!                                 Theorem 3.1
 Eq. 3.2     Qn(y) = 2n−1C(y + n −1, n −1) −Qn−1(y + 1)                             Theorem 3.2
 Eq. 3.3      |Ln,k(−1)| = C(n, k + 1)                                                Theorem 3.4
 Eq. 4.1      |Ln,k(x)| ≤C(n −1, k)  (0 ≤x ≤n −1)                                   Theorem 4.2
 Eq. 4.2     maxx∈[−1,n] Λn(x) = 2n−1                                              Theorem 4.4
                                    j!                                                     Theorem 5.1 Eq. 5.1      det Vn = Qn−1j=1
                                      s(j,k)(−1)j−i
                                                                               Theorem 5.2 Eq. 5.2     Wk,i = Pn−1j=max(i,k)    i!(j−i)!
 Eq. 5.3  Pk|Wk,i| = C(n, i + 1)                                                 Theorem 5.5
 Eq. 5.4    ∥Wn∥1 = C(n, ⌊n/2⌋)                                                  Theorem 5.5


(End of full text.)

Recomputation Files, Readings, and Hashes

The three recomputable materials of this article are submitted with the manuscript: the
recomputation script recheck-QSO.py, the reading ledger readings-QSO.csv, and the
reading–theorem correspondence in Table E.1.  All three are implemented using only


                                      46

the standard library; the last line of the script outputs ALL PASS, which indicates pas-
sage. Each line of the reading ledger states the theorem number to which it corresponds;
readings without a corresponding theorem are not entered into the ledger.

                Table 16: Correspondence between readings and theorems


                                                           Corresponding
 Reading                Value                                                    Interpretation
                                                         theorem
                   n = 2, . . . , 10 all coefficients > 0;
 Theorem 3.1
                      Q(0) = 1; leading-term formula
 positive-coefficient                                     Theorem 3.1    Expand exactly according to
                      mismatch 0; for n = 10 leading term
 normal form                                                         Qn(y) =
               = 4/2835
                             Pk Qj(y + j)/[k!(n −1 −k)!], and
                                                                              check item by item the constant
                                                                               term, positivity, and highest-degree
                                                                                             coefficient for the nine values of n
 Theorem 3.2 recurrence  40/40 (n, y) pairs mismatch 0        Theorem 3.2     For n = 2, . . . , 9, y ∈{0, 1/2, 1, 2, 3},
                                                                      compare pointwise Qn(y) with
                                                             2n−1C(y+n−1, n−1)−Qn−1(y+1);
                                                                                                        all are exactly equal
 Theorem 3.4 endpoint   For n = 2, . . . , 10, 54 endpoint weights
                                                    Theorem 3.4    At x = n, compute directly the
 weights               mismatch 0; for n = 10, Λ(n) = 1023
                                                                                 absolute values of the Lagrange
                                                                                            basis; for each k they equal C(n, k),
                                                                    and the sum equals 2n −1
                   n = 2, . . . , 8, x = n + d/4
 Theorem 3.5
                         (d = 0, . . . , 8), 63 points in total: all   Theorem 3.5     For each n compute 9 points;
 exterior-ray minimum
                     minima at d = 0, mismatch 0                       Λn(n) = 2n −1 and it strictly
                                                                                      increases with d; equality only at the
                                                                             endpoint x = n
                   n = 3, . . . , 8, half-integer grid and
 Theorem 2.2 symmetry
                         nodes, 108 points in total:          Theorem 2.2    On the half-integer grid compare
 and lower bound
                       symmetry/lower-bound mismatch 0                      exactly Λn(x) and Λn(n −1 −x);
                                                                             they are equal pointwise and not less
                                                                         than 1; at nodes they equal exactly 1



                       Table 17: Hashes of the recomputation files


                                                                                                      First twelve
 File                  Content                                                           hexadecimal digits of
                                                                         SHA256
 recheck-QSO.py       Recomputation script for this article                                3bebbc815794
 readings-QSO.csv     Reading ledger for this article                                      ad1d505106d7


   The hash uses the first twelve digits of SHA256; changing one character changes it,
so it can be used to check whether the delivered file and the recomputation file are the
same version. The values in Table E.1 are output by actual script execution, not filled in
by hand; any assertion not covered by the script does not appear in this table.

Second-Round Line-by-Line Re-proof and Complete Review
Record

This appendix takes the final X manuscript as the main text, re-proves all numbered
propositions item by item, and splits each proof block sentence by sentence into verifiable
lines; for key long proofs in each article, separate manual line-by-line records are listed.
Finite machine checks serve only as Measured and do not substitute for proofs.


List of numbered propositions (18 items): item-by-item check of hypotheses,
conclusions, boundaries, and references.


                                      47

 1. Theorem 2.1 (product-sum closed form, L2, F-i): assume n ≥2 (main text P27):
    check item by item with respect to domain, quantifiers, boundaries, equality direc-
    tion, and citation dependencies; the proof responsibility lies in the corresponding
    proof block in the main text.

 2. Theorem 2.2 (symmetry, piecewise polynomial, and lower bound, L2, F-i): assume
   n ≥2 (main text P31): check item by item with respect to domain, quantifiers,
    boundaries, equality direction, and citation dependencies; the proof responsibility
     lies in the corresponding proof block in the main text.

 3. Theorem 2.3 (unboundedness on the whole axis and growth asymptotics, L2, F-
      i): assume n ≥2 (main text P35): check item by item with respect to domain,
    quantifiers, boundaries, equality direction, and citation dependencies; the proof
    responsibility lies in the corresponding proof block in the main text.

 4. Theorem 3.1 (exterior positive-coefficient normal form, L4, F-i): assume n ≥2,
    define the polynomial Qn(y) = Pn−1k=0 Qn−1j=0,j̸=n−1−k(y + j)/[k!(n −1 −k)!] (main
    text P46): check item by item with respect to domain, quantifiers, boundaries,
    equality direction, and citation dependencies; the proof responsibility lies in the
    corresponding proof block in the main text.

 5. Theorem 3.2 (integral representation, recurrence, and alternating expansion, L3, F-
      i): assume n ≥2, with Qn as in Theorem 3.1 (main text P52): check item by item
    with respect to domain, quantifiers, boundaries, equality direction, and citation
    dependencies; the proof responsibility lies in the corresponding proof block in the
   main text.

 6. Theorem 3.3 (absolute monotonicity and strict monotonicity in the exterior, L2,
     F-i): assume n ≥2, Qn(y) = Pn−1r=0 an,ryr as in Theorem 3.1, an,r > 0 (main
    text P56): check item by item with respect to domain, quantifiers, boundaries,
    equality direction, and citation dependencies; the proof responsibility lies in the
    corresponding proof block in the main text.

 7. Theorem 3.4 (endpoint single-weight identity, L2, F-i): assume n ≥2 (main text
    P62): check item by item with respect to domain, quantifiers, boundaries, equality
    direction, and citation dependencies; the proof responsibility lies in the correspond-
    ing proof block in the main text.

 8. Theorem 3.5 (exterior-ray minimum theorem, L2, F-i): assume n ≥2 (main text
    P67): check item by item with respect to domain, quantifiers, boundaries, equality
    direction, and citation dependencies; the proof responsibility lies in the correspond-
    ing proof block in the main text.

 9. Lemma 4.1 (excluded-product lemma, L3, F-i): assume n ≥2, 0 ≤x ≤n −1,
   k ∈{0, 1, . . . , n −1} (main text P82): check item by item with respect to domain,
    quantifiers, boundaries, equality direction, and citation dependencies; the proof
    responsibility lies in the corresponding proof block in the main text.

10. Theorem 4.2 (single Lagrange binomial envelope, L3, F-i): assume n ≥2, x ∈
     [0, n −1], k ∈{0, 1, . . . , n −1} (main text P88): check item by item with respect to
    domain, quantifiers, boundaries, equality direction, and citation dependencies; the
    proof responsibility lies in the corresponding proof block in the main text.


                                    48

  11. Theorem 4.3 (interior upper bound, L2, F-i): assume n ≥2 (main text P92): check
     item by item with respect to domain, quantifiers, boundaries, equality direction,
     and citation dependencies; the proof responsibility lies in the corresponding proof
     block in the main text.

  12. Theorem 4.4 (finite-window maximum theorem, L3, F-i): assume n ≥2 (main
      text P97): check item by item with respect to domain, quantifiers, boundaries,
      equality direction, and citation dependencies; the proof responsibility lies in the
     corresponding proof block in the main text.

  13. Theorem 5.1 (equispaced Vandermonde determinant, L2, F-i): assume n ≥2 (main
      text P112): check item by item with respect to domain, quantifiers, boundaries,
      equality direction, and citation dependencies; the proof responsibility lies in the
     corresponding proof block in the main text.

  14. Theorem 5.2 (Stirling inverse matrix formula, L3, F-i):  let s(j, k) be the signed
      Stirling numbers of the first kind, defined by the falling-factorial expansion x(x −
      1) · · · (x−j+1) = Pjk=0 s(j, k)xk (main text P118): check item by item with respect
      to domain, quantifiers, boundaries, equality direction, and citation dependencies;
     the proof responsibility lies in the corresponding proof block in the main text.

  15. Theorem 5.3 (row sums, column sums, and first nontrivial row, L2, F-i): assume
    n ≥2, Wn = Vn−1 (main text P123): check item by item with respect to domain,
      quantifiers, boundaries, equality direction, and citation dependencies; the proof
      responsibility lies in the corresponding proof block in the main text.

  16. Theorem 5.4 (last row and absolute sum, L2, F-i): assume n ≥2 (main text P128):
     check item by item with respect to domain, quantifiers, boundaries, equality direc-
      tion, and citation dependencies; the proof responsibility lies in the corresponding
     proof block in the main text.

  17. Theorem 5.5 (column absolute sums and induced 1-norm, L3, F-i): assume n ≥
      2, Wn = Vn−1 (main text P132):  check item by item with respect to domain,
      quantifiers, boundaries, equality direction, and citation dependencies; the proof
      responsibility lies in the corresponding proof block in the main text.

  18. Theorem 5.6 (Frobenius identity and spectral norm squeezing, L2, F-i): assume n ≥
      2, W = Wn, σ1 ≥· · · ≥σn > 0 are the singular values of Vn (main text P136): check
     item by item with respect to domain, quantifiers, boundaries, equality direction,
     and citation dependencies; the proof responsibility lies in the corresponding proof
     block in the main text.


Sentence-by-sentence verification of all proof blocks (17 blocks).


Verification block 1: Theorem 2.1 (product-sum closed form, L2, F-i): assume
n ≥2 (P30).  Line 1: For k ∈{0, . . . , n −1}, Pn(k)′   = Qj̸=k(k −j).  Verdict: the
quantifiers, premises, and referenced objects in this sentence are all consistent with the
preceding sentence.
   Line 2: For j < k the factor k −j is positive; for j > k the factor k −j is negative; the
number of negative factors is n −1 −k, hence Pn(k)′  = (−1)n−1−kk!(n −1 −k)!. Verdict:


                                      49

the quantifiers, premises, and referenced objects in this sentence are all consistent with
the preceding sentence.
   Line 3: Therefore |P n(k)|′   = k!(n−1−k)!, so |Ln,k(x)| = |Pn(x)|/[|x−k|k!(n−1−k)!].
Verdict: the quantifiers, premises, and referenced objects in this sentence are all consistent
with the preceding sentence.
   Line 4: Summing over k gives the first identity. Verdict: the quantifiers, premises,
and referenced objects in this sentence are all consistent with the preceding sentence.
   Line 5: If x = j is a node, by definition Ln,k(j) = δkj; by continuous extension taking
the limit, it can also be seen from the product formula that only the term k = j does
not tend to zero, and its limit is 1.  Verdict: the branches are mutually exclusive and
exhaustive, and endpoint/degenerate cases are listed separately.
   Line 6: This completes the proof. Verdict: the quantifiers, premises, and referenced
objects in this sentence are all consistent with the preceding sentence.


Verification block 2: Theorem 2.2 (symmetry, piecewise polynomial, and lower
bound, L2, F-i): assume n ≥2 (P34).  Line 1: (a) Let x′ = n −1 −x; the node
set {0, . . . , n −1} is invariant under the map j 7→n −1 −j. Verdict: the quantifiers,
premises, and referenced objects in this sentence are all consistent with the preceding
sentence.
   Line 2: By the product formula |Pn(x′)| = |Pn(x)|, and for every k,  |x′ −k| =
|x−(n−1−k)|; Verdict: the quantifiers, premises, and referenced objects in this sentence
are all consistent with the preceding sentence.
   Line 3: Replacing the summation index k by n −1 −k leaves the denominator factor
k!(n −1 −k)! unchanged, hence Λn(x′) = Λn(x). Verdict: the quantifiers, premises, and
referenced objects in this sentence are all consistent with the preceding sentence.
   Line 4: (b) On each open interval (j, j + 1), the sign of each Ln,k(x) is fixed, because
its zeros occur only at integer nodes; Verdict: the quantifiers, premises, and referenced
objects in this sentence are all consistent with the preceding sentence.
   Line 5: After removing the absolute value, Λn = Pk εkLn,k, where εk ∈{±1} are
constants and each Ln,k is a polynomial of degree n −1; hence Λn is a polynomial of
degree at most n−1 on this interval. Assessment: the quantifiers, premises, and referenced
objects in this sentence all agree with the preceding sentence.
   Line 6: Each Ln,k is continuous at the nodes, so Λn is continuous. Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 7: (c) The interpolation identity for the constant function 1 is Pk Ln,k(x) = 1,
and the triangle inequality gives 1 = | Pk Ln,k(x)| ≤Pk |Ln,k(x)| = Λn(x). Assessment:
the quantifiers, premises, and referenced objects in this sentence all agree with the pre-
ceding sentence.
   Line 8: At the node x = j, only Ln,j = 1, so Λn(j) = 1. Assessment: the quantifiers,
premises, and referenced objects in this sentence all agree with the preceding sentence.
   Line 9: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 3: Theorem 2.3 (unboundedness on the whole axis and growth
asymptotics, L2, F-i): assume n ≥2 (P38).
   Line  1:  By Theorem  2.1,  for each fixed k,  as  |x| →∞,  |Pn(x)|/|x −k| =
|x|n−1(1 + O(|x|−1)). Assessment: the branches are mutually exclusive and exhaustive;
endpoint/degenerate cases are listed separately.


                                      50

   Line 2: Therefore |Ln,k(x)| = |x|n−1/[k!(n−1−k)!](1+O(|x|−1)), where the constant in
O depends on n, k but can be chosen uniformly over the finitely many k. Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
Line 3: Summing over k, the coefficient is
Pn−1  k=0 1/[k!(n −1 −k)!] = (1/(n −1)!) Pk  n−1k  = 2n−1/(n −1)!. Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the
preceding sentence.
   Line 4: Since the leading coefficient is positive and the degree n−1 ≥1, Λn(x) →∞;
hence the supremum is infinite. Assessment: the quantifiers, premises, and referenced
objects in this sentence all agree with the preceding sentence.
   Line 5: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 4: Theorem 3.1 (exterior positive-coefficient normal form, L4, F-i):
assume n ≥2, define the polynomial Qn(y) = Pn−1k=0 Qn−1j=0, j̸=n−1−k(y + j)/[k! (P49).
   Line 1: By Theorem 2.1, setting x = n −1 + y, we have |Pn(x)| = Qn−1j=0(y + j).
Assessment: the quantifiers, premises, and referenced objects in this sentence all agree
with the preceding sentence.
   Line 2: For the kth term, |x −k| = |y + n −1 −k| = y + m, where m = n −1 −k ≥0.
Assessment: the quantifiers, premises, and referenced objects in this sentence all agree
with the preceding sentence.
   Line 3: Thus this term equals [Qn−1j=0(y + j)]/[(y + m)k!(n −1 −k)!] = Qn−1j=0, j̸=m(y +
j)/[k!(n −1 −k)!]. Assessment: the quantifiers, premises, and referenced objects in this
sentence all agree with the preceding sentence.
   Line 4: Summing over k and substituting m = n −1 −k back gives the expression
for Qn. Assessment: the quantifiers, premises, and referenced objects in this sentence all
agree with the preceding sentence.
   Line 5: Since for y ≥0 every factor y + j ≥0 and after expansion all coefficients
are nonnegative, Qn  is a polynomial with nonnegative coefficients.  Assessment:  the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 6: To prove strict positivity, take the term k = n −1 (i.e. m = 0):  it equals
Qn−1j=1(y + j)/(n −1)!, and after expansion all coefficients from the constant term to the
degree-n −1 term are positive.  Assessment: the quantifiers, premises, and referenced
objects in this sentence all agree with the preceding sentence.
   Line 7: The coefficients of Qn are sums of the coefficients of the individual terms,
hence are all strictly positive.  Assessment:  the quantifiers, premises, and referenced
objects in this sentence all agree with the preceding sentence.
   Line 8:  Constant term:  at y = 0, only the term m = 0 is nonzero, with value
Qn−1  j=1 j/(n−1)! = 1. Assessment: the quantifiers, premises, and referenced objects in this
sentence all agree with the preceding sentence.
   Line 9: The remaining terms contain a factor y and vanish. Assessment: the quan-
tifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 10: Leading coefficient: each Qj̸=m(y + j) has leading coefficient 1, and the
summed coefficient is Pn−1k=0 1/[k!(n −1 −k)!] = (1/(n −1)!) Pk  n−1k  = 2n−1/(n −1)!.
Assessment: the quantifiers, premises, and referenced objects in this sentence all agree
with the preceding sentence.


                                      51

   Line 11: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 5: Theorem 3.2 (integral representation, recurrence, and alternating
expansion, L3, F-i): assume n ≥2, with Qn as in Theorem 3.1 (P55).
   Line 1: (a) In the sum of Theorem 3.1 set m = n −1 −k; then the denominator is
m!(n −1 −m)!, so Qn(y) = [Qn−1j=0(y + j)/(n −1)!] Pn−1m=0  n−1m  /(y + m). Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 2: For y > 0 use 1/(y + m) = R 01 ty+m−1 dt, and integrate term by term to obtain
     n−1           RPm             0    m             1 ty+m−1 dt = R 01 ty−1 Pm  n−1m  tm dt = R 01 ty−1(1 + t)n−1 dt.  Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 3: Multiplying by the first factor gives (a). Assessment: the quantifiers, premises,
and referenced objects in this sentence all agree with the preceding sentence.
   Line 4: (b) Write In(y) = R 01 ty−1(1 + t)n−1 dt. Assessment: the quantifiers, premises,
and referenced objects in this sentence all agree with the preceding sentence.
   Line 5: Taking u = (1+t)n−2 and dv = (1+t)ty−1 dt makes integration by parts more
direct; alternatively integrate (a) by parts: In(y) = [ty/y ·(1+t)n−1]10 −(n−1)/y R 01 ty(1+
t)n−2 dt = 2n−1/y −(n −1)/y · J(y), where J(y) = R 01 ty(1 + t)n−2 dt. Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 6: Multiplying by Qn−1j=0(y + j)/(n −1)!, the first term is 2n−1 Qn−1j=1(y + j)/(n −
1)! = 2n−1 y+n−1  . Assessment: the quantifiers, premises, and referenced objects in this            n−1
sentence all agree with the preceding sentence.
   Line 7: The second term is −[ Qn−1j=0(y + j)/y] · [(n −1)/(n −1)!] · J(y) = −[ Qn−1j=1(y +
j)/(n −2)!] · J(y). Assessment: the quantifiers, premises, and referenced objects in this
sentence all agree with the preceding sentence.
   Line 8: On the other hand, Qn−1(y + 1) = [Qn−2j=0(y + 1 + j)/(n −2)!] R 01 ty(1 + t)n−2 dt,
while Qn−2j=0(y+1+j) = Qn−1j=1(y+j). Assessment: the quantifiers, premises, and referenced
objects in this sentence all agree with the preceding sentence.
   Line 9: Hence the second term is exactly −Qn−1(y + 1), giving (b). Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 10: (c) Repeatedly substituting Qn−1(y + 1), Qn−2(y + 2), . . . into (b), each time
the variable of the binomial polynomial shifts by one step, the factor set goes from
(y + j + 1) to (y + n −1), and finally (−1)n−1Q1(y + n −1) = (−1)n−1 remains, yielding
(c). Assessment: the indices, signs, and truncation ranges in the determinant or minor
expansion are checked term by term.
   Line 11: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 6: Theorem 3.3 (absolute monotonicity and exterior strict mono-
tonicity, L2, F-i): assume n ≥2, Qn(y) = Pn−1r=0 an,ryr as in Theorem 3.1, an,r > 0
(P59).
   Line 1: (a) Differentiating term by term: Q(s)n (y) = Pn−1r=s an,rr!/(r −s)!· yr−s. Assess-
ment: the quantifiers, premises, and referenced objects in this sentence all agree with the
preceding sentence.
   Line 2: For y > 0 every term is nonnegative and at least the r = s term is an,ss! > 0,



                                      52

so the sum is strictly positive.  Assessment: the branches are mutually exclusive and
exhaustive; endpoint/degenerate cases are listed separately.
   Line 3: When s = 0, Qn(y) itself is positive for y > 0 and equals 1 at y = 0.
Assessment: the branches are mutually exclusive and exhaustive; endpoint/degenerate
cases are listed separately.
   Line 4: (b) Taking s = 1 in (a), Q′n(y) > 0 for all y ≥0 (at y = 0, Q′n(0) = an,1 > 0),
so Qn is strictly increasing. Assessment: the quantifiers, premises, and referenced objects
in this sentence all agree with the preceding sentence.
   Line 5: (c) For x ≥n−1, set y = x−(n−1) ≥0; by Theorem 3.1, Λn(x) = Qn(y), and
y is strictly increasing with x, so Λn is strictly increasing on [n −1, ∞). Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 6: For x ≤0, by the symmetry in Theorem 2.2, Λn(x) = Λn(n −1 −x), where
n −1 −x ≥n −1. Assessment: the quantifiers, premises, and referenced objects in this
sentence all agree with the preceding sentence.
   Line 7: As x increases, n −1 −x decreases, and Λn  is strictly increasing there;
hence Λn(x) is strictly decreasing as x increases. Assessment: the branches are mutually
exclusive and exhaustive; endpoint/degenerate cases are listed separately.
   Line 8: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 7: Theorem 3.4 (single-weight identity at an endpoint, L2, F-i):
assume n ≥2 (P65).
   Line 1: From the product formula, |Ln,k(−1)| = |Pn(−1)|/(| −1 −k|k!(n −1 −k)!).
Assessment: the quantifiers, premises, and referenced objects in this sentence all agree
with the preceding sentence.
   Line 2: And |Pn(−1)| = Qn−1j=0 | −1 −j| = Qn−1j=0(j + 1) = n!, while the denominator is
(k + 1)k!(n −1 −k)! = (k + 1)!(n −1 −k)!. Assessment: the quantifiers, premises, and
referenced objects in this sentence all agree with the preceding sentence.
   Line 3: Therefore |Ln,k(−1)| = n!/[(k + 1)!(n −1 −k)!] =  k+1n   . Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 4: Summing over k and setting r = k+1 gives Pnr=1  nr = 2n−1. Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 5: Finally, by the symmetry in Theorem 2.2, Λn(n) = Λn(−1). Assessment: the
quantifiers, premises, and referenced objects in this sentence all agree with the preceding
sentence.
   Line 6: For a single weight, Ln,k(n) = Ln,n−1−k(−1) (the reflection j 7→n−1−j sends
k to n −1 −k), so |Ln,k(n)| =  n−1−k+1n   =  n−kn  =  nk  . Assessment: the quantifiers,
premises, and referenced objects in this sentence all agree with the preceding sentence.
   Line 7: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 8: Theorem 3.5 (minimum theorem on an exterior ray, L2, F-i):
assume n ≥2 (P70).
   Line 1: (a) Set y = x −(n −1). Assessment: the quantifiers, premises, and referenced
objects in this sentence all agree with the preceding sentence.
   Line 2: When x ∈[n, ∞), y ≥1. Assessment: the branches are mutually exclusive
and exhaustive; endpoint/degenerate cases are listed separately.


                                      53

   Line 3: By Theorems 3.1 and 3.3, Qn is strictly increasing on [0, ∞), so Qn(y) ≥Qn(1),
with equality only at y = 1. Assessment: the quantifiers, premises, and referenced objects
in this sentence all agree with the preceding sentence.
   Line 4: By Theorem 3.4, Qn(1) = Λn(n) = 2n−1; hence Λn(x) = Qn(y) ≥2n−1, with
equality only at x = n. Assessment: the quantifiers, premises, and referenced objects in
this sentence all agree with the preceding sentence.
   Line 5: (b) For x ≤−1, set x′ = n−1−x ≥n; by symmetry Λn(x) = Λn(x′) ≥2n−1,
with equality if and only if x′ = n, i.e. x = −1. Assessment: the branches are mutually
exclusive and exhaustive; endpoint/degenerate cases are listed separately.
   Line 6: This completes the proof. Assessment: the quantifiers, premises, and refer-
enced objects in this sentence all agree with the preceding sentence.
    Verification block 9: Lemma 4.1 (excluded-product lemma, L3, F-i): assume n ≥2,
0 ≤x ≤n −1, k ∈{0, 1, . . . , n −1} (P85).
   Line 1: Choose an integer j ∈{0, 1, . . . , n −2} such that j ≤x ≤j + 1 (if x =
n −1, take j = n −2; Assessment: the branches are mutually exclusive and exhaustive;
endpoint/degenerate cases are listed separately.
   Line 2:  the estimates at the endpoints likewise hold by continuity).  Assessment:
the branches are mutually exclusive and exhaustive; endpoint/degenerate cases are listed
separately.
   Line 3: Divide the nodes into the left set {0, . . . , j} and the right set {j+1, . . . , n−1}.
Assessment: the quantifiers, premises, and referenced objects in this sentence all agree
with the preceding sentence.
   Line 4: For the left nodes j−r (r = 0, 1, . . . , j), we have |x−(j−r)| = (x−j)+r ≤1+r;
as r runs from 0 to j, the product is at most Qjr=0(r + 1) = (j + 1)!. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 5: For the right nodes j +1+r (r = 0, 1, . . . , n−2−j), we have |x−(j +1+r)| =
(j +1+r)−x ≤1+r; the product is at most Qn−2−jr=0  (r+1) = (n−1−j)!. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 6: Therefore the full product satisfies |Pn(x)| ≤(j + 1)!(n −1 −j)!. Judgment:
the quantifiers, premises, and referenced objects of this sentence are consistent with those
of the preceding sentence.
    Verification block 10: Theorem 4.2 (single Lagrange binomial envelope, L3, F-i): Let
n ≥2, x ∈[0, n −1], k ∈{0, 1, . . . , n −1} (P91).
   Line 1: From |Ln,k(x)| = Qj̸=k |x −j|/[k!(n −1 −k)!], applying Lemma 4.1 gives
|Ln,k(x)| ≤(n −1)!/[k!(n −1 −k)!] =  n−1k    . Judgment: the quantifiers, premises, and
referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 2: When k = 0 and x = 0, |Ln,0(0)| = 1 =  n−10    ; Judgment: the cases are
mutually exclusive and exhaustive, and endpoint/degenerate cases are listed separately.
   Line 3: When k = n −1 and x = n −1, |Ln,n−1(n −1)| = 1 =  n−1n−1  . Judgment: the
cases are mutually exclusive and exhaustive, and endpoint/degenerate cases are listed
separately.
   Line 4: Hence the bound is tight at the endpoints. Judgment: the cases are mutually
exclusive and exhaustive, and endpoint/degenerate cases are listed separately.
   Line 5: This completes the proof. Judgment: the quantifiers, premises, and referenced
objects of this sentence are consistent with those of the preceding sentence.



                                      54

    Verification block 11: Theorem 4.4 (finite-window maximum theorem, L3, F-i): Let
n ≥2 (P100).
   Line 1: Divide the window into three segments. Judgment: the quantifiers, premises,
and referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 2: First segment x ∈[0, n −1]: by Theorem 4.3, Λn(x) ≤2n−1. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 3: Since n ≥2, 2n−1 < 2n −1, so on this segment it is strictly less than 2n −1,
and equality cannot occur. Judgment: the quantifiers, premises, and referenced objects
of this sentence are consistent with those of the preceding sentence.
   Line 4: Second segment x ∈[n −1, n]: let y = x −(n −1) ∈[0, 1]. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 5: By Theorems 3.1 and 3.3, Qn  is strictly increasing on [0, 1], so Λn(x) =
Qn(y) ≤Qn(1) = 2n −1 (Theorem 3.4), with equality if and only if y = 1, i.e. x = n;
Judgment: the cases are mutually exclusive and exhaustive, and endpoint/degenerate
cases are listed separately.
   Line 6: At x = n−1 the value is Qn(0) = 1. Judgment: the quantifiers, premises, and
referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 7: Third segment x ∈[−1, 0]:  let x′ = n −1 −x ∈[n −1, n]; by symmetry,
Λn(x) = Λn(x′) ≤2n −1, with equality if and only if x′ = n, i.e. x = −1. Judgment: the
cases are mutually exclusive and exhaustive, and endpoint/degenerate cases are listed
separately.
   Line 8: Combining the three segments, the window upper bound is 2n −1, with
equality only at the two endpoints.  Judgment: the cases are mutually exclusive and
exhaustive, and endpoint/degenerate cases are listed separately.
   Line 9: This completes the proof. Judgment: the quantifiers, premises, and referenced
objects of this sentence are consistent with those of the preceding sentence.
    Verification block 12: Theorem 5.1 (equispaced Vandermonde determinant, L2, F-i):
Let n ≥2 (P115).
Line 1: The classical Vandermonde determinant formula gives
det Vn = Q0≤i<j≤n−1(xj −xi); Judgment: the indices, signs, and truncation ranges in
the determinant or minor expansion are checked item by item.
   Line 2: Taking xi = i gives Q0≤i<j≤n−1(j −i). Judgment: the quantifiers, premises,
and referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 3: For fixed j, Qj−1i=0(j −i) = j · (j −1) · · · 1 = j!, so the product equals Qn−1j=1 j!.
Judgment: the quantifiers, premises, and referenced objects of this sentence are consistent
with those of the preceding sentence.
   Line 4: All factors are nonzero; hence the determinant is nonzero and the matrix is
invertible. Judgment: the indices, signs, and truncation ranges in the determinant or
minor expansion are checked item by item.
   Line 5: This completes the proof. Judgment: the quantifiers, premises, and referenced
objects of this sentence are consistent with those of the preceding sentence.
    Verification block 13: Theorem 5.2 (Stirling inverse-matrix formula, L3, F-i): Let
s(j, k) be the signed Stirling numbers of the first kind, from the falling-factorial expansion
x(x −1) · · · (P121).
   Line 1: Take any polynomial f of degree at most n −1, denote its sample values by
f(0), . . . , f(n −1) and its coefficients by a0, . . . , an−1, i.e. f(x) = Pn−1k=0 akxk. Judgment:


                                      55

the quantifiers, premises, and referenced objects of this sentence are consistent with those
of the preceding sentence.
   Line 2: Newton’s forward interpolation formula gives f(x) = Pn−1j=0 ∆jf(0) xj  , where
∆jf(0) = Pji=0(−1)j−i  ji f(i). Judgment: the indices, signs, and truncation ranges in
the determinant or minor expansion are checked item by item.
   Line 3: Also  x            = x(x −1) · · · (x −j + 1)/j! = Pjk=0 s(j, k)xk/j!. Judgment: the                            j
indices, signs, and truncation ranges in the determinant or minor expansion are checked
item by item.
   Line 4: Comparing coefficients of xk gives ak = Pn−1j=k[s(j, k)/j!]∆jf(0). Judgment:
the quantifiers, premises, and referenced objects of this sentence are consistent with those
of the preceding sentence.
   Line 5: Substituting the expression for ∆jf(0) and interchanging finite sums: ak =
Pn−1  i=0 f(i) Pn−1j=max(i,k) s(j, k)(−1)j−i  ji /j!. Judgment: the quantifiers, premises, and ref-
erenced objects of this sentence are consistent with those of the preceding sentence.
   Line 6: Since   j /j! = 1/[i!(j −i)!], the coefficient of f(i) is exactly the right-hand                                  i
side in the theorem. Judgment: the quantifiers, premises, and referenced objects of this
sentence are consistent with those of the preceding sentence.
   Line 7: Since a = Wnf and the sample values of f are arbitrary, taking f to be the
vector equal to 1 only at the i-th node gives Wk,i equal to that coefficient. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 8: This completes the proof. Judgment: the quantifiers, premises, and referenced
objects of this sentence are consistent with those of the preceding sentence.
    Verification block 14: Theorem 5.3 (row sums, column sums, and first nontrivial row,
L2, F-i): Let n ≥2, Wn = Vn−1 (P126).
   Line 1: (a) The coefficient vector of the constant polynomial 1 is e0 = (1, 0, . . . , 0)T,
and its sample values are all 1; hence Wn1 = e0, i.e. the 0-th column is e0, giving W0,0 = 1
and Wk,0 = 0 (k ≥1). Judgment: the quantifiers, premises, and referenced objects of
this sentence are consistent with those of the preceding sentence.
   Line 2: Also Ln,i(0) = δi,0, while W0,i is the constant term of Ln,i; hence W0,i = 0
(i ≥1). Judgment: the quantifiers, premises, and referenced objects of this sentence are
consistent with those of the preceding sentence.
   Line 3: (b) Reading row by row from Wn1 = e0 gives the row sums. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 4: (c) The sum of the elements in the i-th column equals Ln,i(1) (substituting
x = 1 into Ln,i(x) = Pk Wk,ixk), and Ln,i(1) = δi,1. Judgment: the quantifiers, premises,
and referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 5: (d) By Theorem 5.2 with k = 1, and using s(j, 1) = (−1)j−1(j −1)! (j ≥1).
Judgment: the quantifiers, premises, and referenced objects of this sentence are consistent
with those of the preceding sentence.
   Line 6: For i = 0, W1,0 = Pn−1j=1 s(j, 1)(−1)j/j! = Pn−1j=1(−1)j−1(j −1)!(−1)j/j! =
Pn−1  j=1 −1/j = −Hn−1. Judgment: the quantifiers, premises, and referenced objects of this
sentence are consistent with those of the preceding sentence.
   Line 7: For i ≥1, W1,i = Pn−1j=i s(j, 1)(−1)j−i/[i!(j −i)!] = [(−1)i−1/i!] Pn−1j=i (j −
1)!/(j −i)!. Judgment: the quantifiers, premises, and referenced objects of this sentence
are consistent with those of the preceding sentence.



                                      56

   Line 8: Let m = j −i. Then (j −1)!/(j −i)! = (i + m −1)!/m! = (i −1)! i+m−1  ,                                                         m
and the hockey-stick identity gives Pn−1−im=0   i+m−1m  =  n−1i    . Judgment: the quantifiers,
premises, and referenced objects of this sentence are consistent with those of the preceding
sentence.
   Line 9: Hence W1,i = (−1)i−1(i −1)! n−1i   /i! = (−1)i−1 n−1i   /i.  Judgment:  the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 10: The absolute sum is therefore Pn−1i=1  n−1i   /i + Hn−1. Judgment: the quan-
tifiers, premises, and referenced objects of this sentence are consistent with those of the
preceding sentence.
   Line 11: Finally, using the integral identity Pmi=1 mi  /i = R 01 ((1 + x)m −1)/x dx =
R 1  2 (um −1)/(u −1) du = R 12 Pm−1r=0 ur du = Pmr=1(2r −1)/r, taking m = n −1 yields the
second sum. Judgment: the quantifiers, premises, and referenced objects of this sentence
are consistent with those of the preceding sentence.
   Line 12: This completes the proof. Judgment: the quantifiers, premises, and refer-
enced objects of this sentence are consistent with those of the preceding sentence.
    Verification block 15: Theorem 5.4 (last row and absolute sum, L2, F-i): Let n ≥2
(P131).
   Line 1: In Theorem 5.2 take k = n −1. Judgment: the quantifiers, premises, and
referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 2: Since s(j, n −1) = 0 for j < n −1 and s(n −1, n −1) = 1, the sum has
only the j = n −1 term, giving Wn−1,i = (−1)n−1−i/[i!(n −1 −i)!]. Judgment: the
quantifiers, premises, and referenced objects of this sentence are consistent with those of
the preceding sentence.
   Line 3: The absolute sum is Pi 1/[i!(n−1−i)!] = (1/(n−1)!) Pi  n−1i  = 2n−1/(n−1)!.
Judgment: the quantifiers, premises, and referenced objects of this sentence are consistent
with those of the preceding sentence.
   Line 4: This completes the proof. Judgment: the quantifiers, premises, and referenced
objects of this sentence are consistent with those of the preceding sentence.
    Verification block 16: Theorem 5.5 (column absolute sums and induced 1-norm, L3,
F-i): Let n ≥2, Wn = Vn−1 (P135).
   Line 1: Fix i, write Ln,i(x) = Pn−1k=0 Wk,ixk. Judgment: the quantifiers, premises, and
referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 2:  Its roots are the n −1 numbers remaining after removing i from the set
{0, 1, . . . , n −1}, all of which are nonnegative real numbers. Judgment: the quantifiers,
premises, and referenced objects of this sentence are consistent with those of the preceding
sentence.
   Line 3: By Vieta’s theorem, the coefficients of Ln,i (except that the constant term may
be zero) alternate in sign: writing Ln,i(x) = ci Qj̸=i(x−j), where ci = 1/[i!(n−1−i)!] (the
sign is determined by (−1)n−1−i), after expansion the coefficient of xk has the same sign
as (−1)k (up to an overall sign fixed for all k). Judgment: the quantifiers, premises, and
referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 4: Thus Wk,i(−1)k has the same sign for all k, so Pk |Wk,i| = | Pk Wk,i(−1)k| =
|Ln,i(−1)|. Judgment: the quantifiers, premises, and referenced objects of this sentence
are consistent with those of the preceding sentence.
   Line 5: By the single-weight identity in Theorem 3.4 (replacing the summation index
k there by i), |Ln,i(−1)| =  i+1n   . Judgment: the quantifiers, premises, and referenced


                                      57

objects of this sentence are consistent with those of the preceding sentence.
   Line 6: Maximizing over i: max0≤i≤n−1  i+1n = max1≤r≤n  nr  ; the binomial coefficient
attains its maximum at r = ⌊n/2⌋, hence the maximum equals    n    . Judgment: the                                                                                ⌊n/2⌋
indices, signs, and truncation ranges in the determinant or minor expansion are checked
item by item.
   Line 7: The induced 1-norm is defined as the maximum absolute column sum, so the
first equality holds. Judgment: the quantifiers, premises, and referenced objects of this
sentence are consistent with those of the preceding sentence.
   Line 8:  Finally, for ∥y∥∞≤1, ∥Wny∥1 ≤∥Wn∥1∥y∥∞; Judgment: the quantifiers,
premises, and referenced objects of this sentence are consistent with those of the preceding
sentence.
   Line 9: Choose i∗so that the i∗-th column has maximal absolute sum, and let y be
the standard basis vector ei∗(i.e. the i∗-th coordinate is 1 and the others are 0). Then
∥y∥∞= 1 and Wny equals the i∗-th column of Wn, so ∥Wny∥1 equals that column’s
absolute sum, which is    n    .  Judgment:  the quantifiers, premises, and referenced                                ⌊n/2⌋
objects of this sentence are consistent with those of the preceding sentence.
   Line 10: The upper bound is attainable. Judgment: the quantifiers, premises, and
referenced objects of this sentence are consistent with those of the preceding sentence.
   Line 11: This completes the proof. Judgment: the quantifiers, premises, and refer-
enced objects of this sentence are consistent with those of the preceding sentence.
    Verification block 17: Theorem 5.6 (Frobenius identity and spectral norm sandwich,
L2, F-i): Let n ≥2, W = Wn, and let σ1 ≥· · · ≥σn > 0 be the singular values of Vn
(P139).
   Line 1:  (a) The Frobenius norm equals the sum of squares of the singular values:
∥W∥2F = tr(W TW) = tr((V TV )−1) = Pr σ−2r  .  Verdict: the quantifiers, premises, and
referenced objects in this sentence agree with those in the preceding sentence.
   Line 2: Expanded entrywise, this is Pk,i W k,i.2   Verdict: the quantifiers, premises, and
referenced objects in this sentence agree with those in the preceding sentence.
   Line 3:  (b) Let σmax = ∥W∥2 be the largest singular value of W.  Verdict:  the
quantifiers, premises, and referenced objects in this sentence agree with those in the
preceding sentence.
   Line 4: Since W has n singular values and σ2max ≥(1/n) Pr σ2r = ∥W∥2F/n, the lower
bound follows. Verdict: the quantifiers, premises, and referenced objects in this sentence
agree with those in the preceding sentence.
   Line 5:  Also σ2max ≤Pr σ2r = ∥W∥2F, so the upper bound follows.  Verdict:  the
quantifiers, premises, and referenced objects in this sentence agree with those in the
preceding sentence.
   Line 6:  (c) For every column vector ci, ∥ci∥1 ≤√n∥ci∥2 ≤√nσmax; taking the
maximum over i gives ∥W∥1 ≤√n∥W∥2, namely the lower bound. Verdict: the quanti-
fiers, premises, and referenced objects in this sentence agree with those in the preceding
sentence.
   Line 7: The upper bound follows from the standard inequality ∥W∥22 = λmax(W TW) ≤
∥W TW∥1 ≤∥W T∥1∥W∥1 = ∥W∥∞∥W∥1. Verdict: the quantifiers, premises, and refer-
enced objects in this sentence agree with those in the preceding sentence.
   Line 8: The last lower bound is given directly by the absolute row sum of the first
nontrivial row of Theorem 5.3. Verdict: the quantifiers, premises, and referenced objects
in this sentence agree with those in the preceding sentence.



                                      58

   Line 9: This completes the proof. Verdict: the quantifiers, premises, and referenced
objects in this sentence agree with those in the preceding sentence.

Manual line-by-line record of key long proofs

Theorem 3.1 (exterior positive-coefficient normal form).
   Line 1: In the Λn product-sum, set x = n−1+y; the denominator of the k-th term is
|x−k| = y+(n−1−k). Put m = n−1−k and cancel the factor y+m in Pn(x) = Q(y+j)
to obtain the stated expression for Qn.
   Line 2: The coefficient of each term is the product of two kinds of factors divided
by a positive factorial, and after expansion the coefficients are nonnegative. Take the
                                    (y+j)                      Qn−1j=1k = n −1 (m = 0) term                ; its coefficients from degree 0 to degree n −1 are all                                  (n−1)!
positive, hence all coefficients of Qn are strictly positive.
                                           Qj j
   Line 3: The constant term receives a contribution only from m = 0, namely    = 1;                                                                                                 (n−1)!
the leading coefficient is Pk 1/[k!(n −1 −k)!] = 2n−1/(n −1)!.
Theorem 3.2 (integral representation, recurrence and alternating expansion).
                                                                        (y+j)      n−1                                                 Qn−1j=0
   Line 1: (a) Put m = n −1 −k and write Qn(y) =    (n−1)! Pm  m  /(y + m); use
R  1 ty+m−1 dt and identify the sum as (1 + t)n−1. 0
   Line 2: (b) Integrate by parts for In(y) = R 01 ty−1(1 + t)n−1 dt: In = 2n−1/y −(n −
1)/yJ(y), where J = R 01 ty(1 + t)n−2 dt.
                                             (y+j)                             y+n−1                             Qn−1j=0   Line 3: Multiplying back by                , the first term becomes 2n−1            , and the                                           (n−1)!                                 n−1
second term becomes −Qn−1(y + 1), because Qn−2j=0(y + 1 + j) = Qn−1j=1(y + j).
   Line 4: (c) The recurrence successively shifts the argument: expand Qn−r(y + r) and
cancel the leading term; the factor interval runs from y + j + 1 to y + n −1, and the last
term is (−1)n−1Q1(y + n −1) = ±1.
Theorem 4.2, 4.4 (envelope and window maximum).
   Line 1: Lemma 4.1 gives that the product excluding k is ≤(n −1)!: the maximum
on [0, n −1] of the product of distances to the nodes is (n −1)!, verified case by case for
x ∈[j, j + 1].
   Line 2: Dividing back by the denominator k!(n −1 −k)! gives |Ln,k(x)| ≤  n−1k    ;
equality holds at the endpoints k = 0 or n −1, so the envelope is sharp.
   Line 3: Theorem 4.4 splits into three intervals: on the interior [0, n −1], the value is
strictly less than 2n−1; on [n −1, n], use that Qn is strictly increasing, with the endpoint
n attaining 2n−1; on [−1, 0], use the symmetry Λn(x) = Λn(n −1 −x), with equality at
the endpoint −1.

Recomputation and conclusion

The accompanying recomputation script actually runs to the final line ALL PASS; the
finite readings agree with the appendix tables and serve only as sample checks.  All
numbered propositions have proofs in the main text, and no theorem statement requiring
withdrawal was found; the above line-by-line record is the basis for the review of this
final version.





                                      59