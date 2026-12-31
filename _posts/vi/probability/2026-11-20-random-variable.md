---
title: "Biến ngẫu nhiên"
slug: random-variable
topics: [probability]
order: 80
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Giả sử ta tung một đồng xu hai lần và chỉ ghi lại số lần xuất hiện mặt ngửa. Ký hiệu $$H$$ là mặt ngửa và $$T$$ là mặt sấp. Hai kết quả $$HT$$ và $$TH$$ đều cho giá trị $$1$$, nên xác suất để có đúng một mặt ngửa bằng tổng xác suất của hai kết quả này. **Biến ngẫu nhiên** (random variable) cho biết giá trị nào được ghi nhận từ mỗi kết quả của phép thử. **Phân phối** (distribution) của biến ngẫu nhiên cho biết xác suất được gán cho các giá trị đó như thế nào. Ta sẽ dùng sự phân biệt này để tìm phân phối của một biến mới khi áp dụng một hàm lên biến ban đầu.

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất (probability space). Ký hiệu $$\mathcal B(\mathbb R)$$ chỉ $$\sigma-\text{algebra}$$ Borel trên $$\mathbb R$$, còn $$\lambda$$ chỉ độ đo Lebesgue (Lebesgue measure) trên $$\mathbb R$$. Ký hiệu a.s. (almost surely) nghĩa là điều kiện đang xét đúng với xác suất $$1$$.

## Biến ngẫu nhiên và phân phối {#random-variables-and-their-laws}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Biến ngẫu nhiên nhận giá trị thực)</p>

Một **biến ngẫu nhiên nhận giá trị thực** (real-valued random variable) là một ánh xạ đo được (measurable map) $$X:(\Omega,\mathcal F)\to(\mathbb R,\mathcal B(\mathbb R))$$. Cụ thể, với mọi $$B\in\mathcal B(\mathbb R)$$, ta có

$$
X^{-1}(B)=\{\omega\in\Omega:X(\omega)\in B\}\in\mathcal F.
$$

Ta viết gọn nghịch ảnh này là $$\{X\in B\}$$.

</div>

Nhờ tính đo được của $$X$$, các tập như $$\{X\le x\}$$ và $$\{a<X\le b\}$$ thuộc $$\mathcal F$$, nên có thể tính xác suất của chúng. Để kiểm tra tính đo được, chỉ cần chứng minh $$\{X\le t\}\in\mathcal F$$ với mọi số hữu tỉ $$t$$. Thật vậy, họ các tập con của $$\mathbb R$$ có nghịch ảnh thuộc $$\mathcal F$$ là một $$\sigma-\text{algebra}$$ vì phép lấy nghịch ảnh bảo toàn phần bù và hợp đếm được. Nếu họ này chứa các nửa đường thẳng $$(-\infty,t]$$ với $$t$$ hữu tỉ thì nó cũng chứa $$\mathcal B(\mathbb R)$$, vì các nửa đường thẳng đó sinh ra $$\sigma-\text{algebra}$$ Borel. Xem thêm bài [Không gian đo được]({{ '/vi/writing/probability/measurable-space/#measurable-functions' | relative_url }}).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối)</p>

**Phân phối** (distribution) của $$X$$ là độ đo ảnh (pushforward measure) $$\mu_X=X_*\mathbb P$$ trên $$\mathcal B(\mathbb R)$$, được xác định bởi

$$
\mu_X(B)=\mathbb P(X\in B),\qquad B\in\mathcal B(\mathbb R).
$$

Ta viết $$X\stackrel d=Y$$ khi $$\mu_X=\mu_Y$$ và nói rằng $$X$$ và $$Y$$ có cùng phân phối.

</div>

Nghịch ảnh của $$\mathbb R$$ là $$\Omega$$, nên $$\mu_X(\mathbb R)=1$$. Phép lấy nghịch ảnh bảo toàn các hợp rời nhau, nên tính cộng đếm được (countable additivity) của $$\mathbb P$$ cho tính cộng đếm được của $$\mu_X$$. Do đó, $$\mu_X$$ là một độ đo xác suất (probability measure).

Cùng phân phối chỉ nói về xác suất của các giá trị. Chẳng hạn, trong một lần tung đồng xu cân đối, hàm chỉ thị (indicator function) của biến cố (event) mặt ngửa và hàm chỉ thị của biến cố mặt sấp đều nhận $$0$$ và $$1$$ với xác suất $$1/2$$. Tại mỗi kết quả, một hàm nhận $$1$$ và hàm kia nhận $$0$$.

Khi tung đồng xu cân đối hai lần độc lập, bốn kết quả có cùng xác suất. Nếu $$X$$ đếm số mặt ngửa thì

$$
\mu_X(\{0\})=\frac14,\qquad
\mu_X(\{1\})=\frac12,\qquad
\mu_X(\{2\})=\frac14.
$$

Chẳng hạn, $$\mathbb P(0<X\le2)=3/4$$.

## Hàm phân phối tích lũy {#cumulative-distribution-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm phân phối tích lũy)</p>

