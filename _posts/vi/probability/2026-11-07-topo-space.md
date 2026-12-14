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

Trong bài [Không gian mêtric]{{ '/vi/writing/probability/metric-space/' | relative_url }}, các hình cầu mở giúp xác định những tập nào là tập mở. Khi đã biết các tập mở, ta có thể mô tả bao đóng, giới hạn và tính liên tục mà không cần định nghĩa mêtric. Vì vậy, các định nghĩa dưới đây áp dụng được cho cả không gian mêtric lẫn những không gian có họ tập mở không sinh bởi bất kỳ mêtric nào.

Trong toàn bài, đặt $$\mathbb N=\{1,2,\ldots\}$$, và $$\mathcal P(E)$$ là họ tất cả các tập con của $$E$$. Mọi phần bù được lấy theo không gian nền.

## Tôpô và tập mở {#topologies-and-open-sets}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian tôpô)</p>

Cho $$E$$ là một tập hợp. Họ $$\mathcal T\subseteq\mathcal P(E)$$ là một **tôpô** trên $$E$$ nếu thỏa mãn các tiên đề sau.

1. $$\varnothing,E\in\mathcal T$$.
2. Đối với mỗi gia đình $$(U_i)_{i\in I}$$ trong $$\mathcal T$$, $$\displaystyle\bigcup_{i\in I}U_i\in\mathcal T$$.
3. Đối với mỗi gia đình hữu hạn $$U_1,\ldots,U_n\in\mathcal T$$, $$\displaystyle\bigcap_{i=1}^n U_i\in\mathcal T$$.

Cặp $$(E,\mathcal T)$$ là một **không gian topological**. Một bộ $$U$$ là **mở** nếu là $$U\in\mathcal T$$. Một bộ $$F\subseteq E$$ là **đóng** nếu là $$E\setminus F\in\mathcal T$$. Một tập mở và đóng là **clopen**.

</div>

Nguyên tắc hợp áp dụng cho các tập hợp chỉ số tùy tiện. Đối với giao, định nghĩa áp dụng cho các gia đình hữu hạn. Trên $$\mathbb R$$ với tôpô thông thường của nó, khoảng trống $$(-1/n,1/n)$$ có giao cắt $$\{0\}$$. Thật vậy, mỗi không bằng số 0 $$x$$ nằm ngoài khoảng cho bất kỳ $$n>1/\lvert x\rvert$$. Mỗi khoảng cách xung quanh $$0$$ chứa các điểm khác ngoài $$0$$, vì vậy giao này không mở.

Trong $$E=\{a,b\}$$, các gia đình $$\{\varnothing,E\}$$, $$\{\varnothing,\{a\},E\}$$ và $$\mathcal P(E)$$ là các tôpô khác nhau. Trong gia đình trung gian, một hợp tùy tiện là $$E$$ nếu một thành viên nào đó là $$E$$, là $$\{a\}$$ nếu một thành viên nào đó là $$\{a\}$$ và không có gì là $$E$$, và nếu không thì trống rỗng. Một giao hữu hạn là trống nếu một thành viên nào đó trống, là $$\{a\}$$ nếu một thành viên nào đó là $$\{a\}$$ và không có gì là trống, và là khác $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô mịn hơn và thô hơn)</p>

Với hai tôpô $$\mathcal T_1,\mathcal T_2$$ trên cùng một tập, $$\mathcal T_2$$ **mịn hơn** $$\mathcal T_1$$ nếu $$\mathcal T_1\subseteq\mathcal T_2$$. Khi đó $$\mathcal T_1$$ **thô hơn** $$\mathcal T_2$$.

</div>

Sự bao gồm là một thứ tự một phần. Mỗi tôpô bao gồm chính nó. Sự bao gồm lẫn nhau thúc đẩy bình đẳng. Và nếu $$\mathcal T_1\subseteq\mathcal T_2\subseteq\mathcal T_3$$, mỗi bộ trong $$\mathcal T_1$$ cũng nằm trong $$\mathcal T_3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tôpô được xác định bởi các tập hợp đóng)</p>

Một họ $$\mathcal C\subseteq\mathcal P(E)$$ chính xác là họ các tập hợp đóng của một tôpô nếu và chỉ khi $$\varnothing,E\in\mathcal C$$, giao tùy ý của các thành viên của $$\mathcal C$$ thuộc về $$\mathcal C$$, và hợp hữu hạn của các thành viên của $$\mathcal C$$ thuộc về $$\mathcal C$$. Tôpô là $$\{E\setminus F:F\in\mathcal C\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal C$$ bao gồm các tập hợp đóng của một tôpô. Các bổ sung của $$E$$ và $$\varnothing$$ đang mở, vì vậy cả hai đều đóng. Đối với mỗi họ tập hợp đóng $$F_i$$, định luật De Morgan cho

$$
E\setminus\bigcap_i F_i=\bigcup_i(E\setminus F_i).
$$

Mặt phải là một sự hợp nhất tùy ý của các tập mở, vì vậy giao ở bên trái đóng lại. Đối với một họ hữu hạn, định luật De Morgan cũng cho

$$
E\setminus\bigcup_{i=1}^n F_i=\bigcap_{i=1}^n(E\setminus F_i).
$$

Mặt phải được mở bởi định nghĩa giao hữu hạn, vì vậy hợp hữu hạn bị đóng.

Ngược lại, giả sử $$\mathcal C$$ đáp ứng ba quy tắc được nêu và đặt $$\mathcal T=\{E\setminus F:F\in\mathcal C\}$$. Việc bổ sung $$E$$ và $$\varnothing$$ đặt cả hai vào $$\mathcal T$$. Một hiệp hội tùy tiện của các thành viên của $$\mathcal T$$ là sự bổ sung cho một giao thông tùy tiện của các thành viên của $$\mathcal C$$. Một giao hữu hạn của các thành viên của $$\mathcal T$$ là sự bổ sung cho một hợp hữu hạn của các thành viên của $$\mathcal C$$. Các giả định về $$\mathcal C$$ đưa cả hai kết quả vào $$\mathcal T$$. Do đó $$\mathcal T$$ là một tôpô. Các tập hợp đóng của nó chính xác là $$\mathcal C$$ bởi vì lấy bổ sung hai lần phục hồi tập hợp ban đầu.

</details>

## Lân cận, bao đóng, phần trong và biên {#neighborhoods-closure-interior-and-boundary}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lân cận)</p>

Một tập con $$N\subseteq E$$ là **lân cận** của $$x$$ nếu nó chứa một tập mở có chứa $$x$$.

$$
N\text{ is a neighborhood of }x
\quad\Longleftrightarrow\quad
\exists U\in\mathcal T,\quad x\in U\subseteq N.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự cởi mở là một tài sản địa phương)</p>

Một bộ $$U\subseteq E$$ mở nếu và chỉ khi nó là một lân cận của mỗi $$x\in U$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$U$$ mở, nó phục vụ như một tập hợp mở riêng trong định nghĩa lân cận tại mỗi điểm của nó. Ngược lại, giả sử $$U$$ là một lân cận của mỗi $$x\in U$$. Mỗi bộ $$x$$ như vậy nằm trong một tập hợp mở chứa trong bộ $$U$$. Do đó, sự hợp nhất của tất cả các tập hợp mở trong $$U$$ là $$U$$. Các định nghĩa chủ đề tôpô làm cho hợp này mở ra, bao gồm cả trường hợp $$U=\varnothing$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bao đóng)</p>

**đóng** của $$A\subseteq E$$ là điểm giao nhau của các tập đóng chứa $$A$$.

$$
\overline A=\bigcap\{F\subseteq E\mid E\setminus F\in\mathcal T,\ A\subseteq F\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phần trong)</p>

**nội thất** của $$A\subseteq E$$ là sự hợp nhất của các tập hợp mở có trong $$A$$.

$$
\operatorname{int}(A)=\bigcup\{U\in\mathcal T\mid U\subseteq A\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Biên)</p>

**biên** của $$A$$ bao gồm các điểm đóng nằm bên ngoài nội thất.

$$
\partial A=\overline A\setminus\operatorname{int}(A).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mô tả về vùng ngoại và khu vực)</p>

Cho $$(E,\mathcal T)$$ là một không gian topological và $$A\subseteq E$$. Hãy viết $$\mathcal N(x)$$ cho họ lân cận $$x$$.

