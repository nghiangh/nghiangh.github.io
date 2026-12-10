---
title: Foundation - Normed Space
slug: normed-space
topics: [probability]
order: 70
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Generallyl, in [Metric Space]({{ '/writing/metric-space/' | relative_url }}), a metric measure distance between two points. However, we also consider a way of assigning a number to each element in a space to quantify it. A norm formalizes that idea. In the space of functions, the [Lebesgue integral]({{ '/writing/lebesgue-integral/' | relative_url }}) was proposed to measure the size of a function, which is the important concept for constructing the definition of **expectation** and **moments** of random variables.

## Norms

### Normed vector spaces

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Norm and normed space)</p>

Let $$V$$ be a vector space over $$\mathbb K=\mathbb R$$ or $$\mathbb C$$. A **norm** is a map $$\lVert\cdot\rVert:V\to[0,\infty)$$ satisfying, for all $$x,y\in V$$ and $$a\in\mathbb K$$,

1. **Definiteness.** $$\lVert x\rVert=0\iff x=0$$.
2. **Absolute homogeneity.** $$\lVert ax\rVert=\lvert a\rvert\,\lVert x\rVert$$.
3. **Triangle inequality.** $$\lVert x+y\rVert\le\lVert x\rVert+\lVert y\rVert$$.

The pair $$(V,\lVert\cdot\rVert)$$ is a **normed space**.

</div>

On $$\mathbb K^n$$, with $$n\ge1$$, two basic examples are

$$
\lVert x\rVert_1=\sum_{i=1}^n\lvert x_i\rvert,\qquad
\lVert x\rVert_\infty=\max_{1\le i\le n}\lvert x_i\rvert.
$$

Both vanish exactly when all coordinates vanish, and both scale by $$\lvert a\rvert$$ when every coordinate is multiplied by $$a$$. For the triangle inequality, sum the coordinate bounds $$\lvert x_i+y_i\rvert\le\lvert x_i\rvert+\lvert y_i\rvert$$ to obtain the first bound. For the second, each $$\lvert x_i+y_i\rvert$$ is at most $$\lVert x\rVert_\infty+\lVert y\rVert_\infty$$, so the maximum obeys the same bound.

<!-- ### Norm-induced metrics -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Metric induced by a norm)</p>

If $$\lVert\cdot\rVert$$ is a norm on $$V$$, then $$d(x,y)=\lVert x-y\rVert$$ is a metric on $$V$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The distance is nonnegative and vanishes exactly when $$x=y$$. Homogeneity for $$-1$$ gives $$\lVert y-x\rVert=\lVert x-y\rVert$$, which proves symmetry. Since $$x-z=(x-y)+(y-z)$$, the norm triangle inequality gives $$d(x,z)\le d(x,y)+d(y,z)$$.

</details>

<!-- ### Metric-induced norms -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Characterization of metric-induced norms)</p>

Let $$d$$ be a metric on a real or complex vector space $$V$$ and set $$N(x)=d(x,0)$$. Then $$N$$ is a norm and $$d(x,y)=N(x-y)$$ for every $$x,y\in V$$ if and only if $$d$$ satisfies both properties below.

- **Translation invariance.** For every $$x,y,z\in V$$, $$d(x+z,y+z)=d(x,y)$$.
- **Absolute homogeneity.** For every $$x,y\in V$$ and $$a\in\mathbb K$$, $$d(ax,ay)=\lvert a\rvert\,d(x,y)$$.

When both properties hold, $$N$$ is the unique norm that induces $$d$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$N$$ is a norm and $$d(x,y)=N(x-y)$$. Since $$(x+z)-(y+z)=x-y$$, translating both arguments preserves the distance. Since $$ax-ay=a(x-y)$$, homogeneity of $$N$$ gives $$d(ax,ay)=\lvert a\rvert d(x,y)$$.
2. Conversely, assume both metric properties. Metric definiteness gives $$N(x)=0\iff x=0$$, and absolute homogeneity of $$d$$ gives $$N(ax)=d(ax,a0)=\lvert a\rvert N(x)$$. By the metric triangle inequality and translation by $$-y$$,

   $$
   N(x+y)=d(x+y,0)\le d(x+y,y)+d(y,0)=N(x)+N(y).
   $$

3. Translation by $$-y$$ gives $$d(x,y)=d(x-y,0)=N(x-y)$$. Any norm inducing $$d$$ must have value $$d(x,0)$$ at $$x$$, which proves uniqueness.

</details>

