---
title: "Phân phối nhị thức âm"
slug: negative-binomial-distribution
topics: [statistics]
order: 26
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Giả sử một phòng thí nghiệm lặp lại các phép thử độc lập, mỗi phép thử có xác suất $$p$$ cho kết quả sử dụng được. Khi ấn định trước $$n$$ phép thử, số kết quả sử dụng được có [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}). Khi ấn định mục tiêu là $$r$$ kết quả sử dụng được, số lần thất bại trước khi đạt mục tiêu có **phân phối nhị thức âm**. Cộng thêm $$r$$ vào số lần thất bại cho tổng số phép thử cần thực hiện. Khi $$r=1$$, hai cách đếm này tương ứng với hai quy ước của [phân phối hình học]({{ '/vi/writing/statistics/geometric-distribution/' | relative_url }}).

## Số phép thử và số lần thất bại {#trial-count-and-failure-count}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Chờ đến lần thành công thứ r)</p>

Cho $$X_1,X_2,\ldots$$ là các biến [Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}) độc lập và cùng phân phối, với xác suất thành công $$p\in(0,1]$$. Đặt $$q=1-p$$ và $$S_n=\sum_{j=1}^n X_j$$ là số lần thành công sau $$n$$ phép thử, với quy ước $$S_0=0$$. Với số nguyên $$r\ge1$$, đặt

$$
T_r=\inf\{n\ge1:S_n=r\},\qquad W_r=T_r-r,
$$

Quy ước $$\inf\varnothing=\infty$$. **Số phép thử** $$T_r$$ tính cả phép thử cho lần thành công thứ $$r$$. Trong $$T_r$$ phép thử đó có đúng $$r$$ lần thành công, nên **số lần thất bại** là $$W_r=T_r-r$$. Các giá trị hữu hạn có thể nhận của $$T_r$$ và $$W_r$$ lần lượt bắt đầu từ $$r$$ và $$0$$. Trong bài này, $$\operatorname{NB}(r,p)$$ ký hiệu phân phối của $$W_r$$.

</div>

Khi $$p=1$$, mọi phép thử đều thành công a.s., nên $$T_r=r$$ và $$W_r=0$$ a.s. Nếu xét $$p=0$$, mọi phép thử đều thất bại a.s. và thời gian chờ là vô hạn. Các công thức dưới đây dùng $$0<p<1$$, trừ các trường hợp biên được nêu riêng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hàm khối xác suất)</p>

Thời gian dừng $$T_r$$ hữu hạn a.s. Hàm khối xác suất của $$T_r$$ và $$W_r$$ lần lượt là

$$
\begin{aligned}
\mathbb P(T_r=n)&=\binom{n-1}{r-1}p^r q^{n-r}, && n=r,r+1,\ldots,\\
\mathbb P(W_r=w)&=\binom{w+r-1}{w}p^r q^w, && w=0,1,\ldots.
\end{aligned}
$$

Với mỗi biến, hàm khối xác suất bằng $$0$$ ngoài tập giá trị ghi ở dòng tương ứng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo [luật số lớn mạnh]({{ '/vi/writing/probability/law-of-large-numbers/#the-strong-law' | relative_url }}), $$S_n/n\xrightarrow{\mathrm{a.s.}}p$$. Vì $$p>0$$, trên biến cố hội tụ này, từ một chỉ số trở đi $$S_n\ge np/2$$. Do đó $$S_n\to\infty$$. Dãy bắt đầu tại $$S_0=0$$ và mỗi bước chỉ tăng thêm $$0$$ hoặc $$1$$, nên sớm muộn sẽ đi qua $$r$$. Vậy $$T_r$$ hữu hạn a.s. và $$T_r\ge r$$.

Với $$n\ge r$$, biến cố $$\{T_r=n\}$$ xảy ra đúng khi trong $$n-1$$ phép thử đầu có $$r-1$$ lần thành công và phép thử thứ $$n$$ thành công. Hai điều kiện này độc lập vì chúng phụ thuộc vào hai nhóm phép thử rời nhau. Dùng $$S_{n-1}\sim\operatorname{Bin}(n-1,p)$$ và $$\mathbb P(X_n=1)=p$$, ta được

