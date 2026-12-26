---
title: "Số học trong ℤ và ℕ"
slug: integer-arithmetic
topics: [algebra]
order: 90
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Bài viết này tập trung khai thác các tính chất số học có trong $\mathbb Z$ và $\mathbb N$. Mặc dù rất ít sử dụng các tính chất này trong lĩnh vực Khoa học Dữ liệu nhưng các tính chất này cung cấp ý niệm cho các tính chất số học của vành đa thức, nền tảng cho đa thức triệt tiêu và đa thức đặc trưng, sẽ gặp lại trong các nội dung thu gọn ma trận của đại số tuyến tính. Sinh viên có thể bỏ qua nội dung này trong lần đọc đầu tiên và xem lại sau nếu cần thiết.

## 2. Tính chia hết và đồng dư trong ℤ {#congruences}

### Quan hệ chia hết {#divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ước, bội và thương)</p>

Cho $$a,b\in\mathbb Z$$. Ta nói $$a$$ là một **ước** (divisor) của $$b$$, hay $$b$$ chia hết cho $$a$$, nếu tồn tại $$k\in\mathbb Z$$ sao cho

$$
b=ak.
$$

Ta viết $$a\mid b$$. Khi ấy, $$b$$ là một **bội** (multiple) của $$a$$. Nếu thêm $$a\ne0$$ thì hệ số $$k$$ duy nhất và gọi là **thương** (exact quotient) của $$b$$ cho $$a$$. Ký hiệu $$a\mathbb Z=\{ak\mid k\in\mathbb Z\}$$ cho tập các bội của $$a$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Quan hệ chia hết và bao hàm các tập bội)</p>

$$
a\mid b\ \Longleftrightarrow\ b\in a\mathbb Z\ \Longleftrightarrow\ b\mathbb Z\subseteq a\mathbb Z.
$$

Quan hệ chia hết là một **tiền thứ tự** (preorder) trên $$\mathbb Z$$ và một **thứ tự bộ phận** (partial order) trên $$\mathbb N$$. Cụ thể, $$a\mid b$$ và $$b\mid a$$ khi và chỉ khi $$\lvert a\rvert=\lvert b\rvert$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$b=ak$$ thì mọi bội $$bt$$ đều bằng $$a(kt)$$, nên $$b\mathbb Z\subseteq a\mathbb Z$$. Chiều ngược lại dùng $$b\in b\mathbb Z$$. Quan hệ có tính phản xạ vì $$a=a\cdot1$$, và có tính bắc cầu vì một bội của $$ak$$ vẫn là bội của $$a$$. Nếu hai số chia hết lẫn nhau và một số bằng $$0$$ thì cả hai đều bằng $$0$$. Trong trường hợp còn lại, viết $$b=ak$$ và $$a=b\ell$$. Giản ước $$a$$ từ $$a=ak\ell$$ cho $$k\ell=1$$, nên $$k=\pm1$$. Ngược lại, hai số có cùng giá trị tuyệt đối luôn chia hết lẫn nhau. Trên $$\mathbb N$$, điều kiện ấy cho $$a=b$$, tức tính phản đối xứng.

</details>

**Nhận xét 1 (Các trường hợp có số không)**

Ta có $$a\mid0$$ với mọi $$a\in\mathbb Z$$, còn $$0\mid b$$ đúng khi $$b=0$$. Tính chia hết được định nghĩa bằng một đẳng thức nhân, nên hai mệnh đề này có nghĩa ngay cả khi thương thông thường không xác định. Nếu $$a\mid b$$ và $$a\mid c$$ thì $$a\mid(ub+vc)$$ với mọi $$u,v\in\mathbb Z$$.

### Đồng dư và lớp dư {#residue-classes}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đồng dư, module và lớp dư)</p>

Cho số nguyên $$n\ge1$$. Hai số nguyên $$a,b$$ **đồng dư** (congruent) theo **module** (modulus) $$n$$ nếu

$$
a\equiv b\pmod n\ \Longleftrightarrow\ n\mid(a-b)\ \Longleftrightarrow\ a-b\in n\mathbb Z.
$$

Đây là một quan hệ tương đương (equivalence relation). Tập các bội của $$n$$ chứa $$0$$, đóng đối với phép lấy đối và phép cộng, nên lần lượt cho tính phản xạ, đối xứng và bắc cầu. **Lớp dư** (residue class) của $$a$$ là $$[a]_n=a+n\mathbb Z$$. Ký hiệu $$\mathbb Z/n\mathbb Z$$ cho tập các lớp dư.

</div>

**Nhận xét 2 (Module âm và module không)**

Vì $$n\mathbb Z=(-n)\mathbb Z$$, đồng dư theo một module khác $$0$$ trùng với đồng dư theo giá trị tuyệt đối của module đó. Nếu mở rộng định nghĩa bằng $$0\mid(a-b)$$, đồng dư theo $$0$$ chính là quan hệ bằng nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Số dư chuẩn và hệ đại diện đầy đủ)</p>

