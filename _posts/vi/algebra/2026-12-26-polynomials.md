---
title: "Đa thức"
slug: polynomials
topics: [algebra]
order: 105
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Nghiên cứu về đa thức bản chất là nghiên cứu về các dãy số có giá hữu hạn, cách các dãy số này tương tác qua lại với nhau để tạo ra một dãy số có giá hữu hạn mới. Không gian các đa thức cấu thành một đại số và giao hoán, cung cấp cấu trúc và nền tảng cho rất nhiều nhánh nghiên cứu khác của toán: khai triển hữu hạn tại một điểm, thu gọn ma trận, $\cdots$ Sinh viên có thể bỏ qua bài viết này ở lần đọc đầu tiên và quay lại xem sau nếu thấy cần thiết khi tìm hiểu các bài viết khác.

## 2. Đại số đa thức một biến {#polynomial-algebra}

Cố định một trường $$K$$ và quy ước $$\mathbb N=\{0,1,2,\ldots\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đa thức và các phép toán trên dãy hệ số)</p>

Một **đa thức một biến** (polynomial in one indeterminate) hệ số trong $$K$$ là một dãy $$a=(a_n)_{n\in\mathbb N}\in K^{\mathbb N}$$ có **giá hữu hạn** (finite support). Cụ thể, tập $$\operatorname{supp}(a)=\{n\in\mathbb N:a_n\ne 0\}$$ hữu hạn. Hai đa thức bằng nhau khi và chỉ khi mọi hệ số tương ứng bằng nhau.

Với hai dãy $$a,b$$ có giá hữu hạn, $$\lambda\in K$$ và $$n\in\mathbb N$$, đặt

$$
(a+b)_n=a_n+b_n,\qquad
(\lambda a)_n=\lambda a_n,\qquad
(ab)_n=\sum_{i+j=n}a_i b_j.
$$

Công thức cuối gọi là **tích Cauchy** (Cauchy product). Mọi chỉ số trong tổng đều thuộc $$\mathbb N$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đại số đa thức và cơ sở lũy thừa)</p>

Các phép toán trên biến tập dãy có giá hữu hạn thành một $$K$$-đại số giao hoán có đơn vị (commutative unital $$K$$-algebra). Gọi $$e_n$$ là dãy có hệ số $$1$$ tại vị trí $$n$$ và $$0$$ ở mọi vị trí khác. Phần tử đơn vị là $$e_0$$. Đặt $$X=e_1$$, gọi là **biến hình thức** (indeterminate), rồi ký hiệu đại số này là $$K[X]$$. Khi đó

$$
e_n=X^n,\qquad
P=\sum_{n\in\mathbb N}a_nX^n.
$$

Biểu diễn trên là duy nhất. Họ $$(X^n)_{n\in\mathbb N}$$ là một cơ sở của $$K[X]$$ trên $$K$$. Ánh xạ $$\lambda\mapsto\lambda e_0$$ nhúng $$K$$ vào $$K[X]$$ dưới dạng các đa thức hằng.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$a_i=0$$ khi $$i>m$$ và $$b_j=0$$ khi $$j>n$$ thì hệ số của tích tại mọi vị trí $$k>m+n$$ bằng $$0$$. Thật vậy, mỗi cặp $$i+j=k$$ đều có $$i>m$$ hoặc $$j>n$$. Phép cộng và phép nhân vô hướng cũng giữ giá hữu hạn, còn các tiên đề không gian vector đúng theo từng tọa độ.

$$
\begin{aligned}
((ab)c)_k
&=\sum_{u+\ell=k}\left(\sum_{i+j=u}a_i b_j\right)c_\ell\\
&=\sum_{i+j+\ell=k}a_i b_j c_\ell\\
&=\sum_{i+v=k}a_i\left(\sum_{j+\ell=v}b_j c_\ell\right)
=(a(bc))_k .
\end{aligned}
$$

Đây là tính kết hợp của phép nhân. Đổi chỗ hai chỉ số cho tính giao hoán. Khai triển từng số hạng $$a_i(b_j+c_j)$$ cho tính phân phối. Đưa $$\lambda$$ ra ngoài tổng cho $$(\lambda a)b=\lambda(ab)=a(\lambda b)$$. Trong tích $$e_0a$$, hệ số tại vị trí $$k$$ là $$a_k$$.

Công thức tích cho $$e_ie_j=e_{i+j}$$. Từ $$X=e_1$$ và $$X^0=e_0$$ suy ra $$X^n=e_n$$ bằng quy nạp. Mỗi dãy $$a$$ là tổng hữu hạn $$\sum_n a_ne_n$$ và hệ số ở vị trí $$n$$ của tổng đúng bằng $$a_n$$. Điều này cho cả tính sinh lẫn tính độc lập tuyến tính. Cuối cùng, hệ số ở vị trí $$0$$ của $$\lambda e_0$$ bằng $$\lambda$$, nên ánh xạ từ $$K$$ là đơn ánh.

</details>

**Nhận xét 1 (Đa thức và hàm đa thức)**

Thay $$X$$ bằng $$x\in K$$ cho giá trị $$P(x)=\sum_n a_nx^n$$. Trên trường hữu hạn, hai đa thức khác nhau có thể cho cùng một hàm trên cả trường. Chẳng hạn, $$X^2-X$$ và $$0$$ đều cho giá trị $$0$$ tại hai phần tử của $$\mathbb F_2$$. Trong $$\mathbb F_2[X]$$, hệ số của $$X^2$$ phân biệt hai đa thức.

### 2.1. Bậc, định giá và hệ số đầu {#degree-and-valuation}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Bậc, định giá và đa thức monic)</p>

