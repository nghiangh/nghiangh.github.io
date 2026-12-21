---
title: "Estimation - Introduction"
slug: estimation
topics: [statistics]
order: 70
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

A sample gives us a number we can use to estimate a population probability, mean, or variance. That number changes when we sample again. To assess an estimation rule, we study its distribution across repeated samples. This article develops criteria for point estimators and applies them to univariate and bivariate models.

## Statistical models, parameters, and statistics {#statistical-model}

Consider data $$\boldsymbol X=(X_1,\ldots,X_n)$$ taking values in the measurable sample space $$(\mathcal X^n,\mathcal A^{\otimes n})$$. Write $$\{P_\theta:\theta\in\Theta\}$$ for the family of possible data distributions, where $$\Theta\subseteq\mathbb R^k$$. For an IID sample with single-observation law $$Q_\theta$$, we have $$P_\theta=Q_\theta^{\otimes n}$$. The parameter $$\theta$$ specifies a distribution in the model. The target can be a coordinate of $$\theta$$ or a real-valued function $$\tau(\theta)$$, such as a mean, variance, or event probability. For a given $$\theta$$, write $$\mathbb P_\theta,\mathbb E_\theta,\operatorname{Var}_\theta$$ for probability, expectation, and variance under the corresponding law.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Statistic, estimator, and estimate)</p>

- A **statistic** is a random variable $$T=t(\boldsymbol X)$$, where $$t$$ is a measurable function specified using the data and known quantities.
- A **point estimator** of $$\tau(\theta)$$ is a real-valued statistic $$T$$ used to estimate $$\tau(\theta)$$.
- A **point estimate** is the number $$t(\boldsymbol x)$$ obtained by evaluating the rule at the observed data $$\boldsymbol x$$.

</div>

**Example.** Let the $$X_i\sim\operatorname{Bernoulli}(p)$$ be independent. The target is $$p$$. The estimator $$\widehat p=\frac1n\sum_{i=1}^n X_i$$ is a random variable. For the observed sample $$(1,0,1,1,0)$$, the estimate is $$3/5$$. Under the model, $$n\widehat p\sim\operatorname{Binomial}(n,p)$$, so the sampling distribution of $$\widehat p$$ depends on $$p$$. [Binomial Distribution]({{ '/writing/statistics/binomial-distribution/' | relative_url }})

## Error, bias, and efficiency {#bias-mse-efficiency}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Error, bias, and mean squared error)</p>

Let $$T$$ estimate $$\tau(\theta)$$. At each $$\theta\in\Theta$$, the error is $$T-\tau(\theta)$$. When the relevant expectations exist, the bias and mean squared error (MSE) are

$$
\begin{aligned}
\operatorname{Bias}_\theta(T)
&=\mathbb E_\theta[T-\tau(\theta)]
 =\mathbb E_\theta[T]-\tau(\theta),\\
\operatorname{MSE}_\theta(T)
&=\mathbb E_\theta[(T-\tau(\theta))^2].
\end{aligned}
$$

An estimator is **unbiased** if $$\operatorname{Bias}_\theta(T)=0$$ for every $$\theta\in\Theta$$. It is **positively biased** if the bias is always nonnegative and **negatively biased** if it is always nonpositive. For some estimators the sign of the bias changes with $$\theta$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (MSE decomposition)</p>

If $$\mathbb E_\theta[T^2]<\infty$$, then

$$
\operatorname{MSE}_\theta(T)
=\operatorname{Var}_\theta(T)+[\operatorname{Bias}_\theta(T)]^2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$m=\mathbb E_\theta[T]$$. Rewrite the error as $$(T-m)+(m-\tau(\theta))$$ and expand the square.

$$
\begin{aligned}
\operatorname{MSE}_\theta(T)
&=\mathbb E_\theta[(T-m)^2]
  +2(m-\tau(\theta))\,\mathbb E_\theta[T-m]
  +(m-\tau(\theta))^2\\
