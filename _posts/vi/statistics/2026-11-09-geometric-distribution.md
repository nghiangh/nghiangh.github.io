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

Phân phối hình học mô tả thời gian chờ đến lần thành công đầu tiên trong một dãy [phép thử Bernoulli]{{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }} độc lập. Ví dụ, nó có thể mô tả số lần cần thử để thiết lập kết nối khi mỗi lần thử thành công độc lập với cùng một xác suất. Ta ký hiệu xác suất thành công là $$p$$ và đặt $$q=1-p$$.

## Hai quy ước đếm thời gian chờ {#two-conventions-for-counting-the-wait}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối hình học)</p>

Cho $$X_1,X_2,\ldots$$ là biến IID $$\operatorname{Bernoulli}(p)$$ với $$0<p\le1$$. Định nghĩa

$$
T=\min\{j\ge1:X_j=1\},\qquad W=T-1.
$$

Biến $$T$$ đếm **số phép thử cho đến và kể cả lần thành công đầu tiên**. Nó nhận giá trị trong $$\{1,2,\ldots\}$$, và với quy ước này, ta viết $$T\sim\operatorname{Geom}(p)$$. Biến $$W$$ đếm **số lần thất bại trước lần thành công đầu tiên** và nhận giá trị trong $$\{0,1,2,\ldots\}$$. Một số tài liệu dùng tên phân phối hình học cho $$W$$.

</div>

Nếu lần thành công đầu tiên xảy ra ở phép thử thứ 4, thì $$T=4$$ và $$W=3$$. Khi $$p=1$$, hai biến lần lượt nhận giá trị cố định là 1 và 0. Khi $$p=0$$, không có thời điểm thành công đầu tiên hữu hạn, nên trường hợp này không xác định phân phối hình học trên các số nguyên dương.

## Hàm khối xác suất, hàm sống sót và phân vị {#probability-mass-survival-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của thời điểm thành công đầu tiên)</p>

Đối với $$0<p<1$$,

$$
\begin{aligned}
\mathbb P(T=k)&=q^{k-1}p, &&k=1,2,\ldots,\\
\mathbb P(T>k)&=q^k, &&k=0,1,2,\ldots,\\
\mathbb P(W=j)&=q^jp, &&j=0,1,2,\ldots.
\end{aligned}
$$

CDF của $$T$$ là $$F_T(x)=0$$ cho $$x<1$$ và $$F_T(x)=1-q^{\lfloor x\rfloor}$$ cho $$x\ge1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự kiện $$\{T=k\}$$ bao gồm thất bại trong thử nghiệm 1 đến $$k-1$$ và thành công trong thử nghiệm $$k$$. Khả năng của chúng nhân lên bằng sự độc lập. Sự kiện $$\{T>k\}$$ bao gồm thất bại trong tất cả các thử nghiệm đầu tiên $$k$$, với xác suất $$q^k$$. Kể từ năm $$q^k\to0$$, thành công đầu tiên xảy ra hầu chắc chắn. Hàm hàm tổng cộng lên một bởi chuỗi hình học, và $$W=T-1$$ chuyển khối lượng bằng một nơi. Tiếp tục bổ sung $$\{T>\lfloor x\rfloor\}$$ cho CDF cho $$x\ge1$$.

</details>

Tỷ lệ khối lượng lân cận là $$\mathbb P(T=k+1)/\mathbb P(T=k)=q<1$$, vì vậy chế độ độc đáo là $$1$$. Đối với số nguyên $$1\le a\le b$$,

$$
\mathbb P(a\le T\le b)=q^{a-1}-q^b.
$$

Đối với $$0<u<1$$, số lượng $$Q_T(u)$$ là số tích cực toàn bộ nhỏ nhất $$k$$ thỏa mãn $$F_T(k)\ge u$$. Giải quyết lợi nhuận $$q^k\le1-u$$

