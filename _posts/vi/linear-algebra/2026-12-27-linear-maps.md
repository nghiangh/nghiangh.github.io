---
title: "Ánh xạ tuyến tính"
slug: linear-maps
topics: [linear-algebra]
order: 30
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Trong một không gian vector, ta có thể cộng các vector và nhân chúng với vô hướng. Một ánh xạ tuyến tính bảo toàn cả hai phép toán. Chẳng hạn, nếu $$x=2u-3v$$ thì ảnh của $$x$$ được tính trực tiếp từ ảnh của $$u$$ và $$v$$ theo cùng các hệ số $$2$$ và $$-3$$. Khi $$u,v$$ thuộc một cơ sở, nguyên tắc ấy cho phép xác định ảnh của mọi vector từ ảnh của các vector cơ sở.

Bài này bắt đầu từ định nghĩa, rồi xét các phép hợp thành, đẳng cấu, ảnh và hạt nhân. Sau khi xây dựng không gian các ánh xạ tuyến tính, ta dùng cơ sở và số chiều để tính hạng, chứng minh công thức hạng–số chiều hạt nhân và xác định số chiều của không gian các ánh xạ tuyến tính. Trong bài, các không gian vector đều xét trên cùng một trường giao hoán $$K$$.

## 2. Định nghĩa và tính chất cơ bản {#definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ tuyến tính)</p>

Cho $$E,F$$ là hai không gian vector trên $$K$$. Một ánh xạ $$T\colon E\to F$$ gọi là **ánh xạ tuyến tính** (linear map), hay **đồng cấu không gian vector** (vector space homomorphism), nếu thỏa hai điều kiện.

1. **Bảo toàn phép tịnh tiến** (additivity). Với mọi $$x,y\in E$$, $$T(x+y)=T(x)+T(y)$$.
2. **Bảo toàn phép co/phép đồng dạng** (scalar homogeneity). Với mọi $$\lambda\in K$$ và $$x\in E$$, $$T(\lambda x)=\lambda T(x)$$.

Vế trái của mỗi đẳng thức dùng các phép toán trong $$E$$, còn vế phải dùng các phép toán trong $$F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Bảo toàn tổ hợp tuyến tính)</p>

Ánh xạ $$T\colon E\to F$$ tuyến tính khi và chỉ khi với mọi $$x,y\in E$$ và $$a,b\in K$$,

$$
T(ax+by)=aT(x)+bT(y).
$$

Khi đó $$T(0_E)=0_F$$, $$T(-x)=-T(x)$$ với mọi $$x\in E$$, và với mọi tổ hợp hữu hạn,

$$
T\left(\sum_{i=1}^m a_i x_i\right)=\sum_{i=1}^m a_i T(x_i).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$x,y\in E$$ và $$a,b\in K$$ bất kỳ. Áp dụng tính cộng cho hai vector $$ax,by$$, rồi áp dụng tính thuần nhất cho từng số hạng.

$$
\begin{aligned}
T(ax+by)&=T(ax)+T(by)\\
        &=aT(x)+bT(y).
\end{aligned}
$$

Giả sử công thức đúng với mọi $$a,b,x,y$$. Chọn $$a=b=1_K$$ để kiểm tra tính cộng, rồi chọn $$b=0_K$$ để kiểm tra tính thuần nhất.

$$
\begin{aligned}
T(x+y)&=1_K T(x)+1_K T(y)=T(x)+T(y),\\
T(ax)&=T(ax+0_K y)=aT(x)+0_K T(y)=aT(x).
\end{aligned}
$$

Cố định $$x\in E$$. Ta có $$0_E=0_K x$$ và $$-x=(-1_K)x$$, nên tính thuần nhất cho

$$
\begin{aligned}
T(0_E)&=T(0_K x)=0_K T(x)=0_F,\\
T(-x)&=T((-1_K)x)=(-1_K)T(x)=-T(x).
\end{aligned}
$$

Ta quy ước tổng rỗng bằng vector không. Với $$m=0$$, công thức đúng vì $$T(0_E)=0_F$$. Giả sử công thức đúng với $$m$$ số hạng. Với $$m+1$$ số hạng, tính cộng, giả thiết quy nạp và tính thuần nhất cho

$$
\begin{aligned}
T\left(\sum_{i=1}^{m+1}a_i x_i\right)
&=T\left(\sum_{i=1}^{m}a_i x_i\right)+T(a_{m+1}x_{m+1})\\
&=\sum_{i=1}^{m}a_iT(x_i)+a_{m+1}T(x_{m+1})\\
&=\sum_{i=1}^{m+1}a_iT(x_i).
\end{aligned}
$$

Theo quy nạp, công thức đúng với mọi $$m\ge 0$$.

</details>

**Ví dụ 1 (Phép chiếu tọa độ và phép vị tự)**

Cho tập chỉ số $$I$$ và $$i\in I$$. Trên không gian tích $$K^I$$, phép chiếu tọa độ $$\pi_i((x_j)_{j\in I})=x_i$$ tuyến tính vì phép cộng và nhân vô hướng của các họ được thực hiện theo từng tọa độ.

Với $$\lambda\in K$$, **phép vị tự** (homothety) $$h_\lambda\colon E\to E$$ được cho bởi $$h_\lambda(x)=\lambda x$$. Với $$a,b\in K$$ và $$x,y\in E$$,

$$
h_\lambda(ax+by)=\lambda(ax+by)=a(\lambda x)+b(\lambda y).
$$

