---
title: "Nền tảng – Không gian định chuẩn"
slug: normed-space
topics: [probability]
order: 70
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong bài [Không gian mêtric]{{ '/vi/writing/probability/metric-space/' | relative_url }}, mêtric đo khoảng cách giữa hai điểm. Khi cần gán một số cho từng phần tử để đo độ lớn của nó, ta dùng một **chuẩn**. Trong không gian hàm, [tích phân Lebesgue]{{ '/vi/writing/probability/lebesgue-integral/' | relative_url }} cho phép đo độ lớn của hàm. Đây cũng là cơ sở để định nghĩa **kỳ vọng** và **mômen** của biến ngẫu nhiên.

## Chuẩn {#norms}

### Không gian vectơ định chuẩn {#normed-vector-spaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Chuẩn và không gian định chuẩn)</p>

Cho $$V$$ là không gian vectơ trên $$\mathbb K=\mathbb R$$ hoặc $$\mathbb C$$. Một **chuẩn** là một ánh xạ $$\lVert\cdot\rVert:V\to[0,\infty)$$ thỏa mãn, cho tất cả $$x,y\in V$$ và $$a\in\mathbb K$$,

1. **- Định nghĩa.** $$\lVert x\rVert=0\iff x=0$$.
2. **Sự đồng nhất tuyệt đối.** $$\lVert ax\rVert=\lvert a\rvert\,\lVert x\rVert$$.
3. **Sự bất đẳng thức trong tam giác.** $$\lVert x+y\rVert\le\lVert x\rVert+\lVert y\rVert$$.

Cặp $$(V,\lVert\cdot\rVert)$$ là một **không gian chuẩn**.

</div>

Trong số $$\mathbb K^n$$, với $$n\ge1$$, hai ví dụ cơ bản là

$$
\lVert x\rVert_1=\sum_{i=1}^n\lvert x_i\rvert,\qquad
\lVert x\rVert_\infty=\max_{1\le i\le n}\lvert x_i\rvert.
$$

Cả hai đều biến mất chính xác khi tất cả các tọa độ biến mất, và cả hai đều đo bằng $$\lvert a\rvert$$ khi mỗi tọa độ được nhân bằng $$a$$. Đối với sự bất đẳng thức tam giác, cộng các ranh giới phối hợp $$\lvert x_i+y_i\rvert\le\lvert x_i\rvert+\lvert y_i\rvert$$ để có được ranh giới đầu tiên. Đối với thứ hai, mỗi $$\lvert x_i+y_i\rvert$$ là tối đa $$\lVert x\rVert_\infty+\lVert y\rVert_\infty$$, vì vậy tối đa tuân theo cùng giới hạn.

<!-- ### Các chỉ số được tạo ra bởi các chuẩn -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Métric được tạo ra bởi một chuẩn)</p>

Nếu $$\lVert\cdot\rVert$$ là một chuẩn trên $$V$$, thì $$d(x,y)=\lVert x-y\rVert$$ là một métric trên $$V$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khoảng cách không âm và biến mất chính xác khi $$x=y$$. Sự đồng nhất cho $$-1$$ mang lại $$\lVert y-x\rVert=\lVert x-y\rVert$$, chứng minh sự đối xứng. Kể từ $$x-z=(x-y)+(y-z)$$, sự bất đẳng thức tam giác chuẩn sẽ mang lại $$d(x,z)\le d(x,y)+d(y,z)$$.

</details>

<!-- ### Các tiêu chuẩn được tạo ra bằng métrics -->

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng của mêtric sinh bởi chuẩn)</p>

Cho $$d$$ là một métric trên không gian vectơ thực hoặc phức tạp $$V$$ và đặt $$N(x)=d(x,0)$$. Sau đó $$N$$ là một chuẩn và $$d(x,y)=N(x-y)$$ cho mỗi $$x,y\in V$$ nếu và chỉ khi $$d$$ đáp ứng cả hai tính chất dưới đây.

- **Không thay đổi dịch.** cho mỗi $$x,y,z\in V$$, $$d(x+z,y+z)=d(x,y)$$.
- **Sự đồng nhất tuyệt đối.** Đối với mỗi $$x,y\in V$$ và $$a\in\mathbb K$$, $$d(ax,ay)=\lvert a\rvert\,d(x,y)$$.

Khi cả hai tính chất đều giữ, $$N$$ là chuẩn duy nhất dẫn đến $$d$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$N$$ là một chuẩn và $$d(x,y)=N(x-y)$$. Kể từ $$(x+z)-(y+z)=x-y$$, việc dịch cả hai lập luận vẫn giữ khoảng cách. Kể từ $$ax-ay=a(x-y)$$, tính đồng nhất của $$N$$ cho ra $$d(ax,ay)=\lvert a\rvert d(x,y)$$.

Ngược lại, giả định cả hai tính chất métric. Độ xác định theo số liệu cho ra $$N(x)=0\iff x=0$$, và sự đồng nhất tuyệt đối của $$d$$ cho ra $$N(ax)=d(ax,a0)=\lvert a\rvert N(x)$$. Bằng sự bất đẳng thức tam giác và dịch bằng $$-y$$,

$$
N(x+y)=d(x+y,0)\le d(x+y,y)+d(y,0)=N(x)+N(y).
$$

Dịch bằng $$-y$$ cho ra $$d(x,y)=d(x-y,0)=N(x-y)$$. Bất kỳ chuẩn nào gây ra $$d$$ phải có giá trị $$d(x,0)$$ tại $$x$$, chứng minh tính duy nhất.

</details>

<!-- **Chỉ có sự bất biến dịch.** Trong $$\mathbb R$$, khoảng cách cắt giảm $$d(x,y)=\min\{1,\lvert x-y\rvert\}$$ là không thay đổi dịch. Nó là một phép đo bởi vì cắt giảm giữ số 0 và đối xứng, và $$\min(1,s+t)\le\min(1,s)+\min(1,t)$$ cho $$s,t\ge0$$. Các ứng cử viên $$N(x)=d(x,0)$$ không đạt được sự đồng nhất tuyệt đối vì $$N(2)=1$$ và $$2N(1)=2$$. Các hình cầu với bán kính tối đa $$1$$ phù hợp với các hình cầu thông thường, vì vậy métrics này vẫn cung cấp tôpô thông thường trên $$\mathbb R$$.

