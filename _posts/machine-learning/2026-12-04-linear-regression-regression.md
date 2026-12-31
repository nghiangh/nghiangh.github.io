---
title: Linear Regression
slug: linear-regression
order: 10
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

## Definition

Let $$(X,y)$$ be a dataset with $$n$$ observations. The design matrix $$X\in\mathbb{R}^{n\times K}$$ has rows $$x_i^\top$$, where $$x_i\in\mathbb{R}^K$$. The response vector $$y\in\mathbb{R}^n$$ has entries $$y_i$$. To include an intercept, put a column of ones in $$X$$ and count it among the $$K$$ columns. Its coefficient is the intercept.

A linear regression model predicts $$f(x_i)=x_i^\top\beta$$, where $$\beta\in\mathbb{R}^K$$. The coefficients minimize half the residual sum of squares:

$$
E(X,y,\beta)
= \frac12\sum_{i=1}^n(y_i-x_i^\top\beta)^2
= \frac12\lVert y-X\beta\rVert_2^2.
$$

The factor $$1/2$$ simplifies differentiation and leaves the minimizer unchanged.

## Ordinary Least Squares Estimator

Write the statistical model as $$y=X\beta+\varepsilon$$, where $$\varepsilon\in\mathbb{R}^n$$ is the error vector. The gradient of the objective is

$$
\nabla_\beta E(X,y,\beta)=X^\top(X\beta-y).
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title">The normal equations</p>

Setting the gradient to zero gives the normal equations $$X^\top X\hat{\beta}=X^\top y$$. When $$X$$ has full column rank, $$X^\top X$$ is positive definite, and the unique minimizer is the **ordinary least squares** (OLS) estimator:

$$
\hat{\beta}=(X^\top X)^{-1}X^\top y.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

Expanding the objective gives

$$
\begin{aligned}
E(X,y,\beta)
&=\tfrac12\lVert y-X\beta\rVert_2^2\\
&=\tfrac12(y-X\beta)^\top(y-X\beta)\\
&=\tfrac12 y^\top y-\beta^\top X^\top y
  +\tfrac12\beta^\top X^\top X\beta.
\end{aligned}
$$

Differentiating with respect to $$\beta$$ gives

$$
\begin{aligned}
\nabla_\beta E(X,y,\beta)
&=-X^\top y+X^\top X\beta\\
&=X^\top(X\beta-y).
\end{aligned}
$$

Setting this gradient to zero gives

$$
\begin{aligned}
X^\top X\hat{\beta} &= X^\top y,\\
\hat{\beta} &= (X^\top X)^{-1}X^\top y.
\end{aligned}
$$

The last step assumes that $$X$$ is full rank, which makes $$X^\top X$$ invertible.

</details>

## Bias of an Estimator

The bias of an estimator $$\hat{\eta}$$ for a parameter $$\eta$$ is the difference between its expectation under the model and the true parameter:

$$
\operatorname{Bias}_{\eta}(\hat{\eta})
= \mathbb{E}_{\eta}[\hat{\eta}]-\eta.
$$

An estimator is unbiased when this difference is zero for every parameter value in the model.

## OLS Is a Linear Unbiased Estimator

<div class="math-statement" markdown="block">

<p class="math-statement-title">Linearity and unbiasedness</p>

If $$X$$ is fixed and has full column rank, and $$\mathbb{E}[\varepsilon]=0$$, the OLS estimator is linear in $$y$$ and satisfies $$\mathbb{E}[\hat{\beta}]=\beta$$.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

The OLS estimator is linear in $$y$$ because $$\hat{\beta}=(X^T X)^{-1}X^T y$$ with $$X$$ fixed.

To compute the expectation of the estimator, substitute the linear model.

$$
\begin{aligned}
    \mathbb{E}[\hat{\beta}] & = \mathbb{E}[(X^T X)^{-1}X^T y] \\
                            & = \mathbb{E}[(X^T X)^{-1}X^T (X\beta + \varepsilon)] \\
                            & = \mathbb{E}[(X^T X)^{-1}X^T X\beta + (X^T X)^{-1}X^T \varepsilon] \\
                            & = \mathbb{E}[\beta + (X^T X)^{-1}X^T \varepsilon] \\
                            & = \beta + \mathbb{E}[(X^T X)^{-1}X^T \varepsilon] \\
                            & = \beta + (X^T X)^{-1}X^T \mathbb{E}[\varepsilon] \\
                            & = \beta \\
