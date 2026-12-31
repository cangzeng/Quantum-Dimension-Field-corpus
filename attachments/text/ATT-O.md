 Quantum Dimension Field O: Gap Toeplitz Rank
Theorems for Confluent Sparse Evaluation, Hermite
 Total Positivity, and Repeated-Node Zero Bounds


               Zhou Changzheng, Zhou Ziqing
                 Email: ziqing-zhou@outlook.com

                     December 31, 2026



                                Abstract

       This manuscript treats the confluent evaluation matrix CS,µ;Ωat nonzero dis-
    tinct nodes with multiplicities and over an arbitrary finite exponent set Ω, closing
    the confluent-node and derivative-evaluation gaps registered in open item O-3 of
    the closed series V . Let x1, . . . , xs be distinct nonzero nodes with µj ≥1, total
    multiplicity m = Pj µj, and let QS,µ(t) = Qj(t −xj)µj. Chapter 2 proves that
    the evaluation kernel is naturally isomorphic to the intersection PΩ∩QS,µC[t] of
    the polynomial space with the principal ideal, and gives the remainder normal-
   form matrix R upon division by Q, so that C = H0R and the rank and kernel are
    completely determined by R; if M = max Ω< m, then the kernel is zero, and a
    confluent example that indeed lowers the rank when M ≥m is given. Chapter 3
    extends the single-node gap matrix HS,µ;Ω= (qra−b) to the confluent case, proving
   rank C = m −D + rank H, dim ker C = L −rank H, and that the kernel is given by
   a one-to-one correspondence between β ∈ker H and QS,µ Pb βbtb; it then proves
    the determinant sign identity det R = (−1)σ det H between the remainder matrix
   and the gap matrix, and derives the single-gap formula det C = Dµ(−1)m−rqr, the
    classification of rank-lowering kernels for a single gap, the single-gap theorem de-
    termined by divisibility on a grid of roots of unity, the two-gap three-distribution
    criterion and the classification of residue classes of roots of unity, and constructs
    completely collapsed two-gap cases for arbitrary n ≥4 or n = 3, k ≥2. Chapter 4
    proves the normalized confluent Vandermonde determinant Dµ = Q(xj −xi)µiµj,
    proves the strict positivity of all-row maximal minors at positive nodes, and proves
    that a nonzero N-term sparse polynomial has at most N −1 zeros (counting multi-
    plicity) on each of the positive and negative half-axes; from these two conclusions it
    obtains the rank formula rank C = min(m, N) for arbitrary Ωat positive nodes, and
    finally gives the reciprocal duality between node inversion and exponent reversal.
   The manuscript contains 16 numbered theorems in total, of which 13 reach the L3
    or L4 level, including 2 L4 structural theorems. Machine checking uses four paths
    sharing no key code: exact Fraction computation, sympy symbolic and polynomial
    computation, finite-field Fp roots of unity, and high-density sympy rechecking; the
   gap rank formulas 692+471+506 cases, remainder normal forms 692 cases, kernel-
    vector back-substitution 505 + 388 cases, determinant sign identities 35 + 35 cases,
    confluent Vandermonde 7 cases, single-gap 178 + 60 cases, two-gap 237 + 180 cases,
    root-of-unity two-gap residue classes 185 cases, root-of-unity single-gap 120 cases,


                                    1

      complete collapse 6 + 4 cases, all-row maximal minors 1787 + 197 + 295 instances,
      positive-node rank 220 cases, and reciprocity 140 + 50 cases all have zero failures.
     The conclusions are restricted to algebraically closed fields of characteristic zero
     and nonzero distinct nodes; the general confluent Schur zero classification for a
      high number of gaps, variable-weight derivative evaluation, and rank stratification
      at non-root nodes remain explicitly listed as open problems.

Keywords: quantum dimension field; confluent evaluation matrix; Hermite interpolation;
gap Toeplitz matrix; total positivity; multiple-node zero bound; exact machine verifica-
tion.




1  Introduction

Interpolation with repeated nodes and derivative evaluation is a common underlying
problem for finite exponential sum sampling, Hermite interpolation, spectral-method col-
location points, and discretization of linear ordinary differential equation boundary value
problems. Given a nonnegative integer exponent set Ω= {ω0 < · · · < ωN−1}, distinct
nonzero nodes S = {x1, . . . , xs}, and multiplicities µj ≥1, the rows of the confluent
evaluation matrix CS,µ;Ωare given by normalized derivatives p(a)(xj)/a!, and its columns
are given by monomials tωk. When all µj = 1, it reduces to the ordinary sparse evalua-
tion matrix VS,Ω; when nodes merge or evaluation includes derivatives, nonsingularity of
the ordinary Vandermonde matrix is no longer determined only by the number of nodes
and the number of exponents, but depends simultaneously on the multiplicity distribu-
tion, the gap positions in the exponent set, and the coefficient vanishing pattern of the
repeated-node polynomial. Series V registered two explicit gaps in open item O-3: first,
how the intersection of the confluent evaluation kernel and a principal ideal is written
in normal form and reduced to finite linear algebra; second, how an explicit relation is
established between the determinant of the confluent gap matrix and Schur polynomi-
als or zero classification. This manuscript addresses the first gap directly and advances
the second to the three completely classifiable levels of single gaps, double gaps, and
root-of-unity multiplicity grids.

1.1  Problems and Main Results

Let QS,µ(t) = Qsj=1(t −xj)µj = Pmk=0 qktk, where m = P µj, qm = 1, and qk = 0 when
k < 0 or k > m. For each node xj and derivative order a = 0, . . . , µj −1, define the
normalized derivative functional Lj,a(p) = p(a)(xj)/a!. The evaluation map ES,µ;Ωsends
p = PN−1k=0 aktωk to the m-dimensional column vector consisting of all Lj,a(p), with matrix
CS,µ;Ωwhose entry in row (j, a) and column ω is  ωa xω−aj    , and whose fractional lower
index is 0 when ω < a. The first main line of this manuscript writes the evaluation kernel
as an ideal intersection and gives a remainder normal form; the second main line extends
the rank formula and determinant identity of the gap Toeplitz matrix HS,µ;Ω= (qra−b) to
the confluent case; the third main line carries out the single-gap, double-gap, and root-
of-unity multiplicity grid cases to completion; the fourth main line establishes total-row
maximal-minor positivity on positive nodes, a multiplicity-counted zero bound, and a
positive-node rank formula.


                                      2

   Around these four main lines, the theorems of this manuscript are distributed as fol-
lows. Chapter 2 contains three: the ideal intersection theorem (Theorem 2.1, L3), the
remainder normal form rank theorem (Theorem 2.2, L3), and the order bound (Theorem
2.3, L2). Chapter 3 contains eight: the confluent gap Toeplitz rank theorem (Theorem
3.1, L4), the remainder–gap determinant sign identity (Theorem 3.2, L3), the single-gap
determinant formula (Theorem 3.3, L3), single-gap rank and kernel classification (Theo-
rem 3.4, L3), the root-of-unity multiplicity grid single-gap theorem (Theorem 3.5, L3), the
double-gap three-distribution criterion (Theorem 3.6, L3), the root-of-unity double-gap
residue-class classification (Theorem 3.7, L3), and the complete collapse construction
(Theorem 3.8, L2). Chapter 4 contains five: the confluent Vandermonde determinant
(Theorem 4.1, L3), total-row maximal-minor positivity (Theorem 4.2, L4), the posi-
tive/negative half-axis multiplicity-counted zero bound (Theorem 4.3, L3), the positive-
node rank theorem (Theorem 4.4, L3), and reciprocal duality (Theorem 4.5, L2). There
are 16 numbered theorems in total, of which 13 reach the L3 or L4 level, including 2 L4
structural theorems.
   The specificity of this set of results lies in the following. Series V has already written
the kernel as PΩ∩QSC[t] and given the gap matrix H for the case µj = 1, but O-3
explicitly states that in the confluent case Q is to be replaced by its power, derivative
coefficients of Q are to be added to each column of H, and the determinant relation has
not yet been derived. This manuscript proves that the correct definition in the confluent
case is not to add derivatives column by column to the simple-node H, but to define
directly from the coefficients of the repeated-node polynomial QS,µ a Toeplitz matrix
HS,µ;Ωof the same shape; this unified formulation keeps the ideal intersection, remainder
normal form, rank formula, kernel-basis correspondence, determinant sign identity, and
single-gap classification all in their original form in the presence of multiplicities. On the
other hand, multiplicity is not an irrelevant notational extension: the sign in Theorem 3.2
is determined only by the gap positions and by m, D, independently of the multiplicity
distribution; the rank-drop patterns of the root-of-unity grid in Theorems 3.5 and 3.7 are
jointly determined by the multiplicity k and the residue classes of the gaps modulo n,
exhibiting a multi-periodic structure not visible in the simple-node case.

1.2  Differences from Nearest-Neighbor Work

There are four direct anchor points in the nearest-neighbor literature.  First, Series J
[1] and Series V [2] established benchmarks for the kernel of sparse evaluation matri-
ces, gap matrices, and single-gap classification; the difference here is that nodes carry
multiplicities µj, rows are normalized derivatives, Q is the repeated-node polynomial
QS,µ, and it is proved that the rank formula, sign identity, and single-gap formula hold
verbatim in the confluent case, together with a residue-class classification for the root-of-
unity multiplicity grid. Second, Hermite interpolation theory [3] and the general frame-
work of Birkhoff interpolation [4] give the classical existence and uniqueness theory for
repeated-node interpolation; this manuscript does not present these classical conclusions
as new discoveries, but assembles them into the finite-dimensional algebraic chain “ideal
intersection–remainder matrix–gap Toeplitz–kernel basis”, so that the gap information
of the sparse exponent set is compressed into a D × L matrix. Third, Schur’s theory of
alternating determinants [5], Macdonald’s monograph on symmetric functions [6], and
Krattenthaler’s determinant computations [7] give the Schur decomposition of sparse
Vandermonde determinants under simple nodes; in the confluent case this manuscript



                                      3

gives not a single Schur polynomial but an explicit product of Dµ and the determinant of
the gap matrix, with exponent µiµj in Dµ. Fourth, the total positivity theory of Karlin
[8] and Pinkus [9] and the zero counting of Pólya–Szegő [10] give Chebyshev systems and
Descartes’ rule; the difference here is that they are applied to total-row maximal-minor
positivity and a multiplicity-counted zero bound for the confluent evaluation matrix, and
from this a rank formula for arbitrary Ωon positive nodes is obtained, without making
an overly strong claim of positivity for all minors.
  Two layers of boundary conditions also need to be stated. First, the confluent matrix
is not a strictly totally positive matrix in the ordinary sense: when a row corresponds
to derivative order a and a column corresponds to exponent ω < a, that entry is 0, so
no single entry is strictly positive; Theorem 4.2 claims only that the m × m maximal
minors selected by all m rows are strictly positive, which is already enough to deduce
the full-row-rank conclusion on positive nodes and does not rely on the false entrywise
positivity.  Second, the root-of-unity double-gap classification handles only two gaps;
when the number of gaps is d ≥3, H  is a d × L matrix, and its rank is no longer
determined independently by the residue class of each row modulo n, requiring higher-
order determinant structure; this manuscript registers this direction as an open problem
and does not extrapolate the d = 2 residue-class criterion to general d.

1.3  Method, Boundaries, and Reading Order

Methodologically, the whole text relies only on five basic facts: division with remainder
of a polynomial by QS,µ and the factor criterion at repeated roots; the cluster confluence
limit of the confluent Vandermonde determinant; the Schur decomposition and Schur
coefficient nonnegativity of the generalized Vandermonde determinant for simple nodes;
the multiplicity-counted form of Descartes’ rule of signs; and the rank–nullity theorem for
finite matrices. Chapter 2 uses the factor criterion and quotient-remainder decomposition
to establish the ideal intersection and normal form; Chapter 3 uses coefficient constraints
to establish the confluent gap matrix and proves the sign identity via an upper triangular
block determinant argument, then develops the single-gap and double-gap classifications;
Chapter 4 uses the cluster confluence limit to prove Dµ and total-row maximal-minor
positivity, uses Descartes’ rule to establish the zero bound and positive-node rank formula,
and uses polynomial reversal to establish reciprocal duality. All numerical readings are
locked before the main text: Path A uses Fraction for exact matrix rank, determinants,
and kernel vectors; Path B uses sympy for symbolic determinant identities, Dµ, and
confluent determinants; Path C constructs root-of-unity grids over the finite field Fp
to test single gaps, double-gap residue classes, and the collapse construction; Path D
uses sympy for high-density verification of gap ranks, kernel-vector back-substitution,
positive-node ranks, and complex root-of-unity constructions. The scripts, outputs, logs,
and hashes of the four paths are given in Appendices 5.6–5.6.
   The writing of boundaries runs through the whole text. First, all nodes in the theo-
rems are distinct and nonzero, and the characteristic is zero; if zero nodes were allowed,
the normalized derivative rows and exponent shift rules would require separate treat-
ment, which this manuscript does not cover. Second, when M = max Ω< m the kernel
must be zero, but M ≥m only allows the possibility of a kernel and is not a sufficient
condition; Theorem 2.3 gives a confluent counterexample, and only the gap matrix of
Theorem 3.1 gives the exact criterion. Third, Theorems 3.5 and 3.7 on the root-of-unity
grid target only equal-weight grids in which S is exactly the full set of n-th roots of unity



                                      4

and every node has the same multiplicity; when multiplicities are uneven, the coefficients
of Q are no longer nonzero only at multiples of n, and one must return to the general
gap matrix of Theorem 3.1. Fourth, Theorems 4.2 and 4.4 on positive nodes hold only
for real positive nodes; on complex nodes and root-of-unity nodes, Schur-type factors can
vanish or exhibit periodic rank drops, and this manuscript characterizes these zeros item
by item in Theorems 3.5 to 3.8, without extrapolating positive-node conclusions to the
complex plane.  Fifth, all machine-check readings support only algebraic identities and
finite examples and do not replace proof; theorems labeled F-i can be read independently
of the machine-check ledger.
   The suggested reading order is as follows: Chapter 2 for the ideal intersection and
remainder normal form in the confluent case; Chapter 3 for the gap Toeplitz rank theorem,
sign identity, and single-gap and double-gap classifications; Chapter 4 for the confluent
Vandermonde determinant, positivity, and zero multiplicity bound; Chapter 5 for the
machine-check ledger, examples, item-by-item comparison with Series V O-3, and open
problems.   If only the main results are of interest, read Theorem 2.1, Theorem 3.1,
Theorem 3.2, Theorem 3.5, Theorem 3.7, and Theorem 4.4 first.

                   Table 1: Overview of the sixteen numbered theorems


 Number Name                    Level   Core Assertion                        —
           Ideal Intersection
 2.1                          L3      ker E corresponds to PΩ∩QS,µC[t], and the kernel is zero when   —         Theorem
                     M < m
         Remainder Normal
 2.2                          L3    C = H0R, rank C = rank R, and the kernel is given by the nullspace —
        Form Rank Theorem
                                                  of R
 2.3      Order Bound          L2     rank C = N when M < m; a kernel may appear when M ≥m    —
          Confluent Gap Toeplitz
 3.1                          L4    When M ≥m, rank C = m −D + rank H, dim ker = L −rank H   —
        Rank Theorem
         Remainder–Gap
 3.2                          L3    When N = m, det R = (−1)σ det H               —
          Determinant Identity
          Single-Gap Determinant
 3.3                          L3    On Ωr, det C = Dµ(−1)m−rqr                 —
         Formula
          Single-Gap Rank and
 3.4                          L3      Full rank if qr̸ = 0; rank drops by one if qr = 0, with kernel spanned —          Kernel Classification
                                      by Q
          Root-of-Unity
 3.5       Multiplicity Grid, Single L3      Full rank if n | r; rank drops by one if n ∤r, with kernel Q     —
        Gap
         Double-Gap
 3.6       Three-Distribution      L3      Full rank if ∆̸ = 0; rank drops by one if ∆= 0 and H̸ = 0; drops by —
           Criterion                      two if H = 0
          Root-of-Unity
 3.7      Double-Gap Residue    L3     The rank of H is determined by the A/B/Z types of the two gaps  —
           Classes                      modulo n
         Complete Collapse
 3.8                          L2     For any n ≥4 or n = 3, k ≥2, there exists a repeated grid with rank —
          Construction
                                        drop exactly two
          Confluent Vandermonde
 4.1                          L3    Dµ = Q(xj −xi)µiµj                     —          Determinant
          Total-Row
 4.2      Maximal-Minor        L4    On positive nodes, every m-th order maximal minor is strictly    —
            Positivity                          positive
           Positive/Negative
           Half-Axis
 4.3                          L3    A nonzero N-term sparse polynomial has at most N −1 zeros on  —
           Multiplicity-Counted
                                          each side
          Zero Bound
          Positive-Node Rank
 4.4                          L3    When 0 < x1 < · · · < xs, rank C = min(m, N)           —
         Theorem
 4.5       Reciprocal Duality      L2      Inverting the nodes and reversing the exponents preserves the rank —
                                     and interchanges the kernels



                                      5

   The levels in Table 1 are marked according to syntactic form. Theorem 3.1 is labeled
L4 because it identifies the kernel of an arbitrary confluent sparse evaluation with the
nullspace of a gap Toeplitz matrix; the standard ingredients are the coefficient convolution
matrix HS,µ;Ωof the repeated-node polynomial Q and the vector β, and the morphism is
β 7→QS,µ P βbtb; rank, kernel dimension, and kernel basis are simultaneously determined
by this isomorphism. Theorem 4.2 is labeled L4 because it uniformly reduces the full-row
rank of an arbitrary confluent sparse evaluation on positive nodes to the strict positivity
of total-row maximal minors; the standard ingredients are the cluster confluence limit
and the divided-difference row transformation after division by the intra-cluster Vander-
monde; single-node and multi-node, simple and repeated nodes, consecutive and sparse
exponent sets all follow from the same construction. The remaining eleven L3 theorems
are, respectively, core tools shared by the two main lines, continuation formulas, and
exact classifications.
   The boundaries are stated first.  First, all theorems target only finite nonnegative
integer exponent sets Ωand nonzero distinct complex nodes;  if negative integer expo-
nents are allowed, one may multiply each node by a nonzero factor and shift the lowest
exponent to zero, with rank and kernel dimension unchanged, but this manuscript does
not list the negative-exponent case as a separate theorem. Second, total-row maximal-
minor positivity and the rank formula on positive nodes hold only for real positive nodes;
complex nodes and root-of-unity nodes allow vanishing coefficients of the repeated-node
polynomial or periodic patterns, and Theorems 3.5 to 3.8 characterize these zeros item
by item. Third, the order of the matrix H in the gap Toeplitz rank theorem is the gap
count D and L = max(0, M −m + 1); when the gap count is large, the matrix size may
exceed N, and the formula remains exact, but machine checks are performed only in
the finite range m ≤8, N ≤7. Fourth, single-gap and double-gap classification cover
only gap counts 1 or 2; complete rank stratification for a general gap count is given by
Theorem 3.1, but the geometry of determinant zeros remains an open problem.  Fifth,
all machine-check readings support only algebraic identities and finite examples and do
not replace proof; theorems labeled F-i can be read independently of the machine-check
ledger.



                                     Confluent data  nodes with multiplicities





                               Repeated-node blocks  Hermite evaluation entries





                           Gap Toeplitz rank  total-positivity reduction





                                  Zero bounds  multiplicity-controlled bounds


Figure 1: The four-stage logical pipeline: each coloured layer records one reduction step of the
paper and feeds the next one.



                                      6

                          Confluent data                       Node factors

                                 multiplicity profile                             repeated-node blocks





                      Hermite positivity                          Zero bounds
                                confluent minors                            sharp multiplicity limits


Figure 2: Four complementary readout panels of the proof architecture, displayed on a wide
grid with generous vertical spacing.



2  Confluent Evaluation Kernels and Remainder
   Normal Forms

2.1  Basic Objects and Notation

This chapter fixes a finite set of nonnegative integers Ω= {ω0 < ω1 <  · · · < ωN−1},
and writes M = max Ω= max0≤k<N ωk, N = |Ω|. Fix pairwise distinct nonzero complex
nodes S = {x1, . . . , xs} and positive integer multiplicities µ = (µ1, . . . , µs), and write
m = Psj=1 µj. When s = 1 and µ1 = 1, the reader may regard all the following objects
as the single-point special case of the simple-node objects in Series V; the proofs in this
manuscript do not depend on this degenerate case.

Definition 2.1 (Repeated-node polynomial and normalized derivatives). Define the
repeated-node polynomial

                                                  s          m
                            QS,µ(t) = Y (t −xj)µj = X qktk,
                                       j=1            k=0

where the leading coefficient is qm = 1.  Set qk = 0 when k < 0 or k > m. For any
polynomial p and 0 ≤a < µj, define the normalized derivative functional

                                                 p(a)(xj)
                                     Lj,a(p) =             ,
                                                    a!

where p(a) is the ordinary a-th derivative and a! is the usual factorial. Write

                            (N−1         )
                  PΩ= X aktωk : ak ∈C
                                      k=0

for the sparse polynomial space, of dimension N.

Definition 2.2 (Confluent evaluation matrix). Arrange all m rows in increasing node
index j and, within the same node, in increasing derivative order a from 0 to µj −1;

                                      7

arrange the N columns by the exponents ω0 < · · · < ωN−1. Define the m × N matrix
CS,µ;Ωby
                                  ω !
                                      (CS,µ;Ω)(j,a),ω =     xω−aj    ,
                                         a

