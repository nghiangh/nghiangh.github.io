---
title: "Nền tảng – Không gian metric"
slug: metric-space
topics: [probability]
order: 10
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Metric cho ta cách đo khoảng cách giữa hai điểm, dù đó là số thực, vectơ hay hàm số. Từ các tiên đề về khoảng cách, ta sẽ định nghĩa tập mở, sự hội tụ và tính compact. Trong bài này, ta quy ước $$\mathbb N=\{1,2,\ldots\}$$.

## Metric và dạng cầu {#metrics-and-balls}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian metric)</p>

Cho $$E\ne\varnothing$$. Một **metric** là một hàm $$d: E\times E \to \mathbb R$$ thỏa mãn các điều kiện sau với mọi $$x,y,z\in E$$.

1. **Điều kiện khoảng cách bằng không.** $$d(x,y)=0$$ nếu và chỉ nếu $$x=y$$.
2. **Tính đối xứng.** $$d(x,y)=d(y,x)$$.
3. **Bất đẳng thức tam giác (triangle inequality).** $$d(x,z)\le d(x,y)+d(y,z)$$.

Cặp $$(E,d)$$ được gọi là một **không gian metric** (metric space).

</div>

Ba tiên đề trên suy ra rằng khoảng cách luôn không âm. Thật vậy, $$0=d(x,x)\le d(x,y)+d(y,x)=2d(x,y)$$. Chia hai vế cho $$2$$, ta được $$d(x,y)\ge0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dạng cầu mở và dạng cầu đóng)</p>

Với $$x\in E$$ và $$r>0$$, ta gọi các tập sau lần lượt là **dạng cầu mở** (open ball) và **dạng cầu đóng** (closed ball) tâm $$x$$, bán kính $$r$$.

$$
  B_d(x,r)=\{y\in E:d(x,y)<r\},\qquad \bar B_d(x,r)=\{y\in E:d(x,y)\le r\}.
$$

Khi metric đã rõ, ta lược bỏ chỉ số $$_d$$. Tập $$N\subseteq E$$ là một **lân cận** (neighborhood) của $$x$$ nếu tồn tại $$r>0$$ sao cho $$B(x,r)\subseteq N$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bất đẳng thức tam giác ngược)</p>

Với mọi $$x,y,z\in E$$, ta có $$\lvert d(x,z)-d(y,z)\rvert\le d(x,y)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ bất đẳng thức tam giác ta có $$d(x,z)\le d(x,y)+d(y,z)$$, do đó $$d(x,z)-d(y,z)\le d(x,y)$$. Đổi $$x$$ và $$y$$ ta cũng được $$d(y,z)-d(x,z)\le d(y,x)=d(x,y)$$. Từ đây ta có điều phải chứng minh.

</details>

## Tập mở (open set), tập đóng (closed set) và tôpô cảm sinh (induced topology) {#open-sets-closed-sets-and-the-induced-topology}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập mở và tập đóng)</p>

- Tập con $$U\subseteq E$$ là **mở** nếu nó là lân cận của mọi điểm thuộc nó.

- Tập con $$F\subseteq E$$ là **đóng** nếu phần bù $$E\setminus F$$ là tập mở.

</div>

### Các phép toán tập hợp trên tập mở {#set-operations-on-open-sets}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hợp và giao của các tập mở)</p>

Cho $$(E,d)$$ là một không gian metric và $$(\Omega_i)_{i\in I}$$ là một họ tập mở của $$E$$ với tập chỉ số $$I$$ tùy ý. Ký hiệu $$\Omega_1,\ldots,\Omega_N$$ là các tập trong một họ con hữu hạn bất kỳ. Khi đó các khẳng định sau đều đúng.

1. $$\varnothing$$ và $$E$$ là hai tập mở.
2. Hợp hữu hạn $$\displaystyle\bigcup_{i=1}^{N}\Omega_i$$ là một tập mở.
3. Hợp tùy ý $$\displaystyle\bigcup_{i\in I}\Omega_i$$ là một tập mở.
4. Giao hữu hạn $$\displaystyle\bigcap_{i=1}^{N}\Omega_i$$ là một tập mở.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mọi $$x\in E$$, ta có $$B(x,1)\subseteq E$$, nên $$E$$ mở.

Tập rỗng cũng mở vì điều kiện trong định nghĩa được thỏa mãn một cách hiển nhiên khi tập không có phần tử nào.

Đặt $$U=\bigcup_{i\in I}\Omega_i$$ và lấy $$x\in U$$. Khi đó có một chỉ số $$j\in I$$ sao cho $$x\in\Omega_j$$. Vì $$\Omega_j$$ mở, ta chọn được $$r>0$$ sao cho $$B(x,r)\subseteq\Omega_j$$. Suy ra $$B(x,r)\subseteq U$$, nên hợp này là tập mở. Lập luận áp dụng cho cả họ hữu hạn lẫn họ vô hạn. Khi $$I=\varnothing$$, hợp bằng $$\varnothing$$.

Lấy $$x\in\bigcap_{i=1}^{N}\Omega_i$$ với $$N\ge1$$. Với mỗi $$i$$, chọn $$r_i>0$$ sao cho $$B(x,r_i)\subseteq\Omega_i$$. Vì họ đang xét là hữu hạn nên $$r=\min_{1\le i\le N}r_i$$ vẫn dương. Nếu $$y\in B(x,r)$$, thì $$d(x,y)<r\le r_i$$ với mọi chỉ số, suy ra $$y\in\Omega_i$$ với mọi chỉ số. Vậy $$B(x,r)\subseteq\bigcap_{i=1}^{N}\Omega_i$$. Giao của họ rỗng được quy ước là $$E$$.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về giao đếm được của các tập mở</summary>

Trên $$\mathbb R$$ với khoảng cách thông thường, đặt $$\Omega_n=(-1/n,1/n)$$. Để chứng minh $$\Omega_n$$ mở, lấy $$x\in\Omega_n$$ và đặt $$r=1/n-\lvert x\rvert>0$$. Nếu $$\lvert y-x\rvert<r$$ thì theo bất đẳng thức tam giác, $$\lvert y\rvert\le\lvert x\rvert+\lvert y-x\rvert<1/n$$. Vậy $$B(x,r)\subseteq\Omega_n$$.

Mỗi $$\Omega_n$$ đều chứa $$0$$. Với bất kỳ $$x\ne0$$, ta chọn $$n>1/\lvert x\rvert$$. Khi đó $$1/n<\lvert x\rvert$$, nên $$x\notin\Omega_n$$. Do đó $$\bigcap_{n=1}^\infty\Omega_n=\{0\}$$. Mọi dạng cầu $$B(0,r)$$ đều chứa $$r/2\ne0$$, nên giao này không mở. Trong ví dụ này, các bán kính $$1/n$$ tại $$0$$ có cận dưới đúng bằng 0, nên ta không thể chọn một bán kính dương dùng chung như trong trường hợp giao hữu hạn.

</details>

### Các phép toán tập hợp trên tập đóng {#set-operations-on-closed-sets}

Phần bù của một tập đóng là tập mở. Định luật De Morgan cho biết phép lấy phần bù biến hợp thành giao và giao thành hợp. Nhờ đó, ta có thể suy ra các quy tắc cho tập đóng từ các quy tắc cho tập mở.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hợp và giao của các tập đóng)</p>

Cho $$(E,d)$$ là một không gian metric và $$(\Theta_i)_{i\in I}$$ là một họ tập đóng của $$E$$ với tập chỉ số $$I$$ tùy ý. Ký hiệu $$\Theta_1,\ldots,\Theta_N$$ là các tập trong một họ con hữu hạn bất kỳ. Khi đó các khẳng định sau đều đúng.

1. $$\varnothing$$ và $$E$$ đều đóng.
2. Hợp hữu hạn $$\displaystyle\bigcup_{i=1}^{N}\Theta_i$$ là một tập đóng.
3. Giao hữu hạn $$\displaystyle\bigcap_{i=1}^{N}\Theta_i$$ là một tập đóng.
4. Giao tùy ý $$\displaystyle\bigcap_{i\in I}\Theta_i$$ là một tập đóng, kể cả khi $$I$$ vô hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hai tập $$\varnothing$$ và $$E$$ là phần bù của nhau và đều mở theo định lý trước. Vì vậy, cả hai đều đóng.

Vì $$\Theta_1,\ldots,\Theta_N$$ đóng nên mỗi phần bù $$E\setminus\Theta_i$$ đều mở. Theo định luật De Morgan, ta có

$$
E\setminus\bigcup_{i=1}^{N}\Theta_i=\bigcap_{i=1}^{N}(E\setminus\Theta_i).
$$

Vế phải là giao hữu hạn của các tập mở nên cũng mở. Do đó $$\bigcup_{i=1}^{N}\Theta_i$$ đóng.

Với cả họ $$(\Theta_i)_{i\in I}$$, định luật De Morgan cho ta

$$
E\setminus\bigcap_{i\in I}\Theta_i=\bigcup_{i\in I}(E\setminus\Theta_i).
$$

Vế phải là hợp của các tập mở nên cũng mở. Do đó $$\bigcap_{i\in I}\Theta_i$$ đóng. Áp dụng kết quả này cho họ con $$(\Theta_i)_{i=1}^{N}$$, ta thấy $$\bigcap_{i=1}^{N}\Theta_i$$ cũng đóng. Khi $$I=\varnothing$$, giao bằng $$E$$.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về hợp đếm được của các tập đóng</summary>

Trên $$\mathbb R$$, đặt $$\Theta_n=\{1/n\}$$. Với mỗi $$x\ne 1/n$$, bán kính $$r=\lvert x-1/n\rvert$$ dương và dạng cầu $$B(x,r)$$ không chứa $$1/n$$. Vậy $$\mathbb R\setminus\Theta_n$$ mở, nên mỗi $$\Theta_n$$ đều đóng.

Phần bù của $$\bigcup_{n=1}^\infty\Theta_n$$ chứa $$0$$. Với mỗi $$r>0$$, chọn $$n>1/r$$. Ta có $$1/n\in B(0,r)\cap\Theta_n$$, nên không có dạng cầu mở nào tâm $$0$$ nằm trọn trong phần bù. Vì phần bù không mở nên hợp đã cho không đóng.

</details>

### Không gian tôpô {#topological-spaces}

Hai định lý trên cho thấy hợp tùy ý và giao hữu hạn của các tập mở vẫn mở. Trong khi đó, giao tùy ý và hợp hữu hạn của các tập đóng vẫn đóng. Do đó chúng ta có thể xác định tính chất đóng hoặc mở của tập hợp thông qua tính ổn định của các phép toán trên tập hợp vừa đề cập trên mà không cần phải định nghĩa một metric.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian tôpô)</p>

Một **tôpô** trên $$E$$ là một họ $$\mathcal T\subseteq\mathcal P(E)$$ thỏa mãn ba điều kiện sau, trong đó $$\mathcal P(E)$$ là tập tất cả các tập con của $$E$$.

1. $$\varnothing\in\mathcal T$$ và $$E\in\mathcal T$$.
2. Nếu $$\Omega_i\in\mathcal T$$ với mọi $$i\in I$$ thì $$\displaystyle\bigcup_{i\in I}\Omega_i\in\mathcal T$$, với tập chỉ số $$I$$ tùy ý.
3. Nếu $$\Omega_1,\ldots,\Omega_N\in\mathcal T$$ thì $$\displaystyle\bigcap_{i=1}^{N}\Omega_i\in\mathcal T$$ với mọi $$N\ge1$$.

Cặp $$(E,\mathcal T)$$ là một **không gian tôpô** (topological space), trong đó $$\mathcal T$$ là họ các tập mở. Tập $$U\subseteq E$$ mở khi $$U\in\mathcal T$$, còn tập $$F\subseteq E$$ đóng khi $$E\setminus F\in\mathcal T$$.

</div>

### Tôpô cảm sinh bởi metric (topology induced by a metric) {#the-topology-induced-by-a-metric}

Metric cho ta một cách xác định các tập mở. Một tập là mở nếu quanh mỗi điểm của nó có một dạng cầu mở nằm trọn trong tập đó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tôpô cảm sinh bởi metric)</p>

Cho không gian metric $$(E,d)$$. Đặt

$$
\mathcal T_d=\bigl\{U\subseteq E\mid
  \forall x\in U,\ \exists r>0\ \text{ sao cho } B_d(x,r)\subseteq U\bigr\}.
$$

Theo các tính chất của tập mở, $$\mathcal T_d$$ chứa $$\varnothing$$ và $$E$$, đồng thời chứa mọi hợp tùy ý và mọi giao hữu hạn của các phần tử của nó. Vì vậy, $$(E,\mathcal T_d)$$ là một không gian tôpô và $$\mathcal T_d$$ được gọi là **tôpô cảm sinh bởi** $$d$$.

</div>

Ta có thể dùng dạng cầu mở để mô tả các tập mở của $$\mathcal T_d$$ và của các không gian con của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dạng cầu, lân cận và không gian con)</p>