Đẳng thức dùng tính giao hoán của phép nhân trong $$K$$. Đặc biệt, $$h_{0_K}$$ là ánh xạ không và $$h_{1_K}$$ là ánh xạ đồng nhất.

## 3. Hợp thành, hạn chế và đẳng cấu {#composition-and-isomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đẳng cấu, tự đồng cấu và tự đẳng cấu)</p>

Một **đẳng cấu** (isomorphism) giữa $$E$$ và $$F$$ là một song ánh $$T\colon E\to F$$ sao cho $$T$$ và $$T^{-1}$$ đều tuyến tính. Nếu tồn tại một đẳng cấu như vậy, ta viết $$E\cong F$$.

Một ánh xạ tuyến tính $$E\to E$$ gọi là **tự đồng cấu** (endomorphism) của $$E$$. Một đẳng cấu $$E\to E$$ gọi là **tự đẳng cấu** (automorphism) của $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hợp thành, hạn chế và ánh xạ ngược)</p>

1. Nếu $$T\colon E\to F$$ và $$S\colon F\to G$$ tuyến tính thì $$S\circ T\colon E\to G$$ tuyến tính.
2. Nếu $$U$$ là không gian con của $$E$$ thì phép nhúng $$\iota_U\colon U\to E$$, $$\iota_U(x)=x$$, tuyến tính. Hạn chế $$T\vert_U=T\circ\iota_U\colon U\to F$$ cũng tuyến tính.
3. Nếu $$T\colon E\to F$$ là song ánh tuyến tính thì $$T^{-1}$$ tuyến tính. Hợp thành của hai đẳng cấu cũng là một đẳng cấu.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$x,y\in E$$ và $$a,b\in K$$. Áp dụng tính tuyến tính của $$T$$ trong $$F$$, sau đó áp dụng tính tuyến tính của $$S$$ trong $$G$$.

$$
\begin{aligned}
(S\circ T)(ax+by)
&=S(T(ax+by))\\
&=S(aT(x)+bT(y))\\
&=aS(T(x))+bS(T(y))\\
&=a(S\circ T)(x)+b(S\circ T)(y).
\end{aligned}
$$

Theo tiêu chuẩn hai số hạng, $$S\circ T$$ tuyến tính.

Với $$x,y\in U$$ và $$a,b\in K$$, vector $$ax+by$$ thuộc $$U$$. Hai phép toán trên $$U$$ lấy từ $$E$$, nên

$$
\iota_U(ax+by)=ax+by=a\iota_U(x)+b\iota_U(y).
$$

Vậy $$\iota_U$$ tuyến tính. Với mọi $$x\in U$$, $$(T\circ\iota_U)(x)=T(x)$$. Do đó $$T\vert_U=T\circ\iota_U$$ là hợp thành của hai ánh xạ tuyến tính.

Vì $$T$$ song ánh, với mọi $$u,v\in F$$ có duy nhất $$x=T^{-1}(u)$$ và $$y=T^{-1}(v)$$ trong $$E$$. Với $$a,b\in K$$, ta có

$$
\begin{aligned}
T(ax+by)&=aT(x)+bT(y)=au+bv,\\
T^{-1}(au+bv)&=T^{-1}(T(ax+by))
=ax+by=aT^{-1}(u)+bT^{-1}(v).
\end{aligned}
$$

Do đó $$T^{-1}$$ tuyến tính.

Nếu $$T\colon E\to F$$ và $$S\colon F\to G$$ là hai đẳng cấu thì $$S\circ T$$ là hợp thành của hai song ánh tuyến tính. Ánh xạ ngược $$T^{-1}\circ S^{-1}$$ cũng tuyến tính. Vậy $$S\circ T$$ là một đẳng cấu.

</details>

Trên một tập các không gian vector trên cùng trường $$K$$, quan hệ đẳng cấu là quan hệ tương đương. Ánh xạ đồng nhất $$\operatorname{id}_E$$ cho $$E\cong E$$, nên quan hệ phản xạ. Nếu $$T$$ cho $$E\cong F$$ thì $$T^{-1}$$ cho $$F\cong E$$, nên quan hệ đối xứng. Nếu $$T$$ cho $$E\cong F$$ và $$S$$ cho $$F\cong G$$ thì $$S\circ T$$ cho $$E\cong G$$, nên quan hệ bắc cầu.

## 4. Ảnh, nghịch ảnh và hạt nhân {#image-and-kernel}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ảnh và nghịch ảnh của không gian con)</p>

Cho $$T\colon E\to F$$ tuyến tính. Nếu $$U$$ là không gian con của $$E$$ và $$W$$ là không gian con của $$F$$, thì

$$
T(U)=\{T(x):x\in U\}\subseteq F,\qquad
T^{-1}(W)=\{x\in E:T(x)\in W\}\subseteq E
$$

lần lượt là không gian con của $$F$$ và $$E$$. Ký hiệu $$T^{-1}(W)$$ chỉ **nghịch ảnh** (preimage) của tập $$W$$, xác định được với mọi $$T$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$0_E\in U$$ và $$T(0_E)=0_F$$, ta có $$0_F\in T(U)$$. Lấy $$u,v\in T(U)$$ và $$a,b\in K$$ bất kỳ. Theo định nghĩa của ảnh, chọn $$x,y\in U$$ sao cho $$T(x)=u$$ và $$T(y)=v$$. Do $$U$$ là không gian con, $$ax+by\in U$$. Tính tuyến tính cho

