---
title: "Phân phối hình học"
slug: geometric-distribution
topics: [statistics]
order: 30
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Phân phối hình học mô tả số lần thử cần chờ đến lần thành công đầu tiên. Chẳng hạn, nếu mỗi lần thử kết nối thành công độc lập với cùng xác suất, số lần thử cho đến khi kết nối được có phân phối hình học. Các lần thử là [phép thử Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}) với xác suất thành công $$p$$ và xác suất thất bại $$q=1-p$$.

## Hai quy ước đếm thời gian chờ {#two-conventions-for-counting-the-wait}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối hình học)</p>

Cho $$X_1,X_2,\ldots$$ là các biến độc lập, cùng có phân phối $$\operatorname{Bernoulli}(p)$$ với $$0<p\le1$$. Đặt

$$
T=\inf\{j\ge1:X_j=1\},\qquad W=T-1,
$$

với quy ước $$\inf\varnothing=\infty$$. Biến $$T$$ đếm **số phép thử tính đến và kể cả lần thành công đầu tiên**, với các giá trị hữu hạn trong $$\{1,2,\ldots\}$$. Trong bài này, ký hiệu $$T\sim\operatorname{Geom}(p)$$ dùng quy ước đó. Biến $$W$$ đếm **số lần thất bại trước lần thành công đầu tiên**, với các giá trị hữu hạn trong $$\{0,1,\ldots\}$$. Một số tài liệu dùng tên phân phối hình học cho biến $$W$$.

</div>

Ví dụ, nếu lần thành công đầu tiên xảy ra ở phép thử thứ tư thì $$T=4$$ và $$W=3$$. Khi $$p=1$$, ta có $$T=1$$ và $$W=0$$ a.s. Nếu xét $$p=0$$, tất cả các phép thử đều thất bại a.s. và thời gian chờ là vô hạn.

## Hàm khối xác suất, hàm sống sót và phân vị {#probability-mass-survival-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của thời điểm thành công đầu tiên)</p>

Với $$0<p<1$$, hàm khối xác suất và xác suất chờ quá $$k$$ phép thử được cho bởi

$$
\begin{aligned}
\mathbb P(T=k)&=q^{k-1}p, &&k=1,2,\ldots,\\
\mathbb P(T>k)&=q^k, &&k=0,1,2,\ldots,\\
\mathbb P(W=j)&=q^jp, &&j=0,1,2,\ldots.
\end{aligned}
$$

Hàm phân phối của $$T$$ bằng $$F_T(x)=0$$ khi $$x<1$$, và $$F_T(x)=1-q^{\lfloor x\rfloor}$$ khi $$x\ge1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Biến cố $$\{T=k\}$$ xảy ra khi $$k-1$$ phép thử đầu thất bại và phép thử thứ $$k$$ thành công. Tính độc lập cho xác suất $$q^{k-1}p$$. Biến cố $$\{T>k\}$$ xảy ra khi cả $$k$$ phép thử đầu thất bại, nên có xác suất $$q^k$$. Khi $$k=0$$, biến cố này có xác suất $$1$$.

Dãy biến cố $$\{T>k\}$$ giảm về $$\{T=\infty\}$$. Vì $$q^k\to0$$, tính liên tục của xác suất từ trên cho $$\mathbb P(T=\infty)=0$$. Tổng các xác suất điểm là $$p\sum_{k=1}^{\infty}q^{k-1}=p/(1-q)=1$$.

Từ $$W=T-1$$, ta có $$\mathbb P(W=j)=\mathbb P(T=j+1)$$. Với $$x\ge1$$, vì $$T$$ nhận giá trị nguyên a.s. nên $$\mathbb P(T\le x)=1-\mathbb P(T>\lfloor x\rfloor)$$, cho công thức của $$F_T$$.

</details>

Tỷ số hai xác suất liên tiếp là $$\mathbb P(T=k+1)/\mathbb P(T=k)=q<1$$. Vì vậy, xác suất lớn nhất tại $$k=1$$ và đây là mốt duy nhất. Với số nguyên $$1\le a\le b$$, biến cố $$\{a\le T\le b\}$$ được tính bằng cách lấy $$\{T>a-1\}$$ bỏ đi $$\{T>b\}$$.

$$
\mathbb P(a\le T\le b)=q^{a-1}-q^b.
$$

