---
title: Conditional Expectation
slug: conditional-expectation
topics: [probability]
order: 86
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

In [Expectation]({{ '/writing/probability/expectation/' | relative_url }}), the mean averages a random variable over the whole probability space. Conditional expectation averages it using the information available after an observation. If we roll two dice and learn the first score, the expected sum changes with that score. Before the first score is revealed, that conditional mean is itself a random variable.

Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space, and $$Y$$ denotes an integrable real-valued random variable unless otherwise stated.

## Conditioning on an event or a partition

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Conditional expectation given an event)</p>

For an event $$A\in\mathcal F$$ with $$\mathbb P(A)>0$$, the conditional expectation of $$Y$$ given $$A$$ is the number

$$
\mathbb E[Y\mid A]
=\frac{\mathbb E[Y\mathbf 1_A]}{\mathbb P(A)}.
$$

It is the expectation under the conditional probability measure $$B\mapsto\mathbb P(B\cap A)/\mathbb P(A)$$.

</div>

The numerator integrates $$Y$$ over $$A$$. Dividing by $$\mathbb P(A)$$ normalizes the probability on that event to one. In particular, $$\mathbb E[\mathbf 1_B\mid A]=\mathbb P(B\mid A)$$.

Now let $$A_1,A_2,\ldots$$ be a finite or countable partition of $$\Omega$$ into measurable events. If the observation tells us which cell occurred, the conditional mean on each positive-probability cell $$A_j$$ is $$\mathbb E[Y\mid A_j]$$. Put these means together into one random variable,

$$
Z=\sum_{j:\,\mathbb P(A_j)>0}\mathbb E[Y\mid A_j]\mathbf 1_{A_j}.
$$

The value zero on null cells is a choice of version. The bound $$\mathbb E[\lvert Z\rvert]\le\mathbb E[\lvert Y\rvert]$$ follows by multiplying the absolute mean on each cell by its probability and summing. On each cell, $$\mathbb E[Z\mathbf 1_{A_j}]=\mathbb E[Y\mathbf 1_{A_j}]$$. The same equality holds on any union of cells by countable additivity of the integral. This averaging property extends to general information.

## Conditioning on a sigma-algebra

A sub-$$\sigma$$-algebra $$\mathcal G\subseteq\mathcal F$$ represents the events whose outcomes are known from the available information. For the partition above, $$\mathcal G$$ consists of all unions of cells, and a $$\mathcal G$$-measurable variable is constant on each cell.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Conditional expectation given information)</p>

A **conditional expectation** of $$Y$$ given $$\mathcal G$$ is an integrable $$\mathcal G$$-measurable random variable $$Z$$ such that

$$
\int_A Z\,d\mathbb P=\int_A Y\,d\mathbb P
\qquad\text{for every }A\in\mathcal G.
$$

We write $$Z=\mathbb E[Y\mid\mathcal G]$$.

</div>

Measurability means that the value of $$Z$$ can be determined from the available information. The integral condition means that $$Z$$ preserves the average of $$Y$$ on every event observable from that information.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence and almost-sure uniqueness)</p>

For every integrable $$Y$$ and every sub-$$\sigma$$-algebra $$\mathcal G\subseteq\mathcal F$$, the conditional expectation $$\mathbb E[Y\mid\mathcal G]$$ exists and is unique up to almost-sure equality.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

On $$(\Omega,\mathcal G)$$, set $$\nu_+(A)=\int_A Y^+\,d\mathbb P$$ and $$\nu_-(A)=\int_A Y^-\,d\mathbb P$$. Additivity of the nonnegative integral over disjoint sets makes these finite positive measures, and the null-set property makes both absolutely continuous with respect to $$\mathbb P$$ restricted to $$\mathcal G$$. The Radon–Nikodym theorem gives nonnegative $$\mathcal G$$-measurable densities $$Z_+$$ and $$Z_-$$. Each is integrable, since its integral over $$\Omega$$ equals the total mass of the corresponding measure. The difference $$Z=Z_+-Z_-$$ therefore satisfies the defining condition.

