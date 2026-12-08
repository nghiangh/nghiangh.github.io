---
title: Support Vector Machine
slug: svm
order: 40
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

## Formation

Starting from binary classification using the linear regression model

$$
y = f(x) = w^T x + b
$$

where $$x \in \mathbb{R}^d, y \in \mathbb{R}$$.

We have already known that the set $$D = \{ x \mid f(x) = 0 \}$$ is a hyperplan determine by vector $$w$$ in the vector space $$\mathbb{R}^{d+1}$$ where $$dim(D) = d$$. This hyperplan $$D$$ divide the space of $$y$$ into three subspace: those making $$y = 0$$, those making $$y > 0$$ and those making $$y < 0$$. From that on, we can define the label given the value of $$y$$: let define $$\{-1, 1\}$$ the two class of the problem, then $$x$$ belong to class $$1$$ if $$y > 0$$ and class $$-1$$ otherwise.

If we can determine a hyperplan that completely separates the data space into two subspace, then that dataset is called **linearly separable**. The hyperplan that separates such dataset is called the **decision boundary**.

<figure class="article-figure">
  <img src="{{ '/assets/svm-linearly-separable.png' | relative_url }}" alt="Two classes of points in a two-dimensional feature space. All square points lie above the dashed decision boundary and all circular points lie below it.">
</figure>

Before diving into deeper technical steps of determining the best decision boundary, let take an overlook on the hpyerplan in the view of geometry. Considering the following hyperplan $$(D)$$ determined as:

$$
y = w^T x + b
$$

In this case, if $$x_A$$ and $$x_B$$ are both in this hyperplan $$(D)$$, then we have

$$
w^T (x_A - x_B) = 0 \Leftrightarrow w \perp (D)
$$

We can induce this statement as $$x_A - x_B$$ results in a vector belonging to the hyperplan $$(D)$$, and the scalar product between $$w$$ and $$x_A - x_B$$ results in $$0$$ which indicates their perpendicular.

Consider a particular $$x \in \mathbb{R}^{d}$$ and their projected image on $$(D)$$ $$x_\perp \in (D)$$. We have

$$
x = x_\perp + r \frac{w}{\lVert w\rVert}
$$

where $$r \in \mathbb{R}$$ is any scalar. Multiplying both sides of the formula by $$w^T$$ and add $$b$$ to yield

$$
w^T x + b = (w^T x_\perp + b) + r \frac{w^t w}{\lVert w\rVert} \Leftrightarrow y = r \frac{\lVert w\rVert^2}{\lVert w\rVert} \Rightarrow r = \frac{y}{\lVert w\rVert}
$$

As $$\frac{w}{\lVert w\rVert}$$ is an unit vector, then $$\lvert r\rvert$$ is interpreted as the distance between $$x$$ to the hyperplan $$(D)$$.

<figure class="article-figure">
  <img src="{{ '/assets/svm-point-to-boundary.png' | relative_url }}" alt="Point x joined to its orthogonal projection x perpendicular on the line D. A right-angle marker shows that the segment of length absolute r is perpendicular to D.">
</figure>

From the definition of the binary classification task above, we need to find $$(D): y = w^T x + b$$ in order that $$\forall x_n, a_n (w^T x_n + b) > 0$$ where $$a_n \in \{-1, 1 \}$$. This implies

$$
\frac{a_n (w^T x_n + b)}{\lVert w\rVert}
$$

is the distance between $$x_n$$ and $$(D)$$.

It is worth noting that on a linearly separable dataset, there can be many possible decision boundaries. A naive problem we have to take into account is which boundary is the best one. In other words, we have to specify what does **best** mean in this scenario. First, let recall the definition of the distance betweeen a point and a set of point. Let $$A$$ is a set of points and $$\alpha$$ is any particular point. The distance between $$A$$ and $$\alpha$$ is determined as:

$$
d(A, \alpha) = \min_{x\in A} d(x,\alpha)
$$

where $$d(x, y)$$ indicates the distance between two points $$x$$ and $$y$$. From that on, the distance between two sets of points $$A$$ and $$B$$ is defined as

$$
d(A, B) = \min_{(x, y) \in A \times B} (d(x, y))
$$

Given a decision boundary $$(D)$$, we know that its distance to a set of data points $$x_n \in S_{-1}$$ classified as $$-1$$ is