Với $$0<u<1$$, phân vị $$Q_T(u)$$ là số nguyên dương nhỏ nhất $$k$$ thỏa $$F_T(k)\ge u$$. Bất đẳng thức này tương đương với $$q^k\le1-u$$. Lấy logarit hai vế rồi chia cho $$\log q<0$$, ta được $$k\ge\log(1-u)/\log q$$. Làm tròn lên cho phân vị cần tìm.

$$
Q_T(u)=\left\lceil\frac{\log(1-u)}{\log q}\right\rceil,\qquad
Q_W(u)=Q_T(u)-1.
$$

Từ $$W=T-1$$, mọi phân vị của $$W$$ nhỏ hơn phân vị tương ứng của $$T$$ đúng một đơn vị. Với $$0<p<1$$, phân vị mức $$u=1$$ là $$+\infty$$ vì $$F_T(x)<1$$ với mọi $$x$$ hữu hạn.

**Ví dụ.** Giả sử mỗi lần thử có xác suất thành công $$0.2$$. Xác suất thành công lần đầu **ở đúng lần thử thứ tư** là $$\mathbb P(T=4)=0.8^3(0.2)=0.1024$$. Xác suất thành công **chậm nhất ở lần thử thứ tư** là $$\mathbb P(T\le4)=1-0.8^4=0.5904$$. Để xác suất thành công đạt ít nhất $$0.95$$, cần tối thiểu $$\lceil\log(0.05)/\log(0.8)\rceil=14$$ lần thử.

## Tính không nhớ và hàm nguy cơ rời rạc {#memorylessness-and-the-discrete-hazard}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính không nhớ đặc trưng cho phân phối hình học)</p>

Nếu $$T\sim\operatorname{Geom}(p)$$ với $$0<p<1$$ thì với mọi số nguyên $$m,n\ge0$$,

$$
\mathbb P(T>m+n\mid T>m)=\mathbb P(T>n).
$$

