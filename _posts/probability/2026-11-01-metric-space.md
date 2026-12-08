---
title: Foundation - Metric Space
slug: metric-space
topics: [probability]
order: 10
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A metric assigns a distance to each pair of points. The points can be real numbers, vectors, functions, or vertices of a graph. We start with the distance axioms and use them to define open sets, convergence, and compactness. Throughout, $$\mathbb N=\{1,2,\ldots\}$$.

## Metrics and balls

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Metric space)</p>

Let $$E\ne\varnothing$$. A **metric** is a function $$d:E\times E\to[0,\infty)$$ satisfying the following conditions for every $$x,y,z\in E$$.

1. **Identity of indiscernibles.** $$d(x,y)=0$$ if and only if $$x=y$$.
2. **Symmetry.** $$d(x,y)=d(y,x)$$.
3. **Triangle inequality.** $$d(x,z)\le d(x,y)+d(y,z)$$.

The pair $$(E,d)$$ is a **metric space**.

</div>

If we start with a real-valued function, the three axioms already imply nonnegativity. Indeed, $$0=d(x,x)\le d(x,y)+d(y,x)=2d(x,y)$$ and division by $$2$$ gives $$d(x,y)\ge0$$. Both directions of the first axiom matter. On a set with at least two elements, the identically zero function satisfies $$d(x,x)=0$$, symmetry, and the triangle inequality, yet it assigns distance zero to distinct points.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Open and closed balls)</p>

For $$x\in E$$ and $$r>0$$, the **open ball** and **closed ball** are

$$
B_d(x,r)=\{y\in E:d(x,y)<r\},\qquad
\bar B_d(x,r)=\{y\in E:d(x,y)\le r\}.
$$

We omit the subscript when the metric is clear. A set $$N\subseteq E$$ is a **neighborhood** of $$x$$ if there exists $$r>0$$ such that $$B(x,r)\subseteq N$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Reverse triangle inequality)</p>

For every $$x,y,z\in E$$, $$\lvert d(x,z)-d(y,z)\rvert\le d(x,y)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The triangle inequality gives $$d(x,z)\le d(x,y)+d(y,z)$$, so $$d(x,z)-d(y,z)\le d(x,y)$$. Exchanging $$x$$ and $$y$$ gives $$d(y,z)-d(x,z)\le d(y,x)=d(x,y)$$. The absolute value is the larger of the two differences, so it has the same upper bound.

</details>

## Open sets, closed sets, and the induced topology

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Open/Closed sets)</p>

- A subset $$U\subseteq E$$ is **open** if it is a neighborhood of every point it contains.

- A subset $$F\subseteq E$$ is **closed** if its complement $$E\setminus F$$ is open.

</div>

### Set operations on open sets

The radius in the definition of an open set can depend on the point. To study a union, it is enough to find a ball inside one member of the family. For an intersection, the same ball has to fit inside every member.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Unions and intersections of open sets)</p>

Let $$(E,d)$$ be a metric space and let $$(\Omega_i)_{i\in I}$$ be a family of open subsets of $$E$$, indexed by an arbitrary set $$I$$. For any finite subfamily, relabel its members as $$\Omega_1,\ldots,\Omega_N$$. Then

1. $$\varnothing$$ and $$E$$ are open.
2. The finite union $$\displaystyle\bigcup_{i=1}^{N}\Omega_i$$ is open.
3. The union $$\displaystyle\bigcup_{i\in I}\Omega_i$$ is open, including when $$I$$ is countably infinite.
4. The finite intersection $$\displaystyle\bigcap_{i=1}^{N}\Omega_i$$ is open.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **Empty and whole sets.** There are no points to check in $$\varnothing$$. For any $$x\in E$$, the ball $$B(x,1)$$ lies in $$E$$.
2. **Unions.** Let $$U=\bigcup_{i\in I}\Omega_i$$ and take $$x\in U$$. There is at least one index $$j\in I$$ with $$x\in\Omega_j$$. Since $$\Omega_j$$ is open, choose $$r>0$$ such that $$B(x,r)\subseteq\Omega_j$$. Then $$B(x,r)\subseteq U$$, so $$U$$ is open. This proves the arbitrary union case. The same argument applied to the subfamily $$(\Omega_i)_{i=1}^{N}$$ proves the finite union case. When $$I=\varnothing$$, the union is $$\varnothing$$.
3. **Finite intersections.** Let $$x\in\bigcap_{i=1}^{N}\Omega_i$$, where $$N\ge1$$. For each $$i$$ choose $$r_i>0$$ with $$B(x,r_i)\subseteq\Omega_i$$. Since the family is finite, $$r=\min_{1\le i\le N}r_i$$ is positive. If $$y\in B(x,r)$$, then $$d(x,y)<r\le r_i$$ for every $$i$$, so $$y\in\Omega_i$$ for every $$i$$. Thus $$B(x,r)\subseteq\bigcap_{i=1}^{N}\Omega_i$$. The intersection of zero sets is $$E$$.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: A countable intersection of open sets</summary>

In $$\mathbb R$$ with its usual distance, let $$\Omega_n=(-1/n,1/n)$$. To see that $$\Omega_n$$ is open, take $$x\in\Omega_n$$ and put $$r=1/n-\lvert x\rvert>0$$. If $$\lvert y-x\rvert<r$$, the triangle inequality gives $$\lvert y\rvert\le\lvert x\rvert+\lvert y-x\rvert<1/n$$, so $$B(x,r)\subseteq\Omega_n$$.

Every $$\Omega_n$$ contains $$0$$. For any $$x\ne0$$ choose $$n>1/\lvert x\rvert$$. Then $$1/n<\lvert x\rvert$$, so $$x\notin\Omega_n$$. Therefore $$\bigcap_{n=1}^\infty\Omega_n=\{0\}$$. Every ball $$B(0,r)$$ contains $$r/2\ne0$$, so the intersection is not open. Here the radii $$1/n$$ at $$0$$ have infimum zero, and the finite-intersection argument cannot produce a common positive radius.

</details>

### Set operations on closed sets

A closed set has an open complement. De Morgan's laws exchange unions and intersections when taking complements, so the rules for open sets give the corresponding rules for closed sets.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Unions and intersections of closed sets)</p>

Let $$(E,d)$$ be a metric space and let $$(\Theta_i)_{i\in I}$$ be a family of closed subsets of $$E$$, indexed by an arbitrary set $$I$$. For any finite subfamily, relabel its members as $$\Theta_1,\ldots,\Theta_N$$. Then

1. $$\varnothing$$ and $$E$$ are closed.
2. The finite union $$\displaystyle\bigcup_{i=1}^{N}\Theta_i$$ is closed.
3. The finite intersection $$\displaystyle\bigcap_{i=1}^{N}\Theta_i$$ is closed.
4. The intersection $$\displaystyle\bigcap_{i\in I}\Theta_i$$ is closed, including when $$I$$ is countably infinite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **Empty and whole sets.** Each is the complement of the other, and both are open by the preceding theorem.
2. **Finite unions.** Since $$\Theta_1,\ldots,\Theta_N$$ are closed, the sets $$E\setminus\Theta_i$$ are open. By De Morgan's law,

   $$
   E\setminus\bigcup_{i=1}^{N}\Theta_i=\bigcap_{i=1}^{N}(E\setminus\Theta_i).
   $$

   The right-hand side is a finite intersection of open sets, so it is open. Therefore $$\bigcup_{i=1}^{N}\Theta_i$$ is closed.
3. **Intersections.** For the full family $$(\Theta_i)_{i\in I}$$, De Morgan's law gives

   $$
   E\setminus\bigcap_{i\in I}\Theta_i=\bigcup_{i\in I}(E\setminus\Theta_i).
   $$

   The right-hand side is an arbitrary union of open sets, so it is open. Therefore $$\bigcap_{i\in I}\Theta_i$$ is closed. Applying this result to the subfamily $$(\Theta_i)_{i=1}^{N}$$ gives closedness of $$\bigcap_{i=1}^{N}\Theta_i$$. When $$I=\varnothing$$, the intersection is $$E$$.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: A countable union of closed sets</summary>

In $$\mathbb R$$ let $$\Theta_n=\{1/n\}$$. For any $$x\ne 1/n$$, the radius $$r=\lvert x-1/n\rvert$$ is positive and $$B(x,r)$$ does not contain $$1/n$$. Thus $$\mathbb R\setminus\Theta_n$$ is open, and every $$\Theta_n$$ is closed.

The complement of $$\bigcup_{n=1}^\infty\Theta_n$$ contains $$0$$. For every $$r>0$$ choose $$n>1/r$$. Then $$1/n\in B(0,r)\cap\Theta_n$$, so no ball about $$0$$ lies in that complement. The complement is not open, proving that the union is not closed.

</details>

### Topological spaces

Topology studies properties that preserve the openness and closeness of sets or can be expressed using open and closed sets, including convergence and continuity. A starting point is to ask which set operations preserve openness or closedness. The two preceding theorems give complementary rules. Arbitrary unions and finite intersections preserve openness, while arbitrary intersections and finite unions preserve closedness. Taking complements switches between the two rules by De Morgan's laws. It therefore suffices to specify the open sets and require them to obey the open-set rules.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Topological space)</p>

A **topology** on $$E$$ is a family $$\mathcal T\subseteq\mathcal P(E)$$, where $$\mathcal P(E)$$ is the family of all subsets of $$E$$, satisfying three axioms.

1. $$\varnothing\in\mathcal T$$ and $$E\in\mathcal T$$.
2. If $$\Omega_i\in\mathcal T$$ for each $$i\in I$$, then $$\displaystyle\bigcup_{i\in I}\Omega_i\in\mathcal T$$ for any index set $$I$$.
3. If $$\Omega_1,\ldots,\Omega_N\in\mathcal T$$, then $$\displaystyle\bigcap_{i=1}^{N}\Omega_i\in\mathcal T$$ for every $$N\ge1$$.

The pair $$(E,\mathcal T)$$ is a **topological space**, where $$\mathcal T$$ is the set of all open sets. A set $$U\subseteq E$$ is open in this space if $$U\in\mathcal T$$, and a set $$F\subseteq E$$ is closed if $$E\setminus F\in\mathcal T$$.

</div>

### The topology induced by a metric

A metric gives us a way to choose the open sets in a topology. A subset is open when each of its points is the center of an open ball contained in the subset.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Topology induced by a metric)</p>

For a metric space $$(E,d)$$, let

$$
\mathcal T_d=\bigl\{U\subseteq E\mid
  \forall x\in U,\ \exists r>0\ \text{such that } B_d(x,r)\subseteq U\bigr\}.
