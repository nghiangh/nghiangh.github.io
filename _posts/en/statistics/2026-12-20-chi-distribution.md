---
title: "Chi and Chi-Squared Distributions"
slug: chi-distribution
topics: [statistics]
order: 55
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

This article covers the chi-squared distribution, the chi distribution, and their noncentral forms. Starting from a sum of independent squared standard normals, we take its square root to obtain the Gaussian vector's length. When the Gaussian vector has a nonzero mean, the distance from the origin also depends on the length of its mean vector.

## The central chi-squared distribution {#central-chi-square-distribution}

### Definition and sums of squared normal variables {#chi-square-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Chi-squared distribution)</p>

For real $$\nu>0$$, a variable $$V$$ has a **chi-squared distribution with $$\nu$$ degrees of freedom** if

$$
V\sim\chi_\nu^2
\quad\Longleftrightarrow\quad
V\sim\operatorname{Gamma}\!\left(\frac{\nu}{2},2\right).
$$

The second gamma parameter is the scale, as in the [gamma distribution article]({{ '/writing/statistics/gamma-distribution/#gamma-density-and-distribution-function' | relative_url }}).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sum of squared standard normal variables)</p>

For a positive integer $$d$$, if $$Z_1,\ldots,Z_d$$ are independent $$\mathcal N(0,1)$$ variables, then $$\sum_{j=1}^d Z_j^2\sim\chi_d^2$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$Z\sim\mathcal N(0,1)$$ and $$x>0$$, symmetry of the standard normal CDF $$\Phi$$ gives

$$
\mathbb P(Z^2\le x)
=\mathbb P(-\sqrt x\le Z\le\sqrt x)
=\Phi(\sqrt x)-\Phi(-\sqrt x)
=2\Phi(\sqrt x)-1.
$$

Differentiate with respect to $$x$$, using $$\phi=\Phi'$$ for the standard normal density.

$$
f_{Z^2}(x)=\frac{\phi(\sqrt x)}{\sqrt x}
=\frac{x^{-1/2}e^{-x/2}}{\sqrt{2\pi}}.
$$

Since $$\Gamma(1/2)=\sqrt\pi$$, this is the density of $$\operatorname{Gamma}(1/2,2)$$. The squares $$Z_j^2$$ are independent. Adding the gamma variables with common scale $$2$$ adds their shapes to $$d/2$$, giving $$\chi_d^2$$.

</details>

For integer degrees of freedom, the parameter counts the independent standard normal coordinates in the sum of squares. The gamma representation extends the law to every $$\nu>0$$. Two common cases are $$\chi_1^2$$, the square of one standard normal, and $$\chi_2^2=\operatorname{Gamma}(1,2)$$, the exponential distribution with rate $$1/2$$.

### Density, upper tail, quantiles, and shape {#chi-square-density-cdf-and-shape}

Write $$f_\nu,F_\nu,\overline F_\nu$$ for the density, cumulative distribution function, and upper-tail probability of $$\chi_\nu^2$$. Substituting shape $$\nu/2$$ and scale $$2$$ into the gamma formulas gives, for $$x>0$$,

$$
\begin{aligned}
f_\nu(x)&=\frac{x^{\nu/2-1}e^{-x/2}}
 {2^{\nu/2}\Gamma(\nu/2)},\\
F_\nu(x)&=\frac{\gamma(\nu/2,x/2)}{\Gamma(\nu/2)},\\
\overline F_\nu(x)&=\frac{\Gamma(\nu/2,x/2)}{\Gamma(\nu/2)}.
\end{aligned}
$$

For $$x\le0$$, $$F_\nu(x)=0$$ and $$\overline F_\nu(x)=1$$. The value assigned to the density at zero does not affect probabilities. For $$u\in(0,1)$$, the $$u$$-quantile is the unique solution of $$F_\nu(x)=u$$. For even degrees of freedom $$\nu=2m$$, the recurrence for the incomplete gamma function yields the finite expression

$$
\overline F_{2m}(x)=e^{-x/2}\sum_{j=0}^{m-1}\frac{(x/2)^j}{j!},
\qquad x\ge0.
$$

**Example.** If $$V\sim\chi_4^2$$, then $$\mathbb P(V>8)=e^{-4}(1+4)\approx0.09158$$. In the chi section, the same probability will appear for a distance threshold of $$\sqrt 8$$.

For the density shape, put $$a=\nu/2-1$$. The log-density derivative on $$x>0$$ is $$a/x-1/2$$, so

