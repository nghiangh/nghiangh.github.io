---
title: Expectation
slug: expectation
topics: [probability]
order: 85
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space. All random variables are real-valued unless stated otherwise. Write $$\mu_X=\mathbb P\circ X^{-1}$$ for the law of $$X$$, $$F_X(x)=\mathbb P(X\le x)$$ for its CDF, and $$\mathbf 1_A$$ for the indicator of an event $$A$$.

## Expectation as a Lebesgue integral

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Expectation and integrability)</p>

For $$X\ge0$$ almost surely, its expectation is the [Lebesgue integral]({{ '/writing/lebesgue-integral/' | relative_url }}) $$\mathbb E[X]=\int_\Omega X\,d\mathbb P\in[0,\infty]$$. For a signed variable, put $$X^+=\max(X,0)$$ and $$X^-=\max(-X,0)$$. Define

$$
\mathbb E[X]=\mathbb E[X^+]-\mathbb E[X^-]
$$

when at least one term is finite. The expectation is undefined if both terms are infinite. It is a finite real number exactly when $$\mathbb E[\lvert X\rvert]<\infty$$. In that case $$X\in L^1(\mathbb P)$$ and its expectation is called its mean.

</div>

The construction proceeds in three steps:

1. For $$A\in\mathcal F$$, put $$\mathbb E[\mathbf 1_A]=\mathbb P(A)$$. For a nonnegative simple variable $$S=\sum_{j=1}^{m}a_j\mathbf 1_{A_j}$$ on disjoint events, set $$\mathbb E[S]=\sum_{j=1}^{m}a_j\mathbb P(A_j)$$.
2. For a nonnegative $$X$$, take the supremum of $$\mathbb E[S]$$ over all simple $$S$$ with $$0\le S\le X$$. An increasing simple approximation $$S_n\uparrow X$$ gives $$\mathbb E[X]=\lim_n\mathbb E[S_n]$$.
3. For signed variables use $$X=X^+-X^-$$ and $$\lvert X\rvert=X^++X^-$$. The latter identity shows why finite expectation requires both parts to be integrable.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Linearity, order, and equality)</p>

For integrable $$X,Y$$ and $$a,b\in\mathbb R$$,

$$
\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y],
\qquad
\lvert\mathbb E[X]\rvert\le\mathbb E[\lvert X\rvert].
$$

If $$X\le Y$$ almost surely then $$\mathbb E[X]\le\mathbb E[Y]$$. Under this order assumption, equality of the means holds exactly when $$X=Y$$ almost surely. Expectations depend only on the almost-sure equivalence class.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Integrability of $$aX+bY$$ follows from $$\lvert aX+bY\rvert\le\lvert a\rvert\lvert X\rvert+\lvert b\rvert\lvert Y\rvert$$. Lebesgue integration gives linearity. Apply monotonicity of the integral to $$-\lvert X\rvert\le X\le\lvert X\rvert$$ to obtain the absolute-value bound.
2. If $$Z\ge0$$ and $$\mathbb E[Z]=0$$, then $$Z\ge m^{-1}\mathbf 1_{\{Z\ge1/m\}}$$ for each integer $$m\ge1$$. Thus $$\mathbb P(Z\ge1/m)=0$$. Their countable union is $$\{Z>0\}$$, so $$Z=0$$ almost surely.
3. Apply step 2 to $$Z=Y-X$$ to obtain the equality criterion. Integrals of variables that agree almost surely are equal because modifying an integrand on a null event leaves the integral unchanged.

</details>

For example, if $$X$$ has the standard Cauchy density $$[\pi(1+x^2)]^{-1}$$, then $$\int_0^\infty x/[\pi(1+x^2)]\,dx=\infty$$, so both $$\mathbb E[X^+]$$ and $$\mathbb E[X^-]$$ are infinite. The integral over each symmetric interval $$[-R,R]$$ is zero, while the expectation is undefined. If an integrable $$X$$ has the same law as $$-X$$, symmetry does give $$\mathbb E[X]=-\mathbb E[X]=0$$.

## Computing expectation from a distribution

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Integration against the law)</p>

If $$h$$ is Borel measurable and $$h(X)\ge0$$ almost surely or $$\mathbb E[\lvert h(X)\rvert]<\infty$$, then

$$
\mathbb E[h(X)]
=\int_{\mathbb R}h(x)\,\mu_X(dx)
=\int_{\mathbb R}h(x)\,dF_X(x).
$$

If $$X$$ has a countable support $$D$$ with PMF $$p_X$$, the integral is $$\sum_{x\in D}h(x)p_X(x)$$. If $$X$$ has Lebesgue density $$f_X$$, it is $$\int_{\mathbb R}h(x)f_X(x)\,dx$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$h=\mathbf 1_B$$ both sides equal $$\mathbb P(X\in B)$$ by the definition of the pushforward law. Finite linearity gives the identity for nonnegative simple $$h$$. An increasing simple approximation and monotone convergence give the nonnegative case. Apply that case to $$h^+$$ and $$h^-$$ and subtract when $$h(X)$$ is integrable. The sum and PDF formulas use the density of $$\mu_X$$ with respect to counting measure on $$D$$ or Lebesgue measure, respectively.

</details>

This identity also applies to jointly distributed random variables: integrate $$h(x,y)$$ against the joint law $$\mu_{X,Y}$$. If $$X,Y$$ are independent, this law is $$\mu_X\otimes\mu_Y$$. For integrable $$u(X)$$ and $$v(Y)$$, Tonelli first gives $$\mathbb E[\lvert u(X)v(Y)\rvert]=\mathbb E[\lvert u(X)\rvert]\mathbb E[\lvert v(Y)\rvert]<\infty$$. Fubini then gives $$\mathbb E[u(X)v(Y)]=\mathbb E[u(X)]\mathbb E[v(Y)]$$.

### Tail formulas and moments

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Tail integration and tail sums)</p>

For $$X\ge0$$ and $$r>0$$,

$$
\mathbb E[X^r]=r\int_0^\infty t^{r-1}\mathbb P(X>t)\,dt.
$$

For an integrable signed $$X$$,

$$
\mathbb E[X]=\int_0^\infty\mathbb P(X>t)\,dt
-\int_0^\infty\mathbb P(X<-t)\,dt.
$$

If $$N$$ takes values in $$\{0,1,\ldots\}$$, then

$$
\mathbb E[N^r]=\sum_{k=0}^{\infty}\bigl((k+1)^r-k^r\bigr)\mathbb P(N>k).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For each $$x\ge0$$, $$x^r=\int_0^\infty r t^{r-1}\mathbf 1_{\{x>t\}}\,dt$$. Substitute $$X$$ for $$x$$ and apply Tonelli to interchange the two nonnegative integrals.
2. Apply the result with $$r=1$$ to $$X^+$$ and $$X^-$$. For $$t\ge0$$ the corresponding tail events are $$\{X>t\}$$ and $$\{X<-t\}$$.
3. For an integer $$n\ge0$$, the sum of $$((k+1)^r-k^r)\mathbf 1_{\{n>k\}}$$ over $$k\ge0$$ telescopes to $$n^r$$. Take expectations using monotone convergence of the nonnegative partial sums.

