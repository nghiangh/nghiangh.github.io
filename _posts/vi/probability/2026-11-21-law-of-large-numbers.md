---
title: "Luật số lớn"
slug: law-of-large-numbers
topics: [probability]
order: 100
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Luật số lớn mô tả cách trung bình của các quan sát lặp lại tiến tới trung bình tổng thể. Luật yếu kiểm soát xác suất xảy ra sai lệch tại cỡ mẫu $$n$$. Luật mạnh cho sự hội tụ dọc theo hầu hết mọi mẫu vô hạn. Giới hạn của các biến cố và các bổ đề Borel–Cantelli giúp chuyển từ các cận xác suất sang những kết luận về các mẫu vô hạn đó.

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất và $$\mathbf 1_A$$ là hàm chỉ thị của $$A\in\mathcal F$$. Các dạng hội tụ dùng dưới đây được trình bày trong bài [Hội tụ của biến ngẫu nhiên]{{ '/vi/writing/probability/convergence-of-random-variables/' | relative_url }}.

## Giới hạn của dãy biến cố {#limits-of-sequences-of-events}

### Dãy tăng và dãy giảm {#increasing-and-decreasing-sequences}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dãy biến cố đơn điệu)</p>

Dãy biến cố $$(A_n)_{n\ge1}$$ gọi là **tăng** nếu $$A_n\subseteq A_{n+1}$$ với mọi $$n\ge1$$. Giới hạn của dãy tăng là hợp của các biến cố. Dãy gọi là **giảm** nếu $$A_{n+1}\subseteq A_n$$ với mọi $$n\ge1$$. Giới hạn của dãy giảm là giao của các biến cố. Ta ký hiệu

$$
\begin{aligned}
A_n\uparrow A &\iff A_n\subseteq A_{n+1}\ \text{for all }n,\qquad A=\bigcup_{n\ge1}A_n,\\
A_n\downarrow A &\iff A_{n+1}\subseteq A_n\ \text{for all }n,\qquad A=\bigcap_{n\ge1}A_n.
\end{aligned}
$$

</div>

Nếu $$A_n$$ tăng lên, thì kết quả trong $$A$$ vào khoảng $$A_m$$ và vẫn ở trong mỗi $$A_n$$ sau đó. Kết quả bên ngoài $$A$$ không bao giờ vào. Nếu $$A_n$$ giảm, thì kết quả trong $$A$$ thuộc về mỗi $$A_n$$. Một kết quả ngoài $$A$$ bị thiếu trong khoảng $$A_m$$ và vẫn nằm ngoài chỉ số đó kể từ nay. Do đó $$\mathbf 1_{A_n}(\omega)$$ tăng hoặc giảm xuống còn $$\mathbf 1_A(\omega)$$ với mỗi kết quả.

Vào $$[0,1]$$, các biến cố $$[0,1-1/n]$$ tăng lên $$[0,1)$$, và các biến cố $$[0,1/n]$$ giảm xuống còn $$\{0\}$$. Theo xác suất Lebesgue, xác suất của họ có xu hướng lần lượt là $$1$$ và $$0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính liên tục của xác suất)</p>

