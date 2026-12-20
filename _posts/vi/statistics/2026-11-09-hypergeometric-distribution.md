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

Phân phối siêu bội mô tả số phần tử thuộc một nhóm trong mẫu có kích thước cố định, được lấy ngẫu nhiên **không hoàn lại**. Chẳng hạn, nếu kiểm tra năm linh kiện trong một lô, ta có thể dùng phân phối này để tính xác suất mẫu chứa đúng hai linh kiện lỗi. Mỗi lần rút làm thay đổi thành phần của tổng thể còn lại, nên các lần rút thường phụ thuộc nhau. Khi chia tổng thể thành nhiều nhóm, phân phối siêu bội đa biến mô tả đồng thời số phần tử lấy được từ từng nhóm.

## Lấy mẫu không hoàn lại {#sampling-without-replacement}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối siêu bội)</p>

Cho một tổng thể gồm $$N\ge1$$ phần tử phân biệt, trong đó $$K$$ phần tử được đánh dấu và $$N-K$$ phần tử không được đánh dấu, với $$0\le K\le N$$. Lấy mẫu ngẫu nhiên đơn cỡ $$0\le n\le N$$ không hoàn lại, tức là mỗi tập con có $$n$$ phần tử được chọn với xác suất $$1/\binom Nn$$. Gọi $$X$$ là số phần tử được đánh dấu trong mẫu. Khi đó $$X$$ có **phân phối siêu bội**, ký hiệu

$$
X\sim\operatorname{Hypergeom}(N,K,n).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Giai thừa giảm)</p>

Cho $$a\in\mathbb R$$ và số nguyên $$r\ge0$$. **Giai thừa giảm** (*falling factorial*) bậc $$r$$ của $$a$$, ký hiệu $$(a)_{\underline r}$$, được định nghĩa bởi

$$
(a)_{\underline r}=
\begin{cases}
1, & r=0,\\
a(a-1)\cdots(a-r+1), & r\ge1.
\end{cases}
$$

Chỉ số $$r$$ có gạch dưới cho biết số thừa số trong tích giảm dần. Khi $$r=0$$, tích rỗng bằng $$1$$.

</div>

Chẳng hạn, $$(5)_{\underline 3}=5\cdot4\cdot3=60$$. Đây là số cách rút có thứ tự ba phần tử khác nhau từ năm phần tử. Lần đầu có năm lựa chọn, lần hai còn bốn và lần ba còn ba.

Tương tự, khi rút $$n$$ phần tử không hoàn lại từ $$N$$ phần tử, có $$(N)_{\underline n}$$ dãy rút có thể xảy ra. Nếu mỗi lần đều chọn đều trong số các phần tử còn lại, mỗi dãy có xác suất $$1/(N)_{\underline n}$$ theo quy tắc nhân xác suất. Mỗi mẫu không xét thứ tự tương ứng với $$n!$$ dãy, nên xác suất của mẫu bằng $$n!/(N)_{\underline n}=1/\binom Nn$$.

Gọi $$I_j$$ là chỉ thị của biến cố phần tử ở lần rút thứ $$j$$ được đánh dấu. Đặt $$S_j=\sum_{h=1}^j I_h$$ và $$S_0=0$$, nên $$X=S_n$$. Sau $$j<n$$ lần rút, tổng thể còn $$N-j$$ phần tử, trong đó $$K-S_j$$ phần tử được đánh dấu. Do đó, với mỗi lịch sử có xác suất dương,

$$
\mathbb P(I_{j+1}=1\mid I_1,\ldots,I_j)=\frac{K-S_j}{N-j}.
$$

Xác suất biên để lần rút thứ $$j$$ cho phần tử được đánh dấu là $$p=K/N$$. Lý do là mỗi phần tử ban đầu có cùng xác suất xuất hiện tại vị trí thứ $$j$$. Dãy các chỉ thị có **tính trao đổi**. Hoán vị các vị trí rút giữ nguyên xác suất của từng dãy phần tử và do đó giữ nguyên phân phối đồng thời của các chỉ thị.

## Miền giá trị và hàm khối xác suất {#support-and-probability-mass-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Miền giá trị và hàm khối xác suất)</p>

Đặt $$L=\max\{0,n-(N-K)\}$$ và $$U=\min\{n,K\}$$. Hàm khối xác suất của $$X$$ được cho bởi

$$
\mathbb P(X=x)=
\begin{cases}
\displaystyle\frac{\binom Kx\binom{N-K}{n-x}}{\binom Nn},
   & x\in\{L,L+1,\ldots,U\},\\
