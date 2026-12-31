---
title: "Nền tảng – Không gian tôpô"
slug: topo-space
topics: [probability]
order: 20
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong bài [Không gian metric]({{ '/vi/writing/probability/metric-space/' | relative_url }}), ta dùng các dạng cầu mở (open ball) để xác định tập mở. Chỉ từ họ các tập mở, ta đã có thể định nghĩa bao đóng, sự hội tụ và tính liên tục. Không gian tôpô lấy chính họ tập mở làm điểm xuất phát, nên những khái niệm này còn áp dụng được khi họ tập mở không do metric nào sinh ra.

Trong bài này, ta quy ước $$\mathbb N=\{1,2,\ldots\}$$ và ký hiệu $$\mathcal P(E)$$ là tập tất cả các tập con của $$E$$. Phần bù luôn được lấy trong không gian đang xét.

## Tôpô và tập mở (open set) {#topologies-and-open-sets}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian tôpô)</p>

Cho $$E$$ là một tập hợp. Họ $$\mathcal T\subseteq\mathcal P(E)$$ là một **tôpô** trên $$E$$ nếu thỏa mãn các tiên đề sau.

1. $$\varnothing,E\in\mathcal T$$.
2. Với mọi họ $$(U_i)_{i\in I}$$ gồm các phần tử của $$\mathcal T$$, ta có $$\displaystyle\bigcup_{i\in I}U_i\in\mathcal T$$.
3. Với mọi họ hữu hạn $$U_1,\ldots,U_n\in\mathcal T$$, ta có $$\displaystyle\bigcap_{i=1}^n U_i\in\mathcal T$$.

Cặp $$(E,\mathcal T)$$ là một **không gian tôpô** (topological space). Tập $$U$$ là **mở** nếu $$U\in\mathcal T$$. Tập $$F\subseteq E$$ là **đóng** nếu $$E\setminus F\in\mathcal T$$. Một tập có thể **vừa mở vừa đóng** (clopen).

</div>

Hợp tùy ý của các tập mở vẫn mở, còn giao chỉ được bảo đảm mở khi lấy hữu hạn tập. Chẳng hạn, trên $$\mathbb R$$ với tôpô thông thường, giao của các khoảng mở $$(-1/n,1/n)$$ là $$\{0\}$$. Thật vậy, mọi khoảng đều chứa $$0$$. Với mỗi $$x\ne 0$$, chọn $$n>1/\lvert x\rvert$$ thì khoảng tương ứng không chứa $$x$$. Mọi khoảng mở quanh $$0$$ đều chứa điểm khác $$0$$, nên giao này không mở.

Trên $$E=\{a,b\}$$, ba họ $$\{\varnothing,E\}$$, $$\{\varnothing,\{a\},E\}$$ và $$\mathcal P(E)$$ là ba tôpô khác nhau. Xét họ ở giữa. Hợp của một họ con bằng $$E$$ nếu có thành viên bằng $$E$$. Nếu không, hợp bằng $$\{a\}$$ khi có thành viên là $$\{a\}$$, và bằng tập rỗng trong trường hợp còn lại. Giao hữu hạn bằng tập rỗng nếu có thành viên rỗng. Nếu không, giao bằng $$\{a\}$$ khi có thành viên là $$\{a\}$$, và bằng $$E$$ trong trường hợp còn lại.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô mịn hơn và thô hơn)</p>

Với hai tôpô $$\mathcal T_1,\mathcal T_2$$ trên cùng một tập, $$\mathcal T_2$$ **mịn hơn** $$\mathcal T_1$$ nếu $$\mathcal T_1\subseteq\mathcal T_2$$. Khi đó $$\mathcal T_1$$ **thô hơn** $$\mathcal T_2$$.

</div>

Quan hệ bao hàm là một thứ tự bộ phận trên các tôpô của cùng một tập. Mỗi tôpô bao hàm chính nó, và hai tôpô bao hàm lẫn nhau thì bằng nhau. Nếu $$\mathcal T_1\subseteq\mathcal T_2\subseteq\mathcal T_3$$, mọi phần tử của $$\mathcal T_1$$ cũng là phần tử của $$\mathcal T_3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xác định tôpô qua các tập đóng)</p>

Họ $$\mathcal C\subseteq\mathcal P(E)$$ là họ các tập đóng (closed set) của một tôpô nếu và chỉ nếu $$\varnothing,E\in\mathcal C$$, đồng thời giao tùy ý của các phần tử của $$\mathcal C$$ vẫn thuộc $$\mathcal C$$ và hợp hữu hạn của các phần tử của $$\mathcal C$$ vẫn thuộc $$\mathcal C$$. Tôpô tương ứng là $$\{E\setminus F:F\in\mathcal C\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal C$$ là họ các tập đóng của một tôpô. Phần bù của $$E$$ và $$\varnothing$$ đều mở, nên cả hai tập đều đóng. Với mỗi họ tập đóng $$F_i$$, định luật De Morgan cho

$$
E\setminus\bigcap_i F_i=\bigcup_i(E\setminus F_i).
$$

Vế phải là hợp của các tập mở, nên phần bù của giao là tập mở. Do đó giao là tập đóng. Với một họ hữu hạn, định luật De Morgan cũng cho

$$
E\setminus\bigcup_{i=1}^n F_i=\bigcap_{i=1}^n(E\setminus F_i).
$$

Vế phải là giao hữu hạn của các tập mở nên mở. Vì vậy, hợp hữu hạn ở vế trái là tập đóng.

Ngược lại, giả sử $$\mathcal C$$ thỏa mãn ba điều kiện đã nêu và đặt $$\mathcal T=\{E\setminus F:F\in\mathcal C\}$$. Lấy phần bù của $$E$$ và $$\varnothing$$, ta thấy cả hai tập đều thuộc $$\mathcal T$$. Theo định luật De Morgan, hợp tùy ý của các phần tử của $$\mathcal T$$ là phần bù của một giao các phần tử của $$\mathcal C$$. Tương tự, giao hữu hạn của các phần tử của $$\mathcal T$$ là phần bù của một hợp hữu hạn các phần tử của $$\mathcal C$$. Nhờ các giả thiết về $$\mathcal C$$, cả hai kết quả đều thuộc $$\mathcal T$$. Vậy $$\mathcal T$$ là một tôpô và họ các tập đóng của nó chính là $$\mathcal C$$, vì lấy phần bù hai lần cho lại tập ban đầu.

</details>

## Lân cận, bao đóng, phần trong và biên {#neighborhoods-closure-interior-and-boundary}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lân cận)</p>

Tập con $$N\subseteq E$$ là một **lân cận** (neighborhood) của $$x$$ nếu có một tập mở chứa $$x$$ và nằm trọn trong $$N$$.

$$
N\text{ là lân cận của }x
\quad\Longleftrightarrow\quad
\exists U\in\mathcal T,\quad x\in U\subseteq N.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng tập mở qua lân cận)</p>

Tập $$U\subseteq E$$ mở nếu và chỉ nếu nó là lân cận của mỗi điểm $$x\in U$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$U$$ mở thì chính nó là một lân cận mở của mỗi điểm thuộc nó. Ngược lại, giả sử $$U$$ là lân cận của mỗi $$x\in U$$. Khi đó, mỗi $$x$$ nằm trong một tập mở chứa trong $$U$$. Do vậy, hợp của tất cả các tập mở nằm trong $$U$$ bằng $$U$$. Hợp này là tập mở theo tiên đề tôpô, kể cả khi $$U=\varnothing$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bao đóng)</p>

**Bao đóng** (closure) của $$A\subseteq E$$ là giao của tất cả các tập đóng chứa $$A$$.

$$
\overline A=\bigcap\{F\subseteq E\mid E\setminus F\in\mathcal T,\ A\subseteq F\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phần trong)</p>

**Phần trong** (interior) của $$A\subseteq E$$ là hợp của tất cả các tập mở nằm trong $$A$$.

$$
\operatorname{int}(A)=\bigcup\{U\in\mathcal T\mid U\subseteq A\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Biên)</p>

**Biên** của $$A$$ gồm các điểm thuộc bao đóng nằm ngoài phần trong của tập.

$$
\partial A=\overline A\setminus\operatorname{int}(A).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng bao đóng, phần trong và biên qua lân cận)</p>

Cho $$(E,\mathcal T)$$ là một không gian tôpô và $$A\subseteq E$$. Ký hiệu $$\mathcal N(x)$$ là họ các lân cận của $$x$$.

$$
\mathcal N(x)=\{N\subseteq E\mid \exists U\in\mathcal T,\ x\in U\subseteq N\}.
$$

