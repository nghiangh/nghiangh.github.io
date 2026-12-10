---
title: Random Variable
slug: random-variable
topics: [probability]
order: 80
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Suppose we toss a coin twice and record only the number of heads. The outcomes $$HT$$ and $$TH$$ now give the same number, so their probabilities contribute to the same value. A random variable specifies what we record, and its distribution specifies how probability is assigned to the recorded values. This distinction also explains what happens when we apply a function to a random variable.

Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space, $$\mathcal B(\mathbb R)$$ is the Borel $$\sigma$$-algebra, and $$\lambda$$ is Lebesgue measure on $$\mathbb R$$.

## Random variables and their laws

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Random variable)</p>

A real-valued **random variable** is a measurable map $$X:(\Omega,\mathcal F)\to(\mathbb R,\mathcal B(\mathbb R))$$. In symbols,

$$
X^{-1}(B)=\{\omega\in\Omega:X(\omega)\in B\}\in\mathcal F
\qquad\text{for every } B\in\mathcal B(\mathbb R).
$$

We write $$\{X\in B\}$$ for this inverse image.

</div>

Measurability guarantees that events such as $$\{X\le x\}$$ and $$\{a<X\le b\}$$ can be assigned probabilities. In fact, it is enough to check that $$\{X\le t\}\in\mathcal F$$ for every rational $$t$$. The half-lines $$(-\infty,t]$$ with rational endpoints generate $$\mathcal B(\mathbb R)$$. The sets whose inverse images lie in $$\mathcal F$$ form a $$\sigma$$-algebra, because inverse images preserve complements and countable unions. The generator test then gives measurability. See [Measurable Space]({{ '/writing/measurable-space/#measurable-functions' | relative_url }}).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Distribution or law)</p>

The **distribution** of $$X$$ is the pushforward probability measure $$\mu_X=X_*\mathbb P$$ on $$\mathcal B(\mathbb R)$$, given by

$$
\mu_X(B)=\mathbb P(X\in B),\qquad B\in\mathcal B(\mathbb R).
$$

We write $$X\stackrel d=Y$$ if $$\mu_X=\mu_Y$$.

</div>

The law is a probability measure because the inverse image of $$\mathbb R$$ is $$\Omega$$ and inverse images preserve disjoint unions. Its definition also separates equality in distribution from equality of outcomes. On a single fair toss, the indicator of heads and the indicator of tails both assign probability $$1/2$$ to each of $$0$$ and $$1$$, even though their values differ on every outcome.

On two independent fair tosses the four outcomes are equally likely. If $$X$$ counts heads, then $$\mu_X(\{0\})=1/4$$, $$\mu_X(\{1\})=1/2$$, and $$\mu_X(\{2\})=1/4$$. For example, $$\mathbb P(0<X\le2)=3/4$$.

## Cumulative distribution function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Cumulative distribution function)</p>

The **cumulative distribution function** (CDF) of $$X$$ is

$$
F_X(x)=\mathbb P(X\le x)=\mu_X((-\infty,x]),\qquad x\in\mathbb R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Properties and uniqueness of the CDF)</p>

The function $$F_X$$ is nondecreasing and right-continuous, with limits $$0$$ at $$-\infty$$ and $$1$$ at $$+\infty$$. Writing $$F_X(x^-)=\lim_{t\uparrow x}F_X(t)$$, we have

$$
\mathbb P(a<X\le b)=F_X(b)-F_X(a),\qquad
\mathbb P(X=x)=F_X(x)-F_X(x^-)
$$