0, & \text{trong các trường hợp còn lại}.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu mẫu chứa $$x$$ phần tử được đánh dấu thì phải chứa $$n-x$$ phần tử không được đánh dấu. Điều kiện $$0\le x\le K$$ và $$0\le n-x\le N-K$$ tương đương với $$L\le x\le U$$.

Với mỗi số nguyên $$x$$ trong khoảng đó, ta có $$\binom Kx$$ cách chọn các phần tử được đánh dấu và $$\binom{N-K}{n-x}$$ cách chọn các phần tử còn lại. Mỗi cặp lựa chọn xác định đúng một mẫu. Chia số mẫu thỏa điều kiện cho tổng số $$\binom Nn$$ mẫu đồng xác suất, ta được công thức trên. Đếm toàn bộ mẫu theo từng giá trị của $$x$$ cũng cho đẳng thức Vandermonde

$$
\sum_{x=L}^{U}\binom Kx\binom{N-K}{n-x}=\binom Nn.
$$

</details>

Thay $$\binom ab=(a)_{\underline b}/b!$$ vào hàm khối xác suất, rồi gom $$n!/(x!(n-x)!)$$ thành $$\binom nx$$, ta được công thức theo cách đếm mẫu có thứ tự.

$$
f_X(x)=\binom nx\,\frac{(K)_{\underline x}(N-K)_{\underline{n-x}}}{(N)_{\underline n}},
\qquad x\in\{L,\ldots,U\}.
$$

Trong công thức này, $$\binom nx$$ đếm số cách chọn $$x$$ vị trí cho các phần tử được đánh dấu. Hai giai thừa giảm ở tử số lần lượt đếm số cách điền các phần tử được đánh dấu và không được đánh dấu vào những vị trí tương ứng. Mẫu số đếm tất cả các dãy rút có thể xảy ra.

Với ngưỡng thực $$t$$ và ngưỡng nguyên $$b$$, hàm phân phối và xác suất đuôi trên lần lượt là

$$
F_X(t)=\sum_{x=L}^{\min\{U,\lfloor t\rfloor\}} f_X(x),
\qquad
\mathbb P(X\ge b)=\sum_{x=\max\{L,b\}}^U f_X(x)=1-F_X(b-1),
$$

Quy ước tổng rỗng bằng $$0$$ và $$\binom ab=0$$ nếu số nguyên $$b$$ nằm ngoài $$[0,a]$$. Xác suất có ít nhất một phần tử được đánh dấu bằng $$1-\binom{N-K}{n}/\binom Nn$$ vì biến cố đối là chọn cả mẫu từ $$N-K$$ phần tử không được đánh dấu.

Nếu $$n=0$$ hoặc $$K=0$$ thì $$X=0$$ a.s. Nếu $$n=N$$ thì $$X=K$$ a.s. Nếu $$K=N$$ thì $$X=n$$ a.s.

### Công thức truy hồi, mode và tính đối xứng {#recurrence-modes-and-symmetry}

Với số nguyên $$L\le x<U$$, lấy tỷ số hai xác suất liên tiếp rồi rút gọn các hệ số nhị thức.

$$
\frac{f_X(x+1)}{f_X(x)}
=\frac{\binom K{x+1}}{\binom Kx}
 \frac{\binom{N-K}{n-x-1}}{\binom{N-K}{n-x}}
=\frac{(K-x)(n-x)}{(x+1)(N-K-n+x+1)}.
$$

Mẫu số của tỷ số dương trên miền đang xét. Lấy tử số trừ mẫu số cho $$(K+1)(n+1)-(N+2)(x+1)$$. Đặt $$v=(K+1)(n+1)/(N+2)$$. Khi $$x+1<v$$, xác suất tăng từ $$x$$ lên $$x+1$$. Khi $$x+1=v$$, hai xác suất bằng nhau. Khi $$x+1>v$$, xác suất giảm.

Vì $$L<v<U+1$$, nếu $$v$$ không nguyên thì mode duy nhất là $$\lfloor v\rfloor$$. Nếu $$v$$ nguyên thì hai mode là $$v-1$$ và $$v$$. Khi miền giá trị chỉ có một điểm, điểm đó là mode duy nhất.

Nếu đổi nhãn đánh dấu và không đánh dấu, số phần tử thuộc nhóm mới trong mẫu là $$n-X\sim\operatorname{Hypergeom}(N,N-K,n)$$. Nếu xét phần bù của mẫu, số phần tử được đánh dấu còn lại là $$K-X\sim\operatorname{Hypergeom}(N,K,N-n)$$. Phân phối thứ hai có được vì mỗi tập con cỡ $$N-n$$ là phần bù của đúng một mẫu cỡ $$n$$.