Cho $$P=\sum_{n\ge 0}a_nX^n\ne0$$. **Bậc** (degree) và **định giá** (valuation) của $$P$$ lần lượt là số mũ lớn nhất và nhỏ nhất có hệ số khác $$0$$.

$$
\deg P=\max\{n:a_n\ne0\},\qquad
\operatorname{val}(P)=\min\{n:a_n\ne0\}.
$$

Nếu $$d=\deg P$$ thì $$\operatorname{lc}(P)=a_d$$ là **hệ số đầu** (leading coefficient). Đa thức $$P$$ được gọi là **monic** (đa thức chuẩn hóa) nếu $$\operatorname{lc}(P)=1$$. Với đa thức $$0$$, quy ước

$$
\deg 0=-\infty,\qquad
\operatorname{val}(0)=+\infty .
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Bậc và định giá của tổng và tích)</p>

$$
\begin{aligned}
\deg(P+Q)&\le\max(\deg P,\deg Q),\\
\operatorname{val}(P+Q)&\ge\min(\operatorname{val}(P),\operatorname{val}(Q)),\\
\deg(PQ)&=\deg P+\deg Q,\\
\operatorname{val}(PQ)&=\operatorname{val}(P)+\operatorname{val}(Q).
\end{aligned}
$$

Trong bất đẳng thức thứ nhất, có đẳng thức khi $$\deg P\ne\deg Q$$. Trong bất đẳng thức thứ hai, có đẳng thức khi $$\operatorname{val}(P)\ne\operatorname{val}(Q)$$. Nếu $$P,Q\ne0$$ thì $$\operatorname{lc}(PQ)=\operatorname{lc}(P)\operatorname{lc}(Q)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Các hệ số của tổng bằng $$0$$ ngoài khoảng từ định giá nhỏ nhất đến bậc lớn nhất. Nếu hai bậc khác nhau thì ở vị trí bậc lớn hơn chỉ có một hệ số khác $$0$$ đóng góp. Nếu hai định giá khác nhau thì lập luận tương tự áp dụng tại vị trí có định giá nhỏ hơn.

Với $$P,Q\ne0$$, đặt $$m=\deg P$$ và $$n=\deg Q$$. Trong hệ số của $$X^{m+n}$$ ở tích, cặp chỉ số duy nhất có thể đóng góp là $$(m,n)$$. Tích của hai hệ số đầu khác $$0$$ vì $$K$$ là trường. Đồng thời, mọi hệ số bậc lớn hơn $$m+n$$ đều bằng $$0$$. Ở đầu kia, nếu $$u=\operatorname{val}(P)$$ và $$v=\operatorname{val}(Q)$$ thì cặp $$(u,v)$$ cho một hệ số khác $$0$$ tại $$X^{u+v}$$, còn các hệ số bậc nhỏ hơn đều bằng $$0$$. Các công thức cũng đúng nếu một thừa số bằng $$0$$ theo quy ước về vô cực.

</details>

**Ví dụ 1 (Triệt tiêu hệ số trong phép cộng)**

Trong $$\mathbb Q[X]$$, đặt $$P=2X^5-3X^2$$ và $$Q=-2X^5+5X^3+3X^2$$. Cả hai có bậc $$5$$ và định giá $$2$$. Vì $$P+Q=5X^3$$, bậc của tổng giảm xuống $$3$$ còn định giá tăng lên $$3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Vành nguyên, phần tử khả nghịch và đa thức liên kết)</p>

Vành $$K[X]$$ là **vành nguyên** (integral domain) và nhóm phần tử khả nghịch (units) của nó là $$K^\times=K\setminus\{0\}$$, được xem là các đa thức hằng khác không. Hai đa thức $$P,Q$$ **liên kết** (associated) khi và chỉ khi $$Q=cP$$ với $$c\in K^\times$$. Mỗi lớp liên kết khác lớp của $$0$$ có duy nhất một đại diện monic.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tích của hai đa thức khác $$0$$ có hệ số đầu khác $$0$$. Nếu $$PQ=1$$ thì $$\deg P+\deg Q=0$$, nên cả hai đều có bậc $$0$$. Mỗi hằng số $$c\ne0$$ có nghịch đảo $$c^{-1}$$ trong $$K$$. Vì liên kết có nghĩa là khác nhau bởi một thừa số khả nghịch, $$Q=cP$$ là mô tả đầy đủ. Với $$P\ne0$$, đại diện monic là $$\operatorname{lc}(P)^{-1}P$$. Nếu $$cP$$ monic thì $$c\operatorname{lc}(P)=1$$, xác định duy nhất $$c$$.

</details>

**Nhận xét 2 (Vành con hệ số)**

Nếu $$L\subseteq K$$ là vành con có cùng đơn vị, thì $$L[X]=\{\sum_n a_nX^n\in K[X]:a_n\in L\ \forall n\}$$ là vành con của $$K[X]$$. Các hệ số của hiệu và tích vẫn nằm trong $$L$$ vì chúng được tạo từ các phép toán của $$L$$. Chẳng hạn, $$\mathbb Z[X]$$ là vành con của $$\mathbb Q[X]$$.

## 3. Phép chia Euclid và ideal chính {#euclidean-division}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép chia Euclid trong K[X])</p>

Cho $$A,B\in K[X]$$ với $$B\ne0$$. Có duy nhất một cặp đa thức $$(Q,R)$$ thỏa

$$
A=BQ+R,\qquad \deg R<\deg B.
$$

Ta gọi $$Q$$ là **thương** (quotient) và $$R$$ là **dư** (remainder). Điều kiện bậc bao gồm trường hợp $$R=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Để dựng cặp này, khởi đầu với $$Q_0=0$$ và $$R_0=A$$. Giả sử $$A=BQ_i+R_i$$ và $$m=\deg R_i\ge n=\deg B$$. Hạng tử dẫn đầu của $$R_i$$ có thể bị triệt tiêu bằng cách trừ một bội thích hợp của $$B$$. Đặt

