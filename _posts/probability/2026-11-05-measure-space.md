---
title: Foundation - Measure Space
slug: measure-space
topics: [probability]
order: 40
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

In [Measurable Space]({{ '/writing/measurable-space/' | relative_url }}), a pair $$(E,\mathcal F)$$ specifies the sets we can treat as events. A **measure** adds a numerical size to each of those sets. Depending on the model, the size may describe a count, a length, or a probability. The defining requirement is that sizes add when a set is split into countably many disjoint pieces.

Throughout, $$\mathbb N=\{1,2,\ldots\}$$. Complements are taken in the ambient space $$E$$, and $$[0,\infty]$$ includes $$+\infty$$. A series of nonnegative terms is the supremum of its finite partial sums and may equal $$+\infty$$.

## Positive measures

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Positive measure and measure space)</p>

Let $$(E,\mathcal F)$$ be a measurable space. A **positive measure** is a function $$\mu:\mathcal F\to[0,\infty]$$ satisfying two axioms.

1. **Empty set.** $$\mu(\varnothing)=0$$.
2. **Countable additivity.** For every sequence $$(A_n)_{n\ge1}$$ of pairwise disjoint sets in $$\mathcal F$$,

   $$
   \mu\left(\bigcup_{n=1}^{\infty}A_n\right)
   =\sum_{n=1}^{\infty}\mu(A_n).
   $$

The triple $$(E,\mathcal F,\mu)$$ is a **measure space**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Finite measure and probability measure)</p>

A measure is **finite** if $$\mu(E)<\infty$$. A **probability measure** is a measure $$\mathbb P$$ with $$\mathbb P(E)=1$$. The triple $$(E,\mathcal F,\mathbb P)$$ is then a **probability space**.

</div>

On a single die roll, take $$E=\{1,\ldots,6\}$$ and $$\mathcal F=\mathcal P(E)$$. The counting measure gives the event $$\{2,4,6\}$$ measure $$3$$. With a fair die, the probability measure gives the same event measure $$3/6=1/2$$. The two measures use the same measurable sets and assign different numerical sizes.

## Basic properties of a measure

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Finite additivity, decomposition, and monotonicity)</p>

Let $$(E,\mathcal F,\mu)$$ be a measure space.

1. **Finite additivity.** If $$A_1,\ldots,A_m\in\mathcal F$$ are pairwise disjoint, then $$\mu(\bigcup_{i=1}^m A_i)=\sum_{i=1}^m\mu(A_i)$$.
2. **Decomposition.** For $$A,B\in\mathcal F$$, $$\mu(B)=\mu(A\cap B)+\mu(B\setminus A)$$.
3. **Monotonicity.** If $$A\subseteq B$$, then $$\mu(B)=\mu(A)+\mu(B\setminus A)$$ and $$\mu(A)\le\mu(B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Append empty sets after $$A_m$$. Apply countable additivity to the resulting sequence. The appended terms have measure zero, leaving the finite sum.
2. Each point of $$B$$ either belongs to $$A$$ or lies outside $$A$$. Hence $$B=(A\cap B)\cup(B\setminus A)$$, and the two sets are disjoint and measurable. Apply finite additivity.
3. If $$A\subseteq B$$, then $$A\cap B=A$$. Substitute this in part 2 and use $$\mu(B\setminus A)\ge0$$. The argument also works if $$\mu(B)=\infty$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Difference and complement rules)</p>

If $$A,B\in\mathcal F$$ and $$\mu(B)<\infty$$, then

$$
\mu(B\setminus A)=\mu(B)-\mu(A\cap B).
$$

If also $$A\subseteq B$$, this becomes $$\mu(B\setminus A)=\mu(B)-\mu(A)$$. For a finite measure, taking $$B=E$$ yields $$\mu(A^c)=\mu(E)-\mu(A)$$. For a probability measure, $$\mathbb P(A^c)=1-\mathbb P(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Monotonicity gives $$\mu(A\cap B)\le\mu(B)<\infty$$. We can therefore subtract $$\mu(A\cap B)$$ from the decomposition identity using ordinary real arithmetic. For infinite measures, the additive form remains valid even in cases where the difference would be $$\infty-\infty$$, which is undefined.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Countable subadditivity)</p>

For any sequence $$(A_n)_{n\ge1}$$ of measurable sets,

$$
\mu\left(\bigcup_{n=1}^{\infty}A_n\right)
\le \sum_{n=1}^{\infty}\mu(A_n).
$$

