---
title: "Cấu trúc trường"
slug: field-structure
topics: [algebra]
order: 75
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Bài này mở rộng cấu trúc vành sang hai tiên đề mới cho phép nhân (hay luật hợp thành trong $\cdot$ của vành): tính giao hoán và tính khả ngịch đối với luật $\cdot$ trong vành. Với hai cấu trúc mở rộng là thể (corps, mượn từ tiếng Pháp) và trường (field) chúng ta có thể đi đến việc xây dựng và mô tả cấu trúc của số thực $\mathbb R$, một cấu trúc số lý tưởng để mô tả các đại lượng vô hướng hoặc định lượng phần tử trong các không gian trừu tượng hơn.

## 2. Thể, trường và phép chia {#field-axioms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thể và trường)</p>

Cho vành có đơn vị $$(K,+,\cdot)$$. Ta gọi $$K$$ là một **thể** hay **vành chia** (division ring) khi và chỉ khi $$0_K\ne1_K$$ và mọi phần tử khác không đều có nghịch đảo nhân (multiplicative inverse) hai phía.

$$
0_K\ne1_K,\qquad
\forall a\in K\setminus\{0_K\},\ \exists u\in K,\quad au=ua=1_K.
$$

Nghịch đảo $$u$$ là duy nhất và được ký hiệu $$a^{-1}$$. Một thể $$K$$ là một **trường** khi và chỉ khi phép nhân có tính giao hoán (commutativity).

$$
\forall a,b\in K,\quad ab=ba.
$$

</div>

Trong nhiều giáo trình hai khái niệm trường và thể được xem như tương đương nhau, tức là một trường là một thể và ngược lại. Tuy nhiên một số giáo trình của người Pháp (như giáo trình được sử dụng làm tài liệu tham khảo chính trong chuyên mục đại số này) thì trường là một thể giao hoán (corps commutatif). Về sau các bài viết chỉ đề cập đến cấu trúc trường, và ngầm định trường và thể là hai khái niệm tương đương nhau nếu không có chú thích thêm.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nhóm nhân (multiplicative group) và nghiệm của phương trình tuyến tính (linear equation))</p>

Cho trường $$K$$. Tập $$K^\times=K\setminus\{0_K\}$$ là một nhóm Abel đối với phép nhân. Mỗi phương trình $$ax=b$$ với $$a\in K^\times$$ và $$b\in K$$ có nghiệm duy nhất

$$
x=a^{-1}b=ba^{-1}=\frac{b}{a}.
$$

Ngoài ra, $$K$$ là một vành nguyên (integral domain).

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$a\ne0_K$$ và $$ab=0_K$$, nhân bên trái với $$a^{-1}$$ cho $$b=0_K$$. Do đó tích của hai phần tử khác không vẫn khác không, và $$K$$ không có ước của không. Nghịch đảo của một phần tử khác không cũng khác không, vì tích của chúng là $$1_K$$. Cùng với tính kết hợp, tính giao hoán và phần tử đơn vị, các tính chất này chứng minh $$K^\times$$ là nhóm Abel.

Từ $$ax=b$$, nhân hai vế bên trái với $$a^{-1}$$ cho $$x=a^{-1}b$$. Thế lại cho $$a(a^{-1}b)=b$$, chứng minh cả sự tồn tại lẫn tính duy nhất.

</details>

**Nhận xét 1 (Thứ tự nhân trong một thể)**

Trong một thể, với $$a\ne0$$, nghiệm của $$ax=b$$ là $$x=a^{-1}b$$, còn nghiệm của $$ya=b$$ là $$y=ba^{-1}$$. Hai biểu thức có thể cho kết quả khác nhau. Trong một trường, tính giao hoán cho phép dùng chung ký hiệu $$b/a$$.

**Ví dụ 1 (Số nguyên và số phức)**

