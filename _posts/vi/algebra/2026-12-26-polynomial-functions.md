---
title: "Hàm đa thức"
slug: polynomial-functions
topics: [algebra]
order: 110
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Từ đại số giao hoán của đa thức, chúng ta khảo sát cụ thể tính chất của chúng khi xác định rõ $$X$$ là một biến $$x \in \mathbb R$$ hay $$X$$ là một hàm số bất kỳ. Trong phạm vi của bài viết này chúng ta tập trung trường hợp $$x \in \mathbb K$$ với $$K$$ là một trường. Bài viết này củng cố nền tảng và ngôn ngữ đa thức cho sinh viên, là công cụ mạnh cho việc khảo sát các thao tác thu gọn ma trận. Sinh viên có thể bỏ qua trong lần đọc đầu tiên và tham khảo sau nếu có nhu cầu.

## 2. Phép thế và hàm đa thức {#substitution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đồng cấu thế và tính duy nhất)</p>

Cho $$K$$ là một trường, $$A$$ là một $$K$$-đại số kết hợp có đơn vị $$1_A$$ và $$x\in A$$. Tồn tại duy nhất một đồng cấu $$K$$-đại số $$\operatorname{ev}_x:K[X]\to A$$ gửi $$X$$ tới $$x$$. Đồng cấu này gọi là **đồng cấu thế** (substitution homomorphism), được cho bởi

$$
\operatorname{ev}_x(F)=F(x)=\sum_{j=0}^{n}c_j x^j,
\qquad F=\sum_{j=0}^{n}c_jX^j,\qquad x^0=1_A.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Một đồng cấu $$K$$-đại số bảo toàn đơn vị và phép nhân vô hướng. Vì vậy nếu gửi $$X$$ tới $$x$$, nó phải gửi $$X^j$$ tới $$x^j$$, và tính tuyến tính buộc ảnh của $$F$$ bằng tổng trên. Ngược lại, công thức đó xác định một ánh xạ tuyến tính gửi $$1$$ tới $$1_A$$ và $$X$$ tới $$x$$. Nếu $$G=\sum_j d_jX^j$$ thì

$$
F(x)G(x)
=\sum_{i,j}c_id_j x^ia^j
=\sum_k\left(\sum_{i+j=k}c_id_j\right)x^k
=(FG)(x).
$$

Ở đây các hệ số vô hướng giao hoán với mọi phần tử của $$A$$. Vậy ánh xạ cũng bảo toàn tích, kể cả khi $$A$$ là đại số ma trận.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm đa thức và điểm không)</p>

Với $$F\in K[X]$$, **hàm đa thức** (polynomial function) do $$F$$ xác định trên $$A$$ là $$\widehat F_A:A\to A$$, $$x\mapsto F(x)$$. Một phần tử $$x\in A$$ là **điểm không** (zero) của $$F$$ nếu $$F(x)=0_A$$.

Trang bị cho tập các hàm $$A\to A$$ phép toán theo từng điểm. Khi đó ánh xạ $$F\mapsto\widehat F_A$$ là một đồng cấu $$K$$-đại số vì tại mỗi $$x$$, phép thế $$F\mapsto F(x)$$ là một đồng cấu.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đa thức tối tiểu, phần tử đại số và phần tử siêu việt)</p>

Ideal $$I_x=\{F\in K[X]:F(x)=0_A\}=\ker\operatorname{ev}_x$$ chứa các quan hệ đa thức của $$x$$. Nếu $$I_x\ne(0)$$, ta gọi phần tử sinh monic duy nhất $$\mu_{x,K}$$ của $$I_x$$ là **đa thức tối tiểu** (minimal polynomial) của $$x$$ trên $$K$$. Tương đương, đó là đa thức monic có bậc nhỏ nhất trong các đa thức khác $$0$$ triệt tiêu tại $$x$$, và

$$
F(x)=0_A\quad\Longleftrightarrow\quad \mu_{x,K}\mid F.
$$

Khi $$A=L$$ là một trường mở rộng của $$K$$, phần tử $$x$$ là **đại số** (algebraic) trên $$K$$ nếu $$I_x\ne(0)$$ và **siêu việt** (transcendental) trên $$K$$ nếu $$I_x=(0)$$. Bậc của một phần tử đại số trên $$K$$ là $$\deg\mu_{x,K}$$.

</div>

**Ví dụ 1 (Thế một ma trận vào đa thức)**

Trong $$M_2(\mathbb Q)$$, xét

$$
M=\begin{pmatrix}0&2\\1&0\end{pmatrix},
\qquad M^2=\begin{pmatrix}2&0\\0&2\end{pmatrix}=2I_2 .
$$

Vì vậy $$(X^2-2)(M)=0$$. Không có hằng số khác $$0$$ nào triệt tiêu tại $$M$$ vì phép thế gửi $$c$$ tới $$cI_2$$. Nếu $$uX+v$$ với $$u\ne0$$ triệt tiêu tại $$M$$ thì $$M=-(v/u)I_2$$, trái với hệ số ngoài đường chéo. Do đó $$\mu_{M,\mathbb Q}=X^2-2$$. Chẳng hạn, để tính $$(X^3+3X+1)(M)$$ ta thay $$M^3=2M$$ và thu được $$5M+I_2$$.

**Nhận xét 1 (Thế một đa thức vào một đa thức khác)**

Với $$G\in K[X]$$, phép thế vào $$G$$ cho đa thức hợp thành (composition) $$(F\circ G)(X)=F(G(X))$$. Nếu $$F,G$$ đều khác hằng, hạng tử bậc cao nhất của $$F(G(X))$$ đến từ $$\operatorname{lc}(F)G(X)^{\deg F}$$. Do đó $$\deg(F\circ G)=(\deg F)(\deg G)$$. Với $$G$$ khác hằng, phép thế $$F\mapsto F\circ G$$ là đơn ánh vì mọi $$F\ne0$$ vẫn cho ảnh khác $$0$$, kể cả khi $$F$$ là hằng.

