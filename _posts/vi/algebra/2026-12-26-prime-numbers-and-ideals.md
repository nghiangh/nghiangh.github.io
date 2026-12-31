---
title: "Số nguyên tố"
slug: prime-numbers-and-ideals
topics: [algebra]
order: 100
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Với số nguyên dương $$p>1$$, điều kiện $$p\mid ab$$ cũng là điều kiện $$ab\in p\mathbb Z$$. Vậy khi nào một tích thuộc $$p\mathbb Z$$ buộc ít nhất một thừa số thuộc ideal ấy? Câu hỏi này dẫn đến khái niệm ideal nguyên tố. Trong $$\mathbb Z$$, nó còn liên hệ với việc $$\mathbb Z/p\mathbb Z$$ là một trường. Khi phân tích một số nguyên thành thừa số, số mũ của mỗi số nguyên tố có thể đọc từ các quan hệ bao hàm giữa những ideal chính. Nội dung bài viết này mục đích để bổ sung thêm các khía cạnh cho sinh viên làm quen và nắm rõ ngôn ngữ của cấu trúc vành và số học trong $$\mathbb Z$$, sinh viên có thể bỏ qua nội dung này nếu không hoàn toàn có hứng thú.

## 2. Ideal nguyên tố và ideal tối đại {#prime-and-maximal-ideals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ideal nguyên tố và ideal tối đại)</p>

Cho $$R$$ là vành giao hoán có đơn vị và $$I\subsetneq R$$ là một ideal thực sự (proper ideal). Ta gọi $$I$$ là **ideal nguyên tố** (prime ideal) nếu

$$
\forall a,b\in R,\qquad ab\in I\ \Longrightarrow\ a\in I\ \text{hoặc}\ b\in I.
$$

Ta gọi $$I$$ là **ideal tối đại** (maximal ideal) nếu với mọi ideal $$J$$ của $$R$$,

$$
I\subseteq J\subseteq R\ \Longrightarrow\ J=I\ \text{hoặc}\ J=R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nhận biết ideal nguyên tố và tối đại qua vành thương)</p>

Với mọi ideal thực sự $$I$$ của $$R$$,

$$
\begin{aligned}
I\text{ nguyên tố}&\quad\Longleftrightarrow\quad R/I\text{ là vành nguyên},\\
I\text{ tối đại}&\quad\Longleftrightarrow\quad R/I\text{ là trường}.
\end{aligned}
$$

Do mỗi trường là một vành nguyên, mọi ideal tối đại đều nguyên tố.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Ideal nguyên tố.** Viết $$[a]=a+I$$ trong vành thương (quotient ring). Vì $$I$$ thực sự, $$[1_R]\ne[0_R]$$. Điều kiện $$[a][b]=[0_R]$$ tương đương với $$ab\in I$$. Tương tự, $$[a]=[0_R]$$ tương đương với $$a\in I$$. Do đó tiêu chuẩn nguyên tố chính là điều kiện tích của hai lớp chỉ bằng không khi ít nhất một lớp bằng không.

**Ideal tối đại.** Nếu $$I$$ tối đại và $$[a]\ne[0_R]$$ thì $$a\notin I$$. Ideal $$I+(a)$$ chứa thực sự $$I$$, nên bằng $$R$$. Vì vậy có $$b\in R$$ và $$x\in I$$ sao cho $$1_R=x+ba$$. Lấy lớp theo $$I$$ cho $$[b][a]=[1_R]$$. Mọi lớp khác không đều khả nghịch, nên vành thương là trường.

Ngược lại, giả sử $$R/I$$ là trường và $$J$$ chứa thực sự $$I$$. Lấy $$a\in J\setminus I$$. Vì $$[a]$$ có nghịch đảo, tồn tại $$b\in R$$ sao cho $$1_R-ba\in I\subseteq J$$. Đồng thời $$ba\in J$$ vì $$J$$ là ideal. Cộng hai phần tử này cho $$1_R\in J$$, nên $$J=R$$.

