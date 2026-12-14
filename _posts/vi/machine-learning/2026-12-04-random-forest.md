---
title: "Rừng ngẫu nhiên"
slug: random-forest
order: 90
topics: [machine-learning]
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Rừng ngẫu nhiên kết hợp nhiều [cây quyết định]{{ '/vi/writing/machine-learning/decision-tree/' | relative_url }}. Trong cách xây dựng bằng bootstrap, mỗi cây nhận một mẫu huấn luyện riêng lấy lại có hoàn lại từ dữ liệu gốc. Ở mỗi nút cần chia, thuật toán lấy ngẫu nhiên một tập con mới của các đặc trưng. Rừng kết hợp dự đoán bằng bỏ phiếu trong bài toán phân loại hoặc lấy trung bình trong bài toán hồi quy. [Breiman, Random Forests (2001)](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf)

## Huấn luyện rừng ngẫu nhiên {#training-the-forest}

Với $$N$$ quan sát đào tạo, $$d$$ tính năng, $$B$$ cây và một tính năng ứng cử viên đếm $$m$$ với $$1\le m\le d$$:

1. Đối với mỗi cây, vẽ các chỉ số đào tạo $$N$$ một cách độc lập và đồng đều với thay thế. Nếu một quan sát được thực hiện nhiều hơn một lần, nó góp phần vào việc tính toán phân chia và lá của cây mỗi lần.
2. Ở mỗi nút, mẫu $$m$$ có các tính năng khác nhau một cách đồng nhất mà không thay thế. Đánh giá sự chia rẽ của ứng cử viên về những tính năng đó và chọn một người có lợi nhuận cao nhất.
3. Cứ tiếp tục trồng cây cho đến khi đạt được các tiêu chí dừng. Lặp lại thủ tục với các lựa chọn ngẫu nhiên mới cho mỗi cây.

Đối với một tính năng cụ thể, khả năng xuất hiện trong một tập hợp được rút ra ngẫu nhiên của $$m$$ ứng cử viên là

$$
\begin{aligned}
\Pr(\text{feature is considered})
&=\frac{\binom{d-1}{m-1}}{\binom{d}{m}}\\
&=\frac{(d-1)!}{(m-1)!(d-m)!}
  \frac{m!(d-m)!}{d!}\\
&=\frac{m}{d}.
\end{aligned}
$$

Máy số xác định tính năng trong tập con và chọn các tính năng còn lại $$m-1$$. Các tập con nhỏ hơn cho các tính năng khác nhiều cơ hội hơn để xác định phân chia. Khi $$m=d$$, cấu trúc này giảm xuống là bootstrap tổng hợp các cây với tất cả các tính năng có sẵn tại mỗi nút.

## Dự đoán {#prediction}

Cho $$h_b(x)$$ là dự đoán của cây $$b$$. Đối với việc bỏ phiếu cứng, phần bỏ phiếu cho lớp $$c$$ là

$$
V_c(x)=\frac1B\sum_{b=1}^B\mathbf 1\{h_b(x)=c\}.
$$

Rừng chọn một lớp có tỷ lệ phiếu bầu lớn nhất, sử dụng một quy tắc cố định để phá vỡ mối quan hệ. Ví dụ, dự đoán $$(A,B,A,A,B)$$ cho số phiếu nhỏ $$3/5$$ cho $$A$$ và $$2/5$$ cho $$B$$, vì vậy rừng dự đoán $$A$$. Với hơn hai lớp, lớp chiến thắng cần nhiều phiếu nhất, ngay cả khi nó nhận được ít hơn một nửa.

Để giảm, dự đoán rừng là $$\bar h_B(x)=B^{-1}\sum_{b=1}^B h_b(x)$$. Đối với bất kỳ mục tiêu cố định $$y$$, mở rộng mỗi phần còn lại bình phương xung quanh trung bình tập hợp sẽ cho

$$
\begin{aligned}
\frac1B\sum_{b=1}^B(y-h_b(x))^2
&=\frac1B\sum_{b=1}^B
 \bigl[(y-\bar h_B(x))+(\bar h_B(x)-h_b(x))\bigr]^2\\
&=(y-\bar h_B(x))^2
  +\frac1B\sum_{b=1}^B(h_b(x)-\bar h_B(x))^2.
\end{aligned}
$$

Tiêu đề chéo biến mất vì $$\sum_b(h_b(x)-\bar h_B(x))=0$$. Vì vậy, sai lầm vuông của tập hợp là tối đa sai lầm vuông trung bình của các cây trên ví dụ đó. Sự bình đẳng tồn tại khi tất cả các cây dự đoán giá trị tương tự.

## Ảnh hưởng của tương quan khi lấy trung bình dự đoán của các cây {#why-correlation-matters-when-averaging-trees}

<div class="math-statement" markdown="block">

<p class="math-statement-title">Kết quả · Phương sai của trung bình dự đoán từ các cây có tương quan</p>

Giả sử các dự đoán cây ngẫu nhiên ở một đầu vào cố định có sự biến đổi chung $$\sigma^2>0$$ và tương quan cặp chung $$\rho$$ dưới sự ngẫu nhiên đang được xem xét. Vậy thì