$$

The theorem on open sets proves that $$\mathcal T_d$$ contains $$\varnothing$$ and $$E$$, is closed under arbitrary unions, and is closed under finite intersections. Thus $$(E,\mathcal T_d)$$ is a topological space, and $$\mathcal T_d$$ is the **topology induced by** $$d$$.

</div>

We now use balls to describe the open sets in $$\mathcal T_d$$ and the topology on a subset of $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Balls, neighborhoods, and subspaces)</p>

Every open ball is open, and every closed ball is closed. Open balls form a **base** for $$\mathcal T_d$$, meaning every open set is a union of open balls. For a nonempty subset $$A\subseteq E$$, the restricted metric $$d_A=d\restriction_{A\times A}$$ induces the subspace topology $$\{A\cap U:U\in\mathcal T_d\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Take $$y\in B(x,r)$$ and set $$s=r-d(x,y)>0$$. For $$z\in B(y,s)$$, the triangle inequality gives $$d(x,z)\le d(x,y)+d(y,z)<d(x,y)+s=r$$. Thus $$B(y,s)\subseteq B(x,r)$$.
2. Take $$y\notin \bar B(x,r)$$ and set $$s=d(x,y)-r>0$$. For $$z\in B(y,s)$$, the reverse triangle inequality gives $$d(x,z)\ge d(x,y)-d(y,z)>d(x,y)-s=r$$. So $$B(y,s)$$ lies in the complement of $$\bar B(x,r)$$, proving that the complement is open.
3. If $$U$$ is open, the balls contained in $$U$$ cover it because each $$x\in U$$ has such a ball centered at $$x$$. Conversely, every union of open balls is open. It also follows that $$N$$ is a neighborhood of $$x$$ exactly when some open set $$U$$ satisfies $$x\in U\subseteq N$$. A ball works in one direction, and the definition of open supplies a ball in the other.
4. All metric axioms remain valid when the points are restricted to $$A$$. For $$x\in A$$, the ball of radius $$r$$ in $$A$$ is $$A\cap B_d(x,r)$$. If $$U$$ is open in $$E$$, then a ball about each $$x\in A\cap U$$ contained in $$U$$ gives a restricted ball contained in $$A\cap U$$. Conversely, if $$V$$ is open in $$A$$, for each $$x\in V$$ choose $$r_x>0$$ with $$A\cap B_d(x,r_x)\subseteq V$$. The set $$U=\bigcup_{x\in V}B_d(x,r_x)$$ is open in $$E$$. Each $$x\in V$$ belongs to $$A\cap U$$, and each point of $$A\cap U$$ belongs to one of the restricted balls and hence to $$V$$. Therefore $$V=A\cap U$$.

</details>

### Closure and Hausdorff separation

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Closure)</p>

Let $$(E,\mathcal T)$$ be a topological space and let $$A\subseteq E$$. The **closure** $$\overline A$$ is the intersection of all closed subsets of $$E$$ that contain $$A$$.

$$
\overline A
=\bigcap_{\substack{A\subseteq F\subseteq E\\ E\setminus F\in\mathcal T}} F.
$$

</div>

The family in the intersection contains $$E$$ because $$E\setminus E=\varnothing\in\mathcal T$$. Each member contains $$A$$, so $$A\subseteq\overline A$$. The intersection is closed by the closed-set theorem, and it lies in every closed set containing $$A$$. Thus $$\overline A$$ is the smallest closed set containing $$A$$, with respect to inclusion.

A space is **Hausdorff** if any two distinct points have disjoint open neighborhoods.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Closure and separation by balls)</p>

A point $$x$$ belongs to $$\overline A$$ exactly when every $$B(x,r)$$ with $$r>0$$ meets $$A$$. Every metric space is Hausdorff.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$x\notin\overline A$$, the open set $$E\setminus\overline A$$ contains $$x$$ and is disjoint from $$A$$. A sufficiently small ball about $$x$$ lies in that open set. Conversely, if $$B(x,r)\cap A=\varnothing$$, the closed set $$E\setminus B(x,r)$$ contains $$A$$ and omits $$x$$. Since $$\overline A$$ is contained in that closed set, it omits $$x$$ as well.

For distinct $$x,y$$ put $$r=d(x,y)/2>0$$. If $$z$$ belonged to both $$B(x,r)$$ and $$B(y,r)$$, then $$d(x,y)\le d(x,z)+d(z,y)<2r=d(x,y)$$, a contradiction. The two open balls are therefore disjoint.

</details>

A closed ball can properly contain the closure of the corresponding open ball. For instance, on $$E=\{0,1\}$$ with the usual distance, $$B(0,1)=\{0\}$$ and $$\bar B(0,1)=E$$. Since $$B(1,1)=\{1\}$$ is open, $$\{0\}$$ is closed and is its own closure.

## Comparing metrics and metrizability

A topology on $$E$$ is **metrizable** if it is $$\mathcal T_d$$ for some metric $$d$$ on $$E$$. For example, the topology $$\{\varnothing,E\}$$ on a set with at least two elements fails the Hausdorff condition because the only open neighborhood of a point is $$E$$. It therefore cannot come from a metric. Two metrics on the same set are **topologically equivalent** if they generate the same open sets. Equality of the induced topologies makes this relation reflexive, symmetric, and transitive.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Comparing two metric topologies)</p>

For metrics $$d,e$$ on $$E$$, the topology $$\mathcal T_e$$ is finer than $$\mathcal T_d$$, meaning $$\mathcal T_d\subseteq\mathcal T_e$$, if and only if for each $$x\in E$$ and each $$r>0$$ there exists $$s>0$$ with $$B_e(x,s)\subseteq B_d(x,r)$$. The metrics are topologically equivalent when the ball condition holds in both directions.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Assume $$\mathcal T_d\subseteq\mathcal T_e$$. Each $$B_d(x,r)$$ is $$d$$-open, hence $$e$$-open. Applying $$e$$-openness at its center gives the ball $$B_e(x,s)$$.

Conversely, suppose the ball condition holds and let $$U\in\mathcal T_d$$. For every $$x\in U$$, choose $$r>0$$ with $$B_d(x,r)\subseteq U$$, then choose $$s>0$$ with $$B_e(x,s)\subseteq B_d(x,r)$$. Thus every $$x\in U$$ has an $$e$$-ball inside $$U$$, proving $$U\in\mathcal T_e$$.

In particular, if constants $$a,b>0$$ satisfy $$a d(x,y)\le e(x,y)\le b d(x,y)$$ for all $$x,y$$, then $$B_e(x,ar)\subseteq B_d(x,r)$$ and $$B_d(x,r/b)\subseteq B_e(x,r)$$. The two inclusions follow by dividing the lower bound by $$a$$ and applying the upper bound with $$d(x,y)<r/b$$, respectively. Hence the metrics generate the same topology.

</details>

<!-- ### A sufficient condition for metrizability

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Urysohn metrization)</p>

A Hausdorff space is metrizable if it is **regular**, meaning a point and a closed set omitting it have disjoint open neighborhoods, and **second-countable**, meaning its topology has a countable base.

</div>

<details class="math-proof" markdown="block">
<summary>Proof by constructing a metric</summary>

**1. Shrink neighborhoods and obtain normality.** In this proof, closures refer to the given topology. For an open set $$O$$ and $$x\in O$$, use regularity to find disjoint open sets $$W$$ containing $$x$$ and $$V$$ containing $$E\setminus O$$. The closed set $$E\setminus V$$ contains $$W$$, so $$\overline W\subseteq E\setminus V\subseteq O$$. The same conclusion holds for a base element contained in $$W$$ and containing $$x$$.

Let $$F,G$$ be disjoint closed sets. By shrinking at every point of $$F$$, we obtain a countable family of base elements $$U_n$$ covering $$F$$ with $$\overline{U_n}\cap G=\varnothing$$. Likewise choose base elements $$V_n$$ covering $$G$$ with $$\overline{V_n}\cap F=\varnothing$$. A finite family can be padded with empty sets. Define

$$
U=\bigcup_{n\ge1}\left(U_n\setminus\bigcup_{k=1}^{n}\overline{V_k}\right),\qquad
V=\bigcup_{m\ge1}\left(V_m\setminus\bigcup_{k=1}^{m}\overline{U_k}\right).
$$

Each term is open because it removes a finite union of closed sets from an open set. The unions contain $$F$$ and $$G$$, respectively, because the removed closures miss the corresponding closed set. If a point lay in the $$n$$-th term of $$U$$ and the $$m$$-th term of $$V$$, then for $$m\le n$$ the first term would exclude it from $$V_m$$, and for $$n\le m$$ the second term would exclude it from $$U_n$$. Thus $$U$$ and $$V$$ are disjoint. This is **normality**. In particular, for any closed $$K$$ contained in an open $$O$$, separate $$K$$ and $$E\setminus O$$ by disjoint open sets. The resulting open neighborhood $$W$$ of $$K$$ satisfies $$K\subseteq W\subseteq\overline W\subseteq O$$ by the same complement argument.

**2. Construct a continuous function separating closed sets.** For disjoint closed $$F,G$$, set $$W_1=E\setminus G$$ and choose an open $$W_0$$ with $$F\subseteq W_0\subseteq\overline{W_0}\subseteq W_1$$. At stage $$j$$ insert an open set at each new dyadic midpoint $$q=(a+b)/2$$ between consecutive indices of the previous stage. Apply the closed-set shrinking property to $$\overline{W_a}\subseteq W_b$$ to get $$\overline{W_a}\subseteq W_q\subseteq\overline{W_q}\subseteq W_b$$. After all stages, $$\overline{W_a}\subseteq W_b$$ whenever $$a<b$$ are dyadic indices in $$[0,1]$$.

Write $$D$$ for these indices and define $$f(x)=\inf\bigl(\{q\in D:x\in W_q\}\cup\{1\}\bigr)$$. On $$F$$ the index $$0$$ is available, so $$f=0$$. On $$G$$ no index is available, so $$f=1$$. For $$0<t\le1$$, $$\{f<t\}=\bigcup_{q<t}W_q$$ by the definition of infimum. For $$0\le t<1$$,

$$
\{f>t\}=\bigcup_{\substack{q\in D\\t<q<1}}(E\setminus\overline{W_q}).
$$

