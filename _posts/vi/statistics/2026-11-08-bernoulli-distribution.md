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

Một biến ngẫu nhiên Bernoulli ghi nhận một biến cố có xảy ra trong một phép thử hay không. Chẳng hạn, nó cho biết đồng xu có ra mặt ngửa hay linh kiện có đạt yêu cầu kiểm tra hay không. Lặp lại phép thử trong cùng điều kiện cho ta một dãy phép thử. Từ dãy đó, ta có thể nghiên cứu số lần thành công, thời gian chờ đến lần thành công đầu tiên hoặc tỉ lệ phép thử thành công.

Trong toàn bài, $$p$$ là xác suất thành công và $$q=1-p$$ là xác suất thất bại. Xem bài [Phân phối]{{ '/vi/writing/probability/distribution/' | relative_url }} để ôn lại định nghĩa của hàm khối xác suất và hàm phân phối tích lũy.

## Phân phối Bernoulli {#the-bernoulli-law}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (phân phối Bernoulli)</p>

Một biến ngẫu nhiên $$X$$ có **phân phối Bernoulli** với tham số $$p\in[0,1]$$, viết là $$X\sim\operatorname{Bernoulli}(p)$$, nếu

$$
\mathbb P(X=1)=p,\qquad \mathbb P(X=0)=q.
$$

Hàm khối xác suất của nó là 0 bên ngoài $$\{0,1\}$$. Đối với $$0<p<1$$, nó có thể được viết là $$p_X(x)=p^xq^{1-x}$$ cho $$x\in\{0,1\}$$.

</div>

Hai nhãn $$1$$ và $$0$$ lần lượt biểu thị thành công và thất bại. Thành công ở đây là biến cố được chọn để nghiên cứu. Với biến cố $$A$$, hàm chỉ thị $$\mathbf 1_A$$ có phân phối Bernoulli với tham số $$\mathbb P(A)$$. Ngược lại, mọi biến Bernoulli đều thỏa mãn $$X=\mathbf 1_{\{X=1\}}$$ hầu chắc chắn. Đổi nhãn tương đương với thay $$X$$ bằng $$1-X$$, có phân phối $$\operatorname{Bernoulli}(q)$$. Tại hai đầu mút $$p=0$$ và $$p=1$$, phân phối tập trung lần lượt tại $$0$$ và $$1$$.

CDF là không dưới $$0$$. Đối với $$0\le t<1$$, sự kiện $$\{X\le t\}$$ chỉ chứa khối lượng tại $$0$$, vì vậy xác suất của nó là $$q$$. Đối với $$t\ge1$$, nó chứa cả hai khối lượng, tổng của chúng là một.

$$
F_X(t)=
\begin{cases}
0,&t<0,\\
q,&0\le t<1,\\
1,&t\ge1.
\end{cases}
$$

Đối với bất kỳ hàm giá trị thực $$g$$ trên $$\{0,1\}$$, ta có thể viết $$g(X)=g(0)\mathbf 1_{\{X=0\}}+g(1)\mathbf 1_{\{X=1\}}$$ hầu chắc chắn. Đặt những kỳ vọng cho

$$
\mathbb E[g(X)]=q\,g(0)+p\,g(1).
$$

Trung bình hai điểm này là điểm khởi đầu cho cả các công thức khoảnh khắc và biến đổi.

## Mômen và các phép biến đổi {#moments-and-transforms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen của biến Bernoulli)</p>

Nếu $$X\sim\operatorname{Bernoulli}(p)$$, thì cho mỗi số nguyên $$k\ge1$$,

$$
\mathbb E[X^k]=p,\qquad
\mathbb E[(X-p)^k]=q(-p)^k+p q^k.
$$

Đặc biệt là $$\mathbb E[X]=p$$ và $$\operatorname{Var}(X)=pq$$. Đối với $$0<p<1$$, sự ngơ và kurtosis là

