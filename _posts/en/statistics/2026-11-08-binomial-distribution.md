---
title: Binomial Distribution
slug: binomial-distribution
topics: [statistics]
order: 25
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

The binomial distribution counts successes in a fixed number of [Bernoulli trials]({{ '/writing/statistics/bernoulli-distribution/' | relative_url }}). The trials are independent and share a success probability $$p$$. A question about an ordered sequence specifies which trials succeeded. A question about the count combines all sequences with the same number of successes.

Throughout, $$q=1-p$$. We first derive the probability mass function, then use the Bernoulli sum to obtain moments, distributional identities, and approximations.

## Definition and probability mass function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Binomial distribution)</p>

Let $$X_1,\ldots,X_n$$ be independent $$\operatorname{Bernoulli}(p)$$ variables. Their sum $$S_n=\sum_{j=1}^n X_j$$ has the binomial distribution with trial count $$n$$ and success probability $$p$$, written $$S_n\sim\operatorname{Bin}(n,p)$$. The empty sum is $$S_0=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Binomial probability mass function)</p>

For $$n\ge1$$, $$0<p<1$$, and $$k=0,\ldots,n$$,

$$
f_n(k)=\mathbb P(S_n=k)=\binom nk p^kq^{n-k}.
$$

The mass is zero outside $$\{0,1,\ldots,n\}$$. If $$p=0$$ then $$S_n=0$$ almost surely, and if $$p=1$$ then $$S_n=n$$ almost surely.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix a set of $$k$$ successful positions. Independence gives probability $$p^kq^{n-k}$$ for successes at exactly those positions. There are $$\binom nk$$ choices of the positions, and the corresponding outcomes are disjoint. Summing their probabilities yields the formula. By the binomial theorem, $$\sum_{k=0}^n f_n(k)=(p+q)^n=1$$.

</details>

**Example.** If ten independent items each fail inspection with probability $$0.2$$, the number of failures has law $$\operatorname{Bin}(10,0.2)$$. The probability of exactly two failures is $$\binom{10}{2}(0.2)^2(0.8)^8\approx0.302$$. The probability of at least one failure is $$1-(0.8)^{10}\approx0.893$$, obtained by removing the event of zero failures.

For $$0\le x<n$$, the CDF is

$$
F_n(x)=\mathbb P(S_n\le x)=\sum_{k=0}^{\lfloor x\rfloor}\binom nk p^kq^{n-k}.
$$

It is zero for $$x<0$$ and one for $$x\ge n$$. For integers $$0\le a\le b\le n$$, inclusive interval probabilities satisfy $$\mathbb P(a\le S_n\le b)=F_n(b)-F_n(a-1)$$. Similarly, $$\mathbb P(S_n\ge k)=1-F_n(k-1)$$. The quantile of order $$u\in(0,1)$$ is the smallest integer $$k$$ with $$F_n(k)\ge u$$.

<!-- For an integer $$0\le k<n$$, the CDF is also the probability that a $$\operatorname{Beta}(n-k,k+1)$$ variable is at most $$1-p$$. In integral form,

$$
F_n(k)=\frac{n!}{(n-k-1)!\,k!}
\int_0^{1-p}t^{n-k-1}(1-t)^k\,dt.
$$

<details class="math-proof" markdown="block">
<summary>Derivation of the beta identity</summary>

Temporarily regard the finite sum $$F_n(k)$$ as a function of $$p$$. Differentiating its terms and using $$j\binom nj=n\binom{n-1}{j-1}$$ and $$(n-j)\binom nj=n\binom{n-1}{j}$$ gives

$$
\begin{aligned}
\frac{d}{dp}F_n(k)
&=n\sum_{j=1}^k\binom{n-1}{j-1}p^{j-1}(1-p)^{n-j}\\
&\quad-n\sum_{j=0}^k\binom{n-1}{j}p^j(1-p)^{n-1-j}\\
&=-n\binom{n-1}{k}p^k(1-p)^{n-k-1}.
\end{aligned}
$$

The first sum cancels all but the last term of the second. Since $$F_n(k)=0$$ at $$p=1$$ when $$k<n$$, integrate the negative derivative from $$p$$ to $$1$$ and substitute $$t=1-u$$, where $$u$$ is the integration variable. The coefficient $$n\binom{n-1}{k}$$ is the inverse beta normalizing constant.

</details> -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Mode of the binomial law)</p>

