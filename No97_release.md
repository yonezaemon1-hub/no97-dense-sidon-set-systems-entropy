---
title: Exponential Growth and Entropy Bounds for Dense Sidon Set Systems
author: Ryutaro Yonezu
date: "Research No.97 — v1.0 — Published 2026-12-09"
lang: en
---

DOI: <https://doi.org/10.5281/zenodo.24995390>

Copyright © 2026 Ryutaro Yonezu. All rights reserved.

# Abstract
Let $M_{r}$ be the stabilized maximum of a Sidon system of subsets with fixed deficit $r$, as defined in companion No.96 (v1.0, DOI 10.5281/zenodo.24982050). We derive coding-based lower bounds and entropy upper bounds. Writing $Q=15\cdot 3^{13}$, our final bounds are

$$\frac{\log_2(2^{161}Q^{20})}{3460}\leq\liminf_{r\to\infty}\frac{\log_2 M_r}{r}\leq\limsup_{r\to\infty}\frac{\log_2 M_r}{r}\leq\frac{46372129}{100000000}.$$

The lower endpoint is approximately 0.188216203; the upper endpoint is exactly 0.46372129. The lower proof transfers a classical cancellative-prefix/constant-weight suffix alteration through a weight-sensitive embedding into dense set systems. The upper proof uses common anchors, side-count grouping, an entropy cover, and an input-entropy constraint. An explicit finite-field construction gives $M_{r} \ge  2^{\lfloor (r+2)/6\rfloor}$. A tagged binary-adder-code product and an obstruction to untagged composition are also given. Neither existence of the limiting rate nor optimality of the constants is established. Numerical inequalities in the asymptotic proofs are certified by rational arithmetic; bounded computations supplement, but do not replace, the analytic arguments. Classical coding and entropy methods are not claimed new.

# 1. Foundations and elementary bounds

For definitions and notation, see Appendix A. The theorem and lemma numbers are retained from the audited research record.
Definitions, stabilization, exact quotient, monotonicity and endpoint restriction are reproduced in Appendix A as No.96 dependencies; see the published No.96 v1.0, DOI 10.5281/zenodo.24982050, sections 1–4. The structural results and finite extremal values are results of No.96. The elementary counting bound (Theorem 4) below is shared from No.96.

## Theorem 4 (general counting upper bound)
At $N\ge 5r$ take disjoint left/right input fringes of length $2r$. For any $A,B$, let $p$ be the total holes of A and $B$ within the left fringe, $q$ within the right fringe. Then $p+q\le 2r$. Every left fringe sum $s\ge p$ is present by the same representation argument, since all relevant positions lie in that fringe; similarly right missing sums have index $<q$. Let $l$ and $t$ be one plus the greatest missing index on each fringe, or 0 if no missing index. Then $l+t\le 2r$. The number of possible missing masks of length $l$ is $f(0)=1$ and $f(l)=2^{l-1}$ for $l\ge 1$. Their generating function is $(1-z)/(1-2z)$. The number of ordered pairs with $l+t\le 2r$ is the coefficient of $z^{2r}$ in $(1-z)/(1-2z)^2$, namely $(r+1)4^{r}$. This is an upper bound on possible labels, not an equality claim. Since a family of size $m$ needs $m(m+1)/2$ distinct labels,
$$M_{r} \le  \lfloor (\sqrt{1+8(r+1)4^{r}}-1)/2\rfloor.$$
The finite label-enumeration refinements are left to No.96, Section 3; they are not needed for the asymptotic results here.

## Theorem 5 (union-code embedding and exponential lower bound)
Let $t=\lfloor (r+1)/2\rfloor$. Take any family $U$ of subsets of $\{0,\ldots ,t-1\}$ with distinct unordered pair unions, self-pairs included. For each $U$ define $A_{U}$ to contain 0, to contain $t+i$ if and only if $i$ belongs to $U$, and to contain every other position of $I_{N}$ except $1,\ldots ,t-1$ and enough extra holes at positions $\ge 2t$ to make exactly $r$ holes. This is possible at $N\ge 3r+2$, because the specified holes number $2t-1-|U|\le r$, and there are sufficient positions $\ge 2t$. On $[t,2t-1]$, the only possible representations in $A_{U}+A_{V}$ use a zero summand, since the smallest positive present summand is $\ge t$. Hence the restriction is exactly $t+(U\cup V)$. Distinct pair unions yield distinct sumsets. This embeds the classical union-separable code problem (including singleton unions); the union-code concept is prior art, not claimed novel.

For completeness, choose $m$ independent uniformly random subsets of $[t]$. For two distinct unordered index pairs with repetitions allowed, the probability that their OR bits agree on one coordinate is at most $3/4$: two disjoint two-element pairs give $5/8$; two overlapping two-element pairs give $3/4$; a singleton compared to a pair sharing its index gives $3/4$; a disjoint singleton vs pair or two different singletons gives $1/2$. Independence across coordinates gives probability at most $(3/4)^{t}$. The number of comparisons is $\binom{m(m+1)/2}{2}<m^{4}$ for $m\ge 2$. Taking $m=\lfloor (4/3)^{t/4}\rfloor$ makes the union bound strictly below 1 ($m=1$ trivial). Thus
$$M_{r} \ge  \lfloor (4/3)^{\lfloor (r+1)/2\rfloor/4}\rfloor.$$
In particular $M_{r}$ grows exponentially in $r$ in the lower-bound sense and is $2^{\Theta (r)}$ using Theorem 4. No optimal exponential rate is claimed. This elementary union bound is standard; the application via the dense sumset embedding is the claim under study.

## Theorem 6 (two-fringe embedding of binary adder codes)
Let $C$ be a family of binary words of length $t\ge 1$ such that coordinatewise integer sums of unordered pairs of words (including self-pairs) are distinct. If $r\ge 3t-2$ and $N\ge 3r+2$, then $F_{N-r}(N)\ge |C|$.

**Proof.** For $w \in  C$, keep positions 0 and $N-1$. Delete the left positions $1,\ldots ,t-1$ and the right positions $N-2,\ldots ,N-t$. In the left block $t,\ldots ,2t-1$ keep $t+i$ exactly when $w_{i}=1$; in the reflected right block keep $N-1-(t+i)$ exactly when $w_{i}=0$. Thus the two gaps and two variable blocks use exactly $2(t-1)+t=3t-2$ holes, irrespective of $w$. Put the remaining $r-(3t-2)$ holes at consecutive positions starting at $2t$. The two boundary blocks are disjoint and these additional holes fit between them: $N-4t \ge  r-(3t-2)$ follows from $N\ge 3r+2$ and $t\le 2r$. Keep every other position. The resulting $A_{w}$ has exactly $N-r$ elements. For $s=t,\ldots ,2t-1$, the only representations of $s$ as a sum of two elements of $A_{w}$ and $A_{v}$ use a zero summand, since every positive present element is at least $t$. Consequently the left output block reads $w \mathbin{\mathrm{OR}}  v$. Reflecting both input sets gives the right output block as ($\mathrm{NOT}\,  w$) OR ($\mathrm{NOT}\,  v$), i.e. NOT ($w \mathbin{\mathrm{AND}}  v$). The two output blocks are disjoint. Together these recover $w \mathbin{\mathrm{AND}}  v$ and $w \mathbin{\mathrm{OR}}  v$, hence the coordinatewise integer sum. Distinct unordered codeword pairs therefore give distinct full sumsets, including self-pairs. $\square$

## Corollary 7 (explicit finite-field construction)
For every $r\ge 1$,

$$M_{r} \ge  2^{\lfloor (r+2)/6\rfloor}.$$

