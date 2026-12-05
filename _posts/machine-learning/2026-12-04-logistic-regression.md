---
title: Logistic Regression
slug: logistic-regression
topics: [machine-learning]
lang: en
math: true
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
