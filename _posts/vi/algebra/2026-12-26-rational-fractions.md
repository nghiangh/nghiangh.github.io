---
title: "Phân thức hữu tỷ"
slug: rational-fractions
topics: [algebra]
order: 115
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Khi chia hai đa thức, ta thu được một **phân thức hữu tỷ** (rational fraction). Cùng một phân thức có thể có nhiều cách viết, chẳng hạn $$(X^2-1)/(X-1)$$ và $$X+1$$. Bài viết này khảo sát tính chất của các phân thức hữu tỷ. Sinh viên có thể lướt qua trong lần đọc đầu tiên. Sinh viên có thể bỏ qua bài viết này trong lần đọc đầu tiên.

## 2. Trường phân thức K(X) {#fraction-field}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân thức hữu tỷ và hai đại diện bằng nhau)</p>

Cho $$K$$ là một trường và $$X$$ là biến hình thức. Trên tập $$K[X]\times(K[X]\setminus\{0\})$$, đặt

$$
(A,B)\sim(C,D)\quad\Longleftrightarrow\quad AD=BC.
$$

Một phân thức hữu tỷ là lớp tương đương của một cặp $$(A,B)$$. Ký hiệu lớp đó là $$A/B$$, với **tử số** (numerator) $$A$$ và **mẫu số** (denominator) $$B$$. Ký hiệu $$K(X)$$ chỉ tập các lớp này. Phép cộng và phép nhân được cho bởi

$$
\frac AB+\frac CD=\frac{AD+BC}{BD},
\qquad
\frac AB\frac CD=\frac{AC}{BD}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Cấu trúc trường của K(X))</p>

Hai công thức trên biến $$K(X)$$ thành trường phân thức (fraction field) của $$K[X]$$. Ánh xạ $$A\mapsto A/1$$ nhúng $$K[X]$$ vào $$K(X)$$. Với $$A\ne0$$, nghịch đảo của $$A/B$$ là $$B/A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Quan hệ $$\sim$$ phản xạ và đối xứng theo định nghĩa. Nếu $$AD=BC$$ và $$CF=DE$$ thì $$ADF=BCF=BDE$$. Khử $$D\ne0$$ trong vành nguyên $$K[X]$$ cho $$AF=BE$$, nên quan hệ cũng bắc cầu.

Nếu $$AB'=A'B$$ và $$CD'=C'D$$, ta lần lượt có

$$
\begin{aligned}
(AD+BC)B'D'&=(A'D'+B'C')BD,\\
ACB'D'&=A'C'BD.
\end{aligned}
$$

Do đó hai phép toán cho cùng kết quả khi thay đại diện. Tính giao hoán, tính kết hợp và tính phân phối theo từ tính toán trong $$K[X]$$. Chẳng hạn, tổng ba phân thức với mẫu $$B,D,F$$ có tử $$ADF+BCF+BDE$$ trên mẫu chung $$BDF$$ theo cả hai cách đặt ngoặc. Phần tử không là $$0/1$$, đơn vị là $$1/1$$, và $$-A/B=(-A)/B$$. Ta có $$A/B=0$$ đúng khi $$A=0$$. Nếu $$A\ne0$$, tích với $$B/A$$ bằng $$1$$. Cuối cùng, $$A/1=C/1$$ đúng khi $$A=C$$, nên ánh xạ vào trường là đơn ánh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dạng rút gọn với mẫu monic)</p>

Mỗi $$F\in K(X)$$ có duy nhất một đại diện $$A_0/B_0$$ sao cho $$\gcd(A_0,B_0)=1$$ và $$B_0$$ monic. Mọi đại diện của $$F$$ có dạng

$$
\frac{CA_0}{CB_0},\qquad C\in K[X]\setminus\{0\}.
$$

Dạng này rút gọn đúng khi $$C\in K^\times$$. Phân thức $$0$$ có dạng rút gọn với mẫu monic là $$0/1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với một đại diện $$A/B$$, chia tử và mẫu cho $$D=\gcd(A,B)$$. Sau đó nhân cả hai với nghịch đảo hệ số đầu của mẫu mới. Ta được tử $$A_0$$ và mẫu monic $$B_0$$ nguyên tố cùng nhau.