If $$Z_1$$ and $$Z_2$$ both satisfy the condition, then $$A=\{Z_1>Z_2\}\in\mathcal G$$ and $$\int_A(Z_1-Z_2)\,d\mathbb P=0$$. The integrand is positive on $$A$$, so $$\mathbb P(A)=0$$. Exchanging $$Z_1$$ and $$Z_2$$ gives $$\mathbb P(Z_2>Z_1)=0$$ as well.

</details>

Each representative satisfying the definition is called a **version**. All identities between conditional expectations below are understood almost surely.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Testing against observable variables)</p>

An integrable $$\mathcal G$$-measurable variable $$Z$$ is a version of $$\mathbb E[Y\mid\mathcal G]$$ if and only if

$$
\mathbb E[HZ]=\mathbb E[HY]
$$

for every bounded $$\mathcal G$$-measurable random variable $$H$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Taking $$H=\mathbf 1_A$$ recovers the defining identity for each $$A\in\mathcal G$$. Conversely, that identity extends by linearity to simple $$H$$. Approximate a bounded $$H$$ pointwise by simple $$\mathcal G$$-measurable functions with a common bound in absolute value. The products are dominated by a constant times $$\lvert Y\rvert$$ or $$\lvert Z\rvert$$, so dominated convergence gives the identity.

</details>

## Conditioning on a random variable

For a real-valued observation $$X$$, the available events form $$\sigma(X)=\{X^{-1}(B):B\in\mathcal B(\mathbb R)\}$$. Write $$\mathbb E[Y\mid X]=\mathbb E[Y\mid\sigma(X)]$$. By the Doob–Dynkin factorization lemma, a real-valued $$\sigma(X)$$-measurable variable can be written as a Borel function of $$X$$. Thus we can choose a Borel function $$m$$ with

$$
\mathbb E[Y\mid X]=m(X),\qquad m(x)=\mathbb E[Y\mid X=x].
$$

The function $$m$$ is called the **regression function** of $$Y$$ on $$X$$. To see the factorization, let $$Z$$ be a real-valued $$\sigma(X)$$-measurable variable. For each rational $$q$$, choose a Borel set $$B_q$$ with $$\{Z\le q\}=X^{-1}(B_q)$$. The function $$x\mapsto\inf\{q\in\mathbb Q:x\in B_q\}$$ is measurable because its strict sublevel sets are countable unions of the $$B_q$$. At $$x=X(\omega)$$ it gives $$Z(\omega)$$. Replacing any infinite values by zero gives a real-valued Borel function with the same composition with $$X$$.

The values of $$m$$ are determined up to sets of zero probability under the law of $$X$$. In particular, when $$X$$ has a density, the probability of each singleton is zero. A conditional density then provides a way to choose a version of $$m(x)$$ without dividing by $$\mathbb P(X=x)$$.

## Conditional distributions

The regression function records one number for each observation. A conditional distribution records the entire law of $$Y$$ after observing $$X=x$$. If $$\mathbb P(X=x)>0$$, its probability of a Borel set $$B$$ is $$\mathbb P(Y\in B,X=x)/\mathbb P(X=x)$$. For a continuous observation, the defining identity uses sets of possible observations and then recovers the law as a function of $$x$$.

### Conditional law and conditional CDF

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Conditional distribution given a random variable)</p>

Write $$\mu_X$$ for the law of a real-valued $$X$$. A **regular conditional distribution** of a real-valued $$Y$$ given $$X$$ is a probability kernel $$K$$. This means that $$K(x,\cdot)$$ is a probability measure on $$\mathcal B(\mathbb R)$$ for each $$x$$, and $$x\mapsto K(x,B)$$ is Borel measurable for each Borel set $$B$$. It must satisfy

$$
\mathbb P(X\in A,Y\in B)=\int_A K(x,B)\,\mu_X(dx)
\qquad\text{for all Borel }A,B.
$$

We write $$K(x,B)=\mathbb P(Y\in B\mid X=x)$$. Its conditional cumulative distribution function is $$F_{Y\mid X}(y\mid x)=K(x,(-\infty,y])$$.

</div>

For a fixed $$B$$, the defining identity says that $$K(X,B)$$ is a version of $$\mathbb E[\mathbf 1_{\{Y\in B\}}\mid X]$$. If $$x$$ is an atom of $$\mu_X$$, putting $$A=\{x\}$$ gives the ordinary ratio above. In general, changing the kernel on a $$\mu_X$$-null set of observations preserves the defining identity.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Existence and uniqueness of the conditional law)</p>

