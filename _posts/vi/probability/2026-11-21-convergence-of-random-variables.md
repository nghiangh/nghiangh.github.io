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

Một dãy [biến ngẫu nhiên]{{ '/vi/writing/probability/random-variable/' | relative_url }} có thể hội tụ theo nhiều nghĩa. Hội tụ hầu chắc chắn xét dãy tại từng kết quả sơ cấp. Hội tụ theo xác suất xét xác suất xảy ra sai lệch tại chỉ số $$n$$. Hội tụ theo trung bình đo độ lớn của sai lệch, còn hội tụ theo phân phối so sánh các phân phối của các biến. Việc phân biệt những dạng hội tụ này cho biết ta có thể áp dụng lập luận giới hạn nào.

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất và $$X_1,X_2,\ldots,X$$ là các biến ngẫu nhiên giá trị thực trên không gian đó, trừ khi ta chỉ xét phân phối của chúng. Viết $$\mathbb E[Y]=\int_\Omega Y\,d\mathbb P$$ mỗi khi kỳ vọng được xác định. Hội tụ theo phân phối cũng có nghĩa khi các biến được định nghĩa trên những không gian xác suất khác nhau.

## Hội tụ hầu chắc chắn {#almost-sure-convergence}

Đặt $$D_n=\lvert X_n-X\rvert$$. Mỗi $$D_n$$ là một hàm đo không âm.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ hầu chắc chắn)</p>

Viết $$X_n\xrightarrow{\mathrm{a.s.}}X$$ nếu có một bộ $$G\in\mathcal F$$ với $$\mathbb P(G)=1$$ như vậy

$$
\forall\omega\in G,\quad \forall\varepsilon>0,\quad
\exists N=N(\omega,\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\qquad D_n(\omega)<\varepsilon.
$$

Tương đương với $$\mathbb P(\{\omega:X_n(\omega)\to X(\omega)\})=1$$.

</div>

Đây là [Sự hội tụ theo chiều điểm]({{ '/vi/writing/probability/normed-space/#pointwise-and-uniform-convergence' | relative_url }}) trên một tập hợp xác suất 1. Đặc biệt, $$G$$ hoạt động cho tất cả các dung nạp, trong khi chỉ số $$N$$ có thể phụ thuộc vào cả $$\omega$$ và $$\varepsilon$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nguyên tắc đuôi cho sự hội tụ hầu chắc chắn)</p>

Viết $$D_N^*=\sup_{n\ge N}D_n$$, cho phép giá trị $$+\infty$$. Sau đó các điều sau đây là tương đương:

1. $$X_n\xrightarrow{\mathrm{a.s.}}X$$.
2. $$D_N^*\downarrow0$$ hầu chắc chắn là $$N\to\infty$$.
3. Đối với mỗi $$\varepsilon>0$$, $$\mathbb P(D_N^*>\varepsilon)\to0$$ là $$N\to\infty$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$\varepsilon>0$$, $$\{D_N^*>\varepsilon\}=\bigcup_{n\ge N}\{D_n>\varepsilon\}$$. Do đó, mỗi $$D_N^*$$ đo được. Số lượng $$D_N^*(\omega)$$ giảm xuống còn $$N$$, do đó $$D^*=\inf_{N\ge1}D_N^*$$ cũng đo được được.

Ở mỗi cố định $$\omega$$, nếu là $$D_n(\omega)\to0$$, thì cho bất kỳ $$\varepsilon>0$$ nào, mỗi lỗi đủ muộn là tối đa $$\varepsilon/2$$. Như vậy $$D_N^*(\omega)\le\varepsilon/2$$ cuối cùng. Ngược lại, $$0\le D_N(\omega)\le D_N^*(\omega)$$, do đó $$D_N^*(\omega)\to0$$ có nghĩa là $$D_N(\omega)\to0$$. Bộ hội tụ theo điểm chính xác là $$\{D^*=0\}$$.

Nếu $$D^*=0$$ hầu chắc chắn, thì cho mỗi $$\varepsilon>0$$, các biến cố $$\{D_N^*>\varepsilon\}$$ giảm xuống một sự kiện không, bởi vì trên $$\{D^*=0\}$$ lỗi đuôi cuối cùng giảm xuống dưới $$\varepsilon$$. Sự liên tục từ trên cho ra $$\mathbb P(D_N^*>\varepsilon)\to0$$.

Ngược lại, cho mỗi số nguyên tích cực $$j$$ và mỗi $$N$$, $$\{D^*>1/j\}\subseteq\{D_N^*>1/j\}$$. Nếu xác suất cuối cùng có xu hướng là không, thì $$\mathbb P(D^*>1/j)=0$$ cho mỗi $$j$$. Từ $$\{D^*>0\}=\bigcup_{j\ge1}\{D^*>1/j\}$$, ta có được $$D^*=0$$ hầu chắc chắn.

</details>

Một điều kiện hữu ích đủ là $$\sum_{n=1}^{\infty}\mathbb P(D_n>\varepsilon)<\infty$$ cho mỗi $$\varepsilon>0$$. Liên đoàn kết cho

$$
\mathbb P(D_N^*>\varepsilon)
\le\sum_{n\ge N}\mathbb P(D_n>\varepsilon)\longrightarrow0,
$$

Vì vậy, tiêu chí đuôi áp dụng. Đặc biệt, nếu $$\sum_n\mathbb E[D_n^p]<\infty$$ cho khoảng $$p\ge1$$, thì $$\mathbb P(D_n>\varepsilon)\le\varepsilon^{-p}\mathbb E[D_n^p]$$ làm cho mỗi chuỗi xác suất này được cộng.

## Hội tụ theo xác suất {#convergence-in-probability}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ theo xác suất)</p>

Hãy viết $$X_n\xrightarrow{\mathbb P}X$$ nếu cho mỗi $$\varepsilon>0$$,

$$
\lim_{n\to\infty}\mathbb P(\lvert X_n-X\rvert>\varepsilon)=0.
$$

Tương đương, cho mỗi dung lượng lỗi $$\varepsilon>0$$ và mỗi dung lượng xác suất $$\eta>0$$, có $$N=N(\varepsilon,\eta)$$ như vậy là $$\mathbb P(D_n>\varepsilon)<\eta$$ cho mỗi $$n\ge N$$.

</div>

Đối với mỗi dung lượng cố định và mỗi $$N$$, ta có $$0\le\mathbb P(D_N>\varepsilon)\le\mathbb P(D_N^*>\varepsilon)$$. Do đó, tiêu chí đuôi cho

$$
X_n\xrightarrow{\mathrm{a.s.}}X\quad\Longrightarrow\quad X_n\xrightarrow{\mathbb P}X.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Kiểm toán lỗi cắt giảm)</p>

