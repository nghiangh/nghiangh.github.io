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

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất. Mọi biến ngẫu nhiên đều nhận giá trị thực nếu không có lưu ý khác. Ký hiệu $$\mu_X=\mathbb P\circ X^{-1}$$ là phân phối của $$X$$, $$F_X(x)=\mathbb P(X\le x)$$ là hàm phân phối tích lũy của nó và $$\mathbf 1_A$$ là hàm chỉ thị của biến cố $$A$$.

## Kỳ vọng dưới dạng tích phân Lebesgue {#expectation-as-a-lebesgue-integral}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng và tính khả tích)</p>

Nếu $$X\ge0$$ hầu chắc chắn, kỳ vọng của nó là [tích phân Lebesgue]{{ '/vi/writing/probability/lebesgue-integral/' | relative_url }} $$\mathbb E[X]=\int_\Omega X\,d\mathbb P\in[0,\infty]$$. Với biến nhận giá trị có dấu, đặt $$X^+=\max(X,0)$$ và $$X^-=\max(-X,0)$$. Định nghĩa

$$
\mathbb E[X]=\mathbb E[X^+]-\mathbb E[X^-]
$$

khi ít nhất một trong hai số hạng hữu hạn. Nếu cả hai số hạng đều vô hạn thì kỳ vọng không xác định. Kỳ vọng là số thực hữu hạn khi và chỉ khi $$\mathbb E[\lvert X\rvert]<\infty$$. Khi đó $$X\in L^1(\mathbb P)$$, và kỳ vọng còn được gọi là trung bình của biến ngẫu nhiên.

</div>

Việc xây dựng diễn ra trong ba bước:

1. Đối với $$A\in\mathcal F$$, đặt $$\mathbb E[\mathbf 1_A]=\mathbb P(A)$$. Đối với biến đơn giản không âm $$S=\sum_{j=1}^{m}a_j\mathbf 1_{A_j}$$ trên các biến cố rời nhau, đặt $$\mathbb E[S]=\sum_{j=1}^{m}a_j\mathbb P(A_j)$$.
2. Với $$X$$ không âm, lấy supremum của $$\mathbb E[S]$$ trên tất cả các hàm đơn giản $$S$$ thỏa mãn $$0\le S\le X$$. Một dãy hàm đơn giản tăng xấp xỉ $$S_n\uparrow X$$ cho $$\mathbb E[X]=\lim_n\mathbb E[S_n]$$.
3. Với biến nhận giá trị có dấu, dùng $$X=X^+-X^-$$ và $$\lvert X\rvert=X^++X^-$$. Đẳng thức thứ hai cho thấy kỳ vọng hữu hạn đòi hỏi cả hai phần đều khả tích.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính tuyến tính, thứ tự và dấu bằng)</p>

Đối với các biến khả tích $$X,Y$$ và $$a,b\in\mathbb R$$,

$$
\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y],
\qquad
\lvert\mathbb E[X]\rvert\le\mathbb E[\lvert X\rvert].
$$

Nếu $$X\le Y$$ hầu chắc chắn thì $$\mathbb E[X]\le\mathbb E[Y]$$. Theo giả định thứ tự này, sự bằng nhau của các kỳ vọng thực hiện chính xác khi $$X=Y$$ hầu chắc chắn. Những kỳ vọng chỉ phụ thuộc vào lớp tương đương hầu chắc chắn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự khả tích của $$aX+bY$$ theo sau từ $$\lvert aX+bY\rvert\le\lvert a\rvert\lvert X\rvert+\lvert b\rvert\lvert Y\rvert$$. Sự khả tích Lebesgue mang lại tính tuyến tính. Sử dụng tính đơn giản của tích phân cho $$-\lvert X\rvert\le X\le\lvert X\rvert$$ để có bị chặn giá trị tuyệt đối.

Nếu $$Z\ge0$$ và $$\mathbb E[Z]=0$$, thì $$Z\ge m^{-1}\mathbf 1_{\{Z\ge1/m\}}$$ cho mỗi số nguyên $$m\ge1$$. Do đó là $$\mathbb P(Z\ge1/m)=0$$. Đoàn hợp nhất của họ là $$\{Z>0\}$$, nên $$Z=0$$ hầu chắc chắn.

Lấy tiêu chí kỳ vọng không đối với biến không âm cho $$Z=Y-X$$ để đạt được tiêu chuẩn bình đẳng. Các tích hợp của các biến đồng ý hầu chắc chắn là bằng nhau bởi vì sửa đổi một tích phân trên một sự kiện không có để lại tích hợp không thay đổi.

</details>

Ví dụ, nếu $$X$$ có mật độ Cauchy tiêu chuẩn là $$[\pi(1+x^2)]^{-1}$$, thì $$\int_0^\infty x/[\pi(1+x^2)]\,dx=\infty$$, do đó cả $$\mathbb E[X^+]$$ và $$\mathbb E[X^-]$$ đều vô hạn. Các khả tích trên mỗi khoảng đối xứng $$[-R,R]$$ là không, trong khi kỳ vọng là không xác định. Nếu một $$X$$ khả tích có cùng phân phối với $$-X$$, đối xứng sẽ mang lại $$\mathbb E[X]=-\mathbb E[X]=0$$.

## Tính kỳ vọng từ phân phối {#computing-expectation-from-a-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích phân theo phân phối của biến ngẫu nhiên)</p>

Nếu $$h$$ là Borel đo được và $$h(X)\ge0$$ hầu chắc chắn hoặc $$\mathbb E[\lvert h(X)\rvert]<\infty$$, thì

$$
\mathbb E[h(X)]
=\int_{\mathbb R}h(x)\,\mu_X(dx)
=\int_{\mathbb R}h(x)\,dF_X(x).
$$

Nếu $$X$$ có một tập giá đếm được $$D$$ với PMF $$p_X$$, tích phân là $$\sum_{x\in D}h(x)p_X(x)$$. Nếu $$X$$ có mật độ Lebesgue $$f_X$$, nó là $$\int_{\mathbb R}h(x)f_X(x)\,dx$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$h=\mathbf 1_B$$, cả hai bên đều bằng $$\mathbb P(X\in B)$$ theo định nghĩa của phân phối ảnh. Hình tuyến tính hữu hạn cho nhận dạng cho đơn giản không âm $$h$$. Sự tiếp cận đơn giản ngày càng tăng và sự hội tụ đơn điệu cung cấp trường hợp không âm. Đưa vào trường hợp này cho $$h^+$$ và $$h^-$$ và trừ khi $$h(X)$$ khả tích. Các công thức tổng và PDF sử dụng mật độ $$\mu_X$$ đối với độ đo đếm trên $$D$$ hoặc đo Lebesgue, tương ứng.

</details>

Sự đồng tính này cũng áp dụng cho các biến ngẫu nhiên được phân phối đồng thời: khả tích $$h(x,y)$$ đối với phân phối đồng thời $$\mu_{X,Y}$$. Nếu $$X,Y$$ là độc lập, phân phối này là $$\mu_X\otimes\mu_Y$$. Đối với các khả tích $$u(X)$$ và $$v(Y)$$, Tonelli đầu tiên đưa ra $$\mathbb E[\lvert u(X)v(Y)\rvert]=\mathbb E[\lvert u(X)\rvert]\mathbb E[\lvert v(Y)\rvert]<\infty$$. Fubini sau đó cho $$\mathbb E[u(X)v(Y)]=\mathbb E[u(X)]\mathbb E[v(Y)]$$.

### Công thức xác suất đuôi và mômen {#tail-formulas-and-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Kết hợp đuôi và tổng đuôi)</p>

Đối với $$X\ge0$$ và $$r>0$$,

$$
\mathbb E[X^r]=r\int_0^\infty t^{r-1}\mathbb P(X>t)\,dt.
$$

Đối với một bộ phận được hợp nhất ký $$X$$,

$$
\mathbb E[X]=\int_0^\infty\mathbb P(X>t)\,dt
-\int_0^\infty\mathbb P(X<-t)\,dt.
$$

Nếu $$N$$ lấy các giá trị trong $$\{0,1,\ldots\}$$, thì

$$
\mathbb E[N^r]=\sum_{k=0}^{\infty}\bigl((k+1)^r-k^r\bigr)\mathbb P(N>k).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$x\ge0$$, $$x^r=\int_0^\infty r t^{r-1}\mathbf 1_{\{x>t\}}\,dt$$. Thay thế $$X$$ cho $$x$$ và áp dụng Tonelli để thay đổi hai tích hợp không âm.

Sử dụng kết quả với $$r=1$$ đến $$X^+$$ và $$X^-$$. Đối với $$t\ge0$$, các biến cố đuôi tương ứng là $$\{X>t\}$$ và $$\{X<-t\}$$.

