---
title: "Cấu trúc vành"
slug: rings-and-integers
topics: [algebra]
order: 70
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Cấu trúc nhóm được xây dựng với một luật hợp thành trong thỏa mãn các tiên đề như được đề cập trong bài [Cấu trúc nhóm]({{ '/writing/algebra/group-structure/' | relative_url }}). Vậy với trường hợp chúng ta muốn mô tả cấu trúc nhóm mở rộng sang một luật hợp thành trong nữa, các nhà toán học xây dựng nên các tiên đề tương ứng, định nghĩa nên cấu trúc vành. Vành là cấu trúc đại số mô tả tổng quát tính chất của các tập đặc biệt và cũng hay sử dụng trong các lĩnh vực khoa học tự nhiên và kỹ thuật như tập thương các số nguyên dựa trên quan hệ đồng dư, hoặc tập các đa thức hữu tỷ (tất cả sẽ được khảo sát trong các bài viết sau).

## 2. Cấu trúc vành {#ring-structure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Vành có đơn vị và vành giao hoán (commutative ring))</p>

Cho tập $$A$$ với hai luật hợp thành trong (internal binary operation) $$+,\cdot\colon A\times A\to A$$. Bộ $$(A,+,\cdot)$$ là một **vành có đơn vị** (unital ring) khi và chỉ khi thỏa ba điều kiện sau.

1. $$(A,+)$$ là một nhóm Abel (abelian group). Ký hiệu trung hòa cộng (additive identity) là $$0_A$$ và phần tử đối của $$a$$ là $$-a$$.
2. Phép nhân kết hợp và có một phần tử đơn vị $$1_A$$.

$$
\begin{gathered}
\forall a,b,c\in A,\quad (ab)c=a(bc),\\
\exists 1_A\in A,\ \forall a\in A,\quad 1_A a=a1_A=a.
\end{gathered}
$$

3. Phép nhân phân phối (distributive) đối với phép cộng ở cả hai phía.

$$
\forall a,b,c\in A,\qquad
a(b+c)=ab+ac,\qquad (a+b)c=ac+bc.
$$

Vành gọi là **giao hoán** nếu thêm điều kiện $$\forall a,b\in A,\ ab=ba$$. Trong các nội dung sau, từ **vành** (ring) trong luôn chỉ vành có đơn vị. Vành gọi là **khác không** nếu $$0_A\ne1_A$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tích với số không và quy tắc dấu)</p>

Trong mọi vành $$A$$ và với mọi $$a,b\in A$$, ta có

$$
\begin{aligned}
a0_A&=0_Aa=0_A,\\
(-a)b&=a(-b)=-(ab),\\
(-a)(-b)&=ab,\qquad (-1_A)a=a(-1_A)=-a .
\end{aligned}
$$

Nếu $$0_A=1_A$$ thì $$A=\{0_A\}$$, gọi là **vành không** (zero ring).

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phân phối cho $$a0_A=a(0_A+0_A)=a0_A+a0_A$$. Giản ước một vế $$a0_A$$ trong nhóm cộng cho $$a0_A=0_A$$. Phân phối ở phía còn lại cho $$0_Aa=0_A$$.

Từ $$ab+(-a)b=(a+(-a))b=0_A$$, suy ra $$(-a)b=-(ab)$$. Tương tự $$ab+a(-b)=a(b+(-b))=0_A$$, nên $$a(-b)=-(ab)$$. Áp dụng hai công thức liên tiếp cho $$(-a)(-b)=ab$$. Lấy một thừa số là $$1_A$$ cho công thức nhân với $$-1_A$$. Cuối cùng, nếu $$0_A=1_A$$ thì mỗi $$a$$ thỏa $$a=a1_A=a0_A=0_A$$.

</details>

**Nhận xét 1 (Lũy thừa trong vành)**

Đặt $$a^0=1_A$$ và $$a^{n+1}=a^n a$$ với $$n\in\mathbb N$$. Tính kết hợp luôn cho $$a^{m+n}=a^m a^n$$. Nếu $$ab=ba$$ thì ta có thêm $$(ab)^n=a^n b^n$$. Giả thiết giao hoán cho phép đổi chỗ $$a$$ với các thừa số $$b$$ khi thực hiện bước quy nạp.