&=\operatorname{Var}_\theta(T)+(m-\tau(\theta))^2,
\end{aligned}
$$

since $$\mathbb E_\theta[T-m]=0$$.

</details>

For an unbiased estimator, MSE equals variance. The square root of variance is the **standard error** $$\operatorname{SE}_\theta(T)=\sqrt{\operatorname{Var}_\theta(T)}$$. For two unbiased estimators $$T,V$$ of the same target, $$T$$ is more efficient than $$V$$ over $$\Theta$$ if $$\operatorname{Var}_\theta(T)\le\operatorname{Var}_\theta(V)$$ for all $$\theta\in\Theta$$. When both variances are finite and $$\operatorname{Var}_\theta(T)>0$$, the **relative efficiency** of $$T$$ with respect to $$V$$ is

$$
\operatorname{Eff}_\theta(T,V)
=\frac{\operatorname{Var}_\theta(V)}{\operatorname{Var}_\theta(T)}.
$$

A ratio above $$1$$ means that $$T$$ has the smaller variance at the given $$\theta$$. For biased estimators, MSE accounts for both variance and squared bias.

## Consistency and asymptotic properties {#consistency}

Consider a sequence $$T_n=t_n(X_1,\ldots,X_n)$$ estimating $$\tau(\theta)$$. The sequence is **asymptotically unbiased** if its bias tends to $$0$$. **Consistency**, **strong consistency**, and **mean-square consistency** require convergence to $$\tau(\theta)$$ in probability, a.s., and in $$L^2$$, respectively. Each property is required at every $$\theta\in\Theta$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Asymptotic properties of estimator sequences)</p>

Fix $$\theta\in\Theta$$ and set $$D_n=T_n-\tau(\theta)$$. In item 1, assume $$\mathbb E_\theta[\lvert T_n\rvert]<\infty$$ for every $$n$$. In item 4, assume $$\mathbb E_\theta[T_n^2]<\infty$$ for every $$n$$.

1. **Asymptotic unbiasedness** is equivalent to $$\mathbb E_\theta[T_n]\to\tau(\theta)$$.
2. **Consistency** is equivalent to $$\mathbb P_\theta(\lvert D_n\rvert>\varepsilon)\to0$$ for every $$\varepsilon>0$$.
3. **Strong consistency** is equivalent to $$\mathbb P_\theta(\sup_{n\ge m}\lvert D_n\rvert>\varepsilon)\to0$$ as $$m\to\infty$$ for every $$\varepsilon>0$$. It implies consistency.
4. **Mean-square consistency** is equivalent to $$\operatorname{Var}_\theta(T_n)\to0$$ and $$\operatorname{Bias}_\theta(T_n)\to0$$. It implies both consistency and asymptotic unbiasedness.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

**1. Asymptotic unbiasedness.** We have $$\operatorname{Bias}_\theta(T_n)=\mathbb E_\theta[T_n]-\tau(\theta)$$. Since $$\tau(\theta)$$ is fixed, the bias tends to $$0$$ exactly when the expectation of $$T_n$$ tends to $$\tau(\theta)$$.

**2. Consistency.** The event $$\{\lvert D_n\rvert>\varepsilon\}$$ contains the samples for which the estimator differs from the target by more than $$\varepsilon$$. Requiring this probability to tend to $$0$$ for every $$\varepsilon>0$$ is precisely the criterion for convergence of $$T_n$$ to $$\tau(\theta)$$ in probability.

**3. Strong consistency.** For each $$\varepsilon>0$$, set

$$
A_m^\varepsilon=\bigcup_{n\ge m}\{\lvert D_n\rvert>\varepsilon\}
=\left\{\sup_{n\ge m}\lvert D_n\rvert>\varepsilon\right\}.
$$

