---
title: Gamma Distribution
slug: gamma-distribution
topics: [statistics]
order: 50
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

<!-- The gamma distribution describes positive quantities such as the waiting time until a specified number of events. For example, in a Poisson process, the time until the third arrival has a gamma distribution. The integral defining the gamma function provides the normalizing constant for the density. -->

## The gamma function {#the-gamma-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Gamma function)</p>

For real $$a>0$$, define

$$
\Gamma(a)=\int_0^\infty t^{a-1}e^{-t}\,dt.
$$

</div>

There are two endpoints to check. On $$(0,1]$$, the integrand is bounded above by $$t^{a-1}$$, whose integral is $$1/a$$. On $$[1,\infty)$$, the function $$t^{a-1}e^{-t/2}$$ is bounded because exponential decay dominates powers. Thus $$t^{a-1}e^{-t}$$ is bounded on the tail by a constant times $$e^{-t/2}$$. The integrand is positive, so the integral is positive. For $$a\le0$$, the displayed Euler integral diverges at zero because $$e^{-t}\ge e^{-1}$$ on $$(0,1]$$ and $$\int_0^1t^{a-1}\,dt=+\infty$$.

One change of variables will recur throughout the article. For $$a,c>0$$, set $$u=cx$$ and $$dx=du/c$$. Then

$$
\int_0^\infty x^{a-1}e^{-cx}\,dx
=c^{-a}\int_0^\infty u^{a-1}e^{-u}\,du
=\frac{\Gamma(a)}{c^a}.
$$

### Recurrence and special values {#recurrence-and-special-values}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Gamma recurrence and special values)</p>

For every $$a>0$$, $$\Gamma(a+1)=a\Gamma(a)$$. For each integer $$m\ge0$$,

$$
\Gamma(m+1)=m!,\qquad
\Gamma\!\left(m+\tfrac12\right)
=\frac{(2m)!}{4^m m!}\sqrt{\pi}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**Recurrence.** Integrate $$\Gamma(a+1)$$ by parts with $$u=t^a$$ and $$dv=e^{-t}\,dt$$.

$$
\begin{aligned}
\Gamma(a+1)
&=\int_0^\infty t^a e^{-t}\,dt\\
&=\bigl[-t^a e^{-t}\bigr]_0^\infty
  +a\int_0^\infty t^{a-1}e^{-t}\,dt\\
&=a\Gamma(a).
\end{aligned}
$$

The boundary term vanishes because $$t^a\to0$$ at zero and $$t^a e^{-t}\to0$$ at infinity. Direct integration gives $$\Gamma(1)=\int_0^\infty e^{-t}\,dt=1$$. Repeated use of the recurrence gives $$\Gamma(m+1)=m!$$, including $$m=0$$.

**Half-integer arguments.** For $$a=1/2$$, substitute $$t=u^2/2$$, so $$dt=u\,du$$. The [standard normal]({{ '/writing/statistics/normal-distribution/#the-standard-normal-distribution' | relative_url }}) density integrates to $$1/2$$ on the positive half-line. Hence

$$
\Gamma\!\left(\tfrac12\right)
=\sqrt2\int_0^\infty e^{-u^2/2}\,du
=\sqrt2\,\frac{\sqrt{2\pi}}{2}
=\sqrt\pi.
$$

Applying the recurrence gives $$\Gamma(m+\tfrac12)=\sqrt\pi\,\prod_{j=0}^{m-1}(j+\tfrac12)$$. The product is the product of the odd integers from $$1$$ to $$2m-1$$ divided by $$2^m$$. Removing the even factors from $$(2m)!$$ gives the stated formula.

</details>

More generally, for a nonnegative integer $$r$$, the recurrence gives the gamma ratio

$$
\frac{\Gamma(a+r)}{\Gamma(a)}
=a^{\overline r}
=\prod_{j=0}^{r-1}(a+j),\qquad a^{\overline 0}=1.
$$

The notation $$a^{\overline r}$$ denotes the **rising factorial**. For example, $$a^{\overline 3}=a(a+1)(a+2)$$. This ratio will appear in the moment formulas.

### Log-convexity and Stirling's approximation {#log-convexity-and-stirling-approximation}

The gamma function is **log-convex** on $$(0,\infty)$$, meaning that $$\log\Gamma$$ is convex. For $$a,b>0$$ and $$0<\eta<1$$, factor the integrand at $$\eta a+(1-\eta)b$$ as $$(t^{a-1}e^{-t})^\eta(t^{b-1}e^{-t})^{1-\eta}$$. Hölder's inequality with exponents $$1/\eta$$ and $$1/(1-\eta)$$ gives

