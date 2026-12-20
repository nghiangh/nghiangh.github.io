---
title: "Mô hình hỗn hợp Gauss (GMM)"
slug: gaussian-mixture
order: 70
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Các phương pháp đã học chủ yếu dựa trên một phân phối Gauss duy nhất. Mô hình đó có thể chưa mô tả được đầy đủ đặc điểm của dữ liệu thực. Chẳng hạn, trong ví dụ sau, phân phối dữ liệu là tổ hợp của nhiều phân phối Gauss. Đường đỏ biểu diễn phân phối dữ liệu, còn các đường xanh biểu diễn từng phân phối Gauss thành phần.

Ta có thể dùng tổ hợp tuyến tính của nhiều phân phối để mô tả dữ liệu phức tạp hơn. Phân phối thu được gọi là **phân phối hỗn hợp**. Khi các phân phối thành phần là phân phối Gauss, ta có **hỗn hợp Gauss**. Dạng tổng quát là

$$
p(x) = \sum_{k=1}^K \pi_k \mathcal{N}(x \mid \mu_k , \Sigma_k) \tag{1}
$$

Mỗi mật độ Gauss là một thành phần của hỗn hợp, với kỳ vọng $$\mu_k$$ và ma trận hiệp phương sai $$\Sigma_k$$ riêng.

Nếu ta tích hợp (1) cả hai bên đối với (theo) $$x$$, thì ta có được:

$$
\begin{aligned}
& \int p(x)dx = \int \pi_k \mathcal{N}(x \mid \mu_k , \Sigma_k)dx \\
    & \Leftrightarrow   & \sum_{k=1}^K \pi_k \int \mathcal{N}(x \mid \mu_k, \Sigma_k)dx = 1 \\
    & \Leftrightarrow   & \sum_{k=1}^K \pi_k = 1
\end{aligned}
$$

Lưu ý rằng ta có $$p(x) \le 0$$ $$\forall x$$, cùng với $$\mathcal{N}(x \mid \mu_k, \Sigma_k) \le 0$$ $$\forall x, k$$, điều này hàm ý $$\pi_k \le 0$$ $$\forall k$$. Để đạt được mục đích này, ta có:

$$
0 \le \pi_k \le 1
$$

Nếu ta xác định $$\pi_k = p(k)$$ như xác suất tiên nghiệm khi chọn thành phần $$k^{th}$$, và $$p(x \mid k) = \mathcal{N}(x \mid \mu_k, \Sigma_k)$$ như xác suất có $$x$$ cho $$k$$, ta nhận được:

$$
p(x) = \sum_{k=1}^K p(x, k) = \sum_{k=1}^K p(x \mid k)p(k) = \sum_{k=1}^K \pi_k \mathcal{N}(x \mid \mu_k, \Sigma_k)
$$

ta trở lại công thức (1). Trong dạng này, $$k$$ là **biến ẩn**, được công nhận là một trong những **các yếu tố ẩn** ảnh hưởng đến cách $$x$$ xảy ra.

Một cách phổ biến để gần gũi các tham số của những phân phối Gauss $$k$$ này là triển khai phương pháp hợp lý cực đại. Từ công thức trên, khả năng xác suất được đưa ra bởi

$$
p(k \mid x) = \frac{p(k)p(x \mid k)}{p(x)} = \frac{p(k)p(x \mid k)}{\sum_{m=1}^K p(x, m)} = \frac{p(k)p(x \mid k)}{\sum_{m=1}^K p(m)p(x \mid m)} = \frac{\pi_k \mathcal{N}(x \mid \mu_k, \Sigma_k)}{\sum_{m=1}^K \pi_m \mathcal{N}(\mu_m, \Sigma_m)}
$$

Do đó, ta có được hàm xác suất như sau:

$$
\ln p(X \mid \pi, \mu, \Sigma) = \sum_{n=1}^N \ln \left[ \sum_{k=1}^K \pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \right]
$$

ở đó $$X = \{x_1, x_2, ..., x_N\}$$, $$\pi = \{\pi_1, \pi_2, ..., \pi_K\}$$, $$\mu = \{\mu_1, \mu_2, \mu_3, ..., \mu_K\}$$ và $$\Sigma = \{ \Sigma_1, \Sigma_2, ..., \Sigma_K \}$$