$$
\mathcal N(x)=\{N\subseteq E\mid \exists U\in\mathcal T,\ x\in U\subseteq N\}.
$$

Việc đóng là bộ siêu tập hợp đóng kín nhỏ nhất của $$A$$.

$$
\begin{aligned}
A&\subseteq\overline A,\qquad E\setminus\overline A\in\mathcal T,\\
\forall F\subseteq E,\quad
(A\subseteq F\ \land\ E\setminus F\in\mathcal T)
&\ \Longrightarrow\ \overline A\subseteq F.
\end{aligned}
$$

Nội thất là tập con mở lớn nhất của $$A$$.

$$
\begin{aligned}
\operatorname{int}(A)&\subseteq A,\qquad \operatorname{int}(A)\in\mathcal T,\\
\forall U\in\mathcal T,\quad U\subseteq A
&\ \Longrightarrow\ U\subseteq\operatorname{int}(A).
\end{aligned}
$$

Đối với mỗi $$x\in E$$, thành viên trong các tập hợp này và trong ranh giới được đặc trưng bởi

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

Đặc biệt, biên đã đóng.

$$
\partial A=\overline A\cap\overline{E\setminus A},
\qquad E\setminus\partial A\in\mathcal T.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gia đình định nghĩa $$\overline A$$ chứa $$E$$. Đường giao của nó được đóng bởi các quy tắc tập hợp đóng, chứa $$A$$, và là một tập con của mỗi tập hợp đóng có chứa $$A$$. Các hợp xác định $$\operatorname{int}(A)$$ chứa mỗi tập hợp mở trong $$A$$. Nó được mở bởi định nghĩa hợp và nằm ở $$A$$.

Nếu $$x\notin\overline A$$, tập mở $$E\setminus\overline A$$ là một khu vực của $$x$$ tách khỏi $$A$$. Ngược lại, nếu một lân cận của $$x$$ bỏ lỡ $$A$$, chọn một khu vực mở $$U$$ chứa $$x$$ bên trong lân cận đó. Sau đó $$E\setminus U$$ được đóng và chứa $$A$$, do đó $$\overline A\subseteq E\setminus U$$ và $$x\notin\overline A$$.

Nếu $$x\in\operatorname{int}(A)$$, có một tập mở chứa $$x$$ và nằm trong $$A$$, cụ thể là nội thất. Ngược lại, bất kỳ tập hợp mở nào trong $$A$$ và chứa $$x$$ đóng góp vào sự hợp trong định nghĩa, do đó $$x\in\operatorname{int}(A)$$.

Theo mô tả lân cận của nội thất, $$x\notin\operatorname{int}(A)$$ chính xác khi không có lân cận của $$x$$ được chứa trong $$A$$. Tương đương, mỗi lân cận gặp $$E\setminus A$$. Kết hợp điều này với mô tả khu vực của việc đóng cho ra tiêu chí biên và công thức giao. Mỗi khóa trong công thức đều đóng, vì vậy biên cũng đóng.

</details>

Trong tôpô thực thông thường, $$A=(0,1]$$ có $$\operatorname{int}(A)=(0,1)$$, $$\overline A=[0,1]$$ và $$\partial A=\{0,1\}$$. Mỗi điểm của $$(0,1)$$ có khoảng cách nhỏ bên trong $$A$$. Mỗi khoảng cách xung quanh một điểm cuối đều đáp ứng cả $$A$$ và bổ sung của nó. Một điểm bên ngoài $$[0,1]$$ có khoảng cách rời nhau với $$A$$.

Hãy để $$A\subseteq E$$, và để $$\mathcal N(x)$$ biểu thị họ các lân cận của $$x$$ trong $$E$$.

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-isolated-point.png' | relative_url }}" alt="Một đĩa đơn xanh mở được tách ra khỏi điểm p. Một đĩa nhỏ màu cam mở xung quanh p cắt bộ chỉ ở p." width="1440" height="630">
  <figcaption>Lân cận cam của \(p\) gặp \(A\) chỉ ở \(p\), vì vậy \(p\) là cô lập.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Điểm cô lập)</p>

Một điểm $$x\in A$$ là **cách ly trong** $$A$$ nếu một số lân cận của $$x$$ gặp $$A$$ chỉ ở $$x$$.

$$
x\text{ is isolated in }A
\quad\Longleftrightarrow\quad
x\in A\ \land\ \exists N\in\mathcal N(x),\ N\cap A=\{x\}.
$$

</div>

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-accumulation-point.png' | relative_url }}" alt="Ba lân cận tròn đốn nhúng được tập trung ở x trên ranh giới của đĩa xanh mở. Mỗi lân cận bao gồm một điểm màu cam bên trong đĩa khác biệt với x." width="1440" height="630">
  <figcaption>Mỗi lân cận của \(x=(1,0)\) gặp bên trong đĩa. Các điểm màu cam minh họa cách một lân cận nhỏ hơn vẫn có một điểm \(A\) khác biệt với \(x\).</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Điểm tụ)</p>

Một điểm $$x\in E$$ là **điểm tích lũy**, hoặc **điểm giới hạn**, của $$A$$ nếu mỗi lân cận của $$x$$ chứa một điểm $$A$$ khác biệt với $$x$$. Bộ các điểm tích lũy là **tập hợp dẫn xuất**, được biểu thị bởi $$A'$$.

$$
x\in A'
\quad\Longleftrightarrow\quad
\forall N\in\mathcal N(x),\ \exists y\in A,\qquad y\in N\ \land\ y\ne x.
$$

Tương đương, mỗi lân cận của $$x$$ gặp $$A\setminus\{x\}$$. Bằng cách mô tả lân cận đóng,

$$
x\in A'\quad\Longleftrightarrow\quad x\in\overline{A\setminus\{x\}}.
$$

</div>

<figure class="article-figure">
  <img src="{{ '/assets/topo-space-adherent-points.png' | relative_url }}" alt="Phanele bên trái cho thấy đĩa mở và p. Phanele bên phải cho thấy đĩa đóng và p, thêm ranh giới tròn vào tập hợp các điểm gắn liền." width="1440" height="630">
  <figcaption>Các điểm bám kết tạo thành dấu chấm kết thúc \(\overline{A}=\bar B(0,1)\cup\{p\}\). Các biên vững chắc bao gồm ranh giới, và điểm cách ly \(p\) vẫn ở trong việc đóng.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Điểm dính)</p>

Một điểm $$x\in E$$ là một **điểm tham gia** của $$A$$ nếu mỗi lân cận của $$x$$ đáp ứng $$A$$. Điểm giao có thể là $$x$$.

$$
x\text{ is adherent to }A
\quad\Longleftrightarrow\quad
\forall N\in\mathcal N(x),\ N\cap A\ne\varnothing
\quad\Longleftrightarrow\quad
x\in\overline A.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bao đóng, điểm tụ và điểm cô lập)</p>

Việc đóng bao gồm các điểm của $$A$$ cùng với các điểm tích lũy. Các điểm tách biệt là các điểm của $$A$$ nằm bên ngoài bộ dẫn xuất.

$$
\overline A=A\cup A',
\qquad
\{x\in A\mid x\text{ is isolated in }A\}=A\setminus A'.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x\in A$$, mỗi lân cận của $$x$$ gặp $$A$$ ở $$x$$. Nếu $$x\in A'$$, mỗi lân cận gặp $$A\setminus\{x\}$$ và do đó gặp $$A$$. Do đó là $$A\cup A'\subseteq\overline A$$. Ngược lại, nếu $$x\in\overline A\setminus A$$, mỗi lân cận gặp $$A=A\setminus\{x\}$$, cho ra $$x\in A'$$. Do đó $$\overline A=A\cup A'$$.

Xây dựng $$x\in A$$. Nếu $$x\notin A'$$, một số lân cận $$N$$ bỏ lỡ $$A\setminus\{x\}$$. Từ $$x\in N\cap A$$, điều này có nghĩa là $$N\cap A=\{x\}$$, do đó $$x$$ được cô lập. Ngược lại, một lân cận như vậy bỏ lỡ $$A\setminus\{x\}$$, cho ra $$x\notin A'$$.

</details>