## Kỳ vọng, phương sai và các hàm sinh {#mean-variance-and-generating-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng, phương sai và hệ số hiệu chỉnh tổng thể hữu hạn)</p>

Đặt $$p=K/N$$. Khi đó $$\mathbb E[X]=np$$. Nếu $$N>1$$ thì

$$
\operatorname{Var}(X)=np(1-p)\frac{N-n}{N-1}.
$$

Hệ số $$(N-n)/(N-1)$$ hiệu chỉnh **phương sai** $$np(1-p)$$ theo kích thước tổng thể hữu hạn. Với độ lệch chuẩn, hệ số tương ứng là căn bậc hai của hệ số này. Nếu $$N=1$$, số đếm là hằng số và có phương sai bằng $$0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi chỉ thị $$I_j$$ là một [biến Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }}) với tham số $$p$$, nên $$\mathbb E[I_j]=p$$ và $$\operatorname{Var}(I_j)=p(1-p)$$. Do $$X=\sum_{j=1}^n I_j$$, tính tuyến tính của kỳ vọng cho $$\mathbb E[X]=np$$.

Với $$N>1$$ và hai vị trí khác nhau $$i,j$$ trong mẫu, có $$N(N-1)$$ cặp phần tử có thứ tự đồng xác suất. Trong đó, $$K(K-1)$$ cặp gồm hai phần tử được đánh dấu. Do vậy $$\mathbb E[I_iI_j]=\mathbb P(I_i=1,I_j=1)=K(K-1)/(N(N-1))$$. Trừ tích của hai kỳ vọng biên cho

$$
\begin{aligned}
\operatorname{Cov}(I_i,I_j)
&=\frac{K(K-1)}{N(N-1)}-\left(\frac{K}{N}\right)^2\\
&=-\frac{K(N-K)}{N^2(N-1)}
=-\frac{p(1-p)}{N-1}.
\end{aligned}
$$

Nếu $$0<p<1$$ thì hai chỉ thị đang xét có hệ số tương quan $$-1/(N-1)$$. Khi khai triển phương sai của $$X=\sum_{j=1}^n I_j$$, có $$n$$ số hạng phương sai và $$n(n-1)$$ số hạng hiệp phương sai ứng với các cặp có thứ tự $$i\ne j$$. Do đó,

$$
\begin{aligned}
\operatorname{Var}(X)
&=np(1-p)-n(n-1)\frac{p(1-p)}{N-1}\\
&=np(1-p)\frac{N-n}{N-1}.
\end{aligned}
$$

</details>

### Moment giai thừa và hàm sinh xác suất {#factorial-moments-and-the-pgf}

Với số nguyên $$0\le r\le n$$, $$(X)_{\underline r}$$ đếm số cách chọn có thứ tự $$r$$ vị trí khác nhau trong số các vị trí chứa phần tử được đánh dấu. Trong mẫu có $$(n)_{\underline r}$$ bộ vị trí có thể chọn. Với mỗi bộ, xác suất tất cả $$r$$ vị trí đều chứa phần tử được đánh dấu là $$(K)_{\underline r}/(N)_{\underline r}$$. Lấy tổng kỳ vọng của các chỉ thị tương ứng, ta được

$$
\mathbb E[(X)_{\underline r}]=\frac{(n)_{\underline r}(K)_{\underline r}}{(N)_{\underline r}}.
$$

Lấy $$r=1$$ cho lại kỳ vọng $$\mathbb E[X]=nK/N$$ khi $$n\ge1$$. Dùng $$X^2=(X)_{\underline 2}+X$$ cho moment thô bậc hai. Nếu $$n<2$$, số hạng $$(X)_{\underline 2}$$ bằng $$0$$.

Để tính hàm sinh xác suất, khai triển $$z^X=(1+(z-1))^X$$. Hệ số của $$(z-1)^r$$ là $$\binom Xr=(X)_{\underline r}/r!$$. Lấy kỳ vọng theo từng số hạng và dùng công thức moment giai thừa,

$$
G_X(z)=\sum_{x=L}^U f_X(x)z^x
      =\sum_{r=0}^n
        \frac{(n)_{\underline r}(K)_{\underline r}}{(N)_{\underline r}\,r!}(z-1)^r.
$$

