---
title: "Nhóm hoán vị"
slug: permutation-groups
topics: [algebra]
order: 57
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Khi mỗi phần tử của một tập được chuyển đến đúng một vị trí và mọi vị trí đều được sử dụng, ta thu được một hoán vị. Phép hợp thành mô tả việc thực hiện liên tiếp hai phép sắp xếp như vậy. Trên một tập hữu hạn, có thể lần theo đường đi của từng phần tử để tách hoán vị thành các chu trình. Từ đó ta tính được cấp, dấu và lớp liên hợp, rồi dùng các kết quả này để khảo sát các nhóm con và nhóm thương của $$S_4$$.

## 2. Nhóm đối xứng và phép hợp thành {#symmetric-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hoán vị và nhóm đối xứng)</p>

Cho tập $$X$$. Một **hoán vị** (permutation) của $$X$$ là một song ánh (bijection) $$\sigma\colon X\to X$$. Tập các hoán vị với phép hợp thành (composition) lập thành **nhóm đối xứng** (symmetric group) $$\operatorname{Sym}(X)$$. Với $$[n]=\{1,\ldots,n\}$$, viết $$S_n=\operatorname{Sym}([n])$$. Một nhóm con (subgroup) $$P\le\operatorname{Sym}(X)$$ được gọi là **nhóm hoán vị** (permutation group) trên $$X$$.

$$
(\sigma\tau)(x)=\sigma(\tau(x)),\qquad e=\operatorname{id}_X,\qquad
(\sigma\tau)^{-1}=\tau^{-1}\sigma^{-1}.
$$

Hợp thành hai song ánh vẫn là song ánh, phép hợp thành kết hợp, và ánh xạ đồng nhất (identity map) là phần tử trung hòa (identity element). Nghịch đảo (inverse) của một song ánh vẫn là song ánh, nên các tiên đề nhóm đều thỏa. Phép hợp thành trong bài luôn đọc từ phải sang trái.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đổi nhãn và cấp của nhóm đối xứng hữu hạn)</p>

Nếu $$f\colon X\to Y$$ là một song ánh, phép gán $$\sigma\mapsto f\sigma f^{-1}$$ là một đẳng cấu (isomorphism) $$\operatorname{Sym}(X)\to\operatorname{Sym}(Y)$$. Nếu $$\lvert X\rvert=n<\infty$$ thì $$\operatorname{Sym}(X)\cong S_n$$ và $$\lvert S_n\rvert=n!$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép đổi nhãn (relabeling) bảo toàn tích vì $$(f\sigma f^{-1})(f\tau f^{-1})=f(\sigma\tau)f^{-1}$$. Đổi nhãn ngược bằng $$f^{-1}$$ cho ánh xạ nghịch đảo. Trên $$[n]$$, ảnh của phần tử đầu có $$n$$ cách chọn. Sau khi đã dùng $$j$$ ảnh khác nhau, còn $$n-j$$ cách chọn ảnh kế tiếp. Nhân các số cách cho $$n!$$. Với $$n=0$$, ánh xạ rỗng là hoán vị duy nhất và $$0!=1$$.

</details>

**Ví dụ 1 (Nhóm hoán vị và tính không giao hoán)**

Lấy $$X=\{1,2,3\}$$, gọi $$\sigma$$ là hoán vị đổi $$1$$ với $$2$$, và $$\tau$$ là hoán vị đổi $$2$$ với $$3$$. Khi áp dụng ánh xạ bên phải trước, ta có $$(\sigma\circ\tau)(1)=2$$ và $$(\tau\circ\sigma)(1)=3$$. Vì hai hợp thành khác nhau, nhóm này không Abel (nonabelian).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Cayley, Cayley’s theorem)</p>