</details>

**Ví dụ 1 (Một ideal nguyên tố trong ℤ[X])**

Xét ideal $$(X)$$ của vành đa thức $$\mathbb Z[X]$$. Ánh xạ $$f(X)\mapsto f(0)$$ toàn ánh lên $$\mathbb Z$$, với hạt nhân là $$(X)$$. Một lớp theo $$(X)$$ được xác định duy nhất bởi hệ số tự do, nên $$\mathbb Z[X]/(X)\cong\mathbb Z$$. Vì $$\mathbb Z$$ là vành nguyên, $$(X)$$ là ideal nguyên tố. Ideal $$(X)$$ nằm thực sự trong $$(2,X)$$, và $$(2,X)$$ vẫn thực sự vì đa thức $$1$$ có hệ số tự do lẻ. Do đó $$(X)$$ chưa tối đại.

## 3. Phần tử nguyên tố và số nguyên tố {#prime-elements-and-integers}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phần tử bất khả quy và phần tử nguyên tố)</p>

Trong một vành nguyên $$R$$, xét $$a\ne0_R$$ không khả nghịch. Ta gọi $$a$$ là **phần tử bất khả quy** (irreducible element) nếu mỗi phân tích $$a=bc$$ buộc ít nhất một trong $$b,c$$ khả nghịch. Ta gọi $$a$$ là **phần tử nguyên tố** (prime element) nếu

$$
\forall b,c\in R,\qquad a\mid bc\ \Longrightarrow\ a\mid b\ \text{hoặc}\ a\mid c.
$$

Trong $$\mathbb N$$, **số nguyên tố** (prime number) là số $$p\ge2$$ có đúng hai ước dương là $$1$$ và $$p$$. Tương đương, $$p$$ bất khả quy trong $$\mathbb Z$$. Với số nguyên khác không có thể âm, phần tử bất khả quy của $$\mathbb Z$$ chính là các số $$\pm p$$ với $$p$$ nguyên tố.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phần tử nguyên tố, ideal chính và tính bất khả quy)</p>

Cho $$a\in R$$ khác không và không khả nghịch trong một vành nguyên. Khi đó $$a$$ là phần tử nguyên tố đúng khi ideal chính $$(a)$$ là ideal nguyên tố. Mọi phần tử nguyên tố đều bất khả quy. Nếu $$R$$ là vành nguyên chính (principal ideal domain, PID) thì ba điều kiện sau tương đương.

$$
a\text{ bất khả quy}
\quad\Longleftrightarrow\quad
(a)\text{ tối đại}
\quad\Longleftrightarrow\quad
(a)\text{ nguyên tố}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Điều kiện $$a\mid bc$$ đồng nghĩa $$bc\in(a)$$, và tương tự cho từng thừa số. Vì $$a$$ không khả nghịch, $$(a)$$ là ideal thực sự, nên hai định nghĩa nguyên tố trùng nhau. Nếu $$a$$ nguyên tố và $$a=bc$$, ta có $$a\mid b$$ hoặc $$a\mid c$$. Trong trường hợp $$b=ar$$, thế vào $$a=bc$$ cho $$a=arc$$. Giản ước $$a\ne0_R$$ cho $$rc=1_R$$, tức $$c$$ khả nghịch. Trường hợp $$a\mid c$$ cho $$b$$ khả nghịch theo cách tương tự.

Giả sử $$R$$ là vành nguyên chính và $$a$$ bất khả quy. Nếu $$J$$ là một ideal chứa $$(a)$$ thì $$J=(b)$$ với một $$b\in R$$. Từ $$a\in(b)$$, viết $$a=bc$$. Nếu $$b$$ khả nghịch thì $$J=R$$. Nếu $$c$$ khả nghịch thì $$a,b$$ sinh cùng ideal và $$J=(a)$$. Do đó $$(a)$$ tối đại. Ideal tối đại là ideal nguyên tố theo tiêu chuẩn vành thương, còn tính nguyên tố của $$(a)$$ kéo theo $$a$$ bất khả quy như trên.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số nguyên tố và các ideal của ℤ)</p>

