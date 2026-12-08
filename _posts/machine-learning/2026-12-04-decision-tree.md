---
title: Decision Trees
slug: decision-tree
order: 80
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A decision tree predicts by routing an input through a series of tests. At each internal node, a binary split checks one feature. At a leaf, the tree returns a class or a numerical prediction. We will build a tree using the greedy splitting procedure of **classification and regression trees (CART)**.

## A candidate split

Let $$S$$ be the set of training indices that reach a node, with $$n=\lvert S\rvert$$. Given a numerical feature $$j$$ and a threshold $$s$$, define

$$
\begin{aligned}
S_L(j,s)&=\{i\in S:x_{ij}\le s\},\\
S_R(j,s)&=\{i\in S:x_{ij}>s\}.
\end{aligned}
$$

Both children must be nonempty. For a feature whose distinct observed values are $$v_1<\cdots<v_m$$, the midpoint $$(v_r+v_{r+1})/2$$ is enough to represent every distinct nonempty split. Moving a threshold between the same two consecutive values leaves the observations on both sides unchanged.

## Classification trees

Let $$n_c$$ be the number of examples in the node with class $$c$$. The empirical probability of that class is $$p_c=n_c/n$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Result · Majority class and Gini impurity</p>

Under zero–one loss, an optimal constant prediction in the node is a class with the largest $$p_c$$. The Gini impurity of the node is $$G(S)=1-\sum_{c=1}^C p_c^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof and interpretation</summary>

If the node predicts class $$a$$ for every example, it correctly labels the $$n_a$$ examples of that class. Its empirical error is therefore

$$
\begin{aligned}
\frac1n\sum_{i\in S}\mathbf 1\{y_i\ne a\}
&=\frac{n-n_a}{n}\\
&=1-p_a.
\end{aligned}
$$

Minimizing the error is equivalent to maximizing $$p_a$$. Gini impurity has a different interpretation. Draw two labels independently from the node's empirical distribution. For them both to equal $$c$$, the probability is $$p_c^2$$. The events corresponding to different classes are disjoint, so

$$
\begin{aligned}
\Pr(Y_1=Y_2)&=\sum_{c=1}^C p_c^2,\\
\Pr(Y_1\ne Y_2)&=1-\sum_{c=1}^C p_c^2=G(S).
\end{aligned}
$$

</details>

### How much does a split reduce impurity?

Write $$q=n_L/n$$ for the fraction of examples sent left and $$1-q=n_R/n$$ for the fraction sent right. Use $$p_{L,c}$$ and $$p_{R,c}$$ for the child class proportions. The post-split impurity is weighted by the child sizes, so the reduction is

$$
\Delta_G=G(S)-qG(S_L)-(1-q)G(S_R).
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title">Result · Gini gain</p>

$$
\Delta_G=q(1-q)\sum_{c=1}^C(p_{L,c}-p_{R,c})^2\ge0.
$$

The gain is zero exactly when the two children have identical class proportions.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Child counts add up to the parent counts, so $$p_c=qp_{L,c}+(1-q)p_{R,c}$$. Substitute each impurity into the gain. The constant terms cancel because $$1-q-(1-q)=0$$:

$$
\begin{aligned}
\Delta_G
&=\sum_{c=1}^C\left(
 q p_{L,c}^2+(1-q)p_{R,c}^2-p_c^2\right)\\
&=\sum_{c=1}^C\left(
 q p_{L,c}^2+(1-q)p_{R,c}^2
 -\bigl(qp_{L,c}+(1-q)p_{R,c}\bigr)^2\right)\\
&=q(1-q)\sum_{c=1}^C\left(
 p_{L,c}^2-2p_{L,c}p_{R,c}+p_{R,c}^2\right)\\
&=q(1-q)\sum_{c=1}^C(p_{L,c}-p_{R,c})^2.
\end{aligned}
$$

The third line groups the squared and cross terms after expansion. Since both children are nonempty, $$0<q<1$$. Every square must therefore vanish for the gain to be zero.

