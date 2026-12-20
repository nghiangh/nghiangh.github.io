---
title: Softmax Regression
slug: softmax-regression
order: 30
topics: [machine-learning]
lang: en
math: true
authors: [nghia-hieu-nguyen]
---

Given a dataset $$D = (X, C)$$ where $$C = \{C_1, C_2, ..., C_k\}$$ is the set of all classes, the classification task requires us to classify correctly any input $$x_i \in \mathbb{R}^K$$ to its respective class $$c \in C$$.

In this case, we have:

$$
P(C_i \mid x) = \frac{P(x \mid C_i)P(C_i)}{P(x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(C_j, x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(x \mid C_j)P(C_j)}
$$

<div class="math-statement" markdown="block">

Let define $$a_i = \ln P(x \mid C_i)P(C_i)$$, we have:

$$
\begin{aligned}
    P(C_i \mid x)  & = \frac{\exp (\ln (P(x \mid C_i)P(C_i)))}{\sum_{j=1}^{k} \exp (\ln (P(x \mid C_j)P(C_j)))} \\
                & = \frac{\exp (a_i)}{\sum_{j=1}^{k} \exp (a_j)}
\end{aligned}
$$

The left handside of (2) is called the **Softmax function** on the vector $$a = (a_1, a_2, ..., a_k) \in \mathbb{R}^k$$.

</div>

Then, we have:

$$
P(C_i \mid x) = \frac{P(x \mid C_i)P(C_i)}{P(x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(C_j, x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(x \mid C_j)P(C_j)}
$$

Let define $$a_i = \ln P(x \mid C_i)P(C_i)$$, we have:

$$
\begin{aligned}
    P(C_i \mid x)  & = \frac{\exp (\ln (P(x \mid C_i)P(C_i)))}{\sum_{j=1}^{k} \exp (\ln (P(x \mid C_j)P(C_j)))} \\
                & = \frac{\exp (a_i)}{\sum_{j=1}^{k} \exp (a_j)}
\end{aligned}
$$

As the same approach, let assume the likelihood distribution follows the Gaussian distribution $$P(x \mid C_i) \sim \mathbb{N}(\mu_i, \Sigma_i)$$. Then we have:

$$
P(x \mid C_i) = \frac{1}{(2\pi)^{\frac{k}{2}}} \frac{1}{\lvert \Sigma_i
vert^{\frac{1}{2}}} \exp (-\frac{1}{2}(x - \mu_i)^T\Sigma_i(x - \mu_i))
$$

$$
\begin{aligned}
    \Rightarrow \ln P(x \mid C_i)    & = -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_i
vert - \frac{1}{2}(x - \mu_i)^T\Sigma_i(x - \mu_i) \\
                                & = -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_i
vert - \frac{1}{2}x^T\Sigma_i^{-1}x - \frac{1}{2}\mu_i^T\Sigma_i^{-1}\mu_i + \mu_i^T\Sigma_i^{-1}x
\end{aligned}
$$

Hence

$$
\begin{aligned}
    \exp (a_i)    & = \exp \left( -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_i
vert - \frac{1}{2}x^T\Sigma_i^{-1}x - \frac{1}{2}\mu_i^T\Sigma_i^{-1}\mu_i + \mu_i^T\Sigma_i^{-1}x + \ln C_i \right) \\
                & = \exp \left( -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_i
vert - \frac{1}{2}x^T\Sigma_i^{-1}x\right)\exp \left( - \frac{1}{2}\mu_i^T\Sigma_i^{-1}\mu_i + \mu_i^T\Sigma_i^{-1}x + \ln C_i \right)
\end{aligned}
$$

Now assume that $$\Sigma_1 = \Sigma_2 = \Sigma_3 = ... = \Sigma_k = \Sigma$$, we have:

$$
\begin{aligned}
        P(C_i \mid x)  & = \frac{\exp (a_i)}{\sum_{j=1}^{k} \exp (a_j)} \\
                    & = \frac{\exp \left( -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma
vert - \frac{1}{2}x^T\Sigma^{-1}x\right)\exp \left( - \frac{1}{2}\mu_i^T\Sigma^{-1}\mu_i + \mu_i^T\Sigma^{-1}x + \ln C_i \right)}{\sum_{j=1}^k \exp \left( -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma
vert - \frac{1}{2}x^T\Sigma^{-1}x\right)\exp \left( - \frac{1}{2}\mu_j^T\Sigma^{-1}\mu_j + \mu_j^T\Sigma^{-1}x + \ln C_j \right)} \\
                    & = \frac{\exp \left( - \frac{1}{2}\mu_i^T\Sigma^{-1}\mu_i + \mu_i^T\Sigma^{-1}x + \ln C_i \right)}{\sum_{j=1}^k \exp \left( - \frac{1}{2}\mu_j^T\Sigma^{-1}\mu_j + \mu_j^T\Sigma^{-1}x + \ln C_j \right)} \\
                    & = \frac{\exp \left( - \frac{1}{2}\mu_i^T\Sigma^{-1}\mu_i + \ln C_i + \mu_i^T\Sigma^{-1}x \right)}{\sum_{j=1}^k \exp \left( - \frac{1}{2}\mu_j^T\Sigma^{-1}\mu_j + \ln C_j + \mu_j^T\Sigma^{-1}x \right)} 
\end{aligned}
$$

Let define

$$
w_{i0} = -\frac{1}{2}\mu_i^T\Sigma^{-1}\mu_i + \ln C_i
$$

$$
w_{i1} = \mu_i^T\Sigma^{-1}x
$$

<div class="math-statement" markdown="block">

We have

$$
P(C_i \mid x) = \frac{\exp (w_{i0} + w_{i1}x)}{\sum_{j=1}^{k} \exp (w_{j0} + w_{j1}x)}
$$

The above formula is called the **Softmax Regression** model.

</div>

In conclusion, with the assumption of Gaussian distribution of the likelihood probability $$P(x \mid C_i)$$ of the class $$C_i$$, then we have the Softmax Regression for the posterior distribution of that class.

In general term, the Cross-Entropy loss is given as:

$$
L(X, Y \hat{Y}, w) = - \frac{1}{N}\sum_{n=1}^N \sum_{c=1}^C y_{n, c} \cdot \log (\hat{y}_{n, c})
$$

For the ease of computation, we rewrite the Softmax Regression as:

$$
y_c = \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)}
$$

where

$$
z = w^T x + b
$$

with

$$
z = [z_1, z_2, ..., z_C]^T \in \mathbb{R}^{C}, \quad z_c = w_c^T x + b \quad (\forall c \in \{1, 2, ..C\})
$$

and

$$
w = [w_1, w_2, ..., w_C]^T \in \mathbb{R}^{C \times d}, \quad w_c \in \mathbb{R}^{d}
$$

Follow the chain rule, we have:

$$
\begin{aligned}
    \frac{\delta L}{\delta w} & = \left( \sum_{c=1}^{C} \frac{\delta L}{\delta \hat{y}_c} \frac{\delta \hat{y}_c}{\delta z_k} \right) \cdot \frac{\delta z_k}{\delta w} 
\end{aligned}
$$

For each term:

$$
\frac{\delta L}{\delta \hat{y}_c} = -\frac{y_c}{\hat{y}_c}
$$

In the case $$c = k$$, we have:

$$
\begin{aligned}
    \frac{\delta \hat{y}_c}{\delta z_c} & = \frac{\delta}{\delta z_c} \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)} \\
    & = \frac{\frac{\delta }{\delta z_c} \exp (z_c) \cdot \sum_{k=1}^C \exp (z_k) - \exp (z_c) \cdot \frac{\delta}{\delta z_c} \sum_{k=1}^C \exp (z_k)}{\left( \sum_{k=1}^C \exp (z_k) \right)^2} \\
    & = \frac{\exp (z_c) \sum_{k=1}^C \exp (z_k) - \exp (z_c)^2}{\left( \sum_{k=1}^C \exp (z_k) \right)^2} \\
    & = \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)} \cdot \frac{\sum_{k-1}^C \exp (z_k) - \exp (z_c)}{\sum_{k=1}^C \exp (z_k)} \\
    & = \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)} \left(1 - \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)}\right) \\
    & = \hat{y}_c (1 - \hat{y}_c)