Mọi nhóm $$G$$ đẳng cấu với một nhóm con của $$\operatorname{Sym}(G)$$. Cụ thể, đặt $$L_g(x)=gx$$ thì ánh xạ $$g\mapsto L_g$$ là một đồng cấu đơn ánh (injective homomorphism). Nếu $$G$$ có $$n$$ phần tử thì $$G$$ đẳng cấu với một nhóm con của $$S_n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi $$L_g$$ là song ánh với nghịch đảo $$L_{g^{-1}}$$. Tính kết hợp cho $$L_g(L_h(x))=g(hx)=(gh)x$$, nên $$L_gL_h=L_{gh}$$. Nếu $$L_g=L_h$$, tính cả hai ánh xạ tại $$e_G$$ cho $$g=h$$. Vậy phép gán là đơn ánh. Khi $$G$$ hữu hạn, đổi nhãn các phần tử bằng một song ánh $$G\to[n]$$.

</details>

**Nhận xét 1 (Tác động tịnh tiến và lớp kề)**

Tác động trái (left action) $$g\cdot x=gx$$ của $$G$$ lên chính nó là bắc cầu (transitive) vì $$(yx^{-1})\cdot x=y$$. Nhóm ổn định (stabilizer) của mỗi $$x$$ là $$\{e_G\}$$ vì $$gx=x$$ kéo theo $$g=e_G$$. Với $$H\le G$$, khi chỉ cho $$h$$ chạy trong $$H$$, các quỹ đạo của $$x$$ dưới phép tịnh tiến trái (left translation) và phải lần lượt là lớp kề phải (right coset) $$Hx$$ và lớp kề trái (left coset) $$xH$$.

## 3. Quỹ đạo, chu trình và cấp {#cycles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Quỹ đạo và giá của hoán vị)</p>

Cho $$\sigma\in\operatorname{Sym}(X)$$. **Quỹ đạo** (orbit) của $$x\in X$$ dưới các lũy thừa của $$\sigma$$ và **giá** (support) của $$\sigma$$ lần lượt là

$$
O_\sigma(x)=\{\sigma^k(x)\mid k\in\mathbb Z\},\qquad
\operatorname{supp}(\sigma)=\{x\in X\mid \sigma(x)\ne x\}.
$$

Quan hệ $$y=\sigma^k(x)$$ với một $$k\in\mathbb Z$$ là quan hệ tương đương (equivalence relation). Lũy thừa $$0$$ cho tính phản xạ, lũy thừa đối dấu cho tính đối xứng và cộng các số mũ cho tính bắc cầu. Do đó các quỹ đạo phân hoạch $$X$$. Một quỹ đạo có một phần tử đúng khi phần tử đó bất động.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Chu trình và chuyển vị)</p>

Cho $$a_1,\ldots,a_r$$ đôi một phân biệt, với $$r\ge2$$. **Chu trình** (cycle) $$(a_1\,a_2\,\ldots\,a_r)$$ gửi $$a_i$$ đến $$a_{i+1}$$ khi $$i<r$$, gửi $$a_r$$ đến $$a_1$$ và giữ nguyên các phần tử còn lại. Giá của nó là $$\{a_1,\ldots,a_r\}$$. Chu trình có độ dài $$2$$ gọi là **chuyển vị** (transposition).

Đổi điểm bắt đầu theo thứ tự vòng quanh chu trình giữ nguyên hoán vị. Nghịch đảo đi theo chiều ngược lại, tức $$(a_1\,a_r\,\ldots\,a_2)$$. Khi đếm dạng chu trình, ta tính mỗi điểm bất động (fixed point) như một chu trình độ dài $$1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tích thành các chu trình rời nhau)</p>

Mỗi hoán vị của một tập hữu hạn là tích các chu trình có giá đôi một rời nhau. Phân tích này duy nhất đến thứ tự của các thừa số và lựa chọn điểm bắt đầu trong mỗi chu trình. Nếu các chu trình có độ dài $$r_1,\ldots,r_s$$ thì

$$
\operatorname{ord}(\sigma)=\operatorname{lcm}(r_1,\ldots,r_s).
$$