If $$f(x)>t$$, choose dyadic indices $$t<q<b<f(x)$$. Then $$x\notin W_b$$, so $$x\notin\overline{W_q}$$. Conversely, if $$x\notin\overline{W_q}$$, it belongs to none of the $$W_a$$ with $$a\le q$$ and hence $$f(x)\ge q>t$$. The other sublevel and superlevel sets are empty or all of $$E$$. Both types of sets are open, so inverse images of real open intervals are open and $$f$$ is continuous.

**3. Encode the base with distance coordinates.** Write the countable base as $$\{O_i\}$$. For each pair with $$\overline{O_i}\subseteq O_j$$, use step 2 to construct a continuous function that is $$1$$ on $$\overline{O_i}$$ and $$0$$ on $$E\setminus O_j$$, taking values in $$[0,1]$$. Enumerate the functions as $$(f_k)_{k\ge1}$$, padding with zero functions if needed. Define

$$
d(x,y)=\sum_{k=1}^{\infty}2^{-k}\lvert f_k(x)-f_k(y)\rvert.
$$

The sum is finite since it is bounded by $$\sum_{k\ge1}2^{-k}=1$$. It is symmetric and nonnegative, and summing the real triangle inequalities gives the triangle inequality for $$d$$. For distinct $$x,y$$, choose a base element $$O_j$$ containing $$x$$ and omitting $$y$$ using Hausdorff separation. Then shrink a base element $$O_i$$ about $$x$$ so that $$\overline{O_i}\subseteq O_j$$. The associated coordinate has values $$1$$ at $$x$$ and $$0$$ at $$y$$, so $$d(x,y)>0$$. For $$x=y$$ every term vanishes.

**4. Compare open sets.** For a fixed $$x$$ and radius $$r>0$$, choose $$N$$ with $$\sum_{k>N}2^{-k}<r/2$$. The original open neighborhood of $$x$$ where $$\lvert f_k(y)-f_k(x)\rvert<r/2$$ for each $$k\le N$$ is contained in $$B_d(x,r)$$ because the initial sum is at most $$r/2$$ and the tail is smaller than $$r/2$$. Applying this at every point of a $$d$$-open set shows that it is open in the original topology. Conversely, if $$O$$ is open and $$x\in O$$, choose base elements with $$x\in O_i\subseteq\overline{O_i}\subseteq O_j\subseteq O$$. For their coordinate $$f_k$$, every $$y\notin O_j$$ has $$d(x,y)\ge2^{-k}$$. Thus $$B_d(x,2^{-k})\subseteq O_j\subseteq O$$, and the original open set is $$d$$-open.

</details> -->

## Convergence and completeness

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence of a sequence)</p>

Let $$(x_n)$$ be a sequence in a metric space $$(E,d)$$ and let $$x\in E$$. The sequence **converges** to $$x$$ if it is eventually in every neighborhood of $$x$$. Equivalently, for any distance tolerance $$\varepsilon>0$$, all terms from some index $$N$$ onward lie within that tolerance of $$x$$.

$$
x_n\to x
\quad\Longleftrightarrow\quad
\forall\varepsilon>0,\ \exists N\in\mathbb N,\ \forall n\in\mathbb N,\quad
n\ge N\ \Longrightarrow\ d(x_n,x)<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Properties of metric convergence)</p>

1. For a sequence $$(x_n)$$ in $$(E,d)$$ and $$x\in E$$, convergence in the neighborhood sense, the metric $$\varepsilon$$ condition, and the real limit $$d(x_n,x)\to0$$ are equivalent.
2. The limit of a convergent sequence in a metric space is unique. If $$x_n\to x$$ and $$x_n\to y$$, then $$x=y$$.
3. If $$d$$ and $$e$$ are topologically equivalent metrics on $$E$$, then $$x_n\to x$$ with respect to $$d$$ if and only if $$x_n\to x$$ with respect to $$e$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$x_n\to x$$ in the neighborhood sense, apply the definition to $$B(x,\varepsilon)$$ to obtain $$d(x_n,x)<\varepsilon$$ for all sufficiently large $$n$$. Conversely, if the metric condition holds and $$U$$ is a neighborhood of $$x$$, choose $$\varepsilon>0$$ with $$B(x,\varepsilon)\subseteq U$$. The metric condition gives $$x_n\in B(x,\varepsilon)\subseteq U$$ for all sufficiently large $$n$$. Since $$d(x_n,x)\ge0$$, the same condition is equivalent to the real limit $$d(x_n,x)\to0$$.
2. Suppose $$x_n\to x$$ and $$x_n\to y$$ with $$x\ne y$$. Set $$\varepsilon=d(x,y)/2>0$$. Choose $$N_1,N_2$$ such that $$d(x_n,x)<\varepsilon$$ for $$n\ge N_1$$ and $$d(x_n,y)<\varepsilon$$ for $$n\ge N_2$$. For $$n\ge\max(N_1,N_2)$$, the triangle inequality gives $$d(x,y)\le d(x,x_n)+d(x_n,y)<2\varepsilon=d(x,y)$$, a contradiction. Hence the limit is unique.
3. Equivalent metrics have the same open sets and therefore the same neighborhoods. Since convergence depends on eventual membership in these neighborhoods, equivalent metrics give the same convergent sequences with the same limits.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cauchy sequence)</p>

A sequence $$(x_n)$$ in $$(E,d)$$ is **Cauchy** if, for every distance tolerance $$\varepsilon>0$$, any two terms from some index $$N$$ onward are less than $$\varepsilon$$ apart. The same $$N$$ must work for all pairs of indices in that tail.

$$
\forall\varepsilon>0,\ \exists N\in\mathbb N,\ \forall m,n\in\mathbb N,\quad
(m\ge N\ \text{and}\ n\ge N)\ \Longrightarrow\ d(x_m,x_n)<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Properties of Cauchy sequences)</p>

1. Every convergent sequence is Cauchy.
2. A Cauchy sequence with a convergent subsequence converges to that subsequence's limit.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$x_n\to x$$ and fix $$\varepsilon>0$$. Choose $$N$$ with $$d(x_n,x)<\varepsilon/2$$ for every $$n\ge N$$. For $$m,n\ge N$$, the triangle inequality and symmetry give $$d(x_m,x_n)\le d(x_m,x)+d(x,x_n)<\varepsilon$$.
2. Suppose $$x_{n_k}\to x$$. For a fixed $$\varepsilon>0$$, take $$N$$ from the Cauchy condition with tolerance $$\varepsilon/2$$. The indices $$n_k$$ increase strictly, so we can choose $$k$$ large enough to satisfy both $$n_k\ge N$$ and $$d(x_{n_k},x)<\varepsilon/2$$. For every $$n\ge N$$ we have $$d(x_n,x)\le d(x_n,x_{n_k})+d(x_{n_k},x)<\varepsilon$$.

</details>

When does the Cauchy condition alone guarantee convergence to a point of the space?

Consider $$x_n=1/(n+1)$$ in $$(0,1)$$ and in $$[0,1]$$, both with the usual distance. Given $$\varepsilon>0$$, choose an integer $$N>1/\varepsilon$$. For all $$m,n\ge N$$, both $$x_m$$ and $$x_n$$ lie in $$(0,\varepsilon)$$, so $$\lvert x_m-x_n\rvert<\varepsilon$$. This makes the sequence Cauchy in both spaces. The terms tend to $$0$$ in the real line because $$\lvert x_n-0\rvert=1/(n+1)\to0$$. The point $$0$$ belongs to $$[0,1]$$, so the sequence converges there. Any limit in $$(0,1)$$ would also be a real limit, since the distance is the same. By uniqueness it would have to be $$0$$, which is excluded from $$(0,1)$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-completeness.png' | relative_url }}" alt="Two number lines show the same sequence approaching zero. A hollow endpoint excludes zero from the open interval. A filled endpoint includes zero in the closed interval." width="1584" height="720">
  <figcaption>The blue dots are terms of the same Cauchy sequence. The hollow and filled endpoints indicate whether the limiting point belongs to each space.</figcaption>
</figure>

The question now concerns the space as a whole. If every Cauchy sequence in the space has its limit in that space, we call this property **completeness**.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Complete space)</p>

A metric space $$(E,d)$$ is **complete** if every Cauchy sequence $$(x_n)$$ in $$E$$ converges to some $$x\in E$$.

</div>

The sequence in the figure shows that $$(0,1)$$ is incomplete. To see why $$[0,1]$$ is complete, take any Cauchy sequence in $$[0,1]$$. It is also Cauchy in $$\mathbb R$$ because the distances are the same. It therefore has a real limit by completeness of $$\mathbb R$$, and that limit lies in $$[0,1]$$ because the interval is closed.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sequential characterization of closure)</p>

Let $$(E,d)$$ be a metric space, $$A\subseteq E$$, and $$x\in E$$. A point $$x$$ belongs to the closure of $$A$$ if and only if there is a sequence in $$A$$ that converges to $$x$$.

$$
x\in\overline A
\quad\Longleftrightarrow\quad
\exists (x_n)\in A^{\mathbb N}\ \text{such that }x_n\to x.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$x\in\overline A$$. The ball characterization of closure gives $$B(x,1/n)\cap A\ne\varnothing$$ for each $$n\ge1$$, so choose $$x_n$$ in this intersection. Given $$\varepsilon>0$$, choose $$N>1/\varepsilon$$. For every $$n\ge N$$ we have $$d(x_n,x)<1/n\le1/N<\varepsilon$$. Hence $$x_n\to x$$.
2. Suppose a sequence $$(x_n)$$ in $$A$$ converges to $$x$$. For any $$r>0$$, convergence gives an index $$N$$ such that $$d(x_n,x)<r$$ for all $$n\ge N$$. In particular, $$x_N\in B(x,r)\cap A$$, so every open ball centered at $$x$$ meets $$A$$. The ball characterization of closure gives $$x\in\overline A$$.

</details>

Consequently, $$A$$ is closed exactly when it contains the limits in $$E$$ of all convergent sequences in $$A$$. Indeed, the theorem identifies those limits with $$\overline A$$, and $$A$$ is closed exactly when $$\overline A=A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Complete subspaces and closed sets)</p>

Let $$(E,d)$$ be a metric space and let $$A\subseteq E$$ be nonempty. Equip $$A$$ with the restricted metric $$d_A=d\restriction_{A\times A}$$, and take the closure $$\overline A$$ in $$E$$.

1. A complete subspace is closed in the ambient space.

   $$
   (A,d_A)\text{ is complete}\ \Longrightarrow\ \overline A=A.
   $$