Đối với một số nguyên $$n\ge0$$, tổng số $$((k+1)^r-k^r)\mathbf 1_{\{n>k\}}$$ trên $$k\ge0$$ kính thiên văn là $$n^r$$. Hãy lấy kỳ vọng bằng cách sử dụng sự hội tụ đơn giản của các tổng phụ không âm.

</details>

Các mômen **thô** và **trung tâm** của trật tự số nguyên $$k$$ là $$m_k=\mathbb E[X^k]$$ và $$c_k=\mathbb E[(X-\mathbb E[X])^k]$$ khi mômen tuyệt đối của trật tự đó là hữu hạn. Trên không gian xác suất, Jensen áp dụng cho $$t\mapsto t^{q/p}$$ cho $$1\le q\le p$$ đưa ra $$\lVert X\rVert_q\le\lVert X\rVert_p$$. Do đó, một mômen tuyệt đối cao hơn hữu hạn cũng đảm bảo tính hữu hạn của các mômen nguyên chất và trung tâm thấp hơn. Nếu $$N$$ là hình học trên $$\{1,2,\ldots\}$$ với xác suất thành công $$p\in(0,1]$$, thì $$\mathbb P(N>k)=(1-p)^k$$ và trường hợp $$r=1$$ của tổng đuôi sẽ đưa ra $$\mathbb E[N]=1/p$$. Nếu $$X$$ có đuôi Pareto $$\mathbb P(X>t)=t^{-\alpha}$$ cho $$t\ge1$$ và $$\mathbb P(X\ge1)=1$$, thì $$\mathbb E[X^r]=\alpha/(\alpha-r)$$ cho $$0<r<\alpha$$ và là vô hạn cho $$r\ge\alpha$$.

### Biểu diễn bằng hàm phân vị {#quantile-representation}

Đối với $$0<u<1$$, hãy cho $$Q_X(u)=\inf\{x:F_X(x)\ge u\}$$. Sự liên tục và đơn vị của $$F_X$$ chính xác cho $$Q_X(u)\le x$$ khi $$u\le F_X(x)$$. Do đó nếu $$U$$ là đồng nhất trên $$(0,1)$$, $$\mathbb P(Q_X(U)\le x)=F_X(x)$$. Định phân phối về danh tính cho

$$
\mathbb E[h(X)]=\int_0^1 h(Q_X(u))\,du
$$

theo các giả định tương tự như trên. Công thức này hoạt động cho các phân phối riêng biệt, liên tục và hỗn hợp.

## Đổi thứ tự giữa kỳ vọng với giới hạn, tổng và tích phân {#passing-expectation-through-limits-sums-and-integrals}

Tất cả các giới hạn và bất đẳng thức trong các tuyên bố sau có thể đúng hầu chắc chắn. Các chứng minh là kết quả tích hợp Lebesgue tương ứng được áp dụng cho $$\mathbb P$$. Xem [Lebesgue toàn bộ]({{ '/vi/writing/probability/lebesgue-integral/#interchanging-limits-sums-and-integrals' | relative_url }}) cho các chứng minh lý thuyết đo lường của họ.

| Kết quả | Giả thiết | Kết luận |
|---|---|---|
| Hội tụ đơn điệu | $$0\le X_n\uparrow X$$ | $$\mathbb E[X_n]\uparrow\mathbb E[X]$$, cho phép vô hạn |
| Bổ đề Fatou | $$X_n\ge0$$ | $$\mathbb E[\liminf_n X_n]\le\liminf_n\mathbb E[X_n]$$ |
| Sự hội tụ bị chặn trội | $$X_n\to X$$ và $$\lvert X_n\rvert\le G$$ đối với khoảng $$G\in L^1$$ | $$\mathbb E[\lvert X_n-X\rvert]\to0$$ và $$\mathbb E[X_n]\to\mathbb E[X]$$ |
| Sự hội tụ giới hạn | $$X_n\to X$$ và $$\lvert X_n\rvert\le C<\infty$$ cho một định lượng cố định $$C$$ | Kết luận hội tụ bị chặn trội, kể từ $$\mathbb E[C]=C$$ |

Trong trường hợp giảm, nếu $$X_n\downarrow X$$ với $$X_n\ge0$$ và $$\mathbb E[X_1]<\infty$$, áp dụng sự hội tụ đơn sắc cho $$X_1-X_n\uparrow X_1-X$$ và trừ từ $$\mathbb E[X_1]$$. Đây là $$\mathbb E[X_n]\downarrow\mathbb E[X]$$.

Đối với một chuỗi không âm $$Z_n$$, sự hội tụ đơn điệu của tổng phân tích mang lại $$\mathbb E[\sum_n Z_n]=\sum_n\mathbb E[Z_n]$$. Đối với chữ ký $$Z_n$$, điều kiện đầy đủ là $$\sum_n\mathbb E[\lvert Z_n\rvert]<\infty$$. Việc áp dụng công thức không âm cho $$\lvert Z_n\rvert$$ cho thấy rằng tổng số các giá trị tuyệt đối là hữu hạn hầu chắc chắn và khả tích. Nó thống trị tất cả các tổng phân tích được ký kết, vì vậy sự hội tụ bị chặn trội mang lại cùng một sự trao đổi. Tương tự như vậy, đối với hàm $$w(t,\omega)$$ có thể đo được chung trên một sản phẩm có biện pháp $$\sigma$$ kết thúc là $$\nu$$,

$$
\mathbb E\left[\int w(t,\omega)\,\nu(dt)\right]
=\int \mathbb E[w(t,\cdot)]\,\nu(dt)
$$

Tonelli nếu $$w\ge0$$ hoặc Fubini nếu $$\int\mathbb E[\lvert w(t,\cdot)\rvert]\,\nu(dt)<\infty$$.

Những giả thuyết này quan trọng. Trên $$(0,1]$$ với xác suất đồng nhất, $$X_n=n\mathbf 1_{(0,1/n]}$$ có xu hướng là không ở mọi kết quả và có $$\mathbb E[X_n]=1$$ cho mỗi $$n$$. Xem [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/#uniform-integrability-and-convergence-in-mean' | relative_url }}) cho tiêu chí hội nhập thống nhất phục hồi sự hội tụ của kỳ vọng từ sự hội tụ trong xác suất.

## Tính lồi và bất đẳng thức Jensen {#convexity-and-jensens-inequality}

Một hàm $$g:I\to\mathbb R$$ trên khoảng $$I$$ là **tròn** nếu cho mỗi $$x,y\in I$$ và mỗi $$\alpha\in[0,1]$$,

$$
g\bigl(\alpha x+(1-\alpha)y\bigr)
\le \alpha g(x)+(1-\alpha)g(y).
$$

Nó là **Trông phẳng** nếu sự bất đẳng thức là nghiêm ngặt bất cứ khi nào $$x\ne y$$ và $$0<\alpha<1$$. Về mặt địa hình, biểu đồ của $$g$$ nằm dưới hợp âm nối với $$(x,g(x))$$ và $$(y,g(y))$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Jensen)</p>

Cho $$X$$ là khả tích với các giá trị trong khoảng $$I$$. Nếu $$g:I\to\mathbb R$$ là tròn và $$g(X)$$ khả tích, thì

$$
g(\mathbb E[X])\le\mathbb E[g(X)].
$$

Đối với một hố $$g$$ bất đẳng thức đảo ngược.

</div>

Hãy nhớ rằng $$g$$ là tròn nếu đối với tất cả $$x,y\in I$$ và $$\alpha\in[0,1]$$,

$$
g\bigl(\alpha x+(1-\alpha)y\bigr)
\le \alpha g(x)+(1-\alpha)g(y).
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để $$\overline x_n=(x_1+\cdots+x_n)/n$$ Xem nó như là trung bình của điểm $$n-1$$ đầu tiên kết hợp với điểm cuối cùng, sử dụng trọng lượng $$(n-1)/n$$ và $$1/n$$.

$$
\overline x_n=\frac{n-1}{n}\overline x_{n-1}+\frac1n x_n.
$$

Định nghĩa hai điểm và kết quả induction

$$
\begin{aligned}
g(\overline x_n)
&\le \frac{n-1}{n}g(\overline x_{n-1})+\frac1n g(x_n)\\
&\le \frac1n\sum_{i=1}^{n-1}g(x_i)+\frac1n g(x_n)
=\frac1n\sum_{i=1}^{n}g(x_i).
\end{aligned}
$$

Nếu $$X$$ lấy các giá trị $$x_1,\ldots,x_n$$ với xác suất $$p_1,\ldots,p_n$$, kỳ vọng của nó là một trung bình trọng lượng. Cùng induction sử dụng trọng lượng $$1-p_n$$ và $$p_n$$ ở bước cuối cùng và thay thế $$\overline x_{n-1}$$ bằng $$\sum_{i<n}p_i x_i/(1-p_n)$$. Giảm không trọng lượng, và nếu một trọng lượng bằng một sự bất đẳng thức là một sự bình đẳng. Vì vậy

