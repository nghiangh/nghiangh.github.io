---
title: "Estimation - Maximum Likelihood"
slug: maximum-likelihood
topics: [statistics]
order: 80
lang: en
math: true
authors: [nghia-hieu-nguyen]
published: true
---

After observing a sample, we can evaluate each parameter value by the probability or density the model assigns to those observations. **Maximum likelihood estimation** (MLE) chooses a value that makes this quantity as large as possible. The examples below go from writing the likelihood to checking the solution, including cases involving boundaries, ties, and an unattained supremum.

## Likelihood and log-likelihood {#likelihood-and-log-likelihood}

Let $$\boldsymbol X$$ be a data vector with joint mass function or density $$f_{\boldsymbol\theta}$$, where $$\boldsymbol\theta\in\Theta$$. Write these functions on the same data space and with respect to the same counting or Lebesgue measure. Once $$\boldsymbol x$$ has been observed, hold it fixed and treat $$f_{\boldsymbol\theta}(\boldsymbol x)$$ as a function of $$\boldsymbol\theta$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Likelihood and maximum likelihood estimator)</p>

The likelihood and log-likelihood at the observed sample $$\boldsymbol x$$ are

$$
L_{\boldsymbol x}(\boldsymbol\theta)=f_{\boldsymbol\theta}(\boldsymbol x),
\qquad
\ell_{\boldsymbol x}(\boldsymbol\theta)=\log L_{\boldsymbol x}(\boldsymbol\theta),
\quad \log 0=-\infty.
$$

A maximum likelihood estimate is an element of $$\operatorname*{arg\,max}_{\boldsymbol\theta\in\Theta}L_{\boldsymbol x}(\boldsymbol\theta)$$. If a measurable rule $$\widehat{\boldsymbol\theta}(\boldsymbol x)$$ selects an element of this set, the statistic $$\widehat{\boldsymbol\theta}(\boldsymbol X)$$ is a maximum likelihood estimator.

</div>

In a discrete model, $$L_{\boldsymbol x}(\boldsymbol\theta)$$ is the probability of the exact sample $$\boldsymbol x$$ under a given parameter. In a continuous model it is the density at the sample. As a function of the parameter with the sample held fixed, the likelihood can integrate to a value other than $$1$$. For example, observing a single Bernoulli success gives $$L_x(p)=p$$ and $$\int_0^1L_x(p)\,dp=1/2$$.

Suppose at least one parameter value gives positive likelihood. Because the logarithm is strictly increasing and maps zero to $$-\infty$$ under our convention, $$L$$ and $$\ell$$ have the same maximizers. Multiplying $$L$$ by a positive factor that depends only on the data also preserves the maximizers. On the log scale this adds or subtracts a term constant in the parameter.

If $$X_1,\ldots,X_n$$ are IID with mass function or density $$g_{\boldsymbol\theta}$$, then

$$
L_{\boldsymbol x}(\boldsymbol\theta)=\prod_{i=1}^n g_{\boldsymbol\theta}(x_i),
\qquad
\ell_{\boldsymbol x}(\boldsymbol\theta)=\sum_{i=1}^n\log g_{\boldsymbol\theta}(x_i).
$$

Logging turns the product into a sum, which usually simplifies differentiation. For dependent observations, use the joint distribution, as in the hypergeometric example near the end of the article.

## Finding and checking the maximum {#maximizing-the-likelihood}

First determine where the observed sample has positive likelihood. This is especially important when the data support depends on the parameters, as in the uniform model. An indicator in the density can become a constraint in the optimization problem.

For an interior point $$\boldsymbol\theta\in\mathbb R^k$$ and a differentiable log-likelihood, the score is $$\boldsymbol U(\boldsymbol\theta)=\nabla_{\boldsymbol\theta}\ell_{\boldsymbol x}(\boldsymbol\theta)$$. Any interior maximizer must satisfy $$\boldsymbol U(\boldsymbol\theta)=\boldsymbol 0$$. After solving this equation:

- If the log-likelihood is strictly concave on a convex domain, an interior score root is the unique global maximizer. For a differentiable concave function, the tangent at that root lies above the graph and has zero slope.
- A negative definite Hessian at a root directly establishes a strict local maximum. To verify a global maximum, use monotonicity, a decomposition, or a comparison of candidates and boundary values.
- For discrete parameters, compare likelihood values directly or examine their ratios at adjacent parameter values.
- If the supremum is approached only at a point outside the domain, or if the likelihood increases without bound toward the boundary, the sample has no finite MLE in the chosen model.

## Invariance and profile likelihood {#invariance-and-profile-likelihood}

For a target $$\lambda=h(\boldsymbol\theta)$$, several values of $$\boldsymbol\theta$$ may give the same $$\lambda$$. For instance, $$p$$ and $$1-p$$ give the same Bernoulli variance $$p(1-p)$$. The **profile likelihood** at $$\lambda$$ is the best likelihood available subject to the constraint $$h(\boldsymbol\theta)=\lambda$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Invariance of maximum likelihood)</p>

Let $$h\colon\Theta\to h(\Theta)$$ and define

$$
L_{\mathrm{prof}}(\lambda)
=\sup_{\boldsymbol\theta\in\Theta:\,h(\boldsymbol\theta)=\lambda}
L_{\boldsymbol x}(\boldsymbol\theta).
$$

If $$\widehat{\boldsymbol\theta}$$ is an MLE of $$\boldsymbol\theta$$, then $$h(\widehat{\boldsymbol\theta})$$ maximizes $$L_{\mathrm{prof}}$$ over $$h(\Theta)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

Set $$\widehat\lambda=h(\widehat{\boldsymbol\theta})$$. The constraint set for $$\widehat\lambda$$ contains $$\widehat{\boldsymbol\theta}$$, so $$L_{\mathrm{prof}}(\widehat\lambda)\ge L_{\boldsymbol x}(\widehat{\boldsymbol\theta})$$. For every $$\boldsymbol\theta\in\Theta$$, the likelihood is at most the global maximum $$L_{\boldsymbol x}(\widehat{\boldsymbol\theta})$$. Taking a supremum over each constraint set gives

$$
L_{\mathrm{prof}}(\lambda)
\le L_{\boldsymbol x}(\widehat{\boldsymbol\theta})
=L_{\mathrm{prof}}(\widehat\lambda)
\qquad(\lambda\in h(\Theta)).
$$

</details>

If $$h$$ is one-to-one, each constraint set is a singleton, so $$L_{\mathrm{prof}}(\lambda)=L_{\boldsymbol x}(h^{-1}(\lambda))$$. For example, changing a scale $$b>0$$ to a rate $$1/b$$ converts its estimate from $$\widehat b$$ to $$1/\widehat b$$. Holding one coordinate fixed and optimizing over the remaining coordinates is another use of profile likelihood.

## Examples with discrete distributions {#discrete-examples}

### Bernoulli {#bernoulli-mle}

Let the $$X_i\sim\operatorname{Bernoulli}(p)$$ be independent, with $$p\in[0,1]$$. For a binary sample $$\boldsymbol x$$, set $$s=\sum_i x_i$$. The likelihood has $$s$$ factors of $$p$$ and $$n-s$$ factors of $$1-p$$. For $$0<p<1$$,

$$
\begin{aligned}
L(p)&=p^s(1-p)^{n-s},\qquad
\ell(p)=s\log p+(n-s)\log(1-p),\\
\ell'(p)&=\frac{s}{p}-\frac{n-s}{1-p}=\frac{s-np}{p(1-p)},\\
\ell''(p)&=-\frac{s}{p^2}-\frac{n-s}{(1-p)^2}<0.
\end{aligned}
$$

If $$0<s<n$$, the score's numerator changes from positive to negative at $$p=s/n$$. If $$s=0$$, the likelihood $$(1-p)^n$$ decreases and its maximum is at $$0$$. If $$s=n$$, the likelihood $$p^n$$ increases and its maximum is at $$1$$. Thus $$\widehat p=s/n$$ on $$[0,1]$$. On the open interval $$(0,1)$$, either constant sample gives only a supremum at the boundary. Using the success count as the data adds the factor $$\binom ns$$, independent of $$p$$, so it gives the same MLE.