## 3. Nghiệm và nội suy Lagrange {#roots-and-interpolation}

### 3.1. Nghiệm của đa thức {#polynomial-roots}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nghiệm của đa thức)</p>

Cho $$F\in K[X]$$ và $$L$$ là một trường mở rộng (field extension) của $$K$$. Phần tử $$x\in L$$ là **nghiệm** (root) của $$F$$ trong $$L$$ nếu

$$
F(x)=0_L.
$$

Tập nghiệm của $$F$$ trong $$L$$ là $$Z_L(F)=\{x\in L:F(x)=0_L\}$$. Chẳng hạn, với $$F=X^2+1$$, ta có $$Z_{\mathbb R}(F)=\varnothing$$, còn $$Z_{\mathbb C}(F)=\{i,-i\}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý nhân tử và chặn số nghiệm)</p>

Cho $$F\in K[X]$$ và $$x\in K$$. Dư khi chia $$F$$ cho $$X-x$$ là $$F(x)$$. Do đó $$F(x)=0$$ khi và chỉ khi $$X-x\mid F$$. Tổng quát hơn, với $$x_1,\ldots,x_r$$ phân biệt trong $$K$$,

$$
(\forall i,\ F(x_i)=0)
\quad\Longleftrightarrow\quad
\prod_{i=1}^r(X-x_i)\mid F.
$$

Vì vậy đa thức khác $$0$$ bậc $$n$$ có nhiều nhất $$n$$ nghiệm phân biệt trong $$K$$, hoặc trong bất kỳ trường mở rộng nào của $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Chia Euclid cho $$F=(X-x)Q+c$$ với $$c\in K$$. Thế $$X=x$$ cho $$c=F(x)$$. Với nhiều nghiệm, giả sử đã tách được $$F=\prod_{i=1}^{j-1}(X-x_i)Q_j$$. Thế $$x_j$$ vào hai vế. Vì từng $$x_j-x_i\ne0$$, ta suy ra $$Q_j(x_j)=0$$ và do đó $$X-x_j\mid Q_j$$. Quy nạp cho tích cần tìm. Nếu $$F\ne0$$, bậc của tích chia $$F$$ không thể vượt quá $$\deg F$$. Lập luận áp dụng trong trường mở rộng vì bậc của $$F$$ giữ nguyên khi xét các hệ số trong trường đó.

</details>

**Nhận xét 2 (Số nghiệm trong một đại số)**

Chặn số nghiệm dùng khả năng khử thừa số khác $$0$$ trong trường. Chẳng hạn trong đại số $$A=K\times K$$, đa thức $$X^2-X$$ có bốn điểm không $$(0,0),(0,1),(1,0),(1,1)$$ vì tích và phép thế được tính theo từng tọa độ.

### 3.2. Nội suy Lagrange {#lagrange-interpolation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nội suy Lagrange)</p>

Cho $$r\ge1$$, các nút (nodes) $$x_1,\ldots,x_r\in K$$ phân biệt và các giá trị $$b_1,\ldots,b_r\in K$$. Tồn tại duy nhất đa thức $$H$$ bậc nhỏ hơn $$r$$ thỏa $$H(x_i)=b_i$$ với mọi $$i$$. Đặt

$$
L_i(X)=\prod_{j\ne i}\frac{X-x_j}{x_i-x_j},
\qquad
H(X)=\sum_{i=1}^r b_i L_i(X),
\qquad
P(X)=\prod_{i=1}^r(X-x_i).
$$

Tất cả đa thức nhận các giá trị đã cho tại các nút có dạng $$H+PQ$$ với $$Q\in K[X]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tại $$x_i$$, mỗi phân thức trong tích $$L_i(x_i)$$ bằng $$1$$. Tại $$x_j$$ với $$j\ne i$$, tử số có thừa số bằng $$0$$. Vì vậy $$L_i(x_j)=\delta_{ij}$$, trong đó $$\delta_{ij}$$ bằng $$1$$ nếu $$i=j$$ và $$0$$ nếu $$i\ne j$$. Thế $$x_j$$ vào tổng cho $$H(x_j)=b_j$$. Mỗi $$L_i$$ có bậc $$r-1$$, kể cả $$r=1$$ khi tích rỗng bằng $$1$$.

Nếu $$F(x_i)=b_i$$ thì $$F-H$$ triệt tiêu tại mọi nút, nên $$P\mid F-H$$. Ngược lại, mọi bội của $$P$$ triệt tiêu tại các nút, nên $$H+PQ$$ nhận đúng các giá trị đã cho. Nếu $$F$$ cũng có bậc nhỏ hơn $$r$$ thì $$F-H$$ có bậc nhỏ hơn $$r$$, do đó bội này của $$P$$ phải bằng $$0$$.

</details>

**Ví dụ 2 (Dựng đa thức từ ba giá trị)**

Trên $$\mathbb Q$$, cần $$H(-1)=2$$, $$H(0)=1$$ và $$H(2)=5$$. Các mẫu số tương ứng được tính bằng tích các hiệu giữa nút đang xét và hai nút còn lại.

$$
\begin{aligned}
L_{-1}(X)&=\frac{X(X-2)}{3},\\
L_0(X)&=-\frac{(X+1)(X-2)}{2},\\
L_2(X)&=\frac{X(X+1)}{6}.
\end{aligned}
$$

Tổ hợp $$2L_{-1}+L_0+5L_2$$ rút gọn thành $$X^2+1$$. Vì vậy toàn bộ đa thức thỏa ba điều kiện là $$X^2+1+X(X+1)(X-2)Q(X)$$ với $$Q\in\mathbb Q[X]$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Hàm đa thức trên trường vô hạn và trường hữu hạn)</p>