Cấp (order) của hoán vị đồng nhất là $$1$$, tương ứng với tích rỗng.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$x\in X$$. Do $$X$$ hữu hạn, hai phần tử trong dãy $$x,\sigma(x),\sigma^2(x),\ldots$$ trùng nhau. Áp dụng một lũy thừa nghịch đảo cho thấy $$\sigma^r(x)=x$$ với một $$r>0$$. Lấy $$r$$ dương nhỏ nhất. Khi đó $$x,\sigma(x),\ldots,\sigma^{r-1}(x)$$ đôi một phân biệt, vì một lần trùng sớm hơn sẽ cho một số dương nhỏ hơn $$r$$ đưa $$x$$ về chính nó. Mọi lũy thừa của $$\sigma$$ tại $$x$$ đều nằm trong dãy này khi rút gọn số mũ theo $$r$$.

Trên mỗi quỹ đạo có ít nhất hai phần tử, các ảnh liên tiếp tạo thành một chu trình. Giá của các chu trình là các quỹ đạo khác nhau nên rời nhau. Hai chu trình rời nhau (disjoint cycles) giao hoán vì trên giá của một chu trình, chu trình kia tác động như đồng nhất, và bên ngoài cả hai giá, cả hai đều cố định từng điểm. Tích các chu trình vì vậy tác động đúng như $$\sigma$$. Các quỹ đạo và thứ tự đi qua từng quỹ đạo được xác định bởi $$\sigma$$, cho tính duy nhất.

Trên chu trình độ dài $$r_i$$, lũy thừa $$\sigma^k$$ đồng nhất đúng khi $$r_i\mid k$$. Vậy $$\sigma^k$$ đồng nhất trên toàn tập đúng khi mọi $$r_i$$ chia $$k$$. Số dương nhỏ nhất có tính chất đó là bội chung nhỏ nhất (least common multiple).

</details>

**Ví dụ 2 (Tác động tự nhiên của nhóm hoán vị)**

Nếu $$P\le\operatorname{Sym}(X)$$ thì $$\sigma\cdot x=\sigma(x)$$ cho một tác động trung thành (faithful action) của $$P$$ lên $$X$$. Khi $$P=\langle\sigma\rangle$$, quỹ đạo của $$x$$ là $$\{\sigma^k(x)\mid k\in\mathbb Z\}$$. Với $$\sigma=(123)(45)$$ trên $$\{1,2,3,4,5,6\}$$, các quỹ đạo là $$\{1,2,3\}$$, $$\{4,5\}$$ và $$\{6\}$$. Chúng tương ứng với hai chu trình và một điểm bất động của $$\sigma$$. Tác động này trung thành vì một hoán vị cố định mọi điểm là ánh xạ đồng nhất.

Tác động của một nhóm hoán vị lên các bộ có thứ tự được xác định theo từng tọa độ. Tác động gọi là bắc cầu bậc hai (2-transitive) nếu có thể gửi mỗi cặp có thứ tự gồm hai điểm phân biệt đến mọi cặp cùng loại. Chẳng hạn, $$S_3$$ bắc cầu bậc $$2$$ trên $$\{1,2,3\}$$ vì ảnh của hai phần tử phân biệt xác định luôn ảnh của phần tử còn lại.

**Ví dụ 3 (Các hoán vị có giá rời nhau)**

Trong nhóm hoán vị của $$\{1,2,3,4\}$$, đặt $$s=(12)$$ và $$t=(34)$$. Hai phép đổi chỗ tác động lên hai cặp điểm rời nhau. Vì vậy, thực hiện chúng theo thứ tự nào cũng cho cùng một kết quả. Ta có $$st=ts$$ và $$s^2=t^2=e$$. Tập $$\{e,s,t,st\}$$ là một nhóm giao hoán (abelian group) gồm bốn phần tử. Cụ thể, $$(a,b)\mapsto s^at^b$$ là một đẳng cấu từ $$C_2\times C_2$$ với $$C_2=(\mathbb Z/2\mathbb Z,+)$$ lên nhóm này.

**Ví dụ 4 (Đọc quỹ đạo từ ký hiệu hai dòng)**

