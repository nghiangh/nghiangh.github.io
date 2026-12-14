---
title: Định lý giới hạn trung tâm
slug: central-limit-theorem
topics: [probability]
order: 110
lang: vi
published: true
math: true
authors: [nghia-hieu-nguyen]
---

[Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}) cho biết trung bình mẫu tiến tới trung bình tổng thể. Định lý giới hạn trung tâm mô tả dao động còn lại khi ta phóng đại độ chênh lệch lên $$\sqrt n$$. Hai kết quả này đặt nền tảng cho nhiều phương pháp thống kê, với các ứng dụng trong học máy và khoa học hiện đại.

## Tổng riêng và thang dao động {#partial-sums-and-the-fluctuation-scale}

Cho $$X_1,X_2,\ldots$$ là các biến ngẫu nhiên giá trị thực, độc lập và cùng phân phối (IID), có kỳ vọng $$\mu$$ và phương sai hữu hạn, dương $$\sigma^2$$. Đặt

$$
S_n=\sum_{j=1}^n X_j,\qquad \bar X_n=\frac{S_n}{n}.
$$

Tính tuyến tính cho $$\mathbb E[S_n]=n\mu$$. Tính độc lập làm cho mỗi số hạng chéo $$\mathbb E[(X_j-\mu)(X_k-\mu)]$$ bằng không khi $$j\ne k$$, nên khai triển bình phương cho $$\operatorname{Var}(S_n)=n\sigma^2$$. Do đó $$\mathbb E[\bar X_n]=\mu$$ và $$\operatorname{Var}(\bar X_n)=\sigma^2/n$$. Vì vậy tổng và trung bình có cùng dạng chuẩn hóa

$$
Z_n=\frac{S_n-n\mu}{\sigma\sqrt n}
=\frac{\bar X_n-\mu}{\sigma/\sqrt n}.
$$

Mỗi $$Z_n$$ có kỳ vọng bằng không và phương sai bằng một. Phân phối số lớn yếu cho $$\bar X_n\xrightarrow{\mathbb P}\mu$$, còn định lý giới hạn trung tâm mô tả phân phối của $$Z_n$$ trên thang dao động $$\sigma/\sqrt n$$.

## Định lý giới hạn trung tâm cổ điển {#the-classical-central-limit-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý giới hạn trung tâm Lindeberg–Lévy)</p>

Với các biến ngẫu nhiên thực IID $$X_1,X_2,\ldots$$ có kỳ vọng chung $$\mu$$ và $$0<\sigma^2=\operatorname{Var}(X_1)<\infty$$, ta có

$$
\frac{S_n-n\mu}{\sigma\sqrt n}
=\frac{\sqrt n(\bar X_n-\mu)}{\sigma}
\xrightarrow{d} Z,\qquad Z\sim\mathcal N(0,1).
$$

Tương đương, với mọi $$z\in\mathbb R$$,

$$
\lim_{n\to\infty}\mathbb P\!\left(\frac{S_n-n\mu}{\sigma\sqrt n}\le z\right)
=\Phi(z),\qquad
\Phi(z)=\int_{-\infty}^z\frac{e^{-u^2/2}}{\sqrt{2\pi}}\,du.
$$

</div>

