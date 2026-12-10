---
title: Law of Large Numbers
slug: law-of-large-numbers
topics: [probability]
order: 100
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

The law of large numbers describes how the average of repeated observations approaches the population mean. The weak law controls the probability of an error at sample size $$n$$. The strong law gives convergence along almost every infinite sample. Limits of events and the Borel–Cantelli lemmas provide a way to pass from probability bounds to statements about those infinite samples.

Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space and $$\mathbf 1_A$$ denotes the indicator of $$A\in\mathcal F$$. For the different modes of convergence used below, see [Convergence of Random Variables]({{ '/writing/convergence-of-random-variables/' | relative_url }}).

## Limits of sequences of events

### Increasing and decreasing sequences

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Monotone sequences of events)</p>

An event sequence $$(A_n)_{n\ge1}$$ is **increasing** if $$A_n\subseteq A_{n+1}$$ for every $$n\ge1$$. Its limit is the union. It is **decreasing** if $$A_{n+1}\subseteq A_n$$ for every $$n\ge1$$. Its limit is the intersection. We write

$$
\begin{aligned}
A_n\uparrow A &\iff A_n\subseteq A_{n+1}\ \text{for all }n,\qquad A=\bigcup_{n\ge1}A_n,\\
A_n\downarrow A &\iff A_{n+1}\subseteq A_n\ \text{for all }n,\qquad A=\bigcap_{n\ge1}A_n.
\end{aligned}
$$

</div>

If $$A_n$$ increases, then an outcome in $$A$$ enters some $$A_m$$ and remains in every later $$A_n$$. An outcome outside $$A$$ never enters. If $$A_n$$ decreases, then an outcome in $$A$$ belongs to every $$A_n$$. An outcome outside $$A$$ is missing from some $$A_m$$ and stays outside from that index onward. Thus $$\mathbf 1_{A_n}(\omega)$$ increases or decreases to $$\mathbf 1_A(\omega)$$ at every outcome.

On $$[0,1]$$, the events $$[0,1-1/n]$$ increase to $$[0,1)$$, and the events $$[0,1/n]$$ decrease to $$\{0\}$$. Under Lebesgue probability their probabilities tend to $$1$$ and $$0$$, respectively.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Continuity of probability)</p>

If $$A_n\uparrow A$$, so the events increase and $$A=\bigcup_n A_n$$, then $$\mathbb P(A_n)\uparrow\mathbb P(A)$$. If $$A_n\downarrow A$$, so the events decrease and $$A=\bigcap_n A_n$$, then $$\mathbb P(A_n)\downarrow\mathbb P(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

1. In the increasing case, let $$C_1=A_1$$ and $$C_j=A_j\setminus A_{j-1}$$ for $$j\ge2$$. The $$C_j$$ are disjoint, $$A_n=\bigcup_{j=1}^n C_j$$, and $$A=\bigcup_{j\ge1}C_j$$. Countable additivity gives

   $$
   \mathbb P(A)=\sum_{j=1}^{\infty}\mathbb P(C_j)
   =\lim_{n\to\infty}\sum_{j=1}^n\mathbb P(C_j)
   =\lim_{n\to\infty}\mathbb P(A_n).
   $$

2. In the decreasing case, $$A_n^c\uparrow A^c$$. Apply the first part and use $$\mathbb P(A_n)=1-\mathbb P(A_n^c)$$.

</details>

### Cumulative unions and intersections

Given any sequence of events $$(A_n)$$, define the union and intersection of the first $$N$$ events by

$$
C_N=\bigcup_{n=1}^N A_n,\qquad D_N=\bigcap_{n=1}^N A_n.
$$

Since $$C_{N+1}=C_N\cup A_{N+1}$$ and $$D_{N+1}=D_N\cap A_{N+1}$$, the first sequence increases and the second decreases. An outcome lies in some $$C_N$$ exactly when it lies in at least one $$A_n$$. It lies in every $$D_N$$ exactly when it lies in every $$A_n$$. Thus continuity of probability gives

$$
\begin{aligned}
C_N\uparrow \bigcup_{n\ge1}A_n
&\qquad\Longrightarrow\qquad \lim_{N\to\infty}\mathbb P(C_N)=\mathbb P\Bigl(\bigcup_{n\ge1}A_n\Bigr),\\
D_N\downarrow \bigcap_{n\ge1}A_n
&\qquad\Longrightarrow\qquad \lim_{N\to\infty}\mathbb P(D_N)=\mathbb P\Bigl(\bigcap_{n\ge1}A_n\Bigr).
\end{aligned}
$$

### Tail unions, tail intersections, and event limits

For the same sequence, now use the events from $$N$$ onward:

$$
U_N=\bigcup_{n\ge N}A_n,\qquad V_N=\bigcap_{n\ge N}A_n.
$$

The identities $$U_N=A_N\cup U_{N+1}$$ and $$V_N=A_N\cap V_{N+1}$$ give $$U_{N+1}\subseteq U_N$$ and $$V_N\subseteq V_{N+1}$$. Their monotone limits give the two standard limits of an event sequence.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Limit superior, limit inferior, and convergence of events)</p>