$$
T_i=\frac{\operatorname{lc}(R_i)}{\operatorname{lc}(B)}X^{m-n},
\qquad Q_{i+1}=Q_i+T_i,\qquad R_{i+1}=R_i-BT_i.
$$

Hệ số của $$T_i$$ tồn tại vì $$\operatorname{lc}(B)\in K^\times$$. Hai hạng tử đầu của $$R_i$$ và $$BT_i$$ bằng nhau, nên $$\deg R_{i+1}<\deg R_i$$. Ngoài ra, $$BQ_{i+1}+R_{i+1}=BQ_i+R_i=A$$. Bậc giảm nghiêm ngặt ở mỗi bước, do đó quá trình dừng với $$\deg R_i<\deg B$$.

Nếu $$(Q',R')$$ cũng thỏa điều kiện, lấy hiệu hai biểu diễn để được $$B(Q-Q')=R'-R$$. Nếu $$Q\ne Q'$$ thì vế trái có bậc ít nhất $$\deg B$$. Vế phải có bậc nhỏ hơn $$\deg B$$. Vậy $$Q=Q'$$ và suy ra $$R=R'$$.

</details>

**Ví dụ 2 (Chia đa thức từng bước)**

Trong $$\mathbb Q[X]$$, lấy $$A=2X^4-X^3+5X^2-4X+3$$ và $$B=X^2+X+1$$. Lần lượt triệt tiêu các hạng tử bậc $$4,3,2$$.

$$
\begin{aligned}
R_1&=A-2X^2B=-3X^3+3X^2-4X+3,\\
R_2&=R_1-(-3X)B=6X^2-X+3,\\
R_3&=R_2-6B=-7X-3.
\end{aligned}
$$

Vì $$\deg R_3=1<2$$, ta thu được $$Q=2X^2-3X+6$$ và $$R=-7X-3$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm Euclid và vành nguyên Euclid)</p>

Cho $$R$$ là một vành nguyên. Một **hàm Euclid** (Euclidean function) là ánh xạ $$\delta:R\setminus\{0\}\to\mathbb N$$ thỏa hai điều kiện

$$
\begin{aligned}
&a,b\ne0,\ a\mid b \ \Longrightarrow\ \delta(a)\le\delta(b),\\
&\forall a\in R,\ \forall b\in R\setminus\{0\},\
  \exists q,r\in R,\quad a=bq+r,\qquad r=0\ \lor\ \delta(r)<\delta(b).
\end{aligned}
$$

Ở điều kiện thứ hai, bất đẳng thức chỉ xét khi $$r\ne0$$. Một vành nguyên có hàm như vậy được gọi là **vành nguyên Euclid** (Euclidean domain). Trong $$K[X]$$, có thể lấy $$\delta(P)=\deg P$$ với $$P\ne0$$. Tính đơn điệu theo quan hệ chia hết suy ra từ công thức bậc của tích.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Vành nguyên Euclid là vành nguyên chính)</p>

Trong một vành nguyên Euclid $$R$$, mọi ideal đều là **ideal chính** (principal ideal). Trong $$K[X]$$, mỗi ideal khác $$\{0\}$$ có duy nhất một phần tử monic bậc nhỏ nhất và phần tử đó sinh ideal.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ideal $$\{0\}$$ do $$0$$ sinh. Nếu $$I\ne\{0\}$$, chọn $$d\in I\setminus\{0\}$$ sao cho $$\delta(d)$$ nhỏ nhất. Với $$a\in I$$, chia $$a=dq+r$$. Vì $$a,dq\in I$$, ta có $$r\in I$$. Nếu $$r\ne0$$ thì $$\delta(r)<\delta(d)$$, trái với cách chọn $$d$$. Do đó $$r=0$$ và $$a\in(d)$$. Mặt khác $$d\in I$$ cho $$(d)\subseteq I$$. Vậy $$I=(d)$$.

Trong $$K[X]$$, nhân $$d$$ với nghịch đảo của hệ số đầu để được phần tử monic cùng bậc. Nếu $$d'$$ cũng monic và có bậc nhỏ nhất trong ideal thì $$d-d'\in I$$ có bậc nhỏ hơn $$\deg d$$ vì các hệ số đầu triệt tiêu. Điều này buộc $$d-d'=0$$.

</details>

**Nhận xét 3 (Vai trò của trường hệ số)**

Trong $$\mathbb Z[X]$$, ở phép chia $$X$$ cho $$2X+1$$, muốn phần dư là hằng số thì thương buộc phải là hằng số có hệ số $$1/2$$. Hệ số này thuộc $$\mathbb Q$$. Đây chính là bước cần nghịch đảo của hệ số đầu trong chứng minh phép chia ở $$K[X]$$.

## 4. Ước chung, bội chung và đẳng thức Bézout {#divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Quan hệ chia hết, ƯCLN và BCNN)</p>

Với $$A,B\in K[X]$$, ta viết $$A\mid B$$ nếu tồn tại $$C\in K[X]$$ sao cho $$B=AC$$. Cho một họ hữu hạn $$A_1,\ldots,A_s$$ với $$s\ge1$$. Đa thức $$D$$ là **ước chung lớn nhất** (greatest common divisor, GCD) và đa thức $$M$$ là **bội chung nhỏ nhất** (least common multiple, LCM) khi lần lượt thỏa các điều kiện sau.