Nếu $$A/B=A_0/B_0$$ thì $$AB_0=A_0B$$. Vì $$\gcd(A_0,B_0)=1$$, bổ đề Gauss cho $$B_0\mid B$$. Viết $$B=CB_0$$ rồi khử $$B_0$$ từ đẳng thức tích chéo để được $$A=CA_0$$. Bézout cho $$UA_0+VB_0=1$$, nên $$U(CA_0)+V(CB_0)=C$$. Mọi ước chung của tử và mẫu mới đều chia $$C$$, còn $$C$$ là ước chung. Vì thế chúng nguyên tố cùng nhau đúng khi $$C$$ khả nghịch. Nếu mẫu mới cũng monic thì $$C=1$$.

</details>

**Ví dụ 1 (Rút gọn và chuẩn hóa mẫu)**

Trong $$\mathbb Q(X)$$, tách các nhân tử của tử và mẫu

$$
\frac{2X^2-8}{4X^2-12X+8}
=\frac{2(X-2)(X+2)}{4(X-2)(X-1)}
=\frac{(X+2)/2}{X-1}.
$$

Mẫu cuối là monic. Hai đa thức còn lại nguyên tố cùng nhau vì $$X+2$$ nhận giá trị $$3$$ tại nghiệm $$1$$ của mẫu.

## 3. Bậc, định giá, nghiệm và cực {#degree-and-valuations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tích thành nhân tử với số mũ nguyên)</p>

Gọi $$\mathcal I_K$$ là tập các đa thức monic bất khả quy trong $$K[X]$$. Với $$F=A/B\ne0$$, đặt

$$
v_P(F)=v_P(A)-v_P(B)\quad(P\in\mathcal I_K),\qquad
\deg F=\deg A-\deg B.
$$

Ở đây $$v_P(A)$$ là số mũ của $$P$$ trong phân tích đa thức $$A$$. Hai định nghĩa không phụ thuộc vào đại diện. Phân thức $$F$$ có phân tích duy nhất

$$
F=u\prod_{P\in\mathcal I_K}P^{v_P(F)},\qquad
u=\frac{\operatorname{lc}(A)}{\operatorname{lc}(B)}\in K^\times,\qquad
\deg F=\sum_{P\in\mathcal I_K}v_P(F)\deg P.
$$

Chỉ hữu hạn số mũ khác $$0$$. Ta quy ước $$v_P(0)=+\infty$$ và $$\deg 0=-\infty$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khi thay dạng rút gọn bằng một đại diện khác, ta nhân tử và mẫu với cùng một đa thức khác $$0$$. Điều này làm tăng định giá và bậc của cả hai một lượng bằng nhau, còn tỉ số hệ số đầu giữ nguyên. Phân tích tử và mẫu thành các đa thức monic bất khả quy rồi trừ các số mũ tương ứng cho công thức tích. Ngược lại, trong một biểu diễn bằng tích lũy thừa như trên, gom các số mũ dương vào tử và chuyển các số mũ âm xuống mẫu. Hai vế tử và mẫu nguyên tố cùng nhau và mẫu monic, nên biểu diễn đó chính là dạng rút gọn duy nhất. Công thức bậc theo từ công thức bậc của tích.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Định giá và bậc qua phép toán)</p>

$$
\begin{aligned}
v_P(FG)&=v_P(F)+v_P(G),&
v_P(F+G)&\ge\min(v_P(F),v_P(G)),\\
\deg(FG)&=\deg F+\deg G,&
\deg(F+G)&\le\max(\deg F,\deg G).
\end{aligned}
$$