**Sự đồng nhất hoàn toàn.** On $$\mathbb R$$, thiết lập

$$
d(x,y)=\lvert x-y\rvert+\bigl\lvert\lvert x\rvert-\lvert y\rvert\bigr\rvert.
$$

Cả hai tổng hợp đều không âm tính, đối xứng và thỏa mãn sự bất đẳng thức tam giác bằng sự bất đẳng thức giá trị tuyệt đối thực. Số đầu tiên biến mất chỉ cho $$x=y$$, vì vậy tổng số là một métric. Cả hai tổng hợp đều đạt mức $$\lvert a\rvert$$ đến $$(x,y)\mapsto(ax,ay)$$. Tuy nhiên $$d(-1,1)=2$$ và $$d(0,2)=4$$, do đó phiên dịch bằng $$1$$ thay đổi khoảng cách. Ở đây $$N(x)=d(x,0)=2\lvert x\rvert$$ là một chuẩn, nhưng $$N((-1)-1)=4$$ trong khi $$d(-1,1)=2$$. Việc phục hồi tất cả các khoảng cách đôi theo cách này cũng đòi hỏi sự không thay đổi của dịch. -->

### Phép nhúng đẳng cự vào không gian định chuẩn {#isometric-embeddings-into-normed-spaces}

Một không gian métric tùy tiện có thể được thực hiện như là một không gian phụ métric của một không gian chuẩn. Ví dụ, không gian hai điểm với khoảng cách $$1$$ nhúng vào $$\mathbb R$$ như là $$\{0,1\}$$. Hình ảnh này là một không gian phụ mét, và tăng gấp đôi $$1$$ đưa nó ra ngoài hình ảnh. Trên thực tế, một tập hợp với chính xác hai điểm không thể mang theo cấu trúc không gian vectơ thực hoặc phức tạp vì các nhân tố scalar của bất kỳ vectơ không bằng 0 trên cả hai trường đều là vô hạn nhiều vectơ khác nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép nhúng Kuratowski)</p>

Mỗi không gian métric khác rỗng $$(X,d)$$ cho phép một việc nhúng isometric $$J:X\to\ell^\infty(X)$$, nơi $$\ell^\infty(X)$$ là không gian vectơ thực của các hàm bị ranh giới trên $$X$$ với $$\lVert f\rVert_\infty=\sup_{z\in X}\lvert f(z)\rvert$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các hàm giới hạn được đóng đối với các kết hợp tuyến tính hướng điểm. Tỷ lệ tối cao của chúng là không chính xác cho hàm không, cân bằng với giá trị tuyệt đối của scalar, và thỏa mãn sự bất đẳng thức tam giác bằng cách lấy tối cao của liên kết điểm $$\lvert f(z)+g(z)\rvert\le\lVert f\rVert_\infty+\lVert g\rVert_\infty$$.

Đặt điểm cơ sở $$o\in X$$ và đặt $$J(x)(z)=d(x,z)-d(o,z)$$. Hai bất đẳng thức tam giác $$d(x,z)\le d(x,o)+d(o,z)$$ và $$d(o,z)\le d(o,x)+d(x,z)$$ cho ra $$\lvert J(x)(z)\rvert\le d(x,o)$$ cho mỗi $$z$$. Do đó, mỗi $$J(x)$$ thuộc về $$\ell^\infty(X)$$, ngay cả khi $$X$$ là không giới hạn.

Đối với $$x,y\in X$$, thời hạn điểm cơ sở bị hủy bỏ trong $$J(x)(z)-J(y)(z)$$. Nguyên lý bất đẳng thức tam giác tương tự đưa ra $$\lvert d(x,z)-d(y,z)\rvert\le d(x,y)$$ cho tất cả $$z$$. Ở $$z=y$$, sự khác biệt tuyệt đối này bằng $$d(x,y)$$. Do đó, việc chiếm quyền tối cao sẽ mang lại $$\lVert J(x)-J(y)\rVert_\infty=d(x,y)$$. Đặc biệt, các điểm khác nhau có hình ảnh khác nhau.

</details>

### Bất đẳng thức tam giác ngược {#reverse-triangle-inequality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức tam giác ngược)</p>

Đối với mỗi $$x,y\in V$$,

$$
\bigl\lvert\lVert x\rVert-\lVert y\rVert\bigr\rvert
\le \lVert x-y\rVert.
$$

Đặc biệt, $$x\mapsto\lVert x\rVert$$ là $$1$$-Lipschitz cho số liệu được kích thích.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Viết $$x=(x-y)+y$$ và áp dụng sự bất đẳng thức tam giác để có được $$\lVert x\rVert-\lVert y\rVert\le\lVert x-y\rVert$$. Thay đổi $$x$$ và $$y$$ sẽ mang lại $$\lVert y\rVert-\lVert x\rVert\le\lVert y-x\rVert=\lVert x-y\rVert$$. Cùng với hai ranh giới tạo ra sự bất đẳng thức được tuyên bố.

</details>

Theo số liệu được tạo ra, $$x_n\to x$$ chính xác khi $$\lVert x_n-x\rVert\to0$$. Một chuỗi là Cauchy chính xác khi cho mỗi $$\varepsilon>0$$ có $$N$$ như vậy $$\lVert x_n-x_m\rVert<\varepsilon$$ cho tất cả $$n,m\ge N$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian Banach)</p>

A **Không gian Banach** là một không gian chuẩn trong đó mỗi chuỗi Cauchy cho chuẩn hội tụ trong chuẩn đó với một vectơ trong không gian.

</div>

## Tính tương đương của các chuẩn {#equivalence-of-norms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Các chuẩn tương đương)</p>

Hai chuẩn $$N_1,N_2$$ trên cùng một không gian vectơ là **tương đương** nếu có các định vị $$c,C>0$$ như vậy

$$
cN_1(x)\le N_2(x)\le CN_1(x)
\qquad\text{for every }x\in V.
$$

Các định vị độc lập với $$x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính tương đương và tôpô cảm sinh)</p>

