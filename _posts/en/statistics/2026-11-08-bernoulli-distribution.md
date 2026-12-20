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

The CDF is zero below $$0$$. For $$0\le t<1$$, the event $$\{X\le t\}$$ contains only the mass at $$0$$, so its probability is $$q$$. For $$t\ge1$$ it contains both masses, whose sum is one.

$$
F_X(t)=
\begin{cases}
0,&t<0,\\
q,&0\le t<1,\\
1,&t\ge1.
\end{cases}
$$

For any real-valued function $$g$$ on $$\{0,1\}$$, we can write $$g(X)=g(0)\mathbf 1_{\{X=0\}}+g(1)\mathbf 1_{\{X=1\}}$$ almost surely. Taking expectations gives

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

For each integer $$k\ge1$$, the two-point expectation gives $$\mathbb E[X^k]=q\cdot 0^k+p\cdot 1^k=p$$. In particular, $$\mathbb E[X]=\mathbb E[X^2]=p$$, so $$\operatorname{Var}(X)=p-p^2=pq$$.

The centered variable takes the value $$-p$$ on $$\{X=0\}$$ and the value $$1-p=q$$ on $$\{X=1\}$$. Applying the two-point expectation to $$g(x)=(x-p)^k$$ gives $$\mathbb E[(X-p)^k]=q(-p)^k+pq^k$$. At orders three and four, this yields

$$
\begin{aligned}
\mathbb E[(X-p)^3]&=-qp^3+pq^3=pq(q-p)(q+p)=pq(1-2p),\\
\mathbb E[(X-p)^4]&=qp^4+pq^4=pq\bigl((p+q)^3-3pq(p+q)\bigr)=pq(1-3pq).
\end{aligned}
$$

For $$0<p<1$$, the standard deviation is $$\sqrt{pq}>0$$. The skewness is the expectation of the cube of $$(X-p)/\sqrt{pq}$$, and the kurtosis is the expectation of its fourth power. Dividing the centered moments by $$(pq)^{3/2}$$ and $$(pq)^2$$ gives $$(1-2p)/\sqrt{pq}$$ and $$1/(pq)-3$$, respectively. Subtracting three from the latter gives the excess kurtosis.

</details>

The variance satisfies $$pq=\tfrac14-(p-\tfrac12)^2$$. It is largest at $$p=1/2$$ and vanishes at $$p=0,1$$. Standardized moments are defined only when the variance is positive.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Generating functions of a Bernoulli variable)</p>

Let $$X\sim\operatorname{Bernoulli}(p)$$ with $$p\in[0,1]$$ and $$q=1-p$$. Its **probability generating function (PGF)** is

$$
G_X(z):=\mathbb E[z^X]=q+pz,\qquad z\in\mathbb C,
$$

where $$z^0=1$$ also at $$z=0$$. In particular, $$G_X(0)=\mathbb P(X=0)=q$$ and $$G_X'(0)=\mathbb P(X=1)=p$$.

Its **moment generating function (MGF)** is finite for every real argument and satisfies

$$
M_X(t):=\mathbb E[e^{tX}]=q+pe^t,\qquad t\in\mathbb R.
$$

For every integer $$k\ge1$$, its $$k$$th derivative at zero gives the raw moment $$M_X^{(k)}(0)=\mathbb E[X^k]=p$$.

Its **characteristic function** is

$$
\varphi_X(t):=\mathbb E[e^{itX}]
=q+pe^{it}=q+p\cos t+i\,p\sin t,\qquad t\in\mathbb R.
$$

For real $$t$$, these transforms are related by $$M_X(t)=G_X(e^t)$$ and $$\varphi_X(t)=G_X(e^{it})$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The law of $$X$$ assigns mass $$q$$ to $$0$$ and mass $$p$$ to $$1$$. For any function $$h\colon\{0,1\}\to\mathbb C$$, its expectation is $$\mathbb E[h(X)]=q\,h(0)+p\,h(1)$$. This also holds for complex-valued $$h$$ by taking the expectations of the real and imaginary parts. Only two terms enter the sum, including when one of the two masses is zero.

For the PGF, fix $$z\in\mathbb C$$. The function $$h(x)=z^x$$ has values $$h(0)=1$$ and $$h(1)=z$$. Thus

$$
G_X(z)
=\sum_{x\in\{0,1\}}z^x\mathbb P(X=x)
=qz^0+pz^1
=q+pz.
$$

Because the series terminates after degree one, this formula holds for all complex $$z$$, including those with $$\lvert z\rvert>1$$. At $$z=0$$ the linear term vanishes, so $$G_X(0)=q$$. Differentiating the polynomial gives $$G_X'(z)=p$$, which recovers the mass at one when evaluated at zero.

