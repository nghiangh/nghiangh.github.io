---
title: Foundation - Positive Measure
slug: positive-measure
topics: [probability]
order: 50
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

In this section, we study some special structures in measure theory, such as $$\lambda-\text{system}$$ and $$\pi-\text{system}$$, and how a positive measure on an $$\sigma-\text{algebra}$$ exists uniquely. This is a hard section, students can skip this one for the first read.

Fix a set $$\Omega$$. We begin with families of subsets of $$\Omega$$ and ask which set operations keep us inside each family. Throughout, $$\mathcal A \in \mathcal P (\Omega)$$, $$A^c=\Omega\setminus A$$ and $$\sqcup$$ denotes a disjoint union.

## π-systems

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (\(\pi\)-system)</p>

A **$$\pi-\text{system}$$** is a nonempty family $$\mathcal P\subseteq \mathcal P(\Omega)$$ that satisfies the following axioms:

1. $$\varnothing\ne\mathcal P$$.

2. $$\forall A,B\in\mathcal P,\qquad A\cap B\in\mathcal P$$.

</div>

As in [Measurable Space]({{ '/writing/measurable-space/' | relative_url }}), write $$\mathbb N=\{1,2,\ldots\}$$. Here $$\mathcal P(\Omega)$$ is the power set, while $$\mathcal P$$ alone denotes the $$\pi$$-system introduced above. The defining rule concerns two sets, but it is natural to extend to any nonempty finite list. First form $$A_1\cap A_2$$, which belongs to the system. Intersect that result with $$A_3$$ and continue. Inductively,

$$
\bigcap_{i=1}^n A_i\in\mathcal P, \quad \forall n \ge 1
$$

**Example.** The empty set and all bounded half-open intervals $$(a,b]$$ form a $$\pi$$-system on $$\mathbb R$$. For two such intervals, set $$u=\max(a,c)$$ and $$v=\min(b,d)$$. A point belongs to both intervals exactly when it is strictly above $$u$$ and at most $$v$$:

$$
(a,b]\cap(c,d]=
\begin{cases}
(u,v], & u<v,\\
\varnothing, & u\ge v.
\end{cases}
$$

The complement of a bounded interval is outside this family, and the union of two separated intervals is outside it as well. This example separates closure under intersections from closure under complements and unions.

## λ-systems

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (\(\lambda\)-system or Dynkin system)</p>

A **$$\lambda-\text{system}$$** (or **Dynkin system**) is a family $$\mathcal L\subseteq \mathcal P(\Omega)$$ that satisfies the following axioms:

1. $$\Omega\in\mathcal L$$.

2. $$\forall A\in\mathcal L, A^c\in\mathcal L$$.

3. For every pairwise disjoint sequence $$(A_n)_{n\ge1}$$ in $$\mathcal L$$, $$\displaystyle\bigcup_{n=1}^{\infty}A_n\in\mathcal L$$.

</div>

In other words, $$\lambda-\text{system}$$ is a family of sets that is closed under the finitely countable union operator. We also have another equivalent way to define $$\lambda-\text{system}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (An equivalent definition of a \(\lambda\)-system)</p>

A family $$\mathcal L\subseteq\mathcal P(\Omega)$$ is a **$$\lambda$$-system** if and only if it satisfies the following conditions:

1. $$\mathcal L\ne\varnothing$$.
2. $$A\in\mathcal L\ \Longrightarrow\ A^c\in\mathcal L$$.
3. For any finite or countably infinite pairwise disjoint family $$(A_i)_{i\in I}$$ in $$\mathcal L$$, $$\displaystyle\bigcup_{i\in I} A_i\in\mathcal L$$.

Under either definition, $$\Omega,\varnothing\in\mathcal L$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

**From the definition above.** Since $$\Omega\in\mathcal L$$, the family is nonempty. Taking the complement gives $$\varnothing=\Omega^c\in\mathcal L$$. The countable disjoint-union axiom also applies to a finite disjoint family $$A_1,\ldots,A_m$$: set $$A_n=\varnothing$$ for $$n>m$$, so

$$
\bigcup_{i=1}^m A_i=\bigcup_{n=1}^{\infty} A_n\in\mathcal L.
$$

**From the three conditions.** Choose $$A\in\mathcal L$$ by nonemptiness. Condition 2 gives $$A^c\in\mathcal L$$. Since $$A\cap A^c=\varnothing$$, condition 3 gives $$\Omega=A\sqcup A^c\in\mathcal L$$. Taking its complement gives $$\varnothing\in\mathcal L$$. Conditions 2 and 3 already supply the complement and countable disjoint-union axioms, so $$\mathcal L$$ is a $$\lambda$$-system.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Nested differences and monotone limits)</p>

Let $$\mathcal L\subseteq\mathcal P(\Omega)$$ be a $$\lambda$$-system.

1. **Nested differences.** For all $$A,B\in\mathcal L$$,

   $$
   A\subseteq B\ \Longrightarrow\ B\setminus A\in\mathcal L.
   $$

2. **Increasing unions.** For every sequence $$(A_n)_{n\ge1}$$ in $$\mathcal L$$,

   $$
   \bigl(\forall n\in\mathbb N,\ A_n\subseteq A_{n+1}\bigr)
   \ \Longrightarrow\ \bigcup_{n=1}^{\infty}A_n\in\mathcal L.
   $$

3. **Decreasing intersections.** For every sequence $$(A_n)_{n\ge1}$$ in $$\mathcal L$$,

   $$
   \bigl(\forall n\in\mathbb N,\ A_{n+1}\subseteq A_n\bigr)
   \ \Longrightarrow\ \bigcap_{n=1}^{\infty}A_n\in\mathcal L.
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