This is the event that the error exceeds the threshold at least once from time $$m$$ onward. The events $$A_m^\varepsilon$$ decrease as $$m$$ increases. Their intersection $$\bigcap_{m\ge1}A_m^\varepsilon$$ is the event that the error exceeds the threshold infinitely often. Continuity of probability from above gives

$$
\lim_{m\to\infty}\mathbb P_\theta(A_m^\varepsilon)
=\mathbb P_\theta\!\left(\bigcap_{m\ge1} A_m^\varepsilon\right).
$$

If $$D_n\to0$$ a.s., the error exceeds each positive threshold only finitely often a.s., so the right-hand side is $$0$$. Conversely, if the right-hand side is $$0$$ for all $$\varepsilon>0$$, consider the thresholds $$\varepsilon=1/k$$ for $$k=1,2,\ldots$$. Outside a countable union of null events, for each $$k$$ we have $$\lvert D_n\rvert\le1/k$$ from some index onward. This yields $$D_n\to0$$ a.s. Finally, $$\{\lvert D_n\rvert>\varepsilon\}\subseteq A_n^\varepsilon$$, so the probability of an error exceeding the threshold at time $$n$$ also tends to $$0$$.

**4. Mean-square consistency.** The MSE decomposition gives

$$
\mathbb E_\theta[D_n^2]
=\operatorname{Var}_\theta(T_n)+[\operatorname{Bias}_\theta(T_n)]^2.
$$

Both terms are nonnegative. If the sum tends to $$0$$, each term is bounded above by the sum and therefore tends to $$0$$. Conversely, if the variance and bias both tend to $$0$$, their sum in the decomposition also tends to $$0$$. Vanishing bias is asymptotic unbiasedness. In addition, Markov's inequality gives

$$
\mathbb P_\theta(\lvert D_n\rvert>\varepsilon)
=\mathbb P_\theta(D_n^2>\varepsilon^2)
\le\frac{\mathbb E_\theta[D_n^2]}{\varepsilon^2}
\longrightarrow0
\qquad(\varepsilon>0).
$$

Thus the estimator sequence is also consistent.

</details>

**Unbiasedness and consistency are distinct properties.** If the $$X_i$$ are IID with mean $$\mu$$ and positive variance, $$T_n=X_1$$ is unbiased for every $$n$$ but fails to be consistent. For a suitable $$\varepsilon>0$$, the probability $$\mathbb P(\lvert X_1-\mu\rvert>\varepsilon)$$ is positive and remains constant as $$n$$ increases. For the reverse direction, take $$X_i$$ IID uniform on $$(0,\theta)$$ with $$\theta>0$$ and set $$A_n=\{X_1<\cdots<X_n\}$$. All orderings are equally likely and ties have probability zero, so $$\mathbb P_\theta(A_n)=1/n!$$. The events $$A_n$$ decrease to an event of probability zero. Therefore

$$
T_n=2\bar X_n+n!\,\mathbf 1_{A_n}
\longrightarrow\theta\quad\text{a.s.},\qquad
\mathbb E_\theta[T_n]=\theta+1.
$$

Here $$2\bar X_n\to\theta$$ by the strong law of large numbers, while the term containing $$\mathbf1_{A_n}$$ is eventually zero a.s. That rare term still contributes exactly $$1$$ to the expectation at every $$n$$.

For two asymptotically unbiased sequences $$T_n,V_n$$, asymptotic relative efficiency is $$\lim_{n\to\infty}\operatorname{Var}_\theta(V_n)/\operatorname{Var}_\theta(T_n)$$ when the ratio is defined and the limit exists. For example, if $$n\operatorname{Var}_\theta(T_n)\to v_T>0$$ and $$n\operatorname{Var}_\theta(V_n)\to v_V$$, the ratio tends to $$v_V/v_T$$. [Convergence of Random Variables]({{ '/writing/probability/convergence-of-random-variables/' | relative_url }})

## Estimation in the univariate model {#univariate-estimation}

