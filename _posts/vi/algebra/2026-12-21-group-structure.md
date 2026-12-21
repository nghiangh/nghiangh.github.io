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

Một luật hợp thành trong kết hợp hai phần tử của một tập và cho kết quả vẫn thuộc tập đó. Tính kết hợp cho phép ghép nhiều phép toán, phần tử trung hòa giữ nguyên kết quả, và phần tử nghịch đảo cho phép đảo ngược một bước. Ba tính chất ấy dẫn đến cấu trúc nhóm. Sau đó, ta xét cách nhận ra nhóm con và cách ánh xạ bảo toàn phép toán dẫn đến ảnh và hạt nhân.

## 1. Luật hợp thành trong và monoid {#binary-operations-and-monoids}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Luật hợp thành trong)</p>

Cho tập $$M$$. Một **luật hợp thành trong** của $$M$$ là một ánh xạ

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

Cho phép toán $$\star\colon M\times M\to M$$. **Tính kết hợp** và **tính giao hoán** lần lượt được xác định bởi

$$
\begin{aligned}
\forall x,y,z\in M,\qquad (x\star y)\star z&=x\star(y\star z),\\
\forall x,y\in M,\qquad x\star y&=y\star x.
\end{aligned}
$$

Phần tử $$e\in M$$ là **phần tử trung hòa** khi và chỉ khi nó đồng thời trung hòa bên trái và bên phải.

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

Cặp $$(\mathbb N,+)$$ là monoid giao hoán với trung hòa $$0$$. Cặp $$(\mathbb N_{>0},\cdot)$$ là monoid giao hoán với trung hòa $$1$$ vì tích của hai số tự nhiên dương vẫn dương. Trên $$\mathcal P(\Omega)$$, phép hợp và phép giao đều cho monoid giao hoán. Phần tử trung hòa lần lượt là $$\varnothing$$ và $$\Omega$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Luật giản ước bên trái và bên phải)</p>

Cho $$a\in M$$. Xét hai ánh xạ $$L_a,R_a\colon M\to M$$ xác định bởi $$L_a(x)=a\star x$$ và $$R_a(x)=x\star a$$.

- $$a$$ **giản ước được bên trái** khi và chỉ khi $$L_a$$ đơn ánh, tức $$\forall x,y\in M,\ a\star x=a\star y\Rightarrow x=y$$.
- $$a$$ **giản ước được bên phải** khi và chỉ khi $$R_a$$ đơn ánh, tức $$\forall x,y\in M,\ x\star a=y\star a\Rightarrow x=y$$.

</div>

**Ví dụ 3 (Một phép toán thất bại luật giản ước)**

Trong $$(\mathbb N,+)$$, đẳng thức $$a+x=a+y$$ cho $$x=y$$. Trong $$(\mathcal P(\Omega),\cup)$$ với $$\Omega\ne\varnothing$$, ta có $$\Omega\cup\varnothing=\Omega\cup\Omega$$ dù $$\varnothing\ne\Omega$$. Do đó $$\Omega$$ không giản ước được đối với phép hợp.

## 2. Phần tử nghịch đảo và cấu trúc nhóm {#inverses-and-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nghịch đảo trái, nghịch đảo phải và phần tử khả nghịch)</p>

Cho monoid $$(M,\cdot)$$ với phần tử trung hòa $$e$$ và cố định $$x\in M$$.

- $$u\in M$$ là **nghịch đảo trái** của $$x$$ khi và chỉ khi $$ux=e$$.
- $$v\in M$$ là **nghịch đảo phải** của $$x$$ khi và chỉ khi $$xv=e$$.
- $$x$$ **khả nghịch** khi và chỉ khi $$\exists y\in M,\ (yx=e)\land(xy=e)$$. Khi đó $$y$$ là nghịch đảo hai phía của $$x$$.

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

Cho luật hợp thành trong $$\cdot\colon G\times G\to G$$. Cặp $$(G,\cdot)$$ là một **nhóm** khi và chỉ khi luật này có tính kết hợp,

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