Bao đóng là tập đóng nhỏ nhất chứa $$A$$.

$$
\begin{aligned}
A&\subseteq\overline A,\qquad E\setminus\overline A\in\mathcal T,\\
\forall F\subseteq E,\quad
(A\subseteq F\ \land\ E\setminus F\in\mathcal T)
&\ \Longrightarrow\ \overline A\subseteq F.
\end{aligned}
$$

Phần trong là tập mở lớn nhất nằm trong $$A$$.

$$
\begin{aligned}
\operatorname{int}(A)&\subseteq A,\qquad \operatorname{int}(A)\in\mathcal T,\\
\forall U\in\mathcal T,\quad U\subseteq A
&\ \Longrightarrow\ U\subseteq\operatorname{int}(A).
\end{aligned}
$$

Với mỗi $$x\in E$$, ta có các tiêu chuẩn sau để xác định điểm đó thuộc bao đóng, phần trong hay biên.

$$
\begin{aligned}
x\in\overline A
&\ \Longleftrightarrow\ \forall N\in\mathcal N(x),\ N\cap A\ne\varnothing,\\
x\in\operatorname{int}(A)
&\ \Longleftrightarrow\ A\in\mathcal N(x)
\ \Longleftrightarrow\ \exists U\in\mathcal T,\ x\in U\subseteq A,\\
x\in\partial A
&\ \Longleftrightarrow\ \forall N\in\mathcal N(x),\
\bigl(N\cap A\ne\varnothing\ \land\ N\cap(E\setminus A)\ne\varnothing\bigr).
\end{aligned}
$$

Đặc biệt, biên là một tập đóng.

$$
\partial A=\overline A\cap\overline{E\setminus A},
\qquad E\setminus\partial A\in\mathcal T.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Họ các tập dùng để lấy giao trong định nghĩa $$\overline A$$ chứa $$E$$. Giao này là tập đóng, chứa $$A$$ và nằm trong mọi tập đóng chứa $$A$$. Tương tự, hợp xác định $$\operatorname{int}(A)$$ chứa mọi tập mở nằm trong $$A$$. Hợp này mở và vẫn nằm trong $$A$$.

Nếu $$x\notin\overline A$$ thì tập mở $$E\setminus\overline A$$ là một lân cận của $$x$$ rời $$A$$. Ngược lại, nếu có một lân cận của $$x$$ rời $$A$$, lấy một tập mở $$U$$ chứa $$x$$ và nằm trong lân cận đó. Khi ấy $$E\setminus U$$ là tập đóng chứa $$A$$, nên $$\overline A\subseteq E\setminus U$$ và $$x\notin\overline A$$.

Nếu $$x\in\operatorname{int}(A)$$ thì chính phần trong là một tập mở chứa $$x$$ và nằm trong $$A$$. Ngược lại, nếu có một tập mở nằm trong $$A$$ và chứa $$x$$, tập đó góp mặt trong hợp định nghĩa phần trong, nên $$x\in\operatorname{int}(A)$$.

Theo đặc trưng của phần trong, $$x\notin\operatorname{int}(A)$$ nếu và chỉ nếu mọi lân cận của $$x$$ đều chứa một điểm nằm ngoài $$A$$, tức là đều giao với $$E\setminus A$$. Kết hợp với đặc trưng của bao đóng, ta được điều kiện về biên và công thức biểu diễn biên dưới dạng giao của hai bao đóng. Cả hai bao đóng đều đóng, nên biên cũng đóng.

</details>

Trong tôpô thông thường trên $$\mathbb R$$, tập $$A=(0,1]$$ có $$\operatorname{int}(A)=(0,1)$$, $$\overline A=[0,1]$$ và $$\partial A=\{0,1\}$$. Quanh mỗi điểm của $$(0,1)$$ có một khoảng mở nằm trong $$A$$. Mọi khoảng mở quanh một đầu mút đều gặp cả $$A$$ lẫn phần bù của nó. Mỗi điểm bên ngoài $$[0,1]$$ có một khoảng mở rời $$A$$.

Xét $$A\subseteq E$$ và ký hiệu $$\mathcal N(x)$$ là họ các lân cận của $$x$$ trong $$E$$.

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-isolated-point.png' | relative_url }}" alt="Một đĩa mở màu xanh nằm cách điểm p. Đĩa nhỏ màu cam quanh p chỉ gặp tập A tại p." width="1440" height="630">
  <figcaption>Lân cận màu cam của \(p\) chỉ gặp \(A\) tại \(p\), nên \(p\) là điểm cô lập (isolated point) của \(A\).</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Điểm cô lập)</p>

Điểm $$x\in A$$ là **điểm cô lập của** $$A$$ nếu có một lân cận của $$x$$ chỉ gặp $$A$$ tại $$x$$.

$$
x\text{ cô lập trong }A
\quad\Longleftrightarrow\quad
x\in A\ \land\ \exists N\in\mathcal N(x),\ N\cap A=\{x\}.
$$

</div>

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-accumulation-point.png' | relative_url }}" alt="Ba lân cận tròn có cùng tâm x trên biên của đĩa mở màu xanh. Mỗi lân cận chứa một điểm màu cam trong đĩa, khác x." width="1440" height="630">
  <figcaption>Mọi lân cận của \(x=(1,0)\) đều gặp phần trong của đĩa. Các điểm màu cam cho thấy dù thu nhỏ lân cận, ta vẫn tìm được một điểm của \(A\) khác \(x\).</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Điểm tụ)</p>

Điểm $$x\in E$$ là một **điểm tụ** (accumulation point) (hay **điểm giới hạn** (limit point)) của $$A$$ nếu mỗi lân cận của $$x$$ chứa một điểm thuộc $$A$$ và khác $$x$$. Tập hợp tất cả các điểm tụ được gọi là **tập dẫn xuất** (derived set), ký hiệu $$A'$$.

$$
x\in A'
\quad\Longleftrightarrow\quad
\forall N\in\mathcal N(x),\ \exists y\in A,\qquad y\in N\ \land\ y\ne x.
$$

Nói cách khác, mọi lân cận của $$x$$ đều giao với $$A\setminus\{x\}$$. Theo đặc trưng của bao đóng qua lân cận, ta có

$$
x\in A'\quad\Longleftrightarrow\quad x\in\overline{A\setminus\{x\}}.
$$

</div>

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-adherent-points.png' | relative_url }}" alt="Hình bên trái gồm một đĩa mở và điểm p. Hình bên phải thêm đường tròn biên vào đĩa và vẫn giữ điểm p." width="1440" height="630">
  <figcaption>Các điểm dính của \(A\) tạo thành bao đóng \(\overline{A}=\bar B(0,1)\cup\{p\}\). Bao đóng chứa cả đường tròn biên và điểm cô lập \(p\).</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Điểm dính)</p>

Điểm $$x\in E$$ là một **điểm dính** (adherent point) của $$A$$ nếu mỗi lân cận của $$x$$ đều giao với $$A$$. Giao đó có thể chỉ chứa $$x$$.

$$
x\text{ là điểm dính của }A
\quad\Longleftrightarrow\quad
\forall N\in\mathcal N(x),\ N\cap A\ne\varnothing
\quad\Longleftrightarrow\quad
x\in\overline A.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bao đóng, điểm tụ và điểm cô lập)</p>

Bao đóng gồm các điểm của $$A$$ cùng với tất cả các điểm tụ của tập. Các điểm cô lập là những điểm thuộc $$A$$ nằm ngoài tập dẫn xuất.

$$
\overline A=A\cup A',
\qquad
\{x\in A\mid x\text{ cô lập trong }A\}=A\setminus A'.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x\in A$$, mỗi lân cận của $$x$$ gặp $$A$$ tại $$x$$. Nếu $$x\in A'$$, mỗi lân cận gặp $$A\setminus\{x\}$$ nên cũng gặp $$A$$. Vậy $$A\cup A'\subseteq\overline A$$. Ngược lại, nếu $$x\in\overline A\setminus A$$ thì mỗi lân cận gặp $$A=A\setminus\{x\}$$, nên $$x\in A'$$. Do đó $$\overline A=A\cup A'$$.

Lấy $$x\in A$$. Nếu $$x\notin A'$$ thì có một lân cận $$N$$ rời $$A\setminus\{x\}$$. Vì $$x\in N\cap A$$ nên $$N\cap A=\{x\}$$, tức là $$x$$ là điểm cô lập. Ngược lại, một lân cận như vậy rời $$A\setminus\{x\}$$, nên $$x\notin A'$$.

</details>