$$
\begin{aligned}
\mathbb P(T_r=n)
&=\mathbb P(S_{n-1}=r-1)\mathbb P(X_n=1)\\
&=\binom{n-1}{r-1}p^{r-1}q^{(n-1)-(r-1)}p\\
&=\binom{n-1}{r-1}p^r q^{n-r}.
\end{aligned}
$$

Khi $$n=r=1$$, thừa số đầu là $$\mathbb P(S_0=0)=1$$, nên công thức vẫn cho $$\mathbb P(T_1=1)=p$$. Do $$W_r=T_r-r$$, ta có $$\mathbb P(W_r=w)=\mathbb P(T_r=w+r)$$. Thay $$n=w+r$$ vào công thức vừa tính và dùng $$\binom{w+r-1}{r-1}=\binom{w+r-1}{w}$$.

</details>

## Xác suất tích lũy và mối liên hệ với phân phối nhị thức {#cumulative-probabilities-and-the-binomial-relationship}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số lần thành công và thời điểm chạm ngưỡng)</p>

Với hai số nguyên $$n\ge0$$ và $$r\ge1$$, các biến cố thỏa

$$
\{T_r\le n\}=\{S_n\ge r\},\qquad
\{T_r>n\}=\{S_n<r\}.
$$

Với số thực $$x\ge r$$, đặt $$m=\lfloor x\rfloor$$. Hàm phân phối và xác suất phải chờ quá $$x$$ phép thử lần lượt là

$$
\begin{aligned}
F_{T_r}(x)&=\sum_{j=r}^{m}\binom mj p^j q^{m-j},\\
\mathbb P(T_r>x)&=\sum_{j=0}^{r-1}\binom mj p^j q^{m-j}.
\end{aligned}
$$

Nếu $$x<r$$ thì $$F_{T_r}(x)=0$$ và $$\mathbb P(T_r>x)=1$$. Từ $$W_r=T_r-r$$, suy ra $$F_{W_r}(x)=F_{T_r}(x+r)$$. Ngoài ra, với mỗi số nguyên $$n\ge r$$,

$$
n\,\mathbb P(T_r=n)=r\,\mathbb P(S_n=r).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$T_r\le n$$ thì $$S_n\ge S_{T_r}=r$$ vì $$S_n$$ không giảm. Ngược lại, nếu $$S_n\ge r$$, dãy $$S_0,S_1,\ldots,S_n$$ đã đi qua $$r$$ do mỗi bước tăng tối đa $$1$$. Vậy $$T_r\le n$$. Lấy biến cố đối cho đẳng thức thứ hai.

Vì $$T_r$$ nhận giá trị nguyên, $$\{T_r\le x\}=\{T_r\le m\}=\{S_m\ge r\}$$. Tính xác suất này và xác suất đối $$\mathbb P(S_m<r)$$ bằng hàm khối xác suất của $$S_m\sim\operatorname{Bin}(m,p)$$ cho hai tổng trong định lý.

Để liên hệ hai xác suất điểm, dùng đẳng thức $$n\binom{n-1}{r-1}=r\binom nr$$. Nhân hàm khối xác suất của $$T_r$$ với $$n$$ rồi thế đẳng thức này, ta được $$n\,\mathbb P(T_r=n)=r\binom nr p^r q^{n-r}=r\,\mathbb P(S_n=r)$$.

</details>

**Ví dụ.** Giả sử mỗi phép thử trong phòng thí nghiệm cho kết quả sử dụng được với xác suất $$1/2$$ và cần đạt ba kết quả như vậy.

- **Kết thúc ở đúng phép thử thứ năm.** Bốn phép thử đầu có đúng hai lần thành công và phép thử thứ năm thành công. Xác suất là $$\mathbb P(T_3=5)=\binom42(1/2)^5=3/16$$.

