---
title: "Nhóm giao hoán"
slug: abelian-groups
topics: [algebra]
order: 55
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Nhóm giao hoán là một cấu trúc nhóm đặc biệt trong đó luật hợp thành trong có tính giao hoán. Bài viết này đi sâu vào các tính chất của nhóm giao hoán, cũng như tìm hiểu sâu về nhóm giao hoán cũng như các tính chất đặc biệt khi nhóm này có tính tuần hoàn và hữu hạn. Cấu trúc nhóm đặc biệt này được sử dụng rất nhiều trong lý thuyết số học cũng như trong các lĩnh vực toán học khác mà chúng ta sẽ bắt gặp trong những bài sau.

## 2. Định nghĩa và ký hiệu cộng (additive notation) {#abelian-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm giao hoán)</p>

Cho luật hợp thành trong $$+\colon A\times A\to A$$. Cặp $$(A,+)$$ là **nhóm giao hoán** (abelian group) nếu thỏa bốn điều kiện sau.

$$
\begin{gathered}
\forall x,y,z\in A,\quad (x+y)+z=x+(y+z),\\
\exists 0\in A,\ \forall x\in A,\quad 0+x=x+0=x,\\
\forall x\in A,\ \exists y\in A,\quad x+y=y+x=0,\\
\forall x,y\in A,\quad x+y=y+x.
\end{gathered}
$$

Ký hiệu $$-x$$ cho phần tử đối (additive inverse) của $$x$$ và $$x-y=x+(-y)$$. Với $$n>0$$, $$nx$$ là tổng của $$n$$ bản sao của $$x$$. Quy ước $$0x=0$$ và $$(-n)x=-(nx)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính chất của bội nguyên (integer multiple))</p>

Với mọi $$m,n\in\mathbb Z$$ và $$x,y\in A$$,

$$
(m+n)x=mx+nx,\qquad m(nx)=(mn)x,\qquad n(x+y)=nx+ny.
$$

Đặc biệt, mỗi ánh xạ $$[n]\colon A\to A$$, $$x\mapsto nx$$, là một đồng cấu.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$m,n\ge0$$, hai đẳng thức đầu theo từ việc ghép các số hạng và chia tổng thành các khối. Nếu hai số nguyên có dấu khác nhau, ta triệt tiêu các cặp $$x+(-x)=0$$ để được đẳng thức thứ nhất. Lấy phần tử đối của từng khối cho đẳng thức thứ hai khi một trong hai hệ số âm. Để chứng minh đẳng thức thứ ba với $$n>0$$, khai triển thành $$n$$ cặp $$x+y$$, rồi gom các số hạng $$x$$ và $$y$$ nhờ tính giao hoán. Trường hợp $$n=0$$ hiển nhiên. Với $$n<0$$, lấy phần tử đối của đẳng thức ứng với $$-n$$ và dùng $$-(u+v)=(-u)+(-v)$$.

</details>

**Ví dụ 1 (Nhóm cộng và nhóm nhân)**

Trong $$(\mathbb Z,+)$$, trung hòa là $$0$$ và phần tử đối của $$n$$ là $$-n$$. Trong $$(\mathbb Q\setminus\{0\},\cdot)$$, trung hòa là $$1$$ và nghịch đảo của $$q$$ là $$1/q$$, vẫn là số hữu tỉ khác $$0$$. Cả hai phép toán đều giao hoán. Với $$(\mathbb N,+)$$, số $$1$$ không có phần tử đối trong $$\mathbb N$$, nên monoid này không thành nhóm.

**Ví dụ 2 (Nhóm các tập con với hiệu đối xứng)**

Với $$A,B\subseteq\Omega$$, đặt $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. Phép toán đóng trên $$\mathcal P(\Omega)$$ và giao hoán. Ta có $$A\triangle\varnothing=A$$ và $$A\triangle A=\varnothing$$, nên trung hòa là $$\varnothing$$ và mỗi tập là nghịch đảo của chính nó.

Để chứng minh tính kết hợp, cố định $$x\in\Omega$$ và viết $$\mathbf 1_A(x)=1$$ nếu $$x\in A$$, bằng $$0$$ nếu $$x\notin A$$. Điều kiện $$x\in A\triangle B$$ tương đương với việc $$\mathbf 1_A(x)+\mathbf 1_B(x)$$ lẻ. Do đó $$x$$ thuộc $$(A\triangle B)\triangle C$$ khi và chỉ khi tổng $$\mathbf 1_A(x)+\mathbf 1_B(x)+\mathbf 1_C(x)$$ lẻ. Điều kiện cho $$A\triangle(B\triangle C)$$ cũng như vậy. Hai vế có cùng phần tử, nên phép toán kết hợp và $$\mathcal P(\Omega)$$ là nhóm Abel đối với $$\triangle$$.

**Ví dụ 3 (Đẳng cấu giữa hai nhóm có ký hiệu khác nhau)**

Xét $$f\colon(\mathbb R,+)\to(\mathbb R_{>0},\cdot)$$ với $$f(x)=\exp(x)$$. Đẳng thức $$\exp(x+y)=\exp(x)\exp(y)$$ cho tính bảo toàn phép toán. Hàm mũ là song ánh lên $$\mathbb R_{>0}$$, với nghịch đảo $$\log$$. Do đó $$f$$ là đẳng cấu. Nó gửi $$0$$ đến $$1$$ và gửi $$-x$$ đến $$1/\exp(x)$$.

