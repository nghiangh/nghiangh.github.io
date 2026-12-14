---
title: "Phân phối siêu bội"
slug: hypergeometric-distribution
topics: [statistics]
order: 35
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Một biến ngẫu nhiên siêu bội đếm số đối tượng thuộc một loại trong mẫu có kích thước cố định, được chọn đồng xác suất **không hoàn lại**. Mỗi lần rút làm thay đổi thành phần của tổng thể còn lại. Điều này khiến các lần rút phụ thuộc và làm thay đổi phương sai của số đếm. Nếu có nhiều loại đối tượng, phân phối siêu bội đa biến mô tả phân phối đồng thời của các số đếm theo loại.

## Lấy mẫu không hoàn lại {#sampling-without-replacement}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối siêu bội)</p>

Cho một tổng thể gồm $$N\ge 1$$ đối tượng phân biệt, trong đó $$K$$ đối tượng được đánh dấu và $$N-K$$ đối tượng không được đánh dấu, với $$0\le K\le N$$. Lấy mẫu ngẫu nhiên đơn kích thước $$0\le n\le N$$ không hoàn lại. Như vậy, mỗi tập con kích thước $$n$$ có xác suất $$1/\binom{N}{n}$$. Gọi $$X$$ là số đối tượng được đánh dấu trong mẫu. Ta viết

$$
X\sim\operatorname{Hypergeom}(N,K,n).
$$

</div>

Mô hình tương tự có thể được tạo ra theo thứ tự bằng cách chọn với xác suất đều giữa các đối tượng còn lại tại mỗi bước. Mỗi mẫu thứ tự của $$n$$ đối tượng khác nhau sau đó có xác suất $$1/(N)_{\underline n}$$, trong đó $$(a)_{\underline r}=a(a-1)\cdots(a-r+1)$$ và $$(a)_{\underline 0}=1$$. Mỗi mẫu không được sắp xếp tương ứng chính xác với $$n!$$ thứ tự, đưa ra $$n!/(N)_{\underline n}=1/\binom{N}{n}$$.

Viết $$I_j$$ cho chỉ số rằng vẽ $$j$$ được đánh dấu và $$S_j=\sum_{h=1}^j I_h$$, với $$S_0=0$$. Rồi $$X=S_n$$. Đối với bất kỳ lịch sử rút thăm có thể thực hiện với $$j<n$$,

$$
\mathbb P(I_{j+1}=1\mid I_1,\ldots,I_j)=\frac{K-S_j}{N-j}.
$$

Không có điều kiện, mỗi vị trí rút ra có một đối tượng được đánh dấu với xác suất $$p=K/N$$ bởi vì mọi đối tượng đều có khả năng chiếm vị trí đó. Các chỉ số có thể được trao đổi, vì việc chuyển đổi các vị trí rút thăm duy trì khả năng của mỗi mẫu được sắp xếp.

## Miền giá trị và hàm khối xác suất {#support-and-probability-mass-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Miền giá trị và hàm khối xác suất)</p>

Bộ $$L=\max\{0,n-(N-K)\}$$ và $$U=\min\{n,K\}$$. Vậy thì

$$
\mathbb P(X=x)=
\begin{cases}
\displaystyle\frac{\binom Kx\binom{N-K}{n-x}}{\binom Nn},
   & x\in\{L,L+1,\ldots,U\},\\
0, & \text{otherwise}.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Một mẫu có $$x$$ đối tượng được đánh dấu chứa $$n-x$$ đối tượng không được đánh dấu. Các hạn chế $$0\le x\le K$$ và $$0\le n-x\le N-K$$ cho chính xác $$L\le x\le U$$. Đối với bất kỳ số nguyên nào trong khoảng đó, chọn tập con được đánh dấu bằng cách $$\binom Kx$$ và tập con không được đánh dấu bằng cách $$\binom{N-K}{n-x}$$. Mỗi cặp xác định chính xác một mẫu, và có $$\binom Nn$$ mẫu thiết bị có khả năng. Việc phân chia các mẫu này bằng $$x$$ cũng chứng minh danh tính của Vandermonde trong điều kiện này.

$$
\sum_{x=L}^{U}\binom Kx\binom{N-K}{n-x}=\binom Nn.
$$

