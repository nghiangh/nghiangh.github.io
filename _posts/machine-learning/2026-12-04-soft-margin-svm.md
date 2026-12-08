---
title: Soft-Margin SVM
slug: soft-margin-svm
order: 50
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

## Overlapping class distribution

The aforementioned SVM deploys fix margins. Such margins are called **hard margins**. In practice, there are cases where some training points are missed classified. These points introduces unstable environments where SVM might fail to determine the decision boundary. We now modify this approach to allow these points lie in the wrong side of the margins, but with a penalty that increases with the distance of them to those margins. To this end, we can provide a slack variable $$\xi_n = 0$$ where $$n \in \{1, 2, ..., N\}$$. These slack variables $$\xi_n = 0$$ if the data points $$x_n$$ are on or inside the correct margins, while $$\xi_n = 1$$ if the data points are on the decision boundary $$y(x_n) = 0$$, and points lying on the wrong side of boundary will have $$\xi_n > 1$$. From that on, we can define this slack variable as $$\xi_n = \lvert  a_n - y(x_n) \rvert$$. This is described as relaxing the hard constraint of the margin, hence results in the **soft margins**. Note that although we relax the hard margins for allowing wrong-side data points, soft-margin SVM is still sensitive to outlier because the penalty for missclassification increases linearly with $$\xi_n$$. The classification constraints are then replaced with

$$
a_n y(x_n) \ge 1 - \xi_n
$$

<figure class="article-figure">
  <img src="{{ '/assets/svm-soft-margin.png' | relative_url }}" alt="Soft-margin SVM with a dashed decision boundary and two dotted margin boundaries. A positive point inside the margin has slack 0.5, and a negative point on the wrong side of the decision boundary has slack 1.5.">
</figure>

With this new approach, our goal is to maximize margins while softly penalize the points on the wrong sides, which mean we need to minimize the following objective function:

$$
\frac{1}{2} \parallel w \parallel^2 + C \sum_{n=1}^N \xi_n
$$

the hyperparameter $$C > 0$$ controls the trade-off between the slack variable $$\xi_n$$ and the margin. To see this trade-off, recall that our target is to maximize $$\frac{1}{\parallel w \parallel}$$, which means minimize $$\frac{1}{2} \parallel w \parallel$$. Smaller $$\parallel w \parallel$$ implies wider margins, hence the SVM try its best to classify all of the given points. Given the hyperparameter $$C > 0$$, higher $$C$$, smaller $$\parallel w \parallel$$ and vice versa. In the limit of $$C \rightarrow \infty$$, the soft-margin mechanism shares the same color as the hard-margin approach.

Now we redefine the Lagrange function for optimizing the objective $$\frac{1}{2}\parallel w \parallel^2 + C \sum_{n=1}^N \xi_n$$ w.r.t the constraints $$a_n y(x_n) \ge 1 - \xi_n$$ and $$\xi_n > 0$$ as:

$$
L(\lambda, w, b) = \frac{1}{2}\parallel w \parallel^2 + C \sum_{n=1}^N \xi_n - \sum_{n=1}^N \lambda_n (a_n y(x_n) - 1 + \xi_n) - \sum_{n=1}^N \mu_n \xi_n
$$

where $$\lambda_n \ge 0$$ and $$\mu_n \ge 0$$ are Lagrange multipliers (or more precisely, the KKT multipliers). According to the KKT theory, the follow conditions are hold:

$$
\begin{aligned}
    \lambda_n &\ge  0 \\
    \mu_n &\ge   0 \\
    \xi_n &\ge  0 \\
    a_n y(x_n) - 1 + \xi_n &\ge  0 \\
    \lambda_n (a_n y(x_n) - 1 + \xi_n) &=  0 \\
    \xi_n \mu_n &=  0
\end{aligned}
$$

Taking the derivatives of $$L(\lambda, w, b)$$ w.r.t $$w$$, $$b$$, and $$\xi_n$$, we have:

$$
\frac{\delta L}{\delta w} = 0 \Leftrightarrow w = \sum_{n=1}^N \lambda_n a_n \phi(x_n)
$$

$$
\frac{\delta L}{\delta b} = 0 \Leftrightarrow \sum_{n=1}^N \lambda_n a_n = 0
$$

$$
\frac{\delta L}{\delta \xi_n} = 0 \Leftrightarrow \lambda_n = C - \mu_n
$$

Using these results to obtain the dual form of $$L(\lambda, w, b)$$ we have:

$$
\tilde{L}(\lambda) = \sum_{n=1}^N a_n - \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_n a_n a_m k(x_n, x_m)
$$

Substituting $$w = \sum_{n=1}^N \lambda_n a_n \phi(x_n)$$ into $$y(x) = w^T \phi(x) + b$$ we will obtain the same result as $$(*)$$.

## Sequential Minimal Opmization for Soft-Margin SVM

We are going to optimize the following objective function of SVM:

$$
\max_{\lambda = (\lambda_1, \lambda_2, ..., \lambda_N)^T} \left[ \sum_{n=1}^N \lambda_n - \frac{1}{2}\sum_{i, j} \lambda_i \lambda_j a_i a_j K(x_i, x_j) \right]
$$

with respect to (w.r.t.)

$$
\sum_{n=1}^N \lambda_n a_n = 0
$$

In the case of soft-margin SVM, we have the additional condition

$$
0 \le a_i \le C
$$

The core idea of SMO is that instead of finding the whole vector $$a$$ at once, it selects two variables $$(a_i, a_j)$$ then optimize them analytically. Because of the constraints $$\sum_{n=1}^N a_i y_i = 0$$, whenever we change $$a_i$$, there must be another $$a_j$$ being updated.

The SMO method can be described step-by-step as follows:

- Step 1: Pick two variables such that $$a_i$$ violates the KTT conditions and $$a_j$$ is chosen randomly.

The KKT conditions are given as below:

$$
\begin{aligned}
    a_i = 0 &\Leftrightarrow  y_i f(x_i) \ge 1 \quad \text{(correctly assigned vectors)} \\
    0 \le \alpha_i \le C &\Leftrightarrow  y_i f(x_i) = 1 \quad \text{(support vectors)} \\
    \alpha_i = C &\Leftrightarrow  y_i f(x_i) \le 1 \quad \text{(wrongly assigned vectors)}
\end{aligned}
$$

- Step 2: Determine the prediction error

$$
E_i = f(x_i) - y_i = \left( \sum_{k=1}^n a_k y_k K(x_i, x_k) + b \right) - y_i
$$

- Step 3: Specifying the low (L) and high (H) boundaries

If $$y_i \ne y_j$$

$$
\begin{aligned}
    L = \max(0, \alpha_j - \alpha_i) \\
    H = \min(C, C + \alpha_j - \alpha_i)
\end{aligned}
$$

If $$y_i = y_j$$

$$
\begin{aligned}
    L = \max(0, \alpha_j + \alpha_i - C) \\
    H = \min(C, \alpha_j + \alpha_i)
\end{aligned}
$$

-Step 4: Compute $$\eta$$

$$
\eta = K(x_i, x_i) + K(x_j, x_j) - 2K(x_i, x_j)
$$

- Step 5: Update $$a_j$$

$$
a_j^{new} = a_j^{old} + \frac{y_j(E_i - E_j)}{\eta}
$$

Then we clip the value of $$a_j$$ so that $$a_j \in [L, H]$$

- Step 6: Update $$a_i$$

$$
a_i = a_i + y_i y_j (a_j^{old} - a_j^{new})
$$

- Step 7: Update the bias

We have two candicates for the bias as follows

$$
b_1 = b - E_i - y_i (a_i^{new} - a_i^{old}) K(x_i, x_i) - y_j (a_j^{new} - a_j^{old}) K(x_i, x_j)
$$

$$
b_2 = b - E_j - y_i (a_i^{new} - a_i^{old}) K(x_i, x_j) - y_j (a_j^{new} - a_j^{old}) K(x_j, x_j)
$$

If $$a_i$$ is not at the boundary, then

$$
b^{new} = b_1
$$

Else if $$a_j$$ is not at the boundary, then

$$
b^{new} = b_2
$$

Otherwise, $$b^{new} = \frac{1}{2}(b_1 + b_2)$$.

## Hinge loss for SVM

We have seen that for data points relies on or in the correct side then $$y_n a_n = 1$$ hence $$\xi_n = 0$$, and for the remaining data points we have $$\xi_n = 1 - y_n a_n$$. The objective function

$$
\frac{1}{2}\parallel w \parallel^2 + C \sum_{n=1}^N \xi_n
$$

can be rewritten as

$$
\frac{1}{2} \parallel w \parallel^2 + C \sum_{n=1}^N \parallel 1 - y_n a_n \parallel
$$

This objective function is named **Hinge error function** or **Hinge loss**.

Another way to express this loss is

$$
\mathcal{l}_{Hinge} = \frac{1}{2} \parallel w \parallel^2 + C \sum_{n=1}^N \max(0, 1 - y_n a_n)
$$

The term $$l_i = \max(0, 1 - y_n a_n)$$ is not diffentiable, but subdifferentiable. We can consider two cases for determining its derivative as follow:

- Case 1: $$y_n a_n \ge 1:$$

In this case, $$l_i = 0$$, hence we have $$\frac{\delta l_i}{\delta w} = 0$$.

- Case 2: $$y_n a_n < 1:$$

In this case, $$l_i = 1 - y_n a_n$$, then:

$$
\frac{\delta l_i}{\delta w} = \frac{\delta }{\delta w} \left[ 1 - a_n (w^T x_n + b) \right] = -a_n x_n
$$

From this on, we have:

$$
\nabla_w \mathcal{l}_{Hinge} = w + C \sum_{i: y_n a_n < 1 } (-a_n x_n)
$$

Given the Hinge loss, we can use gradient descent method to train the soft-margin SVM model.

## References

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
