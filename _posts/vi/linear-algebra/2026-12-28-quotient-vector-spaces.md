---
title: "Không gian thương"
slug: quotient-vector-spaces
topics: [linear-algebra]
order: 60
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Khi ta chỉ quan sát hiệu $$x-y$$ của hai tọa độ trong $$K^2$$, các điểm $$(x,y)$$ và $$(x+t,y+t)$$ cho cùng một kết quả. Có thể gom tất cả những vector sai khác nhau bởi một bội của $$(1,1)$$ thành một lớp. Mỗi lớp giữ lại đúng thông tin mà hiệu hai tọa độ đo được. Đây là ý tưởng của **không gian thương**. Ta sẽ dựng các lớp và hai phép toán trên chúng, rồi xem khi nào một ánh xạ tuyến tính có thể được xác định chỉ từ lớp của vector đầu vào. Từ đó, ta chứng minh công thức lấy thương của tích và tổng trực tiếp, và liên hệ không gian thương với các dạng tuyến tính triệt tiêu trên một không gian con. Các không gian vector đều xét trên cùng trường $$K$$. Đây là bài viết chuyên sâu, sinh viên có thể bỏ qua bài viết này và đọc lại sau khi cần thiết.

## 2. Không gian vector thương {#quotient-spaces}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lớp tương đương theo một không gian con)</p>

Cho $$F$$ là một không gian con của $$E$$. Trên $$E$$, đặt $$x\sim_F y$$ khi và chỉ khi $$x-y\in F$$. Đây là quan hệ tương đương, vì $$0_E\in F$$, $$y-x=-(x-y)$$, và $$x-z=(x-y)+(y-z)$$.

**Lớp của** $$x$$ **theo** $$F$$ (coset) là $$[x]_F=x+F=\{x+f:f\in F\}$$. Ta có tiêu chuẩn

$$
[x]_F=[y]_F\quad\Longleftrightarrow\quad x-y\in F.
$$

Thật vậy, nếu $$x-y\in F$$ thì mỗi $$x+f$$ bằng $$y+(x-y+f)$$, với $$x-y+f\in F$$. Đổi vai trò $$x,y$$ cho bao hàm còn lại. Ngược lại, nếu hai lớp bằng nhau thì $$x\in y+F$$, nên $$x-y\in F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập thương)</p>

Cho $$F$$ là một không gian con của $$E$$. **Tập thương** (quotient set) của $$E$$ theo quan hệ $$\sim_F$$ là

$$
E/F=\{[x]_F:x\in E\}=\{x+F:x\in E\}.
$$

Mỗi phần tử của $$E/F$$ là một lớp tương đương, tức một tập con của $$E$$. Chẳng hạn, lớp chứa vector không là $$[0_E]_F=F$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Cấu trúc không gian vector thương)</p>

Trên tập $$E/F$$, đặt

$$
[x]_F+[y]_F=[x+y]_F,\qquad
\lambda[x]_F=[\lambda x]_F\quad(\lambda\in K).
$$

Hai phép toán xác định một không gian vector trên $$K$$, gọi là **không gian vector thương** (quotient vector space) của $$E$$ theo $$F$$. Vector không là $$[0_E]_F=F$$. **Phép chiếu chính tắc** (canonical projection)

$$
\pi_F\colon E\to E/F,\qquad x\longmapsto [x]_F
$$

tuyến tính, toàn ánh và có hạt nhân $$F$$. Các phép toán trên là duy nhất để $$\pi_F$$ tuyến tính.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử đổi đại diện từ $$x,y$$ sang $$x',y'$$ sao cho $$x-x'\in F$$ và $$y-y'\in F$$. Tính đóng của $$F$$ cho

$$
(x+y)-(x'+y')=(x-x')+(y-y')\in F,\qquad
\lambda x-\lambda x'=\lambda(x-x')\in F.
$$