$$
\begin{aligned}
D\mid A_i\ \ (\forall i),\qquad&
(\forall C\in K[X])\ \bigl[(C\mid A_i\ \forall i)\Rightarrow C\mid D\bigr],\\
A_i\mid M\ \ (\forall i),\qquad&
(\forall C\in K[X])\ \bigl[(A_i\mid C\ \forall i)\Rightarrow M\mid C\bigr].
\end{aligned}
$$

Các ký hiệu $$\gcd(A_1,\ldots,A_s)$$ và $$\operatorname{lcm}(A_1,\ldots,A_s)$$ chỉ đại diện monic nếu khác $$0$$ và chỉ $$0$$ trong trường hợp còn lại. Họ $$A_1,\ldots,A_s$$ được gọi là **nguyên tố cùng nhau** (coprime) nếu $$\gcd(A_1,\ldots,A_s)=1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (ƯCLN và BCNN qua ideal)</p>

Với mỗi họ hữu hạn $$A_1,\ldots,A_s$$, ƯCLN và BCNN tồn tại và được xác định bởi

$$
(\gcd(A_1,\ldots,A_s))=\sum_{i=1}^s(A_i),\qquad
(\operatorname{lcm}(A_1,\ldots,A_s))=\bigcap_{i=1}^s(A_i).
$$

ƯCLN bằng $$0$$ đúng khi tất cả các $$A_i$$ bằng $$0$$. BCNN bằng $$0$$ đúng khi có ít nhất một $$A_i=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trước hết, $$A\mid B$$ tương đương với $$B\in(A)$$, cũng tương đương với $$(B)\subseteq(A)$$. Chọn $$D$$ sinh ideal tổng. Vì mỗi $$A_i$$ thuộc tổng, $$D$$ chia mọi $$A_i$$. Nếu $$C$$ chia mọi $$A_i$$ thì mọi $$(A_i)$$ đều nằm trong $$(C)$$. Tổng của chúng cũng nằm trong $$(C)$$, nên $$D\in(C)$$ và $$C\mid D$$.

Chọn $$M$$ sinh ideal giao. Vì $$M$$ thuộc từng $$(A_i)$$ nên $$A_i\mid M$$ với mọi $$i$$. Nếu $$C$$ là bội chung, $$C$$ nằm trong giao, tức $$C\in(M)$$ và $$M\mid C$$. Theo chiều ngược lại, các điều kiện chia hết trong định nghĩa bảo đảm mọi ƯCLN sinh ideal tổng và mọi BCNN sinh ideal giao. Chuẩn hóa hệ số đầu cho tính duy nhất khi phần tử sinh khác $$0$$.

Ideal tổng bằng $$\{0\}$$ đúng khi từng $$(A_i)=\{0\}$$. Nếu có $$A_i=0$$, giao chứa một ideal thành phần bằng $$\{0\}$$ nên bằng $$\{0\}$$. Nếu mọi $$A_i\ne0$$, tích $$\prod_i A_i$$ là phần tử khác $$0$$ của giao.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đẳng thức Bézout)</p>

Cho $$D=\gcd(A_1,\ldots,A_s)$$. Tồn tại $$U_1,\ldots,U_s\in K[X]$$ sao cho

$$
U_1 A_1+\cdots+U_s A_s=D.
$$

Do đó họ $$A_1,\ldots,A_s$$ nguyên tố cùng nhau khi và chỉ khi có thể biểu diễn $$1$$ dưới dạng một tổ hợp như trên.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$D\in\sum_i(A_i)$$, định nghĩa ideal tổng cho trực tiếp các $$U_i$$. Ngược lại, nếu $$1=\sum_i U_i A_i$$, mọi ước chung của họ $$A_i$$ đều chia $$1$$. Khi đó $$D$$ khả nghịch và đại diện monic của nó là $$1$$.

</details>

### 4.1. Thuật toán Euclid và thế ngược {#euclidean-algorithm}

Với $$B\ne0$$, đặt $$R_0=A$$, $$R_1=B$$. Chia liên tiếp theo công thức

$$
R_{i-1}=Q_iR_i+R_{i+1},\qquad \deg R_{i+1}<\deg R_i.
$$

Hai cặp liên tiếp sinh cùng một ideal tổng. Cụ thể, $$R_{i+1}=R_{i-1}-Q_iR_i$$ thuộc $$(R_{i-1})+(R_i)$$, còn $$R_{i-1}=Q_iR_i+R_{i+1}$$ thuộc $$(R_i)+(R_{i+1})$$. Do đó

$$
(A)+(B)=(R_1)+(R_2)=\cdots=(R_k)+(0)=(R_k),
$$

trong đó $$R_k$$ là dư khác $$0$$ cuối cùng, hoặc là $$B$$ nếu ngay phép chia đầu đã có dư bằng $$0$$. Chuẩn hóa $$R_k$$ cho ƯCLN. Để lấy hệ số Bézout, thế ngược các công thức $$R_{i+1}=R_{i-1}-Q_iR_i$$ đến khi biểu diễn được $$R_k$$ theo $$A,B$$, rồi chuẩn hóa cả hai vế. Nếu $$B=0$$ thì dùng ngay $$(A)+(B)=(A)$$.

**Ví dụ 3 (Tính ƯCLN và hệ số Bézout)**

Xét $$A=(X-1)(X^3+X^2+1)$$ và $$B=(X-1)(X^2+1)$$ trong $$\mathbb Q[X]$$. Các bước chia lần lượt cho

$$
\begin{aligned}
A&=(X+1)B+R_2,& R_2&=-X(X-1),\\
B&=(-X)R_2+R_3,& R_3&=X-1,\\
R_2&=(-X)R_3.
\end{aligned}
$$

