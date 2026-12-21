---
title: "Estimation - Bayesian Estimators"
slug: bayesian-estimation
topics: [statistics]
order: 85
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

In [maximum likelihood estimation]({{ '/writing/statistics/maximum-likelihood/' | relative_url }}), the likelihood describes how well each candidate parameter fits the observed sample. Bayesian estimation combines that likelihood with a prior distribution to obtain a posterior distribution. The posterior can provide a point estimate under a chosen loss, a probability that the parameter lies in a region, or a prediction for a future observation.

## The Bayesian model and posterior distribution {#prior-likelihood-and-posterior}

Write $$\theta$$ for a value in parameter space $$\mathcal T$$, $$\Theta$$ for the random variable modeling the parameter, and $$\boldsymbol X$$ for the data. Choose a prior distribution $$\Pi$$ for $$\Theta$$. For each $$\theta$$, the sampling model $$f(\boldsymbol x\mid\theta)$$ specifies the conditional mass function or density of the data. Holding the observed sample fixed, set $$L_{\boldsymbol x}(\theta)=f(\boldsymbol x\mid\theta)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Bayesian updating)</p>

For a sample $$\boldsymbol x$$ with marginal mass or density $$0<m(\boldsymbol x)<\infty$$, the posterior probability of any measurable set $$C\subseteq\mathcal T$$ is

$$
m(\boldsymbol x)=\int_{\mathcal T}L_{\boldsymbol x}(\theta)\,\Pi(d\theta),
\qquad
\Pi(C\mid\boldsymbol x)
=\frac{\int_C L_{\boldsymbol x}(\theta)\,\Pi(d\theta)}{m(\boldsymbol x)}.
$$

If the prior has mass function or density $$\pi(\theta)$$ with respect to counting or Lebesgue measure, respectively, the posterior has the form

