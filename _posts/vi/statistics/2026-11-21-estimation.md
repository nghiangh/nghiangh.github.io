---
title: "Lý thuyết Ước lượng - Tổng quan"
slug: estimation
topics: [statistics]
order: 70
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Từ một mẫu, ta có thể tính một con số để ước lượng xác suất, kỳ vọng hay phương sai của tổng thể. Khi lấy mẫu lại, con số này thay đổi. Muốn đánh giá một cách ước lượng, ta cần xét phân phối của nó qua các lần lấy mẫu. Bài này xây dựng các tiêu chí đánh giá ước lượng điểm, rồi áp dụng vào mô hình một biến và mô hình hai biến.

## Mô hình thống kê, tham số và thống kê {#statistical-model}

Xét dữ liệu $$\boldsymbol X=(X_1,\ldots,X_n)$$ nhận giá trị trong không gian mẫu đo được $$(\mathcal X^n,\mathcal A^{\otimes n})$$. Ký hiệu họ các phân phối có thể sinh ra dữ liệu là $$\{P_\theta:\theta\in\Theta\}$$, với $$\Theta\subseteq\mathbb R^k$$. Với mẫu IID, nếu phân phối của một quan sát là $$Q_\theta$$ thì $$P_\theta=Q_\theta^{\otimes n}$$. Tham số $$\theta$$ chỉ ra phân phối trong mô hình. Đại lượng cần ước lượng có thể là một thành phần của $$\theta$$ hoặc một hàm thực $$\tau(\theta)$$, chẳng hạn kỳ vọng, phương sai hay xác suất của một biến cố. Khi xét một giá trị $$\theta$$ cụ thể, ta viết $$\mathbb P_\theta,\mathbb E_\theta,\operatorname{Var}_\theta$$ cho xác suất, kỳ vọng và phương sai theo phân phối tương ứng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thống kê, bộ ước lượng và giá trị ước lượng)</p>

- **Thống kê** là biến ngẫu nhiên $$T=t(\boldsymbol X)$$, với $$t$$ là một hàm đo được xác định từ dữ liệu và các đại lượng đã biết.
- **Bộ ước lượng điểm** của $$\tau(\theta)$$ là một thống kê nhận giá trị thực $$T$$ được dùng để ước lượng $$\tau(\theta)$$.
- **Giá trị ước lượng** là con số $$t(\boldsymbol x)$$ thu được khi thay dữ liệu đã quan sát $$\boldsymbol x$$ vào công thức.

</div>

**Ví dụ.** Cho $$X_i\sim\operatorname{Bernoulli}(p)$$ độc lập. Tham số cần ước lượng là $$p$$. Bộ ước lượng $$\widehat p=\frac1n\sum_{i=1}^n X_i$$ là một biến ngẫu nhiên. Với mẫu quan sát $$(1,0,1,1,0)$$, giá trị ước lượng là $$3/5$$. Theo mô hình, $$n\widehat p\sim\operatorname{Binomial}(n,p)$$, nên phân phối lấy mẫu của $$\widehat p$$ phụ thuộc vào $$p$$. [Phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }})

## Sai số, độ chệch và hiệu quả {#bias-mse-efficiency}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sai số, độ chệch và sai số bình phương trung bình)</p>

Cho $$T$$ là bộ ước lượng của $$\tau(\theta)$$. Tại mỗi $$\theta\in\Theta$$, sai số là $$T-\tau(\theta)$$. Khi các kỳ vọng tương ứng tồn tại, độ chệch và sai số bình phương trung bình (MSE) là

$$
\begin{aligned}
\operatorname{Bias}_\theta(T)
&=\mathbb E_\theta[T-\tau(\theta)]
 =\mathbb E_\theta[T]-\tau(\theta),\\
\operatorname{MSE}_\theta(T)
&=\mathbb E_\theta[(T-\tau(\theta))^2].
\end{aligned}
$$