**Proof.** Put $m=\lfloor (r+2)/6\rfloor$. For $m=0$ take any one set. Otherwise take a binary vector-space basis of $\mathrm{GF}(2^{m})$, identify each field element with its $m$ coordinates, and use the 2m-bit word $w(x)=(x,x^{3})$. Suppose two unordered word pairs have identical coordinatewise integer sums. Reducing $\bmod  2$ gives $s=x+y$ and $c=x^{3}+y^{3}$ in the field. If $s=0$ then $x=y$; the integer coordinate sums recover x directly by dividing the first $m$ coordinates by 2. If $s\ne 0$, the characteristic-two identity $c=s^{3}+sxy$ determines $xy=(c+s^{3})/s$. The polynomial $Z^2+sZ+xy$ has precisely the original unordered roots (distinct in this case). Thus the words form a binary adder code with self-pairs distinguished. Apply Theorem 6 with $t=2m$: $3t-2=6m-2\le r$. $\square$

The graph of the classical $x^{3}$ APN function is a known weak Sidon set in an elementary abelian 2-group; see L. Babai and V.T. Sos, *Sidon Sets in Groups and Induced Subgraphs of Cayley Graphs*, European J. Combin. 6 (1985), 101–114, DOI <https://doi.org/10.1016/S0195-6698(85)80001-9> (bibliographic metadata and construction confirmed through publisher/index excerpts; not a complete literature review). See also <https://doi.org/10.3934/amc.2021064> on APN functions and Sidon sets. Neither that field construction nor binary adder codes themselves are claimed new. The two-fringe transfer into fixed-deficit Sidon set systems is the result under investigation. This constructive bound implies $\liminf_{r\to\infty}  \log_2 (M_{r})/r \ge  1/6$, compared with the earlier lower-rate certificate $\log_2 (4/3)/8$. The elementary counting bound gives $\limsup_{r\to\infty}(\log_2 M_r)/r\le 1$. No optimal rate is claimed. For small $r$ use the maximum of all available lower bounds, not the algebraic bound alone.

# 2. Constant-weight union codes

## Theorem 11 (weight-sensitive embedding)
Let $U$ be a family of binary words of length $t$ and common weight $w$, whose coordinatewise OR for unordered pairs including self-pairs is injective. For $r\ge 2t-w-1$ and $N\ge 3r+2$ (also $t\ge 1$, $r\ge 1$), there exists an r-hole Sidon set system of size $|U|$. Keep 0, delete $1,\ldots ,t-1$, keep $t+i$ iff word bit $i$ is 1, and put the remaining $r-(2t-w-1)$ holes at successive positions starting at $2t$. Keep all other positions. The specified hole count is $t-1+t-w$; there is enough room for the extra holes since $N\ge 3r+2$ and $t\le r+1$. No positive present element below $t$ exists, so in $[t,2t-1]$ the sumset of any two such sets is exactly the OR of their words, translated by $t$. Distinct unordered pairs have distinct outputs. $\square$ This refines the earlier transfer by exploiting weight; union codes themselves are classical.

## Theorem 12 (elementary alteration bound)
For $t=3m$, $w=m$, let $B=\binom{3m}{m}$. Choose $K=\lceil 2^{9m/10}\rceil$ independent uniformly random weight-m words (with repetitions at sampling). The binomial distribution with probability $1/3$ has a mode at $m$, so $B \ge  (27/4)^{m}/(3m+1)$. The bad events are repeated words, two distinct pairs sharing one index with equal OR, and disjoint pairs with equal OR. Once repetitions are removed, a self-pair cannot collide with a distinct pair: both distinct weight-m words would have to be subsets of the single weight-m word. Two self-pairs cannot collide unless the words are equal.

For a shared-index collision $A \mathbin{\mathrm{OR}}  B = A \mathbin{\mathrm{OR}}  C$, the allowed coordinate configurations have generating polynomial $f(x,y,z)=1+yz+x(1+y)(1+z)$ where x marks the weight of A, $y$ and $z$ mark $B$,C. The number of ordered triples is the coefficient of $x^my^mz^m$ in $f^{3m}$. Nonnegative coefficients bound this by $f(1/4,2/3,2/3)^{3m}/[(1/4)(2/3)^{2}]^{m}$. Here $f=77/36$ and the denominator base is $1/9$. Dividing by $B^{3}$ gives collision probability $\le (3m+1)^{3} a_{3}^{m}$, $a_{3}=456533/1594323$. For a disjoint-pair collision $A \mathbin{\mathrm{OR}}  B=C \mathbin{\mathrm{OR}}  D$, the allowed polynomial at all variables equal to $y$ is $1+(2y+y^{2})^{2}$. Using $y=1/2$ gives $41/16$ and coefficient bound with factor $16^{m}$. Dividing by $B^{4}$ gives probability $\le (3m+1)^{4} a_{4}^{m}$, $a_{4}=68921/531441$. These bounds include coincident words, which does not invalidate the union bound over distinct index patterns.

Expected number of bad events is $O(K^2/B+K^3(3m+1)^3a_3^m+K^4(3m+1)^4a_4^m)$. Divide by $K$: it tends to zero because $(27/4)^{10}>2^{9}$, $a_{3}^{5}\cdot 2^{9}<1$, and $a_{4}^{10}\cdot 2^{27}<1$ (exact integer comparisons in `V15/verify_growth.py`). Hence for all sufficiently large $m$ there is a sample with fewer than $K/2$ bad events. Delete one word index from each bad event (deletions cannot introduce any such event). At least $K/2$ distinct words remain and all unordered pair ORs including self-pairs are distinct. Theorem 11 at $r=5m-1$ yields $M_{5m-1}\ge 2^{9m/10-1}$ for all sufficiently large $m$. Monotonicity from Lemma 8, with $m=\lfloor (r+1)/5\rfloor$, gives

$$\liminf _{r\to \infty } \log_2 (M_{r})/r \ge  9/50 = 0.18.$$

This improves the previous explicit $1/6$ asymptotic coefficient, but the new proof is existential and does not supply a practical explicit lower bound at small $r$ or a constructive family of that rate. Retain the finite-field bound for all $r$. No assertion that 0.18 is optimal. Finite collision counts independently checked against exact combinatorial formulas at $m=1..4$; small greedily generated constant-weight examples and their full sumsets checked. These checks do not establish the asymptotic rate without the proof.

# 3. Endpoint entropy bound

## Theorem 13 (endpoint entropy)
Let $h(q)=-q \log_2  q-(1-q)\log_2 (1-q)$, with the continuous endpoint convention. Define

$$\beta=\max_{0<q\le1}\frac{h(q)}{2\sqrt{q}}\approx0.8114396048<203/250.$$

For a Sidon family of $m$ sets with both endpoints present, deficit $r$, choose $A,B$ uniformly and independently from the family. Work at $N\ge 5r+2$ by Theorem 9. The unordered pair $\{A,B\}$ is determined by $A+B$, so the entropy (in bits) is exactly $H(A+B)=2 \log_2  m-(1-1/m)$: the ordered pair is uniform, and conditional on its sumset the ordering has two equally likely choices for different members and one for identical members. Let $p_{i}$ be the hole probability at input fringe position $i$ (both ends reflected as appropriate), and $q_{i}$ the probability that the corresponding output sum is missing. If output $s$ in the left fringe is missing, then $s$ must be absent from both A and $B$, since 0 is in both. For the right fringe reflect the argument at $N-1$. Independence gives $q_{i}\le p_{i}^{2}$. The central sums are deterministically present. The two input fringes of length $2r$ are disjoint, so $\sum _{i} p_{i}\le r$. By entropy subadditivity and the definition of $\beta$, $H(A+B)\le \sum _{i} h(q_{i})\le 2 \beta  \sum _{i} \sqrt{q_{i}}\le 2 \beta  r$. Therefore

