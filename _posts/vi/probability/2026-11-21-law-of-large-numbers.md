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

<!-- Luật số lớn mô tả cách trung bình mẫu tiến về kỳ vọng khi số quan sát tăng. Luật yếu cho biết xác suất sai lệch quá một ngưỡng cố định tiến về không. Luật mạnh cho biết trung bình mẫu hội tụ trên một biến cố có xác suất bằng một. Để chứng minh luật mạnh, ta xét các biến cố sai lệch và dùng bổ đề Borel–Cantelli để xác định khi nào chúng chỉ xảy ra hữu hạn lần. -->

Trong bài này, $$(\Omega,\mathcal F,\mathbb P)$$ là không gian xác suất (probability space) và $$\mathbf 1_A$$ là hàm chỉ thị (indicator function) của biến cố $$A\in\mathcal F$$. Các dạng hội tụ được trình bày trong bài [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/' | relative_url }}).

## Giới hạn của dãy biến cố (event) {#limits-of-sequences-of-events}

### Dãy tăng và dãy giảm {#increasing-and-decreasing-sequences}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dãy biến cố đơn điệu)</p>

Dãy biến cố $$(A_n)_{n\ge1}$$ gọi là **tăng** nếu mỗi biến cố chứa biến cố đứng trước nó. Giới hạn của dãy tăng là hợp của các biến cố. Dãy gọi là **giảm** nếu mỗi biến cố nằm trong biến cố đứng trước nó. Giới hạn của dãy giảm là giao của các biến cố. Cụ thể,

$$
\begin{aligned}
A_n\uparrow A &\iff A_n\subseteq A_{n+1}\ \text{với mọi }n\ge1,\qquad A=\bigcup_{n\ge1}A_n,\\
A_n\downarrow A &\iff A_{n+1}\subseteq A_n\ \text{với mọi }n\ge1,\qquad A=\bigcap_{n\ge1}A_n.
\end{aligned}
$$

</div>

Nếu $$A_n\uparrow A$$, mỗi $$\omega\in A$$ thuộc một tập $$A_m$$ nào đó và thuộc mọi $$A_n$$ với $$n\ge m$$. Mỗi $$\omega\notin A$$ nằm ngoài tất cả các tập $$A_n$$. Nếu $$A_n\downarrow A$$, mỗi $$\omega\in A$$ thuộc mọi $$A_n$$. Với $$\omega\notin A$$, tồn tại $$m$$ sao cho $$\omega\notin A_m$$, nên $$\omega$$ cũng nằm ngoài mọi $$A_n$$ với $$n\ge m$$. Vì vậy, với mỗi $$\omega\in\Omega$$, dãy chỉ thị $$\mathbf 1_{A_n}(\omega)$$ tăng hoặc giảm về $$\mathbf 1_A(\omega)$$.

Chẳng hạn, trên $$[0,1]$$, dãy $$[0,1-1/n]$$ tăng đến $$[0,1)$$, còn dãy $$[0,1/n]$$ giảm đến $$\{0\}$$. Với xác suất Lebesgue, xác suất của hai dãy lần lượt tiến đến $$1$$ và $$0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính liên tục của xác suất)</p>