For probability measures this is the **union bound**, also called **Boole's inequality**.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Set $$D_1=A_1$$ and $$D_n=A_n\setminus\bigcup_{k<n}A_k$$ for $$n\ge2$$. The sets $$D_n$$ are measurable and pairwise disjoint. A point in the union belongs to $$D_n$$ at the first index where it belongs to $$A_n$$, so the two sequences have the same union. Since $$D_n\subseteq A_n$$, monotonicity gives $$\mu(D_n)\le\mu(A_n)$$. Countable additivity now gives

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(D_n)\le\sum_n\mu(A_n).
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Inclusion–exclusion)</p>

If $$A_1,\ldots,A_m\in\mathcal F$$ and every $$\mu(A_i)$$ is finite, then

$$
\mu\left(\bigcup_{i=1}^m A_i\right)
=\sum_{\varnothing\ne J\subseteq\{1,\ldots,m\}}
(-1)^{\lvert J\rvert-1}\mu\left(\bigcap_{j\in J}A_j\right).
$$

For two sets this reads $$\mu(A\cup B)=\mu(A)+\mu(B)-\mu(A\cap B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The two-set formula follows from the disjoint split $$A\cup B=A\cup(B\setminus A)$$ and the difference rule for $$B\setminus A$$. The finite-measure hypotheses make all terms finite.
2. Assume the formula holds for $$m$$ sets and define $$U=\bigcup_{i=1}^m A_i$$. Subadditivity gives $$\mu(U)<\infty$$, so the two-set formula gives

   $$
   \mu(U\cup A_{m+1})=\mu(U)+\mu(A_{m+1})-\mu(U\cap A_{m+1}).
   $$

3. Expand $$\mu(U)$$ by the induction hypothesis. Also, $$U\cap A_{m+1}=\bigcup_{i=1}^{m}(A_i\cap A_{m+1})$$, and all the sets in this union have finite measure. The same expansion applied to this union gives the intersections involving $$A_{m+1}$$ and at least one other set. Since this expansion is subtracted, an intersection of $$k$$ of the old sets together with $$A_{m+1}$$ has coefficient $$-(-1)^{k-1}=(-1)^k$$. The singleton term $$\mu(A_{m+1})$$ has coefficient $$1$$. Thus all the terms have the required coefficients for $$m+1$$ sets.

</details>

### Continuity under monotone set limits

Write $$A_n\uparrow A$$ if $$A_n\subseteq A_{n+1}$$ for every $$n$$ and $$\bigcup_n A_n=A$$. Write $$A_n\downarrow A$$ if $$A_{n+1}\subseteq A_n$$ for every $$n$$ and $$\bigcap_n A_n=A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Continuity from below and from above)</p>

For measurable sets $$A_n$$,

$$
\begin{aligned}
A_n\uparrow A
&\quad\Longrightarrow\quad \mu(A_n)\uparrow\mu(A),\\
A_n\downarrow A,\ \mu(A_1)<\infty
&\quad\Longrightarrow\quad \mu(A_n)\downarrow\mu(A).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **Continuity from below.** Set $$A_0=\varnothing$$ and $$D_n=A_n\setminus A_{n-1}$$. The $$D_n$$ are pairwise disjoint, and their union is $$A$$. The first $$m$$ of them have union $$A_m$$. Thus

   $$
   \mu(A)=\sum_{n=1}^\infty\mu(D_n)
   =\lim_{m\to\infty}\sum_{n=1}^m\mu(D_n)
   =\lim_{m\to\infty}\mu(A_m).
   $$

   This argument uses no subtraction and remains valid when the limit is infinite.
2. **Continuity from above.** Let $$B_n=A_1\setminus A_n$$. Then $$B_n\uparrow A_1\setminus A$$. By part 1, $$\mu(B_n)\to\mu(A_1\setminus A)$$. Since $$\mu(A_1)<\infty$$, the difference rule gives $$\mu(A_n)=\mu(A_1)-\mu(B_n)$$ and $$\mu(A)=\mu(A_1)-\mu(A_1\setminus A)$$. Taking limits proves the result. By monotonicity, it suffices that some $$A_k$$ has finite measure, since the sequence from $$A_k$$ onward has the same intersection and the same limit of measures.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: Continuity from above with infinite measures</summary>

For counting measure on $$\mathbb N$$, let $$A_n=\{n,n+1,\ldots\}$$. The sets decrease to the empty set because each integer is excluded once $$n$$ exceeds it. Nevertheless, every $$A_n$$ has infinite measure. Thus $$\mu(\bigcap_n A_n)=0$$ while $$\lim_n\mu(A_n)=\infty$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Additivity when overlaps have measure zero)</p>