[Cách phát biểu hội tụ theo phân phối bằng hàm phân phối]{{ '/vi/writing/probability/convergence-of-random-variables/#convergence-in-distribution' | relative_url }} yêu cầu sự hội tụ tại mọi điểm liên tục của hàm phân phối giới hạn. Ở đây điều kiện áp dụng cho mọi số thực $$z$$ vì $$\Phi$$ liên tục. Phân phối ban đầu có thể rời rạc, liên tục tuyệt đối hoặc hỗn hợp. Khi $$\sigma^2=0$$, ta có $$X_j=\mu$$ hầu chắc chắn với mỗi chỉ số và các tổng đã định tâm đều bằng không.

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$Y_j=(X_j-\mu)/\sigma$$ và $$\varphi(t)=\mathbb E[e^{itY_1}]$$. Khi đó $$\mathbb E[Y_1]=0$$ và $$\mathbb E[Y_1^2]=1$$. Dùng các quy tắc về đổi thang đo và tổng độc lập trong bài [Kỳ vọng]{{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}, ta có

$$
Z_n=\frac{Y_1+\cdots+Y_n}{\sqrt n},
\qquad
\varphi_{Z_n}(t)=\bigl[\varphi(t/\sqrt n)\bigr]^n.
$$

Các công thức mômen cho $$\varphi(0)=1$$, $$\varphi'(0)=0$$ và $$\varphi''(0)=-1$$. Áp dụng định lý Taylor tại không cho phần thực và phần ảo của $$\varphi$$. Với mỗi $$t$$ cố định, ta được

$$
\varphi(u)=1-\frac{u^2}{2}+o(u^2),
\qquad
\varphi(t/\sqrt n)=1-\frac{t^2}{2n}+o(1/n).
$$

Giới hạn cơ bản $$(1-t^2/(2n))^n\to e^{-t^2/2}$$ cho giá trị giới hạn cần tìm của $$[\varphi(t/\sqrt n)]^n$$. Thật vậy, cả $$a=\varphi(t/\sqrt n)$$ và $$b=1-t^2/(2n)$$ đều có môđun không vượt quá một khi $$n$$ đủ lớn. Phân tích $$a^n-b^n$$ thành tích cho $$\lvert a^n-b^n\rvert\le n\lvert a-b\rvert\to0$$.

Giới hạn $$e^{-t^2/2}$$ là hàm đặc trưng của $$\mathcal N(0,1)$$. Theo [định lý liên tục Lévy]{{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}, ta có $$Z_n\xrightarrow{d}\mathcal N(0,1)$$.

</details>

Số hạng tuyến tính triệt tiêu vì các số hạng của tổng đã được định tâm, còn số hạng bậc hai do phương sai quyết định. Tại $$t/\sqrt n$$, mỗi thừa số sai khác với $$1$$ một lượng có bậc $$1/n$$, nên tích của $$n$$ thừa số như vậy vẫn có giới hạn không tầm thường. Chứng minh không đòi hỏi mật độ hoặc hàm sinh mômen.

## Xấp xỉ chuẩn cho tổng và trung bình {#normal-approximations-for-sums-and-means}

Định lý giới hạn trung tâm gợi ý xấp xỉ $$S_n$$ bằng phân phối chuẩn có kỳ vọng $$n\mu$$ và phương sai $$n\sigma^2$$, và xấp xỉ $$\bar X_n$$ bằng phân phối chuẩn có kỳ vọng $$\mu$$ và phương sai $$\sigma^2/n$$. Để xấp xỉ xác suất trên một khoảng, chuẩn hóa cả hai đầu mút. Ví dụ

$$
\mathbb P(a\le S_n\le b)
\approx
\Phi\!\left(\frac{b-n\mu}{\sigma\sqrt n}\right)
-
\Phi\!\left(\frac{a-n\mu}{\sigma\sqrt n}\right).
$$

Định lý giới hạn trung tâm phát biểu về giới hạn của phân phối đã chuẩn hóa. Sai số tại một cỡ mẫu cụ thể phụ thuộc vào phân phối ban đầu và biến cố đang được xấp xỉ.

<details class="math-proof" markdown="block">
<summary>Ví dụ về tổng các quan sát có phân phối đều</summary>

Với các biến IID $$X_j\sim\operatorname{Unif}(0,1)$$, kỳ vọng là $$1/2$$ và phương sai là $$1/12$$. Khi $$n=48$$, tổng có kỳ vọng $$24$$ và độ lệch chuẩn $$\sqrt{48/12}=2$$. Do đó

$$
\mathbb P(20\le S_{48}\le28)
=\mathbb P(-2\le Z_{48}\le2)
\approx\Phi(2)-\Phi(-2)
\approx0.9545.
$$

Viết theo trung bình mẫu, ta được cùng một giá trị xấp xỉ cho $$\mathbb P(5/12\le\bar X_{48}\le7/12)$$.

</details>

### Xấp xỉ phân phối nhị thức và hiệu chỉnh liên tục {#binomial-approximation-and-continuity-correction}

Nếu $$X_j$$ là các biến Bernoulli IID có xác suất thành công $$p\in(0,1)$$ thì $$S_n\sim\operatorname{Bin}(n,p)$$. Mỗi $$X_j$$ có kỳ vọng $$p$$ và phương sai $$p(1-p)$$, nên

$$
\frac{S_n-np}{\sqrt{np(1-p)}}\xrightarrow{d}\mathcal N(0,1).
$$

Để xấp xỉ $$\mathbb P(j\le S_n\le k)$$ với các số nguyên $$j\le k$$, bao mỗi số nguyên bằng một khoảng độ dài một có tâm tại số đó. Vì $$S_n$$ nhận giá trị nguyên, biến cố trên chính xác là $$\{j-\tfrac12<S_n<k+\tfrac12\}$$. Việc áp dụng xấp xỉ chuẩn tại hai đầu mút đã dịch gọi là **hiệu chỉnh liên tục**

$$
\mathbb P(j\le S_n\le k)
\approx
\Phi\!\left(\frac{k+1/2-np}{\sqrt{np(1-p)}}\right)
-
\Phi\!\left(\frac{j-1/2-np}{\sqrt{np(1-p)}}\right).
$$

<details class="math-proof" markdown="block">
<summary>Ví dụ về xác suất trên một khoảng của phân phối nhị thức</summary>

Với $$S_{100}\sim\operatorname{Bin}(100,0.3)$$, kỳ vọng là $$30$$ và phương sai là $$21$$. Để ước lượng $$\mathbb P(25\le S_{100}\le35)$$, dùng hai đầu mút $$24.5$$ và $$35.5$$. Ta có xấp xỉ

$$
\Phi\!\left(\frac{5.5}{\sqrt{21}}\right)
-\Phi\!\left(-\frac{5.5}{\sqrt{21}}\right)
\approx0.7699.
$$

Biểu thức chính xác $$\sum_{k=25}^{35}\binom{100}{k}(0.3)^k(0.7)^{100-k}$$ có giá trị khoảng $$0.7704$$.

</details>

## Thay thế độ lệch chuẩn tổng thể {#replacing-the-population-standard-deviation}

Khi lấy mẫu, ta có thể chưa biết $$\sigma$$. Có thể thay nó bằng độ lệch chuẩn mẫu nếu độ lệch chuẩn mẫu là ước lượng nhất quán của $$\sigma$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Định lý giới hạn trung tâm cho trung bình mẫu chuẩn hóa bằng độ lệch chuẩn mẫu)</p>

Với các giả thiết của định lý giới hạn trung tâm cổ điển, định nghĩa phương sai mẫu khi $$n\ge2$$ như sau

$$
s_n^2=\frac1{n-1}\sum_{j=1}^n(X_j-\bar X_n)^2.
$$

Khi đó $$s_n\xrightarrow{\mathbb P}\sigma$$ và

$$
\frac{\sqrt n(\bar X_n-\mu)}{s_n}\xrightarrow{d}\mathcal N(0,1),
$$

trong đó quy ước thống kê bằng không trên biến cố $$\{s_n=0\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khai triển phương sai mẫu quanh $$\mu$$ cho

$$
s_n^2=\frac{n}{n-1}
\left(\frac1n\sum_{j=1}^n (X_j-\mu)^2-(\bar X_n-\mu)^2\right).
$$

Luật số lớn áp dụng cho các bình phương độ lệch IID vì chúng có kỳ vọng $$\sigma^2<\infty$$. Trung bình mẫu của chúng hội tụ theo xác suất về $$\sigma^2$$, còn $$(\bar X_n-\mu)^2$$ hội tụ theo xác suất về không. Do đó $$s_n^2\xrightarrow{\mathbb P}\sigma^2$$ và tính liên tục của hàm căn bậc hai cho $$s_n\xrightarrow{\mathbb P}\sigma$$.

Vì $$\sigma>0$$, tỉ số $$\sigma/s_n$$ hội tụ theo xác suất về $$1$$ khi mở rộng bằng không trên $$\{s_n=0\}$$. Thật vậy, xác suất để $$s_n$$ nhỏ hơn $$\sigma/2$$ tiến về không. Trên biến cố còn lại, dùng tính liên tục của phép lấy nghịch đảo tại $$\sigma$$. Thống kê là tích của tỉ số mở rộng này với $$Z_n$$. Áp dụng [định lý Slutsky]{{ '/vi/writing/probability/convergence-of-random-variables/#continuous-mapping-and-slutskys-theorem' | relative_url }} để kết luận.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