$$
\frac{f_\nu'(x)}{f_\nu(x)}=\frac{a-x/2}{x},\qquad
\frac{f_\nu''(x)}{f_\nu(x)}=\frac{(x/2-a)^2-a}{x^2}.
$$

- For $$0<\nu<2$$, the density decreases strictly and tends to $$+\infty$$ as $$x\downarrow0$$. At $$\nu=2$$, the right-hand limit is $$1/2$$ and the density still decreases strictly. In both cases the density is convex on $$(0,\infty)$$ because the numerator of $$f_\nu''/f_\nu$$ is positive.
- For $$\nu>2$$, the density rises to its mode $$\nu-2$$ and then falls. The solutions of $$f_\nu''(x)=0$$ are $$\nu-2\pm\sqrt{2\nu-4}$$. For $$2<\nu\le4$$ only the larger root is positive. For $$\nu>4$$ both roots are positive and the density is successively convex, concave, and convex.

### Moments, moment generating function, and additivity {#chi-square-moments-and-additivity}

For $$V\sim\chi_\nu^2$$, the gamma moment formulas give

$$
\begin{aligned}
\mathbb E[V^s]
&=2^s\frac{\Gamma(\nu/2+s)}{\Gamma(\nu/2)}
&& (s>-\nu/2),\\
\mathbb E[V]&=\nu,\qquad
\operatorname{Var}(V)=2\nu,\\
M_V(t)&=(1-2t)^{-\nu/2}
&& (t<1/2).
\end{aligned}
$$

The moment is infinite if $$s\le-\nu/2$$ because its integral diverges at zero. For a positive integer $$m$$, repeated application of the gamma recurrence gives

$$
\mathbb E[V^m]=\prod_{j=0}^{m-1}(\nu+2j).
$$

The moment generating function diverges when $$t\ge1/2$$. Expanding $$\log M_V(t)=-(\nu/2)\log(1-2t)$$ at zero gives the cumulant of order $$r$$ as $$2^{r-1}(r-1)!\nu$$. Dividing the third and fourth cumulants by $$(2\nu)^{3/2}$$ and $$(2\nu)^2$$, respectively, gives skewness and excess kurtosis

$$
\gamma_1=\sqrt{\frac{8}{\nu}},\qquad
\gamma_2=\frac{12}{\nu}.
$$

If $$V_1\sim\chi_{\nu_1}^2$$ and $$V_2\sim\chi_{\nu_2}^2$$ are independent, then $$V_1+V_2\sim\chi_{\nu_1+\nu_2}^2$$ because the shapes of gamma variables with common scale $$2$$ add. Consequently, for any positive integer $$m$$, $$\chi_\nu^2$$ is the law of a sum of $$m$$ IID variables with distribution $$\chi_{\nu/m}^2$$. Conversely, $$X\sim\operatorname{Gamma}(k,b)$$ implies $$2X/b\sim\chi_{2k}^2$$ because scaling by $$2/b$$ changes the scale to $$2$$.

### Example: Normal sample variance {#normal-sample-variance}

Let $$X_1,\ldots,X_n$$ be IID $$\mathcal N(\mu,\sigma^2)$$ with $$n\ge2$$ and $$\sigma>0$$. Put $$S^2=(n-1)^{-1}\sum_{j=1}^n(X_j-\overline X)^2$$. Then

$$
\frac{(n-1)S^2}{\sigma^2}\sim\chi_{n-1}^2.
$$

Set $$Z_j=(X_j-\mu)/\sigma$$. The coordinates of $$\boldsymbol Z$$ are independent standard normals. Choose an orthonormal basis whose first vector is $$(1,\ldots,1)^\top/\sqrt n$$. In the new basis the coordinates remain independent standard normals, since an orthogonal transformation preserves joint Gaussianity and the identity covariance matrix. The first coordinate is $$\sqrt n\,\overline Z$$. Subtracting $$\overline Z$$ from every original coordinate projects away that direction. The squared length $$\sum_j(Z_j-\overline Z)^2$$ therefore sums the squares of the remaining $$n-1$$ coordinates, which accounts for the degrees of freedom.

## The central chi distribution {#central-chi-distribution}

### Definition and the normal connection {#definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Chi distribution)</p>

Let $$\nu>0$$. If $$V\sim\chi_\nu^2$$, equivalently $$V\sim\operatorname{Gamma}(\nu/2,2)$$ under the shape–scale convention of the [gamma distribution]({{ '/writing/statistics/gamma-distribution/#gamma-density-and-distribution-function' | relative_url }}), then

$$
R=\sqrt V\sim\chi_\nu.
$$

The parameter $$\nu$$ is the number of degrees of freedom. The variable $$R$$ is positive almost surely.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Euclidean norm of a standard Gaussian vector)</p>

Let $$d$$ be a positive integer, and let $$Z_1,\ldots,Z_d$$ be independent [standard normal variables]({{ '/writing/statistics/normal-distribution/#the-standard-normal-distribution' | relative_url }}). Then

