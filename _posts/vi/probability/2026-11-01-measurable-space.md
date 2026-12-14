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

Không gian mẫu $$\Omega$$ mô tả các kết quả có thể có của một phép thử. Để gán xác suất, ta còn phải xác định những câu hỏi nào về kết quả được biểu diễn thành biến cố. Khi tung đồng xu hai lần, ta có thể ghi cả kết quả theo thứ tự, hoặc chỉ đếm số lần xuất hiện mặt ngửa. Trong cách ghi thứ hai, hai kết quả $$HT$$ và $$TH$$ cho cùng một quan sát nên được xử lý như nhau. Một $$\sigma$$-đại số mô tả chính xác các biến cố có thể phân biệt ở một mức thông tin cho trước.

Trong bài [Không gian tôpô]{{ '/vi/writing/probability/topo-space/' | relative_url }}, tập mở giúp mô tả các lân cận. Ở đây, tập đo được biểu diễn biến cố. Phần bù của một biến cố biểu diễn việc biến cố đó không xảy ra, còn hợp đếm được biểu diễn việc ít nhất một biến cố trong dãy xảy ra. Các phép toán này dẫn đến những tiên đề dưới đây.

Trong toàn bài, đặt $$\mathbb N=\{1,2,\ldots\}$$ và ký hiệu $$\mathcal P(E)$$ là tập lũy thừa của $$E$$. Với $$A\subseteq E$$, viết $$A^c=E\setminus A$$.

## Đại số và $$\sigma$$-đại số {#algebras-and-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đại số tập hợp)</p>

Một họ khác rỗng $$\mathcal A\subseteq\mathcal P(E)$$ là một **đại số tập hợp** nếu nó đóng đối với phép lấy phần bù và phép hợp hai tập.

$$
A\in\mathcal A\ \Longrightarrow\ A^c\in\mathcal A,
\qquad
A,B\in\mathcal A\ \Longrightarrow\ A\cup B\in\mathcal A.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phép toán hữu hạn trong đại số)</p>

Cho $$\mathcal A$$ là một đại số trên $$E$$. Lấy $$A,B\in\mathcal A$$ và $$A_1,\ldots,A_n\in\mathcal A$$ với $$n\ge1$$ bất kỳ.

1. **Tập rỗng và toàn bộ không gian.** $$\varnothing\in\mathcal A$$ và $$E\in\mathcal A$$.
2. **Phần bù.** $$A^c=E\setminus A\in\mathcal A$$.
3. **Hợp hữu hạn.** $$\displaystyle\bigcup_{i=1}^{n}A_i\in\mathcal A$$.
4. **Giao hữu hạn.** $$\displaystyle\bigcap_{i=1}^{n}A_i\in\mathcal A$$.
5. **Hiệu hai tập hợp.** $$A\setminus B=\{x\in A:x\notin B\}\in\mathcal A$$.
6. **Hiệu đối xứng.** $$A\triangle B\equiv(A\setminus B)\cup(B\setminus A)\in\mathcal A$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$\mathcal A$$ khác rỗng, chọn $$A\in\mathcal A$$. Tính đóng đối với phần bù và phép hợp hai tập cho $$A^c\in\mathcal A$$ và $$A\cup A^c=E\in\mathcal A$$. Lấy phần bù của $$E$$, ta được $$\varnothing\in\mathcal A$$. Đây lần lượt là giá trị của phép giao và phép hợp trên họ chỉ số rỗng.

Tiên đề đóng đối với phần bù cho $$E\setminus A=A^c\in\mathcal A$$.

Đặt $$U_k=\bigcup_{i=1}^{k}A_i$$. Ta có $$U_1=A_1\in\mathcal A$$. Nếu $$U_k\in\mathcal A$$ với một $$k<n$$ thì tính đóng đối với phép hợp hai tập cho $$U_{k+1}=U_k\cup A_{k+1}\in\mathcal A$$. Theo quy nạp, ta có $$U_n\in\mathcal A$$.

Mỗi $$A_i^c$$ thuộc về $$\mathcal A$$, và tính đóng đối với hợp hữu hạn cho ra $$\bigcup_{i=1}^{n}A_i^c\in\mathcal A$$. Lấy bổ sung và áp dụng định luật De Morgan thu nhập

$$
\bigcap_{i=1}^{n}A_i=\left(\bigcup_{i=1}^{n}A_i^c\right)^c\in\mathcal A.
$$

Bộ $$B^c$$ thuộc về $$\mathcal A$$, và đóng đối với giao hữu hạn mang lại $$A\setminus B=A\cap B^c\in\mathcal A$$.

Kết thúc dưới sự khác biệt của các set cho cả $$A\setminus B\in\mathcal A$$ và $$B\setminus A\in\mathcal A$$. Sự hợp nhất của họ là $$A\triangle B$$, thuộc về $$\mathcal A$$ theo định nghĩa phép hợp hai tập.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma\)-đại số)</p>

Một họ $$\mathcal F\subseteq\mathcal P(E)$$ là một **$$\sigma$$-đại số** nếu

1. $$E\in\mathcal F$$.
2. $$A\in\mathcal F\ \Longrightarrow\ A^c\in\mathcal F$$.
3. **(Hợp đếm được hay $$\sigma$$-hợp)** $$\bigl(\forall n\in\mathbb N,\ A_n\in\mathcal F\bigr)\ \Longrightarrow\ \displaystyle\bigcup_{n=1}^{\infty}A_n\in\mathcal F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian đo được và tập đo được)</p>

Một **không gian đo được** là một cặp $$(E,\mathcal F)$$ bao gồm một bộ $$E$$ và một $$\sigma$$-đại số $$\mathcal F$$ trên nó. Một tập con $$A\subseteq E$$ là **đo được** đối với $$\mathcal F$$ nếu $$A\in\mathcal F$$. Đối với không gian mẫu $$\Omega$$, các tập con đo này được gọi là **các biến cố**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giao đếm được và cách rời hóa một họ tập)</p>

Một đại số $$\sigma$$ là một đại số và được đóng đối với giao đếm được. Với $$A_n\in\mathcal F$$, có đôi một rời nhau $$D_n\in\mathcal F$$ với $$\bigcup_n D_n=\bigcup_n A_n$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tập rỗng thuộc về $$\mathcal F$$ như là $$E^c$$. Một hợp hữu hạn là một hợp đếm được đầy với các tập rỗng, vì vậy $$\mathcal F$$ là một đại số.

Đối với một họ đếm được, mỗi $$A_n^c$$ thuộc về $$\mathcal F$$. Lấy hợp của họ đếm được và sau đó bổ sung của nó cho

$$
\bigcap_{n=1}^{\infty}A_n
=\left(\bigcup_{n=1}^{\infty}A_n^c\right)^c\in\mathcal F.
$$

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus\bigcup_{k<n}A_k$$ cho $$n\ge2$$. Mỗi $$D_n$$ có thể đo bằng các quy tắc đại số. Đối với $$m<n$$, $$D_m\subseteq A_m$$ trong khi $$D_n$$ tránh $$A_m$$, do đó chúng rời nhau. Mỗi điểm trong hợp ban đầu thuộc về $$D_n$$ ở chỉ số đầu tiên $$n$$ mà nó thuộc về $$A_n$$. Việc bao gồm ngược đi theo sau từ $$D_n\subseteq A_n$$.