$$
au+bv=aT(x)+bT(y)=T(ax+by)\in T(U).
$$

Vậy $$T(U)$$ chứa vector không và đóng đối với mọi tổ hợp tuyến tính hai số hạng. Theo tiêu chuẩn không gian con, $$T(U)\subseteq F$$ là một không gian con.

Ta có $$T(0_E)=0_F\in W$$, nên $$0_E\in T^{-1}(W)$$. Lấy $$x,y\in T^{-1}(W)$$ và $$a,b\in K$$ bất kỳ. Từ định nghĩa nghịch ảnh, $$T(x),T(y)\in W$$. Do $$W$$ là không gian con,

$$
T(ax+by)=aT(x)+bT(y)\in W.
$$

Suy ra $$ax+by\in T^{-1}(W)$$. Bởi tiêu chuẩn không gian con, $$T^{-1}(W)\subseteq E$$ là một không gian con.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ảnh và hạt nhân của ánh xạ tuyến tính)</p>

Với $$T\colon E\to F$$ tuyến tính, **ảnh** (image) và **hạt nhân** (kernel) của $$T$$ lần lượt là

$$
\operatorname{im}T=T(E)=\{y\in F:\exists x\in E,\ T(x)=y\},
\qquad
\ker T=T^{-1}(\{0_F\})=\{x\in E:T(x)=0_F\}.
$$

Vì thế $$\operatorname{im}T$$ là không gian con của $$F$$, còn $$\ker T$$ là không gian con của $$E$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tiêu chuẩn đơn ánh, toàn ánh và tập nghiệm)</p>

Ánh xạ tuyến tính $$T\colon E\to F$$ đơn ánh khi và chỉ khi $$\ker T=\{0_E\}$$, và toàn ánh khi và chỉ khi $$\operatorname{im}T=F$$.

Nếu $$y\in\operatorname{im}T$$ và $$x_0\in E$$ thỏa $$T(x_0)=y$$ thì tập nghiệm của $$T(x)=y$$ là

$$
T^{-1}(\{y\})=x_0+\ker T=\{x_0+v:v\in\ker T\}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$T$$ đơn ánh. Nếu $$x\in\ker T$$ thì $$T(x)=0_F=T(0_E)$$, nên $$x=0_E$$. Vì $$0_E\in\ker T$$, suy ra $$\ker T=\{0_E\}$$.

Ngược lại, giả sử $$\ker T=\{0_E\}$$. Lấy $$x,x'\in E$$ sao cho $$T(x)=T(x')$$. Khi đó

$$
T(x-x')=T(x)-T(x')=0_F \quad\Longrightarrow\quad x-x'\in\ker T.
$$

Giả thiết về hạt nhân buộc $$x-x'=0_E$$, tức $$x=x'$$. Vậy $$T$$ đơn ánh.

Ảnh luôn là một tập con của $$F$$. Điều kiện để mọi phần tử của $$F$$ thuộc ảnh là

$$
\operatorname{im}T=F
\quad\Longleftrightarrow\quad
(\forall y\in F)(\exists x\in E)\ T(x)=y.
$$

Lấy $$y\in\operatorname{im}T$$ và chọn $$x_0$$ thỏa $$T(x_0)=y$$. Với mỗi $$x\in E$$, ta có chuỗi tương đương

$$
\begin{aligned}
x\in T^{-1}(\{y\})
&\Longleftrightarrow T(x)=T(x_0)\\
&\Longleftrightarrow T(x)-T(x_0)=0_F\\
&\Longleftrightarrow T(x-x_0)=0_F\\
&\Longleftrightarrow x-x_0\in\ker T\\
&\Longleftrightarrow x\in x_0+\ker T.
\end{aligned}
$$

Nếu $$y\notin\operatorname{im}T$$, theo định nghĩa ảnh, phương trình vô nghiệm.

</details>

**Ví dụ 2 (Ảnh và hạt nhân của phép chiếu và phép lấy tổng)**

Với phép chiếu $$\pi_i$$ ở Ví dụ 1, một giá trị $$a\in K$$ là ảnh của họ có tọa độ $$i$$ bằng $$a$$ và các tọa độ còn lại bằng không. Vì vậy $$\operatorname{im}\pi_i=K$$, còn $$\ker\pi_i=\{x\in K^I:x_i=0_K\}$$.

Cho $$I\ne\varnothing$$. Ký hiệu $$K^{(I)}$$ là không gian các họ trong $$K$$ có giá hữu hạn. Phép lấy tổng $$s\colon K^{(I)}\to K$$, $$s(x)=\sum_{i\in I}x_i$$, tuyến tính vì có thể tính tổng cho hai họ trên hợp hữu hạn của hai giá. Ánh xạ $$s$$ toàn ánh vì mỗi $$a\in K$$ là tổng của một họ chỉ có một tọa độ bằng $$a$$ và các tọa độ khác bằng không. Hạt nhân của $$s$$ gồm các họ có tổng tọa độ bằng $$0_K$$.

## 5. Không gian các ánh xạ tuyến tính {#hom-and-endomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Không gian vector các ánh xạ tuyến tính)</p>

Gọi $$\operatorname{Hom}_K(E,F)$$ là tập các ánh xạ tuyến tính từ $$E$$ vào $$F$$. Hai phép toán theo từng điểm

$$
(T+S)(x)=T(x)+S(x),\qquad
(\lambda T)(x)=\lambda T(x)
$$