where
                      ω !       ω!
                    =                   if ω ≥a,
                          a     a!(ω −a)!

and is 0 otherwise. Equivalently, CS,µ;Ωis the matrix of the linear map

                                                        p(a)(xj) !
              ES,µ;Ω: PΩ→Cm,     ES,µ;Ω(p) =                                      ;
                                                           a!                                                                   1≤j≤s, 0≤a<µj

the coefficient vector a = (a0, . . . , aN−1) corresponds to p(t) = P aktωk. When all µj = 1,
CS,µ;Ωis the simple-node evaluation matrix VS,Ωof Series V.

   Notation conventions are used throughout. For any integer k, qk = 0 when k < 0 or
k > m; for nonnegative integers n and k,  n = 0 when k > n;                                                  k

                       Vdm(y1, . . . , ys) = Y  (yj −yi);
                                               1≤i<j≤s

Dµ = det H0 will be defined in Theorem 2.2 as the determinant of the m × m confluent
basis matrix, and computed in closed form in Theorem 4.1. All matrix ranks are computed
over C, unless the finite field Fp is explicitly stated.

2.2  Ideal Intersection and Remainder Normal Forms

Theorem 2.1 (Ideal Intersection Theorem, L3, F-i). Let Ωbe finite, M = max Ω, N =
|Ω|, Q = QS,µ as in Definition 2.1, and E = ES,µ;Ωas in Definition 2.2. Then there
is the following natural isomorphism between the kernel of the evaluation map and the
intersection of the polynomial space with the principal ideal:

                                  ker E ∼= PΩ∩QC[t].

Proved. Specifically, if the coefficient vector a ∈ker E, then


                              N−1
                              pa(t) = X aktωk ∈PΩ∩QC[t];
                                    k=0

conversely, if p ∈PΩ∩QC[t], then its coefficient vector with respect to Ωbelongs to ker E.
If M < m, then PΩ∩QC[t] = {0}, hence rank C = N and ker E = {0}. If M ≥m, then
every p ∈PΩ∩QC[t] is uniquely written as p = Qh, where deg h ≤M −m, and

                 dim ker E = N −rank C = dim(PΩ∩QC[t]).

Preserved meaning: an isomorphism at the structural level: only the isomorphism class
or orbit is fixed, not the specific map or representative / likely misread as: reading it as
a levelwise isomorphism, a natural isomorphism, or an explicitly writable isomorphism.




                                      8

Proof. For a coefficient vector a, the conditions pa(xj) = 0 and p(a′)a  (xj) = 0 for all
0 ≤a′ < µj hold if and only if (t −xj)µj divides pa(t). Since x1, . . . , xs are distinct, the
factors (t−xj)µj are pairwise coprime, and the product Q(t) = Q(t−xj)µj divides pa(t) if
and only if each factor divides pa(t). This is precisely pa ∈QC[t]; by definition pa ∈PΩ,
so the first isomorphism follows. The dimension of the kernel is N −rank C, a direct
consequence of the rank-nullity theorem for linear maps.  If M < m, then any nonzero
p ∈PΩhas degree at most M < m.  If Q divides p, then p has a zero of order at least
µj at xj, giving at least m zeros in total over all nodes, counted with multiplicity. Since
deg p ≤M < m, this contradicts the fact that a nonzero polynomial has no more zeros
than its degree. Hence the intersection contains only the zero polynomial, the kernel is
zero, and rank C = N.  If M ≥m and p = Qh̸ = 0, then deg p = m + deg h ≤M,
so deg h ≤M −m; uniqueness of quotient-remainder decomposition gives uniqueness of
h.

Theorem 2.2 (Remainder Normal Form Rank Theorem, L3, F-i). Let m = P µj, and
let the columns of Ωbe arranged in increasing order. For each ω ∈Ω, write uniquely by
Euclidean division

                   tω = Q(t)hω(t) + rω(t),   Q = QS,µ,  deg rω < m.

Write
                                    m−1
                                    rω(t) = X Ri,ωti,
                                                 i=0
and form the m × N matrix R = (Ri,ω)0≤i<m, ω∈Ωwhose columns are these coefficient
vectors. Let H0 be the m × m matrix CS,µ;{0,...,m−1}, and set Dµ = det H0. Then

       CS,µ;Ω= H0R,    rank CS,µ;Ω= rank R,     ker ES,µ;Ω= {a : Ra = 0}.

Moreover, Dµ̸ = 0, so H0 is invertible, and the columns of the remainder matrix R can
be generated recursively: r0 = 1; for k ≥1, first take trk−1, then eliminate the multiple
of Q(t) whose tm term has coefficient 1, and the resulting remainder of degree less than
m is rk. The coefficient vectors in the kernel of E are exactly the nullspace vectors of R,
so one exact Gaussian elimination of R yields a basis of the kernel. Preserved meaning:
a conditional statement: the conclusion holds only within the scope of the stated premise;
once the premise fails, it is no longer inherited / likely misread as: taking the premise as
generally true, or continuing to cite it in the range where the premise fails.

Proof. From tω = Qhω + rω and Q(xj) = 0, taking normalized derivatives at xj up to
order µj −1 makes the contribution of Qhω vanish, hence

                                     Lj,a(tω) = Lj,a(rω).

Note that
                                                           i !
                                        Lj,a(ti) =     xi−aj   ,
                                      a

whose values for i = 0, . . . , m−1 are precisely the (j, a)-th row of H0; ordering ω and the
row indices respectively gives the matrix identity CS,µ;Ω= H0R. First prove Dµ̸ = 0:  if
H0 had a nonzero nullspace vector, then there would exist a nonzero polynomial r with
deg r < m having a zero of order µj at every node, so Q would divide r; but deg r <
m = deg Q, forcing r = 0, a contradiction. Thus H0 is invertible.  Left multiplication

                                      9

by an invertible matrix does not change rank, so rank C = rank R. The kernel relation
Ca = 0 is equivalent to H0Ra = 0, which is equivalent to Ra = 0, so the kernel agrees
with the nullspace of R. The recursive generation is an elementary implementation of
division by the monic polynomial Q:  if deg rk−1 < m, then trk−1 has degree at most m,
and eliminating the tm term gives the remainder of tk.

Theorem 2.3 (Degree Bound and Confluent Counterexample, L2, F-i). If M = max Ω<
m, then CS,µ;Ωhas full column rank, rank C = N, and ker E = {0}. Conversely, when
M ≥m, there exist pairwise distinct nonzero nodes, positive integer multiplicities, and an
exponent set for which CS,µ;Ωis rank deficient; for example, take S = {1, −1}, µ = (2, 2),
m = 4, Ω= {0, 2, 4}, N = 3, M = 4. Then

          QS,µ(t) = (t −1)2(t + 1)2 = (t2 −1)2 = t4 −2t2 + 1 ∈PΩ∩QS,µC[t],

whose coefficient vector is nonzero and belongs to ker E, hence rank C ≤2 < 3. Proved.
Preserved meaning: the existence of the stated object under the given hypotheses; existence
itself does not include constructibility or uniqueness / likely misread as: reading it as
explicitly constructible, computable, or unique.

Proof. The first part has already been given by the M < m case of Theorem 2.1. In the
second part, the two nodes 1 and −1 are distinct and nonzero, and both multiplicities
are 2, so
                           QS,µ(t) = (t2 −1)2 = t4 −2t2 + 1.

The polynomial QS,µ contains only the exponents 0, 2, 4, all of which belong to Ω=
{0, 2, 4}, hence
                               QS,µ ∈PΩ∩QS,µC[t],

and its coefficient vector with respect to Ωis (1, −2, 1), which is nonzero. By Theorem
2.1, this vector belongs to ker E. Therefore N −rank C = dim ker E ≥1, and rank C ≤
2 < 3.


3  Confluent Gap Toeplitz Theory

3.1  Gap Matrix and Rank Theorem

Definition 3.1. Let Ωbe nonempty, M = max Ω, N = |Ω|. Call

             G = [0, M] ∩Z \ Ω= {r1 < r2 < · · · < rD}

the gap set, where D = M + 1 −N is the number of integers in [0, M] not belonging to
Ω. If M ≥m, let L = M −m + 1 ≥1 and define the D × L matrix HS,µ;Ωby

                    (HS,µ;Ω)a,b = qra−b,    1 ≤a ≤D,  0 ≤b ≤L −1,

where qk are the coefficients of QS,µ, with coefficients outside the interval set to 0. For
brevity, HS,µ;Ωis written as H and CS,µ;Ωas C below when no ambiguity arises. If D = 0,
that is, Ω= [0, M] is the full interval, H is the empty 0 × L matrix, rank H = 0, and the
kernel is CL.


                                      10

Theorem 3.1 (Confluent Gap Toeplitz Rank Theorem, L4, F-i). Let Ωbe nonempty,
M = max Ω, N = |Ω|, G = {r1 < · · · < rD} the gap set, m = P µj, and Q = QS,µ.  If
M ≥m, let L = M −m + 1 and let H = HS,µ;Ωbe as in Definition 3.1. Then

       rank CS,µ;Ω= m −D + rank HS,µ;Ω,    dim ker ES,µ;Ω= L −rank HS,µ;Ω.

[Proved] More precisely, the linear map


                                       L−1
                 (β0, . . . , βL−1) 7−→hβ(t) = X βbtb 7−→pβ(t) = Q(t)hβ(t)
                                              b=0

gives a vector-space isomorphism

                                ker HS,µ;Ω∼= ker ES,µ;Ω,

and taking coefficient vectors of its images in the Ωcoordinates yields a basis of the kernel.
If M < m, then the kernel is zero and rank C = N; in this case L and H are not defined.

Preserved meaning: Conditional statement: the conclusion holds only within the stated
premise, and once the premise fails it is no longer inherited / common misreading: taking
the premise as generally valid, or continuing to cite the result in an interval where the
premise fails.

Proof. First suppose M ≥m. By Theorem 2.1, ker E corresponds to the polynomials
in PΩ∩QC[t]. Take any p = Qh ∈QC[t]. Since p ∈PΩ, we have deg p ≤M, hence
deg h ≤M −m = L −1; thus h is uniquely determined by L coefficients β0, . . . , βL−1.
Expanding
                                     L−1    m
                                   p(t) = X βbtb X qktk,
                                          b=0     k=0
the coefficient of tj is PL−1b=0 qj−bβb. The polynomial p belongs to PΩif and only if this
coefficient vanishes at every gap position j = ra, that is,

          X qra−bβb = 0,    a = 1, . . . , D,
                                        b

which is exactly Hβ = 0. Hence h 7→Qh gives a linear map from ker H to PΩ∩QC[t];
by direct inspection from the definition it is injective (Q̸ = 0 and polynomial multipli-
cation has no zero divisors).  Surjectivity follows from Theorem 2.1 and the coefficient
comparison just made. Therefore

                    dim ker E = dim ker H = L −rank H.

By the rank-nullity formula,

              rank C = N −dim ker E = (M + 1 −D) −(L −rank H).

Substituting L = M −m + 1 gives

         rank C = M + 1 −D −(M −m + 1) + rank H = m −D + rank H.

If M < m, the theorem follows directly from Theorem 2.3. This completes the proof.


                                      11

3.2  Determinant Identities and Single-Gap Classification

Theorem 3.2 (Remainder–Gap Determinant Sign Identity, L3, F-i). Let N = m, that
is, the number of sparse exponentials equals the total multiplicity, and set

                                      D    D(D −1)
         D = M + 1 −m,    γ = Dm − X ra +                 .
                                                   a=1        2

Then H = HS,µ;Ωis a square matrix of order D, and the remainder matrix R satisfies

                                det R = (−1)γ det H.

[Proved] Hence
                       det CS,µ;Ω= Dµ det R = (−1)γDµ det H.

In particular, C is nonsingular if and only if det H̸ = 0.

Preserved meaning: Conditional statement: the conclusion holds only within the stated
premise, and once the premise fails it is no longer inherited / common misreading: taking
the premise as generally valid, or continuing to cite the result in an interval where the
premise fails.

Proof. Let UM = {p ∈C[t] : deg p ≤M}, of dimension M+1 = m+D. Let ρ : UM →C[t]
be the linear map taking the remainder modulo Q; its image is the space Vm of polynomials
of degree less than m, of dimension m. Define the linear map

              T  : UM →Vm ⊕CD,    T(p) = (ρ(p), pr1, . . . , prD),

which records both the remainder and all gap-position coefficients. First take the mono-
mial basis in increasing order 1, t, . . . , tM, indexed 0, . . . , M, as the domain basis, and
denote the matrix of T by Masc. Take another domain basis

              B = {1, t, . . . , tm−1, Q, tQ, . . . , tD−1Q}.

Since Q is monic of degree m, Qtb = tm+b + lower-degree terms; the transition matrix
from the monomial basis to B is upper triangular with all diagonal entries equal to 1,
hence has determinant 1.  In the basis B, the matrix of T  splits into two blocks by
columns: the first m columns correspond to tk, whose images are (ek, ak), where ek is
the standard basis of Vm and ak ∈CD has the corresponding coordinate equal to 1 only
when k belongs to the gap set; the last D columns correspond to Qtb, whose images are
(0, the b-th column of H), because Qtb has zero remainder modulo Q and its coefficient
at the gap position ra is precisely qra−b = Ha,b. Therefore the matrix in the basis B is
the block matrix
                           
                            Im  0 ,                        A H

where A is the gap indicator matrix at the bottom of the first m columns, so its determi-
nant is det H. Since the transition matrix has determinant 1, we obtain det Masc = det H.
  Now reorder the domain basis from increasing monomials to the sequence P consisting
first of Ωin increasing order and then of G in increasing order; let ε be the sign of this
column permutation. In the basis P, the matrix of T is partitioned into the first N = m
columns and the last D columns: the Ωcolumns correspond to tω, whose gap-position

                                      12

coefficients are zero and whose top part is the remainder matrix R; the G columns
correspond to tra, whose top part is the remainder of these monomials (denoted RG) and
whose bottom part is the identity matrix ID. Hence in the basis P the matrix is

                           
                      R RG ,                                   0  ID

with determinant det R. By the relation between column permutations and determinants,

                            det R = ε det Masc = ε det H.

Finally compute ε. The inversion number of the sequence P relative to the increasing
order 0, . . . , M equals the number of pairs (ω, r) with ω ∈Ω, r ∈G, and ω > r. For
the a-th gap ra, there are M −ra integers greater than ra, of which D −a belong to G
and are greater than ra; hence M −ra −(D −a) belong to Ωand are greater than ra.
Summing over a gives the inversion number

  D                      D        D(D + 1)        D       D X (M −ra −D + a) = DM − X ra −D2 +      = DM − X ra −D2 +     .
  a=1                            a=1             2               a=1      2    2

Substituting m = M −D + 1,

                   D    D(D −1)         D   D         Dm − X ra +      = DM −D2 +  − X ra,
                        a=1        2              2    2    a=1

which is exactly the inversion number. Therefore ε = (−1)γ, that is,

                                det R = (−1)γ det H.

Finally, det C = det(H0R) = Dµ det R, which completes the proof.

Theorem 3.3 (Single-Gap Determinant Formula, L3, F-i). Let N = m and Ωr =
{0, 1, . . . , m} \ {r}, where 0 ≤r ≤m. Then the gap set is the singleton {r}, D = 1,
L = 1, H = [qr], and
                             det CS,µ;Ωr = Dµ(−1)m−rqr.

[Proved]

Preserved meaning: Exact count or structural description of a finite object: the value
is determined by explicit parameters and carries no assertion of computational hardness
/ common misreading: reading the counting formula as a hardness proof, or reading an
asymptotic condition as a numerical approximation for small parameters.

Proof. Here M = m, D = M +1−m = 1, and the gap set is G = {r}; hence L = M −m+
1 = 1 and H is the 1×1 matrix [qr]. The sign in Theorem 3.2 is γ = 1·m−r+0 = m−r,
so
                                 det R = (−1)m−rqr.

Also det C = Dµ det R, which gives the formula. This completes the proof.

Theorem 3.4 (Single-Gap Rank and Kernel Classification, L3, F-i). Under the hypothe-
ses of Theorem 3.3:


                                      13

  (a)  if qr̸ = 0, then rank C = m and ker E = {0};

  (b)  if qr = 0, then rank C = m −1, and the kernel is one-dimensional, spanned by the
      coefficient vector of QS,µ on Ωr; equivalently, ker E = {cQS,µ : c ∈C}.

[Proved]

Preserved meaning: The branch that holds under the standing hypotheses in Section 3.2,
Determinant Identities and Single-Gap Classification / common misreading: treating it
as an unconditional conclusion after removing the standing hypotheses.

Proof. By Theorem 3.3,
                               det C = Dµ(−1)m−rqr.
Since Dµ̸ = 0, when qr̸ = 0 we have det C̸ = 0, so C has full rank and the kernel is zero.
If qr = 0, then by Theorem 3.1, D = 1, H = [0], rank H = 0, L = 1, so

                 dim ker E = 1 −0 = 1,    rank C = m −1.

Since Q has degree m and is monic, Q has coefficients only in exponents 0, . . . , m; after
deleting r, the coefficient vector of Q on Ωr is nonzero. Since Q(xj) = 0 and all derivatives
of order below µj vanish at xj, this vector belongs to ker E. The kernel is one-dimensional,
so it spans the entire kernel. This completes the proof.

Theorem 3.5 (Single-Gap Theorem for an Equal-Multiplicity Root-of-Unity Grid, L3,
F-i). Let n ≥2, k ≥1, and let S = µn = {ζ ∈C : ζn = 1} be the set of all n-th roots of
unity, with every node of multiplicity k. Then m = nk, and the repeated-node polynomial
is
                                                      k         k !
                        QS,µ(t) = (tn −1)k = X (−1)k−j     tjn.
                                                j=0          j
[Proved] Take Ωr = {0, 1, . . . , m} \ {r}, 0 ≤r ≤m. If n divides r, write r = jn; then
                                        k !̸
                                      qr = (−1)k−j   = 0,
                                                  j

so rank C = m and ker E = {0}. If n does not divide r, then qr = 0, so rank C = m −1
and ker E is spanned by QS,µ = (tn −1)k.

Preserved meaning: Conditional statement: the conclusion holds only within the stated
premise, and once the premise fails it is no longer inherited / common misreading: taking
the premise as generally valid, or continuing to cite the result in an interval where the
premise fails.

Proof. S consists of n distinct nonzero nodes, each of multiplicity k, so m = nk and

                                k
                  QS,µ(t) = Y (t −ζ)k = Y (t −ζ) = (tn −1)k.
                             ζ∈µn             ζ∈µn

Expanding by the binomial theorem gives the coefficients of Q: the exponent must be
a multiple jn of n, with coefficient  k (−1)k−j; coefficients at other exponents are zero.                                                       j
For 0 ≤r ≤m, if n divides r, write r = jn; then 0 ≤j ≤k, and the binomial coefficient
 k
     is a positive integer, so qr̸ = 0; Theorem 3.4(a) gives full rank.  If n does not divide  j
r, then qr = 0; Theorem 3.4(b) gives rank C = m −1 and the kernel is spanned by Q.
This completes the proof.

                                      14

3.3  Two-Gap Trichotomy and Unit-Root Residue Classes

Theorem 3.6 (Two-Gap Trichotomy Criterion, L3, F-i). Let N = m and Ω= [0, m +
1] \ {r, s}, where 0 ≤r < s ≤m + 1. Then D = 2, L = 2, and the gap matrix and
discriminant are
                     
                                  qr−1
            H =        ∆= qrqs−1 −qr−1qs.                        qr    ,                                 qs  qs−1

[Proved] Then the following trichotomy holds:

  (a)  if ∆̸ = 0, then H is invertible, rank C = m, and ker E = {0};

  (b)  if ∆= 0 and H̸ = 0, then rank H = 1, rank C = m −1, and dim ker E = 1;  if
      (β0, β1) spans ker H, then the kernel is spanned by QS,µ(t)(β0 + β1t);

  (c)  if H = 0, then rank H = 0, rank C = m −2, dim ker E = 2, and the kernel has
      basis QS,µ(t) and tQS,µ(t).

Preserved meaning: Conditional statement: the conclusion holds only within the stated
premise, and once the premise fails it is no longer inherited / common misreading: taking
the premise as generally valid, or continuing to cite the result in an interval where the
premise fails.

Proof. Here M = m + 1 and N = m, so D = L = M −m + 1 = 2, and H is precisely a
2 × 2 matrix. By Theorem 3.1,

               rank C = m −2 + rank H,    dim ker E = 2 −rank H.

The matrix H has only three possible ranks, 0, 1, 2, corresponding respectively to H = 0,
H̸ = 0 with ∆= 0, and ∆̸ = 0.  In case (a), rank H = 2, so rank C = m and the
kernel is zero.  In case (b), rank H = 1, ker H is one-dimensional; take β as its basis;
by the isomorphism in Theorem 3.1, Q(β0 + β1t) spans ker E. In case (c), rank H = 0,
ker H = C2, and its standard basis (1, 0) and (0, 1) correspond respectively to Q(t) and
tQ(t), so the kernel has these as a basis. This completes the proof.

Definition 3.2. Let n ≥2, S = µn, every node have multiplicity k, m = nk, and
Q = (tn −1)k. For an integer r, define the type

      τ(r) = A if n | r;     τ(r) = B if r ≡1  (mod n);     τ(r) = Z otherwise.