</details>

The **raw** and **central** moments of integer order $$k$$ are $$m_k=\mathbb E[X^k]$$ and $$c_k=\mathbb E[(X-\mathbb E[X])^k]$$ when the absolute moment of that order is finite. On a probability space, Jensen applied to $$t\mapsto t^{q/p}$$ for $$1\le q\le p$$ gives $$\lVert X\rVert_q\le\lVert X\rVert_p$$. Thus a finite higher absolute moment also ensures finiteness of the lower raw and central moments. If $$N$$ is geometric on $$\{1,2,\ldots\}$$ with success probability $$p\in(0,1]$$, then $$\mathbb P(N>k)=(1-p)^k$$ and the case $$r=1$$ of the tail sum gives $$\mathbb E[N]=1/p$$. If $$X$$ has Pareto tail $$\mathbb P(X>t)=t^{-\alpha}$$ for $$t\ge1$$ and $$\mathbb P(X\ge1)=1$$, then $$\mathbb E[X^r]=\alpha/(\alpha-r)$$ for $$0<r<\alpha$$ and is infinite for $$r\ge\alpha$$.

### Quantile representation

For $$0<u<1$$ let $$Q_X(u)=\inf\{x:F_X(x)\ge u\}$$. Right continuity and monotonicity of $$F_X$$ give $$Q_X(u)\le x$$ exactly when $$u\le F_X(x)$$. Hence if $$U$$ is uniform on $$(0,1)$$, $$\mathbb P(Q_X(U)\le x)=F_X(x)$$. The law identity gives

$$
\mathbb E[h(X)]=\int_0^1 h(Q_X(u))\,du
$$

under the same assumptions as above. This formula works for discrete, continuous, and mixed laws.

## Passing expectation through limits, sums, and integrals

All limits and inequalities in the following statements may hold almost surely. The proofs are the corresponding Lebesgue integral results applied to $$\mathbb P$$. See [Lebesgue Integral]({{ '/writing/lebesgue-integral/#interchanging-limits-sums-and-integrals' | relative_url }}) for their measure-theoretic proofs.

| Result | Assumptions | Conclusion |
|---|---|---|
| Monotone convergence | $$0\le X_n\uparrow X$$ | $$\mathbb E[X_n]\uparrow\mathbb E[X]$$, allowing infinity |
| Fatou's lemma | $$X_n\ge0$$ | $$\mathbb E[\liminf_n X_n]\le\liminf_n\mathbb E[X_n]$$ |
| Dominated convergence | $$X_n\to X$$ and $$\lvert X_n\rvert\le G$$ for some $$G\in L^1$$ | $$\mathbb E[\lvert X_n-X\rvert]\to0$$ and $$\mathbb E[X_n]\to\mathbb E[X]$$ |
| Bounded convergence | $$X_n\to X$$ and $$\lvert X_n\rvert\le C<\infty$$ for a deterministic constant $$C$$ | The dominated convergence conclusion, since $$\mathbb E[C]=C$$ |

In the decreasing case, if $$X_n\downarrow X$$ with $$X_n\ge0$$ and $$\mathbb E[X_1]<\infty$$, apply monotone convergence to $$X_1-X_n\uparrow X_1-X$$ and subtract from $$\mathbb E[X_1]$$. This gives $$\mathbb E[X_n]\downarrow\mathbb E[X]$$.

For a nonnegative sequence $$Z_n$$, monotone convergence of partial sums gives $$\mathbb E[\sum_n Z_n]=\sum_n\mathbb E[Z_n]$$. For signed $$Z_n$$, a sufficient condition is $$\sum_n\mathbb E[\lvert Z_n\rvert]<\infty$$. Applying the nonnegative formula to $$\lvert Z_n\rvert$$ shows that the sum of the absolute values is finite almost surely and integrable. It dominates all signed partial sums, so dominated convergence gives the same interchange. Likewise, for a jointly measurable function $$w(t,\omega)$$ on a product with a $$\sigma$$-finite measure $$\nu$$,

$$
\mathbb E\left[\int w(t,\omega)\,\nu(dt)\right]
=\int \mathbb E[w(t,\cdot)]\,\nu(dt)
$$

by Tonelli if $$w\ge0$$ or by Fubini if $$\int\mathbb E[\lvert w(t,\cdot)\rvert]\,\nu(dt)<\infty$$.

These hypotheses matter. On $$(0,1]$$ with uniform probability, $$X_n=n\mathbf 1_{(0,1/n]}$$ tends to zero at every outcome and has $$\mathbb E[X_n]=1$$ for every $$n$$. See [Convergence of Random Variables]({{ '/writing/convergence-of-random-variables/#uniform-integrability-and-convergence-in-mean' | relative_url }}) for the uniform integrability criterion that recovers convergence of expectations from convergence in probability.

## Convexity and Jensen's inequality

A function $$g:I\to\mathbb R$$ on an interval $$I$$ is **convex** if for every $$x,y\in I$$ and every $$\alpha\in[0,1]$$,

$$
g\bigl(\alpha x+(1-\alpha)y\bigr)
\le \alpha g(x)+(1-\alpha)g(y).
$$

It is **strictly convex** if the inequality is strict whenever $$x\ne y$$ and $$0<\alpha<1$$. Geometrically, the graph of $$g$$ lies below the chord joining $$(x,g(x))$$ and $$(y,g(y))$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Jensen's inequality)</p>

Let $$X$$ be integrable with values in an interval $$I$$. If $$g:I\to\mathbb R$$ is convex and $$g(X)$$ is integrable, then

$$
g(\mathbb E[X])\le\mathbb E[g(X)].
$$

For a concave $$g$$ the inequality reverses.

</div>

Recall that $$g$$ is convex if for all $$x,y\in I$$ and $$\alpha\in[0,1]$$,

$$
g\bigl(\alpha x+(1-\alpha)y\bigr)
\le \alpha g(x)+(1-\alpha)g(y).
$$

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **From two points to a finite average.**

   Let $$\overline x_n=(x_1+\cdots+x_n)/n$$. View it as the average of the first $$n-1$$ points combined with the last point, using weights $$(n-1)/n$$ and $$1/n$$.

   $$
   \overline x_n=\frac{n-1}{n}\overline x_{n-1}+\frac1n x_n.
   $$

   The two-point definition and induction give

   $$
   \begin{aligned}
   g(\overline x_n)
   &\le \frac{n-1}{n}g(\overline x_{n-1})+\frac1n g(x_n)\\
   &\le \frac1n\sum_{i=1}^{n-1}g(x_i)+\frac1n g(x_n)
   =\frac1n\sum_{i=1}^{n}g(x_i).
   \end{aligned}
   $$

2. **From a finite average to an expectation.**

   If $$X$$ takes values $$x_1,\ldots,x_n$$ with probabilities $$p_1,\ldots,p_n$$, its expectation is a weighted average. The same induction uses weights $$1-p_n$$ and $$p_n$$ at the last step and replaces $$\overline x_{n-1}$$ with $$\sum_{i<n}p_i x_i/(1-p_n)$$. Remove zero weights, and if a single weight equals one the inequality is an equality. Thus

   $$
   g(\mathbb E[X])
   =g\left(\sum_{i=1}^n p_i x_i\right)
   \le\sum_{i=1}^n p_i g(x_i)
   =\mathbb E[g(X)].
   $$