Nếu $$K$$ vô hạn, ánh xạ $$F\mapsto\widehat F_K$$ là đơn ánh. Nếu $$K$$ có $$q$$ phần tử thì mọi hàm $$K\to K$$ có đúng một đa thức đại diện bậc nhỏ hơn $$q$$, và hai đa thức xác định cùng hàm khi và chỉ khi hiệu của chúng chia hết cho

$$
\prod_{x\in K}(X-x)=X^q-X.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trên trường vô hạn, hiệu của hai đa thức xác định cùng hàm có vô hạn nghiệm và do đó bằng $$0$$. Trên trường hữu hạn, nội suy tại toàn bộ $$q$$ phần tử cho đại diện duy nhất và điều kiện chia hết. Theo định lý Lagrange cho nhóm hữu hạn $$K^\times$$, mỗi $$x\ne0$$ thỏa $$x^{q-1}=1$$. Vì thế $$x^q=x$$ với mọi $$x\in K$$, kể cả $$0$$. Tích ở trên chia $$X^q-X$$ và cả hai monic cùng bậc $$q$$, nên chúng bằng nhau.

</details>

## 4. Bội của nghiệm và hệ thức Viète {#multiplicity-and-taylor}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bội của nghiệm)</p>

Cho $$F\in K[X]\setminus\{0\}$$ và $$x\in K$$. **Bội của $$x$$ trong $$F$$** (multiplicity) là

$$
m_x(F)=\max\{m\in\mathbb N:(X-x)^m\mid F\}.
$$

Tương đương, $$F=(X-x)^{m_x(F)}G$$ với $$G(x)\ne0$$. Nếu $$m_x(F)=0$$ thì $$x$$ không là nghiệm. Nếu $$m_x(F)=1$$ thì $$x$$ là **nghiệm đơn** (simple root). Nếu $$m_x(F)\ge2$$ thì $$x$$ là **nghiệm bội** (multiple root).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân tích đa thức thành nhân tử)</p>

Cho $$F\in K[X]$$ có bậc dương. Một **phân tích thành nhân tử** (factorization) của $$F$$ trên $$K$$ là một biểu diễn $$F=cQ_1\cdots Q_s$$, trong đó $$c\in K^\times$$, $$s\ge1$$ và mỗi $$Q_j\in K[X]$$ có bậc dương. Nếu mỗi $$Q_j$$ bất khả quy, ta có một **phân tích thành nhân tử bất khả quy** (factorization into irreducibles). Đưa các hệ số đầu vào $$c$$ và gộp các nhân tử monic trùng nhau cho dạng

$$
F=\operatorname{lc}(F)\prod_{j=1}^{r}P_j^{e_j},
\qquad e_j\ge1,
$$

với các $$P_j$$ là đa thức monic bất khả quy đôi một phân biệt trong $$K[X]$$. Đa thức $$F$$ **tách được thành nhân tử tuyến tính trên** $$K$$ (splits over $$K$$) nếu mọi $$P_j$$ có bậc $$1$$. Khi đó mỗi $$P_j=X-x_j$$ cho một nghiệm $$x_j$$ có bội $$e_j$$. Với đa thức hằng khác $$0$$, ta dùng tích rỗng.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tách phần tuyến tính)</p>

Mỗi $$F\in K[X]\setminus\{0\}$$ có biểu diễn duy nhất

$$
F=\prod_{\substack{x\in K\\F(x)=0}}(X-x)^{m_x(F)}\,G,
\qquad (\forall x\in K)\ G(x)\ne0.
$$

Đặc biệt, tổng bội của các nghiệm trong $$K$$ không vượt quá $$\deg F$$. Tổng đó bằng $$\deg F$$ đúng khi $$F$$ tách thành nhân tử tuyến tính trên $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi $$X-x$$ là một đa thức monic bất khả quy. Trong phân tích duy nhất của $$F$$, số mũ của $$X-x$$ đúng bằng $$m_x(F)$$. Lấy tất cả các nhân tử dạng này ra khỏi phân tích. Phần còn lại $$G$$ không còn nhân tử tuyến tính, nên không có nghiệm trong $$K$$ theo định lý nhân tử. Công thức bậc cho $$\deg F=\sum_x m_x(F)+\deg G$$, với tổng lấy trên các nghiệm.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hệ thức Viète)</p>

Với $$x_1,\ldots,x_n\in K$$, đặt $$e_0=1$$ và định nghĩa **đa thức đối xứng sơ cấp** (elementary symmetric polynomial) thứ $$j$$ theo các giá trị này bởi

$$
e_j=\sum_{1\le i_1<\cdots<i_j\le n}x_{i_1}\cdots x_{i_j},
\qquad 1\le j\le n .
$$

Nếu $$F=\sum_{k=0}^n c_kX^k=c_n\prod_{i=1}^n(X-x_i)$$ với $$c_n\ne0$$, thì

$$
c_{n-j}=(-1)^jc_n e_j,\qquad 0\le j\le n .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Muốn tạo hạng tử chứa $$X^{n-j}$$ từ tích các $$X-x_i$$, ta chọn $$X$$ từ đúng $$n-j$$ thừa số và chọn $$-x_i$$ từ $$j$$ thừa số còn lại. Mỗi tập $$j$$ chỉ số cho một hạng tử $$(-1)^ja_{i_1}\cdots x_{i_j}X^{n-j}$$, và mọi hạng tử bậc đó đều thu được bằng cách này. Cộng các hệ số và nhân với $$c_n$$ cho công thức.

</details>

**Ví dụ 3 (Đếm nghiệm lặp trong hệ thức Viète)**

