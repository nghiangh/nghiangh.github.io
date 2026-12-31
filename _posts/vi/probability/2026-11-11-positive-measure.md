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

Để xây dựng một độ đo dương, ta thường bắt đầu bằng cách gán độ đo cho một số tập đơn giản rồi mở rộng lên $$\sigma-\text{algebra}$$ do chúng sinh ra. Bài viết giới thiệu $$\pi\text{-system}$$, $$\lambda\text{-system}$$ và nửa đại số để xác định khi nào pre-measure mở rộng được thành độ đo và khi nào phần mở rộng đó là duy nhất. Bạn có thể đọc trước các định nghĩa và ví dụ, rồi quay lại phần chứng minh ở lượt đọc sau.

Cố định một tập $$\Omega$$ và ký hiệu $$\mathcal P(\Omega)$$ là tập lũy thừa (power set) của nó. Ta xét các họ tập con của $$\Omega$$ và xem mỗi họ đóng dưới những phép toán nào. Với $$A\subseteq\Omega$$, viết $$A^c=\Omega\setminus A$$. Ký hiệu $$\sqcup$$ chỉ hợp rời nhau.

## Cấu trúc $$\pi\text{-system}$$ {#π-systems}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\pi\)-system)</p>

Một họ $$\mathcal P\subseteq\mathcal P(\Omega)$$ được gọi là **$$\pi\text{-system}$$** nếu thỏa mãn hai điều kiện sau.

1. $$\varnothing\ne\mathcal P$$.

2. $$\forall A,B\in\mathcal P,\qquad A\cap B\in\mathcal P$$.

</div>

Ta dùng quy ước $$\mathbb N=\{1,2,\ldots\}$$ như trong bài [Không gian đo được]({{ '/vi/writing/probability/measurable-space/' | relative_url }}). Quy nạp từ tính đóng dưới giao hai tập cho thấy với mọi $$n\ge1$$ và $$A_1,\ldots,A_n\in\mathcal P$$,

$$
\bigcap_{i=1}^n A_i\in\mathcal P.
$$

**Ví dụ.** Trên $$\mathbb R$$, họ gồm tập rỗng và mọi khoảng nửa kín bị chặn $$(a,b]$$ là một $$\pi\text{-system}$$. Để tính giao của $$(a,b]$$ và $$(c,d]$$, đặt $$u=\max(a,c)$$ và $$v=\min(b,d)$$. Điểm thuộc cả hai khoảng khi và chỉ khi nó lớn hơn $$u$$ và không vượt quá $$v$$. Do đó

$$
(a,b]\cap(c,d]=
\begin{cases}
(u,v], & u<v,\\
\varnothing, & u\ge v.
\end{cases}
$$

Họ này không chứa phần bù của một khoảng bị chặn. Nó cũng không chứa hợp của hai khoảng cách nhau bởi một đoạn có độ dài dương. Như vậy, đóng dưới phép giao chưa đủ để bảo đảm tính đóng dưới phép lấy phần bù hoặc phép hợp.

## Cấu trúc $$\lambda\text{-system}$$ {#λ-systems}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\lambda\)-system hay hệ Dynkin)</p>

Một **$$\lambda\text{-system}$$** (còn gọi là **hệ Dynkin**, tiếng Anh là *Dynkin system*) là một họ $$\mathcal L\subseteq\mathcal P(\Omega)$$ thỏa mãn các điều kiện sau:

1. $$\Omega\in\mathcal L$$.

2. $$\forall A\in\mathcal L, A^c\in\mathcal L$$.

3. Với mọi dãy $$(A_n)_{n\ge1}$$ gồm các tập đôi một rời nhau thuộc $$\mathcal L$$, $$\displaystyle\bigcup_{n=1}^{\infty}A_n\in\mathcal L$$.

</div>

Ta cũng có thể thay điều kiện chứa $$\Omega$$ bằng điều kiện họ khác rỗng, miễn là họ đóng dưới phép lấy phần bù và hợp rời nhau hữu hạn hoặc đếm được.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Một định nghĩa tương đương của \(\lambda\)-system)</p>

Một họ $$\mathcal L\subseteq\mathcal P(\Omega)$$ là một $$\lambda\text{-system}$$ khi và chỉ khi thỏa mãn các điều kiện sau:

1. $$\mathcal L\ne\varnothing$$.
2. $$A\in\mathcal L\ \Longrightarrow\ A^c\in\mathcal L$$.
3. Với mọi họ hữu hạn hoặc vô hạn đếm được $$(A_i)_{i\in I}$$ gồm các tập đôi một rời nhau thuộc $$\mathcal L$$, $$\displaystyle\bigcup_{i\in I} A_i\in\mathcal L$$.

Theo cả hai định nghĩa, $$\Omega,\varnothing\in\mathcal L$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trước hết, giả sử $$\mathcal L$$ thỏa mãn các tiên đề của hệ Dynkin. Vì $$\Omega\in\mathcal L$$ nên họ này không rỗng. Lấy phần bù của $$\Omega$$, ta được $$\varnothing=\Omega^c\in\mathcal L$$. Để áp dụng tiên đề hợp đếm được cho một họ hữu hạn gồm các tập đôi một rời nhau $$A_1,\ldots,A_m$$, đặt $$A_n=\varnothing$$ với $$n>m$$. Ta được

$$
\bigcup_{i=1}^m A_i=\bigcup_{n=1}^{\infty} A_n\in\mathcal L.
$$

Ngược lại, giả sử ba điều kiện trên được thỏa mãn. Vì $$\mathcal L\ne\varnothing$$, chọn $$A\in\mathcal L$$. Tính đóng dưới phép lấy phần bù cho $$A^c\in\mathcal L$$. Vì hai tập này rời nhau, áp dụng tính đóng dưới hợp rời nhau hữu hạn cho $$\Omega=A\sqcup A^c\in\mathcal L$$. Lấy phần bù suy ra $$\varnothing\in\mathcal L$$. Vậy $$\mathcal L$$ là một $$\lambda\text{-system}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hiệu của hai tập lồng nhau và giới hạn đơn điệu)</p>

Cho $$\mathcal L\subseteq\mathcal P(\Omega)$$ là một $$\lambda\text{-system}$$.

1. **Hiệu của hai tập lồng nhau.** Với mọi $$A,B\in\mathcal L$$,

   $$
   A\subseteq B\ \Longrightarrow\ B\setminus A\in\mathcal L.
   $$

2. **Hợp của dãy các tập tăng.** Với mọi dãy $$(A_n)_{n\ge1}$$ trong $$\mathcal L$$,

   $$
   \bigl(\forall n\in\mathbb N,\ A_n\subseteq A_{n+1}\bigr)
   \ \Longrightarrow\ \bigcup_{n=1}^{\infty}A_n\in\mathcal L.
   $$