Mỗi bất đẳng thức trở thành đẳng thức khi hai giá trị tương ứng của $$F$$ và $$G$$ khác nhau. Với $$F\ne0$$, $$v_P(F^{-1})=-v_P(F)$$ và $$\deg(F^{-1})=-\deg F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với tích và nghịch đảo, cộng hoặc đổi dấu các số mũ trong phân tích của phân thức. Với tổng, viết $$F=A/B$$ và $$G=C/D$$. Hai số $$v_P(AD)$$ và $$v_P(BC)$$ lần lượt bằng $$v_P(F)+v_P(BD)$$ và $$v_P(G)+v_P(BD)$$. Áp dụng bất đẳng thức định giá cho tử $$AD+BC$$ rồi trừ $$v_P(BD)$$ cho kết quả. Tương tự, $$\deg(AD)=\deg F+\deg(BD)$$ và $$\deg(BC)=\deg G+\deg(BD)$$. Áp dụng quy tắc bậc của tổng đa thức rồi trừ $$\deg(BD)$$. Nếu hai định giá khác nhau hoặc hai bậc khác nhau, quy tắc tương ứng trong $$K[X]$$ cho đẳng thức. Các quy ước về vô cực xử lý trường hợp một phân thức bằng $$0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nghiệm, cực và bậc tại vô cực)</p>

Cho $$F\ne0$$ và $$x\in K$$. Đặt $$m=v_{X-x}(F)$$. Nếu $$m>0$$, $$x$$ là một **nghiệm** (zero) bội $$m$$. Nếu $$m<0$$, $$x$$ là một **cực** (pole) cấp $$-m$$. Nếu $$m=0$$ thì $$x$$ là điểm chính quy (regular point) và giá trị của phân thức tại đó khác $$0$$.

Với $$F=A_0/B_0$$ ở dạng rút gọn, các nghiệm hữu hạn đến từ tử $$A_0$$ và các cực đến từ mẫu $$B_0$$, kèm đúng số mũ của $$X-x$$ trong từng đa thức. Ta định nghĩa bậc tại vô cực (order at infinity) bằng

$$
\operatorname{ord}_{\infty}(F)=v_T\bigl(F(1/T)\bigr)=-\deg F.
$$

Đẳng thức cuối theo từ việc $$T^{\deg A_0}A_0(1/T)$$ và $$T^{\deg B_0}B_0(1/T)$$ đều có hệ số tự do khác $$0$$.

</div>

**Nhận xét 1 (Cực và trường hệ số)**

Ta có $$F\in K[X]$$ khi và chỉ khi $$v_P(F)\ge0$$ với mọi $$P\in\mathcal I_K$$, vì khi ấy mẫu rút gọn bằng $$1$$. Nếu $$K$$ đóng đại số, điều kiện này tương đương với việc $$F$$ không có cực hữu hạn trong $$K$$. Trường hệ số có thể ảnh hưởng đến kết luận về cực. Ví dụ $$1/(X^2+1)$$ không có cực thực, nhưng có hai cực đơn tại $$i$$ và $$-i$$ khi xét trên $$\mathbb C$$.

## 4. Phân tích thành phân thức đơn giản {#partial-fractions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phần đa thức và các phân thức đơn giản)</p>

Cho $$F=A/B$$ ở dạng rút gọn với mẫu monic. Viết $$B=\prod_{i=1}^s P_i^{e_i}$$, trong đó các $$P_i$$ là đa thức monic bất khả quy phân biệt và $$e_i\ge1$$. Tồn tại duy nhất đa thức $$E$$ và các đa thức $$A_{i,j}$$ thỏa

$$
F=E+\sum_{i=1}^{s}\sum_{j=1}^{e_i}\frac{A_{i,j}}{P_i^j},
\qquad
\deg A_{i,j}<\deg P_i.
$$

Ta gọi $$E$$ là **phần đa thức** (polynomial part) và gọi mỗi $$A_{i,j}/P_i^j$$ là một phân thức đơn giản (partial fraction). Khi $$B=1$$, tổng rỗng và $$E=F$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trước hết, chia Euclid $$A=EB+R$$ với $$\deg R<\deg B$$. Khi đó $$F=E+R/B$$. Nếu $$B=1$$ thì $$R=0$$. Giả sử $$B$$ có bậc dương và đặt $$M_i=P_i^{e_i}$$, $$C_i=B/M_i$$.