Vì vậy lớp của tổng và lớp của tích vô hướng được xác định duy nhất bởi các lớp đầu vào. Các tiên đề trên lớp suy ra bằng cách áp dụng tiên đề tương ứng cho đại diện trong $$E$$. Chẳng hạn, với $$a,b\in K$$,

$$
(a+b)[x]_F=[(a+b)x]_F=[ax+bx]_F=a[x]_F+b[x]_F.
$$

Lớp $$[0_E]_F$$ là phần tử trung hòa vì $$[x+0_E]_F=[x]_F$$, còn $$[-x]_F$$ là vector đối của $$[x]_F$$. Do các phép toán được định nghĩa qua đại diện, $$\pi_F(x+y)=\pi_F(x)+\pi_F(y)$$ và $$\pi_F(\lambda x)=\lambda\pi_F(x)$$. Mỗi lớp có đại diện, nên $$\pi_F$$ toàn ánh. Cuối cùng, $$\pi_F(x)=F$$ đúng khi $$x-0_E\in F$$, tức $$\ker\pi_F=F$$. Mọi phép toán làm cho $$\pi_F$$ tuyến tính đều phải thỏa hai công thức đã nêu, vì mỗi lớp có dạng $$\pi_F(x)$$.

</details>

## 3. Tính chất phổ dụng và phân tích ánh xạ tuyến tính {#universal-property}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất phổ dụng của không gian thương)</p>

Cho $$T\colon E\to G$$ tuyến tính và $$F\subseteq E$$ là một không gian con. Tồn tại ánh xạ tuyến tính $$\overline T\colon E/F\to G$$ thỏa $$\overline T\circ\pi_F=T$$ khi và chỉ khi $$F\subseteq\ker T$$. Khi tồn tại, ánh xạ này là duy nhất và

$$
\overline T([x]_F)=T(x).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$T=\overline T\circ\pi_F$$ và $$f\in F$$ thì $$T(f)=\overline T([0_E]_F)=0_G$$. Vì vậy $$F\subseteq\ker T$$ là điều kiện cần.

Giả sử $$F\subseteq\ker T$$. Nếu $$[x]_F=[x']_F$$ thì $$x-x'\in F$$, nên $$T(x)-T(x')=T(x-x')=0_G$$. Vậy công thức $$\overline T([x]_F)=T(x)$$ xác định tốt. Với $$a,b\in K$$,

$$
\overline T(a[x]_F+b[y]_F)=T(ax+by)
=a\overline T([x]_F)+b\overline T([y]_F).
$$

Do đó $$\overline T$$ tuyến tính và $$\overline T(\pi_F(x))=T(x)$$ với mọi $$x$$. Mọi ánh xạ thỏa đẳng thức hợp thành đều phải lấy giá trị $$T(x)$$ trên lớp $$[x]_F$$. Vì $$\pi_F$$ toàn ánh, điều này chứng minh tính duy nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tích qua hạt nhân)</p>

Với mọi ánh xạ tuyến tính $$T\colon E\to G$$, có duy nhất một đẳng cấu

$$
\widetilde T\colon E/\ker T\longrightarrow\operatorname{im}T,\qquad
[x]_{\ker T}\longmapsto T(x)
$$

sao cho $$T=\iota\circ\widetilde T\circ\pi_{\ker T}$$, trong đó $$\iota\colon\operatorname{im}T\to G$$ là phép nhúng. Phân tích này gọi là **phân tích chính tắc** của $$T$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Xem $$T$$ như ánh xạ toàn ánh $$E\to\operatorname{im}T$$. Áp dụng tính chất phổ dụng với $$F=\ker T$$ cho ánh xạ tuyến tính duy nhất $$\widetilde T$$ có công thức trên. Mọi $$y\in\operatorname{im}T$$ bằng $$T(x)$$ với một $$x\in E$$, nên $$\widetilde T$$ toàn ánh. Nếu $$\widetilde T([x]_{\ker T})=0_G$$ thì $$T(x)=0_G$$, tức $$x\in\ker T$$ và $$[x]_{\ker T}=[0_E]_{\ker T}$$. Vậy hạt nhân của $$\widetilde T$$ bằng không. Đẳng thức $$T=\iota\circ\widetilde T\circ\pi_{\ker T}$$ kiểm tra được tại mọi $$x\in E$$.