If $$A_n\in\mathcal F$$ and $$\mu(A_m\cap A_n)=0$$ whenever $$m\ne n$$, then

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(A_n).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Disjointify the sequence as in countable subadditivity. For every $$n$$, the removed part $$A_n\setminus D_n$$ is a finite union of the null intersections $$A_n\cap A_k$$ for $$k<n$$. Its measure is zero by subadditivity. Applying finite additivity to $$A_n=D_n\cup(A_n\setminus D_n)$$ gives $$\mu(A_n)=\mu(D_n)$$, even when the common value is infinite. The $$D_n$$ are disjoint and have the same union as the $$A_n$$, so countable additivity gives the formula.

</details>

## Sigma-finiteness and atoms

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (\(\sigma\)-finite measure)</p>

A measure $$\mu$$ on $$(E,\mathcal F)$$ is **$$\sigma$$-finite** if there are measurable sets $$E_n$$ with

$$
E=\bigcup_{n=1}^{\infty}E_n,
\qquad
\mu(E_n)<\infty\quad\text{for every }n.
$$

A finite measure is $$\sigma$$-finite by taking $$E_n=E$$. Counting measure on $$\mathbb N$$ is $$\sigma$$-finite because the singletons form a countable cover and each has measure $$1$$, while the whole space has infinite measure.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Increasing and disjoint finite-measure covers)</p>

A $$\sigma$$-finite space admits both an increasing cover $$B_n\uparrow E$$ and a pairwise disjoint cover $$(D_n)_{n\ge1}$$, with every $$B_n$$ and $$D_n$$ of finite measure. Either kind of cover implies $$\sigma$$-finiteness.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Given a countable cover by finite-measure sets $$E_n$$, define $$B_n=\bigcup_{k=1}^n E_k$$. The sequence increases to $$E$$, and $$\mu(B_n)\le\sum_{k=1}^n\mu(E_k)<\infty$$. Then take $$D_1=B_1$$ and $$D_n=B_n\setminus B_{n-1}$$ for $$n\ge2$$. They are pairwise disjoint and cover $$E$$. Since $$D_n\subseteq B_n$$, each has finite measure. Either constructed family meets the original definition.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Atom)</p>

A measurable set $$A$$ is an **atom** if $$\mu(A)>0$$ and every measurable split of $$A$$ has a part of measure zero.

$$
\forall B\in\mathcal F,\quad
B\subseteq A\ \Longrightarrow\
\bigl(\mu(B)=0\ \lor\ \mu(A\setminus B)=0\bigr).
$$

For an atom of finite measure, this is equivalent to the condition $$\mu(B)\in\{0,\mu(A)\}$$ for every measurable $$B\subseteq A$$, by the difference rule. The split formulation gives a convention that also applies to sets of infinite measure. A measure is **atomless** if it has no atoms.

</div>

A measurable singleton is an atom exactly when its measure is positive. Atoms can also contain several points. If the only recorded result of two tosses is the number of heads, the event $$\{HT,TH\}$$ is a single measurable cell. With fair tosses it has measure $$1/2$$, and its only measurable subsets in the observation $$\sigma$$-algebra are itself and the empty set. It is therefore an atom.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (An infinite-measure atom prevents \(\sigma\)-finiteness)</p>

If a measure space contains an atom of infinite measure, then the measure is not $$\sigma$$-finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Suppose $$A$$ is an atom with $$\mu(A)=\infty$$ and $$E=\bigcup_n E_n$$ with $$\mu(E_n)<\infty$$. Each $$A\cap E_n$$ has finite measure. If one of these intersections had positive measure, the atom condition would force $$\mu(A\setminus E_n)=0$$. Additivity would then give $$\mu(A)=\mu(A\cap E_n)<\infty$$, a contradiction. Thus all intersections have measure zero. They cover $$A$$, so subadditivity would give $$\mu(A)=0$$, again a contradiction.

</details>

## Constructing measures

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Restriction and scaling)</p>

If $$R\in\mathcal F$$, then $$\mu_R(B)=\mu(B)$$ for $$B\in\mathcal F_R$$ defines a measure on the trace space $$(R,\mathcal F_R)$$. Finite and $$\sigma$$-finite measures retain these properties under this restriction. For $$c>0$$, the function $$(c\mu)(A)=c\,\mu(A)$$ is also a measure, and it is finite or $$\sigma$$-finite exactly when $$\mu$$ has the corresponding property.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Since $$R$$ is measurable, every trace set is an element of $$\mathcal F$$. Thus $$\mu_R$$ is well defined, and countable additivity follows by applying that of $$\mu$$ to the same disjoint sets in $$R$$. If $$\mu$$ is finite, $$\mu_R(R)\le\mu(E)<\infty$$. If $$E=\bigcup_n E_n$$ with $$\mu(E_n)<\infty$$, then the sets $$R\cap E_n$$ cover $$R$$ and have finite measure by monotonicity.
2. Scaling gives zero on the empty set and commutes with sums of nonnegative terms. For $$c>0$$, a set has finite $$c\mu$$-measure exactly when it has finite $$\mu$$-measure. This proves both finiteness statements.