Using the tail unions and tail intersections, define

$$
\begin{aligned}
\limsup_{n\to\infty}A_n
&=\bigcap_{N=1}^{\infty}\bigcup_{n\ge N}A_n,\\
\liminf_{n\to\infty}A_n
&=\bigcup_{N=1}^{\infty}\bigcap_{n\ge N}A_n.
\end{aligned}
$$

We write $$A_n\to A$$ if $$\liminf_n A_n=\limsup_n A_n=A$$.

</div>

- $$\omega\in\limsup_n A_n$$ means $$\forall N\ge1,\ \exists n\ge N:\omega\in A_n$$. The outcome belongs to infinitely many $$A_n$$.
- $$\omega\in\liminf_n A_n$$ means $$\exists N\ge1,\ \forall n\ge N:\omega\in A_n$$. The outcome belongs to every sufficiently late $$A_n$$.

The definitions give $$\liminf_n A_n\subseteq\limsup_n A_n$$. The indicators $$\mathbf 1_{A_n}(\omega)$$ have numerical lower and upper limits equal to $$\mathbf 1_{\liminf_n A_n}(\omega)$$ and $$\mathbf 1_{\limsup_n A_n}(\omega)$$, respectively. Thus $$A_n\to A$$ exactly when $$\mathbf 1_{A_n}(\omega)\to\mathbf 1_A(\omega)$$ at every outcome. For example, on $$[0,1]$$ the events $$A_n=(0,1/n)$$ decrease to $$\varnothing$$, while the events $$B_n$$ alternating between $$[0,1/2]$$ and $$(1/2,1]$$ have lower limit $$\varnothing$$ and upper limit $$[0,1]$$.

By continuity of probability applied to these monotone sequences,

$$
\mathbb P(\limsup_n A_n)=\lim_{N\to\infty}\mathbb P(U_N),
\qquad
\mathbb P(\liminf_n A_n)=\lim_{N\to\infty}\mathbb P(V_N).
$$

Since $$V_N\subseteq A_N\subseteq U_N$$, we also have

$$
\mathbb P(\liminf_n A_n)
\le\liminf_n\mathbb P(A_n)
\le\limsup_n\mathbb P(A_n)
\le\mathbb P(\limsup_n A_n).
$$

In particular, $$A_n\to A$$ implies $$\mathbb P(A_n)\to\mathbb P(A)$$. Convergence of the probabilities alone allows the events to alternate, as in the example of $$B_n$$ above under Lebesgue probability.

### Unions and intersections of convergent sequences

If $$A_n\to A$$ and $$B_n\to B$$, then $$A_n\cup B_n\to A\cup B$$ and $$A_n\cap B_n\to A\cap B$$. For a fixed outcome, membership in each sequence eventually agrees with membership in its limit. Taking the larger of the two indices gives simultaneous agreement, so membership in both the union and the intersection also stabilizes. The same argument works for any finite number of sequences.