Ngược lại, nếu $$T$$ nhận giá trị nguyên dương và hữu hạn a.s., đồng thời thỏa đẳng thức trên mỗi khi $$\mathbb P(T>m)>0$$, thì $$T$$ có phân phối hình học với một tham số $$p\in(0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Chiều thuận.** Vì $$\{T>m+n\}\subseteq\{T>m\}$$, xác suất có điều kiện bằng $$q^{m+n}/q^m=q^n=\mathbb P(T>n)$$.

**Chiều đảo.** Đặt $$G(k)=\mathbb P(T>k)$$ và $$q=G(1)$$. Nếu $$q=0$$ thì $$T=1$$ a.s., ứng với $$p=1$$. Nếu $$q>0$$, từ $$G(0)=1$$ và giả thiết không nhớ với $$m=k$$, $$n=1$$, ta được $$G(k+1)=G(k)q$$ mỗi khi $$G(k)>0$$. Quy nạp cho $$G(k)=q^k>0$$ với mọi $$k\ge0$$. Do $$T$$ hữu hạn a.s., $$G(k)\to0$$, nên $$q<1$$. Lấy hiệu hai xác suất đuôi liên tiếp, ta có $$\mathbb P(T=k)=G(k-1)-G(k)=q^{k-1}(1-q)$$, tức phân phối hình học với $$p=1-q$$.

</details>

Biết $$T>m$$ nghĩa là $$m$$ phép thử đầu đều thất bại. Khi đó, số phép thử còn phải chờ $$T-m$$ có cùng phân phối với $$T$$ lúc bắt đầu. Chẳng hạn, sau sáu lần thất bại với $$p=0.2$$, xác suất thành công trong bốn lần thử tiếp theo vẫn bằng $$1-0.8^4=0.5904$$.

**Hàm nguy cơ rời rạc** $$h(k)$$ là xác suất thành công lần đầu tại phép thử thứ $$k$$ với điều kiện $$k-1$$ phép thử trước đều thất bại. Vì $$T$$ nhận giá trị nguyên, điều kiện này tương đương với $$T\ge k$$.

$$
h(k)=\mathbb P(T=k\mid T\ge k)
=\frac{p q^{k-1}}{q^{k-1}}=p.
$$

Ngược lại, nếu $$h(k)=p$$ tại mỗi phép thử có $$\mathbb P(T\ge k)>0$$, thì $$\mathbb P(T=k)=p\,\mathbb P(T>k-1)$$. Lấy hiệu, ta được $$\mathbb P(T>k)=(1-p)\mathbb P(T>k-1)$$. Đẳng thức cũng đúng khi $$\mathbb P(T>k-1)=0$$ vì hai vế đều bằng $$0$$. Bắt đầu từ $$\mathbb P(T>0)=1$$, ta thu lại xác suất đuôi của phân phối hình học.

Nếu các lần thử vẫn độc lập nhưng có xác suất thành công lần lượt là $$p_1,p_2,\ldots$$, thì xác suất thất bại trong $$k$$ phép thử đầu là $$\prod_{j=1}^k(1-p_j)$$. Tại phép thử $$k$$, hàm nguy cơ bằng $$p_k$$ nếu biến cố $$T\ge k$$ có xác suất dương.

## Kỳ vọng, moment và các hàm sinh {#expectations-moments-and-generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng và phương sai của hai dạng biến đếm)</p>

Với $$0<p\le1$$, kỳ vọng, moment bậc hai và phương sai của $$T$$ lần lượt là

$$
\mathbb E[T]=\frac1p,\qquad
\mathbb E[T^2]=\frac{2-p}{p^2},\qquad
\operatorname{Var}(T)=\frac{q}{p^2}.
$$

Vì $$W=T-1$$, kỳ vọng của $$W$$ bằng $$q/p$$ và phương sai của $$W$$ bằng $$q/p^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xét $$0<p<1$$. Với số nguyên dương $$t$$, ta có $$t=\sum_{k=0}^{t-1}1$$ và $$t^2=\sum_{k=0}^{t-1}(2k+1)$$. Đẳng thức thứ hai do $$2k+1=(k+1)^2-k^2$$. Thay $$t$$ bằng $$T$$ rồi viết mỗi tổng dưới dạng tổng vô hạn có chỉ thị $$\mathbf 1_{\{T>k\}}$$. Vì các số hạng không âm, định lý Tonelli cho phép lấy kỳ vọng từng số hạng.

$$
\begin{aligned}
\mathbb E[T]
&=\sum_{k=0}^{\infty}\mathbb P(T>k)=\sum_{k=0}^{\infty}q^k
=\frac1p,\\
\mathbb E[T^2]
&=\sum_{k=0}^{\infty}(2k+1)q^k
=\frac{2q}{p^2}+\frac1p
=\frac{2-p}{p^2}.
\end{aligned}
$$

Để tính tổng thứ hai, lấy đạo hàm từng số hạng của $$\sum_{k=0}^{\infty}q^k=(1-q)^{-1}$$, rồi nhân với $$q$$. Ta thu được $$\sum_{k=0}^{\infty}kq^k=q/(1-q)^2$$. Cuối cùng, $$\operatorname{Var}(T)=\mathbb E[T^2]-(\mathbb E[T])^2=q/p^2$$. Trường hợp $$p=1$$ cũng cho đúng các giá trị vì $$T=1$$ a.s.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh, hàm đặc trưng và moment giai thừa)</p>

Với $$0<p<1$$, hai hàm sinh xác suất (PGF) của $$W$$ và $$T$$ là

$$
G_W(z)=\frac{p}{1-qz},\qquad G_T(z)=\frac{pz}{1-qz},
\qquad \lvert z\rvert<1/q.
$$

Hàm sinh moment $$M_T(t)=pe^t/(1-qe^t)$$ hữu hạn khi $$t<-\log q$$. Khi $$t\ge-\log q$$, kỳ vọng $$\mathbb E[e^{tT}]$$ bằng $$+\infty$$. Hàm đặc trưng $$\varphi_T(t)=pe^{it}/(1-qe^{it})$$ xác định với mọi $$t\in\mathbb R$$. Với số nguyên $$r\ge1$$, moment giai thừa bậc $$r$$ của số lần thất bại $$W$$ là

$$
\mathbb E[(W)_r]=r!\left(\frac qp\right)^r,
\qquad (W)_r=W(W-1)\cdots(W-r+1).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Hàm sinh và hàm đặc trưng.** Từ hàm khối của $$W$$, ta có $$G_W(z)=p\sum_{j=0}^{\infty}(qz)^j=p/(1-qz)$$ khi $$\lvert z\rvert<1/q$$. Vì $$T=W+1$$, $$G_T(z)=zG_W(z)$$. Thế $$z=e^t$$ cho hàm sinh moment khi $$qe^t<1$$. Khi $$qe^t\ge1$$, chuỗi các số hạng không âm định nghĩa $$\mathbb E[e^{tT}]$$ phân kỳ vì các số hạng không tiến về $$0$$. Thế $$z=e^{it}$$ cho hàm đặc trưng vì $$\lvert e^{it}\rvert=1<1/q$$.

