---
title: Convergence of Random Variables
slug: convergence-of-random-variables
topics: [probability]
order: 90
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A sequence of [random variables]({{ '/writing/random-variable/' | relative_url }}) can converge in several senses. Almost-sure convergence follows the sequence along individual outcomes. Convergence in probability tracks the chance of an error at index $$n$$. Convergence in mean measures the size of that error, and convergence in distribution compares the laws of the variables. The distinction determines which limit arguments are valid.

Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space and $$X_1,X_2,\ldots,X$$ are real-valued random variables on it unless the discussion concerns only their laws. Write $$\mathbb E[Y]=\int_\Omega Y\,d\mathbb P$$ whenever the expectation is defined. Convergence in distribution also makes sense when the variables live on different probability spaces.

## Almost-sure convergence

Put $$D_n=\lvert X_n-X\rvert$$. Each $$D_n$$ is a nonnegative measurable function.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Almost-sure convergence)</p>

Write $$X_n\xrightarrow{\mathrm{a.s.}}X$$ if there is a set $$G\in\mathcal F$$ with $$\mathbb P(G)=1$$ such that

$$
\forall\omega\in G,\quad \forall\varepsilon>0,\quad
\exists N=N(\omega,\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\qquad D_n(\omega)<\varepsilon.
$$

Equivalently, $$\mathbb P(\{\omega:X_n(\omega)\to X(\omega)\})=1$$.

</div>

This is [pointwise convergence]({{ '/writing/normed-space/#pointwise-and-uniform-convergence' | relative_url }}) on a single set of probability one. In particular, $$G$$ works for all tolerances, while the index $$N$$ may depend on both $$\omega$$ and $$\varepsilon$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Tail criterion for almost-sure convergence)</p>

Write $$D_N^*=\sup_{n\ge N}D_n$$, allowing the value $$+\infty$$. Then the following are equivalent:

1. $$X_n\xrightarrow{\mathrm{a.s.}}X$$.
2. $$D_N^*\downarrow0$$ almost surely as $$N\to\infty$$.
3. For every $$\varepsilon>0$$, $$\mathbb P(D_N^*>\varepsilon)\to0$$ as $$N\to\infty$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For every $$\varepsilon>0$$, $$\{D_N^*>\varepsilon\}=\bigcup_{n\ge N}\{D_n>\varepsilon\}$$. Each $$D_N^*$$ is therefore measurable. The quantities $$D_N^*(\omega)$$ decrease with $$N$$, so $$D^*=\inf_{N\ge1}D_N^*$$ is also measurable.
2. At each fixed $$\omega$$, if $$D_n(\omega)\to0$$, then for any $$\varepsilon>0$$ every sufficiently late error is at most $$\varepsilon/2$$. Thus $$D_N^*(\omega)\le\varepsilon/2$$ eventually. Conversely, $$0\le D_N(\omega)\le D_N^*(\omega)$$, so $$D_N^*(\omega)\to0$$ implies $$D_N(\omega)\to0$$. The pointwise convergence set is exactly $$\{D^*=0\}$$.
3. If $$D^*=0$$ almost surely, then for every $$\varepsilon>0$$, the events $$\{D_N^*>\varepsilon\}$$ decrease to a null event, because on $$\{D^*=0\}$$ the tail error eventually drops below $$\varepsilon$$. Continuity from above gives $$\mathbb P(D_N^*>\varepsilon)\to0$$.
4. Conversely, for every positive integer $$j$$ and every $$N$$, $$\{D^*>1/j\}\subseteq\{D_N^*>1/j\}$$. If the latter probabilities tend to zero, then $$\mathbb P(D^*>1/j)=0$$ for every $$j$$. Since $$\{D^*>0\}=\bigcup_{j\ge1}\{D^*>1/j\}$$, we obtain $$D^*=0$$ almost surely.

</details>

A useful sufficient condition is $$\sum_{n=1}^{\infty}\mathbb P(D_n>\varepsilon)<\infty$$ for every $$\varepsilon>0$$. The union bound gives

$$
\mathbb P(D_N^*>\varepsilon)
\le\sum_{n\ge N}\mathbb P(D_n>\varepsilon)\longrightarrow0,
$$

so the tail criterion applies. In particular, if $$\sum_n\mathbb E[D_n^p]<\infty$$ for some $$p\ge1$$, then $$\mathbb P(D_n>\varepsilon)\le\varepsilon^{-p}\mathbb E[D_n^p]$$ makes each of these probability series summable.

## Convergence in probability

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence in probability)</p>

Write $$X_n\xrightarrow{\mathbb P}X$$ if for every $$\varepsilon>0$$,

$$
\lim_{n\to\infty}\mathbb P(\lvert X_n-X\rvert>\varepsilon)=0.
$$

Equivalently, for every error tolerance $$\varepsilon>0$$ and every probability tolerance $$\eta>0$$, there exists $$N=N(\varepsilon,\eta)$$ such that $$\mathbb P(D_n>\varepsilon)<\eta$$ for every $$n\ge N$$.

</div>

For each fixed tolerance and every $$N$$, we have $$0\le\mathbb P(D_N>\varepsilon)\le\mathbb P(D_N^*>\varepsilon)$$. The tail criterion therefore gives