$$2\log_2 H_r-(1-1/H_r)\le2\beta r,\qquad H_r\le2^{\beta r+1/2}.$$

For $r=0$ the latter also holds as $H_{0}=1$. Partition any general r-hole family into types $(a,b)$. A type with $s=a+b$ has at most $H_{r-s}$ members after translation, by Theorem 10. Summing over $s=0,\ldots,r$ ($s+1$ types) gives

$$M_r\le\sqrt{2}\,2^{\beta r}\sum_{s=0}^r(s+1)2^{-\beta s}\le\frac{\sqrt{2}}{(1-2^{-\beta})^2}2^{\beta r}.$$

Hence $\limsup_{r\to\infty}  \log_2 (M_{r})/r \le  \beta  < 0.812$, improving the previous exponent 1. This entropy argument does not imply an asymptotic limit or matching bounds. $\square$

## Certification of the entropy constant
For $q\ge 1/2$ the ratio is decreasing. On $(0,1/2)$, its derivative has sign $f(q)=-q \ln  q+(1+q)\ln (1-q)$. Here $f(0+)=0$, $f$ is positive for sufficiently small $q$, $f(1/2)<0$, and $f''(q)=-1/q-1/(1-q)-2/(1-q)^{2}<0$. Thus there is exactly one positive zero on $(0,1/2)$, the maximum. The rational log series in `V15/verify_growth.py` bounds $\ln  x$ with $z=(x-1)/(x+1)$, $\sum  2 z^{2k+1}/(2k+1)$, and absolute remainder $\le 2|z|^{2n+1}/[(2n+1)(1-z^{2})]$. It certifies the root lies between 0.24148 and 0.24149, $\sqrt{q}>0.4914$, and $h(0.24149)/(2\cdot 0.4914)<203/250$. Monotonicity of $h$ in this bracket gives a certified upper constant, not just a floating point estimate. Integer power comparisons yield $H_{5}\le 23$, $H_{6}\le 41$. Shannon entropy and subadditivity are standard, not new results. The application to dense Sidon systems is under novelty investigation.

# 4. Tagged products and composition obstructions

## Theorem 14 (binary adder-code composition)
Let $C,D$ be binary adder codes of lengths $t,u$ and sizes $m,n\ge 2$, where unordered coordinatewise integer sums including self-pairs are unique. The untagged concatenation $C\times D$ fails: for distinct $c,c'$ and $d,d'$, the pairs $((c,d),(c',d'))$ and $((c,d'),(c',d))$ have the same integer sum. More generally any independent pair-output concatenation loses this alignment. This is a structural obstruction to the naive direct product, not to all possible dense-set constructions.

Put $\ell=\lceil\log_2\max(m,n)\rceil$ and injectively index $C,D$ by elements $i,j$ of $\mathrm{GF}(2^{\ell })$. Append the $\ell$ binary coordinates of the field element $ij$ to the concatenation. The first two blocks of a sum recover the unordered pair of $C$ words and unordered pair of $D$ words. If either pair repeats, alignment is unique. Otherwise the two possible alignments have distinct field tag sums: $ij+i'j'-(ij'+i'j)=(i-i')(j-j') \ne 0$. The coordinatewise integer tag sum determines the field sum by reduction $\bmod  2$. Thus the tagged code has size $mn$ and length $t+u+\ell$ and is an adder code. By Theorem 6 it embeds into a dense Sidon system with deficit $3(t+u+\ell )-2$, and all greater deficits via monotonicity. $\square$

For any binary tag of $\ell$ bits correcting the full Cartesian product in this way, fix distinct $i,i'$. The differences of their tags at each $j$ must be distinct vectors in $\{-1,0,1\}^{\ell }$; otherwise the two rectangle pairs collide in every block. Thus $n\le 3^{\ell }$, and symmetrically $m\le 3^{\ell }$, so $\ell\ge\lceil\log_3\max(m,n)\rceil$. Constant tag length cannot fix arbitrarily large full Cartesian products of this form. Nine finite tests (both input field dimensions 1..3) reproduce untagged collisions and verify every tagged code pair sum and dense full sumset, including a 64-member product. The finite-field arithmetic and elementary rectangle identity are standard. This theorem concerns binary adder codes and their embedding, not arbitrary extremal dense Sidon systems. It does not prove a product inequality for $M_{r}$ at additive deficit with constant overhead.

# 5. Initial growth-rate bounds

Combining Theorems 12 and 13 gives

$$0.18 \le  \liminf_{r\to\infty}  \log_2 (M_{r})/r \le  \limsup_{r\to\infty}  \log_2 (M_{r})/r \le  \beta  < 0.812.$$

The elementary interval $[1/6,1]$ is narrowed at both ends. $M_{r+s}\ge M_{r} M_{s}$ is already false for $r=s=1 (M_{2}=5<9)$, and $M_{r+s+1}\ge M_{r} M_{s}$ is also false there $(M_{3}=7<9)$. These counterexamples do not exclude a general fixed overhead $c\ge 2$ or another near-supermultiplicative inequality. The tagged code construction has logarithmic overhead in code sizes; it does not establish Fekete's hypothesis. Existence of the limiting exponent remains open. No claim of a proof via Fekete's lemma.

## Evidence and scope
The finite $M_{1}=3$, $M_{2}=5$, $M_{3}=7$ used to refute zero/one overhead general product inequalities are computer-assisted results established in No.96; a shared small-instance replay is included only for that dependency. The tagged composition is for binary adder codes, not arbitrary dense Sidon systems. The asymptotic rate lower bound 0.18 is existential, not a practical explicit construction at that rate. The parent finite profile search and aggregate bounds M4–M6 are not claims of this paper.

# 6. Multi-anchor entropy cover

## Theorem 15 (multi-anchor finite bound)
For integers $r\ge 1$ and $k\ge 1$, with $\beta$ as in Theorem 13,

$$M_{r} \le  \binom{r+2}{2} \binom{r+k-1}{k-1}^{2} 2^{r/2+\beta \cdot r/k+1/2}.$$

In particular $\limsup _{r\to \infty } \log_2 (M_{r})/r \le  1/2$, and $\log_2 M_r\le r/2+O(\sqrt{r\log(r+2)})$.

**Proof.** First consider $H_{r}$ on $I_{N}$, with $N$ arbitrarily large by shared stabilization (take $N\ge 4r+2k+2$). Partition a Sidon family according to its first $k$ present elements on each side, reflecting the right side. Each tuple $D$ contains 0 and has maximum $\le r+k-1$. There are at most $\binom{r+k-1}{k-1}^{2}$ groups. Within one nonempty group of size $m$, choose $A,B$ independently uniformly. Let $L=2r$. Central sum positions are always present. On each reflected fringe write $Y_{s}$ for the missing-sum indicator at $0\le s<L$. Positions $s<\max  D$ are deterministic since every input element at or below $s$ is fixed by the group; replace these indicators by zero. Set $Y_{s}=0$ for $s\ge L$. Retain the remaining indicators; their joint entropy equals that of the full sumset, because all omitted indicators are deterministic. Use one such construction on each side.