**Example with two parameter spaces.** The sample $$(1,0,1,1,0,1)$$ gives $$s=4,n=6$$, so the score vanishes at $$\widehat p=2/3$$. By invariance, the MLE of the variance $$p(1-p)$$ is $$(2/3)(1/3)=2/9$$. If the model restricts $$p$$ to $$\{1/2,1\}$$, the same sample gives $$L(1/2)=2^{-6}=1/64$$ and $$L(1)=0$$, so the MLE on the new domain is $$1/2$$.

On this discrete domain the estimator is $$U=1/2+(1/2)\mathbf1_{\{S=n\}}$$, with $$S=\sum_iX_i$$. When $$p=1/2$$, all trials succeed with probability $$2^{-n}$$, and the error is $$1/2$$ exactly on that event. Thus $$\mathbb E[U]=1/2+2^{-n-1}$$ and $$\operatorname{MSE}(U)=2^{-n-2}$$. At $$p=1$$, the error is zero a.s. The estimator is therefore mean-square consistent. [Bernoulli Distribution]({{ '/writing/statistics/bernoulli-distribution/' | relative_url }})

### Geometric and negative binomial {#geometric-and-negative-binomial-mle}

For a geometric law counting trials through the first success, $$\mathbb P_p(X=x)=p(1-p)^{x-1}$$ for integer $$x\ge1$$. Let $$d=\sum_i(x_i-1)$$ be the total failure count. The likelihood is $$p^n(1-p)^d$$. From $$\ell'(p)=n/p-d/(1-p)$$, the score equation is $$n(1-p)=dp$$. For $$d>0$$, $$\widehat p=n/(n+d)=1/\bar x$$ is the unique maximizer by $$\ell''(p)=-n/p^2-d/(1-p)^2<0$$. For failure counts $$F=X-1$$, the same rule is $$\widehat p=1/(1+\bar f)$$. If $$d=0$$, the supremum is at $$p=1$$ and is attained only if the model permits certain success.

**Geometric example.** The first successes occur on trials $$(1,2,4,3)$$. There are $$n=4$$ sequences and $$d=0+1+3+2=6$$ failures. The likelihood is $$p^4(1-p)^6$$. Solving $$4(1-p)=6p$$ gives $$\widehat p=2/5$$, the same as $$1/(10/4)$$ from the trial counts. [Geometric Distribution]({{ '/writing/statistics/geometric-distribution/' | relative_url }})

For a negative binomial law counting failures before $$k$$ successes with known $$k>0$$, the mass at $$x_i$$ is proportional to $$p^k(1-p)^{x_i}$$ as a function of $$p$$. The combinatorial factors depend only on the data and the known shape. Let $$s=\sum_i x_i$$. Then

$$
\begin{aligned}
\ell(p)&=nk\log p+s\log(1-p)+C,\\
\ell'(p)&=\frac{nk}{p}-\frac{s}{1-p},&
\ell''(p)&=-\frac{nk}{p^2}-\frac{s}{(1-p)^2}<0,\\
nk(1-\widehat p)&=s\widehat p
&\Longrightarrow\qquad \widehat p&=\frac{nk}{nk+s}=\frac{k}{k+\bar x}.
\end{aligned}
$$

The expression gives an interior solution when $$s>0$$. If $$s=0$$, the likelihood increases toward $$p=1$$. If $$k$$ is also unknown, the combinatorial factors depend on $$k$$ and must be retained in the likelihood.

**Negative binomial example.** Suppose $$k=2$$ is known and the failure counts are $$(0,0,6)$$. Then $$nk=6$$ and $$s=6$$, giving $$\ell(p)=6\log p+6\log(1-p)+C$$. Solving $$6(1-p)=6p$$ gives $$\widehat p=1/2$$. The fitted mean is $$k(1-\widehat p)/\widehat p=2$$, equal to the sample mean. [Negative Binomial Distribution]({{ '/writing/statistics/negative-binomial-distribution/' | relative_url }})

## Examples with continuous distributions {#continuous-examples}

### Normal with unknown mean and variance {#normal-mle}

