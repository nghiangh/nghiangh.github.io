---
title: Foundation - Measurable Space
slug: measurable-space
topics: [probability]
order: 30
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A sample space $$\Omega$$ describes the possible outcomes of an experiment. To assign probabilities, we also specify which questions about an outcome count as events. For two coin tosses, we might record the entire ordered outcome, or record only the number of heads. In the second case, the outcomes $$HT$$ and $$TH$$ must be treated alike, since they give the same observation. A $$\sigma$$-algebra formalizes the events that can be distinguished at a given level of information.

In [Topological Space]({{ '/writing/topo-space/' | relative_url }}), the open sets describe neighborhoods. Here the measurable sets describe events. Taking the complement of an event describes its failure, and taking a countable union describes the occurrence of at least one event from a sequence. These operations motivate the axioms below.

Throughout, $$\mathbb N=\{1,2,\ldots\}$$ and $$\mathcal P(E)$$ denotes the power set of $$E$$. For $$A\subseteq E$$, write $$A^c=E\setminus A$$.

## Algebras and $$\sigma$$-algebras {#algebras-and-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Algebra of sets)</p>

A nonempty family $$\mathcal A\subseteq\mathcal P(E)$$ is an **algebra of sets** if it is closed under complements and binary unions.

$$
A\in\mathcal A\ \Longrightarrow\ A^c\in\mathcal A,
\qquad
A,B\in\mathcal A\ \Longrightarrow\ A\cup B\in\mathcal A.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Finite operations in an algebra)</p>

Let $$\mathcal A$$ be an algebra on $$E$$. Let $$A,B\in\mathcal A$$ and let $$A_1,\ldots,A_n\in\mathcal A$$ for any $$n\ge1$$.

1. **Empty set and whole space.** $$\varnothing\in\mathcal A$$ and $$E\in\mathcal A$$.
2. **Complement.** $$A^c=E\setminus A\in\mathcal A$$.
3. **Finite union.** $$\displaystyle\bigcup_{i=1}^{n}A_i\in\mathcal A$$.
4. **Finite intersection.** $$\displaystyle\bigcap_{i=1}^{n}A_i\in\mathcal A$$.
5. **Set difference.** $$A\setminus B=\{x\in A:x\notin B\}\in\mathcal A$$.
6. **Symmetric difference.** $$A\triangle B\equiv(A\setminus B)\cup(B\setminus A)\in\mathcal A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **Empty set and whole space.** Since $$\mathcal A$$ is nonempty, choose $$A\in\mathcal A$$. The complement and binary union axioms give $$A^c\in\mathcal A$$ and $$A\cup A^c=E\in\mathcal A$$. Taking the complement of $$E$$ gives $$\varnothing\in\mathcal A$$. These are also the values of the empty intersection and empty union, respectively.
2. **Complement.** The complement axiom gives $$E\setminus A=A^c\in\mathcal A$$.
3. **Finite union.** Set $$U_k=\bigcup_{i=1}^{k}A_i$$. We have $$U_1=A_1\in\mathcal A$$. If $$U_k\in\mathcal A$$ for some $$k<n$$, the binary union axiom gives $$U_{k+1}=U_k\cup A_{k+1}\in\mathcal A$$. Induction gives $$U_n\in\mathcal A$$.
4. **Finite intersection.** Each $$A_i^c$$ belongs to $$\mathcal A$$, and part 3 gives $$\bigcup_{i=1}^{n}A_i^c\in\mathcal A$$. Taking the complement and applying De Morgan's law yields

   $$
   \bigcap_{i=1}^{n}A_i=\left(\bigcup_{i=1}^{n}A_i^c\right)^c\in\mathcal A.
   $$

5. **Set difference.** The set $$B^c$$ belongs to $$\mathcal A$$, and part 4 gives $$A\setminus B=A\cap B^c\in\mathcal A$$.
6. **Symmetric difference.** Part 5 gives both $$A\setminus B\in\mathcal A$$ and $$B\setminus A\in\mathcal A$$. Their union is $$A\triangle B$$, which belongs to $$\mathcal A$$ by the binary union axiom.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (\(\sigma\)-algebra)</p>

A family $$\mathcal F\subseteq\mathcal P(E)$$ is a **$$\sigma$$-algebra** if

1. $$E\in\mathcal F$$.
2. $$A\in\mathcal F\ \Longrightarrow\ A^c\in\mathcal F$$.
3. **(Countable union or $$\sigma$$-union)** $$\bigl(\forall n\in\mathbb N,\ A_n\in\mathcal F\bigr)\ \Longrightarrow\ \displaystyle\bigcup_{n=1}^{\infty}A_n\in\mathcal F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Measurable space and measurable set)</p>

A **measurable space** is a pair $$(E,\mathcal F)$$ consisting of a set $$E$$ and a $$\sigma$$-algebra $$\mathcal F$$ on it. A subset $$A\subseteq E$$ is **measurable** with respect to $$\mathcal F$$ if $$A\in\mathcal F$$. For a sample space $$\Omega$$, these measurable subsets are called **events**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Countable intersections and disjointification)</p>

