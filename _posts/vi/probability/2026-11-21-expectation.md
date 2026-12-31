---
title: "Kỳ vọng"
slug: expectation
topics: [probability]
order: 85
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong bài này, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất (probability space). Các biến ngẫu nhiên (random variable) đều nhận giá trị thực, trừ khi có ghi chú khác. Ta dùng $$\mu_X=\mathbb P\circ X^{-1}$$ cho phân phối của $$X$$, $$F_X(x)=\mathbb P(X\le x)$$ cho hàm phân phối tích lũy (cumulative distribution function, CDF) và $$\mathbf 1_A$$ cho hàm chỉ thị (indicator function) của biến cố (event) $$A$$. Ký hiệu a.s. nghĩa là mệnh đề đúng với xác suất một (almost surely).

## Kỳ vọng (expectation) dưới dạng tích phân Lebesgue (Lebesgue integral) {#expectation-as-a-lebesgue-integral}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng và tính khả tích)</p>

Nếu $$X\ge0$$ a.s. thì kỳ vọng của biến ngẫu nhiên là tích phân Lebesgue $$\mathbb E[X]=\int_\Omega X\,d\mathbb P\in[0,\infty]$$. Đối với biến ngẫu nhiên nhận giá trị thực (real-valued random variable) bất kỳ, đặt $$X^+=\max(X,0)$$ và $$X^-=\max(-X,0)$$. Ta định nghĩa

$$
\mathbb E[X]=\mathbb E[X^+]-\mathbb E[X^-]
$$

khi ít nhất một trong hai số hạng hữu hạn. Nếu cả hai số hạng đều vô hạn thì kỳ vọng không xác định. Kỳ vọng là một số thực hữu hạn khi và chỉ khi $$\mathbb E[\lvert X\rvert]<\infty$$. Khi đó, $$X\in L^1(\mathbb P)$$ và kỳ vọng còn được gọi là giá trị trung bình. Xem thêm bài [Tích phân Lebesgue]({{ '/vi/writing/probability/lebesgue-integral/' | relative_url }}).

</div>

Ta xây dựng kỳ vọng theo ba bước, bắt đầu từ hàm chỉ thị.

1. Với $$A\in\mathcal F$$, đặt $$\mathbb E[\mathbf 1_A]=\mathbb P(A)$$. Với biến ngẫu nhiên đơn giản không âm $$S=\sum_{j=1}^{m}a_j\mathbf 1_{A_j}$$, trong đó các biến cố $$A_j$$ đôi một rời nhau, đặt $$\mathbb E[S]=\sum_{j=1}^{m}a_j\mathbb P(A_j)$$.
2. Với biến ngẫu nhiên không âm $$X$$, lấy cận trên đúng của $$\mathbb E[S]$$ trên mọi biến ngẫu nhiên đơn giản $$S$$ thỏa $$0\le S\le X$$. Nếu xấp xỉ từ dưới bằng một dãy $$S_n\uparrow X$$ thì $$\mathbb E[X]=\lim_n\mathbb E[S_n]$$.
3. Với biến ngẫu nhiên có dấu, viết $$X=X^+-X^-$$. Vì $$\lvert X\rvert=X^++X^-$$, kỳ vọng hữu hạn khi cả phần dương (positive part) lẫn phần âm (negative part) đều khả tích.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính tuyến tính, tính đơn điệu và điều kiện xảy ra dấu bằng)</p>

Với $$X,Y$$ khả tích và $$a,b\in\mathbb R$$, ta có

$$
\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y],
\qquad
\lvert\mathbb E[X]\rvert\le\mathbb E[\lvert X\rvert].
$$

Nếu $$X\le Y$$ a.s. thì $$\mathbb E[X]\le\mathbb E[Y]$$. Dưới giả thiết thứ tự này, hai kỳ vọng bằng nhau khi và chỉ khi $$X=Y$$ a.s. Nói chung, kỳ vọng chỉ phụ thuộc vào lớp tương đương theo quan hệ bằng nhau a.s.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Bất đẳng thức $$\lvert aX+bY\rvert\le\lvert a\rvert\lvert X\rvert+\lvert b\rvert\lvert Y\rvert$$ cho thấy $$aX+bY$$ khả tích. Tính tuyến tính của tích phân Lebesgue cho đẳng thức thứ nhất. Áp dụng tính đơn điệu (monotonicity) của tích phân cho $$-\lvert X\rvert\le X\le\lvert X\rvert$$, ta được cận trên của trị tuyệt đối của kỳ vọng.

Giả sử $$Z\ge0$$ và $$\mathbb E[Z]=0$$. Với mỗi số nguyên $$m\ge1$$, ta có $$Z\ge m^{-1}\mathbf 1_{\{Z\ge1/m\}}$$, nên $$\mathbb P(Z\ge1/m)=0$$. Hợp đếm được của các biến cố này là $$\{Z>0\}$$, do đó $$Z=0$$ a.s.

Áp dụng kết quả vừa chứng minh cho biến ngẫu nhiên không âm $$Z=Y-X$$, ta được điều kiện xảy ra dấu bằng. Việc thay đổi hàm dưới dấu tích phân trên một biến cố có xác suất bằng không không làm đổi tích phân, nên các biến ngẫu nhiên bằng nhau a.s. có cùng kỳ vọng.

</details>

Chẳng hạn, nếu $$X$$ có mật độ Cauchy chuẩn $$[\pi(1+x^2)]^{-1}$$ thì $$\int_0^\infty x/[\pi(1+x^2)]\,dx=\infty$$. Do tính đối xứng, cả $$\mathbb E[X^+]$$ và $$\mathbb E[X^-]$$ đều vô hạn. Tích phân của $$x$$ theo mật độ trên mỗi khoảng đối xứng $$[-R,R]$$ bằng không, nhưng kỳ vọng không xác định. Một biến khả tích $$X$$ có cùng phân phối với $$-X$$ thì thỏa $$\mathbb E[X]=-\mathbb E[X]=0$$.

## Tính kỳ vọng từ phân phối {#computing-expectation-from-a-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích phân theo phân phối của biến ngẫu nhiên)</p>

Cho $$h$$ là hàm đo được (measurable function) Borel. Nếu $$h(X)\ge0$$ a.s. hoặc $$\mathbb E[\lvert h(X)\rvert]<\infty$$ thì

$$
\mathbb E[h(X)]
=\int_{\mathbb R}h(x)\,\mu_X(dx)
=\int_{\mathbb R}h(x)\,dF_X(x).
$$

Nếu $$X$$ nhận giá trị trong một tập đếm được $$D$$ với xác suất một và có hàm khối xác suất (probability mass function, PMF) $$p_X$$, ta dùng công thức tổng. Nếu $$X$$ có mật độ Lebesgue $$f_X$$, ta dùng công thức tích phân theo mật độ. Hai biểu thức tương ứng là

$$
\sum_{x\in D}h(x)p_X(x),
\qquad
\int_{\mathbb R}h(x)f_X(x)\,dx.
$$

Ký hiệu $$dF_X$$ chỉ tích phân theo độ đo do hàm phân phối $$F_X$$ xác định.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với hàm chỉ thị $$h=\mathbf 1_B$$, hai vế đều bằng $$\mathbb P(X\in B)$$ theo định nghĩa của độ đo ảnh (pushforward measure). Tính tuyến tính mở rộng đẳng thức sang các hàm đơn giản (simple function) không âm $$h$$. Xấp xỉ hàm đo được không âm (nonnegative measurable function) bằng một dãy hàm đơn giản tăng dần rồi áp dụng định lý hội tụ đơn điệu (monotone convergence theorem), ta được trường hợp tổng quát cho hàm không âm. Áp dụng kết quả cho $$h^+$$ và $$h^-$$ rồi lấy hiệu khi $$h(X)$$ khả tích. Nếu $$h(X)\ge0$$ a.s. thì phần âm có tích phân bằng không. Công thức tổng và công thức tích phân dùng mật độ của $$\mu_X$$ theo độ đo đếm (counting measure) trên $$D$$ hoặc theo độ đo Lebesgue (Lebesgue measure), tương ứng.

</details>

Công thức này cũng áp dụng khi xét nhiều biến ngẫu nhiên. Để tính $$\mathbb E[h(X,Y)]$$, ta tích phân $$h(x,y)$$ theo phân phối đồng thời (joint distribution) $$\mu_{X,Y}$$. Nếu $$X,Y$$ độc lập thì phân phối này là $$\mu_X\otimes\mu_Y$$. Khi $$u(X)$$ và $$v(Y)$$ khả tích, định lý Tonelli (Tonelli's theorem) cho $$\mathbb E[\lvert u(X)v(Y)\rvert]=\mathbb E[\lvert u(X)\rvert]\mathbb E[\lvert v(Y)\rvert]<\infty$$. Sau đó, định lý Fubini (Fubini's theorem) cho $$\mathbb E[u(X)v(Y)]=\mathbb E[u(X)]\mathbb E[v(Y)]$$.

### Công thức xác suất đuôi (tail probability) và moment {#tail-formulas-and-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tích phân và tổng theo xác suất đuôi)</p>

Với $$X\ge0$$ và $$r>0$$, ta có

$$
\mathbb E[X^r]=r\int_0^\infty t^{r-1}\mathbb P(X>t)\,dt.
$$

Nếu $$X$$ khả tích thì

