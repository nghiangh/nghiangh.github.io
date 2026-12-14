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

Một hệ thống kiểm tra chất lượng xếp mỗi sản phẩm vào một trong ba nhóm đạt yêu cầu, cần sửa lại hoặc bị loại. Nếu các sản phẩm độc lập và có cùng xác suất theo từng nhóm, phân phối đa thức mô tả phân phối đồng thời của ba số đếm trong lô. [Phân phối nhị thức]{{ '/vi/writing/statistics/binomial-distribution/' | relative_url }} mô tả riêng số đếm của một nhóm. Phân phối đa thức cho biết các số đếm biến thiên cùng nhau ra sao trong khi tổng của chúng cố định.

## Phép thử phân loại và vectơ số đếm {#categorical-trials-and-count-vectors}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đa thức)</p>

Cho $$k\ge2$$ và vectơ xác suất $$\boldsymbol p=(p_1,\ldots,p_k)^\mathsf T$$ thỏa mãn $$p_i\ge0$$ và $$\sum_{i=1}^k p_i=1$$. Kết quả $$X$$ của một phép thử phân loại nhận đúng một giá trị trong $$\{1,\ldots,k\}$$, với $$\mathbb P(X=i)=p_i$$. Với $$n\ge0$$, lấy $$X_1,\ldots,X_n$$ là các bản sao độc lập và cùng phân phối của $$X$$ rồi đặt

$$
Y_i=\sum_{s=1}^n\mathbf 1_{\{X_s=i\}},\qquad
\boldsymbol Y=(Y_1,\ldots,Y_k)^\mathsf T.
$$

Khi đó, $$\boldsymbol Y$$ có **phân phối đa thức** với các tham số $$n$$ và $$\boldsymbol p$$, ký hiệu $$\boldsymbol Y\sim\operatorname{Mult}(n,\boldsymbol p)$$. Các số đếm thỏa mãn $$\sum_{i=1}^k Y_i=n$$ vì mỗi phép thử đóng góp đúng một đơn vị vào đúng một tọa độ.

</div>

Khi $$n=0$$ vectơ số đếm là không. Nếu $$p_i=0$$, thì $$Y_i=0$$ hầu chắc chắn, vì không có một thử nghiệm nào có thể thuộc về hạng $$i$$ với xác suất dương. Khi $$k=2$$, vectơ là $$(Y_1,n-Y_1)^\mathsf T$$ với $$Y_1\sim\operatorname{Bin}(n,p_1)$$. Để so sánh, [phân phối nhị thức âm]({{ '/vi/writing/statistics/negative-binomial-distribution/' | relative_url }}) xác định mục tiêu thành công và sử dụng một số thử nghiệm ngẫu nhiên.

## Hàm khối xác suất đồng thời {#joint-probability-mass-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm khối xác suất của phân phối đa thức)</p>

Đối với số nguyên không âm $$y_1,\ldots,y_k$$ với $$\sum_{i=1}^k y_i=n$$,

$$
\mathbb P(\boldsymbol Y=\boldsymbol y)
=\binom{n}{y_1,\ldots,y_k}\prod_{i=1}^k p_i^{y_i},
\qquad
\binom{n}{y_1,\ldots,y_k}=\frac{n!}{\prod_{i=1}^k y_i!}.
$$

Sử dụng $$0^0=1$$ khi một danh mục xác suất không có tính toán không. Mỗi vectơ bên ngoài tập hợp được chỉ định đều có khối lượng 0

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xác định một vectơ số đếm hợp lệ $$\boldsymbol y$$. Để xây dựng một chuỗi được sắp xếp với số này, chọn $$y_1$$ trong số $$n$$ vị trí cho hạng nhất. Trong số $$n-y_1$$ vị trí còn lại, chọn $$y_2$$ cho hạng hai và tiếp tục cho đến khi tất cả các vị trí được gán. Số lựa chọn là

$$
\prod_{i=1}^k\binom{n-\sum_{j<i}y_j}{y_i}
=\prod_{i=1}^k
\frac{(n-\sum_{j<i}y_j)!}{y_i!(n-\sum_{j\le i}y_j)!}
=\frac{n!}{\prod_{i=1}^k y_i!}.
$$

Các yếu tố số lượng các vị trí không được sử dụng bị hủy bỏ giữa các yếu tố liên tiếp, với $$0!=1$$ ở cuối. Mỗi chuỗi được sắp xếp có xác suất $$\prod_i p_i^{y_i}$$ theo độc lập. Các chuỗi khác nhau xác định các biến cố rời nhau, và sự hợp nhất của chúng là $$\{\boldsymbol Y=\boldsymbol y\}$$. Thêm các xác suất của chúng cho ra công thức.

