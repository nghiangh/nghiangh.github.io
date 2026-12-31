---
title: "t-Student and Noncentral t-Student Distributions"
slug: student-t-distribution
topics: [statistics]
order: 60
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

When sampling from a normal population with unknown standard deviation $$\sigma$$, we can standardize the sample mean using the sample standard deviation $$S$$. Since $$S$$ varies from sample to sample, the ratio has a different distribution from the standard normal. Centering at the true mean gives the $$t$$-Student distribution. Centering at a hypothesized value that differs from the true mean gives the noncentral $$t$$-Student distribution. These two laws determine the rejection threshold and the probability of rejection under a specific alternative, respectively.

## The t-Student distribution {#student-t-distribution}

### Definition and representation {#student-t-definition}

Write $$\phi$$ and $$\Phi$$ for the standard normal density and distribution function. We use $$\nu$$ for the degrees of freedom. Throughout, $$V$$ has the [chi-squared distribution]({{ '/writing/statistics/chi-distribution/#central-chi-square-distribution' | relative_url }}) with $$\nu$$ degrees of freedom, and $$g_\nu$$ denotes its density.

$$
g_\nu(v)=\frac{v^{\nu/2-1}e^{-v/2}}{2^{\nu/2}\Gamma(\nu/2)},
\qquad v>0.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (t-Student distribution)</p>

Let $$\nu>0$$ and let $$Z\sim\mathcal N(0,1)$$ and $$V\sim\chi_\nu^2$$ be independent. Then

$$
T_\nu=\frac{Z}{\sqrt{V/\nu}}
$$

has the **$$t$$-Student distribution with $$\nu$$ degrees of freedom**, written $$T_\nu\sim t_\nu$$.

</div>

Student was William Sealy Gosset's pseudonym. The definition applies to every $$\nu>0$$. For a normal sample of size $$n$$, the usual degrees of freedom are $$\nu=n-1$$ because the deviations from the sample mean sum to zero.

### Density and shape {#student-t-density}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Density of the t-Student distribution)</p>

If $$T_\nu\sim t_\nu$$, its density $$f_\nu$$ is

$$
f_\nu(x)=
\frac{\Gamma((\nu+1)/2)}{\sqrt{\nu\pi}\,\Gamma(\nu/2)}
\left(1+\frac{x^2}{\nu}\right)^{-(\nu+1)/2},
\qquad x\in\mathbb R.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Given $$V=v>0$$, the variable $$T_\nu$$ is $$Z$$ multiplied by the constant $$\sqrt{\nu/v}$$. The change of variable $$z=x\sqrt{v/\nu}$$ gives the conditional density

$$
f_{T_\nu\mid V=v}(x)
=\sqrt{\frac v\nu}\,\phi\!\left(x\sqrt{\frac v\nu}\right)
=\sqrt{\frac{v}{2\pi\nu}}\,e^{-vx^2/(2\nu)}.
$$

Multiply the conditional density by $$g_\nu(v)$$ and integrate over $$v$$.

$$
\begin{aligned}
f_\nu(x)
&=\int_0^\infty f_{T_\nu\mid V=v}(x)\,g_\nu(v)\,dv\\
&=\frac{1}{2^{(\nu+1)/2}\sqrt{\pi\nu}\,\Gamma(\nu/2)}
  \int_0^\infty v^{(\nu+1)/2-1}
  \exp\!\left[-\frac{1+x^2/\nu}{2}v\right]\,dv.
\end{aligned}
$$

For $$a,b>0$$, the substitution $$u=bv$$ in the definition of the [gamma function]({{ '/writing/statistics/gamma-distribution/#the-gamma-function' | relative_url }}) gives

$$
\int_0^\infty v^{a-1}e^{-bv}\,dv=b^{-a}\Gamma(a).
$$

Set $$a=(\nu+1)/2$$ and $$b=(1+x^2/\nu)/2$$, then cancel the powers of $$2$$ to obtain the density.

</details>

Since $$f_\nu(-x)=f_\nu(x)$$ and the density is positive on the real line, the unique median is $$0$$. To find the mode and inflection points, set $$L(x)=\log f_\nu(x)$$.

