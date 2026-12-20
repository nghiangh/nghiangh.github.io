---
title: Central Limit Theorem
slug: central-limit-theorem
topics: [probability]
order: 110
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

The [law of large numbers]({{ '/writing/probability/law-of-large-numbers/' | relative_url }}) says that a sample mean approaches the population mean. The central limit theorem describes the fluctuations that remain when we magnify the difference by $$\sqrt n$$. These two laws draw the important concepts and fundamentals for statistics, which has lots of applications in machine learning and modern sciences.

## Partial sums and the fluctuation scale

Let $$X_1,X_2,\ldots$$ be independent and identically distributed (IID) real-valued random variables with mean $$\mu$$ and finite, positive variance $$\sigma^2$$. Write

$$
S_n=\sum_{j=1}^n X_j,\qquad \bar X_n=\frac{S_n}{n}.
$$

Linearity gives $$\mathbb E[S_n]=n\mu$$. Independence makes each cross term $$\mathbb E[(X_j-\mu)(X_k-\mu)]$$ vanish for $$j\ne k$$, so expanding the square gives $$\operatorname{Var}(S_n)=n\sigma^2$$. Consequently, $$\mathbb E[\bar X_n]=\mu$$ and $$\operatorname{Var}(\bar X_n)=\sigma^2/n$$. The sum and the mean therefore have the same standardized version,

$$
Z_n=\frac{S_n-n\mu}{\sigma\sqrt n}
=\frac{\bar X_n-\mu}{\sigma/\sqrt n}.
$$

Each $$Z_n$$ has mean zero and variance one. The weak law gives $$\bar X_n\xrightarrow{\mathbb P}\mu$$, while the CLT describes the law of $$Z_n$$ on the fluctuation scale $$\sigma/\sqrt n$$.

## The classical central limit theorem

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Lindeberg–Lévy central limit theorem)</p>

For IID real-valued $$X_1,X_2,\ldots$$ with common mean $$\mu$$ and $$0<\sigma^2=\operatorname{Var}(X_1)<\infty$$,

$$
\frac{S_n-n\mu}{\sigma\sqrt n}
=\frac{\sqrt n(\bar X_n-\mu)}{\sigma}
\xrightarrow{d} Z,\qquad Z\sim\mathcal N(0,1).
$$

Equivalently, for every $$z\in\mathbb R$$,

$$
\lim_{n\to\infty}\mathbb P\!\left(\frac{S_n-n\mu}{\sigma\sqrt n}\le z\right)
=\Phi(z),\qquad
\Phi(z)=\int_{-\infty}^z\frac{e^{-u^2/2}}{\sqrt{2\pi}}\,du.
$$

</div>

