---
title: "Nền tảng – Không gian đo được"
slug: measurable-space
topics: [probability]
order: 30
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Không gian mẫu (sample space) $$\Omega$$ gồm các kết quả có thể xảy ra của một phép thử. Để gán xác suất, ta còn phải chọn những tập kết quả nào được xem là biến cố. Chẳng hạn, khi tung đồng xu hai lần, ta có thể ghi lại thứ tự hai mặt hoặc chỉ đếm số lần xuất hiện mặt ngửa. Ký hiệu $$H$$ là mặt ngửa và $$T$$ là mặt sấp. Nếu chỉ đếm số mặt ngửa thì $$HT$$ và $$TH$$ cho cùng một quan sát. Một $$\sigma-\text{algebra}$$ mô tả những biến cố có thể xác định từ thông tin đã ghi lại.

Trong bài [Không gian tôpô]({{ '/vi/writing/probability/topo-space/' | relative_url }}), ta dùng các tập mở (open set) để mô tả lân cận (neighborhood). Trong bài này, các tập đo được (measurable set) biểu diễn biến cố. Phần bù biểu diễn việc một biến cố không xảy ra, còn hợp đếm được biểu diễn việc ít nhất một biến cố trong dãy xảy ra. Ta muốn kết quả của các phép toán này vẫn là biến cố.

Trong bài này, ta quy ước $$\mathbb N=\{1,2,\ldots\}$$. Ký hiệu $$\mathcal P(E)$$ là tập lũy thừa (power set) của $$E$$, tức là tập tất cả các tập con của nó. Với $$A\subseteq E$$, viết $$A^c=E\setminus A$$.

## Đại số và $$\sigma-\text{algebra}$$ {#algebras-and-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đại số tập hợp)</p>

Họ khác rỗng $$\mathcal A\subseteq\mathcal P(E)$$ là một **đại số tập hợp** (algebra of sets) nếu nó đóng đối với phép lấy phần bù và phép hợp hai tập.

$$
A\in\mathcal A\ \Longrightarrow\ A^c\in\mathcal A,
\qquad
A,B\in\mathcal A\ \Longrightarrow\ A\cup B\in\mathcal A.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phép toán hữu hạn trong đại số)</p>

Cho $$\mathcal A$$ là một đại số trên $$E$$. Với $$A,B\in\mathcal A$$ và $$A_1,\ldots,A_n\in\mathcal A$$, trong đó $$n\ge1$$, ta có các tính chất sau.

1. **Tập rỗng (empty set) và toàn bộ không gian.** $$\varnothing\in\mathcal A$$ và $$E\in\mathcal A$$.
2. **Phần bù (complement).** $$A^c=E\setminus A\in\mathcal A$$.
3. **Hợp hữu hạn (finite union).** $$\displaystyle\bigcup_{i=1}^{n}A_i\in\mathcal A$$.
4. **Giao hữu hạn (finite intersection).** $$\displaystyle\bigcap_{i=1}^{n}A_i\in\mathcal A$$.
5. **Hiệu hai tập hợp (set difference).** $$A\setminus B=\{x\in A:x\notin B\}\in\mathcal A$$.
6. **Hiệu đối xứng (symmetric difference).** $$A\triangle B\equiv(A\setminus B)\cup(B\setminus A)\in\mathcal A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$\mathcal A$$ khác rỗng, chọn $$A\in\mathcal A$$. Lấy phần bù rồi lấy hợp, ta lần lượt được $$A^c\in\mathcal A$$ và $$A\cup A^c=E\in\mathcal A$$. Lấy phần bù của $$E$$, ta được $$\varnothing\in\mathcal A$$. Toàn bộ không gian là giao của họ rỗng, còn tập rỗng là hợp của họ rỗng.

Tiên đề đóng đối với phần bù cho $$E\setminus A=A^c\in\mathcal A$$.

Đặt $$U_k=\bigcup_{i=1}^{k}A_i$$. Ta có $$U_1=A_1\in\mathcal A$$. Nếu $$U_k\in\mathcal A$$ với một $$k<n$$ thì tính đóng đối với phép hợp hai tập cho $$U_{k+1}=U_k\cup A_{k+1}\in\mathcal A$$. Theo quy nạp, ta có $$U_n\in\mathcal A$$.

Mỗi $$A_i^c$$ thuộc $$\mathcal A$$, nên theo tính đóng đối với hợp hữu hạn, $$\bigcup_{i=1}^{n}A_i^c\in\mathcal A$$. Lấy phần bù và áp dụng định luật De Morgan, ta được

$$
\bigcap_{i=1}^{n}A_i=\left(\bigcup_{i=1}^{n}A_i^c\right)^c\in\mathcal A.
$$

Vì $$B^c$$ thuộc $$\mathcal A$$ và đại số đóng đối với giao hữu hạn, ta có $$A\setminus B=A\cap B^c\in\mathcal A$$.

Tính đóng đối với phép lấy hiệu cho ta $$A\setminus B\in\mathcal A$$ và $$B\setminus A\in\mathcal A$$. Hợp của hai tập này là $$A\triangle B$$, nên cũng thuộc $$\mathcal A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma-\text{algebra}\))</p>

Một họ $$\mathcal F\subseteq\mathcal P(E)$$ là một **$$\sigma-\text{algebra}$$** nếu

1. $$E\in\mathcal F$$.
2. $$A\in\mathcal F\ \Longrightarrow\ A^c\in\mathcal F$$.
3. **Hợp đếm được (countable union), hay $$\sigma$$-hợp.** $$\bigl(\forall n\in\mathbb N,\ A_n\in\mathcal F\bigr)\ \Longrightarrow\ \displaystyle\bigcup_{n=1}^{\infty}A_n\in\mathcal F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian đo được và tập đo được)</p>

Một **không gian đo được** (measurable space) là một cặp $$(E,\mathcal F)$$, trong đó $$E$$ là một tập và $$\sigma-\text{algebra}$$ $$\mathcal F$$ xác định trên tập đó. Tập con $$A\subseteq E$$ gọi là **đo được** (measurable) đối với $$\mathcal F$$ nếu $$A\in\mathcal F$$. Khi tập nền là không gian mẫu $$\Omega$$, các tập đo được được gọi là **biến cố** (event).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giao đếm được và cách rời hóa một họ tập)</p>

Mọi $$\sigma-\text{algebra}$$ đều là một đại số tập hợp và đóng đối với giao đếm được. Với mỗi dãy tập $$A_n\in\mathcal F$$, tồn tại các tập $$D_n\in\mathcal F$$ đôi một rời nhau sao cho $$\bigcup_n D_n=\bigcup_n A_n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tập rỗng thuộc $$\mathcal F$$ vì nó bằng $$E^c$$. Bổ sung các tập rỗng vào một họ hữu hạn, ta có thể viết hợp hữu hạn thành một hợp đếm được. Vì vậy, $$\mathcal F$$ là một đại số tập hợp.

Với một họ đếm được, mỗi phần bù $$A_n^c$$ thuộc $$\mathcal F$$. Lấy hợp rồi lấy phần bù, ta được