$$
\gamma_1=\frac{1-2p}{\sqrt{pq}},
\qquad
\beta_2=\frac{1}{pq}-3.
$$

Cục cortosis dư thừa là $$\beta_2-3=1/(pq)-6$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi số nguyên $$k\ge1$$, kỳ vọng hai điểm sẽ mang lại $$\mathbb E[X^k]=q\cdot 0^k+p\cdot 1^k=p$$. Đặc biệt là $$\mathbb E[X]=\mathbb E[X^2]=p$$, tức là $$\operatorname{Var}(X)=p-p^2=pq$$.

Các biến trung tâm lấy giá trị $$-p$$ trên $$\{X=0\}$$ và giá trị $$1-p=q$$ trên $$\{X=1\}$$. Việc áp dụng kỳ vọng hai điểm cho $$g(x)=(x-p)^k$$ sẽ mang lại $$\mathbb E[(X-p)^k]=q(-p)^k+pq^k$$. Ở các lệnh 3 và 4, nó sẽ

$$
\begin{aligned}
\mathbb E[(X-p)^3]&=-qp^3+pq^3=pq(q-p)(q+p)=pq(1-2p),\\
\mathbb E[(X-p)^4]&=qp^4+pq^4=pq\bigl((p+q)^3-3pq(p+q)\bigr)=pq(1-3pq).
\end{aligned}
$$

Đối với $$0<p<1$$, lệch chuẩn là $$\sqrt{pq}>0$$. Sự ngơ là kỳ vọng của khối $$(X-p)/\sqrt{pq}$$, và kurtosis là kỳ vọng của lực thứ tư của nó. Chia các khoảnh khắc trung tâm bằng $$(pq)^{3/2}$$ và $$(pq)^2$$ sẽ có kết quả là $$(1-2p)/\sqrt{pq}$$ và $$1/(pq)-3$$, tương ứng. Giảm ba từ sau này tạo ra độ nhọn vượt mức.

</details>

Sự khác biệt đáp ứng $$pq=\tfrac14-(p-\tfrac12)^2$$. Nó lớn nhất ở $$p=1/2$$ và biến mất ở $$p=0,1$$. Những khoảnh khắc tiêu chuẩn được xác định chỉ khi sự khác biệt tích cực.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hàm sinh của biến Bernoulli)</p>

Hãy để $$X\sim\operatorname{Bernoulli}(p)$$ với $$p\in[0,1]$$ và $$q=1-p$$. **chức năng tạo khả năng (PGF)** của nó là

$$
G_X(z):=\mathbb E[z^X]=q+pz,\qquad z\in\mathbb C,
$$

ở đó $$z^0=1$$ cũng là $$z=0$$. Đặc biệt là $$G_X(0)=\mathbb P(X=0)=q$$ và $$G_X'(0)=\mathbb P(X=1)=p$$.

**chức năng tạo thời gian (MGF)** của nó là hữu hạn cho mọi lập luận thực và đáp ứng

$$
M_X(t):=\mathbb E[e^{tX}]=q+pe^t,\qquad t\in\mathbb R.
$$

Đối với mỗi số nguyên $$k\ge1$$, dẫn xuất thứ $$k$$ của nó ở không mang lại thời điểm thô $$M_X^{(k)}(0)=\mathbb E[X^k]=p$$.

**hàm đặc trưng** của nó là

$$
\varphi_X(t):=\mathbb E[e^{itX}]
=q+pe^{it}=q+p\cos t+i\,p\sin t,\qquad t\in\mathbb R.
$$