$$
\lVert\boldsymbol Z\rVert_2
=\sqrt{\sum_{j=1}^d Z_j^2}
\sim\chi_d.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Each $$Z_j^2$$ has distribution $$\operatorname{Gamma}(1/2,2)$$. The squares are independent because each is a function of a separate independent coordinate. For independent gamma variables of a common scale, the shapes add. Thus

$$
\sum_{j=1}^d Z_j^2
\sim\operatorname{Gamma}(d/2,2)
=\chi_d^2
$$

in distribution. Taking the square root proves the claim.

</details>

For positive integer $$\nu$$, the degrees of freedom count the independent standard normal coordinates in this representation. The gamma definition extends the family to every positive real $$\nu$$.

### Density, cumulative distribution, and quantiles {#density-cdf-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Chi density and upper tail)</p>

For $$R\sim\chi_\nu$$ and $$r>0$$,

$$
\begin{aligned}
f_R(r)&=\frac{2^{1-\nu/2}}{\Gamma(\nu/2)}\,r^{\nu-1}e^{-r^2/2},\\
F_R(r)&=\frac{\gamma(\nu/2,r^2/2)}{\Gamma(\nu/2)},\\
\mathbb P(R>r)&=\frac{\Gamma(\nu/2,r^2/2)}{\Gamma(\nu/2)}.
\end{aligned}
$$

Here $$\gamma(a,z)$$ and $$\Gamma(a,z)$$ are the [lower and upper incomplete gamma functions]({{ '/writing/statistics/gamma-distribution/#incomplete-gamma-functions' | relative_url }}). For $$r\le0$$, $$F_R(r)=0$$. A version of the density may be set to zero on $$(-\infty,0]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$V=R^2$$. Since $$R\ge0$$, for $$r>0$$ we have $$\{R\le r\}=\{V\le r^2\}$$. Hence $$F_R(r)=F_V(r^2)$$, and the upper tail is also evaluated at the threshold $$r^2$$ for $$V$$. The gamma probabilities with shape $$\nu/2$$ and scale $$2$$ give the two ratios.

Differentiate $$F_V(r^2)$$ with respect to $$r$$. The factor $$2r$$ comes from differentiating $$v=r^2$$.

$$
\begin{aligned}
f_R(r)
&=2r f_V(r^2)\\
&=2r\,\frac{(r^2)^{\nu/2-1}e^{-r^2/2}}{2^{\nu/2}\Gamma(\nu/2)}\\
&=\frac{2^{1-\nu/2}}{\Gamma(\nu/2)}\,r^{\nu-1}e^{-r^2/2}.
\end{aligned}
$$

</details>

For $$0<u<1$$, let $$Q_V(u)$$ be the quantile of $$V\sim\chi_\nu^2$$. The square root is strictly increasing on the positive half-line, so $$Q_R(u)=\sqrt{Q_V(u)}$$. Likewise, for $$0\le a<b$$,

$$
\mathbb P(a<R\le b)=F_V(b^2)-F_V(a^2).
$$

**Example.** Consider a vector with four independent standard normal coordinates. Its squared length has distribution $$\operatorname{Gamma}(2,2)$$. Using the Erlang upper tail at the squared threshold $$8$$ gives

$$
\mathbb P(\lVert\boldsymbol Z\rVert_2>\sqrt 8)
=e^{-4}(1+4)\approx0.09158.
$$

### Density shape and mode {#density-shape-and-mode}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Mode of the chi distribution)</p>

- For $$0<\nu<1$$, the density is strictly decreasing and $$f_R(r)\to+\infty$$ as $$r\downarrow0$$.
- For $$\nu=1$$, the density is strictly decreasing, with right-hand limit $$\sqrt{2/\pi}$$ at zero.
- For $$\nu>1$$, the density rises to its mode $$\sqrt{\nu-1}$$ and then falls.

</div>

<details class="math-proof" markdown="block">

<summary>Proof and inflection points</summary>

Differentiate the log density on $$(0,\infty)$$ and multiply by $$f_R(r)$$ to obtain $$f_R'(r)$$. A second derivative gives

$$
\begin{aligned}
f_R'(r)
&=\frac{f_R(r)}{r}\bigl(\nu-1-r^2\bigr),\\
f_R''(r)
&=\frac{f_R(r)}{r^2}
\left[r^4-(2\nu-1)r^2+(\nu-1)(\nu-2)\right].
\end{aligned}
$$

The sign of the first derivative determines where the density increases or decreases. The limit at zero is determined by $$r^{\nu-1}$$ because $$e^{-r^2/2}\to1$$. For $$\nu=1$$, using $$\Gamma(1/2)=\sqrt{\pi}$$ gives the right-hand limit.