Mỗi lớp dư theo $$n$$ có duy nhất một đại diện trong $$\{0,\ldots,n-1\}$$. Do đó $$\lvert\mathbb Z/n\mathbb Z\rvert=n$$. Một **hệ đại diện đầy đủ** (complete residue system) theo $$n$$ là tập chứa đúng một đại diện của mỗi lớp. Chẳng hạn, với mọi $$t\in\mathbb Z$$, tập $$\{t,t+1,\ldots,t+n-1\}$$ là một hệ như vậy.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép chia Euclid (Euclidean division) viết $$a=nq+r$$ với $$0\le r<n$$, nên $$[a]_n=[r]_n$$. Hai đại diện $$r,s$$ trong đoạn này có $$\lvert r-s\rvert<n$$. Nếu chúng cùng lớp thì $$n\mid(r-s)$$, buộc $$r=s$$. Cuối cùng, phép tịnh tiến $$[r]_n\mapsto[t+r]_n$$ là song ánh với phép ngược là trừ $$[t]_n$$ theo các đại diện, nên dịch toàn bộ hệ chuẩn cho một hệ đại diện đầy đủ.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Quy tắc tính với đồng dư)</p>

Nếu $$a\equiv a'\pmod n$$ và $$b\equiv b'\pmod n$$, ta có