Hai tiêu chuẩn tương đương nếu và chỉ khi chúng tạo ra cùng một tôpô. Các chuẩn mực tương đương có cùng các chuỗi hội tụ với cùng một giới hạn, cùng một chuỗi Cauchy và cùng một tập hợp bị giới hạn. Đặc biệt, sự hoàn chỉnh được bảo tồn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$cN_1\le N_2\le CN_1$$, áp dụng cả hai giới hạn cho $$x-y$$. Đối với bất kỳ trung tâm nào $$x$$ và bán kính $$r>0$$, $$B_1(x,r/C)\subseteq B_2(x,r)$$ và $$B_2(x,cr)\subseteq B_1(x,r)$$. Do đó, một hình cầu cho cả hai chuẩn chứa một hình cầu cho người khác về cùng trung tâm, do đó các tập mở của họ trùng hợp.

Tận dụng cùng giới hạn cho $$x_n-x$$ đối với hội tụ và cho $$x_n-x_m$$ đối với điều kiện Cauchy. Việc áp dụng chúng cho khoảng cách từ nguồn gốc cũng cho thấy rằng các tập hợp có ranh giới trùng nhau. Những tuyên bố này có nghĩa là cả hai tiêu chuẩn đều hoàn chỉnh hoặc không.

Ngược lại, giả sử các tôpô trùng hợp. Bóng $$N_2$$ đơn vị khoảng không chứa một hình cầu $$N_1$$ với một bán kính $$\delta>0$$. Đối với $$x\ne0$$, vectơ $$u=\delta x/(2N_1(x))$$ có $$N_1(u)=\delta/2<\delta$$, do đó là $$N_2(u)<1$$. Theo tính đồng nhất, $$N_2(x)\le (2/\delta)N_1(x)$$. Việc trao đổi các tiêu chuẩn cho ra $$N_1(x)\le C' N_2(x)$$ với khoảng $$C'>0$$. Cùng với các giới hạn này tạo ra tương đương, và chúng cũng giữ ở mức $$x=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính tương đương của mọi chuẩn trong không gian hữu hạn chiều)</p>

Trên một không gian vectơ thực hoặc phức tạp có chiều hữu hạn, mỗi cặp chuẩn đều tương đương.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$V=\{0\}$$, so sánh là đúng với cả hai liên tục bằng với $$1$$. Nếu không, chọn cơ sở $$e_1,\ldots,e_n$$. Hãy để $$T:\mathbb K^n\to V$$ gửi $$a=(a_1,\ldots,a_n)$$ đến $$\sum_i a_i e_i$$. Đặt bất kỳ chuẩn $$N$$ nào vào $$V$$ và đặt $$M=\sum_iN(e_i)>0$$. Sự bất đẳng thức và đồng nhất của tam giác cho

$$
N(Ta)\le\sum_{i=1}^n\lvert a_i\rvert N(e_i)\le M\lVert a\rVert_\infty.
$$

Sự bất đẳng thức tam giác ngược và ranh giới trên cùng có nghĩa là

$$
\bigl\lvert N(Ta)-N(Tb)\bigr\rvert\le N(T(a-b))\le M\lVert a-b\rVert_\infty.
$$

Các hàm $$a\mapsto N(Ta)$$ là liên tục cho các tôpô Euclidean thông thường, vì $$\lVert a-b\rVert_\infty$$ là tối đa Euclidean chiều dài của $$a-b$$.

Khu vực phối hợp $$S=\{a:\lVert a\rVert_\infty=1\}$$ là Euclidean đóng bởi vì tối đa của nhiều kết thúc liên tục phối hợp tuyệt đối giá trị là liên tục. Nó bị chặn Euclidean bởi vì mỗi tọa độ có giá trị tuyệt đối tối đa là $$1$$. Theo Heine Borel, $$S$$ là nhỏ compact. Đối với các scalar phức tạp, đây sử dụng định danh $$\mathbb C^n\simeq\mathbb R^{2n}$$. Ở $$S$$, hàm $$N(Ta)$$ là cực đoan tích cực bằng cách tiêm $$T$$. Nồng độ tối thiểu của nó là $$m$$ được đạt được trên $$S$$ và do đó là tích cực.

Đối với $$a\ne0$$, áp dụng ranh giới dưới cùng ở $$S$$ đến $$a/\lVert a\rVert_\infty$$. Sự đồng nhất mang lại $$N(Ta)\ge m\lVert a\rVert_\infty$$, và điều tương tự giữ ở 0 Do đó là $$m\lVert a\rVert_\infty\le N(Ta)\le M\lVert a\rVert_\infty$$.

Sử dụng các phối hợp hai mặt liên kết với hai chuẩn với các định vị so sánh $$m_1,M_1$$ và $$m_2,M_2$$. Đối với $$x=Ta$$, loại bỏ chuẩn phối hợp sẽ mang lại $$\frac{m_2}{M_1}N_1(x)\le N_2(x)\le\frac{M_2}{m_1}N_1(x)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tính đầy đủ trong không gian hữu hạn chiều)</p>

Mỗi không gian định chuẩn ở chiều hữu hạn là một không gian Banach.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$V=\{0\}$$ chỉ có chuỗi số không liên tục. Nếu không, hãy sử dụng các tọa độ từ chứng minh ở trên. Nếu $$(Ta_k)$$ là Cauchy trong $$N$$, ranh giới dưới về chuẩn phối hợp cho thấy $$(a_k)$$ là Cauchy trong chuẩn phối hợp tối đa. Mỗi chuỗi phối hợp là Cauchy trong $$\mathbb K$$ và do đó hội tụ. Bởi vì có rất nhiều tọa độ, sai lầm cá nhân của họ có xu hướng đến bằng không cùng lúc, do đó $$\lVert a_k-a\rVert_\infty\to0$$ cho vectơ $$a$$ của giới hạn tọa độ. Điểm trên $$N(Ta_k-Ta)\le M\lVert a_k-a\rVert_\infty$$ cho phép hội tụ ở $$V$$.

</details>

## Không gian hàm {#function-space}