### Mean, probabilities, and the distribution function {#estimating-a-mean}

Let $$X_1,\ldots,X_n$$ be IID with mean $$\mu$$ and finite variance $$\sigma^2$$. The sample mean satisfies

$$
\bar X_n=\frac1n\sum_{i=1}^n X_i,\qquad
\mathbb E[\bar X_n]=\frac1n\sum_{i=1}^n\mu=\mu,\qquad
\operatorname{Var}(\bar X_n)=\frac1{n^2}\sum_{i=1}^n\sigma^2=\frac{\sigma^2}{n}.
$$

The covariances between distinct observations are $$0$$ by independence. Thus the sample mean is unbiased and has MSE $$\sigma^2/n$$, which tends to $$0$$. The strong law also gives $$\bar X_n\to\mu$$ a.s. under the condition $$\mathbb E[\lvert X_1\rvert]<\infty$$. [Law of Large Numbers]({{ '/writing/probability/law-of-large-numbers/' | relative_url }})

Many parameters are expectations of indicator variables. For IID $$X_i$$, set $$p_A=\mathbb P(X_1\in A)$$. The sample frequency $$n^{-1}\sum_i\mathbf1_{\{X_i\in A\}}$$ has mean $$p_A$$ and variance $$p_A(1-p_A)/n$$, and it converges to $$p_A$$ a.s. Taking $$A=(-\infty,x]$$ gives the empirical distribution function $$F_n(x)$$. Taking $$A=\{x\}$$ in a discrete model gives the frequency at $$x$$, which estimates the probability mass. The conclusions here hold for each fixed $$x$$.

### Variance with a known or unknown mean {#estimating-variance}

Assume $$\sigma^2>0$$. When $$\mu$$ is known, set $$W_n^2=n^{-1}\sum_i(X_i-\mu)^2$$. Each squared term has mean $$\sigma^2$$, so $$\mathbb E[W_n^2]=\sigma^2$$. If the fourth central moment $$\mu_4=\mathbb E[(X_1-\mu)^4]$$ is finite, each term has variance $$\mu_4-\sigma^4$$, which gives $$\operatorname{Var}(W_n^2)=(\mu_4-\sigma^4)/n$$.

When $$\mu$$ is unknown, we center each observation at $$\bar X_n$$. This changes the expected sum of squares.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sample variance and the denominator \(n-1\))</p>

For $$n\ge2$$, set $$S_n^2=(n-1)^{-1}\sum_i(X_i-\bar X_n)^2$$ and $$\widetilde S_n^2=n^{-1}\sum_i(X_i-\bar X_n)^2$$. Then

$$
\mathbb E[S_n^2]=\sigma^2,\qquad
\operatorname{Bias}(\widetilde S_n^2)=-\frac{\sigma^2}{n}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Write $$X_i-\bar X_n=(X_i-\mu)-(\bar X_n-\mu)$$ and use $$\sum_i(X_i-\mu)=n(\bar X_n-\mu)$$.

$$
\begin{aligned}
\sum_{i=1}^n(X_i-\bar X_n)^2
&=\sum_{i=1}^n(X_i-\mu)^2
  -2(\bar X_n-\mu)\sum_{i=1}^n(X_i-\mu)
  +n(\bar X_n-\mu)^2\\
&=\sum_{i=1}^n(X_i-\mu)^2-n(\bar X_n-\mu)^2.
\end{aligned}
$$

Take expectations. The first sum has expectation $$n\sigma^2$$, while the subtracted term has expectation $$n\operatorname{Var}(\bar X_n)=\sigma^2$$. The sum of squares around the sample mean therefore has expectation $$(n-1)\sigma^2$$. Dividing by $$n-1$$ yields the unbiased estimator. Dividing by $$n$$ yields expectation $$(1-1/n)\sigma^2$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Variance of the sample variance)</p>

If $$\mu_4<\infty$$, then

