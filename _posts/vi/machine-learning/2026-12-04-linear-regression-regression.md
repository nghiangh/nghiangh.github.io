---
title: "Hồi quy tuyến tính"
slug: linear-regression
order: 10
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## Định nghĩa {#definition}

Cho tập dữ liệu $$(X,y)$$ gồm $$n$$ quan sát. Ma trận thiết kế $$X\in\mathbb{R}^{n\times K}$$ có các hàng $$x_i^\top$$, với $$x_i\in\mathbb{R}^K$$. Vectơ đáp ứng $$y\in\mathbb{R}^n$$ có các phần tử $$y_i$$. Để đưa hệ số chặn vào mô hình, thêm một cột toàn số 1 vào $$X$$ và tính cột này trong tổng số $$K$$ cột. Hệ số của cột đó là hệ số chặn.

Một mô hình hồi quy tuyến tính dự đoán $$f(x_i)=x_i^\top\beta$$, nơi $$\beta\in\mathbb{R}^K$$. Các hệ số giảm thiểu một nửa tổng số lượng dư của các hình vuông:

$$
E(X,y,\beta)
= \frac12\sum_{i=1}^n(y_i-x_i^\top\beta)^2
= \frac12\lVert y-X\beta\rVert_2^2.
$$

Các yếu tố $$1/2$$ đơn giản hóa phân biệt và để lại các tối thiểu không thay đổi.

## Ước lượng bình phương tối thiểu thông thường (OLS) {#ordinary-least-squares-estimator}

Viết mô hình thống kê là $$y=X\beta+\varepsilon$$, nơi $$\varepsilon\in\mathbb{R}^n$$ là vectơ lỗi. Tốc độ của mục tiêu là

$$
\nabla_\beta E(X,y,\beta)=X^\top(X\beta-y).
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title">Hệ phương trình chuẩn</p>

Đặt gradient lên không cho phép các phương trình bình thường $$X^\top X\hat{\beta}=X^\top y$$. Khi $$X$$ có xếp hạng cột đầy đủ, $$X^\top X$$ là tích cực xác định, và tối thiểu hóa độc đáo là ước tính **bình thường là các hình vuông tối thiểu** (OLS):

$$
\hat{\beta}=(X^\top X)^{-1}X^\top y.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Việc mở rộng mục tiêu cho

$$
\begin{aligned}
E(X,y,\beta)
&=\tfrac12\lVert y-X\beta\rVert_2^2\\
&=\tfrac12(y-X\beta)^\top(y-X\beta)\\
&=\tfrac12 y^\top y-\beta^\top X^\top y
  +\tfrac12\beta^\top X^\top X\beta.
\end{aligned}
$$

Sự phân biệt đối với $$\beta$$ cho

$$
\begin{aligned}
\nabla_\beta E(X,y,\beta)
&=-X^\top y+X^\top X\beta\\
&=X^\top(X\beta-y).
\end{aligned}
$$

Đặt gradient này đến không cho

$$
\begin{aligned}
X^\top X\hat{\beta} &= X^\top y,\\
\hat{\beta} &= (X^\top X)^{-1}X^\top y.
\end{aligned}
$$

Bước cuối cùng giả định rằng $$X$$ là bậc đầy đủ, khiến $$X^\top X$$ trở nên đảo ngược.

</details>

## Độ chệch của ước lượng {#bias-of-an-estimator}

Độ chệch của một ước tính $$\hat{\eta}$$ cho tham số $$\eta$$ là sự khác biệt giữa kỳ vọng của nó theo mô hình và tham số thực:

$$
\operatorname{Bias}_{\eta}(\hat{\eta})
= \mathbb{E}_{\eta}[\hat{\eta}]-\eta.
$$

Một ước tính là không chệch khi sự khác biệt này là không cho mỗi giá trị tham số trong mô hình.

## OLS là ước lượng tuyến tính không chệch {#ols-is-a-linear-unbiased-estimator}

<div class="math-statement" markdown="block">

<p class="math-statement-title">Tính tuyến tính và tính không chệch</p>

Nếu $$X$$ là cố định và có bậc cột đầy đủ, và $$\mathbb{E}[\varepsilon]=0$$, ước tính OLS là tuyến tính trong $$y$$ và đáp ứng $$\mathbb{E}[\hat{\beta}]=\beta$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Máy ước tính OLS là tuyến tính ở $$y$$ vì $$\hat{\beta}=(X^T X)^{-1}X^T y$$ với $$X$$ cố định.