Bộ ước lượng **không chệch** nếu $$\operatorname{Bias}_\theta(T)=0$$ với mọi $$\theta\in\Theta$$. Nó **chệch dương** nếu độ chệch luôn không âm, và **chệch âm** nếu độ chệch luôn không dương. Với một số bộ ước lượng, dấu của độ chệch thay đổi theo $$\theta$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân rã MSE)</p>

Nếu $$\mathbb E_\theta[T^2]<\infty$$, thì

$$
\operatorname{MSE}_\theta(T)
=\operatorname{Var}_\theta(T)+[\operatorname{Bias}_\theta(T)]^2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$m=\mathbb E_\theta[T]$$. Viết sai số thành $$(T-m)+(m-\tau(\theta))$$, rồi khai triển bình phương.

$$
\begin{aligned}
\operatorname{MSE}_\theta(T)
&=\mathbb E_\theta[(T-m)^2]
  +2(m-\tau(\theta))\,\mathbb E_\theta[T-m]
  +(m-\tau(\theta))^2\\
&=\operatorname{Var}_\theta(T)+(m-\tau(\theta))^2,
\end{aligned}
$$

vì $$\mathbb E_\theta[T-m]=0$$.

</details>

Với bộ ước lượng không chệch, MSE bằng phương sai. Căn bậc hai của phương sai là **sai số chuẩn** $$\operatorname{SE}_\theta(T)=\sqrt{\operatorname{Var}_\theta(T)}$$. Với hai bộ ước lượng không chệch $$T,V$$ của cùng một đại lượng, $$T$$ hiệu quả hơn $$V$$ trên $$\Theta$$ nếu $$\operatorname{Var}_\theta(T)\le\operatorname{Var}_\theta(V)$$ với mọi $$\theta\in\Theta$$. Khi hai phương sai hữu hạn và $$\operatorname{Var}_\theta(T)>0$$, **hiệu quả tương đối** của $$T$$ so với $$V$$ là

$$
\operatorname{Eff}_\theta(T,V)
=\frac{\operatorname{Var}_\theta(V)}{\operatorname{Var}_\theta(T)}.
$$

Tỷ số lớn hơn $$1$$ nghĩa là $$T$$ có phương sai nhỏ hơn tại $$\theta$$ đang xét. Với các bộ ước lượng chệch, MSE tính cả phương sai lẫn bình phương độ chệch.

## Tính nhất quán và tính chất tiệm cận {#consistency}

Xét dãy $$T_n=t_n(X_1,\ldots,X_n)$$ ước lượng $$\tau(\theta)$$. Ta gọi dãy **không chệch tiệm cận** nếu độ chệch tiến về $$0$$. Ba dạng **nhất quán**, **nhất quán mạnh** và **nhất quán theo trung bình bình phương** lần lượt yêu cầu dãy hội tụ về $$\tau(\theta)$$ theo xác suất, a.s. và trong $$L^2$$. Các tính chất này phải đúng tại từng $$\theta\in\Theta$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính chất tiệm cận của dãy bộ ước lượng)</p>

Cố định $$\theta\in\Theta$$ và đặt $$D_n=T_n-\tau(\theta)$$. Ở mục 1, giả sử $$\mathbb E_\theta[\lvert T_n\rvert]<\infty$$ với mọi $$n$$. Ở mục 4, giả sử $$\mathbb E_\theta[T_n^2]<\infty$$ với mọi $$n$$.

1. **Không chệch tiệm cận** tương đương với $$\mathbb E_\theta[T_n]\to\tau(\theta)$$.
2. **Nhất quán** tương đương với $$\mathbb P_\theta(\lvert D_n\rvert>\varepsilon)\to0$$ với mọi $$\varepsilon>0$$.
3. **Nhất quán mạnh** tương đương với $$\mathbb P_\theta(\sup_{n\ge m}\lvert D_n\rvert>\varepsilon)\to0$$ khi $$m\to\infty$$ với mọi $$\varepsilon>0$$. Điều kiện này kéo theo nhất quán.
4. **Nhất quán theo trung bình bình phương** tương đương với $$\operatorname{Var}_\theta(T_n)\to0$$ và $$\operatorname{Bias}_\theta(T_n)\to0$$. Điều kiện này kéo theo nhất quán và không chệch tiệm cận.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**1. Không chệch tiệm cận.** Ta có $$\operatorname{Bias}_\theta(T_n)=\mathbb E_\theta[T_n]-\tau(\theta)$$. Vì $$\tau(\theta)$$ cố định, độ chệch tiến về $$0$$ đúng khi kỳ vọng của $$T_n$$ tiến về $$\tau(\theta)$$.