$$
\bigcap_{n=1}^{\infty}A_n
=\left(\bigcup_{n=1}^{\infty}A_n^c\right)^c\in\mathcal F.
$$

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus\bigcup_{k<n}A_k$$ khi $$n\ge2$$. Theo các tính chất của đại số tập hợp, mỗi $$D_n$$ đều đo được. Nếu $$m<n$$ thì $$D_m\subseteq A_m$$, còn $$D_n$$ không giao với $$A_m$$, nên hai tập này rời nhau. Mỗi điểm trong hợp ban đầu thuộc $$D_n$$ ứng với chỉ số nhỏ nhất $$n$$ mà điểm đó thuộc $$A_n$$. Chiều bao hàm còn lại suy ra từ $$D_n\subseteq A_n$$.

</details>

$$\sigma-\text{algebra}$$ nhỏ nhất trên $$E$$ là $$\{\varnothing,E\}$$, còn lớn nhất là $$\mathcal P(E)$$. Có thể kiểm tra trực tiếp rằng cả hai đều thỏa mãn các tiên đề. Nếu một đại số chỉ có hữu hạn phần tử thì nó cũng là một $$\sigma-\text{algebra}$$. Thật vậy, mỗi dãy chỉ có hữu hạn tập phân biệt, nên hợp của cả dãy bằng một hợp hữu hạn.

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về đại số các tập hữu hạn hoặc có phần bù hữu hạn</summary>

Trên $$\mathbb N$$, gọi $$\mathcal A$$ là họ gồm các tập hữu hạn và các tập có phần bù hữu hạn. Phép lấy phần bù hoán đổi hai loại tập này. Hợp của hai tập hữu hạn vẫn hữu hạn. Nếu ít nhất một trong hai tập có phần bù hữu hạn thì phần bù của hợp nằm trong phần bù hữu hạn ấy, nên cũng hữu hạn. Vậy $$\mathcal A$$ là một đại số tập hợp.

Mỗi tập một phần tử (singleton) $$\{2n\}$$ thuộc $$\mathcal A$$. Hợp đếm được của chúng là tập các số nguyên dương chẵn. Cả hợp lẫn phần bù của nó đều vô hạn, nên hợp không thuộc $$\mathcal A$$. Do đó đại số này không phải là một $$\sigma-\text{algebra}$$.

</details>

## $$\sigma-\text{algebra}$$ sinh bởi các tập hợp và thông tin quan sát {#generated-sigma-algebras-and-observation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma-\text{algebra}\) sinh bởi một họ tập)</p>

Với một họ tập $$\mathcal C\subseteq\mathcal P(E)$$ bất kỳ, **$$\sigma-\text{algebra}$$ sinh bởi** $$\mathcal C$$ (generated sigma-algebra) được định nghĩa là

$$
\sigma(\mathcal C)
=\bigcap\{\mathcal F\subseteq\mathcal P(E)\mid
  \mathcal F\text{ là một }\sigma-\text{algebra}\text{ trên }E,\ \mathcal C\subseteq\mathcal F\}.
$$

Một $$\sigma-\text{algebra}$$ **có họ sinh đếm được** (countably generated) nếu nó bằng $$\sigma(\mathcal C)$$ với một họ đếm được $$\mathcal C$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính nhỏ nhất)</p>

Giao của các $$\sigma-\text{algebra}$$ trên cùng một tập vẫn là một $$\sigma-\text{algebra}$$, kể cả khi họ lấy giao có vô số $$\sigma-\text{algebra}$$. Vì vậy, $$\sigma(\mathcal C)$$ là $$\sigma-\text{algebra}$$ nhỏ nhất chứa $$\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong một giao của các $$\sigma-\text{algebra}$$, $$E$$ thuộc mọi họ. Nếu $$A$$ thuộc mọi họ thì $$A^c$$ cũng vậy. Nếu mỗi $$A_n$$ thuộc mọi họ thì $$\bigcup_n A_n$$ cũng thuộc mọi họ. Do đó, giao thỏa mãn cả ba tiên đề. Tập lũy thừa là một trong các họ được lấy giao khi định nghĩa $$\sigma(\mathcal C)$$, nên họ lấy giao khác rỗng. Giao này chứa $$\mathcal C$$ và nằm trong mọi $$\sigma-\text{algebra}$$ chứa $$\mathcal C$$, nên nó là họ nhỏ nhất cần tìm.

</details>

Ta có thể dùng tính nhỏ nhất để so sánh các họ sinh. Nếu $$\mathcal C\subseteq\sigma(\mathcal D)$$ thì $$\sigma(\mathcal C)\subseteq\sigma(\mathcal D)$$. Để chứng minh hai $$\sigma-\text{algebra}$$ bằng nhau, chỉ cần kiểm tra các phần tử sinh của mỗi bên đều thuộc $$\sigma-\text{algebra}$$ ở bên kia.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma-\text{algebra}\) sinh bởi các phân hoạch đếm được)</p>

Cho $$(C_i)_{i\in I}$$ là một phân hoạch hữu hạn hoặc vô hạn đếm được của $$E$$ thành các ô khác rỗng. Khi đó

$$
\sigma(\{C_i:i\in I\})
=\left\{\bigcup_{i\in J}C_i\ \middle|\ J\subseteq I\right\}.
$$

Đặc biệt, một phân hoạch có $$n$$ ô khác rỗng sinh ra đúng $$2^n$$ tập đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Họ ở vế phải chứa $$E$$ vì ta có thể lấy hợp của tất cả các ô. Vì các ô đôi một rời nhau và phủ $$E$$, phần bù của một hợp các ô là hợp của những ô còn lại.

Hợp đếm được của các phần tử trong họ này vẫn là hợp của các ô. Vậy họ này là một $$\sigma-\text{algebra}$$ chứa từng ô, nên nó chứa $$\sigma-\text{algebra}$$ do phân hoạch sinh ra.

Ngược lại, mọi họ con của phân hoạch đều đếm được, nên hợp của các ô đã chọn thuộc $$\sigma-\text{algebra}$$ do phân hoạch sinh ra. Hai cách chọn khác nhau cho hai hợp khác nhau vì các ô khác rỗng và đôi một rời nhau. Một phân hoạch hữu hạn có $$n$$ ô cho $$2^n$$ cách chọn.

</details>

Với một biến cố $$A\subseteq E$$, hai tập $$A$$ và $$A^c$$ cho $$\sigma(\{A\})=\{\varnothing,A,A^c,E\}$$. Nếu có tập trùng nhau, ta chỉ tính một lần. Với các biến cố $$A_1,\ldots,A_n$$, những tập khác rỗng có dạng

$$
C_\varepsilon=\bigcap_{i=1}^n A_i^{\varepsilon_i},
\qquad
\varepsilon\in\{0,1\}^n,\quad A_i^1=A_i,\quad A_i^0=A_i^c
$$

tạo thành một phân hoạch. Mỗi điểm thuộc đúng một ô, tùy theo nó có thuộc từng biến cố hay không. Mỗi ô thuộc $$\sigma(\{A_1,\ldots,A_n\})$$ vì được tạo bằng các phép giao hữu hạn và lấy phần bù. Mỗi $$A_i$$ là hợp của các ô có bit thứ $$i$$ bằng $$1$$. Theo quy tắc so sánh họ sinh, các biến cố ban đầu và phân hoạch sinh ra cùng một $$\sigma-\text{algebra}$$. Nếu cả $$2^n$$ mẫu đều xuất hiện thì $$\sigma-\text{algebra}$$ có $$2^{2^n}$$ phần tử.