</details>

Các số ít nhất $$\sigma$$ trên $$E$$ là $$\{\varnothing,E\}$$, và lớn nhất là $$\mathcal P(E)$$. Cả hai đều đáp ứng các định nghĩa trực tiếp. Nếu một đại số chỉ chứa nhiều **bộ** hữu hạn, nó sẽ tự động là một đại số $$\sigma$$. Mỗi chuỗi trong nó chỉ sử dụng nhiều tập khác nhau hữu hạn, vì vậy sự hợp của nó là một hợp hữu hạn.

<details class="math-proof" markdown="block">
<summary>Phản ví dụ · The finite – có phần bù hữu hạn đại số</summary>

Trong $$\mathbb N$$, hãy cho $$\mathcal A$$ bao gồm các tập hợp hữu hạn và các tập hợp có bổ sung hữu hạn. Các chất bổ sung trao đổi hai loại. Sự hợp nhất của hai tập hợp hữu hạn là hữu hạn. Nếu ít nhất một thành viên là kết hợp, sự bổ sung của hợp được chứa trong sự bổ sung hữu hạn của thành viên đó, do đó hợp là kết hợp. Do đó $$\mathcal A$$ là một đại số.

Mỗi đơn vị $$\{2n\}$$ nằm trong $$\mathcal A$$. Sự hợp đếm được của chúng là tập hợp các số nguyên tích tích cực. Hợp và bổ sung của nó đều vô hạn, vì vậy hợp nằm bên ngoài $$\mathcal A$$. Do đó, đại số này không phải là đại số $$\sigma$$.

</details>

## $$\sigma$$-đại số sinh bởi các tập hợp và thông tin quan sát {#generated-sigma-algebras-and-observation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma\)-đại số sinh bởi một họ tập)</p>

Đối với bất kỳ gia đình $$\mathcal C\subseteq\mathcal P(E)$$, **$$\sigma$$-đại số được tạo bởi** $$\mathcal C$$ là

$$
\sigma(\mathcal C)
=\bigcap\{\mathcal F\subseteq\mathcal P(E)\mid
  \mathcal F\text{ is a }\sigma\text{-algebra on }E,\ \mathcal C\subseteq\mathcal F\}.
$$

Một đại số $$\sigma$$ là **được tạo ra đáng kể** nếu nó bằng với $$\sigma(\mathcal C)$$ cho một số gia đình đếm được $$\mathcal C$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính nhỏ nhất)</p>

Các giao cắt của $$\sigma$$-đại số trên cùng một bộ là $$\sigma$$-đại số, bao gồm các giao cắt trên vô số $$\sigma$$-đại số. Do đó, $$\sigma(\mathcal C)$$ là đại số nhỏ nhất $$\sigma$$ chứa $$\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong một giao của $$\sigma$$-đại số, $$E$$ thuộc về mỗi gia đình. Nếu $$A$$ thuộc về mỗi gia đình, thì $$A^c$$ cũng vậy. Nếu mỗi $$A_n$$ thuộc về mọi gia đình, thì $$\bigcup_n A_n$$ cũng thuộc về mỗi gia đình. Do đó, giao đáp ứng tất cả ba định nghĩa. Tập lũy thừa là một trong các gia đình trong định nghĩa của $$\sigma(\mathcal C)$$, vì vậy luôn có ít nhất một họ như vậy. Sự giao của chúng chứa $$\mathcal C$$ và nằm trong mỗi đại số $$\sigma$$ chứa $$\mathcal C$$, chứng minh tối thiểu.

</details>

Điều này cũng cung cấp quy tắc so sánh máy phát điện. Nếu là $$\mathcal C\subseteq\sigma(\mathcal D)$$, thì là $$\sigma(\mathcal C)\subseteq\sigma(\mathcal D)$$. Để chứng minh sự bình đẳng, nó là đủ để kiểm tra các nguồn chứa tương ứng của các máy phát điện trong cả hai hướng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma\)-đại số sinh bởi các phân hoạch đếm được)</p>

Cho $$(C_i)_{i\in I}$$ là một phân hoạch hữu hạn hoặc vô hạn của $$E$$ thành các tế bào khác rỗng. Vậy thì

$$
\sigma(\{C_i:i\in I\})
=\left\{\bigcup_{i\in J}C_i\ \middle|\ J\subseteq I\right\}.
$$

Đặc biệt, một phân hoạch có $$n$$ tế bào khác rỗng tạo ra chính xác $$2^n$$ tập đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gia đình bên phải chứa $$E$$ sử dụng tất cả các tế bào. Sự bổ sung của một hợp các tế bào được chọn là sự hợp của các tế bào còn lại, vì các tế bào không hợp và bao gồm $$E$$.

Một hợp đáng kể của các thành viên trong họ này vẫn là một hợp của các tế bào. Do đó, gia đình là một đại số $$\sigma$$ chứa mỗi tế bào, và đại số $$\sigma$$ được tạo ra được chứa trong nó.

Ngược lại, bất kỳ bộ sưu tập nào của phân hoạch đều đếm được, vì vậy sự hợp nhất của nó thuộc về đại số $$\sigma$$ được tạo ra. Các lựa chọn tế bào khác nhau tạo ra các hợp khác nhau bởi vì mỗi tế bào khác rỗng và tách rời khỏi các tế bào khác. Một phân hoạch hữu hạn với $$n$$ tế bào có $$2^n$$ lựa chọn.

</details>

Đối với một sự kiện duy nhất $$A\subseteq E$$, hai tế bào $$A$$ và $$A^c$$ đưa ra $$\sigma(\{A\})=\{\varnothing,A,A^c,E\}$$, với các lặp đi lặp lại bị loại bỏ. Đối với một số sự kiện $$A_1,\ldots,A_n$$, các bộ khác rỗng

$$
C_\varepsilon=\bigcap_{i=1}^n A_i^{\varepsilon_i},
\qquad
\varepsilon\in\{0,1\}^n,\quad A_i^1=A_i,\quad A_i^0=A_i^c
$$

tạo ra một phân hoạch. Mỗi điểm có một mô hình thành viên độc đáo, cho thấy tế bào chứa nó. Mỗi tế bào đo được trong $$\sigma(\{A_1,\ldots,A_n\})$$ bằng các giao cắt và bổ sung hữu hạn, và mỗi $$A_i$$ là sự hợp nhất của các tế bào mà bit thứ $$i$$ là $$1$$. Bằng cách so sánh máy phát sinh, các biến cố và phân hoạch tạo ra cùng một đại số $$\sigma$$. Nếu tất cả các mẫu $$2^n$$ xảy ra, đại số $$\sigma$$ có $$2^{2^n}$$ thành viên.