**Hàm phân phối tích lũy** (cumulative distribution function, CDF) của $$X$$ cho biết xác suất để $$X$$ không vượt quá từng ngưỡng $$x$$. Ta định nghĩa

$$
F_X(x)=\mathbb P(X\le x)=\mu_X((-\infty,x]),\qquad x\in\mathbb R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất của CDF và tính duy nhất của phân phối)</p>

Hàm $$F_X$$ không giảm, liên tục phải, có giới hạn bằng $$0$$ tại $$-\infty$$ và bằng $$1$$ tại $$+\infty$$. Ký hiệu giới hạn trái tại $$x$$ là $$F_X(x^-)=\lim_{t\uparrow x}F_X(t)$$. Với mọi $$a<b$$ và $$x\in\mathbb R$$, ta có

$$
\mathbb P(a<X\le b)=F_X(b)-F_X(a),\qquad
\mathbb P(X=x)=F_X(x)-F_X(x^-).
$$

Hàm $$F_X$$ xác định duy nhất phân phối $$\mu_X$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$a<b$$ thì $$\{X\le a\}\subseteq\{X\le b\}$$. Do đó, $$F_X$$ không giảm. Lấy hiệu hai biến cố rồi tính xác suất, ta được công thức cho $$\mathbb P(a<X\le b)$$.

Nếu $$x_n\downarrow x$$ thì các biến cố $$\{X\le x_n\}$$ giảm dần về $$\{X\le x\}$$. Tính liên tục từ trên (continuity from above) của xác suất cho thấy $$F_X$$ liên tục phải. Nếu $$t_n\uparrow x$$ với $$t_n<x$$ thì các biến cố $$\{X\le t_n\}$$ tăng dần đến $$\{X<x\}$$. Tính liên tục từ dưới (continuity from below) cho $$F_X(x^-)=\mathbb P(X<x)$$. Lấy $$F_X(x)$$ trừ xác suất này, ta được $$\mathbb P(X=x)$$.

Vì $$X$$ nhận giá trị thực, các biến cố $$\{X\le n\}$$ tăng dần đến $$\Omega$$, còn các biến cố $$\{X\le -n\}$$ giảm dần về tập rỗng. Từ tính liên tục của xác suất và tính đơn điệu (monotonicity) của $$F_X$$, ta suy ra các giới hạn tại $$+\infty$$ và $$-\infty$$.

Hai phân phối có cùng CDF thì trùng nhau trên mọi nửa đường thẳng $$(-\infty,x]$$. Họ các nửa đường thẳng này là một $$\pi$$-system sinh ra $$\mathcal B(\mathbb R)$$. Theo định lý về tính duy nhất của độ đo hữu hạn (finite measure) trên một $$\pi$$-system sinh, hai phân phối trùng nhau trên mọi tập Borel (Borel set).

</details>

Với ví dụ đếm số mặt ngửa sau hai lần tung, hàm phân phối tích lũy là

$$
F_X(x)=
\begin{cases}
0,& x<0,\\
1/4,& 0\le x<1,\\
3/4,& 1\le x<2,\\
1,& x\ge2.
\end{cases}
$$

Bước nhảy tại $$x=1$$ có độ lớn $$3/4-1/4=1/2$$, đúng bằng xác suất xuất hiện một mặt ngửa.

## Mật độ và độ đo tham chiếu {#densities-and-reference-measures}

Để biểu diễn một phân phối bằng mật độ, ta chọn một **độ đo tham chiếu** (reference measure) rồi tích phân mật độ theo độ đo đó. Trên đường thẳng thực, độ đo Lebesgue đo độ dài của các khoảng. Trên một tập đếm được, độ đo đếm (counting measure) cho biết số phần tử của mỗi tập con.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục tuyệt đối và mật độ)</p>

Trên không gian đo được (measurable space) $$(S,\mathcal S)$$, độ đo $$\nu$$ **liên tục tuyệt đối (absolutely continuous) đối với** độ đo $$m$$, ký hiệu $$\nu\ll m$$, nếu với mọi $$A\in\mathcal S$$,

$$
m(A)=0\implies\nu(A)=0.
$$

Một **mật độ** của $$\nu$$ đối với $$m$$ là một hàm đo được không âm (nonnegative measurable function) $$f$$ thỏa mãn

$$
\nu(A)=\int_A f\,dm,\qquad A\in\mathcal S.
$$

Khi $$\nu=\mu_X$$ và $$m=\lambda$$, ta gọi mật độ $$f_X$$ là **hàm mật độ xác suất** (probability density function, PDF). Nếu phân phối của $$X$$ tập trung trên một tập đếm được $$D$$, mật độ theo độ đo đếm trên $$D$$ là **hàm khối xác suất** (probability mass function, PMF), ký hiệu $$p_X(t)=\mathbb P(X=t)$$.

</div>

Nếu $$D$$ đếm được và $$\mathbb P(X\in D)=1$$ thì tính cộng đếm được cho

$$
\mathbb P(X\in B)=\sum_{t\in D\cap B}p_X(t),\qquad
F_X(x)=\sum_{\substack{t\in D\\t\le x}}p_X(t).
$$

