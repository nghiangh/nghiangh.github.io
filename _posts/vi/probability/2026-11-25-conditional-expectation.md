---
title: "Kỳ vọng có điều kiện"
slug: conditional-expectation
topics: [probability]
order: 86
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Kỳ vọng của một biến ngẫu nhiên là giá trị trung bình tính trên toàn bộ không gian xác suất (probability space). Kỳ vọng có điều kiện là giá trị trung bình khi đã biết một phần thông tin. Chẳng hạn, khi gieo hai con xúc xắc, kỳ vọng của tổng số chấm thay đổi theo số chấm của con thứ nhất. Trước khi biết kết quả của con thứ nhất, chính kỳ vọng có điều kiện này là một biến ngẫu nhiên. Xem bài [Kỳ vọng]({{ '/vi/writing/probability/expectation/' | relative_url }}).

Trong bài này, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất và $$Y$$ là biến ngẫu nhiên nhận giá trị thực (real-valued random variable), khả tích, trừ khi có ghi chú khác. Ký hiệu a.s. nghĩa là mệnh đề đúng với xác suất một.

## Điều kiện hóa theo biến cố (event) hoặc phân hoạch {#conditioning-on-an-event-or-a-partition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng có điều kiện theo một biến cố)</p>

Cho biến cố $$A\in\mathcal F$$ có $$\mathbb P(A)>0$$. Kỳ vọng của $$Y$$ khi biết $$A$$ xảy ra là số

$$
\mathbb E[Y\mid A]
=\frac{\mathbb E[Y\mathbf 1_A]}{\mathbb P(A)}.
$$

Đây là kỳ vọng theo độ đo xác suất có điều kiện (conditional probability measure) $$B\mapsto\mathbb P(B\cap A)/\mathbb P(A)$$.

</div>

Tử số là tích phân của $$Y$$ trên $$A$$. Chia cho $$\mathbb P(A)$$ để chuẩn hóa sao cho biến cố đang xét có xác suất bằng một theo độ đo mới. Đặc biệt, với mọi biến cố $$B$$, ta có $$\mathbb E[\mathbf 1_B\mid A]=\mathbb P(B\mid A)$$.

Cho $$A_1,A_2,\ldots$$ là một phân hoạch hữu hạn hoặc đếm được của $$\Omega$$ thành các biến cố đo được. Nếu quan sát chỉ cho biết phần nào của phân hoạch đã xảy ra, giá trị trung bình trên mỗi phần $$A_j$$ có xác suất dương là $$\mathbb E[Y\mid A_j]$$. Gộp các giá trị này thành một biến ngẫu nhiên, ta được

$$
Z=\sum_{j:\,\mathbb P(A_j)>0}\mathbb E[Y\mid A_j]\mathbf 1_{A_j}.
$$

Trên các phần có xác suất bằng không, ta chọn giá trị của $$Z$$ bằng không. Áp dụng bất đẳng thức tam giác (triangle inequality) cho tích phân trên từng phần rồi cộng theo các phần, ta được $$\mathbb E[\lvert Z\rvert]\le\mathbb E[\lvert Y\rvert]$$. Trên mỗi phần của phân hoạch, ta có

$$
\mathbb E[Z\mathbf 1_{A_j}]=\mathbb E[Y\mathbf 1_{A_j}].
$$ Theo tính cộng đếm được (countable additivity) của tích phân, đẳng thức này cũng đúng trên mọi hợp các phần của phân hoạch. Đây là tính chất sẽ được dùng để định nghĩa kỳ vọng có điều kiện theo một họ thông tin tổng quát.

## Điều kiện hóa theo một $$\sigma-\text{algebra}$$ {#conditioning-on-a-sigma-algebra}

Một $$\sigma-\text{algebra}$$ con (sub-sigma-algebra) (sub-sigma-algebra) $$\mathcal G\subseteq\mathcal F$$ biểu diễn những biến cố mà thông tin hiện có cho phép ta xác định chúng có xảy ra hay không. Với phân hoạch ở trên, $$\mathcal G$$ gồm mọi hợp các phần của phân hoạch. Một biến ngẫu nhiên đo được theo $$\mathcal G$$ có giá trị không đổi trên mỗi phần.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng có điều kiện theo một \(\sigma-\text{algebra}\))</p>

**Kỳ vọng có điều kiện** (conditional expectation) của $$Y$$ theo $$\mathcal G$$ là một biến ngẫu nhiên khả tích $$Z$$, đo được theo $$\mathcal G$$, thỏa mãn

$$
\int_A Z\,d\mathbb P=\int_A Y\,d\mathbb P
\qquad\forall A\in\mathcal G.
$$

Ta ký hiệu $$Z=\mathbb E[Y\mid\mathcal G]$$.

</div>

Tính đo được có nghĩa là giá trị của $$Z$$ chỉ phụ thuộc vào thông tin mà $$\mathcal G$$ cung cấp. Điều kiện về tích phân cho thấy $$Z$$ bảo toàn giá trị trung bình của $$Y$$ trên mỗi biến cố có xác suất dương trong $$\mathcal G$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính duy nhất theo nghĩa a.s.)</p>