A $$\sigma$$-algebra is an algebra and is closed under countable intersections. Given $$A_n\in\mathcal F$$, there exist pairwise disjoint $$D_n\in\mathcal F$$ with $$\bigcup_n D_n=\bigcup_n A_n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The empty set belongs to $$\mathcal F$$ as $$E^c$$. A finite union is a countable union padded with empty sets, so $$\mathcal F$$ is an algebra.
2. For a countable family, each $$A_n^c$$ belongs to $$\mathcal F$$. Taking their countable union and then its complement gives

   $$
   \bigcap_{n=1}^{\infty}A_n
   =\left(\bigcup_{n=1}^{\infty}A_n^c\right)^c\in\mathcal F.
   $$

3. Set $$D_1=A_1$$ and $$D_n=A_n\setminus\bigcup_{k<n}A_k$$ for $$n\ge2$$. Each $$D_n$$ is measurable by the algebra rules. For $$m<n$$, $$D_m\subseteq A_m$$ while $$D_n$$ avoids $$A_m$$, so they are disjoint. Every point in the original union belongs to $$D_n$$ at the first index $$n$$ for which it belongs to $$A_n$$. The reverse inclusion follows from $$D_n\subseteq A_n$$.

</details>

The smallest $$\sigma$$-algebra on $$E$$ is $$\{\varnothing,E\}$$, and the largest is $$\mathcal P(E)$$. Both satisfy the axioms directly. If an algebra contains only finitely many **sets**, it is automatically a $$\sigma$$-algebra. Every sequence in it uses only finitely many distinct sets, so its union is a finite union.

<details class="math-proof" markdown="block">
<summary>Counterexample · The finite–cofinite algebra</summary>

On $$\mathbb N$$, let $$\mathcal A$$ consist of the finite sets and the sets with finite complement. Complements exchange the two types. A union of two finite sets is finite. If at least one member is cofinite, the complement of the union is contained in that member's finite complement, so the union is cofinite. Thus $$\mathcal A$$ is an algebra.

Each singleton $$\{2n\}$$ lies in $$\mathcal A$$. Their countable union is the set of even positive integers. The union and its complement are both infinite, so the union lies outside $$\mathcal A$$. Hence this algebra is not a $$\sigma$$-algebra.

</details>

## Generated $$\sigma$$-algebras and observation {#generated-sigma-algebras-and-observation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Generated \(\sigma\)-algebra)</p>

For any family $$\mathcal C\subseteq\mathcal P(E)$$, the **$$\sigma$$-algebra generated by** $$\mathcal C$$ is

$$
\sigma(\mathcal C)
=\bigcap\{\mathcal F\subseteq\mathcal P(E)\mid
  \mathcal F\text{ is a }\sigma\text{-algebra on }E,\ \mathcal C\subseteq\mathcal F\}.
$$

A $$\sigma$$-algebra is **countably generated** if it equals $$\sigma(\mathcal C)$$ for some countable family $$\mathcal C$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence and minimality)</p>

Intersections of $$\sigma$$-algebras on the same set are $$\sigma$$-algebras, including intersections over uncountably many $$\sigma$$-algebras. Consequently, $$\sigma(\mathcal C)$$ is the smallest $$\sigma$$-algebra containing $$\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

In an intersection of $$\sigma$$-algebras, $$E$$ belongs to every family. If $$A$$ belongs to every family, so does $$A^c$$. If each $$A_n$$ belongs to every family, then $$\bigcup_n A_n$$ belongs to each one as well. Thus the intersection satisfies all three axioms. The power set is one of the families in the definition of $$\sigma(\mathcal C)$$, so there is always at least one such family. Their intersection contains $$\mathcal C$$ and lies in every $$\sigma$$-algebra containing $$\mathcal C$$, proving minimality.

</details>

This also gives the generator comparison rule. If $$\mathcal C\subseteq\sigma(\mathcal D)$$, then $$\sigma(\mathcal C)\subseteq\sigma(\mathcal D)$$. To prove equality, it is enough to check the corresponding containment of generators in both directions.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (\(\sigma\)-algebras generated by countable partitions)</p>

Let $$(C_i)_{i\in I}$$ be a finite or countably infinite partition of $$E$$ into nonempty cells. Then

$$
\sigma(\{C_i:i\in I\})
=\left\{\bigcup_{i\in J}C_i\ \middle|\ J\subseteq I\right\}.
$$

In particular, a partition with $$n$$ nonempty cells generates exactly $$2^n$$ measurable sets.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The family on the right contains $$E$$ using all cells. The complement of a union of selected cells is the union of the remaining cells, since the cells are disjoint and cover $$E$$.
2. A countable union of members of this family is still a union of cells. Thus the family is a $$\sigma$$-algebra containing every cell, and the generated $$\sigma$$-algebra is contained in it.
3. Conversely, any subcollection of the partition is countable, so its union belongs to the generated $$\sigma$$-algebra. Distinct selections of cells give distinct unions because each cell is nonempty and disjoint from the other cells. A finite partition with $$n$$ cells has $$2^n$$ selections.

</details>

For a single event $$A\subseteq E$$, the two cells $$A$$ and $$A^c$$ give $$\sigma(\{A\})=\{\varnothing,A,A^c,E\}$$, with repetitions removed. For several events $$A_1,\ldots,A_n$$, the nonempty sets

$$
C_\varepsilon=\bigcap_{i=1}^n A_i^{\varepsilon_i},
\qquad
\varepsilon\in\{0,1\}^n,\quad A_i^1=A_i,\quad A_i^0=A_i^c
$$