$$
X_n\xrightarrow{\mathrm{a.s.}}X\quad\Longrightarrow\quad X_n\xrightarrow{\mathbb P}X.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Truncated-error criterion)</p>

$$
X_n\xrightarrow{\mathbb P}X
\quad\Longleftrightarrow\quad
\mathbb E[\min\{1,D_n\}]\longrightarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$0<\delta<1$$. On $$\{D_n\le\delta\}$$ the truncated error is at most $$\delta$$, and on $$\{D_n>\delta\}$$ it is at most $$1$$. Thus

$$
\mathbb E[\min\{1,D_n\}]\le\delta+\mathbb P(D_n>\delta).
$$

Under convergence in probability, the upper limit of the expected truncated error is at most $$\delta$$ for every such $$\delta$$. Letting $$\delta\downarrow0$$ proves one direction. Conversely, for each $$\varepsilon>0$$ the truncated error is at least $$\min\{1,\varepsilon\}$$ whenever $$D_n>\varepsilon$$. It follows that

$$
\mathbb P(D_n>\varepsilon)
\le \frac{\mathbb E[\min\{1,D_n\}]}{\min\{1,\varepsilon\}}
\longrightarrow0.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Subsequence criterion)</p>

The sequence $$X_n$$ converges to $$X$$ in probability if and only if every subsequence has a further subsequence converging to $$X$$ almost surely.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Suppose $$X_n\xrightarrow{\mathbb P}X$$ and fix any subsequence $$(X_{m_k})$$. Choose $$k_j>k_{j-1}$$ so that $$\mathbb P(D_{m_{k_j}}>2^{-j})<2^{-j}$$, which is possible because the probabilities at each fixed threshold tend to zero along $$(m_k)$$. For each fixed $$\varepsilon>0$$ choose $$J$$ such that $$2^{-j}\le\varepsilon$$ for $$j\ge J$$. Then

   $$
   \sum_{j\ge J}\mathbb P(D_{m_{k_j}}>\varepsilon)
   \le \sum_{j\ge J}\mathbb P(D_{m_{k_j}}>2^{-j})
   \le \sum_{j\ge J}2^{-j}<\infty.
   $$

   The summability condition for almost-sure convergence now applies to $$(X_{m_{k_j}})$$.
2. If convergence in probability fails, there are $$\varepsilon,\eta>0$$ such that for every $$N$$ there is an $$n\ge N$$ with $$\mathbb P(D_n>\varepsilon)\ge\eta$$. Recursively choose strictly increasing indices satisfying this lower bound. The bound persists along every further subsequence. Almost-sure convergence of any such subsequence to $$X$$ would give convergence in probability, contradicting the bound.

</details>

Limits in probability are unique up to almost-sure equality. If $$X_n\xrightarrow{\mathbb P}X$$ and $$X_n\xrightarrow{\mathbb P}Y$$, the triangle inequality gives

$$
\mathbb P(\lvert X-Y\rvert>\varepsilon)
\le \mathbb P(\lvert X-X_n\rvert>\varepsilon/2)
   +\mathbb P(\lvert X_n-Y\rvert>\varepsilon/2).
$$

Both terms tend to zero. Taking the union over thresholds $$\varepsilon=1/j$$ gives $$\mathbb P(X\ne Y)=0$$.

### Stability under transformations

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Continuous transformations of almost-sure and probability limits)</p>

Let $$g:\mathbb R^m\to\mathbb R$$ be Borel measurable and continuous at $$\boldsymbol X=(X^{(1)},\ldots,X^{(m)})$$ almost surely. If each $$X_n^{(i)}\to X^{(i)}$$ almost surely, then $$g(\boldsymbol X_n)\to g(\boldsymbol X)$$ almost surely. If each coordinate converges in probability, then $$g(\boldsymbol X_n)\to g(\boldsymbol X)$$ in probability.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For almost-sure convergence, intersect the finitely many probability-one events of coordinate convergence with the event of continuity at $$\boldsymbol X$$. At each outcome in the intersection, ordinary continuity gives the result.
2. For convergence in probability, set $$D_n=\max_{1\le i\le m}\lvert X_n^{(i)}-X^{(i)}\rvert$$. By the union bound, $$\mathbb P(D_n>\varepsilon)\le\sum_{i=1}^m\mathbb P(\lvert X_n^{(i)}-X^{(i)}\rvert>\varepsilon)\to0$$. From any subsequence, extract a further subsequence along which $$D_n\to0$$ almost surely. Part 1 then applies along that further subsequence. The subsequence criterion gives convergence in probability of the transformed sequence.

</details>

Taking $$g(x,y)=ax+by$$ or $$g(x,y)=xy$$ gives stability under linear combinations and products. If $$\mathbb P(Y=0)=0$$, it also gives $$X_n/Y_n\to X/Y$$ in the corresponding mode. For the quotient, extend $$g(x,y)=x/y$$ by any fixed value at $$y=0$$ so that the expression is defined even when some $$Y_n=0$$.

### Discrete-valued variables