3. **Pass to a general random variable.**

   If $$X$$ is constant almost surely, equality is immediate. Otherwise its mean lies in the interior of $$I$$. Fix an interior point $$c$$. Approximate $$X$$ by finite-valued $$X_n$$ by clipping it at distance $$n$$ from $$c$$ and rounding toward $$c$$ on a grid of spacing $$1/n$$ centered at $$c$$. Keep any included endpoints of $$I$$ unchanged when $$X$$ equals them. Then $$X_n\to X$$ almost surely and $$X_n$$ lies between $$X$$ and $$c$$. Consequently $$\lvert X_n\rvert\le\lvert X\rvert+\lvert c\rvert$$ and, by convexity, $$g(X_n)\le H=\max\{g(X),g(c)\}$$.

   Dominated convergence gives $$\mathbb E[X_n]\to\mathbb E[X]$$. A finite convex function is continuous in the interior of its interval, so $$g(\mathbb E[X_n])\to g(\mathbb E[X])$$ and $$g(X_n)\to g(X)$$ almost surely. Applying Fatou's lemma to $$H-g(X_n)\ge0$$ gives $$\limsup_n\mathbb E[g(X_n)]\le\mathbb E[g(X)]$$. The finite-valued inequality from step 2 now gives

   $$
   g(\mathbb E[X])
   \le \limsup_{n\to\infty}\mathbb E[g(X_n)]
   \le \mathbb E[g(X)].
   $$

   If $$g$$ is strictly convex and $$X$$ is nonconstant, the events $$A=\{X\le\mathbb E[X]\}$$ and $$A^c$$ both have positive probability. The means of $$X$$ under the two restricted probability measures are different, because the mean on $$A^c$$ is strictly larger than $$\mathbb E[X]$$. Apply strict two-point convexity to these two means with weights $$\mathbb P(A)$$ and $$\mathbb P(A^c)$$, then apply Jensen within each event. This makes the overall inequality strict. For concave $$g$$, apply the convex result to $$-g$$.

</details>

For example, if $$X$$ takes the values $$1,2,3$$ with equal probability and $$g(x)=x^2$$, then squaring the average gives $$g(\mathbb E[X])=2^2=4$$, while averaging the squares gives $$\mathbb E[g(X)]=(1+4+9)/3=14/3$$.

Jensen's inequality also holds for an integrable random vector $$\boldsymbol X$$ taking values in a convex domain when $$g$$ is convex on that domain, $$\mathbb E[\boldsymbol X]$$ lies in its interior, and $$g(\boldsymbol X)$$ is integrable. In the scalar case, choosing $$g(x)=\lvert x\rvert^p$$ for $$p\ge1$$ gives $$\lvert\mathbb E[X]\rvert^p\le\mathbb E[\lvert X\rvert^p]$$. Choosing the concave function $$g(x)=\log x$$ gives $$\mathbb E[\log X]\le\log\mathbb E[X]$$ for $$X>0$$ with both expectations finite. For a positive variable uniformly distributed over finitely many values, exponentiating the latter inequality compares their geometric and arithmetic means.

## Variance and standardization

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Variance and standard deviation)</p>

For $$X\in L^1$$ with mean $$m=\mathbb E[X]$$, the variance is $$\operatorname{Var}(X)=\mathbb E[(X-m)^2]$$, with $$+\infty$$ allowed. The standard deviation is $$\sigma_X=\sqrt{\operatorname{Var}(X)}$$. The variance is finite exactly when $$X\in L^2$$.

</div>

To check finiteness, the bounds $$(X-m)^2\le 2X^2+2m^2$$ and $$X^2\le2(X-m)^2+2m^2$$ give both directions. If $$X\in L^2$$, then $$X\in L^1$$ by Cauchy–Schwarz with the constant function $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Variance identities and the best constant predictor)</p>

For $$X\in L^2$$, $$a,b,c\in\mathbb R$$ and $$m=\mathbb E[X]$$,

$$
\begin{aligned}
\operatorname{Var}(X)&=\mathbb E[X^2]-m^2,\\
\operatorname{Var}(aX+b)&=a^2\operatorname{Var}(X),\\
\mathbb E[(X-c)^2]&=\operatorname{Var}(X)+(m-c)^2.
\end{aligned}
$$

The unique constant minimizing the mean squared error is $$c=m$$. Also, $$\operatorname{Var}(X)=0$$ if and only if $$X=m$$ almost surely.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Write $$X-c=(X-m)+(m-c)$$. Squaring and averaging removes the cross term because $$\mathbb E[X-m]=0$$. This gives the third identity, which gives the first upon taking $$c=0$$. Centering $$aX+b$$ gives $$a(X-m)$$, and taking the second moment yields the scaling law. The squared error over constants is minimized at $$c=m$$, and the zero-integral criterion for $$(X-m)^2$$ gives the last claim.

</details>

For $$0<\sigma_X<\infty$$, the **standard score** $$Z=(X-m)/\sigma_X$$ has $$\mathbb E[Z]=0$$ and $$\operatorname{Var}(Z)=1$$. For $$Y=aX+b$$ with $$a\ne0$$, the standard score of $$Y$$ is $$\operatorname{sgn}(a)Z$$. The standardized moments of orders three and four, when finite, are the skewness and kurtosis. The excess kurtosis is $$\mathbb E[Z^4]-3$$.

For an indicator $$B=\mathbf 1_A$$, we have $$B^2=B$$, so $$\operatorname{Var}(B)=p(1-p)$$ with $$p=\mathbb P(A)$$. For $$U\sim\operatorname{Unif}(a,b)$$ with $$a<b$$, integrating against the constant density on $$(a,b)$$ gives $$\mathbb E[U]=(a+b)/2$$ and $$\mathbb E[U^2]=(a^2+ab+b^2)/3$$. Subtracting the square of the mean gives $$\operatorname{Var}(U)=(b-a)^2/12$$.

## Covariance and correlation

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Covariance and correlation)</p>

For $$X,Y\in L^2$$, let $$m_X=\mathbb E[X]$$ and $$m_Y=\mathbb E[Y]$$. Define

$$
\operatorname{Cov}(X,Y)=\mathbb E[(X-m_X)(Y-m_Y)].
$$

If both variances are positive, define the correlation

$$
\rho_{X,Y}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

</div>

The product of centered variables is integrable by Cauchy–Schwarz. Expanding gives $$\operatorname{Cov}(X,Y)=\mathbb E[XY]-m_Xm_Y$$. Covariance is symmetric, bilinear, and unchanged by adding constants to the arguments. Indeed, centering is linear, multiplication is commutative, and each term in the bilinear expansion is integrable. In particular, $$\operatorname{Cov}(X,X)=\operatorname{Var}(X)$$ and