Đối với $$t$$ thực, những biến đổi này có liên quan bởi $$M_X(t)=G_X(e^t)$$ và $$\varphi_X(t)=G_X(e^{it})$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Luật $$X$$ chỉ định khối lượng $$q$$ đến $$0$$ và khối lượng $$p$$ đến $$1$$. Đối với bất kỳ hàm $$h\colon\{0,1\}\to\mathbb C$$, kỳ vọng của nó là $$\mathbb E[h(X)]=q\,h(0)+p\,h(1)$$. Điều này cũng đúng với $$h$$ có giá trị phức tạp bằng cách lấy kỳ vọng của các phần thực và tưởng tượng. Chỉ có hai thuật ngữ nhập vào tổng, bao gồm cả khi một trong hai khối lượng là không.

Đối với PGF, xác định $$z\in\mathbb C$$. Các hàm $$h(x)=z^x$$ có giá trị $$h(0)=1$$ và $$h(1)=z$$. Vì vậy

$$
G_X(z)
=\sum_{x\in\{0,1\}}z^x\mathbb P(X=x)
=qz^0+pz^1
=q+pz.
$$

Bởi vì chuỗi kết thúc sau mức một, công thức này áp dụng cho tất cả các phức tạp $$z$$, bao gồm cả những người có $$\lvert z\rvert>1$$. Ở $$z=0$$ thuật ngữ tuyến tính biến mất, do đó $$G_X(0)=q$$. Việc phân biệt đa số cho ra $$G_X'(z)=p$$, mà phục hồi khối lượng ở một khi đánh giá ở không.

Đối với MGF, xác định $$t\in\mathbb R$$. Ở $$\{X=0\}$$, hàm số biểu diễn bằng $$1$$, trong khi ở $$\{X=1\}$$ nó bằng $$e^t$$. Do đó

$$
M_X(t)
=\sum_{x\in\{0,1\}}e^{tx}\mathbb P(X=x)
=qe^{0t}+pe^{1t}
=q+pe^t.
$$

Cả hai thuật ngữ đều hữu hạn cho mỗi $$t$$ thực. Ta có thể phân biệt số lượng hạn bằng thuật ngữ. Đối với mỗi số nguyên $$k\ge1$$,

$$
M_X^{(k)}(t)
=\sum_{x\in\{0,1\}}x^k e^{tx}\mathbb P(X=x)
=\mathbb E[X^k e^{tX}]
=pe^t.
$$

Lệnh gọi tại $$x=0$$ biến mất vì $$k\ge1$$. Tại $$t=0$$, nhân tố biểu diễn bằng một, vì vậy $$M_X^{(k)}(0)=\mathbb E[X^k]=p$$.

Đối với hàm đặc trưng, $$t\in\mathbb R$$ nghĩa là $$\lvert e^{itX}\rvert=1$$, vì vậy kỳ vọng phức tạp được xác định. Các giá trị tại $$X=0$$ và $$X=1$$ là $$1$$ và $$e^{it}$$, tương ứng. Kết hợp hai khối lượng và sử dụng công thức của Euler sẽ cho ra

$$
\varphi_X(t)
=\sum_{x\in\{0,1\}}e^{itx}\mathbb P(X=x)
=qe^0+pe^{it}
=q+p\cos t+i\,p\sin t.
$$

Cuối cùng, thay thế $$z=e^t$$ và $$z=e^{it}$$ vào đa số $$G_X(z)=q+pz$$ sẽ tạo ra $$M_X(t)$$ và $$\varphi_X(t)$$, tương ứng.

</details>

Xem [Kỳ vọng]({{ '/vi/writing/probability/expectation/#generating-functions' | relative_url }}) cho các quy tắc chung liên kết những biến đổi này với xác suất và thời điểm.

## Các phép thử Bernoulli độc lập {#independent-bernoulli-trials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Các phép thử Bernoulli)</p>

Một chuỗi của **Các thử nghiệm Bernoulli với tham số $$p$$** bao gồm các biến ngẫu nhiên độc lập đồng thời $$X_1,X_2,\ldots$$, mỗi thứ đều có luật $$\operatorname{Bernoulli}(p)$$. Tương tự như vậy là có thể thành công trong mọi thử nghiệm.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xác suất của một dãy phép thử có thứ tự)</p>