$$
Q_T(u)=\left\lceil\frac{\log(1-u)}{\log q}\right\rceil,\qquad
Q_W(u)=Q_T(u)-1.
$$

Sự bất đẳng thức đảo ngược khi chia bằng $$\log q<0$$. Phân vị ở $$u=1$$ là vô hạn cho $$0<p<1$$, vì mỗi số thử nghiệm hữu hạn để lại một xác suất dương của vẫn chờ đợi.

**Ví dụ.** Nếu mỗi nỗ lực thành công với xác suất $$0.2$$, thì xác suất thành công trong lần thử 4 lần đầu tiên là $$0.8^3(0.2)=0.1024$$. Tỷ lệ thành công bằng thử nghiệm 4 là $$1-0.8^4=0.5904$$. Để làm cho khả năng thành công ít nhất là $$0.95$$, ta cần $$\lceil\log(0.05)/\log(0.8)\rceil=14$$ nỗ lực.

## Tính không nhớ và hàm nguy cơ rời rạc {#memorylessness-and-the-discrete-hazard}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính không nhớ đặc trưng cho phân phối hình học)</p>

Nếu $$T\sim\operatorname{Geom}(p)$$ với $$0<p<1$$, thì đối với tất cả các số nguyên $$m,n\ge0$$,

$$
\mathbb P(T>m+n\mid T>m)=\mathbb P(T>n).
$$

Ngược lại, nếu một biến có giá trị nguyên số tích cực hầu chắc chắn kết thúc đáp ứng tính chất này bất cứ khi nào sự kiện điều kiện có xác suất dương, thì nó có một luật hình học cho khoảng $$0<p\le1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với luật hình học, chia $$q^{m+n}$$ bằng $$q^m$$. Đối với ngược lại, đặt $$G(k)=\mathbb P(T>k)$$ và $$q=G(1)$$. Nếu là $$q=0$$, thì $$T=1$$ hầu chắc chắn. Nếu không $$G(0)=1$$, và bất cứ khi nào $$G(k)>0$$ điều kiện với $$m=k$$ và $$n=1$$ sẽ đưa ra $$G(k+1)=G(k)q$$. Induction cho ra $$G(k)=q^k>0$$ cho tất cả $$k$$. Bởi vì $$T$$ là hữu hạn hầu chắc chắn, $$G(k)\to0$$, do đó $$q<1$$. Giảm xác suất sống sót liền kề sẽ là $$\mathbb P(T=k)=q^{k-1}(1-q)$$.

</details>

Với $$T>m$$, số phép thử còn lại là $$T-m$$ có luật ban đầu là $$T$$. Đặc biệt, sau sáu thất bại với $$p=0.2$$, khả năng thành công trong bốn thử nghiệm tiếp theo vẫn là $$1-0.8^4=0.5904$$.

**nguy cơ riêng biệt** trong thử nghiệm $$k$$ là khả năng thành công trong thử nghiệm đó tùy thuộc vào việc đạt được nó:

$$
h(k)=\mathbb P(T=k\mid T\ge k)
=\frac{p q^{k-1}}{q^{k-1}}=p.
$$

Ngược lại, nếu $$h(k)=p$$ trong mỗi thử nghiệm với xác suất sống sót tích cực, thì $$\mathbb P(T>k)=(1-p)\mathbb P(T>k-1)$$. Bắt đầu với $$\mathbb P(T>0)=1$$ phục hồi hàm sinh tồn hình học. Nếu các nỗ lực độc lập thay vào đó có xác suất thành công $$p_1,p_2,\ldots$$, xác suất sống sót tương ứng là $$\prod_{j=1}^k(1-p_j)$$, và nguy cơ trong thử nghiệm $$k$$ là $$p_k$$ bất cứ khi nào thử nghiệm đó có thể đạt được.

## Kỳ vọng, mômen và các hàm sinh {#expectations-moments-and-generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng và phương sai của hai dạng biến đếm)</p>