</details>

A restriction to a smaller $$\sigma$$-algebra on the **same set** also defines a measure. The distinction is important for $$\sigma$$-finiteness. Counting measure on $$\mathbb N$$ is $$\sigma$$-finite on $$\mathcal P(\mathbb N)$$. On the smaller $$\sigma$$-algebra $$\{\varnothing,\mathbb N\}$$, the only set of finite measure is $$\varnothing$$, so the restricted measure is not $$\sigma$$-finite.

If $$0<\mu(R)<\infty$$, restriction followed by normalization gives a probability measure on $$R$$. Its value at $$R\cap A$$ is $$\mu(R\cap A)/\mu(R)$$. In a probability space this is the usual probability of $$A$$ conditional on an event $$R$$ of positive probability.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sums of measures)</p>

If $$(\mu_k)$$ is a finite or countably infinite family of measures on the same measurable space, then

$$
\nu(A)=\sum_k\mu_k(A),\qquad A\in\mathcal F,
$$

is a measure. A finite sum of finite measures is finite, and a finite sum of $$\sigma$$-finite measures is $$\sigma$$-finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The sum vanishes at $$\varnothing$$. For pairwise disjoint measurable $$A_j$$,

   $$
   \nu\left(\bigcup_j A_j\right)
   =\sum_k\sum_j\mu_k(A_j)
   =\sum_j\sum_k\mu_k(A_j)
   =\sum_j\nu(A_j).
   $$

   The two summation orders agree because every term is nonnegative. Both iterated sums are the supremum of the sums over finite rectangles of indices.
2. If there are finitely many summands and every $$\mu_k(E)$$ is finite, their total sum is finite.
3. Suppose there are $$m$$ summands and all are $$\sigma$$-finite. For each $$k$$ choose an increasing cover $$E_{k,n}\uparrow E$$ with $$\mu_k(E_{k,n})<\infty$$. Put $$B_n=\bigcap_{k=1}^m E_{k,n}$$. For each $$x\in E$$, take the largest of the finitely many indices at which $$x$$ enters the covers. Then $$x\in B_n$$ at that index and all later ones. Hence $$B_n\uparrow E$$, and $$\nu(B_n)\le\sum_{k=1}^m\mu_k(E_{k,n})<\infty$$.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: A countable sum of finite measures</summary>

Let $$E=\{a\}$$ and let each $$\mu_k$$ give mass $$1$$ to $$a$$. Each summand is finite. The sum assigns $$\nu(\{a\})=\infty$$, so the only finite-measure set is empty. Hence the sum is not $$\sigma$$-finite.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Pushforward measure)</p>

Let $$(E,\mathcal F,\mu)$$ be a measure space and $$f:(E,\mathcal F)\to(S,\mathcal G)$$ measurable. The **pushforward** of $$\mu$$ under $$f$$ is

$$
(f_*\mu)(B)=\mu\bigl(f^{-1}(B)\bigr),\qquad B\in\mathcal G.
$$

For a probability measure $$\mathbb P$$ and a random variable $$X$$, the pushforward $$X_*\mathbb P$$ is the **distribution** of $$X$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Pushforward preserves total mass)</p>

The pushforward is a measure on $$(S,\mathcal G)$$ and satisfies $$(f_*\mu)(S)=\mu(E)$$. In particular it preserves finiteness and sends a probability measure to a probability measure.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Measurability of $$f$$ ensures that every inverse image in the formula is in $$\mathcal F$$. The inverse image of $$\varnothing$$ is $$\varnothing$$. If $$B_n$$ are pairwise disjoint, their inverse images are pairwise disjoint, and the inverse image of their union is the union of their inverse images. Countable additivity of $$\mu$$ therefore gives countable additivity of $$f_*\mu$$. Finally, $$f^{-1}(S)=E$$ gives the total mass formula.

</details>

For two fair coin tosses, let $$X$$ be the number of heads. The fibers at $$0,1,2$$ have respectively one, two, and one outcomes among four equally likely possibilities. The pushforward therefore assigns masses $$1/4,1/2,1/4$$ at $$0,1,2$$.