$$
\mathbb E[X]=\int_0^\infty\mathbb P(X>t)\,dt
-\int_0^\infty\mathbb P(X<-t)\,dt.
$$

Nếu $$N$$ nhận giá trị trong $$\{0,1,\ldots\}$$ thì

$$
\mathbb E[N^r]=\sum_{k=0}^{\infty}\bigl((k+1)^r-k^r\bigr)\mathbb P(N>k).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi $$x\ge0$$, ta có $$x^r=\int_0^\infty r t^{r-1}\mathbf 1_{\{x>t\}}\,dt$$. Thay $$X$$ vào vị trí $$x$$ rồi áp dụng định lý Tonelli để đổi thứ tự hai tích phân không âm.

Áp dụng công thức với $$r=1$$ cho $$X^+$$ và $$X^-$$. Với $$t\ge0$$, các biến cố đuôi tương ứng là $$\{X>t\}$$ và $$\{X<-t\}$$.

Với số nguyên $$n\ge0$$, tổng của $$((k+1)^r-k^r)\mathbf 1_{\{n>k\}}$$ theo $$k\ge0$$ bằng $$n^r$$ vì các số hạng liên tiếp triệt tiêu nhau. Lấy kỳ vọng và áp dụng định lý hội tụ đơn điệu cho các tổng riêng (partial sum) không âm.

</details>

Khi moment tuyệt đối (absolute moment) bậc nguyên $$k$$ hữu hạn, **moment thô** (raw moment) và **moment trung tâm** (central moment) cùng bậc lần lượt là $$m_k=\mathbb E[X^k]$$ và $$c_k=\mathbb E[(X-\mathbb E[X])^k]$$. Trên không gian xác suất, áp dụng Jensen cho hàm lõm $$t\mapsto t^{q/p}$$ khi $$1\le q\le p$$ cho ta $$\lVert X\rVert_q\le\lVert X\rVert_p$$. Vì vậy, moment tuyệt đối bậc cao hữu hạn kéo theo các moment thô và moment trung tâm bậc thấp hơn cũng hữu hạn.

Với $$N$$ có phân phối hình học trên $$\{1,2,\ldots\}$$ và xác suất thành công $$p\in(0,1]$$, ta có $$\mathbb P(N>k)=(1-p)^k$$. Công thức tổng theo xác suất đuôi với $$r=1$$ cho $$\mathbb E[N]=1/p$$.

Nếu $$X$$ có đuôi Pareto $$\mathbb P(X>t)=t^{-\alpha}$$ khi $$t\ge1$$ và $$\mathbb P(X\ge1)=1$$ thì $$\mathbb E[X^r]=\alpha/(\alpha-r)$$ khi $$0<r<\alpha$$. Moment này vô hạn khi $$r\ge\alpha$$.

### Biểu diễn bằng hàm phân vị (quantile function) {#quantile-representation}

Với $$0<u<1$$, đặt $$Q_X(u)=\inf\{x:F_X(x)\ge u\}$$. Tính không giảm và tính liên tục phải của $$F_X$$ cho thấy $$Q_X(u)\le x$$ khi và chỉ khi $$u\le F_X(x)$$. Nếu $$U$$ có phân phối đều trên $$(0,1)$$ thì $$\mathbb P(Q_X(U)\le x)=F_X(x)$$. Do đó, $$Q_X(U)$$ có cùng phân phối với $$X$$ và ta có

$$
\mathbb E[h(X)]=\int_0^1 h(Q_X(u))\,du
$$

với cùng giả thiết về $$h$$ như trong định lý tính kỳ vọng theo phân phối. Công thức này áp dụng cho cả phân phối rời rạc (discrete distribution), liên tục và hỗn hợp.

## Đổi thứ tự lấy kỳ vọng với giới hạn, tổng và tích phân {#passing-expectation-through-limits-sums-and-integrals}

Các giới hạn và bất đẳng thức trong bảng dưới đây chỉ cần đúng a.s. Các kết quả đều suy ra từ những định lý tương ứng về tích phân Lebesgue, áp dụng cho độ đo $$\mathbb P$$. Xem phần [Đổi thứ tự giới hạn, tổng và tích phân]({{ '/vi/writing/probability/lebesgue-integral/#interchanging-limits-sums-and-integrals' | relative_url }}).

| Kết quả | Giả thiết | Kết luận |
|---|---|---|
| Hội tụ đơn điệu | $$0\le X_n\uparrow X$$ | $$\mathbb E[X_n]\uparrow\mathbb E[X]$$, có thể bằng vô hạn |
| Bổ đề Fatou (Fatou's lemma) | $$X_n\ge0$$ | $$\mathbb E[\liminf_n X_n]\le\liminf_n\mathbb E[X_n]$$ |
| Hội tụ bị chặn trội | $$X_n\to X$$ và $$\lvert X_n\rvert\le G$$ với $$G\in L^1$$ | $$\mathbb E[\lvert X_n-X\rvert]\to0$$ và $$\mathbb E[X_n]\to\mathbb E[X]$$ |
| Hội tụ bị chặn | $$X_n\to X$$ và $$\lvert X_n\rvert\le C<\infty$$, trong đó $$C$$ là hằng số | Cùng kết luận với định lý hội tụ bị chặn trội (dominated convergence theorem) vì $$\mathbb E[C]=C$$ |

Nếu $$X_n\downarrow X$$ với $$X_n\ge0$$ và $$\mathbb E[X_1]<\infty$$, áp dụng định lý hội tụ đơn điệu cho $$X_1-X_n\uparrow X_1-X$$ rồi lấy $$\mathbb E[X_1]$$ trừ đi các kỳ vọng tương ứng. Ta được $$\mathbb E[X_n]\downarrow\mathbb E[X]$$.

Với dãy biến ngẫu nhiên không âm $$Z_n$$, áp dụng định lý hội tụ đơn điệu cho các tổng riêng, ta được $$\mathbb E[\sum_n Z_n]=\sum_n\mathbb E[Z_n]$$. Khi các $$Z_n$$ có dấu, điều kiện $$\sum_n\mathbb E[\lvert Z_n\rvert]<\infty$$ là đủ để đổi thứ tự lấy tổng và kỳ vọng. Thật vậy, công thức cho $$\lvert Z_n\rvert$$ cho thấy tổng các trị tuyệt đối hữu hạn a.s. và khả tích. Tổng này chặn trị tuyệt đối của mọi tổng riêng, nên định lý hội tụ bị chặn trội cho phép lấy giới hạn dưới (limit inferior) dấu kỳ vọng.

Tương tự, nếu $$w(t,\omega)$$ đo được trên không gian tích và $$\nu$$ là một độ đo $$\sigma$$-hữu hạn thì

$$
\mathbb E\left[\int w(t,\omega)\,\nu(dt)\right]
=\int \mathbb E[w(t,\cdot)]\,\nu(dt)
$$

theo định lý Tonelli khi $$w\ge0$$, hoặc theo định lý Fubini khi $$\int\mathbb E[\lvert w(t,\cdot)\rvert]\,\nu(dt)<\infty$$.

Chẳng hạn, trên $$(0,1]$$ với độ đo xác suất (probability measure) đều, dãy $$X_n=n\mathbf 1_{(0,1/n]}$$ tiến về không tại mọi điểm nhưng $$\mathbb E[X_n]=1$$ với mọi $$n$$. Tiêu chuẩn khả tích đều (uniformly integrable) cho biết khi nào hội tụ theo xác suất (convergence in probability) kéo theo hội tụ của kỳ vọng. Xem phần [Tính khả tích đều và hội tụ theo trung bình]({{ '/vi/writing/probability/convergence-of-random-variables/#uniform-integrability-and-convergence-in-mean' | relative_url }}).

## Tính lồi (convexity) và bất đẳng thức Jensen (Jensen's inequality) {#convexity-and-jensens-inequality}

Hàm $$g:I\to\mathbb R$$ trên khoảng $$I$$ được gọi là **lồi** nếu với mọi $$x,y\in I$$ và $$\alpha\in[0,1]$$, ta có

$$
g\bigl(\alpha x+(1-\alpha)y\bigr)
\le \alpha g(x)+(1-\alpha)g(y).
$$

Hàm $$g$$ **lồi nghiêm ngặt** (strictly convex) nếu bất đẳng thức là nghiêm mỗi khi $$x\ne y$$ và $$0<\alpha<1$$. Về hình học, đồ thị của $$g$$ nằm dưới hoặc trùng với dây cung nối $$(x,g(x))$$ và $$(y,g(y))$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Jensen)</p>

Cho $$X$$ khả tích và nhận giá trị trong khoảng $$I$$. Nếu $$g:I\to\mathbb R$$ lồi và $$g(X)$$ khả tích thì

$$
g(\mathbb E[X])\le\mathbb E[g(X)].
$$

Nếu $$g$$ lõm thì bất đẳng thức đổi chiều.

</div>

Nhắc lại, $$g$$ lồi nếu với mọi $$x,y\in I$$ và $$\alpha\in[0,1]$$, ta có

$$
g\bigl(\alpha x+(1-\alpha)y\bigr)
\le \alpha g(x)+(1-\alpha)g(y).
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$\overline x_n=(x_1+\cdots+x_n)/n$$. Ta viết trung bình này thành tổ hợp lồi của trung bình của $$n-1$$ điểm đầu và điểm cuối, với trọng số lần lượt là $$(n-1)/n$$ và $$1/n$$.