form a partition. Each point has a unique membership pattern, which gives the cell containing it. Each cell is measurable in $$\sigma(\{A_1,\ldots,A_n\})$$ by finite intersections and complements, and each $$A_i$$ is the union of the cells whose $$i$$th bit is $$1$$. By generator comparison, the events and the partition generate the same $$\sigma$$-algebra. If all $$2^n$$ patterns occur, the $$\sigma$$-algebra has $$2^{2^n}$$ members.

For the two-toss example, recording the number of heads gives the cells $$\{TT\}$$, $$\{HT,TH\}$$, and $$\{HH\}$$. There are eight events. The event “exactly one head” is one cell. The event “the first toss was heads” contains $$HT$$ and omits $$TH$$, so it is outside this $$\sigma$$-algebra.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Countable dependence on generators)</p>

If $$A\in\sigma(\mathcal C)$$, then $$A\in\sigma(\mathcal C_0)$$ for some at most countable subfamily $$\mathcal C_0\subseteq\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$\mathcal H$$ be the family of sets that belong to $$\sigma(\mathcal C_0)$$ for some at most countable subfamily. It contains $$E$$, using the empty subfamily, and if $$A$$ belongs to $$\sigma(\mathcal C_0)$$ then $$A^c$$ belongs to that same $$\sigma$$-algebra.

For $$A_n\in\mathcal H$$, choose a countable subfamily $$\mathcal C_n$$ that suffices for $$A_n$$. The union $$\mathcal C_*=\bigcup_n\mathcal C_n$$ is at most countable. Every $$A_n$$ lies in $$\sigma(\mathcal C_*)$$ by generator comparison, so their union also lies there. This proves that $$\mathcal H$$ is a $$\sigma$$-algebra.

The family $$\mathcal H$$ contains every generator, since each generator is measurable in the $$\sigma$$-algebra it generates on its own. Hence $$\sigma(\mathcal C)\subseteq\mathcal H$$. The other inclusion follows from $$\sigma(\mathcal C_0)\subseteq\sigma(\mathcal C)$$ for every $$\mathcal C_0\subseteq\mathcal C$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (A \(\sigma\)-algebra cannot be countably infinite)</p>

A $$\sigma$$-algebra is either finite or uncountable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Suppose $$\mathcal F$$ is countably infinite. For each $$x\in E$$, put $$C_x=\bigcap\{A\in\mathcal F:x\in A\}$$. This intersection belongs to $$\mathcal F$$ because the intersected family is at most countable. It contains $$x$$ and is contained in every measurable set containing $$x$$.

If $$C_x\cap C_y\ne\varnothing$$ and $$x\notin C_y$$, the measurable set $$C_x\setminus C_y$$ is a proper subset of $$C_x$$ containing $$x$$, contradicting the definition of $$C_x$$. Thus $$x\in C_y$$ and $$C_x\subseteq C_y$$. Interchanging $$x,y$$ gives equality. The distinct sets $$C_x$$ therefore form a partition, and every measurable set is a union of its cells because it contains $$C_x$$ whenever it contains $$x$$.

If the partition is finite, there are only finitely many possible unions. If it is infinite, it is countably infinite since its cells belong to $$\mathcal F$$. In this case every subcollection of cells has a measurable union, and distinct subcollections give distinct unions, so there are uncountably many measurable sets. Both cases contradict the assumption.

</details>

<!-- ### Trace and countable–cocountable $$\sigma$$-algebras {#trace-and-countablecocountable-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Trace \(\sigma\)-algebra)</p>

For $$R\subseteq E$$, the **trace** of $$\mathcal F$$ on $$R$$ is the family

$$
\mathcal F_R=\{R\cap A\mid A\in\mathcal F\}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The trace contains $$R$$ because $$R=R\cap E$$. If $$B=R\cap A$$, then its complement in $$R$$ is $$R\setminus B=R\cap A^c$$. If $$B_n=R\cap A_n$$ for each $$n$$, then $$\bigcup_n B_n=R\cap\bigcup_n A_n$$. Thus the trace is a $$\sigma$$-algebra on $$R$$. If $$R\in\mathcal F$$, all its traces belong to $$\mathcal F$$ by closure under intersections. Conversely every $$B\in\mathcal F$$ with $$B\subseteq R$$ is its own trace. Hence in this case $$\mathcal F_R=\{B\in\mathcal F:B\subseteq R\}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The \(\sigma\)-algebra generated by singletons)</p>

For any set $$E$$, the $$\sigma$$-algebra generated by all singletons is precisely the **countable–cocountable $$\sigma$$-algebra**,

$$
\mathcal C_E=\{A\subseteq E\mid A\text{ is countable or }A^c\text{ is countable}\}.
$$

Here and below, countable includes finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The family contains $$E$$ and is closed under complements. For a countable union, if every member is countable then the union is countable. If at least one member has countable complement, then the complement of the union lies in that countable complement. Thus the family is a $$\sigma$$-algebra containing all singletons. Conversely, any $$\sigma$$-algebra containing all singletons also contains every countable set as a countable union of singletons, and every cocountable set by taking complements. This proves equality.

</details> -->

## Borel $$\sigma$$-algebras {#borel-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Borel \(\sigma\)-algebra)</p>

For a topological space $$(E,\mathcal T)$$, its **Borel $$\sigma$$-algebra** is $$\mathcal B(E)=\sigma(\mathcal T)$$. A member of $$\mathcal B(E)$$ is a **Borel set**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Borel sets and countable bases)</p>

