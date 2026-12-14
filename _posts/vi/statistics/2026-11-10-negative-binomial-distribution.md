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

Giả sử một phòng thí nghiệm thực hiện các phép thử độc lập, mỗi phép thử có cùng xác suất cho kết quả sử dụng được. Khi số phép thử được ấn định ở $$n$$, [phân phối nhị thức]{{ '/vi/writing/statistics/binomial-distribution/' | relative_url }} mô tả số kết quả sử dụng được. Khi cần đạt $$r$$ kết quả sử dụng được, phân phối nhị thức âm mô tả số phép thử cần thực hiện hoặc số lần thất bại trước khi đạt mục tiêu. Nếu mục tiêu chỉ là một lần thành công, các số đếm này tương ứng với hai cách biểu diễn của [phân phối hình học]{{ '/vi/writing/statistics/geometric-distribution/' | relative_url }}.

## Số phép thử và số lần thất bại {#trial-count-and-failure-count}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Chờ đến lần thành công thứ r)</p>

Cho $$X_1,X_2,\ldots$$ là biến IID [Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}) với xác suất thành công $$p\in(0,1]$$ và viết $$q=1-p$$. Đối với $$n\ge1$$, đặt $$S_n=\sum_{j=1}^n X_j$$ và để $$S_0=0$$. Đối với một số nguyên $$r\ge1$$, xác định

$$
T_r=\inf\{n\ge1:S_n=r\},\qquad W_r=T_r-r,
$$

với quy ước $$\inf\varnothing=\infty$$. **Số phép thử** $$T_r$$ bao gồm cả phép thử cho lần thành công thứ $$r$$. **Số lần thất bại** $$W_r$$ chỉ đếm những lần thất bại trước lần thành công đó. Các giá trị hữu hạn có thể nhận của hai biến lần lượt bắt đầu từ $$r$$ và $$0$$. Trong toàn bài, ta dùng $$\operatorname{NB}(r,p)$$ cho phân phối của số lần thất bại.

</div>

Khi $$p=1$$, mỗi thử nghiệm đều thành công, nên $$T_r=r$$ và $$W_r=0$$. Khi $$p=0$$, mục tiêu không bao giờ đạt được, vì vậy không có luật về số lượng hữu hạn. Trừ khi nêu rõ khác, kết quả dưới đây sử dụng $$0<p<1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hàm khối xác suất)</p>

Thời gian dừng $$T_r$$ hầu chắc chắn là kết thúc. Chức năng khối lượng của nó và hàm $$W_r$$ là

$$
\begin{aligned}
\mathbb P(T_r=n)&=\binom{n-1}{r-1}p^r q^{n-r}, && n=r,r+1,\ldots,\\
\mathbb P(W_r=w)&=\binom{w+r-1}{w}p^r q^w, && w=0,1,\ldots.
\end{aligned}
$$

Mỗi hàm khối lượng là không bên ngoài bộ chỉ định của nó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Bằng [Luật mạnh mẽ của số lượng lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}), $$S_n/n\to p>0$$ hầu chắc chắn. Về sự kiện này, $$S_n\to\infty$$. Vì $$S_0=0$$ và mỗi tăng là 0 hoặc 1, con số phải đạt đến mọi số nguyên dương trên đường. Do đó $$T_r<\infty$$ hầu chắc chắn, và đạt đến $$r$$ mất ít nhất $$r$$ thử nghiệm.

Đối với $$n\ge r$$, sự kiện $$\{T_r=n\}$$ chính xác là $$\{S_{n-1}=r-1\}\cap\{X_n=1\}$$. Sự kiện đầu tiên chỉ phụ thuộc vào thử nghiệm $$n-1$$ đầu tiên, vì vậy nó độc lập với $$X_n$$. Bởi vì $$S_{n-1}\sim\operatorname{Bin}(n-1,p)$$, ta có

$$
\begin{aligned}
\mathbb P(T_r=n)
&=\mathbb P(S_{n-1}=r-1)\mathbb P(X_n=1)\\
&=\binom{n-1}{r-1}p^{r-1}q^{(n-1)-(r-1)}p\\
&=\binom{n-1}{r-1}p^r q^{n-r}.
\end{aligned}
$$