Trong ký hiệu hai dòng (two-line notation), phần tử ở dòng trên được gửi đến phần tử ngay bên dưới. Xét hoán vị

$$
\sigma=
\begin{pmatrix}
1&2&3&4&5&6&7\\
4&5&1&3&2&7&6
\end{pmatrix}
=(1\,4\,3)(2\,5)(6\,7).
$$

Bắt đầu từ $$1$$, ta đi qua $$4,3$$ rồi trở về $$1$$. Điểm chưa xét tiếp theo là $$2$$, đi qua $$5$$ rồi trở về $$2$$. Cuối cùng, $$6$$ và $$7$$ đổi chỗ. Do đó cấp của hoán vị là $$\operatorname{lcm}(3,2,2)=6$$.

**Ví dụ 5 (Hai lớp kề trong nhóm hoán vị)**

Trong $$S_3=\operatorname{Sym}(\{1,2,3\})$$, cho $$H=\{e,(12)\}$$ và $$x=(23)$$. Hợp thành hoán vị từ phải sang trái cho

$$
xH=\{(23),(132)\},\qquad Hx=\{(23),(123)\}.
$$

Hai lớp kề chứa cùng $$x$$ và là hai tập khác nhau. Mỗi lớp kề trái có hai phần tử nên chỉ số (index) là $$[S_3:H]=6/2=3$$.

## 4. Chuyển vị, dấu và nhóm luân phiên {#sign-and-alternating-groups}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Sinh nhóm đối xứng bằng các chuyển vị)</p>

Mỗi chu trình độ dài $$r\ge2$$ có biểu diễn

$$
(a_1\,a_2\,\ldots\,a_r)
=(a_1\,a_r)(a_1\,a_{r-1})\cdots(a_1\,a_2).
$$

Do đó mọi hoán vị hữu hạn là tích của các chuyển vị. Trên $$[n]$$, chỉ các chuyển vị kề nhau (adjacent transpositions) $$(1\,2),(2\,3),\ldots,(n-1\,n)$$ cũng đủ để sinh $$S_n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong tích ở vế phải, $$a_1$$ được gửi ngay đến $$a_2$$. Với $$2\le j<r$$, chuyển vị $$(a_1\,a_j)$$ đưa $$a_j$$ về $$a_1$$, rồi chuyển vị kế tiếp gửi nó đến $$a_{j+1}$$. Phần tử $$a_r$$ được chuyển về $$a_1$$ ở thừa số cuối được áp dụng. Các điểm bên ngoài giá được giữ nguyên. Áp dụng công thức cho từng chu trình trong phân tích cho khẳng định thứ nhất.

Với một hoán vị trên $$[n]$$, viết các ảnh theo thứ tự thành dãy $$\sigma(1),\ldots,\sigma(n)$$. Đưa $$1$$ về vị trí đầu bằng những lần đổi hai vị trí kề nhau. Sau đó đưa $$2$$ về vị trí thứ hai và tiếp tục. Đổi vị trí thứ $$i,i+1$$ trong dãy ảnh tương ứng với hợp thành bên phải với $$(i\,i+1)$$. Vì vậy có thể đưa mọi hoán vị về đồng nhất bằng các chuyển vị kề nhau. Mỗi chuyển vị là nghịch đảo của chính nó, nên ta có thể đảo ngược các bước để tạo hoán vị ban đầu.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nghịch thế và dấu của hoán vị)</p>

Với $$\sigma\in S_n$$, một **nghịch thế** (inversion) là cặp chỉ số $$i<j$$ có $$\sigma(i)>\sigma(j)$$. Đặt

$$
I(\sigma)=\bigl\lvert\{(i,j)\in[n]^2\mid i<j,\ \sigma(i)>\sigma(j)\}\bigr\rvert,
\qquad \operatorname{sgn}(\sigma)=(-1)^{I(\sigma)}.
$$

Hoán vị gọi là **chẵn** (even permutation) nếu dấu (sign) bằng $$+1$$ và là **lẻ** (odd permutation) nếu dấu bằng $$-1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dấu là một đồng cấu)</p>