Vành $$\mathbb Z$$ là vành nguyên, nhưng $$2$$ không có nghịch đảo nhân trong $$\mathbb Z$$. Do đó $$\mathbb Z$$ không phải là trường. Với số phức $$z=a+bi\ne0$$, trong đó $$a,b\in\mathbb R$$ và $$i^2=-1$$, ta có

$$
z^{-1}=\frac{a-bi}{a^2+b^2}.
$$

Thật vậy, $$a^2+b^2>0$$ và $$(a+bi)(a-bi)=a^2+b^2$$. Với các phép cộng và nhân thông thường, $$\mathbb C$$ là một trường.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Mọi vành nguyên hữu hạn đều là trường)</p>

Nếu vành nguyên $$A$$ hữu hạn thì mọi phần tử khác $$0_A$$ đều có nghịch đảo trong $$A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$a\ne0_A$$. Ánh xạ $$m_a\colon A\to A$$ cho bởi $$m_a(x)=ax$$ là đơn ánh (injective) vì $$ax=ay$$ kéo theo $$a(x-y)=0_A$$, rồi $$x=y$$. Một đơn ánh từ tập hữu hạn vào chính nó là toàn ánh, nên có $$u\in A$$ với $$au=1_A$$. Tính giao hoán cho $$ua=1_A$$, do đó $$u=a^{-1}$$.

</details>

## 3. Trường con {#subfields}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Trường con và phép toán cảm sinh)</p>

Cho trường $$K$$ và tập $$F\subseteq K$$. Ta gọi $$F$$ là **trường con** (subfield) của $$K$$ nếu $$1_K\in F$$ và các phép toán của $$K$$ khi hạn chế lên $$F$$ làm cho $$F$$ thành một trường. Khi đó $$0_F=0_K$$, $$1_F=1_K$$, và nghịch đảo của mỗi phần tử khác không trong $$F$$ chính là nghịch đảo của nó trong $$K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tiêu chuẩn trường con)</p>

Cho $$F\subseteq K$$ với $$K$$ là một trường. Ba điều kiện sau tương đương.

1. $$F$$ là trường con của $$K$$.
2. $$F$$ là vành con của $$K$$ chứa $$1_K$$ và $$x^{-1}\in F$$ với mọi $$x\in F\setminus\{0_K\}$$.
3. $$1_K\in F$$, $$x-y\in F$$ với mọi $$x,y\in F$$, và $$x/y\in F$$ với mọi $$x\in F$$, $$y\in F\setminus\{0_K\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Từ (1) suy ra (2) vì một trường là vành, và nghịch đảo trong $$F$$ cũng là nghịch đảo trong $$K$$ theo tính duy nhất. Ngược lại, (2) bảo đảm mọi phần tử khác không của vành $$F$$ đều khả nghịch trong $$F$$. Đơn vị và phần tử không vẫn phân biệt như trong $$K$$, nên $$F$$ là trường.

Nếu (2) đúng thì $$F$$ đóng dưới phép trừ, còn $$x/y=xy^{-1}$$ thuộc $$F$$ do tính đóng của phép nhân. Nếu (3) đúng thì $$0_K=1_K-1_K\in F$$, $$-x=0_K-x\in F$$ và $$x+y=x-(-y)\in F$$. Ngoài ra $$y^{-1}=1_K/y\in F$$ với $$y\ne0_K$$. Khi $$y\ne0_K$$, ta có $$xy=x/(y^{-1})\in F$$. Khi $$y=0_K$$, tích bằng $$0_K\in F$$. Vậy (2) đúng.

</details>

**Ví dụ 2 (Trường con gồm các số phức có hệ số hữu tỷ)**

Xét tập $$\mathbb Q(i)=\{a+bi\mid a,b\in\mathbb Q\}\subseteq\mathbb C$$. Nó chứa $$1$$ và đóng đối với hiệu. Tích hai phần tử vẫn thuộc tập này vì

$$
(a+bi)(c+di)=(ac-bd)+(ad+bc)i.
$$

Nếu $$a+bi\ne0$$ thì $$a^2+b^2\ne0$$. Công thức nghịch đảo cho $$\frac{a}{a^2+b^2}-\frac{b}{a^2+b^2}i$$, vẫn có hai hệ số hữu tỷ. Vậy $$\mathbb Q(i)$$ là trường con của $$\mathbb C$$. Mọi trường con của $$\mathbb C$$ chứa $$\mathbb Q$$ và $$i$$ đều chứa mọi $$a+bi$$, nên $$\mathbb Q(i)$$ là trường con nhỏ nhất chứa chúng.

## 4. Đồng cấu và mở rộng trường {#field-embeddings-and-extensions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồng cấu trường và phép nhúng trường)</p>

Cho hai trường $$K,L$$. Ánh xạ $$f\colon K\to L$$ là một **đồng cấu trường** (field homomorphism) nếu nó là đồng cấu vành bảo toàn đơn vị, tức là

$$
\begin{gathered}
f(1_K)=1_L,\\
\forall x,y\in K,\quad f(x+y)=f(x)+f(y),\qquad f(xy)=f(x)f(y).
\end{gathered}
$$

Một đồng cấu đơn ánh gọi là **phép nhúng trường** (field embedding). Nếu đồng cấu song ánh, nó là một **đẳng cấu trường** (field isomorphism). Một đẳng cấu từ $$K$$ vào chính $$K$$ gọi là **tự đẳng cấu** (automorphism).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đồng cấu từ trường vào vành khác không)</p>