**Tách các lũy thừa nguyên tố cùng nhau.** Vì $$\gcd(C_i,M_i)=1$$, chọn $$U_i,V_i$$ sao cho $$U_iC_i+V_iM_i=1$$. Lấy $$R_i$$ là dư của $$RU_i$$ theo $$M_i$$. Khi đó $$R_iC_i\equiv R\pmod{M_i}$$, còn $$M_i\mid R_jC_j$$ nếu $$j\ne i$$. Suy ra $$R-\sum_iR_iC_i$$ chia hết cho mỗi $$M_i$$. Các $$M_i$$ đôi một nguyên tố cùng nhau, nên hiệu này chia hết cho $$B$$. Vì $$\deg R_i<\deg M_i$$, mọi tích $$R_iC_i$$ có bậc nhỏ hơn $$\deg B$$. Do vậy hiệu bằng $$0$$ và ta được

$$
\frac RB=\sum_{i=1}^s\frac{R_i}{P_i^{e_i}}.
$$

**Tách từng lũy thừa.** Chia $$R_i$$ cho $$P_i$$ để thu dư $$S_{i,0}$$. Tiếp tục chia thương cho $$P_i$$ để có dư $$S_{i,1}$$, và lặp lại. Bậc ban đầu của $$R_i$$ nhỏ hơn $$e_i\deg P_i$$, nên thương bằng $$0$$ sau nhiều nhất $$e_i$$ phép chia. Thế ngược cho biểu diễn

$$
R_i=\sum_{k=0}^{e_i-1}S_{i,k}P_i^k,
\qquad
\frac{R_i}{P_i^{e_i}}
=\sum_{j=1}^{e_i}\frac{S_{i,e_i-j}}{P_i^j},
\qquad
\deg S_{i,k}<\deg P_i.
$$

**Duy nhất.** Sau khi quy đồng về $$B$$, mỗi phân thức đơn giản cho một tử có bậc nhỏ hơn $$\deg B$$. Do đó $$E$$ phải là thương Euclid của $$A$$ cho $$B$$. Với phần dư $$R$$, mỗi $$R_i$$ có bậc nhỏ hơn $$\deg M_i$$ và thỏa $$R_i\equiv RU_i\pmod{M_i}$$, nên được xác định duy nhất. Trong khai triển theo lũy thừa của $$P_i$$, mỗi $$S_{i,k}$$ cũng được xác định duy nhất qua từng phép chia Euclid.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Cơ sở của trường phân thức trên K)</p>

Họ sau là một cơ sở của không gian vector $$K(X)$$ trên $$K$$

$$
\{X^n:n\ge0\}
\ \cup\
\left\{\frac{X^k}{P^j}: P\in\mathcal I_K,\ j\ge1,\ 0\le k<\deg P\right\}.
$$

Thật vậy, khai triển phần đa thức và từng tử $$A_{i,j}$$ theo cơ sở các lũy thừa của $$X$$ cho biểu diễn của mọi phân thức theo họ này. Tính duy nhất của phân tích thành phân thức đơn giản và tính duy nhất của hệ số đa thức cho tính độc lập tuyến tính.

</div>

**Nhận xét 2 (Dạng tử trên trường thực và trường phức)**

Nếu $$P_i=X-x$$ có bậc $$1$$ thì tử của mỗi phân thức đơn giản ứng với $$P_i$$ là một hằng số. Trên $$\mathbb C$$, mọi nhân tử bất khả quy đều có dạng này. Trên $$\mathbb R$$ có thêm các nhân tử bậc hai bất khả quy. Một nhân tử bậc hai $$Q$$ xuất hiện với số mũ $$e$$ trong mẫu cho một nhóm các số hạng $$(a_jX+b_j)/Q^j$$ với $$1\le j\le e$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phần cực và hệ số của từng lũy thừa âm)</p>

Cho $$F=A/B$$ rút gọn có cực cấp $$m$$ tại $$x\in K$$. Viết $$B=(X-x)^mD$$ với $$D(x)\ne0$$ và đặt $$T=X-x$$. Tìm đa thức $$C(T)=c_0+\cdots+c_{m-1}T^{m-1}$$ thỏa

$$
D(x+T)C(T)\equiv A(x+T)\pmod{T^m}.
$$