trang bị cho $$\operatorname{Hom}_K(E,F)$$ cấu trúc không gian vector trên $$K$$. Vector không là ánh xạ gửi mọi $$x\in E$$ tới $$0_F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$T,S\in\operatorname{Hom}_K(E,F)$$, $$x,y\in E$$ và $$a,b,\lambda\in K$$. Đối với phép cộng, ta có

$$
\begin{aligned}
(T+S)(ax+by)
&=T(ax+by)+S(ax+by)\\
&=aT(x)+bT(y)+aS(x)+bS(y)\\
&=a\bigl(T(x)+S(x)\bigr)+b\bigl(T(y)+S(y)\bigr)\\
&=a(T+S)(x)+b(T+S)(y).
\end{aligned}
$$

Đối với phép nhân vô hướng,

$$
\begin{aligned}
(\lambda T)(ax+by)
&=\lambda T(ax+by)\\
&=\lambda\bigl(aT(x)+bT(y)\bigr)\\
&=(\lambda a)T(x)+(\lambda b)T(y)\\
&=a\bigl(\lambda T(x)\bigr)+b\bigl(\lambda T(y)\bigr)\\
&=a(\lambda T)(x)+b(\lambda T)(y).
\end{aligned}
$$

Dòng áp chót dùng tính giao hoán $$\lambda a=a\lambda$$ và $$\lambda b=b\lambda$$ trong $$K$$. Vậy $$T+S$$ và $$\lambda T$$ đều tuyến tính.

Gọi $$O\colon E\to F$$ là ánh xạ không. Với mọi $$a,b,x,y$$, $$O(ax+by)=0_F=aO(x)+bO(y)$$, nên $$O\in\operatorname{Hom}_K(E,F)$$. Đặt $$-T=(-1_K)T$$, cũng tuyến tính do tính đóng đối với phép nhân vô hướng. Với mọi $$R,S,T\in\operatorname{Hom}_K(E,F)$$ và $$x\in E$$, các luật cộng trong $$F$$ cho

$$
\begin{aligned}
((T+S)+R)(x)&=(T(x)+S(x))+R(x)
=T(x)+(S(x)+R(x))=(T+(S+R))(x),\\
(T+S)(x)&=T(x)+S(x)=S(x)+T(x)=(S+T)(x),\\
(T+O)(x)&=T(x)+0_F=T(x),\\
(T+(-T))(x)&=T(x)-T(x)=0_F=O(x).
\end{aligned}
$$

Vì mỗi đẳng thức đúng tại mọi $$x$$, ta có tính kết hợp, giao hoán, phần tử trung hòa $$O$$ và phần tử đối $$-T$$ cho phép cộng các ánh xạ.

Với $$\lambda,\mu\in K$$, áp dụng các tiên đề trong $$F$$ tại mỗi $$x\in E$$.

$$
\begin{aligned}
(\lambda(T+S))(x)&=\lambda\bigl(T(x)+S(x)\bigr)
=\lambda T(x)+\lambda S(x)=(\lambda T+\lambda S)(x),\\
((\lambda+\mu)T)(x)&=(\lambda+\mu)T(x)
=\lambda T(x)+\mu T(x)=(\lambda T+\mu T)(x),\\
((\lambda\mu)T)(x)&=(\lambda\mu)T(x)
=\lambda(\mu T(x))=(\lambda(\mu T))(x),\\
(1_K T)(x)&=1_K T(x)=T(x).
\end{aligned}
$$

Các đẳng thức theo từng điểm cho đủ bốn tiên đề nhân vô hướng. Do đó $$\operatorname{Hom}_K(E,F)$$ là một không gian vector trên $$K$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Vành tự đồng cấu)</p>

Đặt $$\operatorname{End}_K(E)=\operatorname{Hom}_K(E,E)$$. Với phép cộng theo từng điểm và phép nhân $$ST=S\circ T$$, tập $$\operatorname{End}_K(E)$$ là một **vành tự đồng cấu** (endomorphism ring), có đơn vị $$\operatorname{id}_E$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Định lý trên áp dụng với $$F=E$$ cho $$\operatorname{End}_K(E)$$ là một không gian vector. Do đó phép cộng theo từng điểm lập thành một nhóm giao hoán.

Hợp thành của hai tự đồng cấu vẫn là tự đồng cấu theo mệnh đề về hợp thành. Viết $$ST=S\circ T$$. Với $$R,S,T\in\operatorname{End}_K(E)$$ và $$x\in E$$,

$$
((RS)T)(x)=R(S(T(x)))=(R(ST))(x),\qquad
(\operatorname{id}_E T)(x)=T(x)=(T\operatorname{id}_E)(x).
$$

Suy ra $$(RS)T=R(ST)$$ và $$\operatorname{id}_E$$ là đơn vị hai phía.

Tính cộng của $$R$$ và định nghĩa phép cộng theo từng điểm cho

$$
\begin{aligned}
(R(S+T))(x)
&=R((S+T)(x))=R(S(x)+T(x))\\
&=R(S(x))+R(T(x))=(RS+RT)(x),\\
((S+T)R)(x)
&=(S+T)(R(x))=S(R(x))+T(R(x))\\
&=(SR+TR)(x).
\end{aligned}
$$

Các đẳng thức đúng với mọi $$x\in E$$, nên $$R(S+T)=RS+RT$$ và $$(S+T)R=SR+TR$$. Như vậy các tiên đề vành đều được thỏa mãn.

