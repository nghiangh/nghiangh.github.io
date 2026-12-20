---
title: "Phân phối đa thức"
slug: multinomial-distribution
topics: [statistics]
order: 27
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Sau khi kiểm tra, mỗi sản phẩm được xếp vào một trong ba nhóm đạt yêu cầu, cần sửa hoặc bị loại. Giả sử kết quả kiểm tra của các sản phẩm độc lập và xác suất rơi vào từng nhóm giống nhau cho mọi sản phẩm. [Phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}) cho xác suất của số sản phẩm trong một nhóm. Phân phối đa thức cho xác suất đồng thời của cả ba số đếm, với tổng bằng kích thước lô.

## Phép thử phân loại và vectơ số đếm {#categorical-trials-and-count-vectors}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đa thức)</p>

Cho số nguyên $$k\ge2$$ và vectơ xác suất $$\boldsymbol p=(p_1,\ldots,p_k)^\mathsf T$$ với $$p_i\ge0$$ và $$\sum_{i=1}^k p_i=1$$. Phép thử phân loại cho đúng một kết quả $$X\in\{1,\ldots,k\}$$, với $$\mathbb P(X=i)=p_i$$. Với số nguyên $$n\ge0$$, lấy $$X_1,\ldots,X_n$$ là các biến ngẫu nhiên độc lập có cùng phân phối với $$X$$. Gọi $$Y_i$$ là số phép thử cho kết quả thuộc nhóm $$i$$.

$$
Y_i=\sum_{s=1}^n\mathbf 1_{\{X_s=i\}},\qquad
\boldsymbol Y=(Y_1,\ldots,Y_k)^\mathsf T.
$$

Vectơ $$\boldsymbol Y$$ có **phân phối đa thức** với tham số $$n$$ và $$\boldsymbol p$$, ký hiệu $$\boldsymbol Y\sim\operatorname{Mult}(n,\boldsymbol p)$$. Mỗi phép thử làm tăng đúng một số đếm thêm một đơn vị, nên $$\sum_{i=1}^kY_i=n$$.

</div>

Khi $$n=0$$, $$\boldsymbol Y=\boldsymbol 0$$. Nếu $$p_i=0$$ thì $$Y_i=0$$ a.s. Khi $$k=2$$, ta có $$\boldsymbol Y=(Y_1,n-Y_1)^\mathsf T$$ với $$Y_1\sim\operatorname{Bin}(n,p_1)$$. Bài [Phân phối nhị thức âm]({{ '/vi/writing/statistics/negative-binomial-distribution/' | relative_url }}) xét mô hình dừng khi đạt một số lần thành công định trước.

## Hàm khối xác suất đồng thời {#joint-probability-mass-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm khối xác suất của phân phối đa thức)</p>

Với vectơ số đếm $$\boldsymbol y=(y_1,\ldots,y_k)^\mathsf T$$ gồm các số nguyên không âm thỏa $$\sum_{i=1}^k y_i=n$$, ta có

$$
\mathbb P(\boldsymbol Y=\boldsymbol y)
=\binom{n}{y_1,\ldots,y_k}\prod_{i=1}^k p_i^{y_i},
\qquad
\binom{n}{y_1,\ldots,y_k}=\frac{n!}{\prod_{i=1}^k y_i!}.
$$

Quy ước $$0^0=1$$ khi $$p_i=0$$ và $$y_i=0$$. Nếu $$p_i=0$$ nhưng $$y_i>0$$ thì xác suất bằng $$0$$. Hàm khối xác suất cũng bằng $$0$$ ngoài tập các vectơ số đếm có tổng bằng $$n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định một vectơ số đếm hợp lệ $$\boldsymbol y$$. Để tạo một dãy kết quả có các số đếm này, trước hết chọn $$y_1$$ trong $$n$$ vị trí cho nhóm $$1$$. Sau đó chọn $$y_2$$ trong $$n-y_1$$ vị trí còn lại cho nhóm $$2$$. Tiếp tục như vậy, ở bước $$i$$ ta chọn $$y_i$$ vị trí từ $$n-\sum_{j<i}y_j$$ vị trí chưa được gán. Số dãy kết quả là

$$
\prod_{i=1}^k\binom{n-\sum_{j<i}y_j}{y_i}
=\prod_{i=1}^k
\frac{(n-\sum_{j<i}y_j)!}{y_i!(n-\sum_{j\le i}y_j)!}
=\frac{n!}{\prod_{i=1}^k y_i!}.
$$

