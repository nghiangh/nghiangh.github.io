---
title: "Hồi quy logistic"
slug: logistic-regression
order: 20
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Cho tập dữ liệu $$D = (X, C)$$, trong đó $$C = \{C_1, C_2, ..., C_k\}$$ là tập các lớp. Bài toán phân loại yêu cầu gán đúng đầu vào $$x_i \in \mathbb{R}^K$$ cho lớp tương ứng $$c \in C$$. Trong bài này, ta xét trường hợp có hai lớp $$k = 2$$, tức bài toán phân loại nhị phân.

Cho $$P(x, C_i)$$ là khả năng gán lớp $$C_i \in C$$ cho đầu vào $$x \in X$$. Sau đó, nhiệm vụ phân loại nhị phân trở thành nhiệm vụ gần gũi xác suất chung.

Sử dụng quy tắc Bayesian, ta có:

$$
    P(x, C_i) = P(x \mid C_i)P(C_i) = P(C_i \mid x)P(x)
$$

$$
    \Rightarrow P(C_i \mid x) = \frac{P(x \mid C_i)P(C_i)}{P(x)}
$$

$$P(x \mid C_i)$$ được gọi là phân phối xác suất, $$P(C_i)$$ là phân phối trước, $$P(x)$$ là bằng chứng, và $$P(C_i \mid x)$$ là phân phối sau.

Theo quy tắc Bayesian, ta có:

$$
\begin{aligned}
P(C_i \mid x)  & = \frac{P(x \mid C_i)P(C_i)}{P(x)} \\
& = \frac{P(x \mid C_i) P(C_i)}{ P(x, C_1) + P(x, C_2) } \\
& = \frac{P(x \mid C_i) P(C_i)}{ P(x \mid C_1)P(C_1) + P(x \mid C_2)P(C_2) }
\end{aligned}
$$

Hãy để $$a_1 = \ln\frac{P(x \mid C_1)P(C_1)}{P(x \mid C_2)P(C_2)}$$, ta có:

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

Các sigmoid bản đồ bất kỳ đầu vào giá trị thực $$z$$ đến một giá trị nghiêm ngặt giữa $$0$$ và $$1$$.

$$
\sigma(z)=\frac{1}{1+e^{-z}}, \qquad z\in\mathbb{R}.
$$

Trong sự lùi lại hậu cần nhị phân, $$z$$ là số log-odd của lớp tích cực. Khi $$z=0$$, tỷ lệ cược là một và xác suất dự đoán là $$\sigma(0)=\tfrac12$$.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/sigmoid.png' | relative_url }}" alt="Hàm sigmoid tăng từ gần 0 đến gần 1 và đi qua (0; 0,5).">
</figure>

Bằng cách tương tự, thông qua định nghĩa $$a_2 = \ln\frac{P(x \mid C_2)P(C_2)}{P(x \mid C_1)P(C_1)}$$, ta cũng có:

$$
    P(C_2 \mid x) = \sigma(a_2)
$$

Hãy xem xét phía sau, ta có:

$$
    P(C_i \mid x) = \frac{P(x \mid C_1)P(C_1)}{P(x \mid C_1)P(C_1) + P(x \mid C_2)P(C_2)}
$$

Để $$a_1 = \ln \frac{P(x \mid C_1)P(C_1)}{P(x \mid C_2)P(C_2)}$$, thì

$$
\begin{aligned}
    a_1 & = \ln  (P(x \mid C_1)P(C_1)) - \ln  (P(x \mid C_2)P(C_2)) \\
        & = \ln  P(x \mid C_1) - \ln  P(x \mid C_2) + const
\end{aligned}
$$

Khi $$const \in \mathbb{R}$$ chỉ ra các thuật ngữ không theo $$x$$.

Hãy giả sử rằng $$P(x \mid C_1) \sim \mathcal{N}(\mu_1, \Sigma_1)$$ và $$P(x \mid C_2) \sim \mathcal{N}(\mu_2, \Sigma_2)$$ trong đó $$\mu_1, \mu_2 \in \mathbb{R}^k$$ và $$\Sigma_1, \Sigma_2 \in \mathbb{R}^{k \times k}$$.

Từ đó, ta có:

$$
    P(x \mid C_1) = \frac{1}{(2\pi)^{\frac{k}{2}}} \frac{1}{\lvert \Sigma_1\rvert^{\frac{1}{2}}} \exp(-\frac{1}{2}(x - \mu_1)^T\Sigma_1(x - \mu_1))
$$

$$
    \Rightarrow \ln P(x \mid C_1) = -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_1\rvert - \frac{1}{2}(x - \mu_1)^T\Sigma_1(x - \mu_1)
$$

Cũng như vậy, ta cũng có