Nếu $$X$$ có mật độ theo độ đo Lebesgue, thì $$f_X\ge0$$ và $$\int_{\mathbb R}f_X\,d\lambda=1$$. Ngược lại, mỗi hàm đo được không âm $$f$$ có tích phân bằng $$1$$ xác định một độ đo xác suất qua công thức $$B\mapsto\int_B f\,d\lambda$$. Tính cộng đếm được ở đây là tính cộng của tích phân trên các tập đôi một rời nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính duy nhất của mật độ)</p>

Cho $$\nu$$ là một độ đo xác suất và $$m$$ là một độ đo $$\sigma$$-hữu hạn trên cùng một không gian đo được. Độ đo $$\nu$$ có mật độ đối với $$m$$ khi và chỉ khi $$\nu\ll m$$. Hai mật độ bất kỳ của $$\nu$$ đối với $$m$$ chỉ có thể khác nhau trên một tập có độ đo $$m$$ bằng không. Đặc biệt, $$X$$ có mật độ theo độ đo Lebesgue khi và chỉ khi $$\mu_X\ll\lambda$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f$$ là mật độ của $$\nu$$ đối với $$m$$ và $$m(A)=0$$ thì $$\nu(A)=\int_A f\,dm=0$$, vì tích phân của một hàm không âm trên một tập có độ đo bằng không luôn bằng $$0$$.

Nếu $$\nu\ll m$$, ta áp dụng định lý Radon–Nikodym vì $$m$$ là $$\sigma$$-hữu hạn và $$\nu$$ hữu hạn. Đạo hàm Radon–Nikodym (Radon–Nikodym derivative) $$d\nu/dm$$ là một hàm đo được không âm và là mật độ cần tìm.

Cho $$f$$ và $$g$$ là hai mật độ của $$\nu$$ đối với $$m$$. Cả hai đều khả tích vì mỗi hàm có tích phân bằng $$1$$. Đặt $$A=\{f>g\}$$. Khi đó

$$
\int_A(f-g)\,dm=\nu(A)-\nu(A)=0.
$$

Vì $$f-g$$ dương trên $$A$$, đẳng thức này buộc $$m(A)=0$$. Đổi vai trò của $$f$$ và $$g$$ cho $$m(\{g>f\})=0$$. Vậy $$f$$ và $$g$$ chỉ có thể khác nhau trên một tập có độ đo $$m$$ bằng không.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tính xác suất từ mật độ)</p>

Nếu $$X$$ có mật độ xác suất $$f_X$$ thì các công thức sau đúng với mọi $$x\in\mathbb R$$ và $$a<b$$.

$$
F_X(x)=\int_{-\infty}^{x}f_X(t)\,dt,\qquad
F_X(b)-F_X(a)=\int_a^b f_X(t)\,dt.
$$

Hàm $$F_X$$ liên tục tuyệt đối trên mỗi khoảng bị chặn. Đẳng thức $$F_X'=f_X$$ đúng ngoài một tập có độ đo Lebesgue bằng không. Tại mỗi điểm $$x$$ mà mật độ $$f_X$$ đang xét liên tục, ta có $$F_X'(x)=f_X(x)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Áp dụng công thức mật độ cho các tập $$(-\infty,x]$$ và $$(a,b]$$, ta được hai đẳng thức tích phân. Việc thêm hay bỏ đầu mút không làm thay đổi giá trị tích phân vì mỗi điểm có độ đo Lebesgue bằng không.

Trên một khoảng bị chặn, có thể viết $$F_X$$ dưới dạng tổng của một hằng số và tích phân Lebesgue (Lebesgue integral) của $$f_X$$ từ một mốc cố định đến $$x$$. Định lý cơ bản của giải tích đối với tích phân Lebesgue cho tính liên tục tuyệt đối (absolute continuity) và đẳng thức $$F_X'=f_X$$ ngoài một tập có độ đo Lebesgue bằng không.

Nếu $$f_X$$ liên tục tại $$x$$ thì với $$h\ne0$$, thương sai phân

$$
\frac{F_X(x+h)-F_X(x)}{h}
$$

là giá trị trung bình của $$f_X$$ trên khoảng có hai đầu mút $$x$$ và $$x+h$$. Trị tuyệt đối của hiệu giữa giá trị trung bình này và $$f_X(x)$$ không vượt quá cận trên đúng của $$\lvert f_X(t)-f_X(x)\rvert$$ trên khoảng đó. Nhờ tính liên tục tại $$x$$, cận này tiến về không khi $$h\to0$$.

</details>

Nếu $$U\sim\operatorname{Unif}(0,1)$$ thì mật độ của $$U$$ là $$\mathbf 1_{(0,1)}$$. Tích phân mật độ cho $$F_U(x)=0$$ khi $$x\le0$$, $$F_U(x)=x$$ khi $$0<x<1$$ và $$F_U(x)=1$$ khi $$x\ge1$$. Chẳng hạn, $$\mathbb P(1/4<U\le3/4)=1/2$$ và $$\mathbb P(U=1/2)=0$$. Xác suất của một khoảng là tích phân của mật độ trên khoảng đó, nên giá trị mật độ có thể lớn hơn $$1$$. Phân phối đều trên $$(0,1/2)$$ có mật độ bằng $$2$$ trong khoảng này.