Đối với ví dụ hai ném, ghi lại số đầu cho các tế bào $$\{TT\}$$, $$\{HT,TH\}$$ và $$\{HH\}$$. Có tám sự kiện. Sự kiện  –  chính xác một đầu –  là một tế bào. Sự kiện đầu tiên là đầu chứa $$HT$$ và bỏ qua $$TH$$, vì vậy nó nằm ngoài đại số $$\sigma$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự phụ thuộc vào một họ con đếm được của các phần tử sinh)</p>

Nếu $$A\in\sigma(\mathcal C)$$, thì $$A\in\sigma(\mathcal C_0)$$ cho một số ít nhất đếm được họ con $$\mathcal C_0\subseteq\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$\mathcal H$$ là họ các tập hợp thuộc về $$\sigma(\mathcal C_0)$$ cho một số ít nhất con người đếm được. Nó chứa $$E$$, sử dụng họ con trống, và nếu $$A$$ thuộc về $$\sigma(\mathcal C_0)$$ thì $$A^c$$ thuộc về cùng một đại số $$\sigma$$.

Đối với $$A_n\in\mathcal H$$, chọn một phụ họ đếm được $$\mathcal C_n$$ đủ cho $$A_n$$. Công đoàn $$\mathcal C_*=\bigcup_n\mathcal C_n$$ là tối đa đếm được. Mỗi $$A_n$$ nằm trong $$\sigma(\mathcal C_*)$$ bằng so sánh máy phát điện, vì vậy hợp của họ cũng nằm ở đó. Điều này chứng minh rằng $$\mathcal H$$ là một đại số $$\sigma$$.

Gia đình $$\mathcal H$$ chứa mọi máy phát sinh, vì mỗi máy phát sinh đo được trong đại số $$\sigma$$ mà nó tạo ra một mình. Do đó $$\sigma(\mathcal C)\subseteq\mathcal H$$. Sự bao gồm khác theo sau từ $$\sigma(\mathcal C_0)\subseteq\sigma(\mathcal C)$$ cho mỗi $$\mathcal C_0\subseteq\mathcal C$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Một \(\sigma\)-đại số không thể vô hạn đếm được)</p>

Một đại số $$\sigma$$ hoặc là hữu hạn hoặc không thể đếm được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$\mathcal F$$ là vô hạn. Đối với mỗi $$x\in E$$, đặt $$C_x=\bigcap\{A\in\mathcal F:x\in A\}$$. Ngã giao này thuộc về $$\mathcal F$$ vì gia đình ngã giao là tối đa đếm được. Nó chứa $$x$$ và được chứa trong mỗi bộ đo có chứa $$x$$.

Nếu $$C_x\cap C_y\ne\varnothing$$ và $$x\notin C_y$$, bộ đo $$C_x\setminus C_y$$ là một tập con thuộc thích hợp của $$C_x$$ chứa $$x$$, mâu thuẫn với định nghĩa của $$C_x$$. Do đó $$x\in C_y$$ và $$C_x\subseteq C_y$$. Thay đổi $$x,y$$ cho phép bình đẳng. Do đó, các tập hợp riêng biệt $$C_x$$ tạo thành một phân hoạch, và mỗi tập hợp đo được là một hợp của các tế bào của nó bởi vì nó chứa $$C_x$$ bất cứ khi nào nó chứa $$x$$.

Nếu sự chia rẽ là hữu hạn, chỉ có một số hợp có thể hữu hạn. Nếu nó vô hạn, nó vô hạn đáng kể vì các tế bào của nó thuộc về $$\mathcal F$$. Trong trường hợp này, mỗi bộ phận của các tế bào có một hợp đo lường, và các bộ phận khác nhau tạo ra các hợp khác nhau, vì vậy có vô số tập hợp đo lường. Cả hai trường hợp đều mâu thuẫn với giả định.

</details>

<!-- ### Hướng dẫn và đếm được $$\sigma$$-đại số {#trace-and-countablecocountable-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Trace \(\sigma\)-đại số)</p>

Đối với $$R\subseteq E$$, **dấu vết** của $$\mathcal F$$ trên $$R$$ là gia đình

$$
\mathcal F_R=\{R\cap A\mid A\in\mathcal F\}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hình dung chứa $$R$$ vì $$R=R\cap E$$. Nếu $$B=R\cap A$$, thì bổ sung của nó trong $$R$$ là $$R\setminus B=R\cap A^c$$. Nếu $$B_n=R\cap A_n$$ cho mỗi $$n$$, thì $$\bigcup_n B_n=R\cap\bigcup_n A_n$$. Do đó, dấu vết là một $$\sigma$$-đại số trên $$R$$. Nếu $$R\in\mathcal F$$, tất cả các dấu vết của nó thuộc về $$\mathcal F$$ bằng cách đóng đối với giao. Ngược lại, mỗi $$B\in\mathcal F$$ với $$B\subseteq R$$ là dấu vết của riêng nó. Do đó, trong trường hợp này $$\mathcal F_R=\{B\in\mathcal F:B\subseteq R\}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các \(\sigma\)-đại số sinh bởi singletons)</p>

Đối với bất kỳ bộ $$E$$, đại số $$\sigma$$ được tạo ra bởi tất cả các đơn vị chính xác là **đếm được $$\sigma$$-đại số**,

$$
\mathcal C_E=\{A\subseteq E\mid A\text{ is countable or }A^c\text{ is countable}\}.
$$

Ở đây và dưới đây, tính bao gồm hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gia đình có $$E$$ và được đóng đối với bổ sung. Đối với một hợp đếm được, nếu mỗi thành viên đều đếm được thì hợp cũng đếm được. Nếu ít nhất một thành viên có bổ sung đếm được, thì sự bổ sung của hợp nằm trong sự bổ sung đếm được đó. Do đó, gia đình là một $$\sigma$$-đại số chứa tất cả các đơn vị. Ngược lại, bất kỳ đại số $$\sigma$$ nào chứa tất cả các đơn vị cũng chứa mọi tập đếm được như một hợp của các đơn vị đếm được, và mỗi tập đếm được bằng cách bổ sung. Điều này chứng minh sự bình đẳng.

</details> -->

## $$\sigma$$-đại số Borel {#borel-sigma-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma\)-đại số Borel)</p>

Đối với không gian topological $$(E,\mathcal T)$$, **$$\sigma$$-đại số Borel** của nó là $$\mathcal B(E)=\sigma(\mathcal T)$$. Một thành viên của $$\mathcal B(E)$$ là một **Thiết bị Borel**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tập Borel và cơ sở đếm được)</p>

1. Tất cả các tập mở và đóng đều là Borel. Các giao được đếm của các tập hợp mở, gọi là $$G_\delta$$ tập hợp, và các hợp được đếm của các tập hợp đóng, gọi là $$F_\sigma$$ tập hợp, là Borel.
2. Trong không gian Hausdorff tất cả các đơn vị và tất cả các tập con đếm được là Borel.
3. Nếu $$\mathcal U$$ là một cơ sở đếm được của $$E$$, thì $$\mathcal B(E)=\sigma(\mathcal U)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tập hợp mở thuộc về gia đình tạo ra, và các tập hợp đóng là bổ sung của chúng. Các quy tắc giao và hợp đếm được cho hai lớp được nêu.

