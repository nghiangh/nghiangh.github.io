---
title: "Fisher and Noncentral Fisher Distributions"
slug: fisher-distribution
topics: [statistics]
order: 65
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

The Fisher distribution, denoted by $$F$$, arises from the ratio of two independent sums of squares, each divided by its degrees of freedom. In analysis of variance, this ratio compares between-group variation with within-group variation. When the group means differ, the numerator has a noncentral chi-squared distribution. The resulting noncentral Fisher distribution gives the power of the test.

## The central Fisher distribution {#central-fisher-distribution}

### Definition {#fisher-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Fisher distribution)</p>

Let $$\nu_1,\nu_2>0$$ and let $$U\sim\chi_{\nu_1}^2$$ and $$V\sim\chi_{\nu_2}^2$$ be independent. Then

$$
X=\frac{U/\nu_1}{V/\nu_2}
$$

has the **Fisher distribution**, written $$X\sim F_{\nu_1,\nu_2}$$. The parameter $$\nu_1$$ is the numerator degrees of freedom and $$\nu_2$$ is the denominator degrees of freedom.

</div>

The order of the two parameters follows the order of the ratio. The definition applies to all positive degrees of freedom through the [gamma construction of the chi-squared distribution]({{ '/writing/statistics/chi-distribution/#central-chi-square-distribution' | relative_url }}). Throughout, set

$$
a=\frac{\nu_1}{2},\qquad b=\frac{\nu_2}{2},\qquad c=\frac{\nu_1}{\nu_2}.
$$

### Probability density {#fisher-density}

For $$a,b>0$$, the beta function is $$B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$$. We will also use its integral form to obtain the distribution function.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Density of the Fisher distribution)</p>

If $$X\sim F_{\nu_1,\nu_2}$$, its density on $$(0,\infty)$$ is

$$
f_{\nu_1,\nu_2}(x)
=\frac{c^a}{B(a,b)}
 \frac{x^{a-1}}{(1+cx)^{a+b}}.
$$

The density may be set to zero outside $$(0,\infty)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix $$V=v>0$$. Then $$U=cvX$$, so the derivative of $$u=cvx$$ with respect to $$x$$ is $$cv$$. Using the chi-squared density of $$U$$ and independence gives

$$
f_{X\mid V=v}(x)
=cv\,\frac{(cvx)^{a-1}e^{-cvx/2}}{2^a\Gamma(a)}
=\frac{c^av^ax^{a-1}e^{-cvx/2}}{2^a\Gamma(a)}.
$$

Multiply by the density of $$V$$ and integrate over $$v$$.

$$
\begin{aligned}
f_{\nu_1,\nu_2}(x)
&=\int_0^\infty f_{X\mid V=v}(x)\,
  \frac{v^{b-1}e^{-v/2}}{2^b\Gamma(b)}\,dv\\
&=\frac{c^ax^{a-1}}{2^{a+b}\Gamma(a)\Gamma(b)}
  \int_0^\infty v^{a+b-1}e^{-v(1+cx)/2}\,dv\\
&=\frac{c^ax^{a-1}}{2^{a+b}\Gamma(a)\Gamma(b)}
  \left(\frac{2}{1+cx}\right)^{a+b}\Gamma(a+b).
\end{aligned}
$$

The last line uses the substitution $$t=v(1+cx)/2$$ in the [gamma integral]({{ '/writing/statistics/gamma-distribution/#the-gamma-function' | relative_url }}). Cancel the powers of $$2$$ and substitute the expression for $$B(a,b)$$.

</details>

### Shape, mode, and inflection points {#fisher-density-shape}

Set $$L(x)=\log f_{\nu_1,\nu_2}(x)$$. Since the density is positive for $$x>0$$, its derivative has the same sign as

$$
L'(x)=\frac{a-1}{x}-\frac{(a+b)c}{1+cx}
=\frac{(a-1)-(b+1)cx}{x(1+cx)}.
$$