If all variables take values in a countable set equipped with the discrete metric $$d(x,y)=\mathbf 1_{\{x\ne y\}}$$, the event $$\{d(X_n,X)>\varepsilon\}$$ equals $$\{X_n\ne X\}$$ for $$0<\varepsilon<1$$. Hence

$$
\begin{aligned}
X_n\xrightarrow{\mathbb P}X
&\iff \mathbb P(X_n\ne X)\to0,\\
X_n\xrightarrow{\mathrm{a.s.}}X
&\iff \mathbb P\bigl(X_n=X\text{ for all sufficiently large }n\bigr)=1.
\end{aligned}
$$

The second equivalence follows because any numerical sequence of discrete distances tending to zero is eventually zero. Both criteria also apply to integer-valued variables with the usual distance, since any unequal pair is at least one unit apart.

### Random variables in metric spaces

For random variables with values in a separable metric space $$(S,d)$$, the definitions use $$D_n=d(X_n,X)$$ in place of the absolute error. The almost-sure tail criterion and the probability subsequence criterion carry over because their proofs only use the nonnegative errors $$D_n$$. If two separable metrics on $$S$$ generate the same topology, almost-sure convergence is the same for both: at each outcome, both metrics give the same convergent sequences. Convergence in probability also agrees for the two metrics, by applying the subsequence criterion in each direction.

## Convergence in mean

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence in the pth mean)</p>

For $$1\le p<\infty$$ and $$X_n,X\in L^p(\Omega,\mathcal F,\mathbb P)$$, write $$X_n\xrightarrow{L^p}X$$ if

$$
\lVert X_n-X\rVert_p
=\bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{1/p}
\longrightarrow0.
$$

The case $$p=1$$ is **convergence in mean** or **in mean absolute error**. The case $$p=2$$ is **convergence in mean square**.

</div>

Explicitly, for each $$\eta>0$$ there is an $$N$$ such that $$\mathbb E[D_n^p]<\eta^p$$ for all $$n\ge N$$. This is convergence in the [Lebesgue norm]({{ '/writing/normed-space/#function-space' | relative_url }}), with random variables that agree almost surely representing the same element. The reverse triangle inequality gives

$$
\bigl\lvert\lVert X_n\rVert_p-\lVert X\rVert_p\bigr\rvert\le\lVert X_n-X\rVert_p.
$$

Thus the norms converge, and raising them to the power $$p$$ gives $$\mathbb E[\lvert X_n\rvert^p]\to\mathbb E[\lvert X\rvert^p]$$. For $$p=1$$, linearity of expectation and the integral triangle inequality also give $$\lvert\mathbb E[X_n]-\mathbb E[X]\rvert\le\mathbb E[D_n]\to0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Smaller moments and convergence in probability)</p>

For $$1\le q\le p<\infty$$, convergence in $$L^p$$ implies convergence in $$L^q$$. Convergence in $$L^p$$ also implies convergence in probability.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For $$q<p$$, apply Jensen's inequality to the concave function $$t\mapsto t^{q/p}$$ under the probability measure $$\mathbb P$$.

$$
\mathbb E[\lvert X_n-X\rvert^q]
=\mathbb E[(\lvert X_n-X\rvert^p)^{q/p}]
\le \bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{q/p}.
$$

Taking the $$q$$th root gives $$\lVert X_n-X\rVert_q\le\lVert X_n-X\rVert_p$$, with equality when $$q=p$$. For convergence in probability, the indicator of $$\{\lvert X_n-X\rvert>\varepsilon\}$$ is bounded by $$\lvert X_n-X\rvert^p/\varepsilon^p$$. Taking expectations gives Markov's inequality in the form

$$
\mathbb P(\lvert X_n-X\rvert>\varepsilon)
\le \frac{\mathbb E[\lvert X_n-X\rvert^p]}{\varepsilon^p}
\longrightarrow0.
$$

</details>

A domination hypothesis gives a useful converse under extra conditions. If $$X_n\to X$$ almost surely and $$\lvert X_n\rvert\le G$$ almost surely for all $$n$$ with $$G\in L^p$$, then $$\lvert X\rvert\le G$$ almost surely and $$\lvert X_n-X\rvert^p\le 2^pG^p$$. Apply the [dominated convergence theorem]({{ '/writing/lebesgue-integral/' | relative_url }}) to obtain $$X_n\xrightarrow{L^p}X$$. Under convergence in probability, first extract an almost-surely convergent subsequence to see that $$\lvert X\rvert\le G$$ almost surely. If the $$L^p$$ errors failed to tend to zero, there would be a subsequence with errors bounded below by a positive constant. The subsequence criterion gives a further almost-surely convergent subsequence, and dominated convergence makes its $$L^p$$ errors tend to zero.

### Operations and second moments

Minkowski's inequality gives $$af_n+bg_n\xrightarrow{L^p}af+bg$$ whenever $$f_n\xrightarrow{L^p}f$$ and $$g_n\xrightarrow{L^p}g$$. A globally Lipschitz map $$g$$ with constant $$L$$ also preserves $$L^p$$ convergence, since $$\lVert g(X_n)-g(X)\rVert_p\le L\lVert X_n-X\rVert_p$$. Both images belong to $$L^p$$ by the bound $$\lvert g(x)\rvert\le\lvert g(0)\rvert+L\lvert x\rvert$$ on a probability space.