Nếu CDF có bước nhảy tại một điểm thì điểm đó có xác suất dương, nên phân phối không thể có mật độ theo độ đo Lebesgue. Ngay cả khi CDF liên tục, mật độ vẫn có thể không tồn tại. Chẳng hạn, phân phối Cantor gán xác suất $$0$$ cho từng điểm nhưng gán xác suất $$1$$ cho tập Cantor, một tập có độ đo Lebesgue bằng không. Điều kiện cần và đủ để có mật độ là phân phối liên tục tuyệt đối (absolutely continuous distribution) đối với độ đo Lebesgue.

## Kỳ vọng, moment và phương sai {#expectation-moments-and-variance}

Từ phân phối của $$X$$, ta có thể tính kỳ vọng của $$X$$ hoặc của các hàm như $$X^2$$ và các lũy thừa bậc cao hơn. Những đại lượng này tóm tắt các đặc trưng của phân phối, chẳng hạn như giá trị trung bình và mức độ phân tán.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng)</p>

**Kỳ vọng** (expectation) của $$X$$ là tích phân Lebesgue của $$X$$ đối với độ đo xác suất $$\mathbb P$$.

$$
\mathbb E[X]=\int_\Omega X\,d\mathbb P.
$$

Nếu $$X\ge0$$ thì kỳ vọng luôn xác định và nhận giá trị trong $$[0,\infty]$$. Với biến ngẫu nhiên nhận giá trị thực bất kỳ, đặt $$X^+=\max(X,0)$$ và $$X^-=\max(-X,0)$$. Khi ít nhất một trong hai kỳ vọng ở vế phải hữu hạn, ta đặt

$$
\mathbb E[X]=\mathbb E[X^+]-\mathbb E[X^-].
$$

Nếu cả hai kỳ vọng đều vô hạn thì $$\mathbb E[X]$$ không xác định. Kỳ vọng hữu hạn khi và chỉ khi $$\mathbb E[\lvert X\rvert]<\infty$$. Khi đó, ta nói $$X$$ **khả tích** và gọi $$\mathbb E[X]$$ là **giá trị trung bình** của $$X$$.

</div>

Với hai biến ngẫu nhiên khả tích $$X,Y$$ trên cùng một không gian xác suất và hai hằng số $$a,b\in\mathbb R$$, tính tuyến tính của tích phân Lebesgue cho

$$
\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y].
$$

Theo tính đơn điệu, nếu $$X\le Y$$ a.s. thì $$\mathbb E[X]\le\mathbb E[Y]$$. Với hằng số $$c$$, ta có $$\mathbb E[c]=c$$. Với biến cố $$A$$, kỳ vọng của hàm chỉ thị bằng xác suất của biến cố đó, tức là $$\mathbb E[\mathbf 1_A]=\mathbb P(A)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính kỳ vọng theo phân phối)</p>

Cho $$h:\mathbb R\to\mathbb R$$ là một hàm đo được (measurable function) Borel. Nếu $$h(X)\ge0$$ a.s. hoặc $$\mathbb E[\lvert h(X)\rvert]<\infty$$ thì

$$
\mathbb E[h(X)]=\int_{\mathbb R}h(t)\,d\mu_X(t).
$$

Nếu $$X$$ nhận giá trị trong một tập đếm được $$D$$ với xác suất $$1$$, ta có công thức tổng. Nếu $$X$$ có mật độ $$f_X$$, ta có công thức tích phân theo mật độ.

$$
\mathbb E[h(X)]=\sum_{t\in D}h(t)p_X(t),
\qquad
\mathbb E[h(X)]=\int_{\mathbb R}h(t)f_X(t)\,dt.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo định nghĩa, $$\mathbb E[h(X)]=\int_\Omega h\circ X\,d\mathbb P$$. Vì $$\mu_X=X_*\mathbb P$$, công thức đổi biến qua độ đo ảnh cho đẳng thức với tích phân của $$h$$ theo $$\mu_X$$. Xem [Đổi biến qua độ đo ảnh]({{ '/vi/writing/probability/lebesgue-integral/#change-of-variables-under-a-pushforward' | relative_url }}).

Khi $$h$$ là hàm chỉ thị của tập Borel $$B$$, cả công thức tổng trong trường hợp rời rạc và công thức tích phân trong trường hợp có mật độ đều thu về cách tính $$\mu_X(B)$$. Tính tuyến tính mở rộng kết quả sang các hàm đơn giản (simple function) không âm. Xấp xỉ một hàm đo được không âm bằng một dãy hàm đơn giản tăng dần rồi áp dụng định lý hội tụ đơn điệu (monotone convergence theorem), ta được kết quả cho mọi hàm đo được không âm.

Nếu $$h(X)\ge0$$ a.s. thì phần âm (negative part) có tích phân bằng không. Nếu $$h(X)$$ khả tích, áp dụng công thức cho hai phần không âm $$h^+$$ và $$h^-$$ rồi lấy hiệu hai tích phân hữu hạn. Chọn $$h(t)=t$$ thì ta được công thức tính $$\mathbb E[X]$$ khi $$X$$ khả tích.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Moment)</p>

