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

[Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}) cho biết trung bình mẫu (sample mean) tiến về kỳ vọng (expectation) khi cỡ mẫu tăng. Định lý giới hạn trung tâm mô tả phân phối của sai lệch sau khi nhân với $$\sqrt n$$. Sau khi chia tiếp cho độ lệch chuẩn (standard deviation) của mỗi quan sát, phân phối giới hạn là phân phối chuẩn (normal distribution) tắc. Kết quả này là cơ sở để xấp xỉ xác suất liên quan đến tổng và trung bình mẫu.

## Tổng riêng (partial sum) và thang dao động {#partial-sums-and-the-fluctuation-scale}

Cho $$X_1,X_2,\ldots$$ là các biến ngẫu nhiên thực (real-valued random variables) độc lập và cùng phân phối (independent and identically distributed, IID), có kỳ vọng $$\mu$$ và phương sai (variance) $$0<\sigma^2<\infty$$. Ký hiệu tổng riêng và trung bình mẫu lần lượt là

$$
S_n=\sum_{j=1}^n X_j,\qquad \bar X_n=\frac{S_n}{n}.
$$

Theo tính tuyến tính của kỳ vọng, $$\mathbb E[S_n]=n\mu$$. Khi khai triển $$\mathbb E[(S_n-n\mu)^2]$$, mỗi số hạng chéo $$\mathbb E[(X_j-\mu)(X_k-\mu)]$$ với $$j\ne k$$ bằng $$0$$ vì hai biến độc lập và đã được trừ kỳ vọng. Vì vậy, phương sai của tổng là tổng các phương sai thành phần.

$$
\operatorname{Var}(S_n)=n\sigma^2,\qquad
\mathbb E[\bar X_n]=\mu,\qquad
\operatorname{Var}(\bar X_n)=\frac{\sigma^2}{n}.
$$

Để chuẩn hóa, ta trừ kỳ vọng rồi chia cho độ lệch chuẩn. Áp dụng cho tổng riêng hay trung bình mẫu đều cho cùng một biến ngẫu nhiên.

$$
Z_n=\frac{S_n-n\mu}{\sigma\sqrt n}
=\frac{\bar X_n-\mu}{\sigma/\sqrt n}.
$$

Mỗi $$Z_n$$ có kỳ vọng $$0$$ và phương sai $$1$$. Luật số lớn yếu (weak law of large numbers) cho $$\bar X_n\xrightarrow{\mathbb P}\mu$$. Định lý giới hạn trung tâm xác định phân phối giới hạn của $$Z_n$$, tức sai lệch của trung bình mẫu khi đo theo đơn vị $$\sigma/\sqrt n$$.

## Định lý giới hạn trung tâm (central limit theorem) {#the-classical-central-limit-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý giới hạn trung tâm Lindeberg–Lévy)</p>

Nếu $$X_1,X_2,\ldots$$ là dãy biến ngẫu nhiên thực IID có kỳ vọng $$\mu$$ và $$0<\sigma^2=\operatorname{Var}(X_1)<\infty$$ thì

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

Theo định nghĩa, [hội tụ theo phân phối]({{ '/vi/writing/probability/convergence-of-random-variables/#convergence-in-distribution' | relative_url }}) đòi hỏi hàm phân phối của $$Z_n$$ hội tụ tại mọi điểm liên tục của hàm phân phối giới hạn. Vì $$\Phi$$ liên tục trên $$\mathbb R$$, công thức trên đúng với mọi $$z\in\mathbb R$$. Các quan sát ban đầu có thể có phân phối rời rạc (discrete distribution), liên tục tuyệt đối (absolutely continuous) hoặc hỗn hợp.

Giả thiết $$\sigma>0$$ bảo đảm phép chuẩn hóa xác định. Nếu $$\sigma^2=0$$, ta có $$X_j=\mu$$ a.s. với mọi $$j$$, nên $$S_n-n\mu=0$$ a.s. với mọi $$n$$.

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$Y_j=(X_j-\mu)/\sigma$$ và gọi $$\varphi(t)=\mathbb E[e^{itY_1}]$$ là hàm đặc trưng (characteristic function) chung của các $$Y_j$$. Khi đó $$\mathbb E[Y_1]=0$$, $$\mathbb E[Y_1^2]=1$$ và $$Z_n=(Y_1+\cdots+Y_n)/\sqrt n$$. Tính độc lập (independence) cho phép tách kỳ vọng của tích thành tích các kỳ vọng.

$$
\begin{aligned}
\varphi_{Z_n}(t)
&=\mathbb E\!\left[\prod_{j=1}^n e^{itY_j/\sqrt n}\right]\\
&=\prod_{j=1}^n\mathbb E[e^{itY_j/\sqrt n}]\\
&=\bigl[\varphi(t/\sqrt n)\bigr]^n.
\end{aligned}
$$