**1. Nested differences.** The complement axiom gives $$B^c\in\mathcal L$$. Since $$A\subseteq B$$, we have $$A\cap B^c=\varnothing$$. Closure under finite disjoint unions and complements gives

$$
A\sqcup B^c\in\mathcal L
\quad\Longrightarrow\quad
B\setminus A=(A\sqcup B^c)^c\in\mathcal L.
$$

**2. Increasing unions.** Define $$D_1=A_1$$ and $$D_n=A_n\setminus A_{n-1}$$ for $$n\ge2$$. By Part 1, each $$D_n$$ belongs to $$\mathcal L$$. For $$i<j$$, we have $$D_i\subseteq A_i\subseteq A_{j-1}$$, while $$D_j\cap A_{j-1}=\varnothing$$. Hence $$D_i\cap D_j=\varnothing$$. Also, $$A_m=\bigsqcup_{n=1}^m D_n$$ for each $$m\ge1$$, so the countable disjoint-union axiom gives

$$
\bigcup_{m=1}^{\infty}A_m
=\bigsqcup_{n=1}^{\infty}D_n\in\mathcal L.
$$

**3. Decreasing intersections.** Set $$B_n=A_n^c\in\mathcal L$$. The inclusion $$A_{n+1}\subseteq A_n$$ gives $$B_n\subseteq B_{n+1}$$. By Part 2, $$\bigcup_{n=1}^{\infty}B_n\in\mathcal L$$. Taking the complement and applying De Morgan's law gives

$$
\bigcap_{n=1}^{\infty}A_n
=\left(\bigcup_{n=1}^{\infty}B_n\right)^c\in\mathcal L.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Monotone class)</p>

A **monotone class** is a family $$\mathcal M\subseteq \mathcal P(\Omega)$$ that satisfies the following conditions for every sequence $$(A_n)_{n\ge1}$$ in $$\mathcal M$$:

1. $$A_1\subseteq A_2\subseteq\cdots\ \Longrightarrow\ \displaystyle\bigcup_{n=1}^{\infty} A_n\in\mathcal M$$.

2. $$A_1\supseteq A_2\supseteq\cdots\ \Longrightarrow\ \displaystyle\bigcap_{n=1}^{\infty} A_n\in\mathcal M$$.

</div>

The proposition shows that every $$\lambda$$-system is a monotone class. There is a useful converse: if a monotone class contains $$\Omega$$ and is closed under nested differences, it is a $$\lambda$$-system. Indeed, use $$\Omega\setminus A$$ for complements. For disjoint $$A,B$$, the inclusion $$B\subseteq A^c$$ gives $$A^c\setminus B$$ in the class, whose complement is $$A\cup B$$. Iterate this finite disjoint-union rule and apply increasing-union closure to the partial unions of a disjoint sequence.

**Example.** On $$\Omega=\{1,2,3,4\}$$, take $$\varnothing$$, $$\Omega$$, and every two-element subset. Complements stay in the family. Two disjoint two-element members already exhaust $$\Omega$$, so every disjoint union stays in the family. However, $$\{1,2\}\cap\{1,3\}=\{1\}$$ lies outside it. Thus a $$\lambda$$-system can fail to be a $$\pi$$-system.

## Semi-algebras

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Semi-algebra)</p>

A **semi-algebra** is a family $$\mathcal S\subseteq \mathcal P(\Omega)$$ that satisfies the following axioms:

1. $$\varnothing,\Omega\in\mathcal S$$.

2. $$\forall A,B\in\mathcal S,\qquad A\cap B\in\mathcal S$$.

3. For every $$A\in\mathcal S$$, there are pairwise disjoint $$B_1,\ldots,B_m\in\mathcal S$$ with $$m\ge1$$ such that $$A^c=\bigsqcup_{i=1}^m B_i$$.

</div>

Every semi-algebra is a $$\pi$$-system. Its complement property allows the complement to consist of several basic pieces.

**Example.** On $$\mathbb R$$, take $$\varnothing$$, $$\mathbb R$$, all bounded intervals $$(a,b]$$, and the rays $$(-\infty,b]$$ and $$(a,\infty)$$. Intersecting two nonempty members keeps the larger lower endpoint and the smaller upper endpoint, with the empty set as a possible result. For a bounded member, the complement has the disjoint decomposition

$$
(a,b]^c=(-\infty,a]\sqcup(b,\infty).
$$

A ray has the opposite ray as its complement. This gives a semi-algebra. Because the two-ray complement of a nonempty bounded interval is outside the family, it also gives an example of a semi-algebra that fails the complement rule of a $$\lambda$$-system.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Algebra)</p>

An **algebra of sets** is a nonempty family $$\mathcal A\subseteq \mathcal P(\Omega)$$ that satisfies the following axioms:

1. $$\forall A\in\mathcal A,\qquad A^c\in\mathcal A$$.

2. $$\forall A,B\in\mathcal A,\qquad A\cup B\in\mathcal A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The algebra generated by a semi-algebra)</p>

Let $$\mathcal S\subseteq\mathcal P(\Omega)$$ be a semi-algebra. Define

$$
\mathcal A=\left\{
\bigsqcup_{i=1}^{m} S_i :
m\in\mathbb N,\ S_1,\ldots,S_m\in\mathcal S
\text{ are pairwise disjoint}
\right\}.
$$