Đạo hàm bậc $$r$$ của $$G_X$$ tại $$z=1$$ cho lại moment giai thừa bậc $$r$$. Do $$X$$ chỉ nhận hữu hạn giá trị, hàm sinh moment $$M_X(t)=G_X(e^t)$$ và hàm đặc trưng $$\varphi_X(t)=G_X(e^{\mathrm{i}t})$$ đều xác định với mọi $$t\in\mathbb R$$. Tên *siêu bội* gắn với việc tỷ số hai hệ số khác $$0$$ liên tiếp trong $$G_X$$ là một hàm hữu tỷ của chỉ số.

## So sánh với lấy mẫu nhị thức {#comparison-with-binomial-sampling}

Khi lấy mẫu có hoàn lại, các chỉ thị độc lập và số phần tử được đánh dấu có [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}) với tham số $$n$$ và $$p=K/N$$. Hai cách lấy mẫu có cùng kỳ vọng $$np$$. Với $$1<n\le N$$ và $$0<K<N$$, hệ số $$(N-n)/(N-1)$$ nhỏ hơn $$1$$, nên phương sai của phân phối siêu bội nhỏ hơn phương sai nhị thức. Khi khảo sát toàn bộ tổng thể, $$n=N$$ và số đếm bằng đúng $$K$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giới hạn phân phối nhị thức)</p>

Cố định số nguyên $$n\ge0$$. Nếu $$N\to\infty$$ và $$K_N/N\to p\in[0,1]$$ thì

$$
X_N\sim\operatorname{Hypergeom}(N,K_N,n)
\quad\Longrightarrow\quad
X_N\xrightarrow{d}\operatorname{Bin}(n,p).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi $$x\in\{0,\ldots,n\}$$, dùng dạng hàm khối theo mẫu có thứ tự. Công thức này vẫn cho xác suất $$0$$ khi $$x$$ nằm ngoài miền giá trị vì có ít nhất một giai thừa giảm ở tử số bằng $$0$$. Chia hai giai thừa giảm ở tử số lần lượt cho $$N^x$$ và $$N^{n-x}$$, và chia mẫu số cho $$N^n$$.

Vì $$x$$ và $$n$$ cố định, $$(K_N)_{\underline x}/N^x=\prod_{j=0}^{x-1}(K_N/N-j/N)\to p^x$$. Tương tự, $$(N-K_N)_{\underline{n-x}}/N^{n-x}\to(1-p)^{n-x}$$ và $$(N)_{\underline n}/N^n\to1$$. Tích rỗng được quy ước bằng $$1$$. Do đó, xác suất tại mỗi $$x$$ hội tụ về $$\binom nx p^x(1-p)^{n-x}$$. Vì tập $$\{0,\ldots,n\}$$ hữu hạn và cố định, hội tụ của các xác suất điểm cho hội tụ theo phân phối.

</details>

Có thể đánh giá sai số xấp xỉ ở cỡ mẫu hữu hạn qua xác suất rút trùng. Trong $$n$$ lần rút đều, độc lập và có hoàn lại, gọi $$D$$ là biến cố tất cả phần tử được rút đều khác nhau. Với điều kiện $$D$$, mẫu có thứ tự có cùng phân phối với mẫu không hoàn lại. Khoảng cách biến thiên toàn phần $$d_{\mathrm{TV}}$$ là supremum của chênh lệch tuyệt đối giữa xác suất của cùng một biến cố theo hai phân phối. Với hai phân phối số đếm đang xét, ta có

$$
d_{\mathrm{TV}}\bigl(\operatorname{Hypergeom}(N,K,n),\operatorname{Bin}(n,K/N)\bigr)
\le 1-\frac{(N)_{\underline n}}{N^n}
\le \min\left\{1,\frac{n(n-1)}{2N}\right\}.
$$

Để có cận thứ nhất, gọi $$A$$ là một biến cố về số đếm trong mô hình có hoàn lại và viết $$\mathbb P(A)=\mathbb P(A\mid D)\mathbb P(D)+\mathbb P(A\mid D^c)\mathbb P(D^c)$$ khi $$\mathbb P(D^c)>0$$. Xác suất $$\mathbb P(A\mid D)$$ trùng với xác suất của biến cố tương ứng trong mô hình không hoàn lại. Lấy hiệu với $$\mathbb P(A\mid D)$$ rồi lấy trị tuyệt đối cho cận $$\mathbb P(D^c)$$. Nếu $$\mathbb P(D^c)=0$$, hai phân phối trùng nhau.

Với mỗi cặp vị trí rút khác nhau, xác suất rút đúng cùng một phần tử là $$1/N$$. Áp dụng bất đẳng thức hợp cho $$\binom n2$$ cặp vị trí, ta được cận $$n(n-1)/(2N)$$. Cận này cũng áp dụng cho vector số đếm đa biến vì biến cố $$D$$ chỉ xét danh tính phần tử được rút.

