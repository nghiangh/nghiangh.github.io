---
title: "Các phép toán đại số"
slug: algebraic-operations
topics: [algebra]
order: 85
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Bài viết này tổng quát các phép toán (hay các luật hợp thành trong) trong các cấu trúc đại số trừu tượng mà các bài viết trước đó khảo sát. Về cơ bản do là tổng quát hóa các khái niệm tính toán thông thường nên nội dung trong bài viết này khá trực giác, sinh viên có thể đọc lướt mà không cần đọc phần chứng minh nếu đã hiểu được nội dung của định lý.

## 2. Lặp một luật hợp thành trong {#iterated-operations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kết quả hợp thành của một dãy hữu hạn)</p>

Cho luật hợp thành trong (internal binary operation) $$\star\colon M\times M\to M$$ và dãy có thứ tự $$(a_1,\ldots,a_n)\in M^n$$, với $$n\ge1$$. Đặt

$$
P_1=a_1,\qquad P_{k+1}=P_k\star a_{k+1}\quad(1\le k<n).
$$

Kết quả của phép hợp thành lặp là $$P(a_1,\ldots,a_n)=P_n$$. Nếu $$\star$$ có phần tử trung hòa (identity element) $$e$$, quy ước $$P()=e$$ cho dãy rỗng. Với ký hiệu cộng, kết quả ấy viết là $$\sum_{k=1}^n a_k$$. Với ký hiệu nhân, ta viết $$\prod_{k=1}^n a_k$$ và lấy các thừa số theo thứ tự chỉ số tăng dần.

</div>

**Ví dụ 1 (Đặt ngoặc khi phép toán thiếu tính kết hợp)**

Với phép trừ trên $$\mathbb Z$$ và dãy $$(8,3,2)$$, quy tắc đệ quy (recursion) cho $$P_1=8$$, $$P_2=8-3=5$$, $$P_3=5-2=3$$. Nếu tính biểu thức trong ngoặc bên phải trước thì $$8-(3-2)=7$$. Dãy và vị trí của các dấu ngoặc cùng quyết định kết quả.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính kết hợp và việc gom các khối liên tiếp)</p>

Giả sử $$\star$$ kết hợp. Với $$1\le i<n$$ ta có

$$
P(a_1,\ldots,a_n)=P(a_1,\ldots,a_i)\star P(a_{i+1},\ldots,a_n).
$$

Do đó có thể chia dãy thành các khối liên tiếp và thực hiện phép hợp thành trong từng khối trước. Mọi cách đặt ngoặc (parenthesization) giữ đúng thứ tự của dãy đều cho cùng một kết quả.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$i$$ và quy nạp theo số phần tử $$m$$ của khối thứ hai. Khi $$m=1$$, đẳng thức chính là bước đệ quy. Nếu đẳng thức đúng với khối thứ hai có $$m$$ phần tử, đặt $$B=P(a_1,\ldots,a_i)$$ và $$C=P(a_{i+1},\ldots,a_{i+m})$$. Thêm phần tử $$a_{i+m+1}$$ cho

$$
(B\star C)\star a_{i+m+1}
=B\star(C\star a_{i+m+1})
=B\star P(a_{i+1},\ldots,a_{i+m+1}).
$$

Điều này chứng minh công thức tách hai khối. Lặp lại công thức để tách nhiều khối. Với một cách đặt ngoặc bất kỳ, phép toán ngoài cùng chia dãy thành hai khối liên tiếp. Quy nạp theo độ dài dãy cho thấy mỗi khối có giá trị bằng kết quả đệ quy của nó. Áp dụng công thức tách hai khối cho kết quả của cả dãy.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính giao hoán và việc đổi thứ tự)</p>

Nếu $$\star$$ kết hợp và giao hoán thì với mọi hoán vị (permutation) $$\sigma$$ của $$\{1,\ldots,n\}$$,

$$
P(a_{\sigma(1)},\ldots,a_{\sigma(n)})=P(a_1,\ldots,a_n).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Để đổi chỗ hai phần tử kề nhau, dùng tính kết hợp (associativity) để gom chúng thành một khối hai phần tử. Tính giao hoán (commutativity) bảo toàn giá trị trong khối, nên cả dãy giữ nguyên giá trị. Mọi cách sắp lại dãy đều có thể thực hiện bằng các lần đổi chỗ kề nhau. Trước hết, đưa phần tử cần đứng đầu về đầu dãy bằng cách đổi chỗ lần lượt với các phần tử đứng trước nó. Lặp lại trên đoạn còn lại cho đến khi đạt thứ tự mong muốn.

</details>

**Nhận xét 1 (Chỉ số chạy và thứ tự của tích)**