Đa thức $$F=2(X-1)^2(X+3)$$ có danh sách nghiệm $$1,1,-3$$. Ta lần lượt tính $$e_1=1+1-3=-1$$, $$e_2=1\cdot1+1\cdot(-3)+1\cdot(-3)=-5$$ và $$e_3=-3$$. Các hệ số bên dưới hệ số đầu $$2$$ lần lượt là $$-2e_1=2$$, $$2e_2=-10$$ và $$-2e_3=6$$, nên $$F=2X^3+2X^2-10X+6$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Ứng dụng của chặn số nghiệm cho nhóm nhân)</p>

Mọi nhóm con hữu hạn $$G\subseteq K^\times$$ đều là **nhóm tuần hoàn** (cyclic group). Đặc biệt, với trường hữu hạn $$K$$, nhóm $$K^\times$$ là nhóm tuần hoàn.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$d$$ là BCNN của cấp các phần tử của $$G$$. Mọi phần tử đều thỏa $$x^d=1$$, nên chặn số nghiệm của $$X^d-1$$ cho $$\lvert G\rvert\le d$$. Với mỗi lũy thừa nguyên tố lớn nhất $$p^e$$ chia $$d$$, có một phần tử $$g_p$$ có cấp $$p^e s_p$$ với $$p\nmid s_p$$, theo định nghĩa BCNN. Lấy $$h_p=g_p^{s_p}$$ thì cấp của $$h_p$$ bằng $$p^e$$.

Vì nhóm giao hoán, phần tử $$h=\prod_p h_p$$ thỏa $$h^d=1$$. Nếu $$h^m=1$$, lấy lũy thừa $$d/p^e$$ thì mọi thừa số trừ $$h_p$$ triệt tiêu, nên $$h_p^{m(d/p^e)}=1$$. Do $$p^e$$ nguyên tố cùng nhau với $$d/p^e$$, ta có $$p^e\mid m$$. Điều này đúng cho mỗi lũy thừa nguyên tố trong $$d$$, nên $$h$$ có cấp $$d$$. Nhóm con do $$h$$ sinh có $$d$$ phần tử, vậy $$d=\lvert G\rvert$$ và $$h$$ sinh $$G$$. Nếu $$d=1$$, ngay từ đầu mọi phần tử đều bằng đơn vị.

</details>

{% comment %}
### 4.1. Đạo hàm hình thức {#formal-derivative}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đạo hàm hình thức và đạo hàm lặp)</p>

Cho $$F=\sum_{j=0}^n c_jX^j\in K[X]$$. **Đạo hàm hình thức** (formal derivative) của $$F$$ là $$F'=\sum_{j=1}^n j c_j X^{j-1}$$. Hệ số nguyên $$j$$ được hiểu là $$j\cdot 1_K$$. Đặt $$F^{(0)}=F$$ và $$F^{(k+1)}=(F^{(k)})'$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Quy tắc đạo hàm)</p>

Phép lấy đạo hàm hình thức là $$K$$-tuyến tính và thỏa quy tắc tích (product rule) và quy tắc dây chuyền (chain rule)

$$
(FG)'=F'G+FG',
\qquad
(F\circ G)'=(F'\circ G)G' .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tính tuyến tính suy ra từ cách nhân từng hệ số với số mũ. Với đơn thức $$X^i,X^j$$ có $$i,j\ge1$$, đạo hàm tích là $$(i+j)X^{i+j-1}$$, bằng tổng hai hạng tử nhận được khi lấy đạo hàm từng thừa số. Trường hợp một thừa số hằng đúng vì đạo hàm hằng bằng $$0$$. Khai triển $$F,G$$ theo đơn thức rồi dùng tính tuyến tính cho quy tắc tích tổng quát.

Dùng quy tắc tích và quy nạp cho $$(G^j)'=jG^{j-1}G'$$ khi $$j\ge1$$. Thật vậy, nếu công thức đúng ở $$j$$ thì $$(G^{j+1})'=(G^j)'G+G^jG'=(j+1)G^jG'$$. Lấy đạo hàm từng hạng tử trong $$F(G)=\sum_j c_jG^j$$ rồi đưa $$G'$$ ra ngoài tổng cho quy tắc dây chuyền.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức Taylor cho đa thức)</p>

Giả sử $$K$$ có **đặc số không** (characteristic zero), tức $$m\cdot1_K\ne0$$ với mọi số nguyên $$m\ge1$$. Với $$F\ne0$$ bậc $$n$$ và $$x\in K$$,

$$
F(X)=\sum_{k=0}^n \frac{F^{(k)}(x)}{k!}(X-x)^k .
$$

Đặc biệt, bội $$m_x(F)$$ là chỉ số nhỏ nhất $$k$$ sao cho $$F^{(k)}(x)\ne0$$. Đây là một đẳng thức trong $$K[X]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$F(x+T)=\sum_{j=0}^n b_jT^j$$ bằng cách khai triển theo biến mới $$T$$. Vì đạo hàm của $$x+T$$ theo $$T$$ bằng $$1$$, dùng quy tắc dây chuyền $$k$$ lần cho

$$
F^{(k)}(x+T)
=\sum_{j=k}^n b_j\, j(j-1)\cdots(j-k+1)\,T^{j-k}.
$$

Tại $$T=0$$, các hạng tử với $$j>k$$ triệt tiêu. Hạng tử $$j=k$$ cho $$F^{(k)}(x)=k!b_k$$, kể cả $$k=0$$ với $$0!=1$$. Do đặc số bằng $$0$$, $$k!$$ có nghịch đảo trong $$K$$. Thay $$T=X-x$$ và $$b_k=F^{(k)}(x)/k!$$ cho công thức. Số mũ nhỏ nhất có $$b_k\ne0$$ đúng bằng số lần tách được nhân tử $$X-x$$, nên bằng $$m_x(F)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Nghiệm bội và đạo hàm thứ nhất)</p>

