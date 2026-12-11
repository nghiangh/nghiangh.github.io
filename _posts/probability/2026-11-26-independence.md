---
title: Independence
slug: independence
topics: [probability]
order: 140
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Learning the result of one fair coin toss leaves the probability of heads on a separate, independently performed toss unchanged. By contrast, drawing a card changes the composition of the deck for the next draw if the card is kept out. Independence makes this distinction precise through a product rule for probabilities. Throughout, $$(\Omega,\mathcal F,\mathbb P)$$ is a probability space.

## Independence of events

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Independence of two events)</p>

Events $$A,B\in\mathcal F$$ are independent if

$$
\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B).
$$

</div>

If $$\mathbb P(B)>0$$, dividing this identity by $$\mathbb P(B)$$ shows that independence is equivalent to $$\mathbb P(A\mid B)=\mathbb P(A)$$. The roles can be exchanged when $$\mathbb P(A)>0$$. The product definition also applies to events of probability zero.

Disjoint events with positive probabilities are dependent. Their intersection has probability zero, while the product of their probabilities is positive. In contrast, independence is compatible with overlap: independent events of positive probability have an intersection of positive probability.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (Complements and events of probability zero or one)</p>

If $$A$$ and $$B$$ are independent, then $$A^c$$ and $$B$$, $$A$$ and $$B^c$$, and $$A^c$$ and $$B^c$$ are independent. If $$\mathbb P(A)\in\{0,1\}$$, then $$A$$ is independent of every event. An event is independent of itself exactly when its probability is zero or one.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The disjoint decomposition of $$B$$ into $$A\cap B$$ and $$A^c\cap B$$ gives

$$
\mathbb P(A^c\cap B)=\mathbb P(B)-\mathbb P(A\cap B)
=(1-\mathbb P(A))\mathbb P(B)=\mathbb P(A^c)\mathbb P(B).
$$

Exchanging the roles of the events gives the assertion for $$A$$ and $$B^c$$. Applying the same argument to one of these pairs gives independence of both complements.

If $$\mathbb P(A)=0$$, both sides of the product rule vanish for any $$B$$. If $$\mathbb P(A)=1$$, then $$A^c$$ has probability zero, so $$\mathbb P(A\cap B)=\mathbb P(B)$$. Finally, taking $$B=A$$ makes the independence identity $$\mathbb P(A)=\mathbb P(A)^2$$, whose only solutions in $$[0,1]$$ are zero and one.

</details>

### Pairwise and mutual independence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Independence of a family of events)</p>

An indexed family $$(A_i)_{i\in I}$$ is **mutually independent** if for every finite nonempty $$J\subseteq I$$,

$$
\mathbb P\!\left(\bigcap_{j\in J}A_j\right)
=\prod_{j\in J}\mathbb P(A_j).
$$

It is **pairwise independent** if this identity holds whenever $$J$$ has exactly two distinct indices.

</div>

For three events, mutual independence requires the three pair identities and the triple identity. More generally, for $$n$$ events there are $$2^n-n-1$$ identities involving at least two distinct indices. This counts the conditions in the definition after removing the empty intersection and the singleton cases.

<details class="math-proof" markdown="block">
<summary>Counterexample · Pairwise independence and a dependent triple</summary>

Take two fair, independent bits. Let $$A$$ be the event that the first bit is one, $$B$$ the event that the second bit is one, and $$C$$ the event that the bits agree. Each event has probability $$1/2$$. Each pair has intersection probability $$1/4$$, so the events are pairwise independent. Yet $$A\cap B\cap C$$ occurs at the outcome $$(1,1)$$ and has probability $$1/4$$, whereas $$\mathbb P(A)\mathbb P(B)\mathbb P(C)=1/8$$. Thus the triple is dependent.

</details>

Checking only the full intersection also leaves out conditions. For example, on eight equally likely outcomes take $$A=\{1,2,3,4\}$$, $$B=\{1,2,3,5\}$$ and $$C=\{1,4,6,7\}$$. The full intersection has probability $$1/8$$, equal to the product of the three marginal probabilities, but $$\mathbb P(A\cap B)=3/8$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Complementing members of an independent family)</p>

Suppose $$(A_i)_{i\in I}$$ is independent, and for each $$i$$ let $$B_i$$ be either $$A_i$$ or $$A_i^c$$. Then $$(B_i)_{i\in I}$$ is independent. In particular, for finitely many independent events,