Trong ví dụ tung đồng xu hai lần, nếu chỉ ghi số mặt ngửa thì ta có ba ô $$\{TT\}$$, $$\{HT,TH\}$$ và $$\{HH\}$$. Có tất cả tám biến cố. Biến cố “có đúng một mặt ngửa” là một ô. Biến cố “lần tung đầu ra mặt ngửa” chứa $$HT$$ nhưng không chứa $$TH$$, nên nằm ngoài $$\sigma-\text{algebra}$$ này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự phụ thuộc vào một họ con đếm được của các phần tử sinh)</p>

Nếu $$A\in\sigma(\mathcal C)$$ thì $$A\in\sigma(\mathcal C_0)$$ với một họ con đếm được $$\mathcal C_0\subseteq\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gọi $$\mathcal H$$ là họ các tập thuộc $$\sigma(\mathcal C_0)$$ với một họ con đếm được của họ sinh ban đầu. Họ này chứa $$E$$ vì ta có thể chọn họ con rỗng. Nếu $$A$$ thuộc $$\sigma(\mathcal C_0)$$ thì $$A^c$$ cũng thuộc cùng $$\sigma-\text{algebra}$$ đó.

Với mỗi $$A_n\in\mathcal H$$, chọn một họ con đếm được $$\mathcal C_n$$ sao cho $$A_n\in\sigma(\mathcal C_n)$$. Hợp $$\mathcal C_*=\bigcup_n\mathcal C_n$$ là một họ đếm được. Theo quy tắc so sánh họ sinh, mỗi $$A_n$$ thuộc $$\sigma(\mathcal C_*)$$, nên hợp của chúng cũng thuộc họ đó. Vậy $$\mathcal H$$ là một $$\sigma-\text{algebra}$$.

Họ $$\mathcal H$$ chứa mọi phần tử sinh, vì mỗi phần tử sinh thuộc $$\sigma-\text{algebra}$$ do chính nó sinh ra. Do đó $$\sigma(\mathcal C)\subseteq\mathcal H$$. Chiều ngược lại suy ra từ $$\sigma(\mathcal C_0)\subseteq\sigma(\mathcal C)$$ với mỗi $$\mathcal C_0\subseteq\mathcal C$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Một \(\sigma-\text{algebra}\) không thể vô hạn đếm được)</p>

Một $$\sigma-\text{algebra}$$ hoặc hữu hạn hoặc không đếm được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal F$$ vô hạn đếm được. Với mỗi $$x\in E$$, đặt $$C_x=\bigcap\{A\in\mathcal F:x\in A\}$$. Giao này thuộc $$\mathcal F$$ vì họ lấy giao đếm được. Tập thu được chứa $$x$$ và nằm trong mọi tập đo được chứa $$x$$.

Nếu $$C_x\cap C_y\ne\varnothing$$ và $$x\notin C_y$$, tập đo được $$C_x\setminus C_y$$ là một tập con thực sự của $$C_x$$ chứa $$x$$, mâu thuẫn với cách định nghĩa $$C_x$$. Do đó $$x\in C_y$$ và $$C_x\subseteq C_y$$. Đổi vai trò của $$x,y$$ cho ta đẳng thức. Vậy các tập phân biệt $$C_x$$ tạo thành một phân hoạch. Mọi tập đo được là hợp của các ô vì mỗi khi tập chứa $$x$$ thì nó cũng chứa $$C_x$$.

Nếu phân hoạch hữu hạn thì chỉ có hữu hạn hợp. Nếu phân hoạch vô hạn thì nó vô hạn đếm được, vì mọi ô đều thuộc $$\mathcal F$$. Khi ấy, hợp của mọi họ con gồm các ô đều đo được, và hai họ con khác nhau cho hai hợp khác nhau. Do đó có không đếm được tập đo được. Cả hai trường hợp đều mâu thuẫn với giả thiết.

</details>

<!-- ### Dấu vết và \(\sigma-\text{algebra}\) các tập đếm được hoặc có phần bù đếm được {#trace-and-countablecocountable-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Dấu vết của một \(\sigma-\text{algebra}\))</p>

Với $$R\subseteq E$$, **dấu vết** của $$\mathcal F$$ trên $$R$$ là họ tập

$$
\mathcal F_R=\{R\cap A\mid A\in\mathcal F\}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Họ dấu vết chứa $$R$$ vì $$R=R\cap E$$. Nếu $$B=R\cap A$$ thì phần bù của nó trong $$R$$ là $$R\setminus B=R\cap A^c$$. Nếu $$B_n=R\cap A_n$$ với mọi $$n$$ thì $$\bigcup_n B_n=R\cap\bigcup_n A_n$$. Vậy dấu vết là một $$\sigma-\text{algebra}$$ trên $$R$$. Nếu $$R\in\mathcal F$$, mọi dấu vết đều thuộc $$\mathcal F$$ vì họ này đóng đối với phép giao. Ngược lại, mỗi $$B\in\mathcal F$$ với $$B\subseteq R$$ là dấu vết của chính nó. Do đó, trong trường hợp này, $$\mathcal F_R=\{B\in\mathcal F:B\subseteq R\}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma-\text{algebra}\) sinh bởi các tập một phần tử)</p>

Với tập $$E$$ bất kỳ, $$\sigma-\text{algebra}$$ sinh bởi mọi tập một phần tử là **$$\sigma-\text{algebra}$$ các tập đếm được hoặc có phần bù đếm được**.

$$
\mathcal C_E=\{A\subseteq E\mid A\text{ đếm được hoặc }A^c\text{ đếm được}\}.
$$

Ở đây và trong phần tiếp theo, “đếm được” bao gồm cả trường hợp hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Họ tập này chứa $$E$$ và đóng đối với phép lấy phần bù. Hợp đếm được của các tập đếm được vẫn đếm được. Nếu một thành viên có phần bù đếm được thì phần bù của hợp nằm trong phần bù ấy, nên cũng đếm được. Vậy đây là một $$\sigma-\text{algebra}$$ chứa mọi tập một phần tử. Ngược lại, bất kỳ $$\sigma-\text{algebra}$$ nào chứa mọi tập một phần tử cũng chứa mọi tập đếm được vì chúng là các hợp đếm được. Lấy phần bù, ta được cả những tập có phần bù đếm được. Hai họ vì thế bằng nhau.

</details> -->

## $$\sigma-\text{algebra}$$ Borel {#borel-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma-\text{algebra}\) Borel)</p>

Với không gian tôpô (topological space) $$(E,\mathcal T)$$, **$$\sigma-\text{algebra}$$ Borel** (Borel sigma-algebra) của nó là $$\mathcal B(E)=\sigma(\mathcal T)$$. Mỗi phần tử của $$\mathcal B(E)$$ được gọi là một **tập Borel** (Borel set).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tập Borel và cơ sở đếm được)</p>

1. Mọi tập mở và tập đóng (closed set) đều là tập Borel. Giao đếm được của các tập mở, gọi là tập $$G_\delta$$, và hợp đếm được của các tập đóng, gọi là tập $$F_\sigma$$, cũng là các tập Borel.
2. Trong không gian Hausdorff (Hausdorff space), mọi tập một phần tử và mọi tập con đếm được đều là tập Borel.
3. Nếu $$\mathcal U$$ là một cơ sở đếm được (countable basis) của $$E$$, thì $$\mathcal B(E)=\sigma(\mathcal U)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tập mở thuộc họ sinh, còn mỗi tập đóng là phần bù của một tập mở. Tính đóng đối với giao và hợp đếm được cho hai kết quả còn lại trong mục 1.