Đối với $$0<p\le1$$,

$$
\mathbb E[T]=\frac1p,\qquad
\mathbb E[T^2]=\frac{2-p}{p^2},\qquad
\operatorname{Var}(T)=\frac{q}{p^2}.
$$

Từ $$W=T-1$$, $$\mathbb E[W]=q/p$$ và $$\operatorname{Var}(W)=q/p^2$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một số nguyên dương $$t$$, $$t=\sum_{k=0}^{t-1}1$$ và $$t^2=\sum_{k=0}^{t-1}(2k+1)$$. Lấy kỳ vọng và sử dụng Tonelli cho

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

Đối với chuỗi thứ hai, phân biệt $$\sum_{k\ge0}q^k=(1-q)^{-1}$$ để có được $$\sum_{k\ge0}kq^k=q/(1-q)^2$$. Giảm $$\mathbb E[T]^2$$ từ khoảnh khắc thứ hai để có được sự khác biệt.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phép biến đổi và mômen giai thừa)</p>

Đối với $$0<p<1$$ các PGF là

$$
G_W(z)=\frac{p}{1-qz},\qquad G_T(z)=\frac{pz}{1-qz},
\qquad \lvert z\rvert<1/q.
$$

Do đó $$M_T(t)=pe^t/(1-qe^t)$$ là hữu hạn cho $$t<-\log q$$ và vô hạn cho $$t\ge-\log q$$. Hàm đặc trưng là $$\varphi_T(t)=pe^{it}/(1-qe^{it})$$ cho mỗi $$t$$ thực. Đối với số lỗi, thời điểm yếu tố của thứ tự $$r\ge1$$ là

$$
\mathbb E[(W)_r]=r!\left(\frac qp\right)^r,
\qquad (W)_r=W(W-1)\cdots(W-r+1).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Kết hợp chuỗi hình học cho ra $$G_W(z)=p\sum_{j\ge0}(qz)^j=p/(1-qz)$$. Mối quan hệ $$T=W+1$$ mang lại $$G_T(z)=zG_W(z)$$. Thay thế $$z=e^t$$ và $$z=e^{it}$$ cho MGF và hàm đặc trưng trên các miền được nêu. Tại $$t\ge-\log q$$, chuỗi không âm cho $$M_T(t)$$ khác nhau bởi vì các thuật ngữ của nó không có xu hướng đến 0. Cuối cùng, phân biệt $$G_W(z)$$ để có được $$G_W^{(r)}(z)=p\,r!q^r/(1-qz)^{r+1}$$. Đánh giá tại một cho thời điểm yếu tố.

</details>

Hai mômen giai thừa đầu tiên cho $$\mathbb E[W]=q/p$$ và $$\mathbb E[W^2]=2(q/p)^2+q/p$$ sử dụng $$W^2=(W)_2+W$$. Một thay đổi bằng một nhân MGF và hàm đặc trưng lần lượt là $$e^t$$ và $$e^{it}$$. Tại $$p=1$$, các biến đổi của $$T$$ là những biến đổi của hằng số 1 và các biến đổi của $$W$$ là những biến đổi của hằng số 0. Xem [Kỳ vọng]({{ '/vi/writing/probability/expectation/#generating-functions' | relative_url }}) về các quy tắc chuyển đổi chung.

### Mômen bậc cao và hình dạng phân phối {#higher-moments-and-shape}

Đối với $$0<p<1$$, độ lệch và độ nhọn vượt mức của cả hai số là

$$
\gamma_1=\frac{1+q}{\sqrt q},
\qquad
\gamma_2=\frac{1+4q+q^2}{q}=6+\frac{p^2}{q}.
$$

Cả hai đều tích cực. Cục cortosis bình thường là $$3+\gamma_2=9+p^2/q$$.

<details class="math-proof" markdown="block">
<summary>Suy ra từ các cumulant</summary>