**2. Nhất quán.** Biến cố $$\{\lvert D_n\rvert>\varepsilon\}$$ gồm các mẫu mà tại đó bộ ước lượng sai lệch quá $$\varepsilon$$ so với giá trị cần ước lượng. Yêu cầu xác suất của biến cố này tiến về $$0$$ với mọi $$\varepsilon>0$$ chính là tiêu chuẩn hội tụ theo xác suất của $$T_n$$ về $$\tau(\theta)$$.

**3. Nhất quán mạnh.** Với mỗi $$\varepsilon>0$$, đặt

$$
A_m^\varepsilon=\bigcup_{n\ge m}\{\lvert D_n\rvert>\varepsilon\}
=\left\{\sup_{n\ge m}\lvert D_n\rvert>\varepsilon\right\}.
$$

Đây là biến cố sai số vượt ngưỡng ít nhất một lần từ thời điểm $$m$$ trở đi. Khi $$m$$ tăng, các biến cố $$A_m^\varepsilon$$ giảm dần. Giao $$\bigcap_{m\ge1}A_m^\varepsilon$$ là biến cố sai số vượt ngưỡng vô hạn lần. Tính liên tục từ trên của xác suất cho

$$
\lim_{m\to\infty}\mathbb P_\theta(A_m^\varepsilon)
=\mathbb P_\theta\!\left(\bigcap_{m\ge1} A_m^\varepsilon\right).
$$

Nếu $$D_n\to0$$ a.s., sai số chỉ vượt mỗi ngưỡng dương hữu hạn lần a.s., nên vế phải bằng $$0$$. Ngược lại, nếu vế phải bằng $$0$$ với mọi $$\varepsilon>0$$, xét các ngưỡng $$\varepsilon=1/k$$ với $$k=1,2,\ldots$$. Ngoài hợp đếm được của các biến cố xác suất $$0$$, với mỗi $$k$$ ta có $$\lvert D_n\rvert\le1/k$$ từ một chỉ số nào đó trở đi. Điều này cho $$D_n\to0$$ a.s. Cuối cùng, $$\{\lvert D_n\rvert>\varepsilon\}\subseteq A_n^\varepsilon$$, nên xác suất sai số tại riêng thời điểm $$n$$ cũng tiến về $$0$$.

**4. Nhất quán theo trung bình bình phương.** Phân rã MSE cho

$$
\mathbb E_\theta[D_n^2]
=\operatorname{Var}_\theta(T_n)+[\operatorname{Bias}_\theta(T_n)]^2.
$$

Cả hai số hạng đều không âm. Nếu tổng tiến về $$0$$, từng số hạng bị chặn trên bởi tổng và do đó cũng tiến về $$0$$. Ngược lại, nếu phương sai và độ chệch cùng tiến về $$0$$, tổng cũng tiến về $$0$$. Sự hội tụ của độ chệch chính là không chệch tiệm cận. Ngoài ra, bất đẳng thức Markov cho

$$
\mathbb P_\theta(\lvert D_n\rvert>\varepsilon)
=\mathbb P_\theta(D_n^2>\varepsilon^2)
\le\frac{\mathbb E_\theta[D_n^2]}{\varepsilon^2}
\longrightarrow0
\qquad(\varepsilon>0).
$$

Vậy dãy cũng nhất quán.

</details>