$$
\begin{aligned}
\operatorname{Cov}\Bigl(\sum_i a_i X_i,\sum_j b_j Y_j\Bigr)
&=\sum_{i,j}a_i b_j\operatorname{Cov}(X_i,Y_j),\\
\operatorname{Var}\Bigl(\sum_{i=1}^n a_i X_i\Bigr)
&=\sum_{i=1}^n a_i^2\operatorname{Var}(X_i)
  +2\sum_{1\le i<j\le n}a_i a_j\operatorname{Cov}(X_i,X_j).
\end{aligned}
$$

Independent variables in $$L^2$$ have covariance zero by the product expectation formula. If the $$X_i$$ are pairwise uncorrelated with common variance $$\sigma^2$$, the variance of their mean is $$\sigma^2/n$$. For events $$A,B$$, the identity $$\mathbf 1_A\mathbf 1_B=\mathbf 1_{A\cap B}$$ gives $$\operatorname{Cov}(\mathbf 1_A,\mathbf 1_B)=\mathbb P(A\cap B)-\mathbb P(A)\mathbb P(B)$$.

Zero covariance can also occur under dependence. For $$X\sim\operatorname{Unif}(-1,1)$$ and $$Y=X^2$$, symmetry gives $$\mathbb E[X]=\mathbb E[X^3]=0$$. Thus $$\operatorname{Cov}(X,Y)=0$$ even though $$Y$$ is a nonconstant function of $$X$$. For instance, the event $$\{Y\le1/4\}=\{\lvert X\rvert\le1/2\}$$ has probability $$1/2$$ and cannot be independent of itself.

### Correlation bounds and the covariance matrix

Cauchy–Schwarz applied to the centered variables gives

$$
\lvert\operatorname{Cov}(X,Y)\rvert\le\sigma_X\sigma_Y,\qquad
-1\le\rho_{X,Y}\le1
$$

when the correlation is defined. Equality in absolute value is equivalent to $$Y-m_Y=b(X-m_X)$$ almost surely for a nonzero constant $$b$$, by the equality condition in Cauchy–Schwarz. Its sign is the sign of the correlation. Correlation is the covariance of the two standard scores. For $$a,c\ne0$$, $$\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\rho_{X,Y}$$.

For a random vector $$\boldsymbol X\in\mathbb R^d$$ with square-integrable coordinates, the covariance matrix is

$$
\Sigma=\mathbb E[(\boldsymbol X-\boldsymbol m)(\boldsymbol X-\boldsymbol m)^\top],
\qquad \boldsymbol m=\mathbb E[\boldsymbol X].
$$

It is symmetric positive semidefinite because $$v^\top\Sigma v=\operatorname{Var}(v^\top\boldsymbol X)\ge0$$ for every deterministic $$v$$. Centering before an affine map $$A\boldsymbol X+b$$ gives $$A(\boldsymbol X-\boldsymbol m)$$, so its covariance matrix is $$A\Sigma A^\top$$.

<!-- ### Best affine predictor

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Least-squares prediction from one variable)</p>

If $$X,Y\in L^2$$ and $$\sigma_X^2>0$$, the unique coefficients minimizing $$\mathbb E[(Y-a-bX)^2]$$ are

$$
b_*=\frac{\operatorname{Cov}(X,Y)}{\sigma_X^2},
\qquad
a_*=m_Y-b_*m_X.
$$

The minimum error is $$\sigma_Y^2-\operatorname{Cov}(X,Y)^2/\sigma_X^2$$, equal to $$\sigma_Y^2(1-\rho_{X,Y}^2)$$ when $$\sigma_Y>0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Put $$X_c=X-m_X$$, $$Y_c=Y-m_Y$$, and $$C=\operatorname{Cov}(X,Y)$$. The error is $$Y_c-bX_c+(m_Y-a-bm_X)$$. Since the centered term has mean zero,

$$
\begin{aligned}
\mathbb E[(Y-a-bX)^2]
&=(m_Y-a-bm_X)^2+\sigma_Y^2-2bC+b^2\sigma_X^2\\
&=(m_Y-a-bm_X)^2+\sigma_X^2(b-b_*)^2
  +\sigma_Y^2-\frac{C^2}{\sigma_X^2}.
\end{aligned}
$$

Both squares vanish uniquely at $$a_*,b_*$$. At the minimizer the residual has mean zero and covariance zero with $$X$$, since $$\operatorname{Cov}(X,Y-a_*-b_*X)=C-b_*\sigma_X^2=0$$.

</details> -->

## Generating functions

Generating functions are special tools for manipulating complicated density of cummulative probablistic functions. We will see the advantages of these functions in the proof of the Central Limit Theorem or the construction of various useful distributions in statistics. At some special points such as $$0$$ or $$1$$, generating functions can construct the moment or probabilistic measure of random variables, which is the reason for the name **generating**.

### Probability generating function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Probability generating function - PGF)</p>

For a variable $$N$$ taking values in $$\{0,1,\ldots\}$$, with $$p_j=\mathbb P(N=j)$$, define

$$
G_N(z)=\mathbb E[z^N]=\sum_{j=0}^{\infty}p_j z^j,\qquad \lvert z\rvert\le1,
$$

with $$z^0=1$$ including at $$z=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recovering probabilities from the PGF)</p>

Let $$N$$ be a nonnegative integer-valued random variable with PGF $$G_N$$. Then for every integer $$k\ge0$$,

$$
\mathbb P(N=k)=\frac{G_N^{(k)}(0)}{k!},
$$

where $$G_N^{(0)}=G_N$$. In particular, the PGF determines the probability mass function of $$N$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

On the event $$\{N=j\}$$, the variable $$z^N$$ equals $$z^j$$. Taking the expectation weights that value by $$p_j=\mathbb P(N=j)$$. Thus $$p_j$$ is the coefficient of $$z^j$$ in $$G_N(z)$$.

The series converges absolutely for $$\lvert z\rvert\le1$$ since $$\sum_j p_j=1$$, and it can be differentiated term by term for $$\lvert z\rvert<1$$. For $$k=0$$, evaluating directly at zero gives $$G_N(0)=p_0$$. For $$k\ge1$$, after $$k$$ derivatives we have the following contributions.

- Terms $$p_jz^j$$ with $$j<k$$ vanish because their degree is less than $$k$$.
- The term $$p_kz^k$$ becomes the constant $$k!p_k$$.
- Each term with $$j>k$$ still has a factor $$z^{j-k}$$, so it vanishes when evaluated at $$z=0$$.

Evaluating at zero therefore gives $$G_N^{(k)}(0)=k!p_k$$. Dividing by $$k!$$ gives the stated probability.

</details>

For example, if $$G_N(z)=0.2+0.5z+0.3z^2$$, then $$G_N(0)=0.2$$, $$G_N'(0)=0.5$$, and $$G_N''(0)=0.6$$. Dividing the last value by $$2!$$ gives $$\mathbb P(N=2)=0.3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Factorial moments from the PGF)</p>

Let $$N$$ be a nonnegative integer-valued random variable. For every integer $$k\ge1$$, define $$(N)_k=N(N-1)\cdots(N-k+1)$$, which is zero when $$N<k$$. Then

$$
G_N^{(k)}(1^-)=\mathbb E[(N)_k],
$$

where $$G_N^{(k)}(1^-)$$ is the limit of $$G_N^{(k)}(z)$$ as $$z\uparrow1$$, and the limit can be infinite. If $$\mathbb E[N^2]<\infty$$, then