Cho số nguyên $$k\ge1$$. **Moment tuyệt đối (absolute moment) bậc** $$k$$ là $$\mathbb E[\lvert X\rvert^k]\in[0,\infty]$$. Khi đại lượng này hữu hạn, đặt $$m_1=\mathbb E[X]$$. **Moment thô (raw moment) bậc** $$k$$ và **moment trung tâm (central moment) bậc** $$k$$ lần lượt là

$$
m_k=\mathbb E[X^k],\qquad c_k=\mathbb E[(X-m_1)^k].
$$

Moment thô lấy mốc $$0$$, còn moment trung tâm lấy mốc là giá trị trung bình $$m_1$$.

</div>

Chẳng hạn, khi các moment tương ứng hữu hạn, ta có

$$
m_1=\mathbb E[X],\qquad m_2=\mathbb E[X^2],\qquad
c_1=0,\qquad c_2=\mathbb E[(X-m_1)^2].
$$

Nếu $$\mathbb E[\lvert X\rvert^k]<\infty$$ và $$1\le j\le k$$ thì $$\mathbb E[\lvert X\rvert^j]<\infty$$. Thật vậy, với $$\lvert x\rvert\le1$$ thì $$\lvert x\rvert^j\le1$$. Với $$\lvert x\rvert>1$$ thì $$\lvert x\rvert^j\le\lvert x\rvert^k$$. Do đó, lấy kỳ vọng trong bất đẳng thức $$\lvert X\rvert^j\le1+\lvert X\rvert^k$$ cho thấy mọi moment tuyệt đối bậc không quá $$k$$ đều hữu hạn. Đặc biệt, $$m_1$$ hữu hạn. Moment trung tâm bậc $$k$$ cũng hữu hạn nhờ bất đẳng thức

$$
\lvert X-m_1\rvert^k
\le2^{k-1}\bigl(\lvert X\rvert^k+\lvert m_1\rvert^k\bigr).
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phương sai và độ lệch chuẩn)</p>

Với biến ngẫu nhiên khả tích $$X$$ có giá trị trung bình $$m_1$$, **phương sai** (variance) là kỳ vọng của bình phương độ lệch khỏi $$m_1$$.

$$
\operatorname{Var}(X)=\mathbb E[(X-m_1)^2].
$$

Đây là moment trung tâm bậc hai, có thể bằng $$+\infty$$. **Độ lệch chuẩn** (standard deviation) là $$\sigma_X=\sqrt{\operatorname{Var}(X)}$$. Nhờ lấy căn bậc hai, độ lệch chuẩn có cùng đơn vị đo với $$X$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất cơ bản của phương sai)</p>

Nếu $$\mathbb E[X^2]<\infty$$ thì với mọi $$a,b\in\mathbb R$$,

$$
\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2,\qquad
\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X).
$$

Hơn nữa, $$\operatorname{Var}(X)=0$$ khi và chỉ khi $$X=\mathbb E[X]$$ a.s.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các bất đẳng thức về moment ở trên cho thấy $$X$$ và $$(X-m_1)^2$$ đều khả tích khi moment bậc hai hữu hạn. Khai triển bình phương rồi lấy kỳ vọng, ta được

$$
\begin{aligned}
\mathbb E[(X-m_1)^2]
&=\mathbb E[X^2]-2m_1\mathbb E[X]+m_1^2\\
&=\mathbb E[X^2]-m_1^2.
\end{aligned}
$$

Đặt $$Y=aX+b$$. Tính tuyến tính cho $$\mathbb E[Y]=am_1+b$$, nên $$Y-\mathbb E[Y]=a(X-m_1)$$. Bình phương hai vế rồi lấy kỳ vọng, ta được công thức cho $$\operatorname{Var}(aX+b)$$.

Bình phương $$(X-m_1)^2$$ không âm. Kỳ vọng của nó bằng không khi và chỉ khi $$(X-m_1)^2=0$$ a.s., hay tương đương, khi $$X=m_1$$ a.s.

</details>

Nếu $$0<\sigma_X<\infty$$, biến chuẩn hóa $$Z=(X-m_1)/\sigma_X$$ có kỳ vọng bằng $$0$$ và phương sai bằng $$1$$. Khi hữu hạn, các moment $$\mathbb E[Z^k]=c_k/\sigma_X^k$$ được gọi là **moment chuẩn hóa** (standardized moment) của $$X$$. Moment chuẩn hóa bậc ba $$c_3/\sigma_X^3$$ là **hệ số bất đối xứng** (skewness), còn moment chuẩn hóa bậc bốn $$c_4/\sigma_X^4$$ là **độ nhọn** (kurtosis).

<details class="math-proof" markdown="block">
<summary>Ví dụ về moment của phân phối đều</summary>

Cho $$U\sim\operatorname{Unif}(0,1)$$. Mật độ của $$U$$ bằng $$1$$ trên $$(0,1)$$, nên với mọi số nguyên $$k\ge1$$,