$$
a\pm b\equiv a'\pm b'\pmod n,\qquad
ab\equiv a'b'\pmod n,\qquad
a^k\equiv (a')^k\pmod n\quad(k\in\mathbb N).
$$

Nếu $$m\ge1$$ chia $$n$$ thì $$a\equiv b\pmod n$$ kéo theo $$a\equiv b\pmod m$$. Với mọi số nguyên $$d\ge1$$,

$$
a\equiv b\pmod n\ \Longleftrightarrow\ da\equiv db\pmod{dn}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Hai hiệu $$a-a'$$ và $$b-b'$$ đều là bội của $$n$$. Cộng hoặc trừ các hiệu cho quy tắc cộng và trừ. Đối với phép nhân, dùng

$$
ab-a'b'=(a-a')b+a'(b-b').
$$

Quy nạp theo $$k$$ cho quy tắc lũy thừa, với $$k=0$$ ứng với $$1$$. Nếu $$m\mid n$$ thì mọi bội của $$n$$ là bội của $$m$$. Cuối cùng, $$d(a-b)=dnq$$ tương đương với $$a-b=nq$$ vì $$d\ne0$$.

</details>

**Nhận xét 3 (Đổi module khi chia đồng dư)**

Nếu $$d\ge1$$ chia cả $$a,b,n$$ thì có thể chia $$a,b$$ cho $$d$$ đồng thời đổi module thành $$n/d$$. Chẳng hạn $$14\equiv2\pmod{12}$$ trở thành $$7\equiv1\pmod6$$. Khi giữ module $$n$$, việc giản ước một thừa số chung cần điều kiện bổ sung. Chẳng hạn $$2\cdot1\equiv2\cdot4\pmod6$$, trong khi $$1,4$$ thuộc hai lớp khác nhau theo $$6$$.

**Ví dụ 1 (Tính số dư bằng một đại diện nhỏ)**

Vì $$7\equiv-1\pmod8$$, ta có $$7^{23}+3\equiv(-1)^{23}+3=2\pmod8$$. Vậy số dư chuẩn bằng $$2$$. Đại diện $$-1$$ thuận tiện để tính lũy thừa, còn $$2$$ nằm trong hệ đại diện chuẩn $$\{0,\ldots,7\}$$.

### Vành thương của các lớp dư {#quotient-ring}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cấu trúc vành của các lớp dư)</p>

Hai phép toán dưới đây cho $$\mathbb Z/n\mathbb Z$$ cấu trúc **vành thương** (quotient ring) giao hoán, với phần tử không $$[0]_n$$ và đơn vị nhân $$[1]_n$$.

$$
[a]_n+[b]_n=[a+b]_n,\qquad
[a]_n[b]_n=[ab]_n.
$$

Phép chiếu chính tắc (canonical projection) $$\pi_n\colon\mathbb Z\to\mathbb Z/n\mathbb Z$$, $$a\mapsto[a]_n$$, là đồng cấu vành toàn ánh có hạt nhân (kernel) $$n\mathbb Z$$. Khi $$n=1$$, ta được vành không, gồm đúng một phần tử.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đổi đại diện trong mỗi lớp giữ nguyên lớp của tổng và tích theo các quy tắc đồng dư, nên hai phép toán xác định tốt (well-defined). Tính kết hợp, giao hoán và phân phối truyền từ $$\mathbb Z$$ xuống các lớp. Chẳng hạn, $$[a]_n([b]_n+[c]_n)=[a(b+c)]_n=[ab+ac]_n$$. Lớp $$[-a]_n$$ là phần tử đối của $$[a]_n$$. Các công thức cho thấy $$\pi_n$$ bảo toàn hai phép toán và đơn vị. Mỗi lớp có đại diện, nên $$\pi_n$$ toàn ánh. Điều kiện $$[a]_n=[0]_n$$ tương đương $$a\in n\mathbb Z$$, cho hạt nhân.

</details>

**Ví dụ 2 (Ước của không trong vành lớp dư)**

Trong $$\mathbb Z/6\mathbb Z$$, ta có $$[2]_6[3]_6=[6]_6=[0]_6$$. Hai thừa số đều khác $$[0]_6$$. Vì thế, $$[2]_6$$ và $$[3]_6$$ là **ước của không** (zero divisors). Ví dụ này giải thích vì sao tính giản ước trong số nguyên cần được kiểm tra lại khi chuyển sang vành thương.

## 3. Ước chung, bội chung và đẳng thức Bézout {#gcd-and-lcm}

### Ước chung lớn nhất và bội chung nhỏ nhất {#gcd-lcm}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Ước chung lớn nhất và bội chung nhỏ nhất)</p>

Cho $$s\ge1$$ và $$a_1,\ldots,a_s\in\mathbb Z$$. **Ước chung lớn nhất** (greatest common divisor, gcd) là số tự nhiên $$d$$ thỏa hai điều kiện dưới đây.

$$
(\forall i,\ d\mid a_i),\qquad
\forall c\in\mathbb Z,\quad
(\forall i,\ c\mid a_i)\ \Longrightarrow\ c\mid d.
$$

**Bội chung nhỏ nhất** (least common multiple, lcm) là số tự nhiên $$m$$ thỏa

$$
(\forall i,\ a_i\mid m),\qquad
\forall b\in\mathbb Z,\quad
(\forall i,\ a_i\mid b)\ \Longrightarrow\ m\mid b.
$$

Ký hiệu $$d=\gcd(a_1,\ldots,a_s)$$ và $$m=\operatorname{lcm}(a_1,\ldots,a_s)$$. Các điều kiện dùng thứ tự chia hết trên $$\mathbb N$$ và bao gồm trường hợp có đối số bằng $$0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại của ƯCLN, BCNN và đẳng thức Bézout)</p>

ƯCLN và BCNN đều tồn tại và duy nhất. Nếu ít nhất một số trong họ khác $$0$$ thì ƯCLN là tổ hợp nguyên dương nhỏ nhất của các $$a_i$$. Nếu mọi $$a_i$$ đều khác $$0$$ thì BCNN là bội chung dương nhỏ nhất. Ngoài ra, với $$d=\gcd(a_1,\ldots,a_s)$$, tồn tại $$u_1,\ldots,u_s\in\mathbb Z$$ sao cho

$$
d=u_1a_1+\cdots+u_sa_s.
$$

Đây là **đẳng thức Bézout** (Bézout's identity) cho ƯCLN.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**ƯCLN.** Nếu mọi $$a_i=0$$ thì $$d=0$$ thỏa định nghĩa, và ta chọn mọi $$u_i=0$$ trong đẳng thức Bézout. Nếu có một $$a_j\ne0$$ thì $$\lvert a_j\rvert$$ là một tổ hợp nguyên dương của các $$a_i$$. Gọi $$d$$ là tổ hợp nguyên dương nhỏ nhất. Với mỗi $$i$$, chia Euclid $$a_i=dq_i+r_i$$, với $$0\le r_i<d$$. Vì $$d$$ là tổ hợp nguyên của các $$a_i$$, số dư $$r_i=a_i-q_i d$$ cũng là một tổ hợp nguyên của chúng. Nếu $$r_i>0$$ thì $$r_i$$ là một tổ hợp nguyên dương nhỏ hơn $$d$$, trái với cách chọn $$d$$. Do đó $$r_i=0$$ và $$d\mid a_i$$ với mọi $$i$$. Mọi ước chung chia mỗi $$a_i$$ nên chia cả tổ hợp $$d$$. Vậy $$d$$ là ƯCLN, và cách chọn $$d$$ cho đẳng thức Bézout.

**BCNN.** Nếu có một $$a_i=0$$ thì mọi bội chung đều phải là bội của $$0$$, nên BCNN bằng $$0$$. Nếu mọi $$a_i\ne0$$ thì $$\lvert a_1\cdots a_s\rvert$$ là một bội chung dương. Gọi $$m$$ là bội chung dương nhỏ nhất. Với một bội chung bất kỳ $$b$$, viết $$b=mq+r$$, với $$0\le r<m$$. Mỗi $$a_i$$ chia $$b$$ và $$mq$$, nên chia $$r$$. Nếu $$r>0$$ thì $$r$$ là bội chung dương nhỏ hơn $$m$$. Vậy $$r=0$$ và $$m\mid b$$.

Hai số tự nhiên cùng thỏa định nghĩa của ƯCLN, hoặc cùng thỏa định nghĩa của BCNN, đều chia hết lẫn nhau. Do đó chúng bằng nhau.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Đổi dấu, nhân chung và tính theo từng cặp)</p>

Đổi dấu một đối số giữ nguyên ƯCLN và BCNN. Hai phép toán $$\gcd$$ và $$\operatorname{lcm}$$ giao hoán, kết hợp, nên có thể tính trên một họ hữu hạn bằng cách ghép lần lượt từng đối số. Với $$t\in\mathbb Z$$,

$$
\begin{aligned}
\gcd(ta_1,\ldots,ta_s)&=\lvert t\rvert\,\gcd(a_1,\ldots,a_s),\\
\operatorname{lcm}(ta_1,\ldots,ta_s)&=\lvert t\rvert\,\operatorname{lcm}(a_1,\ldots,a_s).
\end{aligned}
$$

Đặc biệt, $$\gcd(a,0)=\lvert a\rvert$$ và $$\operatorname{lcm}(a,0)=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đổi dấu một số giữ nguyên các ước và bội của nó. Thứ tự các đối số cũng không ảnh hưởng đến tập ước chung hay tập bội chung. Nếu thay hai đối số bằng ƯCLN của chúng, một số chia cả hai đối số cũ đúng khi nó chia ƯCLN, theo hai điều kiện của định nghĩa. Tương tự, thay hai đối số bằng BCNN của chúng giữ nguyên các bội chung. Lặp lại hai phép thay thế này cho tính kết hợp và cách tính theo từng cặp.

Đặt $$d=\gcd(a_1,\ldots,a_s)$$ và $$m=\operatorname{lcm}(a_1,\ldots,a_s)$$. Số $$\lvert t\rvert d$$ chia từng $$ta_i$$. Theo đẳng thức Bézout, $$d=\sum_i u_i a_i$$, nên mọi ước chung của các $$ta_i$$ chia $$td=\sum_i u_i(ta_i)$$ và do đó chia $$\lvert t\rvert d$$. Vậy $$\lvert t\rvert d$$ là ƯCLN mới.

Nếu $$t\ne0$$ thì $$\lvert t\rvert m$$ là bội chung của các $$ta_i$$. Với bội chung bất kỳ $$b$$ của các $$ta_i$$, mỗi $$ta_i$$ chia $$b$$, nên $$\lvert t\rvert\mid b$$ và mỗi $$a_i$$ chia $$b/\lvert t\rvert$$. Do đó $$m\mid b/\lvert t\rvert$$, tức $$\lvert t\rvert m\mid b$$. Vậy $$\lvert t\rvert m$$ là BCNN mới. Khi $$t=0$$, mọi đối số mới đều bằng $$0$$ và BCNN bằng $$0$$. Cuối cùng, mọi ước của $$a$$ chia $$0$$, nên $$\gcd(a,0)=\lvert a\rvert$$. Bội chung của $$a$$ và $$0$$ chỉ có $$0$$, nên $$\operatorname{lcm}(a,0)=0$$.

</details>

### Thuật toán Euclid và nguyên tố cùng nhau {#euclidean-algorithm}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thuật toán Euclid)</p>

Nếu $$a=bq+r$$ thì $$\gcd(a,b)=\gcd(b,r)$$. Để tính ƯCLN của hai số nguyên, trước hết dùng giá trị tuyệt đối. Nếu số thứ hai bằng $$0$$, số thứ nhất là ƯCLN. Nếu số thứ hai dương, thực hiện các phép chia liên tiếp

$$
r_0=\lvert a\rvert,\quad r_1=\lvert b\rvert,\qquad
r_{i-1}=q_i r_i+r_{i+1},\qquad 0\le r_{i+1}<r_i.
$$

Dừng khi gặp số dư bằng $$0$$. Số dư khác $$0$$ cuối cùng, tính cả $$r_1$$, là ƯCLN. Thế ngược các đẳng thức chia cho hệ số Bézout.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Một ước chung của $$a,b$$ chia $$r=a-bq$$, nên là ước chung của $$b,r$$. Một ước chung của $$b,r$$ cũng chia $$a=bq+r$$. Vậy hai cặp có cùng tập ước chung. Trong dãy phép chia, mỗi số dư dương mới nhỏ hơn số dư dương trước, nên quá trình kết thúc. Khi $$r_{j+1}=0$$, ta có $$\gcd(r_j,0)=r_j$$. Áp dụng đẳng thức bảo toàn ƯCLN qua tất cả các bước cho $$\gcd(a,b)=r_j$$. Mỗi số dư là một hiệu của hai bội nguyên của các số ở bước trước, nên thế ngược viết được $$r_j$$ theo $$\lvert a\rvert,\lvert b\rvert$$, rồi đưa dấu vào các hệ số để viết theo $$a,b$$.

</details>

**Ví dụ 3 (Tính ƯCLN và tìm hệ số Bézout)**

$$
\begin{aligned}
252&=1\cdot198+54,\\
198&=3\cdot54+36,\\
54&=1\cdot36+18,\\
36&=2\cdot18+0.
\end{aligned}
$$

Số dư khác $$0$$ cuối cùng là $$18$$. Thế ngược,

$$
18=54-36=4\cdot54-198=4\cdot252-5\cdot198.
$$

Vậy $$\gcd(252,198)=18$$ và một cặp hệ số Bézout (Bézout coefficients) là $$(4,-5)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nguyên tố cùng nhau)</p>

Họ $$a_1,\ldots,a_s$$ gọi là **nguyên tố cùng nhau** (coprime) nếu $$\gcd(a_1,\ldots,a_s)=1$$. Họ gọi là **đôi một nguyên tố cùng nhau** (pairwise coprime) nếu $$\gcd(a_i,a_j)=1$$ với mọi $$i\ne j$$. Hai điều kiện có cùng nghĩa với một cặp. Với ba số trở lên, điều kiện đôi một đòi hỏi nhiều hơn.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tiêu chuẩn Bachet–Bézout)</p>