2. In a complete ambient space, a subspace is complete exactly when it is closed.

   $$
   (E,d)\text{ is complete}
   \ \Longrightarrow\
   \bigl((A,d_A)\text{ is complete}\ \Longleftrightarrow\ \overline A=A\bigr).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$(A,d_A)$$ is complete, and take a sequence $$(x_n)$$ in $$A$$ that converges in $$E$$ to $$x$$. The theorem on Cauchy sequences makes $$(x_n)$$ Cauchy in $$E$$. For all $$m,n$$ we have $$d_A(x_m,x_n)=d(x_m,x_n)$$, so the sequence is also Cauchy in $$A$$. Completeness gives a limit $$a\in A$$. Since $$d(x_n,a)=d_A(x_n,a)$$, the sequence also converges to $$a$$ in $$E$$. Uniqueness of the limit in $$E$$ gives $$x=a\in A$$. Thus $$A$$ contains the limits in $$E$$ of its convergent sequences. By the sequential characterization of closed sets, $$A$$ is closed in $$E$$, so $$\overline A=A$$.
2. Suppose $$(E,d)$$ is complete. The implication from completeness of $$A$$ to closedness follows from part 1. For the converse, assume $$\overline A=A$$ and let $$(x_n)$$ be a Cauchy sequence in $$A$$. Because $$d$$ and $$d_A$$ agree on $$A\times A$$, the sequence is also Cauchy in $$E$$. Completeness of $$E$$ gives a limit $$x\in E$$. Since $$A$$ is closed in $$E$$ and all terms lie in $$A$$, the sequential characterization gives $$x\in A$$. Then $$d_A(x_n,x)=d(x_n,x)\to0$$, so $$(x_n)$$ converges in $$A$$. This proves that $$(A,d_A)$$ is complete.

</details>

## Continuous function

Let $$(E,d)$$ and $$(F,e)$$ be metric spaces. A map $$f:E\to F$$ is **continuous at** $$x$$ if the inverse image of every neighborhood of $$f(x)$$ is a neighborhood of $$x$$. It is **continuous** if it is continuous at every point of $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Three forms of continuity)</p>

Continuity at $$x$$ is equivalent to each of the following.

1. For every $$\varepsilon>0$$ there exists $$\delta>0$$ such that $$d(x,y)<\delta$$ implies $$e(f(x),f(y))<\varepsilon$$.
2. For every sequence $$x_n\to x$$ in $$E$$, the image sequence satisfies $$f(x_n)\to f(x)$$ in $$F$$.

Globally, $$f$$ is continuous exactly when the inverse image of every open subset of $$F$$ is open in $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$f$$ is continuous at $$x$$. For a given $$\varepsilon>0$$, $$f^{-1}(B_e(f(x),\varepsilon))$$ is a neighborhood of $$x$$, so it contains $$B_d(x,\delta)$$ for some $$\delta>0$$. This inclusion is the asserted implication. Conversely, if the implication holds and $$V$$ is a neighborhood of $$f(x)$$, choose $$\varepsilon>0$$ with $$B_e(f(x),\varepsilon)\subseteq V$$. The corresponding $$\delta$$ gives $$B_d(x,\delta)\subseteq f^{-1}(V)$$, so $$f^{-1}(V)$$ is a neighborhood of $$x$$.
2. Assume the $$\varepsilon$$–$$\delta$$ condition and let $$x_n\to x$$. Given $$\varepsilon>0$$, choose the corresponding $$\delta$$. For all sufficiently large $$n$$, $$d(x_n,x)<\delta$$, so $$e(f(x_n),f(x))<\varepsilon$$. Conversely, if the $$\varepsilon$$–$$\delta$$ condition fails, there is an $$\varepsilon_0>0$$ such that for every $$\delta>0$$ some $$y$$ satisfies $$d(x,y)<\delta$$ and $$e(f(x),f(y))\ge\varepsilon_0$$. Taking $$\delta=1/n$$ yields a sequence $$y_n\to x$$ whose images never enter $$B_e(f(x),\varepsilon_0)$$. This contradicts the sequential condition.
3. If $$f$$ is continuous everywhere and $$V\subseteq F$$ is open, then each $$x\in f^{-1}(V)$$ has a ball inside $$f^{-1}(V)$$ by pointwise continuity. Hence the preimage is open. Conversely, if preimages of open sets are open, any neighborhood $$V$$ of $$f(x)$$ contains an open ball about $$f(x)$$. Its preimage is open and contains $$x$$, so the larger set $$f^{-1}(V)$$ is a neighborhood of $$x$$.

</details>

### Uniform continuity

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Uniform continuity)</p>

A map $$f:E\to F$$ between the metric spaces $$(E,d)$$ and $$(F,e)$$ is **uniformly continuous** if

$$
\forall\varepsilon>0,\ \exists\delta>0,\ \forall x,y\in E,\qquad
d(x,y)<\delta\ \Longrightarrow\ e(f(x),f(y))<\varepsilon.
$$

For each output tolerance $$\varepsilon$$, a single input tolerance $$\delta$$ works for every pair $$x,y$$. In the quantifier order, $$\delta$$ is chosen before the points are specified.

</div>

For $$f(x)=x^2$$ on $$[0,1]$$ with the usual distance,

$$
\lvert f(x)-f(y)\rvert
=\lvert x-y\rvert\lvert x+y\rvert
\le2\lvert x-y\rvert.
$$

Given $$\varepsilon>0$$, choose $$\delta=\varepsilon/2$$. Then $$\lvert x-y\rvert<\delta$$ implies $$\lvert f(x)-f(y)\rvert<\varepsilon$$ everywhere on the interval. Fixing one of the points in the definition also shows that uniform continuity implies continuity at each point.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-uniform-continuity.png' | relative_url }}" alt="Two plots of x squared on the unit interval show the same input radius of 0.15 and the same output tolerance of 0.30 around different points. In both panels the highlighted curve stays inside the corresponding rectangle." width="1440" height="720">
  <figcaption>Both rectangles use the same input radius and output tolerance. The highlighted part of the graph stays within the output band in each panel.</figcaption>
</figure>

<details class="math-proof" markdown="block">
<summary>Counterexample: Pointwise continuity of x squared on the real line</summary>

The continuous map $$f(x)=x^2$$ on $$\mathbb R$$ is an example where pointwise choices of $$\delta$$ are insufficient for uniform continuity. At fixed $$x$$, take $$\delta=\min(1,\varepsilon/(2\lvert x\rvert+1))$$. For $$\lvert y-x\rvert<\delta$$ we have $$\lvert y+x\rvert\le2\lvert x\rvert+\lvert y-x\rvert<2\lvert x\rvert+1$$, so $$\lvert y^2-x^2\rvert=\lvert y-x\rvert\lvert y+x\rvert<\varepsilon$$. For the uniform condition take $$x_n=n$$ and $$y_n=n+1/n$$. Their distance is $$1/n\to0$$, while $$\lvert y_n^2-x_n^2\rvert=2+1/n^2>1$$ for every $$n$$. Thus no $$\delta$$ works for tolerance $$1$$.

</details>

### Hölder continuity

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Hölder continuity)</p>

Fix an exponent $$\alpha>0$$. A map $$f:E\to F$$ is **Hölder continuous with exponent** $$\alpha$$ if

$$
\exists L>0,\ \forall x,y\in E,\qquad
e(f(x),f(y))\le L\,d(x,y)^\alpha.
$$

The constant $$L$$ works for every pair. The exponent controls how quickly the bound on the output distance tends to zero as the input distance tends to zero.

</div>

For $$f(x)=\sqrt{x}$$ on $$[0,1]$$ with the usual distance, write $$a=\sqrt{x}$$ and $$b=\sqrt{y}$$. Since $$a,b\ge0$$, we have $$\lvert a-b\rvert\le a+b$$, and hence

$$
\lvert\sqrt{x}-\sqrt{y}\rvert^2
=\lvert a-b\rvert^2
\le \lvert a-b\rvert(a+b)
=\lvert x-y\rvert.
$$

Taking square roots gives the Hölder bound with $$\alpha=\tfrac12$$ and $$L=1$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-holder-continuity.png' | relative_url }}" alt="The square-root curve stays inside a shaded band whose boundaries are f of one quarter plus or minus the square root of the distance to one quarter." width="1440" height="720">
  <figcaption>For the reference point at one quarter, the allowed vertical deviation grows with the square root of the horizontal distance.</figcaption>
</figure>

### Lipschitz continuity

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Lipschitz continuity)</p>

A map $$f:E\to F$$ is **Lipschitz continuous** if

$$
\exists L>0,\ \forall x,y\in E,\qquad
e(f(x),f(y))\le L\,d(x,y).
$$

Such an $$L$$ is called a **Lipschitz constant**. It bounds the output distance by a fixed multiple of the input distance. A map admitting a Lipschitz constant $$0<L<1$$ is a **contraction**.

</div>

For $$f(x)=\lvert x\rvert$$ on $$\mathbb R$$, the triangle inequality gives $$\lvert x\rvert\le\lvert x-y\rvert+\lvert y\rvert$$ and $$\lvert y\rvert\le\lvert x-y\rvert+\lvert x\rvert$$. These two bounds give $$\bigl\lvert\,\lvert x\rvert-\lvert y\rvert\,\bigr\rvert\le\lvert x-y\rvert$$, so $$L=1$$ works.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-lipschitz-continuity.png' | relative_url }}" alt="The absolute-value graph lies within a shaded band around a reference point. The boundary above and below the reference value widens linearly with distance from the reference input." width="1440" height="720">
  <figcaption>For a fixed reference point, the Lipschitz bound with constant one gives a band with straight boundaries. The absolute-value graph stays inside it, including across the corner at zero.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Lipschitz and Hölder continuity imply uniform continuity)</p>

Lipschitz continuity is equivalent to Hölder continuity with exponent $$1$$. Hölder continuity with any exponent $$\alpha>0$$ implies uniform continuity. In particular, every Lipschitz map is uniformly continuous.

$$
\begin{aligned}
\text{Lipschitz} &\ \Longleftrightarrow\ \text{Hölder with exponent }1,\\
\text{Hölder with exponent }\alpha>0
&\ \Longrightarrow\ \text{uniformly continuous}.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Substituting $$\alpha=1$$ in the Hölder inequality gives exactly the Lipschitz inequality. A constant $$L$$ that works for either condition therefore works for the other.
2. Suppose $$f$$ is Hölder continuous with exponent $$\alpha>0$$ and constant $$L>0$$. Given $$\varepsilon>0$$, choose $$\delta=(\varepsilon/L)^{1/\alpha}>0$$. If $$d(x,y)<\delta$$, then

   $$
   e(f(x),f(y))
   \le Ld(x,y)^\alpha
   < L\delta^\alpha
   =\varepsilon.
   $$

   The same $$\delta$$ works for every pair $$x,y\in E$$. This is uniform continuity. For a Lipschitz map, the choice reduces to $$\delta=\varepsilon/L$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Lower Hölder exponents on bounded domains)</p>