Nếu $$E=\{0_E\}$$, tự đồng cấu duy nhất gửi $$0_E$$ đến $$0_E$$. Do đó ánh xạ đồng nhất trùng với ánh xạ không, và vành tự đồng cấu là vành không.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm tuyến tính tổng quát)</p>

Cho $$E\ne\{0_E\}$$. **Nhóm tuyến tính tổng quát** (general linear group) của $$E$$, ký hiệu $$\operatorname{GL}_K(E)$$, là nhóm các phần tử khả nghịch của vành $$\operatorname{End}_K(E)$$. Cụ thể,

$$
\operatorname{GL}_K(E)
=\{T\in\operatorname{End}_K(E):\exists S\in\operatorname{End}_K(E),\
S\circ T=T\circ S=\operatorname{id}_E\}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$T\in\operatorname{GL}_K(E)$$. Theo định nghĩa, có một tự đồng cấu $$S$$ thỏa $$ST=TS=\operatorname{id}_E$$. Nếu $$T(x)=T(y)$$ thì

$$
x=(S\circ T)(x)=(S\circ T)(y)=y.
$$

Vậy $$T$$ đơn ánh. Với mỗi $$z\in E$$, chọn $$x=S(z)$$. Khi đó $$T(x)=(T\circ S)(z)=z$$, nên $$T$$ toàn ánh. Vì $$T$$ là song ánh tuyến tính, nó là một tự đẳng cấu.

Nếu $$T$$ là một tự đẳng cấu thì $$T^{-1}$$ tuyến tính và $$TT^{-1}=T^{-1}T=\operatorname{id}_E$$. Lấy $$S=T^{-1}$$ trong định nghĩa cho $$T\in\operatorname{GL}_K(E)$$.

Hai tự đẳng cấu $$S,T$$ có hợp thành là tự đẳng cấu, với $$(ST)^{-1}=T^{-1}S^{-1}$$. Phép hợp thành kết hợp, $$\operatorname{id}_E$$ là đơn vị và nghịch đảo của mỗi tự đẳng cấu vẫn là một tự đẳng cấu. Vì vậy tập này lập thành một nhóm đối với phép hợp thành.

</details>

**Ví dụ 3 (Phép vị tự trong vành tự đồng cấu và nhóm tuyến tính)**

Với $$E\ne\{0_E\}$$, ánh xạ $$\lambda\mapsto h_\lambda$$ từ $$K$$ tới $$\operatorname{End}_K(E)$$ bảo toàn phép cộng, phép nhân và đơn vị vì

$$
h_{\lambda+\mu}=h_\lambda+h_\mu,\qquad
h_{\lambda\mu}=h_\lambda\circ h_\mu,\qquad
h_{1_K}=\operatorname{id}_E.
$$

Nó đơn ánh vì nếu $$h_\lambda=h_\mu$$ thì chọn $$x\ne 0_E$$ để được $$(\lambda-\mu)x=0_E$$, suy ra $$\lambda=\mu$$. Với $$\lambda\ne 0_K$$, $$h_{\lambda^{-1}}$$ là nghịch đảo của $$h_\lambda$$. Do đó các phép vị tự có hệ số khác không lập thành một nhóm con của $$\operatorname{GL}_K(E)$$, đẳng cấu với nhóm nhân $$K^\times$$. Khi $$E=K$$, mọi tự đồng cấu $$T$$ có dạng $$T(x)=xT(1_K)$$, nên $$\operatorname{End}_K(K)\cong K$$ và $$\operatorname{GL}_K(K)\cong K^\times$$.

## 6. Xác định ánh xạ tuyến tính trên một cơ sở {#maps-on-bases}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xác định ánh xạ tuyến tính trên một cơ sở)</p>

Cho $$E$$ có cơ sở $$\mathcal B=(e_1,\ldots,e_n)$$ và $$F$$ là không gian vector trên cùng trường $$K$$. Với các vector tùy ý $$f_1,\ldots,f_n\in F$$, tồn tại duy nhất ánh xạ tuyến tính $$T\colon E\to F$$ sao cho $$T(e_i)=f_i$$ với mọi $$i$$. Công thức là

$$
T\left(\sum_{i=1}^n x_i e_i\right)=\sum_{i=1}^n x_i f_i.
$$

Ánh xạ $$T$$ đơn ánh đúng khi họ $$(f_i)$$ độc lập, toàn ánh đúng khi họ $$(f_i)$$ sinh $$F$$, và là đẳng cấu đúng khi họ $$(f_i)$$ là cơ sở của $$F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với mỗi $$x\in E$$, cơ sở $$\mathcal B$$ cho một bộ tọa độ $$(x_1,\ldots,x_n)\in K^n$$ duy nhất. Đặt

$$
T(x)=\sum_{i=1}^n x_i f_i,\qquad x=\sum_{i=1}^n x_i e_i.
$$

Các tọa độ là duy nhất, nên vế phải xác định duy nhất một vector trong $$F$$. Nếu $$x=e_j$$, tọa độ thứ $$j$$ bằng $$1_K$$ và các tọa độ khác bằng $$0_K$$, nên $$T(e_j)=f_j$$.

Lấy $$x=\sum_i x_i e_i$$, $$y=\sum_i y_i e_i$$ và $$a,b\in K$$. Theo các phép toán trong $$E$$, tọa độ thứ $$i$$ của $$ax+by$$ là $$ax_i+by_i$$. Thay vào định nghĩa rồi phân phối trong $$F$$.

