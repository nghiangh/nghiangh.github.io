---
title: Normal Distribution
slug: normal-distribution
topics: [statistics]
order: 40
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

The normal distribution is a location–scale family on the real line. Its multivariate extension describes several variables through a mean vector and a covariance matrix. We start with the standard normal density, then derive the rules for linear transformations, sums, and conditional distributions.

The notation $$\mathcal N(\mu,\sigma^2)$$ uses variance as its second parameter. For the underlying definitions of density, cumulative distribution, and covariance, see [Distribution]({{ '/writing/probability/distribution/' | relative_url }}) and [Expectation]({{ '/writing/probability/expectation/' | relative_url }}).

## The standard normal distribution

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Standard normal distribution)</p>

A random variable $$Z$$ has the **standard normal distribution**, written $$Z\sim\mathcal N(0,1)$$, if its density is

$$
\phi(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2},\qquad z\in\mathbb R.
$$

Its cumulative distribution function (CDF) is

$$
\Phi(z)=\mathbb P(Z\le z)=\int_{-\infty}^z\phi(u)\,du.
$$

</div>

Let $$I=\int_{\mathbb R}e^{-z^2/2}\,dz$$. Squaring the integral allows us to use polar coordinates on $$\mathbb R^2$$. Tonelli justifies the product integral because the integrand is nonnegative.

$$
\begin{aligned}
I^2
&=\int_{\mathbb R^2}e^{-(x^2+y^2)/2}\,dx\,dy\\
&=\int_0^{2\pi}\int_0^\infty e^{-r^2/2}r\,dr\,d\theta\\
&=2\pi\left[-e^{-r^2/2}\right]_{r=0}^{\infty}
=2\pi.
\end{aligned}
$$

As $$I>0$$, we obtain $$I=\sqrt{2\pi}$$. This gives the normalizing constant in $$\phi$$.

The density is even, so changing variables from $$u$$ to $$-u$$ gives $$\Phi(-z)=1-\Phi(z)$$ and $$\Phi(0)=1/2$$. Consequently,

$$
\mathbb P(a<Z\le b)=\Phi(b)-\Phi(a),\qquad
\mathbb P(\lvert Z\rvert\le c)=2\Phi(c)-1\quad(c\ge0).
$$

Since $$\phi>0$$ everywhere, $$\Phi$$ is continuous and strictly increasing. For $$0<p<1$$, the quantile $$z_p=\Phi^{-1}(p)$$ is the unique number satisfying $$\mathbb P(Z\le z_p)=p$$. Symmetry gives $$z_{1-p}=-z_p$$. The CDF integral is evaluated numerically, for example when finding $$z_{0.975}\approx1.96$$.

The derivative $$\phi'(z)=-z\phi(z)$$ gives the unique mode at $$0$$. Symmetry gives the median at $$0$$. Since $$\phi''(z)=(z^2-1)\phi(z)$$, the inflection points are at $$-1$$ and $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments and transforms of the standard normal)</p>

All absolute moments are finite. The odd moments vanish, and for $$k\ge1$$ the even moments are

$$
\mathbb E[Z^{2k}]=(2k-1)(2k-3)\cdots1=\frac{(2k)!}{2^k k!}.
$$

The moment generating function and the characteristic function are

$$
M_Z(t)=e^{t^2/2},
\qquad
\varphi_Z(t)=e^{-t^2/2},
\qquad t\in\mathbb R.
$$

In particular, $$\mathbb E[Z]=0$$ and $$\operatorname{Var}(Z)=1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The exponential tail of $$\phi$$ makes every power of $$\lvert Z\rvert$$ integrable. Odd moments vanish by symmetry. For $$n\ge2$$, integration by parts with $$\phi'(z)=-z\phi(z)$$ gives

   $$
   \begin{aligned}
   \mathbb E[Z^n]
   &=-\int_{\mathbb R}z^{n-1}\phi'(z)\,dz\\
   &=-\left[z^{n-1}\phi(z)\right]_{-\infty}^{\infty}
     +(n-1)\int_{\mathbb R}z^{n-2}\phi(z)\,dz\\
   &=(n-1)\mathbb E[Z^{n-2}].
   \end{aligned}
   $$

   The boundary terms vanish because the Gaussian tail decays faster than any polynomial. Starting from $$\mathbb E[Z^0]=1$$ gives the even moments.