Vậy $$D=\gcd(A,B)=X-1$$. Từ phép chia thứ hai, $$R_3=B+XR_2$$. Thay $$R_2=A-(X+1)B$$ ta được

$$
X-1=B+X\bigl(A-(X+1)B\bigr)=XA+(1-X-X^2)B.
$$

### 4.2. Bổ đề Gauss và các hệ quả {#gauss-and-coprimality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bổ đề Gauss)</p>

Nếu $$A\mid BC$$ và $$\gcd(A,B)=1$$ thì $$A\mid C$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Lấy $$U,V\in K[X]$$ sao cho $$UA+VB=1$$. Nhân với $$C$$ được $$C=UAC+VBC$$. Hạng tử thứ nhất là bội của $$A$$ và hạng tử thứ hai cũng là bội của $$A$$ do $$A\mid BC$$. Vậy $$A\mid C$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nguyên tố cùng nhau với tích và BCNN của các đa thức đôi một nguyên tố cùng nhau)</p>

Nếu $$A$$ nguyên tố cùng nhau với từng $$B_i$$ thì $$A$$ nguyên tố cùng nhau với $$\prod_i B_i$$. Nếu các đa thức khác $$0$$ $$A_1,\ldots,A_s$$ đôi một nguyên tố cùng nhau (pairwise coprime) thì BCNN monic của chúng là dạng monic của $$\prod_i A_i$$. Đặc biệt, bất kỳ đa thức nào chia hết cho từng $$A_i$$ đều chia hết cho tích.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với mỗi $$i$$, chọn $$U_i,V_i$$ sao cho $$U_iA+V_iB_i=1$$. Khi nhân các đẳng thức, mọi hạng tử khai triển đều chứa $$A$$, ngoại trừ hạng tử nhận được khi chọn $$V_iB_i$$ từ mọi thừa số. Do đó $$1=WA+(\prod_i V_i)(\prod_i B_i)$$ với một đa thức $$W$$. Bézout cho kết luận đầu.

Cho $$C$$ là bội chung. Giả sử đã có $$C=(A_1\cdots A_j)H$$. Đa thức $$A_{j+1}$$ chia $$C$$ và nguyên tố cùng nhau với $$A_1\cdots A_j$$ theo kết luận đầu. Bổ đề Gauss cho $$A_{j+1}\mid H$$. Quy nạp từ $$A_1\mid C$$ cho $$\prod_i A_i\mid C$$. Vì tích cũng là bội chung, dạng monic của tích là BCNN.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Bỏ ước chung và liên hệ giữa ƯCLN và BCNN)</p>

Giả sử $$D\ne0$$ là ước chung của $$A_i=DF_i$$ với $$1\le i\le s$$. Khi đó $$D$$ là một ƯCLN khi và chỉ khi $$\gcd(F_1,\ldots,F_s)=1$$. Với hai đa thức khác $$0$$, đặt $$D=\gcd(A,B)$$, $$M=\operatorname{lcm}(A,B)$$. Khi đó

$$
AB=\operatorname{lc}(A)\operatorname{lc}(B)\,DM.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$D$$ là ƯCLN, Bézout cho $$D=\sum_i U_iA_i=D\sum_i U_iF_i$$. Khử $$D$$ cho $$\sum_i U_iF_i=1$$. Ngược lại, nhân đẳng thức này với $$D$$ cho $$D=\sum_i U_iA_i$$, nên mọi ước chung của các $$A_i$$ đều chia $$D$$.

Viết $$A=DF$$ và $$B=DG$$. Hai đa thức $$F,G$$ nguyên tố cùng nhau. Nếu $$C$$ là bội chung của $$A,B$$ thì $$C=DH$$ với $$F\mid H$$ và $$G\mid H$$. Do đó $$FG\mid H$$ và $$DFG\mid C$$. Mặt khác $$DFG$$ là bội chung, nên $$M$$ là dạng monic của $$DFG$$. Vì $$AB=D(DFG)$$ và $$D,M$$ monic, so sánh hệ số đầu cho hệ thức cần chứng minh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cặp hệ số Bézout với bậc bị chặn)</p>

Cho $$A,B\ne0$$, $$\gcd(A,B)=1$$ và $$\max(\deg A,\deg B)>0$$. Có duy nhất một cặp $$(U,V)\in K[X]^2$$ thỏa

$$
UA+VB=1,\qquad \deg U<\deg B,\qquad \deg V<\deg A.
$$

Nếu cả $$A,B$$ đều là hằng khác $$0$$, đẳng thức Bézout vẫn có nghiệm, còn cả hai chặn bậc cùng lúc buộc $$U=V=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giả sử $$\max(\deg A,\deg B)>0$$. Chọn một nghiệm $$U_0A+V_0B=1$$. Chia $$U_0=BQ+U$$ với $$\deg U<\deg B$$, rồi đặt $$V=V_0+QA$$. Ta có $$UA+VB=1$$. Nếu $$\deg A>0$$ thì $$\deg(UA)<\deg A+\deg B$$ và $$\deg 1=0<\deg A+\deg B$$. Vì $$VB=1-UA$$, nếu $$V\ne0$$ thì

$$
\deg V+\deg B=\deg(1-UA)<\deg A+\deg B.
$$

Vậy $$\deg V<\deg A$$, kể cả khi $$V=0$$. Nếu $$A$$ là hằng khác $$0$$ thì $$\deg B>0$$ và cặp $$(A^{-1},0)$$ thỏa cả hai chặn.

Nếu $$(U',V')$$ là một cặp khác thỏa các điều kiện, ta có $$(U-U')A=(V'-V)B$$. Vì $$\gcd(A,B)=1$$, bổ đề Gauss cho $$A\mid(V'-V)$$. Chặn $$\deg(V'-V)<\deg A$$ buộc $$V'=V$$. Từ đó $$(U-U')A=0$$ và $$U'=U$$.