## 3. Giản ước, ước của không và phần tử khả nghịch {#zero-divisors-and-units}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phần tử giản ước được và ước của không)</p>

Cho vành khác không $$A$$ và $$a\in A$$. Ta gọi $$a$$ **giản ước được bên trái** (left-cancellative) nếu $$x\mapsto ax$$ là đơn ánh, và **giản ước được bên phải** (right-cancellative) nếu $$x\mapsto xa$$ là đơn ánh. Hai điều kiện tương đương lần lượt với

$$
\forall x\in A,\quad ax=0_A\Rightarrow x=0_A,\qquad
\forall x\in A,\quad xa=0_A\Rightarrow x=0_A.
$$

Chẳng hạn, nếu $$ax=ay$$ thì $$a(x-y)=0_A$$. Điều kiện thứ nhất cho $$x-y=0_A$$, nên phép nhân bên trái là đơn ánh. Chiều ngược lại theo $$a0_A=0_A$$. Lập luận tương tự áp dụng cho phép nhân bên phải.

Một phần tử $$a\ne0_A$$ là **ước của không bên trái** (left zero divisor) nếu $$ab=0_A$$ với một $$b\ne0_A$$, và là **ước của không bên phải** (right zero divisor) nếu $$ba=0_A$$ với một $$b\ne0_A$$. Trong vành giao hoán, hai khái niệm này trùng nhau.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Vành nguyên)</p>

Một **vành nguyên** (integral domain), còn gọi là **miền nguyên**, là một vành giao hoán khác không thỏa

$$
\forall a,b\in A,\quad ab=0_A\ \Longrightarrow\ (a=0_A)\lor(b=0_A).
$$

Tương đương, mọi phần tử khác $$0_A$$ đều giản ước được đối với phép nhân.

</div>

**Ví dụ 1 (Vành số nguyên và vành tích)**

Vành $$\mathbb Z$$ là vành nguyên. Nếu $$x,y\ne0$$ thì mỗi số viết được là một số tự nhiên dương hoặc đối của nó. Quy tắc dấu cho $$xy=\pm(\lvert x\rvert\lvert y\rvert)$$. Vì tích của hai số tự nhiên dương khác $$0$$, suy ra $$xy\ne0$$.

Trên $$\mathbb Z\times\mathbb Z$$, thực hiện cả phép cộng lẫn phép nhân theo từng tọa độ, cho một vành giao hoán có đơn vị $$(1,1)$$. Hai phần tử $$(1,0)$$ và $$(0,1)$$ đều khác $$(0,0)$$ nhưng tích bằng $$(0,0)$$. Do đó vành tích này có ước của không (zero divisor).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phần tử khả nghịch và nhóm các đơn vị (group of units))</p>

Với $$a\in A$$, ta gọi $$a$$ là một **đơn vị** (unit), hay phần tử khả nghịch (invertible element) đối với phép nhân, nếu nó có nghịch đảo hai phía. Tập các đơn vị ký hiệu là

$$
A^\times=\{a\in A\mid \exists b\in A,\ ab=ba=1_A\}.
$$

Phần tử $$b$$ duy nhất nếu tồn tại, vì nếu $$ab=1_A$$ và $$ca=1_A$$ thì $$c=c(ab)=(ca)b=b$$. Ta ký hiệu phần tử ấy là $$a^{-1}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các đơn vị tạo thành một nhóm)</p>

Tập $$A^\times$$ là một nhóm đối với phép nhân của $$A$$. Mỗi đơn vị giản ước được ở cả hai phía.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đơn vị nhân (multiplicative identity) $$1_A$$ thuộc $$A^\times$$ vì $$1_A1_A=1_A$$. Nếu $$a,b\in A^\times$$ thì

$$
(ab)(b^{-1}a^{-1})=1_A=(b^{-1}a^{-1})(ab).
$$

Vì vậy $$ab\in A^\times$$. Nghịch đảo của $$a$$ cũng khả nghịch, với nghịch đảo là $$a$$. Tính kết hợp thừa hưởng từ $$A$$. Để giản ước $$a$$ trong $$ax=ay$$, nhân bên trái với $$a^{-1}$$. Trường hợp $$xa=ya$$ được chứng minh bằng cách nhân bên phải với $$a^{-1}$$.

</details>

**Ví dụ 2 (Các đơn vị của vành số nguyên)**

