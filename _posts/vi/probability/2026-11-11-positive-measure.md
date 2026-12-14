---
title: "Nền tảng – Độ đo dương"
slug: positive-measure
topics: [probability]
order: 50
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Bài này nghiên cứu các cấu trúc đặc biệt trong lý thuyết độ đo như $$\lambda-\text{system}$$ và $$\pi-\text{system}$$, rồi xét sự tồn tại và tính duy nhất của độ đo dương trên một $$\sigma-\text{algebra}$$. Đây là phần nâng cao, sinh viên có thể bỏ qua ở lượt đọc đầu tiên.

Cố định một tập $$\Omega$$. Ta bắt đầu từ các họ tập con của $$\Omega$$ và xét những phép toán tập hợp nào giữ kết quả trong từng họ. Trong toàn bài, $$\mathcal A \in \mathcal P (\Omega)$$, $$A^c=\Omega\setminus A$$ và $$\sqcup$$ ký hiệu hợp rời nhau.

## Các π-hệ {#π-systems}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hệ thống \(\pi\))</p>

A **$$\pi-\text{system}$$** là một họ khác rỗng $$\mathcal P\subseteq \mathcal P(\Omega)$$ đáp ứng các định nghĩa sau:

1. $$\varnothing\ne\mathcal P$$.

2. $$\forall A,B\in\mathcal P,\qquad A\cap B\in\mathcal P$$.

</div>

Như trong [Không gian đo được]({{ '/vi/writing/probability/measurable-space/' | relative_url }}), viết $$\mathbb N=\{1,2,\ldots\}$$. Ở đây $$\mathcal P(\Omega)$$ là tập lũy thừa, trong khi $$\mathcal P$$ đơn giản chỉ định hệ thống $$\pi$$ được giới thiệu ở trên. Quy tắc xác định liên quan đến hai bộ, nhưng nó là tự nhiên để mở rộng đến bất kỳ danh sách hữu hạn khác rỗng rỗng. Mô hình đầu tiên là $$A_1\cap A_2$$, thuộc hệ thống. Giữa kết quả đó với $$A_3$$ và tiếp tục. Bằng cách gây ra,

$$
\bigcap_{i=1}^n A_i\in\mathcal P, \quad \forall n \ge 1
$$

**Ví dụ.** Mức trống và tất cả các khoảng bán mở bị chặn $$(a,b]$$ tạo thành một hệ thống $$\pi$$ trên $$\mathbb R$$. Đối với hai khoảng như vậy, đặt $$u=\max(a,c)$$ và $$v=\min(b,d)$$. Một điểm thuộc về cả hai khoảng chính xác khi nó nghiêm ngặt trên $$u$$ và tối đa là $$v$$:

$$
(a,b]\cap(c,d]=
\begin{cases}
(u,v], & u<v,\\
\varnothing, & u\ge v.
\end{cases}
$$

Sự bổ sung của một khoảng cách giới hạn nằm ngoài họ này, và sự kết hợp của hai khoảng cách tách biệt cũng nằm ngoài nó. Ví dụ này tách biệt việc đóng đối với giao từ việc đóng đối với bổ sung và liên đoàn.

## Các λ-hệ {#λ-systems}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hệ thống \(\lambda\) hoặc hệ thống Dynkin)</p>

Một **$$\lambda-\text{system}$$** (hoặc **Hệ thống Dynkin**) là một họ $$\mathcal L\subseteq \mathcal P(\Omega)$$ đáp ứng các định nghĩa sau:

1. $$\Omega\in\mathcal L$$.

2. $$\forall A\in\mathcal L, A^c\in\mathcal L$$.

3. Đối với mỗi chuỗi tách đôi $$(A_n)_{n\ge1}$$ trong $$\mathcal L$$, $$\displaystyle\bigcup_{n=1}^{\infty}A_n\in\mathcal L$$.

</div>

Nói cách khác, $$\lambda-\text{system}$$ là một họ tập hợp được đóng đối với các nhà khai thác hợp có tính toán hữu hạn. Ta cũng có một cách tương đương khác để xác định $$\lambda-\text{system}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Một định nghĩa tương đương của \(\lambda\)-hệ)</p>

Một họ $$\mathcal L\subseteq\mathcal P(\Omega)$$ là một họ **Hệ thống $$\lambda$$** nếu và chỉ khi nó đáp ứng các điều kiện sau:

1. $$\mathcal L\ne\varnothing$$.
2. $$A\in\mathcal L\ \Longrightarrow\ A^c\in\mathcal L$$.
3. Đối với bất kỳ gia đình chia đôi hữu hạn hoặc vô hạn nào $$(A_i)_{i\in I}$$ trong $$\mathcal L$$, $$\displaystyle\bigcup_{i\in I} A_i\in\mathcal L$$.

Theo cả hai định nghĩa, $$\Omega,\varnothing\in\mathcal L$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử trước tiên rằng gia đình đáp ứng các định nghĩa của hệ thống Dynkin. Kể từ năm $$\Omega\in\mathcal L$$, gia đình không còn trống rỗng. Lấy bổ sung sẽ cho ra $$\varnothing=\Omega^c\in\mathcal L$$. Tự định của hợp rời nhau đếm được cũng áp dụng cho một họ rời nhau hữu hạn $$A_1,\ldots,A_m$$: đặt $$A_n=\varnothing$$ cho $$n>m$$, vì vậy

$$
\bigcup_{i=1}^m A_i=\bigcup_{n=1}^{\infty} A_n\in\mathcal L.
$$

Ngược lại, giả sử ba điều kiện được nêu là đúng. Chọn $$A\in\mathcal L$$ bằng khác rỗng. Kết thúc dưới bổ sung cho $$A^c\in\mathcal L$$. Kể từ năm $$A\cap A^c=\varnothing$$, việc đóng trong các công ty hợp rời nhau được tính đến là $$\Omega=A\sqcup A^c\in\mathcal L$$. Lấy bổ sung của nó sẽ mang lại $$\varnothing\in\mathcal L$$. Các tính chất đóng giả định, cùng với thành viên của toàn bộ không gian, cho thấy rằng $$\mathcal L$$ là một hệ thống $$\lambda$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sự khác biệt và giới hạn đơn tông)</p>

Cho $$\mathcal L\subseteq\mathcal P(\Omega)$$ là một hệ thống $$\lambda$$.

1. **Sự khác biệt đinh bẩn.** Đối với tất cả $$A,B\in\mathcal L$$,

   $$
   A\subseteq B\ \Longrightarrow\ B\setminus A\in\mathcal L.
   $$

2. **Tăng số hợp.** Đối với mỗi chuỗi $$(A_n)_{n\ge1}$$ trong $$\mathcal L$$,

   $$
   \bigl(\forall n\in\mathbb N,\ A_n\subseteq A_{n+1}\bigr)
   \ \Longrightarrow\ \bigcup_{n=1}^{\infty}A_n\in\mathcal L.
   $$