Một vectơ có thể được xem như một hàm trên bộ kết thúc $$\{1,\ldots,n\}$$. Kết hợp các phối hợp của nó là tích hợp so với độ đo đếm. Thay thế độ đo đếm bằng một độ đo tích cực tùy tiện dẫn đến các chuẩn mực chức năng, và thay thế bình đẳng điểm bằng bình đẳng hầu như ở mọi nơi có tính toán cho các tập hợp mà tích hợp bỏ qua.

### Hội tụ điểm và hội tụ đều {#pointwise-and-uniform-convergence}

Cho $$E$$ là một tập hợp khác rỗng, và để $$f_n:E\to\mathbb R$$ cho mỗi $$n\ge1$$ và $$f:E\to\mathbb R$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự hội tụ theo hướng điểm)</p>

Dòng $$(f_n)$$ **hội tụ theo chiều điểm** đến $$f$$ trên $$E$$ nếu chuỗi $$(f_n(x))$$ hội tụ với $$f(x)$$ cho mỗi dòng cố định $$x\in E$$. Trong số lượng,

$$
\forall x\in E,\quad \forall\varepsilon>0,\quad
\exists N=N(x,\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\qquad
\lvert f_n(x)-f(x)\rvert<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự hội tụ đồng nhất)</p>

Dòng $$(f_n)$$ **hội tụ một cách đồng nhất** đến $$f$$ trên $$E$$ nếu một chỉ số hoạt động cho mỗi điểm của $$E$$ ở một dung nạp nhất định. Trong số lượng,

$$
\forall\varepsilon>0,\quad
\exists N=N(\varepsilon)\in\mathbb N,\quad
\forall n\ge N,\quad \forall x\in E,\qquad
\lvert f_n(x)-f(x)\rvert<\varepsilon.
$$

</div>

Sự hội tụ thống nhất có nghĩa là sự hội tụ theo hướng điểm vì chỉ số đồng nhất hoạt động tại mỗi điểm cố định $$x$$. Trên không gian các hàm giới hạn trên $$E$$, sự hội tụ đồng nhất là sự hội tụ chính xác trong **chuẩn mực cao nhất** $$\lVert g\rVert_{\mathrm{sup}}=\sup_{x\in E}\lvert g(x)\rvert$$.

$$
f_n\to f\ \text{uniformly on }E
\quad\Longleftrightarrow\quad
\lVert f_n-f\rVert_{\mathrm{sup}}\to0.
$$

Thật vậy, một lỗi tối cao dưới $$\varepsilon$$ giới hạn sai lầm ở mọi điểm. Ngược lại, áp dụng định nghĩa thống nhất với dung lượng $$\varepsilon/2$$ cho ra lỗi tối đa là $$\varepsilon/2<\varepsilon$$ đối với tất cả các loại $$n$$ đủ lớn.

**Ví dụ.** Về $$[0,1]$$, xem xét $$f_n(x)=x^n$$. Ở mỗi số cố định là $$x<1$$, $$x^n\to0$$, trong khi $$f_n(1)=1$$ cho mỗi $$n$$. Biên điểm là

$$
f(x)=
\begin{cases}
0, & 0\le x<1,\\
1, & x=1.
\end{cases}
$$

Đối với mỗi cố định $$n$$, lỗi trên $$[0,1)$$ là $$x^n$$, gần $$1$$ như $$x\uparrow1$$. Trầm lẫn ở $$1$$ chính là không. Do đó $$\sup_{x\in[0,1]}\lvert f_n(x)-f(x)\rvert=1$$ cho mỗi $$n$$, do đó sự hội tụ chỉ là điểm. Ví dụ về sự hội tụ đồng nhất trong cùng một lĩnh vực, lấy $$g_n(x)=x/n$$. Khoảng cách tối cao của nó từ hàm không là $$1/n\to0$$.

### Tính chất của hội tụ điểm và hội tụ đều {#properties-of-pointwise-and-uniform-convergence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sự độc đáo và kết hợp tuyến tính)</p>

Một giới hạn theo chiều điểm là duy nhất, do đó một giới hạn đồng nhất cũng là duy nhất. Nếu $$f_n\to f$$ và $$g_n\to g$$ là điểm, thì $$af_n+bg_n\to af+bg$$ là điểm cho mỗi $$a,b\in\mathbb R$$. Nếu cả hai chuỗi hội tụ một cách đồng đều, kết hợp tuyến tính hội tụ một cách đồng đều.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ở mỗi $$x$$ cố định, chuỗi $$(f_n(x))$$ thực có tối đa một giới hạn. Đối với các kết hợp tuyến tính, sự bất đẳng thức tam giác cho

$$
\lvert (af_n+bg_n)(x)-(af+bg)(x)\rvert
\le \lvert a\rvert\,\lvert f_n(x)-f(x)\rvert
   +\lvert b\rvert\,\lvert g_n(x)-g(x)\rvert.
$$

Đối với sự hội tụ theo hướng điểm, bên phải có xu hướng đi đến 0 tại mỗi $$x$$ cố định. Đối với sự hội tụ đồng nhất, mỗi lỗi ở bên phải có một bound độc lập với $$x$$ có xu hướng đến 0. Số lượng cân nặng của chúng cho thấy đồng phục được kết thúc cho phía bên trái.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hội tụ trên miền hữu hạn)</p>

Nếu $$E$$ là hữu hạn, thì $$f_n\to f$$ chỉ số trên $$E$$ nếu và chỉ nếu $$f_n\to f$$ đồng đều trên $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự hội tụ thống nhất có nghĩa là sự hội tụ theo hướng điểm. Đối với ngược lại, cố định $$\varepsilon>0$$. Đối với mỗi $$x\in E$$, sự hội tụ theo hướng điểm cho ra một chỉ số $$N_x$$ vượt qua đó sai lầm ở $$x$$ là dưới $$\varepsilon$$. Tối đa $$N=\max_{x\in E}N_x$$ tồn tại vì $$E$$ là hữu hạn. Đối với mỗi $$n\ge N$$ và mỗi $$x\in E$$, ta có $$n\ge N_x$$, vì vậy lỗi dưới $$\varepsilon$$ cùng một lúc ở tất cả các điểm.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kiểm toán Cauchy thống nhất)</p>