## 3. Tập sinh và nhóm tuần hoàn {#generators-and-cyclic-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổ hợp nguyên và nhóm tuần hoàn)</p>

Với $$S\subseteq A$$, một **tổ hợp nguyên** (integer combination) của các phần tử trong $$S$$ là một tổng hữu hạn $$n_1s_1+\cdots+n_rs_r$$, với $$n_i\in\mathbb Z$$ và $$s_i\in S$$. Ký hiệu $$\langle S\rangle$$ cho nhóm con (subgroup) nhỏ nhất của $$A$$ chứa $$S$$. Nhóm $$A$$ gọi là **hữu hạn sinh** (finitely generated) nếu $$A=\langle S\rangle$$ với một tập $$S$$ hữu hạn, và là **nhóm tuần hoàn** (cyclic group) nếu $$A=\langle x\rangle$$ với một $$x\in A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Mô tả nhóm sinh bằng tổ hợp nguyên)</p>

$$
\langle S\rangle=
\left\{\sum_{i=1}^r n_i s_i \ \middle|\ r\in\mathbb Z_{\ge0},\
 (n_i,s_i)\in\mathbb Z\times S\text{ với }1\le i\le r\right\}.
$$

Tổng rỗng bằng $$0$$. Nếu $$S=\{s_1,\ldots,s_r\}$$ thì $$\langle S\rangle$$ là ảnh của đồng cấu

$$
\mathbb Z^r\longrightarrow A,\qquad (n_1,\ldots,n_r)\longmapsto\sum_{i=1}^r n_i s_i.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tập các tổng chứa $$0$$ và đóng đối với hiệu vì ta có thể đổi dấu các hệ số trong tổng thứ hai rồi ghép hai tổng. Tập này chứa $$S$$, và mọi nhóm con chứa $$S$$ đều chứa những tổng trên. Do đó nó chính là $$\langle S\rangle$$. Khi $$S$$ hữu hạn, tính giao hoán cho phép gom các hạng tử ứng với từng $$s_i$$. Điều này mô tả ảnh của ánh xạ từ $$\mathbb Z^r$$. Ánh xạ bảo toàn phép cộng vì $$(n_i+m_i)s_i=n_i s_i+m_i s_i$$ và ta có thể đổi chỗ các số hạng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Dạng của nhóm tuần hoàn)</p>

Nếu $$x$$ có cấp hữu hạn $$d$$, tức $$d$$ là số nguyên dương nhỏ nhất thỏa $$dx=0$$, thì $$\langle x\rangle\cong C_d$$, với $$C_d=(\mathbb Z/d\mathbb Z,+)$$. Nếu $$x$$ có cấp vô hạn thì $$\langle x\rangle\cong\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đồng cấu $$\theta_x\colon\mathbb Z\to\langle x\rangle$$, $$k\mapsto kx$$, toàn ánh. Nếu $$d<\infty$$, viết $$k=qd+r$$ với $$0\le r<d$$. Khi đó $$kx=rx$$, nên $$kx=0$$ đúng khi $$r=0$$, theo tính nhỏ nhất của $$d$$. Do đó $$\theta_x$$ cảm sinh một song ánh $$\mathbb Z/d\mathbb Z\to\langle x\rangle$$ bảo toàn phép cộng. Nếu cấp của $$x$$ vô hạn thì $$kx=0$$ kéo theo $$k=0$$. Vì thế $$\theta_x$$ đơn ánh.

</details>

**Ví dụ 4 (Nhóm hữu hạn sinh cần hai phần tử sinh)**

Trong $$\mathbb Z^2$$, ta có $$(m,n)=m(1,0)+n(0,1)$$. Giả sử một phần tử $$(a,b)$$ sinh ra cả nhóm. Vì $$(1,0)=k(a,b)$$ với một $$k\ne0$$, suy ra $$b=0$$. Khi đó mọi bội của $$(a,b)$$ đều có tọa độ thứ hai bằng $$0$$, mâu thuẫn với việc sinh được $$(0,1)$$. Vậy hai phần tử sinh là cần thiết.

**Ví dụ 5 (Nhóm con cộng và nhóm con nhân)**

Trong $$(\mathbb Z,+)$$, tập $$m\mathbb Z=\{mk\mid k\in\mathbb Z\}$$ là nhóm con với mỗi $$m\in\mathbb N$$. Nó chứa $$0$$ và hiệu của hai phần tử $$mk-m\ell=m(k-\ell)$$ vẫn thuộc $$m\mathbb Z$$. Với ký hiệu cộng, một tập khác rỗng là nhóm con nếu nó đóng đối với phép lấy hiệu. Tuy nhiên, hợp $$2\mathbb Z\cup 3\mathbb Z$$ chứa $$2$$ và $$3$$ nhưng không chứa $$2+3=5$$, nên không là nhóm con.