2. Complete the square in the MGF integral.

   $$
   M_Z(t)
   =\frac{1}{\sqrt{2\pi}}\int_{\mathbb R} e^{tz-z^2/2}\,dz
   =e^{t^2/2}\int_{\mathbb R}\phi(z-t)\,dz
   =e^{t^2/2}.
   $$

3. Since all exponential moments exist, the complex extension of the MGF is analytic on the whole complex plane. It agrees with $$e^{t^2/2}$$ for real $$t$$. The identity theorem and evaluation at $$it$$ give $$\varphi_Z(t)=e^{-t^2/2}$$.

</details>

For example, $$\mathbb E[Z^4]=3$$, so the standard normal has kurtosis $$3$$ and excess kurtosis $$0$$.

## The normal location–scale family

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Normal distribution)</p>

For $$\mu\in\mathbb R$$ and $$\sigma>0$$, the law of $$X=\mu+\sigma Z$$ with $$Z\sim\mathcal N(0,1)$$ is denoted by $$\mathcal N(\mu,\sigma^2)$$. It has mean $$\mu$$, variance $$\sigma^2$$, and density

$$
f_X(x)=\frac{1}{\sigma}\phi\!\left(\frac{x-\mu}{\sigma}\right)
=\frac{1}{\sigma\sqrt{2\pi}}
 \exp\!\left[-\frac{(x-\mu)^2}{2\sigma^2}\right].
$$

When $$\sigma^2=0$$, we interpret $$\mathcal N(\mu,0)$$ as the point mass at $$\mu$$.

</div>

The density formula follows by differentiating $$F_X(x)=\Phi((x-\mu)/\sigma)$$. The same standardization gives

$$
\mathbb P(a<X\le b)
=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right),
\qquad
F_X^{-1}(p)=\mu+\sigma z_p.
$$

For instance, if $$X\sim\mathcal N(70,8^2)$$, then $$\mathbb P(62<X\le78)=2\Phi(1)-1\approx0.683$$. The probability inside $$\mu\pm2\sigma$$ is approximately $$0.9545$$, and the probability inside $$\mu\pm3\sigma$$ is approximately $$0.9973$$. These values come from the same formula $$2\Phi(c)-1$$.

### Affine transformations and independent sums

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Closure under affine maps and independent sums)</p>

If $$X\sim\mathcal N(\mu,\sigma^2)$$ and $$a,b$$ are constants, then $$aX+b\sim\mathcal N(a\mu+b,a^2\sigma^2)$$. If $$X_1,\ldots,X_n$$ are independent with $$X_j\sim\mathcal N(\mu_j,\sigma_j^2)$$, then