Mỗi dạng cầu mở là một tập mở và mỗi dạng cầu đóng là một tập đóng. Các dạng cầu mở tạo thành một **cơ sở** của $$\mathcal T_d$$, nghĩa là mọi tập mở đều là hợp của các dạng cầu mở. Với tập con khác rỗng $$A\subseteq E$$, metric $$d_A=d\restriction_{A\times A}$$ cảm sinh tôpô con (subspace topology) $$\{A\cap U:U\in\mathcal T_d\}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy $$y\in B(x,r)$$ và đặt $$s=r-d(x,y)>0$$. Với $$z\in B(y,s)$$, bất đẳng thức tam giác cho $$d(x,z)\le d(x,y)+d(y,z)<d(x,y)+s=r$$. Suy ra $$B(y,s)\subseteq B(x,r)$$.

Lấy $$y\notin \bar B(x,r)$$ và đặt $$s=d(x,y)-r>0$$. Với $$z\in B(y,s)$$, bất đẳng thức tam giác ngược cho $$d(x,z)\ge d(x,y)-d(y,z)>d(x,y)-s=r$$. Vậy $$B(y,s)$$ nằm trong phần bù của $$\bar B(x,r)$$, nên phần bù này mở.

Nếu $$U$$ mở, mỗi $$x\in U$$ là tâm của một dạng cầu mở nằm trọn trong $$U$$. Những dạng cầu này hợp lại thành $$U$$. Ngược lại, mọi hợp của các dạng cầu mở đều mở. Từ đó, $$N$$ là lân cận của $$x$$ nếu và chỉ nếu có một tập mở $$U$$ sao cho $$x\in U\subseteq N$$. Theo một chiều, ta chọn $$U$$ là dạng cầu mở trong định nghĩa lân cận. Theo chiều ngược lại, ta lấy một dạng cầu mở tâm $$x$$ nằm trong $$U$$.

Khi thu hẹp $$d$$ vào $$A$$, ta vẫn có một metric. Với tâm $$x\in A$$ và bán kính $$r$$, dạng cầu mở trong $$A$$ là $$A\cap B_d(x,r)$$. Nếu $$U$$ mở trong $$E$$, thì tại mỗi $$x\in A\cap U$$, một dạng cầu trong $$E$$ nằm trọn trong $$U$$ cho ta một dạng cầu trong $$A$$ nằm trọn trong $$A\cap U$$. Ngược lại, nếu $$V$$ mở trong $$A$$, với mỗi $$x\in V$$ chọn $$r_x>0$$ sao cho $$A\cap B_d(x,r_x)\subseteq V$$. Tập $$U=\bigcup_{x\in V}B_d(x,r_x)$$ mở trong $$E$$. Mỗi điểm của $$V$$ thuộc $$A\cap U$$, và mỗi điểm của $$A\cap U$$ thuộc một trong các dạng cầu trong $$A$$ đã chọn nên thuộc $$V$$. Vậy $$V=A\cap U$$.

</details>

### Bao đóng và tính chất Hausdorff {#closure-and-hausdorff-separation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bao đóng)</p>

Cho $$(E,\mathcal T)$$ là một không gian tôpô và $$A\subseteq E$$. **Bao đóng** (closure) $$\overline A$$ là giao của tất cả các tập đóng trong $$E$$ chứa $$A$$.

$$
\overline A
=\bigcap_{\substack{A\subseteq F\subseteq E\\ E\setminus F\in\mathcal T}} F.
$$

</div>

Họ các tập lấy giao có chứa $$E$$ vì $$E\setminus E=\varnothing\in\mathcal T$$. Mỗi tập trong họ đều chứa $$A$$, nên $$A\subseteq\overline A$$. Giao của các tập đóng là tập đóng và nằm trong mọi tập đóng chứa $$A$$. Do đó, $$\overline A$$ là tập đóng nhỏ nhất chứa $$A$$ theo quan hệ bao hàm.

Một không gian tôpô là **Hausdorff** nếu hai điểm phân biệt bất kỳ có hai lân cận mở rời nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bao đóng và tính chất Hausdorff bằng dạng cầu)</p>

Điểm $$x$$ thuộc $$\overline A$$ nếu và chỉ nếu mọi dạng cầu $$B(x,r)$$ với $$r>0$$ đều giao với $$A$$. Mọi không gian metric đều là Hausdorff.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x\notin\overline A$$, tập mở $$E\setminus\overline A$$ chứa $$x$$ và rời $$A$$. Vì vậy, một dạng cầu mở đủ nhỏ tâm $$x$$ cũng rời $$A$$. Ngược lại, nếu $$B(x,r)\cap A=\varnothing$$ thì tập đóng $$E\setminus B(x,r)$$ chứa $$A$$ và không chứa $$x$$. Do $$\overline A$$ nằm trong tập đóng đó nên $$x\notin\overline A$$.

Với hai điểm phân biệt $$x,y$$, đặt $$r=d(x,y)/2>0$$. Nếu có điểm $$z$$ thuộc cả $$B(x,r)$$ lẫn $$B(y,r)$$ thì $$d(x,y)\le d(x,z)+d(z,y)<2r=d(x,y)$$, mâu thuẫn. Vậy hai dạng cầu mở này rời nhau.

</details>

Dạng cầu đóng có thể chứa thực sự bao đóng của dạng cầu mở cùng tâm và bán kính. Ví dụ, trên $$E=\{0,1\}$$ với khoảng cách thông thường, ta có $$B(0,1)=\{0\}$$ và $$\bar B(0,1)=E$$. Vì $$B(1,1)=\{1\}$$ mở nên $$\{0\}$$ là tập đóng và bằng bao đóng của chính nó.

## So sánh các metric và tính metric hóa (metrizability) {#comparing-metrics-and-metrizability}

Một tôpô trên $$E$$ gọi là **metric hóa được** (metrizable) nếu nó có dạng $$\mathcal T_d$$ với một metric $$d$$ trên $$E$$. Chẳng hạn, tôpô $$\{\varnothing,E\}$$ trên một tập có ít nhất hai phần tử không thỏa mãn điều kiện Hausdorff, vì lân cận mở duy nhất của mỗi điểm là $$E$$. Vì vậy, tôpô này không thể do một metric cảm sinh. Hai metric trên cùng một tập **tương đương về tôpô** (topologically equivalent) nếu chúng cảm sinh cùng một họ tập mở. Đây là một quan hệ tương đương vì tính bằng nhau của các tôpô có tính phản xạ, đối xứng và bắc cầu.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (So sánh hai tôpô sinh bởi metric)</p>

Với hai metric $$d,e$$ trên $$E$$, tôpô $$\mathcal T_e$$ **mịn hơn** $$\mathcal T_d$$, tức là $$\mathcal T_d\subseteq\mathcal T_e$$, nếu và chỉ nếu với mỗi $$x\in E$$ và mỗi $$r>0$$, tồn tại $$s>0$$ sao cho $$B_e(x,s)\subseteq B_d(x,r)$$. Hai metric tương đương về tôpô khi điều kiện về dạng cầu này đúng theo cả hai chiều.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal T_d\subseteq\mathcal T_e$$. Mỗi dạng cầu $$B_d(x,r)$$ mở theo metric $$d$$ nên cũng mở theo metric $$e$$. Áp dụng định nghĩa tập mở theo $$e$$ tại tâm dạng cầu, ta tìm được một dạng cầu $$B_e(x,s)$$ nằm trong đó.

Ngược lại, giả sử điều kiện về dạng cầu được thỏa mãn và lấy $$U\in\mathcal T_d$$. Với mỗi $$x\in U$$, chọn $$r>0$$ sao cho $$B_d(x,r)\subseteq U$$, rồi chọn $$s>0$$ sao cho $$B_e(x,s)\subseteq B_d(x,r)$$. Vậy quanh mỗi $$x\in U$$ có một dạng cầu mở theo metric $$e$$ nằm trọn trong $$U$$, nên $$U\in\mathcal T_e$$.

Cụ thể, nếu các hằng số $$a,b>0$$ thỏa mãn $$a d(x,y)\le e(x,y)\le b d(x,y)$$ với mọi $$x,y$$, thì $$B_e(x,ar)\subseteq B_d(x,r)$$ và $$B_d(x,r/b)\subseteq B_e(x,r)$$. Bao hàm thứ nhất theo cận dưới với hệ số dương $$a$$, còn bao hàm thứ hai theo cận trên với hệ số $$b$$. Vậy hai metric cảm sinh cùng một tôpô.

</details>

<!-- ### Điều kiện đủ để một tôpô metric hóa được

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý metric hóa Urysohn)</p>

Một không gian Hausdorff metric hóa được nếu nó **chính quy** và có **cơ sở đếm được**. Tính chính quy ở đây nghĩa là mỗi điểm và mỗi tập đóng không chứa điểm đó có hai lân cận mở rời nhau.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong chứng minh này, ta lấy bao đóng theo tôpô ban đầu. Với một tập mở $$O$$ và $$x\in O$$, tính chính quy cho ta hai tập mở rời nhau, $$W$$ chứa $$x$$ và $$V$$ chứa $$E\setminus O$$. Tập đóng $$E\setminus V$$ chứa $$W$$, nên $$\overline W\subseteq E\setminus V\subseteq O$$. Kết luận tương tự đúng cho một phần tử cơ sở nằm trong $$W$$ và chứa $$x$$.

Cho $$F,G$$ là hai tập đóng rời nhau. Áp dụng cách thu nhỏ lân cận ở trên tại mỗi điểm của $$F$$, ta tìm được một họ đếm được các phần tử cơ sở $$U_n$$ phủ $$F$$ và thỏa mãn $$\overline{U_n}\cap G=\varnothing$$. Tương tự, chọn các phần tử cơ sở $$V_n$$ phủ $$G$$ và thỏa mãn $$\overline{V_n}\cap F=\varnothing$$. Nếu một họ hữu hạn, ta có thể bổ sung các tập rỗng để đánh chỉ số bằng số tự nhiên. Đặt

$$
U=\bigcup_{n\ge1}\left(U_n\setminus\bigcup_{k=1}^{n}\overline{V_k}\right),\qquad
V=\bigcup_{m\ge1}\left(V_m\setminus\bigcup_{k=1}^{m}\overline{U_k}\right).
$$

Mỗi tập lấy hợp trong công thức trên đều mở vì ta bỏ khỏi một tập mở một hợp hữu hạn các tập đóng. Hai hợp lần lượt chứa $$F$$ và $$G$$ vì những bao đóng bị loại không giao với tập cần phủ. Giả sử một điểm thuộc cả tập thứ $$n$$ trong hợp $$U$$ và tập thứ $$m$$ trong hợp $$V$$. Nếu $$m\le n$$ thì theo công thức thứ nhất, điểm đó không thể thuộc $$V_m$$. Nếu $$n\le m$$ thì theo công thức thứ hai, điểm đó không thể thuộc $$U_n$$. Vậy $$U$$ và $$V$$ rời nhau, chứng tỏ không gian là **chuẩn tắc**. Đặc biệt, nếu tập đóng $$K$$ nằm trong tập mở $$O$$, ta có thể tách $$K$$ và $$E\setminus O$$ bằng hai tập mở rời nhau. Với tập mở $$W$$ chứa $$K$$ thu được theo cách này, lập luận lấy phần bù cho $$K\subseteq W\subseteq\overline W\subseteq O$$.

Với hai tập đóng rời nhau $$F,G$$, đặt $$W_1=E\setminus G$$ và chọn tập mở $$W_0$$ sao cho $$F\subseteq W_0\subseteq\overline{W_0}\subseteq W_1$$. Ở bước $$j$$, chèn một tập mở ứng với mỗi trung điểm $$q=(a+b)/2$$ giữa hai chỉ số liên tiếp của bước trước. Áp dụng tính chất thu nhỏ lân cận cho $$\overline{W_a}\subseteq W_b$$, ta được $$\overline{W_a}\subseteq W_q\subseteq\overline{W_q}\subseteq W_b$$. Sau tất cả các bước, $$\overline{W_a}\subseteq W_b$$ với mọi cặp chỉ số nhị phân $$a<b$$ trong $$[0,1]$$.

Gọi $$D$$ là tập các chỉ số nhị phân vừa dùng và đặt $$f(x)=\inf\bigl(\{q\in D:x\in W_q\}\cup\{1\}\bigr)$$. Với các điểm thuộc $$F$$, chỉ số $$0$$ có mặt trong tập lấy cận dưới đúng, nên $$f=0$$. Với các điểm thuộc $$G$$, không có chỉ số nào như vậy, nên $$f=1$$. Với $$0<t\le1$$, theo định nghĩa cận dưới đúng, ta có $$\{f<t\}=\bigcup_{q<t}W_q$$. Còn với $$0\le t<1$$, ta có

$$
\{f>t\}=\bigcup_{\substack{q\in D\\t<q<1}}(E\setminus\overline{W_q}).
$$

Nếu $$f(x)>t$$, chọn hai chỉ số nhị phân $$t<q<b<f(x)$$. Khi đó $$x\notin W_b$$, nên $$x\notin\overline{W_q}$$. Ngược lại, nếu $$x\notin\overline{W_q}$$ thì điểm đang xét không thuộc bất kỳ $$W_a$$ nào với $$a\le q$$, suy ra $$f(x)\ge q>t$$. Với các giá trị ngưỡng còn lại, hai loại tập ở trên hoặc rỗng hoặc bằng $$E$$. Vì chúng đều mở, ảnh ngược của mỗi khoảng mở trong đường thẳng thực là tập mở, nên $$f$$ liên tục.