Ta có $$\operatorname{sgn}(\sigma\tau)=\operatorname{sgn}(\sigma)\operatorname{sgn}(\tau)$$. Mỗi chuyển vị có dấu $$-1$$. Nếu một hoán vị là tích của $$m$$ chuyển vị thì dấu của nó là $$(-1)^m$$. Với hoán vị $$\sigma\in S_n$$ có $$c$$ chu trình khi tính cả các điểm bất động,

$$
\operatorname{sgn}(\sigma)=(-1)^{n-c}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với bộ số thực $$x=(x_1,\ldots,x_n)$$, đặt $$\Delta(x)=\prod_{i<j}(x_j-x_i)$$. Trong $$\Delta(x_{\sigma(1)},\ldots,x_{\sigma(n)})$$, mỗi cặp không thứ tự của các chỉ số vẫn xuất hiện đúng một lần. Với $$i<j$$, thừa số $$x_{\sigma(j)}-x_{\sigma(i)}$$ có thứ tự ngược với thứ tự chỉ số chuẩn đúng khi $$(i,j)$$ là nghịch thế. Đổi dấu những thừa số đó rồi sắp lại tích cho

$$
\Delta(x_{\sigma(1)},\ldots,x_{\sigma(n)})
=\operatorname{sgn}(\sigma)\Delta(x_1,\ldots,x_n).
$$

Thế trước dãy $$y_i=x_{\sigma(i)}$$ rồi sắp lại $$y$$ theo $$\tau$$. Cách tính theo hai bước cho $$\operatorname{sgn}(\tau)\operatorname{sgn}(\sigma)\Delta(x)$$, còn dãy kết quả là $$x_{\sigma(\tau(1))},\ldots,x_{\sigma(\tau(n))}$$ nên cũng cho $$\operatorname{sgn}(\sigma\tau)\Delta(x)$$. Chọn $$x_i=i$$ để $$\Delta(x)\ne0$$ rồi giản ước.

Chuyển vị $$(a\,b)$$ với $$a<b$$ tạo nghịch thế $$(a,b)$$ và hai nghịch thế $$(a,i),(i,b)$$ với mỗi $$a<i<b$$. Tổng số là $$1+2(b-a-1)$$, một số lẻ. Tính đồng cấu cho dấu của tích các chuyển vị. Mỗi chu trình độ dài $$r$$ tách được thành $$r-1$$ chuyển vị, kể cả quy ước $$r=1$$ góp $$0$$ chuyển vị. Cộng các số $$r-1$$ trên mọi chu trình cho $$n-c$$.

</details>

**Nhận xét 2 (Đổi nhãn và hạn chế lên các phần bất biến)**

Dấu được bảo toàn qua liên hợp vì $$\operatorname{sgn}(\tau\sigma\tau^{-1})=\operatorname{sgn}(\sigma)$$. Do đó để tính dấu trên một tập hữu hạn bất kỳ, ta có thể chọn cách đánh số các phần tử tùy ý. Nếu tập được chia thành hai phần bất biến (invariant subsets) dưới $$\sigma$$ thì các chu trình nằm trọn trong từng phần. Cộng số mũ $$n-c$$ trên hai phần cho thấy dấu của $$\sigma$$ bằng tích dấu của hai hoán vị hạn chế.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nhóm luân phiên)</p>

**Nhóm luân phiên** (alternating group) $$A_n$$ là nhóm các hoán vị chẵn trong $$S_n$$. Với $$n\ge2$$, dấu toàn ánh vì đồng nhất có dấu $$+1$$ và một chuyển vị có dấu $$-1$$. Do đó

$$
A_n=\ker(\operatorname{sgn})\trianglelefteq S_n,\qquad
[S_n:A_n]=2,\qquad \lvert A_n\rvert=\frac{n!}{2}.
$$

Hai lớp của $$A_n$$ tương ứng với hai giá trị của dấu. Với $$n=0,1$$, nhóm $$A_n=S_n$$ chỉ có phần tử đồng nhất.