<!-- **Translation invariance alone.** On $$\mathbb R$$, the truncated distance $$d(x,y)=\min\{1,\lvert x-y\rvert\}$$ is translation invariant. It is a metric because truncation preserves the zero set and symmetry, and $$\min(1,s+t)\le\min(1,s)+\min(1,t)$$ for $$s,t\ge0$$. The candidate $$N(x)=d(x,0)$$ fails absolute homogeneity because $$N(2)=1$$ and $$2N(1)=2$$. Balls of radius at most $$1$$ agree with the usual balls, so this metric still gives the usual topology on $$\mathbb R$$.

**Absolute homogeneity alone.** On $$\mathbb R$$, set

$$
d(x,y)=\lvert x-y\rvert+\bigl\lvert\lvert x\rvert-\lvert y\rvert\bigr\rvert.
$$

Both summands are nonnegative, symmetric, and satisfy the triangle inequality by the real absolute value inequality. The first vanishes only for $$x=y$$, so the sum is a metric. Both summands scale by $$\lvert a\rvert$$ under $$(x,y)\mapsto(ax,ay)$$. Yet $$d(-1,1)=2$$ and $$d(0,2)=4$$, so translation by $$1$$ changes the distance. Here $$N(x)=d(x,0)=2\lvert x\rvert$$ is itself a norm, but $$N((-1)-1)=4$$ while $$d(-1,1)=2$$. Recovering all pairwise distances this way requires translation invariance as well. -->

### Isometric embeddings into normed spaces

An arbitrary metric space can be realized as a metric subspace of a normed space. For example, the two-point space with distance $$1$$ embeds into $$\mathbb R$$ as $$\{0,1\}$$. This image is a metric subspace, and doubling $$1$$ takes it outside the image. In fact, a set with exactly two points cannot carry a real or complex vector space structure because the scalar multiples of any nonzero vector over either field are infinitely many distinct vectors.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Kuratowski embedding)</p>

Every nonempty metric space $$(X,d)$$ admits an isometric embedding $$J:X\to\ell^\infty(X)$$, where $$\ell^\infty(X)$$ is the real vector space of bounded functions on $$X$$ with $$\lVert f\rVert_\infty=\sup_{z\in X}\lvert f(z)\rvert$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Bounded functions are closed under pointwise linear combinations. Their supremum norm is zero exactly for the zero function, scales by the absolute value of the scalar, and satisfies the triangle inequality by taking the supremum of the pointwise bound $$\lvert f(z)+g(z)\rvert\le\lVert f\rVert_\infty+\lVert g\rVert_\infty$$.
2. Fix a base point $$o\in X$$ and set $$J(x)(z)=d(x,z)-d(o,z)$$. The two triangle inequalities $$d(x,z)\le d(x,o)+d(o,z)$$ and $$d(o,z)\le d(o,x)+d(x,z)$$ give $$\lvert J(x)(z)\rvert\le d(x,o)$$ for every $$z$$. Hence each $$J(x)$$ belongs to $$\ell^\infty(X)$$, even if $$X$$ is unbounded.
3. For $$x,y\in X$$, the base-point term cancels in $$J(x)(z)-J(y)(z)$$. The same triangle inequality argument gives $$\lvert d(x,z)-d(y,z)\rvert\le d(x,y)$$ for all $$z$$. At $$z=y$$, this absolute difference equals $$d(x,y)$$. Taking the supremum therefore gives $$\lVert J(x)-J(y)\rVert_\infty=d(x,y)$$. In particular, distinct points have distinct images.

</details>

### Reverse triangle inequality

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Reverse triangle inequality)</p>

For every $$x,y\in V$$,

$$
\bigl\lvert\lVert x\rVert-\lVert y\rVert\bigr\rvert
\le \lVert x-y\rVert.
$$

In particular, $$x\mapsto\lVert x\rVert$$ is $$1$$-Lipschitz for the induced metric.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Write $$x=(x-y)+y$$ and apply the triangle inequality to obtain $$\lVert x\rVert-\lVert y\rVert\le\lVert x-y\rVert$$. Exchanging $$x$$ and $$y$$ gives $$\lVert y\rVert-\lVert x\rVert\le\lVert y-x\rVert=\lVert x-y\rVert$$. Together the two bounds give the claimed inequality.

</details>

By the induced metric, $$x_n\to x$$ exactly when $$\lVert x_n-x\rVert\to0$$. A sequence is Cauchy exactly when for every $$\varepsilon>0$$ there exists $$N$$ such that $$\lVert x_n-x_m\rVert<\varepsilon$$ for all $$n,m\ge N$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Banach space)</p>

A **Banach space** is a normed space in which every Cauchy sequence for the norm converges in that norm to a vector in the space.

</div>

## Equivalence of norms

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Equivalent norms)</p>

Two norms $$N_1,N_2$$ on the same vector space are **equivalent** if there are constants $$c,C>0$$ such that

$$
cN_1(x)\le N_2(x)\le CN_1(x)
\qquad\text{for every }x\in V.
$$