If $$E$$ is bounded and $$f:E\to F$$ is Hölder continuous with exponent $$\alpha>0$$, then it is Hölder continuous with every exponent $$\beta$$ satisfying $$0<\beta\le\alpha$$. In particular, on a bounded domain a Lipschitz map is Hölder continuous with every exponent in $$(0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Choose a finite $$D\ge1$$ with $$d(x,y)\le D$$ for every $$x,y\in E$$. If $$\beta=\alpha$$, the original bound applies. If $$0<\beta<\alpha$$, then for all $$x,y\in E$$,

$$
e(f(x),f(y))
\le Ld(x,y)^\alpha
= Ld(x,y)^\beta d(x,y)^{\alpha-\beta}
\le LD^{\alpha-\beta}d(x,y)^\beta.
$$

This gives a constant for the exponent $$\beta$$. Taking $$\alpha=1$$ yields the Lipschitz case.

On the unbounded domain $$\mathbb R$$, the identity $$f(x)=x$$ is Lipschitz with constant $$1$$. If it were Hölder continuous for any fixed $$0<\beta<1$$, taking $$x=t>0$$ and $$y=0$$ would give $$t\le L t^\beta$$, or $$t^{1-\beta}\le L$$. The left side is unbounded as $$t\to\infty$$, so such an $$L$$ cannot exist.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Strictness of the continuity implications)</p>

There are Hölder continuous maps that fail to be Lipschitz, and uniformly continuous maps that fail to be Hölder continuous for every exponent $$\alpha>0$$. Both examples can be chosen on $$[0,1]$$ with the usual distance.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The function $$f(x)=\sqrt{x}$$ is Hölder continuous with exponent $$\tfrac12$$ by the estimate above. For $$x>0$$,

   $$
   \frac{\lvert f(x)-f(0)\rvert}{\lvert x-0\rvert}
   =\frac{1}{\sqrt{x}}\longrightarrow\infty
   \qquad\text{as }x\downarrow0.
   $$

   A Lipschitz constant would bound this ratio for all $$x>0$$, so $$f$$ fails the Lipschitz condition.
2. Define $$g(0)=0$$ and $$g(x)=1/(1-\log x)$$ for $$0<x\le1$$. The function is nonnegative and increasing, and $$g(x)\to0$$ as $$x\downarrow0$$. To prove uniform continuity directly, fix $$\varepsilon>0$$. Choose $$0<\eta<1/2$$ with $$g(2\eta)<\varepsilon$$, and set $$\delta=\min\{\eta,\eta\varepsilon\}$$. Suppose $$\lvert x-y\rvert<\delta$$.

   - If $$\min\{x,y\}<\eta$$, then $$\max\{x,y\}<2\eta$$. Both function values lie between $$0$$ and $$g(2\eta)$$, so their difference in absolute value is less than $$\varepsilon$$.
   - If $$\min\{x,y\}\ge\eta$$, then along the interval between the points we have

     $$
     0<g'(t)=\frac{1}{t(1-\log t)^2}\le\frac{1}{\eta}.
     $$

     If the points are distinct, the mean-value theorem gives $$\lvert g(x)-g(y)\rvert\le\lvert x-y\rvert/\eta<\varepsilon$$. If the points coincide, the difference is zero.

   Thus one $$\delta$$ works for all $$x,y\in[0,1]$$. To test a Hölder bound, fix any $$\alpha>0$$ and take $$x_n=\exp(-n)$$ and $$y=0$$. Then

   $$
   \frac{\lvert g(x_n)-g(0)\rvert}{\lvert x_n-0\rvert^\alpha}
   =\frac{\exp(\alpha n)}{1+n}\longrightarrow\infty.
   $$

   For example, $$\exp(\alpha n)\ge(\alpha n)^2/2$$ gives a lower bound that diverges. Therefore no finite constant works for this exponent. Since $$\alpha>0$$ was arbitrary, $$g$$ fails every positive-exponent Hölder condition, including Lipschitz continuity.

</details>

### Isometries

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Isometry)</p>

Let $$(E,d)$$ and $$(F,e)$$ be metric spaces. A map $$f:E\to F$$ is an **isometry** if it preserves the distance between every pair of points.

$$
\forall x,y\in E,\qquad e(f(x),f(y))=d(x,y).
$$

Two metric spaces are **isometric** if there is a surjective isometry between them.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Isometries and continuity)</p>

1. Every isometry is injective and Lipschitz with constant $$1$$. It is therefore Hölder with exponent $$1$$ and uniformly continuous, with the choice $$\delta=\varepsilon$$. If $$E$$ is bounded, it is Hölder with every exponent $$0<\alpha\le1$$.
2. An isometry has an inverse defined on its image $$f(E)$$. With the restricted metric on $$f(E)$$, that inverse is also an isometry. In particular, a surjective isometry is a homeomorphism, a continuous bijection with a continuous inverse.
3. For an injective map $$f:E\to F$$, it is enough that both $$f$$ and $$f^{-1}:f(E)\to E$$ satisfy the Lipschitz inequality with constant $$1$$. Together those two bounds imply that $$f$$ is an isometry.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$f(x)=f(y)$$, then $$d(x,y)=e(f(x),f(y))=0$$, so $$x=y$$. The equality of distances gives $$e(f(x),f(y))\le 1\cdot d(x,y)$$, which is both the Lipschitz bound with constant $$1$$ and the Hölder bound with exponent $$1$$. For every $$\varepsilon>0$$, taking $$\delta=\varepsilon$$ gives $$e(f(x),f(y))=d(x,y)<\varepsilon$$ whenever $$d(x,y)<\delta$$. The result on lower Hölder exponents applies when $$E$$ is bounded.
2. By injectivity, each $$u\in f(E)$$ comes from exactly one $$x\in E$$. For $$u=f(x)$$ and $$v=f(y)$$,

   $$
   d(f^{-1}(u),f^{-1}(v))=d(x,y)=e(u,v).
   $$

   The inverse therefore preserves distances and is uniformly continuous by part 1. If $$f$$ is surjective, then $$f(E)=F$$, and the continuous maps $$f$$ and $$f^{-1}$$ give the claimed homeomorphism.
3. If $$f$$ and its inverse on the image satisfy the two Lipschitz bounds, then for all $$x,y\in E$$,

   $$
   d(x,y)=d(f^{-1}(f(x)),f^{-1}(f(y)))
   \le e(f(x),f(y))
   \le d(x,y).
   $$

   The lower and upper bounds agree, so $$e(f(x),f(y))=d(x,y)$$.

</details>

The map $$f(x)=x/2$$ on $$\mathbb R$$ illustrates why the inverse bound matters. It is injective and Lipschitz with constant $$1/2$$, so it is also Hölder with exponent $$1$$ and uniformly continuous. For distinct $$x,y$$ it satisfies $$\lvert f(x)-f(y)\rvert=\tfrac12\lvert x-y\rvert<\lvert x-y\rvert$$. It changes distances and hence fails the isometry condition.

Being isometric is an equivalence relation on metric spaces. The identity is a surjective isometry, and the inverse of a surjective isometry is a surjective isometry by part 2. For surjective isometries $$f:(E,d)\to(F,e)$$ and $$g:(F,e)\to(G,\rho)$$, their composition is surjective and satisfies $$\rho(g(f(x)),g(f(y)))=e(f(x),f(y))=d(x,y)$$ for every $$x,y\in E$$.

<!-- ### Banach's fixed-point theorem

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Banach fixed-point theorem)</p>

Let $$(E,d)$$ be complete and let $$f:E\to E$$ be a contraction with constant $$q\in(0,1)$$. There is exactly one $$x^*\in E$$ with $$f(x^*)=x^*$$. Starting from any $$x_0\in E$$, the recursion $$x_{n+1}=f(x_n)$$ converges to $$x^*$$ and satisfies

$$
d(x_n,x^*)\le \frac{q^n}{1-q}\,d(x_1,x_0).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For $$n=0$$ the estimate $$d(x_{n+1},x_n)\le q^n d(x_1,x_0)$$ is equality. If it holds for $$n$$, the contraction bound gives $$d(x_{n+2},x_{n+1})\le qd(x_{n+1},x_n)\le q^{n+1}d(x_1,x_0)$$. Induction proves the estimate for every $$n\ge0$$.
2. For $$m>n$$, repeated application of the triangle inequality and then the estimate give

   $$
   d(x_m,x_n)\le\sum_{j=n}^{m-1}d(x_{j+1},x_j)
   \le d(x_1,x_0)\sum_{j=n}^{m-1}q^j
   \le \frac{q^n}{1-q}d(x_1,x_0).
   $$

   As $$n\to\infty$$ the upper bound tends to zero. By symmetry the same reasoning applies when $$m<n$$ with their roles reversed. Thus $$(x_n)$$ is Cauchy, and completeness gives a limit $$x^*\in E$$.
3. Since the contraction is continuous, $$x_{n+1}=f(x_n)\to f(x^*)$$. Also $$x_{n+1}\to x^*$$ because it is a tail of the convergent sequence. Uniqueness of limits gives $$f(x^*)=x^*$$.
4. If $$y^*=f(y^*)$$, then $$d(x^*,y^*)=d(f(x^*),f(y^*))\le qd(x^*,y^*)$$. As $$1-q>0$$, this forces $$d(x^*,y^*)=0$$ and hence $$x^*=y^*$$.
5. For fixed $$n$$, the reverse triangle inequality gives $$\lvert d(x_m,x_n)-d(x^*,x_n)\rvert\le d(x_m,x^*)\to0$$. Taking $$m\to\infty$$ in step 2 proves the error bound.

</details> -->

## Boundedness and compactness

Throughout this section, $$A\subseteq E$$ where $$(E,d)$$ is a metric space.

### Diameter and boundedness

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Diameter)</p>

The **diameter** measures the largest possible distance between pairs of points in a set, using the supremum even when no pair attains it. For $$A\ne\varnothing$$,

$$
\operatorname{diam}(A)=\sup\{d(x,y)\mid x,y\in A\}\in[0,\infty].
$$

Set $$\operatorname{diam}(\varnothing)=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Bounded set)</p>

A set $$A$$ is **bounded** if all pairwise distances in $$A$$ have a common finite upper bound.