Trong $$(\mathbb R\setminus\{0\},\cdot)$$, tập $$\mathbb R_{>0}$$ chứa $$1$$, và thương $$x/y$$ của hai số dương vẫn dương. Do đó $$\mathbb R_{>0}$$ là nhóm con đối với phép nhân.

**Ví dụ 6 (Tập sinh cho hai nhóm cộng)**

Nhóm $$\mathbb Z=\langle 1\rangle$$ có vô hạn phần tử. Nhóm Klein $$V_4=(\mathbb Z/2\mathbb Z)^2$$ với phép cộng theo tọa độ được sinh bởi $$(1,0)$$ và $$(0,1)$$. Mọi phần tử khác $$0$$ cộng với chính nó đều cho $$0$$, nên một phần tử chỉ sinh được tối đa hai phần tử. Do đó $$V_4$$ hữu hạn sinh và cần ít nhất hai phần tử sinh.

**Ví dụ 7 (Các nhóm con của một nhóm tuần hoàn cấp sáu)**

Cho $$g$$ có cấp hữu hạn $$n$$. Đồng cấu $$\theta_g\colon\mathbb Z\to\langle g\rangle$$ có hạt nhân (kernel) $$n\mathbb Z$$ và toàn ánh, nên $$\mathbb Z/n\mathbb Z\cong\langle g\rangle$$ qua $$k+n\mathbb Z\mapsto g^k$$. Như vậy, mỗi nhóm tuần hoàn hữu hạn có lực lượng $$n$$ đẳng cấu với nhóm cộng các lớp nguyên theo $$n\mathbb Z$$.

Với $$G=\langle g\rangle$$ và $$g$$ có cấp $$6$$, hai phần tử sinh là $$g,g^5$$. Từ các ước $$1,2,3,6$$ của $$6$$, ta lần lượt thu được các nhóm con $$G$$, $$\{e_G,g^2,g^4\}$$, $$\{e_G,g^3\}$$ và $$\{e_G\}$$.

## 4. Nhóm thương và tổng trực tiếp {#quotients-and-direct-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nhóm thương của nhóm giao hoán)</p>

Mọi nhóm con $$B\le A$$ đều chuẩn tắc. Nhóm thương (quotient group) $$A/B$$ là nhóm giao hoán với phép cộng $$(x+B)+(y+B)=(x+y)+B$$. Phép chiếu $$x\mapsto x+B$$ toàn ánh và có hạt nhân $$B$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ta có $$x+b-x=b$$ với mọi $$x\in A$$ và $$b\in B$$. Nếu thay $$x,y$$ lần lượt bằng $$x+b_1,y+b_2$$ với $$b_1,b_2\in B$$, tổng thay đổi một lượng $$b_1+b_2\in B$$, nên lớp của tổng giữ nguyên. Các tiên đề nhóm truyền từ $$A$$ xuống các lớp, với phần tử trung hòa $$B$$ và phần tử đối của $$x+B$$ là $$-x+B$$. Mọi lớp có một đại diện. Cuối cùng, $$x+B=B$$ đúng khi $$x\in B$$, nên hạt nhân của phép chiếu là $$B$$.

</details>

**Ví dụ 8 (Ảnh và hạt nhân của phép chiếu tọa độ)**

Trên $$\mathbb Z\times\mathbb Z$$, cộng theo từng tọa độ. Xét $$p\colon\mathbb Z\times\mathbb Z\to\mathbb Z$$, $$p(m,n)=m$$. Đây là đồng cấu vì $$p((m,n)+(m',n'))=m+m'=p(m,n)+p(m',n')$$. Ta có

$$
\operatorname{Im}(p)=\mathbb Z,\qquad \ker p=\{0\}\times\mathbb Z.
$$

Mỗi $$m$$ là ảnh của $$(m,0)$$ nên $$p$$ toàn ánh. Hạt nhân còn chứa $$(0,1)$$, nên $$p$$ không đơn ánh. Hai cặp có cùng ảnh đúng khi hiệu của chúng có tọa độ thứ nhất bằng $$0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổng trực tiếp ngoài và tổng trực tiếp trong)</p>

Cho họ nhóm giao hoán $$(A_i)_{i\in I}$$. **Tổng trực tiếp ngoài** (external direct sum) là nhóm các bộ có hữu hạn tọa độ khác $$0$$, với phép cộng theo tọa độ.

$$
\bigoplus_{i\in I}A_i
=\left\{(x_i)_{i\in I}\in\prod_{i\in I}A_i
\ \middle|\ \#\{i\in I\mid x_i\ne0\}<\infty\right\}.
$$

Nếu mỗi $$A_i\le A$$, ta nói $$A$$ là **tổng trực tiếp trong** (internal direct sum) của các $$A_i$$ nếu ánh xạ cộng dưới đây là một đẳng cấu.

$$
\Phi\colon\bigoplus_{i\in I}A_i\longrightarrow A,\qquad (x_i)_{i\in I}\longmapsto\sum_{i\in I}x_i.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn tổng trực tiếp trong)</p>

Nhóm $$A$$ là tổng trực tiếp trong của các nhóm con $$A_i$$ khi và chỉ khi

$$
A=\sum_{i\in I}A_i,\qquad
\forall i\in I,\quad A_i\cap\sum_{j\ne i}A_j=\{0\}.
$$