1. All open and closed sets are Borel. Countable intersections of open sets, called $$G_\delta$$ sets, and countable unions of closed sets, called $$F_\sigma$$ sets, are Borel.
2. In a Hausdorff space all singletons and all countable subsets are Borel.
3. If $$\mathcal U$$ is a countable basis of $$E$$, then $$\mathcal B(E)=\sigma(\mathcal U)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Open sets belong to the generating family, and closed sets are their complements. The countable intersection and union rules give the two stated classes.
2. Each singleton in a Hausdorff space is closed. A countable subset is a countable union of such singletons. [Topological Space · Separation properties]({{ '/writing/topo-space/#separation-properties' | relative_url }})
3. Since each basic set is open, $$\sigma(\mathcal U)\subseteq\mathcal B(E)$$. Conversely, each open set is a union of some basic sets. Because $$\mathcal U$$ is countable, this is a countable union, so every open set belongs to $$\sigma(\mathcal U)$$. Minimality gives the reverse inclusion.

</details>

For the discrete topology, every subset is open, so $$\mathcal B(E)=\mathcal P(E)$$. For the indiscrete topology, the two open sets already form a $$\sigma$$-algebra, so $$\mathcal B(E)=\{\varnothing,E\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Borel \(\sigma\)-algebra of a subspace)</p>

With the subspace topology on $$R\subseteq E$$,

$$
\mathcal B(R)=\{R\cap A\mid A\in\mathcal B(E)\}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The family on the right is the trace $$\sigma$$-algebra of $$\mathcal B(E)$$. It contains all relatively open sets because they have the form $$R\cap U$$ with $$U$$ open in $$E$$. Thus it contains $$\mathcal B(R)$$. Conversely, the family of sets $$A\subseteq E$$ with $$R\cap A\in\mathcal B(R)$$ is a $$\sigma$$-algebra on $$E$$. Taking the trace carries ambient complements to complements in $$R$$ and commutes with countable unions. This family contains all ambient open sets, so it contains $$\mathcal B(E)$$. Hence every trace of a Borel set in $$E$$ lies in $$\mathcal B(R)$$.

</details>

### Generators of the Borel sets on the real line

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Interval generators)</p>

Each of the following families generates $$\mathcal B(\mathbb R)$$ for the usual topology.

1. Bounded open intervals $$(a,b)$$.
2. Half-open intervals $$(a,b]$$ with $$a<b$$.
3. Left rays $$(-\infty,b]$$.

The families still generate $$\mathcal B(\mathbb R)$$ when their finite endpoints are restricted to rationals.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The open intervals with rational endpoints are a countable basis. Hence they generate $$\mathcal B(\mathbb R)$$ by the countable basis theorem. Allowing real endpoints adds only open sets, so the generated $$\sigma$$-algebra stays the same.
2. Each half-open interval is Borel because $$(a,b]=(a,\infty)\cap(-\infty,b]$$. For rational $$a<b$$, reconstruct a basic open interval by

   $$
   (a,b)=\bigcup_{\substack{n\ge1\\b-1/n>a}}(a,b-1/n].
   $$

   Every interval on the right has rational endpoints. Therefore even the rational half-open intervals generate all Borel sets.
3. Each left ray $$(-\infty,b]$$ is closed. For rational $$a<b$$, $$(a,b]=(-\infty,b]\setminus(-\infty,a]$$. This puts all rational half-open intervals in the $$\sigma$$-algebra generated by the rational left rays and proves the claim.

</details>

Left rays of the form $$(-\infty,b)$$ also generate the Borel sets. For rational $$b$$, the closed ray $$(-\infty,b]$$ is the intersection of the open rays $$(-\infty,b+1/n)$$. Allowing all intervals as generators gives the same $$\sigma$$-algebra since each interval is Borel and bounded open intervals already suffice.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dyadic partitions generate the Borel sets)</p>

For $$n\ge0$$, let $$\mathcal D_n=\{(k2^{-n},(k+1)2^{-n}]:k\in\mathbb Z\}$$ and $$\mathcal F_n=\sigma(\mathcal D_n)$$. Then

$$
\mathcal F_n\subseteq\mathcal F_{n+1},
\qquad
\mathcal B(\mathbb R)=\sigma\left(\bigcup_{n\ge0}\mathcal D_n\right)
=\sigma\left(\bigcup_{n\ge0}\mathcal F_n\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Each $$\mathcal D_n$$ is a countable partition. Each cell at level $$n$$ is the union of the two consecutive cells at level $$n+1$$ cut by its midpoint. Thus $$\mathcal D_n\subseteq\mathcal F_{n+1}$$ and $$\mathcal F_n\subseteq\mathcal F_{n+1}$$.

Each dyadic cell is Borel. Conversely, let $$U$$ be an open set and $$x\in U$$. Take $$r>0$$ with $$(x-r,x+r)\subseteq U$$ and then choose $$n$$ with $$2^{-n}<r$$. The cell in $$\mathcal D_n$$ containing $$x$$ lies inside $$(x-r,x+r)$$ because each point of that cell has distance at most $$2^{-n}$$ from $$x$$. Thus $$U$$ is a union of dyadic cells. Since there are countably many cells across all levels, this union is countable and lies in $$\sigma(\bigcup_n\mathcal D_n)$$. For the last equality, a $$\sigma$$-algebra containing the cells at every level contains each $$\mathcal F_n$$, and a $$\sigma$$-algebra containing all $$\mathcal F_n$$ contains all the cells.

</details>

## Measurable functions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Measurable function)</p>

A map $$f:(E,\mathcal F)\to(S,\mathcal G)$$ is **measurable** if

$$
\forall B\in\mathcal G,\qquad
f^{-1}(B)=\{x\in E:f(x)\in B\}\in\mathcal F.
$$

For a real-valued function, the codomain is understood to have $$\mathcal B(\mathbb R)$$ unless specified otherwise.

</div>

A measurable observation turns each measurable set of possible readings into a measurable event on the sample space. For example, a real-valued observation $$X$$ makes $$\{X\le a\}=X^{-1}((-\infty,a])$$ an event for each threshold $$a$$. On a probability space, such a measurable real-valued observation is a **random variable**.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Testing measurability on generators)</p>