$$
\begin{aligned}
T(ax+by)
&=T\left(\sum_{i=1}^n (ax_i+by_i)e_i\right)\\
&=\sum_{i=1}^n(ax_i+by_i)f_i\\
&=a\sum_{i=1}^n x_i f_i+b\sum_{i=1}^n y_i f_i\\
&=aT(x)+bT(y).
\end{aligned}
$$

Vậy $$T$$ tuyến tính.

Giả sử $$S\colon E\to F$$ cũng tuyến tính và $$S(e_i)=f_i$$ với mọi $$i$$. Với mọi $$x=\sum_i x_i e_i$$, tính bảo toàn tổ hợp tuyến tính cho

$$
S(x)=S\left(\sum_{i=1}^n x_i e_i\right)
=\sum_{i=1}^n x_iS(e_i)=\sum_{i=1}^n x_i f_i=T(x).
$$

Vì hai ánh xạ bằng nhau tại mọi $$x\in E$$, ta có $$S=T$$.

Ta có $$T(x)=0_F$$ đúng khi $$\sum_i x_i f_i=0_F$$, còn $$x=0_E$$ đúng khi mọi $$x_i=0_K$$. Vì mọi bộ $$n$$ hệ số đều xác định một vector $$x=\sum_i x_i e_i$$, điều kiện $$\ker T=\{0_E\}$$ tương đương với việc mọi quan hệ bằng không giữa các $$f_i$$ đều có tất cả hệ số bằng không. Đó là tính độc lập tuyến tính của họ $$(f_i)$$.

Mỗi $$T(x)$$ là một tổ hợp của các $$f_i$$. Ngược lại, một tổ hợp bất kỳ $$\sum_i c_i f_i$$ là ảnh của $$\sum_i c_i e_i$$. Do đó $$\operatorname{im}T=\operatorname{span}_K\{f_1,\ldots,f_n\}$$ và $$T$$ toàn ánh đúng khi họ $$(f_i)$$ sinh $$F$$. Ánh xạ $$T$$ là đẳng cấu đúng khi nó vừa đơn ánh vừa toàn ánh, tức họ $$(f_i)$$ là một cơ sở của $$F$$. Với $$n=0$$, các tổng là tổng rỗng và các tiêu chuẩn áp dụng cho họ rỗng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Hai không gian hữu hạn chiều cùng số chiều)</p>

Hai không gian vector hữu hạn chiều trên cùng trường $$K$$ đẳng cấu khi và chỉ khi chúng có cùng số chiều. Đặc biệt, mỗi không gian $$n$$ chiều trên $$K$$ đẳng cấu với $$K^n$$ sau khi chọn cơ sở.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử có đẳng cấu $$T\colon E\to F$$. Chọn cơ sở $$(e_1,\ldots,e_n)$$ của $$E$$. Theo định lý xác định ánh xạ trên cơ sở, tính đơn ánh của $$T$$ cho họ $$(T(e_i))_{i=1}^n$$ độc lập, còn tính toàn ánh cho họ ấy sinh $$F$$. Vậy đây là một cơ sở của $$F$$ có $$n$$ phần tử. Do đó $$\dim_K F=n=\dim_K E$$.

Giả sử $$\dim_K E=\dim_K F=n$$. Chọn cơ sở $$(e_1,\ldots,e_n)$$ của $$E$$ và $$(f_1,\ldots,f_n)$$ của $$F$$. Có duy nhất ánh xạ tuyến tính $$T\colon E\to F$$ thỏa $$T(e_i)=f_i$$ với mọi $$i$$. Vì họ $$(f_i)$$ là cơ sở của $$F$$, tiêu chuẩn trong định lý trên cho $$T$$ là đẳng cấu.

Khi lấy $$F=K^n$$ và $$(f_i)$$ là cơ sở chính tắc của $$K^n$$, ánh xạ vừa dựng gửi $$x=\sum_{i=1}^n x_i e_i$$ tới $$(x_1,\ldots,x_n)$$. Điều này cho đẳng cấu $$E\cong K^n$$ ứng với cơ sở đã chọn. Với $$n=0$$, hai không gian chỉ có vector không và ánh xạ duy nhất giữa chúng là đẳng cấu.

</details>

## 7. Hạng và số chiều hạt nhân {#linear-maps-and-rank}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức hạng và số chiều hạt nhân)</p>

Cho $$T\colon E\to F$$ tuyến tính với $$E$$ hữu hạn chiều. **Hạng** (rank) của $$T$$ là $$\operatorname{rank}T=\dim_K(\operatorname{im}T)$$. Hạt nhân và ảnh đều hữu hạn chiều, và

$$
\dim_K E=\dim_K(\ker T)+\operatorname{rank}T.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$n=\dim_K E$$. Vì $$\ker T$$ là không gian con của $$E$$, nó hữu hạn chiều. Chọn cơ sở $$(u_1,\ldots,u_r)$$ của $$\ker T$$. Theo định lý bổ sung cơ sở, có thể thêm các vector $$w_1,\ldots,w_s$$ để được một cơ sở $$(u_1,\ldots,u_r,w_1,\ldots,w_s)$$ của $$E$$. Khi đó $$r+s=n$$.

Cho $$y\in\operatorname{im}T$$. Chọn $$x\in E$$ với $$T(x)=y$$, rồi viết $$x=\sum_i a_i u_i+\sum_j b_j w_j$$ theo cơ sở vừa dựng. Mỗi $$T(u_i)=0_F$$ vì $$u_i\in\ker T$$. Do đó