Nếu $$A_n\uparrow A$$ thì $$\mathbb P(A_n)\uparrow\mathbb P(A)$$. Nếu $$A_n\downarrow A$$ thì $$\mathbb P(A_n)\downarrow\mathbb P(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với dãy tăng, đặt $$C_1=A_1$$ và $$C_j=A_j\setminus A_{j-1}$$ với $$j\ge2$$. Các tập $$C_j$$ đôi một rời nhau, $$A_n=\bigcup_{j=1}^n C_j$$ và $$A=\bigcup_{j\ge1}C_j$$. Theo tính cộng đếm được (countable additivity),

$$
\mathbb P(A)=\sum_{j=1}^{\infty}\mathbb P(C_j)
=\lim_{n\to\infty}\sum_{j=1}^n\mathbb P(C_j)
=\lim_{n\to\infty}\mathbb P(A_n).
$$

Với dãy giảm, ta có $$A_n^c\uparrow A^c$$. Áp dụng tính liên tục từ dưới (continuity from below) cho dãy phần bù, ta được $$\mathbb P(A_n^c)\uparrow\mathbb P(A^c)$$. Do $$\mathbb P(A_n)=1-\mathbb P(A_n^c)$$, suy ra $$\mathbb P(A_n)\downarrow\mathbb P(A)$$.

</details>

### Hợp và giao tích lũy {#cumulative-unions-and-intersections}

Cho dãy biến cố $$(A_n)_{n\ge1}$$ bất kỳ. Với mỗi $$N\ge1$$, đặt $$C_N$$ là hợp và $$D_N$$ là giao của $$N$$ biến cố đầu tiên.

$$
C_N=\bigcup_{n=1}^N A_n,\qquad D_N=\bigcap_{n=1}^N A_n.
$$

Ta có $$C_{N+1}=C_N\cup A_{N+1}$$ và $$D_{N+1}=D_N\cap A_{N+1}$$, nên $$C_N$$ tăng và $$D_N$$ giảm. Một điểm thuộc $$\bigcup_{N\ge1}C_N$$ khi nó thuộc ít nhất một biến cố $$A_n$$. Một điểm thuộc $$\bigcap_{N\ge1}D_N$$ khi nó thuộc mọi biến cố $$A_n$$. Áp dụng tính liên tục của xác suất, ta được

$$
\begin{aligned}
C_N\uparrow \bigcup_{n\ge1}A_n
&\qquad\Longrightarrow\qquad \lim_{N\to\infty}\mathbb P(C_N)=\mathbb P\Bigl(\bigcup_{n\ge1}A_n\Bigr),\\
D_N\downarrow \bigcap_{n\ge1}A_n
&\qquad\Longrightarrow\qquad \lim_{N\to\infty}\mathbb P(D_N)=\mathbb P\Bigl(\bigcap_{n\ge1}A_n\Bigr).
\end{aligned}
$$

### Hợp đuôi (tail union), giao đuôi (tail intersection) và giới hạn biến cố {#tail-unions-tail-intersections-and-event-limits}

Với cùng dãy $$(A_n)_{n\ge1}$$, xét hợp và giao của các biến cố từ chỉ số $$N$$ trở đi.

$$
U_N=\bigcup_{n\ge N}A_n,\qquad V_N=\bigcap_{n\ge N}A_n.
$$

Vì $$U_N=A_N\cup U_{N+1}$$ và $$V_N=A_N\cap V_{N+1}$$, ta có $$U_{N+1}\subseteq U_N$$ và $$V_N\subseteq V_{N+1}$$. Giới hạn của dãy hợp đuôi là giới hạn trên (limit superior) của $$(A_n)$$. Giới hạn của dãy giao đuôi là giới hạn dưới (limit inferior).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Giới hạn trên, giới hạn dưới và hội tụ của dãy biến cố)</p>

Giới hạn trên và giới hạn dưới của dãy biến cố $$(A_n)$$ được định nghĩa bởi

$$
\begin{aligned}
\limsup_{n\to\infty}A_n
&=\bigcap_{N=1}^{\infty}\bigcup_{n\ge N}A_n,\\
\liminf_{n\to\infty}A_n
&=\bigcup_{N=1}^{\infty}\bigcap_{n\ge N}A_n.
\end{aligned}
$$

Ta viết $$A_n\to A$$ khi $$\liminf_n A_n=\limsup_n A_n=A$$.

</div>

- $$\omega\in\limsup_n A_n$$ tương đương với $$\forall N\ge1,\ \exists n\ge N\colon\omega\in A_n$$. Nói cách khác, $$\omega$$ thuộc vô hạn biến cố $$A_n$$.
- $$\omega\in\liminf_n A_n$$ tương đương với $$\exists N\ge1,\ \forall n\ge N\colon\omega\in A_n$$. Nói cách khác, từ một chỉ số trở đi, $$\omega$$ thuộc mọi biến cố $$A_n$$.

