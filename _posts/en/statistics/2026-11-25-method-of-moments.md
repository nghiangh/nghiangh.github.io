---
title: "Estimation - Method of Moments"
slug: method-of-moments
topics: [statistics]
order: 75
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

The method of moments turns the construction of an estimator into an equation-solving problem. Express population moments in terms of the unknown parameters, replace them with their observed sample counterparts, and solve for the parameters. The choice of moments determines whether the equations have a solution and whether they can distinguish different parameter values. This article builds on bias, MSE, and consistency. [Estimation]({{ '/writing/statistics/estimation/' | relative_url }})

## Population moments, sample moments, and estimating equations {#moment-equations}

Let $$X_1,\ldots,X_n$$ be IID observations from $$P_{\boldsymbol\theta}$$, with parameter vector $$\boldsymbol\theta\in\Theta\subseteq\mathbb R^k$$. For integer $$j\ge1$$ with $$\mathbb E_{\boldsymbol\theta}[\lvert X\rvert^j]<\infty$$, the population and sample raw moments of order $$j$$ are

$$
m_j(\boldsymbol\theta)=\mathbb E_{\boldsymbol\theta}[X^j],
\qquad
\widehat m_{j,n}=\frac1n\sum_{i=1}^n X_i^j.
$$

A raw moment is a moment about zero. In particular, $$\widehat m_{1,n}=\bar X_n$$ and $$\widehat m_{2,n}=n^{-1}\sum_i X_i^2$$. Since $$\widehat m_{j,n}$$ is the sample mean of the $$X_i^j$$, linearity of expectation and the strong law give

$$
\mathbb E_{\boldsymbol\theta}[\widehat m_{j,n}]
=m_j(\boldsymbol\theta),
\qquad
\widehat m_{j,n}\longrightarrow m_j(\boldsymbol\theta)\quad\text{a.s.}
$$

If the absolute moment of order $$2j$$ is finite, independence also gives $$\operatorname{Var}_{\boldsymbol\theta}(\widehat m_{j,n})=[m_{2j}(\boldsymbol\theta)-m_j(\boldsymbol\theta)^2]/n$$. The strong law needs the absolute moment of order $$j$$, while the variance formula requires order $$2j$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Method-of-moments estimator)</p>

Choose $$k$$ measurable functions $$g_1,\ldots,g_k$$ with finite expectations under the model. Let $$M_\ell(\boldsymbol\theta)=\mathbb E_{\boldsymbol\theta}[g_\ell(X)]$$ and set $$\overline g_{\ell,n}=n^{-1}\sum_{i=1}^n g_\ell(X_i)$$. A method-of-moments estimator is a solution in $$\Theta$$ to

$$
M_\ell(\widehat{\boldsymbol\theta}_n)=\overline g_{\ell,n},
\qquad \ell=1,\ldots,k.
$$

</div>

A common choice is $$g_\ell(x)=x^\ell$$. Other powers, indicator variables, or products such as $$XY$$ for paired data $$(X,Y)$$ can also be used. Having as many equations as unknowns determines the size of the system. For uniqueness, the moment vector must distinguish parameter values. For existence on a given sample, the sample moment vector must lie in the image of the moment map on $$\Theta$$.

**Calculation.** First express each population moment in terms of the parameters and compute the corresponding sample moment. Then equate the two sides and solve. Finally substitute the solution into the equations and check the model constraints, such as positivity, probabilities in $$[0,1]$$, or integer parameters. Multiple solutions require a selection rule. If the sample moments lie outside the image of the map, exact moment matching has no solution for that sample.

### When is the estimator consistent? {#consistency-of-moment-estimators}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Strong consistency of method-of-moments estimators)</p>