A pushforward can lose $$\sigma$$-finiteness. For example, send every integer in $$\mathbb N$$ to one point $$a$$ and start with counting measure. The pushforward gives $$\{a\}$$ infinite mass. Even injectivity alone does not guarantee preservation of $$\sigma$$-finiteness. The identity from $$\mathbb N$$ with its power set to $$\mathbb N$$ with the trivial $$\sigma$$-algebra is measurable and injective. Its pushforward is the restriction of counting measure to the trivial $$\sigma$$-algebra, which is not $$\sigma$$-finite.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Measures on a partition)</p>

Let $$(C_i)_{i\in I}$$ be a finite or countably infinite partition of $$E$$ into nonempty cells and let $$\mathcal F=\sigma(\{C_i:i\in I\})$$. Every assignment of weights $$w_i\in[0,\infty]$$ determines a unique measure on $$\mathcal F$$ through

$$
\mu\left(\bigcup_{i\in J}C_i\right)=\sum_{i\in J}w_i,\qquad J\subseteq I.
$$

This measure is finite exactly when $$\sum_i w_i<\infty$$, and it is $$\sigma$$-finite exactly when every $$w_i$$ is finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Every measurable set has a unique representation as a union of cells, so the formula is well defined. The empty selection has sum zero. Disjoint measurable sets correspond to disjoint selections of cells. The total sum over their union is the sum of the weights of the selections, which proves countable additivity.
2. Every measure with cell values $$w_i$$ must agree with the formula by countable additivity, giving uniqueness. The total mass is the sum of the weights.
3. If all cell weights are finite, the cells themselves form a countable finite-measure cover. If some $$w_i$$ is infinite, any measurable set meeting that cell contains the entire cell and has infinite measure. Hence finite-measure sets cannot cover that cell.

</details>

In this construction a measurable set is an atom precisely when it contains exactly one cell of positive weight. With two positive-weight cells it can be split into two positive parts. With exactly one, a measurable split puts that cell into one part and leaves the other part with measure zero. Taking singleton cells yields weighted counting measures. Weight $$1$$ on every singleton gives counting measure on a countable set. Weight $$1$$ at a fixed point $$a$$ and zero elsewhere gives the **Dirac measure**, whose value on a measurable set is $$1$$ exactly when it contains $$a$$.

## Borel measures and support

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Borel measure)</p>

For a topological space $$(E,\mathcal T)$$, a **Borel measure** is a measure on the Borel $$\sigma$$-algebra $$\mathcal B(E)=\sigma(\mathcal T)$$. In this article the term describes the domain of the measure. Finiteness on compact sets is stated separately when needed.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Support)</p>

The **support** of a Borel measure consists of the points whose every open neighborhood has positive measure.

$$
\operatorname{supp}(\mu)
=\{x\in E\mid \forall U\in\mathcal T,\ x\in U\Longrightarrow\mu(U)>0\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Closed support and concentration)</p>

The support of a Borel measure is closed. If $$E$$ has a countable basis, then $$\mu(E\setminus\operatorname{supp}(\mu))=0$$, and the support is the smallest closed set with null complement.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For any $$x\notin\operatorname{supp}(\mu)$$, there is an open neighborhood $$U$$ of $$x$$ with $$\mu(U)=0$$. Every point of $$U$$ has the same null neighborhood, so $$U$$ lies outside the support. Thus the complement of the support is open.
2. If the space has a countable basis, choose within each such null open neighborhood a basic open set containing $$x$$. By monotonicity that basic set is null. Consequently, the complement of the support is a union of members of the countable basis that have measure zero. Countable subadditivity gives measure zero for the union.
3. If $$F$$ is closed and $$\mu(E\setminus F)=0$$, each point of $$E\setminus F$$ has this open set as a null neighborhood. Hence $$\operatorname{supp}(\mu)\subseteq F$$. Together with part 2 this gives minimality whenever the space has a countable basis.

</details>

Writing $$\lambda$$ for Lebesgue length on the Borel subsets of $$\mathbb R$$, every nonempty open interval has positive length, so $$\operatorname{supp}(\lambda)=\mathbb R$$. In contrast, on $$\mathbb R$$ the Dirac measure at $$a$$ has support $$\{a\}$$. Every neighborhood of $$a$$ has mass $$1$$, and every point distinct from $$a$$ has a neighborhood avoiding it.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Finite mass on compact sets and \(\sigma\)-finiteness)</p>

