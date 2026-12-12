---
title: Bernoulli Distribution
slug: bernoulli-distribution
topics: [statistics]
order: 20
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A Bernoulli random variable records whether a specified event occurs in one trial. For example, it can record whether a coin lands heads or a component passes inspection. Repeating the experiment under the same conditions gives a sequence of trials. From that sequence we can study the number of successes, the waiting time for the first success, or the proportion of successful trials.

Throughout, $$p$$ denotes the probability of success and $$q=1-p$$ denotes the probability of failure. See [Distribution]({{ '/writing/probability/distribution/' | relative_url }}) for the general definitions of a probability mass function and a cumulative distribution function.

## The Bernoulli law

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Bernoulli distribution)</p>

A random variable $$X$$ has the **Bernoulli distribution** with parameter $$p\in[0,1]$$, written $$X\sim\operatorname{Bernoulli}(p)$$, if

$$
\mathbb P(X=1)=p,\qquad \mathbb P(X=0)=q.
$$

Its probability mass function is zero outside $$\{0,1\}$$. For $$0<p<1$$ it may be written as $$p_X(x)=p^xq^{1-x}$$ for $$x\in\{0,1\}$$.

</div>

The labels $$1$$ and $$0$$ stand for success and failure. Success here means the event chosen for study. For an event $$A$$, the indicator $$\mathbf 1_A$$ has the Bernoulli law with parameter $$\mathbb P(A)$$. Conversely, every Bernoulli variable satisfies $$X=\mathbf 1_{\{X=1\}}$$ almost surely. Interchanging the labels replaces $$X$$ by $$1-X$$, which has law $$\operatorname{Bernoulli}(q)$$. At the endpoints $$p=0$$ and $$p=1$$, the distribution is concentrated at $$0$$ and $$1$$, respectively.

The CDF accumulates the masses at $$0$$ and $$1$$.

$$
F_X(t)=
\begin{cases}
0,&t<0,\\
q,&0\le t<1,\\
1,&t\ge1.
\end{cases}
$$

Thus, for any real-valued function $$g$$ defined on $$\{0,1\}$$,

$$
\mathbb E[g(X)]=q\,g(0)+p\,g(1).
$$

This two-point average is the starting point for both the moment and transform formulas.

## Moments and transforms

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of a Bernoulli variable)</p>

If $$X\sim\operatorname{Bernoulli}(p)$$, then for every integer $$k\ge1$$,

$$
\mathbb E[X^k]=p,\qquad
\mathbb E[(X-p)^k]=q(-p)^k+p q^k.
$$

In particular, $$\mathbb E[X]=p$$ and $$\operatorname{Var}(X)=pq$$. For $$0<p<1$$, the skewness and kurtosis are

$$
\gamma_1=\frac{1-2p}{\sqrt{pq}},
\qquad
\beta_2=\frac{1}{pq}-3.
$$

The excess kurtosis is $$\beta_2-3=1/(pq)-6$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Since $$X$$ is either $$0$$ or $$1$$, every positive integer power equals $$X$$. Hence $$\mathbb E[X^k]=\mathbb E[X]=p$$ and $$\operatorname{Var}(X)=p-p^2=pq$$.
2. The centered variable $$X-p$$ equals $$-p$$ with probability $$q$$ and $$q$$ with probability $$p$$. Taking the $$k$$th power and averaging gives the central moment formula.
3. At $$k=3$$ and $$k=4$$, factor the central moments.

   $$
   \begin{aligned}
   \mathbb E[(X-p)^3]&=pq(q^2-p^2)=pq(1-2p),\\
   \mathbb E[(X-p)^4]&=pq(p^3+q^3)=pq(1-3pq).
   \end{aligned}
   $$

   Dividing by $$(pq)^{3/2}$$ and $$(pq)^2$$ gives the two standardized moments.

</details>

The variance satisfies $$pq=\tfrac14-(p-\tfrac12)^2$$. It is largest at $$p=1/2$$ and vanishes at $$p=0,1$$. Standardized moments are defined only when the variance is positive.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Generating functions of a Bernoulli variable)</p>

The probability generating function, moment generating function, and characteristic function are

$$
G_X(z)=q+pz,\qquad
M_X(t)=q+pe^t,\qquad
\varphi_X(t)=q+pe^{it}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For the PGF, average $$z^0=1$$ and $$z^1=z$$ with weights $$q$$ and $$p$$. The same two-point average for $$e^{tX}$$ and $$e^{itX}$$ gives the other transforms. The coefficient of $$z$$ recovers the mass at $$1$$, while $$M_X'(0)=M_X''(0)=p$$ recovers the first two raw moments.

</details>

See [Expectation]({{ '/writing/probability/expectation/#generating-functions' | relative_url }}) for the general rules connecting these transforms to probabilities and moments.

## Independent Bernoulli trials

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Bernoulli trials)</p>

A sequence of **Bernoulli trials with parameter $$p$$** consists of mutually independent random variables $$X_1,X_2,\ldots$$, each with law $$\operatorname{Bernoulli}(p)$$. The same success probability applies at every trial.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Probability of an ordered trial sequence)</p>

