---
title: "Hội tụ của biến ngẫu nhiên"
slug: convergence-of-random-variables
topics: [probability]
order: 90
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Một dãy biến ngẫu nhiên có thể hội tụ theo nhiều nghĩa. Ký hiệu a.s. (almost surely) chỉ một tính chất đúng với xác suất bằng một. Hội tụ hầu chắc xét dãy giá trị tại từng kết quả của phép thử. Hội tụ theo xác suất xét khả năng sai số tại bước $$n$$ vượt quá một ngưỡng cho trước. Hội tụ theo trung bình xét độ lớn của sai số qua kỳ vọng (expectation), còn hội tụ theo phân phối so sánh các phân phối của dãy. Xem lại cách xác định phân phối trong bài [Biến ngẫu nhiên]({{ '/vi/writing/probability/random-variable/' | relative_url }}).

Trong bài này, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất (probability space) và $$X_1,X_2,\ldots,X$$ là các biến ngẫu nhiên nhận giá trị thực (real-valued random variable) trên không gian đó, trừ khi ta chỉ xét phân phối của chúng. Ta viết $$\mathbb E[Y]=\int_\Omega Y\,d\mathbb P$$ khi kỳ vọng xác định. Hội tụ theo phân phối vẫn có nghĩa khi các biến được định nghĩa trên những không gian xác suất khác nhau.

## Hội tụ hầu chắc (almost sure convergence) {#almost-sure-convergence}

Đặt $$D_n=\lvert X_n-X\rvert$$. Mỗi $$D_n$$ là một biến ngẫu nhiên không âm.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ hầu chắc)</p>

Ta viết $$X_n\xrightarrow{\mathrm{a.s.}}X$$ nếu tồn tại một biến cố (event) $$G\in\mathcal F$$ có $$\mathbb P(G)=1$$ sao cho

$$
\forall\omega\in G,\quad \forall\varepsilon>0,\quad
\exists N=N(\omega,\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\qquad D_n(\omega)<\varepsilon.
$$

Tương đương, $$\mathbb P(\{\omega:X_n(\omega)\to X(\omega)\})=1$$.

</div>

Đây là hội tụ điểm (pointwise convergence) trên một biến cố có xác suất bằng một. Ta dùng cùng một tập $$G$$ cho mọi ngưỡng sai số, còn chỉ số $$N$$ có thể phụ thuộc vào cả kết quả $$\omega$$ và ngưỡng $$\varepsilon$$. Xem [Hội tụ điểm và hội tụ đều]({{ '/vi/writing/probability/normed-space/#pointwise-and-uniform-convergence' | relative_url }}).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn sai số phần đuôi cho Hội tụ hầu chắc)</p>

Đặt $$D_N^*=\sup_{n\ge N}D_n$$, cho phép giá trị $$+\infty$$. Các điều kiện sau tương đương.

1. $$X_n\xrightarrow{\mathrm{a.s.}}X$$.
2. $$D_N^*\downarrow0$$ a.s. khi $$N\to\infty$$.
3. Với mọi $$\varepsilon>0$$, $$\mathbb P(D_N^*>\varepsilon)\to0$$ khi $$N\to\infty$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mọi $$\varepsilon>0$$, ta có

$$
\{D_N^*>\varepsilon\}=\bigcup_{n\ge N}\{D_n>\varepsilon\}.
$$

Do đó, mỗi $$D_N^*$$ đều đo được. Dãy $$D_N^*(\omega)$$ không tăng theo $$N$$, nên giới hạn $$D^*=\inf_{N\ge1}D_N^*$$ cũng đo được.

Cố định $$\omega$$. Nếu $$D_n(\omega)\to0$$ thì với mỗi $$\varepsilon>0$$, từ một chỉ số nào đó trở đi, mọi sai số đều không vượt quá $$\varepsilon/2$$. Vì vậy, $$D_N^*(\omega)\le\varepsilon/2$$ khi $$N$$ đủ lớn. Ngược lại, từ $$0\le D_N(\omega)\le D_N^*(\omega)$$, nếu $$D_N^*(\omega)\to0$$ thì $$D_N(\omega)\to0$$. Do đó, tập hội tụ điểm chính là $$\{D^*=0\}$$.

Nếu $$D^*=0$$ a.s. thì với mọi $$\varepsilon>0$$, dãy biến cố $$\{D_N^*>\varepsilon\}$$ giảm dần và giao của chúng có xác suất bằng không. Thật vậy, trên $$\{D^*=0\}$$, sai số phần đuôi cuối cùng nhỏ hơn $$\varepsilon$$. Tính liên tục từ trên (continuity from above) của xác suất cho $$\mathbb P(D_N^*>\varepsilon)\to0$$.

Ngược lại, với mọi số nguyên dương $$j$$ và mọi $$N$$, ta có $$\{D^*>1/j\}\subseteq\{D_N^*>1/j\}$$. Nếu xác suất của biến cố ở vế phải tiến về không thì $$\mathbb P(D^*>1/j)=0$$ với mọi $$j$$. Vì $$\{D^*>0\}=\bigcup_{j\ge1}\{D^*>1/j\}$$, suy ra $$D^*=0$$ a.s.

</details>

Một điều kiện đủ là $$\sum_{n=1}^{\infty}\mathbb P(D_n>\varepsilon)<\infty$$ với mọi $$\varepsilon>0$$. Theo bất đẳng thức hợp,

$$
\mathbb P(D_N^*>\varepsilon)
\le\sum_{n\ge N}\mathbb P(D_n>\varepsilon)\longrightarrow0,
$$

nên ta áp dụng được tiêu chuẩn sai số phần đuôi. Đặc biệt, nếu $$\sum_n\mathbb E[D_n^p]<\infty$$ với một $$p\ge1$$ thì bất đẳng thức Markov (Markov's inequality) $$\mathbb P(D_n>\varepsilon)\le\varepsilon^{-p}\mathbb E[D_n^p]$$ cho thấy mỗi chuỗi xác suất trên đều hữu hạn.

## Hội tụ theo xác suất (Convergence in Probability) {#convergence-in-probability}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ theo xác suất)</p>

Ta viết $$X_n\xrightarrow{\mathbb P}X$$ nếu với mọi $$\varepsilon>0$$,

$$
\lim_{n\to\infty}\mathbb P(\lvert X_n-X\rvert>\varepsilon)=0.
$$

Tương đương, với mọi ngưỡng sai số $$\varepsilon>0$$ và ngưỡng xác suất $$\eta>0$$, tồn tại $$N=N(\varepsilon,\eta)$$ sao cho $$\mathbb P(D_n>\varepsilon)<\eta$$ với mọi $$n\ge N$$.

</div>

Với mỗi ngưỡng sai số cố định và mọi $$N$$, ta có $$0\le\mathbb P(D_N>\varepsilon)\le\mathbb P(D_N^*>\varepsilon)$$. Từ tiêu chuẩn sai số phần đuôi, suy ra

$$
X_n\xrightarrow{\mathrm{a.s.}}X\quad\Longrightarrow\quad X_n\xrightarrow{\mathbb P}X.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn sai số cắt ngọn)</p>