For real-valued $$X$$ and $$Y$$, a regular conditional distribution of $$Y$$ given $$X$$ exists. If $$K_1,K_2$$ are two versions, then $$K_1(x,\cdot)=K_2(x,\cdot)$$ outside a single $$\mu_X$$-null set.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For each rational $$q$$, choose a Borel function $$u_q$$ such that $$u_q(X)=\mathbb E[\mathbf 1_{\{Y\le q\}}\mid X]$$ almost surely. Conditional expectations preserve order and commute with monotone limits of indicators. For an increasing sequence of events, this follows by taking the increasing limit of the conditional probabilities and applying monotone convergence on every observable event. Decreasing sequences follow by taking complements. Hence, outside a single $$\mu_X$$-null Borel set, the functions $$u_q(x)$$ lie in $$[0,1]$$, are nondecreasing in rational $$q$$, tend to $$0$$ and $$1$$ at the two ends, and satisfy $$u_q(x)=\lim_{n\to\infty}u_{q+1/n}(x)$$ for each rational $$q$$. The exceptional set is a countable union because the conditions use only rational thresholds and the specified sequences.

For each $$x$$ outside that set, define $$F_x(y)=\inf\{u_q(x):q\in\mathbb Q,\ q>y\}$$. This is nondecreasing and right-continuous: if $$y_n\downarrow y$$, each rational $$q>y$$ eventually satisfies $$q>y_n$$, which bounds the limit of $$F_x(y_n)$$ above by $$u_q(x)$$. Taking the infimum gives right continuity. The endpoint limits are $$0$$ and $$1$$, and the relation using $$q+1/n$$ gives $$F_x(q)=u_q(x)$$ at each rational $$q$$. Thus $$F_x$$ defines a probability measure $$K(x,\cdot)$$. On the exceptional set take the point mass at zero.

For rational half-lines $$B=(-\infty,q]$$, the map $$x\mapsto K(x,B)$$ is measurable and the required integral identity holds by construction. The sets $$B$$ for which the map is measurable contain those half-lines and are closed under complements and countable disjoint unions, so measurability extends to all Borel sets by the $$\pi$$–$$\lambda$$ theorem. For each fixed $$A$$, the two sides of the integral identity are finite measures in $$B$$ that agree on the rational half-lines. They therefore agree on all Borel sets.

For uniqueness, each of the two kernels gives a version of the same conditional probability on each rational half-line. Remove the countable union of the corresponding marginal null sets. For each remaining $$x$$, the two probability measures agree on all rational half-lines, hence on all Borel sets.

</details>

### Conditional masses and densities

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditional density from a joint density)</p>

Suppose $$(X,Y)$$ has joint density $$f(x,y)$$ with respect to a product $$\nu\otimes\eta$$ of $$\sigma$$-finite Borel measures. Write $$f_X(x)=\int_{\mathbb R}f(x,y)\,\eta(dy)$$. At each $$x$$ with $$0<f_X(x)<\infty$$, a conditional density of $$Y$$ relative to $$\eta$$ is

$$
f_{Y\mid X}(y\mid x)=\frac{f(x,y)}{f_X(x)},\qquad
K(x,B)=\int_B f_{Y\mid X}(y\mid x)\,\eta(dy).
$$

This includes the conditional PDF for Lebesgue reference measures and the conditional PMF when the variables take values in countable sets with counting measure.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For every $$x$$ where the ratio is defined, the conditional density is nonnegative and integrates to one by the definition of $$f_X$$. Elsewhere choose a fixed probability measure for $$K(x,\cdot)$$. Those observations have zero mass under $$\mu_X$$, since $$f_X$$ is a marginal density with integral one. The map $$x\mapsto K(x,B)$$ is measurable by Tonelli's theorem. Since $$\mu_X(dx)=f_X(x)\nu(dx)$$, we get

$$
\int_A K(x,B)\,\mu_X(dx)
=\int_A\int_B f(x,y)\,\eta(dy)\,\nu(dx)
=\mathbb P(X\in A,Y\in B).
$$

The first equality also holds over the omitted set because it contributes zero to both sides by Tonelli. Thus the kernel has the defining integrals of a conditional law.