Đa thức $$C$$ tồn tại duy nhất. **Phần cực** (principal part) của $$F$$ tại $$x$$ là $$\sum_{k=0}^{m-1} c_k/(X-x)^{m-k}$$. Hệ số $$c_{m-1}$$ của $$1/(X-x)$$ là **thặng dư** (residue) tại $$x$$. Nếu cực đơn, thặng dư bằng $$A(x)/D(x)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$D(x+T)=\sum_{j\ge0}d_jT^j$$ và $$A(x+T)=\sum_{k\ge0}a_kT^k$$, hiểu các hệ số sau bậc của mỗi đa thức bằng $$0$$. Vì $$d_0=D(x)\ne0$$, lần lượt so các hệ số bậc $$0,1,\ldots,m-1$$ cho

$$
c_0=\frac{a_0}{d_0},\qquad
c_k=\frac{a_k-\sum_{j=1}^{k}d_jc_{k-j}}{d_0}\quad(1\le k<m).
$$

Từ điều kiện đồng dư, tử của

$$
F(x+T)-\frac{C(T)}{T^m}
=\frac{A(x+T)-D(x+T)C(T)}{T^mD(x+T)}
$$

chia hết cho $$T^m$$. Sau khi rút gọn, hiệu có mẫu không triệt tiêu tại $$T=0$$, nên không còn cực tại đó. Vì vậy $$C(T)/T^m$$ là toàn bộ phần cực. Với $$m=1$$, chỉ có hệ số $$c_0=A(x)/D(x)$$.

</details>

**Ví dụ 2 (Cực bội và nhân tử bậc hai trong cùng một mẫu)**

Xét $$F=1/\bigl((X-1)^2(X^2+1)\bigr)$$ trên $$\mathbb R$$. Đặt $$T=X-1$$. Khi đó $$X^2+1=T^2+2T+2$$. Ta tính phần cực ở $$1$$ từ

$$
(2+2T)(c_0+c_1T)\equiv1\pmod{T^2},
\qquad
2c_0=1,\qquad 2c_1+2c_0=0.
$$

Vậy $$c_0=1/2$$, $$c_1=-1/2$$. Trừ phần cực khỏi $$F$$ rồi quy đồng cho

$$
\begin{aligned}
F-\frac{1}{2(X-1)^2}+\frac{1}{2(X-1)}
&=\frac{2-(X^2+1)+(X-1)(X^2+1)}
        {2(X-1)^2(X^2+1)}\\
&=\frac{X(X-1)^2}{2(X-1)^2(X^2+1)}
=\frac{X}{2(X^2+1)}.
\end{aligned}
$$

Do $$X^2+1$$ bất khả quy trên $$\mathbb R$$ và tử cuối có bậc $$1$$, ta đã có đủ các phân thức đơn giản trên $$\mathbb R$$.

## 5. Hàm hữu tỷ và phép hợp thành {#rational-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Miền xác định của một phân thức hữu tỷ)</p>

Cho $$L/K$$ là một mở rộng trường và $$F=A_0/B_0$$ ở dạng rút gọn. **Miền xác định** (domain) của $$F$$ trong $$L$$ và **hàm hữu tỷ** (rational function) do $$F$$ xác định được cho bởi

$$
D_L(F)=\{x\in L:B_0(x)\ne0\},\qquad
\widehat F_L:D_L(F)\to L,\qquad x\mapsto\frac{A_0(x)}{B_0(x)} .
$$

Nếu $$S\subseteq L$$, một hàm $$f:S\to L$$ do phân thức $$F\in K(X)$$ biểu diễn khi $$S\subseteq D_L(F)$$ và $$f=\widehat F_L\rvert_S$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Miền xác định và đồng nhất hai phân thức)</p>