$$
\gcd(a_1,\ldots,a_s)=1
\quad\Longleftrightarrow\quad
\exists u_1,\ldots,u_s\in\mathbb Z,\quad \sum_{i=1}^s u_i a_i=1.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu ƯCLN bằng $$1$$, áp dụng đẳng thức Bézout. Theo chiều ngược lại, mọi ước chung chia tổng ở vế phải, do đó chia $$1$$. Suy ra ƯCLN bằng $$1$$.

</details>

**Nhận xét 4 (Nguyên tố cùng nhau xét chung và xét từng cặp)**

Ba số $$6,10,15$$ có ƯCLN bằng $$1$$ vì $$6+10-15=1$$. Tuy nhiên, ƯCLN của ba cặp lần lượt là $$2,3,5$$. Vì thế, khi dùng một kết quả có giả thiết đôi một nguyên tố cùng nhau, cần kiểm tra từng cặp.

### Định lý Gauss, cách tính BCNN và phân số tối giản {#consequences-of-bezout}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Gauss về tính chia hết)</p>

$$
\bigl(a\mid bc\bigr)\land\bigl(\gcd(a,b)=1\bigr)
\quad\Longrightarrow\quad a\mid c.
$$

Nếu $$a$$ nguyên tố cùng nhau với từng số $$b_1,\ldots,b_s$$ thì $$a$$ nguyên tố cùng nhau với tích $$b_1\cdots b_s$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Chọn $$u,v\in\mathbb Z$$ sao cho $$ua+vb=1$$. Nhân với $$c$$ cho $$c=uac+vbc$$. Vì $$a$$ chia cả hai số hạng ở vế phải, $$a\mid c$$. Đối với khẳng định về tích, nếu $$ua+vb_1=1$$ và $$wa+zb_2=1$$ thì nhân hai đẳng thức cho