$$
\operatorname{Var}(\bar h_B(x))
=\sigma^2\left(\rho+\frac{1-\rho}{B}\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy viết $$H_b=h_b(x)$$. Việc mở rộng sự khác biệt của tổng số cung cấp một thuật ngữ đường vạch cho mỗi cây và một thuật ngữ ngoại hình cho mỗi cặp cây khác nhau được sắp xếp:

$$
\begin{aligned}
\operatorname{Var}(\bar h_B(x))
&=\frac{1}{B^2}\operatorname{Var}\left(\sum_{b=1}^B H_b\right)\\
&=\frac1{B^2}\left(
 \sum_{b=1}^B\operatorname{Var}(H_b)
 +\sum_{b\ne j}\operatorname{Cov}(H_b,H_j)\right)\\
&=\frac1{B^2}\left[B\sigma^2+B(B-1)\rho\sigma^2\right]\\
&=\sigma^2\left(\rho+\frac{1-\rho}{B}\right).
\end{aligned}
$$

Dòng thứ ba sử dụng các thuật ngữ đường vạch $$B$$ và cặp đường vạch ngoài thứ tự $$B(B-1)$$. Mỗi sự tương đồng giữa các cây khác nhau là $$\rho\sigma^2$$ theo các giả định được nêu.

</details>

Ví dụ, nếu $$\sigma^2=1$$, $$\rho=0.2$$ và $$B=100$$, sự khác biệt là $$0.2+0.8/100=0.208$$. Dưới mô hình đơn giản này, mối tương quan tích cực cố định đóng góp một thuật ngữ vẫn còn ngay cả khi thêm nhiều cây.

Nguồn của sự ngẫu nhiên là quan trọng. Tùy thuộc vào một bộ huấn luyện cố định, cây được xây dựng bằng cách vẽ ngẫu nhiên độc lập độc lập ở một đầu vào cố định. Nếu tập hợp đào tạo cũng thay đổi, tất cả các cây chia sẻ cùng một tập hợp dữ liệu ngẫu nhiên, có thể gây ra mối tương quan. Lượng tính toán này theo sự biến động dự đoán hồi quy. Lỗi phân loại cũng phụ thuộc vào việc cây bầu cho lớp đúng bao nhiêu lần. [Breiman, Random Forests (2001)](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf)

## Đánh giá trên các mẫu ngoài túi (OOB) {#out-of-bag-evaluation}

Một quan sát đào tạo là **ra khỏi túi (OOB)** cho một cây nếu chỉ số của nó không bao giờ xuất hiện trong mẫu bootstrap của cây đó.

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với chỉ số đào tạo cố định $$i$$, khả năng bỏ lỡ nó trong một lần rút thăm là $$1-1/N$$. Có $$N$$ lần lấy mẫu độc lập cho mỗi cây, vì vậy

$$
q_N=\Pr(i\text{ is OOB for one tree})=\left(1-\frac1N\right)^N.
$$

Đối với $$N>1$$, lấy logarithm và sử dụng sự mở rộng thứ nhất của $$\ln(1-u)$$ ở 0:

$$
\begin{aligned}
\ln q_N
&=N\ln(1-1/N)\\
&=N\left(-\frac1N+O\left(\frac1{N^2}\right)\right)\\
&=-1+O(1/N).
\end{aligned}
$$

Vì hàm biểu diễn là liên tục, $$q_N\to e^{-1}\approx0.368$$. Nếu $$M_i$$ là số lượng cây mà điểm $$i$$ là OOB, tính tuyến tính của kỳ vọng sẽ đưa đến $$\mathbb E[M_i]=Bq_N$$.

</details>

Đối với mỗi điểm đào tạo, dự đoán sử dụng chỉ cây OOB của nó. Định nghĩa $$\mathcal B_i$$ là tập hợp các chỉ số của họ và $$I=\{i:\lvert \mathcal B_i\rvert>0\}$$. Để trở lại, tính toán dự đoán OOB và lỗi bình phương trung bình như sau:

$$
\begin{aligned}
\hat y_i^{\mathrm{OOB}}
&=\frac1{\lvert \mathcal B_i\rvert}\sum_{b\in\mathcal B_i}h_b(x_i),\\
\mathrm{MSE}_{\mathrm{OOB}}
&=\frac1{\lvert I\rvert}\sum_{i\in I}(y_i-\hat y_i^{\mathrm{OOB}})^2.
\end{aligned}
$$

Để phân loại, sử dụng cùng một bộ cây hạn chế để bỏ phiếu, sau đó trung bình các chỉ số phân loại sai trên $$I$$. Nếu không có điểm nào có dự đoán OOB, điểm OOB là không xác định. [Breiman, Random Forests (2001), Phần 3.1](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf#page=8)

## Tài liệu tham khảo {#references}

- Breiman, L. (2001). [Random Forests](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf).

### Đọc thêm về học máy {#further-reading-in-machine-learning}

- Bishop, C. M. (2006). [*Pattern Recognition and Machine Learning*](https://link.springer.com/book/9780387310732). Springer.
- Murphy, K. P. (2023). [*Probabilistic Machine Learning: Advanced Topics*](https://probml.github.io/pml-book/book2.html). MIT Press.