If $$\mathcal G=\sigma(\mathcal C)$$, then $$f:(E,\mathcal F)\to(S,\mathcal G)$$ is measurable if and only if $$f^{-1}(C)\in\mathcal F$$ for every $$C\in\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The forward implication follows from $$\mathcal C\subseteq\mathcal G$$. For the converse, define $$\mathcal H=\{B\subseteq S:f^{-1}(B)\in\mathcal F\}$$. Then $$S\in\mathcal H$$ because $$f^{-1}(S)=E$$. For complements and countable unions the inverse image rules give

$$
f^{-1}(S\setminus B)=E\setminus f^{-1}(B),\qquad
f^{-1}\left(\bigcup_{n=1}^{\infty}B_n\right)=\bigcup_{n=1}^{\infty}f^{-1}(B_n).
$$

Thus $$\mathcal H$$ is a $$\sigma$$-algebra. The assumption puts $$\mathcal C$$ in $$\mathcal H$$, so $$\sigma(\mathcal C)\subseteq\mathcal H$$. Every member of the codomain $$\sigma$$-algebra therefore has a measurable inverse image.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Threshold test for real-valued functions)</p>

For $$f:E\to\mathbb R$$,

$$
f\text{ is measurable}
\quad\Longleftrightarrow\quad
\forall q\in\mathbb Q,\ \{x\in E:f(x)\le q\}\in\mathcal F.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The rational closed left rays form a generating family for $$\mathcal B(\mathbb R)$$. Their inverse images under $$f$$ are exactly the stated threshold sets, so the generator test applies.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Continuity, composition, and the choice of \(\sigma\)-algebras)</p>

1. A continuous map is measurable when the domain and codomain carry their Borel $$\sigma$$-algebras.
2. Compositions of measurable maps are measurable.
3. If a map is measurable for a given pair of $$\sigma$$-algebras, enlarging the domain $$\sigma$$-algebra or shrinking the codomain $$\sigma$$-algebra preserves measurability.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. A continuous map pulls back each open set to an open set, so its inverse image is Borel in the domain. The open sets generate the codomain Borel $$\sigma$$-algebra, and the generator test applies.
2. For measurable $$f:E\to S$$ and $$g:S\to T$$, the inverse image of a measurable $$B\subseteq T$$ under $$g$$ is measurable in $$S$$. Its inverse image under $$f$$ is measurable in $$E$$ and equals $$(g\circ f)^{-1}(B)$$.
3. The inverse images required when the codomain family is smaller were already measurable for the larger codomain family. Enlarging the domain $$\sigma$$-algebra retains every previously measurable inverse image.

</details>

A map from a space with the power-set $$\sigma$$-algebra is measurable because every possible inverse image is allowed. A map into a space with the trivial $$\sigma$$-algebra is measurable because the only inverse images to check are $$\varnothing$$ and the whole domain. For $$A\subseteq E$$, the indicator $$\mathbf 1_A$$ is measurable exactly when $$A\in\mathcal F$$. For necessity, pull back the Borel singleton $$\{1\}$$. For sufficiency, any inverse image under an indicator is one of $$\varnothing,A,A^c,E$$ depending on whether the target set contains $$0$$ and $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (\(\sigma\)-algebra generated by a map)</p>

For a set $$E$$, a measurable space $$(S,\mathcal G)$$, and an arbitrary map $$f:E\to S$$, put

$$
\sigma(f)=\{f^{-1}(B)\mid B\in\mathcal G\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Smallest \(\sigma\)-algebra making observations measurable)</p>

The family $$\sigma(f)$$ is the smallest $$\sigma$$-algebra on $$E$$ making $$f$$ measurable. For a family of maps $$f_i:E\to(S_i,\mathcal G_i)$$, the smallest $$\sigma$$-algebra making every $$f_i$$ measurable is

$$
\sigma(f_i:i\in I)
=\sigma\bigl(\{f_i^{-1}(B)\mid i\in I,\ B\in\mathcal G_i\}\bigr).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For a single map, $$f^{-1}(S)=E$$. Because inverse images commute with complements and countable unions, the complement or countable union of members of $$\sigma(f)$$ is again the inverse image of a member of $$\mathcal G$$. Thus $$\sigma(f)$$ is a $$\sigma$$-algebra, and $$f$$ is measurable with that domain. Any other domain $$\sigma$$-algebra making $$f$$ measurable must contain every one of those inverse images.