Một chuỗi các hàm giá trị thực $$(f_n)$$ hội tụ một cách đồng nhất với một hàm trên $$E$$ nếu và chỉ khi

$$
\forall\varepsilon>0,\quad
\exists N\in\mathbb N,\quad
\forall m,n\ge N,\quad
\forall x\in E,\qquad
\lvert f_n(x)-f_m(x)\rvert<\varepsilon.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f_n\to f$$ đồng đều, chọn $$N$$ để mỗi lỗi $$\lvert f_n(x)-f(x)\rvert$$ dưới $$\varepsilon/2$$ cho mỗi $$n\ge N$$ và $$x\in E$$. Sự bất đẳng thức tam giác sau đó giới hạn $$\lvert f_n(x)-f_m(x)\rvert$$ bằng tổng của hai sai lầm.

Ngược lại, tiêu chí làm cho $$(f_n(x))$$ là một chuỗi Cauchy cho mỗi $$x$$. Sự hoàn chỉnh của $$\mathbb R$$ cho ra $$f(x)=\lim_{m\to\infty}f_m(x)$$. Chọn $$N$$ bằng cách sử dụng tiêu chí với dung lượng $$\varepsilon/2$$. Đối với mỗi $$n\ge N$$ và mỗi $$x\in E$$, lấy $$m\to\infty$$ trong ranh giới sẽ là $$\lvert f_n(x)-f(x)\rvert\le\varepsilon/2<\varepsilon$$. Điều này chứng minh sự hội tụ đồng nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục của giới hạn đều)</p>

Cho $$(E,d)$$ là một không gian mêtric. Nếu mỗi $$f_n$$ là liên tục tại $$x_0\in E$$ và $$f_n\to f$$ đồng đều trên $$E$$, thì $$f$$ là liên tục tại $$x_0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$\varepsilon>0$$, xác định chỉ số $$N$$, trong đó $$\lvert f_N(x)-f(x)\rvert<\varepsilon/3$$ cho mỗi $$x\in E$$. Sự liên tục của hàm cố định $$f_N$$ này tạo ra $$\delta>0$$ do đó $$d(x,x_0)<\delta$$ có nghĩa là $$\lvert f_N(x)-f_N(x_0)\rvert<\varepsilon/3$$. Đối với loại $$x$$,

$$
\begin{aligned}
\lvert f(x)-f(x_0)\rvert
&\le \lvert f(x)-f_N(x)\rvert
    +\lvert f_N(x)-f_N(x_0)\rvert
    +\lvert f_N(x_0)-f(x_0)\rvert\\
&<\varepsilon.
\end{aligned}
$$

</details>

Dòng $$f_n(x)=x^n$$ trên cho một ví dụ phản đối cho sự hội tụ theo chiều điểm. Mỗi $$f_n$$ là liên tục ở $$[0,1]$$, và giới hạn hướng điểm là không liên tục tại $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sự hội tụ và khả tích đều trên một không gian độ đo hữu hạn)</p>

Hãy để $$(E,\mathcal F,\mu)$$ đáp ứng $$\mu(E)<\infty$$. Nếu mỗi $$f_n$$ là khả tích và $$f_n\to f$$ đồng nhất trên $$E$$, thì $$f$$ là khả tích và

$$
\lim_{n\to\infty}\int_E f_n\,d\mu=\int_E f\,d\mu.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Biên $$f$$ đo được như là một giới hạn điểm của các hàm đo được. Theo sự hội tụ đồng nhất, có chỉ số $$N$$ trong đó chỉ số $$\lvert f-f_N\rvert\le1$$ trên $$E$$. Do đó $$\lvert f\rvert\le\lvert f_N\rvert+1$$, tích tích của nó là hữu hạn vì $$f_N$$ khả tích và $$\mu(E)<\infty$$. Đối với mỗi $$n$$ đủ lớn,

$$
\left\lvert\int_E f_n\,d\mu-\int_E f\,d\mu\right\rvert
\le \int_E\lvert f_n-f\rvert\,d\mu
\le \mu(E)\sup_{x\in E}\lvert f_n(x)-f(x)\rvert
\longrightarrow 0.
$$

</details>

Chỉ riêng sự hội tụ theo hướng điểm cho phép lỗi vẫn lớn trong khoảng thu hẹp. [ví dụ về khoảng cách thu hẹp]({{ '/vi/writing/probability/lebesgue-integral/#pointwise-convergence-alone-cannot-justify-an-interchange' | relative_url }}) hội tụ theo hướng điểm đến không trên $$[0,1]$$ và có tích phân $$1$$ cho mỗi $$n$$.

### Các lớp tương đương hầu khắp nơi và chuẩn ứng viên {#almost-everywhere-classes-and-candidate-norms}

Đặt một [đo không gian]({{ '/vi/writing/probability/measure-space/' | relative_url }}) $$(E,\mathcal F,\mu)$$. Ta làm việc với các hàm giá trị thực được đo ở đây. Hãy viết $$f\sim g$$ nếu là $$\mu(\{x:f(x)\ne g(x)\})=0$$. Đây là mối quan hệ tương đương. Sự phản xạ và đối xứng bắt nguồn từ sự bình đẳng, và sự chuyển tiếp bắt nguồn từ $$\{f\ne h\}\subseteq\{f\ne g\}\cup\{g\ne h\}$$. Viết $$[f]$$ cho lớp $$f$$. Nếu $$f,f'$$ và $$g,g'$$ gần như ở mọi nơi trong cặp tương ứng của họ, thì $$af+bg=af'+bg'$$ bên ngoài sự kết hợp của hai tập hợp đặc biệt của họ. Do đó, việc cộng và nhân đúc đường độ có thể được định nghĩa bằng cách sử dụng đại diện.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Các không gian hàm Lebesgue)</p>

Đối với giá trị thực đo $$f$$, xác định

$$
\lVert f\rVert_p=\left(\int_E\lvert f\rvert^p\,d\mu\right)^{1/p},
\quad 1\le p<\infty,
\qquad
\lVert f\rVert_\infty
=\inf\{M\in[0,\infty):\mu(\{\lvert f\rvert>M\})=0\}.
$$