Xét $$A=(0,1)\cup\{2\}$$ trong tôpô thông thường của đường thẳng thực. Khoảng $$(3/2,5/2)$$ chỉ gặp $$A$$ tại $$2$$, nên $$2$$ là điểm cô lập. Mọi lân cận của một điểm thuộc $$[0,1]$$ đều chứa các điểm của $$(0,1)$$ khác điểm đó, nên $$[0,1]\subseteq A'$$. Mỗi điểm ngoài tập đóng $$[0,1]\cup\{2\}$$ có một lân cận rời $$A$$. Do đó $$A'=[0,1]$$ và $$\overline A=[0,1]\cup\{2\}$$. Đặc biệt, $$0$$ là điểm tụ nằm ngoài $$A$$, còn $$2$$ là điểm dính và cũng là điểm cô lập của $$A$$.

## Không gian con và cơ sở {#subspaces-and-bases}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định lý - Định nghĩa</span> (Tôpô con)</p>

Với $$A\subseteq E$$, **tôpô con** (subspace topology) trên tập này do $$\mathcal T$$ cảm sinh được xác định bởi

$$
\mathcal T_A=\{A\cap U\mid U\in\mathcal T\}.
$$

Mỗi phần tử của $$\mathcal T_A$$ được gọi là **mở tương đối** (relatively open) trong $$A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hai giao $$A\cap\varnothing$$ và $$A\cap E$$ lần lượt cho $$\varnothing$$ và $$A$$. Với một họ các tập $$V_i=A\cap U_i$$, hợp của chúng là $$A\cap\bigcup_i U_i$$, nên mở tương đối. Giao hữu hạn của các tập dạng này bằng $$A\cap\bigcap_{i=1}^n U_i$$, nên cũng mở tương đối. Vậy cả ba tiên đề tôpô đều được thỏa mãn. Lấy phần bù trong $$A$$, ta được $$A\setminus(A\cap U)=A\cap(E\setminus U)$$. Do đó, các tập đóng tương đối chính là giao của $$A$$ với các tập đóng trong $$E$$.

</details>

Xét $$A=[0,1]$$ trong đường thẳng thực với tôpô thông thường. Tập $$[0,1/2)=A\cap(-1,1/2)$$ mở tương đối. Phần bù của nó trong $$A$$ là $$[1/2,1]$$, nên phần bù này đóng tương đối. Nếu bản thân $$A$$ mở trong $$E$$ thì mọi tập mở tương đối $$A\cap U$$ cũng mở trong $$E$$ vì đó là giao của hai tập mở.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Cơ sở)</p>

Họ $$\mathcal B\subseteq\mathcal T$$ là một **cơ sở** của $$\mathcal T$$ nếu mỗi tập mở là hợp của các phần tử của $$\mathcal B$$. Tương đương, điều kiện này có thể phát biểu tại từng điểm như sau.

$$
\forall U\in\mathcal T,\ \forall x\in U,\
\exists B\in\mathcal B,\qquad x\in B\subseteq U.
$$

Nếu một tập mở là hợp của các phần tử cơ sở thì mỗi điểm $$x$$ của nó nằm trong ít nhất một phần tử trong hợp đó. Ngược lại, nếu điều kiện tại từng điểm được thỏa mãn thì hợp của mọi phần tử cơ sở nằm trong $$U$$ bằng $$U$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xây dựng tôpô từ một cơ sở)</p>

Họ $$\mathcal B\subseteq\mathcal P(E)$$ là cơ sở của một tôpô trên $$E$$ nếu và chỉ nếu thỏa mãn hai điều kiện sau.

1. $$\displaystyle E=\bigcup_{B\in\mathcal B}B$$.
2. Nếu $$B_1,B_2\in\mathcal B$$ và $$x\in B_1\cap B_2$$ thì tồn tại $$B_3\in\mathcal B$$ sao cho $$x\in B_3\subseteq B_1\cap B_2$$.

Tôpô tương ứng gồm tất cả các hợp của những tập thuộc $$\mathcal B$$. Đặc biệt, một họ phủ $$E$$ và ổn định qua phép lấy giao hữu hạn thỏa mãn hai điều kiện trên.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal B$$ là cơ sở của một tôpô. Vì $$E$$ mở nên các phần tử cơ sở phủ $$E$$. Nếu $$x\in B_1\cap B_2$$, giao này là tập mở, nên điều kiện cơ sở tại từng điểm cho ta $$B_3$$.

Ngược lại, gọi $$\mathcal T_{\mathcal B}$$ là họ tất cả các hợp của các phần tử thuộc $$\mathcal B$$. Hợp của họ rỗng cho $$\varnothing$$, còn điều kiện phủ cho $$E$$. Một hợp tùy ý của các tập trong họ này vẫn là hợp của các phần tử cơ sở.

Giả sử $$U,V\in\mathcal T_{\mathcal B}$$ và $$x\in U\cap V$$. Chọn các phần tử cơ sở $$B_1,B_2$$ sao cho $$x\in B_1\subseteq U$$ và $$x\in B_2\subseteq V$$. Điều kiện về giao cho ta một phần tử cơ sở chứa $$x$$ và nằm trong $$U\cap V$$. Do đó, $$U\cap V$$ là hợp của các phần tử cơ sở nằm trong nó. Quy nạp cho thấy họ này cũng ổn định qua phép lấy giao hữu hạn.

Tôpô vừa xây dựng chứa $$\mathcal B$$, và mỗi tập mở là hợp của các phần tử cơ sở theo cách xây dựng. Mọi tôpô có cơ sở $$\mathcal B$$ đều phải có đúng các hợp này làm tập mở. Nếu họ ban đầu ổn định qua phép lấy giao hữu hạn, ta có thể chọn $$B_3=B_1\cap B_2$$ làm phần tử cơ sở trong điều kiện về giao.

</details>

Các dạng cầu mở trong không gian metric (metric space) tạo thành một cơ sở. Nếu $$x\in B(a,r)\cap B(b,s)$$ thì bán kính $$\min\{r-d(a,x),s-d(b,x)\}$$ dương. Theo bất đẳng thức tam giác (triangle inequality), dạng cầu mở tâm $$x$$ với bán kính này nằm trong cả hai dạng cầu ban đầu. Tôpô do cơ sở này xác định chính là tôpô cảm sinh bởi metric (topology induced by a metric).

## Các tiên đề tách (separation axiom) {#separation-properties}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian Hausdorff)</p>

Một không gian là **Hausdorff** nếu hai điểm phân biệt bất kỳ có hai lân cận mở rời nhau.

$$
\forall x,y\in E,\ x\ne y
\ \Longrightarrow\
\exists U,V\in\mathcal T,\quad x\in U,\ y\in V,\ U\cap V=\varnothing.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập một phần tử)</p>

**Tập một phần tử** (singleton) là tập chứa đúng một phần tử. Với điểm $$x\in E$$, tập chỉ chứa $$x$$ được ký hiệu là $$\{x\}$$.

$$
\{x\}=\{y\in E\mid y=x\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tập một phần tử trong không gian Hausdorff)</p>

Mọi tập một phần tử trong không gian Hausdorff (Hausdorff space) đều đóng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$x\in E$$. Với mỗi $$y\in E\setminus\{x\}$$, chọn hai tập mở rời nhau lần lượt chứa $$x$$ và $$y$$. Tập mở chứa $$y$$ nằm trong $$E\setminus\{x\}$$. Vậy phần bù này là lân cận của mọi điểm thuộc nó, nên là tập mở.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập con rời rạc)</p>

Tập con $$A\subseteq E$$ là **rời rạc** nếu mọi điểm của nó đều là điểm cô lập trong $$A$$. Cụ thể, mỗi $$x\in A$$ có một lân cận mở trong $$E$$ chỉ gặp $$A$$ tại $$x$$.

$$
\forall x\in A,\ \exists U\in\mathcal T,\qquad U\cap A=\{x\}.
$$

Tương đương, mỗi tập một phần tử $$\{x\}$$ với $$x\in A$$ đều mở trong tôpô con trên $$\mathcal T_A$$. Vì mỗi tập con của $$A$$ là hợp của các tập một phần tử này, điều kiện đó tương đương với $$\mathcal T_A=\mathcal P(A)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tập con hữu hạn của không gian Hausdorff là tập rời rạc)</p>

Nếu $$E$$ là không gian Hausdorff và $$A\subseteq E$$ hữu hạn thì $$A$$ là tập rời rạc.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy $$x\in A$$. Theo định lý trên, các điểm còn lại của $$A$$ tạo thành một hợp hữu hạn của các tập một phần tử đóng. Vì vậy $$A\setminus\{x\}$$ đóng trong $$E$$, nên $$U=E\setminus(A\setminus\{x\})$$ là tập mở. Do $$U\cap A=\{x\}$$, điểm $$x$$ là điểm cô lập trong $$A$$. Lập luận đúng với mọi $$x\in A$$.