Đổi tên chỉ số chạy (bound index), chẳng hạn từ $$k$$ sang $$j$$, giữ nguyên dãy số hạng. Tính kết hợp cho $$(ab)c=a(bc)$$. Để đổi chỗ hai thừa số $$a,b$$, cần $$ab=ba$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hợp thành một họ hữu hạn)</p>

Cho monoid giao hoán (commutative monoid) $$(M,\star,e)$$ và họ $$(a_i)_{i\in I}$$ với $$I$$ hữu hạn. Ký hiệu $$\underset{i\in I}{\mathop{\star}}\,a_i$$ cho kết quả hợp thành dãy thu được từ một cách liệt kê $$I$$. Định lý đổi thứ tự bảo đảm kết quả độc lập với cách liệt kê. Với $$I=\varnothing$$, giá trị bằng $$e$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Gom theo phân hoạch và nguyên lý Fubini hữu hạn (finite Fubini principle))</p>

Nếu các $$I_\lambda$$ đôi một rời nhau và $$I=\bigcup_{\lambda\in L} I_\lambda$$, với $$I,L$$ hữu hạn, thì

$$
\underset{i\in I}{\mathop{\star}}\,a_i
=
\underset{\lambda\in L}{\mathop{\star}}
\left(\underset{i\in I_\lambda}{\mathop{\star}}\,a_i\right).
$$

Riêng với phép cộng và tập hữu hạn $$D\subseteq I\times J$$, đặt $$D_i=\{j\in J\mid(i,j)\in D\}$$ và $$D^j=\{i\in I\mid(i,j)\in D\}$$. Khi đó

$$
\sum_{(i,j)\in D}a_{ij}
=\sum_{i\in I}\sum_{j\in D_i}a_{ij}
=\sum_{j\in J}\sum_{i\in D^j}a_{ij}
\qquad (I,J\text{ hữu hạn}).
$$

Công thức tương tự đúng cho tích trong một monoid giao hoán viết theo ký hiệu nhân.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Liệt kê các chỉ số theo từng khối $$I_\lambda$$. Theo định lý gom khối, có thể tính trong mỗi khối trước, rồi hợp thành các kết quả. Khối rỗng đóng góp phần tử trung hòa. Vì thứ tự liệt kê không ảnh hưởng đến kết quả, ta được đẳng thức thứ nhất. Với tập $$D$$, gom các cặp theo tọa độ thứ nhất cho tổng theo hàng. Gom theo tọa độ thứ hai cho tổng theo cột. Cả hai đều tính mỗi cặp thuộc $$D$$ đúng một lần.

</details>

**Ví dụ 2 (Đổi thứ tự tổng trên miền tam giác)**

Trong miền $$1\le j\le i\le n$$, nếu giữ $$j$$ cố định thì $$i$$ chạy từ $$j$$ đến $$n$$. Số hạng $$j$$ vì vậy xuất hiện đúng $$n-j+1$$ lần.

$$
\sum_{i=1}^{n}\sum_{j=1}^{i}j
=\sum_{j=1}^{n}\sum_{i=j}^{n}j
=\sum_{j=1}^{n}j(n-j+1).
$$

## 3. Tính toán trong vành {#ring-calculations}

Trong phần này, $$R$$ là một vành có đơn vị (unital ring) $$1_R$$. Phép cộng giao hoán. Phép nhân kết hợp và phân phối hai phía (distributive on both sides) đối với phép cộng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối qua tổng hữu hạn)</p>

Với $$a\in R$$ và một họ hữu hạn $$(b_j)_{j\in J}$$ trong $$R$$,

$$
a\left(\sum_{j\in J} b_j\right)=\sum_{j\in J}ab_j,\qquad
\left(\sum_{j\in J} b_j\right)a=\sum_{j\in J}b_ja.
$$

Do đó, với hai họ hữu hạn $$(a_i)_{i\in I}$$ và $$(b_j)_{j\in J}$$,

$$
\left(\sum_{i\in I}a_i\right)\left(\sum_{j\in J}b_j\right)
=\sum_{(i,j)\in I\times J}a_i b_j.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tổng rỗng bằng $$0_R$$. Hai đẳng thức $$a0_R=0_R$$ và $$0_Ra=0_R$$ theo từ tính phân phối và phép giản ước đối với phép cộng. Chẳng hạn $$a0_R=a(0_R+0_R)=a0_R+a0_R$$. Với tổng có thêm một số hạng $$b$$, phân phối $$a(S+b)=aS+ab$$ rồi áp dụng giả thiết quy nạp cho $$S$$. Với phép nhân bên phải, dùng $$(S+b)a=Sa+ba$$. Cuối cùng, đặt $$B=\sum_{j\in J}b_j$$ và viết