</details>

## 5. Đa thức bất khả quy và phân tích duy nhất {#unique-factorization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đa thức bất khả quy)</p>

Đa thức $$P\in K[X]$$ được gọi là **bất khả quy** (irreducible) trên $$K$$ nếu $$\deg P\ge1$$ và

$$
\forall A,B\in K[X],\qquad P=AB\ \Longrightarrow\ A\in K^\times\ \lor\ B\in K^\times .
$$

Tương đương, mọi ước của $$P$$ hoặc khả nghịch hoặc liên kết với $$P$$. Ký hiệu $$\mathcal I_K$$ là tập các đa thức bất khả quy monic trong $$K[X]$$. Mỗi đa thức bất khả quy có duy nhất một đại diện trong $$\mathcal I_K$$ vì nhân với một phần tử khả nghịch bảo toàn tính bất khả quy.

</div>

**Ví dụ 4 (Các thừa số phụ thuộc vào trường hệ số)**

Mọi đa thức bậc $$1$$ đều bất khả quy vì trong một phân tích của nó, tổng hai bậc bằng $$1$$, nên một thừa số phải có bậc $$0$$. Xét $$X^2+4$$ trên $$\mathbb R$$. Nếu nó có hai thừa số bậc dương thì cả hai đều có bậc $$1$$. Một thừa số dạng $$aX+b$$, $$a\ne0$$, sẽ buộc $$X^2+4$$ nhận giá trị $$0$$ tại $$-b/a$$. Điều đó không thể xảy ra vì $$x^2+4>0$$ với mọi $$x\in\mathbb R$$. Trên $$\mathbb C$$, ta có $$X^2+4=(X-2i)(X+2i)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính nguyên tố của đa thức bất khả quy)</p>

Nếu $$P$$ bất khả quy thì với mọi $$F\in K[X]$$, hoặc $$P\mid F$$, hoặc $$\gcd(P,F)=1$$. Do đó

$$
P\mid FG\ \Longrightarrow\ P\mid F\ \lor\ P\mid G .
$$

Hai phần tử phân biệt của $$\mathcal I_K$$ nguyên tố cùng nhau. Hơn nữa, với một đa thức $$P$$ bậc dương, tính bất khả quy của $$P$$ tương đương với việc $$(P)$$ là ideal tối đại (maximal ideal), và tương đương với việc $$K[X]/(P)$$ là một trường.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Một ước chung của $$P,F$$ mà không khả nghịch phải liên kết với $$P$$. Nếu ước chung như vậy tồn tại thì $$P\mid F$$. Do đó khi $$P\mid FG$$ mà $$P\nmid F$$, ta có $$\gcd(P,F)=1$$ và áp dụng bổ đề Gauss được $$P\mid G$$. Nếu hai đa thức monic bất khả quy phân biệt có ước chung không khả nghịch thì chúng liên kết, nên chúng phải bằng nhau do cùng monic.

Mọi ideal $$I$$ chứa $$(P)$$ đều có dạng $$(D)$$ với $$D\mid P$$. Nếu $$P$$ bất khả quy thì $$D$$ khả nghịch hoặc liên kết với $$P$$, nên $$I=K[X]$$ hoặc $$I=(P)$$. Nếu $$P=AB$$ với $$\deg A,\deg B>0$$ thì $$(P)\subsetneq(A)\subsetneq K[X]$$, nên $$(P)$$ không tối đại.

Nếu $$P$$ bất khả quy và lớp $$\overline F$$ khác $$0$$ trong $$K[X]/(P)$$, ta có $$P\nmid F$$. Chọn $$U,V$$ sao cho $$UF+VP=1$$. Lấy lớp theo $$(P)$$ cho $$\overline U\overline F=\overline 1$$. Vậy thương là một trường. Nếu $$P=AB$$ với hai bậc dương, các lớp của $$A,B$$ khác $$0$$ vì mỗi đa thức có bậc nhỏ hơn $$P$$. Tích hai lớp bằng $$0$$, nên thương không thể là một trường.

</details>

### 5.1. Định giá theo một đa thức bất khả quy {#irreducible-valuations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Định giá theo P và giá bất khả quy)</p>

Với $$P\in\mathcal I_K$$ và $$F\ne0$$, **định giá theo** $$P$$ (valuation at $$P$$) của $$F$$ là

$$
v_P(F)=\max\{e\in\mathbb N:P^e\mid F\},\qquad v_P(0)=+\infty .
$$

Tập chỉ số có chứa $$0$$ và mọi chỉ số trong tập đều thỏa $$e\deg P\le\deg F$$, nên giá trị lớn nhất tồn tại. Ta có $$v_P(F)=a$$ khi và chỉ khi $$F=P^aF_0$$ với $$P\nmid F_0$$. **Giá bất khả quy** (irreducible support) của $$F\ne0$$ là tập $$\{P\in\mathcal I_K:v_P(F)>0\}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Định giá của tổng và tích)</p>

$$
v_P(F+G)\ge\min(v_P(F),v_P(G)),\qquad
v_P(FG)=v_P(F)+v_P(G).
$$

Bất đẳng thức trở thành đẳng thức nếu $$v_P(F)\ne v_P(G)$$. Khi $$P=X$$, ta có $$v_X(F)=\operatorname{val}(F)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khi cả $$F,G$$ khác $$0$$, viết $$F=P^aF_0$$, $$G=P^bG_0$$, trong đó $$P$$ không chia $$F_0$$ lẫn $$G_0$$. Tính nguyên tố của $$P$$ cho $$P\nmid F_0G_0$$. Do $$FG=P^{a+b}F_0G_0$$, định giá của tích bằng $$a+b$$.