Khi $$n=r=1$$, yếu tố đầu tiên là $$\mathbb P(S_0=0)=1$$, do đó công thức tương tự cũng áp dụng. Thay thế $$n=w+r$$ cho khối lượng của $$W_r$$, sử dụng $$\binom{w+r-1}{r-1}=\binom{w+r-1}{w}$$.

</details>

## Xác suất tích lũy và mối liên hệ với phân phối nhị thức {#cumulative-probabilities-and-the-binomial-relationship}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số lần thành công và thời điểm chạm ngưỡng)</p>

Đối với số nguyên $$n\ge0$$ và $$r\ge1$$,

$$
\{T_r\le n\}=\{S_n\ge r\},\qquad
\{T_r>n\}=\{S_n<r\}.
$$

Với $$x\ge r$$ thật, đặt $$m=\lfloor x\rfloor$$. CDF và khả năng sống sót là

$$
\begin{aligned}
F_{T_r}(x)&=\sum_{j=r}^{m}\binom mj p^j q^{m-j},\\
\mathbb P(T_r>x)&=\sum_{j=0}^{r-1}\binom mj p^j q^{m-j}.
\end{aligned}
$$

Đối với $$x<r$$, CDF là không. Thay đổi là $$F_{W_r}(x)=F_{T_r}(x+r)$$. Với mỗi số nguyên $$n\ge r$$,

$$
n\,\mathbb P(T_r=n)=r\,\mathbb P(S_n=r).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$T_r\le n$$, thì $$S_n\ge S_{T_r}=r$$ vì số lượng thành công không giảm. Ngược lại, nếu $$S_n\ge r$$, số lượng phải đạt $$r$$ bởi thử nghiệm $$n$$ vì nó bắt đầu từ 0 và tăng lên tối đa một lần mỗi thử nghiệm. Lấy bổ sung cho sự kiện thứ hai nhận dạng. Vì $$T_r$$ có giá trị nguyên số, $$\{T_r\le x\}=\{T_r\le m\}$$. Hai số tiền này tiếp theo bằng cách đánh giá các đuôi thích hợp của luật nhị phân của $$S_m$$. Định dạng cho $$W_r$$ theo sau từ $$W_r=T_r-r$$.

Đối với xác suất điểm, sử dụng $$\binom{n-1}{r-1}=\frac{r}{n}\binom nr$$. Thay thế danh tính này vào hàm khối lượng sẽ là $$n\,\mathbb P(T_r=n)=r\binom nr p^rq^{n-r}$$, và nhân tố sau $$r$$ là khối lượng của $$S_n$$ tại $$r$$.

</details>

**Ví dụ.** Giả sử mỗi thử nghiệm phòng thí nghiệm tạo ra một kết quả có thể sử dụng với xác suất $$1/2$$, và phòng thí nghiệm cần ba kết quả có thể sử dụng. Kết thúc thử nghiệm năm đòi hỏi hai thành công trong bốn thử nghiệm đầu tiên và một thành công trong thử nghiệm năm, có xác suất $$\binom42(1/2)^5=3/16$$. Kết thúc bằng thử nghiệm năm đòi hỏi ba hoặc nhiều thành công trong số năm thử nghiệm đầu tiên, có khả năng $$[\binom53+\binom54+\binom55]/2^5=1/2$$.

## Các thời gian chờ hình học độc lập {#independent-geometric-waiting-times}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khoảng cách giữa hai lần thành công liên tiếp)</p>

Đặt $$T_0=0$$ và $$D_j=T_j-T_{j-1}$$ cho $$j\ge1$$. Các khoảng trống $$D_1,D_2,\ldots$$ là đếm thử nghiệm hình học IID với tham số $$p$$. Đặc biệt,

$$
T_r=\sum_{j=1}^r D_j,\qquad W_r=\sum_{j=1}^r(D_j-1).
$$