</details>

### Worked example

Take four ordered feature values $$(1,2,3,4)$$ with corresponding binary labels $$(0,0,1,1)$$. At the parent, $$G(S)=1-(1/2)^2-(1/2)^2=1/2$$.

- At threshold $$1.5$$, the left child is pure and the right child has proportions $$1/3$$ and $$2/3$$. Its Gini impurity is $$4/9$$, giving gain $$1/2-(3/4)(4/9)=1/6$$.
- At threshold $$2.5$$, both children are pure, giving gain $$1/2$$.
- At threshold $$3.5$$, the mixed child is on the left. It still has three points and Gini impurity $$4/9$$, so the gain is $$1/6$$.

The tree chooses $$2.5$$ because it gives the largest reduction.

## Regression trees

With numerical labels, the loss at a leaf predicting a constant $$a$$ is the sum of squared errors. Let $$\bar y_S=(1/n)\sum_{i\in S}y_i$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title">Result · Leaf prediction and squared-error gain</p>

The optimal leaf prediction under squared loss is $$\bar y_S$$. Splitting the node reduces the sum of squared errors by

$$
\Delta_{\mathrm{SSE}}
=\frac{n_Ln_R}{n}(\bar y_L-\bar y_R)^2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Subtract and add the node mean inside each residual:

$$
\begin{aligned}
\sum_{i\in S}(y_i-a)^2
&=\sum_{i\in S}\bigl[(y_i-\bar y_S)+(\bar y_S-a)\bigr]^2\\
&=\sum_{i\in S}(y_i-\bar y_S)^2
 +2(\bar y_S-a)\sum_{i\in S}(y_i-\bar y_S)
 +n(\bar y_S-a)^2\\
&=\sum_{i\in S}(y_i-\bar y_S)^2+n(\bar y_S-a)^2.
\end{aligned}
$$

The middle term vanishes because the residuals around the mean sum to zero. The last term is minimized uniquely at $$a=\bar y_S$$.

Now apply the same identity to each child, using $$a=\bar y_S$$. Subtract each child's minimum squared error from the corresponding contribution to the parent error:

$$
\Delta_{\mathrm{SSE}}
=n_L(\bar y_L-\bar y_S)^2+n_R(\bar y_R-\bar y_S)^2.
$$

The parent mean equals $$q\bar y_L+(1-q)\bar y_R$$. Thus the two deviations are $$(1-q)(\bar y_L-\bar y_R)$$ and $$-q(\bar y_L-\bar y_R)$$, respectively. Substitution gives

$$
\begin{aligned}
\Delta_{\mathrm{SSE}}
&=\bigl[n_L(1-q)^2+n_Rq^2\bigr](\bar y_L-\bar y_R)^2\\
&=nq(1-q)\bigl[(1-q)+q\bigr](\bar y_L-\bar y_R)^2\\
&=\frac{n_Ln_R}{n}(\bar y_L-\bar y_R)^2.
\end{aligned}
$$

</details>

For feature values $$(1,2,3,4)$$ and responses $$(1,3,7,9)$$, the threshold $$2.5$$ gives child means $$2$$ and $$8$$. The parent mean is $$5$$ and its squared error is $$16+4+4+16=40$$. Each child contributes $$2$$ after splitting, so the gain is $$40-4=36$$. The formula gives the same result because $$(2\cdot2/4)(2-8)^2=36$$.

## Growing the tree

1. Start at the root with all training observations.
2. At the current node, evaluate each admissible feature and threshold. Choose the split with the largest gain.
3. Apply the same procedure to each child, honoring limits such as maximum depth and minimum leaf size. Use a leaf when no split meets the stopping rules.
4. To predict for a new input, apply the tests from the root to a leaf and return the leaf's prediction.

Each split is chosen using the data at one node. This local optimization gives a greedy tree and does not establish that the resulting tree minimizes the training objective over all possible tree structures.

## References

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