$$
X_n\xrightarrow{\mathbb P}X
\quad\Longleftrightarrow\quad
\mathbb E[\min\{1,D_n\}]\longrightarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$0<\delta<1$$. Trên biến cố $$\{D_n\le\delta\}$$, sai số sau khi cắt ngọn không vượt quá $$\delta$$. Trên $$\{D_n>\delta\}$$, nó không vượt quá $$1$$. Do đó,

$$
\mathbb E[\min\{1,D_n\}]\le\delta+\mathbb P(D_n>\delta).
$$

Nếu dãy hội tụ theo xác suất, giới hạn trên (limit superior) của kỳ vọng sai số cắt ngọn không vượt quá $$\delta$$ với mọi $$\delta$$ như trên. Cho $$\delta\downarrow0$$, ta được một chiều. Ngược lại, với mỗi $$\varepsilon>0$$, sai số cắt ngọn ít nhất bằng $$\min\{1,\varepsilon\}$$ mỗi khi $$D_n>\varepsilon$$. Vì vậy,

$$
\mathbb P(D_n>\varepsilon)
\le \frac{\mathbb E[\min\{1,D_n\}]}{\min\{1,\varepsilon\}}
\longrightarrow0.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn dãy con)</p>

Dãy $$X_n$$ hội tụ theo xác suất đến $$X$$ khi và chỉ khi mỗi dãy con đều có một dãy con nữa hội tụ a.s. đến $$X$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$X_n\xrightarrow{\mathbb P}X$$ và xét một dãy con bất kỳ $$(X_{m_k})$$. Chọn lần lượt $$k_j>k_{j-1}$$ sao cho $$\mathbb P(D_{m_{k_j}}>2^{-j})<2^{-j}$$. Có thể chọn như vậy vì xác suất ở mỗi ngưỡng cố định tiến về không dọc theo $$(m_k)$$. Với mỗi $$\varepsilon>0$$ cố định, chọn $$J$$ sao cho $$2^{-j}\le\varepsilon$$ với mọi $$j\ge J$$. Khi đó,

$$
\sum_{j\ge J}\mathbb P(D_{m_{k_j}}>\varepsilon)
\le \sum_{j\ge J}\mathbb P(D_{m_{k_j}}>2^{-j})
\le \sum_{j\ge J}2^{-j}<\infty.
$$

Áp dụng điều kiện đủ về tổng xác suất cho dãy $$(X_{m_{k_j}})$$, ta được hội tụ a.s.

Nếu dãy không hội tụ theo xác suất đến $$X$$ thì tồn tại $$\varepsilon,\eta>0$$ sao cho với mọi $$N$$ đều có một $$n\ge N$$ thỏa $$\mathbb P(D_n>\varepsilon)\ge\eta$$. Ta lần lượt chọn các chỉ số tăng nghiêm ngặt thỏa cận dưới này. Mọi dãy con trích tiếp vẫn thỏa cận đó. Nếu một trong các dãy con ấy hội tụ a.s. đến $$X$$, nó cũng hội tụ theo xác suất đến $$X$$, mâu thuẫn với cận dưới.

</details>

Giới hạn theo xác suất là duy nhất theo nghĩa a.s. Nếu $$X_n\xrightarrow{\mathbb P}X$$ và $$X_n\xrightarrow{\mathbb P}Y$$ thì bất đẳng thức tam giác (triangle inequality) cho

$$
\mathbb P(\lvert X-Y\rvert>\varepsilon)
\le \mathbb P(\lvert X-X_n\rvert>\varepsilon/2)
   +\mathbb P(\lvert X_n-Y\rvert>\varepsilon/2).
$$

Hai số hạng ở vế phải đều tiến về không. Lấy các ngưỡng $$\varepsilon=1/j$$ rồi hợp đếm được các biến cố tương ứng, suy ra $$\mathbb P(X\ne Y)=0$$.

### Tính ổn định qua phép biến đổi {#stability-under-transformations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Bảo toàn hội tụ qua ánh xạ liên tục)</p>

Cho $$g:\mathbb R^m\to\mathbb R$$ đo được Borel và liên tục tại $$\boldsymbol X=(X^{(1)},\ldots,X^{(m)})$$ a.s. Nếu mỗi tọa độ $$X_n^{(i)}\to X^{(i)}$$ a.s. thì $$g(\boldsymbol X_n)\to g(\boldsymbol X)$$ a.s. Nếu mỗi tọa độ hội tụ theo xác suất thì $$g(\boldsymbol X_n)\to g(\boldsymbol X)$$ theo xác suất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với hội tụ a.s., lấy giao hữu hạn của các biến cố hội tụ ở từng tọa độ với biến cố hàm liên tục (continuous function) tại $$\boldsymbol X$$. Giao này có xác suất bằng một. Tại mỗi kết quả trong giao, kết luận suy ra từ tính liên tục thông thường của hàm.

Với hội tụ theo xác suất, đặt $$D_n=\max_{1\le i\le m}\lvert X_n^{(i)}-X^{(i)}\rvert$$. Bất đẳng thức hợp cho

$$
\mathbb P(D_n>\varepsilon)\le\sum_{i=1}^m\mathbb P(\lvert X_n^{(i)}-X^{(i)}\rvert>\varepsilon)\to0.
$$

Từ mỗi dãy con, ta trích được một dãy con nữa mà trên đó $$D_n\to0$$ a.s. Tính liên tục cho hội tụ a.s. của các giá trị sau biến đổi trên dãy con này. Tiêu chuẩn dãy con cho thấy toàn bộ dãy sau biến đổi hội tụ theo xác suất.

</details>

Chọn $$g(x,y)=ax+by$$ hoặc $$g(x,y)=xy$$ để thấy tổ hợp tuyến tính và tích bảo toàn kiểu hội tụ tương ứng. Nếu $$\mathbb P(Y=0)=0$$, ta cũng có $$X_n/Y_n\to X/Y$$ theo cùng kiểu hội tụ. Khi xét thương, mở rộng $$g(x,y)=x/y$$ bằng một giá trị cố định bất kỳ tại $$y=0$$, để thương vẫn xác định ngay cả khi có $$Y_n=0$$.

### Biến nhận giá trị rời rạc {#discrete-valued-variables}

Nếu các biến cùng nhận giá trị trong một tập đếm được trang bị metric rời rạc (discrete metric) $$d(x,y)=\mathbf 1_{\{x\ne y\}}$$, thì biến cố $$\{d(X_n,X)>\varepsilon\}$$ trùng với $$\{X_n\ne X\}$$ khi $$0<\varepsilon<1$$. Do đó,

$$
\begin{aligned}
X_n\xrightarrow{\mathbb P}X
&\iff \mathbb P(X_n\ne X)\to0,\\
X_n\xrightarrow{\mathrm{a.s.}}X
&\iff \mathbb P\left(\bigcup_{N\ge1}\bigcap_{n\ge N}\{X_n=X\}\right)=1.
\end{aligned}
$$