If $$X_n\xrightarrow{L^2}X$$ and $$Y_n\xrightarrow{L^2}Y$$, then the products converge in $$L^1$$. To see this, expand $$X_nY_n-XY=(X_n-X)Y_n+X(Y_n-Y)$$ and apply Cauchy–Schwarz to each term:

$$
\mathbb E[\lvert X_nY_n-XY\rvert]
\le\lVert X_n-X\rVert_2\lVert Y_n\rVert_2
+\lVert X\rVert_2\lVert Y_n-Y\rVert_2
\longrightarrow0.
$$

Here $$\lVert Y_n\rVert_2$$ is bounded because it converges to $$\lVert Y\rVert_2$$. Taking expectations gives convergence of the mixed second moments. The means also converge by $$L^2$$ implying $$L^1$$, so $$\operatorname{Cov}(X_n,Y_n)\to\operatorname{Cov}(X,Y)$$. Taking $$Y_n=X_n$$ gives convergence of variances.

### Uniform integrability and convergence in mean

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Uniform integrability)</p>

A family $$(Z_n)$$ of integrable random variables is uniformly integrable if

$$
\lim_{K\to\infty}\sup_n\mathbb E[\lvert Z_n\rvert\,\mathbf 1_{\{\lvert Z_n\rvert>K\}}]=0.
$$

</div>

The supremum requires a common tail bound across the entire family. For instance, if $$\sup_n\mathbb E[\lvert X_n\rvert^q]<\infty$$ for some $$q>p\ge1$$, then $$(\lvert X_n\rvert^p)$$ is uniformly integrable, because on $$\{\lvert X_n\rvert>K\}$$ we have $$\lvert X_n\rvert^p\le K^{p-q}\lvert X_n\rvert^q$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Uniform integrability criterion for convergence in mean)</p>

Suppose $$X_n\xrightarrow{\mathbb P}X$$ and $$X_n\in L^p$$ for every $$n$$, where $$1\le p<\infty$$. Then

$$
X_n\xrightarrow{L^p}X
\quad\Longleftrightarrow\quad
(\lvert X_n\rvert^p)_{n\ge1}\text{ is uniformly integrable}.
$$

In particular, uniform integrability of $$(X_n)$$ together with convergence in probability gives convergence in mean and $$\mathbb E[X_n]\to\mathbb E[X]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. **Sufficiency.** Uniform integrability bounds $$\sup_n\mathbb E[\lvert X_n\rvert^p]$$: take a threshold with uniformly bounded tail expectation, then bound the contribution below the threshold by that threshold. An almost-surely convergent subsequence and Fatou's lemma give $$X\in L^p$$. Define $$T_K(x)=\max(-K,\min(x,K))$$. Minkowski's inequality gives

   $$
   \lVert X_n-X\rVert_p
   \le \lVert X_n-T_K(X_n)\rVert_p
   +\lVert T_K(X_n)-T_K(X)\rVert_p
   +\lVert T_K(X)-X\rVert_p.
   $$

   The $$p$$th powers of the first and third norms are bounded by the corresponding $$p$$th-moment tails above $$K$$. For fixed $$K$$, write $$W_n=\lvert T_K(X_n)-T_K(X)\rvert$$. Continuity gives $$W_n\to0$$ in probability, and $$0\le W_n\le2K$$. For every $$\delta>0$$,

   $$
   \mathbb E[W_n^p]\le\delta^p+(2K)^p\mathbb P(W_n>\delta).
   $$

   Letting $$n\to\infty$$ and then $$\delta\downarrow0$$ proves that the middle norm tends to zero. Finally send $$K\to\infty$$ using uniform integrability for the first term and $$X\in L^p$$ for the third.
2. **Necessity.** On $$\{\lvert X_n\rvert>K,\ \lvert X\rvert\le K/2\}$$ the triangle inequality gives $$\lvert X_n\rvert\le2\lvert X_n-X\rvert$$. On $$\{\lvert X\rvert>K/2\}$$ use $$\lvert X_n\rvert^p\le2^{p-1}(\lvert X_n-X\rvert^p+\lvert X\rvert^p)$$. Together,

   $$
   \mathbb E[\lvert X_n\rvert^p\mathbf 1_{\{\lvert X_n\rvert>K\}}]
   \le 2^p\mathbb E[\lvert X_n-X\rvert^p]
   +2^p\mathbb E[\lvert X\rvert^p\mathbf 1_{\{\lvert X\rvert>K/2\}}].
   $$

   The first term is uniformly small for all sufficiently large $$n$$, and the second tends to zero with $$K$$. The finitely many remaining $$X_n$$ have vanishing $$p$$th-moment tails individually. Hence the supremum of the tails tends to zero.

</details>

## Convergence in distribution

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Convergence in distribution)</p>

Let $$F_n(x)=\mathbb P(X_n\le x)$$ and $$F(x)=\mathbb P(X\le x)$$ denote the [CDFs]({{ '/writing/random-variable/#cumulative-distribution-function' | relative_url }}), using the probability measure of each variable. Write $$X_n\xrightarrow{d}X$$ if

