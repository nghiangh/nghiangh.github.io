---
title: "Phân phối Bernoulli"
slug: bernoulli-distribution
topics: [statistics]
order: 20
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Biến ngẫu nhiên Bernoulli ghi kết quả của một phép thử bằng $$1$$ nếu biến cố đang xét xảy ra và bằng $$0$$ nếu biến cố đó không xảy ra. Chẳng hạn, ta có thể dùng biến này để ghi nhận đồng xu ra mặt ngửa hoặc sản phẩm đạt yêu cầu kiểm tra. Với một dãy phép thử độc lập có cùng xác suất thành công, số lần thành công dẫn đến [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}), còn số phép thử cần chờ đến lần thành công đầu tiên dẫn đến [phân phối hình học]({{ '/vi/writing/statistics/geometric-distribution/' | relative_url }}).

Trong bài này, $$p$$ là xác suất thành công và $$q=1-p$$ là xác suất thất bại. Các khái niệm hàm khối xác suất và hàm phân phối được trình bày trong bài [Phân phối]({{ '/vi/writing/probability/distribution/' | relative_url }}).

## Phân phối Bernoulli {#the-bernoulli-law}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối Bernoulli)</p>

Biến ngẫu nhiên $$X$$ có **phân phối Bernoulli** với tham số $$p\in[0,1]$$, ký hiệu $$X\sim\operatorname{Bernoulli}(p)$$, nếu

$$
\mathbb P(X=1)=p,\qquad \mathbb P(X=0)=q.
$$

Hàm khối xác suất $$p_X(x)=\mathbb P(X=x)$$ bằng $$p$$ tại $$x=1$$, bằng $$q$$ tại $$x=0$$ và bằng $$0$$ ở mọi điểm khác. Với $$0<p<1$$, có thể gộp hai giá trị tại $$0$$ và $$1$$ thành công thức $$p_X(x)=p^xq^{1-x}$$ cho $$x\in\{0,1\}$$.

</div>

Quy ước gọi biến cố đang xét là **thành công** và biến cố đối là **thất bại**. Với một biến cố $$A$$, hàm chỉ thị $$\mathbf 1_A$$ có phân phối Bernoulli với tham số $$\mathbb P(A)$$. Ngược lại, mọi biến Bernoulli đều thỏa $$X=\mathbf 1_{\{X=1\}}$$ a.s. Nếu đổi nhãn $$0$$ và $$1$$, ta được $$1-X\sim\operatorname{Bernoulli}(q)$$. Tại hai đầu mút, $$p=0$$ cho $$X=0$$ a.s. và $$p=1$$ cho $$X=1$$ a.s.

Hàm phân phối $$F_X(t)=\mathbb P(X\le t)$$ được tính bằng cách cộng xác suất của các giá trị không vượt quá $$t$$. Khi $$t<0$$ thì cả hai giá trị đều lớn hơn $$t$$. Khi $$0\le t<1$$ thì chỉ có giá trị $$0$$ thỏa điều kiện. Khi $$t\ge1$$ thì cả hai giá trị đều thỏa.

$$
F_X(t)=
\begin{cases}
0,&t<0,\\
q,&0\le t<1,\\
1,&t\ge1.
\end{cases}
$$

Cho hàm $$g\colon\{0,1\}\to\mathbb R$$. Trên biến cố $$\{X=0\}$$, $$g(X)=g(0)$$ và trên biến cố $$\{X=1\}$$, $$g(X)=g(1)$$. Hai biến cố này có tổng xác suất bằng $$1$$, nên kỳ vọng là

$$
\mathbb E[g(X)]=q\,g(0)+p\,g(1).
$$

Công thức này cho phép tính moment, hàm sinh và hàm đặc trưng bằng cách thay vào một hàm $$g$$ thích hợp.

## Moment, hàm sinh và hàm đặc trưng {#moments-and-transforms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment của biến Bernoulli)</p>