</details>

In the discrete case, the formula is $$p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$$ for $$p_X(x)>0$$. For fixed $$x$$, summing the conditional masses over values at most $$y$$ gives the conditional CDF. With a conditional PDF, integrate the density over $$(-\infty,y]$$.

### Total probability, Bayes' rule, and independence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Mixing conditional laws and reversing the conditioning)</p>

The law of $$Y$$ is the mixture

$$
\mu_Y(B)=\int_{\mathbb R}K(x,B)\,\mu_X(dx).
$$

If a conditional density $$f_{Y\mid X}$$ is available as above, one can choose the marginal density and the reverse conditional density as

$$
\begin{aligned}
f_Y(y)&=\int_{\mathbb R} f_{Y\mid X}(y\mid u) f_X(u)\,\nu(du),\\
f_{X\mid Y}(x\mid y)&=
\frac{f_{Y\mid X}(y\mid x)f_X(x)}{f_Y(y)}
\qquad\text{when }0<f_Y(y)<\infty.
\end{aligned}
$$

In the first identity, the integrand is taken to be zero where the original conditional-density ratio is undefined.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Taking $$A=\mathbb R$$ in the kernel identity gives the mixture formula, which is the law of total probability. In the setting with densities, substitute the conditional density into this formula and use Tonelli to identify $$f_Y$$. The numerator of the second formula is the original joint density almost everywhere under $$\nu\otimes\eta$$. Normalizing it in $$x$$ at a fixed $$y$$ gives the reverse conditional density by applying the same conditional-density theorem with $$X$$ and $$Y$$ exchanged.

</details>

Bayes' rule also applies when the observation is an event $$E\in\mathcal F$$ with $$\mathbb P(E)>0$$. Choose a Borel function $$\ell_E$$ such that $$\ell_E(X)=\mathbb E[\mathbf 1_E\mid X]$$. The conditional law of $$X$$ given $$E$$ is then

$$
\mathbb P(X\in A\mid E)
=\frac{\int_A \ell_E(x)\,\mu_X(dx)}
       {\int_{\mathbb R} \ell_E(x)\,\mu_X(dx)}.
$$

The defining identity gives $$\mathbb P(E,X\in A)$$ in the numerator and $$\mathbb P(E)$$ in the denominator. Thus the posterior law is obtained by weighting the prior law $$\mu_X$$ by the likelihood $$\ell_E$$ and renormalizing.

Independence holds exactly when $$K(x,\cdot)=\mu_Y$$ for $$\mu_X$$-almost every $$x$$. If $$X$$ and $$Y$$ are independent, the constant kernel $$K(x,\cdot)=\mu_Y$$ satisfies the defining identity, so every version agrees with it almost everywhere. Conversely, substituting this kernel into the identity gives $$\mathbb P(X\in A,Y\in B)=\mu_X(A)\mu_Y(B)$$ for all Borel rectangles, which is independence.

### Computing expectation from the conditional law

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditional integration and the regression function)</p>

For a Borel function $$h:\mathbb R^2\to\mathbb R$$ with $$h(X,Y)$$ integrable, a version of the conditional expectation is obtained by evaluating at $$X$$ the function

$$
m_h(x)=\int_{\mathbb R}h(x,y)\,K(x,dy).
$$

The integral is absolutely convergent for $$\mu_X$$-almost every $$x$$, and $$m_h$$ can be set to zero elsewhere. In particular, for $$h(x,y)=y$$ this gives the regression function $$m(x)$$. With a conditional PMF, $$m(x)=\sum_y y\,p_{Y\mid X}(y\mid x)$$. With a conditional Lebesgue PDF, $$m(x)=\int_{\mathbb R}y f_{Y\mid X}(y\mid x)\,dy$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For an indicator of a Borel rectangle, the conditional-law identity gives the conditional integration formula directly. The collection of Borel sets $$D\subseteq\mathbb R^2$$ for which $$x\mapsto\int\mathbf 1_D(x,y)K(x,dy)$$ is measurable is a Dynkin system containing the rectangles, so it contains all Borel sets. For each Borel $$A$$, integrating this function over $$A$$ defines a finite measure in $$D$$ by monotone convergence. It agrees on rectangles with $$D\mapsto\mathbb P((X,Y)\in D,X\in A)$$, so the two measures agree on every Borel set.