Đối với số nguyên $$0\le a<b$$, $$T_b-T_a$$ có luật $$T_{b-a}$$. Sự gia tăng trên các khối rời nhau của chỉ số thành công là độc lập.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$k\ge1$$ và số nguyên tích tích cực $$d_1,\ldots,d_k$$. Đặt $$n_0=0$$ và $$n_j=d_1+\cdots+d_j$$. Sự kiện $$\{D_1=d_1,\ldots,D_k=d_k\}$$ chỉ ra thành công trong mỗi thử nghiệm $$n_j$$ và thất bại trong mỗi thử nghiệm nghiêm ngặt giữa $$n_{j-1}$$ và $$n_j$$. Các phạm vi được chỉ định là rời nhau và, một khi $$d_j$$ được cố định, tất cả các chỉ số thử nghiệm đều xác định. Sự độc lập của các thử nghiệm Bernoulli cho

$$
\mathbb P(D_1=d_1,\ldots,D_k=d_k)
=\prod_{j=1}^k q^{d_j-1}p.
$$

Đối với mỗi tọa độ, $$\sum_{d=1}^{\infty}q^{d-1}p=1$$. Do đó, tổng hợp tất cả các phối hợp khác sẽ đưa ra $$\mathbb P(D_j=d)=q^{d-1}p$$. Các yếu tố khối lượng chung được hiển thị vào các khối lượng biên này, chứng minh sự độc lập của mỗi tập hợp khoảng trống hữu hạn. Kết hợp các khác biệt của kính thiên văn đến $$T_r$$, và trừ $$r$$ đưa ra công thức cho $$W_r$$.

Tăng $$T_b-T_a$$ là tổng số $$D_{a+1},\ldots,D_b$$ và do đó có luật về tổng số $$b-a$$ khoảng trống mới. Các sự gia tăng từ các khối rời nhau phụ thuộc vào các bộ khoảng cách độc lập khác nhau, cho phép chúng độc lập.

</details>

## Các hàm sinh {#generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hàm sinh xác suất, hàm sinh mômen và hàm đặc trưng)</p>

Đối với số nguyên $$r\ge1$$, số **hàm sinh xác suất** là

$$
G_{W_r}(z)=\mathbb E[z^{W_r}]=\left(\frac p{1-qz}\right)^r,
\qquad
G_{T_r}(z)=\mathbb E[z^{T_r}]=z^rG_{W_r}(z),
\qquad \lvert z\rvert<1/q,
$$

ở đó $$z^0=1$$ ở $$z=0$$. **chức năng tạo thời gian** là kết thúc cho $$t<-\log q$$ và đáp ứng

$$
M_{W_r}(t)=\mathbb E[e^{tW_r}]=\left(\frac p{1-qe^t}\right)^r,
\qquad M_{T_r}(t)=e^{rt}M_{W_r}(t).
$$

Cả hai MGF đều bằng $$+\infty$$ cho $$t\ge-\log q$$. Các **hàm đặc trưng** được xác định cho tất cả các $$t$$ thực và đáp ứng

$$
\varphi_{W_r}(t)=\mathbb E[e^{itW_r}]
=\left(\frac p{1-qe^{it}}\right)^r,
\qquad \varphi_{T_r}(t)=e^{irt}\varphi_{W_r}(t).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Số thất bại hình học $$D_j-1$$ có khối lượng $$pq^w$$ tại mỗi $$w\ge0$$. Đối với phức tạp $$z$$ với $$\lvert z\rvert<1/q$$, ta có

$$
\mathbb E[z^{D_j-1}]=p\sum_{w=0}^{\infty}(qz)^w=\frac{p}{1-qz},
\qquad
\mathbb E[\lvert z\rvert^{D_j-1}]=\frac{p}{1-q\lvert z\rvert}<\infty.
$$

Kể từ $$W_r=\sum_{j=1}^r(D_j-1)$$, sản phẩm có thể tích hợp $$z^{W_r}=\prod_{j=1}^r z^{D_j-1}$$ có kỳ vọng bằng với sản phẩm của các kỳ vọng cá nhân theo độc lập. Chuyển $$T_r=W_r+r$$ nhân PGF bằng $$z^r$$.