</details>

**Hệ quả (Ánh xạ giữa hai không gian thương)**

Nếu $$T\colon E\to G$$ tuyến tính, $$F\subseteq E$$, $$H\subseteq G$$ là các không gian con và $$T(F)\subseteq H$$, thì tồn tại duy nhất ánh xạ tuyến tính

$$
\overline T\colon E/F\to G/H,\qquad [x]_F\longmapsto[T(x)]_H
$$

thỏa $$\overline T\circ\pi_F=\pi_H\circ T$$. Thật vậy, $$T(F)\subseteq H$$ tương đương với $$F\subseteq\ker(\pi_H\circ T)$$. Áp dụng tính chất phổ dụng cho $$\pi_H\circ T$$.

**Ví dụ 1 (Giữ lại hiệu của hai tọa độ)**

Lấy $$T\colon K^2\to K$$, $$T(x,y)=x-y$$. Ta có $$T(t,0_K)=t$$, nên $$T$$ toàn ánh. Điều kiện $$T(x,y)=0_K$$ tương đương $$x=y$$, vì vậy $$\ker T=K(1_K,1_K)$$. Phân tích chính tắc cho

$$
K^2/K(1_K,1_K)\cong K,\qquad [(x,y)]_{K(1_K,1_K)}\longmapsto x-y.
$$

Hai vector cùng lớp đúng khi chúng có cùng hiệu tọa độ. Mỗi lớp có duy nhất một đại diện trên trục thứ nhất, cụ thể $$(x-y,0_K)$$, vì $$(x,y)-(x-y,0_K)=(y,y)$$.

## 4. Tương ứng các không gian con và các đẳng cấu thương {#quotient-isomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tương ứng các không gian con)</p>

Cho $$F\subseteq E$$ là một không gian con. Phép $$V\mapsto\pi_F(V)$$ cho song ánh giữa các không gian con $$V$$ của $$E$$ chứa $$F$$ và các không gian con $$W$$ của $$E/F$$. Phép ngược là $$W\mapsto\pi_F^{-1}(W)$$, và cả hai phép đều bảo toàn bao hàm. Khi $$F\subseteq V$$, ta nhận biết $$\pi_F(V)$$ với $$V/F$$ theo phép nhúng tự nhiên.

Tổng quát hơn, với mọi không gian con $$V\subseteq E$$, ta có

$$
\pi_F^{-1}\bigl(\pi_F(V)\bigr)=V+F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$\pi_F$$ tuyến tính, ảnh và nghịch ảnh của các không gian con lần lượt là các không gian con. Với $$W\subseteq E/F$$, nghịch ảnh $$\pi_F^{-1}(W)$$ chứa $$F$$ vì $$0_{E/F}\in W$$ và $$\ker\pi_F=F$$. Tính toàn ánh của $$\pi_F$$ cho $$\pi_F(\pi_F^{-1}(W))=W$$.

Với $$V\subseteq E$$, một vector $$x$$ thuộc $$\pi_F^{-1}(\pi_F(V))$$ đúng khi tồn tại $$v\in V$$ sao cho $$[x]_F=[v]_F$$, tức $$x-v\in F$$. Điều này tương đương với $$x\in V+F$$. Nếu $$F\subseteq V$$ thì $$V+F=V$$, nên hai phép đã nêu nghịch đảo nhau. Tính bảo toàn bao hàm suy ra trực tiếp từ định nghĩa của ảnh và nghịch ảnh.