This proves the integral identity for indicators. Linearity and monotone convergence extend it to nonnegative functions. Applying it to $$\lvert h\rvert$$ gives absolute integrability for almost every $$x$$ and integrability of $$m_h(X)$$. Subtracting the identities for the positive and negative parts of $$h$$ then gives $$\mathbb E[m_h(X)\mathbf 1_{\{X\in A\}}]=\mathbb E[h(X,Y)\mathbf 1_{\{X\in A\}}]$$ for every Borel $$A$$, as required.

</details>

When $$\mathbb P(X=x)>0$$, this integration rule agrees with the event formula $$m(x)=\mathbb E[Y\mathbf 1_{\{X=x\}}]/\mathbb P(X=x)$$.

With two independent fair dice, let $$X$$ be the first score and $$Y$$ their sum. Given $$X=x$$, the second score still has mean $$7/2$$, so $$m(x)=x+7/2$$ for $$x=1,\ldots,6$$.

## Basic properties

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Linearity, order, and total expectation)</p>

For integrable $$Y,W$$ and real constants $$a,b$$,

$$
\begin{aligned}
\mathbb E[aY+bW\mid\mathcal G]&=a\mathbb E[Y\mid\mathcal G]+b\mathbb E[W\mid\mathcal G],\\
Y\le W\ \text{a.s.}&\implies\mathbb E[Y\mid\mathcal G]\le\mathbb E[W\mid\mathcal G]\ \text{a.s.},\\
\bigl\lvert\mathbb E[Y\mid\mathcal G]\bigr\rvert&\le\mathbb E[\lvert Y\rvert\mid\mathcal G],\\
\mathbb E\bigl[\mathbb E[Y\mid\mathcal G]\bigr]&=\mathbb E[Y].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Linearity follows by checking the defining integrals for the linear combination and using uniqueness. If $$Y\ge0$$, a candidate conditional expectation that is negative on a set of positive probability would have negative integral on its $$\mathcal G$$-measurable negative set, contradicting the defining identity. Apply positivity to $$W-Y$$ to get the order property. Applying order and linearity to $$-\lvert Y\rvert\le Y\le\lvert Y\rvert$$ gives the absolute value bound.

Taking $$A=\Omega$$ in the defining identity gives the law of total expectation.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Known factors and independent information)</p>

If $$H$$ is $$\mathcal G$$-measurable and $$HY$$ is integrable, then

$$
\mathbb E[HY\mid\mathcal G]=H\mathbb E[Y\mid\mathcal G].
$$

In particular, $$\mathbb E[Y\mid\mathcal G]=Y$$ if $$Y$$ is $$\mathcal G$$-measurable. If $$Y$$ is independent of $$\mathcal G$$, meaning that $$\sigma(Y)$$ and $$\mathcal G$$ are independent, then $$\mathbb E[Y\mid\mathcal G]=\mathbb E[Y]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For bounded $$H$$, apply the observable-test identity with $$H\mathbf 1_A$$. This shows that $$H\mathbb E[Y\mid\mathcal G]$$ has the required integrals on each $$A\in\mathcal G$$.

For an unbounded $$H$$, apply that test identity to $$\lvert H\rvert\wedge n$$ and the variable $$\lvert Y\rvert$$. The absolute value bound and monotone convergence give $$\mathbb E[\lvert H\mathbb E[Y\mid\mathcal G]\rvert]\le\mathbb E[\lvert HY\rvert]<\infty$$. Now truncate $$H$$ between $$-n$$ and $$n$$ and pass to the limit in the defining integrals by dominated convergence.

A $$\mathcal G$$-measurable $$Y$$ already satisfies its own defining integrals. In the independent case, $$\mathbb E[Y\mathbf 1_A]=\mathbb E[Y]\mathbb P(A)$$ for each $$A\in\mathcal G$$, so the constant $$\mathbb E[Y]$$ satisfies the definition.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Tower property)</p>

If $$\mathcal H\subseteq\mathcal G\subseteq\mathcal F$$ are $$\sigma$$-algebras, then