3. **Giảm đường giao nhau.** Đối với mỗi chuỗi $$(A_n)_{n\ge1}$$ trong $$\mathcal L$$,

   $$
   \bigl(\forall n\in\mathbb N,\ A_{n+1}\subseteq A_n\bigr)
   \ \Longrightarrow\ \bigcap_{n=1}^{\infty}A_n\in\mathcal L.
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tự kiện bổ sung cho $$B^c\in\mathcal L$$. Kể từ $$A\subseteq B$$, ta có $$A\cap B^c=\varnothing$$. Kết thúc trong các công ty hợp và bổ sung kết thúc

$$
A\sqcup B^c\in\mathcal L
\quad\Longrightarrow\quad
B\setminus A=(A\sqcup B^c)^c\in\mathcal L.
$$

Định nghĩa $$D_1=A_1$$ và $$D_n=A_n\setminus A_{n-1}$$ cho $$n\ge2$$. Bằng cách đóng đối với sự khác biệt tổ, mỗi $$D_n$$ thuộc về $$\mathcal L$$. Đối với $$i<j$$, ta có $$D_i\subseteq A_i\subseteq A_{j-1}$$, trong khi $$D_j\cap A_{j-1}=\varnothing$$. Do đó $$D_i\cap D_j=\varnothing$$. Ngoài ra, $$A_m=\bigsqcup_{n=1}^m D_n$$ cho mỗi $$m\ge1$$, do đó, các phân tử hợp rời nhau đếm được đưa ra

$$
\bigcup_{m=1}^{\infty}A_m
=\bigsqcup_{n=1}^{\infty}D_n\in\mathcal L.
$$

Đặt $$B_n=A_n^c\in\mathcal L$$. Việc bao gồm $$A_{n+1}\subseteq A_n$$ cho ra $$B_n\subseteq B_{n+1}$$. Bằng cách đóng đối với sự gia tăng của các hợp, $$\bigcup_{n=1}^{\infty}B_n\in\mathcal L$$. Việc thực hiện định luật De Morgan và bổ sung cho

$$
\bigcap_{n=1}^{\infty}A_n
=\left(\bigcup_{n=1}^{\infty}B_n\right)^c\in\mathcal L.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tầng monotone)</p>

A **lớp đơn âm** là một họ $$\mathcal M\subseteq \mathcal P(\Omega)$$ đáp ứng các điều kiện sau đây cho mỗi chuỗi $$(A_n)_{n\ge1}$$ trong $$\mathcal M$$:

1. $$A_1\subseteq A_2\subseteq\cdots\ \Longrightarrow\ \displaystyle\bigcup_{n=1}^{\infty} A_n\in\mathcal M$$.

2. $$A_1\supseteq A_2\supseteq\cdots\ \Longrightarrow\ \displaystyle\bigcap_{n=1}^{\infty} A_n\in\mathcal M$$.

</div>

Đề xuất cho thấy rằng mỗi hệ thống $$\lambda$$ là một lớp đơn tòn. Có một sự ngược lại hữu ích: nếu một lớp đơn âm chứa $$\Omega$$ và bị đóng trong các sự khác biệt tổ hợp, đó là hệ thống $$\lambda$$. Thực tế, sử dụng $$\Omega\setminus A$$ cho bổ sung. Đối với phân khúc $$A,B$$, việc bao gồm $$B\subseteq A^c$$ cho ra $$A^c\setminus B$$ trong lớp, bổ sung của nó là $$A\cup B$$. Lặp lại quy tắc liên đoàn rời nhau hữu hạn này và áp dụng việc đóng liên đoàn tăng lên cho các liên đoàn một phần của chuỗi rời nhau.

**Ví dụ.** Trong $$\Omega=\{1,2,3,4\}$$, lấy $$\varnothing$$, $$\Omega$$ và mỗi tập con hai yếu tố. Các chất bổ sung vẫn ở trong gia đình. Hai thành viên hai yếu tố rời nhau đã làm $$\Omega$$ kiệt sức, vì vậy mỗi hiệp hội rời nhau vẫn ở trong gia đình. Tuy nhiên, $$\{1,2\}\cap\{1,3\}=\{1\}$$ nằm bên ngoài nó. Do đó, một hệ thống $$\lambda$$ không thể là một hệ thống $$\pi$$.

## Các nửa đại số {#semi-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân số)</p>

A **phân số** là một họ $$\mathcal S\subseteq \mathcal P(\Omega)$$ đáp ứng các nguyên tắc sau:

1. $$\varnothing,\Omega\in\mathcal S$$.

2. $$\forall A,B\in\mathcal S,\qquad A\cap B\in\mathcal S$$.

3. Đối với mỗi $$A\in\mathcal S$$, có đôi một rời nhau $$B_1,\ldots,B_m\in\mathcal S$$ với $$m\ge1$$ như vậy là $$A^c=\bigsqcup_{i=1}^m B_i$$.

</div>

Mỗi phân số là một hệ thống $$\pi$$. Tính chất bổ sung của nó cho phép bổ sung bao gồm một số mảnh cơ bản.

**Ví dụ.** Trên $$\mathbb R$$, lấy $$\varnothing$$, $$\mathbb R$$, tất cả các khoảng cách bị chặn là $$(a,b]$$, và các tia $$(-\infty,b]$$ và $$(a,\infty)$$. Giữa hai thành phần khác rỗng giữ cho điểm cuối dưới lớn hơn và điểm cuối trên nhỏ hơn, với tập hợp trống là kết quả có thể. Đối với một thành phần bị giới hạn, bổ sung có sự phân hủy rời nhau

$$
(a,b]^c=(-\infty,a]\sqcup(b,\infty).
$$

Một tia có tia đối lập như là sự bổ sung của nó. Điều này cho ra một số phân số. Bởi vì sự bổ sung hai tia của một khoảng khác rỗng bị giới hạn nằm ngoài gia đình, nó cũng cung cấp một ví dụ về một số phân số không tuân thủ quy tắc bổ sung của hệ thống $$\lambda$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đại số)</p>

Một **đại số tập hợp** là một họ khác rỗng $$\mathcal A\subseteq \mathcal P(\Omega)$$ đáp ứng các định nghĩa sau:

1. $$\forall A\in\mathcal A,\qquad A^c\in\mathcal A$$.

2. $$\forall A,B\in\mathcal A,\qquad A\cup B\in\mathcal A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các đại số sinh bởi một nửa đại số)</p>

Cho $$\mathcal S\subseteq\mathcal P(\Omega)$$ là một nửa đại số. Định nghĩa

$$
\mathcal A=\left\{
\bigsqcup_{i=1}^{m} S_i :
m\in\mathbb N,\ S_1,\ldots,S_m\in\mathcal S
\text{ are pairwise disjoint}
\right\}.
$$