Với mọi $$Y$$ khả tích và mọi $$\sigma-\text{algebra}$$ con $$\mathcal G\subseteq\mathcal F$$, kỳ vọng có điều kiện $$\mathbb E[Y\mid\mathcal G]$$ tồn tại, và hai phiên bản bất kỳ đều bằng nhau a.s.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên $$(\Omega,\mathcal G)$$, đặt $$\nu_+(A)=\int_A Y^+\,d\mathbb P$$ và $$\nu_-(A)=\int_A Y^-\,d\mathbb P$$. Tính cộng đếm được của tích phân không âm trên các tập rời nhau cho thấy đây là hai độ đo dương (positive measure) hữu hạn. Tích phân trên một biến cố có xác suất bằng không cũng bằng không, nên hai độ đo này liên tục tuyệt đối (absolutely continuous) đối với $$\mathbb P$$ khi giới hạn trên (limit superior) $$\mathcal G$$. Định lý Radon–Nikodym cho các mật độ không âm $$Z_+$$ và $$Z_-$$ đo được theo $$\mathcal G$$. Mỗi mật độ đều khả tích vì tích phân trên $$\Omega$$ bằng khối lượng toàn phần của độ đo tương ứng. Lấy hiệu, ta được $$Z=Z_+-Z_-$$ thỏa điều kiện tích phân trong định nghĩa.

Giả sử $$Z_1$$ và $$Z_2$$ đều thỏa định nghĩa. Khi đó, $$A=\{Z_1>Z_2\}\in\mathcal G$$ và $$\int_A(Z_1-Z_2)\,d\mathbb P=0$$. Vì hàm dưới dấu tích phân dương trên $$A$$, ta có $$\mathbb P(A)=0$$. Đổi vai trò của $$Z_1$$ và $$Z_2$$, ta cũng có $$\mathbb P(Z_2>Z_1)=0$$. Do đó, hai biến bằng nhau a.s.

</details>

Mỗi biến ngẫu nhiên thỏa định nghĩa được gọi là một **phiên bản** của kỳ vọng có điều kiện. Các đẳng thức giữa những kỳ vọng có điều kiện trong phần còn lại đều được hiểu theo nghĩa a.s.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đặc trưng bằng các biến kiểm tra đo được)</p>

Cho $$Z$$ là một biến ngẫu nhiên khả tích, đo được theo $$\mathcal G$$. Khi đó, $$Z$$ là một phiên bản của $$\mathbb E[Y\mid\mathcal G]$$ khi và chỉ khi

$$
\mathbb E[HZ]=\mathbb E[HY]
$$

với mọi biến ngẫu nhiên bị chặn $$H$$ đo được theo $$\mathcal G$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$H=\mathbf 1_A$$ với $$A\in\mathcal G$$, ta thu lại đẳng thức trong định nghĩa. Ngược lại, tính tuyến tính mở rộng đẳng thức đó sang các biến đơn giản $$H$$ đo được theo $$\mathcal G$$. Xấp xỉ biến bị chặn $$H$$ bằng một dãy biến đơn giản đo được theo $$\mathcal G$$, hội tụ tại từng điểm và cùng bị chặn về trị tuyệt đối bởi một hằng số. Khi nhân với $$Y$$ hoặc $$Z$$, các tích bị chặn tương ứng bởi một hằng số nhân với $$\lvert Y\rvert$$ hoặc $$\lvert Z\rvert$$. Áp dụng định lý hội tụ bị chặn trội (dominated convergence theorem), ta được đẳng thức cần chứng minh.

</details>

## Điều kiện hóa theo một biến ngẫu nhiên (random variable) {#conditioning-on-a-random-variable}

Với biến quan sát $$X$$ nhận giá trị thực, các biến cố xác định được từ $$X$$ tạo thành $$\sigma(X)=\{X^{-1}(B):B\in\mathcal B(\mathbb R)\}$$. Ta viết $$\mathbb E[Y\mid X]=\mathbb E[Y\mid\sigma(X)]$$. Theo bổ đề Doob–Dynkin, mỗi biến ngẫu nhiên nhận giá trị thực và đo được theo $$\sigma(X)$$ có thể biểu diễn dưới dạng một hàm Borel của $$X$$. Vì vậy, ta có thể chọn một hàm Borel $$m$$ sao cho

$$
\mathbb E[Y\mid X]=m(X),\qquad m(x)=\mathbb E[Y\mid X=x].
$$

Hàm $$m$$ được gọi là **hàm hồi quy** (regression function) của $$Y$$ theo $$X$$. Để xây dựng hàm biểu diễn, cho $$Z$$ nhận giá trị thực và đo được theo $$\sigma(X)$$. Với mỗi số hữu tỉ $$q$$, chọn một tập Borel (Borel set) $$B_q$$ sao cho $$\{Z\le q\}=X^{-1}(B_q)$$. Hàm $$x\mapsto\inf\{q\in\mathbb Q:x\in B_q\}$$ đo được vì với mỗi ngưỡng thực $$a$$, tập các điểm mà giá trị của hàm nhỏ hơn $$a$$ là hợp đếm được của các $$B_q$$ với chỉ số nhỏ hơn $$a$$. Tại $$x=X(\omega)$$, hàm nhận giá trị $$Z(\omega)$$. Thay mọi giá trị vô hạn bằng không, ta được một hàm Borel nhận giá trị thực vẫn biểu diễn được $$Z$$ khi hợp thành với $$X$$.

Hàm $$m$$ được xác định duy nhất ngoài một tập có độ đo bằng không theo phân phối của $$X$$. Nếu $$X$$ có mật độ thì mỗi giá trị quan sát riêng lẻ đều có xác suất bằng không. Khi đó, ta có thể dùng mật độ có điều kiện để chọn một phiên bản của $$m(x)$$ mà không cần chia cho $$\mathbb P(X=x)$$.

## Phân phối có điều kiện (conditional distribution) {#conditional-distributions}