For the MGF, fix $$t\in\mathbb R$$. On $$\{X=0\}$$ the exponential equals $$1$$, while on $$\{X=1\}$$ it equals $$e^t$$. Hence

$$
M_X(t)
=\sum_{x\in\{0,1\}}e^{tx}\mathbb P(X=x)
=qe^{0t}+pe^{1t}
=q+pe^t.
$$

Both terms are finite for each real $$t$$. We can differentiate the finite sum term by term. For each integer $$k\ge1$$,

$$
M_X^{(k)}(t)
=\sum_{x\in\{0,1\}}x^k e^{tx}\mathbb P(X=x)
=\mathbb E[X^k e^{tX}]
=pe^t.
$$

The summand at $$x=0$$ vanishes because $$k\ge1$$. At $$t=0$$, the exponential factor equals one, so $$M_X^{(k)}(0)=\mathbb E[X^k]=p$$.

For the characteristic function, $$t\in\mathbb R$$ implies $$\lvert e^{itX}\rvert=1$$, so the complex expectation is defined. The values at $$X=0$$ and $$X=1$$ are $$1$$ and $$e^{it}$$, respectively. Summing over the two masses and using Euler's formula gives

$$
\varphi_X(t)
=\sum_{x\in\{0,1\}}e^{itx}\mathbb P(X=x)
=qe^0+pe^{it}
=q+p\cos t+i\,p\sin t.
$$

Finally, substituting $$z=e^t$$ and $$z=e^{it}$$ into the polynomial $$G_X(z)=q+pz$$ gives $$M_X(t)$$ and $$\varphi_X(t)$$, respectively.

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

The event for the ordered sequence is $$\bigcap_{j=1}^n\{X_j=x_j\}$$. Each coordinate event depends on just one variable, so mutual independence gives its probability as $$\prod_{j=1}^n\mathbb P(X_j=x_j)$$. The indices at which $$x_j=1$$ contribute $$s$$ factors equal to $$p$$, and the remaining indices contribute $$n-s$$ factors equal to $$q$$. Their product is $$p^s q^{n-s}$$.

If $$p=0$$, each trial equals zero almost surely, so the all-zero sequence has probability one. If $$p=1$$, the same argument gives probability one to the all-one sequence. Any other sequence requires an outcome with probability zero at some coordinate.

</details>

**Example.** Suppose a machine produces a defective item with probability $$p=0.1$$ on each independent run. In three runs, the specific sequence defective, acceptable, defective has probability $$0.1^2(0.9)=0.009$$. The other sequences with exactly two defects have the same probability, since their numbers of successes and failures are the same.

Independence is a separate modeling assumption. If a box contains $$K$$ marked objects out of $$M$$ and draws are uniform with replacement, the indicators of marked draws are IID Bernoulli with $$p=K/M$$. Now suppose the draws are without replacement and $$0<K<M$$. After a marked first draw, $$K-1$$ of the $$M-1$$ remaining objects are marked. After an unmarked first draw, all $$K$$ marked objects remain. Thus $$\mathbb P(X_2=1\mid X_1=1)=(K-1)/(M-1)$$ and $$\mathbb P(X_2=1\mid X_1=0)=K/(M-1)$$. The law of total probability gives

$$
\mathbb P(X_2=1)
=\frac K M\frac{K-1}{M-1}+\frac{M-K}{M}\frac K{M-1}
=\frac{K((K-1)+(M-K))}{M(M-1)}
=\frac K M.
$$

Since $$K<M$$, we have $$(K-1)/(M-1)<K/M$$. The success probability for the second draw changes upon conditioning on a marked first draw, which establishes dependence even though both indicators have the same Bernoulli marginal. See [Independence]({{ '/writing/probability/independence/' | relative_url }}).

### Simulation and coupling

Let $$U_1,U_2,\ldots$$ be independent standard uniform variables and set $$X_j(p)=\mathbf 1_{\{U_j\le p\}}$$. Then $$\mathbb P(X_j(p)=1)=p$$, and the indicators are independent because each is a function of a separate $$U_j$$. This gives a direct simulation method using [Uniform Distribution]({{ '/writing/statistics/uniform-distribution/' | relative_url }}).

Using the same uniforms for multiple values of $$p$$ is a **coupling**. If $$p\le r$$, then $$X_j(p)\le X_j(r)$$ for every outcome, since $$\{U_j\le p\}\subseteq\{U_j\le r\}$$. The two indicators differ exactly when $$p<U_j\le r$$, an event of probability $$r-p$$.

<!-- ## Success counts, waiting times, and sample proportions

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