The [CDF formulation of convergence in distribution]({{ '/writing/probability/convergence-of-random-variables/#convergence-in-distribution' | relative_url }}) asks for convergence at each continuity point of the limiting CDF. Here that means every real $$z$$ because $$\Phi$$ is continuous. The input law may be discrete, absolutely continuous, or mixed. When $$\sigma^2=0$$, each $$X_j=\mu$$ almost surely and the centered sums are zero.

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Put $$Y_j=(X_j-\mu)/\sigma$$ and let $$\varphi(t)=\mathbb E[e^{itY_1}]$$. Then $$\mathbb E[Y_1]=0$$ and $$\mathbb E[Y_1^2]=1$$. By the scaling and independent-sum rules from [Expectation]({{ '/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}),

$$
Z_n=\frac{Y_1+\cdots+Y_n}{\sqrt n},
\qquad
\varphi_{Z_n}(t)=\bigl[\varphi(t/\sqrt n)\bigr]^n.
$$

The moment formulas give $$\varphi(0)=1$$, $$\varphi'(0)=0$$, and $$\varphi''(0)=-1$$. Apply Taylor's theorem at zero to the real and imaginary parts of $$\varphi$$. For each fixed $$t$$ this gives

$$
\varphi(u)=1-\frac{u^2}{2}+o(u^2),
\qquad
\varphi(t/\sqrt n)=1-\frac{t^2}{2n}+o(1/n).
$$

The elementary limit $$(1-t^2/(2n))^n\to e^{-t^2/2}$$ gives the desired limit for $$[\varphi(t/\sqrt n)]^n$$. Indeed, both $$a=\varphi(t/\sqrt n)$$ and $$b=1-t^2/(2n)$$ have modulus at most one for large $$n$$, so factoring $$a^n-b^n$$ gives $$\lvert a^n-b^n\rvert\le n\lvert a-b\rvert\to0$$.

The limit $$e^{-t^2/2}$$ is the characteristic function of $$\mathcal N(0,1)$$. By [Lévy's continuity theorem]({{ '/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}), $$Z_n\xrightarrow{d}\mathcal N(0,1)$$.

</details>

The linear term vanishes because the summands were centered, and the quadratic term is fixed by their variance. At $$t/\sqrt n$$ each factor differs from $$1$$ by order $$1/n$$, so the product of $$n$$ such factors retains a nontrivial limit. The proof does not require a density or a moment generating function.

## Normal approximations for sums and means

The CLT motivates approximating $$S_n$$ by a normal law with mean $$n\mu$$ and variance $$n\sigma^2$$, and approximating $$\bar X_n$$ by a normal law with mean $$\mu$$ and variance $$\sigma^2/n$$. To approximate an interval probability, standardize both endpoints. For example,

$$
\mathbb P(a\le S_n\le b)
\approx
\Phi\!\left(\frac{b-n\mu}{\sigma\sqrt n}\right)
-
\Phi\!\left(\frac{a-n\mu}{\sigma\sqrt n}\right).
$$

The CLT gives a limiting statement for the standardized law. The error at a particular sample size depends on the input law and the event being approximated.

<details class="math-proof" markdown="block">
<summary>Example: A sum of uniform observations</summary>

For IID $$X_j\sim\operatorname{Unif}(0,1)$$, the mean is $$1/2$$ and the variance is $$1/12$$. At $$n=48$$ the sum has mean $$24$$ and standard deviation $$\sqrt{48/12}=2$$. Hence

$$
\mathbb P(20\le S_{48}\le28)
=\mathbb P(-2\le Z_{48}\le2)
\approx\Phi(2)-\Phi(-2)
\approx0.9545.
$$

Expressed in terms of the sample mean, this is the same approximation for $$\mathbb P(5/12\le\bar X_{48}\le7/12)$$.

</details>

### Binomial approximation and continuity correction

If $$X_j$$ are IID Bernoulli variables with success probability $$p\in(0,1)$$, then $$S_n\sim\operatorname{Bin}(n,p)$$. Each $$X_j$$ has mean $$p$$ and variance $$p(1-p)$$, so

$$
\frac{S_n-np}{\sqrt{np(1-p)}}\xrightarrow{d}\mathcal N(0,1).
$$

To approximate $$\mathbb P(j\le S_n\le k)$$ for integers $$j\le k$$, cover each integer by a unit interval centered on it. Since $$S_n$$ is integer valued, the event is exactly $$\{j-\tfrac12<S_n<k+\tfrac12\}$$. Applying the normal approximation at the shifted endpoints is the **continuity correction**,

$$
\mathbb P(j\le S_n\le k)
\approx
\Phi\!\left(\frac{k+1/2-np}{\sqrt{np(1-p)}}\right)
-
\Phi\!\left(\frac{j-1/2-np}{\sqrt{np(1-p)}}\right).
$$

<details class="math-proof" markdown="block">
<summary>Example: A binomial interval</summary>

For $$S_{100}\sim\operatorname{Bin}(100,0.3)$$, the mean is $$30$$ and the variance is $$21$$. To estimate $$\mathbb P(25\le S_{100}\le35)$$, use the endpoints $$24.5$$ and $$35.5$$. The approximation is

$$
\Phi\!\left(\frac{5.5}{\sqrt{21}}\right)
-\Phi\!\left(-\frac{5.5}{\sqrt{21}}\right)
\approx0.7699.
$$

The exact expression $$\sum_{k=25}^{35}\binom{100}{k}(0.3)^k(0.7)^{100-k}$$ is about $$0.7704$$.

</details>

## Replacing the population standard deviation

In a sample, $$\sigma$$ may be unknown. We can substitute the sample standard deviation when it consistently estimates $$\sigma$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Corollary</span> (CLT for the studentized sample mean)</p>

Under the assumptions of the classical CLT, define the sample variance for $$n\ge2$$ by

$$
s_n^2=\frac1{n-1}\sum_{j=1}^n(X_j-\bar X_n)^2.
$$

Then $$s_n\xrightarrow{\mathbb P}\sigma$$ and

$$
\frac{\sqrt n(\bar X_n-\mu)}{s_n}\xrightarrow{d}\mathcal N(0,1),
$$

where the statistic is set to zero on the event $$\{s_n=0\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Expanding the sample variance around $$\mu$$ gives

$$
s_n^2=\frac{n}{n-1}
\left(\frac1n\sum_{j=1}^n (X_j-\mu)^2-(\bar X_n-\mu)^2\right).
$$

The law of large numbers applies to the IID squared deviations because their mean is $$\sigma^2<\infty$$. Their sample mean tends to $$\sigma^2$$ in probability, and $$(\bar X_n-\mu)^2$$ tends to zero in probability. Thus $$s_n^2\xrightarrow{\mathbb P}\sigma^2$$, and continuity of the square root gives $$s_n\xrightarrow{\mathbb P}\sigma$$.

Since $$\sigma>0$$, the ratio $$\sigma/s_n$$ tends to $$1$$ in probability when extended by zero on $$\{s_n=0\}$$. Indeed, the probability that $$s_n$$ falls below $$\sigma/2$$ tends to zero, and on the remaining event the reciprocal is continuous at $$\sigma$$. The statistic is the product of this extended ratio and $$Z_n$$. Apply [Slutsky's theorem]({{ '/writing/probability/convergence-of-random-variables/#continuous-mapping-and-slutskys-theorem' | relative_url }}) to conclude.

</details>

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