Hàm hồi quy gán cho mỗi giá trị quan sát một giá trị trung bình. Phân phối có điều kiện mô tả đầy đủ phân phối của $$Y$$ khi quan sát được $$X=x$$. Nếu $$\mathbb P(X=x)>0$$, xác suất có điều kiện của một tập Borel $$B$$ bằng $$\mathbb P(Y\in B,X=x)/\mathbb P(X=x)$$. Với biến quan sát liên tục, ta đặc trưng phân phối có điều kiện theo từng $$x$$ thông qua một đẳng thức tích phân trên các tập giá trị quan sát.

### Phân phối và hàm phân phối tích lũy có điều kiện (conditional cumulative distribution function) {#conditional-law-and-conditional-cdf}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối có điều kiện theo một biến ngẫu nhiên)</p>

Ký hiệu $$\mu_X$$ là phân phối của biến ngẫu nhiên nhận giá trị thực $$X$$. Một **phân phối có điều kiện chính quy** (regular conditional distribution) của biến ngẫu nhiên nhận giá trị thực $$Y$$ theo $$X$$ là một hạt nhân xác suất $$K$$. Cụ thể, $$K(x,\cdot)$$ là độ đo xác suất trên $$\mathcal B(\mathbb R)$$ với mỗi $$x$$, còn hàm $$x\mapsto K(x,B)$$ đo được Borel với mỗi tập Borel $$B$$. Hạt nhân này phải thỏa mãn

$$
\mathbb P(X\in A,Y\in B)=\int_A K(x,B)\,\mu_X(dx)
\qquad\forall A,B\in\mathcal B(\mathbb R).
$$

Ta viết $$K(x,B)=\mathbb P(Y\in B\mid X=x)$$. Hàm phân phối tích lũy có điều kiện (CDF có điều kiện) là $$F_{Y\mid X}(y\mid x)=K(x,(-\infty,y])$$.

</div>

Với $$B$$ cố định, đẳng thức trong định nghĩa cho thấy $$K(X,B)$$ là một phiên bản của $$\mathbb E[\mathbf 1_{\{Y\in B\}}\mid X]$$. Nếu $$x$$ là một điểm có khối lượng dương theo $$\mu_X$$, chọn $$A=\{x\}$$ cho ta công thức tỉ số ở trên. Trên một tập quan sát có độ đo $$\mu_X$$ bằng không, có thể chọn một hạt nhân thay thế mà đẳng thức tích phân vẫn đúng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính duy nhất của phân phối có điều kiện)</p>

Với $$X$$ và $$Y$$ nhận giá trị thực, phân phối có điều kiện chính quy của $$Y$$ theo $$X$$ tồn tại. Nếu $$K_1,K_2$$ là hai phiên bản thì tồn tại một tập Borel $$N$$ có $$\mu_X(N)=0$$ sao cho $$K_1(x,\cdot)=K_2(x,\cdot)$$ với mọi $$x\notin N$$. Cùng một tập ngoại lệ $$N$$ dùng được cho mọi tập Borel mà hai độ đo được áp dụng lên.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi số hữu tỉ $$q$$, chọn một hàm Borel $$u_q$$ sao cho $$u_q(X)=\mathbb E[\mathbf 1_{\{Y\le q\}}\mid X]$$ a.s. Kỳ vọng có điều kiện bảo toàn thứ tự và đổi được với giới hạn đơn điệu của các hàm chỉ thị (indicator function). Đối với dãy biến cố tăng, lấy giới hạn tăng của các xác suất có điều kiện rồi áp dụng định lý hội tụ đơn điệu (monotone convergence theorem) cho tích phân trên mỗi biến cố quan sát được. Đối với dãy giảm, áp dụng kết quả này cho các biến cố bù.

Do đó, ngoài một tập Borel có độ đo $$\mu_X$$ bằng không, các giá trị $$u_q(x)$$ nằm trong $$[0,1]$$, không giảm theo ngưỡng hữu tỉ $$q$$, tiến về $$0$$ khi ngưỡng tiến về âm vô hạn và tiến về $$1$$ khi ngưỡng tiến về dương vô hạn. Ta còn có $$u_q(x)=\lim_{n\to\infty}u_{q+1/n}(x)$$ với mỗi số hữu tỉ $$q$$. Vì chỉ xét các ngưỡng hữu tỉ và các dãy đã chọn, có thể gộp mọi tập ngoại lệ thành một hợp đếm được.

Với mỗi $$x$$ nằm ngoài tập ngoại lệ, đặt $$F_x(y)=\inf\{u_q(x):q\in\mathbb Q,\ q>y\}$$. Hàm này không giảm. Để thấy nó liên tục phải, xét $$y_n\downarrow y$$. Với mỗi số hữu tỉ $$q>y$$, ta có $$q>y_n$$ khi chỉ số đủ lớn, nên giới hạn của $$F_x(y_n)$$ không vượt quá $$u_q(x)$$. Lấy cận dưới đúng theo các ngưỡng hữu tỉ này, kết hợp với tính không giảm, ta được tính liên tục phải. Các giới hạn ở hai đầu lần lượt là $$0$$ và $$1$$. Dùng dãy ngưỡng $$q+1/n$$ cho $$F_x(q)=u_q(x)$$ tại mỗi số hữu tỉ $$q$$. Vậy $$F_x$$ là hàm phân phối tích lũy (cumulative distribution function, CDF) của một độ đo xác suất $$K(x,\cdot)$$. Trên tập ngoại lệ, ta chọn độ đo tập trung tại điểm không.