</details>

Các mẫu đơn được đặt theo sau đó là thay thế $$\binom ab=(a)_{\underline b}/b!$$ vào PMF.

$$
f_X(x)=\binom nx\,\frac{(K)_{\underline x}(N-K)_{\underline{n-x}}}{(N)_{\underline n}},
\qquad L\le x\le U.
$$

Ở đây $$\binom nx$$ chọn các vị trí rút ra chứa các đối tượng được đánh dấu. Hai nhà máy rơi đếm các sắp xếp có thể của các đối tượng khác nhau trong vị trí được đánh dấu và không đánh dấu.

Đối với ngưỡng thực $$t$$ và ngưỡng số nguyên $$b$$, tương ứng,

$$
F_X(t)=\sum_{x=L}^{\min\{U,\lfloor t\rfloor\}} f_X(x),
\qquad
\mathbb P(X\ge b)=\sum_{x=\max\{L,b\}}^U f_X(x)=1-F_X(b-1),
$$

với một số lượng trống bằng không. Các mẫu chứa ít nhất một đối tượng được đánh dấu với xác suất $$1-\binom{N-K}{n}/\binom Nn$$, trong đó $$\binom ab=0$$ là số nguyên $$b<0$$ hoặc $$b>a$$. Nếu là $$n=0$$ hoặc $$K=0$$, thì $$X=0$$ hầu chắc chắn. Nếu là $$n=N$$, thì $$X=K$$ hầu chắc chắn. Nếu là $$K=N$$, thì $$X=n$$ hầu chắc chắn.

### Công thức truy hồi, mốt và tính đối xứng {#recurrence-modes-and-symmetry}

Đối với $$L\le x<U$$, khối lượng liên tiếp đáp ứng

$$
\frac{f_X(x+1)}{f_X(x)}
=\frac{\binom K{x+1}}{\binom Kx}
 \frac{\binom{N-K}{n-x-1}}{\binom{N-K}{n-x}}
=\frac{(K-x)(n-x)}{(x+1)(N-K-n+x+1)}.
$$

Tên gọi là tích cực trong phạm vi này. Khi trừ nó khỏi số nhân sẽ là $$(K+1)(n+1)-(N+2)(x+1)$$. Nếu $$v=(K+1)(n+1)/(N+2)$$, khối lượng do đó tăng lên khi $$x+1<v$$ và giảm khi $$x+1>v$$. Kể từ $$L<v<U+1$$, chế độ duy nhất là $$\lfloor v\rfloor$$ cho số không đầy đủ $$v$$. Nếu $$v$$ là một số nguyên, hai chế độ là $$v-1$$ và $$v$$.

Hai thay đổi quan điểm cho ra những nhận dạng hữu ích. Việc gắn lại các vật thể được đánh dấu và không đánh dấu cho thấy $$n-X\sim\operatorname{Hypergeom}(N,N-K,n)$$. Lấy bổ sung của tập con được chọn sẽ mang lại $$K-X\sim\operatorname{Hypergeom}(N,K,N-n)$$ bởi vì bổ sung là đồng nhất trong các tập con có kích thước $$N-n$$.

## Kỳ vọng, phương sai và các hàm sinh {#mean-variance-and-generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen và hệ số hiệu chỉnh tổng thể hữu hạn)</p>

Để $$p=K/N$$ Rồi $$\mathbb E[X]=np$$. Nếu $$N>1$$, thì

$$
\operatorname{Var}(X)=np(1-p)\frac{N-n}{N-1}.
$$

Hệ số $$(N-n)/(N-1)$$ là hệ số hiệu chỉnh tổng thể hữu hạn đối với **phương sai**. Căn bậc hai của hệ số này là hệ số hiệu chỉnh tương ứng đối với độ lệch chuẩn. Khi $$N=1$$, số đếm là hằng số.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi $$I_j$$ là một [Biến ngẫu nhiên Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}) với tham số $$p$$. Do đó $$\mathbb E[I_j]=p$$, $$\operatorname{Var}(I_j)=p(1-p)$$, và tính tuyến tính cho ra $$\mathbb E[X]=np$$. Đối với các vị trí khác nhau $$i,j$$, khả năng cả hai đều được đánh dấu là $$K(K-1)/(N(N-1))$$ bằng cách đếm các cặp có thứ tự. Vì vậy