Ở đây, tổng các nhóm con gồm các tổng hữu hạn với mỗi số hạng lấy từ nhóm con tương ứng. Với hai nhóm con $$B,C$$, tiêu chuẩn trở thành $$A=B+C$$ và $$B\cap C=\{0\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ánh xạ $$\Phi$$ là đồng cấu nhờ tính giao hoán. Nó toàn ánh đúng khi mọi phần tử của $$A$$ là một tổng như trên. Nếu $$\sum_i x_i=0$$, thì với mỗi $$i$$, ta có $$x_i=-\sum_{j\ne i}x_j\in A_i\cap\sum_{j\ne i}A_j$$. Nếu mọi giao bằng $$\{0\}$$, tất cả các $$x_i$$ đều bằng $$0$$ và $$\Phi$$ đơn ánh. Ngược lại, nếu $$x\in A_i\cap\sum_{j\ne i}A_j$$, ta có $$x=\sum_{j\ne i}y_j$$ với hữu hạn số hạng khác $$0$$. Bộ có tọa độ $$x$$ tại $$i$$ và $$-y_j$$ ở các vị trí còn lại thuộc hạt nhân của $$\Phi$$. Tính đơn ánh buộc $$x=0$$.

</details>

**Nhận xét 1 (Giao từng cặp trong một họ nhóm con)**

Trong $$C_2\times C_2$$, ba nhóm con sinh bởi $$(1,0),(0,1),(1,1)$$ có các giao từng cặp bằng $$\{0\}$$. Tuy nhiên, $$(1,1)=(1,0)+(0,1)$$, nên nhóm con thứ ba nằm trong tổng của hai nhóm đầu. Đây là lý do tiêu chuẩn trên xét giao của một nhóm con với tổng của tất cả các nhóm con còn lại.

**Ví dụ 9 (Tổng trực tiếp trong của hai nhóm con của một nhóm tuần hoàn)**

Trong $$C_6$$, đặt $$B=\langle[3]\rangle=\{[0],[3]\}$$ và $$C=\langle[2]\rangle=\{[0],[2],[4]\}$$. Hai nhóm con có giao $$\{[0]\}$$ và tổng chứa $$[1]=[3]-[2]$$, phần tử sinh của $$C_6$$. Vì vậy $$C_6=B\oplus C\cong C_2\times C_3$$. Mỗi lớp theo $$6$$ có đúng một biểu diễn thành tổng của một phần tử trong $$B$$ và một phần tử trong $$C$$.

**Ví dụ 10 (Dãy số nguyên có giá hữu hạn)**

Dãy $$(1,1,\ldots)$$ thuộc $$\prod_{n\ge1}\mathbb Z$$. Trong $$\bigoplus_{n\ge1}\mathbb Z$$, mỗi phần tử chỉ có hữu hạn số hạng khác $$0$$ và có thể viết thành tổng hữu hạn của các bội nguyên của dãy $$j_n(1)$$. Chẳng hạn, $$(2,0,-3,0,\ldots)=2j_1(1)-3j_3(1)$$.

**Ví dụ 11 (Phân tích số hữu tỷ dương)**

Gọi $$\mathcal P$$ là tập số nguyên tố. Với mỗi $$r\in\mathbb Q_{>0}$$, phân tích tử và mẫu thành thừa số nguyên tố rồi lấy hiệu số mũ của từng số nguyên tố. Kết quả là một họ số nguyên có giá hữu hạn (finite support) $$(a_p)_{p\in\mathcal P}$$, xác định duy nhất và thỏa $$r=\prod_{p\in\mathcal P}p^{a_p}$$. Chẳng hạn $$12/5=2^2\cdot 3^1\cdot 5^{-1}$$. Nhân hai số hữu tỷ cộng các số mũ theo từng tọa độ, nên phép gán $$(a_p)_{p\in\mathcal P}\mapsto\prod_{p\in\mathcal P}p^{a_p}$$ là đẳng cấu từ $$\bigoplus_{p\in\mathcal P}\mathbb Z$$ lên $$(\mathbb Q_{>0},\times)$$.

**Ví dụ 12 (Nhóm cộng các phép tịnh tiến)**

Xét nhóm các ánh xạ affine $$f_{a,b}(x)=ax+b$$ trên $$\mathbb R$$, với $$a\ne0$$. Do $$f_{a,b}\circ f_{c,d}=f_{ac,ad+b}$$, phép gán $$f_{a,b}\mapsto a$$ là đồng cấu vào $$\mathbb R^\times$$. Hạt nhân gồm đúng các phép tịnh tiến $$f_{1,b}$$, nên chúng lập thành một nhóm con chuẩn tắc. Các phép tịnh tiến giao hoán vì $$f_{1,b}\circ f_{1,d}=f_{1,b+d}$$. Ánh xạ $$b\mapsto f_{1,b}$$ là một đẳng cấu từ $$(\mathbb R,+)$$ lên nhóm tịnh tiến.

## 5. Phần xoắn và thành phần theo số nguyên tố {#torsion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm con xoắn và phần bị triệt tiêu bởi một số nguyên)</p>

Cho nhóm giao hoán $$A$$, số nguyên $$n\ge1$$ và số nguyên tố $$p$$. Đặt

$$
\begin{aligned}
A[n]&=\{x\in A\mid nx=0\},\\
T(A)&=\{x\in A\mid \exists n\ge1,\ nx=0\},\\
A_p&=\{x\in A\mid \exists k\ge0,\ p^k x=0\}.
\end{aligned}
$$

Ta gọi $$T(A)$$ là **nhóm con xoắn** (torsion subgroup) và $$A_p$$ là **thành phần $$p$$-nguyên sơ** (p-primary component). Nhóm $$A$$ gọi là **không xoắn** (torsion-free) nếu $$T(A)=\{0\}$$ và là **nhóm xoắn** (torsion group) nếu $$T(A)=A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính chất của phần xoắn)</p>

