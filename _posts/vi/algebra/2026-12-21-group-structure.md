---
title: "Cấu trúc nhóm"
slug: group-structure
topics: [algebra]
order: 50
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Thông thường với những kiến thức đã được truyền tải ở bậc phổ thông, chúng ta đều biết trên tập số $$\mathbb N$$ các phép toán cộng và nhân đều cho ra một con số tự nhiên mới, tức là các phép toán này ổn định đối với tập số tự nhiên. Bên cạnh đó ứng với từng phép toán chúng ta lại có một phần tử trung hòa (ví dụ phép cộng có phần tử trung hòa là 0 và phép nhân có phần tử trung hòa là 1). Các phần tử trung hòa cho phép thực hiện các phép toán đó mà không thay đổi giá trị của phần tử tham gia cùng. Các nhà toán học muốn mô tả các tính chất này của tập số $$\mathbb N$$ thành một cấu trúc tổng quát, để về sau có thể ứng dụng lý thuyết này vào việc mô hình hóa tập các đối tượng phức tạp hơn. Từ đó cấu trúc nhóm được xây dựng để mô tả các tính chất vừa được nêu trên, đồng thời nghiên cứu các tính chất của cấu trúc trừu tượng này dựa trên lập luận logic thuần túy.

## 2. Luật hợp thành trong và monoid {#binary-operations-and-monoids}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Luật hợp thành trong)</p>

Cho tập $$M$$. Một **luật hợp thành trong** (internal binary operation) của $$M$$ là một ánh xạ

$$
\star\colon M\times M\longrightarrow M,\qquad (x,y)\longmapsto x\star y.
$$

Đồ thị $$\Gamma_\star\subseteq (M\times M)\times M$$ xác định một luật hợp thành trong khi và chỉ khi

$$
\forall (x,y)\in M\times M,\quad \exists!z\in M,\quad ((x,y),z)\in\Gamma_\star.
$$

Nói cách khác, mỗi cặp có thứ tự có đúng một kết quả, và kết quả nằm trong $$M$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính kết hợp, giao hoán và phần tử trung hòa)</p>

Cho phép toán $$\star\colon M\times M\to M$$. **Tính kết hợp** (associativity) và **tính giao hoán** (commutativity) lần lượt được xác định bởi

$$
\begin{aligned}
\forall x,y,z\in M,\qquad (x\star y)\star z&=x\star(y\star z),\\
\forall x,y\in M,\qquad x\star y&=y\star x.
\end{aligned}
$$

Phần tử $$e\in M$$ là **phần tử trung hòa** (identity element) khi và chỉ khi nó đồng thời trung hòa bên trái và bên phải.

$$
\forall x\in M,\quad (e\star x=x)\land(x\star e=x).
$$

Nếu $$e,e'$$ đều trung hòa thì $$e\star e'=e'$$ do $$e$$ trung hòa bên trái và $$e\star e'=e$$ do $$e'$$ trung hòa bên phải. Do đó phần tử trung hòa duy nhất nếu tồn tại.

</div>

**Ví dụ 1 (Dấu ngoặc và thứ tự của các toán hạng)**

Phép trừ là một luật hợp thành trong của $$\mathbb Z$$ vì $$x-y\in\mathbb Z$$ với mọi $$x,y\in\mathbb Z$$. Tuy nhiên, $$(8-3)-2=3$$ còn $$8-(3-2)=7$$, nên phép trừ không kết hợp. Phép hợp thành ánh xạ kết hợp vì hai cách đặt ngoặc đều gửi $$x$$ đến $$h(g(f(x)))$$. Phép hợp thành có thể không giao hoán. Chẳng hạn, với $$f(x)=x+1$$ và $$g(x)=2x$$ trên $$\mathbb Z$$, ta có $$(f\circ g)(x)=2x+1$$ và $$(g\circ f)(x)=2x+2$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Monoid và monoid giao hoán)</p>

Cho $$\star\colon M\times M\to M$$. Cặp $$(M,\star)$$ là một **monoid** khi và chỉ khi

$$
\begin{gathered}
\forall x,y,z\in M,\quad (x\star y)\star z=x\star(y\star z),\\
\exists e\in M,\ \forall x\in M,\quad e\star x=x\star e=x.
\end{gathered}
$$

Điều kiện tồn tại $$e$$ kéo theo $$M\ne\varnothing$$. Monoid $$(M,\star)$$ gọi là **giao hoán** nếu $$\forall x,y\in M,\ x\star y=y\star x$$.

</div>

**Nhận xét 1 (Cách viết tích và tổng)**

Khi viết phép toán dưới dạng tích, ta thường viết $$xy$$ thay cho $$x\star y$$ và dùng $$e$$ cho phần tử trung hòa. Tính kết hợp cho phép viết $$xyz$$ chung cho $$(xy)z$$ và $$x(yz)$$, với thứ tự các thừa số giữ nguyên. Với phép toán giao hoán viết dưới dạng tổng, ta dùng $$x+y$$ và ký hiệu phần tử trung hòa là $$0$$.

**Ví dụ 2 (Các monoid với số tự nhiên và tập con)**

Cặp $$(\mathbb N,+)$$ là monoid giao hoán (commutative monoid) với trung hòa $$0$$. Cặp $$(\mathbb N_{>0},\cdot)$$ là monoid giao hoán với trung hòa $$1$$ vì tích của hai số tự nhiên dương vẫn dương. Trên $$\mathcal P(\Omega)$$, phép hợp và phép giao đều cho monoid giao hoán. Phần tử trung hòa lần lượt là $$\varnothing$$ và $$\Omega$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Luật giản ước bên trái và bên phải)</p>

Cho $$a\in M$$. Xét hai ánh xạ $$L_a,R_a\colon M\to M$$ xác định bởi $$L_a(x)=a\star x$$ và $$R_a(x)=x\star a$$.

- $$a$$ **giản ước được bên trái** (left-cancellative) khi và chỉ khi $$L_a$$ đơn ánh, tức $$\forall x,y\in M,\ a\star x=a\star y\Rightarrow x=y$$.
- $$a$$ **giản ước được bên phải** (right-cancellative) khi và chỉ khi $$R_a$$ đơn ánh, tức $$\forall x,y\in M,\ x\star a=y\star a\Rightarrow x=y$$.

</div>

**Ví dụ 3 (Một phép toán thất bại luật giản ước)**

Trong $$(\mathbb N,+)$$, đẳng thức $$a+x=a+y$$ cho $$x=y$$. Trong $$(\mathcal P(\Omega),\cup)$$ với $$\Omega\ne\varnothing$$, ta có $$\Omega\cup\varnothing=\Omega\cup\Omega$$ dù $$\varnothing\ne\Omega$$. Do đó $$\Omega$$ không giản ước được đối với phép hợp.

## 3. Phần tử nghịch đảo và cấu trúc nhóm {#inverses-and-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nghịch đảo trái, nghịch đảo phải và phần tử khả nghịch)</p>

Cho monoid $$(M,\cdot)$$ với phần tử trung hòa $$e$$ và cố định $$x\in M$$.

- $$u\in M$$ là **nghịch đảo trái** (left inverse) của $$x$$ khi và chỉ khi $$ux=e$$.
- $$v\in M$$ là **nghịch đảo phải** (right inverse) của $$x$$ khi và chỉ khi $$xv=e$$.
- $$x$$ **khả nghịch** (invertible) khi và chỉ khi $$\exists y\in M,\ (yx=e)\land(xy=e)$$. Khi đó $$y$$ là nghịch đảo hai phía của $$x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sự trùng nhau của nghịch đảo hai phía)</p>

Nếu $$x$$ có cả nghịch đảo trái $$u$$ và nghịch đảo phải $$v$$ thì $$u=v$$. Phần tử chung là nghịch đảo duy nhất của $$x$$, ký hiệu $$x^{-1}$$. Mọi phần tử khả nghịch đều giản ước được ở cả hai phía.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Dùng phần tử trung hòa và tính kết hợp,

$$
u=ue=u(xv)=(ux)v=ev=v.
$$

Bất kỳ nghịch đảo trái nào cũng bằng nghịch đảo phải $$v$$, và bất kỳ nghịch đảo phải nào cũng bằng nghịch đảo trái $$u$$. Vì vậy nghịch đảo là duy nhất. Nếu $$xa=xb$$ thì nhân bên trái với $$x^{-1}$$ cho

$$
a=(x^{-1}x)a=x^{-1}(xa)=x^{-1}(xb)=(x^{-1}x)b=b.
$$

Từ $$ax=bx$$, nhân bên phải với $$x^{-1}$$ cho $$a(xx^{-1})=b(xx^{-1})$$, tức $$a=b$$.