\end{aligned}
$$

In the case $$c \neq k$$, we have:

$$
\begin{aligned}
    \frac{\delta \hat{y}_c}{\delta z_k} & = \frac{\delta}{\delta z_k} \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)} \\
    & = \frac{\frac{\delta }{\delta z_k} \exp (z_c) \cdot \sum_{l=1}^C \exp (z_l) - \exp (z_c) \cdot \frac{\delta}{\delta z_k} \sum_{l=1}^C \exp (z_l)}{\left( \sum_{l=1}^C \exp (z_l) \right)^2} \\
    & = -\frac{\exp (z_k)}{\sum_{l=1}^C \exp (z_l)} \frac{\exp (z_c)}{\sum_{l=1}^C \exp (z_l)} \\
    & = -\hat{y}_k \hat{y}_c
\end{aligned}
$$

and

$$
\frac{\delta z_k}{\delta w} = x
$$

To this end, if $$c = k$$:

$$
\frac{\delta L}{\delta w} = \left( -\frac{y_k}{\hat{y}_k}\right) \hat{y}_k(1 - \hat{y}_k) \cdot x = - y_k (1 - \hat{y}_k) \cdot x
$$

otherwise, if $$c \neq k$$ then

$$
\frac{\delta L}{\delta w} = \sum_{c \neq k} \left( -\frac{y_c}{\hat{y}_c} \right) \left(-\hat{y}_c \hat{y}_k \right) x = \sum_{c \neq k}^C y_c \hat{y}_k \cdot x = \hat{y}_k \sum_{c \neq k} y_c \cdot x
$$

