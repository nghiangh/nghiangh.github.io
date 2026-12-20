---
title: Logistic Regression
slug: logistic-regression
order: 20
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Given a dataset $$D = (X, C)$$ where $$C = \{C_1, C_2, ..., C_k\}$$ is the set of all classes, the classification task requires us to classify correctly any input $$x_i \in \mathbb{R}^K$$ to its respective class $$c \in C$$. In this article, let consider the case of two classes $$k = 2$$, or the binary classification task.

Let $$P(x, C_i)$$ be the probability of assigning class $$C_i \in C$$ to the given input $$x \in X$$. Then the binary classification task becomes a joint probability approximation task.

Applying the Bayesian rule, we have:

$$
    P(x, C_i) = P(x \mid C_i)P(C_i) = P(C_i \mid x)P(x)
$$

$$
    \Rightarrow P(C_i \mid x) = \frac{P(x \mid C_i)P(C_i)}{P(x)}
$$

$$P(x \mid C_i)$$ is called the likelihood distribution, $$P(C_i)$$ is the prior distribution, $$P(x)$$ is the evidence, and $$P(C_i \mid x)$$ is the posterior distribution.

Following the Bayesian rule, we have:

$$
\begin{aligned}
P(C_i \mid x)  & = \frac{P(x \mid C_i)P(C_i)}{P(x)} \\
& = \frac{P(x \mid C_i) P(C_i)}{ P(x, C_1) + P(x, C_2) } \\
& = \frac{P(x \mid C_i) P(C_i)}{ P(x \mid C_1)P(C_1) + P(x \mid C_2)P(C_2) }
\end{aligned}
$$

Let $$a_1 = \ln\frac{P(x \mid C_1)P(C_1)}{P(x \mid C_2)P(C_2)}$$, we have:

$$
\begin{aligned}
P(C_1 \mid x)  & = \left( \frac{P(x \mid C_1)P(C_1) + P(x \mid C_2)P(C_2)}{P(x \mid C_1)P(C_1)} \right)^{-1} \\
& = \left(1 + \frac{P(x \mid C_2)P(C_2)}{P(x \mid C_1)P(C_1)} \right)^{-1} \\
& = \left(1 + \left(\frac{P(x \mid C_1)P(C_1)}{P(x \mid C_2)P(C_2)}\right)^{-1} \right)^{-1} \\
& = \left(1 + \exp \left(-\ln\frac{P(x \mid C_1)P(C_1)}{P(x \mid C_2)P(C_2)}\right) \right)^{-1} \\
& = (1 + \exp(-a_1))^{-1} \\
& = \frac{1}{1 + \exp(-a_1)} \\
& = \sigma(a_1)
\end{aligned}
$$

<div class="math-statement" markdown="block">

The sigmoid maps any real-valued input $$z$$ to a value strictly between $$0$$ and $$1$$.

$$
\sigma(z)=\frac{1}{1+e^{-z}}, \qquad z\in\mathbb{R}.
$$

In binary logistic regression, $$z$$ is the log-odds of the positive class. When $$z=0$$, the odds are one and the predicted probability is $$\sigma(0)=\tfrac12$$.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/sigmoid.png' | relative_url }}" alt="The sigmoid rises from near zero to near one and passes through (0, 0.5).">
</figure>

By the same way, via defining $$a_2 = \ln\frac{P(x \mid C_2)P(C_2)}{P(x \mid C_1)P(C_1)}$$, we also have:

$$
    P(C_2 \mid x) = \sigma(a_2)
$$

Consider the posterior, we have:

$$
    P(C_i \mid x) = \frac{P(x \mid C_1)P(C_1)}{P(x \mid C_1)P(C_1) + P(x \mid C_2)P(C_2)}
$$

Let $$a_1 = \ln \frac{P(x \mid C_1)P(C_1)}{P(x \mid C_2)P(C_2)}$$, then

$$
\begin{aligned}
    a_1 & = \ln  (P(x \mid C_1)P(C_1)) - \ln  (P(x \mid C_2)P(C_2)) \\
        & = \ln  P(x \mid C_1) - \ln  P(x \mid C_2) + const
\end{aligned}
$$

where $$const \in \mathbb{R}$$ indicates terms that are not relevant to $$x$$.

Let assume that $$P(x \mid C_1) \sim \mathcal{N}(\mu_1, \Sigma_1)$$ and $$P(x \mid C_2) \sim \mathcal{N}(\mu_2, \Sigma_2)$$ where $$\mu_1, \mu_2 \in \mathbb{R}^k$$ and $$\Sigma_1, \Sigma_2 \in \mathbb{R}^{k \times k}$$.

From that on, we have:

$$
    P(x \mid C_1) = \frac{1}{(2\pi)^{\frac{k}{2}}} \frac{1}{\lvert \Sigma_1\rvert^{\frac{1}{2}}} \exp(-\frac{1}{2}(x - \mu_1)^T\Sigma_1(x - \mu_1))
$$