$$
\begin{aligned}
L'(x)&=-\frac{(\nu+1)x}{\nu+x^2},\\
L''(x)&=-\frac{(\nu+1)(\nu-x^2)}{(\nu+x^2)^2},\\
\frac{f_\nu''(x)}{f_\nu(x)}
&=L''(x)+[L'(x)]^2
=\frac{(\nu+1)\bigl((\nu+2)x^2-\nu\bigr)}{(\nu+x^2)^2}.
\end{aligned}
$$

The sign of $$L'(x)$$ shows that the density increases for $$x<0$$ and decreases for $$x>0$$, so the mode is $$0$$. The second derivative changes sign at $$x=\pm\sqrt{\nu/(\nu+2)}$$. The density is concave between these points and convex outside them.

Let $$c_\nu=\Gamma((\nu+1)/2)/(\sqrt{\nu\pi}\,\Gamma(\nu/2))$$. As $$\lvert x\rvert\to\infty$$,

$$
\lvert x\rvert^{\nu+1}f_\nu(x)
=c_\nu\left(\frac{x^2}{1+x^2/\nu}\right)^{(\nu+1)/2}
\longrightarrow c_\nu\nu^{(\nu+1)/2}.
$$

The density decays as a power, giving heavier tails than the standard normal, whose density decays as $$e^{-x^2/2}$$. The ratio representation explains this behavior. When $$V$$ is close to zero, the small denominator magnifies the size of $$Z$$.

### Distribution function and quantiles {#student-t-cdf-and-quantiles}

Write $$F_\nu(x)=\mathbb P(T_\nu\le x)$$. By symmetry, $$F_\nu(-x)=1-F_\nu(x)$$. To evaluate the upper tail for $$x\ge0$$, use the **regularized incomplete beta function**. For $$a,b>0$$ and $$0\le z\le1$$, set

$$
I_z(a,b)=\frac{\displaystyle\int_0^z u^{a-1}(1-u)^{b-1}\,du}
{\displaystyle\int_0^1 u^{a-1}(1-u)^{b-1}\,du}.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Upper tail of the t-Student distribution)</p>

For $$x\ge0$$,