Với nửa đường thẳng $$B=(-\infty,q]$$ và $$q$$ hữu tỉ, hàm $$x\mapsto K(x,B)$$ đo được và đẳng thức tích phân đúng theo cách xây dựng. Họ các tập $$B$$ mà hàm này đo được chứa các nửa đường thẳng trên và đóng dưới phép lấy phần bù và hợp đếm được của các tập đôi một rời nhau. Định lý $$\pi$$–$$\lambda$$ cho thấy hàm đo được (measurable function) với mọi tập Borel. Với mỗi $$A$$ cố định, hai vế của đẳng thức tích phân là hai độ đo hữu hạn (finite measure) theo $$B$$. Chúng trùng nhau trên các nửa đường thẳng có đầu mút hữu tỉ, nên trùng nhau trên mọi tập Borel.

Để chứng minh tính duy nhất, nhận xét rằng trên mỗi nửa đường thẳng có đầu mút hữu tỉ, hai hạt nhân cho hai phiên bản của cùng một xác suất có điều kiện. Bỏ hợp đếm được của các tập có độ đo biên bằng không tương ứng. Với mỗi $$x$$ còn lại, hai độ đo trùng nhau trên mọi nửa đường thẳng có đầu mút hữu tỉ, do đó trùng nhau trên toàn bộ $$\sigma-\text{algebra}$$ Borel.

</details>

### Hàm khối xác suất có điều kiện (conditional probability mass function) và hàm mật độ có điều kiện (conditional density) {#conditional-masses-and-densities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mật độ có điều kiện từ mật độ đồng thời)</p>

Giả sử $$(X,Y)$$ có mật độ đồng thời $$f(x,y)$$ đối với độ đo tích (product measure) $$\nu\otimes\eta$$ của hai độ đo Borel (Borel measure) $$\sigma$$-hữu hạn. Đặt $$f_X(x)=\int_{\mathbb R}f(x,y)\,\eta(dy)$$. Tại mỗi $$x$$ thỏa $$0<f_X(x)<\infty$$, mật độ có điều kiện của $$Y$$ theo độ đo tham chiếu (reference measure) $$\eta$$ là

$$
f_{Y\mid X}(y\mid x)=\frac{f(x,y)}{f_X(x)},\qquad
K(x,B)=\int_B f_{Y\mid X}(y\mid x)\,\eta(dy).
$$