$$
g(\mathbb E[X])
=g\left(\sum_{i=1}^n p_i x_i\right)
\le\sum_{i=1}^n p_i g(x_i)
=\mathbb E[g(X)].
$$

Nếu $$X$$ là không đổi hầu chắc chắn, sự bình đẳng là ngay lập tức. Nếu không trung bình của nó nằm trong nội bộ của $$I$$. Đặt một điểm bên trong $$c$$. Khoảng $$X$$ bằng giá trị hữu hạn $$X_n$$ bằng cách cắt nó ở khoảng cách $$n$$ từ $$c$$ và tròn hướng đến $$c$$ trên một lưới khoảng cách $$1/n$$ tập trung vào $$c$$. Giữ bất kỳ điểm cuối nào trong $$I$$ không thay đổi khi $$X$$ bằng chúng. Sau đó $$X_n\to X$$ hầu chắc chắn và $$X_n$$ nằm giữa $$X$$ và $$c$$. Do đó $$\lvert X_n\rvert\le\lvert X\rvert+\lvert c\rvert$$ và, qua độ ngập lưỡng, $$g(X_n)\le H=\max\{g(X),g(c)\}$$.

Sự hội tụ bị chặn trội mang lại $$\mathbb E[X_n]\to\mathbb E[X]$$. Một hàm ngọc hữu hạn là liên tục trong nội bộ khoảng cách của nó, do đó $$g(\mathbb E[X_n])\to g(\mathbb E[X])$$ và $$g(X_n)\to g(X)$$ hầu chắc chắn. Lấy câu hỏi của Fatou cho $$H-g(X_n)\ge0$$ sẽ là $$\limsup_n\mathbb E[g(X_n)]\le\mathbb E[g(X)]$$. Sự bất đẳng thức có giá trị hữu hạn bây giờ cho

$$
g(\mathbb E[X])
\le \limsup_{n\to\infty}\mathbb E[g(X_n)]
\le \mathbb E[g(X)].
$$

Nếu $$g$$ là ngọc thẳng và $$X$$ không liên tục, các biến cố $$A=\{X\le\mathbb E[X]\}$$ và $$A^c$$ đều có xác suất tích cực. Các phương tiện của $$X$$ theo hai độ đo xác suất hạn chế khác nhau, bởi vì trung bình trên $$A^c$$ là nghiêm ngặt lớn hơn $$\mathbb E[X]$$. Lấy sự ngưng tụ hai điểm nghiêm ngặt cho hai phương tiện này với trọng lượng $$\mathbb P(A)$$ và $$\mathbb P(A^c)$$, sau đó áp dụng Jensen trong mỗi sự kiện. Điều này làm cho sự bất đẳng thức tổng thể nghiêm ngặt. Đối với concave $$g$$, áp dụng kết quả convex cho $$-g$$.

</details>

Ví dụ, nếu $$X$$ lấy các giá trị $$1,2,3$$ với xác suất tương đương và $$g(x)=x^2$$, thì bình phương trung bình sẽ là $$g(\mathbb E[X])=2^2=4$$, trong khi trung bình của các bình phương sẽ là $$\mathbb E[g(X)]=(1+4+9)/3=14/3$$.

Sự bất đẳng thức của Jensen cũng đúng với một vectơ ngẫu nhiên khả tích $$\boldsymbol X$$ lấy các giá trị trong một miền ngập khi $$g$$ ngập trên miền đó, $$\mathbb E[\boldsymbol X]$$ nằm bên trong và $$g(\boldsymbol X)$$ khả tích. Trong trường hợp scalar, chọn $$g(x)=\lvert x\rvert^p$$ cho $$p\ge1$$ sẽ mang lại $$\lvert\mathbb E[X]\rvert^p\le\mathbb E[\lvert X\rvert^p]$$. Chọn hàm hố $$g(x)=\log x$$ sẽ cho $$\mathbb E[\log X]\le\log\mathbb E[X]$$ cho $$X>0$$ với cả hai kỳ vọng đều kết thúc. Đối với một biến tích cực được phân phối đồng đều trên nhiều giá trị hữu hạn, việc tăng tỷ lệ bất đẳng thức sau này so sánh các phương tiện hình học và toán học của chúng.

## Phương sai và phép chuẩn hóa {#variance-and-standardization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự biến động và lệch chuẩn)</p>

Đối với $$X\in L^1$$ với trung bình $$m=\mathbb E[X]$$, sự khác biệt là $$\operatorname{Var}(X)=\mathbb E[(X-m)^2]$$, với $$+\infty$$ được phép. Phản độ tiêu chuẩn là $$\sigma_X=\sqrt{\operatorname{Var}(X)}$$. Sự khác biệt là hữu hạn chính xác khi $$X\in L^2$$.

</div>

Để kiểm tra tính hữu hạn, ranh giới $$(X-m)^2\le 2X^2+2m^2$$ và $$X^2\le2(X-m)^2+2m^2$$ cho cả hai hướng. Nếu $$X\in L^2$$, thì $$X\in L^1$$ bởi Cauchy – Schwarz với hàm liên tục $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các danh tính biến thể và dự đoán vĩnh viễn tốt nhất)</p>

Đối với $$X\in L^2$$, $$a,b,c\in\mathbb R$$ và $$m=\mathbb E[X]$$,

$$
\begin{aligned}
\operatorname{Var}(X)&=\mathbb E[X^2]-m^2,\\
\operatorname{Var}(aX+b)&=a^2\operatorname{Var}(X),\\
\mathbb E[(X-c)^2]&=\operatorname{Var}(X)+(m-c)^2.
\end{aligned}
$$

Hằng số duy nhất giảm thiểu lỗi bình phương trung bình là $$c=m$$. Ngoài ra, $$\operatorname{Var}(X)=0$$ nếu và chỉ khi $$X=m$$ hầu chắc chắn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy viết $$X-c=(X-m)+(m-c)$$. Phân bằng và trung bình loại bỏ thuật ngữ chéo vì $$\mathbb E[X-m]=0$$. Điều này cho phép nhận dạng thứ ba, cho phép nhận dạng đầu tiên khi lấy $$c=0$$. Trung tâm $$aX+b$$ cung cấp $$a(X-m)$$, và lấy mômen thứ hai mang lại phân phối quy mô. Trầm lẫn vuông trên các định vị được giảm thiểu ở $$c=m$$, và tiêu chí không tích hợp cho $$(X-m)^2$$ cung cấp yêu cầu cuối cùng.

</details>

Đối với $$0<\sigma_X<\infty$$, **điểm tiêu chuẩn** $$Z=(X-m)/\sigma_X$$ có $$\mathbb E[Z]=0$$ và $$\operatorname{Var}(Z)=1$$. Đối với $$Y=aX+b$$ với $$a\ne0$$, điểm tiêu chuẩn của $$Y$$ là $$\operatorname{sgn}(a)Z$$. Những mômen chuẩn hóa của thứ ba và thứ tư, khi kết thúc, là sự ngơ và kurtosis. Cục cortosis dư thừa là $$\mathbb E[Z^4]-3$$.

Đối với chỉ số $$B=\mathbf 1_A$$, ta có $$B^2=B$$, vì vậy $$\operatorname{Var}(B)=p(1-p)$$ với $$p=\mathbb P(A)$$. Đối với $$U\sim\operatorname{Unif}(a,b)$$ với $$a<b$$, tích hợp đối với mật độ liên tục trên $$(a,b)$$ tạo ra $$\mathbb E[U]=(a+b)/2$$ và $$\mathbb E[U^2]=(a^2+ab+b^2)/3$$. Khi trừ lảng của trung bình sẽ là $$\operatorname{Var}(U)=(b-a)^2/12$$.

## Hiệp phương sai và tương quan {#covariance-and-correlation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hiệp phương sai và tương quan)</p>

Đối với $$X,Y\in L^2$$, hãy cho $$m_X=\mathbb E[X]$$ và $$m_Y=\mathbb E[Y]$$. Định nghĩa

$$
\operatorname{Cov}(X,Y)=\mathbb E[(X-m_X)(Y-m_Y)].
$$

Nếu cả hai biến thể đều tích cực, xác định mối tương quan

$$
\rho_{X,Y}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

</div>

Sản phẩm của các biến trung tâm khả tích bởi Cauchy  – Schwarz. Tăng lên là $$\operatorname{Cov}(X,Y)=\mathbb E[XY]-m_Xm_Y$$. Covariance là đối xứng, hai tuyến và không thay đổi bằng cách thêm các định vị vào các lập luận. Thật vậy, tập trung là tuyến tính, nhân là chuyển đổi, và mỗi thuật ngữ trong sự mở rộng hàng tỉ là khả tích. Đặc biệt là $$\operatorname{Cov}(X,X)=\operatorname{Var}(X)$$ và