</details>

Một tập vô hạn cũng có thể rời rạc. Chẳng hạn, $$\mathbb Z$$ rời rạc trong tôpô thông thường trên đường thẳng thực, vì $$(n-\tfrac12,n+\tfrac12)\cap\mathbb Z=\{n\}$$ với mọi số nguyên $$n$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian chính quy)</p>

Một không gian là **chính quy** nếu mỗi điểm và mỗi tập đóng không chứa điểm đó có hai lân cận mở rời nhau. Cụ thể, nếu $$F$$ đóng và $$x\in E\setminus F$$, tồn tại $$U,V\in\mathcal T$$ sao cho $$x\in U$$, $$F\subseteq V$$ và $$U\cap V=\varnothing$$.

</div>

Theo quy ước ở đây, tính chính quy và điều kiện mọi tập một phần tử đều đóng được phát biểu riêng. Nếu một không gian chính quy (regular space) có mọi tập một phần tử đều đóng, áp dụng tính chính quy cho $$x$$ và $$F=\{y\}$$ cho thấy nó là Hausdorff. Mọi không gian metric đều là Hausdorff vì các dạng cầu mở bán kính $$d(x,y)/2$$ quanh hai điểm phân biệt không giao nhau. Không gian metric cũng chính quy. Nếu $$F$$ đóng và $$x\notin F$$, chọn $$r>0$$ sao cho $$B(x,r)\cap F=\varnothing$$. Dạng cầu mở $$B(x,r/2)$$ chứa $$x$$, còn phần bù của dạng cầu đóng (closed ball) $$\bar B(x,r/2)$$ chứa $$F$$. Hai tập mở này rời nhau.

## Tính compact và tính compact địa phương (local compactness) {#compactness-and-local-compactness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập con compact)</p>

Tập con $$K\subseteq E$$ là **compact** nếu mọi phủ mở (open cover) của nó đều có một phủ con hữu hạn (finite subcover).

$$
K\subseteq\bigcup_{i\in I} U_i,\quad U_i\in\mathcal T
\quad\Longrightarrow\quad
\exists J\subseteq I\text{ hữu hạn sao cho }K\subseteq\bigcup_{i\in J}U_i.
$$

Ta cũng có thể kiểm tra tính compact bằng các phủ gồm những tập mở tương đối trong $$K$$. Thay mỗi tập mở $$U_i$$ của không gian ban đầu bằng giao $$K\cap U_i$$ giữ nguyên các chỉ số cần để phủ $$K$$. Ngược lại, mỗi tập mở tương đối là giao của một tập mở trong không gian ban đầu với $$K$$.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-compactness.png' | relative_url }}" alt="Hai hình biểu diễn cùng một miền elip được phủ bởi các tập mở. Năm tập trong hình bên phải vẫn phủ toàn bộ miền elip." width="1440" height="594">
  <figcaption>Từ phủ mở ban đầu, ta chọn được một phủ con hữu hạn của cùng một tập.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tập con đóng của tập compact và hợp hữu hạn các tập compact)</p>

1. Tập con đóng trong một không gian con compact cũng compact.
2. Hợp hữu hạn các tập compact (compact set) trong cùng một không gian là tập compact.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$K$$ compact và $$C$$ đóng trong không gian con $$K$$. Với một phủ của $$C$$ bằng các tập mở trong không gian ban đầu, lấy giao mỗi tập trong phủ với $$K$$ rồi thêm tập mở tương đối $$K\setminus C$$. Họ thu được phủ $$K$$. Tính compact cho một phủ con hữu hạn. Bỏ $$K\setminus C$$ nếu tập này có mặt, rồi lấy lại các tập mở ban đầu tương ứng, ta được một phủ con hữu hạn của $$C$$.

Giả sử các tập $$K_1,\ldots,K_n$$ đều compact và một họ tập mở phủ $$\bigcup_{i=1}^n K_i$$. Họ này cũng phủ từng $$K_i$$, nên với mỗi $$i$$, ta chọn được một họ con hữu hạn phủ $$K_i$$. Gộp hữu hạn các họ con vừa chọn, ta được một phủ con hữu hạn của toàn bộ hợp.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tách một điểm khỏi một tập compact)</p>

Nếu $$E$$ là không gian Hausdorff, $$K\subseteq E$$ compact và $$x\notin K$$, tồn tại hai tập mở rời nhau $$U,V$$ sao cho $$x\in U$$ và $$K\subseteq V$$. Do đó, mọi tập compact trong không gian Hausdorff đều đóng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi $$y\in K$$, tính Hausdorff cho hai tập mở rời nhau $$U_y,V_y$$ lần lượt chứa $$x,y$$. Các tập $$V_y$$ tạo thành một phủ mở của $$K$$. Chọn $$y_1,\ldots,y_n$$ sao cho các tập $$V_{y_1},\ldots,V_{y_n}$$ vẫn phủ được $$K$$. Đặt

$$
U=\bigcap_{i=1}^n U_{y_i},\qquad V=\bigcup_{i=1}^n V_{y_i}.
$$

Giao hữu hạn $$U$$ là tập mở chứa $$x$$. Hợp $$V$$ là tập mở chứa $$K$$. Nếu có một điểm thuộc cả hai, nó phải thuộc một tập $$V_{y_i}$$ và đồng thời thuộc tập $$U_{y_i}$$ tương ứng, mâu thuẫn. Khi $$K=\varnothing$$, lấy $$U=E$$ và $$V=\varnothing$$. Vậy mỗi điểm nằm ngoài tập compact đều có một lân cận mở rời tập đó, nên tập compact đóng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian compact địa phương)</p>

Một không gian **compact địa phương** nếu mỗi điểm có một lân cận compact. Tương đương, với mỗi $$x\in E$$, có một tập mở $$U$$ và một tập compact $$K$$ sao cho $$x\in U\subseteq K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thu nhỏ lân cận)</p>

Trong một không gian Hausdorff, nếu lân cận $$N$$ của $$x$$ có biên compact thì nó chứa một lân cận đóng của $$x$$. Nếu không gian còn compact địa phương thì mỗi lân cận của một điểm chứa một lân cận compact của điểm đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$x\in\operatorname{int}(N)$$ nên điểm này nằm ngoài $$\partial N$$. Tách $$x$$ khỏi tập compact $$\partial N$$ bằng hai tập mở rời nhau $$U,V$$ tương ứng. Mỗi điểm của $$V$$ có một lân cận rời $$U$$, nên $$V\cap\overline U=\varnothing$$. Đặc biệt, $$\overline U$$ rời $$\partial N$$. Đặt $$F=\overline{U\cap N}$$. Đây là một lân cận đóng của $$x$$ vì nó chứa tập mở $$U\cap\operatorname{int}(N)$$. Hơn nữa, $$F\subseteq\overline U\cap\overline N$$. Vì $$\overline N=\operatorname{int}(N)\cup\partial N$$ và $$\overline U$$ không gặp biên, suy ra $$F\subseteq N$$.

Trong trường hợp compact địa phương, lấy một lân cận compact $$K$$ của $$x$$. Định lý trên cho thấy $$K$$ đóng, nên $$\overline{N\cap K}\subseteq K$$. Biên $$\partial(N\cap K)$$ đóng và nằm trong bao đóng này, nên là một tập compact. Áp dụng phần đầu cho lân cận $$N\cap K$$, ta thu được một lân cận đóng của $$x$$ nằm trong giao này. Lân cận đó compact vì là tập con đóng của $$K$$.

</details>

## Tính đếm được và sự hội tụ {#countability-and-convergence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập con trù mật)</p>

Tập con $$D\subseteq E$$ là **trù mật** nếu nó giao với mọi tập mở khác rỗng.

</div>

Theo đặc trưng của bao đóng qua lân cận, điều này tương đương với $$D\text{ trù mật}\Longleftrightarrow\overline D=E$$. Nếu $$D$$ trù mật thì mỗi lân cận của bất kỳ điểm nào cũng chứa một tập mở khác rỗng, nên giao với $$D$$. Ngược lại, nếu $$\overline D=E$$ và $$U$$ là một tập mở khác rỗng, lấy $$x\in U$$. Vì $$U$$ là một lân cận của $$x\in\overline D$$ nên nó giao với $$D$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tiên đề đếm được thứ nhất, tiên đề đếm được thứ hai và tính khả ly)</p>