$$
\begin{aligned}
\operatorname{Cov}(I_i,I_j)
&=\frac{K(K-1)}{N(N-1)}-\left(\frac{K}{N}\right)^2\\
&=-\frac{K(N-K)}{N^2(N-1)}
=-\frac{p(1-p)}{N-1}.
\end{aligned}
$$

Nếu $$0<p<1$$, tương quan của chúng là $$-1/(N-1)$$. Kết hợp $$n$$ điều khoản biến động và $$n(n-1)$$ điều khoản biến động được sắp xếp cho

$$
\begin{aligned}
\operatorname{Var}(X)
&=np(1-p)-n(n-1)\frac{p(1-p)}{N-1}\\
&=np(1-p)\frac{N-n}{N-1}.
\end{aligned}
$$

</details>

### Mômen giai thừa và hàm sinh xác suất {#factorial-moments-and-the-pgf}

Đối với số nguyên $$0\le r\le n$$, tính toán yếu tố giảm $$(X)_{\underline r}$$ đã sắp xếp các lựa chọn của $$r$$ vị trí được đánh dấu khác nhau từ mẫu. Mỗi một trong các cặp ứng cử viên $$(n)_{\underline r}$$ hoàn toàn bao gồm các đối tượng được đánh dấu với xác suất $$(K)_{\underline r}/(N)_{\underline r}$$. Do đó

$$
\mathbb E[(X)_{\underline r}]=\frac{(n)_{\underline r}(K)_{\underline r}}{(N)_{\underline r}}.
$$

Với $$r=1$$, điều này phục hồi trung bình bất cứ khi nào $$n\ge1$$. Các danh tính $$X^2=(X)_{\underline 2}+X$$ sau đó cho ra khoảnh khắc thô thứ hai, với thuật ngữ đầu tiên là không nếu $$n<2$$. Nói chung hơn, mở rộng $$z^X=(1+(z-1))^X$$ và đưa ra kỳ vọng cho khả năng tạo ra đa nôn

$$
G_X(z)=\sum_{x=L}^U f_X(x)z^x
      =\sum_{r=0}^n
        \frac{(n)_{\underline r}(K)_{\underline r}}{(N)_{\underline r}\,r!}(z-1)^r.
$$

Sự phân biệt ở $$z=1$$ phục hồi các mômen giai thừa. MGF là $$M_X(t)=G_X(e^t)$$ và hàm đặc trưng là $$\varphi_X(t)=G_X(e^{\mathrm{i}t})$$, cả hai được xác định cho tất cả $$t$$ thực. Thuật ngữ *siêu hình học* phản ánh tỷ lệ hợp lý của các hệ số không bằng 0 lân cận trong PGF.

## So sánh với lấy mẫu nhị thức {#comparison-with-binomial-sampling}

Có hoàn lại, các biến chỉ thị cho từng lần rút là độc lập và số lượng có [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}) với tham số $$n$$ và $$p=K/N$$. Tỷ lệ trung bình của nó cũng là $$np$$. Phương sai của phân phối siêu bội nhỏ hơn khi $$1<n\le N$$ và $$0<K<N$$. Đối với một cuộc điều tra toàn bộ tổng thể, $$n=N$$, số đếm siêu bội được biết chính xác.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giới hạn phân phối nhị thức)</p>

Xây dựng $$n$$. Nếu $$N\to\infty$$ và $$K_N/N\to p\in[0,1]$$, thì

$$
X_N\sim\operatorname{Hypergeom}(N,K_N,n)
\quad\Longrightarrow\quad
X_N\xrightarrow{d}\operatorname{Bin}(n,p).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$x\in\{0,\ldots,n\}$$, chia các yếu tố giảm trong công thức mẫu được sắp xếp bằng sức mạnh tương ứng của chúng là $$N$$. Ví dụ: $$(K_N)_{\underline x}/N^x=\prod_{j=0}^{x-1}(K_N/N-j/N)\to p^x$$. Các yếu tố không được đánh dấu có xu hướng là $$(1-p)^{n-x}$$, và $$(N)_{\underline n}/N^n\to1$$. Các sản phẩm trống là một trong số đó. Do đó khối lượng tại mỗi $$x$$ có xu hướng là $$\binom nx p^x(1-p)^{n-x}$$. Có rất nhiều số lượng có thể, vì vậy sự hội tụ của khối lượng mang lại sự hội tụ trong phân phối.