$$
    \Rightarrow \ln P(x \mid C_2) = -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_2\rvert - \frac{1}{2}(x - \mu_2)^T\Sigma_2(x - \mu_2)
$$

Thay thế các thuật ngữ này vào $$a_1$$, ta có:

$$
\begin{aligned}
    a_1 & = \ln P(x \mid C_1)P(C_1) - \ln P(x \mid C_2)P(C_2) + const \\
        & = \left[-\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_1\rvert - \frac{1}{2}(x - \mu_1)^T\Sigma_1(x - \mu_1)\right] - \left[-\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_2\rvert - \frac{1}{2}(x - \mu_2)^T\Sigma_2(x - \mu_2)\right] + const \\
        & = -\frac{1}{2}(\ln \lvert \Sigma_1\rvert - \ln \lvert \Sigma_2\rvert) - \frac{1}{2}(x^T\Sigma_1^{-1}x - x^T\Sigma_2^{-1}x) - \frac{1}{2}(\mu_1^T\Sigma_1^{-1}\mu_1 - \mu_2^T\Sigma_2^{-1}\mu_2) + (\mu_1^T\Sigma_1^{-1}x - \mu_2^T\Sigma_2^{-1}x) + const
\end{aligned}
$$

Hãy giả sử rằng $$\Sigma_1 = \Sigma_2 = \Sigma$$, sau đó ta có:

$$
\begin{aligned}
    a_1 & = \ln P(x \mid C_1)P(C_1) - \ln P(x \mid C_2)P(C_2) + const \\
        & = -\frac{1}{2}(\ln \lvert \Sigma_1\rvert - \ln \lvert \Sigma_2\rvert) - \frac{1}{2}(x^T\Sigma_1^{-1}x - x^T\Sigma_2^{-1}x) - \frac{1}{2}(\mu_1^T\Sigma_1^{-1}\mu_1 - \mu_2^T\Sigma_2^{-1}\mu_2) + (\mu_1^T\Sigma_1^{-1}x - \mu_2^T\Sigma_2^{-1}x) + const \\
        & = -\frac{1}{2}(\ln \lvert \Sigma\rvert - \ln \lvert \Sigma\rvert) - \frac{1}{2}(x^T\Sigma^{-1}x - x^T\Sigma^{-1}x) - \frac{1}{2}(\mu_1^T\Sigma^{-1}\mu_1 - \mu_2^T\Sigma^{-1}\mu_2) + (\mu_1^T\Sigma^{-1}x - \mu_2^T\Sigma^{-1}x) + const \\
        & = - \frac{1}{2}(\mu_1^T\Sigma^{-1}\mu_1 - \mu_2^T\Sigma^{-1}\mu_2) + (\mu_1^T - \mu_2^T)\Sigma^{-1}x + const
\end{aligned}
$$


Bằng cách xác định

$$
    w_0 = - \frac{1}{2}(\mu_1^T\Sigma^{-1}\mu_1 - \mu_2^T\Sigma^{-1}\mu_2) + const \in \mathbb{R}
$$

$$
    w_1 = (\mu_1^T - \mu_2^T)\Sigma^{-1} \in \mathbb{R}^k
$$

thì ta có

$$
    a_1 = w_0 + w_1 x
$$

<div class="math-statement" markdown="block">

Hơn nữa, ta đã chứng minh rằng

$$
    P(C_1 \mid x) = \sigma(a_1) = \sigma(w_0 + w_1x)
$$

Công thức trên được gọi là mô hình **Hồi quy logistic**.

</div>

Kết luận, với giả định phân phối Gauss của xác suất xác suất $$P(x \mid C_i)$$ của lớp $$C_i$$, sau đó ta có sự Khôi phục Logistic cho phân phối sau cùng của lớp đó.

## Huấn luyện mô hình hồi quy logistic bằng phương pháp hạ gradient {#training-the-logistic-regression-model-using-the-gradient-descent-method}

Trước tiên ta xác định dẫn xuất phân theo $$w$$ của Lập ngược Logistics. Hãy nhớ rằng Cross-Entropy được đưa ra như sau:

$$
    L(X, Y, \hat{Y}, w) = -\frac{1}{N}\sum_{n=1}^N \left[ (1-y_n) \ln(1-\hat{y}_n) + y_n \ln(\hat{y}_n) \right]
$$

Để dễ dàng tính toán, ta viết lại mô hình Lập ngược Logistic như sau:

$$
    y = \frac{1}{1 + \exp(-z)}
$$

$$
    z = w^T x + b
$$

Sử dụng quy tắc chuỗi, ta có:

$$
    \frac{\delta L}{\delta w} = \frac{\delta L}{\delta \hat{y}} \frac{\delta \hat{y}}{\delta z} \frac{\delta z }{\delta w}
$$

Đối với mỗi nhiệm kỳ, ta có:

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