**Không chệch và nhất quán là hai tính chất khác nhau.** Nếu $$X_i$$ IID có kỳ vọng $$\mu$$ và phương sai dương, dãy $$T_n=X_1$$ không chệch tại mọi $$n$$ nhưng thiếu nhất quán. Với một $$\varepsilon>0$$ thích hợp, xác suất $$\mathbb P(\lvert X_1-\mu\rvert>\varepsilon)$$ dương và giữ nguyên khi $$n$$ tăng. Theo chiều ngược lại, lấy $$X_i$$ IID đều trên $$(0,\theta)$$ với $$\theta>0$$ và đặt $$A_n=\{X_1<\cdots<X_n\}$$. Do mọi thứ tự có xác suất bằng nhau và xác suất trùng bằng $$0$$, $$\mathbb P_\theta(A_n)=1/n!$$. Các biến cố $$A_n$$ giảm dần về một biến cố có xác suất $$0$$. Vì vậy

$$
T_n=2\bar X_n+n!\,\mathbf 1_{A_n}
\longrightarrow\theta\quad\text{a.s.},\qquad
\mathbb E_\theta[T_n]=\theta+1.
$$

Ở đây $$2\bar X_n\to\theta$$ theo luật mạnh số lớn, còn số hạng chứa $$\mathbf1_{A_n}$$ bằng $$0$$ từ một chỉ số nào đó a.s. Số hạng hiếm này vẫn đóng góp đúng $$1$$ vào kỳ vọng ở mỗi $$n$$.

Khi so sánh hai dãy không chệch tiệm cận $$T_n,V_n$$, hiệu quả tương đối tiệm cận là $$\lim_{n\to\infty}\operatorname{Var}_\theta(V_n)/\operatorname{Var}_\theta(T_n)$$ nếu tỷ số xác định và giới hạn tồn tại. Ví dụ, nếu $$n\operatorname{Var}_\theta(T_n)\to v_T>0$$ và $$n\operatorname{Var}_\theta(V_n)\to v_V$$, tỷ số tiến về $$v_V/v_T$$. [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/' | relative_url }})

## Ước lượng trong mô hình một biến {#univariate-estimation}

### Kỳ vọng, xác suất và hàm phân phối {#estimating-a-mean}

Cho $$X_1,\ldots,X_n$$ IID với kỳ vọng $$\mu$$ và phương sai hữu hạn $$\sigma^2$$. Trung bình mẫu thỏa

$$
\bar X_n=\frac1n\sum_{i=1}^n X_i,\qquad
\mathbb E[\bar X_n]=\frac1n\sum_{i=1}^n\mu=\mu,\qquad
\operatorname{Var}(\bar X_n)=\frac1{n^2}\sum_{i=1}^n\sigma^2=\frac{\sigma^2}{n}.
$$

Các hiệp phương sai giữa hai quan sát khác nhau bằng $$0$$ do độc lập. Vì vậy trung bình mẫu không chệch và MSE bằng $$\sigma^2/n$$, tiến về $$0$$. Luật mạnh số lớn còn cho $$\bar X_n\to\mu$$ a.s. với điều kiện $$\mathbb E[\lvert X_1\rvert]<\infty$$. [Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }})

Nhiều tham số có dạng kỳ vọng của một biến chỉ báo. Với $$X_i$$ IID, đặt $$p_A=\mathbb P(X_1\in A)$$. Tần suất mẫu $$n^{-1}\sum_i\mathbf1_{\{X_i\in A\}}$$ có kỳ vọng $$p_A$$, phương sai $$p_A(1-p_A)/n$$ và hội tụ a.s. về $$p_A$$. Chọn $$A=(-\infty,x]$$ cho hàm phân phối thực nghiệm $$F_n(x)$$. Chọn $$A=\{x\}$$ trong mô hình rời rạc cho tần suất tại $$x$$, dùng để ước lượng hàm khối xác suất. Các kết luận ở đây áp dụng cho từng $$x$$ cố định.

### Phương sai khi biết hoặc chưa biết kỳ vọng {#estimating-variance}