**Moment giai thừa.** Có thể lấy đạo hàm theo từng số hạng của chuỗi xác suất tại $$z=1$$ vì bán kính hội tụ $$1/q$$ lớn hơn $$1$$. Đạo hàm bậc $$r$$ của $$z^j$$ tại $$1$$ bằng $$(j)_r$$, nên $$G_W^{(r)}(1)=\mathbb E[(W)_r]$$. Mặt khác, lấy đạo hàm của biểu thức đóng cho $$G_W^{(r)}(z)=p\,r!q^r/(1-qz)^{r+1}$$. Thế $$z=1$$ và dùng $$1-q=p$$, ta được moment giai thừa đã nêu.

</details>

Hai moment giai thừa đầu tiên cho $$\mathbb E[W]=q/p$$ và $$\mathbb E[W^2]=2(q/p)^2+q/p$$, vì $$W^2=(W)_2+W$$. Phép dịch $$T=W+1$$ cho $$M_T(t)=e^tM_W(t)$$ trong miền hữu hạn và $$\varphi_T(t)=e^{it}\varphi_W(t)$$ với mọi $$t$$ thực. Khi $$p=1$$, có thể tính các hàm tương ứng trực tiếp từ $$T=1$$ và $$W=0$$. Xem các công thức tổng quát trong bài [Kỳ vọng]({{ '/vi/writing/probability/expectation/#generating-functions' | relative_url }}).

### Moment bậc cao và hình dạng phân phối {#higher-moments-and-shape}

Với $$0<p<1$$, hai biến $$T$$ và $$W$$ có cùng hệ số bất đối xứng $$\gamma_1$$ và độ nhọn dư $$\gamma_2$$.

$$
\gamma_1=\frac{1+q}{\sqrt q},
\qquad
\gamma_2=\frac{1+4q+q^2}{q}=6+\frac{p^2}{q}.
$$

Cả hai hệ số đều dương. Hệ số độ nhọn bằng $$3+\gamma_2=9+p^2/q$$.

<details class="math-proof" markdown="block">
<summary>Suy ra từ các cumulant</summary>

Đặt $$K_T(t)=\log M_T(t)=\log p+t-\log(1-qe^t)$$ và $$v=qe^t$$. Các cumulant của $$T$$ là các đạo hàm của $$K_T$$ tại $$t=0$$. Từ $$dv/dt=v$$, đạo hàm bậc nhất là $$K_T'(t)=1/(1-v)$$. Lấy đạo hàm liên tiếp, ta được

$$
\begin{aligned}
K_T''(t)&=\frac{v}{(1-v)^2},\\
K_T^{(3)}(t)&=\frac{v(1+v)}{(1-v)^3},\\
K_T^{(4)}(t)&=\frac{v(1+4v+v^2)}{(1-v)^4}.
\end{aligned}
$$

Tại $$t=0$$, ta có $$v=q$$ và $$1-v=p$$. Cumulant bậc ba là $$q(1+q)/p^3$$ và cumulant bậc tư là $$q(1+4q+q^2)/p^4$$. Chia lần lượt cho $$(q/p^2)^{3/2}$$ và $$(q/p^2)^2$$, ta được $$\gamma_1$$ và $$\gamma_2$$. Vì $$W=T-1$$ nên $$K_W(t)=K_T(t)-t$$. Phép dịch này chỉ thay đổi cumulant bậc nhất, nên hai hệ số trên bằng nhau cho $$T$$ và $$W$$.

</details>

## Giá trị nhỏ nhất và tổng của các thời gian chờ {#minimums-and-sums-of-waiting-times}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thành công đầu tiên giữa các dãy phép thử độc lập)</p>

Cho $$T_1,\ldots,T_m$$ là các biến hình học độc lập, đếm số phép thử tính đến lần thành công đầu tiên, với tham số tương ứng $$p_1,\ldots,p_m\in(0,1]$$. Nếu thực hiện một phép thử ở mỗi dãy trong mỗi vòng, vòng thành công đầu tiên trong số các dãy là $$T_*=\min_{1\le j\le m}T_j$$. Biến $$T_*$$ có phân phối hình học với tham số