$$
X_n\xrightarrow{\mathbb P}X
\quad\Longleftrightarrow\quad
\mathbb E[\min\{1,D_n\}]\longrightarrow0.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xây dựng $$0<\delta<1$$. Ở $$\{D_n\le\delta\}$$, lỗi truncated là tối đa $$\delta$$, và ở $$\{D_n>\delta\}$$, nó là tối đa $$1$$. Vì vậy

$$
\mathbb E[\min\{1,D_n\}]\le\delta+\mathbb P(D_n>\delta).
$$

Theo sự hội tụ xác suất, giới hạn trên của lỗi cắt ngắn dự kiến là tối đa $$\delta$$ cho mỗi $$\delta$$. Để $$\delta\downarrow0$$ chứng minh một hướng. Ngược lại, cho mỗi $$\varepsilon>0$$, lỗi cắt ngắn là ít nhất $$\min\{1,\varepsilon\}$$ bất cứ khi nào $$D_n>\varepsilon$$. Điều này theo

$$
\mathbb P(D_n>\varepsilon)
\le \frac{\mathbb E[\min\{1,D_n\}]}{\min\{1,\varepsilon\}}
\longrightarrow0.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nguyên tắc tiếp theo)</p>

Dòng $$X_n$$ hội tụ với $$X$$ trong khả năng nếu và chỉ khi mỗi chuỗi phụ có một chuỗi phụ tiếp theo hội tụ với $$X$$ hầu chắc chắn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$X_n\xrightarrow{\mathbb P}X$$ và sửa bất kỳ hậu quả nào $$(X_{m_k})$$. Chọn $$k_j>k_{j-1}$$ để $$\mathbb P(D_{m_{k_j}}>2^{-j})<2^{-j}$$, điều này có thể bởi vì xác suất ở mỗi ngưỡng cố định có xu hướng là không dọc theo $$(m_k)$$. Đối với mỗi $$\varepsilon>0$$ cố định chọn $$J$$ như vậy là $$2^{-j}\le\varepsilon$$ cho $$j\ge J$$. Vậy thì

$$
\sum_{j\ge J}\mathbb P(D_{m_{k_j}}>\varepsilon)
\le \sum_{j\ge J}\mathbb P(D_{m_{k_j}}>2^{-j})
\le \sum_{j\ge J}2^{-j}<\infty.
$$

Điều kiện tổng hợp cho sự hội tụ hầu chắc chắn hiện áp dụng cho $$(X_{m_{k_j}})$$.

Nếu sự hội tụ trong xác suất thất bại, có $$\varepsilon,\eta>0$$ như vậy để cho mỗi $$N$$ có một $$n\ge N$$ với $$\mathbb P(D_n>\varepsilon)\ge\eta$$. Thường xuyên chọn chỉ số tăng chặt chẽ đáp ứng giới hạn dưới này. Sự kết nối tiếp tục theo mỗi sự tiếp theo. Sự hội tụ hầu chắc chắn của bất kỳ sự tiếp theo nào đến $$X$$ sẽ mang lại sự hội tụ trong xác suất, mâu thuẫn với giới hạn.

</details>

Các giới hạn xác suất là duy nhất cho đến hầu chắc chắn sự bình đẳng. Nếu $$X_n\xrightarrow{\mathbb P}X$$ và $$X_n\xrightarrow{\mathbb P}Y$$, sự bất đẳng thức tam giác sẽ

$$
\mathbb P(\lvert X-Y\rvert>\varepsilon)
\le \mathbb P(\lvert X-X_n\rvert>\varepsilon/2)
   +\mathbb P(\lvert X_n-Y\rvert>\varepsilon/2).
$$

Cả hai số hạng đều có xu hướng là không. Việc đưa hợp vượt qua ngưỡng $$\varepsilon=1/j$$ sẽ dẫn đến $$\mathbb P(X\ne Y)=0$$.

### Tính ổn định qua phép biến đổi {#stability-under-transformations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Biến đổi liên tục đối với giới hạn hầu chắc chắn và giới hạn theo xác suất)</p>

Cho $$g:\mathbb R^m\to\mathbb R$$ là Borel đo lường và liên tục ở $$\boldsymbol X=(X^{(1)},\ldots,X^{(m)})$$ hầu chắc chắn. Nếu mỗi $$X_n^{(i)}\to X^{(i)}$$ hầu chắc chắn, thì $$g(\boldsymbol X_n)\to g(\boldsymbol X)$$ hầu chắc chắn. Nếu mỗi phối hợp hội tụ trong xác suất, thì $$g(\boldsymbol X_n)\to g(\boldsymbol X)$$ trong xác suất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để hầu chắc chắn sự hội tụ, cắt các biến cố xác suất hữu hạn-một của sự hội tụ phối hợp với sự kiện liên tục tại $$\boldsymbol X$$. Tại mỗi kết quả trong giao, tính liên tục thông thường đưa ra kết quả.

Đối với sự hội tụ trong xác suất, đặt $$D_n=\max_{1\le i\le m}\lvert X_n^{(i)}-X^{(i)}\rvert$$. - Do hợp hợp, $$\mathbb P(D_n>\varepsilon)\le\sum_{i=1}^m\mathbb P(\lvert X_n^{(i)}-X^{(i)}\rvert>\varepsilon)\to0$$. Từ bất kỳ hậu quả nào, lấy thêm một hậu quả khác dọc theo $$D_n\to0$$ hầu chắc chắn. Sự liên tục cho phép sự hội tụ hầu chắc chắn của các biến đổi dọc theo sự tiếp theo. Nguyên tắc hậu quả cho thấy sự hội tụ trong xác suất của chuỗi biến đổi.

</details>

Lấy $$g(x,y)=ax+by$$ hoặc $$g(x,y)=xy$$ mang lại sự ổn định trong các kết hợp và sản phẩm tuyến tính. Nếu $$\mathbb P(Y=0)=0$$, nó cũng cho $$X_n/Y_n\to X/Y$$ trong chế độ tương ứng. Đối với số lượng, mở rộng $$g(x,y)=x/y$$ bằng bất kỳ giá trị cố định nào ở $$y=0$$ để biểu thức được xác định ngay cả khi khoảng $$Y_n=0$$.

### Biến nhận giá trị rời rạc {#discrete-valued-variables}

Nếu tất cả các biến có giá trị trong một tập đếm được trang bị metric $$d(x,y)=\mathbf 1_{\{x\ne y\}}$$, sự kiện $$\{d(X_n,X)>\varepsilon\}$$ bằng $$\{X_n\ne X\}$$ cho $$0<\varepsilon<1$$. Do đó