Trong công thức thứ hai, biến cố ở vế phải gồm những kết quả mà từ một chỉ số nào đó trở đi, mọi giá trị của dãy đều bằng giá trị giới hạn. Điều này tương đương với khoảng cách rời rạc tiến về không, vì khoảng cách chỉ nhận giá trị không hoặc một. Cả hai tiêu chuẩn cũng áp dụng cho biến nhận giá trị nguyên với khoảng cách thông thường, vì hai số nguyên khác nhau cách nhau ít nhất một đơn vị.

### Biến ngẫu nhiên (random variable) trong không gian metric (metric space) {#random-variables-in-metric-spaces}

Với biến ngẫu nhiên nhận giá trị trong không gian metric khả ly (separable) $$(S,d)$$, ta dùng $$D_n=d(X_n,X)$$ thay cho trị tuyệt đối của sai số. Tiêu chuẩn sai số phần đuôi cho hội tụ a.s. và tiêu chuẩn dãy con cho hội tụ theo xác suất vẫn đúng vì các chứng minh chỉ dùng các sai số không âm $$D_n$$. Nếu hai metric trên $$S$$ sinh cùng một tôpô khả ly thì hội tụ a.s. theo hai metric là tương đương, vì chúng xác định cùng các dãy hội tụ tại từng kết quả. Hội tụ theo xác suất cũng tương đương theo hai metric, theo tiêu chuẩn dãy con áp dụng theo từng chiều.

## Hội tụ theo trung bình (Convergence in Mean) {#convergence-in-mean}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ theo trung bình bậc p)</p>

Với $$1\le p<\infty$$ và $$X_n,X\in L^p(\Omega,\mathcal F,\mathbb P)$$, ta viết $$X_n\xrightarrow{L^p}X$$ nếu

$$
\lVert X_n-X\rVert_p
=\bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{1/p}
\longrightarrow0.
$$

Trường hợp $$p=1$$ gọi là **hội tụ theo trung bình**, hay **hội tụ theo sai số tuyệt đối trung bình** (mean absolute convergence). Trường hợp $$p=2$$ gọi là **hội tụ theo trung bình bình phương** (mean square convergence).

</div>

Cụ thể, với mỗi $$\eta>0$$, tồn tại $$N$$ sao cho $$\mathbb E[D_n^p]<\eta^p$$ với mọi $$n\ge N$$. Đây là hội tụ theo chuẩn Lebesgue, trong đó các biến bằng nhau a.s. biểu diễn cùng một phần tử. Xem phần [Không gian hàm]({{ '/vi/writing/probability/normed-space/#function-space' | relative_url }}). Bất đẳng thức tam giác ngược cho

$$
\bigl\lvert\lVert X_n\rVert_p-\lVert X\rVert_p\bigr\rvert\le\lVert X_n-X\rVert_p.
$$

Do đó, chuẩn của dãy hội tụ về chuẩn của giới hạn. Nâng các chuẩn lên lũy thừa bậc $$p$$, ta được $$\mathbb E[\lvert X_n\rvert^p]\to\mathbb E[\lvert X\rvert^p]$$. Khi $$p=1$$, tính tuyến tính của kỳ vọng và bất đẳng thức tam giác đối với tích phân còn cho $$\lvert\mathbb E[X_n]-\mathbb E[X]\rvert\le\mathbb E[D_n]\to0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hội tụ theo chuẩn bậc thấp hơn và hội tụ theo xác suất)</p>