Giả sử $$a\le b$$. Khi đó $$F+G=P^a(F_0+P^{b-a}G_0)$$, nên $$v_P(F+G)\ge a$$. Nếu $$a<b$$, hạng tử $$P^{b-a}G_0$$ chia hết cho $$P$$. Nếu cả biểu thức trong ngoặc cũng chia hết cho $$P$$, lấy hiệu sẽ được $$P\mid F_0$$, một mâu thuẫn. Vậy khi $$a<b$$ thì định giá của tổng bằng $$a$$. Khi một đa thức bằng $$0$$, kết quả theo quy ước về $$+\infty$$.

Cuối cùng, $$X^e\mid F$$ khi và chỉ khi các hệ số ở bậc $$0,\ldots,e-1$$ đều bằng $$0$$, do nhân với $$X^e$$ dịch mọi số mũ lên $$e$$ đơn vị. Vì vậy $$v_X(F)$$ bằng số mũ nhỏ nhất có hệ số khác $$0$$ nếu $$F\ne0$$.

</details>

### 5.2. Định lý phân tích duy nhất {#factorization-theorem}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tích thành thừa số bất khả quy monic)</p>

Mỗi $$F\in K[X]\setminus\{0\}$$ có biểu diễn duy nhất

$$
F=\operatorname{lc}(F)\prod_{P\in\mathcal I_K}P^{v_P(F)}.
$$

Chỉ hữu hạn số mũ khác $$0$$. Tích rỗng bằng $$1$$ và xảy ra đúng khi $$F$$ là đa thức hằng khác $$0$$. Lấy bậc hai vế cho $$\deg F=\sum_{P\in\mathcal I_K}v_P(F)\deg P$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tồn tại.** Dùng quy nạp mạnh theo $$d=\deg F$$. Nếu $$d=0$$ thì $$F=\operatorname{lc}(F)$$. Nếu $$F$$ bất khả quy, tách hệ số đầu để còn đa thức monic bất khả quy. Nếu $$d>0$$ và $$F$$ khả quy, viết $$F=AB$$ với $$\deg A,\deg B>0$$. Bởi $$\deg A+\deg B=d$$, hai bậc đều nhỏ hơn $$d$$. Áp dụng giả thiết quy nạp cho từng thừa số rồi nhân hai phân tích. Điều này cho một dạng $$F=c\prod_{P\in\mathcal I_K}P^{e_P}$$ với họ số mũ có giá hữu hạn.

**Duy nhất.** Tích của các đa thức monic là monic nên $$c=\operatorname{lc}(F)$$. Cố định $$P\in\mathcal I_K$$. Ta có $$v_P(c)=0$$, $$v_P(P)=1$$ và $$v_P(Q)=0$$ với mọi $$Q\in\mathcal I_K$$ khác $$P$$. Lấy định giá theo $$P$$ của phân tích rồi dùng tính cộng trên tích cho

$$
v_P(F)=v_P(c)+\sum_{Q\in\mathcal I_K}e_Q\,v_P(Q)=e_P.
$$

Điều này xác định mọi số mũ. Đồng thời, giá bất khả quy của $$F$$ chính là tập hữu hạn các $$P$$ xuất hiện với số mũ dương.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Chia hết, ƯCLN và BCNN qua số mũ)</p>

Nếu $$F,G\ne0$$ thì

$$
F\mid G\quad\Longleftrightarrow\quad
v_P(F)\le v_P(G)\quad\forall P\in\mathcal I_K.
$$

Nếu $$F_1,\ldots,F_s$$ đều khác $$0$$ thì

$$
\begin{aligned}
\gcd(F_1,\ldots,F_s)&=\prod_{P\in\mathcal I_K}P^{\min_{1\le i\le s}v_P(F_i)},\\
\operatorname{lcm}(F_1,\ldots,F_s)&=\prod_{P\in\mathcal I_K}P^{\max_{1\le i\le s}v_P(F_i)}.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$G=FH$$ thì $$v_P(G)=v_P(F)+v_P(H)\ge v_P(F)$$. Ngược lại, nếu mọi bất đẳng thức số mũ đều đúng, đặt

$$
H=\frac{\operatorname{lc}(G)}{\operatorname{lc}(F)}
   \prod_{P\in\mathcal I_K}P^{v_P(G)-v_P(F)} .
$$

Mọi số mũ trong tích đều không âm và chỉ hữu hạn số mũ khác $$0$$. Nhân với $$F$$ rồi dùng công thức phân tích cho $$G=FH$$.

Đa thức có các số mũ nhỏ nhất chia mọi $$F_i$$. Nếu $$C$$ là một ước chung, từng số mũ của $$C$$ không vượt quá số mũ tương ứng của bất kỳ $$F_i$$ nào, nên $$C$$ chia đa thức này. Tương tự, đa thức có các số mũ lớn nhất là bội chung và chia mọi bội chung khác $$0$$. Nó cũng chia $$0$$. Cả hai tích đều monic, nên lần lượt là ƯCLN và BCNN.

</details>

**Ví dụ 5 (Đọc ƯCLN và BCNN từ các thừa số)**

Trong $$\mathbb Q[X]$$, xét $$F=3(X-1)^2(X+2)$$ và $$G=-2(X-1)(X+2)^3$$. Các đa thức $$X-1$$ và $$X+2$$ là hai đa thức monic bất khả quy phân biệt. Lấy số mũ nhỏ nhất cho $$\gcd(F,G)=(X-1)(X+2)$$ và số mũ lớn nhất cho $$\operatorname{lcm}(F,G)=(X-1)^2(X+2)^3$$. Tích hai đa thức monic này là $$FG/(-6)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Có vô hạn đa thức bất khả quy monic)</p>

