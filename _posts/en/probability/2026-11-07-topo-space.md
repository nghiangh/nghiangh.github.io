---
title: Foundation - Topological Space
slug: topo-space
topics: [probability]
order: 20
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

In [Metric Space]({{ '/writing/probability/metric-space/' | relative_url }}), open balls tell us which sets are open. Once those sets are known, we can describe closures, limits, and continuity without the need of defining a metric. Therefore resulting definitions apply to metric spaces and to spaces whose open sets cannot be obtained from any metric.

Throughout, $$\mathbb N=\{1,2,\ldots\}$$, and $$\mathcal P(E)$$ is the family of all subsets of $$E$$. Complements are taken in the ambient space.

## Topologies and open sets

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Topological space)</p>

Let $$E$$ be a set. A family $$\mathcal T\subseteq\mathcal P(E)$$ is a **topology** on $$E$$ if it satisfies the following axioms.

1. $$\varnothing,E\in\mathcal T$$.
2. For every family $$(U_i)_{i\in I}$$ in $$\mathcal T$$, $$\displaystyle\bigcup_{i\in I}U_i\in\mathcal T$$.
3. For every finite family $$U_1,\ldots,U_n\in\mathcal T$$, $$\displaystyle\bigcap_{i=1}^n U_i\in\mathcal T$$.

The pair $$(E,\mathcal T)$$ is a **topological space**. A set $$U$$ is **open** if $$U\in\mathcal T$$. A set $$F\subseteq E$$ is **closed** if $$E\setminus F\in\mathcal T$$. A set that is both open and closed is **clopen**.

</div>

The union axiom applies to arbitrary index sets. For intersections, the axiom applies to finite families. On $$\mathbb R$$ with its usual topology, the open intervals $$(-1/n,1/n)$$ have intersection $$\{0\}$$. Indeed, every nonzero $$x$$ lies outside the interval for any $$n>1/\lvert x\rvert$$. Every interval around $$0$$ contains points other than $$0$$, so this intersection is not open.

On $$E=\{a,b\}$$, the families $$\{\varnothing,E\}$$, $$\{\varnothing,\{a\},E\}$$, and $$\mathcal P(E)$$ are distinct topologies. In the middle family, an arbitrary union is $$E$$ if some member is $$E$$, is $$\{a\}$$ if some member is $$\{a\}$$ and none is $$E$$, and is otherwise empty. A finite intersection is empty if some member is empty, is $$\{a\}$$ if some member is $$\{a\}$$ and none is empty, and is otherwise $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Finer and coarser topologies)</p>

For topologies $$\mathcal T_1,\mathcal T_2$$ on the same set, $$\mathcal T_2$$ is **finer** than $$\mathcal T_1$$ if $$\mathcal T_1\subseteq\mathcal T_2$$. In that case $$\mathcal T_1$$ is **coarser** than $$\mathcal T_2$$.

</div>

Inclusion is a partial order. Every topology includes itself. Mutual inclusion forces equality. And if $$\mathcal T_1\subseteq\mathcal T_2\subseteq\mathcal T_3$$, every set in $$\mathcal T_1$$ also lies in $$\mathcal T_3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Topology specified by closed sets)</p>

A family $$\mathcal C\subseteq\mathcal P(E)$$ is exactly the family of closed sets of a topology if and only if $$\varnothing,E\in\mathcal C$$, arbitrary intersections of members of $$\mathcal C$$ belong to $$\mathcal C$$, and finite unions of members of $$\mathcal C$$ belong to $$\mathcal C$$. The topology is then $$\{E\setminus F:F\in\mathcal C\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Suppose $$\mathcal C$$ consists of the closed sets of a topology. The complements of $$E$$ and $$\varnothing$$ are open, so both are closed. For each family of closed sets $$F_i$$, De Morgan's law gives

$$
E\setminus\bigcap_i F_i=\bigcup_i(E\setminus F_i).
$$

The right side is an arbitrary union of open sets, so the intersection on the left is closed. For a finite family, De Morgan's law also gives

$$
E\setminus\bigcup_{i=1}^n F_i=\bigcap_{i=1}^n(E\setminus F_i).
$$

The right side is open by the finite intersection axiom, so the finite union is closed.

Conversely, suppose $$\mathcal C$$ satisfies the three stated rules and put $$\mathcal T=\{E\setminus F:F\in\mathcal C\}$$. Complementing $$E$$ and $$\varnothing$$ puts both in $$\mathcal T$$. An arbitrary union of members of $$\mathcal T$$ is the complement of an arbitrary intersection of members of $$\mathcal C$$. A finite intersection of members of $$\mathcal T$$ is the complement of a finite union of members of $$\mathcal C$$. The assumptions on $$\mathcal C$$ put both results in $$\mathcal T$$. Thus $$\mathcal T$$ is a topology. Its closed sets are precisely $$\mathcal C$$ because taking the complement twice recovers the original set.

</details>

## Neighborhoods, closure, interior, and boundary

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Neighborhood)</p>

A subset $$N\subseteq E$$ is a **neighborhood** of $$x$$ if it contains an open set containing $$x$$.

$$
N\text{ is a neighborhood of }x
\quad\Longleftrightarrow\quad
\exists U\in\mathcal T,\quad x\in U\subseteq N.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Openness is a local property)</p>

A set $$U\subseteq E$$ is open if and only if it is a neighborhood of every $$x\in U$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$U$$ is open, it serves as its own open set in the neighborhood definition at each of its points. Conversely, suppose $$U$$ is a neighborhood of each $$x\in U$$. Each such $$x$$ lies in an open set contained in $$U$$. The union of all open sets contained in $$U$$ is therefore $$U$$. The topology axioms make this union open, including the case $$U=\varnothing$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Closure)</p>

The **closure** of $$A\subseteq E$$ is the intersection of the closed sets containing $$A$$.

$$
\overline A=\bigcap\{F\subseteq E\mid E\setminus F\in\mathcal T,\ A\subseteq F\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Interior)</p>

The **interior** of $$A\subseteq E$$ is the union of the open sets contained in $$A$$.

$$
\operatorname{int}(A)=\bigcup\{U\in\mathcal T\mid U\subseteq A\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Boundary)</p>

The **boundary** of $$A$$ consists of points in its closure that lie outside its interior.

$$
\partial A=\overline A\setminus\operatorname{int}(A).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Extremal and neighborhood descriptions)</p>