The constants are independent of $$x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Equivalence and the induced topology)</p>

Two norms are equivalent if and only if they induce the same topology. Equivalent norms have the same convergent sequences with the same limits, the same Cauchy sequences, and the same bounded sets. In particular, completeness is preserved.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$cN_1\le N_2\le CN_1$$, apply both bounds to $$x-y$$. For any center $$x$$ and radius $$r>0$$, $$B_1(x,r/C)\subseteq B_2(x,r)$$ and $$B_2(x,cr)\subseteq B_1(x,r)$$. Thus a ball for either norm contains a ball for the other about the same center, so their open sets coincide.
2. Apply the same bounds to $$x_n-x$$ for convergence and to $$x_n-x_m$$ for the Cauchy condition. Applying them to distances from the origin also shows that bounded sets coincide. These statements imply that either both norms are complete or neither is.
3. Conversely, suppose the topologies coincide. The $$N_2$$-unit ball about zero contains an $$N_1$$-ball of some radius $$\delta>0$$. For $$x\ne0$$, the vector $$u=\delta x/(2N_1(x))$$ has $$N_1(u)=\delta/2<\delta$$, hence $$N_2(u)<1$$. By homogeneity, $$N_2(x)\le (2/\delta)N_1(x)$$. Exchanging the norms gives $$N_1(x)\le C' N_2(x)$$ for some $$C'>0$$. Together these bounds yield equivalence, and they also hold at $$x=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Equivalence of all norms in finite dimension)</p>

On a finite-dimensional real or complex vector space, every pair of norms is equivalent.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$V=\{0\}$$, the comparison holds with both constants equal to $$1$$. Otherwise choose a basis $$e_1,\ldots,e_n$$. Let $$T:\mathbb K^n\to V$$ send $$a=(a_1,\ldots,a_n)$$ to $$\sum_i a_i e_i$$. Fix any norm $$N$$ on $$V$$ and put $$M=\sum_iN(e_i)>0$$. The triangle inequality and homogeneity give

   $$
   N(Ta)\le\sum_{i=1}^n\lvert a_i\rvert N(e_i)\le M\lVert a\rVert_\infty.
   $$

2. The reverse triangle inequality and step 1 imply

   $$
   \bigl\lvert N(Ta)-N(Tb)\bigr\rvert\le N(T(a-b))\le M\lVert a-b\rVert_\infty.
   $$

   The function $$a\mapsto N(Ta)$$ is continuous for the usual Euclidean topology, since $$\lVert a-b\rVert_\infty$$ is at most the Euclidean length of $$a-b$$.
3. The coordinate sphere $$S=\{a:\lVert a\rVert_\infty=1\}$$ is Euclidean closed because the maximum of finitely many continuous coordinate absolute values is continuous. It is Euclidean bounded because every coordinate has absolute value at most $$1$$. By Heine–Borel, $$S$$ is compact. For complex scalars this uses the identification $$\mathbb C^n\simeq\mathbb R^{2n}$$. On $$S$$, the function $$N(Ta)$$ is strictly positive by injectivity of $$T$$. Its minimum $$m$$ is attained on $$S$$ and is therefore positive.
4. For $$a\ne0$$ apply the lower bound on $$S$$ to $$a/\lVert a\rVert_\infty$$. Homogeneity gives $$N(Ta)\ge m\lVert a\rVert_\infty$$, and the same holds at zero. Thus $$m\lVert a\rVert_\infty\le N(Ta)\le M\lVert a\rVert_\infty$$.
5. Apply step 4 to the two norms with comparison constants $$m_1,M_1$$ and $$m_2,M_2$$. For $$x=Ta$$, eliminating the coordinate norm gives $$\frac{m_2}{M_1}N_1(x)\le N_2(x)\le\frac{M_2}{m_1}N_1(x)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Completeness in finite dimension)</p>

Every finite-dimensional normed space is a Banach space.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$V=\{0\}$$ there is only the constant zero sequence. Otherwise use the coordinates from the proof above. If $$(Ta_k)$$ is Cauchy in $$N$$, the lower bound in step 4 shows that $$(a_k)$$ is Cauchy in the coordinate maximum norm. Each coordinate sequence is Cauchy in $$\mathbb K$$ and hence converges. Because there are finitely many coordinates, their individual errors tend to zero simultaneously, so $$\lVert a_k-a\rVert_\infty\to0$$ for the vector $$a$$ of coordinate limits. The upper bound $$N(Ta_k-Ta)\le M\lVert a_k-a\rVert_\infty$$ gives convergence in $$V$$.

</details>

## Function space