$$
F_n(x)\longrightarrow F(x)\qquad
\text{for every }x\in\mathbb R\text{ satisfying }\mathbb P(X=x)=0.
$$

These are exactly the continuity points of $$F$$, since its jump at $$x$$ is $$F(x)-F(x^-)=\mathbb P(X=x)$$ and $$F$$ is right-continuous.

</div>

This is weak convergence of the laws $$\mu_{X_n}$$ to $$\mu_X$$. Suppose $$F$$ and $$H$$ are both candidate limiting CDFs. At any common continuity point $$t$$, the same numerical sequence $$F_n(t)$$ converges to both $$F(t)$$ and $$H(t)$$, so these values agree. Each CDF has at most countably many discontinuities by monotonicity. For an arbitrary $$x$$ we can therefore choose common continuity points $$t_j\downarrow x$$. Right continuity gives $$F(x)=\lim_j F(t_j)=\lim_j H(t_j)=H(x)$$. Hence the limit law is unique.

The continuity requirement matters even for constants. If $$X_n=1/n$$ and $$X=0$$, then $$F_{X_n}(x)\to F_X(x)$$ at every $$x\ne0$$. At the jump point $$0$$, however, $$F_{X_n}(0)=0$$ for every $$n$$ and $$F_X(0)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (From convergence in probability to convergence in distribution)</p>

If $$X_n\xrightarrow{\mathbb P}X$$, then $$X_n\xrightarrow{d}X$$. If $$c\in\mathbb R$$ is a constant, then $$X_n\xrightarrow{d}c$$ also implies $$X_n\xrightarrow{\mathbb P}c$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix a continuity point $$x$$ of $$F$$ and a tolerance $$\delta>0$$. If $$X\le x-\delta$$ and $$D_n\le\delta$$, then $$X_n\le X+\delta\le x$$. If $$X_n\le x$$ and $$D_n\le\delta$$, then $$X\le X_n+\delta\le x+\delta$$. These two bounds give

$$
\{X\le x-\delta\}\cap\{D_n\le\delta\}
\subseteq\{X_n\le x\}
\subseteq\{X\le x+\delta\}\cup\{D_n>\delta\}.
$$

Taking probabilities and writing $$r_n=\mathbb P(D_n>\delta)$$ yields

$$
F(x-\delta)-r_n\le F_n(x)\le F(x+\delta)+r_n.
$$

For fixed $$\delta>0$$, convergence in probability gives $$r_n\to0$$. Hence

$$
F(x-\delta)
\le\liminf_{n\to\infty}F_n(x)
\le\limsup_{n\to\infty}F_n(x)
\le F(x+\delta).
$$

Letting $$\delta\downarrow0$$, both outer terms tend to $$F(x)$$ by continuity at $$x$$, giving the desired CDF limit.

For the constant case, $$c-\varepsilon$$ and $$c+\varepsilon$$ are continuity points of the CDF of $$c$$. Therefore

$$
\mathbb P(\lvert X_n-c\rvert>\varepsilon)
\le F_{X_n}(c-\varepsilon)+1-F_{X_n}(c+\varepsilon)
\longrightarrow 0+1-1=0.
$$

</details>

### Skorokhod representation on the real line

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Skorokhod representation)</p>

If $$X_n\xrightarrow{d}X$$, there exist random variables $$Y_n,Y$$ defined on one probability space with $$Y_n\stackrel d=X_n$$, $$Y\stackrel d=X$$, and $$Y_n\xrightarrow{\mathrm{a.s.}}Y$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. For a CDF $$H$$, define the quantile $$Q_H(u)=\inf\{x:H(x)\ge u\}$$ for $$0<u<1$$. The limits of $$H$$ at infinity make the infimum finite. Monotonicity and right continuity give $$Q_H(u)\le x$$ if and only if $$u\le H(x)$$. Thus for $$U$$ uniform on $$(0,1)$$, the random variable $$Q_H(U)$$ has CDF $$H$$.
2. Write $$Q=Q_F$$ and $$Q_n=Q_{F_n}$$, where $$F$$ and $$F_n$$ are the CDFs of $$X$$ and $$X_n$$. Fix $$u\in(0,1)$$ and choose a continuity point $$a$$ of $$F$$ just below $$Q(u)$$. Then $$F(a)<u$$, so eventually $$F_n(a)<u$$ and hence $$Q_n(u)>a$$. Letting $$a\uparrow Q(u)$$ through continuity points gives $$\liminf_n Q_n(u)\ge Q(u)$$.
3. For $$u<v<1$$, choose a continuity point $$b$$ of $$F$$ just above $$Q(v)$$. Then $$F(b)\ge v>u$$, so eventually $$F_n(b)>u$$ and $$Q_n(u)\le b$$. Letting $$b\downarrow Q(v)$$ gives $$\limsup_n Q_n(u)\le Q(v)$$. If $$Q$$ is continuous at $$u$$, send $$v\downarrow u$$ to get $$Q_n(u)\to Q(u)$$.
4. The monotone function $$Q$$ has at most countably many discontinuities. A uniform $$U$$ avoids them almost surely. Taking $$Y_n=Q_n(U)$$ and $$Y=Q(U)$$ gives the required laws and almost-sure convergence.