$$
\mathbb E[N]=G_N'(1^-),
\qquad
\operatorname{Var}(N)=G_N''(1^-)+G_N'(1^-)-G_N'(1^-)^2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$0<z<1$$, differentiating the power series $$k$$ times gives

$$
G_N^{(k)}(z)=\sum_{j=k}^{\infty}(j)_k p_j z^{j-k}.
$$

Each summand is nonnegative and increases to $$(j)_k p_j$$ as $$z\uparrow1$$. Monotone convergence gives $$G_N^{(k)}(1^-)=\sum_{j\ge k}(j)_k p_j=\mathbb E[(N)_k]$$. The mean formula uses $$(N)_1=N$$. The variance formula follows from $$N^2=(N)_2+N$$ and $$\operatorname{Var}(N)=\mathbb E[N^2]-\mathbb E[N]^2$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (PGF of a sum of independent variables)</p>

Let $$N_1,\ldots,N_m$$ be independent nonnegative integer-valued random variables. For $$S_m=\sum_{j=1}^m N_j$$ and $$\lvert z\rvert\le1$$,

$$
G_{S_m}(z)=\prod_{j=1}^{m}G_{N_j}(z).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The identity $$z^{S_m}=\prod_{j=1}^m z^{N_j}$$ turns a sum into a product. Independence lets us factor its expectation, giving $$G_{S_m}(z)=\prod_{j=1}^m\mathbb E[z^{N_j}]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (PGF of a random sum)</p>

Let $$N_1,N_2,\ldots$$ be IID nonnegative integer-valued random variables and let $$K$$ be a nonnegative integer-valued random variable independent of the sequence. For $$S=\sum_{j=1}^K N_j$$, with $$S=0$$ when $$K=0$$,

$$
G_S(z)=G_K\bigl(G_{N_1}(z)\bigr),\qquad \lvert z\rvert\le1.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

On $$\{K=k\}$$ the sum has exactly $$k$$ terms. By independence of $$K$$ and the summands, the contribution of that event to the expectation is $$\mathbb P(K=k)G_{N_1}(z)^k$$ by the fixed-sum theorem. Summing over $$k$$ gives the PGF of $$K$$ evaluated at $$G_{N_1}(z)$$. The evaluation is valid since $$\lvert G_{N_1}(z)\rvert\le1$$ for $$\lvert z\rvert\le1$$.

</details>

<!-- | Law | PGF | Mean | Variance |
|---|---|---|---|
| Bernoulli$$(p)$$ | $$1-p+pz$$ | $$p$$ | $$p(1-p)$$ |
| Binomial$$(n,p)$$ | $$(1-p+pz)^n$$ | $$np$$ | $$np(1-p)$$ |
| Poisson$$(\lambda)$$ | $$e^{\lambda(z-1)}$$ | $$\lambda$$ | $$\lambda$$ |
| Geometric$$(p)$$ on $$\{0,1,\ldots\}$$ | $$p/[1-(1-p)z]$$ | $$(1-p)/p$$ | $$(1-p)/p^2$$ |

The binomial row follows by multiplying the PGFs of independent Bernoulli variables. For the Poisson row, substitute the PMF to get $$e^{-\lambda}\sum_{j\ge0}(\lambda z)^j/j!=e^{\lambda(z-1)}$$. Its first two factorial moments are $$\lambda$$ and $$\lambda^2$$. The geometric row follows from the geometric series with $$0<p\le1$$ and counts failures before the first success. Multiplying a Poisson PGF by another Poisson PGF adds their parameters, so a sum of independent Poisson variables is Poisson. -->

### Moment generating function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Moment generating function)</p>

For a real-valued $$X$$, define $$M_X(t)=\mathbb E[e^{tX}]$$ for real $$t$$, allowing the value $$+\infty$$. The usual moment and uniqueness results assume that $$M_X(t)<\infty$$ on an open interval containing zero.

</div>

The expectation can be computed from the law of $$X$$. With a mass function $$p_X$$ on a countable set $$D$$ or a Lebesgue density $$f_X$$, respectively, the formulas are

$$
M_X(t)=\sum_{x\in D}e^{tx}p_X(x),
\qquad
M_X(t)=\int_{\mathbb R}e^{tx}f_X(x)\,dx.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recovering moments from the MGF)</p>

Let $$X$$ be real-valued and suppose that $$M_X(-\delta)$$ and $$M_X(\delta)$$ are finite for some $$\delta>0$$. Then every absolute moment of $$X$$ is finite. For every integer $$k\ge0$$ and $$\lvert t\rvert<\delta$$,

$$
M_X^{(k)}(t)=\mathbb E[X^k e^{tX}],
\qquad
M_X^{(k)}(0)=\mathbb E[X^k].
$$

On the same interval, the power series of the MGF is

$$
M_X(t)=\sum_{k=0}^{\infty}\frac{\mathbb E[X^k]}{k!}\,t^k.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The endpoint assumptions give

$$
\mathbb E[e^{\delta\lvert X\rvert}]
\le M_X(\delta)+M_X(-\delta)<\infty.
$$

On any closed interval $$\lvert t\rvert\le r<\delta$$ and for each $$k$$, the derivative of the integrand satisfies

$$
\left\lvert\frac{d^k}{dt^k}e^{tX}\right\rvert
=\lvert X\rvert^k e^{tX}
\le C_{k,r}e^{\delta\lvert X\rvert},
$$

because $$u^k e^{-(\delta-r)u}$$ is bounded on $$u\ge0$$. This bounds every absolute moment by taking $$t=0$$. It also justifies repeated differentiation under the expectation by dominated convergence. Substituting $$t=0$$ turns the remaining factor $$e^{tX}$$ into $$1$$, giving the moment formula.

For the series, expand $$e^{tX}=\sum_{k\ge0}(tX)^k/k!$$. The sum of the absolute values is $$e^{\lvert t\rvert\lvert X\rvert}\le e^{\delta\lvert X\rvert}$$. We may therefore integrate the series term by term to obtain the coefficient $$\mathbb E[X^k]/k!$$ of $$t^k$$. As with the PGF, taking the $$k$$th derivative at zero multiplies this coefficient by $$k!$$. Here the result is the raw moment $$\mathbb E[X^k]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (MGF of an affine transformation)</p>

Let $$Y=aX+b$$ for real constants $$a,b$$. For every real $$t$$,

$$
M_Y(t)=e^{bt}M_X(at).
$$

In particular, $$M_Y(t)$$ is finite whenever $$M_X(at)$$ is finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Write $$e^{tY}=e^{bt}e^{atX}$$ and take expectations. The factor $$e^{bt}$$ is deterministic.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (MGF of a sum of independent variables)</p>

Let $$X_1,\ldots,X_n$$ be independent, and set $$S_n=\sum_{j=1}^nX_j$$. For each real $$t$$ at which all the individual MGFs are finite,

$$
M_{S_n}(t)=\prod_{j=1}^n M_{X_j}(t).
$$

If the variables are IID, the product is $$M_{X_1}(t)^n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Exponentiating the sum gives $$e^{tS_n}=\prod_{j=1}^n e^{tX_j}$$. The factors are independent, so the expectation of their product is the product of their expectations.