$$
1=a(uw a+uz b_2+vw b_1)+vz b_1b_2.
$$

Tiêu chuẩn Bézout cho $$\gcd(a,b_1b_2)=1$$. Quy nạp theo số thừa số cho trường hợp tổng quát.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Rút gọn theo ƯCLN và tính BCNN)</p>

Nếu $$d>0$$ là ước chung của $$a_1,\ldots,a_s$$ thì $$d$$ là ƯCLN đúng khi các số $$a_i/d$$ nguyên tố cùng nhau. Với mọi $$a,b\in\mathbb Z$$,

$$
\gcd(a,b)\operatorname{lcm}(a,b)=\lvert ab\rvert.
$$

Nếu $$a_1,\ldots,a_s$$ đôi một nguyên tố cùng nhau, thì $$\operatorname{lcm}(a_1,\ldots,a_s)=\prod_{i=1}^s\lvert a_i\rvert$$. Do đó, nếu mỗi $$a_i$$ chia một số nguyên $$b$$ thì tích các $$a_i$$ cũng chia $$b$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Công thức nhân chung cho $$\gcd(a_1,\ldots,a_s)=d\gcd(a_1/d,\ldots,a_s/d)$$, nên mệnh đề đầu đúng. Xét hai số nguyên tố cùng nhau $$u,v$$. Nếu $$M$$ là bội chung thì viết $$M=uq$$. Từ $$v\mid uq$$ và $$\gcd(u,v)=1$$, định lý Gauss cho $$v\mid q$$. Vậy $$uv\mid M$$. Mặt khác, $$\lvert uv\rvert$$ là bội chung không âm, nên bằng BCNN. Lập luận này cũng bao gồm trường hợp một số bằng $$0$$ và số kia có giá trị tuyệt đối bằng $$1$$.

Với $$a,b$$ khác $$0$$, lấy $$d=\gcd(a,b)>0$$ và viết $$a=du,b=dv$$ với $$\gcd(u,v)=1$$. Khi đó

$$
\operatorname{lcm}(a,b)=d\operatorname{lcm}(u,v)=d\lvert uv\rvert=\frac{\lvert ab\rvert}{d}.
$$