- **Kết thúc chậm nhất ở phép thử thứ năm.** Trong năm phép thử đầu có ít nhất ba lần thành công. Xác suất là $$\mathbb P(T_3\le5)=(\binom53+\binom54+\binom55)/2^5=1/2$$.

## Biểu diễn bằng tổng các thời gian chờ hình học {#independent-geometric-waiting-times}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khoảng cách giữa hai lần thành công liên tiếp)</p>

Đặt $$T_0=0$$ và $$D_j=T_j-T_{j-1}$$ với $$j\ge1$$. Biến $$D_j$$ đếm số phép thử từ ngay sau lần thành công thứ $$j-1$$ đến và kể cả lần thành công thứ $$j$$. Các biến $$D_1,D_2,\ldots$$ độc lập và cùng có phân phối hình học theo quy ước đếm số phép thử, với tham số $$p$$. Khi đó,

$$
T_r=\sum_{j=1}^r D_j,\qquad W_r=\sum_{j=1}^r(D_j-1).
$$

Với hai số nguyên $$0\le a<b$$, số gia $$T_b-T_a$$ có cùng phân phối với $$T_{b-a}$$. Các số gia ứng với những nhóm chỉ số thành công rời nhau là độc lập.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$k\ge1$$ và các số nguyên dương $$d_1,\ldots,d_k$$. Đặt $$n_0=0$$ và $$n_j=d_1+\cdots+d_j$$. Biến cố $$\{D_1=d_1,\ldots,D_k=d_k\}$$ yêu cầu phép thử thứ $$n_j$$ thành công và $$d_j-1$$ phép thử nằm giữa $$n_{j-1}$$ và $$n_j$$ đều thất bại, với mỗi $$j$$. Các vị trí này đã được xác định khi cố định $$d_1,\ldots,d_k$$. Theo tính độc lập của các phép thử Bernoulli,

$$
\mathbb P(D_1=d_1,\ldots,D_k=d_k)
=\prod_{j=1}^k q^{d_j-1}p.
$$

Do $$\sum_{d=1}^{\infty}q^{d-1}p=1$$, khi cộng xác suất đồng thời theo các tọa độ khác ta thu được $$\mathbb P(D_j=d)=q^{d-1}p$$. Hàm khối xác suất đồng thời bằng tích các hàm khối biên, nên mọi họ hữu hạn các biến $$D_j$$ đều độc lập. Cuối cùng, cộng $$D_j=T_j-T_{j-1}$$ từ $$j=1$$ đến $$j=r$$ làm các số hạng ở giữa triệt tiêu và cho $$T_r$$. Trừ $$r$$ để được công thức cho $$W_r$$.

Số gia $$T_b-T_a$$ bằng tổng $$D_{a+1}+\cdots+D_b$$. Vì các $$D_j$$ cùng phân phối và độc lập, tổng này có cùng phân phối với $$D_1+\cdots+D_{b-a}=T_{b-a}$$. Các số gia ứng với những nhóm chỉ số rời nhau là các hàm của những tập biến $$D_j$$ rời nhau, nên độc lập.

</details>

## Hàm sinh và hàm đặc trưng {#generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh xác suất, hàm sinh moment và hàm đặc trưng)</p>

Với số nguyên $$r\ge1$$ và $$0<p<1$$, **hàm sinh xác suất** của $$W_r$$ và $$T_r$$ lần lượt là

$$
G_{W_r}(z)=\mathbb E[z^{W_r}]=\left(\frac p{1-qz}\right)^r,
\qquad
G_{T_r}(z)=\mathbb E[z^{T_r}]=z^rG_{W_r}(z),
\qquad \lvert z\rvert<1/q,
$$

Quy ước $$z^0=1$$ kể cả khi $$z=0$$. Hai **hàm sinh moment** hữu hạn trong miền $$t<-\log q$$ và được cho bởi

$$
M_{W_r}(t)=\mathbb E[e^{tW_r}]=\left(\frac p{1-qe^t}\right)^r,
\qquad M_{T_r}(t)=e^{rt}M_{W_r}(t).
$$