Đối với $$p=\infty$$, đây là **tối cao thiết yếu của $$\lvert f\rvert$$**, với số lượng tối thiểu của tập rỗng được coi là $$+\infty$$. Đối với $$1\le p\le\infty$$, định nghĩa là $$L^p(E,\mathcal F,\mu)=\{[f]:\lVert f\rVert_p<\infty\}$$. Ta sử dụng $$\lVert[f]\rVert_p=\lVert f\rVert_p$$ và thường viết $$f$$ cho lớp khi ý nghĩa rõ ràng.

</div>

Các đại diện bình đẳng gần như ở mọi nơi cung cấp tích phân của $$\lvert f\rvert^p$$ và các ranh giới thiết yếu tương tự. Nếu $$b=\lVert f\rVert_\infty<\infty$$, chọn một đường biên thiết yếu dưới $$b+1/k$$ cho mỗi số nguyên tích cực $$k$$. Ngoài sự hợp nhất của các tập có độ đo không ngoại lệ ta có $$\lvert f\rvert\le b+1/k$$ cho mỗi $$k$$, và do đó là $$\lvert f\rvert\le b$$. Điều này biện minh cho việc sử dụng bản thân infimum như một gần như ở mọi nơi.

Ví dụ, trên $$[0,1]$$ với biện pháp Lebesgue, $$f=\mathbf 1_{\{0\}}$$ có $$\lVert f\rVert_{\mathrm{sup}}=1$$ và $$\lVert f\rVert_p=0$$ cho mỗi $$p$$ trên. Nhóm của nó là nguyên tố không của mỗi $$L^p$$. Đặc biệt, chuẩn tối cao được sử dụng cho sự hội tụ đồng nhất bình thường thấy giá trị ở $$0$$, trong khi mức tối cao thiết yếu được sử dụng cho $$L^\infty$$ bỏ qua tập hợp nòng không này.

### Bất đẳng thức Young {#youngs-inequality}

Các biểu thức $$p,q\in(1,\infty)$$ là **kết hợp** nếu $$1/p+1/q=1$$. Ta cũng lấy $$1$$ và $$\infty$$ để kết hợp, sử dụng $$1/\infty=0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Bổ đề</span> (Sự bất đẳng thức của trẻ đối với sản phẩm)</p>

Nếu $$1<p,q<\infty$$ và $$a,b\ge0$$ là kết hợp, thì

$$
ab\le\frac{a^p}{p}+\frac{b^q}{q},
$$

với sự bình đẳng chính xác khi $$a^p=b^q$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$b=0$$, thông báo này bắt nguồn từ $$a^p\ge0$$. Đối với $$b>0$$, dẫn xuất của $$u\mapsto u^p/p-ub$$ là $$u^{p-1}-b$$ cho $$u>0$$. Nó là âm trước $$u_*=b^{1/(p-1)}$$ và tích cực sau đó, do đó hàm đạt mức tối thiểu của nó ở $$[0,\infty)$$ tại $$u_*$$. Tại thời điểm đó, $$u_*^p=u_*b=b^q$$ và tối thiểu là $$b^q(1/p-1)=-b^q/q$$. Thay thế $$u=a$$ mang lại giới hạn, và các tối thiểu hóa độc đáo cung cấp điều kiện bình đẳng.

</details>

### Các bất đẳng thức Hölder và Cauchy–Schwarz {#hölder-and-cauchyschwarz}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức Hölder)</p>

Đối với các biểu thức kết hợp $$p,q\in[1,\infty]$$, nếu $$f\in L^p$$ và $$g\in L^q$$, thì $$fg$$ khả tích và

$$
\int_E\lvert fg\rvert\,d\mu\le\lVert f\rVert_p\lVert g\rVert_q.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu bất kỳ chuẩn nào là không, chức năng của nó là không gần như ở mọi nơi. Đối với các nhân tố hữu hạn, điều này theo dõi từ tiêu chí nguyên tử không đối với các hàm không âm được áp dụng cho sức mạnh tương ứng. Đối với số biểu thức $$\infty$$, nó theo sau từ hầu hết mọi nơi bị ràng buộc bởi tối cao thiết yếu. Trong cả hai trường hợp, sản phẩm có số nguyên tố 0.

Nếu $$p=1$$ và $$q=\infty$$, sử dụng $$\lvert fg\rvert\le\lVert g\rVert_\infty\lvert f\rvert$$ hầu như ở mọi nơi và tích hợp. Các trường hợp $$p=\infty$$ và $$q=1$$ tiếp theo là trao đổi các chức năng.

Đối với các chuẩn hữu hạn $$p,q>1$$ và tích cực, áp dụng bất đẳng thức của Young tại mỗi điểm cho $$a=\lvert f\rvert/\lVert f\rVert_p$$ và $$b=\lvert g\rvert/\lVert g\rVert_q$$. Kể từ năm $$\int_Ea^p\,d\mu=\int_Eb^q\,d\mu=1$$, tích hợp cho

$$
\int_E\frac{\lvert fg\rvert}{\lVert f\rVert_p\lVert g\rVert_q}\,d\mu
\le\frac1p+\frac1q=1.
$$

Bội nhân bằng hai chuẩn dương hữu hạn mang lại kết quả.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Bất đẳng thức Cauchy–Schwarz)</p>

Đối với $$f,g\in L^2$$,

$$
\left\lvert\int_E fg\,d\mu\right\rvert
\le\int_E\lvert fg\rvert\,d\mu
\le\lVert f\rVert_2\lVert g\rVert_2.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các biểu thức $$p=q=2$$ là kết hợp. Hölder cho phép kết hợp của $$fg$$ và đường ranh thứ hai. Sử dụng sự bất đẳng thức giá trị tuyệt đối cho phần integral Lebesgue cho $$fg$$ để có được điểm đầu tiên.

</details>

### Bất đẳng thức Minkowski và các tiên đề của chuẩn {#minkowski-and-the-norm-axioms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự bất đẳng thức của Minkowski)</p>

Nếu $$1\le p\le\infty$$ và $$f,g\in L^p$$, thì $$f+g\in L^p$$ và

