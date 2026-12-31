---
title: Distribution
slug: distribution
topics: [probability]
order: 87
lang: en
math: true
authors: [nghia-hieu-nguyen]
---


This post reviews the concepts of distribution from [Random Variable]({{ '/writing/probability/random-variable/' | relative_url }}) and extends to the characteristics of more flexible forms, such as join distribution and mix distribution. Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space, $$\lambda$$ is Lebesgue measure on $$\mathbb R$$, and $$\lambda_d$$ is Lebesgue measure on $$\mathbb R^d$$.

## Distribution and cumulative distribution function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Distribution)</p>

If $$X:(\Omega,\mathcal F)\to(S,\mathcal S)$$ is measurable, its **distribution**, or **law**, is the pushforward probability measure $$\mu_X=X_*\mathbb P$$. For $$A\in\mathcal S$$,

$$
\mu_X(A)=\mathbb P(X\in A)=\mathbb P(X^{-1}(A)).
$$

For real-valued $$X$$, its **cumulative distribution function** (CDF) is

$$
F_X(x)=\mu_X((-\infty,x])=\mathbb P(X\le x).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (How the CDF determines probabilities)</p>

The CDF is nondecreasing and right-continuous, with limits $$0$$ at $$-\infty$$ and $$1$$ at $$+\infty$$. For $$a<b$$,

$$
\mathbb P(a<X\le b)=F_X(b)-F_X(a),\qquad
\mathbb P(X=x)=F_X(x)-F_X(x^-),
$$

where $$F_X(x^-)=\lim_{t\uparrow x}F_X(t)$$. The CDF determines the law on all Borel sets.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The events $$\{X\le x\}$$ increase with $$x$$, giving monotonicity. If $$x_n\downarrow x$$ the corresponding events decrease to $$\{X\le x\}$$, which gives right continuity. If $$t_n\uparrow x$$ with $$t_n<x$$, those events increase to $$\{X<x\}$$. Subtracting probabilities gives the jump formula. The interval formula follows by removing $$\{X\le a\}$$ from $$\{X\le b\}$$. The limits at infinity follow from the same continuity properties of probability. Finally, the half-lines $$(-\infty,x]$$ form a generating $$\pi$$-system for $$\mathcal B(\mathbb R)$$, so agreement on all of them implies agreement of the probability measures.

</details>

Conversely, every nondecreasing, right-continuous function with the stated limits at infinity is the CDF of a unique Borel probability measure. The measure is obtained from the interval assignment $$\mu((a,b])=F(b)-F(a)$$ by the measure extension theorem.

## Discrete distributions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Discrete law and probability mass function)</p>

A law on $$\mathbb R$$ is **discrete** if $$\mathbb P(X\in D)=1$$ for some finite or countably infinite set $$D$$. Its **probability mass function** (PMF) is $$p_X(x)=\mathbb P(X=x)$$. We take $$p_X(x)=0$$ outside $$D$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recovering a discrete law from its masses)</p>

A function $$p:D\to[0,\infty)$$ is a PMF on the countable set $$D$$ exactly when $$\sum_{x\in D}p(x)=1$$. Its law and CDF are

$$
\mu(A)=\sum_{x\in A\cap D}p(x),
\qquad
F(t)=\sum_{\substack{x\in D\\x\le t}}p(x).
$$

Equivalently, $$\mu=\sum_{x\in D}p(x)\delta_x$$, where $$\delta_x(A)=\mathbf 1_A(x)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$\mu$$ is supported on $$D$$, write $$A\cap D$$ as a disjoint countable union of singletons and apply countable additivity. Taking $$A=D$$ shows that the masses sum to one. Conversely, a nonnegative sum of point masses defines a measure, and its total mass is one by the normalization assumption. Taking $$A=(-\infty,t]$$ gives the CDF formula.

</details>

If $$X$$ is integer-valued, then $$p_X(k)=F_X(k)-F_X(k-1)$$. For a general countable $$D$$, use $$F_X(x)-F_X(x^-)$$. Countable sets of mass points can have accumulation points or even be dense, so the general jump formula does not require a previous point in the support.

For a nonnegative or integrable function $$g(X)$$, integration against the PMF gives $$\mathbb E[g(X)]=\sum_{x\in D}g(x)p_X(x)$$. A **mode** is a point maximizing the PMF. If the mode is tied, several points attain the same largest mass. To construct a PMF from nonnegative weights $$w(x)$$ with $$0<\sum_{x\in D}w(x)<\infty$$, divide each weight by their sum.