For a family of maps, an admissible domain $$\sigma$$-algebra must contain the inverse images for every index. The $$\sigma$$-algebra generated by those sets makes each map measurable and is contained in every other $$\sigma$$-algebra with that property.

</details>

For the two-toss example, let $$X$$ record the number of heads. The three fibers $$X^{-1}(\{0\})$$, $$X^{-1}(\{1\})$$, and $$X^{-1}(\{2\})$$ are the cells of the partition. Every inverse image of a Borel subset of $$\mathbb R$$ is a union of these fibers, and each such union is the inverse image of a finite set of possible readings. Hence $$\sigma(X)$$ is exactly the eight-event $$\sigma$$-algebra described earlier.

## Product measurable spaces

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Product \(\sigma\)-algebra)</p>

For measurable spaces $$(E,\mathcal F)$$ and $$(S,\mathcal G)$$, the **product $$\sigma$$-algebra** on $$E\times S$$ is

$$
\mathcal F\otimes\mathcal G
=\sigma\bigl(\{A\times B:A\in\mathcal F,\ B\in\mathcal G\}\bigr).
$$

The generating sets are measurable rectangles. The $$\sigma$$-algebra also contains sets obtained by combining rectangles through countable set operations.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Projections and coordinate functions)</p>

Let $$p_1(x,y)=x$$ and $$p_2(x,y)=y$$. Then

$$
\mathcal F\otimes\mathcal G=\sigma(p_1,p_2).
$$

A map $$h=(h_1,h_2)$$ from a measurable space into $$E\times S$$ is measurable for the product $$\sigma$$-algebra if and only if both coordinate maps are measurable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The projection inverse images $$p_1^{-1}(A)=A\times S$$ and $$p_2^{-1}(B)=E\times B$$ are measurable rectangles for $$A\in\mathcal F$$ and $$B\in\mathcal G$$. Thus the projections are measurable, so $$\sigma(p_1,p_2)\subseteq\mathcal F\otimes\mathcal G$$.
2. Every generating rectangle is $$A\times B=p_1^{-1}(A)\cap p_2^{-1}(B)$$. These intersections belong to $$\sigma(p_1,p_2)$$, which proves the reverse inclusion.
3. If $$h$$ is measurable, so are $$h_1=p_1\circ h$$ and $$h_2=p_2\circ h$$. Conversely, if both coordinates are measurable, then $$h^{-1}(A\times B)=h_1^{-1}(A)\cap h_2^{-1}(B)$$ is measurable for every generating rectangle. The generator test gives measurability of $$h$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Products of generating families)</p>

Suppose $$\mathcal F=\sigma(\mathcal A)$$ and $$\mathcal G=\sigma(\mathcal C)$$. Then

$$
\sigma\bigl(\{A\times C:A\in\mathcal A,\ C\in\mathcal C\}\bigr)
\subseteq\mathcal F\otimes\mathcal G.
$$

Equality holds if $$E\in\mathcal A$$ and $$S\in\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Each generating rectangle on the left belongs to the product $$\sigma$$-algebra, proving the inclusion. Now assume the two generating families contain their entire spaces. Then the left-hand $$\sigma$$-algebra contains $$A\times S$$ and $$E\times C$$ for all $$A\in\mathcal A$$ and $$C\in\mathcal C$$. These are the inverse images of the factor generators under the two projections. The generator test makes both projections measurable for the left-hand $$\sigma$$-algebra. Since the product $$\sigma$$-algebra is the smallest one that makes both projections measurable, the reverse inclusion follows.

</details>

For nonempty proper events $$A\subset E$$ and $$B\subset S$$, the product $$\sigma(\{A\})\otimes\sigma(\{B\})$$ has four nonempty cells, obtained by pairing $$A,A^c$$ with $$B,B^c$$. It therefore has sixteen members. Starting from just the rectangle $$A\times B$$ gives only four sets, because it distinguishes that rectangle from its complement. Adding the whole space to each generating family leaves each factor $$\sigma$$-algebra unchanged and supplies the strips needed in the theorem.

<!-- ### Sections and measurable diagonals

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Sections)</p>

For $$D\subseteq E\times S$$, its **sections** at $$x\in E$$ and $$y\in S$$ are

$$
D_x=\{v\in S:(x,v)\in D\},\qquad
D^y=\{u\in E:(u,y)\in D\}.
$$

For a function on the product, the corresponding sections fix one coordinate and leave the other variable free.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Measurability of sections)</p>

If $$D\in\mathcal F\otimes\mathcal G$$, then $$D_x\in\mathcal G$$ and $$D^y\in\mathcal F$$ for every $$x,y$$. If $$h:E\times S\to T$$ is measurable with the product $$\sigma$$-algebra on its domain, then $$h(x,\cdot)$$ and $$h(\cdot,y)$$ are measurable for every fixed coordinate.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$x\in E$$ and define $$a_x(v)=(x,v)$$. For a measurable rectangle $$A\times B$$, the inverse image under $$a_x$$ equals $$B$$ if $$x\in A$$ and $$\varnothing$$ otherwise. Hence $$a_x$$ is measurable by the generator test. The same check for $$b_y(u)=(u,y)$$ gives either $$A$$ or $$\varnothing$$, so $$b_y$$ is measurable. The set sections are $$D_x=a_x^{-1}(D)$$ and $$D^y=b_y^{-1}(D)$$. The function sections are $$h\circ a_x$$ and $$h\circ b_y$$, which are measurable by composition.