Cho $$n\ge2$$. Các điều kiện sau tương đương.

$$
\begin{gathered}
n\text{ là số nguyên tố}
\quad\Longleftrightarrow\quad n\mathbb Z\text{ tối đại}
\quad\Longleftrightarrow\quad n\mathbb Z\text{ nguyên tố},\\
\mathbb Z/n\mathbb Z\text{ là trường}
\quad\Longleftrightarrow\quad \mathbb Z/n\mathbb Z\text{ là vành nguyên}.
\end{gathered}
$$

Dòng thứ nhất và dòng thứ hai tương đương qua tiêu chuẩn vành thương. Với $$p$$ nguyên tố, ký hiệu $$\mathbb F_p=\mathbb Z/p\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi ideal của $$\mathbb Z$$ có dạng $$d\mathbb Z$$ với duy nhất một $$d\ge0$$. Với $$n\ge2$$, các ideal chứa $$n\mathbb Z$$ tương ứng với các ước dương $$d$$ của $$n$$, vì $$n\mathbb Z\subseteq d\mathbb Z$$ đúng khi $$d\mid n$$. Hai đầu là $$n\mathbb Z$$, ứng với $$d=n$$, và cả vành $$\mathbb Z$$, ứng với $$d=1$$. Vậy $$n\mathbb Z$$ tối đại đúng khi $$n$$ chỉ có hai ước dương ấy. Các tương đương còn lại theo từ mệnh đề trên và tiêu chuẩn vành thương.

</details>

**Nhận xét 1 (Ideal không và các ideal nguyên tố khác không của ℤ)**

Ideal $$0\mathbb Z$$ nguyên tố vì vành thương theo nó là $$\mathbb Z$$. Nó nằm thực sự trong $$2\mathbb Z\subsetneq\mathbb Z$$, nên chưa tối đại. Do mọi ideal của $$\mathbb Z$$ có phần tử sinh không âm, các ideal nguyên tố khác không chính là $$p\mathbb Z$$ với $$p$$ nguyên tố. Đây cũng là toàn bộ các ideal tối đại của $$\mathbb Z$$.

**Ví dụ 2 (Hai phép tính trong vành lớp dư)**

Trong $$\mathbb Z/6\mathbb Z$$, các lớp $$[2]$$ và $$[3]$$ khác không nhưng $$[2][3]=[0]$$. Điều này tương ứng với $$2\cdot3\in6\mathbb Z$$ dù từng thừa số nằm ngoài ideal ấy. Trong $$\mathbb F_7$$, lớp $$[5]$$ là nghịch đảo của $$[3]$$ vì $$3\cdot5\equiv1\pmod7$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nguyên tố cùng nhau và tính chia hết của tích)</p>

Nếu $$p$$ nguyên tố và $$a\notin p\mathbb Z$$ thì $$(p)+(a)=\mathbb Z$$, hay $$\gcd(p,a)=1$$. Đặc biệt, hai số nguyên tố phân biệt nguyên tố cùng nhau. Ngoài ra, với một tích hữu hạn,

$$
p\mid a_1a_2\cdots a_s
\quad\Longleftrightarrow\quad
\exists i\in\{1,\ldots,s\},\ p\mid a_i.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ideal $$(p)+(a)$$ chứa $$a\notin(p)$$, nên chứa thực sự ideal tối đại $$(p)$$ và phải bằng $$\mathbb Z$$. Vì $$1\in(p)+(a)$$, tồn tại $$u,v\in\mathbb Z$$ sao cho $$up+va=1$$. Mọi ước chung của $$p,a$$ chia $$1$$, nên ƯCLN của chúng bằng $$1$$. Nếu $$p,q$$ nguyên tố và phân biệt thì $$p\nmid q$$, nên kết luận áp dụng cho cặp ấy. Đối với tích, dùng tính nguyên tố của $$(p)$$ để tách thừa số đầu và tích các thừa số còn lại, rồi quy nạp theo $$s$$. Chiều ngược lại theo từ tính chia hết.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ước nguyên tố và tính vô hạn của tập số nguyên tố)</p>