$$
\Gamma(\eta a+(1-\eta)b)
\le\Gamma(a)^\eta\Gamma(b)^{1-\eta}.
$$

Taking logarithms gives the defining convexity inequality. For large positive arguments, Stirling's formula gives

$$
\Gamma(x+1)\sim \sqrt{2\pi x}\left(\frac{x}{e}\right)^x,
\qquad x\to\infty.
$$

Here $$\sim$$ means the ratio of the two sides tends to $$1$$. Taking $$x=m$$ to be a positive integer and using $$\Gamma(m+1)=m!$$ yields Stirling's formula for factorials.

### Incomplete gamma functions {#incomplete-gamma-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Lower and upper incomplete gamma functions)</p>

For $$a>0$$ and $$z\ge0$$, split Euler's integral at $$z$$ to define

$$
\gamma(a,z)=\int_0^z t^{a-1}e^{-t}\,dt,\qquad
\Gamma(a,z)=\int_z^\infty t^{a-1}e^{-t}\,dt.
$$

The function $$\gamma(a,z)$$ is the lower incomplete gamma function, and $$\Gamma(a,z)$$ is the upper incomplete gamma function. They satisfy $$\gamma(a,z)+\Gamma(a,z)=\Gamma(a)$$.

</div>

Integration by parts on $$[z,\infty)$$ gives $$\Gamma(a+1,z)=a\Gamma(a,z)+z^a e^{-z}$$. The extra term comes from the boundary at $$z$$. Combining this relation with $$\Gamma(a+1)=a\Gamma(a)$$ gives $$\gamma(a+1,z)=a\gamma(a,z)-z^a e^{-z}$$. Dividing the two integrals by $$\Gamma(a)$$ gives the complementary probabilities used for the gamma distribution.

## Standard gamma law and scaling {#gamma-density-and-distribution-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Gamma distribution)</p>

Let $$k>0$$ and $$b>0$$. A random variable $$X$$ has the gamma distribution, written $$X\sim\operatorname{Gamma}(k,b)$$, if its density is

$$
f_X(x)=\frac{x^{k-1}e^{-x/b}}{\Gamma(k)b^k},
\qquad x>0.
$$

We may take $$f_X(x)=0$$ for $$x\le0$$. The parameter $$k$$ is the **shape**, and $$b$$ is the **scale**. The case $$b=1$$ is the standard gamma distribution.

</div>

The density is nonnegative. Substituting $$u=x/b$$ in the integral of the numerator gives $$\int_0^\infty x^{k-1}e^{-x/b}\,dx=b^k\Gamma(k)$$, so the density integrates to $$1$$. The same change of variables gives $$X/b\sim\operatorname{Gamma}(k,1)$$. More generally, for $$c>0$$,

$$
X\sim\operatorname{Gamma}(k,b)
\quad\Longrightarrow\quad
cX\sim\operatorname{Gamma}(k,cb).
$$

Set $$\lambda=1/b$$, the **rate**. In rate form the density is $$f_X(x)=\lambda^k x^{k-1}e^{-\lambda x}/\Gamma(k)$$ for $$x>0$$. If $$X$$ measures time, $$b$$ has units of time and $$\lambda$$ has units of inverse time. Throughout this article, the second argument of $$\operatorname{Gamma}(k,b)$$ is the scale $$b$$.

### Cumulative distribution, upper tail, and quantiles {#gamma-cdf-and-quantiles}

For $$x>0$$, integrate the density over $$(0,x]$$ and $$(x,\infty)$$. Substituting $$u=t/b$$ in each integral gives

$$
F_X(x)=\frac{\gamma(k,x/b)}{\Gamma(k)},\qquad
\mathbb P(X>x)=\frac{\Gamma(k,x/b)}{\Gamma(k)}.
$$

For $$x\le0$$, the cumulative distribution is zero. Write $$P(k,z)=\gamma(k,z)/\Gamma(k)$$ for the regularized lower gamma function. For $$0<u<1$$, the quantile of $$X$$ is $$b\,P^{-1}(k,u)$$, where the inverse is taken in $$z$$ with $$k$$ held fixed. The quantile is unique because the density is positive on $$(0,\infty)$$. For general $$k$$, quantiles are evaluated numerically.