Trong không gian Hausdorff, mọi tập một phần tử đều đóng. Mỗi tập con đếm được là hợp đếm được của những tập một phần tử. Xem [Các tiên đề tách]({{ '/vi/writing/probability/topo-space/#separation-properties' | relative_url }}) trong bài Không gian tôpô.

Vì mọi phần tử cơ sở đều mở, ta có $$\sigma(\mathcal U)\subseteq\mathcal B(E)$$. Ngược lại, mỗi tập mở là hợp của một họ con của $$\mathcal U$$. Do cơ sở đếm được, hợp này là hợp đếm được, nên mỗi tập mở thuộc $$\sigma(\mathcal U)$$. Tính nhỏ nhất của $$\sigma-\text{algebra}$$ Borel cho chiều bao hàm còn lại.

</details>

Với tôpô rời rạc (discrete topology), mọi tập con đều mở, nên $$\mathcal B(E)=\mathcal P(E)$$. Với tôpô không phân biệt (indiscrete topology), họ các tập mở đã tạo thành một $$\sigma-\text{algebra}$$, nên $$\mathcal B(E)=\{\varnothing,E\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma-\text{algebra}\) Borel của không gian con)</p>

Khi trang bị cho $$R\subseteq E$$ tôpô con (subspace topology), ta có

$$
\mathcal B(R)=\{R\cap A\mid A\in\mathcal B(E)\}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Họ ở vế phải là dấu vết (trace) của $$\sigma-\text{algebra}$$ $$\mathcal B(E)$$. Họ này chứa mọi tập mở tương đối vì chúng có dạng $$R\cap U$$ với $$U$$ mở trong $$E$$. Do đó, nó chứa $$\mathcal B(R)$$. Ngược lại, các tập $$A\subseteq E$$ thỏa mãn $$R\cap A\in\mathcal B(R)$$ tạo thành một $$\sigma-\text{algebra}$$ trên $$E$$. Thật vậy, lấy giao với $$R$$ biến phần bù trong không gian ban đầu thành phần bù tương đối và bảo toàn hợp đếm được. Họ ấy chứa mọi tập mở trong không gian ban đầu, nên chứa $$\mathcal B(E)$$. Vậy dấu vết của mọi tập Borel trong $$E$$ đều thuộc $$\mathcal B(R)$$.

</details>

### Các họ sinh của $$\sigma-\text{algebra}$$ Borel trên đường thẳng thực {#generators-of-the-borel-sets-on-the-real-line}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các họ khoảng và tia sinh ra tập Borel)</p>

Mỗi họ dưới đây đều sinh ra $$\mathcal B(\mathbb R)$$ ứng với tôpô thông thường.

1. Các khoảng mở bị chặn $$(a,b)$$.
2. Các khoảng nửa mở $$(a,b]$$ với $$a<b$$.
3. Các tia trái đóng $$(-\infty,b]$$.

Mỗi họ vẫn sinh ra $$\mathcal B(\mathbb R)$$ nếu chỉ lấy các đầu mút hữu hạn là số hữu tỉ.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các khoảng mở có đầu mút hữu tỉ tạo thành một cơ sở đếm được. Theo định lý về cơ sở đếm được, họ này sinh ra $$\mathcal B(\mathbb R)$$. Cho phép thêm các đầu mút thực chỉ bổ sung những tập vốn đã mở, nên $$\sigma-\text{algebra}$$ sinh ra vẫn như cũ.

Mỗi khoảng nửa mở là tập Borel vì $$(a,b]=(a,\infty)\cap(-\infty,b]$$. Với hai số hữu tỉ $$a<b$$, ta biểu diễn khoảng mở tương ứng dưới dạng

$$
(a,b)=\bigcup_{\substack{n\ge1\\b-1/n>a}}(a,b-1/n].
$$

Mỗi khoảng ở vế phải có hai đầu mút hữu tỉ. Do đó, các khoảng nửa mở có đầu mút hữu tỉ cũng sinh ra mọi tập Borel.

Mỗi tia trái $$(-\infty,b]$$ là một tập đóng. Với hai số hữu tỉ $$a<b$$, ta có $$(a,b]=(-\infty,b]\setminus(-\infty,a]$$. Vậy $$\sigma-\text{algebra}$$ sinh bởi các tia trái đóng có đầu mút hữu tỉ chứa mọi khoảng nửa mở có đầu mút hữu tỉ. Điều này cho kết quả cần chứng minh.

</details>

Các tia trái mở $$(-\infty,b)$$ cũng sinh ra các tập Borel. Với số hữu tỉ $$b$$, tia đóng $$(-\infty,b]$$ là giao của các tia mở $$(-\infty,b+1/n)$$ khi chỉ số chạy qua các số tự nhiên dương. Nếu xét tất cả các khoảng làm họ sinh thì ta vẫn thu được cùng một $$\sigma-\text{algebra}$$, vì mọi khoảng đều là tập Borel và các khoảng mở bị chặn đã đủ để sinh ra họ này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phân hoạch nhị phân sinh ra các tập Borel)</p>

Với $$n\ge0$$, đặt $$\mathcal D_n=\{(k2^{-n},(k+1)2^{-n}]:k\in\mathbb Z\}$$ và $$\mathcal F_n=\sigma(\mathcal D_n)$$. Khi đó

$$
\mathcal F_n\subseteq\mathcal F_{n+1},
\qquad
\mathcal B(\mathbb R)=\sigma\left(\bigcup_{n\ge0}\mathcal D_n\right)
=\sigma\left(\bigcup_{n\ge0}\mathcal F_n\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi $$\mathcal D_n$$ là một phân hoạch đếm được. Mỗi ô ở cấp $$n$$ là hợp của hai ô liên tiếp ở cấp $$n+1$$, ngăn nhau bởi trung điểm. Do đó, $$\mathcal D_n\subseteq\mathcal F_{n+1}$$ và $$\mathcal F_n\subseteq\mathcal F_{n+1}$$.

Mỗi ô nhị phân đều là tập Borel. Ngược lại, xét một tập mở $$U$$ và điểm $$x\in U$$. Chọn $$r>0$$ sao cho $$(x-r,x+r)\subseteq U$$, rồi chọn $$n$$ sao cho $$2^{-n}<r$$. Ô thuộc $$\mathcal D_n$$ chứa $$x$$ nằm trọn trong $$(x-r,x+r)$$, vì mọi điểm trong ô đều cách $$x$$ không quá độ dài $$2^{-n}$$ của ô. Vậy $$U$$ là hợp của các ô nhị phân. Vì chỉ có đếm được ô ở tất cả các cấp, hợp này đếm được và thuộc $$\sigma(\bigcup_n\mathcal D_n)$$. Cuối cùng, một $$\sigma-\text{algebra}$$ chứa các ô ở mọi cấp thì chứa từng $$\mathcal F_n$$, còn một $$\sigma-\text{algebra}$$ chứa mọi $$\mathcal F_n$$ thì chứa tất cả các ô.

</details>

## Hàm đo được (measurable function) {#measurable-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đo được)</p>

Một ánh xạ $$f:(E,\mathcal F)\to(S,\mathcal G)$$ là **đo được** nếu

$$
\forall B\in\mathcal G,\qquad
f^{-1}(B)=\{x\in E:f(x)\in B\}\in\mathcal F.
$$

Với hàm nhận giá trị thực, ta dùng $$\mathcal B(\mathbb R)$$ trên tập đích, trừ khi có quy ước khác.

</div>

Một quan sát đo được biến mỗi tập đo được gồm các giá trị quan sát thành một biến cố trong không gian mẫu. Chẳng hạn, với quan sát giá trị thực $$X$$, tập $$\{X\le a\}=X^{-1}((-\infty,a])$$ là một biến cố với mỗi ngưỡng $$a$$. Trên không gian xác suất (probability space), ta có thể gán xác suất cho các biến cố này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kiểm tra tính đo được qua họ sinh)</p>