Ví dụ, hãy để $$A=(0,1)\cup\{2\}$$ trong tôpô thực thông thường. Khoảng khoảng $$(3/2,5/2)$$ gặp $$A$$ chỉ ở $$2$$, do đó $$2$$ được cô lập. Mỗi lân cận của một điểm trong $$[0,1]$$ chứa các điểm của $$(0,1)$$ khác biệt với điểm đó, do đó $$[0,1]\subseteq A'$$. Một điểm bên ngoài tập hợp đóng $$[0,1]\cup\{2\}$$ có một khu vực rời nhau với $$A$$. Do đó $$A'=[0,1]$$ và $$\overline A=[0,1]\cup\{2\}$$. Đặc biệt, $$0$$ là điểm tích lũy bên ngoài $$A$$, và $$2$$ là điểm bám sát được tách ra trong $$A$$.

## Không gian con và cơ sở {#subspaces-and-bases}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định lý - Định nghĩa</span> (Tôpô không gian phụ)</p>

Đối với $$A\subseteq E$$, **Tôpô không gian phụ** được dẫn đầu bởi $$\mathcal T$$ là

$$
\mathcal T_A=\{A\cap U\mid U\in\mathcal T\}.
$$

Một thành viên của $$\mathcal T_A$$ được gọi là **tương đối mở** trong $$A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tập hợp $$A\cap\varnothing$$ và $$A\cap E$$ cho thấy $$\varnothing$$ và $$A$$. Đối với mỗi họ dấu vết $$V_i=A\cap U_i$$, sự hợp của họ là $$A\cap\bigcup_i U_i$$, vì vậy nó tương đối mở. Đối với nhiều dấu vết hữu hạn, giao của chúng là $$A\cap\bigcap_{i=1}^n U_i$$, cũng tương đối mở. Vì vậy, cả ba định nghĩa đều đúng. Lấy bổ sung trong $$A$$ sẽ mang lại $$A\setminus(A\cap U)=A\cap(E\setminus U)$$, do đó các tập hợp tương đối đóng chính xác là dấu vết của các tập hợp đóng trong $$E$$.

</details>

Đối với $$A=[0,1]$$ bên trong đường thực thông thường, $$[0,1/2)=A\cap(-1,1/2)$$ là tương đối mở. Sự bổ sung của nó trong $$A$$ là $$[1/2,1]$$, do đó sự bổ sung tương đối đóng. Nếu $$A$$ tự mở trong $$E$$, mỗi bộ tương đối mở $$A\cap U$$ cũng được mở trong $$E$$ bởi định nghĩa giao hữu hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Cơ sở)</p>

Một họ $$\mathcal B\subseteq\mathcal T$$ là một **cơ sở** cho $$\mathcal T$$ nếu mỗi tập hợp mở là một hợp của các thành viên của $$\mathcal B$$. Phiên bản địa của tình trạng là

$$
\forall U\in\mathcal T,\ \forall x\in U,\
\exists B\in\mathcal B,\qquad x\in B\subseteq U.
$$

Một đại diện như một hợp cung cấp một bộ cơ bản có chứa $$x$$. Ngược lại, nếu điều kiện địa phương là đúng, sự hợp nhất của mọi tập cơ bản trong $$U$$ là $$U$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xây dựng tôpô từ một cơ sở)</p>

Một họ $$\mathcal B\subseteq\mathcal P(E)$$ là cơ sở cho một số tôpô trên $$E$$ nếu và chỉ khi nó đáp ứng các điều kiện sau:

1. $$\displaystyle E=\bigcup_{B\in\mathcal B}B$$.
2. Nếu $$B_1,B_2\in\mathcal B$$ và $$x\in B_1\cap B_2$$, có $$B_3\in\mathcal B$$ với $$x\in B_3\subseteq B_1\cap B_2$$.

Tôpô là họ tất cả các hợp của tập hợp trong $$\mathcal B$$. Đặc biệt, một tấm bảo hiểm của $$E$$ được đóng trong các giao hữu hạn đáp ứng các điều kiện này.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal B$$ là cơ sở cho một tôpô. Vì $$E$$ mở, bộ cơ bản bao gồm $$E$$. Nếu $$x\in B_1\cap B_2$$, giao mở, do đó tài sản cơ sở địa phương cung cấp $$B_3$$.

Ngược lại, hãy để $$\mathcal T_{\mathcal B}$$ là họ tất cả các hiệp hội thành viên của $$\mathcal B$$. Hợp của họ rỗng cho $$\varnothing$$, và điều kiện bao phủ cho $$E$$. Một hiệp hội các hiệp hội của các tập hợp cơ bản là một hiệp hội của các tập hợp cơ bản.

Giả sử $$U,V\in\mathcal T_{\mathcal B}$$ và $$x\in U\cap V$$. Chọn bộ cơ bản $$B_1,B_2$$ với $$x\in B_1\subseteq U$$ và $$x\in B_2\subseteq V$$. Điều kiện giao địa phương cho ra một bộ cơ bản chứa $$x$$ bên trong $$U\cap V$$. Do đó, $$U\cap V$$ là sự hợp nhất của mọi tập cơ bản mà nó chứa. Induction cho phép đóng đối với tất cả các giao hữu hạn.

Tôpô kết quả chứa $$\mathcal B$$, và mỗi thành viên là một hợp của các bộ cơ bản theo cấu trúc. Bất kỳ tôpô nào với cơ sở $$\mathcal B$$ phải có chính xác các hợp này như các tập hợp mở. Nếu gia đình đóng đối với các giao hữu hạn, ta có thể sử dụng $$B_3=B_1\cap B_2$$ để đáp ứng điều kiện giao địa phương.

</details>

Các hình cầu mở trong không gian métric tạo thành một cơ sở. Nếu $$x\in B(a,r)\cap B(b,s)$$, bán kính $$\min\{r-d(a,x),s-d(b,x)\}$$ là tích cực. Bằng sự bất đẳng thức tam giác, hình cầu xung quanh $$x$$ với bán kính này nằm trong cả hai hình cầu ban đầu. Do đó, tôpô cơ bản phục hồi các tập hợp mở được xác định bởi metric.

## Các tiên đề tách {#separation-properties}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian Hausdorff)</p>

Một không gian là **Hausdorff** nếu các điểm khác nhau có lân cận mở tách rời.

$$
\forall x,y\in E,\ x\ne y
\ \Longrightarrow\
\exists U,V\in\mathcal T,\quad x\in U,\ y\in V,\ U\cap V=\varnothing.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Singleton)</p>

Một **đơn** là một tập hợp với chính xác một yếu tố. Đối với điểm $$x\in E$$, đơn vị chứa $$x$$ được đánh dấu bằng $$\{x\}$$.

$$
\{x\}=\{y\in E\mid y=x\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Những chiếc đơn trong một không gian Hausdorff)</p>

Mọi người trong một căn nhà Hausdorff đều đóng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xây dựng $$x\in E$$. Đối với mỗi $$y\in E\setminus\{x\}$$, chọn các tập mở tách rời có chứa lần lượt $$x$$ và $$y$$. Tập mở chứa $$y$$ nằm trong $$E\setminus\{x\}$$. Vì vậy, sự bổ sung này là một khu vực của mọi điểm nó chứa, vì vậy nó mở.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập con rời rạc)</p>

Một tập con $$A\subseteq E$$ là **phân biệt** nếu mỗi điểm của nó được tách ra trong $$A$$. Điều này có nghĩa là mỗi $$x\in A$$ có một lân cận mở ở $$E$$ mà chỉ gặp $$A$$ tại $$x$$.

$$
\forall x\in A,\ \exists U\in\mathcal T,\qquad U\cap A=\{x\}.
$$

Tương đương, mỗi đơn vị $$\{x\}$$ với $$x\in A$$ đều mở trong tôpô phụ không gian $$\mathcal T_A$$. Vì mỗi tập con của $$A$$ là sự hợp nhất của các đơn vị này, điều này tương đương với $$\mathcal T_A=\mathcal P(A)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tập con hữu hạn của không gian Hausdorff là tập rời rạc)</p>

Nếu $$E$$ là Hausdorff và $$A\subseteq E$$ là hữu hạn, thì $$A$$ là phân biệt.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xây dựng $$x\in A$$. Theo định lý singleton, các điểm khác của $$A$$ tạo thành một hợp hữu hạn của các singleton đóng. Do đó $$A\setminus\{x\}$$ đóng trong $$E$$, và $$U=E\setminus(A\setminus\{x\})$$ mở. Từ $$U\cap A=\{x\}$$, điểm $$x$$ được tách ra trong $$A$$. Điều này đúng với mỗi $$x\in A$$.

</details>