Let $$\boldsymbol\theta_0$$ be the true parameter and $$\boldsymbol M$$ the vector of expectations of $$g_1,\ldots,g_k$$. Assume $$\mathbb E_{\boldsymbol\theta_0}[\lvert g_\ell(X)\rvert]<\infty$$ for every $$\ell$$. Suppose there is a neighborhood $$V$$ of $$\boldsymbol M(\boldsymbol\theta_0)$$ such that every vector in $$V$$ has a unique preimage in $$\Theta$$, and that this inverse map is continuous at $$\boldsymbol M(\boldsymbol\theta_0)$$. Then the moment equations have a unique solution for all sufficiently large $$n$$ a.s., and $$\widehat{\boldsymbol\theta}_n\to\boldsymbol\theta_0$$ a.s.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Apply the strong law to each sequence $$g_\ell(X_i)$$. Because there are finitely many coordinates, all the limits hold on one probability-one event. On that event, the sample average vector $$\overline{\boldsymbol g}_n$$ converges to $$\boldsymbol M(\boldsymbol\theta_0)$$ and eventually lies in $$V$$. The solution is then $$\boldsymbol M^{-1}(\overline{\boldsymbol g}_n)$$. Continuity of the inverse gives

$$
\widehat{\boldsymbol\theta}_n
=\boldsymbol M^{-1}(\overline{\boldsymbol g}_n)
\longrightarrow\boldsymbol M^{-1}(\boldsymbol M(\boldsymbol\theta_0))
=\boldsymbol\theta_0\qquad\text{a.s.}
$$

</details>

For samples with no solution, a fixed value in $$\Theta$$ can define the sequence on the whole sample space. Under the proposition's assumptions, this convention is used only finitely often a.s. Unbiased sample moments do not guarantee an unbiased solution because the inverse map may be nonlinear.

## Matching the mean and variance {#mean-and-variance-matching}

Set $$\bar X_n=\widehat m_{1,n}$$, $$Q_n=\widehat m_{2,n}$$, and

$$
V_n=Q_n-\bar X_n^2=\frac1n\sum_{i=1}^n(X_i-\bar X_n)^2.
$$

If $$\mu=\mathbb E[X]$$ and $$\sigma^2=\operatorname{Var}(X)$$, then $$m_2=\sigma^2+\mu^2$$. When both are unknown, the equations $$\widehat\mu=\bar X_n$$ and $$\widehat\sigma^2+\widehat\mu^{\,2}=Q_n$$ are equivalent to $$\widehat\mu=\bar X_n$$ and $$\widehat\sigma^2=V_n$$. To go forward, subtract the square of the first equation from the second. To go back, add that square. The two-parameter examples can therefore use $$\bar X_n,V_n$$ to simplify the algebra.

For $$n\ge2$$, set $$S_n^2=nV_n/(n-1)$$ as in [Estimation]({{ '/writing/statistics/estimation/#estimating-variance' | relative_url }}). Since $$\mathbb E[S_n^2]=\sigma^2$$, we get $$\mathbb E[V_n]=(1-1/n)\sigma^2$$ and bias $$-\sigma^2/n$$. The denominator $$n$$ follows directly from the moment equations. Strong consistency of $$V_n$$ follows from the strong law for $$X_i$$ and $$X_i^2$$ and needs only a finite second moment.

If the fourth central moment $$\mu_4=\mathbb E[(X-\mu)^4]$$ is finite, the variance of $$S_n^2$$ and the MSE decomposition give

$$
\begin{aligned}
\operatorname{MSE}(V_n)
&=\left(\frac{n-1}{n}\right)^2\operatorname{Var}(S_n^2)
  +\frac{\sigma^4}{n^2}\\
&=\frac{(n-1)^2\mu_4-(n^2-5n+3)\sigma^4}{n^3}.
\end{aligned}
$$

If $$\mu$$ is known, match $$\sigma^2=\mathbb E[(X-\mu)^2]$$ to $$W_n=n^{-1}\sum_i(X_i-\mu)^2$$. This is the sample average of squared deviations about the known center, so $$\mathbb E[W_n]=\sigma^2$$. When $$\mu_4<\infty$$, $$\operatorname{Var}(W_n)=(\mu_4-\sigma^4)/n$$.