Nếu $$a=0$$ hoặc $$b=0$$, hai vế của công thức tích đều bằng $$0$$. Với một họ đôi một nguyên tố cùng nhau, số $$a_{j+1}$$ nguyên tố cùng nhau với tích $$a_1\cdots a_j$$ theo định lý trước. Áp dụng trường hợp hai số ở mỗi bước và dùng tính kết hợp của BCNN cho công thức tích.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dạng phân số tối giản)</p>

Mỗi số hữu tỷ có duy nhất một biểu diễn **phân số tối giản** (reduced fraction) $$a/b$$ với $$b>0$$ và $$\gcd(a,b)=1$$. Mọi biểu diễn $$c/d$$ của cùng một số, với $$d\ne0$$, có dạng $$(c,d)=(ka,kb)$$ với $$k\in\mathbb Z\setminus\{0\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Bắt đầu với một cặp có mẫu khác $$0$$. Nếu mẫu âm, đổi dấu cả hai thành phần, rồi chia cả hai cho ƯCLN dương của chúng. Kết quả có mẫu dương và ƯCLN bằng $$1$$. Với một biểu diễn đã tối giản $$a/b$$, nếu $$a/b=c/d$$ thì $$ad=bc$$. Vì $$b\mid ad$$ và $$\gcd(b,a)=1$$, định lý Gauss cho $$b\mid d$$. Viết $$d=kb$$. Thế vào $$ad=bc$$ rồi giản ước $$b$$ cho $$c=ka$$. Nếu $$d>0$$ và $$\gcd(c,d)=1$$ thì $$k>0$$ và $$\gcd(c,d)=k\gcd(a,b)=k$$, nên $$k=1$$.

</details>

**Ví dụ 4 (Từ ƯCLN đến BCNN và phân số tối giản)**

Dùng $$\gcd(252,198)=18$$, ta được

$$
\operatorname{lcm}(252,198)=\frac{252\cdot198}{18}=2772,\qquad
\frac{252}{-198}=\frac{-14}{11}.
$$

## 4. Phần tử khả nghịch và hàm phi Euler {#units-and-euler}

### Tiêu chuẩn khả nghịch và giản ước {#units-modulo-n}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đơn vị và nhóm các đơn vị)</p>

Với $$n\ge2$$, một lớp $$[a]_n$$ là **đơn vị** (unit) hay **phần tử khả nghịch** (invertible element) nếu có một lớp $$[b]_n$$ thỏa $$[a]_n[b]_n=[1]_n$$. Các đơn vị lập thành nhóm nhân (multiplicative group) $$U(n)=(\mathbb Z/n\mathbb Z)^\times$$. Thật vậy, đơn vị nhân thuộc nhóm, tích hai đơn vị có nghịch đảo là tích các nghịch đảo theo thứ tự ngược lại, và nghịch đảo của một đơn vị vẫn là đơn vị.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khả nghịch, tính giản ước và phần tử sinh cộng)</p>

Với $$n\ge2$$, các điều kiện sau tương đương.

1. Lớp $$[a]_n$$ khả nghịch.
2. Phép nhân với $$[a]_n$$ trên $$\mathbb Z/n\mathbb Z$$ là đơn ánh.
3. $$\gcd(a,n)=1$$.
4. Lớp $$[a]_n$$ là một **phần tử sinh** (generator) của nhóm cộng $$\mathbb Z/n\mathbb Z$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Điều kiện (1) có nghĩa là tồn tại $$b\in\mathbb Z$$ sao cho $$ab\equiv1\pmod n$$. Điều này tương đương với việc có $$b,c\in\mathbb Z$$ thỏa $$ab+nc=1$$. Tiêu chuẩn Bézout cho tương đương giữa (1) và (3), đồng thời cho một cách tìm nghịch đảo $$[b]_n$$ khi biết các hệ số.

Nếu (1) đúng thì nhân với nghịch đảo ở cả hai vế cho tính đơn ánh trong (2). Ngược lại, nếu $$d=\gcd(a,n)>1$$ thì $$0<n/d<n$$, nên $$[n/d]_n\ne[0]_n$$. Tuy nhiên, $$a(n/d)=(a/d)n$$, do đó phép nhân với $$[a]_n$$ gửi cả $$[n/d]_n$$ lẫn $$[0]_n$$ về $$[0]_n$$. Điều này chứng minh (2) kéo theo (3).

Trong nhóm cộng, các phần tử sinh bởi $$[a]_n$$ có dạng $$k[a]_n=[ka]_n$$ với $$k\in\mathbb Z$$. Vì mọi lớp là bội cộng của $$[1]_n$$, điều kiện (4) đúng khi có $$k$$ thỏa $$[ka]_n=[1]_n$$. Đây cũng là điều kiện (1).

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Giản ước một thừa số trong đồng dư)</p>

Cho $$n\ge2$$ và $$d=\gcd(a,n)$$. Khi đó