For countably many sequences, the index needed for stabilization can grow without bound. For example, let $$A_{j,n}=\Omega$$ when $$j=n$$ and $$A_{j,n}=\varnothing$$ otherwise. For each fixed $$j$$, $$A_{j,n}\to\varnothing$$ as $$n\to\infty$$, while $$\bigcup_{j\ge1}A_{j,n}=\Omega$$ at every $$n$$. Taking complements gives the corresponding failure for countable intersections.

## The Borel–Cantelli lemmas

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Lemma</span> (First Borel–Cantelli lemma)</p>

If $$\sum_{n=1}^{\infty}\mathbb P(A_n)<\infty$$, then $$\mathbb P(\limsup_n A_n)=0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For each $$N$$, $$\mathbb P(U_N)\le\sum_{n\ge N}\mathbb P(A_n)$$ by the union bound. The tail sum tends to zero, so continuity from above gives $$\mathbb P(\limsup_n A_n)=\lim_N\mathbb P(U_N)=0$$. The proof applies to dependent events as well.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Lemma</span> (Second Borel–Cantelli lemma)</p>

If the $$A_n$$ are mutually independent and $$\sum_{n=1}^{\infty}\mathbb P(A_n)=\infty$$, then $$\mathbb P(\limsup_n A_n)=1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix $$N$$. The complements are also mutually independent. For every $$M\ge N$$, independence and $$1-t\le e^{-t}$$ for $$t\in[0,1]$$ give

$$
\begin{aligned}
\mathbb P\Bigl(\bigcap_{n=N}^M A_n^c\Bigr)
&=\prod_{n=N}^M(1-\mathbb P(A_n))\\
&\le \exp\Bigl(-\sum_{n=N}^M\mathbb P(A_n)\Bigr).
\end{aligned}
$$

As $$M\to\infty$$ the partial sums diverge, so continuity from above gives $$\mathbb P(\bigcap_{n\ge N}A_n^c)=0$$. Taking the union over all $$N$$ shows that the event on which only finitely many $$A_n$$ occur has probability zero. Its complement is $$\limsup_n A_n$$.

</details>

Independence matters for the second lemma. On $$(0,1]$$ with Lebesgue probability, let $$A_n=(0,1/n]$$. Then $$\sum_n\mathbb P(A_n)=\sum_n1/n=\infty$$, but the events are nested and decrease to $$\varnothing$$, so $$\mathbb P(\limsup_n A_n)=0$$.

For random variables $$Z_n$$ and $$Z$$ on the same space, the first lemma yields a useful test. If $$\sum_n\mathbb P(\lvert Z_n-Z\rvert>1/j)<\infty$$ for every integer $$j\ge1$$, then each event

$$
\limsup_{n\to\infty}\{\lvert Z_n-Z\rvert>1/j\}
$$

has probability zero. Outside the union of these null events, each tolerance $$1/j$$ is exceeded only finitely often. Therefore $$Z_n\to Z$$ almost surely.

## The sample mean and the weak law

Let $$(X_i)_{i\ge1}$$ be a sequence of independent, identically distributed (IID) real-valued random variables. For each $$n\ge1$$ define the partial sum and sample mean by

$$
S_n=\sum_{i=1}^n X_i,\qquad M_n=\frac{S_n}{n}.
$$

Assume first that $$\mu=\mathbb E[X_1]$$ and $$\sigma^2=\operatorname{Var}(X_1)<\infty$$, with finite second moment. By linearity,

$$
\mathbb E[M_n]=\frac1n\sum_{i=1}^n\mathbb E[X_i]=\mu.
$$

Put $$Y_i=X_i-\mu$$. For distinct $$i,j$$, $$\mathbb E[Y_iY_j]=\mathbb E[Y_i]\mathbb E[Y_j]=0$$ by independence. Expanding the square then gives