</details>

The representation constructs a common probability space on which the variables with the prescribed laws converge almost surely. Almost-sure convergence of the **original** variables depends on how those variables are jointly defined.

### Equivalent tests for weak convergence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Portmanteau criteria on the real line)</p>

Let $$\mu_n,\mu$$ be the laws of $$X_n,X$$. Each of the following characterizes $$X_n\xrightarrow{d}X$$:

1. $$\mathbb E[g(X_n)]\to\mathbb E[g(X)]$$ for every bounded continuous $$g:\mathbb R\to\mathbb R$$.
2. $$\limsup_n\mu_n(C)\le\mu(C)$$ for every closed set $$C$$.
3. $$\liminf_n\mu_n(G)\ge\mu(G)$$ for every open set $$G$$.
4. $$\mu_n(A)\to\mu(A)$$ for every Borel set $$A$$ such that $$\mu(\partial A)=0$$, where $$\partial A$$ is the boundary of $$A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. Under distributional convergence, take $$Y_n,Y$$ from the Skorokhod representation. For bounded continuous $$g$$, we have $$g(Y_n)\to g(Y)$$ almost surely, and dominated convergence gives criterion 1 because the corresponding laws match.
2. For a closed set $$C$$, if $$Y\notin C$$ then $$Y_n\notin C$$ eventually. Hence $$\limsup_n\mathbf 1_{\{Y_n\in C\}}\le\mathbf 1_{\{Y\in C\}}$$ almost surely. Applying Fatou's lemma to the complementary indicators gives criterion 2. Taking complements gives criterion 3. For criterion 4, apply the bounds to $$A^\circ\subseteq A\subseteq\overline A$$. When $$\mu(\partial A)=0$$, the open interior and closed closure both have probability $$\mu(A)$$.
3. For the converses, write $$F_n,F$$ for the CDFs and fix a continuity point $$x$$ of $$F$$. Criterion 2 gives an upper bound using $$(-\infty,x]$$. Criterion 3 gives a lower bound using $$(-\infty,x)$$. Each of the two criteria implies the other by complementation, and the two bounds are both $$F(x)$$. Criterion 4 gives $$F_n(x)\to F(x)$$ directly because $$\mu(\{x\})=0$$.
4. To see that criterion 1 also implies CDF convergence, define $$g_{x,\delta}(y)=1$$ for $$y\le x$$, $$0$$ for $$y\ge x+\delta$$, and linear between them. Then

   $$
   g_{x-\delta,\delta}(y)\le\mathbf 1_{\{y\le x\}}\le g_{x,\delta}(y).
   $$

   Taking expectations under $$\mu_n$$ and applying criterion 1 gives $$F(x-\delta)\le\liminf_n F_n(x)\le\limsup_n F_n(x)\le F(x+\delta)$$. Let $$\delta\downarrow0$$.

</details>

The ramps in the last step are bounded Lipschitz functions, so testing only that class in criterion 1 is sufficient. Criterion 4 also gives $$\mathbb P(a<X_n\le b)\to\mathbb P(a<X\le b)$$ whenever $$\mathbb P(X=a)=\mathbb P(X=b)=0$$.

### Continuous mapping and Slutsky's theorem

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Continuous mapping for convergence in distribution)</p>

If $$X_n\xrightarrow{d}X$$ and $$g:\mathbb R\to\mathbb R$$ is Borel measurable and continuous at $$X$$ almost surely, then $$g(X_n)\xrightarrow{d}g(X)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Use the Skorokhod representation $$Y_n\to Y$$ almost surely. The law of $$Y$$ equals the law of $$X$$, so $$g$$ is continuous at $$Y$$ almost surely. Consequently $$g(Y_n)\to g(Y)$$ almost surely and therefore in distribution. The transformed laws match those of $$g(X_n)$$ and $$g(X)$$, which gives the result.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Slutsky's theorem)</p>

Suppose $$X_n\xrightarrow{d}X$$ and $$Z_n\xrightarrow{\mathbb P}c$$, where $$c$$ is a constant and each pair $$(X_n,Z_n)$$ is defined on a common space. Then

$$
X_n+Z_n\xrightarrow{d}X+c,\qquad
X_n Z_n\xrightarrow{d}cX.
$$