$$
\lVert f+g\rVert_p\le\lVert f\rVert_p+\lVert g\rVert_p.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$p=1$$, tích hợp $$\lvert f+g\rvert\le\lvert f\rvert+\lvert g\rvert$$. Đối với $$p=\infty$$, đường $$\lvert f+g\rvert$$ hầu khắp nơi bởi $$\lVert f\rVert_\infty+\lVert g\rVert_\infty$$. Cả hai ước tính đều chứng minh sự hữu hạn cần thiết cũng như sự bất đẳng thức.

Đối với $$1<p<\infty$$, đặt $$h=f+g$$. Sự trộn nhịp của $$t\mapsto t^p$$ trên $$[0,\infty)$$ cho

$$
\lvert h\rvert^p
\le (\lvert f\rvert+\lvert g\rvert)^p
\le 2^{p-1}(\lvert f\rvert^p+\lvert g\rvert^p).
$$

Điều này chứng minh rằng $$\lVert h\rVert_p$$ là hữu hạn trước khi sử dụng trong các ước tính sau. Nếu nó là không thì sự bất đẳng thức đã tồn tại.

Nếu là $$\lVert h\rVert_p>0$$, hãy để cho $$q=p/(p-1)$$. Kể từ $$(p-1)q=p$$, hàm $$\lvert h\rvert^{p-1}$$ thuộc về $$L^q$$ với chuẩn $$\lVert h\rVert_p^{p-1}$$. Sử dụng sự bất đẳng thức tam giác hướng điểm và áp dụng Hölder riêng biệt cho mỗi thuật ngữ để có được

$$
\begin{aligned}
\lVert h\rVert_p^p
&\le\int_E(\lvert f\rvert+\lvert g\rvert)\lvert h\rvert^{p-1}\,d\mu\\
&\le(\lVert f\rVert_p+\lVert g\rVert_p)\lVert h\rVert_p^{p-1}.
\end{aligned}
$$

Chia bằng $$\lVert h\rVert_p^{p-1}$$ chứng minh kết quả.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các quy tắc của Lebesgue)</p>

Đối với mỗi $$1\le p\le\infty$$, không gian $$L^p$$ là một không gian vectơ được chuẩn hóa dưới $$\lVert\cdot\rVert_p$$. Métric của nó là $$d_p([f],[g])=\lVert f-g\rVert_p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$p$$ hữu hạn, tính toán $$\lvert a\rvert^p$$ từ tích phân chứng minh sự đồng nhất. Đối với $$p=\infty$$ và $$a\ne0$$, các giới hạn thiết yếu của $$af$$ được đạt được bằng cách nhân số của $$f$$ bằng $$\lvert a\rvert$$, do đó, quy mô infima của chúng bằng cùng một nhân tố. Đối với $$a=0$$, chuẩn bị biến mất. Do đó, nhân đúc quy mô bảo tồn $$L^p$$, và Minkowski chứng minh bao đóng đối với cộng và bất đẳng thức tam giác. Như trong chứng minh của Hölder, một chuẩn nòng không buộc $$f=0$$ gần như ở mọi nơi, đó là chính xác $$[f]=[0]$$. Công thức số liệu bắt nguồn từ việc mô tả các số liệu được quy định bởi chuẩn.

</details>

### Độ đo đếm và các chuẩn theo tọa độ {#counting-measure-and-coordinate-norms}

Với phép tính trên $$\mathbb N$$, một tập có độ đo không phải là trống, và $$L^p$$ trở thành không gian chuỗi $$\ell^p$$. Tỷ lệ của nó là $$(\sum_i\lvert x_i\rvert^p)^{1/p}$$ cho số $$p$$ hữu hạn và $$\sup_i\lvert x_i\rvert$$ cho số $$p=\infty$$. Đo lường đếm trên $$\{1,\ldots,n\}$$ cho ra các công thức tương tự trên các vectơ thực hữu hạn, và tối đa trở thành tối đa. Đối với các vectơ phức tạp, các công thức này cũng xác định các chuẩn mực, vì chứng minh của Minkowski chỉ sử dụng sự bất đẳng thức tam giác cho mô-đun và Hölder áp dụng cho số lượng không âm.

Đối với số hữu hạn $$p$$, giữ một thuật ngữ lớn nhất và giới hạn mọi thuật ngữ bằng lớn nhất sẽ tạo ra $$\lVert x\rVert_\infty\le\lVert x\rVert_p\le n^{1/p}\lVert x\rVert_\infty$$. Điều này làm cho so sánh chiều hữu hạn rõ ràng và cho thấy $$\lim_{p\to\infty}\lVert x\rVert_p=\lVert x\rVert_\infty$$. Đặc biệt, $$p=2$$ cho phép chiều dài Euclidean, trong khi $$p=1$$ và $$p=\infty$$ cho phép tổng và các chuẩn tối đa được giới thiệu trước đó.

Điểm cuối dưới $$p=1$$ quan trọng. Đối với $$0<p<1$$, cùng công thức năng lượng trên hai tọa độ gán kích thước $$1$$ cho mỗi $$(1,0)$$ và $$(0,1)$$, nhưng gán kích thước $$2^{1/p}>2$$ cho tổng của chúng. Do đó, sự bất đẳng thức tam giác không thể đạt được ở phạm vi này.

### Nửa chuẩn {#seminorms}

Đối với $$1\le p\le\infty$$, hãy cho $$\mathcal L^p=\{f:E\to\mathbb R:f\text{ is measurable and }\lVert f\rVert_p<\infty\}$$, với sự bình đẳng được hiểu theo cách chính xác. Trên không gian này, công thức $$f\mapsto\lVert f\rVert_p$$ của Lebesgue là **seminorm**. Nó không âm tính và hoàn toàn đồng nhất và đáp ứng sự bất đẳng thức tam giác của Minkowski. Sự phân biệt liên quan đến sự xác định.

$$
\lVert f\rVert_p=0\iff f=0\quad \mu\text{-almost everywhere}.
$$

Ví dụ, đối với $$[0,1]$$ với biện pháp Lebesgue, lấy $$f=\mathbf 1_{\mathbb Q\cap[0,1]}$$. Nó lấy giá trị $$1$$ tại mỗi điểm hợp lý, nhưng $$\lVert f\rVert_p=0$$ cho mỗi $$1\le p\le\infty$$ bởi vì bộ đếm có thước 0