$$
m_k=\mathbb E[U^k]=\int_0^1 u^k\,du=\frac1{k+1}.
$$

Cụ thể, $$m_1=1/2$$ và $$m_2=1/3$$, nên $$\operatorname{Var}(U)=1/3-(1/2)^2=1/12$$. Để tính moment trung tâm, đổi biến $$v=u-1/2$$. Khi đó

$$
c_k=\int_{-1/2}^{1/2}v^k\,dv.
$$

Với $$k=3$$, hàm dưới dấu tích phân là hàm lẻ trên một khoảng đối xứng, nên $$c_3=0$$. Với $$k=4$$, hàm dưới dấu tích phân là hàm chẵn, do đó $$c_4=2\int_0^{1/2}v^4\,dv=1/80$$.

</details>

Kỳ vọng có thể hữu hạn trong khi phương sai vô hạn. Chẳng hạn, với $$\alpha>1$$, hàm

$$
f_X(x)=\alpha x^{-\alpha-1}\mathbf 1_{[1,\infty)}(x)
$$

được hiểu là bằng $$0$$ khi $$x<1$$ và có tích phân bằng $$1$$. Moment tuyệt đối bậc $$k$$ là

$$
\mathbb E[\lvert X\rvert^k]=\alpha\int_1^\infty x^{k-\alpha-1}\,dx,
$$

hữu hạn khi và chỉ khi $$k<\alpha$$. Vì vậy, nếu $$1<\alpha\le2$$ thì $$m_1$$ hữu hạn nhưng $$\mathbb E[X^2]=+\infty$$. Phương sai cũng vô hạn, vì nếu $$\mathbb E[(X-m_1)^2]$$ hữu hạn thì bất đẳng thức $$X^2\le2(X-m_1)^2+2m_1^2$$ sẽ kéo theo moment bậc hai hữu hạn.

## Biến đổi một biến ngẫu nhiên {#transforming-a-random-variable}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối sau phép biến đổi)</p>

Cho $$g:\mathbb R\to\mathbb R$$ là hàm đo được Borel và đặt $$Y=g(X)$$. Khi đó, $$Y$$ là một biến ngẫu nhiên có phân phối $$\mu_Y=g_*\mu_X$$. Với mọi tập Borel $$B$$ và mọi $$y\in\mathbb R$$,

$$
\mu_Y(B)=\mu_X(g^{-1}(B)),\qquad
F_Y(y)=\mathbb P(g(X)\le y).
$$

Nếu $$X$$ có mật độ $$f_X$$ theo độ đo Lebesgue thì

$$
F_Y(y)=\int_{\{x:g(x)\le y\}}f_X(x)\,dx.
$$

Nếu phân phối của $$X$$ tập trung trên một tập đếm được $$D$$ với hàm khối xác suất $$p_X$$ thì

$$
p_Y(y)=\sum_{\substack{x\in D\\g(x)=y}}p_X(x).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với tập Borel $$B$$, ta có

$$
Y^{-1}(B)=X^{-1}(g^{-1}(B))\in\mathcal F
$$

vì $$X$$ và $$g$$ đều đo được. Theo định nghĩa của $$\mu_X$$, xác suất của nghịch ảnh này bằng $$\mu_X(g^{-1}(B))$$, đúng với công thức độ đo ảnh.

Chọn $$B=(-\infty,y]$$. Khi đó, nghịch ảnh của $$B$$ qua $$g$$ là $$\{x:g(x)\le y\}$$. Nếu $$X$$ có mật độ thì tích phân mật độ của $$X$$ trên tập này cho $$F_Y(y)$$.

Trong trường hợp rời rạc, chọn $$B=\{y\}$$. Trên biến cố $$\{X\in D\}$$ có xác suất $$1$$, biến cố $$\{Y=y\}$$ là hợp rời nhau của các biến cố $$\{X=x\}$$ với $$x\in D$$ và $$g(x)=y$$. Cộng xác suất của các biến cố đó, ta được công thức cho $$p_Y(y)$$.

</details>

Chẳng hạn, cho $$X$$ là số mặt ngửa sau hai lần tung đồng xu cân đối độc lập và đặt $$Y=(X-1)^2$$. Có đúng một mặt ngửa thì $$Y=0$$, với xác suất $$1/2$$. Nếu có hai mặt ngửa hoặc cả hai lần đều ra mặt sấp thì $$Y=1$$, nên $$\mathbb P(Y=1)=1/4+1/4=1/2$$.

Ký hiệu $$g^{-1}(B)$$ chỉ nghịch ảnh của tập $$B$$, nên công thức độ đo ảnh áp dụng cho mọi hàm đo được $$g$$. Nếu $$g$$ đơn điệu nghiêm ngặt trên một khoảng chứa $$X$$ với xác suất $$1$$, ta còn có thể dùng hàm ngược trên khoảng này. Với $$y$$ thuộc ảnh của khoảng qua $$g$$, đặt $$x_y=g^{-1}(y)$$. Khi $$g$$ tăng nghiêm ngặt, điều kiện $$g(X)\le y$$ tương đương với $$X\le x_y$$ trên khoảng đang xét. Khi $$g$$ giảm nghiêm ngặt, điều kiện tương ứng là $$X\ge x_y$$. Vì vậy,