Ký hiệu cơ sở đếm được là $$\{O_i\}$$. Với mỗi cặp thỏa mãn $$\overline{O_i}\subseteq O_j$$, dùng cách xây dựng hàm tách ở trên để tìm một hàm liên tục bằng $$1$$ trên $$\overline{O_i}$$, bằng $$0$$ trên $$E\setminus O_j$$ và nhận giá trị trong $$[0,1]$$. Đánh số các hàm thành $$(f_k)_{k\ge1}$$, bổ sung hàm không nếu cần. Đặt

$$
d(x,y)=\sum_{k=1}^{\infty}2^{-k}\lvert f_k(x)-f_k(y)\rvert.
$$

Tổng trên hữu hạn vì bị chặn bởi $$\sum_{k\ge1}2^{-k}=1$$. Nó đối xứng và không âm. Cộng các bất đẳng thức tam giác trên đường thẳng thực cho ta bất đẳng thức tam giác của $$d$$. Với hai điểm phân biệt $$x,y$$, dùng tính Hausdorff để chọn một phần tử cơ sở $$O_j$$ chứa $$x$$ và không chứa $$y$$. Sau đó chọn phần tử cơ sở $$O_i$$ quanh $$x$$ sao cho $$\overline{O_i}\subseteq O_j$$. Hàm tương ứng nhận giá trị $$1$$ tại $$x$$ và $$0$$ tại $$y$$, nên $$d(x,y)>0$$. Khi $$x=y$$, mọi số hạng đều bằng 0.

Cố định $$x$$ và bán kính $$r>0$$. Chọn $$N$$ sao cho $$\sum_{k>N}2^{-k}<r/2$$. Trong tôpô ban đầu, quanh $$x$$, các điểm thỏa mãn $$\lvert f_k(y)-f_k(x)\rvert<r/2$$ với mọi chỉ số $$k\le N$$ tạo thành một lân cận mở nằm trong $$B_d(x,r)$$. Thật vậy, tổng riêng đến chỉ số đã chọn không vượt quá $$r/2$$ và phần đuôi nhỏ hơn $$r/2$$. Áp dụng điều này tại mỗi điểm của một tập mở theo $$d$$, ta thấy tập đó mở trong tôpô ban đầu. Ngược lại, nếu $$O$$ mở trong tôpô ban đầu và $$x\in O$$, chọn các phần tử cơ sở sao cho $$x\in O_i\subseteq\overline{O_i}\subseteq O_j\subseteq O$$. Với hàm tương ứng $$f_k$$, mọi điểm $$y\notin O_j$$ đều thỏa mãn $$d(x,y)\ge2^{-k}$$. Vậy $$B_d(x,2^{-k})\subseteq O_j\subseteq O$$, nên tập mở ban đầu cũng mở theo $$d$$.

</details> -->

## Hội tụ và tính đầy đủ {#convergence-and-completeness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự hội tụ của dãy)</p>

Cho $$(x_n)$$ là một dãy trong không gian metric $$(E,d)$$ và lấy $$x\in E$$. Dãy **hội tụ** về $$x$$ nếu với mỗi lân cận của $$x$$, mọi số hạng từ một chỉ số nào đó trở đi đều nằm trong lân cận ấy. Nói theo khoảng cách, với mỗi $$\varepsilon>0$$, ta có thể chọn $$N$$ sao cho mọi số hạng từ chỉ số này trở đi đều cách $$x$$ một khoảng nhỏ hơn $$\varepsilon$$.

$$
x_n\to x
\quad\Longleftrightarrow\quad
\forall\varepsilon>0,\ \exists N\in\mathbb N,\ \forall n\in\mathbb N,\quad
n\ge N\ \Longrightarrow\ d(x_n,x)<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các tính chất của sự hội tụ)</p>

1. Với dãy $$(x_n)$$ trong $$(E,d)$$ và điểm $$x\in E$$, điều kiện hội tụ theo lân cận, điều kiện theo khoảng cách ở trên với $$\varepsilon$$ và điều kiện $$d(x_n,x)\to0$$ là tương đương.
2. Giới hạn của một dãy hội tụ trong không gian metric là duy nhất. Nếu $$x_n\to x$$ và $$x_n\to y$$ thì $$x=y$$.
3. Nếu $$d$$ và $$e$$ là hai metric tương đương về tôpô trên $$E$$, thì $$x_n\to x$$ theo $$d$$ nếu và chỉ nếu $$x_n\to x$$ theo $$e$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$x_n\to x$$ theo nghĩa lân cận, áp dụng định nghĩa cho $$B(x,\varepsilon)$$, ta được $$d(x_n,x)<\varepsilon$$ với mọi $$n$$ đủ lớn. Ngược lại, giả sử điều kiện theo khoảng cách được thỏa mãn và $$U$$ là một lân cận của $$x$$. Chọn $$\varepsilon>0$$ sao cho $$B(x,\varepsilon)\subseteq U$$. Theo giả thiết, $$x_n\in B(x,\varepsilon)\subseteq U$$ với mọi $$n$$ đủ lớn. Vì $$d(x_n,x)\ge0$$, điều kiện theo khoảng cách cũng chính là điều kiện dãy số thực $$d(x_n,x)\to0$$.

Giả sử $$x_n\to x$$ và $$x_n\to y$$ với $$x\ne y$$. Đặt $$\varepsilon=d(x,y)/2>0$$. Chọn $$N_1,N_2$$ sao cho $$d(x_n,x)<\varepsilon$$ khi $$n\ge N_1$$ và $$d(x_n,y)<\varepsilon$$ khi $$n\ge N_2$$. Với $$n\ge\max(N_1,N_2)$$, bất đẳng thức tam giác cho $$d(x,y)\le d(x,x_n)+d(x_n,y)<2\varepsilon=d(x,y)$$, mâu thuẫn. Vậy giới hạn là duy nhất.

Hai metric tương đương về tôpô có cùng các tập mở, nên cũng có cùng các lân cận. Vì sự hội tụ được xác định qua lân cận, một dãy hội tụ theo metric này cũng hội tụ theo metric kia về cùng một giới hạn.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dãy Cauchy)</p>

Dãy $$(x_n)$$ trong $$(E,d)$$ là **dãy Cauchy** (Cauchy sequence) nếu với mỗi $$\varepsilon>0$$, ta tìm được một chỉ số $$N$$ sao cho khoảng cách giữa hai số hạng bất kỳ có chỉ số từ đó trở đi đều nhỏ hơn $$\varepsilon$$. Cùng một chỉ số $$N$$ phải dùng được cho mọi cặp số hạng ở phần đuôi của dãy.

$$
\forall\varepsilon>0,\ \exists N\in\mathbb N,\ \forall m,n\in\mathbb N,\quad
(m\ge N\ \text{và}\ n\ge N)\ \Longrightarrow\ d(x_m,x_n)<\varepsilon.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất của dãy Cauchy)</p>

1. Mọi dãy hội tụ đều (uniform convergence) là dãy Cauchy.
2. Nếu một dãy Cauchy có dãy con hội tụ thì cả dãy hội tụ về cùng giới hạn đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$x_n\to x$$ và lấy $$\varepsilon>0$$. Chọn $$N$$ sao cho $$d(x_n,x)<\varepsilon/2$$ với mọi $$n\ge N$$. Khi $$m,n\ge N$$, bất đẳng thức tam giác và tính đối xứng cho $$d(x_m,x_n)\le d(x_m,x)+d(x,x_n)<\varepsilon$$.

Giả sử $$x_{n_k}\to x$$. Với $$\varepsilon>0$$, áp dụng điều kiện Cauchy với ngưỡng $$\varepsilon/2$$ để chọn $$N$$. Vì $$n_k$$ tăng nghiêm ngặt, ta có thể chọn $$k$$ đủ lớn để đồng thời có $$n_k\ge N$$ và $$d(x_{n_k},x)<\varepsilon/2$$. Với mỗi $$n\ge N$$, ta có $$d(x_n,x)\le d(x_n,x_{n_k})+d(x_{n_k},x)<\varepsilon$$.

</details>

Khi nào điều kiện Cauchy đủ để bảo đảm dãy hội tụ về một điểm trong không gian đang xét?

Xét dãy $$x_n=1/(n+1)$$ trong $$(0,1)$$ và $$[0,1]$$, cùng với khoảng cách thông thường. Với $$\varepsilon>0$$, chọn số nguyên $$N>1/\varepsilon$$. Khi $$m,n\ge N$$, cả $$x_m$$ lẫn $$x_n$$ đều thuộc $$(0,\varepsilon)$$, nên $$\lvert x_m-x_n\rvert<\varepsilon$$. Vậy dãy là dãy Cauchy trong cả hai không gian. Trên trục số thực, dãy tiến về $$0$$ vì $$\lvert x_n-0\rvert=1/(n+1)\to0$$. Điểm $$0$$ thuộc $$[0,1]$$, nên dãy hội tụ trong đoạn này. Nếu dãy có giới hạn trong $$(0,1)$$ thì điểm đó cũng là giới hạn trên (limit superior) trục số thực, do hai khoảng cách trùng nhau. Theo tính duy nhất của giới hạn, điểm đó phải là $$0$$, vốn nằm ngoài $$(0,1)$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-completeness.png' | relative_url }}" alt="Hai trục số biểu diễn cùng một dãy tiến về 0. Chấm rỗng cho biết khoảng mở không chứa 0. Chấm đặc cho biết đoạn đóng chứa 0." width="1584" height="720">
  <figcaption>Các chấm xanh biểu diễn các số hạng của dãy Cauchy. Chấm rỗng và chấm đặc cho biết điểm giới hạn (limit point) có thuộc không gian đang xét hay không.</figcaption>
</figure>

Tính chất mọi dãy Cauchy đều có giới hạn ngay trong không gian đang xét được gọi là **tính đầy đủ** (completeness).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian đầy đủ)</p>

Không gian metric $$(E,d)$$ là **đầy đủ** nếu mọi dãy Cauchy $$(x_n)$$ trong $$E$$ đều hội tụ về một điểm $$x\in E$$.

</div>

Dãy trong hình cho thấy khoảng $$(0,1)$$ không đầy đủ. Để thấy đoạn $$[0,1]$$ đầy đủ, xét một dãy Cauchy bất kỳ trong $$[0,1]$$. Dãy này cũng là dãy Cauchy trong $$\mathbb R$$ vì khoảng cách không đổi. Vì $$\mathbb R$$ đầy đủ nên dãy có giới hạn thực, và vì $$[0,1]$$ đóng nên giới hạn vẫn thuộc đoạn này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng bao đóng bằng dãy)</p>

Cho $$(E,d)$$ là một không gian metric, $$A\subseteq E$$ và $$x\in E$$. Điểm $$x$$ thuộc bao đóng của $$A$$ nếu và chỉ nếu có một dãy trong $$A$$ hội tụ về $$x$$.

$$
x\in\overline A
\quad\Longleftrightarrow\quad
\exists (x_n)\in A^{\mathbb N}\ \text{ sao cho }x_n\to x.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$x\in\overline A$$. Theo đặc trưng bao đóng bằng dạng cầu, ta có $$B(x,1/n)\cap A\ne\varnothing$$ với mọi $$n\ge1$$. Chọn $$x_n$$ trong giao đó. Với $$\varepsilon>0$$, chọn $$N>1/\varepsilon$$. Khi $$n\ge N$$, ta có $$d(x_n,x)<1/n\le1/N<\varepsilon$$. Vậy $$x_n\to x$$.

Giả sử dãy $$(x_n)$$ trong $$A$$ hội tụ về $$x$$. Với mỗi $$r>0$$, tồn tại một chỉ số $$N$$ sao cho $$d(x_n,x)<r$$ với mọi $$n\ge N$$. Đặc biệt, $$x_N\in B(x,r)\cap A$$. Vậy mọi dạng cầu mở tâm $$x$$ đều giao với $$A$$, nên theo đặc trưng bao đóng bằng dạng cầu, $$x\in\overline A$$.

</details>

Do đó, $$A$$ đóng nếu và chỉ nếu nó chứa giới hạn trong $$E$$ của mọi dãy hội tụ có các số hạng thuộc $$A$$. Thật vậy, theo định lý, các giới hạn ấy tạo thành $$\overline A$$, và $$A$$ đóng khi và chỉ khi $$\overline A=A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Không gian con đầy đủ và tập đóng)</p>

Cho $$(E,d)$$ là một không gian metric và $$A\subseteq E$$ là một tập con khác rỗng. Gọi $$d_A=d\restriction_{A\times A}$$ là metric $$d$$ thu hẹp vào $$A$$ và xét bao đóng $$\overline A$$ trong $$E$$.

1. Một không gian con đầy đủ là tập đóng trong không gian chứa nó.

   $$
   (A,d_A)\text{ đầy đủ}\ \Longrightarrow\ \overline A=A.
   $$

2. Trong một không gian đầy đủ (complete space), một không gian con đầy đủ nếu và chỉ nếu nó là tập đóng.

   $$
   (E,d)\text{ đầy đủ}
   \ \Longrightarrow\
   \bigl((A,d_A)\text{ đầy đủ}\ \Longleftrightarrow\ \overline A=A\bigr).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$(A,d_A)$$ đầy đủ. Lấy một dãy $$(x_n)$$ trong $$A$$ hội tụ trong $$E$$ về $$x$$. Dãy $$(x_n)$$ là dãy Cauchy trong $$E$$ vì nó hội tụ. Với mọi cặp chỉ số $$m,n$$, ta có $$d_A(x_m,x_n)=d(x_m,x_n)$$, nên đây cũng là dãy Cauchy trong $$A$$. Tính đầy đủ cho ta giới hạn $$a\in A$$. Vì $$d(x_n,a)=d_A(x_n,a)$$, dãy cũng hội tụ về $$a$$ trong $$E$$. Theo tính duy nhất của giới hạn trong $$E$$, ta được $$x=a\in A$$. Vậy $$A$$ chứa giới hạn trong $$E$$ của mọi dãy hội tụ có các số hạng thuộc nó. Theo đặc trưng của tập đóng bằng dãy, $$A$$ đóng trong $$E$$, tức là $$\overline A=A$$.