Để tính toán kỳ vọng của người ước tính, thay thế mô hình tuyến tính.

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

Do đó $$Bias(\hat{\theta}, \theta) = 0$$.

</details>

## OLS là ước lượng tuyến tính không chệch tốt nhất (BLUE) {#ols-is-the-best-linear-unbiased-estimator-blue}

<div class="math-statement" markdown="block">

<p class="math-statement-title"></p>

Dưới các giả định trên và $$\operatorname{Cov}(\varepsilon)=\sigma^2 I_n$$ với $$0<\sigma^2<\infty$$, OLS có sự khác biệt tối thiểu cho mỗi kết hợp tuyến tính của các hệ số trong các ước tính không chệch tuyến tính.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để chứng minh rằng ước tính OLS là ước tính không chệch tuyến tính tốt nhất cho mô hình hồi quy tuyến tính, hãy để $$\tilde{\beta} = ((X^T X)^{-1} X^T + D)y$$ là một ước tính tuyến tính khác trong đó $$D \in \mathbb{R}^{K \times n}$$ là một matrix không bằng 0, ta sẽ chứng minh rằng ước tính như vậy không thể có sự biến động nhỏ hơn so với $$\beta$$.

Ta có:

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

Vì $$\tilde{\beta}$$ là không chệch ($$\mathbb{E}[\tilde{\beta}] = \beta$$), ta phải có $$DX = 0$$. Sau đó, với $$C = (X^T X)^{-1} X^T + D$$, ta có:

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

Sự khác biệt về sự đồng hóa là $$\sigma^2 DD^\top$$. Nó là một số phân định tích cực bởi vì cho mỗi $$\ell\in\mathbb{R}^K$$,

$$
\begin{aligned}
\operatorname{Var}(\ell^\top\tilde{\beta})
-\operatorname{Var}(\ell^\top\hat{\beta})
&=\ell^\top\sigma^2 DD^\top\ell\\
&=\sigma^2\lVert D^\top\ell\rVert_2^2 \ge 0.
\end{aligned}
$$

Do đó, $$\ell^\top\hat{\beta}$$ có sự khác biệt tối thiểu giữa các ước tính không chệch tuyến tính so với hướng này. Kể từ $$\sigma^2>0$$, bình đẳng cho một cố định $$\ell$$ giữ chính xác khi $$D^\top\ell=0$$. Hai ước tính sau đó đồng ý về hướng đó cho mỗi vectơ phản ứng:

$$
\begin{aligned}
\ell^\top\tilde{\beta}
&=\ell^\top\bigl((X^\top X)^{-1}X^\top+D\bigr)y\\
&=\ell^\top\hat{\beta}+(D^\top\ell)^\top y\\
&=\ell^\top\hat{\beta}.
\end{aligned}
$$

Điều này chứng minh sự độc đáo của OLS như màu xanh.

</details>

## Ước lượng hợp lý cực đại (MLE) {#maximum-likelihood-estimation}

Hãy giả sử rằng tiếng ồn được đưa vào mô hình hồi quy (thường) $$\varepsilon \sim \mathcal{N}(0, \theta^{-1})$$. Như ta đã

$$
    y = f(x, \beta) + \varepsilon
$$

cho $$x \in \mathbb{R}^K$$ và $$y \in \mathbb{R}$$ , vì vậy ta có

$$
    P(y | x, \beta, \theta) = \mathcal{N}(y | f(x, \beta), \theta^{-1})
$$

ở đó $$\beta$$ là các tham số của hàm $$f$$.

Với bộ dữ liệu $$(X, T)$$ nơi $$X = (x_1, x_2, ..., x_n)^T \in \mathbb{R}^{n \times K}$$ và $$T = (t_1, t_2, ..., t_n)^T \in \mathbb{R}^n$$, ta có:

$$
    P(T | X, \theta, \beta) = \prod_{i=1}^{n} P(t_i | f(x_i, \beta)) = \prod_{i=1}^{n} \mathcal{N}(t_i | f(x_i, \beta), \theta^{-1})
$$

Để dễ dàng tính toán sau này, hãy biến các công thức này thành không gian logaritm:

$$
\begin{align}
    ln P(T | X, \theta, \beta)  & = \sum_{i=1}^{n} ln \mathcal{N}(t_i | f(x_i, \beta), \theta^{-1}) \\
                                & = -\frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 + \frac{n}{2} ln\theta - \frac{N}{2}ln 2\pi \\
                                & = -\theta E(X, T, \beta) + \text{const}
\end{align}
$$

Mục tiêu của ta là tìm ra bộ $$(\beta, \theta)$$ để khả năng $$P(T \mid X, \theta, \beta)$$ đạt đến hợp lý cực đại trên bộ dữ liệu $$(X, T)$$. Vì $$ln$$ là một hàm tăng đơn giản trên $$\mathbb{R}$$, **cực đại hóa hàm hợp lý đó bằng với giảm thiểu khả năng ghi âm âm**. Hơn nữa, **tìm ra tham số tối ưu hóa $$\beta$$ của mô hình hồi quy (đối đa) bằng cách sử dụng hàm lỗi tổng cộng vuông có nghĩa là tối đa hóa xác suất với giả định phân phối tiếng ồn Gauss với tham số cố định $$\theta$$**.

## Ước lượng cực đại hậu nghiệm (MAP) {#maximum-a-posteriori-map-estimation}

Phương pháp hợp lý cực đại giả định tham số tiếng ồn $\theta$ được cố định để xác định tham số tối ưu hóa của mô hình hồi quy. Để mô tả toàn diện sự biến động của tham số $\beta$ của mô hình hồi quy, ta áp dụng quy tắc Bayesian để có

$$
    P(\beta | X, T, \alpha, \theta) \propto P(T | X, \theta, \beta) P(\beta | \alpha)
$$

Khi $$P(\beta \mid \alpha)$$ là phân phối trước của tham số $$\beta$$, $$P(\beta \mid X, T, \alpha, \theta)$$ là phân phối sau của tham số $$\theta$$, và $$P(T \mid X, \theta, \beta)$$ là phân phối xác suất của tham số $$\theta$$.

Để đạt được mục đích này, hãy để

$$
    P(\beta | \alpha) = \mathcal{N} (\beta | 0, \alpha^{-1}I_K) = \left(\frac{\alpha}{2\pi}\right)^{\frac{K+1}{2}} exp\left(-\frac{\alpha}{2} \beta^T \beta\right)
$$

ở đó $$\alpha$$ là siêu tham số, và

$$
    P(T | X, \theta, \beta) = \mathcal{N}(T | f(X, \beta), \beta^{-1})
$$

Hãy biến những xác suất này thành không gian logaritm để tiện lợi hơn trong tính toán, ta có:

$$
    ln P(\beta | \alpha) = \frac{K+1}{2}ln\frac{\alpha}{2\pi} - \frac{\alpha}{2} \beta^T\beta
$$

và

$$
\begin{align}
    ln P(T | X, \theta, \beta)  & = \sum_{i=1}^{n} ln \mathcal{N}(t_i | f(x_i, \beta), \theta^{-1}) \\
                                & = -\frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 + \frac{n}{2} ln\theta - \frac{N}{2}ln 2\pi
\end{align}
$$

Vì vậy ta có:

$$
\begin{align}
    ln P(\beta | X, T, \alpha, \theta)  & = \frac{K+1}{2}ln\frac{\alpha}{2\pi} - \frac{\alpha}{2} \beta^T\beta - \frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 + \frac{n}{2} ln\theta - \frac{N}{2}ln 2\pi \\
                                        & = - \frac{\theta}{2} \sum_{i=1}^{n} (t_n - f(x_n, \beta))^2 - \frac{\alpha}{2} \beta^T\beta  + \text{const} \\
                                        & = -\theta E(X, T, \beta) - \frac{\alpha}{2} \beta^T\beta + \text{const}
\end{align}
$$

Khi $$\text{const}$$ chỉ ra các thuật ngữ không theo tham số $$\beta$$.

**Điều này có nghĩa là giảm thiểu hàm mục tiêu $$E(X, T, \beta)$$ bằng số hạng chính quy hóa $$\beta^T\beta$$ tương đương với tối đa hóa một Posterion với giả định phân phối Gauss của khả năng và phân phối trước đó.**

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