Khi $$F\subseteq V$$, lớp $$v+F$$ tính trong $$V$$ cũng là lớp $$v+F$$ tính trong $$E$$. Phép gửi lớp ở $$V/F$$ tới cùng lớp ở $$E/F$$ tuyến tính, đơn ánh và có ảnh $$\pi_F(V)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thương của một không gian thương)</p>

Cho $$G\subseteq F\subseteq E$$ là các không gian con. Khi xem $$F/G$$ là không gian con của $$E/G$$, ta có đẳng cấu chính tắc

$$
\Theta\colon (E/G)/(F/G)\longrightarrow E/F,\qquad
[[x]_G]_{F/G}\longmapsto[x]_F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$G\subseteq F$$, phép chiếu $$\pi_F$$ triệt tiêu trên $$G$$. Do đó nó cảm sinh một ánh xạ tuyến tính $$L\colon E/G\to E/F$$ với $$L([x]_G)=[x]_F$$. Mọi lớp $$[x]_F$$ đều là ảnh của $$[x]_G$$, nên $$L$$ toàn ánh.

Lớp $$[x]_G$$ thuộc $$\ker L$$ khi và chỉ khi $$x\in F$$. Các lớp này lập thành $$F/G$$ theo định lý tương ứng các không gian con. Phân tích chính tắc của $$L$$ cho đẳng cấu từ $$(E/G)/(F/G)$$ lên $$E/F$$, với đúng công thức của $$\Theta$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thương của tổng và thương theo giao)</p>

Cho $$F,G$$ là hai không gian con của $$E$$. Ta có đẳng cấu chính tắc

$$
\Psi\colon F/(F\cap G)\longrightarrow(F+G)/G,\qquad
[f]_{F\cap G}\longmapsto[f]_G.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Xét ánh xạ tuyến tính $$L\colon F\to(F+G)/G$$ thu được bằng cách hạn chế phép chiếu lên $$F$$. Với $$f\in F$$, ta có $$L(f)=[f]_G$$, nên $$L(f)=0$$ đúng khi $$f\in F\cap G$$. Vì vậy $$\ker L=F\cap G$$.

Một lớp bất kỳ trong $$(F+G)/G$$ có dạng $$[f+g]_G$$ với $$f\in F$$ và $$g\in G$$. Do $$[f+g]_G=[f]_G=L(f)$$, ánh xạ $$L$$ toàn ánh. Áp dụng phân tích chính tắc cho $$L$$ thu được $$\Psi$$.

</details>

## 5. Không gian con bù và đối chiều {#complements-and-codimension}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Không gian con bù và đại diện của lớp thương)</p>

Nếu $$E=F\oplus G$$ thì hạn chế $$\pi_F\vert_G\colon G\to E/F$$ là một đẳng cấu. Ngược lại, nếu $$E/F$$ có cơ sở hữu hạn $$(q_1,\ldots,q_p)$$, chọn $$v_i\in E$$ sao cho $$\pi_F(v_i)=q_i$$. Khi đó họ $$(v_i)$$ là một cơ sở của không gian con $$G=\operatorname{span}_K\{v_1,\ldots,v_p\}$$, và $$E=F\oplus G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$E=F\oplus G$$ thì một vector $$g\in G$$ thuộc hạt nhân của $$\pi_F\vert_G$$ đúng khi $$g\in G\cap F=\{0_E\}$$. Với mọi $$x=f+g$$, ta có $$[x]_F=[g]_F$$. Vậy $$\pi_F\vert_G$$ vừa đơn ánh vừa toàn ánh.

Giờ cho các $$v_i$$ là những đại diện của cơ sở thương. Nếu $$\sum_i a_i v_i=0_E$$ thì áp dụng $$\pi_F$$ cho $$\sum_i a_i q_i=0$$, nên mọi $$a_i=0_K$$. Do đó $$(v_i)$$ là một cơ sở của $$G$$. Với $$x\in E$$, viết $$\pi_F(x)=\sum_i a_i q_i$$. Khi đó