Giả sử $$(E,d)$$ đầy đủ. Chiều từ đầy đủ đến đóng đã được chứng minh ở trên. Ngược lại, giả sử $$\overline A=A$$ và lấy một dãy Cauchy $$(x_n)$$ trong $$A$$. Vì $$d$$ và $$d_A$$ trùng nhau trên $$A\times A$$, dãy này cũng là dãy Cauchy trong $$E$$, nên có giới hạn $$x\in E$$. Do $$A$$ đóng trong $$E$$ và chứa mọi số hạng của dãy, ta có $$x\in A$$. Khi đó $$d_A(x_n,x)=d(x_n,x)\to0$$, nên $$(x_n)$$ hội tụ trong $$A$$. Vậy $$(A,d_A)$$ đầy đủ.

</details>

## Hàm liên tục (continuous function) {#continuous-function}

Cho $$(E,d)$$ và $$(F,e)$$ là hai không gian metric. Ánh xạ $$f:E\to F$$ **liên tục tại** $$x$$ nếu ảnh ngược của mỗi lân cận của $$f(x)$$ là một lân cận của $$x$$. Ánh xạ **liên tục** nếu nó liên tục tại mọi điểm của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các đặc trưng của tính liên tục)</p>

Tính liên tục tại $$x$$ tương đương với từng điều kiện sau.

1. Với mỗi $$\varepsilon>0$$, tồn tại $$\delta>0$$ sao cho với mọi $$y\in E$$, nếu $$d(x,y)<\delta$$ thì $$e(f(x),f(y))<\varepsilon$$.
2. Với mỗi dãy $$x_n\to x$$ trong $$E$$, ta có $$f(x_n)\to f(x)$$ trong $$F$$.

Ánh xạ $$f$$ liên tục trên toàn miền xác định nếu và chỉ nếu ảnh ngược của mọi tập mở trong $$F$$ là tập mở trong $$E$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$f$$ liên tục tại $$x$$. Với mỗi $$\varepsilon>0$$, tập $$f^{-1}(B_e(f(x),\varepsilon))$$ là một lân cận của $$x$$, nên nó chứa $$B_d(x,\delta)$$ với một $$\delta>0$$ nào đó. Bao hàm này chính là điều kiện cần chứng minh. Ngược lại, giả sử điều kiện đó được thỏa mãn và $$V$$ là một lân cận của $$f(x)$$. Chọn $$\varepsilon>0$$ sao cho $$B_e(f(x),\varepsilon)\subseteq V$$. Khi đó, $$\delta$$ tương ứng cho ta $$B_d(x,\delta)\subseteq f^{-1}(V)$$, nên $$f^{-1}(V)$$ là một lân cận của $$x$$.

Giả sử điều kiện $$\varepsilon$$–$$\delta$$ được thỏa mãn và $$x_n\to x$$. Với mỗi $$\varepsilon>0$$, chọn $$\delta$$ tương ứng. Với mọi $$n$$ đủ lớn, ta có $$d(x_n,x)<\delta$$, suy ra $$e(f(x_n),f(x))<\varepsilon$$. Ngược lại, nếu điều kiện $$\varepsilon$$–$$\delta$$ không thỏa mãn thì tồn tại $$\varepsilon_0>0$$ sao cho với mọi $$\delta>0$$, ta tìm được một điểm $$y$$ thỏa mãn $$d(x,y)<\delta$$ và $$e(f(x),f(y))\ge\varepsilon_0$$. Lấy $$\delta=1/n$$, ta thu được một dãy $$y_n\to x$$ có ảnh luôn nằm ngoài $$B_e(f(x),\varepsilon_0)$$. Điều này mâu thuẫn với điều kiện hội tụ theo dãy.

Giả sử $$f$$ liên tục tại mọi điểm và $$V\subseteq F$$ mở. Theo tính liên tục tại mỗi $$x\in f^{-1}(V)$$, có một dạng cầu mở tâm $$x$$ nằm trong $$f^{-1}(V)$$. Vậy $$f^{-1}(V)$$ mở. Ngược lại, giả sử ảnh ngược của mọi tập mở đều mở. Với một lân cận $$V$$ bất kỳ của $$f(x)$$, ta chọn một dạng cầu mở tâm $$f(x)$$ nằm trong $$V$$. Ảnh ngược của dạng cầu này là một tập mở chứa $$x$$ và nằm trong $$f^{-1}(V)$$. Vậy $$f^{-1}(V)$$ là lân cận của $$x$$.

</details>

### Tính liên tục đều (uniform continuity) {#uniform-continuity}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục đều)</p>

Ánh xạ $$f:E\to F$$ giữa hai không gian metric $$(E,d)$$ và $$(F,e)$$ **liên tục đều** (uniformly continuous) nếu

$$
\forall\varepsilon>0,\ \exists\delta>0,\ \forall x,y\in E,\qquad
d(x,y)<\delta\ \Longrightarrow\ e(f(x),f(y))<\varepsilon.
$$

Với mỗi $$\varepsilon$$, ta chọn một $$\delta$$ dùng chung cho mọi cặp $$x,y$$. Trong thứ tự các lượng từ, $$\delta$$ được chọn trước khi chọn các điểm.

</div>

Với $$f(x)=x^2$$ trên $$[0,1]$$ và khoảng cách thông thường, ta có

$$
\lvert f(x)-f(y)\rvert
=\lvert x-y\rvert\lvert x+y\rvert
\le2\lvert x-y\rvert.
$$

Với $$\varepsilon>0$$, chọn $$\delta=\varepsilon/2$$. Khi đó $$\lvert x-y\rvert<\delta$$ kéo theo $$\lvert f(x)-f(y)\rvert<\varepsilon$$ với mọi cặp điểm trong đoạn. Cố định một điểm trong định nghĩa cũng cho thấy tính liên tục đều kéo theo tính liên tục tại điểm đó.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-uniform-continuity.png' | relative_url }}" alt="Hai đồ thị hàm bình phương trên đoạn đơn vị. Quanh hai điểm khác nhau, cùng một bán kính đầu vào 0,15 giữ đồ thị trong dải sai số đầu ra 0,30." width="1440" height="720">
  <figcaption>Cả hai hình chữ nhật dùng cùng một bán kính đầu vào và cùng một ngưỡng sai số đầu ra. Phần đồ thị được tô đậm nằm trong dải sai số ở cả hai hình.</figcaption>
</figure>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về tính liên tục đều của hàm bình phương trên đường thẳng thực</summary>

Hàm $$f(x)=x^2$$ liên tục trên $$\mathbb R$$, nhưng giá trị $$\delta$$ dùng để chứng minh tính liên tục tại từng điểm không dùng chung được trên toàn miền. Với $$x$$ cố định, chọn $$\delta=\min(1,\varepsilon/(2\lvert x\rvert+1))$$. Khi $$\lvert y-x\rvert<\delta$$, ta có $$\lvert y+x\rvert\le2\lvert x\rvert+\lvert y-x\rvert<2\lvert x\rvert+1$$, nên $$\lvert y^2-x^2\rvert=\lvert y-x\rvert\lvert y+x\rvert<\varepsilon$$. Để kiểm tra tính liên tục đều, lấy $$x_n=n$$ và $$y_n=n+1/n$$. Khoảng cách giữa hai điểm là $$1/n\to0$$, trong khi $$\lvert y_n^2-x_n^2\rvert=2+1/n^2>1$$ với mọi $$n$$. Vì vậy, không có $$\delta$$ nào dùng chung khi $$\varepsilon=1$$.

</details>

### Tính liên tục Hölder (Hölder continuity) {#hölder-continuity}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục Hölder)</p>

Cố định số mũ $$\alpha>0$$. Ánh xạ $$f:E\to F$$ **liên tục Hölder (Hölder continuous) với số mũ** $$\alpha$$ nếu

$$
\exists L>0,\ \forall x,y\in E,\qquad
e(f(x),f(y))\le L\,d(x,y)^\alpha.
$$

Cùng một hằng số $$L$$ phải dùng được cho mọi cặp điểm. Số mũ quyết định tốc độ mà cận trên của khoảng cách giữa hai ảnh tiến về 0 khi khoảng cách giữa hai điểm ban đầu tiến về 0.

</div>

Với $$f(x)=\sqrt{x}$$ trên $$[0,1]$$ và khoảng cách thông thường, đặt $$a=\sqrt{x}$$ và $$b=\sqrt{y}$$. Vì $$a,b\ge0$$ nên $$\lvert a-b\rvert\le a+b$$, suy ra

$$
\lvert\sqrt{x}-\sqrt{y}\rvert^2
=\lvert a-b\rvert^2
\le \lvert a-b\rvert(a+b)
=\lvert x-y\rvert.
$$

Lấy căn bậc hai hai vế, ta được bất đẳng thức Hölder (Hölder's inequality) với $$\alpha=\tfrac12$$ và $$L=1$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-holder-continuity.png' | relative_url }}" alt="Đồ thị hàm căn bậc hai nằm giữa hai đường biên. Tại mỗi điểm, hai đường biên cách giá trị hàm tại 1/4 một khoảng bằng căn bậc hai của khoảng cách ngang đến 1/4." width="1440" height="720">
  <figcaption>Quanh điểm có hoành độ 1/4, độ lệch theo phương đứng được chặn bởi căn bậc hai của khoảng cách theo phương ngang.</figcaption>
</figure>

### Tính liên tục Lipschitz (Lipschitz continuity) {#lipschitz-continuity}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục Lipschitz)</p>

Ánh xạ $$f:E\to F$$ **liên tục Lipschitz** (Lipschitz continuous) nếu

$$
\exists L>0,\ \forall x,y\in E,\qquad
e(f(x),f(y))\le L\,d(x,y).
$$

Một giá trị $$L$$ thỏa mãn bất đẳng thức trên được gọi là **hằng số Lipschitz** (Lipschitz constant). Khoảng cách giữa hai ảnh tối đa bằng $$L$$ lần khoảng cách giữa hai điểm ban đầu. Nếu có thể chọn $$0<L<1$$, ánh xạ đó được gọi là **ánh xạ co** (contraction).

</div>

Với $$f(x)=\lvert x\rvert$$ trên $$\mathbb R$$, bất đẳng thức tam giác cho ta $$\lvert x\rvert\le\lvert x-y\rvert+\lvert y\rvert$$ và $$\lvert y\rvert\le\lvert x-y\rvert+\lvert x\rvert$$. Kết hợp hai bất đẳng thức, ta được $$\bigl\lvert\,\lvert x\rvert-\lvert y\rvert\,\bigr\rvert\le\lvert x-y\rvert$$, nên có thể chọn $$L=1$$.

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-lipschitz-continuity.png' | relative_url }}" alt="Đồ thị hàm giá trị tuyệt đối nằm giữa hai đường biên thẳng, mở rộng về hai phía khi đi xa điểm tham chiếu." width="1440" height="720">
  <figcaption>Quanh điểm tham chiếu, bất đẳng thức Lipschitz cho hai đường biên thẳng. Đồ thị hàm giá trị tuyệt đối nằm giữa hai đường biên, kể cả tại điểm gấp ở 0.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục Lipschitz và Hölder kéo theo tính liên tục đều)</p>

Tính liên tục Lipschitz tương đương với tính liên tục Hölder có số mũ $$1$$. Với bất kỳ số mũ $$\alpha>0$$ nào, tính liên tục Hölder kéo theo tính liên tục đều. Đặc biệt, mọi ánh xạ Lipschitz đều liên tục.

$$
\begin{aligned}
\text{Lipschitz} &\ \Longleftrightarrow\ \text{Hölder với số mũ }1,\\
\text{Hölder với số mũ }\alpha>0
&\ \Longrightarrow\ \text{liên tục đều}.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Thay $$\alpha=1$$ vào bất đẳng thức Hölder, ta thu được bất đẳng thức Lipschitz với cùng hằng số $$L$$.

Giả sử $$f$$ liên tục Hölder với số mũ $$\alpha>0$$ và hằng số $$L>0$$. Với $$\varepsilon>0$$, chọn $$\delta=(\varepsilon/L)^{1/\alpha}>0$$. Nếu $$d(x,y)<\delta$$ thì

$$
e(f(x),f(y))
\le Ld(x,y)^\alpha
< L\delta^\alpha
=\varepsilon.
$$

Cùng một $$\delta$$ dùng được cho mọi cặp $$x,y\in E$$, nên ánh xạ liên tục đều. Với ánh xạ Lipschitz, lựa chọn này cho $$\delta=\varepsilon/L$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giảm số mũ Hölder trên miền bị chặn)</p>