$$
\left(\sum_{i\in I}a_i\right)B
=\sum_{i\in I}a_iB
=\sum_{i\in I}\sum_{j\in J}a_i b_j
=\sum_{(i,j)\in I\times J}a_i b_j.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khai triển tích của nhiều tổng hữu hạn (product of finite sums))</p>

Cho $$n\ge1$$, các tập chỉ số hữu hạn $$J_1,\ldots,J_n$$ và các phần tử $$a_{r,j}\in R$$ với $$j\in J_r$$. Khi đó

$$
\prod_{r=1}^{n}\left(\sum_{j\in J_r}a_{r,j}\right)
=
\sum_{(j_1,\ldots,j_n)\in J_1\times\cdots\times J_n}
a_{1,j_1}a_{2,j_2}\cdots a_{n,j_n}.
$$

Mỗi số hạng chọn đúng một phần tử trong từng tổng. Các thừa số của số hạng ấy giữ thứ tự $$1,\ldots,n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trường hợp $$n=1$$ là đẳng thức trực tiếp. Giả sử công thức đúng với $$n$$. Nhân vế phải với tổng thứ $$n+1$$. Công thức tích hai tổng cho một số hạng ứng với mỗi cặp gồm bộ $$(j_1,\ldots,j_n)$$ và chỉ số $$j_{n+1}$$. Ghép chúng thành bộ $$(j_1,\ldots,j_{n+1})$$. Thừa số mới nằm bên phải tích cũ, cho đúng thứ tự cần giữ.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hiệu hai lũy thừa và tổng cấp số nhân hữu hạn (finite geometric sum))</p>

Với mọi $$a,b\in R$$ và $$n\ge1$$,

$$
a^n-b^n=\sum_{k=0}^{n-1}a^{n-1-k}(a-b)b^k.
$$

Nếu $$ab=ba$$, đặt $$S=\sum_{k=0}^{n-1}a^{n-1-k}b^k$$ thì $$a^n-b^n=(a-b)S=S(a-b)$$. Đặc biệt nếu $$S_n=\sum_{k=0}^{n-1}a^k$$ thì

$$
(1_R-a)S_n=S_n(1_R-a)=1_R-a^n.
$$

Khi $$1_R-a$$ khả nghịch, ta có $$S_n=(1_R-a)^{-1}(1_R-a^n)$$. Trong một trường, với $$a\ne1$$, công thức viết thành $$S_n=(1-a^n)/(1-a)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Số hạng thứ $$k$$ trong tổng đầu bằng $$a^{n-k}b^k-a^{n-1-k}b^{k+1}$$. Số hạng bị trừ tại chỉ số $$k$$ trùng với số hạng được cộng ở chỉ số $$k+1$$. Sau khi triệt tiêu, còn $$a^n-b^n$$. Khi $$a,b$$ giao hoán, $$a-b$$ giao hoán với mọi lũy thừa của $$a,b$$ nên có thể đưa nó ra ngoài tổng về mỗi phía. Thế $$b=1_R$$, đổi chiều liệt kê các lũy thừa và đổi dấu hai vế cho công thức cấp số nhân.

</details>

**Nhận xét 2 (Trường hợp phần tử không khả nghịch)**

Đẳng thức $$(1_R-a)S_n=1_R-a^n$$ đúng với mọi $$a\in R$$. Phép nhân với $$(1_R-a)^{-1}$$ chỉ thực hiện được khi nghịch đảo tồn tại. Với $$a=1_R$$, tính trực tiếp được $$S_n=n1_R$$, tức tổng của $$n$$ bản sao của $$1_R$$.

## 4. Họ có giá hữu hạn và biểu diễn theo cơ số {#finite-support-and-numeration}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Giá của một họ và phép hợp thành trên giá)</p>

Cho monoid giao hoán $$(M,\star,e)$$ và một họ $$(a_i)_{i\in I}$$, với tập chỉ số $$I$$ bất kỳ. **Giá** (support) của họ là

$$
\operatorname{supp}(a)=\{i\in I\mid a_i\ne e\}.
$$

Nếu $$\operatorname{supp}(a)$$ hữu hạn, ta nói họ có **giá hữu hạn** (finite support) và đặt

$$
\underset{i\in I}{\mathop{\star}}\,a_i
=\underset{i\in\operatorname{supp}(a)}{\mathop{\star}}\,a_i.
$$

Công thức cũng cho kết quả $$e$$ khi giá rỗng. Trong ký hiệu cộng, giá gồm các chỉ số có giá trị khác $$0$$. Trong ký hiệu nhân, giá gồm các chỉ số có giá trị khác $$1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Gom và hợp thành các họ có giá hữu hạn)</p>