**Example.** If $$X$$ counts heads in two independent fair tosses, its PMF is $$p_X(0)=1/4$$, $$p_X(1)=1/2$$, and $$p_X(2)=1/4$$. Thus $$F_X(1)=3/4$$ and $$\mathbb P(0<X\le2)=p_X(1)+p_X(2)=3/4$$. The jump at $$1$$ is $$F_X(1)-F_X(1^-)=1/2$$.

## Absolutely continuous distributions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Absolute continuity and probability density)</p>

A law is **absolutely continuous** with respect to Lebesgue measure, written $$\mu_X\ll\lambda$$, if $$\lambda(A)=0$$ implies $$\mu_X(A)=0$$ for every Borel set $$A$$. Its **probability density function** (PDF) is a Radon–Nikodym derivative $$f_X=d\mu_X/d\lambda$$, so

$$
\mathbb P(X\in A)=\int_A f_X(x)\,dx.
$$

In this section, a continuous law with a PDF means an absolutely continuous law.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recovering a law from its density)</p>

A nonnegative measurable function $$f$$ is a PDF on $$\mathbb R$$ if and only if $$\int_{\mathbb R}f(x)\,dx=1$$. For the corresponding law,

$$
F_X(x)=\int_{-\infty}^x f(t)\,dt,\qquad
\mathbb P(a<X\le b)=\int_a^b f(t)\,dt.
$$

The CDF is absolutely continuous and $$F_X'(x)=f(x)$$ for Lebesgue-almost every $$x$$. Two PDFs represent the same law exactly when they agree Lebesgue-almost everywhere.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The integral over each measurable set defines a nonnegative measure by countable additivity of the Lebesgue integral. Its total mass is one exactly when $$f$$ is normalized. The CDF and interval probabilities come from integrating over their corresponding sets. The fundamental theorem for Lebesgue integrals gives absolute continuity of the CDF and identifies the derivative almost everywhere. The almost-everywhere uniqueness is the uniqueness of the Radon–Nikodym derivative.

</details>

For such a law, $$\mathbb P(X=x)=0$$ for every $$x$$ because singletons have Lebesgue measure zero. The value $$f_X(x)$$ is a density per unit of length. When $$f_X$$ is continuous at $$x$$,

$$
\lim_{h\downarrow0}\frac{\mathbb P(x<X\le x+h)}{h}=f_X(x).
$$

This follows by averaging the density over $$(x,x+h]$$. A PDF can exceed one, as happens for a uniform law on an interval of length less than one. Integrating the PDF over an interval gives its probability. More generally, $$\mathbb E[g(X)]=\int_{\mathbb R}g(x)f_X(x)\,dx$$ when the integrand is nonnegative or integrable.

**Example.** To normalize a density proportional to $$x\mathbf 1_{(0,1)}(x)$$, divide by $$\int_0^1 x\,dx=1/2$$. This gives $$f_X(x)=2x\mathbf 1_{(0,1)}(x)$$. Its CDF equals $$0$$ for $$x\le0$$, $$x^2$$ for $$0<x<1$$, and $$1$$ for $$x\ge1$$. Hence $$\mathbb P(1/2<X\le3/4)=(3/4)^2-(1/2)^2=5/16$$.

### Continuous CDFs and singular laws

A law has a continuous CDF exactly when every singleton has probability zero, by the jump formula. A continuous CDF can also arise from a **singular continuous** law. The Cantor distribution gives probability one to a set of Lebesgue measure zero and probability zero to every singleton. Its CDF is continuous, while its law is singular with respect to Lebesgue measure.

## Mixed distributions

Every real law can be split into its point masses and a remainder with no point masses. Indeed, for each integer $$m\ge1$$, there are at most $$m$$ points of mass at least $$1/m$$. Hence the set of all positive-mass points is countable. Restricting the law to those points gives the discrete part. The remainder can itself be split into absolutely continuous and singular continuous parts by the Lebesgue decomposition theorem. The density formulas below apply when the remainder is absolutely continuous.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Discrete–continuous mixed law)</p>

Let $$D\subseteq\mathbb R$$ be countable, let $$p_d\ge0$$ for each $$d\in D$$, and let $$f\ge0$$ be measurable. A **mixed law** with discrete and absolutely continuous parts has the representation

$$
\mu_X(A)=\sum_{d\in A\cap D}p_d+\int_A f(x)\,dx,
\qquad
\sum_{d\in D}p_d+\int_{\mathbb R} f(x)\,dx=1.
$$