Nếu $$E$$ bị chặn và $$f:E\to F$$ liên tục Hölder với số mũ $$\alpha>0$$, thì ánh xạ này cũng liên tục Hölder với mọi số mũ $$\beta$$ thỏa mãn $$0<\beta\le\alpha$$. Đặc biệt, trên một miền bị chặn, ánh xạ Lipschitz liên tục Hölder với mọi số mũ thuộc $$(0,1]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì miền bị chặn, ta chọn được một số hữu hạn $$D\ge1$$ sao cho $$d(x,y)\le D$$ với mọi $$x,y\in E$$. Nếu $$\beta=\alpha$$ thì dùng bất đẳng thức ban đầu. Nếu $$0<\beta<\alpha$$ thì với mọi $$x,y\in E$$, ta có

$$
e(f(x),f(y))
\le Ld(x,y)^\alpha
= Ld(x,y)^\beta d(x,y)^{\alpha-\beta}
\le LD^{\alpha-\beta}d(x,y)^\beta.
$$

Bất đẳng thức này cho ta một hằng số Hölder ứng với số mũ $$\beta$$. Trường hợp Lipschitz tương ứng với $$\alpha=1$$.

Trên miền không bị chặn $$\mathbb R$$, ánh xạ đồng nhất $$f(x)=x$$ là Lipschitz với hằng số $$1$$. Nếu ánh xạ này liên tục Hölder với một số mũ $$0<\beta<1$$, chọn $$x=t>0$$ và $$y=0$$, ta được $$t\le L t^\beta$$, hay $$t^{1-\beta}\le L$$. Vế trái tăng vô hạn khi $$t\to\infty$$, nên không tồn tại hằng số $$L$$ như vậy.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Chiều ngược của các hệ quả về tính liên tục)</p>

Có ánh xạ liên tục Hölder nhưng không Lipschitz, và có ánh xạ liên tục đều nhưng không liên tục Hölder với bất kỳ số mũ $$\alpha>0$$ nào. Cả hai ví dụ đều có thể xây dựng trên $$[0,1]$$ với khoảng cách thông thường.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo bất đẳng thức đã chứng minh ở trên, hàm $$f(x)=\sqrt{x}$$ liên tục Hölder với số mũ $$\tfrac12$$. Với $$x>0$$, ta có

$$
\frac{\lvert f(x)-f(0)\rvert}{\lvert x-0\rvert}
=\frac{1}{\sqrt{x}}\longrightarrow\infty
\qquad\text{khi }x\downarrow0.
$$

Nếu $$f$$ là Lipschitz, hằng số Lipschitz phải chặn trên tỉ số này với mọi $$x>0$$. Tỉ số tăng vô hạn, nên $$f$$ không Lipschitz.

Đặt $$g(0)=0$$ và $$g(x)=1/(1-\log x)$$ khi $$0<x\le1$$. Hàm này không âm, tăng và thỏa mãn $$g(x)\to0$$ khi $$x\downarrow0$$. Để chứng minh tính liên tục đều, lấy $$\varepsilon>0$$. Chọn $$0<\eta<1/2$$ sao cho $$g(2\eta)<\varepsilon$$ và đặt $$\delta=\min\{\eta,\eta\varepsilon\}$$. Giả sử $$\lvert x-y\rvert<\delta$$.

Nếu $$\min\{x,y\}<\eta$$ thì $$\max\{x,y\}<2\eta$$. Cả hai giá trị của hàm đều nằm giữa $$0$$ và $$g(2\eta)$$, nên trị tuyệt đối của hiệu nhỏ hơn $$\varepsilon$$.

Nếu $$\min\{x,y\}\ge\eta$$ thì trên đoạn nối hai điểm, ta có

$$
0<g'(t)=\frac{1}{t(1-\log t)^2}\le\frac{1}{\eta}.
$$

Nếu hai điểm phân biệt, định lý giá trị trung bình cho $$\lvert g(x)-g(y)\rvert\le\lvert x-y\rvert/\eta<\varepsilon$$. Nếu hai điểm trùng nhau, hiệu bằng 0.

Vậy cùng một $$\delta$$ dùng được cho mọi $$x,y\in[0,1]$$. Để xét điều kiện Hölder, cố định $$\alpha>0$$ và lấy $$x_n=\exp(-n)$$ và $$y=0$$. Khi đó

$$
\frac{\lvert g(x_n)-g(0)\rvert}{\lvert x_n-0\rvert^\alpha}
=\frac{\exp(\alpha n)}{1+n}\longrightarrow\infty.
$$

Chẳng hạn, từ $$\exp(\alpha n)\ge(\alpha n)^2/2$$, ta thấy ngay tỉ số trên tăng vô hạn. Vì vậy, không có hằng số Hölder hữu hạn ứng với số mũ đã chọn. Do $$\alpha>0$$ là tùy ý, $$g$$ không liên tục Hölder với bất kỳ số mũ dương nào, kể cả trường hợp Lipschitz.

</details>

### Ánh xạ đẳng cự (isometry) {#isometries}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép đẳng cự)</p>

Cho $$(E,d)$$ và $$(F,e)$$ là hai không gian metric. Ánh xạ $$f:E\to F$$ là một **phép đẳng cự** (isometry) nếu nó bảo toàn khoảng cách giữa mọi cặp điểm.

$$
\forall x,y\in E,\qquad e(f(x),f(y))=d(x,y).
$$

Hai không gian metric **đẳng cự với nhau** nếu có một phép đẳng cự toàn ánh từ không gian này lên không gian kia.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đẳng cự và tính liên tục)</p>

1. Mọi phép đẳng cự đều là đơn ánh và Lipschitz với hằng số $$1$$. Do đó, nó liên tục Hölder với số mũ $$1$$ và liên tục đều với lựa chọn $$\delta=\varepsilon$$. Nếu $$E$$ bị chặn, nó liên tục Hölder với mọi số mũ $$0<\alpha\le1$$.
2. Một phép đẳng cự có ánh xạ ngược xác định trên ảnh $$f(E)$$. Khi trang bị cho $$f(E)$$ metric $$e$$ thu hẹp vào $$f(E)$$, ánh xạ ngược cũng là một phép đẳng cự. Đặc biệt, một phép đẳng cự toàn ánh là một phép đồng phôi (homeomorphism), tức là song ánh liên tục có ánh xạ ngược liên tục.
3. Một đơn ánh $$f:E\to F$$ là phép đẳng cự nếu cả $$f$$ và $$f^{-1}:f(E)\to E$$ đều thỏa mãn bất đẳng thức Lipschitz với hằng số $$1$$. Hai bất đẳng thức này buộc $$f$$ bảo toàn khoảng cách.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f(x)=f(y)$$ thì $$d(x,y)=e(f(x),f(y))=0$$, suy ra $$x=y$$. Vì phép đẳng cự bảo toàn khoảng cách nên $$e(f(x),f(y))\le 1\cdot d(x,y)$$. Đây vừa là bất đẳng thức Lipschitz với hằng số $$1$$, vừa là bất đẳng thức Hölder với số mũ $$1$$. Với mỗi $$\varepsilon>0$$, chọn $$\delta=\varepsilon$$. Khi đó $$e(f(x),f(y))=d(x,y)<\varepsilon$$ mỗi khi $$d(x,y)<\delta$$. Kết quả về giảm số mũ Hölder áp dụng khi $$E$$ bị chặn.

Do tính đơn ánh, mỗi $$u\in f(E)$$ là ảnh của đúng một điểm $$x\in E$$. Với $$u=f(x)$$ và $$v=f(y)$$, ta có

$$
d(f^{-1}(u),f^{-1}(v))=d(x,y)=e(u,v).
$$

Vậy ánh xạ ngược bảo toàn khoảng cách, nên cũng liên tục đều. Nếu $$f$$ toàn ánh thì $$f(E)=F$$, và tính liên tục của $$f$$ và $$f^{-1}$$ cho thấy đây là một phép đồng phôi.

Giả sử $$f$$ và ánh xạ ngược trên ảnh của nó cùng thỏa mãn các bất đẳng thức Lipschitz nói trên. Với mọi $$x,y\in E$$, ta có

$$
d(x,y)=d(f^{-1}(f(x)),f^{-1}(f(y)))
\le e(f(x),f(y))
\le d(x,y).
$$

Hai cận trùng nhau, nên $$e(f(x),f(y))=d(x,y)$$.

</details>

Ánh xạ $$f(x)=x/2$$ trên $$\mathbb R$$ minh họa vai trò của điều kiện Lipschitz đối với ánh xạ ngược. Nó là đơn ánh và Lipschitz với hằng số $$1/2$$, nên cũng liên tục Hölder với số mũ $$1$$ và liên tục đều. Với hai điểm phân biệt $$x,y$$, ta có $$\lvert f(x)-f(y)\rvert=\tfrac12\lvert x-y\rvert<\lvert x-y\rvert$$. Vì làm thay đổi khoảng cách, ánh xạ này không phải là phép đẳng cự.

Tính đẳng cự là một quan hệ tương đương giữa các không gian metric. Ánh xạ đồng nhất là phép đẳng cự toàn ánh, và ánh xạ ngược của một phép đẳng cự toàn ánh cũng là phép đẳng cự toàn ánh theo phần 2. Nếu $$f:(E,d)\to(F,e)$$ và $$g:(F,e)\to(G,\rho)$$ là hai phép đẳng cự toàn ánh thì hợp thành của chúng toàn ánh và thỏa mãn $$\rho(g(f(x)),g(f(y)))=e(f(x),f(y))=d(x,y)$$ với mọi $$x,y\in E$$.

<!-- ### Định lý điểm bất động Banach

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý điểm bất động Banach)</p>

Cho $$(E,d)$$ là một không gian metric đầy đủ và $$f:E\to E$$ là một ánh xạ co với hằng số $$q\in(0,1)$$. Tồn tại duy nhất một điểm $$x^*\in E$$ sao cho $$f(x^*)=x^*$$. Bắt đầu từ bất kỳ $$x_0\in E$$, dãy truy hồi $$x_{n+1}=f(x_n)$$ hội tụ về $$x^*$$ và thỏa mãn

$$
d(x_n,x^*)\le \frac{q^n}{1-q}\,d(x_1,x_0).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khi $$n=0$$, bất đẳng thức $$d(x_{n+1},x_n)\le q^n d(x_1,x_0)$$ trở thành đẳng thức. Nếu bất đẳng thức đúng tại $$n$$, áp dụng tính co ta được $$d(x_{n+2},x_{n+1})\le qd(x_{n+1},x_n)\le q^{n+1}d(x_1,x_0)$$. Theo quy nạp, bất đẳng thức đúng với mọi $$n\ge0$$.

Với $$m>n$$, áp dụng bất đẳng thức tam giác nhiều lần rồi dùng ước lượng trên, ta được

$$
d(x_m,x_n)\le\sum_{j=n}^{m-1}d(x_{j+1},x_j)
\le d(x_1,x_0)\sum_{j=n}^{m-1}q^j
\le \frac{q^n}{1-q}d(x_1,x_0).
$$

Khi $$n\to\infty$$, cận trên tiến về 0. Nhờ tính đối xứng, ta có thể đổi vai trò của hai chỉ số khi $$m<n$$. Vì vậy, $$(x_n)$$ là dãy Cauchy và tính đầy đủ cho ta giới hạn $$x^*\in E$$.

Vì ánh xạ co liên tục, ta có $$x_{n+1}=f(x_n)\to f(x^*)$$. Mặt khác, $$x_{n+1}\to x^*$$ vì bỏ số hạng đầu không làm đổi giới hạn. Tính duy nhất của giới hạn cho $$f(x^*)=x^*$$.

Nếu $$y^*=f(y^*)$$ thì $$d(x^*,y^*)=d(f(x^*),f(y^*))\le qd(x^*,y^*)$$. Vì $$1-q>0$$, suy ra $$d(x^*,y^*)=0$$, tức là $$x^*=y^*$$.

Cố định $$n$$. Bất đẳng thức tam giác ngược cho $$\lvert d(x_m,x_n)-d(x^*,x_n)\rvert\le d(x_m,x^*)\to0$$. Cho $$m\to\infty$$ trong ước lượng khoảng cách ở trên, ta được cận sai số đã nêu.

</details> -->

## Tính bị chặn và tính compact {#boundedness-and-compactness}

Trong phần này, xét tập con $$A\subseteq E$$ của không gian metric $$(E,d)$$.

### Đường kính và tính bị chặn {#diameter-and-boundedness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đường kính)</p>

**Đường kính** (diameter) của một tập là cận trên đúng của các khoảng cách giữa hai điểm trong tập. Cận trên này có thể không đạt được bởi cặp điểm nào. Với $$A\ne\varnothing$$, ta đặt

$$
\operatorname{diam}(A)=\sup\{d(x,y)\mid x,y\in A\}\in[0,\infty].
$$

Đặt $$\operatorname{diam}(\varnothing)=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập bị chặn)</p>

Tập $$A$$ **bị chặn** nếu các khoảng cách giữa hai điểm bất kỳ trong $$A$$ có chung một cận trên hữu hạn.

$$
A\text{ bị chặn}
\quad\Longleftrightarrow\quad
\exists M\in[0,\infty),\ \forall x,y\in A,\ d(x,y)\le M
\quad\Longleftrightarrow\quad
\operatorname{diam}(A)<\infty.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đường kính và điều kiện nằm trong một dạng cầu)</p>