</details>

For example, if $$A\times B$$ is nonempty and measurable, choose $$x\in A$$ and $$y\in B$$. The corresponding sections are $$B$$ and $$A$$, so both factors are measurable. The nonempty hypothesis matters because an empty product has empty sections regardless of its other factor.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Measurable diagonal)</p>

A measurable space $$(S,\mathcal G)$$ has a **measurable diagonal** if

$$
\Delta_S=\{(x,x):x\in S\}\in\mathcal G\otimes\mathcal G.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Diagonals, point separation, and graphs)</p>

1. The diagonal of $$(S,\mathcal G)$$ is measurable exactly when some countable family $$(B_n)$$ of measurable sets separates points. This means that for any distinct $$x,y$$, some $$B_n$$ contains exactly one of them.
2. If the diagonal is measurable, every singleton is measurable. Moreover, if $$f:(E,\mathcal F)\to(S,\mathcal G)$$ is measurable, then its graph belongs to $$\mathcal F\otimes\mathcal G$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If a countable measurable family separates points, then

   $$
   \Delta_S=\bigcap_n\bigl[(B_n\times B_n)\cup(B_n^c\times B_n^c)\bigr].
   $$

   Each diagonal pair has matching membership in all the sets $$B_n$$, and every pair of distinct points disagrees on at least one membership test. Thus the equality holds and the diagonal is measurable.

   Conversely, suppose $$\Delta_S\in\mathcal G\otimes\mathcal G$$. By countable dependence on generators, the diagonal belongs to the $$\sigma$$-algebra generated by a countable family of measurable rectangles $$A_n\times B_n$$. If distinct $$x,y$$ had the same membership in every $$B_n$$, then $$(x,x)$$ and $$(x,y)$$ would have the same membership in every rectangle $$A_n\times B_n$$. The family of subsets of $$S\times S$$ on which these two pairs have matching membership is a $$\sigma$$-algebra. It is closed under complement and countable union because those operations preserve agreement. Hence the two pairs would have matching membership in the diagonal itself. That is impossible since only $$(x,x)$$ belongs to the diagonal. Thus the countable family of second-coordinate sets separates points.
2. The section of $$\Delta_S$$ at $$x$$ is $$\{x\}$$, so it is measurable. For the graph, use $$H:E\times S\to S\times S$$ defined by $$H(x,y)=(f(x),y)$$. Its first coordinate is a composition of the first projection with $$f$$, and its second coordinate is a projection. Both are measurable, so $$H$$ is measurable. Its inverse image of $$\Delta_S$$ is exactly $$\{(x,f(x)):x\in E\}$$, proving graph measurability.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample · Measurable sections do not imply product measurability</summary>

Give an uncountable set $$S$$ the countable–cocountable $$\sigma$$-algebra $$\mathcal C_S$$. For each set in a countable family from $$\mathcal C_S$$, choose its countable side, either the set or its complement. The union of these sides is countable. Any two points outside the union agree on every membership test in the family. Therefore no such family separates points, and the diagonal is not in $$\mathcal C_S\otimes\mathcal C_S$$. Yet each section of the diagonal is a singleton and is measurable in $$\mathcal C_S$$.

</details> -->

<!-- ### General products

For a family of measurable spaces $$(E_i,\mathcal F_i)_{i\in I}$$, the product $$\sigma$$-algebra on $$\prod_{i\in I}E_i$$ is generated by the **cylinders**

$$
\{x:x_j\in A_j\text{ for every }j\in J\},
\qquad J\subseteq I\text{ finite},\quad A_j\in\mathcal F_j.
$$

Each cylinder is a finite intersection of sets $$p_j^{-1}(A_j)$$, and the single-coordinate inverse images are themselves cylinders. Thus the product $$\sigma$$-algebra is exactly $$\sigma(p_i:i\in I)$$. A map into the product is measurable if and only if every coordinate function is measurable. Indeed, the inverse image of each cylinder under the map is the finite intersection of the corresponding coordinate inverse images. Conversely, the coordinates are compositions with measurable projections. For a finite index set, this is the $$\sigma$$-algebra generated by products of measurable sets in the factors.

Fixing coordinate $$j$$ at $$u\in E_j$$ defines an insertion map from the product of the other factors into the full product. Its $$j$$th coordinate is constant at $$u$$, and each other coordinate is a projection. Constant maps are measurable because their inverse images are either empty or the whole domain. The coordinate test therefore shows that the insertion map is measurable. Inverse images and compositions with this map give measurable sections of measurable sets and functions.

For a stochastic process $$(X_t)_{t\in I}$$ with state space $$S$$, the associated map into $$S^I$$ sends an outcome to its trajectory. Under the product $$\sigma$$-algebra, coordinate measurability is exactly what is needed for the trajectory map to be measurable.

## Borel products and Euclidean spaces

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Product of Borel \(\sigma\)-algebras)</p>

Give $$E\times S$$ the product topology. Then

$$
\mathcal B(E)\otimes\mathcal B(S)\subseteq\mathcal B(E\times S).
$$

