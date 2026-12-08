---
title: Random Forests
slug: random-forest
order: 90
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

A random forest combines many [decision trees]({{ '/writing/decision-tree/' | relative_url }}). In the standard bootstrap construction, each tree receives its own resampled training set. At each split, it considers a freshly sampled subset of the features. The forest combines the resulting predictions by voting for classification or averaging for regression. [Breiman, Random Forests (2001)](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf)

## Training the forest

Given $$N$$ training observations, $$d$$ features, $$B$$ trees, and a candidate feature count $$m$$ with $$1\le m\le d$$:

1. For each tree, draw $$N$$ training indices independently and uniformly with replacement. If an observation is drawn more than once, it contributes once per occurrence to the tree's split and leaf calculations.
2. At each node, sample $$m$$ distinct features uniformly without replacement. Evaluate the candidate splits on those features and select the one with the highest gain.
3. Continue growing the tree until its stopping criteria are met. Repeat the procedure with fresh random choices for each tree.

For a particular feature, the probability of appearing in a randomly drawn set of $$m$$ candidates is

$$
\begin{aligned}
\Pr(\text{feature is considered})
&=\frac{\binom{d-1}{m-1}}{\binom{d}{m}}\\
&=\frac{(d-1)!}{(m-1)!(d-m)!}
  \frac{m!(d-m)!}{d!}\\
&=\frac{m}{d}.
\end{aligned}
$$

The numerator fixes the feature in the subset and chooses the remaining $$m-1$$ features. Smaller subsets give other features more opportunities to determine a split. When $$m=d$$, this construction reduces to bootstrap aggregating of trees with all features available at each node.

## Prediction

Let $$h_b(x)$$ be the prediction of tree $$b$$. For hard voting, the vote fraction for class $$c$$ is

$$
V_c(x)=\frac1B\sum_{b=1}^B\mathbf 1\{h_b(x)=c\}.
$$

The forest chooses a class with the largest vote fraction, using a fixed rule to break ties. For example, predictions $$(A,B,A,A,B)$$ give vote fractions $$3/5$$ for $$A$$ and $$2/5$$ for $$B$$, so the forest predicts $$A$$. With more than two classes, the winning class needs the most votes, even if it receives fewer than half.

For regression, the forest prediction is $$\bar h_B(x)=B^{-1}\sum_{b=1}^B h_b(x)$$. For any fixed target $$y$$, expanding each squared residual around the ensemble mean gives

$$
\begin{aligned}
\frac1B\sum_{b=1}^B(y-h_b(x))^2
&=\frac1B\sum_{b=1}^B
 \bigl[(y-\bar h_B(x))+(\bar h_B(x)-h_b(x))\bigr]^2\\
&=(y-\bar h_B(x))^2
  +\frac1B\sum_{b=1}^B(h_b(x)-\bar h_B(x))^2.
\end{aligned}
$$

The cross term vanishes because $$\sum_b(h_b(x)-\bar h_B(x))=0$$. The ensemble's squared error is therefore at most the average squared error of its trees on that example. Equality holds when all trees predict the same value.

## Why correlation matters when averaging trees

<div class="math-statement" markdown="block">

<p class="math-statement-title">Result · Variance of an average of correlated trees</p>

Suppose the random tree predictions at a fixed input have common variance $$\sigma^2>0$$ and common pairwise correlation $$\rho$$ under the randomness being considered. Then

$$
\operatorname{Var}(\bar h_B(x))
=\sigma^2\left(\rho+\frac{1-\rho}{B}\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Write $$H_b=h_b(x)$$. Expanding the variance of the sum gives one diagonal term for each tree and one off-diagonal term for each ordered pair of distinct trees:

$$
\begin{aligned}
\operatorname{Var}(\bar h_B(x))
&=\frac{1}{B^2}\operatorname{Var}\left(\sum_{b=1}^B H_b\right)\\
&=\frac1{B^2}\left(
 \sum_{b=1}^B\operatorname{Var}(H_b)
 +\sum_{b\ne j}\operatorname{Cov}(H_b,H_j)\right)\\
&=\frac1{B^2}\left[B\sigma^2+B(B-1)\rho\sigma^2\right]\\
&=\sigma^2\left(\rho+\frac{1-\rho}{B}\right).
\end{aligned}
$$

The third line uses the $$B$$ diagonal terms and the $$B(B-1)$$ ordered off-diagonal pairs. Each covariance between distinct trees is $$\rho\sigma^2$$ under the stated assumptions.

</details>

For example, if $$\sigma^2=1$$, $$\rho=0.2$$, and $$B=100$$, the variance is $$0.2+0.8/100=0.208$$. Under this simplified model, a fixed positive correlation contributes a term that remains even as more trees are added.

The source of randomness matters. Conditional on one fixed training set, trees built with independent random draws are independent at a fixed input. If the training set also varies, all trees share the same random dataset, which can induce correlation. This calculation concerns regression prediction variance. Classification error also depends on how often the trees vote for the correct class. [Breiman, Random Forests (2001)](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf)

## Out-of-bag evaluation

A training observation is **out of bag (OOB)** for a tree if its index never appears in that tree's bootstrap sample.

<details class="math-proof" markdown="block">
<summary>Derivation · Probability of being out of bag</summary>

For a fixed training index $$i$$, the probability of missing it on one draw is $$1-1/N$$. There are $$N$$ independent draws per tree, so

$$
q_N=\Pr(i\text{ is OOB for one tree})=\left(1-\frac1N\right)^N.
$$

For $$N>1$$, take the logarithm and use the first-order expansion of $$\ln(1-u)$$ at zero:

$$
\begin{aligned}
\ln q_N
&=N\ln(1-1/N)\\
&=N\left(-\frac1N+O\left(\frac1{N^2}\right)\right)\\
&=-1+O(1/N).
\end{aligned}
$$

Since the exponential function is continuous, $$q_N\to e^{-1}\approx0.368$$. If $$M_i$$ is the number of trees for which point $$i$$ is OOB, linearity of expectation gives $$\mathbb E[M_i]=Bq_N$$.

</details>

For each training point, predict using only its OOB trees. Define $$\mathcal B_i$$ as the set of their indices and $$I=\{i:\lvert \mathcal B_i\rvert>0\}$$. For regression, compute the OOB prediction and mean squared error as follows:

$$
\begin{aligned}
\hat y_i^{\mathrm{OOB}}
&=\frac1{\lvert \mathcal B_i\rvert}\sum_{b\in\mathcal B_i}h_b(x_i),\\
\mathrm{MSE}_{\mathrm{OOB}}
&=\frac1{\lvert I\rvert}\sum_{i\in I}(y_i-\hat y_i^{\mathrm{OOB}})^2.
\end{aligned}
$$

For classification, use the same restricted set of trees to vote, then average the misclassification indicators over $$I$$. If no point has an OOB prediction, an OOB score is undefined. [Breiman, Random Forests (2001), Section 3.1](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf#page=8)

## References

- Breiman, L. (2001). [Random Forests](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf).

### Further reading in machine learning

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