$$
\begin{aligned}
X_n\xrightarrow{\mathbb P}X
&\iff \mathbb P(X_n\ne X)\to0,\\
X_n\xrightarrow{\mathrm{a.s.}}X
&\iff \mathbb P\bigl(X_n=X\text{ for all sufficiently large }n\bigr)=1.
\end{aligned}
$$

Sự tương đương thứ hai là do bất kỳ chuỗi số nào của khoảng cách phân biệt có xu hướng đến không cuối cùng là không. Cả hai tiêu chí cũng áp dụng cho các biến có giá trị nguyên số với khoảng cách thông thường, vì bất kỳ cặp không bằng nào ít nhất là một đơn vị khác nhau.

### Biến ngẫu nhiên trong không gian mêtric {#random-variables-in-metric-spaces}

Đối với các biến ngẫu nhiên có giá trị trong không gian métric có thể tách rời $$(S,d)$$, các định nghĩa sử dụng $$D_n=d(X_n,X)$$ thay vì lỗi tuyệt đối. Nguyên tắc đuôi hầu chắc chắn và tiêu chí hậu quả xác suất vượt qua bởi vì chứng minh của họ chỉ sử dụng lỗi không âm $$D_n$$. Nếu hai số liệu phân tách trên $$S$$ tạo ra cùng một tôpô, hầu chắc chắn sự hội tụ là giống nhau cho cả hai: tại mỗi kết quả, cả hai số liệu cung cấp các chuỗi hội tụ tương tự. Sự hội tụ trong xác suất cũng đồng ý cho hai chỉ số, bằng cách áp dụng tiêu chí hậu quả ở mỗi hướng.

## Hội tụ theo trung bình {#convergence-in-mean}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ theo trung bình bậc p)</p>

Đối với $$1\le p<\infty$$ và $$X_n,X\in L^p(\Omega,\mathcal F,\mathbb P)$$, ghi $$X_n\xrightarrow{L^p}X$$ nếu

$$
\lVert X_n-X\rVert_p
=\bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{1/p}
\longrightarrow0.
$$

Vụ $$p=1$$ là **hội tụ trong trung bình** hoặc **trong lỗi tuyệt đối trung bình**. Vụ $$p=2$$ là **hội tụ trong trung bình vuông**.

</div>

Nói rõ ràng, cho mỗi $$\eta>0$$ có một $$N$$ như vậy là $$\mathbb E[D_n^p]<\eta^p$$ cho tất cả $$n\ge N$$. Đây là sự hội tụ trong [Quy tắc Lebesgue]({{ '/vi/writing/probability/normed-space/#function-space' | relative_url }}), với các biến ngẫu nhiên đồng ý hầu chắc chắn đại diện cho cùng một yếu tố. Sự bất đẳng thức tam giác ngược cho

$$
\bigl\lvert\lVert X_n\rVert_p-\lVert X\rVert_p\bigr\rvert\le\lVert X_n-X\rVert_p.
$$

Do đó các chuẩn mực hội tụ, và nâng chúng lên sức mạnh $$p$$ sẽ mang lại $$\mathbb E[\lvert X_n\rvert^p]\to\mathbb E[\lvert X\rvert^p]$$. Đối với $$p=1$$, tính tuyến tính của kỳ vọng và sự bất đẳng thức tam giác toàn diện cũng cho ra $$\lvert\mathbb E[X_n]-\mathbb E[X]\rvert\le\mathbb E[D_n]\to0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các mômen nhỏ hơn và sự hội tụ trong xác suất)</p>

Đối với $$1\le q\le p<\infty$$, sự hội tụ ở $$L^p$$ nghĩa là sự hội tụ ở $$L^q$$. Sự hội tụ trong $$L^p$$ cũng liên quan đến sự hội tụ trong xác suất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$q<p$$, áp dụng sự bất đẳng thức của Jensen cho hàm hố $$t\mapsto t^{q/p}$$ dưới phép tính xác suất $$\mathbb P$$.

$$
\mathbb E[\lvert X_n-X\rvert^q]
=\mathbb E[(\lvert X_n-X\rvert^p)^{q/p}]
\le \bigl(\mathbb E[\lvert X_n-X\rvert^p]\bigr)^{q/p}.
$$

Lấy gốc $$q$$ sẽ là $$\lVert X_n-X\rVert_q\le\lVert X_n-X\rVert_p$$, với sự bình đẳng khi $$q=p$$. Đối với sự hội tụ trong xác suất, chỉ số $$\{\lvert X_n-X\rvert>\varepsilon\}$$ bị chặn bởi $$\lvert X_n-X\rvert^p/\varepsilon^p$$. Việc đưa ra kỳ vọng cho thấy bất đẳng thức Markov trong hình thức

$$
\mathbb P(\lvert X_n-X\rvert>\varepsilon)
\le \frac{\mathbb E[\lvert X_n-X\rvert^p]}{\varepsilon^p}
\longrightarrow0.
$$

</details>

Một giả thuyết thống trị cung cấp một sự ngược lại hữu ích trong các điều kiện bổ sung. Nếu $$X_n\to X$$ hầu chắc chắn và $$\lvert X_n\rvert\le G$$ hầu chắc chắn cho tất cả $$n$$ với $$G\in L^p$$, thì $$\lvert X\rvert\le G$$ hầu chắc chắn và $$\lvert X_n-X\rvert^p\le 2^pG^p$$. Đơn [định lý hội tụ bị chặn trội]({{ '/vi/writing/probability/lebesgue-integral/' | relative_url }}) để lấy $$X_n\xrightarrow{L^p}X$$. Dưới sự hội tụ trong xác suất, đầu tiên rút ra một hậu quả hầu chắc chắn hội tụ để thấy rằng $$\lvert X\rvert\le G$$ hầu chắc chắn. Nếu các lỗi $$L^p$$ không có xu hướng đến 0, sẽ có một chuỗi với lỗi bị chặn dưới đây bởi một định vị tích cực. Nguy cơ hậu quả cho một hậu quả hầu chắc chắn tiếp theo, và sự hội tụ bị chặn trội làm cho lỗi $$L^p$$ của nó có xu hướng đến không.

### Các phép toán và mômen bậc hai {#operations-and-second-moments}