$$
d_{-1} = \min_{\alpha \in (D), x_n \in S_{-1}}(d(\alpha, x_n))
$$

and similarly for $$S_1$$ as the set of all points classified as $$1$$:

$$
d_1 = \min_{\alpha \in (D), x_n \in S_{1}}(d(\alpha, x_n))
$$

We define the **margin** of a decision boundary is the total distance $$d_{-1} + d_1$$. From that on, we need to find the parameters $$(w, b)$$ in order to have the maximum margin:

$$
\operatorname*{arg\,max}_{w,b} \left( \frac{1}{\lVert w\rVert} \min_{x_n} (w^T x_n + b) \right)
$$

However, directly optimizing to find the optimal $$w$$ and $$b$$ is complicated. To simplify the optimization process, we can convert this task to an equivalent task but easier to solve. Considering the distance between $$x_n$$ and $$(D)$$, let define a scaling function $$f_\kappa: x \mapsto \kappa x$$ ($$\kappa$$ is the scaling factor) on $$w$$ and $$b$$, we have:

$$
\frac{a_n(f_\kappa(w)^T x_n + f_\kappa(b))}{\lVert f_\kappa(w)\rVert} = \frac{a_n (w^T x_n + b)}{\lVert w\rVert}
$$

which means scaling $$w$$ and $$b$$ by a scaling factor $$\kappa$$ the distance between $$x_n$$ and $$(D)$$ does not change. To this end, we can deploy a scaling factors $$\kappa$$ to set

$$
a_n (w^T x_n + b) = 1
$$

for points that are closest to the decision boundary. Therefore, the distance between $$x_n$$ and $$(D)$$ is specified by

$$
d(x_n, (D)) = \min_{x_n} (a_n (w^T x_n + b)) = 1
$$

Then our objective becomes

$$
\operatorname*{arg\,max}_{w,b} \frac{1}{\lVert w\rVert}
$$

which is equivalent to

$$
\operatorname*{arg\,min}_{w,b} \frac{1}{2}w^T w
$$

that satisfies $$a_n (w^T x_n + b) \ge 1$$.

## Dual Representation

In order to solve this constrained optimization problem, we introduce the Lagrange multiplier $$\lambda_n \ge 0$$ for each constraint $$a_n(w^\phi(x_n) + b) \ge 1$$, which gives the following Lagrange function

$$
J(w, \lambda, b) = \frac{1}{2} w^t w - \sum_{n=1}^N \lambda_n \left[ a_n (w^t \phi(x_n) + b) - 1 \right]
$$

where $$\lambda = (\lambda_1, \lambda_2, ..., \lambda_N)^T$$.

Setting the partial derivative of $$L(w, \lambda, b)$$ w.r.t $$w$$ and $$b$$ we have

$$
\frac{\delta L(w, \lambda, b)}{\delta w} = w - \sum_{n=1}^N \lambda_n a_n \phi(x_n)
$$

$$
\frac{\delta L(w, \lambda, b)}{\delta b} = -\sum_{n=1}^N \lambda_n a_n
$$

Setting these partial derivatives to $$0$$ we have

$$
w = \sum_{n=1}^N \lambda_n a_n \phi(x_n)
$$

and

$$
\sum_{n=1}^N \lambda_n a_n = 0
$$

Replacing these terms into $$L(w, \lambda, b)$$ we have

$$
\begin{aligned}
    J(\lambda, w) & = \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m) - \sum_{n=1}^N \lambda_n a_n (w^T \phi(x_n ) + b) - \sum_{n=1}^N \lambda_n \\
    & = \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m) - \sum_{n=1}^N \lambda_n a_n - \sum_{n=1}^N \lambda_n \\
    & = \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m) - \sum_{n=1}^N \lambda_n
\end{aligned}
$$

with $$k(x_m, x_n) = \phi(x_m)^T\phi(x_n)$$. Now we can obtain its dual representation as

$$
\tilde{L}(\lambda) = \sum_{n=1}^N \lambda_n - \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m)
$$

and find its minimum solutions that subject to constraints

$$
\begin{aligned}
    \lambda_n &\ge  0 \\
    \sum_{n=1}^N \lambda_n a_n &=  0
\end{aligned}
$$