A vector can be viewed as a function on the finite set $$\{1,\ldots,n\}$$. Summing over its coordinates is integration against counting measure. Replacing counting measure by an arbitrary positive measure leads to function norms, and replacing pointwise equality by equality almost everywhere accounts for the sets the integral ignores.

### Pointwise and uniform convergence

Let $$E$$ be a nonempty set, and let $$f_n:E\to\mathbb R$$ for each $$n\ge1$$ and $$f:E\to\mathbb R$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Pointwise convergence)</p>

The sequence $$(f_n)$$ **converges pointwise** to $$f$$ on $$E$$ if the numerical sequence $$(f_n(x))$$ converges to $$f(x)$$ for each fixed $$x\in E$$. In quantifiers,

$$
\forall x\in E,\quad \forall\varepsilon>0,\quad
\exists N=N(x,\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\qquad
\lvert f_n(x)-f(x)\rvert<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Uniform convergence)</p>

The sequence $$(f_n)$$ **converges uniformly** to $$f$$ on $$E$$ if one index works for every point of $$E$$ at a given tolerance. In quantifiers,

$$
\forall\varepsilon>0,\quad
\exists N=N(\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\quad \forall x\in E,\qquad
\lvert f_n(x)-f(x)\rvert<\varepsilon.
$$

</div>

Uniform convergence implies pointwise convergence because the uniform index works at each fixed $$x$$. On the space of bounded functions on $$E$$, uniform convergence is exactly convergence in the **supremum norm** $$\lVert g\rVert_{\mathrm{sup}}=\sup_{x\in E}\lvert g(x)\rvert$$.

$$
f_n\to f\ \text{uniformly on }E
\quad\Longleftrightarrow\quad
\lVert f_n-f\rVert_{\mathrm{sup}}\to0.
$$

Indeed, a supremum error below $$\varepsilon$$ bounds the error at every point. Conversely, applying the uniform definition with tolerance $$\varepsilon/2$$ gives a supremum error at most $$\varepsilon/2<\varepsilon$$ for all sufficiently large $$n$$.

**Example.** On $$[0,1]$$, consider $$f_n(x)=x^n$$. At each fixed $$x<1$$, $$x^n\to0$$, while $$f_n(1)=1$$ for every $$n$$. The pointwise limit is

$$
f(x)=
\begin{cases}
0, & 0\le x<1,\\
1, & x=1.
\end{cases}
$$

For every fixed $$n$$, the error on $$[0,1)$$ is $$x^n$$, which approaches $$1$$ as $$x\uparrow1$$. The error at $$1$$ itself is zero. Hence $$\sup_{x\in[0,1]}\lvert f_n(x)-f(x)\rvert=1$$ for every $$n$$, so convergence is only pointwise. For an example of uniform convergence on the same domain, take $$g_n(x)=x/n$$. Its supremum distance from the zero function is $$1/n\to0$$.

### Properties of pointwise and uniform convergence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Uniqueness and linear combinations)</p>

A pointwise limit is unique, so a uniform limit is also unique. If $$f_n\to f$$ and $$g_n\to g$$ pointwise, then $$af_n+bg_n\to af+bg$$ pointwise for every $$a,b\in\mathbb R$$. If both sequences converge uniformly, the linear combination converges uniformly.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

At each fixed $$x$$, the real sequence $$(f_n(x))$$ has at most one limit. For linear combinations, the triangle inequality gives

$$
\lvert (af_n+bg_n)(x)-(af+bg)(x)\rvert
\le \lvert a\rvert\,\lvert f_n(x)-f(x)\rvert
   +\lvert b\rvert\,\lvert g_n(x)-g(x)\rvert.
$$

For pointwise convergence, the right-hand side tends to zero at each fixed $$x$$. For uniform convergence, each error on the right has a bound independent of $$x$$ that tends to zero. Their weighted sum gives the uniform bound for the left-hand side.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Convergence on a finite domain)</p>

If $$E$$ is finite, then $$f_n\to f$$ pointwise on $$E$$ if and only if $$f_n\to f$$ uniformly on $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Uniform convergence implies pointwise convergence. For the converse, fix $$\varepsilon>0$$. For each $$x\in E$$, pointwise convergence gives an index $$N_x$$ beyond which the error at $$x$$ is below $$\varepsilon$$. The maximum $$N=\max_{x\in E}N_x$$ exists because $$E$$ is finite. For every $$n\ge N$$ and every $$x\in E$$, we have $$n\ge N_x$$, so the error is below $$\varepsilon$$ simultaneously at all points.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniform Cauchy criterion)</p>

A sequence of real-valued functions $$(f_n)$$ converges uniformly to a function on $$E$$ if and only if