</details>

**Ví dụ 4 (Nghịch đảo có thể chỉ tồn tại ở một phía)**

Xét monoid các ánh xạ $$\mathbb N\to\mathbb N$$ với phép hợp thành. Đặt $$s(n)=n+1$$, và đặt $$p(0)=0$$, $$p(n+1)=n$$ với mọi $$n\in\mathbb N$$. Khi đó $$p\circ s=\operatorname{id}_{\mathbb N}$$, nhưng $$(s\circ p)(0)=1$$. Do $$s$$ bỏ sót $$0$$ nên mọi ánh xạ dạng $$s\circ q$$ cũng bỏ sót $$0$$. Vậy $$s$$ có nghịch đảo trái $$p$$ và không có nghịch đảo phải.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm và nhóm Abel)</p>

Cho luật hợp thành trong $$\cdot\colon G\times G\to G$$. Cặp $$(G,\cdot)$$ là một **nhóm** (group) khi và chỉ khi luật này có tính kết hợp,

$$
\forall x,y,z\in G,\quad (xy)z=x(yz),
$$

và tồn tại một phần tử $$e\in G$$ thỏa đồng thời hai điều kiện sau.

$$
\begin{gathered}
\forall x\in G,\quad ex=xe=x,\\
\forall x\in G,\ \exists y\in G,\quad xy=yx=e.
\end{gathered}
$$

Cùng một phần tử $$e$$ xuất hiện trong cả điều kiện trung hòa và điều kiện nghịch đảo. Nhóm $$(G,\cdot)$$ là **nhóm Abel** (abelian group) nếu $$\forall x,y\in G,\ xy=yx$$. Trong ký hiệu cộng, nghịch đảo của $$x$$ viết là $$-x$$ và gọi là phần tử đối của $$x$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nghịch đảo của tích và phương trình trong nhóm)</p>

Trong một nhóm $$G$$, ta có

$$
e^{-1}=e,\qquad (x^{-1})^{-1}=x,\qquad (xy)^{-1}=y^{-1}x^{-1}.
$$

Với $$a,b\in G$$, phương trình $$ax=b$$ có nghiệm duy nhất $$a^{-1}b$$ và phương trình $$ya=b$$ có nghiệm duy nhất $$ba^{-1}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ta có $$ee=e$$, nên $$e^{-1}=e$$. Hai đẳng thức $$x^{-1}x=xx^{-1}=e$$ cho thấy $$x$$ là nghịch đảo của $$x^{-1}$$. Đối với tích, kiểm tra theo cả hai phía.

$$
\begin{aligned}
(xy)(y^{-1}x^{-1})&=x(yy^{-1})x^{-1}=e,\\
(y^{-1}x^{-1})(xy)&=y^{-1}(x^{-1}x)y=e.
\end{aligned}
$$

Tính duy nhất của nghịch đảo cho công thức đã nêu. Từ $$ax=b$$, nhân bên trái với $$a^{-1}$$ để được $$x=a^{-1}b$$. Thế ngược lại cho $$a(a^{-1}b)=b$$. Với $$ya=b$$, nhân bên phải với $$a^{-1}$$ rồi thế ngược lại cho $$y=ba^{-1}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nhóm các ánh xạ với phép nhân theo từng điểm)</p>

Cho một nhóm $$G$$ và tập $$I$$. Tập các ánh xạ $$G^I=\{f\mid f\colon I\to G\}$$ là một nhóm với phép toán $$(fg)(i)=f(i)g(i)$$. Trung hòa là ánh xạ hằng $$i\mapsto e_G$$ và nghịch đảo của $$f$$ trong nhóm này là ánh xạ $$i\mapsto(f(i))^{-1}$$. Nếu $$G$$ Abel thì $$G^I$$ cũng Abel.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép toán đóng do tích $$f(i)g(i)$$ thuộc $$G$$ tại mọi $$i$$. Tính kết hợp theo $$(f(i)g(i))h(i)=f(i)(g(i)h(i))$$. Kiểm tra tại mỗi $$i$$ cho thấy ánh xạ hằng $$e_G$$ là trung hòa và cả hai tích của $$f$$ với nghịch đảo theo từng điểm đều bằng ánh xạ hằng ấy. Nếu tích trong $$G$$ giao hoán thì $$f(i)g(i)=g(i)f(i)$$ tại mọi $$i$$, cho tính giao hoán của $$G^I$$.

</details>

## 4. Đồng cấu và đẳng cấu nhóm {#group-homomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ bảo toàn phép toán và đồng cấu nhóm)</p>

Cho hai phép toán $$\star\colon M\times M\to M$$ và $$\diamond\colon M'\times M'\to M'$$. Ánh xạ $$f\colon M\to M'$$ **bảo toàn phép toán** khi và chỉ khi

$$
\forall x,y\in M,\qquad f(x\star y)=f(x)\diamond f(y).
$$

Khi nguồn và đích đều là nhóm, ánh xạ bảo toàn phép toán gọi là **đồng cấu nhóm** (group homomorphism). Khi viết cả hai phép toán theo ký hiệu nhân, điều kiện trở thành $$f(xy)=f(x)f(y)$$, trong đó tích ở hai vế thuộc hai nhóm tương ứng.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đồng cấu nhóm bảo toàn trung hòa và nghịch đảo)</p>

Nếu $$f\colon G\to H$$ là đồng cấu nhóm thì

$$
f(e_G)=e_H,\qquad f(x^{-1})=f(x)^{-1}\quad(x\in G).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Từ $$e_Ge_G=e_G$$ và tính bảo toàn phép toán, ta có $$f(e_G)f(e_G)=f(e_G)$$. Vế phải cũng bằng $$f(e_G)e_H$$, nên giản ước $$f(e_G)$$ cho $$f(e_G)=e_H$$. Với $$x\in G$$, áp dụng $$f$$ cho hai tích $$xx^{-1}=e_G$$ và $$x^{-1}x=e_G$$ để được

$$
f(x)f(x^{-1})=e_H,\qquad f(x^{-1})f(x)=e_H.
$$

Vậy $$f(x^{-1})$$ là nghịch đảo của $$f(x)$$ trong $$H$$.

</details>

**Nhận xét 2 (Đồng cấu giữa các monoid)**

Với monoid nói chung, chỉ bảo toàn phép toán chưa đủ để suy ra bảo toàn trung hòa. Chẳng hạn, ánh xạ hằng $$f(n)=0$$ trên monoid $$(\mathbb N,\cdot)$$ thỏa $$f(mn)=f(m)f(n)$$, nhưng $$f(1)=0\ne1$$. Theo quy ước có yêu cầu bảo toàn phần tử trung hòa, một đồng cấu monoid phải thỏa cả hai điều kiện.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đẳng cấu, tự đồng cấu và tự đẳng cấu)</p>

Cho hai nhóm $$G,H$$ với phép toán viết theo ký hiệu nhân. Ánh xạ $$f\colon G\to H$$ là một **đẳng cấu nhóm** (group isomorphism) khi và chỉ khi $$f$$ là song ánh và cả hai đẳng thức sau thỏa mãn.

$$
\begin{gathered}
\forall x,y\in G,\quad f(xy)=f(x)f(y),\\
\forall u,v\in H,\quad f^{-1}(uv)=f^{-1}(u)f^{-1}(v).
\end{gathered}
$$

Ta viết $$G\cong H$$ khi tồn tại một đẳng cấu $$f\colon G\to H$$. Với ánh xạ $$f\colon G\to G$$, ta gọi $$f$$ là **tự đồng cấu** (endomorphism) nếu nó bảo toàn phép toán, và là **tự đẳng cấu** (automorphism) nếu nó là một đẳng cấu.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đồng cấu song ánh và phép hợp thành)</p>

Một đồng cấu song ánh là một đẳng cấu. Hợp thành hai đồng cấu là đồng cấu, và hợp thành hai đẳng cấu là đẳng cấu.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$f\colon G\to H$$ là đồng cấu song ánh. Với $$u,v\in H$$, đặt $$x=f^{-1}(u)$$ và $$y=f^{-1}(v)$$. Khi đó $$f(xy)=f(x)f(y)=uv$$, nên

$$
f^{-1}(uv)=xy=f^{-1}(u)f^{-1}(v).
$$

Vì vậy nghịch đảo của $$f$$ là một đồng cấu. Nếu $$f\colon G\to H$$ và $$g\colon H\to K$$ là đồng cấu thì

$$
(g\circ f)(xy)=g(f(x)f(y))=g(f(x))g(f(y)).
$$

Đó là điều kiện đồng cấu cho $$g\circ f$$. Nếu $$f$$ và $$g$$ song ánh thì hợp thành cũng song ánh, nên là đẳng cấu.