$$
\overline x_n=\frac{n-1}{n}\overline x_{n-1}+\frac1n x_n.
$$

Áp dụng định nghĩa hàm lồi (convex function) cho hai điểm rồi quy nạp theo số điểm, ta được

$$
\begin{aligned}
g(\overline x_n)
&\le \frac{n-1}{n}g(\overline x_{n-1})+\frac1n g(x_n)\\
&\le \frac1n\sum_{i=1}^{n-1}g(x_i)+\frac1n g(x_n)
=\frac1n\sum_{i=1}^{n}g(x_i).
\end{aligned}
$$

Nếu $$X$$ nhận các giá trị $$x_1,\ldots,x_n$$ với xác suất tương ứng $$p_1,\ldots,p_n$$ thì kỳ vọng là một trung bình có trọng số. Ta quy nạp theo cách trên, dùng $$1-p_n$$ và $$p_n$$ làm hai trọng số ở bước cuối, đồng thời thay $$\overline x_{n-1}$$ bằng trung bình có trọng số $$\sum_{i<n}p_i x_i/(1-p_n)$$. Ta bỏ các trọng số bằng không. Nếu chỉ có một trọng số bằng một thì hai vế bằng nhau. Kết quả là

$$
g(\mathbb E[X])
=g\left(\sum_{i=1}^n p_i x_i\right)
\le\sum_{i=1}^n p_i g(x_i)
=\mathbb E[g(X)].
$$

Nếu $$X$$ là hằng số a.s. thì hai vế bằng nhau. Trong trường hợp còn lại, kỳ vọng của $$X$$ nằm ở phần trong (interior) của $$I$$. Chọn một điểm $$c$$ trong phần trong của khoảng. Để xấp xỉ $$X$$ bằng biến nhận hữu hạn giá trị $$X_n$$, trước hết cắt phần giá trị của $$X$$ vượt ra ngoài đoạn $$[c-n,c+n]$$ về hai đầu mút của đoạn, rồi làm tròn về phía $$c$$ trên lưới có bước $$1/n$$ và tâm $$c$$. Giữ nguyên giá trị tại các đầu mút thuộc $$I$$ nếu $$X$$ nhận đúng giá trị ở đó. Khi ấy, $$X_n\to X$$ a.s. và $$X_n$$ luôn nằm giữa $$X$$ và $$c$$. Do đó, $$\lvert X_n\rvert\le\lvert X\rvert+\lvert c\rvert$$. Tính lồi còn cho $$g(X_n)\le H=\max\{g(X),g(c)\}$$.

Định lý hội tụ bị chặn trội cho $$\mathbb E[X_n]\to\mathbb E[X]$$. Hàm lồi nhận giá trị hữu hạn liên tục trên phần trong của khoảng xác định, nên $$g(\mathbb E[X_n])\to g(\mathbb E[X])$$ và $$g(X_n)\to g(X)$$ a.s. Ở các đầu mút thuộc khoảng, giới hạn sau vẫn đúng vì phép xấp xỉ giữ nguyên giá trị tại đó. Áp dụng bổ đề Fatou cho $$H-g(X_n)\ge0$$, ta có $$\limsup_n\mathbb E[g(X_n)]\le\mathbb E[g(X)]$$. Kết hợp với bất đẳng thức cho biến nhận hữu hạn giá trị, ta được

$$
g(\mathbb E[X])
\le \limsup_{n\to\infty}\mathbb E[g(X_n)]
\le \mathbb E[g(X)].
$$

Giả sử $$g$$ lồi nghiêm ngặt và $$X$$ không phải hằng số a.s. Hai biến cố $$A=\{X\le\mathbb E[X]\}$$ và $$A^c$$ đều có xác suất dương. Kỳ vọng của $$X$$ khi giới hạn không gian xác suất vào từng biến cố này là hai số khác nhau, vì kỳ vọng trên $$A^c$$ lớn hơn hẳn $$\mathbb E[X]$$. Áp dụng tính lồi nghiêm ngặt cho hai kỳ vọng đó với trọng số $$\mathbb P(A)$$ và $$\mathbb P(A^c)$$ rồi áp dụng Jensen trên mỗi biến cố, ta được bất đẳng thức nghiêm. Nếu $$g$$ lõm, áp dụng kết quả cho hàm lồi $$-g$$.

</details>

Chẳng hạn, cho $$X$$ nhận ba giá trị $$1,2,3$$ với xác suất bằng nhau và đặt $$g(x)=x^2$$. Bình phương của trung bình là $$g(\mathbb E[X])=2^2=4$$, còn trung bình của các bình phương là $$\mathbb E[g(X)]=(1+4+9)/3=14/3$$.

Jensen cũng áp dụng cho vectơ ngẫu nhiên (random vector) khả tích $$\boldsymbol X$$ nhận giá trị trong một miền lồi, nếu $$g$$ lồi trên miền đó, $$\mathbb E[\boldsymbol X]$$ nằm trong phần trong của miền và $$g(\boldsymbol X)$$ khả tích. Trong trường hợp một chiều, chọn $$g(x)=\lvert x\rvert^p$$ với $$p\ge1$$ để có $$\lvert\mathbb E[X]\rvert^p\le\mathbb E[\lvert X\rvert^p]$$. Chọn hàm lõm $$g(x)=\log x$$, ta được $$\mathbb E[\log X]\le\log\mathbb E[X]$$ khi $$X>0$$ và cả hai kỳ vọng hữu hạn. Nếu biến ngẫu nhiên dương nhận hữu hạn giá trị với xác suất bằng nhau, lấy hàm mũ hai vế cho thấy trung bình nhân không vượt quá trung bình cộng.

## Phương sai (variance) và phép chuẩn hóa {#variance-and-standardization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phương sai và độ lệch chuẩn)</p>

Với $$X\in L^1$$ có kỳ vọng $$m=\mathbb E[X]$$, phương sai là $$\operatorname{Var}(X)=\mathbb E[(X-m)^2]$$ và có thể bằng $$+\infty$$. Độ lệch chuẩn (standard deviation) là $$\sigma_X=\sqrt{\operatorname{Var}(X)}$$. Phương sai hữu hạn khi và chỉ khi $$X\in L^2$$.

</div>

Hai bất đẳng thức $$(X-m)^2\le 2X^2+2m^2$$ và $$X^2\le2(X-m)^2+2m^2$$ cho thấy tính hữu hạn của hai moment bậc hai tương ứng là tương đương. Mặt khác, nếu $$X\in L^2$$ thì $$X\in L^1$$ theo bất đẳng thức Cauchy–Schwarz (Cauchy–Schwarz inequality) với hàm hằng $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các công thức phương sai và hằng số dự đoán tối ưu)</p>

Với $$X\in L^2$$, $$a,b,c\in\mathbb R$$ và $$m=\mathbb E[X]$$, ta có

$$
\begin{aligned}
\operatorname{Var}(X)&=\mathbb E[X^2]-m^2,\\
\operatorname{Var}(aX+b)&=a^2\operatorname{Var}(X),\\
\mathbb E[(X-c)^2]&=\operatorname{Var}(X)+(m-c)^2.
\end{aligned}
$$

Hằng số duy nhất làm sai số bình phương trung bình nhỏ nhất là $$c=m$$. Ngoài ra, $$\operatorname{Var}(X)=0$$ khi và chỉ khi $$X=m$$ a.s.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Viết $$X-c=(X-m)+(m-c)$$. Khi bình phương rồi lấy kỳ vọng, số hạng chéo bằng không vì $$\mathbb E[X-m]=0$$. Ta được đẳng thức thứ ba. Chọn $$c=0$$ trong đẳng thức này cho đẳng thức thứ nhất. Trừ kỳ vọng khỏi $$aX+b$$, ta được $$a(X-m)$$. Lấy moment bậc hai cho công thức phương sai sau phép biến đổi. Sai số bình phương trung bình đạt giá trị nhỏ nhất tại $$c=m$$. Vì $$(X-m)^2$$ không âm, kỳ vọng của nó bằng không đúng khi nó bằng không a.s.

</details>

Khi $$0<\sigma_X<\infty$$, biến chuẩn hóa $$Z=(X-m)/\sigma_X$$ thỏa $$\mathbb E[Z]=0$$ và $$\operatorname{Var}(Z)=1$$. Với $$Y=aX+b$$ và $$a\ne0$$, biến chuẩn hóa tương ứng của $$Y$$ là $$\operatorname{sgn}(a)Z$$. Khi hữu hạn, moment chuẩn hóa (standardized moment) bậc ba là hệ số bất đối xứng (skewness), còn moment chuẩn hóa bậc bốn là độ nhọn (kurtosis). Độ nhọn dư (excess kurtosis) là $$\mathbb E[Z^4]-3$$.

Với hàm chỉ thị $$B=\mathbf 1_A$$, ta có $$B^2=B$$, nên $$\operatorname{Var}(B)=p(1-p)$$ với $$p=\mathbb P(A)$$. Nếu $$U\sim\operatorname{Unif}(a,b)$$ và $$a<b$$, tích phân theo mật độ hằng trên $$(a,b)$$ cho $$\mathbb E[U]=(a+b)/2$$ và $$\mathbb E[U^2]=(a^2+ab+b^2)/3$$. Lấy moment bậc hai trừ bình phương kỳ vọng, ta được $$\operatorname{Var}(U)=(b-a)^2/12$$.