1. **- Thử toán.** $$\mathcal A$$ là một đại số trên $$\Omega$$ và $$\mathcal S\subseteq\mathcal A$$.
2. **Tâm hụt.** Đối với bất kỳ đại số nào $$\mathcal B$$ trên $$\Omega$$, $$\mathcal S\subseteq\mathcal B\ \Longrightarrow\ \mathcal A\subseteq\mathcal B$$.
3. **Tạo ra $$\sigma$$-đại số.** $$\sigma(\mathcal A)=\sigma(\mathcal S)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vụ $$m=1$$ cho thấy $$\mathcal S\subseteq\mathcal A$$, do đó là $$\Omega\in\mathcal A$$. Đối với số $$A,B\in\mathcal A$$, chọn đại diện

$$
A=\bigsqcup_{i=1}^m A_i,\qquad B=\bigsqcup_{j=1}^r B_j,
\qquad A_i,B_j\in\mathcal S.
$$

Việc phân phối giao thông qua các công ty hợp cho

$$
A\cap B=\bigsqcup_{i=1}^m\bigsqcup_{j=1}^r(A_i\cap B_j).
$$

Mỗi mảnh thuộc về $$\mathcal S$$ bằng cách đóng giao. Nếu hai cặp chỉ số khác nhau, thì chỉ số đầu tiên của chúng khác nhau hoặc chỉ số thứ hai của chúng khác nhau. Trong trường hợp đầu tiên, hai mảnh nằm trong rời nhau $$A_i$$. Trong trường hợp thứ hai, chúng nằm trong khu vực tách biệt $$B_j$$. Do đó, hợp được hiển thị là rời nhau và thuộc về $$\mathcal A$$.

Theo định nghĩa phụ kiện phân số, mỗi $$A_i^c$$ là một hợp rời nhau hữu hạn của các thành viên của $$\mathcal S$$, do đó thuộc về $$\mathcal A$$. Việc lặp lại quy tắc giao nhị phân vừa được chứng minh và áp dụng định luật De Morgan sẽ cho

$$
A^c=\bigcap_{i=1}^m A_i^c\in\mathcal A.
$$

Cuối cùng, $$A\cup B=(A^c\cap B^c)^c\in\mathcal A$$. Điều này thiết lập các axiom bổ sung và hợp nhị phân.

Cho $$\mathcal B$$ là bất kỳ đại số nào chứa $$\mathcal S$$. Nếu $$A\in\mathcal A$$, mỗi mảnh trong đại diện định nghĩa của nó thuộc về $$\mathcal S\subseteq\mathcal B$$. Việc đóng của $$\mathcal B$$ trong các công ty hữu hạn mang lại $$A\in\mathcal B$$. Do đó $$\mathcal A\subseteq\mathcal B$$.

Bởi vì $$\mathcal S\subseteq\mathcal A$$, ta có $$\sigma(\mathcal S)\subseteq\sigma(\mathcal A)$$. Ngược lại, $$\sigma(\mathcal S)$$ là một đại số có chứa $$\mathcal S$$, vì vậy tối thiểu cho $$\mathcal A\subseteq\sigma(\mathcal S)$$. Vì $$\sigma(\mathcal S)$$ là một đại số $$\sigma$$, điều này có nghĩa là $$\sigma(\mathcal A)\subseteq\sigma(\mathcal S)$$.

</details>

Mỗi $$\sigma$$ là cả một hệ thống $$\pi$$ và một hệ thống $$\lambda$$. Sự phản ứng ngược sử dụng các quy tắc đóng **cả hai**:

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Một hệ π cũng là hệ λ)</p>

Nếu một họ $$\mathcal C$$ là cả một hệ thống $$\pi$$ và một hệ thống $$\lambda$$, thì đó là một hệ số $$\sigma$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các quy tắc về hệ thống $$\lambda$$ cho biết $$\Omega$$ và đóng đối với bổ sung. Cùng với quy tắc giao cắt hệ thống $$\pi$$, định luật De Morgan cho phép tính đóng đối với hợp hữu hạn. Đối với một chuỗi tùy tiện $$A_n\in\mathcal C$$, đặt $$F_n=\bigcup_{j=1}^n A_j$$. Mỗi $$F_n$$ là trong $$\mathcal C$$, và $$F_n\subseteq F_{n+1}$$. Việc đóng hợp tăng lên từ các quy tắc của hệ thống $$\lambda$$ cho

$$
\bigcup_{n=1}^{\infty}A_n=\bigcup_{n=1}^{\infty}F_n\in\mathcal C.
$$

Điều này xác minh tất cả các quy tắc $$\sigma$$ của đại số.

</details>

Cũng lập luận hợp một phần cho thấy rằng **đại số là một lớp đơn điệu** là một đại số $$\sigma$$. Chỉ riêng kết thúc hữu hạn là yếu hơn: các tập con hữu hạn và có phần bù hữu hạn của $$\mathbb N$$ tạo thành một đại số, nhưng sự hợp nhất của các số nguyên đơn lẻ không phải là hữu hạn hoặc có phần bù hữu hạn.

Định lý của Dynkin giờ đây là cầu nối giữa hai quy tắc đóng. Bắt đầu từ một hệ thống $$\pi$$, nó cho thấy rằng hệ thống nhỏ nhất $$\lambda$$ chứa nó cũng đóng bên dưới giao, và do đó là lập số $$\sigma$$ được tạo ra.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dynkin \(\pi\)–\(\lambda\) định lý)</p>

Nếu $$\mathcal P$$ là một hệ thống $$\pi$$ và $$\mathcal L$$ là một hệ thống $$\lambda$$ với $$\mathcal P\subseteq\mathcal L$$, thì $$\sigma(\mathcal P)\subseteq\mathcal L$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$\mathcal D$$ là giao điểm của tất cả các hệ thống $$\lambda$$ chứa $$\mathcal P$$. Các quy tắc đóng được áp dụng trong mỗi gia đình ở giao, vì vậy $$\mathcal D$$ là hệ thống nhỏ nhất $$\lambda$$. Vì $$\sigma(\mathcal P)$$ là một hệ thống $$\lambda$$, ta có $$\mathcal D\subseteq\sigma(\mathcal P)$$. Nó còn để cho thấy rằng $$\mathcal D$$ bị đóng bên dưới giao.

Đối với $$A\in\mathcal D$$, xác định

$$
\mathcal D_A=\{B\in\mathcal D:A\cap B\in\mathcal D\}.
$$

Đây là hệ thống $$\lambda$$. Nó chứa $$\Omega$$ vì $$A\cap\Omega=A$$. Đối với $$B\in\mathcal D_A$$, bộ $$A\cap B^c=A\setminus(A\cap B)$$ thuộc về $$\mathcal D$$ bằng cách đóng trong các sự khác biệt tổ. Đối với chuỗi rời nhau $$B_n$$ trong $$\mathcal D_A$$, các bộ $$A\cap B_n$$ là rời nhau và sự hợp nhất của chúng là $$A\cap\bigcup_n B_n$$. Điều này xác minh quy tắc đóng còn lại.