$$
\begin{aligned}
\mathbb E[(M_n-\mu)^2]
&=\frac{1}{n^2}\mathbb E\left[\left(\sum_{i=1}^nY_i\right)^2\right]\\
&=\frac{1}{n^2}\left(\sum_{i=1}^n\mathbb E[Y_i^2]
+2\sum_{1\le i<j\le n}\mathbb E[Y_iY_j]\right)\\
&=\frac{\sigma^2}{n}.
\end{aligned}
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Weak law of large numbers)</p>

For an IID sequence with $$\mathbb E[\lvert X_1\rvert]<\infty$$, $$M_n\xrightarrow{\mathbb P}\mu$$. Under the additional assumption $$\mathbb E[X_1^2]<\infty$$, we also have $$M_n\xrightarrow{L^2}\mu$$ and, for every $$\varepsilon>0$$,

$$
\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)\le\frac{\sigma^2}{n\varepsilon^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

In the case of finite second moment, since $$\mathbb E[M_n]=\mu$$, the mean-square error computed above is $$\operatorname{Var}(M_n)=\sigma^2/n$$. It tends to zero, giving $$M_n\xrightarrow{L^2}\mu$$. For each fixed $$\varepsilon>0$$, apply [Chebyshev's inequality]({{ '/writing/expectation/#chebyshevs-inequality' | relative_url }}) to $$M_n$$:

$$
0\le\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)
\le\frac{\operatorname{Var}(M_n)}{\varepsilon^2}
=\frac{\sigma^2}{n\varepsilon^2}
\longrightarrow0.
$$

This is precisely $$M_n\xrightarrow{\mathbb P}\mu$$.

For a shallower condition that we do not have finite second moment but finite first absolute moment, the demonstration is more natural and we will revisit this proof in the studies of martingale.

<!-- In a more complicated case that we do not have finite second moment but finite first absolute moment, for $$K>0$$, put $$X_i^{(K)}=X_i\mathbf 1_{\{\lvert X_i\rvert\le K\}}$$, $$R_i^{(K)}=X_i-X_i^{(K)}$$, and $$\mu_K=\mathbb E[X_1^{(K)}]$$. Write $$M_n^{(K)}$$ and $$\overline R_n^{(K)}$$ for the averages of the two sequences. If $$r_K=\mathbb E[\lvert R_1^{(K)}\rvert]$$, then

$$
\lvert\mu-\mu_K\rvert\le r_K,\qquad
\mathbb E[\lvert\overline R_n^{(K)}\rvert]\le r_K.
$$

Integrability gives $$r_K\to0$$ as $$K\to\infty$$ by dominated convergence. Fix $$\varepsilon>0$$ and choose any sufficiently large $$K$$ with $$r_K\le\varepsilon/3$$. The triangle inequality, followed by Markov's inequality for the remainder, gives

$$
\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)
\le \mathbb P(\lvert M_n^{(K)}-\mu_K\rvert>\varepsilon/3)
+\frac{3r_K}{\varepsilon}.
$$

For each fixed $$K$$, the truncated variables remain IID and bounded. By the finite-second-moment case, the first probability tends to zero. Thus the upper limit as $$n\to\infty$$ is at most $$3r_K/\varepsilon$$ for every sufficiently large $$K$$. Sending $$K\to\infty$$ proves the weak law. -->

</details>

## The strong law

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Strong law of large numbers with a finite second moment)</p>

If the $$X_i$$ are IID and $$\mathbb E[X_1^2]<\infty$$, then

$$
\mathbb P\left(\left\{\omega:\lim_{n\to\infty}M_n(\omega)=\mu\right\}\right)=1.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

<!-- 1. **Work first along square indices.**  -->

For every $$\varepsilon>0$$, Chebyshev's inequality gives

$$
\sum_{k=1}^{\infty}\mathbb P(\lvert M_{k^2}-\mu\rvert>\varepsilon)
\le \frac{\sigma^2}{\varepsilon^2}\sum_{k=1}^{\infty}\frac{1}{k^2}
<\infty.
$$

For each integer $$j\ge1$$, the first Borel–Cantelli lemma gives

$$
\mathbb P\left(\limsup_{k\to\infty}\{\lvert M_{k^2}-\mu\rvert>1/j\}\right)=0.
$$