Trên mọi trường, $$x$$ là nghiệm bội của $$F\ne0$$ khi và chỉ khi $$F(x)=F'(x)=0$$. Nếu $$K$$ có đặc số không và $$F=c\prod_x(X-x)^{m_x(F)}$$ tách trên $$K$$ thì

$$
\gcd(F,F')=\prod_{x:F(x)=0}(X-x)^{m_x(F)-1}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$F(x)=0$$, viết $$F=(X-x)^mG$$ với $$m\ge1$$ và $$G(x)\ne0$$. Quy tắc tích cho

$$
F'=(X-x)^{m-1}\bigl(mG+(X-x)G'\bigr).
$$

Khi $$m=1$$, giá trị của $$F'$$ tại $$x$$ là $$G(x)\ne0$$. Khi $$m\ge2$$, nhân tử phía trước triệt tiêu tại $$x$$, nên $$F'(x)=0$$. Trong đặc số không, biểu thức trong ngoặc có giá trị $$mG(x)\ne0$$, nên bội của $$x$$ trong $$F'$$ đúng bằng $$m-1$$. Lấy số mũ nhỏ hơn ở từng nhân tử tuyến tính cho công thức ƯCLN. Nếu $$F$$ là hằng khác $$0$$, ƯCLN monic bằng $$1$$, cũng là tích rỗng.

</details>

**Ví dụ 4 (Tìm bội nghiệm bằng đạo hàm)**

Cho $$F=X^4-2X^3+2X-1$$ trên $$\mathbb Q$$. Tại $$x=1$$, ta tính lần lượt

$$
\begin{aligned}
F(1)&=1-2+2-1=0,\\
F'(1)&=4-6+2=0,\\
F''(1)&=12-12=0,\\
F^{(3)}(1)&=24-12=12,\\
F^{(4)}(1)&=24.
\end{aligned}
$$

Số hạng khác $$0$$ đầu tiên có chỉ số $$3$$. Công thức Taylor cho $$F=2(X-1)^3+(X-1)^4=(X-1)^3(X+1)$$. Vậy $$1$$ có bội $$3$$ và $$-1$$ là nghiệm đơn.

**Nhận xét 3 (Điều gì xảy ra trong đặc số dương)**

Trên $$\mathbb F_p$$ với $$p$$ nguyên tố, đa thức $$F=X^p$$ có $$F'=0$$ vì $$p\cdot1_K=0$$, nhưng nghiệm $$0$$ có bội $$p$$. Khai triển $$F(x+T)$$ theo lũy thừa $$T$$ vẫn tồn tại. Việc dùng các đạo hàm lặp để khôi phục hệ số bằng cách chia cho $$k!$$ cần $$k!$$ khả nghịch.
{% endcomment %}

## 5. Trường đóng đại số và phân tích trên số thực {#real-factorization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Trường đóng đại số)</p>

Một trường $$K$$ là **đóng đại số** (algebraically closed) nếu mọi đa thức bậc dương trong $$K[X]$$ có ít nhất một nghiệm trong $$K$$. Tương đương, mọi đa thức khác $$0$$ tách được thành nhân tử tuyến tính trên $$K$$, hoặc mọi đa thức bất khả quy trong $$K[X]$$ có bậc $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu mọi đa thức bậc dương có nghiệm, định lý nhân tử cho phép lần lượt tách một nhân tử tuyến tính và giảm bậc đi $$1$$. Do đó mọi đa thức khác $$0$$ tách thành nhân tử tuyến tính. Khi đó đa thức bất khả quy chỉ có thể có bậc $$1$$. Theo chiều ngược lại, nếu mọi đa thức bất khả quy có bậc $$1$$, hãy phân tích một đa thức bậc dương thành các nhân tử bất khả quy. Ít nhất một nhân tử xuất hiện, và nghiệm của nhân tử bậc $$1$$ đó cũng là nghiệm của đa thức.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý cơ bản của đại số)</p>

Trường $$\mathbb C$$ đóng đại số. Do đó với $$F\in\mathbb C[X]$$ bậc $$n\ge1$$, tồn tại $$x_1,\ldots,x_n\in\mathbb C$$ sao cho $$F=\operatorname{lc}(F)\prod_{j=1}^n(X-x_j)$$, trong đó các nghiệm được kể theo bội.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì hạng tử bậc cao nhất chi phối khi $$\lvert z\rvert$$ lớn, $$\lvert F(z)\rvert\to+\infty$$ khi $$\lvert z\rvert\to+\infty$$. Cụ thể, nếu hệ số đầu là $$c_n\ne0$$ thì với $$\lvert z\rvert\ge1$$,

$$
\lvert F(z)\rvert\ge
\lvert c_n\rvert\lvert z\rvert^n-
\left(\sum_{j=0}^{n-1}\lvert c_j\rvert\right)\lvert z\rvert^{n-1}.
$$

Chọn một đĩa đóng tâm $$0$$ đủ lớn để bên ngoài đĩa có $$\lvert F(z)\rvert>\lvert F(0)\rvert$$. Hàm liên tục $$\lvert F\rvert$$ đạt giá trị nhỏ nhất trên đĩa tại một điểm $$z_0$$. Đó cũng là điểm cực tiểu toàn cục.

Giả sử $$F(z_0)\ne0$$. Khai triển đa thức theo $$w$$ quanh $$z_0$$ và chia cho $$F(z_0)$$ để được

$$
\frac{F(z_0+w)}{F(z_0)}
=1+b_m w^m+\sum_{j=m+1}^n b_jw^j,
\qquad b_m\ne0,\quad m\ge1 .
$$