Một điểm $$x\in L$$ thuộc $$D_L(F)$$ khi và chỉ khi có một đại diện của $$F$$ với mẫu khác $$0$$ tại $$x$$. Mọi đại diện dùng được tại điểm đó cho cùng giá trị. Nếu hai phân thức nhận cùng giá trị trên một tập vô hạn thuộc miền xác định chung, chúng bằng nhau trong $$K(X)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mọi mẫu của $$F$$ có dạng $$CB_0$$. Nếu mẫu này khác $$0$$ tại $$x$$ thì cả $$C(x)$$ và $$B_0(x)$$ khác $$0$$. Khử $$C(x)$$ cho đúng giá trị $$A_0(x)/B_0(x)$$. Chiều ngược lại dùng đại diện rút gọn. Với hai phân thức $$A/B$$ và $$C/D$$, nếu chúng bằng nhau tại mọi điểm của tập vô hạn đang xét thì $$AD-BC$$ triệt tiêu trên tập đó. Một đa thức khác $$0$$ chỉ có hữu hạn nghiệm, nên $$AD-BC=0$$ và hai phân thức bằng nhau.

</details>

**Ví dụ 3 (Điểm bị loại bởi một đại diện chưa rút gọn)**

Trong ví dụ rút gọn ở Mục 2, biểu thức ban đầu có mẫu bằng $$0$$ tại $$x=2$$, nhưng phân thức rút gọn có mẫu $$X-1$$. Vì vậy $$2\in D_{\mathbb R}(F)$$ và $$F(2)=2$$. Tại $$x=1$$, mẫu rút gọn bằng $$0$$ và tử rút gọn khác $$0$$. Điểm $$1$$ là cực đơn. Nếu miền của biểu thức ban đầu đã được ấn định là $$\mathbb R\setminus\{1,2\}$$, hàm xác định bởi biểu thức đó là hạn chế của $$\widehat F_{\mathbb R}$$ trên miền đã ấn định.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phép hợp thành của phân thức hữu tỷ)</p>

Cho $$G\in K(X)$$ không hằng. Với mọi $$F=A/B\in K(X)$$, phép hợp thành (composition)

$$
(F\circ G)(X)=\frac{A(G(X))}{B(G(X))}
$$

xác định một phần tử của $$K(X)$$ và không phụ thuộc vào đại diện $$A/B$$. Tại mọi điểm $$x\in D_L(G)$$ có $$G(x)\in D_L(F)$$, ta có $$(F\circ G)(x)=F(G(x))$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$G=U/V$$ ở dạng rút gọn. Ta chứng minh $$H(G)\ne0$$ với mọi đa thức $$H\ne0$$. Với $$H$$ hằng, điều này rõ từ phép thế. Nếu $$H=\sum_{k=0}^{n}h_kX^k$$ bậc $$n\ge1$$ và $$H(G)=0$$, nhân với $$V^n$$ cho

$$
h_nU^n+\sum_{k=0}^{n-1}h_kU^kV^{n-k}=0 .
$$

Khi đó $$V\mid h_nU^n$$. Vì $$h_n\ne0$$ và $$U,V$$ nguyên tố cùng nhau, $$V$$ phải là hằng. Vì $$G$$ không hằng, $$U$$ phải có bậc dương. Hạng tử $$h_nU^n$$ có bậc lớn hơn từng hạng tử còn lại, nên tổng trên không thể bằng $$0$$. Đây là mâu thuẫn. Suy ra $$B(G)\ne0$$ và phép thế vào đẳng thức tích chéo của hai đại diện cho cùng phân thức. Sau cùng, lấy dạng rút gọn của $$F$$ và $$G$$. Tại một điểm $$x$$ thỏa hai điều kiện miền xác định, mẫu của $$G$$ khác $$0$$ và $$B(G(x))\ne0$$. Vì vậy có thể tính trực tiếp biểu thức hợp thành tại $$x$$ và thu được $$F(G(x))$$.

</details>

## 6. Khai triển thành chuỗi hình thức {#formal-power-series}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Chuỗi lũy thừa hình thức và phép nhân Cauchy)</p>

Một **chuỗi lũy thừa hình thức** (formal power series) là một dãy hệ số $$(s_n)_{n\ge0}$$ trong $$K$$, ký hiệu $$S=\sum_{n\ge0}s_nX^n$$. Hai chuỗi bằng nhau khi mọi hệ số tương ứng bằng nhau. Cộng theo từng hệ số. Với $$T=\sum_{n\ge0}t_nX^n$$, hệ số bậc $$n$$ của tích là