Sự bất đẳng thức của Minkowski mang lại $$af_n+bg_n\xrightarrow{L^p}af+bg$$ bất cứ khi nào $$f_n\xrightarrow{L^p}f$$ và $$g_n\xrightarrow{L^p}g$$. Một ánh xạ Lipschitz toàn cầu $$g$$ với vĩnh viễn $$L$$ cũng bảo tồn sự hội tụ $$L^p$$, kể từ $$\lVert g(X_n)-g(X)\rVert_p\le L\lVert X_n-X\rVert_p$$. Cả hai hình ảnh thuộc về $$L^p$$ bởi đường biên $$\lvert g(x)\rvert\le\lvert g(0)\rvert+L\lvert x\rvert$$ trên không gian xác suất.

Nếu $$X_n\xrightarrow{L^2}X$$ và $$Y_n\xrightarrow{L^2}Y$$, thì các sản phẩm hội tụ trong $$L^1$$. Để thấy điều này, mở rộng $$X_nY_n-XY=(X_n-X)Y_n+X(Y_n-Y)$$ và áp dụng Cauchy – Schwarz cho mỗi thuật ngữ:

$$
\mathbb E[\lvert X_nY_n-XY\rvert]
\le\lVert X_n-X\rVert_2\lVert Y_n\rVert_2
+\lVert X\rVert_2\lVert Y_n-Y\rVert_2
\longrightarrow0.
$$

Ở đây $$\lVert Y_n\rVert_2$$ bị chặn bởi vì nó hội tụ với $$\lVert Y\rVert_2$$. Việc mong đợi mang lại sự hội tụ của những mômen thứ hai hỗn hợp. Các phương tiện cũng hội tụ bằng $$L^2$$, nghĩa là $$L^1$$, do đó $$\operatorname{Cov}(X_n,Y_n)\to\operatorname{Cov}(X,Y)$$. Lấy $$Y_n=X_n$$ cho thấy sự hội tụ của các biến thể.

### Tính khả tích đều và hội tụ theo trung bình {#uniform-integrability-and-convergence-in-mean}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự hợp nhất)</p>

Một họ $$(Z_n)$$ của các biến ngẫu nhiên có thể khả tích khả tích một cách đồng đều nếu

$$
\lim_{K\to\infty}\sup_n\mathbb E[\lvert Z_n\rvert\,\mathbf 1_{\{\lvert Z_n\rvert>K\}}]=0.
$$

</div>

Tòa tối cao đòi hỏi một cái đuôi chung được gắn liền với cả gia đình. Ví dụ, nếu $$\sup_n\mathbb E[\lvert X_n\rvert^q]<\infty$$ cho khoảng $$q>p\ge1$$, thì $$(\lvert X_n\rvert^p)$$ khả tích một cách đồng đều, bởi vì trên $$\{\lvert X_n\rvert>K\}$$ ta có $$\lvert X_n\rvert^p\le K^{p-q}\lvert X_n\rvert^q$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nguy cơ hội hợp nhất cho sự hội tụ trong trung bình)</p>

Giả sử $$X_n\xrightarrow{\mathbb P}X$$ và $$X_n\in L^p$$ cho mỗi $$n$$, nơi $$1\le p<\infty$$. Vậy thì

$$
X_n\xrightarrow{L^p}X
\quad\Longleftrightarrow\quad
(\lvert X_n\rvert^p)_{n\ge1}\text{ is uniformly integrable}.
$$

Đặc biệt, khả năng khả tích đều của $$(X_n)$$ cùng với sự hội tụ trong xác suất mang lại sự hội tụ trong trung bình và $$\mathbb E[X_n]\to\mathbb E[X]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử gia đình khả tích một cách đồng nhất. Các giới hạn khả năng khả tích đều $$\sup_n\mathbb E[\lvert X_n\rvert^p]$$: lấy ngưỡng với kỳ vọng đuôi bị chặn một cách đồng nhất, sau đó ràng buộc đóng góp dưới ngưỡng bằng ngưỡng đó. Một chuỗi hầu chắc chắn hội tụ và lemma của Fatou cho $$X\in L^p$$. Định nghĩa $$T_K(x)=\max(-K,\min(x,K))$$. Sự bất đẳng thức của Minkowski cho

$$
\lVert X_n-X\rVert_p
\le \lVert X_n-T_K(X_n)\rVert_p
+\lVert T_K(X_n)-T_K(X)\rVert_p
+\lVert T_K(X)-X\rVert_p.
$$

Các lũy thừa $$p$$ của các chuẩn thứ nhất và thứ ba bị chặn bởi những phần đuôi của mômen $$p$$ tương ứng trên $$K$$. Đối với cố định $$K$$, ghi $$W_n=\lvert T_K(X_n)-T_K(X)\rvert$$. Sự liên tục cho $$W_n\to0$$ trong xác suất, và $$0\le W_n\le2K$$. Đối với mỗi $$\delta>0$$,

$$
\mathbb E[W_n^p]\le\delta^p+(2K)^p\mathbb P(W_n>\delta).
$$

Để $$n\to\infty$$ rồi $$\delta\downarrow0$$ chứng minh rằng chuẩn trung bình có xu hướng đến 0. Cuối cùng, gửi $$K\to\infty$$ sử dụng khả năng khả tích đều cho kỳ đầu tiên và $$X\in L^p$$ cho kỳ thứ ba.

Ngược lại, giả định $$X_n\to X$$ trong $$L^p$$. Ở $$\{\lvert X_n\rvert>K,\ \lvert X\rvert\le K/2\}$$, sự bất đẳng thức tam giác mang lại $$\lvert X_n\rvert\le2\lvert X_n-X\rvert$$. Ở $$\{\lvert X\rvert>K/2\}$$ sử dụng $$\lvert X_n\rvert^p\le2^{p-1}(\lvert X_n-X\rvert^p+\lvert X\rvert^p)$$. Cùng nhau,

$$
\mathbb E[\lvert X_n\rvert^p\mathbf 1_{\{\lvert X_n\rvert>K\}}]
\le 2^p\mathbb E[\lvert X_n-X\rvert^p]
+2^p\mathbb E[\lvert X\rvert^p\mathbf 1_{\{\lvert X\rvert>K/2\}}].
$$

Thuật ngữ đầu tiên là nhỏ nhất đối với tất cả $$n$$ đủ lớn, và thứ hai có xu hướng đến 0 với $$K$$. Số lượng cuối cùng còn lại $$X_n$$ có đuôi $$p$$th mômen biến mất riêng lẻ. Do đó, đỉnh của đuôi có xu hướng là không.

</details>

## Hội tụ theo phân phối {#convergence-in-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hội tụ theo phân phối)</p>

Hãy để $$F_n(x)=\mathbb P(X_n\le x)$$ và $$F(x)=\mathbb P(X\le x)$$ biểu thị [CDF]({{ '/vi/writing/probability/random-variable/#cumulative-distribution-function' | relative_url }}), sử dụng thước đo xác suất của mỗi biến. Viết $$X_n\xrightarrow{d}X$$ nếu