$$
\forall\varepsilon>0,\quad
\exists N\in\mathbb N,\quad
\forall m,n\ge N,\quad
\forall x\in E,\qquad
\lvert f_n(x)-f_m(x)\rvert<\varepsilon.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$f_n\to f$$ uniformly, choose $$N$$ so that each error $$\lvert f_n(x)-f(x)\rvert$$ is below $$\varepsilon/2$$ for every $$n\ge N$$ and $$x\in E$$. The triangle inequality then bounds $$\lvert f_n(x)-f_m(x)\rvert$$ by the sum of the two errors.

Conversely, the criterion makes $$(f_n(x))$$ a Cauchy sequence for each $$x$$. Completeness of $$\mathbb R$$ gives $$f(x)=\lim_{m\to\infty}f_m(x)$$. Choose $$N$$ using the criterion with tolerance $$\varepsilon/2$$. For every $$n\ge N$$ and every $$x\in E$$, taking $$m\to\infty$$ in the bound gives $$\lvert f_n(x)-f(x)\rvert\le\varepsilon/2<\varepsilon$$. This proves uniform convergence.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Continuity of uniform limits)</p>

Let $$(E,d)$$ be a metric space. If every $$f_n$$ is continuous at $$x_0\in E$$ and $$f_n\to f$$ uniformly on $$E$$, then $$f$$ is continuous at $$x_0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Given $$\varepsilon>0$$, fix an index $$N$$ for which $$\lvert f_N(x)-f(x)\rvert<\varepsilon/3$$ for every $$x\in E$$. Continuity of this fixed function $$f_N$$ gives $$\delta>0$$ such that $$d(x,x_0)<\delta$$ implies $$\lvert f_N(x)-f_N(x_0)\rvert<\varepsilon/3$$. For such $$x$$,

$$
\begin{aligned}
\lvert f(x)-f(x_0)\rvert
&\le \lvert f(x)-f_N(x)\rvert
    +\lvert f_N(x)-f_N(x_0)\rvert
    +\lvert f_N(x_0)-f(x_0)\rvert\\
&<\varepsilon.
\end{aligned}
$$

</details>

The sequence $$f_n(x)=x^n$$ above gives a counterexample for pointwise convergence. Each $$f_n$$ is continuous on $$[0,1]$$, and the pointwise limit is discontinuous at $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Uniform convergence and integration on a finite measure space)</p>

Let $$(E,\mathcal F,\mu)$$ satisfy $$\mu(E)<\infty$$. If every $$f_n$$ is integrable and $$f_n\to f$$ uniformly on $$E$$, then $$f$$ is integrable and

$$
\lim_{n\to\infty}\int_E f_n\,d\mu=\int_E f\,d\mu.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The limit $$f$$ is measurable as a pointwise limit of measurable functions. By uniform convergence, there is an index $$N$$ for which $$\lvert f-f_N\rvert\le1$$ on $$E$$. Therefore $$\lvert f\rvert\le\lvert f_N\rvert+1$$, whose integral is finite because $$f_N$$ is integrable and $$\mu(E)<\infty$$. For every sufficiently large $$n$$,

$$
\left\lvert\int_E f_n\,d\mu-\int_E f\,d\mu\right\rvert
\le \int_E\lvert f_n-f\rvert\,d\mu
\le \mu(E)\sup_{x\in E}\lvert f_n(x)-f(x)\rvert
\longrightarrow 0.
$$

</details>

Pointwise convergence alone allows the error to stay large on a shrinking interval. The [shrinking-interval example]({{ '/writing/lebesgue-integral/#pointwise-convergence-alone-cannot-justify-an-interchange' | relative_url }}) converges pointwise to zero on $$[0,1]$$ and has integral $$1$$ for every $$n$$.

### Almost-everywhere classes and candidate norms

Fix a [measure space]({{ '/writing/measure-space/' | relative_url }}) $$(E,\mathcal F,\mu)$$. We work with real-valued measurable functions here. Write $$f\sim g$$ if $$\mu(\{x:f(x)\ne g(x)\})=0$$. This is an equivalence relation. Reflexivity and symmetry follow from equality, and transitivity follows because $$\{f\ne h\}\subseteq\{f\ne g\}\cup\{g\ne h\}$$. Write $$[f]$$ for the class of $$f$$. If $$f,f'$$ and $$g,g'$$ agree almost everywhere in their respective pairs, then $$af+bg=af'+bg'$$ outside the union of their two exceptional sets. Thus addition and scalar multiplication can be defined using representatives.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Lebesgue function spaces)</p>

For real-valued measurable $$f$$, define

$$
\lVert f\rVert_p=\left(\int_E\lvert f\rvert^p\,d\mu\right)^{1/p},
\quad 1\le p<\infty,
\qquad
\lVert f\rVert_\infty
=\inf\{M\in[0,\infty):\mu(\{\lvert f\rvert>M\})=0\}.
$$