Giả sử $$\sigma^2>0$$. Khi $$\mu$$ đã biết, đặt $$W_n^2=n^{-1}\sum_i(X_i-\mu)^2$$. Vì các số hạng bình phương có kỳ vọng $$\sigma^2$$, ta có $$\mathbb E[W_n^2]=\sigma^2$$. Nếu moment trung tâm bậc bốn $$\mu_4=\mathbb E[(X_1-\mu)^4]$$ hữu hạn, phương sai của mỗi số hạng bằng $$\mu_4-\sigma^4$$, nên $$\operatorname{Var}(W_n^2)=(\mu_4-\sigma^4)/n$$.

Khi $$\mu$$ chưa biết, ta tính độ lệch của mỗi quan sát quanh $$\bar X_n$$. Sự thay đổi tâm làm thay đổi kỳ vọng của tổng bình phương.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phương sai mẫu và mẫu số \(n-1\))</p>

Với $$n\ge2$$, đặt $$S_n^2=(n-1)^{-1}\sum_i(X_i-\bar X_n)^2$$ và $$\widetilde S_n^2=n^{-1}\sum_i(X_i-\bar X_n)^2$$. Khi đó

$$
\mathbb E[S_n^2]=\sigma^2,\qquad
\operatorname{Bias}(\widetilde S_n^2)=-\frac{\sigma^2}{n}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$X_i-\bar X_n=(X_i-\mu)-(\bar X_n-\mu)$$ rồi dùng $$\sum_i(X_i-\mu)=n(\bar X_n-\mu)$$.

$$
\begin{aligned}
\sum_{i=1}^n(X_i-\bar X_n)^2
&=\sum_{i=1}^n(X_i-\mu)^2
  -2(\bar X_n-\mu)\sum_{i=1}^n(X_i-\mu)
  +n(\bar X_n-\mu)^2\\
&=\sum_{i=1}^n(X_i-\mu)^2-n(\bar X_n-\mu)^2.
\end{aligned}
$$

Lấy kỳ vọng ở hai vế. Tổng thứ nhất có kỳ vọng $$n\sigma^2$$, còn số hạng bị trừ có kỳ vọng $$n\operatorname{Var}(\bar X_n)=\sigma^2$$. Do đó kỳ vọng của tổng bình phương quanh trung bình mẫu là $$(n-1)\sigma^2$$. Chia cho $$n-1$$ cho bộ ước lượng không chệch. Chia cho $$n$$ cho kỳ vọng $$(1-1/n)\sigma^2$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phương sai của phương sai mẫu)</p>

Nếu $$\mu_4<\infty$$, thì