## Phân phối siêu bội đa biến {#multivariate-hypergeometric-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối siêu bội đa biến)</p>

Chia tổng thể thành $$d$$ nhóm đôi một rời nhau có kích thước $$N_1,\ldots,N_d$$, với $$\sum_{i=1}^d N_i=N$$. Lấy mẫu ngẫu nhiên đơn cỡ $$n$$ không hoàn lại và gọi $$Y_i$$ là số phần tử của nhóm $$i$$ trong mẫu. Vector $$\mathbf Y=(Y_1,\ldots,Y_d)^\top$$ có **phân phối siêu bội đa biến**. Miền giá trị của vector là

$$
\mathcal S=\left\{\mathbf y\in\mathbb Z_{\ge0}^d:
\quad y_i\le N_i\quad (i=1,\ldots,d),\qquad \sum_{i=1}^d y_i=n\right\}.
$$

</div>

### Hàm khối xác suất đồng thời {#joint-mass-function}

Với $$\mathbf y\in\mathcal S$$, có $$\binom{N_i}{y_i}$$ cách chọn $$y_i$$ phần tử từ nhóm $$i$$. Do các nhóm đôi một rời nhau, mỗi bộ lựa chọn xác định đúng một mẫu không xét thứ tự. Nhân số cách chọn ở các nhóm rồi chia cho tổng số $$\binom Nn$$ mẫu đồng xác suất, ta được

$$
\mathbb P(\mathbf Y=\mathbf y)=
\frac{\prod_{i=1}^d\binom{N_i}{y_i}}{\binom Nn}
=\binom{n}{y_1,\ldots,y_d}
  \frac{\prod_{i=1}^d (N_i)_{\underline{y_i}}}{(N)_{\underline n}}.
$$

Xác suất bằng $$0$$ ngoài $$\mathcal S$$. Cộng tử số theo $$\mathbf y\in\mathcal S$$ đếm đúng một lần mỗi mẫu cỡ $$n$$, nên tổng xác suất bằng $$1$$. Ở dạng mẫu có thứ tự, hệ số đa thức đếm số cách gán nhóm cho các vị trí rút, còn các giai thừa giảm đếm số cách điền các phần tử cụ thể. Với $$d=2$$, $$Y_2=n-Y_1$$ và $$Y_1\sim\operatorname{Hypergeom}(N,N_1,n)$$.

### Phân phối biên, phép gộp nhóm và phân phối có điều kiện {#marginals-grouping-and-conditional-laws}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Gộp nhóm và lấy điều kiện)</p>

Cho $$A_1,\ldots,A_g$$ là một phân hoạch của tập chỉ số nhóm. Khi gộp các nhóm có chỉ số thuộc cùng một $$A_j$$, các số đếm $$W_j=\sum_{i\in A_j}Y_i$$ có phân phối siêu bội đa biến với kích thước nhóm $$\sum_{i\in A_j}N_i$$ và cỡ mẫu $$n$$. Cụ thể, với tập chỉ số nhóm $$A$$ bất kỳ,

$$
\sum_{i\in A}Y_i\sim\operatorname{Hypergeom}\left(N,\sum_{i\in A}N_i,n\right).
$$

Cho $$A,B$$ là hai tập khác rỗng phân hoạch tập chỉ số nhóm. Giả sử quan sát $$Y_j=y_j$$ với mọi $$j\in B$$ là một biến cố có xác suất dương. Đặt $$N_A=\sum_{i\in A}N_i$$ và $$n_A=n-\sum_{j\in B}y_j$$. Phân phối có điều kiện của vector $$(Y_i)_{i\in A}$$ là phân phối siêu bội đa biến với kích thước các nhóm $$(N_i)_{i\in A}$$ và cỡ mẫu $$n_A$$. Nếu $$N_A=0$$ thì $$n_A=0$$ và mọi số đếm còn lại đều bằng $$0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gộp nhóm chỉ thay đổi nhãn gán cho các phần tử. Các mẫu cỡ $$n$$ vẫn đồng xác suất nên vector số đếm sau khi gộp có phân phối siêu bội đa biến. Giữ riêng nhóm $$i$$ và gộp các nhóm còn lại cho phân phối biên $$Y_i\sim\operatorname{Hypergeom}(N,N_i,n)$$. Nếu cần phân phối đồng thời của nhiều tọa độ, giữ riêng các nhóm tương ứng và gộp các nhóm còn lại.