$$
A\text{ is bounded}
\quad\Longleftrightarrow\quad
\exists M\in[0,\infty),\ \forall x,y\in A,\ d(x,y)\le M
\quad\Longleftrightarrow\quad
\operatorname{diam}(A)<\infty.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Diameter and containment in a ball)</p>

1. If $$A\subseteq B\subseteq E$$, then $$\operatorname{diam}(A)\le\operatorname{diam}(B)$$.
2. A set is bounded exactly when it is contained in one ball of finite radius.

   $$
   A\text{ is bounded}
   \quad\Longleftrightarrow\quad
   \exists a\in E,\ \exists r>0,\ A\subseteq B(a,r).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For nonempty $$A$$, every distance $$d(x,y)$$ with $$x,y\in A$$ is also a distance between points of $$B$$. Taking suprema gives the inequality. It holds for $$A=\varnothing$$ because its diameter is zero.
2. Suppose $$A$$ is nonempty and bounded, with diameter $$D<\infty$$. Choose $$a\in A$$. For each $$x\in A$$, $$d(a,x)\le D<D+1$$, so $$A\subseteq B(a,D+1)$$. If $$A=\varnothing$$, any ball in $$E$$ contains it. Conversely, if $$A\subseteq B(a,r)$$, then for all $$x,y\in A$$,

   $$
   d(x,y)\le d(x,a)+d(a,y)<2r.
   $$

   Thus $$2r$$ is a finite upper bound on the pairwise distances in $$A$$.

</details>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-boundedness.png' | relative_url }}" alt="A green set A lies entirely inside a blue open ball centered at a. An arrow marks the radius r, so the diameter of A is at most twice r." width="1440" height="720">
  <figcaption>One ball of finite radius contains the entire set. The triangle inequality through the center bounds every pairwise distance by twice the radius.</figcaption>
</figure>

### Covers and total boundedness

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cover and subcover)</p>

A family $$(U_i)_{i\in I}$$ of subsets of $$E$$ is a **cover** of $$A$$ if

$$
A\subseteq\bigcup_{i\in I} U_i.
$$

It is an **open cover** if every $$U_i$$ is open. A **subcover** is a subfamily $$(U_i)_{i\in J}$$, with $$J\subseteq I$$, that still covers $$A$$. The subcover is finite if $$J$$ is finite.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Totally bounded set)</p>

A set $$A$$ is **totally bounded** if it can be covered by finitely many open balls of any prescribed positive radius.

$$
\forall r>0,\ \exists m\in\mathbb N,\ \exists c_1,\ldots,c_m\in E,\qquad
A\subseteq\bigcup_{i=1}^{m}B(c_i,r).
$$

The centers and the number of balls may depend on $$r$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Total boundedness implies boundedness)</p>

For every $$A\subseteq E$$,

$$
A\text{ is totally bounded}\quad\Longrightarrow\quad
\operatorname{diam}(A)<\infty.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The empty set has diameter zero. For nonempty $$A$$, apply total boundedness at radius $$1$$ and choose a finite cover by balls with centers $$c_1,\ldots,c_m$$. Let $$M=\max_{1\le i,j\le m}d(c_i,c_j)$$, which is finite because the list of centers is finite.

Given $$x,y\in A$$, choose $$i,j$$ with $$x\in B(c_i,1)$$ and $$y\in B(c_j,1)$$. Applying the triangle inequality twice gives

$$
d(x,y)\le d(x,c_i)+d(c_i,c_j)+d(c_j,y)<2+M.
$$

Taking the supremum gives $$\operatorname{diam}(A)\le 2+M<\infty$$.

</details>

### Compactness and sequential compactness

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Compact set)</p>

A set $$A$$ is **compact** if every open cover of $$A$$ has a finite subcover. In symbols, for every family $$(U_i)_{i\in I}$$ of open subsets of $$E$$,

$$
A\subseteq\bigcup_{i\in I}U_i
\quad\Longrightarrow\quad
\exists\, J\subseteq I\ \text{finite such that }\
A\subseteq\bigcup_{j\in J}U_j.
$$

One may equivalently use open sets in the subspace $$A$$. Intersecting each ambient open set with $$A$$ gives a relatively open set, and every relatively open set has this form. The same indices cover $$A$$ before and after taking those intersections.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-compactness.png' | relative_url }}" alt="Two panels show the same tan ellipse covered by overlapping pale blue open sets. The left panel shows the original cover. The right panel retains five members that still cover the entire ellipse." width="1440" height="594">
  <figcaption>Five sets from the original open cover still cover the entire ellipse. Their dashed outlines mark boundaries excluded from the open sets.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Sequentially compact set)</p>

A set $$A$$ is **sequentially compact** if every sequence in $$A$$ has a subsequence that converges to a point of $$A$$.

$$
\forall (x_n)\in A^{\mathbb N},\
\exists x\in A,\ \exists n_1<n_2<\cdots\text{ in }\mathbb N,\qquad
\lim_{k\to\infty}d(x_{n_k},x)=0.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sequential compactness, completeness, and total boundedness)</p>

For nonempty $$A\subseteq E$$, let $$d_A=d\restriction_{A\times A}$$. Then

$$
A\text{ is sequentially compact}
\quad\Longleftrightarrow\quad
(A,d_A)\text{ is complete and }A\text{ is totally bounded}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **Sequential compactness implies completeness.** Let $$(x_n)$$ be a Cauchy sequence in $$(A,d_A)$$. Sequential compactness supplies a subsequence converging to some $$x\in A$$. Since $$d_A$$ agrees with $$d$$ on $$A\times A$$, this is convergence in the restricted metric. The theorem on Cauchy sequences with a convergent subsequence then gives $$x_n\to x$$ in $$A$$.
2. **Sequential compactness implies total boundedness.** If total boundedness fails, there is an $$r>0$$ for which no finite family of radius-$$r$$ balls covers $$A$$. Choose $$x_1\in A$$. After choosing $$x_1,\ldots,x_n$$, select

   $$
   x_{n+1}\in A\setminus\bigcup_{i=1}^{n}B(x_i,r).
   $$

   Then $$d(x_i,x_j)\ge r$$ for every $$i\ne j$$. The same separation holds in every subsequence, so none is Cauchy at tolerance $$r$$. Every convergent sequence is Cauchy, contradicting sequential compactness.
3. **Completeness and total boundedness imply sequential compactness.** Let $$(x_n)$$ be a sequence in $$A$$ and set $$I_0=\mathbb N$$. For each $$k\ge1$$, cover $$A$$ by finitely many balls of radius $$2^{-k}$$. At least one of them contains terms $$x_n$$ for infinitely many indices $$n\in I_{k-1}$$. Let $$I_k\subseteq I_{k-1}$$ be the infinite set of these indices. Choose $$n_k\in I_k$$ recursively with $$n_k>n_{k-1}$$ for $$k\ge2$$. For $$j,\ell\ge k$$, both $$n_j$$ and $$n_\ell$$ belong to $$I_k$$, so $$x_{n_j}$$ and $$x_{n_\ell}$$ lie in the same radius-$$2^{-k}$$ ball. Their distance is less than $$2^{1-k}$$ by the triangle inequality. Since this bound tends to zero, the subsequence is Cauchy. Completeness of $$(A,d_A)$$ gives a limit in $$A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Compactness and sequential compactness)</p>

For every $$A\subseteq E$$,

$$
A\text{ is compact}\quad\Longleftrightarrow\quad A\text{ is sequentially compact}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The empty set is compact because the empty subfamily covers it, and it is sequentially compact because it has no sequences. Assume $$A\ne\varnothing$$.

1. **Compactness implies sequential compactness.** Let $$(x_n)$$ be a sequence in $$A$$. Suppose every $$a\in A$$ has a ball containing terms of the sequence for only finitely many indices. These balls cover $$A$$, so compactness supplies a finite subcover. A finite union of finite sets of indices is finite, yet the subcover contains $$x_n$$ for every $$n\in\mathbb N$$. This is a contradiction. Thus some $$a\in A$$ has infinitely many indices with $$x_n\in B(a,r)$$ for every $$r>0$$. For each $$k$$ choose $$n_k>n_{k-1}$$, with $$n_0=0$$, such that $$x_{n_k}\in B(a,1/k)$$. The bound $$d(x_{n_k},a)<1/k$$ gives $$x_{n_k}\to a$$.
2. **Sequential compactness implies compactness.** Let $$\mathcal U$$ be an open cover of $$A$$.

   First we show that some $$r>0$$ satisfies

   $$
   \forall a\in A,\ \exists U\in\mathcal U,\qquad A\cap B(a,r)\subseteq U.
   $$

   If no such $$r$$ exists, for each $$n\ge1$$ choose $$a_n\in A$$ such that $$A\cap B(a_n,1/n)$$ is contained in no member of $$\mathcal U$$. Sequential compactness gives a subsequence $$a_{n_k}\to a\in A$$. Choose $$U\in\mathcal U$$ containing $$a$$ and take $$s>0$$ with $$B(a,s)\subseteq U$$. For sufficiently large $$k$$, $$d(a_{n_k},a)<s/2$$ and $$1/n_k<s/2$$. For any $$y\in B(a_{n_k},1/n_k)$$, the triangle inequality gives $$d(a,y)<s$$. Thus $$A\cap B(a_{n_k},1/n_k)\subseteq U$$, contradicting the choice of $$a_{n_k}$$.

   The preceding theorem gives total boundedness of $$A$$. Take a finite cover by balls of radius $$r/2$$, discard balls that miss $$A$$, and choose $$a_i\in A\cap B(c_i,r/2)$$ for each remaining ball. If $$y\in A\cap B(c_i,r/2)$$, then $$d(y,a_i)\le d(y,c_i)+d(c_i,a_i)<r$$. Hence $$A\cap B(c_i,r/2)\subseteq A\cap B(a_i,r)$$. By the property of $$r$$, the latter set is contained in a member of $$\mathcal U$$. Choosing one such member for every remaining ball yields a finite subcover of $$A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Compact sets are complete, closed, and bounded)</p>

For nonempty $$A\subseteq E$$ with the restricted metric $$d_A$$,

$$
A\text{ is compact}
\quad\Longleftrightarrow\quad
(A,d_A)\text{ is complete and }A\text{ is totally bounded}.
$$

Every compact subset of $$E$$ is closed in $$E$$ and bounded.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The preceding theorems identify compactness with sequential compactness, and sequential compactness with completeness and total boundedness. A complete subspace is closed in its ambient metric space by the theorem on complete subspaces. Total boundedness implies boundedness by the diameter estimate above. The empty set is closed and bounded as well.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: A closed, bounded space that fails compactness</summary>