Nếu $$0<p<1$$ và $$x_1,\ldots,x_n\in\{0,1\}$$, hãy để cho $$s=\sum_{j=1}^n x_j$$. Vậy thì

$$
\mathbb P(X_1=x_1,\ldots,X_n=x_n)=p^s q^{n-s}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự kiện cho chuỗi được sắp xếp là $$\bigcap_{j=1}^n\{X_j=x_j\}$$. Mỗi sự kiện phối hợp phụ thuộc vào chỉ một biến, vì vậy sự độc lập đồng thời cho khả năng của nó là $$\prod_{j=1}^n\mathbb P(X_j=x_j)$$. Các chỉ số mà $$x_j=1$$ đóng góp $$s$$ yếu tố bằng $$p$$ và các chỉ số còn lại đóng góp $$n-s$$ yếu tố bằng $$q$$. Sản phẩm của họ là $$p^s q^{n-s}$$.

Nếu $$p=0$$, mỗi thử nghiệm bằng không hầu chắc chắn, do đó chuỗi tất cả-không có xác suất một. Nếu $$p=1$$, cùng một lập luận cho xác suất một cho chuỗi tất cả-một. Bất kỳ chuỗi nào khác cũng đòi hỏi một kết quả có xác suất bằng không ở một số phối điểm.

</details>

**Ví dụ.** Giả sử một máy sản xuất một mục bị lỗi với xác suất $$p=0.1$$ trên mỗi lần chạy độc lập. Trong ba lần chạy, chuỗi cụ thể bị lỗi, chấp nhận, bị lỗi có xác suất $$0.1^2(0.9)=0.009$$. Các chuỗi khác với chính xác hai lỗi có khả năng tương tự, vì số lượng thành công và thất bại của chúng là giống nhau.

Tính độc lập là một giả thiết mô hình riêng biệt. Nếu một hộp chứa $$K$$ đối tượng được đánh dấu trong số $$M$$ và các bản vẽ đều đồng nhất có hoàn lại, các chỉ số của các bản vẽ được đánh dấu là IID Bernoulli với $$p=K/M$$. Bây giờ giả sử số rút thăm là không hoàn lại và $$0<K<M$$. Sau khi đánh dấu lần đầu tiên, $$K-1$$ trong số $$M-1$$ đối tượng còn lại được đánh dấu. Sau khi rút thăm đầu tiên không đánh dấu, tất cả các đối tượng được đánh dấu $$K$$ vẫn còn. Do đó $$\mathbb P(X_2=1\mid X_1=1)=(K-1)/(M-1)$$ và $$\mathbb P(X_2=1\mid X_1=0)=K/(M-1)$$. Luật xác suất tổng cộng cho

$$
\mathbb P(X_2=1)
=\frac K M\frac{K-1}{M-1}+\frac{M-K}{M}\frac K{M-1}
=\frac{K((K-1)+(M-K))}{M(M-1)}
=\frac K M.
$$

Kể từ $$K<M$$, ta có $$(K-1)/(M-1)<K/M$$. Tỷ lệ thành công cho rút thăm thứ hai thay đổi khi điều kiện trên một rút thăm đầu tiên được đánh dấu, thiết lập sự phụ thuộc mặc dù cả hai chỉ số đều có cùng một biên Bernoulli. Xem [Tính độc lập]({{ '/vi/writing/probability/independence/' | relative_url }}).

### Mô phỏng và ghép cặp {#simulation-and-coupling}

Cho $$U_1,U_2,\ldots$$ là các biến tiêu chuẩn độc lập và đơn vị định nghĩa là $$X_j(p)=\mathbf 1_{\{U_j\le p\}}$$. Sau đó là $$\mathbb P(X_j(p)=1)=p$$, và các chỉ số độc lập vì mỗi chỉ số là hàm của một $$U_j$$ riêng biệt. Điều này cung cấp một phương pháp mô phỏng trực tiếp sử dụng [Phân phối đều]({{ '/vi/writing/statistics/uniform-distribution/' | relative_url }}).