Các tập $$A[n]$$, $$T(A)$$ và $$A_p$$ đều là nhóm con của $$A$$. Nhóm thương $$A/T(A)$$ không xoắn. Với mọi đồng cấu $$f\colon A\to B$$ giữa hai nhóm giao hoán, ta có $$f(T(A))\subseteq T(B)$$ và $$f(A_p)\subseteq B_p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$A[n]=\ker[n]$$ nên $$A[n]$$ là nhóm con. Nếu $$mx=0$$ và $$ny=0$$ thì $$(mn)(x-y)=0$$, chứng tỏ $$T(A)$$ đóng đối với hiệu. Nếu $$p^r x=0$$ và $$p^s y=0$$ thì $$p^{\max(r,s)}(x-y)=0$$, cho cùng kết luận với $$A_p$$. Cả hai tập đều chứa $$0$$.

Giả sử $$n(x+T(A))=T(A)$$ với $$n\ge1$$. Khi đó $$nx\in T(A)$$, nên tồn tại $$m\ge1$$ sao cho $$m(nx)=0$$. Suy ra $$x\in T(A)$$ và $$x+T(A)=T(A)$$. Vậy lớp duy nhất có cấp hữu hạn trong nhóm thương là phần tử trung hòa. Cuối cùng, nếu $$nx=0$$ thì $$nf(x)=f(nx)=0$$. Áp dụng với mọi $$n$$ hoặc với $$n=p^k$$ cho hai tính chất về ảnh.

</details>

**Ví dụ 13 (Phần xoắn của một nhóm vô hạn)**

Với $$A=\mathbb Z\times C_6$$, nếu $$n(m,[a])=0$$ với $$n\ge1$$ thì $$nm=0$$ trong $$\mathbb Z$$, nên $$m=0$$. Ngược lại, nhân mọi phần tử dạng $$(0,[a])$$ với $$6$$ cho $$0$$. Do đó $$T(A)=\{0\}\times C_6$$. Hai thành phần nguyên sơ khác $$\{0\}$$ là $$A_2=\{0\}\times\langle[3]\rangle$$ và $$A_3=\{0\}\times\langle[2]\rangle$$. Nhóm thương theo $$T(A)$$ đẳng cấu với $$\mathbb Z$$ qua ánh xạ chiếu lên tọa độ thứ nhất.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân rã theo các số nguyên tố) (primary decomposition)</p>

Với mọi nhóm giao hoán $$A$$, nhóm con xoắn là tổng trực tiếp trong của các thành phần nguyên sơ.

$$
T(A)=\bigoplus_{p\ \text{ nguyên tố}} A_p.
$$

Nếu $$A$$ hữu hạn, $$A=T(A)$$ và $$\lvert A\rvert=\prod_{i=1}^r p_i^{a_i}$$ với các số nguyên tố phân biệt $$p_i$$, thì

$$
A=\bigoplus_{i=1}^r A_{p_i},\qquad A_{p_i}=A[p_i^{a_i}],\qquad
\lvert A_{p_i}\rvert=p_i^{a_i}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tồn tại.** Cho phần tử xoắn $$x\ne0$$ có cấp $$N=p_1^{a_1}\cdots p_r^{a_r}$$. Đặt $$M_i=N/p_i^{a_i}$$. Mỗi số nguyên tố chia $$N$$ vắng mặt trong ít nhất một $$M_i$$, nên $$\gcd(M_1,\ldots,M_r)=1$$. Theo đẳng thức Bézout (Bézout’s identity), chọn $$u_i\in\mathbb Z$$ sao cho $$\sum_i u_iM_i=1$$. Với $$x_i=u_iM_i x$$, ta có

$$
x=\sum_i x_i,\qquad p_i^{a_i}x_i=u_iNx=0.
$$

Do đó $$x_i\in A_{p_i}$$. Phần tử $$0$$ có biểu diễn bằng tổng rỗng.

**Duy nhất.** Giả sử $$\sum_{i=1}^r y_i=0$$, với $$y_i\in A_{p_i}$$ và $$p_i^{b_i}y_i=0$$. Cố định $$i$$ rồi nhân đẳng thức với $$Q_i=\prod_{j\ne i}p_j^{b_j}$$. Mọi số hạng trừ số hạng thứ $$i$$ đều bị triệt tiêu, nên $$Q_i y_i=0$$. Vì $$\gcd(Q_i,p_i^{b_i})=1$$, một tổ hợp nguyên của hai số này bằng $$1$$. Áp dụng tổ hợp ấy lên $$y_i$$ cho $$y_i=0$$. Điều này đúng với từng $$i$$, nên tổng trực tiếp.