For inflection points, set $$y=r^2>0$$. The bracketed expression is a quadratic in $$y$$ with discriminant $$8\nu-7$$. Its two real roots, when distinct, are

$$
y_\pm=\frac{2\nu-1\pm\sqrt{8\nu-7}}{2}.
$$

A positive simple root gives an inflection point at $$r=\sqrt y$$ because the quadratic changes sign there. For $$0<\nu<7/8$$, the quadratic has no real root and the density is convex on $$(0,\infty)$$. At $$\nu=7/8$$, the double root does not change the sign of the second derivative. For $$7/8<\nu<1$$ or $$\nu>2$$, both roots are positive and there are two inflection points. For $$1\le\nu\le2$$, only $$y_+$$ is positive, so there is one inflection point.

</details>

### Moments, mean, and variance {#moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of the chi distribution)</p>

Let $$R\sim\chi_\nu$$. For every real $$s>-\nu$$,

$$
\mathbb E[R^s]
=2^{s/2}\frac{\Gamma((\nu+s)/2)}{\Gamma(\nu/2)}.
$$

For $$s\le-\nu$$, the moment is $$+\infty$$. In particular, the mean, second moment, and variance are

$$
\begin{aligned}
\mathbb E[R]
&=\sqrt{2}\frac{\Gamma((\nu+1)/2)}{\Gamma(\nu/2)},\\
\mathbb E[R^2]&=\nu,\\
\operatorname{Var}(R)
&=\nu-2\left(\frac{\Gamma((\nu+1)/2)}{\Gamma(\nu/2)}\right)^2.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Integrate against the density and substitute $$u=r^2/2$$. Then $$du=r\,dr$$ and $$r^{\nu+s-1}dr=(2u)^{(\nu+s)/2-1}du$$. For $$s>-\nu$$, this gives

$$
\begin{aligned}
\mathbb E[R^s]
&=\frac{2^{1-\nu/2}}{\Gamma(\nu/2)}
  \int_0^\infty r^{\nu+s-1}e^{-r^2/2}\,dr\\
&=\frac{2^{s/2}}{\Gamma(\nu/2)}
  \int_0^\infty u^{(\nu+s)/2-1}e^{-u}\,du\\
&=2^{s/2}\frac{\Gamma((\nu+s)/2)}{\Gamma(\nu/2)}.
\end{aligned}
$$

If $$s\le-\nu$$, the integral in $$r$$ diverges at zero because the exponent is $$\nu+s-1\le-1$$ and the exponential factor tends to $$1$$. Taking $$s=1$$ gives the mean. For $$s=2$$, use the gamma recurrence to simplify

$$
\mathbb E[R^2]
=2\frac{\Gamma(\nu/2+1)}{\Gamma(\nu/2)}
=2\frac{(\nu/2)\Gamma(\nu/2)}{\Gamma(\nu/2)}
=\nu.
$$

Finally, subtracting $$(\mathbb E[R])^2$$ from $$\mathbb E[R^2]$$ gives the variance.

</details>

The moment formula also follows from $$R^s=V^{s/2}$$. The $$s$$th moment of $$R$$ is the moment of order $$s/2$$ of $$V\sim\operatorname{Gamma}(\nu/2,2)$$. The integrability condition $$s/2>-\nu/2$$ is exactly $$s>-\nu$$.

The moment formula and gamma recurrence also give, for $$s>-\nu$$,

$$
\mathbb E[R^{s+2}]=(\nu+s)\mathbb E[R^s].
$$

For example, taking $$s=2$$ gives $$\mathbb E[R^4]=(\nu+2)\nu$$. Also, $$\operatorname{Var}(R^2)=2\nu$$ because $$R^2$$ has distribution $$\chi_\nu^2$$.

### Half-normal, Rayleigh, and Maxwell laws {#half-normal-rayleigh-and-maxwell}

For degrees of freedom $$1,2,3$$, the density formula gives three familiar distributions.

| Degrees of freedom | Variable with distribution $$\chi_\nu$$ | Distribution | Density for $$r>0$$ |
| --- | --- | --- | --- |
| $$1$$ | $$\lvert Z_1\rvert$$ | Standard half-normal | $$\sqrt{2/\pi}\,e^{-r^2/2}$$ |
| $$2$$ | $$\sqrt{Z_1^2+Z_2^2}$$ | Rayleigh with scale $$1$$ | $$r e^{-r^2/2}$$ |
| $$3$$ | $$\sqrt{Z_1^2+Z_2^2+Z_3^2}$$ | Maxwell with scale $$1$$ | $$\sqrt{2/\pi}\,r^2 e^{-r^2/2}$$ |