Both components have positive mass for a genuinely mixed law. The function $$f$$ is the density of the absolutely continuous part and integrates to its mass.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Jumps and density of a mixed law)</p>

For the law above,

$$
F_X(x)=\sum_{\substack{d\in D\\d\le x}}p_d+\int_{-\infty}^x f(t)\,dt,
\qquad
p_d=F_X(d)-F_X(d^-).
$$

The masses are unique, and the density of the absolutely continuous part is unique up to Lebesgue-null sets.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The CDF formula follows from taking $$A=(-\infty,x]$$. For $$A=\{d\}$$ the density integral is zero, so the jump formula recovers $$p_d$$. Removing the point masses from the law leaves a measure with density $$f$$. Radon–Nikodym uniqueness then gives uniqueness of $$f$$ almost everywhere.

</details>

Write $$w=\sum_{d\in D}p_d$$. When $$0<w<1$$, one can normalize the components to obtain $$\mu_X=w\mu_{\mathrm d}+(1-w)\mu_{\mathrm c}$$, with discrete masses $$p_d/w$$ for $$\mu_{\mathrm d}$$ and PDF $$f/(1-w)$$ for $$\mu_{\mathrm c}$$. The weight $$w$$ is the probability of selecting the discrete component in this mixture representation. Finite mixtures can also combine laws of the same type. For example, a mixture of two laws with PDFs has a PDF equal to the weighted sum of those PDFs.

The mixed law also has a single density if the reference measure includes both kinds of mass. Take $$\nu=\lambda+\sum_{d\in D}\delta_d$$. The density with respect to $$\nu$$ equals $$p_d$$ at each $$d\in D$$ and $$f(x)$$ off $$D$$. Integrating against the two parts of $$\nu$$ recovers the two terms in the mixed formula. For nonnegative or integrable $$g(X)$$, this gives

$$
\mathbb E[g(X)]=\sum_{d\in D}g(d)p_d+\int_{\mathbb R}g(x)f(x)\,dx.
$$

**Example.** Suppose $$X=0$$ with probability $$1/4$$ and otherwise follows an exponential law of rate $$2$$. The mass at zero is $$1/4$$ and the density part is $$f(x)=\tfrac32 e^{-2x}\mathbf 1_{\{x>0\}}$$, which integrates to $$3/4$$. Thus

$$
F_X(x)=
\begin{cases}
0,& x<0,\\
1-\tfrac34 e^{-2x},& x\ge0.
\end{cases}
$$

For example, $$\mathbb P(X\le1)=1-\tfrac34e^{-2}$$ includes the atom at zero, while $$\mathbb P(0<X\le1)=\tfrac34(1-e^{-2})$$ comes entirely from the density part.

## Joint distributions

A joint distribution describes a vector of random variables. It can be discrete, absolutely continuous, or have a more general form. The type of each marginal law alone does not determine the type of the joint law.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Joint and marginal laws)</p>

For real-valued $$X,Y$$ defined on the same probability space, the **joint law** is $$\mu_{X,Y}(A)=\mathbb P((X,Y)\in A)$$ for Borel $$A\subseteq\mathbb R^2$$. The **joint CDF** is

$$
F_{X,Y}(x,y)=\mathbb P(X\le x,\ Y\le y).
$$

The **marginal laws** are the laws of the coordinates, obtained by projection. In particular,

$$
\mu_X(B)=\mu_{X,Y}(B\times\mathbb R),\qquad
\mu_Y(C)=\mu_{X,Y}(\mathbb R\times C).
$$

</div>

### Joint CDF and rectangle probabilities

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Rectangle probabilities and marginal CDFs)</p>

For $$a<b$$ and $$c<d$$,

$$
\begin{aligned}
\mathbb P(a<X\le b,\ c<Y\le d)
&=F_{X,Y}(b,d)-F_{X,Y}(a,d)\\
&\quad-F_{X,Y}(b,c)+F_{X,Y}(a,c).
\end{aligned}
$$

Also,

$$
F_X(x)=\lim_{y\to\infty}F_{X,Y}(x,y),
\qquad
F_Y(y)=\lim_{x\to\infty}F_{X,Y}(x,y).
$$

The joint CDF determines the joint law.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Expand the product of the indicators $$\mathbf 1_{\{X\le b\}}-\mathbf 1_{\{X\le a\}}$$ and $$\mathbf 1_{\{Y\le d\}}-\mathbf 1_{\{Y\le c\}}$$ and take expectations. This yields the four terms for a rectangle. For the marginal formulas, the events in the joint CDF increase to the corresponding coordinate event as the other threshold tends to infinity. Lower rectangles $$(-\infty,x]\times(-\infty,y]$$ form a generating $$\pi$$-system for $$\mathcal B(\mathbb R^2)$$, so their probabilities determine the measure.

