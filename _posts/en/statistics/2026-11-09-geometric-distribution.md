---
title: Geometric Distribution
slug: geometric-distribution
topics: [statistics]
order: 30
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

The geometric distribution describes the waiting time for the first success in a sequence of independent [Bernoulli trials]({{ '/writing/statistics/bernoulli-distribution/' | relative_url }}). For example, it can model the number of attempts needed to establish a connection when each attempt succeeds independently with the same probability. We use $$p$$ for the success probability and $$q=1-p$$.

## Two conventions for counting the wait

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Geometric distribution)</p>

Let $$X_1,X_2,\ldots$$ be IID $$\operatorname{Bernoulli}(p)$$ variables with $$0<p\le1$$. Define

$$
T=\min\{j\ge1:X_j=1\},\qquad W=T-1.
$$

The variable $$T$$ counts **trials up to and including the first success**. It takes values in $$\{1,2,\ldots\}$$, and we write $$T\sim\operatorname{Geom}(p)$$ in this convention. The variable $$W$$ counts **failures before the first success** and takes values in $$\{0,1,2,\ldots\}$$. Some texts use the name geometric distribution for $$W$$.

</div>

If the first success occurs on trial 4, then $$T=4$$ and $$W=3$$. At $$p=1$$, these variables are constant at 1 and 0, respectively. At $$p=0$$ no finite first-success time exists, so this case does not define a geometric law on the positive integers.

## Probability mass, survival, and quantiles

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Distribution of the first success time)</p>

For $$0<p<1$$,

$$
\begin{aligned}
\mathbb P(T=k)&=q^{k-1}p, &&k=1,2,\ldots,\\
\mathbb P(T>k)&=q^k, &&k=0,1,2,\ldots,\\
\mathbb P(W=j)&=q^jp, &&j=0,1,2,\ldots.
\end{aligned}
$$

The CDF of $$T$$ is $$F_T(x)=0$$ for $$x<1$$ and $$F_T(x)=1-q^{\lfloor x\rfloor}$$ for $$x\ge1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The event $$\{T=k\}$$ consists of failures on trials 1 through $$k-1$$ and a success on trial $$k$$. Their probabilities multiply by independence. The event $$\{T>k\}$$ consists of failures on all of the first $$k$$ trials, with probability $$q^k$$. Since $$q^k\to0$$, the first success occurs almost surely. The mass function sums to one by the geometric series, and $$W=T-1$$ shifts the masses by one place. Taking the complement of $$\{T>\lfloor x\rfloor\}$$ gives the CDF for $$x\ge1$$.

</details>

The adjacent mass ratio is $$\mathbb P(T=k+1)/\mathbb P(T=k)=q<1$$, so the unique mode is $$1$$. For integers $$1\le a\le b$$,

$$
\mathbb P(a\le T\le b)=q^{a-1}-q^b.
$$

For $$0<u<1$$, the quantile $$Q_T(u)$$ is the smallest positive integer $$k$$ satisfying $$F_T(k)\ge u$$. Solving $$q^k\le1-u$$ yields

$$
Q_T(u)=\left\lceil\frac{\log(1-u)}{\log q}\right\rceil,\qquad
Q_W(u)=Q_T(u)-1.
$$

The inequality reverses when divided by $$\log q<0$$. The quantile at $$u=1$$ is infinite for $$0<p<1$$, since every finite trial count leaves a positive probability of still waiting.

**Example.** If each attempt succeeds with probability $$0.2$$, then the probability of success on attempt 4 for the first time is $$0.8^3(0.2)=0.1024$$. The probability of success by attempt 4 is $$1-0.8^4=0.5904$$. To make the probability of success at least $$0.95$$, we need $$\lceil\log(0.05)/\log(0.8)\rceil=14$$ attempts.

## Memorylessness and the discrete hazard

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Memorylessness characterizes the geometric law)</p>

If $$T\sim\operatorname{Geom}(p)$$ with $$0<p<1$$, then for all integers $$m,n\ge0$$,

$$
\mathbb P(T>m+n\mid T>m)=\mathbb P(T>n).
$$