1. Nếu $$A\subseteq B\subseteq E$$ thì $$\operatorname{diam}(A)\le\operatorname{diam}(B)$$.
2. Một tập bị chặn (bounded set) nếu và chỉ nếu nó nằm trong một dạng cầu mở có bán kính hữu hạn.

   $$
   A\text{ bị chặn}
   \quad\Longleftrightarrow\quad
   \exists a\in E,\ \exists r>0,\ A\subseteq B(a,r).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với tập $$A$$ khác rỗng, mỗi khoảng cách $$d(x,y)$$ với $$x,y\in A$$ cũng là khoảng cách giữa hai điểm của $$B$$. Lấy cận trên đúng cho ta bất đẳng thức cần chứng minh. Bất đẳng thức cũng đúng khi $$A=\varnothing$$ vì đường kính của tập rỗng bằng 0.

Giả sử $$A$$ khác rỗng và bị chặn, có đường kính $$D<\infty$$. Chọn $$a\in A$$. Với mỗi $$x\in A$$, ta có $$d(a,x)\le D<D+1$$, nên $$A\subseteq B(a,D+1)$$. Nếu $$A=\varnothing$$, mọi dạng cầu trong $$E$$ đều chứa nó. Ngược lại, nếu $$A\subseteq B(a,r)$$ thì với mọi $$x,y\in A$$, ta có

$$
d(x,y)\le d(x,a)+d(a,y)<2r.
$$

Do đó, $$2r$$ là một cận trên hữu hạn chung cho khoảng cách giữa hai điểm bất kỳ trong $$A$$.

</details>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-boundedness.png' | relative_url }}" alt="Tập A nằm trọn trong một dạng cầu mở tâm a. Mũi tên chỉ bán kính r của dạng cầu." width="1440" height="720">
  <figcaption>Dùng bất đẳng thức tam giác qua tâm dạng cầu, ta chặn được khoảng cách giữa hai điểm bất kỳ trong tập bởi hai lần bán kính.</figcaption>
</figure>

### Phủ và tính hoàn toàn bị chặn (total boundedness) {#covers-and-total-boundedness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phủ và phủ con)</p>

Họ $$(U_i)_{i\in I}$$ gồm các tập con của $$E$$ là một **phủ** của $$A$$ nếu

$$
A\subseteq\bigcup_{i\in I} U_i.
$$

Phủ đó là **phủ mở** (open cover) nếu mỗi $$U_i$$ đều mở. Một **phủ con** (subcover) là một họ con $$(U_i)_{i\in J}$$ với $$J\subseteq I$$ vẫn phủ được $$A$$. Phủ con là hữu hạn nếu $$J$$ hữu hạn.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập hoàn toàn bị chặn)</p>

Tập $$A$$ **hoàn toàn bị chặn** nếu với mỗi bán kính dương, ta có thể phủ tập này bằng hữu hạn dạng cầu mở có cùng bán kính đó.

$$
\forall r>0,\ \exists m\in\mathbb N,\ \exists c_1,\ldots,c_m\in E,\qquad
A\subseteq\bigcup_{i=1}^{m}B(c_i,r).
$$

Số lượng dạng cầu và tâm của chúng có thể phụ thuộc vào $$r$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính hoàn toàn bị chặn kéo theo tính bị chặn)</p>

Với mọi $$A\subseteq E$$, ta có

$$
A\text{ hoàn toàn bị chặn}\quad\Longrightarrow\quad
\operatorname{diam}(A)<\infty.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tập rỗng có đường kính bằng 0. Nếu $$A$$ khác rỗng và hoàn toàn bị chặn, lấy một phủ hữu hạn gồm các dạng cầu mở bán kính $$1$$ với các tâm $$c_1,\ldots,c_m$$. Đặt $$M=\max_{1\le i,j\le m}d(c_i,c_j)$$. Giá trị này hữu hạn vì chỉ có hữu hạn tâm.

Với $$x,y\in A$$, chọn $$i,j$$ sao cho $$x\in B(c_i,1)$$ và $$y\in B(c_j,1)$$. Áp dụng bất đẳng thức tam giác hai lần, ta được

$$
d(x,y)\le d(x,c_i)+d(c_i,c_j)+d(c_j,y)<2+M.
$$

Lấy cận trên đúng theo mọi cặp điểm, ta được $$\operatorname{diam}(A)\le 2+M<\infty$$.

</details>

### Tính compact và tính compact theo dãy (sequential compactness) {#compactness-and-sequential-compactness}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập compact)</p>

Tập $$A$$ là **compact** nếu mọi phủ mở của $$A$$ đều có một phủ con hữu hạn (finite subcover). Cụ thể, với mọi họ $$(U_i)_{i\in I}$$ gồm các tập mở trong $$E$$, ta có

$$
A\subseteq\bigcup_{i\in I}U_i
\quad\Longrightarrow\quad
\exists\, J\subseteq I\ \text{ hữu hạn sao cho }\
A\subseteq\bigcup_{j\in J}U_j.
$$

Ta cũng có thể dùng các phủ gồm những tập mở trong không gian con $$A$$. Mỗi tập mở tương đối là giao của một tập mở trong $$E$$ với $$A$$. Các chỉ số của một phủ của $$A$$ vẫn phủ được $$A$$ sau khi lấy giao với $$A$$.

</div>

<figure class="article-figure">
  <img src="{{ '/assets/metric-space-compactness.png' | relative_url }}" alt="Hai hình biểu diễn cùng một miền elip được phủ bằng các tập mở. Hình bên phải giữ lại năm tập vẫn phủ được toàn bộ miền elip." width="1440" height="594">
  <figcaption>Năm tập được chọn từ phủ mở ban đầu vẫn phủ toàn bộ miền elip. Nét đứt đánh dấu phần biên nằm ngoài mỗi tập mở.</figcaption>
</figure>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập compact theo dãy)</p>

Tập $$A$$ **compact theo dãy** nếu mọi dãy trong tập đều có một dãy con hội tụ về một điểm thuộc $$A$$.

$$
\forall (x_n)\in A^{\mathbb N},\
\exists x\in A,\ \exists n_1<n_2<\cdots\text{ trong }\mathbb N,\qquad
\lim_{k\to\infty}d(x_{n_k},x)=0.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính compact theo dãy, tính đầy đủ và tính hoàn toàn bị chặn)</p>

Với tập khác rỗng $$A\subseteq E$$, gọi $$d_A=d\restriction_{A\times A}$$ là metric $$d$$ thu hẹp vào $$A$$. Khi đó

$$
A\text{ compact theo dãy}
\quad\Longleftrightarrow\quad
(A,d_A)\text{ đầy đủ và }A\text{ hoàn toàn bị chặn}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$A$$ compact theo dãy và lấy một dãy Cauchy $$(x_n)$$ trong $$(A,d_A)$$. Theo giả thiết, dãy này có một dãy con hội tụ về $$x\in A$$. Vì $$d_A$$ trùng với $$d$$ trên $$A\times A$$, dãy con cũng hội tụ theo metric $$d_A$$. Một dãy Cauchy có dãy con hội tụ sẽ hội tụ về cùng giới hạn, nên $$x_n\to x$$ trong $$A$$.

Nếu tập không hoàn toàn bị chặn thì có bán kính $$r>0$$ sao cho không thể phủ $$A$$ bằng hữu hạn dạng cầu bán kính đó. Chọn $$x_1\in A$$. Khi đã chọn $$x_1,\ldots,x_n$$, lấy

$$
x_{n+1}\in A\setminus\bigcup_{i=1}^{n}B(x_i,r).
$$

Khi đó $$d(x_i,x_j)\ge r$$ với mọi $$i\ne j$$. Mọi dãy con đều giữ tính chất này, nên không dãy con nào thỏa điều kiện Cauchy với ngưỡng $$r$$. Vì mọi dãy hội tụ đều là dãy Cauchy, điều này mâu thuẫn với tính compact theo dãy.

Ngược lại, giả sử $$A$$ đầy đủ và hoàn toàn bị chặn. Cho $$(x_n)$$ là một dãy trong $$A$$ và đặt $$I_0=\mathbb N$$. Với mỗi $$k\ge1$$, phủ $$A$$ bằng hữu hạn dạng cầu bán kính $$2^{-k}$$. Ít nhất một dạng cầu chứa số hạng $$x_n$$ với vô hạn chỉ số $$n\in I_{k-1}$$. Gọi $$I_k\subseteq I_{k-1}$$ là tập vô hạn gồm các chỉ số này. Lần lượt chọn $$n_k\in I_k$$ sao cho $$n_k>n_{k-1}$$ với $$k\ge2$$. Với $$j,\ell\ge k$$, cả $$n_j$$ và $$n_\ell$$ đều thuộc $$I_k$$, nên $$x_{n_j}$$ và $$x_{n_\ell}$$ nằm trong cùng một dạng cầu bán kính $$2^{-k}$$. Theo bất đẳng thức tam giác, khoảng cách giữa chúng nhỏ hơn $$2^{1-k}$$. Cận trên này tiến về 0 nên dãy con là dãy Cauchy. Tính đầy đủ của $$(A,d_A)$$ cho ta một giới hạn thuộc $$A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính compact và tính compact theo dãy)</p>

Với mọi $$A\subseteq E$$, ta có

$$
A\text{ compact}\quad\Longleftrightarrow\quad A\text{ compact theo dãy}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tập rỗng compact vì họ rỗng là một phủ con hữu hạn của mọi phủ của nó. Tập rỗng cũng compact theo dãy vì nó không chứa dãy nào. Xét trường hợp $$A\ne\varnothing$$.

Giả sử $$A$$ compact. Lấy một dãy $$(x_n)$$ trong $$A$$. Nếu mỗi $$a\in A$$ có một dạng cầu mở chỉ chứa các số hạng ứng với hữu hạn chỉ số, thì các dạng cầu này tạo thành một phủ mở của $$A$$. Theo tính compact, ta chọn được một phủ con hữu hạn. Mỗi dạng cầu chỉ chứa số hạng ứng với hữu hạn chỉ số, nên cả phủ con cũng chỉ chứa số hạng ứng với hữu hạn chỉ số. Nhưng nó phủ $$A$$, nên phải chứa số hạng $$x_n$$ với mọi $$n\in\mathbb N$$, mâu thuẫn. Vậy tồn tại $$a\in A$$ sao cho có vô hạn chỉ số thỏa mãn $$x_n\in B(a,r)$$ với mỗi $$r>0$$. Với mỗi $$k$$, chọn $$n_k>n_{k-1}$$, với $$n_0=0$$, sao cho $$x_{n_k}\in B(a,1/k)$$. Bất đẳng thức $$d(x_{n_k},a)<1/k$$ cho thấy $$x_{n_k}\to a$$.

Ngược lại, giả sử $$A$$ compact theo dãy. Lấy một phủ mở $$\mathcal U$$ của $$A$$.

Trước hết, ta chứng minh tồn tại $$r>0$$ sao cho

$$
\forall a\in A,\ \exists U\in\mathcal U,\qquad A\cap B(a,r)\subseteq U.
$$

Giả sử không có $$r$$ như vậy. Với mỗi $$n\ge1$$, chọn $$a_n\in A$$ sao cho $$A\cap B(a_n,1/n)$$ không nằm trọn trong bất kỳ tập nào thuộc $$\mathcal U$$. Do tính compact theo dãy, ta trích được dãy con $$a_{n_k}\to a\in A$$. Chọn $$U\in\mathcal U$$ chứa $$a$$, rồi lấy $$s>0$$ sao cho $$B(a,s)\subseteq U$$. Với $$k$$ đủ lớn, ta có đồng thời $$d(a_{n_k},a)<s/2$$ và $$1/n_k<s/2$$. Với mọi $$y\in B(a_{n_k},1/n_k)$$, bất đẳng thức tam giác cho $$d(a,y)<s$$. Suy ra $$A\cap B(a_{n_k},1/n_k)\subseteq U$$, mâu thuẫn với cách chọn $$a_{n_k}$$.

Theo định lý trước, $$A$$ hoàn toàn bị chặn. Lấy một phủ hữu hạn bằng các dạng cầu bán kính $$r/2$$, bỏ các dạng cầu không giao với $$A$$ và chọn $$a_i\in A\cap B(c_i,r/2)$$ trong mỗi dạng cầu còn lại. Nếu $$y\in A\cap B(c_i,r/2)$$ thì $$d(y,a_i)\le d(y,c_i)+d(c_i,a_i)<r$$. Do đó $$A\cap B(c_i,r/2)\subseteq A\cap B(a_i,r)$$. Theo cách chọn $$r$$, tập ở vế phải nằm trong một phần tử của $$\mathcal U$$. Chọn một phần tử như vậy cho mỗi dạng cầu còn lại, ta thu được một phủ con hữu hạn của $$A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tập compact đầy đủ, đóng và bị chặn)</p>

Với tập khác rỗng $$A\subseteq E$$ cùng metric $$d_A$$ thu hẹp vào $$A$$, ta có

$$
A\text{ compact}
\quad\Longleftrightarrow\quad
(A,d_A)\text{ đầy đủ và }A\text{ hoàn toàn bị chặn}.
$$

Mọi tập con compact (compact subset) của $$E$$ đều đóng trong $$E$$ và bị chặn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo hai định lý trên, tính compact tương đương với tính compact theo dãy, và tính compact theo dãy tương đương với tính đầy đủ và tính hoàn toàn bị chặn. Một không gian con đầy đủ là tập đóng trong không gian chứa nó. Tính hoàn toàn bị chặn kéo theo tính bị chặn theo ước lượng đường kính ở trên. Tập rỗng cũng đóng và bị chặn.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về một không gian đóng và bị chặn nhưng không compact</summary>