</details>

**Ví dụ 5 (Ánh xạ lấy giá trị tại một chỉ số)**

Với $$i\in I$$ cố định, ánh xạ $$\operatorname{ev}_i\colon G^I\to G$$ cho bởi $$\operatorname{ev}_i(f)=f(i)$$ là đồng cấu, vì

$$
\operatorname{ev}_i(fg)=(fg)(i)=f(i)g(i)=\operatorname{ev}_i(f)\operatorname{ev}_i(g).
$$

Đây là toàn ánh vì với mỗi $$a\in G$$, ánh xạ hằng giá trị $$a$$ được gửi đến $$a$$.

## 5. Nhóm con {#subgroups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm con và phép toán cảm sinh)</p>

Cho nhóm $$(G,\cdot)$$ và tập con $$K\subseteq G$$. Điều kiện để phép toán trên $$G$$ cảm sinh một phép toán trên $$K$$ là

$$
\forall x,y\in K,\quad xy\in K.
$$

Khi đó phép toán cảm sinh (induced operation) là $$\cdot_K\colon K\times K\to K$$, với $$x\cdot_K y=x\cdot y$$ cho mọi $$x,y\in K$$. Ta viết $$K\le G$$ khi $$K$$ đóng đối với phép toán của $$G$$ và $$(K,\cdot_K)$$ là một nhóm.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hai tiêu chuẩn nhận biết nhóm con)</p>

Cho $$K\subseteq G$$. Các điều kiện sau tương đương.

1. $$K$$ là nhóm con (subgroup) của $$G$$.
2. $$e_G\in K$$, với mọi $$x,y\in K$$ ta có $$xy\in K$$, và với mọi $$x\in K$$ ta có $$x^{-1}\in K$$.
3. $$K\ne\varnothing$$ và với mọi $$x,y\in K$$ ta có $$xy^{-1}\in K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Từ (1) đến (2).** Gọi $$e_K$$ là phần tử trung hòa của $$K$$. Trong $$G$$, đẳng thức $$e_Ke_K=e_K=e_Ke_G$$ cho $$e_K=e_G$$ bằng luật giản ước. Nếu $$x\in K$$ thì nghịch đảo của $$x$$ trong $$K$$ nhân với $$x$$ ở cả hai phía cho $$e_K=e_G$$, nên cũng là nghịch đảo của $$x$$ trong $$G$$. Tính đóng với tích theo định nghĩa nhóm con.

**Từ (2) đến (1) và (3).** Tính kết hợp trên $$K$$ được thừa hưởng từ $$G$$. Ba điều kiện trong (2) cho luật hợp thành trong, phần tử trung hòa và nghịch đảo trên $$K$$, nên $$K$$ là nhóm. Đồng thời, vì $$y^{-1}\in K$$ nên $$xy^{-1}\in K$$. Tập $$K$$ khác rỗng do có $$e_G$$.

**Từ (3) đến (2).** Chọn $$t\in K$$. Điều kiện (3) cho $$tt^{-1}=e_G\in K$$. Với mỗi $$y\in K$$, dùng $$e_Gy^{-1}=y^{-1}$$ để suy ra $$y^{-1}\in K$$. Cuối cùng, với $$x,y\in K$$, áp dụng (3) cho $$x$$ và $$y^{-1}$$ để có $$x(y^{-1})^{-1}=xy\in K$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Giao của các nhóm con)</p>

Giao của một họ nhóm con của $$G$$ là một nhóm con của $$G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phần tử $$e_G$$ thuộc mọi nhóm con nên thuộc giao. Nếu $$x,y$$ thuộc giao thì $$xy^{-1}$$ thuộc từng nhóm con, do đó cũng thuộc giao. Áp dụng tiêu chuẩn (3). Với họ rỗng, giao xét trong $$G$$ là chính $$G$$.

</details>

## 6. Ảnh, nghịch ảnh và hạt nhân {#images-and-kernels}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ảnh và nghịch ảnh của nhóm con)</p>

Cho đồng cấu nhóm $$f\colon G\to H$$. Nếu $$A\le G$$ thì $$f(A)\le H$$. Nếu $$B\le H$$ thì $$f^{-1}(B)\le G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$e_G\in A$$ và $$f(e_G)=e_H$$, tập $$f(A)$$ khác rỗng. Nếu $$u,v\in f(A)$$, chọn $$x,y\in A$$ sao cho $$u=f(x)$$ và $$v=f(y)$$. Khi đó

$$
uv^{-1}=f(x)f(y)^{-1}=f(xy^{-1})\in f(A),
$$

vì $$xy^{-1}\in A$$. Tiêu chuẩn nhóm con cho $$f(A)\le H$$.

Với nghịch ảnh, ta có $$e_G\in f^{-1}(B)$$ vì $$e_H\in B$$. Nếu $$x,y\in f^{-1}(B)$$ thì $$f(x),f(y)\in B$$, nên $$f(xy^{-1})=f(x)f(y)^{-1}\in B$$. Vậy $$xy^{-1}\in f^{-1}(B)$$ và $$f^{-1}(B)\le G$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ảnh và hạt nhân của một đồng cấu)</p>

Cho đồng cấu nhóm $$f\colon G\to H$$. **Ảnh** (image) là tập các giá trị của $$f$$ trong $$H$$, còn **hạt nhân** (kernel) là nghịch ảnh (preimage) của tập đơn phần tử $$\{e_H\}$$.

$$
\begin{aligned}
\operatorname{Im}(f)&=f(G)=\{y\in H\mid \exists x\in G,\ f(x)=y\},\\
\ker f&=f^{-1}(\{e_H\})=\{x\in G\mid f(x)=e_H\}.
\end{aligned}
$$

Theo định lý về ảnh và nghịch ảnh, $$\operatorname{Im}(f)\le H$$ và $$\ker f\le G$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hạt nhân và tính đơn ánh)</p>

Với mọi đồng cấu nhóm $$f\colon G\to H$$ và mọi $$x,y\in G$$,

$$
f(x)=f(y)\quad\Longleftrightarrow\quad y^{-1}x\in\ker f.
$$

Do đó $$f$$ đơn ánh khi và chỉ khi $$\ker f=\{e_G\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ta có $$f(y^{-1}x)=f(y)^{-1}f(x)$$. Tích này bằng $$e_H$$ đúng khi $$f(x)=f(y)$$, bằng cách nhân bên trái với $$f(y)$$. Điều đó chứng minh mệnh đề tương đương.

Nếu $$f$$ đơn ánh và $$x\in\ker f$$ thì $$f(x)=e_H=f(e_G)$$, nên $$x=e_G$$. Ngược lại, nếu $$\ker f=\{e_G\}$$ và $$f(x)=f(y)$$ thì $$y^{-1}x=e_G$$, nên $$x=y$$.

</details>

## 7. Nhóm sinh, nhóm tích và tổng trực tiếp {#generated-subgroups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm con sinh bởi một tập)</p>

Cho $$A\subseteq G$$. **Nhóm con sinh bởi** (subgroup generated by) $$A$$ là giao của mọi nhóm con của $$G$$ chứa $$A$$.

$$
\langle A\rangle=\bigcap_{\substack{H\le G\\ A\subseteq H}}H.
$$

Ta gọi $$A$$ là **tập sinh** (generating set) của $$G$$ nếu $$\langle A\rangle=G$$. Nhóm $$G$$ gọi là **hữu hạn sinh** (finitely generated) nếu tồn tại tập sinh hữu hạn. Ta gọi $$G$$ là **nhóm tuần hoàn** (cyclic group) nếu $$\exists g\in G,\ G=\langle\{g\}\rangle=:\langle g\rangle$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mô tả nhóm sinh bằng tích hữu hạn)</p>

Với $$A^{-1}=\{a^{-1}\mid a\in A\}$$, ta có

$$
\langle A\rangle
=\{a_1\cdots a_r\mid r\in\mathbb Z_{\ge 0},\ a_i\in A\cup A^{-1}\text{ với }1\le i\le r\}.
$$

Tích rỗng ứng với $$r=0$$ bằng $$e_G$$. Đặc biệt, $$\langle\varnothing\rangle=\{e_G\}$$ và $$\langle g\rangle=\{g^k\mid k\in\mathbb Z\}$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Gọi $$W$$ là tập tích ở vế phải. Ta có $$e_G\in W$$ và $$A\subseteq W$$. Ghép hai dãy thừa số cho thấy $$W$$ đóng đối với phép nhân. Nghịch đảo của $$a_1\cdots a_r$$ là $$a_r^{-1}\cdots a_1^{-1}$$, trong đó từng thừa số vẫn thuộc $$A\cup A^{-1}$$. Do đó $$W\le G$$. Mọi nhóm con chứa $$A$$ đều chứa $$A^{-1}$$ và mọi tích như trên, nên $$W$$ nằm trong từng nhóm con ấy. Suy ra $$W=\langle A\rangle$$. Nếu $$A=\{g\}$$, mọi tích rút gọn thành một lũy thừa nguyên của $$g$$, và mọi lũy thừa nguyên đều thu được.