1. **Algebra.** $$\mathcal A$$ is an algebra on $$\Omega$$ and $$\mathcal S\subseteq\mathcal A$$.
2. **Minimality.** For any algebra $$\mathcal B$$ on $$\Omega$$, $$\mathcal S\subseteq\mathcal B\ \Longrightarrow\ \mathcal A\subseteq\mathcal B$$.
3. **Generated $$\sigma$$-algebra.** $$\sigma(\mathcal A)=\sigma(\mathcal S)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

**1. Verify the algebra axioms.** The case $$m=1$$ gives $$\mathcal S\subseteq\mathcal A$$, so $$\Omega\in\mathcal A$$. For arbitrary $$A,B\in\mathcal A$$, choose representations

$$
A=\bigsqcup_{i=1}^m A_i,\qquad B=\bigsqcup_{j=1}^r B_j,
\qquad A_i,B_j\in\mathcal S.
$$

Distributing intersection over the unions gives

$$
A\cap B=\bigsqcup_{i=1}^m\bigsqcup_{j=1}^r(A_i\cap B_j).
$$

Each piece belongs to $$\mathcal S$$ by intersection closure. If two index pairs differ, then their first indices differ or their second indices differ. In the first case, the two pieces lie in distinct disjoint $$A_i$$. In the second case, they lie in distinct disjoint $$B_j$$. Thus the displayed union is disjoint and belongs to $$\mathcal A$$.

By the semi-algebra complement axiom, each $$A_i^c$$ is a finite disjoint union of members of $$\mathcal S$$, hence belongs to $$\mathcal A$$. Iterating the binary intersection rule just proved and applying De Morgan's law gives

$$
A^c=\bigcap_{i=1}^m A_i^c\in\mathcal A.
$$

Finally, $$A\cup B=(A^c\cap B^c)^c\in\mathcal A$$. This establishes the complement and binary union axioms.

**2. Prove minimality.** Let $$\mathcal B$$ be any algebra containing $$\mathcal S$$. If $$A\in\mathcal A$$, each piece in its defining representation belongs to $$\mathcal S\subseteq\mathcal B$$. Closure of $$\mathcal B$$ under finite unions gives $$A\in\mathcal B$$. Hence $$\mathcal A\subseteq\mathcal B$$.

**3. Compare the generated $$\sigma$$-algebras.** Because $$\mathcal S\subseteq\mathcal A$$, we have $$\sigma(\mathcal S)\subseteq\sigma(\mathcal A)$$. Conversely, $$\sigma(\mathcal S)$$ is an algebra containing $$\mathcal S$$, so Part 2 gives $$\mathcal A\subseteq\sigma(\mathcal S)$$. Since $$\sigma(\mathcal S)$$ is a $$\sigma$$-algebra, this implies $$\sigma(\mathcal A)\subseteq\sigma(\mathcal S)$$.

</details>

Every $$\sigma$$-algebra is both a $$\pi$$-system and a $$\lambda$$-system. The reverse implication uses **both** closure rules:

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (A π-system that is also a λ-system)</p>

If a family $$\mathcal C$$ is both a $$\pi$$-system and a $$\lambda$$-system, then it is a $$\sigma$$-algebra.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The $$\lambda$$-system rules give $$\Omega$$ and closure under complements. Together with the $$\pi$$-system intersection rule, De Morgan's law gives closure under finite unions. For an arbitrary sequence $$A_n\in\mathcal C$$, put $$F_n=\bigcup_{j=1}^n A_j$$. Each $$F_n$$ is in $$\mathcal C$$, and $$F_n\subseteq F_{n+1}$$. Increasing-union closure from the $$\lambda$$-system rules gives

$$
\bigcup_{n=1}^{\infty}A_n=\bigcup_{n=1}^{\infty}F_n\in\mathcal C.
$$

This verifies all the $$\sigma$$-algebra rules.

</details>

The same partial-union argument shows that an **algebra which is a monotone class** is a $$\sigma$$-algebra. Finite closure alone is weaker: the finite and cofinite subsets of $$\mathbb N$$ form an algebra, yet the union of the singleton even integers is neither finite nor cofinite.

Dynkin's theorem now bridges the two closure rules. Starting from a $$\pi$$-system, it shows that the smallest $$\lambda$$-system containing it is also closed under intersections, and therefore is the generated $$\sigma$$-algebra.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Dynkin’s \(\pi\)–\(\lambda\) theorem)</p>

If $$\mathcal P$$ is a $$\pi$$-system and $$\mathcal L$$ is a $$\lambda$$-system with $$\mathcal P\subseteq\mathcal L$$, then $$\sigma(\mathcal P)\subseteq\mathcal L$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$\mathcal D$$ be the intersection of all $$\lambda$$-systems containing $$\mathcal P$$. The closure rules hold in each family in the intersection, so $$\mathcal D$$ is the smallest such $$\lambda$$-system. Since $$\sigma(\mathcal P)$$ is itself a $$\lambda$$-system, we have $$\mathcal D\subseteq\sigma(\mathcal P)$$. It remains to show that $$\mathcal D$$ is closed under intersections.

**1. Fix a set from the generator.** For $$A\in\mathcal D$$, define

$$
\mathcal D_A=\{B\in\mathcal D:A\cap B\in\mathcal D\}.
$$

This is a $$\lambda$$-system. It contains $$\Omega$$ because $$A\cap\Omega=A$$. For $$B\in\mathcal D_A$$, the set $$A\cap B^c=A\setminus(A\cap B)$$ belongs to $$\mathcal D$$ by closure under nested differences. For a disjoint sequence $$B_n$$ in $$\mathcal D_A$$, the sets $$A\cap B_n$$ are disjoint and their union is $$A\cap\bigcup_n B_n$$. This verifies the remaining closure rule.