For each side and $i=0,\ldots ,L-1$ define $W_i=(Y_{i+d}:d\in D)$, and $p_i=\Pr(i\text{ absent from }A)$ in that side's coordinates. If any component of $W_{i}$ is 1, then $i$ is absent from both A and $B$: otherwise $i+d$ is realized using the common present anchor $d$ in the opposite set. Thus $u_i=\Pr(W_i\text{ nonzero})\le p_i^2$ by independence. A nonzero vector has at most $2^{k}-1$ values. Splitting entropy by the indicator of a nonzero vector gives $H(W_i)\le h(u_i)+u_i\log_2(2^k-1)\le2\beta\sqrt{u_i}+ku_i\le(2\beta+k)p_i$. This also holds at $u_{i}=0$ and $k=1$.

Every retained coordinate $s$ belongs to exactly $k$ windows, indexed by $i=s-d$ for $d \in  D$, all in $[0,L-1]$ because $s\ge \max  D$ and $s<L$. The standard entropy covering inequality (Shearer's inequality) therefore gives $k H(A+B)\le \sum _{\text{both sides},i} H(W_{i})$. For completeness, order the retained coordinates. Expand each window entropy by the chain rule, and bound each conditional entropy below by conditioning on all earlier retained coordinates. Each such term is counted $k$ times; deterministic coordinates do not affect entropy. This proves the covering inequality without any independence assumption among output bits. The two input fringes are disjoint and $\sum  p_{i}\le r$. Hence $H(A+B)\le(1+2\beta/k)r$. The Sidon property gives $H(A+B)=2 \log_2  m-(1-1/m)$, so $m\le 2^{r/2+\beta \cdot r/k+1/2}$. Multiply by the number of groups to bound $H_{r}$.

For general $M_{r}$ partition into endpoint types $(a,b)$ using the shared endpoint type cap. Put $r'=r-a-b$. The preceding $H_{r'}$ bound is nondecreasing as a function of $r'$ and also bounds $H_{0}=1$. There are $\binom{r+2}{2}$ types. This proves the stated finite bound. For fixed $k$, the binomial factors are polynomial in $r$; taking limsup gives $\le 1/2+\beta /k$. Let $k$ tend to $\infty$ after taking limsup to get $\le 1/2$. Alternatively take $k=\max (1,\lfloor \sqrt{r/\log_2 (r+2)}\rfloor)$ in the finite bound and use $\binom{r+k-1}{k-1}\le (r+k)^{k}$ to obtain the stated sublinear error. $\square$

This is an upper bound only. It does not establish existence of a limiting rate or that $1/2$ is optimal. The earlier finite constant-factor estimate in Theorem 13 can be stronger at small $r$ and remains available. Shearer's inequality is standard; see Entropy Methods in Combinatorics, ICM 2026, DOI <https://doi.org/10.1137/25M180874X>. The proposed contribution is the common-anchor grouping and application to the sumset fringe. No novelty or priority claim is certified.

# 7. Optimized constant-weight alteration

## Theorem 16
$$\liminf _{r\to \infty } \log_2 (M_{r})/r \ge  59/325 = 0.1815384615\ldots.$$

**Proof.** Use Theorem 11 and the alteration method of Theorem 12, but take $t=8m$, $w=3m$. Let $B_{m}=\binom{8m}{3m}$, $B=8^{8}/(3^{3}\cdot 5^{5})$. The binomial distribution with probability $3/8$ has a mode at $3m$; thus $B_{m}\ge B^{m}/(8m+1)$. Sample $K=\lceil 2^{59m/25}\rceil$ independent uniformly chosen weight-3m words. Shared-index OR collision polynomial is $f(x,y)=1+y^{2}+x(1+y)^{2}$ (the two equal-weight variables are evaluated at $y$); disjoint collision polynomial is $g(z)=1+(2z+z^{2})^{2}$. Coefficient bounding at $x=4/13$, $y=8/11$, $z=22/43$ gives respective collision probabilities at most $(8m+1)^{3} a_{3}^{m}$ and $(8m+1)^{4} a_{4}^{m}$, where $a_{3}=f(x,y)^{8}/(x^{3}\cdot y^{6}\cdot B^{3})$, $a_{4}=g(z)^{8}/(z^{12}\cdot B^{4})$. These rational evaluations are upper bounds on coefficients with nonnegative terms. The exact inequalities $B^{25}>2^{59}$, $a_{3}^{25}\cdot 2^{118}<1$, $a_{4}^{25}\cdot 2^{177}<1$ are checked by integer arithmetic in `V17/verify_refinement.py`. Thus the expected number of repeated words and shared/disjoint pair collisions divided by $K$ tends to zero, by the same event counting as Theorem 12. Remove one index per bad event; at least $K/2$ words remain for sufficiently large $m$. Self-pairs cannot collide with distinct pairs because of common weight. Theorem 11 embeds these words with deficit $2t-w-1=13m-1$. For arbitrary large $r$ use $m=\lfloor (r+1)/13\rfloor$ and shared monotonicity. Taking liminf yields $(59/25)/13=59/325$. $\square$

This existential bound is a modest improvement over $9/50$ and does not replace the explicit finite-field construction. The rational parameters were selected by numerical optimization, but the validity of the bound depends only on the displayed exact comparisons, not on that optimization or any claim of optimality.

## Interim bounds and verification
$59/325 \le  \liminf_{r\to\infty}  \log_2 (M_{r})/r \le  \limsup_{r\to\infty}  \log_2 (M_{r})/r \le  1/2$. The limit and constant-overhead composition remain open; Theorem 14 is unchanged. The geometric checks enumerate all within-group unordered pairs of endpoint-containing sets for $r=1,2,3$ at $N=4r+9$ and $k=1,2,3,4$, including repetitions. Window implication and coverage checks are discrete; the empirical entropy checks are floating-point sanity tests only. Exact rational inequalities and coefficient counts are separately checked.  

# 8. Cancellative-prefix hybrid construction

## Theorem 17 (hybrid lower bound)
Define $Q=15\cdot 3^{13}=23914845$ and $G=2^{16}\cdot Q^{2}$. Then

$$\liminf _{r\to \infty } \log_2 (M_{r})/r \ge  \log_2 (G)/346 = 0.187927185577\ldots  > 1879/10000 > 59/325.$$

This is an existential result. In particular, the earlier lower bound is improved, but the lower rate remains below $1/5$. The prefix family and the hybrid alteration approach are classical: Shearer (1996), and Coppersmith and Shearer (1998), Theorem 4. Here we specialize their approach to the hole budget in Theorem 11, choose different parameters, and give an exact rational certificate for the resulting dense-set lower bound. No novelty is claimed for the underlying union-free construction or its alteration method.

**Prefix lemma (standard cancellative construction with an energy upper bound).** For an integer $l\ge 2$ partition $3l$ coordinates into $l$ triplets. Choose one special triplet fully; choose one element of each other triplet, labeled 0,1,2, with the sum of these labels zero modulo 3. There are $q_{l}=l\cdot 3^{l-2}$ words, each of weight $l+2$. Call the family $P_{l}$. It is cancellative, meaning $A \cup  B=A \cup  C$ implies $B=C$ for $A,B,C \in  P_{l}$. Indeed if $B,C$ choose different special triplets then their symmetric difference has two elements in each of those two triplets. If they choose the same special triplet and are distinct, the parity constraint forces their labels to differ on at least two ordinary triplets. In either case their symmetric difference cannot be contained in A, which contains more than one element in only one triplet. Equality of the unions would require exactly that containment.