Nếu $$\mathcal G=\sigma(\mathcal C)$$ thì $$f:(E,\mathcal F)\to(S,\mathcal G)$$ đo được nếu và chỉ nếu $$f^{-1}(C)\in\mathcal F$$ với mọi $$C\in\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chiều thuận suy ra từ $$\mathcal C\subseteq\mathcal G$$. Với chiều ngược lại, đặt $$\mathcal H=\{B\subseteq S:f^{-1}(B)\in\mathcal F\}$$. Khi đó $$S\in\mathcal H$$ vì $$f^{-1}(S)=E$$. Phép lấy ảnh ngược bảo toàn phần bù và hợp đếm được, cụ thể là

$$
f^{-1}(S\setminus B)=E\setminus f^{-1}(B),\qquad
f^{-1}\left(\bigcup_{n=1}^{\infty}B_n\right)=\bigcup_{n=1}^{\infty}f^{-1}(B_n).
$$

Vậy $$\mathcal H$$ là một $$\sigma-\text{algebra}$$. Theo giả thiết, $$\mathcal C$$ nằm trong $$\mathcal H$$, nên $$\sigma(\mathcal C)\subseteq\mathcal H$$. Do đó, mọi tập trong $$\sigma-\text{algebra}$$ trên tập đích đều có ảnh ngược đo được.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tiêu chuẩn ngưỡng cho hàm giá trị thực)</p>

Với $$f:E\to\mathbb R$$, ta có

$$
f\text{ đo được}
\quad\Longleftrightarrow\quad
\forall q\in\mathbb Q,\ \{x\in E:f(x)\le q\}\in\mathcal F.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tia trái đóng có đầu mút hữu tỉ sinh ra $$\mathcal B(\mathbb R)$$. Ảnh ngược của chúng qua $$f$$ chính là các tập ngưỡng đã nêu, nên ta áp dụng được tiêu chuẩn kiểm tra qua họ sinh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục, hợp thành và lựa chọn \(\sigma-\text{algebra}\))</p>

1. Ánh xạ liên tục là đo được khi miền xác định và tập đích được trang bị các $$\sigma-\text{algebra}$$ Borel tương ứng.
2. Hợp thành của các ánh xạ đo được (measurable map) là ánh xạ đo được.
3. Nếu một ánh xạ đo được đối với một cặp $$\sigma-\text{algebra}$$, thì nó vẫn đo được khi mở rộng $$\sigma-\text{algebra}$$ trên miền xác định hoặc thu hẹp $$\sigma-\text{algebra}$$ trên tập đích.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ảnh ngược của một tập mở qua ánh xạ liên tục là tập mở, nên là tập Borel trong miền xác định. Vì các tập mở sinh ra $$\sigma-\text{algebra}$$ Borel của tập đích, ta áp dụng tiêu chuẩn kiểm tra qua họ sinh.

Cho hai ánh xạ đo được $$f:E\to S$$ và $$g:S\to T$$. Nếu $$B\subseteq T$$ là một tập đo được thì ảnh ngược qua $$g$$ đo được trong $$S$$. Lấy tiếp ảnh ngược qua $$f$$, ta được một tập đo được trong $$E$$, chính là $$(g\circ f)^{-1}(B)$$.

Khi thu hẹp $$\sigma-\text{algebra}$$ trên tập đích, ta chỉ cần kiểm tra ảnh ngược của những tập đã đo được ở tập đích trước đó. Khi mở rộng $$\sigma-\text{algebra}$$ trên miền xác định, mọi ảnh ngược từng đo được vẫn đo được.

</details>

Mọi ánh xạ từ một không gian mang $$\sigma-\text{algebra}$$ là tập lũy thừa đều đo được, vì mọi tập con của miền xác định đều đo được. Mọi ánh xạ vào một không gian mang $$\sigma-\text{algebra}$$ tầm thường cũng đo được, vì các ảnh ngược cần kiểm tra chỉ là $$\varnothing$$ và toàn bộ miền xác định. Với $$A\subseteq E$$, hàm chỉ báo $$\mathbf 1_A$$ đo được nếu và chỉ nếu $$A\in\mathcal F$$. Chiều thuận suy ra bằng cách lấy ảnh ngược của tập Borel $$\{1\}$$. Với chiều ngược lại, mỗi ảnh ngược qua hàm chỉ báo là một trong các tập $$\varnothing,A,A^c,E$$, tùy theo tập đích đang xét có chứa $$0$$, $$1$$ hay cả hai.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma-\text{algebra}\) sinh bởi một ánh xạ)</p>

Cho một tập $$E$$, một không gian đo được $$(S,\mathcal G)$$ và một ánh xạ bất kỳ $$f:E\to S$$. Đặt

$$
\sigma(f)=\{f^{-1}(B)\mid B\in\mathcal G\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma-\text{algebra}\) nhỏ nhất để các quan sát đo được)</p>

Họ $$\sigma(f)$$ là $$\sigma-\text{algebra}$$ nhỏ nhất trên $$E$$ sao cho $$f$$ đo được. Với một họ ánh xạ $$f_i:E\to(S_i,\mathcal G_i)$$, $$\sigma-\text{algebra}$$ nhỏ nhất để mỗi $$f_i$$ đo được là

$$
\sigma(f_i:i\in I)
=\sigma\bigl(\{f_i^{-1}(B)\mid i\in I,\ B\in\mathcal G_i\}\bigr).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xét một ánh xạ. Ta có $$f^{-1}(S)=E$$. Phép lấy ảnh ngược bảo toàn phần bù và hợp đếm được, nên phần bù hay hợp đếm được của các phần tử của $$\sigma(f)$$ vẫn là ảnh ngược của một phần tử của $$\mathcal G$$. Vì vậy, $$\sigma(f)$$ là một $$\sigma-\text{algebra}$$, và $$f$$ đo được đối với họ này. Mọi $$\sigma-\text{algebra}$$ khác khiến $$f$$ đo được đều phải chứa các ảnh ngược ấy.

Với một họ ánh xạ, $$\sigma-\text{algebra}$$ trên miền xác định phải chứa các ảnh ngược tương ứng với mọi chỉ số. Do đó, $$\sigma-\text{algebra}$$ sinh bởi tất cả các ảnh ngược này làm cho mỗi ánh xạ đo được và nằm trong mọi $$\sigma-\text{algebra}$$ có cùng tính chất.