</details>
**Nhận xét 3 (Tính chất của tập sinh)**

Nếu $$A\subseteq B$$ thì $$\langle A\rangle\subseteq\langle B\rangle$$. Một họ $$(a_i)_{i\in I}$$ sinh cùng nhóm con với tập các giá trị $$\{a_i\mid i\in I\}$$. Nếu hai đồng cấu bằng nhau trên một tập sinh của $$G$$, chúng bằng nhau trên $$G$$ vì chúng bảo toàn tích và nghịch đảo. Cũng với lý do đó, mọi đồng cấu $$f\colon G\to L$$ thỏa $$f(\langle A\rangle)=\langle f(A)\rangle$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm tích)</p>

Cho họ nhóm $$(G_i)_{i\in I}$$ khác rỗng với phần tử trung hòa $$e_i$$ trong từng nhóm. **Nhóm tích** (direct product) $$P=\prod_{i\in I}G_i$$ có luật hợp thành trong, phần tử trung hòa và nghịch đảo xác định theo từng tọa độ.

$$
(x_i)_{i\in I}(y_i)_{i\in I}=(x_i y_i)_{i\in I},
\qquad e_P=(e_i)_{i\in I},
\qquad (x_i)_{i\in I}^{-1}=(x_i^{-1})_{i\in I}.
$$

Tính kết hợp và hai đẳng thức trung hòa, nghịch đảo đều kiểm tra theo tọa độ.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất phổ dụng (universal property) của nhóm tích)</p>

Các phép chiếu $$p_i\colon P\to G_i$$, $$p_i((x_j)_{j\in I})=x_i$$, là đồng cấu toàn ánh. Với mỗi nhóm $$L$$, phép gán dưới đây là song ánh.

$$
\operatorname{Hom}(L,P)\longrightarrow
\prod_{i\in I}\operatorname{Hom}(L,G_i),
\qquad f\longmapsto(p_i\circ f)_{i\in I}.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép chiếu bảo toàn tích theo định nghĩa và đạt mọi giá trị trong $$G_i$$ bằng cách lấy các tọa độ còn lại bằng phần tử trung hòa. Hạt nhân của $$p_i$$ gồm các bộ có tọa độ thứ $$i$$ bằng $$e_i$$. Cho họ đồng cấu $$f_i\colon L\to G_i$$. Đặt $$f(u)=(f_i(u))_{i\in I}$$. Khi đó $$f(uv)=(f_i(u)f_i(v))_{i\in I}=f(u)f(v)$$ và $$p_i\circ f=f_i$$. Mọi ánh xạ thỏa các đẳng thức này có cùng từng tọa độ, nên $$f$$ duy nhất.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tổng trực tiếp của các nhóm abel)</p>

Với họ nhóm abel $$(G_i,+)_{i\in I}$$, **giá** (support) của $$x=(x_i)_{i\in I}$$ là $$\operatorname{supp}(x)=\{i\in I\mid x_i\ne 0_i\}$$. **Tổng trực tiếp** (direct sum) là nhóm con

$$
D=\bigoplus_{i\in I}G_i=\left\{x\in\prod_{i\in I}G_i\mid \operatorname{supp}(x)\text{ hữu hạn}\right\}.
$$

Ký hiệu $$j_i\colon G_i\to D$$ cho đồng cấu đơn ánh đặt phần tử vào tọa độ $$i$$ và đặt $$0$$ ở các tọa độ khác.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất phổ dụng của tổng trực tiếp)</p>

Nhóm $$D$$ được sinh bởi $$\bigcup_{i\in I}j_i(G_i)$$. Với mọi nhóm abel $$L$$, phép gán dưới đây là một đẳng cấu nhóm abel, với phép cộng đồng cấu theo từng giá trị.

$$
\operatorname{Hom}(D,L)\longrightarrow
\prod_{i\in I}\operatorname{Hom}(G_i,L),\qquad
f\longmapsto(f\circ j_i)_{i\in I}.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$\operatorname{supp}(x-y)\subseteq\operatorname{supp}(x)\cup\operatorname{supp}(y)$$, tập $$D$$ chứa $$0$$ và đóng đối với phép lấy hiệu. Mỗi $$x\in D$$ có biểu diễn hữu hạn

$$
x=\sum_{i\in\operatorname{supp}(x)}j_i(x_i).
$$

Cho các đồng cấu $$f_i\colon G_i\to L$$. Đặt $$f(x)=\sum_{i\in\operatorname{supp}(x)}f_i(x_i)$$. Khi tính $$f(x+y)$$, có thể lấy tổng trên hợp hai giá vì mỗi $$f_i(0_i)=0_L$$. Tính cộng của từng $$f_i$$ và tính giao hoán trong $$L$$ cho $$f(x+y)=f(x)+f(y)$$. Ta có $$f\circ j_i=f_i$$, còn biểu diễn hữu hạn của $$x$$ bắt buộc $$f$$ nhận đúng giá trị đã cho. Phép lấy họ hạn chế bảo toàn phép cộng vì $$(f+g)\circ j_i=f\circ j_i+g\circ j_i$$.

</details>
**Nhận xét 4 (Tổng trực tiếp hữu hạn)**

Khi $$I$$ hữu hạn và các nhóm $$G_i$$ là abel, mọi bộ tọa độ đều có giá hữu hạn. Do đó $$\bigoplus_{i\in I}G_i=\prod_{i\in I}G_i$$ với cùng một phép toán.

## 8. Cấp của phần tử và nhóm tuần hoàn {#element-orders}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Cấp của phần tử) (order of an element)</p>

Với $$g\in G$$, xét đồng cấu $$\theta_g\colon(\mathbb Z,+)\to G$$, $$\theta_g(k)=g^k$$. Phần tử $$g$$ có **cấp hữu hạn** (finite order) nếu $$\exists n\ge1,\ g^n=e_G$$. Cấp của $$g$$ là số nguyên dương nhỏ nhất thỏa đẳng thức ấy. Nếu không tồn tại số nguyên dương như vậy, $$g$$ có **cấp vô hạn** (infinite order), ký hiệu $$\operatorname{ord}(g)=\infty$$.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hạt nhân của ánh xạ lũy thừa và cấp)</p>

Nếu $$\operatorname{ord}(g)=n<\infty$$ thì $$\ker\theta_g=n\mathbb Z$$ và $$\langle g\rangle=\{e_G,g,\ldots,g^{n-1}\}$$ gồm đúng $$n$$ phần tử. Nếu $$\operatorname{ord}(g)=\infty$$ thì $$\ker\theta_g=\{0\}$$ và $$\theta_g$$ là đẳng cấu từ $$\mathbb Z$$ lên $$\langle g\rangle$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong trường hợp hữu hạn, viết $$k=qn+r$$ với $$0\le r<n$$. Khi đó $$g^k=(g^n)^qg^r=g^r$$. Theo tính nhỏ nhất của $$n$$, $$g^r=e_G$$ chỉ khi $$r=0$$. Vậy $$g^k=e_G$$ đúng khi $$n\mid k$$. Tương tự, $$g^i=g^j$$ đúng khi $$n\mid(i-j)$$, nên các lũy thừa với số mũ từ $$0$$ đến $$n-1$$ phân biệt. Trong trường hợp vô hạn, nếu $$g^k=e_G$$ với $$k<0$$ thì $$g^{-k}=e_G$$, mâu thuẫn. Do đó hạt nhân là $$\{0\}$$ và $$\theta_g$$ đơn ánh. Ảnh của $$\theta_g$$ luôn là $$\langle g\rangle$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cấp của lũy thừa, tích và ảnh qua đồng cấu)</p>

Cho $$g,u,v\in G$$ và đồng cấu $$f\colon G\to L$$.

1. Nếu $$\operatorname{ord}(g)=n<\infty$$ thì $$\operatorname{ord}(g^k)=n/\gcd(n,k)$$ với mọi $$k\in\mathbb Z$$. Nếu $$g$$ có cấp vô hạn thì $$g^k$$ có cấp vô hạn với $$k\ne0$$.
2. Nếu $$uv=vu$$ và $$u,v$$ có cấp hữu hạn nguyên tố cùng nhau $$m,n$$ thì $$\operatorname{ord}(uv)=mn$$.
3. Nếu $$g$$ có cấp hữu hạn thì $$\operatorname{ord}(f(g))\mid\operatorname{ord}(g)$$. Nếu $$f$$ đơn ánh thì $$\operatorname{ord}(f(g))=\operatorname{ord}(g)$$, kể cả cấp vô hạn.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**(1)** Đặt $$d=\gcd(n,k)$$, $$n=dn_0$$, $$k=dk_0$$. Với $$r\ge1$$,