</details>

Một so sánh mẫu hữu hạn sử dụng xác suất của một đối tượng trùng lặp. Trong bộ phận độc lập $$n$$ rút ra từ các đối tượng $$N$$, điều kiện cho tất cả các đối tượng là khác nhau cung cấp luật lấy mẫu được sắp xếp mà không hoàn lại. Hành vi khác nhau giữa hai luật đếm, được định nghĩa là tối đa của sự khác biệt xác suất của chúng đối với các biến cố, do đó là tối đa xác suất của một bản sao. Liên minh kết nối trên cặp vị trí rút ra cho

$$
d_{\mathrm{TV}}\bigl(\operatorname{Hypergeom}(N,K,n),\operatorname{Bin}(n,K/N)\bigr)
\le 1-\frac{(N)_{\underline n}}{N^n}
\le \min\left\{1,\frac{n(n-1)}{2N}\right\}.
$$

Để thấy sự bất đẳng thức đầu tiên, thể hiện xác suất thay thế với một sự kiện đếm như là hỗn hợp trên các mẫu có và không có bản sao. Các thành phần không có bản sao đã bằng với xác suất tương ứng không hoàn lại. Cùng một giới hạn áp dụng cho số lượng đa biến dưới đây vì điều kiện liên quan đến danh tính đối tượng.

## Phân phối siêu bội đa biến {#multivariate-hypergeometric-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối siêu bội đa biến)</p>

Chia dân số thành $$d$$ các loại rời nhau của kích thước $$N_1,\ldots,N_d$$, với $$\sum_{i=1}^d N_i=N$$. Xét một mẫu ngẫu nhiên đơn giản có kích thước $$n$$ mà không hoàn lại, và viết $$Y_i$$ cho số lượng các đối tượng được lấy mẫu từ loại $$i$$. Dấu số $$\mathbf Y=(Y_1,\ldots,Y_d)^\top$$ có phân phối siêu bội đa biến. Sự hỗ trợ của nó là

$$
\mathcal S=\left\{\mathbf y\in\mathbb Z_{\ge0}^d:
  0\le y_i\le N_i\text{ for every }i,\ \sum_{i=1}^d y_i=n\right\}.
$$

</div>

### Hàm khối xác suất đồng thời {#joint-mass-function}

Đối với $$\mathbf y\in\mathcal S$$, chọn $$y_i$$ đối tượng từ loại $$i$$ cho ra $$\binom{N_i}{y_i}$$ khả năng. Các lựa chọn độc lập trong lập luận đếm này kết hợp thành một mẫu không sắp xếp độc đáo. Chia số lượng các mẫu này bằng $$\binom Nn$$ sản lượng

$$
\mathbb P(\mathbf Y=\mathbf y)=
\frac{\prod_{i=1}^d\binom{N_i}{y_i}}{\binom Nn}
=\binom{n}{y_1,\ldots,y_d}
  \frac{\prod_{i=1}^d (N_i)_{\underline{y_i}}}{(N)_{\underline n}}.
$$

Khả năng là không ngoài $$\mathcal S$$. Kết hợp số trên $$\mathcal S$$ đếm tất cả các mẫu kích thước $$n$$ chính xác một lần, chứng minh sự chuẩn hóa. Trong dạng được sắp xếp, hệ số đa số gán các loại để vẽ vị trí và các yếu tố giảm gán đối tượng cho vị trí đó. Đối với $$d=2$$, $$Y_2=n-Y_1$$ và luật của $$Y_1$$ là luật siêu hình học thông thường.

### Phân phối biên, phép gộp nhóm và phân phối có điều kiện {#marginals-grouping-and-conditional-laws}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Gộp nhóm và lấy điều kiện)</p>