3. **Giao của dãy các tập giảm.** Với mọi dãy $$(A_n)_{n\ge1}$$ trong $$\mathcal L$$,

   $$
   \bigl(\forall n\in\mathbb N,\ A_{n+1}\subseteq A_n\bigr)
   \ \Longrightarrow\ \bigcap_{n=1}^{\infty}A_n\in\mathcal L.
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tính đóng dưới phép lấy phần bù cho $$B^c\in\mathcal L$$. Vì $$A\subseteq B$$ nên $$A\cap B^c=\varnothing$$. Tính đóng dưới hợp hữu hạn rời nhau và phép lấy phần bù suy ra

$$
A\sqcup B^c\in\mathcal L
\quad\Longrightarrow\quad
B\setminus A=(A\sqcup B^c)^c\in\mathcal L.
$$

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus A_{n-1}$$ với $$n\ge2$$. Theo tính đóng dưới hiệu của hai tập lồng nhau, mỗi $$D_n$$ thuộc $$\mathcal L$$. Nếu $$i<j$$ thì $$D_i\subseteq A_i\subseteq A_{j-1}$$, còn $$D_j\cap A_{j-1}=\varnothing$$; do đó $$D_i\cap D_j=\varnothing$$. Hơn nữa, $$A_m=\bigsqcup_{n=1}^m D_n$$ với mọi $$m\ge1$$. Áp dụng tính đóng dưới hợp đếm được rời nhau, ta được

$$
\bigcup_{m=1}^{\infty}A_m
=\bigsqcup_{n=1}^{\infty}D_n\in\mathcal L.
$$

Đặt $$B_n=A_n^c\in\mathcal L$$. Vì $$A_{n+1}\subseteq A_n$$ nên $$B_n\subseteq B_{n+1}$$. Theo tính đóng dưới hợp của dãy tăng, $$\bigcup_{n=1}^{\infty}B_n\in\mathcal L$$. Lấy phần bù và áp dụng định luật De Morgan, ta có

$$
\bigcap_{n=1}^{\infty}A_n
=\left(\bigcup_{n=1}^{\infty}B_n\right)^c\in\mathcal L.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lớp đơn điệu)</p>

Một **lớp đơn điệu** (monotone class) là một họ $$\mathcal M\subseteq\mathcal P(\Omega)$$ thỏa mãn các điều kiện sau với mọi dãy $$(A_n)_{n\ge1}$$ gồm các phần tử của $$\mathcal M$$:

1. $$A_1\subseteq A_2\subseteq\cdots\ \Longrightarrow\ \displaystyle\bigcup_{n=1}^{\infty} A_n\in\mathcal M$$.

2. $$A_1\supseteq A_2\supseteq\cdots\ \Longrightarrow\ \displaystyle\bigcap_{n=1}^{\infty} A_n\in\mathcal M$$.

</div>

Mọi $$\lambda\text{-system}$$ đều là một lớp đơn điệu. Ngược lại, nếu một lớp đơn điệu chứa $$\Omega$$ và đóng dưới hiệu của hai tập lồng nhau, thì lớp đó là một $$\lambda\text{-system}$$. Thật vậy, với mỗi $$A$$ trong lớp, phần bù $$\Omega\setminus A$$ cũng thuộc lớp. Nếu $$A,B$$ rời nhau thì $$B\subseteq A^c$$. Do đó lớp chứa hiệu $$A^c\setminus B$$ và phần bù của hiệu này, tức $$A\cup B$$. Quy nạp cho tính đóng dưới hợp rời nhau hữu hạn. Lấy hợp của dãy tăng các hợp hữu hạn, ta thu được hợp của cả dãy rời nhau.

**Ví dụ.** Trên $$\Omega=\{1,2,3,4\}$$, xét họ gồm $$\varnothing$$, $$\Omega$$ và mọi tập con có hai phần tử. Họ này đóng dưới phép lấy phần bù. Hợp của hai tập có hai phần tử rời nhau bằng $$\Omega$$, nên các hợp rời nhau của các phần tử trong họ vẫn thuộc họ. Tuy nhiên, $$\{1,2\}\cap\{1,3\}=\{1\}$$ không thuộc họ. Do đó, đây là một $$\lambda\text{-system}$$ nhưng không phải là một $$\pi\text{-system}$$.

## Cấu trúc nửa đại số {#semi-algebras}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nửa đại số)</p>

Một **nửa đại số** (semi-algebra) là một họ $$\mathcal S\subseteq\mathcal P(\Omega)$$ thỏa mãn các điều kiện sau:

1. $$\varnothing,\Omega\in\mathcal S$$.

2. $$\forall A,B\in\mathcal S,\qquad A\cap B\in\mathcal S$$.

3. Với mỗi $$A\in\mathcal S$$, tồn tại các tập đôi một rời nhau $$B_1,\ldots,B_m\in\mathcal S$$, $$m\ge1$$, sao cho $$A^c=\bigsqcup_{i=1}^m B_i$$.

</div>

Mọi nửa đại số đều là một $$\pi\text{-system}$$. Điều kiện về phần bù yêu cầu phần bù của mỗi tập là hợp rời nhau hữu hạn của các phần tử trong họ.

**Ví dụ.** Trên $$\mathbb R$$, xét họ gồm $$\varnothing$$, $$\mathbb R$$, các khoảng bị chặn $$(a,b]$$ và các tia $$(-\infty,b]$$, $$(a,\infty)$$. Khi lấy giao, ta chọn đầu mút trái lớn hơn và đầu mút phải nhỏ hơn, kể cả khi các đầu mút là vô hạn. Giao thu được vẫn thuộc họ, kể cả trường hợp giao rỗng. Phần bù của khoảng bị chặn là hợp của hai tia rời nhau.

$$
(a,b]^c=(-\infty,a]\sqcup(b,\infty).
$$

Phần bù của mỗi tia cũng thuộc họ này, nên đây là một nửa đại số. Tuy nhiên, phần bù của một khoảng bị chặn không thuộc họ; vì vậy, họ này không phải là $$\lambda\text{-system}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đại số)</p>

Một **đại số tập hợp** (algebra of sets) là một họ khác rỗng $$\mathcal A\subseteq\mathcal P(\Omega)$$ thỏa mãn các điều kiện sau:

1. $$\forall A\in\mathcal A,\qquad A^c\in\mathcal A$$.

2. $$\forall A,B\in\mathcal A,\qquad A\cup B\in\mathcal A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đại số sinh bởi một nửa đại số)</p>

Cho $$\mathcal S\subseteq\mathcal P(\Omega)$$ là một nửa đại số. Đặt

$$
\mathcal A=\left\{
\bigsqcup_{i=1}^{m} S_i :
m\in\mathbb N,\ S_1,\ldots,S_m\in\mathcal S, S_i\cap S_j=\varnothing\quad\forall i\ne j
\right\}.
$$

1. **Tính chất đại số.** $$\mathcal A$$ là một đại số trên $$\Omega$$ và $$\mathcal S\subseteq\mathcal A$$.
2. **Tính tối tiểu.** Với mọi đại số $$\mathcal B$$ trên $$\Omega$$, $$\mathcal S\subseteq\mathcal B\ \Longrightarrow\ \mathcal A\subseteq\mathcal B$$.
3. **$$\sigma-\text{algebra}$$ sinh bởi hai họ.** $$\sigma(\mathcal A)=\sigma(\mathcal S)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trường hợp $$m=1$$ cho thấy $$\mathcal S\subseteq\mathcal A$$, nên $$\Omega\in\mathcal A$$. Lấy $$A,B\in\mathcal A$$ và viết chúng dưới dạng