$$
\pi_F\left(x-\sum_{i=1}^p a_i v_i\right)=0,
\qquad
x-\sum_{i=1}^p a_i v_i\in F.
$$

Vậy $$E=F+G$$. Nếu $$g=\sum_i b_i v_i\in F\cap G$$ thì $$\pi_F(g)=\sum_i b_i q_i=0$$, nên mọi $$b_i=0_K$$ và $$g=0_E$$. Suy ra $$E=F\oplus G$$. Với $$p=0$$, cơ sở thương là họ rỗng, $$F=E$$ và $$G=\{0_E\}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đối chiều)</p>

**Đối chiều** (codimension) của $$F$$ trong $$E$$ là số chiều của không gian thương, ký hiệu $$\operatorname{codim}_E F=\dim_K(E/F)$$. Khi $$E/F$$ vô hạn chiều, ta nói $$F$$ có đối chiều vô hạn. Nếu $$E$$ hữu hạn chiều thì

$$
\operatorname{codim}_E F=\dim_K(E)-\dim_K(F).
$$

Thật vậy, bổ sung một cơ sở của $$F$$ thành cơ sở của $$E$$. Các vector thêm vào sinh một không gian con bù $$G$$ có số chiều $$\dim_K(E)-\dim_K(F)$$. Vì $$G\cong E/F$$ nên công thức được suy ra.

</div>

**Hệ quả (Siêu phẳng qua không gian thương)**

Với $$E\ne\{0_E\}$$, một không gian con $$F$$ là siêu phẳng khi và chỉ khi $$\dim_K(E/F)=1$$. Theo định lý tương ứng, nếu $$F$$ là siêu phẳng thì $$E/F\ne\{0\}$$ và các không gian con của $$E/F$$ chỉ gồm không gian không và toàn bộ $$E/F$$. Chọn một vector khác không trong thương. Không gian con một chiều do nó sinh ra phải bằng toàn bộ thương. Ngược lại, nếu $$E/F$$ một chiều thì hai không gian con duy nhất của nó tương ứng với $$F$$ và $$E$$. Vì vậy $$F$$ là không gian con thực sự tối đại.

## 6. Thương của tích và tổng trực tiếp {#products-and-direct-sums}

Cho $$I$$ là một tập chỉ số khác rỗng và với mỗi $$i\in I$$, cho $$F_i\subseteq E_i$$ là một không gian con. Tích $$\prod_{i\in I} E_i$$ chứa mọi họ $$x=(x_i)_{i\in I}$$ với $$x_i\in E_i$$. Tổng trực tiếp ngoài $$\bigoplus_{i\in I}E_i$$ gồm những họ có **giá hữu hạn**, tức tập $$\operatorname{supp}(x)=\{i\in I:x_i\ne0_{E_i}\}$$ hữu hạn. Cả hai đều dùng các phép toán theo từng tọa độ. Khi $$I$$ hữu hạn, mọi họ đều có giá hữu hạn, nên hai cấu trúc trùng nhau dưới cách biểu diễn này.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy thương theo từng thành phần của tích và tổng trực tiếp)</p>

Các phép chiếu chính tắc $$E_i\to E_i/F_i$$ cảm sinh hai đẳng cấu chính tắc.

$$
\frac{\displaystyle\prod_{i\in I}E_i}{\displaystyle\prod_{i\in I}F_i}
\ \cong\
\prod_{i\in I}(E_i/F_i),
\qquad
\frac{\displaystyle\bigoplus_{i\in I}E_i}{\displaystyle\bigoplus_{i\in I}F_i}
\ \cong\
\bigoplus_{i\in I}(E_i/F_i).
$$

Trong mỗi công thức, lớp của họ $$(x_i)_{i\in I}$$ được gửi tới họ các lớp $$([x_i]_{F_i})_{i\in I}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trên tích, xét ánh xạ