Conversely, if an almost surely finite positive integer-valued variable satisfies this property whenever the conditioning event has positive probability, then it has a geometric law for some $$0<p\le1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For the geometric law, divide $$q^{m+n}$$ by $$q^m$$. For the converse, set $$G(k)=\mathbb P(T>k)$$ and $$q=G(1)$$. If $$q=0$$, then $$T=1$$ almost surely. Otherwise $$G(0)=1$$, and whenever $$G(k)>0$$ the condition with $$m=k$$ and $$n=1$$ gives $$G(k+1)=G(k)q$$. Induction gives $$G(k)=q^k>0$$ for all $$k$$. Because $$T$$ is finite almost surely, $$G(k)\to0$$, so $$q<1$$. Subtracting adjacent survival probabilities gives $$\mathbb P(T=k)=q^{k-1}(1-q)$$.

</details>

Given $$T>m$$, the remaining number of trials $$T-m$$ has the original law of $$T$$. In particular, after six failures with $$p=0.2$$, the probability of succeeding in the next four trials is still $$1-0.8^4=0.5904$$.

The **discrete hazard** at trial $$k$$ is the probability of success on that trial conditional on reaching it:

$$
h(k)=\mathbb P(T=k\mid T\ge k)
=\frac{p q^{k-1}}{q^{k-1}}=p.
$$

Conversely, if $$h(k)=p$$ at every trial with positive survival probability, then $$\mathbb P(T>k)=(1-p)\mathbb P(T>k-1)$$. Starting with $$\mathbb P(T>0)=1$$ recovers the geometric survival function. If the independent attempts instead have success probabilities $$p_1,p_2,\ldots$$, the corresponding survival probability is $$\prod_{j=1}^k(1-p_j)$$, and the hazard at trial $$k$$ is $$p_k$$ whenever that trial can be reached.

## Expectations, moments, and generating functions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Means and variances of the two counts)</p>

For $$0<p\le1$$,

$$
\mathbb E[T]=\frac1p,\qquad
\mathbb E[T^2]=\frac{2-p}{p^2},\qquad
\operatorname{Var}(T)=\frac{q}{p^2}.
$$

Since $$W=T-1$$, $$\mathbb E[W]=q/p$$ and $$\operatorname{Var}(W)=q/p^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For a positive integer $$t$$, $$t=\sum_{k=0}^{t-1}1$$ and $$t^2=\sum_{k=0}^{t-1}(2k+1)$$. Taking expectations and using Tonelli gives

$$
\begin{aligned}
\mathbb E[T]
&=\sum_{k=0}^{\infty}\mathbb P(T>k)=\sum_{k=0}^{\infty}q^k
=\frac1p,\\
\mathbb E[T^2]
&=\sum_{k=0}^{\infty}(2k+1)q^k
=\frac{2q}{p^2}+\frac1p
=\frac{2-p}{p^2}.
\end{aligned}
$$

For the second series, differentiate $$\sum_{k\ge0}q^k=(1-q)^{-1}$$ to obtain $$\sum_{k\ge0}kq^k=q/(1-q)^2$$. Subtract $$\mathbb E[T]^2$$ from the second moment to obtain the variance.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Transforms and factorial moments)</p>

For $$0<p<1$$ the PGFs are

$$
G_W(z)=\frac{p}{1-qz},\qquad G_T(z)=\frac{pz}{1-qz},
\qquad \lvert z\rvert<1/q.
$$

Therefore $$M_T(t)=pe^t/(1-qe^t)$$ is finite for $$t<-\log q$$ and infinite for $$t\ge-\log q$$. The characteristic function is $$\varphi_T(t)=pe^{it}/(1-qe^{it})$$ for every real $$t$$. For the failure count, the factorial moment of order $$r\ge1$$ is

$$
\mathbb E[(W)_r]=r!\left(\frac qp\right)^r,
\qquad (W)_r=W(W-1)\cdots(W-r+1).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Summing the geometric series gives $$G_W(z)=p\sum_{j\ge0}(qz)^j=p/(1-qz)$$. The relation $$T=W+1$$ gives $$G_T(z)=zG_W(z)$$. Substituting $$z=e^t$$ and $$z=e^{it}$$ gives the MGF and characteristic function on their stated domains. At $$t\ge-\log q$$, the nonnegative series for $$M_T(t)$$ diverges because its terms fail to tend to zero. Finally, differentiate $$G_W(z)$$ to obtain $$G_W^{(r)}(z)=p\,r!q^r/(1-qz)^{r+1}$$. Evaluating at one gives the factorial moment.

</details>