Nếu $$A_n\uparrow A$$, thì các biến cố tăng lên và $$A=\bigcup_n A_n$$, sau đó là $$\mathbb P(A_n)\uparrow\mathbb P(A)$$. Nếu $$A_n\downarrow A$$, thì các biến cố giảm và $$A=\bigcap_n A_n$$, sau đó là $$\mathbb P(A_n)\downarrow\mathbb P(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong trường hợp ngày càng tăng, hãy để $$C_1=A_1$$ và $$C_j=A_j\setminus A_{j-1}$$ cho $$j\ge2$$. Các $$C_j$$ là rời nhau, $$A_n=\bigcup_{j=1}^n C_j$$ và $$A=\bigcup_{j\ge1}C_j$$. Số lượng phụ gia cho

$$
\mathbb P(A)=\sum_{j=1}^{\infty}\mathbb P(C_j)
=\lim_{n\to\infty}\sum_{j=1}^n\mathbb P(C_j)
=\lim_{n\to\infty}\mathbb P(A_n).
$$

Trong trường hợp giảm, $$A_n^c\uparrow A^c$$. Sử dụng tính liên tục từ dưới cho các bổ sung và sử dụng $$\mathbb P(A_n)=1-\mathbb P(A_n^c)$$.

</details>

### Hợp và giao tích lũy {#cumulative-unions-and-intersections}

Với bất kỳ chuỗi các biến cố $$(A_n)$$ nào, xác định sự hợp và giao của các biến cố $$N$$ đầu tiên bằng

$$
C_N=\bigcup_{n=1}^N A_n,\qquad D_N=\bigcap_{n=1}^N A_n.
$$

Kể từ $$C_{N+1}=C_N\cup A_{N+1}$$ và $$D_{N+1}=D_N\cap A_{N+1}$$, chuỗi đầu tiên tăng lên và thứ hai giảm xuống. Một kết quả nằm trong khoảng $$C_N$$ chính xác khi nó nằm trong ít nhất một $$A_n$$. Nó nằm trong mỗi $$D_N$$ chính xác khi nó nằm trong mỗi $$A_n$$. Do đó tính liên tục của xác suất cho

$$
\begin{aligned}
C_N\uparrow \bigcup_{n\ge1}A_n
&\qquad\Longrightarrow\qquad \lim_{N\to\infty}\mathbb P(C_N)=\mathbb P\Bigl(\bigcup_{n\ge1}A_n\Bigr),\\
D_N\downarrow \bigcap_{n\ge1}A_n
&\qquad\Longrightarrow\qquad \lim_{N\to\infty}\mathbb P(D_N)=\mathbb P\Bigl(\bigcap_{n\ge1}A_n\Bigr).
\end{aligned}
$$

### Hợp đuôi, giao đuôi và giới hạn biến cố {#tail-unions-tail-intersections-and-event-limits}

Đối với cùng một chuỗi, bây giờ sử dụng các biến cố từ $$N$$ trở đi:

$$
U_N=\bigcup_{n\ge N}A_n,\qquad V_N=\bigcap_{n\ge N}A_n.
$$

Các danh tính $$U_N=A_N\cup U_{N+1}$$ và $$V_N=A_N\cap V_{N+1}$$ cho thấy $$U_{N+1}\subseteq U_N$$ và $$V_N\subseteq V_{N+1}$$. Các giới hạn đơn tông của chúng cho hai giới hạn tiêu chuẩn của một chuỗi sự kiện.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Giới hạn trên, giới hạn dưới và hội tụ của dãy biến cố)</p>

Sử dụng các hợp đuôi và giao đuôi, xác định

$$
\begin{aligned}
\limsup_{n\to\infty}A_n
&=\bigcap_{N=1}^{\infty}\bigcup_{n\ge N}A_n,\\
\liminf_{n\to\infty}A_n
&=\bigcup_{N=1}^{\infty}\bigcap_{n\ge N}A_n.
\end{aligned}
$$

Ta viết $$A_n\to A$$ nếu là $$\liminf_n A_n=\limsup_n A_n=A$$.

</div>

- $$\omega\in\limsup_n A_n$$ nghĩa là $$\forall N\ge1,\ \exists n\ge N:\omega\in A_n$$. Kết quả thuộc về vô số $$A_n$$.
- $$\omega\in\liminf_n A_n$$ nghĩa là $$\exists N\ge1,\ \forall n\ge N:\omega\in A_n$$. Kết quả là thuộc về mỗi đủ muộn $$A_n$$.

Các định nghĩa cho thấy $$\liminf_n A_n\subseteq\limsup_n A_n$$. Các chỉ số $$\mathbf 1_{A_n}(\omega)$$ có giới hạn thấp và tối đa bằng $$\mathbf 1_{\liminf_n A_n}(\omega)$$ và $$\mathbf 1_{\limsup_n A_n}(\omega)$$, tương ứng. Do đó $$A_n\to A$$ chính xác khi $$\mathbf 1_{A_n}(\omega)\to\mathbf 1_A(\omega)$$ ở mỗi kết quả. Ví dụ, trên $$[0,1]$$, các biến cố $$A_n=(0,1/n)$$ giảm xuống còn $$\varnothing$$, trong khi các biến cố $$B_n$$ thay thế giữa $$[0,1/2]$$ và $$(1/2,1]$$ có giới hạn thấp hơn $$\varnothing$$ và giới hạn trên $$[0,1]$$.