Cùng một phần tử $$e$$ xuất hiện trong cả điều kiện trung hòa và điều kiện nghịch đảo. Nhóm $$(G,\cdot)$$ là **nhóm Abel** nếu $$\forall x,y\in G,\ xy=yx$$. Trong ký hiệu cộng, nghịch đảo của $$x$$ viết là $$-x$$ và gọi là phần tử đối của $$x$$.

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

**Ví dụ 5 (Nhóm cộng và nhóm nhân)**

Trong $$(\mathbb Z,+)$$, trung hòa là $$0$$ và phần tử đối của $$n$$ là $$-n$$. Trong $$(\mathbb Q\setminus\{0\},\cdot)$$, trung hòa là $$1$$ và nghịch đảo của $$q$$ là $$1/q$$, vẫn là số hữu tỉ khác $$0$$. Cả hai phép toán đều giao hoán. Với $$(\mathbb N,+)$$, số $$1$$ không có phần tử đối trong $$\mathbb N$$, nên monoid này không thành nhóm.

**Ví dụ 6 (Nhóm hoán vị và tính không giao hoán)**

Các song ánh $$X\to X$$ lập thành nhóm $$\operatorname{Sym}(X)$$ với phép hợp thành. Hợp thành hai song ánh vẫn là song ánh, phép hợp thành kết hợp, ánh xạ đồng nhất là phần tử trung hòa, và nghịch đảo của mỗi song ánh vẫn là song ánh trên $$X$$.

Lấy $$X=\{1,2,3\}$$, gọi $$\sigma$$ là hoán vị đổi $$1$$ với $$2$$, và $$\tau$$ là hoán vị đổi $$2$$ với $$3$$. Khi áp dụng ánh xạ bên phải trước, ta có $$(\sigma\circ\tau)(1)=2$$ và $$(\tau\circ\sigma)(1)=3$$. Vì hai hợp thành khác nhau, nhóm này không Abel.

**Ví dụ 7 (Nhóm các tập con với hiệu đối xứng)**

Với $$A,B\subseteq\Omega$$, đặt $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. Phép toán đóng trên $$\mathcal P(\Omega)$$ và giao hoán. Ta có $$A\triangle\varnothing=A$$ và $$A\triangle A=\varnothing$$, nên trung hòa là $$\varnothing$$ và mỗi tập là nghịch đảo của chính nó.

Để chứng minh tính kết hợp, cố định $$x\in\Omega$$ và viết $$\mathbf 1_A(x)=1$$ nếu $$x\in A$$, bằng $$0$$ nếu $$x\notin A$$. Điều kiện $$x\in A\triangle B$$ tương đương với việc $$\mathbf 1_A(x)+\mathbf 1_B(x)$$ lẻ. Do đó $$x$$ thuộc $$(A\triangle B)\triangle C$$ khi và chỉ khi tổng $$\mathbf 1_A(x)+\mathbf 1_B(x)+\mathbf 1_C(x)$$ lẻ. Điều kiện cho $$A\triangle(B\triangle C)$$ cũng như vậy. Hai vế có cùng phần tử, nên phép toán kết hợp và $$\mathcal P(\Omega)$$ là nhóm Abel đối với $$\triangle$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nhóm các ánh xạ với phép nhân theo từng điểm)</p>

Cho một nhóm $$G$$ và tập $$I$$. Tập các ánh xạ $$G^I=\{f\mid f\colon I\to G\}$$ là một nhóm với phép toán $$(fg)(i)=f(i)g(i)$$. Trung hòa là ánh xạ hằng $$i\mapsto e_G$$ và nghịch đảo của $$f$$ trong nhóm này là ánh xạ $$i\mapsto(f(i))^{-1}$$. Nếu $$G$$ Abel thì $$G^I$$ cũng Abel.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép toán đóng do tích $$f(i)g(i)$$ thuộc $$G$$ tại mọi $$i$$. Tính kết hợp theo $$(f(i)g(i))h(i)=f(i)(g(i)h(i))$$. Kiểm tra tại mỗi $$i$$ cho thấy ánh xạ hằng $$e_G$$ là trung hòa và cả hai tích của $$f$$ với nghịch đảo theo từng điểm đều bằng ánh xạ hằng ấy. Nếu tích trong $$G$$ giao hoán thì $$f(i)g(i)=g(i)f(i)$$ tại mọi $$i$$, cho tính giao hoán của $$G^I$$.