Khi $$t\ge-\log q$$, hai kỳ vọng định nghĩa hàm sinh moment đều bằng $$+\infty$$. Hai **hàm đặc trưng** xác định với mọi $$t\in\mathbb R$$ và được cho bởi

$$
\varphi_{W_r}(t)=\mathbb E[e^{itW_r}]
=\left(\frac p{1-qe^{it}}\right)^r,
\qquad \varphi_{T_r}(t)=e^{irt}\varphi_{W_r}(t).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo phân phối hình học của $$D_j$$, ta có $$\mathbb P(D_j-1=w)=pq^w$$ với mỗi số nguyên $$w\ge0$$. Với số phức $$z$$ thỏa $$\lvert z\rvert<1/q$$, hai tổng cấp số nhân sau hội tụ.

$$
\mathbb E[z^{D_j-1}]=p\sum_{w=0}^{\infty}(qz)^w=\frac{p}{1-qz},
\qquad
\mathbb E[\lvert z\rvert^{D_j-1}]=\frac{p}{1-q\lvert z\rvert}<\infty.
$$

Từ $$W_r=\sum_{j=1}^r(D_j-1)$$, ta có $$z^{W_r}=\prod_{j=1}^r z^{D_j-1}$$. Nhờ tính độc lập, kỳ vọng của tích bằng tích của các kỳ vọng. Do đó $$G_{W_r}(z)=(p/(1-qz))^r$$. Từ $$T_r=W_r+r$$, suy ra $$G_{T_r}(z)=z^rG_{W_r}(z)$$.

Thế $$z=e^t$$ cho hàm sinh moment khi $$qe^t<1$$, tương đương $$t<-\log q$$. Khi $$qe^t\ge1$$, chuỗi $$p\sum_{w=0}^{\infty}(qe^t)^w$$ phân kỳ vì các số hạng không tiến về $$0$$. Đây là kỳ vọng $$\mathbb E[e^{t(D_1-1)}]$$. Trong miền này $$t>0$$ và $$T_r\ge W_r\ge D_1-1$$, nên $$\mathbb E[e^{tT_r}]$$ và $$\mathbb E[e^{tW_r}]$$ đều vô hạn.

Đối với hàm đặc trưng, ta thế $$z=e^{it}$$. Điểm này luôn nằm trong đĩa hội tụ vì $$\lvert e^{it}\rvert=1<1/q$$ với mọi $$t\in\mathbb R$$.

</details>

Khi $$p=1$$, hai biến là hằng số $$W_r=0$$ và $$T_r=r$$, nên $$G_{W_r}(z)=1$$ và $$G_{T_r}(z)=z^r$$. Thế $$z=e^t$$ hoặc $$z=e^{it}$$ cho hàm sinh moment hoặc hàm đặc trưng tương ứng. Xem thêm các công thức tổng quát trong bài [Kỳ vọng]({{ '/vi/writing/probability/expectation/#generating-functions' | relative_url }}).

## Phân phối của số lần thất bại với tham số hình dạng thực {#the-failure-count-law-for-a-real-shape-parameter}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối nhị thức âm với tham số hình dạng thực)</p>

Với số thực $$r>0$$ và $$0<p<1$$, phân phối nhị thức âm $$\operatorname{NB}(r,p)$$ trên $$\{0,1,\ldots\}$$ được xác định bởi hàm khối xác suất

$$
\mathbb P(W=w)=\frac{r^{\overline w}}{w!}\,p^r q^w,\qquad
r^{\overline w}=r(r+1)\cdots(r+w-1),\quad r^{\overline{0}}=1.
$$

Tham số $$r$$ được gọi là **tham số hình dạng**, và $$r^{\overline w}$$ là giai thừa tăng bậc $$w$$ của $$r$$. Với $$r$$ nguyên dương, $$r^{\overline w}/w!=\binom{w+r-1}{w}$$, nên công thức trở về phân phối của số lần thất bại trước lần thành công thứ $$r$$. Tại $$p=1$$, quy ước $$\operatorname{NB}(r,1)$$ tập trung toàn bộ xác suất tại $$0$$ với mọi $$r>0$$.

</div>

