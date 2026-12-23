---
title: "Cấu trúc số hữu tỷ"
slug: rational-numbers
topics: [algebra]
order: 80
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Phép chia định nghĩa trên số tự nhiên vốn rất trực giác và cơ bản, mà về sau chúng ta hay gọi đây là một phép chia hết (exact division), tức chỉ khi nào $a \times b = c$ thì chúng ta mới có thể định nghĩa phép chia $b = c \div a$. Các nhà toán học muốn xây dựng phép chia với nghĩa rộng hơn: trong trường hợp hai số không chia hết cho nhau, chúng ta vẫn muốn biểu diễn phép chia đó thành một phần tử, với các phép toán (các luật hợp thành trong) tương tự như trên tập $\mathbb Z$. Ý tưởng xây dựng tập số này hoàn toàn tương tự với $\mathbb Z$: xây dựng tập số mới là tập thương dựa trên quan hệ tương đương (equivalence relation) trên tập $\mathbb Z \times \mathbb Z$.

## 2. Xây dựng tập số hữu tỷ {#constructing-the-rationals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Số hữu tỷ là lớp tương đương của các cặp số nguyên)</p>

Trên tập $$D=\mathbb Z\times(\mathbb Z\setminus\{0\})$$, định nghĩa quan hệ $$\sim$$ bằng đẳng thức tích chéo (cross-product equality).

$$
(a,b)\sim(c,d)\quad\Longleftrightarrow\quad ad=bc.
$$

Tập số hữu tỷ (rational numbers) là tập thương (quotient set) $$\mathbb Q=D/{\sim}$$. Ta viết $$[a,b]$$ hoặc $$\frac{a}{b}$$ cho lớp của $$(a,b)$$. Ký hiệu $$\frac{a}{b}$$ ở đây chỉ một lớp tương đương (equivalence class). Phép chia trong $$\mathbb Q$$ sẽ được định nghĩa sau khi có phép nhân và nghịch đảo.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính tương đương của quan hệ tích chéo)</p>

Quan hệ $$\sim$$ trên $$D$$ là phản xạ, đối xứng và bắc cầu.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phản xạ theo $$ab=ba$$. Nếu $$ad=bc$$ thì $$cb=da$$, cho tính đối xứng. Để chứng minh tính bắc cầu, giả sử $$(a,b)\sim(c,d)$$ và $$(c,d)\sim(u,v)$$. Khi đó $$ad=bc$$ và $$cv=du$$, nên

$$
ad v=bc v=bd u.
$$

Vì $$d\ne0$$ và $$\mathbb Z$$ là vành nguyên (integral domain), giản ước $$d$$ để được $$av=bu$$. Đây là điều kiện để $$(a,b)\sim(u,v)$$.

</details>

**Ví dụ 1 (Các phân số biểu diễn cùng một số hữu tỷ)**

Ta có $$[2,3]=[-4,-6]$$ vì $$2(-6)=3(-4)$$. Tổng quát, nếu $$k\in\mathbb Z\setminus\{0\}$$ thì $$[a,b]=[ka,kb]$$ vì $$a(kb)=b(ka)$$. Đặc biệt, nếu $$b<0$$ thì $$[-a,-b]$$ là một đại diện có mẫu dương của cùng lớp.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép cộng và phép nhân trên các lớp)</p>

Hai công thức sau xác định các luật hợp thành trong trên $$\mathbb Q$$.

$$
\begin{aligned}
[a,b]+[c,d]&=[ad+bc,bd],\\
[a,b]\cdot[c,d]&=[ac,bd].
\end{aligned}
$$

Các phép toán này làm cho $$\mathbb Q$$ thành một vành giao hoán, với phần tử trung hòa cộng $$[0,1]$$, đơn vị nhân $$[1,1]$$ và phần tử đối của $$[a,b]$$ là $$[-a,b]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Xác định tốt (well-defined).** Vì $$b,d\ne0$$ nên $$bd\ne0$$. Giả sử $$[a,b]=[a',b']$$, tức $$ab'=a'b$$. Giữ $$[c,d]$$ cố định. Với phép cộng, hai tích chéo của các kết quả bằng nhau vì