Cho họ có giá hữu hạn $$(a_i)_{i\in I}$$. Nếu $$I$$ là hợp rời của các $$I_\lambda$$, với $$\lambda\in L$$, thì họ các kết quả hợp thành trong từng khối cũng có giá hữu hạn và

$$
\underset{i\in I}{\mathop{\star}}\,a_i
=
\underset{\lambda\in L}{\mathop{\star}}
\left(\underset{i\in I_\lambda}{\mathop{\star}}\,a_i\right).
$$

Với một họ có giá hữu hạn khác $$(b_i)_{i\in I}$$, họ $$(a_i\star b_i)_{i\in I}$$ có giá hữu hạn và

$$
\underset{i\in I}{\mathop{\star}}\,(a_i\star b_i)
=
\left(\underset{i\in I}{\mathop{\star}}\,a_i\right)
\star
\left(\underset{i\in I}{\mathop{\star}}\,b_i\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$S=\operatorname{supp}(a)$$. Chỉ những khối gặp $$S$$ mới có thể cho kết quả khác $$e$$. Số khối như vậy hữu hạn vì mỗi phần tử của $$S$$ thuộc đúng một khối. Áp dụng định lý gom theo phân hoạch (partition) cho các tập hữu hạn $$S\cap I_\lambda$$ để được đẳng thức đầu. Với hai họ, dùng tập hữu hạn $$S\cup\operatorname{supp}(b)$$. Các chỉ số bên ngoài tập này đều cho $$a_i\star b_i=e$$. Bên trong tập, dùng tính kết hợp và giao hoán để gom các $$a_i$$ vào một khối và các $$b_i$$ vào khối kia.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Nguyên lý Fubini cho họ có giá hữu hạn)</p>

Cho $$I,J$$ là hai tập và $$D\subseteq I\times J$$. Nếu họ $$(a_{ij})_{(i,j)\in D}$$ trong một monoid cộng giao hoán có giá hữu hạn, thì các tổng dưới đây đều xác định và bằng nhau.

$$
\sum_{(i,j)\in D}a_{ij}
=\sum_{i\in I}\ \sum_{j:\,(i,j)\in D}a_{ij}
=\sum_{j\in J}\ \sum_{i:\,(i,j)\in D}a_{ij}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi hàng và mỗi cột chỉ chứa hữu hạn phần tử khác $$0$$. Hơn nữa, chỉ hữu hạn hàng và cột gặp giá của họ ban đầu. Áp dụng mệnh đề gom khối lần lượt theo hai cách phân hoạch $$D$$ để thu được hai đẳng thức.

</details>

**Nhận xét 3 (Vai trò của giá hữu hạn)**

Tập chỉ số có thể vô hạn, nhưng phép hợp thành ở đây vẫn thực hiện qua một số hữu hạn phần tử. Nếu giá vô hạn, muốn gán giá trị cho tổng hoặc tích cần thêm một khái niệm tích lũy, chẳng hạn giới hạn trong một không gian có cấu trúc thích hợp.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tồn tại và duy nhất của biểu diễn theo cơ số (base expansion))</p>

Cố định số nguyên $$q\ge2$$. Đặt $$D_q=\{0,1,\ldots,q-1\}$$ và gọi $$\mathcal D_q$$ là tập các dãy $$(d_k)_{k\in\mathbb N}$$ có giá hữu hạn với $$d_k\in D_q$$, trong đó $$\mathbb N$$ chứa $$0$$. Ánh xạ

$$
\Phi_q\colon \mathcal D_q\longrightarrow\mathbb N,\qquad
\Phi_q((d_k)_{k\in\mathbb N})=\sum_{k\ge0}d_kq^k
$$

là song ánh (bijection). Với số tự nhiên khác $$0$$, cách viết hữu hạn thông thường lấy chữ số đầu tiên khác $$0$$ tại vị trí có chỉ số lớn nhất.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tồn tại.** Số $$0$$ ứng với dãy toàn chữ số $$0$$. Với $$N>0$$, chia Euclid (Euclidean division) $$N=qQ+r_0$$, với $$0\le r_0<q$$. Vì $$Q<N$$, quy nạp mạnh cho phép viết $$Q=\sum_{k\ge0}c_kq^k$$ bằng hữu hạn chữ số khác $$0$$. Nhân biểu diễn này với $$q$$ rồi cộng $$r_0$$. Khi đó $$d_0=r_0$$ và $$d_{k+1}=c_k$$. Dãy mới vẫn có giá hữu hạn.

**Duy nhất.** Nếu hai dãy biểu diễn cùng một số, lấy phần dư theo $$q$$ cho $$d_0=d'_0$$ vì cả hai đều nằm từ $$0$$ đến $$q-1$$. Bỏ số hạng chung rồi chia cho $$q$$, ta được đẳng thức giữa hai biểu diễn đã dịch chỉ số. Lặp lại, ta lần lượt có $$d_1=d'_1,d_2=d'_2,\ldots$$. Hai dãy trùng nhau tại mọi chỉ số.