Let $$(E,\mathcal T)$$ be a topological space and $$A\subseteq E$$. Write $$\mathcal N(x)$$ for the family of neighborhoods of $$x$$.

$$
\mathcal N(x)=\{N\subseteq E\mid \exists U\in\mathcal T,\ x\in U\subseteq N\}.
$$

The closure is the smallest closed superset of $$A$$.

$$
\begin{aligned}
A&\subseteq\overline A,\qquad E\setminus\overline A\in\mathcal T,\\
\forall F\subseteq E,\quad
(A\subseteq F\ \land\ E\setminus F\in\mathcal T)
&\ \Longrightarrow\ \overline A\subseteq F.
\end{aligned}
$$

The interior is the largest open subset of $$A$$.

$$
\begin{aligned}
\operatorname{int}(A)&\subseteq A,\qquad \operatorname{int}(A)\in\mathcal T,\\
\forall U\in\mathcal T,\quad U\subseteq A
&\ \Longrightarrow\ U\subseteq\operatorname{int}(A).
\end{aligned}
$$

For each $$x\in E$$, membership in these sets and in the boundary is characterized by

$$
\begin{aligned}
x\in\overline A
&\ \Longleftrightarrow\ \forall N\in\mathcal N(x),\ N\cap A\ne\varnothing,\\
x\in\operatorname{int}(A)
&\ \Longleftrightarrow\ A\in\mathcal N(x)
\ \Longleftrightarrow\ \exists U\in\mathcal T,\ x\in U\subseteq A,\\
x\in\partial A
&\ \Longleftrightarrow\ \forall N\in\mathcal N(x),\
\bigl(N\cap A\ne\varnothing\ \land\ N\cap(E\setminus A)\ne\varnothing\bigr).
\end{aligned}
$$

In particular, the boundary is closed.

$$
\partial A=\overline A\cap\overline{E\setminus A},
\qquad E\setminus\partial A\in\mathcal T.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The family defining $$\overline A$$ contains $$E$$. Its intersection is closed by the closed-set rules, contains $$A$$, and is a subset of every closed set containing $$A$$. The union defining $$\operatorname{int}(A)$$ contains each open set contained in $$A$$. It is open by the union axiom and lies in $$A$$.

If $$x\notin\overline A$$, the open set $$E\setminus\overline A$$ is a neighborhood of $$x$$ disjoint from $$A$$. Conversely, if some neighborhood of $$x$$ misses $$A$$, choose an open $$U$$ containing $$x$$ inside that neighborhood. Then $$E\setminus U$$ is closed and contains $$A$$, so $$\overline A\subseteq E\setminus U$$ and $$x\notin\overline A$$.

If $$x\in\operatorname{int}(A)$$, there is an open set containing $$x$$ and lying in $$A$$, namely the interior itself. Conversely, any open set contained in $$A$$ and containing $$x$$ contributes to the union in the definition, so $$x\in\operatorname{int}(A)$$.

By the neighborhood description of the interior, $$x\notin\operatorname{int}(A)$$ exactly when no neighborhood of $$x$$ is contained in $$A$$. Equivalently, every neighborhood meets $$E\setminus A$$. Combining this with the neighborhood description of the closure gives the boundary criterion and the intersection formula. Each closure in the formula is closed, so the boundary is closed.

</details>

In the usual real topology, $$A=(0,1]$$ has $$\operatorname{int}(A)=(0,1)$$, $$\overline A=[0,1]$$, and $$\partial A=\{0,1\}$$. Each point of $$(0,1)$$ has a small interval inside $$A$$. Each interval around either endpoint meets both $$A$$ and its complement. A point outside $$[0,1]$$ has an interval disjoint from $$A$$.

Let $$A\subseteq E$$, and let $$\mathcal N(x)$$ denote the family of neighborhoods of $$x$$ in $$E$$.

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-isolated-point.png' | relative_url }}" alt="An open blue unit disk is separated from the point p. A small orange open disk around p intersects the set only at p." width="1440" height="630">
  <figcaption>The orange neighborhood of \(p\) meets \(A\) only at \(p\), so \(p\) is isolated.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Isolated point)</p>

A point $$x\in A$$ is **isolated in** $$A$$ if some neighborhood of $$x$$ meets $$A$$ only at $$x$$.

$$
x\text{ is isolated in }A
\quad\Longleftrightarrow\quad
x\in A\ \land\ \exists N\in\mathcal N(x),\ N\cap A=\{x\}.
$$

</div>

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-accumulation-point.png' | relative_url }}" alt="Three nested circular neighborhoods are centered at x on the boundary of the open blue disk. Each neighborhood includes an orange point inside the disk distinct from x." width="1440" height="630">
  <figcaption>Every neighborhood of \(x=(1,0)\) meets the interior of the disk. The orange points illustrate how a smaller neighborhood still contains a point of \(A\) distinct from \(x\).</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Accumulation point)</p>

A point $$x\in E$$ is an **accumulation point**, or **limit point**, of $$A$$ if every neighborhood of $$x$$ contains a point of $$A$$ distinct from $$x$$. The set of all accumulation points is the **derived set**, denoted by $$A'$$.

$$
x\in A'
\quad\Longleftrightarrow\quad
\forall N\in\mathcal N(x),\ \exists y\in A,\qquad y\in N\ \land\ y\ne x.
$$

Equivalently, every neighborhood of $$x$$ meets $$A\setminus\{x\}$$. By the neighborhood characterization of closure,

$$
x\in A'\quad\Longleftrightarrow\quad x\in\overline{A\setminus\{x\}}.
$$

</div>

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-adherent-points.png' | relative_url }}" alt="The left panel shows the open disk and p. The right panel shows the closed disk and p, adding the circular boundary to the set of adherent points." width="1440" height="630">
  <figcaption>The adherent points form the closure \(\overline{A}=\bar B(0,1)\cup\{p\}\). The solid outline includes the boundary, and the isolated point \(p\) remains in the closure.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Adherent point)</p>

A point $$x\in E$$ is an **adherent point** of $$A$$ if every neighborhood of $$x$$ meets $$A$$. The point in the intersection may be $$x$$ itself.

$$
x\text{ is adherent to }A
\quad\Longleftrightarrow\quad
\forall N\in\mathcal N(x),\ N\cap A\ne\varnothing
\quad\Longleftrightarrow\quad
x\in\overline A.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Closure, accumulation points, and isolated points)</p>