Khi $$A\in\mathcal P$$, đóng của $$\mathcal P$$ dưới giao sẽ mang lại $$\mathcal P\subseteq\mathcal D_A$$. Tối thiểu là $$\mathcal D_A=\mathcal D$$. Do đó, mỗi giao điểm của một tập từ $$\mathcal P$$ với một tập từ $$\mathcal D$$ nằm trong $$\mathcal D$$.

Đối với bất kỳ $$A\in\mathcal D$$ và $$B\in\mathcal P$$, lập luận đầu máy trước đó cho ra $$B\cap A\in\mathcal D$$. Theo đối xứng giao, $$\mathcal P\subseteq\mathcal D_A$$ hiện là dành cho mỗi $$A\in\mathcal D$$. Minimality lại đưa ra $$\mathcal D_A=\mathcal D$$, thiết lập đóng đối với giao cắt đôi.

Các sự bổ sung và giao thông đôi tạo ra các hợp hữu hạn. Đối với bất kỳ chuỗi $$B_n\in\mathcal D$$, các hợp hữu hạn $$\bigcup_{k=1}^n B_k$$ tạo ra một chuỗi tăng lên trong $$\mathcal D$$. Do đó, hợp của nó thuộc về $$\mathcal D$$. Điều này chứng minh rằng $$\mathcal D$$ là một đại số $$\sigma$$ và do đó bằng $$\sigma(\mathcal P)$$. Theo mức tối thiểu của nó, $$\mathcal D\subseteq\mathcal L$$.

</details>

## Độ đo dương {#positive-measures}

Bây giờ ta đã sẵn sàng để nghiên cứu các chức năng tập hợp đặc biệt trên các cấu trúc được đề cập ở trên.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tỷ lệ quá mức)</p>

Cho $$\mathcal A$$ là một đại số trên $$\Omega$$. A **dự đoán trước** là một hàm tập thể $$\mu_0:\mathcal A\to[0,\infty]$$ đáp ứng các định nghĩa sau:

1. $$\mu_0(\varnothing)=0$$.

2. Đối với mỗi chuỗi $$(A_n)_{n\ge1}$$ tách đôi trong $$\mathcal A$$ với $$\displaystyle\bigcup_{n=1}^\infty A_n\in\mathcal A$$,

   $$
   \mu_0\left(\bigcup_{n=1}^{\infty}A_n\right)=\sum_{n=1}^{\infty}\mu_0(A_n).
   $$

</div>

Trên một đại số $$\mathcal A$$, tính toán tính thêm áp dụng khi sự hợp của chuỗi rời nhau thuộc về $$\mathcal A$$. Trên một số $$\sigma$$-đại số $$\mathcal F$$, điều kiện thành viên này là tự động. Một mở rộng của $$\mu_0$$ là một độ đo $$\mu$$ trên $$\sigma(\mathcal A)$$ đáp ứng $$\mu(A)=\mu_0(A)$$ cho mỗi $$A\in\mathcal A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Động thái tích cực)</p>

Cho $$(\Omega,\mathcal F)$$ là một không gian đo được. Một **độ đo dương** là hàm $$\mu:\mathcal F\to[0,\infty]$$ đáp ứng các điều kiện sau:

1. $$\mu(\varnothing)=0$$.

2. Đối với mỗi chuỗi $$(A_n)_{n\ge1}$$ rời nhau bằng cặp trong $$\mathcal F$$,

   $$
   \mu\left(\bigcup_{n=1}^{\infty}A_n\right)=\sum_{n=1}^{\infty}\mu(A_n).
   $$

</div>

Sự khác biệt giữa một độ đo và một độ đo trước nằm trong hai điều:

1. Premeasure được định nghĩa trên một đại số nói chung, trong khi đo được định nghĩa trên một $$\sigma-\text{algebra}$$.

2. Vì đại số $$\mathcal A$$ ổn định trong các hợp hữu hạn, nó hàm ý rằng $$\bigcup_{i=1}^n A_i \in \mathcal A$$, trong khi điều này không cần thiết để có $$\bigcup_{i=1}^n A_i \in \mathcal A$$ khi $$\mathcal A$$ là $$\sigma-\text{algebra}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các tính chất cơ bản của tiền độ đo)</p>

Cho $$\mu_0$$ là một tiền định trên một đại số $$\mathcal A$$.

1. **Tính cộng hữu hạn.** Đối với cặp đôi chia cắt $$A_1,\ldots,A_m\in\mathcal A$$, $$\mu_0(\bigsqcup_{i=1}^m A_i)=\sum_{i=1}^m\mu_0(A_i)$$.
2. **Sự phân rã.** Đối với $$A,B\in\mathcal A$$, $$\mu_0(B)=\mu_0(A\cap B)+\mu_0(B\setminus A)$$.
3. **Tính đơn điệu.** $$A\subseteq B\ \Longrightarrow\ \mu_0(A)\le\mu_0(B)$$.
4. **Quy tắc khác biệt.** Nếu là $$\mu_0(B)<\infty$$, thì là $$\mu_0(B\setminus A)=\mu_0(B)-\mu_0(A\cap B)$$. Đặc biệt, nếu $$\mu_0(\Omega)<\infty$$, thì $$\mu_0(A^c)=\mu_0(\Omega)-\mu_0(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt chuỗi rời nhau hữu hạn bằng các tập rỗng và áp dụng tính thêm đếm được. Hợp hữu hạn thuộc về đại số, và các thuật ngữ bổ sung có khối lượng bằng không.

Hãy viết $$B=(A\cap B)\sqcup(B\setminus A)$$. Cả hai phần đều trong đại số. Sự gia tăng hữu hạn mang lại sự bình đẳng được tuyên bố.

Nếu là $$A\subseteq B$$, thì là $$A\cap B=A$$. Sự phân hủy rời nhau sau đó tạo ra $$\mu_0(B)=\mu_0(A)+\mu_0(B\setminus A)\ge\mu_0(A)$$.

Nếu $$\mu_0(B)<\infty$$, cả hai số hạng trong phân hủy rời nhau đều có giới hạn bởi sự đơn điệu. Khi trừ $$\mu_0(A\cap B)$$ đưa ra quy tắc khác biệt. Hãy lấy $$B=\Omega$$ để có được quy tắc bổ sung.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sự phụ gia và sự bao gồm hữu hạn – từ)</p>