Đặt $$E=\bigcap_{j\in B}\{Y_j=y_j\}$$. Để đếm mẫu thỏa $$E$$, chọn $$y_j$$ phần tử từ mỗi nhóm $$j\in B$$ rồi chọn $$n_A$$ phần tử bất kỳ từ $$N_A$$ phần tử của các nhóm trong $$A$$. Do đó,

$$
\mathbb P(E)=\frac{\binom{N_A}{n_A}\prod_{j\in B}\binom{N_j}{y_j}}{\binom Nn}.
$$

Nếu còn ấn định $$Y_i=y_i$$ cho từng $$i\in A$$, số cách chọn $$\binom{N_A}{n_A}$$ được thay bằng $$\prod_{i\in A}\binom{N_i}{y_i}$$, với $$\sum_{i\in A}y_i=n_A$$. Chia xác suất đồng thời cho $$\mathbb P(E)$$ làm triệt tiêu các thừa số của nhóm đã quan sát và mẫu số chung $$\binom Nn$$.

$$
\mathbb P\left(\bigcap_{i\in A}\{Y_i=y_i\}\,\middle|\,E\right)
=\frac{\prod_{i\in A}\binom{N_i}{y_i}}{\binom{N_A}{n_A}}.
$$

</details>

### Vector kỳ vọng và ma trận hiệp phương sai {#mean-vector-and-covariance-matrix}

Đặt $$p_i=N_i/N$$ và gọi $$I_{ti}$$ là chỉ thị của biến cố lần rút thứ $$t$$ cho một phần tử thuộc nhóm $$i$$. Khi đó $$Y_i=\sum_{t=1}^n I_{ti}$$. Từ phân phối biên của $$Y_i$$, ta có $$\mathbb E[Y_i]=np_i$$ và, với $$N>1$$, $$\operatorname{Var}(Y_i)=np_i(1-p_i)(N-n)/(N-1)$$. Để tính hiệp phương sai giữa hai nhóm khác nhau $$i,j$$, xét hai trường hợp.

- **Cùng vị trí rút.** Một phần tử không thể thuộc cả hai nhóm, nên $$I_{ti}I_{tj}=0$$. Do đó $$\operatorname{Cov}(I_{ti},I_{tj})=-p_i p_j$$.
- **Khác vị trí rút.** Với $$t\ne s$$, xét cặp phần tử theo thứ tự ở hai vị trí. Xác suất phần tử thứ nhất thuộc nhóm $$i$$ và phần tử thứ hai thuộc nhóm $$j$$ là $$(N_i/N)(N_j/(N-1))$$. Sau khi bỏ một phần tử của nhóm $$i$$, nhóm $$j$$ vẫn có $$N_j$$ phần tử, còn tổng thể có $$N-1$$ phần tử. Trừ tích hai kỳ vọng $$p_ip_j$$ cho $$\operatorname{Cov}(I_{ti},I_{sj})=p_ip_j/(N-1)$$.

Khi khai triển $$\operatorname{Cov}(Y_i,Y_j)$$, có $$n$$ cặp chỉ thị ở cùng vị trí rút và $$n(n-1)$$ cặp ở hai vị trí khác nhau. Cộng hai loại số hạng, ta được

$$
\begin{aligned}
\operatorname{Cov}(Y_i,Y_j)
&=-np_i p_j+n(n-1)\frac{p_i p_j}{N-1}\\
&=-np_i p_j\frac{N-n}{N-1},\qquad i\ne j.
\end{aligned}
$$

Với $$N>1$$ và $$\mathbf p=(p_1,\ldots,p_d)^\top$$, các công thức trên viết dưới dạng vector và ma trận như sau.

$$
\mathbb E[\mathbf Y]=n\mathbf p,\qquad
\operatorname{Cov}(\mathbf Y)=n\frac{N-n}{N-1}
  \left(\operatorname{diag}(\mathbf p)-\mathbf p\mathbf p^\top\right).
$$

Vì $$\sum_i Y_i=n$$, ma trận hiệp phương sai nhân với vector toàn số $$1$$ cho vector $$\mathbf 0$$. Với hai phương sai dương, chia hiệp phương sai cho tích độ lệch chuẩn cho $$\operatorname{Corr}(Y_i,Y_j)=-\sqrt{p_ip_j/((1-p_i)(1-p_j))}$$. Khi lấy mẫu rỗng, khảo sát toàn bộ tổng thể hoặc tổng thể chỉ có một phần tử, các số đếm đều là hằng số. Khi đó ma trận hiệp phương sai bằng ma trận không và hệ số tương quan không xác định.