$$
\pi(\theta\mid\boldsymbol x)=
\frac{L_{\boldsymbol x}(\theta)\pi(\theta)}{m(\boldsymbol x)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Construct the joint distribution of parameter and data by first drawing the parameter from $$\Pi$$ and then drawing the data from $$f(\cdot\mid\theta)$$. For a measurable data set $$D$$, integrating $$L_{\boldsymbol x}(\theta)\Pi(d\theta)$$ over $$C$$ and then over $$\boldsymbol x\in D$$ gives the joint probability $$\mathbb P(\Theta\in C,\boldsymbol X\in D)$$. For $$C=\mathcal T$$, the inner integral gives the marginal density $$m(\boldsymbol x)$$. Dividing by that marginal gives the required conditional probability. If $$\Pi$$ has a density or mass function, replace $$\Pi(d\theta)$$ with $$\pi(\theta)$$ times the corresponding measure.

</details>

For a discrete parameter, the prior integral is the sum $$\sum_\theta L_{\boldsymbol x}(\theta)\pi(\theta)$$. For a continuous prior with density, integrate with respect to $$d\theta$$. When the posterior family is recognizable, match its parameters to the part of $$L_{\boldsymbol x}(\theta)\pi(\theta)$$ that depends on $$\theta$$ and use that family's normalizing constant.

If $$X_1,\ldots,X_n$$ are IID **conditional on** $$\Theta=\theta$$, then $$L_{\boldsymbol x}(\theta)=\prod_{i=1}^n f(x_i\mid\theta)$$. To update from two conditionally independent batches, multiply the prior by the first likelihood, then use the resulting posterior as the prior for the second batch. This agrees with a single update using the product of the likelihoods. After integrating out the common parameter $$\Theta$$, observations can be dependent.

A uniform prior on a finite-measure domain assigns equal weight in the chosen parameterization. A nonlinear change of variable generally changes that density. For instance, if $$P$$ is uniform on $$(0,1)$$, then $$Q=P^2$$ has distribution function $$\mathbb P(Q\le q)=\sqrt q$$ and density $$1/(2\sqrt q)$$ for $$0<q<1$$.

## Point estimation under a loss function {#bayes-estimators-and-loss}

To estimate a real-valued function $$g(\theta)$$, set $$Z=g(\Theta)$$. Given data $$\boldsymbol x$$ and loss $$\mathcal L(z,a)$$, choose the reported value $$a$$ to minimize the posterior expectation $$\mathbb E[\mathcal L(Z,a)\mid\boldsymbol X=\boldsymbol x]$$. This is the posterior risk of decision $$a$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (The posterior mean under squared error)</p>

If $$\mathbb E[Z^2]<\infty$$ and every real number is an allowed report, the Bayes estimator under loss $$(Z-a)^2$$ is

$$
\delta_{\mathrm B}(\boldsymbol X)=\mathbb E[Z\mid\boldsymbol X].
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Fix the observed sample $$\boldsymbol x$$ and write $$\bar z=\mathbb E[Z\mid\boldsymbol x]$$. Expand the square of $$(Z-\bar z)+(\bar z-a)$$.

$$
\begin{aligned}
\mathbb E[(Z-a)^2\mid\boldsymbol x]
&=\mathbb E[(Z-\bar z)^2\mid\boldsymbol x]
  +2(\bar z-a)\mathbb E[Z-\bar z\mid\boldsymbol x]
  +(\bar z-a)^2\\
&=\operatorname{Var}(Z\mid\boldsymbol x)+(a-\bar z)^2.
\end{aligned}
$$

The cross term is zero by the definition of $$\bar z$$. The posterior variance is constant in $$a$$, and the remaining square is minimized at $$a=\bar z$$. Taking expectation over the data shows that this rule also minimizes $$\mathbb E[(Z-\delta(\boldsymbol X))^2]$$, the Bayes risk integrated over the prior and sampling model.

</details>

If reports are constrained, the same decomposition calls for the allowed value nearest to the posterior mean, provided a nearest value exists. Under absolute error, a **posterior median** is optimal. To see this, let $$F$$ be the posterior distribution function of $$Z$$. The left and right derivatives of $$a\mapsto\mathbb E[\lvert Z-a\rvert\mid\boldsymbol x]$$ are $$2F(a^-)-1$$ and $$2F(a)-1$$. This convex function is minimized when the left derivative is nonpositive and the right derivative is nonnegative, which gives $$F(a^-)\le1/2\le F(a)$$.

For discrete parameters and loss $$\mathbf1_{\{a\ne\Theta\}}$$, the posterior risk is $$1-\Pi(\{a\}\mid\boldsymbol x)$$, so choose a value with largest posterior probability. For a continuous density, **MAP** denotes a point maximizing posterior density when a maximum is attained. MAP and posterior means summarize the same distribution in different ways. If prior density is constant on the parameter space and the posterior attains its maximum, MAP agrees with MLE on that space.

### Risk at a fixed parameter {#conditional-risk-and-bayes-risk}

To assess an estimator of $$\theta$$ over repeated samples from a fixed parameter value, use $$\operatorname{Bias}_\theta(\delta)=\mathbb E_\theta[\delta(\boldsymbol X)]-\theta$$ and $$\operatorname{MSE}_\theta(\delta)=\mathbb E_\theta[(\delta(\boldsymbol X)-\theta)^2]$$. The Bayes risk under squared error averages this MSE under the prior $$\Pi$$. Optimizing the prior average does not ensure smaller MSE at every $$\theta$$. Posterior variance is a separate quantity, measuring the dispersion of the parameter after the sample has been fixed.

For sequential data, set $$\mathcal F_n=\sigma(X_1,\ldots,X_n)$$ and $$\delta_n=\mathbb E[\Theta\mid\mathcal F_n]$$ for integrable $$\Theta$$. Under the joint prior and sampling model, the tower property gives

$$
\mathbb E[\delta_{n+1}\mid\mathcal F_n]
=\mathbb E\!\left[\mathbb E[\Theta\mid\mathcal F_{n+1}]
                    \mid\mathcal F_n\right]
=\mathbb E[\Theta\mid\mathcal F_n]=\delta_n.
$$

Thus the sequence of posterior means is a martingale. Averaging the next estimate over the possible new observations gives the current estimate. [Conditional Expectation]({{ '/writing/probability/conditional-expectation/#basic-properties' | relative_url }})

### Conjugate priors and prediction {#conjugate-priors-and-prediction}

A prior family is **conjugate** to a sampling model if each update produces a posterior in the same family. This lets us update the family's parameters, such as by adding the success count to a beta shape. When a new observation $$X_*$$ is conditionally independent of the old data given $$\Theta$$, the posterior predictive distribution averages the model for $$X_*$$ under the posterior.

$$
f(x_*\mid\boldsymbol x)
=\int_{\mathcal T} f(x_*\mid\theta)\,\Pi(d\theta\mid\boldsymbol x).
$$

## Beta–Bernoulli model {#beta-bernoulli}

Let $$X_1,\ldots,X_n\mid P=p$$ be IID Bernoulli with success probability $$p$$, and choose $$P\sim\operatorname{Beta}(\alpha,\beta)$$ for $$\alpha,\beta>0$$. If the sample contains $$s=\sum_i x_i$$ successes, its likelihood is $$p^s(1-p)^{n-s}$$. Multiply by the prior beta density and collect exponents.

$$
\begin{aligned}
L_{\boldsymbol x}(p)\pi(p)
&=\frac{p^{s+\alpha-1}(1-p)^{n-s+\beta-1}}{B(\alpha,\beta)},\\
P\mid\boldsymbol X=\boldsymbol x
&\sim\operatorname{Beta}(\alpha+s,\beta+n-s),\\
\widehat p_{\mathrm B}&=\frac{\alpha+s}{\alpha+\beta+n}.
\end{aligned}
$$

A success adds $$1$$ to the first shape and a failure adds $$1$$ to the second. Normalizing the beta kernel uses $$B(\alpha+s,\beta+n-s)$$. If the success count is observed in place of the ordered sequence, the likelihood gains a factor $$\binom ns$$. The factor cancels during normalization, so the posterior is the same.

### Example with six trials {#beta-bernoulli-example}

Use the prior $$\operatorname{Beta}(2,3)$$ and observe $$(1,0,1,1,0,1)$$. Four of six trials succeed and two fail, giving likelihood proportional to $$p^4(1-p)^2$$. The prior kernel is $$p(1-p)^2$$. Their product is $$p^5(1-p)^4$$, giving the posterior $$\operatorname{Beta}(6,5)$$. In particular,

$$
\begin{aligned}
m(\boldsymbol x)&=\frac{B(6,5)}{B(2,3)}=\frac1{105},\\
\mathbb E[P\mid\boldsymbol x]&=\frac6{11},\qquad
\operatorname{Var}(P\mid\boldsymbol x)=\frac{6\cdot5}{11^2\cdot12}=\frac5{242},\\
\widehat p_{\mathrm{MAP}}&=\frac{6-1}{6+5-2}=\frac59,\qquad
\widehat p_{\mathrm{MLE}}=\frac46=\frac23.
\end{aligned}
$$

The marginal probability $$1/105$$ is for the exact ordered sample. The marginal probability of four successes in six trials is $$\binom64/105=1/7$$. The predictive probability of success on the next trial is $$\mathbb E[P\mid\boldsymbol x]=6/11$$, since the conditional success probability given $$P$$ is $$P$$. The $$0.025$$ and $$0.975$$ quantiles of $$\operatorname{Beta}(6,5)$$ give the $$95\%$$ credible interval of approximately $$[0.2624,0.8129]$$. The two excluded tails have equal posterior probability.

### Bias, MSE, and prior weight {#beta-bernoulli-risk}

Set $$c=\alpha+\beta$$ and $$S=\sum_i X_i$$. The estimator is a weighted average of the prior mean and the sample success proportion.

$$
\delta_{\mathrm B}
=\frac{\alpha+S}{c+n}
=\frac{c}{c+n}\frac{\alpha}{c}
 +\frac{n}{c+n}\frac Sn.
$$

At fixed $$p$$, $$S\sim\operatorname{Binomial}(n,p)$$, so $$\mathbb E_p[S]=np$$ and $$\operatorname{Var}_p(S)=np(1-p)$$. Substitute them into the affine rule in $$S$$ and apply the MSE decomposition.

$$
\begin{aligned}
\operatorname{Bias}_p(\delta_{\mathrm B})
&=\frac{\alpha+np}{c+n}-p=\frac{\alpha-cp}{c+n},\\
\operatorname{Var}_p(\delta_{\mathrm B})
&=\frac{np(1-p)}{(c+n)^2},\\
\operatorname{MSE}_p(\delta_{\mathrm B})
&=\frac{np(1-p)+(\alpha-cp)^2}{(c+n)^2}.
\end{aligned}
$$

For a fixed prior and each fixed $$p$$, bias and MSE tend to zero. At a given sample size $$n$$, choosing $$\alpha=\beta=\sqrt n/2$$ gives a special case. The numerator in the MSE becomes $$n[p(1-p)+(1/2-p)^2]=n/4$$, giving constant MSE $$n/[4(n+\sqrt n)^2]$$ across $$p$$. This rule is minimax under squared error. The maximum MSE of any rule is at least its Bayes risk under the chosen prior. The constant-MSE Bayes rule achieves this lower bound by minimizing that risk. The prior in this minimax example is chosen using $$n$$ before observing data.

## Bernoulli with two parameter values {#two-point-bernoulli}

Suppose only $$p=1/2$$ and $$p=1$$ are possible. Set $$\mathbb P(P=1)=w$$ with $$0<w<1$$. For a sample with $$s$$ successes in $$n$$ trials, the likelihood at $$p=1/2$$ is $$2^{-n}$$ for every ordered sequence. At $$p=1$$ it equals $$1$$ when $$s=n$$ and $$0$$ otherwise. Apply Bayes' rule to these two masses.

$$
q_{\boldsymbol x}=\mathbb P(P=1\mid\boldsymbol x)
=\frac{w\mathbf 1_{\{s=n\}}}
       {w\mathbf 1_{\{s=n\}}+(1-w)2^{-n}},
\qquad
\mathbb E[P\mid\boldsymbol x]=\frac{1+q_{\boldsymbol x}}2.
$$

**Example.** Choose $$w=1/3$$ and observe three successes in a row. The unnormalized weights for $$p=1$$ and $$p=1/2$$ are $$1/3$$ and $$(2/3)2^{-3}=1/12$$, respectively. Thus $$q_{\boldsymbol x}=4/5$$ and the posterior mean is $$9/10$$. If any real report is allowed, $$9/10$$ is optimal under squared error. If the choice is restricted to $$1/2$$ and $$1$$, their posterior risks are $$(4/5)(1/2)^2=1/5$$ and $$(1/5)(1/2)^2=1/20$$, respectively, so choose $$1$$. A single failure makes the posterior probability of $$p=1$$ zero. [Comparison with Bernoulli MLE]({{ '/writing/statistics/maximum-likelihood/#bernoulli-mle' | relative_url }})

## Beta–geometric model {#beta-geometric}

Let $$X_i$$ be the number of trials until the first success in sequence $$i$$. Given $$P=p$$, each observation has probability $$p(1-p)^{x_i-1}$$. Set $$d=\sum_i(x_i-1)$$. The data contain exactly $$n$$ successes ending the sequences and $$d$$ preceding failures. With a $$\operatorname{Beta}(\alpha,\beta)$$ prior,

$$
\begin{aligned}
\pi(p\mid\boldsymbol x)
&\propto p^{\alpha-1}(1-p)^{\beta-1}p^n(1-p)^d,\\
P\mid\boldsymbol x &\sim\operatorname{Beta}(\alpha+n,\beta+d),\qquad
\widehat p_{\mathrm B}=\frac{\alpha+n}{\alpha+\beta+n+d}.
\end{aligned}
$$

**Example.** With prior $$\operatorname{Beta}(2,2)$$ and trial counts $$(1,2,4,3)$$, we have $$n=4$$ and $$d=0+1+3+2=6$$. The likelihood is $$p^4(1-p)^6$$ and multiplying by the prior gives kernel $$p^5(1-p)^7$$. Thus the posterior is $$\operatorname{Beta}(6,8)$$, the Bayes estimate is $$\widehat p_{\mathrm B}=6/14=3/7$$, and the MLE is $$4/10=2/5$$.

If the target is the expected trial count $$1/P$$, take the posterior expectation of that quantity. For $$P\mid\boldsymbol x\sim\operatorname{Beta}(a',b')$$ with $$a'>1$$, integrating the density against $$1/p$$ gives $$\mathbb E[1/P\mid\boldsymbol x]=B(a'-1,b')/B(a',b')=(a'+b'-1)/(a'-1)$$. In this example $$a'=6,b'=8$$, so the estimate is $$13/5$$. Taking the reciprocal of $$\widehat p_{\mathrm B}$$ gives $$7/3$$. [Geometric Distribution]({{ '/writing/statistics/geometric-distribution/' | relative_url }})