$$
A=\bigsqcup_{i=1}^m A_i,\qquad B=\bigsqcup_{j=1}^r B_j,
\qquad A_i,B_j\in\mathcal S.
$$

Phân phối phép giao qua phép hợp cho

$$
A\cap B=\bigsqcup_{i=1}^m\bigsqcup_{j=1}^r(A_i\cap B_j).
$$

Mỗi mảnh thuộc $$\mathcal S$$ vì $$\mathcal S$$ đóng dưới phép giao. Hai mảnh ứng với hai cặp chỉ số khác nhau nằm trong hai tập rời nhau của phân hoạch $$A$$ hoặc của phân hoạch $$B$$, nên chúng rời nhau. Vì vậy, vế phải là hợp rời nhau và thuộc $$\mathcal A$$.

Theo định nghĩa nửa đại số, mỗi $$A_i^c$$ là hợp rời nhau hữu hạn của các phần tử thuộc $$\mathcal S$$, nên $$A_i^c\in\mathcal A$$. Áp dụng tính đóng dưới giao hữu hạn vừa chứng minh và định luật De Morgan, ta được

$$
A^c=\bigcap_{i=1}^m A_i^c\in\mathcal A.
$$

Cuối cùng, $$A\cup B=(A^c\cap B^c)^c\in\mathcal A$$. Do đó, $$\mathcal A$$ đóng dưới phép lấy phần bù và phép hợp hữu hạn, nên là một đại số.

Cho $$\mathcal B$$ là một đại số bất kỳ chứa $$\mathcal S$$. Mỗi $$A\in\mathcal A$$ là hợp hữu hạn của các phần tử thuộc $$\mathcal S\subseteq\mathcal B$$. Vì $$\mathcal B$$ đóng dưới hợp hữu hạn nên $$A\in\mathcal B$$; do đó $$\mathcal A\subseteq\mathcal B$$.

Vì $$\mathcal S\subseteq\mathcal A$$ nên $$\sigma(\mathcal S)\subseteq\sigma(\mathcal A)$$. Mặt khác, $$\sigma(\mathcal S)$$ là một $$\sigma-\text{algebra}$$ chứa $$\mathcal S$$. Theo tính tối tiểu, $$\mathcal A\subseteq\sigma(\mathcal S)$$, nên $$\sigma(\mathcal A)\subseteq\sigma(\mathcal S)$$. Vậy $$\sigma(\mathcal A)=\sigma(\mathcal S)$$.

</details>

Mọi $$\sigma-\text{algebra}$$ đều đồng thời là một $$\pi\text{-system}$$ và một $$\lambda\text{-system}$$. Mệnh đề sau cho thấy hai tính chất đóng này kết hợp với nhau như thế nào:

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Một họ vừa là \(\pi\)-system vừa là \(\lambda\)-system)</p>

Nếu $$\mathcal C$$ vừa là $$\pi\text{-system}$$ vừa là $$\lambda\text{-system}$$ thì $$\mathcal C$$ là một $$\sigma-\text{algebra}$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tiên đề của $$\lambda\text{-system}$$ cho $$\Omega\in\mathcal C$$ và tính đóng dưới phép lấy phần bù. Kết hợp với tính đóng dưới giao của $$\pi\text{-system}$$, định luật De Morgan suy ra tính đóng dưới hợp hữu hạn. Với dãy tùy ý $$A_n\in\mathcal C$$, đặt $$F_n=\bigcup_{j=1}^n A_j$$. Khi đó $$F_n\in\mathcal C$$ và $$F_n\subseteq F_{n+1}$$. Tính đóng dưới hợp của dãy tăng trong $$\lambda\text{-system}$$ cho

$$
\bigcup_{n=1}^{\infty}A_n=\bigcup_{n=1}^{\infty}F_n\in\mathcal C.
$$

Vậy $$\mathcal C$$ đóng dưới phép lấy phần bù và hợp đếm được, nên là một $$\sigma-\text{algebra}$$.

</details>

Lập luận với dãy hợp hữu hạn cũng cho thấy mọi đại số đồng thời là một lớp đơn điệu đều là $$\sigma-\text{algebra}$$. Ví dụ về một đại số thiếu tính chất này là họ các tập hữu hạn và các tập có phần bù hữu hạn trong $$\mathbb N$$. Họ này chứa từng tập một phần tử (singleton) $$\{2n\}$$, nhưng không chứa hợp của chúng vì tập các số chẵn và phần bù của nó đều vô hạn.

Định lý Dynkin cho phép suy ra các tính chất trên $$\sigma(\mathcal P)$$ từ họ sinh $$\mathcal P$$. Bước chính là chứng minh $$\lambda\text{-system}$$ nhỏ nhất chứa $$\mathcal P$$ cũng đóng dưới phép giao.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý \(\pi\)–\(\lambda\) của Dynkin)</p>

Nếu $$\mathcal P$$ là một $$\pi\text{-system}$$ và $$\mathcal L$$ là một $$\lambda\text{-system}$$ với $$\mathcal P\subseteq\mathcal L$$, thì $$\sigma(\mathcal P)\subseteq\mathcal L$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gọi $$\mathcal D$$ là giao của tất cả các $$\lambda\text{-system}$$ chứa $$\mathcal P$$. Các tính chất đóng được bảo toàn qua phép giao, nên $$\mathcal D$$ là $$\lambda\text{-system}$$ nhỏ nhất chứa $$\mathcal P$$. Vì $$\sigma(\mathcal P)$$ cũng là một $$\lambda\text{-system}$$ chứa $$\mathcal P$$, ta có $$\mathcal D\subseteq\sigma(\mathcal P)$$. Ta còn cần chứng minh $$\mathcal D$$ đóng dưới phép giao.

Với mỗi $$A\in\mathcal D$$, đặt

$$
\mathcal D_A=\{B\in\mathcal D:A\cap B\in\mathcal D\}.
$$

Để kiểm tra $$\mathcal D_A$$ là một $$\lambda\text{-system}$$, trước hết lưu ý rằng $$\Omega\in\mathcal D_A$$ vì $$A\cap\Omega=A\in\mathcal D$$. Nếu $$B\in\mathcal D_A$$ thì $$A\cap B^c=A\setminus(A\cap B)\in\mathcal D$$ theo tính đóng dưới hiệu của hai tập lồng nhau, nên $$B^c\in\mathcal D_A$$. Cuối cùng, nếu các tập $$B_n\in\mathcal D_A$$ đôi một rời nhau thì các tập $$A\cap B_n$$ cũng đôi một rời nhau và hợp của chúng là $$A\cap\bigcup_n B_n\in\mathcal D$$. Vậy $$\mathcal D_A$$ thỏa mãn các tiên đề của $$\lambda\text{-system}$$.