Xét một tập vô hạn $$E$$ với metric rời rạc (discrete metric), trong đó khoảng cách bằng $$1$$ giữa hai điểm phân biệt và bằng $$0$$ nếu hai điểm trùng nhau. Toàn bộ không gian là tập đóng và có đường kính $$1$$. Mỗi dạng cầu mở bán kính $$1/2$$ chỉ chứa một điểm, nên hợp hữu hạn của các dạng cầu này chỉ chứa hữu hạn điểm. Do đó, $$E$$ không hoàn toàn bị chặn, suy ra không compact theo tiêu chuẩn trên.

</details>

<!-- ## Độ đo và số chiều Hausdorff

Độ đo Hausdorff đo kích cỡ của một tập bằng cách phủ nó bởi các tập có đường kính nhỏ tùy ý. Ta xét các phủ hữu hạn hoặc đếm được gồm những tập khác rỗng. Họ rỗng phủ tập rỗng. Với $$s\ge0$$ và $$\delta>0$$, đặt

$$
\mathcal H^s_\delta(A)
=\inf\left\{\sum_i (\operatorname{diam}U_i)^s:
 A\subseteq\bigcup_i U_i,\quad
 \operatorname{diam}U_i<\delta\text{ với mọi }i\right\}.
$$

Quy ước $$\inf\varnothing=+\infty$$. Khi $$s=0$$, mỗi tập khác rỗng trong phủ đóng góp $$1$$ vào tổng, kể cả tập một phần tử. **Độ đo Hausdorff** chiều $$s$$ và **số chiều Hausdorff** được định nghĩa như sau.

$$
\mathcal H^s(A)=\lim_{\delta\downarrow0}\mathcal H^s_\delta(A),\qquad
\dim_H A=\inf\{s\ge0:\mathcal H^s(A)=0\}.
$$

Một số quy ước nhân $$\mathcal H^s$$ với một hằng số dương phụ thuộc vào $$s$$. Hệ số này làm thay đổi giá trị độ đo và giữ nguyên số chiều.

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$0<\delta<\eta$$, mọi phủ thỏa điều kiện ở mức $$\delta$$ cũng thỏa điều kiện ở mức $$\eta$$. Do đó $$\mathcal H^s_\eta(A)\le\mathcal H^s_\delta(A)$$. Khi $$\delta$$ giảm về 0, giá trị tăng, nên giới hạn tồn tại trong $$[0,\infty]$$ và bằng cận trên đúng của các giá trị ứng với $$\delta>0$$.

Phủ rỗng cho ta $$\mathcal H^s(\varnothing)=0$$. Nếu $$A\subseteq B$$ thì mọi phủ của $$B$$ cũng phủ $$A$$. Lấy cận dưới đúng rồi lấy cận trên đúng, ta được $$\mathcal H^s(A)\le\mathcal H^s(B)$$. Để chứng minh tính dưới cộng đếm được, chỉ cần xét trường hợp $$\sum_j\mathcal H^s(A_j)<\infty$$. Cố định $$\delta,\varepsilon>0$$. Với mỗi $$j\ge1$$, chọn một phủ ở mức $$\delta$$ của $$A_j$$ có tổng chi phí không quá $$\mathcal H^s_\delta(A_j)+\varepsilon 2^{-j}$$. Phủ như vậy tồn tại theo định nghĩa của cận dưới đúng, vì $$\mathcal H^s_\delta(A_j)\le\mathcal H^s(A_j)<\infty$$. Gộp các phủ này, ta được một phủ đếm được của $$\bigcup_j A_j$$ với tổng chi phí không quá $$\sum_j\mathcal H^s(A_j)+\varepsilon$$. Cận này độc lập với $$\delta$$. Lấy cận trên đúng theo $$\delta$$ rồi cho $$\varepsilon\downarrow0$$, ta được tính dưới cộng đếm được. Các tính chất vừa chứng minh là các tiên đề của độ đo ngoài.

Độ đo này còn có tính cộng đối với hai tập cách nhau một khoảng dương. Giả sử $$A,B$$ khác rỗng và $$\rho=\inf_{x\in A,y\in B}d(x,y)>0$$. Xét một phủ của $$A\cup B$$ bằng các tập có đường kính nhỏ hơn $$\delta<\rho$$. Mỗi tập trong phủ có thể giao với $$A$$, giao với $$B$$ hoặc không giao với tập nào. Không tập nào giao với cả hai. Hai họ đầu lần lượt phủ $$A$$ và $$B$$, nên tổng chi phí ít nhất là $$\mathcal H^s_\delta(A)+\mathcal H^s_\delta(B)$$. Lấy cận dưới đúng rồi cho $$\delta\downarrow0$$, ta được $$\mathcal H^s(A\cup B)\ge\mathcal H^s(A)+\mathcal H^s(B)$$. Tính dưới cộng cho bất đẳng thức ngược lại.

</details>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$0\le s<t$$, mỗi phủ thỏa điều kiện phải thỏa mãn

$$
\sum_i(\operatorname{diam}U_i)^t
\le \delta^{t-s}\sum_i(\operatorname{diam}U_i)^s.
$$

Bất đẳng thức đúng theo từng số hạng vì $$\operatorname{diam}U_i<\delta$$, kể cả trường hợp đường kính bằng 0 theo quy ước đã nêu. Lấy cận dưới đúng, ta được $$\mathcal H_\delta^t(A)\le\delta^{t-s}\mathcal H_\delta^s(A)$$. Nếu $$\mathcal H^s(A)<\infty$$ thì vế phải bị chặn trên bởi $$\delta^{t-s}\mathcal H^s(A)\to0$$. Vậy $$\mathcal H^t(A)=0$$. Nếu $$t>\dim_H A$$ thì theo định nghĩa cận dưới đúng, có một $$s<t$$ sao cho $$\mathcal H^s(A)=0$$, suy ra $$\mathcal H^t(A)=0$$. Nếu $$s<\dim_H A$$ và $$\mathcal H^s(A)<\infty$$, chọn $$t$$ nằm hẳn giữa $$s$$ và $$\dim_H A$$. Theo ước lượng trên, $$\mathcal H^t(A)=0$$, mâu thuẫn với $$t<\dim_H A$$. Vậy $$\mathcal H^s(A)=+\infty$$ khi số mũ nằm dưới số chiều Hausdorff.

Với $$s=0$$, chọn $$m$$ điểm phân biệt trong $$A$$. Lấy $$\delta>0$$ không lớn hơn khoảng cách nhỏ nhất giữa hai điểm đã chọn, hoặc lấy $$\delta>0$$ tùy ý nếu $$m=1$$. Mỗi tập trong phủ chứa tối đa một điểm đã chọn, nên phủ có ít nhất $$m$$ tập và tổng chi phí ít nhất là $$m$$. Nếu $$A$$ hữu hạn, phủ bằng các tập một phần tử cho tổng chi phí đúng bằng $$\lvert A\rvert$$. Kết hợp với cận dưới, ta được $$\mathcal H^0(A)=\lvert A\rvert$$. Nếu $$A$$ vô hạn, cận dưới đúng với mọi $$m$$ hữu hạn, nên độ đo bằng $$+\infty$$. Đặc biệt, tập một điểm có số chiều bằng 0 vì phủ bằng chính nó có chi phí 0 với mọi $$s>0$$.

</details>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$\mu=\mathcal H^s$$. Theo tiêu chuẩn Carathéodory, tập $$F$$ đo được nếu $$\mu(A)=\mu(A\cap F)+\mu(A\setminus F)$$ với mọi $$A\subseteq E$$. Ta sẽ kiểm tra điều này với mọi tập đóng $$F$$. Hai trường hợp $$F=\varnothing$$ và $$F=E$$ là hiển nhiên. Ta có thể giả sử $$\mu(A)<\infty$$ vì theo tính dưới cộng, vế phải buộc phải vô hạn khi $$\mu(A)=\infty$$.

Đặt $$h(x)=\inf_{z\in F}d(x,z)$$. Với mỗi $$z\in F$$, ta có $$d(x,z)\le d(x,y)+d(y,z)$$. Lấy cận dưới đúng, ta được $$h(x)\le d(x,y)+h(y)$$. Đổi vai trò của $$x,y$$, ta thu được $$\lvert h(x)-h(y)\rvert\le d(x,y)$$. Hàm $$h$$ bằng 0 trên $$F$$. Tại mỗi điểm ngoài tập đóng $$F$$, có một dạng cầu bán kính $$r>0$$ rời $$F$$, nên $$h(x)\ge r>0$$.

Đặt $$A_n=A\cap\{h\ge1/n\}$$ và $$S_n=A\cap\{1/(n+1)\le h<1/n\}$$ với $$n\ge1$$. Vì $$A_n$$ cách $$A\cap F$$ ít nhất $$1/n$$, tính đơn điệu và tính cộng đối với các tập cách nhau một khoảng dương cho $$\mu(A)\ge\mu(A\cap F)+\mu(A_n)$$. Nếu $$m\ge n+2$$ thì các giá trị của $$h$$ trên $$S_n$$ và $$S_m$$ chênh nhau ít nhất $$1/(n+1)-1/(n+2)>0$$, nên hai tập này cách nhau một khoảng dương. Áp dụng lặp lại tính cộng và dùng tính đơn điệu, ta thấy tổng độ đo của mỗi họ hữu hạn các lớp có chỉ số chẵn không vượt quá $$\mu(A)$$. Điều tương tự đúng với các lớp có chỉ số lẻ. Vậy $$\sum_n\mu(S_n)\le2\mu(A)<\infty$$.

Ta có $$A\setminus F=A_n\cup\bigcup_{j\ge n}S_j$$. Theo tính dưới cộng, $$\mu(A\setminus F)\le\mu(A_n)+\sum_{j\ge n}\mu(S_j)$$. Tổng ở phần đuôi tiến về 0, còn $$A_n\subseteq A\setminus F$$ cho cận ngược lại $$\mu(A_n)\le\mu(A\setminus F)$$. Do đó $$\mu(A_n)\to\mu(A\setminus F)$$. Lấy giới hạn trong $$\mu(A)\ge\mu(A\cap F)+\mu(A_n)$$ cho một chiều của tiêu chuẩn Carathéodory. Tính dưới cộng cho chiều còn lại. Theo định lý độ đo ngoài Carathéodory, các tập đo được tạo thành một $$\sigma-\text{algebra}$$ và hạn chế của $$\mu$$ lên họ này là một độ đo. Vì $$\sigma-\text{algebra}$$ này chứa mọi tập đóng, nên cũng chứa mọi tập mở và do đó chứa $$\sigma-\text{algebra}$$ Borel.

</details> -->

<!-- ## Ví dụ và cách xây dựng metric

### Nhân metric với một hệ số, cộng hai metric và chặn trên metric

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$d,e$$ là các metric trên $$E$$ và $$c>0$$. Hàm $$cd$$ không âm, đối xứng và thỏa mãn $$cd(x,y)=0$$ nếu và chỉ nếu $$d(x,y)=0$$. Nhân bất đẳng thức tam giác của $$d$$ với $$c$$, ta được bất đẳng thức tam giác của $$cd$$. Tôpô cảm sinh giữ nguyên vì $$B_{cd}(x,r)=B_d(x,r/c)$$.

Tổng $$d+e$$ không âm và đối xứng. Vì hai số hạng đều không âm, tổng bằng 0 nếu và chỉ nếu cả hai bằng 0, tức là khi $$x=y$$. Cộng hai bất đẳng thức tam giác, ta được

$$
(d+e)(x,z)\le(d+e)(x,y)+(d+e)(y,z).
$$

Khoảng cách bị chặn trên $$\rho(x,y)=\min\{1,d(x,y)\}$$ giữ tính không âm, tính đối xứng và điều kiện khoảng cách bằng 0 của $$d$$. Với $$a,b\ge0$$, ta có $$\min(1,a+b)\le\min(1,a)+\min(1,b)$$. Nếu $$a$$ hoặc $$b$$ ít nhất bằng $$1$$ thì vế phải ít nhất bằng $$1$$. Nếu cả hai nhỏ hơn $$1$$ thì vế phải bằng $$a+b$$. Áp dụng điều này với $$a=d(x,y)$$ và $$b=d(y,z)$$ sau khi dùng bất đẳng thức tam giác của $$d$$ để chặn $$\rho(x,z)$$ bởi $$\min(1,a+b)$$. Vậy $$\rho$$ thỏa mãn bất đẳng thức tam giác. Với bán kính $$0<r\le1$$, các dạng cầu của $$\rho$$ và $$d$$ trùng nhau, nên hai metric có cùng một cơ sở gồm các dạng cầu bán kính nhỏ.

</details>

### Metric sinh bởi chuẩn

Một **chuẩn** (norm) $$\lVert \cdot\rVert$$ trên không gian vectơ gán cho mỗi vectơ một số thực không âm. Chuẩn bằng 0 nếu và chỉ nếu vectơ bằng 0, đồng thời thỏa mãn tính thuần nhất $$\lVert a x\rVert=\lvert a\rvert\lVert x\rVert$$ và bất đẳng thức tam giác $$\lVert x+y\rVert\le\lVert x\rVert+\lVert y\rVert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Metric sinh bởi chuẩn và các chuẩn p)</p>