</details>

Trong ví dụ tung đồng xu hai lần, gọi $$X$$ là số mặt ngửa. Ba ảnh ngược $$X^{-1}(\{0\})$$, $$X^{-1}(\{1\})$$ và $$X^{-1}(\{2\})$$ là ba ô của phân hoạch. Ảnh ngược của mỗi tập Borel trong $$\mathbb R$$ là hợp của một số ô. Ngược lại, mỗi hợp như vậy là ảnh ngược của một tập hữu hạn gồm các giá trị quan sát được. Do đó, $$\sigma(X)$$ chính là $$\sigma-\text{algebra}$$ gồm tám biến cố đã mô tả ở trên.

## Không gian đo được tích (product measurable space) {#product-measurable-spaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma-\text{algebra}\) tích)</p>

Với hai không gian đo được $$(E,\mathcal F)$$ và $$(S,\mathcal G)$$, **$$\sigma-\text{algebra}$$ tích** (product sigma-algebra) trên $$E\times S$$ được định nghĩa bởi

$$
\mathcal F\otimes\mathcal G
=\sigma\bigl(\{A\times B:A\in\mathcal F,\ B\in\mathcal G\}\bigr).
$$

Họ sinh gồm các hình chữ nhật đo được. $$\sigma-\text{algebra}$$ tích còn chứa các tập thu được từ những hình chữ nhật đó bằng phép lấy phần bù và hợp đếm được.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép chiếu và hàm tọa độ)</p>

Đặt $$p_1(x,y)=x$$ và $$p_2(x,y)=y$$. Khi đó

$$
\mathcal F\otimes\mathcal G=\sigma(p_1,p_2).
$$

Ánh xạ $$h=(h_1,h_2)$$ từ một không gian đo được vào tích $$E\times S$$ là đo được đối với $$\mathcal F\otimes\mathcal G$$ nếu và chỉ nếu cả hai hàm tọa độ đều đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ảnh ngược qua hai phép chiếu, $$p_1^{-1}(A)=A\times S$$ và $$p_2^{-1}(B)=E\times B$$, là các hình chữ nhật đo được với $$A\in\mathcal F$$ và $$B\in\mathcal G$$. Vì vậy, hai phép chiếu đều đo được, nên $$\sigma(p_1,p_2)\subseteq\mathcal F\otimes\mathcal G$$.

Mỗi hình chữ nhật trong họ sinh có dạng $$A\times B=p_1^{-1}(A)\cap p_2^{-1}(B)$$. Các giao này thuộc $$\sigma(p_1,p_2)$$, cho chiều bao hàm ngược lại.

Nếu $$h$$ đo được thì $$h_1=p_1\circ h$$ và $$h_2=p_2\circ h$$ cũng đo được vì chúng là hợp thành với các phép chiếu. Ngược lại, nếu cả hai hàm tọa độ đều đo được thì $$h^{-1}(A\times B)=h_1^{-1}(A)\cap h_2^{-1}(B)$$ đo được với mỗi hình chữ nhật trong họ sinh. Theo tiêu chuẩn kiểm tra qua họ sinh, $$h$$ đo được.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích của các họ sinh)</p>

Giả sử $$\mathcal F=\sigma(\mathcal A)$$ và $$\mathcal G=\sigma(\mathcal C)$$. Khi đó

$$
\sigma\bigl(\{A\times C:A\in\mathcal A,\ C\in\mathcal C\}\bigr)
\subseteq\mathcal F\otimes\mathcal G.
$$

Dấu bằng xảy ra nếu $$E\in\mathcal A$$ và $$S\in\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi hình chữ nhật trong họ sinh ở vế trái đều thuộc $$\sigma-\text{algebra}$$ tích, nên có chiều bao hàm đã nêu. Bây giờ, giả sử mỗi họ sinh chứa toàn bộ không gian tương ứng. Khi đó, $$\sigma-\text{algebra}$$ ở vế trái chứa $$A\times S$$ và $$E\times C$$ với mọi $$A\in\mathcal A$$ và $$C\in\mathcal C$$. Đây là các ảnh ngược của những phần tử sinh qua hai phép chiếu. Theo tiêu chuẩn kiểm tra qua họ sinh, cả hai phép chiếu đều đo được đối với $$\sigma-\text{algebra}$$ ở vế trái. Vì $$\sigma-\text{algebra}$$ tích là họ nhỏ nhất có tính chất này, ta có chiều bao hàm ngược lại.

</details>

Với hai biến cố $$A\subset E$$ và $$B\subset S$$ đều khác rỗng và khác toàn bộ không gian tương ứng, $$\sigma(\{A\})\otimes\sigma(\{B\})$$ có bốn ô khác rỗng, thu được bằng cách ghép mỗi tập trong $$A,A^c$$ với mỗi tập trong $$B,B^c$$. Vì vậy, tích có 16 tập đo được. Nếu chỉ dùng hình chữ nhật $$A\times B$$ làm họ sinh thì ta thu được bốn tập, vì chỉ phân biệt được hình chữ nhật ấy với phần bù của nó. Thêm toàn bộ không gian vào mỗi họ sinh giữ nguyên $$\sigma-\text{algebra}$$ của từng thừa số và cho ta các hình chữ nhật cần dùng trong định lý.

<!-- ### Lát cắt và đường chéo đo được

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lát cắt)</p>

Với $$D\subseteq E\times S$$, **lát cắt** tại $$x\in E$$ và tại $$y\in S$$ lần lượt là

$$
D_x=\{v\in S:(x,v)\in D\},\qquad
D^y=\{u\in E:(u,y)\in D\}.
$$

Với một hàm trên không gian tích, các lát cắt tương ứng là những hàm thu được khi cố định một tọa độ và cho tọa độ kia thay đổi.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đo được của các lát cắt)</p>

Nếu $$D\in\mathcal F\otimes\mathcal G$$ thì $$D_x\in\mathcal G$$ và $$D^y\in\mathcal F$$ với mọi $$x,y$$. Nếu $$h:E\times S\to T$$ đo được đối với $$\sigma-\text{algebra}$$ tích trên miền xác định thì các lát cắt $$h(x,\cdot)$$ và $$h(\cdot,y)$$ đều đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$x\in E$$ và đặt $$a_x(v)=(x,v)$$. Với mỗi hình chữ nhật đo được $$A\times B$$, ảnh ngược qua $$a_x$$ bằng $$B$$ khi $$x\in A$$ và bằng $$\varnothing$$ trong trường hợp còn lại. Theo tiêu chuẩn kiểm tra qua họ sinh, $$a_x$$ đo được. Tương tự, ảnh ngược qua $$b_y(u)=(u,y)$$ bằng $$A$$ hoặc $$\varnothing$$, nên $$b_y$$ cũng đo được. Các lát cắt của tập là $$D_x=a_x^{-1}(D)$$ và $$D^y=b_y^{-1}(D)$$. Các lát cắt của hàm là $$h\circ a_x$$ và $$h\circ b_y$$, nên đo được theo tính chất của hợp thành.

</details>

