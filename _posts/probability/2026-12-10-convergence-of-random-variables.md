---
title: Convergence of Random Variables
slug: convergence-of-random-variables
topics: [probability]
order: 90
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A sequence of [random variables]({{ '/writing/random-variable/' | relative_url }}) can converge in several senses. Almost-sure convergence follows the sequence along individual outcomes. Convergence in probability tracks the chance of an error at index $$n$$. Convergence in mean measures the size of that error, and convergence in distribution compares the laws of the variables. The distinction determines which limit arguments are valid.

Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space and $$X_1,X_2,\ldots,X$$ are real-valued random variables on it unless the discussion concerns only their laws. Write $$\mathbb E[Y]=\int_\Omega Y\,d\mathbb P$$ whenever the expectation is defined. Convergence in distribution also makes sense when the variables live on different probability spaces.

## Almost-sure convergence

Put $$D_n=\lvert X_n-X\rvert$$. Each $$D_n$$ is a nonnegative measurable function.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Almost-sure convergence)</p>

Write $$X_n\xrightarrow{\mathrm{a.s.}}X$$ if there is a set $$G\in\mathcal F$$ with $$\mathbb P(G)=1$$ such that

$$
\forall\omega\in G,\quad \forall\varepsilon>0,\quad
\exists N=N(\omega,\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\qquad D_n(\omega)<\varepsilon.
$$

Equivalently, $$\mathbb P(\{\omega:X_n(\omega)\to X(\omega)\})=1$$.

</div>

This is [pointwise convergence]({{ '/writing/normed-space/#pointwise-and-uniform-convergence' | relative_url }}) on a single set of probability one. In particular, $$G$$ works for all tolerances, while the index $$N$$ may depend on both $$\omega$$ and $$\varepsilon$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Tail criterion for almost-sure convergence)</p>

Write $$D_N^*=\sup_{n\ge N}D_n$$, allowing the value $$+\infty$$. Then the following are equivalent:

1. $$X_n\xrightarrow{\mathrm{a.s.}}X$$.
2. $$D_N^*\downarrow0$$ almost surely as $$N\to\infty$$.
3. For every $$\varepsilon>0$$, $$\mathbb P(D_N^*>\varepsilon)\to0$$ as $$N\to\infty$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For every $$\varepsilon>0$$, $$\{D_N^*>\varepsilon\}=\bigcup_{n\ge N}\{D_n>\varepsilon\}$$. Each $$D_N^*$$ is therefore measurable. The quantities $$D_N^*(\omega)$$ decrease with $$N$$, so $$D^*=\inf_{N\ge1}D_N^*$$ is also measurable.
2. At each fixed $$\omega$$, if $$D_n(\omega)\to0$$, then for any $$\varepsilon>0$$ every sufficiently late error is at most $$\varepsilon/2$$. Thus $$D_N^*(\omega)\le\varepsilon/2$$ eventually. Conversely, $$0\le D_N(\omega)\le D_N^*(\omega)$$, so $$D_N^*(\omega)\to0$$ implies $$D_N(\omega)\to0$$. The pointwise convergence set is exactly $$\{D^*=0\}$$.
3. If $$D^*=0$$ almost surely, then for every $$\varepsilon>0$$, the events $$\{D_N^*>\varepsilon\}$$ decrease to a null event, because on $$\{D^*=0\}$$ the tail error eventually drops below $$\varepsilon$$. Continuity from above gives $$\mathbb P(D_N^*>\varepsilon)\to0$$.
4. Conversely, for every positive integer $$j$$ and every $$N$$, $$\{D^*>1/j\}\subseteq\{D_N^*>1/j\}$$. If the latter probabilities tend to zero, then $$\mathbb P(D^*>1/j)=0$$ for every $$j$$. Since $$\{D^*>0\}=\bigcup_{j\ge1}\{D^*>1/j\}$$, we obtain $$D^*=0$$ almost surely.