In the table, the $$Z_j$$ are independent standard normals. The density constants follow from $$\Gamma(1/2)=\sqrt\pi$$, $$\Gamma(1)=1$$, and $$\Gamma(3/2)=\sqrt\pi/2$$. In particular, the length of a three-dimensional standard Gaussian vector has a Maxwell distribution.

**Example of a planar radius.** Let $$X,Y$$ be independent $$\mathcal N(0,\sigma^2)$$ variables with $$\sigma>0$$. Their distance from the origin is $$D=\sqrt{X^2+Y^2}$$. Since $$X/\sigma,Y/\sigma$$ are independent standard normals, $$D/\sigma\sim\chi_2$$. The Rayleigh cumulative distribution gives

$$
\mathbb P(D\le r)=1-\exp\!\left(-\frac{r^2}{2\sigma^2}\right),
\qquad r\ge0.
$$

Solving $$\mathbb P(D\le r)=0.95$$ gives the radius $$\sigma\sqrt{-2\log(0.05)}\approx2.448\sigma$$ containing $$95\%$$ of the probability.

### Squared sums and simulation {#squared-sums-and-simulation}

If $$R_1\sim\chi_{\nu_1}$$ and $$R_2\sim\chi_{\nu_2}$$ are independent, then $$R_1^2$$ and $$R_2^2$$ are independent gamma variables with common scale $$2$$. Adding their shapes and taking the square root gives

$$
\sqrt{R_1^2+R_2^2}\sim\chi_{\nu_1+\nu_2}.
$$

To simulate $$R\sim\chi_\nu$$ for any $$\nu>0$$, sample $$V$$ from $$\operatorname{Gamma}(\nu/2,2)$$ and set $$R=\sqrt V$$. For positive integer $$\nu$$, one can also sample $$\nu$$ independent standard normals and compute their Euclidean norm.

### Normal approximation for large degrees of freedom {#normal-approximation}

Let $$R_\nu\sim\chi_\nu$$ and $$V_\nu=R_\nu^2$$. Put $$a=\nu/2$$. The [gamma characteristic function]({{ '/writing/statistics/gamma-distribution/#moments-and-transforms' | relative_url }}) gives $$e^{-it\sqrt a}(1-it/\sqrt a)^{-a}$$ for the standardized variable $$(V_\nu-\nu)/\sqrt{2\nu}$$. For fixed $$t$$, expand $$-\log(1-z)=z+z^2/2+O(\lvert z\rvert^3)$$ at $$z=it/\sqrt a$$. The exponent is $$-t^2/2+O(a^{-1/2})$$. Thus the characteristic function converges to $$e^{-t^2/2}$$ and Lévy's continuity theorem gives

$$
\frac{V_\nu-\nu}{\sqrt{2\nu}}\xrightarrow{d}\mathcal N(0,1)
\qquad(\nu\to\infty).
$$

Since $$\mathbb E[V_\nu/\nu]=1$$ and $$\operatorname{Var}(V_\nu/\nu)=2/\nu\to0$$, Chebyshev's inequality gives $$V_\nu/\nu\xrightarrow{\mathbb P}1$$. Continuity of the square root gives $$R_\nu/\sqrt\nu\xrightarrow{\mathbb P}1$$. Rationalizing the difference of the square roots yields

$$
\sqrt2\,(R_\nu-\sqrt\nu)
=\frac{V_\nu-\nu}{\sqrt{2\nu}}\,
\frac{2}{R_\nu/\sqrt\nu+1}
\xrightarrow{d}\mathcal N(0,1).
$$

The last step follows from Slutsky's theorem because the second factor converges in probability to $$1$$. For large $$\nu$$, this motivates approximating the law of $$R_\nu$$ by $$\mathcal N(\sqrt\nu,1/2)$$.

## The noncentral chi-squared distribution {#noncentral-chi-square-distribution}

### Squared norm of a shifted Gaussian vector {#gaussian-shift}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Squared normals and the noncentrality parameter)</p>

Let $$X_1,\ldots,X_d$$ be independent with $$X_j\sim\mathcal N(\mu_j,1)$$. Set

$$
Y=\sum_{j=1}^d X_j^2,\qquad
\lambda=\sum_{j=1}^d\mu_j^2=\lVert\boldsymbol\mu\rVert_2^2.
$$

Then $$Y$$ has the **noncentral chi-squared distribution**, written $$Y\sim\chi_d^2(\lambda)$$. The parameter $$\lambda$$ is the squared distance of the mean vector from the origin. The moment generating function of $$Y$$ is

$$
M_Y(t)=(1-2t)^{-d/2}
\exp\!\left(\frac{\lambda t}{1-2t}\right),\qquad t<\tfrac12.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof using moment generating functions</summary>