$$
    \Rightarrow \ln P(x \mid C_1) = -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_1\rvert - \frac{1}{2}(x - \mu_1)^T\Sigma_1(x - \mu_1)
$$

In the same way, we have

$$
    \Rightarrow \ln P(x \mid C_2) = -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_2\rvert - \frac{1}{2}(x - \mu_2)^T\Sigma_2(x - \mu_2)
$$

Replace these terms into $$a_1$$, we have:

$$
\begin{aligned}
    a_1 & = \ln P(x \mid C_1)P(C_1) - \ln P(x \mid C_2)P(C_2) + const \\
        & = \left[-\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_1\rvert - \frac{1}{2}(x - \mu_1)^T\Sigma_1(x - \mu_1)\right] - \left[-\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_2\rvert - \frac{1}{2}(x - \mu_2)^T\Sigma_2(x - \mu_2)\right] + const \\
        & = -\frac{1}{2}(\ln \lvert \Sigma_1\rvert - \ln \lvert \Sigma_2\rvert) - \frac{1}{2}(x^T\Sigma_1^{-1}x - x^T\Sigma_2^{-1}x) - \frac{1}{2}(\mu_1^T\Sigma_1^{-1}\mu_1 - \mu_2^T\Sigma_2^{-1}\mu_2) + (\mu_1^T\Sigma_1^{-1}x - \mu_2^T\Sigma_2^{-1}x) + const
\end{aligned}
$$

Let assume that $$\Sigma_1 = \Sigma_2 = \Sigma$$, then we have:

$$
\begin{aligned}
    a_1 & = \ln P(x \mid C_1)P(C_1) - \ln P(x \mid C_2)P(C_2) + const \\
        & = -\frac{1}{2}(\ln \lvert \Sigma_1\rvert - \ln \lvert \Sigma_2\rvert) - \frac{1}{2}(x^T\Sigma_1^{-1}x - x^T\Sigma_2^{-1}x) - \frac{1}{2}(\mu_1^T\Sigma_1^{-1}\mu_1 - \mu_2^T\Sigma_2^{-1}\mu_2) + (\mu_1^T\Sigma_1^{-1}x - \mu_2^T\Sigma_2^{-1}x) + const \\
        & = -\frac{1}{2}(\ln \lvert \Sigma\rvert - \ln \lvert \Sigma\rvert) - \frac{1}{2}(x^T\Sigma^{-1}x - x^T\Sigma^{-1}x) - \frac{1}{2}(\mu_1^T\Sigma^{-1}\mu_1 - \mu_2^T\Sigma^{-1}\mu_2) + (\mu_1^T\Sigma^{-1}x - \mu_2^T\Sigma^{-1}x) + const \\
        & = - \frac{1}{2}(\mu_1^T\Sigma^{-1}\mu_1 - \mu_2^T\Sigma^{-1}\mu_2) + (\mu_1^T - \mu_2^T)\Sigma^{-1}x + const
\end{aligned}
$$


By defining

$$
    w_0 = - \frac{1}{2}(\mu_1^T\Sigma^{-1}\mu_1 - \mu_2^T\Sigma^{-1}\mu_2) + const \in \mathbb{R}
$$

$$
    w_1 = (\mu_1^T - \mu_2^T)\Sigma^{-1} \in \mathbb{R}^k
$$

then we have

$$
    a_1 = w_0 + w_1 x
$$

<div class="math-statement" markdown="block">

Moreover, we have shown that

$$
    P(C_1 \mid x) = \sigma(a_1) = \sigma(w_0 + w_1x)
$$

The above formula is called the **Logistic Regression** model.

</div>

In conclusion, with the assumption of Gaussian distribution of the likelihood probability $$P(x \mid C_i)$$ of the class $$C_i$$, then we have the Logistic Regression for the posterior distribution of that class.

## Training the Logistic Regression model using the Gradient Descent method

We first determine the partial derivative w.r.t. $$w$$ of the Logistic Regression. Recall that the Cross-Entropy is given as follow:

$$
    L(X, Y, \hat{Y}, w) = -\frac{1}{N}\sum_{n=1}^N \left[ (1-y_n) \ln(1-\hat{y}_n) + y_n \ln(\hat{y}_n) \right]
$$

For the ease of computation, we rewrite the Logistic Regression model as:

$$
    y = \frac{1}{1 + \exp(-z)}
$$

$$
    z = w^T x + b
$$

Applying the chain rule, we have:

$$
    \frac{\delta L}{\delta w} = \frac{\delta L}{\delta \hat{y}} \frac{\delta \hat{y}}{\delta z} \frac{\delta z }{\delta w}
$$

For each term, we have:

$$
    \frac{\delta L}{\delta \hat{y}} = \frac{1-y}{1-\hat{y}} - \frac{y}{\hat{y}}
$$

$$
\begin{aligned}
\frac{\delta \hat{y}}{\delta z}
&= \frac{\delta}{\delta z} \frac{1}{1 + \exp(-z)}\\
&= -\frac{\nabla_z (1 + \exp(-z))}{(1 + \exp(-z))^2}\\
&= \frac{\exp(-z)}{(1 + \exp(-z))^2}
\end{aligned}
$$