Bằng tính liên tục của xác suất áp dụng cho các chuỗi đơn tông này,

$$
\mathbb P(\limsup_n A_n)=\lim_{N\to\infty}\mathbb P(U_N),
\qquad
\mathbb P(\liminf_n A_n)=\lim_{N\to\infty}\mathbb P(V_N).
$$

Kể từ năm $$V_N\subseteq A_N\subseteq U_N$$, ta cũng có

$$
\mathbb P(\liminf_n A_n)
\le\liminf_n\mathbb P(A_n)
\le\limsup_n\mathbb P(A_n)
\le\mathbb P(\limsup_n A_n).
$$

Đặc biệt, $$A_n\to A$$ có nghĩa là $$\mathbb P(A_n)\to\mathbb P(A)$$. Sự hội tụ của xác suất chỉ riêng cho phép các biến cố thay thế, như trong ví dụ $$B_n$$ trên dưới xác suất Lebesgue.

### Hợp và giao của các dãy hội tụ {#unions-and-intersections-of-convergent-sequences}

Nếu $$A_n\to A$$ và $$B_n\to B$$, thì $$A_n\cup B_n\to A\cup B$$ và $$A_n\cap B_n\to A\cap B$$. Đối với một kết quả cố định, thành viên trong mỗi chuỗi cuối cùng đồng ý với thành viên trong giới hạn của nó. Việc lấy lớn nhất trong hai chỉ số cho phép đồng thời đồng ý, do đó, việc thành viên cả trong hợp và giao thông cũng ổn định. Cũng có cùng một lập luận với bất kỳ số lượng chuỗi hữu hạn nào.

Đối với nhiều chuỗi đáng kể, chỉ số cần thiết cho ổn định có thể tăng lên không giới hạn. Ví dụ, để $$A_{j,n}=\Omega$$ khi $$j=n$$ và $$A_{j,n}=\varnothing$$ khác. Đối với mỗi số cố định $$j$$, $$A_{j,n}\to\varnothing$$ là $$n\to\infty$$, trong khi $$\bigcup_{j\ge1}A_{j,n}=\Omega$$ là ở mỗi số $$n$$. Lấy bổ sung cho thấy sự thất bại tương ứng cho các giao diện đếm được.

## Các bổ đề Borel–Cantelli {#the-borelcantelli-lemmas}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Bổ đề</span> (Bổ đề Borel–Cantelli thứ nhất)</p>

Nếu là $$\sum_{n=1}^{\infty}\mathbb P(A_n)<\infty$$, thì là $$\mathbb P(\limsup_n A_n)=0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$N$$, $$\mathbb P(U_N)\le\sum_{n\ge N}\mathbb P(A_n)$$ bởi hợp kết. Số lượng đuôi có xu hướng là không, vì vậy liên tục từ trên sẽ đưa đến $$\mathbb P(\limsup_n A_n)=\lim_N\mathbb P(U_N)=0$$. Chứng minh cũng áp dụng cho các biến cố phụ thuộc.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Bổ đề</span> (Bổ đề Borel–Cantelli thứ hai)</p>

Nếu $$A_n$$ và $$\sum_{n=1}^{\infty}\mathbb P(A_n)=\infty$$ là độc lập đồng thời thì $$\mathbb P(\limsup_n A_n)=1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xây dựng $$N$$. Các bổ sung cũng độc lập với nhau. Đối với mỗi $$M\ge N$$, độc lập và $$1-t\le e^{-t}$$ cho $$t\in[0,1]$$ cung cấp

$$
\begin{aligned}
\mathbb P\Bigl(\bigcap_{n=N}^M A_n^c\Bigr)
&=\prod_{n=N}^M(1-\mathbb P(A_n))\\
&\le \exp\Bigl(-\sum_{n=N}^M\mathbb P(A_n)\Bigr).
\end{aligned}
$$

Vì $$M\to\infty$$ số lượng phần khác nhau, do đó tính liên tục từ trên sẽ đưa đến $$\mathbb P(\bigcap_{n\ge N}A_n^c)=0$$. Việc lấy hợp trên tất cả $$N$$ cho thấy rằng sự kiện mà chỉ có một số lượng hữu hạn của $$A_n$$ xảy ra có xác suất bằng không. Sự bổ sung của nó là $$\limsup_n A_n$$.