</details>

**Ví dụ 3 (Đổi từ cơ số mười sang cơ số hai)**

Chia liên tiếp $$45$$ và các thương cho $$2$$. Các số dư xuất hiện theo thứ tự từ chữ số thấp nhất đến chữ số cao nhất.

$$
\begin{aligned}
45&=2\cdot22+1, &22&=2\cdot11+0,\\
11&=2\cdot5+1,  &5&=2\cdot2+1,\\
2&=2\cdot1+0,   &1&=2\cdot0+1.
\end{aligned}
$$

Đọc các số dư theo thứ tự ngược lại cho $$(101101)_2$$. Kiểm tra lại bằng $$2^5+2^3+2^2+1=45$$. Để biểu diễn một số nguyên âm, dùng biểu diễn của giá trị tuyệt đối rồi đặt dấu trừ phía trước.

## 5. Đếm các cấu hình hữu hạn {#enumeration}

### Quy tắc cộng, quy tắc nhân và giai thừa {#counting-principles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Giai thừa (factorial) và giai thừa giảm)</p>

Với $$n\in\mathbb N$$, đặt $$n!=\prod_{i=1}^{n}i$$, nên $$0!=1$$ và $$n!=n(n-1)!$$ với $$n\ge1$$. Với $$0\le k\le n$$, **giai thừa giảm** (falling factorial) của $$n$$ gồm $$k$$ thừa số liên tiếp, bắt đầu từ $$n$$.

$$
n^{\underline{k}}=n(n-1)\cdots(n-k+1)=\frac{n!}{(n-k)!},
\qquad n^{\underline{0}}=1.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đếm theo phân hoạch và theo các lớp nghịch ảnh)</p>

Nếu một tập hữu hạn $$E$$ là hợp rời của các tập con $$E_i$$ thì $$\lvert E\rvert=\sum_i\lvert E_i\rvert$$. Đặc biệt, với ánh xạ $$f\colon E\to F$$ giữa hai tập hữu hạn,

$$
\lvert E\rvert=\sum_{y\in F}\bigl\lvert f^{-1}(\{y\})\bigr\rvert.
$$

Nếu mỗi nghịch ảnh (preimage) của $$y$$ có đúng $$m$$ phần tử thì $$\lvert E\rvert=m\lvert F\rvert$$. Với các tập hữu hạn $$E_1,\ldots,E_r$$,

$$
\lvert E_1\times\cdots\times E_r\rvert=\prod_{i=1}^r\lvert E_i\rvert.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$\lvert E\rvert=\sum_{x\in E}1$$ rồi gom các số hạng theo từng tập con trong phân hoạch. Các tập $$f^{-1}(\{y\})$$ đôi một rời nhau và hợp lại bằng $$E$$, nên công thức đếm theo nghịch ảnh là một trường hợp của quy tắc cộng (addition rule). Với tích hai tập, chiếu lên tập thứ nhất. Mỗi nghịch ảnh có lực lượng bằng lực lượng của tập thứ hai, nên thu được quy tắc nhân (multiplication rule). Quy nạp theo số thừa số cho tích nhiều tập. Tích của họ rỗng chứa đúng một bộ rỗng, phù hợp với tích rỗng bằng $$1$$.

</details>

### Ánh xạ, đơn ánh và hoán vị {#functions-injections-permutations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số ánh xạ, đơn ánh và song ánh)</p>

Cho tập nguồn có $$k$$ phần tử và tập đích có $$n$$ phần tử. Số ánh xạ từ nguồn vào đích là $$n^k$$. Số đơn ánh (injection) bằng $$n^{\underline{k}}$$ nếu $$k\le n$$, và bằng $$0$$ nếu $$k>n$$. Số song ánh giữa hai tập có cùng $$n$$ phần tử là $$n!$$.

Tương ứng, số cách chọn có thứ tự $$k$$ phần tử từ $$n$$ loại là $$n^k$$ khi cho phép lặp và $$n^{\underline{k}}$$ khi các phần tử phải khác nhau. Một hoán vị của tập có $$n$$ phần tử là một song ánh từ tập đó lên chính nó.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Liệt kê tập nguồn thành $$(x_1,\ldots,x_k)$$. Mỗi ánh xạ tương ứng với đúng một bộ $$(f(x_1),\ldots,f(x_k))$$ trong tích của $$k$$ bản sao của tập đích, nên số ánh xạ là $$n^k$$. Với đơn ánh, có $$n$$ cách chọn ảnh đầu tiên. Sau $$r$$ lựa chọn phân biệt, còn $$n-r$$ cách chọn ảnh kế tiếp. Nhân các số cách cho $$n(n-1)\cdots(n-k+1)$$. Nếu $$k>n$$, không thể gán $$k$$ ảnh phân biệt. Khi $$k=n$$, một đơn ánh dùng đủ $$n$$ giá trị nên là song ánh, và tích rút thành $$n!$$.