$$
p_*=1-\prod_{j=1}^m(1-p_j).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi số nguyên $$k\ge1$$, biến cố $$\{T_*>k\}$$ xảy ra khi mọi dãy đều chưa có lần thành công nào sau $$k$$ vòng. Theo tính độc lập,

$$
\mathbb P(T_*>k)=\prod_{j=1}^m(1-p_j)^k=(1-p_*)^k.
$$

Xác suất đuôi này cho $$T_*\sim\operatorname{Geom}(p_*)$$. Nếu có một $$p_j=1$$ thì $$p_*=1$$ và $$T_*=1$$ a.s.

</details>

**Ví dụ.** Hai kênh độc lập có xác suất thành công mỗi vòng lần lượt là $$0.2$$ và $$0.3$$. Xác suất có ít nhất một kênh thành công trong một vòng là $$1-(0.8)(0.7)=0.44$$. Số vòng chờ trung bình đến lần thành công đầu tiên trên một trong hai kênh là $$1/0.44\approx2.27$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Chờ đến lần thành công thứ r)</p>

Cho $$T_r$$ là chỉ số phép thử cho lần thành công thứ $$r$$ trong một dãy Bernoulli IID với $$0<p<1$$. Đặt $$T_0=0$$. Các khoảng chờ $$T_j-T_{j-1}$$ là các biến độc lập, cùng có phân phối hình học tham số $$p$$ theo quy ước đếm số phép thử. Hàm khối xác suất của $$T_r$$ là

$$
\mathbb P(T_r=n)=\binom{n-1}{r-1}p^r q^{n-r},
\qquad n=r,r+1,\ldots.
$$

Số lần thất bại $$T_r-r$$ có [phân phối nhị thức âm]({{ '/vi/writing/statistics/negative-binomial-distribution/' | relative_url }}) với tham số $$r,p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định các độ dài nguyên dương $$d_1,\ldots,d_r$$ cho $$r$$ khoảng chờ đầu tiên. Điều này ấn định một dãy kết quả gồm $$d_j-1$$ lần thất bại rồi một lần thành công trong mỗi khoảng $$j$$. Tính độc lập cho xác suất đồng thời $$\prod_{j=1}^r q^{d_j-1}p$$. Mỗi thừa số là hàm khối xác suất hình học, nên các khoảng chờ độc lập và cùng phân phối.

Để $$T_r=n$$, phải có đúng $$r-1$$ lần thành công trong $$n-1$$ phép thử đầu và một lần thành công ở phép thử thứ $$n$$. Có $$\binom{n-1}{r-1}$$ cách chọn các vị trí thành công ban đầu. Mỗi dãy như vậy có $$r$$ lần thành công và $$n-r$$ lần thất bại, với xác suất $$p^r q^{n-r}$$. Cộng các xác suất này cho công thức của $$T_r$$.

</details>

Biểu diễn $$T_r$$ dưới dạng tổng các khoảng chờ độc lập cho $$\mathbb E[T_r]=r/p$$, $$\operatorname{Var}(T_r)=rq/p^2$$ và $$G_{T_r}(z)=G_T(z)^r$$. Gọi $$S_n$$ là số lần thành công trong $$n$$ phép thử đầu. Khi đó $$\{T_r\le n\}=\{S_n\ge r\}$$, vì đạt lần thành công thứ $$r$$ chậm nhất ở phép thử thứ $$n$$ tương đương với có ít nhất $$r$$ lần thành công trong $$n$$ phép thử đầu. Nhờ vậy, xác suất thời gian chờ có thể tính bằng xác suất đuôi của [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}).

### Các xác suất thành công khác nhau {#unequal-success-probabilities}

Cho $$W_1,W_2$$ là hai biến đếm số lần thất bại độc lập với tham số $$p_1,p_2\in(0,1)$$, và đặt $$q_i=1-p_i$$. Với số nguyên $$k\ge0$$, biến cố $$\{W_1+W_2=k\}$$ là hợp rời của các biến cố $$\{W_1=j,W_2=k-j\}$$ với $$j=0,\ldots,k$$. Theo tính độc lập, phép chập cho

$$
\begin{aligned}
\mathbb P(W_1+W_2=k)
&=p_1p_2\sum_{j=0}^k q_1^j q_2^{k-j}\\
&=
\begin{cases}
p_1p_2\,\dfrac{q_1^{k+1}-q_2^{k+1}}{q_1-q_2},&q_1\ne q_2,\\[6pt]
(k+1)p_1^2q_1^k,&q_1=q_2.
\end{cases}
\end{aligned}
$$