for $$a<b$$ and $$x\in\mathbb R$$. The CDF determines the law $$\mu_X$$ uniquely.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For $$a<b$$, the event $$\{X\le a\}$$ is contained in $$\{X\le b\}$$. This gives monotonicity and, by subtracting the probability of the smaller event, the formula for $$\{a<X\le b\}$$.
2. If $$x_n\downarrow x$$, the events $$\{X\le x_n\}$$ decrease to $$\{X\le x\}$$. Continuity from above gives right continuity. If $$t_n\uparrow x$$ with $$t_n<x$$, the events $$\{X\le t_n\}$$ increase to $$\{X<x\}$$. Thus $$F_X(x^-)=\mathbb P(X<x)$$, and subtracting this from $$F_X(x)$$ gives the point mass.
3. The events $$\{X\le n\}$$ increase to $$\Omega$$ and the events $$\{X\le -n\}$$ decrease to the empty set because $$X$$ is real valued. Continuity of probability and monotonicity of $$F_X$$ yield the two limits.
4. If two laws have the same CDF, they agree on every half-line $$(-\infty,x]$$. These half-lines are closed under finite intersections and generate the Borel $$\sigma$$-algebra. The uniqueness theorem for finite measures on a generating $$\pi$$-system gives equality on every Borel set.

</details>

For the two-toss example,

$$
F_X(x)=
\begin{cases}
0,& x<0,\\
1/4,& 0\le x<1,\\
3/4,& 1\le x<2,\\
1,& x\ge2.
\end{cases}
$$

The jump at $$x=1$$ is $$3/4-1/4=1/2$$, the probability of exactly one head.

## Densities and reference measures

A law assigns probability directly to sets. A density represents that law by integrating a function against a chosen reference measure. Lebesgue measure uses length as the reference, while counting measure uses the number of points.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Absolute continuity and density)</p>

On a measurable space $$(S,\mathcal S)$$, a measure $$\nu$$ is **absolutely continuous** with respect to a reference measure $$m$$, written $$\nu\ll m$$, if

$$
m(A)=0\implies\nu(A)=0
\qquad\text{for every }A\in\mathcal S.
$$

A **density** of $$\nu$$ with respect to $$m$$ is a nonnegative measurable function $$f$$ such that

$$
\nu(A)=\int_A f\,dm
\qquad\text{for every } A\in\mathcal S.
$$

When $$\nu$$ is the law of a real-valued random variable and $$m=\lambda$$, we call $$f_X$$ a **probability density function** (PDF). When the law is concentrated on a countable set $$D$$, the density on $$D$$ with respect to counting measure is the **probability mass function** (PMF) $$p_X(t)=\mathbb P(X=t)$$.

</div>

For a countable set $$D$$ with $$\mathbb P(X\in D)=1$$, countable additivity gives $$\mathbb P(X\in B)=\sum_{t\in D\cap B}p_X(t)$$. In particular, $$F_X(x)=\sum_{t\in D,\ t\le x}p_X(t)$$. With Lebesgue measure in place of counting measure, a PDF must satisfy $$f_X\ge0$$ and $$\int_{\mathbb R}f_X\,d\lambda=1$$. Conversely, every nonnegative measurable $$f$$ with integral $$1$$ defines a probability measure by $$B\mapsto\int_B f\,d\lambda$$. Countable additivity follows from additivity of the integral over disjoint sets.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence and uniqueness of a probability density)</p>