Nguồn rỗng có đúng một ánh xạ vào mọi tập đích. Trường hợp cả hai tập rỗng, công thức đếm dùng quy ước $$0^0=1$$ theo nghĩa này.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Lực lượng của tập lũy thừa (power set))</p>

Nếu $$\lvert E\rvert=n$$ thì $$\lvert\mathcal P(E)\rvert=2^n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi tập con $$A\subseteq E$$ xác định một hàm chỉ $$\mathbf 1_A\colon E\to\{0,1\}$$. Ngược lại, từ một hàm $$f$$ vào $$\{0,1\}$$ ta khôi phục tập con $$f^{-1}(\{1\})$$. Hai phép dựng là nghịch đảo của nhau. Áp dụng công thức số ánh xạ với hai giá trị đích.

</details>

### Tổ hợp và hệ số nhị thức {#combinations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số tập con có kích thước cho trước)</p>

Số tập con có $$k$$ phần tử của một tập có $$n$$ phần tử là hệ số nhị thức (binomial coefficient)

$$
\binom nk=\frac{n^{\underline{k}}}{k!}
=\frac{n!}{k!(n-k)!}\qquad(0\le k\le n).
$$

Quy ước $$\binom nk=0$$ nếu $$k<0$$ hoặc $$k>n$$, với $$n\ge0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Gửi mỗi bộ $$k$$ phần tử phân biệt vào tập các phần tử của bộ đó. Với một tập con $$S$$ có $$k$$ phần tử, nghịch ảnh của $$S$$ gồm tất cả các cách liệt kê $$S$$, có đúng $$k!$$ cách. Nhân số tập con với $$k!$$ cho số bộ có thứ tự, tức $$n^{\underline{k}}$$. Chia cho $$k!$$ cho công thức. Quy ước $$0!=1$$ khớp với việc có đúng một tập con rỗng.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đối xứng, hệ thức Pascal và tổng theo hàng)</p>

$$
\begin{aligned}
\binom nk&=\binom n{n-k} &&(0\le k\le n),\\
\binom nk&=\binom{n-1}{k}+\binom{n-1}{k-1} &&(n\ge1),\\
\sum_{k=0}^{n}\binom nk&=2^n &&(n\ge0).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép lấy phần bù ghép mỗi tập con $$k$$ phần tử với một tập con $$n-k$$ phần tử, cho tính đối xứng. Để có hệ thức Pascal (Pascal’s identity), cố định $$x\in E$$. Những tập con $$k$$ phần tử không chứa $$x$$ là các tập con $$k$$ phần tử của $$E\setminus\{x\}$$. Những tập con chứa $$x$$ tương ứng với các tập con $$k-1$$ phần tử của $$E\setminus\{x\}$$ bằng cách bỏ $$x$$. Cộng số cách thuộc hai loại. Cuối cùng, các kích thước $$k=0,\ldots,n$$ chia $$\mathcal P(E)$$ thành các lớp rời nhau, nên tổng theo hàng bằng $$\lvert\mathcal P(E)\rvert=2^n$$.

</details>

**Nhận xét 4 (Tính hệ số nhị thức theo hàng)**

Bắt đầu với hàng $$n=0$$ chỉ có số $$1$$. Hệ thức Pascal dựng hàng tiếp theo bằng cách cộng hai ô liền kề của hàng trước, với giá trị $$0$$ bên ngoài hàng. Chẳng hạn, hàng $$n=4$$ là $$1,4,6,4,1$$. Ngoài ra, công thức giai thừa cho

$$
\frac{\binom n{k+1}}{\binom nk}=\frac{n-k}{k+1}\qquad(0\le k<n).
$$

Tỷ số lớn hơn $$1$$ khi $$2k+1<n$$, bằng $$1$$ khi $$2k+1=n$$ và nhỏ hơn $$1$$ khi $$2k+1>n$$. Do đó hàng chẵn đạt cực đại ở ô giữa. Hàng lẻ đạt cực đại ở hai ô giữa.

### Tổ hợp có lặp (combination with repetition) {#combinations-with-repetition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đếm các bộ số nguyên không âm có tổng cho trước)</p>

Cho $$n\ge1$$ và $$k\ge0$$. Khi đó