Sử dụng đồng phục tương tự cho nhiều giá trị của $$p$$ là **kết nối**. Nếu là $$p\le r$$, thì là $$X_j(p)\le X_j(r)$$ cho mỗi kết quả, kể từ $$\{U_j\le p\}\subseteq\{U_j\le r\}$$. Hai chỉ số khác nhau chính xác khi $$p<U_j\le r$$, một sự kiện có khả năng là $$r-p$$.

<!-- ## Số lượng thành công, thời gian chờ và tỷ lệ mẫu

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đếm số lần thành công cho phân phối nhị thức)</p>

Đối với thử nghiệm Bernoulli độc lập $$n$$ với tham số chung $$0<p<1$$, hãy cho $$S_n=\sum_{j=1}^n X_j$$. Sau đó là $$S_n\sim\operatorname{Bin}(n,p)$$, với

$$
\mathbb P(S_n=k)=\binom nk p^kq^{n-k},\qquad k=0,\ldots,n.
$$

Ngoài ra, $$\mathbb E[S_n]=np$$ và $$\operatorname{Var}(S_n)=npq$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi tập con $$J\subseteq\{1,\ldots,n\}$$ với $$\lvert J\rvert=k$$, hãy cho rằng $$A_J$$ là trường hợp các thử nghiệm ở vị trí trong $$J$$ thành công và tất cả các thử nghiệm khác thất bại. Các biến cố $$A_J$$ là đôi rời nhau bởi vì các tập con khác nhau đòi hỏi kết quả khác nhau trong một số thử nghiệm. Sự hợp nhất của họ là $$\{S_n=k\}$$ bởi vì mỗi kết quả với $$k$$ thành công xác định chính xác một bộ các vị trí thành công. Theo công thức theo thứ tự, mỗi $$A_J$$ có xác suất $$p^kq^{n-k}$$. Việc cộng thêm các tập con $$\binom nk$$ cho ra khối lượng được tuyên bố là $$k$$. khối lượng bên ngoài $$\{0,\ldots,n\}$$ là không vì mỗi tổng hợp là hoặc không hoặc một hầu chắc chắn.

Theo tính tuyến tính, $$\mathbb E[S_n]=\sum_{j=1}^n\mathbb E[X_j]=np$$. Để tính toán sự khác biệt, viết $$S_n-np=\sum_{j=1}^n(X_j-p)$$ và mở rộng vuông.

$$
\operatorname{Var}(S_n)
=\sum_{j=1}^n\mathbb E[(X_j-p)^2]
+2\sum_{1\le i<j\le n}\mathbb E[(X_i-p)(X_j-p)].
$$

Đối với $$i\ne j$$, độc lập là $$\mathbb E[(X_i-p)(X_j-p)]=\mathbb E[X_i-p]\mathbb E[X_j-p]=0$$. Mỗi thuật ngữ của số tiền đầu tiên bằng $$pq$$ bằng công thức biến thể Bernoulli, đưa ra $$\operatorname{Var}(S_n)=npq$$.

Đối với PGF, danh tính $$z^{S_n}=\prod_{j=1}^n z^{X_j}$$ cho phép ta áp dụng độc lập một lần nữa.

$$
G_{S_n}(z)=\mathbb E\Bigl[\prod_{j=1}^n z^{X_j}\Bigr]
=\prod_{j=1}^n\mathbb E[z^{X_j}]
=(q+pz)^n
=\sum_{k=0}^{n}\binom nk p^kq^{n-k}z^k.
$$

Tỷ lệ $$z^k$$ phù hợp với xác suất được thu được bằng cách đếm các vị trí thành công.

</details>