Nếu $$q_1\ne q_2$$, nhân tổng $$\sum_{j=0}^k q_1^j q_2^{k-j}$$ với $$q_1-q_2$$ làm các số hạng ở giữa triệt tiêu, còn $$q_1^{k+1}-q_2^{k+1}$$. Nếu $$q_1=q_2$$, mỗi số hạng bằng $$q_1^k$$ và tổng có $$k+1$$ số hạng. Trường hợp thứ hai là phân phối nhị thức âm của số lần thất bại trước lần thành công thứ hai.

### Làm thưa dãy các lần thành công {#thinning-a-sequence-of-successes}

Giả sử trong dãy phép thử Bernoulli tham số $$p$$, mỗi lần thành công được giữ lại với xác suất $$a\in(0,1]$$. Việc giữ lại độc lập giữa các phép thử và độc lập với kết quả ban đầu. Xác suất một phép thử vừa thành công vừa được giữ lại là $$pa$$. Các chỉ thị của biến cố này độc lập giữa các phép thử, nên số phép thử đến lần thành công được giữ lại đầu tiên có phân phối $$\operatorname{Geom}(pa)$$.

Cũng có thể tính thời gian chờ này bằng tổng $$T_1+\cdots+T_K$$, trong đó các $$T_j$$ là khoảng chờ hình học IID tham số $$p$$. Biến $$K\sim\operatorname{Geom}(a)$$ đếm số lần thành công ban đầu tính đến và kể cả lần đầu được giữ lại, và độc lập với các khoảng chờ. Với điều kiện $$K=k$$, hàm sinh của tổng là $$G_T(z)^k$$. Lấy trung bình theo $$K$$ cho hàm sinh của tổng, với $$0\le z\le1$$,

$$
G_K(G_T(z))
=\frac{aG_T(z)}{1-(1-a)G_T(z)}
=\frac{apz}{1-(1-ap)z}.
$$

### Biểu diễn Poisson hợp chất {#compound-poisson-representation}

Với $$0<p<1$$, viết $$\log G_W(z)=\log p-\log(1-qz)$$ và dùng khai triển $$-\log(1-qz)=\sum_{j=1}^{\infty}(qz)^j/j$$. Vì $$p=1-q$$ nên $$\log p=-\sum_{j=1}^{\infty}q^j/j$$. Do đó,

$$
\log G_W(z)=\sum_{j=1}^{\infty}\frac{q^j}{j}(z^j-1),
\qquad 0\le z\le1.
$$

Đặt $$\lambda=-\log p=\sum_{j=1}^{\infty}q^j/j$$. Cho $$K\sim\operatorname{Pois}(\lambda)$$ và dãy kích thước bước nhảy IID $$J_1,J_2,\ldots$$, độc lập với $$K$$, có hàm khối xác suất $$\mathbb P(J_i=j)=q^j/(j\lambda)$$ với $$j\ge1$$. Tổng các xác suất này bằng $$1$$ theo cách đặt $$\lambda$$.

Với điều kiện $$K=k$$, hàm sinh của tổng bước nhảy là $$G_J(z)^k$$. Lấy kỳ vọng theo $$K$$, hàm sinh của $$\sum_{i=1}^{K}J_i$$ là $$\exp(\lambda(G_J(z)-1))$$. Thay hàm sinh của $$J_i$$ vào số mũ cho khai triển của $$\log G_W(z)$$ ở trên. Vì vậy, tổng bước nhảy có cùng phân phối với $$W$$.

Với mỗi số nguyên $$m\ge1$$, lấy $$m$$ tổng Poisson hợp chất độc lập có cùng phân phối bước nhảy và tham số Poisson $$\lambda/m$$. Khi nhân các hàm sinh, các số mũ cộng lại và cho $$G_W(z)$$. Như vậy, $$W$$ có thể biểu diễn theo phân phối thành tổng của $$m$$ biến IID. Đây là tính khả phân vô hạn được trình bày trong bài [Các họ phân phối đặc biệt]({{ '/vi/writing/probability/special-families/#infinitely-divisible-distributions' | relative_url }}).

<!-- ## Liên hệ với phân phối đều và phân phối mũ

### Vị trí của lần thành công duy nhất có phân phối đều