Hãy để $$K_T(t)=\log M_T(t)=\log p+t-\log(1-qe^t)$$ và đặt $$v=qe^t$$. Bởi vì $$dv/dt=v$$, phân biệt cho

$$
\begin{aligned}
K_T''(t)&=\frac{v}{(1-v)^2},\\
K_T^{(3)}(t)&=\frac{v(1+v)}{(1-v)^3},\\
K_T^{(4)}(t)&=\frac{v(1+4v+v^2)}{(1-v)^4}.
\end{aligned}
$$

Ở 0 ta có $$v=q$$ và $$1-v=p$$. Chia bộ tích tụ thứ ba bằng $$(q/p^2)^{3/2}$$ cho độ lệch và thứ tư bằng $$(q/p^2)^2$$ cho quá trình kurtosis. Việc chuyển đổi một biến chỉ thay đổi chất tích tụ đầu tiên, vì vậy hai số có cùng hình dạng tiêu chuẩn.

</details>

## Giá trị nhỏ nhất và tổng của các thời gian chờ {#minimums-and-sums-of-waiting-times}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thành công đầu tiên giữa các dãy phép thử độc lập)</p>

Cho $$T_1,\ldots,T_m$$ là các phép tính thử nghiệm hình học độc lập với các tham số $$p_1,\ldots,p_m$$. Thành công đầu tiên trong số các dòng chảy, $$T_*=\min_j T_j$$, có một luật hình học với tham số

$$
p_*=1-\prod_{j=1}^m(1-p_j).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một số nguyên $$k\ge1$$, sự kiện $$\{T_*>k\}$$ có nghĩa là mỗi dòng vẫn đang chờ đợi sau $$k$$ vòng. Tự do cho

$$
\mathbb P(T_*>k)=\prod_{j=1}^m(1-p_j)^k=(1-p_*)^k.
$$

Hàm sống sót này xác định luật hình học, bao gồm khối lượng điểm ở một nếu khoảng $$p_j=1$$.

</details>

Ví dụ, nếu hai kênh độc lập có xác suất thành công mỗi vòng $$0.2$$ và $$0.3$$, vòng thành công đầu tiên trên cả hai kênh đều có tham số $$1-(0.8)(0.7)=0.44$$. Số phép thử dự kiến là $$1/0.44\approx2.27$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Chờ đến lần thành công thứ r)</p>

Cho $$T_r$$ là số thử nghiệm của $$r$$th thành công trong thử nghiệm IID Bernoulli với $$0<p<1$$, và đặt $$T_0=0$$. Các khoảng trống $$T_j-T_{j-1}$$ là số liệu thử nghiệm hình học IID. Do đó,

$$
\mathbb P(T_r=n)=\binom{n-1}{r-1}p^r q^{n-r},
\qquad n=r,r+1,\ldots.
$$

Tương tự, số lỗi $$T_r-r$$ có phân phối nhị thức âm với các tham số $$r,p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu các khoảng trống $$r$$ đầu tiên đã xác định độ dài tích cực $$d_1,\ldots,d_r$$, hồ sơ thử nghiệm tương ứng được cố định. Nó bao gồm $$d_j-1$$ thất bại sau đó là một thành công trong khoảng cách $$j$$. Theo độc lập, các yếu tố xác suất của nó là $$\prod_{j=1}^r q^{d_j-1}p$$, chứng minh rằng khoảng cách là hình học IID.

Đối với khối lượng $$T_r$$, thử nghiệm $$n$$ phải thành công và thử nghiệm đầu tiên $$n-1$$ phải chứa chính xác $$r-1$$ thành công. Chọn vị trí đó theo $$\binom{n-1}{r-1}$$ cách. Mỗi bản ghi có $$r$$ thành công và $$n-r$$ thất bại, vì vậy nó có khả năng $$p^rq^{n-r}$$.