</details>

A useful sufficient condition is $$\sum_{n=1}^{\infty}\mathbb P(D_n>\varepsilon)<\infty$$ for every $$\varepsilon>0$$. The union bound gives

$$
\mathbb P(D_N^*>\varepsilon)
\le\sum_{n\ge N}\mathbb P(D_n>\varepsilon)\longrightarrow0,
$$

so the tail criterion applies. In particular, if $$\sum_n\mathbb E[D_n^p]<\infty$$ for some $$p\ge1$$, then $$\mathbb P(D_n>\varepsilon)\le\varepsilon^{-p}\mathbb E[D_n^p]$$ makes each of these probability series summable.

## Convergence in probability

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence in probability)</p>

Write $$X_n\xrightarrow{\mathbb P}X$$ if for every $$\varepsilon>0$$,

$$
\lim_{n\to\infty}\mathbb P(\lvert X_n-X\rvert>\varepsilon)=0.
$$

Equivalently, for every error tolerance $$\varepsilon>0$$ and every probability tolerance $$\eta>0$$, there exists $$N=N(\varepsilon,\eta)$$ such that $$\mathbb P(D_n>\varepsilon)<\eta$$ for every $$n\ge N$$.

</div>

For each fixed tolerance and every $$N$$, we have $$0\le\mathbb P(D_N>\varepsilon)\le\mathbb P(D_N^*>\varepsilon)$$. The tail criterion therefore gives

$$
X_n\xrightarrow{\mathrm{a.s.}}X\quad\Longrightarrow\quad X_n\xrightarrow{\mathbb P}X.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Truncated-error criterion)</p>

$$
X_n\xrightarrow{\mathbb P}X
\quad\Longleftrightarrow\quad
\mathbb E[\min\{1,D_n\}]\longrightarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$0<\delta<1$$. On $$\{D_n\le\delta\}$$ the truncated error is at most $$\delta$$, and on $$\{D_n>\delta\}$$ it is at most $$1$$. Thus

$$
\mathbb E[\min\{1,D_n\}]\le\delta+\mathbb P(D_n>\delta).
$$

Under convergence in probability, the upper limit of the expected truncated error is at most $$\delta$$ for every such $$\delta$$. Letting $$\delta\downarrow0$$ proves one direction. Conversely, for each $$\varepsilon>0$$ the truncated error is at least $$\min\{1,\varepsilon\}$$ whenever $$D_n>\varepsilon$$. It follows that

$$
\mathbb P(D_n>\varepsilon)
\le \frac{\mathbb E[\min\{1,D_n\}]}{\min\{1,\varepsilon\}}
\longrightarrow0.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Subsequence criterion)</p>

The sequence $$X_n$$ converges to $$X$$ in probability if and only if every subsequence has a further subsequence converging to $$X$$ almost surely.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$X_n\xrightarrow{\mathbb P}X$$ and fix any subsequence $$(X_{m_k})$$. Choose $$k_j>k_{j-1}$$ so that $$\mathbb P(D_{m_{k_j}}>2^{-j})<2^{-j}$$, which is possible because the probabilities at each fixed threshold tend to zero along $$(m_k)$$. For each fixed $$\varepsilon>0$$ choose $$J$$ such that $$2^{-j}\le\varepsilon$$ for $$j\ge J$$. Then

   $$
   \sum_{j\ge J}\mathbb P(D_{m_{k_j}}>\varepsilon)
   \le \sum_{j\ge J}\mathbb P(D_{m_{k_j}}>2^{-j})
   \le \sum_{j\ge J}2^{-j}<\infty.
   $$

   The summability condition for almost-sure convergence now applies to $$(X_{m_{k_j}})$$.