For a single $$X\sim\mathcal N(\mu,1)$$, multiply its density by $$e^{tx^2}$$. For $$t<1/2$$, complete the square in the exponent.

$$
tx^2-\frac{(x-\mu)^2}{2}
=-\frac{1-2t}{2}\left(x-\frac{\mu}{1-2t}\right)^2
+\frac{\mu^2t}{1-2t}.
$$

The term involving $$x$$ is a normal density kernel with variance $$1/(1-2t)$$. Integrating over $$\mathbb R$$ gives

$$
M_{X^2}(t)=(1-2t)^{-1/2}
\exp\!\left(\frac{\mu^2t}{1-2t}\right).
$$

The squares $$X_j^2$$ are independent. Multiplying their moment generating functions adds the squared means $$\mu_j^2$$ to give $$\lambda$$. The resulting function is finite in a neighborhood of zero and uniquely determines the distribution. Thus the mean vector affects the distribution through $$\lVert\boldsymbol\mu\rVert_2^2$$.

</details>

When $$\lambda=0$$, every $$\mu_j=0$$ in the Gaussian representation and the law reduces to $$\chi_d^2$$. In $$\chi_\nu^2(\lambda)$$, $$\lambda$$ is the **squared noncentrality parameter**. In the noncentral chi section, $$\delta=\sqrt\lambda$$ will denote the length of the mean vector.

### Poisson mixture and probability formulas {#poisson-mixture}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Poisson-mixture representation)</p>

Let $$\nu>0$$, $$\lambda\ge0$$, and $$J\sim\operatorname{Pois}(\lambda/2)$$. Given $$J=j$$, take $$Y\mid J=j\sim\chi^2_{\nu+2j}$$. Then $$Y\sim\chi^2_\nu(\lambda)$$. This construction defines the law for positive real degrees of freedom and agrees with the shifted-normal construction for positive integers.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$t<1/2$$, take the conditional expectation given $$J$$ first. The Poisson probability generating function is $$\mathbb E[z^J]=\exp((\lambda/2)(z-1))$$ for $$z>0$$. At $$z=(1-2t)^{-1}$$, this yields

$$
\begin{aligned}
\mathbb E[e^{tY}]
&=\mathbb E[(1-2t)^{-(\nu+2J)/2}]\\
&=(1-2t)^{-\nu/2}\,
  \mathbb E[((1-2t)^{-1})^J]\\
&=(1-2t)^{-\nu/2}
 \exp\!\left[\frac{\lambda}{2}\bigl((1-2t)^{-1}-1\bigr)\right]\\
&=(1-2t)^{-\nu/2}\exp\!\left(\frac{\lambda t}{1-2t}\right).
\end{aligned}
$$

For positive integer $$\nu=d$$, this moment generating function matches the one obtained from the squared shifted normal variables. For any positive real $$\nu$$, the mixture defines a probability distribution because its Poisson weights are nonnegative and sum to one.

</details>

Write $$w_j=e^{-\lambda/2}(\lambda/2)^j/j!$$. At $$\lambda=0$$, take $$w_0=1$$ and $$w_j=0$$ for $$j>0$$. Averaging over $$J$$ gives, for $$y>0$$,

$$
\begin{aligned}
f_Y(y)&=\sum_{j=0}^{\infty} w_j f_{\nu+2j}(y),\\
F_Y(y)&=\sum_{j=0}^{\infty} w_j F_{\nu+2j}(y),\\
\mathbb P(Y>y)&=\sum_{j=0}^{\infty} w_j \overline F_{\nu+2j}(y).
\end{aligned}
$$

The CDF and upper-tail formulas follow from total probability. The density formula follows by interchanging the sum and integral over nonnegative terms. When computing either probability by truncating at $$j=M$$, the absolute error is at most $$\mathbb P(J>M)$$ because each conditional probability lies in $$[0,1]$$.

### Mean, variance, and cumulants {#noncentral-chi-square-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Noncentral chi-squared mean and variance)</p>

If $$Y\sim\chi_\nu^2(\lambda)$$, then

$$
\mathbb E[Y]=\nu+\lambda,\qquad
\operatorname{Var}(Y)=2(\nu+2\lambda).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof by total expectation and total variance</summary>

With $$J\sim\operatorname{Pois}(\lambda/2)$$ as above, $$\mathbb E[Y\mid J]=\nu+2J$$ and $$\operatorname{Var}(Y\mid J)=2(\nu+2J)$$. Using $$\mathbb E[J]=\operatorname{Var}(J)=\lambda/2$$ gives

$$
\begin{aligned}
\mathbb E[Y]
&=\mathbb E[\nu+2J]=\nu+\lambda,\\
\operatorname{Var}(Y)
&=\mathbb E[2(\nu+2J)]+\operatorname{Var}(\nu+2J)\\
&=2\nu+2\lambda+4\operatorname{Var}(J)
=2\nu+4\lambda.
\end{aligned}
$$