1. Một không gian thỏa **tiên đề đếm được thứ nhất** (first countability axiom) nếu mỗi điểm $$x$$ có một cơ sở lân cận mở đếm được. Tức là mỗi lân cận của $$x$$ chứa ít nhất một phần tử của cơ sở ấy.
2. Một không gian thỏa **tiên đề đếm được thứ hai** (second countability axiom) nếu tôpô của nó có một cơ sở đếm được (countable basis).
3. Một không gian là **khả ly** (separable) nếu nó có một tập con trù mật (dense subset) đếm được.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hệ quả của cơ sở đếm được)</p>

Không gian thỏa tiên đề đếm được thứ hai cũng thỏa tiên đề đếm được thứ nhất và là không gian khả ly.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tại $$x$$, ta giữ lại các phần tử cơ sở chứa $$x$$. Mỗi lân cận chứa một tập mở quanh $$x$$, và tập mở đó chứa một phần tử cơ sở quanh $$x$$. Do đó, họ đếm được vừa chọn là một cơ sở lân cận. Để chứng minh tính khả ly (separability), chọn một điểm từ mỗi phần tử cơ sở khác rỗng. Tập các điểm đã chọn là đếm được và gặp mọi tập mở khác rỗng, vì mỗi tập mở như vậy chứa ít nhất một phần tử cơ sở khác rỗng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự hội tụ trong không gian tôpô)</p>

Dãy $$(x_n)$$ **hội tụ** về $$x$$ nếu với mỗi lân cận của $$x$$, mọi số hạng từ một chỉ số nào đó trở đi đều nằm trong lân cận ấy.

$$
x_n\to x
\quad\Longleftrightarrow\quad
\forall U\in\mathcal T\text{ sao cho }x\in U,\
\exists N\in\mathbb N,\
\forall n\ge N,\ x_n\in U.
$$

Chỉ cần kiểm tra các lân cận mở vì mỗi lân cận chứa một lân cận mở. Khi tôpô do một metric cảm sinh, chỉ cần xét các dạng cầu mở tâm $$x$$. Khi ấy, ta thu được tiêu chuẩn hội tụ theo metric.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính duy nhất của giới hạn trong không gian Hausdorff)</p>

Nếu $$E$$ là không gian Hausdorff và một dãy hội tụ về cả $$x$$ lẫn $$y$$ trong $$E$$, thì $$x=y$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x\ne y$$, chọn hai lân cận mở rời nhau $$U,V$$ lần lượt của $$x,y$$. Các số hạng nằm trong $$U$$ từ chỉ số $$N_1$$ trở đi và nằm trong $$V$$ từ chỉ số $$N_2$$ trở đi. Một số hạng có chỉ số ít nhất là $$\max\{N_1,N_2\}$$ sẽ phải nằm trong cả hai lân cận, mâu thuẫn vì chúng rời nhau.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng bao đóng bằng dãy)</p>

Trong mọi không gian tôpô, giới hạn của một dãy có các số hạng thuộc $$A$$ nằm trong $$\overline A$$. Nếu không gian thỏa tiên đề đếm được thứ nhất, mỗi điểm trong bao đóng đều là giới hạn của một dãy như vậy.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x_n\in A$$ và $$x_n\to x$$, mỗi lân cận của $$x$$ chứa một số hạng $$x_n$$. Vì vậy, lân cận đó giao với $$A$$, nên $$x\in\overline A$$. Ngược lại, lấy $$x\in\overline A$$ và chọn một cơ sở lân cận mở đếm được $$U_1,U_2,\ldots$$ tại $$x$$. Nếu cơ sở hữu hạn, có thể lặp lại các phần tử khi đánh chỉ số. Đặt $$V_n=\bigcap_{j=1}^n U_j$$. Mỗi $$V_n$$ là một lân cận mở, nên ta chọn được $$x_n\in A\cap V_n$$. Với mỗi lân cận $$N$$, có một phần tử $$U_k$$ nằm trong $$N$$. Khi $$n\ge k$$, ta có $$x_n\in V_n\subseteq U_k\subseteq N$$. Do đó $$x_n\to x$$.

</details>

Mọi không gian metric đều thỏa tiên đề đếm được thứ nhất. Tại $$x$$, các dạng cầu mở $$B(x,1/n)$$ tạo thành một cơ sở lân cận đếm được vì mỗi lân cận của $$x$$ chứa một dạng cầu mở tâm điểm đó với bán kính dương. Nhờ vậy, trong không gian metric, ta có thể dùng dãy để đặc trưng bao đóng.

## Tính liên tục và phép đồng phôi {#continuity-and-homeomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục)</p>

Ánh xạ $$f:(E,\mathcal T)\to(F,\mathcal S)$$ **liên tục** nếu ảnh ngược của mọi tập mở trong $$F$$ là tập mở trong $$E$$.

$$
\forall V\in\mathcal S,\qquad f^{-1}(V)\in\mathcal T.
$$

Ánh xạ **liên tục tại** $$x\in E$$ nếu ảnh ngược của mỗi lân cận của $$f(x)$$ là một lân cận của $$x$$. Ký hiệu $$f^{-1}(V)=\{x\in E:f(x)\in V\}$$ ở đây chỉ phép lấy ảnh ngược của tập hợp, vốn xác định với mọi ánh xạ.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các đặc trưng của tính liên tục)</p>

Với ánh xạ $$f:E\to F$$, ba điều kiện sau tương đương.

1. $$f$$ là liên tục.
2. $$f^{-1}(C)$$ đóng trong $$E$$ với mọi tập đóng $$C\subseteq F$$.
3. $$f$$ liên tục tại mọi điểm của $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f$$ liên tục và $$C$$ đóng thì $$F\setminus C$$ mở. Ảnh ngược của tập mở này là $$E\setminus f^{-1}(C)$$, nên $$f^{-1}(C)$$ đóng. Ngược lại, với tập mở $$V\subseteq F$$, áp dụng điều kiện về ảnh ngược của tập đóng cho $$F\setminus V$$ rồi lấy phần bù, ta thấy $$f^{-1}(V)$$ mở.

Nếu $$f$$ liên tục và $$N$$ là một lân cận của $$f(x)$$, chọn một tập mở $$V$$ sao cho $$f(x)\in V\subseteq N$$. Khi đó $$f^{-1}(V)$$ là tập mở chứa $$x$$ và nằm trong $$f^{-1}(N)$$. Đây chính là điều kiện để ánh xạ liên tục tại $$x$$.

Nếu $$f$$ liên tục tại mọi điểm và $$V$$ mở, với mỗi $$x\in f^{-1}(V)$$, tập $$V$$ là một lân cận của $$f(x)$$. Như vậy, $$f^{-1}(V)$$ là lân cận của mỗi điểm thuộc nó, nên là tập mở.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục và tính liên tục theo dãy)</p>

Qua một ánh xạ liên tục, ảnh của dãy hội tụ cũng hội tụ về ảnh của giới hạn.

$$
x_n\to x\qquad\Longrightarrow\qquad f(x_n)\to f(x).
$$

Nếu miền xác định thỏa tiên đề đếm được thứ nhất, một ánh xạ bảo toàn sự hội tụ theo nghĩa trên với mọi dãy và mọi giới hạn của dãy thì liên tục.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$f$$ liên tục và $$x_n\to x$$. Mỗi lân cận mở $$V$$ của $$f(x)$$ có ảnh ngược mở chứa $$x$$. Các số hạng $$x_n$$ từ một chỉ số nào đó trở đi đều thuộc $$f^{-1}(V)$$, nên các ảnh $$f(x_n)$$ từ đó trở đi thuộc $$V$$. Lập luận đúng với mọi lân cận mở $$V$$ như vậy.

Giả sử $$E$$ thỏa tiên đề đếm được thứ nhất và $$f$$ không liên tục. Khi đó có một điểm $$x$$ và một lân cận mở $$V$$ của $$f(x)$$ sao cho $$f^{-1}(V)$$ không là lân cận của $$x$$. Ta có thể chọn $$V$$ mở bằng cách lấy một lân cận mở bên trong lân cận ban đầu làm tính liên tục thất bại. Nếu ảnh ngược của tập nhỏ hơn là lân cận thì ảnh ngược của tập lớn hơn cũng vậy. Lấy liên tiếp các giao hữu hạn của một cơ sở lân cận đếm được để được một cơ sở lân cận giảm dần $$W_n$$ tại $$x$$. Mỗi tập $$W_n$$ chứa một điểm $$x_n$$ nằm ngoài $$f^{-1}(V)$$. Khi đó $$x_n\to x$$, nhưng mọi số hạng $$f(x_n)$$ đều nằm ngoài $$V$$, nên dãy ảnh không hội tụ về $$f(x)$$.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về một ánh xạ liên tục theo dãy nhưng không liên tục</summary>