## One-parameter examples {#one-parameter-examples}

### Bernoulli and geometric laws {#bernoulli-and-geometric}

If $$X\sim\operatorname{Bernoulli}(p)$$, then $$X^j=X$$ for every $$j\ge1$$. Every raw population moment equals $$p$$ and every corresponding sample moment equals $$\bar X_n$$. Thus $$\widehat p=\bar X_n$$, with $$\mathbb E_p[\widehat p]=p$$ and $$\operatorname{Var}_p(\widehat p)=p(1-p)/n$$. The estimator may equal $$0$$ or $$1$$ when all observations agree. Both are solutions in a model with closed parameter space $$[0,1]$$.

#### Bernoulli example with six trials {#bernoulli-worked-example}

Observe $$(1,0,1,1,0,1)$$, with $$1$$ indicating success. Four of the six trials succeed. Average the indicators and solve $$\mathbb E_{\widehat p}[X]=\bar x$$.

$$
\bar x=\frac{1+0+1+1+0+1}{6}=\frac23,\qquad
\mathbb E_{\widehat p}[X]=\widehat p
\quad\Longrightarrow\quad \widehat p=\frac23.
$$

The solution lies in $$(0,1)$$. The fitted distribution assigns failure probability $$1/3$$ and has variance $$(2/3)(1/3)=2/9$$. Matching the second moment gives the same solution, since $$x_i^2=x_i$$ makes $$6^{-1}\sum_i x_i^2=2/3$$.

#### Geometric law

For a geometric law, the formula depends on what the observations count.

$$
\begin{aligned}
\mathbb E[X]=\frac1p
&\quad\Longrightarrow\quad \widehat p=\frac1{\bar X_n},\\
\mathbb E[X]=\frac{1-p}{p}=\frac1p-1
&\quad\Longrightarrow\quad \widehat p=\frac1{1+\bar X_n}.
\end{aligned}
$$

The first line counts trials up to and including the first success. The second counts only preceding failures. Changing conventions decreases each observation by $$1$$, so the two formulas agree on the same underlying data. The strong law and continuity give strong consistency. Also, $$x\mapsto1/x$$ is strictly convex on the positive half-line, so Jensen gives $$\mathbb E[1/\bar X_n]>1/\mathbb E[\bar X_n]=p$$ for trial counts and $$0<p<1$$. An unbiased sample moment can thus yield a positively biased parameter estimator after inversion. If all observations are one trial or zero failures, the solution is on the boundary $$p=1$$, corresponding to certain success. [Geometric Distribution]({{ '/writing/statistics/geometric-distribution/' | relative_url }})

#### Geometric example with two counting conventions {#geometric-worked-example}

In four sequences of trials, the first success occurs on trials $$(1,2,4,3)$$. Let $$T$$ count trials and $$F=T-1$$ count failures. The same observations are recorded as $$(0,1,3,2)$$ when counting failures. The two sample means give two equations.

$$
\begin{aligned}
\bar t=\frac{1+2+4+3}{4}=\frac52
&\quad\Longrightarrow\quad \frac1{\widehat p}=\frac52
\quad\Longrightarrow\quad \widehat p=\frac25,\\
\bar f=\frac{0+1+3+2}{4}=\frac32
&\quad\Longrightarrow\quad \frac{1-\widehat p}{\widehat p}=\frac32
\quad\Longrightarrow\quad 2=5\widehat p
\quad\Longrightarrow\quad \widehat p=\frac25.
\end{aligned}
$$

Substituting $$\widehat p=2/5$$ reproduces both the mean of $$5/2$$ trials and the mean of $$3/2$$ failures. Matching $$1/p$$ to the failure counts would yield $$2/3$$ because it uses the population moment for a different count.

## Normal model and exact MSE {#normal-model}