Mỗi bộ đơn trong một không gian Hausdorff đều đóng. Một tập con đếm được là một hợp đếm được của các đơn vị như vậy. [Không gian top học · Các tính chất tách biệt]({{ '/vi/writing/probability/topo-space/#separation-properties' | relative_url }})

Vì mỗi bộ cơ bản mở, $$\sigma(\mathcal U)\subseteq\mathcal B(E)$$. Ngược lại, mỗi tập mở là sự hợp nhất của một số bộ cơ bản. Vì $$\mathcal U$$ là đếm được, đây là một hợp đếm được, vì vậy mỗi tập mở thuộc về $$\sigma(\mathcal U)$$. Sự tối thiểu cho phép sự bao gồm ngược lại.

</details>

Đối với tôpô phân biệt, mỗi tập con đều mở, vì vậy $$\mathcal B(E)=\mathcal P(E)$$. Đối với tôpô không phân biệt, hai tập mở đã tạo thành một $$\sigma$$-đại số, do đó $$\mathcal B(E)=\{\varnothing,E\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma\)-đại số Borel của không gian con)</p>

Với tôpô tiểu không gian trên $$R\subseteq E$$,

$$
\mathcal B(R)=\{R\cap A\mid A\in\mathcal B(E)\}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gia đình bên phải là dấu vết $$\sigma$$-đại số của $$\mathcal B(E)$$. Nó chứa mọi tập tương đối mở vì chúng có biểu mẫu $$R\cap U$$ với $$U$$ mở trong $$E$$. Do đó nó chứa $$\mathcal B(R)$$. Ngược lại, họ bộ $$A\subseteq E$$ với $$R\cap A\in\mathcal B(R)$$ là một đại số $$\sigma$$ trên $$E$$. Việc theo dõi mang các bổ sung môi trường đến bổ sung trong $$R$$ và đi lại với các công ty hợp đáng kể. Họ này chứa tất cả các tập mở môi trường, vì vậy nó chứa $$\mathcal B(E)$$. Do đó, mỗi dấu vết của một Borel đặt trong $$E$$ nằm trong $$\mathcal B(R)$$.

</details>

### Các họ sinh của sigma-đại số Borel trên đường thẳng thực {#generators-of-the-borel-sets-on-the-real-line}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các khoảng sinh)</p>

Mỗi trong những gia đình sau này tạo ra $$\mathcal B(\mathbb R)$$ cho tôpô thông thường.

1. Các khoảng trống mở bị chặn $$(a,b)$$.
2. Các khoảng mở nửa $$(a,b]$$ với $$a<b$$.
3. Đường trái $$(-\infty,b]$$.

Các gia đình vẫn tạo ra $$\mathcal B(\mathbb R)$$ khi điểm cuối hữu hạn của họ bị giới hạn ở các lý trí.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các khoảng mở với các điểm cuối hợp lý là một cơ sở đếm được. Do đó, họ tạo ra $$\mathcal B(\mathbb R)$$ bằng định lý cơ sở đếm được. Cho phép các điểm cuối thực chỉ thêm các tập mở, vì vậy đại số $$\sigma$$ được tạo ra vẫn giống nhau.

Mỗi khoảng mở nửa là Borel vì $$(a,b]=(a,\infty)\cap(-\infty,b]$$. Đối với lý thuyết $$a<b$$, tái tạo khoảng mở cơ bản bằng

$$
(a,b)=\bigcup_{\substack{n\ge1\\b-1/n>a}}(a,b-1/n].
$$

Mỗi khoảng ở bên phải có điểm cuối hợp lý. Do đó, ngay cả khoảng bán mở hợp lý tạo ra tất cả các tập Borel.

Mỗi tia trái $$(-\infty,b]$$ đều đóng. Đối với hợp lý $$a<b$$, $$(a,b]=(-\infty,b]\setminus(-\infty,a]$$. Điều này đặt tất cả các khoảng nửa mở hợp lý vào đại số $$\sigma$$ được tạo ra bởi các tia trái hợp lý và chứng minh tuyên bố.

</details>

Các tia trái của dạng $$(-\infty,b)$$ cũng tạo ra các bộ Borel. Đối với hợp lý $$b$$, tia đóng $$(-\infty,b]$$ là giao giữa các tia mở $$(-\infty,b+1/n)$$. Cho phép tất cả các khoảng như các bộ tạo ra cùng một số $$\sigma$$-đại số vì mỗi khoảng là Borel và khoảng mở bị chặn đã đủ.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phân hoạch nhị phân sinh ra các tập Borel)</p>

Đối với $$n\ge0$$, hãy cho $$\mathcal D_n=\{(k2^{-n},(k+1)2^{-n}]:k\in\mathbb Z\}$$ và $$\mathcal F_n=\sigma(\mathcal D_n)$$. Vậy thì

$$
\mathcal F_n\subseteq\mathcal F_{n+1},
\qquad
\mathcal B(\mathbb R)=\sigma\left(\bigcup_{n\ge0}\mathcal D_n\right)
=\sigma\left(\bigcup_{n\ge0}\mathcal F_n\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi $$\mathcal D_n$$ là một phân hoạch đếm được. Mỗi tế bào ở cấp $$n$$ là sự kết hợp của hai tế bào liên tiếp ở cấp $$n+1$$ cắt bởi điểm trung tâm của nó. Do đó $$\mathcal D_n\subseteq\mathcal F_{n+1}$$ và $$\mathcal F_n\subseteq\mathcal F_{n+1}$$.

Mỗi tế bào diadic là Borel. Ngược lại, hãy để $$U$$ là một tập hợp mở và $$x\in U$$. Hãy lấy $$r>0$$ với $$(x-r,x+r)\subseteq U$$ và sau đó chọn $$n$$ với $$2^{-n}<r$$. Các tế bào trong $$\mathcal D_n$$ chứa $$x$$ nằm bên trong $$(x-r,x+r)$$ bởi vì mỗi điểm của tế bào đó có khoảng cách tối đa là $$2^{-n}$$ từ $$x$$. Do đó $$U$$ là một hợp của các tế bào diadic. Vì có rất nhiều tế bào trên tất cả các cấp độ, hợp này là đếm được và nằm ở $$\sigma(\bigcup_n\mathcal D_n)$$. Đối với sự bình đẳng cuối cùng, một đại số $$\sigma$$ chứa các tế bào ở mọi cấp độ chứa mỗi $$\mathcal F_n$$, và một đại số $$\sigma$$ chứa tất cả $$\mathcal F_n$$ chứa tất cả các tế bào.

</details>

## Hàm đo được {#measurable-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đo được)</p>

Một ánh xạ $$f:(E,\mathcal F)\to(S,\mathcal G)$$ là **đo được** nếu

$$
\forall B\in\mathcal G,\qquad
f^{-1}(B)=\{x\in E:f(x)\in B\}\in\mathcal F.
$$

Đối với một hàm giá trị thực, codomain được hiểu là có $$\mathcal B(\mathbb R)$$ trừ khi chỉ định khác.

</div>

Một quan sát đo được biến mỗi bộ đo được các bài đọc có thể xảy ra thành một sự kiện có thể đo trên không gian mẫu. Ví dụ, một quan sát giá trị thực $$X$$ làm cho $$\{X\le a\}=X^{-1}((-\infty,a])$$ trở thành sự kiện cho mỗi ngưỡng $$a$$. Trên không gian xác suất, một quan sát giá trị thực có thể đo được như vậy là **biến ngẫu nhiên**.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kiểm tra khả năng đo lường trên máy phát điện)</p>