## Hiệp phương sai (covariance) và tương quan {#covariance-and-correlation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hiệp phương sai và hệ số tương quan)</p>

Với $$X,Y\in L^2$$, đặt $$m_X=\mathbb E[X]$$ và $$m_Y=\mathbb E[Y]$$. Ta định nghĩa

$$
\operatorname{Cov}(X,Y)=\mathbb E[(X-m_X)(Y-m_Y)].
$$

Nếu cả hai phương sai đều dương, hệ số tương quan được định nghĩa bởi

$$
\rho_{X,Y}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

</div>

Theo Cauchy–Schwarz, tích của hai biến sau khi trừ kỳ vọng là khả tích. Khai triển tích cho $$\operatorname{Cov}(X,Y)=\mathbb E[XY]-m_Xm_Y$$. Hiệp phương sai có tính đối xứng, song tuyến tính và không đổi khi cộng hằng số vào mỗi biến. Các tính chất này suy ra từ tính tuyến tính của phép trừ kỳ vọng, tính giao hoán của phép nhân và tính khả tích (integrability) của từng số hạng khi khai triển. Đặc biệt, $$\operatorname{Cov}(X,X)=\operatorname{Var}(X)$$ và

$$
\begin{aligned}
\operatorname{Cov}\Bigl(\sum_i a_i X_i,\sum_j b_j Y_j\Bigr)
&=\sum_{i,j}a_i b_j\operatorname{Cov}(X_i,Y_j),\\
\operatorname{Var}\Bigl(\sum_{i=1}^n a_i X_i\Bigr)
&=\sum_{i=1}^n a_i^2\operatorname{Var}(X_i)
  +2\sum_{1\le i<j\le n}a_i a_j\operatorname{Cov}(X_i,X_j).
\end{aligned}
$$

Hai biến độc lập trong $$L^2$$ có hiệp phương sai bằng không theo công thức kỳ vọng của tích. Nếu các $$X_i$$ đôi một không tương quan và có cùng phương sai $$\sigma^2$$ thì phương sai của trung bình của chúng là $$\sigma^2/n$$. Với hai biến cố $$A,B$$, đẳng thức $$\mathbf 1_A\mathbf 1_B=\mathbf 1_{A\cap B}$$ cho

$$
\operatorname{Cov}(\mathbf 1_A,\mathbf 1_B)
=\mathbb P(A\cap B)-\mathbb P(A)\mathbb P(B).
$$

Hiệp phương sai cũng có thể bằng không khi hai biến phụ thuộc. Chẳng hạn, nếu $$X\sim\operatorname{Unif}(-1,1)$$ và $$Y=X^2$$ thì tính đối xứng cho $$\mathbb E[X]=\mathbb E[X^3]=0$$. Do đó, $$\operatorname{Cov}(X,Y)=0$$ dù $$Y$$ là một hàm không hằng của $$X$$. Cụ thể, biến cố $$\{Y\le1/4\}=\{\lvert X\rvert\le1/2\}$$ có xác suất $$1/2$$, nên không thể độc lập với chính nó.

### Cận của hệ số tương quan (correlation coefficient) và ma trận hiệp phương sai (covariance matrix) {#correlation-bounds-and-the-covariance-matrix}

Áp dụng Cauchy–Schwarz cho hai biến đã trừ kỳ vọng, ta được

$$
\lvert\operatorname{Cov}(X,Y)\rvert\le\sigma_X\sigma_Y,\qquad
-1\le\rho_{X,Y}\le1
$$

khi hệ số tương quan xác định. Theo điều kiện xảy ra dấu bằng của Cauchy–Schwarz, trị tuyệt đối của hệ số tương quan bằng một khi và chỉ khi $$Y-m_Y=b(X-m_X)$$ a.s. với một hằng số $$b$$ khác không. Dấu của $$b$$ là dấu của hệ số tương quan. Hệ số tương quan là hiệp phương sai của hai biến đã chuẩn hóa. Với $$a,c\ne0$$, ta có $$\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\rho_{X,Y}$$.

Với vectơ ngẫu nhiên $$\boldsymbol X\in\mathbb R^d$$ có các tọa độ khả tích bình phương, ma trận hiệp phương sai là

$$
\Sigma=\mathbb E[(\boldsymbol X-\boldsymbol m)(\boldsymbol X-\boldsymbol m)^\top],
\qquad \boldsymbol m=\mathbb E[\boldsymbol X].
$$

Ma trận này đối xứng và nửa xác định dương vì $$v^\top\Sigma v=\operatorname{Var}(v^\top\boldsymbol X)\ge0$$ với mọi vectơ cố định $$v$$. Vectơ $$A\boldsymbol X+b$$ sau khi trừ kỳ vọng bằng $$A(\boldsymbol X-\boldsymbol m)$$, nên ma trận hiệp phương sai của nó là $$A\Sigma A^\top$$.

<!-- ### Dự đoán affine tốt nhất

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Dự đoán bình phương tối thiểu từ một biến)</p>

Nếu $$X,Y\in L^2$$ và $$\sigma_X^2>0$$ thì các hệ số duy nhất làm nhỏ nhất $$\mathbb E[(Y-a-bX)^2]$$ là

$$
b_*=\frac{\operatorname{Cov}(X,Y)}{\sigma_X^2},
\qquad
a_*=m_Y-b_*m_X.
$$

Sai số nhỏ nhất là $$\sigma_Y^2-\operatorname{Cov}(X,Y)^2/\sigma_X^2$$. Nếu $$\sigma_Y>0$$ thì có thể viết lại sai số này thành $$\sigma_Y^2(1-\rho_{X,Y}^2)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$X_c=X-m_X$$, $$Y_c=Y-m_Y$$ và $$C=\operatorname{Cov}(X,Y)$$. Viết sai số dưới dạng $$Y_c-bX_c+(m_Y-a-bm_X)$$. Vì phần đã trừ kỳ vọng có trung bình bằng không, ta được

$$
\begin{aligned}
\mathbb E[(Y-a-bX)^2]
&=(m_Y-a-bm_X)^2+\sigma_Y^2-2bC+b^2\sigma_X^2\\
&=(m_Y-a-bm_X)^2+\sigma_X^2(b-b_*)^2
  +\sigma_Y^2-\frac{C^2}{\sigma_X^2}.
\end{aligned}
$$

Cả hai bình phương đồng thời bằng không chỉ tại $$a_*,b_*$$. Tại điểm cực tiểu, phần dư có kỳ vọng bằng không và có hiệp phương sai bằng không với $$X$$, vì $$\operatorname{Cov}(X,Y-a_*-b_*X)=C-b_*\sigma_X^2=0$$.

</details> -->

## Các hàm sinh {#generating-functions}

Các hàm sinh và hàm đặc trưng biểu diễn thông tin về phân phối dưới dạng hàm số. Với hàm sinh xác suất, đạo hàm tại $$0$$ cho phép tính xác suất, còn giới hạn của đạo hàm khi tiến đến $$1$$ từ bên trái cho phép tính moment giai thừa (factorial moment). Với tổng các biến độc lập, các hàm sinh và hàm đặc trưng có thể được tính bằng tích các hàm tương ứng của từng số hạng. Tính chất đó được dùng khi xây dựng phân phối của tổng và khi chứng minh định lý giới hạn trung tâm (central limit theorem).

### Hàm sinh xác suất (probability generating function, PGF) {#probability-generating-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm sinh xác suất, ký hiệu PGF)</p>

Cho biến ngẫu nhiên $$N$$ nhận giá trị trong $$\{0,1,\ldots\}$$ và đặt $$p_j=\mathbb P(N=j)$$. Hàm sinh xác suất của $$N$$ được định nghĩa bởi

$$
G_N(z)=\mathbb E[z^N]=\sum_{j=0}^{\infty}p_j z^j,\qquad \lvert z\rvert\le1,
$$

với quy ước $$z^0=1$$, kể cả tại $$z=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính xác suất từ hàm sinh xác suất)</p>

Cho $$N$$ là biến ngẫu nhiên nhận giá trị nguyên không âm và có hàm sinh xác suất $$G_N$$. Với mọi số nguyên $$k\ge0$$,

$$
\mathbb P(N=k)=\frac{G_N^{(k)}(0)}{k!},
$$

trong đó $$G_N^{(0)}=G_N$$. Do đó, hàm sinh xác suất xác định hàm khối xác suất của $$N$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên biến cố $$\{N=j\}$$, biến $$z^N$$ bằng $$z^j$$. Khi lấy kỳ vọng, giá trị này được nhân với xác suất $$p_j=\mathbb P(N=j)$$. Do đó, $$p_j$$ chính là hệ số của $$z^j$$ trong khai triển của $$G_N(z)$$.

Chuỗi hội tụ tuyệt đối khi $$\lvert z\rvert\le1$$ vì $$\sum_j p_j=1$$. Trong miền $$\lvert z\rvert<1$$, ta có thể lấy đạo hàm từng số hạng. Với $$k=0$$, thay trực tiếp giá trị không vào hàm, ta được $$G_N(0)=p_0$$. Với $$k\ge1$$, lấy đạo hàm bậc $$k$$ của chuỗi. Các số hạng $$p_jz^j$$ với $$j<k$$ mất đi vì bậc của chúng nhỏ hơn $$k$$.

Số hạng $$p_kz^k$$ trở thành hằng số $$k!p_k$$.

Mỗi số hạng với $$j>k$$ vẫn chứa thừa số $$z^{j-k}$$, nên bằng không tại $$z=0$$.