Mỗi số tự nhiên $$n\ge2$$ có ít nhất một ước nguyên tố. Tập các số nguyên tố là vô hạn.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$p$$ là ước dương nhỏ nhất của $$n$$ lớn hơn $$1$$. Tập các ước như vậy có chứa $$n$$. Nếu $$p$$ có một ước $$d$$ thỏa $$1<d<p$$ thì $$d\mid n$$, trái với tính nhỏ nhất của $$p$$. Vậy $$p$$ là số nguyên tố.

Giả sử danh sách $$p_1,\ldots,p_s$$ chứa mọi số nguyên tố. Số $$N=1+p_1\cdots p_s$$ có lớp bằng $$1$$ theo từng ideal $$p_i\mathbb Z$$. Vậy nó nằm ngoài mọi ideal trong danh sách ấy. Nhưng $$N\ge2$$ nên có ước nguyên tố $$q$$, tức $$N\in q\mathbb Z$$. Số $$q$$ không thể nằm trong danh sách, một mâu thuẫn.

</details>

## 4. Trường nguyên tố, Fermat và Wilson {#prime-fields}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Fermat nhỏ và định lý Wilson)</p>

Nếu $$p$$ nguyên tố thì mọi $$a\notin p\mathbb Z$$ thỏa

$$
a^{p-1}\equiv1\pmod p.
$$

Tương đương, $$a^p-a\in p\mathbb Z$$ với mọi số nguyên $$a$$. Ngoài ra, với mọi $$n\ge2$$,

$$
n\text{ là số nguyên tố}\quad\Longleftrightarrow\quad(n-1)!\equiv-1\pmod n.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Fermat.** Đặt $$P$$ là tích của $$p-1$$ phần tử khác không trong $$\mathbb F_p$$. Nhân mỗi phần tử với lớp $$[a]$$ hoán vị tập các phần tử khác không, vì $$[a]$$ có nghịch đảo. Do đó $$[a]^{p-1}P=P$$. Tích $$P$$ khả nghịch, nên $$[a]^{p-1}=1$$. Nhân với $$[a]$$ cho $$[a]^p=[a]$$. Đẳng thức cuối cũng đúng với $$[a]=0$$. Ngược lại, khi $$[a]\ne0$$, chia đẳng thức cuối cho $$[a]$$ để trở về dạng ban đầu.

**Wilson.** Với $$p$$ nguyên tố lẻ, ghép mỗi phần tử khác không trong $$\mathbb F_p$$ với nghịch đảo của nó. Các cặp gồm hai phần tử phân biệt có tích $$1$$. Phần tử tự nghịch đảo thỏa $$x^2=1$$, tức $$(x-1)(x+1)=0$$. Vì $$\mathbb F_p$$ là vành nguyên, chỉ có $$x=1$$ và $$x=-1$$. Tích tất cả phần tử khác không vì thế bằng $$-1$$, tức $$(p-1)!\equiv-1\pmod p$$. Với $$p=2$$, kết quả đúng vì $$1\equiv-1\pmod2$$.

Theo chiều ngược lại, nếu $$n$$ có ước $$d$$ với $$1<d<n$$ thì $$d$$ chia $$(n-1)!$$. Nếu đồng thời $$n\mid((n-1)!+1)$$, ta có $$d\mid((n-1)!+1)$$. Lấy hiệu cho $$d\mid1$$, trái với $$d>1$$. Do đó $$n$$ nguyên tố.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đặc số và trường con nguyên tố)</p>