</div>

**Ví dụ 6 (Dấu của một tích chu trình)**

Hoán vị $$(1\,4\,3)(2\,5)(6\,7)$$ trong $$S_7$$ có ba chu trình và dấu $$(-1)^{7-3}=+1$$. Chu trình độ dài ba góp dấu $$+1$$ và hai chuyển vị góp hai dấu $$-1$$. Hoán vị thuộc $$A_7$$.

## 5. Lớp liên hợp và dạng chu trình {#conjugacy}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tiêu chuẩn liên hợp trong nhóm đối xứng)</p>

Hai hoán vị trong $$S_n$$ liên hợp (conjugate) khi và chỉ khi chúng có cùng số chu trình ở mỗi độ dài, kể cả độ dài $$1$$. Dãy $$(m_1,\ldots,m_n)$$ các số chu trình theo độ dài gọi là **dạng chu trình** (cycle type). Nó thỏa $$\sum_{j=1}^n j m_j=n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Liên hợp một chu trình bởi $$\tau$$ cho

$$
\tau(a_1\,\ldots\,a_r)\tau^{-1}
=(\tau(a_1)\,\ldots\,\tau(a_r)).
$$

Thật vậy, điểm $$\tau(a_i)$$ được đưa về $$a_i$$, rồi đến $$a_{i+1}$$ và cuối cùng đến $$\tau(a_{i+1})$$, với chỉ số quay vòng. Do đó phép liên hợp bảo toàn độ dài từng chu trình và số điểm bất động. Ngược lại, nếu hai hoán vị có cùng dạng chu trình, ghép từng chu trình của hoán vị đầu với một chu trình cùng độ dài của hoán vị sau. Trong mỗi cặp, gửi các phần tử ở vị trí tương ứng sang nhau. Vì các chu trình, kể cả các điểm bất động, phân hoạch $$[n]$$, ta thu được một song ánh $$\tau$$. Công thức liên hợp chuyển từng chu trình sang chu trình đã ghép.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Lực lượng của một lớp liên hợp)</p>

Với dạng chu trình $$(m_1,\ldots,m_n)$$, số hoán vị có dạng đó là

$$
\frac{n!}{\displaystyle\prod_{j=1}^n j^{m_j}m_j!}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Liệt kê $$n$$ phần tử theo một thứ tự, rồi cắt dãy thành các khối, theo thứ tự độ dài tăng dần, với đúng $$m_j$$ khối độ dài $$j$$. Đọc mỗi khối như một chu trình. Mỗi hoán vị có dạng đã cho xuất hiện trong tất cả các cách liệt kê nhận được bằng hai thao tác. Ta có thể chọn một trong $$j$$ điểm bắt đầu của mỗi chu trình độ dài $$j$$ và hoán đổi thứ tự $$m_j$$ khối có cùng độ dài. Hai thao tác này cho đúng $$j^{m_j}m_j!$$ cách ở độ dài $$j$$. Nhân qua mọi độ dài cho số lần đếm lặp của mỗi hoán vị. Chia $$n!$$ cho số đó.

</details>

## 6. Khảo sát nhóm đối xứng trên bốn phần tử {#symmetric-group-s4}

**Ví dụ 7 (Lớp liên hợp, tác động và nhóm thương của nhóm hoán vị)**

Xét $$S_4=\operatorname{Sym}(\{1,2,3,4\})$$, có $$4!=24$$ phần tử. Năm cách chia độ dài chu trình cho bốn điểm cho năm lớp liên hợp (conjugacy classes) dưới đây. Kích thước mỗi lớp tính theo công thức đếm dạng chu trình.

| Đại diện | Dạng chu trình | Số phần tử |
| --- | --- | --- |
| $$e$$ | Đồng nhất | $$1$$ |
| $$(12)$$ | Một chuyển vị | $$\binom{4}{2}=6$$ |
| $$(12)(34)$$ | Hai chuyển vị rời nhau | $$3$$ |
| $$(123)$$ | Một chu trình độ dài ba | $$\binom{4}{3}\cdot2=8$$ |
| $$(1234)$$ | Một chu trình độ dài bốn | $$3!=6$$ |