</details>

Sự đại diện khoảng cách mang lại $$\mathbb E[T_r]=r/p$$, $$\operatorname{Var}(T_r)=rq/p^2$$ và $$G_{T_r}(z)=G_T(z)^r$$. Nếu $$S_n$$ đếm thành công trong các thử nghiệm $$n$$ đầu tiên, các biến cố $$\{T_r\le n\}$$ và $$\{S_n\ge r\}$$ là bằng. Do đó, khả năng thời gian chờ cũng có thể được tính toán như một đuôi của [số lượng nhị phân]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}).

### Các xác suất thành công khác nhau {#unequal-success-probabilities}

Đối với lỗi độc lập đếm $$W_1,W_2$$ với các tham số $$p_1,p_2\in(0,1)$$, ghi $$q_i=1-p_i$$. Sự xoay chuyển cho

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

Trường hợp tham số bằng là số thất bại binomial âm cho hai thành công. Sự phân phối cho các tham số không bình đẳng theo sau từ tổng hình học hữu hạn trong dòng đầu tiên.

### Làm thưa dãy các lần thành công {#thinning-a-sequence-of-successes}

Giả sử mỗi thành công trong một chuỗi Bernoulli với tham số $$p$$ được giữ lại độc lập với xác suất $$a\in(0,1]$$. Một thử nghiệm cho một thành công duy trì với xác suất $$pa$$, và các chỉ số thành công duy trì độc lập giữa các thử nghiệm. Do đó thời gian chờ cho thành công duy nhất là $$\operatorname{Geom}(pa)$$.

Kết quả tương tự được theo dõi bằng cách viết chờ là $$T_1+\cdots+T_K$$, nơi $$T_j$$ là khoảng trống hình học IID với tham số $$p$$ và đếm độc lập $$K\sim\operatorname{Geom}(a)$$ là số thành công được kiểm tra trước khi giữ một, bao gồm cả thành công được giữ lại. Tạo ra hai PGF cho

$$
G_K(G_T(z))
=\frac{aG_T(z)}{1-(1-a)G_T(z)}
=\frac{apz}{1-(1-ap)z}.
$$

### Biểu diễn Poisson hợp chất {#compound-poisson-representation}

Đối với $$0<p<1$$, loạt cho $$-\log(1-qz)$$ đưa ra

$$
\log G_W(z)=\sum_{j=1}^{\infty}\frac{q^j}{j}(z^j-1),
\qquad 0\le z\le1.
$$

Đặt $$\lambda=-\log p=\sum_{j\ge1}q^j/j$$. Hãy để $$K\sim\operatorname{Pois}(\lambda)$$ độc lập với Bước nhảy IID $$J_i$$ với khối lượng $$\mathbb P(J_i=j)=q^j/(j\lambda)$$ cho $$j\ge1$$. Vậy PGF của $$\sum_{i=1}^{K}J_i$$ là $$\exp(\lambda(G_J(z)-1))=G_W(z)$$. Do đó số thất bại có đại diện Poisson hợp chất. Chia tỷ lệ thành $$m$$ phần bằng nhau thể hiện nó như là tổng số $$m$$ biến IID cho mỗi $$m\ge1$$, chứng minh tính khả phân vô hạn. Xem [Các họ phân phối đặc biệt]({{ '/vi/writing/probability/special-families/#infinitely-divisible-distributions' | relative_url }}) để biết định nghĩa chung.

<!-- ## Kết nối với các luật thống nhất và biểu thức

### Vị trí của lần thành công duy nhất có phân phối đều

Điều kiện chính xác là một thành công trong các thử nghiệm đầu tiên $$n$$, vị trí của thành công đó là đồng nhất trên $$\{1,\ldots,n\}$$. Thật vậy, đối với $$1\le k\le n$$,

$$
\mathbb P(T=k\mid S_n=1)
=\frac{pq^{n-1}}{npq^{n-1}}=\frac1n
$$