Let $E_{l}$ count ordered quadruples $(A,B,C,D) \in  P_{l}^{4}$ with $A \cup  B=C \cup  D$, allowing repeated words. Then $E_{l} \le  (l+2l(l-1))\cdot 15^{l-2}$. If $A,B$ have the same special triplet, the union has just one full triplet, so all four special positions agree ($l$ choices). On an ordinary triplet, the ordered equal-union quadruple has 3 possibilities for a singleton union and 12 for a two-element union. Choose the labels on $l-2$ ordinary triplets (15 choices each); each word's final label is forced by its own parity. Dropping the requirement that the final union agrees gives the bound $l\cdot 15^{l-2}$. Otherwise the union has exactly two full triplets. The special positions of $A,B$ can be chosen in $l(l-1)$ ways, and $C,D$ choose those positions in either order. On all $l-2$ other triplets there are at most 15 choices per triplet. In each word its ordinary label in the other full triplet is forced by its parity. Thus there are at most $2l(l-1)\cdot 15^{l-2}$ quadruples in this case. $\square$

**Hybrid construction and event counting.** For an integer $m\ge 1$, take the product of $2m$ copies of $P_{15}$ on disjoint blocks. Prefixes have length $90m$, weight $34m$, number $L=Q^{2m}$, and ordered quadruple energy at most $E^{2m}$, where $E=435\cdot 15^{13}$. The product is cancellative coordinatewise. For each of the $L$ prefixes, independently sample $K=2^{16m}$ suffixes, uniformly with replacement from the weight-40m binary words of length $120m$. View these $LK$ samples as indexed objects, even when repeated. Every concatenated word has length $210m$ and weight $74m$. The following three bad-event counts suffice:

- Close pairs: distinct indices with identical prefix and suffix symmetric difference of size at most $30m$ (including duplicate words). There are at most $L\cdot K^{2}$ possible ordered index pairs. Delete one index per event.
- Shared-index collisions: three distinct indices $A,B,C$ with $A \cup  B=A \cup  C$ and with suffix symmetric difference of $B,C$ greater than $30m$. Prefix cancellativity forces the prefixes of $B,C$ to coincide. There are at most $L^{2}\cdot K^{3}$ possible ordered index triples. Delete one index per event. After close-pair deletion any surviving shared-index collision necessarily has this large difference, hence was counted here.
- Disjoint-pair collisions: four distinct indices with equal pair unions. The prefix quadruples have at most $E^{2m}$ possibilities, and suffix index choices at most $K^{4}$ per quadruple. Delete one index per event.

These events can be counted on the original samples; deleting indices cannot introduce new equalities between surviving pairs. Constant weight ensures that after duplicate removal a self-pair cannot collide with a pair of different words, since both words would have to be subsets of the same word of equal weight. Two self-pairs cannot collide. Thus after the three deletions every unordered pair union, self-pairs included, is distinct.

**Exact probability bounds.** Let $B_0=27/4$ and $b_{m}=\binom{120m}{40m}$. The binomial distribution with parameter $1/3$ has a mode at $40m$, so $b_{m} \ge  B_0^{40m}/(120m+1)$. Write $a_{2},a_{3},a_{4}$ for the following rational numbers. In each polynomial a variable marks the weight of a suffix word, and when present $z$ marks the symmetric-difference size. Evaluate the weight variables at positive rational values and bound a nonnegative coefficient by the polynomial value divided by the corresponding monomial. For the close-event sum, evaluate $z<1$: all included terms have $z^{d} \ge  z^{30m}$. For the large-distance triple-event sum use $z>1$, so $z^{d} \ge  z^{30m}$. These bounds apply to the sum of all included coefficients, not just a single distance.

1. For a close pair the one-coordinate polynomial is $f_{2}(y,z)=1+y^{2}+2yz$. Choose $y=49/79,z=16/43$. Set $a_2=f_2^{120}/(y^{80}z^{30}B_0^{80})$. The probability is at most $(120m+1)^{2}\cdot a_{2}^{m}$.
2. For $A \mathbin{\mathrm{OR}}  B=A \mathbin{\mathrm{OR}}  C$, mark A by x and $B,C$ by $y$, and mark their disagreement by $z$. The polynomial is $f_{3}(x,y,z)=1+y^{2}+x(1+2yz+y^{2})$. Choose $x=1/8,y=49/79,z=144/43$. Set $a_3=f_3^{120}/(x^{40}y^{80}z^{30}B_0^{120})$. The large-distance collision probability is at most $(120m+1)^{3}\cdot a_{3}^{m}$.
3. For $A \mathbin{\mathrm{OR}}  B=C \mathbin{\mathrm{OR}}  D$, the one-coordinate polynomial (same weight variable $y$ for all four words) is $f_{4}(y)=1+(2y+y^{2})^{2}$. Choose $y=23/50$. Set $a_4=f_4^{120}/(y^{160}B_0^{160})$. The collision probability is at most $(120m+1)^{4}\cdot a_{4}^{m}$.

The weight restrictions are imposed for every word, not just their combined weight; evaluating their marking variables at the same positive number yields a valid (possibly loose) upper bound. For each event, distinct sample indices have independent suffixes, including those sharing a prefix.

After division by $LK$, the expected counts are bounded respectively by

$(120m+1)^{2}\cdot (2^{16}\cdot a_{2})^{m}$,
$(120m+1)^{3}\cdot (Q^{2}\cdot 2^{32}\cdot a_{3})^{m}$,
$$(120m+1)^{4}\cdot ((E/Q)^{2}\cdot 2^{48}\cdot a_{4})^{m}.$$

Exact integer and rational comparisons show that all three bases are strictly less than one (see `V18/verify_hybrid.py`). Their approximate values are 0.800427, 0.870187 and 0.604829, respectively. Hence the expected total number of bad events is $o(LK)$. There exists a sample realization with fewer than $LK/2$ events for all sufficiently large $m$. Deleting at most one index per event retains at least $LK/2=G^{m}/2$ words. The weight-sensitive embedding of Theorem 11 needs deficit $2\cdot (210m)-74m-1=346m-1$. Consequently $M_{346m-1}\ge G^{m}/2$ for sufficiently large $m$. For arbitrary large $r$ take $m=\lfloor (r+1)/346\rfloor$ and apply shared monotonicity; this yields the claimed liminf bound. The exact inequality $G^{10000}>2^{346\cdot 1879}$ certifies the displayed decimal cutoff without relying on log approximations. $\square$

## Numerical evidence for the hybrid construction
The new rate is existential, not a practical explicit construction at the stated rate. The $1/5$ goal, optimal rate, constant-overhead product for $M_{r}$, and existence of the limiting exponent remain open. The upper bound from Theorem 15 is unchanged. The exact comparisons for the three probability bases and the rate are the numerical part of the proof. Finite tests separately check the prefix construction ($l=2,\ldots,6$), row injectivity and ordered union energy, small suffix collision counts against binomial identities $(n=3,6,9,12)$, weighted bounds at $n=24$, and a small hybrid illustration with direct integer sumsets. These checks do not enumerate $P_{15}$ or construct the asymptotic family. The selected parameters are not claimed optimal; no failure to reach $1/5$ is a mathematical impossibility result. 

# 9. Hole-variance refinement

## Theorem 18 (strictly improved upper exponent)
Put $q=3/190$, $\delta =4q(1-q)=561/9025$, and $c=(1-\delta )/2=4232/9025$. For every integer $r\ge 1$ and $k\ge 1$,

$$M_{r} \le  \binom{r+2}{2} \binom{r+k-1}{k-1}^{2} 2^{c\cdot r+\beta \cdot r/k+1/2}.$$