If $$\nu$$ is a probability measure and $$m$$ is a $$\sigma$$-finite reference measure on the same measurable space, then $$\nu$$ has a density with respect to $$m$$ if and only if $$\nu\ll m$$. Any two versions of the density agree $$m$$-almost everywhere. In particular, $$X$$ has a Lebesgue PDF if and only if $$\mu_X\ll\lambda$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$f$$ represents $$\nu$$ and $$m(A)=0$$, then $$\nu(A)=\int_A f\,dm=0$$ by the null set property of integration.
2. If $$\nu\ll m$$, the Radon–Nikodym theorem gives a nonnegative measurable derivative $$d\nu/dm$$ representing $$\nu$$. Its hypotheses apply because $$m$$ is $$\sigma$$-finite and $$\nu$$ is finite. See [Random Services · Absolute Continuity and Density Functions](https://randomservices.org/random/foundations/Density.html).
3. If $$f,g$$ are two densities, both are integrable since each has integral $$1$$. For $$A=\{f>g\}$$ we have $$\int_A(f-g)\,dm=\nu(A)-\nu(A)=0$$. The integrand is positive on $$A$$, so the zero-integral criterion gives $$m(A)=0$$. Exchanging $$f$$ and $$g$$ gives $$m(\{g>f\})=0$$. Thus $$f=g$$ almost everywhere.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (Recovering probabilities from a density)</p>

If $$X$$ has PDF $$f_X$$, then

$$
F_X(x)=\int_{-\infty}^{x}f_X(t)\,dt,\qquad
F_X(b)-F_X(a)=\int_a^b f_X(t)\,dt
$$

for $$a<b$$. The function $$F_X$$ is absolutely continuous on every bounded interval and $$F_X'=f_X$$ Lebesgue-almost everywhere. At a point where the chosen version of $$f_X$$ is continuous, $$F_X'(x)=f_X(x)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Apply the density representation to $$(-\infty,x]$$ and $$(a,b]$$. Endpoints have Lebesgue measure zero, so their inclusion does not affect the integrals.
2. On any bounded interval, $$F_X$$ is a constant plus an indefinite Lebesgue integral of the integrable function $$f_X$$. The fundamental theorem for the Lebesgue integral gives absolute continuity and equality of the derivative with $$f_X$$ almost everywhere.
3. If $$f_X$$ is continuous at $$x$$, then for $$h\ne0$$ the quotient $$(F_X(x+h)-F_X(x))/h$$ is the average of $$f_X$$ over the interval between $$x$$ and $$x+h$$. The absolute difference between this average and $$f_X(x)$$ is bounded by the supremum of $$\lvert f_X(t)-f_X(x)\rvert$$ on that interval, which tends to zero as $$h\to0$$.

</details>

For $$U\sim\operatorname{Unif}(0,1)$$, the density is $$\mathbf 1_{(0,1)}$$. Integrating gives $$F_U(x)=0$$ for $$x\le0$$, $$F_U(x)=x$$ for $$0<x<1$$, and $$F_U(x)=1$$ for $$x\ge1$$. For example, $$\mathbb P(1/4<U\le3/4)=1/2$$, while $$\mathbb P(U=1/2)=0$$. A density value describes probability per unit length. It can exceed $$1$$, as it does for the uniform law on $$(0,1/2)$$ with density $$2$$ on that interval.

A jump in the CDF rules out a Lebesgue density, since a singleton has Lebesgue measure zero. A continuous CDF can also fail to have a density. The Cantor distribution, for example, assigns probability $$1$$ to the Cantor set of Lebesgue measure zero and assigns probability zero to every singleton. Absolute continuity of the law is the condition that guarantees a PDF.

## Expectation, moments, and variance

The law describes all probabilities of a random variable. Its expectation and moments summarize the law by averaging the values of selected functions, such as $$x$$, $$x^2$$, and higher powers of $$x$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Expectation)</p>

The **expectation** of $$X$$ is its Lebesgue integral with respect to probability,

$$
\mathbb E[X]=\int_\Omega X\,d\mathbb P.
$$

For $$X\ge0$$, the expectation is defined in $$[0,\infty]$$. For a signed $$X$$, it is $$\mathbb E[X^+]-\mathbb E[X^-]$$ when at least one term is finite, where $$X^+=\max(X,0)$$ and $$X^-=\max(-X,0)$$. If both terms are infinite, the expectation is undefined. The expectation is finite exactly when $$\mathbb E[\lvert X\rvert]<\infty$$. In that case $$X$$ is **integrable**, and $$\mathbb E[X]$$ is its **mean**.

</div>

Linearity of the Lebesgue integral gives $$\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y]$$ for integrable random variables $$X,Y$$ on the same probability space and constants $$a,b\in\mathbb R$$. Monotonicity gives $$\mathbb E[X]\le\mathbb E[Y]$$ if $$X\le Y$$ almost surely and both are integrable. In particular, $$\mathbb E[c]=c$$ for a constant $$c$$, and $$\mathbb E[\mathbf 1_A]=\mathbb P(A)$$ for an event $$A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Expectation from the law)</p>

For a Borel measurable $$h:\mathbb R\to\mathbb R$$, if $$h(X)\ge0$$ almost surely or $$\mathbb E[\lvert h(X)\rvert]<\infty$$, then

$$
\mathbb E[h(X)]=\int_{\mathbb R} h(t)\,d\mu_X(t).
$$