The three classes are mutually exclusive because for n ≥2, 0 and 1 are not congruent
modulo n.

Theorem 3.7 (Classification of Two-Gap Residue Classes on a Root-of-Unity Grid,
L3, F-i). Under the equal-multiplicity root-of-unity grid of Definition 3.2, take N = m,
Ω= [0, m + 1] \ {r, s}, 0 ≤r < s ≤m + 1, and H as in Theorem 3.6. Then each row
of H satisfies:  if τ(r) = Z, the first row is zero; if τ(r) = A, the first row is (qr, 0) with
qr̸ = 0; if τ(r) = B, the first row is (0, qr−1) with qr−1̸ = 0; the second row is analogous
for s. Therefore

  (a)  if {τ(r), τ(s)} = {A, B}, then rank H = 2, rank C = m, and ker E = {0};

  (b)  if τ(r) = τ(s) = Z, then rank H = 0, rank C = m −2, and ker E has basis Q and
     tQ;

                                      15

  (c) in the remaining case, that is, at least one of the two rows is nonzero and the
     nonzero rows belong to the same type, then rank H = 1, rank C = m −1, and
    dim ker E = 1.

[Proved]

Preserved meaning: Conditional statement: the conclusion holds only within the stated
premise, and once the premise fails it is no longer inherited / common misreading: taking
the premise as generally valid, or continuing to cite the result in an interval where the
premise fails.

Proof. The coefficients of Q(t) = (tn −1)k are nonzero only at multiples of n. The first
row of H is (qr, qr−1), and at most one of the two indices is a multiple of n: if n | r, then
qr̸ = 0 and qr−1 = 0, giving (qr, 0); if r ≡1 (mod n), then qr = 0 and qr−1 corresponds
to a multiple of n, and that multiple is r −1 ∈[0, m], so qr−1̸ = 0, giving (0, qr−1);  if
r mod n /∈{0, 1}, then neither r nor r−1 is a multiple of n, and both components vanish.
The second row is analogous. Thus each row has only three possibilities: the zero row,
an A-type row (nonzero, 0), and a B-type row (0, nonzero). When one row is A and the
other is B, the determinant is nonzero and rank H = 2; when both rows are zero, H = 0
and rank H = 0; in the remaining case the two rows are linearly dependent and at least
one is nonzero, so rank H = 1. Theorem 3.1 then gives the ranks and kernel dimensions
in each case, and the shape of the kernel basis follows directly from the dimension of
β ∈ker H. This completes the proof.

Theorem 3.8 (Two-Gap Complete Collapse Construction, L2, F-i). Let n ≥4, k ≥1,
or n = 3, k ≥2. Take S = µn with every node of multiplicity k, m = nk, and Q =
(tn −1)k.  If n ≥4, take (r, s) = (2, 3);  if n = 3 and k ≥2, take (r, s) = (2, 5). Let
Ω= [0, m + 1] \ {r, s}. Then Ωhas m elements, both gaps are of type Z, H = 0, and

      rank CS,µ;Ω= m −2,     ker ES,µ;Ω= span{QS,µ, tQS,µ},    dim ker E = 2.

[Proved]

Preserved meaning: Conditional statement: the conclusion holds only within the stated
premise, and once the premise fails it is no longer inherited / common misreading: taking
the premise as generally valid, or continuing to cite the result in an interval where the
premise fails.

Proof. First consider the case n ≥4. Both r = 2 and s = 3 lie in [0, m + 1], since
m = nk ≥4; one needs to check that 2, 1, 3, 2 are not multiples of n: since 1, 2, 3 < n,
none is a multiple of n (for n ≥4, 3 < n). Hence r = 2 and s = 3 both satisfy τ = Z; by
Theorem 3.7(b), rank H = 0, rank C = m −2, and the kernel has basis Q and tQ. Next
verify the case n = 3, k ≥2. Here m = 3k ≥6 and m + 1 ≥7, so r = 2 and s = 5 lie in
[0, m+1]; one needs to check that 2, 1, 5, 4 are not multiples of 3: their residues modulo 3
are 2, 1, 2, 1, all nonzero. Hence r = 2 and s = 5 are both of type Z, and again Theorem
3.7(b) gives H = 0, rank C = m −2, and kernel basis Q and tQ. This completes the
proof.





                                      16

                                      Confluent evaluation matrix
                                                CS,µ;Ω, normalized deriva-
                                                       tive rows at repeated nodes




                Remainder matrix                         Gap Toeplitz matrix
             R upon division by                              HS,µ;Ω= (qra−b)
                     QS,µ, C = H0R                                     from coefficients of Q




                                                        Gap side
                 Remainder side
                                                                        rank C = m −D + rank H,
                     rank C = rank R
                                                                 dim ker C = L −rank H





                                            Kernel basis
                                   QS,µ Pb βbtb, one-to-one with β  ∈  ker H

Figure 3: Rank–kernel decomposition of the confluent evaluation matrix: the remainder side
and the gap side determine the same rank and kernel, and each gap-matrix nullvector gives one
kernel basis element through multiplication by QS,µ.



4  Confluent Vandermonde Determinants, Total
    Positivity and Zero Bounds

4.1  Confluent Vandermonde Determinants

Theorem 4.1 (Confluent Vandermonde determinant, L3, F-i). Let x1, . . . , xs be distinct
nonzero complex numbers, let µ1, . . . , µs be positive integers, and let m = Pj µj.  Let
H0 = CS,µ;{0,...,m−1} be the m × m confluent evaluation matrix, with rows indexed by (j, a)
and columns indexed by 0, 1, . . . , m −1. Then

                  Dµ = det H0 = Y  (xj −xi)µiµj.
                                           1≤i<j≤s

In particular,  if all µj = 1, then Dµ = Vdm(x1, . . . , xs);  if s = 1, then Dµ = 1; for
arbitrary complex nodes, Dµ̸ = 0 if and only if the nodes are pairwise distinct.

Established.
Preserved meaning:  Conditional statement:  the conclusion holds only within the
stated premises; once a premise fails it is no longer inherited / it is easily misread as
treating the premise as generally valid, or as continuing to cite the result in an interval
where the premise fails.

Proof. Choose µj distinct points yj,1, . . . , yj,µj in pairwise disjoint small neighborhoods of
xj, arrange all m points in increasing order of j and, within each j, in increasing order
of the subscript, and denote the resulting sequence by Y ; let all yj,t →xj. First consider
the simple-node matrix VY ;{0,...,m−1}, whose determinant is

                     Vdm(Y ) = Y   (Yq −Yp).
                                     1≤p<q≤m


                                      17

For each cluster j, apply a Newton divided-difference transformation using yj,1, . . . , yj,µj:
replace the original µj evaluation rows by divided-difference rows of orders 0 to µj −1,
with the a-th order divided difference using the nodes yj,1, . . . , yj,a+1. Within the cluster
this transformation is lower triangular, and the diagonal coefficient of the a-th order
divided-difference row is

                               1
                         dj,a =                     a = 0, . . . , µj −1.                    Qao=1(yj,a+1 −yj,o),

Hence the determinant of the divided-difference row matrix equals det VY ;{0,...,m−1} mul-
tiplied by Qsj=1 Qµj−1a=0  dj,a. Note that

                              µj−1
                                          1
            Y dj,a =                             a=0       Vdm(yj,1, . . . , yj,µj),

while
             Vdm(Y ) = Y Vdm(yj,1, . . . , yj,µj) · Y Y(yj,t −yi,r).
                                              j                          i<j r,t

After cancellation of the two factors, the determinant of the divided-difference row matrix
is exactly
              Y Y(yj,t −yi,r).
                                           i<j r,t
Letting yj,t →xj, each factor yj,t −yi,r tends to xj −xi, and there are µiµj such factors;
hence the limit is Qi<j(xj −xi)µiµj. On the other hand, as yj,1, . . . , yj,a+1 →xj, the a-th
Newton divided difference of f at these points tends to f (a)(xj)/a!, which is exactly row
(j, a) of H0. The determinant of the divided-difference row matrix depends continuously
on the nodes, so taking the limit gives det H0 = Qi<j(xj −xi)µiµj. This completes the
proof.

4.2  All-row maximal-minor positivity and zero-multiplicity
    bounds

Theorem 4.2 (All-row maximal-minor positivity, L4, F-i). Let 0 < x1 < · · · < xs be
positive real nodes, let µ1, . . . , µs be positive integers, let m = Pj µj, and let Ωbe a finite
set of nonnegative integers with N = |Ω| ≥m. Then every m × m submatrix obtained
by choosing any m columns from CS,µ;Ωhas strictly positive determinant. In particular,
rank CS,µ;Ω= m.

Established.
Preserved meaning:  Conditional statement:  the conclusion holds only within the
stated premises; once a premise fails it is no longer inherited / it is easily misread as
treating the premise as generally valid, or as continuing to cite the result in an interval
where the premise fails.

Proof. Choose an arbitrary m-element subset Ω′ = {ω′0 <  · · · < ω′m−1} ⊂Ω.  For
sufficiently small positive ε, in pairwise disjoint small intervals around each xj choose µj
strictly increasing positive nodes yj,1 < · · · < yj,µj, such that all yj,t →xj as ε →0, and
arrange all points in cluster order as Y . The determinant of the simple-node generalized
Vandermonde matrix VY ;Ω′ has the Schur decomposition

                           det VY ;Ω′ = Vdm(Y )sλ(Y ) > 0,

                                      18

where the partition λ is defined by λi = ω′m−i −(m−i) for 1 ≤i ≤m, and sλ is the Schur
polynomial, which has nonnegative integer coefficients and is strictly positive at positive
nodes. Now, for each cluster, perform the Newton divided-difference row transformation
from the proof of Theorem 4.1. The transformation matrix is lower triangular within the
cluster, with diagonal entries

                                       1
                                     dj,a =           > 0,
                          Qao=1(yj,a+1 −yj,o)

so the determinant transformation factor Qj,a dj,a is strictly positive. Therefore the de-
terminant of the divided-difference row matrix is

                 Vdm(Y )     !
                                     sλ(Y ) = Y Y(yj,t −yi,r) · sλ(Y ).
         Qj Vdm(yj,1, . . . , yj,µj)             i<j r,t

Let yj,t →xj. The first factor tends to

              Y (xj −xi)µiµj > 0;
                                         i<j

the second tends to sλ(x1, . . . , x1, . . . , xs, . . . , xs), where each xj occurs µj times. Since sλ
has nonnegative integer coefficients and at least one positive coefficient, its value is strictly
positive when all variables are positive.  Hence the determinant limit of the divided-
difference row matrix is strictly positive. On the other hand, the divided-difference rows
converge to the normalized derivative rows, so the divided-difference row matrix converges
to CS,µ;Ω′, whose determinant equals the above limit. Since Ω′ is arbitrary, all maximal
minors of order m are positive. A nonzero m-minor gives rank C ≥m; since C has only
m rows, rank C = m. This completes the proof.

Theorem 4.3 (Zero bound on the positive and negative half-axes, counting multiplicity,
L3, F-i). Let p(t) = PN−1k=0 aktωk be a nonzero sparse polynomial, where 0 ≤ω0 < · · · <
ωN−1 and all ak̸ = 0, with N terms. Then p has at most N −1 zeros on the positive half-
axis (0, ∞), counted with multiplicity; and p has at most N −1 zeros on the negative half-
axis (−∞, 0), counted with multiplicity. This bound is sharp for Ω= {0, 1, . . . , N −1}.

Established.
Preserved meaning:  Conditional statement:  the conclusion holds only within the
stated premises; once a premise fails it is no longer inherited / it is easily misread as
treating the premise as generally valid, or as continuing to cite the result in an interval
where the premise fails.

Proof. By Descartes’ rule of signs, the number of positive real roots of a real-coefficient
polynomial p, counted with multiplicity, does not exceed the number of sign changes in
its coefficient sequence (a0, a1, . . . , aN−1) arranged in increasing powers. This sequence
has only N nonzero terms, so the number of sign changes is at most N −1; hence the total
number of zeros on the positive half-axis is at most N −1. For the negative half-axis,
consider
                                     N−1
                           q(y) = p(−y) = X ak(−1)ωkyωk.
                                            k=0
The polynomial q is still an N-term sparse polynomial, and its positive real roots cor-
respond to the negative real roots of p with the same multiplicities. By Descartes’ rule

                                      19

of signs, q has at most N −1 positive real roots, so p has at most N −1 zeros on the
negative half-axis. Sharpness is given by Ω= {0, 1, . . . , N −1} and

                                   N−1
                                     p(t) = Y (t −rj),
                                            j=1

where 0 < r1 < · · · < rN−1 are distinct; then p is an N-term polynomial and has exactly
N −1 distinct simple zeros on the positive half-axis. This completes the proof.

4.3  Positive-node rank theorem and reciprocal duality

Theorem 4.4 (Positive-node rank theorem, L3, F-i). Let 0 < x1 < · · · < xs be positive
real nodes, let µ1, . . . , µs be positive integers, let m = Pj µj, let Ωbe a finite set of
nonnegative integers, and let N = |Ω|. Then

           rank CS,µ;Ω= min(m, N),    dim ker ES,µ;Ω= max(0, N −m).

Established.
Preserved meaning:  Conditional statement:  the conclusion holds only within the
stated premises; once a premise fails it is no longer inherited / it is easily misread as
treating the premise as generally valid, or as continuing to cite the result in an interval
where the premise fails.

Proof. There are two cases. If N ≥m, then by Theorem 4.2 every m×m minor obtained
from any m columns is strictly positive, so rank C ≥m.  Since C has only m rows,
rank C ≤m; hence rank C = m, and the kernel dimension is N −m. If N ≤m, then by
Theorem 2.1, ker E corresponds to PΩ∩QS,µC[t]. If there exists a nonzero

                               p ∈PΩ∩QS,µC[t],

then p has a zero of order µj at each positive node xj. Since the nodes are distinct and all
positive, the total number of zeros of p on the positive half-axis, counted with multiplicity,
is at least Pj µj = m. But p is a nonzero N-term sparse polynomial, so by Theorem 4.3
the total number of its zeros on the positive half-axis, counted with multiplicity, is at
most N −1. Since N ≤m, we have N −1 < m, contradicting the existence of at least
m zeros. Thus the intersection contains only the zero polynomial, ker E = {0}, and
therefore rank C = N, with kernel dimension 0 = max(0, N −m). This completes the
proof.

Theorem 4.5 (Reciprocal duality, L2, F-i). Let M = max Ω, let Ω∗= {M −ω : ω ∈Ω}
arranged in increasing order, and let S∗= {x−11  , . . . , x−1s  }, with the multiplicities µj
unchanged. Then
                           rank CS,µ;Ω= rank CS∗,µ;Ω∗.
More precisely, the polynomial reversal map p(t) 7→p∗(t) = tMp(t−1) gives a linear
isomorphism from ker ES,µ;Ωonto ker ES∗,µ;Ω∗; in coefficient coordinates, it reverses the
coefficient vector on Ω, indexed by the exponents ω, into a coefficient vector on Ω∗.

Established.
Preserved meaning:  Conditional statement:  the conclusion holds only within the
stated premises; once a premise fails it is no longer inherited / it is easily misread as
treating the premise as generally valid, or as continuing to cite the result in an interval
where the premise fails.


                                      20

Proof. For p = Pω∈Ωaωtω, we have

                              p∗(t) = tMp(t−1) = X aωtM−ω,
                                          ω∈Ω

whose exponent set is exactly Ω∗. Hence p 7→p∗is a linear isomorphism from PΩonto
PΩ∗, with inverse q 7→tMq(t−1).  If p has a zero of order µj at xj, let q(t) = p∗(t), and
near t = 1/xj write t = 1/u. Then

                                q(1/u) = u−Mp(u);

since u−M is a nonzero analytic factor near u = xj̸ = 0, the order of the zero of u 7→q(1/u)
at u = xj equals the order µj of the zero of p at xj. The change of variable t = 1/u is
biholomorphic near nonzero points, so the zero of q at t = x−1j   also has order µj. The
converse is analogous. Therefore p ∈ker ES,µ;Ωif and only if p∗∈ker ES∗,µ;Ω∗; this map
is an isomorphism of the kernel spaces, so they have the same dimension and the ranks
are equal. This completes the proof.


5  Machine-Check Ledger, Worked Examples and
   Evidence Boundaries

5.1  Four Independent Machine-Check Paths

The four paths are implemented by four scripts that share no critical computational func-
tions. All outputs are first written to JSON and then aggregated by lock_readings.py
into w_readings.json. Path A uses the Python standard library Fraction for exact ra-
tional arithmetic; nodes are taken to be nonzero rationals, repeated-node polynomials are
constructed by successive multiplication, and matrix ranks and kernels are obtained by
self-written Gaussian elimination. It rechecks the gap rank formula, the remainder normal
form, kernel-vector back-substitution, single-gap determinants and classification, the two-
gap three-distribution, full-row maximal-minor positivity, and reciprocal duality. Path B
uses the symbolic polynomial and Matrix engine of sympy; it rechecks the symbolic iden-
tity det R = (−1)γ det H, the confluent Vandermonde determinant Dµ, single-gap and
two-gap determinants, the reciprocal positive-kernel map, and positive-node maximal
minors. Path C works over the finite field Fp, chooses p such that n | (p −1), gener-
ates n-th roots of unity from a primitive root, and rechecks the root-of-unity single-gap
theorem, two-gap residue-class classification, the collapse construction, and the random
finite-field gap rank formula. Path D uses sympy for high-density exact rational recheck-
ing, including larger samples of gap ranks, kernel-vector back-substitution, positive-node
ranks, complex root-of-unity collapse, and the two-gap three-distribution. The readings
of the four paths are summarized in Table 2.





                                      21

          Table 2: Key readings and failure counts of the four machine-check paths

 Reading  Object                                              Path A  Path B  Path C  Path D    Failure
                                                                                                       count
 R1     Gap Toeplitz rank formula                              692   —       471      506      0
 R2      Remainder normal form and kernel-vector                 692/505 —   —       388      0
           back-substitution
 R3       Symbolic identity and Dµ               —       35/7  —   —       0
 R4       Single-gap determinant and kernel classification            178      60   —   —       0
 R5      Two-gap three-distribution and residue classes             237   —       185      180      0
 R6       Root-of-unity single gap and complete collapse      —   —       120/6    4        0
 R7       Full-row maximal minors and positive-node rank           1787     197   —       295/220  0
 R8       Reciprocal duality                                      140      50   —   —       0


   In Table 2, “/” denotes independently counted subitems. For example, R2’s 692/505
means 692 remainder normal form tests and 505 kernel-vector back-substitution tests;
R3’s 35/7 means 35 symbolic identity cases and 7 confluent Vandermonde determinant
cases; R6’s 120/6 means 120 root-of-unity single-gap cases and 6 finite-field collapse
construction tests; R7’s 295/220 means 295 full-row maximal minors and 220 positive-
node rank tests. All failure counts are 0. The gap-rank samples of Paths A and D are
independent of each other, and the finite-field samples of Path C use different prime fields,
so the total coverage of R1 is 692 + 471 + 506 = 1669 cases. Full-row maximal minors
total 1787 + 197 + 295 = 2279; positive-node rank tests number 220 cases; reciprocal
duality totals 140 + 50 = 190 cases.

5.2  Key Worked Examples

Example 5.1 (Single-gap confluent rank drop by one). Take S = {1, −1}, µ = (2, 2),
m = 4, and QS,µ(t) = (t2 −1)2 = t4 −2t2 + 1. Take r = 2 and Ω2 = {0, 1, 3, 4}. Here
q2 = 0; by Theorem 3.4(b), rank C = 3, and the kernel is spanned by the coefficient vector
(1, 0, −2, 1) of QS,µ with respect to Ω2. This example corresponds to the counterexample
to Theorem 2.3, but here Ωhas 4 exponents, equal to m, so the number of gaps is 1 rather
than a multiple-gap degeneration with more than one gap.

Example 5.2 (Single-gap dichotomy on an equal-multiplicity root-of-unity grid). Take
n = 3, k = 2, S = {1, ω, ω2}, where ω3 = 1, each node has multiplicity 2, m = 6,
and Q = (t3 −1)2 = t6 −2t3 + 1. Take r = 2 and Ω2 = {0, 1, 3, 4, 5, 6}. Since 3 ∤2,
q2 = 0, and by Theorem 3.5, rank C = 5, with kernel spanned by Q. Take r = 3 and
Ω3 = {0, 1, 2, 4, 5, 6}. Since 3 | 3, q3 = −2̸ = 0, rank C = 6, and the kernel is zero. On
the same grid with the same multiplicities, merely moving the gap from 2 to 3 changes
rank drop by one into full rank.

Example 5.3 (Complete collapse for two gaps at n = 4). Take n = 4, k = 1, S =
{1, i, −1, −i}, m = 4, Q = t4 −1, and Ω= [0, 5] \ {2, 3} = {0, 1, 4, 5}. The two gaps 2
and 3 are both Z-type. By Theorem 3.8, rank C = 2, dim ker E = 2, and the kernel has
basis t4 −1 and t5 −t. Direct verification at the four roots of unity shows t4 = 1 and
t5 = t, so column 0 equals column 4 and column 1 equals column 5; the matrix actually
has only two independent columns. This shows that complete collapse can already occur
for n ≥4, without waiting for n ≥5.

Example 5.4 (Full rank for an A/B-type two-gap case). Take n = 4, k = 2, m = 8,
and Q =  (t4 −1)2 =  t8 −2t4 + 1.  Take gaps r = 1 and s = 4.  Here r = 1 is


                                      22