Nếu $$X\sim\operatorname{Bernoulli}(p)$$ thì với mỗi số nguyên $$k\ge1$$,

$$
\mathbb E[X^k]=p,\qquad
\mathbb E[(X-p)^k]=q(-p)^k+p q^k.
$$

Cụ thể, $$\mathbb E[X]=p$$ và $$\operatorname{Var}(X)=pq$$. Với $$0<p<1$$, hệ số bất đối xứng (skewness) và hệ số độ nhọn (kurtosis) lần lượt là

$$
\gamma_1=\frac{1-2p}{\sqrt{pq}},
\qquad
\beta_2=\frac{1}{pq}-3.
$$

Độ nhọn dư (excess kurtosis) bằng $$\beta_2-3=1/(pq)-6$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Moment và phương sai.** Với mỗi số nguyên $$k\ge1$$, lấy $$g(x)=x^k$$ trong công thức kỳ vọng, ta được $$\mathbb E[X^k]=q\cdot0^k+p\cdot1^k=p$$. Vì $$\mathbb E[X]=\mathbb E[X^2]=p$$, suy ra $$\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2=p-p^2=pq$$.

**Moment trung tâm.** Biến $$X-p$$ nhận giá trị $$-p$$ với xác suất $$q$$ và giá trị $$1-p=q$$ với xác suất $$p$$. Do đó $$\mathbb E[(X-p)^k]=q(-p)^k+pq^k$$. Với $$k=3$$ và $$k=4$$, dùng $$p+q=1$$ để rút gọn.

$$
\begin{aligned}
\mathbb E[(X-p)^3]&=-qp^3+pq^3=pq(q-p)(q+p)=pq(1-2p),\\
\mathbb E[(X-p)^4]&=qp^4+pq^4=pq\bigl((p+q)^3-3pq(p+q)\bigr)=pq(1-3pq).
\end{aligned}
$$

**Moment chuẩn hóa.** Với $$0<p<1$$, độ lệch chuẩn là $$\sqrt{pq}>0$$. Đặt $$Z=(X-p)/\sqrt{pq}$$. Hệ số bất đối xứng là $$\mathbb E[Z^3]$$ và hệ số độ nhọn là $$\mathbb E[Z^4]$$. Chia hai moment trung tâm ở trên lần lượt cho $$(pq)^{3/2}$$ và $$(pq)^2$$, ta được $$\gamma_1=(1-2p)/\sqrt{pq}$$ và $$\beta_2=1/(pq)-3$$. Lấy $$\beta_2-3$$ cho độ nhọn dư.

</details>

Viết $$pq=\tfrac14-(p-\tfrac12)^2$$, ta thấy phương sai đạt giá trị lớn nhất $$1/4$$ tại $$p=1/2$$ và bằng $$0$$ tại $$p=0,1$$. Các moment chuẩn hóa chỉ xác định khi phương sai dương.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh và hàm đặc trưng của biến Bernoulli)</p>

Cho $$X\sim\operatorname{Bernoulli}(p)$$ với $$p\in[0,1]$$ và $$q=1-p$$. **Hàm sinh xác suất (PGF)** của $$X$$ là

$$
G_X(z):=\mathbb E[z^X]=q+pz,\qquad z\in\mathbb C,
$$

Quy ước $$z^0=1$$ kể cả khi $$z=0$$. Giá trị tại gốc cho $$G_X(0)=\mathbb P(X=0)=q$$, còn đạo hàm tại gốc cho $$G_X'(0)=\mathbb P(X=1)=p$$.

**Hàm sinh moment (MGF)** của $$X$$ hữu hạn với mọi $$t\in\mathbb R$$ và được cho bởi

$$
M_X(t):=\mathbb E[e^{tX}]=q+pe^t,\qquad t\in\mathbb R.
$$

Với mỗi số nguyên $$k\ge1$$, đạo hàm bậc $$k$$ tại $$t=0$$ cho moment bậc $$k$$, tức $$M_X^{(k)}(0)=\mathbb E[X^k]=p$$.