Thay thế $$z=e^t$$ vào các PGF này sẽ mang lại các MGF bất cứ khi nào $$qe^t<1$$. Khi $$qe^t\ge1$$, chuỗi $$p\sum_{w\ge0}(qe^t)^w$$ khác nhau bởi vì các thuật ngữ của nó không có xu hướng đến 0. Vì $$t\ge-\log q>0$$ trong trường hợp này và $$T_r\ge W_r\ge D_1-1$$, cả hai kỳ vọng đều vô hạn. Đối với các hàm đặc trưng, $$z=e^{it}$$ nằm trong đĩa hội tụ vì $$\lvert e^{it}\rvert=1<1/q$$ cho tất cả $$t$$ thực. Sự thay thế tương tự đưa ra các công thức được nêu.

</details>

Ở mức $$p=1$$, PGF giảm xuống còn $$G_{W_r}(z)=1$$ và $$G_{T_r}(z)=z^r$$. Thay thế $$e^t$$ hoặc $$e^{it}$$ cho ra những biến đổi của hai định vị. Xem [Kỳ vọng]({{ '/vi/writing/probability/expectation/#generating-functions' | relative_url }}) cho danh tính chuyển đổi chung.

## Phân phối của số lần thất bại với tham số hình dạng thực {#the-failure-count-law-for-a-real-shape-parameter}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối số nhị phân âm)</p>

Đối với bất kỳ thực $$r>0$$ và $$0<p<1$$, luật nhị phân âm $$\operatorname{NB}(r,p)$$ trên $$\{0,1,\ldots\}$$ được đưa ra bởi

$$
\mathbb P(W=w)=\frac{r^{\overline w}}{w!}\,p^r q^w,\qquad
r^{\overline w}=r(r+1)\cdots(r+w-1),\quad r^{\overline 0}=1.
$$

Các tham số $$r$$ là **tham số hình dạng**. Đối với số nguyên dương $$r$$, $$r^{\overline w}/w!=\binom{w+r-1}{w}$$, cho số thất bại trước thành công thứ $$r$$. Điểm cuối $$p=1$$ chỉ ra khối lượng điểm ở 0 cho bất kỳ $$r>0$$ nào.

</div>

Mỗi hệ số $$r^{\overline w}/w!$$ là tích cực. Dòng binomial tổng quát cho

$$
\sum_{w=0}^{\infty}\frac{r^{\overline w}}{w!}s^w=(1-s)^{-r},
\qquad \lvert s\rvert<1.
$$

Với $$s=q$$, tổng khối lượng là $$p^r(1-q)^{-r}=1$$. Với $$s=qz$$, cùng một loạt sẽ mang lại $$G_W(z)=p^r(1-qz)^{-r}$$ cho $$\lvert z\rvert<1/q$$. Đối với số không toàn bộ $$r$$ và phức tạp $$z$$, sức mạnh được hiểu thông qua chuỗi này về 0. Việc giải thích dừng sử dụng số nguyên $$r$$, trong khi công thức này xác định phân phối số cho mỗi hình dạng thực tích cực. Đối với cố định $$r$$, nó cũng hiển thị gia đình dòng điện với tham số $$q$$ và chức năng chuẩn hóa $$(1-q)^{-r}$$.

### Mômen giai thừa, kỳ vọng và phương sai {#factorial-moments-mean-and-variance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen của phân phối nhị thức âm)</p>

Đối với $$W\sim\operatorname{NB}(r,p)$$ với $$r>0$$, hãy để $$(W)_k=W(W-1)\cdots(W-k+1)$$ cho số nguyên $$k\ge1$$. Vậy thì

$$
\mathbb E[(W)_k]=r^{\overline k}\left(\frac qp\right)^k,\qquad
\mathbb E[W]=\frac{rq}{p},\qquad
\operatorname{Var}(W)=\frac{rq}{p^2}.
$$

Trong quy ước đếm thử nghiệm với số nguyên $$r$$,

$$
\mathbb E[T_r]=\frac rp,\qquad \operatorname{Var}(T_r)=\frac{rq}{p^2}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$0<p<1$$, chuỗi năng lượng PGF hội tụ trong một đĩa bán kính $$1/q>1$$, vì vậy nó có thể được phân biệt từ từ ở $$z=1$$. Việc phân biệt $$z^w$$ chính xác $$k$$ lần tạo ra $$(w)_k z^{w-k}$$ cho $$w\ge k$$, và tạo ra 0 cho $$w<k$$. Do đó là $$G_W^{(k)}(1)=\mathbb E[(W)_k]$$. Sự phân biệt của hình thức đóng lại cho