On an infinite set $$E$$ with the discrete metric (distance $$1$$ between distinct elements and $$0$$ otherwise), the entire space is closed and has diameter $$1$$. Every ball of radius $$1/2$$ is a singleton. Any finite union of these balls contains only finitely many points. Thus $$E$$ fails total boundedness and, by the compactness criterion above, is not compact.

</details>

<!-- ## Hausdorff measure and dimension

Hausdorff measure assigns a size by covering a set with pieces of arbitrarily small diameter. Allow finite and countably infinite covers by nonempty sets. The empty family covers the empty set. For $$s\ge0$$ and $$\delta>0$$, put

$$
\mathcal H^s_\delta(A)
=\inf\left\{\sum_i (\operatorname{diam}U_i)^s:
 A\subseteq\bigcup_i U_i,\quad
 \operatorname{diam}U_i<\delta\text{ for all }i\right\}.
$$

Use $$\inf\varnothing=+\infty$$, and for $$s=0$$ count each nonempty member as having cost $$1$$, including singletons. The **Hausdorff measure** in dimension $$s$$ and the **Hausdorff dimension** are

$$
\mathcal H^s(A)=\lim_{\delta\downarrow0}\mathcal H^s_\delta(A),\qquad
\dim_H A=\inf\{s\ge0:\mathcal H^s(A)=0\}.
$$

Some conventions multiply $$\mathcal H^s$$ by a positive constant depending on $$s$$. This changes numerical values of the measures and preserves the dimension.

<details class="math-proof" markdown="block">
<summary>Proof of the limit and outer measure properties</summary>

If $$0<\delta<\eta$$, every admissible $$\delta$$-cover is also an admissible $$\eta$$-cover. Hence $$\mathcal H^s_\eta(A)\le\mathcal H^s_\delta(A)$$. As $$\delta$$ decreases to zero the values increase, so the limit exists in $$[0,\infty]$$ and equals their supremum over $$\delta>0$$.

The empty cover gives $$\mathcal H^s(\varnothing)=0$$. If $$A\subseteq B$$, each cover of $$B$$ covers $$A$$, so taking infima and then suprema gives $$\mathcal H^s(A)\le\mathcal H^s(B)$$. For countable subadditivity it suffices to consider $$\sum_j\mathcal H^s(A_j)<\infty$$. Fix $$\delta,\varepsilon>0$$. For each $$j\ge1$$, choose a $$\delta$$-cover of $$A_j$$ with cost at most $$\mathcal H^s_\delta(A_j)+\varepsilon 2^{-j}$$. Such covers exist by the definition of the infimum, since $$\mathcal H^s_\delta(A_j)\le\mathcal H^s(A_j)<\infty$$. Their combined family is countable, covers $$\bigcup_j A_j$$, and has cost at most $$\sum_j\mathcal H^s(A_j)+\varepsilon$$. The bound is independent of $$\delta$$. Taking its supremum over $$\delta$$ and letting $$\varepsilon\downarrow0$$ gives countable subadditivity. Together these are the axioms of an outer measure.

There is also additivity for positively separated sets. Suppose $$A,B$$ are nonempty and $$\rho=\inf_{x\in A,y\in B}d(x,y)>0$$. Any cover of $$A\cup B$$ by sets of diameter less than $$\delta<\rho$$ divides into members meeting $$A$$, members meeting $$B$$, and possibly members meeting neither. No member meets both. The first two families cover $$A$$ and $$B$$ separately, so the total cost is at least $$\mathcal H^s_\delta(A)+\mathcal H^s_\delta(B)$$. Taking the infimum and then the limit $$\delta\downarrow0$$ proves the lower bound $$\mathcal H^s(A\cup B)\ge\mathcal H^s(A)+\mathcal H^s(B)$$. Subadditivity supplies the reverse bound.

</details>

<details class="math-proof" markdown="block">
<summary>Proof of the dimension threshold and the counting case</summary>

For $$0\le s<t$$, each admissible cover satisfies

$$
\sum_i(\operatorname{diam}U_i)^t
\le \delta^{t-s}\sum_i(\operatorname{diam}U_i)^s.
$$

This follows for each summand from $$\operatorname{diam}U_i<\delta$$, including diameter-zero members by the stated convention. Taking infima gives $$\mathcal H_\delta^t(A)\le\delta^{t-s}\mathcal H_\delta^s(A)$$. If $$\mathcal H^s(A)<\infty$$, then the right side is bounded by $$\delta^{t-s}\mathcal H^s(A)\to0$$. Consequently $$\mathcal H^t(A)=0$$. If $$t>\dim_H A$$, there is an $$s<t$$ with $$\mathcal H^s(A)=0$$ by the definition of the infimum, so $$\mathcal H^t(A)=0$$. If $$s<\dim_H A$$ and $$\mathcal H^s(A)<\infty$$, choose $$t$$ strictly between $$s$$ and $$\dim_H A$$. The estimate gives $$\mathcal H^t(A)=0$$, contradicting $$t<\dim_H A$$. Hence $$\mathcal H^s(A)=+\infty$$ below the threshold.

For $$s=0$$ and any $$m$$ distinct points of $$A$$, choose $$\delta>0$$ at most the smallest positive distance between them, or any $$\delta>0$$ if $$m=1$$. Each cover member can contain at most one of the chosen points, so its cover must have at least $$m$$ members and the cost is at least $$m$$. For finite $$A$$, a cover by its singletons gives cost exactly $$\lvert A\rvert$$, and the lower bound gives $$\mathcal H^0(A)=\lvert A\rvert$$. For infinite $$A$$, the lower bound holds for every finite $$m$$, giving $$+\infty$$. In particular, a single point has dimension zero because its singleton cover has zero cost for every $$s>0$$.

</details>

<details class="math-proof" markdown="block">
<summary>Why closed sets are measurable for this outer measure</summary>

Write $$\mu=\mathcal H^s$$. By the Carathéodory criterion, a set $$F$$ is measurable if $$\mu(A)=\mu(A\cap F)+\mu(A\setminus F)$$ for every $$A\subseteq E$$. We verify this for every closed $$F$$. The cases $$F=\varnothing$$ and $$F=E$$ follow immediately, and we may assume $$\mu(A)<\infty$$ because subadditivity forces the right side to be infinite whenever $$\mu(A)=\infty$$.

Define $$h(x)=\inf_{z\in F}d(x,z)$$. For each $$z\in F$$, $$d(x,z)\le d(x,y)+d(y,z)$$, so taking the infimum gives $$h(x)\le d(x,y)+h(y)$$. Interchanging $$x,y$$ yields $$\lvert h(x)-h(y)\rvert\le d(x,y)$$. The value of $$h$$ is zero on $$F$$. At any point outside the closed set $$F$$ there is a ball of radius $$r>0$$ disjoint from $$F$$, giving $$h(x)\ge r>0$$.

Let $$A_n=A\cap\{h\ge1/n\}$$ and $$S_n=A\cap\{1/(n+1)\le h<1/n\}$$ for $$n\ge1$$. Since $$A_n$$ is separated from $$A\cap F$$ by distance at least $$1/n$$, monotonicity and additivity for positively separated sets give $$\mu(A)\ge\mu(A\cap F)+\mu(A_n)$$. If $$m\ge n+2$$, the $$h$$-values on $$S_n$$ and $$S_m$$ differ by at least $$1/(n+1)-1/(n+2)>0$$, so these sets are positively separated. Each finite collection of the even-indexed shells has total measure at most $$\mu(A)$$ by repeated separated additivity and monotonicity. The same bound holds for the odd-indexed shells. Therefore $$\sum_n\mu(S_n)\le2\mu(A)<\infty$$.

Now $$A\setminus F=A_n\cup\bigcup_{j\ge n}S_j$$. Subadditivity gives $$\mu(A\setminus F)\le\mu(A_n)+\sum_{j\ge n}\mu(S_j)$$. The tail tends to zero, while $$A_n\subseteq A\setminus F$$ gives the reverse bound $$\mu(A_n)\le\mu(A\setminus F)$$. Thus $$\mu(A_n)\to\mu(A\setminus F)$$. Passing to the limit in $$\mu(A)\ge\mu(A\cap F)+\mu(A_n)$$ proves the lower bound in the criterion. Subadditivity proves the upper bound. By the Carathéodory outer measure theorem, the measurable sets form a sigma-algebra and the restriction of $$\mu$$ to them is a measure. Since this sigma-algebra contains every closed set and hence every open set, it contains the Borel sigma-algebra.

</details> -->

<!-- ## Examples and constructions

### Scaling, adding, and truncating metrics

<details class="math-proof" markdown="block">
<summary>Proof that these operations give metrics</summary>

Let $$d,e$$ be metrics on $$E$$ and $$c>0$$. The function $$cd$$ is nonnegative and symmetric, and $$cd(x,y)=0$$ exactly when $$d(x,y)=0$$. Multiplying the triangle inequality for $$d$$ by $$c$$ proves it for $$cd$$. The topology is the same because $$B_{cd}(x,r)=B_d(x,r/c)$$.

The sum $$d+e$$ is nonnegative and symmetric. Its value is zero exactly when both nonnegative summands are zero, which is equivalent to $$x=y$$. Adding the two triangle inequalities gives

$$
(d+e)(x,z)\le(d+e)(x,y)+(d+e)(y,z).
$$

The truncated distance $$\rho(x,y)=\min\{1,d(x,y)\}$$ preserves nonnegativity, symmetry, and the zero set of $$d$$. For $$a,b\ge0$$ the inequality $$\min(1,a+b)\le\min(1,a)+\min(1,b)$$ holds. If either $$a$$ or $$b$$ is at least $$1$$ then the right side is at least $$1$$, and if both are smaller than $$1$$ then the right side is $$a+b$$. Apply this with $$a=d(x,y)$$ and $$b=d(y,z)$$ after using the triangle inequality for $$d$$ to bound $$\rho(x,z)$$ by $$\min(1,a+b)$$. This proves the triangle inequality for $$\rho$$. For radii $$0<r\le1$$, the balls for $$\rho$$ and $$d$$ agree, so each topology has the same base of small balls.

</details>

### Metrics from norms

A **norm** $$\lVert \cdot\rVert$$ on a vector space assigns a nonnegative real number to each vector, vanishes exactly at zero, satisfies $$\lVert a x\rVert=\lvert a\rvert\lVert x\rVert$$, and obeys $$\lVert x+y\rVert\le\lVert x\rVert+\lVert y\rVert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Norm-induced metrics and the p-norms)</p>