The closure consists of the points of $$A$$ together with its accumulation points. The isolated points are the points of $$A$$ that lie outside the derived set.

$$
\overline A=A\cup A',
\qquad
\{x\in A\mid x\text{ is isolated in }A\}=A\setminus A'.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$x\in A$$, every neighborhood of $$x$$ meets $$A$$ at $$x$$. If $$x\in A'$$, every neighborhood meets $$A\setminus\{x\}$$ and therefore meets $$A$$. Thus $$A\cup A'\subseteq\overline A$$. Conversely, if $$x\in\overline A\setminus A$$, every neighborhood meets $$A=A\setminus\{x\}$$, giving $$x\in A'$$. Hence $$\overline A=A\cup A'$$.

Fix $$x\in A$$. If $$x\notin A'$$, some neighborhood $$N$$ misses $$A\setminus\{x\}$$. Since $$x\in N\cap A$$, it follows that $$N\cap A=\{x\}$$, so $$x$$ is isolated. Conversely, such a neighborhood misses $$A\setminus\{x\}$$, which gives $$x\notin A'$$.

</details>

For example, let $$A=(0,1)\cup\{2\}$$ in the usual real topology. The interval $$(3/2,5/2)$$ meets $$A$$ only at $$2$$, so $$2$$ is isolated. Every neighborhood of a point in $$[0,1]$$ contains points of $$(0,1)$$ distinct from that point, so $$[0,1]\subseteq A'$$. A point outside the closed set $$[0,1]\cup\{2\}$$ has a neighborhood disjoint from $$A$$. Hence $$A'=[0,1]$$ and $$\overline A=[0,1]\cup\{2\}$$. In particular, $$0$$ is an accumulation point outside $$A$$, and $$2$$ is an adherent point that is isolated in $$A$$.

## Subspaces and bases

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Theorem - Definition</span> (Subspace topology)</p>

For $$A\subseteq E$$, the **subspace topology** induced by $$\mathcal T$$ is

$$
\mathcal T_A=\{A\cap U\mid U\in\mathcal T\}.
$$

A member of $$\mathcal T_A$$ is called  **relatively open** in $$A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The sets $$A\cap\varnothing$$ and $$A\cap E$$ give $$\varnothing$$ and $$A$$. For each family of traces $$V_i=A\cap U_i$$, their union is $$A\cap\bigcup_i U_i$$, so it is relatively open. For finitely many traces their intersection is $$A\cap\bigcap_{i=1}^n U_i$$, which is also relatively open. Thus all three axioms hold. Taking complements in $$A$$ gives $$A\setminus(A\cap U)=A\cap(E\setminus U)$$, so the relatively closed sets are exactly the traces of closed sets in $$E$$.

</details>

For $$A=[0,1]$$ inside the usual real line, $$[0,1/2)=A\cap(-1,1/2)$$ is relatively open. Its complement in $$A$$ is $$[1/2,1]$$, so that complement is relatively closed. If $$A$$ itself is open in $$E$$, each relatively open set $$A\cap U$$ is also open in $$E$$ by the finite intersection axiom.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Basis)</p>

A family $$\mathcal B\subseteq\mathcal T$$ is a **basis** for $$\mathcal T$$ if every open set is a union of members of $$\mathcal B$$. The local version of the condition is

$$
\forall U\in\mathcal T,\ \forall x\in U,\
\exists B\in\mathcal B,\qquad x\in B\subseteq U.
$$

A representation as a union gives a basic set containing $$x$$. Conversely, if the local condition holds, the union of all basic sets contained in $$U$$ is $$U$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Generating a topology from a basis)</p>

A family $$\mathcal B\subseteq\mathcal P(E)$$ is a basis for some topology on $$E$$ if and only if it satisfies the following conditions.

1. $$\displaystyle E=\bigcup_{B\in\mathcal B}B$$.
2. If $$B_1,B_2\in\mathcal B$$ and $$x\in B_1\cap B_2$$, there exists $$B_3\in\mathcal B$$ with $$x\in B_3\subseteq B_1\cap B_2$$.

The topology is the family of all unions of sets in $$\mathcal B$$. In particular, a cover of $$E$$ that is closed under finite intersections satisfies these conditions.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Suppose $$\mathcal B$$ is a basis for a topology. Since $$E$$ is open, the basic sets cover $$E$$. If $$x\in B_1\cap B_2$$, the intersection is open, so the local basis property supplies $$B_3$$.

Conversely, let $$\mathcal T_{\mathcal B}$$ be the family of all unions of members of $$\mathcal B$$. The empty union gives $$\varnothing$$, and the covering condition gives $$E$$. A union of unions of basic sets is again a union of basic sets.

Suppose $$U,V\in\mathcal T_{\mathcal B}$$ and $$x\in U\cap V$$. Choose basic sets $$B_1,B_2$$ with $$x\in B_1\subseteq U$$ and $$x\in B_2\subseteq V$$. The local intersection condition gives a basic set containing $$x$$ inside $$U\cap V$$. Therefore $$U\cap V$$ is the union of all basic sets it contains. Induction gives closure under all finite intersections.

The resulting topology contains $$\mathcal B$$, and every member is a union of basic sets by construction. Any topology with basis $$\mathcal B$$ must have exactly these unions as open sets. If the family is closed under finite intersections, we can use $$B_3=B_1\cap B_2$$ to satisfy the local intersection condition.

</details>

The open balls in a metric space form a basis. If $$x\in B(a,r)\cap B(b,s)$$, the radius $$\min\{r-d(a,x),s-d(b,x)\}$$ is positive. By the triangle inequality the ball around $$x$$ with this radius lies in both original balls. The basis topology therefore recovers the open sets defined by the metric.

## Separation properties

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Hausdorff space)</p>

A space is **Hausdorff** if distinct points have disjoint open neighborhoods.

$$
\forall x,y\in E,\ x\ne y
\ \Longrightarrow\
\exists U,V\in\mathcal T,\quad x\in U,\ y\in V,\ U\cap V=\varnothing.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Singleton)</p>

A **singleton** is a set with exactly one element. For a point $$x\in E$$, the singleton containing $$x$$ is denoted by $$\{x\}$$.

$$
\{x\}=\{y\in E\mid y=x\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Singletons in a Hausdorff space)</p>

Every singleton in a Hausdorff space is closed.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$x\in E$$. For each $$y\in E\setminus\{x\}$$, choose disjoint open sets containing $$x$$ and $$y$$ respectively. The open set containing $$y$$ lies in $$E\setminus\{x\}$$. Thus this complement is a neighborhood of every point it contains, so it is open.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Discrete subset)</p>