## Normal–normal model with known sampling variance {#normal-normal}

Let $$X_i\mid M=\mu$$ be IID normal with mean $$\mu$$ and known variance $$\sigma^2>0$$. Use the prior $$M\sim\mathcal N(\mu_0,\tau_0^2)$$. Set $$J_0=1/\tau_0^2$$ and $$J_x=n/\sigma^2$$, the prior precision and the sample-mean precision, respectively. Split $$\sum_i(x_i-\mu)^2=\sum_i(x_i-\bar x)^2+n(\bar x-\mu)^2$$. The first term is constant in $$\mu$$, so multiplying prior and likelihood leaves the following parameter-dependent kernel.

$$
\begin{aligned}
\pi(\mu\mid\boldsymbol x)
&\propto\exp\!\left[-\frac12\bigl(J_0(\mu-\mu_0)^2+J_x(\mu-\bar x)^2\bigr)\right],\\
J_0(\mu-\mu_0)^2+J_x(\mu-\bar x)^2
&=(J_0+J_x)\mu^2-2(J_0\mu_0+J_x\bar x)\mu+C\\
&=(J_0+J_x)(\mu-\mu_n)^2+C',
\qquad
\mu_n=\frac{J_0\mu_0+J_x\bar x}{J_0+J_x}.
\end{aligned}
$$