$$
F_Y(y)=
\begin{cases}
F_X(x_y),&g\text{ tăng nghiêm ngặt},\\
1-F_X(x_y^-),&g\text{ giảm nghiêm ngặt}.
\end{cases}
$$

Ở trường hợp giảm, ta lấy phần bù của biến cố $$\{X<x_y\}$$ để tính $$\mathbb P(X\ge x_y)$$. Dùng giới hạn trái vì giá trị $$X=x_y$$ vẫn thỏa điều kiện. Nếu $$X$$ có mật độ theo độ đo Lebesgue thì $$F_X(x_y^-)=F_X(x_y)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đổi biến một chiều để tính mật độ)</p>

Giả sử $$X$$ có mật độ $$f_X$$ và $$\mathbb P(X\in I)=1$$ với một khoảng mở $$I$$. Cho $$g:I\to J$$ là một song ánh khả vi liên tục lên khoảng mở $$J$$, với $$g'(x)\ne0$$ trên $$I$$. Đặt $$Y=g(X)$$ trên biến cố $$\{X\in I\}$$ và $$Y=0$$ bên ngoài biến cố này. Ký hiệu hàm ngược trên $$J$$ là $$h=g^{-1}$$. Một mật độ của $$Y$$ được cho bởi

$$
f_Y(y)=
\begin{cases}
f_X(h(y))\,\lvert h'(y)\rvert
=\dfrac{f_X(h(y))}{\lvert g'(h(y))\rvert},& y\in J,\\[6pt]
0,&y\notin J.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo định lý hàm ngược, $$h'(y)=1/g'(h(y))$$. Vì $$g'$$ liên tục và không triệt tiêu trên khoảng $$I$$, đạo hàm này có dấu không đổi. Do đó, $$g$$ và $$h$$ đều đơn điệu nghiêm ngặt.

Với tập Borel $$B$$, vì $$X\in I$$ với xác suất $$1$$, ta có

$$
\mathbb P(Y\in B)=\int_{g^{-1}(B\cap J)} f_X(x)\,dx.
$$

Ta đổi biến $$x=h(y)$$ để đưa tích phân về miền $$B\cap J$$. Thừa số $$\lvert h'(y)\rvert$$ xuất hiện do sự thay đổi độ dài. Cụ thể, với $$c<d$$ thuộc $$J$$, độ dài của ảnh của $$(c,d]$$ qua $$h$$ là

$$
\lambda\bigl(h((c,d])\bigr)
=\lvert h(d)-h(c)\rvert
=\int_c^d \lvert h'(y)\rvert\,dy.
$$

Trị tuyệt đối bảo đảm công thức đúng cho cả hàm tăng và hàm giảm.

Do đó, hai độ đo trên $$J$$ xác định bởi $$A\mapsto\lambda(h(A))$$ và $$A\mapsto\int_A\lvert h'(y)\rvert\,dy$$ trùng nhau trên các khoảng nửa mở dạng $$(c,d]$$. Cả hai hữu hạn trên các khoảng con compact của $$J$$. Ta có thể phủ $$J$$ bằng một dãy tăng các khoảng nửa mở có bao đóng (closure) compact nằm trong $$J$$. Áp dụng định lý về tính duy nhất của độ đo trên một $$\pi$$-system sinh, ta suy ra hai độ đo trùng nhau trên mọi tập Borel trong $$J$$.

Đẳng thức giữa hai độ đo cho công thức đổi biến đối với hàm chỉ thị của tập Borel. Dùng tính tuyến tính và xấp xỉ tăng bằng hàm đơn giản, ta mở rộng công thức cho các hàm đo được không âm. Áp dụng cho hàm

$$
y\mapsto\mathbf 1_{B\cap J}(y)f_X(h(y)),
$$

ta thu được

$$
\mathbb P(Y\in B)
=\int_{B\cap J} f_X(h(y))\,\lvert h'(y)\rvert\,dy.
$$

Đẳng thức đúng với mọi tập Borel $$B$$, nên hàm đã nêu là một mật độ của $$Y$$.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ về phép biến đổi affine</summary>

Cho $$Y=a+bX$$ với $$b\ne0$$. Hàm ngược là $$h(y)=(y-a)/b$$ và $$\lvert h'(y)\rvert=1/\lvert b\rvert$$, nên

$$
f_Y(y)=\frac1{\lvert b\rvert}\,f_X\!\left(\frac{y-a}{b}\right).
$$

Chẳng hạn, nếu $$X\sim\operatorname{Unif}(0,1)$$ và $$Y=3-2X$$ thì $$Y$$ nhận giá trị trong $$(1,3)$$ với xác suất $$1$$. Mật độ bằng $$1/2$$ trên khoảng này và có tích phân bằng $$1$$. Để kiểm tra bằng CDF, lưu ý rằng phép biến đổi là hàm giảm. Do đó, với $$1<y<3$$,

$$
F_Y(y)=\mathbb P\!\left(X\ge\frac{3-y}{2}\right)
=1-\frac{3-y}{2}=\frac{y-1}{2}.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mật độ qua nhiều nhánh nghịch đảo)</p>