Một tập con vô hạn cũng có thể được phân biệt. Ví dụ, $$\mathbb Z$$ là phân biệt trong tôpô thực thông thường bởi vì $$(n-\tfrac12,n+\tfrac12)\cap\mathbb Z=\{n\}$$ cho mỗi số nguyên $$n$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian chính quy)</p>

Ở đây **chính quy** có nghĩa là một điểm và một tập hợp đóng bỏ nó có khu vực mở tách nhau. Đó là, nếu $$F$$ đóng và $$x\in E\setminus F$$, có $$U,V\in\mathcal T$$ với $$x\in U$$, $$F\subseteq V$$ và $$U\cap V=\varnothing$$.

</div>

Công ước này tách biệt sự chính quy từ tình trạng đơn vị. Một không gian chính quy với các đơn vị đóng là Hausdorff bằng cách áp dụng chính quy cho $$x$$ và $$F=\{y\}$$. Không gian métric là Hausdorff vì các hình cầu trong bán kính $$d(x,y)/2$$ xung quanh $$x,y$$ khác nhau rời nhau. Họ cũng chính quy. Nếu $$F$$ đóng và $$x\notin F$$ đóng, chọn $$r>0$$ với $$B(x,r)\cap F=\varnothing$$. Tập mở $$B(x,r/2)$$ chứa $$x$$, và bổ sung của hình cầu đóng $$\bar B(x,r/2)$$ chứa $$F$$. Những lân cận này rời nhau.

## Tính compact và tính compact địa phương {#compactness-and-local-compactness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập con compact)</p>

Một tập con $$K\subseteq E$$ là **nhỏ compact** nếu mỗi trang bị mở có một trang bị phụ hữu hạn.

$$
K\subseteq\bigcup_{i\in I} U_i,\quad U_i\in\mathcal T
\quad\Longrightarrow\quad
\exists J\subseteq I\text{ finite with }K\subseteq\bigcup_{i\in J}U_i.
$$

Sự nhỏ compact có thể được kiểm tra tương đương bằng cách sử dụng các bộ tương đối mở trong $$K$$. Thay thế mỗi tập mở môi trường $$U_i$$ bằng dấu vết $$K\cap U_i$$ của nó giữ lại chính xác chỉ số nào bao gồm $$K$$. Ngược lại, mỗi bộ tương đối mở là một dấu vết như vậy.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-compactness.png' | relative_url }}" alt="Cùng một hình elip màu nâu được phủ bởi các tập mở xanh tươi chồng chéo. Năm bộ gốc đủ để bao phủ toàn bộ hình thái." width="1440" height="594">
  <figcaption>Một trang bìa mở được chọn và một trang bìa dưới cùng một bộ.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tập con đóng của tập compact và hợp hữu hạn các tập compact)</p>

1. Một tập con tương đối đóng của một tập con không gian nhỏ compact là nhỏ compact.
2. Một sự kết hợp hữu hạn của các tập con nhỏ compact của cùng một không gian là nhỏ compact.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$K$$ là nhỏ compact và để $$C$$ được đóng trong không gian phụ $$K$$. Với một phủ mở của $$C$$ với các tập mở môi trường, cắt thành viên của nó với $$K$$ và thêm tập mở tương đối $$K\setminus C$$. Gia đình được tạo ra bao gồm $$K$$. Một lớp phủ phụ hữu hạn tồn tại, và xóa $$K\setminus C$$ để lại một lớp phủ của $$C$$ bởi vì nó không chứa điểm của $$C$$. Các bộ môi trường tương ứng với các dấu vết còn lại tạo ra lớp phủ dưới hữu hạn mong muốn.

Giả sử $$K_1,\ldots,K_n$$ là nhỏ compact và một họ mở bao gồm $$\bigcup_{i=1}^n K_i$$. Họ này bao gồm mỗi $$K_i$$, vì vậy cho mỗi $$i$$ có một họ con hữu hạn bao gồm $$K_i$$. Sự hợp nhất của những gia đình hữu hạn này là hữu hạn và bao gồm sự hợp nhất đầy đủ.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tách một điểm từ một tập hợp nhỏ compact)</p>

Nếu $$E$$ là Hausdorff, $$K\subseteq E$$ là nhỏ compact, và $$x\notin K$$, có các tập mở rời nhau $$U,V$$ với $$x\in U$$ và $$K\subseteq V$$. Do đó, mỗi tập con nhỏ compact của không gian Hausdorff đều đóng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$y\in K$$, phân tách Hausdorff cho ra các tập mở rời nhau $$U_y,V_y$$ xung quanh $$x,y$$, tương ứng. Các bộ $$V_y$$ tạo thành một phủ mở của $$K$$. Chọn $$y_1,\ldots,y_n$$ để $$V_{y_1},\ldots,V_{y_n}$$ đã bao gồm $$K$$. Đặt

$$
U=\bigcap_{i=1}^n U_{y_i},\qquad V=\bigcup_{i=1}^n V_{y_i}.
$$

Đường giao cắt là hữu hạn, vì vậy $$U$$ là mở và chứa $$x$$. Hợp $$V$$ mở và chứa $$K$$. Nếu một điểm là trong cả hai, nó sẽ nằm trong khoảng $$V_{y_i}$$ và cũng trong tương ứng $$U_{y_i}$$, điều đó là không thể. Đối với $$K=\varnothing$$, lấy $$U=E$$ và $$V=\varnothing$$. Đối với mỗi điểm bên ngoài $$K$$ ta bây giờ có một khu vực mở rời nhau từ $$K$$, vì vậy $$E\setminus K$$ là mở.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian compact địa phương)</p>

Một không gian là **Dòng nhỏ compact** nếu mỗi điểm có một lân cận nhỏ compact. Tương tự, cho mỗi $$x\in E$$ có một tập mở $$U$$ và một bộ nhỏ compact $$K$$ như vậy là $$x\in U\subseteq K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lân cận thu hẹp)</p>

Trong không gian Hausdorff, nếu một lân cận $$N$$ của $$x$$ có ranh giới nhỏ compact, nó chứa một lân cận đóng của $$x$$. Trong một không gian Hausdorff nhỏ compact, mỗi lân cận của một điểm chứa một lân cận nhỏ compact của điểm đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Kể từ $$x\in\operatorname{int}(N)$$, nó nằm bên ngoài $$\partial N$$. Chia tách $$x$$ từ bộ nhỏ compact $$\partial N$$ bằng các tập mở rời nhau $$U,V$$, tương ứng. Mỗi điểm của $$V$$ có một lân cận rời nhau với $$U$$, vì vậy $$V\cap\overline U=\varnothing$$. Đặc biệt, $$\overline U$$ bỏ lỡ $$\partial N$$. Đặt $$F=\overline{U\cap N}$$. Đây là một lân cận đóng của $$x$$ bởi vì nó chứa tập mở $$U\cap\operatorname{int}(N)$$. Cũng là $$F\subseteq\overline U\cap\overline N$$. Vì $$\overline N=\operatorname{int}(N)\cup\partial N$$ và $$\overline U$$ bỏ qua ranh giới, điều đó có nghĩa là $$F\subseteq N$$.

Trong trường hợp nhỏ compact địa phương, hãy để $$K$$ là một lân cận nhỏ compact của $$x$$. Các định lý đầu tiên về Hausdorff nhỏ compact tiểu tập cho rằng $$K$$ là đóng, do đó $$\overline{N\cap K}\subseteq K$$. Biên $$\partial(N\cap K)$$ đóng và nằm trong bao đóng này, do đó là một tập con đóng của $$K$$ và nhỏ compact. Sử dụng lập luận biên nhỏ ở trên cho $$N\cap K$$. Lân cận đóng kết quả nằm bên trong $$K$$, vì vậy nó được định lý về các tập con đóng.

</details>

## Tính đếm được và sự hội tụ {#countability-and-convergence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập con trù mật)</p>

Một tập con $$D\subseteq E$$ là **dày đặc** nếu nó đáp ứng tất cả các tập mở khác rỗng.

</div>

Nguyên tắc đóng của lân cận là $$D\text{ dense}\Longleftrightarrow\overline D=E$$. Nếu $$D$$ dày đặc, bất kỳ khu vực nào của bất kỳ điểm nào có chứa một tập hợp mở khác rỗng và do đó đáp ứng $$D$$. Ngược lại, nếu $$\overline D=E$$ và $$U$$ khác rỗng và mở, chọn $$x\in U$$. Lân cận $$U$$ của $$x\in\overline D$$ gặp $$D$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tiên đề đếm được thứ nhất, tiên đề đếm được thứ hai và tính khả ly)</p>