**Nhóm hữu hạn.** Theo Lagrange, mọi cấp phần tử chia $$\lvert A\rvert$$. Vì vậy $$A_p=\{0\}$$ với $$p\nmid\lvert A\rvert$$, còn $$A_{p_i}=A[p_i^{a_i}]$$. Chọn một tập sinh (generating set) hữu hạn có $$r_i$$ phần tử của $$A_{p_i}$$, chẳng hạn lấy tất cả phần tử của nó. Ánh xạ cộng các bội của các phần tử sinh cho đồng cấu toàn ánh $$C_{p_i^{a_i}}^{\,r_i}\to A_{p_i}$$ vì mỗi phần tử sinh bị triệt tiêu bởi $$p_i^{a_i}$$. Theo công thức lực lượng của ảnh và hạt nhân, $$\lvert A_{p_i}\rvert$$ chia $$p_i^{a_i r_i}$$, nên là một lũy thừa của $$p_i$$. Mặt khác, $$\lvert A\rvert=\prod_i\lvert A_{p_i}\rvert$$ do tổng trực tiếp. So sánh số mũ của từng số nguyên tố cho $$\lvert A_{p_i}\rvert=p_i^{a_i}$$.

</details>

## 6. Phân loại nhóm giao hoán hữu hạn {#finite-classification}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân rã nhóm giao hoán hữu hạn cấp lũy thừa nguyên tố)</p>

Nếu $$P$$ là nhóm giao hoán hữu hạn có cấp là lũy thừa của số nguyên tố $$p$$, thì $$P$$ đẳng cấu với tổng trực tiếp của các nhóm tuần hoàn có cấp là lũy thừa dương của $$p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Quy nạp theo $$\lvert P\rvert$$. Trường hợp $$P=\{0\}$$ ứng với tổng trực tiếp rỗng. Nếu $$P\ne\{0\}$$, chọn $$x\in P$$ có cấp lớn nhất $$p^a$$ và đặt $$B=\langle x\rangle$$. Theo Lagrange, cấp của mỗi phần tử là một lũy thừa của $$p$$. Do cách chọn $$x$$, các cấp ấy đều chia $$p^a$$, nên $$p^a z=0$$ với mọi $$z\in P$$.

**Phân rã nhóm thương.** Vì $$\lvert P/B\rvert<\lvert P\rvert$$, giả thiết quy nạp cho phép viết $$P/B$$ thành tổng trực tiếp trong của các nhóm tuần hoàn sinh bởi $$\bar y_j$$, có cấp lần lượt $$p^{b_j}$$. Mỗi $$b_j\le a$$ vì $$p^a$$ triệt tiêu mọi phần tử của nhóm thương.

**Chọn đại diện có cùng cấp.** Với mỗi $$j$$, lấy $$y_j\in P$$ có ảnh $$\bar y_j$$. Do $$p^{b_j}\bar y_j=0$$, tồn tại $$k_j\in\mathbb Z$$ sao cho $$p^{b_j}y_j=k_jx$$. Nhân hai vế với $$p^{a-b_j}$$ cho

$$
0=p^a y_j=p^{a-b_j}k_jx.
$$

Vì $$x$$ có cấp $$p^a$$, ta có $$p^a\mid p^{a-b_j}k_j$$, nên $$p^{b_j}\mid k_j$$. Viết $$k_j=p^{b_j}t_j$$ và đặt $$z_j=y_j-t_jx$$. Khi đó $$p^{b_j}z_j=0$$ và ảnh của $$z_j$$ vẫn là $$\bar y_j$$. Vì ảnh có cấp $$p^{b_j}$$, cấp của $$z_j$$ cũng đúng bằng $$p^{b_j}$$.

**Dựng tổng trực tiếp trong.** Các ảnh $$\bar y_j$$ sinh ra $$P/B$$. Do đó, với mỗi $$y\in P$$, ta có thể trừ một tổ hợp nguyên của các $$z_j$$ để thu được một phần tử thuộc $$B$$. Vậy $$P=B+\sum_j\langle z_j\rangle$$. Nếu

$$
b+\sum_j m_jz_j=0,\qquad b\in B,
$$

thì chiếu xuống $$P/B$$ cho $$\sum_j m_j\bar y_j=0$$. Tổng trong nhóm thương là tổng trực tiếp, nên từng $$m_j\bar y_j=0$$, tức $$p^{b_j}\mid m_j$$. Vậy từng $$m_jz_j=0$$ và tiếp theo $$b=0$$. Do đó phép cộng các thành phần là đơn ánh, và ta thu được

$$
P=B\oplus\bigoplus_j\langle z_j\rangle.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các ước sơ cấp và tính duy nhất)</p>

Mọi nhóm giao hoán hữu hạn đẳng cấu với tổng trực tiếp hữu hạn các nhóm $$C_{p^a}$$, với $$p$$ nguyên tố và $$a\ge1$$. Các lũy thừa $$p^a$$ xuất hiện trong phân rã gọi là **ước sơ cấp** (elementary divisor). Số lần xuất hiện của mỗi $$p^a$$ được xác định bởi nhóm.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tính tồn tại theo từ phân rã nguyên sơ và định lý vừa chứng minh cho từng thành phần $$p$$-nguyên sơ. Để chứng minh tính duy nhất, cố định một số nguyên tố $$p$$ và giả sử