$$
\begin{aligned}
(ad+bc)b'd
&=(ab')d^2+bb'cd\\
&=(a'b)d^2+b'bcd\\
&=(a'd+b'c)bd.
\end{aligned}
$$

Với phép nhân, ta có $$(ac)b'd=(a'c)bd$$ từ $$ab'=a'b$$. Hai công thức đối xứng theo hai lớp đầu vào, nên lập luận tương tự cho phép thay đại diện của lớp thứ hai. Kết quả của mỗi phép toán do đó chỉ phụ thuộc vào hai lớp.

**Tính chất của phép cộng.** Tính giao hoán theo công thức. Với ba lớp $$[a,b],[c,d],[u,v]$$, cả hai cách đặt ngoặc cho cùng một lớp có tử số (numerator) $$adv+bcv+bdu$$ và mẫu số (denominator) $$bdv$$, nên phép cộng kết hợp. Ta có $$[a,b]+[0,1]=[a,b]$$ và $$[a,b]+[-a,b]=[0,b^2]=[0,1]$$.

**Tính chất của phép nhân.** Tính giao hoán và kết hợp theo phép nhân ở từng tọa độ. Ta có $$[a,b][1,1]=[a,b]$$. Để kiểm tra tính phân phối, đặt $$x=[a,b]$$, $$y=[c,d]$$ và $$z=[u,v]$$. Khi đó

$$
x(y+z)=[a(cv+du),bdv],\qquad
xy+xz=[ab(cv+du),b^2dv].
$$

Lớp ở vế phải thu được bằng cách nhân cả tử lẫn mẫu của lớp kia với $$b\ne0$$, nên hai lớp bằng nhau. Tính giao hoán của phép nhân cho luật phân phối ở phía còn lại.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phép nhúng (embedding) vành số nguyên vào vành số hữu tỷ)</p>

Ánh xạ $$j\colon\mathbb Z\to\mathbb Q$$ cho bởi $$j(n)=[n,1]$$ là một đồng cấu vành (ring homomorphism) đơn ánh.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Từ quan hệ tích chéo, $$[m,1]=[n,1]$$ tương đương $$m=n$$. Các công thức trên cho

$$
[m,1]+[n,1]=[m+n,1],\qquad
[m,1][n,1]=[mn,1],\qquad j(1)=[1,1].
$$

Do đó $$j$$ là một đơn ánh bảo toàn phép cộng, phép nhân và đơn vị. Ta đồng nhất số nguyên $$n$$ với phần tử $$[n,1]$$ của $$\mathbb Q$$.

</details>

## 3. Cấu trúc trường của số hữu tỷ {#rational-field}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tập số hữu tỷ là một trường)</p>

Với phép cộng và phép nhân đã xây dựng, $$\mathbb Q$$ là một trường (field). Với $$a\ne0$$, nghịch đảo nhân (multiplicative inverse) của $$[a,b]$$ là

$$
[a,b]^{-1}=[b,a].
$$

Nhóm nhân của trường là $$\mathbb Q^\times=\mathbb Q\setminus\{0\}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phần trước đã chứng minh $$\mathbb Q$$ là một vành giao hoán với phần tử không $$[0,1]$$ và đơn vị $$[1,1]$$. Đẳng thức $$[a,b]=[0,1]$$ tương đương $$a\cdot1=b\cdot0$$, tức $$a=0$$. Vì vậy $$[1,1]\ne[0,1]$$. Với mỗi $$[a,b]\ne[0,1]$$, ta có $$a\ne0$$ nên $$[b,a]$$ xác định được và

$$
[a,b][b,a]=[ab,ba]=[1,1].
$$

Vì phép nhân giao hoán, $$[b,a]$$ là nghịch đảo hai phía. Tính duy nhất của nghịch đảo bảo đảm rằng công thức cho cùng một lớp khi thay đại diện của $$[a,b]$$. Vậy vành $$\mathbb Q$$ có đơn vị khác không và mọi phần tử khác không đều khả nghịch, nên $$\mathbb Q$$ là một trường.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép chia trong một trường)</p>

Cho $$x,y\in K$$ với $$y\ne0_K$$. Thương $$x/y$$ được định nghĩa bởi $$x/y=xy^{-1}$$, và là nghiệm duy nhất của phương trình $$yz=x$$. Trong $$\mathbb Q$$, nếu $$x=[a,b]$$, $$y=[c,d]$$ với $$c\ne0$$ thì

$$
\frac{[a,b]}{[c,d]}=[a,b][d,c]=[ad,bc].
$$

Đặc biệt $$[a,b]=j(a)j(b)^{-1}$$. Như vậy ký hiệu phân số $$a/b$$ biểu diễn đúng thương của hai số nguyên khi xét chúng trong $$\mathbb Q$$.