Hai điều kiện trên cho thấy $$\liminf_n A_n\subseteq\limsup_n A_n$$. Tại mỗi $$\omega$$, giới hạn dưới và giới hạn trên của dãy chỉ thị $$\mathbf 1_{A_n}(\omega)$$ lần lượt là $$\mathbf 1_{\liminf_n A_n}(\omega)$$ và $$\mathbf 1_{\limsup_n A_n}(\omega)$$. Do đó, $$A_n\to A$$ khi và chỉ khi $$\mathbf 1_{A_n}(\omega)\to\mathbf 1_A(\omega)$$ với mọi $$\omega\in\Omega$$.

Ví dụ, trên $$[0,1]$$, dãy $$A_n=(0,1/n)$$ giảm đến $$\varnothing$$. Nếu $$B_n$$ luân phiên nhận hai tập $$[0,1/2]$$ và $$(1/2,1]$$ thì $$\liminf_n B_n=\varnothing$$ và $$\limsup_n B_n=[0,1]$$.

Áp dụng tính liên tục của xác suất cho dãy giảm $$U_N$$ và dãy tăng $$V_N$$, ta được

$$
\mathbb P(\limsup_n A_n)=\lim_{N\to\infty}\mathbb P(U_N),
\qquad
\mathbb P(\liminf_n A_n)=\lim_{N\to\infty}\mathbb P(V_N).
$$

Do $$V_N\subseteq A_N\subseteq U_N$$ với mọi $$N$$, suy ra

$$
\mathbb P(\liminf_n A_n)
\le\liminf_n\mathbb P(A_n)
\le\limsup_n\mathbb P(A_n)
\le\mathbb P(\limsup_n A_n).
$$

Khi $$A_n\to A$$, hai đầu của chuỗi bất đẳng thức đều bằng $$\mathbb P(A)$$, nên $$\mathbb P(A_n)\to\mathbb P(A)$$. Chiều ngược lại có thể sai. Với dãy luân phiên $$B_n$$ ở trên, xác suất Lebesgue luôn bằng $$1/2$$, trong khi dãy biến cố không hội tụ.

### Hợp và giao của các dãy hội tụ {#unions-and-intersections-of-convergent-sequences}

Nếu $$A_n\to A$$ và $$B_n\to B$$, thì $$A_n\cup B_n\to A\cup B$$ và $$A_n\cap B_n\to A\cap B$$. Thật vậy, với mỗi $$\omega$$, tồn tại hai chỉ số mà từ đó các chỉ thị của $$A_n$$ và $$B_n$$ lần lượt bằng chỉ thị của $$A$$ và $$B$$ tại $$\omega$$. Từ chỉ số lớn hơn trở đi, cả hai đẳng thức đều đúng, nên chỉ thị của hợp và của giao cũng ổn định. Lập luận này áp dụng cho mọi họ hữu hạn các dãy hội tụ.

Với họ đếm được, các chỉ số ổn định (stability index) có thể lớn tùy ý. Chẳng hạn, đặt $$A_{j,n}=\Omega$$ khi $$j=n$$ và $$A_{j,n}=\varnothing$$ khi $$j\ne n$$. Với mỗi $$j$$ cố định, $$A_{j,n}\to\varnothing$$ khi $$n\to\infty$$. Tuy nhiên, $$\bigcup_{j\ge1}A_{j,n}=\Omega$$ với mọi $$n$$. Lấy phần bù cho ta phản ví dụ tương ứng đối với giao đếm được.

## Các bổ đề Borel–Cantelli (Borel–Cantelli lemma) {#the-borelcantelli-lemmas}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Bổ đề</span> (Borel–Cantelli thứ nhất)</p>