$$
F_n(x)\longrightarrow F(x)\qquad
\text{for every }x\in\mathbb R\text{ satisfying }\mathbb P(X=x)=0.
$$

Đây chính xác là các điểm liên tục của $$F$$, vì bước nhảy ở $$x$$ là $$F(x)-F(x^-)=\mathbb P(X=x)$$ và $$F$$ là liên tục thẳng.

</div>

Đây là sự hội tụ yếu của các phân phối $$\mu_{X_n}$$ đến $$\mu_X$$. Giả sử $$F$$ và $$H$$ đều là các CDF hạn chế ứng cử viên. Tại bất kỳ điểm liên tục chung $$t$$, chuỗi số $$F_n(t)$$ tương tự hội tụ với cả $$F(t)$$ và $$H(t)$$, do đó các giá trị này đồng ý. Mỗi CDF có nhiều sự gián đoạn đáng kể bởi sự đơn thuần. Vì vậy, đối với một $$x$$ tùy tiện ta có thể chọn điểm liên tục chung $$t_j\downarrow x$$. Sự liên tục phải cho $$F(x)=\lim_j F(t_j)=\lim_j H(t_j)=H(x)$$. Do đó, phân phối giới hạn là độc đáo.

Yêu cầu liên tục cũng quan trọng cho các định vị. Nếu $$X_n=1/n$$ và $$X=0$$, thì $$F_{X_n}(x)\to F_X(x)$$ ở mỗi $$x\ne0$$. Tuy nhiên, tại điểm nhảy $$0$$, $$F_{X_n}(0)=0$$ cho mỗi $$n$$ và $$F_X(0)=1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Từ hội tụ theo xác suất đến hội tụ theo phân phối)</p>

Nếu là $$X_n\xrightarrow{\mathbb P}X$$, thì là $$X_n\xrightarrow{d}X$$. Nếu $$c\in\mathbb R$$ là một liên tục, thì $$X_n\xrightarrow{d}c$$ cũng có nghĩa là $$X_n\xrightarrow{\mathbb P}c$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt điểm liên tục $$x$$ của $$F$$ và dung lượng $$\delta>0$$. Nếu $$X\le x-\delta$$ và $$D_n\le\delta$$, thì $$X_n\le X+\delta\le x$$. Nếu $$X_n\le x$$ và $$D_n\le\delta$$, thì $$X\le X_n+\delta\le x+\delta$$. Hai giới hạn này cho

$$
\{X\le x-\delta\}\cap\{D_n\le\delta\}
\subseteq\{X_n\le x\}
\subseteq\{X\le x+\delta\}\cup\{D_n>\delta\}.
$$

Lấy xác suất và ghi lại $$r_n=\mathbb P(D_n>\delta)$$ lợi nhuận

$$
F(x-\delta)-r_n\le F_n(x)\le F(x+\delta)+r_n.
$$

Đối với cố định $$\delta>0$$, sự hội tụ trong xác suất mang lại $$r_n\to0$$. Do đó

$$
F(x-\delta)
\le\liminf_{n\to\infty}F_n(x)
\le\limsup_{n\to\infty}F_n(x)
\le F(x+\delta).
$$

Cho phép $$\delta\downarrow0$$, cả hai số hạng bên ngoài đều có xu hướng đến $$F(x)$$ bằng tính liên tục tại $$x$$, cho phép giới hạn CDF mong muốn.

Đối với trường hợp liên tục, $$c-\varepsilon$$ và $$c+\varepsilon$$ là các điểm liên tục của CDF của $$c$$. Vì vậy,

$$
\mathbb P(\lvert X_n-c\rvert>\varepsilon)
\le F_{X_n}(c-\varepsilon)+1-F_{X_n}(c+\varepsilon)
\longrightarrow 0+1-1=0.
$$

</details>

### Biểu diễn Skorokhod trên đường thẳng thực {#skorokhod-representation-on-the-real-line}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tín hiệu Skorokhod)</p>

Nếu $$X_n\xrightarrow{d}X$$, có biến ngẫu nhiên $$Y_n,Y$$ được xác định trên một không gian xác suất với $$Y_n\stackrel d=X_n$$, $$Y\stackrel d=X$$ và $$Y_n\xrightarrow{\mathrm{a.s.}}Y$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một CDF $$H$$, xác định số lượng $$Q_H(u)=\inf\{x:H(x)\ge u\}$$ cho $$0<u<1$$. Các giới hạn của $$H$$ ở vô tận làm cho số tối thiểu hữu hạn. Monotonicity và liên tục đúng cho $$Q_H(u)\le x$$ nếu và chỉ khi $$u\le H(x)$$. Do đó, đối với đồng nhất $$U$$ trên $$(0,1)$$, biến ngẫu nhiên $$Q_H(U)$$ có CDF $$H$$.

Viết $$Q=Q_F$$ và $$Q_n=Q_{F_n}$$, nơi $$F$$ và $$F_n$$ là các CDF của $$X$$ và $$X_n$$. Đặt $$u\in(0,1)$$ và chọn điểm liên tục $$a$$ của $$F$$ ngay dưới $$Q(u)$$. Sau đó là $$F(a)<u$$, cuối cùng là $$F_n(a)<u$$ và do đó là $$Q_n(u)>a$$. Để $$a\uparrow Q(u)$$ qua các điểm liên tục sẽ là $$\liminf_n Q_n(u)\ge Q(u)$$.

Đối với $$u<v<1$$, chọn điểm liên tục $$b$$ của $$F$$ ngay trên $$Q(v)$$. Sau đó là $$F(b)\ge v>u$$, cuối cùng là $$F_n(b)>u$$ và $$Q_n(u)\le b$$. Cho $$b\downarrow Q(v)$$ là $$\limsup_n Q_n(u)\le Q(v)$$. Nếu $$Q$$ là liên tục tại $$u$$, gửi $$v\downarrow u$$ để gọi $$Q_n(u)\to Q(u)$$.

Chức năng đơn âm $$Q$$ có nhiều sự gián đoạn đáng kể. Một bộ đồng phục $$U$$ tránh chúng hầu chắc chắn. Lấy $$Y_n=Q_n(U)$$ và $$Y=Q(U)$$ cho ra các phân phối cần thiết và hầu chắc chắn sự hội tụ.

</details>

Sự đại diện xây dựng một không gian xác suất chung mà các biến với các phân phối quy định hầu chắc chắn hội tụ. Sự hội tụ hầu chắc chắn của các biến **nguyên bản** phụ thuộc vào cách định nghĩa chung các biến đó.