In particular, in the discrete case with $$\mathbb P(X\in D)=1$$ for a countable $$D$$, or in the case with PDF $$f_X$$, respectively,

$$
\mathbb E[h(X)]=\sum_{t\in D}h(t)p_X(t),
\qquad
\mathbb E[h(X)]=\int_{\mathbb R}h(t)f_X(t)\,dt.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. By definition, $$\mathbb E[h(X)]=\int_\Omega h\circ X\,d\mathbb P$$. The law is the pushforward $$X_*\mathbb P$$, so the [pushforward formula for the Lebesgue integral]({{ '/writing/lebesgue-integral/#change-of-variables-under-a-pushforward' | relative_url }}) gives the integral against $$\mu_X$$.
2. For an indicator $$h=\mathbf 1_B$$, the discrete sum and the PDF integral reduce to the corresponding formula for $$\mu_X(B)$$. Finite linearity extends each formula to nonnegative simple functions. Approximating a nonnegative measurable function from below by simple functions and applying monotone convergence gives the nonnegative case.
3. If $$h(X)\ge0$$ almost surely, its negative part contributes zero. For integrable $$h(X)$$, apply the nonnegative identities to $$h^+$$ and $$h^-$$ and subtract their finite values. Taking $$h(t)=t$$ gives the formula for the mean when $$X$$ is integrable.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Moments)</p>

For an integer $$k\ge1$$, the **absolute moment of order $$k$$** is $$\mathbb E[\lvert X\rvert^k]\in[0,\infty]$$. When this quantity is finite, the **raw moment of order $$k$$** is $$m_k=\mathbb E[X^k]$$. The **central moment of order $$k$$** is $$c_k=\mathbb E[(X-m_1)^k]$$. It measures a power of the deviation from the mean.

</div>

For example,

$$
m_1=\mathbb E[X],\qquad m_2=\mathbb E[X^2],\qquad
c_1=0,\qquad c_2=\mathbb E[(X-m_1)^2].
$$

If $$\mathbb E[\lvert X\rvert^k]<\infty$$ and $$1\le j\le k$$, then $$\mathbb E[\lvert X\rvert^j]<\infty$$. Indeed, for $$\lvert x\rvert\le1$$ we have $$\lvert x\rvert^j\le1$$, and for $$\lvert x\rvert>1$$ we have $$\lvert x\rvert^j\le\lvert x\rvert^k$$. Taking expectations in $$\lvert X\rvert^j\le1+\lvert X\rvert^k$$ proves the claim. In particular $$m_1$$ exists, and the bound $$\lvert X-m_1\rvert^k\le 2^{k-1}(\lvert X\rvert^k+\lvert m_1\rvert^k)$$ gives finiteness of the central moment as well. Raw moments give powers measured from zero, while central moments give powers measured from the mean.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Variance and standard deviation)</p>

For an integrable $$X$$ with mean $$m_1$$, the **variance** is the average squared deviation from the mean,

$$
\operatorname{Var}(X)=\mathbb E[(X-m_1)^2].
$$

It is the second central moment, with value $$+\infty$$ allowed if the squared deviation has infinite integral. The **standard deviation** is $$\sigma_X=\sqrt{\operatorname{Var}(X)}$$. Taking the square root puts it in the same units as $$X$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Basic properties of variance)</p>

If $$\mathbb E[X^2]<\infty$$, then

$$
\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2,\qquad
\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)
$$

for any $$a,b\in\mathbb R$$. Moreover, $$\operatorname{Var}(X)=0$$ if and only if $$X=\mathbb E[X]$$ almost surely.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. A finite second moment ensures that $$X$$ and $$(X-m_1)^2$$ are integrable by the moment bounds above. Expanding the square and using linearity gives

   $$
   \begin{aligned}
   \mathbb E[(X-m_1)^2]
   &=\mathbb E[X^2]-2m_1\mathbb E[X]+m_1^2\\
   &=\mathbb E[X^2]-m_1^2.
   \end{aligned}
   $$