</details>

Sự độc lập là vấn đề cho câu nói thứ hai. Trên $$(0,1]$$ với xác suất Lebesgue, để $$A_n=(0,1/n]$$. Sau đó là $$\sum_n\mathbb P(A_n)=\sum_n1/n=\infty$$, nhưng các biến cố được tổ và giảm xuống còn $$\varnothing$$, do đó là $$\mathbb P(\limsup_n A_n)=0$$.

Đối với các biến ngẫu nhiên $$Z_n$$ và $$Z$$ trên cùng một không gian, lemma đầu tiên tạo ra một thử nghiệm hữu ích. Nếu $$\sum_n\mathbb P(\lvert Z_n-Z\rvert>1/j)<\infty$$ cho mỗi số nguyên $$j\ge1$$, thì mỗi sự kiện

$$
\limsup_{n\to\infty}\{\lvert Z_n-Z\rvert>1/j\}
$$

có xác suất bằng không. Ngoài sự hợp của các biến cố có xác suất bằng không, mỗi dung lượng $$1/j$$ chỉ vượt quá một số lần hữu hạn. Do đó $$Z_n\to Z$$ hầu chắc chắn.

## Trung bình mẫu và phân phối số lớn yếu {#the-sample-mean-and-the-weak-law}

Cho $$(X_i)_{i\ge1}$$ là một chuỗi các biến ngẫu nhiên giá trị thực độc lập, phân phối giống nhau (IID). Đối với mỗi $$n\ge1$$, xác định tổng riêng và trung bình mẫu bằng:

$$
S_n=\sum_{i=1}^n X_i,\qquad M_n=\frac{S_n}{n}.
$$

Giả sử đầu tiên là $$\mu=\mathbb E[X_1]$$ và $$\sigma^2=\operatorname{Var}(X_1)<\infty$$, với mômen bậc hai hữu hạn. Bằng tính tuyến tính,

$$
\mathbb E[M_n]=\frac1n\sum_{i=1}^n\mathbb E[X_i]=\mu.
$$

Đặt $$Y_i=X_i-\mu$$. Với các chỉ số $$i,j$$ phân biệt, tính độc lập cho $$\mathbb E[Y_iY_j]=\mathbb E[Y_i]\mathbb E[Y_j]=0$$. Khai triển bình phương, ta được

$$
\begin{aligned}
\mathbb E[(M_n-\mu)^2]
&=\frac{1}{n^2}\mathbb E\left[\left(\sum_{i=1}^nY_i\right)^2\right]\\
&=\frac{1}{n^2}\left(\sum_{i=1}^n\mathbb E[Y_i^2]
+2\sum_{1\le i<j\le n}\mathbb E[Y_iY_j]\right)\\
&=\frac{\sigma^2}{n}.
\end{aligned}
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Luật số lớn yếu)</p>

Đối với một chuỗi IID với $$\mathbb E[\lvert X_1\rvert]<\infty$$, $$M_n\xrightarrow{\mathbb P}\mu$$. Dưới giả định bổ sung $$\mathbb E[X_1^2]<\infty$$, ta cũng có $$M_n\xrightarrow{L^2}\mu$$ và, cho mỗi $$\varepsilon>0$$,

$$
\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)\le\frac{\sigma^2}{n\varepsilon^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong trường hợp mômen hữu hạn, kể từ $$\mathbb E[M_n]=\mu$$, sai số bình phương trung bình được tính toán ở trên là $$\operatorname{Var}(M_n)=\sigma^2/n$$. Nó có xu hướng đến 0, đưa ra $$M_n\xrightarrow{L^2}\mu$$. Đối với mỗi bộ cố định $$\varepsilon>0$$, áp dụng [Bất đẳng thức Chebyshev]({{ '/vi/writing/probability/expectation/#chebyshevs-inequality' | relative_url }}) đến $$M_n$$:

$$
0\le\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)
\le\frac{\operatorname{Var}(M_n)}{\varepsilon^2}
=\frac{\sigma^2}{n\varepsilon^2}
\longrightarrow0.
$$

Đây chính xác là $$M_n\xrightarrow{\mathbb P}\mu$$.

