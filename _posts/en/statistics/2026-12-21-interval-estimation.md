---
title: "Estimation - Interval Estimation"
slug: interval-estimation
topics: [statistics]
order: 90
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

A sample can have a mean of $$52$$. Draw another sample from the same population and the sample mean may change. Interval estimation uses this sampling variability to construct bounds for an unknown parameter. The confidence level describes how often the procedure produces bounds that contain the parameter under repeated sampling.

## From point estimates to confidence intervals {#confidence-sets}

As in the [overview of estimation]({{ '/writing/statistics/estimation/' | relative_url }}), suppose the data $$\boldsymbol X$$ have distribution $$P_\theta$$ for an unknown $$\theta\in\Theta$$. The quantity of interest is $$\tau(\theta)$$, such as a population mean or variance. A point estimator returns a single value. A set estimator returns a set of candidate values.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Coverage and confidence level)</p>

Let $$C(\boldsymbol X)$$ be a set determined by the data and known quantities. Its **coverage probability** at $$\theta$$ is

$$
c(\theta)=\mathbb P_\theta\bigl\{\tau(\theta)\in C(\boldsymbol X)\bigr\}.
$$

For $$0<\alpha<1$$, we call $$C(\boldsymbol X)$$ a **confidence set at level $$1-\alpha$$** if $$\inf_{\theta\in\Theta}c(\theta)\ge 1-\alpha$$. When the resulting set is an interval on the real line, it is a **confidence interval**.

</div>

Coverage can vary with the parameter. A nominal level of $$95\%$$ requires coverage of at least $$95\%$$ at every parameter value in the model. Some procedures attain exactly $$95\%$$ everywhere. Others can exceed the nominal level, for instance when a discrete distribution offers no cutoff with the desired tail probability.

When we draw independent samples at the same $$\theta$$ and use the same rule each time, the proportion of intervals containing $$\tau(\theta)$$ converges to $$c(\theta)$$ by the law of large numbers. Once we observe $$\boldsymbol x$$, we report the specific interval $$C(\boldsymbol x)$$. The parameter and the endpoints are then fixed. The $$95\%$$ level describes the procedure that produced the interval. To assign a probability to the parameter after observing the data, we need a posterior distribution such as the one in [Bayesian estimation]({{ '/writing/statistics/bayesian-estimation/' | relative_url }}).

Coverage and length matter together. Taking the entire real line gives coverage $$1$$ and leaves every candidate value in play. Within a family of intervals, raising the confidence level typically makes the interval wider. At a fixed level, we can compare interval lengths or their expectations when the endpoints vary from sample to sample.

## Two-sided intervals and one-sided bounds {#two-sided-intervals-and-one-sided-bounds}

A two-sided interval $$[L(\boldsymbol X),U(\boldsymbol X)]$$ gives both a lower and an upper bound for $$\tau(\theta)$$. A question about only one side calls for either a lower confidence bound $$L(\boldsymbol X)$$ or an upper confidence bound $$U(\boldsymbol X)$$. For example, a lower bound answers how low the mean lifetime could plausibly be under the model.

The union bound lets us combine two confidence bounds. Suppose $$L$$ is a lower bound at level $$1-\alpha_L$$ and $$U$$ is an upper bound at level $$1-\alpha_U$$. Then

$$
\begin{aligned}
\mathbb P_\theta\bigl\{L>\tau(\theta)\ \text{or}\ U<\tau(\theta)\bigr\}
&\le \mathbb P_\theta\bigl\{L>\tau(\theta)\bigr\}
  +\mathbb P_\theta\bigl\{U<\tau(\theta)\bigr\}\\
&\le \alpha_L+\alpha_U.
\end{aligned}
$$

Thus, when $$\alpha_L+\alpha_U<1$$, the combined interval has coverage at least $$1-\alpha_L-\alpha_U$$. Splitting the error equally for a $$95\%$$ interval means choosing two bounds at level $$97.5\%$$. The same argument gives a simultaneous confidence region for several parameters. Take the Cartesian product of the individual intervals and bound the probability of missing at least one parameter by the sum of the individual miss probabilities. The union bound also applies when the bounds depend on one another.

## Constructing intervals with pivotal quantities {#pivotal-quantities}

A **pivotal quantity**, or **pivot**, is a function $$V(\boldsymbol X,\theta)$$ of the data and the parameter whose distribution is known and is the same for every $$\theta$$ in the model. To construct a confidence set, choose a region $$B$$ with probability $$1-\alpha$$ under that distribution. Keep the candidate values for which the pivot falls in $$B$$.

$$
C(\boldsymbol X)=\{\vartheta\in\Theta:V(\boldsymbol X,\vartheta)\in B\}.
$$