$$
\mathbb P\!\left(\bigcup_{i=1}^n A_i\right)
=1-\prod_{i=1}^n(1-\mathbb P(A_i)).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

It suffices to work with any finite subfamily. Consider replacing just $$A_k$$ by $$A_k^c$$. For a finite set of other indices $$J$$, put $$D=\bigcap_{j\in J} A_j$$, allowing $$D=\Omega$$ when $$J$$ is empty. By independence, $$\mathbb P(D\cap A_k)=\mathbb P(D)\mathbb P(A_k)$$. Subtracting from $$\mathbb P(D)$$ gives $$\mathbb P(D\cap A_k^c)=\mathbb P(D)\mathbb P(A_k^c)$$. All products omitting $$k$$ are unchanged, so the replacement preserves independence. Repeat for each complemented member of the finite subfamily.

By De Morgan's law, the event that none of $$A_1,\ldots,A_n$$ occurs is the intersection of their complements. Its probability is the product of their complementary probabilities by the first result. Subtracting from one gives the union formula.

</details>

## Independent sigma-algebras

A $$\sigma$$-algebra represents a collection of observable events. Independence of two such collections means that every event from one passes the product test with every event from the other.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Independence of sigma-algebras)</p>

A family $$(\mathcal G_i)_{i\in I}$$ of sub-$$\sigma$$-algebras of $$\mathcal F$$ is independent if

$$
\mathbb P\!\left(\bigcap_{j\in J} B_j\right)=\prod_{j\in J}\mathbb P(B_j)
$$

for every finite nonempty $$J\subseteq I$$ and every choice of $$B_j\in\mathcal G_j$$ for $$j\in J$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Checking independence on generating systems)</p>

For each $$i\in I$$, let $$\mathcal P_i$$ be a $$\pi$$-system containing $$\Omega$$ and generating $$\mathcal G_i$$. If the product identity holds for all finite selections with $$B_j\in\mathcal P_j$$, then the $$\sigma$$-algebras $$\mathcal G_i$$ are independent.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix finitely many indices. Hold the selected events in all but one coordinate fixed, and let $$D$$ denote their intersection. In the free coordinate, compare the finite measures $$B\mapsto\mathbb P(B\cap D)$$ and $$B\mapsto \mathbb P(B)\prod_{j\ne i}\mathbb P(B_j)$$. On the generating system in that coordinate, equality is precisely the product assumption. This equality holds at $$\Omega$$ as well, so the measures have equal total mass. The [$$\pi$$–$$\lambda$$ uniqueness argument]({{ '/writing/positive-measure/#λ-systems' | relative_url }}) extends equality to the generated $$\sigma$$-algebra.

Now hold the first event fixed at any value in its full $$\sigma$$-algebra while extending the next coordinate. Equality on the next generating system comes from the extension already proved. Repeating this operation over the finitely many coordinates gives the identity for arbitrary choices from their $$\sigma$$-algebras.

</details>

For an event $$A_i$$, the collection $$\{\Omega,A_i\}$$ is a generating $$\pi$$-system for $$\sigma(A_i)$$. Thus mutual independence of events is equivalent to independence of their generated $$\sigma$$-algebras.

### Grouping independent information

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Independence of disjoint blocks)</p>

Let $$(\mathcal G_i)_{i\in I}$$ be independent and let $$(I_k)_{k\in K}$$ be pairwise disjoint subsets of $$I$$. Then the block $$\sigma$$-algebras $$\mathcal H_k=\sigma(\bigcup_{i\in I_k}\mathcal G_i)$$ are independent.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

In each block, finite intersections of events from its coordinate $$\sigma$$-algebras, including the empty intersection $$\Omega$$, form a generating $$\pi$$-system. Any repeated coordinate within one intersection can be merged because its $$\sigma$$-algebra is closed under intersections. Selecting one such event from each of finitely many blocks gives an intersection involving distinct coordinates across the blocks. Independence of the original $$\mathcal G_i$$ factors its probability into the coordinate probabilities. Factoring within each block identifies this product with the product of the block-event probabilities. The generating-system theorem now gives independence of the $$\mathcal H_k$$.

</details>

## Independence of random variables

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Independent random variables)</p>