Đặt $$u=(12)(34)$$, $$v=(13)(24)$$, $$w=(14)(23)$$ và $$D=\{u,v,w\}$$. Có ba cách ghép bốn điểm thành hai cặp, cho ba phần tử của $$D$$. Ta có $$u^2=v^2=w^2=e$$ và $$uv=vu=w$$. Vậy $$V=\{e,u,v,w\}$$ là nhóm Klein (Klein four group), và $$V\trianglelefteq S_4$$ vì $$D$$ là một lớp liên hợp. Nhóm luân phiên $$A_4$$ gồm các hoán vị chẵn. Cụ thể, dấu của hoán vị là định thức (determinant) của ma trận hoán vị (permutation matrix), nên dấu là đồng cấu, và mỗi chu trình độ dài $$k$$ có dấu $$(-1)^{k-1}$$ do phân tích thành $$k-1$$ chuyển vị. Từ bảng trên, $$A_4$$ gồm $$e$$, ba phần tử của $$D$$ và tám chu trình độ dài ba. Nó có cấp $$12$$ và chuẩn tắc vì là hạt nhân (kernel) của đồng cấu dấu.

Tác động liên hợp (conjugation action) lên $$D$$ cho đồng cấu $$\rho\colon S_4\to\operatorname{Sym}(D)$$. Liên hợp bởi $$(12)$$ giữ $$u$$ và đổi chỗ $$v,w$$. Liên hợp bởi $$(23)$$ đổi chỗ $$u,v$$ và giữ $$w$$. Hai chuyển vị này sinh nhóm hoán vị trên $$D$$, nên $$\rho$$ toàn ánh (surjective). Nhóm $$V$$ abel, nên từng phần tử của $$V$$ liên hợp cố định cả ba phần tử của $$D$$. Do $$\lvert\ker\rho\rvert=24/6=4$$, ta có $$\ker\rho=V$$. Áp dụng định lý đẳng cấu thứ nhất (first isomorphism theorem) cho $$\rho$$, cho đồng cấu dấu, và cho hạn chế $$\rho\vert_{A_4}$$, ta được các nhóm thương (quotient groups)

$$
S_4/V\cong S_3,\qquad
S_4/A_4\cong\mathbb Z/2\mathbb Z,\qquad
A_4/V\cong\mathbb Z/3\mathbb Z.
$$

Với đẳng cấu cuối, $$\rho(A_4)$$ có cấp $$12/4=3$$, nên là nhóm tuần hoàn (cyclic group). Nhóm ổn định của mỗi $$u,v,w$$ dưới tác động liên hợp của $$S_4$$ có cấp $$24/3=8$$. Chẳng hạn, nhóm ổn định của $$v=(13)(24)$$ gồm đúng các hoán vị giữ phân hoạch $$\{\{1,3\},\{2,4\}\}$$. Đặt bốn điểm theo thứ tự quanh một hình vuông thì hai cặp này là các đường chéo. Tám đối xứng của hình vuông bảo toàn phân hoạch và cho tám hoán vị phân biệt, nên tạo đúng nhóm ổn định ấy.

Mọi nhóm con chuẩn tắc (normal subgroup) là hợp của các lớp liên hợp và chứa $$e$$. Từ các kích thước $$1,6,3,8,6$$, các tổng có chứa lớp $$\{e\}$$ và chia $$24$$ chỉ có $$1,4,12,24$$. Tổng $$4=1+3$$ và $$12=1+3+8$$ lần lượt buộc chọn các lớp tạo thành $$V$$ và $$A_4$$. Vì vậy các nhóm con chuẩn tắc của $$S_4$$ chính xác là $$\{e\}, V, A_4, S_4$$.

**Ví dụ 8 (Phân loại các nhóm con của nhóm hoán vị trên bốn phần tử)**