At the true parameter $$\theta$$, the event $$\theta\in C(\boldsymbol X)$$ is the same as $$V(\boldsymbol X,\theta)\in B$$. Solving for the parameter therefore preserves the coverage probability. For a continuous pivot with quantiles $$q_p$$, a common choice is $$B=[q_{\alpha/2},q_{1-\alpha/2}]$$, which leaves probability $$\alpha/2$$ in each tail. Equal tail probabilities can still produce endpoints at different distances from the point estimate.

A location-scale model offers one way to find a pivot. Write $$X_i=\mu+\sigma Z_i$$, where $$\sigma>0$$ and the distribution of the standardized data vector is known. Then $$\bar Z=(\bar X-\mu)/\sigma$$ and $$S_Z=S_X/\sigma$$, where $$S_X$$ and $$S_Z$$ are the corresponding sample standard deviations. Both statistics calculated on the standardized scale have distributions that do not depend on $$\mu$$ or $$\sigma$$. Which one is useful depends on the parameter of interest and whether its quantiles are available.

## Example 1. A normal mean with known variance {#normal-mean-known-variance}

Suppose $$X_1,\ldots,X_n$$ are independent and each has distribution $$\mathcal N(\mu,\sigma^2)$$, with $$\sigma$$ known. Since $$\bar X\sim\mathcal N(\mu,\sigma^2/n)$$, the pivot $$Z=(\bar X-\mu)/(\sigma/\sqrt n)$$ has a standard normal distribution. Let $$z_p$$ be its quantile of order $$p$$. Then

$$
\mathbb P_\mu\left\{
-z_{1-\alpha/2}\le
\frac{\bar X-\mu}{\sigma/\sqrt n}
\le z_{1-\alpha/2}
\right\}=1-\alpha.
$$

Solving the inequalities for $$\mu$$ gives the two-sided interval

$$
\left[
\bar X-z_{1-\alpha/2}\frac{\sigma}{\sqrt n},\
\bar X+z_{1-\alpha/2}\frac{\sigma}{\sqrt n}
\right].
$$

For example, take $$n=25$$, $$\sigma=10$$, and an observed mean of $$\bar x=52$$. The standard error is $$2$$. The same sample gives the following intervals.

| Confidence level | Interval for the population mean | Length |
| --- | --- | ---: |
| $$90\%$$ | $$[48.71,\ 55.29]$$ | $$6.58$$ |
| $$95\%$$ | $$[48.08,\ 55.92]$$ | $$7.84$$ |
| $$99\%$$ | $$[46.85,\ 57.15]$$ | $$10.30$$ |

A higher confidence level moves the endpoints farther from the sample mean. At the same level and with the same $$\sigma$$, increasing the sample size from $$25$$ to $$100$$ halves the interval length. If we only need a $$95\%$$ lower bound, $$\bar X-z_{0.95}\sigma/\sqrt n$$ gives about $$48.71$$. If $$\sigma$$ is unknown and the sample is still normal with $$n\ge 2$$, the pivot $$(\bar X-\mu)/(S_X/\sqrt n)$$ has a Student $$t$$ distribution with $$n-1$$ degrees of freedom. The corresponding interval uses the sample standard deviation $$S_X$$ and the Student $$t$$ quantile. [Student's t distribution]({{ '/writing/statistics/student-t-distribution/' | relative_url }})

## Example 2. Mean lifetime in an exponential model {#exponential-scale}

Suppose $$X_1,\ldots,X_n$$ are independent lifetimes from an exponential distribution with mean $$\tau>0$$. Each $$2X_i/\tau$$ has a chi-square distribution with $$2$$ degrees of freedom. Set $$Y=\sum_i X_i$$. By additivity of independent chi-square variables,

$$
\frac{2Y}{\tau}\sim\chi^2_{2n}.
$$

Let $$q_p$$ be the quantile of order $$p$$ of $$\chi^2_{2n}$$. Choose $$q_{\alpha/2}$$ and $$q_{1-\alpha/2}$$, then solve the resulting inequalities for $$\tau$$. Because $$\tau$$ appears in the denominator, the larger quantile gives the lower bound and the smaller quantile gives the upper bound.

$$
\left[
\frac{2Y}{q_{1-\alpha/2}},\
\frac{2Y}{q_{\alpha/2}}
\right].
$$

Suppose $$5$$ devices have an observed total lifetime of $$50$$ hours. The point estimate of mean lifetime is $$10$$ hours. With $$10$$ degrees of freedom, $$q_{0.025}$$ and $$q_{0.975}$$ are approximately $$3.247$$ and $$20.483$$. The $$95\%$$ confidence interval is $$[4.88,\ 30.80]$$ hours. Dividing by the smaller quantile, $$3.247$$, places the upper bound well above the point estimate. The same equal-tailed construction gives a symmetric interval in the normal example and an asymmetric one here.

## References {#references}

- Siegrist, K. [*Introduction to Set Estimation*](https://www.randomservices.org/random/interval/Introduction.html). *Random Services*.
- Siegrist, K. [*Estimation in the Normal Model*](https://www.randomservices.org/random/interval/Normal.html). *Random Services*.