A subset $$A\subseteq E$$ is **discrete** if each of its points is isolated in $$A$$. This means that each $$x\in A$$ has an open neighborhood in $$E$$ that meets $$A$$ only at $$x$$.

$$
\forall x\in A,\ \exists U\in\mathcal T,\qquad U\cap A=\{x\}.
$$

Equivalently, every singleton $$\{x\}$$ with $$x\in A$$ is open in the subspace topology $$\mathcal T_A$$. Since every subset of $$A$$ is a union of these singletons, this is equivalent to $$\mathcal T_A=\mathcal P(A)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Finite subsets of a Hausdorff space are discrete)</p>

If $$E$$ is Hausdorff and $$A\subseteq E$$ is finite, then $$A$$ is discrete.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$x\in A$$. By the singleton theorem, the other points of $$A$$ form a finite union of closed singletons. Thus $$A\setminus\{x\}$$ is closed in $$E$$, and $$U=E\setminus(A\setminus\{x\})$$ is open. Since $$U\cap A=\{x\}$$, the point $$x$$ is isolated in $$A$$. This holds for every $$x\in A$$.

</details>

An infinite subset can also be discrete. For example, $$\mathbb Z$$ is discrete in the usual real topology because $$(n-\tfrac12,n+\tfrac12)\cap\mathbb Z=\{n\}$$ for each integer $$n$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Regular space)</p>

Here **regular** means that a point and a closed set omitting it have disjoint open neighborhoods. That is, if $$F$$ is closed and $$x\in E\setminus F$$, there are $$U,V\in\mathcal T$$ with $$x\in U$$, $$F\subseteq V$$, and $$U\cap V=\varnothing$$.

</div>

This convention separates regularity from the singleton condition. A regular space with closed singletons is Hausdorff by applying regularity to $$x$$ and $$F=\{y\}$$. Metric spaces are Hausdorff because the balls of radius $$d(x,y)/2$$ around distinct $$x,y$$ are disjoint. They are also regular. If $$F$$ is closed and $$x\notin F$$, choose $$r>0$$ with $$B(x,r)\cap F=\varnothing$$. The open set $$B(x,r/2)$$ contains $$x$$, and the complement of the closed ball $$\bar B(x,r/2)$$ contains $$F$$. These neighborhoods are disjoint.

## Compactness and local compactness

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Compact subset)</p>

A subset $$K\subseteq E$$ is **compact** if every open cover has a finite subcover.

$$
K\subseteq\bigcup_{i\in I} U_i,\quad U_i\in\mathcal T
\quad\Longrightarrow\quad
\exists J\subseteq I\text{ finite with }K\subseteq\bigcup_{i\in J}U_i.
$$

Compactness can equivalently be checked using relatively open sets in $$K$$. Replacing each ambient open set $$U_i$$ by its trace $$K\cap U_i$$ preserves exactly which indices cover $$K$$. Conversely, every relatively open set is such a trace.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-compactness.png' | relative_url }}" alt="The same tan ellipse is covered by overlapping pale blue open sets. Five of the original sets suffice to cover the entire ellipse." width="1440" height="594">
  <figcaption>A chosen open cover and a finite subcover of the same set.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Closed subsets and finite unions of compact sets)</p>

1. A relatively closed subset of a compact subspace is compact.
2. A finite union of compact subsets of the same space is compact.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$K$$ be compact and let $$C$$ be closed in the subspace $$K$$. Given an open cover of $$C$$ with ambient open sets, intersect its members with $$K$$ and add the relatively open set $$K\setminus C$$. The resulting family covers $$K$$. A finite subcover exists, and deleting $$K\setminus C$$ leaves a cover of $$C$$ because it contains no point of $$C$$. The ambient sets corresponding to the remaining traces give the desired finite subcover.

Suppose $$K_1,\ldots,K_n$$ are compact and an open family covers $$\bigcup_{i=1}^n K_i$$. This family covers each $$K_i$$, so for every $$i$$ there is a finite subfamily covering $$K_i$$. The union of these finitely many finite families is finite and covers the full union.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Separating a point from a compact set)</p>

If $$E$$ is Hausdorff, $$K\subseteq E$$ is compact, and $$x\notin K$$, there are disjoint open sets $$U,V$$ with $$x\in U$$ and $$K\subseteq V$$. Consequently, every compact subset of a Hausdorff space is closed.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For each $$y\in K$$, Hausdorff separation gives disjoint open sets $$U_y,V_y$$ around $$x,y$$, respectively. The sets $$V_y$$ form an open cover of $$K$$. Choose $$y_1,\ldots,y_n$$ so that $$V_{y_1},\ldots,V_{y_n}$$ already cover $$K$$. Put

$$
U=\bigcap_{i=1}^n U_{y_i},\qquad V=\bigcup_{i=1}^n V_{y_i}.
$$

The intersection is finite, so $$U$$ is open and contains $$x$$. The union $$V$$ is open and contains $$K$$. If a point were in both, it would lie in some $$V_{y_i}$$ and also in the corresponding $$U_{y_i}$$, which is impossible. For $$K=\varnothing$$, take $$U=E$$ and $$V=\varnothing$$. For every point outside $$K$$ we now have an open neighborhood disjoint from $$K$$, so $$E\setminus K$$ is open.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Locally compact space)</p>

A space is **locally compact** if each point has a compact neighborhood. Equivalently, for each $$x\in E$$ there exist an open set $$U$$ and a compact set $$K$$ such that $$x\in U\subseteq K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Shrinking neighborhoods)</p>

In a Hausdorff space, if a neighborhood $$N$$ of $$x$$ has compact boundary, it contains a closed neighborhood of $$x$$. In a locally compact Hausdorff space, every neighborhood of a point contains a compact neighborhood of that point.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Since $$x\in\operatorname{int}(N)$$, it lies outside $$\partial N$$. Separate $$x$$ from the compact set $$\partial N$$ by disjoint open sets $$U,V$$, respectively. Every point of $$V$$ has a neighborhood disjoint from $$U$$, so $$V\cap\overline U=\varnothing$$. In particular, $$\overline U$$ misses $$\partial N$$. Put $$F=\overline{U\cap N}$$. This is a closed neighborhood of $$x$$ because it contains the open set $$U\cap\operatorname{int}(N)$$. Also $$F\subseteq\overline U\cap\overline N$$. Since $$\overline N=\operatorname{int}(N)\cup\partial N$$ and $$\overline U$$ misses the boundary, it follows that $$F\subseteq N$$.