Cho $$K$$ là một trường, $$R$$ là một vành khác không và $$f\colon K\to R$$ là đồng cấu vành bảo toàn đơn vị. Khi đó $$f$$ đơn ánh, và $$f(K)$$ là một trường chứa đơn vị $$1_R$$ với các phép toán cảm sinh (induced operation).

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$x\ne0_K$$ và $$f(x)=0_R$$, áp dụng $$f$$ vào $$xx^{-1}=1_K$$ cho

$$
1_R=f(xx^{-1})=f(x)f(x^{-1})=0_R,
$$

trái với giả thiết $$1_R\ne0_R$$. Vậy $$\ker f=\{0_K\}$$. Nếu $$f(x)=f(y)$$ thì $$f(x-y)=0_R$$, suy ra $$x=y$$.

Ảnh $$f(K)$$ là vành con giao hoán vì mọi phép toán trong ảnh được tính qua $$f$$. Với mỗi $$f(x)\ne0_R$$, phần tử $$f(x^{-1})$$ thuộc ảnh và là nghịch đảo của $$f(x)$$. Vì vậy $$f(K)$$ là một trường. Đặc biệt, mọi đồng cấu giữa hai trường đều là một phép nhúng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Mở rộng trường)</p>

Một **mở rộng trường** (field extension) của $$K$$ là một cặp $$(L,\iota)$$, trong đó $$L$$ là trường và $$\iota\colon K\to L$$ là phép nhúng trường. Qua $$\iota$$, ta đồng nhất $$K$$ với trường con $$\iota(K)\subseteq L$$. Khi $$\iota$$ là phép nhúng bao hàm, ta viết $$K\subseteq L$$ hoặc viết $$L/K$$ cho mở rộng này.

</div>

**Ví dụ 3 (Một tự đẳng cấu giữ nguyên trường cơ sở)**

Trong mở rộng $$\mathbb Q(i)/\mathbb Q$$, phép liên hợp $$\sigma(a+bi)=a-bi$$ giữ nguyên mọi số hữu tỷ. Nó bảo toàn phép cộng theo từng hệ số. Với phép nhân,

$$
\sigma((a+bi)(c+di))=(ac-bd)-(ad+bc)i=(a-bi)(c-di).
$$

