---
title: "Soft-margin SVM"
slug: soft-margin-svm
order: 50
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## Phân phối của các lớp chồng lấn {#overlapping-class-distribution}

Mô hình SVM đã xét dùng các **biên cứng**. Trong thực tế, dữ liệu huấn luyện có thể chứa các điểm chồng lấn hoặc bị phân loại sai, khiến SVM biên cứng khó xác định được biên quyết định. Ta nới ràng buộc để chấp nhận các điểm nằm sai phía của biên và phạt theo mức vi phạm. Để làm điều đó, xét biến nới lỏng với giá trị $$\xi_n = 0$$ và chỉ số $$n \in \{1, 2, ..., N\}$$. Giá trị $$\xi_n = 0$$ áp dụng cho điểm $$x_n$$ nằm trên biên của lớp đúng hoặc không vi phạm biên đó. Tại biên quyết định $$y(x_n) = 0$$, ta có $$\xi_n = 1$$. Điểm nằm sai phía của biên quyết định có $$\xi_n > 1$$. Bài viết biểu diễn biến nới lỏng bằng $$\xi_n = \lvert  a_n - y(x_n) \rvert$$. Việc nới lỏng ràng buộc cứng dẫn đến mô hình **biên mềm**. Mô hình vẫn nhạy với ngoại lệ vì mức phạt tăng tuyến tính theo $$\xi_n$$. Ràng buộc phân loại trở thành

$$
a_n y(x_n) \ge 1 - \xi_n
$$

<figure class="article-figure">
  <img src="{{ '/assets/svm-soft-margin.png' | relative_url }}" alt="SVM biên mềm với biên quyết định nét đứt và hai đường biên nét chấm. Một điểm dương vi phạm biên có độ nới lỏng 0,5 và một điểm âm nằm sai phía biên quyết định có độ nới lỏng 1,5.">
</figure>

Với phương pháp mới này, mục tiêu của ta là tối đa hóa lợi nhuận trong khi nhẹ nhàng trừng phạt các điểm ở những bên sai, có nghĩa là ta cần giảm thiểu hàm mục tiêu sau:

$$
\frac{1}{2} \parallel w \parallel^2 + C \sum_{n=1}^N \xi_n
$$

Các parameter siêu $$C > 0$$ kiểm soát sự thỏa hiệp giữa biến trễ $$\xi_n$$ và biên. Để xem sự đổi mới này, hãy nhớ rằng mục tiêu của ta là tối đa hóa $$\frac{1}{\parallel w \parallel}$$, nghĩa là giảm thiểu $$\frac{1}{2} \parallel w \parallel$$. $$\parallel w \parallel$$ nhỏ hơn có nghĩa là biên rộng hơn, do đó SVM cố gắng hết sức để phân loại tất cả các điểm được đưa ra. Với siêu tham số $$C > 0$$, cao hơn $$C$$, nhỏ hơn $$\parallel w \parallel$$ và ngược lại. Trong giới hạn $$C \rightarrow \infty$$, cơ chế biên mềm chia sẻ màu sắc tương tự như cách tiếp cận biên cứng.

Bây giờ ta định nghĩa lại hàm Lagrange để tối ưu hóa mục tiêu $$\frac{1}{2}\parallel w \parallel^2 + C \sum_{n=1}^N \xi_n$$ theo các hạn chế $$a_n y(x_n) \ge 1 - \xi_n$$ và $$\xi_n > 0$$ như sau:

$$
L(\lambda, w, b) = \frac{1}{2}\parallel w \parallel^2 + C \sum_{n=1}^N \xi_n - \sum_{n=1}^N \lambda_n (a_n y(x_n) - 1 + \xi_n) - \sum_{n=1}^N \mu_n \xi_n
$$

Trong đó $$\lambda_n \ge 0$$ và $$\mu_n \ge 0$$ là nhân Lagrange (hoặc chính xác hơn, nhân KKT). Theo lý thuyết KKT, các điều kiện sau đây là:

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

Nhìn các đạo hàm của $$L(\lambda, w, b)$$ theo $$w$$, $$b$$ và $$\xi_n$$, ta có:

$$
\frac{\delta L}{\delta w} = 0 \Leftrightarrow w = \sum_{n=1}^N \lambda_n a_n \phi(x_n)
$$

$$
\frac{\delta L}{\delta b} = 0 \Leftrightarrow \sum_{n=1}^N \lambda_n a_n = 0
$$

$$
\frac{\delta L}{\delta \xi_n} = 0 \Leftrightarrow \lambda_n = C - \mu_n
$$

Sử dụng các kết quả này để có được hình thức kép của $$L(\lambda, w, b)$$ ta có:

$$
\tilde{L}(\lambda) = \sum_{n=1}^N a_n - \frac{1}{2} \sum_{n=1}^N \sum_{m=1}^N \lambda_n \lambda_n a_n a_m k(x_n, x_m)
$$

Thay thế $$w = \sum_{n=1}^N \lambda_n a_n \phi(x_n)$$ thành $$y(x) = w^T \phi(x) + b$$ ta sẽ có được kết quả tương tự như $$(*)$$.

## Tối ưu tối thiểu tuần tự cho SVM biên mềm {#sequential-minimal-opmization-for-soft-margin-svm}

Ta sẽ tối ưu hóa hàm mục tiêu sau đây của SVM:

$$
\max_{\lambda = (\lambda_1, \lambda_2, ..., \lambda_N)^T} \left[ \sum_{n=1}^N \lambda_n - \frac{1}{2}\sum_{i, j} \lambda_i \lambda_j a_i a_j K(x_i, x_j) \right]
$$