Outside the countable union of these null events, each threshold $$1/j$$ is exceeded at most finitely often. Given any $$\varepsilon>0$$, choose $$j$$ so that $$1/j<\varepsilon$$. All sufficiently late errors are then below $$\varepsilon$$, so $$M_{k^2}\to\mu$$ almost surely. When $$\sigma^2>0$$ the original Chebyshev bounds at consecutive indices form a divergent multiple of $$\sum_n1/n$$. Square indices give the summable series $$\sum_k1/k^2$$.

<!-- 2. **Fill the gaps for nonnegative observations.** Suppose $$X_1\ge0$$ almost surely. Since the sequence is countable, all $$X_i\ge0$$ simultaneously on an event of probability one. On that event the partial sums are nondecreasing. For $$k=\lfloor\sqrt n\rfloor$$, we have $$k^2\le n<(k+1)^2$$, so

   $$
   S_{k^2}\le S_n\le S_{(k+1)^2}.
   $$

   Nonnegativity and the bounds on the denominators give

   $$
   \frac{k^2}{(k+1)^2}\,M_{k^2}
   =\frac{S_{k^2}}{(k+1)^2}
   \le M_n
   \le\frac{S_{(k+1)^2}}{k^2}
   =\frac{(k+1)^2}{k^2}\,M_{(k+1)^2}.
   $$

   Both factors multiplying the square-index means tend to $$1$$. On the event where the square-index means converge, both outer expressions tend to $$\mu$$. The squeeze theorem gives $$M_n\to\mu$$.

3. **Handle signed observations.** Write $$X_i=X_i^+-X_i^-$$ with $$X_i^+=\max\{X_i,0\}$$ and $$X_i^-=\max\{-X_i,0\}$$. Each of the two sequences is IID, nonnegative, and has a finite second moment because $$0\le X_i^\pm\le\lvert X_i\rvert$$. Apply step 2 to each sequence. On the intersection of their two probability-one events,

   $$
   M_n=\frac1n\sum_{i=1}^n X_i^+-\frac1n\sum_{i=1}^n X_i^-
   \longrightarrow \mathbb E[X_1^+]-\mathbb E[X_1^-]=\mu.
   $$ -->

</details>

<!-- <div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Strong law of large numbers for integrable IID observations)</p>