Nếu $$A\in\mathcal P$$ thì, do $$\mathcal P$$ đóng dưới phép giao, $$\mathcal P\subseteq\mathcal D_A$$. Tính tối tiểu của $$\mathcal D$$ suy ra $$\mathcal D_A=\mathcal D$$. Vì vậy, giao của một tập thuộc $$\mathcal P$$ với một tập thuộc $$\mathcal D$$ luôn nằm trong $$\mathcal D$$.

Theo kết quả vừa chứng minh và tính giao hoán của phép giao, với mọi $$A\in\mathcal D$$ và $$B\in\mathcal P$$ ta có $$B\cap A\in\mathcal D$$. Do đó $$\mathcal P\subseteq\mathcal D_A$$ với mọi $$A\in\mathcal D$$. Tính tối tiểu lại cho $$\mathcal D_A=\mathcal D$$, suy ra $$\mathcal D$$ đóng dưới giao của hai phần tử bất kỳ.

Tính đóng dưới phép lấy phần bù và giao hữu hạn suy ra tính đóng dưới hợp hữu hạn. Với dãy bất kỳ $$B_n\in\mathcal D$$, các hợp riêng phần $$\bigcup_{k=1}^nB_k$$ tạo thành một dãy tăng trong $$\mathcal D$$. Theo tính đóng dưới giới hạn tăng, hợp đếm được của chúng cũng thuộc $$\mathcal D$$. Vậy $$\mathcal D$$ là một $$\sigma-\text{algebra}$$, nên $$\sigma(\mathcal P)\subseteq\mathcal D$$. Kết hợp với $$\mathcal D\subseteq\sigma(\mathcal P)$$, ta có $$\mathcal D=\sigma(\mathcal P)$$. Mặt khác, $$\mathcal P\subseteq\mathcal L$$ nên tính tối tiểu của $$\mathcal D$$ cho $$\mathcal D\subseteq\mathcal L$$. Điều này chứng minh định lý.

</details>

## Độ đo dương {#positive-measures}

Ta bắt đầu với pre-measure trên một đại số. Đại số cho phép cộng độ đo trên các hợp rời nhau hữu hạn, còn để mở rộng lên $$\sigma-\text{algebra}$$, ta cần xét thêm các hợp đếm được.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (pre-measure)</p>

Cho $$\mathcal A$$ là một đại số trên $$\Omega$$. **Pre-measure** là một hàm tập hợp $$\mu_0:\mathcal A\to[0,\infty]$$ thỏa mãn các điều kiện sau:

1. $$\mu_0(\varnothing)=0$$.

2. Với mọi dãy $$(A_n)_{n\ge1}$$ gồm các tập đôi một rời nhau thuộc $$\mathcal A$$ và có $$\displaystyle\bigcup_{n=1}^\infty A_n\in\mathcal A$$,

   $$
   \mu_0\left(\bigcup_{n=1}^{\infty}A_n\right)=\sum_{n=1}^{\infty}\mu_0(A_n).
   $$

</div>

Trên đại số $$\mathcal A$$, tính cộng đếm được (countable additivity) chỉ được yêu cầu khi hợp của dãy rời nhau vẫn thuộc $$\mathcal A$$. Với một $$\sigma-\text{algebra}$$ $$\mathcal F$$, hợp này luôn thuộc $$\mathcal F$$. Độ đo $$\mu$$ trên $$\sigma(\mathcal A)$$ được gọi là phần mở rộng của $$\mu_0$$ nếu $$\mu(A)=\mu_0(A)$$ với mọi $$A\in\mathcal A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo dương)</p>

Cho $$(\Omega,\mathcal F)$$ là một không gian đo được (measurable space). **Độ đo dương** (positive measure) là hàm $$\mu:\mathcal F\to[0,\infty]$$ thỏa mãn các điều kiện sau:

1. $$\mu(\varnothing)=0$$.

2. Với mọi dãy $$(A_n)_{n\ge1}$$ gồm các tập đôi một rời nhau thuộc $$\mathcal F$$,

   $$
   \mu\left(\bigcup_{n=1}^{\infty}A_n\right)=\sum_{n=1}^{\infty}\mu(A_n).
   $$

</div>

Khi $$\mathcal A$$ đã là một $$\sigma-\text{algebra}$$, điều kiện về hợp trong định nghĩa của pre-measure tự động thỏa mãn. Hai định nghĩa khi đó trùng nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các tính chất cơ bản của pre-measure)</p>

Cho $$\mu_0$$ là một pre-measure trên đại số $$\mathcal A$$.

1. **Tính cộng hữu hạn (finite additivity).** Với các tập đôi một rời nhau $$A_1,\ldots,A_m\in\mathcal A$$, $$\mu_0(\bigsqcup_{i=1}^m A_i)=\sum_{i=1}^m\mu_0(A_i)$$.
2. **Phân hoạch.** Với $$A,B\in\mathcal A$$, $$\mu_0(B)=\mu_0(A\cap B)+\mu_0(B\setminus A)$$.
3. **Tính đơn điệu (monotonicity).** $$A\subseteq B\ \Longrightarrow\ \mu_0(A)\le\mu_0(B)$$.
4. **Công thức hiệu.** Nếu $$\mu_0(B)<\infty$$ thì $$\mu_0(B\setminus A)=\mu_0(B)-\mu_0(A\cap B)$$. Đặc biệt, nếu $$\mu_0(\Omega)<\infty$$ thì $$\mu_0(A^c)=\mu_0(\Omega)-\mu_0(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Bổ sung các tập rỗng vào họ hữu hạn để áp dụng tính cộng đếm được. Hợp hữu hạn thuộc đại số, còn các số hạng được thêm vào có độ đo bằng không.

Ta phân hoạch $$B=(A\cap B)\sqcup(B\setminus A)$$. Cả hai phần đều thuộc đại số, nên tính cộng hữu hạn cho đẳng thức cần chứng minh.

Nếu $$A\subseteq B$$ thì $$A\cap B=A$$. Từ phân hoạch rời nhau trên, ta có $$\mu_0(B)=\mu_0(A)+\mu_0(B\setminus A)\ge\mu_0(A)$$.

Nếu $$\mu_0(B)<\infty$$ thì cả hai số hạng trong phân hoạch đều hữu hạn theo tính đơn điệu. Trừ $$\mu_0(A\cap B)$$ khỏi hai vế cho công thức hiệu. Thay $$B=\Omega$$, ta thu được công thức cho phần bù.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính dưới cộng và công thức bao hàm–loại trừ hữu hạn)</p>