Nếu $$\mathcal G=\sigma(\mathcal C)$$, thì $$f:(E,\mathcal F)\to(S,\mathcal G)$$ đo được nếu và chỉ khi $$f^{-1}(C)\in\mathcal F$$ cho mỗi $$C\in\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự liên quan về phía trước bắt nguồn từ $$\mathcal C\subseteq\mathcal G$$. Đối với ngược lại, định nghĩa $$\mathcal H=\{B\subseteq S:f^{-1}(B)\in\mathcal F\}$$. Sau đó là $$S\in\mathcal H$$, bởi vì $$f^{-1}(S)=E$$. Đối với các bổ sung và hợp đếm được các quy tắc hình ảnh ngược cho

$$
f^{-1}(S\setminus B)=E\setminus f^{-1}(B),\qquad
f^{-1}\left(\bigcup_{n=1}^{\infty}B_n\right)=\bigcup_{n=1}^{\infty}f^{-1}(B_n).
$$

Do đó $$\mathcal H$$ là một đại số $$\sigma$$. Giả sử đặt $$\mathcal C$$ vào $$\mathcal H$$, do đó $$\sigma(\mathcal C)\subseteq\mathcal H$$. Do đó, mỗi thành viên của code domain $$\sigma$$-đại số có một hình ảnh ngược đo lường.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Kiểm tra ngưỡng cho các hàm giá trị thực)</p>

Đối với $$f:E\to\mathbb R$$,

$$
f\text{ is measurable}
\quad\Longleftrightarrow\quad
\forall q\in\mathbb Q,\ \{x\in E:f(x)\le q\}\in\mathcal F.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tia trái đóng hợp lý tạo ra một họ tạo ra cho $$\mathcal B(\mathbb R)$$. Hình ảnh ngược của chúng dưới $$f$$ chính xác là các bộ ngưỡng được nêu, vì vậy thử nghiệm máy phát điện áp dụng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự liên tục, thành phần và sự lựa chọn của \(\sigma\)-đại số)</p>

1. Một ánh xạ liên tục đo được khi miền và codomain mang các đại số Borel $$\sigma$$ của họ.
2. Các thành phần của các ánh xạ có thể đo là có thể đo.
3. Nếu một ánh xạ có thể đo được cho một cặp $$\sigma$$-đại số nhất định, mở rộng miền $$\sigma$$-đại số hoặc thu hẹp codomain $$\sigma$$-đại số duy trì khả năng đo.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Một ánh xạ liên tục kéo mỗi tập hợp mở trở lại một tập hợp mở, do đó hình ảnh ngược của nó là Borel trong lĩnh vực. Các tập hợp mở tạo ra codein Borel $$\sigma$$-đại số, và thử nghiệm máy phát triển áp dụng.

Đối với thiết bị đo $$f:E\to S$$ và $$g:S\to T$$, hình ảnh ngược của thiết bị đo $$B\subseteq T$$ dưới $$g$$ có thể đo ở $$S$$. Hình ngược của nó dưới $$f$$ có thể đo được ở $$E$$ và bằng với $$(g\circ f)^{-1}(B)$$.

Các hình ảnh ngược cần thiết khi gia đình codomain nhỏ hơn đã đo được cho gia đình codomain lớn hơn. Việc mở rộng miền $$\sigma$$-đại số giữ lại mọi hình ảnh ngược trước đây đo được.

</details>

Một ánh xạ từ một không gian với bộ tích $$\sigma$$ là đo được bởi vì mọi hình ảnh ngược có thể được phép. Một ánh xạ vào một không gian với số liệu đại số $$\sigma$$ tầm thường có thể đo được bởi vì các hình ảnh ngược duy nhất để kiểm tra là $$\varnothing$$ và toàn bộ miền. Đối với $$A\subseteq E$$, chỉ số $$\mathbf 1_A$$ có thể đo chính xác khi $$A\in\mathcal F$$. Để cần thiết, rút lại chiếc Borel $$\{1\}$$. Để đủ, bất kỳ hình ảnh ngược nào dưới một chỉ số là một trong $$\varnothing,A,A^c,E$$, tùy thuộc vào việc bộ mục tiêu có chứa $$0$$ và $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma\)-đại số sinh bởi một ánh xạ)</p>

Đối với một bộ $$E$$, một không gian đo $$(S,\mathcal G)$$ và một ánh xạ tùy tiện $$f:E\to S$$, đặt

$$
\sigma(f)=\{f^{-1}(B)\mid B\in\mathcal G\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các số ít nhất \(\sigma\) làm cho các quan sát đo được)</p>

Gia đình $$\sigma(f)$$ là đại số nhỏ nhất $$\sigma$$ trên $$E$$ làm cho $$f$$ đo được. Đối với một họ của các ánh xạ $$f_i:E\to(S_i,\mathcal G_i)$$, đại số nhỏ nhất $$\sigma$$ làm cho mỗi $$f_i$$ có thể đo là

$$
\sigma(f_i:i\in I)
=\sigma\bigl(\{f_i^{-1}(B)\mid i\in I,\ B\in\mathcal G_i\}\bigr).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một ánh xạ duy nhất, $$f^{-1}(S)=E$$. Bởi vì hình ảnh ngược đi lại với các bổ sung và hợp đếm được, sự bổ sung hoặc hợp đếm được của các thành viên của $$\sigma(f)$$ là một lần nữa hình ảnh ngược của một thành viên của $$\mathcal G$$. Do đó $$\sigma(f)$$ là một đại số $$\sigma$$, và $$f$$ có thể đo bằng lĩnh vực đó. Bất kỳ lĩnh vực $$\sigma$$ nào khác làm cho $$f$$ đo được phải chứa tất cả các hình ảnh ngược đó.

Đối với một họ ánh xạ, một miền $$\sigma$$-đại số được chấp nhận phải chứa các hình ảnh ngược cho mỗi chỉ số. Các $$\sigma$$-đại số sinh bởi các tập hợp làm cho mỗi ánh xạ đo được và được chứa trong mọi $$\sigma$$-đại số khác với thuộc tính đó.

</details>