$$
\begin{aligned}
\operatorname{Cov}\Bigl(\sum_i a_i X_i,\sum_j b_j Y_j\Bigr)
&=\sum_{i,j}a_i b_j\operatorname{Cov}(X_i,Y_j),\\
\operatorname{Var}\Bigl(\sum_{i=1}^n a_i X_i\Bigr)
&=\sum_{i=1}^n a_i^2\operatorname{Var}(X_i)
  +2\sum_{1\le i<j\le n}a_i a_j\operatorname{Cov}(X_i,X_j).
\end{aligned}
$$

Các biến độc lập trong $$L^2$$ có sự tương thích bằng không theo công thức kỳ vọng sản phẩm. Nếu $$X_i$$ không liên quan đôi với sự biến động chung $$\sigma^2$$, sự biến động của trung bình của chúng là $$\sigma^2/n$$. Đối với các biến cố $$A,B$$, danh tính $$\mathbf 1_A\mathbf 1_B=\mathbf 1_{A\cap B}$$ cho $$\operatorname{Cov}(\mathbf 1_A,\mathbf 1_B)=\mathbb P(A\cap B)-\mathbb P(A)\mathbb P(B)$$.

Sự đồng hóa không có thể xảy ra cũng trong tình trạng phụ thuộc. Đối với $$X\sim\operatorname{Unif}(-1,1)$$ và $$Y=X^2$$, đối xứng cho ra $$\mathbb E[X]=\mathbb E[X^3]=0$$. Do đó, $$\operatorname{Cov}(X,Y)=0$$ mặc dù $$Y$$ là một hàm không liên tục của $$X$$. Ví dụ, sự kiện $$\{Y\le1/4\}=\{\lvert X\rvert\le1/2\}$$ có xác suất $$1/2$$ và không thể độc lập với bản thân.

### Các cận tương quan và ma trận hiệp phương sai {#correlation-bounds-and-the-covariance-matrix}

Cauchy – Schwarz áp dụng cho các biến trung tâm đưa ra

$$
\lvert\operatorname{Cov}(X,Y)\rvert\le\sigma_X\sigma_Y,\qquad
-1\le\rho_{X,Y}\le1
$$

khi mối tương quan được xác định. Sự bình đẳng trong giá trị tuyệt đối tương đương với $$Y-m_Y=b(X-m_X)$$ hầu chắc chắn cho một định lượng không bằng 0 $$b$$, bởi điều kiện bình đẳng ở Cauchy  –  Schwarz. Chứng chỉ của nó là dấu hiệu tương quan. Sự tương quan là sự khác nhau của hai điểm tiêu chuẩn. Đối với $$a,c\ne0$$, $$\rho_{aX+b,\,cY+d}=\operatorname{sgn}(ac)\rho_{X,Y}$$.

Đối với một vectơ ngẫu nhiên $$\boldsymbol X\in\mathbb R^d$$ với các phối hợp khả tích vuông, matrix covariance là

$$
\Sigma=\mathbb E[(\boldsymbol X-\boldsymbol m)(\boldsymbol X-\boldsymbol m)^\top],
\qquad \boldsymbol m=\mathbb E[\boldsymbol X].
$$

Nó là một phân định tích cực đối xứng vì $$v^\top\Sigma v=\operatorname{Var}(v^\top\boldsymbol X)\ge0$$ cho mỗi số $$v$$. Trung tâm trước một ánh xạ thân $$A\boldsymbol X+b$$ cho ra $$A(\boldsymbol X-\boldsymbol m)$$, do đó, matrix tính hợp lệ của nó là $$A\Sigma A^\top$$.

<!-- ### Tự đoán tốt nhất về tinh thần

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Dự đoán bình phương tối thiểu từ một biến)</p>

Nếu $$X,Y\in L^2$$ và $$\sigma_X^2>0$$, các hệ số độc đáo giảm thiểu $$\mathbb E[(Y-a-bX)^2]$$ là

$$
b_*=\frac{\operatorname{Cov}(X,Y)}{\sigma_X^2},
\qquad
a_*=m_Y-b_*m_X.
$$

Hầm lỗi tối thiểu là $$\sigma_Y^2-\operatorname{Cov}(X,Y)^2/\sigma_X^2$$, bằng với $$\sigma_Y^2(1-\rho_{X,Y}^2)$$ khi $$\sigma_Y>0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$X_c=X-m_X$$, $$Y_c=Y-m_Y$$ và $$C=\operatorname{Cov}(X,Y)$$. Hình lỗi là $$Y_c-bX_c+(m_Y-a-bm_X)$$. Vì từ trung tâm có nghĩa là không,

$$
\begin{aligned}
\mathbb E[(Y-a-bX)^2]
&=(m_Y-a-bm_X)^2+\sigma_Y^2-2bC+b^2\sigma_X^2\\
&=(m_Y-a-bm_X)^2+\sigma_X^2(b-b_*)^2
  +\sigma_Y^2-\frac{C^2}{\sigma_X^2}.
\end{aligned}
$$

Cả hai hình vuông đều biến mất ở $$a_*,b_*$$. Ở máy giảm thiểu, dư lượng có trung bình bằng không và tính hợp lệ bằng không với $$X$$, kể từ khi $$\operatorname{Cov}(X,Y-a_*-b_*X)=C-b_*\sigma_X^2=0$$.

</details> -->

## Các hàm sinh {#generating-functions}

Các hàm tạo là các công cụ đặc biệt để thao túng mật độ phức tạp của các hàm xác suất tích lũy. Ta sẽ thấy lợi thế của các hàm này trong chứng minh về định lý giới hạn trung tâm hoặc xây dựng các phân phối hữu ích khác nhau trong thống kê. Tại một số điểm đặc biệt như $$0$$ hoặc $$1$$, tạo hàm có thể xây dựng mômen hoặc đo xác suất của các biến ngẫu nhiên, đó là lý do cho tên gọi **tạo ra**.

### Hàm sinh xác suất {#probability-generating-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tức năng tạo xác suất - PGF)</p>

Đối với biến $$N$$ lấy giá trị trong $$\{0,1,\ldots\}$$, với $$p_j=\mathbb P(N=j)$$, xác định

$$
G_N(z)=\mathbb E[z^N]=\sum_{j=0}^{\infty}p_j z^j,\qquad \lvert z\rvert\le1,
$$

với $$z^0=1$$, bao gồm $$z=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khả năng khôi phục từ PGF)</p>

Cho $$N$$ là một biến số ngẫu nhiên có giá trị toàn không âm với PGF $$G_N$$. Sau đó cho mỗi số nguyên $$k\ge0$$,

$$
\mathbb P(N=k)=\frac{G_N^{(k)}(0)}{k!},
$$

ở đây là $$G_N^{(0)}=G_N$$. Đặc biệt, PGF xác định hàm khối xác suất của $$N$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong sự kiện $$\{N=j\}$$, biến $$z^N$$ bằng $$z^j$$. Lấy trọng lượng kỳ vọng mà giá trị bằng $$p_j=\mathbb P(N=j)$$. Do đó, $$p_j$$ là hệ số của $$z^j$$ trong $$G_N(z)$$.

Dòng tương thích tuyệt đối cho $$\lvert z\rvert\le1$$ kể từ $$\sum_j p_j=1$$, và nó có thể được phân biệt từ một thuật ngữ cho $$\lvert z\rvert<1$$. Đối với $$k=0$$, đánh giá trực tiếp ở 0 sẽ mang lại $$G_N(0)=p_0$$. Đối với $$k\ge1$$, phân biệt các series $$k$$ lần. Các thuật ngữ $$p_jz^j$$ với $$j<k$$ biến mất vì mức độ của họ là thấp hơn $$k$$.

Thuật ngữ $$p_kz^k$$ trở thành vĩnh viễn $$k!p_k$$.

Mỗi thuật ngữ với $$j>k$$ vẫn có một nhân tố $$z^{j-k}$$, vì vậy nó biến mất khi đánh giá ở $$z=0$$.

Do đó, nếu đánh giá ở mức không sẽ có $$G_N^{(k)}(0)=k!p_k$$. Chia bằng $$k!$$ cho ra xác suất được nêu.

</details>

Ví dụ, nếu $$G_N(z)=0.2+0.5z+0.3z^2$$, thì $$G_N(0)=0.2$$, $$G_N'(0)=0.5$$ và $$G_N''(0)=0.6$$. Chia giá trị cuối cùng bằng $$2!$$ sẽ là $$\mathbb P(N=2)=0.3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mômen giai thừa từ hàm sinh xác suất)</p>

Cho $$N$$ là một biến số ngẫu nhiên có giá trị toàn không âm. Đối với mỗi số nguyên $$k\ge1$$, xác định $$(N)_k=N(N-1)\cdots(N-k+1)$$, là không khi $$N<k$$. Vậy thì

$$
G_N^{(k)}(1^-)=\mathbb E[(N)_k],
$$