1. Một không gian là **đầu tiên đếm được** nếu mỗi điểm $$x$$ có một cơ sở địa phương được đếm được của các lân cận mở. Điều này có nghĩa là mỗi lân cận của $$x$$ chứa ít nhất một thành viên của cơ sở đó.
2. Một không gian là **thứ hai tính toán** nếu tôpô của nó có một cơ sở đếm được.
3. Một không gian là **tách rời** nếu nó có một tập con dày đặc đếm được.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hệ quả của cơ sở đếm được)</p>

Mỗi không gian thứ hai đếm được là đầu tiên đếm được và tách ra.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để tính toán lần đầu tại $$x$$, chỉ giữ các bộ cơ bản chứa $$x$$. Mỗi lân cận chứa một tập hợp mở khoảng $$x$$, và tập hợp mở đó chứa một tập hợp cơ bản khoảng $$x$$. Do đó, họ đếm được giữ lại là một cơ sở địa phương. Để tách rời, chọn một điểm từ mỗi bộ cơ bản khác rỗng. Bộ được chọn là tối đa đếm được. Mỗi tập mở khác rỗng chứa một bộ cơ bản khác rỗng và do đó chứa một trong những điểm được chọn.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự hội tụ topological)</p>

Một chuỗi $$(x_n)$$ **hội tụ** đến $$x$$ nếu nó cuối cùng là trong mỗi lân cận của $$x$$.

$$
x_n\to x
\quad\Longleftrightarrow\quad
\forall U\in\mathcal T\text{ with }x\in U,\
\exists N\in\mathbb N,\
\forall n\ge N,\ x_n\in U.
$$

Chỉ cần kiểm tra các lân cận mở vì mỗi lân cận có một. Khi một métric gây ra tôpô, nó đủ để kiểm tra các hình cầu xung quanh $$x$$, cho phép tiêu chí hội tụ métric.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính riêng của giới hạn trong không gian Hausdorff)</p>

Nếu $$E$$ là Hausdorff và một chuỗi hội tụ với $$x$$ và $$y$$ trong $$E$$, thì $$x=y$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x\ne y$$, hãy tách ra khu vực mở $$U,V$$ của $$x,y$$. Các thuật ngữ nằm trong $$U$$ từ một số chỉ số $$N_1$$ trở đi và trong $$V$$ từ một số chỉ số $$N_2$$ trở đi. Một thuật ngữ có chỉ số ít nhất là $$\max\{N_1,N_2\}$$ sau đó phải nằm trong giao của họ rỗng, một mâu thuẫn.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Việc đóng đối với trình tự trong các không gian đếm được lần đầu tiên)</p>

Trong mọi không gian topological, một giới hạn của một chuỗi từ $$A$$ thuộc về $$\overline A$$. Trong một không gian đếm được lần đầu tiên đối lập giữ.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x_n\in A$$ và $$x_n\to x$$, mỗi lân cận của $$x$$ chứa khoảng $$x_n$$. Do đó nó đáp ứng $$A$$, do đó $$x\in\overline A$$. Đối với ngược lại, hãy để $$x\in\overline A$$ và lấy một cơ sở địa phương đếm được $$U_1,U_2,\ldots$$ tại $$x$$, lặp lại thành viên nếu có vô số hữu hạn. Đặt $$V_n=\bigcap_{j=1}^n U_j$$. Mỗi $$V_n$$ là một lân cận mở, nên chọn $$x_n\in A\cap V_n$$. Với bất kỳ lân cận $$N$$, khoảng $$U_k$$ được chứa trong $$N$$. Đối với tất cả $$n\ge k$$, $$x_n\in V_n\subseteq U_k\subseteq N$$. Do đó $$x_n\to x$$.

</details>

Mỗi không gian métric là đầu tiên đếm được. Ở $$x$$, các hình cầu $$B(x,1/n)$$ tạo thành một cơ sở địa phương đếm được bởi vì mỗi lân cận của $$x$$ chứa một hình cầu có bán kính tích cực. Việc tính toán đầu tiên cung cấp khả năng kiểm tra một bộ sưu tập các lân cận đếm được, giảm đi mà không cần một số liệu.

## Tính liên tục và phép đồng phôi {#continuity-and-homeomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục)</p>

Một ánh xạ $$f:(E,\mathcal T)\to(F,\mathcal S)$$ là **liên tục** nếu hình ảnh ngược của mỗi tập mở mở.

$$
\forall V\in\mathcal S,\qquad f^{-1}(V)\in\mathcal T.
$$

Nó là **liên tục tại** $$x\in E$$ nếu hình ảnh ngược của mỗi lân cận của $$f(x)$$ là một lân cận của $$x$$. Ở đây $$f^{-1}(V)=\{x\in E:f(x)\in V\}$$ là một hình ảnh ngược tập hợp và được xác định cho mỗi ánh xạ.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các thử nghiệm liên tục)</p>

Các điều kiện sau đây tương đương với $$f:E\to F$$.

1. $$f$$ là liên tục.
2. $$f^{-1}(C)$$ đóng trong $$E$$ cho mỗi $$C\subseteq F$$ đóng.
3. $$f$$ là liên tục ở mọi điểm của $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f$$ là liên tục và $$C$$ đóng, thì $$F\setminus C$$ là mở. Hình ngược của nó là $$E\setminus f^{-1}(C)$$, vì vậy $$f^{-1}(C)$$ đã đóng. Ngược lại, đối với mở $$V\subseteq F$$, áp dụng giả định đóng tập hợp cho $$F\setminus V$$ và thực hiện bổ sung để xem rằng $$f^{-1}(V)$$ là mở.

Nếu $$f$$ là liên tục và $$N$$ là một lân cận của $$f(x)$$, chọn mở $$V$$ với $$f(x)\in V\subseteq N$$. Sau đó $$f^{-1}(V)$$ là một tập hợp mở có chứa $$x$$ và chứa trong $$f^{-1}(N)$$, như cần thiết cho tính liên tục tại $$x$$.

Nếu $$f$$ là liên tục ở mọi điểm và $$V$$ là mở, thì cho bất kỳ $$x\in f^{-1}(V)$$ nào, bộ $$V$$ là một lân cận của $$f(x)$$. Do đó $$f^{-1}(V)$$ là một khu vực của mỗi điểm, làm cho nó mở.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục và tính liên tục theo dãy)</p>

Một ánh xạ liên tục gửi một chuỗi hội tụ đến một chuỗi hội tụ đến hình ảnh của giới hạn của nó.

$$
x_n\to x\qquad\Longrightarrow\qquad f(x_n)\to f(x).
$$

Nếu miền được đếm trước tiên, một ánh xạ đáp ứng ý nghĩa này cho mỗi chuỗi và giới hạn là liên tục.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$f$$ là liên tục và $$x_n\to x$$. Một lân cận mở $$V$$ của $$f(x)$$ có một hình ảnh ngược mở chứa $$x$$. Các thuật ngữ $$x_n$$ cuối cùng là trong $$f^{-1}(V)$$, do đó $$f(x_n)$$ cuối cùng là trong $$V$$. Điều này hiệu quả cho mỗi $$V$$ người như vậy.

Giả sử $$E$$ là đếm đầu tiên và $$f$$ không liên tục. Một số điểm $$x$$ không có liên tục hướng điểm, vì vậy có một khu vực mở $$V$$ của $$f(x)$$ mà cho $$f^{-1}(V)$$ không phải là một khu vực của $$x$$. Để xem tại sao ta có thể chọn $$V$$ mở, bắt đầu với bất kỳ khu vực chứng kiến thất bại và lấy một khu vực mở chứa trong nó. Nếu hình ảnh ngược nhỏ hơn là một lân cận, thì hình ảnh lớn hơn cũng sẽ là. Chọn một cơ sở địa phương giảm tính $$W_n$$ tại $$x$$ bằng cách lấy các giao hữu hạn liên tiếp của một cơ sở địa phương đếm. Mỗi điểm $$W_n$$ chứa một điểm $$x_n$$ bên ngoài điểm $$f^{-1}(V)$$. Điều kiện cơ bản cho $$x_n\to x$$, nhưng không có thuật ngữ $$f(x_n)$$ nằm trong $$V$$. Do đó, sự liên kết theo trình tự thất bại.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Một ánh xạ liên tục theo trình tự không liên tục</summary>