$$
1-F_\nu(x)
=\frac12I_{\nu/(\nu+x^2)}\!\left(\frac{\nu}{2},\frac12\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

In the integral $$\int_x^\infty f_\nu(t)\,dt$$ for $$x\ge0$$, set $$u=\nu/(\nu+t^2)$$. For $$t>0$$,

$$
1+\frac{t^2}{\nu}=\frac1u,\qquad
t=\sqrt{\nu}\sqrt{\frac{1-u}{u}},\qquad
dt=-\frac{\sqrt{\nu}}{2u^{3/2}\sqrt{1-u}}\,du.
$$

As $$t$$ increases from $$x$$ to $$+\infty$$, the variable $$u$$ decreases from $$z=\nu/(\nu+x^2)$$ to zero. Reversing the integration limits gives

$$
1-F_\nu(x)
=\frac{c_\nu\sqrt{\nu}}{2}
\int_0^z u^{\nu/2-1}(1-u)^{-1/2}\,du.
$$

At $$x=0$$, symmetry gives $$1-F_\nu(0)=1/2$$ and the upper limit is $$z=1$$. Taking the ratio of the two tail probabilities cancels the constant and yields the expression in terms of $$I_z$$.

</details>

Since $$f_\nu(x)>0$$, for every $$p\in(0,1)$$ there is a unique quantile $$q_{\nu,p}$$ satisfying $$F_\nu(q_{\nu,p})=p$$. Symmetry gives $$q_{\nu,1-p}=-q_{\nu,p}$$, so the interval from $$-q_{\nu,1-\alpha/2}$$ to $$q_{\nu,1-\alpha/2}$$ contains probability $$1-\alpha$$.

### Existence of moments {#student-t-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Absolute moments of the t-Student distribution)</p>

For $$q\ge0$$, the moment $$\mathbb E[\lvert T_\nu\rvert^q]$$ is finite if and only if $$q<\nu$$. In that case,

$$
\mathbb E[\lvert T_\nu\rvert^q]
=\frac{\nu^{q/2}\Gamma((q+1)/2)\,\Gamma((\nu-q)/2)}
       {\sqrt{\pi}\,\Gamma(\nu/2)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Independence of $$Z$$ and $$V$$ lets us factor the expectation of the nonnegative product.

$$
\mathbb E[\lvert T_\nu\rvert^q]
=\nu^{q/2}\mathbb E[\lvert Z\rvert^q]\,\mathbb E[V^{-q/2}].
$$

Compute the numerator moment using the symmetry of the normal density and the substitution $$u=z^2/2$$.

$$
\begin{aligned}
\mathbb E[\lvert Z\rvert^q]
&=\frac{2}{\sqrt{2\pi}}\int_0^\infty z^q e^{-z^2/2}\,dz\\
&=\frac{2^{q/2}}{\sqrt{\pi}}\int_0^\infty
u^{(q+1)/2-1}e^{-u}\,du\\
&=\frac{2^{q/2}\Gamma((q+1)/2)}{\sqrt{\pi}}.
\end{aligned}
$$

For the denominator, multiply the chi-squared density by $$v^{-q/2}$$.

$$
\mathbb E[V^{-q/2}]
=\frac{1}{2^{\nu/2}\Gamma(\nu/2)}
\int_0^\infty v^{(\nu-q)/2-1}e^{-v/2}\,dv.
$$

The exponential factor gives convergence at $$+\infty$$. Near zero, the integral converges exactly when the power of $$v$$ exceeds $$-1$$, equivalently $$q<\nu$$. In that case, substituting $$v=2u$$ gives

$$
\mathbb E[V^{-q/2}]
=2^{-q/2}\frac{\Gamma((\nu-q)/2)}{\Gamma(\nu/2)}.
$$

Substitute both moments into the original product.

</details>

**Mean and variance.** For $$\nu>1$$, integrability and symmetry give $$\mathbb E[T_\nu]=0$$. For $$0<\nu\le1$$, both the positive and negative parts have infinite expectation, so the mean of $$T_\nu$$ is undefined. For $$\nu>2$$, applying $$\Gamma(a+1)=a\Gamma(a)$$ gives

$$
\operatorname{Var}(T_\nu)=\mathbb E[T_\nu^2]
=\frac{\nu}{2}\frac{\Gamma((\nu-2)/2)}{\Gamma(\nu/2)}
=\frac{\nu}{\nu-2}.
$$

For $$1<\nu\le2$$, the mean is zero and the variance is infinite. For $$0<\nu\le1$$, the variance is undefined because the mean is undefined.

**Higher moments.** For integer $$k\ge1$$ with $$2k<\nu$$, apply the gamma recurrence $$k$$ times to each gamma ratio in the moment of order $$2k$$.

$$
\begin{aligned}
\frac{\Gamma(k+1/2)}{\Gamma(1/2)}
&=2^{-k}\prod_{j=1}^k (2j-1),\\
\frac{\Gamma(\nu/2-k)}{\Gamma(\nu/2)}
&=\frac{2^k}{\prod_{j=1}^k(\nu-2j)},\\
\mathbb E[T_\nu^{2k}]
&=\nu^k\prod_{j=1}^k\frac{2j-1}{\nu-2j}.
\end{aligned}
$$

Odd moments are zero when their order is below $$\nu$$. At odd orders at least $$\nu$$, both positive and negative parts have infinite expectation. The skewness is zero for $$\nu>3$$. For $$\nu>4$$, divide the fourth moment by the squared variance and subtract $$3$$ to obtain the excess kurtosis.

$$
\frac{\mathbb E[T_\nu^4]}{\operatorname{Var}(T_\nu)^2}-3
=\frac{3\nu^2}{(\nu-2)(\nu-4)}
  \frac{(\nu-2)^2}{\nu^2}-3
=\frac{6}{\nu-4}.
$$

### The Cauchy case and the normal limit {#student-t-special-cases-and-limit}

When $$\nu=1$$, substituting $$\Gamma(1)=1$$ and $$\Gamma(1/2)=\sqrt\pi$$ into the density gives $$f_1(x)=1/(\pi(1+x^2))$$. This is the standard Cauchy density, with distribution function $$F_1(x)=1/2+\arctan(x)/\pi$$.

At the other end, as $$\nu\to\infty$$, $$T_\nu$$ converges in distribution to $$\mathcal N(0,1)$$. Indeed, for $$V_\nu\sim\chi_\nu^2$$ we have $$\mathbb E[V_\nu/\nu]=1$$ and $$\operatorname{Var}(V_\nu/\nu)=2/\nu$$. For every $$\varepsilon>0$$, Chebyshev's inequality gives

$$
\mathbb P\!\left(\left\lvert\frac{V_\nu}{\nu}-1\right\rvert>\varepsilon\right)
\le \frac{2}{\nu\varepsilon^2}\longrightarrow 0.
$$

Thus $$V_\nu/\nu\to1$$ in probability. Taking the square root and applying Slutsky's theorem to the ratio with a standard normal numerator gives $$T_\nu\xrightarrow{d}\mathcal N(0,1)$$. Since the standard normal distribution function is continuous and strictly increasing, $$q_{\nu,p}\to\Phi^{-1}(p)$$ for every $$p\in(0,1)$$.

For integer $$\nu$$, construct all the $$V_\nu$$ on the same probability space by setting $$V_\nu=\sum_{j=1}^\nu Z_j^2$$, where the standard normals $$Z_j$$ are mutually independent and independent of $$Z$$. The strong law of large numbers gives $$V_\nu/\nu\to1$$ a.s. because $$\mathbb E[Z_j^2]=1$$. Under this construction, $$Z/\sqrt{V_\nu/\nu}\to Z$$ a.s.

## The noncentral t-Student distribution {#noncentral-t-distribution}

### Definition and role of the noncentrality parameter {#noncentral-t-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Noncentral t-Student distribution)</p>

Let $$\nu>0$$, $$\delta\in\mathbb R$$, and let $$Z\sim\mathcal N(0,1)$$ and $$V\sim\chi_\nu^2$$ be independent. Then

$$
T_{\nu,\delta}=\frac{Z+\delta}{\sqrt{V/\nu}}
$$

has the **noncentral $$t$$-Student distribution with $$\nu$$ degrees of freedom and noncentrality parameter $$\delta$$**, written $$t_\nu(\delta)$$.

</div>

The parameter $$\delta$$ is the mean of the numerator and can be negative, zero, or positive. When the same $$Z$$ and $$V$$ are used, changing $$\delta$$ produces the random shift

$$
T_{\nu,\delta}-T_{\nu,0}=\frac{\delta}{\sqrt{V/\nu}}.
$$

For $$\delta_2>\delta_1$$, this construction gives $$T_{\nu,\delta_2}>T_{\nu,\delta_1}$$ a.s., so $$F_{\nu,\delta_2}(x)\le F_{\nu,\delta_1}(x)$$ for all $$x$$. Replacing $$Z$$ with $$-Z$$ and using standard normal symmetry gives $$-T_{\nu,\delta}\overset{d}=T_{\nu,-\delta}$$ and hence $$F_{\nu,-\delta}(x)=1-F_{\nu,\delta}(-x)$$. At zero, since the denominator is positive a.s.,

$$
F_{\nu,\delta}(0)=\mathbb P(Z+\delta\le0)=\Phi(-\delta).
$$

For instance, when $$\delta=1$$, the probability that the ratio is positive is about $$0.8413$$ for every $$\nu>0$$. The probability of exceeding a positive threshold also depends on $$\nu$$.

### Distribution function, density, and quantiles {#noncentral-t-cdf-and-density}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Distribution function and density of the noncentral t-Student)</p>

$$
\begin{aligned}
F_{\nu,\delta}(x)
&=\int_0^\infty
\Phi\!\left(x\sqrt{\frac v\nu}-\delta\right)g_\nu(v)\,dv,\\
f_{\nu,\delta}(x)
&=\int_0^\infty
\sqrt{\frac v\nu}\,
\phi\!\left(x\sqrt{\frac v\nu}-\delta\right)g_\nu(v)\,dv,
\qquad x\in\mathbb R.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$V=v>0$$. Since $$Z$$ is independent of $$V$$ and $$\sqrt{v/\nu}>0$$,

$$
\begin{aligned}
\mathbb P(T_{\nu,\delta}\le x\mid V=v)
&=\mathbb P\!\left(Z+\delta\le x\sqrt{v/\nu}\right)\\
&=\Phi\!\left(x\sqrt{v/\nu}-\delta\right).
\end{aligned}
$$

Averaging over $$V$$ gives the distribution function. The derivative of the conditional distribution function with respect to $$x$$ is $$\sqrt{v/\nu}\,\phi(x\sqrt{v/\nu}-\delta)$$. This expression is bounded by $$\sqrt{v/(2\pi\nu)}$$, which has finite expectation because $$\mathbb E[\sqrt V]\le\sqrt{\mathbb E[V]}=\sqrt\nu$$. Therefore differentiation under the integral gives the density.

</details>

The density is positive on $$\mathbb R$$, so the quantile at level $$p\in(0,1)$$ is the unique solution of $$F_{\nu,\delta}(x)=p$$. It can be computed by numerical integration over $$v$$ and root-finding in $$x$$. For a very small upper-tail probability, integrating $$\Phi(\delta-x\sqrt{v/\nu})$$ against $$g_\nu(v)$$ evaluates the exceedance probability directly.

### Moments, mean, and variance {#noncentral-t-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of the noncentral t-Student)</p>

For $$q\ge0$$, $$\mathbb E[\lvert T_{\nu,\delta}\rvert^q]<\infty$$ if and only if $$q<\nu$$. Set $$A_\nu=\sqrt{\nu/2}\,\Gamma((\nu-1)/2)/\Gamma(\nu/2)$$ for $$\nu>1$$. Then

$$
\begin{aligned}
\mathbb E[T_{\nu,\delta}]
&=\delta A_\nu &&(\nu>1),\\
\mathbb E[T_{\nu,\delta}^2]
&=(1+\delta^2)\frac{\nu}{\nu-2} &&(\nu>2),\\
\operatorname{Var}(T_{\nu,\delta})
&=(1+\delta^2)\frac{\nu}{\nu-2}-\delta^2 A_\nu^2 &&(\nu>2).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

As in the central case, independence gives

$$
\mathbb E[\lvert T_{\nu,\delta}\rvert^q]
=\nu^{q/2}\mathbb E[\lvert Z+\delta\rvert^q]\,\mathbb E[V^{-q/2}].
$$

The numerator's absolute moment is finite and positive for every $$q\ge0$$. The factor $$\mathbb E[V^{-q/2}]$$ is finite exactly when $$q<\nu$$. Since $$\mathbb E[Z+\delta]=\delta$$ and $$\mathbb E[(Z+\delta)^2]=1+\delta^2$$, substituting $$q=1$$ and $$q=2$$ into the formula for $$\mathbb E[V^{-q/2}]$$ gives

$$
\begin{aligned}
\mathbb E[T_{\nu,\delta}]
&=\sqrt\nu\,\delta\,\mathbb E[V^{-1/2}]
 =\delta\sqrt{\frac{\nu}{2}}\,\frac{\Gamma((\nu-1)/2)}{\Gamma(\nu/2)},\\
\mathbb E[T_{\nu,\delta}^2]
&=\nu(1+\delta^2)\mathbb E[V^{-1}]
 =\frac{\nu}{2}(1+\delta^2)\frac{\Gamma(\nu/2-1)}{\Gamma(\nu/2)}
 =(1+\delta^2)\frac{\nu}{\nu-2}.
\end{aligned}
$$

Subtract the squared mean from the second moment to obtain the variance.

</details>

For $$0<\nu\le1$$, the mean is undefined. The positive and negative parts of $$Z+\delta$$ both have positive, finite expectations. After multiplication by $$\sqrt{\nu/V}$$, both expectations become infinite because $$\mathbb E[V^{-1/2}]=+\infty$$. For $$1<\nu\le2$$, the mean is finite and the variance is infinite.

For integer orders $$1\le m<\nu$$, we can also compute the raw moment of order $$m$$. Expand $$(Z+\delta)^m$$ using the binomial theorem. Odd moments of $$Z$$ vanish, and the even moments satisfy $$\mathbb E[Z^{2j}]=(2j)!/(2^j j!)$$. Thus

$$
\begin{aligned}
\mathbb E[T_{\nu,\delta}^{m}]
&=\nu^{m/2}\mathbb E[V^{-m/2}]\mathbb E[(Z+\delta)^m]\\
&=\left(\frac{\nu}{2}\right)^{m/2}
  \frac{\Gamma((\nu-m)/2)}{\Gamma(\nu/2)}
  \sum_{j=0}^{\lfloor m/2\rfloor}
  \binom{m}{2j}\delta^{m-2j}\frac{(2j)!}{2^j j!}.
\end{aligned}
$$

### Transforms, the normal limit, and the F distribution {#noncentral-t-transforms-and-related-laws}

Neither the central nor the noncentral family has a finite moment generating function on a neighborhood of zero. To see why, take $$s\in\mathbb R$$ and use the moment generating function of the conditional normal distribution given $$V=v$$.

$$
\mathbb E[e^{sT_{\nu,\delta}}\mid V=v]
=\exp\!\left(s\delta\sqrt{\frac\nu v}+\frac{s^2\nu}{2v}\right).
$$

If $$s\ne0$$, then as $$v\downarrow0$$ the term $$s^2\nu/(2v)$$ grows faster than the absolute size of the term containing $$\delta$$. For sufficiently small $$v$$, the sum is at least $$s^2\nu/(4v)$$. Integrating $$\exp(s^2\nu/(4v))\,g_\nu(v)$$ near zero gives $$+\infty$$, since this exponential grows faster than any power of $$1/v$$. The characteristic function still exists for every $$s\in\mathbb R$$. Averaging the conditional characteristic function gives

$$
\mathbb E[e^{isT_{\nu,\delta}}]
=\int_0^\infty
\exp\!\left(is\delta\sqrt{\frac\nu v}-\frac{s^2\nu}{2v}\right)g_\nu(v)\,dv.
$$

**Normal limit.** For fixed $$\delta$$, since $$V_\nu/\nu\to1$$ in probability, Slutsky's theorem gives $$T_{\nu,\delta}\xrightarrow{d}\mathcal N(\delta,1)$$ as $$\nu\to\infty$$.

**Squaring the ratio.** Since $$(Z+\delta)^2\sim\chi_1^2(\delta^2)$$ and is independent of $$V$$, we have

$$
T_{\nu,\delta}^2=\frac{(Z+\delta)^2/1}{V/\nu}.
$$

This is the noncentral $$F$$ distribution with degrees of freedom $$1,\nu$$ and noncentrality parameter $$\delta^2$$. When $$\delta=0$$, the square of a $$t_\nu$$ variable has the central $$F_{1,\nu}$$ distribution.

## From a normal sample to confidence intervals and t tests {#normal-sample-and-t-tests}

### The ratio of sample mean to sample standard error {#normal-sample-t-statistic}

Let $$X_1,\ldots,X_n$$ be an independent sample from $$\mathcal N(\mu,\sigma^2)$$ with $$n\ge2$$ and $$\sigma>0$$. Set

$$
\bar X=\frac1n\sum_{i=1}^n X_i,\qquad
S^2=\frac1{n-1}\sum_{i=1}^n(X_i-\bar X)^2.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Distribution of the one-sample t statistic)</p>

For a reference value $$\mu_0\in\mathbb R$$, the statistic $$T_0=\sqrt n(\bar X-\mu_0)/S$$ satisfies

$$
T_0\sim t_{n-1}(\delta),
\qquad
\delta=\frac{\sqrt n(\mu-\mu_0)}{\sigma}.
$$

In particular, when $$\mu=\mu_0$$, we have $$T_0\sim t_{n-1}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$Y_i=(X_i-\mu)/\sigma$$ and $$\boldsymbol Y=(Y_1,\ldots,Y_n)^\top$$. Choose an orthonormal basis whose first vector is $$\boldsymbol u_1=n^{-1/2}(1,\ldots,1)^\top$$, and let $$U_j=\boldsymbol u_j^\top\boldsymbol Y$$ be coordinate $$j$$. The orthonormal change of basis preserves the $$\mathcal N_n(\boldsymbol 0,I_n)$$ distribution, so the coordinates $$U_j$$ are independent standard normals. The first coordinate is

$$
U_1=\frac{1}{\sqrt n}\sum_{i=1}^nY_i
=\frac{\sqrt n(\bar X-\mu)}{\sigma}.
$$

The projection onto $$\boldsymbol u_1$$ has each entry equal to $$\bar Y=(\bar X-\mu)/\sigma$$. The squared norm of the residual equals the sum of squares of the remaining coordinates, as in the [normal sample variance result]({{ '/writing/statistics/chi-distribution/#normal-sample-variance' | relative_url }}).

$$
V=\sum_{j=2}^n U_j^2
=\sum_{i=1}^n(Y_i-\bar Y)^2
=\frac{(n-1)S^2}{\sigma^2}
\sim\chi_{n-1}^2.
$$

Because $$V$$ depends only on $$U_2,\ldots,U_n$$, it is independent of $$U_1$$. Splitting $$\bar X-\mu_0=(\bar X-\mu)+(\mu-\mu_0)$$ gives

$$
T_0
=\frac{\sqrt n(\bar X-\mu)/\sigma+\sqrt n(\mu-\mu_0)/\sigma}{S/\sigma}
=\frac{U_1+\delta}{\sqrt{V/(n-1)}}.
$$

This is the ratio in the definition of the noncentral $$t$$-Student distribution.

</details>

### Two-sided confidence interval for the mean {#student-t-confidence-interval}

For $$0<\alpha<1$$, set $$c=q_{n-1,1-\alpha/2}$$. Use the true mean as the reference value in the ratio and apply symmetry of the central distribution.

$$
\begin{aligned}
1-\alpha
&=\mathbb P\!\left(-c\le\frac{\sqrt n(\bar X-\mu)}{S}\le c\right)\\
&=\mathbb P\!\left(\bar X-c\frac{S}{\sqrt n}\le\mu
                      \le\bar X+c\frac{S}{\sqrt n}\right).
\end{aligned}
$$

The second step multiplies the inequality by $$S/\sqrt n>0$$ and solves for $$\mu$$. Thus the endpoints $$\bar X\pm cS/\sqrt n$$ give a confidence interval with coverage probability $$1-\alpha$$ under repeated sampling.

**Example.** If $$n=10$$, the observed sample mean is $$12$$, and the sample standard deviation is $$3$$, the $$95\%$$ interval uses $$q_{9,0.975}\approx2.2622$$. The margin of error is $$2.2622(3/\sqrt{10})\approx2.1461$$, giving approximately $$[9.854,14.146]$$.

### Rejection thresholds and test power {#student-t-test-power}

Consider the right-tailed test $$H_0\colon\mu=\mu_0$$ against $$H_1\colon\mu>\mu_0$$ at significance level $$\alpha$$. Under $$H_0$$ we have $$\delta=0$$, so choose the cutoff $$c=q_{\nu,1-\alpha}$$ with $$\nu=n-1$$. The rejection probability $$\mathbb P_{\mu_0,\sigma}(T_0>c)$$ is then $$\alpha$$ for every $$\sigma>0$$.

To calculate the power at a specific pair $$(\mu,\sigma)$$ with $$\mu>\mu_0$$, use the same cutoff $$c$$ and evaluate the probability under the noncentral distribution.

$$
\operatorname{Power}(\mu,\sigma)
=\mathbb P_{\mu,\sigma}(T_0>c)
=1-F_{\nu,\delta}(c),
\qquad
\delta=\frac{\sqrt n(\mu-\mu_0)}{\sigma}.
$$

For a two-sided test, set $$c=q_{\nu,1-\alpha/2}$$. The rejection region consists of the two disjoint events $$T_0<-c$$ and $$T_0>c$$, so the power is

$$
F_{\nu,\delta}(-c)+1-F_{\nu,\delta}(c).
$$

**Example.** Let $$n=10$$, $$\mu_0=0$$, and $$\alpha=0.05$$ for a right-tailed test. The central distribution gives the rejection cutoff $$q_{9,0.95}\approx1.8331$$. If the true mean and standard deviation are $$1$$ and $$2$$, respectively, then $$\delta=\sqrt{10}/2\approx1.5811$$. Evaluating the upper tail of the noncentral distribution gives power about $$0.4273$$. Across repeated samples from this population, about $$42.73\%$$ lead to rejection of $$H_0$$.

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