2. For $$Y=aX+b$$, linearity gives $$\mathbb E[Y]=am_1+b$$. Thus $$Y-\mathbb E[Y]=a(X-m_1)$$. Square both sides and take expectations to obtain the scaling formula.
3. The squared deviation is nonnegative. Its expectation is zero exactly when it vanishes almost surely by the zero-integral criterion. This is equivalent to $$X=m_1$$ almost surely.

</details>

If $$0<\sigma_X<\infty$$, the standardized variable $$Z=(X-m_1)/\sigma_X$$ has mean zero and variance one. Its moments $$\mathbb E[Z^k]=c_k/\sigma_X^k$$, when finite, are the **standardized moments** of $$X$$. In particular, $$c_3/\sigma_X^3$$ is the **skewness**, and $$c_4/\sigma_X^4$$ is the **kurtosis**.

<details class="math-proof" markdown="block">
<summary>Example: Moments of a uniform variable</summary>

For $$U\sim\operatorname{Unif}(0,1)$$, the PDF equals $$1$$ on $$(0,1)$$. For every integer $$k\ge1$$,

$$
m_k=\mathbb E[U^k]=\int_0^1 u^k\,du=\frac1{k+1}.
$$

In particular, $$m_1=1/2$$ and $$m_2=1/3$$, so $$\operatorname{Var}(U)=1/3-(1/2)^2=1/12$$. For higher central moments, substitute $$v=u-1/2$$ to get $$c_k=\int_{-1/2}^{1/2}v^k\,dv$$. The odd integrands cancel on this symmetric interval, so $$c_3=0$$. For the fourth moment, the integrand is even, so $$c_4=2\int_0^{1/2}v^4\,dv=1/80$$.

</details>

A finite mean alone allows infinite variance. For example, the density $$f_X(x)=\alpha x^{-\alpha-1}\mathbf 1_{[1,\infty)}(x)$$ with $$\alpha>1$$ integrates to one. Its absolute moment of order $$k$$ is $$\alpha\int_1^\infty x^{k-\alpha-1}\,dx$$. The power integral is finite exactly when $$k<\alpha$$. If $$1<\alpha\le2$$, the mean is finite and the second moment is infinite. In that case the variance is infinite as well, since finiteness of $$\mathbb E[(X-m_1)^2]$$ would make $$\mathbb E[X^2]$$ finite by $$X^2\le2(X-m_1)^2+2m_1^2$$.

## Transforming a random variable

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Law of a transformed variable)</p>

Let $$g:\mathbb R\to\mathbb R$$ be Borel measurable and set $$Y=g(X)$$. Then $$Y$$ is a random variable with law $$\mu_Y=g_*\mu_X$$. In particular, for all Borel sets $$B$$ and all $$y\in\mathbb R$$,

$$
\mu_Y(B)=\mu_X(g^{-1}(B)),\qquad
F_Y(y)=\mathbb P(g(X)\le y).
$$

If $$X$$ has Lebesgue PDF $$f_X$$, then

$$
F_Y(y)=\int_{\{x:g(x)\le y\}}f_X(x)\,dx.
$$

If the law of $$X$$ is concentrated on a countable set $$D$$ with PMF $$p_X$$, then

$$
p_Y(y)=\sum_{\substack{x\in D\\ g(x)=y}}p_X(x).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The inverse image $$Y^{-1}(B)=X^{-1}(g^{-1}(B))$$ is in $$\mathcal F$$ because both maps are measurable. Its probability is $$\mu_X(g^{-1}(B))$$ by definition of $$\mu_X$$, which proves the pushforward formula.
2. Let $$B=(-\infty,y]$$. Its inverse image is $$\{x:g(x)\le y\}$$. If $$X$$ has a PDF, use its density representation on that set.
3. In the countable case, take $$B=\{y\}$$. The event $$\{Y=y\}$$ consists, up to a null event, of the disjoint events $$\{X=x\}$$ over the displayed indices. Add their probabilities to obtain the PMF formula.

</details>

For example, let $$X$$ count heads in two fair tosses and let $$Y=(X-1)^2$$. Exactly one head gives $$Y=0$$ with probability $$1/2$$. Both zero heads and two heads give $$Y=1$$, so $$\mathbb P(Y=1)=1/4+1/4=1/2$$.