If $$0<p<1$$ and $$x_1,\ldots,x_n\in\{0,1\}$$, let $$s=\sum_{j=1}^n x_j$$. Then

$$
\mathbb P(X_1=x_1,\ldots,X_n=x_n)=p^s q^{n-s}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Independence gives $$\prod_{j=1}^n\mathbb P(X_j=x_j)$$. Exactly $$s$$ factors are $$p$$ and exactly $$n-s$$ are $$q$$. For $$p=0$$ or $$p=1$$, only the constant sequence of the corresponding outcome has positive probability, and its probability is one.

</details>

**Example.** Suppose a machine produces a defective item with probability $$p=0.1$$ on each independent run. In three runs, the specific sequence defective, acceptable, defective has probability $$0.1^2(0.9)=0.009$$. The other sequences with exactly two defects have the same probability, since their numbers of successes and failures are the same.

Independence is a separate modeling assumption. If a box contains $$K$$ marked objects out of $$M$$ and draws are uniform with replacement, the indicators of marked draws are IID Bernoulli with $$p=K/M$$. Under sampling without replacement with $$0<K<M$$,

$$
\mathbb P(X_2=1)=\frac KM,\qquad
\mathbb P(X_2=1\mid X_1=1)=\frac{K-1}{M-1}.
$$

The two probabilities differ, so the draws have Bernoulli marginals with the same parameter but are dependent. See [Independence]({{ '/writing/probability/independence/' | relative_url }}).

### Simulation and coupling

Let $$U_1,U_2,\ldots$$ be independent standard uniform variables and set $$X_j(p)=\mathbf 1_{\{U_j\le p\}}$$. Then $$\mathbb P(X_j(p)=1)=p$$, and the indicators are independent because each is a function of a separate $$U_j$$. This gives a direct simulation method using [Uniform Distribution]({{ '/writing/statistics/uniform-distribution/' | relative_url }}).

Using the same uniforms for multiple values of $$p$$ is a **coupling**. If $$p\le r$$, then $$X_j(p)\le X_j(r)$$ for every outcome, since $$\{U_j\le p\}\subseteq\{U_j\le r\}$$. The two indicators differ exactly when $$p<U_j\le r$$, an event of probability $$r-p$$.

## Success counts, waiting times, and sample proportions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Counting successes gives a binomial law)</p>

For $$n$$ independent Bernoulli trials with common parameter $$0<p<1$$, let $$S_n=\sum_{j=1}^n X_j$$. Then $$S_n\sim\operatorname{Bin}(n,p)$$, with

$$
\mathbb P(S_n=k)=\binom nk p^kq^{n-k},\qquad k=0,\ldots,n.
$$

Also, $$\mathbb E[S_n]=np$$ and $$\operatorname{Var}(S_n)=npq$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Choose the $$k$$ successful positions among the $$n$$ trials. Each choice specifies a different ordered sequence with probability $$p^k q^{n-k}$$. Summing those $$\binom nk$$ disjoint probabilities gives the PMF. The mean follows from linearity, and the variance adds across the independent trials. The same reasoning with PGFs gives $$G_{S_n}(z)=(q+pz)^n$$, whose coefficient of $$z^k$$ is the displayed probability.

</details>

In the machine example, the probability of exactly two defects in three runs is $$\binom32(0.009)=0.027$$. For a Galton board modeled by independent left and right moves, the same count gives the final horizontal position. Different paths can reach that position because only the number of right moves determines the endpoint.

If $$0<p<1$$ and $$T=\min\{j\ge1:X_j=1\}$$ is the first successful trial, then $$\mathbb P(T=k)=q^{k-1}p$$ for $$k\ge1$$. The first $$k-1$$ trials must fail and the $$k$$th must succeed. This is the geometric distribution on the positive integers. Since $$\mathbb P(T>k)=q^k$$, the tail-sum formula gives $$\mathbb E[T]=\sum_{k\ge0}q^k=1/p$$.

The sample proportion $$\widehat p_n=S_n/n$$ has mean $$p$$ and variance $$pq/n$$. The [Law of Large Numbers]({{ '/writing/probability/law-of-large-numbers/' | relative_url }}) gives $$\widehat p_n\to p$$ almost surely. For $$0<p<1$$, the [Central Limit Theorem]({{ '/writing/probability/central-limit-theorem/' | relative_url }}) describes its fluctuations.

$$
\frac{\sqrt n(\widehat p_n-p)}{\sqrt{pq}}
\xrightarrow{d}\mathcal N(0,1).
$$

## Reliability of independent components

Suppose each of $$n$$ independent components works with probability $$p$$. In a **series system**, every component must work, so the system works with probability $$p^n$$. In a **parallel system**, at least one component must work, so the probability of success is $$1-q^n$$. The complement is the event that every component fails.

For two components with $$p=0.9$$, the series system works with probability $$0.81$$ and the parallel system works with probability $$0.99$$. These values depend on independence of the two component states.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