$$
Q\colon\prod_{i\in I}E_i\longrightarrow\prod_{i\in I}(E_i/F_i),
\qquad Q((x_i)_{i\in I})=([x_i]_{F_i})_{i\in I}.
$$

Mỗi tọa độ của $$Q$$ được tính bằng một phép chiếu tuyến tính, nên $$Q$$ tuyến tính. Một họ $$(x_i)$$ thuộc $$\ker Q$$ đúng khi $$[x_i]_{F_i}=0_{E_i/F_i}$$ với mọi $$i$$, tức $$x_i\in F_i$$ với mọi $$i$$. Do đó $$\ker Q=\prod_i F_i$$.

Để chứng minh toàn ánh, cho một họ lớp $$(q_i)_{i\in I}$$. Chọn một đại diện $$x_i\in E_i$$ của mỗi $$q_i$$. Họ $$(x_i)$$ thuộc tích và có ảnh $$(q_i)$$. Với tập chỉ số vô hạn bất kỳ, việc chọn đồng thời các đại diện dùng tiên đề chọn. Phân tích chính tắc của $$Q$$ cho đẳng cấu thứ nhất.

Hạn chế cùng công thức xuống tổng trực tiếp ngoài. Nếu $$x=(x_i)$$ có giá hữu hạn, thì $$[x_i]_{F_i}$$ bằng không tại mọi chỉ số ngoài giá của $$x$$. Vì vậy ảnh $$Q(x)$$ cũng có giá hữu hạn. Ánh xạ hạn chế $$Q_\oplus$$ có hạt nhân

$$
\ker Q_\oplus
=\left(\prod_{i\in I}F_i\right)\cap\left(\bigoplus_{i\in I}E_i\right)
=\bigoplus_{i\in I}F_i.
$$

Với một họ lớp có giá hữu hạn, chỉ cần chọn đại diện tại các tọa độ mà lớp khác không, rồi lấy $$x_i=0_{E_i}$$ ở mọi tọa độ còn lại. Họ đại diện thu được có giá hữu hạn, nên $$Q_\oplus$$ toàn ánh. Áp dụng phân tích chính tắc cho $$Q_\oplus$$ được đẳng cấu thứ hai.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thương của tổng trực tiếp trong)</p>

Cho $$E=\bigoplus_{i\in I}E_i$$ là một tổng trực tiếp trong và với mỗi $$i$$, cho $$F_i$$ là một không gian con của $$E_i$$. Đặt $$F=\sum_{i\in I} F_i$$. Khi đó tổng của các $$F_i$$ cũng trực tiếp và có đẳng cấu chính tắc

$$
E/F\longrightarrow\bigoplus_{i\in I}(E_i/F_i),\qquad
\left[\sum_{i\in I}x_i\right]_F\longmapsto([x_i]_{F_i})_{i\in I}.
$$

Nếu $$I=\{1,\ldots,r\}$$, đích cũng viết được là $$E_1/F_1\times\cdots\times E_r/F_r$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi $$x\in E$$ có phân tích duy nhất $$x=\sum_i x_i$$ với $$x_i\in E_i$$ và chỉ hữu hạn thành phần khác không. Nếu $$x$$ được viết thành tổng các vector trong $$F_i$$ thì các vector đó cũng thuộc $$E_i$$. Tính duy nhất của phân tích trong $$E$$ cho thấy chúng phải là đúng các thành phần $$x_i$$, nên tổng các $$F_i$$ trực tiếp.

Phép lấy các thành phần $$x\mapsto(x_i)_{i\in I}$$ là đẳng cấu từ $$E$$ lên tổng trực tiếp ngoài của các $$E_i$$. Nó gửi $$F$$ lên tổng trực tiếp ngoài của các $$F_i$$. Do đó, nếu hai vector sai khác nhau bởi một phần tử của $$F$$, thì các thành phần tương ứng sai khác nhau bởi các phần tử của $$F_i$$ và cho cùng họ lớp. Áp dụng đẳng cấu tổng trực tiếp ngoài ở trên cho ta công thức cần chứng minh. Trường hợp hữu hạn dùng việc tổng trực tiếp ngoài và tích cùng chứa toàn bộ các họ tọa độ.