### Các tiêu chuẩn tương đương cho hội tụ yếu {#equivalent-tests-for-weak-convergence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tiêu chí hợp nhất trên đường thực)</p>

Cho $$\mu_n,\mu$$ là phân phối của $$X_n,X$$. Mỗi trong số các điểm sau đây được mô tả là $$X_n\xrightarrow{d}X$$:

1. $$\mathbb E[g(X_n)]\to\mathbb E[g(X)]$$ cho mỗi liên tục có giới hạn $$g:\mathbb R\to\mathbb R$$.
2. $$\limsup_n\mu_n(C)\le\mu(C)$$ cho mỗi tập đóng $$C$$.
3. $$\liminf_n\mu_n(G)\ge\mu(G)$$ cho mỗi tập mở $$G$$.
4. $$\mu_n(A)\to\mu(A)$$ cho mỗi bộ Borel $$A$$ như vậy là $$\mu(\partial A)=0$$, trong đó $$\partial A$$ là giới hạn của $$A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong phân phối hội tụ, lấy $$Y_n,Y$$ từ đại diện Skorokhod. Đối với liên tục bị chặn $$g$$, ta có $$g(Y_n)\to g(Y)$$ hầu chắc chắn, và sự hội tụ bị chặn trội cho tiêu chí 1 bởi vì các phân phối tương ứng phù hợp.

Đối với một tập đóng $$C$$, nếu $$Y\notin C$$ thì cuối cùng là $$Y_n\notin C$$. Do đó $$\limsup_n\mathbf 1_{\{Y_n\in C\}}\le\mathbf 1_{\{Y\in C\}}$$ hầu chắc chắn. Việc áp dụng câu nói của Fatou cho các chỉ số bổ sung đưa ra tiêu chí 2. Việc bổ sung cho phép đưa ra tiêu chí 3. Đối với tiêu chí 4, áp dụng giới hạn $$A^\circ\subseteq A\subseteq\overline A$$. Khi $$\mu(\partial A)=0$$, cả cửa mở và cửa đóng đều có khả năng $$\mu(A)$$.

Đối với các lần ngược, hãy viết $$F_n,F$$ cho các CDF và xác định điểm liên tục $$x$$ của $$F$$. Nguyên tắc 2 cho một giới hạn trên sử dụng $$(-\infty,x]$$. Nguyên tắc 3 cho một giới hạn dưới sử dụng $$(-\infty,x)$$. Mỗi trong hai tiêu chí đều hàm ý cho nhau bằng cách bổ sung, và cả hai giới hạn đều là $$F(x)$$. Nguyên tắc 4 cho $$F_n(x)\to F(x)$$ trực tiếp vì $$\mu(\{x\})=0$$.

Để thấy rằng tiêu chí 1 cũng liên quan đến sự hội tụ CDF, hãy xác định $$g_{x,\delta}(y)=1$$ cho $$y\le x$$, $$0$$ cho $$y\ge x+\delta$$, và tuyến tính giữa chúng. Vậy thì

$$
g_{x-\delta,\delta}(y)\le\mathbf 1_{\{y\le x\}}\le g_{x,\delta}(y).
$$

Việc đưa ra kỳ vọng theo $$\mu_n$$ và áp dụng tiêu chí 1 sẽ cho ra $$F(x-\delta)\le\liminf_n F_n(x)\le\limsup_n F_n(x)\le F(x+\delta)$$. Để $$\delta\downarrow0$$

</details>

Các thang trong bước cuối cùng bị chặn các chức năng Lipschitz, do đó chỉ kiểm tra lớp trong tiêu chí 1 là đủ. Nguyên tắc 4 cũng cho thấy $$\mathbb P(a<X_n\le b)\to\mathbb P(a<X\le b)$$ bất cứ khi nào $$\mathbb P(X=a)=\mathbb P(X=b)=0$$.

### Định lý ánh xạ liên tục và định lý Slutsky {#continuous-mapping-and-slutskys-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ liên tục đối với hội tụ theo phân phối)</p>

Nếu $$X_n\xrightarrow{d}X$$ và $$g:\mathbb R\to\mathbb R$$ là Borel đo được và liên tục ở $$X$$ hầu chắc chắn, thì $$g(X_n)\xrightarrow{d}g(X)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sử dụng đại diện Skorokhod $$Y_n\to Y$$ hầu chắc chắn. Phân phối của $$Y$$ bằng với phân phối của $$X$$, vì vậy $$g$$ là liên tục ở $$Y$$ hầu chắc chắn. Do đó $$g(Y_n)\to g(Y)$$ hầu chắc chắn và do đó được phân phối. Các phân phối được biến đổi tương tự như của $$g(X_n)$$ và $$g(X)$$, cho kết quả.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Slutsky)</p>

Giả sử $$X_n\xrightarrow{d}X$$ và $$Z_n\xrightarrow{\mathbb P}c$$, nơi $$c$$ là một liên tục và mỗi cặp $$(X_n,Z_n)$$ được định nghĩa trên một không gian chung. Vậy thì

$$
X_n+Z_n\xrightarrow{d}X+c,\qquad
X_n Z_n\xrightarrow{d}cX.
$$