$$
\sum_{j=1}^n a_jX_j
\sim\mathcal N\left(\sum_{j=1}^n a_j\mu_j,\ \sum_{j=1}^n a_j^2\sigma_j^2\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For a single normal variable, the affine transformation rule for the MGF gives $$M_X(t)=e^{\mu t+\sigma^2t^2/2}$$. Applying the rule again with $$aX+b$$ changes the two coefficients to $$a\mu+b$$ and $$a^2\sigma^2$$. For the sum, independence gives

$$
M_{\sum_j a_jX_j}(t)
=\prod_{j=1}^n e^{a_j\mu_jt+a_j^2\sigma_j^2t^2/2}
=\exp\left(t\sum_{j=1}^n a_j\mu_j+\frac{t^2}{2}\sum_{j=1}^n a_j^2\sigma_j^2\right).
$$

This is the MGF of the stated normal law. Uniqueness of MGFs identifies the distribution.

</details>

In particular, the sample mean of an IID normal sample has the exact law $$\overline X_n\sim\mathcal N(\mu,\sigma^2/n)$$ for every $$n\ge1$$. For more general IID samples with finite positive variance, the [Central Limit Theorem]({{ '/writing/probability/central-limit-theorem/' | relative_url }}) gives a normal limit after centering and scaling. Also, $$Z^2$$ has the chi-squared distribution with one degree of freedom. Its CDF at $$x\ge0$$ is $$\mathbb P(-\sqrt x\le Z\le\sqrt x)=2\Phi(\sqrt x)-1$$.

## Normal approximation to the binomial

Let $$S_n$$ have the [binomial distribution]({{ '/writing/statistics/binomial-distribution/' | relative_url }}) with parameters $$n$$ and $$p$$, and write $$q=1-p$$. For fixed $$0<p<1$$, the [Central Limit Theorem]({{ '/writing/probability/central-limit-theorem/#binomial-approximation-and-continuity-correction' | relative_url }}) gives

$$
\frac{S_n-np}{\sqrt{npq}}\xrightarrow{d}\mathcal N(0,1).
$$

For an integer interval $$a\le S_n\le b$$, the continuity correction replaces the endpoints by $$a-\tfrac12$$ and $$b+\tfrac12$$ before standardizing.

$$
\mathbb P(a\le S_n\le b)\ \approx\
\Phi\!\left(\frac{b+\tfrac12-np}{\sqrt{npq}}\right)
-\Phi\!\left(\frac{a-\tfrac12-np}{\sqrt{npq}}\right).
$$

The corrected interval covers the unit-width cells centered at the integers from $$a$$ through $$b$$. The approximation is useful when both the expected success count $$np$$ and the expected failure count $$nq$$ are sufficiently large for the desired accuracy.

**Worked example.** For $$S_{60}\sim\operatorname{Bin}(60,0.4)$$, the exact probability of $$20\le S_{60}\le28$$ is the sum of nine binomial masses, approximately $$0.76466$$. The normal approximation has mean $$24$$ and variance $$14.4$$. The corrected endpoints are $$19.5$$ and $$28.5$$, giving

$$
\Phi\left(\frac{28.5-24}{\sqrt{14.4}}\right)
-\Phi\left(\frac{19.5-24}{\sqrt{14.4}}\right)
\approx0.76432.
$$

In terms of a proportion, the event is $$20/60\le\widehat p_{60}\le28/60$$. Multiplying the endpoints by the sample size recovers the integer count limits before the continuity correction.

## The multivariate normal distribution

A vector can have normal coordinates while its joint law depends on how those coordinates are related. The multivariate normal definition requires normality of every linear combination, which also controls those relationships.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Multivariate normal distribution)</p>

A random vector $$\boldsymbol X\in\mathbb R^d$$ is **multivariate normal**, or **jointly Gaussian**, if $$a^\top\boldsymbol X$$ has a one-dimensional normal law for every $$a\in\mathbb R^d$$. Constant linear combinations are allowed. We write $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$ for mean vector $$\boldsymbol\mu$$ and covariance matrix $$\Sigma$$.

</div>

### Construction and characteristic function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Gaussian construction and identification)</p>

Let $$\Sigma$$ be a symmetric positive semidefinite $$d\times d$$ matrix and let $$\boldsymbol\mu\in\mathbb R^d$$. Choose a matrix $$B$$ with $$BB^\top=\Sigma$$ and let $$\boldsymbol Z$$ have independent standard normal coordinates of the required dimension. Then $$\boldsymbol\mu+B\boldsymbol Z$$ has law $$\mathcal N_d(\boldsymbol\mu,\Sigma)$$. Its characteristic function is

$$
\varphi_{\boldsymbol X}(t)
=\mathbb E[e^{it^\top\boldsymbol X}]
=\exp\!\left(it^\top\boldsymbol\mu-\frac12 t^\top\Sigma t\right),
\qquad t\in\mathbb R^d.
$$

Every jointly Gaussian vector with this mean and covariance has the same law.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