Let $$X_i:\Omega\to S_i$$ be measurable into $$(S_i,\mathcal S_i)$$. The family $$(X_i)_{i\in I}$$ is independent if the $$\sigma$$-algebras $$\sigma(X_i)$$ are independent. Equivalently, for every finite nonempty $$J\subseteq I$$ and every choice of $$B_j\in\mathcal S_j$$,

$$
\mathbb P\!\left(\bigcap_{j\in J}\{X_j\in B_j\}\right)
=\prod_{j\in J}\mathbb P(X_j\in B_j).
$$

</div>

In particular, independence of the events $$A_i$$ is exactly independence of their indicator variables $$\mathbf 1_{A_i}$$, since they generate the same $$\sigma$$-algebras. A measurable transformation applied to each independent variable separately preserves independence: every event of the form $$\{g_i(X_i)\in B_i\}$$ is already in $$\sigma(X_i)$$. More generally, measurable functions of disjoint blocks of independent variables are independent by the block theorem. For instance, if $$X_1,X_2,X_3$$ are independent, then $$X_1+X_2$$ and $$X_3^2$$ are independent.

### Product laws, CDFs, and densities

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Theorem</span> (Independence and product laws)</p>

The variables $$X_1,\ldots,X_n$$ are independent if and only if their joint law equals $$\mu_{X_1}\otimes\cdots\otimes\mu_{X_n}$$ on the product $$\sigma$$-algebra. For real-valued coordinates, this is equivalent to the joint CDF factorization

$$
F_{X_1,\ldots,X_n}(x_1,\ldots,x_n)=\prod_{j=1}^n F_{X_j}(x_j)
\qquad\text{for all }(x_1,\ldots,x_n)\in\mathbb R^n.
$$

When the joint law has a density with respect to a product of $$\sigma$$-finite reference measures, independence is equivalent to that density agreeing almost everywhere with the product of the marginal densities. In the discrete case the joint PMF factors at each tuple.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

On a measurable rectangle, the joint law gives the probability of the corresponding intersection of coordinate events. The product law gives the product of the marginal probabilities. Rectangles form a generating $$\pi$$-system, so equality on rectangles gives equality of the two probability measures on the product $$\sigma$$-algebra. Conversely, equality of the measures implies the product identities on all rectangles. Using a whole coordinate space for an omitted coordinate recovers the identities for every subfamily.

For real-valued coordinates, the rectangles $$\prod_j(-\infty,x_j]$$ form a $$\pi$$-system generating the Borel sets of $$\mathbb R^n$$. Equality on these rectangles is exactly the CDF factorization, and again determines the law. For densities, Tonelli's theorem shows that the product of the marginal densities represents the product law. Uniqueness of densities gives the almost-everywhere criterion. For discrete laws, take a rectangle consisting of a single point in each coordinate.

</details>

For two real-valued variables, the product law also gives the [conditional-distribution criterion for independence]({{ '/writing/conditional-expectation/#total-probability-bayes-rule-and-independence' | relative_url }}): the law of $$Y$$ given $$X=x$$ is its marginal law for almost every $$x$$ under the law of $$X$$. Indeed, the constant kernel $$K(x,\cdot)=\mu_Y$$ reconstructs the joint law exactly when the probabilities of all rectangles factor.

### Expectations and covariance

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Corollary</span> (Factorization of expectations)</p>

If $$X_1,\ldots,X_n$$ are independent and each $$g_i(X_i)$$ is integrable, then their product is integrable and

$$
\mathbb E\!\left[\prod_{i=1}^n g_i(X_i)\right]
=\prod_{i=1}^n\mathbb E[g_i(X_i)].
$$

In particular, independent square-integrable variables have covariance zero. For pairwise independent square-integrable $$X_1,\ldots,X_n$$, $$\operatorname{Var}(\sum_i X_i)=\sum_i\operatorname{Var}(X_i)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

By the product-law theorem, the expectation of the absolute product is its integral against the product of the marginal laws. Tonelli's theorem evaluates it as the product of the absolute integrals, which is finite. Fubini's theorem then evaluates the signed product as the product of the expectations. For two square-integrable variables this gives $$\mathbb E[XY]=\mathbb E[X]\mathbb E[Y]$$, so their covariance vanishes. Expanding the variance of a sum leaves the individual variances and the pairwise covariance terms, all of which vanish under pairwise independence.

