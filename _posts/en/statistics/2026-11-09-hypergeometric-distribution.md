---
title: Hypergeometric Distribution
slug: hypergeometric-distribution
topics: [statistics]
order: 35
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A hypergeometric random variable counts how many objects of a given type appear in a fixed-size sample drawn uniformly **without replacement**. Each draw changes the composition of the remaining population. This creates dependence between draws and changes the variance of the count. When there are several types, the multivariate hypergeometric distribution gives the joint law of their counts.

## Sampling without replacement

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Hypergeometric distribution)</p>

Let a population of $$N\ge 1$$ distinct objects contain $$K$$ marked objects and $$N-K$$ unmarked objects, where $$0\le K\le N$$. Draw a simple random sample of size $$0\le n\le N$$ without replacement. This means that every subset of size $$n$$ has probability $$1/\binom{N}{n}$$. If $$X$$ counts the marked objects in the sample, we write

$$
X\sim\operatorname{Hypergeom}(N,K,n).
$$

</div>

The same sample can be generated in order by choosing uniformly among the remaining objects at each step. Every ordered sample of $$n$$ distinct objects then has probability $$1/(N)_{\underline n}$$, where $$(a)_{\underline r}=a(a-1)\cdots(a-r+1)$$ and $$(a)_{\underline 0}=1$$. Each unordered sample corresponds to exactly $$n!$$ orders, giving $$n!/(N)_{\underline n}=1/\binom{N}{n}$$.

Write $$I_j$$ for the indicator that draw $$j$$ is marked and $$S_j=\sum_{h=1}^j I_h$$, with $$S_0=0$$. Then $$X=S_n$$. For any feasible draw history with $$j<n$$,

$$
\mathbb P(I_{j+1}=1\mid I_1,\ldots,I_j)=\frac{K-S_j}{N-j}.
$$

Unconditionally, each draw position has a marked object with probability $$p=K/N$$ because every object is equally likely to occupy that position. The indicators are exchangeable, since permuting the draw positions preserves the probability of every ordered sample.

## Support and probability mass function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Support and mass function)</p>

Set $$L=\max\{0,n-(N-K)\}$$ and $$U=\min\{n,K\}$$. Then

$$
\mathbb P(X=x)=
\begin{cases}
\displaystyle\frac{\binom Kx\binom{N-K}{n-x}}{\binom Nn},
   & x\in\{L,L+1,\ldots,U\},\\
0, & \text{otherwise}.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

A sample with $$x$$ marked objects contains $$n-x$$ unmarked objects. The constraints $$0\le x\le K$$ and $$0\le n-x\le N-K$$ give exactly $$L\le x\le U$$. For any integer in that interval, choose the marked subset in $$\binom Kx$$ ways and the unmarked subset in $$\binom{N-K}{n-x}$$ ways. Each pair determines exactly one sample, and there are $$\binom Nn$$ equiprobable samples. Partitioning those samples by $$x$$ also proves Vandermonde's identity in this setting.

$$
\sum_{x=L}^{U}\binom Kx\binom{N-K}{n-x}=\binom Nn.
$$

</details>

The ordered-sample form follows by substituting $$\binom ab=(a)_{\underline b}/b!$$ into the PMF.

$$
f_X(x)=\binom nx\,\frac{(K)_{\underline x}(N-K)_{\underline{n-x}}}{(N)_{\underline n}},
\qquad L\le x\le U.
$$

Here $$\binom nx$$ chooses the draw positions that contain marked objects. The two falling factorials count the possible arrangements of distinct objects in the marked and unmarked positions.

For a real threshold $$t$$ and an integer threshold $$b$$, respectively,

$$
F_X(t)=\sum_{x=L}^{\min\{U,\lfloor t\rfloor\}} f_X(x),
\qquad
\mathbb P(X\ge b)=\sum_{x=\max\{L,b\}}^U f_X(x)=1-F_X(b-1),
$$

with an empty sum equal to zero. The sample contains at least one marked object with probability $$1-\binom{N-K}{n}/\binom Nn$$, where $$\binom ab=0$$ for integer $$b<0$$ or $$b>a$$. If $$n=0$$ or $$K=0$$, then $$X=0$$ almost surely. If $$n=N$$, then $$X=K$$ almost surely. If $$K=N$$, then $$X=n$$ almost surely.

### Recurrence, modes, and symmetry

For $$L\le x<U$$, consecutive masses satisfy