Suppose $$E$$ is Hausdorff, locally compact, and second countable. If a Borel measure on $$E$$ is finite on every compact set, then it is $$\sigma$$-finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$\mathcal U$$ be a countable basis. Each point has a compact neighborhood, so it lies in some basic open set contained in a compact set. For each basic set of this type, choose one compact set containing it. This gives countably many compact sets covering $$E$$. They are closed because $$E$$ is Hausdorff, so they are Borel. They each have finite measure by hypothesis, giving the required countable cover. [Topological Space · Compactness and local compactness]({{ '/writing/topo-space/#compactness-and-local-compactness' | relative_url }})

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Inner and outer regularity)</p>

For a Borel measure $$\mu$$ on a Hausdorff space, **inner regularity** means approximation from inside by compact sets, and **outer regularity** means approximation from outside by open sets. More precisely, for every Borel set $$A$$,

$$
\begin{aligned}
\text{Inner regularity}\qquad
&\mu(A)=\sup\{\mu(K)\mid K\subseteq A,\ K\text{ compact}\},\\
\text{Outer regularity}\qquad
&\mu(A)=\inf\{\mu(U)\mid A\subseteq U,\ U\text{ open}\}.
\end{aligned}
$$

A measure that satisfies both conditions is **regular**.

</div>

Monotonicity always gives the two corresponding bounds. Regularity says that the bounds can be made arbitrarily close when the measure is finite, or arbitrarily large for the inner approximation when the measure is infinite.

## Null sets and almost-everywhere equivalence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Null, conull, and almost everywhere)</p>

A measurable set $$N$$ is **null** if $$\mu(N)=0$$. A measurable set $$A$$ is **conull** if $$\mu(E\setminus A)=0$$. A property holds **almost everywhere**, abbreviated **a.e.**, if there is a measurable null set outside which it holds.

</div>

A measurable subset of a null set is null by monotonicity. A countable union of null sets is null by countable subadditivity. In a probability space, a property holding almost everywhere is said to hold **almost surely**.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Null and conull sets form a \(\sigma\)-algebra)</p>

The family $$\{A\in\mathcal F:\mu(A)=0\text{ or }\mu(A^c)=0\}$$ is a sub-$$\sigma$$-algebra of $$\mathcal F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The whole space belongs to the family because its complement is null, and taking complements exchanges null and conull sets. For a countable union there are two cases. If all the members are null, their union is null. If some $$A_j$$ is conull, the complement of the union is a measurable subset of $$A_j^c$$ and has measure zero. Hence the union is conull.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Equivalence of measurable sets)</p>

Measurable sets $$A,B$$ are **equivalent modulo null sets**, written $$A\sim_\mu B$$, if their symmetric difference has measure zero.

$$
A\sim_\mu B
\quad\Longleftrightarrow\quad
\mu(A\triangle B)=0.
$$

Here $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. Thus equivalence means membership in $$A$$ and membership in $$B$$ agree almost everywhere.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Properties of equivalence modulo null sets)</p>

The relation $$\sim_\mu$$ is an equivalence relation. It is preserved by complements, countable unions, and countable intersections. If $$A\sim_\mu B$$, then $$\mu(A)=\mu(B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Reflexivity follows from $$A\triangle A=\varnothing$$ and symmetry from $$A\triangle B=B\triangle A$$. For transitivity,

   $$
   A\triangle C\subseteq(A\triangle B)\cup(B\triangle C).
   $$

   If membership differs between $$A$$ and $$C$$, it must differ between $$A$$ and $$B$$ or between $$B$$ and $$C$$. The right-hand union is null when $$A\sim_\mu B$$ and $$B\sim_\mu C$$, proving transitivity.
2. The identity $$A^c\triangle B^c=A\triangle B$$ gives preservation by complements. If $$A_n\sim_\mu B_n$$ for each $$n$$, then

   $$
   \left(\bigcup_n A_n\right)\triangle\left(\bigcup_n B_n\right)
   \subseteq\bigcup_n(A_n\triangle B_n).
   $$

   For example, a point belonging to the left union but not the right belongs to some $$A_n$$ and not to that $$B_n$$. The other direction is symmetric. The right-hand side is null, so the unions are equivalent. De Morgan's law and preservation by complements give the result for intersections.
3. The two parts $$A\setminus B$$ and $$B\setminus A$$ of the symmetric difference are null by monotonicity. Decomposing $$A$$ and $$B$$ into their intersection and their respective differences gives $$\mu(A)=\mu(A\cap B)=\mu(B)$$. The calculation also holds for infinite measures.

</details>

Having equal measure can occur without equivalence. With counting measure on $$\mathbb N$$, the singletons $$\{1\}$$ and $$\{2\}$$ both have measure $$1$$, but their symmetric difference has measure $$2$$. The null sets form the equivalence class of $$\varnothing$$, and the conull sets form the equivalence class of $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Almost-everywhere equality of functions)</p>

