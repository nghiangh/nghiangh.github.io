---
title: "Hồi quy softmax"
slug: softmax-regression
order: 30
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Cho tập dữ liệu $$D = (X, C)$$, trong đó $$C = \{C_1, C_2, ..., C_k\}$$ là tập các lớp. Bài toán phân loại yêu cầu gán đúng đầu vào $$x_i \in \mathbb{R}^K$$ cho lớp tương ứng $$c \in C$$.

Trong trường hợp này, ta có:

$$
P(C_i \mid x) = \frac{P(x \mid C_i)P(C_i)}{P(x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(C_j, x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(x \mid C_j)P(C_j)}
$$

<div class="math-statement" markdown="block">

Hãy định nghĩa $$a_i = \ln P(x \mid C_i)P(C_i)$$, ta có:

$$
\begin{aligned}
    P(C_i \mid x)  & = \frac{\exp (\ln (P(x \mid C_i)P(C_i)))}{\sum_{j=1}^{k} \exp (\ln (P(x \mid C_j)P(C_j)))} \\
                & = \frac{\exp (a_i)}{\sum_{j=1}^{k} \exp (a_j)}
\end{aligned}
$$

Lần trái của (2) được gọi là **Hàm softmax** trên vectơ $$a = (a_1, a_2, ..., a_k) \in \mathbb{R}^k$$.

</div>

Sau đó, ta có:

$$
P(C_i \mid x) = \frac{P(x \mid C_i)P(C_i)}{P(x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(C_j, x)} = \frac{P(x \mid C_i)P(C_i)}{\sum_{j=1}^{k} P(x \mid C_j)P(C_j)}
$$

Hãy định nghĩa $$a_i = \ln P(x \mid C_i)P(C_i)$$, ta có:

$$
\begin{aligned}
    P(C_i \mid x)  & = \frac{\exp (\ln (P(x \mid C_i)P(C_i)))}{\sum_{j=1}^{k} \exp (\ln (P(x \mid C_j)P(C_j)))} \\
                & = \frac{\exp (a_i)}{\sum_{j=1}^{k} \exp (a_j)}
\end{aligned}
$$

Như cách tiếp cận tương tự, hãy giả sử phân phối xác suất theo phân phối Gauss $$P(x \mid C_i) \sim \mathbb{N}(\mu_i, \Sigma_i)$$. Vậy ta có:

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

Do đó

$$
\begin{aligned}
    \exp (a_i)    & = \exp \left( -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_i
vert - \frac{1}{2}x^T\Sigma_i^{-1}x - \frac{1}{2}\mu_i^T\Sigma_i^{-1}\mu_i + \mu_i^T\Sigma_i^{-1}x + \ln C_i \right) \\
                & = \exp \left( -\frac{k}{2}\ln (2\pi) - \frac{1}{2}\ln \lvert \Sigma_i
vert - \frac{1}{2}x^T\Sigma_i^{-1}x\right)\exp \left( - \frac{1}{2}\mu_i^T\Sigma_i^{-1}\mu_i + \mu_i^T\Sigma_i^{-1}x + \ln C_i \right)
\end{aligned}
$$

Bây giờ giả sử rằng $$\Sigma_1 = \Sigma_2 = \Sigma_3 = ... = \Sigma_k = \Sigma$$, ta có:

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

Để định nghĩa

$$
w_{i0} = -\frac{1}{2}\mu_i^T\Sigma^{-1}\mu_i + \ln C_i
$$

$$
w_{i1} = \mu_i^T\Sigma^{-1}x
$$

<div class="math-statement" markdown="block">

Ta đã có

$$
P(C_i \mid x) = \frac{\exp (w_{i0} + w_{i1}x)}{\sum_{j=1}^{k} \exp (w_{j0} + w_{j1}x)}
$$

Công thức trên được gọi là mô hình **Hồi quy softmax**.

</div>

Kết luận, với giả định phân phối Gauss của xác suất xác suất $$P(x \mid C_i)$$ của lớp $$C_i$$, sau đó ta có Softmax Regression cho phân phối sau cùng của lớp đó.

Nói chung, lỗ Cross-Entropy được đưa ra như sau:

$$
L(X, Y \hat{Y}, w) = - \frac{1}{N}\sum_{n=1}^N \sum_{c=1}^C y_{n, c} \cdot \log (\hat{y}_{n, c})
$$

Để dễ dàng tính toán, ta viết lại sự lùi Softmax như sau:

$$
y_c = \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)}
$$

nơi

$$
z = w^T x + b
$$

với

$$
z = [z_1, z_2, ..., z_C]^T \in \mathbb{R}^{C}, \quad z_c = w_c^T x + b \quad (\forall c \in \{1, 2, ..C\})
$$

và

$$
w = [w_1, w_2, ..., w_C]^T \in \mathbb{R}^{C \times d}, \quad w_c \in \mathbb{R}^{d}
$$

Theo quy tắc chuỗi, ta có:

$$
\begin{aligned}
    \frac{\delta L}{\delta w} & = \left( \sum_{c=1}^{C} \frac{\delta L}{\delta \hat{y}_c} \frac{\delta \hat{y}_c}{\delta z_k} \right) \cdot \frac{\delta z_k}{\delta w} 
\end{aligned}
$$

Đối với mỗi nhiệm kỳ:

$$
\frac{\delta L}{\delta \hat{y}_c} = -\frac{y_c}{\hat{y}_c}
$$

Trong trường hợp $$c = k$$, ta có:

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

Trong trường hợp $$c \neq k$$, ta có:

$$
\begin{aligned}
    \frac{\delta \hat{y}_c}{\delta z_k} & = \frac{\delta}{\delta z_k} \frac{\exp (z_c)}{\sum_{k=1}^C \exp (z_k)} \\
    & = \frac{\frac{\delta }{\delta z_k} \exp (z_c) \cdot \sum_{l=1}^C \exp (z_l) - \exp (z_c) \cdot \frac{\delta}{\delta z_k} \sum_{l=1}^C \exp (z_l)}{\left( \sum_{l=1}^C \exp (z_l) \right)^2} \\
    & = -\frac{\exp (z_k)}{\sum_{l=1}^C \exp (z_l)} \frac{\exp (z_c)}{\sum_{l=1}^C \exp (z_l)} \\
    & = -\hat{y}_k \hat{y}_c
\end{aligned}
$$

và

$$
\frac{\delta z_k}{\delta w} = x
$$

Để mục đích này, nếu $$c = k$$:

$$
\frac{\delta L}{\delta w} = \left( -\frac{y_k}{\hat{y}_k}\right) \hat{y}_k(1 - \hat{y}_k) \cdot x = - y_k (1 - \hat{y}_k) \cdot x
$$

Nếu không, nếu $$c \neq k$$ thì

$$
\frac{\delta L}{\delta w} = \sum_{c \neq k} \left( -\frac{y_c}{\hat{y}_c} \right) \left(-\hat{y}_c \hat{y}_k \right) x = \sum_{c \neq k}^C y_c \hat{y}_k \cdot x = \hat{y}_k \sum_{c \neq k} y_c \cdot x
$$

Nhìn thấy $$\sum_{c=1}^C y_c = 1 \Leftrightarrow \sum_{c \neq k} y_c = 1 - y_k$$. Từ bây giờ:

$$
\frac{\delta L}{\delta w} = -y_k (1 - \hat{y}_k) \cdot x + \hat{y}_k (1 - y_k) \cdot x = (\hat{y}_k - y_k) \cdot x
$$


### Đạo hàm riêng theo hệ số chệch {#partial-derivative-with-respect-to-the-bias}

Trước tiên hãy xem xét một độ chệch riêng biệt cho mỗi lớp, với $$b=(b_1,\ldots,b_C)^\top$$. Đối với quan sát $$n$$, hãy

$$
z_{n,c}=w_c^\top x_n+b_c,\qquad
S_n=\sum_{j=1}^C\exp(z_{n,j}).
$$

Sự xác suất dự đoán và mất tích entropy chéo cho quan sát này là

$$
\hat y_{n,c}=\frac{\exp(z_{n,c})}{S_n},
\qquad
\ell_n=-\sum_{c=1}^C y_{n,c}\ln\hat y_{n,c}.
$$

**1. Tìm ra điểm nào phụ thuộc vào độ chệch.** Giữ trọng số và đầu vào cố định, chỉ số của lớp $$k$$ phụ thuộc trực tiếp vào $$b_k$$:

$$
\frac{\partial z_{n,j}}{\partial b_k}
=
\begin{cases}
1, & j=k,\\
0, & j\neq k.
\end{cases}
$$

Mỗi xác suất dự đoán vẫn phụ thuộc vào $$b_k$$ đến $$S_n$$. Đặc biệt là $$\partial S_n/\partial b_k=\exp(z_{n,k})$$.

**2. Đạo hàm của logarit của mỗi khả năng dự đoán.** Lấy logarit sẽ mang lại $$\ln\hat y_{n,c}=z_{n,c}-\ln S_n$$. Quy tắc chuỗi sau đó cho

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

**3. Tổng tổng số các khoản đóng góp cho thiệt hại.** Chia tách thuật ngữ cho $$c=k$$ từ các thuật ngữ còn lại:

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

Dòng thứ ba sử dụng $$\sum_{c=1}^C y_{n,c}=1$$, do đó là $$\sum_{c\neq k}y_{n,c}=1-y_{n,k}$$. Vì mất tập là $$L=\frac{1}{N}\sum_{n=1}^N\ell_n$$, thành phần gradient của nó là

$$
\begin{aligned}
\frac{\partial L}{\partial b_k}
&=\frac{1}{N}\sum_{n=1}^N
  \frac{\partial\ell_n}{\partial b_k}\\
&=\frac{1}{N}\sum_{n=1}^N(\hat y_{n,k}-y_{n,k}).
\end{aligned}
$$

**Nếu một độ chệch scalar được chia sẻ bởi tất cả các lớp.** Đối với chỉ số $$z_{n,c}=w_c^\top x_n+b$$ trước đó với cùng một điểm số $$b$$ trong mọi điểm số, softmax hủy bỏ yếu tố chung:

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

Do đó, các xác suất và lỗ là độc lập với scalar chia sẻ, đưa ra $$\partial L/\partial b=0$$.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