The first two factorial moments give $$\mathbb E[W]=q/p$$ and $$\mathbb E[W^2]=2(q/p)^2+q/p$$ using $$W^2=(W)_2+W$$. A shift by one multiplies the MGF and characteristic function by $$e^t$$ and $$e^{it}$$, respectively. At $$p=1$$, the transforms of $$T$$ are those of the constant 1 and the transforms of $$W$$ are those of the constant 0. See [Expectation]({{ '/writing/probability/expectation/#generating-functions' | relative_url }}) for the general transform rules.

### Higher moments and shape

For $$0<p<1$$, the skewness and excess kurtosis of either count are

$$
\gamma_1=\frac{1+q}{\sqrt q},
\qquad
\gamma_2=\frac{1+4q+q^2}{q}=6+\frac{p^2}{q}.
$$

Both are positive. The ordinary kurtosis is $$3+\gamma_2=9+p^2/q$$.

<details class="math-proof" markdown="block">
<summary>Derivation from cumulants</summary>

Let $$K_T(t)=\log M_T(t)=\log p+t-\log(1-qe^t)$$ and put $$v=qe^t$$. Because $$dv/dt=v$$, differentiating gives

$$
\begin{aligned}
K_T''(t)&=\frac{v}{(1-v)^2},\\
K_T^{(3)}(t)&=\frac{v(1+v)}{(1-v)^3},\\
K_T^{(4)}(t)&=\frac{v(1+4v+v^2)}{(1-v)^4}.
\end{aligned}
$$

At zero we have $$v=q$$ and $$1-v=p$$. Divide the third cumulant by $$(q/p^2)^{3/2}$$ for skewness and the fourth by $$(q/p^2)^2$$ for excess kurtosis. Shifting a variable changes only the first cumulant, so the two counts have the same standardized shape.

</details>

## Minimums and sums of waiting times

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (First success among independent streams)</p>

Let $$T_1,\ldots,T_m$$ be independent geometric trial counts with parameters $$p_1,\ldots,p_m$$. The first success among the streams, $$T_*=\min_j T_j$$, has a geometric law with parameter

$$
p_*=1-\prod_{j=1}^m(1-p_j).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For an integer $$k\ge1$$, the event $$\{T_*>k\}$$ means every stream is still waiting after $$k$$ rounds. Independence gives

$$
\mathbb P(T_*>k)=\prod_{j=1}^m(1-p_j)^k=(1-p_*)^k.
$$

This survival function determines the geometric law, including the point mass at one if some $$p_j=1$$.

</details>

For example, if two independent channels have per-round success probabilities $$0.2$$ and $$0.3$$, the first successful round across either channel has parameter $$1-(0.8)(0.7)=0.44$$. Its expected trial count is $$1/0.44\approx2.27$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Waiting for the rth success)</p>

Let $$T_r$$ be the trial number of the $$r$$th success in IID Bernoulli trials with $$0<p<1$$, and set $$T_0=0$$. The gaps $$T_j-T_{j-1}$$ are IID geometric trial counts. Consequently,

$$
\mathbb P(T_r=n)=\binom{n-1}{r-1}p^r q^{n-r},
\qquad n=r,r+1,\ldots.
$$

Equivalently, the failure count $$T_r-r$$ has a negative binomial distribution with parameters $$r,p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If the first $$r$$ gaps have specified positive lengths $$d_1,\ldots,d_r$$, the corresponding trial record is fixed. It consists of $$d_j-1$$ failures followed by one success in gap $$j$$. By independence its probability factors as $$\prod_{j=1}^r q^{d_j-1}p$$, which proves the gaps are IID geometric.

For the mass of $$T_r$$, trial $$n$$ must succeed and the first $$n-1$$ trials must contain exactly $$r-1$$ successes. Choose those positions in $$\binom{n-1}{r-1}$$ ways. Each record has $$r$$ successes and $$n-r$$ failures, so it has probability $$p^rq^{n-r}$$.

</details>

The gap representation gives $$\mathbb E[T_r]=r/p$$, $$\operatorname{Var}(T_r)=rq/p^2$$, and $$G_{T_r}(z)=G_T(z)^r$$. If $$S_n$$ counts successes in the first $$n$$ trials, the events $$\{T_r\le n\}$$ and $$\{S_n\ge r\}$$ are equal. Thus a waiting-time probability can also be computed as a tail of a [binomial count]({{ '/writing/statistics/binomial-distribution/' | relative_url }}).

### Unequal success probabilities

For independent failure counts $$W_1,W_2$$ with parameters $$p_1,p_2\in(0,1)$$, write $$q_i=1-p_i$$. Convolution gives