Đối với một điều kiện nông hơn rằng ta không có mômen bậc hai hữu hạn nhưng mômen tuyệt đối bậc nhất hữu hạn, sự chứng minh là tự nhiên hơn và ta sẽ xem lại chứng minh này trong các nghiên cứu của martingale.

<!-- Trong trường hợp phức tạp hơn là ta không có giây phút thứ hai hữu hạn nhưng thời điểm tuyệt đối đầu tiên hữu hạn, cho $$K>0$$, đặt $$X_i^{(K)}=X_i\mathbf 1_{\{\lvert X_i\rvert\le K\}}$$, $$R_i^{(K)}=X_i-X_i^{(K)}$$ và $$\mu_K=\mathbb E[X_1^{(K)}]$$. Viết $$M_n^{(K)}$$ và $$\overline R_n^{(K)}$$ cho các trung bình của hai chuỗi. Nếu $$r_K=\mathbb E[\lvert R_1^{(K)}\rvert]$$, thì

$$
\lvert\mu-\mu_K\rvert\le r_K,\qquad
\mathbb E[\lvert\overline R_n^{(K)}\rvert]\le r_K.
$$

Sự khả tích mang lại $$r_K\to0$$ như là $$K\to\infty$$ bằng cách hội tụ bị chặn trội. Đặt $$\varepsilon>0$$ và chọn bất kỳ $$K$$ đủ lớn với $$r_K\le\varepsilon/3$$. Sự bất đẳng thức tam giác, tiếp theo là bất đẳng thức Markov cho phần còn lại, cho

$$
\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)
\le \mathbb P(\lvert M_n^{(K)}-\mu_K\rvert>\varepsilon/3)
+\frac{3r_K}{\varepsilon}.
$$

Đối với mỗi số cố định $$K$$, các biến cắt ngắn vẫn là IID và bị giới hạn. Theo trường hợp mômen hữu hạn, xác suất đầu tiên có xu hướng là không. Do đó, giới hạn trên là $$n\to\infty$$ là tối đa $$3r_K/\varepsilon$$ cho mỗi $$K$$ đủ lớn. Việc gửi $$K\to\infty$$ chứng minh phân phối yếu. -->

</details>

## Phân phối số lớn mạnh {#the-strong-law}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Luật số lớn mạnh với mômen bậc hai hữu hạn)</p>

Nếu $$X_i$$ là IID và $$\mathbb E[X_1^2]<\infty$$, thì

$$
\mathbb P\left(\left\{\omega:\lim_{n\to\infty}M_n(\omega)=\mu\right\}\right)=1.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$\varepsilon>0$$, bất đẳng thức Chebyshev cho

$$
\sum_{k=1}^{\infty}\mathbb P(\lvert M_{k^2}-\mu\rvert>\varepsilon)
\le \frac{\sigma^2}{\varepsilon^2}\sum_{k=1}^{\infty}\frac{1}{k^2}
<\infty.
$$

Với mỗi số nguyên $$j\ge1$$, bổ đề Borel–Cantelli thứ nhất cho

$$
\mathbb P\left(\limsup_{k\to\infty}\{\lvert M_{k^2}-\mu\rvert>1/j\}\right)=0.
$$

Ngoài hợp đếm được của các biến cố có xác suất bằng không này, mỗi ngưỡng $$1/j$$ chỉ bị vượt qua hữu hạn lần. Với $$\varepsilon>0$$ bất kỳ, chọn $$j$$ sao cho $$1/j<\varepsilon$$. Từ một chỉ số trở đi, mọi sai số đều nhỏ hơn $$\varepsilon$$, do đó $$M_{k^2}\to\mu$$ hầu chắc chắn. Khi $$\sigma^2>0$$, các cận Chebyshev tại những chỉ số liên tiếp tạo thành một bội của chuỗi phân kỳ $$\sum_n1/n$$. Chọn dãy chỉ số chính phương cho chuỗi hội tụ $$\sum_k1/k^2$$.

<!-- Giả sử $$X_1\ge0$$ hầu chắc chắn. Vì chuỗi đếm được, tất cả $$X_i\ge0$$ cùng một lúc trên một sự kiện xác suất một. Trong trường hợp đó, tổng phần nào không giảm. Đối với $$k=\lfloor\sqrt n\rfloor$$, ta có $$k^2\le n<(k+1)^2$$, vì vậy