Vì $$\sigma(1)=1$$ và $$\sigma\circ\sigma=\operatorname{id}$$, ánh xạ $$\sigma$$ là một tự đẳng cấu. Nó gửi $$i$$ đến $$-i$$.

## 5. Trường phân số của một vành nguyên {#field-of-fractions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Trường phân số)</p>

Cho vành nguyên $$A$$. Một **trường phân số** (field of fractions) của $$A$$ là một cặp $$(K,j)$$ trong đó $$K$$ là trường, $$j\colon A\to K$$ là đồng cấu vành đơn ánh, và

$$
\forall x\in K,\ \exists a,b\in A,\quad b\ne0_A\ \land\ x=j(a)j(b)^{-1}.
$$

Điều kiện cuối nói rằng mọi phần tử của $$K$$ là thương của hai phần tử đến từ $$A$$, với mẫu khác không. Ta ký hiệu một trường phân số của $$A$$ là $$\operatorname{Frac}(A)$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mọi vành nguyên đều có trường phân số)</p>

Cho $$D=A\times(A\setminus\{0_A\})$$ với $$A$$ là vành nguyên. Đặt

$$
(a,b)\sim(c,d)\quad\Longleftrightarrow\quad ad=bc.
$$

Tập thương $$D/{\sim}$$ cùng phép nhúng $$j(a)=[a,1_A]$$ là một trường phân số của $$A$$, với hai luật hợp thành trong

$$
[a,b]+[c,d]=[ad+bc,bd],\qquad
[a,b][c,d]=[ac,bd].
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Quan hệ $$\sim$$ phản xạ và đối xứng do phép nhân giao hoán. Nếu $$ad=bc$$ và $$cv=du$$, thì $$adv=bcv=bdu$$. Vì $$d\ne0_A$$, giản ước $$d$$ cho $$av=bu$$, tức $$(a,b)\sim(u,v)$$. Vậy $$\sim$$ là quan hệ tương đương.

Tích của hai mẫu khác không vẫn khác không. Giả sử $$[a,b]=[a',b']$$, tức $$ab'=a'b$$. Khi cộng với $$[c,d]$$, hai lớp kết quả bằng nhau vì $$(ad+bc)b'd=(a'd+b'c)bd$$. Khi nhân với $$[c,d]$$, chúng bằng nhau vì $$(ac)b'd=(a'c)bd$$. Các công thức đối xứng theo hai đầu vào, nên cũng có thể thay đại diện của lớp thứ hai.

Phép cộng và phép nhân đều giao hoán và kết hợp, theo phép tính trên tử và mẫu. Chẳng hạn, với ba lớp $$[a,b],[c,d],[u,v]$$, hai cách đặt ngoặc cho tổng đều cho tử số $$adv+bcv+bdu$$ trên mẫu $$bdv$$. Đối với tích, hai cách cho cùng cặp $$(acu,bdv)$$. Để kiểm tra phân phối, tính được

$$
\begin{aligned}
[a,b]\bigl([c,d]+[u,v]\bigr)&=[a(cv+du),bdv],\\
[a,b][c,d]+[a,b][u,v]&=[ab(cv+du),b^2dv].
\end{aligned}
$$

Hai lớp bằng nhau vì nhân cả tử và mẫu với cùng $$b\ne0_A$$ giữ nguyên lớp tương đương. Điều này cho luật phân phối, và giao hoán cho luật còn lại.

Hai phần tử trung hòa là $$[0_A,1_A]$$ và $$[1_A,1_A]$$, chúng khác nhau vì $$0_A\ne1_A$$. Đối của $$[a,b]$$ là $$[-a,b]$$. Ta có $$[a,b]=[0_A,1_A]$$ đúng khi $$a=0_A$$. Với $$a\ne0_A$$, lớp $$[b,a]$$ tồn tại và $$[a,b][b,a]=[1_A,1_A]$$. Vậy tập thương là một trường.

Các công thức cho thấy $$j(a)=[a,1_A]$$ bảo toàn phép cộng, phép nhân và đơn vị. Đẳng thức $$[a,1_A]=[c,1_A]$$ buộc $$a=c$$. Cuối cùng, $$j(a)j(b)^{-1}=[a,1_A][1_A,b]=[a,b]$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất mở rộng (extension property) của trường phân số)</p>