$$
\begin{aligned}
\mathbb P(W_1+W_2=k)
&=p_1p_2\sum_{j=0}^k q_1^j q_2^{k-j}\\
&=
\begin{cases}
p_1p_2\,\dfrac{q_1^{k+1}-q_2^{k+1}}{q_1-q_2},&q_1\ne q_2,\\[6pt]
(k+1)p_1^2q_1^k,&q_1=q_2.
\end{cases}
\end{aligned}
$$

The equal-parameter case is the negative binomial failure count for two successes. The distribution for unequal parameters follows from the finite geometric sum in the first line.

### Thinning a sequence of successes

Suppose each success in a Bernoulli sequence with parameter $$p$$ is independently retained with probability $$a\in(0,1]$$. A trial gives a retained success with probability $$pa$$, and retained-success indicators are independent across trials. Therefore the waiting time for the first retained success is $$\operatorname{Geom}(pa)$$.

The same result follows by writing the wait as $$T_1+\cdots+T_K$$, where the $$T_j$$ are IID geometric gaps with parameter $$p$$ and the independent count $$K\sim\operatorname{Geom}(a)$$ is the number of successes examined before retaining one, including the retained success. Composing the two PGFs gives

$$
G_K(G_T(z))
=\frac{aG_T(z)}{1-(1-a)G_T(z)}
=\frac{apz}{1-(1-ap)z}.
$$

### Compound Poisson representation

For $$0<p<1$$, the series for $$-\log(1-qz)$$ gives

$$
\log G_W(z)=\sum_{j=1}^{\infty}\frac{q^j}{j}(z^j-1),
\qquad 0\le z\le1.
$$

Set $$\lambda=-\log p=\sum_{j\ge1}q^j/j$$. Let $$K\sim\operatorname{Pois}(\lambda)$$ be independent of the IID jumps $$J_i$$ with masses $$\mathbb P(J_i=j)=q^j/(j\lambda)$$ for $$j\ge1$$. Then the PGF of $$\sum_{i=1}^{K}J_i$$ is $$\exp(\lambda(G_J(z)-1))=G_W(z)$$. Thus the failure count has a compound Poisson representation. Splitting the rate into $$m$$ equal parts expresses it as a sum of $$m$$ IID variables for every $$m\ge1$$, which proves infinite divisibility. See [Special Families of Distributions]({{ '/writing/probability/special-families/#infinitely-divisible-distributions' | relative_url }}) for the general definition.

<!-- ## Connections to the uniform and exponential laws

### A unique success has a uniform position

Conditional on exactly one success in the first $$n$$ trials, the position of that success is uniform on $$\{1,\ldots,n\}$$. Indeed, for $$1\le k\le n$$,

$$
\mathbb P(T=k\mid S_n=1)
=\frac{pq^{n-1}}{npq^{n-1}}=\frac1n
$$

whenever $$0<p<1$$. The numerator requires one success at position $$k$$ and failures at all other positions, including after $$k$$. The denominator sums this probability over the $$n$$ possible positions. This is a special case of the conditional law of success positions described in the binomial article.

### Exact simulation and the exponential limit

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Geometric waiting as rounded exponential waiting)</p>

Let $$0<p<1$$ and $$\lambda=-\log(1-p)$$. If $$E\sim\operatorname{Exp}(\lambda)$$, then $$\lceil E\rceil\sim\operatorname{Geom}(p)$$ in the trial-count convention. In addition, if $$T_p\sim\operatorname{Geom}(p)$$, then

$$
pT_p\xrightarrow{d}\operatorname{Exp}(1)\qquad\text{as }p\downarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For any integer $$k\ge0$$, $$\{\lceil E\rceil>k\}=\{E>k\}$$, so $$\mathbb P(\lceil E\rceil>k)=e^{-\lambda k}=q^k$$. For the limit, at any $$x\ge0$$ use the geometric survival function to get

$$
\mathbb P(pT_p>x)
=(1-p)^{\lfloor x/p\rfloor}
=\exp\!\bigl(\lfloor x/p\rfloor\log(1-p)\bigr)
\longrightarrow e^{-x},
$$

since $$p\lfloor x/p\rfloor\to x$$ and $$\log(1-p)/p\to-1$$. These are the survival probabilities of the standard exponential law.

</details>