$$
S_{k^2}\le S_n\le S_{(k+1)^2}.
$$

Không âm tính và giới hạn trên các tên gọi cho

$$
\frac{k^2}{(k+1)^2}\,M_{k^2}
=\frac{S_{k^2}}{(k+1)^2}
\le M_n
\le\frac{S_{(k+1)^2}}{k^2}
=\frac{(k+1)^2}{k^2}\,M_{(k+1)^2}.
$$

Cả hai yếu tố nhân số trung bình chỉ số vuông có xu hướng là $$1$$. Trong trường hợp các phương tiện chỉ số vuông hội tụ, cả hai biểu hiện bên ngoài đều có xu hướng là $$\mu$$. Các định lý squeeze đưa ra $$M_n\to\mu$$.

Hãy viết $$X_i=X_i^+-X_i^-$$ bằng $$X_i^+=\max\{X_i,0\}$$ và $$X_i^-=\max\{-X_i,0\}$$. Mỗi một trong hai chuỗi là IID, không âm, và có một mômen thứ hai hữu hạn vì $$0\le X_i^\pm\le\lvert X_i\rvert$$. Sử dụng kết quả hội tụ cho các quan sát không âm tính cho mỗi chuỗi. Ở giao của hai sự kiện có khả năng là một,

$$
M_n=\frac1n\sum_{i=1}^n X_i^+-\frac1n\sum_{i=1}^n X_i^-
\longrightarrow \mathbb E[X_1^+]-\mathbb E[X_1^-]=\mu.
$$ -->

</details>

<!-- <div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Luật mạnh mẽ về số lượng lớn cho các quan sát IID khả tích)</p>