$$
    \frac{\delta z}{\delta w} = x
$$

Notice that the form of

$$
    \frac{\delta \hat{y}}{\delta w} = \frac{1}{(1+\exp(-z))^2} = \frac{1}{1 + \exp(-z)}\frac{\exp(-z)}{1 + \exp(-z)}
$$

We can see that

$$
    \sigma(z) = \frac{1}{1 + \exp(-z)} \Rightarrow 1 - \sigma(z) = \frac{\exp(-z)}{1 + \exp(-z)}
$$

then

$$
    \frac{\delta \hat{y}}{\delta z} = \sigma(z)(1 - \sigma(z)) = \hat{y}(1 - \hat{y})
$$

<div class="math-statement" markdown="block">

Putting all together, we have:

$$
\begin{aligned}
    \frac{\delta L}{\delta w} & = \left(\frac{1 - y}{1 - \hat{y}} - \frac{y}{\hat{y}}\right) \hat{y}(1 - \hat{y}) x \\
    & = \frac{(1-y)\hat{y} - y(1 - \hat{y})}{\hat{y}(1 - \hat{y})} \hat{y}(1 - \hat{y}) x \\
    & = \left[(1-y)\hat{y} - y(1 - \hat{y})\right] x \\
    & = (\hat{y} - y) x
\end{aligned}
$$

</div>

### Partial derivative with respect to the intercept

For the $$n$$-th observation, write the score as $$z_n=w^\top x_n+b$$ and the predicted probability as $$\hat{y}_n=\sigma(z_n)$$. Its binary cross-entropy loss is

$$
\ell_n=-\left[y_n\ln(\hat{y}_n)
              +(1-y_n)\ln(1-\hat{y}_n)\right].
$$

When differentiating with respect to $$b$$, hold $$w$$, $$x_n$$, and $$y_n$$ fixed. The intercept changes the loss through $$z_n$$ and then $$\hat{y}_n$$. The chain rule gives

$$
\frac{\partial\ell_n}{\partial b}
=\frac{\partial\ell_n}{\partial\hat{y}_n}
 \frac{\partial\hat{y}_n}{\partial z_n}
 \frac{\partial z_n}{\partial b}.
$$

**1. Differentiate the loss with respect to the predicted probability.** In the second logarithm, differentiating $$1-\hat{y}_n$$ introduces a factor of $$-1$$:

$$
\begin{aligned}
\frac{\partial\ell_n}{\partial\hat{y}_n}
&=-y_n\frac{1}{\hat{y}_n}
  -(1-y_n)\frac{-1}{1-\hat{y}_n}\\
&=\frac{1-y_n}{1-\hat{y}_n}
  -\frac{y_n}{\hat{y}_n}.
\end{aligned}
$$

**2. Differentiate the sigmoid with respect to the score.** Since $$\hat{y}_n=(1+\exp(-z_n))^{-1}$$,

$$
\begin{aligned}
\frac{\partial\hat{y}_n}{\partial z_n}
&=-(1+\exp(-z_n))^{-2}\bigl(-\exp(-z_n)\bigr)\\
&=\frac{1}{1+\exp(-z_n)}
  \cdot\frac{\exp(-z_n)}{1+\exp(-z_n)}\\
&=\hat{y}_n(1-\hat{y}_n).
\end{aligned}
$$

**3. Differentiate the score with respect to the intercept.** The feature term $$w^\top x_n$$ is constant in $$b$$, so

$$
\frac{\partial z_n}{\partial b}
=\frac{\partial}{\partial b}(w^\top x_n+b)=0+1=1.
$$

Substituting these three derivatives and simplifying gives

$$
\begin{aligned}
\frac{\partial\ell_n}{\partial b}
&=\left(
  \frac{1-y_n}{1-\hat{y}_n}
  -\frac{y_n}{\hat{y}_n}
  \right)\hat{y}_n(1-\hat{y}_n)\cdot 1\\
&=(1-y_n)\hat{y}_n-y_n(1-\hat{y}_n)\\
&=\hat{y}_n-y_n\hat{y}_n-y_n+y_n\hat{y}_n\\
&=\hat{y}_n-y_n.
\end{aligned}
$$

<div class="math-statement" markdown="block">

The same intercept $$b$$ appears in every score. Since the full loss is the average $$L=\frac{1}{N}\sum_{n=1}^N\ell_n$$, its partial derivative is the average of the sample derivatives:

$$
\begin{aligned}
\frac{\partial L}{\partial b}
&=\frac{1}{N}\sum_{n=1}^N\frac{\partial\ell_n}{\partial b}\\
&=\frac{1}{N}\sum_{n=1}^N(\hat{y}_n-y_n).
\end{aligned}
$$

</div>

A positive derivative means that the average predicted probability exceeds the average label. A gradient descent step then decreases $$b$$, which decreases every score and therefore every predicted probability.

## References

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