Tuy nhiên, giải pháp hợp lý cực đại cho hàm xác suất trên không còn gần như nữa. Các nghiên cứu trước đây đã cố gắng áp dụng các kỹ thuật tối ưu hóa số, nhưng ta có thể triển khai khung **Sự kỳ vọng-Tăng cường** mạnh hơn thay vào đó.

Trước khi xây dựng quy trình EM cho mô hình hỗn hợp Gauss, ta xác định công thức cập nhật từng $$\mu_k$$. Từ hàm hợp lý ở trên, ta có

$$
\begin{aligned}
\frac{\delta}{\delta \mu_k} \ln p(X \mid \pi, \mu, \Sigma)  & = \sum_{n=1}^N \frac{\delta}{\delta \mu_k} \ln \left[ \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \right] \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \frac{\delta}{\delta \mu_k} \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \sum_{m=1}^K \frac{\delta}{\delta \mu_k} \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \sum_{m=1}^K \frac{\delta}{\delta \mu_k} \pi_m \frac{1}{(2\pi)^\frac{D}{2}} \frac{1}{\lvert \Sigma_m\rvert^2} \exp\left(-\frac{1}{2}(x_n - \mu_m)^T \Sigma_m^{-1} (x_n - \mu_m)\right) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \sum_{m=1}^K \pi_m \frac{1}{(2\pi)^\frac{D}{2}} \frac{1}{\lvert \Sigma_m\rvert^2} \frac{\delta}{\delta \mu_k} \exp\left(-\frac{1}{2}(x_n - \mu_m)^T \Sigma_m^{-1} (x_n - \mu_m)\right) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \sum_{m=1}^K \pi_m \frac{1}{(2\pi)^\frac{D}{2}} \frac{1}{\lvert \Sigma_m\rvert^2} \exp\left(-\frac{1}{2}(x_n - \mu_m)^T \Sigma_m^{-1} (x_n - \mu_m)\right) \frac{\delta}{\delta \mu_k} \left( -\frac{1}{2}(x_n - \mu_m)^T \Sigma_m^{-1} (x_n - \mu_m)\right) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \sum_{m=1}^K \pi_m \frac{1}{(2\pi)^\frac{D}{2}} \frac{1}{\lvert \Sigma_m\rvert^2} \exp\left(-\frac{1}{2}(x_n - \mu_m)^T \Sigma_m^{-1} (x_n - \mu_m)\right) \frac{\delta}{\delta \mu_k} \left( -\frac{1}{2} x_n^T \Sigma_m^{-1} x_n + \mu_m^T\Sigma_m^{-1} x_n - \frac{1}{2} \mu_m^T \Sigma_m^{-1} \mu_m  \right) \\
                                                            & = \sum_{n=1}^N \frac{\pi_k \frac{1}{(2\pi)^\frac{D}{2}} \frac{1}{\lvert \Sigma_k\rvert^2} \exp\left(-\frac{1}{2}(x_n - \mu_k)^T \Sigma_k^{-1}(x_n - \mu_k)\right)}{\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)} \Sigma_k^{-1} \left(  x_n - \mu_k  \right) \\
                                                            & = \sum_{n=1}^N \frac{\pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k)}{\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)} \Sigma_k^{-1} \left(  x_n - \mu_k  \right) \\
                                                            & = \sum_{n=1}^N p(k \mid x_n) \Sigma_k^{-1} \left(  x_n - \mu_k  \right)
\end{aligned}
$$

Khi lấy đạo hàm riêng này đến $$0$$ ta có được:

$$
\begin{aligned}
& \frac{\delta}{\delta \mu_k} = 0 \\
&\Leftrightarrow\quad \sum_{n=1}^N p(k \mid x_n) \Sigma_k^{-1} \left(  x_n - \mu_k  \right) = 0 \\
&\Leftrightarrow\quad \sum_{n=1}^N p(k \mid x_n) \mu_k = \sum_{n=1}^N p(k \mid x_n) x_n \\
&\Leftrightarrow\quad \mu_k = \frac{\sum_{n=1}^N p(k \mid x_n) x_n}{\sum_{n=1}^N p(k \mid x_n) } = \frac{1}{N_k} \sum_{n=1}^N p(k \mid x_n) x_n
\end{aligned}
$$

Trong đó $$N_k = \sum_{n=1}^N p(k \mid x_n)$$. Đại lượng $$p(k \mid x_n)$$ biểu thị mức đóng góp của thành phần $$k$$ vào việc tạo ra quan sát $$x_n$$. Để gọn ký hiệu, đặt $$\gamma_k(x_n) \equiv p(k \mid x_n)$$. Do đó, $$N_k$$ có thể hiểu là số quan sát hiệu dụng $$x_n$$ thuộc thành phần $$k$$.