Cho $$E$$ là không đếm được và cho nó **Tôpô có tính toán**, trong đó một tập hợp mở nếu nó trống hoặc bổ sung của nó đếm được. Đây là một tôpô. Một hợp với một thành viên khác rỗng có bổ sung được chứa trong bổ sung đếm của thành viên đó. Một giao hữu hạn của các tập hợp mở khác rỗng có bổ sung đếm được bởi vì nó là sự kết hợp của nhiều bổ sung đếm được hữu hạn.

Nếu là $$x_n\to x$$, hãy để cho $$C=\{x_n:n\in\mathbb N,\ x_n\ne x\}$$. Bộ này đếm được và không bao gồm $$x$$, vì vậy $$E\setminus C$$ là một khu vực mở của $$x$$. Mỗi thuật ngữ trong lân cận đó bằng $$x$$. Do đó, mỗi chuỗi hội tụ cuối cùng là không đổi ở giới hạn của nó. Sự xác định từ tôpô này đến tôpô phân biệt trên cùng một tập gửi mỗi chuỗi hội tụ đến một chuỗi với cùng giới hạn, nhưng hình ảnh ngược của một đơn vị là một đơn vị. Trong một tập có độ đo không đếm được, bổ sung của nó là không đếm được, vì vậy singleton không mở trong lĩnh vực. Do đó, danh tính là không liên tục.

Không gian này cũng không phải là Hausdorff với giới hạn liên tục độc đáo. Hai tập mở khác rỗng phải giao nhau vì sự kết hợp của các bổ sung đếm được của chúng không thể làm hết một bộ không đếm được. Do đó, sự tách biệt của Hausdorff bằng đôi là đủ cho sự độc đáo của giới hạn, trong khi ví dụ này cung cấp sự độc đáo bởi một cơ chế khác nhau.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hợp thành, hạn chế và ảnh của tập compact)</p>

1. Một thành phần của các ánh xạ liên tục là liên tục.
2. Nếu $$f:E\to F$$ là liên tục tại mỗi điểm của $$A\subseteq E$$, thì $$f\restriction_A:A\to F$$ là liên tục với tôpô tiểu không gian trên $$A$$.
3. Nếu $$f:E\to F$$ là liên tục và $$K\subseteq E$$ là nhỏ compact, thì $$f(K)$$ là nhỏ compact.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy để $$f:E\to F$$ và $$g:F\to G$$ là liên tục. Đối với mở $$W\subseteq G$$, bộ $$g^{-1}(W)$$ được mở trong $$F$$. Do đó $$(g\circ f)^{-1}(W)=f^{-1}(g^{-1}(W))$$ mở trong $$E$$.

Đối với mở $$V\subseteq F$$ và $$x\in A\cap f^{-1}(V)$$, liên tục tại $$x$$ cho ra mở $$U_x\subseteq E$$ với $$x\in U_x\subseteq f^{-1}(V)$$. Sau đó $$A\cap U_x$$ là tương đối mở và nằm trong $$(f\restriction_A)^{-1}(V)$$. Nếu lấy sự hợp nhất của các khu vực tương đối mở cung cấp cho những điểm này đưa ra tất cả $$(f\restriction_A)^{-1}(V)$$. Do đó, việc hạn chế là liên tục.

Cho $$(V_i)_{i\in I}$$ là một trang bìa mở của $$f(K)$$. Các bộ $$f^{-1}(V_i)$$ được mở trong $$E$$ và bao gồm $$K$$. Sự nhỏ compact mang lại một kết thúc $$J\subseteq I$$ cho những hình ảnh ngược được lập chỉ số bởi $$J$$ vẫn bao gồm $$K$$. Đối với bất kỳ $$y\in f(K)$$, chọn $$x\in K$$ với $$f(x)=y$$. $$x$$ này thuộc về khoảng $$f^{-1}(V_j)$$ với $$j\in J$$, do đó là $$y\in V_j$$. Do đó, phụ gia hạn hữu hạn tương ứng bao gồm $$f(K)$$.

</details>

Sự ngược lại với câu lệnh hạn chế có thể thất bại ngay cả trên một đơn vị. Ví dụ, $$f:\mathbb R\to\mathbb R$$ được đưa ra bởi $$f(0)=1$$ và $$f(x)=0$$ cho $$x\ne0$$ là không liên tục tại $$0$$ vì $$f^{-1}((1/2,3/2))=\{0\}$$ không phải là một lân cận của $$0$$. Sự hạn chế của nó lên $$\{0\}$$ là liên tục vì các hình ảnh ngược duy nhất có thể là $$\varnothing$$ và $$\{0\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép đồng phôi)</p>

A **homomorphism** $$f:E\to F$$ là một đợt giao dịch như vậy mà cả $$f$$ và hàm ngược $$f^{-1}:F\to E$$ đều liên tục. Hai không gian là **homomorphic** nếu có một sự đồng hóa giữa chúng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f$$ là một homomorphism và $$A\subseteq E$$ là mở, thì $$f(A)=(f^{-1})^{-1}(A)$$ là mở trong $$F$$ bởi liên tục của hàm ngược. Ngược lại, nếu $$f(A)$$ mở, thì $$A=f^{-1}(f(A))$$ mở bằng tính liên tục của $$f$$ và khả năng tiêm. Sự nhận dạng trên một không gian là một phép đồng phôi, ngược của một phép đồng phôi trao đổi hai ánh xạ liên tục của nó, và một thành phần của homeomorphisms và ngược của nó là liên tục bởi định lý cấu. Ba sự kiện này cho phản xạ, đối xứng và chuyển động của việc là homomorphic.

</details>

## Tính liên thông {#connectedness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian liên thông)</p>

Một không gian $$E$$ là **không kết nối** nếu có các tập hợp mở khác rỗng $$U,V\subseteq E$$ với

$$
E=U\cup V,\qquad U\cap V=\varnothing.
$$

Nó là **kết nối** khi không có cặp như vậy tồn tại. Một tập con được kết nối khi tôpô của nó được kết nối.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tập vừa mở vừa đóng và ảnh qua ánh xạ liên tục)</p>

Một không gian được kết nối chính xác khi các tập hợp clopen duy nhất của nó là $$\varnothing$$ và $$E$$. Hình ảnh liên tục của một không gian kết nối được kết nối trong tôpô tiểu không gian của nó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong một cách tách $$E=U\cup V$$, hai tập mở là bổ sung cho nhau, vì vậy cả hai đều đóng. Ngược lại, một bộ clopen chính khác rỗng $$U$$ và bổ sung của nó tạo ra một sự tách.

Cho $$f:E\to F$$ là liên tục, với $$E$$ kết nối. Nếu $$f(E)$$ bị tách thành bộ khác rỗng tương đối mở $$U,V$$, hình ảnh ngược của chúng sẽ được mở trong $$E$$. Ví dụ, viết $$U=f(E)\cap W$$ với $$W$$ mở trong $$F$$, vì vậy $$f^{-1}(U)=f^{-1}(W)$$. Cả hai hình ảnh ngược đều khác rỗng rỗng vì mỗi bộ đáp ứng hình ảnh. Chúng rời nhau và bao gồm $$E$$, tạo ra một mâu thuẫn.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ: Một khoảng thực được kết nối</summary>

Giả sử một khoảng $$J\subseteq\mathbb R$$ có sự tách rời thành các bộ tương đối mở $$U,V$$. Chọn $$a\in U$$ và $$b\in V$$, đánh dấu lại các bộ nếu cần thiết để $$a<b$$. Khoảng $$[a,b]$$ nằm trong $$J$$. Đặt $$c=\sup(U\cap[a,b])$$. Vì $$V$$ tương đối mở khoảng $$b$$, các điểm của $$[a,b]$$ đủ gần $$b$$ thuộc về $$V$$. Đây là $$c<b$$. Nếu $$c\in U$$, độ mở tương đối cho một điểm của $$U\cap[a,b]$$ nghiêm ngặt bên phải của $$c$$, mâu thuẫn với ranh giới trên. Nếu $$c\in V$$, thì $$c>a$$ kể từ $$a\in U$$, và một khu vực tương đối của $$c$$ bỏ lỡ $$U$$. Điều này mâu thuẫn với sự tồn tại của các điểm $$U\cap[a,b]$$ gần với $$c$$ từ dưới, theo đó là từ thuộc tính tối cao. Cả hai trường hợp đều mâu thuẫn với $$c\in J=U\cup V$$.