Một chuẩn xác định metric $$d(x,y)=\lVert x-y\rVert$$. Trên $$\mathbb R^n$$, hai công thức sau lần lượt xác định chuẩn với $$1\le p<\infty$$ và với $$p=\infty$$.

$$
\lVert x\rVert_p=\left(\sum_{i=1}^{n}\lvert x_i\rvert^p\right)^{1/p},
\qquad
\lVert x\rVert_\infty=\max_{1\le i\le n}\lvert x_i\rvert.
$$

Các khoảng cách cảm sinh là $$d_p(x,y)=\lVert x-y\rVert_p$$. Trường hợp $$p=2$$ cho khoảng cách Euclid.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chuẩn luôn không âm, và $$\lVert x-y\rVert=0$$ nếu và chỉ nếu $$x-y=0$$. Tính thuần nhất với hệ số $$-1$$ cho ta $$\lVert x-y\rVert=\lVert y-x\rVert$$. Cuối cùng, viết $$x-z=(x-y)+(y-z)$$ rồi áp dụng bất đẳng thức tam giác của chuẩn. Như vậy, các tiên đề metric đều được thỏa mãn.

Với mỗi công thức trên, tính không âm và tính thuần nhất suy ra từ giá trị tuyệt đối. Tổng hoặc giá trị lớn nhất bằng 0 nếu và chỉ nếu mọi tọa độ đều bằng 0. Với $$p=1$$, cộng các bất đẳng thức $$\lvert x_i+y_i\rvert\le\lvert x_i\rvert+\lvert y_i\rvert$$ theo $$i$$. Với $$p=\infty$$, chặn từng $$\lvert x_i+y_i\rvert$$ bởi $$\lVert x\rVert_\infty+\lVert y\rVert_\infty$$ rồi lấy giá trị lớn nhất.

Với $$1<p<\infty$$, đặt $$q=p/(p-1)$$, nên $$1/p+1/q=1$$. Trước hết ta chứng minh bất đẳng thức Hölder cho tổng hữu hạn. Với $$u,v\ge0$$, ta có $$uv\le u^p/p+v^q/q$$. Cố định $$v>0$$. Đạo hàm của $$u^p/p-uv$$ là $$u^{p-1}-v$$ và đổi dấu từ âm sang dương tại $$u=v^{1/(p-1)}$$. Thế giá trị này, ta được giá trị nhỏ nhất là $$-v^q/q$$. Khi $$v=0$$, bất đẳng thức đúng do tính không âm. Nếu $$\lVert a\rVert_p$$ và $$\lVert b\rVert_q$$ đều khác 0, áp dụng bất đẳng thức cho $$u=\lvert a_i\rvert/\lVert a\rVert_p$$ và $$v=\lvert b_i\rvert/\lVert b\rVert_q$$ rồi lấy tổng. Tổng ở vế phải là $$1/p+1/q=1$$. Nhân hai vế với tích hai mẫu số, ta được $$\sum_i \lvert a_i b_i\rvert\le\lVert a\rVert_p\lVert b\rVert_q$$. Nếu một trong hai mẫu số bằng 0 thì vectơ tương ứng bằng 0 và bất đẳng thức trở thành đẳng thức.

Đặt $$z=x+y$$. Nếu $$z=0$$, bất đẳng thức tam giác hiển nhiên đúng. Trong trường hợp còn lại, ta có

$$
\begin{aligned}
\lVert z\rVert_p^p
&=\sum_i \lvert z_i\rvert\,\lvert z_i\rvert^{p-1}\\
&\le\sum_i (\lvert x_i\rvert+\lvert y_i\rvert)\lvert z_i\rvert^{p-1}\\
&\le(\lVert x\rVert_p+\lVert y\rVert_p)
       \left(\sum_i \lvert z_i\rvert^{(p-1)q}\right)^{1/q}\\
&=(\lVert x\rVert_p+\lVert y\rVert_p)\lVert z\rVert_p^{p-1}.
\end{aligned}
$$

Bất đẳng thức thứ hai áp dụng Hölder riêng cho hai tổng chứa $$x$$ và $$y$$. Đẳng thức cuối dùng $$(p-1)q=p$$ và $$p/q=p-1$$. Chia hai vế cho $$\lVert z\rVert_p^{p-1}>0$$, ta được bất đẳng thức tam giác, hoàn tất việc kiểm tra các tiên đề của chuẩn.

</details>

Để có hai cận $$\lVert x\rVert_\infty\le\lVert x\rVert_p\le n^{1/p}\lVert x\rVert_\infty$$, ta giữ một số hạng lớn nhất trong tổng khi lấy cận dưới, rồi chặn từng số hạng bởi $$\lVert x\rVert_\infty^p$$ khi lấy cận trên. Vì $$n^{1/p}\to1$$ nên $$\lVert x\rVert_p\to\lVert x\rVert_\infty$$ khi $$p\to\infty$$. Áp dụng hai cận cho hiệu của hai vectơ, rồi dùng tiêu chuẩn so sánh metric ở trên, ta thấy các metric này cảm sinh cùng một tôpô.

### Hàm bị chặn và chuẩn supremum

Cho $$X\ne\varnothing$$ và gọi $$\mathcal B(X)$$ là không gian vectơ các hàm thực bị chặn trên $$X$$, với phép cộng và phép nhân vô hướng được xác định tại từng điểm. Metric supremum trên không gian này được cho bởi

$$
d_\infty(f,g)=\sup_{x\in X}\lvert f(x)-g(x)\rvert.
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Do hàm bị chặn, $$\lVert f\rVert_\infty=\sup_x\lvert f(x)\rvert$$ hữu hạn. Giá trị này không âm và chỉ bằng 0 khi mọi giá trị $$f(x)$$ đều bằng 0. Để chứng minh tính thuần nhất, đưa hệ số $$\lvert a\rvert$$ ra ngoài phép lấy supremum khi $$a\ne0$$. Khi $$a=0$$, hai vế đều bằng 0. Bất đẳng thức $$\lvert f(x)+g(x)\rvert\le\lVert f\rVert_\infty+\lVert g\rVert_\infty$$ đúng với mọi $$x$$. Lấy supremum hai vế cho ta bất đẳng thức tam giác của chuẩn. Vậy chuẩn này cảm sinh metric đã nêu.

Giả sử $$(f_n)$$ là dãy Cauchy theo metric này. Tại mỗi $$x\in X$$, bất đẳng thức $$\lvert f_m(x)-f_n(x)\rvert\le d_\infty(f_m,f_n)$$ cho thấy $$(f_n(x))$$ là một dãy Cauchy trong đường thẳng thực. Dùng tính đầy đủ của $$\mathbb R$$ để đặt $$f(x)=\lim_n f_n(x)$$. Với $$\varepsilon>0$$, chọn $$N$$ sao cho $$d_\infty(f_m,f_n)<\varepsilon/2$$ với mọi $$m,n\ge N$$. Cố định $$n\ge N$$, áp dụng cận này tại mỗi $$x$$ rồi cho $$m\to\infty$$. Ta được $$\lvert f(x)-f_n(x)\rvert\le\varepsilon/2$$ với mọi $$x$$. Lấy $$\varepsilon=1$$ và $$n=N$$, ta thấy $$\lvert f(x)\rvert\le\lVert f_N\rVert_\infty+1/2$$, nên $$f$$ là hàm bị chặn. Với $$\varepsilon$$ bất kỳ, cùng một ước lượng cho $$d_\infty(f_n,f)\le\varepsilon/2<\varepsilon$$ với mọi $$n\ge N$$. Vậy dãy hội tụ trong $$\mathcal B(X)$$. Đây cũng là sự hội tụ đều vì cùng một chỉ số dùng được cho mọi $$x$$.

</details>

### Tích hữu hạn

Cho $$(E_i,d_i)$$ là các không gian metric với $$1\le i\le n$$. Trên $$E_1\times\cdots\times E_n$$, dùng một chuẩn $$N$$ trên $$\mathbb R^n$$ đơn điệu trên miền các tọa độ không âm. Cụ thể, $$N(a)\le N(b)$$ nếu $$0\le a_i\le b_i$$ với mọi $$i$$. Các chuẩn $$p$$ ở trên có tính chất này vì tổng và giá trị lớn nhất đều bảo toàn thứ tự. Đặt

$$
D(x,y)=N\bigl(d_1(x_1,y_1),\ldots,d_n(x_n,y_n)\bigr).
$$

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tính không âm suy ra từ tính không âm của chuẩn. Chuẩn bằng 0 kéo theo khoảng cách ở mỗi tọa độ bằng 0, tức là hai điểm trong không gian tích trùng nhau. Tính đối xứng suy ra từ tính đối xứng ở từng tọa độ. Để chứng minh bất đẳng thức tam giác, đặt $$a_i=d_i(x_i,y_i)$$, $$b_i=d_i(y_i,z_i)$$ và $$c_i=d_i(x_i,z_i)$$. Ta có $$0\le c_i\le a_i+b_i$$ với mọi $$i$$. Tính đơn điệu cho $$N(c)\le N(a+b)$$, còn bất đẳng thức tam giác của chuẩn cho $$N(a+b)\le N(a)+N(b)$$. Kết hợp hai bất đẳng thức, ta được kết quả cần chứng minh.

Để thấy vì sao cần tính đơn điệu, xét $$N(a,b)=\lvert a-b\rvert+\tfrac12\lvert b\rvert$$. Đây là một chuẩn vì nó là chuẩn tổng áp dụng cho ảnh qua phép biến đổi tuyến tính khả nghịch $$(a,b)\mapsto(a-b,b/2)$$. Trên $$\mathbb R\times\mathbb R$$ với khoảng cách thông thường ở từng tọa độ, lấy $$x=(0,0)$$, $$y=(1,1)$$ và $$z=(2,0)$$. Hai chặng qua điểm giữa đều có vectơ khoảng cách theo tọa độ bằng $$(1,1)$$, nên $$D(x,y)=D(y,z)=1/2$$. Trong khi đó, $$D(x,z)=N(2,0)=2$$, do đó bất đẳng thức tam giác không thỏa mãn.

</details>

Với metric cực đại, $$B_D(x,r)=\prod_i B_{d_i}(x_i,r)$$ vì giá trị lớn nhất nhỏ hơn $$r$$ nếu và chỉ nếu khoảng cách ở mọi tọa độ đều nhỏ hơn $$r$$. Ngược lại, tích các dạng cầu tâm $$x_i$$ với những bán kính khác nhau chứa dạng cầu của metric cực đại có bán kính bằng giá trị nhỏ nhất trong số các bán kính đó. Vì vậy, metric này cảm sinh tôpô tích hữu hạn thông thường, có cơ sở gồm các tích của những tập mở trong từng không gian thành phần.

### Khoảng cách trên đồ thị và metric rời rạc

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên tập đỉnh của một đồ thị vô hướng liên thông, định nghĩa $$d(x,y)$$ là độ dài nhỏ nhất của một hành trình nối $$x$$ và $$y$$. Độ dài là số cạnh đi qua và một cạnh có thể được đi qua nhiều lần. Tính liên thông bảo đảm có ít nhất một hành trình hữu hạn, và một tập số nguyên không âm khác rỗng luôn có phần tử nhỏ nhất. Hành trình có độ dài 0 bắt đầu và kết thúc tại cùng một đỉnh. Vậy $$d(x,y)=0$$ nếu và chỉ nếu $$x=y$$. Đảo chiều hành trình giữ nguyên độ dài, nên khoảng cách theo hai chiều bằng nhau. Để chứng minh bất đẳng thức tam giác, ghép một hành trình ngắn nhất từ $$x$$ đến $$y$$ với một hành trình ngắn nhất từ $$y$$ đến $$z$$. Hành trình thu được có độ dài $$d(x,y)+d(y,z)$$, nên độ dài nhỏ nhất từ $$x$$ đến $$z$$ không vượt quá giá trị này.

</details>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Metric rời rạc** trên $$E$$ được xác định bởi $$d(x,y)=0$$ khi $$x=y$$ và $$d(x,y)=1$$ khi hai điểm phân biệt. Đây là khoảng cách trên đồ thị đầy đủ, nơi mỗi cặp đỉnh phân biệt đều kề nhau. Tính đối xứng và điều kiện khoảng cách bằng 0 suy ra ngay từ định nghĩa. Nếu $$x=z$$ thì bất đẳng thức tam giác đúng vì khoảng cách không âm. Nếu $$x\ne z$$ thì ít nhất một trong hai điều kiện $$x\ne y$$ hoặc $$y\ne z$$ đúng, nên $$d(x,y)+d(y,z)\ge1=d(x,z)$$.

Tổng quát hơn, giả sử một metric thỏa mãn $$d(x,y)\ge c>0$$ với mọi cặp điểm phân biệt $$x,y$$. Khi đó $$B(x,c)=\{x\}$$ vì dạng cầu mở dùng bất đẳng thức nghiêm ngặt. Mỗi tập một phần tử đều mở, nên mọi tập con cũng mở vì là hợp của các tập một phần tử. Phần bù của mỗi tập con cũng mở, nên mọi tập con đều đóng. Ta gọi tôpô này là **tôpô rời rạc**. Đặc biệt, trên một không gian mẫu đếm được với metric rời rạc, mọi tập con đều đo được Borel vì $$\sigma-\text{algebra}$$ Borel chứa mọi tập mở. -->

<!-- </details> -->

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