Lấy đạo hàm riêng của hàm hợp lý theo $$\Sigma_k$$ bằng cách tương tự, ta có

$$
\begin{aligned}
\frac{\delta}{\delta \Sigma_k} \ln p(X \mid \pi, \mu, \Sigma)  & = \sum_{n=1}^N \frac{\delta}{\delta \Sigma_k} \ln \left[ \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \right] \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \frac{\delta}{\delta \Sigma_k} \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \sum_{m=1}^K \frac{\delta}{\delta \Sigma_k} \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \\
                                                            & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \pi_k  \frac{\delta}{\delta \Sigma_k} \mathcal{N}(x_n \mid \mu_k, \Sigma_k)
\end{aligned}
$$

Lưu ý rằng

$$
\frac{\delta \ln(f(x))}{\delta x} = \frac{1}{f(x)} \frac{\delta f(x)}{\delta x} \Rightarrow \frac{\delta f(x)}{\delta x} = f(x) \frac{\delta \ln(f(x))}{\delta x}
$$

Lấy phân tích này vào $$\frac{\delta}{\delta \Sigma_k} \mathcal{N}(x_n \mid \mu_k, \Sigma_k)$$, ta có:

$$
\begin{aligned}
\frac{\delta}{\delta \Sigma_k} \mathcal{N}(x_n \mid \mu_k, \Sigma_k) & = \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \frac{\delta}{\delta \Sigma_k} \ln(\mathcal{N}(x_n \mid \mu_k, \Sigma_k)) \\
    & = \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \frac{\delta}{\delta \Sigma_k} \ln \left( \frac{1}{(2\pi)^{\frac{D}{2}}} \frac{1}{\lvert \Sigma_k\rvert^\frac{1}{2}} \exp\left( -\frac{1}{2} (x_n - \mu_k)^T \Sigma_k (x_n - \mu_k) \right) \right) \\
    & = \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \frac{\delta}{\delta \Sigma_k} \left( -\frac{D}{2}\ln(2\pi) -\frac{1}{2} \ln\lvert \Sigma_k\rvert -\frac{1}{2} (x_n - \mu_k)^T \Sigma_k^{-1} (x_n - \mu_k) \right) \\
    & = \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \left( -\frac{1}{2} \Sigma_k^{-1} -\frac{1}{2} \Sigma_k^{-1} (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} \right)
\end{aligned}
$$

Vậy là

$$
\begin{aligned}
\frac{\delta}{\delta \Sigma_k} \ln p(X \mid \pi, \mu, \Sigma)   & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \pi_k  \frac{\delta}{\delta \Sigma_k} \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \\
                                                                & = \sum_{n=1}^N \left(\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)\right)^{-1} \pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \left( -\frac{1}{2} \Sigma_k^{-1} -\frac{1}{2} \Sigma_k^{-1} (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} \right) \\
                                                                & = \sum_{n=1}^N \frac{\pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k)}{\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)} \left( -\frac{1}{2} \Sigma_k^{-1} -\frac{1}{2} \Sigma_k^{-1} (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} \right) \\
                                                                & \sum_{n=1}^N \gamma_k(x_n) \left( -\frac{1}{2} \Sigma_k^{-1} -\frac{1}{2} \Sigma_k^{-1} (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} \right)
\end{aligned}
$$

Một lần nữa, lấy đạo hàm riêng này đến $$0$$ ta có được:

$$
\begin{aligned}
& \frac{\delta}{\delta \Sigma_k} =  0 \\
&\Leftrightarrow\quad \sum_{n=1}^N \gamma_k(x_n) \left( -\frac{1}{2} \Sigma_k^{-1} -\frac{1}{2} \Sigma_k^{-1} (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} \right) = 0 \\
&\Leftrightarrow\quad \sum_{n=1}^N \gamma_k(x_n) \left[ 1 + (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} \right] = 0 \\
&\Leftrightarrow\quad \sum_{n=1}^N \gamma_k(x_n) (x_n - \mu_k)(x_n - \mu_k)^T\Sigma_k^{-1} = - \sum_{n=1}^N \gamma_k(x_n) \\
&\Leftrightarrow\quad \Sigma_k = - \frac{1}{N_k} \sum_{n=1}^N \gamma_k(x_n) (x_n - \mu_k)(x_n - \mu_k)^T
\end{aligned}
$$