$$
\begin{aligned}
\mathbb E\bigl[\mathbb E[Y\mid\mathcal G]\mid\mathcal H\bigr]&=\mathbb E[Y\mid\mathcal H],\\
\mathbb E\bigl[\mathbb E[Y\mid\mathcal H]\mid\mathcal G\bigr]&=\mathbb E[Y\mid\mathcal H].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For every $$A\in\mathcal H$$, the integral of $$\mathbb E[Y\mid\mathcal G]$$ over $$A$$ equals that of $$Y$$ because $$A$$ also belongs to $$\mathcal G$$. Conditioning the inner variable on $$\mathcal H$$ therefore produces an $$\mathcal H$$-measurable variable with the defining integrals of $$\mathbb E[Y\mid\mathcal H]$$. The other identity follows because an $$\mathcal H$$-measurable variable is already $$\mathcal G$$-measurable.

</details>

### Conditional probability

For $$A\in\mathcal F$$, define $$\mathbb P(A\mid\mathcal G)=\mathbb E[\mathbf 1_A\mid\mathcal G]$$. The order property puts this variable between zero and one almost surely. Total expectation gives

$$
\mathbb P(A)=\mathbb E[\mathbb P(A\mid\mathcal G)].
$$

For a fixed countable disjoint family $$(A_j)$$, the conditional probabilities add almost surely. Indeed, the finite partial sums increase by positivity, and monotone convergence shows that their limit has the defining integrals of $$\mathbb P(\bigcup_j A_j\mid\mathcal G)$$ on all events in $$\mathcal G$$.

## Conditional expectation as a predictor

When $$Y\in L^2$$, conditional expectation connects to the [space of square-integrable functions]({{ '/writing/probability/normed-space/' | relative_url }}). We measure the error of a prediction $$U$$ by $$\mathbb E[(Y-U)^2]$$, and restrict attention to predictions that can be computed from $$\mathcal G$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Best predictor in mean square)</p>

Suppose $$Y\in L^2$$ and set $$Z=\mathbb E[Y\mid\mathcal G]$$. Then $$Z\in L^2$$, and for every $$\mathcal G$$-measurable $$U\in L^2$$,

$$
\mathbb E[(Y-Z)U]=0,\qquad
\mathbb E[(Y-U)^2]=\mathbb E[(Y-Z)^2]+\mathbb E[(Z-U)^2].
$$

Thus $$Z$$ uniquely minimizes the mean square error up to almost-sure equality. Equivalently, it is the orthogonal projection of $$Y$$ onto the square-integrable $$\mathcal G$$-measurable variables.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

To verify square integrability of $$Z$$, test against the bounded variable $$H_n=Z\mathbf 1_{\{\lvert Z\rvert\le n\}}$$. The observable-test identity and Cauchy–Schwarz give

$$
\mathbb E[Z^2\mathbf 1_{\{\lvert Z\rvert\le n\}}]
=\mathbb E[YH_n]
\le\sqrt{\mathbb E[Y^2]}\,
   \sqrt{\mathbb E[Z^2\mathbf 1_{\{\lvert Z\rvert\le n\}}]}.
$$

If the truncated second moment is positive, divide by its square root and square the result. If it is zero, the same upper bound holds directly. Monotone convergence gives $$\mathbb E[Z^2]\le\mathbb E[Y^2]$$.

For any $$\mathcal G$$-measurable $$U\in L^2$$, Cauchy–Schwarz ensures that $$UY$$ and $$UZ$$ are integrable. The known-factor rule and total expectation give $$\mathbb E[UY]=\mathbb E[UZ]$$. Hence the residual $$Y-Z$$ is orthogonal to all such $$U$$, including $$Z-U$$. Expanding $$Y-U=(Y-Z)+(Z-U)$$ and taking expectations gives the error decomposition because its cross term vanishes. The last term vanishes exactly when $$U=Z$$ almost surely.

</details>

When $$\mathcal G=\sigma(X)$$, the allowed predictions are functions of $$X$$. If $$X,Y\in L^2$$ and $$\operatorname{Var}(X)>0$$, the best predictor among affine functions of $$X$$ is

$$
\mathbb E[Y]+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}(X-\mathbb E[X]).
$$