### Density shape and mode {#density-shape-and-mode}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Shape of the gamma density)</p>

- For $$0<k<1$$, the density is strictly decreasing on $$(0,\infty)$$ and diverges to infinity as $$x\downarrow0$$.
- For $$k=1$$, the density is strictly decreasing and has right-hand limit $$1/b$$ at zero.
- For $$k>1$$, the density rises to its mode $$b(k-1)$$ and then falls.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$x>0$$, differentiate $$\log f_X(x)$$ and multiply by $$f_X(x)$$. Differentiate again to study curvature.

$$
\begin{aligned}
f_X'(x)
&=\frac{f_X(x)}{x}\left(k-1-\frac{x}{b}\right),\\
f_X''(x)
&=\frac{f_X(x)}{x^2}
\left[\left(\frac{x}{b}-(k-1)\right)^2-(k-1)\right].
\end{aligned}
$$

Since $$f_X(x)/x>0$$, the sign of the first derivative is determined by $$k-1-x/b$$. For $$k\le1$$ it is always negative. For $$k>1$$ it changes from positive to negative at $$x=b(k-1)$$. At the boundary zero, the factor $$x^{k-1}$$ determines the limit because $$e^{-x/b}\to1$$.

The second derivative locates the inflection points on $$(0,\infty)$$. If $$0<k\le1$$, then $$f_X''(x)>0$$ throughout the interval. If $$1<k\le2$$, only $$b(k-1+\sqrt{k-1})$$ is a positive root. If $$k>2$$, both roots $$b(k-1\pm\sqrt{k-1})$$ are positive. The second derivative is positive outside the two roots and negative between them.

</details>

## Moments and transforms {#moments-and-transforms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of the gamma distribution)</p>

Let $$X\sim\operatorname{Gamma}(k,b)$$. For every real $$r>-k$$,

$$
\mathbb E[X^r]=b^r\frac{\Gamma(k+r)}{\Gamma(k)}.
$$

If $$r\le-k$$, then $$\mathbb E[X^r]=+\infty$$. For a nonnegative integer $$m$$, $$\mathbb E[X^m]=b^m k^{\overline m}$$. In particular,

$$
\mathbb E[X]=kb,\qquad
\mathbb E[X^2]=k(k+1)b^2,\qquad
\operatorname{Var}(X)=kb^2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Multiply the density by $$x^r$$ and substitute $$u=x/b$$. When $$r>-k$$, the gamma argument $$k+r$$ is positive and

$$
\begin{aligned}
\mathbb E[X^r]
&=\frac{1}{b^k\Gamma(k)}\int_0^\infty x^{k+r-1}e^{-x/b}\,dx\\
&=\frac{b^r}{\Gamma(k)}\int_0^\infty u^{k+r-1}e^{-u}\,du
=b^r\frac{\Gamma(k+r)}{\Gamma(k)}.
\end{aligned}
$$

If $$r\le-k$$, the integrand on $$(0,b]$$ is bounded below by a positive constant times $$x^{k+r-1}$$, which is not integrable near zero. When $$r=m$$ is a nonnegative integer, the recurrence gives the gamma ratio in rising-factorial form. Setting $$m=1$$ and $$m=2$$ and subtracting $$(\mathbb E[X])^2$$ from $$\mathbb E[X^2]$$ gives the variance.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Gamma moment generating and characteristic functions)</p>

For $$X\sim\operatorname{Gamma}(k,b)$$, the moment generating function is finite for $$t<1/b$$ and is given by

$$
M_X(t)=(1-bt)^{-k}.
$$

For $$t\ge1/b$$, $$\mathbb E[e^{tX}]=+\infty$$. The characteristic function exists for every $$s\in\mathbb R$$ and is given by

$$
\varphi_X(s)=(1-ibs)^{-k}.
$$

The complex power uses the principal logarithm, since $$1-ibs$$ always has real part $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$t<1/b$$, put $$c=1/b-t>0$$. Multiplying the density by $$e^{tx}$$ changes the exponent to $$-cx$$. Substituting $$u=cx$$ yields

$$
M_X(t)
=\frac{1}{b^k\Gamma(k)}\int_0^\infty x^{k-1}e^{-cx}\,dx
=\frac{c^{-k}}{b^k}
=(1-bt)^{-k}.
$$