$$
G_W^{(k)}(z)=p^r r^{\overline k}q^k(1-qz)^{-r-k}.
$$

Tại $$z=1$$, tên gọi đóng góp $$p^{r+k}$$, cho thời điểm yếu tố được nêu. Ở lệnh một và hai, điều này mang lại $$\mathbb E[W]=rq/p$$ và $$\mathbb E[W(W-1)]=r(r+1)q^2/p^2$$. Từ $$W^2=W(W-1)+W$$,

$$
\begin{aligned}
\operatorname{Var}(W)
&=\frac{r(r+1)q^2}{p^2}+\frac{rq}{p}-\frac{r^2q^2}{p^2}\\
&=\frac{rq^2}{p^2}+\frac{rq}{p}
=\frac{rq}{p^2}.
\end{aligned}
$$

Thêm $$r$$ đến $$W_r$$ làm tăng trung bình bằng $$r$$ và không thay đổi sự khác biệt, tạo ra công thức đếm thử. Tại $$p=1$$, cả hai công thức đều theo dõi trực tiếp từ số lượng liên tục.

</details>

Đối với $$0<p<1$$, $$\operatorname{Var}(W)=\mathbb E[W]/p>\mathbb E[W]$$. Nếu ta tham số bằng trung bình $$\mu=rq/p$$ và hình dạng $$r$$, thì $$p=r/(r+\mu)$$ và $$\operatorname{Var}(W)=\mu+\mu^2/r$$.

### Hình dạng và mốt của phân phối {#shape-and-modes}

Cho $$f(w)=\mathbb P(W=w)$$ là $$0<p<1$$. Đối với $$w\ge1$$, hủy các yếu tố chung trong khối lượng liên tiếp sẽ

$$
\frac{f(w)}{f(w-1)}
=\frac{q(w+r-1)}{w}
=1+\frac{q(r-1)-pw}{w}.
$$

Đối với $$r\le1$$, tỷ lệ này là nghiêm ngặt dưới một, vì vậy chế độ độc đáo là không. Đối với $$r>1$$, đặt $$a=(r-1)q/p$$. Các khối lượng tăng ở các bước với $$w<a$$ và giảm ở các bước với $$w>a$$. Sự bình đẳng chỉ xảy ra khi $$w=a$$ là một số nguyên dương. Do đó, chế độ độc đáo là $$\lfloor a\rfloor$$ cho số không toàn bộ $$a$$, và hai chế độ là $$a-1,a$$ cho số tích cực $$a$$. Đối với số nguyên $$r$$, chuyển đổi mỗi chế độ của $$W_r$$ bằng $$r$$ cho ra tương ứng chế độ của $$T_r$$.

## Phép chập và tính khả phân vô hạn {#convolution-and-infinite-divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cộng các biến đếm nhị thức âm độc lập)</p>

Nếu $$U\sim\operatorname{NB}(a,p)$$ và $$V\sim\operatorname{NB}(b,p)$$ là độc lập với cùng một $$p$$ và $$a,b>0$$, thì $$U+V\sim\operatorname{NB}(a+b,p)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$0<z<1$$ thực, hai PGF có cơ sở tích cực, và độc lập cho

$$
G_{U+V}(z)
=G_U(z)G_V(z)
=\left(\frac p{1-qz}\right)^a\left(\frac p{1-qz}\right)^b
=\left(\frac p{1-qz}\right)^{a+b}.
$$

Cả hai PGF đều có chuỗi năng lượng tương ứng khoảng 0. Vì hai hàm đồng ý cho tất cả $$0<z<1$$, các hệ số đồng ý, và mỗi hệ số là xác suất tại số nguyên không âm tương ứng. Điều này xác định luật của số tiền. Khi $$p=1$$, tất cả các con số đều là không hầu chắc chắn và kết luận tương tự cũng đúng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Hệ quả</span> (Tính khả phân vô hạn)</p>