</details>

## Tôpô tích {#product-topologies}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô sản phẩm)</p>

Cho $$(E_i,\mathcal T_i)_{i\in I}$$ là một họ không gian topological. **Tôpô sản phẩm** trên $$E=\prod_{i\in I} E_i$$ được tạo ra bởi các bộ cơ bản

$$
\prod_{i\in I} U_i,\qquad
U_i\in\mathcal T_i,\qquad
U_i=E_i\text{ for all but finitely many }i.
$$

Trong một sản phẩm hữu hạn, tất cả các phối hợp có thể bị hạn chế, vì vậy cho hai yếu tố các bộ cơ bản là hình chữ nhật mở $$U\times V$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các dự báo cơ sở sản phẩm và phối hợp)</p>

Gia đình được trưng bày là một cơ sở. Tôpô sản phẩm là tôpô thô nhất làm cho tất cả các dự đoán phối hợp $$p_i:E\to E_i$$ liên tục. Do đó, đối với ánh xạ $$f:Z\to E$$ từ không gian topological $$Z$$,

$$
f\text{ is continuous}
\quad\Longleftrightarrow\quad
p_i\circ f\text{ is continuous for each }i\in I.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy $$U_i=E_i$$ cho tất cả $$i$$ cung cấp toàn bộ sản phẩm. Sự giao của hai sản phẩm cơ bản là sản phẩm của các giao theo phối hợp. Những giao đó là mở, và các phối hợp có thể bị hạn chế thuộc về sự kết hợp của hai tập hợp hữu hạn. Do đó, giao là cơ bản, và định lý cơ bản áp dụng.

Đối với mở $$U\subseteq E_i$$, bộ $$p_i^{-1}(U)$$ chỉ giới hạn hợp $$i$$ và là cơ bản. Do đó, các dự đoán là liên tục. Trong bất kỳ tôpô nào làm cho các dự đoán liên tục, tất cả những hình ảnh ngược có một điều phối phải mở. Mỗi sản phẩm cơ bản là một giao hữu hạn của các bộ như vậy. Vì vậy, tất cả các sản phẩm cơ bản và do đó các hợp của chúng phải mở ra trong tôpô đó.

Nếu $$f$$ là liên tục, mỗi $$p_i\circ f$$ là liên tục theo thành phần. Ngược lại, giả sử tất cả các ánh xạ phối hợp đều liên tục. Đối với một bộ cơ bản $$\prod_{i\in I}U_i$$, hãy cho rằng $$J\subseteq I$$ là bộ số phối hợp hạn chế. Hình ngược của nó dưới $$f$$ là $$\bigcap_{i\in J}(p_i\circ f)^{-1}(U_i)$$, đó là mở. Bất kỳ tập mở nào là một hợp của các bộ cơ bản, và hình ảnh ngược đi lại với các hợp. Do đó $$f$$ là liên tục.

</details>

Khi tất cả các yếu tố là bản sao của $$F$$, sản phẩm $$F^I$$ là không gian của các hàm từ $$I$$ đến $$F$$. Dự án $$p_i$$ đánh giá một hàm ở $$i$$, và một khu vực cơ bản chỉ định các hạn chế mở ở chỉ có nhiều đầu vào hữu hạn. Không cần có tôpô trên bộ chỉ số cho việc xây dựng này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Không gian Hausdorff và đường chéo)</p>

Không gian $$E$$ là Hausdorff nếu và chỉ khi $$\Delta_E=\{(x,x):x\in E\}$$ được đóng vào $$E\times E$$ với tôpô sản phẩm của nó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$E$$ là Hausdorff và $$(x,y)\notin\Delta_E$$, hãy tách các khu vực mở $$U,V$$ của $$x,y$$. Sau đó $$U\times V$$ là một khu vực mở của $$(x,y)$$ mà không có đường vạch vì một điểm vạch trong hình chữ nhật sẽ có điều phối của nó ở $$U\cap V$$. Do đó, phần bù của đường vạch là mở. Ngược lại, nếu đường chọc bị đóng và $$x\ne y$$, có một hình chữ nhật mở $$U\times V$$ chứa $$(x,y)$$ và được chứa trong bổ sung. Nếu khoảng $$z$$ thuộc về $$U\cap V$$, thì $$(z,z)$$ sẽ thuộc về hình chữ nhật đó. Do đó $$U$$ và $$V$$ rời nhau, chứng minh sự tách biệt của Hausdorff.

</details>

<!-- ## Ví dụ và trường hợp đặc biệt

### Tôpô tầm thường và tôpô rời rạc

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô tầm thường và tôpô rời rạc)</p>

**Tôpô không phân biệt**, còn được gọi là tôpô tầm thường, là $$\{\varnothing,E\}$$. **tôpô phân biệt** là $$\mathcal P(E)$$. Đây là các tôpô thô và tốt nhất trên $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Mở các tập hợp, giới hạn, độ nhỏ compact và ánh xạ ở hai cực</summary>

1. **Không gian không phân biệt.** Khu vực mở duy nhất của bất kỳ điểm nào là $$E$$, vì vậy mỗi chuỗi hội tụ với mọi điểm. Không gian được kết nối bằng tiêu chí clopen. Nếu $$A\subseteq E$$ khác rỗng, bất kỳ tấm bìa mở nào của $$A$$ phải chứa $$E$$ chính nó, do đó $$A$$ là nhỏ compact. Một ánh xạ vào một không gian vô phân biệt là liên tục vì nó chỉ cần kéo lại toàn bộ không gian và tập hợp trống. Một ánh xạ liên tục từ không gian vô phân biệt đến không gian Hausdorff phải là không đổi nếu miền khác rỗng. Nếu không, hai điểm hình ảnh khác nhau có lân cận mở tách rời, hình ảnh ngược của họ sẽ là các tập hợp mở khác rỗng rỗng trong lĩnh vực vô định.
2. **Không gian riêng biệt.** Các điểm khác nhau có lân cận Singleton rời nhau. Vì $$\{x\}$$ mở, $$x_n\to x$$ buộc sự bình đẳng cuối cùng đến $$x$$. Sự bình đẳng cuối cùng cũng đủ để hội tụ. Các tập hợp hữu hạn là nhỏ compact bởi vì ta có thể chọn một thành viên trang phục cho mỗi điểm, và một tập hợp vô hạn có trang phục bằng các đơn vị không có trang phục hữu hạn. Bất kỳ ánh xạ nào từ một không gian riêng biệt là liên tục vì mỗi tập con của miền đều mở. Một ánh xạ liên tục từ không gian khác rỗng kết nối vào không gian riêng biệt là liên tục. Nếu hình ảnh của nó chứa ít nhất hai điểm, một đơn vị và bổ sung của nó sẽ tách khỏi hình ảnh, mâu thuẫn với việc bảo tồn sự kết nối.

</details>

### Không gian Euclid

Ở $$\mathbb R$$, gia đình khoảng cách mở bị chặn $$(a,b)$$ với $$a<b$$ bao gồm đường. Hai khoảng cách như vậy chia sẻ $$x$$ giao nhau trong khoảng với đầu cuối trái lớn hơn hai đầu cuối trái và đầu cuối phải nhỏ hơn hai đầu cuối phải. Các định lý cơ bản cung cấp tôpô thông thường. Những khoảng cách này chính xác là những hình cầu mở cho số liệu có giá trị tuyệt đối vì $$(a,b)=B((a+b)/2,(b-a)/2)$$.

Trên $$\mathbb R^n$$, tôpô sản phẩm có hộp mở như các bộ cơ bản. Nó phù hợp với tôpô métric Euclidean. Để xem điều này, hãy viết $$\lVert v\rVert_\infty=\max_i\lvert v_i\rvert$$ và $$\lVert v\rVert_2=(\sum_i v_i^2)^{1/2}$$. Vậy thì

$$
\lVert v\rVert_\infty\le \lVert v\rVert_2\le\sqrt n\,\lVert v\rVert_\infty.
$$

Một hình cầu Euclidean với bán kính $$r$$ nằm trong hộp mở của bán kính điều phối $$r$$ với cùng một trung tâm. Thùng của các đường dẫn xích cực $$r/\sqrt n$$ nằm trong hình cầu Euclidean. Mỗi hộp mở chứa $$x$$ chứa một hộp với trung tâm $$x$$ và bán kính phối hợp tích cực bằng nhau, bằng cách lấy khoảng cách tối thiểu đến nhiều mặt của nó. Những sự bao gồm này cho thấy hai gia đình cung cấp các lân cận giống nhau và do đó là các tập mở giống nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Heine – Borel)</p>