In the locally compact case, let $$K$$ be a compact neighborhood of $$x$$. The first theorem on Hausdorff compact subsets gives that $$K$$ is closed, so $$\overline{N\cap K}\subseteq K$$. The boundary $$\partial(N\cap K)$$ is closed and lies in this closure, hence is a closed subset of $$K$$ and is compact. Apply the compact-boundary argument above to $$N\cap K$$. The resulting closed neighborhood lies inside $$K$$, so it is compact by the theorem on closed subsets.

</details>

## Countability and convergence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Dense subset)</p>

A subset $$D\subseteq E$$ is **dense** if it meets every nonempty open set.

</div>

The neighborhood criterion for closure gives $$D\text{ dense}\Longleftrightarrow\overline D=E$$. If $$D$$ is dense, any neighborhood of any point contains a nonempty open set and therefore meets $$D$$. Conversely, if $$\overline D=E$$ and $$U$$ is nonempty and open, choose $$x\in U$$. The neighborhood $$U$$ of $$x\in\overline D$$ meets $$D$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (First countable, second countable, and separable)</p>

1. A space is **first countable** if each point $$x$$ has a countable local basis of open neighborhoods. This means that each neighborhood of $$x$$ contains at least one member of that basis.
2. A space is **second countable** if its topology has a countable basis.
3. A space is **separable** if it has a countable dense subset.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Consequences of a countable basis)</p>

Every second-countable space is first countable and separable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For first countability at $$x$$, keep only the basic sets containing $$x$$. Every neighborhood contains an open set around $$x$$, and that open set contains a basic set around $$x$$. Thus the retained countable family is a local basis. For separability, choose one point from each nonempty basic set. The chosen set is at most countable. Every nonempty open set contains a nonempty basic set and hence contains one of the chosen points.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Topological convergence)</p>

A sequence $$(x_n)$$ **converges** to $$x$$ if it is eventually in every neighborhood of $$x$$.

$$
x_n\to x
\quad\Longleftrightarrow\quad
\forall U\in\mathcal T\text{ with }x\in U,\
\exists N\in\mathbb N,\
\forall n\ge N,\ x_n\in U.
$$

It suffices to test open neighborhoods because every neighborhood contains one. When a metric induces the topology, it suffices to test balls around $$x$$, which gives the metric convergence criterion.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniqueness of limits in Hausdorff spaces)</p>

If $$E$$ is Hausdorff and a sequence converges to $$x$$ and $$y$$ in $$E$$, then $$x=y$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$x\ne y$$, take disjoint open neighborhoods $$U,V$$ of $$x,y$$. The terms lie in $$U$$ from some index $$N_1$$ onward and in $$V$$ from some index $$N_2$$ onward. A term with index at least $$\max\{N_1,N_2\}$$ must then lie in the empty intersection, a contradiction.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sequential closure in first-countable spaces)</p>

In every topological space, a limit of a sequence from $$A$$ belongs to $$\overline A$$. In a first-countable space the converse holds.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$x_n\in A$$ and $$x_n\to x$$, every neighborhood of $$x$$ contains some $$x_n$$. It therefore meets $$A$$, so $$x\in\overline A$$. For the converse, let $$x\in\overline A$$ and take a countable local basis $$U_1,U_2,\ldots$$ at $$x$$, repeating members if there are finitely many. Put $$V_n=\bigcap_{j=1}^n U_j$$. Each $$V_n$$ is an open neighborhood, so choose $$x_n\in A\cap V_n$$. Given any neighborhood $$N$$, some $$U_k$$ is contained in $$N$$. For all $$n\ge k$$, $$x_n\in V_n\subseteq U_k\subseteq N$$. Hence $$x_n\to x$$.

</details>

Every metric space is first countable. At $$x$$ the balls $$B(x,1/n)$$ form a countable local basis because every neighborhood of $$x$$ contains a ball of positive radius. First countability provides the same ability to test a countable, decreasing collection of neighborhoods without requiring a metric.

## Continuity and homeomorphisms

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Continuity)</p>

A map $$f:(E,\mathcal T)\to(F,\mathcal S)$$ is **continuous** if the inverse image of every open set is open.

$$
\forall V\in\mathcal S,\qquad f^{-1}(V)\in\mathcal T.
$$

It is **continuous at** $$x\in E$$ if the inverse image of every neighborhood of $$f(x)$$ is a neighborhood of $$x$$. Here $$f^{-1}(V)=\{x\in E:f(x)\in V\}$$ is a set inverse image and is defined for every map.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Tests for continuity)</p>

The following conditions are equivalent for $$f:E\to F$$.

1. $$f$$ is continuous.
2. $$f^{-1}(C)$$ is closed in $$E$$ for every closed $$C\subseteq F$$.
3. $$f$$ is continuous at every point of $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$f$$ is continuous and $$C$$ is closed, then $$F\setminus C$$ is open. Its inverse image is $$E\setminus f^{-1}(C)$$, so $$f^{-1}(C)$$ is closed. Conversely, for open $$V\subseteq F$$, apply the closed-set assumption to $$F\setminus V$$ and take complements to see that $$f^{-1}(V)$$ is open.

If $$f$$ is continuous and $$N$$ is a neighborhood of $$f(x)$$, choose an open $$V$$ with $$f(x)\in V\subseteq N$$. Then $$f^{-1}(V)$$ is an open set containing $$x$$ and contained in $$f^{-1}(N)$$, as required for continuity at $$x$$.

If $$f$$ is continuous at every point and $$V$$ is open, then for any $$x\in f^{-1}(V)$$, the set $$V$$ is a neighborhood of $$f(x)$$. Therefore $$f^{-1}(V)$$ is a neighborhood of each of its points, which makes it open.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Continuity and sequential continuity)</p>

A continuous map sends a convergent sequence to a sequence converging to the image of its limit.

$$
x_n\to x\qquad\Longrightarrow\qquad f(x_n)\to f(x).
$$

If the domain is first countable, a map satisfying this implication for every sequence and limit is continuous.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Suppose $$f$$ is continuous and $$x_n\to x$$. An open neighborhood $$V$$ of $$f(x)$$ has an open inverse image containing $$x$$. The terms $$x_n$$ are eventually in $$f^{-1}(V)$$, so $$f(x_n)$$ is eventually in $$V$$. This works for every such $$V$$.