</div>

**Ví dụ 2 (Chia hai số hữu tỷ)**

Với $$x=[3,4]$$ và $$y=[-5,6]$$, ta có $$x/y=[18,-20]=[-9,10]$$. Kiểm tra bằng phép nhân,

$$
[-5,6][-9,10]=[45,60]=[3,4].
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Trường con)</p>

Cho trường $$K$$. Một tập $$L\subseteq K$$ là **trường con** (subfield) nếu là vành con chứa cùng đơn vị $$1_K$$ và đóng đối với phép lấy nghịch đảo của phần tử khác $$0_K$$. Tương đương,

$$
\begin{gathered}
0_K,1_K\in L,\qquad
\forall x,y\in L,\quad (x-y\in L)\land(xy\in L),\\
\forall x\in L\setminus\{0_K\},\quad x^{-1}\in L.
\end{gathered}
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Trường con của tập số hữu tỷ)</p>

Nếu $$L$$ là trường con của $$\mathbb Q$$ thì $$L=\mathbb Q$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$1\in L$$, phép cộng lặp cho $$n\in L$$ với mọi $$n\in\mathbb N$$. Lấy phần tử đối cho $$\mathbb Z\subseteq L$$. Với mọi $$a,b\in\mathbb Z$$ và $$b\ne0$$, trường con $$L$$ chứa $$b^{-1}$$ và do đó chứa $$ab^{-1}=[a,b]$$. Mọi phần tử của $$\mathbb Q$$ đều có dạng này.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đồng cấu từ một trường vào vành khác không)</p>

Cho trường $$K$$, vành khác không $$A$$ và đồng cấu vành $$f\colon K\to A$$ bảo toàn đơn vị. Khi đó $$f$$ là đơn ánh và ảnh $$f(K)$$ là một trường với các phép toán cảm sinh.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$f(x)=0_A$$ với $$x\ne0_K$$ thì $$1_A=f(xx^{-1})=f(x)f(x^{-1})=0_A$$, mâu thuẫn. Vì vậy $$f(x)=f(y)$$ kéo theo $$f(x-y)=0_A$$ và do đó $$x=y$$. Ảnh là một vành giao hoán có cùng đơn vị $$1_A$$. Với phần tử khác không $$f(x)$$, nghịch đảo $$f(x^{-1})$$ nằm trong ảnh. Như vậy ảnh là một trường.

</details>

## 4. Thứ tự trên tập số hữu tỷ {#rational-order}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Số hữu tỷ không âm và thứ tự tự nhiên (natural order))</p>

Mỗi lớp $$x\in\mathbb Q$$ có một đại diện $$[a,b]$$ với $$b>0$$. Ta gọi $$x$$ là **không âm** (nonnegative) nếu $$a\ge0$$ và **dương** nếu $$a>0$$. Điều kiện này không phụ thuộc vào đại diện có mẫu dương. Nếu $$[a,b]=[c,d]$$ và $$b,d>0$$ thì $$ad=bc$$, nên $$a$$ và $$c$$ có cùng dấu hoặc cùng bằng $$0$$.

Ký hiệu $$\mathbb Q_{\ge0}$$ cho tập các số hữu tỷ không âm. Với $$x,y\in\mathbb Q$$, đặt

$$
x\le y\quad\Longleftrightarrow\quad y-x\in\mathbb Q_{\ge0}.
$$

Với $$x=[a,b]$$, $$y=[c,d]$$ và $$b,d>0$$, điều kiện này tương đương với $$ad\le bc$$, vì $$y-x=[bc-ad,bd]$$ có mẫu dương.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính toàn phần và tương thích với phép toán)</p>

Quan hệ $$\le$$ là một thứ tự toàn phần (total order) trên $$\mathbb Q$$, mở rộng thứ tự của $$\mathbb Z$$. Với $$x,y,z\in\mathbb Q$$ và $$t>0$$, ta có

$$
x\le y\quad\Longleftrightarrow\quad x+z\le y+z,
\qquad
x\le y\quad\Longleftrightarrow\quad tx\le ty.
$$