Let the $$X_i\sim\mathcal N(\mu,v)$$ be independent, with $$v=\sigma^2>0$$. Set $$Q(\mu)=\sum_i(x_i-\mu)^2$$. Multiplying the normal densities and taking partial derivatives gives

$$
\begin{aligned}
\ell(\mu,v)&=-\frac n2\log(2\pi)-\frac n2\log v-\frac{Q(\mu)}{2v},\\
\partial_\mu\ell(\mu,v)&=\frac{\sum_i(x_i-\mu)}{v}
=\frac{n(\bar x-\mu)}{v},\\
\partial_v\ell(\mu,v)&=-\frac{n}{2v}+\frac{Q(\mu)}{2v^2}.
\end{aligned}
$$

To check global optimality, first hold $$v$$ fixed. The identity $$Q(\mu)=Q(\bar x)+n(\bar x-\mu)^2$$ shows that $$\bar x$$ uniquely minimizes $$Q(\mu)$$. Because its coefficient in the log-likelihood is negative, this value maximizes likelihood for every $$v>0$$. Substitute $$\mu=\bar x$$ and write the derivative in $$v$$ as $$(Q(\bar x)-nv)/(2v^2)$$. When $$Q(\bar x)>0$$, the derivative is positive before $$v=Q(\bar x)/n$$ and negative after it. Thus

$$
\widehat\mu=\bar x,\qquad
\widehat v=\frac1n\sum_i(x_i-\bar x)^2,\qquad
\widehat\sigma=\sqrt{\widehat v}.
$$

If all observations are equal, $$Q(\bar x)=0$$ and $$\ell(\bar x,v)\to+\infty$$ as $$v\downarrow0$$. Thus the model $$v>0$$ has no MLE for this sample. If $$\mu=\mu_0$$ is known, hold it fixed and maximize over $$v$$ to obtain $$\widehat v=Q(\mu_0)/n$$ when $$Q(\mu_0)>0$$.

**Example.** For $$(2,4,4,6)$$, we have $$\bar x=4$$ and $$Q(4)=4+0+0+4=8$$. The score in $$v$$ is $$(8-4v)/(2v^2)$$, giving $$\widehat v=2$$ and $$\widehat\sigma=\sqrt2$$. The corrected sample variance is $$8/3$$. The MLE denominator is $$n=4$$ because the coefficient of $$\log v$$ contributes that factor when differentiated. By invariance, the MLE of $$\mathbb E[X^2]=\mu^2+v$$ is $$4^2+2=18$$, the average of the squared observations. [Comparison with the Method of Moments]({{ '/writing/statistics/method-of-moments/#normal-worked-example' | relative_url }})

## Uniform models and boundary maxima {#uniform-mle}

This section uses density versions positive on the closed model intervals. Write $$x_{(1)}=\min_i x_i$$ and $$x_{(n)}=\max_i x_i$$.

### Known left endpoint and unknown width {#uniform-known-left-endpoint}

Let the $$X_i$$ be IID uniform on $$[0,h]$$ for $$h>0$$. For a nonnegative sample with $$x_{(n)}>0$$,

$$
L(h)=h^{-n}\mathbf1_{\{h\ge x_{(n)}\}}.
$$

On the positive likelihood domain, $$h^{-n}$$ strictly decreases. The maximum therefore occurs at the smallest feasible width, $$\widehat h=x_{(n)}$$. If all observations are zero, the likelihood is unbounded as $$h\downarrow0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Bias and MSE of the sample maximum)</p>

Set $$B=X_{(n)}$$. Under the uniform model on $$[0,h]$$,