A matrix square root exists by diagonalizing $$\Sigma$$ and taking the square root of each nonnegative eigenvalue. In the construction, $$a^\top\boldsymbol X=a^\top\boldsymbol\mu+(B^\top a)^\top\boldsymbol Z$$ is a weighted sum of independent normal variables. Its mean is $$a^\top\boldsymbol\mu$$ and its variance is $$\lVert B^\top a\rVert^2=a^\top\Sigma a$$. Thus the constructed vector is jointly Gaussian.

For any jointly Gaussian vector, the mean and variance of $$t^\top\boldsymbol X$$ are $$t^\top\boldsymbol\mu$$ and $$t^\top\Sigma t$$. Apply the one-dimensional normal characteristic function to this variable at argument $$1$$. This yields the displayed formula. Uniqueness of joint characteristic functions then identifies the law.

</details>

The multivariate MGF is similarly $$M_{\boldsymbol X}(t)=\mathbb E[e^{t^\top\boldsymbol X}]=\exp(t^\top\boldsymbol\mu+\tfrac12t^\top\Sigma t)$$. If $$\Sigma$$ is singular, then $$\boldsymbol X-\boldsymbol\mu$$ lies almost surely in the range of $$B$$, a proper linear subspace of $$\mathbb R^d$$.

### Joint density and covariance geometry

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Density of a nondegenerate Gaussian vector)</p>

If $$\Sigma$$ is positive definite, then $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$ has the joint density

$$
f_{\boldsymbol X}(x)=
\frac{\exp\!\left[-\tfrac12(x-\boldsymbol\mu)^\top
       \Sigma^{-1}(x-\boldsymbol\mu)\right]}
     {(2\pi)^{d/2}\sqrt{\det\Sigma}},
\qquad x\in\mathbb R^d.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Take an invertible square root $$B$$ with $$BB^\top=\Sigma$$. The independent standard normal coordinates give $$\boldsymbol Z$$ the joint density $$(2\pi)^{-d/2}\exp(-z^\top z/2)$$. In the change of variables $$x=\boldsymbol\mu+Bz$$, the inverse is $$z=B^{-1}(x-\boldsymbol\mu)$$ and its Jacobian has absolute determinant $$1/\sqrt{\det\Sigma}$$, since $$(\det B)^2=\det\Sigma$$. Moreover,

$$
z^\top z=(x-\boldsymbol\mu)^\top B^{-\top}B^{-1}(x-\boldsymbol\mu)
=(x-\boldsymbol\mu)^\top\Sigma^{-1}(x-\boldsymbol\mu).
$$

Substitute these two expressions into the transformed density.

</details>

The quadratic form in the exponent is the squared **Mahalanobis distance** from the mean. In an eigenbasis for $$\Sigma$$, it is $$\sum_{j=1}^d u_j^2/\lambda_j$$, where $$u_j$$ are centered coordinates and $$\lambda_j$$ are the covariance eigenvalues. Hence constant-density contours are ellipsoids with principal directions given by the eigenvectors and axis lengths proportional to $$\sqrt{\lambda_j}$$. Whitening by $$\Sigma^{-1/2}(\boldsymbol X-\boldsymbol\mu)$$ produces a standard Gaussian vector. Its squared Euclidean norm, and thus the squared Mahalanobis distance of $$\boldsymbol X$$, has a chi-squared law with $$d$$ degrees of freedom.

### Affine maps, marginals, and independence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Affine maps and independent Gaussian blocks)</p>

If $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$, then for a deterministic $$m\times d$$ matrix $$A$$ and $$b\in\mathbb R^m$$,

$$
A\boldsymbol X+b\sim\mathcal N_m(A\boldsymbol\mu+b,A\Sigma A^\top).
$$