When $$A\in\mathcal P$$, closure of $$\mathcal P$$ under intersections gives $$\mathcal P\subseteq\mathcal D_A$$. Minimality gives $$\mathcal D_A=\mathcal D$$. Thus every intersection of one set from $$\mathcal P$$ with one from $$\mathcal D$$ lies in $$\mathcal D$$.

**2. Fix an arbitrary set in the generated system.** For any $$A\in\mathcal D$$ and $$B\in\mathcal P$$, the first step gives $$B\cap A\in\mathcal D$$. By symmetry of intersection, $$\mathcal P\subseteq\mathcal D_A$$ now holds for every $$A\in\mathcal D$$. Minimality gives $$\mathcal D_A=\mathcal D$$ again, establishing closure under pairwise intersections.

**3. Recover arbitrary countable unions.** Complements and pairwise intersections give finite unions. For any sequence $$B_n\in\mathcal D$$, the finite unions $$\bigcup_{k=1}^n B_k$$ form an increasing sequence in $$\mathcal D$$. Its union therefore belongs to $$\mathcal D$$. This proves that $$\mathcal D$$ is a $$\sigma$$-algebra and hence equals $$\sigma(\mathcal P)$$. By its minimality, $$\mathcal D\subseteq\mathcal L$$.

</details>

## Positive measures

Now we are ready to study specitial set functions on the abovementioned structures.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Premeasure)</p>

Let $$\mathcal A$$ be an algebra on $$\Omega$$. A **premeasure** is a set function $$\mu_0:\mathcal A\to[0,\infty]$$ that satisfies the following axioms:

1. $$\mu_0(\varnothing)=0$$.

2. For every pairwise disjoint sequence $$(A_n)_{n\ge1}$$ in $$\mathcal A$$ with $$\displaystyle\bigcup_{n=1}^\infty A_n\in\mathcal A$$,

   $$
   \mu_0\left(\bigcup_{n=1}^{\infty}A_n\right)=\sum_{n=1}^{\infty}\mu_0(A_n).
   $$

</div>

On an algebra $$\mathcal A$$, countable additivity applies when the union of the disjoint sequence belongs to $$\mathcal A$$. On a $$\sigma$$-algebra $$\mathcal F$$, this membership condition is automatic. An extension of $$\mu_0$$ is a measure $$\mu$$ on $$\sigma(\mathcal A)$$ satisfying $$\mu(A)=\mu_0(A)$$ for every $$A\in\mathcal A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Positive measure)</p>

Let $$(\Omega,\mathcal F)$$ be a measurable space. A **positive measure** is a function $$\mu:\mathcal F\to[0,\infty]$$ that satisfies the following conditions:

1. $$\mu(\varnothing)=0$$.

2. For every pairwise disjoint sequence $$(A_n)_{n\ge1}$$ in $$\mathcal F$$,

   $$
   \mu\left(\bigcup_{n=1}^{\infty}A_n\right)=\sum_{n=1}^{\infty}\mu(A_n).
   $$

</div>

The difference between a measure and premeasure lies in two things:

1. Premeasure is defined on an algebra in general, while measure is defined on a $$\sigma-\text{algebra}$$.

2. As the algebra $$\mathcal A$$ is stable under the finite unions, it implies that $$\bigcup_{i=1}^n A_i \in \mathcal A$$, while this is not neccessary to have $$\bigcup_{i=1}^n A_i \in \mathcal A$$ when $$\mathcal A$$ is a $$\sigma-\text{algebra}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Basic rules for a premeasure)</p>

Let $$\mu_0$$ be a premeasure on an algebra $$\mathcal A$$.

1. **Finite additivity.** For pairwise disjoint $$A_1,\ldots,A_m\in\mathcal A$$, $$\mu_0(\bigsqcup_{i=1}^m A_i)=\sum_{i=1}^m\mu_0(A_i)$$.
2. **Decomposition.** For $$A,B\in\mathcal A$$, $$\mu_0(B)=\mu_0(A\cap B)+\mu_0(B\setminus A)$$.
3. **Monotonicity.** $$A\subseteq B\ \Longrightarrow\ \mu_0(A)\le\mu_0(B)$$.
4. **Difference rule.** If $$\mu_0(B)<\infty$$, then $$\mu_0(B\setminus A)=\mu_0(B)-\mu_0(A\cap B)$$. In particular, if $$\mu_0(\Omega)<\infty$$, then $$\mu_0(A^c)=\mu_0(\Omega)-\mu_0(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Pad the finite disjoint sequence with empty sets and apply countable additivity. The finite union belongs to the algebra, and the extra terms have mass zero.
2. Write $$B=(A\cap B)\sqcup(B\setminus A)$$. Both pieces are in the algebra. Part 1 gives the claimed equality.
3. If $$A\subseteq B$$, then $$A\cap B=A$$. Part 2 gives $$\mu_0(B)=\mu_0(A)+\mu_0(B\setminus A)\ge\mu_0(A)$$.
4. If $$\mu_0(B)<\infty$$, both terms on the right in Part 2 are finite by Part 3. Subtracting $$\mu_0(A\cap B)$$ gives the difference rule. Take $$B=\Omega$$ to obtain the complement rule.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Subadditivity and finite inclusion–exclusion)</p>