$$
\operatorname{Var}(S_n^2)
=\frac1n\left(\mu_4-\frac{n-3}{n-1}\sigma^4\right)
=\operatorname{Var}(W_n^2)+\frac{2\sigma^4}{n(n-1)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$Z_i=X_i-\mu$$, $$A=\sum_iZ_i^2$$ và $$B=\sum_i Z_i$$. Đồng nhất thức trên viết thành $$(n-1)S_n^2=A-B^2/n$$. Trong khai triển các tích, hạng có một chỉ số chỉ xuất hiện đúng một lần có kỳ vọng bằng $$0$$, do các $$Z_i$$ độc lập và có kỳ vọng $$0$$. Viết $$B^2=A+2\sum_{i<j}Z_iZ_j$$ cho $$\mathbb E[AB^2]=\mathbb E[A^2]$$. Trong $$B^4$$, các hạng còn lại hoặc có một chỉ số lặp bốn lần, hoặc có hai chỉ số mỗi chỉ số lặp hai lần, với hệ số $$6$$ cho mỗi cặp.

$$
\begin{aligned}
\mathbb E[A^2]&=n\mu_4+n(n-1)\sigma^4,\\
\mathbb E[B^4]&=n\mu_4+3n(n-1)\sigma^4,\\
(n-1)^2\operatorname{Var}(S_n^2)
&=\left(1-\frac{2}{n}\right)\mathbb E[A^2]
  +\frac{\mathbb E[B^4]}{n^2}-(n-1)^2\sigma^4\\
&=\frac{(n-1)^2}{n}\mu_4-\frac{(n-1)(n-3)}{n}\sigma^4.
\end{aligned}
$$

Chia cho $$(n-1)^2$$ rồi thế công thức của $$\operatorname{Var}(W_n^2)$$.

</details>

Cả hai bộ ước lượng phương sai có MSE tiến về $$0$$ khi $$\mu_4<\infty$$. Nếu $$\mu_4>\sigma^4$$, hiệu quả tương đối tiệm cận của $$W_n^2$$ so với $$S_n^2$$ bằng $$1$$ vì hai phương sai có cùng số hạng bậc $$1/n$$. Để chứng minh nhất quán mạnh, chỉ cần moment bậc hai hữu hạn. Thật vậy,

$$
S_n^2=\frac{n}{n-1}\left(\frac1n\sum_{i=1}^n X_i^2-\bar X_n^2\right)
\longrightarrow \mathbb E[X_1^2]-\mu^2=\sigma^2
\quad\text{a.s.}
$$

Luật mạnh số lớn được áp dụng riêng cho $$X_i$$ và $$X_i^2$$. Còn $$W_n^2$$ hội tụ a.s. theo luật mạnh áp dụng cho $$(X_i-\mu)^2$$.

### Độ lệch chuẩn và sự đánh đổi giữa độ chệch và phương sai {#bias-variance-examples}

Lấy căn của $$S_n^2$$ cho bộ ước lượng $$S_n$$ của $$\sigma$$. Theo Cauchy–Schwarz, $$(\mathbb E[S_n])^2\le\mathbb E[S_n^2]=\sigma^2$$, nên $$\mathbb E[S_n]\le\sigma$$. Bất đẳng thức nghiêm khi $$\operatorname{Var}(S_n)>0$$. Tính liên tục của căn bậc hai cho $$S_n\to\sigma$$ a.s.

**Ví dụ trên mẫu chuẩn.** Nếu $$X_i$$ có phân phối $$\mathcal N(\mu,\sigma^2)$$ thì với $$\nu=n-1$$, ta có $$\nu S_n^2/\sigma^2\sim\chi_\nu^2$$ và $$\operatorname{Var}(S_n^2)=2\sigma^4/\nu$$. Xét bộ ước lượng $$cS_n^2$$ với $$c>0$$ cố định. Kỳ vọng của nó là $$c\sigma^2$$ và phương sai gấp $$c^2$$ lần phương sai của $$S_n^2$$. Do đó

$$
\begin{aligned}
\frac{\operatorname{MSE}(cS_n^2)}{\sigma^4}
&=\frac{2c^2}{\nu}+(c-1)^2\\
&=\left(1+\frac2\nu\right)
  \left(c-\frac{\nu}{\nu+2}\right)^2+\frac{2}{\nu+2}.
\end{aligned}
$$

Trong họ này, $$c=\nu/(\nu+2)$$ làm MSE nhỏ nhất. Giá trị nhỏ nhất $$2\sigma^4/(\nu+2)$$ thấp hơn MSE $$2\sigma^4/\nu$$ của phương sai mẫu không chệch. Phép tính cho thấy giảm phương sai đủ nhiều có thể bù cho bình phương độ chệch tăng lên. [Phân phối phương sai mẫu chuẩn]({{ '/vi/writing/statistics/chi-distribution/#normal-sample-variance' | relative_url }})

## Ước lượng trong mô hình hai biến {#bivariate-estimation}

### Hiệp phương sai {#estimating-covariance}

Cho $$(X_i,Y_i)$$ là các cặp IID. Viết $$\mu_X=\mathbb E[X_1]$$, $$\mu_Y=\mathbb E[Y_1]$$, $$\sigma_X^2=\operatorname{Var}(X_1)$$, $$\sigma_Y^2=\operatorname{Var}(Y_1)$$ và $$\delta=\operatorname{Cov}(X_1,Y_1)$$. Giả sử hai phương sai dương và hữu hạn. Khi biết hai kỳ vọng, đặt $$W_{XY,n}=n^{-1}\sum_i(X_i-\mu_X)(Y_i-\mu_Y)$$. Mỗi tích có kỳ vọng $$\delta$$. Nếu $$m_{22}=\mathbb E[(X_1-\mu_X)^2(Y_1-\mu_Y)^2]<\infty$$ thì

$$
\mathbb E[W_{XY,n}]=\delta,\qquad
\operatorname{Var}(W_{XY,n})=\frac{m_{22}-\delta^2}{n}.
$$

Khi chưa biết hai kỳ vọng, thay bằng hai trung bình mẫu. Lập luận hiệu chỉnh mẫu số giống trường hợp phương sai.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng và phương sai của hiệp phương sai mẫu)</p>