$$
(g^k)^r=e_G\ \Longleftrightarrow\ n\mid kr
\ \Longleftrightarrow\ n_0\mid k_0r
\ \Longleftrightarrow\ n_0\mid r.
$$

Bước cuối dùng $$\gcd(n_0,k_0)=1$$. Số $$r$$ dương nhỏ nhất là $$n_0$$. Nếu $$g$$ có cấp vô hạn và $$k\ne0$$, thì $$kr$$ khác $$0$$ với mọi $$r>0$$, nên $$(g^k)^r\ne e_G$$.

**(2)** Do $$uv=vu$$, ta có $$(uv)^r=u^rv^r$$ với $$r\ge1$$. Đặc biệt, $$(uv)^{mn}=e_G$$. Nếu $$(uv)^r=e_G$$ thì nâng đẳng thức này lên lũy thừa $$n$$ cho $$u^{rn}=e_G$$, tức $$m\mid rn$$. Vì $$\gcd(m,n)=1$$, suy ra $$m\mid r$$. Nâng lên lũy thừa $$m$$ cho $$n\mid r$$ theo cùng lập luận. Vậy $$mn\mid r$$, nên cấp bằng $$mn$$.

**(3)** Vì $$f(g)^r=f(g^r)$$, nếu $$g^n=e_G$$ thì $$f(g)^n=e_L$$. Nếu $$f$$ đơn ánh, $$f(g)^r=e_L$$ còn kéo theo $$g^r=e_G$$, nên hai phần tử có cùng tập số mũ cho phần tử trung hòa.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phần tử sinh và nhóm con của nhóm tuần hoàn)</p>

Cho $$G=\langle g\rangle$$. Nếu $$g$$ có cấp vô hạn thì các phần tử sinh của $$G$$ là $$g,g^{-1}$$, và các nhóm con là $$\langle g^d\rangle$$ với duy nhất một $$d\in\mathbb Z_{\ge0}$$. Nếu $$g$$ có cấp hữu hạn $$n$$ thì

$$
\begin{gathered}
\langle g^k\rangle=G\ \Longleftrightarrow\ \gcd(k,n)=1,\\
\{H\mid H\le G\}=\{\langle g^d\rangle\mid d\ge1,\ d\mid n\},
\qquad \lvert\langle g^d\rangle\rvert=n/d.
\end{gathered}
$$

Do đó $$G$$ có đúng $$\varphi(n)=\lvert\{0\le k<n\mid \gcd(k,n)=1\}\rvert$$ phần tử sinh và với mỗi ước dương của $$n$$, có đúng một nhóm con có cấp bằng ước đó.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$H\le G$$ và lấy nghịch ảnh $$M=\theta_g^{-1}(H)\le\mathbb Z$$. Nếu $$M=\{0\}$$, đặt $$d=0$$. Nếu $$M\ne\{0\}$$, nó chứa một số nguyên dương. Lấy số dương nhỏ nhất $$d\in M$$. Với mỗi $$k\in M$$, phép chia $$k=qd+r$$, $$0\le r<d$$, cho $$r=k-qd\in M$$, nên $$r=0$$. Vì mọi bội của $$d$$ thuộc $$M$$, ta được $$M=d\mathbb Z$$ với $$d$$ duy nhất.

Vì $$\theta_g$$ toàn ánh lên $$G$$, ta có $$H=\theta_g(M)=\langle g^d\rangle$$. Trong trường hợp vô hạn, $$\theta_g$$ đơn ánh nên các giá trị $$d$$ cho các nhóm con phân biệt và $$k\mathbb Z=\mathbb Z$$ đúng khi $$k=\pm1$$. Trong trường hợp hữu hạn, $$n\mathbb Z=\ker\theta_g\subseteq M$$, nên $$d\ge1$$ và $$d\mid n$$. Ngược lại, với mỗi $$d\mid n$$, nghịch ảnh của $$\langle g^d\rangle$$ đúng là $$d\mathbb Z$$ vì $$g^k=g^{dj}$$ kéo theo $$n\mid(k-dj)$$, từ đó $$d\mid k$$. Công thức cấp của lũy thừa cho $$\operatorname{ord}(g^d)=n/d$$ và $$\operatorname{ord}(g^k)=n$$ đúng khi $$\gcd(k,n)=1$$.

</details>
## 9. Lớp kề theo nhóm con và chỉ số {#cosets-and-index}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lớp kề trái, lớp kề phải và chỉ số)</p>

Cho $$H\le G$$ và $$x\in G$$. **Lớp kề trái** (left coset) là $$xH$$, còn **lớp kề phải** (right coset) là $$Hx$$.

$$
xH=\{xh\mid h\in H\},\qquad Hx=\{hx\mid h\in H\}.
$$

Ký hiệu $$G/H=\{xH\mid x\in G\}$$ cho tập lớp kề trái và $$H\backslash G=\{Hx\mid x\in G\}$$ cho tập lớp kề phải. **Chỉ số** (index) là $$[G:H]=\lvert G/H\rvert$$.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các phân hoạch thành lớp kề)</p>

Hai điều kiện sau xác định các quan hệ tương đương trên $$G$$. Mỗi lớp kề có cùng lực lượng với $$H$$. Hai tập lớp kề có cùng lực lượng qua song ánh $$xH\mapsto Hx^{-1}$$.

$$
xH=yH\ \Longleftrightarrow\ x^{-1}y\in H,\qquad
Hx=Hy\ \Longleftrightarrow\ yx^{-1}\in H.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với lớp kề trái, $$x^{-1}y\in H$$ đúng khi $$y=xh$$ với $$h\in H$$. Khi đó $$yH=xhH=xH$$ vì phép nhân bên trái với $$h$$ hoán vị các phần tử của $$H$$. Chiều ngược lại theo từ $$y\in yH$$. Tương tự, $$yx^{-1}\in H$$ đúng khi $$y=hx$$ và khi đó $$Hy=Hhx=Hx$$. Đẳng thức giữa các lớp kề là một quan hệ tương đương. Phép nhân với $$x$$ theo phía thích hợp là song ánh từ $$H$$ lên lớp kề tương ứng. Lấy nghịch đảo từng phần tử trong $$xH$$ cho tập $$Hx^{-1}$$. Lấy nghịch đảo lần nữa trả lại $$xH$$, chứng minh song ánh.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức nhân chỉ số)</p>

Nếu $$K\le H\le G$$ thì $$G/K$$ và $$(G/H)\times(H/K)$$ cùng lực lượng. Đặc biệt, $$[G:K]$$ hữu hạn đúng khi $$[G:H]$$ và $$[H:K]$$ đều hữu hạn, và khi ấy

$$
[G:K]=[G:H]\,[H:K].
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Chọn tập $$R$$ gồm một đại diện cho mỗi lớp kề trái của $$H$$ trong $$G$$, và tập $$S$$ gồm một đại diện cho mỗi lớp kề trái của $$K$$ trong $$H$$. Xét $$R\times S\to G/K$$, $$(r,s)\mapsto rsK$$. Với $$x\in G$$, chọn $$r\in R$$ sao cho $$xH=rH$$. Khi ấy $$r^{-1}x\in H$$, nên có $$s\in S$$ sao cho $$r^{-1}xK=sK$$. Suy ra $$xK=rsK$$, cho tính toàn ánh. Nếu $$rsK=r's'K$$ thì hai lớp này nằm trong $$rH$$ và $$r'H$$ tương ứng, nên $$rH=r'H$$, rồi $$r=r'$$. Khử $$r$$ bên trái được $$sK=s'K$$, tức $$s=s'$$. Do đó ánh xạ là song ánh.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Lagrange) (Lagrange’s theorem)</p>

Cho $$G$$ hữu hạn và $$H\le G$$. Khi đó $$\lvert G\rvert=[G:H]\lvert H\rvert$$. Với mọi $$g\in G$$, ta có $$\operatorname{ord}(g)\mid\lvert G\rvert$$ và $$g^{\lvert G\rvert}=e_G$$. Nếu $$\lvert G\rvert$$ là số nguyên tố, mỗi phần tử khác $$e_G$$ sinh ra $$G$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$K=\{e_G\}$$ trong công thức nhân chỉ số. Ta được $$[G:K]=\lvert G\rvert$$ và $$[H:K]=\lvert H\rvert$$. Áp dụng cho $$H=\langle g\rangle$$ và dùng $$\lvert\langle g\rangle\rvert=\operatorname{ord}(g)$$ cho hai kết luận về $$g$$. Với $$\lvert G\rvert=p$$ nguyên tố và $$g\ne e_G$$, cấp của $$g$$ lớn hơn $$1$$ và chia $$p$$. Do đó $$\lvert\langle g\rangle\rvert=p$$, tức $$\langle g\rangle=G$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Lực lượng của ảnh và hạt nhân)</p>