At $$t=1/b$$, the tail integral is proportional to $$\int_1^\infty x^{k-1}\,dx$$ and diverges. For $$t>1/b$$, the integrand is larger still. To obtain the characteristic function, consider $$\mathbb E[e^{zX}]$$ on $$\operatorname{Re}z<1/b$$. On any compact subset of this half-plane, the integrand and its derivatives in $$z$$ are dominated by powers of $$x$$ times an exponentially decreasing function in the tail. The integral is therefore analytic in $$z$$. The expression $$(1-bz)^{-k}$$ is analytic on the same half-plane and agrees with the integral for real $$z$$ there. The identity theorem permits substituting $$z=is$$ to obtain $$\varphi_X(s)$$.

</details>

### Skewness and kurtosis {#skewness-and-kurtosis}

Write $$K_X(t)=\log M_X(t)=-k\log(1-bt)$$. Its derivative of order $$r$$ at zero gives the cumulant $$\kappa_r=k(r-1)!b^r$$. The third cumulant is the third central moment. The fourth cumulant is the fourth central moment minus three times the squared variance. Thus the skewness $$\gamma_1$$ and excess kurtosis $$\gamma_2$$ are

$$
\gamma_1=\frac{2kb^3}{(kb^2)^{3/2}}=\frac{2}{\sqrt k},\qquad
\gamma_2=\frac{6kb^4}{(kb^2)^2}=\frac{6}{k}.
$$

The ordinary kurtosis is $$3+\gamma_2=3+6/k$$. Both skewness and excess kurtosis depend only on $$k$$, and both tend to zero as $$k$$ increases.

## Independent sums and infinite divisibility {#independent-sums-and-divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sums of independent gamma variables with a common scale)</p>

Let $$X_1,\ldots,X_m$$ be independent, with $$X_j\sim\operatorname{Gamma}(k_j,b)$$ and a common scale $$b$$. Then