Các giai thừa của số vị trí còn lại triệt tiêu giữa hai thừa số liên tiếp. Ở thừa số cuối, mẫu số còn $$0!=1$$ do tất cả vị trí đã được gán. Theo tính độc lập, mỗi dãy có xác suất $$\prod_{i=1}^k p_i^{y_i}$$. Các dãy khác nhau cho các biến cố đôi một rời nhau. Hợp của chúng là $$\{\boldsymbol Y=\boldsymbol y\}$$, nên xác suất cần tính bằng số dãy nhân với xác suất của mỗi dãy.

Khi khai triển $$(z_1+\cdots+z_k)^n$$, hệ số của $$\prod_{i=1}^k z_i^{y_i}$$ là số cách chọn $$y_i$$ lần số hạng $$z_i$$ từ $$n$$ thừa số. Thay $$z_i=p_i$$ vào khai triển, ta thấy tổng các xác suất bằng $$(p_1+\cdots+p_k)^n=1$$.

</details>

**Ví dụ.** Giả sử một sản phẩm đạt yêu cầu, cần sửa hoặc bị loại với xác suất lần lượt là $$1/2$$, $$1/3$$ và $$1/6$$. Trong một lô gồm bốn sản phẩm được kiểm tra độc lập, xác suất có đúng hai sản phẩm đạt, một sản phẩm cần sửa và một sản phẩm bị loại là

$$
\frac{4!}{2!\,1!\,1!}\left(\frac12\right)^2
\left(\frac13\right)\left(\frac16\right)=\frac16.
$$

## Phân phối biên và phép gộp nhóm {#marginal-distributions-and-grouping-categories}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của vectơ số đếm sau khi gộp nhóm)</p>

Cho $$A_1,\ldots,A_m$$ là một phân hoạch của $$\{1,\ldots,k\}$$ thành $$m\ge2$$ tập khác rỗng. Gọi $$Z_j=\sum_{i\in A_j}Y_i$$ là số kết quả thuộc nhóm gộp $$A_j$$ và $$q_j=\sum_{i\in A_j}p_i$$ là xác suất của nhóm đó trong một phép thử. Khi đó,

$$
(Z_1,\ldots,Z_m)^\mathsf T\sim\operatorname{Mult}\bigl(n,(q_1,\ldots,q_m)^\mathsf T\bigr).
$$

Cụ thể, với mọi tập con $$A\subseteq\{1,\ldots,k\}$$,