</details>

The rectangle increment is always nonnegative. This property is called **2-increasing** and is stronger than requiring monotonicity in each coordinate. The joint CDF is right-continuous in the sense that $$F_{X,Y}(x_n,y_n)\to F_{X,Y}(x,y)$$ whenever $$x_n\downarrow x$$ and $$y_n\downarrow y$$. A coordinate tending to $$-\infty$$ sends the CDF to zero with the other coordinate fixed, and the CDF tends to one when both coordinates tend to $$+\infty$$. Each property follows by taking limits of the events that define the CDF.

### Joint PMF and discrete marginals

For countable supports $$D_X,D_Y$$, define the joint PMF $$p_{X,Y}(x,y)=\mathbb P(X=x,Y=y)$$. Its entries are nonnegative and sum to one. For Borel $$A\subseteq\mathbb R^2$$,

$$
\begin{aligned}
\mathbb P((X,Y)\in A)
&=\sum_{(x,y)\in A\cap(D_X\times D_Y)}p_{X,Y}(x,y),\\
p_X(x)&=\sum_{y\in D_Y}p_{X,Y}(x,y),\\
p_Y(y)&=\sum_{x\in D_X}p_{X,Y}(x,y).
\end{aligned}
$$

Each marginal formula sums over disjoint ways to realize the retained coordinate. For $$p_X(x)>0$$, conditioning on $$X=x$$ gives $$p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$$. The sum over $$y$$ is one.

**Example.** These joint masses give two positive marginal probabilities in each coordinate.

| Value of $$X$$ | $$Y=0$$ | $$Y=1$$ | $$p_X(x)$$ |
|---|---:|---:|---:|
| $$0$$ | $$0.3$$ | $$0.2$$ | $$0.5$$ |
| $$1$$ | $$0.1$$ | $$0.4$$ | $$0.5$$ |
| $$p_Y(y)$$ | $$0.4$$ | $$0.6$$ | $$1$$ |

Here $$\mathbb P(Y=1\mid X=1)=0.4/0.5=0.8$$, while $$\mathbb P(Y=1)=0.6$$. The joint law captures this dependence.

### Joint PDF and continuous marginals

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Marginalization of a joint density)</p>

Suppose $$\mu_{X,Y}\ll\lambda_2$$ with joint PDF $$f_{X,Y}$$. Then $$f_{X,Y}\ge0$$ almost everywhere, its integral over $$\mathbb R^2$$ is one, and

$$
\begin{aligned}
\mathbb P((X,Y)\in A)&=\iint_A f_{X,Y}(x,y)\,dx\,dy,\\
f_X(x)&=\int_{\mathbb R}f_{X,Y}(x,y)\,dy,\\
f_Y(y)&=\int_{\mathbb R}f_{X,Y}(x,y)\,dx.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The first identity is the definition of the joint PDF. The integral over $$\mathbb R^2$$ is one because the law is a probability measure. For any Borel set $$B$$, apply the first identity to $$B\times\mathbb R$$. Tonelli gives $$\mu_X(B)=\int_B[\int_{\mathbb R} f_{X,Y}(x,y)\,dy]\,dx$$, which proves the formula for $$f_X$$. The other formula follows by integrating over the first coordinate instead.

</details>

For a measurable function $$g(X,Y)$$, integrate $$g(x,y)$$ against the joint law. In the density case this is $$\iint g(x,y)f_{X,Y}(x,y)\,dx\,dy$$ whenever $$g$$ is nonnegative or integrable. To compute the joint CDF, integrate the density over $$(-\infty,x]\times(-\infty,y]$$.

For almost every $$x$$ with $$0<f_X(x)<\infty$$, a version of the conditional density is

$$
f_{Y\mid X}(y\mid x)=\frac{f_{X,Y}(x,y)}{f_X(x)}.
$$

It integrates to one in $$y$$ by the marginal formula. For any Borel sets $$B,C$$, integrating $$\int_C f_{Y\mid X}(y\mid x)\,dy$$ against $$f_X(x)\,dx$$ over $$B$$ reproduces $$\mathbb P(X\in B,Y\in C)$$. This identity defines the conditional law through integrals even though $$\mathbb P(X=x)=0$$. The density can be chosen arbitrarily as a probability density on any exceptional set of $$x$$ with zero marginal probability.