The notation $$g^{-1}(B)$$ here denotes an inverse image, so the method applies to any measurable $$g$$. If $$g$$ is strictly monotone on an interval that contains $$X$$ almost surely, and $$y$$ is in its image, put $$x_y=g^{-1}(y)$$. For an increasing $$g$$, the inequality $$g(X)\le y$$ is equivalent to $$X\le x_y$$ on that interval. For a decreasing $$g$$, it is equivalent to $$X\ge x_y$$. Thus the CDF formulas on the image are

$$
F_Y(y)=
\begin{cases}
F_X(x_y),&g\text{ increasing},\\
1-F_X(x_y^-),&g\text{ decreasing}.
\end{cases}
$$

The left limit in the decreasing case keeps any probability at $$X=x_y$$. If $$X$$ has a Lebesgue PDF, then $$F_X(x_y^-)=F_X(x_y)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (One-dimensional change of variables for a PDF)</p>

Suppose $$X$$ has PDF $$f_X$$ and $$\mathbb P(X\in I)=1$$ for an open interval $$I$$. Suppose $$g:I\to J$$ is a continuously differentiable bijection onto an open interval $$J$$ and $$g'(x)\ne0$$ on $$I$$. Set $$Y=g(X)$$ on $$\{X\in I\}$$ and $$Y=0$$ elsewhere, and write $$h=g^{-1}$$ on $$J$$. A PDF of $$Y$$ is

$$
f_Y(y)=
\begin{cases}
f_X(h(y))\,\lvert h'(y)\rvert
=\dfrac{f_X(h(y))}{\lvert g'(h(y))\rvert},& y\in J,\\[6pt]
0,&y\notin J.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The inverse function theorem gives $$h'(y)=1/g'(h(y))$$. The derivative $$g'$$ has constant sign on the interval $$I$$, so $$g$$ and $$h$$ are strictly monotone.
2. For any Borel set $$B$$, start from $$\mathbb P(Y\in B)=\int_{g^{-1}(B\cap J)} f_X(x)\,dx$$. Substitute $$x=h(y)$$ in this integral. For clarity, the factor $$\lvert h'(y)\rvert$$ comes from interval lengths. If $$c<d$$ are in $$J$$, the image under $$h$$ of $$(c,d]$$ has length $$\lvert h(d)-h(c)\rvert=\int_c^d\lvert h'(y)\rvert\,dy$$. The absolute value accounts for either order of the two endpoints.
3. The measure $$A\mapsto\lambda(h(A))$$ on $$J$$ and the measure $$A\mapsto\int_A\lvert h'(y)\rvert\,dy$$ therefore agree on these half-open intervals. Both are finite on compact subintervals of $$J$$ and agree on a countable exhaustion by half-open intervals. Uniqueness of measures on a generating $$\pi$$-system gives equality for every Borel $$A\subseteq J$$.
4. Use this equality first for indicators of Borel sets and then for nonnegative functions by simple approximation. Applied to $$y\mapsto\mathbf 1_{B\cap J}(y)f_X(h(y))$$, it gives

   $$
   \mathbb P(Y\in B)
   =\int_{B\cap J} f_X(h(y))\,\lvert h'(y)\rvert\,dy.
   $$

   This proves the density formula on all Borel sets.

</details>

<details class="math-proof" markdown="block">
<summary>Example: An affine transformation</summary>

For $$Y=a+bX$$ with $$b\ne0$$, the inverse is $$h(y)=(y-a)/b$$ and $$\lvert h'(y)\rvert=1/\lvert b\rvert$$. Thus

$$
f_Y(y)=\frac1{\lvert b\rvert}\,f_X\!\left(\frac{y-a}{b}\right)
$$

For example, take $$X\sim\operatorname{Unif}(0,1)$$ and $$Y=3-2X$$. The new interval is $$(1,3)$$. The density equals $$1/2$$ there and integrates to $$1$$. We can check the sign by the CDF method. For $$1<y<3$$,

$$
F_Y(y)=\mathbb P\!\left(X\ge\frac{3-y}{2}\right)
=1-\frac{3-y}{2}=\frac{y-1}{2}.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Density from several inverse branches)</p>