Do đó, thế không vào đạo hàm cho $$G_N^{(k)}(0)=k!p_k$$. Chia hai vế cho $$k!$$, ta được xác suất cần tìm.

</details>

Chẳng hạn, nếu $$G_N(z)=0.2+0.5z+0.3z^2$$ thì $$G_N(0)=0.2$$, $$G_N'(0)=0.5$$ và $$G_N''(0)=0.6$$. Chia giá trị cuối cho $$2!$$, ta được $$\mathbb P(N=2)=0.3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính moment giai thừa từ hàm sinh xác suất)</p>

Cho $$N$$ là biến ngẫu nhiên nhận giá trị nguyên không âm. Với mỗi số nguyên $$k\ge1$$, đặt $$(N)_k=N(N-1)\cdots(N-k+1)$$. Tích này bằng không khi $$N<k$$. Khi đó,

$$
G_N^{(k)}(1^-)=\mathbb E[(N)_k],
$$

trong đó $$G_N^{(k)}(1^-)$$ là giới hạn của $$G_N^{(k)}(z)$$ khi $$z\uparrow1$$. Giới hạn có thể bằng vô hạn. Nếu $$\mathbb E[N^2]<\infty$$ thì

$$
\mathbb E[N]=G_N'(1^-),
\qquad
\operatorname{Var}(N)=G_N''(1^-)+G_N'(1^-)-G_N'(1^-)^2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$0<z<1$$, lấy đạo hàm bậc $$k$$ của chuỗi lũy thừa, ta được

$$
G_N^{(k)}(z)=\sum_{j=k}^{\infty}(j)_k p_j z^{j-k}.
$$

Mỗi số hạng không âm và tăng đến $$(j)_k p_j$$ khi $$z\uparrow1$$. Theo định lý hội tụ đơn điệu, $$G_N^{(k)}(1^-)=\sum_{j\ge k}(j)_k p_j=\mathbb E[(N)_k]$$. Công thức kỳ vọng dùng đẳng thức $$(N)_1=N$$. Công thức phương sai suy ra từ $$N^2=(N)_2+N$$ và $$\operatorname{Var}(N)=\mathbb E[N^2]-\mathbb E[N]^2$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh xác suất của tổng các biến độc lập)</p>

Cho $$N_1,\ldots,N_m$$ là các biến ngẫu nhiên độc lập nhận giá trị nguyên không âm. Với $$S_m=\sum_{j=1}^m N_j$$ và $$\lvert z\rvert\le1$$, ta có

$$
G_{S_m}(z)=\prod_{j=1}^{m}G_{N_j}(z).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đẳng thức $$z^{S_m}=\prod_{j=1}^m z^{N_j}$$ chuyển phép cộng ở số mũ thành phép nhân. Do các số hạng độc lập, kỳ vọng của tích bằng tích các kỳ vọng, nên $$G_{S_m}(z)=\prod_{j=1}^m\mathbb E[z^{N_j}]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh xác suất của tổng có số lượng số hạng ngẫu nhiên)</p>

Cho $$N_1,N_2,\ldots$$ là các biến ngẫu nhiên độc lập cùng phân phối, nhận giá trị nguyên không âm. Cho $$K$$ là một biến ngẫu nhiên nhận giá trị nguyên không âm và độc lập với dãy trên. Với $$S=\sum_{j=1}^K N_j$$, quy ước $$S=0$$ khi $$K=0$$. Khi đó,

$$
G_S(z)=G_K\bigl(G_{N_1}(z)\bigr),\qquad \lvert z\rvert\le1.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên biến cố $$\{K=k\}$$, tổng có đúng $$k$$ số hạng. Vì $$K$$ độc lập với dãy các số hạng, phần đóng góp của biến cố này vào kỳ vọng là $$\mathbb P(K=k)G_{N_1}(z)^k$$ theo công thức cho tổng có số hạng cố định. Cộng theo $$k$$, ta được hàm sinh xác suất của $$K$$ tính tại $$G_{N_1}(z)$$. Phép thế này hợp lệ vì $$\lvert G_{N_1}(z)\rvert\le1$$ khi $$\lvert z\rvert\le1$$.

</details>

<!-- | Phân phối | PGF | Kỳ vọng | Phương sai |
|---|---|---|---|
| Bernoulli $$(p)$$ | $$1-p+pz$$ | $$p$$ | $$p(1-p)$$ |
| Nhị thức $$(n,p)$$ | $$(1-p+pz)^n$$ | $$np$$ | $$np(1-p)$$ |
| Poisson $$(\lambda)$$ | $$e^{\lambda(z-1)}$$ | $$\lambda$$ | $$\lambda$$ |
| Hình học $$(p)$$ trên $$\{0,1,\ldots\}$$ | $$p/[1-(1-p)z]$$ | $$(1-p)/p$$ | $$(1-p)/p^2$$ |

Công thức cho phân phối nhị thức suy ra bằng cách nhân các PGF của các biến Bernoulli độc lập. Với phân phối Poisson, thay hàm khối xác suất vào chuỗi để được $$e^{-\lambda}\sum_{j\ge0}(\lambda z)^j/j!=e^{\lambda(z-1)}$$. Hai moment giai thừa đầu tiên là $$\lambda$$ và $$\lambda^2$$. Công thức cho phân phối hình học suy ra từ tổng cấp số nhân với $$0<p\le1$$, khi biến ngẫu nhiên đếm số lần thất bại trước lần thành công đầu tiên. Tích của hai PGF Poisson là PGF Poisson có tham số bằng tổng hai tham số ban đầu. Do đó, tổng các biến Poisson độc lập vẫn có phân phối Poisson. -->

### Hàm sinh moment (moment generating function, MGF) {#moment-generating-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm sinh moment, ký hiệu MGF)</p>

Với biến ngẫu nhiên nhận giá trị thực $$X$$, đặt $$M_X(t)=\mathbb E[e^{tX}]$$ với $$t$$ thực. Giá trị này có thể bằng $$+\infty$$. Các định lý về đạo hàm và tính duy nhất dưới đây giả sử $$M_X(t)<\infty$$ trên một khoảng mở chứa điểm không.

</div>

Có thể tính kỳ vọng này theo phân phối của $$X$$. Với hàm khối xác suất $$p_X$$ trên tập đếm được $$D$$ hoặc mật độ Lebesgue $$f_X$$, các công thức tương ứng là

$$
M_X(t)=\sum_{x\in D}e^{tx}p_X(x),
\qquad
M_X(t)=\int_{\mathbb R}e^{tx}f_X(x)\,dx.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính moment từ hàm sinh moment)</p>

Cho $$X$$ nhận giá trị thực. Giả sử $$M_X(-\delta)$$ và $$M_X(\delta)$$ hữu hạn với một $$\delta>0$$. Khi đó, mọi moment tuyệt đối của $$X$$ đều hữu hạn. Với mọi số nguyên $$k\ge0$$ và $$\lvert t\rvert<\delta$$,

$$
M_X^{(k)}(t)=\mathbb E[X^k e^{tX}],
\qquad
M_X^{(k)}(0)=\mathbb E[X^k].
$$

Trên cùng khoảng đó, hàm sinh moment có khai triển chuỗi lũy thừa

$$
M_X(t)=\sum_{k=0}^{\infty}\frac{\mathbb E[X^k]}{k!}\,t^k.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ giả thiết tại hai đầu mút, ta có

$$
\mathbb E[e^{\delta\lvert X\rvert}]
\le M_X(\delta)+M_X(-\delta)<\infty.
$$

Trên mỗi đoạn $$\lvert t\rvert\le r<\delta$$ và với mỗi $$k$$, đạo hàm của hàm dưới dấu kỳ vọng thỏa mãn

$$
\left\lvert\frac{d^k}{dt^k}e^{tX}\right\rvert
=\lvert X\rvert^k e^{tX}
\le C_{k,r}e^{\delta\lvert X\rvert},
$$

vì $$u^k e^{-(\delta-r)u}$$ bị chặn trên $$u\ge0$$. Chọn $$t=0$$ cho thấy mọi moment tuyệt đối đều hữu hạn. Cận này cũng cho phép áp dụng định lý hội tụ bị chặn trội khi lấy đạo hàm nhiều lần dưới dấu kỳ vọng. Thế $$t=0$$, thừa số $$e^{tX}$$ bằng $$1$$, nên thu được công thức tính moment.

Để có khai triển chuỗi, viết $$e^{tX}=\sum_{k\ge0}(tX)^k/k!$$. Tổng các trị tuyệt đối của số hạng là $$e^{\lvert t\rvert\lvert X\rvert}\le e^{\delta\lvert X\rvert}$$. Vì cận này khả tích, ta có thể lấy kỳ vọng từng số hạng. Hệ số của $$t^k$$ là $$\mathbb E[X^k]/k!$$. Đạo hàm bậc $$k$$ tại không nhân hệ số đó với $$k!$$, cho ta moment thô $$\mathbb E[X^k]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh moment của phép biến đổi affine)</p>

Đặt $$Y=aX+b$$, trong đó $$a,b$$ là các hằng số thực. Với mọi $$t$$ thực, ta có

$$
M_Y(t)=e^{bt}M_X(at).
$$