**Hàm đặc trưng** của $$X$$ được cho bởi

$$
\varphi_X(t):=\mathbb E[e^{itX}]
=q+pe^{it}=q+p\cos t+i\,p\sin t,\qquad t\in\mathbb R.
$$

Với mọi $$t\in\mathbb R$$, ta có $$M_X(t)=G_X(e^t)$$ và $$\varphi_X(t)=G_X(e^{it})$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi hàm $$h\colon\{0,1\}\to\mathbb C$$, công thức $$\mathbb E[h(X)]=q\,h(0)+p\,h(1)$$ vẫn đúng. Khi $$h$$ nhận giá trị phức, ta áp dụng công thức riêng cho phần thực và phần ảo. Ba công thức dưới đây tương ứng với ba cách chọn $$h$$.

**Hàm sinh xác suất.** Cố định $$z\in\mathbb C$$ và chọn $$h(x)=z^x$$. Khi đó $$h(0)=1$$ và $$h(1)=z$$, nên

$$
G_X(z)
=\sum_{x\in\{0,1\}}z^x\mathbb P(X=x)
=qz^0+pz^1
=q+pz.
$$

Vì $$G_X(z)$$ là đa thức bậc không quá một, công thức xác định hàm trên toàn bộ $$\mathbb C$$. Thế $$z=0$$ cho hệ số tự do $$q$$. Lấy đạo hàm rồi thế $$z=0$$ cho hệ số của $$z$$ là $$p$$. Đó lần lượt là xác suất tại $$0$$ và tại $$1$$.

**Hàm sinh moment.** Với $$t\in\mathbb R$$, lấy $$h(x)=e^{tx}$$. Hai giá trị của $$h$$ tại $$0$$ và $$1$$ là $$1$$ và $$e^t$$, nên

$$
M_X(t)
=\sum_{x\in\{0,1\}}e^{tx}\mathbb P(X=x)
=qe^{0t}+pe^{1t}
=q+pe^t.
$$

Tổng chỉ có hai số hạng, đều hữu hạn với mọi $$t\in\mathbb R$$. Vì vậy, ta lấy đạo hàm bậc $$k\ge1$$ theo từng số hạng.

$$
M_X^{(k)}(t)
=\sum_{x\in\{0,1\}}x^k e^{tx}\mathbb P(X=x)
=\mathbb E[X^k e^{tX}]
=pe^t.
$$

Số hạng ứng với $$x=0$$ triệt tiêu vì $$k\ge1$$. Tại $$t=0$$, ta có $$e^{tX}=1$$, nên đạo hàm bậc $$k$$ bằng moment $$\mathbb E[X^k]=p$$.

**Hàm đặc trưng.** Lấy $$h(x)=e^{itx}$$ với $$t\in\mathbb R$$. Vì $$\lvert e^{itX}\rvert=1$$, kỳ vọng phức xác định. Tính kỳ vọng rồi dùng công thức Euler $$e^{it}=\cos t+i\sin t$$, ta được

$$
\varphi_X(t)
=\sum_{x\in\{0,1\}}e^{itx}\mathbb P(X=x)
=qe^0+pe^{it}
=q+p\cos t+i\,p\sin t.
$$

Cuối cùng, thay $$z=e^t$$ và $$z=e^{it}$$ lần lượt vào $$G_X(z)=q+pz$$ cho $$M_X(t)$$ và $$\varphi_X(t)$$.

</details>

Bài [Kỳ vọng]({{ '/vi/writing/probability/expectation/#generating-functions' | relative_url }}) trình bày các công thức tổng quát để tính xác suất và moment từ các hàm này.

## Các phép thử Bernoulli độc lập {#independent-bernoulli-trials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Các phép thử Bernoulli)</p>

