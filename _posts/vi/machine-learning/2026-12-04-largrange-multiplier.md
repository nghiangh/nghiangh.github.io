---
title: "Phương pháp nhân tử Lagrange"
slug: largrange-multiplier
order: 35
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Bài này trình bày nền tảng để tìm điểm tối ưu trong các bài về máy vectơ hỗ trợ (SVM) và phân tích thành phần chính (PCA). Đây là phần giới thiệu ngắn. Có thể đọc thêm chuyên mục Tối ưu lồi để xem phân tích chi tiết hơn.

**Các bộ nhân đúc** hoặc **Các nhân số không xác định** được sử dụng để tìm các điểm tĩnh của một hàm của nhiều biến bị hạn chế bởi một hoặc nhiều hạn chế.

Xem xét vấn đề tìm kiếm tối đa của hàm $$f(x_1, x_2)$$ theo các hạn chế theo $$x_1$$ và $$x_2$$, được mô tả như sau:

$$
g(x_1, x_2) = 0
$$

Một cách tiếp cận phổ biến để tìm ra các giải pháp tối ưu cho $$f(x_1, x_2)$$ là giải quyết sự ràng buộc $$g(x_1, x_2)$$ để thể hiện $$x_2$$ như một hàm của $$x_1$$ trong biểu mẫu $$x_2 = h(x_1)$$. Sau đó ta thay thế $$x_2$$ bằng $$f(x_1, x_2)$$ để có được $$f(x_1, h(x_1))$$. Tối đa đối với $$x_1$$ có thể được xác định theo cách thông thường để đưa đến điểm tĩnh $$x_1^*$$, với điểm tĩnh tương ứng của $$x_2$$ là $$x_2^* = h(x_1^*)$$.

Tuy nhiên, không phải tất cả $$h(x)$$ có thể là kết quả phân tích, hoặc trong nhiều tình huống, các hình thức khác biệt của $$\frac{\delta f(x_1, x_2)}{\delta x_1}$$ quá phức tạp để ta chỉ có thể nhận được giải pháp gần gũi từ quan điểm số. Để vượt qua những hạn chế như vậy, Lagrange đề xuất đưa ra một cách tiếp cận mới để tìm các điểm cố định của $$f(x_1, x_2)$$.