For independent $$X_i\sim\mathcal N(\mu,\sigma^2)$$, the moment estimator of $$\mu$$ is $$\bar X_n$$. For unknown $$\mu$$, the moment estimator of $$\sigma^2$$ is $$V_n$$. For known $$\mu$$, use $$W_n$$. The chi-squared laws for standardized sums of squares and the scaling between $$S_n^2$$ and $$V_n$$ give

$$
\frac{nW_n}{\sigma^2}\sim\chi_n^2,\qquad
\frac{nV_n}{\sigma^2}=\frac{(n-1)S_n^2}{\sigma^2}\sim\chi_{n-1}^2
\quad(n\ge2).
$$

A $$\chi_d^2$$ variable has variance $$2d$$, so $$\operatorname{Var}(V_n)=2(n-1)\sigma^4/n^2$$. Add squared bias for $$V_n$$. The other two estimators are unbiased, giving

$$
\operatorname{MSE}(V_n)=\frac{2n-1}{n^2}\sigma^4,\qquad
\operatorname{MSE}(S_n^2)=\frac{2\sigma^4}{n-1},\qquad
\operatorname{MSE}(W_n)=\frac{2\sigma^4}{n}.
$$

For $$n\ge2$$, the coefficient $$(2n-1)/n^2$$ is below $$2/n$$ by $$1/n^2$$, and $$2/n<2/(n-1)$$. Thus $$V_n$$ has the smallest MSE of these three rules under the normal model. The ratio of any two of the MSEs above tends to $$1$$. [Chi-Squared Law of Sample Variance]({{ '/writing/statistics/chi-distribution/#normal-sample-variance' | relative_url }})

### Normal sample example with known and unknown centers {#normal-worked-example}

Take the sample $$(2,4,4,6)$$. When both $$\mu$$ and $$\sigma^2$$ are unknown, compute the two raw moments and match them to $$\mathbb E[X]=\mu$$ and $$\mathbb E[X^2]=\mu^2+\sigma^2$$.

$$
\begin{aligned}
m&=\frac{2+4+4+6}{4}=4,\qquad
Q_n=\frac{2^2+4^2+4^2+6^2}{4}=18,\\
\widehat\mu&=4,\qquad
\widehat\sigma^2=18-4^2=2,\qquad
\widehat\sigma=\sqrt2.
\end{aligned}
$$

The fitted distribution is $$\mathcal N(4,2)$$, with second raw moment $$4^2+2=18$$. The corrected sample variance is $$S_n^2=(4/3)V_n=8/3$$ on the same data. If $$\mu=3$$ is known before sampling, match the variance to the average squared deviation about $$3$$.

$$
W_n=\frac{(2-3)^2+(4-3)^2+(4-3)^2+(6-3)^2}{4}
=\frac{1+1+1+9}{4}=3.
$$

The two moment-based variance estimates differ by $$W_n-V_n=(\bar x-3)^2=1$$. Centering at the known mean $$3$$ places the center one unit from the sample mean $$4$$ and increases the sum of squares.

### Estimating the standard deviation {#normal-standard-deviation}

Set $$c_d=\sqrt{2/d}\,\Gamma((d+1)/2)/\Gamma(d/2)$$. If $$U\sim\chi_d^2$$, the moment of order $$1/2$$ gives $$\mathbb E[\sqrt{U/d}]=c_d$$. Since $$\mathbb E[U/d]=1$$, strict concavity of the square root and Jensen give $$0<c_d<1$$. Apply this to the two standardized sums of squares above.

$$
\mathbb E[\sqrt{W_n}]=c_n\sigma,\qquad
\mathbb E[S_n]=c_{n-1}\sigma,\qquad
\mathbb E[\sqrt{V_n}]=\sqrt{\frac{n-1}{n}}\,c_{n-1}\sigma.
$$

For any of these three rules $$D$$, write $$\mathbb E[D]=d_1\sigma$$ and $$\mathbb E[D^2]=d_2\sigma^2$$. Here $$d_2=1$$ for $$\sqrt{W_n},S_n$$ and $$d_2=(n-1)/n$$ for $$\sqrt{V_n}$$. Then