</details>

**Ví dụ 2 (Lấy thương theo từng thành phần)**

Lấy $$E_i=K^2$$ và $$F_i=\{(0_K,b):b\in K\}$$ cho mọi $$i$$. Trong mỗi thương $$E_i/F_i$$, lớp của $$(a_i,b_i)$$ được xác định duy nhất bởi $$a_i$$. Do đó

$$
\frac{\prod_i K^2}{\prod_i F_i}\cong K^I,\qquad
\frac{\bigoplus_i K^2}{\bigoplus_i F_i}\cong K^{(I)}.
$$

Cả hai đẳng cấu đều gửi lớp của họ $$((a_i,b_i))_{i\in I}$$ tới $$(a_i)_{i\in I}$$. Ở công thức thứ nhất, họ $$(a_i)$$ có thể có giá bất kỳ. Ở công thức thứ hai, nó có giá hữu hạn. Chẳng hạn, nếu $$I=\mathbb N$$ thì họ $$(1_K,1_K,\ldots)$$ xuất hiện trong thương của tích. Một lớp trong thương của tổng trực tiếp chỉ cho một dãy có hữu hạn tọa độ khác không.

## 7. Đối ngẫu của không gian thương {#dual-of-a-quotient}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đối ngẫu của không gian thương và không gian triệt tiêu)</p>

Cho $$F$$ là một không gian con của $$E$$. Ký hiệu $$F^\circ=\{\varphi\in E^*:\forall f\in F,\ \varphi(f)=0\}$$ là không gian triệt tiêu (annihilator) của $$F$$. Phép kéo ngược qua phép chiếu chính tắc $$\pi_F$$ cho đẳng cấu

$$
\pi_F^*\colon(E/F)^*\longrightarrow F^\circ,\qquad
\psi\longmapsto\psi\circ\pi_F.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$\psi\in(E/F)^*$$. Với mọi $$f\in F$$, ta có $$(\psi\circ\pi_F)(f)=\psi(0_{E/F})=0$$, nên $$\pi_F^*(\psi)\in F^\circ$$. Nếu $$a,b\in K$$ và $$\psi,\eta\in(E/F)^*$$ thì với mọi $$x\in E$$,

$$
\begin{aligned}
\pi_F^*(a\psi+b\eta)(x)
&=(a\psi+b\eta)(x+F)\\
&=a\psi(x+F)+b\eta(x+F)\\
&=\bigl(a\pi_F^*(\psi)+b\pi_F^*(\eta)\bigr)(x).
\end{aligned}
$$

Nếu $$\pi_F^*(\psi)=0$$ thì $$\psi(x+F)=0$$ với mọi $$x\in E$$. Mọi phần tử của $$E/F$$ đều có dạng $$x+F$$, do đó $$\psi=0$$.

Nếu $$\varphi\in F^\circ$$ thì $$F\subseteq\ker\varphi$$. Theo tính chất phổ dụng của không gian thương, tồn tại duy nhất $$\psi\in(E/F)^*$$ thỏa $$\varphi=\psi\circ\pi_F$$. Vậy $$\pi_F^*$$ là toàn ánh lên $$F^\circ$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đối chiều của tập nghiệm của một họ dạng tuyến tính)</p>

Cho $$H$$ là một không gian con hữu hạn chiều của $$E^*$$. Đặt

$$
F={}^{\circ}H=\{x\in E:\forall\varphi\in H,\ \varphi(x)=0\}.
$$