Let $$f,g:E\to S$$ be measurable maps. Assume the diagonal $$\Delta_S=\{(y,y):y\in S\}$$ belongs to the product $$\sigma$$-algebra on $$S\times S$$. Write $$f=g$$ a.e. if

$$
\mu(\{x\in E:f(x)\ne g(x)\})=0.
$$

The set on the left is measurable. The map $$x\mapsto(f(x),g(x))$$ is measurable by the coordinate test, and its inverse image of the diagonal is the equality set. The diagonal hypothesis holds for real-valued functions because the real diagonal is closed in $$\mathbb R^2$$ and the Euclidean Borel $$\sigma$$-algebra equals the product Borel $$\sigma$$-algebra. [Measurable Space · Product measurable spaces]({{ '/writing/measurable-space/#product-measurable-spaces' | relative_url }})

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Consequences of almost-everywhere equality)</p>

Almost-everywhere equality is an equivalence relation. If $$f=g$$ a.e., their inverse images of each measurable set are equivalent modulo null sets, and $$f_*\mu=g_*\mu$$. Composing both maps with the same measurable map preserves almost-everywhere equality when the equality relation in the new codomain is measurable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Reflexivity and symmetry follow from equality of values. For transitivity, $$\{f\ne h\}\subseteq\{f\ne g\}\cup\{g\ne h\}$$. The union is null if each set on the right is null.

For any measurable $$B\subseteq S$$,

$$
f^{-1}(B)\triangle g^{-1}(B)\subseteq\{x:f(x)\ne g(x)\}.
$$

Two equal function values have the same membership in $$B$$, which proves the inclusion. Hence the inverse images are equivalent and have the same measure. This proves equality of the pushforwards. Similarly, $$\{h\circ f\ne h\circ g\}\subseteq\{f\ne g\}$$, giving the composition claim.

</details>

The set relation is recovered by indicators, since $$\{\mathbf 1_A\ne\mathbf 1_B\}=A\triangle B$$. For real-valued measurable functions, addition and scalar multiplication make sense on classes modulo a.e. equality as well. If $$f=f'$$ and $$g=g'$$ a.e., the sums agree outside the union of their two exceptional null sets. Scalar multiples agree outside the original exceptional set. Consequently, the classes form a real vector space with $$[f]+[g]=[f+g]$$ and $$c[f]=[cf]$$.

Equal pushforwards can occur without almost-everywhere equality. On a fair coin space, let $$X=\mathbf 1_{\{H\}}$$ and $$Y=\mathbf 1_{\{T\}}$$. Each takes the values $$0$$ and $$1$$ with probability $$1/2$$, but they disagree at every outcome.

## Complete measures and completion

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Complete measure space)</p>

A measure space is **complete** if every subset of every measurable null set is measurable.

$$
N\in\mathcal F,\quad \mu(N)=0,\quad A\subseteq N
\quad\Longrightarrow\quad A\in\mathcal F.
$$

In that case $$\mu(A)=0$$ follows from monotonicity.

</div>

For example, take $$E=\{a,b,c\}$$ with the $$\sigma$$-algebra generated by the partition $$\{\{a\},\{b,c\}\}$$. Give the cell $$\{a\}$$ mass $$1$$ and the cell $$\{b,c\}$$ mass $$0$$. The subset $$\{b\}$$ is contained in a measurable null set, but it is not a union of cells and thus is outside the original $$\sigma$$-algebra. This probability space is incomplete.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Completion of a measure space)</p>

Every measure space $$(E,\mathcal F,\mu)$$ has a completion $$(E,\widehat{\mathcal F},\widehat\mu)$$. The enlarged family and the extended measure are defined by

$$
\begin{aligned}
\widehat{\mathcal F}
&=\{A\subseteq E\mid
  \exists B,N\in\mathcal F,\ \mu(N)=0,\ A\triangle B\subseteq N\},\\
\widehat\mu(A)&=\mu(B)
\quad\text{when }B\in\mathcal F\text{ and }A\triangle B\subseteq N
  \text{ for some measurable null }N.
\end{aligned}
$$

The completion is the smallest complete extension in the sense that every complete extension of $$\mu$$ includes $$\widehat{\mathcal F}$$ and agrees with $$\widehat\mu$$ there.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **The family is a $$\sigma$$-algebra.** Every original measurable set is represented by itself with exceptional set $$\varnothing$$. If $$A\triangle B\subseteq N$$, then $$A^c\triangle B^c=A\triangle B\subseteq N$$, so complements stay in $$\widehat{\mathcal F}$$. If $$A_n\triangle B_n\subseteq N_n$$ for all $$n$$, then

   $$
   \left(\bigcup_n A_n\right)\triangle\left(\bigcup_n B_n\right)
   \subseteq\bigcup_n N_n.
   $$

   The union of the $$B_n$$ is measurable, and the union of the $$N_n$$ is measurable and null. Thus the union of the $$A_n$$ belongs to $$\widehat{\mathcal F}$$.