**Example.** Let $$f_{X,Y}(x,y)=2\mathbf 1_{\{0<y<x<1\}}$$. First integrate $$2$$ over $$0<y<x$$ to get $$f_X(x)=2x$$ for $$0<x<1$$. Integrating over $$y<x<1$$ instead gives $$f_Y(y)=2(1-y)$$ for $$0<y<1$$. Both densities vanish outside $$(0,1)$$. For fixed $$x\in(0,1)$$ the conditional density is $$1/x$$ on $$(0,x)$$, so $$Y\mid X=x$$ has the uniform law on that interval.

### A discrete coordinate and a continuous coordinate

A joint law can use different reference measures for different coordinates. Suppose $$X$$ is supported on a countable set $$D$$ and, for every $$x$$ with $$p_X(x)>0$$, the conditional law of $$Y$$ given $$X=x$$ has a PDF $$f_{Y\mid X}(\cdot\mid x)$$. Set $$q(x,y)=p_X(x)f_{Y\mid X}(y\mid x)$$ for those $$x$$ and set it to zero for the remaining $$x$$. Then $$q$$ is the joint density with respect to counting measure on $$D$$ times Lebesgue measure. For any Borel sets $$B,C$$, conditioning over the countable values of $$X$$ gives

$$
\begin{aligned}
\mathbb P(X\in B,\ Y\in C)&=\sum_{x\in B\cap D}\int_C q(x,y)\,dy,\\
p_X(x)&=\int_{\mathbb R}q(x,y)\,dy,\\
f_Y(y)&=\sum_{x\in D}q(x,y).
\end{aligned}
$$

For example, take $$\mathbb P(X=0)=1/3$$ and $$\mathbb P(X=1)=2/3$$. Let $$Y\mid X=0$$ be uniform on $$(0,1)$$ and $$Y\mid X=1$$ uniform on $$(1,2)$$. Then $$f_Y(y)=\tfrac13\mathbf 1_{(0,1)}(y)+\tfrac23\mathbf 1_{(1,2)}(y)$$. The pair assigns all its probability to two vertical lines, which have planar Lebesgue measure zero.

Even when **both** marginals have PDFs, a joint density can fail to exist. If $$U\sim\operatorname{Unif}(0,1)$$ and $$(X,Y)=(U,U)$$, then both coordinates are uniform but the joint law assigns probability one to the diagonal. Fubini shows that the diagonal has planar Lebesgue measure zero because each vertical section is a singleton. In this case the joint CDF is $$F_{X,Y}(x,y)=F_U(\min\{x,y\})$$ and still determines the law.

### Factorization and independence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Factorization of an independent joint law)</p>

The variables $$X$$ and $$Y$$ are independent if and only if $$\mu_{X,Y}=\mu_X\otimes\mu_Y$$. Equivalently,

$$
F_{X,Y}(x,y)=F_X(x)F_Y(y)
\qquad\text{for all }x,y\in\mathbb R.
$$

For discrete variables, the equivalent criterion is $$p_{X,Y}(x,y)=p_X(x)p_Y(y)$$ at every pair of values. For an absolutely continuous joint law it is $$f_{X,Y}(x,y)=f_X(x)f_Y(y)$$ for Lebesgue-almost every pair.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Independence says that probabilities on measurable rectangles factor. By uniqueness of probability measures on a generating $$\pi$$-system, this gives the product law. The CDF criterion follows by restricting the product identity to lower rectangles, which also determine the law. In the discrete case, evaluate the product law on each singleton and sum the masses to obtain the converse. In the absolutely continuous case, Tonelli shows that the product of the marginal densities is a density of the product law. Almost-everywhere uniqueness of densities gives the stated criterion.

</details>

The marginal laws can remain the same while the joint law changes. Taking $$X=Y=U$$ gives $$\mathbb P(X=Y)=1$$. Taking independent uniforms gives the same two marginal laws and $$\mathbb P(X=Y)=0$$, since their joint law has density one on the unit square. See [Independence]({{ '/writing/probability/independence/' | relative_url }}) for the general formulation and [Conditional Expectation]({{ '/writing/probability/conditional-expectation/#conditional-distributions' | relative_url }}) for conditional distributions.

For a vector $$(X_1,\ldots,X_d)$$, the same definitions use lower rectangles in $$\mathbb R^d$$. Marginalization sums or integrates out the omitted coordinates. Mutual independence gives the product of all coordinate laws.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