$$
[X^n](ST)=\sum_{j=0}^{n}s_jt_{n-j}.
$$

Tổng bên phải hữu hạn tại mỗi $$n$$. Tập các chuỗi với hai phép toán này là vành $$K[[X]]$$. Một đa thức được xem là chuỗi có hữu hạn hệ số khác $$0$$. Ký hiệu $$\operatorname{ord}_X(S)$$ chỉ chỉ số nhỏ nhất có hệ số khác $$0$$, với $$\operatorname{ord}_X(0)=+\infty$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Bậc đầu và nghịch đảo của chuỗi hình thức)</p>

Với $$S,T\in K[[X]]$$, ta có

$$
\operatorname{ord}_X(ST)=\operatorname{ord}_X(S)+\operatorname{ord}_X(T),\qquad
\operatorname{ord}_X(S+T)\ge
\min\bigl(\operatorname{ord}_X(S),\operatorname{ord}_X(T)\bigr).
$$

Chuỗi $$Q=\sum_{n\ge0}q_nX^n$$ khả nghịch trong $$K[[X]]$$ khi và chỉ khi $$q_0\ne0$$. Với $$q_0\ne0$$, nghiệm $$S=\sum_{n\ge0}s_nX^n$$ của phương trình $$QS=A=\sum_{n\ge0}a_nX^n$$ tồn tại duy nhất và được xác định bởi

$$
s_0=\frac{a_0}{q_0},\qquad
s_n=\frac{a_n-\sum_{j=1}^{n}q_j s_{n-j}}{q_0}\quad(n\ge1).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$S,T$$ khác $$0$$ với chỉ số đầu lần lượt là $$r,s$$, thì tích có mọi hệ số trước chỉ số $$r+s$$ bằng $$0$$. Hệ số tại $$r+s$$ chỉ có một tích khác $$0$$, của hai hệ số đầu tương ứng. Điều này cho công thức của tích và cho thấy $$K[[X]]$$ là vành nguyên. Bất đẳng thức của tổng theo từ việc cả hai chuỗi đều có hệ số bằng $$0$$ trước chỉ số nhỏ hơn.

Nếu $$Q$$ có nghịch đảo thì hệ số tự do của tích bằng $$1$$, do đó $$q_0\ne0$$. Khi $$q_0\ne0$$, đồng nhất hệ số trong $$QS=A$$ cho $$q_0s_0=a_0$$ và $$q_0s_n+\sum_{j=1}^{n}q_js_{n-j}=a_n$$ ở mỗi bậc $$n\ge1$$. Mỗi bước xác định đúng một hệ số mới từ các hệ số đã biết. Công thức truy hồi bảo đảm mọi hệ số của $$QS$$ bằng hệ số tương ứng của $$A$$. Lấy $$A=1$$ cho nghịch đảo của $$Q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân thức chính quy tại không và chuỗi hình thức hữu tỷ)</p>

Mỗi phân thức $$F=A/B$$ chính quy tại $$0$$ có một đại diện với $$B(0)\ne0$$. Ánh xạ

$$
\Phi:\{A/B\in K(X):B(0)\ne0\}\longrightarrow K[[X]],
\qquad
\Phi(A/B)=AB^{-1},
$$

là một đồng cấu $$K$$-đại số đơn ánh. Trong mô tả miền của $$\Phi$$, $$A/B$$ chạy qua các đại diện có mẫu thỏa điều kiện. Ta gọi ảnh của $$F$$ là **khai triển chuỗi hình thức** tại $$0$$. Một chuỗi $$S=\sum_{n\ge0}s_nX^n$$ có dạng khai triển như vậy đúng khi dãy $$(s_n)$$ thỏa một truy hồi tuyến tính hệ số hằng từ một chỉ số đủ lớn, nghĩa là tồn tại $$d\ge1$$, $$N\ge d$$ và $$\lambda_1,\ldots,\lambda_d\in K$$ sao cho