Chọn số phức $$u$$ có $$\lvert u\rvert=1$$ và $$b_m u^m=-\lvert b_m\rvert$$. Chẳng hạn nếu $$b_m=\lvert b_m\rvert e^{i\theta}$$, lấy $$u=e^{i(\pi-\theta)/m}$$. Với $$w=tu$$, $$0<t\le1$$, tổng các hạng tử bậc cao hơn có trị tuyệt đối không quá $$Ct^{m+1}$$, trong đó $$C=\sum_{j=m+1}^n\lvert b_j\rvert$$. Chọn $$t$$ đủ nhỏ để $$\lvert b_m\rvert t^m<1$$ và $$Ct<\lvert b_m\rvert$$. Khi đó

$$
\left\lvert\frac{F(z_0+tu)}{F(z_0)}\right\rvert
\le 1-\lvert b_m\rvert t^m+Ct^{m+1}<1.
$$

Điều này trái với cách chọn $$z_0$$. Vậy $$F(z_0)=0$$ và phép tách nhân tử dẫn đến phân tích đã nêu.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nghiệm liên hợp và phân tích trong vành đa thức thực)</p>

Với $$F\in\mathbb R[X]\setminus\{0\}$$ và $$z\in\mathbb C$$, ta có $$m_z(F)=m_{\overline z}(F)$$ khi tính bội trong $$\mathbb C[X]$$. Do đó mọi đa thức thực khác $$0$$ phân tích thành một hằng số thực khác $$0$$ nhân với các lũy thừa của

$$
X-r\quad(r\in\mathbb R),
\qquad
X^2-2aX+a^2+b^2\quad(a,b\in\mathbb R,\ b>0).
$$

Đây cũng là toàn bộ các đa thức bất khả quy monic trong $$\mathbb R[X]$$. Các nhân tử bậc hai trên có biệt thức $$-4b^2<0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$F=(X-z)^mG$$ với $$G(z)\ne0$$, lấy liên hợp từng hệ số cho $$F=(X-\overline z)^m\overline G$$ và $$\overline G(\overline z)=\overline{G(z)}\ne0$$. Do đó hai nghiệm liên hợp có cùng bội. Khi phân tích $$F$$ trên $$\mathbb C$$, giữ nguyên các nhân tử ứng với nghiệm thực. Mỗi cặp $$z=a+ib$$ và $$\overline z=a-ib$$ với $$b>0$$ cho

$$
(X-z)(X-\overline z)=(X-a)^2+b^2=X^2-2aX+a^2+b^2.
$$

Đa thức bậc hai này dương tại mọi số thực, do đó không có nghiệm thực. Nếu nó phân tích được thành hai thừa số có bậc dương, mỗi thừa số phải có bậc $$1$$ và sẽ cho một nghiệm thực. Vậy nó bất khả quy. Các đa thức bậc nhất cũng bất khả quy, và phân tích vừa dựng cho thấy không còn dạng bất khả quy monic nào khác.

</details>

**Ví dụ 4 (Phân tích cùng một đa thức trên hai trường)**

Xét $$F=X^4+4$$. Trên $$\mathbb R$$, thêm bớt $$4X^2$$ cho

$$
\begin{aligned}
X^4+4
&=(X^2+2)^2-(2X)^2\\
&=(X^2-2X+2)(X^2+2X+2)\\
&=\bigl((X-1)^2+1\bigr)\bigl((X+1)^2+1\bigr).
\end{aligned}
$$

Hai nhân tử bậc hai đều bất khả quy trên $$\mathbb R$$. Trên $$\mathbb C$$, nhân tử thứ nhất có nghiệm $$1+i,1-i$$ và nhân tử thứ hai có nghiệm $$-1+i,-1-i$$. Thay mỗi nhân tử bậc hai bằng tích của hai nhân tử tuyến tính tương ứng cho phân tích trên $$\mathbb C$$.

## 6. Đồng dư, vành thương và mở rộng trường {#congruence-and-quotients}

### 6.1. Đồng dư giữa các đa thức {#polynomial-congruence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồng dư theo một đa thức)</p>

Cho $$P\in K[X]$$ khác $$0$$ và $$F,G\in K[X]$$. Quan hệ **đồng dư theo** $$P$$ (congruence modulo $$P$$) được xác định bởi

$$
F\equiv G\pmod P
\quad\Longleftrightarrow\quad P\mid(F-G)
\quad\Longleftrightarrow\quad
\exists Q\in K[X],\ F=G+PQ.
$$

</div>

Hai đa thức đồng dư theo $$P$$ khi và chỉ khi chúng có cùng dư khi chia cho $$P$$. Thật vậy, viết $$F=PQ_F+R_F$$ và $$G=PQ_G+R_G$$ với $$\deg R_F,\deg R_G<\deg P$$. Khi đó $$F-G=P(Q_F-Q_G)+(R_F-R_G)$$. Nếu $$P\mid(F-G)$$ thì $$P\mid(R_F-R_G)$$, và điều kiện về bậc buộc $$R_F-R_G=0$$. Ngược lại, nếu $$R_F=R_G$$ thì $$F-G=P(Q_F-Q_G)$$.

**Ví dụ 5 (Tính đồng dư bằng phép chia)**

Trong $$\mathbb Q[X]$$, lấy $$P=X^2-X-1$$. Phép chia cho

$$
X^3=(X+1)(X^2-X-1)+(2X+1).
$$

Vậy $$X^3\equiv 2X+1\pmod P$$. Nếu $$x$$ là một nghiệm của $$P$$, thay $$X=x$$ vào đẳng thức trên cho $$x^3=2x+1$$.

### 6.2. Vành thương và mở rộng trường {#quotient-rings-and-extensions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồng dư theo ideal và vành thương)</p>