1. Đối với một chuỗi $$(A_n)_{n\ge1}$$ trong $$\mathcal A$$ với $$U=\bigcup_{n\ge1}A_n\in\mathcal A$$, $$\mu_0(U)\le\sum_{n\ge1}\mu_0(A_n)$$.
2. Nếu $$A_1,\ldots,A_m\in\mathcal A$$ có tiền độ đo hữu hạn, thì

   $$
   \mu_0\!\left(\bigcup_{i=1}^m A_i\right)
   =\sum_{\varnothing\ne I\subseteq\{1,\ldots,m\}}
    (-1)^{\# I-1}\,\mu_0\!\left(\bigcap_{i\in I}A_i\right).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy để $$D_1=A_1$$ và $$D_n=A_n\setminus\bigcup_{i<n}A_i$$ cho $$n\ge2$$. Mỗi $$D_n$$ đều trong đại số. Các mảnh là đôi rời nhau, có hợp $$U$$, và thỏa mãn $$D_n\subseteq A_n$$. Do đó,

$$
\mu_0(U)=\sum_{n=1}^{\infty}\mu_0(D_n)
\le\sum_{n=1}^{\infty}\mu_0(A_n).
$$

Đối với sự bao gồm  – từ trừ hữu hạn, chia các hợp thành các tế bào theo thành viên trong $$A_1,\ldots,A_m$$. Các tế bào được chỉ mục bởi một bộ khác rỗng $$J$$ là

$$
C_J=\left(\bigcap_{j\in J}A_j\right)\setminus\bigcup_{i\notin J}A_i,
$$

nơi hợp trên một tập hợp chỉ số trống là trống. Mỗi tế bào thuộc về đại số. Mỗi giao được chỉ mục bằng $$I$$ là sự hợp không hợp nhất của các tế bào đó với $$J\supseteq I$$. Do đó, sau khi mở rộng bên phải bằng tính phụ gia hữu hạn, hệ số $$\mu_0(C_J)$$ cho $$r=\# J$$ là

$$
\sum_{k=1}^r(-1)^{k-1}\binom rk=1-(1-1)^r=1.
$$

Tất cả khối lượng liên quan đều có giới hạn bởi sự đơn vị và tính phụ phụ. Mặt phải do đó là tổng khối lượng của các tế bào rời nhau, đó là khối lượng của sự hợp nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính liên tục của tiền độ đo)</p>

1. **Từ dưới.** Nếu $$A_n\uparrow A$$ với $$A_n,A\in\mathcal A$$, thì $$\mu_0(A_n)\uparrow\mu_0(A)$$.
2. **Từ trên.** Nếu $$A_n\downarrow A$$ với $$A_n,A\in\mathcal A$$ và $$\mu_0(A_1)<\infty$$, thì $$\mu_0(A_n)\downarrow\mu_0(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy để $$D_1=A_1$$ và $$D_n=A_n\setminus A_{n-1}$$ cho $$n\ge2$$. Các bước tăng là cặp rời nhau, sự hợp nhất của chúng là $$A$$ và $$A_m=\bigsqcup_{n=1}^m D_n$$. Vì vậy,

$$
\begin{aligned}
\mu_0(A)
&=\sum_{n=1}^{\infty}\mu_0(D_n)\\
&=\lim_{m\to\infty}\sum_{n=1}^m\mu_0(D_n)\\
&=\lim_{m\to\infty}\mu_0(A_m).
\end{aligned}
$$

Điều này sử dụng một loạt các thuật ngữ không âm tính và cũng bao gồm trường hợp giới hạn vô hạn.

Đối với một chuỗi giảm, đặt $$B_n=A_1\setminus A_n$$. Rồi $$B_n\uparrow A_1\setminus A$$. Sự liên tục từ dưới cho phép sự hội tụ của khối lượng của chúng. Bởi vì khối lượng của $$A_1$$ là hữu hạn, quy tắc khác biệt tạo ra

$$
\begin{aligned}
\mu_0(A)
&=\mu_0(A_1)-\mu_0(A_1\setminus A)\\
&=\mu_0(A_1)-\lim_{n\to\infty}\mu_0(B_n)\\
&=\lim_{n\to\infty}\bigl[\mu_0(A_1)-\mu_0(B_n)\bigr]\\
&=\lim_{n\to\infty}\mu_0(A_n).
\end{aligned}
$$

</details>

Đối với độ đo đếm trên $$\mathbb N$$, đuôi $$A_n=\{n,n+1,\ldots\}$$ giảm xuống còn $$\varnothing$$. Mỗi đuôi có khối lượng vô hạn, trong khi giới hạn đặt có khối lượng không. Nguyên lý từ trên sẽ đòi hỏi phải trừ hai khối lượng vô hạn trong ví dụ này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính cộng hữu hạn và tính liên tục từ dưới)</p>

Để $$m:\mathcal A\to[0,\infty]$$ đáp ứng $$m(\varnothing)=0$$ và độ gia tăng hữu hạn. Nếu $$m(A_n)\to m(A)$$ bất cứ khi nào $$A_n\uparrow A$$ với $$A_n,A\in\mathcal A$$, thì $$m$$ là một độ đo tiên quyết.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hãy lấy bộ $$D_n\in\mathcal A$$ rời nhau đôi với bộ $$D$$ thuộc về bộ $$\mathcal A$$. Hãy viết $$F_m=\bigsqcup_{n=1}^mD_n$$. Sau đó là $$F_m\in\mathcal A$$ và $$F_m\uparrow D$$,

$$
m(D)=\lim_{m\to\infty}m(F_m)
=\lim_{m\to\infty}\sum_{n=1}^{m}m(D_n)
=\sum_{n=1}^{\infty}m(D_n).
$$

Đây là điều kiện tính toán-đồng độ trên đại số.

</details>

**Ví dụ.** Trên đại số của các tập con hữu hạn và có phần bù hữu hạn của $$\mathbb N$$, gán khối lượng 0 cho mỗi bộ hữu hạn và một cho mỗi bộ có phần bù hữu hạn. Điều này là hữu hạn cộng thêm: một họ rời nhau hữu hạn chứa tối đa một thành viên có phần bù hữu hạn, và sự hợp nhất của nó là có phần bù hữu hạn chính xác khi một thành viên như vậy xảy ra. Tuy nhiên, số hữu hạn đặt $$\{1,\ldots,n\}$$ tăng lên $$\mathbb N$$, do đó khối lượng của chúng vẫn ở mức không trong khi hợp có khối lượng một. Do đó, chức năng này không phải là một độ đo tiên quyết.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma\) - kết thúc trên một đại số)</p>

Một độ đo tiên quyết $$\mu_0$$ là **$$\sigma$$ kết thúc trên $$\mathcal A$$** nếu có một chuỗi $$(E_n)_{n\ge1}$$ trong $$\mathcal A$$ đáp ứng các điều kiện sau:

1. $$\Omega=\displaystyle\bigcup_{n=1}^{\infty}E_n$$.

2. $$\forall n\in\mathbb N, \mu_0(E_n)<\infty$$.

</div>