$$
ab\equiv ac\pmod n
\quad\Longleftrightarrow\quad b\equiv c\pmod{n/d}.
$$

Nếu $$d=1$$ thì giản ước $$a$$ giữ nguyên module. Trong vành lớp dư, thao tác này là nhân hai vế với nghịch đảo của $$[a]_n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$a=da_0$$ và $$n=dn_0$$. Điều kiện $$n\mid a(b-c)$$ tương đương $$n_0\mid a_0(b-c)$$. Vì $$\gcd(a_0,n_0)=1$$, định lý Gauss cho $$n_0\mid(b-c)$$. Chiều ngược lại theo từ $$n_0\mid(b-c)$$ kéo theo $$n\mid da_0(b-c)$$. Trường hợp $$n_0=1$$ cũng nằm trong công thức vì mọi số nguyên cùng lớp theo $$1$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Giải phương trình đồng dư tuyến tính)</p>

Cho $$a,b\in\mathbb Z$$, $$n\ge2$$ và $$d=\gcd(a,n)$$. **Phương trình đồng dư tuyến tính** (linear congruence) $$ax\equiv b\pmod n$$ có nghiệm khi và chỉ khi $$d\mid b$$. Nếu có một nghiệm $$x_0$$, toàn bộ nghiệm nguyên là

$$
x=x_0+k\frac nd,\qquad k\in\mathbb Z.
$$

Do đó có đúng $$d$$ lớp nghiệm theo module $$n$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$ax-b=nq$$ thì $$d$$ chia cả $$ax$$ và $$nq$$, nên $$d\mid b$$. Ngược lại, lấy $$u,v$$ sao cho $$ua+vn=d$$. Nhân với $$b/d$$ cho

$$
a\left(u\frac bd\right)+n\left(v\frac bd\right)=b.
$$

Vậy $$x_0=u(b/d)$$ là một nghiệm. Một số $$x$$ cũng là nghiệm đúng khi $$ax\equiv ax_0\pmod n$$, tương đương $$x\equiv x_0\pmod{n/d}$$ theo quy tắc giản ước. Hai giá trị tham số $$k,\ell$$ cho cùng lớp theo $$n$$ đúng khi $$d\mid(k-\ell)$$, nên có đúng $$d$$ lớp.

</details>

**Ví dụ 5 (Một phương trình có ba lớp nghiệm)**

Xét $$6x\equiv9\pmod{15}$$. Vì $$d=\gcd(6,15)=3$$, chia hai vế và module cho $$3$$ cho $$2x\equiv3\pmod5$$. Trong $$\mathbb Z/5\mathbb Z$$, lớp của $$3$$ là nghịch đảo của lớp của $$2$$ vì $$2\cdot3=6\equiv1\pmod5$$. Nhân với $$3$$ cho $$x\equiv9\equiv4\pmod5$$. Theo module $$15$$, ba lớp nghiệm có đại diện $$4,9,14$$.

### Định lý số dư Trung Hoa {#chinese-remainder}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý số dư Trung Hoa cho hai module nguyên tố cùng nhau)</p>

Cho $$m,n\ge1$$ với $$\gcd(m,n)=1$$. Khi đó phép gán dưới đây là một đẳng cấu vành.

$$
\Psi\colon\mathbb Z/(mn)\mathbb Z\longrightarrow
(\mathbb Z/m\mathbb Z)\times(\mathbb Z/n\mathbb Z),\qquad
[x]_{mn}\longmapsto([x]_m,[x]_n).
$$

Tương đương, với mọi $$r,s\in\mathbb Z$$, hệ $$x\equiv r\pmod m$$, $$x\equiv s\pmod n$$ có đúng một lớp nghiệm theo module $$mn$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì cả $$m,n$$ đều chia $$mn$$, hai số cùng lớp theo $$mn$$ cũng cùng lớp theo từng module. Vậy $$\Psi$$ xác định tốt. Phép gán bảo toàn cộng, nhân và đơn vị theo từng tọa độ. Nếu $$\Psi([x]_{mn})=\Psi([y]_{mn})$$ thì $$m,n$$ đều chia $$x-y$$. Chúng nguyên tố cùng nhau, nên $$mn\mid(x-y)$$. Điều đó cho tính đơn ánh.

Để tìm nguyên ảnh của $$([r]_m,[s]_n)$$, chọn $$u,v$$ sao cho $$um+vn=1$$ rồi đặt

$$
x=r(vn)+s(um).
$$

Theo $$m$$, ta có $$vn\equiv1$$ và $$um\equiv0$$, nên $$x\equiv r\pmod m$$. Theo $$n$$, hai vai trò đổi lại và $$x\equiv s\pmod n$$. Do đó $$\Psi$$ toàn ánh. Có thể lặp lại phép ghép này cho một họ hữu hạn các module đôi một nguyên tố cùng nhau vì tích các module đã ghép vẫn nguyên tố cùng nhau với module tiếp theo.

</details>