Cho $$E$$ là một tập không đếm được. Trang bị cho nó **tôpô phần bù đếm được** (cocountable topology), trong đó một tập mở nếu nó rỗng hoặc có phần bù đếm được. Đây là một tôpô. Nếu trong một hợp có ít nhất một tập mở khác rỗng, phần bù của hợp nằm trong phần bù đếm được của tập đó. Nếu lấy giao hữu hạn các tập mở khác rỗng, phần bù của giao là hợp hữu hạn của các tập đếm được, nên cũng đếm được.

Nếu $$x_n\to x$$, đặt $$C=\{x_n:n\in\mathbb N,\ x_n\ne x\}$$. Tập này đếm được và không chứa $$x$$, nên $$E\setminus C$$ là một lân cận mở của $$x$$. Mỗi số hạng nằm trong lân cận ấy đều bằng $$x$$. Vì vậy, một dãy hội tụ phải bằng giới hạn của nó từ một chỉ số nào đó trở đi. Ánh xạ đồng nhất từ tôpô này sang tôpô rời rạc (discrete topology) trên cùng một tập bảo toàn sự hội tụ theo dãy. Tuy nhiên, ảnh ngược của một tập một phần tử là chính tập đó. Tập ấy không mở trong miền xác định vì phần bù của nó không đếm được. Do đó, ánh xạ đồng nhất này không liên tục.

Không gian này có giới hạn dãy duy nhất nhưng không phải là Hausdorff. Hai tập mở khác rỗng luôn giao nhau, vì hợp của hai phần bù đếm được không thể phủ cả một tập không đếm được. Giới hạn là duy nhất vì dãy hội tụ phải bằng giới hạn của nó từ một chỉ số nào đó trở đi.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hợp thành, thu hẹp ánh xạ và ảnh của tập compact)</p>

1. Hợp thành của các ánh xạ liên tục là ánh xạ liên tục.
2. Nếu $$f:E\to F$$ liên tục tại mọi điểm của $$A\subseteq E$$ thì $$f\restriction_A:A\to F$$ liên tục khi trang bị cho $$A$$ tôpô con.
3. Nếu $$f:E\to F$$ liên tục và $$K\subseteq E$$ compact thì $$f(K)$$ compact.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$f:E\to F$$ và $$g:F\to G$$ liên tục. Với tập mở $$W\subseteq G$$, tập $$g^{-1}(W)$$ mở trong $$F$$. Do đó $$(g\circ f)^{-1}(W)=f^{-1}(g^{-1}(W))$$ mở trong $$E$$.

Với tập mở $$V\subseteq F$$ và $$x\in A\cap f^{-1}(V)$$, tính liên tục tại $$x$$ cho ta một tập mở $$U_x\subseteq E$$ sao cho $$x\in U_x\subseteq f^{-1}(V)$$. Khi ấy $$A\cap U_x$$ mở tương đối và nằm trong $$(f\restriction_A)^{-1}(V)$$. Lấy hợp các lân cận mở tương đối như vậy tại mọi điểm đang xét, ta thu được $$(f\restriction_A)^{-1}(V)$$. Do đó, ánh xạ thu hẹp là liên tục.

Lấy một phủ mở $$(V_i)_{i\in I}$$ của $$f(K)$$. Các ảnh ngược $$f^{-1}(V_i)$$ mở trong $$E$$ và phủ $$K$$. Tính compact cho ta một tập chỉ số hữu hạn $$J\subseteq I$$ sao cho các ảnh ngược ứng với $$J$$ vẫn phủ $$K$$. Với mỗi $$y\in f(K)$$, chọn $$x\in K$$ sao cho $$f(x)=y$$. Điểm $$x$$ thuộc một tập $$f^{-1}(V_j)$$ với $$j\in J$$, nên $$y\in V_j$$. Vậy các tập đã chọn tạo thành một phủ con hữu hạn của $$f(K)$$.

</details>

Chiều ngược của mệnh đề về ánh xạ thu hẹp có thể sai ngay cả trên tập một phần tử. Chẳng hạn, ánh xạ $$f:\mathbb R\to\mathbb R$$ xác định bởi $$f(0)=1$$ và $$f(x)=0$$ với $$x\ne0$$ không liên tục tại $$0$$ vì $$f^{-1}((1/2,3/2))=\{0\}$$ không là lân cận của $$0$$. Khi thu hẹp vào $$\{0\}$$, ánh xạ liên tục vì mọi ảnh ngược chỉ có thể là $$\varnothing$$ hoặc $$\{0\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép đồng phôi)</p>

**Phép đồng phôi** (homeomorphism) $$f:E\to F$$ là một song ánh sao cho cả $$f$$ và ánh xạ ngược $$f^{-1}:F\to E$$ đều liên tục. Hai không gian **đồng phôi** nếu có một phép đồng phôi giữa chúng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f$$ là phép đồng phôi và $$A\subseteq E$$ mở thì $$f(A)=(f^{-1})^{-1}(A)$$ mở trong $$F$$ do ánh xạ ngược liên tục. Ngược lại, nếu $$f(A)$$ mở thì $$A=f^{-1}(f(A))$$ mở do tính liên tục và tính đơn ánh của $$f$$. Ánh xạ đồng nhất là phép đồng phôi. Ánh xạ ngược của một phép đồng phôi cũng là phép đồng phôi. Hợp thành của hai phép đồng phôi và ánh xạ ngược của hợp thành ấy đều liên tục theo định lý trên. Vì vậy, quan hệ đồng phôi có tính phản xạ, đối xứng và bắc cầu.

</details>

## Tính liên thông (connectedness) {#connectedness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian liên thông)</p>

Không gian $$E$$ **không liên thông** nếu tồn tại hai tập mở khác rỗng $$U,V\subseteq E$$ sao cho

$$
E=U\cup V,\qquad U\cap V=\varnothing.
$$

Không gian là **liên thông** nếu không có cách tách như vậy. Một tập con liên thông nếu nó liên thông với tôpô con.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tập vừa mở vừa đóng và ảnh qua ánh xạ liên tục)</p>

Một không gian liên thông (connected space) nếu và chỉ nếu các tập vừa mở vừa đóng (clopen set) duy nhất là $$\varnothing$$ và $$E$$. Ảnh của một không gian liên thông qua một ánh xạ liên tục cũng liên thông với tôpô con.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong một cách tách $$E=U\cup V$$, hai tập mở là phần bù của nhau nên cũng đều đóng. Ngược lại, một tập $$U$$ vừa mở vừa đóng, khác rỗng và khác cả không gian, cùng với phần bù của nó tạo thành một cách tách.

Cho $$f:E\to F$$ liên tục và $$E$$ liên thông. Nếu $$f(E)$$ tách được thành hai tập mở tương đối khác rỗng $$U,V$$, ảnh ngược của chúng sẽ mở trong $$E$$. Chẳng hạn, viết $$U=f(E)\cap W$$ với $$W$$ mở trong $$F$$, ta có $$f^{-1}(U)=f^{-1}(W)$$. Cả hai ảnh ngược đều khác rỗng vì mỗi tập đều chứa một điểm thuộc ảnh. Chúng rời nhau và phủ $$E$$, mâu thuẫn với tính liên thông.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ về tính liên thông của một khoảng thực</summary>

Giả sử khoảng $$J\subseteq\mathbb R$$ tách được thành hai tập mở tương đối khác rỗng $$U,V$$. Lấy $$a\in U$$ và $$b\in V$$. Đổi tên hai tập nếu cần để $$a<b$$. Đoạn $$[a,b]$$ nằm trong $$J$$. Đặt $$c=\sup(U\cap[a,b])$$. Vì $$V$$ mở tương đối quanh $$b$$ nên các điểm của $$[a,b]$$ đủ gần $$b$$ đều thuộc $$V$$. Suy ra $$c<b$$. Nếu $$c\in U$$ thì tính mở tương đối cho một điểm của $$U\cap[a,b]$$ nằm bên phải $$c$$, mâu thuẫn với định nghĩa cận trên đúng. Nếu $$c\in V$$ thì $$c>a$$ vì $$a\in U$$. Khi đó, có một lân cận tương đối quanh $$c$$ rời $$U$$, mâu thuẫn với việc các điểm của $$U\cap[a,b]$$ tiến sát $$c$$ từ bên trái. Cả hai trường hợp đều mâu thuẫn với $$c\in J=U\cup V$$.

