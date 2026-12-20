---
title: Negative Binomial Distribution
slug: negative-binomial-distribution
topics: [statistics]
order: 26
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Suppose a laboratory runs independent trials, each with the same probability of producing a usable result. With a fixed budget of $$n$$ trials, the [binomial distribution]({{ '/writing/statistics/binomial-distribution/' | relative_url }}) gives the number of usable results. With a target of $$r$$ usable results, the negative binomial distribution describes how many trials the laboratory needs or how many failures it sees before reaching the target. When the target is one success, these counts reduce to the two versions of the [geometric distribution]({{ '/writing/statistics/geometric-distribution/' | relative_url }}).

## Trial count and failure count

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Waiting for the rth success)</p>

Let $$X_1,X_2,\ldots$$ be IID [Bernoulli]({{ '/writing/statistics/bernoulli-distribution/' | relative_url }}) variables with success probability $$p\in(0,1]$$ and write $$q=1-p$$. For $$n\ge1$$, set $$S_n=\sum_{j=1}^n X_j$$ and let $$S_0=0$$. For an integer $$r\ge1$$, define

$$
T_r=\inf\{n\ge1:S_n=r\},\qquad W_r=T_r-r,
$$

with $$\inf\varnothing=\infty$$. The **trial count** $$T_r$$ includes the trial that produces the $$r$$th success. The **failure count** $$W_r$$ counts the failures before that success. Their possible finite values start at $$r$$ and $$0$$, respectively. We use $$\operatorname{NB}(r,p)$$ for the law of the failure count throughout.

</div>

When $$p=1$$, every trial succeeds almost surely, so $$T_r=r$$ and $$W_r=0$$. When $$p=0$$, the target is never reached, so there is no law on the finite counts. Unless stated otherwise, the results below use $$0<p<1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Probability mass functions)</p>

The stopping time $$T_r$$ is finite almost surely. Its mass function and that of $$W_r$$ are

$$
\begin{aligned}
\mathbb P(T_r=n)&=\binom{n-1}{r-1}p^r q^{n-r}, && n=r,r+1,\ldots,\\
\mathbb P(W_r=w)&=\binom{w+r-1}{w}p^r q^w, && w=0,1,\ldots.
\end{aligned}
$$

Each mass function is zero outside its indicated set.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

By the [strong law of large numbers]({{ '/writing/probability/law-of-large-numbers/' | relative_url }}), $$S_n/n\to p>0$$ almost surely. On this event, $$S_n\to\infty$$. Since $$S_0=0$$ and each increment is zero or one, the count must reach every positive integer along the way. Thus $$T_r<\infty$$ almost surely, and reaching $$r$$ takes at least $$r$$ trials.

For $$n\ge r$$, the event $$\{T_r=n\}$$ is exactly $$\{S_{n-1}=r-1\}\cap\{X_n=1\}$$. The first event depends only on the first $$n-1$$ trials, so it is independent of $$X_n$$. Because $$S_{n-1}\sim\operatorname{Bin}(n-1,p)$$, we get

$$
\begin{aligned}
\mathbb P(T_r=n)
&=\mathbb P(S_{n-1}=r-1)\mathbb P(X_n=1)\\
&=\binom{n-1}{r-1}p^{r-1}q^{(n-1)-(r-1)}p\\
&=\binom{n-1}{r-1}p^r q^{n-r}.
\end{aligned}
$$

When $$n=r=1$$, the first factor is $$\mathbb P(S_0=0)=1$$, so the same formula applies. Substituting $$n=w+r$$ gives the mass of $$W_r$$, using $$\binom{w+r-1}{r-1}=\binom{w+r-1}{w}$$.

</details>

## Cumulative probabilities and the binomial relationship

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Success counts and hitting times)</p>

For integers $$n\ge0$$ and $$r\ge1$$,

$$
\{T_r\le n\}=\{S_n\ge r\},\qquad
\{T_r>n\}=\{S_n<r\}.
$$