$$
\begin{aligned}
y=T(x)
&=T\left(\sum_{i=1}^r a_i u_i+\sum_{j=1}^s b_j w_j\right)\\
&=\sum_{i=1}^r a_i T(u_i)+\sum_{j=1}^s b_j T(w_j)\\
&=\sum_{j=1}^s b_j T(w_j).
\end{aligned}
$$

Mọi $$T(w_j)$$ đều thuộc ảnh và mọi vector của ảnh đều có biểu diễn trên, nên họ này sinh ảnh.

Giả sử các hệ số $$b_1,\ldots,b_s\in K$$ thỏa $$\sum_j b_jT(w_j)=0_F$$. Tính tuyến tính cho

$$
T\left(\sum_{j=1}^s b_jw_j\right)=\sum_{j=1}^s b_jT(w_j)=0_F.
$$

Do đó $$\sum_j b_jw_j\in\ker T$$. Tồn tại $$c_1,\ldots,c_r\in K$$ sao cho $$\sum_j b_jw_j=\sum_i c_i u_i$$ vì $$(u_i)$$ sinh hạt nhân. Chuyển vế được

$$
\sum_{i=1}^r(-c_i)u_i+\sum_{j=1}^s b_jw_j=0_E.
$$

Họ $$(u_1,\ldots,u_r,w_1,\ldots,w_s)$$ độc lập, nên mọi hệ số trong quan hệ này đều bằng không, đặc biệt $$b_j=0_K$$ với mọi $$j$$. Vậy $$(T(w_j))_{j=1}^s$$ là một cơ sở của ảnh.

Các cơ sở trên cho

$$
\dim_K(\ker T)=r,\qquad \operatorname{rank}T=s,\qquad \dim_K E=r+s.
$$

Thế vào $$n=r+s$$ thu được công thức hạng. Nếu một trong hai họ cơ sở rỗng, các tổng tương ứng bằng vector không và các bước trên vẫn áp dụng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Đơn ánh và toàn ánh khi hai miền cùng số chiều)</p>

Nếu $$\dim_K E=\dim_K F=n<\infty$$ thì với một ánh xạ tuyến tính $$T\colon E\to F$$,

$$
\ker T=\{0_E\}\quad\Longleftrightarrow\quad
\operatorname{rank}T=n
\quad\Longleftrightarrow\quad\operatorname{im}T=F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$\dim_K E=n$$, công thức hạng cho

$$
\operatorname{rank}T=n-\dim_K(\ker T).
$$

Do đó $$\operatorname{rank}T=n$$ đúng khi $$\dim_K(\ker T)=0$$. Một không gian vector có số chiều $$0$$ đúng khi cơ sở của nó là họ rỗng, tức nó chỉ chứa vector không. Vì vậy $$\dim_K(\ker T)=0$$ tương đương với $$\ker T=\{0_E\}$$.

Ta có $$\operatorname{rank}T=\dim_K(\operatorname{im}T)$$ và $$\operatorname{im}T$$ là không gian con của $$F$$. Nếu $$\operatorname{rank}T=n=\dim_K F$$ thì định lý về số chiều của không gian con cho $$\operatorname{im}T=F$$. Ngược lại, nếu $$\operatorname{im}T=F$$ thì $$\operatorname{rank}T=\dim_K F=n$$.

Điều kiện $$\ker T=\{0_E\}$$ tương đương với đơn ánh, còn $$\operatorname{im}T=F$$ tương đương với toàn ánh. Do đó trong trường hợp hai không gian có cùng số chiều hữu hạn, hai tính chất này tương đương và mỗi tính chất đều suy ra $$T$$ là đẳng cấu.

</details>

**Ví dụ 4 (Tính hạng và một cơ sở của hạt nhân)**

Xét $$T\colon\mathbb R^3\to\mathbb R^2$$ với $$T(a,b,c)=(a+b,b+c)$$. Điều kiện $$T(a,b,c)=0$$ cho $$a=-b$$, $$c=-b$$. Đặt $$b=t$$, ta được

$$
\ker T=\{t(-1,1,-1):t\in\mathbb R\}.
$$

Hạt nhân có số chiều $$1$$, nên hạng là $$3-1=2$$. Có thể kiểm tra trực tiếp bằng hai ảnh $$T(1,0,0)=(1,0)$$ và $$T(0,0,1)=(0,1)$$. Hai vector này là cơ sở của đích, nên $$T$$ toàn ánh.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Công thức số chiều của tổng hai không gian con)</p>

Nếu $$U,V$$ là hai không gian con hữu hạn chiều của một không gian $$E$$, thì $$U+V$$ hữu hạn chiều và

$$
\dim_K(U+V)=\dim_K U+\dim_K V-\dim_K(U\cap V).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$s\colon U\times V\to E$$, $$s(u,v)=u+v$$. Với $$u_1,u_2\in U$$, $$v_1,v_2\in V$$ và $$a,b\in K$$, các phép toán theo từng tọa độ trong $$U\times V$$ cho

$$
\begin{aligned}
s\bigl(a(u_1,v_1)+b(u_2,v_2)\bigr)
&=(au_1+bu_2)+(av_1+bv_2)\\
&=a(u_1+v_1)+b(u_2+v_2)\\
&=a\,s(u_1,v_1)+b\,s(u_2,v_2).
\end{aligned}
$$