nơi $$G_N^{(k)}(1^-)$$ là giới hạn của $$G_N^{(k)}(z)$$ như $$z\uparrow1$$, và giới hạn có thể vô hạn. Nếu $$\mathbb E[N^2]<\infty$$, thì

$$
\mathbb E[N]=G_N'(1^-),
\qquad
\operatorname{Var}(N)=G_N''(1^-)+G_N'(1^-)-G_N'(1^-)^2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$0<z<1$$, phân biệt các dòng điện $$k$$ lần cho

$$
G_N^{(k)}(z)=\sum_{j=k}^{\infty}(j)_k p_j z^{j-k}.
$$

Mỗi tổng hợp không âm và tăng lên $$(j)_k p_j$$ như $$z\uparrow1$$. Sự hội tụ đơn điệu mang lại $$G_N^{(k)}(1^-)=\sum_{j\ge k}(j)_k p_j=\mathbb E[(N)_k]$$. Công thức trung bình sử dụng $$(N)_1=N$$. Công thức biến số theo sau từ $$N^2=(N)_2+N$$ và $$\operatorname{Var}(N)=\mathbb E[N^2]-\mathbb E[N]^2$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (PGF của một số biến độc lập)</p>

Cho $$N_1,\ldots,N_m$$ là các biến ngẫu nhiên có giá trị toàn số không âm độc lập. Đối với $$S_m=\sum_{j=1}^m N_j$$ và $$\lvert z\rvert\le1$$,

$$
G_{S_m}(z)=\prod_{j=1}^{m}G_{N_j}(z).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Định dạng $$z^{S_m}=\prod_{j=1}^m z^{N_j}$$ biến một tổng thành sản phẩm. Sự độc lập cho phép ta tính đến kỳ vọng của nó, đưa ra $$G_{S_m}(z)=\prod_{j=1}^m\mathbb E[z^{N_j}]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (PGF của một tổng ngẫu nhiên)</p>

Cho $$N_1,N_2,\ldots$$ là biến ngẫu nhiên có giá trị toàn số không âm IID và hãy để $$K$$ là một biến ngẫu nhiên có giá trị toàn số không âm độc lập với chuỗi. Đối với $$S=\sum_{j=1}^K N_j$$, với $$S=0$$ khi $$K=0$$,

$$
G_S(z)=G_K\bigl(G_{N_1}(z)\bigr),\qquad \lvert z\rvert\le1.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ở $$\{K=k\}$$, tổng có chính xác $$k$$ điều khoản. Bằng cách độc lập của $$K$$ và các tổng hợp, sự kiện đó đóng góp vào kỳ vọng là $$\mathbb P(K=k)G_{N_1}(z)^k$$ bởi định lý tổng cố. Kết hợp trên $$k$$ cho PGF của $$K$$ được đánh giá là $$G_{N_1}(z)$$. Thử nghiệm này có giá trị từ $$\lvert G_{N_1}(z)\rvert\le1$$ cho $$\lvert z\rvert\le1$$.

</details>

<!-- | Phân phối pháp | PGF | Tương đương | Sự khác biệt |
|---|---|---|---|
| Bernoulli$$(p)$$ | $$1-p+pz$$ | $$p$$ | $$p(1-p)$$ |
| Binomial$$(n,p)$$ | $$(1-p+pz)^n$$ | $$np$$ | $$np(1-p)$$ |
| Cá nuôi $$(\lambda)$$ | $$e^{\lambda(z-1)}$$ | $$\lambda$$ | $$\lambda$$ |
| Đường số $$(p)$$ trên $$\{0,1,\ldots\}$$ | $$p/[1-(1-p)z]$$ | $$(1-p)/p$$ | $$(1-p)/p^2$$ |

Dòng nhị phân tiếp theo bằng cách nhân các PGF của biến Bernoulli độc lập. Đối với hàng Poisson, thay thế PMF để có được $$e^{-\lambda}\sum_{j\ge0}(\lambda z)^j/j!=e^{\lambda(z-1)}$$. Hai mômen yếu tố đầu tiên của nó là $$\lambda$$ và $$\lambda^2$$. Dòng hình học theo sau từ chuỗi hình học với $$0<p\le1$$ và đếm thất bại trước thành công đầu tiên. Bội một Poisson PGF bằng Poisson PGF khác thêm các tham số của chúng, vì vậy tổng số biến Poisson độc lập là Poisson. -->

### Hàm sinh mômen {#moment-generating-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm sinh mômen)</p>

Đối với giá trị thực $$X$$, định nghĩa $$M_X(t)=\mathbb E[e^{tX}]$$ cho giá trị thực $$t$$, cho phép giá trị $$+\infty$$. Kết quả mômen và tính duy nhất thông thường cho rằng $$M_X(t)<\infty$$ trên một khoảng mở chứa không.

</div>

Sự kỳ vọng có thể được tính toán từ phân phối $$X$$. Với hàm khối $$p_X$$ trên một bộ đếm $$D$$ hoặc mật độ Lebesgue $$f_X$$, tương ứng, các công thức là

$$
M_X(t)=\sum_{x\in D}e^{tx}p_X(x),
\qquad
M_X(t)=\int_{\mathbb R}e^{tx}f_X(x)\,dx.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy lại những mômen từ cuộc chiến tranh)</p>

Cho $$X$$ là đánh giá thực và giả sử rằng $$M_X(-\delta)$$ và $$M_X(\delta)$$ là hữu hạn cho khoảng $$\delta>0$$. Vậy mỗi mômen tuyệt đối của $$X$$ là hữu hạn. Đối với mỗi số nguyên $$k\ge0$$ và $$\lvert t\rvert<\delta$$,

$$
M_X^{(k)}(t)=\mathbb E[X^k e^{tX}],
\qquad
M_X^{(k)}(0)=\mathbb E[X^k].
$$

Trong cùng khoảng, chuỗi năng lượng của MGF là

$$
M_X(t)=\sum_{k=0}^{\infty}\frac{\mathbb E[X^k]}{k!}\,t^k.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các giả định cuối cùng cho

$$
\mathbb E[e^{\delta\lvert X\rvert}]
\le M_X(\delta)+M_X(-\delta)<\infty.
$$

Trong bất kỳ khoảng cách đóng $$\lvert t\rvert\le r<\delta$$ và cho mỗi $$k$$, dẫn xuất của integrand đáp ứng

$$
\left\lvert\frac{d^k}{dt^k}e^{tX}\right\rvert
=\lvert X\rvert^k e^{tX}
\le C_{k,r}e^{\delta\lvert X\rvert},
$$

vì $$u^k e^{-(\delta-r)u}$$ bị chặn trên $$u\ge0$$. Điều này giới hạn mỗi mômen tuyệt đối bằng cách lấy $$t=0$$. Nó cũng biện minh cho sự phân biệt lặp đi lặp lại dưới kỳ vọng bằng sự hội tụ bị chặn trội. Thay thế $$t=0$$ biến yếu tố còn lại $$e^{tX}$$ thành $$1$$, cho phép công thức mômen.

Đối với loạt, mở rộng $$e^{tX}=\sum_{k\ge0}(tX)^k/k!$$. Tổng số các giá trị tuyệt đối là $$e^{\lvert t\rvert\lvert X\rvert}\le e^{\delta\lvert X\rvert}$$. Do đó, ta có thể tích hợp các chuỗi từ từ để có được hệ số $$\mathbb E[X^k]/k!$$ của $$t^k$$. Như với PGF, lấy phái sinh thứ $$k$$ ở mức không nhân số này bằng $$k!$$. Kết quả ở đây là mômen thô $$\mathbb E[X^k]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh mômen của biến đổi affine)</p>

Hãy để $$Y=aX+b$$ cho các định vị thực $$a,b$$. Với mỗi $$t$$ người thật,

$$
M_Y(t)=e^{bt}M_X(at).
$$

Đặc biệt, $$M_Y(t)$$ là hữu hạn bất cứ khi nào $$M_X(at)$$ là hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy viết $$e^{tY}=e^{bt}e^{atX}$$ và ghi lại những mong đợi. Các yếu tố $$e^{bt}$$ là xác định.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh mômen của tổng các biến độc lập)</p>

Cho $$X_1,\ldots,X_n$$ là độc lập, và đặt $$S_n=\sum_{j=1}^nX_j$$. Đối với mỗi $$t$$ thực tại mà tất cả các MGF cá nhân là hữu hạn,

$$
M_{S_n}(t)=\prod_{j=1}^n M_{X_j}(t).
$$

Nếu các biến là IID, sản phẩm là $$M_{X_1}(t)^n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tự phát tổng cho ra $$e^{tS_n}=\prod_{j=1}^n e^{tX_j}$$. Các yếu tố là độc lập, vì vậy kỳ vọng của sản phẩm của họ là sản phẩm của kỳ vọng của họ.