For real $$x\ge r$$, put $$m=\lfloor x\rfloor$$. The CDF and the survival probability are

$$
\begin{aligned}
F_{T_r}(x)&=\sum_{j=r}^{m}\binom mj p^j q^{m-j},\\
\mathbb P(T_r>x)&=\sum_{j=0}^{r-1}\binom mj p^j q^{m-j}.
\end{aligned}
$$

For $$x<r$$, the CDF is zero. The shift gives $$F_{W_r}(x)=F_{T_r}(x+r)$$. At each integer $$n\ge r$$,

$$
n\,\mathbb P(T_r=n)=r\,\mathbb P(S_n=r).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

If $$T_r\le n$$, then $$S_n\ge S_{T_r}=r$$ since the success count is nondecreasing. Conversely, if $$S_n\ge r$$, the count must have reached $$r$$ by trial $$n$$ because it starts at zero and increases by at most one per trial. Taking complements gives the second event identity. Since $$T_r$$ is integer-valued, $$\{T_r\le x\}=\{T_r\le m\}$$. The two sums follow by evaluating the appropriate tails of the binomial law of $$S_m$$. The identity for $$W_r$$ follows from $$W_r=T_r-r$$.

For the point probabilities, use $$\binom{n-1}{r-1}=\frac{r}{n}\binom nr$$. Substituting this identity into the mass function gives $$n\,\mathbb P(T_r=n)=r\binom nr p^rq^{n-r}$$, and the factor after $$r$$ is the mass of $$S_n$$ at $$r$$.

</details>

**Example.** Suppose each laboratory trial produces a usable result with probability $$1/2$$, and the laboratory needs three usable results. Finishing on trial five requires two successes in the first four trials and a success on trial five, which has probability $$\binom42(1/2)^5=3/16$$. Finishing by trial five requires three or more successes among the first five trials, which has probability $$[\binom53+\binom54+\binom55]/2^5=1/2$$.

## Independent geometric waiting times

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Gaps between consecutive successes)</p>

Set $$T_0=0$$ and $$D_j=T_j-T_{j-1}$$ for $$j\ge1$$. The gaps $$D_1,D_2,\ldots$$ are IID geometric trial counts with parameter $$p$$. In particular,

$$
T_r=\sum_{j=1}^r D_j,\qquad W_r=\sum_{j=1}^r(D_j-1).
$$

For integers $$0\le a<b$$, $$T_b-T_a$$ has the law of $$T_{b-a}$$. Increments over disjoint blocks of success indices are independent.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$k\ge1$$ and positive integers $$d_1,\ldots,d_k$$. Put $$n_0=0$$ and $$n_j=d_1+\cdots+d_j$$. The event $$\{D_1=d_1,\ldots,D_k=d_k\}$$ specifies a success at each trial $$n_j$$ and a failure at each trial strictly between $$n_{j-1}$$ and $$n_j$$. The specified ranges are disjoint and, once the $$d_j$$ are fixed, all the trial indices are deterministic. Independence of the Bernoulli trials gives

$$
\mathbb P(D_1=d_1,\ldots,D_k=d_k)
=\prod_{j=1}^k q^{d_j-1}p.
$$

For each coordinate, $$\sum_{d=1}^{\infty}q^{d-1}p=1$$. Summing out all other coordinates therefore gives $$\mathbb P(D_j=d)=q^{d-1}p$$. The displayed joint mass factors into these marginal masses, proving independence of every finite collection of gaps. Summing the differences telescopes to $$T_r$$, and subtracting $$r$$ gives the formula for $$W_r$$.

The increment $$T_b-T_a$$ is the sum of $$D_{a+1},\ldots,D_b$$ and therefore has the law of a sum of $$b-a$$ fresh gaps. Increments from disjoint blocks depend on disjoint sets of independent gaps, which gives their independence.

</details>

## Generating functions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (PGFs, MGFs, and characteristic functions)</p>

For integer $$r\ge1$$, the **probability generating functions** are