Nếu $$c\ne0$$, thì là $$X_n/Z_n\xrightarrow{d}X/c$$, với bất kỳ giá trị cố định nào được sử dụng cho tỷ lệ trên $$\{Z_n=0\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$A_n\xrightarrow{d}A$$ và $$\lvert B_n-A_n\rvert\to0$$ trong xác suất, thì $$B_n\xrightarrow{d}A$$. Thật vậy, cho mỗi hàm Lipschitz $$g$$ có đường biên với vĩnh viễn Lipschitz $$L$$, chia theo $$\lvert B_n-A_n\rvert\le\delta$$ để đạt được

$$
\bigl\lvert\mathbb E[g(B_n)]-\mathbb E[g(A_n)]\bigr\rvert
\le L\delta+2\lVert g\rVert_{\mathrm{sup}}\mathbb P(\lvert B_n-A_n\rvert>\delta).
$$

Hãy để $$n\to\infty$$ rồi $$\delta\downarrow0$$, và sử dụng kiểm tra Lipschitz giới hạn. Đối với tổng, áp dụng quan sát này với $$A_n=X_n+c$$ và $$B_n=X_n+Z_n$$.

Đối với các sản phẩm, chọn $$R>0$$ để cả $$-R$$ và $$R$$ đều là điểm liên tục của CDF của $$X$$. Đối với $$\varepsilon>0$$,

$$
\mathbb P(\lvert X_n(Z_n-c)\rvert>\varepsilon)
\le\mathbb P(\lvert X_n\rvert>R)+\mathbb P(\lvert Z_n-c\rvert>\varepsilon/R).
$$

Tiêu đề thứ hai có xu hướng là không. Biên trên của thuật ngữ đầu tiên bị chặn bởi $$F_X(-R)+1-F_X(R)$$, có xu hướng đến không như $$R\to\infty$$ qua các điểm liên tục này. Do đó $$X_nZ_n-cX_n\to0$$ trong xác suất, và $$cX_n\xrightarrow{d}cX$$ bằng cách lập ánh xạ liên tục.

Đối với các nhân tố, $$Z_n\xrightarrow{\mathbb P}c\ne0$$ cho ra $$1/Z_n\xrightarrow{\mathbb P}1/c$$ bằng quy tắc chuyển đổi trong xác suất, với giá trị được gán ở 0 . Sử dụng kết quả sản phẩm. Bất kỳ lựa chọn cố định nào khác cho tỷ lệ trên $$\{Z_n=0\}$$ khác nhau đối với các biến cố có xác suất có xu hướng đến 0.

</details>

Một hậu quả ngay lập tức là $$a_n+b_nX_n\xrightarrow{d}a+bX$$ khi các định vị thực đáp ứng $$a_n\to a$$ và $$b_n\to b$$. Đối với hai giới hạn không liên tục, sự hội tụ biên chỉ riêng khiến phân phối đồng thời không được xác định. Ví dụ, lấy biến Bernoulli công bằng $$B$$, đặt $$X_n=B$$ cho tất cả $$n$$, và để $$Z_n$$ thay thế giữa $$B$$ và $$1-B$$. Cả hai biên đều có cùng phân phối Bernoulli ở mỗi chỉ số, trong khi $$X_n+Z_n$$ thay thế giữa phân phối của $$2B$$ và khối lượng điểm tại $$1$$.

### Hội tụ đồng thời {#joint-convergence}

Trên không gian métric, sự hội tụ yếu của các phân phối có thể được xác định bằng cách hội tụ kỳ vọng đối với mọi hàm thử nghiệm liên tục bị giới hạn. Đặc biệt, nếu $$(X_n,Z_n)\xrightarrow{d}(X,Z)$$ như các vectơ ngẫu nhiên, thì mỗi liên tục $$g:\mathbb R^2\to\mathbb R$$ đáp ứng $$g(X_n,Z_n)\xrightarrow{d}g(X,Z)$$. Đối với bất kỳ liên tục $$h:\mathbb R\to\mathbb R$$ giới hạn nào, thành phần $$h\circ g$$ là một hàm thử nghiệm liên tục giới hạn trên $$\mathbb R^2$$, do đó kỳ vọng của nó hội tụ. Các tiêu chí thử nghiệm một chiều sau đó đưa ra yêu cầu. Các dự đoán phối hợp cho thấy sự hội tụ của cả hai phân phối biên, và các ánh xạ $$(x,z)\mapsto x+z$$ và $$(x,z)\mapsto xz$$ cho thấy sự hội tụ của tổng và sản phẩm.

### Hội tụ của các mật độ {#convergence-of-densities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Scheffé cho mật độ xác suất)</p>

Giả sử $$\mu_n,\mu$$ có mật độ $$f_n,f$$ đối với cùng một độ đo $$\nu$$. Nếu $$f_n\to f$$ $$\nu$$ hầu khắp nơi, thì

$$
\int\lvert f_n-f\rvert\,d\nu\longrightarrow0,
\qquad
\sup_A\lvert\mu_n(A)-\mu(A)\rvert\longrightarrow0,
$$

nơi mà tối cao là trên các tập hợp đo được. Đặc biệt, các phân phối hội tụ yếu trên $$\mathbb R$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ta có $$\min(f_n,f)\to f$$ hầu khắp nơi và $$0\le\min(f_n,f)\le f$$. Bằng sự hội tụ bị chặn trội,

$$
\int\lvert f_n-f\rvert\,d\nu
=2-2\int\min(f_n,f)\,d\nu
\longrightarrow0.
$$

Kể từ $$\int(f_n-f)\,d\nu=0$$, các phần tích cực và âm của $$f_n-f$$ có cùng một phần nguyên tố. Kết hợp trên bất kỳ bộ $$A$$ nào giới hạn sự khác biệt xác suất tuyệt đối bằng số tích hợp chung đó. Sự bình đẳng đạt được trên $$A=\{f_n>f\}$$, do đó

$$
\sup_A\lvert\mu_n(A)-\mu(A)\rvert
=\tfrac12\int\lvert f_n-f\rvert\,d\nu\longrightarrow0.
$$

Đây là sự hội tụ trong sự biến đổi tổng thể. Đặc biệt, nó cho phép tương thích các xác suất của các đường nửa định nghĩa các CDF trên $$\mathbb R$$.

</details>

Để làm ví dụ về hướng khác, hãy để $$X_n$$ là đồng nhất trên $$\{1/n,\ldots,n/n\}$$ và để $$X$$ là đồng nhất trên $$[0,1]$$. Đối với $$0\le x<1$$, CDF của $$X_n$$ là $$\lfloor nx\rfloor/n$$, có xu hướng lên đến $$x$$. Do đó $$X_n\xrightarrow{d}X$$, trong khi $$\mathbb P(X_n\in\mathbb Q)=1$$ và $$\mathbb P(X\in\mathbb Q)=0$$. Biên của $$\mathbb Q$$ là tất cả $$\mathbb R$$, vì vậy tiêu chí định tính liên tục không áp dụng.

### Phân phối nhận giá trị nguyên và giới hạn Poisson {#integer-valued-laws-and-the-poisson-limit}

Nếu $$X_n$$ và $$X$$ có giá trị nguyên số, sự hội tụ trong phân phối tương đương với $$\mathbb P(X_n=k)\to\mathbb P(X=k)$$ cho mỗi số nguyên $$k$$. Đối với hướng về phía trước, áp dụng tiêu chí định tính liên tục cho $$(k-1/2,k+1/2]$$. Đối với ngược lại, sử dụng xác suất như mật độ trên $$\mathbb Z$$ với phép tính và áp dụng định lý Scheffé. Do đó, đối với các phân phối có giá trị nguyên số, sự hội tụ của mọi xác suất điểm cũng mang lại sự hội tụ của xác suất của **tất cả** bộ tiểu tập hợp, đồng đều trên các bộ tiểu tập hợp.

Ví dụ, hãy cho $$X_n\sim\operatorname{Bin}(n,p_n)$$ với $$np_n\to\lambda>0$$. Đối với bất kỳ số nguyên cố định nào $$k\ge0$$ và đủ lớn là $$n$$,

$$
\begin{aligned}
\mathbb P(X_n=k)
&=\frac{(np_n)^k}{k!}
\left(\prod_{j=0}^{k-1}\left(1-\frac jn\right)\right)
(1-p_n)^n(1-p_n)^{-k}\\
&\longrightarrow \frac{\lambda^k}{k!}e^{-\lambda}.
\end{aligned}
$$

Sản phẩm hữu hạn và nhân tố cuối cùng có xu hướng là $$1$$. Từ $$p_n\to0$$ và $$np_n\to\lambda$$, ta có $$n\log(1-p_n)\to-\lambda$$, cho ra nhân tố thoả thuận. Các giá trị giới hạn là xác suất của phân phối Poisson, vì vậy $$X_n\xrightarrow{d}\operatorname{Pois}(\lambda)$$.

## Các quan hệ kéo theo và phản ví dụ {#implications-and-counterexamples}

$$
\begin{array}{ccccc}
\text{Almost surely} & \Longrightarrow & \text{In probability} & \Longrightarrow & \text{In distribution}\\
&&\Uparrow\\
&& L^p\text{ convergence}
\end{array}
$$

Sự hội tụ hầu chắc chắn và sự hội tụ $$L^p$$ là không thể so sánh được nói chung. Các ví dụ sau đây cho thấy những thất bại rõ ràng về các tác động ngược lại.

### Hội tụ hầu chắc chắn với sai số trung bình không triệt tiêu {#almost-surely-with-a-persistent-mean-error}

Hãy lấy $$\Omega=(0,1]$$ với thước đo xác suất Lebesgue và đặt $$X_n(\omega)=n\mathbf 1_{(0,1/n]}(\omega)$$. Với mỗi số cố định $$\omega>0$$, cuối cùng ta có $$1/n<\omega$$, vì vậy $$X_n(\omega)=0$$ từ đó trở đi. Nhưng

$$
\mathbb E[\lvert X_n\rvert]=n\cdot\frac1n=1,
\qquad
\mathbb E[\lvert X_n\rvert^p]=n^{p-1}.
$$

Sự kiện mang lỗi trở nên hiếm hơn khi sự cố trên sự kiện đó tăng lên. Điều này cho phép sự hội tụ đến không hầu chắc chắn và có khả năng, với thất bại của $$L^p$$ sự hội tụ cho mỗi $$p\ge1$$.

Trong ví dụ này, $$\sup_n\mathbb E[\lvert X_n\rvert]=1$$, nhưng gia đình không thể khả tích một cách đồng nhất: cho mỗi $$K>0$$, lấy $$n>K$$ sẽ mang lại $$\mathbb E[\lvert X_n\rvert\mathbf 1_{\{\lvert X_n\rvert>K\}}]=1$$. Ví dụ cũng cho thấy sự hội tụ trong phân phối có thể duy trì trong khi kỳ vọng không hội tụ với kỳ vọng của giới hạn.

Thay đổi độ cao thành $$\sqrt n$$ tạo ra một chuỗi hội tụ theo trung bình, vì lỗi tuyệt đối trung bình là $$1/\sqrt n$$. Hầm lẫn trung bình của nó luôn là $$1$$. Điều này cho thấy sự khác biệt nghiêm ngặt giữa trung bình và trung bình vuông hội tụ.

### Hội tụ theo trung bình ở mọi bậc hữu hạn với vô hạn lần xuất hiện sai số {#in-every-finite-mean-with-infinitely-many-errors}

Đối với mỗi $$k\ge0$$, chia $$[0,1)$$ thành khoảng $$2^k$$

$$
I_{k,j}=[j2^{-k},(j+1)2^{-k}),\qquad 0\le j<2^k.
$$

Trên $$[0,1)$$ với xác suất Lebesgue, định nghĩa $$X_{2^k+j}=\mathbf 1_{I_{k,j}}$$. Trong mỗi khối, chính xác một chỉ số bằng $$1$$ với bất kỳ kết quả cố định nào. Đối với $$n=2^k+j$$ ta có $$\mathbb E[\lvert X_n\rvert^p]=2^{-k}\to0$$ cho mỗi $$p\ge1$$ hữu hạn. Tuy nhiên, mỗi kết quả có một lỗi kích thước $$1$$ trong mỗi khối, và mỗi khối với $$k\ge1$$ cũng có một số 0 ở đó. Do đó, chuỗi hội tụ đến không trong mỗi kết thúc $$L^p$$ và xác suất, trong khi các giá trị của nó dao động dọc theo mọi kết quả.

### Cùng phân phối nhưng nhận giá trị khác nhau tại mọi kết quả {#same-distribution-different-values-at-every-outcome}

Hãy để $$B$$ lấy các giá trị $$0$$ và $$1$$ với xác suất $$1/2$$ mỗi. Đặt $$X_n=B$$ cho cả $$n$$ và $$X=1-B$$. Tất cả $$X_n$$ đều có cùng một CDF với $$X$$, do đó là $$X_n\xrightarrow{d}X$$. Trên không gian xác suất chung, $$\lvert X_n-X\rvert=1$$ ở khắp mọi nơi, vì vậy $$\mathbb P(\lvert X_n-X\rvert>1/2)=1$$ cho mỗi $$n$$. Trong ví dụ này các phương tiện cũng trùng hợp.

## Ví dụ về trung bình mẫu {#example--the-sample-mean}

Để $$Y_1,Y_2,\ldots$$ độc lập và phân phối giống nhau với trung bình $$m$$ và biến thể hữu hạn $$\sigma^2$$, và đặt $$\overline Y_n=n^{-1}\sum_{i=1}^n Y_i$$. Rồi $$\mathbb E[\overline Y_n]=m$$. Sự độc lập làm cho các tính độ chéo trở thành không, vì vậy

$$
\begin{aligned}
\mathbb E[(\overline Y_n-m)^2]
&=\operatorname{Var}(\overline Y_n)\\
&=\frac{1}{n^2}\sum_{i=1}^{n}\operatorname{Var}(Y_i)\\
&=\frac{\sigma^2}{n}\longrightarrow0.
\end{aligned}
$$

Do đó, $$\overline Y_n\xrightarrow{L^2}m$$, cho phép phân phối yếu là $$\overline Y_n\xrightarrow{\mathbb P}m$$ theo những giả định này. Phân phối pháp mạnh mẽ cho phép giới hạn hầu chắc chắn. Đối với $$\sigma>0$$, định lý giới hạn trung tâm mô tả một số lượng khác, sai lầm $$\sqrt n(\overline Y_n-m)/\sigma$$ được quy mô lại, phân phối của nó có xu hướng theo phân phối bình thường tiêu chuẩn.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