Khi đó $$\operatorname{codim}_E F=\dim_K(H)$$ và $$F^\circ=H$$. Nói riêng, nếu một dạng tuyến tính $$\psi$$ triệt tiêu tại mọi nghiệm chung của các phương trình $$\varphi_1(x)=\cdots=\varphi_m(x)=0$$, thì $$\psi\in\operatorname{span}\{\varphi_1,\ldots,\varphi_m\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$p=\dim_K(H)$$ và lấy một cơ sở $$(\eta_1,\ldots,\eta_p)$$ của $$H$$. Xét ánh xạ tuyến tính

$$
T\colon E\longrightarrow K^p,\qquad x\longmapsto(\eta_1(x),\ldots,\eta_p(x)).
$$

Do mọi phần tử của $$H$$ là tổ hợp tuyến tính của các $$\eta_i$$, ta có $$T(x)=0$$ khi và chỉ khi mọi phần tử của $$H$$ triệt tiêu tại $$x$$. Vậy $$\ker T=F$$.

Nếu $$\operatorname{im}T\subsetneq K^p$$, mở rộng một cơ sở của $$\operatorname{im}T$$ thành một cơ sở của $$K^p$$. Gán giá trị $$1_K$$ cho một vector được bổ sung và $$0_K$$ cho các vector còn lại của cơ sở. Bằng cách mở rộng tuyến tính, ta được một dạng tuyến tính $$\ell\colon K^p\to K$$ khác không, triệt tiêu trên $$\operatorname{im}T$$. Trong cơ sở chuẩn của $$K^p$$, viết $$\ell(y)=\sum_{i=1}^p a_i y_i$$ với ít nhất một $$a_i\ne 0$$. Do $$\ell(T(x))=0$$ với mọi $$x\in E$$, ta có $$\sum_{i=1}^p a_i\eta_i=0$$, trái với tính độc lập tuyến tính. Vậy $$T$$ toàn ánh.

Định lý phân tích qua hạt nhân cho $$E/F\simeq K^p$$, nên $$\operatorname{codim}_E F=p$$. Theo định lý về đối ngẫu của không gian thương, $$F^\circ\simeq(E/F)^*$$. Do $$E/F$$ hữu hạn chiều, suy ra $$\dim_K(F^\circ)=p$$. Theo định nghĩa của $$F$$, ta có $$H\subseteq F^\circ$$. Hai không gian con có cùng số chiều hữu hạn, nên $$H=F^\circ$$.

Với hệ phương trình ở cuối phát biểu, lấy $$H=\operatorname{span}\{\varphi_1,\ldots,\varphi_m\}$$. Tập nghiệm chung chính là $$F$$, nên điều kiện $$\psi\vert_F=0$$ cho $$\psi\in F^\circ=H$$.

</details>

**Ví dụ 3 (Hai điều kiện triệt tiêu trên không gian đa thức).** Cho $$E=K[X]$$ và $$F=\{P\in K[X]:P(0)=P(1)=0\}$$. Đặt $$\operatorname{ev}_a(P)=P(a)$$. Ánh xạ $$P\mapsto(P(0),P(1))$$ là toàn ánh lên $$K^2$$, vì với mọi $$(u,v)\in K^2$$, đa thức $$u+(v-u)X$$ nhận giá trị $$u$$ tại $$0$$ và $$v$$ tại $$1$$. Hạt nhân của ánh xạ là $$F$$, do đó

$$
K[X]/F\simeq K^2,\qquad
F^\circ=\operatorname{span}\{\operatorname{ev}_0,\operatorname{ev}_1\}.
$$

Mỗi lớp modulo $$F$$ có đại diện duy nhất trong $$\operatorname{span}\{1,X\}$$, cụ thể là $$P(0)+(P(1)-P(0))X$$. Mọi dạng tuyến tính trên $$K[X]$$ triệt tiêu trên $$F$$ vì thế có dạng $$P\mapsto aP(0)+bP(1)$$ với $$a,b$$ duy nhất.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod.