A norm defines a metric by $$d(x,y)=\lVert x-y\rVert$$. On $$\mathbb R^n$$, the following are norms for $$1\le p<\infty$$ and for $$p=\infty$$, respectively.

$$
\lVert x\rVert_p=\left(\sum_{i=1}^{n}\lvert x_i\rvert^p\right)^{1/p},
\qquad
\lVert x\rVert_\infty=\max_{1\le i\le n}\lvert x_i\rvert.
$$

The induced distances are $$d_p(x,y)=\lVert x-y\rVert_p$$. The case $$p=2$$ is Euclidean distance.

</div>

<details class="math-proof" markdown="block">
<summary>Proof, including the finite-p triangle inequality</summary>

The norm is nonnegative, and $$\lVert x-y\rVert=0$$ exactly when $$x-y=0$$. Homogeneity with scalar $$-1$$ gives $$\lVert x-y\rVert=\lVert y-x\rVert$$. Finally, write $$x-z=(x-y)+(y-z)$$ and apply the norm triangle inequality. These are the metric axioms.

For each displayed formula, nonnegativity and homogeneity follow from the absolute values, and the sum or maximum vanishes exactly when every coordinate is zero. For $$p=1$$, sum $$\lvert x_i+y_i\rvert\le\lvert x_i\rvert+\lvert y_i\rvert$$ over $$i$$. For $$p=\infty$$, bound each $$\lvert x_i+y_i\rvert$$ by $$\lVert x\rVert_\infty+\lVert y\rVert_\infty$$ and take the maximum.

For $$1<p<\infty$$, take $$q=p/(p-1)$$, so $$1/p+1/q=1$$. We first establish the finite-sum Hölder inequality. For $$u,v\ge0$$, $$uv\le u^p/p+v^q/q$$. For fixed $$v>0$$, the derivative of $$u^p/p-uv$$ is $$u^{p-1}-v$$, which changes from negative to positive at $$u=v^{1/(p-1)}$$. Substituting that minimizer gives minimum $$-v^q/q$$. For $$v=0$$ the inequality holds by nonnegativity. If $$\lVert a\rVert_p$$ and $$\lVert b\rVert_q$$ are nonzero, apply the scalar inequality to $$u=\lvert a_i\rvert/\lVert a\rVert_p$$ and $$v=\lvert b_i\rvert/\lVert b\rVert_q$$ and sum. The right side sums to $$1/p+1/q=1$$. Multiplying by both denominators gives $$\sum_i \lvert a_i b_i\rvert\le\lVert a\rVert_p\lVert b\rVert_q$$. If either denominator is zero, its vector is zero and the inequality holds with equality.

Write $$z=x+y$$. If $$z=0$$, the triangle inequality holds. Otherwise,

$$
\begin{aligned}
\lVert z\rVert_p^p
&=\sum_i \lvert z_i\rvert\,\lvert z_i\rvert^{p-1}\\
&\le\sum_i (\lvert x_i\rvert+\lvert y_i\rvert)\lvert z_i\rvert^{p-1}\\
&\le(\lVert x\rVert_p+\lVert y\rVert_p)
       \left(\sum_i \lvert z_i\rvert^{(p-1)q}\right)^{1/q}\\
&=(\lVert x\rVert_p+\lVert y\rVert_p)\lVert z\rVert_p^{p-1}.
\end{aligned}
$$

The second inequality applies Hölder separately to $$x$$ and $$y$$. The last equality uses $$(p-1)q=p$$ and $$p/q=p-1$$. Dividing by $$\lVert z\rVert_p^{p-1}>0$$ proves the triangle inequality. This completes the norm verification.

</details>

The bounds $$\lVert x\rVert_\infty\le\lVert x\rVert_p\le n^{1/p}\lVert x\rVert_\infty$$ follow by retaining a largest term in the sum for the lower bound and bounding every term by $$\lVert x\rVert_\infty^p$$ for the upper bound. Since $$n^{1/p}\to1$$, the bounds give $$\lVert x\rVert_p\to\lVert x\rVert_\infty$$ as $$p\to\infty$$. Applying them to differences also shows that all these metrics induce the same topology by the quantitative comparison criterion.

### Bounded functions and the supremum norm

Let $$X\ne\varnothing$$ and let $$\mathcal B(X)$$ be the vector space of bounded real-valued functions on $$X$$, with addition and scalar multiplication defined pointwise. Its supremum metric is

$$
d_\infty(f,g)=\sup_{x\in X}\lvert f(x)-g(x)\rvert.
$$

<details class="math-proof" markdown="block">
<summary>Proof of the metric and its completeness</summary>

Boundedness makes $$\lVert f\rVert_\infty=\sup_x\lvert f(x)\rvert$$ finite. It is nonnegative and equals zero exactly when every $$f(x)$$ is zero. Scalar homogeneity follows by taking the constant $$\lvert a\rvert$$ outside the supremum for $$a\ne0$$, and for $$a=0$$ both sides vanish. The bound $$\lvert f(x)+g(x)\rvert\le\lVert f\rVert_\infty+\lVert g\rVert_\infty$$ for every $$x$$ proves the norm triangle inequality after taking a supremum. Hence the norm induces the displayed metric.

If $$(f_n)$$ is Cauchy for this metric, then at each $$x\in X$$, $$\lvert f_m(x)-f_n(x)\rvert\le d_\infty(f_m,f_n)$$ makes $$(f_n(x))$$ a real Cauchy sequence. Use completeness of $$\mathbb R$$ to define $$f(x)=\lim_n f_n(x)$$. Given $$\varepsilon>0$$ choose $$N$$ with $$d_\infty(f_m,f_n)<\varepsilon/2$$ for all $$m,n\ge N$$. Fix $$n\ge N$$, apply this bound at each $$x$$, and let $$m\to\infty$$. This gives $$\lvert f(x)-f_n(x)\rvert\le\varepsilon/2$$ for all $$x$$. With $$\varepsilon=1$$ and $$n=N$$ it follows that $$\lvert f(x)\rvert\le\lVert f_N\rVert_\infty+1/2$$, so $$f$$ is bounded. For arbitrary $$\varepsilon$$ the same bound gives $$d_\infty(f_n,f)\le\varepsilon/2<\varepsilon$$ for every $$n\ge N$$. Thus the sequence converges in $$\mathcal B(X)$$. The estimate also explains uniform convergence: the same index works for every $$x$$.

</details>

### Finite products

Let $$(E_i,d_i)$$ be metric spaces for $$1\le i\le n$$. On $$E_1\times\cdots\times E_n$$, use a norm $$N$$ on $$\mathbb R^n$$ that is monotone on the nonnegative orthant. This means $$N(a)\le N(b)$$ whenever $$0\le a_i\le b_i$$ for all $$i$$. The $$p$$-norms above satisfy this property by comparison of sums or maxima. Define

$$
D(x,y)=N\bigl(d_1(x_1,y_1),\ldots,d_n(x_n,y_n)\bigr).
$$

<details class="math-proof" markdown="block">
<summary>Proof and why monotonicity is used</summary>

Nonnegativity follows from the norm. A zero norm forces every coordinate distance to be zero, which is equivalent to equality of the product points. Symmetry follows from symmetry in each coordinate. For the triangle inequality let $$a_i=d_i(x_i,y_i)$$, $$b_i=d_i(y_i,z_i)$$, and $$c_i=d_i(x_i,z_i)$$. We have $$0\le c_i\le a_i+b_i$$ for each $$i$$. Monotonicity gives $$N(c)\le N(a+b)$$, and the norm triangle inequality gives $$N(a+b)\le N(a)+N(b)$$. Together these are the required bound.

To see what can go wrong for a general norm, take $$N(a,b)=\lvert a-b\rvert+\tfrac12\lvert b\rvert$$. This is a norm because it is the sum norm of the invertible linear transform $$(a,b)\mapsto(a-b,b/2)$$. On $$\mathbb R\times\mathbb R$$ with the usual coordinate distances, choose $$x=(0,0)$$, $$y=(1,1)$$, and $$z=(2,0)$$. The two legs each give coordinate distances $$(1,1)$$ and hence $$D(x,y)=D(y,z)=1/2$$. The direct distance is $$D(x,z)=N(2,0)=2$$, so the triangle inequality fails.

</details>

For the maximum metric, $$B_D(x,r)=\prod_i B_{d_i}(x_i,r)$$ because the maximum is less than $$r$$ exactly when every coordinate distance is less than $$r$$. Conversely, a product of different coordinate balls centered at $$x_i$$ contains the maximum-metric ball with radius equal to the minimum of their finitely many radii. These facts give the usual finite product topology, whose base consists of products of open sets in the factors.

### Graph distance and the discrete metric

<details class="math-proof" markdown="block">
<summary>Proof for connected undirected graphs</summary>

On the vertices of a connected undirected graph, define $$d(x,y)$$ as the least length of a walk joining $$x$$ and $$y$$, where length is the number of edges. Connectivity supplies at least one finite walk, and a nonempty set of nonnegative integers has a least element. A walk of length zero starts and ends at the same vertex. Thus $$d(x,y)=0$$ exactly when $$x=y$$. Reversing a walk gives a walk of equal length in the opposite direction, so the two minima are equal. For the triangle inequality, concatenate a shortest walk from $$x$$ to $$y$$ and a shortest walk from $$y$$ to $$z$$. It has length $$d(x,y)+d(y,z)$$, so the minimum length from $$x$$ to $$z$$ is no larger.

</details>

<details class="math-proof" markdown="block">
<summary>Proof for the discrete metric and topology</summary>

The **discrete metric** on $$E$$ is $$d(x,y)=0$$ when $$x=y$$ and $$d(x,y)=1$$ otherwise. It is the graph distance of the complete graph, in which each pair of distinct vertices is adjacent. Directly, symmetry and the condition for distance zero follow from equality of points. If $$x=z$$, the triangle inequality holds by nonnegativity. If $$x\ne z$$, at least one of $$x\ne y$$ or $$y\ne z$$ holds, so $$d(x,y)+d(y,z)\ge1=d(x,z)$$.

More generally, suppose a metric satisfies $$d(x,y)\ge c>0$$ for all distinct $$x,y$$. Then $$B(x,c)=\{x\}$$ because the inequality defining an open ball is strict. Each singleton is open, and every subset is a union of singletons and hence open. Its complement is open too, so every subset is also closed. This is the **discrete topology**. In particular, on a countable sample space with the discrete metric every subset is Borel measurable because the Borel sigma-algebra contains every open set. -->

<!-- </details> -->

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