</details>

## 3. Đồng cấu và đẳng cấu nhóm {#group-homomorphisms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ánh xạ bảo toàn phép toán và đồng cấu nhóm)</p>

Cho hai phép toán $$\star\colon M\times M\to M$$ và $$\diamond\colon M'\times M'\to M'$$. Ánh xạ $$f\colon M\to M'$$ **bảo toàn phép toán** khi và chỉ khi

$$
\forall x,y\in M,\qquad f(x\star y)=f(x)\diamond f(y).
$$

Khi nguồn và đích đều là nhóm, ánh xạ bảo toàn phép toán gọi là **đồng cấu nhóm**. Khi viết cả hai phép toán theo ký hiệu nhân, điều kiện trở thành $$f(xy)=f(x)f(y)$$, trong đó tích ở hai vế thuộc hai nhóm tương ứng.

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

Cho hai nhóm $$G,H$$ với phép toán viết theo ký hiệu nhân. Ánh xạ $$f\colon G\to H$$ là một **đẳng cấu nhóm** khi và chỉ khi $$f$$ là song ánh và cả hai đẳng thức sau thỏa mãn.

$$
\begin{gathered}
\forall x,y\in G,\quad f(xy)=f(x)f(y),\\
\forall u,v\in H,\quad f^{-1}(uv)=f^{-1}(u)f^{-1}(v).
\end{gathered}
$$

Ta viết $$G\cong H$$ khi tồn tại một đẳng cấu $$f\colon G\to H$$. Với ánh xạ $$f\colon G\to G$$, ta gọi $$f$$ là **tự đồng cấu** nếu nó bảo toàn phép toán, và là **tự đẳng cấu** nếu nó là một đẳng cấu.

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

**Ví dụ 8 (Ánh xạ lấy giá trị tại một chỉ số)**

Với $$i\in I$$ cố định, ánh xạ $$\operatorname{ev}_i\colon G^I\to G$$ cho bởi $$\operatorname{ev}_i(f)=f(i)$$ là đồng cấu, vì

$$
\operatorname{ev}_i(fg)=(fg)(i)=f(i)g(i)=\operatorname{ev}_i(f)\operatorname{ev}_i(g).
$$

Đây là toàn ánh vì với mỗi $$a\in G$$, ánh xạ hằng giá trị $$a$$ được gửi đến $$a$$.

**Ví dụ 9 (Đẳng cấu giữa hai nhóm có ký hiệu khác nhau)**

Xét $$f\colon(\mathbb R,+)\to(\mathbb R_{>0},\cdot)$$ với $$f(x)=\exp(x)$$. Đẳng thức $$\exp(x+y)=\exp(x)\exp(y)$$ cho tính bảo toàn phép toán. Hàm mũ là song ánh lên $$\mathbb R_{>0}$$, với nghịch đảo $$\log$$. Do đó $$f$$ là đẳng cấu. Nó gửi $$0$$ đến $$1$$ và gửi $$-x$$ đến $$1/\exp(x)$$.

## 4. Nhóm con {#subgroups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm con và phép toán cảm sinh)</p>

Cho nhóm $$(G,\cdot)$$ và tập con $$K\subseteq G$$. Điều kiện để phép toán trên $$G$$ cảm sinh một phép toán trên $$K$$ là

$$
\forall x,y\in K,\quad xy\in K.
$$

Khi đó phép toán cảm sinh là $$\cdot_K\colon K\times K\to K$$, với $$x\cdot_K y=x\cdot y$$ cho mọi $$x,y\in K$$. Ta viết $$K\le G$$ khi $$K$$ đóng đối với phép toán của $$G$$ và $$(K,\cdot_K)$$ là một nhóm.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hai tiêu chuẩn nhận biết nhóm con)</p>

Cho $$K\subseteq G$$. Các điều kiện sau tương đương.

1. $$K$$ là nhóm con của $$G$$.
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

**Ví dụ 10 (Nhóm con cộng và nhóm con nhân)**