</details>

<details class="math-proof" markdown="block">
<summary>Counterexample: Zero covariance with dependence</summary>

Let $$X\sim\operatorname{Unif}(-1,1)$$ and $$Y=X^2$$. Symmetry gives $$\mathbb E[X]=\mathbb E[X^3]=0$$, so $$\operatorname{Cov}(X,Y)=0$$. But the events $$\{\lvert X\rvert\le1/2\}$$ and $$\{Y\le1/4\}$$ coincide and each has probability $$1/2$$. Their intersection therefore has probability $$1/2$$ instead of the product $$1/4$$. Thus $$X$$ and $$Y$$ are dependent.

</details>

## Conditional independence

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Definition</span> (Conditional independence)</p>

Given an event $$D$$ with $$\mathbb P(D)>0$$, a family $$(A_i)_{i\in I}$$ is **conditionally independent given $$D$$** if it is independent under the probability measure $$\mathbb P(\cdot\mid D)$$. Thus for every finite nonempty $$J\subseteq I$$,

$$
\mathbb P\!\left(\bigcap_{j\in J}A_j\mid D\right)
=\prod_{j\in J}\mathbb P(A_j\mid D).
$$

Two random variables are **conditionally independent given a sub-$$\sigma$$-algebra $$\mathcal H$$** if for every pair of measurable sets $$A,B$$ in their respective value spaces,

$$
\mathbb P(X\in A,Y\in B\mid\mathcal H)
=\mathbb P(X\in A\mid\mathcal H)\mathbb P(Y\in B\mid\mathcal H)
\quad\text{almost surely}.
$$

The conditional probabilities here are conditional expectations of indicators. Conditioning on a variable $$Z$$ means conditioning on $$\sigma(Z)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Counterexample: Conditioning can create dependence</summary>

Take two independent fair bits, and let $$D$$ be the event that exactly one bit is one. Given $$D$$, the outcomes $$(1,0)$$ and $$(0,1)$$ each have conditional probability $$1/2$$. Each bit separately still has conditional probability $$1/2$$ of being one, but the conditional probability that both are one is zero. Therefore the bits are dependent under $$\mathbb P(\cdot\mid D)$$.

</details>

## Independent repetitions

A sequence of **IID** random variables is both independent and identically distributed. Independence controls the joint law, while identical distribution says that the marginal laws agree. Drawing independently from a fixed population with replacement gives such a model. Without replacement, even if each draw has the same marginal law, the results can be dependent. For example, with one red and one blue ball, both draws are individually fair in color, but once the first color is known the second is determined.

### Bernoulli trials

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (The success count in independent trials)</p>

Let $$X_1,\ldots,X_n$$ be independent Bernoulli variables with common success probability $$0<p<1$$. Then $$S_n=\sum_{i=1}^n X_i$$ has the binomial law

$$
\mathbb P(S_n=k)=\binom nk p^k(1-p)^{n-k},
\qquad k=0,\ldots,n.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Fix a set of $$k$$ trial indices. Independence gives probability $$p^k(1-p)^{n-k}$$ to precisely those trials succeeding. Different sets of success indices correspond to disjoint events. There are $$\binom nk$$ such sets, and summing their probabilities gives the formula.

</details>

### Repeating until an event occurs

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Proposition</span> (First accepted outcome)</p>

Let $$X_1,X_2,\ldots$$ be IID with common law $$\mu$$, and let $$D$$ be a measurable set with $$\mu(D)>0$$. If $$T=\inf\{n\ge1:X_n\in D\}$$, then $$T$$ is finite almost surely, and the accepted value $$X_T$$ has law $$\mu(\cdot\mid D)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Independence gives $$\mathbb P(T>n)=(1-\mu(D))^n\to0$$. For any measurable set $$A$$, the event $$\{T=n,X_T\in A\}$$ consists of $$n-1$$ observations outside $$D$$ followed by one in $$A\cap D$$, with probability $$(1-\mu(D))^{n-1}\mu(A\cap D)$$. Adding these disjoint probabilities over $$n\ge1$$ gives $$\mathbb P(X_T\in A)=\mu(A\cap D)/\mu(D)$$ by the geometric series.

</details>

## References

- Random Services. [Independence](https://randomservices.org/random/prob/Independence.html).
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