Cho một trường $$K$$. Ánh xạ $$\iota\colon\mathbb Z\to K$$, $$n\mapsto n1_K$$, là đồng cấu vành bảo toàn đơn vị. **Đặc số** (characteristic) của $$K$$ là số nguyên không âm $$c$$ thỏa $$\ker\iota=c\mathbb Z$$. **Trường con nguyên tố** (prime subfield) của $$K$$ là trường con nhỏ nhất của $$K$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hạt nhân của ánh xạ từ ℤ xác định trường con nguyên tố)</p>

Đặc số của một trường là $$0$$ hoặc một số nguyên tố $$p$$. Nếu đặc số bằng $$0$$, trường con nguyên tố đẳng cấu với $$\mathbb Q$$. Nếu đặc số bằng $$p$$, trường con nguyên tố đẳng cấu với $$\mathbb F_p$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$ab\in\ker\iota$$ thì $$\iota(a)\iota(b)=0$$. Vì $$K$$ là trường, một trong hai ảnh bằng $$0$$, nên $$a\in\ker\iota$$ hoặc $$b\in\ker\iota$$. Hạt nhân thực sự vì $$\iota(1)=1_K\ne0_K$$. Do đó nó là ideal nguyên tố của $$\mathbb Z$$, tức $$0\mathbb Z$$ hoặc $$p\mathbb Z$$ với $$p$$ nguyên tố.

Nếu hạt nhân là $$p\mathbb Z$$, phép gán $$[n]\mapsto n1_K$$ cho một đẳng cấu từ $$\mathbb F_p$$ lên ảnh của $$\iota$$. Ảnh này là một trường. Mọi trường con của $$K$$ chứa $$1_K$$ và do đó chứa ảnh của $$\iota$$, nên ảnh là trường con nhỏ nhất.

Nếu hạt nhân là $$0\mathbb Z$$, $$\iota$$ đơn ánh. Với $$b\ne0$$, lớp $$b1_K$$ khác không, nên $$a/b\mapsto(a1_K)(b1_K)^{-1}$$ xác định một phép nhúng của $$\mathbb Q$$ vào $$K$$. Hai phân số bằng nhau có tích chéo bằng nhau, nên chúng cho cùng một ảnh. Ngược lại, hai ảnh bằng nhau cũng cho đẳng thức tích chéo vì $$\iota$$ đơn ánh. Hai quy tắc cộng và nhân của phân số được bảo toàn. Mọi trường con chứa $$\iota(\mathbb Z)$$ cùng nghịch đảo của các phần tử khác không trong đó, nên chứa toàn bộ ảnh của $$\mathbb Q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Phép lấy lũy thừa Frobenius)</p>

Nếu $$K$$ có đặc số $$p>0$$ thì với mọi $$x,y\in K$$,

$$
(x+y)^p=x^p+y^p,\qquad (xy)^p=x^py^p.
$$

Vì vậy $$x\mapsto x^p$$ là một tự đồng cấu vành (ring endomorphism), gọi là **ánh xạ Frobenius** (Frobenius map).

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$1\le k<p$$, ta có $$k\binom pk=p\binom{p-1}{k-1}$$. Vì $$p\nmid k$$ và $$p\mathbb Z$$ nguyên tố, suy ra $$p\mid\binom pk$$. Trong phép khai triển $$(x+y)^p$$, các hệ số giữa do đó bằng $$0$$ trong $$K$$, vì ánh xạ $$\iota$$ có hạt nhân $$p\mathbb Z$$. Chỉ còn $$x^p+y^p$$. Tính nhân theo từ tính giao hoán, còn $$1_K^p=1_K$$.

</details>

## 5. Phân tích thừa số nguyên tố và lũy thừa ideal {#prime-factorization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Số mũ của một số nguyên tố trong một số nguyên)</p>