1. For a sequence $$(A_n)_{n\ge1}$$ in $$\mathcal A$$ with $$U=\bigcup_{n\ge1}A_n\in\mathcal A$$, $$\mu_0(U)\le\sum_{n\ge1}\mu_0(A_n)$$.
2. If $$A_1,\ldots,A_m\in\mathcal A$$ have finite premeasure, then

   $$
   \mu_0\!\left(\bigcup_{i=1}^m A_i\right)
   =\sum_{\varnothing\ne I\subseteq\{1,\ldots,m\}}
    (-1)^{\# I-1}\,\mu_0\!\left(\bigcap_{i\in I}A_i\right).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For Part 1, let $$D_1=A_1$$ and $$D_n=A_n\setminus\bigcup_{i<n}A_i$$ for $$n\ge2$$. Each $$D_n$$ is in the algebra. The pieces are pairwise disjoint, have union $$U$$, and satisfy $$D_n\subseteq A_n$$. Consequently,

$$
\mu_0(U)=\sum_{n=1}^{\infty}\mu_0(D_n)
\le\sum_{n=1}^{\infty}\mu_0(A_n).
$$

For Part 2, partition the union into cells according to membership in $$A_1,\ldots,A_m$$. The cell indexed by a nonempty set $$J$$ is

$$
C_J=\left(\bigcap_{j\in J}A_j\right)\setminus\bigcup_{i\notin J}A_i,
$$

where the union over an empty index set is empty. Every cell belongs to the algebra. Each intersection indexed by $$I$$ is the disjoint union of those cells with $$J\supseteq I$$. Thus, after expanding the right-hand side by finite additivity, the coefficient of $$\mu_0(C_J)$$ for $$r=\# J$$ is

$$
\sum_{k=1}^r(-1)^{k-1}\binom rk=1-(1-1)^r=1.
$$

All masses involved are finite by monotonicity and Part 1. The right-hand side is therefore the sum of the masses of the disjoint cells, which is the mass of the union.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Continuity of a premeasure)</p>

1. **From below.** If $$A_n\uparrow A$$ with $$A_n,A\in\mathcal A$$, then $$\mu_0(A_n)\uparrow\mu_0(A)$$.
2. **From above.** If $$A_n\downarrow A$$ with $$A_n,A\in\mathcal A$$ and $$\mu_0(A_1)<\infty$$, then $$\mu_0(A_n)\downarrow\mu_0(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For Part 1, let $$D_1=A_1$$ and $$D_n=A_n\setminus A_{n-1}$$ for $$n\ge2$$. The increments are pairwise disjoint, their union is $$A$$, and $$A_m=\bigsqcup_{n=1}^m D_n$$. Therefore

$$
\begin{aligned}
\mu_0(A)
&=\sum_{n=1}^{\infty}\mu_0(D_n)\\
&=\lim_{m\to\infty}\sum_{n=1}^m\mu_0(D_n)\\
&=\lim_{m\to\infty}\mu_0(A_m).
\end{aligned}
$$

This uses a series of nonnegative terms and also covers the case of an infinite limit.

For Part 2, put $$B_n=A_1\setminus A_n$$. Then $$B_n\uparrow A_1\setminus A$$. Part 1 gives convergence of their masses. Because the mass of $$A_1$$ is finite, the difference rule yields

$$
\begin{aligned}
\mu_0(A)
&=\mu_0(A_1)-\mu_0(A_1\setminus A)\\
&=\mu_0(A_1)-\lim_{n\to\infty}\mu_0(B_n)\\
&=\lim_{n\to\infty}\bigl[\mu_0(A_1)-\mu_0(B_n)\bigr]\\
&=\lim_{n\to\infty}\mu_0(A_n).
\end{aligned}
$$

</details>

For counting measure on $$\mathbb N$$, the tails $$A_n=\{n,n+1,\ldots\}$$ decrease to $$\varnothing$$. Each tail has infinite mass, while the limit set has mass zero. The argument from above would require subtracting two infinite masses in this example.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Finite additivity and continuity from below)</p>

Let $$m:\mathcal A\to[0,\infty]$$ satisfy $$m(\varnothing)=0$$ and finite additivity. If $$m(A_n)\to m(A)$$ whenever $$A_n\uparrow A$$ with $$A_n,A\in\mathcal A$$, then $$m$$ is a premeasure.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Take pairwise disjoint sets $$D_n\in\mathcal A$$ whose union $$D$$ belongs to $$\mathcal A$$. Write $$F_m=\bigsqcup_{n=1}^mD_n$$. Then $$F_m\in\mathcal A$$ and $$F_m\uparrow D$$, so

$$
m(D)=\lim_{m\to\infty}m(F_m)
=\lim_{m\to\infty}\sum_{n=1}^{m}m(D_n)
=\sum_{n=1}^{\infty}m(D_n).
$$

This is the countable-additivity condition on the algebra.

</details>

**Example.** On the algebra of finite and cofinite subsets of $$\mathbb N$$, assign mass zero to every finite set and one to every cofinite set. This is finitely additive: a finite disjoint family contains at most one cofinite member, and its union is cofinite exactly when such a member occurs. However, the finite sets $$\{1,\ldots,n\}$$ increase to $$\mathbb N$$, so their masses stay at zero while the union has mass one. This function is therefore not a premeasure.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (\(\sigma\)-finiteness on an algebra)</p>

A premeasure $$\mu_0$$ is **$$\sigma$$-finite on $$\mathcal A$$** if there exists a sequence $$(E_n)_{n\ge1}$$ in $$\mathcal A$$ satisfying the following conditions:

1. $$\Omega=\displaystyle\bigcup_{n=1}^{\infty}E_n$$.

2. $$\forall n\in\mathbb N, \mu_0(E_n)<\infty$$.

</div>