2. If convergence in probability fails, there are $$\varepsilon,\eta>0$$ such that for every $$N$$ there is an $$n\ge N$$ with $$\mathbb P(D_n>\varepsilon)\ge\eta$$. Recursively choose strictly increasing indices satisfying this lower bound. The bound persists along every further subsequence. Almost-sure convergence of any such subsequence to $$X$$ would give convergence in probability, contradicting the bound.

</details>

Limits in probability are unique up to almost-sure equality. If $$X_n\xrightarrow{\mathbb P}X$$ and $$X_n\xrightarrow{\mathbb P}Y$$, the triangle inequality gives

$$
\mathbb P(\lvert X-Y\rvert>\varepsilon)
\le \mathbb P(\lvert X-X_n\rvert>\varepsilon/2)
   +\mathbb P(\lvert X_n-Y\rvert>\varepsilon/2).
$$

Both terms tend to zero. Taking the union over thresholds $$\varepsilon=1/j$$ gives $$\mathbb P(X\ne Y)=0$$.

## Convergence in mean

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence in the pth mean)</p>

For $$1\le p<\infty$$ and $$X_n,X\in L^p(\Omega,\mathcal F,\mathbb P)$$, write $$X_n\xrightarrow{L^p}X$$ if

$$
\lVert X_n-X\rVert_p
=\bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{1/p}
\longrightarrow0.
$$

The case $$p=1$$ is **convergence in mean** or **in mean absolute error**. The case $$p=2$$ is **convergence in mean square**.

</div>

Explicitly, for each $$\eta>0$$ there is an $$N$$ such that $$\mathbb E[D_n^p]<\eta^p$$ for all $$n\ge N$$. This is convergence in the [Lebesgue norm]({{ '/writing/normed-space/#function-space' | relative_url }}), with random variables that agree almost surely representing the same element. The reverse triangle inequality gives

$$
\bigl\lvert\lVert X_n\rVert_p-\lVert X\rVert_p\bigr\rvert\le\lVert X_n-X\rVert_p.
$$

Thus the norms converge, and raising them to the power $$p$$ gives $$\mathbb E[\lvert X_n\rvert^p]\to\mathbb E[\lvert X\rvert^p]$$. For $$p=1$$, linearity of expectation and the integral triangle inequality also give $$\lvert\mathbb E[X_n]-\mathbb E[X]\rvert\le\mathbb E[D_n]\to0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Smaller moments and convergence in probability)</p>

For $$1\le q\le p<\infty$$, convergence in $$L^p$$ implies convergence in $$L^q$$. Convergence in $$L^p$$ also implies convergence in probability.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$q<p$$, apply Jensen's inequality to the concave function $$t\mapsto t^{q/p}$$ under the probability measure $$\mathbb P$$.

$$
\mathbb E[\lvert X_n-X\rvert^q]
=\mathbb E[(\lvert X_n-X\rvert^p)^{q/p}]
\le \bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{q/p}.
$$

Taking the $$q$$th root gives $$\lVert X_n-X\rVert_q\le\lVert X_n-X\rVert_p$$, with equality when $$q=p$$. For convergence in probability, the indicator of $$\{\lvert X_n-X\rvert>\varepsilon\}$$ is bounded by $$\lvert X_n-X\rvert^p/\varepsilon^p$$. Taking expectations gives Markov's inequality in the form

$$
\mathbb P(\lvert X_n-X\rvert>\varepsilon)
\le \frac{\mathbb E[\lvert X_n-X\rvert^p]}{\varepsilon^p}
\longrightarrow0.
$$

</details>

A domination hypothesis gives a useful converse under extra conditions. If $$X_n\to X$$ almost surely and $$\lvert X_n\rvert\le G$$ almost surely for all $$n$$ with $$G\in L^p$$, then $$\lvert X\rvert\le G$$ almost surely and $$\lvert X_n-X\rvert^p\le 2^pG^p$$. Apply the [dominated convergence theorem]({{ '/writing/lebesgue-integral/' | relative_url }}) to obtain $$X_n\xrightarrow{L^p}X$$. Under convergence in probability, first extract an almost-surely convergent subsequence to see that $$\lvert X\rvert\le G$$ almost surely. If the $$L^p$$ errors failed to tend to zero, there would be a subsequence with errors bounded below by a positive constant. The subsequence criterion gives a further almost-surely convergent subsequence, and dominated convergence makes its $$L^p$$ errors tend to zero.

