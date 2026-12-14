---
title: "Support Vector Machine"
slug: svm
order: 40
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## Thiết lập bài toán {#formation}

Bắt đầu với bài toán phân loại nhị phân dùng hàm tuyến tính

$$
y = f(x) = w^T x + b
$$

ở đây là $$x \in \mathbb{R}^d, y \in \mathbb{R}$$.

Ta đã biết rằng bộ $$D = \{ x \mid f(x) = 0 \}$$ là một siêu phẳng hoạch xác định bởi vectơ $$w$$ trong không gian vectơ $$\mathbb{R}^{d+1}$$ nơi $$dim(D) = d$$. Kế hoạch siêu $$D$$ này chia không gian của $$y$$ thành ba tiểu không gian: những người làm $$y = 0$$, những người làm $$y > 0$$ và những người làm $$y < 0$$. Từ đó, ta có thể xác định nhãn với giá trị của $$y$$: hãy xác định $$\{-1, 1\}$$ hai lớp của vấn đề, sau đó $$x$$ thuộc về lớp $$1$$ nếu $$y > 0$$ và lớp $$-1$$ nếu không.

Nếu tồn tại một siêu phẳng tách hoàn toàn hai lớp dữ liệu, ta nói tập dữ liệu **phân tách tuyến tính**. Siêu phẳng phân tách hai lớp được gọi là **biên quyết định**.

<figure class="article-figure">
  <img src="{{ '/assets/svm-linearly-separable.png' | relative_url }}" alt="Hai lớp điểm trong không gian đặc trưng hai chiều. Mọi điểm hình vuông ở phía trên biên quyết định nét đứt và mọi điểm hình tròn ở phía dưới.">
</figure>

Trước khi đi sâu vào các bước kỹ thuật sâu hơn để xác định biên quyết định tốt nhất, hãy xem qua kế hoạch hpyer trong quan điểm hình học. Xem xét kế hoạch siêu phẳng hoạch $$(D)$$ sau đây được xác định là:

$$
y = w^T x + b
$$

Trong trường hợp này, nếu $$x_A$$ và $$x_B$$ đều trong siêu phẳng hoạch $$(D)$$, thì ta có

$$
w^T (x_A - x_B) = 0 \Leftrightarrow w \perp (D)
$$

Ta có thể tạo ra câu nói này vì $$x_A - x_B$$ kết quả là một vectơ thuộc về siêu phẳng hoạch $$(D)$$, và sản phẩm scalar giữa $$w$$ và $$x_A - x_B$$ kết quả là $$0$$, chỉ ra đường thẳng của chúng.

Hãy xem xét một số $$x \in \mathbb{R}^{d}$$ cụ thể và hình ảnh dự đoán của chúng trên $$(D)$$ $$x_\perp \in (D)$$. Ta đã có

$$
x = x_\perp + r \frac{w}{\lVert w\rVert}
$$

nơi $$r \in \mathbb{R}$$ là bất kỳ scalar nào. Tăng cả hai bên của công thức bằng $$w^T$$ và thêm $$b$$ để tạo ra

$$
w^T x + b = (w^T x_\perp + b) + r \frac{w^t w}{\lVert w\rVert} \Leftrightarrow y = r \frac{\lVert w\rVert^2}{\lVert w\rVert} \Rightarrow r = \frac{y}{\lVert w\rVert}
$$

Vì $$\frac{w}{\lVert w\rVert}$$ là một vectơ đơn vị, thì $$\lvert r\rvert$$ được giải thích như khoảng cách giữa $$x$$ và siêu phẳng hoạch $$(D)$$.

<figure class="article-figure">
  <img src="{{ '/assets/svm-point-to-boundary.png' | relative_url }}" alt="Điểm x nối với hình chiếu vuông góc của nó trên đường thẳng D. Ký hiệu góc vuông cho biết đoạn thẳng có độ dài |r| vuông góc với D.">
</figure>