Trong ví dụ máy, khả năng có chính xác hai lỗi trong ba lần chạy là $$\binom32(0.009)=0.027$$. Đối với một bảng Galton được mô hình bằng các chuyển động trái và phải độc lập, cùng một số lượng cho vị trí ngang cuối cùng. Các con đường khác nhau có thể đạt đến vị trí đó bởi vì chỉ số các chuyển động phải là quyết định điểm cuối.

Đối với $$0<p<1$$, hãy để $$T=\inf\{j\ge1:X_j=1\}$$ là thử nghiệm thành công đầu tiên, với $$T=\infty$$ nếu không có thành công. Đối với mỗi số nguyên $$k\ge1$$, sự kiện $$\{T=k\}$$ là giao điểm của $$\{X_j=0\}$$ cho $$1\le j<k$$ với $$\{X_k=1\}$$. Sự độc lập cho $$\mathbb P(T=k)=q^{k-1}p$$, hàm khối lượng của phân phối hình học trên các số nguyên tích tích cực.

Tương tự, $$\{T>k\}$$ có nghĩa là các thử nghiệm đầu tiên $$k$$ thất bại, do đó $$\mathbb P(T>k)=q^k$$ cho $$k\ge1$$. Công thức này cũng có hiệu lực cho $$k=0$$ vì $$T\ge1$$. Các biến cố $$\{T>k\}$$ giảm xuống còn $$\{T=\infty\}$$. Theo tính liên tục của xác suất từ trên, $$\mathbb P(T=\infty)=\lim_{k\to\infty}q^k=0$$. Đối với kết quả với $$T=t<\infty$$, chính xác các thuật ngữ được lập chỉ số bởi $$k=0,\ldots,t-1$$ bằng một trong $$\sum_{k=0}^{\infty}\mathbf 1_{\{T>k\}}$$. Số tiền này bằng $$T$$, và sự hội tụ đơn tông hợp lý cho phép tính thời hạn kỳ vọng của nó theo thời gian.

$$
\mathbb E[T]=\sum_{k=0}^\infty\mathbb P(T>k)
=\sum_{k=0}^\infty q^k
=\frac{1}{1-q}
=\frac1p.
$$

Đối với tỷ lệ mẫu $$\widehat p_n=S_n/n$$, chia trung bình bằng $$n$$ sẽ là $$\mathbb E[\widehat p_n]=p$$, và chia biến số bằng $$n^2$$ sẽ là $$\operatorname{Var}(\widehat p_n)=pq/n$$. Các thử nghiệm là IID và thỏa mãn $$\mathbb E[\lvert X_1\rvert]=p<\infty$$, vì vậy [Luật số lớn]({{ '/vi/writing/probability/law-of-large-numbers/' | relative_url }}) cung cấp $$\widehat p_n\to p$$ hầu chắc chắn. Nếu $$0<p<1$$, sự khác biệt chung của chúng là $$pq$$ tích cực và hữu hạn. [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}) sau đó cho

$$
\frac{\sqrt n(\widehat p_n-p)}{\sqrt{pq}}
=\frac{S_n-np}{\sqrt{npq}}
\xrightarrow{d}\mathcal N(0,1).
$$

## Độ tin cậy của các thành phần độc lập

Giả sử mỗi thành phần độc lập $$n$$ hoạt động với xác suất $$p$$. Trong một **hệ thống hàng loạt**, mỗi thành phần phải hoạt động, vì vậy hệ thống hoạt động với xác suất $$p^n$$. Trong một **hệ thống song song**, ít nhất một thành phần phải hoạt động, vì vậy khả năng thành công là $$1-q^n$$. Sự bổ sung là sự kiện mà mỗi thành phần thất bại.

Đối với hai thành phần với $$p=0.9$$, hệ thống chuỗi hoạt động với xác suất $$0.81$$ và hệ thống song song hoạt động với xác suất $$0.99$$. Những giá trị này phụ thuộc vào sự độc lập của hai bang thành phần. -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