Đặc biệt, $$M_Y(t)$$ hữu hạn khi $$M_X(at)$$ hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Viết $$e^{tY}=e^{bt}e^{atX}$$ rồi lấy kỳ vọng. Thừa số $$e^{bt}$$ là một hằng số nên đưa được ra ngoài dấu kỳ vọng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh moment của tổng các biến độc lập)</p>

Cho $$X_1,\ldots,X_n$$ độc lập và đặt $$S_n=\sum_{j=1}^nX_j$$. Tại mỗi $$t$$ thực mà tất cả các hàm sinh moment thành phần đều hữu hạn, ta có

$$
M_{S_n}(t)=\prod_{j=1}^n M_{X_j}(t).
$$

Nếu các biến độc lập và cùng phân phối (independent and identically distributed, IID) thì tích này bằng $$M_{X_1}(t)^n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hàm mũ biến tổng thành tích $$e^{tS_n}=\prod_{j=1}^n e^{tX_j}$$. Các thừa số độc lập, nên kỳ vọng của tích bằng tích các kỳ vọng.

</details>

Với biến ngẫu nhiên $$N$$ nhận giá trị nguyên không âm, $$M_N(t)=G_N(e^t)$$ mỗi khi chuỗi của PGF hội tụ tại $$e^t$$.

**Hàm sinh cumulant** (cumulant generating function) là $$K_X(t)=\log M_X(t)$$, được xác định tại các giá trị thực $$t$$ mà $$M_X(t)<\infty$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính kỳ vọng và phương sai từ hàm sinh cumulant)</p>

Nếu $$M_X$$ hữu hạn trên một khoảng mở chứa không thì

$$
K_X'(0)=\mathbb E[X],
\qquad
K_X''(0)=\operatorname{Var}(X).
$$

Với tổng các biến độc lập, hàm sinh cumulant của tổng bằng tổng các hàm sinh cumulant thành phần tại mọi điểm mà chúng đều hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy đạo hàm của logarit, ta được

$$
K_X'(t)=\frac{M_X'(t)}{M_X(t)},
\qquad
K_X''(t)=\frac{M_X''(t)}{M_X(t)}-\left(\frac{M_X'(t)}{M_X(t)}\right)^2.
$$

Tại không, ta có $$M_X(0)=1$$, $$M_X'(0)=\mathbb E[X]$$ và $$M_X''(0)=\mathbb E[X^2]$$. Vì vậy, đạo hàm bậc hai tại không bằng $$\mathbb E[X^2]-\mathbb E[X]^2=\operatorname{Var}(X)$$. Với các số hạng độc lập, lấy logarit của tích các hàm sinh moment cho ta tổng các hàm sinh cumulant.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính duy nhất của phân phối từ hàm sinh moment)</p>

Nếu $$M_X(t)=M_Y(t)<\infty$$ trên một khoảng mở chứa không thì $$X$$ và $$Y$$ có cùng phân phối.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$\delta>0$$ sao cho hai hàm sinh moment đều hữu hạn tại $$-\delta$$ và $$\delta$$. Các hàm mở rộng sang biến phức $$z\mapsto\mathbb E[e^{zX}]$$ và $$z\mapsto\mathbb E[e^{zY}]$$ giải tích trên dải $$\lvert\operatorname{Re}z\rvert<\delta$$ nhờ cận mũ khả tích trên mỗi miền con compact. Hai hàm trùng nhau trên một khoảng thực chứa không, nên định lý đồng nhất cho thấy chúng trùng nhau trên toàn bộ dải. Thế $$z=it$$, ta được hai hàm đặc trưng bằng nhau với mọi $$t$$ thực. Định lý duy nhất của hàm đặc trưng suy ra hai phân phối bằng nhau. Xem phần [Hàm đặc trưng và cách xác định phân phối]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

</details>

Với biến ngẫu nhiên có phân phối mũ (exponential distribution) với tham số tốc độ $$\lambda>0$$, tích phân theo mật độ cho

$$
M_X(t)=\lambda\int_0^\infty e^{-(\lambda-t)x}\,dx
=\frac{\lambda}{\lambda-t}\qquad (t<\lambda).
$$

Lấy đạo hàm, ta được $$M_X'(t)=\lambda/(\lambda-t)^2$$ và $$M_X''(t)=2\lambda/(\lambda-t)^3$$. Thế $$t=0$$, ta có $$\mathbb E[X]=1/\lambda$$ và $$\mathbb E[X^2]=2/\lambda^2$$. Do đó, $$\operatorname{Var}(X)=1/\lambda^2$$.

Cho $$X\sim\mathcal N(m,\sigma^2)$$ với $$\sigma>0$$. Viết $$X=m+\sigma Z$$, trong đó $$Z$$ có phân phối chuẩn tắc (standard normal distribution). Hoàn thành bình phương bằng đẳng thức $$\sigma tz-z^2/2=-(z-\sigma t)^2/2+\sigma^2t^2/2$$, ta đưa tích phân về tích phân của một mật độ chuẩn dịch chuyển và thu được $$M_X(t)=\exp(mt+\sigma^2t^2/2)$$ với mọi $$t$$ thực.

Một biến ngẫu nhiên có thể có moment hữu hạn ở mọi bậc nguyên mà hàm sinh moment không hữu hạn trên bất kỳ khoảng mở nào chứa không. Chẳng hạn, cho $$X=e^Z$$ với $$Z$$ có phân phối chuẩn tắc. Khi đó, $$\mathbb E[X^k]=\mathbb E[e^{kZ}]=e^{k^2/2}$$. Với mọi $$t>0$$, hàm dưới dấu tích phân khi tính $$\mathbb E[e^{tX}]$$ tỉ lệ với $$\exp(te^z-z^2/2)$$. Biểu thức này lớn hơn một hằng số dương khi $$z$$ đủ lớn. Do đó, $$M_X(t)=+\infty$$ với mọi $$t>0$$.

### Hàm đặc trưng (characteristic function) và cách xác định phân phối {#characteristic-functions-and-identification-of-laws}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đặc trưng)</p>

Với biến ngẫu nhiên nhận giá trị thực $$X$$, ta định nghĩa

$$
\varphi_X(t)=\mathbb E[e^{itX}]
=\mathbb E[\cos(tX)]+i\,\mathbb E[\sin(tX)],
\qquad t\in\mathbb R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất cơ bản của hàm đặc trưng)</p>

Mọi biến ngẫu nhiên nhận giá trị thực đều có hàm đặc trưng. Hàm này liên tục đều (uniformly continuous) trên $$\mathbb R$$ và thỏa mãn

$$
\varphi_X(0)=1,\qquad
\lvert\varphi_X(t)\rvert\le1,\qquad
\varphi_X(-t)=\overline{\varphi_X(t)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Kỳ vọng luôn tồn tại vì $$\lvert e^{itX}\rvert=1$$. Thế $$t=0$$ cho đẳng thức thứ nhất. Bất đẳng thức tam giác (triangle inequality) cho cận về môđun, còn $$e^{-itX}=\overline{e^{itX}}$$ cho tính đối xứng liên hợp. Để chứng minh tính liên tục đều (uniform continuity), dùng đánh giá

$$
\sup_{t\in\mathbb R}\lvert\varphi_X(t+h)-\varphi_X(t)\rvert
\le \mathbb E[\lvert e^{ihX}-1\rvert]\longrightarrow0
$$

khi $$h\to0$$ theo định lý hội tụ bị chặn trội, vì $$\lvert e^{ihX}-1\rvert\le2$$.

</details>

Nếu $$X$$ có mật độ Lebesgue $$f_X$$ thì lấy kỳ vọng theo phân phối cho $$\varphi_X(t)=\int_{\mathbb R}e^{itx}f_X(x)\,dx$$. Nếu $$X$$ rời rạc, công thức trở thành $$\sum_x e^{itx}\mathbb P(X=x)$$, với tổng lấy trên các giá trị có xác suất dương.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính moment từ hàm đặc trưng)</p>

Cho $$k\ge1$$ là một số nguyên. Nếu $$\mathbb E[\lvert X\rvert^k]<\infty$$ thì $$\varphi_X$$ có đạo hàm liên tục (continuous function) đến bậc $$k$$. Với mọi $$0\le j\le k$$, ta có

$$
\varphi_X^{(j)}(t)=\mathbb E[(iX)^j e^{itX}],
\qquad
\mathbb E[X^j]=i^{-j}\varphi_X^{(j)}(0).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi lần lấy đạo hàm, hàm dưới dấu kỳ vọng có thêm thừa số $$iX$$. Với $$1\le j\le k$$, trị tuyệt đối của thương sai phân khi lấy đạo hàm của biểu thức bậc $$j-1$$ bị chặn bởi $$\lvert X\rvert^j$$, vì $$\lvert e^{ihX}-1\rvert\le\lvert hX\rvert$$. Cận này khả tích theo giả thiết về moment. Định lý hội tụ bị chặn trội cho phép lấy từng đạo hàm và cũng cho tính liên tục của đạo hàm thu được. Tại $$t=0$$, ta có $$e^{itX}=1$$, nên đạo hàm bằng $$i^j\mathbb E[X^j]$$.

</details>

Chẳng hạn, nếu $$X$$ nhận hai giá trị $$-1$$ và $$1$$ với xác suất bằng nhau thì $$\varphi_X(t)=(e^{-it}+e^{it})/2=\cos t$$. Do đó, $$\mathbb E[X]=\varphi_X'(0)/i=0$$ và $$\mathbb E[X^2]=-\varphi_X''(0)=1$$, suy ra $$\operatorname{Var}(X)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm đặc trưng của phép biến đổi affine)</p>

Nếu $$Y=aX+b$$ với $$a,b$$ là các hằng số thực thì với mọi $$t$$ thực,

$$
\varphi_Y(t)=e^{itb}\varphi_X(at).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$e^{it(aX+b)}=e^{itb}e^{i(at)X}$$, lấy kỳ vọng hai vế cho công thức cần chứng minh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm đặc trưng của tổng các biến độc lập)</p>