Gọi $$S_n$$ là số lần thành công trong $$n$$ phép thử đầu. Với điều kiện $$S_n=1$$, vị trí của lần thành công duy nhất có phân phối đều trên $$\{1,\ldots,n\}$$. Thật vậy, với $$1\le k\le n$$,

$$
\mathbb P(T=k\mid S_n=1)
=\frac{pq^{n-1}}{npq^{n-1}}=\frac1n
$$

với $$0<p<1$$. Tử số là xác suất thành công đúng ở vị trí $$k$$ và thất bại ở tất cả vị trí khác, kể cả các vị trí sau $$k$$. Mẫu số cộng xác suất này qua $$n$$ vị trí có thể có. Đây là trường hợp riêng của phân phối có điều kiện khi biết tổng số lần thành công trong bài [Phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/#conditioning-on-the-total-number-of-successes' | relative_url }}).

### Mô phỏng chính xác và giới hạn phân phối mũ

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thời gian chờ hình học từ thời gian chờ mũ làm tròn lên)</p>

Cho $$0<p<1$$ và đặt $$\lambda=-\log(1-p)$$. Nếu $$E\sim\operatorname{Exp}(\lambda)$$ thì $$\lceil E\rceil\sim\operatorname{Geom}(p)$$ theo quy ước đếm số phép thử. Ngoài ra, nếu $$T_p\sim\operatorname{Geom}(p)$$ thì

$$
pT_p\xrightarrow{d}\operatorname{Exp}(1)\qquad\text{khi }p\downarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với số nguyên $$k\ge0$$, ta có $$\{\lceil E\rceil>k\}=\{E>k\}$$, nên $$\mathbb P(\lceil E\rceil>k)=e^{-\lambda k}=q^k$$. Để xét giới hạn, với mỗi $$x\ge0$$, dùng xác suất đuôi của phân phối hình học.

$$
\mathbb P(pT_p>x)
=(1-p)^{\lfloor x/p\rfloor}
=\exp\!\bigl(\lfloor x/p\rfloor\log(1-p)\bigr)
\longrightarrow e^{-x},
$$

Giới hạn theo từ $$p\lfloor x/p\rfloor\to x$$ và $$\log(1-p)/p\to-1$$. Vì $$e^{-x}$$ là xác suất đuôi tại $$x$$ của phân phối mũ chuẩn, ta có hội tụ theo phân phối đã nêu.

</details>

Nếu $$U\sim\operatorname{Unif}(0,1)$$ và $$0<p<1$$, mô phỏng bằng hàm phân vị cho $$T=\lceil\log(1-U)/\log q\rceil$$. Một cách tương đương là lấy mẫu từ phân phối mũ có tham số tốc độ $$-\log q$$ rồi làm tròn lên. Khi $$p=1$$, đặt $$T=1$$. Xem cách xác định phân vị trong bài [Phân phối đều]({{ '/vi/writing/statistics/uniform-distribution/#density-cumulative-distribution-and-quantiles' | relative_url }}).

Để liên hệ với thời gian liên tục, chia trục thời gian thành các bước dài $$\Delta$$ và đặt xác suất thành công mỗi bước là $$p_\Delta=1-e^{-\lambda\Delta}$$. Khi đó $$\Delta T_{p_\Delta}$$ có cùng phân phối với một thời gian chờ mũ tham số tốc độ $$\lambda$$ được làm tròn lên đến điểm lưới kế tiếp. Sai số làm tròn nhỏ hơn $$\Delta$$, nên khi $$\Delta\downarrow0$$, phân phối hội tụ về phân phối mũ ban đầu.

Tổng quát hơn, nếu $$T_n\sim\operatorname{Geom}(p_n)$$ và $$np_n\to\lambda\in(0,\infty)$$ thì $$T_n/n\xrightarrow{d}\operatorname{Exp}(\lambda)$$. Thật vậy, $$p_nT_n\xrightarrow{d}\operatorname{Exp}(1)$$ và $$T_n/n=(p_nT_n)/(np_n)$$. Dùng định lý Slutsky, giới hạn là một biến mũ chuẩn chia cho $$\lambda$$, tức biến mũ có tham số tốc độ $$\lambda$$.

## Ước lượng xác suất thành công

Giả sử quan sát các số phép thử $$t_1,\ldots,t_m$$ từ $$m$$ lần lặp độc lập, mỗi lần dừng ở thành công đầu tiên. Nhân các xác suất điểm hình học cho hàm hợp lý

$$
L(p)=p^m(1-p)^{\sum_{j=1}^m(t_j-1)}.
$$