Consequently $\limsup _{r\to \infty } \log_2 (M_{r})/r \le  c = 0.468919667590\ldots  < 0.469$. More precisely $\log_2 M_r\le cr+O(\sqrt{r\log(r+2)})$. Here $\beta$ is the constant in Theorem 13, for which $\beta <203/250$. This improves the coefficient $1/2$ in Theorem 15; no claim of optimality or priority is made.

**Proof.** Use the endpoint-restricted family and anchor grouping of Theorem 15, taking $N\ge 4r+2k+2$ by stabilization. Work within one nonempty group of $m$ members. Let $A,B$ be independent uniform members. Index both disjoint input fringes of length $2r$ by $i$ (thus $4r$ indices total), with the second side reflected. Let $p_{i}$ denote the probability that the associated position of A is a hole. Then $\sum _{i} p_{i}\le r$. Define $D=\sum _{i} p_{i}(1-p_{i})$. In particular $\sum _{i} p_{i}^{2}=\sum _{i} p_{i}-D\le r-D$.

The same windows $W_{i}$ as in Theorem 15 have nonzero probability $u_{i}\le p_{i}^{2}$. Their entropy is at most $h(u_{i})+u_{i} \log_2 (2^{k}-1) \le  2 \beta  p_{i} + k p_{i}^{2}$, retaining the square instead of replacing it by $p_{i}$. By the exact k-fold cover and the entropy identity for pair sumsets,

$$2\log_2 m-(1-1/m)=H(A+B)\le 2\beta r/k+\sum_i p_i^2\le 2\beta r/k+r-D.\qquad\text{(18a)}$$

We also have an input entropy constraint. The entire pair of input fringe hole masks $X(A)$ uniquely identifies A *within this Sidon family*. In fact if two distinct members have identical masks, Lemma 1 gives identical full self-pair sumsets (both output fringes agree and the center is saturated), contradicting Sidon injectivity. This does not claim that the masks uniquely identify an arbitrary r-hole set. Hence

$$\log_2  m = H(X(A)) \le  \sum _{i} h(p_{i})\qquad\text{(18b)}.$$

For $v \in  [0,1/4]$ define $g(v)=h((1-\sqrt{1-4v})/2)$. By symmetry of $h$, $h(p)=g(p(1-p))$. This $g$ is increasing and concave: for $0<v<1/4$ set $t=\sqrt{1-4v}$. Then $g'(v)=\frac{\ln((1+t)/(1-t))}{t\ln 2}=\frac{2}{\ln 2}\int_0^1\frac{dx}{1-t^2x^2}$. This is positive and increasing as a function of $t$, while $t$ decreases as $v$ increases. Thus the derivative is nonincreasing in $v$; continuity extends concavity and monotonicity to the closed interval. Jensen's inequality applied to the $4r$ probabilities gives

$$\log_2  m \le  4r\cdot g(D/(4r))\qquad\text{(18c)}.$$

If $D\le \delta \cdot r$, then $D/(4r)\le q(1-q)$, and (18c) gives $\log_2  m \le 4r\cdot h(q)<c\cdot r$. If $D>\delta \cdot r$, (18a) gives $\log_2  m \le  c\cdot r+\beta \cdot r/k+1/2$, using $1-1/m\le 1$. In either case the latter bound holds.

The entropy comparison $4h(3/190)<4232/9025$ is certified by exact rational log bounds in `V19/verify_variance.py`. In detail, $h(q)=6q+[q\ln(95/96)+(1-q)\ln(190/187)]/\ln 2$. For positive rational x take $z=(x-1)/(x+1)$. The first $n$ terms of $\ln  x=2 \sum _{j\ge 0} z^{2j+1}/(2j+1)$ have absolute remainder at most $2|z|^{2n+1}/[(2n+1)(1-z^{2})]$. At $n=24$ the sum of the weighted upper log bounds in the numerator is positive, and its ratio to the lower bound on $\ln  2$, plus $6q$, is a rational upper bound on $h(q)$. The exact comparison of four times that upper bound to $c$ is strict. Also $c<469/1000$ by rational arithmetic. The numerical approximations are not needed for the proof.

There are at most $\binom{r+k-1}{k-1}^{2}$ anchor groups. Sum the group bound for $H_{r}$, and then use the endpoint-type cap to bound $M_{r}$ by $\binom{r+2}{2}$ times the resulting expression (monotone in $r$, and the zero-deficit type has at most one member). This proves the finite inequality. For fixed $k$ the binomial factors are polynomial in $r$, giving limsup at most $c+\beta /k$; take $k$ to $\infty$ afterwards. Taking $k=\max (1,\lfloor \sqrt{r/\log_2 (r+2)}\rfloor)$ gives the stated sublinear error. $\square$

## Scope of the variance refinement
The improved interval is

$$\log_2 (2^{16}\cdot (15\cdot 3^{13})^{2})/346 \le  \liminf_{r\to\infty}  \log_2 (M_{r})/r \le  \limsup_{r\to\infty}  \log_2 (M_{r})/r \le  4232/9025.$$

 The lower bound remains 0.187927185577...; the target 0.2, constant-overhead composition and existence of a limiting rate remain open. Theorem 18 uses the previous multi-anchor cover, input-fringe injectivity, and elementary entropy concavity; standard entropy tools are not claimed new. The proof does not need new finite extremal computations or modify No.96. The verifier uses exact rational arithmetic for the numerical certificate and bounded geometric checks on greedy Sidon subfamilies ($r,k=1,2,3$); entropy numerical sanity checks are floating point and are not proof certificates. 

# 10. Reoptimized hybrid lower bound

## Theorem 19
Let $Q=15\cdot 3^{13}$ and $G'=2^{161}\cdot Q^{20}$. Then