For $$p=\infty$$ this is the **essential supremum of $$\lvert f\rvert$$**, with the infimum of the empty set taken to be $$+\infty$$. For $$1\le p\le\infty$$, define $$L^p(E,\mathcal F,\mu)=\{[f]:\lVert f\rVert_p<\infty\}$$. We use $$\lVert[f]\rVert_p=\lVert f\rVert_p$$ and often write $$f$$ for the class when the meaning is clear.

</div>

Equal representatives almost everywhere give the same integral of $$\lvert f\rvert^p$$ and the same essential bounds. If $$b=\lVert f\rVert_\infty<\infty$$, choose an essential bound below $$b+1/k$$ for each positive integer $$k$$. Outside the union of the exceptional null sets we have $$\lvert f\rvert\le b+1/k$$ for every $$k$$, and therefore $$\lvert f\rvert\le b$$. This justifies using the infimum itself as an almost-everywhere bound.

For example, on $$[0,1]$$ with Lebesgue measure, $$f=\mathbf 1_{\{0\}}$$ has $$\lVert f\rVert_{\mathrm{sup}}=1$$ and $$\lVert f\rVert_p=0$$ for every $$p$$ above. Its class is the zero element of each $$L^p$$. In particular, the supremum norm used for ordinary uniform convergence sees the value at $$0$$, while the essential supremum used for $$L^\infty$$ ignores this null set.

### Young's inequality

The exponents $$p,q\in(1,\infty)$$ are **conjugate** if $$1/p+1/q=1$$. We also take $$1$$ and $$\infty$$ to be conjugate, using $$1/\infty=0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Lemma</span> (Young's inequality for products)</p>

If $$1<p,q<\infty$$ are conjugate and $$a,b\ge0$$, then

$$
ab\le\frac{a^p}{p}+\frac{b^q}{q},
$$

with equality exactly when $$a^p=b^q$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$b=0$$ the statement follows from $$a^p\ge0$$. For $$b>0$$, the derivative of $$u\mapsto u^p/p-ub$$ is $$u^{p-1}-b$$ for $$u>0$$. It is negative before $$u_*=b^{1/(p-1)}$$ and positive after it, so the function attains its minimum on $$[0,\infty)$$ at $$u_*$$. At that point, $$u_*^p=u_*b=b^q$$ and the minimum is $$b^q(1/p-1)=-b^q/q$$. Substituting $$u=a$$ yields the bound, and the unique minimizer gives the equality condition.

</details>

### Hölder and Cauchy–Schwarz

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Hölder's inequality)</p>

For conjugate exponents $$p,q\in[1,\infty]$$, if $$f\in L^p$$ and $$g\in L^q$$, then $$fg$$ is integrable and

$$
\int_E\lvert fg\rvert\,d\mu\le\lVert f\rVert_p\lVert g\rVert_q.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If either norm is zero, its function is zero almost everywhere. For finite exponents this follows from the zero-integral criterion for nonnegative functions applied to the corresponding power. For exponent $$\infty$$ it follows from the almost-everywhere bound by the essential supremum. In either case the product has integral zero.
2. If $$p=1$$ and $$q=\infty$$, use $$\lvert fg\rvert\le\lVert g\rVert_\infty\lvert f\rvert$$ almost everywhere and integrate. The case $$p=\infty$$ and $$q=1$$ follows by exchanging the functions.
3. For finite $$p,q>1$$ and positive norms, apply Young's inequality at each point to $$a=\lvert f\rvert/\lVert f\rVert_p$$ and $$b=\lvert g\rvert/\lVert g\rVert_q$$. Since $$\int_Ea^p\,d\mu=\int_Eb^q\,d\mu=1$$, integrating gives

   $$
   \int_E\frac{\lvert fg\rvert}{\lVert f\rVert_p\lVert g\rVert_q}\,d\mu
   \le\frac1p+\frac1q=1.
   $$

   Multiplying by the two finite positive norms gives the result.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Cauchy–Schwarz inequality)</p>

For $$f,g\in L^2$$,

$$
\left\lvert\int_E fg\,d\mu\right\rvert
\le\int_E\lvert fg\rvert\,d\mu
\le\lVert f\rVert_2\lVert g\rVert_2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The exponents $$p=q=2$$ are conjugate. Hölder gives integrability of $$fg$$ and the second bound. Apply the absolute value inequality for the Lebesgue integral to $$fg$$ to get the first bound.

</details>

### Minkowski and the norm axioms

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Minkowski's inequality)</p>

If $$1\le p\le\infty$$ and $$f,g\in L^p$$, then $$f+g\in L^p$$ and