Số lượng tương tự là hệ số $$\prod_i z_i^{y_i}$$ trong $$(z_1+\cdots+z_k)^n$$. Đặt $$z_i=p_i$$ trong mở rộng này cho thấy khối lượng tổng cộng là $$(p_1+\cdots+p_k)^n=1$$.

</details>

**Ví dụ.** Giả sử chấp nhận, tái chế và từ chối có xác suất lần lượt là $$1/2$$, $$1/3$$ và $$1/6$$. Tỷ lệ xác suất bốn mục cho hai chấp nhận, một tái chế và một từ chối là

$$
\frac{4!}{2!\,1!\,1!}\left(\frac12\right)^2
\left(\frac13\right)\left(\frac16\right)=\frac16.
$$

## Phân phối biên và phép gộp nhóm {#marginal-distributions-and-grouping-categories}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Gộp các số đếm đa thức)</p>

Cho $$A_1,\ldots,A_m$$ là một phân vùng của $$\{1,\ldots,k\}$$ vào $$m\ge2$$ nhóm khác rỗng. Định nghĩa $$Z_j=\sum_{i\in A_j}Y_i$$ và $$q_j=\sum_{i\in A_j}p_i$$. Vậy thì

$$
(Z_1,\ldots,Z_m)^\mathsf T\sim\operatorname{Mult}\bigl(n,(q_1,\ldots,q_m)^\mathsf T\bigr).
$$

Đặc biệt, đối với bất kỳ tập con $$A\subseteq\{1,\ldots,k\}$$ nào,