</details>

Đối với một số nguyên có giá trị không âm $$N$$, $$M_N(t)=G_N(e^t)$$ bất cứ khi nào chuỗi PGF hội tụ ở $$e^t$$.

**chức năng tạo cumulant** là $$K_X(t)=\log M_X(t)$$ ở $$t$$ thực, nơi $$M_X(t)<\infty$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính kỳ vọng và phương sai từ hàm sinh cumulant)</p>

Nếu $$M_X$$ là hữu hạn trong một khoảng trống mở chứa không, thì

$$
K_X'(0)=\mathbb E[X],
\qquad
K_X''(0)=\operatorname{Var}(X).
$$

Đối với tổng số các biến độc lập, các hàm tạo cumulant cộng lại bất cứ nơi nào tất cả chúng đều hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự phân biệt số logaritm cho

$$
K_X'(t)=\frac{M_X'(t)}{M_X(t)},
\qquad
K_X''(t)=\frac{M_X''(t)}{M_X(t)}-\left(\frac{M_X'(t)}{M_X(t)}\right)^2.
$$

Ở 0, $$M_X(0)=1$$, $$M_X'(0)=\mathbb E[X]$$ và $$M_X''(0)=\mathbb E[X^2]$$. Do đó, phái sinh thứ hai là $$\mathbb E[X^2]-\mathbb E[X]^2=\operatorname{Var}(X)$$. Đối với các tổng hợp độc lập, lấy logarithm của sản phẩm của MGF cho ra tổng số các hàm tạo khối.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính duy nhất của các chức năng tạo ra thời gian)</p>

Nếu $$M_X(t)=M_Y(t)<\infty$$ trên một khoảng trống chứa 0, thì $$X$$ và $$Y$$ có cùng phân phối.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$\delta>0$$ để cả hai MGF đều kết thúc ở $$-\delta$$ và $$\delta$$. Các mở rộng phức tạp của chúng $$z\mapsto\mathbb E[e^{zX}]$$ và $$z\mapsto\mathbb E[e^{zY}]$$ được phân tích trên dải $$\lvert\operatorname{Re}z\rvert<\delta$$ bằng sự thống trị theo tỷ lệ biểu diễn địa phương. Họ đồng ý về khoảng thực xung quanh không, vì vậy định lý danh tính cho sự bình đẳng trong suốt dải. Đánh giá tại $$z=it$$ cho sự bình đẳng của các hàm đặc trưng cho mỗi $$t$$ thực. [Định lý độc đáo cho các hàm đặc trưng]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}) sau đó cho phép phân phối bình đẳng.

</details>

Đối với một biến số theo tỷ lệ $$\lambda>0$$, tích hợp đối với mật độ của nó.

$$
M_X(t)=\lambda\int_0^\infty e^{-(\lambda-t)x}\,dx
=\frac{\lambda}{\lambda-t}\qquad (t<\lambda).
$$

Việc phân biệt cho ra $$M_X'(t)=\lambda/(\lambda-t)^2$$ và $$M_X''(t)=2\lambda/(\lambda-t)^3$$. Ở $$t=0$$, những kết quả này là $$\mathbb E[X]=1/\lambda$$ và $$\mathbb E[X^2]=2/\lambda^2$$. Do đó $$\operatorname{Var}(X)=1/\lambda^2$$.

Đối với biến bình thường $$X\sim\mathcal N(m,\sigma^2)$$ với $$\sigma>0$$, hãy viết $$X=m+\sigma Z$$ cho chuẩn bình thường $$Z$$. Định dạng $$\sigma tz-z^2/2=-(z-\sigma t)^2/2+\sigma^2t^2/2$$ làm giảm tích phân thành mật độ bình thường tiêu chuẩn bị chuyển đổi, tạo ra $$M_X(t)=\exp(mt+\sigma^2t^2/2)$$ cho tất cả $$t$$ thực.

Một biến có thể có tất cả các mômen nguyên số và vẫn thiếu một MGF hữu hạn trên bất kỳ khoảng mở nào về không. Đối với $$X=e^Z$$ với tiêu chuẩn bình thường $$Z$$, $$\mathbb E[X^k]=\mathbb E[e^{kZ}]=e^{k^2/2}$$. Đối với bất kỳ $$t>0$$ nào, tích hợp cho $$\mathbb E[e^{tX}]$$ tương xứng với $$\exp(te^z-z^2/2)$$, vẫn ở trên một định vị tích cực cho tất cả các $$z$$ đủ lớn. Do đó $$M_X(t)=+\infty$$ cho $$t>0$$.

### Hàm đặc trưng và việc xác định phân phối {#characteristic-functions-and-identification-of-laws}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đặc trưng)</p>

Đối với bất kỳ giá trị thực nào $$X$$, xác định

$$
\varphi_X(t)=\mathbb E[e^{itX}]
=\mathbb E[\cos(tX)]+i\,\mathbb E[\sin(tX)],
\qquad t\in\mathbb R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất cơ bản của hàm đặc trưng)</p>

Mỗi biến ngẫu nhiên giá trị thực đều có một hàm đặc trưng. Nó là liên tục đồng nhất trên $$\mathbb R$$ và đáp ứng

$$
\varphi_X(0)=1,\qquad
\lvert\varphi_X(t)\rvert\le1,\qquad
\varphi_X(-t)=\overline{\varphi_X(t)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự kỳ vọng tồn tại bởi vì $$\lvert e^{itX}\rvert=1$$. Thay thế $$t=0$$ cho nhận dạng đầu tiên, bất đẳng thức tam giác cho kỳ vọng cho ranh giới, và $$e^{-itX}=\overline{e^{itX}}$$ cho đối xứng kết hợp. Để chứng minh tính liên tục đồng nhất, sử dụng

$$
\sup_{t\in\mathbb R}\lvert\varphi_X(t+h)-\varphi_X(t)\rvert
\le \mathbb E[\lvert e^{ihX}-1\rvert]\longrightarrow0
$$

là $$h\to0$$ bởi sự hội tụ bị chặn trội, kể từ $$\lvert e^{ihX}-1\rvert\le2$$.

</details>

Nếu $$X$$ có mật độ Lebesgue $$f_X$$, lấy kỳ vọng đối với phân phối đưa ra $$\varphi_X(t)=\int_{\mathbb R}e^{itx}f_X(x)\,dx$$. Nếu $$X$$ là phân biệt, đây là $$\sum_x e^{itx}\mathbb P(X=x)$$ trên hỗ trợ.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khôi phục các mômen từ hàm đặc trưng)</p>

Cho $$k\ge1$$ là một số nguyên. Nếu $$\mathbb E[\lvert X\rvert^k]<\infty$$, thì $$\varphi_X$$ có các phái sinh liên tục thông qua thứ tự $$k$$. Đối với mỗi $$0\le j\le k$$,

$$
\varphi_X^{(j)}(t)=\mathbb E[(iX)^j e^{itX}],
\qquad
\mathbb E[X^j]=i^{-j}\varphi_X^{(j)}(0).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi phái sinh của integrand giới thiệu một nhân $$iX$$. Đối với $$1\le j\le k$$, tỷ lệ chênh lệch để phân biệt các bộ khả tích thứ tự-$$j-1$$ bị chặn trong giá trị tuyệt đối bởi $$\lvert X\rvert^j$$, kể từ khi $$\lvert e^{ihX}-1\rvert\le\lvert hX\rvert$$. Sự ràng buộc này khả tích theo giả thuyết mômen. Sự hội tụ bị chặn trội cho phép mỗi sự phân biệt và cũng cung cấp tính liên tục của phái sinh kết quả. Tại $$t=0$$, $$e^{itX}=1$$, do đó dẫn xuất trở thành $$i^j\mathbb E[X^j]$$.

</details>

Ví dụ, nếu $$X$$ lấy $$-1$$ và $$1$$ với xác suất tương đương, thì $$\varphi_X(t)=(e^{-it}+e^{it})/2=\cos t$$. Do đó $$\mathbb E[X]=\varphi_X'(0)/i=0$$ và $$\mathbb E[X^2]=-\varphi_X''(0)=1$$, cho ra $$\operatorname{Var}(X)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm đặc trưng của biến đổi affine)</p>

Nếu $$Y=aX+b$$ cho các định vị thực $$a,b$$, thì cho mỗi $$t$$ thực,

$$
\varphi_Y(t)=e^{itb}\varphi_X(at).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ $$e^{it(aX+b)}=e^{itb}e^{i(at)X}$$, việc đưa ra kỳ vọng cho ra công thức.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm đặc trưng của tổng các biến độc lập)</p>

Hãy để $$X_1,\ldots,X_n$$ độc lập và $$S_n=\sum_{j=1}^nX_j$$. Vậy là cho mỗi $$t$$ người thật,

$$
\varphi_{S_n}(t)=\prod_{j=1}^n\varphi_{X_j}(t).
$$