### Moment giai thừa đồng thời và giới hạn phân phối đa thức {#joint-factorial-moments-and-the-multinomial-limit}

Cho các số nguyên không âm $$r_i$$ với $$r=\sum_i r_i\le n$$. Tích $$\prod_i(Y_i)_{\underline{r_i}}$$ đếm số cách chọn có thứ tự $$r_i$$ vị trí mang nhãn $$i$$ cho từng nhóm. Các vị trí được chọn phải khác nhau vì một vị trí chỉ mang một nhãn. Có $$(n)_{\underline r}$$ cách gán $$r$$ vị trí khác nhau cho các nhóm đã chỉ định. Với mỗi cách gán, xác suất khớp toàn bộ nhãn yêu cầu là $$\prod_i(N_i)_{\underline{r_i}}/(N)_{\underline r}$$. Lấy tổng kỳ vọng của các chỉ thị tương ứng, ta được

$$
\mathbb E\left[\prod_{i=1}^d(Y_i)_{\underline{r_i}}\right]
=\frac{(n)_{\underline r}}{(N)_{\underline r}}\prod_{i=1}^d(N_i)_{\underline{r_i}}.
$$

Khi lấy mẫu có hoàn lại, các nhãn nhóm độc lập và cùng phân phối với xác suất $$p_i=N_i/N$$. Vector số đếm có [phân phối đa thức]({{ '/vi/writing/statistics/multinomial-distribution/' | relative_url }}) với hàm khối xác suất $$\binom{n}{y_1,\ldots,y_d}\prod_i p_i^{y_i}$$. Kỳ vọng của mỗi tọa độ vẫn là $$np_i$$. Ma trận hiệp phương sai của phân phối đa thức là $$n(\operatorname{diag}(\mathbf p)-\mathbf p\mathbf p^\top)$$. Hệ số hiệu chỉnh $$(N-n)/(N-1)$$ nhân với toàn bộ ma trận này khi lấy mẫu không hoàn lại.

Cố định $$n,d$$ và giả sử $$N\to\infty$$ sao cho $$N_i/N\to\pi_i$$ với mỗi $$i$$. Trong hàm khối đồng thời theo mẫu có thứ tự, $$(N_i)_{\underline{y_i}}/N^{y_i}\to\pi_i^{y_i}$$ và $$(N)_{\underline n}/N^n\to1$$. Vì $$\sum_i y_i=n$$, các lũy thừa của $$N$$ ở tử và mẫu triệt tiêu. Xác suất tại mỗi vector số đếm hội tụ về xác suất tương ứng của phân phối đa thức với vector tham số $$(\pi_1,\ldots,\pi_d)^\top$$. Với $$n,d$$ cố định, chỉ có hữu hạn vector số đếm có thể nhận, nên có hội tụ theo phân phối.

## Ước lượng từ mẫu hữu hạn {#estimation-from-a-finite-sample}

Nếu biết $$N$$ và chưa biết $$K$$, dùng tỷ lệ mẫu $$\widehat p=X/n$$ để ước lượng $$p=K/N$$ với $$n>0$$. Phương pháp moment thay $$\mathbb E[X]/n=K/N$$ bằng $$X/n=K/N$$ để thu được ước lượng $$\widehat K=NX/n$$. Giá trị này có thể không nguyên. Từ $$\mathbb E[X]=nK/N$$, cả hai ước lượng đều không chệch. Với $$N>1$$, nhân phương sai của $$X$$ với bình phương các hệ số tương ứng cho

$$
\operatorname{Var}(\widehat p)=\frac{p(1-p)}{n}\frac{N-n}{N-1},
\qquad
\operatorname{Var}(\widehat K)=\frac{K(N-K)}{n}\frac{N-n}{N-1}.
$$

Khi khảo sát toàn bộ tổng thể, cả hai ước lượng đều bằng đúng đại lượng cần ước lượng nên có phương sai bằng $$0$$. Với nhiều nhóm, áp dụng cùng lập luận cho từng $$Y_i/n$$ để thu được ước lượng không chệch của tỷ lệ nhóm $$N_i/N$$.

### Phương pháp bắt–đánh dấu–bắt lại {#capturerecapture}