$$
G_{W_r}(z)=\mathbb E[z^{W_r}]=\left(\frac p{1-qz}\right)^r,
\qquad
G_{T_r}(z)=\mathbb E[z^{T_r}]=z^rG_{W_r}(z),
\qquad \lvert z\rvert<1/q,
$$

where $$z^0=1$$ at $$z=0$$. The **moment generating functions** are finite for $$t<-\log q$$ and satisfy

$$
M_{W_r}(t)=\mathbb E[e^{tW_r}]=\left(\frac p{1-qe^t}\right)^r,
\qquad M_{T_r}(t)=e^{rt}M_{W_r}(t).
$$

Both MGFs equal $$+\infty$$ for $$t\ge-\log q$$. The **characteristic functions** are defined for all real $$t$$ and satisfy

$$
\varphi_{W_r}(t)=\mathbb E[e^{itW_r}]
=\left(\frac p{1-qe^{it}}\right)^r,
\qquad \varphi_{T_r}(t)=e^{irt}\varphi_{W_r}(t).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The geometric failure count $$D_j-1$$ has mass $$pq^w$$ at each $$w\ge0$$. For complex $$z$$ with $$\lvert z\rvert<1/q$$, we have

$$
\mathbb E[z^{D_j-1}]=p\sum_{w=0}^{\infty}(qz)^w=\frac{p}{1-qz},
\qquad
\mathbb E[\lvert z\rvert^{D_j-1}]=\frac{p}{1-q\lvert z\rvert}<\infty.
$$

Since $$W_r=\sum_{j=1}^r(D_j-1)$$, the integrable product $$z^{W_r}=\prod_{j=1}^r z^{D_j-1}$$ has expectation equal to the product of the individual expectations by independence. The shift $$T_r=W_r+r$$ multiplies the PGF by $$z^r$$.

Substituting $$z=e^t$$ into these PGFs gives the MGFs whenever $$qe^t<1$$. When $$qe^t\ge1$$, the series $$p\sum_{w\ge0}(qe^t)^w$$ diverges because its terms do not tend to zero. Since $$t\ge-\log q>0$$ in this case and $$T_r\ge W_r\ge D_1-1$$, both expectations are infinite. For the characteristic functions, $$z=e^{it}$$ lies in the disk of convergence because $$\lvert e^{it}\rvert=1<1/q$$ for all real $$t$$. The same substitution gives the stated formulas.

</details>

At $$p=1$$, the PGFs reduce to $$G_{W_r}(z)=1$$ and $$G_{T_r}(z)=z^r$$. Substituting $$e^t$$ or $$e^{it}$$ gives the transforms of the two constants. See [Expectation]({{ '/writing/probability/expectation/#generating-functions' | relative_url }}) for the general transform identities.

## The failure-count law for a real shape parameter

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Negative binomial distribution)</p>

For any real $$r>0$$ and $$0<p<1$$, the negative binomial law $$\operatorname{NB}(r,p)$$ on $$\{0,1,\ldots\}$$ is given by

$$
\mathbb P(W=w)=\frac{r^{\overline w}}{w!}\,p^r q^w,\qquad
r^{\overline w}=r(r+1)\cdots(r+w-1),\quad r^{\overline 0}=1.
$$

The parameter $$r$$ is the **shape parameter**. For positive integer $$r$$, $$r^{\overline w}/w!=\binom{w+r-1}{w}$$, giving the failure count before the $$r$$th success. The endpoint $$p=1$$ denotes the point mass at zero for any $$r>0$$.

</div>

Every coefficient $$r^{\overline w}/w!$$ is positive. The generalized binomial series gives

$$
\sum_{w=0}^{\infty}\frac{r^{\overline w}}{w!}s^w=(1-s)^{-r},
\qquad \lvert s\rvert<1.
$$