$$
\operatorname{Bias}(D)=(d_1-1)\sigma,\qquad
\operatorname{Var}(D)=(d_2-d_1^2)\sigma^2,\qquad
\operatorname{MSE}(D)=(d_2-2d_1+1)\sigma^2.
$$

In each case $$d_1<1$$, so the bias is negative. Under the normal model, $$d_1$$ depends only on $$n$$, giving the unbiased estimator $$D/d_1$$ of $$\sigma$$. Stirling's approximation for the gamma ratio gives $$c_d\to1$$, so the biases of the original three rules all tend to $$0$$.

**Correcting the standard deviation in the normal example above.** For $$n=4$$, the corrected sample variance was $$S_n^2=8/3$$. The factor for $$S_n$$ uses $$d=n-1=3$$, so

$$
c_3=\sqrt{\frac23}\frac{\Gamma(2)}{\Gamma(3/2)}
=\sqrt{\frac8{3\pi}},
\qquad
\frac{S_n}{c_3}=\frac{\sqrt{8/3}}{\sqrt{8/(3\pi)}}=\sqrt{\pi}.
$$

On this sample the moment estimate of the standard deviation is $$\sqrt{V_n}=\sqrt2\approx1.414$$. The value $$\sqrt{\pi}\approx1.772$$ comes from the bias-corrected rule for estimating $$\sigma$$ in the normal model.

## Two-parameter examples {#two-parameter-examples}

In the examples below, write $$m=\bar X_n$$ and $$v=V_n$$. Each system matches the population mean to $$m$$ and the variance to $$v$$.

### Negative binomial {#negative-binomial-moments}

Use the convention that $$X$$ counts failures before the $$k$$th success, with a real shape parameter $$k>0$$ allowed in the distribution model. For success probability $$0<p<1$$, $$\mu=k(1-p)/p$$ and $$\sigma^2=k(1-p)/p^2$$. First divide the two moment equations, then substitute into the mean equation.

$$
\begin{aligned}
\frac{v}{m}
&=\frac{\widehat k(1-\widehat p)/\widehat p^{\,2}}
        {\widehat k(1-\widehat p)/\widehat p}
=\frac{1}{\widehat p},\\
\widehat p&=\frac{m}{v},\qquad
\widehat k=\frac{m\widehat p}{1-\widehat p}
=\frac{m^2}{v-m}.
\end{aligned}
$$

A solution in the model exists when $$v>m>0$$. If the model requires integer $$k$$ for the success-count interpretation, the integer constraint must be checked. Rounding generally changes the matched moments. For known $$k$$, the mean equation gives $$\widehat p=k/(m+k)$$. For known $$p$$, it gives $$\widehat k=mp/(1-p)$$, an unbiased estimator with variance $$k/[n(1-p)]$$. [Negative Binomial Distribution]({{ '/writing/statistics/negative-binomial-distribution/' | relative_url }})

#### Negative binomial example with variance above the mean {#negative-binomial-worked-example}

Observe three counts $$(0,0,6)$$. The two zeros indicate that the required successes were reached without a failure in those observations. Compute

$$
m=\frac{0+0+6}{3}=2,\qquad
Q_n=\frac{0^2+0^2+6^2}{3}=12,\qquad
v=12-2^2=8.
$$

Since $$v>m>0$$, the equations have a solution with positive real shape. The variance-to-mean ratio is $$1/p$$. After finding $$p$$, use the mean equation to find $$k$$.

$$
\frac1{\widehat p}=\frac{8}{2}=4
\quad\Longrightarrow\quad
\widehat p=\frac14,\qquad
\widehat k\frac{3/4}{1/4}=2
\quad\Longrightarrow\quad
\widehat k=\frac23.
$$