\end{aligned}
$$

hence $$Bias(\hat{\theta}, \theta) = 0$$.

</details>

## OLS Is the Best Linear Unbiased Estimator (BLUE)

<div class="math-statement" markdown="block">

<p class="math-statement-title"></p>

Under the assumptions above and $$\operatorname{Cov}(\varepsilon)=\sigma^2 I_n$$ with $$0<\sigma^2<\infty$$, OLS has minimum variance for every linear combination of the coefficients among linear unbiased estimators.

</div>

<details class="math-proof" markdown="block">
<summary>Proof</summary>

To show that OLS estimator is the best linear unbiased estimator for the linear regression model, let $$\tilde{\beta} = ((X^T X)^{-1} X^T + D)y$$ is another linear estimation where $$D \in \mathbb{R}^{K \times n}$$ is a non-zero matrix, we will show that such estimator can not have smaller variance than those of $$\beta$$.

We have:

$$
\begin{aligned}
    \mathbb{E}[\tilde{\beta}]   & = \mathbb{E}[((X^T X)^{-1} X^T + D)y] \\
                                & = \mathbb{E}[((X^T X)^{-1} X^T + D)(X \beta + \epsilon)] \\
                                & = ((X^T X)^{-1} X^T + D)X \beta + ((X^T X)^{-1} X^T + D)\mathbb{E}[\varepsilon] \\
                                & = ((X^T X)^{-1} X^T + D)X \beta & (\mathbb{E}[\varepsilon] = 0) \\
                                & = (X^T X)^{-1} X^T X \beta + D X \beta \\
                                & = (I_K + DX) \beta
\end{aligned}
$$

As $$\tilde{\beta}$$ is unbiased ($$\mathbb{E}[\tilde{\beta}] = \beta$$), we must have $$DX = 0$$. Then, with $$C = (X^T X)^{-1} X^T + D$$, we have:

$$
\begin{aligned}
    Var[\tilde{\beta}] & = Var[Cy] \\
    & = C Var[y] C^T \\
    & = \sigma^2 C C^T \\
    & = \sigma^2 ((X^T X)^{-1} X^T + D)(X(X^T X)^{-1} + D^T) \\
    & = \sigma^2 ( (X^T X)^{-1} X^T X(X^T X)^{-1} + D X(X^T X)^{-1} + (X^T X)^{-1} X^T D^T + D D^T ) \\
    & = \sigma^2 (X^T X)^{-1} + \sigma^2 (X^T X)^{-1}(DX)^T + \sigma^2 DX (X^T X)^{-1} + \sigma^2 DD^T \\
    & = \sigma^2 (X^T X)^{-1} + \sigma^2 DD^T.
\end{aligned}
$$

The covariance difference is $$\sigma^2 DD^\top$$. It is positive semidefinite because for every $$\ell\in\mathbb{R}^K$$,

$$
\begin{aligned}
\operatorname{Var}(\ell^\top\tilde{\beta})
-\operatorname{Var}(\ell^\top\hat{\beta})
&=\ell^\top\sigma^2 DD^\top\ell\\
&=\sigma^2\lVert D^\top\ell\rVert_2^2 \ge 0.
\end{aligned}
$$

Thus $$\ell^\top\hat{\beta}$$ has minimum variance among the linear unbiased estimates compared in this direction. Since $$\sigma^2>0$$, equality for a fixed $$\ell$$ holds exactly when $$D^\top\ell=0$$. The two estimates then agree in that direction for every response vector:

$$
\begin{aligned}
\ell^\top\tilde{\beta}
&=\ell^\top\bigl((X^\top X)^{-1}X^\top+D\bigr)y\\
&=\ell^\top\hat{\beta}+(D^\top\ell)^\top y\\
&=\ell^\top\hat{\beta}.
\end{aligned}
$$

This proves uniqueness of OLS as the BLUE.

</details>

## Maximum Likelihood Estimation

Let assume that the noise introduced in the regression model (generally) $$\varepsilon \sim \mathcal{N}(0, \theta^{-1})$$. As we have

$$
    y = f(x, \beta) + \varepsilon
$$

given $$x \in \mathbb{R}^K$$ and $$y \in \mathbb{R}$$ , so we have

$$
    P(y | x, \beta, \theta) = \mathcal{N}(y | f(x, \beta), \theta^{-1})