$$
\sum_{j=1}^{m}X_j
\sim\operatorname{Gamma}\left(\sum_{j=1}^{m}k_j,b\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$t<1/b$$, independence factors the moment generating function into a product.

$$
M_{\sum_{j=1}^m X_j}(t)
=\prod_{j=1}^m (1-bt)^{-k_j}
=(1-bt)^{-\sum_{j=1}^m k_j}.
$$

This is the moment generating function of a gamma distribution with shape equal to the sum of the $$k_j$$. It is finite in a neighborhood of zero and identifies the distribution uniquely.

</details>

For every integer $$m\ge1$$, take $$m$$ IID variables with distribution $$\operatorname{Gamma}(k/m,b)$$. Their sum has distribution $$\operatorname{Gamma}(k,b)$$. This decomposition for every $$m$$ proves [infinite divisibility]({{ '/writing/probability/special-families/#infinitely-divisible-distributions' | relative_url }}).

<!-- ## Exponential, Erlang, and chi-squared laws {#exponential-erlang-and-chi-square}

### Exponential waiting and Poisson arrivals {#erlang-and-poisson-arrivals}

Setting $$k=1$$ and $$\Gamma(1)=1$$ gives the density $$f_X(x)=b^{-1}e^{-x/b}$$ for $$x>0$$. Thus $$\operatorname{Gamma}(1,b)$$ is the exponential distribution of rate $$\lambda=1/b$$. When $$k=m$$ is a positive integer, $$\operatorname{Gamma}(m,b)$$ is called the **Erlang distribution**. It is the law of a sum of $$m$$ independent exponential variables with common rate $$\lambda$$.

In a Poisson process of rate $$\lambda$$, let $$N(t)$$ count arrivals by time $$t$$ and let $$T_m$$ be the time of the $$m$$th arrival. Since $$N(t)\sim\operatorname{Pois}(\lambda t)$$ and $$\{T_m>t\}=\{N(t)<m\}$$,

$$
\mathbb P(T_m>t)
=e^{-\lambda t}\sum_{j=0}^{m-1}\frac{(\lambda t)^j}{j!},
\qquad t\ge0.
$$

This is also the upper tail of $$\operatorname{Gamma}(m,b)$$ with $$b=1/\lambda$$. Indeed, $$\Gamma(1,z)=e^{-z}$$. Dividing $$\Gamma(m+1,z)=m\Gamma(m,z)+z^m e^{-z}$$ by $$\Gamma(m+1)=m\Gamma(m)$$ gives

$$
\frac{\Gamma(m+1,z)}{\Gamma(m+1)}
=\frac{\Gamma(m,z)}{\Gamma(m)}
+e^{-z}\frac{z^m}{m!}.
$$

Induction gives $$\Gamma(m,z)/\Gamma(m)=e^{-z}\sum_{j=0}^{m-1}z^j/j!$$. Taking $$z=\lambda t$$ produces the tail of $$T_m$$, so $$T_m\sim\operatorname{Gamma}(m,1/\lambda)$$.

**Example.** Suppose a system receives arrivals according to a Poisson process with an average of one arrival every two minutes. The time to the third arrival has distribution $$\operatorname{Gamma}(3,2)$$, mean $$6$$ minutes, and standard deviation $$\sqrt{12}$$ minutes. The probability of waiting more than eight minutes is

$$
e^{-4}\left(1+4+\frac{4^2}{2!}\right)=13e^{-4}\approx0.2381.
$$

### Chi-squared distribution {#chi-square-as-gamma}

If $$Z\sim\mathcal N(0,1)$$, then for $$x>0$$,

$$
\mathbb P(Z^2\le x)=2\Phi(\sqrt x)-1,\qquad
f_{Z^2}(x)=\frac{\phi(\sqrt x)}{\sqrt x}
=\frac{x^{-1/2}e^{-x/2}}{\sqrt{2\pi}}.
$$

Comparing with the gamma density and using $$\Gamma(1/2)=\sqrt\pi$$ gives $$Z^2\sim\operatorname{Gamma}(1/2,2)$$. The sum of squares of $$\nu$$ independent standard normals, for a positive integer $$\nu$$, has a chi-squared distribution with $$\nu$$ degrees of freedom. By the common-scale sum theorem,

$$
W\sim\chi_\nu^2
\quad\Longleftrightarrow\quad
W\sim\operatorname{Gamma}\!\left(\frac{\nu}{2},2\right).
$$

The gamma law on the right also defines the chi-squared distribution for every real $$\nu>0$$.

## Normal approximation for large shape {#normal-approximation}

Let $$X_k\sim\operatorname{Gamma}(k,b)$$ with fixed $$b>0$$. Set

$$
Z_k=\frac{X_k-kb}{b\sqrt{k}}.
$$

As $$k\to\infty$$, $$Z_k\xrightarrow{d}\mathcal N(0,1)$$. For positive integer $$k$$, this follows from the [central limit theorem]({{ '/writing/probability/central-limit-theorem/' | relative_url }}) since $$X_k$$ is the sum of $$k$$ IID exponential variables. For real $$k$$, the characteristic function gives a direct proof.

<details class="math-proof" markdown="block">

<summary>Proof for real shape parameters</summary>

For fixed $$s\in\mathbb R$$, standardization gives $$\varphi_{Z_k}(s)=e^{-is\sqrt{k}}(1-is/\sqrt{k})^{-k}$$. Substitute $$u=is/\sqrt{k}$$ into the expansion $$-\log(1-u)=u+u^2/2+O(\lvert u\rvert^3)$$ at zero. The exponent becomes

$$
-is\sqrt{k}-k\log(1-is/\sqrt{k})
=-\frac{s^2}{2}+O(k^{-1/2}).
$$

Thus $$\varphi_{Z_k}(s)\to e^{-s^2/2}$$, the characteristic function of the standard normal. Lévy's continuity theorem gives convergence in distribution.

</details>

**Example.** For $$X\sim\operatorname{Gamma}(25,2)$$, the mean is $$50$$ and the standard deviation is $$10$$. The normal approximation gives $$\mathbb P(X\le60)\approx\Phi(1)\approx0.84134$$. The finite Erlang sum gives $$1-e^{-30}\sum_{j=0}^{24}30^j/j!\approx0.84276$$. -->

## Gamma distribution as an exponential family {#exponential-family-form}

For $$x>0$$, the density can be written as

$$
f_X(x)=\exp\!\left[(k-1)\log x-\frac{x}{b}
-\bigl(\log\Gamma(k)+k\log b\bigr)\right].
$$

Thus the gamma family is a two-parameter exponential family with natural statistic vector $$(\log x,x)^\top$$ and natural parameter vector $$(k-1,-1/b)^\top$$. The term $$\log\Gamma(k)+k\log b$$ is the log normalizing constant.

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
- Stein, E. M., & Shakarchi, R. (2003). [*Complex Analysis*](https://press.princeton.edu/books/hardcover/9780691113852/complex-analysis). Princeton Lectures in Analysis, vol. II. Princeton University Press. Chapter 6, §1 for the gamma function and Appendix A, §2 for Stirling's formula.