$$
\lVert f+g\rVert_p\le\lVert f\rVert_p+\lVert g\rVert_p.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For $$p=1$$, integrate $$\lvert f+g\rvert\le\lvert f\rvert+\lvert g\rvert$$. For $$p=\infty$$, bound $$\lvert f+g\rvert$$ almost everywhere by $$\lVert f\rVert_\infty+\lVert g\rVert_\infty$$. Both estimates prove the required finiteness as well as the inequality.
2. For $$1<p<\infty$$, put $$h=f+g$$. Convexity of $$t\mapsto t^p$$ on $$[0,\infty)$$ gives

   $$
   \lvert h\rvert^p
   \le (\lvert f\rvert+\lvert g\rvert)^p
   \le 2^{p-1}(\lvert f\rvert^p+\lvert g\rvert^p).
   $$

   This proves that $$\lVert h\rVert_p$$ is finite before using it in the following estimates. If it is zero the inequality already holds.
3. If $$\lVert h\rVert_p>0$$, let $$q=p/(p-1)$$. Since $$(p-1)q=p$$, the function $$\lvert h\rvert^{p-1}$$ belongs to $$L^q$$ with norm $$\lVert h\rVert_p^{p-1}$$. Use the pointwise triangle inequality and apply Hölder separately to each term to get

   $$
   \begin{aligned}
   \lVert h\rVert_p^p
   &\le\int_E(\lvert f\rvert+\lvert g\rvert)\lvert h\rvert^{p-1}\,d\mu\\
   &\le(\lVert f\rVert_p+\lVert g\rVert_p)\lVert h\rVert_p^{p-1}.
   \end{aligned}
   $$

   Dividing by $$\lVert h\rVert_p^{p-1}$$ proves the result.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (The Lebesgue norms)</p>

For every $$1\le p\le\infty$$, the space $$L^p$$ is a normed vector space under $$\lVert\cdot\rVert_p$$. Its metric is $$d_p([f],[g])=\lVert f-g\rVert_p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For finite $$p$$, factoring $$\lvert a\rvert^p$$ out of the integral proves homogeneity. For $$p=\infty$$ and $$a\ne0$$, the essential bounds of $$af$$ are obtained by multiplying those of $$f$$ by $$\lvert a\rvert$$, so their infima scale by the same factor. For $$a=0$$ the norm vanishes. Thus scalar multiplication preserves $$L^p$$, and Minkowski proves closure under addition and the triangle inequality. As in the proof of Hölder, a zero norm forces $$f=0$$ almost everywhere, which is exactly $$[f]=[0]$$. The metric formula follows from the characterization of norm-induced metrics.

</details>

### Counting measure and coordinate norms

With counting measure on $$\mathbb N$$, a null set must be empty, and $$L^p$$ becomes the sequence space $$\ell^p$$. Its norm is $$(\sum_i\lvert x_i\rvert^p)^{1/p}$$ for finite $$p$$, and $$\sup_i\lvert x_i\rvert$$ for $$p=\infty$$. Counting measure on $$\{1,\ldots,n\}$$ gives the same formulas on finite real vectors, and the supremum becomes a maximum. For complex vectors these formulas also define norms, since the proof of Minkowski uses only the triangle inequality for the modulus and Hölder applied to nonnegative quantities.

For finite $$p$$, keeping a largest term and bounding every term by the largest gives $$\lVert x\rVert_\infty\le\lVert x\rVert_p\le n^{1/p}\lVert x\rVert_\infty$$. This makes the finite-dimensional comparison explicit and shows $$\lim_{p\to\infty}\lVert x\rVert_p=\lVert x\rVert_\infty$$. In particular, $$p=2$$ gives Euclidean length, while $$p=1$$ and $$p=\infty$$ give the sum and maximum norms introduced earlier.

The lower endpoint $$p=1$$ matters. For $$0<p<1$$, the same power formula on two coordinates assigns size $$1$$ to each of $$(1,0)$$ and $$(0,1)$$, but assigns size $$2^{1/p}>2$$ to their sum. Thus the triangle inequality fails in general for this range.

### Seminorms

For $$1\le p\le\infty$$, let $$\mathcal L^p=\{f:E\to\mathbb R:f\text{ is measurable and }\lVert f\rVert_p<\infty\}$$, with equality understood pointwise. On this space, the Lebesgue formula $$f\mapsto\lVert f\rVert_p$$ is a **seminorm**. It is nonnegative and absolutely homogeneous and satisfies the triangle inequality by Minkowski. The distinction concerns definiteness.

$$
\lVert f\rVert_p=0\iff f=0\quad \mu\text{-almost everywhere}.
$$

For example, on $$[0,1]$$ with Lebesgue measure, take $$f=\mathbf 1_{\mathbb Q\cap[0,1]}$$. It takes value $$1$$ at every rational point, yet $$\lVert f\rVert_p=0$$ for every $$1\le p\le\infty$$ because that countable set has measure zero.