Với độ đo tham chiếu Lebesgue, công thức cho hàm mật độ xác suất có điều kiện (conditional probability density function, PDF). Khi các biến nhận giá trị trong những tập đếm được và độ đo tham chiếu là độ đo đếm (counting measure), công thức cho hàm khối xác suất có điều kiện (conditional probability mass function, PMF).

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tại mỗi $$x$$ mà tỉ số xác định, mật độ có điều kiện không âm và có tích phân bằng một theo định nghĩa của $$f_X$$. Tại các điểm còn lại, chọn một độ đo xác suất cố định cho $$K(x,\cdot)$$. Tập các điểm này có độ đo $$\mu_X$$ bằng không vì $$f_X$$ là mật độ biên có tích phân bằng một. Theo định lý Tonelli (Tonelli's theorem), hàm $$x\mapsto K(x,B)$$ đo được. Do $$\mu_X(dx)=f_X(x)\nu(dx)$$, ta có

$$
\int_A K(x,B)\,\mu_X(dx)
=\int_A\int_B f(x,y)\,\eta(dy)\,\nu(dx)
=\mathbb P(X\in A,Y\in B).
$$

Đẳng thức thứ nhất vẫn đúng khi tích phân trên phần đã bỏ qua, vì phần đó có độ đo $$\mu_X$$ bằng không, và theo Tonelli nó cũng không đóng góp vào tích phân của mật độ đồng thời. Vậy hạt nhân thỏa điều kiện tích phân của phân phối có điều kiện.

</details>

Trong trường hợp rời rạc, ta có $$p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$$ khi $$p_X(x)>0$$. Với $$x$$ cố định, cộng các xác suất có điều kiện tại các giá trị không vượt quá $$y$$ để được CDF có điều kiện. Khi có mật độ theo độ đo Lebesgue (Lebesgue measure), ta tích phân mật độ trên $$(-\infty,y]$$.

### Xác suất toàn phần, công thức Bayes (Bayes' formula) và tính độc lập (independence) {#total-probability-bayes-rule-and-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính phân phối biên và đổi chiều điều kiện)</p>

Phân phối biên (marginal distribution) của $$Y$$ thu được bằng cách lấy trung bình các phân phối có điều kiện theo phân phối của $$X$$.

$$
\mu_Y(B)=\int_{\mathbb R}K(x,B)\,\mu_X(dx).
$$

Nếu có mật độ có điều kiện $$f_{Y\mid X}$$ như trên, ta tính mật độ biên của $$Y$$ và mật độ có điều kiện của $$X$$ theo $$Y$$ bằng các công thức

$$
\begin{aligned}
f_Y(y)&=\int_{\mathbb R} f_{Y\mid X}(y\mid u) f_X(u)\,\nu(du),\\
f_{X\mid Y}(x\mid y)&=
\frac{f_{Y\mid X}(y\mid x)f_X(x)}{f_Y(y)}
\qquad\text{khi }0<f_Y(y)<\infty.
\end{aligned}
$$

Trong đẳng thức thứ nhất, quy ước biểu thức dưới dấu tích phân bằng không tại các điểm mà tỉ số dùng để định nghĩa mật độ có điều kiện không xác định.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$A=\mathbb R$$ trong đẳng thức đặc trưng của hạt nhân, ta được công thức xác suất toàn phần (law of total probability). Khi có mật độ, thay biểu thức mật độ có điều kiện vào công thức này rồi dùng Tonelli để xác định $$f_Y$$. Tử số của công thức thứ hai bằng mật độ đồng thời ban đầu ngoài một tập có độ đo $$\nu\otimes\eta$$ bằng không. Áp dụng định lý về mật độ có điều kiện với $$X$$ và $$Y$$ đổi vai trò, ta chuẩn hóa tử số theo $$x$$ tại mỗi $$y$$ cố định sao cho điều kiện về mật độ biên được thỏa mãn.

</details>

Công thức Bayes cũng áp dụng khi ta quan sát thấy biến cố $$E\in\mathcal F$$ xảy ra và $$\mathbb P(E)>0$$. Chọn hàm Borel $$\ell_E$$ sao cho $$\ell_E(X)=\mathbb E[\mathbf 1_E\mid X]$$. Khi đó, phân phối của $$X$$ khi biết $$E$$ xảy ra được xác định bởi

$$
\mathbb P(X\in A\mid E)
=\frac{\int_A \ell_E(x)\,\mu_X(dx)}
       {\int_{\mathbb R} \ell_E(x)\,\mu_X(dx)}.
$$

Đẳng thức trong định nghĩa cho $$\mathbb P(E,X\in A)$$ ở tử số và $$\mathbb P(E)$$ ở mẫu số. Như vậy, ta nhân phân phối tiên nghiệm $$\mu_X$$ với hàm hợp lý $$\ell_E$$ rồi chuẩn hóa để được phân phối hậu nghiệm.

Hai biến độc lập khi và chỉ khi $$K(x,\cdot)=\mu_Y$$ với mọi $$x$$ ngoài một tập có độ đo $$\mu_X$$ bằng không. Nếu $$X$$ và $$Y$$ độc lập thì hạt nhân không đổi $$K(x,\cdot)=\mu_Y$$ thỏa đẳng thức trong định nghĩa. Theo tính duy nhất, mọi phiên bản đều trùng với hạt nhân này ngoài một tập có độ đo biên bằng không. Ngược lại, thay hạt nhân này vào đẳng thức, ta được $$\mathbb P(X\in A,Y\in B)=\mu_X(A)\mu_Y(B)$$ với mọi hình chữ nhật Borel. Đây chính là điều kiện độc lập.

### Tính kỳ vọng (expectation) từ phân phối có điều kiện {#computing-expectation-from-the-conditional-law}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích phân theo phân phối có điều kiện và hàm hồi quy)</p>

Cho hàm Borel $$h:\mathbb R^2\to\mathbb R$$ sao cho $$h(X,Y)$$ khả tích. Để thu được một phiên bản của kỳ vọng có điều kiện $$\mathbb E[h(X,Y)\mid X]$$, ta tính giá trị tại $$X$$ của hàm

$$
m_h(x)=\int_{\mathbb R}h(x,y)\,K(x,dy).
$$

Tích phân hội tụ tuyệt đối với mọi $$x$$ ngoài một tập có độ đo $$\mu_X$$ bằng không. Trên tập ngoại lệ, ta có thể đặt $$m_h$$ bằng không. Chọn $$h(x,y)=y$$, ta thu được hàm hồi quy $$m(x)$$. Nếu có hàm khối xác suất có điều kiện thì $$m(x)=\sum_y y\,p_{Y\mid X}(y\mid x)$$. Nếu có mật độ có điều kiện theo độ đo Lebesgue thì $$m(x)=\int_{\mathbb R}y f_{Y\mid X}(y\mid x)\,dy$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với hàm chỉ thị của một hình chữ nhật Borel, đẳng thức đặc trưng của phân phối có điều kiện trực tiếp cho công thức tích phân. Họ các tập Borel $$D\subseteq\mathbb R^2$$ mà hàm $$x\mapsto\int\mathbf 1_D(x,y)K(x,dy)$$ đo được là một $$\lambda$$-system chứa các hình chữ nhật Borel, nên nó chứa mọi tập Borel. Với mỗi tập Borel $$A$$ cố định, tích phân của hàm này trên $$A$$ theo độ đo $$\mu_X$$ xác định một độ đo hữu hạn theo $$D$$ nhờ định lý hội tụ đơn điệu. Độ đo này trùng với $$D\mapsto\mathbb P((X,Y)\in D,X\in A)$$ trên các hình chữ nhật Borel, nên hai độ đo trùng nhau trên mọi tập Borel.

Như vậy, đẳng thức tích phân đúng cho các hàm chỉ thị. Tính tuyến tính và định lý hội tụ đơn điệu mở rộng đẳng thức sang các hàm không âm. Áp dụng cho $$\lvert h\rvert$$, ta suy ra tích phân theo hạt nhân hội tụ tuyệt đối tại các điểm $$x$$ ngoài một tập có độ đo $$\mu_X$$ bằng không, và $$m_h(X)$$ khả tích. Lấy hiệu hai đẳng thức cho phần dương (positive part) và phần âm (negative part) của $$h$$, ta được

$$
\mathbb E[m_h(X)\mathbf 1_{\{X\in A\}}]
=\mathbb E[h(X,Y)\mathbf 1_{\{X\in A\}}],
\qquad A\in\mathcal B(\mathbb R).
$$

Đây là đẳng thức trong định nghĩa kỳ vọng có điều kiện theo $$\sigma(X)$$.

</details>

Khi $$\mathbb P(X=x)>0$$, công thức tích phân cho cùng kết quả với công thức điều kiện hóa theo biến cố, tức là $$m(x)=\mathbb E[Y\mathbf 1_{\{X=x\}}]/\mathbb P(X=x)$$.

Xét hai con xúc xắc cân đối được gieo độc lập. Gọi $$X$$ là số chấm của con thứ nhất và $$Y$$ là tổng số chấm. Khi biết $$X=x$$, số chấm của con thứ hai vẫn có kỳ vọng $$7/2$$. Vì vậy, $$m(x)=x+7/2$$ với $$x=1,\ldots,6$$.

## Các tính chất cơ bản {#basic-properties}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính tuyến tính, tính đơn điệu và công thức kỳ vọng toàn phần)</p>

Với $$Y,W$$ khả tích và hai hằng số thực $$a,b$$, ta có

$$
\begin{aligned}
\mathbb E[aY+bW\mid\mathcal G]&=a\mathbb E[Y\mid\mathcal G]+b\mathbb E[W\mid\mathcal G],\\
Y\le W\ \text{a.s.}&\implies\mathbb E[Y\mid\mathcal G]\le\mathbb E[W\mid\mathcal G]\ \text{a.s.},\\
\bigl\lvert\mathbb E[Y\mid\mathcal G]\bigr\rvert&\le\mathbb E[\lvert Y\rvert\mid\mathcal G],\\
\mathbb E\bigl[\mathbb E[Y\mid\mathcal G]\bigr]&=\mathbb E[Y].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để chứng minh tính tuyến tính, kiểm tra đẳng thức tích phân cho tổ hợp tuyến tính rồi áp dụng tính duy nhất. Nếu $$Y\ge0$$ mà một phiên bản của kỳ vọng có điều kiện âm trên một biến cố có xác suất dương, tích phân của nó trên tập nhận giá trị âm sẽ âm. Tập này thuộc $$\mathcal G$$, trong khi tích phân của $$Y$$ trên tập đó không âm, mâu thuẫn với định nghĩa. Áp dụng tính không âm cho $$W-Y$$ để suy ra tính đơn điệu (monotonicity). Kết hợp tính đơn điệu và tính tuyến tính với $$-\lvert Y\rvert\le Y\le\lvert Y\rvert$$, ta được bất đẳng thức về trị tuyệt đối.

Chọn $$A=\Omega$$ trong đẳng thức của định nghĩa, ta được công thức kỳ vọng toàn phần.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đưa thừa số đã biết ra ngoài và điều kiện hóa theo thông tin độc lập)</p>