Vì $$Y_1$$ có moment bậc hai hữu hạn, ta có thể lấy hai đạo hàm của hàm đặc trưng bằng công thức trong mục [Hàm đặc trưng và cách xác định phân phối]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

$$
\varphi(0)=1,\qquad
\varphi'(0)=i\mathbb E[Y_1]=0,\qquad
\varphi''(0)=-\mathbb E[Y_1^2]=-1.
$$

Khai triển Taylor cho phần thực và phần ảo tại $$u=0$$ cho $$\varphi(u)=1-u^2/2+o(u^2)$$. Thay $$u=t/\sqrt n$$ với $$t$$ cố định, ta được

$$
\varphi(t/\sqrt n)=1-\frac{t^2}{2n}+o(1/n).
$$

Đặt $$a_n=\varphi(t/\sqrt n)$$ và $$b_n=1-t^2/(2n)$$. Hàm đặc trưng luôn có môđun không vượt quá $$1$$, còn $$\lvert b_n\rvert\le1$$ khi $$n$$ đủ lớn. Tách hiệu hai lũy thừa rồi dùng $$\lvert a_n-b_n\rvert=o(1/n)$$, ta được

$$
\begin{aligned}
\lvert a_n^n-b_n^n\rvert
&=\left\lvert(a_n-b_n)\sum_{k=0}^{n-1}a_n^{n-1-k}b_n^k\right\rvert\\
&\le n\lvert a_n-b_n\rvert
\longrightarrow 0.
\end{aligned}
$$

Vì $$b_n^n=(1-t^2/(2n))^n\to e^{-t^2/2}$$, ta có $$\varphi_{Z_n}(t)\to e^{-t^2/2}$$ với mọi $$t\in\mathbb R$$. Giới hạn này là hàm đặc trưng của phân phối chuẩn tắc. Theo [định lý liên tục Lévy]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}), $$Z_n\xrightarrow{d}Z$$ với $$Z\sim\mathcal N(0,1)$$.

</details>

Phép trừ kỳ vọng làm số hạng bậc nhất trong khai triển Taylor triệt tiêu. Phương sai quyết định số hạng bậc hai. Khi thay $$u=t/\sqrt n$$, số hạng bậc hai trở thành $$-t^2/(2n)$$ và tạo ra giới hạn $$e^{-t^2/2}$$ sau khi nâng lên lũy thừa $$n$$.

## Xấp xỉ chuẩn (normal approximation) cho tổng và trung bình {#normal-approximations-for-sums-and-means}

Với cỡ mẫu đủ lớn, ta dùng $$\mathcal N(n\mu,n\sigma^2)$$ để xấp xỉ phân phối của $$S_n$$ và $$\mathcal N(\mu,\sigma^2/n)$$ để xấp xỉ phân phối của $$\bar X_n$$. Để tính xác suất tổng nằm trong một khoảng, ta chuẩn hóa hai đầu mút rồi lấy hiệu hai giá trị của hàm phân phối chuẩn tắc.

$$
\mathbb P(a\le S_n\le b)
\approx
\Phi\!\left(\frac{b-n\mu}{\sigma\sqrt n}\right)
-
\Phi\!\left(\frac{a-n\mu}{\sigma\sqrt n}\right).
$$

Độ chính xác của phép xấp xỉ tại một cỡ mẫu cụ thể phụ thuộc vào phân phối của từng quan sát và khoảng đang xét.

<details class="math-proof" markdown="block">
<summary>Ví dụ về tổng các biến có phân phối đều</summary>

Cho các biến IID $$X_j\sim\operatorname{Unif}(0,1)$$. Mỗi biến có kỳ vọng $$1/2$$ và phương sai $$1/12$$, nên tổng của $$48$$ biến có kỳ vọng $$24$$ và độ lệch chuẩn $$\sqrt{48/12}=2$$. Hai đầu mút $$20$$ và $$28$$ tương ứng với $$-2$$ và $$2$$ sau khi chuẩn hóa.

$$
\mathbb P(20\le S_{48}\le28)
=\mathbb P(-2\le Z_{48}\le2)
\approx\Phi(2)-\Phi(-2)
\approx0.9545.
$$

Chia hai đầu mút của khoảng ban đầu cho $$48$$, ta thu được cùng giá trị xấp xỉ cho $$\mathbb P(5/12\le\bar X_{48}\le7/12)$$.

</details>

### Xấp xỉ phân phối nhị thức (binomial distribution) và hiệu chỉnh liên tục (continuity correction) {#binomial-approximation-and-continuity-correction}

Nếu các $$X_j$$ là biến Bernoulli IID với xác suất thành công $$p\in(0,1)$$, tổng $$S_n$$ đếm số lần thành công và có phân phối $$\operatorname{Bin}(n,p)$$. Vì $$\mathbb E[X_j]=p$$ và $$\operatorname{Var}(X_j)=p(1-p)$$, định lý giới hạn trung tâm cho

$$
\frac{S_n-np}{\sqrt{np(1-p)}}\xrightarrow{d}\mathcal N(0,1).
$$