$$
\begin{aligned}
\left\lvert\{(a_1,\ldots,a_n)\in\mathbb N^n\mid a_1+\cdots+a_n\le k\}\right\rvert
&=\binom{n+k}{n},\\
\left\lvert\{(a_1,\ldots,a_n)\in\mathbb N^n\mid a_1+\cdots+a_n=k\}\right\rvert
&=\binom{n+k-1}{n-1}=\binom{n+k-1}{k}.
\end{aligned}
$$

Công thức thứ hai đếm các cách chọn $$k$$ phần tử từ $$n$$ loại, cho phép lặp và bỏ qua thứ tự. Tọa độ $$a_i$$ ghi số lần chọn loại thứ $$i$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với bộ $$(a_1,\ldots,a_n)$$ có tổng không quá $$k$$, đặt $$s_i=i+\sum_{j=1}^i a_j$$. Vì $$s_i-s_{i-1}=1+a_i$$ với $$s_0=0$$, ta có $$1\le s_1<\cdots<s_n\le n+k$$. Gửi bộ ban đầu đến tập con $$\{s_1,\ldots,s_n\}$$. Ngược lại, liệt kê một tập con $$n$$ phần tử của $$\{1,\ldots,n+k\}$$ theo thứ tự tăng và đặt $$a_i=s_i-s_{i-1}-1$$. Các $$a_i$$ không âm và tổng của chúng là $$s_n-n\le k$$. Hai phép dựng là nghịch đảo, cho công thức thứ nhất.

Nếu tổng đúng bằng $$k$$, ta có $$s_n=n+k$$. Điểm cuối được xác định, nên chỉ còn chọn $$n-1$$ phần tử từ $$\{1,\ldots,n+k-1\}$$. Đếm các tập con như vậy cho công thức thứ hai.

</details>

**Ví dụ 4 (Phân phối vật giống nhau và đếm đơn thức)**

Có $$\binom{6+3-1}{3-1}=\binom82=28$$ cách phân phối $$6$$ vật giống nhau vào $$3$$ hộp phân biệt. Nếu mỗi hộp phải có ít nhất một vật, đặt $$b_i=a_i-1$$. Khi đó $$b_1+b_2+b_3=3$$ và $$b_i\ge0$$, nên số cách còn $$\binom52=10$$. Lập luận tương tự cho $$n$$ hộp và $$k\ge n$$ vật cho $$\binom{k-1}{n-1}$$ cách khi mọi hộp đều có vật.

Tương tự, đơn thức (monomial) $$X_1^{a_1}\cdots X_n^{a_n}$$ có bậc đúng bằng $$k$$ khi $$\sum_i a_i=k$$. Vì vậy có $$\binom{n+k-1}{k}$$ đơn thức bậc $$k$$ và $$\binom{n+k}{k}$$ đơn thức bậc không quá $$k$$.

**Nhận xét 5 (Chọn đúng mô hình đếm)**

Với $$n$$ loại và $$k$$ lần chọn, trước hết xác định thứ tự có phân biệt kết quả hay không và có được chọn lại một loại hay không. Bốn trường hợp cho bốn công thức dưới đây, với $$n\ge1$$.

| Cách chọn | Cho phép lặp | Số cách |
| --- | --- | --- |
| Có thứ tự | Có | $$n^k$$ |
| Có thứ tự | Không | $$n^{\underline{k}}$$ nếu $$k\le n$$, bằng $$0$$ nếu $$k>n$$ |
| Không xét thứ tự | Có | $$\binom{n+k-1}{k}$$ |
| Không xét thứ tự | Không | $$\binom nk$$ |

### Tính tổng lũy thừa bằng hệ số nhị thức {#sums-of-powers}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hệ số nhị thức tổng quát) (generalized binomial coefficient)</p>

Với $$x\in\mathbb C$$ và $$j\in\mathbb N$$, đặt

$$
\binom{x}{0}=1,\qquad
\binom{x}{j}=\frac{x(x-1)\cdots(x-j+1)}{j!}\quad(j\ge1).
$$

Với $$x=n\in\mathbb N$$, định nghĩa này trùng công thức đếm tập con. Nếu $$j>n$$ thì tử số chứa thừa số $$n-n=0$$. Với $$j$$ cố định, $$\binom{x}{j}$$ là đa thức bậc $$j$$ theo $$x$$, có hệ số đầu (leading coefficient) bằng $$1/j!$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hai đẳng thức dùng để tính tổng)</p>

Với mọi $$x\in\mathbb C$$ và $$j\ge0$$,

$$
\begin{aligned}
\binom{x+1}{j+1}-\binom{x}{j+1}&=\binom{x}{j},\\
x\binom{x}{j}&=j\binom{x}{j}+(j+1)\binom{x}{j+1}.
\end{aligned}
$$

Đặc biệt, cộng đẳng thức thứ nhất tại các số nguyên liên tiếp cho