Hai mệnh đề tương đương cũng đúng khi thay $$\le$$ bằng $$<$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Số $$0$$ không âm, nên quan hệ phản xạ. Tổng của hai số hữu tỷ không âm vẫn không âm, vì khi chọn mẫu dương thì tử số của tổng cũng không âm. Nếu $$x\le y$$ và $$y\le z$$ thì $$z-x=(z-y)+(y-x)$$ không âm, cho tính bắc cầu. Nếu cả $$y-x$$ và $$x-y$$ đều không âm thì $$y-x=0$$, vì một số hữu tỷ và phần tử đối của nó chỉ có thể cùng không âm khi bằng $$0$$. Điều đó cho tính phản đối xứng. Tính toàn phần theo dấu của tử số trong một đại diện có mẫu dương của $$y-x$$.

Hai số nguyên được biểu diễn với mẫu $$1$$, nên so sánh tích chéo cho đúng thứ tự trong $$\mathbb Z$$. Cộng cùng $$z$$ vào hai vế giữ nguyên hiệu. Khi nhân với $$t>0$$, hiệu mới là $$t(y-x)$$ và có cùng dấu với $$y-x$$, vì tích với một số có tử và mẫu dương luôn giữ dấu của tử số. Những lập luận này cũng áp dụng cho hiệu dương, tức cho bất đẳng thức nghiêm ngặt.

</details>

**Nhận xét 1 (Dấu của mẫu khi nhân chéo)**

Điều kiện bằng nhau $$ad=bc$$ dùng được với mọi $$b,d\ne0$$. Khi so sánh thứ tự, cần xét dấu của $$bd$$ để đọc dấu của hiệu $$[bc-ad,bd]$$. Nếu $$bd<0$$ thì $$[a,b]\le[c,d]$$ tương đương $$ad\ge bc$$.

**Ví dụ 3 (So sánh khi có mẫu âm)**

Để so sánh $$[3,-4]$$ và $$[-2,3]$$, trước hết đổi $$[3,-4]$$ thành $$[-3,4]$$. Khi hai mẫu đã dương, so sánh $$(-3)\cdot3=-9$$ với $$(-2)\cdot4=-8$$. Vì $$-9<-8$$ nên $$[3,-4]<[-2,3]$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính trù mật (order density) và tính chất Archimedes (Archimedean property))</p>

Với $$x<y$$ trong $$\mathbb Q$$, luôn tồn tại số hữu tỷ nằm giữa $$x$$ và $$y$$. Hơn nữa, với mọi $$t>0$$ và $$r\in\mathbb Q$$, tồn tại $$n\in\mathbb N$$ sao cho $$nt>r$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Số trung điểm $$m=(x+y)/2$$ là hữu tỷ và $$m-x=y-m=(y-x)/2>0$$. Do đó $$x<m<y$$. Lặp lại việc lấy trung điểm giữa $$x$$ và $$m$$ cho vô hạn số hữu tỷ khác nhau trong khoảng $$(x,y)$$.

Nếu $$r<0$$ thì lấy $$n=0$$. Nếu $$r\ge0$$, viết $$t=[a,b]$$ và $$r=[c,d]$$ với $$a,b,d>0$$ và $$c\ge0$$. Vì $$d\ge1$$, ta có $$r\le c$$. Chọn $$n=b(c+1)$$ thì $$nt=a(c+1)\ge c+1>r$$.

</details>

## 5. Trường các phân số của một vành nguyên {#field-of-fractions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xây dựng trường các phân số)</p>

Cho vành nguyên $$A$$. Tồn tại một trường $$K$$ và một đồng cấu vành đơn ánh $$j_A\colon A\to K$$ sao cho mỗi phần tử của $$K$$ có dạng

$$
j_A(a)j_A(b)^{-1},\qquad a\in A,\quad b\in A\setminus\{0_A\}.
$$

Trường $$K$$ gọi là **trường các phân số** (field of fractions) của $$A$$, ký hiệu $$\operatorname{Frac}(A)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trên $$A\times(A\setminus\{0_A\})$$, đặt $$(a,b)\sim(c,d)$$ khi $$ad=bc$$. Tính bắc cầu dùng phép giản ước một mẫu khác không, đúng vì $$A$$ là vành nguyên. Tích $$bd$$ của hai mẫu khác không cũng khác không, nên hai công thức dưới đây luôn cho cặp hợp lệ.

$$
[a,b]+[c,d]=[ad+bc,bd],\qquad [a,b][c,d]=[ac,bd].
$$

Phép kiểm tra không phụ thuộc vào đại diện và các tiên đề vành ở phần xây dựng $$\mathbb Q$$ chỉ dùng tính giao hoán, tính phân phối và khả năng giản ước mẫu khác không. Các tính chất ấy đều đúng trong $$A$$, nên cùng lập luận cho một vành giao hoán với trung hòa $$[0_A,1_A]$$ và đơn vị $$[1_A,1_A]$$. Hai lớp này khác nhau vì $$0_A\ne1_A$$.