Cho $$X_1,\ldots,X_n$$ độc lập và đặt $$S_n=\sum_{j=1}^nX_j$$. Với mọi $$t$$ thực, ta có

$$
\varphi_{S_n}(t)=\prod_{j=1}^n\varphi_{X_j}(t).
$$

Nếu các biến còn cùng phân phối thì công thức rút gọn thành $$\varphi_{S_n}(t)=\varphi_{X_1}(t)^n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Viết $$e^{itS_n}=\prod_{j=1}^n e^{itX_j}$$. Các thừa số bị chặn và độc lập, nên kỳ vọng của tích bằng tích các kỳ vọng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính duy nhất của phân phối từ hàm đặc trưng)</p>

Nếu $$\varphi_X(t)=\varphi_Y(t)$$ với mọi $$t$$ thực thì $$X$$ và $$Y$$ có cùng phân phối.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy biến chuẩn tắc $$Z$$ độc lập với $$X$$ và $$Y$$, rồi chọn $$s>0$$. Tính theo từng giá trị của $$X$$ cho thấy $$X+sZ$$ có mật độ $$f_{X,s}(x)=\mathbb E[g_s(x-X)]$$, trong đó $$g_s$$ là mật độ của $$sZ$$. Công thức Fourier cho mật độ Gauss là

$$
g_s(y)=\frac{1}{2\pi}\int_{\mathbb R}e^{-ity}e^{-s^2t^2/2}\,dt.
$$

Vì $$e^{-s^2t^2/2}$$ khả tích, định lý Fubini cho $$f_{X,s}(x)=(2\pi)^{-1}\int e^{-itx}e^{-s^2t^2/2}\varphi_X(t)\,dt$$. Tính tương tự với $$Y$$ cho cùng mật độ khi hai hàm đặc trưng trùng nhau. Với mọi hàm liên tục bị chặn $$h$$, cho $$s\downarrow0$$ trong đẳng thức $$\mathbb E[h(X+sZ)]=\mathbb E[h(Y+sZ)]$$ và áp dụng định lý hội tụ bị chặn trội. Hai phân phối ban đầu cho cùng kỳ vọng đối với mọi hàm liên tục bị chặn, nên chúng trùng nhau.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đặc trưng đồng thời)</p>

Cho cặp biến ngẫu nhiên nhận giá trị thực $$(X,Y)$$ trên cùng một không gian xác suất. Hàm đặc trưng đồng thời (joint characteristic function) của cặp này là

$$
\varphi_{X,Y}(s,t)=\mathbb E[e^{i(sX+tY)}],
\qquad (s,t)\in\mathbb R^2.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm đặc trưng đồng thời và tính độc lập)</p>

Hàm đặc trưng đồng thời xác định duy nhất phân phối đồng thời và thỏa mãn

$$
\varphi_X(t)=\varphi_{X,Y}(t,0),\qquad
\varphi_Y(t)=\varphi_{X,Y}(0,t),\qquad
\varphi_{aX+bY}(t)=\varphi_{X,Y}(at,bt).
$$

Hai biến $$X,Y$$ độc lập khi và chỉ khi $$\varphi_{X,Y}(s,t)=\varphi_X(s)\varphi_Y(t)$$ với mọi $$(s,t)\in\mathbb R^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Thay các đối số tương ứng vào hàm đặc trưng đồng thời, ta được các công thức cho phân phối biên (marginal distribution) và tổ hợp tuyến tính. Để chứng minh tính duy nhất, mở rộng lập luận làm trơn bằng nhiễu Gauss sang $$\mathbb R^2$$, dùng nhiễu độc lập ở hai tọa độ. Mật độ làm trơn và công thức Fourier của nó đều là tích của các biểu thức một chiều. Theo Fubini, nếu hai hàm đặc trưng đồng thời bằng nhau thì hai phân phối sau khi làm trơn cũng bằng nhau. Cho độ lớn của nhiễu tiến về không, ta thấy mọi hàm liên tục bị chặn đều có cùng kỳ vọng dưới hai phân phối ban đầu.

Nếu $$X,Y$$ độc lập thì kỳ vọng của $$e^{isX}e^{itY}$$ tách thành tích. Ngược lại, nếu tính chất này đúng với mọi cặp đối số, hàm đặc trưng đồng thời trùng với hàm đặc trưng của tích hai phân phối biên. Theo tính duy nhất, phân phối đồng thời bằng tích hai phân phối biên, nên hai biến độc lập.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý liên tục Lévy)</p>

Nếu $$X_n\xrightarrow{d}X$$ thì $$\varphi_{X_n}(t)\to\varphi_X(t)$$ với mọi $$t$$ thực. Ngược lại, giả sử $$\varphi_{X_n}(t)\to\varphi(t)$$ với mọi $$t$$ thực và $$\varphi$$ liên tục tại không. Khi đó, $$\varphi$$ là hàm đặc trưng của một phân phối xác suất và các phân phối của $$X_n$$ hội tụ yếu (weak convergence) đến phân phối đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ở chiều thuận, dùng tiêu chuẩn hội tụ yếu theo các hàm liên tục bị chặn cho $$\cos(tx)$$ và $$\sin(tx)$$. Xem [Các tiêu chuẩn tương đương của hội tụ yếu]({{ '/vi/writing/probability/convergence-of-random-variables/#equivalent-tests-for-weak-convergence' | relative_url }}).

Ở chiều ngược lại, đặt $$\varphi_n=\varphi_{X_n}$$. Với $$h>0$$, lấy tích phân phần thực của các hàm đặc trưng trên $$[-h,h]$$. Theo Fubini,

$$
\frac{1}{2h}\int_{-h}^{h}(1-\operatorname{Re}\varphi_n(t))\,dt
=\mathbb E\left[1-\frac{\sin(hX_n)}{hX_n}\right],
$$

trong đó $$\sin u/u$$ được quy ước bằng $$1$$ tại $$u=0$$. Hàm dưới dấu kỳ vọng không âm và có giá trị ít nhất $$1/2$$ trên biến cố $$\{\lvert X_n\rvert\ge2/h\}$$. Do đó,

$$
\mathbb P(\lvert X_n\rvert\ge2/h)
\le\frac1h\int_{-h}^{h}(1-\operatorname{Re}\varphi_n(t))\,dt.
$$

Giữ $$h$$ cố định. Hội tụ điểm (pointwise convergence) và định lý hội tụ bị chặn trội cho phép lấy giới hạn ở vế phải. Vì $$\varphi(0)=1$$ và $$\varphi$$ liên tục tại không, cận thu được tiến về không khi $$h\downarrow0$$. Tăng ngưỡng chặn $$\lvert X_n\rvert$$ để bao quát thêm hữu hạn phân phối đầu dãy, ta suy ra dãy phân phối có tính chặt.

Theo định lý chọn Helly, từ mỗi dãy con của dãy phân phối chặt này, có thể trích một dãy con hội tụ yếu về một phân phối xác suất. Theo chiều thuận, hàm đặc trưng của mọi giới hạn như vậy đều bằng $$\varphi$$. Tính duy nhất cho thấy mọi giới hạn dãy con đều là cùng một phân phối, nên cả dãy hội tụ yếu đến phân phối đó.

</details>

Định lý liên tục Lévy cho phép suy ra hội tụ theo phân phối (convergence in distribution) từ sự hội tụ của các hàm đặc trưng khi giới hạn liên tục tại không. Đây là bước dùng trong các chứng minh định lý giới hạn trung tâm bằng hàm đặc trưng.

## Các bất đẳng thức xác suất {#probability-inequalities}

Các bất đẳng thức dưới đây chặn xác suất của độ lệch lớn bằng những đại lượng như kỳ vọng, phương sai hoặc độ rộng miền giá trị của từng số hạng. Ta bắt đầu với cận cho một biến ngẫu nhiên không âm, rồi áp dụng cận đó cho lũy thừa và hàm mũ của độ lệch.

### Bất đẳng thức Markov (Markov's inequality) {#markovs-inequality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Markov)</p>

Nếu $$Z\ge0$$ a.s., $$\mathbb E[Z]<\infty$$ và $$t>0$$ thì

$$
\mathbb P(Z\ge t)\le\frac{\mathbb E[Z]}{t}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên biến cố $$\{Z\ge t\}$$, ta có $$t\le Z$$. Trên phần bù của biến cố đó, $$0\le Z$$ a.s. Do đó,

$$
t\mathbf 1_{\{Z\ge t\}}\le Z\quad\text{almost surely}.
$$

Lấy kỳ vọng cho $$t\mathbb P(Z\ge t)\le\mathbb E[Z]$$. Chia hai vế cho $$t$$, ta được bất đẳng thức cần chứng minh.

</details>

Cho $$X$$ nhận giá trị thực và cố định $$c\in\mathbb R$$. Áp dụng Markov cho $$Z=\lvert X-c\rvert^p$$ với $$p>0$$ và $$\mathbb E[\lvert X-c\rvert^p]<\infty$$. Với $$\varepsilon>0$$, ta được