$$
\sum_{i\in A}Y_i\sim\operatorname{Bin}\left(n,\sum_{i\in A}p_i\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi phép thử $$s$$, đặt $$J_s=j$$ khi $$X_s\in A_j$$. Các biến cố $$\{X_s=i\}$$ với $$i\in A_j$$ đôi một rời nhau, nên $$\mathbb P(J_s=j)=\sum_{i\in A_j}p_i=q_j$$. Với một dãy nhãn bất kỳ $$j_1,\ldots,j_n$$, dùng tính độc lập của các phép thử ban đầu, ta được

$$
\mathbb P(J_1=j_1,\ldots,J_n=j_n)
=\mathbb P\left(\bigcap_{s=1}^n\{X_s\in A_{j_s}\}\right)
=\prod_{s=1}^n q_{j_s}.
$$

Vậy $$J_1,\ldots,J_n$$ là các kết quả phân loại độc lập với cùng vectơ xác suất $$(q_1,\ldots,q_m)^\mathsf T$$. Số lần nhãn $$j$$ xuất hiện là $$Z_j$$, nên vectơ sau khi gộp có phân phối đa thức theo định nghĩa.

Khi $$A$$ khác rỗng và khác toàn bộ tập nhãn, gộp các nhãn thành hai nhóm $$A$$ và $$A^c$$. Số lần rơi vào $$A$$ có phân phối nhị thức với xác suất thành công $$\sum_{i\in A}p_i$$. Với $$A=\varnothing$$ hoặc $$A=\{1,\ldots,k\}$$, số đếm lần lượt là hằng số $$0$$ hoặc $$n$$, tương ứng với hai trường hợp biên của phân phối nhị thức.

</details>

Lấy $$A=\{i\}$$, ta được phân phối biên $$Y_i\sim\operatorname{Bin}(n,p_i)$$. Để tính phân phối đồng thời của một số tọa độ, giữ riêng từng nhãn tương ứng và gộp các nhãn còn lại thành một nhóm. Khi biết các số đếm đã chọn, số đếm của nhóm còn lại bằng $$n$$ trừ tổng các số đếm đó.

## Phân phối có điều kiện theo các số đếm đã biết {#conditional-distribution-given-some-counts}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối đa thức có điều kiện)</p>

Gọi $$A,B$$ là một phân hoạch của tập nhãn $$\{1,\ldots,k\}$$ thành hai tập khác rỗng. Giả sử biến cố $$E=\bigcap_{i\in B}\{Y_i=b_i\}$$ có xác suất dương. Đặt $$r=n-\sum_{i\in B}b_i$$ là số kết quả còn lại và $$p_A=\sum_{i\in A}p_i$$ là tổng xác suất của các nhãn trong $$A$$. Nếu $$p_A>0$$ và $$A$$ có ít nhất hai nhãn, thì với điều kiện $$E$$, vectơ $$(Y_i)_{i\in A}$$ có phân phối đa thức với $$r$$ phép thử và các xác suất $$(p_i/p_A)_{i\in A}$$. Cụ thể, với các số nguyên không âm $$y_i$$ thỏa $$\sum_{i\in A}y_i=r$$,

$$
\mathbb P\left(\bigcap_{i\in A}\{Y_i=y_i\}\,\middle|\,E\right)
=\frac{r!}{\prod_{i\in A}y_i!}\prod_{i\in A}\left(\frac{p_i}{p_A}\right)^{y_i}.
$$

Hàm khối xác suất có điều kiện bằng $$0$$ nếu tổng các số đếm còn lại khác $$r$$. Nếu $$A$$ chỉ có một nhãn thì số đếm của nhãn đó bằng $$r$$ trên $$E$$. Nếu $$p_A=0$$ thì mọi số đếm trong $$A$$ đều bằng $$0$$ a.s. Vì $$\mathbb P(E)>0$$, trường hợp này buộc $$r=0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên biến cố $$E$$, các số đếm trong $$A$$ phải có tổng bằng $$r$$ vì tổng tất cả số đếm là $$n$$. Gộp các nhãn trong $$A$$ thành một nhóm và giữ riêng từng nhãn trong $$B$$. Khi đó $$E$$ tương ứng với vectơ số đếm gồm $$r$$ cho nhóm gộp $$A$$ và $$b_i$$ cho từng $$i\in B$$. Áp dụng hàm khối xác suất đa thức cho vectơ đã gộp, ta được

$$
\mathbb P(E)=\frac{n!}{r!\prod_{i\in B}b_i!}\,p_A^r\prod_{i\in B}p_i^{b_i}.
$$

Với một bộ số đếm hợp lệ $$(y_i)_{i\in A}$$, xác suất đồng thời của bộ này và biến cố $$E$$ được tính theo hàm khối của vectơ ban đầu.

$$
\mathbb P\left(E\cap\bigcap_{i\in A}\{Y_i=y_i\}\right)
=\frac{n!}{\prod_{i\in A}y_i!\prod_{i\in B}b_i!}
\prod_{i\in A}p_i^{y_i}\prod_{i\in B}p_i^{b_i}.
$$

Chia xác suất đồng thời cho $$\mathbb P(E)$$. Thừa số $$n!$$ và các thừa số ứng với nhãn trong $$B$$ triệt tiêu. Với $$p_A>0$$, tỷ số còn lại là

$$
\frac{r!}{\prod_{i\in A}y_i!}\,
\frac{\prod_{i\in A}p_i^{y_i}}{p_A^r}
=\frac{r!}{\prod_{i\in A}y_i!}\prod_{i\in A}\left(\frac{p_i}{p_A}\right)^{y_i}.
$$

Đẳng thức cuối dùng $$r=\sum_{i\in A}y_i$$. Khi $$p_A=0$$, mọi nhãn trong $$A$$ có xác suất bằng $$0$$, nên các số đếm tương ứng đều bằng $$0$$ a.s. và $$r=0$$ trên $$E$$.

</details>

**Ví dụ.** Trong lô bốn sản phẩm ở trên, giả sử biết đúng một sản phẩm bị loại. Ba sản phẩm còn lại được phân vào hai nhóm đạt yêu cầu và cần sửa. Tổng xác suất của hai nhóm là $$1/2+1/3=5/6$$, nên các xác suất sau khi chuẩn hóa lần lượt là $$(1/2)/(5/6)=3/5$$ và $$(1/3)/(5/6)=2/5$$. Số sản phẩm đạt yêu cầu có phân phối có điều kiện $$\operatorname{Bin}(3,3/5)$$. Vì vậy, xác suất có đúng hai sản phẩm đạt là $$\binom32(3/5)^2(2/5)=54/125$$.

## Kỳ vọng, phương sai và hiệp phương sai {#mean-variance-and-covariance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng và ma trận hiệp phương sai)</p>

Nếu $$\boldsymbol Y\sim\operatorname{Mult}(n,\boldsymbol p)$$ thì

$$
\begin{aligned}
\mathbb E[Y_i]&=np_i,\\
\operatorname{Var}(Y_i)&=np_i(1-p_i),\\
\operatorname{Cov}(Y_i,Y_j)&=-np_ip_j \qquad(i\ne j).
\end{aligned}
$$

Dưới dạng vectơ và ma trận, các công thức trên trở thành

$$
\mathbb E[\boldsymbol Y]=n\boldsymbol p,\qquad
\operatorname{Cov}(\boldsymbol Y)
=n\left(\operatorname{diag}(\boldsymbol p)-\boldsymbol p\boldsymbol p^\mathsf T\right).
$$

Với $$i\ne j$$ và cả hai phương sai dương, hệ số tương quan là

$$
\operatorname{Corr}(Y_i,Y_j)
=-\sqrt{\frac{p_ip_j}{(1-p_i)(1-p_j)}}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$I_{si}=\mathbf 1_{\{X_s=i\}}$$, nên $$Y_i=\sum_{s=1}^n I_{si}$$. Mỗi $$I_{si}$$ là biến Bernoulli với kỳ vọng $$p_i$$ và phương sai $$p_i(1-p_i)$$. Với $$i$$ cố định, các biến chỉ thị ứng với những phép thử khác nhau độc lập. Cộng các kỳ vọng cho $$\mathbb E[Y_i]=np_i$$. Cộng các phương sai cho $$\operatorname{Var}(Y_i)=np_i(1-p_i)$$.

Với $$i\ne j$$, khai triển hiệp phương sai của hai tổng theo tính song tuyến tính.

$$
\operatorname{Cov}(Y_i,Y_j)
=\sum_{s=1}^n\sum_{t=1}^n\operatorname{Cov}(I_{si},I_{tj}).
$$

Nếu $$s\ne t$$, hai chỉ thị thuộc hai phép thử độc lập nên hiệp phương sai bằng $$0$$. Nếu $$s=t$$, một phép thử chỉ nhận một nhãn. Vì vậy, $$I_{si}I_{sj}=0$$ với $$i\ne j$$ và

$$
\operatorname{Cov}(I_{si},I_{sj})
=\mathbb E[I_{si}I_{sj}]-\mathbb E[I_{si}]\mathbb E[I_{sj}]
=-p_ip_j.
$$

Chỉ còn $$n$$ số hạng ứng với $$s=t$$, mỗi số hạng bằng $$-p_ip_j$$. Tổng của chúng là $$-np_ip_j$$. Đặt các phương sai lên đường chéo và các hiệp phương sai vào các vị trí ngoài đường chéo, ta được ma trận hiệp phương sai. Khi cả hai phương sai dương, chia hiệp phương sai cho tích hai độ lệch chuẩn để được hệ số tương quan.

</details>

Do tổng số đếm luôn bằng $$n$$, ma trận hiệp phương sai suy biến. Cụ thể, với $$\mathbf 1=(1,\ldots,1)^\mathsf T$$, ta có $$\operatorname{diag}(\boldsymbol p)\mathbf 1=\boldsymbol p$$ và $$\boldsymbol p^\mathsf T\mathbf 1=1$$. Suy ra $$\operatorname{Cov}(\boldsymbol Y)\mathbf 1=\boldsymbol 0$$, nên ma trận có một vectơ khác không trong hạt nhân. Khi có đúng hai nhóm đều có xác suất dương và $$n>0$$, đẳng thức $$Y_2=n-Y_1$$ cho hệ số tương quan bằng $$-1$$.

## Hàm sinh đồng thời và moment giai thừa {#joint-generating-functions-and-factorial-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh xác suất, hàm sinh moment và hàm đặc trưng đồng thời)</p>

Với $$\boldsymbol z\in\mathbb C^k$$ và $$\boldsymbol t\in\mathbb R^k$$,

$$
\begin{aligned}
G_{\boldsymbol Y}(\boldsymbol z)
&=\mathbb E\left[\prod_{i=1}^k z_i^{Y_i}\right]
=\left(\sum_{i=1}^k p_i z_i\right)^n,\\
M_{\boldsymbol Y}(\boldsymbol t)
&=\mathbb E[e^{\boldsymbol t^\mathsf T\boldsymbol Y}]
=\left(\sum_{i=1}^k p_i e^{t_i}\right)^n,\\
\varphi_{\boldsymbol Y}(\boldsymbol t)
&=\mathbb E[e^{\mathrm i\boldsymbol t^\mathsf T\boldsymbol Y}]
=\left(\sum_{i=1}^k p_i e^{\mathrm i t_i}\right)^n.
\end{aligned}
$$

Quy ước các lũy thừa bậc $$0$$ trong hàm sinh xác suất đều bằng $$1$$, kể cả tại $$z_i=0$$. Khi $$n=0$$, cả ba hàm đều bằng $$1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong phép thử thứ $$s$$, đúng một chỉ thị $$I_{si}$$ bằng $$1$$, tại $$i=X_s$$. Vì vậy $$\prod_{i=1}^k z_i^{I_{si}}=z_{X_s}$$. Nhân theo tất cả các phép thử rồi gộp các lũy thừa có cùng cơ số, ta được

$$
\prod_{i=1}^k z_i^{Y_i}=\prod_{s=1}^n z_{X_s}.
$$

Với $$\boldsymbol z$$ cố định, tích ở vế phải chỉ nhận hữu hạn giá trị nên có kỳ vọng. Do các biến $$X_s$$ độc lập, các biến $$z_{X_s}$$ cũng độc lập, mỗi biến có kỳ vọng $$\sum_{i=1}^k p_i z_i$$. Kỳ vọng của tích bằng tích các kỳ vọng, cho $$G_{\boldsymbol Y}(\boldsymbol z)=(\sum_{i=1}^k p_i z_i)^n$$.

Thế $$z_i=e^{t_i}$$ cho hàm sinh moment vì $$\prod_i(e^{t_i})^{Y_i}=e^{\boldsymbol t^\mathsf T\boldsymbol Y}$$. Thế $$z_i=e^{\mathrm i t_i}$$ cho hàm đặc trưng. Khi $$n=0$$, tích theo các phép thử là tích rỗng, bằng $$1$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Hệ quả</span> (Moment giai thừa hỗn hợp)</p>

Cho các số nguyên không âm $$a_1,\ldots,a_k$$ và đặt $$a=\sum_{i=1}^k a_i$$. Viết $$(x)_b=x(x-1)\cdots(x-b+1)$$ cho giai thừa giảm bậc $$b$$ và quy ước $$(x)_0=1$$. Khi đó,

$$
\mathbb E\left[\prod_{i=1}^k(Y_i)_{a_i}\right]
=(n)_a\prod_{i=1}^k p_i^{a_i}.
$$

Nếu $$a>n$$ thì $$\mathbb E[\prod_{i=1}^k(Y_i)_{a_i}]=0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy đạo hàm riêng của $$G_{\boldsymbol Y}$$ theo mỗi biến $$z_i$$ đúng $$a_i$$ lần. Hàm sinh là một tổng hữu hạn nên có thể lấy đạo hàm từng số hạng. Đạo hàm bậc $$a_i$$ của $$z_i^{Y_i}$$ tại $$z_i=1$$ bằng $$(Y_i)_{a_i}$$, kể cả khi $$Y_i<a_i$$ vì khi đó đạo hàm bằng $$0$$. Do đó,

$$
\left.
\frac{\partial^a G_{\boldsymbol Y}}
{\partial z_1^{a_1}\cdots\partial z_k^{a_k}}
\right\rvert_{\boldsymbol z=\mathbf 1}
=\mathbb E\left[\prod_{i=1}^k(Y_i)_{a_i}\right].
$$

Mặt khác, với $$a\le n$$, lấy đạo hàm riêng hỗn hợp của $$(\sum_i p_i z_i)^n$$ làm số mũ giảm từ $$n$$ xuống $$n-a$$, đồng thời sinh thừa số $$(n)_a=n(n-1)\cdots(n-a+1)$$. Mỗi lần lấy đạo hàm theo $$z_i$$ cho thêm một thừa số $$p_i$$. Vì thế,

$$
\frac{\partial^a G_{\boldsymbol Y}}{\partial z_1^{a_1}\cdots\partial z_k^{a_k}}
=(n)_a\left(\prod_{i=1}^k p_i^{a_i}\right)
\left(\sum_{i=1}^k p_i z_i\right)^{n-a}.
$$

Tại $$\boldsymbol z=\mathbf 1$$, lũy thừa cuối bằng $$1$$ vì $$\sum_{i=1}^k p_i=1$$. Khi $$a>n$$, đạo hàm bằng $$0$$ vì đa thức có bậc toàn phần $$n$$. Điều này phù hợp với $$(n)_a=0$$.

</details>

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