Với một tấm che phủ như vậy, đặt $$F_n=\bigcup_{j=1}^nE_j$$. Sau đó là $$F_n\uparrow\Omega$$, và phụ gia số cho $$\mu_0(F_n)\le\sum_{j=1}^{n}\mu_0(E_j)<\infty$$. Thay vào đó, đặt $$D_1=F_1$$ và $$D_n=F_n\setminus F_{n-1}$$ cho $$n\ge2$$. Các bộ này tạo thành một lớp phủ rời nhau và có tính trước hữu hạn bởi sự đơn điệu. Ngược lại, cả hai lớp đều là một lớp phủ đếm được bởi các bộ đại số khối lượng hữu hạn. Đây là tài sản được sử dụng để chứng minh tính duy nhất sau khi xây dựng phần mở rộng.

## Độ đo ngoài {#outer-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo ngoài)</p>

Một **độ đo ngoài** trên $$\Omega$$ là một hàm $$\mu^\ast:\mathcal P(\Omega)\to[0,\infty]$$ đáp ứng các nguyên tắc sau:

1. **Tập rỗng.** $$\mu^\ast(\varnothing)=0$$.
2. **Tính đơn điệu.** Đối với tất cả $$A,B\subseteq\Omega$$, $$A\subseteq B\ \Longrightarrow\ \mu^\ast(A)\le\mu^\ast(B)$$.
3. **Nồng độ phụ gia đáng tính.** Đối với mỗi chuỗi $$(A_n)_{n\ge1}$$ của các tập con thuộc của $$\Omega$$,

   $$
   \mu^\ast\!\left(\bigcup_{n=1}^{\infty}A_n\right)
   \le\sum_{n=1}^{\infty}\mu^\ast(A_n).
   $$

</div>

Khu vực là toàn bộ tập lũy thừa. Sự phụ gia tính được áp dụng cho các chuỗi tùy tiện, bao gồm cả các chuỗi rời nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính dưới cộng hữu hạn và các tập có độ đo ngoài bằng không)</p>

Cho $$\mu^\ast$$ là một độ đo ngoài cho $$\Omega$$.

1. **Sự phụ gia hạn hữu hạn.** Đối với bất kỳ $$A_1,\ldots,A_m\subseteq\Omega$$, $$\mu^\ast(\bigcup_{i=1}^m A_i)\le\sum_{i=1}^m\mu^\ast(A_i)$$ nào.
2. **Bộ không có mặt ngoài.** Mỗi tập con của một tập có độ đo không ngoại là không ngoại, và mỗi hợp có tính toán của các tập có độ đo không ngoại là không ngoại.
3. **Thêm hoặc loại bỏ một bộ không bên ngoài.** Nếu là $$\mu^\ast(N)=0$$, thì cho mỗi $$E\subseteq\Omega$$, $$\mu^\ast(E\setminus N)=\mu^\ast(E)=\mu^\ast(E\cup N)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt các tập rỗng cho một họ hữu hạn và áp dụng tính toán phụ gia. Các thuật ngữ được thêm vào có thước đo bên ngoài là không.

Nếu $$A\subseteq N$$ và $$\mu^\ast(N)=0$$, tính đơn vị sẽ là $$0\le\mu^\ast(A)\le\mu^\ast(N)=0$$. Nếu mỗi $$N_j$$ là không bên ngoài, phụ gia tính được cho là $$\mu^\ast(\bigcup_j N_j)\le\sum_j\mu^\ast(N_j)=0$$.

Các sự bao gồm $$E\setminus N\subseteq E\subseteq E\cup N$$ cho một hướng của mỗi bình đẳng. Đối với các hướng dẫn khác, sử dụng cách phân hủy $$E=(E\setminus N)\cup(E\cap N)$$. Kể từ $$E\cap N\subseteq N$$, lập luận set null ở trên sẽ đưa ra $$\mu^\ast(E\cap N)=0$$. Kết quả của việc

$$
\begin{aligned}
\mu^\ast(E)&\le\mu^\ast(E\setminus N)+\mu^\ast(E\cap N)=\mu^\ast(E\setminus N),\\
\mu^\ast(E\cup N)&\le\mu^\ast(E)+\mu^\ast(N)=\mu^\ast(E).
\end{aligned}
$$

</details>

## Độ đo trong {#inner-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo trong cảm sinh bởi một độ đo)</p>

Cho $$(\Omega,\mathcal F,\mu)$$ là không gian đo. **đo lường nội bộ** của bộ $$E\subseteq\Omega$$ là tối đa khối lượng của các bộ đo được chứa trong nó:

$$
\mu_\ast(E)
=\sup\{\mu(A):A\in\mathcal F,\ A\subseteq E\}.
$$

</div>

Tập rỗng luôn là một tập con được chấp nhận. Nếu $$E\in\mathcal F$$, thì $$E$$ chính nó là chấp nhận và mỗi $$A$$ chấp nhận được có $$\mu(A)\le\mu(E)$$. Do đó, $$\mu_\ast(E)=\mu(E)$$ cho phép đo $$E$$.

Đối với cùng một không gian độ đo, phép đo bên ngoài được tạo bởi $$\mu$$ có thể được viết bằng cách sử dụng các bộ thay thế đo được:

$$
\mu^\ast_{\mathcal F}(E)
=\inf\{\mu(B):B\in\mathcal F,\ E\subseteq B\}.
$$

Một bộ siêu đo là một lớp phủ bao gồm một bộ. Ngược lại, sự kết hợp của bất kỳ lớp phủ đo đếm được nào đo được được, chứa $$E$$, và có khả năng đo giá cao nhất của lớp phủ. Do đó, số lượng nhỏ trên các bộ thay thế có thể đo bằng với số lượng nhỏ trên các lớp phủ có thể đo được.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các tính chất của đo lường bên trong được tạo ra)</p>

Cho $$(\Omega,\mathcal F,\mu)$$ là không gian đo.

1. **Tự bình thường và đơn thuần.** $$\mu_\ast(\varnothing)=0$$ và $$E\subseteq F\ \Longrightarrow\ \mu_\ast(E)\le\mu_\ast(F)$$.
2. **Nồng độ phụ gia đáng kể trên các bộ rời nhau.** Nếu các bộ $$E_j\subseteq\Omega$$ không hợp đôi, thì

   $$
   \mu_\ast\!\left(\bigcup_{j=1}^{\infty}E_j\right)
   \ge\sum_{j=1}^{\infty}\mu_\ast(E_j).
   $$

3. **So sánh với các độ đo ngoài.** Đối với mỗi $$E\subseteq\Omega$$,

   $$
   \mu_\ast(E)\le\mu^\ast_{\mathcal F}(E),
   $$

   với cả hai bên bằng $$\mu(E)$$ nếu $$E\in\mathcal F$$.

4. **Hoàn thành danh tính trong một không gian độ đo hữu hạn.** Nếu là $$\mu(\Omega)<\infty$$, thì

   $$
   \mu_\ast(E)=\mu(\Omega)-\mu^\ast_{\mathcal F}(E^c).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