Nếu $$X_i$$ là IID và $$\mathbb E[\lvert X_1\rvert]<\infty$$, thì $$M_n\xrightarrow{\mathrm{a.s.}}\mathbb E[X_1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$k\ge1$$, đặt $$N_k=2^k$$, $$Y_{i,k}=X_i\mathbf 1_{\{\lvert X_i\rvert\le N_k\}}$$ và $$\mu_k=\mathbb E[Y_{1,k}]$$. Sự hội tụ bị chặn trội mang lại $$\mu_k\to\mu$$. Đối với bất kỳ $$x\ge0$$, $$\sum_{k\ge1}N_k\mathbf 1_{\{x>N_k\}}\le2x$$, bằng cách cộng các quyền của hai bên dưới $$x$$. Với sự hợp và định lý của Tonelli, điều này sẽ cho

$$
\begin{aligned}
\sum_{k\ge1}\mathbb P\left(\max_{1\le i\le N_k}\lvert X_i\rvert>N_k\right)
&\le\sum_{k\ge1}N_k\,\mathbb P(\lvert X_1\rvert>N_k)\\
&\le2\,\mathbb E[\lvert X_1\rvert]<\infty.
\end{aligned}
$$

Lêmma Borel – Cantelli đầu tiên đảm bảo rằng, hầu chắc chắn, $$Y_{i,k}=X_i$$ cho mỗi $$i\le N_k$$ một khi $$k$$ là đủ lớn.

Hãy viết $$T_{j,k}=\sum_{i=1}^{j}(Y_{i,k}-\mu_k)$$. Đối với $$t>0$$ để $$E_j$$ là sự kiện mà $$\lvert T_{j,k}\rvert\ge t$$ lần đầu tiên tại $$j$$. Những sự kiện không liên quan. Vì $$E_j$$ và $$T_{j,k}$$ chỉ phụ thuộc vào các quan sát đầu tiên $$j$$ và số lượng trung tâm còn lại có trung bình bằng không và độc lập với chúng, mở rộng vuông cho

$$
\mathbb E[T_{N_k,k}^2\mathbf 1_{E_j}]
\ge\mathbb E[T_{j,k}^2\mathbf 1_{E_j}]
\ge t^2\mathbb P(E_j).
$$

Kết hợp trên $$j$$ cho thấy sự bất đẳng thức tối đa của Kolmogorov trong thiết lập này. Với $$t=\varepsilon N_k$$ và $$\mathbb E[T_{N_k,k}^2]=N_k\operatorname{Var}(Y_{1,k})$$, nó có thể

$$
\mathbb P\left(\max_{1\le j\le N_k}\lvert T_{j,k}\rvert\ge\varepsilon N_k\right)
\le \frac{\mathbb E[X_1^2\mathbf 1_{\{\lvert X_1\rvert\le N_k\}}]}{\varepsilon^2N_k}.
$$

Đối với $$x>0$$, chuỗi hình học cho ra $$\sum_{k\ge1}N_k^{-1}\mathbf 1_{\{x\le N_k\}}\le2/x$$. Bội nhân bằng $$x^2$$ và sử dụng định lý của Tonelli cho thấy rằng tổng số giới hạn xác suất tối đa ở trên là tối đa $$2\,\mathbb E[\lvert X_1\rvert]/\varepsilon^2$$. Sử dụng biểu tượng Borel – Cantelli đầu tiên cho mỗi $$\varepsilon=1/j$$. Trong một sự kiện có khả năng là 1,

$$
\frac{1}{N_k}\max_{1\le j\le N_k}\lvert T_{j,k}\rvert\longrightarrow0.
$$

Đối với mỗi $$n$$ đủ lớn chọn $$k$$ để $$N_k/2<n\le N_k$$. Về giao điểm của các biến cố xác suất-một để cuối cùng đồng ý với các quan sát cắt giảm và hội tụ của tổng tối đa chuẩn hóa,

$$
\lvert M_n-\mu\rvert
\le \frac{1}{n}\lvert T_{n,k}\rvert+\lvert\mu_k-\mu\rvert
\le\frac{2}{N_k}\max_{1\le j\le N_k}\lvert T_{j,k}\rvert+\lvert\mu_k-\mu\rvert.
$$

Cả hai số hạng đều có xu hướng đi 0 như $$n\to\infty$$ vì $$k\to\infty$$.

</details> -->

## Ứng dụng {#applications}

### Tần suất tương đối và xác suất thực nghiệm {#relative-frequency-and-empirical-probability}

Đặt một bộ Borel $$B\subseteq\mathbb R$$ và viết $$p=\mathbb P(X_1\in B)$$. Các biến $$I_i=\mathbf 1_{\{X_i\in B\}}$$ là IID Bernoulli với trung bình $$p$$ và biến thể $$p(1-p)$$. Trung bình mẫu của chúng là phần quan sát được về các giá trị trong $$B$$:

$$
\widehat p_n(B)=\frac1n\sum_{i=1}^n I_i.
$$

Do đó, $$\mathbb E[\widehat p_n(B)]=p$$, $$\operatorname{Var}(\widehat p_n(B))=p(1-p)/n$$ và $$\widehat p_n(B)\to p$$ hầu chắc chắn. Ví dụ, với quan sát $$B=\{1\}$$ và Bernoulli, đây là sự hội tụ của tần suất tương đối của thành công.

### Hàm phân phối tích lũy thực nghiệm {#empirical-cumulative-distribution-function}

Đối với mỗi $$x\in\mathbb R$$, lấy $$B=(-\infty,x]$$. Vậy thì

$$
F_n(x)=\frac1n\sum_{i=1}^n\mathbf 1_{\{X_i\le x\}},
\qquad
F(x)=\mathbb P(X_1\le x).
$$

Đối với mỗi cố định $$x$$, phân phối mạnh mẽ cho các chỉ số đưa ra $$F_n(x)\to F(x)$$ hầu chắc chắn. Để đạt được sự hội tụ đồng thời tại tất cả $$x$$, hãy lấy giao điểm có tính của các biến cố xác suất-một cho tất cả ngưỡng hợp lý và tất cả các điểm không liên tục của $$F$$. Ở giao này, nếu $$x$$ là một điểm liên tục, chọn số hợp lý $$a<x<b$$. Monotonicity đưa ra $$F_n(a)\le F_n(x)\le F_n(b)$$. Đầu tiên để $$n\to\infty$$ trong ranh giới dưới và trên, sau đó để $$a\uparrow x$$ và $$b\downarrow x$$. Cả hai biên đều có xu hướng đến $$F(x)$$. Ở các sự gián đoạn, sự hội tụ đã được giữ trên sự kiện được chọn.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