Từ định nghĩa của nhiệm vụ phân loại nhị phân ở trên, ta cần tìm $$(D): y = w^T x + b$$ để $$\forall x_n, a_n (w^T x_n + b) > 0$$ nơi $$a_n \in \{-1, 1 \}$$. Điều này có nghĩa là

$$
\frac{a_n (w^T x_n + b)}{\lVert w\rVert}
$$

là khoảng cách giữa $$x_n$$ và $$(D)$$.

Đáng lưu ý rằng trên một bộ dữ liệu có thể tách ra theo tuyến tính, có thể có nhiều biên quyết định có thể xảy ra. Một vấn đề ngây thơ mà ta phải tính đến là ranh giới nào là tốt nhất. Nói cách khác, ta phải xác định **tốt nhất** có nghĩa là gì trong kịch bản này. Đầu tiên, hãy nhớ lại định nghĩa khoảng cách giữa một điểm và một tập hợp điểm. Cho $$A$$ là một tập hợp điểm và $$\alpha$$ là bất kỳ điểm cụ thể nào. Khoảng cách giữa $$A$$ và $$\alpha$$ được xác định như sau:

$$
d(A, \alpha) = \min_{x\in A} d(x,\alpha)
$$

Khi $$d(x, y)$$ chỉ ra khoảng cách giữa hai điểm $$x$$ và $$y$$. Từ đó, khoảng cách giữa hai tập hợp điểm $$A$$ và $$B$$ được định nghĩa như sau:

$$
d(A, B) = \min_{(x, y) \in A \times B} (d(x, y))
$$

Với một biên quyết định $$(D)$$, ta biết rằng khoảng cách của nó với một tập hợp các điểm dữ liệu $$x_n \in S_{-1}$$ được phân loại là $$-1$$ là

$$
d_{-1} = \min_{\alpha \in (D), x_n \in S_{-1}}(d(\alpha, x_n))
$$

và tương tự cho $$S_1$$ như tập hợp tất cả các điểm được phân loại là $$1$$:

$$
d_1 = \min_{\alpha \in (D), x_n \in S_{1}}(d(\alpha, x_n))
$$

Ta xác định **margin** của biên quyết định là khoảng cách tổng cộng $$d_{-1} + d_1$$. Từ đó, ta cần tìm các tham số $$(w, b)$$ để có biên tối đa:

$$
\operatorname*{arg\,max}_{w,b} \left( \frac{1}{\lVert w\rVert} \min_{x_n} (w^T x_n + b) \right)
$$

Tuy nhiên, tối ưu hóa trực tiếp để tìm thấy $$w$$ và $$b$$ tối ưu là phức tạp. Để đơn giản hóa quá trình tối ưu hóa, ta có thể chuyển đổi nhiệm vụ này thành một nhiệm vụ tương đương nhưng dễ giải quyết hơn. Xem xét khoảng cách giữa $$x_n$$ và $$(D)$$, hãy định nghĩa hàm quy mô $$f_\kappa: x \mapsto \kappa x$$ ($$\kappa$$ là nhân tố quy mô) trên $$w$$ và $$b$$, ta có:

$$
\frac{a_n(f_\kappa(w)^T x_n + f_\kappa(b))}{\lVert f_\kappa(w)\rVert} = \frac{a_n (w^T x_n + b)}{\lVert w\rVert}
$$

nghĩa là quy mô $$w$$ và $$b$$ bằng một nhân tố quy mô $$\kappa$$ khoảng cách giữa $$x_n$$ và $$(D)$$ không thay đổi. Để làm điều này, ta có thể triển khai một yếu tố quy mô $$\kappa$$ để đặt

$$
a_n (w^T x_n + b) = 1
$$

cho các điểm gần nhất với biên quyết định. Do đó, khoảng cách giữa $$x_n$$ và $$(D)$$ được xác định bởi:

$$
d(x_n, (D)) = \min_{x_n} (a_n (w^T x_n + b)) = 1
$$