In particular, subvectors are Gaussian, with the corresponding entries of $$\boldsymbol\mu$$ and submatrices of $$\Sigma$$. If $$\boldsymbol U,\boldsymbol V$$ are jointly Gaussian, the two blocks are independent exactly when their cross-covariance matrix is zero.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For any $$a\in\mathbb R^m$$, the projection $$a^\top(A\boldsymbol X+b)=(A^\top a)^\top\boldsymbol X+a^\top b$$ is normal. Linearity of expectation and the covariance identity give the displayed parameters. Selecting coordinates is a special case of the affine map.

If the blocks are independent, all cross-covariances are zero. In the other direction, zero cross-covariance makes the quadratic form in their joint characteristic function a sum of one term in each block. The mean term also separates. Thus the joint characteristic function is the product of the two marginal characteristic functions, which is the transform of the product law. Uniqueness gives independence.

</details>

If independent Gaussian vectors of the same dimension have means $$\mu_1,\mu_2$$ and covariances $$\Sigma_1,\Sigma_2$$, their sum has mean $$\mu_1+\mu_2$$ and covariance $$\Sigma_1+\Sigma_2$$ and is Gaussian. Indeed, each projection of the sum is a sum of independent normal projections.

The joint Gaussian assumption matters for independence. Take $$Z\sim\mathcal N(0,1)$$ and an independent fair sign $$S$$ taking values $$-1$$ and $$1$$. Put $$X=Z$$ and $$Y=SZ$$. Both marginals are standard normal by symmetry, and $$\operatorname{Cov}(X,Y)=\mathbb E[S]\mathbb E[Z^2]=0$$. Yet $$\lvert X\rvert=\lvert Y\rvert$$ almost surely. Moreover, $$X+Y=(1+S)Z$$ has an atom at zero of mass $$1/2$$ and is nonconstant, so it is neither a continuous normal nor a point mass. Hence the pair is not jointly Gaussian.

## The bivariate normal distribution

Let $$Z,W$$ be independent standard normals. For $$\sigma_X,\sigma_Y>0$$ and $$-1\le\rho\le1$$, construct

$$
X=\mu_X+\sigma_X Z,\qquad
Y=\mu_Y+\sigma_Y\bigl(\rho Z+\sqrt{1-\rho^2}\,W\bigr).
$$

Each coordinate has the stated mean and variance, and $$\operatorname{Cov}(X,Y)=\rho\sigma_X\sigma_Y$$ because the terms involving $$ZW$$ have expectation zero. Thus $$\rho$$ is their correlation. For $$\lvert\rho\rvert<1$$, the covariance matrix is invertible. With $$u=(x-\mu_X)/\sigma_X$$ and $$v=(y-\mu_Y)/\sigma_Y$$, the joint density from the multivariate formula becomes

$$
f_{X,Y}(x,y)=
\frac{1}{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\exp\!\left[-\frac{u^2-2\rho uv+v^2}{2(1-\rho^2)}\right].
$$

The determinant of the covariance matrix is $$\sigma_X^2\sigma_Y^2(1-\rho^2)$$. Its inverse produces the quadratic form in $$u,v$$ shown above. At $$\rho=0$$, the density factors into the product of the marginal densities. At $$\rho=1$$ or $$\rho=-1$$, the coefficient of $$W$$ is zero, so the pair lies on the line $$Y=\mu_Y+\rho(\sigma_Y/\sigma_X)(X-\mu_X)$$.

### Conditional distribution in the bivariate case

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditioning one normal variable on another)</p>

For the bivariate normal pair above, a version of the conditional law is

$$
Y\mid X=x\ \sim\
\mathcal N\left(
\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(x-\mu_X),
\ \sigma_Y^2(1-\rho^2)
\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The first equation in the representation gives $$Z=(X-\mu_X)/\sigma_X$$, so

$$
Y=\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(X-\mu_X)
  +\sigma_Y\sqrt{1-\rho^2}\,W.
$$

Because $$W$$ is independent of $$Z$$, it is independent of $$X$$. Conditioning on $$X=x$$ therefore replaces the affine term by its value at $$x$$ and leaves the law of $$W$$ unchanged. The resulting mean and variance are exactly the two parameters above.

</details>

For example, take $$\mu_X=10$$, $$\mu_Y=20$$, $$\sigma_X=2$$, $$\sigma_Y=4$$, and $$\rho=0.75$$. Then the conditional mean at $$X=12$$ is $$20+0.75(4/2)(12-10)=23$$ and the conditional variance is $$16(1-0.75^2)=7$$. Thus $$Y\mid X=12\sim\mathcal N(23,7)$$. The variance is the same for every conditioned value of $$x$$.

### Conditional distribution of Gaussian blocks

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditioning a multivariate normal)</p>