Theo Lagrange, cấp của một nhóm con $$H\le S_4$$ là một trong $$1,2,3,4,6,8,12,24$$. Các cấp $$1$$, $$12$$ và $$24$$ cho mỗi cấp đúng một nhóm con. Với cấp $$12$$, điều này do mọi nhóm con chỉ số hai đều chuẩn tắc. Với $$g\notin H$$, cả $$gH$$ lẫn $$Hg$$ đều bằng phần bù của $$H$$. Các cấp $$2$$ và $$3$$ cho các nhóm tuần hoàn, nên có lần lượt $$6+3=9$$ và $$8/2=4$$ nhóm con, đếm theo các phần tử sinh.

**Cấp bốn.** Có $$6/2=3$$ nhóm tuần hoàn sinh bởi các chu trình độ dài bốn. Nếu $$H$$ không có phần tử cấp bốn, mọi phần tử khác $$e$$ đều có cấp hai. Khi đó $$ab=(ab)^{-1}=ba$$ với mọi $$a,b\in H$$. Nếu $$H$$ chỉ chứa các chuyển vị kép (double transpositions) ngoài $$e$$ thì $$H=V$$. Nếu nó chứa một chuyển vị, chẳng hạn $$(12)$$, thì $$H\subseteq C_{S_4}((12))$$. Nhóm tâm hóa (centralizer) này là $$\{e,(12),(34),(12)(34)\}$$ vì phép liên hợp phải giữ cặp $$\{1,2\}$$ và cặp bù $$\{3,4\}$$. Cả hai nhóm đều có bốn phần tử nên bằng nhau. Có ba nhóm kiểu này theo ba cách chia bốn điểm thành hai cặp. Tổng cộng có $$3+1+3=7$$ nhóm con cấp bốn.

**Cấp sáu.** Ta có $$\lvert\rho(H)\rvert=6/\lvert H\cap V\rvert$$ với $$\lvert H\cap V\rvert\in\{1,2\}$$. Nếu giao có cấp hai, $$\rho(H)$$ có cấp ba và tuần hoàn qua $$u,v,w$$. Nhưng phần tử duy nhất khác $$e$$ trong $$H\cap V$$ phải bất động dưới liên hợp bởi $$H$$ vì $$H\cap V$$ là hạt nhân của $$\rho\vert_H$$. Vậy giao là tầm thường và $$\rho(H)=\operatorname{Sym}(D)$$. Phần tử của $$H$$ có ảnh là chu trình độ dài ba cũng có cấp ba vì $$\rho\vert_H$$ đơn ánh. Do đó tác động tự nhiên của $$H$$ lên bốn điểm có một quỹ đạo chứa ít nhất ba điểm. Quỹ đạo không thể có bốn điểm vì $$4\nmid6$$. Vậy $$H$$ cố định điểm còn lại và bằng nhóm ổn định của điểm ấy, vốn có cấp $$3!=6$$. Có bốn nhóm con như vậy.

**Cấp tám.** Vì $$\lvert\rho(H)\rvert$$ chia cả $$8$$ lẫn $$6$$, nó bằng $$1$$ hoặc $$2$$. Nếu bằng $$1$$ thì $$H\subseteq V$$, trái với $$\lvert H\rvert=8$$. Do đó $$\rho(H)$$ có cấp hai. Nghịch ảnh (preimage) của nhóm con cấp hai này có đúng tám phần tử vì mỗi nghịch ảnh của một phần tử là một lớp kề của $$V$$. Nó chứa $$H$$, nên bằng $$H$$. Nhóm $$\operatorname{Sym}(D)$$ có ba nhóm con cấp hai, mỗi nhóm ổn định đúng một trong $$u,v,w$$. Vì thế ba nhóm con cấp tám của $$S_4$$ chính là ba nhóm ổn định trong tác động liên hợp lên $$D$$.

Số nhóm con theo các cấp $$1,2,3,4,6,8,12,24$$ lần lượt là $$1,9,4,7,4,3,1,1$$, tổng cộng $$30$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương V, §§ V.4–V.7, tr. 168–201.