$$
\frac{f_X(x+1)}{f_X(x)}
=\frac{\binom K{x+1}}{\binom Kx}
 \frac{\binom{N-K}{n-x-1}}{\binom{N-K}{n-x}}
=\frac{(K-x)(n-x)}{(x+1)(N-K-n+x+1)}.
$$

The denominator is positive throughout this range. Subtracting it from the numerator gives $$(K+1)(n+1)-(N+2)(x+1)$$. If $$v=(K+1)(n+1)/(N+2)$$, the masses therefore rise when $$x+1<v$$ and fall when $$x+1>v$$. Since $$L<v<U+1$$, the unique mode is $$\lfloor v\rfloor$$ for noninteger $$v$$. If $$v$$ is an integer, the two modes are $$v-1$$ and $$v$$.

Two changes of viewpoint give useful identities. Relabeling marked and unmarked objects gives $$n-X\sim\operatorname{Hypergeom}(N,N-K,n)$$. Taking the complement of the selected subset gives $$K-X\sim\operatorname{Hypergeom}(N,K,N-n)$$ because the complement is uniform among subsets of size $$N-n$$.

## Mean, variance, and generating functions

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Moments and the finite population correction)</p>

Let $$p=K/N$$. Then $$\mathbb E[X]=np$$. If $$N>1$$, then

$$
\operatorname{Var}(X)=np(1-p)\frac{N-n}{N-1}.
$$

The factor $$(N-n)/(N-1)$$ is the finite population correction for the **variance**. Its square root is the corresponding correction for the standard deviation. When $$N=1$$ the count is deterministic.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Each $$I_j$$ is a [Bernoulli random variable]({{ '/writing/statistics/bernoulli-distribution/' | relative_url }}) with parameter $$p$$. Therefore $$\mathbb E[I_j]=p$$, $$\operatorname{Var}(I_j)=p(1-p)$$, and linearity gives $$\mathbb E[X]=np$$. For distinct positions $$i,j$$, the probability that both are marked is $$K(K-1)/(N(N-1))$$ by counting ordered pairs. Thus

$$
\begin{aligned}
\operatorname{Cov}(I_i,I_j)
&=\frac{K(K-1)}{N(N-1)}-\left(\frac{K}{N}\right)^2\\
&=-\frac{K(N-K)}{N^2(N-1)}
=-\frac{p(1-p)}{N-1}.
\end{aligned}
$$

If $$0<p<1$$, their correlation is $$-1/(N-1)$$. Summing $$n$$ variance terms and $$n(n-1)$$ ordered covariance terms gives

$$
\begin{aligned}
\operatorname{Var}(X)
&=np(1-p)-n(n-1)\frac{p(1-p)}{N-1}\\
&=np(1-p)\frac{N-n}{N-1}.
\end{aligned}
$$

</details>

### Factorial moments and the PGF

For integers $$0\le r\le n$$, the falling factorial $$(X)_{\underline r}$$ counts ordered selections of $$r$$ distinct marked positions from the sample. Each of the $$(n)_{\underline r}$$ candidate tuples consists entirely of marked objects with probability $$(K)_{\underline r}/(N)_{\underline r}$$. Hence

$$
\mathbb E[(X)_{\underline r}]=\frac{(n)_{\underline r}(K)_{\underline r}}{(N)_{\underline r}}.
$$

With $$r=1$$ this recovers the mean whenever $$n\ge1$$. The identity $$X^2=(X)_{\underline 2}+X$$ then gives the second raw moment, with the first term zero if $$n<2$$. More generally, expanding $$z^X=(1+(z-1))^X$$ and taking expectations gives the probability generating polynomial

$$
G_X(z)=\sum_{x=L}^U f_X(x)z^x
      =\sum_{r=0}^n
        \frac{(n)_{\underline r}(K)_{\underline r}}{(N)_{\underline r}\,r!}(z-1)^r.
$$

Differentiating at $$z=1$$ recovers the factorial moments. The MGF is $$M_X(t)=G_X(e^t)$$ and the characteristic function is $$\varphi_X(t)=G_X(e^{\mathrm{i}t})$$, both defined for all real $$t$$. The term *hypergeometric* reflects the rational ratio of adjacent nonzero coefficients in the PGF.

## Comparison with binomial sampling

With replacement, the draw indicators are independent and the count has the [binomial distribution]({{ '/writing/statistics/binomial-distribution/' | relative_url }}) with parameters $$n$$ and $$p=K/N$$. Its mean is also $$np$$. The hypergeometric variance is smaller when $$1<n\le N$$ and $$0<K<N$$. For a census, $$n=N$$, the hypergeometric count is known exactly.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Binomial limit)</p>