Equality holds if both factors are second countable. In particular, it holds for separable metric spaces, and $$\mathcal B(\mathbb R^n)=\mathcal B(\mathbb R)^{\otimes n}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The coordinate projections are continuous in the product topology, hence Borel measurable. Each Borel rectangle is the intersection of two projection inverse images, so it is Borel in the product. The generated product $$\sigma$$-algebra is therefore contained in $$\mathcal B(E\times S)$$.
2. If the two spaces have countable bases, rectangles made from their basic sets form a countable basis for the product topology. Every product-open set is a union of a subfamily of this countable basis and hence is in $$\mathcal B(E)\otimes\mathcal B(S)$$. Taking the generated $$\sigma$$-algebra gives the reverse inclusion.
3. In a separable metric space, choose a countable dense set $$D$$. Balls with centers in $$D$$ and positive rational radii form a countable basis. Indeed, for $$x\in B(x,r)$$ choose $$a\in D$$ with $$d(a,x)<r/3$$, and then a rational $$s$$ with $$d(a,x)<s<r-d(a,x)$$. We have $$x\in B(a,s)\subseteq B(x,r)$$ by the triangle inequality. This proves the basis property for every neighborhood. Finally, Euclidean topology agrees with the finite product topology from the real line, and finite products of countable bases are countable, giving the stated equality on $$\mathbb R^n$$. [Topological Space · Product topologies]({{ '/writing/topo-space/#product-topologies' | relative_url }})

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample · The product inclusion can be strict</summary>

Let $$S=\mathcal P(\mathbb R)$$ with the discrete topology. Then $$S\times S$$ with the product topology is discrete because each singleton is the product of two open singletons. Thus the diagonal is Borel for the product topology. A countable family of subsets of $$S$$ can distinguish at most as many points as there are binary sequences, by assigning each point its sequence of membership bits. This cardinality is that of $$\mathbb R$$, whereas $$S$$ has strictly larger cardinality by Cantor's theorem. Consequently, no countable family separates all the points of $$S$$. The measurable diagonal criterion gives $$\Delta_S\notin\mathcal B(S)\otimes\mathcal B(S)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Measurable diagonals in second-countable Hausdorff spaces)</p>

If $$S$$ is Hausdorff and second countable, then its diagonal belongs to $$\mathcal B(S)\otimes\mathcal B(S)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Hausdorff separation makes the diagonal closed in the product topology, so the diagonal belongs to $$\mathcal B(S\times S)$$. Second countability identifies this Borel $$\sigma$$-algebra with $$\mathcal B(S)\otimes\mathcal B(S)$$. [Topological Space · Hausdorff spaces and the diagonal]({{ '/writing/topo-space/#product-topologies' | relative_url }})

</details> -->

## Operations on real-valued measurable functions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Arithmetic of measurable functions)</p>

If $$f,g:E\to\mathbb R$$ are measurable and $$a\in\mathbb R$$, then $$f+g$$, $$f-g$$, $$fg$$, and $$af$$ are measurable. If $$g$$ is nowhere zero, then $$f/g$$ is measurable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

By the coordinate test, $$x\mapsto(f(x),g(x))$$ is measurable with values in $$\mathbb R^2$$ equipped with its product Borel $$\sigma$$-algebra. This is the Euclidean Borel $$\sigma$$-algebra. Addition, subtraction, and multiplication on $$\mathbb R^2$$ are continuous, so they are Borel measurable. Composing these operations with the pair of functions gives $$f+g$$, $$f-g$$, and $$fg$$. Likewise $$t\mapsto at$$ is continuous and gives measurability of $$af$$ by composition.

If $$g$$ is nowhere zero, regard it as a map into $$\mathbb R\setminus\{0\}$$. This map is measurable for the trace Borel $$\sigma$$-algebra: the inverse image of a trace agrees with the inverse image of the corresponding ambient Borel set because all values of $$g$$ lie in the subspace. The reciprocal function is continuous on that subspace, so $$1/g$$ is measurable. Multiplying this function by $$f$$ gives $$f/g$$.

</details>

In particular, the real-valued measurable functions on $$E$$ form a real vector space under pointwise addition and scalar multiplication. The bounded measurable functions form a subspace, since a sum of bounded functions and a scalar multiple of a bounded function are bounded. On a nonempty domain this subspace carries the supremum norm $$\lVert f\rVert_\infty=\sup_{x\in E}\lvert f(x)\rvert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Pointwise limits are measurable)</p>

If each $$f_n:E\to\mathbb R$$ is measurable and $$f_n(x)\to f(x)\in\mathbb R$$ for every $$x\in E$$, then $$f$$ is measurable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For any $$a\in\mathbb R$$,

$$
\{f<a\}
=\bigcup_{\substack{q\in\mathbb Q\\q<a}}\;
  \bigcup_{N=1}^\infty\
  \bigcap_{n\ge N}\{f_n\le q\}.
$$

If $$f(x)<a$$, choose a rational $$q$$ with $$f(x)<q<a$$. Convergence guarantees that $$f_n(x)\le q$$ for all sufficiently large $$n$$. Conversely, eventual bounds $$f_n(x)\le q<a$$ imply $$f(x)\le q<a$$ by taking the real limit. This proves the identity.

Every set on the right is constructed by countable operations from measurable threshold sets. Therefore $$\{f<a\}$$ is measurable. Since the open left rays generate $$\mathcal B(\mathbb R)$$, the generator test gives measurability of $$f$$.

</details>

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