Cuối cùng, ta xem xét công thức $$\pi_k$$. Hãy nhớ rằng tỷ lệ trộn này là quy tắc theo giới hạn $$0 \le \sum_{k=1}^K \pi_k \le 1$$. Để tính đến sự hạn chế này cũng như tối đa hóa hàm xác suất $$\ln p(X \mid \mu, \pi, \Sigma)$$, ta triển khai nhân Lagrange như sau:

$$
J = \ln p(X \mid \mu, \pi, \Sigma) + \lambda \left( \sum_{k=1}^K \pi_k - 1 \right)
$$

Sau đó, đạo hàm của $$J$$ theo $$\pi_k$$ được xác định bằng:

$$
\begin{aligned}
\frac{\delta}{\delta \pi_k} \left( \ln p(X \mid \mu, \pi, \Sigma) + \lambda \left( \sum_{k=1}^K \pi_k - 1 \right) \right) 
        & = \sum_{n=1}^N \frac{\delta}{\delta \pi_k} \ln \left[ \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \right] + \lambda \\
        & = \sum_{n=1}^N \frac{ \frac{\delta}{\delta \pi_k} \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) }{\left( \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \right)}  + \lambda \\
        & = \sum_{n=1}^N \frac{ \mathcal{N}(x_n \mid \mu_k, \Sigma_k) }{\left( \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) \right)}  + \lambda
\end{aligned}
$$

Sau đó nếu ta đặt đạo hàm riêng này vào $$0$$ ta có được:

$$
\frac{\delta J}{\delta \pi_k} = 0 \Leftrightarrow \sum_{n=1}^N \frac{ \mathcal{N}(x_n \mid \mu_k, \Sigma_k) }{ \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) }  + \lambda = 0 \Leftrightarrow \sum_{n=1}^N \frac{ \pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k) }{ \sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m) } = - \pi_k \lambda \Leftrightarrow \sum_{n=1}^N \gamma_k(x_n) = -\pi_k \lambda \Leftrightarrow \pi_k = -\frac{1}{\lambda} \sum_{n=1}^N \gamma_k(x_n)
$$

Nhờ sự thật là $$\sum_{k=1}^K \pi_k = 1$$ ta có:

$$
\sum_{k=1}^K \pi_k = -\frac{1}{\lambda} \sum_{k=1}^K \sum_{n=1}^N \gamma_k(x_n) = -\frac{1}{\lambda} \sum_{k=1}^K N_k = \frac{1}{\lambda} N \Rightarrow \lambda = -N
$$

Để đạt được mục đích này, ta có

$$
\pi_k = \frac{N_k}{N}
$$

Bằng cách xác định hình thức cụ thể của các biến, ta có thể triển khai khung **Sự kỳ vọng-Tăng cường** (EM) để tìm được các tham số gần gũi cho các biến này. Phương pháp EM chi tiết cho việc đào tạo các hỗn hợp Gauss được đưa ra như sau:

1. Tạo ra kỳ vọng $$\mu_k$$, tính hợp tác $$\Sigma_k$$ và các hệ số trộn $$\pi_k$$ theo cách ngẫu nhiên. Sau đó đánh giá giá giá trị ban đầu của hàm xác suất log.

2. **Bước E:** Đánh giá $$\gamma_k(x_n)$$ bằng các tham số hiện tại

   $$
   \gamma_k(x_n) = \frac{\pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k)}{\sum_{m=1}^K \pi_m \mathcal{N}(x_n \mid \mu_m, \Sigma_m)}
   $$

3. **M bước:** Đánh giá lại các tham số bằng cách sử dụng hiện tại $$\gamma_k(x_n)$$

   $$
   \mu_k^{new} = \frac{1}{N_k} \sum_{n=1}^N \gamma_k(x_n) x_n
   $$

   $$
   \Sigma_k^{new} = \frac{1}{N_k} \sum_{n=1}^N \gamma_k(x_n) (x_n - \mu_k^{new})(x_n - \mu_k^{new})^T
   $$

   $$
   \pi_k^{new} = \frac{N_k}{N}
   $$

4. Đánh giá log-hợp lý

   $$
   \ln p(X \mid \mu, \pi, \Sigma) = \sum_{n=1}^N \ln \left[ \sum_{k=1}^K \pi_k \mathcal{N}(x_n \mid \mu_k, \Sigma_k) \right]
   $$

   sau đó quay lại **Bước E**.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