</details>

## Tôpô tích {#product-topologies}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô tích)</p>

Cho $$(E_i,\mathcal T_i)_{i\in I}$$ là một họ các không gian tôpô. **Tôpô tích** (product topology) trên $$E=\prod_{i\in I} E_i$$ có cơ sở gồm các tập dạng

$$
\prod_{i\in I} U_i,\qquad
U_i\in\mathcal T_i,\qquad
U_i=E_i\text{ với mọi }i\text{ trừ hữu hạn chỉ số}.
$$

Với một tích hữu hạn, ta có thể chọn một tập mở bất kỳ tại mỗi tọa độ. Chẳng hạn, khi có hai thừa số, các phần tử cơ sở là những hình chữ nhật mở $$U\times V$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cơ sở của tôpô tích và các phép chiếu)</p>

Họ các tập trên là một cơ sở. Tôpô tích là tôpô thô nhất sao cho mọi phép chiếu tọa độ $$p_i:E\to E_i$$ đều liên tục. Do đó, với ánh xạ $$f:Z\to E$$ từ không gian tôpô $$Z$$, ta có

$$
f\text{ liên tục}
\quad\Longleftrightarrow\quad
p_i\circ f\text{ liên tục với mọi }i\in I.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy $$U_i=E_i$$ với mọi $$i$$, ta được toàn bộ không gian tích. Giao của hai phần tử cơ sở là tích của các giao tương ứng theo từng tọa độ. Các giao này đều mở. Chỉ hữu hạn tọa độ có thể khác toàn bộ thừa số, vì chúng thuộc hợp của hai tập chỉ số hữu hạn. Vậy giao vẫn là một phần tử cơ sở, nên áp dụng được định lý xây dựng tôpô từ cơ sở.

Với tập mở $$U\subseteq E_i$$, ảnh ngược $$p_i^{-1}(U)$$ chỉ giới hạn tọa độ $$i$$ và là một phần tử cơ sở. Do đó, các phép chiếu liên tục. Trong bất kỳ tôpô nào làm cho các phép chiếu liên tục, mọi ảnh ngược như vậy đều mở. Mỗi phần tử cơ sở của tôpô tích là một giao hữu hạn của các ảnh ngược này, nên các phần tử cơ sở và mọi hợp của chúng đều mở trong tôpô đó.

Nếu $$f$$ liên tục thì mỗi $$p_i\circ f$$ liên tục theo tính chất của hợp thành. Ngược lại, giả sử mọi ánh xạ tọa độ đều liên tục. Với một phần tử cơ sở $$\prod_{i\in I}U_i$$, gọi $$J\subseteq I$$ là tập hữu hạn các chỉ số có tọa độ khác toàn bộ thừa số. Ảnh ngược của tập này qua $$f$$ là $$\bigcap_{i\in J}(p_i\circ f)^{-1}(U_i)$$, nên mở. Mỗi tập mở là hợp của các phần tử cơ sở, và ảnh ngược của một hợp là hợp các ảnh ngược. Vậy $$f$$ liên tục.

</details>

Khi các thừa số đều là bản sao của $$F$$, tích $$F^I$$ là không gian các hàm từ $$I$$ vào $$F$$. Phép chiếu $$p_i$$ lấy giá trị của hàm tại $$i$$. Một lân cận cơ sở chỉ đặt điều kiện mở lên giá trị của hàm tại hữu hạn đầu vào. Cách xây dựng này áp dụng cho tập chỉ số bất kỳ mà không cần trang bị tôpô cho nó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Không gian Hausdorff và đường chéo)</p>

Không gian $$E$$ là Hausdorff nếu và chỉ nếu đường chéo $$\Delta_E=\{(x,x):x\in E\}$$ là tập đóng trong $$E\times E$$ với tôpô tích.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$E$$ là Hausdorff và $$(x,y)\notin\Delta_E$$, chọn hai lân cận mở rời nhau $$U,V$$ lần lượt của $$x,y$$. Khi đó $$U\times V$$ là một lân cận mở của $$(x,y)$$ rời đường chéo, vì một điểm đường chéo trong hình chữ nhật sẽ có tọa độ thuộc $$U\cap V$$. Vậy phần bù của đường chéo là tập mở. Ngược lại, giả sử đường chéo đóng và $$x\ne y$$. Khi đó có một hình chữ nhật mở $$U\times V$$ chứa $$(x,y)$$ và nằm trong phần bù của đường chéo. Nếu có điểm $$z$$ thuộc $$U\cap V$$ thì $$(z,z)$$ sẽ nằm trong hình chữ nhật, mâu thuẫn. Vậy $$U$$ và $$V$$ rời nhau, nên không gian là Hausdorff.

</details>

<!-- ## Ví dụ và trường hợp đặc biệt

### Tôpô tầm thường và tôpô rời rạc

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô tầm thường và tôpô rời rạc)</p>

**Tôpô không phân biệt**, hay tôpô tầm thường, là $$\{\varnothing,E\}$$. **Tôpô rời rạc** là $$\mathcal P(E)$$. Chúng lần lượt là tôpô thô nhất và mịn nhất trên $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Tập mở, hội tụ, tính compact và ánh xạ trong hai tôpô</summary>

1. **Không gian với tôpô không phân biệt.** Lân cận mở duy nhất của mỗi điểm là $$E$$, nên mọi dãy hội tụ về mọi điểm. Không gian liên thông vì chỉ có tập rỗng và toàn bộ không gian vừa mở vừa đóng. Nếu $$A\subseteq E$$ khác rỗng, mọi phủ mở của $$A$$ phải chứa $$E$$, nên $$A$$ compact. Mọi ánh xạ vào không gian có tôpô không phân biệt đều liên tục, vì ảnh ngược của toàn bộ không gian và tập rỗng đều mở. Một ánh xạ liên tục từ không gian khác rỗng có tôpô không phân biệt vào một không gian Hausdorff phải là ánh xạ hằng. Nếu ảnh có hai điểm phân biệt, hai lân cận mở rời nhau của chúng sẽ có ảnh ngược là hai tập mở khác rỗng và rời nhau trong miền xác định, mâu thuẫn.
2. **Không gian rời rạc.** Hai điểm phân biệt có hai lân cận một phần tử rời nhau. Vì $$\{x\}$$ mở, $$x_n\to x$$ nếu và chỉ nếu mọi số hạng từ một chỉ số nào đó trở đi đều bằng $$x$$. Tập hữu hạn compact vì ta có thể chọn một tập trong phủ cho mỗi điểm. Tập vô hạn không compact vì phủ bằng các tập một phần tử không có phủ con hữu hạn. Mọi ánh xạ từ không gian rời rạc đều liên tục vì mọi tập con của miền xác định đều mở. Một ánh xạ liên tục từ không gian liên thông khác rỗng vào không gian rời rạc phải là ánh xạ hằng. Nếu ảnh có ít nhất hai điểm, một tập một phần tử và phần bù của nó trong ảnh sẽ tách ảnh thành hai tập mở khác rỗng, mâu thuẫn với tính liên thông của ảnh.

</details>

### Không gian Euclid

Trên $$\mathbb R$$, các khoảng mở bị chặn $$(a,b)$$ với $$a<b$$ tạo thành một phủ. Nếu hai khoảng như vậy cùng chứa $$x$$, giao của chúng là khoảng mở có đầu mút trái lớn hơn trong hai đầu mút trái và đầu mút phải nhỏ hơn trong hai đầu mút phải. Do đó, họ này là một cơ sở của tôpô thông thường. Các khoảng ấy chính là các dạng cầu mở theo khoảng cách trị tuyệt đối, vì $$(a,b)=B((a+b)/2,(b-a)/2)$$.

Trên $$\mathbb R^n$$, tôpô tích có cơ sở gồm các hộp mở và trùng với tôpô cảm sinh bởi metric Euclid. Thật vậy, đặt $$\lVert v\rVert_\infty=\max_i\lvert v_i\rvert$$ và $$\lVert v\rVert_2=(\sum_i v_i^2)^{1/2}$$. Ta có

$$
\lVert v\rVert_\infty\le \lVert v\rVert_2\le\sqrt n\,\lVert v\rVert_\infty.
$$

Một dạng cầu Euclid bán kính $$r$$ nằm trong hộp mở cùng tâm có bán kính $$r$$ theo mỗi tọa độ. Ngược lại, hộp mở cùng tâm với bán kính $$r/\sqrt n$$ theo mỗi tọa độ nằm trong dạng cầu Euclid đó. Với mỗi hộp mở chứa $$x$$, ta tìm được một hộp nhỏ hơn tâm $$x$$ có cùng bán kính dương theo mọi tọa độ bằng cách lấy khoảng cách nhỏ nhất đến các mặt. Các bao hàm này cho thấy hai họ xác định cùng các lân cận và do đó cùng các tập mở.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Heine – Borel)</p>