The variance check is $$(2/3)(3/4)/(1/4)^2=8$$. The estimate $$k=2/3$$ is valid in the negative binomial family with real shape. In a model that requires an integer success count, the exact solution to the two equations violates that constraint. Also, the sample $$(1,2,3)$$ has $$m=2$$ and $$v=2/3$$, so the same division gives $$\widehat p=3$$. This sample has no solution because the population variance $$\mu/p$$ always exceeds the mean for $$0<p<1$$.

### Continuous uniform {#uniform-moments}

Let $$X$$ be uniform on $$[a,a+h]$$ with $$h>0$$. Writing $$X=a+hU$$ with $$U\sim\operatorname{Uniform}(0,1)$$ gives mean $$a+h/2$$ and variance $$h^2/12$$. Match the variance to find the width, then substitute into the mean equation.

$$
\widehat h=\sqrt{12v},\qquad
\widehat a=m-\frac{\widehat h}{2}=m-\sqrt{3v},
\qquad
\widehat a+\widehat h=m+\sqrt{3v}.
$$

For known $$a$$, matching the mean gives $$\widehat h=2(m-a)$$, which is unbiased with variance $$h^2/(3n)$$. For known $$h$$, $$\widehat a=m-h/2$$ is unbiased with variance $$h^2/(12n)$$. [Continuous Uniform Distribution]({{ '/writing/statistics/uniform-distribution/#continuous-uniform-distribution' | relative_url }})

#### Uniform example finding both endpoints {#uniform-worked-example}

Take the sample $$(1,2,3)$$ from a uniform law on an unknown interval. The sample center is $$m=2$$, and the moment variance is $$v=[(1-2)^2+(2-2)^2+(3-2)^2]/3=2/3$$. Fit the width from the variance and the location from the mean.

$$
\frac{\widehat h^2}{12}=\frac23
\quad\Longrightarrow\quad \widehat h=2\sqrt2,\qquad
\widehat a+\frac{2\sqrt2}{2}=2
\quad\Longrightarrow\quad \widehat a=2-\sqrt2.
$$

The fitted interval is $$[2-\sqrt2,2+\sqrt2]$$. Its midpoint is $$2$$, and its squared width divided by $$12$$ is $$8/12=2/3$$.

To see a limitation of moment matching, take another sample $$(0,0.02,0.04,0.06,1)$$. Then $$m=0.224$$ and $$Q_n=0.20112$$, so $$v=0.150944$$. The upper endpoint is $$m+\sqrt{3v}\approx0.897$$, below the observation $$1$$. The interval still matches both sample moments. Requiring every observation to lie inside it is an additional constraint.

### Consistency in two-parameter models

For the negative binomial and continuous uniform models at the interior parameter values considered above, $$m,v$$ converge a.s. to the population mean and variance. The solution formulas are continuous at those population values, so the resulting estimators are strongly consistent.

## Sampling without replacement in the hypergeometric model {#hypergeometric-moment-estimation}

A population of $$N$$ objects contains $$r$$ marked objects. Sample $$n\le N$$ objects uniformly without replacement. Let $$X_i$$ indicate whether the $$i$$th object is marked, and set $$Y=\sum_{i=1}^n X_i$$. The $$X_i$$ are dependent, but each draw has the same marginal mean $$\mathbb E[X_i]=r/N$$. Linearity of expectation still gives $$\mathbb E[Y/n]=r/N$$. Matching this moment to the observed proportion $$Y/n$$ yields the following rules.

- If the target is $$p=r/N$$, use $$\widehat p=Y/n$$.
- If $$N$$ is known and the target is $$r$$, the algebraic solution is $$\widehat r=NY/n$$.
- If $$r>0$$ is known and the target is $$N$$, the algebraic solution is $$\widehat N=rn/Y$$ when $$Y>0$$.

The last two formulas must be checked against the integer parameter space. Given $$Y=y$$ and known $$r$$, a feasible population size must satisfy $$N-r\ge n-y$$ so that the population contains enough unmarked objects for the sample. If $$Y=0$$ and $$r>0$$, the equation $$r/N=0$$ has no finite solution. When both $$N$$ and $$r$$ are unknown, the first-moment equation determines only the ratio $$r/N$$. Adding higher raw moments of individual $$X_i$$ repeats the same equation because $$X_i^j=X_i$$.