Nếu $$ab=1$$ trong $$\mathbb Z$$ thì quy tắc dấu cho $$\lvert a\rvert\lvert b\rvert=1$$. Hai thừa số đều là số tự nhiên dương, nên cả hai phải bằng $$1$$. Vì $$1\cdot1=1$$ và $$(-1)(-1)=1$$, ta có $$\mathbb Z^\times=\{-1,1\}$$. Số $$2$$ giản ước được vì $$\mathbb Z$$ là vành nguyên, nhưng $$2$$ không khả nghịch trong $$\mathbb Z$$.

## 4. Đồng cấu và vành con {#ring-homomorphisms-and-subrings}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồng cấu và đẳng cấu vành)</p>

Cho hai vành $$A,B$$. Ánh xạ $$f\colon A\to B$$ là một **đồng cấu vành** (ring homomorphism) khi và chỉ khi nó bảo toàn phép cộng, phép nhân và phần tử đơn vị nhân.

$$
\begin{gathered}
\forall a,b\in A,\quad f(a+b)=f(a)+f(b),\qquad f(ab)=f(a)f(b),\\
f(1_A)=1_B.
\end{gathered}
$$

Một **đẳng cấu vành** (ring isomorphism) là một song ánh $$f\colon A\to B$$ sao cho cả $$f$$ và $$f^{-1}$$ đều là đồng cấu vành.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Những tính chất suy ra từ điều kiện đồng cấu)</p>

Mọi đồng cấu vành thỏa $$f(0_A)=0_B$$ và $$f(-a)=-f(a)$$ với mọi $$a\in A$$. Nếu $$a\in A^\times$$ thì $$f(a)\in B^\times$$ và $$f(a^{-1})=f(a)^{-1}$$. Mọi đồng cấu vành song ánh đều là đẳng cấu.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Bảo toàn phép cộng cho $$f(0_A)=f(0_A)+f(0_A)$$, nên giản ước cho $$f(0_A)=0_B$$. Từ $$a+(-a)=0_A$$ suy ra $$f(a)+f(-a)=0_B$$, cho $$f(-a)=-f(a)$$. Nếu $$a$$ khả nghịch, áp dụng $$f$$ vào hai tích $$aa^{-1}=a^{-1}a=1_A$$. Kết quả cho thấy $$f(a^{-1})$$ là nghịch đảo hai phía của $$f(a)$$.

Nếu $$f$$ song ánh, với $$u,v\in B$$ viết $$u=f(a)$$ và $$v=f(b)$$. Khi đó $$f^{-1}(u+v)=a+b$$, $$f^{-1}(uv)=ab$$ và $$f^{-1}(1_B)=1_A$$. Do đó $$f^{-1}$$ cũng là đồng cấu vành.

</details>

**Ví dụ 3 (Các ánh xạ lấy giá trị trong một vành)**

Cho vành $$A$$ và tập chỉ số $$I$$. Trên tập $$A^I$$ các ánh xạ $$I\to A$$, đặt $$(f+g)(i)=f(i)+g(i)$$ và $$(fg)(i)=f(i)g(i)$$. Các tiên đề vành được kiểm tra tại từng chỉ số bằng các tiên đề của $$A$$. Hai ánh xạ hằng $$i\mapsto0_A$$ và $$i\mapsto1_A$$ lần lượt là trung hòa cộng và đơn vị nhân. Với $$i\in I$$ cố định, ánh xạ $$f\mapsto f(i)$$ bảo toàn cả hai phép toán và đơn vị nhân, nên là đồng cấu vành.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đồng cấu duy nhất từ vành số nguyên)</p>

Với mỗi vành $$A$$, tồn tại duy nhất đồng cấu vành $$\iota_A\colon\mathbb Z\to A$$. Nó gửi $$n$$ đến $$n1_A$$, trong đó $$n1_A$$ được hiểu qua phép cộng lặp khi $$n\ge0$$, và qua phần tử đối khi $$n<0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đồng cấu vành phải gửi $$1$$ đến $$1_A$$. Tính bảo toàn phép cộng buộc ảnh của mỗi số tự nhiên $$n$$ là tổng của $$n$$ bản sao của $$1_A$$, với tổng rỗng bằng $$0_A$$. Tính bảo toàn phần tử đối buộc ảnh của $$-n$$ là đối của $$n1_A$$. Do đó ánh xạ duy nhất có thể dùng là $$n\mapsto n1_A$$.