Suppose $$E$$ is first countable and $$f$$ is not continuous. Some point $$x$$ fails pointwise continuity, so there is an open neighborhood $$V$$ of $$f(x)$$ for which $$f^{-1}(V)$$ is not a neighborhood of $$x$$. To see why we can choose $$V$$ open, start with any neighborhood witnessing failure and take an open neighborhood contained in it. If the smaller inverse image were a neighborhood, the larger one would be too. Choose a countable decreasing local basis $$W_n$$ at $$x$$ by taking successive finite intersections of a countable local basis. Each $$W_n$$ contains a point $$x_n$$ outside $$f^{-1}(V)$$. The basis condition gives $$x_n\to x$$, but no term $$f(x_n)$$ lies in $$V$$. Thus the sequential implication fails.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: A sequentially continuous map that is discontinuous</summary>

Let $$E$$ be uncountable and give it the **cocountable topology**, in which a set is open if it is empty or its complement is countable. This is a topology. A union with a nonempty member has complement contained in the countable complement of that member. A finite intersection of nonempty open sets has countable complement because it is the union of finitely many countable complements.

If $$x_n\to x$$, let $$C=\{x_n:n\in\mathbb N,\ x_n\ne x\}$$. This set is countable and excludes $$x$$, so $$E\setminus C$$ is an open neighborhood of $$x$$. Every term in that neighborhood equals $$x$$. Hence every convergent sequence is eventually constant at its limit. The identity from this topology to the discrete topology on the same set sends every convergent sequence to a sequence with the same limit, but the inverse image of a singleton is a singleton. In an uncountable set its complement is uncountable, so the singleton is not open in the domain. The identity is therefore discontinuous.

This space is also non-Hausdorff with unique sequential limits. Two nonempty open sets must intersect because the union of their countable complements cannot exhaust an uncountable set. Thus pairwise Hausdorff separation is sufficient for uniqueness of limits, while this example gives uniqueness by a different mechanism.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Composition, restriction, and compact images)</p>

1. A composition of continuous maps is continuous.
2. If $$f:E\to F$$ is continuous at each point of $$A\subseteq E$$, then $$f\restriction_A:A\to F$$ is continuous with the subspace topology on $$A$$.
3. If $$f:E\to F$$ is continuous and $$K\subseteq E$$ is compact, then $$f(K)$$ is compact.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$f:E\to F$$ and $$g:F\to G$$ be continuous. For open $$W\subseteq G$$, the set $$g^{-1}(W)$$ is open in $$F$$. Thus $$(g\circ f)^{-1}(W)=f^{-1}(g^{-1}(W))$$ is open in $$E$$.

For open $$V\subseteq F$$ and $$x\in A\cap f^{-1}(V)$$, continuity at $$x$$ gives an open $$U_x\subseteq E$$ with $$x\in U_x\subseteq f^{-1}(V)$$. Then $$A\cap U_x$$ is relatively open and lies in $$(f\restriction_A)^{-1}(V)$$. Taking the union of the relatively open neighborhoods supplied for these points gives all of $$(f\restriction_A)^{-1}(V)$$. Hence the restriction is continuous.

Let $$(V_i)_{i\in I}$$ be an open cover of $$f(K)$$. The sets $$f^{-1}(V_i)$$ are open in $$E$$ and cover $$K$$. Compactness gives a finite $$J\subseteq I$$ for which the inverse images indexed by $$J$$ still cover $$K$$. For any $$y\in f(K)$$, pick $$x\in K$$ with $$f(x)=y$$. This $$x$$ belongs to some $$f^{-1}(V_j)$$ with $$j\in J$$, so $$y\in V_j$$. Thus the corresponding finite subfamily covers $$f(K)$$.

</details>

The converse to the restriction statement can fail even on a singleton. For example, $$f:\mathbb R\to\mathbb R$$ given by $$f(0)=1$$ and $$f(x)=0$$ for $$x\ne0$$ is discontinuous at $$0$$ because $$f^{-1}((1/2,3/2))=\{0\}$$ is not a neighborhood of $$0$$. Its restriction to $$\{0\}$$ is continuous since the only possible inverse images are $$\varnothing$$ and $$\{0\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Homeomorphism)</p>

A **homeomorphism** $$f:E\to F$$ is a bijection such that both $$f$$ and the inverse function $$f^{-1}:F\to E$$ are continuous. Two spaces are **homeomorphic** if there is a homeomorphism between them.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$f$$ is a homeomorphism and $$A\subseteq E$$ is open, then $$f(A)=(f^{-1})^{-1}(A)$$ is open in $$F$$ by continuity of the inverse function. Conversely, if $$f(A)$$ is open, then $$A=f^{-1}(f(A))$$ is open by continuity of $$f$$ and injectivity. The identity on a space is a homeomorphism, the inverse of a homeomorphism exchanges its two continuous maps, and a composition of homeomorphisms and its inverse are continuous by the composition theorem. These three facts give reflexivity, symmetry, and transitivity of being homeomorphic.

</details>

## Connectedness

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Connected space)</p>

A space $$E$$ is **disconnected** if there exist nonempty open sets $$U,V\subseteq E$$ with

$$
E=U\cup V,\qquad U\cap V=\varnothing.
$$

It is **connected** when no such pair exists. A subset is connected when its subspace topology is connected.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Clopen sets and continuous images)</p>

A space is connected exactly when its only clopen sets are $$\varnothing$$ and $$E$$. The continuous image of a connected space is connected in its subspace topology.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

In a disconnection $$E=U\cup V$$, the two open sets are each other's complements, so both are closed. Conversely, a nonempty proper clopen set $$U$$ and its complement form a disconnection.

Let $$f:E\to F$$ be continuous, with $$E$$ connected. If $$f(E)$$ had a disconnection into nonempty relatively open sets $$U,V$$, their inverse images would be open in $$E$$. For example, write $$U=f(E)\cap W$$ with $$W$$ open in $$F$$, so $$f^{-1}(U)=f^{-1}(W)$$. The inverse images are both nonempty because each set meets the image. They are disjoint and cover $$E$$, giving a contradiction.

</details>

<details class="math-proof" markdown="block">
<summary>Example: A real interval is connected</summary>