Nếu $$[a,b]\ne[0_A,1_A]$$ thì $$a\ne0_A$$ và lớp $$[b,a]$$ là nghịch đảo của nó. Do đó vành vừa dựng là một trường. Ánh xạ $$j_A(a)=[a,1_A]$$ bảo toàn hai phép toán và đơn vị, và đơn ánh theo điều kiện tích chéo. Cuối cùng $$[a,b]=j_A(a)j_A(b)^{-1}$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mở rộng duy nhất từ vành nguyên sang trường)</p>

Cho một đồng cấu vành đơn ánh $$f\colon A\to L$$ từ vành nguyên $$A$$ vào trường $$L$$. Tồn tại duy nhất đồng cấu vành $$\bar f\colon\operatorname{Frac}(A)\to L$$ thỏa $$\bar f\circ j_A=f$$. Đồng cấu mở rộng này là đơn ánh và được cho bởi

$$
\bar f([a,b])=f(a)f(b)^{-1}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tính duy nhất.** Nếu có một đồng cấu mở rộng thì nó phải gửi $$[a,1_A]$$ đến $$f(a)$$ và gửi nghịch đảo của $$[b,1_A]$$ đến $$f(b)^{-1}$$. Vì $$[a,b]=j_A(a)j_A(b)^{-1}$$, công thức của $$\bar f$$ là bắt buộc.

**Tồn tại.** Đơn ánh của $$f$$ cho $$f(b)\ne0_L$$ nếu $$b\ne0_A$$. Nếu $$[a,b]=[c,d]$$ thì $$ad=bc$$, nên $$f(a)f(d)=f(b)f(c)$$. Nhân hai vế với $$f(b)^{-1}f(d)^{-1}$$ cho $$f(a)f(b)^{-1}=f(c)f(d)^{-1}$$. Vì vậy $$\bar f$$ xác định tốt.

Với phép cộng, ta tính

$$
\begin{aligned}
\bar f([a,b]+[c,d])
&=f(ad+bc)f(bd)^{-1}\\
&=\bigl(f(a)f(d)+f(b)f(c)\bigr)
  \bigl(f(b)f(d)\bigr)^{-1}\\
&=f(a)f(b)^{-1}+f(c)f(d)^{-1}.
\end{aligned}
$$

Tương tự $$\bar f([ac,bd])=f(a)f(c)f(b)^{-1}f(d)^{-1}$$, bằng tích của hai ảnh. Công thức $$\bar f([a,1_A])=f(a)$$ cho đồng thời điều kiện mở rộng và bảo toàn đơn vị. Cuối cùng $$\bar f([a,b])=0_L$$ buộc $$f(a)=0_L$$ và $$a=0_A$$, nên hạt nhân chỉ gồm số không. Vì vậy $$\bar f$$ là đơn ánh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tính duy nhất của trường các phân số)</p>

Hai trường các phân số của cùng một vành nguyên đẳng cấu qua duy nhất một đẳng cấu bảo toàn phép nhúng của vành. Đặc biệt, $$\operatorname{Frac}(\mathbb Z)=\mathbb Q$$ theo phép dựng trên, và ảnh của $$\mathbb Q$$ trong bất kỳ trường nào chứa một bản sao của $$\mathbb Z$$ là trường con nhỏ nhất chứa bản sao đó.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$j'\colon A\to K'$$ là một phép nhúng khác có tính chất mọi phần tử của $$K'$$ biểu diễn được dưới dạng $$j'(a)j'(b)^{-1}$$, định lý mở rộng cho một đơn ánh $$\operatorname{Frac}(A)\to K'$$ gửi $$[a,b]$$ đến $$j'(a)j'(b)^{-1}$$. Giả thiết về cách biểu diễn cho tính toàn ánh, nên đây là đẳng cấu duy nhất bảo toàn phép nhúng. Trong một trường chứa bản sao của $$\mathbb Z$$, mọi trường con chứa bản sao ấy cũng chứa nghịch đảo của từng số nguyên khác không và mọi tích $$j(a)j(b)^{-1}$$. Vì thế nó chứa ảnh của $$\mathbb Q$$.

</details>

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.6 *Les nombres rationnels, la structure de corps*, tr. 78–84. ISBN 978-2-04-016450-8.