Fix $$n$$. If $$N\to\infty$$ and $$K_N/N\to p\in[0,1]$$, then

$$
X_N\sim\operatorname{Hypergeom}(N,K_N,n)
\quad\Longrightarrow\quad
X_N\xrightarrow{d}\operatorname{Bin}(n,p).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For each $$x\in\{0,\ldots,n\}$$, divide the falling factorials in the ordered-sample formula by their corresponding powers of $$N$$. For example, $$(K_N)_{\underline x}/N^x=\prod_{j=0}^{x-1}(K_N/N-j/N)\to p^x$$. The unmarked factor tends to $$(1-p)^{n-x}$$, and $$(N)_{\underline n}/N^n\to1$$. Empty products are one. Hence the mass at every $$x$$ tends to $$\binom nx p^x(1-p)^{n-x}$$. There are finitely many possible counts, so the convergence of the masses gives convergence in distribution.

</details>

A finite-sample comparison uses the probability of a duplicate object. In $$n$$ independent uniform draws from the $$N$$ objects, conditioning on all objects being distinct gives the ordered sampling law without replacement. The total variation distance between the two count laws, defined as the supremum of their probability difference over events, is therefore at most the probability of a duplicate. The union bound over pairs of draw positions gives

$$
d_{\mathrm{TV}}\bigl(\operatorname{Hypergeom}(N,K,n),\operatorname{Bin}(n,K/N)\bigr)
\le 1-\frac{(N)_{\underline n}}{N^n}
\le \min\left\{1,\frac{n(n-1)}{2N}\right\}.
$$

To see the first inequality, express the with-replacement probability of a count event as a mixture over samples with and without duplicates. The component without duplicates already equals the corresponding without-replacement probability. The same bound applies to the multivariate counts below since the conditioning concerns object identities.

## Multivariate hypergeometric distribution

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Multivariate hypergeometric distribution)</p>

Partition the population into $$d$$ disjoint categories of sizes $$N_1,\ldots,N_d$$, with $$\sum_{i=1}^d N_i=N$$. Draw a simple random sample of size $$n$$ without replacement, and write $$Y_i$$ for the number of sampled objects from category $$i$$. The count vector $$\mathbf Y=(Y_1,\ldots,Y_d)^\top$$ has the multivariate hypergeometric distribution. Its support is

$$
\mathcal S=\left\{\mathbf y\in\mathbb Z_{\ge0}^d:
  0\le y_i\le N_i\text{ for every }i,\ \sum_{i=1}^d y_i=n\right\}.
$$

</div>

### Joint mass function

For $$\mathbf y\in\mathcal S$$, choosing $$y_i$$ objects from category $$i$$ gives $$\binom{N_i}{y_i}$$ possibilities. The independent choices in this counting argument combine into a unique unordered sample. Dividing the count of these samples by $$\binom Nn$$ yields

$$
\mathbb P(\mathbf Y=\mathbf y)=
\frac{\prod_{i=1}^d\binom{N_i}{y_i}}{\binom Nn}
=\binom{n}{y_1,\ldots,y_d}
  \frac{\prod_{i=1}^d (N_i)_{\underline{y_i}}}{(N)_{\underline n}}.
$$

The probability is zero outside $$\mathcal S$$. Summing the numerator over $$\mathcal S$$ counts all samples of size $$n$$ exactly once, which proves normalization. In the ordered form, the multinomial coefficient assigns categories to draw positions and the falling factorials assign objects to those positions. For $$d=2$$, $$Y_2=n-Y_1$$, and the law of $$Y_1$$ is the ordinary hypergeometric law.

### Marginals, grouping, and conditional laws

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Grouping and conditioning)</p>

For any partition $$A_1,\ldots,A_g$$ of the category indices, the grouped counts $$W_j=\sum_{i\in A_j}Y_i$$ have a multivariate hypergeometric law with category sizes $$\sum_{i\in A_j}N_i$$ and sample size $$n$$. In particular, for a subset $$A$$ of category indices,

$$
\sum_{i\in A}Y_i\sim\operatorname{Hypergeom}\left(N,\sum_{i\in A}N_i,n\right).
$$