Nếu $$H$$ đo được theo $$\mathcal G$$ và $$HY$$ khả tích thì

$$
\mathbb E[HY\mid\mathcal G]=H\mathbb E[Y\mid\mathcal G].
$$

Đặc biệt, $$\mathbb E[Y\mid\mathcal G]=Y$$ nếu $$Y$$ đo được theo $$\mathcal G$$. Nếu $$Y$$ độc lập với $$\mathcal G$$, tức là $$\sigma(Y)$$ và $$\mathcal G$$ độc lập, thì $$\mathbb E[Y\mid\mathcal G]=\mathbb E[Y]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khi $$H$$ bị chặn, lấy $$H\mathbf 1_A$$ làm biến kiểm tra trong đặc trưng của kỳ vọng có điều kiện. Với mỗi $$A\in\mathcal G$$, điều này cho thấy $$H\mathbb E[Y\mid\mathcal G]$$ và $$HY$$ có cùng tích phân trên $$A$$.

Khi $$H$$ không bị chặn, áp dụng đặc trưng đó với biến kiểm tra $$\lvert H\rvert\wedge n$$ và biến cần lấy kỳ vọng có điều kiện $$\lvert Y\rvert$$. Bất đẳng thức về trị tuyệt đối và định lý hội tụ đơn điệu cho $$\mathbb E[\lvert H\mathbb E[Y\mid\mathcal G]\rvert]\le\mathbb E[\lvert HY\rvert]<\infty$$. Tiếp theo, cắt $$H$$ về đoạn có hai đầu mút $$-n$$ và $$n$$. Áp dụng định lý hội tụ bị chặn trội cho các tích phân trong định nghĩa khi ngưỡng cắt tiến ra vô hạn.

Nếu $$Y$$ đo được theo $$\mathcal G$$ thì chính $$Y$$ thỏa điều kiện trong định nghĩa. Trong trường hợp độc lập, $$\mathbb E[Y\mathbf 1_A]=\mathbb E[Y]\mathbb P(A)$$ với mỗi $$A\in\mathcal G$$, nên biến ngẫu nhiên hằng $$\mathbb E[Y]$$ thỏa định nghĩa.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất tháp)</p>

Cho các $$\sigma-\text{algebra}$$ $$\mathcal H\subseteq\mathcal G\subseteq\mathcal F$$. Khi đó,

$$
\begin{aligned}
\mathbb E\bigl[\mathbb E[Y\mid\mathcal G]\mid\mathcal H\bigr]&=\mathbb E[Y\mid\mathcal H],\\
\mathbb E\bigl[\mathbb E[Y\mid\mathcal H]\mid\mathcal G\bigr]&=\mathbb E[Y\mid\mathcal H].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mọi $$A\in\mathcal H$$, tích phân của $$\mathbb E[Y\mid\mathcal G]$$ trên $$A$$ bằng tích phân của $$Y$$ trên cùng biến cố, vì $$A$$ cũng thuộc $$\mathcal G$$. Lấy kỳ vọng có điều kiện của biến ở bước trong theo $$\mathcal H$$, ta được một biến đo được theo $$\mathcal H$$ có các tích phân đặc trưng của $$\mathbb E[Y\mid\mathcal H]$$. Đẳng thức còn lại suy ra vì biến đo được theo $$\mathcal H$$ cũng đo được theo $$\mathcal G$$.