Giả sử đã đánh dấu rồi thả $$K>0$$ cá thể. Sau đó, lấy mẫu lần hai gồm $$n>0$$ cá thể khác nhau và quan sát được $$x$$ cá thể có dấu. Nếu các cá thể có dấu đã trộn đều với quần thể và mẫu lần hai là mẫu ngẫu nhiên đơn từ quần thể cố định cỡ $$N$$, thì số cá thể có dấu trong mẫu có phân phối $$X\sim\operatorname{Hypergeom}(N,K,n)$$. Với $$x>0$$, giải phương trình moment $$x/n=K/N$$ cho ước lượng $$Kn/x$$. Với $$x=0$$, phương trình không có nghiệm hữu hạn.

Để tìm ước lượng hợp lý cực đại trên các giá trị nguyên, trước hết xác định miền khả dĩ $$N\ge N_{\min}=K+n-x$$, vì mẫu lần hai chứa $$n-x$$ cá thể không có dấu. Hàm hợp lý là $$L(N)=\binom Kx\binom{N-K}{n-x}/\binom Nn$$. Với $$N>N_{\min}$$, lấy tỷ số hai giá trị hợp lý liên tiếp và rút gọn.

$$
\frac{L(N)}{L(N-1)}
=\frac{(N-K)(N-n)}{N(N-K-n+x)}.
$$

Lấy tử số trừ mẫu số của tỷ số trên cho $$Kn-Nx$$. Với $$x>0$$, hàm hợp lý tăng khi $$N<Kn/x$$, bằng giá trị tại $$N-1$$ khi $$N=Kn/x$$, và giảm khi $$N>Kn/x$$, xét trên các bước hợp lệ. Vì $$Kn/x-(K+n-x)=(K-x)(n-x)/x\ge0$$, giá trị $$\lfloor Kn/x\rfloor$$ là một điểm cực đại khả dĩ. Nếu $$Kn/x$$ là số nguyên và $$Kn/x-1\ge N_{\min}$$ thì cả hai giá trị này cùng đạt cực đại. Với $$x=0$$, hàm hợp lý tăng dần tới $$1$$ khi $$N\to\infty$$, nên không có điểm cực đại hữu hạn.

## Ví dụ tính toán {#worked-examples}

### Kiểm tra chất lượng với hai nhóm {#two-categories-in-a-quality-inspection}

Một lô có $$12$$ linh kiện, trong đó $$4$$ linh kiện lỗi và $$8$$ linh kiện hoạt động. Chọn đều $$5$$ linh kiện để kiểm tra mà không hoàn lại. Gọi $$X$$ là số linh kiện lỗi trong mẫu. Miền giá trị của $$X$$ là $$\{0,1,2,3,4\}$$. Xác suất có đúng hai linh kiện lỗi được tính trực tiếp. Xác suất có ít nhất hai linh kiện lỗi được tính bằng cách lấy biến cố đối.

$$
\begin{aligned}
\mathbb P(X=2)
&=\frac{\binom42\binom83}{\binom{12}{5}}=\frac{14}{33},\\
\mathbb P(X\ge2)
&=1-\frac{\binom40\binom85+\binom41\binom84}{\binom{12}{5}}
=\frac{19}{33}.
\end{aligned}
$$

Số linh kiện lỗi có kỳ vọng $$5/3$$ và phương sai $$5(1/3)(2/3)(7/11)=70/99$$. Với cùng cỡ mẫu nếu lấy có hoàn lại, phương sai nhị thức là $$10/9$$.

### Kiểm kê lấy mẫu theo ba nhóm {#three-categories-in-an-inventory-check}

Một kho có $$5$$ linh kiện từ nhà cung cấp A, $$4$$ từ B và $$3$$ từ C. Chọn ngẫu nhiên $$4$$ linh kiện không hoàn lại và ghi lại vector $$(Y_A,Y_B,Y_C)$$. Xác suất có đúng hai linh kiện từ A, một từ B và một từ C là

$$
\mathbb P(Y_A=2,Y_B=1,Y_C=1)
=\frac{\binom52\binom41\binom31}{\binom{12}{4}}
=\frac{8}{33}.
$$

Nếu biết đúng một linh kiện trong mẫu đến từ C, ba linh kiện còn lại tạo thành mẫu cỡ ba từ chín linh kiện của A và B. Áp dụng phân phối có điều kiện,

$$
\mathbb P(Y_A=2\mid Y_C=1)=\frac{\binom52\binom41}{\binom93}=\frac{10}{21}.
$$

Để tính xác suất có ít nhất ba linh kiện đến từ A và B **tính gộp**, xem A và B là một nhóm gồm chín linh kiện. Khi đó $$Y_A+Y_B\sim\operatorname{Hypergeom}(12,9,4)$$ và $$\mathbb P(Y_A+Y_B\ge3)=(\binom93\binom31+\binom94\binom30)/\binom{12}{4}=42/55$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