Mỗi hệ số $$r^{\overline w}/w!$$ đều dương khi $$r>0$$. Khai triển Taylor của $$(1-s)^{-r}$$ tại $$s=0$$, hay khai triển nhị thức tổng quát, cho

$$
\sum_{w=0}^{\infty}\frac{r^{\overline w}}{w!}s^w=(1-s)^{-r},
\qquad \lvert s\rvert<1.
$$

Thế $$s=q$$, tổng các xác suất bằng $$p^r(1-q)^{-r}=1$$. Thế $$s=qz$$, ta được hàm sinh xác suất $$G_W(z)=p^r(1-qz)^{-r}$$ trên đĩa $$\lvert z\rvert<1/q$$. Khi $$r$$ không nguyên và $$z$$ phức, biểu thức lũy thừa được hiểu theo chuỗi lũy thừa này quanh $$z=0$$.

Diễn giải bằng phép thử dừng ở lần thành công thứ $$r$$ áp dụng khi $$r$$ nguyên dương. Công thức hàm khối mở rộng phân phối cho mọi $$r>0$$. Với $$r$$ cố định, đây là một họ phân phối dạng chuỗi lũy thừa theo tham số $$q$$, có hàm chuẩn hóa $$(1-q)^{-r}$$.

### Moment giai thừa, kỳ vọng và phương sai {#factorial-moments-mean-and-variance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment của phân phối nhị thức âm)</p>

Cho $$W\sim\operatorname{NB}(r,p)$$ với $$r>0$$ và $$0<p\le1$$. Với mỗi số nguyên $$k\ge1$$, ký hiệu $$(W)_k=W(W-1)\cdots(W-k+1)$$ là giai thừa giảm bậc $$k$$ của $$W$$. Khi đó,

$$
\mathbb E[(W)_k]=r^{\overline k}\left(\frac qp\right)^k,\qquad
\mathbb E[W]=\frac{rq}{p},\qquad
\operatorname{Var}(W)=\frac{rq}{p^2}.
$$

Với $$r$$ nguyên dương, số phép thử $$T_r=W_r+r$$ có kỳ vọng và phương sai