bất cứ khi nào $$0<p<1$$. Số nhân đòi hỏi một thành công ở vị trí $$k$$ và thất bại ở tất cả các vị trí khác, bao gồm cả sau vị trí $$k$$. Tên gọi tổng hợp xác suất này trên $$n$$ vị trí có thể. Đây là một trường hợp đặc biệt của luật điều kiện về các vị trí thành công được mô tả trong bài viết nhị phân.

### Mô phỏng chính xác và giới hạn phân phối mũ

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thời gian chờ hình học từ thời gian chờ mũ làm tròn lên)</p>

Để $$0<p<1$$ và $$\lambda=-\log(1-p)$$. Nếu là $$E\sim\operatorname{Exp}(\lambda)$$, thì là $$\lceil E\rceil\sim\operatorname{Geom}(p)$$ trong quy ước đếm thử. Ngoài ra, nếu $$T_p\sim\operatorname{Geom}(p)$$, thì

$$
pT_p\xrightarrow{d}\operatorname{Exp}(1)\qquad\text{as }p\downarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với bất kỳ số nguyên nào $$k\ge0$$, $$\{\lceil E\rceil>k\}=\{E>k\}$$, do đó là $$\mathbb P(\lceil E\rceil>k)=e^{-\lambda k}=q^k$$. Đối với giới hạn, ở bất kỳ $$x\ge0$$ sử dụng hàm sinh tồn hình học để có được

$$
\mathbb P(pT_p>x)
=(1-p)^{\lfloor x/p\rfloor}
=\exp\!\bigl(\lfloor x/p\rfloor\log(1-p)\bigr)
\longrightarrow e^{-x},
$$

từ $$p\lfloor x/p\rfloor\to x$$ và $$\log(1-p)/p\to-1$$. Đây là xác suất sống sót của luật biểu diễn tiêu chuẩn.

</details>

Nếu $$U\sim\operatorname{Unif}(0,1)$$, phương pháp lấy mẫu bằng biến đổi ngược cho $$T=\lceil\log(1-U)/\log q\rceil$$. Một cách tương đương là lấy mẫu từ phân phối mũ có tham số tốc độ $$-\log q$$ rồi làm tròn lên. Nếu $$p=1$$, trả về $$1$$. Xem bài [Phân phối đều]{{ '/vi/writing/statistics/uniform-distribution/#from-a-uniform-variable-to-other-laws' | relative_url }} để biết cách lấy mẫu bằng biến đổi ngược.

Để giải thích thời gian liên tục, chia thời gian thành các bước dài $$\Delta$$. Hãy tính khả năng thành công mỗi bước là $$p_\Delta=1-e^{-\lambda\Delta}$$. Sau đó $$\Delta T_{p_\Delta}$$ có luật chờ nhân từ của tỷ lệ $$\lambda$$ tròn lên đến điểm lưới tiếp theo. Sai lầm tròn của nó là ít hơn $$\Delta$$, vì vậy phân phối của nó tiếp cận với luật biểu diễn khi lưới trở nên tinh tế hơn.

Nói chung hơn, nếu $$T_n\sim\operatorname{Geom}(p_n)$$ và $$np_n\to\lambda\in(0,\infty)$$, thì $$T_n/n\xrightarrow{d}\operatorname{Exp}(\lambda)$$. Thật vậy, $$p_nT_n\xrightarrow{d}\operatorname{Exp}(1)$$ và $$T_n/n=(p_nT_n)/(np_n)$$. Chia giới hạn bằng $$\lambda$$ cho ra một luật số lượng cao của tỷ lệ $$\lambda$$.

## Ước lượng xác suất thành công

Giả sử $$t_1,\ldots,t_m$$ được quan sát triều thử từ các lặp lại độc lập mà mỗi dừng lại khi thành công đầu tiên của họ. Tương lai cho $$p$$ là