1. Với mọi dãy $$(A_n)_{n\ge1}$$ trong $$\mathcal A$$ sao cho $$U=\bigcup_{n\ge1}A_n\in\mathcal A$$, $$\mu_0(U)\le\sum_{n\ge1}\mu_0(A_n)$$.
2. Nếu $$A_1,\ldots,A_m\in\mathcal A$$ có pre-measure hữu hạn, thì

   $$
   \mu_0\!\left(\bigcup_{i=1}^m A_i\right)
   =\sum_{\varnothing\ne I\subseteq\{1,\ldots,m\}}
    (-1)^{\# I-1}\,\mu_0\!\left(\bigcap_{i\in I}A_i\right).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus\bigcup_{i<n}A_i$$ với $$n\ge2$$. Mỗi $$D_n$$ thuộc đại số; các tập này đôi một rời nhau, có hợp bằng $$U$$ và thỏa mãn $$D_n\subseteq A_n$$. Do đó,

$$
\mu_0(U)=\sum_{n=1}^{\infty}\mu_0(D_n)
\le\sum_{n=1}^{\infty}\mu_0(A_n).
$$

Để chứng minh công thức bao hàm–loại trừ (inclusion–exclusion formula), nhóm các điểm trong hợp theo những tập $$A_i$$ chứa chúng. Với mỗi tập chỉ số khác rỗng $$J$$, gọi $$C_J$$ là tập các điểm thuộc đúng những $$A_j$$ có chỉ số trong $$J$$.

$$
C_J=\left(\bigcap_{j\in J}A_j\right)\setminus\bigcup_{i\notin J}A_i,
$$

Quy ước hợp trên tập chỉ số rỗng là tập rỗng. Mỗi phần $$C_J$$ thuộc đại số. Với mỗi $$I\ne\varnothing$$, giao $$\bigcap_{i\in I}A_i$$ là hợp rời nhau của các $$C_J$$ sao cho $$J\supseteq I$$. Sau khi khai triển tổng ở vế phải bằng tính cộng hữu hạn, hệ số của $$\mu_0(C_J)$$ với $$r=\#J$$ là

$$
\sum_{k=1}^r(-1)^{k-1}\binom rk=1-(1-1)^r=1.
$$

Các độ đo xuất hiện đều hữu hạn theo giả thiết và tính đơn điệu. Vì hệ số của mỗi $$\mu_0(C_J)$$ bằng $$1$$, vế phải bằng tổng độ đo của các phần rời nhau $$C_J$$, tức là độ đo của hợp các tập ban đầu.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính liên tục của pre-measure)</p>

1. **Từ dưới.** Nếu $$A_n\uparrow A$$ với $$A_n,A\in\mathcal A$$, thì $$\mu_0(A_n)\uparrow\mu_0(A)$$.
2. **Từ trên.** Nếu $$A_n\downarrow A$$ với $$A_n,A\in\mathcal A$$ và $$\mu_0(A_1)<\infty$$, thì $$\mu_0(A_n)\downarrow\mu_0(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus A_{n-1}$$ với $$n\ge2$$. Các tập $$D_n$$ đôi một rời nhau, hợp của chúng là $$A$$, và $$A_m=\bigsqcup_{n=1}^mD_n$$. Do đó,

$$
\begin{aligned}
\mu_0(A)
&=\sum_{n=1}^{\infty}\mu_0(D_n)\\
&=\lim_{m\to\infty}\sum_{n=1}^m\mu_0(D_n)\\
&=\lim_{m\to\infty}\mu_0(A_m).
\end{aligned}
$$

Tính đơn điệu cho $$\mu_0(A_m)\uparrow\mu_0(A)$$. Giới hạn này có thể bằng $$+\infty$$.

Với dãy giảm, đặt $$B_n=A_1\setminus A_n$$. Khi đó $$B_n\uparrow A_1\setminus A$$. Theo tính liên tục từ dưới (continuity from below), $$\mu_0(B_n)\uparrow\mu_0(A_1\setminus A)$$. Vì $$\mu_0(A_1)<\infty$$, áp dụng công thức hiệu ta được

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

Xét độ đo đếm (counting measure) trên $$\mathbb N$$. Dãy đuôi $$A_n=\{n,n+1,\ldots\}$$ giảm về $$\varnothing$$. Mỗi đuôi có độ đo vô hạn, trong khi giao của chúng có độ đo bằng không. Ví dụ này cho thấy điều kiện $$\mu_0(A_1)<\infty$$ là cần thiết trong tính liên tục từ trên (continuity from above).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính cộng hữu hạn và tính liên tục từ dưới)</p>

Cho $$m:\mathcal A\to[0,\infty]$$ thỏa mãn $$m(\varnothing)=0$$ và tính cộng hữu hạn. Nếu $$m(A_n)\to m(A)$$ mỗi khi $$A_n\uparrow A$$ với $$A_n,A\in\mathcal A$$, thì $$m$$ là một pre-measure.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy các tập $$D_n\in\mathcal A$$ đôi một rời nhau sao cho $$D=\bigcup_{n=1}^{\infty}D_n\in\mathcal A$$. Đặt $$F_m=\bigsqcup_{n=1}^mD_n$$. Khi đó $$F_m\in\mathcal A$$ và $$F_m\uparrow D$$, nên

$$
m(D)=\lim_{m\to\infty}m(F_m)
=\lim_{m\to\infty}\sum_{n=1}^{m}m(D_n)
=\sum_{n=1}^{\infty}m(D_n).
$$

Đẳng thức này chính là tính cộng đếm được cần có của pre-measure trên đại số.

</details>

**Ví dụ.** Xét đại số gồm các tập hữu hạn và các tập có phần bù hữu hạn trong $$\mathbb N$$. Đặt $$m(A)=0$$ nếu $$A$$ hữu hạn và $$m(A)=1$$ nếu $$A$$ có phần bù hữu hạn. Để thấy $$m$$ có tính cộng hữu hạn, xét một họ hữu hạn các tập đôi một rời nhau. Nhiều nhất một tập trong họ có phần bù hữu hạn, và hợp có phần bù hữu hạn đúng khi họ chứa một tập như vậy. Tuy nhiên, dãy $$\{1,\ldots,n\}$$ tăng lên $$\mathbb N$$, nhưng $$m(\{1,\ldots,n\})=0$$ với mọi $$n$$ trong khi $$m(\mathbb N)=1$$. Vậy $$m$$ không liên tục từ dưới và không phải là pre-measure.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính \(\sigma\)-hữu hạn trên đại số)</p>

Pre-measure $$\mu_0$$ được gọi là **$$\sigma$$-hữu hạn** ($$\sigma$$-finite) trên $$\mathcal A$$ nếu tồn tại dãy $$(E_n)_{n\ge1}$$ trong $$\mathcal A$$ thỏa mãn:

1. $$\Omega=\displaystyle\bigcup_{n=1}^{\infty}E_n$$.

2. $$\forall n\in\mathbb N, \mu_0(E_n)<\infty$$.

</div>

Với một phủ như vậy, đặt $$F_n=\bigcup_{j=1}^nE_j$$. Khi đó $$F_n\uparrow\Omega$$ và tính dưới cộng cho $$\mu_0(F_n)\le\sum_{j=1}^n\mu_0(E_j)<\infty$$. Đặt tiếp $$D_1=F_1$$ và $$D_n=F_n\setminus F_{n-1}$$ với $$n\ge2$$. Các tập $$D_n$$ đôi một rời nhau, phủ $$\Omega$$ và có độ đo hữu hạn (finite measure) theo tính đơn điệu. Như vậy, từ một phủ đếm được bằng các tập có độ đo hữu hạn, ta thu được một phân hoạch đếm được với cùng tính chất. Phân hoạch này sẽ được dùng trong chứng minh tính duy nhất của phần mở rộng.