Đầu tiên, hãy xem xét biến d-dimensional $$x = (x_1, x_2, ..., x_D)^T \in (D)$$. Sau đó các hạn chế $$g(x) = 0$$ giới thiệu một siêu phẳng hoạch của kích thước $$d-1$$ trong không gian $$(D)$$ của $$x$$. Với Neiborgh $$x + \epsilon$$ của $$x$$, tất nhiên biến này là trong $$(D)$$. Làm việc mở rộng Taylor của $$g(x') = g(x + \epsilon)$$, ta có:

$$
g(x + \epsilon) \approx g(x) + \epsilon^T \nabla g(x)
$$

Vì cả $$x$$ và $$x + \epsilon$$ nằm trong cùng một giới hạn bề mặt $$(D)$$, ta có $$g(x) = g(x + \epsilon)$$ do đó kết quả là $$\epsilon^T \nabla g(x) \approx 0$$. Tuy nhiên, như $$\epsilon \in (D)$$, kết quả là vectơ $$\epsilon$$ song song với $$(D)$$. Từ đó, ta có $$\nabla g(x) \perp \epsilon$$, tức là $$\nabla g(x) \perp (D)$$.

Mục tiêu của ta là xác định tối ưu $$x^*$$ của hàm $$f(x)$$, cũng nằm trong bề mặt hạn chế $$(D)$$. Đưa ra sự mở rộng Taylor của $$f(x + \epsilon)$$ ta có

$$
f(x^* + \epsilon) = f(x^*) + \epsilon^T \nabla f(x^*)
$$

Vì $$x^*$$ là điểm tối ưu của $$f$$, do đó ta có $$\epsilon^T \nabla f(x) = 0$$ cho thấy $$\nabla f(x^*) \perp (D)$$, nghĩa là $$\nabla f \parallel \nabla g$$, hoặc có một điểm scalar $$\lambda$$ để

$$
\nabla f + \lambda \nabla g = 0
$$

<figure class="article-figure">
  <img src="{{ '/assets/lagrange-gradient-tangency.png' | relative_url }}" alt="Đường mức nét đứt của f tiếp xúc với đường tròn ràng buộc g bằng không tại x sao. Gradient của f và g ngược chiều trên cùng phương pháp tuyến.">
  <figcaption>Tại điểm tangency, cả hai gradient đều thẳng đứng với tangent chung. Trong ví dụ này, chúng chỉ ra hướng ngược lại, vì vậy một nhân tích tích cực cân bằng chúng.</figcaption>
</figure>

Cái $$\lambda$$ này gọi là *Tỷ lệ nhân đạm*.

Tại thời điểm này, ta xác định hàm *Lagrange* để dễ dàng ghi dấu:

$$
L(x, \lambda) \equiv f(x) + \lambda g(x)
$$

Bằng cách đặt các đạo hàm riêng của $$L(x, \lambda)$$ đối với (theo) $$x$$ lên không $$\frac{\delta}{\delta x} L(x, \lambda) = 0$$, ta có được $$\nabla f(x) + \nabla g(x) = 0$$, và bằng cách cho phép $$\frac{\delta}{\delta \lambda} L(x, \lambda) = 0$$ ta có $$g(x) = 0$$. Nói cách khác, tối ưu $$x^*$$ và $$\lambda^*$$ của hàm Lagrange $$L(x, \lambda)$$ không chỉ tối đa hóa $$f(x)$$, mà còn đáp ứng các hạn chế $$g(x) = 0$$.

Đến thời điểm này, những đề cập trên thảo luận về trường hợp của $$g(x) = 0$$. Bước tiếp theo của ta là xem xét giải pháp tối ưu với các hạn chế $$g(x) \ge 0$$. Trong trường hợp này, có hai giải pháp có thể: (1) các điểm tĩnh nằm ở bề mặt $$g(x) = 0$$ và (2) những điểm nằm trong khu vực $$g(x) > 0$$. Các điểm tĩnh tại trường hợp đầu tiên được gọi là *hoạt động*, trong khi những điểm tĩnh ở trường hợp thứ hai được gọi là *không hoạt động*.

Trong trường hợp trước, sự tương tự hạn chế với các giải pháp được thảo luận ở trên nơi ta có các điểm tĩnh của hàm Lagrange tương ứng với $$\lambda \neq 0$$. Tuy nhiên, ta thấy các nhân Lagrange là một số đáng để kiểm tra. Ta đã biết rằng điểm tối ưu cho hàm Lagrange nằm ở ranh giới $$g(x) = 0$$. Tuy nhiên, khi ta đang xem xét vùng $$g(x) > 0$$, điều này có nghĩa là $$\nabla g(x) < 0$$, trong khi $$\nabla f(x) > 0$$ khi ta đang di chuyển đến các điểm tối đa. Theo đó, ta có $$\nabla f(x) = -\lambda \nabla g(x)$$ cho khoảng $$\lambda > 0$$. Trong trường hợp sau đây, hàm $$g(x)$$ không đóng vai trò, do đó điều kiện tĩnh đơn giản là $$\nabla f(x) = 0$$. Trong cả hai trường hợp, ta có $$\lambda g(x) = 0$$, do đó giải pháp tối đa hóa hàm $$f(x)$$ đối tượng đến $$g(x) \ge 0$$ được đạt được bằng cách tối ưu hóa hàm Lagrange $$L(x, \lambda)$$ đối tượng các điều kiện sau:

$$
\begin{aligned}
    g(x) &\ge 0 \\
    \lambda &\ge 0 \\
    \lambda g(x) &= 0
\end{aligned}
$$

Đây được gọi là điều kiện **Karush-Kuhn-Tucker (KKT)**.

Trong trường hợp hai nơi ta muốn giảm thiểu hàm $$f(x)$$ theo các hạn chế $$g(x) \ge 0$$, sau đó ta giảm thiểu hàm Lagrange

$$
L(x, \lambda) = f(x) - \lambda g(x)
$$

đối với $$x$$, và một lần nữa là $$\lambda \ge 0$$.

## Tài liệu tham khảo {#references}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