Lưu ý rằng hình thức của

$$
    \frac{\delta \hat{y}}{\delta w} = \frac{1}{(1+\exp(-z))^2} = \frac{1}{1 + \exp(-z)}\frac{\exp(-z)}{1 + \exp(-z)}
$$

Ta có thể thấy điều đó

$$
    \sigma(z) = \frac{1}{1 + \exp(-z)} \Rightarrow 1 - \sigma(z) = \frac{\exp(-z)}{1 + \exp(-z)}
$$

Vậy thì

$$
    \frac{\delta \hat{y}}{\delta z} = \sigma(z)(1 - \sigma(z)) = \hat{y}(1 - \hat{y})
$$

<div class="math-statement" markdown="block">

Đặt tất cả cùng nhau, ta có:

$$
\begin{aligned}
    \frac{\delta L}{\delta w} & = \left(\frac{1 - y}{1 - \hat{y}} - \frac{y}{\hat{y}}\right) \hat{y}(1 - \hat{y}) x \\
    & = \frac{(1-y)\hat{y} - y(1 - \hat{y})}{\hat{y}(1 - \hat{y})} \hat{y}(1 - \hat{y}) x \\
    & = \left[(1-y)\hat{y} - y(1 - \hat{y})\right] x \\
    & = (\hat{y} - y) x
\end{aligned}
$$

</div>

### Đạo hàm riêng theo hệ số chặn {#partial-derivative-with-respect-to-the-intercept}

Đối với quan sát thứ $$n$$, ghi điểm là $$z_n=w^\top x_n+b$$ và xác suất dự đoán là $$\hat{y}_n=\sigma(z_n)$$. Sự mất mát của nó trong sự chuyển đổi phân tử là

$$
\ell_n=-\left[y_n\ln(\hat{y}_n)
              +(1-y_n)\ln(1-\hat{y}_n)\right].
$$

Khi phân biệt đối với $$b$$, giữ $$w$$, $$x_n$$ và $$y_n$$ cố định. Việc chặn biến mất thành $$z_n$$ và sau đó là $$\hat{y}_n$$. Quy tắc chuỗi cho

$$
\frac{\partial\ell_n}{\partial b}
=\frac{\partial\ell_n}{\partial\hat{y}_n}
 \frac{\partial\hat{y}_n}{\partial z_n}
 \frac{\partial z_n}{\partial b}.
$$

**1. Sự khác biệt về tổn thất với khả năng dự đoán.** Trong số logarithm thứ hai, phân biệt $$1-\hat{y}_n$$ đưa ra một nhân tố $$-1$$:

$$
\begin{aligned}
\frac{\partial\ell_n}{\partial\hat{y}_n}
&=-y_n\frac{1}{\hat{y}_n}
  -(1-y_n)\frac{-1}{1-\hat{y}_n}\\
&=\frac{1-y_n}{1-\hat{y}_n}
  -\frac{y_n}{\hat{y}_n}.
\end{aligned}
$$

**2. Hãy phân biệt các sigmoid đối với điểm số.** Kể từ $$\hat{y}_n=(1+\exp(-z_n))^{-1}$$,

$$
\begin{aligned}
\frac{\partial\hat{y}_n}{\partial z_n}
&=-(1+\exp(-z_n))^{-2}\bigl(-\exp(-z_n)\bigr)\\
&=\frac{1}{1+\exp(-z_n)}
  \cdot\frac{\exp(-z_n)}{1+\exp(-z_n)}\\
&=\hat{y}_n(1-\hat{y}_n).
\end{aligned}
$$

**3. Hãy phân biệt điểm số với việc chặn.** Thuật ngữ tính năng $$w^\top x_n$$ là liên tục trong $$b$$, vì vậy

$$
\frac{\partial z_n}{\partial b}
=\frac{\partial}{\partial b}(w^\top x_n+b)=0+1=1.
$$

Thay thế ba đạo hàm này và đơn giản hóa cho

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

Cùng điểm $$b$$ xuất hiện trong mỗi điểm. Vì mất mát đầy đủ là trung bình $$L=\frac{1}{N}\sum_{n=1}^N\ell_n$$, đạo hàm riêng của nó là trung bình các dẫn xuất mẫu:

$$
\begin{aligned}
\frac{\partial L}{\partial b}
&=\frac{1}{N}\sum_{n=1}^N\frac{\partial\ell_n}{\partial b}\\
&=\frac{1}{N}\sum_{n=1}^N(\hat{y}_n-y_n).
\end{aligned}
$$

</div>

Một đạo hàm tích cực có nghĩa là tỷ lệ dự đoán trung bình vượt quá mức nhãn trung bình. Một bước giảm gradient sau đó giảm $$b$$, làm giảm mọi điểm và do đó mọi xác suất dự đoán.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