If $$U\sim\operatorname{Unif}(0,1)$$, inverse-transform sampling gives $$T=\lceil\log(1-U)/\log q\rceil$$. Equivalently, round up an exponential draw with rate $$-\log q$$. When $$p=1$$, simply return $$1$$. See [Uniform Distribution]({{ '/writing/statistics/uniform-distribution/#from-a-uniform-variable-to-other-laws' | relative_url }}) for the inverse-transform method.

For a continuous-time interpretation, divide time into steps of length $$\Delta$$. Take the per-step success probability to be $$p_\Delta=1-e^{-\lambda\Delta}$$. Then $$\Delta T_{p_\Delta}$$ has the law of an exponential wait of rate $$\lambda$$ rounded up to the next grid point. Its rounding error is less than $$\Delta$$, so its distribution approaches the exponential law as the grid becomes finer.

More generally, if $$T_n\sim\operatorname{Geom}(p_n)$$ and $$np_n\to\lambda\in(0,\infty)$$, then $$T_n/n\xrightarrow{d}\operatorname{Exp}(\lambda)$$. Indeed, $$p_nT_n\xrightarrow{d}\operatorname{Exp}(1)$$ and $$T_n/n=(p_nT_n)/(np_n)$$. Dividing the limit by $$\lambda$$ gives an exponential law of rate $$\lambda$$.

## Estimating the success probability

Suppose $$t_1,\ldots,t_m$$ are observed trial counts from independent repetitions that each stop at their first success. The likelihood for $$p$$ is

$$
L(p)=p^m(1-p)^{\sum_{j=1}^m(t_j-1)}.
$$

Write $$s=\sum_{j=1}^m t_j$$. If $$s>m$$, the derivative of the log-likelihood is $$m/p-(s-m)/(1-p)$$, which is positive before $$p=m/s$$ and negative afterward. Thus the maximum likelihood estimate is $$\widehat p=m/s=1/\overline t$$. If every observed count is one, the likelihood increases up to its maximum at $$p=1$$. For example, the trial counts $$4,1,3,2$$ give $$\widehat p=4/10=0.4$$.

## Worked examples

### A cap on the number of attempts

If a process stops after $$c$$ attempts even without a success, then the number of attempts spent is $$\min(T,c)$$. Its expectation follows from the finite tail sum:

$$
\mathbb E[\min(T,c)]
=\sum_{k=0}^{c-1}\mathbb P(T>k)
=\frac{1-q^c}{p}.
$$

At $$p=0.2$$ and $$c=4$$, the expected number of attempts is $$2.952$$, and the chance of hitting the cap without success is $$q^4=0.4096$$. The event of actually using all four attempts also includes success on the fourth attempt, so it has probability $$q^3=0.512$$.

### Taking turns until a success

Suppose $$m$$ people repeat the same trial in fixed order, with independent success probability $$p$$ on each turn, and stop at the first success. Person $$j$$ succeeds first exactly when $$T=j,j+m,j+2m,\ldots$$. Summing those masses gives

$$
\mathbb P(\text{person }j\text{ succeeds first})
=\sum_{\ell=0}^{\infty} p q^{j-1+\ell m}
=\frac{p q^{j-1}}{1-q^m}.
$$

The probabilities sum to one, and for $$0<p<1$$ they decrease with $$j$$. For two people and $$p=1/2$$, the first person succeeds first with probability $$2/3$$ and the second with probability $$1/3$$.

The number $$R$$ of complete rounds before the first success and the winning position $$J$$ are independent. A full round of failures has probability $$q^m$$, so $$\mathbb P(R=\ell)=(q^m)^\ell(1-q^m)$$. The joint probability factors as

$$
\mathbb P(R=\ell,J=j)
=p q^{m\ell+j-1}
=\underbrace{(q^m)^\ell(1-q^m)}_{\mathbb P(R=\ell)}
 \underbrace{\frac{p q^{j-1}}{1-q^m}}_{\mathbb P(J=j)}.
$$

### A finite wait can produce an infinite expected payoff

Consider a mathematical experiment that pays $$2^T$$ when the first success occurs, with $$p=1/2$$. The wait is almost surely finite and has mean 2. However,

$$
\mathbb E[2^T]=\sum_{k\ge1}2^k\mathbb P(T=k)
=\sum_{k\ge1}2^k2^{-k}=\infty.
$$

This is the geometric calculation behind the St. Petersburg example. The payoff grows fast enough to cancel the decay of the probability mass at each trial count. -->

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