Now let $$A,B$$ partition the category indices, and condition on a feasible observation $$Y_j=y_j$$ for all $$j\in B$$. Set $$N_A=\sum_{i\in A}N_i$$ and $$n_A=n-\sum_{j\in B}y_j$$. The remaining vector has a multivariate hypergeometric distribution with category sizes $$(N_i)_{i\in A}$$ and sample size $$n_A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Grouping categories changes the labels on the population and leaves the sampling mechanism intact. Taking one category as its own group and combining all other categories shows that $$Y_i\sim\operatorname{Hypergeom}(N,N_i,n)$$. Keeping several categories as separate groups and pooling the rest gives their joint marginal by the same construction.

For conditioning, the joint probability of a feasible full vector has numerator $$\prod_{i\in A}\binom{N_i}{y_i}\prod_{j\in B}\binom{N_j}{y_j}$$ and denominator $$\binom Nn$$. To form the marginal of the observed coordinates, sum over all feasible counts in $$A$$. This replaces $$\prod_{i\in A}\binom{N_i}{y_i}$$ by $$\binom{N_A}{n_A}$$, since we can choose the remaining $$n_A$$ objects from the pooled categories. Dividing the joint mass by this marginal cancels the common factors and gives

$$
\mathbb P\bigl(Y_i=y_i\text{ for }i\in A\mid Y_j=y_j\text{ for }j\in B\bigr)
=\frac{\prod_{i\in A}\binom{N_i}{y_i}}{\binom{N_A}{n_A}}.
$$

</details>

### Mean vector and covariance matrix

Use $$p_i=N_i/N$$ and write $$I_{ti}$$ for the indicator that draw $$t$$ belongs to category $$i$$, so $$Y_i=\sum_{t=1}^n I_{ti}$$. Marginally, $$\mathbb E[Y_i]=np_i$$ and, for $$N>1$$, $$\operatorname{Var}(Y_i)=np_i(1-p_i)(N-n)/(N-1)$$. For distinct categories $$i,j$$, two different covariance terms occur.

- On the same draw, the two category indicators cannot both be one. Thus $$\operatorname{Cov}(I_{ti},I_{tj})=-p_i p_j$$.
- On distinct draws $$t,s$$, the joint probability is $$(N_i/N)(N_j/(N-1))$$. Once an object from category $$i$$ has been removed, the size of category $$j$$ remains $$N_j$$. Subtracting $$p_i p_j$$ gives $$\operatorname{Cov}(I_{ti},I_{sj})=p_i p_j/(N-1)$$.

Summing over draw pairs gives

$$
\begin{aligned}
\operatorname{Cov}(Y_i,Y_j)
&=-np_i p_j+n(n-1)\frac{p_i p_j}{N-1}\\
&=-np_i p_j\frac{N-n}{N-1},\qquad i\ne j.
\end{aligned}
$$

Equivalently, for $$\mathbf p=(p_1,\ldots,p_d)^\top$$,

$$
\mathbb E[\mathbf Y]=n\mathbf p,\qquad
\operatorname{Cov}(\mathbf Y)=n\frac{N-n}{N-1}
  \left(\operatorname{diag}(\mathbf p)-\mathbf p\mathbf p^\top\right).
$$

The matrix annihilates the vector of all ones, in agreement with $$\sum_iY_i=n$$. When both variances are positive, dividing by the product of the standard deviations gives $$\operatorname{Corr}(Y_i,Y_j)=-\sqrt{p_i p_j/((1-p_i)(1-p_j))}$$. For a census or an empty sample, all the counts are constant and their correlations are undefined.

### Joint factorial moments and the multinomial limit

For nonnegative integers $$r_i$$ with $$r=\sum_i r_i\le n$$, the product $$\prod_i(Y_i)_{\underline{r_i}}$$ counts ordered choices of positions within each category. The positions assigned to different categories must be distinct. There are $$(n)_{\underline r}$$ ways to assign positions to the $$r$$ slots, and the probability that they have all the required categories is $$\prod_i(N_i)_{\underline{r_i}}/(N)_{\underline r}$$. Consequently,

$$
\mathbb E\left[\prod_{i=1}^d(Y_i)_{\underline{r_i}}\right]
=\frac{(n)_{\underline r}}{(N)_{\underline r}}\prod_{i=1}^d(N_i)_{\underline{r_i}}.
$$

With replacement, the category labels are IID with probabilities $$p_i=N_i/N$$. The count vector is multinomial with PMF $$\binom{n}{y_1,\ldots,y_d}\prod_i p_i^{y_i}$$. The means are the same as in the without-replacement model. Summing the covariances of independent categorical draws gives $$n(\operatorname{diag}(\mathbf p)-\mathbf p\mathbf p^\top)$$, so the finite population correction scales the entire covariance matrix in the without-replacement model.