Nếu $$G$$ hữu hạn và $$f\colon G\to L$$ là đồng cấu thì $$\lvert G\rvert=\lvert\ker f\rvert\,\lvert\operatorname{Im}(f)\rvert$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$N=\ker f$$. Nếu $$y=f(x)$$ thì $$f^{-1}(\{y\})=xN$$ vì $$f(z)=f(x)$$ đúng khi $$x^{-1}z\in N$$. Do đó các lớp kề trái của $$N$$ tương ứng song ánh với các phần tử của $$\operatorname{Im}(f)$$. Áp dụng công thức Lagrange cho $$N$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Số mũ của nhóm hữu hạn)</p>

**Số mũ** (exponent) của nhóm hữu hạn $$G$$ là $$m=\operatorname{lcm}\{\operatorname{ord}(x)\mid x\in G\}$$. Vì $$x^k=e_G$$ đúng khi $$\operatorname{ord}(x)\mid k$$, ta cũng có

$$
m=\min\{k\ge1\mid \forall x\in G,\ x^k=e_G\}.
$$

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Số mũ của nhóm abel hữu hạn)</p>

Nếu $$G$$ là nhóm abel hữu hạn có số mũ $$m$$ thì tồn tại $$x\in G$$ có cấp $$m$$. Hơn nữa $$m\mid\lvert G\rvert$$, và $$m=\lvert G\rvert$$ đúng khi $$G$$ là nhóm tuần hoàn.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$m=1$$, lấy $$x=e_G$$. Nếu $$m>1$$, viết $$m=p_1^{a_1}\cdots p_r^{a_r}$$ với các số nguyên tố phân biệt $$p_i$$. Theo định nghĩa bội chung nhỏ nhất, với mỗi $$i$$ có một $$x_i$$ có cấp $$p_i^{a_i}b_i$$, trong đó $$p_i\nmid b_i$$. Đặt $$y_i=x_i^{b_i}$$. Công thức cấp của lũy thừa cho $$\operatorname{ord}(y_i)=p_i^{a_i}$$. Các $$y_i$$ giao hoán và có cấp đôi một nguyên tố cùng nhau. Lặp lại công thức cấp của tích cho $$x=y_1\cdots y_r$$ có cấp $$m$$.

Theo Lagrange, mọi cấp chia $$\lvert G\rvert$$, nên $$m$$ cũng chia $$\lvert G\rvert$$. Nếu $$m=\lvert G\rvert$$ thì $$\langle x\rangle=G$$. Chiều ngược lại, phần tử sinh của một nhóm tuần hoàn có cấp $$\lvert G\rvert$$, nên $$m=\lvert G\rvert$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tiêu chuẩn nhận biết nhóm tuần hoàn hữu hạn)</p>

Cho $$G$$ là nhóm abel hữu hạn. Nếu với mỗi ước dương $$d$$ của $$\lvert G\rvert$$, tập $$\{x\in G\mid x^d=e_G\}$$ có nhiều nhất $$d$$ phần tử, thì $$G$$ là nhóm tuần hoàn.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$d=m$$ bằng số mũ của $$G$$. Đây là ước dương của $$\lvert G\rvert$$ và mọi $$x\in G$$ thỏa $$x^m=e_G$$. Giả thiết cho $$\lvert G\rvert\le m$$. Vì $$m\mid\lvert G\rvert$$ nên $$m=\lvert G\rvert$$, và mệnh đề trên cho $$G$$ là nhóm tuần hoàn.

</details>
## 10. Tác động của nhóm lên một tập {#group-actions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tác động bên trái và bên phải)</p>

Cho nhóm $$G$$ và tập $$X$$. **Tác động bên trái** (left action) là ánh xạ $$G\times X\to X$$, $$(g,x)\mapsto g\cdot x$$, thỏa hai điều kiện với mọi $$g,h\in G$$ và $$x\in X$$.

$$
e_G\cdot x=x,\qquad (gh)\cdot x=g\cdot(h\cdot x).
$$

Một **tác động bên phải** (right action) là ánh xạ $$X\times G\to X$$, $$(x,g)\mapsto x\cdot g$$, thỏa

$$
x\cdot e_G=x,\qquad x\cdot(gh)=(x\cdot g)\cdot h.
$$

</div>
**Nhận xét 5 (Đổi phía tác động)**

Một tác động phải cho tác động trái $$g\triangleright x=x\cdot g^{-1}$$. Thật vậy, $$(gh)\triangleright x=x\cdot(h^{-1}g^{-1})=(x\cdot h^{-1})\cdot g^{-1}=g\triangleright(h\triangleright x)$$, và $$e_G\triangleright x=x$$. Áp dụng lại phép lấy nghịch đảo cho công thức chuyển ngược.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tác động và đồng cấu vào nhóm hoán vị)</p>

Ký hiệu $$\operatorname{Sym}(X)$$ cho nhóm các song ánh từ $$X$$ lên $$X$$ với phép hợp thành. Các tác động trái của $$G$$ lên $$X$$ tương ứng song ánh với các đồng cấu $$\rho\colon G\to\operatorname{Sym}(X)$$ qua công thức

$$
\rho(g)(x)=g\cdot x,\qquad
\ker\rho=\{g\in G\mid \forall x\in X,\ g\cdot x=x\}.
$$

Tác động gọi là **trung thành** (faithful) nếu $$\ker\rho=\{e_G\}$$, tương đương với $$\rho$$ đơn ánh.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với từng $$g$$, ánh xạ $$x\mapsto g\cdot x$$ có ánh xạ ngược $$x\mapsto g^{-1}\cdot x$$ vì hai hợp thành đều là tác động của $$e_G$$. Điều kiện tác động cho $$\rho(gh)(x)=\rho(g)(\rho(h)(x))$$. Ngược lại, nếu cho $$\rho$$ là đồng cấu, công thức $$g\cdot x=\rho(g)(x)$$ thỏa cả hai điều kiện của tác động trái. Hai phép dựng là nghịch đảo của nhau. Hạt nhân gồm đúng các $$g$$ thỏa $$\rho(g)=\operatorname{id}_X$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Quỹ đạo, tính bắc cầu, nhóm ổn định và điểm bất động)</p>

Cho $$G$$ tác động bên trái lên $$X$$. Với $$x\in X$$, **quỹ đạo** (orbit) của $$x$$ là $$Gx$$, và **nhóm ổn định** (stabilizer) của $$x$$ là $$G_x$$.

$$
Gx=\{g\cdot x\mid g\in G\},\qquad G_x=\{g\in G\mid g\cdot x=x\}.
$$

Với $$X\ne\varnothing$$, tác động gọi là **bắc cầu** (transitive) nếu $$\forall x,y\in X,\ \exists g\in G,\ y=g\cdot x$$. Với $$g\in G$$, đặt $$\operatorname{Fix}_X(g)=\{x\in X\mid g\cdot x=x\}$$. Điểm $$x$$ **bất động dưới toàn bộ nhóm** nếu $$x\in\bigcap_{g\in G}\operatorname{Fix}_X(g)$$.

</div>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phân hoạch quỹ đạo và nhóm ổn định)</p>

Các quỹ đạo phân hoạch $$X$$. Với mọi $$x\in X$$, ta có $$G_x\le G$$ và

$$
G_{g\cdot x}=gG_xg^{-1},\qquad
\ker\rho=\bigcap_{x\in X}G_x,\qquad
Gx=\{x\}\ \Longleftrightarrow\ G_x=G.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Quan hệ $$x\sim y$$ khi $$\exists g,\ y=g\cdot x$$ phản xạ nhờ $$e_G$$, đối xứng nhờ $$g^{-1}$$ và bắc cầu nhờ phép nhân trong $$G$$. Các lớp tương đương đúng là các quỹ đạo. Mỗi quỹ đạo bất biến vì nếu $$y=h\cdot x$$ thì $$g\cdot y=(gh)\cdot x$$ vẫn thuộc quỹ đạo của $$x$$. Tác động bắc cầu đúng khi có một quỹ đạo.