$$
A_p\cong C_{p^{a_1}}\oplus\cdots\oplus C_{p^{a_s}}.
$$

Trong $$C_{p^a}$$, lớp $$[k]$$ thỏa $$p^j[k]=[0]$$ đúng khi $$p^a\mid p^j k$$. Nếu $$j<a$$ thì $$k$$ phải chia hết cho $$p^{a-j}$$, cho đúng $$p^j$$ lớp. Nếu $$j\ge a$$ thì cả $$p^a$$ lớp đều thỏa. Do đó, với mỗi $$j\ge0$$,

$$
\lvert A_p[p^j]\rvert=p^{u_j},\qquad
u_j=\sum_{i=1}^s\min(j,a_i).
$$

Mỗi số hạng $$\min(j,a_i)-\min(j-1,a_i)$$ bằng $$1$$ khi $$a_i\ge j$$ và bằng $$0$$ trong trường hợp còn lại. Vì thế

$$
u_j-u_{j-1}=\#\{i\mid a_i\ge j\}\quad(j\ge1).
$$

Lấy hiệu tiếp tại $$j$$ và $$j+1$$ cho số mũ đúng bằng $$j$$. Các tập $$A_p[p^j]$$ được xác định bằng phép toán nhóm, nên lực lượng của chúng được bảo toàn qua đẳng cấu. Vậy các thừa số $$C_{p^a}$$ được xác định duy nhất đến thứ tự.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các nhân tử bất biến)</p>

Mọi nhóm giao hoán hữu hạn có dạng

$$
A\cong C_{d_1}\oplus\cdots\oplus C_{d_t},
\qquad 1<d_1\mid d_2\mid\cdots\mid d_t.
$$

Dãy $$d_1,\ldots,d_t$$ là duy nhất. Các số này gọi là **nhân tử bất biến** (invariant factor) của $$A$$. Nhóm tầm thường ứng với dãy rỗng.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong $$C_m\times C_n$$, cấp của $$([1],[1])$$ là bội chung nhỏ nhất của $$m,n$$ vì một bội của phần tử này bằng $$0$$ đúng khi số bội chia hết cho cả $$m,n$$. Nếu $$\gcd(m,n)=1$$, cấp ấy bằng $$mn$$, tức bằng lực lượng của nhóm tích. Do đó $$C_m\times C_n\cong C_{mn}$$. Lặp lại cho hữu hạn thừa số có cấp đôi một nguyên tố cùng nhau.

Với mỗi $$p$$, sắp xếp dãy số mũ của các thừa số $$p$$-nguyên sơ theo thứ tự không giảm. Chọn $$t$$ là độ dài lớn nhất trong các dãy. Thêm các số $$0$$ vào đầu những dãy ngắn hơn để mọi dãy cùng độ dài $$t$$. Gọi $$b_{p,j}$$ là số mũ ở vị trí $$j$$ và đặt

$$
d_j=\prod_p p^{b_{p,j}},\qquad 1\le j\le t.
$$

Ở mỗi vị trí $$j$$, các lũy thừa của các số nguyên tố khác nhau có cấp đôi một nguyên tố cùng nhau, nên gộp thành $$C_{d_j}$$. Vì $$b_{p,j}\le b_{p,j+1}$$ với mỗi $$p$$, ta có $$d_j\mid d_{j+1}$$. Để thấy tính duy nhất, tách từng $$C_{d_j}$$ trở lại thành các thừa số theo số nguyên tố bằng chính công thức tích cấp nguyên tố cùng nhau. Điều kiện chia hết buộc các số mũ ở mỗi hàng không giảm. Các số mũ dương đã được xác định duy nhất, và $$d_1>1$$ bảo đảm có ít nhất một hàng không cần thêm số $$0$$. Do đó cả $$t$$ lẫn các $$d_j$$ đều được xác định.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Số mũ và tiêu chuẩn tuần hoàn)</p>

**Số mũ** (exponent) của nhóm giao hoán hữu hạn $$A$$ là số nguyên dương nhỏ nhất $$m$$ sao cho $$mx=0$$ với mọi $$x\in A$$. Nếu $$A\ne\{0\}$$ có các nhân tử bất biến $$d_1\mid\cdots\mid d_t$$ thì số mũ bằng $$d_t$$ và có phần tử cấp $$d_t$$. Nhóm $$A$$ tuần hoàn khi và chỉ khi số mũ bằng $$\lvert A\rvert$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì mỗi $$d_i$$ chia $$d_t$$, nhân với $$d_t$$ triệt tiêu mọi tọa độ trong $$\bigoplus_i C_{d_i}$$. Phần tử có tọa độ cuối bằng $$[1]$$ và các tọa độ còn lại bằng $$0$$ có cấp $$d_t$$, nên mọi số nguyên triệt tiêu cả nhóm phải chia hết cho $$d_t$$. Vậy số mũ đúng bằng $$d_t$$. Nếu $$d_t=\lvert A\rvert$$, phần tử cấp $$d_t$$ sinh cả nhóm. Ngược lại, nếu $$A$$ tuần hoàn, phần tử sinh có cấp $$\lvert A\rvert$$ và mọi phần tử đều bị triệt tiêu bởi $$\lvert A\rvert$$. Nhóm tầm thường có số mũ $$1$$, cũng bằng cấp của nó.