Để xấp xỉ $$\mathbb P(j\le S_n\le k)$$ với hai số nguyên $$j\le k$$, ta gắn mỗi giá trị nguyên $$r$$ với một khoảng rộng một đơn vị, có tâm tại $$r$$. Các khoảng ứng với $$j,\ldots,k$$ trải từ $$j-\tfrac12$$ đến $$k+\tfrac12$$. Vì $$S_n$$ chỉ nhận giá trị nguyên, biến cố (event) $$\{j\le S_n\le k\}$$ bằng $$\{j-\tfrac12<S_n<k+\tfrac12\}$$. Dùng hai đầu mút đã dịch khi tính xác suất chuẩn là bước **hiệu chỉnh liên tục** (continuity correction).

$$
\mathbb P(j\le S_n\le k)
\approx
\Phi\!\left(\frac{k+1/2-np}{\sqrt{np(1-p)}}\right)
-
\Phi\!\left(\frac{j-1/2-np}{\sqrt{np(1-p)}}\right).
$$

<details class="math-proof" markdown="block">
<summary>Ví dụ về xấp xỉ xác suất nhị thức</summary>

Với $$S_{100}\sim\operatorname{Bin}(100,0.3)$$, tổng có kỳ vọng $$30$$ và phương sai $$21$$. Để xấp xỉ $$\mathbb P(25\le S_{100}\le35)$$, ta dùng hai đầu mút đã hiệu chỉnh là $$24.5$$ và $$35.5$$. Trừ $$30$$ rồi chia cho $$\sqrt{21}$$ ở hai đầu mút, ta được

$$
\Phi\!\left(\frac{5.5}{\sqrt{21}}\right)
-\Phi\!\left(-\frac{5.5}{\sqrt{21}}\right)
\approx0.7699.
$$

Tính trực tiếp theo hàm khối xác suất (probability mass function, PMF) nhị thức cho kết quả

$$
\mathbb P(25\le S_{100}\le35)
=\sum_{k=25}^{35}\binom{100}{k}(0.3)^k(0.7)^{100-k}
\approx0.7704.
$$

</details>

## Thay thế độ lệch chuẩn tổng thể (population standard deviation) {#replacing-the-population-standard-deviation}

Khi chưa biết độ lệch chuẩn tổng thể $$\sigma$$, ta dùng độ lệch chuẩn mẫu (sample standard deviation) $$s_n$$ để chuẩn hóa. Hệ quả sau cho thấy $$s_n$$ hội tụ theo xác suất (convergence in probability) về $$\sigma$$ và phép thay này vẫn cho cùng phân phối giới hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Chuẩn hóa trung bình bằng độ lệch chuẩn mẫu)</p>

Giữ các giả thiết của định lý giới hạn trung tâm cổ điển. Với $$n\ge2$$, đặt $$s_n^2$$ là phương sai mẫu (sample variance) và $$s_n=\sqrt{s_n^2}$$.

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

Viết $$X_j-\bar X_n=(X_j-\mu)-(\bar X_n-\mu)$$. Khi khai triển bình phương và cộng theo $$j$$, dùng $$\sum_{j=1}^n(X_j-\mu)=n(\bar X_n-\mu)$$ để rút gọn số hạng chéo. Kết quả là

$$
s_n^2=\frac{n}{n-1}
\left(\frac1n\sum_{j=1}^n (X_j-\mu)^2-(\bar X_n-\mu)^2\right).
$$

Các biến $$(X_j-\mu)^2$$ là IID và có kỳ vọng $$\sigma^2<\infty$$. Theo luật số lớn yếu, trung bình của chúng hội tụ theo xác suất về $$\sigma^2$$. Luật số lớn yếu cũng cho $$\bar X_n-\mu\xrightarrow{\mathbb P}0$$, nên $$(\bar X_n-\mu)^2\xrightarrow{\mathbb P}0$$. Vì $$n/(n-1)\to1$$, suy ra $$s_n^2\xrightarrow{\mathbb P}\sigma^2$$. Tính liên tục của hàm căn bậc hai cho $$s_n\xrightarrow{\mathbb P}\sigma$$.

Đặt $$g(s)=\sigma/s$$ khi $$s>0$$ và $$g(0)=0$$. Vì $$\sigma>0$$, hàm $$g$$ liên tục tại $$\sigma$$, nên $$g(s_n)\xrightarrow{\mathbb P}g(\sigma)=1$$. Theo quy ước trên biến cố $$\{s_n=0\}$$, thống kê đang xét bằng $$Z_n g(s_n)$$. Ta đã có $$Z_n\xrightarrow{d}Z$$ với $$Z\sim\mathcal N(0,1)$$. Áp dụng [định lý Slutsky]({{ '/vi/writing/probability/convergence-of-random-variables/#continuous-mapping-and-slutskys-theorem' | relative_url }}) cho tích này, ta được cùng phân phối giới hạn chuẩn tắc.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