Với $$m,n\ge0$$, ghép hai tổng lặp cho $$(m+n)1_A=m1_A+n1_A$$. Nếu cả hai số âm, áp dụng công thức cho các phần tử đối rồi lấy đối. Nếu hai số trái dấu, viết số có giá trị tuyệt đối lớn hơn thành tổng của giá trị tuyệt đối nhỏ hơn và phần chênh lệch. Giản ước hai tổng tương ứng trong nhóm cộng của $$A$$ cho cùng công thức. Như vậy ánh xạ bảo toàn phép cộng trên toàn bộ $$\mathbb Z$$.

Phép phân phối cho $$(m1_A)(n1_A)=(mn)1_A$$ đối với $$m,n\ge0$$ bằng cách khai triển tổng lặp. Quy tắc dấu mở rộng đẳng thức cho mọi $$m,n\in\mathbb Z$$. Do ánh xạ gửi $$1$$ đến $$1_A$$, nó là đồng cấu vành.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Vành con và phép toán cảm sinh (induced operation))</p>

Cho vành $$A$$. Tập $$B\subseteq A$$ là một **vành con** (subring) nếu chứa $$1_A$$ và các phép toán của $$A$$ khi hạn chế trên $$B$$ làm cho $$B$$ thành một vành. Điều kiện tương đương thường dùng là

$$
1_A\in B,\qquad
\forall x,y\in B,\quad x-y\in B\ \land\ xy\in B.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$B$$ là vành con thì nhóm cộng của $$B$$ đóng đối với phép lấy hiệu và phép nhân cũng đóng theo định nghĩa. Ngược lại, từ $$1_A\in B$$ và tính đóng đối với hiệu, ta có $$0_A=1_A-1_A\in B$$. Với $$x\in B$$, lấy $$0_A-x$$ cho $$-x\in B$$. Với $$x,y\in B$$, lấy $$x-(-y)$$ cho $$x+y\in B$$. Vì vậy các phần tử trong $$B$$ lập thành một nhóm con cộng. Phép nhân đóng và có đơn vị $$1_A$$. Tính kết hợp và các luật phân phối được thừa hưởng từ $$A$$, nên $$B$$ là vành con.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Giao, ảnh và nghịch ảnh của vành con)</p>

Giao của một họ vành con của $$A$$ là một vành con của $$A$$. Nếu $$f\colon A\to B$$ là đồng cấu vành thì ảnh của một vành con của $$A$$ là một vành con của $$B$$, và nghịch ảnh (preimage) của một vành con của $$B$$ là một vành con của $$A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với giao, tất cả các vành con chứa $$1_A$$ và đóng đối với hiệu và tích, nên giao cũng thỏa ba điều kiện đó. Với ảnh của vành con $$S\subseteq A$$, ta có $$f(1_A)=1_B\in f(S)$$. Hai phần tử $$f(x),f(y)\in f(S)$$ có hiệu $$f(x-y)$$ và tích $$f(xy)$$, đều thuộc $$f(S)$$. Với nghịch ảnh của vành con $$T\subseteq B$$, ta có $$1_A\in f^{-1}(T)$$. Nếu $$x,y\in f^{-1}(T)$$ thì $$f(x-y)$$ và $$f(xy)$$ thuộc $$T$$, nên $$x-y,xy\in f^{-1}(T)$$.

</details>

**Ví dụ 4 (Vai trò của phần tử đơn vị trong định nghĩa vành con)**

Trong $$\mathbb Z\times\mathbb Z$$, tập $$D=\{(n,n)\mid n\in\mathbb Z\}$$ chứa $$(1,1)$$ và đóng với hiệu và tích. Do đó $$D$$ là vành con. Tập $$\mathbb Z\times\{0\}$$ cũng đóng với hiệu và tích, nhưng phần tử đơn vị của nó là $$(1,0)$$. Vì nó không chứa $$(1,1)$$, tập này không phải là vành con theo quy ước giữ cùng phần tử đơn vị.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.5 *L’anneau des entiers relatifs, la structure d’anneau*, tr. 73–76. ISBN 978-2-04-016450-8.