</details>

For a nonnegative integer-valued $$N$$, $$M_N(t)=G_N(e^t)$$ whenever the PGF series converges at $$e^t$$.

The **cumulant generating function** is $$K_X(t)=\log M_X(t)$$ at real $$t$$ where $$M_X(t)<\infty$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Mean and variance from the cumulant generating function)</p>

If $$M_X$$ is finite in an open interval containing zero, then

$$
K_X'(0)=\mathbb E[X],
\qquad
K_X''(0)=\operatorname{Var}(X).
$$

For a sum of independent variables, the cumulant generating functions add wherever all of them are finite.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Differentiating the logarithm gives

$$
K_X'(t)=\frac{M_X'(t)}{M_X(t)},
\qquad
K_X''(t)=\frac{M_X''(t)}{M_X(t)}-\left(\frac{M_X'(t)}{M_X(t)}\right)^2.
$$

At zero, $$M_X(0)=1$$, $$M_X'(0)=\mathbb E[X]$$, and $$M_X''(0)=\mathbb E[X^2]$$. The second derivative is therefore $$\mathbb E[X^2]-\mathbb E[X]^2=\operatorname{Var}(X)$$. For independent summands, taking the logarithm of the product of MGFs gives the sum of the cumulant generating functions.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniqueness of moment generating functions)</p>

If $$M_X(t)=M_Y(t)<\infty$$ on an open interval containing zero, then $$X$$ and $$Y$$ have the same law.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Choose $$\delta>0$$ such that both MGFs are finite at $$-\delta$$ and $$\delta$$. Their complex extensions $$z\mapsto\mathbb E[e^{zX}]$$ and $$z\mapsto\mathbb E[e^{zY}]$$ are analytic on the strip $$\lvert\operatorname{Re}z\rvert<\delta$$ by local exponential domination. They agree on a real interval around zero, so the identity theorem gives equality throughout the strip. Evaluating at $$z=it$$ gives equality of the characteristic functions for every real $$t$$. The [uniqueness theorem for characteristic functions]({{ '/writing/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}) then gives equality of the laws.

</details>

For an exponential variable with rate $$\lambda>0$$, integrate against its density.

$$
M_X(t)=\lambda\int_0^\infty e^{-(\lambda-t)x}\,dx
=\frac{\lambda}{\lambda-t}\qquad (t<\lambda).
$$

Differentiating gives $$M_X'(t)=\lambda/(\lambda-t)^2$$ and $$M_X''(t)=2\lambda/(\lambda-t)^3$$. At $$t=0$$ these yield $$\mathbb E[X]=1/\lambda$$ and $$\mathbb E[X^2]=2/\lambda^2$$. Hence $$\operatorname{Var}(X)=1/\lambda^2$$.

For a normal variable $$X\sim\mathcal N(m,\sigma^2)$$ with $$\sigma>0$$, write $$X=m+\sigma Z$$ for standard normal $$Z$$. The identity $$\sigma tz-z^2/2=-(z-\sigma t)^2/2+\sigma^2t^2/2$$ reduces the integral to a shifted standard normal density, giving $$M_X(t)=\exp(mt+\sigma^2t^2/2)$$ for all real $$t$$.

A variable may have all integer moments and still lack a finite MGF on any open interval about zero. For $$X=e^Z$$ with standard normal $$Z$$, $$\mathbb E[X^k]=\mathbb E[e^{kZ}]=e^{k^2/2}$$. For any $$t>0$$, the integrand for $$\mathbb E[e^{tX}]$$ is proportional to $$\exp(te^z-z^2/2)$$, which stays above a positive constant for all sufficiently large $$z$$. Hence $$M_X(t)=+\infty$$ for $$t>0$$.

### Characteristic functions and identification of laws

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Characteristic function)</p>

For any real-valued $$X$$, define

$$
\varphi_X(t)=\mathbb E[e^{itX}]
=\mathbb E[\cos(tX)]+i\,\mathbb E[\sin(tX)],
\qquad t\in\mathbb R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Basic properties of characteristic functions)</p>

Every real-valued random variable has a characteristic function. It is uniformly continuous on $$\mathbb R$$ and satisfies

$$
\varphi_X(0)=1,\qquad
\lvert\varphi_X(t)\rvert\le1,\qquad
\varphi_X(-t)=\overline{\varphi_X(t)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The expectation exists because $$\lvert e^{itX}\rvert=1$$. Substituting $$t=0$$ gives the first identity, the triangle inequality for expectation gives the bound, and $$e^{-itX}=\overline{e^{itX}}$$ gives conjugate symmetry. To prove uniform continuity, use

$$
\sup_{t\in\mathbb R}\lvert\varphi_X(t+h)-\varphi_X(t)\rvert
\le \mathbb E[\lvert e^{ihX}-1\rvert]\longrightarrow0
$$

as $$h\to0$$ by dominated convergence, since $$\lvert e^{ihX}-1\rvert\le2$$.

</details>

If $$X$$ has a Lebesgue density $$f_X$$, taking the expectation with respect to the law gives $$\varphi_X(t)=\int_{\mathbb R}e^{itx}f_X(x)\,dx$$. If $$X$$ is discrete, this is $$\sum_x e^{itx}\mathbb P(X=x)$$ over the support.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Recovering moments from the characteristic function)</p>

Let $$k\ge1$$ be an integer. If $$\mathbb E[\lvert X\rvert^k]<\infty$$, then $$\varphi_X$$ has continuous derivatives through order $$k$$. For every $$0\le j\le k$$,

$$
\varphi_X^{(j)}(t)=\mathbb E[(iX)^j e^{itX}],
\qquad
\mathbb E[X^j]=i^{-j}\varphi_X^{(j)}(0).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Each derivative of the integrand introduces a factor $$iX$$. For $$1\le j\le k$$, the difference quotient for differentiating the order-$$j-1$$ integrand is bounded in absolute value by $$\lvert X\rvert^j$$, since $$\lvert e^{ihX}-1\rvert\le\lvert hX\rvert$$. This bound is integrable under the moment hypothesis. Dominated convergence permits each differentiation and also gives continuity of the resulting derivative. At $$t=0$$, $$e^{itX}=1$$, so the derivative becomes $$i^j\mathbb E[X^j]$$.

</details>

For example, if $$X$$ takes $$-1$$ and $$1$$ with equal probability, then $$\varphi_X(t)=(e^{-it}+e^{it})/2=\cos t$$. Therefore $$\mathbb E[X]=\varphi_X'(0)/i=0$$ and $$\mathbb E[X^2]=-\varphi_X''(0)=1$$, giving $$\operatorname{Var}(X)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Characteristic function of an affine transformation)</p>

If $$Y=aX+b$$ for real constants $$a,b$$, then for every real $$t$$,

$$
\varphi_Y(t)=e^{itb}\varphi_X(at).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Since $$e^{it(aX+b)}=e^{itb}e^{i(at)X}$$, taking expectations gives the formula.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Characteristic function of a sum of independent variables)</p>

Let $$X_1,\ldots,X_n$$ be independent and $$S_n=\sum_{j=1}^nX_j$$. Then for every real $$t$$,

$$
\varphi_{S_n}(t)=\prod_{j=1}^n\varphi_{X_j}(t).
$$

For IID variables, this reduces to $$\varphi_{S_n}(t)=\varphi_{X_1}(t)^n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Write $$e^{itS_n}=\prod_{j=1}^n e^{itX_j}$$. The factors are bounded and independent, so the expectation of the product is the product of their expectations.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniqueness of characteristic functions)</p>

If $$\varphi_X(t)=\varphi_Y(t)$$ for every real $$t$$, then $$X$$ and $$Y$$ have the same law.

</div>

<details class="math-proof" markdown="block">
<summary>Proof by Gaussian smoothing</summary>

Take an independent standard normal variable $$Z$$ and $$s>0$$. By conditioning on the value of $$X$$, the law of $$X+sZ$$ has the density $$f_{X,s}(x)=\mathbb E[g_s(x-X)]$$, where $$g_s$$ is the density of $$sZ$$. The Fourier formula for a Gaussian is

$$
g_s(y)=\frac{1}{2\pi}\int_{\mathbb R}e^{-ity}e^{-s^2t^2/2}\,dt.
$$

Since $$e^{-s^2t^2/2}$$ is integrable, Fubini gives $$f_{X,s}(x)=(2\pi)^{-1}\int e^{-itx}e^{-s^2t^2/2}\varphi_X(t)\,dt$$. The same expression with $$Y$$ agrees when their characteristic functions coincide. For any bounded continuous $$h$$, let $$s\downarrow0$$ in $$\mathbb E[h(X+sZ)]=\mathbb E[h(Y+sZ)]$$ using dominated convergence. The expectations of all such test functions agree, so the laws agree.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Joint characteristic function)</p>