$$
\mathbb E[T_r]=\frac rp,\qquad \operatorname{Var}(T_r)=\frac{rq}{p^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$0<p<1$$, chuỗi lũy thừa của $$G_W$$ có bán kính hội tụ $$1/q>1$$, nên có thể lấy đạo hàm theo từng số hạng tại $$z=1$$. Đạo hàm bậc $$k$$ của $$z^w$$ là $$(w)_k z^{w-k}$$ nếu $$w\ge k$$ và bằng $$0$$ nếu $$w<k$$. Do đó $$G_W^{(k)}(1)=\mathbb E[(W)_k]$$. Mặt khác, quy tắc dây chuyền cho đạo hàm của $$(1-qz)^{-a}$$ là $$aq(1-qz)^{-a-1}$$. Áp dụng lần lượt với $$a=r,r+1,\ldots,r+k-1$$, ta được

$$
G_W^{(k)}(z)=p^r r^{\overline k}q^k(1-qz)^{-r-k}.
$$

Tại $$z=1$$, ta có $$(1-q)^{-r-k}=p^{-r-k}$$, nên $$G_W^{(k)}(1)=r^{\overline k}(q/p)^k$$. Lấy $$k=1$$ và $$k=2$$ cho $$\mathbb E[W]=rq/p$$ và $$\mathbb E[W(W-1)]=r(r+1)q^2/p^2$$. Dùng $$W^2=W(W-1)+W$$ để tính phương sai.

$$
\begin{aligned}
\operatorname{Var}(W)
&=\frac{r(r+1)q^2}{p^2}+\frac{rq}{p}-\frac{r^2q^2}{p^2}\\
&=\frac{rq^2}{p^2}+\frac{rq}{p}
=\frac{rq}{p^2}.
\end{aligned}
$$

Với $$r$$ nguyên dương, từ $$T_r=W_r+r$$ ta được kỳ vọng $$rq/p+r=r/p$$ và phương sai bằng phương sai của $$W_r$$. Tại $$p=1$$, $$W=0$$ a.s. với mọi $$r>0$$. Khi $$r$$ nguyên dương thì $$T_r=r$$ a.s., nên các công thức cũng đúng tại đầu mút này.

</details>

Với $$0<p<1$$, phương sai của $$W$$ lớn hơn kỳ vọng, vì $$\operatorname{Var}(W)=\mathbb E[W]/p$$. Nếu dùng kỳ vọng $$\mu=rq/p$$ và tham số hình dạng $$r$$ để tham số hóa phân phối, ta có $$p=r/(r+\mu)$$. Khi đó $$\operatorname{Var}(W)=\mu+\mu^2/r$$.

### Hình dạng và mốt của phân phối {#shape-and-modes}

Với $$0<p<1$$, đặt $$f(w)=\mathbb P(W=w)$$. Để tìm mốt, tức giá trị có xác suất lớn nhất, lấy tỷ số hai xác suất liên tiếp. Với số nguyên $$w\ge1$$, từ $$r^{\overline w}/r^{\overline{w-1}}=r+w-1$$ và $$w!/(w-1)!=w$$, ta có

$$
\frac{f(w)}{f(w-1)}
=\frac{q(w+r-1)}{w}
=1+\frac{q(r-1)-pw}{w}.
$$

Nếu $$0<r\le1$$, tỷ số luôn nhỏ hơn $$1$$ với $$w\ge1$$, nên mốt duy nhất là $$0$$. Nếu $$r>1$$, đặt $$a=(r-1)q/p$$. Tỷ số lớn hơn $$1$$ khi $$w<a$$, bằng $$1$$ khi $$w=a$$ và nhỏ hơn $$1$$ khi $$w>a$$. Do đó, nếu $$a$$ không nguyên thì mốt duy nhất là $$\lfloor a\rfloor$$. Nếu $$a$$ là số nguyên dương thì hai mốt là $$a-1$$ và $$a$$. Với $$r$$ nguyên dương, cộng $$r$$ vào mỗi mốt của $$W_r$$ để được các mốt tương ứng của $$T_r$$.

## Phép chập và tính khả phân vô hạn {#convolution-and-infinite-divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cộng các biến đếm nhị thức âm độc lập)</p>

Nếu $$U\sim\operatorname{NB}(a,p)$$ và $$V\sim\operatorname{NB}(b,p)$$ độc lập, với $$a,b>0$$ và cùng tham số $$p$$, thì $$U+V\sim\operatorname{NB}(a+b,p)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trước hết, xét $$0<p<1$$ và $$0<z<1$$. Khi đó $$p/(1-qz)>0$$, nên có thể cộng các số mũ thực khi nhân hai hàm sinh xác suất. Theo tính độc lập,

$$
G_{U+V}(z)
=G_U(z)G_V(z)
=\left(\frac p{1-qz}\right)^a\left(\frac p{1-qz}\right)^b
=\left(\frac p{1-qz}\right)^{a+b}.
$$

Vế phải là hàm sinh xác suất của $$\operatorname{NB}(a+b,p)$$. Hai hàm sinh bằng nhau trên $$(0,1)$$, nên các hệ số trong khai triển quanh $$0$$ bằng nhau. Mỗi hệ số chính là xác suất tại một số nguyên không âm tương ứng, vì vậy $$U+V$$ có phân phối đã nêu. Khi $$p=1$$, cả hai biến đều bằng $$0$$ a.s. và kết luận vẫn đúng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Hệ quả</span> (Tính khả phân vô hạn)</p>

Với mỗi số nguyên $$m\ge1$$, phân phối $$\operatorname{NB}(r,p)$$ là phân phối của tổng $$m$$ biến độc lập, mỗi biến có phân phối $$\operatorname{NB}(r/m,p)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$m$$ biến độc lập có cùng tham số hình dạng $$r/m$$ và cùng tham số $$p$$. Áp dụng định lý về tổng độc lập $$m-1$$ lần. Các tham số hình dạng cộng lại thành $$m(r/m)=r$$, còn tham số $$p$$ giữ nguyên qua mỗi lần cộng.

</details>

<!-- ## Xấp xỉ chuẩn

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giới hạn chuẩn khi số lần thành công cần đạt tăng)</p>