Đối với ví dụ hai ném, hãy để $$X$$ ghi lại số đầu. Ba sợi $$X^{-1}(\{0\})$$, $$X^{-1}(\{1\})$$ và $$X^{-1}(\{2\})$$ là các tế bào của phân hoạch. Mỗi hình ảnh ngược của một tập con Borel của $$\mathbb R$$ là sự hợp nhất của các sợi này, và mỗi sự hợp nhất đó là hình ảnh ngược của một tập hợp hữu hạn của các phép đọc có thể. Do đó, $$\sigma(X)$$ chính xác là đại số tám sự kiện $$\sigma$$ được mô tả trước đây.

## Không gian đo được tích {#product-measurable-spaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sản phẩm \(\sigma\)-tự số)</p>

Đối với không gian đo $$(E,\mathcal F)$$ và $$(S,\mathcal G)$$, **sản phẩm $$\sigma$$-tự toán** trên $$E\times S$$ là

$$
\mathcal F\otimes\mathcal G
=\sigma\bigl(\{A\times B:A\in\mathcal F,\ B\in\mathcal G\}\bigr).
$$

Các bộ tạo là hình chữ nhật đo được. Các $$\sigma$$-đại số cũng chứa các tập được thu được bằng cách kết hợp hình chữ nhật thông qua các hoạt động tập hợp đếm.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hàm dự đoán và phối hợp)</p>

Để $$p_1(x,y)=x$$ và $$p_2(x,y)=y$$. Vậy thì

$$
\mathcal F\otimes\mathcal G=\sigma(p_1,p_2).
$$

Một ánh xạ $$h=(h_1,h_2)$$ từ một không gian đo đến $$E\times S$$ có thể đo được cho số liệu $$\sigma$$ nếu và chỉ khi cả hai ánh xạ phối hợp đều có thể đo.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các hình ảnh ngược chiếu $$p_1^{-1}(A)=A\times S$$ và $$p_2^{-1}(B)=E\times B$$ là hình chữ nhật đo được cho $$A\in\mathcal F$$ và $$B\in\mathcal G$$. Do đó, các dự đoán đo được được, vì vậy $$\sigma(p_1,p_2)\subseteq\mathcal F\otimes\mathcal G$$.

Mỗi hình chữ nhật tạo ra là $$A\times B=p_1^{-1}(A)\cap p_2^{-1}(B)$$. Những giao này thuộc về $$\sigma(p_1,p_2)$$, chứng minh sự bao gồm ngược.

Nếu $$h$$ đo được, thì cũng có $$h_1=p_1\circ h$$ và $$h_2=p_2\circ h$$. Ngược lại, nếu cả hai phối hợp đều đo được, thì $$h^{-1}(A\times B)=h_1^{-1}(A)\cap h_2^{-1}(B)$$ đo được cho mỗi hình chữ nhật tạo ra. Kiểm tra máy phát điện cho phép đo $$h$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sản phẩm của gia đình sinh sản)</p>

Giả sử $$\mathcal F=\sigma(\mathcal A)$$ và $$\mathcal G=\sigma(\mathcal C)$$. Vậy thì

$$
\sigma\bigl(\{A\times C:A\in\mathcal A,\ C\in\mathcal C\}\bigr)
\subseteq\mathcal F\otimes\mathcal G.
$$

Sự bình đẳng có hiệu lực nếu $$E\in\mathcal A$$ và $$S\in\mathcal C$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi hình chữ nhật tạo ở bên trái thuộc về số sản phẩm $$\sigma$$-tập toán, chứng minh sự bao gồm. Bây giờ giả sử hai gia đình sinh sản chứa toàn bộ không gian của họ. Sau đó, số số số trái $$\sigma$$ chứa $$A\times S$$ và $$E\times C$$ cho tất cả $$A\in\mathcal A$$ và $$C\in\mathcal C$$. Đây là hình ảnh ngược của các máy tạo yếu tố dưới hai dự đoán. Thử nghiệm máy phát điện làm cho cả hai dự đoán có thể đo được cho số toán $$\sigma$$ bên trái. Vì sản phẩm $$\sigma$$-đại số là nhỏ nhất làm cho cả hai dự đoán đo được, sự bao gồm ngược tiếp theo.

</details>

Đối với các biến cố khác rỗng $$A\subset E$$ và $$B\subset S$$, sản phẩm $$\sigma(\{A\})\otimes\sigma(\{B\})$$ có bốn ô khác rỗng, được lấy bằng cách kết hợp $$A,A^c$$ với $$B,B^c$$. Do đó, nó có 16 thành viên. Bắt đầu từ hình chữ nhật $$A\times B$$ chỉ cung cấp bốn bộ, bởi vì nó phân biệt hình chữ nhật đó với bổ sung của nó. Thêm toàn bộ không gian vào mỗi gia đình tạo ra để lại mỗi yếu tố $$\sigma$$-tế toán không thay đổi và cung cấp các dải cần thiết trong định lý.

<!-- ### Các phần và hình chéo đo được

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Các phần)</p>

Đối với $$D\subseteq E\times S$$, số **các phần** ở $$x\in E$$ và $$y\in S$$ là

$$
D_x=\{v\in S:(x,v)\in D\},\qquad
D^y=\{u\in E:(u,y)\in D\}.
$$

Đối với một hàm trên sản phẩm, các phần tương ứng xác định một phối hợp và để biến khác tự do.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đo được của các lát cắt)</p>

Nếu là $$D\in\mathcal F\otimes\mathcal G$$, thì là $$D_x\in\mathcal G$$ và $$D^y\in\mathcal F$$ cho mỗi $$x,y$$. Nếu $$h:E\times S\to T$$ có thể đo bằng số toán tử sản phẩm $$\sigma$$ trên miền của nó, thì $$h(x,\cdot)$$ và $$h(\cdot,y)$$ có thể đo cho mỗi tọa độ cố định.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$x\in E$$ và xác định $$a_x(v)=(x,v)$$. Đối với một hình chữ nhật đo được $$A\times B$$, hình ảnh ngược dưới $$a_x$$ bằng $$B$$ nếu không $$x\in A$$ và $$\varnothing$$. Do đó, $$a_x$$ có thể đo bằng thử nghiệm máy phát điện. Cùng kiểm tra cho $$b_y(u)=(u,y)$$ cho thấy hoặc $$A$$ hoặc $$\varnothing$$, do đó $$b_y$$ đo được. Các phần được đặt là $$D_x=a_x^{-1}(D)$$ và $$D^y=b_y^{-1}(D)$$. Các phần chức năng là $$h\circ a_x$$ và $$h\circ b_y$$, có thể đo bằng thành phần.

</details>

Ví dụ, nếu $$A\times B$$ khác rỗng và có thể đo được, chọn $$x\in A$$ và $$y\in B$$. Các phần tương ứng là $$B$$ và $$A$$, vì vậy cả hai yếu tố đều đo được. Hipoteis khác rỗng là quan trọng bởi vì một sản phẩm trống có các phần trống không bất kể yếu tố khác của nó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đường chéo đo được)</p>