Đặt $$s=\sum_{j=1}^m t_j$$. Nếu $$s>m$$, đạo hàm của logarit hàm hợp lý là $$m/p-(s-m)/(1-p)=(m-sp)/(p(1-p))$$. Đạo hàm dương khi $$p<m/s$$ và âm khi $$p>m/s$$, nên ước lượng hợp lý cực đại là $$\widehat p=m/s=1/\overline t$$. Nếu mọi số đếm đều bằng $$1$$, hàm hợp lý là $$p^m$$ và đạt cực đại tại $$p=1$$. Ví dụ, các số đếm $$4,1,3,2$$ cho $$\widehat p=4/10=0.4$$.

## Ví dụ tính toán

### Giới hạn số lần thử

Nếu quy trình cho phép tối đa $$c$$ lần thử và dừng ngay khi thành công, số lần thực hiện là $$\min(T,c)$$. Viết biến này thành tổng các chỉ thị $$\mathbf 1_{\{T>k\}}$$ với $$k=0,\ldots,c-1$$ rồi lấy kỳ vọng.

$$
\mathbb E[\min(T,c)]
=\sum_{k=0}^{c-1}\mathbb P(T>k)
=\frac{1-q^c}{p}.
$$

Với $$p=0.2$$ và $$c=4$$, số lần thử trung bình là $$2.952$$. Xác suất thực hiện cả bốn lần là $$\mathbb P(T\ge4)=q^3=0.512$$, vì chỉ yêu cầu ba lần đầu đều thất bại. Xác suất hết bốn lần thử mà vẫn chưa thành công là $$\mathbb P(T>4)=q^4=0.4096$$.

### Thử luân phiên cho đến khi thành công

Giả sử $$m$$ người thực hiện một phép thử theo thứ tự cố định trong mỗi vòng. Các lượt thử độc lập, có cùng xác suất thành công $$p$$, và cả nhóm dừng khi có lần thành công đầu tiên. Gọi $$J$$ là vị trí của người thành công đầu tiên. Biến cố $$\{J=j\}$$ xảy ra khi $$T=j,j+m,j+2m,\ldots$$. Cộng các xác suất điểm tương ứng, ta được

$$
\mathbb P(J=j)
=\sum_{\ell=0}^{\infty} p q^{j-1+\ell m}
=\frac{p q^{j-1}}{1-q^m}.
$$

Tổng các xác suất bằng $$1$$. Với $$0<p<1$$, các xác suất giảm khi $$j$$ tăng. Chẳng hạn, nếu có hai người và $$p=1/2$$ thì xác suất của người thứ nhất và người thứ hai lần lượt là $$2/3$$ và $$1/3$$.

Gọi $$R$$ là số vòng đã kết thúc trước lần thành công đầu tiên. Một vòng thất bại hoàn toàn có xác suất $$q^m$$, nên $$\mathbb P(R=\ell)=(q^m)^\ell(1-q^m)$$. Để $$R=\ell$$ và $$J=j$$, cần $$m\ell+j-1$$ lần thất bại rồi đến một lần thành công. Xác suất đồng thời phân tích thành tích hai xác suất biên như sau, cho thấy $$R$$ và $$J$$ độc lập.

$$
\mathbb P(R=\ell,J=j)
=p q^{m\ell+j-1}
=\underbrace{(q^m)^\ell(1-q^m)}_{\mathbb P(R=\ell)}
 \underbrace{\frac{p q^{j-1}}{1-q^m}}_{\mathbb P(J=j)}.
$$

### Kỳ vọng tiền thưởng có thể vô hạn dù thời gian chờ hữu hạn a.s.

Xét một thí nghiệm trả $$2^T$$ khi lần thành công đầu tiên xảy ra, với $$p=1/2$$. Thời gian chờ $$T$$ hữu hạn a.s. và có kỳ vọng bằng $$2$$. Kỳ vọng của tiền thưởng được tính như sau.

$$
\mathbb E[2^T]=\sum_{k\ge1}2^k\mathbb P(T=k)
=\sum_{k\ge1}2^k2^{-k}=\infty.
$$

Đây là phép tính đứng sau nghịch lý St. Petersburg. Ở mỗi $$k$$, tiền thưởng $$2^k$$ nhân với xác suất $$2^{-k}$$ cho đúng $$1$$, nên tổng kỳ vọng phân kỳ. -->

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