Chẳng hạn, nếu $$A\times B$$ khác rỗng và đo được, chọn $$x\in A$$ và $$y\in B$$. Hai lát cắt tương ứng là $$B$$ và $$A$$, nên cả hai thừa số đều đo được. Điều kiện khác rỗng là cần thiết vì nếu tích rỗng thì mọi lát cắt đều rỗng, bất kể thừa số kia có đo được hay không.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đường chéo đo được)</p>

Không gian đo được $$(S,\mathcal G)$$ có **đường chéo đo được** nếu

$$
\Delta_S=\{(x,x):x\in S\}\in\mathcal G\otimes\mathcal G.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đường chéo, sự tách điểm và đồ thị)</p>

1. Đường chéo của $$(S,\mathcal G)$$ đo được nếu và chỉ nếu có một họ đếm được $$(B_n)$$ gồm các tập đo được tách được các điểm. Cụ thể, với hai điểm phân biệt $$x,y$$, có ít nhất một tập $$B_n$$ chỉ chứa một trong hai điểm.
2. Nếu đường chéo đo được thì mọi tập một phần tử đều đo được. Hơn nữa, nếu $$f:(E,\mathcal F)\to(S,\mathcal G)$$ đo được thì đồ thị của nó thuộc $$\mathcal F\otimes\mathcal G$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu một họ đếm được các tập đo được tách được các điểm thì

$$
\Delta_S=\bigcap_n\bigl[(B_n\times B_n)\cup(B_n^c\times B_n^c)\bigr].
$$

Hai tọa độ của mỗi điểm trên đường chéo hoặc cùng thuộc hoặc cùng nằm ngoài mỗi tập $$B_n$$. Với một cặp điểm phân biệt, có ít nhất một tập chỉ chứa một trong hai điểm. Điều này chứng minh đẳng thức, và vế phải là tập đo được.

Ngược lại, giả sử $$\Delta_S\in\mathcal G\otimes\mathcal G$$. Theo kết quả về sự phụ thuộc vào họ con đếm được, đường chéo thuộc $$\sigma-\text{algebra}$$ sinh bởi một họ đếm được các hình chữ nhật đo được $$A_n\times B_n$$. Nếu hai điểm phân biệt $$x,y$$ đều cùng thuộc hoặc cùng nằm ngoài mỗi $$B_n$$, thì $$(x,x)$$ và $$(x,y)$$ cũng như vậy đối với từng hình chữ nhật $$A_n\times B_n$$. Các tập con của $$S\times S$$ mà hai cặp điểm này cùng thuộc hoặc cùng nằm ngoài tạo thành một $$\sigma-\text{algebra}$$. Thật vậy, lấy phần bù hoặc hợp đếm được vẫn giữ tính chất ấy. Do đó hai cặp cũng phải cùng thuộc hoặc cùng nằm ngoài đường chéo. Điều này không thể xảy ra vì chỉ $$(x,x)$$ nằm trên đường chéo. Vậy họ đếm được gồm các tập ở tọa độ thứ hai tách được các điểm.

Lát cắt của $$\Delta_S$$ tại $$x$$ là $$\{x\}$$, nên tập một phần tử ấy đo được. Để xét đồ thị, dùng ánh xạ $$H:E\times S\to S\times S$$ cho bởi $$H(x,y)=(f(x),y)$$. Tọa độ thứ nhất là hợp thành của phép chiếu thứ nhất với $$f$$, còn tọa độ thứ hai là một phép chiếu. Vì cả hai tọa độ đều đo được nên $$H$$ đo được. Ảnh ngược qua ánh xạ này của $$\Delta_S$$ chính là $$\{(x,f(x)):x\in E\}$$. Vậy đồ thị là tập đo được.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về tập có mọi lát cắt đo được nhưng không đo được trong tích</summary>

Cho một tập không đếm được $$S$$ và trang bị cho nó $$\sigma-\text{algebra}$$ $$\mathcal C_S$$ gồm các tập đếm được hoặc có phần bù đếm được. Với mỗi tập trong một họ đếm được lấy từ $$\mathcal C_S$$, chọn phía đếm được, tức là chọn chính tập ấy hoặc phần bù của nó. Hợp của những tập đã chọn là một tập đếm được. Hai điểm bất kỳ nằm ngoài hợp này đều cùng thuộc hoặc cùng nằm ngoài mỗi tập trong họ ban đầu. Vậy không họ đếm được nào như thế tách được mọi điểm, nên đường chéo không thuộc $$\mathcal C_S\otimes\mathcal C_S$$. Tuy nhiên, mỗi lát cắt của đường chéo là một tập một phần tử, đo được đối với $$\mathcal C_S$$.

</details> -->

<!-- ### Tích của một họ không gian đo được

Với một họ không gian đo được $$(E_i,\mathcal F_i)_{i\in I}$$, $$\sigma-\text{algebra}$$ tích trên $$\prod_{i\in I}E_i$$ được sinh bởi các **tập trụ**.

$$
\{x:x_j\in A_j\text{ với mọi }j\in J\},
\qquad J\subseteq I\text{ hữu hạn},\quad A_j\in\mathcal F_j.
$$

Mỗi tập trụ là giao hữu hạn của các tập $$p_j^{-1}(A_j)$$. Bản thân ảnh ngược qua một phép chiếu cũng là một tập trụ. Do đó, $$\sigma-\text{algebra}$$ tích chính là $$\sigma(p_i:i\in I)$$. Một ánh xạ vào tích đo được nếu và chỉ nếu mọi hàm tọa độ đều đo được. Thật vậy, ảnh ngược của một tập trụ là giao hữu hạn của các ảnh ngược theo tọa độ. Ngược lại, các hàm tọa độ là hợp thành với các phép chiếu đo được. Với một tập chỉ số hữu hạn, đây là $$\sigma-\text{algebra}$$ sinh bởi các tích của những tập đo được trong các thừa số.

Cố định tọa độ $$j$$ tại $$u\in E_j$$, ta được một ánh xạ từ tích các thừa số còn lại vào tích đầy đủ. Tọa độ thứ $$j$$ của ánh xạ này luôn bằng $$u$$, còn mỗi tọa độ khác là một phép chiếu. Ánh xạ hằng đo được vì ảnh ngược luôn là tập rỗng hoặc toàn bộ miền xác định. Tiêu chuẩn theo tọa độ cho thấy ánh xạ chèn này đo được. Lấy ảnh ngược của một tập đo được hoặc hợp thành với một hàm đo được qua ánh xạ chèn cho ta các lát cắt đo được.

Với một quá trình ngẫu nhiên $$(X_t)_{t\in I}$$ có không gian trạng thái $$S$$, ánh xạ vào $$S^I$$ gửi mỗi kết quả đến quỹ đạo tương ứng. Đối với $$\sigma-\text{algebra}$$ tích, ánh xạ quỹ đạo đo được nếu và chỉ nếu mọi hàm tọa độ đều đo được.

## Tích Borel và không gian Euclid

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích của các \(\sigma-\text{algebra}\) Borel)</p>

Trang bị cho $$E\times S$$ tôpô tích. Khi đó

$$
\mathcal B(E)\otimes\mathcal B(S)\subseteq\mathcal B(E\times S).
$$