Đối với bất kỳ phân vùng $$A_1,\ldots,A_g$$ của các chỉ số hạng mục, các con số nhóm $$W_j=\sum_{i\in A_j}Y_i$$ có một luật siêu hình đa biến với kích thước hạng mục $$\sum_{i\in A_j}N_i$$ và kích thước mẫu $$n$$. Đặc biệt, đối với một tập con $$A$$ của chỉ số hạng mục,

$$
\sum_{i\in A}Y_i\sim\operatorname{Hypergeom}\left(N,\sum_{i\in A}N_i,n\right).
$$

Bây giờ hãy để $$A,B$$ phân vùng các chỉ số hạng mục, và điều kiện trên một quan sát khả thi $$Y_j=y_j$$ cho tất cả $$j\in B$$. Bộ $$N_A=\sum_{i\in A}N_i$$ và $$n_A=n-\sum_{j\in B}y_j$$. Các vectơ còn lại có phân phối siêu hình đa biến với kích thước hạng mục $$(N_i)_{i\in A}$$ và kích thước mẫu $$n_A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các nhóm nhóm thay đổi nhãn trên quần thể và để lại cơ chế lấy mẫu nguyên vẹn. Việc đưa một loại như là nhóm riêng và kết hợp tất cả các loại khác cho thấy rằng $$Y_i\sim\operatorname{Hypergeom}(N,N_i,n)$$. Giữ một số loại như các nhóm riêng biệt và tập hợp phần còn lại cho phép họ cùng nhau biên bởi cùng một cấu trúc.

Đối với điều kiện hóa, xác suất chung của một vectơ đầy đủ khả thi có số $$\prod_{i\in A}\binom{N_i}{y_i}\prod_{j\in B}\binom{N_j}{y_j}$$ và tên gọi $$\binom Nn$$. Để tạo ra biên của các phối hợp được quan sát, cộng tất cả các con số khả thi trong $$A$$. Điều này thay thế $$\prod_{i\in A}\binom{N_i}{y_i}$$ bằng $$\binom{N_A}{n_A}$$, vì ta có thể chọn các đối tượng còn lại $$n_A$$ từ các loại tập hợp. Chia khối lượng chung bằng đường biên này hủy bỏ các yếu tố chung và đưa ra

$$
\mathbb P\bigl(Y_i=y_i\text{ for }i\in A\mid Y_j=y_j\text{ for }j\in B\bigr)
=\frac{\prod_{i\in A}\binom{N_i}{y_i}}{\binom{N_A}{n_A}}.
$$

</details>

### Vectơ kỳ vọng và ma trận hiệp phương sai {#mean-vector-and-covariance-matrix}

Sử dụng $$p_i=N_i/N$$ và viết $$I_{ti}$$ cho chỉ số rằng vẽ $$t$$ thuộc về loại $$i$$, do đó $$Y_i=\sum_{t=1}^n I_{ti}$$. Về cơ bản, $$\mathbb E[Y_i]=np_i$$ và đối với $$N>1$$, $$\operatorname{Var}(Y_i)=np_i(1-p_i)(N-n)/(N-1)$$. Đối với các loại $$i,j$$ khác nhau, có hai thuật ngữ đồng biến khác nhau.

- Theo cùng một số điểm, hai chỉ số loại không thể cả hai đều là một. Do đó là $$\operatorname{Cov}(I_{ti},I_{tj})=-p_i p_j$$.
- Trong các lần rút ra $$t,s$$, khả năng chung là $$(N_i/N)(N_j/(N-1))$$. Khi một đối tượng từ loại $$i$$ đã được xóa, kích thước của loại $$j$$ vẫn là $$N_j$$. Khi trừ $$p_i p_j$$ sẽ là $$\operatorname{Cov}(I_{ti},I_{sj})=p_i p_j/(N-1)$$.

Kết hợp các cặp rút ra cho

$$
\begin{aligned}
\operatorname{Cov}(Y_i,Y_j)
&=-np_i p_j+n(n-1)\frac{p_i p_j}{N-1}\\
&=-np_i p_j\frac{N-n}{N-1},\qquad i\ne j.
\end{aligned}
$$

Tương đương với $$\mathbf p=(p_1,\ldots,p_d)^\top$$,