Đối với các biến IID, điều này giảm xuống còn $$\varphi_{S_n}(t)=\varphi_{X_1}(t)^n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy viết $$e^{itS_n}=\prod_{j=1}^n e^{itX_j}$$. Các yếu tố bị chặn và độc lập, do đó kỳ vọng của sản phẩm là sản phẩm của kỳ vọng của họ.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính riêng của các hàm đặc trưng)</p>

Nếu $$\varphi_X(t)=\varphi_Y(t)$$ cho mỗi $$t$$ thực, thì $$X$$ và $$Y$$ có cùng một phân phối.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy lấy một biến bình thường tiêu chuẩn độc lập $$Z$$ và $$s>0$$. Bằng cách điều kiện trên giá trị của $$X$$, phân phối của $$X+sZ$$ có mật độ $$f_{X,s}(x)=\mathbb E[g_s(x-X)]$$, trong khi $$g_s$$ là mật độ $$sZ$$. Công thức Fourier cho một Gaussian là

$$
g_s(y)=\frac{1}{2\pi}\int_{\mathbb R}e^{-ity}e^{-s^2t^2/2}\,dt.
$$

Vì $$e^{-s^2t^2/2}$$ khả tích, Fubini cho ra $$f_{X,s}(x)=(2\pi)^{-1}\int e^{-itx}e^{-s^2t^2/2}\varphi_X(t)\,dt$$. Khả năng tương tự với $$Y$$ đồng ý khi các hàm đặc trưng của chúng trùng nhau. Đối với bất kỳ liên tục $$h$$ bị giới hạn, hãy cho phép $$s\downarrow0$$ trong $$\mathbb E[h(X+sZ)]=\mathbb E[h(Y+sZ)]$$ sử dụng sự hội tụ bị chặn trội. Những kỳ vọng của tất cả các chức năng thử nghiệm như vậy đồng ý, vì vậy phân phối đồng ý.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đặc trưng đồng thời)</p>

Đối với một cặp biến ngẫu nhiên giá trị thực $$(X,Y)$$ trên cùng không gian xác suất, hàm đặc trưng chung của nó là

$$
\varphi_{X,Y}(s,t)=\mathbb E[e^{i(sX+tY)}],
\qquad (s,t)\in\mathbb R^2.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm đặc trưng đồng thời và tính độc lập)</p>

Các hàm đặc trưng chung xác định phân phối đồng thời và đáp ứng

$$
\varphi_X(t)=\varphi_{X,Y}(t,0),\qquad
\varphi_Y(t)=\varphi_{X,Y}(0,t),\qquad
\varphi_{aX+bY}(t)=\varphi_{X,Y}(at,bt).
$$

Các biến $$X,Y$$ là độc lập nếu và chỉ khi $$\varphi_{X,Y}(s,t)=\varphi_X(s)\varphi_Y(t)$$ cho mỗi $$(s,t)\in\mathbb R^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các danh tính kết hợp biên và tuyến tính sau đó là sự thay thế trong biến đổi chung. Để độc đáo, chứng minh thanh thản Gaussian mở rộng đến $$\mathbb R^2$$ bằng cách sử dụng tiếng ồn Gaussian độc lập ở hai tọa độ. Độ dày làm trơn và công thức Fourier của nó là sản phẩm của các công thức một chiều, vì vậy chuyển đổi khớp bằng nhau mang lại các phân phối làm trơn bằng bằng bằng Fubini. Việc để thang đo tiếng ồn có xu hướng là không cho thấy rằng tất cả các chức năng thử nghiệm liên tục bị giới hạn đều có những kỳ vọng tương tự theo hai phân phối ban đầu.

Nếu $$X,Y$$ là độc lập, kỳ vọng của $$e^{isX}e^{itY}$$ yếu tố. Ngược lại, nếu nó tính đến cho mỗi cặp, phân phối đồng thời có cùng sự biến đổi như sản phẩm của hai phân phối biên của nó. Sự độc đáo sau đó xác định phân phối đồng thời với sản phẩm đó, đó là độc lập.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý liên tục Lévy)</p>

Nếu $$X_n\xrightarrow{d}X$$, thì $$\varphi_{X_n}(t)\to\varphi_X(t)$$ cho mỗi $$t$$ thực. Ngược lại, giả sử $$\varphi_{X_n}(t)\to\varphi(t)$$ cho mỗi $$t$$ và $$\varphi$$ thực là liên tục ở 0 Sau đó $$\varphi$$ là hàm đặc trưng của một phân phối xác suất và các phân phối của $$X_n$$ hội tụ yếu với phân phối đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với hướng về phía trước, áp dụng các dấu hiệu [kiểm tra liên tục giới hạn]({{ '/vi/writing/probability/convergence-of-random-variables/#equivalent-tests-for-weak-convergence' | relative_url }}) đến $$\cos(tx)$$ và $$\sin(tx)$$.

Đối với mặt ngược lại, viết $$\varphi_n=\varphi_{X_n}$$. Đối với bất kỳ $$h>0$$ nào, tích hợp các phần thực của các hàm đặc trưng trên $$[-h,h]$$. Fubini cho

$$
\frac{1}{2h}\int_{-h}^{h}(1-\operatorname{Re}\varphi_n(t))\,dt
=\mathbb E\left[1-\frac{\sin(hX_n)}{hX_n}\right],
$$

với $$\sin u/u$$ được định nghĩa là $$1$$ tại $$u=0$$. Integrand bên trong kỳ vọng là không âm, và nó ít nhất là $$1/2$$ trên $$\{\lvert X_n\rvert\ge2/h\}$$. Vì vậy

$$
\mathbb P(\lvert X_n\rvert\ge2/h)
\le\frac1h\int_{-h}^{h}(1-\operatorname{Re}\varphi_n(t))\,dt.
$$

Sự hội tụ theo điểm và sự hội tụ bị chặn trội hãy vượt qua giới hạn bên phải cho cố định $$h$$. Vì $$\varphi(0)=1$$ và $$\varphi$$ là liên tục ở mức không, đường biên kết quả có xu hướng đến không như $$h\downarrow0$$. Việc mở rộng giới hạn trên $$\lvert X_n\rvert$$ cho bất kỳ phân phối ban đầu hữu hạn nào cho thấy rằng chuỗi các phân phối là chặt chẽ.

Theo định lý lựa chọn của Helly, mỗi hậu quả của các phân phối chặt chẽ này có một hậu quả tiếp theo tụ tụi lại yếu đến một phân phối xác suất. Khối hướng về phía trước cho thấy rằng mỗi giới hạn như vậy có hàm đặc trưng $$\varphi$$. Sự độc đáo làm cho tất cả các giới hạn sau cùng là phân phối tương tự, vì vậy chuỗi ban đầu hội tụ yếu với nó.

</details>

Định lý liên tục của Lévy biến một giới hạn của các hàm đặc trưng thành một giới hạn trong phân phối. Đây là bước được sử dụng trong các chứng minh chức năng đặc điểm của định lý giới hạn trung tâm.

## Các bất đẳng thức xác suất {#probability-inequalities}

Những bất đẳng thức này buộc khả năng của một sự lệch lớn bằng cách sử dụng số lượng như trung bình, biến thể hoặc phạm vi của mỗi tổng hợp. Ta bắt đầu với một đường biên cho một biến ngẫu nhiên không âm và sau đó áp dụng nó cho các lệch vuông và biểu thức.

### Bất đẳng thức Markov {#markovs-inequality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Markov)</p>

Nếu $$Z\ge0$$ hầu chắc chắn, $$\mathbb E[Z]<\infty$$ và $$t>0$$, thì

$$
\mathbb P(Z\ge t)\le\frac{\mathbb E[Z]}{t}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên $$\{Z\ge t\}$$ ta có $$t\le Z$$. Trên bổ sung của nó ta có $$0\le Z$$ hầu chắc chắn. Vì vậy,

$$
t\mathbf 1_{\{Z\ge t\}}\le Z\quad\text{almost surely}.
$$

Việc đưa ra kỳ vọng sẽ cho ra $$t\mathbb P(Z\ge t)\le\mathbb E[Z]$$. Chia bằng $$t$$.

</details>

Đối với giá trị thực $$X$$ và giá trị cố định $$c\in\mathbb R$$, áp dụng bất đẳng thức Markov với $$Z=\lvert X-c\rvert^p$$ cho bất kỳ $$p>0$$ nào với $$\mathbb E[\lvert X-c\rvert^p]<\infty$$. Đối với $$\varepsilon>0$$,

$$
\mathbb P(\lvert X-c\rvert\ge\varepsilon)
=\mathbb P(Z\ge\varepsilon^p)
\le\frac{\mathbb E[\lvert X-c\rvert^p]}{\varepsilon^p}.
$$