Đối với mỗi số nguyên $$m\ge1$$, một biến có luật $$\operatorname{NB}(r,p)$$ có cùng một luật như tổng của $$m$$ biến IID với luật $$\operatorname{NB}(r/m,p)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$m$$ biến độc lập, mỗi biến có tham số hình dạng $$r/m$$ và tham số xác suất thành công $$p$$. Việc áp dụng lặp đi lặp lại định lý convolution thêm các hình dạng, do đó tổng số có hình $$m(r/m)=r$$ và cùng một $$p$$.

</details>

<!-- ## Phương pháp gần gũi bình thường

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giới hạn chuẩn khi số lần thành công cần đạt tăng)</p>

Xây dựng $$0<p<1$$. Như số nguyên $$r\to\infty$$,

$$
\frac{pT_r-r}{\sqrt{rq}}
=\frac{pW_r-rq}{\sqrt{rq}}
\xrightarrow{d}\mathcal N(0,1).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự đại diện khoảng cách mang lại $$T_r=\sum_{j=1}^r D_j$$ với số hình học IID $$D_j$$. Mỗi khoảng cách có trung bình $$1/p$$ và biến thể $$q/p^2$$, là hữu hạn và tích cực. [định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}) cho

$$
\frac{T_r-r/p}{\sqrt{rq}/p}\xrightarrow{d}\mathcal N(0,1).
$$

Việc nhân số và tên bằng $$p$$ cho ra biểu thức cho $$T_r$$. Thay thế $$T_r=W_r+r$$ mang lại $$pT_r-r=pW_r+pr-r=pW_r-rq$$, vì vậy hai biến tiêu chuẩn được bình đẳng.

</details>

Để gần gũi $$\mathbb P(T_r\le n)$$ với số nguyên $$n$$, hãy bao gồm sự điều chỉnh liên tục. Phương pháp gần gũi thông thường sử dụng ngưỡng $$n+\tfrac12$$ để bao gồm khoảng cách đại diện cho khối lượng ở $$n$$. Với $$\Phi$$ biểu thị CDF chuẩn bình thường,

$$
\mathbb P(T_r\le n)\approx
\Phi\left(\frac{n+\tfrac12-r/p}{\sqrt{rq}/p}\right).
$$ -->

## Vị trí các lần thành công khi biết tổng số lần {#success-positions-given-the-total-count}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối có điều kiện của vị trí một lần thành công)</p>

Giả sử $$0<p<1$$, $$1\le k\le n$$ và $$1\le j\le k$$. Với $$S_n=k$$, các vị trí thành công được sắp xếp $$(T_1,\ldots,T_k)$$ được phân phối một cách đồng đều trên $$\binom nk$$ tăng $$k$$ lần từ $$\{1,\ldots,n\}$$. Đặc biệt, đối với $$j\le m\le n-k+j$$,

$$
\mathbb P(T_j=m\mid S_n=k)
=\frac{\binom{m-1}{j-1}\binom{n-m}{k-j}}{\binom nk}.
$$

khối lượng điều kiện là không ngoài phạm vi này.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xác định một số tăng trưởng $$k$$ vị trí thành công trong số các thử nghiệm đầu tiên $$n$$. Trong trường hợp các vị trí này thành công và tất cả các vị trí khác thất bại có khả năng $$p^kq^{n-k}$$ theo độc lập. Nó là một tập con của $$\{S_n=k\}$$, có khả năng là $$\binom nk p^kq^{n-k}$$. Chia cho cùng một xác suất điều kiện $$1/\binom nk$$ cho mỗi tuple.

Để đếm các tuples với $$T_j=m$$, chọn $$j-1$$ vị trí thành công từ các thử nghiệm trước $$m-1$$ và $$k-j$$ từ các thử nghiệm sau $$n-m$$. Sản phẩm của họ tính tất cả các tuples như vậy, vì thử nghiệm $$m$$ chính nó được xác định là thành công. Có đủ thử nghiệm trên cả hai bên chính xác khi $$m-1\ge j-1$$ và $$n-m\ge k-j$$. Những bất đẳng thức này cho ra phạm vi được nêu, và chia số lượng tuple bằng $$\binom nk$$ cho ra khối lượng có điều kiện.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