For a pair of real-valued random variables $$(X,Y)$$ on the same probability space, its joint characteristic function is

$$
\varphi_{X,Y}(s,t)=\mathbb E[e^{i(sX+tY)}],
\qquad (s,t)\in\mathbb R^2.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Joint characteristic functions and independence)</p>

The joint characteristic function determines the joint law and satisfies

$$
\varphi_X(t)=\varphi_{X,Y}(t,0),\qquad
\varphi_Y(t)=\varphi_{X,Y}(0,t),\qquad
\varphi_{aX+bY}(t)=\varphi_{X,Y}(at,bt).
$$

The variables $$X,Y$$ are independent if and only if $$\varphi_{X,Y}(s,t)=\varphi_X(s)\varphi_Y(t)$$ for every $$(s,t)\in\mathbb R^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The marginal and linear-combination identities follow by substitution in the joint transform. For uniqueness, the Gaussian smoothing proof extends to $$\mathbb R^2$$ using independent Gaussian noise in the two coordinates. The smoothing density and its Fourier formula are products of the one-dimensional formulas, so equal joint transforms give equal smoothed laws by Fubini. Letting the noise scale tend to zero shows that all bounded continuous test functions have the same expectations under the two original laws.

If $$X,Y$$ are independent, the expectation of $$e^{isX}e^{itY}$$ factors. Conversely, if it factors for every pair, the joint law has the same transform as the product of its two marginal laws. Uniqueness then identifies the joint law with that product, which is independence.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Lévy's continuity theorem)</p>

If $$X_n\xrightarrow{d}X$$, then $$\varphi_{X_n}(t)\to\varphi_X(t)$$ for every real $$t$$. Conversely, suppose $$\varphi_{X_n}(t)\to\varphi(t)$$ for every real $$t$$ and $$\varphi$$ is continuous at zero. Then $$\varphi$$ is the characteristic function of a probability law and the laws of $$X_n$$ converge weakly to that law.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For the forward direction, apply the [bounded continuous test]({{ '/writing/convergence-of-random-variables/#equivalent-tests-for-weak-convergence' | relative_url }}) to $$\cos(tx)$$ and $$\sin(tx)$$.

For the converse, write $$\varphi_n=\varphi_{X_n}$$. For any $$h>0$$, integrate the real parts of the characteristic functions over $$[-h,h]$$. Fubini gives

$$
\frac{1}{2h}\int_{-h}^{h}(1-\operatorname{Re}\varphi_n(t))\,dt
=\mathbb E\left[1-\frac{\sin(hX_n)}{hX_n}\right],
$$

with $$\sin u/u$$ defined as $$1$$ at $$u=0$$. The integrand inside the expectation is nonnegative, and it is at least $$1/2$$ on $$\{\lvert X_n\rvert\ge2/h\}$$. Thus

$$
\mathbb P(\lvert X_n\rvert\ge2/h)
\le\frac1h\int_{-h}^{h}(1-\operatorname{Re}\varphi_n(t))\,dt.
$$

Pointwise convergence and dominated convergence let us pass to the limit on the right for fixed $$h$$. Since $$\varphi(0)=1$$ and $$\varphi$$ is continuous at zero, the resulting bound tends to zero as $$h\downarrow0$$. Enlarging the bound on $$\lvert X_n\rvert$$ for any finitely many initial laws shows that the sequence of laws is tight.

By Helly's selection theorem, every subsequence of these tight laws has a further subsequence converging weakly to a probability law. The forward direction shows that every such limit has characteristic function $$\varphi$$. Uniqueness makes all the subsequential limits the same law, so the original sequence converges weakly to it.

</details>

Lévy's continuity theorem converts a limit of characteristic functions into a limit in distribution. This is the step used in characteristic-function proofs of the central limit theorem.

## Probability inequalities

These inequalities bound the probability of a large deviation using quantities such as a mean, a variance, or the range of each summand. We start with a bound for one nonnegative random variable and then apply it to squared and exponential deviations.

### Markov's inequality

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Markov's inequality)</p>

If $$Z\ge0$$ almost surely, $$\mathbb E[Z]<\infty$$, and $$t>0$$, then

$$
\mathbb P(Z\ge t)\le\frac{\mathbb E[Z]}{t}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

On $$\{Z\ge t\}$$ we have $$t\le Z$$. On its complement we have $$0\le Z$$ almost surely. Therefore

$$
t\mathbf 1_{\{Z\ge t\}}\le Z\quad\text{almost surely}.
$$

Taking expectations gives $$t\mathbb P(Z\ge t)\le\mathbb E[Z]$$. Divide by $$t$$.

</details>

For a real-valued $$X$$ and a fixed $$c\in\mathbb R$$, apply Markov's inequality with $$Z=\lvert X-c\rvert^p$$ for any $$p>0$$ with $$\mathbb E[\lvert X-c\rvert^p]<\infty$$. For $$\varepsilon>0$$,

$$
\mathbb P(\lvert X-c\rvert\ge\varepsilon)
=\mathbb P(Z\ge\varepsilon^p)
\le\frac{\mathbb E[\lvert X-c\rvert^p]}{\varepsilon^p}.
$$

More generally, if $$g$$ is nonnegative and nondecreasing with $$g(t)>0$$ and $$\mathbb E[g(X)]<\infty$$, then $$\{X\ge t\}\subseteq\{g(X)\ge g(t)\}$$. Markov applied to $$g(X)$$ bounds the first probability by $$\mathbb E[g(X)]/g(t)$$. Taking $$g(x)=e^{sx}$$ for $$s>0$$ gives the exponential Markov bound