With $$s=q$$, the total mass is $$p^r(1-q)^{-r}=1$$. With $$s=qz$$, the same series gives $$G_W(z)=p^r(1-qz)^{-r}$$ for $$\lvert z\rvert<1/q$$. For noninteger $$r$$ and complex $$z$$, the power is understood through this series about zero. The stopping interpretation uses integer $$r$$, while this formula defines a count distribution for every positive real shape. For fixed $$r$$, it also displays the power-series family with parameter $$q$$ and normalizing function $$(1-q)^{-r}$$.

### Factorial moments, mean, and variance

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments of the negative binomial law)</p>

For $$W\sim\operatorname{NB}(r,p)$$ with $$r>0$$, let $$(W)_k=W(W-1)\cdots(W-k+1)$$ for integers $$k\ge1$$. Then

$$
\mathbb E[(W)_k]=r^{\overline k}\left(\frac qp\right)^k,\qquad
\mathbb E[W]=\frac{rq}{p},\qquad
\operatorname{Var}(W)=\frac{rq}{p^2}.
$$

In the trial-count convention with integer $$r$$,

$$
\mathbb E[T_r]=\frac rp,\qquad \operatorname{Var}(T_r)=\frac{rq}{p^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$0<p<1$$, the PGF power series converges in a disk of radius $$1/q>1$$, so it can be differentiated term by term at $$z=1$$. Differentiating $$z^w$$ exactly $$k$$ times produces $$(w)_k z^{w-k}$$ for $$w\ge k$$, and produces zero for $$w<k$$. Thus $$G_W^{(k)}(1)=\mathbb E[(W)_k]$$. Differentiation of the closed form gives

$$
G_W^{(k)}(z)=p^r r^{\overline k}q^k(1-qz)^{-r-k}.
$$

At $$z=1$$, the denominator contributes $$p^{r+k}$$, giving the stated factorial moment. At orders one and two, this yields $$\mathbb E[W]=rq/p$$ and $$\mathbb E[W(W-1)]=r(r+1)q^2/p^2$$. From $$W^2=W(W-1)+W$$,

$$
\begin{aligned}
\operatorname{Var}(W)
&=\frac{r(r+1)q^2}{p^2}+\frac{rq}{p}-\frac{r^2q^2}{p^2}\\
&=\frac{rq^2}{p^2}+\frac{rq}{p}
=\frac{rq}{p^2}.
\end{aligned}
$$

Adding $$r$$ to $$W_r$$ increases the mean by $$r$$ and leaves the variance unchanged, giving the trial-count formulas. At $$p=1$$, both formulas follow directly from the constant counts.

</details>

For $$0<p<1$$, $$\operatorname{Var}(W)=\mathbb E[W]/p>\mathbb E[W]$$. If we parameterize by the mean $$\mu=rq/p$$ and the shape $$r$$, then $$p=r/(r+\mu)$$ and $$\operatorname{Var}(W)=\mu+\mu^2/r$$.

### Shape and modes

Let $$f(w)=\mathbb P(W=w)$$ for $$0<p<1$$. For $$w\ge1$$, canceling the common factors in consecutive masses gives

$$
\frac{f(w)}{f(w-1)}
=\frac{q(w+r-1)}{w}
=1+\frac{q(r-1)-pw}{w}.
$$

For $$r\le1$$, this ratio is strictly below one, so the unique mode is zero. For $$r>1$$, put $$a=(r-1)q/p$$. The masses increase at steps with $$w<a$$ and decrease at steps with $$w>a$$. Equality occurs only when $$w=a$$ is a positive integer. Thus the unique mode is $$\lfloor a\rfloor$$ for noninteger $$a$$, and the two modes are $$a-1,a$$ for positive integer $$a$$. For integer $$r$$, shifting each mode of $$W_r$$ by $$r$$ gives the corresponding mode of $$T_r$$.

## Convolution and infinite divisibility

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Adding independent negative binomial counts)</p>

If $$U\sim\operatorname{NB}(a,p)$$ and $$V\sim\operatorname{NB}(b,p)$$ are independent with the same $$p$$ and $$a,b>0$$, then $$U+V\sim\operatorname{NB}(a+b,p)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For real $$0<z<1$$, the two PGFs have positive bases, and independence gives

