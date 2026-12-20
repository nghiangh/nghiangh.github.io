---
title: Multinomial Distribution
slug: multinomial-distribution
topics: [statistics]
order: 27
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A quality-control system classifies each inspected item as accepted, requiring rework, or rejected. If the items are independent and share the same category probabilities, the multinomial distribution gives the joint law of the three counts in a batch. The [binomial distribution]({{ '/writing/statistics/binomial-distribution/' | relative_url }}) gives the count for any one category. The multinomial law describes how all the counts vary together while their sum remains fixed.

## Categorical trials and count vectors

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Multinomial distribution)</p>

Let $$k\ge2$$ and let $$\boldsymbol p=(p_1,\ldots,p_k)^\mathsf T$$ satisfy $$p_i\ge0$$ and $$\sum_{i=1}^k p_i=1$$. A categorical trial $$X$$ takes exactly one value in $$\{1,\ldots,k\}$$, with $$\mathbb P(X=i)=p_i$$. For $$n\ge0$$, let $$X_1,\ldots,X_n$$ be IID copies of $$X$$ and put

$$
Y_i=\sum_{s=1}^n\mathbf 1_{\{X_s=i\}},\qquad
\boldsymbol Y=(Y_1,\ldots,Y_k)^\mathsf T.
$$

Then $$\boldsymbol Y$$ has the **multinomial distribution** with parameters $$n$$ and $$\boldsymbol p$$, written $$\boldsymbol Y\sim\operatorname{Mult}(n,\boldsymbol p)$$. The counts satisfy $$\sum_{i=1}^k Y_i=n$$ because each trial contributes one to exactly one coordinate.

</div>

When $$n=0$$ the count vector is zero. If $$p_i=0$$, then $$Y_i=0$$ almost surely, since none of the finitely many trials can take category $$i$$ with positive probability. When $$k=2$$, the vector is $$(Y_1,n-Y_1)^\mathsf T$$ with $$Y_1\sim\operatorname{Bin}(n,p_1)$$. For comparison, the [negative binomial distribution]({{ '/writing/statistics/negative-binomial-distribution/' | relative_url }}) fixes a success target and uses a random number of trials.

## Joint probability mass function

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Multinomial probability mass function)</p>

For nonnegative integers $$y_1,\ldots,y_k$$ with $$\sum_{i=1}^k y_i=n$$,

$$
\mathbb P(\boldsymbol Y=\boldsymbol y)
=\binom{n}{y_1,\ldots,y_k}\prod_{i=1}^k p_i^{y_i},
\qquad
\binom{n}{y_1,\ldots,y_k}=\frac{n!}{\prod_{i=1}^k y_i!}.
$$

Use $$0^0=1$$ when a zero-probability category has count zero. Every vector outside the indicated set has mass zero.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix a valid count vector $$\boldsymbol y$$. To construct an ordered sequence with these counts, choose $$y_1$$ of the $$n$$ positions for category one. From the remaining $$n-y_1$$ positions, choose $$y_2$$ for category two, and continue until all positions are assigned. The number of choices is

$$
\prod_{i=1}^k\binom{n-\sum_{j<i}y_j}{y_i}
=\prod_{i=1}^k
\frac{(n-\sum_{j<i}y_j)!}{y_i!(n-\sum_{j\le i}y_j)!}
=\frac{n!}{\prod_{i=1}^k y_i!}.
$$

The factorial of the number of unused positions cancels between successive factors, with $$0!=1$$ at the end. Each ordered sequence has probability $$\prod_i p_i^{y_i}$$ by independence. Distinct sequences define disjoint events, and their union is $$\{\boldsymbol Y=\boldsymbol y\}$$. Adding their probabilities gives the formula.

The same count is the coefficient of $$\prod_i z_i^{y_i}$$ in $$(z_1+\cdots+z_k)^n$$. Setting $$z_i=p_i$$ in this expansion shows that the masses sum to $$(p_1+\cdots+p_k)^n=1$$.

</details>

**Example.** Suppose acceptance, rework, and rejection have probabilities $$1/2$$, $$1/3$$, and $$1/6$$, respectively. The probability that four items give two acceptances, one rework, and one rejection is

$$
\frac{4!}{2!\,1!\,1!}\left(\frac12\right)^2
\left(\frac13\right)\left(\frac16\right)=\frac16.
$$

## Marginal distributions and grouping categories

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Grouping multinomial counts)</p>

Let $$A_1,\ldots,A_m$$ be a partition of $$\{1,\ldots,k\}$$ into $$m\ge2$$ nonempty groups. Define $$Z_j=\sum_{i\in A_j}Y_i$$ and $$q_j=\sum_{i\in A_j}p_i$$. Then

$$
(Z_1,\ldots,Z_m)^\mathsf T\sim\operatorname{Mult}\bigl(n,(q_1,\ldots,q_m)^\mathsf T\bigr).
$$

In particular, for any subset $$A\subseteq\{1,\ldots,k\}$$,