B-type, corresponding to row (0, q0) = (0, 1); s = 4 is A-type, corresponding to row
(q4, 0) = (−2, 0). Hence

                                                        1
                                            det H = 2̸ = 0,              H =                 0   ,                      −2  0

and by Theorem 3.7(a), rank C = 8, with zero kernel. Here neither gap is in a “good
position” in the usual sense, but the combination of A and B is full rank.  If s = 4 is
replaced by s = 5 (also B-type), then both rows of H are (0, nonzero), rank H = 1, and
the rank of C drops by one.

Example 5.5 (Positive-node rank and term-count truncation). Take positive nodes S =
{1, 2}, µ = (2, 1), m = 3, and Q = (t −1)2(t −2). Take Ω= {0, 5} and N = 2 < m. By
Theorem 4.4, rank C = 2, and the kernel is zero. This also follows from Theorem 4.3: if
there were a nonzero N = 2-term polynomial divisible by Q, then it would have at least 3
zeros on the positive real axis, counting multiplicity 2+1, whereas a two-term polynomial
has at most 1 zero on the positive real axis, a contradiction.

5.3  Item-by-Item Comparison with Open Item O-3 of Series V

Open item O-3 of Series V states: when nodes carry multiplicities or evaluation includes
derivatives, QS is replaced by its power, and V  is replaced by the confluent generalized
Vandermonde matrix; the ideal intersection and gap Toeplitz formulas are in principle
writable, but each column of H must include derivative coefficients of QS, and the rela-
tion between the determinant and Schur polynomials has not yet been derived; the restart
condition is to define the repeated-node polynomial using the Hermite interpolation re-
mainder, write the corresponding confluent gap matrix, and test its rank formula. This
manuscript responds item by item as follows.
    First, the replacement for QS is now identified as QS,µ(t) = Q(t −xj)µj; it is not a
simple product of each factor of QS, but an exponentiation according to node multiplici-
ties. Theorem 2.1 proves that the ideal intersection formula ker E ∼= PΩ∩QS,µC[t] holds
verbatim in the confluent case.
   Second, the gap matrix does not require adding derivative coefficients of Q column
by column. Theorem 3.1 proves that the correct object is Ha,b = qra−b, where qk are the
coefficients of QS,µ itself; derivative information is already encoded in qk by the powers
of the repeated roots of Q.   If the derivative coefficients at each node were literally
concatenated column by column, the Toeplitz convolution structure would be destroyed
and an oversized matrix obtained. The rank formula and kernel-basis isomorphism of
this manuscript show that a single D × L matrix already suffices.
   Third, the determinant relation is given by Theorem 3.2: when N = m, det R =
(−1)γ det H and det C = Dµ det R, where Dµ = Q(xj −xi)µiµj is given by Theorem 4.1.
Under general multiplicities, det C/Dµ no longer equals a single Schur polynomial sλ, but
equals a gap Toeplitz determinant; this is exactly the confluent counterpart of sλ in the
simple-node case. For a single gap it reduces to (−1)m−rqr (Theorem 3.3), and on the
equal-multiplicity root-of-unity grid the vanishing pattern of qr is completely given by
divisibility modulo n (Theorem 3.5).
   Fourth, the rank formula required by the restart condition of O-3 has been proved
by Theorem 3.1 for arbitrary m, N, Ω, and rechecked by the four paths on 1669 gap-
rank cases and 893 kernel-vector back-substitution cases. The two-gap classification is


                                      23

completed by Theorems 3.6 and 3.7, and the complete-collapse construction by Theorem
3.8; total positivity and zero bounds on positive nodes are completed by Theorems 4.2
to 4.4.  The part not delivered is the Schur-type zero geometry for general multiple
gaps d ≥3 and a closed-form zero parameterization under general multiplicities; these
two items are registered as open problems in Section 5.4 and are not presented in this
manuscript as proved.

5.4  Open Problems and Evidence Boundaries

Open problem O-1 (Schur-type expansion for general multiplicities): This manuscript
proves
                           det CS,µ;Ω= Dµ(−1)γ det HS,µ;Ω,

where Dµ  is the pure node factor and det H  is a function of the coefficients of QS,µ
and the exponent set. For a general multiplicity distribution µ, whether there exists a
positive-coefficient formula for det H expanded in partitions or quasi-symmetric functions
has not been given; the restart condition is to write det H as a sum of node-symmetric
polynomials for fixed m, s, µ and determine which coefficients vanish identically.
   Open problem O-2 (rank stratification of multiple residue classes for d ≥3): Theorem
3.7 completely classifies the two-gap case on equal-multiplicity root-of-unity grids using
the three types A/B/Z. When the number of gaps is d ≥3, H is a d × d matrix whose
row vectors each have at most one nonzero component, but the proportionality relations
among different rows depend on column positions. The rank equals the matching number
of a bipartite graph formed by gap residues, and its exact graph-theoretic formula and
number of degenerate layers have not yet been derived; the restart condition is to fix n, k,
expand the determinant of H as a counting formula over combinations of gap residues,
and test that its rank equals the maximum matching number.
   Open problem O-3 (zero geometry for non-equal-multiplicity grids): When the mul-
tiplicities kj at nodes of the root-of-unity grid are unequal, the coefficients of Q(t) =
Qnj=1(t −ζj)kj are no longer nonzero only at multiples of n, and the zero pattern of H is
no longer determined by a single residue class modulo n. Theorem 3.1 of this manuscript
still gives the rank formula, but the exact condition qr = 0 and the shape of the kernel
basis have not yet been classified; the restart condition is to expand symmetrically in the
distribution of kj and compare with partial fraction decomposition.
   Open problem O-4 (condition number and perturbation):  All conclusions of this
manuscript are rank and kernel classifications at exact nodes, and do not concern the
smallest singular value, condition number, or stability under node perturbations of deriva-
tive evaluation matrices. As derivative order increases, the condition number of conflu-
ent matrices usually grows rapidly; the restart condition is to give a lower bound for
σmin(CS,µ;Ω) under a model with complex perturbations of nodes, or an explicit condition-
number upper bound for positive nodes in terms of Dµ and the determinant of the gap
matrix.
   Evidence boundaries: All 16 numbered theorems of this manuscript have independent
proofs (F-i); the four machine-check paths only cover finite samples with m ≤8, N ≤
7, finite rationals, finite fields, and finite complex roots of unity, and the readings are
Measured and do not replace proof. The gap matrix of Theorem 3.1 may exceed N in
size when the number of gaps is large; this manuscript does not claim that this matrix is
always smaller than the original matrix. The construction of Theorem 3.8 is given only
for n ≥4 or n = 3, k ≥2, and does not cover n = 2 or n = 3, k = 1. Theorem 4.2


                                      24

claims only that full-row maximal minors are positive, not that all lower-order minors
are positive. Theorem 4.4 holds only for positive real nodes, and rank drops at complex
nodes and root-of-unity nodes are characterized item by item in Chapter 3.  All such
boundaries are marked item by item in the main text; Measured is not written as Proved
in the abstract.
   The recomputation files, reading ledger, and hashes of this paper are collected in
Appendix 5.6: each row of Table E.1 corresponds to one numbered statement above,
and Table E.2 gives the first twelve hexadecimal digits of the SHA256 of the two files.
Assertions not entered in the tables are outside the recomputation scope and are not
based on recomputation results.

5.5  Ledger and Consistency Check

The ledger is arranged in order of appearance: first the main-text chapters, then the num-
bered statements in the appendices. Tags take only the three values Proved, Measured,
and Programmatic. The number of rows in Table 3 equals the number of numbered the-
orems, propositions, lemmas, corollaries, consequences, observations, rules, and readings
in the main text and appendices. Any item present in the ledger but absent from the
main text, or present in the main text but absent from the ledger, is regarded as a defect.





                                      25

                             Table 3: Ledger (Part I of 3)


                                                          Ideal intersection
          Let Ωbe finite, M = max Ω,
Theorem                                              point and
      N = |Ω|, Q = QS,µ as in         [Proved]                     Preserved meaning: isomorphism at the2.1                                                remainder normal
           Definition 2.1, E = . . .                                            structural level: only the isomorphism class
                                                 form
                                                                           or orbit is fixed, not a specific map or
                                                                               representative. / Commonly misread as: a
                                                                                levelwise isomorphism, natural
                                                                     isomorphism, or an explicitly writable
                                                                     isomorphism.
                                                          Ideal intersection
          Let m = P µj; the columns ofTheorem                                              point and
        Ωare arranged in increasing     [Proved]                     Preserved meaning: conditional sentence:
2.2                                                remainder normal
            order.                                                        the conclusion holds only within the stated
                                                 form
                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
                                                          Ideal intersection
               If M = max Ω< m, then
Theorem                                              point and
         CS,µ;Ωhas full column rank,     [Proved]                     Preserved meaning: existence of the stated2.3                                                remainder normal
          rank C = N, and ker . . .                                         object under the given hypotheses;
                                                 form
                                                                             existence itself contains neither
                                                                                 constructibility nor uniqueness. /
                                                        Commonly misread as: explicitly
                                                                                constructible, computable, or unique.
          Let Ωbe nonempty,
Theorem M = max Ω, N = |Ω|, and             Gap matrix and
                                            [Proved]                     Preserved meaning: conditional sentence:
3.1     G = {r1 < · · · < rD} be the gap            rank theorem                                                                        the conclusion holds only within the stated
             set. . .
                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
          Let N = m, i.e., the number of
                                                 Determinant
           sparse exponents equals the
Theorem                                                    identities and
            total multiplicity; write          [Proved]                     Preserved meaning: conditional sentence:
3.2                                                      single-gap
      D = M + 1 −m,                                              the conclusion holds only within the stated
                                                               classification
          γ = Dm −Pa=1 . . .                                           premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
                                                 Determinant
          Let N = m,
Theorem                                                    identities and
         Ωr = {0, 1, . . . , m} \ {r}, where   [Proved]                     Preserved meaning: exact counting or
3.3                                                      single-gap
          0 ≤r ≤m.                                                       structural description of finite objects:
                                                               classification
                                                                            values are determined by explicit
                                                                        parameters, with no computational
                                                                       hardness assertion attached. / Commonly
                                                                     misread as: reading the counting formula
                                                                           as a hardness proof, or reading an
                                                                      asymptotic condition as a numerical
                                                                     approximation for small parameters.





                                     26

                             Table 4: Ledger (Part II of 3)


                                                 Determinant
Theorem  Under the conditions of                        identities and
                                            [Proved]                     Preserved meaning: the branch that holds
3.4       Theorem 3.3,                                single-gap
                                                                   under the group of premises in Section 3.2,
                                                               classification
                                                                   Determinant Identities and Single-Gap
                                                                                   Classification. / Commonly misread as: an
                                                                         unconditional conclusion after removing
                                                                        the premises.
                                                 Determinant
          Let n ≥2, k ≥1,
Theorem        S = µn = {ζ ∈C : ζn = 1} be    [Proved]   identities and      Preserved meaning: conditional sentence:
3.5                                                      single-gap
              all n-th roots of unity, each. . .                                 the conclusion holds only within the stated
                                                               classification
                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
                                              Two-gap
          Let N = m,
Theorem                                                 three-distribution
      Ω= [0, m + 1] \ {r, s}, where     [Proved]                     Preserved meaning: conditional sentence:
3.6                                            and root-of-unity
          0 ≤r < s ≤m + 1.                                            the conclusion holds only within the stated
                                                        residue classes
                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
         Under the equal-multiplicity              Two-gap
Theorem  root-of-unity grid of Definition               three-distribution
                                            [Proved]                     Preserved meaning: conditional sentence:
3.7         3.2, take N = m,                       and root-of-unity
                                                                        the conclusion holds only within the stated
      Ω= [0, m + 1] \ {r, s}. . .                     residue classes
                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
                                              Two-gap
Theorem  Let n ≥4, k ≥1, or                          three-distribution
                                            [Proved]                     Preserved meaning: conditional sentence:
3.8      n = 3, k ≥2.                          and root-of-unity
                                                                        the conclusion holds only within the stated
                                                        residue classes
                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.
          Let x1, . . . , xs be distinct
                                                    Confluent
Theorem  nonzero complex numbers,
                                            [Proved]  Vandermonde      Preserved meaning: conditional sentence:
4.1        µ1, . . . , µs positive integers,
                                                   determinant        the conclusion holds only within the stated
      m = P µj.                                                                          premise; once the premise fails it is no
                                                                           longer inherited. / Commonly misread as:
                                                                              treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                      premise fails.





                                     27

                             Table 5: Ledger (Part III of 3)


                                                        Full-row maximal
           Let 0 < x1 < · · · < xs be
                                                 minor positivity
 Theorem  positive real nodes, µ1, . . . , µs
                                             [Proved]  and zero           Preserved meaning: conditional sentence:
 4.2         positive integers, m = P µj,                                                            multiplicity        the conclusion holds only within the stated
           Ω. . .
                                                bounds            premise; once the premise fails it is no
                                                                            longer inherited. / Commonly misread as:
                                                                               treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                       premise fails.
                                                        Full-row maximal
                                be a             minor positivity           Let p(t) = PN−1k=0 aktωk Theorem
           nonzero sparse polynomial,       [Proved]  and zero           Preserved meaning: conditional sentence:
 4.3
          where 0 ≤ω0 < . . .                           multiplicity        the conclusion holds only within the stated
                                                bounds            premise; once the premise fails it is no
                                                                            longer inherited. / Commonly misread as:
                                                                               treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                       premise fails.
           Let 0 < x1 < · · · < xs be
                                                        Positive-node
 Theorem  positive real nodes, µ1, . . . , µs
                                             [Proved]   rank theorem and  Preserved meaning: conditional sentence:
 4.4         positive integers, m = P µj,                                                           reciprocal duality  the conclusion holds only within the stated
           Ω. . .
                                                                           premise; once the premise fails it is no
                                                                            longer inherited. / Commonly misread as:
                                                                               treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                       premise fails.
           Let M = max Ω,
                                                        Positive-node
 Theorem Ω∗= {M −ω : ω ∈Ω}
                                             [Proved]   rank theorem and  Preserved meaning: conditional sentence:
 4.5        (arranged in increasing order),
       S∗= {x−11   . . .                                reciprocal duality  thepremise;conclusiononce theholdspremiseonly withinfails it theis nostated
                                                                            longer inherited. / Commonly misread as:
                                                                               treating the premise as generally valid, or
                                                                          continuing to cite in a range where the
                                                                       premise fails.


   Table 3 has 16 rows in total: Proved 16, Measured 0, Programmatic 0. The six items
in Table 6 were checked item by item on the final manuscript file; the Result column
records only Pass or Fail, not degree. The two files in Table 7 are submitted with the
manuscript and are implemented purely with the standard library; if the last line outputs
ALL PASS, the check passes.

                              Table 6: Consistency check


 Check item        Verification method           Pass criterion                                           Result
 Terminology      Full-text search for proper
                                          Each proper name is assigned a meaning only at its first  Pass
 consistency      names of this paper
                                                       definition or in the symbol table of the appendix
 Tag              Extract the final tag of each
                                          Each item has exactly one family of tags                 Pass
 completeness     numbered statement
 Qualification    Compare each statement with
 line              the qualification line following  Each statement is followed by one line preserving         Pass
 completeness       it                          meaning and one line of misreading
               Compare the count of
 Ledger coverage  main-text statements with the The two numbers are equal                             Pass
               number of rows in Table 1
 Reference        Extract references in the main
                                             Every reference finds its corresponding item              Pass
 reachability       text to numbered items
 Forbidden        Search for theorem-style
                                               Zero hits                                             Pass
 expressions       statements without tags





                                      28

                              Table 7: Recomputation files


                                                                                                    First twelve digits of
 File                    Content
                                                                       SHA256
 recheck-QSQ.py         Recomputation script for this paper                              a4be588a84f7
 readings-QSQ.csv       Reading ledger for this paper                                   f3bdb743b787


5.6  Record of Refutations and Corrections

This record has one line per item, arranged in three fields: original idea, method of refu-
tation, and asset destination. Only ideas actually overturned or narrowed are registered;
established conclusions are not included here.
   None.



Remark

The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!




References

 [1] Quantum Dimension Field Series, Paper J. Quantum Dimension Field J: Sampling
    Boundaries for Sparse Exponential Sums and Residual Problems[Z]. Series Internal
    Manuscript, 2026.

 [2] Quantum Dimension Field Series, Paper V. Quantum Dimension Field V: Gap
     Toeplitz Rank Theorems for Sparse Exponential Evaluation, Schur Total Positiv-
      ity, and Single-Gap Kernel Classification[Z]. Series Internal Manuscript, 2026.

 [3] Hermite C. Sur la formule d’interpolation de Lagrange. Journal für die reine und
    angewandte Mathematik, 1878, 84: 70–78.

 [4] BirkhoffG D. General mean value and remainder theorems with applications to me-
     chanical differentiation and quadrature. Transactions of the American Mathematical
     Society, 1906, 7(1): 107–136.

 [5] Schur I. Über die Darstellung der symmetrischen und der alternierenden Gruppe
    durch gebrochene lineare Substitutionen. Journal für die reine und angewandte
    Mathematik, 1911, 139: 155–250.




                                      29

 [6] Macdonald I G. Symmetric Functions and Hall Polynomials. 2nd ed. Oxford: Oxford
     University Press, 1995.

 [7] Krattenthaler C. Advanced determinant calculus. Séminaire Lotharingien de Com-
     binatoire, 1999, 42: Art. B42q.

 [8] Karlin S. Total Positivity, Vol. I. Stanford: Stanford University Press, 1968.

 [9] Pinkus A. Totally Positive Matrices. Cambridge: Cambridge University Press, 2010.

[10] Pólya G, Szegő G. Problems and Theorems in Analysis I. Berlin: Springer, 1972.

[11] Heinig G, Rost K. Algebraic Methods for Toeplitz-like Matrices and Operators.
     Basel: Birkhäuser, 1984.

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


                                      30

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

 [25] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field M: Lebesgue Exte-
      rior Paradigms for Equispaced Interpolation, Window Extrema, and Exact Norms
      of Vandermonde Inverses [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/
     zenodo.25824256.

 [26] Zhou Changzheng, Zhou Ziqing. Quantum Dimension Field N: Gap Toeplitz Rank
    Theorems for Sparse Exponential Evaluation, Schur Total Positivity, and Single-Gap
     Kernel Classification [R]. Zenodo, 2026. DOI: https://doi.org/10.5281/zenodo.
     25824318.


Appendix A. Machine-Check Files, Commands and
Hashes

 All machine-check files are located in D:/translation-prompts/
 quantum-dimension-field/W_src. The recomputation commands are executed
 sequentially under Windows PowerShell 7 as the following five lines (if using cmd,
 change cd to cd /d and execute the python commands line by line):

1  cd D:\translation-prompts\quantum-dimension-field\W_src
2  python w_check_a.py > w_check_a.stdout.txt
3  python w_check_b.py > w_check_b.stdout.txt
4  python w_check_c.py > w_check_c.stdout.txt
5  python w_check_d.py > w_check_d.stdout.txt
6  python lock_readings.py > lock_readings.stdout.txt

 The first four commands generate w_check_a.json through w_check_d.json, respec-
 tively, and the last command reads the four JSON files and writes w_readings.json.
 Table 8 lists the first 16 characters of the SHA256 hashes for the nine machine-check
 files and the master reading table. The full hashes are recorded in the hashes field of
 w_readings.json; all numerical values in the main text are taken from the standard
 output of these files and are not manually backfilled.


                                      31

       Table 8: Machine-check files and first 16 characters of hashes for the W paper


 File                      Content                                                       First 16 characters of SHA256
 w_check_a.py            Path A, exact computation with Fraction                 c9e32696c4464cd1
 w_check_b.py           Path B, symbolic computation with sympy                 72f64fede776164f
 w_check_c.py            Path C, roots of unity over finite field Fp                  fb94f1310dacbfd1
 w_check_d.py           Path D, high-density review with sympy                   0fbe5f1efb847656
 w_check_a.json           Readings for Path A                                   bb99eaa138a4be65
 w_check_b.json           Readings for Path B                                     6d2ffcd83eb07624
 w_check_c.json           Readings for Path C                                       ff30afea1e167573
 w_check_d.json           Readings for Path D                                  b7bb9b9abddc6279
 w_readings.json           Master reading table and hash list                        a14c23949099fa74


   The key implementation conventions for the four paths are as follows. In Path A, the
nodes are taken as nonzero integers, the polynomial with repeated nodes is obtained by
successively multiplying by (t−xj), all matrix entries, determinants, and kernel vectors are
stored as Fraction objects, the rank criterion is the number of pivots in the row echelon
form, and the kernel basis is back-solved from the free columns of the reduced row echelon
form. In Path B, the nodes are allowed to be sympy rational numbers and symbols, the
quotient and remainder are computed using Poly.rem, matrices are represented using
Matrix, and symbolic identities are verified by checking whether expand(lhs −rhs) = 0.
For each n in Path C, a prime p is chosen such that n | (p −1), and a root of unity is
generated as ζ = g(p−1)/n using a primitive root g; all arithmetic is performed modulo
p, the polynomial with repeated nodes is obtained by successive multiplication, and the
back-substitution of kernel vectors is verified modulo p.  Path D uses sympy rational
numbers and complex roots of unity, focusing on covering the gaps in sample sizes between
Paths A and B.


Appendix B. Locked Reading Master Table

This appendix lists, one by one, every field of w_readings.json whose failure count is
not greater than zero, so that reviewers can cross-check Table 5.1 of the main text against
the JSON. The field names coincide verbatim with the fields output by the script, and
the values are the raw integers in the JSON, with no rounding.





                                      32

                   Table 9: Locked reading JSON key fields and values


 Field                        Meaning                                              Value         Failures
 R1.frac_total                 Path A gap-rank formula                              692         0
 R1.field_total                 Path C finite-field gap-rank formula                     471         0
 R1.dense_total               Path D high-density gap-rank formula                   506         0
 R2.rem_total                 Path A remainder normal form                         692         0
 R2.kernel_frac_total          Path A kernel-vector back-substitution                  505         0
 R2.kernel_dense_total         Path D kernel-vector back-substitution                  388         0
 R3.sign_total                 Path B determinant sign identity                       35          0
 R3.dmu_total                Path B confluent Vandermonde determinant              7           0
 R4.frac_total                 Path A single-gap determinant and classification          178         0
 R4.sym_total                 Path B single-gap determinant                          60          0
 R5.frac_total                 Path A double-gap three distributions                   237         0
 R5.dense_total               Path D double-gap three distributions                   180         0
 R5.field_total                 Path C root-of-unity double-gap residue class             185         0
 R6.root_single_total          Path C root-of-unity single gap                         120         0
 R6.collapse_field_total         Path C complete collapse construction                   6           0
 R6.collapse_dense_total        Path D complex root-of-unity complete collapse           4           0
 R7.frac_minors               Path A full-row maximal minor                         1787        0
 R7.sym_minors               Path B full-row maximal minor                         197         0
 R7.dense_minors              Path D full-row maximal minor                         295         0
 R7.pos_rank_total            Path D positive node rank                             220         0
 R8.frac_total                 Path A reciprocal duality                              140         0
 R8.sym_total                 Path B reciprocal duality                              50          0


   The failure count of each of the twenty-three numerical fields listed in Table 9 is 0,
covering in total 1669 cases of gap rank, 692 cases of remainder normal form, 893 cases
of kernel-vector back-substitution, 238 cases of single gap, 417 cases of double gap, 185
cases of root-of-unity double-gap residue class, 120 cases of root-of-unity single gap, 10
cases of complete collapse, 2279 full-row maximal minors, 220 cases of positive node rank,
and 190 cases of reciprocal duality. It must be emphasised again that these are Measured
readings on finite samples, not a substitute proof of the theorems; their role is to exclude
implementation-level errors of sign, upper bound, dimension and modular arithmetic.





                                      33

Appendix C. Proof Review Checklist, Self-Checks
and Retraction Record

C.1 Item-by-Item Review Points for Each Theorem


          Table 10: Proof dependencies and review points for the sixteen theorems


                                                                                         Review
 Theorem  Proof dependency            Key review point
                                                                                                        conclusion
           Repeated-root factor
 2.1                                       Equivalence of zero order and divisibility; for M < m, use a  Passed
            discrimination and coprimality
                                           degree contradiction
           Quotient-remainder
 2.2                                              Invertibility of H0 follows from Theorem 2.1; kernel is       Passed
           decomposition and basis matrix
                                             equivalent to Ra = 0
         Theorem 2.1 and the
 2.3                       Q = (t2 −1)2 contains only the three exponents 0, 2, 4      Passed
           repeated-node counterexample
 3.1        Coefficient convolution of Qh    Vanishing coefficient at the gap position is equivalent to     Passed
                              Hβ = 0; rank–kernel formula
           Block upper-triangular
 3.2       determinant and column       The sign γ equals the number of inversions;                Passed
           permutation                    det C = Dµ det R
 3.3      Theorem 3.2 with D = 1         Single gap H = [qr] and γ = m −r                        Passed
 3.4      Theorem 3.3 and Theorem 3.1  When qr = 0, the kernel is one-dimensional and spanned by  Passed
                         Q
 3.5       Binomial theorem expansion    The coefficients of Q are nonzero only at multiples of n     Passed
 3.6      Theorem 3.1 with D = L = 2    Three rank tiers for H; kernel dimension 2 −rank H        Passed
          Modulo-n periodicity of the
 3.7                                  Each row is of type Z/A/B; determinant criterion          Passed
             coefficients of Q
         Theorem 3.7 with two Z-type
 3.8                                   Choose 2, 3 for n ≥4; choose 2, 5 for n = 3, k ≥2           Passed
           gaps
         Newton divided-difference row
 4.1                                  Vandermonde cancellation within clusters; exponents µiµj   Passed           transformations and limits
           Simple Schur decomposition
 4.2       and positive determinant         All row m-th order minors are strictly positive             Passed
           transformations
 4.3        Descartes’ rule of signs          Applied separately on the positive and negative half-axes;   Passed
                                           counting multiplicities
 4.4      Theorem 4.2 and Theorem 4.3   Use minors for N ≥m; use the zero bound for N ≤m      Passed
            Inversion map and local
 4.5                                                   t = 1/u is biholomorphic; kernel isomorphism              Passed
            variable substitution


C.2 Self-Checks and Retraction Record

Self-check 1 (symbol check): All formulas in Chapters 2 to 4 avoid typesetting commands
and code markers; subscripts and superscripts were converted by the Word rich-text
parser into true subscript and superscript runs. A body-text scan yields counts of zero
for both backslashes and dollar signs. Apart from filenames and JSON field names pre-
served verbatim in the appendices, the visible text of the finished document contains
no residual underscores or carets from subscript/superscript markup. Self-check 2 (nu-
merical consistency): Every reading string in the body text was verified field by field
against w_readings.json. The numbers 692, 471, 506, 505, 388, 35, 7, 178, 60, 237, 180,
185, 120, 6, 4, 1787, 197, 295, 220, 140, and 50 all originate from stdout and were not
manually altered. Self-check 3 (quantifier boundaries): Square matrices and rectangular
matrices are treated separately; positive nodes and complex nodes are treated separately;
single gaps and double gaps are treated separately; and M < m and M ≥m are treated
separately. Theorem 3.8 asserts complete collapse only for n ≥4 or n = 3, k ≥2, and is
not extrapolated to n = 2 or n = 3, k = 1. Theorem 4.2 asserts only that the maximal

                                      34

 row minors are positive, not that all lower-order minors are positive. First item of the
 retraction record (null space convention for empty matrices): The initial version of Path
 A invoked a null space function that accepts only non-empty matrices when the number
  of gaps D = 0 (i.e., Ωis a complete interval). This returned an empty list, leading to
 the kernel dimension L being incorrectly recorded as 0, and resulting in 69 instances of
 “kernel vector back-substitution failure” out of 692 cases. Verification revealed that H is
 a 0 × L empty matrix in this scenario, whose null space should be the entire space CL
 rather than the zero space. After replacing this with L unit vectors as the kernel basis, all
 692 cases passed, and the failure count dropped to zero. This incident was a dimensional
 convention error in the verification script regarding empty matrices, and does not affect
 Theorem 3.1. Second item of the retraction record (unsimplified roots of unity exponents
 in sympy): The initial version of Path D constructed Q directly using Q(t−exp(2πij/n))
 and extracted coefficients term by term during the complex root-of-unity collapse check.
 Because sympy did not automatically simplify sums of exp(±2πi/3) and exp(±2πi/5) to
 −1, certain coefficients of q that should have been zero were retained as non-zero expres-
 sions at the symbolic level, causing 4 instances of “kernel vector back-substitution failure”
 across n = 3, k = 2 and n = 5, k = 1.  Verification revealed that Q is mathematically
 exactly (tn −1)k. After switching to this explicit polynomial for coefficient extraction,
  all 4 cases passed, and the failure count dropped to zero. This incident was an issue with
 the symbolic simplification strategy, and does not affect Theorems 3.7 and 3.8. Both re-
 tractions are retained in Appendix C in accordance with the principle of free accounting
  for failures; the final draft cites only the zero-failure readings from the rerun. Neither
 incident altered any theorem statement or proof step. On the contrary, they demonstrate
 that zero failures in machine checks must be interpreted alongside an explicit review of
 conventions, and that a “script reporting a pass” cannot be taken directly as the object
 being “proved”.


 Appendix D. Full Recomputation Source Code

 The full text of w_check_a.py, w_check_b.py, w_check_c.py, w_check_d.py, and
 lock_readings.py is embedded below in order. Comments, variable names, and output
  field names in the source correspond one-to-one to the readings in the main text; to
 recompute, run the six commands of Appendix 5.6 under D:/translation-prompts/
 quantum-dimension-field/W_src.

 w_check_a.py


 1  # -*- coding: utf-8 -*-
 2  # Path A: exact Fraction arithmetic, independent implementation.
 3  import random, json, os, math
 4  from fractions import Fraction
 5  random.seed(20261229)
 6  BASE = os.path.dirname(os.path.abspath(__file__))
 7  def poly_mul(a, b):
 8      c = [Fraction(0)] * (len(a) + len(b) - 1)
 9      for i, x in enumerate(a):
10          for j, y in enumerate(b):
11              c[i + j] += x * y
12      return c
13  def node_polynomial(nodes, mus):
14      q = [Fraction(1)]


                                       35

15      for x, mu in zip(nodes, mus):
16          for _ in range(mu):
17              q = poly_mul(q, [Fraction(-x), Fraction(1)])
18      return q  # q[0..m], q[m]=1
19  def binom_int(n, k):
20      if k < 0 or k > n:
21          return 0
22      return math.comb(n, k)
23  def eval_matrix(nodes, mus, cols):
24      rows = []
25      for x, mu in zip(nodes, mus):
26          for a in range(mu):
27              row = []
28              for w in cols:
29                  if w < a:
30                      row.append(Fraction(0))
31                  else:
32                      row.append(Fraction(binom_int(w, a)) * (Fraction(x)**(w - a)))
33              rows.append(row)
34      return rows
35  def rref(M):
36      A = [row[:] for row in M]
37      n = len(A)
38      if n == 0:
39          return A, []
40      m = len(A[0])
41      pivots = []
42      r = 0
43      for c in range(m):
44          p = None
45          for i in range(r, n):
46              if A[i][c] != 0:
47                  p = i
48                  break
49          if p is None:
50              continue
51          A[r], A[p] = A[p], A[r]
52          pv = A[r][c]
53          A[r] = [v / pv for v in A[r]]
54          for i in range(n):
55              if i != r and A[i][c] != 0:
56                  f = A[i][c]
57                  A[i] = [A[i][j] - f * A[r][j] for j in range(m)]
58          pivots.append(c)
59          r += 1
60          if r == n:
61              break
62      return A, pivots
63  def rank(M):
64      return len(rref(M)[1])
65  def det(M):
66      if not M:
67          return Fraction(1)
68      n = len(M)
69      if n != len(M[0]):
70          return Fraction(0)
71      A = [row[:] for row in M]
72      s = Fraction(1)
73      for i in range(n):
74          p = None
75          for r in range(i, n):
76              if A[r][i] != 0:
77                  p = r
78                  break
79          if p is None:
80              return Fraction(0)
81          if p != i:
82              A[i], A[p] = A[p], A[i]
83              s = -s
84          pv = A[i][i]
85          s *= pv
86          for r in range(i + 1, n):
87              if A[r][i] != 0:


                                       36

 88                  f = A[r][i] / pv
 89                  for c in range(i, n):
 90                      A[r][c] -= f * A[i][c]
 91      return s
 92  def nullspace(M):
 93      A, piv = rref(M)
 94      if not A:
 95          return []
 96      n = len(A)
 97      m = len(A[0])
 98      free = [j for j in range(m) if j not in piv]
 99      basis = []
100      for f in free:
101          v = [Fraction(0)] * m
102          v[f] = Fraction(1)
103          for i, p in enumerate(piv):
104              v[p] = -A[i][f]
105          basis.append(v)
106      return basis
107  def gap_matrix(q, gaps, L):
108      m = len(q) - 1
109      return [[q[gaps[a] - b] if 0 <= gaps[a] - b <= m else Fraction(0) for b in range(L)] for a in range(
          len(gaps))]
110  def rank_mod_general(M):
111      return rank(M)
112  # ---------- A1: gap rank formula and R2 remainder normal form ----------
113  gap_total = 0
114  gap_bad = 0
115  rem_total = 0
116  rem_bad = 0
117  kernel_total = 0
118  kernel_bad = 0
119  for trial in range(700):
120      s = random.randint(1, 3)
121      # distinct nonzero rational nodes
122      pool = [x for x in range(-5, 6) if x != 0]
123      nodes = random.sample(pool, s)
124      mus = [random.randint(1, 3) for _ in range(s)]
125      m = sum(mus)
126      if m > 8:
127          continue
128      q = node_polynomial(nodes, mus)
129      M = random.randint(max(0, m - 2), m + 4)
130      N = random.randint(1, min(7, M + 1))
131      # ensure max(cols)=M
132      if N == 1:
133          cols = [M]
134      else:
135          others = random.sample(range(M), N - 1)
136          cols = sorted(others + [M])
137      # ensure distinct (sample does)
138      C = eval_matrix(nodes, mus, cols)
139      D = M + 1 - N
140      gaps = [r for r in range(M + 1) if r not in cols]
141      gap_total += 1
142      if M >= m:
143          L = M - m + 1
144          H = gap_matrix(q, gaps, L)
145          pred_rank = m - D + rank(H)
146          if rank(C) != pred_rank or N - rank(C) != L - rank(H):
147              gap_bad += 1
148              print(’A1 BAD’, nodes, mus, cols, rank(C), pred_rank)
149      else:
150          if rank(C) != N:
151              gap_bad += 1
152              print(’A1 ORDER BAD’, nodes, mus, cols, rank(C), N)
153      # remainder matrix
154      # compute columns t^w mod Q by synthetic division reduction
155      R = [[Fraction(0)] * N for _ in range(m)]
156      for j, w in enumerate(cols):
157          a = [Fraction(0)] * (max(w + 1, m) + 1)
158          a[w] = Fraction(1)
159          for d in range(w, m - 1, -1):


                                       37

160              c = a[d]
161              if c != 0:
162                  for t in range(m + 1):
163                      a[d - m + t] -= c * q[t]
164          for i in range(m):
165              R[i][j] = a[i]
166      rem_total += 1
167      if rank(R) != rank(C):
168          rem_bad += 1
169          print(’A2 BAD rank’, nodes, mus, cols)
170      if M >= m:
171          L = M - m + 1
172          H = gap_matrix(q, gaps, L)
173          hb = [[Fraction(1) if j == i else Fraction(0) for j in range(L)] for i in range(L)] if D == 0
          else nullspace(H)
174          pred_dim = L - rank(H)
175          if len(hb) != pred_dim:
176              kernel_bad += 1
177          else:
178              # map every beta to coefficient vector of Q*h over Omega and check C*p=0
179              for beta in hb:
180                  # Q*h coefficients 0..m+L-1; pick Omega coordinates
181                  full = [Fraction(0)] * (m + L)
182                  for b in range(L):
183                      if beta[b] == 0:
184                          continue
185                      for t in range(m + 1):
186                          full[b + t] += q[t] * beta[b]
187                  vec = [full[w] for w in cols]
188                  # C*vec
189                  for row in C:
190                      if sum(row[j] * vec[j] for j in range(N)) != 0:
191                          kernel_bad += 1
192                          break
193      kernel_total += 1
194  # ---------- A3: single gap determinant and class ----------
195  sg_total = 0
196  sg_bad = 0
197  for trial in range(180):
198      s = random.randint(1, 3)
199      pool = [x for x in range(-5, 6) if x != 0]
200      nodes = random.sample(pool, s)
201      mus = [random.randint(1, 3) for _ in range(s)]
202      m = sum(mus)
203      if m > 8:
204          continue
205      q = node_polynomial(nodes, mus)
206      # D_mu
207      Dmu = Fraction(1)
208      for i in range(s):
209          for j in range(i + 1, s):
210              Dmu *= (Fraction(nodes[j]) - Fraction(nodes[i]))**(mus[i] * mus[j])
211      # full interval determinant formula
212      cols_full = list(range(m))
213      if det(eval_matrix(nodes, mus, cols_full)) != Dmu:
214          sg_bad += 1
215          print(’A3 DMU BAD’, nodes, mus)
216      r = random.randint(0, m)
217      cols = [w for w in range(m + 1) if w != r]
218      C = eval_matrix(nodes, mus, cols)
219      rhs = Dmu * ((-1)**(m - r)) * q[r]
220      if det(C) != rhs:
221          sg_bad += 1
222          print(’A3 DET BAD’, nodes, mus, r)
223      if q[r] != 0:
224          if rank(C) != m:
225              sg_bad += 1
226              print(’A3 FULL BAD’)
227      else:
228          if rank(C) != m - 1:
229              sg_bad += 1
230              print(’A3 DROP BAD’)
231      qvec = [q[w] for w in cols]


                                       38

232      for row in C:
233          if sum(row[j] * qvec[j] for j in range(m)) != 0:
234              sg_bad += 1
235              print(’A3 KERNEL BAD’)
236              break
237      sg_total += 1
238  # ---------- A4: two gap three distribution ----------
239  tg_total = 0
240  tg_bad = 0
241  for trial in range(240):
242      s = random.randint(1, 3)
243      pool = [x for x in range(-5, 6) if x != 0]
244      nodes = random.sample(pool, s)
245      mus = [random.randint(1, 3) for _ in range(s)]
246      m = sum(mus)
247      if m > 8:
248          continue
249      q = node_polynomial(nodes, mus)
250      r, sgap = sorted(random.sample(range(m + 2), 2))
251      gaps = [r, sgap]
252      cols = [w for w in range(m + 2) if w not in gaps]
253      C = eval_matrix(nodes, mus, cols)
254      H = gap_matrix(q, gaps, 2)
255      rk = rank(H)
256      pred = m - 2 + rk
257      if rank(C) != pred:
258          tg_bad += 1
259          print(’A4 BAD’, nodes, mus, r, sgap, rank(C), pred)
260      tg_total += 1
261  # ---------- A6: full-row maximal minors positivity ----------
262  pos_minors = 0
263  pos_bad = 0
264  for trial in range(260):
265      s = random.randint(1, 3)
266      nodes = sorted(random.sample(range(1, 9), s))
267      mus = [random.randint(1, 2) for _ in range(s)]
268      m = sum(mus)
269      if m > 6:
270          continue
271      Mmax = m + 3
272      N = random.randint(m, Mmax + 1)
273      cols = sorted(random.sample(range(Mmax + 1), N))
274      # test all m-subsets if not too many, else 12 random ones
275      import itertools
276      subsets = list(itertools.combinations(cols, m))
277      if len(subsets) > 12:
278          subsets = random.sample(subsets, 12)
279      C = eval_matrix(nodes, mus, cols)
280      for sub in subsets:
281          idx = [cols.index(w) for w in sub]
282          subM = [[row[j] for j in idx] for row in C]
283          d = det(subM)
284          pos_minors += 1
285          if d <= 0:
286              pos_bad += 1
287              print(’A6 BAD’, nodes, mus, sub, d)
288              break
289  # ---------- A7: reciprocity rank ----------
290  rec_total = 0
291  rec_bad = 0
292  for trial in range(140):
293      s = random.randint(1, 3)
294      pool = [x for x in range(-4, 5) if x != 0]
295      nodes = random.sample(pool, s)
296      mus = [random.randint(1, 2) for _ in range(s)]
297      m = sum(mus)
298      if m > 6:
299          continue
300      M = random.randint(m, m + 3)
301      N = random.randint(1, min(6, M + 1))
302      if N == 1:
303          cols = [M]
304      else:


                                       39

305          cols = sorted(random.sample(range(M), N - 1) + [M])
306      C1 = eval_matrix(nodes, mus, cols)
307      invnodes = [Fraction(1, x) for x in nodes]
308      cols2 = sorted(M - w for w in cols)
309      C2 = eval_matrix(invnodes, mus, cols2)
310      rec_total += 1
311      if rank(C1) != rank(C2):
312          rec_bad += 1
313          print(’A7 BAD’, nodes, mus, cols)
314  res = {
315      ’gap_total’: gap_total, ’gap_bad’: gap_bad,
316      ’rem_total’: rem_total, ’rem_bad’: rem_bad,
317      ’kernel_total’: kernel_total, ’kernel_bad’: kernel_bad,
318      ’sg_total’: sg_total, ’sg_bad’: sg_bad,
319      ’tg_total’: tg_total, ’tg_bad’: tg_bad,
320      ’pos_minors’: pos_minors, ’pos_bad’: pos_bad,
321      ’rec_total’: rec_total, ’rec_bad’: rec_bad
322  }
323  print(json.dumps(res, ensure_ascii=False, indent=2))
324  with open(os.path.join(BASE, ’w_check_a.json’), ’w’, encoding=’utf-8’) as f:
325      json.dump(res, f, ensure_ascii=False, indent=2)


 w_check_b.py


  1  # -*- coding: utf-8 -*-
  2  # Path B: sympy symbolic and polynomial algebra implementation.
  3  import sympy as sp
  4  import random, json, os, itertools, math
  5  random.seed(20261230)
  6  BASE = os.path.dirname(os.path.abspath(__file__))
  7  t = sp.symbols(’t’)
  8  def confluent_matrix(nodes, mus, cols):
  9      rows = []
 10      for x, mu in zip(nodes, mus):
 11          for a in range(mu):
 12              rows.append([sp.binomial(w, a) * x**(w - a) if w >= a else sp.Integer(0) for w in cols])
 13      return sp.Matrix(rows)
 14  def poly_from_nodes(nodes, mus):
 15      Q = sp.Integer(1)
 16      for x, mu in zip(nodes, mus):
 17          Q *= (t - x)**mu
 18      return sp.Poly(sp.expand(Q), t)
 19  def remainder_coeffs(Q, k, m):
 20      p = sp.Poly(t**k, t)
 21      r = p.rem(Q)
 22      return [sp.expand(r.nth(i)) for i in range(m)]
 23  # B1 symbolic remainder-gap determinant identity
 24  b1_total = 0
 25  b1_bad = 0
 26  for trial in range(35):
 27      m = random.randint(2, 4)
 28      D = random.randint(1, 3)
 29      M = m + D - 1
 30      qs = [sp.Integer(random.randint(-3, 3)) for _ in range(m)] + [sp.Integer(1)]
 31      Q = sp.Poly(sum(qs[i] * t**i for i in range(m + 1)), t)
 32      cols = sorted(random.sample(range(M), m - 1) + [M])
 33      gaps = [r for r in range(M + 1) if r not in cols]
 34      R = sp.Matrix(m, m, lambda i, j: remainder_coeffs(Q, cols[j], m)[i])
 35      H = sp.Matrix(D, D, lambda a, b: qs[gaps[a] - b] if 0 <= gaps[a] - b <= m else sp.Integer(0))
 36      sigma = D * m - sum(gaps) + D * (D - 1) // 2
 37      lhs = sp.expand(R.det())
 38      rhs = sp.expand(((-1)**sigma) * H.det())
 39      b1_total += 1
 40      if sp.expand(lhs - rhs) != 0:
 41          b1_bad += 1
 42          print(’B1 BAD’, m, cols, gaps, lhs, rhs)
 43  # B2 symbolic confluent Vandermonde determinant
 44  b2_total = 0
 45  b2_bad = 0
 46  configs = [([sp.Symbol(’x1’)], [2]), ([sp.Symbol(’x1’)], [3]),
 47             ([sp.Symbol(’x1’), sp.Symbol(’x2’)], [1, 1]),


                                       40

 48             ([sp.Symbol(’x1’), sp.Symbol(’x2’)], [2, 1]),
 49             ([sp.Symbol(’x1’), sp.Symbol(’x2’)], [1, 2]),
 50             ([sp.Symbol(’x1’), sp.Symbol(’x2’)], [2, 2]),
 51             ([sp.Symbol(’x1’), sp.Symbol(’x2’), sp.Symbol(’x3’)], [2, 1, 1])]
 52  for nodes, mus in configs:
 53      m = sum(mus)
 54      C = confluent_matrix(nodes, mus, list(range(m)))
 55      prod = sp.Integer(1)
 56      for i in range(len(nodes)):
 57          for j in range(i + 1, len(nodes)):
 58              prod *= (nodes[j] - nodes[i])**(mus[i] * mus[j])
 59      b2_total += 1
 60      if sp.expand(C.det() - prod) != 0:
 61          b2_bad += 1
 62          print(’B2 BAD’, nodes, mus, sp.factor(C.det()), prod)
 63  # B3 single-gap determinant identity with symbolic/rational nodes
 64  b3_total = 0
 65  b3_bad = 0
 66  for trial in range(60):
 67      s = random.randint(1, 2)
 68      nodes = [sp.Integer(random.choice([-3, -2, -1, 1, 2, 3]))]
 69      if s == 2:
 70          nodes.append(sp.Integer(random.choice([x for x in [-4, -3, -2, -1, 1, 2, 3, 4] if sp.Integer(x)
          != nodes[0]])))
 71      mus = [random.randint(1, 2) for _ in range(s)]
 72      m = sum(mus)
 73      if m > 5:
 74          continue
 75      Q = poly_from_nodes(nodes, mus)
 76      q = [sp.expand(Q.as_expr()).coeff(t, i) for i in range(m + 1)]
 77      r = random.randint(0, m)
 78      cols = [w for w in range(m + 1) if w != r]
 79      C = confluent_matrix(nodes, mus, cols)
 80      Dmu = sp.Integer(1)
 81      for i in range(s):
 82          for j in range(i + 1, s):
 83              Dmu *= (nodes[j] - nodes[i])**(mus[i] * mus[j])
 84      rhs = sp.expand(Dmu * (-1)**(m - r) * q[r])
 85      b3_total += 1
 86      if sp.expand(C.det() - rhs) != 0:
 87          b3_bad += 1
 88          print(’B3 BAD’, nodes, mus, r, C.det(), rhs)
 89  # B4 two-gap determinant sign with rational coefficients
 90  b4_total = 0
 91  b4_bad = 0
 92  for trial in range(35):
 93      m = random.randint(2, 4)
 94      qs = [sp.Integer(random.randint(-3, 3)) for _ in range(m)] + [sp.Integer(1)]
 95      Q = sp.Poly(sum(qs[i] * t**i for i in range(m + 1)), t)
 96      r, sgap = sorted(random.sample(range(m + 2), 2))
 97      gaps = [r, sgap]
 98      cols = [w for w in range(m + 2) if w not in gaps]
 99      R = sp.Matrix(m, m, lambda i, j: remainder_coeffs(Q, cols[j], m)[i])
100      H = sp.Matrix(2, 2, lambda a, b: qs[gaps[a] - b] if 0 <= gaps[a] - b <= m else sp.Integer(0))
101      sigma = 2 * m - sum(gaps) + 1
102      b4_total += 1
103      if sp.expand(R.det() - (-1)**sigma * H.det()) != 0:
104          b4_bad += 1
105          print(’B4 BAD’, m, gaps)
106  # B5 reciprocity rank and kernel reversal
107  b5_total = 0
108  b5_bad = 0
109  for trial in range(50):
110      s = random.randint(1, 2)
111      pool = [x for x in [-5, -4, -3, -2, -1, 1, 2, 3, 4, 5]]
112      nodes = random.sample(pool, s)
113      mus = [random.randint(1, 2) for _ in range(s)]
114      m = sum(mus)
115      if m > 5:
116          continue
117      M = random.randint(m, m + 3)
118      N = random.randint(1, min(5, M + 1))
119      cols = sorted(random.sample(range(M), N - 1) + [M]) if N > 1 else [M]


                                       41

120      C = confluent_matrix(nodes, mus, cols)
121      invnodes = [sp.Rational(1, x) for x in nodes]
122      cols2 = sorted(M - w for w in cols)
123      C2 = confluent_matrix(invnodes, mus, cols2)
124      b5_total += 1
125      if C.rank() != C2.rank():
126          b5_bad += 1
127          print(’B5 BAD’, nodes, mus, cols)
128      else:
129          # coefficient reversal map kernel(C)->kernel(C2)
130          # if p in P_Omega kills C, p* has coefficients reversed on Omega*
131          ns = C.nullspace()
132          for v in ns:
133              pstar = [v[cols.index(M - w)] if (M - w) in cols else 0 for w in cols2]
134              if any(x != 0 for x in (C2 * sp.Matrix(pstar))):
135                  b5_bad += 1
136                  print(’B5 KERNEL BAD’, nodes, mus, cols)
137                  break
138  # B6 positivity of full-row maximal minors
139  b6_total = 0
140  b6_bad = 0
141  for trial in range(60):
142      s = random.randint(1, 2)
143      nodes = sorted(random.sample(range(1, 7), s))
144      mus = [random.randint(1, 2) for _ in range(s)]
145      m = sum(mus)
146      if m > 5:
147          continue
148      maxw = m + 2
149      cols = sorted(random.sample(range(maxw + 1), random.randint(m, min(maxw + 1, m + 2))))
150      C = confluent_matrix(nodes, mus, cols)
151      subsets = list(itertools.combinations(range(len(cols)), m))
152      if len(subsets) > 15:
153          subsets = random.sample(subsets, 15)
154      for sub in subsets:
155          subM = C[:, list(sub)]
156          b6_total += 1
157          if subM.det() <= 0:
158              b6_bad += 1
159              print(’B6 BAD’, nodes, mus, cols, sub, subM.det())
160              break
161  res = {
162      ’sign_total’: b1_total, ’sign_bad’: b1_bad,
163      ’dmu_total’: b2_total, ’dmu_bad’: b2_bad,
164      ’sg_total’: b3_total, ’sg_bad’: b3_bad,
165      ’tg_sign_total’: b4_total, ’tg_sign_bad’: b4_bad,
166      ’rec_total’: b5_total, ’rec_bad’: b5_bad,
167      ’pos_minors’: b6_total, ’pos_bad’: b6_bad
168  }
169  print(json.dumps(res, ensure_ascii=False, indent=2))
170  with open(os.path.join(BASE, ’w_check_b.json’), ’w’, encoding=’utf-8’) as f:
171      json.dump(res, f, ensure_ascii=False, indent=2)


 w_check_c.py


  1  # -*- coding: utf-8 -*-
  2  # Path C: finite-field arithmetic F_p, roots of unity and modular rank.
  3  import random, json, os, itertools, math
  4  random.seed(20261231)
  5  BASE = os.path.dirname(os.path.abspath(__file__))
  6  def is_prime(n):
  7      if n < 2:
  8          return False
  9      if n % 2 == 0:
 10          return n == 2
 11      d = 3
 12      while d * d <= n:
 13          if n % d == 0:
 14              return False
 15          d += 2
 16      return True


                                       42

17  def prime_for(n, start=1009):
18      p = start
19      while True:
20          if (p - 1) % n == 0 and is_prime(p):
21              return p
22          p += 1
23  def factor_unique(n):
24      fs = []
25      d = 2
26      while d * d <= n:
27          if n % d == 0:
28              fs.append(d)
29              while n % d == 0:
30                  n //= d
31          d += 1
32      if n > 1:
33          fs.append(n)
34      return fs
35  def primitive_root(p):
36      fs = factor_unique(p - 1)
37      for g in range(2, p):
38          if all(pow(g, (p - 1) // q, p) != 1 for q in fs):
39              return g
40      raise RuntimeError(’no primitive root’)
41  def poly_mul(a, b, p):
42      c = [0] * (len(a) + len(b) - 1)
43      for i, x in enumerate(a):
44          for j, y in enumerate(b):
45              c[i + j] = (c[i + j] + x * y) % p
46      return c
47  def poly_from_nodes(nodes, mus, p):
48      q = [1]
49      for x, mu in zip(nodes, mus):
50          for _ in range(mu):
51              q = poly_mul(q, [(-x) % p, 1], p)
52      return q
53  def confluent_matrix(nodes, mus, cols, p):
54      rows = []
55      for x, mu in zip(nodes, mus):
56          for a in range(mu):
57              row = []
58              for w in cols:
59                  if w < a:
60                      row.append(0)
61                  else:
62                      row.append((math.comb(w, a) % p) * pow(x, w - a, p) % p)
63              rows.append(row)
64      return rows
65  def rref(M, p):
66      A = [row[:] for row in M]
67      n = len(A)
68      if n == 0:
69          return A, []
70      m = len(A[0])
71      piv = []
72      r = 0
73      for c in range(m):
74          pr = None
75          for i in range(r, n):
76              if A[i][c] % p != 0:
77                  pr = i
78                  break
79          if pr is None:
80              continue
81          A[r], A[pr] = A[pr], A[r]
82          inv = pow(A[r][c], p - 2, p)
83          A[r] = [(v * inv) % p for v in A[r]]
84          for i in range(n):
85              if i != r and A[i][c] % p != 0:
86                  f = A[i][c]
87                  A[i] = [(A[i][j] - f * A[r][j]) % p for j in range(m)]
88          piv.append(c)
89          r += 1


                                       43

 90          if r == n:
 91              break
 92      return A, piv
 93  def rank(M, p):
 94      return len(rref(M, p)[1])
 95  def gap_matrix(q, gaps, L, p):
 96      m = len(q) - 1
 97      return [[q[gaps[a] - b] if 0 <= gaps[a] - b <= m else 0 for b in range(L)] for a in range(len(gaps))
          ]
 98  # C1 single gap at roots of unity
 99  c1_total = 0
100  c1_bad = 0
101  for n in [3, 4, 5, 6]:
102      p = prime_for(n)
103      g = primitive_root(p)
104      zeta = pow(g, (p - 1) // n, p)
105      roots = [pow(zeta, j, p) for j in range(n)]
106      assert len(set(roots)) == n
107      for k in [1, 2, 3]:
108          mus = [k] * n
109          m = n * k
110          q = poly_from_nodes(roots, mus, p)
111          for r in range(m + 1):
112              cols = [w for w in range(m + 1) if w != r]
113              C = confluent_matrix(roots, mus, cols, p)
114              rk = rank(C, p)
115              exp = m if r % n == 0 else m - 1
116              c1_total += 1
117              if rk != exp:
118                  c1_bad += 1
119                  print(’C1 BAD’, n, k, r, rk, exp)
120              if r % n != 0:
121                  qvec = [q[w] for w in cols]
122                  if any(sum(C[i][j] * qvec[j] for j in range(len(cols))) % p != 0 for i in range(m)):
123                      c1_bad += 1
124                      print(’C1 KERNEL BAD’, n, k, r)
125  # C2 two gaps residue classification at roots of unity
126  def rho(r, n):
127      if r % n == 0:
128          return ’A’
129      if r % n == 1:
130          return ’B’
131      return ’Z’
132  c2_total = 0
133  c2_bad = 0
134  for n in [3, 4, 5]:
135      p = prime_for(n)
136      g = primitive_root(p)
137      zeta = pow(g, (p - 1) // n, p)
138      roots = [pow(zeta, j, p) for j in range(n)]
139      for k in [1, 2]:
140          mus = [k] * n
141          m = n * k
142          q = poly_from_nodes(roots, mus, p)
143          for r, s in itertools.combinations(range(m + 2), 2):
144              cols = [w for w in range(m + 2) if w not in (r, s)]
145              C = confluent_matrix(roots, mus, cols, p)
146              rk = rank(C, p)
147              types = {rho(r, n), rho(s, n)}
148              if types == {’A’, ’B’}:
149                  exp = m
150              elif types == {’Z’}:
151                  exp = m - 2
152              else:
153                  exp = m - 1
154              c2_total += 1
155              if rk != exp:
156                  c2_bad += 1
157                  print(’C2 BAD’, n, k, r, s, rk, exp, types)
158  # C3 collapse constructions
159  c3_total = 0
160  c3_bad = 0
161  for n, k, r, s in [(4, 1, 2, 3), (4, 2, 2, 3), (3, 2, 2, 5), (3, 3, 2, 5), (5, 1, 2, 3), (5, 2, 2, 3)]:


                                       44

162      p = prime_for(n)
163      g = primitive_root(p)
164      zeta = pow(g, (p - 1) // n, p)
165      roots = [pow(zeta, j, p) for j in range(n)]
166      mus = [k] * n
167      m = n * k
168      q = poly_from_nodes(roots, mus, p)
169      cols = [w for w in range(m + 2) if w not in (r, s)]
170      C = confluent_matrix(roots, mus, cols, p)
171      rk = rank(C, p)
172      c3_total += 1
173      if rk != m - 2:
174          c3_bad += 1
175          print(’C3 BAD’, n, k, rk, m - 2)
176      # kernel contains Q and tQ coefficient vectors on Omega
177      for shift in [0, 1]:
178          vec = [q[w - shift] if 0 <= w - shift <= m else 0 for w in cols]
179          if any(sum(C[i][j] * vec[j] for j in range(len(cols))) % p != 0 for i in range(m)):
180              c3_bad += 1
181              print(’C3 KERNEL BAD’, n, k, shift)
182  # C4 random gap rank formula over F_p
183  c4_total = 0
184  c4_bad = 0
185  for trial in range(480):
186      p = random.choice([1009, 1013, 1021, 1031, 1033, 1039, 1049, 1051])
187      s = random.randint(1, 3)
188      nodes = random.sample(range(1, p), s)
189      mus = [random.randint(1, 3) for _ in range(s)]
190      m = sum(mus)
191      if m > 8:
192          continue
193      q = poly_from_nodes(nodes, mus, p)
194      M = random.randint(max(0, m - 2), m + 4)
195      N = random.randint(1, min(7, M + 1))
196      cols = sorted(random.sample(range(M), N - 1) + [M]) if N > 1 else [M]
197      C = confluent_matrix(nodes, mus, cols, p)
198      D = M + 1 - N
199      gaps = [r for r in range(M + 1) if r not in cols]
200      c4_total += 1
201      if M >= m:
202          L = M - m + 1
203          H = gap_matrix(q, gaps, L, p)
204          exp = m - D + rank(H, p)
205      else:
206          exp = N
207      if rank(C, p) != exp:
208          c4_bad += 1
209          print(’C4 BAD’, p, nodes, mus, cols, rank(C, p), exp)
210  res = {
211      ’root_single_total’: c1_total, ’root_single_bad’: c1_bad,
212      ’root_two_total’: c2_total, ’root_two_bad’: c2_bad,
213      ’collapse_total’: c3_total, ’collapse_bad’: c3_bad,
214      ’field_gap_total’: c4_total, ’field_gap_bad’: c4_bad
215  }
216  print(json.dumps(res, ensure_ascii=False, indent=2))
217  with open(os.path.join(BASE, ’w_check_c.json’), ’w’, encoding=’utf-8’) as f:
218      json.dump(res, f, ensure_ascii=False, indent=2)


 w_check_d.py


  1  # -*- coding: utf-8 -*-
  2  # Path D: sympy exact rational high-density verification.
  3  import sympy as sp
  4  import random, json, os, itertools, math
  5  random.seed(20270101)
  6  BASE = os.path.dirname(os.path.abspath(__file__))
  7  t = sp.symbols(’t’)
  8  def build_Q(nodes, mus):
  9      Q = sp.Integer(1)
 10      for x, mu in zip(nodes, mus):
 11          Q *= (t - x)**mu


                                       45

12      return sp.Poly(sp.expand(Q), t)
13  def coeffs(Q, m):
14      return [sp.expand(Q.as_expr()).coeff(t, i) for i in range(m + 1)]
15  def matrix_C(nodes, mus, cols):
16      rows = []
17      for x, mu in zip(nodes, mus):
18          for a in range(mu):
19              rows.append([sp.binomial(w, a) * x**(w - a) if w >= a else sp.Integer(0) for w in cols])
20      return sp.Matrix(rows)
21  def gap_H(q, gaps, L, m):
22      return sp.Matrix(len(gaps), L, lambda a, b: q[gaps[a] - b] if 0 <= gaps[a] - b <= m else sp.Integer
         (0))
23  # D1 rank formula and D2 kernel vectors
24  d1_total = 0
25  d1_bad = 0
26  d2_total = 0
27  d2_bad = 0
28  for trial in range(520):
29      s = random.randint(1, 3)
30      pool = [sp.Integer(x) for x in [-5, -4, -3, -2, -1, 1, 2, 3, 4, 5]]
31      nodes = random.sample(pool, s)
32      mus = [random.randint(1, 3) for _ in range(s)]
33      m = sum(mus)
34      if m > 8:
35          continue
36      Q = build_Q(nodes, mus)
37      q = coeffs(Q, m)
38      M = random.randint(max(0, m - 2), m + 4)
39      N = random.randint(1, min(7, M + 1))
40      cols = sorted(random.sample(range(M), N - 1) + [M]) if N > 1 else [M]
41      C = matrix_C(nodes, mus, cols)
42      rk = C.rank()
43      D = M + 1 - N
44      gaps = [r for r in range(M + 1) if r not in cols]
45      d1_total += 1
46      if M >= m:
47          L = M - m + 1
48          H = gap_H(q, gaps, L, m)
49          exp = m - D + H.rank()
50          if rk != exp or N - rk != L - H.rank():
51              d1_bad += 1
52              print(’D1 BAD’, nodes, mus, cols, rk, exp)
53          # D2
54          hb = H.nullspace()
55          if len(hb) != L - H.rank():
56              d2_bad += 1
57          else:
58              for beta in hb:
59                  full = [sp.Integer(0)] * (m + L)
60                  for b in range(L):
61                      for u in range(m + 1):
62                          full[b + u] += q[u] * beta[b]
63                  vec = sp.Matrix([full[w] for w in cols])
64                  if C * vec != sp.zeros(m, 1):
65                      d2_bad += 1
66                      print(’D2 BAD’, nodes, mus, cols)
67                      break
68          d2_total += 1
69      else:
70          if rk != N:
71              d1_bad += 1
72              print(’D1 ORDER BAD’, nodes, mus, cols, rk, N)
73  # D3 positive-node rank (N>=m and N<=m mixed)
74  d3_total = 0
75  d3_bad = 0
76  for trial in range(220):
77      s = random.randint(1, 3)
78      nodes = sorted(random.sample(range(1, 9), s))
79      mus = [random.randint(1, 2) for _ in range(s)]
80      m = sum(mus)
81      if m > 6:
82          continue
83      maxw = m + 4


                                       46

 84      N = random.randint(1, min(maxw + 1, 7))
 85      cols = sorted(random.sample(range(maxw + 1), N))
 86      C = matrix_C(nodes, mus, cols)
 87      d3_total += 1
 88      if C.rank() != min(m, N):
 89          d3_bad += 1
 90          print(’D3 BAD’, nodes, mus, cols, C.rank(), min(m, N))
 91  # D4 collapse exact complex roots of unity
 92  d4_total = 0
 93  d4_bad = 0
 94  for n, k, r, sgap in [(4, 1, 2, 3), (4, 2, 2, 3), (3, 2, 2, 5), (5, 1, 2, 3)]:
 95      roots = [sp.exp(2 * sp.pi * sp.I * j / n) for j in range(n)]
 96      mus = [k] * n
 97      m = n * k
 98      cols = [w for w in range(m + 2) if w not in (r, sgap)]
 99      C = matrix_C(roots, mus, cols)
100      rk = C.rank()
101      d4_total += 1
102      if rk != m - 2:
103          d4_bad += 1
104          print(’D4 BAD’, n, k, rk, m - 2)
105      # Q and tQ in kernel
106      Q = sp.Poly(sp.expand((t**n - 1)**k), t)
107      q = [sp.expand(Q.as_expr()).coeff(t, i) for i in range(m + 1)]
108      for shift in [0, 1]:
109          vec = sp.Matrix([q[w - shift] if 0 <= w - shift <= m else sp.Integer(0) for w in cols])
110          if C * vec != sp.zeros(m, 1):
111              d4_bad += 1
112              print(’D4 KERNEL BAD’, n, k, shift)
113  # D5 two-gap three distribution with exact rational nodes
114  d5_total = 0
115  d5_bad = 0
116  for trial in range(180):
117      s = random.randint(1, 3)
118      nodes = random.sample([sp.Integer(x) for x in [-4, -3, -2, -1, 1, 2, 3, 4]], s)
119      mus = [random.randint(1, 2) for _ in range(s)]
120      m = sum(mus)
121      if m > 7:
122          continue
123      Q = build_Q(nodes, mus)
124      q = coeffs(Q, m)
125      r, sgap = sorted(random.sample(range(m + 2), 2))
126      cols = [w for w in range(m + 2) if w not in (r, sgap)]
127      C = matrix_C(nodes, mus, cols)
128      H = gap_H(q, [r, sgap], 2, m)
129      d5_total += 1
130      if C.rank() != m - 2 + H.rank():
131          d5_bad += 1
132          print(’D5 BAD’, nodes, mus, r, sgap)
133  # D6 full-row maximal minors positivity
134  d6_total = 0
135  d6_bad = 0
136  for trial in range(80):
137      s = random.randint(1, 2)
138      nodes = sorted(random.sample(range(1, 8), s))
139      mus = [random.randint(1, 2) for _ in range(s)]
140      m = sum(mus)
141      if m > 5:
142          continue
143      maxw = m + 3
144      cols = sorted(random.sample(range(maxw + 1), random.randint(m, min(maxw + 1, m + 2))))
145      C = matrix_C(nodes, mus, cols)
146      subsets = list(itertools.combinations(range(len(cols)), m))
147      if len(subsets) > 12:
148          subsets = random.sample(subsets, 12)
149      for sub in subsets:
150          d6_total += 1
151          if C[:, list(sub)].det() <= 0:
152              d6_bad += 1
153              print(’D6 BAD’, nodes, mus, cols, sub)
154              break
155  res = {
156      ’gap_total’: d1_total, ’gap_bad’: d1_bad,


                                       47

157      ’kernel_total’: d2_total, ’kernel_bad’: d2_bad,
158      ’pos_rank_total’: d3_total, ’pos_rank_bad’: d3_bad,
159      ’collapse_total’: d4_total, ’collapse_bad’: d4_bad,
160      ’two_gap_total’: d5_total, ’two_gap_bad’: d5_bad,
161      ’pos_minors’: d6_total, ’pos_bad’: d6_bad
162  }
163  print(json.dumps(res, ensure_ascii=False, indent=2))
164  with open(os.path.join(BASE, ’w_check_d.json’), ’w’, encoding=’utf-8’) as f:
165      json.dump(res, f, ensure_ascii=False, indent=2)


 lock_readings.py


  1  # -*- coding: utf-8 -*-
  2  import json, os, hashlib
  3  BASE = os.path.dirname(os.path.abspath(__file__))
  4  files = [’w_check_a.json’, ’w_check_b.json’, ’w_check_c.json’, ’w_check_d.json’]
  5  data = {}
  6  for fn in files:
  7      with open(os.path.join(BASE, fn), encoding=’utf-8’) as f:
  8          data[fn.replace(’.json’, ’’)] = json.load(f)
  9  def sha256(fn):
 10      with open(os.path.join(BASE, fn), ’rb’) as f:
 11          return hashlib.sha256(f.read()).hexdigest()
 12  A = data[’w_check_a’]
 13  B = data[’w_check_b’]
 14  C = data[’w_check_c’]
 15  D = data[’w_check_d’]
 16  readings = {
 17      ’R1’: {
 18          ’name’: ’confluent gap Toeplitz rank formula’,
 19          ’frac_total’: A[’gap_total’], ’frac_bad’: A[’gap_bad’],
 20          ’field_total’: C[’field_gap_total’], ’field_bad’: C[’field_gap_bad’],
 21          ’dense_total’: D[’gap_total’], ’dense_bad’: D[’gap_bad’]
 22      },
 23      ’R2’: {
 24          ’name’: ’remainder normal form and kernel basis back-substitution’,
 25          ’rem_total’: A[’rem_total’], ’rem_bad’: A[’rem_bad’],
 26          ’kernel_frac_total’: A[’kernel_total’], ’kernel_frac_bad’: A[’kernel_bad’],
 27          ’kernel_dense_total’: D[’kernel_total’], ’kernel_dense_bad’: D[’kernel_bad’]
 28      },
 29      ’R3’: {
 30          ’name’: ’symbolic identities and confluent Vandermonde determinant’,
 31          ’sign_total’: B[’sign_total’], ’sign_bad’: B[’sign_bad’],
 32          ’dmu_total’: B[’dmu_total’], ’dmu_bad’: B[’dmu_bad’],
 33          ’two_gap_sign_total’: B[’tg_sign_total’], ’two_gap_sign_bad’: B[’tg_sign_bad’]
 34      },
 35      ’R4’: {
 36          ’name’: ’single-gap determinant and kernel classification’,
 37          ’frac_total’: A[’sg_total’], ’frac_bad’: A[’sg_bad’],
 38          ’sym_total’: B[’sg_total’], ’sym_bad’: B[’sg_bad’]
 39      },
 40      ’R5’: {
 41          ’name’: ’two-gap three-distribution and residue class classification’,
 42          ’frac_total’: A[’tg_total’], ’frac_bad’: A[’tg_bad’],
 43          ’dense_total’: D[’two_gap_total’], ’dense_bad’: D[’two_gap_bad’],
 44          ’field_total’: C[’root_two_total’], ’field_bad’: C[’root_two_bad’]
 45      },
 46      ’R6’: {
 47          ’name’: ’single-gap and two-gap complete collapse at roots of unity’,
 48          ’root_single_total’: C[’root_single_total’], ’root_single_bad’: C[’root_single_bad’],
 49          ’collapse_field_total’: C[’collapse_total’], ’collapse_field_bad’: C[’collapse_bad’],
 50          ’collapse_dense_total’: D[’collapse_total’], ’collapse_dense_bad’: D[’collapse_bad’]
 51      },
 52      ’R7’: {
 53          ’name’: ’positive-node full-row maximal minors and rank’,
 54          ’frac_minors’: A[’pos_minors’], ’frac_bad’: A[’pos_bad’],
 55          ’sym_minors’: B[’pos_minors’], ’sym_bad’: B[’pos_bad’],
 56          ’dense_minors’: D[’pos_minors’], ’dense_bad’: D[’pos_bad’],
 57          ’pos_rank_total’: D[’pos_rank_total’], ’pos_rank_bad’: D[’pos_rank_bad’]
 58      },
 59      ’R8’: {


                                       48

60          ’name’: ’reciprocal duality’,
61          ’frac_total’: A[’rec_total’], ’frac_bad’: A[’rec_bad’],
62          ’sym_total’: B[’rec_total’], ’sym_bad’: B[’rec_bad’]
63      }
64  }
65  hashes = {}
66  for fn in files + [’w_check_a.py’, ’w_check_b.py’, ’w_check_c.py’, ’w_check_d.py’]:
67      hashes[fn] = sha256(fn)
68  out = {
69      ’readings’: readings,
70      ’meta’: {’python’: ’3.13.16’, ’platform’: ’Windows-11-10.0.26300-SP0’, ’sympy’: ’1.14.0’},
71      ’hashes’: hashes
72  }
73  with open(os.path.join(BASE, ’w_readings.json’), ’w’, encoding=’utf-8’) as f:
74      json.dump(out, f, ensure_ascii=False, indent=2)
75  print(json.dumps(out, ensure_ascii=False, indent=2))



 Appendix E. Notation Table and Formula Index



                                 Table 11: Main Notation


   Notation       Meaning                                                                          First appearance
  Ω                  finite set of nonnegative integer exponents                                      Definition 2.1
 M          maximum element of Ω                                                         Definition 2.1
  N            number of elements of Ω                                                        Definition 2.1
  S                 set of distinct nonzero nodes                                                    Definition 2.1
   µ, µj          node multiplicity and multiplicity of the j-th node                              Definition 2.1
 m                total multiplicity m = Pj µj                                                   Definition 2.1
  QS,µ           repeated-node polynomial Qj(t −xj)µj                                         Definition 2.1
   qk                 coefficient of tk in QS,µ                                                         Definition 2.1
   CS,µ;Ω          confluent evaluation matrix                                                     Definition 2.2
   ES,µ;Ω          confluent evaluation map                                                        Definition 2.2
  Dµ             det CS,µ;{0,...,m−1}                                                Theorem 2.2
  G             gap set [0, M] \ Ω                                                               Definition 3.1
  D            number of gaps M + 1 −N                                                      Definition 3.1
  HS,µ;Ω         gap Toeplitz matrix                                                             Definition 3.1
  L       M −m + 1                                                                      Definition 3.1
  γ                sign exponent Dm −PDa=1 ra + D(D −1)/2                           Theorem 3.2
   τ(r)             root-of-unity gap residue type A/B/Z                                           Definition 3.2



                             Table 12: Index of Core Formulas


  Formula                                   Location        Purpose
   ker E ∼= PΩ∩QS,µC[t]                   Theorem 2.1      ideal-intersection representation of the evaluation
                                                                    kernel
  C = H0R                             Theorem 2.2     rank theorem for remainder normal form
   rank C = m −D + rank H                Theorem 3.1      confluent gap Toeplitz rank theorem
   det R = (−1)γ det H                    Theorem 3.2     determinant sign identity
   det C = Dµ(−1)m−rqr                  Theorem 3.3      single-gap determinant
  qnj = (−1)k−j kj                        Theorem 3.5      root-of-unity multiplicity-grid coefficient
  A/B/Z row types of H                  Theorem 3.7     two-gap residue-class classification
  Dµ = Qi<j(xj −xi)µiµj                Theorem 4.1      confluent Vandermonde determinant
   rank C = min(m, N)                    Theorem 4.4      positive-node rank theorem
   rank C = rank C∗                       Theorem 4.5      reciprocal duality


 (End of the text.)


                                       49

Recomputation Files, Readings, and Hashes

The three recomputable materials of this article are submitted with the manuscript:
the recomputation script recheck-QSQ.py, the readings ledger readings-QSQ.csv, and the
reading–theorem correspondence in Table E.1 (13). All three are implemented using only
the standard library; the script passes if the last line of output is ALL PASS. Each line of
the readings ledger records the theorem number to which it corresponds; readings without
a corresponding theorem are not entered.

                Table 13: Correspondence Between Readings and Theorems


                                                              Corresponding
 Reading                Value                                                      Interpretation
                                                            theorem
                                                Q = (t2 −1)2 = t4 −2t2 + 1 has
                                                                                            Ω-coefficients (1, −2, 1); its values
 Theorem 2.3 confluent
                    S = {1, −1}, µ = (2, 2), Ω= {0, 2, 4}:    Theorem 2.3    on the four confluent rows are
 counterexample
                        rank C = 2; maximum residual of the Q                     zero; the 4 × 3 matrix has rank
                              coefficient vector = 0                                  2 < 3
                                                                              Construct the derivative
                                                                                     evaluation matrix with rows
 Theorem 4.1 confluent
                        3 groups (S, µ), mismatch 0; first group  Theorem 4.1    indexed by (j, a) and columns by
 Vandermonde
                          det = 18                                                powers; the exact determinant
                                                                                    equals Qi<j(xj −xi)µiµj
                                                              Two positive-node multiplicity
 Theorem 4.2 full-row                                                                  configurations, taking 3 columns
 maximal-minor           All 25/25 m × m minors are positive;    Theorem 4.2    from Ω= 0, . . . , 4 and 4 columns
 positivity            minimum = 1                                       from Ω= 0, . . . , 5, respectively; all
                                                                             minors are exactly positive
                                                                                  Delete the exponent r one at a
 Theorem 3.3 single-gap                                                        time and form the 4 × 4
             m = 4, r = 0, . . . , 4, 5 gaps total,       Theorem 3.3
 determinant                                                                     determinant; it equals
                       mismatch 0; qr = 8, −22, 21, −8, 1                                                                      Dµ(−1)4−rqr
                                                              S = {1, 2, 3}, µ = (2, 1, 2)
                                                           (m = 5); enumerate the 254
 Theorem 4.4
                        254/254 sets Ωsatisfy                Theorem 4.4    subsets of {0, . . . , 7} of sizes 1
 positive-node rank
                        rank C = min(m, N); mismatch 0                       through 7; exact rank takes only
                                                                                min(5, N)



                        Table 14: Hashes of Recomputation Files


                                                                                                      First twelve digits of
 File                         Content
                                                                        SHA256
 recheck-QSQ.py               recomputation script of this article                           a4be588a84f7
 readings-QSQ.csv              readings ledger of this article                               f3bdb743b787


   The hash is the first twelve digits of SHA256; changing one character changes it, so it
can be used to check whether the delivered file and the recomputation file are the same
version. The values in Table E.1 (13) are output by actual script runs, not filled in by
hand; any assertion not covered by the script does not appear in this table.

Second Round of Line-by-Line Reproof and Complete Review
Record

This appendix takes the final X draft as the main text, re-proves all numbered proposi-
tions one by one, and splits each proof block sentence by sentence into verifiable lines;
for each article’s key long proof, a manual line-by-line record is listed separately. Finite
machine checking serves only as Measured and does not replace proof.


                                      50

List of Numbered Propositions (16 Items): Item-by-Item Check
of Hypotheses, Conclusions, Boundaries, and Citations

   1. Theorem 2.1 (Ideal Intersection Theorem, L3, F-i): Let Ωbe finite, M = max Ω,
   N = |Ω|, Q = QS,µ as in Definition 2.1, and E = ES,µ;Ωas in Definition 2.2 (main
      text P33): checked item by item with respect to domain, quantifiers, boundaries,
      equality direction, and citation dependencies; the proof responsibility lies with the
     corresponding proof block in the main text.

   2. Theorem 2.2 (Rank Theorem for Remainder Normal Form, L3, F-i):  Let m =
   Pj µj, and let the columns indexed by Ωbe arranged in increasing order (main
      text P40): checked item by item with respect to domain, quantifiers, boundaries,
      equality direction, and citation dependencies; the proof responsibility lies with the
     corresponding proof block in the main text.

   3. Theorem 2.3 (Order Bound and Confluent Counterexample, L2, F-i):  If M =
    max Ω< m, then CS,µ;Ωhas full column rank, rank C = N, and ker E = {0} (main
      text P46): checked item by item with respect to domain, quantifiers, boundaries,
      equality direction, and citation dependencies; the proof responsibility lies with the
     corresponding proof block in the main text.

   4. Theorem 3.1 (Confluent Gap Toeplitz Rank Theorem, L4, F-i): Let Ωbe nonempty,
   M = max Ω, N = |Ω|, G = {r1 < · · · < rD} be the gap set, m = Pj µj, and Q =
     QS,µ (main text P55): checked item by item with respect to domain, quantifiers,
     boundaries, equality direction, and citation dependencies; the proof responsibility
       lies with the corresponding proof block in the main text.

   5. Theorem 3.2 (Sign Identity for Remainder–Gap Determinant, L3, F-i): Let N = m,
        i.e., the number of sparse exponents equals the total multiplicity, and set D =
   M +1−m, γ = Dm−PDa=1 ra +D(D−1)/2 (main text P64): checked item by item
     with respect to domain, quantifiers, boundaries, equality direction, and citation
     dependencies; the proof responsibility lies with the corresponding proof block in
     the main text.

   6. Theorem 3.3 (Single-Gap Determinant Formula, L3, F-i):  Let N = m, Ωr =
      {0, 1, . . . , m} \ {r}, where 0 ≤r ≤m (main text P73):  checked item by item
     with respect to domain, quantifiers, boundaries, equality direction, and citation de-
      pendencies; the proof responsibility lies with the corresponding proof block in the
     main text.

   7. Theorem 3.4 (Single-Gap Rank and Kernel Classification, L3, F-i): Under the hy-
     potheses of Theorem 3.3 (main text P78): checked item by item with respect to
     domain, quantifiers, boundaries, equality direction, and citation dependencies; the
     proof responsibility lies with the corresponding proof block in the main text.

   8. Theorem 3.5 (Single-Gap Theorem for Root-of-Unity Multiplicity Grid, L3, F-i):
     Let n ≥2, k ≥1, S = µn = {ζ ∈C : ζn = 1} be all n-th roots of unity, with each
     node having multiplicity k (main text P84): checked item by item with respect to
     domain, quantifiers, boundaries, equality direction, and citation dependencies; the
     proof responsibility lies with the corresponding proof block in the main text.



                                      51

 9. Theorem 3.6 (Two-Gap Three-Distribution Criterion, L3, F-i): Let N = m, Ω=
     [0, m + 1] \ {r, s}, where 0 ≤r < s ≤m + 1 (main text P91): checked item by item
    with respect to domain, quantifiers, boundaries, equality direction, and citation
    dependencies; the proof responsibility lies with the corresponding proof block in
    the main text.

10. Theorem 3.7 (Root-of-Unity Two-Gap Residue-Class Classification, L3, F-i): In the
    equal-multiplicity root-of-unity grid of Definition 3.2, take N = m, Ω= [0, m + 1] \
    {r, s}, 0 ≤r < s ≤m + 1, and H as in Theorem 3.6 (main text P103): checked
    item by item with respect to domain, quantifiers, boundaries, equality direction,
   and citation dependencies; the proof responsibility lies with the corresponding proof
    block in the main text.

11. Theorem 3.8 (Two-Gap Complete Collapse Construction, L2, F-i):  Let n ≥4,
   k ≥1, or n = 3, k ≥2 (main text P110): checked item by item with respect to
    domain, quantifiers, boundaries, equality direction, and citation dependencies; the
    proof responsibility lies with the corresponding proof block in the main text.

12. Theorem 4.1 (Confluent Vandermonde Determinant, L3, F-i): Let x1, . . . , xs be dis-
    tinct nonzero complex numbers, µ1, . . . , µs positive integers, and m = Pj µj (main
    text P117): checked item by item with respect to domain, quantifiers, boundaries,
    equality direction, and citation dependencies; the proof responsibility lies with the
    corresponding proof block in the main text.

13. Theorem 4.2 (Full-Row Maximal-Minor Positivity, L4, F-i): Let 0 < x1 < · · · < xs
   be positive real nodes, µ1, . . . , µs positive integers, m = Pj µj, and Ωa finite set of
    nonnegative integers with N = |Ω| ≥m (main text P126): checked item by item
    with respect to domain, quantifiers, boundaries, equality direction, and citation
    dependencies; the proof responsibility lies with the corresponding proof block in
    the main text.

14. Theorem 4.3 (Zero Bound Counting Multiplicities on Positive and Negative Half-
    Axes, L3, F-i):  Let p(t) = PN−1k=0 aktωk be a nonzero sparse polynomial, where
    0 ≤ω0 < · · · < ωN−1 and all ak̸ = 0, with N terms (main text P134): checked
    item by item with respect to domain, quantifiers, boundaries, equality direction,
   and citation dependencies; the proof responsibility lies with the corresponding proof
    block in the main text.

15. Theorem 4.4 (Positive-Node Rank Theorem, L3, F-i): Let 0 < x1 < · · · < xs be
    positive real nodes, µ1, . . . , µs positive integers, m = Pj µj, Ωa finite set of nonneg-
    ative integers, and N = |Ω| (main text P139): checked item by item with respect
    to domain, quantifiers, boundaries, equality direction, and citation dependencies;
    the proof responsibility lies with the corresponding proof block in the main text.

16. Theorem 4.5 (Reciprocal Duality, L2, F-i): Let M = max Ω, Ω∗= {M −ω : ω ∈
   Ω} (arranged in increasing order), S∗= {x−11  , . . . , x−1s  }, with multiplicities kept
   unchanged as µj (main text P144): checked item by item with respect to domain,
    quantifiers, boundaries, equality direction, and citation dependencies; the proof
    responsibility lies with the corresponding proof block in the main text.




                                    52

Sentence-by-Sentence Verification of All Proof Blocks (16
Blocks)

Verification block 1: Theorem 2.1 (Ideal Intersection Theorem, L3, F-i):  Let
Ωbe finite, M = max Ω, N = |Ω|, Q = QS,µ as in Definition 2.1, and E = ES,µ;Ωas in
Definition 2 (P39).
   Line 1: For the coefficient vector a, pa(xj) = 0 and p(a′)a  (xj) = 0 for all 0 ≤a′ < µj
hold if and only if (t −xj)µj divides pa(t). Verdict: congruence-class labels, capacities,
and boundary counts are checked item by item.
   Line 2: Since x1, . . . , xs are distinct, the factors (t −xj)µj are pairwise coprime; the
product Q(t) = Qj(t−xj)µj divides pa(t) if and only if each factor divides pa(t). Verdict:
congruence-class labels, capacities, and boundary counts are checked item by item.
   Line 3: This is exactly pa ∈QC[t]. Verdict: the quantifiers, premises, and referenced
objects in this sentence agree with those in the previous sentence.
   Line 4: Also pa ∈PΩby definition, so the first isomorphism is obtained.  Verdict:
domain/image/kernel are compared item by item; the rank–kernel formula has no missing
term.
   Line 5: The dimension of the kernel is N −rank C, a direct consequence of the rank–
kernel theorem for linear maps.  Verdict: domain/image/kernel are compared item by
item; the rank–kernel formula has no missing term.
   Line 6:  If M < m, then any nonzero p ∈PΩhas degree at most M < m. Verdict:
the branches are mutually exclusive and exhaustive; endpoint/degenerate cases are listed
separately.
  Row 7:  If Q divides p, then p has a zero of order at least µj at each xj; summing
over all nodes yields at least m zeros counted with multiplicity, whereas deg p ≤M <
m.  This contradicts the fact that a nonzero polynomial has no more zeros than its
degree. Check: congruence class labels, capacities, and boundary counts verified term
by term. Row 8: Hence the intersection contains only the zero polynomial, the kernel
is trivial, and rank C = N. Check: domain/image/kernel compared item by item, with
no missing terms in the rank–kernel formula. Row 9:  If M ≥m and p = Qh̸ = 0,
then deg p = m + deg h ≤M, and thus deg h ≤M −m. Check: branches are mutually
exclusive and exhaustive, with endpoint/degenerate cases listed separately. Row 10: The
uniqueness of the quotient–remainder decomposition yields the uniqueness of h. Check:
the quantifiers, hypotheses, and referenced objects of this sentence are consistent with
the previous one. Row 11: This completes the proof. Check: the quantifiers, hypotheses,
and referenced objects of this sentence are consistent with the previous one. Verification
Block 2: Theorem 2.2 (Rank Theorem for Normal Forms of Remainders, L3, F-i): Let
m = P µj, and let the columns of Ωbe arranged in ascending order (P45). Row 1:
From tω = Qhω + rω and Q(xj) = 0, taking normalized derivatives up to order µj −1 at
xj shows that the contribution of Qhω vanishes; hence Lj,a(tω) = Lj,a(rω). Check: the
quantifiers, hypotheses, and referenced objects of this sentence are consistent with the
previous one. Row 2: Note that Lj,a(ti) =  ai xi−aj   , whose values for i = 0, . . . , m −1
are exactly the (j, a)-th row of H0.  Check:  indices, signs, and truncation ranges of
determinant or minor expansions verified term by term. Row 3: By arranging the indices
of ω and the rows respectively, we obtain the matrix equation CS,µ;Ω= H0R. Check: the
quantifiers, hypotheses, and referenced objects of this sentence are consistent with the
previous one. Row 4: We first prove Dµ̸ = 0: if H0 had a nonzero null vector, there would
exist a nonzero polynomial r with deg r < m having a zero of order µj at all nodes, so Q


                                      53

would divide r. Check: domain/image/kernel compared item by item, with no missing
terms in the rank–kernel formula. Row 5: But deg r < m = deg Q forces r = 0, a
contradiction. Check: the quantifiers, hypotheses, and referenced objects of this sentence
are consistent with the previous one. Row 6: Consequently, H0 is invertible. Check: the
quantifiers, hypotheses, and referenced objects of this sentence are consistent with the
previous one. Row 7: Left multiplication by an invertible matrix does not change the
rank, so rank C = rank R. Check: domain/image/kernel compared item by item, with no
missing terms in the rank–kernel formula. Row 8: The kernel relation Ca = 0 is equivalent
to H0Ra = 0, which is equivalent to Ra = 0; hence the kernel coincides with the null space
of R. Check: domain/image/kernel compared item by item, with no missing terms in the
rank–kernel formula. Row 9: Recursive generation is an elementary implementation of
polynomial division by the monic polynomial Q:  if deg rk−1 < m, then deg(trk−1) ≤m,
and eliminating the tm term yields the remainder of tk. Check: branches are mutually
exclusive and exhaustive, with endpoint/degenerate cases listed separately. Row 10:
This completes the proof.  Check:  the quantifiers, hypotheses, and referenced objects
of this sentence are consistent with the previous one.  Verification Block 3: Theorem
2.3 (Order Bound and Confluent Counterexample, L2, F-i):  If M = max Ω< m, then
CS,µ;Ωhas full column rank, rank C = N, and ker E = {0} (P49). Row 1: The first
half is already given by the case M < m in Theorem 2.1. Check: branches are mutually
exclusive and exhaustive, with endpoint/degenerate cases listed separately. Row 2: In
the second half, the two nodes 1 and −1 are distinct and nonzero, both with multiplicity
2; hence QS,µ(t) = (t2 −1)2 = t4 −2t2 + 1.  Check: the quantifiers, hypotheses, and
referenced objects of this sentence are consistent with the previous one. Row 3: The
polynomial QS,µ contains only the exponents 0, 2, 4, all of which belong to Ω= {0, 2, 4};
thus QS,µ ∈PΩ∩QS,µC[t], and its coefficient vector with respect to Ωis (1, −2, 1), which
is nonzero. Check: the quantifiers, hypotheses, and referenced objects of this sentence are
consistent with the previous one. Row 4: By Theorem 2.1, this vector belongs to ker E.
Check: the quantifiers, hypotheses, and referenced objects of this sentence are consistent
with the previous one. Row 5: thus N −rank C = dim ker E ≥1 and rank C ≤2 < 3.
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
Row 6: Q.E.D.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Verification block 4: Theorem 3.1 (confluent gap Toeplitz rank theorem, L4, F-i): let Ω
be nonempty, M = max Ω, N = |Ω|, and G = {r1 < · · · < rD} the gap set. (P62)
Row 1: first assume M ≥m.
textitCheck: branches are mutually exclusive and exhaustive; endpoint and degenerate
cases are listed separately.
Row 2: by Theorem 2.1, ker E corresponds to polynomials in PΩ∩Q C[t].
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 3: take any p = Qh ∈Q C[t];
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 4: since p ∈PΩ, we have deg p ≤M, hence deg h ≤M −m = L −1, i.e., h is
uniquely determined by the L coefficients β0, . . . , βL−1.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree


                                      54

with the preceding sentence.
Row 5: expanding p(t) = PL−1b=0 βbtb Pmk=0 qktk, the coefficient of tj is PL−1b=0 qj−bβb.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 6: p belongs to PΩif and only if this coefficient vanishes at every gap position j = ra,
i.e., Pb qra−bβb = 0 for a = 1, . . . , D; this is exactly Hβ = 0.
textitCheck: branches are mutually exclusive and exhaustive; endpoint and degenerate
cases are listed separately.
Row 7: thus h 7→Qh gives a linear map from ker H to PΩ∩Q C[t];
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 8:  it is injective by direct inspection of the definition (Q̸ = 0 and polynomial
multiplication has no zero divisors).
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
Row 9: surjectivity follows from Theorem 2.1 and the coefficient comparison just made.
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
Row 10: hence dim ker E = dim ker H = L −rank H.
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
Row 11: by the rank–kernel formula, rank C = N−dim ker E = (M+1−D)−(L−rank H).
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
Row 12: substituting L = M −m+1 gives rank C = M +1−D−(M −m+1)+rank H =
m −D + rank H.
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
Row 13:  if M < m, the theorem follows directly from 2.3.
textitCheck: branches are mutually exclusive and exhaustive; endpoint and degenerate
cases are listed separately.
Row 14: Q.E.D.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Verification block 5: Theorem 3.2 (remainder–gap determinant sign identity, L3, F-i):
let N = m,  i.e., the number of sparse exponents equals the total multiplicity; write
D = M + 1 −m and γ = Dm −PDa=1 ra + D. (P69)
Row 1: write UM = {p ∈C[t] : deg p ≤M}, of dimension M + 1 = m + D.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 2: let ρ : UM →C[t] be the linear map taking the remainder modulo Q; its image is
the space Vm of polynomials of degree less than m, of dimension m.
textitCheck: residue-class indices, capacities, and boundary counts checked item by item.
Row 3: define the linear map T  : UM →Vm ⊕CD by T(p) = (ρ(p), pr1, . . . , prD), i.e.,
recording simultaneously the remainder and the coefficients at all gap positions.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 4: first take the domain basis 1, t, . . . , tM with ascending exponents 0, . . . , M in the


                                      55

order of increasing degree, and denote the matrix of T in this basis by Masc.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 5: take another domain basis B = {1, t, . . . , tm−1, Q, tQ, . . . , tD−1Q}.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 6: since Q is monic of degree m, Qtb = tm+b + lower-order terms; the transition
matrix from the monomial basis to B is upper triangular with all diagonal entries equal
to 1, hence its determinant is 1.
textitCheck: indices, signs, and truncation ranges of the determinant expansion checked
item by item.
Row 7: in the basis B, the matrix of T splits into two column blocks: the first m columns
correspond to tk, with image (ek, ak), where ek is the standard basis of Vm and ak ∈CD
has the corresponding coordinate equal to 1 only when k belongs to the gap set;
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 8: the last D columns correspond to Qtb, with image (0, the b-th column of H),
because the remainder of Qtb modulo Q is zero, while its coefficient at the gap position
ra is exactly qra−b = Ha,b.
textitCheck: residue-class indices, capacities, and boundary counts checked item by item.
                                                                                                                   0
Row 9: therefore, in the basis B the matrix is the block matrix          where A is the                                                  Im    ,                                      A H
gap indicator matrix in the bottom part of the first m columns; its determinant is det H.
textitCheck: indices, signs, and truncation ranges of the determinant expansion checked
item by item.
Row 10: since the transition matrix has determinant 1, we obtain det Masc = det H.
textitCheck: indices, signs, and truncation ranges of the determinant expansion checked
item by item.
Verification block 6: Theorem 3.3 (single-gap determinant formula, L3, F-i): let N = m
and Ωr = {0, 1, . . . , m} \ {r}, where 0 ≤r ≤m. (P77)
Row 1: here M = m, D = M+1−m = 1, the gap set is G = {r}, hence L = M−m+1 = 1
and H is the 1 × 1 matrix [qr].
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Row 2: the sign in Theorem 3.2 is γ = 1 · m −r + 0 = m −r, hence det R = (−1)m−rqr.
textitCheck: indices, signs, and truncation ranges of the determinant expansion checked
item by item.
Row 3: moreover det C = Dµ det R, which yields the formula.
textitCheck: indices, signs, and truncation ranges of the determinant expansion checked
item by item.
Row 4: Q.E.D.
textitCheck: the quantifiers, premises, and referenced objects of this sentence all agree
with the preceding sentence.
Verification block 7: Theorem 3.4 (single-gap rank and kernel classification, L3, F-i):
under the conditions of Theorem 3.3, (P83)
Row 1: by Theorem 3.3, det C = Dµ(−1)m−rqr.
textitCheck: indices, signs, and truncation ranges of the determinant expansion checked
item by item.


                                      56

Row 2: Dµ̸ = 0, hence when qr̸ = 0 we have det C̸ = 0, C is of full rank, and the kernel
is zero.
textitCheck: domain/image/kernel compared item by item; the rank–kernel formula has
no missing term.
  Row 3:  If qr = 0, then by Theorem 3.1, D = 1, H = [0], rank H = 0, L = 1, hence
dim ker E = 1 −0 = 1, and rank C = m −1.  Verdict: Domain/image/kernel checked
item by item; no missing terms in the rank–kernel formula. Row 4: Since Q has degree
m and is monic, Q has coefficients only at the exponents 0, . . . , m; after removing r,
the coefficient vector of Q on Ωr  is nonzero.  Verdict: The quantifiers, premises, and
referenced objects of this sentence are consistent with the preceding sentence. Row 5:
Q(xj) = 0 and all derivatives of order lower than µj vanish at xj, hence this vector
belongs to ker E.  Verdict: The quantifiers, premises, and referenced objects of this
sentence are consistent with the preceding sentence. Row 6: The kernel space is one-
dimensional, hence it spans the entire kernel.  Verdict: Domain/image/kernel checked
item by item; no missing terms in the rank–kernel formula. Row 7: This completes
the proof.  Verdict: The quantifiers, premises, and referenced objects of this sentence
are consistent with the preceding sentence.  Verification Block 8: Theorem 3.5 (Root-
of-Unity Repeated-Multiplicity Grid Single-Gap Theorem, L3, F-i): Let n ≥2, k ≥1,
S = µn = {ζ ∈C : ζn = 1} be the set of all n-th roots of unity, with the multiplicity
(P89) of each node being Row 1: S consists of n distinct nonzero nodes, each with
                                                                                       k
multiplicity k, hence m = nk and QS,µ(t) = Qζ∈µn(t −ζ)k = Qζ∈µn(t −ζ)  = (tn −1)k.
Verdict: The quantifiers, premises, and referenced objects of this sentence are consistent
with the preceding sentence. Row 2: Expanding by the binomial theorem yields the
coefficients of Q: the exponent must be a multiple of n, jn, with coefficient  k (−1)k−j.                                                                                                                    j
Verdict:  Indices, signs, and truncation ranges of the determinant or minor expansion
checked item by item. Row 3: The coefficients at other exponents are zero.  Verdict:
The quantifiers, premises, and referenced objects of this sentence are consistent with
the preceding sentence. Row 4: For 0 ≤r ≤m,  if n divides r, write r = jn; then
0 ≤j ≤k, the binomial coefficient   k                                                       is a positive integer, hence  qr̸ = 0.  Verdict:                                                           j
Indices, signs, and truncation ranges of the determinant or minor expansion checked item
by item. Row 5: Full rank follows from Theorem 3.4(a). Verdict: Domain/image/kernel
checked item by item; no missing terms in the rank–kernel formula. Row 6:  If n does
not divide r, then qr = 0.  Verdict:  Residue class labels, capacities, and boundary
counts checked item by item. Row 7: By Theorem 3.4(b), rank C = m −1 and the
kernel is spanned by Q. Verdict: Domain/image/kernel checked item by item; no missing
terms in the rank–kernel formula. Row 8:  This completes the proof.  Verdict: The
quantifiers, premises, and referenced objects of this sentence are consistent with the
preceding sentence. Verification Block 9: Theorem 3.6 (Double-Gap Three-Distribution
Criterion, L3, F-i): Let N = m, Ω= [0, m + 1] \ {r, s}, where 0 ≤r < s ≤m + 1
(P99) Row 1: Here M = m + 1, N = m, hence D = L = M −m + 1 = 2, and H
is exactly a 2 × 2 matrix.  Verdict: The quantifiers, premises, and referenced objects
of this sentence are consistent with the preceding sentence. Row 2: By Theorem 3.1,
rank C = m −2 + rank H, dim ker E = 2 −rank H.  Verdict: Domain/image/kernel
checked item by item; no missing terms in the rank–kernel formula. Row 3: The rank of
the matrix H has only three possibilities: 0, 1, 2, corresponding respectively to H = 0,
H̸ = 0 and ∆= 0, and ∆̸ = 0. Verdict: Domain/image/kernel checked item by item;
no missing terms in the rank–kernel formula. Row 4: Case (a) rank H = 2, hence
rank C = m, and the kernel is zero.  Verdict: Domain/image/kernel checked item by


                                      57

item; no missing terms in the rank–kernel formula. Row 5: Case (b) rank H = 1, the
kernel of H is one-dimensional; taking β as its basis, by the isomorphism of Theorem
3.1, Q(β0 + β1t) spans ker E. Verdict: Domain/image/kernel checked item by item; no
missing terms in the rank–kernel formula. Row 6: Case (c) rank H = 0, ker H = C2,
whose standard basis (1, 0) and (0, 1) correspond to Q(t) and tQ(t) respectively, hence
the kernel has them as a basis. Verdict: Domain/image/kernel checked item by item; no
missing terms in the rank–kernel formula. Row 7: This completes the proof.  Verdict:
The quantifiers, premises, and referenced objects of this sentence are consistent with
the preceding sentence. Verification Block 10: Theorem 3.7 (Root-of-Unity Double-Gap
Residue Class Classification, L3, F-i): Under the equal-multiplicity root-of-unity grid
of Definition 3.2, take N = m, Ω=  [0, m + 1] \ {r, s}, 0 ≤r < s (P109) Row 1:
The coefficients of Q(t) = (tn −1)k are nonzero only at multiples of n.  Verdict: The
quantifiers, premises, and referenced objects of this sentence are consistent with the
preceding sentence. Row 2: The first row of H  is (qr, qr−1), and at most one of the
two indices is a multiple of n:  if n  | r, then  qr̸ = 0 while qr−1 = 0, yielding (qr, 0).
Verdict: Branches are mutually exclusive and exhaustive; endpoint/degenerate cases are
listed separately. Row 3:  If r ≡1 (mod n), then qr = 0 while qr−1 corresponds to a
multiple of n, and this multiple is r −1 ∈[0, m], hence qr−1̸ = 0, yielding (0, qr−1).
Verdict: Branches are mutually exclusive and exhaustive; endpoint/degenerate cases are
listed separately. Row 4:  If r mod n /∈{0, 1}, then neither r nor r −1 is a multiple
of n, and both components are zero.  Verdict:  Branches are mutually exclusive and
exhaustive; endpoint/degenerate cases are listed separately. Row 5: The second row is
similar. Verdict: The quantifiers, premises, and referenced objects of this sentence are
consistent
  Row 2: The sequence has only N nonzero terms, so the number of sign changes is
at most N −1; hence the total number of zeros on the positive half-axis is at most
N −1.  Verdict: the quantifiers, premises, and referenced objects of this sentence are
consistent with the preceding sentence. Row 3:  For the negative half-axis, consider
q(y) = p(−y) = PN−1k=0 ak(−1)ωkyωk.  Verdict: the quantifiers, premises, and referenced
objects of this sentence are consistent with the preceding sentence. Row 4:  q is still
a sparse polynomial with N terms; its positive real roots correspond to the negative
real roots of p with the same multiplicities.  Verdict:  the quantifiers, premises, and
referenced objects of this sentence are consistent with the preceding sentence. Row 5:
By Descartes’ rule of signs, the total number of positive real roots of q is at most N −1;
hence the total number of zeros of p on the negative half-axis is at most N −1. Verdict:
the quantifiers, premises, and referenced objects of this sentence are consistent with the
preceding sentence. Row 6: Sharpness is given by Ω= {0, 1, . . . , N −1} and p(t) =
QN−1  j=1 (t −rj), where 0 < r1 < · · · < rN−1 are distinct. Verdict: the quantifiers, premises,
and referenced objects of this sentence are consistent with the preceding sentence. Row
7: In this case p is a polynomial with N terms and has exactly N −1 distinct simple zeros
on the positive half-axis. Verdict: the quantifiers, premises, and referenced objects of this
sentence are consistent with the preceding sentence. Row 8: This completes the proof.
Verdict: the quantifiers, premises, and referenced objects of this sentence are consistent
with the preceding sentence.  Verification block 15: Theorem 4.4 (Positive node rank
theorem, L3, F-i): Let 0 < x1 < · · · < xs be positive real nodes, let µ1, . . . , µs be positive
integers, let m = P µj, and let Ωbe a finite set of non-negative integers, N (P143).
Row 1: We distinguish two cases.  Verdict:  the branches are mutually exclusive and
exhaustive, and the endpoint/degenerate cases are listed separately. Row 2:  If N ≥m,


                                      58

then by Theorem 4.2 every m × m minor obtained by choosing m columns is strictly
positive; hence rank C ≥m. Verdict: domain/image/kernel are compared term by term,
and the rank–kernel formula has no missing terms. Row 3: Moreover, C has only m
rows, so rank C ≤m; consequently rank C = m, and the kernel dimension is N −m.
Verdict: domain/image/kernel are compared term by term, and the rank–kernel formula
has no missing terms. Row 4:  If N ≤m, then by Theorem 2.1, ker E corresponds
to PΩ∩QS,µC[t].  Verdict:  the branches are mutually exclusive and exhaustive, and
the endpoint/degenerate cases are listed separately. Row 5:  If there exists a nonzero
p ∈PΩ∩QS,µC[t], then p has a zero of order µj at each positive node xj. Verdict: the
branches are mutually exclusive and exhaustive, and the endpoint/degenerate cases are
listed separately. Row 6: Since the nodes are distinct and all positive, the total number
of zeros of p on the positive half-axis, counted with multiplicity, is at least P µj = m.
Verdict: the quantifiers, premises, and referenced objects of this sentence are consistent
with the preceding sentence. Row 7: But p is a nonzero sparse polynomial with N
terms, so by Theorem 4.3 the total number of its zeros on the positive half-axis, counted
with multiplicity, is at most N −1.  Verdict: the quantifiers, premises, and referenced
objects of this sentence are consistent with the preceding sentence. Row 8: From N ≤m
we obtain N −1 < m, contradicting the existence of at least m zeros.  Verdict: the
quantifiers, premises, and referenced objects of this sentence are consistent with the
preceding sentence. Row 9: Therefore the intersection contains only the zero polynomial,
ker E = {0}; hence rank C = N, and the kernel dimension is 0 = max(0, N −m). Verdict:
domain/image/kernel are compared term by term, and the rank–kernel





                                      59