Passing to the equivalence classes in $$L^p$$ identifies functions that agree almost everywhere. The induced map $$[f]\mapsto\lVert f\rVert_p$$ is well defined and satisfies $$\lVert[f]\rVert_p=0\iff[f]=[0]$$. Thus the same formula defines a **norm** on $$L^p$$.

## Completeness of the Lebesgue spaces

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Completeness of the Lebesgue spaces)</p>

For every $$1\le p\le\infty$$, $$L^p(E,\mathcal F,\mu)$$ is a Banach space.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Let $$(f_n)$$ be Cauchy in $$L^p$$. Choose an increasing sequence of indices $$n_k$$ such that $$\lVert f_{n_{k+1}}-f_{n_k}\rVert_p\le2^{-k}$$ for each $$k\ge1$$. To do so, start with $$n_0=0$$. For each $$k$$ pick a threshold past which every pair of terms has distance at most $$2^{-k}$$, and choose $$n_k$$ beyond that threshold and beyond $$n_{k-1}$$.
2. Choose measurable representatives and let $$u_k=\lvert f_{n_{k+1}}-f_{n_k}\rvert$$. For $$m\ge k$$ write $$S_{k,m}=\sum_{j=k}^m u_j$$. By repeated use of Minkowski,

   $$
   \lVert S_{k,m}\rVert_p\le\sum_{j=k}^m2^{-j}\le 2^{1-k}.
   $$

3. Define $$G_k=\sum_{j=k}^{\infty}u_j$$ as the increasing pointwise limit of $$S_{k,m}$$. For finite $$p$$, monotone convergence applied to $$S_{k,m}^p$$ gives $$\int_E G_k^p\,d\mu\le(2^{1-k})^p$$. In particular, $$G_1$$ is finite almost everywhere. For $$p=\infty$$, each $$S_{k,m}$$ is bounded by $$2^{1-k}$$ almost everywhere. Taking the union of the exceptional sets over the countably many pairs $$(k,m)$$ gives a single null set outside which every bound holds. Taking the limit in $$m$$ gives $$G_k\le2^{1-k}$$ there.
4. Outside a measurable null set where $$G_1$$ may be infinite, the series of differences $$\sum_{j\ge1}(f_{n_{j+1}}-f_{n_j})$$ converges absolutely. Let $$f$$ be $$f_{n_1}$$ plus this sum there, and define it to be zero on the null set. The partial sums telescope, so $$f$$ is the pointwise limit of the measurable representatives $$f_{n_k}$$ set to zero on that null set. The tail estimate gives $$\lvert f-f_{n_k}\rvert\le G_k$$ almost everywhere, so $$\lVert f-f_{n_k}\rVert_p\le2^{1-k}$$. In particular, $$f-f_{n_1}$$ has finite norm and $$f\in L^p$$.
5. Given $$\varepsilon>0$$, choose a Cauchy threshold $$N$$ for $$\varepsilon/2$$ and then choose $$k$$ with $$n_k\ge N$$ and $$2^{1-k}<\varepsilon/2$$. For any $$n\ge N$$,

   $$
   \lVert f_n-f\rVert_p
   \le\lVert f_n-f_{n_k}\rVert_p+\lVert f_{n_k}-f\rVert_p
   <\varepsilon.
   $$

   Thus the full sequence converges in $$L^p$$.

</details>

### The inner product on the real square-integrable space

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (The Hilbert space of square-integrable functions)</p>

On real $$L^2$$, the formula $$\langle f,g\rangle=\int_E fg\,d\mu$$ defines an inner product with $$\lVert f\rVert_2=\sqrt{\langle f,f\rangle}$$. A **Hilbert space** is an inner product space complete for the norm induced by its inner product. Thus $$L^2$$ is a Hilbert space.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Cauchy–Schwarz ensures that $$fg$$ is integrable. Changing representatives on measurable null sets leaves the product unchanged almost everywhere, which preserves the integral. Multiplication of real numbers is commutative, so the pairing is symmetric. Linearity of integration gives linearity in each argument. Finally, $$\langle f,f\rangle=\int_E f^2\,d\mu=\lVert f\rVert_2^2$$, which is nonnegative and vanishes exactly at the zero class. The completeness theorem for $$p=2$$ gives the Hilbert space property.

</details>

On a probability space, the same norms measure random variables. For example, $$\lVert X\rVert_1=\mathbb E[\lvert X\rvert]$$ measures mean absolute size, and $$\lVert X\rVert_2=(\mathbb E[X^2])^{1/2}$$ measures root-mean-square size. This lets us study whether approximations to a random variable converge in the size relevant to the problem.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