## Độ đo ngoài {#outer-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo ngoài)</p>

**Độ đo ngoài** (outer measure) trên $$\Omega$$ là hàm $$\mu^\ast:\mathcal P(\Omega)\to[0,\infty]$$ thỏa mãn các điều kiện sau:

1. **Tập rỗng.** $$\mu^\ast(\varnothing)=0$$.
2. **Tính đơn điệu.** Với mọi $$A,B\subseteq\Omega$$, $$A\subseteq B\ \Longrightarrow\ \mu^\ast(A)\le\mu^\ast(B)$$.
3. **Tính dưới cộng đếm được (countable subadditivity).** Với mọi dãy $$(A_n)_{n\ge1}$$ gồm các tập con của $$\Omega$$,

   $$
   \mu^\ast\!\left(\bigcup_{n=1}^{\infty}A_n\right)
   \le\sum_{n=1}^{\infty}\mu^\ast(A_n).
   $$

</div>

Miền xác định của $$\mu^\ast$$ là toàn bộ tập lũy thừa $$\mathcal P(\Omega)$$. Tính dưới cộng đếm được áp dụng cho mọi dãy tập, không nhất thiết là dãy rời nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính dưới cộng hữu hạn và các tập có độ đo ngoài bằng không)</p>

Cho $$\mu^\ast$$ là một độ đo ngoài trên $$\Omega$$.

1. **Tính dưới cộng hữu hạn (finite subadditivity).** Với mọi $$A_1,\ldots,A_m\subseteq\Omega$$, $$\mu^\ast(\bigcup_{i=1}^m A_i)\le\sum_{i=1}^m\mu^\ast(A_i)$$.
2. **Tập có độ đo ngoài bằng không.** Mọi tập con của một tập có độ đo ngoài bằng không cũng có độ đo ngoài bằng không. Hợp đếm được của các tập có độ đo ngoài bằng không cũng có độ đo ngoài bằng không.
3. **Thêm hoặc bỏ tập có độ đo ngoài bằng không.** Nếu $$\mu^\ast(N)=0$$ thì với mọi $$E\subseteq\Omega$$, $$\mu^\ast(E\setminus N)=\mu^\ast(E)=\mu^\ast(E\cup N)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Bổ sung các tập rỗng vào họ hữu hạn rồi áp dụng tính dưới cộng đếm được. Các số hạng được thêm vào có độ đo ngoài bằng không.

Nếu $$A\subseteq N$$ và $$\mu^\ast(N)=0$$ thì tính đơn điệu cho $$0\le\mu^\ast(A)\le\mu^\ast(N)=0$$. Nếu mỗi $$N_j$$ có độ đo ngoài bằng không thì tính dưới cộng đếm được cho $$\mu^\ast(\bigcup_jN_j)\le\sum_j\mu^\ast(N_j)=0$$.

Các bao hàm $$E\setminus N\subseteq E\subseteq E\cup N$$ cùng tính đơn điệu cho một chiều của mỗi đẳng thức. Với chiều ngược lại, phân hoạch $$E=(E\setminus N)\cup(E\cap N)$$. Vì $$E\cap N\subseteq N$$ nên $$\mu^\ast(E\cap N)=0$$. Tính dưới cộng suy ra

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

Cho $$(\Omega,\mathcal F,\mu)$$ là một không gian đo (measure space). **Độ đo trong** (inner measure) của tập $$E\subseteq\Omega$$ là cận trên đúng của các giá trị $$\mu(A)$$ khi $$A$$ chạy qua các tập đo được (measurable set) nằm trong $$E$$.

$$
\mu_\ast(E)
=\sup\{\mu(A):A\in\mathcal F,\ A\subseteq E\}.
$$

</div>

Tập rỗng luôn là tập đo được nằm trong $$E$$. Nếu $$E\in\mathcal F$$ thì chính $$E$$ là một trong các tập được xét, còn mọi tập đo được $$A\subseteq E$$ thỏa mãn $$\mu(A)\le\mu(E)$$. Vì vậy, $$\mu_\ast(E)=\mu(E)$$ với mọi $$E\in\mathcal F$$.

Trên cùng không gian đo, độ đo ngoài cảm sinh bởi $$\mu$$ được xác định bằng các tập đo được chứa $$E$$:

$$
\mu^\ast_{\mathcal F}(E)
=\inf\{\mu(B):B\in\mathcal F,\ E\subseteq B\}.
$$

Mỗi tập đo được chứa $$E$$ tạo thành một phủ chỉ gồm một tập. Ngược lại, nếu một họ đếm được các tập đo được phủ $$E$$, hợp của chúng cũng là một tập đo được chứa $$E$$. Độ đo của hợp không vượt quá tổng độ đo của các tập trong phủ. Vì vậy hai cách lấy cận dưới đúng cho cùng giá trị.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các tính chất của độ đo trong cảm sinh)</p>

Cho $$(\Omega,\mathcal F,\mu)$$ là không gian đo.

1. **Giá trị trên tập rỗng và tính đơn điệu.** $$\mu_\ast(\varnothing)=0$$ và $$E\subseteq F\ \Longrightarrow\ \mu_\ast(E)\le\mu_\ast(F)$$.
2. **Tính siêu cộng đếm được (countable superadditivity) trên các tập rời nhau.** Nếu các tập $$E_j\subseteq\Omega$$ đôi một rời nhau thì

   $$
   \mu_\ast\!\left(\bigcup_{j=1}^{\infty}E_j\right)
   \ge\sum_{j=1}^{\infty}\mu_\ast(E_j).
   $$

3. **So sánh với độ đo ngoài.** Với mọi $$E\subseteq\Omega$$,

   $$
   \mu_\ast(E)\le\mu^\ast_{\mathcal F}(E),
   $$

   và hai vế đều bằng $$\mu(E)$$ nếu $$E\in\mathcal F$$.

4. **Đẳng thức đối ngẫu trong không gian đo hữu hạn.** Nếu $$\mu(\Omega)<\infty$$ thì

   $$
   \mu_\ast(E)=\mu(\Omega)-\mu^\ast_{\mathcal F}(E^c).
   $$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$\varnothing$$ chỉ có một tập con là chính nó, $$\mu_\ast(\varnothing)=\mu(\varnothing)=0$$. Nếu $$E\subseteq F$$ thì mọi tập đo được nằm trong $$E$$ cũng nằm trong $$F$$. So sánh các cận trên đúng trong định nghĩa cho $$\mu_\ast(E)\le\mu_\ast(F)$$.

Lấy $$m\ge1$$. Với mỗi $$j=1,\ldots,m$$, chọn tập đo được $$A_j\subseteq E_j$$. Vì các $$E_j$$ đôi một rời nhau nên các $$A_j$$ cũng đôi một rời nhau, do đó