If the $$X_i$$ are IID and $$\mathbb E[\lvert X_1\rvert]<\infty$$, then $$M_n\xrightarrow{\mathrm{a.s.}}\mathbb E[X_1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof using truncation and Borel–Cantelli</summary>

1. **Truncate at dyadic sample sizes.** For $$k\ge1$$, set $$N_k=2^k$$, $$Y_{i,k}=X_i\mathbf 1_{\{\lvert X_i\rvert\le N_k\}}$$, and $$\mu_k=\mathbb E[Y_{1,k}]$$. Dominated convergence gives $$\mu_k\to\mu$$. For any $$x\ge0$$, $$\sum_{k\ge1}N_k\mathbf 1_{\{x>N_k\}}\le2x$$, by summing the powers of two below $$x$$. With the union bound and Tonelli's theorem this gives

   $$
   \begin{aligned}
   \sum_{k\ge1}\mathbb P\left(\max_{1\le i\le N_k}\lvert X_i\rvert>N_k\right)
   &\le\sum_{k\ge1}N_k\,\mathbb P(\lvert X_1\rvert>N_k)\\
   &\le2\,\mathbb E[\lvert X_1\rvert]<\infty.
   \end{aligned}
   $$

   The first Borel–Cantelli lemma ensures that, almost surely, $$Y_{i,k}=X_i$$ for every $$i\le N_k$$ once $$k$$ is large enough.

2. **Control all partial sums up to $$N_k$$.** Write $$T_{j,k}=\sum_{i=1}^{j}(Y_{i,k}-\mu_k)$$. For $$t>0$$ let $$E_j$$ be the event that $$\lvert T_{j,k}\rvert\ge t$$ for the first time at $$j$$. The events are disjoint. Since $$E_j$$ and $$T_{j,k}$$ depend only on the first $$j$$ observations and the remaining centered sum has mean zero and is independent of them, expanding the square gives

   $$
   \mathbb E[T_{N_k,k}^2\mathbf 1_{E_j}]
   \ge\mathbb E[T_{j,k}^2\mathbf 1_{E_j}]
   \ge t^2\mathbb P(E_j).
   $$

   Summing over $$j$$ gives Kolmogorov's maximal inequality in this setting. With $$t=\varepsilon N_k$$ and $$\mathbb E[T_{N_k,k}^2]=N_k\operatorname{Var}(Y_{1,k})$$, it yields

   $$
   \mathbb P\left(\max_{1\le j\le N_k}\lvert T_{j,k}\rvert\ge\varepsilon N_k\right)
   \le \frac{\mathbb E[X_1^2\mathbf 1_{\{\lvert X_1\rvert\le N_k\}}]}{\varepsilon^2N_k}.
   $$

3. **Sum the probability bounds.** For $$x>0$$, the geometric series gives $$\sum_{k\ge1}N_k^{-1}\mathbf 1_{\{x\le N_k\}}\le2/x$$. Multiplying by $$x^2$$ and using Tonelli's theorem shows that the sum of the bounds in step 2 is at most $$2\,\mathbb E[\lvert X_1\rvert]/\varepsilon^2$$. Apply the first Borel–Cantelli lemma for each $$\varepsilon=1/j$$. On an event of probability one,

   $$
   \frac{1}{N_k}\max_{1\le j\le N_k}\lvert T_{j,k}\rvert\longrightarrow0.
   $$

4. **Recover the original averages.** For every sufficiently large $$n$$ choose $$k$$ so that $$N_k/2<n\le N_k$$. On the intersection of the probability-one events from steps 1 and 3,

   $$
   \lvert M_n-\mu\rvert
   \le \frac{1}{n}\lvert T_{n,k}\rvert+\lvert\mu_k-\mu\rvert
   \le\frac{2}{N_k}\max_{1\le j\le N_k}\lvert T_{j,k}\rvert+\lvert\mu_k-\mu\rvert.
   $$

   Both terms tend to zero as $$n\to\infty$$ because $$k\to\infty$$.

</details> -->

## Applications

### Relative frequency and empirical probability

Fix a Borel set $$B\subseteq\mathbb R$$ and write $$p=\mathbb P(X_1\in B)$$. The variables $$I_i=\mathbf 1_{\{X_i\in B\}}$$ are IID Bernoulli with mean $$p$$ and variance $$p(1-p)$$. Their sample mean is the observed fraction of values in $$B$$:

$$
\widehat p_n(B)=\frac1n\sum_{i=1}^n I_i.
$$

Consequently, $$\mathbb E[\widehat p_n(B)]=p$$, $$\operatorname{Var}(\widehat p_n(B))=p(1-p)/n$$, and $$\widehat p_n(B)\to p$$ almost surely. For instance, with $$B=\{1\}$$ and Bernoulli observations, this is convergence of the relative frequency of success.

### Empirical cumulative distribution function

For each $$x\in\mathbb R$$, take $$B=(-\infty,x]$$. Then

$$
F_n(x)=\frac1n\sum_{i=1}^n\mathbf 1_{\{X_i\le x\}},
\qquad
F(x)=\mathbb P(X_1\le x).
$$

For every fixed $$x$$, the strong law for the indicators gives $$F_n(x)\to F(x)$$ almost surely. To obtain convergence simultaneously at all $$x$$, take the countable intersection of the probability-one events for all rational thresholds and all discontinuity points of $$F$$. On this intersection, if $$x$$ is a continuity point, choose rationals $$a<x<b$$. Monotonicity gives $$F_n(a)\le F_n(x)\le F_n(b)$$. First let $$n\to\infty$$ in the lower and upper bounds, then let $$a\uparrow x$$ and $$b\downarrow x$$. Both bounds tend to $$F(x)$$. At the discontinuities, convergence already holds on the chosen event.

## References

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