## Convergence in distribution

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence in distribution)</p>

Let $$F_n(x)=\mathbb P(X_n\le x)$$ and $$F(x)=\mathbb P(X\le x)$$ denote the [CDFs]({{ '/writing/random-variable/#cumulative-distribution-function' | relative_url }}), using the probability measure of each variable. Write $$X_n\xrightarrow{d}X$$ if

$$
F_n(x)\longrightarrow F(x)\qquad
\text{for every }x\in\mathbb R\text{ satisfying }\mathbb P(X=x)=0.
$$

These are exactly the continuity points of $$F$$, since its jump at $$x$$ is $$F(x)-F(x^-)=\mathbb P(X=x)$$ and $$F$$ is right-continuous.

</div>

This is weak convergence of the laws $$\mu_{X_n}$$ to $$\mu_X$$. Suppose $$F$$ and $$H$$ are both candidate limiting CDFs. At any common continuity point $$t$$, the same numerical sequence $$F_n(t)$$ converges to both $$F(t)$$ and $$H(t)$$, so these values agree. Each CDF has at most countably many discontinuities by monotonicity. For an arbitrary $$x$$ we can therefore choose common continuity points $$t_j\downarrow x$$. Right continuity gives $$F(x)=\lim_j F(t_j)=\lim_j H(t_j)=H(x)$$. Hence the limit law is unique.

The continuity requirement matters even for constants. If $$X_n=1/n$$ and $$X=0$$, then $$F_{X_n}(x)\to F_X(x)$$ at every $$x\ne0$$. At the jump point $$0$$, however, $$F_{X_n}(0)=0$$ for every $$n$$ and $$F_X(0)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (From convergence in probability to convergence in distribution)</p>

If $$X_n\xrightarrow{\mathbb P}X$$, then $$X_n\xrightarrow{d}X$$. If $$c\in\mathbb R$$ is a constant, then $$X_n\xrightarrow{d}c$$ also implies $$X_n\xrightarrow{\mathbb P}c$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix a continuity point $$x$$ of $$F$$ and a tolerance $$\delta>0$$. If $$X\le x-\delta$$ and $$D_n\le\delta$$, then $$X_n\le X+\delta\le x$$. If $$X_n\le x$$ and $$D_n\le\delta$$, then $$X\le X_n+\delta\le x+\delta$$. These two bounds give

$$
\{X\le x-\delta\}\cap\{D_n\le\delta\}
\subseteq\{X_n\le x\}
\subseteq\{X\le x+\delta\}\cup\{D_n>\delta\}.
$$

Taking probabilities and writing $$r_n=\mathbb P(D_n>\delta)$$ yields

$$
F(x-\delta)-r_n\le F_n(x)\le F(x+\delta)+r_n.
$$

For fixed $$\delta>0$$, convergence in probability gives $$r_n\to0$$. Hence

$$
F(x-\delta)
\le\liminf_{n\to\infty}F_n(x)
\le\limsup_{n\to\infty}F_n(x)
\le F(x+\delta).
$$

Letting $$\delta\downarrow0$$, both outer terms tend to $$F(x)$$ by continuity at $$x$$, giving the desired CDF limit.

For the constant case, $$c-\varepsilon$$ and $$c+\varepsilon$$ are continuity points of the CDF of $$c$$. Therefore

$$
\mathbb P(\lvert X_n-c\rvert>\varepsilon)
\le F_{X_n}(c-\varepsilon)+1-F_{X_n}(c+\varepsilon)
\longrightarrow 0+1-1=0.
$$