Và mục tiêu của ta là

$$
\operatorname*{arg\,max}_{w,b} \frac{1}{\lVert w\rVert}
$$

tương đương với

$$
\operatorname*{arg\,min}_{w,b} \frac{1}{2}w^T w
$$

Điều này đáp ứng $$a_n (w^T x_n + b) \ge 1$$.

## Dạng đối ngẫu {#dual-representation}

Để giải quyết vấn đề tối ưu hóa hạn chế này, ta giới thiệu nhân Lagrange $$\lambda_n \ge 0$$ cho mỗi hạn chế $$a_n(w^\phi(x_n) + b) \ge 1$$, cho phép hàm Lagrange sau đây

$$
J(w, \lambda, b) = \frac{1}{2} w^t w - \sum_{n=1}^N \lambda_n \left[ a_n (w^t \phi(x_n) + b) - 1 \right]
$$

ở đây là $$\lambda = (\lambda_1, \lambda_2, ..., \lambda_N)^T$$.

Đặt đạo hàm riêng của $$L(w, \lambda, b)$$ theo $$w$$ và $$b$$ ta có

$$
\frac{\delta L(w, \lambda, b)}{\delta w} = w - \sum_{n=1}^N \lambda_n a_n \phi(x_n)
$$

$$
\frac{\delta L(w, \lambda, b)}{\delta b} = -\sum_{n=1}^N \lambda_n a_n
$$

Đặt các đạo hàm riêng này đến $$0$$ ta có

$$
w = \sum_{n=1}^N \lambda_n a_n \phi(x_n)
$$

và

$$
\sum_{n=1}^N \lambda_n a_n = 0
$$

Thay thế các điều khoản này vào $$L(w, \lambda, b)$$ ta có

$$
\begin{aligned}
    J(\lambda, w) & = \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m) - \sum_{n=1}^N \lambda_n a_n (w^T \phi(x_n ) + b) - \sum_{n=1}^N \lambda_n \\
    & = \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m) - \sum_{n=1}^N \lambda_n a_n - \sum_{n=1}^N \lambda_n \\
    & = \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m) - \sum_{n=1}^N \lambda_n
\end{aligned}
$$

với $$k(x_m, x_n) = \phi(x_m)^T\phi(x_n)$$. Bây giờ ta có thể nhận được đại diện kép của nó như

$$
\tilde{L}(\lambda) = \sum_{n=1}^N \lambda_n - \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_m a_n a_m k(x_n, x_m)
$$

và tìm ra các giải pháp tối thiểu của nó

$$
\begin{aligned}
    \lambda_n &\ge  0 \\
    \sum_{n=1}^N \lambda_n a_n &=  0
\end{aligned}
$$

Ngoài ra, nhờ hình thức vuông của hạt nhân $$k(x_n, x_m) = \phi(x_n)^T \phi(x_m)$$, $$\tilde{L}(\lambda)$$ được giới hạn bên dưới, điều này làm tăng cho một vấn đề tối ưu hóa được xác định rõ ràng.

Để phân loại các điểm dữ liệu mới bằng cách sử dụng mô hình được đào tạo, ta đánh giá dấu hiệu của

$$
y(x) = w^T \phi(x) + b = \sum_{n=1}^N \lambda_n a_n k(x_n, x) + b \quad (*)
$$

cùng với các hạn chế được chỉ ra ở trên

$$
\begin{aligned}
    \lambda_n &\ge  0 \\
    a_n y(x_n) - 1 &\ge  0 \\
    \lambda_n (a_n y(x_n) - 1) &=  0
\end{aligned}
$$

Từ đây, ta có thể thấy rằng hoặc là $$\lambda_n = 0$$ hoặc $$a_n y(x_n) - 1 = 0$$. Bất kỳ điểm nào mà $$\lambda_n = 0$$ không xuất hiện trong số tiền $$(*)$$ do đó họ không đóng vai trò trong việc đưa ra quyết định về các điểm dữ liệu mới. Các số còn lại, $$a_n y(x_n) = 1$$ là gọi là **Các vectơ hỗ trợ**, đó là lý do cho tên gọi **Máy vectơ hỗ trợ (SVM)**.