$$
G_{U+V}(z)
=G_U(z)G_V(z)
=\left(\frac p{1-qz}\right)^a\left(\frac p{1-qz}\right)^b
=\left(\frac p{1-qz}\right)^{a+b}.
$$

Both PGFs have convergent power series about zero. Since the two functions agree for all $$0<z<1$$, the coefficients agree, and each coefficient is the probability at the corresponding nonnegative integer. This identifies the law of the sum. When $$p=1$$, all counts are zero almost surely and the same conclusion holds.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Corollary</span> (Infinite divisibility)</p>

For every integer $$m\ge1$$, a variable with law $$\operatorname{NB}(r,p)$$ has the same law as the sum of $$m$$ IID variables with law $$\operatorname{NB}(r/m,p)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Choose $$m$$ independent variables, each with shape $$r/m$$ and success parameter $$p$$. Repeated application of the convolution theorem adds the shapes, so the sum has shape $$m(r/m)=r$$ and the same $$p$$.

</details>

<!-- ## Normal approximation

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Normal limit for a growing success target)</p>

Fix $$0<p<1$$. As the integer $$r\to\infty$$,

$$
\frac{pT_r-r}{\sqrt{rq}}
=\frac{pW_r-rq}{\sqrt{rq}}
\xrightarrow{d}\mathcal N(0,1).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The gap representation gives $$T_r=\sum_{j=1}^r D_j$$ with IID geometric $$D_j$$. Each gap has mean $$1/p$$ and variance $$q/p^2$$, which is finite and positive. The [central limit theorem]({{ '/writing/probability/central-limit-theorem/' | relative_url }}) gives

$$
\frac{T_r-r/p}{\sqrt{rq}/p}\xrightarrow{d}\mathcal N(0,1).
$$

Multiplying numerator and denominator by $$p$$ gives the expression for $$T_r$$. Substituting $$T_r=W_r+r$$ yields $$pT_r-r=pW_r+pr-r=pW_r-rq$$, so the two standardized variables are equal.

</details>

To approximate $$\mathbb P(T_r\le n)$$ at an integer $$n$$, include the continuity correction. The normal approximation uses the threshold $$n+\tfrac12$$ so that the interval representing the mass at $$n$$ is included. With $$\Phi$$ denoting the standard normal CDF,

$$
\mathbb P(T_r\le n)\approx
\Phi\left(\frac{n+\tfrac12-r/p}{\sqrt{rq}/p}\right).
$$ -->

## Success positions given the total count

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditional law of a success position)</p>

Suppose $$0<p<1$$, $$1\le k\le n$$, and $$1\le j\le k$$. Given $$S_n=k$$, the ordered success positions $$(T_1,\ldots,T_k)$$ are uniformly distributed over the $$\binom nk$$ increasing $$k$$-tuples from $$\{1,\ldots,n\}$$. In particular, for $$j\le m\le n-k+j$$,

$$
\mathbb P(T_j=m\mid S_n=k)
=\frac{\binom{m-1}{j-1}\binom{n-m}{k-j}}{\binom nk}.
$$

The conditional mass is zero outside this range.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix an increasing tuple of $$k$$ success positions among the first $$n$$ trials. The event that these positions succeed and all other positions fail has probability $$p^kq^{n-k}$$ by independence. It is a subset of $$\{S_n=k\}$$, whose probability is $$\binom nk p^kq^{n-k}$$. Dividing gives the same conditional probability $$1/\binom nk$$ for every tuple.

To count the tuples with $$T_j=m$$, choose $$j-1$$ success positions from the $$m-1$$ earlier trials and $$k-j$$ from the $$n-m$$ later trials. Their product counts all such tuples, since trial $$m$$ itself is fixed as a success. There are enough trials on both sides exactly when $$m-1\ge j-1$$ and $$n-m\ge k-j$$. These inequalities give the stated range, and dividing the tuple count by $$\binom nk$$ gives the conditional mass.

</details>

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