Cho $$a\in\mathbb Z\setminus\{0\}$$ và một số nguyên tố $$p$$. **Định giá $$p$$-adic** ($$p$$-adic valuation) của $$a$$ là

$$
v_p(a)=\max\{k\in\mathbb N\mid a\in p^k\mathbb Z\}.
$$

Ở đây $$\mathbb N$$ chứa $$0$$. Số mũ $$0$$ luôn thuộc tập lấy cực đại. Nếu $$p^k>\lvert a\rvert$$ thì $$p^k$$ không thể chia $$a$$ vì $$a\ne0$$, nên cực đại tồn tại. **Giá nguyên tố** (prime support) của $$a$$ là tập $$S(a)=\{p\mid p\text{ nguyên tố và }v_p(a)>0\}$$. Tập này hữu hạn vì mọi phần tử đều là ước dương của $$\lvert a\rvert$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý cơ bản của số học)</p>

Mỗi số nguyên khác không có biểu diễn duy nhất

$$
a=\varepsilon\prod_{p\in S(a)}p^{v_p(a)},\qquad \varepsilon\in\{-1,1\}.
$$

Tích rỗng bằng $$1$$, nên công thức bao gồm $$a=\pm1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tồn tại.** Trước hết xét $$n>0$$. Với $$n=1$$ dùng tích rỗng. Với $$n\ge2$$, lấy một ước nguyên tố $$p$$ và viết $$n=pb$$ với $$1\le b<n$$. Theo quy nạp mạnh, $$b$$ là một tích các số nguyên tố, nên $$n$$ cũng vậy. Gom các thừa số bằng nhau để được một tích của các lũy thừa nguyên tố phân biệt. Với $$a<0$$, áp dụng cho $$\lvert a\rvert$$ rồi thêm dấu trừ.

**Tính duy nhất.** Cố định một số nguyên tố $$p$$. Trong một phân tích bất kỳ của $$\lvert a\rvert$$, tách tất cả thừa số $$p$$ để viết $$\lvert a\rvert=p^e b$$. Mỗi thừa số nguyên tố của $$b$$ nằm ngoài $$p\mathbb Z$$. Theo tính nguyên tố của ideal ấy, tích $$b$$ cũng nằm ngoài $$p\mathbb Z$$, kể cả khi $$b=1$$. Vì vậy $$p^e$$ chia $$a$$. Nếu $$p^{e+1}$$ chia $$a$$, giản ước $$p^e$$ trong $$\mathbb Z$$ cho $$p\mid b$$, mâu thuẫn. Do đó $$e=v_p(a)$$, kể cả khi $$p$$ không xuất hiện và $$e=0$$. Số mũ của mỗi $$p$$ và dấu của $$a$$ vì thế đều được xác định.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phân tích của một ideal chính thành tích các ideal nguyên tố)</p>

Với hai ideal $$I,J$$, **tích ideal** (ideal product) $$IJ$$ gồm các tổng hữu hạn của những tích $$xy$$ với $$x\in I,y\in J$$. Với các ideal chính, $$(a)(b)=(ab)$$. Trong $$\mathbb Z$$, viết $$P_p=p\mathbb Z$$ và quy ước $$P_p^0=\mathbb Z$$. Khi đó

$$
P_p^k=p^k\mathbb Z,\qquad
a\mathbb Z=\prod_{p\in S(a)}P_p^{v_p(a)}\quad(a\ne0).
$$

Biểu diễn một ideal khác không dưới dạng tích các lũy thừa của các ideal nguyên tố khác không là duy nhất đến thứ tự. Hơn nữa,