$$
\sum_{i\in A}Y_i\sim\operatorname{Bin}\left(n,\sum_{i\in A}p_i\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For each trial $$s$$, define its group label $$J_s$$ by $$J_s=j$$ exactly when $$X_s\in A_j$$. The categories in $$A_j$$ are disjoint outcomes, so $$\mathbb P(J_s=j)=\sum_{i\in A_j}p_i=q_j$$. For any labels $$j_1,\ldots,j_n$$, independence of the original trials gives

$$
\mathbb P(J_1=j_1,\ldots,J_n=j_n)
=\mathbb P\left(\bigcap_{s=1}^n\{X_s\in A_{j_s}\}\right)
=\prod_{s=1}^n q_{j_s}.
$$

Thus the group labels are IID categorical trials. Their count for label $$j$$ is precisely $$Z_j$$, so the grouped vector has the stated law. For a nonempty proper subset $$A$$, grouping into $$A$$ and its complement gives the binomial statement. For the empty subset and the full set, the sums are constant at zero and $$n$$, respectively, matching the binomial endpoints.

</details>

In particular, $$Y_i\sim\operatorname{Bin}(n,p_i)$$. To obtain a joint marginal for several selected counts, keep their categories as singletons and combine all remaining categories into one group. The remaining group count is fixed once the selected counts are given.

## Conditional distribution given some counts

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Conditional multinomial distribution)</p>

Let $$A,B$$ partition $$\{1,\ldots,k\}$$ into two nonempty sets. Suppose the event $$E=\bigcap_{i\in B}\{Y_i=b_i\}$$ has positive probability. Put $$r=n-\sum_{i\in B}b_i$$ and $$p_A=\sum_{i\in A}p_i$$. If $$p_A>0$$, then given $$E$$, the counts indexed by $$A$$ have a multinomial law with $$r$$ trials and category probabilities $$(p_i/p_A)_{i\in A}$$. In particular, for nonnegative integers $$y_i$$ with $$\sum_{i\in A}y_i=r$$,

$$
\mathbb P\left(\bigcap_{i\in A}\{Y_i=y_i\}\,\middle|\,E\right)
=\frac{r!}{\prod_{i\in A}y_i!}\prod_{i\in A}\left(\frac{p_i}{p_A}\right)^{y_i}.
$$

If $$A$$ has one category, its count is fixed at $$r$$. If $$p_A=0$$, positive probability of $$E$$ forces $$r=0$$ and all counts in $$A$$ are zero.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

On $$E$$, the fixed total of $$n$$ forces the remaining counts to sum to $$r$$. Group all categories in $$A$$ into one category and keep those in $$B$$ separate. The probability of $$E$$ is the mass of the grouped vector at the count $$r$$ for $$A$$ and counts $$b_i$$ for $$i\in B$$. This gives

$$
\mathbb P(E)=\frac{n!}{r!\prod_{i\in B}b_i!}\,p_A^r\prod_{i\in B}p_i^{b_i}.
$$

For a valid vector of remaining counts, the joint mass of those counts together with $$E$$ is

$$
\frac{n!}{\prod_{i\in A}y_i!\prod_{i\in B}b_i!}
\prod_{i\in A}p_i^{y_i}\prod_{i\in B}p_i^{b_i}.
$$

Divide the joint mass by $$\mathbb P(E)$$. The terms involving the observed categories cancel. Since $$\sum_{i\in A}y_i=r$$, the factor $$p_A^{-r}$$ combines with $$\prod_{i\in A}p_i^{y_i}$$ to give $$\prod_{i\in A}(p_i/p_A)^{y_i}$$. This produces the conditional PMF and gives zero mass to configurations with an incorrect sum. If $$p_A=0$$, each count in $$A$$ is zero almost surely, so only $$r=0$$ can occur on an event of positive probability.

</details>

In the inspection example, given exactly one rejection among four items, the three remaining counts are allocated between acceptance and rework with probabilities $$(1/2)/(5/6)=3/5$$ and $$(1/3)/(5/6)=2/5$$. The conditional probability of exactly two acceptances is $$\binom32(3/5)^2(2/5)=54/125$$.

## Mean, variance, and covariance

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (First and second moments)</p>

For $$\boldsymbol Y\sim\operatorname{Mult}(n,\boldsymbol p)$$,

$$
\begin{aligned}
\mathbb E[Y_i]&=np_i,\\
\operatorname{Var}(Y_i)&=np_i(1-p_i),\\
\operatorname{Cov}(Y_i,Y_j)&=-np_ip_j \qquad(i\ne j).
\end{aligned}
$$

Equivalently,

$$
\mathbb E[\boldsymbol Y]=n\boldsymbol p,\qquad
\operatorname{Cov}(\boldsymbol Y)
=n\left(\operatorname{diag}(\boldsymbol p)-\boldsymbol p\boldsymbol p^\mathsf T\right).
$$

For $$i\ne j$$ with both variances positive, the correlation is

$$
\operatorname{Corr}(Y_i,Y_j)
=-\sqrt{\frac{p_ip_j}{(1-p_i)(1-p_j)}}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Write $$I_{si}=\mathbf 1_{\{X_s=i\}}$$, so $$Y_i=\sum_{s=1}^n I_{si}$$. Each indicator has mean $$p_i$$ and variance $$p_i(1-p_i)$$. For fixed $$i$$, indicators from distinct trials are independent. Linearity of expectation and additivity of variance therefore give the first two formulas.