- If $$0<\nu_1<2$$, the density decreases on $$(0,\infty)$$ and tends to $$+\infty$$ as $$x\downarrow0$$.
- If $$\nu_1=2$$, the density also decreases and its limit as $$x\downarrow0$$ is $$1$$. For the continuous extension of the density to $$0$$, the mode is at the boundary $$0$$.
- If $$\nu_1>2$$, the density increases up to the zero of $$L'(x)$$ and then decreases. Its mode is $$x_{\mathrm{mode}}=\nu_2(\nu_1-2)/[\nu_1(\nu_2+2)]$$.

To find inflection points, differentiate once more and use $$f''/f=L''+(L')^2$$. Setting $$z=cx$$ and taking a common denominator gives

$$
\begin{aligned}
L''(x)&=-\frac{a-1}{x^2}+\frac{(a+b)c^2}{(1+cx)^2},\\
x^2(1+cx)^2\,\frac{f''(x)}{f(x)}
&=-(a-1)(1+z)^2+(a+b)z^2+\big[(a-1)-(b+1)z\big]^2\\
&=(a-1)(a-2)-2(a-1)(b+2)z+(b+1)(b+2)z^2.
\end{aligned}
$$

For $$a\le1$$, the polynomial on the last line is positive for every $$z>0$$. For $$1<a\le2$$, it is negative for sufficiently small positive $$z$$ and changes sign exactly once. For $$a>2$$, it has two positive roots, so the density is convex, concave, and then convex. The inflection points are the positive values in the formula

$$
x_\pm=\frac{(a-1)(b+2)\pm\sqrt{(a-1)(b+2)(a+b)}}{c(b+1)(b+2)},
\qquad a>1.
$$

As $$x\to\infty$$, we have $$x^{b+1}f_{\nu_1,\nu_2}(x)\to c^{-b}/B(a,b)$$. Thus the density decays as a power with exponent $$b+1=\nu_2/2+1$$. This is why the denominator degrees of freedom determine which positive moments are finite.

### Distribution function, tails, and quantiles {#fisher-cdf-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Fisher–Beta transformation)</p>

If $$X\sim F_{\nu_1,\nu_2}$$, then $$Y=cX/(1+cX)$$ has the $$\operatorname{Beta}(a,b)$$ distribution. Conversely, if $$Y\sim\operatorname{Beta}(a,b)$$, then $$X=Y/[c(1-Y)]$$ has the $$F_{2a,2b}$$ distribution, with $$c=a/b$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

The transformation maps $$(0,\infty)$$ strictly increasingly onto $$(0,1)$$. Write $$y=cx/(1+cx)$$, solve for $$x$$, and differentiate.

$$
x=\frac{y}{c(1-y)},\qquad
\frac{dx}{dy}=\frac{1}{c(1-y)^2},\qquad
1+cx=\frac{1}{1-y}.
$$

Substitute into the density change-of-variables formula.

$$
\begin{aligned}
f_Y(y)
&=\frac{c^a}{B(a,b)}
  \left(\frac{y}{c(1-y)}\right)^{a-1}
  (1-y)^{a+b}\frac{1}{c(1-y)^2}\\
&=\frac{y^{a-1}(1-y)^{b-1}}{B(a,b)},\qquad 0<y<1.
\end{aligned}
$$

This is the beta density. Integrating it to one also gives $$B(a,b)=\int_0^1 u^{a-1}(1-u)^{b-1}\,du$$. The one-to-one transformation gives the converse.

</details>

Write $$F_{\nu_1,\nu_2}(x)$$ for the distribution function and set $$z(x)=\nu_1x/(\nu_1x+\nu_2)$$ for $$x\ge0$$. Use the regularized incomplete beta function

$$
I_z(a,b)=\frac{1}{B(a,b)}\int_0^z u^{a-1}(1-u)^{b-1}\,du,
\qquad 0\le z\le1.
$$

Because the transformation is increasing, $$\mathbb P(X\le x)=\mathbb P(Y\le z(x))$$. For the upper tail, substitute $$u=1-w$$ in the integral from $$z(x)$$ to $$1$$. Hence

$$
F_{\nu_1,\nu_2}(x)=I_{z(x)}(a,b),\qquad
\mathbb P(X>x)=I_{1-z(x)}(b,a),\qquad x\ge0.
$$

For $$x<0$$, the distribution function is zero. If $$u_p$$ is the quantile of order $$p\in(0,1)$$ of $$\operatorname{Beta}(a,b)$$, the corresponding Fisher quantile is $$q_{\nu_1,\nu_2;p}=u_p/[c(1-u_p)]$$. It can also be computed directly by solving $$F_{\nu_1,\nu_2}(q)=p$$.

### Moments, mean, and variance {#fisher-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Power moments of the Fisher distribution)</p>

For $$X\sim F_{\nu_1,\nu_2}$$ and $$r\in\mathbb R$$, the moment $$\mathbb E[X^r]$$ is finite if and only if $$-a<r<b$$. In that range,

$$
\mathbb E[X^r]
=\left(\frac{\nu_2}{\nu_1}\right)^r
\frac{\Gamma(a+r)\Gamma(b-r)}{\Gamma(a)\Gamma(b)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Since $$U,V$$ are independent and their powers are nonnegative, the expectation factors as

$$
\mathbb E[X^r]
=\left(\frac{\nu_2}{\nu_1}\right)^r\mathbb E[U^r]\,\mathbb E[V^{-r}].
$$

In the integral for $$U^r$$, the power near zero is $$u^{a+r-1}$$. The integral therefore converges when $$r>-a$$, and the substitution $$u=2t$$ gives $$\mathbb E[U^r]=2^r\Gamma(a+r)/\Gamma(a)$$. Similarly, the integral for $$V^{-r}$$ converges when $$r<b$$ and equals $$2^{-r}\Gamma(b-r)/\Gamma(b)$$. Both conditions must hold. The powers of $$2$$ cancel in the product.

</details>

For integer $$k\ge1$$ with $$2k<\nu_2$$, repeatedly applying $$\Gamma(s+1)=s\Gamma(s)$$ gives

$$
\mathbb E[X^k]
=\left(\frac{\nu_2}{\nu_1}\right)^k
\prod_{j=0}^{k-1}\frac{\nu_1+2j}{\nu_2-2(j+1)}.
$$

Take $$k=1$$ and $$k=2$$, then subtract the squared mean from the second moment to obtain the variance.

$$
\begin{aligned}
\mathbb E[X]&=\frac{\nu_2}{\nu_2-2}
&&(\nu_2>2),\\
\mathbb E[X^2]&=\frac{\nu_2^2(\nu_1+2)}
 {\nu_1(\nu_2-2)(\nu_2-4)}
&&(\nu_2>4),\\
\operatorname{Var}(X)
&=\frac{\nu_2^2}{(\nu_2-2)^2}
 \left(\frac{(\nu_1+2)(\nu_2-2)}{\nu_1(\nu_2-4)}-1\right)\\
&=\frac{2\nu_2^2(\nu_1+\nu_2-2)}
        {\nu_1(\nu_2-2)^2(\nu_2-4)}
&&(\nu_2>4).
\end{aligned}
$$

For $$0<\nu_2\le2$$, the mean is $$+\infty$$ and the variance is undefined. For $$2<\nu_2\le4$$, the mean is finite and the variance is infinite.

Write $$m_j=\mathbb E[X^j]$$ and $$s^2=m_2-m_1^2$$ when the variance is finite. Expanding $$(X-m_1)^3$$ and $$(X-m_1)^4$$ gives the skewness $$\gamma_1$$ and excess kurtosis $$\gamma_2$$.

$$
\begin{aligned}
\gamma_1
&=\frac{m_3-3m_1m_2+2m_1^3}{s^3}
=\frac{(2\nu_1+\nu_2-2)\sqrt{8(\nu_2-4)}}
 {(\nu_2-6)\sqrt{\nu_1(\nu_1+\nu_2-2)}}
 &&(\nu_2>6),\\
\gamma_2
&=\frac{m_4-4m_1m_3+6m_1^2m_2-3m_1^4}{s^4}-3\\
&=12\frac{\nu_1(5\nu_2-22)(\nu_1+\nu_2-2)+(\nu_2-4)(\nu_2-2)^2}
 {\nu_1(\nu_2-6)(\nu_2-8)(\nu_1+\nu_2-2)}
 &&(\nu_2>8).
\end{aligned}
$$

The expressions in the two degrees of freedom follow by substituting the integer moments. The kurtosis is $$3+\gamma_2$$. Because the density decays as a power in the right tail, $$\mathbb E[e^{tX}]=+\infty$$ for every $$t>0$$, although the expectation is finite for $$t\le0$$. Thus the moment generating function is not finite on a neighborhood of zero.

### Related distributions and special cases {#fisher-related-distributions}

**Reciprocal.** If $$X\sim F_{\nu_1,\nu_2}$$, then $$1/X\sim F_{\nu_2,\nu_1}$$, since taking the reciprocal swaps the two scaled chi-squared variables. By continuity, the quantiles satisfy

$$
q_{\nu_1,\nu_2;p}=\frac{1}{q_{\nu_2,\nu_1;1-p}},
\qquad 0<p<1.
$$

**Square of a t-Student variable.** If $$T_\nu=Z/\sqrt{V/\nu}$$ with $$Z\sim\mathcal N(0,1)$$ independent of $$V\sim\chi_\nu^2$$, then $$Z^2\sim\chi_1^2$$ and $$T_\nu^2\sim F_{1,\nu}$$. Since $$\{T_\nu^2>x\}=\{\lvert T_\nu\rvert>\sqrt x\}$$ for $$x>0$$, a two-sided $$t$$ test can be written as an upper-tail $$F$$ test with one numerator degree of freedom. See the [t-Student article]({{ '/writing/statistics/student-t-distribution/#student-t-definition' | relative_url }}).

**Beta prime.** The variable $$Y=cX$$ has density $$y^{a-1}/[B(a,b)(1+y)^{a+b}]$$ for $$y>0$$, since $$f_Y(y)=f_X(y/c)/c$$. This is the beta prime density with parameters $$a,b$$. When the two degrees of freedom are equal, $$c=1$$ and the Fisher law is beta prime with equal parameters.

**Two numerator degrees of freedom.** When $$\nu_1=2$$, we have $$a=1$$ and $$B(1,b)=1/b$$, so the upper tail simplifies to

$$
\mathbb P(X>x)=(1+2x/\nu_2)^{-\nu_2/2},\qquad x\ge0.
$$

With $$\nu_2=2$$ this gives $$F_{2,2}(x)=x/(1+x)$$. It is also the law of the ratio of two independent exponential variables with the same rate, since $$\chi_2^2$$ is exponential with rate $$1/2$$ and the common scaling cancels in the ratio.

**Limit as the denominator degrees of freedom increase.** For fixed $$\nu_1$$, the mean of $$V/\nu_2$$ is $$1$$ and its variance is $$2/\nu_2$$. Chebyshev's inequality gives $$V/\nu_2\to1$$ in probability. Slutsky's theorem gives $$X\xrightarrow{d}U/\nu_1$$ as $$\nu_2\to\infty$$. If both $$\nu_1$$ and $$\nu_2$$ tend to infinity, the scaled variables both converge in probability to $$1$$, so $$X\to1$$ in probability.

## The noncentral Fisher distribution {#noncentral-fisher-distribution}

### Definition {#noncentral-fisher-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Noncentral Fisher distribution)</p>

Let $$\nu_1,\nu_2>0$$, $$\lambda\ge0$$, and let $$U\sim\chi_{\nu_1}^2(\lambda)$$ and $$V\sim\chi_{\nu_2}^2$$ be independent. Then

$$
X=\frac{U/\nu_1}{V/\nu_2}
$$

has the **noncentral Fisher distribution**, written $$X\sim F_{\nu_1,\nu_2}(\lambda)$$. The two degrees of freedom correspond to the numerator and denominator in that order. The noncentrality parameter $$\lambda$$ belongs to the numerator chi-squared variable.

</div>

For positive integer $$\nu_1$$, we can write $$U=\sum_{i=1}^{\nu_1}(Z_i+\eta_i)^2$$ for independent standard normals $$Z_i$$, with $$\lambda=\sum_{i=1}^{\nu_1}\eta_i^2$$. At $$\lambda=0$$ the distribution reduces to the central $$F_{\nu_1,\nu_2}$$ law. In particular, if $$T\sim t_\nu(\delta)$$ then $$T^2\sim F_{1,\nu}(\delta^2)$$ because the squared numerator is $$(Z+\delta)^2\sim\chi_1^2(\delta^2)$$.

### Poisson mixture, density, and tails {#noncentral-fisher-poisson-mixture}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Poisson mixture representation of the noncentral Fisher distribution)</p>

Let $$J\sim\operatorname{Pois}(\lambda/2)$$. We can construct $$X\sim F_{\nu_1,\nu_2}(\lambda)$$ so that, for each $$j$$ drawn from the law of $$J$$,

$$
\left.
\frac{\nu_1}{\nu_1+2j}\,X
\ \right|\ (J=j)
\ \sim\ F_{\nu_1+2j,\nu_2}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Use the [Poisson mixture of the noncentral chi-squared law]({{ '/writing/statistics/chi-distribution/#poisson-mixture' | relative_url }}). After drawing $$J=j$$, draw $$U$$ from $$\chi_{\nu_1+2j}^2$$ and draw $$V\sim\chi_{\nu_2}^2$$ independently of the pair $$(J,U)$$. Averaging over $$J$$ gives the required noncentral chi-squared law for $$U$$. Within each component, normalize $$U$$ by the component degrees of freedom and rewrite the ratio.

$$
X=\frac{U/\nu_1}{V/\nu_2}
=\frac{\nu_1+2j}{\nu_1}
  \frac{U/(\nu_1+2j)}{V/\nu_2}.
$$

The ratio on the right has the $$F_{\nu_1+2j,\nu_2}$$ distribution given $$J=j$$. The multiplier appears because the definition of $$X$$ divides the numerator by the fixed value $$\nu_1$$ in every component.

</details>

Set $$k_j=(\nu_1+2j)/\nu_1$$ and $$w_j=\mathbb P(J=j)$$. For $$\lambda>0$$, $$w_j=e^{-\lambda/2}(\lambda/2)^j/j!$$. At $$\lambda=0$$, $$w_0=1$$ and the remaining weights are zero. Write $$G_\lambda,g_\lambda$$ for the distribution function and density of $$X$$ with the two degrees of freedom held fixed. Summing over $$J$$ gives, for $$x>0$$,

$$
\begin{aligned}
G_\lambda(x)&=\sum_{j=0}^\infty w_j F_{\nu_1+2j,\nu_2}(x/k_j),\\
g_\lambda(x)&=\sum_{j=0}^\infty \frac{w_j}{k_j} f_{\nu_1+2j,\nu_2}(x/k_j).
\end{aligned}
$$

To evaluate these expressions using the beta function, compute the argument in each component after dividing $$x$$ by $$k_j$$.

$$
\frac{(\nu_1+2j)(x/k_j)}{(\nu_1+2j)(x/k_j)+\nu_2}
=\frac{\nu_1x}{\nu_1x+\nu_2}=z(x).
$$

Thus the argument $$z(x)$$ is the same in every component, while the numerator shape changes from $$a$$ to $$a+j$$. Using the incomplete beta function for probabilities and multiplying each beta density by $$z'(x)=c/(1+cx)^2$$ gives

$$
\begin{aligned}
G_\lambda(x)&=\sum_{j=0}^\infty w_j I_{z(x)}(a+j,b),\\
\mathbb P(X>x)&=\sum_{j=0}^\infty w_j I_{1-z(x)}(b,a+j),\\
g_\lambda(x)&=\frac{c}{(1+cx)^2}
 \sum_{j=0}^\infty w_j\frac{z(x)^{a+j-1}[1-z(x)]^{b-1}}{B(a+j,b)}.
\end{aligned}
$$

If a probability is computed by summing through $$j=M$$, the absolute error is at most $$\mathbb P(J>M)$$, since each beta probability lies in $$[0,1]$$. To simulate, draw $$J$$, draw a central Fisher variable with degrees of freedom $$\nu_1+2J,\nu_2$$, and multiply the result by $$k_J$$.

**Example.** For $$X\sim F_{5,10}(4)$$, let $$J\sim\operatorname{Pois}(2)$$. At $$x=2$$, we have $$z(2)=1/2$$. The terms from $$j=0$$ through $$15$$ in the sum for $$G_4(2)$$ give $$\mathbb P(X\le2)\approx0.5764$$. The omitted weight is less than $$5\times10^{-10}$$.

### Moments, mean, and variance {#noncentral-fisher-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Power moments of the noncentral Fisher distribution)</p>

For $$X\sim F_{\nu_1,\nu_2}(\lambda)$$, the moment $$\mathbb E[X^r]$$ is finite if and only if $$-a<r<b$$. In that range,

$$
\mathbb E[X^r]
=\left(\frac{\nu_2}{\nu_1}\right)^r
  \frac{\Gamma(b-r)}{\Gamma(b)}
  \sum_{j=0}^\infty w_j\,\frac{\Gamma(a+j+r)}{\Gamma(a+j)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Given $$J=j$$, we have $$U\sim\chi_{\nu_1+2j}^2$$, so $$\mathbb E[U^r\mid J=j]=2^r\Gamma(a+j+r)/\Gamma(a+j)$$ if $$r>-(a+j)$$. The component $$j=0$$ has positive weight and requires $$r>-a$$. Under this condition, Stirling's formula gives a gamma ratio asymptotic to $$j^r$$ as $$j\to\infty$$. The Poisson weights decay fast enough for the sum to converge. Also, $$\mathbb E[V^{-r}]=2^{-r}\Gamma(b-r)/\Gamma(b)$$ when $$r<b$$, and is infinite when $$r\ge b$$. Multiply the two expectations and the factor $$(\nu_2/\nu_1)^r$$ to obtain the result.

</details>

For the first two moments, use $$\mathbb E[U]=\nu_1+\lambda$$ and $$\operatorname{Var}(U)=2(\nu_1+2\lambda)$$ for the noncentral chi-squared law. Set $$A=\nu_1+\lambda$$ and $$D=\nu_1+2\lambda$$. Then $$\mathbb E[U^2]=A^2+2D$$. By independence of $$U$$ and $$V$$,

$$
\begin{aligned}
\mathbb E[X]
&=\frac{\nu_2}{\nu_1}\frac{A}{\nu_2-2}
&&(\nu_2>2),\\
\mathbb E[X^2]
&=\left(\frac{\nu_2}{\nu_1}\right)^2
\frac{A^2+2D}{(\nu_2-2)(\nu_2-4)}
&&(\nu_2>4),\\
\operatorname{Var}(X)
&=\left(\frac{\nu_2}{\nu_1}\right)^2
  \left[\frac{A^2+2D}{(\nu_2-2)(\nu_2-4)}
        -\frac{A^2}{(\nu_2-2)^2}\right]\\
&=\left(\frac{\nu_2}{\nu_1}\right)^2
  \frac{2[A^2+(\nu_2-2)D]}{(\nu_2-2)^2(\nu_2-4)}
&&(\nu_2>4).
\end{aligned}
$$

For $$0<\nu_2\le2$$, the mean is $$+\infty$$ and the variance is undefined. For $$2<\nu_2\le4$$, the variance is infinite. The mixture always contains the central component $$j=0$$ with positive weight. Since this component's moment generating function diverges for all $$t>0$$, the noncentral Fisher moment generating function diverges there as well.

### Role of the noncentrality parameter {#noncentral-fisher-stochastic-order}

For $$\lambda_2\ge\lambda_1$$, take independent $$J_1\sim\operatorname{Pois}(\lambda_1/2)$$ and $$K\sim\operatorname{Pois}((\lambda_2-\lambda_1)/2)$$. Then $$J_2=J_1+K$$ has the $$\operatorname{Pois}(\lambda_2/2)$$ distribution. Construct both numerators by starting from the same $$U_0\sim\chi_{\nu_1}^2$$ and adding the first $$J_1$$ or $$J_2$$ terms of the same independent sequence of $$\chi_2^2$$ variables. Take the sequence and $$U_0$$ to be independent of each other and of $$(J_1,K)$$. This uses additivity of independent chi-squared variables. Using the same $$V$$ makes the ratio for $$\lambda_2$$ at least as large as the ratio for $$\lambda_1$$ a.s. Therefore,

$$
G_{\lambda_2}(x)\le G_{\lambda_1}(x),\qquad x\in\mathbb R.
$$

For a fixed upper-tail rejection cutoff, increasing $$\lambda$$ can only increase the probability of rejection.

## Statistical applications {#fisher-applications}

### Ratio of variances from two normal samples {#fisher-variance-ratio}

Consider two independent normal samples of sizes $$n_1,n_2\ge2$$, with population variances $$\sigma_1^2,\sigma_2^2>0$$ and sample variances $$S_1^2,S_2^2$$ computed with denominators $$n_i-1$$. Set $$\nu_i=n_i-1$$. The normal sample variance law gives

$$
U=\frac{\nu_1 S_1^2}{\sigma_1^2}\sim\chi_{\nu_1}^2,\qquad
V=\frac{\nu_2 S_2^2}{\sigma_2^2}\sim\chi_{\nu_2}^2,\qquad
\frac{U/\nu_1}{V/\nu_2}=\frac{S_1^2/S_2^2}{\sigma_1^2/\sigma_2^2}
\sim F_{\nu_1,\nu_2}.
$$

Set $$R=S_1^2/S_2^2$$ and $$\theta=\sigma_1^2/\sigma_2^2$$. Under $$H_0\colon\theta=1$$, the statistic $$R$$ follows the central Fisher distribution. For $$H_1\colon\theta>1$$, use the upper-tail probability at the observed value of $$R$$. For a two-sided confidence interval for $$\theta$$ with level $$1-\alpha$$, let $$q_L=q_{\nu_1,\nu_2;\alpha/2}$$ and $$q_U=q_{\nu_1,\nu_2;1-\alpha/2}$$. Since $$R,\theta,q_L,q_U$$ are positive,

$$
1-\alpha
=\mathbb P\!\left(q_L\le\frac{R}{\theta}\le q_U\right)
=\mathbb P\!\left(\frac{R}{q_U}\le\theta\le\frac{R}{q_L}\right).
$$

**Example.** With $$n_1=8$$, $$n_2=10$$, $$S_1^2=9$$, and $$S_2^2=4$$, the observed ratio is $$2.25$$. With $$X\sim F_{7,9}$$, the upper-tail $$p$$-value is $$\mathbb P(X>2.25)\approx0.1278$$.

### One-way ANOVA and test power {#fisher-anova-power}

Consider $$k\ge2$$ independent groups. In group $$i$$ the observations $$X_{ij}$$ are independent with common distribution $$\mathcal N(\mu_i,\sigma^2)$$, where $$\sigma^2>0$$ is shared across groups and $$j=1,\ldots,n_i$$. Set $$N=\sum_i n_i>k$$. Let $$\bar X_i$$ be the group sample mean, $$\bar X=\sum_i n_i\bar X_i/N$$ the grand sample mean, and $$\mu_*=\sum_i n_i\mu_i/N$$ the population mean weighted by group sizes. The two sums of squares are

$$
SS_{\mathrm{B}}=\sum_{i=1}^k n_i(\bar X_i-\bar X)^2,\qquad
SS_{\mathrm{W}}=\sum_{i=1}^k\sum_{j=1}^{n_i}(X_{ij}-\bar X_i)^2.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Fisher statistic in one-way ANOVA)</p>

In the model above,

$$
F_{\mathrm{ANOVA}}=\frac{SS_{\mathrm{B}}/(k-1)}{SS_{\mathrm{W}}/(N-k)}
\ \sim\ F_{k-1,N-k}(\lambda),
\qquad
\lambda=\frac{1}{\sigma^2}\sum_{i=1}^k n_i(\mu_i-\mu_*)^2.
$$

Under $$H_0\colon\mu_1=\cdots=\mu_k$$, we have $$\lambda=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Stack the observations after division by $$\sigma$$ into a vector $$\boldsymbol Y\in\mathbb R^N$$. Its covariance matrix is $$I_N$$. Let $$\mathcal G$$ be the $$k$$-dimensional subspace of vectors that are constant within each group. The subspace $$\mathcal C$$ of vectors that are constant across all $$N$$ observations has dimension $$1$$ and lies in $$\mathcal G$$.

Projection of $$\boldsymbol Y$$ onto $$\mathcal G$$ replaces each entry by its group mean divided by $$\sigma$$. Projection onto $$\mathcal C$$ replaces each entry by the grand mean divided by $$\sigma$$. Hence $$SS_{\mathrm{B}}/\sigma^2$$ is the squared norm of the projection onto $$\mathcal G\cap\mathcal C^\perp$$, while $$SS_{\mathrm{W}}/\sigma^2$$ is the squared norm of the projection onto $$\mathcal G^\perp$$. These subspaces have dimensions $$k-1$$ and $$N-k$$, respectively.

Choose an orthonormal basis adapted to the two orthogonal subspaces. The coordinates of $$\boldsymbol Y$$ in this basis are independent normals with unit variance because the covariance remains $$I_N$$. The mean of $$\boldsymbol Y$$ lies in $$\mathcal G$$, so its projection onto $$\mathcal G^\perp$$ is $$\boldsymbol 0$$. Its projection onto $$\mathcal G\cap\mathcal C^\perp$$ has the entry $$(\mu_i-\mu_*)/\sigma$$ repeated $$n_i$$ times in group $$i$$. The squared norm of this vector is $$\lambda$$. Therefore,

$$
\frac{SS_{\mathrm{B}}}{\sigma^2}\sim\chi_{k-1}^2(\lambda),\qquad
\frac{SS_{\mathrm{W}}}{\sigma^2}\sim\chi_{N-k}^2.
$$

The sums of squares are independent because they use disjoint sets of independent coordinates. Dividing each sum by its degrees of freedom and taking the ratio yields the result. Under $$H_0$$, every difference $$\mu_i-\mu_*$$ is zero.

</details>

At significance level $$\alpha$$, the rejection cutoff is the central quantile $$q_{k-1,N-k;1-\alpha}$$. At a specific alternative with given group means and variance, the power is

$$
\mathbb P_\lambda\!\left(F_{\mathrm{ANOVA}}>q_{k-1,N-k;1-\alpha}\right)
=1-G_\lambda\!\left(q_{k-1,N-k;1-\alpha}\right),
$$

where $$G_\lambda$$ is the noncentral Fisher distribution function with degrees of freedom $$k-1,N-k$$.

**Example.** Three groups each have size $$5$$ and common variance $$1$$, with true means $$-\sqrt{3/5}$$, $$0$$, and $$\sqrt{3/5}$$. Then $$\mu_*=0$$, $$\lambda=5(3/5+0+3/5)=6$$, and the degrees of freedom are $$2,12$$. At $$\alpha=0.05$$, the central cutoff is $$q_{2,12;0.95}\approx3.8853$$. Evaluating the probability of exceeding the cutoff under $$F_{2,12}(6)$$ gives power approximately $$0.4745$$.

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- NIST/SEMATECH. [*F Distribution*](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3665.htm) and [*The ANOVA Table and Tests of Hypotheses About Means*](https://www.itl.nist.gov/div898/handbook/prc/section4/prc433.htm). e-Handbook of Statistical Methods.