$$
\mu_\ast\!\left(\bigcup_{j=1}^{\infty}E_j\right)
\ge\mu\!\left(\bigsqcup_{j=1}^m A_j\right)
=\sum_{j=1}^m\mu(A_j).
$$

Vì có thể chọn từng $$A_j$$ độc lập với các tập còn lại, cận trên đúng của tổng hữu hạn ở vế phải là $$\sum_{j=1}^m\mu_\ast(E_j)$$. Nếu mỗi cận đều hữu hạn, ta chọn từng $$\mu(A_j)$$ gần cận tương ứng tùy ý. Nếu có một cận vô hạn, chỉ riêng số hạng tương ứng đã có thể lớn tùy ý. Bất đẳng thức đúng với mọi $$m$$, nên cho $$m\to\infty$$ ta được kết quả cho hợp đếm được.

Với các tập đo được $$A\subseteq E\subseteq B$$, tính đơn điệu của $$\mu$$ cho $$\mu(A)\le\mu(B)$$. Lấy cận trên đúng theo $$A$$ rồi lấy cận dưới đúng theo $$B$$, ta được $$\mu_\ast(E)\le\mu^\ast_{\mathcal F}(E)$$. Nếu $$E$$ đo được, chọn $$A=B=E$$ để được đẳng thức.

Phép lấy phần bù tạo tương ứng một-một giữa các tập đo được $$A\subseteq E$$ và các tập đo được $$A^c\supseteq E^c$$. Vì $$\mu(\Omega)<\infty$$ nên $$\mu(A)=\mu(\Omega)-\mu(A^c)$$. Do đó,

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

Độ đo ngoài cung cấp giá trị cho mọi tập con. Để thu được một độ đo từ các giá trị đó, ta cần chọn một $$\sigma-\text{algebra}$$ mà trên đó hàm có tính cộng đếm được. Tiêu chuẩn Carathéodory xác định họ tập cần chọn. Tính duy nhất của phần mở rộng sẽ được suy ra từ định lý Dynkin.

## Định lý Carathéodory (Carathéodory extension theorem) {#carathéodory-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mở rộng độ đo theo Carathéodory)</p>

Mọi pre-measure trên $$\mathcal A$$ đều có thể được mở rộng thành một độ đo dương trên $$\sigma(\mathcal A)$$. Nếu $$\Omega$$ có thể được phủ bởi một dãy tập thuộc $$\mathcal A$$ có pre-measure hữu hạn thì phần mở rộng trên $$\sigma(\mathcal A)$$ là duy nhất.

</div>

Với mỗi $$E\subseteq\Omega$$, ta xét các dãy tập thuộc $$\mathcal A$$ phủ $$E$$. Lấy cận dưới đúng của tổng các giá trị pre-measure trên mỗi phủ, ta đặt

$$
\mu^\ast(E)=\inf\left\{\sum_{n=1}^{\infty}\mu_0(A_n)
:\ A_n\in\mathcal A,\ E\subseteq\bigcup_{n=1}^{\infty} A_n\right\}.
$$

Vì $$\Omega\in\mathcal A$$, mọi tập đều có một phủ bằng các tập thuộc đại số. Ta có thể phủ tập rỗng bằng dãy toàn tập rỗng, nên $$\mu^\ast(\varnothing)=0$$. Nếu $$E\subseteq F$$ thì mọi phủ của $$F$$ cũng phủ $$E$$, nên $$\mu^\ast(E)\le\mu^\ast(F)$$.

Để chứng minh tính dưới cộng đếm được với các tập $$E_j$$, chỉ cần xét trường hợp $$\sum_j\mu^\ast(E_j)<\infty$$. Với $$\varepsilon>0$$, chọn phủ của mỗi $$E_j$$ bằng các tập thuộc đại số sao cho tổng pre-measure không vượt quá $$\mu^\ast(E_j)+\varepsilon 2^{-j}$$. Gộp các phủ này lại, ta được một phủ đếm được của hợp. Vì vậy,

$$
\mu^\ast\left(\bigcup_{j=1}^{\infty} E_j\right)
\le\sum_{j=1}^{\infty}\mu^\ast(E_j)+\varepsilon.
$$

Cho $$\varepsilon\downarrow0$$. Khi đó, $$\mu^\ast$$ thỏa mãn tính dưới cộng đếm được và do đó là một độ đo ngoài.

Với $$A\in\mathcal A$$, phủ chỉ gồm $$A$$ cho $$\mu^\ast(A)\le\mu_0(A)$$. Để chứng minh chiều ngược lại, lấy một phủ $$B_n\in\mathcal A$$ của $$A$$ và đặt

$$
C_n=(A\cap B_n)\setminus\bigcup_{j<n} B_j.
$$

Các $$C_n$$ thuộc đại số, đôi một rời nhau, thỏa mãn $$C_n\subseteq B_n$$ và có hợp bằng $$A$$. Theo tính cộng đếm được của $$\mu_0$$ và tính đơn điệu,

$$
\mu_0(A)=\sum_{n=1}^{\infty}\mu_0(C_n)
\le\sum_{n=1}^{\infty}\mu_0(B_n).
$$

Lấy cận dưới đúng trên mọi phủ của $$A$$ cho $$\mu_0(A)\le\mu^\ast(A)$$. Vậy $$\mu_0(A)=\mu^\ast(A)$$, kể cả khi giá trị chung là vô hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập đo được theo Carathéodory)</p>

Với độ đo ngoài $$\mu^\ast$$, họ **các tập đo được theo Carathéodory** (Carathéodory-measurable sets), ký hiệu $$\mathcal M_{\mu^\ast}$$, gồm những tập $$M\subseteq\Omega$$ thỏa mãn điều kiện sau:

1. $$M\subseteq\Omega$$.

2. Với mọi $$E\subseteq\Omega$$,

   $$
   \mu^\ast(E)=\mu^\ast(E\cap M)+\mu^\ast(E\setminus M).
   \tag{1}
   $$

</div>

Vì $$E=(E\cap M)\sqcup(E\setminus M)$$, tính dưới cộng luôn cho vế trái của (1) nhỏ hơn hoặc bằng vế phải. Giả sử $$M\in\mathcal A$$. Để chứng minh chiều ngược lại, lấy một dãy $$(A_n)$$ trong $$\mathcal A$$ phủ $$E$$, rồi tách mỗi $$A_n$$ thành $$A_n\cap M$$ và $$A_n\setminus M$$. Hai dãy thu được lần lượt phủ $$E\cap M$$ và $$E\setminus M$$. Từ định nghĩa của $$\mu^\ast$$ và tính cộng hữu hạn của $$\mu_0$$, ta có

$$
\mu^\ast(E\cap M)+\mu^\ast(E\setminus M)
\le\sum_{n=1}^{\infty}
\bigl[\mu_0(A_n\cap M)+\mu_0(A_n\setminus M)\bigr]
=\sum_{n=1}^{\infty}\mu_0(A_n).
$$

Lấy cận dưới đúng trên mọi phủ của $$E$$ cho chiều ngược lại trong (1). Vậy mọi tập thuộc đại số ban đầu đều đo được theo Carathéodory.