Đối với $$K\subseteq\mathbb R^n$$ với tôpô thông thường,

$$
K\text{ is compact}\quad\Longleftrightarrow\quad K\text{ is closed and bounded}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Một tập con nhỏ compact được đóng bởi vì không gian Euclidean là Hausdorff. Các hình cầu mở $$B(0,m)$$ cho $$m\in\mathbb N$$ bao gồm $$\mathbb R^n$$, vì vậy một họ con hữu hạn bao gồm $$K$$. Những hình cầu này đã được tổ. Một phần lớn nhất trong một lớp phụ khác rỗng có kết thúc chứa $$K$$ và cho thấy rằng $$K$$ bị chặn. Tập rỗng cũng bị giới hạn.

Giả sử $$K$$ bị đóng và bị giới hạn. Đầu tiên, $$\mathbb R^n$$ đã hoàn thành. Nếu $$(x_k)$$ là một chuỗi Cauchy Euclidean, $$\lvert (x_k)_i-(x_\ell)_i\rvert\le\lVert x_k-x_\ell\rVert_2$$ cho thấy mỗi tọa độ là Cauchy thực. Cho $$x_i$$ là giới hạn thực sự của nó. Đối với $$\varepsilon>0$$, chọn một chỉ số sau đó tất cả các lỗi phối hợp $$n$$ đều nhỏ hơn $$\varepsilon/\sqrt n$$, lấy tối đa của nhiều ngưỡng hữu hạn. Rồi $$\lVert x_k-x\rVert_2<\varepsilon$$. Do đó $$x_k\to x$$ trong $$\mathbb R^n$$. Do đó, một chuỗi Cauchy trong tập đóng $$K$$ hội tụ đến điểm $$K$$, cho phép tính toàn diện trong số liệu giới hạn.

Borderness đặt $$K$$ trong một hộp $$[-M,M]^n$$ cho khoảng $$M>0$$. Đối với $$r>0$$, phân chia mỗi bên của hộp thành nhiều khoảng dài ít hơn $$r/\sqrt n$$. Các hộp phụ hữu hạn kết quả có đường kính Euclidean ít hơn $$r$$. Một hình cầu trong bán kính $$r$$ xung quanh một điểm trong mỗi hộp phụ bao gồm hộp phụ đó, do đó những hình cầu này cung cấp một lớp phủ hữu hạn của $$K$$. Do đó $$K$$ hoàn toàn bị giới hạn.

Tiến lý nhỏ compact métric xác định các tập con hoàn chỉnh, hoàn toàn bị giới hạn với các tập con nhỏ compact. Đưa nó vào $$K$$. Vụ $$K=\varnothing$$ là kết quả của vụ việc. [Không gian métric · Giới hạn và nhỏ compact]({{ '/vi/writing/probability/metric-space/#boundedness-and-compactness' | relative_url }})

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các tính chất top học của không gian Euclidean)</p>

Với tôpô thông thường của nó, $$\mathbb R^n$$ là Hausdorff, địa phương nhỏ compact, kết nối và thứ hai đếm được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các métric Euclidean tạo ra tôpô, do đó kết quả Hausdorff cho không gian métric áp dụng.

Mỗi điểm nằm trong một hộp kín, giới hạn với nội thất khác rỗng rỗng, đó là một lân cận nhỏ compact của Heine – Borel. Với một lân cận mở, chọn một hình cầu Euclidean nhỏ bên trong nó và sau đó lấy một hộp đóng nhỏ hơn xung quanh trung tâm của nó.

Đối với hai điểm $$a,b\in\mathbb R^n$$, ánh xạ $$t\mapsto(1-t)a+tb$$ là liên tục ở $$[0,1]$$ vì khoảng cách giữa các giá trị của nó tại $$s,t$$ là $$\lvert s-t\rvert\lVert b-a\rVert_2$$. Hình ảnh của nó được kết nối bởi ví dụ khoảng và kết quả hình ảnh liên tục. Nếu $$\mathbb R^n$$ bị ngắt kết nối, chọn $$a,b$$ ở các bên đối diện. Việc giao tiếp hai tập mở của việc tách khỏi hình ảnh sẽ tách ra hình ảnh đó, một mâu thuẫn.

Các hộp mở với các điểm cuối hợp lý tạo thành một cơ sở đếm được. Danh sách đếm được vì mỗi hộp được xác định bởi $$2n$$ số hợp lý. Với một điểm trong một tập hợp mở, trước tiên chọn một hộp mở cơ bản chứa điểm và được chứa trong tập hợp. Trong mỗi tọa độ chọn một số hợp lý ở cả hai bên của tọa độ của điểm và bên trong khoảng tương ứng. hộp mới có các điểm cuối hợp lý, chứa điểm và ở trong tập mở ban đầu.

</details>

Các điểm cuối hợp lý cũng có thể được thay thế bằng số hợp lý diadic $$k/2^m$$, với $$k\in\mathbb Z$$ và $$m\in\mathbb N$$. Đối với khoảng khác rỗng $$(a,b)$$, lấy $$m$$ như là $$2^{-m}<b-a$$ và để cho $$k=\lfloor 2^m a\rfloor+1$$. Rồi $$a<k/2^m\le a+2^{-m}<b$$. Do đó, các hợp lý diadic tạo thành một tập con dày đặc đếm được của $$\mathbb R$$.

## Từ tôpô đến không gian đo được

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sigma-đại số Borel)</p>

**Sigma-đại số Borel** của $$(E,\mathcal T)$$ là $$\mathcal B(E)=\sigma(\mathcal T)$$, gia đình nhỏ nhất có chứa các tập hợp mở và đóng trong bổ sung và hợp đếm được. Nó cũng chứa các tập hợp đóng, vì chúng là bổ sung cho các tập hợp mở.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ liên tục là đo được Borel)</p>

Nếu $$f:E\to F$$ là liên tục, thì $$f^{-1}(A)\in\mathcal B(E)$$ cho mỗi $$A\in\mathcal B(F)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để $$\mathcal M=\{A\subseteq F:f^{-1}(A)\in\mathcal B(E)\}$$ Nó chứa $$F$$ vì $$f^{-1}(F)=E$$. Vì hình ảnh ngược đi lại với các bổ sung và hợp đếm được, $$\mathcal M$$ bị đóng trong cả hai hoạt động. Sự liên tục đặt mỗi tập con mở của $$F$$ vào $$\mathcal M$$. Do đó, $$\mathcal M$$ là một đại số sigma chứa tôpô trên $$F$$. Bằng sự tối thiểu của hệ số số số Borel, $$\mathcal B(F)\subseteq\mathcal M$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tập Borel trong không gian tích có cơ sở đếm được)</p>

Nếu cả $$E$$ và $$F$$ đều có tính thứ hai, thì hệ số Borel sigma-đại số của tôpô sản phẩm của họ là hệ số Borel sigma-đại số.

$$
\mathcal B(E\times F)=\mathcal B(E)\otimes\mathcal B(F),
$$

Khi bên phải được tạo ra bởi hình chữ nhật $$A\times B$$ với $$A\in\mathcal B(E)$$ và $$B\in\mathcal B(F)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các dự đoán phối hợp là liên tục, do đó Borel đo được. Mỗi hình chữ nhật Borel là giao cắt $$p_1^{-1}(A)\cap p_2^{-1}(B)$$, vì vậy nó là Borel trong sản phẩm. Đây là $$\mathcal B(E)\otimes\mathcal B(F)\subseteq\mathcal B(E\times F)$$.

Hãy tính toán các cơ sở trong mỗi yếu tố. Các hình chữ nhật được hình thành từ các căn cứ này đếm được và tạo thành cơ sở của sản phẩm. Do đó, mỗi tập con mở của sản phẩm là một hợp của nhiều hình chữ nhật cơ bản nhất đếm được. Mỗi hình chữ nhật như vậy là trong $$\mathcal B(E)\otimes\mathcal B(F)$$, được đóng đối với các hợp đếm được. Do đó, hệ số sản phẩm sigma-đại số chứa mọi tập mở sản phẩm và do đó chứa $$\mathcal B(E\times F)$$.

</details> -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