$$
\mathbb E[\mathbf Y]=n\mathbf p,\qquad
\operatorname{Cov}(\mathbf Y)=n\frac{N-n}{N-1}
  \left(\operatorname{diag}(\mathbf p)-\mathbf p\mathbf p^\top\right).
$$

Matrix hủy diệt vectơ của tất cả, theo thỏa thuận với $$\sum_iY_i=n$$. Khi cả hai biến thể đều tích cực, chia bằng nhân của các lệch chuẩn sẽ là $$\operatorname{Corr}(Y_i,Y_j)=-\sqrt{p_i p_j/((1-p_i)(1-p_j))}$$. Đối với một cuộc điều tra toàn bộ tổng thể hoặc một mẫu trống, tất cả các con số đều không đổi và mối tương quan của chúng là không xác định.

### Mômen giai thừa đồng thời và giới hạn phân phối đa thức {#joint-factorial-moments-and-the-multinomial-limit}

Đối với số nguyên không âm $$r_i$$ với $$r=\sum_i r_i\le n$$, sản phẩm $$\prod_i(Y_i)_{\underline{r_i}}$$ tính các lựa chọn xếp hạng của vị trí trong mỗi loại. Các vị trí được phân bổ cho các loại khác nhau phải là riêng biệt. Có $$(n)_{\underline r}$$ cách để gán vị trí cho các khe $$r$$, và khả năng họ có tất cả các loại yêu cầu là $$\prod_i(N_i)_{\underline{r_i}}/(N)_{\underline r}$$. Do đó,

$$
\mathbb E\left[\prod_{i=1}^d(Y_i)_{\underline{r_i}}\right]
=\frac{(n)_{\underline r}}{(N)_{\underline r}}\prod_{i=1}^d(N_i)_{\underline{r_i}}.
$$

Có hoàn lại, nhãn hạng mục là IID với xác suất $$p_i=N_i/N$$. Các vectơ đếm là đa số với PMF $$\binom{n}{y_1,\ldots,y_d}\prod_i p_i^{y_i}$$. Các phương tiện là giống như trong mô hình không hoàn lại. Kết hợp các tính toán của các lần rút ra tự do phân loại sẽ đưa đến $$n(\operatorname{diag}(\mathbf p)-\mathbf p\mathbf p^\top)$$, vì vậy hệ số hiệu chỉnh tổng thể hữu hạn cân bằng toàn bộ matrix tính toán trong mô hình không hoàn lại.

Đối với cố định $$n,d$$, giả sử $$N\to\infty$$ với $$N_i/N\to\pi_i$$ cho mỗi $$i$$. Trong số PMF chung được sắp xếp, $$(N_i)_{\underline{y_i}}/N^{y_i}\to\pi_i^{y_i}$$ và $$(N)_{\underline n}/N^n\to1$$. Kể từ năm $$\sum_i y_i=n$$, quyền của $$N$$ bị hủy bỏ. Do đó khối lượng tại mỗi vectơ đếm có xu hướng đến khối lượng đa số với vectơ xác suất $$(\pi_1,\ldots,\pi_d)$$. Có rất nhiều vectơ đếm cho cố định $$n,d$$, vì vậy điều này cũng cung cấp sự hội tụ trong phân phối.

## Ước lượng từ mẫu hữu hạn {#estimation-from-a-finite-sample}

Nếu $$N$$ được biết và $$K$$ không được biết, tỷ lệ mẫu $$\widehat p=X/n$$ ước tính là $$p=K/N$$ cho $$n>0$$. Phương trình thời điểm $$X/n\approx K/N$$ cho ra $$\widehat K=NX/n$$, có thể lấy các giá trị không phải số nguyên. Cả hai ước tính đều không thiên vị bởi $$\mathbb E[X]=nK/N$$. Đối với $$N>1$$, quy mô biến số $$X$$ cho ra

$$
\operatorname{Var}(\widehat p)=\frac{p(1-p)}{n}\frac{N-n}{N-1},
\qquad
\operatorname{Var}(\widehat K)=\frac{K(N-K)}{n}\frac{N-n}{N-1}.
$$

Đối với một cuộc điều tra toàn bộ tổng thể cả hai sự khác biệt là không. Nguyên lý tương tự được áp dụng cho mỗi $$Y_i/n$$ đưa ra ước tính không thiên vị về tỷ lệ của các nhóm dân số.