$$
\mathbb P(\lvert X-c\rvert\ge\varepsilon)
=\mathbb P(Z\ge\varepsilon^p)
\le\frac{\mathbb E[\lvert X-c\rvert^p]}{\varepsilon^p}.
$$

Tổng quát hơn, nếu $$g$$ không âm và không giảm, $$g(t)>0$$ và $$\mathbb E[g(X)]<\infty$$, thì $$\{X\ge t\}\subseteq\{g(X)\ge g(t)\}$$. Áp dụng Markov cho $$g(X)$$, ta chặn được xác suất của biến cố thứ nhất bởi $$\mathbb E[g(X)]/g(t)$$. Chọn $$g(x)=e^{sx}$$ với $$s>0$$ cho cận Markov dạng mũ

$$
\mathbb P(X\ge t)\le e^{-st}M_X(s).
$$

Lấy cận dưới đúng trên các $$s$$ dương mà hàm sinh moment hữu hạn, ta được cận Chernoff. Bất đẳng thức Hoeffding dùng cách này cho tổng các biến bị chặn sau khi trừ kỳ vọng, kết hợp với một cận tường minh của từng hàm sinh moment.

### Bất đẳng thức Chebyshev (Chebyshev's inequality) {#chebyshevs-inequality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Chebyshev)</p>

Nếu $$\mathbb E[X^2]<\infty$$ và $$\mu=\mathbb E[X]$$ thì với mọi $$\varepsilon>0$$,

$$
\mathbb P(\lvert X-\mu\rvert\ge\varepsilon)
\le\frac{\operatorname{Var}(X)}{\varepsilon^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Dùng hệ quả của bất đẳng thức Markov với $$c=\mu$$ và $$p=2$$. Tử số của cận là $$\mathbb E[(X-\mu)^2]=\operatorname{Var}(X)$$.

</details>

Khi $$\sigma_X>0$$, chọn $$\varepsilon=k\sigma_X$$ để được $$\mathbb P(\lvert X-\mu\rvert\ge k\sigma_X)\le1/k^2$$ với $$k>0$$. Với $$k\ge1$$, cận có thể đạt được. Xét biến ngẫu nhiên có kỳ vọng bằng không, gán xác suất $$1/(2k^2)$$ cho mỗi giá trị $$-k$$ và $$k$$, rồi gán phần xác suất còn lại cho giá trị không. Phương sai của biến này bằng $$1$$ và xác suất để độ lệch tuyệt đối ít nhất bằng $$k$$ là $$1/k^2$$.

Cho $$X_1,\ldots,X_n$$ là các quan sát độc lập có cùng kỳ vọng $$\mu$$ và phương sai $$\sigma^2<\infty$$. Đặt $$M_n=n^{-1}\sum_{i=1}^n X_i$$. Do tính độc lập (independence), hiệp phương sai giữa hai quan sát khác nhau bằng không. Vì vậy,

$$
\mathbb E[M_n]=\mu,\qquad
\operatorname{Var}(M_n)=\frac{\sigma^2}{n},\qquad
\mathbb P(\lvert M_n-\mu\rvert\ge\varepsilon)
\le\frac{\sigma^2}{n\varepsilon^2}.
$$

### Bất đẳng thức Hoeffding (Hoeffding's inequality) {#hoeffdings-inequality}

Với biến ngẫu nhiên bị chặn, ta có thể áp dụng bất đẳng thức Markov cho hàm mũ của độ lệch. Bổ đề dưới đây chặn kỳ vọng của hàm mũ đó theo độ rộng của khoảng chứa biến ngẫu nhiên.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Bổ đề</span> (Bổ đề Hoeffding)</p>

Nếu $$a\le X\le b$$ a.s. thì với mọi $$s\in\mathbb R$$,

$$
\mathbb E[e^{s(X-\mathbb E[X])}]
\le \exp\left(\frac{s^2(b-a)^2}{8}\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$a=b$$, biến sau khi trừ kỳ vọng bằng không a.s. và cả hai vế đều bằng $$1$$. Nếu $$a<b$$, đặt $$Y=(X-a)/(b-a)$$, $$q=\mathbb E[Y]$$ và $$u=s(b-a)$$. Khi đó, $$0\le Y\le1$$ a.s. và $$s(X-\mathbb E[X])=u(Y-q)$$.

Tính lồi của $$y\mapsto e^{uy}$$ trên $$[0,1]$$ cho $$e^{uY}\le(1-Y)+Ye^u$$. Lấy kỳ vọng rồi nhân với $$e^{-uq}$$, ta được

$$
\mathbb E[e^{u(Y-q)}]\le e^{-uq}(1-q+qe^u).
$$

Đặt $$h(u)=\log(1-q+qe^u)-uq$$ và $$r(u)=qe^u/(1-q+qe^u)$$. Ta có $$h(0)=h'(0)=0$$ và

$$
h''(u)=r(u)(1-r(u))\le\frac14
$$

vì $$r(u)\in[0,1]$$. Khai triển Taylor tại $$0$$ cho $$h(u)\le u^2/8$$. Lấy hàm mũ hai vế rồi thay $$u=s(b-a)$$, ta được cận cần chứng minh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Hoeffding)</p>

Cho $$X_1,\ldots,X_n$$ độc lập và thỏa $$a_i\le X_i\le b_i$$ a.s., trong đó $$a_i,b_i$$ là các cận cố định. Đặt $$S_n=\sum_{i=1}^n X_i$$ và $$V=\sum_{i=1}^n(b_i-a_i)^2$$. Nếu $$V>0$$ thì với mọi $$t>0$$,

$$
\begin{aligned}
\mathbb P(S_n-\mathbb E[S_n]\ge t)
&\le \exp\left(-\frac{2t^2}{V}\right),\\
\mathbb P(\lvert S_n-\mathbb E[S_n]\rvert\ge t)
&\le 2\exp\left(-\frac{2t^2}{V}\right).
\end{aligned}
$$

Nếu $$V=0$$ thì $$S_n$$ là hằng số a.s. và với mỗi $$t>0$$, cả hai xác suất đuôi đều bằng không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$s>0$$, áp dụng bất đẳng thức Markov cho $$e^{s(S_n-\mathbb E[S_n])}$$, ta có

$$
\mathbb P(S_n-\mathbb E[S_n]\ge t)
\le e^{-st}\,\mathbb E[e^{s(S_n-\mathbb E[S_n])}].
$$

Tính độc lập cho phép tách kỳ vọng của tích thành tích các kỳ vọng. Áp dụng bổ đề Hoeffding cho từng thừa số, ta được

$$
\mathbb E[e^{s(S_n-\mathbb E[S_n])}]
=\prod_{i=1}^n\mathbb E[e^{s(X_i-\mathbb E[X_i])}]
\le \exp\left(\frac{s^2V}{8}\right).
$$

Số mũ ở vế phải là $$-st+s^2V/8$$ và đạo hàm theo $$s$$ là $$-t+sV/4$$. Trên miền $$s>0$$, số mũ đạt giá trị nhỏ nhất tại $$s=4t/V$$. Thế giá trị này vào, ta được $$-2t^2/V$$.

Áp dụng cận đuôi trên cho các biến $$-X_i$$, có độ rộng khoảng giá trị vẫn bằng $$b_i-a_i$$, để chặn $$\mathbb P(S_n-\mathbb E[S_n]\le-t)$$ bởi cùng một đại lượng. Cộng hai cận cho hai phía, ta được bất đẳng thức hai phía.

</details>

### Từ cận độ lệch đến sự hội tụ {#from-deviation-bounds-to-convergence}

Giả sử $$X_1,X_2,\ldots$$ độc lập, cùng phân phối và nhận giá trị trong $$[a,b]$$ a.s., với $$a<b$$ và kỳ vọng chung $$\mu$$. Đặt $$M_n=n^{-1}\sum_{i=1}^n X_i$$ rồi chọn $$t=n\varepsilon$$ và $$V=n(b-a)^2$$ trong bất đẳng thức Hoeffding. Khi đó,

$$
\mathbb P(\lvert M_n-\mu\rvert\ge\varepsilon)
\le 2\exp\left(-\frac{2n\varepsilon^2}{(b-a)^2}\right).
$$

Với các quan sát Bernoulli có xác suất thành công $$p$$, $$M_n$$ là tỉ lệ thành công quan sát được. Bất đẳng thức Chebyshev chặn $$\mathbb P(\lvert M_n-p\rvert\ge\varepsilon)$$ bởi $$p(1-p)/(n\varepsilon^2)$$, còn bất đẳng thức Hoeffding cho cận $$2e^{-2n\varepsilon^2}$$. Với mỗi $$\varepsilon>0$$ cố định, cả hai cận đều tiến về không khi $$n\to\infty$$. Theo định nghĩa, trung bình mẫu (sample mean) hội tụ theo xác suất về $$p$$. Xem cách dạng hội tụ này liên hệ với hội tụ theo trung bình (convergence in mean), hội tụ a.s. và hội tụ theo phân phối trong bài [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/' | relative_url }}).

## Tài liệu tham khảo {#references}

- Hoeffding, W. (1963). [Probability inequalities for sums of bounded random variables](https://doi.org/10.1080/01621459.1963.10500830). *Journal of the American Statistical Association*, 58(301), 13–30.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