$$

where $$\beta$$ is the parameters of the function $$f$$.

Given the dataset $$(X, T)$$ where $$X = (x_1, x_2, ..., x_n)^T \in \mathbb{R}^{n \times K}$$ and $$T = (t_1, t_2, ..., t_n)^T \in \mathbb{R}^n$$, we have:

$$
    P(T | X, \theta, \beta) = \prod_{i=1}^{n} P(t_i | f(x_i, \beta)) = \prod_{i=1}^{n} \mathcal{N}(t_i | f(x_i, \beta), \theta^{-1})
$$

For the ease of later calculation, let turn these formulas into logarithmic space:

$$
\begin{align}
    ln P(T | X, \theta, \beta)  & = \sum_{i=1}^{n} ln \mathcal{N}(t_i | f(x_i, \beta), \theta^{-1}) \\
                                & = -\frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 + \frac{n}{2} ln\theta - \frac{N}{2}ln 2\pi \\
                                & = -\theta E(X, T, \beta) + \text{const}
\end{align}
$$

Our target is to find the set of $$(\beta, \theta)$$ so that the likelihood $$P(T \mid X, \theta, \beta)$$ reaches its maximum capility on the dataset $$(X, T)$$. As the $$ln$$ is a monotonic increasing function on $$\mathbb{R}$$, **maximizing that likelihood is equavalent to minimizing the negative log likelihood**. Moreover, **finding the optimized parameter $$\beta$$ of the regression model (in general) using the Sum-of-Square Error Function implies maximizing the likelihood with assumption of Gaussian distribution of the noise with fixed $$\theta$$ parameter**.

## Maximum a Posteriori (MAP) Estimation

The Maximum Likelihood approach assumes the $\theta$ parameter of noise is fixed to determine the optimized parameter of the regression model. To comprehensively describe the variability of the parameter $\beta$ of regression model, we apply the Bayesian rule to have

$$
    P(\beta | X, T, \alpha, \theta) \propto P(T | X, \theta, \beta) P(\beta | \alpha)
$$

where $$P(\beta \mid \alpha)$$ is the prior distribution of the $$\beta$$ parameter, $$P(\beta \mid X, T, \alpha, \theta)$$ is the posterior distribution of $$\theta$$ parameter, and $$P(T \mid X, \theta, \beta)$$ is the likelihood distribution of the $$\theta$$ parameter.

To this end, let

$$
    P(\beta | \alpha) = \mathcal{N} (\beta | 0, \alpha^{-1}I_K) = \left(\frac{\alpha}{2\pi}\right)^{\frac{K+1}{2}} exp\left(-\frac{\alpha}{2} \beta^T \beta\right)
$$

where $$\alpha$$ is the hyperparameter, and

$$
    P(T | X, \theta, \beta) = \mathcal{N}(T | f(X, \beta), \beta^{-1})
$$

Let turn these probabilities into the logarithmic space for later convenience in computation, we have:

$$
    ln P(\beta | \alpha) = \frac{K+1}{2}ln\frac{\alpha}{2\pi} - \frac{\alpha}{2} \beta^T\beta
$$

and

$$
\begin{align}
    ln P(T | X, \theta, \beta)  & = \sum_{i=1}^{n} ln \mathcal{N}(t_i | f(x_i, \beta), \theta^{-1}) \\
                                & = -\frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 + \frac{n}{2} ln\theta - \frac{N}{2}ln 2\pi
\end{align}
$$

Hence we have:

$$
\begin{align}
    ln P(\beta | X, T, \alpha, \theta)  & = \frac{K+1}{2}ln\frac{\alpha}{2\pi} - \frac{\alpha}{2} \beta^T\beta - \frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 + \frac{n}{2} ln\theta - \frac{N}{2}ln 2\pi \\
                                        & = - \frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 - \frac{\alpha}{2} \beta^T\beta  + \text{const} \\
                                        & = -\theta E(X, T, \beta) - \frac{\alpha}{2} \beta^T\beta + \text{const}
\end{align}
$$

where $$\text{const}$$ indicates terms that are not relevant to the $$\beta$$ parameter.

**This implies that minimizing objective function $$E(X, T, \beta)$$ using the regularization term $$\beta^T\beta$$ is equavalent to Maximizing a Posterion with the assumption of Gaussian distribution of the likelihood and prior distribution.**

## References

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