Một **dãy phép thử Bernoulli với tham số $$p$$** là dãy biến ngẫu nhiên độc lập $$X_1,X_2,\ldots$$, trong đó mỗi $$X_j$$ có phân phối $$\operatorname{Bernoulli}(p)$$. Xác suất thành công bằng $$p$$ ở mọi phép thử.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xác suất của một dãy kết quả cho trước)</p>

Xét $$n$$ phép thử Bernoulli độc lập với tham số $$0<p<1$$. Với một dãy kết quả cho trước $$x_1,\ldots,x_n\in\{0,1\}$$, đặt $$s=\sum_{j=1}^n x_j$$ là số lần thành công trong dãy đó. Khi ấy,

$$
\mathbb P(X_1=x_1,\ldots,X_n=x_n)=p^s q^{n-s}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Biến cố cần tính là giao $$\bigcap_{j=1}^n\{X_j=x_j\}$$. Do các biến $$X_j$$ độc lập, xác suất của giao bằng tích $$\prod_{j=1}^n\mathbb P(X_j=x_j)$$. Mỗi vị trí có $$x_j=1$$ đóng góp một thừa số $$p$$, còn mỗi vị trí có $$x_j=0$$ đóng góp một thừa số $$q$$. Vậy tích bằng $$p^s q^{n-s}$$.

Khi $$p=0$$, dãy gồm toàn số $$0$$ có xác suất $$1$$. Khi $$p=1$$, dãy gồm toàn số $$1$$ có xác suất $$1$$. Ở mỗi trường hợp, mọi dãy khác đều có ít nhất một kết quả có xác suất $$0$$.

</details>

**Ví dụ.** Giả sử các lần chạy máy độc lập và mỗi lần máy tạo ra một sản phẩm lỗi với xác suất $$p=0.1$$. Quy ước $$1$$ là sản phẩm lỗi. Trong ba lần chạy, riêng dãy kết quả $$(1,0,1)$$ có xác suất $$0.1^2(0.9)=0.009$$. Hai dãy $$(1,1,0)$$ và $$(0,1,1)$$ cũng có xác suất $$0.009$$ cho mỗi dãy vì cùng có hai giá trị $$1$$ và một giá trị $$0$$.

**Lấy mẫu có hoàn lại và không hoàn lại.** Xét một hộp có $$M$$ vật, trong đó $$K$$ vật được đánh dấu, với $$0<K<M$$. Mỗi lần rút, ta chọn đều một vật trong số các vật còn trong hộp. Gọi $$X_j$$ là chỉ thị của biến cố vật rút ở lần $$j$$ được đánh dấu.

Khi rút **có hoàn lại**, các biến $$X_j$$ độc lập và cùng có phân phối Bernoulli với tham số $$K/M$$. Khi rút **không hoàn lại**, sau lần rút đầu tiên còn $$M-1$$ vật. Số vật được đánh dấu còn lại là $$K-1$$ nếu $$X_1=1$$, và là $$K$$ nếu $$X_1=0$$. Do đó,

$$
\mathbb P(X_2=1\mid X_1=1)=\frac{K-1}{M-1},
\qquad
\mathbb P(X_2=1\mid X_1=0)=\frac{K}{M-1}.
$$

Áp dụng công thức xác suất toàn phần theo hai kết quả ở lần rút thứ nhất, ta được

$$
\mathbb P(X_2=1)
=\frac K M\frac{K-1}{M-1}+\frac{M-K}{M}\frac K{M-1}
=\frac{K((K-1)+(M-K))}{M(M-1)}
=\frac K M.
$$

Vì $$0<K<M$$, ta có $$(K-1)/(M-1)<K/M$$. Như vậy, biết vật thứ nhất được đánh dấu làm giảm xác suất vật thứ hai được đánh dấu. Hai biến $$X_1,X_2$$ phụ thuộc dù cả hai có cùng phân phối biên Bernoulli với tham số $$K/M$$. Xem bài [Tính độc lập]({{ '/vi/writing/probability/independence/' | relative_url }}).