To see the effect of sampling without replacement, assume $$N>1$$ and set $$p=r/N$$. For two distinct draws,

$$
\begin{aligned}
\operatorname{Cov}(X_i,X_j)
&=\frac{r(r-1)}{N(N-1)}-p^2
=-\frac{p(1-p)}{N-1},\\
\operatorname{Var}(Y/n)
&=\frac1{n^2}\left[np(1-p)-n(n-1)\frac{p(1-p)}{N-1}\right]\\
&=\frac{p(1-p)}n\frac{N-n}{N-1}.
\end{aligned}
$$

The factor $$(N-n)/(N-1)$$ reflects the negative covariance between draws. Sampling the whole population makes the variance zero and the sample proportion equals the population proportion. [Hypergeometric Distribution]({{ '/writing/statistics/hypergeometric-distribution/' | relative_url }})

### Hypergeometric example with six marked objects {#hypergeometric-worked-example}

Sample $$25$$ objects without replacement and observe $$y=6$$ marked objects. In all three problems below, the sample moment is $$y/n=6/25=0.24$$. Which quantity is unknown determines how we solve the equation.

$$
\begin{aligned}
p\ \text{unknown}\qquad &\widehat p=\frac6{25},\\
N=250\qquad &\frac{\widehat r}{250}=\frac6{25}
                  \quad\Longrightarrow\quad \widehat r=60,\\
r=60\qquad &\frac{60}{\widehat N}=\frac6{25}
                  \quad\Longrightarrow\quad \widehat N=250.
\end{aligned}
$$

With the fit $$N=250,r=60$$, the population has $$190$$ unmarked objects, enough for the observed $$25-6=19$$ unmarked objects. The fitted expected count is $$25(60/250)=6$$, exactly the observed count. If $$N=103$$ were known instead of $$250$$, the equation would give $$\widehat r=103(6/25)=24.72$$. Since $$r$$ must be an integer, that case has no exact match, although $$24.72$$ can be reported as the algebraic solution.

## Product moments in the bivariate model {#product-moments}

For IID pairs $$(X_i,Y_i)$$ with finite second moments, we can estimate $$\mu_X,\mu_Y$$ and $$\delta=\operatorname{Cov}(X,Y)$$ jointly using $$X,Y,XY$$. Since $$\mathbb E[XY]=\delta+\mu_X\mu_Y$$, the solution is

$$
\widehat\mu_X=\bar X_n,\qquad
\widehat\mu_Y=\bar Y_n,\qquad
\widehat\delta=\frac1n\sum_{i=1}^n X_iY_i-\bar X_n\bar Y_n
=\frac1n\sum_{i=1}^n(X_i-\bar X_n)(Y_i-\bar Y_n).
$$

Multiplying $$\widehat\delta$$ by $$n/(n-1)$$ gives the unbiased sample covariance for $$n\ge2$$. As with variance, the denominator $$n$$ comes from directly matching empirical moments. [Estimating Covariance]({{ '/writing/statistics/estimation/#estimating-covariance' | relative_url }})

### Product-moment example from three paired observations {#product-moments-worked-example}

Take the pairs $$(1,2),(2,3),(3,7)$$. Compute each coordinate mean and average the products within pairs.

$$
\bar x=\frac{1+2+3}{3}=2,\qquad
\bar y=\frac{2+3+7}{3}=4,\qquad
\frac{1\cdot2+2\cdot3+3\cdot7}{3}=\frac{29}{3}.
$$

Match $$\mathbb E[XY]=\delta+\mu_X\mu_Y$$ to $$29/3$$ and substitute $$\widehat\mu_X=2,\widehat\mu_Y=4$$. This gives $$\widehat\delta=29/3-2\cdot4=5/3$$. For the unbiased sample covariance, multiply by $$3/2$$ to obtain $$5/2$$.

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