</details>

For $$t\ge1/2$$, the moment generating function diverges because the $$J=0$$ component alone has positive weight and a divergent moment generating function. To compute cumulants, expand

$$
\begin{aligned}
\log M_Y(t)
&=-\frac{\nu}{2}\log(1-2t)+\frac{\lambda t}{1-2t}\\
&=\sum_{r=1}^\infty
 2^{r-1}\left(\frac{\nu}{r}+\lambda\right)t^r,
 \qquad \lvert t\rvert<\tfrac12.
\end{aligned}
$$

Multiplying the coefficient of $$t^r$$ by $$r!$$ gives the cumulant of order $$r$$, namely $$2^{r-1}(r-1)!(\nu+r\lambda)$$. The first two recover the mean and variance. Standardizing the next two gives skewness and excess kurtosis

$$
\gamma_1=\frac{2^{3/2}(\nu+3\lambda)}{(\nu+2\lambda)^{3/2}},
\qquad
\gamma_2=\frac{12(\nu+4\lambda)}{(\nu+2\lambda)^2}.
$$

### Independent sums, simulation, and normal limit {#noncentral-chi-square-additivity-and-limit}

If $$Y_1,Y_2$$ are independent and $$Y_i\sim\chi_{\nu_i}^2(\lambda_i)$$, then $$Y_1+Y_2\sim\chi_{\nu_1+\nu_2}^2(\lambda_1+\lambda_2)$$. Multiplying their moment generating functions adds the degrees of freedom in the power factor and the noncentralities in the exponential factor. To simulate the law, draw $$J\sim\operatorname{Pois}(\lambda/2)$$ and then draw $$Y\sim\operatorname{Gamma}((\nu+2J)/2,2)$$ conditional on the sampled value of $$J$$.

As either $$\nu$$ or $$\lambda$$ tends to infinity, centering and scaling by the mean and standard deviation give

$$
\frac{Y-(\nu+\lambda)}{\sqrt{2(\nu+2\lambda)}}
\xrightarrow{d}\mathcal N(0,1).
$$

<details class="math-proof" markdown="block">

<summary>Proof of the normal limit</summary>

Set $$m=\nu+\lambda$$, $$\sigma^2=2(\nu+2\lambda)$$, and $$W=(Y-m)/\sigma$$. For fixed $$t$$, expand the characteristic exponent at $$z=it/\sigma$$.

$$
\begin{aligned}
\log\varphi_W(t)
&=-mz-\tfrac{\nu}{2}\log(1-2z)
  +\frac{\lambda z}{1-2z}\\
&=-mz+(\nu+\lambda)z+(\nu+2\lambda)z^2
  +O\bigl((\nu+\lambda)\lvert z\rvert^3\bigr)\\
&=-t^2/2+O\!\left(\frac{\nu+\lambda}{(\nu+2\lambda)^{3/2}}\right).
\end{aligned}
$$

The logarithm here is the analytic exponent that equals zero at $$t=0$$. The remainder vanishes as $$\nu+2\lambda\to\infty$$. Thus $$\varphi_W(t)\to e^{-t^2/2}$$ for every real $$t$$, and Lévy's continuity theorem gives the limit.

</details>

## The noncentral chi distribution {#noncentral-chi-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Noncentral chi distribution)</p>

Let $$\nu>0$$ and $$\delta\ge0$$. If $$Y\sim\chi_\nu^2(\delta^2)$$, then $$R=\sqrt Y$$ has the **noncentral chi distribution** with degrees of freedom $$\nu$$ and noncentrality $$\delta$$. We write its law as $$\chi_\nu(\delta)$$.

</div>

For positive integer $$\nu=d$$, $$R$$ is the Euclidean length $$\lVert\boldsymbol Z+\boldsymbol\mu\rVert_2$$, where the coordinates of $$\boldsymbol Z$$ are independent standard normals and $$\lVert\boldsymbol\mu\rVert_2=\delta$$. The squared length $$R^2$$ has noncentrality $$\lambda=\delta^2$$. When $$\delta=0$$, $$R$$ has the central $$\chi_\nu$$ distribution.

### Density, CDF, quantiles, and simulation {#noncentral-chi-density-and-quantiles}

For $$r>0$$, the change of variable $$y=r^2$$ gives

$$
f_R(r)=2r f_Y(r^2),\qquad
F_R(r)=F_Y(r^2),\qquad
\mathbb P(R>r)=\mathbb P(Y>r^2).
$$