Với $$K\subseteq\mathbb R^n$$ trong tôpô thông thường, ta có

$$
K\text{ is compact}\quad\Longleftrightarrow\quad K\text{ is closed and bounded}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Một tập compact trong không gian Euclid là tập đóng vì không gian này là Hausdorff. Các dạng cầu mở $$B(0,m)$$ với $$m\in\mathbb N$$ phủ $$\mathbb R^n$$. Tính compact cho ta một họ con hữu hạn phủ $$K$$. Các dạng cầu này lồng nhau. Nếu phủ con khác rỗng, dạng cầu có bán kính lớn nhất chứa cả $$K$$, nên $$K$$ bị chặn. Tập rỗng cũng bị chặn.

Giả sử $$K$$ đóng và bị chặn. Trước hết, $$\mathbb R^n$$ là không gian đầy đủ. Nếu $$(x_k)$$ là dãy Cauchy theo metric Euclid, bất đẳng thức $$\lvert (x_k)_i-(x_\ell)_i\rvert\le\lVert x_k-x_\ell\rVert_2$$ cho thấy dãy ở mỗi tọa độ là một dãy Cauchy trong đường thẳng thực. Gọi $$x_i$$ là giới hạn ở tọa độ tương ứng. Với $$\varepsilon>0$$, ở mỗi tọa độ ta chọn một chỉ số sao cho từ đó trở đi sai số nhỏ hơn $$\varepsilon/\sqrt n$$. Lấy chỉ số lớn nhất trong $$n$$ chỉ số vừa chọn, ta được $$\lVert x_k-x\rVert_2<\varepsilon$$ từ đó trở đi. Vậy $$x_k\to x$$ trong $$\mathbb R^n$$. Do đó, mọi dãy Cauchy trong tập đóng $$K$$ đều hội tụ về một điểm thuộc $$K$$. Vậy $$K$$ đầy đủ với metric thu hẹp vào $$K$$.

Vì bị chặn, $$K$$ nằm trong một hộp $$[-M,M]^n$$ với $$M>0$$. Với $$r>0$$, chia mỗi cạnh của hộp thành hữu hạn khoảng có độ dài nhỏ hơn $$r/\sqrt n$$. Mỗi hộp con thu được có đường kính Euclid nhỏ hơn $$r$$. Một dạng cầu mở bán kính $$r$$ quanh một điểm của mỗi hộp con chứa toàn bộ hộp con đó. Vậy các dạng cầu này tạo thành một phủ hữu hạn của $$K$$, nên $$K$$ hoàn toàn bị chặn.

Trong không gian metric, một tập khác rỗng compact nếu và chỉ nếu nó đầy đủ và hoàn toàn bị chặn. Áp dụng kết quả này cho $$K$$. Trường hợp $$K=\varnothing$$ là hiển nhiên. Xem phần [Tính bị chặn và tính compact]({{ '/vi/writing/probability/metric-space/#boundedness-and-compactness' | relative_url }}) trong bài Không gian metric.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các tính chất tôpô của không gian Euclid)</p>

Với tôpô thông thường, $$\mathbb R^n$$ là không gian Hausdorff, compact địa phương, liên thông và có cơ sở đếm được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tôpô Euclid do metric Euclid cảm sinh, nên không gian này là Hausdorff.

Mỗi điểm nằm trong phần trong của một hộp đóng và bị chặn. Hộp này compact theo định lý Heine–Borel, nên là một lân cận compact của điểm đó. Nếu cho trước một lân cận mở, ta có thể chọn một dạng cầu Euclid nằm trong lân cận, rồi lấy một hộp đóng nhỏ hơn quanh tâm của nó.

Với hai điểm $$a,b\in\mathbb R^n$$, ánh xạ $$t\mapsto(1-t)a+tb$$ liên tục trên $$[0,1]$$ vì khoảng cách giữa các giá trị tại $$s,t$$ là $$\lvert s-t\rvert\lVert b-a\rVert_2$$. Ảnh của đoạn này liên thông vì đoạn liên thông và ánh xạ liên tục. Nếu $$\mathbb R^n$$ không liên thông, chọn $$a,b$$ ở hai phía của một cách tách. Lấy giao của hai tập mở trong cách tách với ảnh vừa xét, ta được một cách tách của ảnh, mâu thuẫn.

Các hộp mở có đầu mút hữu tỉ tạo thành một cơ sở đếm được, vì mỗi hộp được xác định bởi $$2n$$ số hữu tỉ. Với một điểm trong một tập mở, trước hết chọn một hộp mở chứa điểm và nằm trong tập đó. Ở mỗi tọa độ, chọn hai số hữu tỉ ở hai phía của tọa độ điểm và nằm trong khoảng tương ứng. Hộp mới có đầu mút hữu tỉ, chứa điểm và nằm trong tập mở ban đầu.

</details>

Ta cũng có thể dùng các số hữu tỉ nhị phân $$k/2^m$$ với $$k\in\mathbb Z$$ và $$m\in\mathbb N$$ làm đầu mút. Với khoảng khác rỗng $$(a,b)$$, chọn $$m$$ sao cho $$2^{-m}<b-a$$ rồi đặt $$k=\lfloor 2^m a\rfloor+1$$. Khi đó $$a<k/2^m\le a+2^{-m}<b$$. Vì vậy, các số hữu tỉ nhị phân tạo thành một tập con trù mật đếm được của $$\mathbb R$$.

## Từ tôpô đến không gian đo được

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma-\text{algebra}\) Borel)</p>

**$$\sigma-\text{algebra}$$ Borel** của $$(E,\mathcal T)$$ là $$\mathcal B(E)=\sigma(\mathcal T)$$, tức là $$\sigma-\text{algebra}$$ nhỏ nhất chứa mọi tập mở. Nó cũng chứa các tập đóng vì chúng là phần bù của các tập mở.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ liên tục là đo được Borel)</p>

Nếu $$f:E\to F$$ là liên tục, thì $$f^{-1}(A)\in\mathcal B(E)$$ cho mỗi $$A\in\mathcal B(F)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$\mathcal M=\{A\subseteq F:f^{-1}(A)\in\mathcal B(E)\}$$. Họ này chứa $$F$$ vì $$f^{-1}(F)=E$$. Phép lấy ảnh ngược bảo toàn phần bù và hợp đếm được, nên $$\mathcal M$$ ổn định qua cả hai phép toán. Tính liên tục cho thấy mọi tập mở của $$F$$ thuộc $$\mathcal M$$. Vậy $$\mathcal M$$ là một $$\sigma-\text{algebra}$$ chứa tôpô trên $$F$$. Theo tính nhỏ nhất của $$\sigma-\text{algebra}$$ Borel, $$\mathcal B(F)\subseteq\mathcal M$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tập Borel trong không gian tích có cơ sở đếm được)</p>

Nếu $$E$$ và $$F$$ đều có cơ sở đếm được thì $$\sigma-\text{algebra}$$ Borel của tôpô tích bằng $$\sigma-\text{algebra}$$ tích.

$$
\mathcal B(E\times F)=\mathcal B(E)\otimes\mathcal B(F),
$$

Vế phải là $$\sigma-\text{algebra}$$ sinh bởi các hình chữ nhật $$A\times B$$ với $$A\in\mathcal B(E)$$ và $$B\in\mathcal B(F)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các phép chiếu tọa độ liên tục nên đo được Borel. Mỗi hình chữ nhật Borel là giao $$p_1^{-1}(A)\cap p_2^{-1}(B)$$ của hai tập Borel trong không gian tích, nên cũng là tập Borel. Do đó $$\mathcal B(E)\otimes\mathcal B(F)\subseteq\mathcal B(E\times F)$$.

Chọn một cơ sở đếm được trong mỗi thừa số. Các hình chữ nhật tạo thành từ hai cơ sở này là một họ đếm được và là cơ sở của tôpô tích. Vì vậy, mỗi tập mở trong tích là hợp của nhiều nhất đếm được hình chữ nhật cơ sở. Mỗi hình chữ nhật như vậy thuộc $$\mathcal B(E)\otimes\mathcal B(F)$$, và $$\sigma-\text{algebra}$$ này ổn định qua phép lấy hợp đếm được. Vậy $$\sigma-\text{algebra}$$ tích chứa mọi tập mở của tôpô tích, nên chứa $$\mathcal B(E\times F)$$.

</details> -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