For each subset $$J\subseteq\{1,\ldots,n\}$$ with $$\lvert J\rvert=k$$, let $$A_J$$ be the event that the trials at positions in $$J$$ succeed and all others fail. The events $$A_J$$ are pairwise disjoint because distinct subsets require different outcomes at some trial. Their union is $$\{S_n=k\}$$ because each outcome with $$k$$ successes determines exactly one set of successful positions. By the ordered-sequence formula, each $$A_J$$ has probability $$p^kq^{n-k}$$. Adding over the $$\binom nk$$ subsets gives the claimed mass at $$k$$. The mass outside $$\{0,\ldots,n\}$$ is zero since each summand is either zero or one almost surely.

By linearity, $$\mathbb E[S_n]=\sum_{j=1}^n\mathbb E[X_j]=np$$. To compute the variance, write $$S_n-np=\sum_{j=1}^n(X_j-p)$$ and expand the square.

$$
\operatorname{Var}(S_n)
=\sum_{j=1}^n\mathbb E[(X_j-p)^2]
+2\sum_{1\le i<j\le n}\mathbb E[(X_i-p)(X_j-p)].
$$

For $$i\ne j$$, independence gives $$\mathbb E[(X_i-p)(X_j-p)]=\mathbb E[X_i-p]\mathbb E[X_j-p]=0$$. Each term of the first sum equals $$pq$$ by the Bernoulli variance formula, giving $$\operatorname{Var}(S_n)=npq$$.

For the PGF, the identity $$z^{S_n}=\prod_{j=1}^n z^{X_j}$$ lets us apply independence once more.

$$
G_{S_n}(z)=\mathbb E\Bigl[\prod_{j=1}^n z^{X_j}\Bigr]
=\prod_{j=1}^n\mathbb E[z^{X_j}]
=(q+pz)^n
=\sum_{k=0}^{n}\binom nk p^kq^{n-k}z^k.
$$

The coefficient of $$z^k$$ agrees with the probability obtained by counting the successful positions.

</details>

In the machine example, the probability of exactly two defects in three runs is $$\binom32(0.009)=0.027$$. For a Galton board modeled by independent left and right moves, the same count gives the final horizontal position. Different paths can reach that position because only the number of right moves determines the endpoint.

For $$0<p<1$$, let $$T=\inf\{j\ge1:X_j=1\}$$ be the first successful trial, with $$T=\infty$$ if there is no success. For every integer $$k\ge1$$, the event $$\{T=k\}$$ is the intersection of $$\{X_j=0\}$$ for $$1\le j<k$$ with $$\{X_k=1\}$$. Independence gives $$\mathbb P(T=k)=q^{k-1}p$$, the mass function of the geometric distribution on the positive integers.

Similarly, $$\{T>k\}$$ means that the first $$k$$ trials fail, so $$\mathbb P(T>k)=q^k$$ for $$k\ge1$$. The formula also holds for $$k=0$$ because $$T\ge1$$. The events $$\{T>k\}$$ decrease to $$\{T=\infty\}$$. By continuity of probability from above, $$\mathbb P(T=\infty)=\lim_{k\to\infty}q^k=0$$. For an outcome with $$T=t<\infty$$, exactly the terms indexed by $$k=0,\ldots,t-1$$ equal one in $$\sum_{k=0}^{\infty}\mathbf 1_{\{T>k\}}$$. This sum equals $$T$$, and monotone convergence justifies taking its expectation term by term.

$$
\mathbb E[T]=\sum_{k=0}^\infty\mathbb P(T>k)
=\sum_{k=0}^\infty q^k
=\frac{1}{1-q}
=\frac1p.
$$

For the sample proportion $$\widehat p_n=S_n/n$$, dividing the mean by $$n$$ gives $$\mathbb E[\widehat p_n]=p$$, and dividing the variance by $$n^2$$ gives $$\operatorname{Var}(\widehat p_n)=pq/n$$. The trials are IID and satisfy $$\mathbb E[\lvert X_1\rvert]=p<\infty$$, so the [Law of Large Numbers]({{ '/writing/probability/law-of-large-numbers/' | relative_url }}) gives $$\widehat p_n\to p$$ almost surely. If $$0<p<1$$, their common variance $$pq$$ is positive and finite. The [Central Limit Theorem]({{ '/writing/probability/central-limit-theorem/' | relative_url }}) then gives

$$
\frac{\sqrt n(\widehat p_n-p)}{\sqrt{pq}}
=\frac{S_n-np}{\sqrt{npq}}
\xrightarrow{d}\mathcal N(0,1).
$$

## Reliability of independent components

Suppose each of $$n$$ independent components works with probability $$p$$. In a **series system**, every component must work, so the system works with probability $$p^n$$. In a **parallel system**, at least one component must work, so the probability of success is $$1-q^n$$. The complement is the event that every component fails.

For two components with $$p=0.9$$, the series system works with probability $$0.81$$ and the parallel system works with probability $$0.99$$. These values depend on independence of the two component states. -->

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