Here $$C,C'$$ depend only on the data and known quantities. Completing the square therefore identifies the posterior.

$$
M\mid\boldsymbol x\sim\mathcal N(\mu_n,v_n),
\qquad v_n=\frac1{J_0+J_x}.
$$

Posterior precision is the sum of the two precisions. The posterior mean weights the prior and sample means by their respective precisions. Here the posterior variance depends only on $$n,\sigma^2,\tau_0^2$$.

**Example.** Use prior $$\mathcal N(3,1)$$, known $$\sigma^2=4$$, and sample $$(2,4,4,6)$$. The sample mean is $$4$$, and $$J_0=J_x=1$$. Therefore

$$
\mu_n=\frac{1\cdot3+1\cdot4}{2}=\frac72,\qquad
v_n=\frac12,\qquad
M\mid\boldsymbol x\sim\mathcal N\!\left(\frac72,\frac12\right).
$$

The Bayes estimate is $$3.5$$. The MLE is $$4$$, while MAP is also $$3.5$$ because the normal posterior has its mode at its mean. The $$95\%$$ credible interval is $$3.5\pm\Phi^{-1}(0.975)\sqrt{1/2}$$, approximately $$[2.114,4.886]$$. To predict $$X_*$$, write $$X_*=M+\varepsilon_*$$ with $$\varepsilon_*\sim\mathcal N(0,4)$$ independent of $$M$$ and the data. Thus $$X_*\mid\boldsymbol x\sim\mathcal N(3.5,4.5)$$. Its variance consists of $$4$$ from new-observation variability and $$0.5$$ from uncertainty about the mean.

Set $$w_0=J_0/(J_0+J_x)$$ and $$w_x=J_x/(J_0+J_x)$$. At fixed true mean $$\mu$$, the sample mean has expectation $$\mu$$ and variance $$\sigma^2/n$$. Hence

$$
\begin{aligned}
\operatorname{Bias}_\mu(\delta_{\mathrm B})&=w_0(\mu_0-\mu),\\
\operatorname{MSE}_\mu(\delta_{\mathrm B})&=w_x^2\frac{\sigma^2}{n}
                                          +w_0^2(\mu_0-\mu)^2.
\end{aligned}
$$

As $$n\to\infty$$, $$w_0\to0$$ and $$w_x\to1$$, giving mean-square consistency at each fixed $$\mu$$. [Normal MLE]({{ '/writing/statistics/maximum-likelihood/#normal-mle' | relative_url }})

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