Với $$n\ge2$$, đặt

$$
S_{XY,n}=\frac{1}{n-1}\sum_{i=1}^n(X_i-\bar X_n)(Y_i-\bar Y_n).
$$

Khi đó $$\mathbb E[S_{XY,n}]=\delta$$. Nếu $$m_{22}<\infty$$, thì

$$
\operatorname{Var}(S_{XY,n})
=\frac1n\left(m_{22}+\frac{\sigma_X^2\sigma_Y^2}{n-1}
                  -\frac{n-2}{n-1}\delta^2\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$A_i=X_i-\mu_X$$ và $$B_i=Y_i-\mu_Y$$. Khai triển tích quanh hai trung bình mẫu cho

$$
(n-1)S_{XY,n}=\sum_{i=1}^n A_i B_i-n\bar A_n\bar B_n.
$$

Do các cặp độc lập, $$\mathbb E[A_iB_j]=0$$ nếu $$i\ne j$$ và bằng $$\delta$$ nếu $$i=j$$. Do đó $$n\mathbb E[\bar A_n\bar B_n]=\delta$$, suy ra $$\mathbb E[S_{XY,n}]=\delta$$.

Để tính phương sai, đặt $$H_{ij}=(A_i-A_j)(B_i-B_j)/2$$ với $$i<j$$ và $$M=\binom n2$$. Khi cộng theo mọi cặp, $$\sum_{i<j}(A_i-A_j)(B_i-B_j)=n\sum_i A_iB_i-(\sum_i A_i)(\sum_j B_j)$$. Vì vậy $$S_{XY,n}=M^{-1}\sum_{i<j}H_{ij}$$. Mỗi $$H_{ij}$$ có kỳ vọng $$\delta$$. Khai triển bình phương của $$H_{12}$$, rồi loại các số hạng chứa nhân tử độc lập có kỳ vọng $$0$$, cho

$$
\begin{aligned}
4\mathbb E[H_{12}^2]
&=2m_{22}+2\sigma_X^2\sigma_Y^2+4\delta^2,\\
\operatorname{Var}(H_{12})
&=\frac{m_{22}+\sigma_X^2\sigma_Y^2}{2}.
\end{aligned}
$$

Hai số hạng dùng hai cặp chỉ số rời nhau thì độc lập. Nếu chung một chỉ số, chẳng hạn $$H_{12}$$ và $$H_{13}$$, chúng độc lập có điều kiện khi biết $$(A_1,B_1)$$. Cả hai có kỳ vọng có điều kiện $$(A_1B_1+\delta)/2$$. Vì vậy hiệp phương sai của chúng bằng phương sai của kỳ vọng có điều kiện đó, tức $$(m_{22}-\delta^2)/4$$.

Trong phương sai của tổng, có $$M$$ số hạng phương sai. Số cặp không thứ tự của hai số hạng có chung một chỉ số là $$n\binom{n-1}{2}$$. Ta chọn chỉ số chung trước rồi chọn hai chỉ số còn lại. Do đó

$$
\begin{aligned}
\operatorname{Var}(S_{XY,n})
&=\frac{1}{M^2}\left[
M\frac{m_{22}+\sigma_X^2\sigma_Y^2}{2}
+2n\binom{n-1}{2}\frac{m_{22}-\delta^2}{4}
\right]\\
&=\frac{m_{22}+\sigma_X^2\sigma_Y^2+(n-2)(m_{22}-\delta^2)}
        {n(n-1)}.
\end{aligned}
$$

Gom các số hạng chứa $$m_{22}$$ để được công thức cần chứng minh.

</details>

Hiệu giữa hai phương sai là $$(\sigma_X^2\sigma_Y^2+\delta^2)/[n(n-1)]$$, nên việc dùng hai kỳ vọng đã biết cho phương sai nhỏ hơn ở mỗi $$n$$. Nếu $$m_{22}>\delta^2$$, hiệu quả tương đối tiệm cận bằng $$1$$. Để có nhất quán mạnh, chỉ cần hai moment bậc hai hữu hạn. Cauchy–Schwarz cho $$\mathbb E[\lvert X_1Y_1\rvert]<\infty$$. Áp dụng luật mạnh số lớn cho $$X_i$$, $$Y_i$$ và $$X_iY_i$$ cho

$$
S_{XY,n}
=\frac{n}{n-1}\left(\frac1n\sum_{i=1}^n X_iY_i-\bar X_n\bar Y_n\right)
\longrightarrow \mathbb E[X_1Y_1]-\mu_X\mu_Y=\delta\quad\text{a.s.}
$$

### Hệ số tương quan và đường hồi quy {#estimating-correlation-and-regression}

Hệ số tương quan tổng thể $$\rho=\delta/(\sigma_X\sigma_Y)$$ nhận giá trị trong $$[-1,1]$$. Bộ ước lượng tương quan mẫu thay lần lượt hiệp phương sai và hai độ lệch chuẩn tổng thể bằng các đại lượng mẫu.

$$
R_n=\frac{S_{XY,n}}{S_{X,n}S_{Y,n}}.
$$

Vì hai phương sai mẫu hội tụ a.s. về hai phương sai tổng thể dương, mẫu số dương từ một chỉ số nào đó a.s. Có thể quy ước $$R_n=0$$ nếu mẫu số bằng $$0$$. Tính liên tục của tỷ số tại mẫu số dương cho $$R_n\to\rho$$ a.s. Ngoài ra, $$\lvert R_n\rvert\le1$$ theo Cauchy–Schwarz. Áp dụng định lý hội tụ bị chặn cho bình phương sai số, suy ra $$\mathbb E[(R_n-\rho)^2]\to0$$.

Với đường hồi quy tuyến tính tổng thể của $$Y$$ theo $$X$$, xét hàm mục tiêu $$\mathbb E[(Y-a-bX)^2]$$. Phân rã theo kỳ vọng và phương sai cho

$$
\mathbb E[(Y-a-bX)^2]
=(\mu_Y-a-b\mu_X)^2+\sigma_Y^2-2b\delta+b^2\sigma_X^2.
$$

Với mỗi $$b$$ cố định, chọn $$a=\mu_Y-b\mu_X$$ để triệt tiêu bình phương đầu tiên. Tối thiểu hóa phần còn lại theo $$b$$ cho $$b=\delta/\sigma_X^2$$ vì $$\sigma_X^2>0$$. Trong mẫu, làm tương tự với trung bình của các bình phương sai số, hoặc thay các moment tổng thể bằng moment mẫu. Kết quả là

$$
\widehat b_n=\frac{S_{XY,n}}{S_{X,n}^2},\qquad
\widehat a_n=\bar Y_n-\widehat b_n\bar X_n
\qquad(S_{X,n}^2>0).
$$

Khi $$S_{X,n}^2=0$$, có thể chọn hệ số góc bằng $$0$$ và hệ số chặn bằng $$\bar Y_n$$. Giá trị này tối thiểu hóa sai số bình phương trên mẫu vì mọi $$X_i$$ bằng nhau. Theo luật mạnh số lớn và tính liên tục, $$\widehat a_n\to a$$ và $$\widehat b_n\to b$$ a.s.

**Ví dụ.** Từ ba cặp $$(1,2),(2,3),(3,7)$$, ta tính được $$\bar x=2$$, $$\bar y=4$$, $$s_X^2=1$$, $$s_Y^2=7$$ và $$s_{XY}=5/2$$. Vậy tương quan mẫu bằng $$5/(2\sqrt7)$$, còn đường hồi quy mẫu là $$\widehat y=-1+(5/2)x$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.