Given such a cover, put $$F_n=\bigcup_{j=1}^nE_j$$. Then $$F_n\uparrow\Omega$$, and subadditivity gives $$\mu_0(F_n)\le\sum_{j=1}^{n}\mu_0(E_j)<\infty$$. Alternatively, set $$D_1=F_1$$ and $$D_n=F_n\setminus F_{n-1}$$ for $$n\ge2$$. These sets form a disjoint cover and have finite premeasure by monotonicity. Conversely, either cover is already a countable cover by finite-mass algebra sets. This is the property used to prove uniqueness after constructing the extension.

## Outer measure

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Outer measure)</p>

An **outer measure** on $$\Omega$$ is a function $$\mu^\ast:\mathcal P(\Omega)\to[0,\infty]$$ satisfying the following axioms:

1. **Empty set.** $$\mu^\ast(\varnothing)=0$$.
2. **Monotonicity.** For all $$A,B\subseteq\Omega$$, $$A\subseteq B\ \Longrightarrow\ \mu^\ast(A)\le\mu^\ast(B)$$.
3. **Countable subadditivity.** For every sequence $$(A_n)_{n\ge1}$$ of subsets of $$\Omega$$,

   $$
   \mu^\ast\!\left(\bigcup_{n=1}^{\infty}A_n\right)
   \le\sum_{n=1}^{\infty}\mu^\ast(A_n).
   $$

</div>

The domain is the entire power set. Countable subadditivity applies to arbitrary sequences, including disjoint ones.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Finite subadditivity and outer-null sets)</p>

Let $$\mu^\ast$$ be an outer measure on $$\Omega$$.

1. **Finite subadditivity.** For any $$A_1,\ldots,A_m\subseteq\Omega$$, $$\mu^\ast(\bigcup_{i=1}^m A_i)\le\sum_{i=1}^m\mu^\ast(A_i)$$.
2. **Outer-null sets.** Every subset of an outer-null set is outer-null, and every countable union of outer-null sets is outer-null.
3. **Adding or removing an outer-null set.** If $$\mu^\ast(N)=0$$, then for every $$E\subseteq\Omega$$, $$\mu^\ast(E\setminus N)=\mu^\ast(E)=\mu^\ast(E\cup N)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

**1.** Pad the finite family with empty sets and apply countable subadditivity. The added terms have outer measure zero.

**2.** If $$A\subseteq N$$ and $$\mu^\ast(N)=0$$, monotonicity gives $$0\le\mu^\ast(A)\le\mu^\ast(N)=0$$. If each $$N_j$$ is outer-null, countable subadditivity gives $$\mu^\ast(\bigcup_j N_j)\le\sum_j\mu^\ast(N_j)=0$$.

**3.** The inclusions $$E\setminus N\subseteq E\subseteq E\cup N$$ give one direction of each equality. For the other directions, use the decomposition $$E=(E\setminus N)\cup(E\cap N)$$. Since $$E\cap N\subseteq N$$, Part 2 gives $$\mu^\ast(E\cap N)=0$$. Finite subadditivity now gives

$$
\begin{aligned}
\mu^\ast(E)&\le\mu^\ast(E\setminus N)+\mu^\ast(E\cap N)=\mu^\ast(E\setminus N),\\
\mu^\ast(E\cup N)&\le\mu^\ast(E)+\mu^\ast(N)=\mu^\ast(E).
\end{aligned}
$$

</details>

## Inner measure

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Inner measure induced by a measure)</p>

Let $$(\Omega,\mathcal F,\mu)$$ be a measure space. The **inner measure** of a set $$E\subseteq\Omega$$ is the supremum of the masses of the measurable sets contained in it:

$$
\mu_\ast(E)
=\sup\{\mu(A):A\in\mathcal F,\ A\subseteq E\}.
$$

</div>

The empty set is always an admissible subset. If $$E\in\mathcal F$$, then $$E$$ itself is admissible and every admissible $$A$$ has $$\mu(A)\le\mu(E)$$. Hence $$\mu_\ast(E)=\mu(E)$$ for measurable $$E$$.

For the same measure space, the outer measure induced by $$\mu$$ can be written using measurable supersets:

$$
\mu^\ast_{\mathcal F}(E)
=\inf\{\mu(B):B\in\mathcal F,\ E\subseteq B\}.
$$

A measurable superset is a cover consisting of one set. Conversely, the union of any countable measurable cover is measurable, contains $$E$$, and has measure at most the cost of the cover. Thus the infimum over measurable supersets equals the infimum over countable measurable covers.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Properties of the induced inner measure)</p>

Let $$(\Omega,\mathcal F,\mu)$$ be a measure space.

1. **Normalization and monotonicity.** $$\mu_\ast(\varnothing)=0$$, and $$E\subseteq F\ \Longrightarrow\ \mu_\ast(E)\le\mu_\ast(F)$$.
2. **Countable superadditivity on disjoint sets.** If the sets $$E_j\subseteq\Omega$$ are pairwise disjoint, then

   $$
   \mu_\ast\!\left(\bigcup_{j=1}^{\infty}E_j\right)
   \ge\sum_{j=1}^{\infty}\mu_\ast(E_j).
   $$

3. **Comparison with outer measure.** For every $$E\subseteq\Omega$$,

   $$
   \mu_\ast(E)\le\mu^\ast_{\mathcal F}(E),
   $$

   with both sides equal to $$\mu(E)$$ if $$E\in\mathcal F$$.

4. **Complement identity in a finite measure space.** If $$\mu(\Omega)<\infty$$, then

   $$
   \mu_\ast(E)=\mu(\Omega)-\mu^\ast_{\mathcal F}(E^c).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