</details>

**Ví dụ 14 (Lagrange trong nhóm các lớp khả nghịch)**

Với $$n\ge2$$, các lớp $$[a]$$ nguyên tố cùng nhau với $$n$$ lập thành nhóm nhân $$(\mathbb Z/n\mathbb Z)^\times$$. Thật vậy, $$[a]$$ khả nghịch đúng khi tồn tại $$b$$ sao cho $$ab\equiv1\pmod n$$, tương đương với $$\gcd(a,n)=1$$ theo đẳng thức Bézout. Nhóm có $$\varphi(n)$$ phần tử, nên Lagrange cho $$a^{\varphi(n)}\equiv1\pmod n$$. Với $$n=p$$ nguyên tố, $$\varphi(p)=p-1$$ và ta thu được định lý Fermat nhỏ $$a^{p-1}\equiv1\pmod p$$ khi $$p\nmid a$$. Chẳng hạn với $$n=10$$, bốn lớp khả nghịch có đại diện $$1,3,7,9$$ và $$3^4=81\equiv1\pmod{10}$$.

**Ví dụ 15 (Số mũ và cấp của nhóm Klein)**

Trong $$V_4$$, phần tử trung hòa có cấp $$1$$ và ba phần tử còn lại có cấp $$2$$. Số mũ của nhóm là $$2$$, còn lực lượng của nhóm là $$4$$. Với $$d=2$$, cả bốn phần tử đều thỏa $$x+x=0$$.

**Ví dụ 16 (Khôi phục các ước sơ cấp từ lực lượng của hạt nhân)**

Giả sử $$P$$ là nhóm giao hoán cấp $$64$$, với $$\lvert P[2]\rvert=8$$, $$\lvert P[4]\rvert=32$$ và $$\lvert P[8]\rvert=64$$. Lấy số mũ của $$2$$ trong các lực lượng này cho $$u_1=3,u_2=5,u_3=6$$. Vì $$u_0=0$$ và $$u_4=u_3$$, các hiệu liên tiếp là $$3,2,1,0$$. Vậy có ba thừa số có số mũ ít nhất $$1$$, hai thừa số có số mũ ít nhất $$2$$ và một thừa số có số mũ ít nhất $$3$$. Suy ra $$P\cong C_2\oplus C_4\oplus C_8$$.

**Ví dụ 17 (Phân loại các nhóm giao hoán cấp mười hai)**

Với $$12=2^2\cdot3$$, thành phần nguyên sơ ứng với $$3$$ có cấp $$3$$, nên là $$C_3$$. Thành phần ứng với $$2$$ có cấp $$4$$. Hai cách viết tổng các số mũ bằng $$2$$ là $$2$$ và $$1+1$$, cho $$C_4$$ và $$C_2\oplus C_2$$. Vì vậy có đúng hai dạng đẳng cấu.

$$
\begin{aligned}
C_4\oplus C_3&\cong C_{12},\\
C_2\oplus C_2\oplus C_3&\cong C_2\oplus C_6.
\end{aligned}
$$

Nhóm $$C_{12}$$ có một phần tử cấp $$12$$. Trong $$C_2\oplus C_6$$, nhân với $$6$$ triệt tiêu mọi phần tử. Tính chất này cho thấy hai nhóm khác kiểu đẳng cấu.

**Nhận xét 2 (Cấp không chứa bình phương số nguyên tố)**

Nếu $$\lvert A\rvert$$ không chia hết cho bình phương của bất kỳ số nguyên tố nào, thì mỗi thành phần nguyên sơ có cấp nguyên tố và do đó tuần hoàn. Các cấp này đôi một nguyên tố cùng nhau, nên khi gộp lại ta được $$A\cong C_{\lvert A\rvert}$$.

## 7. Đếm cách tô màu bằng nhóm tuần hoàn {#cyclic-rotation-action}

**Ví dụ 18 (Đếm cách tô màu ba đỉnh tới phép quay)**

Tô mỗi đỉnh của một tam giác đều bằng một trong hai màu. Phép quay $$120^\circ$$ sinh nhóm tuần hoàn gồm ba phép quay. Nhóm này tác động lên $$2^3=8$$ cách tô bằng cách chuyển màu theo các đỉnh. Phép đồng nhất cố định cả tám cách. Mỗi phép quay còn lại tuần hoàn qua cả ba đỉnh, nên chỉ cố định hai cách tô một màu. Theo bổ đề Burnside (Burnside’s lemma), số quỹ đạo là trung bình số cách tô bất động dưới mỗi phép quay, bằng $$(8+2+2)/3=4$$. Bốn quỹ đạo ứng với $$0,1,2,3$$ đỉnh mang màu thứ nhất.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.4. Chương III, § III.3 và § III.6. Chương V, §§ V.1–V.3 và V.5–V.7.