$$
\sum_{k=0}^{n}\binom{k}{j}=\binom{n+1}{j+1}\qquad(n\ge0).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đẳng thức thứ nhất là hệ thức Pascal khi $$x$$ là số tự nhiên. Hai vế đều là đa thức theo $$x$$ và bằng nhau tại vô hạn điểm, nên đồng nhất trên $$\mathbb C$$. Với đẳng thức thứ hai, viết $$x=j+(x-j)$$ rồi dùng $$(x-j)\binom{x}{j}=(j+1)\binom{x}{j+1}$$, theo định nghĩa tích. Cuối cùng,

$$
\sum_{k=0}^{n}\binom{k}{j}
=\sum_{k=0}^{n}\left(\binom{k+1}{j+1}-\binom{k}{j+1}\right)
=\binom{n+1}{j+1}-\binom{0}{j+1}
=\binom{n+1}{j+1}.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Biểu diễn tổng lũy thừa dưới dạng đa thức)</p>

Đặt $$c_{0,0}=1$$ và $$c_{p,j}=0$$ với $$j<0$$ hoặc $$j>p$$. Các hệ số còn lại được dựng theo quy tắc

$$
c_{p+1,j}=j(c_{p,j}+c_{p,j-1})\qquad(0\le j\le p+1).
$$

Với mỗi $$p\ge0$$, đồng nhất thức đa thức dưới đây biểu diễn lũy thừa theo các hệ số nhị thức.

$$
x^p=\sum_{j=0}^{p}c_{p,j}\binom{x}{j}.
$$

Với $$p\ge1$$, suy ra

$$
\sum_{k=1}^{n} k^p=\sum_{j=0}^{p}c_{p,j}\binom{n+1}{j+1}.
$$

Vế phải là một đa thức theo $$n$$ bậc $$p+1$$ với hệ số đầu $$1/(p+1)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khi $$p=0$$, đa thức hằng $$1$$ bằng $$\binom{x}{0}$$. Giả sử đã khai triển được $$x^p$$. Nhân đẳng thức với $$x$$ rồi dùng công thức nhân một hệ số nhị thức với $$x$$.

$$
\begin{aligned}
x^{p+1}
&=\sum_{j=0}^{p}c_{p,j}
  \left(j\binom{x}{j}+(j+1)\binom{x}{j+1}\right)\\
&=\sum_{j=0}^{p+1}j(c_{p,j}+c_{p,j-1})\binom{x}{j}.
\end{aligned}
$$

Ở dòng cuối, đổi chỉ số của phần chứa $$\binom{x}{j+1}$$ rồi gom hệ số của cùng một đa thức. Điều này cho đúng quy tắc đệ quy. Với $$p\ge1$$, số hạng $$k=0$$ của tổng lũy thừa (power sum) bằng $$0$$, nên có thể cộng từ $$0$$ đến $$n$$. Đổi thứ tự hai tổng hữu hạn và dùng công thức tổng theo cột của hệ số nhị thức.

Cuối cùng, quy tắc đệ quy cho $$c_{p+1,p+1}=(p+1)c_{p,p}$$, nên $$c_{p,p}=p!$$. Chỉ số hạng $$p!\binom{n+1}{p+1}$$ có bậc $$p+1$$. Hệ số đầu của nó là $$p!/(p+1)!=1/(p+1)$$.

</details>

**Ví dụ 5 (Tổng bình phương và tổng lập phương)**

Từ $$c_{0,0}=1$$, công thức đệ quy cho các hàng hệ số dưới đây, bắt đầu từ $$j=0$$.

$$
\begin{array}{crrrr}
p&c_{p,0}&c_{p,1}&c_{p,2}&c_{p,3}\\ \hline
1&0&1&0&0\\
2&0&1&2&0\\
3&0&1&6&6
\end{array}
$$

Hàng $$p=2$$ cho $$k^2=\binom{k}{1}+2\binom{k}{2}$$. Cộng hai cột rồi rút gọn,

$$
\begin{aligned}
\sum_{k=1}^{n}k^2
&=\binom{n+1}{2}+2\binom{n+1}{3}\\
&=\frac{n(n+1)}2+\frac{n(n+1)(n-1)}3
=\frac{n(n+1)(2n+1)}6.
\end{aligned}
$$

Với $$p=3$$, áp dụng cùng cách tính cho ba cột khác $$0$$.

$$
\begin{aligned}
\sum_{k=1}^{n}k^3
&=\binom{n+1}{2}+6\binom{n+1}{3}+6\binom{n+1}{4}\\
&=n(n+1)\left(\frac12+(n-1)+\frac{(n-1)(n-2)}4\right)
=\left(\frac{n(n+1)}2\right)^2.
\end{aligned}
$$

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương III, §§ III.1–III.4, tr. 86–106.