Ta có $$e_G\in G_x$$. Nếu $$a,b\in G_x$$ thì $$b^{-1}\cdot x=x$$ và $$(ab^{-1})\cdot x=a\cdot x=x$$, nên $$G_x$$ là nhóm con. Điều kiện $$h\cdot(g\cdot x)=g\cdot x$$ tương đương với $$(g^{-1}hg)\cdot x=x$$, cho công thức liên hợp. Một phần tử thuộc $$\ker\rho$$ đúng khi nó ổn định mọi điểm. Cuối cùng, $$Gx=\{x\}$$ đúng khi mọi phần tử $$g\in G$$ đều ổn định $$x$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Lớp liên hợp, nhóm con tâm hóa, tâm và nhóm chuẩn hóa)</p>

Công thức $$g\cdot x=gxg^{-1}$$ cho tác động **liên hợp** (conjugation) của $$G$$ lên chính nó. Quỹ đạo là **lớp liên hợp** (conjugacy class) $$\operatorname{Cl}_G(x)$$, còn nhóm ổn định là **nhóm con tâm hóa** (centralizer) $$C_G(x)$$. **Tâm** (center) $$Z(G)$$ là tập điểm bất động (fixed point) dưới toàn bộ tác động.

$$
\begin{aligned}
\operatorname{Cl}_G(x)&=\{gxg^{-1}\mid g\in G\},\\
C_G(x)&=\{g\in G\mid gx=xg\},\\
Z(G)&=\{x\in G\mid \forall g\in G,\ gx=xg\}
=\bigcap_{x\in G}C_G(x).
\end{aligned}
$$

Liên hợp cũng cho một tác động lên tập các nhóm con của $$G$$ qua $$g\cdot H=gHg^{-1}$$. **Nhóm chuẩn hóa** (normalizer) của $$H$$ trong $$G$$ là nhóm ổn định

$$
N_G(H)=\{g\in G\mid gHg^{-1}=H\},\qquad H\le N_G(H)\le G.
$$

</div>

Điều kiện tác động theo từ $$(gh)x(gh)^{-1}=g(hxh^{-1})g^{-1}$$. Cố định $$x$$ tương đương với $$gx=xg$$. Phép liên hợp với $$g$$ bảo toàn tích và có phép ngược là liên hợp với $$g^{-1}$$, nên gửi mỗi nhóm con đến một nhóm con. Đẳng thức hợp thành vẫn đúng trên các nhóm con. Tâm là nhóm abel vì hai phần tử trong tâm luôn giao hoán, và $$Z(G)=G$$ đúng khi $$G$$ abel. Vì $$hHh^{-1}=H$$ với $$h\in H$$, ta có $$H\le N_G(H)$$.

**Ví dụ 6 (Tác động trên bộ có thứ tự và trên hàm)**

Nếu $$G$$ tác động lên $$X$$, công thức $$g\cdot(x_1,\ldots,x_r)=(g\cdot x_1,\ldots,g\cdot x_r)$$ cho tác động lên $$X^r$$. Vì mỗi $$g$$ tác động bằng một song ánh, các tọa độ đôi một phân biệt vẫn phân biệt sau tác động. Với $$\lvert X\rvert\ge r\ge1$$, tác động gọi là **bắc cầu bậc** $$r$$ nếu tác động trên các bộ có $$r$$ tọa độ đôi một phân biệt là bắc cầu.

Với tập giá trị $$Y$$, nhóm $$G$$ còn tác động lên tập hàm $$Y^X$$ theo $$(g\cdot f)(x)=f(g^{-1}\cdot x)$$. Thật vậy, $$\bigl(g\cdot(h\cdot f)\bigr)(x)=f(h^{-1}g^{-1}\cdot x)=\bigl((gh)\cdot f\bigr)(x)$$. Nếu $$f$$ là một cách tô màu các điểm trong $$X$$, công thức này chuyển màu tại $$x$$ sang điểm $$g\cdot x$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý quỹ đạo–ổn định) (orbit–stabilizer theorem)</p>

Cho $$G$$ tác động lên $$X$$ và $$x\in X$$. Phép gán $$gG_x\mapsto g\cdot x$$ là song ánh từ tập lớp kề trái $$G/G_x$$ lên $$Gx$$. Nghịch ảnh của $$y=g\cdot x$$ qua ánh xạ $$G\to X$$, $$h\mapsto h\cdot x$$, là lớp kề trái $$gG_x$$. Do đó

$$
\lvert Gx\rvert=[G:G_x],\qquad
\lvert Gx\rvert=\frac{\lvert G\rvert}{\lvert G_x\rvert}\quad (G\text{ hữu hạn}).
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì tác động bởi $$g^{-1}$$ là một song ánh,

$$
h\cdot x=g\cdot x
\ \Longleftrightarrow\ (g^{-1}h)\cdot x=x
\ \Longleftrightarrow\ g^{-1}h\in G_x
\ \Longleftrightarrow\ hG_x=gG_x.
$$

Điều này chứng minh ánh xạ trên lớp kề xác định tốt và đơn ánh, đồng thời mô tả nghịch ảnh. Mọi phần tử của quỹ đạo có dạng $$g\cdot x$$, nên ánh xạ toàn ánh. Công thức khi $$G$$ hữu hạn theo từ định lý Lagrange.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Phương trình lớp (class equation) và tâm của nhóm hữu hạn cấp lũy thừa nguyên tố)</p>

Nếu $$X$$ hữu hạn và $$R$$ chứa đúng một đại diện của mỗi quỹ đạo thì

$$
\lvert X\rvert=\sum_{x\in R}[G:G_x].
$$

Với tác động liên hợp của nhóm hữu hạn $$G$$ lên chính nó, lấy $$R_0$$ gồm một đại diện của mỗi lớp có nhiều hơn một phần tử. Khi đó

$$
\lvert G\rvert=\lvert Z(G)\rvert+\sum_{x\in R_0}[G:C_G(x)].
$$

Nếu $$\lvert G\rvert=p^a$$ với $$p$$ nguyên tố và $$a\ge1$$ thì $$p\mid\lvert Z(G)\rvert$$. Đặc biệt, tâm có ít nhất $$p$$ phần tử.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cộng lực lượng của các quỹ đạo trong phân hoạch rồi dùng định lý quỹ đạo–ổn định. Với tác động liên hợp, các quỹ đạo một phần tử tương ứng đúng với $$Z(G)$$, và $$G_x=C_G(x)$$. Nếu $$\lvert G\rvert=p^a$$, mỗi chỉ số ở tổng thứ hai là ước lớn hơn $$1$$ của $$p^a$$, nên chia hết cho $$p$$. Suy ra $$\lvert Z(G)\rvert\equiv0\pmod p$$. Vì $$e_G\in Z(G)$$, ta có $$\lvert Z(G)\rvert\ge p$$.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bổ đề Burnside) (Burnside’s lemma)</p>

Nếu $$G$$ và $$X$$ hữu hạn, ký hiệu $$X/G$$ cho tập quỹ đạo. Khi đó

$$
\lvert X/G\rvert=\frac{1}{\lvert G\rvert}\sum_{g\in G}\lvert\operatorname{Fix}_X(g)\rvert.
$$

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đếm tập $$F=\{(g,x)\in G\times X\mid g\cdot x=x\}$$ qua hai tọa độ.

$$
\lvert F\rvert=\sum_{g\in G}\lvert\operatorname{Fix}_X(g)\rvert
=\sum_{x\in X}\lvert G_x\rvert.
$$

Theo định lý quỹ đạo–ổn định, các điểm $$x$$ trong cùng một quỹ đạo $$O$$ đều thỏa $$\lvert G_x\rvert=\lvert G\rvert/\lvert O\rvert$$. Vậy mỗi quỹ đạo đóng góp đúng $$\lvert G\rvert$$ vào tổng bên phải. Do đó $$\lvert F\rvert=\lvert G\rvert\lvert X/G\rvert$$, cho công thức.

</details>
## 11. Nhóm con chuẩn tắc và nhóm thương {#normal-subgroups-and-quotients}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm con chuẩn tắc và nhóm đơn (simple group))</p>

Cho $$N\le G$$. Ta gọi $$N$$ là **nhóm con chuẩn tắc** (normal subgroup) của $$G$$, ký hiệu $$N\trianglelefteq G$$, nếu nó bất biến qua liên hợp bởi mọi phần tử của $$G$$. Nhóm $$G$$ gọi là **đơn** nếu $$G\ne\{e_G\}$$ và mọi nhóm con chuẩn tắc của nó đều bằng $$\{e_G\}$$ hoặc $$G$$.

$$
\begin{aligned}
N\trianglelefteq G
&\ \Longleftrightarrow\ \forall g\in G,\ gNg^{-1}=N\\
&\ \Longleftrightarrow\ \forall g\in G,\ gN=Ng\\
&\ \Longleftrightarrow\ N_G(N)=G.
\end{aligned}
$$