<details class="math-proof" markdown="block">
<summary>Chứng minh họ tập đo được là một \(\sigma-\text{algebra}\)</summary>

Điều kiện Carathéodory đúng với $$\Omega$$ và bất biến qua phép lấy phần bù. Nếu $$M,N$$ thỏa mãn điều kiện này, trước hết phân hoạch $$E$$ theo $$M$$, rồi phân hoạch $$E\setminus M$$ theo $$N$$. Khi đó,

$$
\mu^\ast(E)=\mu^\ast(E\cap M)
+\mu^\ast((E\setminus M)\cap N)
+\mu^\ast(E\setminus(M\cup N)).
$$

Hai tập đầu có hợp bằng $$E\cap(M\cup N)$$. Dùng tính dưới cộng để gộp hai số hạng đầu, ta được vế trái của (1) lớn hơn hoặc bằng vế phải khi thay $$M$$ bằng $$M\cup N$$. Chiều còn lại cũng theo tính dưới cộng. Vì vậy, $$M\cup N$$ thỏa mãn (1). Kết hợp với tính đóng dưới phần bù, ta được tính đóng dưới giao và hiệu hữu hạn.

Cho $$M_j$$ là dãy các tập đôi một rời nhau thỏa mãn (1), và đặt $$M=\bigcup_{j=1}^{\infty}M_j$$. Lặp lại phép phân hoạch theo $$n$$ tập đầu tiên, ta được

$$
\begin{aligned}
\mu^\ast(E)
&=\sum_{j=1}^n\mu^\ast(E\cap M_j)
  +\mu^\ast\left(E\setminus\bigcup_{j=1}^n M_j\right)\\
&\ge\sum_{j=1}^n\mu^\ast(E\cap M_j)+\mu^\ast(E\setminus M).
\end{aligned}
$$

Cho $$n\to\infty$$. Vì $$E\cap M=\bigcup_j(E\cap M_j)$$, tính dưới cộng cho $$\mu^\ast(E\cap M)\le\sum_j\mu^\ast(E\cap M_j)$$. Suy ra vế trái của (1) lớn hơn hoặc bằng vế phải, nên $$M$$ đo được. Với một dãy bất kỳ các tập đo được, lấy hiệu của mỗi tập với hợp các tập đứng trước nó để thu được một dãy tập đo được đôi một rời nhau có cùng hợp. Do đó, họ các tập đo được đóng dưới hợp đếm được.

Để chứng minh tính cộng đếm được, lấy $$E=M$$ trong bất đẳng thức sau khi tách theo $$n$$ tập đầu tiên, rồi cho $$n\to\infty$$. Ta thu được $$\mu^\ast(M)\ge\sum_j\mu^\ast(M_j)$$. Chiều ngược lại theo tính dưới cộng. Vì $$\mu^\ast(\varnothing)=0$$, hạn chế của $$\mu^\ast$$ trên họ các tập đo được là một độ đo dương.

</details>

Các tập đo được theo Carathéodory tạo thành một $$\sigma-\text{algebra}$$ chứa $$\mathcal A$$, nên chứa $$\sigma(\mathcal A)$$. Hạn chế $$\mu^\ast$$ trên $$\sigma(\mathcal A)$$ cho ta phần mở rộng cần tìm. Phần xây dựng này không đòi hỏi giả thiết hữu hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính duy nhất trên một họ sinh \(\sigma\)-hữu hạn)</p>

Cho $$\mathcal P$$ là một $$\pi\text{-system}$$ và $$\mu,\nu$$ là hai độ đo dương trên $$\sigma(\mathcal P)$$ trùng nhau trên $$\mathcal P$$. Nếu tồn tại dãy $$P_j\in\mathcal P$$ sao cho $$\Omega=\bigcup_{j=1}^{\infty}P_j$$ và $$\mu(P_j)=\nu(P_j)<\infty$$ với mọi $$j$$, thì $$\mu=\nu$$ trên $$\sigma(\mathcal P)$$. Trong trường hợp hai độ đo hữu hạn, chỉ cần chúng trùng nhau trên $$\mathcal P$$ và $$\mu(\Omega)=\nu(\Omega)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trước hết, giả sử $$\mu(\Omega)=\nu(\Omega)<\infty$$ và đặt $$\mathcal E=\{A\in\sigma(\mathcal P):\mu(A)=\nu(A)\}$$. Vì hai độ đo trùng nhau trên $$\Omega$$, ta có $$\Omega\in\mathcal E$$. Với $$A\in\mathcal E$$, tính hữu hạn cho phép tính độ đo của phần bù bằng phép trừ.

$$
\mu(A^c)=\mu(\Omega)-\mu(A)
=\nu(\Omega)-\nu(A)=\nu(A^c).
$$

Với dãy các tập đôi một rời nhau $$A_n\in\mathcal E$$, tính cộng đếm được cho

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(A_n)
=\sum_n\nu(A_n)=\nu\left(\bigcup_n A_n\right).
$$

Vậy $$\mathcal E$$ là một $$\lambda\text{-system}$$ chứa $$\mathcal P$$. Theo định lý $$\pi$$–$$\lambda$$ của Dynkin, $$\mathcal E$$ chứa $$\sigma(\mathcal P)$$; do đó hai độ đo trùng nhau trên $$\sigma(\mathcal P)$$.

Với mỗi $$j$$ cố định, đặt $$\mu_j(A)=\mu(A\cap P_j)$$ và $$\nu_j(A)=\nu(A\cap P_j)$$. Đây là các độ đo hữu hạn vì $$\mu(P_j)=\nu(P_j)<\infty$$. Chúng có cùng độ đo toàn không gian. Với mỗi $$A\in\mathcal P$$, ta có $$A\cap P_j\in\mathcal P$$ vì $$\mathcal P$$ đóng dưới giao; do đó $$\mu_j(A)=\nu_j(A)$$. Áp dụng trường hợp hữu hạn, suy ra $$\mu_j(A)=\nu_j(A)$$ với mọi $$A\in\sigma(\mathcal P)$$.

Đặt $$D_j=P_j\setminus\bigcup_{k<j}P_k$$. Các tập $$D_j$$ đôi một rời nhau và có hợp bằng $$\Omega$$. Với mỗi $$A\in\sigma(\mathcal P)$$, tập $$A\cap D_j$$ nằm trong $$P_j$$. Kết quả vừa chứng minh cho $$\mu(A\cap D_j)=\nu(A\cap D_j)$$. Cộng độ đo trên các mảnh rời nhau của $$A$$, ta được

$$
\mu(A)=\sum_{j=1}^{\infty}\mu(A\cap D_j)
=\sum_{j=1}^{\infty}\nu(A\cap D_j)=\nu(A).
$$

</details>

Mọi đại số đều là một $$\pi\text{-system}$$. Áp dụng định lý này với $$\mathcal P=\mathcal A$$ suy ra tính duy nhất trong định lý mở rộng Carathéodory khi pre-measure $$\sigma$$-hữu hạn trên đại số ban đầu.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