In addition, thanks to the quadratic form of the kernel $$k(x_n, x_m) = \phi(x_n)^T \phi(x_m)$$, $$\tilde{L}(\lambda)$$ is bounded below, which gives raise to a well-defined optimization problem.

In order to classify new data points using the trained model, we evaluate the sign of

$$
y(x) = w^T \phi(x) + b = \sum_{n=1}^N \lambda_n a_n k(x_n, x) + b \quad (*)
$$

together with the above-indicated constraints

$$
\begin{aligned}
    \lambda_n &\ge  0 \\
    a_n y(x_n) - 1 &\ge  0 \\
    \lambda_n (a_n y(x_n) - 1) &=  0
\end{aligned}
$$

From this on, we can see that either $$\lambda_n = 0$$ or $$a_n y(x_n) - 1 = 0$$. Any points for which $$\lambda_n = 0$$ do not appear in the sum $$(*)$$ hence they play no roles in making decision for new data points. The remaining ones for which $$a_n y(x_n) = 1$$ are call **support vectors**, which is the reason for the name **Support Vector Machine**.

## Training SVM using Sequential Minimal Opmization

We are going to optimize the following objective function of SVM:

$$
\max_{\lambda = (\lambda_1, \lambda_2, ..., \lambda_N)^T} \left[ \sum_{n=1}^N \lambda_n - \frac{1}{2}\sum_{i, j} \lambda_i \lambda_j a_i a_j K(x_i, x_j) \right]
$$

with respect to (w.r.t.)

$$
\sum_{n=1}^N \lambda_n a_n = 0, \quad a_i \ge 0
$$

The core idea of SMO is that instead of finding the whole vector $$a$$ at once, it selects two variables $$(a_i, a_j)$$ then optimize them analytically. Because of the constraints $$\sum_{n=1}^N a_i y_i = 0$$, whenever we change $$a_i$$, there must be another $$a_j$$ being updated.

The SMO method can be described step-by-step as follows:

- Step 1: Determine the prediction error

$$
E_i = f(x_i) - y_i = \left( \sum_{k=1}^n a_k y_k K(x_i, x_k) + b \right) - y_i
$$

- Step 2: Pick two variables such that $$a_i$$ violates the KTT conditions and $$a_j$$ is chosen randomly (intuitively, we can pick $$a_j$$ so that $$\lvert E_i - E_j\rvert$$ is maximum).

The KKT conditions are given as below:

$$
\begin{aligned}
    \lambda_i > 0 &\Leftrightarrow  a_i y(x_n) = 1 \quad \text{(supported vectors)} \\
    \lambda_i = 0 &\Leftrightarrow  a_i y(x_n) \ge 1 \quad \text{(non-supported vectors)}
\end{aligned}
$$

- Step 3: Determine the lower bound $$L$$ and the higher bound $$H$$:

If $$y_i \ne y_j$$:

$$
L = \max(0, a_j - a_i), H = \infty
$$

If $$y_i \ne y_j$$:

$$
L = \max(0, a_i + a_j), H = \infty
$$

- Step 3: Compute $$\eta$$

$$
\eta = K(x_i, x_i) + K(x_j, x_j) - 2K(x_i, x_j)
$$

- Step 4: Update $$a_j$$

$$
a_j^{new} = a_j^{old} + \frac{y_j(E_i - E_j)}{\eta}
$$

$$
a_j^{new} = \max(L, a_j^{new})
$$

- Step 5: Update $$a_i$$

$$
a_i = a_i + y_i y_j (a_j^{old} - a_j^{new})
$$

- Step 6: Update the bias

We have two candicates for the bias as follows

$$
b_1 = b - E_i - y_i (a_i^{new} - a_i^{old}) K(x_i, x_i) - y_j (a_j^{new} - a_j^{old}) K(x_i, x_j)
$$

$$
b_2 = b - E_j - y_i (a_i^{new} - a_i^{old}) K(x_i, x_j) - y_j (a_j^{new} - a_j^{old}) K(x_j, x_j)
$$

If $$a_i^{new} > 0$$, then

$$
b^{new} = b_1
$$

Else if $$a_j^{new} > 0$$, then

$$
b^{new} = b_2
$$

Otherwise, $$b^{new} = \frac{1}{2}(b_1 + b_2)$$.

## References

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