**Ví dụ 6 (Ghép hai điều kiện về số dư)**

Tìm số nguyên có số dư $$2$$ khi chia cho $$3$$ và số dư $$3$$ khi chia cho $$5$$. Dùng $$2\cdot3-5=1$$. Khi đó

$$
x=2(-1)\cdot5+3\cdot2\cdot3=8.
$$

Kiểm tra $$8=2+2\cdot3=3+5$$. Toàn bộ nghiệm là $$8+15k$$ với $$k\in\mathbb Z$$.

### Hàm phi Euler và chu kỳ theo module {#euler-totient}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm phi Euler)</p>

Với $$n\ge2$$, **hàm phi Euler** (Euler's totient function) cho số phần tử của nhóm $$U(n)$$. Theo tiêu chuẩn khả nghịch,

$$
\varphi(n)=\lvert U(n)\rvert=\bigl\lvert\{a\in\{0,\ldots,n-1\}\mid \gcd(a,n)=1\}\bigr\rvert.
$$

Quy ước $$\varphi(1)=1$$. Chẳng hạn, các lớp khả nghịch theo $$12$$ có đại diện $$1,5,7,11$$, nên $$\varphi(12)=4$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính nhân của hàm phi Euler)</p>

Nếu $$m,n\ge1$$ và $$\gcd(m,n)=1$$ thì $$\varphi(mn)=\varphi(m)\varphi(n)$$. Nếu $$p$$ nguyên tố và $$r\ge1$$ thì

$$
\varphi(p^r)=p^r-p^{r-1}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong tích hai vành, một cặp khả nghịch đúng khi cả hai tọa độ khả nghịch. Thật vậy, nghịch đảo của cặp phải cho nghịch đảo ở từng tọa độ, và ngược lại ta ghép hai nghịch đảo tọa độ thành nghịch đảo của cặp. Đẳng cấu số dư Trung Hoa vì thế cho song ánh $$U(mn)\to U(m)\times U(n)$$ khi $$m,n\ge2$$. Lấy lực lượng cho công thức tính nhân. Nếu một module bằng $$1$$, công thức theo quy ước $$\varphi(1)=1$$.

Một số $$a$$ nguyên tố cùng nhau với $$p^r$$ đúng khi $$p\nmid a$$. Nếu $$p\mid a$$ thì $$p$$ là ước chung. Nếu $$p\nmid a$$ thì $$a$$ nguyên tố cùng nhau với $$p$$ và do đó với tích gồm $$r$$ bản sao của $$p$$. Trong đoạn từ $$0$$ đến $$p^r-1$$, các bội của $$p$$ có dạng $$jp$$ với $$0\le j<p^{r-1}$$. Loại đúng $$p^{r-1}$$ số ấy khỏi $$p^r$$ đại diện cho công thức.

</details>

**Ví dụ 7 (Đếm các lớp khả nghịch theo 36)**

Vì $$36=4\cdot9$$ và $$\gcd(4,9)=1$$, ta được

$$
\varphi(36)=\varphi(4)\varphi(9)=(4-2)(9-3)=12.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý Euler)</p>

Cho $$n\ge2$$ và $$\gcd(a,n)=1$$. Khi đó

$$
a^{\varphi(n)}\equiv1\pmod n.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$h=\varphi(n)$$ và liệt kê các đơn vị thành $$u_1,\ldots,u_h$$. Vì $$[a]_n$$ khả nghịch, phép nhân với $$[a]_n$$ hoán vị các phần tử của $$U(n)$$. Tích các phần tử sau khi hoán vị vẫn bằng tích ban đầu vì phép nhân giao hoán. Vậy nếu $$P=u_1\cdots u_h$$ thì

$$
[a]_n^h P=\prod_{i=1}^h([a]_n u_i)=P.
$$

Tích $$P$$ là một đơn vị. Nhân hai vế với $$P^{-1}$$ cho $$[a]_n^h=[1]_n$$, đúng như cần chứng minh.

</details>

**Nhận xét 5 (Chu kỳ của một đơn vị theo module)**

Với $$\gcd(a,n)=1$$, **chu kỳ** (period), hay **cấp nhân** (multiplicative order) của $$a$$ theo $$n$$, là số nguyên dương nhỏ nhất $$d$$ thỏa $$a^d\equiv1\pmod n$$. Với $$k\ge0$$, viết $$k=qd+r$$, $$0\le r<d$$. Khi đó $$a^k\equiv a^r\pmod n$$. Bởi tính nhỏ nhất của $$d$$, $$a^k\equiv1\pmod n$$ đúng khi $$d\mid k$$. Áp dụng định lý Euler cho $$d\mid\varphi(n)$$. Chẳng hạn, theo module $$15$$, các lũy thừa $$2,2^2,2^3,2^4$$ có số dư $$2,4,8,1$$, nên chu kỳ bằng $$4$$ và chia $$\varphi(15)=8$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương IV, §§ IV.1–IV.3, tr. 119–138.