For $$n\ge1$$ and $$0<p<1$$, set $$m=(n+1)p$$. If $$m$$ is not an integer, there is a unique mode at $$\lfloor m\rfloor$$. If $$m$$ is an integer, the two modes are $$m-1$$ and $$m$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$1\le k\le n$$, compare adjacent masses:

$$
\frac{f_n(k)}{f_n(k-1)}
=\frac{n-k+1}{k}\frac pq.
$$

This ratio is greater than one exactly when $$(n-k+1)p>kq$$, which simplifies to $$k<(n+1)p$$. It equals one at $$k=(n+1)p$$ and is less than one afterward. Thus the masses rise up to the stated mode or pair of tied modes.

</details>

## Moments and generating functions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Mean, variance, and transforms)</p>

For $$S_n\sim\operatorname{Bin}(n,p)$$,

$$
\mathbb E[S_n]=np,\qquad \operatorname{Var}(S_n)=npq.
$$

The PGF, MGF, and characteristic function are

$$
G_{S_n}(z)=(q+pz)^n,\qquad
M_{S_n}(t)=(q+pe^t)^n,\qquad
\varphi_{S_n}(t)=(q+pe^{it})^n.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The mean is the sum of the Bernoulli means. Independence makes every cross-covariance vanish, so the variance is the sum of the Bernoulli variances. To obtain the PGF, write $$z^{S_n}=\prod_{j=1}^n z^{X_j}$$ and factor the expectation into $$n$$ copies of $$q+pz$$. Substituting $$z=e^t$$ or $$z=e^{it}$$ gives the other two transforms.

</details>

### Factorial moments and distribution shape

Write $$(s)_r=s(s-1)\cdots(s-r+1)$$ for the falling factorial, with $$(s)_0=1$$. Differentiating the PGF $$r$$ times at $$z=1$$ gives

$$
\mathbb E[(S_n)_r]=(n)_r p^r\qquad(0\le r\le n).
$$

For $$r>n$$ both the derivative and the factorial moment are zero. Since $$S_n^2=(S_n)_2+S_n$$, this gives a second derivation of the variance:

$$
\mathbb E[S_n^2]-(\mathbb E[S_n])^2
=n(n-1)p^2+np-n^2p^2=npq.
$$

For $$n\ge1$$ and $$0<p<1$$, the skewness is $$(1-2p)/\sqrt{npq}$$ and the excess kurtosis is $$(1-6pq)/(npq)$$. These shape measures are undefined when the variance is zero.

<details class="math-proof" markdown="block">
<summary>Derivation from the log MGF</summary>

For one trial, set $$K(t)=\log(q+pe^t)$$ and $$v(t)=pe^t/(q+pe^t)$$. Then $$K'=v$$ and $$v'=v(1-v)$$. Differentiating successively gives