Dấu bằng xảy ra nếu cả hai thừa số đều có cơ sở đếm được. Đặc biệt, điều này đúng cho các không gian metric khả ly và ta có $$\mathcal B(\mathbb R^n)=\mathcal B(\mathbb R)^{\otimes n}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các phép chiếu tọa độ liên tục trong tôpô tích, nên đo được Borel. Mỗi hình chữ nhật Borel là giao của hai ảnh ngược qua phép chiếu, nên là tập Borel trong tôpô tích. Do đó, $$\sigma-\text{algebra}$$ tích nằm trong $$\mathcal B(E\times S)$$.

Nếu hai không gian đều có cơ sở đếm được thì các hình chữ nhật lập từ hai cơ sở này là một cơ sở đếm được của tôpô tích. Mỗi tập mở trong tích là hợp của một họ con của cơ sở đó, nên thuộc $$\mathcal B(E)\otimes\mathcal B(S)$$. Lấy $$\sigma-\text{algebra}$$ sinh bởi các tập mở này, ta có chiều bao hàm ngược lại.

Trong không gian metric khả ly, chọn một tập trù mật đếm được $$D$$. Các dạng cầu mở có tâm thuộc $$D$$ và bán kính hữu tỉ dương tạo thành một cơ sở đếm được. Thật vậy, với $$x\in B(x,r)$$, chọn $$a\in D$$ sao cho $$d(a,x)<r/3$$ rồi chọn số hữu tỉ $$s$$ thỏa $$d(a,x)<s<r-d(a,x)$$. Bất đẳng thức tam giác cho $$x\in B(a,s)\subseteq B(x,r)$$, nên mỗi lân cận mở chứa một phần tử cơ sở như vậy. Cuối cùng, tôpô Euclid trùng với tôpô tích hữu hạn từ đường thẳng thực, và tích hữu hạn của các cơ sở đếm được cho một cơ sở đếm được. Vì vậy, ta có đẳng thức đã nêu trên $$\mathbb R^n$$. Xem [Tôpô tích]({{ '/vi/writing/probability/topo-space/#product-topologies' | relative_url }}) trong bài Không gian tôpô.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về trường hợp bao hàm thực sự</summary>

Cho $$S=\mathcal P(\mathbb R)$$ mang tôpô rời rạc. Tôpô tích trên $$S\times S$$ cũng rời rạc vì mỗi tập một phần tử là tích của hai tập mở một phần tử. Vì vậy, đường chéo là tập Borel của tôpô tích. Một họ đếm được các tập con của $$S$$ chỉ phân biệt được nhiều nhất số lượng các dãy nhị phân, vì mỗi điểm được gắn với dãy bit cho biết nó thuộc những tập nào. Số lượng các dãy này bằng lực lượng của $$\mathbb R$$, trong khi $$S$$ có lực lượng lớn hơn theo định lý Cantor. Vậy không họ đếm được nào tách được mọi điểm của $$S$$. Theo tiêu chuẩn về đường chéo đo được, $$\Delta_S\notin\mathcal B(S)\otimes\mathcal B(S)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Đường chéo đo được trong không gian Hausdorff có cơ sở đếm được)</p>

Nếu $$S$$ là không gian Hausdorff có cơ sở đếm được thì đường chéo của nó thuộc $$\mathcal B(S)\otimes\mathcal B(S)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tính Hausdorff cho thấy đường chéo đóng trong tôpô tích, nên đường chéo thuộc $$\mathcal B(S\times S)$$. Vì không gian có cơ sở đếm được, $$\sigma-\text{algebra}$$ Borel này bằng $$\mathcal B(S)\otimes\mathcal B(S)$$. Xem [Không gian Hausdorff và đường chéo]({{ '/vi/writing/probability/topo-space/#product-topologies' | relative_url }}) trong bài Không gian tôpô.

</details> -->

## Các phép toán trên hàm đo được nhận giá trị thực {#operations-on-real-valued-measurable-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phép toán trên hàm đo được)</p>

Nếu $$f,g:E\to\mathbb R$$ đo được và $$a\in\mathbb R$$ thì các hàm $$f+g$$, $$f-g$$, $$fg$$ và $$af$$ đều đo được. Nếu $$g$$ không bằng 0 tại bất kỳ điểm nào thì $$f/g$$ đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo tiêu chuẩn qua các hàm tọa độ, ánh xạ $$x\mapsto(f(x),g(x))$$ đo được vào $$\mathbb R^2$$ khi trang bị cho không gian này $$\sigma-\text{algebra}$$ tích của hai họ Borel. Họ này chính là $$\sigma-\text{algebra}$$ Borel của mặt phẳng Euclid. Phép cộng, trừ và nhân trên $$\mathbb R^2$$ liên tục, nên đo được Borel. Hợp thành các phép toán ấy với ánh xạ cặp cho ta $$f+g$$, $$f-g$$ và $$fg$$. Tương tự, $$t\mapsto at$$ liên tục nên hợp thành với hàm ban đầu cho ta hàm đo được $$af$$.

Nếu $$g$$ không bằng 0 tại bất kỳ điểm nào, ta xem nó là ánh xạ vào $$\mathbb R\setminus\{0\}$$. Ánh xạ này đo được đối với $$\sigma-\text{algebra}$$ Borel của không gian con. Thật vậy, một tập Borel trong không gian con là dấu vết của một tập Borel trên đường thẳng thực. Ảnh ngược của nó bằng ảnh ngược của tập Borel ban đầu vì mọi giá trị của $$g$$ đều nằm trong không gian con. Hàm lấy nghịch đảo liên tục trên không gian con ấy, nên $$1/g$$ đo được. Nhân hàm này với $$f$$, ta được $$f/g$$.

</details>

Đặc biệt, các hàm đo được nhận giá trị thực trên $$E$$ tạo thành một không gian vectơ thực với phép cộng và phép nhân vô hướng tại từng điểm. Các hàm đo được bị chặn tạo thành một không gian con vì tổng của hai hàm bị chặn (bounded function) và bội vô hướng của một hàm bị chặn đều bị chặn. Nếu miền xác định khác rỗng, không gian con này mang chuẩn supremum (supremum norm) $$\lVert f\rVert_\infty=\sup_{x\in E}\lvert f(x)\rvert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đo được của giới hạn điểm)</p>

Nếu mỗi $$f_n:E\to\mathbb R$$ đo được và $$f_n(x)\to f(x)\in\mathbb R$$ với mọi $$x\in E$$ thì $$f$$ đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi $$a\in\mathbb R$$, ta có

$$
\{f<a\}
=\bigcup_{\substack{q\in\mathbb Q\\q<a}}\;
  \bigcup_{N=1}^\infty\
  \bigcap_{n\ge N}\{f_n\le q\}.
$$

Nếu $$f(x)<a$$, chọn số hữu tỉ $$q$$ sao cho $$f(x)<q<a$$. Do dãy hội tụ, $$f_n(x)\le q$$ với mọi chỉ số $$n$$ đủ lớn. Ngược lại, nếu từ một chỉ số nào đó trở đi ta có $$f_n(x)\le q<a$$ thì lấy giới hạn cho $$f(x)\le q<a$$. Vậy hai vế bằng nhau.

Vế phải được tạo thành từ các tập ngưỡng đo được bằng những phép toán đếm được. Do đó, $$\{f<a\}$$ đo được. Vì các tia trái mở sinh ra $$\mathcal B(\mathbb R)$$, tiêu chuẩn kiểm tra qua họ sinh cho thấy $$f$$ đo được.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