## Huấn luyện SVM bằng thuật toán tối ưu tối thiểu tuần tự (SMO) {#training-svm-using-sequential-minimal-opmization}

Ta sẽ tối ưu hóa hàm mục tiêu sau đây của SVM:

$$
\max_{\lambda = (\lambda_1, \lambda_2, ..., \lambda_N)^T} \left[ \sum_{n=1}^N \lambda_n - \frac{1}{2}\sum_{i, j} \lambda_i \lambda_j a_i a_j K(x_i, x_j) \right]
$$

theo (theo)

$$
\sum_{n=1}^N \lambda_n a_n = 0, \quad a_i \ge 0
$$

Ý tưởng cốt lõi của SMO là thay vì tìm thấy toàn bộ vectơ $$a$$ cùng một lúc, nó chọn hai biến $$(a_i, a_j)$$ và tối ưu hóa chúng theo cách phân tích. Do những hạn chế $$\sum_{n=1}^N a_i y_i = 0$$, bất cứ khi nào ta thay đổi $$a_i$$, phải có một $$a_j$$ khác được cập nhật.

Phương pháp SMO có thể được mô tả từng bước như sau:

- Bước 1: Xác định lỗi dự đoán

$$
E_i = f(x_i) - y_i = \left( \sum_{k=1}^n a_k y_k K(x_i, x_k) + b \right) - y_i
$$

- Bước 2: Chọn hai biến như vậy $$a_i$$ vi phạm các điều kiện KTT và $$a_j$$ được chọn ngẫu nhiên (trong trực giác, ta có thể chọn $$a_j$$ để $$\lvert E_i - E_j\rvert$$ là tối đa).

Các điều kiện KKT được đưa ra như sau:

$$
\begin{aligned}
    \lambda_i > 0 &\Leftrightarrow  a_i y(x_n) = 1 \quad \text{(supported vectors)} \\
    \lambda_i = 0 &\Leftrightarrow  a_i y(x_n) \ge 1 \quad \text{(non-supported vectors)}
\end{aligned}
$$

- Bước 3: Xác định đường biên dưới $$L$$ và đường biên trên $$H$$:

Nếu $$y_i \ne y_j$$:

$$
L = \max(0, a_j - a_i), H = \infty
$$

Nếu $$y_i \ne y_j$$:

$$
L = \max(0, a_i + a_j), H = \infty
$$

- Bước 3: Xét $$\eta$$

$$
\eta = K(x_i, x_i) + K(x_j, x_j) - 2K(x_i, x_j)
$$

- Bước 4: Cập nhật $$a_j$$

$$
a_j^{new} = a_j^{old} + \frac{y_j(E_i - E_j)}{\eta}
$$

$$
a_j^{new} = \max(L, a_j^{new})
$$

- Bước 5: Cập nhật $$a_i$$

$$
a_i = a_i + y_i y_j (a_j^{old} - a_j^{new})
$$

- Bước 6: Cập nhật độ chệch

Ta có hai ứng cử viên cho độ chệch như sau:

$$
b_1 = b - E_i - y_i (a_i^{new} - a_i^{old}) K(x_i, x_i) - y_j (a_j^{new} - a_j^{old}) K(x_i, x_j)
$$

$$
b_2 = b - E_j - y_i (a_i^{new} - a_i^{old}) K(x_i, x_j) - y_j (a_j^{new} - a_j^{old}) K(x_j, x_j)
$$

Nếu $$a_i^{new} > 0$$, thì

$$
b^{new} = b_1
$$

Nếu không $$a_j^{new} > 0$$, thì

$$
b^{new} = b_2
$$

Nếu không, $$b^{new} = \frac{1}{2}(b_1 + b_2)$$.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