</details>

### Xác suất có điều kiện (conditional probability) {#conditional-probability}

Với $$A\in\mathcal F$$, đặt $$\mathbb P(A\mid\mathcal G)=\mathbb E[\mathbf 1_A\mid\mathcal G]$$. Theo tính đơn điệu, biến ngẫu nhiên này nằm trong đoạn từ không đến một a.s. Công thức kỳ vọng toàn phần cho

$$
\mathbb P(A)=\mathbb E[\mathbb P(A\mid\mathcal G)].
$$

Với một họ cố định gồm các biến cố đôi một rời nhau $$(A_j)$$, xác suất có điều kiện có tính cộng đếm được a.s. Thật vậy, các tổng riêng (partial sum) tăng dần do từng số hạng không âm. Theo định lý hội tụ đơn điệu, giới hạn của chúng thỏa đẳng thức tích phân đặc trưng của $$\mathbb P(\bigcup_j A_j\mid\mathcal G)$$ trên mọi biến cố thuộc $$\mathcal G$$.

## Kỳ vọng có điều kiện trong bài toán dự đoán {#conditional-expectation-as-a-predictor}

Khi $$Y\in L^2$$, ta đo sai số của dự đoán $$U$$ bằng sai số bình phương trung bình $$\mathbb E[(Y-U)^2]$$ và chỉ xét những dự đoán xác định được từ $$\mathcal G$$. Bài toán này có cách diễn giải hình học trong không gian các hàm khả tích bình phương. Xem [Không gian định chuẩn]({{ '/vi/writing/probability/normed-space/' | relative_url }}).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dự đoán tối ưu theo sai số bình phương trung bình)</p>

Giả sử $$Y\in L^2$$ và đặt $$Z=\mathbb E[Y\mid\mathcal G]$$. Khi đó, $$Z\in L^2$$ và với mọi $$U\in L^2$$ đo được theo $$\mathcal G$$, ta có

$$
\mathbb E[(Y-Z)U]=0,\qquad
\mathbb E[(Y-U)^2]=\mathbb E[(Y-Z)^2]+\mathbb E[(Z-U)^2].
$$

Vậy $$Z$$ là dự đoán duy nhất làm nhỏ nhất sai số bình phương trung bình, đến sai khác trên một biến cố có xác suất bằng không. Tương đương, $$Z$$ là hình chiếu trực giao của $$Y$$ lên không gian các biến ngẫu nhiên khả tích bình phương và đo được theo $$\mathcal G$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để chứng minh $$Z$$ khả tích bình phương, dùng biến bị chặn $$H_n=Z\mathbf 1_{\{\lvert Z\rvert\le n\}}$$ làm biến kiểm tra. Đặc trưng bằng biến kiểm tra và bất đẳng thức Cauchy–Schwarz (Cauchy–Schwarz inequality) cho

$$
\mathbb E[Z^2\mathbf 1_{\{\lvert Z\rvert\le n\}}]
=\mathbb E[YH_n]
\le\sqrt{\mathbb E[Y^2]}\,
   \sqrt{\mathbb E[Z^2\mathbf 1_{\{\lvert Z\rvert\le n\}}]}.
$$

Nếu moment bậc hai của biến đã cắt dương, chia hai vế cho căn bậc hai của nó rồi bình phương. Nếu moment này bằng không thì cận trên vẫn đúng. Cho ngưỡng cắt tăng ra vô hạn và dùng định lý hội tụ đơn điệu, ta được $$\mathbb E[Z^2]\le\mathbb E[Y^2]$$.

Với mỗi $$U\in L^2$$ đo được theo $$\mathcal G$$, bất đẳng thức Cauchy–Schwarz bảo đảm $$UY$$ và $$UZ$$ khả tích. Đưa thừa số đã biết ra ngoài kỳ vọng có điều kiện rồi dùng công thức kỳ vọng toàn phần, ta được $$\mathbb E[UY]=\mathbb E[UZ]$$. Vậy phần dư $$Y-Z$$ trực giao với mọi $$U$$ như vậy, kể cả $$Z-U$$. Bình phương hai vế trong $$Y-U=(Y-Z)+(Z-U)$$ rồi lấy kỳ vọng. Số hạng chéo bằng không nhờ tính trực giao, nên ta được công thức phân rã sai số. Số hạng cuối cùng bằng không khi và chỉ khi $$U=Z$$ a.s.

</details>

Khi $$\mathcal G=\sigma(X)$$, các dự đoán được xét là các hàm của $$X$$. Nếu $$X,Y\in L^2$$ và $$\operatorname{Var}(X)>0$$, dự đoán tốt nhất trong lớp các hàm affine của $$X$$ là

$$
\mathbb E[Y]+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}(X-\mathbb E[X]).
$$

Với mỗi hệ số góc $$b$$ cố định, hệ số chặn tối ưu làm cho sai số có kỳ vọng bằng không. Sai số bình phương trung bình khi đó là $$\operatorname{Var}(Y)-2b\operatorname{Cov}(X,Y)+b^2\operatorname{Var}(X)$$. Đây là một biểu thức bậc hai theo $$b$$ và đạt cực tiểu tại hệ số góc trong công thức trên. Nếu hàm hồi quy là hàm affine thì nó trùng với dự đoán affine tối ưu này.