If $$Q_Y(u)$$ is the quantile of $$\chi_\nu^2(\delta^2)$$ for $$u\in(0,1)$$, the corresponding chi quantile is $$\sqrt{Q_Y(u)}$$.

The mixture also gives direct formulas. Take $$J\sim\operatorname{Pois}(\delta^2/2)$$. Since $$Y\mid J=j\sim\chi^2_{\nu+2j}$$, taking the square root gives $$R\mid J=j\sim\chi_{\nu+2j}$$. With $$f_{\chi_a},F_{\chi_a}$$ denoting the central chi density and CDF,

$$
\begin{aligned}
f_R(r)&=\sum_{j=0}^\infty
 e^{-\delta^2/2}\frac{(\delta^2/2)^j}{j!}\,f_{\chi_{\nu+2j}}(r),\\
F_R(r)&=\sum_{j=0}^\infty
 e^{-\delta^2/2}\frac{(\delta^2/2)^j}{j!}\,F_{\chi_{\nu+2j}}(r).
\end{aligned}
$$

To simulate the law for any $$\nu>0$$, draw $$J$$ from the Poisson distribution, draw $$Y$$ from the conditional gamma distribution, and return $$R=\sqrt Y$$. For positive integer $$\nu=d$$, one can instead draw $$d$$ independent standard normal coordinates, add a fixed vector of length $$\delta$$, and compute the Euclidean norm.

### Moments of the noncentral radius {#noncentral-chi-moments}

For $$s>-\nu$$, use the central chi moment with $$\nu+2j$$ degrees of freedom conditionally on $$J=j$$, then average over $$J$$.

$$
\mathbb E[R^s]
=2^{s/2}\sum_{j=0}^\infty
 e^{-\delta^2/2}\frac{(\delta^2/2)^j}{j!}
 \frac{\Gamma((\nu+2j+s)/2)}{\Gamma((\nu+2j)/2)}.
$$

For $$s\le-\nu$$, the $$J=0$$ component already has an infinite moment and has positive weight. For $$s>-\nu$$, Stirling's formula gives the gamma ratio in the sum order $j^{s/2}$ as $j\to\infty$, and the Poisson weights ensure convergence. Taking $$s=1$$ gives the mean of $$R$$. For $$s=2$$, use $$R^2=Y$$ directly to get

$$
\mathbb E[R^2]=\nu+\delta^2,\qquad
\operatorname{Var}(R)=\nu+\delta^2-\bigl(\mathbb E[R]\bigr)^2.
$$

### A one-dimensional example {#folded-normal-example}

Let $$X\sim\mathcal N(2,1)$$. Then $$Y=X^2\sim\chi_1^2(4)$$ and $$R=\lvert X\rvert\sim\chi_1(2)$$. The distribution of $$\lvert X\rvert$$ is called the **folded normal distribution**. To obtain $$\mathbb P(R\le2)$$, write the event as an interval for $$X$$.

$$
\mathbb P(R\le2)
=\mathbb P(-2\le X\le2)
=\Phi(0)-\Phi(-4)
\approx0.49997.
$$

This is also $$\mathbb P(Y\le4)$$. The example converts the radius threshold $$2$$ to the squared threshold $$4$$, and the radial noncentrality $$\delta=2$$ to the squared noncentrality $$\lambda=4$$.

**Two-dimensional example.** Let $$X_1\sim\mathcal N(1,1)$$ and $$X_2\sim\mathcal N(0,1)$$ be independent. The radius $$R=\sqrt{X_1^2+X_2^2}$$ has distribution $$\chi_2(1)$$. To compute $$\mathbb P(R\le2)$$, use the Poisson mixture with mean $$\lambda/2=1/2$$ at the squared threshold $$y=4$$. Each $$F_{2+2j}(4)$$ is evaluated by the finite Erlang sum. Summing the terms from $$j=0$$ through $$11$$ gives $$\mathbb P(R\le2)\approx0.73099$$. The omitted Poisson probability is less than $$3.3\times10^{-13}$$.

## Summary of the relationships {#summary}

| Distribution | Quantity in the Gaussian representation |
| --- | --- |
| $$\chi_d^2$$ | Squared length $$\lVert\boldsymbol Z\rVert_2^2$$ |
| $$\chi_d$$ | Length $$\lVert\boldsymbol Z\rVert_2$$ |
| $$\chi_d^2(\lambda)$$ | Squared length $$\lVert\boldsymbol Z+\boldsymbol\mu\rVert_2^2$$, with $$\lambda=\lVert\boldsymbol\mu\rVert_2^2$$ |
| $$\chi_d(\delta)$$ | Length $$\lVert\boldsymbol Z+\boldsymbol\mu\rVert_2$$, with $$\delta=\lVert\boldsymbol\mu\rVert_2$$ |

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.