$$
v_p(a)=\max\{k\in\mathbb N\mid a\mathbb Z\subseteq P_p^k\}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tập các tổng dùng để định nghĩa $$IJ$$ là một ideal. Tổng rỗng cho $$0$$, hiệu của hai tổng vẫn có dạng đó, và nhân mỗi hạng tử $$xy$$ với $$r\in R$$ cho $$(rx)y$$ với $$rx\in I$$. Nếu $$x=ra$$ và $$y=sb$$ thì $$xy=(rs)ab\in(ab)$$, nên mọi tổng hữu hạn các tích cũng thuộc $$(ab)$$. Ngược lại, mỗi $$rab=(ra)b$$ là một tích với hai thừa số lần lượt thuộc $$(a)$$ và $$(b)$$. Do đó $$(a)(b)=(ab)$$. Lặp lại cho lũy thừa và áp dụng định lý cơ bản của số học cho $$\lvert a\rvert$$. Các số $$a$$ và $$\lvert a\rvert$$ sinh cùng ideal, vì chúng chỉ khác nhau bởi một đơn vị.

Mỗi ideal khác không trong $$\mathbb Z$$ có đúng một phần tử sinh dương, nên hai phân tích ideal sẽ cho hai phân tích của cùng một số nguyên dương. Tính duy nhất của các số mũ theo từ định lý vừa chứng minh. Cuối cùng, $$a\in p^k\mathbb Z$$ đúng khi mọi bội nguyên của $$a$$ cũng thuộc $$p^k\mathbb Z$$, cho công thức bao hàm.

</details>

## 6. Định giá, ƯCLN, BCNN và hàm phi Euler {#valuations-and-applications}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tích, tính chia hết và bao hàm ideal)</p>

Với $$a,b\in\mathbb Z\setminus\{0\}$$ và mọi số nguyên tố $$p$$,

$$
\begin{aligned}
v_p(ab)&=v_p(a)+v_p(b),\\
a\mid b
&\quad\Longleftrightarrow\quad
\forall p,\ v_p(a)\le v_p(b)
\quad\Longleftrightarrow\quad b\mathbb Z\subseteq a\mathbb Z.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nhân hai phân tích rồi gom các lũy thừa của cùng một $$p$$ cho công thức cộng số mũ. Nếu $$b=ac$$ thì $$v_p(b)=v_p(a)+v_p(c)\ge v_p(a)$$. Ngược lại, nếu mọi hiệu $$v_p(b)-v_p(a)$$ không âm, tích các $$p$$ lũy thừa theo những hiệu này là một số nguyên dương. Gắn dấu của $$b/a$$ cho tích ấy, ta được số nguyên $$c$$ thỏa $$b=ac$$. Tương đương với bao hàm ideal theo từ $$b\in a\mathbb Z$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Số mũ trong tổng và giao các ideal của ℤ)</p>

Với các số nguyên khác không $$a_1,\ldots,a_s$$, đặt

$$
d=\prod_p p^{\min_i v_p(a_i)},\qquad
m=\prod_p p^{\max_i v_p(a_i)}.
$$

Hai tích đều có hữu hạn số mũ khác không. Ta có

$$
a_1\mathbb Z+\cdots+a_s\mathbb Z=d\mathbb Z,\qquad
\bigcap_{i=1}^s a_i\mathbb Z=m\mathbb Z.
$$

Vậy $$d=\gcd(a_1,\ldots,a_s)$$ và $$m=\operatorname{lcm}(a_1,\ldots,a_s)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy số mũ nhỏ nhất bảo đảm $$d\mid a_i$$ với mọi $$i$$. Mỗi ước chung có định giá không vượt quá bất kỳ $$v_p(a_i)$$ nào, nên cũng chia $$d$$. Do đó $$d$$ là ƯCLN, tức phần tử sinh không âm của tổng ideal. Tương tự, lấy số mũ lớn nhất bảo đảm mọi $$a_i$$ chia $$m$$. Một bội chung khác không có định giá ít nhất bằng $$\max_i v_p(a_i)$$ với mọi $$p$$, nên chia hết cho $$m$$. Bội chung $$0$$ cũng chia hết cho $$m$$. Vậy $$m$$ là BCNN và sinh giao các ideal.

</details>

**Ví dụ 3 (Tính tổng và giao của 84ℤ và 90ℤ)**