Suppose an interval $$J\subseteq\mathbb R$$ has a disconnection into relatively open sets $$U,V$$. Pick $$a\in U$$ and $$b\in V$$, relabeling the sets if needed so that $$a<b$$. The interval $$[a,b]$$ lies in $$J$$. Put $$c=\sup(U\cap[a,b])$$. Because $$V$$ is relatively open around $$b$$, points of $$[a,b]$$ sufficiently near $$b$$ belong to $$V$$. This gives $$c<b$$. If $$c\in U$$, relative openness gives a point of $$U\cap[a,b]$$ strictly to the right of $$c$$, contradicting the upper bound. If $$c\in V$$, then $$c>a$$ since $$a\in U$$, and a relative neighborhood of $$c$$ misses $$U$$. This contradicts the existence of points of $$U\cap[a,b]$$ arbitrarily close to $$c$$ from below, which follows from the supremum property. Both cases contradict $$c\in J=U\cup V$$.

</details>

## Product topologies

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Product topology)</p>

Let $$(E_i,\mathcal T_i)_{i\in I}$$ be a family of topological spaces. The **product topology** on $$E=\prod_{i\in I} E_i$$ is generated by the basic sets

$$
\prod_{i\in I} U_i,\qquad
U_i\in\mathcal T_i,\qquad
U_i=E_i\text{ for all but finitely many }i.
$$

In a finite product, all coordinates may be restricted, so for two factors the basic sets are the open rectangles $$U\times V$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Product basis and coordinate projections)</p>

The displayed family is a basis. The product topology is the coarsest topology making all coordinate projections $$p_i:E\to E_i$$ continuous. Consequently, for a map $$f:Z\to E$$ from a topological space $$Z$$,

$$
f\text{ is continuous}
\quad\Longleftrightarrow\quad
p_i\circ f\text{ is continuous for each }i\in I.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Taking $$U_i=E_i$$ for all $$i$$ gives the whole product. The intersection of two basic products is the product of the coordinatewise intersections. Those intersections are open, and the coordinates that can be restricted belong to the union of two finite sets. Thus the intersection is basic, and the basis theorem applies.

For open $$U\subseteq E_i$$, the set $$p_i^{-1}(U)$$ restricts only coordinate $$i$$ and is basic. Thus the projections are continuous. In any topology making the projections continuous, all these single-coordinate inverse images must be open. Every basic product is a finite intersection of such sets. All basic products, and hence their unions, must therefore be open in that topology.

If $$f$$ is continuous, each $$p_i\circ f$$ is continuous by composition. Conversely, suppose all the coordinate maps are continuous. For a basic set $$\prod_{i\in I}U_i$$, let $$J\subseteq I$$ be the finite set of restricted coordinates. Its inverse image under $$f$$ is $$\bigcap_{i\in J}(p_i\circ f)^{-1}(U_i)$$, which is open. Any open set is a union of basic sets, and inverse images commute with unions. Thus $$f$$ is continuous.

</details>

When all factors are copies of $$F$$, the product $$F^I$$ is the space of functions from $$I$$ to $$F$$. The projection $$p_i$$ evaluates a function at $$i$$, and a basic neighborhood specifies open constraints at only finitely many inputs. No topology on the index set is needed for this construction.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Hausdorff spaces and the diagonal)</p>

The space $$E$$ is Hausdorff if and only if $$\Delta_E=\{(x,x):x\in E\}$$ is closed in $$E\times E$$ with its product topology.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$E$$ is Hausdorff and $$(x,y)\notin\Delta_E$$, take disjoint open neighborhoods $$U,V$$ of $$x,y$$. Then $$U\times V$$ is an open neighborhood of $$(x,y)$$ that misses the diagonal because a diagonal point in the rectangle would have its coordinate in $$U\cap V$$. The complement of the diagonal is therefore open. Conversely, if the diagonal is closed and $$x\ne y$$, there is an open rectangle $$U\times V$$ containing $$(x,y)$$ and contained in the complement. If some $$z$$ belonged to $$U\cap V$$, then $$(z,z)$$ would belong to that rectangle. Hence $$U$$ and $$V$$ are disjoint, proving Hausdorff separation.

</details>

<!-- ## Examples and special cases

### Indiscrete and discrete topologies

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Indiscrete and discrete topologies)</p>

The **indiscrete topology**, also called the trivial topology, is $$\{\varnothing,E\}$$. The **discrete topology** is $$\mathcal P(E)$$. These are respectively the coarsest and finest topologies on $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Open sets, limits, compactness, and maps in the two extremes</summary>

1. **Indiscrete space.** The only open neighborhood of any point is $$E$$, so every sequence converges to every point. The space is connected by the clopen criterion. If $$A\subseteq E$$ is nonempty, any open cover of $$A$$ must contain $$E$$ itself, so $$A$$ is compact. A map into an indiscrete space is continuous since it only needs to pull back the whole space and the empty set. A continuous map from an indiscrete space to a Hausdorff space must be constant if the domain is nonempty. Otherwise, two distinct image points have disjoint open neighborhoods, whose inverse images would be disjoint, nonempty open sets in the indiscrete domain.
2. **Discrete space.** Distinct points have disjoint singleton neighborhoods. Since $$\{x\}$$ is open, $$x_n\to x$$ forces eventual equality to $$x$$. Eventual equality also suffices for convergence. Finite sets are compact because we can pick one cover member for each point, and an infinite set has a cover by singletons with no finite subcover. Any map out of a discrete space is continuous since every subset of the domain is open. A continuous map from a nonempty connected space into a discrete space is constant. If its image contained at least two points, one singleton and its complement would disconnect the image, contradicting preservation of connectedness.

</details>

### Euclidean spaces

On $$\mathbb R$$, the family of bounded open intervals $$(a,b)$$ with $$a<b$$ covers the line. Two such intervals that share $$x$$ intersect in the interval with left endpoint the larger of the two left endpoints and right endpoint the smaller of the two right endpoints. The basis theorem gives the usual topology. These intervals are exactly the open balls for the absolute-value metric because $$(a,b)=B((a+b)/2,(b-a)/2)$$.

On $$\mathbb R^n$$, the product topology has open boxes as basic sets. It agrees with the Euclidean metric topology. To see this, write $$\lVert v\rVert_\infty=\max_i\lvert v_i\rvert$$ and $$\lVert v\rVert_2=(\sum_i v_i^2)^{1/2}$$. Then

$$
\lVert v\rVert_\infty\le \lVert v\rVert_2\le\sqrt n\,\lVert v\rVert_\infty.
$$