## Phương sai (variance) và hiệp phương sai có điều kiện (conditional covariance) {#conditional-variance-and-covariance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phương sai và hiệp phương sai có điều kiện)</p>

Với $$Y,W\in L^2$$, đặt $$m_Y=\mathbb E[Y\mid\mathcal G]$$ và $$m_W=\mathbb E[W\mid\mathcal G]$$. Ta định nghĩa

$$
\begin{aligned}
\operatorname{Var}(Y\mid\mathcal G)
&=\mathbb E[(Y-m_Y)^2\mid\mathcal G],\\
\operatorname{Cov}(Y,W\mid\mathcal G)
&=\mathbb E[(Y-m_Y)(W-m_W)\mid\mathcal G].
\end{aligned}
$$

Cả hai đại lượng đều là biến ngẫu nhiên đo được theo $$\mathcal G$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức phương sai toàn phần (law of total variance) và hiệp phương sai toàn phần (law of total covariance))</p>

Với $$Y,W\in L^2$$, ta có

$$
\begin{aligned}
\operatorname{Var}(Y\mid\mathcal G)
&=\mathbb E[Y^2\mid\mathcal G]-m_Y^2,\\
\operatorname{Cov}(Y,W\mid\mathcal G)
&=\mathbb E[YW\mid\mathcal G]-m_Ym_W,\\
\operatorname{Var}(Y)
&=\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]
  +\operatorname{Var}(m_Y),\\
\operatorname{Cov}(Y,W)
&=\mathbb E[\operatorname{Cov}(Y,W\mid\mathcal G)]
  +\operatorname{Cov}(m_Y,m_W).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khai triển tích trong định nghĩa hiệp phương sai có điều kiện. Các số hạng đều khả tích nhờ Cauchy–Schwarz và tính khả tích (integrability) bình phương của các kỳ vọng có điều kiện. Đưa những thừa số đo được theo $$\mathcal G$$ ra ngoài, ta có $$\mathbb E[Ym_W\mid\mathcal G]=m_Ym_W$$ và $$\mathbb E[Wm_Y\mid\mathcal G]=m_Ym_W$$. Số hạng $$m_Ym_W$$ đo được theo $$\mathcal G$$, nên kỳ vọng có điều kiện của nó bằng chính nó. Rút gọn, ta được $$\mathbb E[YW\mid\mathcal G]-m_Ym_W$$. Chọn $$W=Y$$ cho công thức phương sai có điều kiện (conditional variance).

Lấy kỳ vọng, ta được $$\mathbb E[\operatorname{Cov}(Y,W\mid\mathcal G)]=\mathbb E[YW]-\mathbb E[m_Ym_W]$$. Do $$\mathbb E[m_Y]=\mathbb E[Y]$$ và $$\mathbb E[m_W]=\mathbb E[W]$$, khi thêm rồi bớt tích của hai kỳ vọng, ta viết được hiệu ở vế phải thành $$\operatorname{Cov}(Y,W)-\operatorname{Cov}(m_Y,m_W)$$. Chọn $$W=Y$$ cho công thức phương sai toàn phần.

</details>

Công thức phương sai toàn phần tách mức độ phân tán trong từng phân phối có điều kiện khỏi mức độ thay đổi giữa các giá trị trung bình có điều kiện. Sai số bình phương trung bình nhỏ nhất trong bài toán dự đoán ở trên bằng kỳ vọng của phương sai có điều kiện, tức là $$\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]$$.

### Ví dụ với phân phối liên tục (continuous distribution) {#a-continuous-example}

Giả sử mật độ đồng thời của $$(X,Y)$$ bằng $$2$$ trên miền $$0<y<x<1$$ và bằng không ở ngoài miền này. Tích phân theo $$y$$ cho $$f_X(x)=2x$$ khi $$0<x<1$$. Khi đó, mật độ có điều kiện của $$Y$$ khi biết $$X=x$$ là $$1/x$$ trên $$(0,x)$$. Để tính mật độ biên của $$Y$$, tích phân tích của mật độ có điều kiện và mật độ biên của $$X$$. Với $$0<y<1$$, điều kiện $$y<x$$ cho cận dưới của tích phân.

$$
f_Y(y)=\int_y^1 \frac{1}{x}(2x)\,dx=2(1-y).
$$

Đổi chiều điều kiện bằng công thức Bayes, ta thu được $$f_{X\mid Y}(x\mid y)=1/(1-y)$$ trên $$(y,1)$$.

Vì phân phối có điều kiện của $$Y$$ là phân phối đều trên $$(0,x)$$ khi biết giá trị $$X=x$$, ta có

$$
\mathbb E[Y\mid X]=\frac X2,\qquad
\operatorname{Var}(Y\mid X)=\frac{X^2}{12}.
$$

Hai moment đầu của phân phối biên của $$X$$ là $$\mathbb E[X]=\int_0^1 2x^2\,dx=2/3$$ và $$\mathbb E[X^2]=\int_0^1 2x^3\,dx=1/2$$, nên $$\operatorname{Var}(X)=1/18$$. Theo công thức kỳ vọng toàn phần, $$\mathbb E[Y]=1/3$$. Áp dụng công thức phương sai toàn phần, ta được

$$
\operatorname{Var}(Y)
=\frac{\mathbb E[X^2]}{12}+\frac{\operatorname{Var}(X)}4
=\frac1{24}+\frac1{72}
=\frac1{18}.
$$

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