theo (theo)

$$
\sum_{n=1}^N \lambda_n a_n = 0
$$

Trong trường hợp SVM biên độ mềm, ta có điều kiện bổ sung

$$
0 \le a_i \le C
$$

Ý tưởng cốt lõi của SMO là thay vì tìm thấy toàn bộ vectơ $$a$$ cùng một lúc, nó chọn hai biến $$(a_i, a_j)$$ và tối ưu hóa chúng theo cách phân tích. Do những hạn chế $$\sum_{n=1}^N a_i y_i = 0$$, bất cứ khi nào ta thay đổi $$a_i$$, phải có một $$a_j$$ khác được cập nhật.

Phương pháp SMO có thể được mô tả từng bước như sau:

- Bước 1: Chọn hai biến như vậy $$a_i$$ vi phạm các điều kiện KTT và $$a_j$$ được chọn ngẫu nhiên.

Các điều kiện KKT được đưa ra như sau:

$$
\begin{aligned}
    a_i = 0 &\Leftrightarrow  y_i f(x_i) \ge 1 \quad \text{(correctly assigned vectors)} \\
    0 \le \alpha_i \le C &\Leftrightarrow  y_i f(x_i) = 1 \quad \text{(support vectors)} \\
    \alpha_i = C &\Leftrightarrow  y_i f(x_i) \le 1 \quad \text{(wrongly assigned vectors)}
\end{aligned}
$$

- Bước 2: Xác định lỗi dự đoán

$$
E_i = f(x_i) - y_i = \left( \sum_{k=1}^n a_k y_k K(x_i, x_k) + b \right) - y_i
$$

- Bước 3: Định nghĩa ranh giới thấp (L) và cao (H)

Nếu $$y_i \ne y_j$$

$$
\begin{aligned}
    L = \max(0, \alpha_j - \alpha_i) \\
    H = \min(C, C + \alpha_j - \alpha_i)
\end{aligned}
$$

Nếu $$y_i = y_j$$

$$
\begin{aligned}
    L = \max(0, \alpha_j + \alpha_i - C) \\
    H = \min(C, \alpha_j + \alpha_i)
\end{aligned}
$$

-Bước 4: tính $$\eta$$

$$
\eta = K(x_i, x_i) + K(x_j, x_j) - 2K(x_i, x_j)
$$

- Bước 5: Cập nhật $$a_j$$

$$
a_j^{new} = a_j^{old} + \frac{y_j(E_i - E_j)}{\eta}
$$

Sau đó ta cắt giá trị của $$a_j$$ để $$a_j \in [L, H]$$

- Bước 6: Cập nhật $$a_i$$

$$
a_i = a_i + y_i y_j (a_j^{old} - a_j^{new})
$$

- Bước 7: Cập nhật độ chệch

Ta có hai ứng cử viên cho độ chệch như sau:

$$
b_1 = b - E_i - y_i (a_i^{new} - a_i^{old}) K(x_i, x_i) - y_j (a_j^{new} - a_j^{old}) K(x_i, x_j)
$$

$$
b_2 = b - E_j - y_i (a_i^{new} - a_i^{old}) K(x_i, x_j) - y_j (a_j^{new} - a_j^{old}) K(x_j, x_j)
$$

Nếu $$a_i$$ không ở biên, thì

$$
b^{new} = b_1
$$

Nếu không, nếu $$a_j$$ không ở biên, thì

$$
b^{new} = b_2
$$

Nếu không, $$b^{new} = \frac{1}{2}(b_1 + b_2)$$.

## Hàm mất mát hinge cho SVM {#hinge-loss-for-svm}

Ta đã thấy rằng đối với các điểm dữ liệu dựa trên hoặc ở phía đúng thì $$y_n a_n = 1$$ do đó là $$\xi_n = 0$$, và đối với các điểm dữ liệu còn lại ta có $$\xi_n = 1 - y_n a_n$$. Hàm mục tiêu

$$
\frac{1}{2}\parallel w \parallel^2 + C \sum_{n=1}^N \xi_n
$$

có thể được viết lại như

$$
\frac{1}{2} \parallel w \parallel^2 + C \sum_{n=1}^N \parallel 1 - y_n a_n \parallel
$$

Hàm mục tiêu này được gọi là **Hinge lỗi hàm** hoặc **Thiệt hại đệm**.

Một cách khác để thể hiện sự mất mát này là

$$
\mathcal{l}_{Hinge} = \frac{1}{2} \parallel w \parallel^2 + C \sum_{n=1}^N \max(0, 1 - y_n a_n)
$$

Hàm mất mát $$l_i = \max(0, 1 - y_n a_n)$$ khả vi ở hai phía của điểm gãy và có dưới vi phân tại điểm gãy. Để xét đạo hàm, ta chia thành hai trường hợp sau.

- Vụ 1: $$y_n a_n \ge 1:$$

Trong trường hợp này, $$l_i = 0$$, do đó ta có $$\frac{\delta l_i}{\delta w} = 0$$.

- Vụ 2: $$y_n a_n < 1:$$

Trong trường hợp này, $$l_i = 1 - y_n a_n$$, sau đó:

$$
\frac{\delta l_i}{\delta w} = \frac{\delta }{\delta w} \left[ 1 - a_n (w^T x_n + b) \right] = -a_n x_n
$$

Từ đây, ta có:

$$
\nabla_w \mathcal{l}_{Hinge} = w + C \sum_{i: y_n a_n < 1 } (-a_n x_n)
$$

Với sự mất mát Hinge, ta có thể sử dụng phương pháp giảm gradient để đào tạo mô hình SVM biên mềm.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