2. **The measure is well defined.** If $$A$$ has representatives $$B_1,B_2$$ and exceptional sets $$N_1,N_2$$, then $$B_1\triangle B_2\subseteq N_1\cup N_2$$. Both representatives are in $$\mathcal F$$, so they have the same measure by equivalence modulo null sets. The definition therefore gives one value for $$A$$. It agrees with $$\mu$$ on $$\mathcal F$$ because there we can take $$B=A$$.
3. **The measure is countably additive.** Let the completed measurable sets $$A_n$$ be pairwise disjoint. Choose original measurable representatives $$B_n$$ and null sets $$N_n$$ for them. Let $$N=\bigcup_n N_n$$ and $$C_n=B_n\setminus N$$. Outside $$N$$, membership in $$B_n$$ agrees with membership in $$A_n$$, so the $$C_n$$ are pairwise disjoint. Each $$C_n$$ differs from $$A_n$$ only inside $$N$$. The union of the $$C_n$$ therefore represents the union of the $$A_n$$, and

   $$
   \widehat\mu\left(\bigcup_n A_n\right)
   =\mu\left(\bigcup_n C_n\right)
   =\sum_n\mu(C_n)
   =\sum_n\widehat\mu(A_n).
   $$

   Also $$\widehat\mu(\varnothing)=0$$ because it agrees with $$\mu$$ on the original $$\sigma$$-algebra. The proof applies to any positive measure, including those that are not $$\sigma$$-finite.
4. **The extension is complete.** If $$A\in\widehat{\mathcal F}$$ has $$\widehat\mu(A)=0$$, choose a representative $$B$$ and a measurable null set $$N$$ with $$A\triangle B\subseteq N$$. Then $$\mu(B)=0$$ and $$A\subseteq B\cup N$$, which is an original measurable null set. Every subset of $$A$$ differs from $$\varnothing$$ only inside $$B\cup N$$ and hence lies in $$\widehat{\mathcal F}$$ with measure zero.
5. **Minimality and uniqueness.** If $$A\triangle B\subseteq N$$, then $$A=(B\setminus N)\cup(A\cap N)$$. Any complete extension contains $$B\setminus N$$ and the subset $$A\cap N$$ of the original null set $$N$$. It therefore contains $$A$$. Moreover, the measurable sandwich $$B\setminus N\subseteq A\subseteq B\cup N$$ forces the measure of $$A$$ to be $$\mu(B)$$ because both bounds have that measure. Hence every complete extension agrees with $$\widehat\mu$$ on $$\widehat{\mathcal F}$$.

</details>

In the three-point example, completion adds both subsets $$\{b\}$$ and $$\{c\}$$ of the null cell. The completed $$\sigma$$-algebra is the power set. It gives zero mass to the subsets of $$\{b,c\}$$, while every set containing $$a$$ still has mass $$1$$.

<details class="math-proof" markdown="block">
<summary>Example: Overlapping events under a finite measure</summary>

Suppose $$\mu(E)=12$$, $$\mu(A)=5$$, $$\mu(B)=7$$, and $$\mu(A\cap B)=3$$. By the difference rule,

$$
\mu(A\setminus B)=5-3=2,\qquad
\mu(B\setminus A)=7-3=4.
$$

The union splits into these two differences and the intersection, so

$$
\mu(A\cup B)=2+4+3=9,
\qquad
\mu(A^c\cap B^c)=\mu((A\cup B)^c)=12-9=3.
$$

This also illustrates why directly adding $$\mu(A)+\mu(B)$$ would count the intersection twice.

</details>

<details class="math-proof" markdown="block">
<summary>Example: Disjoint and increasing covers of the integers</summary>

For counting measure on $$\mathbb Z$$, the sets $$E_n=\{-n,\ldots,n\}$$ increase to $$\mathbb Z$$ and have measure $$2n+1$$. Define $$D_1=E_1$$ and $$D_n=E_n\setminus E_{n-1}=\{-n,n\}$$ for $$n\ge2$$. They are disjoint and cover the same space, so counting by disjoint pieces gives

$$
\mu(\mathbb Z)=3+\sum_{n=2}^{\infty}2=\infty,
$$

in agreement with continuity from below, which gives $$\mu(\mathbb Z)=\lim_n(2n+1)=\infty$$.

</details>

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