Một không gian đo $$(S,\mathcal G)$$ có **Đường độ đo lường** nếu

$$
\Delta_S=\{(x,x):x\in S\}\in\mathcal G\otimes\mathcal G.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đường chéo, sự tách điểm và đồ thị)</p>

1. Đường chéo của $$(S,\mathcal G)$$ có thể đo chính xác khi một số gia đình có tính $$(B_n)$$ của các tập đo được tách điểm. Điều này có nghĩa là đối với bất kỳ $$x,y$$ khác nhau, khoảng $$B_n$$ chứa chính xác một trong số chúng.
2. Nếu đường vạch có thể đo, mỗi đơn vị đều có thể đo. Hơn nữa, nếu $$f:(E,\mathcal F)\to(S,\mathcal G)$$ đo được, thì biểu đồ của nó thuộc về $$\mathcal F\otimes\mathcal G$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu một họ đo đếm được tách điểm, thì

$$
\Delta_S=\bigcap_n\bigl[(B_n\times B_n)\cup(B_n^c\times B_n^c)\bigr].
$$

Mỗi cặp đường vạch có thành viên phù hợp trong mọi tập $$B_n$$, và mỗi cặp điểm khác nhau không đồng ý trên ít nhất một bài kiểm tra thành viên. Do đó sự bình đẳng tồn tại và đường chéo đo được.

Ngược lại, giả sử là $$\Delta_S\in\mathcal G\otimes\mathcal G$$. Bằng sự phụ thuộc đếm được vào các bộ tạo, đường chéo thuộc về đại số $$\sigma$$ được tạo ra bởi một họ đếm được hình chữ nhật đo lường $$A_n\times B_n$$. Nếu $$x,y$$ khác nhau có cùng thành viên trong mỗi $$B_n$$, thì $$(x,x)$$ và $$(x,y)$$ sẽ có cùng thành viên trong mỗi hình chữ nhật $$A_n\times B_n$$. Gia đình các tập con của $$S\times S$$ mà hai cặp này có thành viên tương ứng là một đại số $$\sigma$$. Nó được đóng đối với sự hợp nhất bổ sung và có tính toán vì các hoạt động đó giữ nguyên sự đồng thuận. Do đó, hai cặp sẽ có thành viên phù hợp trong chính đường vạch. Điều đó là không thể vì chỉ có $$(x,x)$$ thuộc về đường chọc. Do đó, gia đình đếm được của các tập hợp phối hợp thứ hai tách điểm.

Phần của $$\Delta_S$$ ở $$x$$ là $$\{x\}$$, vì vậy nó đo được. Đối với biểu đồ, sử dụng $$H:E\times S\to S\times S$$ được định nghĩa bởi $$H(x,y)=(f(x),y)$$. Điểm phối hợp đầu tiên của nó là sự kết hợp của dự đoán đầu tiên với $$f$$, và điểm phối hợp thứ hai của nó là một dự đoán. Cả hai đều đo được, vì vậy $$H$$ là đo được. Hình ảnh ngược của nó là $$\Delta_S$$ chính xác là $$\{(x,f(x)):x\in E\}$$, chứng minh khả năng đo đồ thị.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng ví dụ · Các phần có thể đo không đồng nghĩa với khả năng đo lường sản phẩm</summary>

Cho một bộ không đếm được $$S$$ số đếm được $$\sigma$$-đại số $$\mathcal C_S$$. Đối với mỗi bộ trong một họ đếm được từ $$\mathcal C_S$$, chọn bên đếm được của nó, hoặc bộ hoặc bổ sung của nó. Sự hợp nhất của những bên này là đáng kể. Bất kỳ hai điểm nào bên ngoài hợp đều đồng ý về mọi bài kiểm tra thành viên trong gia đình. Do đó, không có gia đình nào phân tách các điểm như vậy, và đường vạch không ở $$\mathcal C_S\otimes\mathcal C_S$$. Tuy nhiên, mỗi phần của đường vạch là một đơn vị và có thể đo bằng $$\mathcal C_S$$.

</details> -->

<!-- ### Sản phẩm chung

Đối với một họ không gian độ đo $$(E_i,\mathcal F_i)_{i\in I}$$, số nhân $$\sigma$$-tự toán trên $$\prod_{i\in I}E_i$$ được tạo ra bởi **Dầu**

$$
\{x:x_j\in A_j\text{ for every }j\in J\},
\qquad J\subseteq I\text{ finite},\quad A_j\in\mathcal F_j.
$$

Mỗi xi-lanh là một giao hữu hạn của bộ $$p_j^{-1}(A_j)$$, và các hình ảnh ngược có liên kết đơn chính là xi-lanh. Do đó, số lượng $$\sigma$$ là chính xác $$\sigma(p_i:i\in I)$$. Một bản đồ vào sản phẩm có thể đo được nếu và chỉ khi mọi hàm phối hợp có thể đo được. Thật vậy, hình ảnh ngược của mỗi xi-lanh dưới bản đồ là giao hữu hạn của các hình ảnh ngược phối hợp tương ứng. Ngược lại, các tọa độ là các thành phần với các dự đoán đo được. Đối với một tập hợp chỉ số hữu hạn, đây là đại số $$\sigma$$ được tạo ra bởi các sản phẩm của các tập hợp có thể đo trong các yếu tố.

Các định vị liên kết $$j$$ tại $$u\in E_j$$ xác định một bản đồ đưa từ sản phẩm của các yếu tố khác vào sản phẩm đầy đủ. Điểm phối hợp thứ $$j$$ của nó là không đổi ở $$u$$, và các điểm phối hợp khác là một dự đoán. Các bản đồ liên tục đo được bởi vì hình ảnh ngược của chúng hoặc trống hoặc toàn bộ miền. Vì vậy, thử nghiệm phối hợp cho thấy bản đồ chèn là đo được. Hình ảnh ngược và các thành phần với bản đồ này cung cấp các phần đo được của các bộ và chức năng có thể đo.

Đối với một quá trình stochastic $$(X_t)_{t\in I}$$ với không gian trạng thái $$S$$, bản đồ liên quan đến $$S^I$$ gửi kết quả đến quỹ đạo của nó. Dưới số liệu $$\sigma$$ của hệ số, tính đo phối hợp chính xác là điều cần thiết để bản đồ quỹ đạo có thể đo được.

## Tích Borel và không gian Euclid

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sản phẩm của Borel \(\sigma\)-đại số)</p>

Đưa $$E\times S$$ tôpô sản phẩm. Vậy thì

$$
\mathcal B(E)\otimes\mathcal B(S)\subseteq\mathcal B(E\times S).
$$

Sự bình đẳng có thể tồn tại nếu cả hai yếu tố đều có tính thứ hai. Đặc biệt, nó có thể được sử dụng cho các không gian métric tách rời và $$\mathcal B(\mathbb R^n)=\mathcal B(\mathbb R)^{\otimes n}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các dự đoán phối hợp là liên tục trong tôpô sản phẩm, do đó Borel đo được. Mỗi hình chữ nhật Borel là giao của hai hình ảnh ngược chiếu, vì vậy nó là Borel trong sản phẩm. Do đó, sản phẩm được tạo ra $$\sigma$$-đại số được chứa trong $$\mathcal B(E\times S)$$.