Với $$1\le q\le p<\infty$$, hội tụ trong $$L^p$$ kéo theo hội tụ trong $$L^q$$. Hội tụ trong $$L^p$$ cũng kéo theo hội tụ theo xác suất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$q<p$$, áp dụng bất đẳng thức Jensen (Jensen's inequality) cho hàm lõm $$t\mapsto t^{q/p}$$ đối với độ đo xác suất (probability measure) $$\mathbb P$$.

$$
\mathbb E[\lvert X_n-X\rvert^q]
=\mathbb E[(\lvert X_n-X\rvert^p)^{q/p}]
\le \bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{q/p}.
$$

Lấy căn bậc $$q$$, ta được $$\lVert X_n-X\rVert_q\le\lVert X_n-X\rVert_p$$. Khi $$q=p$$, hai vế bằng nhau. Để chứng minh hội tụ theo xác suất, dùng cận trên $$\lvert X_n-X\rvert^p/\varepsilon^p$$ cho hàm chỉ thị (indicator function) của biến cố $$\{\lvert X_n-X\rvert>\varepsilon\}$$. Lấy kỳ vọng, ta được bất đẳng thức Markov dưới dạng

$$
\mathbb P(\lvert X_n-X\rvert>\varepsilon)
\le \frac{\mathbb E[\lvert X_n-X\rvert^p]}{\varepsilon^p}
\longrightarrow0.
$$

</details>

Giả thiết khống chế bởi một biến khả tích theo lũy thừa cho phép suy ra hội tụ theo chuẩn. Cụ thể, nếu $$X_n\to X$$ a.s. và $$\lvert X_n\rvert\le G$$ a.s. với mọi $$n$$, trong đó $$G\in L^p$$, thì $$\lvert X\rvert\le G$$ a.s. và $$\lvert X_n-X\rvert^p\le 2^pG^p$$. Định lý hội tụ bị chặn trội (dominated convergence theorem) cho $$X_n\xrightarrow{L^p}X$$. Xem [Tích phân Lebesgue]({{ '/vi/writing/probability/lebesgue-integral/' | relative_url }}).

Nếu chỉ biết hội tụ theo xác suất, trước hết trích một dãy con hội tụ a.s. để suy ra $$\lvert X\rvert\le G$$ a.s. Nếu sai số theo chuẩn $$L^p$$ không tiến về không thì tồn tại một dãy con trên đó sai số bị chặn dưới bởi một hằng số dương. Tiêu chuẩn dãy con cho phép trích tiếp một dãy con hội tụ a.s. Áp dụng định lý hội tụ bị chặn trội, sai số $$L^p$$ trên dãy con sau cùng tiến về không, mâu thuẫn với cận dưới.

### Các phép toán và moment bậc hai {#operations-and-second-moments}

Bất đẳng thức Minkowski (Minkowski's inequality) cho $$af_n+bg_n\xrightarrow{L^p}af+bg$$ nếu $$f_n\xrightarrow{L^p}f$$ và $$g_n\xrightarrow{L^p}g$$. Ánh xạ $$g$$ Lipschitz trên toàn miền xác định, với hằng số $$L$$, cũng bảo toàn hội tụ trong $$L^p$$ vì $$\lVert g(X_n)-g(X)\rVert_p\le L\lVert X_n-X\rVert_p$$. Cả các biến sau khi áp dụng hàm và biến giới hạn đều thuộc $$L^p$$ nhờ cận $$\lvert g(x)\rvert\le\lvert g(0)\rvert+L\lvert x\rvert$$ và vì độ đo của toàn bộ không gian xác suất bằng một.

Nếu $$X_n\xrightarrow{L^2}X$$ và $$Y_n\xrightarrow{L^2}Y$$ thì tích hội tụ trong $$L^1$$. Thật vậy, phân rã hiệu thành $$X_nY_n-XY=(X_n-X)Y_n+X(Y_n-Y)$$ rồi áp dụng bất đẳng thức Cauchy–Schwarz (Cauchy–Schwarz inequality) cho từng số hạng.

$$
\mathbb E[\lvert X_nY_n-XY\rvert]
\le\lVert X_n-X\rVert_2\lVert Y_n\rVert_2
+\lVert X\rVert_2\lVert Y_n-Y\rVert_2
\longrightarrow0.
$$

Ở đây, $$\lVert Y_n\rVert_2$$ bị chặn vì hội tụ đến $$\lVert Y\rVert_2$$. Lấy kỳ vọng cho thấy moment hỗn hợp bậc hai hội tụ. Các kỳ vọng cũng hội tụ, vì hội tụ trong $$L^2$$ kéo theo hội tụ trong $$L^1$$. Do đó, $$\operatorname{Cov}(X_n,Y_n)\to\operatorname{Cov}(X,Y)$$. Chọn $$Y_n=X_n$$ cho kết quả hội tụ của phương sai (variance).

### Tính khả tích đều (uniform integrability) và hội tụ theo trung bình {#uniform-integrability-and-convergence-in-mean}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính khả tích đều)</p>

Một họ $$(Z_n)$$ gồm các biến ngẫu nhiên khả tích gọi là **khả tích đều** (uniformly integrable) nếu

$$
\lim_{K\to\infty}\sup_n\mathbb E[\lvert Z_n\rvert\,\mathbf 1_{\{\lvert Z_n\rvert>K\}}]=0.
$$

</div>

Cận trên đúng theo $$n$$ yêu cầu phần kỳ vọng nằm ngoài ngưỡng cắt nhỏ đồng đều trên cả họ. Chẳng hạn, nếu $$\sup_n\mathbb E[\lvert X_n\rvert^q]<\infty$$ với một $$q>p\ge1$$ thì họ $$(\lvert X_n\rvert^p)$$ khả tích đều. Thật vậy, trên biến cố $$\{\lvert X_n\rvert>K\}$$, ta có $$\lvert X_n\rvert^p\le K^{p-q}\lvert X_n\rvert^q$$. Do đó,

$$
\sup_n\mathbb E\left[\lvert X_n\rvert^p\mathbf 1_{\{\lvert X_n\rvert>K\}}\right]
\le K^{p-q}\sup_n\mathbb E[\lvert X_n\rvert^q]
\longrightarrow0\qquad(K\to\infty).
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tiêu chuẩn khả tích đều cho hội tụ theo trung bình)</p>

Giả sử $$X_n\xrightarrow{\mathbb P}X$$ và $$X_n\in L^p$$ với mọi $$n$$, trong đó $$1\le p<\infty$$. Khi đó,

$$
X_n\xrightarrow{L^p}X
\quad\Longleftrightarrow\quad
(\lvert X_n\rvert^p)_{n\ge1}\text{ khả tích đều}.
$$

Đặc biệt, nếu họ $$(X_n)$$ khả tích đều và dãy hội tụ theo xác suất thì dãy hội tụ theo trung bình và $$\mathbb E[X_n]\to\mathbb E[X]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử họ $$\bigl(\lvert X_n\rvert^p\bigr)$$ khả tích đều. Ta chặn $$\sup_n\mathbb E[\lvert X_n\rvert^p]$$ bằng cách chọn một ngưỡng sao cho phần kỳ vọng ở đuôi bị chặn đều, còn phần dưới ngưỡng không vượt quá chính ngưỡng đó. Trích một dãy con hội tụ a.s. rồi áp dụng bổ đề Fatou (Fatou's lemma), ta có $$X\in L^p$$. Đặt hàm cắt ngọn $$T_K(x)=\max(-K,\min(x,K))$$. Bất đẳng thức Minkowski cho

$$
\lVert X_n-X\rVert_p
\le \lVert X_n-T_K(X_n)\rVert_p
+\lVert T_K(X_n)-T_K(X)\rVert_p
+\lVert T_K(X)-X\rVert_p.
$$

Lũy thừa bậc $$p$$ của chuẩn thứ nhất và thứ ba được chặn bởi phần đuôi moment bậc $$p$$ tương ứng trên ngưỡng $$K$$. Giữ $$K$$ cố định và đặt $$W_n=\lvert T_K(X_n)-T_K(X)\rvert$$. Tính liên tục của hàm cắt ngọn cho $$W_n\to0$$ theo xác suất, đồng thời $$0\le W_n\le2K$$. Với mọi $$\delta>0$$,

$$
\mathbb E[W_n^p]\le\delta^p+(2K)^p\mathbb P(W_n>\delta).
$$

Cho $$n\to\infty$$ rồi $$\delta\downarrow0$$ để suy ra chuẩn ở số hạng giữa tiến về không. Cuối cùng, cho $$K\to\infty$$. Số hạng đầu nhỏ đều theo $$n$$ nhờ tính khả tích đều, còn số hạng cuối tiến về không vì $$X\in L^p$$.

Ngược lại, giả sử $$X_n\to X$$ trong $$L^p$$. Trên $$\{\lvert X_n\rvert>K,\ \lvert X\rvert\le K/2\}$$, bất đẳng thức tam giác cho $$\lvert X_n\rvert\le2\lvert X_n-X\rvert$$. Trên $$\{\lvert X\rvert>K/2\}$$, dùng cận $$\lvert X_n\rvert^p\le2^{p-1}(\lvert X_n-X\rvert^p+\lvert X\rvert^p)$$. Tách biến cố theo hai trường hợp, ta được

$$
\mathbb E[\lvert X_n\rvert^p\mathbf 1_{\{\lvert X_n\rvert>K\}}]
\le 2^p\mathbb E[\lvert X_n-X\rvert^p]
+2^p\mathbb E[\lvert X\rvert^p\mathbf 1_{\{\lvert X\rvert>K/2\}}].
$$

Số hạng thứ nhất nhỏ đều với mọi $$n$$ đủ lớn, còn số hạng thứ hai tiến về không khi $$K$$ tăng. Với hữu hạn biến $$X_n$$ còn lại, phần đuôi moment bậc $$p$$ của từng biến đều tiến về không. Vì vậy, cận trên đúng của các phần đuôi tiến về không.

</details>

## Hội tụ theo phân phối (Convergence in Distribution) {#convergence-in-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ theo phân phối)</p>

Gọi $$F_n(x)=\mathbb P(X_n\le x)$$ và $$F(x)=\mathbb P(X\le x)$$ là các hàm phân phối tích lũy (cumulative distribution function, CDF), tính theo độ đo xác suất của từng biến. Ta viết $$X_n\xrightarrow{d}X$$ nếu điều kiện sau được thỏa mãn.

$$
F_n(x)\longrightarrow F(x)\qquad
\forall x\in\{t\in\mathbb R:\mathbb P(X=t)=0\}.
$$

Do $$F$$ liên tục phải và có bước nhảy $$F(x)-F(x^-)=\mathbb P(X=x)$$ tại $$x$$, điều kiện về $$\mathbb P(X=x)$$ chọn đúng các điểm liên tục của $$F$$.

</div>

Đây chính là hội tụ yếu của các phân phối $$\mu_{X_n}$$ đến $$\mu_X$$. Giả sử $$F$$ và $$H$$ đều là CDF giới hạn. Tại mỗi điểm liên tục chung $$t$$, cùng một dãy số $$F_n(t)$$ hội tụ đến cả $$F(t)$$ lẫn $$H(t)$$, nên hai giá trị này bằng nhau. Mỗi CDF chỉ có nhiều nhất đếm được điểm gián đoạn vì nó không giảm. Do đó, với mọi $$x$$, ta chọn được một dãy điểm liên tục chung $$t_j\downarrow x$$. Tính liên tục phải cho $$F(x)=\lim_j F(t_j)=\lim_j H(t_j)=H(x)$$. Vậy phân phối giới hạn là duy nhất.

Điều kiện liên tục có ý nghĩa ngay cả với các biến hằng. Nếu $$X_n=1/n$$ và $$X=0$$ thì $$F_{X_n}(x)\to F_X(x)$$ tại mọi $$x\ne0$$. Tuy nhiên, tại điểm nhảy $$0$$, ta có $$F_{X_n}(0)=0$$ với mọi $$n$$, trong khi $$F_X(0)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Từ hội tụ theo xác suất đến hội tụ theo phân phối)</p>

Nếu $$X_n\xrightarrow{\mathbb P}X$$ thì $$X_n\xrightarrow{d}X$$. Khi giới hạn là hằng số $$c\in\mathbb R$$, điều ngược lại cũng đúng. Cụ thể, $$X_n\xrightarrow{d}c$$ kéo theo $$X_n\xrightarrow{\mathbb P}c$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định một điểm liên tục $$x$$ của $$F$$ và ngưỡng $$\delta>0$$. Nếu $$X\le x-\delta$$ và $$D_n\le\delta$$ thì $$X_n\le X+\delta\le x$$. Nếu $$X_n\le x$$ và $$D_n\le\delta$$ thì $$X\le X_n+\delta\le x+\delta$$. Hai nhận xét này cho các bao hàm biến cố

$$
\{X\le x-\delta\}\cap\{D_n\le\delta\}
\subseteq\{X_n\le x\}
\subseteq\{X\le x+\delta\}\cup\{D_n>\delta\}.
$$

Lấy xác suất và đặt $$r_n=\mathbb P(D_n>\delta)$$, ta có

$$
F(x-\delta)-r_n\le F_n(x)\le F(x+\delta)+r_n.
$$

Giữ $$\delta>0$$ cố định. Hội tụ theo xác suất cho $$r_n\to0$$, nên

$$
F(x-\delta)
\le\liminf_{n\to\infty}F_n(x)
\le\limsup_{n\to\infty}F_n(x)
\le F(x+\delta).
$$

Cho $$\delta\downarrow0$$. Do tính liên tục tại $$x$$, hai cận ngoài cùng tiến đến $$F(x)$$. Từ đó suy ra hội tụ của CDF tại điểm đang xét.

Khi giới hạn là hằng số $$c$$, hai điểm $$c-\varepsilon$$ và $$c+\varepsilon$$ đều là điểm liên tục của CDF giới hạn. Do đó,

$$
\mathbb P(\lvert X_n-c\rvert>\varepsilon)
\le F_{X_n}(c-\varepsilon)+1-F_{X_n}(c+\varepsilon)
\longrightarrow 0+1-1=0.
$$

</details>

### Biểu diễn Skorokhod (Skorokhod representation) trên đường thẳng thực {#skorokhod-representation-on-the-real-line}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Biểu diễn Skorokhod)</p>

Nếu $$X_n\xrightarrow{d}X$$ thì tồn tại các biến $$Y_n,Y$$ trên cùng một không gian xác suất sao cho $$Y_n\stackrel d=X_n$$, $$Y\stackrel d=X$$ và $$Y_n\xrightarrow{\mathrm{a.s.}}Y$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với CDF $$H$$, định nghĩa phân vị suy rộng $$Q_H(u)=\inf\{x:H(x)\ge u\}$$ khi $$0<u<1$$. Giới hạn của $$H$$ ở hai đầu bảo đảm cận dưới đúng này là một số hữu hạn. Tính không giảm và tính liên tục phải cho $$Q_H(u)\le x$$ khi và chỉ khi $$u\le H(x)$$. Vì vậy, nếu $$U$$ có phân phối đều trên $$(0,1)$$ thì $$Q_H(U)$$ có CDF $$H$$.

Viết $$Q=Q_F$$ và $$Q_n=Q_{F_n}$$, trong đó $$F$$ và $$F_n$$ lần lượt là CDF của $$X$$ và $$X_n$$. Cố định $$u\in(0,1)$$ và chọn một điểm liên tục $$a$$ của $$F$$ ở bên trái $$Q(u)$$. Khi đó $$F(a)<u$$, nên từ một chỉ số nào đó trở đi, $$F_n(a)<u$$ và do đó $$Q_n(u)>a$$. Cho $$a\uparrow Q(u)$$ qua các điểm liên tục, ta được $$\liminf_n Q_n(u)\ge Q(u)$$.

Với $$u<v<1$$, chọn một điểm liên tục $$b$$ của $$F$$ ở bên phải $$Q(v)$$. Khi đó, $$F(b)\ge v>u$$, nên từ một chỉ số nào đó trở đi, $$F_n(b)>u$$ và $$Q_n(u)\le b$$. Cho $$b\downarrow Q(v)$$ qua các điểm liên tục, ta có $$\limsup_n Q_n(u)\le Q(v)$$. Nếu $$Q$$ liên tục tại $$u$$, cho $$v\downarrow u$$ để thu được $$Q_n(u)\to Q(u)$$.

Hàm không giảm $$Q$$ có nhiều nhất đếm được điểm gián đoạn. Xác suất để $$U$$ thuộc tập này bằng không. Đặt $$Y_n=Q_n(U)$$ và $$Y=Q(U)$$. Các biến này có đúng phân phối yêu cầu và hội tụ a.s.

</details>

Phép biểu diễn bảo toàn phân phối của từng biến khi dựng dãy mới trên một không gian xác suất chung. Việc **các biến ban đầu** có hội tụ a.s. hay không vẫn phụ thuộc vào cách chúng được xác định đồng thời.

### Các tiêu chuẩn tương đương cho hội tụ yếu (weak convergence) {#equivalent-tests-for-weak-convergence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tiêu chuẩn Portmanteau trên đường thẳng thực)</p>

Gọi $$\mu_n,\mu$$ lần lượt là phân phối của $$X_n,X$$. Mỗi điều kiện sau đều tương đương với $$X_n\xrightarrow{d}X$$.

1. $$\mathbb E[g(X_n)]\to\mathbb E[g(X)]$$ với mọi hàm liên tục bị chặn $$g:\mathbb R\to\mathbb R$$.
2. $$\limsup_n\mu_n(C)\le\mu(C)$$ với mọi tập đóng (closed set) $$C$$.
3. $$\liminf_n\mu_n(G)\ge\mu(G)$$ với mọi tập mở (open set) $$G$$.
4. $$\mu_n(A)\to\mu(A)$$ với mọi tập Borel (Borel set) $$A$$ thỏa $$\mu(\partial A)=0$$, trong đó $$\partial A$$ là biên của $$A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử có hội tụ theo phân phối. Dùng biểu diễn Skorokhod, chọn các biến $$Y_n,Y$$ có phân phối tương ứng với $$X_n,X$$ và thỏa $$Y_n\to Y$$ a.s. Với hàm liên tục bị chặn $$g$$, ta có $$g(Y_n)\to g(Y)$$ a.s. Định lý hội tụ bị chặn trội cho điều kiện 1, vì các biến được dựng lại có đúng các phân phối ban đầu.

Với tập đóng $$C$$, nếu $$Y\notin C$$ thì $$Y_n\notin C$$ từ một chỉ số nào đó trở đi. Do đó, $$\limsup_n\mathbf 1_{\{Y_n\in C\}}\le\mathbf 1_{\{Y\in C\}}$$ a.s. Áp dụng bổ đề Fatou cho các hàm chỉ thị của biến cố bù, ta được điều kiện 2. Lấy phần bù cho điều kiện 3. Để được điều kiện 4, áp dụng hai cận cho $$A^\circ\subseteq A\subseteq\overline A$$. Khi $$\mu(\partial A)=0$$, phần trong (interior) và bao đóng (closure) của tập đều có xác suất $$\mu(A)$$.

Ở chiều ngược lại, gọi $$F_n,F$$ là các CDF và cố định một điểm liên tục $$x$$ của $$F$$. Điều kiện 2 cho cận trên khi áp dụng cho $$(-\infty,x]$$. Điều kiện 3 cho cận dưới khi áp dụng cho $$(-\infty,x)$$. Hai điều kiện kéo theo nhau qua phép lấy phần bù, và hai cận đều bằng $$F(x)$$. Điều kiện 4 trực tiếp cho $$F_n(x)\to F(x)$$ vì $$\mu(\{x\})=0$$.

Để thấy điều kiện 1 cũng kéo theo hội tụ của CDF, đặt $$g_{x,\delta}(y)=1$$ khi $$y\le x$$, bằng $$0$$ khi $$y\ge x+\delta$$, và cho hàm giảm tuyến tính giữa hai ngưỡng. Khi đó,

$$
g_{x-\delta,\delta}(y)\le\mathbf 1_{\{y\le x\}}\le g_{x,\delta}(y).
$$

Lấy kỳ vọng theo $$\mu_n$$ rồi áp dụng điều kiện 1 cho hai hàm chặn, ta được $$F(x-\delta)\le\liminf_n F_n(x)\le\limsup_n F_n(x)\le F(x+\delta)$$. Cho $$\delta\downarrow0$$ để suy ra hội tụ của CDF.

</details>

Các hàm chặn vừa dùng đều bị chặn và Lipschitz, nên chỉ kiểm tra điều kiện 1 trên lớp hàm đó là đủ. Điều kiện 4 cũng cho $$\mathbb P(a<X_n\le b)\to\mathbb P(a<X\le b)$$ mỗi khi $$\mathbb P(X=a)=\mathbb P(X=b)=0$$.

### Định lý ánh xạ liên tục (continuous mapping theorem) và định lý Slutsky (Slutsky's theorem) {#continuous-mapping-and-slutskys-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ liên tục bảo toàn hội tụ theo phân phối)</p>

Nếu $$X_n\xrightarrow{d}X$$ và $$g:\mathbb R\to\mathbb R$$ đo được Borel, liên tục tại $$X$$ a.s., thì $$g(X_n)\xrightarrow{d}g(X)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Dùng biểu diễn Skorokhod, chọn các biến $$Y_n,Y$$ có phân phối tương ứng với $$X_n,X$$ và thỏa $$Y_n\to Y$$ a.s. Phân phối của $$Y$$ bằng phân phối của $$X$$, nên $$g$$ liên tục tại $$Y$$ a.s. Do đó, $$g(Y_n)\to g(Y)$$ a.s. và vì vậy cũng hội tụ theo phân phối. Các biến sau biến đổi có cùng phân phối tương ứng với $$g(X_n)$$ và $$g(X)$$, nên kết luận đúng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Slutsky)</p>