Indeed, for a fixed slope $$b$$ the optimal intercept makes the mean error zero. The resulting mean square error is $$\operatorname{Var}(Y)-2b\operatorname{Cov}(X,Y)+b^2\operatorname{Var}(X)$$, which is minimized at the displayed slope. If the regression function is affine, it coincides with this best affine predictor.

## Conditional variance and covariance

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Conditional variance and covariance)</p>

For $$Y,W\in L^2$$, let $$m_Y=\mathbb E[Y\mid\mathcal G]$$ and $$m_W=\mathbb E[W\mid\mathcal G]$$. Define

$$
\begin{aligned}
\operatorname{Var}(Y\mid\mathcal G)
&=\mathbb E[(Y-m_Y)^2\mid\mathcal G],\\
\operatorname{Cov}(Y,W\mid\mathcal G)
&=\mathbb E[(Y-m_Y)(W-m_W)\mid\mathcal G].
\end{aligned}
$$

These are $$\mathcal G$$-measurable random variables.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Laws of total variance and covariance)</p>

For $$Y,W\in L^2$$,

$$
\begin{aligned}
\operatorname{Var}(Y\mid\mathcal G)
&=\mathbb E[Y^2\mid\mathcal G]-m_Y^2,\\
\operatorname{Cov}(Y,W\mid\mathcal G)
&=\mathbb E[YW\mid\mathcal G]-m_Ym_W,\\
\operatorname{Var}(Y)
&=\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]
  +\operatorname{Var}(m_Y),\\
\operatorname{Cov}(Y,W)
&=\mathbb E[\operatorname{Cov}(Y,W\mid\mathcal G)]
  +\operatorname{Cov}(m_Y,m_W).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Expand the product in the definition of conditional covariance. All terms are integrable by Cauchy–Schwarz and square integrability of the conditional means. The known-factor rule gives $$\mathbb E[Ym_W\mid\mathcal G]=m_Ym_W$$ and $$\mathbb E[Wm_Y\mid\mathcal G]=m_Ym_W$$. The remaining term $$m_Ym_W$$ is already observable, so the expansion reduces to $$\mathbb E[YW\mid\mathcal G]-m_Ym_W$$. Taking $$W=Y$$ gives the conditional variance formula.

Taking expectations gives $$\mathbb E[\operatorname{Cov}(Y,W\mid\mathcal G)]=\mathbb E[YW]-\mathbb E[m_Ym_W]$$. Since $$\mathbb E[m_Y]=\mathbb E[Y]$$ and $$\mathbb E[m_W]=\mathbb E[W]$$, subtracting the products of the means turns this difference into $$\operatorname{Cov}(Y,W)-\operatorname{Cov}(m_Y,m_W)$$. Taking $$W=Y$$ gives the total variance formula.

</details>

Total variance separates variation within the conditional laws from variation of their means. The minimum mean square error above is the expected conditional variance, $$\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]$$.

### A continuous example

Suppose the joint density of $$(X,Y)$$ equals $$2$$ on $$0<y<x<1$$ and zero elsewhere. Integrating in $$y$$ gives $$f_X(x)=2x$$ for $$0<x<1$$. The conditional density of $$Y$$ given $$X=x$$ is then $$1/x$$ on $$(0,x)$$. The mixture formula recovers $$f_Y(y)=\int_y^1 (1/x)(2x)\,dx=2(1-y)$$ for $$0<y<1$$. Bayes' rule gives $$f_{X\mid Y}(x\mid y)=1/(1-y)$$ on $$(y,1)$$.

Using the conditional uniform law of $$Y$$ on $$(0,x)$$ gives

$$
\mathbb E[Y\mid X]=\frac X2,\qquad
\operatorname{Var}(Y\mid X)=\frac{X^2}{12}.
$$

The marginal moments are $$\mathbb E[X]=\int_0^1 2x^2\,dx=2/3$$ and $$\mathbb E[X^2]=\int_0^1 2x^3\,dx=1/2$$, giving $$\operatorname{Var}(X)=1/18$$. The total expectation is $$\mathbb E[Y]=1/3$$. The variance decomposition gives

$$
\operatorname{Var}(Y)
=\frac{\mathbb E[X^2]}{12}+\frac{\operatorname{Var}(X)}4
=\frac1{24}+\frac1{72}
=\frac1{18}.
$$

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