Nếu $$\sum_{n=1}^{\infty}\mathbb P(A_n)<\infty$$ thì $$\mathbb P(\limsup_n A_n)=0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi $$N$$, tính dưới cộng đếm được (countable subadditivity) cho $$\mathbb P(U_N)\le\sum_{n\ge N}\mathbb P(A_n)$$. Vì chuỗi xác suất hội tụ, tổng đuôi tiến về $$0$$. Theo tính liên tục từ trên (continuity from above), $$\mathbb P(\limsup_n A_n)=\lim_N\mathbb P(U_N)=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Bổ đề</span> (Borel–Cantelli thứ hai)</p>

Nếu các biến cố $$(A_n)_{n\ge1}$$ độc lập và $$\sum_{n=1}^{\infty}\mathbb P(A_n)=\infty$$ thì $$\mathbb P(\limsup_n A_n)=1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$N$$. Các biến cố phần bù $$A_n^c$$ cũng độc lập. Với mỗi $$M\ge N$$, sử dụng tính độc lập (independence) và bất đẳng thức $$1-t\le e^{-t}$$ với $$t\in[0,1]$$, ta được

$$
\begin{aligned}
\mathbb P\Bigl(\bigcap_{n=N}^M A_n^c\Bigr)
&=\prod_{n=N}^M(1-\mathbb P(A_n))\\
&\le \exp\Bigl(-\sum_{n=N}^M\mathbb P(A_n)\Bigr).
\end{aligned}
$$

Khi $$M\to\infty$$, tổng $$\sum_{n=N}^M\mathbb P(A_n)$$ tiến ra vô hạn. Vế phải tiến về $$0$$, nên tính liên tục từ trên cho $$\mathbb P(\bigcap_{n\ge N}A_n^c)=0$$. Hợp theo mọi $$N\ge1$$ là biến cố chỉ có hữu hạn $$A_n$$ xảy ra và cũng có xác suất bằng $$0$$. Phần bù của biến cố này là $$\limsup_n A_n$$, vì vậy $$\mathbb P(\limsup_n A_n)=1$$.

</details>

Giả thiết độc lập trong bổ đề thứ hai có vai trò thiết yếu. Trên $$(0,1]$$ với xác suất Lebesgue, lấy $$A_n=(0,1/n]$$. Ta có $$\sum_n\mathbb P(A_n)=\sum_n1/n=\infty$$, nhưng $$A_n\downarrow\varnothing$$, nên $$\mathbb P(\limsup_n A_n)=0$$.

Bổ đề thứ nhất cho một tiêu chuẩn hội tụ a.s. Cho $$Z_n$$ và $$Z$$ là các biến ngẫu nhiên (random variable) trên cùng một không gian xác suất. Nếu $$\sum_n\mathbb P(\lvert Z_n-Z\rvert>1/j)<\infty$$ với mọi số nguyên $$j\ge1$$ thì mỗi biến cố

$$
\limsup_{n\to\infty}\{\lvert Z_n-Z\rvert>1/j\}
$$

có xác suất bằng $$0$$. Ngoài hợp đếm được của các biến cố này, với mỗi $$j$$, sai số chỉ vượt quá $$1/j$$ hữu hạn lần. Vì có thể chọn $$1/j$$ nhỏ tùy ý, suy ra $$Z_n\xrightarrow{\mathrm{a.s.}}Z$$.

## Trung bình mẫu (sample mean) và luật số lớn yếu (weak law of large numbers) {#the-sample-mean-and-the-weak-law}

Cho $$(X_i)_{i\ge1}$$ là dãy biến ngẫu nhiên thực độc lập và cùng phân phối (independent and identically distributed, IID). Với mỗi $$n\ge1$$, đặt $$S_n$$ là tổng riêng (partial sum) và $$M_n$$ là trung bình mẫu.

$$
S_n=\sum_{i=1}^n X_i,\qquad M_n=\frac{S_n}{n}.
$$

Khi $$X_1$$ khả tích, đặt $$\mu=\mathbb E[X_1]$$. Theo tính tuyến tính của kỳ vọng (expectation),