$$
\begin{aligned}
K''&=v(1-v),\\
K'''&=v(1-v)(1-2v),\\
K^{(4)}&=v(1-v)\bigl(1-6v(1-v)\bigr).
\end{aligned}
$$

Since $$v(0)=p$$ and the log MGF of $$S_n$$ is $$nK(t)$$, its third and fourth cumulants are $$npq(1-2p)$$ and $$npq(1-6pq)$$. Divide them by $$(npq)^{3/2}$$ and $$(npq)^2$$, respectively, to obtain skewness and excess kurtosis. The fourth cumulant is the fourth central moment minus three times the squared variance, so the excess kurtosis is the ordinary kurtosis minus three.

</details>

### A recursion for raw moments

For integers $$n,r\ge1$$, a second way to compute raw moments is

$$
\mathbb E[S_n^r]=np\,\mathbb E[(1+S_{n-1})^{r-1}].
$$

Indeed, expand one factor of $$S_n$$ as $$\sum_{j=1}^n X_j$$ and use symmetry to get $$\mathbb E[S_n^r]=n\mathbb E[X_n S_n^{r-1}]$$. When $$X_n=0$$, the product vanishes. When $$X_n=1$$, we have $$S_n=1+S_{n-1}$$. Independence of $$X_n$$ and $$S_{n-1}$$ yields the recursion, starting from $$\mathbb E[S_n^0]=1$$ and $$\mathbb E[S_0^r]=0$$ for $$r\ge1$$. For example, setting $$r=3$$ gives the third raw moment from the first two moments of $$S_{n-1}$$:

$$
\begin{aligned}
\mathbb E[S_n^3]
&=np\bigl(1+2\mathbb E[S_{n-1}]+\mathbb E[S_{n-1}^2]\bigr)\\
&=np+3n(n-1)p^2+n(n-1)(n-2)p^3.
\end{aligned}
$$

## Complement, independent sums, and increments

Counting failures gives $$n-S_n\sim\operatorname{Bin}(n,q)$$, because each $$1-X_j$$ is an independent Bernoulli variable with parameter $$q$$. When $$p=1/2$$ this identity gives symmetry about $$n/2$$.

If $$U\sim\operatorname{Bin}(m,p)$$ and $$V\sim\operatorname{Bin}(n,p)$$ are independent, their PGFs multiply to $$(q+pz)^{m+n}$$. This is the PGF of $$\operatorname{Bin}(m+n,p)$$. A common $$p$$ is what lets the factors combine into a single power of the same linear polynomial.

For one infinite Bernoulli sequence, the counts $$S_n$$ form a partial-sum process. For integers $$0\le m<n$$,

$$
S_n-S_m=\sum_{j=m+1}^{n}X_j\sim\operatorname{Bin}(n-m,p).
$$

Counts on disjoint blocks of trials are independent because they depend on disjoint groups of independent indicators. The cumulative counts share trials, and $$\operatorname{Cov}(S_m,S_n)=mpq$$, by writing $$S_n=S_m+(S_n-S_m)$$ and using independence of the two terms.

### Joint probabilities of cumulative counts

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Joint law at several trial counts)</p>

Let $$0=n_0<n_1<\cdots<n_r$$ and $$s_0=0$$. For integers $$s_1,\ldots,s_r$$ with $$0\le s_j-s_{j-1}\le n_j-n_{j-1}$$,

$$
\mathbb P(S_{n_1}=s_1,\ldots,S_{n_r}=s_r)
=p^{s_r}q^{n_r-s_r}
\prod_{j=1}^{r}\binom{n_j-n_{j-1}}{s_j-s_{j-1}}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The event on the left specifies exactly $$s_j-s_{j-1}$$ successes in block $$j$$. Multiply the binomial probabilities for the independent blocks. The exponents of $$p$$ add to $$s_r$$ and the exponents of $$q$$ add to $$n_r-s_r$$.

</details>

For example, the event $$S_3=1,\ S_7=3$$ requires one success among trials 1–3 and two among trials 4–7. Its probability is $$\binom31\binom42p^3q^4$$.

### Conditioning on the total number of successes

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Success positions given the total)</p>

For $$0<p<1$$, conditional on $$S_n=k$$, each choice of $$k$$ success positions among $$n$$ is equally likely. If $$0\le m\le n$$, the conditional count in the first $$m$$ trials is hypergeometric:

$$
\mathbb P(S_m=j\mid S_n=k)
=\frac{\binom m j\binom{n-m}{k-j}}{\binom nk}
=\frac{\binom k j\binom{n-k}{m-j}}{\binom n m}.
$$

The mass is zero for infeasible values of $$j$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Each bit string with $$k$$ ones has unconditional probability $$p^kq^{n-k}$$. Divide this by $$\mathbb P(S_n=k)=\binom nk p^kq^{n-k}$$ to obtain the same conditional mass $$1/\binom nk$$ for each string. To have $$S_m=j$$, choose $$j$$ success positions from the first $$m$$ and the remaining $$k-j$$ from the last $$n-m$$. This gives the first ratio. Expanding the binomial coefficients in factorials gives the second ratio, the usual hypergeometric form.

</details>

For example, if there are exactly three successes in eight trials, the probability that the first four trials contain exactly two of them is $$\binom42\binom41/\binom83=3/7$$. The value of $$p$$ cancels once the total is given.

<!-- ## Sampling without replacement

Suppose a finite population of size $$M$$ contains $$R$$ marked items. A sample of size $$n$$ drawn uniformly with replacement produces a binomial count with $$p=R/M$$. For a sample drawn without replacement, the count $$H$$ has the **hypergeometric** mass function

$$
\mathbb P(H=k)=\frac{\binom Rk\binom{M-R}{n-k}}{\binom Mn},
$$

for integers $$k$$ with $$0\le k\le R$$ and $$0\le n-k\le M-R$$. The numerator chooses the marked and unmarked items, and the denominator counts all size-$$n$$ subsets.

For $$M>1$$, the two models give the same mean $$np$$. In the model without replacement the variance is $$npq(M-n)/(M-1)$$. Indeed, the indicators of two different draws have joint success probability $$R(R-1)/(M(M-1))$$, so their covariance is $$-pq/(M-1)$$. Adding the $$n$$ marginal variance terms and the $$n(n-1)$$ covariance terms gives the result. If $$n$$ is fixed and $$R/M\to p$$ as $$M\to\infty$$, the hypergeometric law converges to $$\operatorname{Bin}(n,p)$$. Each fixed pattern of outcomes then has conditional success and failure factors tending to $$p$$ and $$q$$, since only finitely many draws precede it.

## Sample proportions and approximations

The sample proportion $$\widehat p_n=S_n/n$$ takes values $$0,1/n,\ldots,1$$, with $$\mathbb P(\widehat p_n=k/n)=f_n(k)$$. It has expectation $$p$$ and variance $$pq/n$$. In particular, its exact finite-sample probabilities follow by rewriting events in terms of the count. For example, $$\mathbb P(\widehat p_n\ge u)=\mathbb P(S_n\ge\lceil nu\rceil)$$. The [Law of Large Numbers]({{ '/writing/probability/law-of-large-numbers/' | relative_url }}) gives $$\widehat p_n\to p$$ almost surely.

### Estimating the success probability

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Sufficiency and maximum likelihood)</p>

For an IID Bernoulli sample of size $$n\ge1$$, the count $$S_n$$ is sufficient for $$p$$. If the observed count is $$s$$, the unique maximum likelihood estimate over $$0\le p\le1$$ is $$\widehat p=s/n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. The conditional law of the entire ordered sample given $$S_n=s$$ is uniform over arrangements of the $$s$$ successes, as shown above. It has no dependence on $$p$$, so the count is sufficient. When $$p=0$$ or $$p=1$$, the only possible sample is the corresponding constant string.
2. The likelihood for an ordered record is $$L(p)=p^s(1-p)^{n-s}$$. If only the count is recorded, its likelihood includes the multiplier $$\binom ns$$, which is constant in $$p$$. For $$0<s<n$$, differentiating the log-likelihood gives

   $$
   \ell'(p)=\frac{s}{p}-\frac{n-s}{1-p}=\frac{s-np}{p(1-p)},
   \qquad
   \ell''(p)=-\frac{s}{p^2}-\frac{n-s}{(1-p)^2}<0.
   $$

   The unique maximizer is $$p=s/n$$. With $$s=0$$ the likelihood $$(1-p)^n$$ is maximized at zero, and with $$s=n$$ the likelihood $$p^n$$ is maximized at one.

</details>

Because the estimator is unbiased, its mean squared error is $$pq/n$$ and its root mean squared error is $$\sqrt{pq/n}$$. Chebyshev's inequality gives a finite-sample guarantee for any $$\varepsilon>0$$:

$$
\mathbb P(\lvert\widehat p_n-p\rvert\ge\varepsilon)
\le \frac{pq}{n\varepsilon^2}
\le \frac{1}{4n\varepsilon^2}.
$$

The second bound uses $$pq\le 1/4$$ and holds uniformly in $$p$$. For example, $$n=500$$ makes this bound at most $$0.05$$ for an error of $$0.1$$ or more. See [Expectation]({{ '/writing/probability/expectation/#probability-inequalities' | relative_url }}) for Chebyshev and the exponential Hoeffding bound.

For a fixed success probability and a large trial count, see [Normal approximation to the binomial]({{ '/writing/statistics/normal-distribution/#normal-approximation-to-the-binomial' | relative_url }}) for the continuity correction and a worked example.

### Poisson approximation for rare successes

For rare successes, let $$p=p_n$$ vary with $$n$$ so that $$np_n\to\lambda>0$$. For each fixed integer $$k\ge0$$,

$$
\begin{aligned}
\mathbb P(S_n=k)
&=\frac{(np_n)^k}{k!}
  \left(\prod_{j=0}^{k-1}\left(1-\frac jn\right)\right)
  (1-p_n)^{n-k}\\
&\longrightarrow e^{-\lambda}\frac{\lambda^k}{k!}.
\end{aligned}
$$

The finite product tends to one, and $$(1-p_n)^{n-k}\to e^{-\lambda}$$ since $$p_n\to0$$ and $$n\log(1-p_n)\to-\lambda$$. The limiting masses are those of $$\operatorname{Pois}(\lambda)$$, so the counts converge in distribution to that Poisson law. See [Convergence of Random Variables]({{ '/writing/probability/convergence-of-random-variables/#integer-valued-laws-and-the-poisson-limit' | relative_url }}).

**Worked example.** For a count of rare events with $$n=100$$ and $$p=0.03$$, the exact probability of two events is $$\binom{100}{2}(0.03)^2(0.97)^{98}\approx0.22515$$. Using a Poisson law with mean $$np=3$$ gives $$e^{-3}3^2/2!\approx0.22404$$.

## Applications and worked problems

### De Méré's dice comparison

Compare the probability of rolling at least one six in four rolls of a fair die with the probability of rolling at least one double six in 24 rolls of two fair dice. The success probabilities per trial are $$1/6$$ and $$1/36$$, respectively. Taking complements gives

$$
\begin{aligned}
\mathbb P(\text{at least one six in four rolls})
&=1-(5/6)^4\approx0.51775,\\
\mathbb P(\text{at least one double six in 24 rolls})
&=1-(35/36)^{24}\approx0.49140.
\end{aligned}
$$

Both success counts have expectation $$2/3$$. Their probabilities of at least one success differ because the zero-success probabilities are different. In the second experiment, one additional trial raises the probability to $$1-(35/36)^{25}\approx0.50553$$.

### Reliability of a threshold system

Suppose a system works if at least $$r$$ out of $$n$$ components work. Assume independent component states and let $$p$$ be the common probability that a component works. The system reliability is the binomial upper tail

$$
\sum_{k=r}^n \binom nk p^kq^{n-k}.
$$

This includes series systems at $$r=n$$ and parallel systems at $$r=1$$. For five components with $$p=0.9$$, a system requiring at least three working components has reliability

$$
\binom53(0.9)^3(0.1)^2
+\binom54(0.9)^4(0.1)
+(0.9)^5=0.99144.
$$

### Error probability for a repetition code

Suppose a bit is transmitted five times and decoded by majority vote. If each copy flips independently with probability $$0.1$$, the number of flipped copies has law $$\operatorname{Bin}(5,0.1)$$. The decoded bit is incorrect when at least three copies flip. By the complement identity this error probability is $$1-0.99144=0.00856$$. The calculation models independent flips across copies and uses five transmissions for each original bit.

## Bernstein polynomials

The sample proportion also gives a way to approximate a continuous function by polynomials. Given $$f:[0,1]\to\mathbb R$$, take $$S_n\sim\operatorname{Bin}(n,p)$$ and define

$$
B_n f(p)=\mathbb E_p[f(S_n/n)]
=\sum_{k=0}^n f(k/n)\binom nk p^k(1-p)^{n-k}.
$$

The coefficients $$f(k/n)$$ are fixed function values on a grid. The binomial masses serve as weights and concentrate near $$k/n=p$$ as $$n$$ increases. For $$f(x)=x^2$$, the formula for the variance of the sample proportion gives

$$
B_n f(p)=\mathbb E_p[(S_n/n)^2]=p^2+\frac{p(1-p)}n.
$$

Thus the approximation error is at most $$1/(4n)$$ across the entire interval.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniform convergence of Bernstein polynomials)</p>

If $$f$$ is continuous on $$[0,1]$$, then $$B_n f\to f$$ uniformly on $$[0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Let $$M=\max_{x\in[0,1]}\lvert f(x)\rvert$$. Given $$\varepsilon>0$$, uniform continuity gives a $$\delta>0$$ such that $$\lvert f(x)-f(y)\rvert<\varepsilon/2$$ whenever $$\lvert x-y\rvert<\delta$$. Split the expectation according to whether the sample proportion is within $$\delta$$ of $$p$$:

$$
\begin{aligned}
\lvert B_n f(p)-f(p)\rvert
&\le\mathbb E_p[\lvert f(S_n/n)-f(p)\rvert]\\
&\le \frac{\varepsilon}{2}
  +2M\,\mathbb P_p(\lvert S_n/n-p\rvert\ge\delta)\\
&\le \frac{\varepsilon}{2}+\frac{2M}{4n\delta^2}.
\end{aligned}
$$

The last step uses Chebyshev and $$p(1-p)\le1/4$$. The bound holds for every $$p\in[0,1]$$ with the same $$\delta$$ and $$n$$. For sufficiently large $$n$$, the last term is below $$\varepsilon/2$$, proving uniform convergence.

</details> -->

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