</div>

Nhân $$gNg^{-1}=N$$ bên phải với $$g$$ cho $$gN=Ng$$, và nhân lại với $$g^{-1}$$ cho chiều ngược. Nếu chỉ biết $$gNg^{-1}\subseteq N$$ với mọi $$g$$, áp dụng điều kiện cho $$g^{-1}$$ rồi liên hợp với $$g$$ cho bao hàm ngược.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Giao, ảnh, nghịch ảnh và tích của các nhóm con chuẩn tắc)</p>

Giao một họ nhóm con chuẩn tắc của $$G$$ là nhóm con chuẩn tắc của $$G$$. Nếu $$f\colon G\to L$$ là đồng cấu thì

$$
B\trianglelefteq L\ \Longrightarrow\ f^{-1}(B)\trianglelefteq G,
\qquad
N\trianglelefteq G\ \Longrightarrow\ f(N)\trianglelefteq \operatorname{Im}(f).
$$

Nếu $$N_i\trianglelefteq G_i$$ với mọi $$i\in I$$ thì $$\prod_{i\in I}N_i\trianglelefteq\prod_{i\in I}G_i$$. Đặc biệt, $$\ker f\trianglelefteq G$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giao là một nhóm con. Mỗi phép liên hợp là song ánh và gửi từng nhóm con trong họ lên chính nó, nên cũng gửi giao lên chính nó. Với $$x\in f^{-1}(B)$$ và $$g\in G$$, ta có $$f(gxg^{-1})=f(g)f(x)f(g)^{-1}\in B$$, nên nghịch ảnh chuẩn tắc. Với $$f(n)\in f(N)$$ và $$f(g)\in\operatorname{Im}(f)$$, ta có $$f(g)f(n)f(g)^{-1}=f(gng^{-1})\in f(N)$$. Do đó ảnh chuẩn tắc trong $$\operatorname{Im}(f)$$. Trong nhóm tích, liên hợp theo từng tọa độ bảo toàn các $$N_i$$. Cuối cùng, lấy $$B=\{e_L\}$$ cho kết luận về hạt nhân.

</details>
**Ví dụ 7 (Nhận biết nhóm con chuẩn tắc qua hạt nhân)**

Trong nhóm nhân $$\operatorname{GL}_n(\mathbb R)$$ của các ma trận khả nghịch, $$\det(AB)=\det(A)\det(B)$$. Vì vậy nhóm các ma trận định thức $$1$$, ký hiệu $$\operatorname{SL}_n(\mathbb R)$$, chuẩn tắc vì là hạt nhân của đồng cấu định thức.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cấu trúc nhóm thương)</p>

Cho $$N\trianglelefteq G$$. Tập lớp kề $$G/N$$ có duy nhất một cấu trúc nhóm làm cho phép chiếu $$\pi_N\colon G\to G/N$$, $$x\mapsto xN$$, là đồng cấu. Cấu trúc này gọi là **nhóm thương** (quotient group) của $$G$$ theo $$N$$.

$$
(xN)(yN)=(xy)N,\qquad e_{G/N}=N,\qquad (xN)^{-1}=x^{-1}N,
\qquad \ker\pi_N=N.
$$

Phép chiếu $$\pi_N$$ toàn ánh. Nếu $$G$$ abel thì $$G/N$$ abel.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Độc lập với đại diện.** Nếu $$x'N=xN$$ và $$y'N=yN$$, ta viết $$x'=xn_1$$, $$y'=yn_2$$ với $$n_1,n_2\in N$$. Khi đó

$$
x'y'=xn_1yn_2=xy(y^{-1}n_1y)n_2.
$$

Do $$N$$ chuẩn tắc, $$y^{-1}n_1y\in N$$, nên $$x'y'\in xyN$$ và $$x'y'N=xyN$$. Vậy công thức tích xác định một luật hợp thành trong trên $$G/N$$.

**Các tiên đề nhóm.** Hai cách đặt ngoặc cho tích của $$xN,yN,zN$$ lần lượt cho $$((xy)z)N$$ và $$(x(yz))N$$, bằng nhau do tính kết hợp trong $$G$$. Lớp $$e_GN=N$$ trung hòa hai phía. Nhân $$xN$$ với $$x^{-1}N$$ theo mỗi thứ tự đều cho $$N$$.

**Phép chiếu và tính duy nhất.** Mọi lớp kề có một đại diện nên $$\pi_N$$ toàn ánh. Công thức tích cho tính đồng cấu, và $$xN=N$$ đúng khi $$x\in N$$. Mọi luật hợp thành làm cho $$\pi_N$$ là đồng cấu đều buộc $$(xN)(yN)=\pi_N(xy)$$. Nếu $$xy=yx$$ với mọi $$x,y\in G$$ thì hai lớp kề cũng giao hoán theo công thức đó.

</details>
**Nhận xét 6 (Khi nào phép nhân lớp kề xác định tốt?)**

Nếu $$H\le G$$ và công thức $$(xH)(yH)=(xy)H$$ độc lập với đại diện, thì với $$h\in H$$ ta có $$(hH)(yH)=(e_GH)(yH)$$, nên $$hyH=yH$$. Tương đương, $$y^{-1}hy\in H$$ với mọi $$h,y$$. Điều này buộc $$H\trianglelefteq G$$, nên tính chuẩn tắc vừa đủ vừa cần cho phép nhân theo đại diện.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất phổ dụng của nhóm thương)</p>

Cho $$N\trianglelefteq G$$ và đồng cấu $$f\colon G\to L$$. Tồn tại duy nhất đồng cấu $$\bar f\colon G/N\to L$$ sao cho $$f=\bar f\circ\pi_N$$ khi và chỉ khi $$N\subseteq\ker f$$. Khi đó $$\bar f(xN)=f(x)$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$f=\bar f\circ\pi_N$$ thì với $$n\in N$$, ta có $$f(n)=\bar f(N)=e_L$$. Ngược lại, giả sử $$N\subseteq\ker f$$. Nếu $$xN=yN$$ thì $$x^{-1}y\in N$$, nên $$f(x)^{-1}f(y)=e_L$$. Do đó $$\bar f(xN)=f(x)$$ xác định tốt. Hơn nữa

$$
\bar f((xN)(yN))=f(xy)=f(x)f(y)=\bar f(xN)\bar f(yN).
$$

Công thức cho $$f=\bar f\circ\pi_N$$. Vì $$\pi_N$$ toàn ánh, $$\bar f$$ duy nhất.

</details>
<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý đẳng cấu thứ nhất) (first isomorphism theorem)</p>

Với mọi đồng cấu $$f\colon G\to L$$, ánh xạ dưới đây là một đẳng cấu nhóm.

$$
G/\ker f\ \longrightarrow\ \operatorname{Im}(f),\qquad x\ker f\longmapsto f(x).
$$

Nếu $$j\colon\operatorname{Im}(f)\hookrightarrow L$$ là phép bao hàm thì $$f=j\circ\bar f\circ\pi_{\ker f}$$.

</div>
<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$N=\ker f$$ và áp dụng tính chất phổ dụng khi lấy $$\operatorname{Im}(f)$$ làm tập đích của $$f$$. Đồng cấu cảm sinh $$\bar f$$ toàn ánh vì mỗi phần tử của ảnh có dạng $$f(x)$$. Nếu $$\bar f(xN)=e_L$$ thì $$f(x)=e_L$$, nên $$x\in N$$ và $$xN=N$$. Hạt nhân của $$\bar f$$ tầm thường, nên $$\bar f$$ đơn ánh.

</details>
**Ví dụ 8 (Nhóm thương theo tâm và các tự đẳng cấu trong)**

Với nhóm bất kỳ $$G$$, đặt $$c_g(x)=gxg^{-1}$$. Mỗi $$c_g$$ là một tự đẳng cấu và $$c_{gh}=c_g\circ c_h$$. Đồng cấu $$G\to\operatorname{Aut}(G)$$, $$g\mapsto c_g$$, có ảnh là nhóm **tự đẳng cấu trong** (inner automorphism) $$\operatorname{Inn}(G)$$. Ta có $$c_g=\operatorname{id}_G$$ đúng khi $$gx=xg$$ với mọi $$x\in G$$. Hạt nhân là $$Z(G)$$, nên $$G/Z(G)\cong\operatorname{Inn}(G)$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.4 *Lois de composition. Structure de groupe*, tr. 62–69. Chương V, §§ V.1–V.3, tr. 153–167, và §§ V.6–V.7, tr. 184–201. ISBN 978-2-04-016450-8.