Cho vành nguyên $$A$$, phép nhúng $$j\colon A\to\operatorname{Frac}(A)$$ và đồng cấu vành đơn ánh $$f\colon A\to L$$ vào một trường $$L$$. Tồn tại duy nhất một đồng cấu vành $$\bar f\colon\operatorname{Frac}(A)\to L$$ thỏa

$$
\bar f\circ j=f,\qquad
\bar f([a,b])=f(a)f(b)^{-1}.
$$

Đồng cấu $$\bar f$$ là đơn ánh. Ảnh của nó là trường con nhỏ nhất của $$L$$ chứa $$f(A)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$f$$ đơn ánh, $$b\ne0_A$$ kéo theo $$f(b)\ne0_L$$. Công thức do đó có nghĩa. Nếu $$[a,b]=[c,d]$$ thì $$f(a)f(d)=f(b)f(c)$$. Nhân với nghịch đảo của $$f(b)f(d)$$ trong $$L$$ cho hai giá trị bằng nhau, nên công thức xác định một ánh xạ trên các lớp.

Với phép cộng, thay công thức cho tổng hai lớp cho

$$
\begin{aligned}
\bar f([a,b]+[c,d])
&=f(ad+bc)f(bd)^{-1}\\
&=\bigl(f(a)f(d)+f(b)f(c)\bigr)
       \bigl(f(b)f(d)\bigr)^{-1}\\
&=f(a)f(b)^{-1}+f(c)f(d)^{-1}.
\end{aligned}
$$

Với phép nhân, dùng $$f(ac)f(bd)^{-1}=f(a)f(b)^{-1}f(c)f(d)^{-1}$$. Do $$\bar f([a,1_A])=f(a)$$, ánh xạ bảo toàn đơn vị và mở rộng $$f$$. Nó là đồng cấu giữa hai trường, nên đơn ánh.

Để thấy tính duy nhất, mọi đồng cấu mở rộng phải gửi $$j(a)j(b)^{-1}$$ đến $$f(a)f(b)^{-1}$$, vì đồng cấu bảo toàn tích và nghịch đảo. Để thấy tính nhỏ nhất, mọi trường con chứa $$f(A)$$ đều phải chứa các tích $$f(a)f(b)^{-1}$$ với $$b\ne0_A$$. Đây chính là toàn bộ ảnh của $$\bar f$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tính duy nhất của trường phân số)</p>

Giả sử $$(K',j')$$ cũng là một trường phân số của $$A$$. Áp dụng định lý mở rộng cho $$f=j'$$ cho một đơn ánh $$\operatorname{Frac}(A)\to K'$$. Theo định nghĩa trường phân số, mọi phần tử của $$K'$$ có dạng $$j'(a)j'(b)^{-1}$$, nên đơn ánh này toàn ánh. Vì vậy có đúng một đẳng cấu giữa hai trường bảo toàn phép nhúng của $$A$$.

</div>

**Ví dụ 4 (Trường phân số của tập số nguyên)**

Với $$A=\mathbb Z$$, mỗi lớp $$[a,b]$$ với $$b\ne0$$ biểu diễn một số hữu tỷ. Phép nhúng $$j(a)=[a,1]$$ đồng nhất $$\mathbb Z$$ với một vành con của $$\mathbb Q$$. Khi đó $$[a,b]=j(a)j(b)^{-1}$$, nên $$\mathbb Q$$ là trường phân số của $$\mathbb Z$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.6 *Les nombres rationnels, la structure de corps*, tr. 80–84. ISBN 978-2-04-016450-8.