Với mọi trường $$K$$, tập $$\mathcal I_K$$ là vô hạn.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$X$$ bất khả quy nên $$\mathcal I_K$$ khác rỗng. Giả sử $$\mathcal I_K=\{P_1,\ldots,P_r\}$$ hữu hạn. Đặt $$H=P_1\cdots P_r+1$$. Tích có bậc dương, nên $$H$$ cũng có bậc dương. Định lý phân tích cho một đa thức bất khả quy monic chia $$H$$. Nhưng nếu một $$P_i$$ chia $$H$$ thì nó cũng chia $$H-P_1\cdots P_r=1$$, mâu thuẫn với $$\deg P_i\ge1$$. Vì vậy không có danh sách hữu hạn nào chứa hết các phần tử của $$\mathcal I_K$$.

</details>

### 5.3. Vành phân tích duy nhất {#unique-factorization-domains}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Vành phân tích duy nhất)</p>

Một vành nguyên $$R$$ là **vành phân tích duy nhất** (unique factorization domain) nếu mỗi phần tử $$a\in R\setminus(\{0\}\cup R^\times)$$ viết được thành tích hữu hạn các phần tử bất khả quy và sự phân tích là duy nhất sai khác thứ tự và các thừa số khả nghịch. Cụ thể, nếu

$$
a=p_1\cdots p_r=q_1\cdots q_s
$$

với mọi $$p_i,q_j$$ bất khả quy, thì $$r=s$$ và tồn tại một hoán vị $$\sigma$$ của $$\{1,\ldots,r\}$$ sao cho $$p_i$$ liên kết với $$q_{\sigma(i)}$$ với mọi $$i$$. Định lý phân tích ở trên cho thấy $$K[X]$$ thỏa định nghĩa này.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Vành nguyên chính là vành phân tích duy nhất)</p>

Mọi vành nguyên chính (principal ideal domain) đều là vành phân tích duy nhất.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Điều kiện dừng.** Trong vành nguyên chính, một dãy tăng các ideal $$I_0\subseteq I_1\subseteq\cdots$$ phải ổn định. Hợp $$I=\bigcup_n I_n$$ là ideal vì hai phần tử bất kỳ của hợp cùng thuộc một $$I_n$$. Viết $$I=(g)$$. Vì $$g\in I_N$$ với một $$N$$ nào đó, $$I\subseteq I_N$$, nên $$I_n=I$$ với mọi $$n\ge N$$.

**Tồn tại.** Giả sử có một phần tử khác $$0$$, không khả nghịch $$a_0$$ không phân tích được thành tích hữu hạn các phần tử bất khả quy. Nó phải khả quy. Trong một phân tích thành hai thừa số không khả nghịch, ít nhất một thừa số $$a_1$$ cũng không có phân tích bất khả quy. Khi đó $$(a_0)\subsetneq(a_1)$$ vì $$a_1\mid a_0$$ và thương không khả nghịch. Lặp lại sẽ tạo một dãy ideal tăng nghiêm ngặt vô hạn, trái với điều kiện dừng.

**Duy nhất.** Cho $$p$$ bất khả quy và $$p\mid ab$$. Nếu $$p\nmid a$$ thì ideal $$(p)+(a)=(d)$$ có phần tử sinh $$d$$ khả nghịch. Thật vậy, $$d$$ chia $$p$$ và $$a$$ nên nếu liên kết với $$p$$ thì $$p\mid a$$. Vì vậy có $$u,v$$ sao cho $$up+va=1$$. Nhân đẳng thức với $$b$$ cho $$p\mid b$$. Bây giờ nếu $$p_1\cdots p_r=q_1\cdots q_s$$ là hai phân tích bất khả quy, tính nguyên tố của $$p_1$$ cho $$p_1\mid q_j$$ với một $$j$$, và $$q_j$$ phải liên kết với $$p_1$$. Đưa $$q_j$$ lên đầu, viết $$q_j=up_1$$ với $$u$$ khả nghịch, rồi khử $$p_1$$. Lặp lại phép ghép và khử này, mỗi lần gộp hệ số khả nghịch vào phần còn lại. Nếu một vế hết thừa số trước, vế kia sẽ có tích các thừa số không khả nghịch bằng một phần tử khả nghịch, điều không thể xảy ra. Vậy hai phân tích có cùng số thừa số và từng cặp đã ghép liên kết với nhau.

</details>

**Nhận xét 4 (Giảm nghiêm ngặt theo hàm Euclid)**

Nếu hàm Euclid $$\delta$$ còn thỏa $$\delta(d)<\delta(a)$$ mỗi khi $$d\mid a$$ và hai phần tử khác $$0$$ này không liên kết, bước dựng phân tích có thể theo dõi trực tiếp bằng số tự nhiên. Lấy trong các ước không khả nghịch của $$a$$ một ước $$p$$ có $$\delta(p)$$ nhỏ nhất. Nếu $$p=bc$$ với cả $$b,c$$ không khả nghịch thì $$b\mid p$$, $$b\mid a$$ và $$b$$ không liên kết với $$p$$. Hệ quả $$\delta(b)<\delta(p)$$ trái với cách chọn $$p$$. Vậy $$p$$ bất khả quy. Khi chuyển từ $$a$$ sang $$a/p$$, giá trị $$\delta$$ giảm nghiêm ngặt nên việc tách thừa số dừng sau hữu hạn bước. Trong $$K[X]$$, nguyên tắc này được thể hiện bằng công thức $$\deg(a/p)=\deg a-\deg p<\deg a$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương VII, §§ VII.1–VII.3, tr. 256–277.