Giả sử $$X$$ có mật độ $$f_X$$ và thuộc hợp của một họ hữu hạn hoặc đếm được các khoảng mở đôi một rời nhau $$I_j$$ với xác suất $$1$$. Cho $$g$$ là hàm đo được Borel. Trên mỗi $$I_j$$, giả sử hàm hạn chế $$g_j$$ của $$g$$ là một song ánh khả vi liên tục lên khoảng mở $$J_j$$, với đạo hàm không triệt tiêu trên $$I_j$$. Ký hiệu $$h_j=g_j^{-1}$$. Khi đó, $$Y=g(X)$$ có mật độ

$$
f_Y(y)=\sum_{j:\,y\in J_j} f_X(h_j(y))\,\lvert h_j'(y)\rvert,
$$

với quy ước tổng rỗng bằng không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các biến cố $$\{X\in I_j\}$$ đôi một rời nhau và hợp của chúng có xác suất $$1$$. Tách biến cố $$\{Y\in B\}$$ theo các biến cố này, ta được

$$
\mathbb P(Y\in B)
=\sum_j\int_{g_j^{-1}(B\cap J_j)} f_X(x)\,dx.
$$

Đổi biến riêng trên mỗi nhánh bằng $$x=h_j(y)$$, ta viết được số hạng ứng với $$j$$ dưới dạng

$$
\int_{B\cap J_j}f_X(h_j(y))\,\lvert h_j'(y)\rvert\,dy.
$$

Mỗi số hạng không âm, nên định lý hội tụ đơn điệu cho phép đưa tổng theo $$j$$ vào trong tích phân trên $$B$$. Ta thu được công thức mật độ ở trên. Tại những điểm thuộc ảnh của nhiều nhánh, mật độ là tổng đóng góp của các nhánh đó.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ về bình phương một biến phân phối đều trên khoảng không đối xứng</summary>

Cho $$X\sim\operatorname{Unif}(-1,2)$$ và $$Y=X^2$$. Mật độ của $$X$$ bằng $$1/3$$ trên $$(-1,2)$$. Vì $$\mathbb P(X=0)=0$$, ta xét hai nhánh trên $$(-1,0)$$ và $$(0,2)$$. Hàm ngược của nhánh âm là $$-\sqrt y$$ khi $$0<y<1$$. Hàm ngược của nhánh dương là $$\sqrt y$$ khi $$0<y<4$$. Trị tuyệt đối của đạo hàm hai hàm ngược đều bằng $$1/(2\sqrt y)$$. Vì vậy, một mật độ của $$Y$$ là

$$
f_Y(y)=
\begin{cases}
1/(3\sqrt y),&0<y<1,\\
1/(6\sqrt y),&1<y<4,\\
0,&\text{các trường hợp còn lại}.
\end{cases}
$$

Khi $$0<y<1$$, cả hai nghiệm của phương trình $$x^2=y$$ đều thuộc $$(-1,2)$$. Khi $$1<y<4$$, chỉ nghiệm dương thuộc khoảng này. Để kiểm tra bằng CDF, với $$y\ge0$$ ta lấy độ dài phần giao của $$[-\sqrt y,\sqrt y]$$ với $$(-1,2)$$ rồi chia cho $$3$$. Kết quả là

$$
F_Y(y)=
\begin{cases}
0,&y\le0,\\
2\sqrt y/3,&0<y<1,\\
(1+\sqrt y)/3,&1\le y<4,\\
1,&y\ge4.
\end{cases}
$$

Hàm này liên tục tại các điểm nối. Lấy đạo hàm trên $$(0,1)$$ và $$(1,4)$$, ta thu lại mật độ tương ứng.

</details>

Cuối cùng, xét $$X\sim\operatorname{Unif}(-1,1)$$ và $$Y=\max\{0,X\}$$. Phép biến đổi đưa cả khoảng $$(-1,0]$$ về $$0$$, nên $$\mathbb P(Y=0)=1/2$$. Trên $$(0,1)$$, phép biến đổi giữ nguyên giá trị của $$X$$, nên phần phân phối trên khoảng này có mật độ $$1/2$$. Với mọi tập Borel $$B$$,

$$
\mu_Y(B)=\tfrac12\mathbf 1_B(0)+\tfrac12\lambda(B\cap(0,1)).
$$

CDF bằng $$0$$ khi $$y<0$$, bằng $$(1+y)/2$$ khi $$0\le y<1$$ và bằng $$1$$ khi $$y\ge1$$. Đạo hàm trên $$(0,1)$$ cho mật độ của phần liên tục, còn bước nhảy tại $$0$$ cho xác suất tập trung tại điểm này. Công thức độ đo ảnh mô tả được cả hai phần. Vì $$\mu_Y(\{0\})>0$$ nhưng $$\lambda(\{0\})=0$$, toàn bộ phân phối của $$Y$$ không có mật độ theo độ đo Lebesgue.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