$$
\sum_{i\in A}Y_i\sim\operatorname{Bin}\left(n,\sum_{i\in A}p_i\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi thử nghiệm $$s$$, hãy xác định nhãn nhóm $$J_s$$ bằng $$J_s=j$$ chính xác khi $$X_s\in A_j$$. Các loại trong $$A_j$$ là kết quả không liên quan, do đó $$\mathbb P(J_s=j)=\sum_{i\in A_j}p_i=q_j$$. Đối với bất kỳ nhãn $$j_1,\ldots,j_n$$, độc lập của các thử nghiệm ban đầu cho

$$
\mathbb P(J_1=j_1,\ldots,J_n=j_n)
=\mathbb P\left(\bigcap_{s=1}^n\{X_s\in A_{j_s}\}\right)
=\prod_{s=1}^n q_{j_s}.
$$

Do đó, các nhãn nhóm là thử nghiệm phân loại IID. Số lượng của chúng cho nhãn $$j$$ chính xác là $$Z_j$$, vì vậy vectơ nhóm có luật được tuyên bố. Đối với một tập con khác rỗng $$A$$, nhóm thành $$A$$ và bổ sung của nó cung cấp câu lệnh nhị phân. Đối với tập con trống và bộ đầy đủ, số tiền là không đổi tại 0 và $$n$$, tương ứng, phù hợp với các điểm cuối nhị phân.

</details>

Đặc biệt là $$Y_i\sim\operatorname{Bin}(n,p_i)$$. Để có được một biên chung cho một số con số được chọn, giữ các loại của chúng như là đơn vị và kết hợp tất cả các loại còn lại vào một nhóm. Số lượng nhóm còn lại được xác định khi số lượng được chọn được đưa ra.

## Phân phối có điều kiện khi biết một số số đếm {#conditional-distribution-given-some-counts}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối đa thức có điều kiện)</p>

Để $$A,B$$ chia $$\{1,\ldots,k\}$$ thành hai bộ khác rỗng. Giả sử sự kiện $$E=\bigcap_{i\in B}\{Y_i=b_i\}$$ có xác suất dương. Đặt $$r=n-\sum_{i\in B}b_i$$ và $$p_A=\sum_{i\in A}p_i$$. Nếu $$p_A>0$$, sau đó được cho là $$E$$, các con số được lập chỉ số bởi $$A$$ có một luật đa số với $$r$$ thử nghiệm và xác suất hạng mục $$(p_i/p_A)_{i\in A}$$. Đặc biệt, đối với số nguyên không âm $$y_i$$ với $$\sum_{i\in A}y_i=r$$,

$$
\mathbb P\left(\bigcap_{i\in A}\{Y_i=y_i\}\,\middle|\,E\right)
=\frac{r!}{\prod_{i\in A}y_i!}\prod_{i\in A}\left(\frac{p_i}{p_A}\right)^{y_i}.
$$

Nếu $$A$$ có một loại, số lượng của nó được xác định là $$r$$. Nếu $$p_A=0$$, xác suất dương của $$E$$ lực $$r=0$$ và tất cả các con số trong $$A$$ là không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong $$E$$, tổng số cố định là $$n$$ buộc các con số còn lại để tổng cộng đến $$r$$. Tập hợp tất cả các loại trong $$A$$ vào một loại và giữ những loại trong $$B$$ riêng biệt. Thi suất $$E$$ là khối lượng của vectơ nhóm tại đếm $$r$$ cho $$A$$ và đếm $$b_i$$ cho $$i\in B$$. Điều này cho

$$
\mathbb P(E)=\frac{n!}{r!\prod_{i\in B}b_i!}\,p_A^r\prod_{i\in B}p_i^{b_i}.
$$

Đối với một vectơ hợp lệ của số còn lại, khối lượng chung của số đó cùng với $$E$$ là

$$
\frac{n!}{\prod_{i\in A}y_i!\prod_{i\in B}b_i!}
\prod_{i\in A}p_i^{y_i}\prod_{i\in B}p_i^{b_i}.
$$

Chia khối lượng khớp bằng $$\mathbb P(E)$$. Các điều khoản liên quan đến các loại được quan sát bị hủy bỏ. Kể từ $$\sum_{i\in A}y_i=r$$, nhân tố $$p_A^{-r}$$ kết hợp với $$\prod_{i\in A}p_i^{y_i}$$ để tạo ra $$\prod_{i\in A}(p_i/p_A)^{y_i}$$. Điều này tạo ra PMF điều kiện và cho phép khối lượng không cho các cấu hình với số tiền không chính xác. Nếu $$p_A=0$$, mỗi con số trong $$A$$ là không hầu chắc chắn, do đó chỉ có $$r=0$$ có thể xảy ra trên một sự kiện xác suất dương.

</details>

Trong ví dụ kiểm tra, được đưa ra chính xác một từ chối trong bốn mục, ba số còn lại được phân bổ giữa chấp nhận và tái chế với xác suất $$(1/2)/(5/6)=3/5$$ và $$(1/3)/(5/6)=2/5$$. Khả năng điều kiện của chính xác hai chấp nhận là $$\binom32(3/5)^2(2/5)=54/125$$.

## Kỳ vọng, phương sai và hiệp phương sai {#mean-variance-and-covariance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen bậc nhất và bậc hai)</p>

Đối với $$\boldsymbol Y\sim\operatorname{Mult}(n,\boldsymbol p)$$,

$$
\begin{aligned}
\mathbb E[Y_i]&=np_i,\\
\operatorname{Var}(Y_i)&=np_i(1-p_i),\\
\operatorname{Cov}(Y_i,Y_j)&=-np_ip_j \qquad(i\ne j).
\end{aligned}
$$

Tương đương,

$$
\mathbb E[\boldsymbol Y]=n\boldsymbol p,\qquad
\operatorname{Cov}(\boldsymbol Y)
=n\left(\operatorname{diag}(\boldsymbol p)-\boldsymbol p\boldsymbol p^\mathsf T\right).
$$

Đối với $$i\ne j$$ với cả hai biến động tích cực, tương quan là

$$
\operatorname{Corr}(Y_i,Y_j)
=-\sqrt{\frac{p_ip_j}{(1-p_i)(1-p_j)}}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy viết $$I_{si}=\mathbf 1_{\{X_s=i\}}$$, nghĩa là $$Y_i=\sum_{s=1}^n I_{si}$$. Mỗi chỉ số có trung bình $$p_i$$ và biến thể $$p_i(1-p_i)$$. Đối với cố định $$i$$, các chỉ số từ các thử nghiệm khác nhau là độc lập. Do đó, tính tuyến tính của kỳ vọng và tính phụ gia của sự khác biệt cho hai công thức đầu tiên.

Đối với $$i\ne j$$, tính hai tuyến tính của sự đồng biến cung cấp

$$
\operatorname{Cov}(Y_i,Y_j)
=\sum_{s=1}^n\sum_{t=1}^n\operatorname{Cov}(I_{si},I_{tj}).
$$

Nếu $$s\ne t$$, các chỉ số phụ thuộc vào các thử nghiệm độc lập, do đó sự tương thích của chúng là không. Nếu $$s=t$$, một thử nghiệm không thể hạ cánh trong cả hai loại, do đó $$I_{si}I_{sj}=0$$ và

$$
\operatorname{Cov}(I_{si},I_{sj})
=\mathbb E[I_{si}I_{sj}]-\mathbb E[I_{si}]\mathbb E[I_{sj}]
=-p_ip_j.
$$

Có $$n$$ cặp chỉ số thử nghiệm như vậy, cho ra $$-np_ip_j$$. Lập lại các mục đường vạch và không đường vạch đưa ra công thức matrix. Chia tính biến đổi bằng sản phẩm của các lệch chuẩn tạo ra mối tương quan khi cả hai sự biến đổi là tích cực.

</details>

Các matrix tính hợp lệ là đơn lẻ bởi vì tổng số lượng được cố định. Thực tế, với $$\mathbf 1=(1,\ldots,1)^\mathsf T$$, ta có $$\operatorname{diag}(\boldsymbol p)\mathbf 1=\boldsymbol p$$ và $$\boldsymbol p^\mathsf T\mathbf 1=1$$, vì vậy $$\operatorname{Cov}(\boldsymbol Y)\mathbf 1=\boldsymbol 0$$. Đối với hai loại xác suất dương và $$n>0$$, $$Y_2=n-Y_1$$ cho mối tương quan $$-1$$.

## Hàm sinh đồng thời và mômen giai thừa {#joint-generating-functions-and-factorial-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh xác suất, hàm sinh mômen và hàm đặc trưng đồng thời)</p>

Đối với $$\boldsymbol z\in\mathbb C^k$$ và $$\boldsymbol t\in\mathbb R^k$$,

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

Khi $$n=0$$ tất cả ba biến đổi đều giống nhau, và không lực trong PGF là một.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một thử nghiệm $$X_s$$, sản phẩm $$\prod_{i=1}^k z_i^{I_{si}}$$ là $$z_{X_s}$$ bởi vì chính xác một chỉ số là một. Lặp qua các thử nghiệm $$n$$ và so sánh các nhân tố cho

$$
\prod_{i=1}^k z_i^{Y_i}=\prod_{s=1}^n z_{X_s}.
$$

Sản phẩm có thể tích hợp cho mỗi vectơ phức tạp hữu hạn $$\boldsymbol z$$ vì nó có rất nhiều giá trị có thể. Các biến $$z_{X_s}$$ là độc lập, và mỗi biến có trung bình $$\sum_{i=1}^k p_i z_i$$. Lấy kỳ vọng đưa ra đa nôn được nêu. Thay thế $$z_i=e^{t_i}$$ tạo ra MGF, và thay thế $$z_i=e^{\mathrm i t_i}$$ tạo ra hàm đặc trưng. Đối với $$n=0$$, sản phẩm trống bằng một.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Hệ quả</span> (Mômen giai thừa hỗn hợp)</p>

Đối với số nguyên không âm $$a_1,\ldots,a_k$$, đặt $$a=\sum_{i=1}^k a_i$$. Với $$(x)_b=x(x-1)\cdots(x-b+1)$$ và $$(x)_0=1$$,

$$
\mathbb E\left[\prod_{i=1}^k(Y_i)_{a_i}\right]
=(n)_a\prod_{i=1}^k p_i^{a_i}.
$$

Đặc biệt, nếu $$a>n$$ kỳ vọng là không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự khác biệt giữa PGF $$a_i$$ lần đối với $$z_i$$ cho mỗi $$i$$. Sự kỳ vọng là một tổng số hữu hạn, vì vậy sự phân biệt có thể được coi theo thuật ngữ. Mỗi nhân tố $$z_i^{Y_i}$$ đóng góp $$(Y_i)_{a_i}$$ khi được đánh giá ở mức $$z_i=1$$, với dẫn xuất bằng không bất cứ khi nào $$Y_i<a_i$$. Do đó, dẫn xuất hỗn hợp tại $$\boldsymbol z=\mathbf 1$$ là mômen giai thừa ở bên trái.

Đối với $$a\le n$$, phân biệt các hình thức đóng polynomial $$a$$ lần làm giảm năng lượng của nó từ $$n$$ đến $$n-a$$ và góp phần sản phẩm $$n(n-1)\cdots(n-a+1)$$. Mỗi phái sinh đối với $$z_i$$ cũng đóng góp một nhân tố $$p_i$$. Tại $$\boldsymbol z=\mathbf 1$$, sức mạnh còn lại bằng với $$(\sum_i p_i)^{n-a}=1$$, cho công thức. Khi $$a>n$$, đa số có tổng mức $$n$$, do đó dẫn xuất biến mất, theo sự đồng thuận với $$(n)_a=0$$.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