Trong $$(\mathbb Z,+)$$, tập $$m\mathbb Z=\{mk\mid k\in\mathbb Z\}$$ là nhóm con với mỗi $$m\in\mathbb N$$. Nó chứa $$0$$ và hiệu của hai phần tử $$mk-m\ell=m(k-\ell)$$ vẫn thuộc $$m\mathbb Z$$. Đây là dạng cộng của tiêu chuẩn $$xy^{-1}\in K$$. Tuy nhiên, hợp $$2\mathbb Z\cup 3\mathbb Z$$ chứa $$2$$ và $$3$$ nhưng không chứa $$2+3=5$$, nên không là nhóm con.

Trong $$(\mathbb R\setminus\{0\},\cdot)$$, tập $$\mathbb R_{>0}$$ chứa $$1$$, và thương $$x/y$$ của hai số dương vẫn dương. Do đó $$\mathbb R_{>0}$$ là nhóm con đối với phép nhân.

## 5. Ảnh, ảnh ngược và hạt nhân {#images-and-kernels}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ảnh và ảnh ngược của nhóm con)</p>

Cho đồng cấu nhóm $$f\colon G\to H$$. Nếu $$A\le G$$ thì $$f(A)\le H$$. Nếu $$B\le H$$ thì $$f^{-1}(B)\le G$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$e_G\in A$$ và $$f(e_G)=e_H$$, tập $$f(A)$$ khác rỗng. Nếu $$u,v\in f(A)$$, chọn $$x,y\in A$$ sao cho $$u=f(x)$$ và $$v=f(y)$$. Khi đó

$$
uv^{-1}=f(x)f(y)^{-1}=f(xy^{-1})\in f(A),
$$

vì $$xy^{-1}\in A$$. Tiêu chuẩn nhóm con cho $$f(A)\le H$$.

Với ảnh ngược, ta có $$e_G\in f^{-1}(B)$$ vì $$e_H\in B$$. Nếu $$x,y\in f^{-1}(B)$$ thì $$f(x),f(y)\in B$$, nên $$f(xy^{-1})=f(x)f(y)^{-1}\in B$$. Vậy $$xy^{-1}\in f^{-1}(B)$$ và $$f^{-1}(B)\le G$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ảnh và hạt nhân của một đồng cấu)</p>

Cho đồng cấu nhóm $$f\colon G\to H$$. **Ảnh** là tập các giá trị của $$f$$ trong $$H$$, còn **hạt nhân** là ảnh ngược của tập đơn phần tử $$\{e_H\}$$.

$$
\begin{aligned}
\operatorname{Im}(f)&=f(G)=\{y\in H\mid \exists x\in G,\ f(x)=y\},\\
\ker f&=f^{-1}(\{e_H\})=\{x\in G\mid f(x)=e_H\}.
\end{aligned}
$$

Theo định lý về ảnh và ảnh ngược, $$\operatorname{Im}(f)\le H$$ và $$\ker f\le G$$.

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

**Ví dụ 11 (Ảnh và hạt nhân của phép chiếu tọa độ)**

Trên $$\mathbb Z\times\mathbb Z$$, cộng theo từng tọa độ. Xét $$p\colon\mathbb Z\times\mathbb Z\to\mathbb Z$$, $$p(m,n)=m$$. Đây là đồng cấu vì $$p((m,n)+(m',n'))=m+m'=p(m,n)+p(m',n')$$. Ta có

$$
\operatorname{Im}(p)=\mathbb Z,\qquad \ker p=\{0\}\times\mathbb Z.
$$

Mỗi $$m$$ là ảnh của $$(m,0)$$ nên $$p$$ toàn ánh. Hạt nhân còn chứa $$(0,1)$$, nên $$p$$ không đơn ánh. Hai cặp có cùng ảnh đúng khi hiệu của chúng có tọa độ thứ nhất bằng $$0$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.4 *Lois de composition. Structure de groupe*, tr. 62–69. ISBN 978-2-04-016450-8. [Thông tin ấn bản](https://www.abebooks.com/9782040164508/Cours-mathematiques-tome-1-Alg%C3%A8bre-2040164502/plp)