$$
\mathbb E[M_n]=\frac1n\sum_{i=1}^n\mathbb E[X_i]=\mu.
$$

Giả sử thêm $$\mathbb E[X_1^2]<\infty$$ và đặt $$\sigma^2=\operatorname{Var}(X_1)$$. Với $$Y_i=X_i-\mu$$, ta có $$\mathbb E[Y_i]=0$$ và $$\mathbb E[Y_i^2]=\sigma^2$$. Khi $$i\ne j$$, tính độc lập cho $$\mathbb E[Y_iY_j]=\mathbb E[Y_i]\mathbb E[Y_j]=0$$. Khai triển bình phương, ta được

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

Nếu $$(X_i)_{i\ge1}$$ là dãy IID và $$\mathbb E[\lvert X_1\rvert]<\infty$$ thì $$M_n\xrightarrow{\mathbb P}\mu$$. Nếu thêm $$\mathbb E[X_1^2]<\infty$$, ta còn có $$M_n\xrightarrow{L^2}\mu$$ và với mọi $$\varepsilon>0$$,

$$
\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)\le\frac{\sigma^2}{n\varepsilon^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Trường hợp moment bậc hai hữu hạn**

Vì $$\mathbb E[M_n]=\mu$$, phép tính trên cho $$\operatorname{Var}(M_n)=\mathbb E[(M_n-\mu)^2]=\sigma^2/n$$. Đại lượng này tiến về $$0$$, nên $$M_n\xrightarrow{L^2}\mu$$. Với mỗi $$\varepsilon>0$$, áp dụng [bất đẳng thức Chebyshev]({{ '/vi/writing/probability/expectation/#chebyshevs-inequality' | relative_url }}) cho $$M_n$$, ta được

$$
0\le\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)
\le\frac{\operatorname{Var}(M_n)}{\varepsilon^2}
=\frac{\sigma^2}{n\varepsilon^2}
\longrightarrow0.
$$

Do đó, $$M_n\xrightarrow{\mathbb P}\mu$$.

**Trường hợp chỉ giả sử khả tích**

Với $$K>0$$, tách $$X_i$$ thành phần được giữ lại $$X_i^{(K)}=X_i\mathbf 1_{\{\lvert X_i\rvert\le K\}}$$ và phần dư $$R_i^{(K)}=X_i-X_i^{(K)}$$. Gọi $$M_n^{(K)}$$ và $$\overline R_n^{(K)}$$ là hai trung bình mẫu tương ứng. Đặt $$\mu_K=\mathbb E[X_1^{(K)}]$$ và $$r_K=\mathbb E[\lvert R_1^{(K)}\rvert]$$. Khi đó,

$$
\lvert\mu-\mu_K\rvert\le r_K,\qquad
\mathbb E[\lvert\overline R_n^{(K)}\rvert]\le r_K.
$$

Do $$\lvert R_1^{(K)}\rvert=\lvert X_1\rvert\mathbf 1_{\{\lvert X_1\rvert>K\}}$$ bị chặn bởi biến khả tích $$\lvert X_1\rvert$$ và tiến về $$0$$, định lý hội tụ bị chặn trội (dominated convergence theorem) cho $$r_K\to0$$ khi $$K\to\infty$$. Với $$\varepsilon>0$$, chọn $$K$$ đủ lớn sao cho $$r_K\le\varepsilon/3$$. Ta có

$$
\lvert M_n-\mu\rvert
\le \lvert M_n^{(K)}-\mu_K\rvert
+\lvert\overline R_n^{(K)}\rvert
+\lvert\mu_K-\mu\rvert.
$$