Cho $$R$$ là vành giao hoán có đơn vị, $$I$$ là một ideal của $$R$$. Ta viết $$a\equiv b\pmod I$$ nếu $$a-b\in I$$. Đây là một quan hệ tương đương, có các lớp $$[a]=a+I$$. Trên tập các lớp, đặt

$$
[a]+[b]=[a+b],\qquad [a][b]=[ab].
$$

Vành thu được là **vành thương** (quotient ring) $$R/I$$. Với $$R=K[X]$$ và $$I=(P)$$, hai đa thức thuộc cùng lớp khi và chỉ khi chúng đồng dư theo $$P$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Các tính chất phản xạ, đối xứng và bắc cầu theo từ việc $$I$$ chứa $$0$$ và đóng dưới phép lấy đối, phép cộng. Nếu thay $$a,b$$ bằng $$a',b'$$ trong cùng các lớp thì hiệu của hai tổng thuộc $$I$$. Với hai tích,

$$
ab-a'b'=(a-a')b+a'(b-b')\in I .
$$

Vậy hai phép toán không phụ thuộc vào đại diện. Các tiên đề vành suy ra từ các tiên đề trong $$R$$, với không và đơn vị lần lượt là $$[0]$$ và $$[1]$$. Ánh xạ thương $$\pi:R\to R/I$$, $$a\mapsto[a]$$, là đồng cấu toàn ánh có hạt nhân $$I$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý đẳng cấu thứ nhất cho vành)</p>

Cho đồng cấu vành $$f:R\to S$$ giữa hai vành giao hoán có đơn vị. Khi đó ánh xạ $$[a]\mapsto f(a)$$ là một đẳng cấu

$$
R/\ker f\ \simeq\ \operatorname{im}f .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$f(a)=f(b)$$ đúng khi $$a-b\in\ker f$$, ánh xạ xác định tốt và đơn ánh. Nó toàn ánh lên $$\operatorname{im}f$$ theo định nghĩa của ảnh. Công thức phép toán trên các lớp cho thấy nó bảo toàn tổng, tích và đơn vị, nên là đẳng cấu.

</details>

**Nhận xét 3 (Đặc số và ảnh của các số nguyên)**

Với đồng cấu $$\mathbb Z\to R$$, $$n\mapsto n\cdot1_R$$, hạt nhân có dạng $$m\mathbb Z$$ với duy nhất $$m\ge0$$. Số $$m$$ là **đặc số** (characteristic) của $$R$$, và ảnh đẳng cấu với $$\mathbb Z/m\mathbb Z$$, trong đó trường hợp $$m=0$$ cho một bản sao của $$\mathbb Z$$. Nếu $$R$$ là trường và $$m>0$$, thì $$m$$ là số nguyên tố. Thật vậy, nếu $$m=uv$$ với $$1<u,v<m$$, hai phần tử khác $$0$$ là $$u\cdot1_R$$ và $$v\cdot1_R$$ lại có tích $$0$$, mâu thuẫn với tính chất của trường.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đại diện chuẩn và cơ sở của vành thương)</p>

Cho $$P\in K[X]$$ có bậc $$d\ge1$$. Mỗi lớp trong $$K[X]/(P)$$ có duy nhất một đại diện bậc nhỏ hơn $$d$$. Lấy $$\alpha=[X]$$, rồi đồng nhất mỗi $$c\in K$$ với $$[c]$$ trong vành thương. Khi đó

$$
1,\alpha,\ldots,\alpha^{d-1}
$$

là một cơ sở trên $$K$$ của vành thương, nên $$\dim_K K[X]/(P)=d$$. Ta có $$P(\alpha)=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép chia $$F=PQ+R$$ với $$\deg R<d$$ cho $$[F]=[R]$$. Nếu $$R,S$$ đều có bậc nhỏ hơn $$d$$ và biểu diễn cùng lớp, thì $$P\mid R-S$$. Vì một bội khác $$0$$ của $$P$$ có bậc ít nhất $$d$$, suy ra $$R=S$$. Điều này cũng cho biết mỗi hằng số khác $$0$$ vẫn có lớp khác $$0$$, nên $$K$$ nhúng vào vành thương.

Viết đại diện chuẩn dưới dạng $$\sum_{j=0}^{d-1}c_jX^j$$ cho biểu diễn tuyến tính theo $$1,\alpha,\ldots,\alpha^{d-1}$$. Nếu một tổ hợp như vậy bằng lớp không, đa thức đại diện phải bằng $$0$$ theo tính duy nhất, nên mọi hệ số của nó bằng $$0$$. Cuối cùng, tại $$\alpha=[X]$$, phép thế cho $$P(\alpha)=[P]=[0]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khi nào vành thương là một trường)</p>

Với $$P\in K[X]$$ có bậc dương, các điều kiện sau tương đương

1. $$P$$ bất khả quy trong $$K[X]$$.
2. $$K[X]/(P)$$ là một trường.
3. $$K[X]/(P)$$ là một vành nguyên.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$P$$ bất khả quy. Với lớp $$[F]\ne[0]$$, ta có $$P\nmid F$$. Vì $$P$$ bất khả quy, ƯCLN monic của $$P,F$$ bằng $$1$$. Chọn $$U,V$$ sao cho $$UF+VP=1$$. Lấy lớp trong thương cho $$[U][F]=[1]$$, nên mọi lớp khác lớp không đều khả nghịch. Điều kiện 2 suy ra điều kiện 3 vì trường là vành nguyên.

Nếu $$P=AB$$ với $$A,B$$ có bậc dương, cả hai đều có bậc nhỏ hơn $$P$$. Vì vậy $$[A],[B]$$ khác $$[0]$$, trong khi $$[A][B]=[P]=[0]$$. Một vành nguyên không thể có hai phần tử như vậy, nên điều kiện 3 suy ra điều kiện 1.