Suppose $$(\boldsymbol X,\boldsymbol Y)$$ is jointly Gaussian with means $$\boldsymbol\mu_X,\boldsymbol\mu_Y$$ and block covariance

$$
\Sigma=
\begin{pmatrix}
\Sigma_{XX}&\Sigma_{XY}\\
\Sigma_{YX}&\Sigma_{YY}
\end{pmatrix},
\qquad \Sigma_{YY}\ \text{invertible}.
$$

A version of the conditional law of $$\boldsymbol X$$ given $$\boldsymbol Y=y$$ is Gaussian with

$$
\begin{aligned}
\boldsymbol\mu_{X\mid y}
&=\boldsymbol\mu_X+\Sigma_{XY}\Sigma_{YY}^{-1}(y-\boldsymbol\mu_Y),\\
\Sigma_{X\mid Y}
&=\Sigma_{XX}-\Sigma_{XY}\Sigma_{YY}^{-1}\Sigma_{YX}.
\end{aligned}
$$

The covariance is the Schur complement of $$\Sigma_{YY}$$ in $$\Sigma$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Set $$C=\Sigma_{XY}\Sigma_{YY}^{-1}$$ and form the residual $$R=\boldsymbol X-\boldsymbol\mu_X-C(\boldsymbol Y-\boldsymbol\mu_Y)$$. The pair $$(R,\boldsymbol Y)$$ is jointly Gaussian by the affine-map theorem. Its cross-covariance is

$$
\operatorname{Cov}(R,\boldsymbol Y)
=\Sigma_{XY}-C\Sigma_{YY}=0,
$$

so $$R$$ is independent of $$\boldsymbol Y$$. Expanding the covariance of the residual gives

$$
\operatorname{Cov}(R)
=\Sigma_{XX}-C\Sigma_{YX}-\Sigma_{XY}C^\top+C\Sigma_{YY}C^\top
=\Sigma_{XX}-\Sigma_{XY}\Sigma_{YY}^{-1}\Sigma_{YX}.
$$

Now write $$\boldsymbol X=\boldsymbol\mu_X+C(\boldsymbol Y-\boldsymbol\mu_Y)+R$$. Given $$\boldsymbol Y=y$$ the first two terms are fixed and the independent residual retains its centered Gaussian law. This gives the stated conditional mean and covariance.

</details>

## Simulation by the Box–Muller transform

The polar-coordinate argument used to normalize the Gaussian density also yields a way to simulate two independent standard normals. If $$Z,W$$ are independent standard normals, writing $$(Z,W)=(R\cos\Theta,R\sin\Theta)$$ gives the polar density

$$
f_{R,\Theta}(r,\theta)=\frac1{2\pi} r e^{-r^2/2},
\qquad r>0,\quad 0\le\theta<2\pi.
$$

The factor $$r$$ is the Jacobian. The density factors into a uniform angle on $$[0,2\pi)$$ and a radius with CDF $$1-e^{-r^2/2}$$. Consequently, if $$U,V$$ are independent uniforms on $$(0,1)$$, then

$$
R=\sqrt{-2\log U},\qquad \Theta=2\pi V
$$

have the required independent radius and angle. The outputs $$R\cos\Theta$$ and $$R\sin\Theta$$ are independent standard normals. Applying $$\boldsymbol\mu+B\boldsymbol Z$$ to a vector of independent standard normals then simulates a Gaussian vector with covariance $$BB^\top$$.

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