Nói chung hơn, nếu $$g$$ không âm và không giảm với $$g(t)>0$$ và $$\mathbb E[g(X)]<\infty$$, thì $$\{X\ge t\}\subseteq\{g(X)\ge g(t)\}$$. Markov áp dụng cho $$g(X)$$ giới hạn xác suất đầu tiên bằng $$\mathbb E[g(X)]/g(t)$$. Lấy $$g(x)=e^{sx}$$ cho $$s>0$$ đưa ra đường Markov thoả thuận

$$
\mathbb P(X\ge t)\le e^{-st}M_X(s).
$$

Số tối thiểu trên số tích cực $$s$$ mà MGF là hữu hạn là một kết nối Chernoff. Sự bất đẳng thức của Hoeffding dưới đây sử dụng cách tiếp cận này với các tổng kết bị chặn tập trung và một giới hạn trên rõ ràng về MGF của họ.

### Bất đẳng thức Chebyshev {#chebyshevs-inequality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Chebyshev)</p>

Nếu $$\mathbb E[X^2]<\infty$$ và $$\mu=\mathbb E[X]$$, thì cho mỗi $$\varepsilon>0$$,

$$
\mathbb P(\lvert X-\mu\rvert\ge\varepsilon)
\le\frac{\operatorname{Var}(X)}{\varepsilon^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sử dụng mômen liên kết từ bất đẳng thức Markov với $$c=\mu$$ và $$p=2$$. Số là $$\mathbb E[(X-\mu)^2]=\operatorname{Var}(X)$$.

</details>

Khi $$\sigma_X>0$$, đặt $$\varepsilon=k\sigma_X$$ cho $$\mathbb P(\lvert X-\mu\rvert\ge k\sigma_X)\le1/k^2$$ cho $$k>0$$. Đối với $$k\ge1$$ giới hạn này có thể đạt được: lấy một biến trung tâm đặt xác suất $$1/(2k^2)$$ tại mỗi trong số $$-k$$ và $$k$$ và gán khối lượng còn lại đến 0. Sự khác biệt của nó là $$1$$ và khả năng lệch tuyệt đối ít nhất là $$k$$ là $$1/k^2$$.

Đối với các quan sát độc lập $$X_1,\ldots,X_n$$ với cùng một trung bình $$\mu$$ và biến thể $$\sigma^2<\infty$$, hãy cho $$M_n=n^{-1}\sum_{i=1}^n X_i$$. Sự độc lập làm cho các tính độ chéo trở thành không, vì vậy

$$
\mathbb E[M_n]=\mu,\qquad
\operatorname{Var}(M_n)=\frac{\sigma^2}{n},\qquad
\mathbb P(\lvert M_n-\mu\rvert\ge\varepsilon)
\le\frac{\sigma^2}{n\varepsilon^2}.
$$

### Bất đẳng thức Hoeffding {#hoeffdings-inequality}

Đối với một biến ngẫu nhiên có giới hạn ta có thể áp dụng bất đẳng thức của Markov cho một số biểu thức. Lêmma sau này kiểm soát kỳ vọng của nó bằng cách sử dụng chiều rộng khoảng chứa biến.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="lemma">Bổ đề</span> (Bổ đề Hoeffding)</p>

Nếu $$a\le X\le b$$ hầu chắc chắn, thì cho mỗi $$s\in\mathbb R$$,

$$
\mathbb E[e^{s(X-\mathbb E[X])}]
\le \exp\left(\frac{s^2(b-a)^2}{8}\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$a=b$$, biến trung tâm là không hầu chắc chắn và cả hai bên đều bằng $$1$$. Nếu không, đặt $$Y=(X-a)/(b-a)$$, $$q=\mathbb E[Y]$$ và $$u=s(b-a)$$. Sau đó là $$0\le Y\le1$$ và $$s(X-\mathbb E[X])=u(Y-q)$$.

Sự trộn nhịp của $$y\mapsto e^{uy}$$ trên $$[0,1]$$ tạo ra $$e^{uY}\le(1-Y)+Ye^u$$. Sau khi đưa ra kỳ vọng và tập trung, ta có được

$$
\mathbb E[e^{u(Y-q)}]\le e^{-uq}(1-q+qe^u).
$$

Bộ $$h(u)=\log(1-q+qe^u)-uq$$ và $$r(u)=qe^u/(1-q+qe^u)$$. Ta có $$h(0)=h'(0)=0$$ và

$$
h''(u)=r(u)(1-r(u))\le\frac14
$$

Vì $$r(u)\in[0,1]$$. Các định lý của Taylor tại $$0$$ cho $$h(u)\le u^2/8$$. Việc đặt và thay thế $$u=s(b-a)$$ chứng minh sự kết thúc.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Hoeffding)</p>

Hãy để $$X_1,\ldots,X_n$$ độc lập và thỏa mãn $$a_i\le X_i\le b_i$$ hầu chắc chắn cho các giới hạn xác định $$a_i,b_i$$. Hãy viết $$S_n=\sum_{i=1}^n X_i$$ và $$V=\sum_{i=1}^n(b_i-a_i)^2$$. Nếu $$V>0$$, thì cho mỗi $$t>0$$,

$$
\begin{aligned}
\mathbb P(S_n-\mathbb E[S_n]\ge t)
&\le \exp\left(-\frac{2t^2}{V}\right),\\
\mathbb P(\lvert S_n-\mathbb E[S_n]\rvert\ge t)
&\le 2\exp\left(-\frac{2t^2}{V}\right).
\end{aligned}
$$

Nếu $$V=0$$, thì $$S_n$$ là liên tục hầu chắc chắn và cả hai xác suất lệch đều là không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$s>0$$, bất đẳng thức Markov áp dụng cho $$e^{s(S_n-\mathbb E[S_n])}$$ cho

$$
\mathbb P(S_n-\mathbb E[S_n]\ge t)
\le e^{-st}\,\mathbb E[e^{s(S_n-\mathbb E[S_n])}].
$$

Sự độc lập là yếu tố của sự mong đợi trong một sản phẩm. Sử dụng phương pháp của Hoeffding cho mỗi yếu tố sẽ

$$
\mathbb E[e^{s(S_n-\mathbb E[S_n])}]
=\prod_{i=1}^n\mathbb E[e^{s(X_i-\mathbb E[X_i])}]
\le \exp\left(\frac{s^2V}{8}\right).
$$

Tỷ lệ biểu diễn trong đường biên kết quả là $$-st+s^2V/8$$. Nguồn phái sinh của nó là $$-t+sV/4$$, do đó mức tối thiểu của nó trên $$s>0$$ xảy ra ở $$s=4t/V$$. Tỷ lệ thay thế $$-2t^2/V$$.

Lấy cùng một đuôi trên được kết nối với $$-X_i$$, chiều rộng khoảng cách của nó vẫn là $$b_i-a_i$$, để kết nối với $$\mathbb P(S_n-\mathbb E[S_n]\le-t)$$ bằng cùng một số lượng. Thêm các ranh giới phía trên và phía dưới cho thấy sự bất đẳng thức hai bên.

</details>

### Từ cận độ lệch đến sự hội tụ {#from-deviation-bounds-to-convergence}

Giả sử $$X_1,X_2,\ldots$$ là IID và lấy các giá trị ở $$[a,b]$$ hầu chắc chắn, với $$a<b$$ và trung bình chung $$\mu$$. Với $$M_n=n^{-1}\sum_{i=1}^n X_i$$, lấy $$t=n\varepsilon$$ và $$V=n(b-a)^2$$ trong bất đẳng thức của Hoeffding:

$$
\mathbb P(\lvert M_n-\mu\rvert\ge\varepsilon)
\le 2\exp\left(-\frac{2n\varepsilon^2}{(b-a)^2}\right).
$$

Đối với quan sát Bernoulli với xác suất thành công $$p$$, $$M_n$$ là phần nhỏ được quan sát về thành công. Chebyshev giới hạn $$\mathbb P(\lvert M_n-p\rvert\ge\varepsilon)$$ bằng $$p(1-p)/(n\varepsilon^2)$$, và Hoeffding giới hạn nó bằng $$2e^{-2n\varepsilon^2}$$. Với mỗi dung lượng cố định $$\varepsilon>0$$, cả hai giới hạn đều có xu hướng đến 0 như $$n\to\infty$$. Đây chính là tiêu chí của sự hội tụ trong xác suất. Cố gắng tiếp tục với [Hội tụ của biến ngẫu nhiên]({{ '/vi/writing/probability/convergence-of-random-variables/' | relative_url }}) để xem tiêu chí này liên quan đến sự hội tụ trong trung bình, hầu chắc chắn hội tụ và hội tụ trong phân phối.

## Tài liệu tham khảo {#references}

- Hoeffding, W. (1963). [Probability inequalities for sums of bounded random variables](https://doi.org/10.1080/01621459.1963.10500830). *Journal of the American Statistical Association*, 58(301), 13–30.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