Số hạng cuối không vượt quá $$\varepsilon/3$$. Nếu $$\lvert M_n-\mu\rvert>\varepsilon$$ thì ít nhất một trong hai số hạng đầu vượt quá $$\varepsilon/3$$. Áp dụng bất đẳng thức Markov (Markov's inequality) cho số hạng thứ hai, ta được

$$
\mathbb P(\lvert M_n-\mu\rvert>\varepsilon)
\le \mathbb P(\lvert M_n^{(K)}-\mu_K\rvert>\varepsilon/3)
+\frac{3r_K}{\varepsilon}.
$$

Với mỗi $$K$$ cố định, dãy $$(X_i^{(K)})$$ là IID và bị chặn, nên xác suất thứ nhất ở vế phải tiến về $$0$$ theo trường hợp moment bậc hai hữu hạn. Do đó, khi $$n\to\infty$$, giới hạn trên của xác suất ở vế trái không vượt quá $$3r_K/\varepsilon$$. Cho $$K\to\infty$$, ta được $$M_n\xrightarrow{\mathbb P}\mu$$.

</details>

## Luật số lớn mạnh (strong law of large numbers) {#the-strong-law}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Luật số lớn mạnh với moment bậc hai hữu hạn)</p>

Nếu $$(X_i)_{i\ge1}$$ là dãy IID và $$\mathbb E[X_1^2]<\infty$$ thì $$M_n\xrightarrow{\mathrm{a.s.}}\mu$$, nghĩa là

$$
\mathbb P\left(\left\{\omega:\lim_{n\to\infty}M_n(\omega)=\mu\right\}\right)=1.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Hội tụ trên dãy con chính phương**

Nếu dùng mọi chỉ số $$n$$, cận Chebyshev tỉ lệ với $$1/n$$ và không cho một chuỗi hội tụ khi $$\sigma^2>0$$. Trên dãy con $$n=k^2$$, với mỗi $$\varepsilon>0$$, ta có

$$
\sum_{k=1}^{\infty}\mathbb P(\lvert M_{k^2}-\mu\rvert>\varepsilon)
\le \frac{\sigma^2}{\varepsilon^2}\sum_{k=1}^{\infty}\frac{1}{k^2}
<\infty.
$$

Áp dụng bổ đề Borel–Cantelli thứ nhất với $$\varepsilon=1/j$$ cho từng số nguyên $$j\ge1$$, ta được

$$
\mathbb P\left(\limsup_{k\to\infty}\{\lvert M_{k^2}-\mu\rvert>1/j\}\right)=0.
$$

Ngoài hợp đếm được của các biến cố xác suất $$0$$ này, với mỗi $$j$$, chỉ có hữu hạn $$k$$ thỏa mãn $$\lvert M_{k^2}-\mu\rvert>1/j$$. Cho $$\varepsilon>0$$, chọn $$j$$ sao cho $$1/j<\varepsilon$$. Khi đó $$\lvert M_{k^2}-\mu\rvert<\varepsilon$$ với mọi $$k$$ đủ lớn, nên $$M_{k^2}\xrightarrow{\mathrm{a.s.}}\mu$$.

**Mở rộng ra toàn dãy khi các biến không âm**

Giả sử $$X_1\ge0$$ a.s. Vì các biến cùng phân phối và có đếm được chỉ số, trên một biến cố xác suất $$1$$, mọi $$X_i$$ đều không âm. Trên biến cố này, dãy tổng riêng $$(S_n)$$ tăng. Với $$k=\lfloor\sqrt n\rfloor$$, ta có $$k^2\le n<(k+1)^2$$, nên

$$
S_{k^2}\le S_n\le S_{(k+1)^2}.
$$

Vì các tổng riêng đều không âm, có thể dùng hai cận của $$n$$ cho mẫu số để chặn $$M_n=S_n/n$$.

$$
\frac{k^2}{(k+1)^2}\,M_{k^2}
=\frac{S_{k^2}}{(k+1)^2}
\le M_n
\le\frac{S_{(k+1)^2}}{k^2}
=\frac{(k+1)^2}{k^2}\,M_{(k+1)^2}.
$$

Khi $$n\to\infty$$ thì $$k\to\infty$$ và hai hệ số nhân tiến về $$1$$. Trên biến cố mà dãy con $$M_{k^2}$$ hội tụ về $$\mu$$, cả hai vế ngoài đều tiến về $$\mu$$. Theo định lý kẹp, $$M_n\to\mu$$.

**Trường hợp các biến có thể nhận giá trị âm**

Viết $$X_i=X_i^+-X_i^-$$, với $$X_i^+=\max\{X_i,0\}$$ và $$X_i^-=\max\{-X_i,0\}$$. Mỗi dãy $$(X_i^+)$$ và $$(X_i^-)$$ đều IID, không âm và có moment bậc hai hữu hạn vì $$0\le X_i^\pm\le\lvert X_i\rvert$$. Áp dụng kết quả vừa chứng minh cho từng dãy. Trên giao của hai biến cố xác suất $$1$$ tương ứng,

$$
M_n=\frac1n\sum_{i=1}^n X_i^+-\frac1n\sum_{i=1}^n X_i^-
\longrightarrow \mathbb E[X_1^+]-\mathbb E[X_1^-]=\mu.
$$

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

### Tần suất tương đối (relative frequency) và xác suất thực nghiệm (empirical probability) {#relative-frequency-and-empirical-probability}

Cố định tập Borel (Borel set) $$B\subseteq\mathbb R$$ và đặt $$p=\mathbb P(X_1\in B)$$. Các chỉ thị $$I_i=\mathbf 1_{\{X_i\in B\}}$$ độc lập và cùng có phân phối Bernoulli với kỳ vọng $$p$$ và phương sai (variance) $$p(1-p)$$. Trung bình mẫu của chúng là tỷ lệ quan sát rơi vào $$B$$.

$$
\widehat p_n(B)=\frac1n\sum_{i=1}^n I_i.
$$

Ta có $$\mathbb E[\widehat p_n(B)]=p$$ và $$\operatorname{Var}(\widehat p_n(B))=p(1-p)/n$$. Vì các chỉ thị bị chặn, luật số lớn mạnh cho $$\widehat p_n(B)\xrightarrow{\mathrm{a.s.}}p$$. Chẳng hạn, với các phép thử Bernoulli (Bernoulli trial) và $$B=\{1\}$$, tỷ lệ thành công trong mẫu hội tụ a.s. về xác suất thành công của một phép thử.

### Hàm phân phối tích lũy thực nghiệm (empirical cumulative distribution function) {#empirical-cumulative-distribution-function}

Với mỗi $$x\in\mathbb R$$, lấy $$B=(-\infty,x]$$. Khi đó, hàm phân phối thực nghiệm $$F_n$$ và hàm phân phối $$F$$ của $$X_1$$ được viết

$$
F_n(x)=\frac1n\sum_{i=1}^n\mathbf 1_{\{X_i\le x\}},
\qquad
F(x)=\mathbb P(X_1\le x).
$$

Với từng $$x$$ cố định, luật số lớn mạnh áp dụng cho các chỉ thị cho $$F_n(x)\xrightarrow{\mathrm{a.s.}}F(x)$$. Để có hội tụ đồng thời (joint convergence) tại mọi $$x$$, lấy giao của các biến cố xác suất $$1$$ tương ứng với các điểm hữu tỉ và các điểm gián đoạn của $$F$$. Giao này vẫn có xác suất $$1$$ vì một hàm phân phối có nhiều nhất đếm được điểm gián đoạn.

Trên biến cố đó, với mỗi điểm liên tục $$x$$ của $$F$$, chọn hai số hữu tỉ $$a<x<b$$. Tính đơn điệu (monotonicity) của $$F_n$$ cho $$F_n(a)\le F_n(x)\le F_n(b)$$. Cho $$n\to\infty$$, ta chặn giới hạn dưới và giới hạn trên của $$F_n(x)$$ giữa $$F(a)$$ và $$F(b)$$. Cho tiếp $$a\uparrow x$$ và $$b\downarrow x$$, cả hai cận tiến về $$F(x)$$. Tại các điểm gián đoạn, hội tụ đã được bảo đảm theo cách chọn biến cố.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