### Phương pháp bắt–đánh dấu–bắt lại {#capturerecapture}

Giả sử $$K>0$$ động vật được đánh dấu và giải phóng, và một mẫu thứ hai của $$n>0$$ động vật khác nhau chứa $$x$$ cá thể được đánh dấu. Nếu động vật được đánh dấu trộn lại vào quần thể và mẫu thứ hai là đồng nhất từ một quần thể cố định có kích thước $$N$$, thì $$X\sim\operatorname{Hypergeom}(N,K,n)$$. Đối với $$x>0$$, giải quyết $$x/n\approx K/N$$ cho ước tính thời điểm là $$Kn/x$$. Nếu $$x=0$$, phương trình thời gian không có giải pháp hữu hạn.

Đối với tính toán xác suất số nguyên, kích thước tổng thể khả dĩ đáp ứng $$N\ge N_{\min}=K+n-x$$. Để $$L(N)=\binom Kx\binom{N-K}{n-x}/\binom Nn$$ Đối với $$N>N_{\min}$$,

$$
\frac{L(N)}{L(N-1)}
=\frac{(N-K)(N-n)}{N(N-K-n+x)}.
$$

Khi trừ tên từ số nhân sẽ là $$Kn-Nx$$. Đối với $$x>0$$, khả năng do đó tăng lên đến $$Kn/x$$ và giảm sau đó. Tối đa số nguyên là $$\lfloor Kn/x\rfloor$$, với sự liên kết ở tiền nhiệm của nó khi $$Kn/x$$ là một số nguyên và tiền nhiệm đó có thể thực hiện. Đối với $$x=0$$, khả năng tăng lên đến một là $$N\to\infty$$, vì vậy không có tối đa hóa hữu hạn.

## Ví dụ tính toán {#worked-examples}

### Kiểm tra chất lượng với hai nhóm {#two-categories-in-a-quality-inspection}

Nhiều thành phần 12 chứa 4 thành phần bị lỗi và 8 thành phần hoạt động. Kiểm tra 5 được chọn một cách đồng nhất mà không cần thay thế. Số lỗi $$X$$ có hỗ trợ $$\{0,1,2,3,4\}$$. Tương lai có hai lỗi chính xác và khả năng ít nhất là hai lỗi là

$$
\begin{aligned}
\mathbb P(X=2)
&=\frac{\binom42\binom83}{\binom{12}{5}}=\frac{14}{33},\\
\mathbb P(X\ge2)
&=1-\frac{\binom40\binom85+\binom41\binom84}{\binom{12}{5}}
=\frac{19}{33}.
\end{aligned}
$$

Số lượng có trung bình $$5/3$$ và biến thể $$5(1/3)(2/3)(7/11)=70/99$$. Việc lấy mẫu độc lập có hoàn lại sẽ có sự biến động $$10/9$$.

### Kiểm kê lấy mẫu theo ba nhóm {#three-categories-in-an-inventory-check}

Một danh mục tồn kho chứa 5 thành phần từ nhà cung cấp A, 4 từ B và 3 từ C. Chọn 4 mà không cần thay thế và ghi $$(Y_A,Y_B,Y_C)$$. Khả năng nhận được chính xác hai từ A và một từ mỗi B và C là

$$
\mathbb P(Y_A=2,Y_B=1,Y_C=1)
=\frac{\binom52\binom41\binom31}{\binom{12}{4}}
=\frac{8}{33}.
$$

Nếu một thành phần từ C được biết đến đã được chọn, ba trong chín thành phần từ A và B chiếm số lượng rút thăm còn lại. Vì vậy,

$$
\mathbb P(Y_A=2\mid Y_C=1)=\frac{\binom52\binom41}{\binom93}=\frac{10}{21}.
$$

Để tính toán xác suất ít nhất ba thành phần từ A hoặc B **kết hợp**, nhóm chúng vào một loại kích thước 9. Điều này mang lại $$\mathbb P(Y_A+Y_B\ge3)=(\binom93\binom31+\binom94\binom30)/\binom{12}{4}=42/55$$.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