For $$i\ne j$$, bilinearity of covariance gives

$$
\operatorname{Cov}(Y_i,Y_j)
=\sum_{s=1}^n\sum_{t=1}^n\operatorname{Cov}(I_{si},I_{tj}).
$$

If $$s\ne t$$, the indicators depend on independent trials, so their covariance is zero. If $$s=t$$, one trial cannot land in both categories, so $$I_{si}I_{sj}=0$$ and

$$
\operatorname{Cov}(I_{si},I_{sj})
=\mathbb E[I_{si}I_{sj}]-\mathbb E[I_{si}]\mathbb E[I_{sj}]
=-p_ip_j.
$$

There are $$n$$ such pairs of trial indices, giving $$-np_ip_j$$. Assembling the diagonal and off-diagonal entries gives the matrix formula. Dividing the covariance by the product of the standard deviations yields the correlation when both variances are positive.

</details>

The covariance matrix is singular because the total count is fixed. In fact, with $$\mathbf 1=(1,\ldots,1)^\mathsf T$$, we have $$\operatorname{diag}(\boldsymbol p)\mathbf 1=\boldsymbol p$$ and $$\boldsymbol p^\mathsf T\mathbf 1=1$$, so $$\operatorname{Cov}(\boldsymbol Y)\mathbf 1=\boldsymbol 0$$. For two categories of positive probability and $$n>0$$, $$Y_2=n-Y_1$$ gives correlation $$-1$$.

## Joint generating functions and factorial moments

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Joint PGF, MGF, and characteristic function)</p>

For $$\boldsymbol z\in\mathbb C^k$$ and $$\boldsymbol t\in\mathbb R^k$$,

$$
\begin{aligned}
G_{\boldsymbol Y}(\boldsymbol z)
&=\mathbb E\left[\prod_{i=1}^k z_i^{Y_i}\right]
=\left(\sum_{i=1}^k p_i z_i\right)^n,\\
M_{\boldsymbol Y}(\boldsymbol t)
&=\mathbb E[e^{\boldsymbol t^\mathsf T\boldsymbol Y}]
=\left(\sum_{i=1}^k p_i e^{t_i}\right)^n,\\
\varphi_{\boldsymbol Y}(\boldsymbol t)
&=\mathbb E[e^{\mathrm i\boldsymbol t^\mathsf T\boldsymbol Y}]
=\left(\sum_{i=1}^k p_i e^{\mathrm i t_i}\right)^n.
\end{aligned}
$$

When $$n=0$$ all three transforms are identically one, and zero powers in the PGF are one.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

For one trial $$X_s$$, the product $$\prod_{i=1}^k z_i^{I_{si}}$$ is $$z_{X_s}$$ because exactly one indicator is one. Multiplying over the $$n$$ trials and comparing exponents gives

$$
\prod_{i=1}^k z_i^{Y_i}=\prod_{s=1}^n z_{X_s}.
$$

The product is integrable for every finite complex vector $$\boldsymbol z$$ because it has finitely many possible values. The variables $$z_{X_s}$$ are independent, and each has mean $$\sum_{i=1}^k p_i z_i$$. Taking expectations gives the stated polynomial. Substituting $$z_i=e^{t_i}$$ produces the MGF, and substituting $$z_i=e^{\mathrm i t_i}$$ produces the characteristic function. For $$n=0$$, the empty product equals one.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Corollary</span> (Mixed factorial moments)</p>

For nonnegative integers $$a_1,\ldots,a_k$$, set $$a=\sum_{i=1}^k a_i$$. With $$(x)_b=x(x-1)\cdots(x-b+1)$$ and $$(x)_0=1$$,

$$
\mathbb E\left[\prod_{i=1}^k(Y_i)_{a_i}\right]
=(n)_a\prod_{i=1}^k p_i^{a_i}.
$$

In particular, if $$a>n$$ the expectation is zero.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Differentiate the PGF $$a_i$$ times with respect to $$z_i$$ for each $$i$$. The expectation is a finite sum, so differentiation can be taken term by term. Each factor $$z_i^{Y_i}$$ contributes $$(Y_i)_{a_i}$$ when evaluated at $$z_i=1$$, with derivative zero whenever $$Y_i<a_i$$. Thus the mixed derivative at $$\boldsymbol z=\mathbf 1$$ is the factorial moment on the left.

For $$a\le n$$, differentiating the polynomial closed form $$a$$ times reduces its power from $$n$$ to $$n-a$$ and contributes the product $$n(n-1)\cdots(n-a+1)$$. Each derivative with respect to $$z_i$$ also contributes a factor $$p_i$$. At $$\boldsymbol z=\mathbf 1$$ the remaining power equals $$(\sum_i p_i)^{n-a}=1$$, giving the formula. When $$a>n$$, the polynomial has total degree $$n$$, so the derivative vanishes, in agreement with $$(n)_a=0$$.

</details>

## References

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