If $$c\ne0$$, then $$X_n/Z_n\xrightarrow{d}X/c$$, with any fixed value used for the ratio on $$\{Z_n=0\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. If $$A_n\xrightarrow{d}A$$ and $$\lvert B_n-A_n\rvert\to0$$ in probability, then $$B_n\xrightarrow{d}A$$. Indeed, for every bounded Lipschitz function $$g$$ with Lipschitz constant $$L$$, split according to $$\lvert B_n-A_n\rvert\le\delta$$ to obtain

   $$
   \bigl\lvert\mathbb E[g(B_n)]-\mathbb E[g(A_n)]\bigr\rvert
   \le L\delta+2\lVert g\rVert_{\mathrm{sup}}\mathbb P(\lvert B_n-A_n\rvert>\delta).
   $$

   Let $$n\to\infty$$ and then $$\delta\downarrow0$$, and use the bounded Lipschitz test. For sums, apply this observation with $$A_n=X_n+c$$ and $$B_n=X_n+Z_n$$.
2. For products, choose $$R>0$$ such that both $$-R$$ and $$R$$ are continuity points of the CDF of $$X$$. For $$\varepsilon>0$$,

   $$
   \mathbb P(\lvert X_n(Z_n-c)\rvert>\varepsilon)
   \le\mathbb P(\lvert X_n\rvert>R)+\mathbb P(\lvert Z_n-c\rvert>\varepsilon/R).
   $$

   The second term tends to zero. The upper limit of the first term is bounded by $$F_X(-R)+1-F_X(R)$$, which tends to zero as $$R\to\infty$$ through these continuity points. Thus $$X_nZ_n-cX_n\to0$$ in probability, and $$cX_n\xrightarrow{d}cX$$ by continuous mapping.
3. For quotients, $$Z_n\xrightarrow{\mathbb P}c\ne0$$ gives $$1/Z_n\xrightarrow{\mathbb P}1/c$$ by the transformation rule in probability, with a value assigned at zero. Apply the product result. Any other fixed choice for the ratio on $$\{Z_n=0\}$$ differs on events with probability tending to zero.

</details>

An immediate consequence is $$a_n+b_nX_n\xrightarrow{d}a+bX$$ when the real constants satisfy $$a_n\to a$$ and $$b_n\to b$$. For two nonconstant limits, marginal convergence alone leaves the joint law undetermined. For example, take a fair Bernoulli variable $$B$$, set $$X_n=B$$ for all $$n$$, and let $$Z_n$$ alternate between $$B$$ and $$1-B$$. Both marginals have the same Bernoulli law at every index, while $$X_n+Z_n$$ alternates between the law of $$2B$$ and the point mass at $$1$$.

### Joint convergence

On a metric space, weak convergence of laws can be defined by convergence of expectations against every bounded continuous test function. In particular, if $$(X_n,Z_n)\xrightarrow{d}(X,Z)$$ as random vectors, then every continuous $$g:\mathbb R^2\to\mathbb R$$ satisfies $$g(X_n,Z_n)\xrightarrow{d}g(X,Z)$$. For any bounded continuous $$h:\mathbb R\to\mathbb R$$, the composition $$h\circ g$$ is a bounded continuous test function on $$\mathbb R^2$$, so its expectations converge. The one-dimensional test criterion then gives the claim. Coordinate projections give convergence of both marginal laws, and the maps $$(x,z)\mapsto x+z$$ and $$(x,z)\mapsto xz$$ give convergence of sums and products.

### Convergence of densities

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Scheffé's theorem for probability densities)</p>

Suppose $$\mu_n,\mu$$ have densities $$f_n,f$$ with respect to the same measure $$\nu$$. If $$f_n\to f$$ $$\nu$$-almost everywhere, then

$$
\int\lvert f_n-f\rvert\,d\nu\longrightarrow0,
\qquad
\sup_A\lvert\mu_n(A)-\mu(A)\rvert\longrightarrow0,
$$

where the supremum is over measurable sets. In particular, the laws converge weakly on $$\mathbb R$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

We have $$\min(f_n,f)\to f$$ almost everywhere and $$0\le\min(f_n,f)\le f$$. By dominated convergence,

$$
\int\lvert f_n-f\rvert\,d\nu
=2-2\int\min(f_n,f)\,d\nu
\longrightarrow0.
$$

Since $$\int(f_n-f)\,d\nu=0$$, the positive and negative parts of $$f_n-f$$ have the same integral. Integrating over any set $$A$$ bounds the absolute probability difference by that common integral. Equality is attained on $$A=\{f_n>f\}$$, so

$$
\sup_A\lvert\mu_n(A)-\mu(A)\rvert
=\tfrac12\int\lvert f_n-f\rvert\,d\nu\longrightarrow0.
$$

This is convergence in total variation. In particular, it gives convergence of the probabilities of the half-lines that define the CDFs on $$\mathbb R$$.

</details>

For an example in the other direction, let $$X_n$$ be uniform on $$\{1/n,\ldots,n/n\}$$ and let $$X$$ be uniform on $$[0,1]$$. For $$0\le x<1$$ the CDF of $$X_n$$ is $$\lfloor nx\rfloor/n$$, which tends to $$x$$. Thus $$X_n\xrightarrow{d}X$$, while $$\mathbb P(X_n\in\mathbb Q)=1$$ and $$\mathbb P(X\in\mathbb Q)=0$$. The boundary of $$\mathbb Q$$ is all of $$\mathbb R$$, so the continuity-set criterion does not apply.

### Integer-valued laws and the Poisson limit

If $$X_n$$ and $$X$$ are integer-valued, convergence in distribution is equivalent to $$\mathbb P(X_n=k)\to\mathbb P(X=k)$$ for every integer $$k$$. For the forward direction, apply the continuity-set criterion to $$(k-1/2,k+1/2]$$. For the converse, use the probabilities as densities on $$\mathbb Z$$ with counting measure and apply Scheffé's theorem. Thus for integer-valued laws, convergence of every point probability also gives convergence of the probabilities of **all** subsets, uniformly over the subsets.

For example, let $$X_n\sim\operatorname{Bin}(n,p_n)$$ with $$np_n\to\lambda>0$$. For any fixed integer $$k\ge0$$ and sufficiently large $$n$$,

$$
\begin{aligned}
\mathbb P(X_n=k)
&=\frac{(np_n)^k}{k!}
\left(\prod_{j=0}^{k-1}\left(1-\frac jn\right)\right)
(1-p_n)^n(1-p_n)^{-k}\\
&\longrightarrow \frac{\lambda^k}{k!}e^{-\lambda}.
\end{aligned}
$$

The finite product and the last factor tend to $$1$$. Since $$p_n\to0$$ and $$np_n\to\lambda$$, we have $$n\log(1-p_n)\to-\lambda$$, which gives the exponential factor. The limiting values are the probabilities of a Poisson law, so $$X_n\xrightarrow{d}\operatorname{Pois}(\lambda)$$.

## Implications and counterexamples

$$
\begin{array}{ccccc}
\text{Almost surely} & \Longrightarrow & \text{In probability} & \Longrightarrow & \text{In distribution}\\
&&\Uparrow\\
&& L^p\text{ convergence}
\end{array}
$$

Almost-sure convergence and $$L^p$$ convergence are incomparable in general. The following examples give explicit failures of the reverse implications.

### Almost surely, with a persistent mean error

Take $$\Omega=(0,1]$$ with Lebesgue probability measure and set $$X_n(\omega)=n\mathbf 1_{(0,1/n]}(\omega)$$. At every fixed $$\omega>0$$, we eventually have $$1/n<\omega$$, so $$X_n(\omega)=0$$ from then on. Yet

$$
\mathbb E[\lvert X_n\rvert]=n\cdot\frac1n=1,
\qquad
\mathbb E[\lvert X_n\rvert^p]=n^{p-1}.
$$

The event carrying the error gets rarer while the error on that event grows. This gives convergence to zero almost surely and in probability, with failure of $$L^p$$ convergence for every $$p\ge1$$.

In this example, $$\sup_n\mathbb E[\lvert X_n\rvert]=1$$, yet the family is not uniformly integrable: for every $$K>0$$, taking $$n>K$$ gives $$\mathbb E[\lvert X_n\rvert\mathbf 1_{\{\lvert X_n\rvert>K\}}]=1$$. The example also shows that convergence in distribution can hold while the expectations fail to converge to the expectation of the limit.

Changing the height to $$\sqrt n$$ produces a sequence that converges in mean, since the mean absolute error is $$1/\sqrt n$$. Its mean-square error is always $$1$$. This gives a strict difference between mean and mean-square convergence.

### In every finite mean, with infinitely many errors

For each $$k\ge0$$, split $$[0,1)$$ into the $$2^k$$ intervals

$$
I_{k,j}=[j2^{-k},(j+1)2^{-k}),\qquad 0\le j<2^k.
$$

On $$[0,1)$$ with Lebesgue probability, define $$X_{2^k+j}=\mathbf 1_{I_{k,j}}$$. In each block, exactly one indicator equals $$1$$ at any fixed outcome. For $$n=2^k+j$$ we have $$\mathbb E[\lvert X_n\rvert^p]=2^{-k}\to0$$ for every finite $$p\ge1$$. Yet every outcome has an error of size $$1$$ in each block, and each block with $$k\ge1$$ also has a zero there. Thus the sequence converges to zero in every finite $$L^p$$ and in probability, while its values oscillate along every outcome.

### Same distribution, different values at every outcome

Let $$B$$ take values $$0$$ and $$1$$ with probability $$1/2$$ each. Put $$X_n=B$$ for all $$n$$ and $$X=1-B$$. All $$X_n$$ have the same CDF as $$X$$, so $$X_n\xrightarrow{d}X$$. On the common probability space, $$\lvert X_n-X\rvert=1$$ everywhere, so $$\mathbb P(\lvert X_n-X\rvert>1/2)=1$$ for every $$n$$. In this example the means coincide as well.

## Example — the sample mean

Let $$Y_1,Y_2,\ldots$$ be independent and identically distributed with mean $$m$$ and finite variance $$\sigma^2$$, and put $$\overline Y_n=n^{-1}\sum_{i=1}^n Y_i$$. Then $$\mathbb E[\overline Y_n]=m$$. Independence makes the cross-covariances zero, so

$$
\begin{aligned}
\mathbb E[(\overline Y_n-m)^2]
&=\operatorname{Var}(\overline Y_n)\\
&=\frac{1}{n^2}\sum_{i=1}^{n}\operatorname{Var}(Y_i)\\
&=\frac{\sigma^2}{n}\longrightarrow0.
\end{aligned}
$$

Thus $$\overline Y_n\xrightarrow{L^2}m$$, which gives the weak law $$\overline Y_n\xrightarrow{\mathbb P}m$$ under these assumptions. The strong law gives the almost-sure limit. For $$\sigma>0$$, the central limit theorem describes a different quantity, the rescaled error $$\sqrt n(\overline Y_n-m)/\sigma$$, whose distribution tends to the standard normal law.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