$$
\mathbb P(X\ge t)\le e^{-st}M_X(s).
$$

The infimum over the positive $$s$$ for which the MGF is finite is a Chernoff bound. Hoeffding's inequality below uses this approach with centered bounded summands and an explicit upper bound on their MGFs.

### Chebyshev's inequality

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Chebyshev's inequality)</p>

If $$\mathbb E[X^2]<\infty$$ and $$\mu=\mathbb E[X]$$, then for every $$\varepsilon>0$$,

$$
\mathbb P(\lvert X-\mu\rvert\ge\varepsilon)
\le\frac{\operatorname{Var}(X)}{\varepsilon^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Use the moment bound from Markov's inequality with $$c=\mu$$ and $$p=2$$. The numerator is $$\mathbb E[(X-\mu)^2]=\operatorname{Var}(X)$$.

</details>

When $$\sigma_X>0$$, putting $$\varepsilon=k\sigma_X$$ gives $$\mathbb P(\lvert X-\mu\rvert\ge k\sigma_X)\le1/k^2$$ for $$k>0$$. For $$k\ge1$$ this bound can be attained: take a centered variable that puts probability $$1/(2k^2)$$ at each of $$-k$$ and $$k$$ and assigns the remaining mass to zero. Its variance is $$1$$ and its probability of an absolute deviation of at least $$k$$ is $$1/k^2$$.

For independent observations $$X_1,\ldots,X_n$$ with the same mean $$\mu$$ and variance $$\sigma^2<\infty$$, let $$M_n=n^{-1}\sum_{i=1}^n X_i$$. Independence makes the cross-covariances zero, so

$$
\mathbb E[M_n]=\mu,\qquad
\operatorname{Var}(M_n)=\frac{\sigma^2}{n},\qquad
\mathbb P(\lvert M_n-\mu\rvert\ge\varepsilon)
\le\frac{\sigma^2}{n\varepsilon^2}.
$$

### Hoeffding's inequality

For a bounded random variable we can apply Markov's inequality to an exponential. The following lemma controls its expectation using the width of the interval that contains the variable.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Lemma</span> (Hoeffding's lemma)</p>

If $$a\le X\le b$$ almost surely, then for every $$s\in\mathbb R$$,

$$
\mathbb E[e^{s(X-\mathbb E[X])}]
\le \exp\left(\frac{s^2(b-a)^2}{8}\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$a=b$$, the centered variable is zero almost surely and both sides equal $$1$$. Otherwise put $$Y=(X-a)/(b-a)$$, $$q=\mathbb E[Y]$$, and $$u=s(b-a)$$. Then $$0\le Y\le1$$ almost surely and $$s(X-\mathbb E[X])=u(Y-q)$$.
2. Convexity of $$y\mapsto e^{uy}$$ on $$[0,1]$$ gives $$e^{uY}\le(1-Y)+Ye^u$$. After taking expectations and centering, we obtain

   $$
   \mathbb E[e^{u(Y-q)}]\le e^{-uq}(1-q+qe^u).
   $$

3. Set $$h(u)=\log(1-q+qe^u)-uq$$ and $$r(u)=qe^u/(1-q+qe^u)$$. We have $$h(0)=h'(0)=0$$ and

   $$
   h''(u)=r(u)(1-r(u))\le\frac14
   $$

   because $$r(u)\in[0,1]$$. Taylor's theorem at $$0$$ gives $$h(u)\le u^2/8$$. Exponentiating and substituting $$u=s(b-a)$$ proves the bound.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Hoeffding's inequality)</p>

Let $$X_1,\ldots,X_n$$ be independent and satisfy $$a_i\le X_i\le b_i$$ almost surely for deterministic bounds $$a_i,b_i$$. Write $$S_n=\sum_{i=1}^n X_i$$ and $$V=\sum_{i=1}^n(b_i-a_i)^2$$. If $$V>0$$, then for every $$t>0$$,

$$
\begin{aligned}
\mathbb P(S_n-\mathbb E[S_n]\ge t)
&\le \exp\left(-\frac{2t^2}{V}\right),\\
\mathbb P(\lvert S_n-\mathbb E[S_n]\rvert\ge t)
&\le 2\exp\left(-\frac{2t^2}{V}\right).
\end{aligned}
$$

If $$V=0$$, then $$S_n$$ is constant almost surely and both deviation probabilities are zero.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For $$s>0$$, Markov's inequality applied to $$e^{s(S_n-\mathbb E[S_n])}$$ gives

   $$
   \mathbb P(S_n-\mathbb E[S_n]\ge t)
   \le e^{-st}\,\mathbb E[e^{s(S_n-\mathbb E[S_n])}].
   $$

2. Independence factors the expectation into a product. Applying Hoeffding's lemma to each factor gives

   $$
   \mathbb E[e^{s(S_n-\mathbb E[S_n])}]
   =\prod_{i=1}^n\mathbb E[e^{s(X_i-\mathbb E[X_i])}]
   \le \exp\left(\frac{s^2V}{8}\right).
   $$

3. The exponent in the resulting bound is $$-st+s^2V/8$$. Its derivative is $$-t+sV/4$$, so its minimum over $$s>0$$ occurs at $$s=4t/V$$. Substituting yields $$-2t^2/V$$.
4. Apply the same upper-tail bound to $$-X_i$$, whose interval widths are still $$b_i-a_i$$, to bound $$\mathbb P(S_n-\mathbb E[S_n]\le-t)$$ by the same quantity. Adding the upper- and lower-tail bounds proves the two-sided inequality.

</details>

### From deviation bounds to convergence

Suppose $$X_1,X_2,\ldots$$ are IID and take values in $$[a,b]$$ almost surely, with $$a<b$$ and common mean $$\mu$$. With $$M_n=n^{-1}\sum_{i=1}^n X_i$$, take $$t=n\varepsilon$$ and $$V=n(b-a)^2$$ in Hoeffding's inequality:

$$
\mathbb P(\lvert M_n-\mu\rvert\ge\varepsilon)
\le 2\exp\left(-\frac{2n\varepsilon^2}{(b-a)^2}\right).
$$

For Bernoulli observations with success probability $$p$$, $$M_n$$ is the observed fraction of successes. Chebyshev bounds $$\mathbb P(\lvert M_n-p\rvert\ge\varepsilon)$$ by $$p(1-p)/(n\varepsilon^2)$$, and Hoeffding bounds it by $$2e^{-2n\varepsilon^2}$$. At every fixed tolerance $$\varepsilon>0$$, both bounds tend to zero as $$n\to\infty$$. This is exactly the criterion for convergence in probability. Continue with [Convergence of Random Variables]({{ '/writing/convergence-of-random-variables/' | relative_url }}) to see how this criterion relates to convergence in mean, almost-sure convergence, and convergence in distribution.

## References

- Hoeffding, W. (1963). [Probability inequalities for sums of bounded random variables](https://doi.org/10.1080/01621459.1963.10500830). *Journal of the American Statistical Association*, 58(301), 13–30.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