tập con chỉ có thể đo được của $$\varnothing$$ là $$\varnothing$$ chính nó. Nếu $$E\subseteq F$$, mỗi tập con đo được của $$E$$ cũng là một tập con đo được của $$F$$. Lấy hai điểm tối cao cho ra được sự bất đẳng thức.

Xây dựng $$m\ge1$$. Đối với $$j=1,\ldots,m$$, chọn $$A_j\subseteq E_j$$ đo lường. $$A_j$$ là đôi cách phân phối, vì vậy

$$
\mu_\ast\!\left(\bigcup_{j=1}^{\infty}E_j\right)
\ge\mu\!\left(\bigsqcup_{j=1}^m A_j\right)
=\sum_{j=1}^m\mu(A_j).
$$

Hãy nắm quyền tối cao trên những lựa chọn độc lập của $$A_j$$. Tối cao của tổng hữu hạn là tổng của tối cao cá nhân: tối cao hữu hạn có thể được mỗi người ước tính một cách tùy tiện, và nếu một tối cao vô hạn thuật ngữ của nó có thể được làm cho một cách tùy tiện lớn. Sự bất đẳng thức kết quả là đúng cho mỗi $$m$$. Việc chiếm quyền tối cao trên $$m$$ cho phép hợp đếm được.

Đối với mỗi bộ đo $$A\subseteq E\subseteq B$$ với bộ đo $$B$$, tính đơn vị của $$\mu$$ sẽ tạo ra $$\mu(A)\le\mu(B)$$. Hãy lấy số cao nhất trên $$A$$ rồi số thấp hơn $$B$$. Khi $$E$$ đo được, lấy $$A=B=E$$ chứng minh sự bình đẳng.

Ánh xạ $$A\mapsto A^c$$ là một sự kết hợp từ các tập con đo được $$E$$ đến các tập con đo được $$E^c$$. Vì $$\mu(\Omega)$$ là hữu hạn, $$\mu(A)=\mu(\Omega)-\mu(A^c)$$. Vì vậy,

$$
\begin{aligned}
\mu_\ast(E)
&=\sup_{A\in\mathcal F,\ A\subseteq E}
  \bigl[\mu(\Omega)-\mu(A^c)\bigr]\\
&=\mu(\Omega)-\inf_{B\in\mathcal F,\ E^c\subseteq B}\mu(B)\\
&=\mu(\Omega)-\mu^\ast_{\mathcal F}(E^c).
\end{aligned}
$$

</details>

Giả sử ta biết khối lượng nào để gán cho các tập hợp đơn giản, chẳng hạn như khoảng, và muốn lấy lại khối lượng của tất cả các tập hợp mà chúng tạo ra. **Sự tồn tại** hỏi liệu các giá trị được quy định có mở rộng đến một độ đo hay không. **Sự độc đáo** hỏi liệu hai phần mở rộng nào cũng đồng ý không. Chứng minh tồn tại bắt đầu bằng một phép tính trước trên đại số. Chứng minh về sự độc đáo có thể bắt đầu bằng sự đồng thuận về một họ nhỏ hơn đóng đối với giao.

## Định lý Carathéodory {#carathéodory-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mở rộng độ đo theo Carathéodory)</p>

Mỗi biện pháp trước trên $$\mathcal A$$ có một độ đo tích cực mở rộng đến $$\sigma(\mathcal A)$$. Nếu $$\Omega$$ được bao gồm bởi nhiều thành viên của $$\mathcal A$$ có tiền định hạn, thì việc mở rộng trên $$\sigma(\mathcal A)$$ là duy nhất.

</div>

Để xây dựng một độ đo ngoài từ biện pháp trước $$\mu_0$$, cho mỗi $$E\subseteq\Omega$$, xác định

$$
\mu^\ast(E)=\inf\left\{\sum_{n=1}^{\infty}\mu_0(A_n)
:\ A_n\in\mathcal A,\ E\subseteq\bigcup_{n=1}^{\infty} A_n\right\}.
$$

Những tấm bìa luôn tồn tại vì $$\Omega\in\mathcal A$$. Tập rỗng có thể được bao phủ với chi phí không. Nếu $$E\subseteq F$$, mỗi trang bìa của $$F$$ cũng bao gồm $$E$$, do đó $$\mu^\ast(E)\le\mu^\ast(F)$$.

Để chứng minh tính phụ gia tính toán cho bộ $$E_j$$, đủ để xem xét trường hợp $$\sum_j\mu^\ast(E_j)<\infty$$. Đối với $$\varepsilon>0$$, chọn một lớp phủ đại số của mỗi $$E_j$$ chi phí tối đa là $$\mu^\ast(E_j)+\varepsilon 2^{-j}$$, với $$j\ge1$$. Cùng nhau, chúng tạo thành một lớp phủ đáng kể của hợp. Do đó

$$
\mu^\ast\left(\bigcup_{j=1}^{\infty} E_j\right)
\le\sum_{j=1}^{\infty}\mu^\ast(E_j)+\varepsilon.
$$

Để $$\varepsilon\downarrow0$$ Ta đã chứng minh rằng $$\mu^\ast$$ là một độ đo ngoài.

Đối với $$A\in\mathcal A$$, chỉ riêng trang bìa gồm $$A$$ cho thấy $$\mu^\ast(A)\le\mu_0(A)$$. Đối với bất đẳng thức ngược lại, hãy để $$B_n\in\mathcal A$$ bao gồm $$A$$ và xác định

$$
C_n=(A\cap B_n)\setminus\bigcup_{j<n} B_j.
$$

Các $$C_n$$ là tập hợp đại số rời nhau, $$C_n\subseteq B_n$$, và sự hợp nhất của họ là $$A$$. Sử dụng tính toán phụ gia và đơn vị tính trên đại số:

$$
\mu_0(A)=\sum_{n=1}^{\infty}\mu_0(C_n)
\le\sum_{n=1}^{\infty}\mu_0(B_n).
$$

Lấy số lượng tối thiểu trên tất cả các trang bìa sẽ đưa ra $$\mu_0(A)\le\mu^\ast(A)$$, vì vậy hai giá trị đồng ý, bao gồm cả khi chúng vô hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập đo được theo Carathéodory)</p>

Với một độ đo ngoài $$\mu^\ast$$, **Các tập đo được carathéodory** của nó tạo thành gia đình $$\mathcal M_{\mu^\ast}$$. Một bộ $$M$$ thuộc họ này nếu nó đáp ứng các điều kiện sau:

1. $$M\subseteq\Omega$$.

2. Đối với mỗi $$E\subseteq\Omega$$,

   $$
   \mu^\ast(E)=\mu^\ast(E\cap M)+\mu^\ast(E\setminus M).
   \tag{1}
   $$

</div>

Sự phụ thuộc đã cho ra sự bất đẳng thức từ trái sang phải. Đối với $$M\in\mathcal A$$, chia bất kỳ phủ sóng đại số nào $$A_n$$ của $$E$$ thành $$A_n\cap M$$ và $$A_n\setminus M$$. Các khoản này bao gồm các phần tương ứng của $$E$$. Sự gia tăng hữu hạn cho