$$\liminf_{r\to\infty}\frac{\log_2 M_r}{r}\ge\frac{\log_2 G'}{3460}>\frac{941}{5000}=0.1882.$$

This strictly improves Theorem 17.

**Proof.** Use the prefix family $P_{15}$, its energy bound $E=435\cdot 15^{13}$, the hybrid sampling and deletion proof, and the weighted embedding of Theorem 17. For parameter $m$, take $20m$ prefix blocks, each of length 45 and weight 17, and sample $K=2^{161m}$ suffixes per prefix, each uniformly from the weight-400m binary words of length $1200m$. The close-pair threshold is $300m$. Thus $L=Q^{20m}$; prefix ordered energy is at most $E^{20m}$. All three event-count arguments in Theorem 17 apply verbatim. The suffix binomial denominator is at least $(27/4)^{400m}/(1200m+1)$. Write $a'_{j}=a_{j}^{10}$ for the three rational bases in Theorem 17 (the marking variables stay unchanged, and all suffix exponents are multiplied by ten). After normalization by $LK$ the expected counts are bounded by $(1200m+1)^{j}$ times the m-th power of, respectively, $2^{161}\cdot a'_{2}$, $Q^{20}\cdot 2^{322}\cdot a'_{3}$, $(E/Q)^{20}\cdot 2^{483}\cdot a'_{4}$. All are strictly less than one by exact rational comparison (`V20/verify_reoptimized.py`); auxiliary decimals are 0.215897296, 0.995835681, 0.052410112. The union of bad events therefore has expected size $o(LK)$, and deletion leaves at least $(G')^{m}/2$ words for sufficiently large $m$. The length is $2100m$ and the weight is $740m$, giving deficit $3460m-1$. Monotonicity extends the liminf to all $r$ as in Theorem 17. Scaling the Theorem 17 sampling parameter by ten would give $K=2^{160m}$; here $K=2^{161m}$, with the same scaled prefix and suffix dimensions. Thus $G'$ is exactly twice $G^{10}$ ($G$ in Theorem 17), and the improvement is exactly $1/3460$ in the exponent. The exact comparison $(G')^{5000} > 2^{3460\cdot 941}$ certifies the lower cutoff. $\square$

Scope: existential construction, same classical hybrid method and attribution. Heuristic parameter exploration was bounded and did not reach 0.2; the certificate establishes only the displayed choice, not optimality. No new composition or limit result. No new asymptotic family was materialized.

# 11. Side-count grouping and active fringe entropy

## Theorem 20 (improved upper exponent)
Let $q=377/10000$, $\delta =2q(1-q)$, and $c=(1-\delta )/2=46372129/100000000$. For $r,k\ge 1$,

$$M_{r} \le  \binom{r+2}{2}^{2} \binom{r+k-1}{k-1}^{2} 2^{c\cdot r+\beta \cdot r/k+1/2}.$$

Thus $\limsup_{r\to\infty}  \log_2 (M_{r})/r \le  c=0.46372129$, and $\log_2 M_r\le cr+O(\sqrt{r\log(r+2)})$. Here $\beta$ is as in Theorem 13. This improves Theorem 18.

**Proof.** In an endpoint-restricted family take $N\ge 4r+2k+2$ by stabilization. Before the common-anchor partition in Theorem 15, partition according to the numbers $a,b$ of holes in the left and reflected right input fringes of length $2r$. They are disjoint, so $a+b\le r$; there are at most $\binom{r+2}{2}$ possibilities. Within one group of fixed $a,b$, for any pair $A,B$ and left output index $2a\le s<2r$, there are $s+1\ge 2a+1$ ordered representations using only positions in the left input fringe. At most $2a$ are lost to holes. Hence all such sums are present. Reflection proves the analogous right assertion for $2b\le s<2r$. Lemma 1 fills the center. All varying output coordinates therefore belong to the two active fringes of lengths $2a$ and $2b$, and their membership is determined by the corresponding input prefixes of these lengths. This assertion holds also when a or $b$ is zero (empty active fringe).

Further partition by the first $k$ present elements on each side, as in Theorem 15. Within a nonempty group of $m$ members, use independent uniform A,B. The same window argument works with $L=2a$ or $L=2b$ separately instead of $2r$: discard deterministic output coordinates below $\max  D$ and set the coordinates beyond the active length to zero. If $\max  D<L$, the coordinate $s=\max  D$ is also deterministic (0 and $\max  D$ are present in both sets), and is retained as a constant zero missing-sum indicator. This does not change the entropy. Any retained coordinate $s$ belongs to exactly $k$ windows indexed by $i=s-d$ for $d$ in the common anchor tuple $D$, since $\max D\le s<L$. If there is no such $s$, there are no varying coordinates on that side. A nonzero window requires the position $i$ to be absent from both A and B. For the active input positions let $p_{i}$ be their hole probabilities; pad with zeros to exactly $2r$ coordinates, since $2a+2b\le 2r$. Then $\sum  p_{i}\le r$, and as in Theorem 18, with $D_{\rm var} =\sum  p_{i}(1-p_{i})$,

$$2 \log_2  m -(1-1/m) \le  2 \beta \cdot r/k + \sum  p_{i}^{2} \le  2 \beta \cdot r/k + r-D_{\rm var}.$$

The active input masks distinguish members inside the group: equal masks imply equal self-pair sumsets, since the active outputs are determined by these masks and all other sums are fixed present by the side-count argument and Lemma 1. Thus $\log_2  m\le \sum  h(p_{i})$. The function $g$ in Theorem 18 is concave increasing; Jensen now gives $\log_2  m\le 2r\cdot g(D_{\rm var} /(2r))$, instead of $4r\cdot g(D_{\rm var} /(4r))$. If $D_{\rm var} \le \delta \cdot r$ then $\log_2  m\le 2r\cdot h(q)<c\cdot r$. Otherwise the preceding output entropy bound yields $\log_2  m\le c\cdot r+\beta \cdot r/k+1/2$. The strict entropy inequality is certified by the same rational log series and remainder in Theorem 18, applied to $h(q)=5q+[q\ln(1/(32q))+(1-q)\ln(1/(1-q))]/\ln 2$. The rational upper bound on the bracket is positive and dividing by the lower bound on $\ln  2$ is valid (`V21/verify_active_fringe.py`). No floating point comparison is needed.

Summing over side counts and anchor groups bounds $H_{r}$. Summing over the endpoint types as in Theorem 18 gives the extra $\binom{r+2}{2}$ factor; all factors are nondecreasing with deficit, and $H_{0}=1$ is covered. For fixed $k$ polynomial factors disappear upon division by $r$ and taking limsup; then let $k$ tend to $\infty$. The stated finite-error form follows using the same choice of $k$ as Theorem 18. $\square$

# 12. Final bounds, reproducibility and limitations
The final rate interval is

$$\frac{\log_2(2^{161}Q^{20})}{3460}\leq\liminf_{r\to\infty}\frac{\log_2 M_r}{r}\leq\limsup_{r\to\infty}\frac{\log_2 M_r}{r}\leq\frac{46372129}{100000000}.$$

The numerical endpoints are approximately 0.188216202919 and 0.46372129. Neither existence of the limiting exponent nor a lower bound of 0.2 has been established. The upper proof uses an additional polynomial-size partition by side hole counts; the fixed active lengths are essential, and a claim of injectivity on all r-hole sets would be false. The verifier enumerates ordinary integer sumsets in small grouped greedy Sidon families; it checks saturation, deterministic prefix, active-mask injectivity, exact cover and window implication. Floating entropy checks are sanity checks only. The v0.25 independent AI audit of v0.24 reported T19 and T20 PASS, overall CONDITIONAL PASS; the author-reported Windows Python replay passed seven stages. The original unsplit v0.15 source is not included and was not reverified. The Wötzel withdrawal is documented at <https://arxiv.org/abs/2211.14011> (v2, 19 February 2024); its withdrawn theorem is not used. Human peer review, Lean verification, and comprehensive novelty verification remain outstanding. The v0.26 editorial delta was reported PASS; the auditor did not independently retrieve the official No.96 manuscript or withdrawal notice. The author-side comparison of No.96 Section 3 confirms the finite label-enumeration reference in Theorem 4. The No.96 manuscript was retrieved through GitHub, but the DOI was not freshly resolved. See the references and the accompanying reproduction README. No.96 is unchanged; standard coding and entropy methods are credited as before. Novelty remains inconclusive; literature coverage is partial.

# Appendix A. Shared structural dependencies from No.96

The following is the shared dependency extract from the research split; the published No.96 is the primary source.

## Definitions
Let $I_{N}=\{0,\ldots ,N-1\}$, $r\ge 1$, $N>r$, $k=N-r$. $F_{k}(N)$ is the maximum family size of k-subsets of $I_{N}$ whose unordered pair sumsets, including self-pairs, are all different. Write $M_{r}$ for the stabilized value. Translation to $[1,N]$ changes all sumsets by the same translation. Distinguish this notion from ordinary Sidon subsets of integers.

## Lemma 1 (central saturation)
For $A,B$ with $r$ holes, $[2r,2N-2-2r]$ is contained in $A+B$, whenever the interval is nonempty. Every $s$ in this interval has $\ge 2r+1$ ordered representations in $I_N\times I_N$; each of the $2r$ deletions removes at most one representation. The left sum fringe $s<2r$ depends only on the first $2r$ input positions, and reflection gives the right sum fringe. For $N\ge 2r+1$ these sum fringes are disjoint, and equality of both is equivalent to equality of full sumsets. The earlier sufficient bound $N\ge 5r$ follows by placing all unused holes between disjoint input fringes of length $2r$.

## Theorem 2 (canonical fringe quotient, improved stabilization)
For $N\ge 3r+2$, define $C(A)=(L(A),R(A))$, where $L$ is the increasing tuple of the first $r+1$ elements of A and $R$ the first $r+1$ elements of the reflected set $N-1-A$. These tuples are disjoint in original coordinates since $|A|\ge 2r+2$. For any $s\ge 0$ below $N$, if $s\ge L(A)[r]$ then A contributes at least $r+1$ distinct possible summands $x\le s$, and at most $r$ can be invalidated by holes of $B$ at $s-x$. Otherwise all elements of $A \le s$ are recorded in $L(A)$. Thus, for $s<2r$, membership in $A+B$ is determined by $L(A),L(B)$: if either tuple ends at or before $s$ the sum is present; otherwise enumerate pairs of tuple elements. The right fringe is determined by $R(A),R(B)$. These tests are independent of $N$.

For each tuple $L$ let $a=\max (L)-r$ be the number of holes in its prefix, and for $R$ let $b=\max (R)-r$. Then $a,b\ge 0$ and $a+b\le r$. Conversely take any two increasing nonnegative tuples of length $r+1$ with these constraints. Their prefix lengths are $r+1+a$ and $r+1+b$. Place them at the two ends of $I_{N}$. The remaining interval has length $N-2r-2-a-b \ge  r-a-b$. Delete exactly $r-a-b$ positions in it and keep all others. This realizes the tuple pair for every $N\ge 3r+2$. Equal signatures have equal pair labels against every partner and equal self-pair labels; they cannot coexist in a Sidon family. Every selection of distinct signatures can be realized with one representative each, preserving all pair-label comparisons. Consequently $M_{r}=F_{2r+2}(3r+2)=F_{N-r}(N)$ for all $N\ge 3r+2$. This is a sufficient threshold, not a universal sharp threshold.

## Theorem 3 (exact row equivalence)
For fixed $N\ge 3r+2$, A and $A'$ have equal sumset rows against all r-hole partners $B$ if and only if $C(A)=C(A')$. Sufficiency is Theorem 2. If their left tuples differ, let $s$ be the first position where membership differs before either common prefix reaches $r+1$ elements; such a position exists, since otherwise both tuples would terminate identically. Orient so $s$ is absent from A and present in $A'$. Then $|A \cap  [0,s]|\le r$, and $s\le 2r-1$ (if $s\ge 2r$, the missing $s$ together with the at least $r$ holes before it would exceed $r$). Choose $B$ with holes containing $\{s-x:x\in A\cap[0,s]\}$ and put the remaining holes outside $[0,s]$, possible since $N-1-s\ge r$. This makes $s$ absent from $A+B$, while 0 belongs to $B$ and $s$ belongs to $A'$, so $s$ is present in $A'+B$. If only the right tuples differ, reflect the argument. This proves necessity.

The exact number of row classes is $\binom{3r+2}{r}$: at $N=3r+2$, each signature has exactly one realization because the two tuples contain all $2r+2$ present elements. Equivalently $\sum _{a+b\le r} \binom{r+a}{a} \binom{r+b}{b}=\binom{3r+2}{r}$. Thus the quotient uses the minimum number of input classes among partitions preserving every row. No claim is made that it is a minimum representation of the optimization problem itself.

## Lemma 8 — monotonicity in the deficit
$M_{r+1}\ge M_{r}$ for $r\ge 1$. Indeed choose $N$ sufficiently large, at least $5(r+1)$, and a maximum r-hole family on $I_{N}$. Preserve its two input fringes of length $2r$ while inserting one further hole in the interior of each set (such a present element exists for sufficiently large $N$). Every pair of old sumsets differed in an old output fringe by Lemma 1. These output fringes do not change. Thus every pair of new sumsets is distinct; apply stabilization to the new deficit. This does not imply monotonicity in $N$ with $r$ fixed, nor strict increase in $r$.

## Theorem 9 — endpoint-restricted stabilization (shared proof only)
Define $H_{r}(N)$ as the maximum with both 0 and $N-1$ required in every member, for $N\ge r+2$; $H_{0}(N)=1$. For $r\ge 1$ and $N\ge 3r+2$, $H_{r}(N)=H_{r}(3r+2)$: the canonical signature argument in Theorem 2 preserves membership of both endpoints. Write $H_{r}$ for this stabilized value.

## Endpoint type cap (from Theorem 10)
For a member A let $\operatorname{type}(A)=(a,b)=(\min A,N-1-\max A)$, so $a,b\ge 0$ and $a+b\le r$. Let $x_{t}$ count members of type $t$. Translate the sets of type $t$ by $-a$ into an interval of length $N-a-b$. They have both endpoints, deficit $r-a-b$, and distinct pair sums within that group. Since $N-a-b\ge 3(r-a-b)+2$ when $N\ge 3r+2$, $x_{t}\le H_{r-a-b}$. This includes the zero-deficit type.

# References and literature scope

1. Cilleruelo, Serra and Wötzel, *Sidon set systems*, Rev. Mat. Iberoam. 36 (2020), 1527–1548. DOI: <https://doi.org/10.4171/RMI/1174> .
2. R. Yonezu, *Structural Stabilization and Exact Extremal Bounds for Dense Sidon Set Systems*, No.96 v1.0 (2026). DOI: <https://doi.org/10.5281/zenodo.24982050> . Official Markdown: <https://github.com/yonezaemon1-hub/no96-dense-sidon-set-systems/blob/main/No96_release.md> .
3. Wötzel, *The structure of Sidon set systems*, <https://arxiv.org/abs/2211.14011> (withdrawn v2, 19 February 2024; not used as a valid theorem). Related EUROCOMB 2023 abstract: <https://doi.org/10.5817/CZ.MUNI.EUROCOMB23-114> .
4. Y. Zhao, *Sets characterized by missing sums and differences*, <https://arxiv.org/abs/0911.2292> .
5. L. Babai and V. T. Sós, *Sidon Sets in Groups and Induced Subgraphs of Cayley Graphs*, European J. Combin. 6 (1985), 101–114. <https://doi.org/10.1016/S0195-6698(85)80001-9> . Related APN literature: <https://doi.org/10.3934/amc.2021064> .
6. J. B. Shearer, *A New Construction for Cancellative Families of Sets*, Electronic J. Combin. 3 (1996), R15. <https://www.combinatorics.org/ojs/index.php/eljc/article/view/v3i1r15> .
7. D. Coppersmith and J. B. Shearer, *New Bounds for Union-free Families of Sets*, Electronic J. Combin. 5 (1998), R39. <https://www.combinatorics.org/ojs/index.php/eljc/article/view/v5i1r39> . Theorem 4 provides the classical hybrid alteration method used here.
8. Balogh et al., *Improving uniquely decodable codes in binary adder channels*, <https://arxiv.org/abs/2312.11723> .
9. Stefano Della Fiore and Marco Dalai, *A note on $\overline{2}$-separable codes and $B_2$ codes*, Discrete Mathematics 345(3) (2022), 112751. <https://doi.org/10.1016/j.disc.2021.112751>.
10. *Entropy Methods in Combinatorics*, ICM 2026, <https://doi.org/10.1137/25M180874X> .

The classical code constructions, entropy tools and alteration methods are prior art. The targeted review is not exhaustive and does not establish priority for the dense-set transfer or entropy bounds. The withdrawn result in reference 3 is not used. The full historical literature notes and retrieval limitations accompany the reproduction package. Human peer review and formal verification remain outstanding.