</details>

## Implications and counterexamples

$$
\begin{array}{ccccc}
\text{Almost surely} & \Longrightarrow & \text{In probability} & \Longrightarrow & \text{In distribution}\\
&&\Uparrow\\
&& L^p\text{ convergence}
\end{array}
$$

Almost-sure convergence and $$L^p$$ convergence are incomparable in general. The following examples give explicit failures of the reverse implications.

### Almost surely, with a persistent mean error

Take $$\Omega=(0,1]$$ with Lebesgue probability measure and set $$X_n(\omega)=n\mathbf 1_{(0,1/n]}(\omega)$$. At every fixed $$\omega>0$$, we eventually have $$1/n<\omega$$, so $$X_n(\omega)=0$$ from then on. Yet

$$
\mathbb E[\lvert X_n\rvert]=n\cdot\frac1n=1,
\qquad
\mathbb E[\lvert X_n\rvert^p]=n^{p-1}.
$$

The event carrying the error gets rarer while the error on that event grows. This gives convergence to zero almost surely and in probability, with failure of $$L^p$$ convergence for every $$p\ge1$$.

Changing the height to $$\sqrt n$$ produces a sequence that converges in mean, since the mean absolute error is $$1/\sqrt n$$. Its mean-square error is always $$1$$. This gives a strict difference between mean and mean-square convergence.

### In every finite mean, with infinitely many errors

For each $$k\ge0$$, split $$[0,1)$$ into the $$2^k$$ intervals

$$
I_{k,j}=[j2^{-k},(j+1)2^{-k}),\qquad 0\le j<2^k.
$$

On $$[0,1)$$ with Lebesgue probability, define $$X_{2^k+j}=\mathbf 1_{I_{k,j}}$$. In each block, exactly one indicator equals $$1$$ at any fixed outcome. For $$n=2^k+j$$ we have $$\mathbb E[\lvert X_n\rvert^p]=2^{-k}\to0$$ for every finite $$p\ge1$$. Yet every outcome has an error of size $$1$$ in each block, and each block with $$k\ge1$$ also has a zero there. Thus the sequence converges to zero in every finite $$L^p$$ and in probability, while its values oscillate along every outcome.

### Same distribution, different values at every outcome

Let $$B$$ take values $$0$$ and $$1$$ with probability $$1/2$$ each. Put $$X_n=B$$ for all $$n$$ and $$X=1-B$$. All $$X_n$$ have the same CDF as $$X$$, so $$X_n\xrightarrow{d}X$$. On the common probability space, $$\lvert X_n-X\rvert=1$$ everywhere, so $$\mathbb P(\lvert X_n-X\rvert>1/2)=1$$ for every $$n$$. In this example the means coincide as well.

## Example — the sample mean

Let $$Y_1,Y_2,\ldots$$ be independent and identically distributed with mean $$m$$ and finite variance $$\sigma^2$$, and put $$\overline Y_n=n^{-1}\sum_{i=1}^n Y_i$$. Then $$\mathbb E[\overline Y_n]=m$$. Independence makes the cross-covariances zero, so

$$
\begin{aligned}
\mathbb E[(\overline Y_n-m)^2]
&=\operatorname{Var}(\overline Y_n)\\
&=\frac{1}{n^2}\sum_{i=1}^{n}\operatorname{Var}(Y_i)\\
&=\frac{\sigma^2}{n}\longrightarrow0.
\end{aligned}
$$

Thus $$\overline Y_n\xrightarrow{L^2}m$$, which gives the weak law $$\overline Y_n\xrightarrow{\mathbb P}m$$ under these assumptions. The strong law gives the almost-sure limit. For $$\sigma>0$$, the central limit theorem describes a different quantity, the rescaled error $$\sqrt n(\overline Y_n-m)/\sigma$$, whose distribution tends to the standard normal law.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