**1.** The only measurable subset of $$\varnothing$$ is $$\varnothing$$ itself. If $$E\subseteq F$$, every measurable subset of $$E$$ is also a measurable subset of $$F$$. Taking the two suprema gives the claimed inequality.

**2.** Fix $$m\ge1$$. For $$j=1,\ldots,m$$ choose measurable $$A_j\subseteq E_j$$. The $$A_j$$ are pairwise disjoint, so

$$
\mu_\ast\!\left(\bigcup_{j=1}^{\infty}E_j\right)
\ge\mu\!\left(\bigsqcup_{j=1}^m A_j\right)
=\sum_{j=1}^m\mu(A_j).
$$

Take the supremum over the independent choices of the $$A_j$$. The supremum of the finite sum is the sum of the individual suprema: finite suprema can each be approximated arbitrarily closely, and if one supremum is infinite its term can be made arbitrarily large. The resulting inequality holds for every $$m$$. Taking the supremum over $$m$$ gives Part 2.

**3.** For every measurable $$A\subseteq E\subseteq B$$ with measurable $$B$$, monotonicity of $$\mu$$ gives $$\mu(A)\le\mu(B)$$. Take the supremum over $$A$$ and then the infimum over $$B$$. When $$E$$ is measurable, taking $$A=B=E$$ proves equality.

**4.** The map $$A\mapsto A^c$$ is a bijection from measurable subsets of $$E$$ to measurable supersets of $$E^c$$. Since $$\mu(\Omega)$$ is finite, $$\mu(A)=\mu(\Omega)-\mu(A^c)$$. Therefore

$$
\begin{aligned}
\mu_\ast(E)
&=\sup_{A\in\mathcal F,\ A\subseteq E}
  \bigl[\mu(\Omega)-\mu(A^c)\bigr]\\
&=\mu(\Omega)-\inf_{B\in\mathcal F,\ E^c\subseteq B}\mu(B)\\
&=\mu(\Omega)-\mu^\ast_{\mathcal F}(E^c).
\end{aligned}
$$

</details>

Suppose we know what mass to assign to simple sets, such as intervals, and want to recover the mass of all the sets they generate. **Existence** asks whether the prescribed values extend to a measure. **Uniqueness** asks whether any two extensions agree. The existence proof starts with a premeasure on an algebra. The uniqueness proof can start with agreement on a smaller family closed under intersections.

## Carathéodory theorem

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Carathéodory extension)</p>

Every premeasure on $$\mathcal A$$ has a positive measure extension to $$\sigma(\mathcal A)$$. If $$\Omega$$ is covered by countably many members of $$\mathcal A$$ having finite premeasure, the extension on $$\sigma(\mathcal A)$$ is unique.

</div>

To construct an outer measure from the premeasure $$\mu_0$$, for every $$E\subseteq\Omega$$, define

$$
\mu^\ast(E)=\inf\left\{\sum_{n=1}^{\infty}\mu_0(A_n)
:\ A_n\in\mathcal A,\ E\subseteq\bigcup_{n=1}^{\infty} A_n\right\}.
$$

Covers always exist because $$\Omega\in\mathcal A$$. The empty set can be covered at cost zero. If $$E\subseteq F$$, every cover of $$F$$ also covers $$E$$, so $$\mu^\ast(E)\le\mu^\ast(F)$$.

To prove countable subadditivity for sets $$E_j$$, it suffices to consider the case $$\sum_j\mu^\ast(E_j)<\infty$$. For $$\varepsilon>0$$, choose an algebra cover of each $$E_j$$ costing at most $$\mu^\ast(E_j)+\varepsilon 2^{-j}$$, with $$j\ge1$$. Together these form a countable cover of the union. Hence

$$
\mu^\ast\left(\bigcup_{j=1}^{\infty} E_j\right)
\le\sum_{j=1}^{\infty}\mu^\ast(E_j)+\varepsilon.
$$

Let $$\varepsilon\downarrow0$$. We have proved that $$\mu^\ast$$ is an outer measure.

For $$A\in\mathcal A$$, the cover consisting of $$A$$ alone gives $$\mu^\ast(A)\le\mu_0(A)$$. For the opposite inequality, let $$B_n\in\mathcal A$$ cover $$A$$ and define

$$
C_n=(A\cap B_n)\setminus\bigcup_{j<n} B_j.
$$

The $$C_n$$ are disjoint algebra sets, $$C_n\subseteq B_n$$, and their union is $$A$$. Apply countable additivity and monotonicity on the algebra:

$$
\mu_0(A)=\sum_{n=1}^{\infty}\mu_0(C_n)
\le\sum_{n=1}^{\infty}\mu_0(B_n).
$$

Taking the infimum over all covers gives $$\mu_0(A)\le\mu^\ast(A)$$, so the two values agree, including when they are infinite.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Carathéodory measurable set)</p>

Given an outer measure $$\mu^\ast$$, its **Carathéodory measurable sets** form the family $$\mathcal M_{\mu^\ast}$$. A set $$M$$ belongs to this family if it meets the following conditions:

1. $$M\subseteq\Omega$$.

2. For every $$E\subseteq\Omega$$,

   $$
   \mu^\ast(E)=\mu^\ast(E\cap M)+\mu^\ast(E\setminus M).
   \tag{1}
   $$

</div>

Subadditivity already gives the inequality from left to right. For $$M\in\mathcal A$$, split any algebra cover $$A_n$$ of $$E$$ into $$A_n\cap M$$ and $$A_n\setminus M$$. These cover the respective parts of $$E$$. Finite additivity gives