$$
\operatorname{Var}(S_n^2)
=\frac1n\left(\mu_4-\frac{n-3}{n-1}\sigma^4\right)
=\operatorname{Var}(W_n^2)+\frac{2\sigma^4}{n(n-1)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$Z_i=X_i-\mu$$, $$A=\sum_iZ_i^2$$, and $$B=\sum_i Z_i$$. The preceding identity becomes $$(n-1)S_n^2=A-B^2/n$$. In the product expansions any term with an index occurring exactly once has zero expectation because the $$Z_i$$ are independent and centered. Writing $$B^2=A+2\sum_{i<j}Z_iZ_j$$ gives $$\mathbb E[AB^2]=\mathbb E[A^2]$$. The surviving terms in $$B^4$$ have one index occurring four times or two indices occurring twice each, with coefficient $$6$$ for each pair.

$$
\begin{aligned}
\mathbb E[A^2]&=n\mu_4+n(n-1)\sigma^4,\\
\mathbb E[B^4]&=n\mu_4+3n(n-1)\sigma^4,\\
(n-1)^2\operatorname{Var}(S_n^2)
&=\left(1-\frac{2}{n}\right)\mathbb E[A^2]
  +\frac{\mathbb E[B^4]}{n^2}-(n-1)^2\sigma^4\\
&=\frac{(n-1)^2}{n}\mu_4-\frac{(n-1)(n-3)}{n}\sigma^4.
\end{aligned}
$$

Divide by $$(n-1)^2$$ and substitute the expression for $$\operatorname{Var}(W_n^2)$$.

</details>

Both variance estimators have MSE converging to $$0$$ when $$\mu_4<\infty$$. If $$\mu_4>\sigma^4$$, the asymptotic relative efficiency of $$W_n^2$$ with respect to $$S_n^2$$ is $$1$$ because the two variances have the same leading term of order $$1/n$$. Strong consistency requires only a finite second moment. Indeed,

$$
S_n^2=\frac{n}{n-1}\left(\frac1n\sum_{i=1}^n X_i^2-\bar X_n^2\right)
\longrightarrow \mathbb E[X_1^2]-\mu^2=\sigma^2
\quad\text{a.s.}
$$

Apply the strong law separately to $$X_i$$ and $$X_i^2$$. For $$W_n^2$$, apply the strong law directly to $$(X_i-\mu)^2$$.

### Standard deviation and the bias–variance trade-off {#bias-variance-examples}

Taking the square root of $$S_n^2$$ gives the estimator $$S_n$$ of $$\sigma$$. By Cauchy–Schwarz, $$(\mathbb E[S_n])^2\le\mathbb E[S_n^2]=\sigma^2$$, so $$\mathbb E[S_n]\le\sigma$$. The inequality is strict when $$\operatorname{Var}(S_n)>0$$. Continuity of the square root gives $$S_n\to\sigma$$ a.s.

**Normal-sample example.** If the $$X_i$$ have distribution $$\mathcal N(\mu,\sigma^2)$$, then with $$\nu=n-1$$ we have $$\nu S_n^2/\sigma^2\sim\chi_\nu^2$$ and $$\operatorname{Var}(S_n^2)=2\sigma^4/\nu$$. Consider the estimator $$cS_n^2$$ for a fixed $$c>0$$. Its mean is $$c\sigma^2$$ and its variance is $$c^2$$ times the variance of $$S_n^2$$. Hence

$$
\begin{aligned}
\frac{\operatorname{MSE}(cS_n^2)}{\sigma^4}
&=\frac{2c^2}{\nu}+(c-1)^2\\
&=\left(1+\frac2\nu\right)
  \left(c-\frac{\nu}{\nu+2}\right)^2+\frac{2}{\nu+2}.
\end{aligned}
$$

Within this family, $$c=\nu/(\nu+2)$$ minimizes MSE. The minimum $$2\sigma^4/(\nu+2)$$ is smaller than the unbiased sample variance's MSE $$2\sigma^4/\nu$$. This shows how a sufficiently large variance reduction can offset the increase in squared bias. [Normal Sample Variance Distribution]({{ '/writing/statistics/chi-distribution/#normal-sample-variance' | relative_url }})

## Estimation in the bivariate model {#bivariate-estimation}

### Covariance {#estimating-covariance}

Let $$(X_i,Y_i)$$ be IID pairs. Write $$\mu_X=\mathbb E[X_1]$$, $$\mu_Y=\mathbb E[Y_1]$$, $$\sigma_X^2=\operatorname{Var}(X_1)$$, $$\sigma_Y^2=\operatorname{Var}(Y_1)$$, and $$\delta=\operatorname{Cov}(X_1,Y_1)$$. Assume both variances are positive and finite. When both means are known, set $$W_{XY,n}=n^{-1}\sum_i(X_i-\mu_X)(Y_i-\mu_Y)$$. Each product has expectation $$\delta$$. If $$m_{22}=\mathbb E[(X_1-\mu_X)^2(Y_1-\mu_Y)^2]<\infty$$, then

$$
\mathbb E[W_{XY,n}]=\delta,\qquad
\operatorname{Var}(W_{XY,n})=\frac{m_{22}-\delta^2}{n}.
$$

When the means are unknown, use the sample means. The denominator correction follows the same idea as for the sample variance.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Mean and variance of the sample covariance)</p>