Giả sử $$X_n\xrightarrow{d}X$$ và $$Z_n\xrightarrow{\mathbb P}c$$, trong đó $$c$$ là hằng số và mỗi cặp $$(X_n,Z_n)$$ được định nghĩa trên cùng một không gian xác suất. Khi đó,

$$
X_n+Z_n\xrightarrow{d}X+c,\qquad
X_n Z_n\xrightarrow{d}cX.
$$

Nếu $$c\ne0$$ thì $$X_n/Z_n\xrightarrow{d}X/c$$, với quy ước lấy một giá trị cố định bất kỳ cho thương trên biến cố $$\{Z_n=0\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trước hết, nếu $$A_n\xrightarrow{d}A$$ và $$\lvert B_n-A_n\rvert\to0$$ theo xác suất thì $$B_n\xrightarrow{d}A$$. Thật vậy, với mỗi hàm Lipschitz bị chặn $$g$$ có hằng số Lipschitz (Lipschitz constant) $$L$$, xét riêng biến cố $$\lvert B_n-A_n\rvert\le\delta$$ và phần bù của nó. Ta được

$$
\bigl\lvert\mathbb E[g(B_n)]-\mathbb E[g(A_n)]\bigr\rvert
\le L\delta+2\lVert g\rVert_{\mathrm{sup}}\mathbb P(\lvert B_n-A_n\rvert>\delta).
$$

Cho $$n\to\infty$$ rồi $$\delta\downarrow0$$, sau đó áp dụng tiêu chuẩn bằng các hàm Lipschitz bị chặn. Đối với tổng, áp dụng nhận xét này cho $$A_n=X_n+c$$ và $$B_n=X_n+Z_n$$.

Đối với tích, chọn $$R>0$$ sao cho $$-R$$ và $$R$$ đều là điểm liên tục của CDF của $$X$$. Với $$\varepsilon>0$$,

$$
\mathbb P(\lvert X_n(Z_n-c)\rvert>\varepsilon)
\le\mathbb P(\lvert X_n\rvert>R)+\mathbb P(\lvert Z_n-c\rvert>\varepsilon/R).
$$

Số hạng thứ hai tiến về không. Giới hạn trên của số hạng thứ nhất không vượt quá $$F_X(-R)+1-F_X(R)$$. Cho $$R\to\infty$$ qua các giá trị đã chọn, cận này cũng tiến về không. Vì vậy, $$X_nZ_n-cX_n\to0$$ theo xác suất. Mặt khác, $$cX_n\xrightarrow{d}cX$$ theo định lý ánh xạ liên tục. Áp dụng nhận xét ở đầu chứng minh để có kết quả cho tích.

Đối với thương, $$Z_n\xrightarrow{\mathbb P}c\ne0$$ cho $$1/Z_n\xrightarrow{\mathbb P}1/c$$ theo quy tắc biến đổi đối với hội tụ theo xác suất, với một quy ước giá trị tại không. Sau đó áp dụng kết quả cho tích. Mọi lựa chọn giá trị cố định khác cho thương chỉ tạo ra sai khác trên $$\{Z_n=0\}$$, biến cố có xác suất tiến về không.

</details>

Một hệ quả là $$a_n+b_nX_n\xrightarrow{d}a+bX$$ nếu các hằng số thực thỏa $$a_n\to a$$ và $$b_n\to b$$. Nếu cả hai giới hạn đều là biến ngẫu nhiên không hằng, hội tụ của từng phân phối biên (marginal distribution) chưa xác định được phân phối đồng thời (joint distribution). Chẳng hạn, lấy biến Bernoulli cân đối $$B$$, đặt $$X_n=B$$ với mọi $$n$$ và cho $$Z_n$$ nhận luân phiên $$B$$ và $$1-B$$. Cả hai phân phối biên đều cố định theo chỉ số, nhưng phân phối của $$X_n+Z_n$$ luân phiên giữa phân phối của $$2B$$ và phân phối tập trung tại $$1$$.

### Hội tụ đồng thời (joint convergence) {#joint-convergence}

Trên một không gian metric, có thể định nghĩa hội tụ yếu của các phân phối qua sự hội tụ của kỳ vọng đối với mọi hàm kiểm tra liên tục bị chặn. Cụ thể, nếu $$(X_n,Z_n)\xrightarrow{d}(X,Z)$$ thì với mọi hàm liên tục $$g:\mathbb R^2\to\mathbb R$$, ta có $$g(X_n,Z_n)\xrightarrow{d}g(X,Z)$$. Thật vậy, với mỗi hàm liên tục bị chặn $$h:\mathbb R\to\mathbb R$$, hợp thành $$h\circ g$$ là một hàm liên tục bị chặn trên $$\mathbb R^2$$, nên các kỳ vọng tương ứng hội tụ. Áp dụng tiêu chuẩn một chiều cho các biến sau phép biến đổi, ta được kết luận. Chọn các phép chiếu để thu được hội tụ của từng phân phối biên. Chọn $$(x,z)\mapsto x+z$$ hoặc $$(x,z)\mapsto xz$$ để thu được hội tụ của tổng hoặc tích.

### Hội tụ của các mật độ {#convergence-of-densities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Scheffé cho các mật độ xác suất)</p>

Giả sử $$\mu_n,\mu$$ có các mật độ $$f_n,f$$ theo cùng một độ đo $$\nu$$. Nếu $$f_n\to f$$ ngoài một tập có độ đo $$\nu$$ bằng không thì

$$
\int\lvert f_n-f\rvert\,d\nu\longrightarrow0,
\qquad
\sup_A\lvert\mu_n(A)-\mu(A)\rvert\longrightarrow0,
$$

trong đó cận trên đúng lấy theo mọi tập đo được (measurable set). Đặc biệt, trên $$\mathbb R$$, các phân phối hội tụ yếu.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ta có $$\min(f_n,f)\to f$$ ngoài một tập có độ đo $$\nu$$ bằng không và $$0\le\min(f_n,f)\le f$$. Theo định lý hội tụ bị chặn trội,

$$
\int\lvert f_n-f\rvert\,d\nu
=2-2\int\min(f_n,f)\,d\nu
\longrightarrow0.
$$

Vì $$\int(f_n-f)\,d\nu=0$$, phần dương (positive part) và phần âm (negative part) của $$f_n-f$$ có tích phân bằng nhau. Do đó, trị tuyệt đối của hiệu xác suất trên bất kỳ tập $$A$$ nào không vượt quá giá trị tích phân chung này. Chọn $$A=\{f_n>f\}$$ thì đạt dấu bằng. Vì vậy,

$$
\sup_A\lvert\mu_n(A)-\mu(A)\rvert
=\tfrac12\int\lvert f_n-f\rvert\,d\nu\longrightarrow0.
$$

Đây là hội tụ theo biến phân toàn phần. Trên $$\mathbb R$$, kết quả đặc biệt cho sự hội tụ của xác suất trên các nửa đường thẳng xác định CDF.

</details>

Hội tụ yếu có thể xảy ra mà xác suất của một số tập Borel không hội tụ. Chẳng hạn, cho $$X_n$$ có phân phối đều trên $$\{1/n,\ldots,n/n\}$$ và $$X$$ có phân phối đều trên $$[0,1]$$. Với $$0\le x<1$$, CDF của $$X_n$$ là $$\lfloor nx\rfloor/n$$, tiến đến $$x$$. Do đó, $$X_n\xrightarrow{d}X$$, nhưng $$\mathbb P(X_n\in\mathbb Q)=1$$ còn $$\mathbb P(X\in\mathbb Q)=0$$. Biên của $$\mathbb Q$$ là toàn bộ $$\mathbb R$$, nên tập số hữu tỉ không phải là tập liên tục của phân phối giới hạn.

### Phân phối nhận giá trị nguyên và giới hạn Poisson {#integer-valued-laws-and-the-poisson-limit}

Nếu $$X_n$$ và $$X$$ nhận giá trị nguyên, hội tụ theo phân phối tương đương với $$\mathbb P(X_n=k)\to\mathbb P(X=k)$$ tại mỗi số nguyên $$k$$. Ở chiều thuận, áp dụng tiêu chuẩn tập liên tục cho $$(k-1/2,k+1/2]$$. Ở chiều ngược lại, xem các xác suất điểm là mật độ trên $$\mathbb Z$$ theo độ đo đếm (counting measure) và áp dụng định lý Scheffé. Như vậy, hội tụ tại từng xác suất điểm còn kéo theo hội tụ của xác suất trên mọi tập con của các số nguyên, đồng đều theo tập được chọn.

Chẳng hạn, cho $$X_n\sim\operatorname{Bin}(n,p_n)$$ với $$np_n\to\lambda>0$$. Cố định một số nguyên $$k\ge0$$. Với $$n$$ đủ lớn,

$$
\begin{aligned}
\mathbb P(X_n=k)
&=\frac{(np_n)^k}{k!}
\left(\prod_{j=0}^{k-1}\left(1-\frac jn\right)\right)
(1-p_n)^n(1-p_n)^{-k} \longrightarrow \frac{\lambda^k}{k!}e^{-\lambda}.
\end{aligned}
$$

Tích hữu hạn và thừa số cuối cùng tiến đến $$1$$. Vì $$p_n\to0$$ và $$np_n\to\lambda$$, ta có $$n\log(1-p_n)\to-\lambda$$, từ đó xác định giới hạn của thừa số mũ. Các giá trị giới hạn là xác suất điểm của phân phối Poisson. Theo tiêu chuẩn vừa chứng minh, $$X_n\xrightarrow{d}\operatorname{Pois}(\lambda)$$.

## Các quan hệ kéo theo và phản ví dụ {#implications-and-counterexamples}

$$
\begin{array}{ccccc}
X_n\xrightarrow{\mathrm{a.s.}} X & \Longrightarrow & X_n\xrightarrow{\mathbb P} X & \Longrightarrow & X_n\xrightarrow{d}X\\
&&\Uparrow\\
&&X_n\xrightarrow{L^p}X
\end{array}
$$

Nói chung, hội tụ a.s. và hội tụ trong $$L^p$$ không kéo theo nhau theo cả hai chiều. Các ví dụ sau chỉ ra những chiều đảo không đúng và cho thấy sai số có thể thay đổi ra sao dù dãy hội tụ theo một nghĩa nhất định.

### Hội tụ hầu chắc với sai số trung bình không triệt tiêu {#almost-surely-with-a-persistent-mean-error}

Xét $$\Omega=(0,1]$$ với độ đo xác suất Lebesgue và đặt $$X_n(\omega)=n\mathbf 1_{(0,1/n]}(\omega)$$. Tại mỗi $$\omega>0$$ cố định, từ một chỉ số nào đó trở đi ta có $$1/n<\omega$$, nên $$X_n(\omega)=0$$ từ đó về sau. Mặt khác,

$$
\mathbb E[\lvert X_n\rvert]=n\cdot\frac1n=1,
\qquad
\mathbb E[\lvert X_n\rvert^p]=n^{p-1}.
$$

Biến cố có sai số ngày càng hiếm, nhưng sai số trên chính biến cố đó lại tăng. Dãy hội tụ về không a.s. và theo xác suất, nhưng không hội tụ về không trong $$L^p$$ với bất kỳ $$p\ge1$$ nào.

Trong ví dụ này, $$\sup_n\mathbb E[\lvert X_n\rvert]=1$$ nhưng họ không khả tích đều. Thật vậy, với mọi $$K>0$$, chọn $$n>K$$ thì $$\mathbb E[\lvert X_n\rvert\mathbf 1_{\{\lvert X_n\rvert>K\}}]=1$$. Ví dụ cũng cho thấy hội tụ theo phân phối vẫn có thể xảy ra khi kỳ vọng của dãy không hội tụ đến kỳ vọng của giới hạn.

Nếu thay chiều cao của hàm chỉ thị bằng $$\sqrt n$$, sai số tuyệt đối trung bình là $$1/\sqrt n$$ và tiến về không. Trong khi đó, sai số bình phương trung bình luôn bằng $$1$$. Vậy hội tụ theo trung bình không nhất thiết kéo theo hội tụ theo trung bình bình phương.

### Hội tụ trong mọi chuẩn lũy thừa hữu hạn nhưng không hội tụ a.s. {#in-every-finite-mean-with-infinitely-many-errors}

Với mỗi $$k\ge0$$, chia $$[0,1)$$ thành $$2^k$$ khoảng

$$
I_{k,j}=[j2^{-k},(j+1)2^{-k}),\qquad 0\le j<2^k.
$$

Trên $$[0,1)$$ với độ đo xác suất Lebesgue, đặt $$X_{2^k+j}=\mathbf 1_{I_{k,j}}$$. Với mỗi kết quả cố định, đúng một hàm chỉ thị trong mỗi khối nhận giá trị $$1$$. Khi $$n=2^k+j$$, ta có $$\mathbb E[\lvert X_n\rvert^p]=2^{-k}\to0$$ với mọi $$p\ge1$$ hữu hạn. Tuy nhiên, tại mỗi kết quả đều có một sai số bằng $$1$$ trong từng khối, và trong mỗi khối với $$k\ge1$$ cũng có một số hạng bằng không. Dãy hội tụ về không trong mọi $$L^p$$ hữu hạn và theo xác suất, nhưng dao động tại mọi kết quả nên không hội tụ a.s.

### Cùng phân phối nhưng nhận giá trị khác nhau tại mọi kết quả {#same-distribution-different-values-at-every-outcome}

Cho $$B$$ nhận hai giá trị $$0$$ và $$1$$ với cùng xác suất $$1/2$$. Đặt $$X_n=B$$ với mọi $$n$$ và $$X=1-B$$. Mọi $$X_n$$ có cùng CDF với $$X$$, nên $$X_n\xrightarrow{d}X$$. Trên không gian xác suất chung, $$\lvert X_n-X\rvert=1$$ tại mọi kết quả, do đó $$\mathbb P(\lvert X_n-X\rvert>1/2)=1$$ với mọi $$n$$. Hai kỳ vọng trong ví dụ này cũng bằng nhau.

## Ví dụ về trung bình mẫu (sample mean) {#example--the-sample-mean}

Cho $$Y_1,Y_2,\ldots$$ độc lập và cùng phân phối (independent and identically distributed, IID) với kỳ vọng $$m$$ và phương sai hữu hạn $$\sigma^2$$. Đặt $$\overline Y_n=n^{-1}\sum_{i=1}^n Y_i$$. Khi đó, $$\mathbb E[\overline Y_n]=m$$. Do tính độc lập (independence), các hiệp phương sai (covariance) giữa hai số hạng khác nhau bằng không, nên

$$
\begin{aligned}
\mathbb E[(\overline Y_n-m)^2]
&=\operatorname{Var}(\overline Y_n)\\
&=\frac{1}{n^2}\sum_{i=1}^{n}\operatorname{Var}(Y_i)\\
&=\frac{\sigma^2}{n}\longrightarrow0.
\end{aligned}
$$

Vậy $$\overline Y_n\xrightarrow{L^2}m$$. Điều này kéo theo $$\overline Y_n\xrightarrow{\mathbb P}m$$, là kết luận của luật số lớn yếu (weak law of large numbers) trong trường hợp phương sai hữu hạn. Luật số lớn mạnh (strong law of large numbers) cho hội tụ a.s. Khi $$\sigma>0$$, định lý giới hạn trung tâm (central limit theorem) mô tả phân phối của sai số sau khi đổi tỉ lệ. Cụ thể, $$\sqrt n(\overline Y_n-m)/\sigma$$ hội tụ theo phân phối đến phân phối chuẩn (normal distribution) tắc.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