Suppose $$X$$ has a PDF and belongs almost surely to the union of pairwise disjoint open intervals $$I_j$$, with finitely or countably many indices $$j$$. Let $$g$$ be Borel measurable. On each $$I_j$$ assume that its restriction $$g_j$$ is continuously differentiable and maps bijectively onto an open interval $$J_j$$, with derivative that never vanishes there. Write $$h_j=g_j^{-1}$$. For $$Y=g(X)$$, a PDF is

$$
f_Y(y)=\sum_{j:\,y\in J_j} f_X(h_j(y))\,\lvert h_j'(y)\rvert,
$$

with the empty sum equal to zero.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Decompose $$\{Y\in B\}$$ by the disjoint events $$\{X\in I_j\}$$. Since their union has probability one, the probability of $$\{Y\in B\}$$ is the sum of $$\int_{g_j^{-1}(B\cap J_j)} f_X(x)\,dx$$ over the branches.
2. The substitution argument for a single smooth bijection applies separately to each branch, giving $$\int_{B\cap J_j} f_X(h_j(y))\lvert h_j'(y)\rvert\,dy$$. Each branch contributes its share of probability over $$B$$.
3. These contributions are nonnegative and can be summed under the integral by monotone convergence. This yields the stated density, even if several branch images overlap.

</details>

<details class="math-proof" markdown="block">
<summary>Example: Squaring a uniform variable on an asymmetric interval</summary>

Let $$X\sim\operatorname{Unif}(-1,2)$$ and $$Y=X^2$$. The density of $$X$$ is $$1/3$$ on $$(-1,2)$$. The event $$X=0$$ is null, so we can use the branches on $$(-1,0)$$ and $$(0,2)$$. Their inverses are $$-\sqrt y$$ for $$0<y<1$$ and $$\sqrt y$$ for $$0<y<4$$, respectively. On both branches the derivative magnitude is $$1/(2\sqrt y)$$. Thus one version of the PDF is

$$
f_Y(y)=
\begin{cases}
1/(3\sqrt y),&0<y<1,\\
1/(6\sqrt y),&1<y<4,\\
0,&\text{otherwise}.
\end{cases}
$$

For $$0<y<1$$ both preimages contribute, while for $$1<y<4$$ only the positive preimage lies in the original interval. As a check, for $$y\ge0$$ the CDF method intersects $$[-\sqrt y,\sqrt y]$$ with $$(-1,2)$$ and divides the resulting length by $$3$$. This gives $$2\sqrt y/3$$ for $$0<y<1$$ and $$(1+\sqrt y)/3$$ for $$1\le y<4$$, with $$F_Y(y)=0$$ for $$y\le0$$ and $$F_Y(y)=1$$ for $$y\ge4$$. The formulas meet continuously at the endpoints. Their derivatives recover the PDF on both open intervals.

</details>

Let $$X\sim\operatorname{Unif}(-1,1)$$ and $$Y=\max\{0,X\}$$. The whole interval $$(-1,0]$$ is sent to zero, so $$\mathbb P(Y=0)=1/2$$. On $$(0,1)$$ the map is the identity and the law there has density $$1/2$$. For any Borel set $$B$$,

$$
\mu_Y(B)=\tfrac12\mathbf 1_B(0)+\tfrac12\lambda(B\cap(0,1)).
$$

The CDF is $$0$$ for $$y<0$$, $$(1+y)/2$$ for $$0\le y<1$$, and $$1$$ for $$y\ge1$$. The derivative on $$(0,1)$$ recovers the continuous part, while the jump at zero accounts for the remaining mass. The general pushforward formula captures both contributions. The full law has no PDF with respect to Lebesgue measure because it assigns positive mass to a singleton.

## Further reading

[Expectation]({{ '/writing/expectation/' | relative_url }}) develops the integral properties of the mean, covariance, correlation, and generating functions. Its [Probability inequalities]({{ '/writing/expectation/#probability-inequalities' | relative_url }}) section proves the Markov, Chebyshev, and Hoeffding bounds and connects them to convergence of random variables.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