Notice that $$\sum_{c=1}^C y_c = 1 \Leftrightarrow \sum_{c \neq k} y_c = 1 - y_k$$. From this on:

$$
\frac{\delta L}{\delta w} = -y_k (1 - \hat{y}_k) \cdot x + \hat{y}_k (1 - y_k) \cdot x = (\hat{y}_k - y_k) \cdot x
$$


### Partial derivative with respect to the bias

First consider a separate bias for each class, with $$b=(b_1,\ldots,b_C)^\top$$. For observation $$n$$, let

$$
z_{n,c}=w_c^\top x_n+b_c,\qquad
S_n=\sum_{j=1}^C\exp(z_{n,j}).
$$

The predicted probability and cross-entropy loss for this observation are

$$
\hat y_{n,c}=\frac{\exp(z_{n,c})}{S_n},
\qquad
\ell_n=-\sum_{c=1}^C y_{n,c}\ln\hat y_{n,c}.
$$

**1. Find which scores depend on the bias.** Holding the weights and input fixed, only the score of class $$k$$ depends directly on $$b_k$$:

$$
\frac{\partial z_{n,j}}{\partial b_k}
=
\begin{cases}
1, & j=k,\\
0, & j\neq k.
\end{cases}
$$

Every predicted probability still depends on $$b_k$$ through $$S_n$$. In particular, $$\partial S_n/\partial b_k=\exp(z_{n,k})$$.

**2. Differentiate the log of each predicted probability.** Taking the logarithm gives $$\ln\hat y_{n,c}=z_{n,c}-\ln S_n$$. The chain rule then gives

$$
\begin{aligned}
\frac{\partial\ln\hat y_{n,c}}{\partial b_k}
&=\frac{\partial z_{n,c}}{\partial b_k}
  -\frac{1}{S_n}\frac{\partial S_n}{\partial b_k}\\
&=\frac{\partial z_{n,c}}{\partial b_k}
  -\frac{\exp(z_{n,k})}{S_n}\\
&=
\begin{cases}
1-\hat y_{n,k}, & c=k,\\
-\hat y_{n,k}, & c\neq k.
\end{cases}
\end{aligned}
$$

**3. Sum the contributions to the loss.** Separate the term for $$c=k$$ from the remaining terms:

$$
\begin{aligned}
\frac{\partial\ell_n}{\partial b_k}
&=-\sum_{c=1}^C y_{n,c}
  \frac{\partial\ln\hat y_{n,c}}{\partial b_k}\\
&=-y_{n,k}(1-\hat y_{n,k})
  +\hat y_{n,k}\sum_{c\neq k}y_{n,c}\\
&=-y_{n,k}+y_{n,k}\hat y_{n,k}
  +\hat y_{n,k}(1-y_{n,k})\\
&=\hat y_{n,k}-y_{n,k}.
\end{aligned}
$$

The third line uses $$\sum_{c=1}^C y_{n,c}=1$$, so $$\sum_{c\neq k}y_{n,c}=1-y_{n,k}$$. Since the training loss is $$L=\frac{1}{N}\sum_{n=1}^N\ell_n$$, its gradient component is

$$
\begin{aligned}
\frac{\partial L}{\partial b_k}
&=\frac{1}{N}\sum_{n=1}^N
  \frac{\partial\ell_n}{\partial b_k}\\
&=\frac{1}{N}\sum_{n=1}^N(\hat y_{n,k}-y_{n,k}).
\end{aligned}
$$

**If one scalar bias is shared by all classes.** For the earlier notation $$z_{n,c}=w_c^\top x_n+b$$ with the same scalar $$b$$ in every score, softmax cancels the common factor:

$$
\begin{aligned}
\hat y_{n,c}
&=\frac{\exp(w_c^\top x_n+b)}
        {\sum_{j=1}^C\exp(w_j^\top x_n+b)}\\
&=\frac{\exp(b)\exp(w_c^\top x_n)}
        {\exp(b)\sum_{j=1}^C\exp(w_j^\top x_n)}\\
&=\frac{\exp(w_c^\top x_n)}
        {\sum_{j=1}^C\exp(w_j^\top x_n)}.
\end{aligned}
$$

The probabilities and loss are therefore independent of the shared scalar, giving $$\partial L/\partial b=0$$.

## References

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