For fixed $$n,d$$, suppose $$N\to\infty$$ with $$N_i/N\to\pi_i$$ for each $$i$$. In the ordered joint PMF, $$(N_i)_{\underline{y_i}}/N^{y_i}\to\pi_i^{y_i}$$ and $$(N)_{\underline n}/N^n\to1$$. Since $$\sum_i y_i=n$$, the powers of $$N$$ cancel. Thus the mass at each count vector tends to the multinomial mass with probability vector $$(\pi_1,\ldots,\pi_d)$$. There are finitely many count vectors for fixed $$n,d$$, so this also gives convergence in distribution.

## Estimation from a finite sample

If $$N$$ is known and $$K$$ is unknown, the sample proportion $$\widehat p=X/n$$ estimates $$p=K/N$$ for $$n>0$$. The moment equation $$X/n\approx K/N$$ gives $$\widehat K=NX/n$$, which can take noninteger values. Both estimators are unbiased by $$\mathbb E[X]=nK/N$$. For $$N>1$$, scaling the variance of $$X$$ gives

$$
\operatorname{Var}(\widehat p)=\frac{p(1-p)}{n}\frac{N-n}{N-1},
\qquad
\operatorname{Var}(\widehat K)=\frac{K(N-K)}{n}\frac{N-n}{N-1}.
$$

For a census both variances are zero. The same argument applied to each $$Y_i/n$$ yields unbiased estimates of the population category proportions.

### Capture–recapture

Suppose $$K>0$$ animals are marked and released, and a second sample of $$n>0$$ distinct animals contains $$x$$ marked individuals. If marked animals mix back into the population and the second sample is uniform from a fixed population of size $$N$$, then $$X\sim\operatorname{Hypergeom}(N,K,n)$$. For $$x>0$$, solving $$x/n\approx K/N$$ gives the moment estimate $$Kn/x$$. If $$x=0$$, the moment equation has no finite solution.

For an integer likelihood calculation, the feasible population sizes satisfy $$N\ge N_{\min}=K+n-x$$. Let $$L(N)=\binom Kx\binom{N-K}{n-x}/\binom Nn$$. For $$N>N_{\min}$$,

$$
\frac{L(N)}{L(N-1)}
=\frac{(N-K)(N-n)}{N(N-K-n+x)}.
$$

Subtracting the denominator from the numerator gives $$Kn-Nx$$. For $$x>0$$, the likelihood therefore increases up to $$Kn/x$$ and decreases beyond it. The integer maximizer is $$\lfloor Kn/x\rfloor$$, with a tie at its predecessor when $$Kn/x$$ is an integer and that predecessor is feasible. For $$x=0$$, the likelihood increases toward one as $$N\to\infty$$, so there is no finite maximizer.

## Worked examples

### Two categories in a quality inspection

A lot of 12 components contains 4 defective and 8 working components. Inspect 5 chosen uniformly without replacement. The defective count $$X$$ has support $$\{0,1,2,3,4\}$$. The probability of exactly two defects and the probability of at least two defects are

$$
\begin{aligned}
\mathbb P(X=2)
&=\frac{\binom42\binom83}{\binom{12}{5}}=\frac{14}{33},\\
\mathbb P(X\ge2)
&=1-\frac{\binom40\binom85+\binom41\binom84}{\binom{12}{5}}
=\frac{19}{33}.
\end{aligned}
$$

The count has mean $$5/3$$ and variance $$5(1/3)(2/3)(7/11)=70/99$$. Independent sampling with replacement would have variance $$10/9$$.

### Three categories in an inventory check

An inventory contains 5 components from supplier A, 4 from B, and 3 from C. Choose 4 without replacement and record $$(Y_A,Y_B,Y_C)$$. The probability of obtaining exactly two from A and one from each of B and C is

$$
\mathbb P(Y_A=2,Y_B=1,Y_C=1)
=\frac{\binom52\binom41\binom31}{\binom{12}{4}}
=\frac{8}{33}.
$$

If one component from C is known to have been selected, three of the nine components from A and B account for the remaining draws. Therefore

$$
\mathbb P(Y_A=2\mid Y_C=1)=\frac{\binom52\binom41}{\binom93}=\frac{10}{21}.
$$

To compute the probability of at least three components from A or B **combined**, group them into one category of size 9. This yields $$\mathbb P(Y_A+Y_B\ge3)=(\binom93\binom31+\binom94\binom30)/\binom{12}{4}=42/55$$.

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