Ta có $$84=2^2\cdot3\cdot7$$ và $$90=2\cdot3^2\cdot5$$. Lấy số mũ nhỏ nhất hoặc lớn nhất theo từng cột.

| Số nguyên tố $$p$$ | $$2$$ | $$3$$ | $$5$$ | $$7$$ |
| --- | ---: | ---: | ---: | ---: |
| $$v_p(84)$$ | $$2$$ | $$1$$ | $$0$$ | $$1$$ |
| $$v_p(90)$$ | $$1$$ | $$2$$ | $$1$$ | $$0$$ |
| Nhỏ nhất | $$1$$ | $$1$$ | $$0$$ | $$0$$ |
| Lớn nhất | $$2$$ | $$2$$ | $$1$$ | $$1$$ |

$$
84\mathbb Z+90\mathbb Z=6\mathbb Z,\qquad
84\mathbb Z\cap90\mathbb Z=1260\mathbb Z.
$$

Đẳng thức $$6=90-84$$ cũng cho thấy trực tiếp rằng phần tử sinh $$6$$ thuộc tổng.

**Nhận xét 2 (Các ước dương và các ideal nằm trên nℤ)**

Nếu $$n\ge1$$ thì mỗi ước dương $$d$$ của $$n$$ tương ứng với một ideal $$d\mathbb Z$$ chứa $$n\mathbb Z$$. Vì mỗi số mũ của $$d$$ được chọn độc lập từ $$0$$ đến $$v_p(n)$$, số ước dương cũng là số ideal chứa $$n\mathbb Z$$, bằng $$\prod_{p\in S(n)}(v_p(n)+1)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hàm phi Euler khi biết các số mũ nguyên tố)</p>

Cho $$n\ge1$$. Gọi $$\varphi(n)$$ là số lớp khả nghịch theo $$n$$, với quy ước $$\varphi(1)=1$$. Khi đó

$$
\varphi(n)=\prod_{p\in S(n)}p^{v_p(n)-1}(p-1)
=n\prod_{p\in S(n)}\left(1-\frac1p\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong $$\mathbb Z/p^e\mathbb Z$$ với $$e\ge1$$, lớp $$[a]$$ khả nghịch đúng khi $$p\nmid a$$. Thật vậy, nếu $$p\mid a$$ thì mọi tích với $$a$$ vẫn nằm trong $$p\mathbb Z$$ và không thể đồng dư $$1$$ theo $$p^e$$. Nếu $$p\nmid a$$ thì $$\gcd(a,p^e)=1$$ và đẳng thức Bézout cho nghịch đảo. Trong $$p^e$$ lớp, có $$p^{e-1}$$ lớp là bội của $$p$$. Vì thế $$\varphi(p^e)=p^e-p^{e-1}$$.

Các lũy thừa $$p^{v_p(n)}$$ với $$p\in S(n)$$ đôi một nguyên tố cùng nhau. Định lý số dư Trung Hoa cho biết vành lớp dư theo $$n$$ đẳng cấu với tích các vành lớp dư theo từng lũy thừa ấy. Một phần tử trong vành tích khả nghịch đúng khi từng tọa độ khả nghịch, nên số lớp khả nghịch là tích các $$\varphi(p^{v_p(n)})$$. Thế công thức vừa đếm và dùng $$n=\prod_{p\in S(n)}p^{v_p(n)}$$ cho cả hai biểu thức. Với $$n=1$$, hai tích rỗng cho $$1$$.

</details>

**Ví dụ 4 (Đếm các lớp khả nghịch theo 84)**

Từ $$84=2^2\cdot3\cdot7$$, ba thừa số trong công thức lần lượt là $$\varphi(4)=2$$, $$\varphi(3)=2$$ và $$\varphi(7)=6$$. Vậy có $$24$$ lớp khả nghịch.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương IV, §§ IV.4–IV.5, tr. 139–148.