Nếu hai không gian có cơ sở đếm được, hình chữ nhật được tạo ra từ các bộ cơ bản của chúng tạo thành một cơ sở đếm được cho tôpô sản phẩm. Mỗi bộ sản phẩm mở là một hợp của một họ con của cơ sở đếm được này và do đó là trong $$\mathcal B(E)\otimes\mathcal B(S)$$. Lấy các tạo ra $$\sigma$$-đại số cung cấp sự bao gồm ngược.

Trong không gian métric có thể tách rời, chọn một bộ đếm mật độ $$D$$. Các hình cầu có trung tâm ở $$D$$ và bán kính hợp lý tích cực tạo thành một cơ sở đếm được. Thật vậy, cho $$x\in B(x,r)$$ chọn $$a\in D$$ với $$d(a,x)<r/3$$, rồi một lý tưởng $$s$$ với $$d(a,x)<s<r-d(a,x)$$. Ta có $$x\in B(a,s)\subseteq B(x,r)$$ bằng bất đẳng thức tam giác. Điều này chứng minh là căn bản của bất cứ lân cận nào. Cuối cùng, tôpô Euclidean đồng ý với tôpô sản phẩm hữu hạn từ đường thực, và các sản phẩm hữu hạn của các cơ sở đếm được là đếm được, cho phép sự bình đẳng được tuyên bố trên $$\mathbb R^n$$. [Không gian Topological · Tôpô sản phẩm]({{ '/vi/writing/probability/topo-space/#product-topologies' | relative_url }})

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Các sản phẩm có thể được bao gồm nghiêm ngặt</summary>

Hãy để $$S=\mathcal P(\mathbb R)$$ với tôpô riêng biệt. Sau đó $$S\times S$$ với tôpô sản phẩm là riêng biệt bởi vì mỗi đơn vị là sản phẩm của hai đơn vị mở. Do đó, đường vạch là Borel cho tôpô sản phẩm. Một họ phụ của $$S$$ có thể phân biệt tối đa nhiều điểm như có chuỗi nhị phân, bằng cách gán cho mỗi điểm chuỗi các bit thành viên. Sự cardinality này là của $$\mathbb R$$, trong khi $$S$$ có sự cardinality nghiêm ngặt lớn hơn bởi định lý Cantor. Do đó, không có gia đình đếm được tách ra tất cả các điểm của $$S$$. Nguyên tắc đường chéo đo được cho $$\Delta_S\notin\mathcal B(S)\otimes\mathcal B(S)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Đường chéo đo được trong không gian Hausdorff có cơ sở đếm được)</p>

Nếu $$S$$ là Hausdorff và đếm thứ hai, thì đường vạch của nó thuộc về $$\mathcal B(S)\otimes\mathcal B(S)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự tách biệt Hausdorff làm cho đường vạch đóng trong tôpô sản phẩm, do đó đường vạch thuộc về $$\mathcal B(S\times S)$$. Sự tính toán thứ hai xác định đại số Borel $$\sigma$$ này với $$\mathcal B(S)\otimes\mathcal B(S)$$. [Không gian tôpô · không gian Hausdorff và đường chéo]({{ '/vi/writing/probability/topo-space/#product-topologies' | relative_url }})

</details> -->

## Các phép toán trên hàm đo được giá trị thực {#operations-on-real-valued-measurable-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các phép toán trên hàm đo được)</p>

Nếu $$f,g:E\to\mathbb R$$ đo được và $$a\in\mathbb R$$ thì $$f+g$$, $$f-g$$, $$fg$$ và $$af$$ đo được. Nếu $$g$$ không phải là không bằng 0, thì $$f/g$$ có thể đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Bằng thử nghiệm phối hợp, $$x\mapsto(f(x),g(x))$$ có thể đo bằng các giá trị ở $$\mathbb R^2$$ được trang bị với sản phẩm Borel $$\sigma$$-đại số. Đây là đại số Borel $$\sigma$$ của Euclidean. Thêm, trừ và nhân trên $$\mathbb R^2$$ là liên tục, vì vậy chúng có thể đo bằng Borel. Kết hợp các hoạt động này với cặp hàm sẽ mang lại $$f+g$$, $$f-g$$ và $$fg$$. Tương tự như vậy, $$t\mapsto at$$ là liên tục và cho phép đo $$af$$ theo thành phần.

Nếu $$g$$ không phải là 0 ở đâu, hãy coi nó như một ánh xạ vào $$\mathbb R\setminus\{0\}$$. Ánh xạ này đo được cho số liệu Borel $$\sigma$$-đại số: hình ảnh ngược của một dấu vết phù hợp với hình ảnh ngược của tập hợp Borel môi trường tương ứng vì tất cả các giá trị của $$g$$ nằm trong không gian phụ. Chức năng tương ứng là liên tục trên không gian phụ đó, do đó $$1/g$$ đo được. Bội hàm này bằng $$f$$ sẽ là $$f/g$$.

</details>

Đặc biệt, các hàm đo giá trị thực trên $$E$$ tạo thành một không gian vectơ thực dưới sự cộng điểm và nhân đúc quy mô. Các hàm đo bị chặn tạo thành một không gian phụ, vì tổng số các hàm giới hạn và nhân đúc của một hàm giới hạn bị chặn. Trên một miền khác rỗng, tiểu không gian này mang theo chuẩn tối cao $$\lVert f\rVert_\infty=\sup_{x\in E}\lvert f(x)\rvert$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các giới hạn hướng điểm đo được)</p>

Nếu mỗi $$f_n:E\to\mathbb R$$ đo được và $$f_n(x)\to f(x)\in\mathbb R$$ cho mỗi $$x\in E$$, thì $$f$$ đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với bất kỳ $$a\in\mathbb R$$,

$$
\{f<a\}
=\bigcup_{\substack{q\in\mathbb Q\\q<a}}\;
  \bigcup_{N=1}^\infty\
  \bigcap_{n\ge N}\{f_n\le q\}.
$$

Nếu $$f(x)<a$$, chọn một $$q$$ hợp lý với $$f(x)<q<a$$. Sự hội tụ đảm bảo rằng $$f_n(x)\le q$$ cho tất cả đủ lớn $$n$$. Ngược lại, các giới hạn cuối cùng $$f_n(x)\le q<a$$ có nghĩa là $$f(x)\le q<a$$ bằng cách lấy giới hạn thực. Điều này chứng minh danh tính.

Mỗi bộ bên phải được xây dựng bằng các hoạt động đếm được từ các bộ ngưỡng đo lường. Do đó, $$\{f<a\}$$ đo được. Vì các tia trái mở tạo ra $$\mathcal B(\mathbb R)$$, thử nghiệm máy phát điện cho phép đo $$f$$.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