$$
\operatorname{Bias}(B)=-\frac{h}{n+1},\qquad
\operatorname{Var}(B)=\frac{nh^2}{(n+1)^2(n+2)},\qquad
\operatorname{MSE}(B)=\frac{2h^2}{(n+1)(n+2)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Proof</summary>

For $$0\le t\le1$$, the event $$B/h\le t$$ means every $$X_i\le ht$$. Independence gives probability $$t^n$$ and density $$nt^{n-1}$$. Integrating against $$t^j$$ gives $$\mathbb E[B^j]=h^j n/(n+j)$$ for $$j\ge1$$. Substitute $$j=1,2$$ and simplify.

$$
\begin{aligned}
\mathbb E[B]-h&=\frac{nh}{n+1}-h=-\frac{h}{n+1},\\
\operatorname{Var}(B)&=h^2\left[\frac{n}{n+2}-\frac{n^2}{(n+1)^2}\right],\\
\operatorname{MSE}(B)&=h^2\left[\frac{n}{n+2}-2\frac{n}{n+1}+1\right].
\end{aligned}
$$

</details>

Multiplying $$B$$ by $$(n+1)/n$$ gives an unbiased estimator with variance $$h^2/[n(n+2)]$$. The moment estimator $$2\bar X_n$$ is also unbiased, with variance $$h^2/(3n)$$. The two rules therefore have MSEs of orders $$n^{-2}$$ and $$n^{-1}$$, respectively. For the MLE $$B$$ itself, the convergence rate follows directly from the tail probability

$$
\mathbb P\!\left(n(1-B/h)>t\right)
=\left(1-\frac tn\right)^n\longrightarrow e^{-t}
\qquad(t\ge0,\ n>t).
$$

Thus $$n(1-B/h)$$ converges in distribution to an exponential law with rate $$1$$.

**Example.** The sample $$(0.2,0.6,0.9)$$ gives $$\widehat h_{\mathrm{MLE}}=0.9$$. Every $$h<0.9$$ assigns zero likelihood to the sample, and every $$h>0.9$$ makes $$h^{-3}$$ smaller. The moment estimate is $$2(1.7/3)\approx1.133$$ and the corrected maximum estimate is $$(4/3)(0.9)=1.2$$.

### Known width or both endpoints unknown {#uniform-location-and-width}

If the width $$h_0>0$$ is known and only $$a$$ in $$[a,a+h_0]$$ is unknown, the constraints are $$a\le x_{(1)}$$ and $$a+h_0\ge x_{(n)}$$. For a feasible sample,

$$
\operatorname*{arg\,max}_a L(a)=[x_{(n)}-h_0,\ x_{(1)}].
$$

The likelihood equals the same constant $$h_0^{-n}$$ throughout this interval. For example, $$(0.2,0.7,0.8)$$ with $$h_0=1$$ gives the set $$[-0.2,0.2]$$. Selecting its midpoint $$0$$ is a valid rule.

If both $$a,h$$ are unknown, every feasible interval has width $$h\ge x_{(n)}-x_{(1)}$$. The likelihood is $$h^{-n}$$ wherever feasible, so the shortest feasible interval maximizes it. When the sample range is positive,

$$
\widehat a=x_{(1)},\qquad \widehat h=x_{(n)}-x_{(1)}.
$$

If the sample range is zero, intervals of arbitrarily small positive width can contain the data and the likelihood is unbounded.

For $$n\ge2$$, the first two moments of the standardized minimum $$(X_{(1)}-a)/h$$ are $$1/(n+1)$$ and $$2/[(n+1)(n+2)]$$. These follow by reflecting the maximum. To obtain moments of the fitted width, standardize the sample to $$[0,1]$$ and let $$u,v$$ be its minimum and maximum. Their joint density is $$n(n-1)(v-u)^{n-2}$$ for $$0<u<v<1$$. The factor $$n(n-1)$$ counts choices of the two extreme observations, while $$v-u$$ is the probability that one remaining observation lies between them. For $$r=v-u$$, integrating over $$u$$ from $$0$$ to $$1-r$$ gives density $$n(n-1)r^{n-2}(1-r)$$ for the standardized range. The first two moments yield

$$
\begin{aligned}
\mathbb E[\widehat a]&=a+\frac{h}{n+1},
&\operatorname{Var}(\widehat a)&=\frac{nh^2}{(n+1)^2(n+2)},\\
\mathbb E[\widehat h]&=\frac{n-1}{n+1}h,
&\operatorname{Var}(\widehat h)&=\frac{2(n-1)h^2}{(n+1)^2(n+2)}.
\end{aligned}
$$

For the sample $$(0,0.02,0.04,0.06,1)$$, the MLE gives interval $$[0,1]$$. The moment-fitted interval for the same sample has upper endpoint about $$0.897$$, so the sample likelihood at that uniform model fit is zero. [Uniform Method-of-Moments Example]({{ '/writing/statistics/method-of-moments/#uniform-worked-example' | relative_url }})

## Hypergeometric model with integer parameters {#hypergeometric-mle}

Sample $$n$$ objects uniformly without replacement from a population of $$N$$ objects, $$r$$ of which are marked. If $$y$$ marked objects are observed, the likelihood is

$$
L(N,r)=\frac{\binom{r}{y}\binom{N-r}{n-y}}{\binom{N}{n}},
\qquad r\ge y,\quad N-r\ge n-y.
$$

The constraints ensure there are enough marked and unmarked objects to produce the sample. If the draw order is recorded, the likelihood is the count likelihood divided by $$\binom ny$$. This factor does not depend on $$N,r$$, so both records give the same set of MLEs.

### Known population size, estimating the marked count {#hypergeometric-known-population}

When $$N$$ is known, consider integers $$r\in[y,N-n+y]$$. For two adjacent feasible values, write $$L(r)$$ for the likelihood as a function of $$r$$. The binomial-coefficient ratios give

$$
\begin{aligned}
\frac{L(r)}{L(r-1)}
&=\frac{r}{r-y}\,\frac{N-r-n+y+1}{N-r+1},\\
\frac{L(r)}{L(r-1)}-1
&=\frac{y(N+1)-nr}{(r-y)(N-r+1)}.
\end{aligned}
$$

The denominator is positive for adjacent feasible pairs. Hence the likelihood increases for $$r<(N+1)y/n$$ and decreases for $$r>(N+1)y/n$$. Set $$t=(N+1)y/n$$. For noninteger $$t$$, the solution is $$\lfloor t\rfloor$$ clipped to the feasible interval. For integer $$t$$ with both $$t-1,t$$ feasible, the two values tie. If the turning point lies outside the feasible interval, use the nearest endpoint. Samples with $$y=0$$ or $$y=n$$ give the boundary solutions $$r=0$$ and $$r=N$$, respectively.

**Example.** With $$N=13,n=5,y=3$$, the feasible range is $$3\le r\le11$$ and the threshold is $$t=14(3/5)=8.4$$. Check the two ratios around the turning point.

$$
\frac{L(8)}{L(7)}=\frac85\frac46=\frac{16}{15}>1,\qquad
\frac{L(9)}{L(8)}=\frac96\frac35=\frac9{10}<1.
$$

Thus the MLE is $$r=8$$. The moment equation gives $$Ny/n=7.8$$, so taking the floor of the moment estimate would give $$7$$, with lower likelihood.

### Known marked count, estimating the population size {#hypergeometric-known-marked-count}

Suppose $$r>0$$ is known and $$y\le r$$. Feasible sizes are integers $$N\ge r+n-y$$. At two adjacent feasible sizes, the likelihood as a function of $$N$$ satisfies

$$
\begin{aligned}
\frac{L(N)}{L(N-1)}
&=\frac{N-r}{N-r-n+y}\,\frac{N-n}{N},\\
\frac{L(N)}{L(N-1)}-1
&=\frac{rn-Ny}{N(N-r-n+y)}.
\end{aligned}
$$

If $$y>0$$, the turning point is $$t=rn/y$$. The value $$\lfloor t\rfloor$$ is an MLE. When $$t$$ is an integer and $$t-1$$ is feasible, both $$t-1$$ and $$t$$ are MLEs. If $$y=0$$, the likelihood increases with $$N$$ and tends to $$1$$ because the probability of observing any marked object is at most $$nr/N$$. For $$r>0$$ and $$n\ge1$$ the likelihood is below $$1$$ at every finite $$N$$, so the supremum is unattained.

**Example.** If $$r=60,n=25,y=6$$ then $$N\ge79$$ and the threshold is $$t=250$$. The ratio at $$N=250$$ is $$1$$, so $$N=249$$ and $$N=250$$ tie for the maximum. The moment equation for this sample returns the single value $$rn/y=250$$. [Hypergeometric Distribution]({{ '/writing/statistics/hypergeometric-distribution/' | relative_url }})

## References {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