</details>

**Nhận xét 4 (Phiên bản cho vành nguyên chính)**

Nếu $$R$$ là vành nguyên chính và $$p$$ khác $$0$$, không khả nghịch, thì $$R/(p)$$ là vành nguyên đúng khi nó là trường, và đúng khi $$p$$ bất khả quy. Thật vậy, nếu $$p$$ bất khả quy và $$p\nmid a$$, ideal $$(p)+(a)$$ phải do một phần tử khả nghịch sinh, nên có $$up+va=1$$. Điều đó cho nghịch đảo của $$[a]$$. Nếu $$p=ab$$ với hai thừa số không khả nghịch, phép khử trong $$R$$ cho thấy $$p$$ không chia $$a$$ và cũng không chia $$b$$, vậy tích hai lớp khác $$0$$ của chúng bằng $$[0]$$.

**Ví dụ 6 (Tính trong trường dựng bằng một nghiệm mới)**

Lấy $$P=X^2-2\in\mathbb Q[X]$$. Đa thức này bất khả quy vì nếu có nghiệm hữu tỷ $$m/n$$ ở dạng tối giản thì $$m^2=2n^2$$, kéo theo $$m$$ chẵn rồi $$n$$ chẵn, mâu thuẫn. Trong $$L=\mathbb Q[X]/(X^2-2)$$, đặt $$\alpha=[X]$$. Ta có $$\alpha^2=2$$, và mọi phần tử của $$L$$ viết được duy nhất dưới dạng $$a+b\alpha$$ với $$a,b\in\mathbb Q$$.

$$
(1+\alpha)(\alpha-1)=\alpha^2-1=1,\qquad
(1+\alpha)^{-1}=\alpha-1 .
$$

Phép thế $$X\mapsto\sqrt2$$ xác định một đẳng cấu từ $$L$$ lên $$\mathbb Q[\sqrt2]$$ theo định lý đẳng cấu thứ nhất.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Đa thức tối tiểu và trường sinh bởi một phần tử)</p>

Cho $$x$$ đại số trên $$K$$ trong một trường mở rộng $$L$$. Khi đó $$\mu_{x,K}$$ bất khả quy và trường $$K(x)$$ sinh bởi $$K$$ và $$x$$ bằng $$K[x]=\{F(x):F\in K[X]\}$$. Hơn nữa,

$$
K(x)\simeq K[X]/(\mu_{x,K}),
\qquad
[K(x):K]=\deg\mu_{x,K}.
$$

Ký hiệu $$[K(x):K]$$ chỉ số chiều của $$K(x)$$ với tư cách không gian vector trên $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$\mu_{x,K}=UV$$ với hai thừa số có bậc dương, lấy giá trị tại $$x$$ cho $$U(x)V(x)=0$$. Vì $$L$$ là trường, một thừa số triệt tiêu tại $$x$$, trái với tính tối tiểu do thừa số đó có bậc nhỏ hơn. Vậy $$\mu_{x,K}$$ bất khả quy. Ánh xạ $$F\mapsto F(x)$$ có ảnh $$K[x]$$ và hạt nhân $$(\mu_{x,K})$$. Định lý đẳng cấu cho biết ảnh là một trường vì vành thương là trường. Mọi trường con chứa $$K$$ và $$x$$ phải chứa toàn bộ $$K[x]$$, nên $$K[x]=K(x)$$. Công thức số chiều theo từ cơ sở của vành thương.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tồn tại trường phân rã)</p>

Với mỗi đa thức $$F\in K[X]$$ bậc dương, tồn tại một trường mở rộng $$L$$ của $$K$$ trong đó $$F$$ tách thành nhân tử tuyến tính. Nếu $$L$$ được sinh bởi $$K$$ và các nghiệm của $$F$$, ta gọi $$L$$ là một **trường phân rã** (splitting field) của $$F$$ trên $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ta quy nạp theo bậc trên mọi trường hệ số. Đa thức bậc $$1$$ đã tách trên trường ban đầu. Với bậc lớn hơn, chọn một nhân tử bất khả quy $$P$$ của $$F$$. Trong trường $$K_1=K[X]/(P)$$, phần tử $$\alpha=[X]$$ thỏa $$P(\alpha)=0$$, nên $$F(\alpha)=0$$. Viết lại $$F$$ với biến hình thức $$T$$ trên $$K_1$$ và áp dụng định lý nhân tử để được $$F(T)=(T-\alpha)G(T)$$ với $$\deg G=\deg F-1$$.

Giả thiết quy nạp cho một mở rộng của $$K_1$$ trong đó $$G$$ tách. Trường đó cũng chứa $$\alpha$$, nên $$F$$ tách trong đó. Lấy trường con sinh bởi $$K$$ và toàn bộ các nghiệm của $$F$$ trong mở rộng vừa dựng. Phân tích vẫn có mọi hệ số trong trường con này, nên nó là một trường phân rã của $$F$$.

</details>

**Nhận xét 5 (Đồng dư ghi lại quan hệ của một nghiệm)**

Nếu $$F\equiv G\pmod P$$ và $$x$$ là một nghiệm của $$P$$ trong một trường mở rộng, thì $$F(x)=G(x)$$ vì $$F-G=PQ$$. Nếu $$P=\mu_{x,K}$$, chiều ngược lại cũng đúng vì mọi đa thức triệt tiêu tại $$x$$ đều chia hết cho $$\mu_{x,K}$$. Đây là lý do ta có thể thay $$F$$ bằng dư của nó khi chia cho $$P$$ để tính giá trị $$F(x)$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương VII, §§ VII.4–VII.7, tr. 278–314.