A Euclidean ball of radius $$r$$ lies in the open box of coordinate radii $$r$$ with the same center. The box of coordinate radii $$r/\sqrt n$$ lies in the Euclidean ball. Every open box containing $$x$$ contains a box with center $$x$$ and equal positive coordinate radii, by taking the minimum distance to its finitely many faces. These inclusions show that the two families give the same neighborhoods and hence the same open sets.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Heine–Borel)</p>

For $$K\subseteq\mathbb R^n$$ with the usual topology,

$$
K\text{ is compact}\quad\Longleftrightarrow\quad K\text{ is closed and bounded}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

A compact subset is closed because the Euclidean space is Hausdorff. The open balls $$B(0,m)$$ for $$m\in\mathbb N$$ cover $$\mathbb R^n$$, so a finite subfamily covers $$K$$. These balls are nested. The largest one in a nonempty finite subcover contains $$K$$ and shows that $$K$$ is bounded. The empty set is bounded as well.

Suppose $$K$$ is closed and bounded. First, $$\mathbb R^n$$ is complete. If $$(x_k)$$ is a Euclidean Cauchy sequence, $$\lvert (x_k)_i-(x_\ell)_i\rvert\le\lVert x_k-x_\ell\rVert_2$$ shows that each coordinate is real Cauchy. Let $$x_i$$ be its real limit. For a given $$\varepsilon>0$$, choose an index after which all $$n$$ coordinate errors are less than $$\varepsilon/\sqrt n$$, taking the maximum of the finitely many thresholds. Then $$\lVert x_k-x\rVert_2<\varepsilon$$. Thus $$x_k\to x$$ in $$\mathbb R^n$$. A Cauchy sequence in the closed set $$K$$ therefore converges to a point of $$K$$, giving completeness in the restricted metric.

Boundedness places $$K$$ inside a box $$[-M,M]^n$$ for some $$M>0$$. For $$r>0$$, subdivide each side of the box into finitely many intervals of length less than $$r/\sqrt n$$. The resulting finitely many subboxes have Euclidean diameter less than $$r$$. A ball of radius $$r$$ around a point in each subbox covers that subbox, so these balls give a finite cover of $$K$$. Thus $$K$$ is totally bounded.

The metric compactness theorem identifies complete, totally bounded subsets with compact subsets. Apply it to $$K$$. The case $$K=\varnothing$$ follows from the empty subcover. [Metric Space · Boundedness and compactness]({{ '/writing/probability/metric-space/#boundedness-and-compactness' | relative_url }})

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Topological properties of Euclidean spaces)</p>

With its usual topology, $$\mathbb R^n$$ is Hausdorff, locally compact, connected, and second countable.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The Euclidean metric induces the topology, so the Hausdorff result for metric spaces applies.

Each point lies inside a closed, bounded box with nonempty interior, which is a compact neighborhood by Heine–Borel. Given an open neighborhood, choose a small Euclidean ball inside it and then take a smaller closed box about its center.

For any two points $$a,b\in\mathbb R^n$$, the map $$t\mapsto(1-t)a+tb$$ is continuous on $$[0,1]$$ since the distance between its values at $$s,t$$ is $$\lvert s-t\rvert\lVert b-a\rVert_2$$. Its image is connected by the interval example and the continuous-image result. If $$\mathbb R^n$$ were disconnected, choose $$a,b$$ on opposite sides. Intersecting the two open sets of the disconnection with the image would disconnect that image, a contradiction.

Open boxes with rational endpoints form a countable basis. The list is countable because each box is determined by $$2n$$ rational numbers. Given a point in an open set, first choose a basic open box containing the point and contained in the set. In each coordinate choose a rational on either side of the coordinate of the point and inside the corresponding interval. The new box has rational endpoints, contains the point, and stays inside the original open set.

</details>

Rational endpoints can also be replaced by dyadic rationals $$k/2^m$$, with $$k\in\mathbb Z$$ and $$m\in\mathbb N$$. For a nonempty interval $$(a,b)$$, take $$m$$ such that $$2^{-m}<b-a$$ and let $$k=\lfloor 2^m a\rfloor+1$$. Then $$a<k/2^m\le a+2^{-m}<b$$. Thus dyadic rationals form a countable dense subset of $$\mathbb R$$.

## From topology to measurable spaces

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Borel sigma-algebra)</p>

The **Borel sigma-algebra** of $$(E,\mathcal T)$$ is $$\mathcal B(E)=\sigma(\mathcal T)$$, the smallest family containing the open sets and closed under complements and countable unions. It also contains the closed sets, as they are complements of open sets.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Continuous maps are Borel measurable)</p>

If $$f:E\to F$$ is continuous, then $$f^{-1}(A)\in\mathcal B(E)$$ for every $$A\in\mathcal B(F)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$\mathcal M=\{A\subseteq F:f^{-1}(A)\in\mathcal B(E)\}$$. It contains $$F$$ because $$f^{-1}(F)=E$$. Since inverse images commute with complements and countable unions, $$\mathcal M$$ is closed under both operations. Continuity puts every open subset of $$F$$ in $$\mathcal M$$. Thus $$\mathcal M$$ is a sigma-algebra containing the topology on $$F$$. By minimality of the Borel sigma-algebra, $$\mathcal B(F)\subseteq\mathcal M$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Borel sets in a second-countable product)</p>

If both $$E$$ and $$F$$ are second countable, then the Borel sigma-algebra of their product topology is the product Borel sigma-algebra.

$$
\mathcal B(E\times F)=\mathcal B(E)\otimes\mathcal B(F),
$$

where the right-hand side is generated by rectangles $$A\times B$$ with $$A\in\mathcal B(E)$$ and $$B\in\mathcal B(F)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The coordinate projections are continuous, hence Borel measurable. Each Borel rectangle is the intersection $$p_1^{-1}(A)\cap p_2^{-1}(B)$$, so it is Borel in the product. This gives $$\mathcal B(E)\otimes\mathcal B(F)\subseteq\mathcal B(E\times F)$$.

Take countable bases in each factor. The rectangles formed from these bases are countable and form a basis of the product. Consequently, each open subset of the product is a union of at most countably many basic rectangles. Each such rectangle is in $$\mathcal B(E)\otimes\mathcal B(F)$$, which is closed under countable unions. Thus the product sigma-algebra contains every product-open set and therefore contains $$\mathcal B(E\times F)$$.

</details> -->

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