$$
L(p)=p^m(1-p)^{\sum_{j=1}^m(t_j-1)}.
$$

Hãy viết $$s=\sum_{j=1}^m t_j$$. Nếu $$s>m$$, phái sinh của khả năng log là $$m/p-(s-m)/(1-p)$$, tích cực trước $$p=m/s$$ và âm sau đó. Do đó, ước tính xác suất tối đa là $$\widehat p=m/s=1/\overline t$$. Nếu mỗi con số được quan sát là một, khả năng tăng lên tối đa là $$p=1$$. Ví dụ, thử nghiệm đếm $$4,1,3,2$$ cho $$\widehat p=4/10=0.4$$.

## Ví dụ tính toán

### Giới hạn số lần thử

Nếu một quá trình dừng lại sau khi $$c$$ nỗ lực ngay cả khi không thành công, thì số lần thử đã được sử dụng là $$\min(T,c)$$. Sự mong đợi của nó theo sau từ tổng đuôi hữu hạn:

$$
\mathbb E[\min(T,c)]
=\sum_{k=0}^{c-1}\mathbb P(T>k)
=\frac{1-q^c}{p}.
$$

Tại $$p=0.2$$ và $$c=4$$, số lần thử dự kiến là $$2.952$$, và cơ hội đạt được mức không thành công là $$q^4=0.4096$$. Sự kiện thực sự sử dụng cả bốn nỗ lực cũng bao gồm thành công trong nỗ lực thứ tư, vì vậy nó có xác suất $$q^3=0.512$$.

### Thử luân phiên cho đến khi thành công

Giả sử $$m$$ người lặp lại thử nghiệm tương tự theo thứ tự cố định, với xác suất thành công độc lập $$p$$ ở mỗi lượt, và dừng lại ở thành công đầu tiên. Người $$j$$ thành công đầu tiên chính xác khi $$T=j,j+m,j+2m,\ldots$$. Kết hợp các khối lượng đó sẽ cho

$$
\mathbb P(\text{person }j\text{ succeeds first})
=\sum_{\ell=0}^{\infty} p q^{j-1+\ell m}
=\frac{p q^{j-1}}{1-q^m}.
$$

Các xác suất tổng cộng lên một, và cho $$0<p<1$$ chúng giảm xuống với $$j$$. Đối với hai người và $$p=1/2$$, người đầu tiên thành công đầu tiên với xác suất $$2/3$$ và thứ hai với xác suất $$1/3$$.

Số $$R$$ của vòng hoàn thành trước thành công đầu tiên và vị trí chiến thắng $$J$$ là độc lập. Một vòng hoàn toàn của thất bại có khả năng $$q^m$$, do đó $$\mathbb P(R=\ell)=(q^m)^\ell(1-q^m)$$. Các yếu tố xác suất chung như

$$
\mathbb P(R=\ell,J=j)
=p q^{m\ell+j-1}
=\underbrace{(q^m)^\ell(1-q^m)}_{\mathbb P(R=\ell)}
 \underbrace{\frac{p q^{j-1}}{1-q^m}}_{\mathbb P(J=j)}.
$$

### Thời gian chờ hữu hạn có thể cho kỳ vọng tiền thưởng vô hạn

Hãy xem xét một thí nghiệm toán học trả $$2^T$$ khi thành công đầu tiên xảy ra, với $$p=1/2$$. Sự chờ đợi hầu chắc chắn là hữu hạn và có trung bình 2. Tuy nhiên,

$$
\mathbb E[2^T]=\sum_{k\ge1}2^k\mathbb P(T=k)
=\sum_{k\ge1}2^k2^{-k}=\infty.
$$

Đây là tính toán hình học đằng sau St. Ví dụ Petersburg. Lợi nhuận tăng lên đủ nhanh để hủy bỏ sự suy giảm khối xác suất tại mỗi lần kiểm tra. -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