### Mô phỏng và ghép cặp {#simulation-and-coupling}

Cho $$U_1,U_2,\ldots$$ là các biến có [phân phối đều chuẩn]({{ '/vi/writing/statistics/uniform-distribution/' | relative_url }}) độc lập. Đặt $$X_j(p)=\mathbf 1_{\{U_j\le p\}}$$. Vì $$\mathbb P(U_j\le p)=p$$, mỗi $$X_j(p)$$ có phân phối $$\operatorname{Bernoulli}(p)$$. Với $$p$$ cố định, các $$X_j(p)$$ độc lập vì mỗi biến chỉ phụ thuộc vào $$U_j$$ tương ứng.

Có thể **ghép cặp** hai biến Bernoulli có tham số $$0\le p\le r\le1$$ bằng cách dùng cùng một $$U_j$$. Bao hàm $$\{U_j\le p\}\subseteq\{U_j\le r\}$$ cho $$X_j(p)\le X_j(r)$$. Hai chỉ thị khác nhau đúng khi $$p<U_j\le r$$, với xác suất $$r-p$$.

<!-- ## Số lần thành công, thời gian chờ và tỷ lệ mẫu

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số lần thành công có phân phối nhị thức)</p>

Xét $$n$$ phép thử Bernoulli độc lập có cùng tham số $$0<p<1$$. Đặt $$S_n=\sum_{j=1}^n X_j$$ là số lần thành công. Khi đó $$S_n\sim\operatorname{Bin}(n,p)$$, với

$$
\mathbb P(S_n=k)=\binom nk p^kq^{n-k},\qquad k=0,\ldots,n.
$$

Ngoài ra, $$\mathbb E[S_n]=np$$ và $$\operatorname{Var}(S_n)=npq$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi tập $$J\subseteq\{1,\ldots,n\}$$ có $$\lvert J\rvert=k$$, gọi $$A_J$$ là biến cố các phép thử ở vị trí thuộc $$J$$ thành công và mọi phép thử ở vị trí khác thất bại. Các $$A_J$$ đôi một rời nhau vì hai tập vị trí khác nhau đòi hỏi kết quả khác nhau ở ít nhất một phép thử. Hợp của chúng là $$\{S_n=k\}$$ vì mỗi dãy có $$k$$ lần thành công xác định đúng một tập $$J$$. Mỗi $$A_J$$ có xác suất $$p^kq^{n-k}$$ theo công thức cho dãy kết quả cho trước. Cộng xác suất qua $$\binom nk$$ tập vị trí cho xác suất tại $$k$$. Vì $$0\le S_n\le n$$ a.s., xác suất bên ngoài $$\{0,\ldots,n\}$$ bằng $$0$$.

Theo tính tuyến tính, $$\mathbb E[S_n]=\sum_{j=1}^n\mathbb E[X_j]=np$$. Để tính phương sai, viết $$S_n-np=\sum_{j=1}^n(X_j-p)$$ rồi khai triển bình phương.

$$
\operatorname{Var}(S_n)
=\sum_{j=1}^n\mathbb E[(X_j-p)^2]
+2\sum_{1\le i<j\le n}\mathbb E[(X_i-p)(X_j-p)].
$$

Với $$i\ne j$$, tính độc lập cho $$\mathbb E[(X_i-p)(X_j-p)]=\mathbb E[X_i-p]\mathbb E[X_j-p]=0$$. Mỗi số hạng trong tổng thứ nhất bằng $$pq$$ theo công thức phương sai Bernoulli, nên $$\operatorname{Var}(S_n)=npq$$.

Để tính hàm sinh xác suất của $$S_n$$, viết $$z^{S_n}=\prod_{j=1}^n z^{X_j}$$ rồi dùng tính độc lập để tách kỳ vọng của tích.