Chuyển sang các lớp tương đương trong $$L^p$$ xác định các hàm phù hợp hầu như ở mọi nơi. Ánh xạ $$[f]\mapsto\lVert f\rVert_p$$ được tạo ra được định nghĩa rõ ràng và đáp ứng $$\lVert[f]\rVert_p=0\iff[f]=[0]$$. Do đó, công thức tương tự xác định một **chuẩn** trên $$L^p$$.

## Tính đầy đủ của các không gian Lebesgue {#completeness-of-the-lebesgue-spaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đầy đủ của các không gian Lebesgue)</p>

Đối với mỗi $$1\le p\le\infty$$, $$L^p(E,\mathcal F,\mu)$$ là một không gian Banach.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$(f_n)$$ là Cauchy trong $$L^p$$. Chọn một chuỗi tăng của chỉ số $$n_k$$ như là $$\lVert f_{n_{k+1}}-f_{n_k}\rVert_p\le2^{-k}$$ cho mỗi $$k\ge1$$. Để làm điều đó, bắt đầu với $$n_0=0$$. Đối với mỗi $$k$$, chọn một ngưỡng vượt qua mà mỗi cặp thuật ngữ có khoảng cách tối đa là $$2^{-k}$$, và chọn $$n_k$$ vượt ra khỏi ngưỡng đó và vượt ra ngoài $$n_{k-1}$$.

Chọn đại diện đo được và để cho $$u_k=\lvert f_{n_{k+1}}-f_{n_k}\rvert$$. Đối với $$m\ge k$$, hãy viết $$S_{k,m}=\sum_{j=k}^m u_j$$. Bằng cách sử dụng Minkowski nhiều lần,

$$
\lVert S_{k,m}\rVert_p\le\sum_{j=k}^m2^{-j}\le 2^{1-k}.
$$

Định nghĩa $$G_k=\sum_{j=k}^{\infty}u_j$$ là giới hạn tăng điểm của $$S_{k,m}$$. Đối với $$p$$ hữu hạn, sự hội tụ đơn điệu áp dụng cho $$S_{k,m}^p$$ sẽ tạo ra $$\int_E G_k^p\,d\mu\le(2^{1-k})^p$$. Đặc biệt, $$G_1$$ là hữu hạn hầu như ở khắp mọi nơi. Đối với $$p=\infty$$, mỗi $$S_{k,m}$$ bị chặn bởi $$2^{1-k}$$ hầu như ở khắp mọi nơi. Việc kết hợp các tập hợp đặc biệt trên nhiều cặp $$(k,m)$$ có thể được đưa ra một tập có độ đo không đơn lẻ mà bên ngoài mỗi giới hạn giữ. Nếu lấy giới hạn ở $$m$$ sẽ có $$G_k\le2^{1-k}$$ ở đó.

Bên ngoài một tập đo được có độ đo không, nơi $$G_1$$ có thể vô hạn, chuỗi sự khác biệt $$\sum_{j\ge1}(f_{n_{j+1}}-f_{n_j})$$ hội tụ tuyệt đối. Cho $$f$$ là $$f_{n_1}$$ cộng với tổng này ở đó, và xác định nó là 0 trên tập có độ đo không. Các bộ phận tổng rút gọn, do đó $$f$$ là giới hạn điểm của đại diện đo $$f_{n_k}$$ được đặt lên không trên tập có độ đo không. Theo cận của phần đuôi, $$\lvert f-f_{n_k}\rvert\le G_k$$ hầu khắp nơi, nên là $$\lVert f-f_{n_k}\rVert_p\le2^{1-k}$$. Đặc biệt, $$f-f_{n_1}$$ có chuẩn hữu hạn và $$f\in L^p$$.

Với $$\varepsilon>0$$, chọn ngưỡng Cauchy $$N$$ cho $$\varepsilon/2$$ và sau đó chọn $$k$$ với $$n_k\ge N$$ và $$2^{1-k}<\varepsilon/2$$. Đối với bất kỳ $$n\ge N$$,

$$
\lVert f_n-f\rVert_p
\le\lVert f_n-f_{n_k}\rVert_p+\lVert f_{n_k}-f\rVert_p
<\varepsilon.
$$

Do đó, chuỗi đầy đủ hội tụ vào $$L^p$$.

</details>

### Tích vô hướng trên không gian thực các hàm khả tích bình phương {#the-inner-product-on-the-real-square-integrable-space}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Không gian Hilbert của các hàm khả tích vuông)</p>

Trên thực $$L^2$$, công thức $$\langle f,g\rangle=\int_E fg\,d\mu$$ xác định một sản phẩm bên trong với $$\lVert f\rVert_2=\sqrt{\langle f,f\rangle}$$. A **Không gian Hilbert** là một không gian sản phẩm bên trong hoàn chỉnh cho chuẩn được tạo ra bởi sản phẩm bên trong của nó. Do đó $$L^2$$ là một không gian Hilbert.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cauchy – Schwarz đảm bảo rằng $$fg$$ khả tích. Thay đổi đại diện trên các tập có độ đo không đo được để lại sản phẩm không thay đổi hầu như ở mọi nơi, điều này giữ nguyên phần integral. Sự nhân số thực là chuyển đổi, vì vậy sự kết hợp là đối xứng. Sự tuyến tính của khả tích mang lại tính tuyến tính trong mỗi lập luận. Cuối cùng, $$\langle f,f\rangle=\int_E f^2\,d\mu=\lVert f\rVert_2^2$$, không âm và biến mất chính xác ở lớp không. Các định lý tính toàn vẹn cho $$p=2$$ cung cấp các thuộc tính không gian Hilbert.

</details>

Trên không gian xác suất, các chuẩn mực tương tự đo lường các biến ngẫu nhiên. Ví dụ, $$\lVert X\rVert_1=\mathbb E[\lvert X\rvert]$$ đo là kích thước tuyệt đối và $$\lVert X\rVert_2=(\mathbb E[X^2])^{1/2}$$ đo kích thước gốc-bản trung bình vuông. Điều này cho phép ta nghiên cứu liệu các so sánh với một biến ngẫu nhiên có hội tụ trong kích thước liên quan đến vấn đề hay không.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