For $$n\ge2$$, set

$$
S_{XY,n}=\frac{1}{n-1}\sum_{i=1}^n(X_i-\bar X_n)(Y_i-\bar Y_n).
$$

Then $$\mathbb E[S_{XY,n}]=\delta$$. If $$m_{22}<\infty$$, then

$$
\operatorname{Var}(S_{XY,n})
=\frac1n\left(m_{22}+\frac{\sigma_X^2\sigma_Y^2}{n-1}
                  -\frac{n-2}{n-1}\delta^2\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$A_i=X_i-\mu_X$$ and $$B_i=Y_i-\mu_Y$$. Expanding the product around the sample means gives

$$
(n-1)S_{XY,n}=\sum_{i=1}^n A_i B_i-n\bar A_n\bar B_n.
$$

By independence across pairs, $$\mathbb E[A_iB_j]=0$$ if $$i\ne j$$ and equals $$\delta$$ if $$i=j$$. Thus $$n\mathbb E[\bar A_n\bar B_n]=\delta$$, yielding $$\mathbb E[S_{XY,n}]=\delta$$.

For the variance, set $$H_{ij}=(A_i-A_j)(B_i-B_j)/2$$ for $$i<j$$ and $$M=\binom n2$$. Summing over pairs gives $$\sum_{i<j}(A_i-A_j)(B_i-B_j)=n\sum_i A_iB_i-(\sum_i A_i)(\sum_j B_j)$$. Hence $$S_{XY,n}=M^{-1}\sum_{i<j}H_{ij}$$. Each $$H_{ij}$$ has mean $$\delta$$. Expand the square of $$H_{12}$$ and discard terms with an independent centered factor to obtain

$$
\begin{aligned}
4\mathbb E[H_{12}^2]
&=2m_{22}+2\sigma_X^2\sigma_Y^2+4\delta^2,\\
\operatorname{Var}(H_{12})
&=\frac{m_{22}+\sigma_X^2\sigma_Y^2}{2}.
\end{aligned}
$$

Terms with disjoint index pairs are independent. When two terms share an index, as in $$H_{12}$$ and $$H_{13}$$, they are conditionally independent given $$(A_1,B_1)$$. Both have conditional expectation $$(A_1B_1+\delta)/2$$. Their covariance therefore equals the variance of that conditional expectation, namely $$(m_{22}-\delta^2)/4$$.

The variance of the sum has $$M$$ individual variance terms. There are $$n\binom{n-1}{2}$$ unordered pairs of terms sharing one index, found by choosing the shared index and then the remaining two. Therefore

$$
\begin{aligned}
\operatorname{Var}(S_{XY,n})
&=\frac{1}{M^2}\left[
M\frac{m_{22}+\sigma_X^2\sigma_Y^2}{2}
+2n\binom{n-1}{2}\frac{m_{22}-\delta^2}{4}
\right]\\
&=\frac{m_{22}+\sigma_X^2\sigma_Y^2+(n-2)(m_{22}-\delta^2)}
        {n(n-1)}.
\end{aligned}
$$

Collect the terms involving $$m_{22}$$ to obtain the stated formula.

</details>

The variance difference is $$(\sigma_X^2\sigma_Y^2+\delta^2)/[n(n-1)]$$, so using the two known means gives smaller variance at each $$n$$. If $$m_{22}>\delta^2$$, the asymptotic relative efficiency is $$1$$. Strong consistency requires only finite second moments for the two variables. Cauchy–Schwarz gives $$\mathbb E[\lvert X_1Y_1\rvert]<\infty$$. Applying the strong law to $$X_i$$, $$Y_i$$, and $$X_iY_i$$ yields

$$
S_{XY,n}
=\frac{n}{n-1}\left(\frac1n\sum_{i=1}^n X_iY_i-\bar X_n\bar Y_n\right)
\longrightarrow \mathbb E[X_1Y_1]-\mu_X\mu_Y=\delta\quad\text{a.s.}
$$

### Correlation and the regression line {#estimating-correlation-and-regression}

The population correlation $$\rho=\delta/(\sigma_X\sigma_Y)$$ lies in $$[-1,1]$$. The sample correlation estimator replaces covariance and both population standard deviations with their sample counterparts.

$$
R_n=\frac{S_{XY,n}}{S_{X,n}S_{Y,n}}.
$$

Both sample variances converge a.s. to positive population variances, so the denominator is eventually positive a.s. We may set $$R_n=0$$ when the denominator vanishes. Continuity of the ratio at positive denominators gives $$R_n\to\rho$$ a.s. Also, $$\lvert R_n\rvert\le1$$ by Cauchy–Schwarz. Applying bounded convergence to squared errors gives $$\mathbb E[(R_n-\rho)^2]\to0$$.

For the population linear regression of $$Y$$ on $$X$$, consider the objective $$\mathbb E[(Y-a-bX)^2]$$. Splitting it into a squared mean and a variance gives

$$
\mathbb E[(Y-a-bX)^2]
=(\mu_Y-a-b\mu_X)^2+\sigma_Y^2-2b\delta+b^2\sigma_X^2.
$$

For each fixed $$b$$, choose $$a=\mu_Y-b\mu_X$$ to set the first square to zero. Minimizing the remaining quadratic gives $$b=\delta/\sigma_X^2$$ because $$\sigma_X^2>0$$. In the sample, minimize the average squared error by the same argument, or replace the population moments with sample moments. This gives

$$
\widehat b_n=\frac{S_{XY,n}}{S_{X,n}^2},\qquad
\widehat a_n=\bar Y_n-\widehat b_n\bar X_n
\qquad(S_{X,n}^2>0).
$$

When $$S_{X,n}^2=0$$, we can choose a slope of $$0$$ and intercept $$\bar Y_n$$. This minimizes the sample squared error because all $$X_i$$ are equal. By the strong law and continuity, $$\widehat a_n\to a$$ and $$\widehat b_n\to b$$ a.s.

**Example.** The three pairs $$(1,2),(2,3),(3,7)$$ give $$\bar x=2$$, $$\bar y=4$$, $$s_X^2=1$$, $$s_Y^2=7$$, and $$s_{XY}=5/2$$. The sample correlation is $$5/(2\sqrt7)$$, and the fitted regression line is $$\widehat y=-1+(5/2)x$$.

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