$$
s_n=\lambda_1s_{n-1}+\cdots+\lambda_d s_{n-d}\qquad(n\ge N).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Phép nhúng.** Nếu $$A/B=C/D$$ với $$B(0),D(0)\ne0$$, thì $$AD=BC$$ và $$B,D$$ khả nghịch trong $$K[[X]]$$. Nhân đẳng thức với $$B^{-1}D^{-1}$$ cho $$AB^{-1}=CD^{-1}$$. Các công thức cộng và nhân của phân thức trùng với quy đồng trong $$K[[X]]$$. Nếu $$AB^{-1}=0$$, nhân với $$B$$ cho $$A=0$$. Vậy $$\Phi$$ là đơn ánh.

**Từ phân thức đến truy hồi.** Nếu $$S=AB^{-1}$$ với $$B=\sum_{j=0}^{d}b_jX^j$$ và $$b_0\ne0$$, thì $$BS=A$$. Khi $$n\ge d$$ và $$n>\deg A$$, hệ số bậc $$n$$ ở vế phải bằng $$0$$, nên

$$
b_0s_n+b_1s_{n-1}+\cdots+b_ds_{n-d}=0.
$$

Chia cho $$b_0$$ cho các hệ số truy hồi $$\lambda_j=-b_j/b_0$$. Nếu $$B$$ là hằng, $$S$$ là đa thức và các hệ số đủ cao đều bằng $$0$$, tương ứng với truy hồi có mọi $$\lambda_j=0$$.

**Từ truy hồi đến phân thức.** Đặt $$B=1-\sum_{j=1}^d\lambda_j X^j$$. Hệ số bậc $$n\ge N$$ của $$BS$$ bằng $$0$$ theo giả thiết. Do đó $$A=BS$$ là một đa thức và $$B(0)=1$$. Nhân với nghịch đảo của $$B$$ trong $$K[[X]]$$ cho $$S=\Phi(A/B)$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Khai triển các lũy thừa của mẫu tuyến tính)</p>

Với $$c\in K$$ và số nguyên $$m\ge1$$, trong $$K[[X]]$$ ta có

$$
\Phi\left(\frac{1}{(1-cX)^m}\right)
=\sum_{n\ge0}\binom{n+m-1}{m-1}c^n X^n .
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khi $$m=1$$, nhân chuỗi $$\sum_{n\ge0}c^nX^n$$ với $$1-cX$$ cho hệ số tự do $$1$$ và mọi hệ số bậc dương bằng $$0$$. Với $$m\ge1$$, lấy lũy thừa bậc $$m$$ của chuỗi đó. Hệ số tại $$X^n$$ nhận một tích $$c^{k_1}\cdots c^{k_m}=c^n$$ từ mỗi bộ số nguyên không âm $$(k_1,\ldots,k_m)$$ có tổng $$n$$. Chọn vị trí $$m-1$$ dấu ngăn trong $$n+m-1$$ vị trí cho đúng $$\binom{n+m-1}{m-1}$$ bộ như vậy. Hệ số nguyên này được hiểu là phần tử tương ứng trong $$K$$.

</details>

**Ví dụ 4 (Hai cách tìm hệ số khai triển)**

Trong $$\mathbb Q(X)$$, xét $$F=1/(1-3X+2X^2)$$ và $$\Phi(F)=\sum_{n\ge0}s_nX^n$$. Nhân chuỗi với mẫu rồi so hệ số cho

$$
s_0=1,\qquad s_1=3,\qquad s_n=3s_{n-1}-2s_{n-2}\quad(n\ge2).
$$

Cách thứ hai là tách mẫu $$(1-X)(1-2X)$$ rồi viết

$$
\frac{1}{(1-X)(1-2X)}
=\frac{2}{1-2X}-\frac{1}{1-X}.
$$

Sau khi khai triển hai chuỗi hình học, hệ số tại $$X^n$$ bằng $$2\cdot 2^n-1=2^{n+1}-1$$. Công thức này cho $$s_0=1$$, $$s_1=3$$ và thỏa truy hồi vừa tìm. Nhờ làm việc theo từng hệ số, cả hai cách đều có nghĩa trong $$\mathbb Q[[X]]$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương VIII, §§ VIII.1–VIII.5, tr. 315–364.