Cố định $$0<p<1$$. Khi số nguyên $$r\to\infty$$,

$$
\frac{pT_r-r}{\sqrt{rq}}
=\frac{pW_r-rq}{\sqrt{rq}}
\xrightarrow{d}\mathcal N(0,1).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ta có $$T_r=\sum_{j=1}^r D_j$$, trong đó các $$D_j$$ độc lập và cùng có phân phối hình học với kỳ vọng $$1/p$$ và phương sai hữu hạn, dương $$q/p^2$$. Áp dụng [định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}), ta được

$$
\frac{T_r-r/p}{\sqrt{rq}/p}\xrightarrow{d}\mathcal N(0,1).
$$

Nhân tử số và mẫu số với $$p$$ để được biểu thức chuẩn hóa của $$T_r$$ trong định lý. Thế $$T_r=W_r+r$$ vào tử số, ta có $$pT_r-r=pW_r+pr-r=pW_r-rq$$. Vì vậy, hai biểu thức chuẩn hóa bằng nhau.

</details>

Để xấp xỉ $$\mathbb P(T_r\le n)$$ với $$n$$ nguyên, dùng hiệu chỉnh liên tục. Dịch đầu mút trên đến $$n+\tfrac12$$ để tính cả khoảng độ dài một tương ứng với giá trị $$n$$. Gọi $$\Phi$$ là hàm phân phối chuẩn tắc. Khi đó,

$$
\mathbb P(T_r\le n)\approx
\Phi\left(\frac{n+\tfrac12-r/p}{\sqrt{rq}/p}\right).
$$ -->

## Vị trí các lần thành công khi biết tổng số lần {#success-positions-given-the-total-count}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối có điều kiện của vị trí một lần thành công)</p>

Giả sử $$0<p<1$$ và $$n,k,j$$ là các số nguyên thỏa $$1\le j\le k\le n$$. Với điều kiện $$S_n=k$$, bộ vị trí thành công $$(T_1,\ldots,T_k)$$ có phân phối đều trên $$\binom nk$$ bộ tăng gồm $$k$$ vị trí chọn từ $$\{1,\ldots,n\}$$. Với số nguyên $$m$$ thỏa $$j\le m\le n-k+j$$, ta có

$$
\mathbb P(T_j=m\mid S_n=k)
=\frac{\binom{m-1}{j-1}\binom{n-m}{k-j}}{\binom nk}.
$$

Xác suất có điều kiện bằng $$0$$ ngoài khoảng này.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định một bộ gồm $$k$$ vị trí thành công trong $$n$$ phép thử đầu. Theo tính độc lập, biến cố thành công đúng tại những vị trí này có xác suất $$p^kq^{n-k}$$. Vì biến cố đó nằm trong $$\{S_n=k\}$$, ta chia cho $$\mathbb P(S_n=k)=\binom nk p^kq^{n-k}$$ để được xác suất có điều kiện $$1/\binom nk$$ cho mỗi bộ vị trí. Cách tính này cũng được trình bày trong phần [phân phối có điều kiện khi biết tổng số lần thành công]({{ '/vi/writing/statistics/binomial-distribution/#conditioning-on-the-total-number-of-successes' | relative_url }}).

Để có $$T_j=m$$, phép thử thứ $$m$$ phải thành công. Chọn $$j-1$$ vị trí thành công trong số $$m-1$$ phép thử trước đó và $$k-j$$ vị trí thành công trong số $$n-m$$ phép thử sau đó. Hai lựa chọn thực hiện được khi $$m-1\ge j-1$$ và $$n-m\ge k-j$$, tương đương với $$j\le m\le n-k+j$$. Nhân số cách chọn ở hai phía rồi chia cho tổng số $$\binom nk$$ bộ vị trí để được xác suất có điều kiện.

</details>

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