$$
\mu^\ast(E\cap M)+\mu^\ast(E\setminus M)
\le\sum_{n=1}^{\infty}
\bigl[\mu_0(A_n\cap M)+\mu_0(A_n\setminus M)\bigr]
=\sum_{n=1}^{\infty}\mu_0(A_n).
$$

Lấy số infimum chứng minh sự bất đẳng thức ngược ở (1). Do đó, tất cả các thành viên của đại số ban đầu đáp ứng tiêu chí.

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nguyên tắc này là đúng với $$\Omega$$ và đối xứng trong sự bổ sung. Nếu $$M,N$$ đáp ứng, chia $$E$$ bằng $$M$$ và sau đó chia $$E\setminus M$$ bằng $$N$$. Điều này cho

$$
\mu^\ast(E)=\mu^\ast(E\cap M)
+\mu^\ast((E\setminus M)\cap N)
+\mu^\ast(E\setminus(M\cup N)).
$$

Hai bộ đầu tiên có hợp $$E\cap(M\cup N)$$. Theo phụ gia tính bên phải là ít nhất $$\mu^\ast(E\cap(M\cup N))+\mu^\ast(E\setminus(M\cup N))$$. Sự bất đẳng thức ngược lại là sự phụ gia. Do đó, các hợp hữu hạn thỏa mãn (1), và cũng như những giao và sự khác biệt hữu hạn.

Đối với chuỗi rời nhau $$M_j$$ thỏa mãn (1), hãy cho $$M=\bigcup_{j=1}^{\infty}M_j$$. Lần lặp lại chia bằng các bộ $$n$$ đầu tiên cho ra

$$
\begin{aligned}
\mu^\ast(E)
&=\sum_{j=1}^n\mu^\ast(E\cap M_j)
  +\mu^\ast\left(E\setminus\bigcup_{j=1}^n M_j\right)\\
&\ge\sum_{j=1}^n\mu^\ast(E\cap M_j)+\mu^\ast(E\setminus M).
\end{aligned}
$$

Hãy để $$n\to\infty$$ và sử dụng phụ gia trên $$E\cap M$$ để có được bất đẳng thức ngược ở (1). Do đó $$M$$ đo được. Đối với một chuỗi chung của các tập hợp đo được, trừ ra từ mỗi tập hợp sự hợp của người tiền nhiệm của nó. Điều này tạo ra một chuỗi đo lường rời nhau với cùng một hợp, chứng minh bao đóng trong tất cả các hợp đếm được.

Cuối cùng, hãy lấy $$E=M$$ trong sự bất đẳng thức được hiển thị. Điều này cho ra $$\mu^\ast(M)\ge\sum_j\mu^\ast(M_j)$$, trong khi phụ gia tính cho ra trái. Do đó, việc hạn chế $$\mu^\ast$$ đối với các tập đo được của nó là một sự bổ sung đáng kể.

</details>

Các tập hợp có thể đo chứa $$\mathcal A$$ và tạo thành một đại số $$\sigma$$. Do đó, chúng chứa $$\sigma(\mathcal A)$$. Việc hạn chế $$\mu^\ast$$ đến $$\sigma(\mathcal A)$$ cho phép mở rộng hứa hẹn. Không có giả định về độ hữu hạn được sử dụng để xây dựng nó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự độc đáo từ các máy phát điện khối lượng hữu hạn)</p>

Cho $$\mathcal P$$ là một hệ thống $$\pi$$ và cho $$\mu,\nu$$ là những độ đo dương về $$\sigma(\mathcal P)$$ đồng ý về $$\mathcal P$$. Nếu $$\Omega=\bigcup_{j=1}^{\infty}P_j$$ cho bộ $$P_j\in\mathcal P$$ với $$\mu(P_j)=\nu(P_j)<\infty$$, thì $$\mu=\nu$$ trên $$\sigma(\mathcal P)$$. Đối với các biện pháp hữu hạn, thỏa thuận về $$\mathcal P$$ và sự bình đẳng khối lượng tổng thể cũng đủ.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử là $$\mu(\Omega)=\nu(\Omega)<\infty$$. Để $$\mathcal E=\{A\in\sigma(\mathcal P):\mu(A)=\nu(A)\}$$ Sự bình đẳng khối lượng tổng cộng đặt $$\Omega$$ vào $$\mathcal E$$. Đối với bất kỳ $$A\in\mathcal E$$, tính hữu hạn cho phép trừ:

$$
\mu(A^c)=\mu(\Omega)-\mu(A)
=\nu(\Omega)-\nu(A)=\nu(A^c).
$$

Đối với chuỗi rời nhau $$A_n\in\mathcal E$$, tính thêm tính toán cho

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(A_n)
=\sum_n\nu(A_n)=\nu\left(\bigcup_n A_n\right).
$$

Do đó, $$\mathcal E$$ là một hệ thống $$\lambda$$ chứa $$\mathcal P$$. Định lý của Dynkin cho thấy nó chứa $$\sigma(\mathcal P)$$.

Đối với số cố định $$j$$, xác định các biện pháp hữu hạn bằng $$\mu_j(A)=\mu(A\cap P_j)$$ và $$\nu_j(A)=\nu(A\cap P_j)$$. Đây là các biện pháp vì giao thông với $$P_j$$ giữ cho các hợp không hợp nhất. Tổng khối lượng của chúng đồng ý. Đối với mỗi $$A\in\mathcal P$$, bộ $$A\cap P_j$$ cũng là trong $$\mathcal P$$, vì vậy $$\mu_j$$ và $$\nu_j$$ đồng ý ở đó. Vụ trường hợp hữu hạn cho $$\mu_j(A)=\nu_j(A)$$ cho mỗi $$A\in\sigma(\mathcal P)$$.

Pháo khóa bằng cách đặt $$D_j=P_j\setminus\bigcup_{k<j}P_k$$. Đối với mỗi thiết bị đo $$A$$, bộ $$A\cap D_j$$ được chứa trong $$P_j$$. Sử dụng sự bình đẳng địa phương cho bộ này sẽ mang lại $$\mu(A\cap D_j)=\nu(A\cap D_j)$$. Kết hợp khối lượng của các mảnh rời nhau của $$A$$ sản lượng

$$
\mu(A)=\sum_{j=1}^{\infty}\mu(A\cap D_j)
=\sum_{j=1}^{\infty}\nu(A\cap D_j)=\nu(A).
$$

</details>

Một đại số là một hệ thống $$\pi$$. Sử dụng định lý này với $$\mathcal P=\mathcal A$$ chứng minh điều khoản độc đáo trong định lý mở rộng. Mức phủ khối lượng hữu hạn là điều kiện của **$$\sigma$$ kết thúc trên đại số ban đầu**. Nó cho phép ta định vị chứng minh nơi sự khác biệt về khối lượng được xác định.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