Vậy $$s$$ tuyến tính. Theo định nghĩa, $$\operatorname{im}s=\{u+v:u\in U,\ v\in V\}=U+V$$.

Điều kiện $$s(u,v)=0_E$$ tương đương với $$v=-u$$. Nếu $$u\in U$$ và $$-u=v\in V$$ thì $$u\in U\cap V$$. Ngược lại, mỗi $$x\in U\cap V$$ cho $$(x,-x)\in U\times V$$ có tổng bằng không. Suy ra

$$
\ker s=\{(x,-x):x\in U\cap V\}.
$$

Ánh xạ $$x\mapsto(x,-x)$$ từ $$U\cap V$$ vào $$\ker s$$ tuyến tính theo từng tọa độ. Nó đơn ánh vì tọa độ thứ nhất là $$x$$ và toàn ánh theo công thức của hạt nhân. Vậy đây là một đẳng cấu, nên $$\dim_K(\ker s)=\dim_K(U\cap V)$$.

Không gian $$U\times V$$ hữu hạn chiều, với số chiều bằng tổng hai số chiều. Theo định lý hạng, ảnh $$U+V$$ hữu hạn chiều và

$$
\begin{aligned}
\dim_K U+\dim_K V
&=\dim_K(U\times V)\\
&=\dim_K(\ker s)+\dim_K(\operatorname{im}s)\\
&=\dim_K(U\cap V)+\dim_K(U+V).
\end{aligned}
$$

Chuyển $$\dim_K(U\cap V)$$ sang vế trái cho công thức cần chứng minh.

</details>

**Ví dụ 5 (Tổng của hai mặt phẳng có một đường thẳng chung)**

Trong $$\mathbb R^3$$, đặt $$U=\{(a,b,0):a,b\in\mathbb R\}$$ và $$V=\{(a,0,c):a,c\in\mathbb R\}$$. Mỗi không gian có số chiều $$2$$. Giao $$U\cap V=\{(a,0,0):a\in\mathbb R\}$$ có số chiều $$1$$. Vậy $$\dim_{\mathbb R}(U+V)=2+2-1=3$$ và $$U+V=\mathbb R^3$$.

## 8. Số chiều của không gian ánh xạ tuyến tính {#hom-dimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số chiều của không gian ánh xạ tuyến tính)</p>

Gọi $$\operatorname{Hom}_K(E,F)$$ là tập các ánh xạ tuyến tính $$E\to F$$, với phép cộng và phép nhân vô hướng tính theo từng điểm. Nếu $$\dim_K E=n$$ và $$\dim_K F=m$$ thì

$$
\dim_K\operatorname{Hom}_K(E,F)=mn.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$E=\{0_E\}$$, ánh xạ tuyến tính chỉ có thể gửi $$0_E$$ đến $$0_F$$. Nếu $$F=\{0_F\}$$, mọi vector của $$E$$ đều phải được gửi đến $$0_F$$. Trong cả hai trường hợp, $$\operatorname{Hom}_K(E,F)$$ chỉ gồm ánh xạ không, nên có số chiều $$0=mn$$.

Giả sử $$m,n>0$$. Chọn các cơ sở $$(e_1,\ldots,e_n)$$ của $$E$$ và $$(f_1,\ldots,f_m)$$ của $$F$$. Với mỗi cặp $$(i,j)$$, $$1\le i\le m$$ và $$1\le j\le n$$, định lý xác định ánh xạ tuyến tính trên một cơ sở cho duy nhất một $$T_{ij}$$ thỏa

$$
T_{ij}(e_k)=
\begin{cases}
f_i,& k=j,\\
0_F,& k\ne j.
\end{cases}
$$

Cho $$T\in\operatorname{Hom}_K(E,F)$$. Với mỗi $$j$$, viết $$T(e_j)=\sum_{i=1}^m a_{ij}f_i$$ theo cơ sở của $$F$$. Đặt $$S=\sum_{j=1}^n\sum_{i=1}^m a_{ij}T_{ij}$$. Khi tính $$S(e_k)$$, chỉ các số hạng với $$j=k$$ có thể khác không, nên

$$
\begin{aligned}
S(e_k)
&=\sum_{j=1}^n\sum_{i=1}^m a_{ij}T_{ij}(e_k)\\
&=\sum_{i=1}^m a_{ik} f_i\\
&=T(e_k).
\end{aligned}
$$

Vì $$S$$ và $$T$$ tuyến tính và trùng nhau trên mọi vector cơ sở của $$E$$, ta có $$S=T$$. Vậy họ $$(T_{ij})$$ sinh toàn bộ không gian.

Giả sử $$\sum_{j=1}^n\sum_{i=1}^m b_{ij}T_{ij}$$ là ánh xạ không. Tính giá trị tại $$e_k$$ với mỗi $$k$$ cho

$$
0_F=\sum_{j=1}^n\sum_{i=1}^m b_{ij}T_{ij}(e_k)
=\sum_{i=1}^m b_{ik}f_i.
$$

Vì $$(f_1,\ldots,f_m)$$ độc lập, $$b_{ik}=0_K$$ với mọi $$i$$. Điều này đúng với mọi $$k$$, nên mọi hệ số $$b_{ij}$$ đều bằng không. Vậy $$(T_{ij})$$ là một cơ sở, có đúng $$mn$$ phần tử vì có $$m$$ cách chọn $$i$$ và $$n$$ cách chọn $$j$$.

</details>

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