$$
\mu^\ast(E\cap M)+\mu^\ast(E\setminus M)
\le\sum_{n=1}^{\infty}
\bigl[\mu_0(A_n\cap M)+\mu_0(A_n\setminus M)\bigr]
=\sum_{n=1}^{\infty}\mu_0(A_n).
$$

Taking the infimum proves the reverse inequality in (1). Thus all members of the original algebra satisfy the criterion.

<details class="math-proof" markdown="block">
<summary>Why the measurable sets form a σ-algebra and carry a measure</summary>

The criterion holds for $$\Omega$$ and is symmetric under complement. If $$M,N$$ satisfy it, split $$E$$ by $$M$$ and then split $$E\setminus M$$ by $$N$$. This gives

$$
\mu^\ast(E)=\mu^\ast(E\cap M)
+\mu^\ast((E\setminus M)\cap N)
+\mu^\ast(E\setminus(M\cup N)).
$$

The first two sets have union $$E\cap(M\cup N)$$. By subadditivity the right side is at least $$\mu^\ast(E\cap(M\cup N))+\mu^\ast(E\setminus(M\cup N))$$. The opposite inequality is again subadditivity. Thus finite unions satisfy (1), and so do finite intersections and differences.

For a disjoint sequence $$M_j$$ satisfying (1), let $$M=\bigcup_{j=1}^{\infty}M_j$$. Repeated splitting by the first $$n$$ sets gives

$$
\begin{aligned}
\mu^\ast(E)
&=\sum_{j=1}^n\mu^\ast(E\cap M_j)
  +\mu^\ast\left(E\setminus\bigcup_{j=1}^n M_j\right)\\
&\ge\sum_{j=1}^n\mu^\ast(E\cap M_j)+\mu^\ast(E\setminus M).
\end{aligned}
$$

Let $$n\to\infty$$ and use subadditivity on $$E\cap M$$ to obtain the reverse inequality in (1). Thus $$M$$ is measurable. For a general sequence of measurable sets, subtract from each set the union of its predecessors. This gives a disjoint measurable sequence with the same union, proving closure under all countable unions.

Finally take $$E=M$$ in the displayed inequality. This gives $$\mu^\ast(M)\ge\sum_j\mu^\ast(M_j)$$, while subadditivity gives the reverse bound. Therefore the restriction of $$\mu^\ast$$ to its measurable sets is countably additive.

</details>

The measurable sets contain $$\mathcal A$$ and form a $$\sigma$$-algebra. They therefore contain $$\sigma(\mathcal A)$$. Restricting $$\mu^\ast$$ to $$\sigma(\mathcal A)$$ gives the promised extension. No finiteness assumption was used to construct it.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniqueness from finite-mass generators)</p>

Let $$\mathcal P$$ be a $$\pi$$-system and let $$\mu,\nu$$ be positive measures on $$\sigma(\mathcal P)$$ that agree on $$\mathcal P$$. If $$\Omega=\bigcup_{j=1}^{\infty}P_j$$ for sets $$P_j\in\mathcal P$$ with $$\mu(P_j)=\nu(P_j)<\infty$$, then $$\mu=\nu$$ on $$\sigma(\mathcal P)$$. For finite measures, agreement on $$\mathcal P$$ and equality of total mass also suffice.

</div>

<details class="math-proof" markdown="block">
<summary>Proof · finite case and localization</summary>

**Finite case.** Assume $$\mu(\Omega)=\nu(\Omega)<\infty$$. Let $$\mathcal E=\{A\in\sigma(\mathcal P):\mu(A)=\nu(A)\}$$. The total mass equality puts $$\Omega$$ in $$\mathcal E$$. For any $$A\in\mathcal E$$, finiteness allows subtraction:

$$
\mu(A^c)=\mu(\Omega)-\mu(A)
=\nu(\Omega)-\nu(A)=\nu(A^c).
$$

For a disjoint sequence $$A_n\in\mathcal E$$, countable additivity gives

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(A_n)
=\sum_n\nu(A_n)=\nu\left(\bigcup_n A_n\right).
$$

Thus $$\mathcal E$$ is a $$\lambda$$-system containing $$\mathcal P$$. Dynkin's theorem shows that it contains $$\sigma(\mathcal P)$$.

**Localize to each finite-mass set.** For fixed $$j$$, define finite measures by $$\mu_j(A)=\mu(A\cap P_j)$$ and $$\nu_j(A)=\nu(A\cap P_j)$$. These are measures because intersections with $$P_j$$ preserve disjoint unions. Their total masses agree. For every $$A\in\mathcal P$$, the set $$A\cap P_j$$ is also in $$\mathcal P$$, so $$\mu_j$$ and $$\nu_j$$ agree there. The finite case gives $$\mu_j(A)=\nu_j(A)$$ for every $$A\in\sigma(\mathcal P)$$.

**Pass from the cover to the whole space.** Disjointify the cover by setting $$D_j=P_j\setminus\bigcup_{k<j}P_k$$. For every measurable $$A$$, the set $$A\cap D_j$$ is contained in $$P_j$$. Applying the localized equality to this set gives $$\mu(A\cap D_j)=\nu(A\cap D_j)$$. Summing the masses of the disjoint pieces of $$A$$ yields

$$
\mu(A)=\sum_{j=1}^{\infty}\mu(A\cap D_j)
=\sum_{j=1}^{\infty}\nu(A\cap D_j)=\nu(A).
$$

</details>

An algebra is a $$\pi$$-system. Applying this theorem with $$\mathcal P=\mathcal A$$ proves the uniqueness clause in the extension theorem. The finite-mass cover is the condition of **$$\sigma$$-finiteness on the original algebra**. It lets us localize the proof where differences of masses are defined.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