$$
G_{S_n}(z)=\mathbb E\Bigl[\prod_{j=1}^n z^{X_j}\Bigr]
=\prod_{j=1}^n\mathbb E[z^{X_j}]
=(q+pz)^n
=\sum_{k=0}^{n}\binom nk p^kq^{n-k}z^k.
$$

Hệ số của $$z^k$$ bằng xác suất thu được khi đếm các tập vị trí thành công.

</details>

Trong ví dụ về máy sản xuất, xác suất có đúng hai sản phẩm lỗi trong ba lần chạy là $$\binom32(0.009)=0.027$$. Trên bảng Galton với các bước trái và phải độc lập, số bước sang phải xác định vị trí ngang cuối cùng. Các đường đi khác nhau có thể đến cùng một vị trí nếu có cùng số bước sang phải.

Với $$0<p<1$$, đặt $$T=\inf\{j\ge1:X_j=1\}$$ là chỉ số của phép thử thành công đầu tiên, quy ước $$T=\infty$$ khi không có lần thành công. Với mỗi số nguyên $$k\ge1$$, biến cố $$\{T=k\}$$ xảy ra khi $$k-1$$ phép thử đầu thất bại và phép thử thứ $$k$$ thành công. Tính độc lập cho $$\mathbb P(T=k)=q^{k-1}p$$, là hàm khối xác suất của phân phối hình học trên các số nguyên dương.

Biến cố $$\{T>k\}$$ xảy ra khi $$k$$ phép thử đầu thất bại, nên $$\mathbb P(T>k)=q^k$$ với $$k\ge1$$. Công thức cũng đúng tại $$k=0$$ vì $$T\ge1$$. Dãy biến cố $$\{T>k\}$$ giảm đến $$\{T=\infty\}$$, nên tính liên tục từ trên cho $$\mathbb P(T=\infty)=\lim_{k\to\infty}q^k=0$$. Nếu $$T=t<\infty$$, đúng $$t$$ chỉ thị với chỉ số $$k=0,\ldots,t-1$$ bằng $$1$$. Vì vậy $$T=\sum_{k=0}^{\infty}\mathbf 1_{\{T>k\}}$$ a.s. Theo định lý hội tụ đơn điệu, có thể lấy kỳ vọng theo từng số hạng.

$$
\mathbb E[T]=\sum_{k=0}^\infty\mathbb P(T>k)
=\sum_{k=0}^\infty q^k
=\frac{1}{1-q}
=\frac1p.
$$

Tỷ lệ thành công trong mẫu là $$\widehat p_n=S_n/n$$. Chia kỳ vọng của $$S_n$$ cho $$n$$ và phương sai của $$S_n$$ cho $$n^2$$, ta được $$\mathbb E[\widehat p_n]=p$$ và $$\operatorname{Var}(\widehat p_n)=pq/n$$. Vì các $$X_j$$ là IID và bị chặn, [Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}) cho $$\widehat p_n\xrightarrow{\mathrm{a.s.}}p$$. Nếu $$0<p<1$$, phương sai chung $$pq$$ hữu hạn và dương, nên [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}) cho

$$
\frac{\sqrt n(\widehat p_n-p)}{\sqrt{pq}}
=\frac{S_n-np}{\sqrt{npq}}
\xrightarrow{d}\mathcal N(0,1).
$$

## Độ tin cậy của các thành phần độc lập

Giả sử $$n$$ linh kiện hoạt động độc lập và mỗi linh kiện hoạt động với xác suất $$p$$. Trong **hệ thống nối tiếp**, hệ thống hoạt động khi tất cả linh kiện hoạt động, với xác suất $$p^n$$. Trong **hệ thống song song**, chỉ cần ít nhất một linh kiện hoạt động. Biến cố đối là cả $$n$$ linh kiện đều hỏng, nên xác suất hệ thống hoạt động là $$1-q^n$$.

Với hai linh kiện độc lập và $$p=0.9$$, xác suất hoạt động của hệ thống nối tiếp là $$0.81$$, còn của hệ thống song song là $$0.99$$. -->

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
