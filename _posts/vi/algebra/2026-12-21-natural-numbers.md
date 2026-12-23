---
title: "Tập số tự nhiên"
slug: natural-numbers
topics: [algebra]
order: 40
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Số tự nhiên (natural numbers) là những đại lượng gần với trực giác nhất của con người. Thông qua số tự nhiên con người có thể đếm, có thể đánh thứ tự, và có thể định lượng để so sánh. Trong ngôn ngữ tập hợp, tập số tự nhiên được xem như là tiên đề, tức là chúng ta xem tính chất có thứ tự và đếm được là các tính chất từ trực giác của con người về những con số tự nhiên, và thông qua đó chúng ta xây dựng nên các tập số phức tạp hơn, đầy đủ hơn để mô tả các hiện tượng trong tự nhiên một cách chặt chẽ và chính xác hơn.

## 2. Tiên đề Peano (Peano axioms), quy nạp và đệ quy {#peano-induction-recursion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="axiom">Tiên đề</span> (Cấu trúc số tự nhiên)</p>

Xét bộ $$(\mathbb N,0,S)$$, trong đó $$0\in\mathbb N$$ và $$S\colon\mathbb N\to\mathbb N$$ là **ánh xạ kế tiếp** (successor function). Ta yêu cầu ba điều kiện sau.

1. $$S$$ là đơn ánh, tức $$S(m)=S(n)\Rightarrow m=n$$.
2. $$S(\mathbb N)=\mathbb N\setminus\{0\}$$. Do đó $$0$$ không có số đứng ngay trước, còn mỗi số khác $$0$$ có đúng một số đứng ngay trước.
3. Với $$A\subseteq\mathbb N$$, nếu $$0\in A$$ và $$n\in A\Rightarrow S(n)\in A$$ với mọi $$n\in\mathbb N$$, thì $$A=\mathbb N$$.

</div>

Đặt $$1=S(0)$$, $$2=S(1)$$, $$3=S(2)$$, và tiếp tục như vậy. Bài này dùng quy ước $$\mathbb N=\{0,1,2,\ldots\}$$ và $$\mathbb N_{>0}=\mathbb N\setminus\{0\}$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nguyên lý quy nạp) (principle of induction)</p>

Cho một mệnh đề $$P(n)$$ với biến $$n\in\mathbb N$$. Nếu $$P(0)$$ đúng và $$P(n)\Rightarrow P(S(n))$$ với mọi $$n\in\mathbb N$$, thì $$P(n)$$ đúng với mọi $$n\in\mathbb N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$A=\{n\in\mathbb N\mid P(n)\}$$. Mệnh đề $$P(0)$$ cho $$0\in A$$. Bước quy nạp cho $$n\in A\Rightarrow S(n)\in A$$. Tiên đề thứ ba suy ra $$A=\mathbb N$$.

</details>

**Ví dụ 1 (Một số và số kế tiếp của nó luôn khác nhau)**

Ta có $$S(0)\ne0$$ vì $$0$$ nằm ngoài ảnh của $$S$$. Giả sử $$S(n)\ne n$$. Nếu $$S(S(n))=S(n)$$ thì tính đơn ánh của $$S$$ cho $$S(n)=n$$, mâu thuẫn. Vậy $$S(S(n))\ne S(n)$$. Theo quy nạp, $$S(n)\ne n$$ với mọi $$n\in\mathbb N$$.

### Định nghĩa một ánh xạ bằng đệ quy {#recursion-on-naturals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý đệ quy trên số tự nhiên)</p>

Cho tập $$X$$, giá trị ban đầu $$b\in X$$ và ánh xạ $$g\colon X\to X$$. Tồn tại duy nhất ánh xạ $$u\colon\mathbb N\to X$$ thỏa

$$
u(0)=b,\qquad u(S(n))=g(u(n))\quad(n\in\mathbb N).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tính duy nhất.** Nếu $$u,v$$ đều thỏa hai điều kiện thì $$u(0)=v(0)$$. Từ $$u(n)=v(n)$$ suy ra $$g(u(n))=g(v(n))$$, tức $$u(S(n))=v(S(n))$$. Quy nạp cho $$u=v$$.

**Tồn tại.** Đặt $$H(n,x)=(S(n),g(x))$$ trên $$\mathbb N\times X$$. Gọi $$G$$ là giao của mọi tập con chứa $$(0,b)$$ và đóng dưới tác động của $$H$$. Họ tập con này khác rỗng vì chứa cả $$\mathbb N\times X$$. Tập $$G$$ cũng chứa $$(0,b)$$ và đóng dưới $$H$$. Hơn nữa,

$$
G=\{(0,b)\}\cup H(G).
$$

Bao hàm từ phải sang trái theo hai tính chất vừa nêu. Để có bao hàm ngược, đặt $$B=\{(0,b)\}\cup H(G)$$. Vì $$B\subseteq G$$ nên $$H(B)\subseteq H(G)\subseteq B$$. Do đó $$B$$ là một trong các tập lấy giao và $$G\subseteq B$$.

Đặt $$G_n=\{x\in X\mid(n,x)\in G\}$$. Do $$0$$ không thuộc ảnh của $$S$$, đẳng thức trên cho $$G_0=\{b\}$$. Vì $$S$$ là đơn ánh, một cặp trong $$G$$ có tọa độ đầu là $$S(n)$$ phải đến từ một cặp trong $$G$$ có tọa độ đầu là $$n$$. Cụ thể,

$$
G_{S(n)}=\{g(x)\mid x\in G_n\}.
$$

Vì ảnh của một tập đơn phần tử qua $$g$$ vẫn là tập đơn phần tử, quy nạp cho thấy mỗi $$G_n$$ có đúng một phần tử. Gọi phần tử ấy là $$u(n)$$. Hai công thức của $$G_n$$ cho đúng giá trị ban đầu và bước đệ quy (recursion) cần chứng minh.

</details>

**Nhận xét 1 (Quy nạp và đệ quy)**

Quy nạp chứng minh một mệnh đề $$P(n)$$ tại mọi chỉ số. Đệ quy xây dựng một đối tượng $$u(n)$$ tại mỗi chỉ số và chứng minh công thức xác định nó một cách duy nhất. Nếu giá trị ban đầu hoặc ánh xạ cập nhật phụ thuộc vào một tham số $$a$$, ta cố định $$a$$, áp dụng định lý, rồi ghép các ánh xạ thu được thành một ánh xạ của hai biến.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các cấu trúc Peano đẳng cấu (isomorphic) với nhau)</p>

Nếu $$(\mathbb N',0',S')$$ cũng thỏa ba tiên đề trên, tồn tại duy nhất một song ánh $$\varphi\colon\mathbb N\to\mathbb N'$$ bảo toàn số $$0$$ và phép lấy số kế tiếp.

$$
\varphi(0)=0',\qquad \varphi(S(n))=S'(\varphi(n)).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Định lý đệ quy với giá trị đầu $$0'$$ và bước cập nhật $$S'$$ cho ánh xạ duy nhất $$\varphi$$. Đổi vai trò hai cấu trúc cho ánh xạ $$\psi\colon\mathbb N'\to\mathbb N$$. Hợp thành $$\psi\circ\varphi$$ bảo toàn $$0,S$$, nên theo tính duy nhất trong định lý đệ quy, nó bằng ánh xạ đồng nhất trên $$\mathbb N$$. Tương tự $$\varphi\circ\psi$$ đồng nhất trên $$\mathbb N'$$.

</details>

### Cộng, nhân và lũy thừa {#recursive-arithmetic}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép cộng)</p>

Với mỗi $$a\in\mathbb N$$, định nghĩa hàm $$b\mapsto a+b$$ bằng giá trị đầu $$a$$ và bước cập nhật $$S$$.

$$
a+0=a,\qquad a+S(b)=S(a+b).
$$

Định lý đệ quy cho một phép cộng (addition) duy nhất trên $$\mathbb N\times\mathbb N$$. Đặc biệt $$a+1=a+S(0)=S(a+0)=S(a)$$, nên từ đây ta viết $$S(a)=a+1$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các tính chất của phép cộng)</p>

Với mọi $$a,b,c\in\mathbb N$$, ta có

$$
\begin{aligned}
0+a&=a+0=a,\\
(a+b)+c&=a+(b+c),\\
a+b&=b+a,\\
a+c=b+c&\ \Longrightarrow\ a=b,\\
a+b=0&\ \Longleftrightarrow\ a=b=0.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Phần tử trung hòa và số kế tiếp ở vế trái.** Quy nạp theo $$b$$ cho $$0+b=b$$, vì $$0+0=0$$ và $$0+S(b)=S(0+b)$$. Tương tự, $$S(a)+b=S(a+b)$$. Hai vế bằng $$S(a)$$ tại $$b=0$$, rồi cùng được áp dụng $$S$$ khi thay $$b$$ bởi $$S(b)$$.

**Tính kết hợp (associativity).** Quy nạp theo $$c$$. Trường hợp $$c=0$$ theo định nghĩa. Nếu đẳng thức đúng tại $$c$$ thì

$$
(a+b)+S(c)=S((a+b)+c)=S(a+(b+c))=a+(b+S(c)).
$$

**Tính giao hoán (commutativity).** Quy nạp theo $$b$$ với cơ sở $$a+0=0+a$$. Từ $$a+b=b+a$$ suy ra $$a+S(b)=S(a+b)=S(b+a)=S(b)+a$$.

**Luật giản ước (cancellation) và tổng bằng không.** Để giản ước, quy nạp theo $$c$$. Khi $$c=0$$, đẳng thức đã là $$a=b$$. Nếu $$a+S(c)=b+S(c)$$ thì tính đơn ánh của $$S$$ cho $$a+c=b+c$$, rồi giả thiết quy nạp cho $$a=b$$. Nếu $$b\ne0$$ thì $$b=S(k)$$ với một $$k$$, nên $$a+b=S(a+k)\ne0$$. Vậy $$a+b=0$$ buộc $$b=0$$ và sau đó $$a=0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phép nhân (multiplication) và phép lấy lũy thừa (exponentiation))</p>

Cố định $$a\in\mathbb N$$. Để định nghĩa $$b\mapsto ab$$, bắt đầu từ $$0$$ và lặp phép cộng $$a$$. Để định nghĩa $$b\mapsto a^b$$, bắt đầu từ $$1$$ và lặp phép nhân với $$a$$.

$$
\begin{aligned}
a\cdot0&=0,& a(b+1)&=ab+a,\\
a^0&=1,& a^{b+1}&=a^b a.
\end{aligned}
$$

Ở đây $$0^0=1$$ theo định nghĩa lũy thừa với số mũ tự nhiên.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các tính chất của phép nhân)</p>

Với mọi $$a,b,c\in\mathbb N$$, ta có

$$
\begin{aligned}
0a&=a0=0,& 1a&=a1=a,\\
ab&=ba,& (ab)c&=a(bc),\\
a(b+c)&=ab+ac,& (a+b)c&=ac+bc,\\
ab=0&\ \Longleftrightarrow\ (a=0\lor b=0).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Vai trò của $$0$$ và $$1$$.** Ta có $$a0=0$$ theo định nghĩa và $$a1=a0+a=a$$. Công thức $$0b=0$$ theo quy nạp trên $$b$$ vì $$0(b+1)=0b+0$$.

**Tính giao hoán.** Trước hết, $$(a+1)b=ab+b$$ theo quy nạp trên $$b$$. Tại $$b=0$$ hai vế bằng $$0$$. Bước tiếp theo là

$$
(a+1)(b+1)=(a+1)b+(a+1)=(ab+b)+(a+1)=a(b+1)+(b+1).
$$

Từ đó, nếu $$ab=ba$$ thì $$a(b+1)=ab+a=ba+a=(b+1)a$$. Cơ sở $$a0=0a$$ hoàn tất quy nạp và cũng cho $$1a=a$$ từ $$a1=a$$.

**Tính phân phối (distributivity) và kết hợp.** Quy nạp trên $$c$$ cho $$a(b+c)=ab+ac$$. Hai vế bằng $$ab$$ tại $$c=0$$. Ở bước tiếp theo, $$a(b+(c+1))=a(b+c)+a=(ab+ac)+a=ab+a(c+1)$$. Tính giao hoán cho luật phân phối còn lại. Đối với tính kết hợp, hai vế bằng $$0$$ tại $$c=0$$. Nếu $$(ab)c=a(bc)$$ thì

$$
(ab)(c+1)=(ab)c+ab=a(bc)+ab=a(bc+b)=a(b(c+1)).
$$

Cuối cùng, nếu $$a,b\ne0$$, viết $$b=k+1$$. Khi đó $$ab=ak+a\ne0$$ vì một tổng bằng $$0$$ đòi hỏi cả hai số hạng bằng $$0$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Các quy tắc lũy thừa)</p>

Với $$a,b,m,n\in\mathbb N$$, ta có

$$
a^{m+n}=a^m a^n,\qquad (a^m)^n=a^{mn},\qquad (ab)^n=a^n b^n.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Quy nạp theo $$n$$. Các trường hợp $$n=0$$ theo $$x^0=1$$. Ở đẳng thức thứ nhất, dùng $$a^{m+(n+1)}=a^{m+n}a=(a^m a^n)a=a^m a^{n+1}$$. Ở đẳng thức thứ hai, dùng kết quả thứ nhất để được $$(a^m)^{n+1}=(a^m)^n a^m=a^{mn}a^m=a^{m(n+1)}$$. Ở đẳng thức cuối, $$a^n b^n(ab)=(a^n a)(b^n b)$$ theo tính kết hợp và giao hoán của phép nhân.

</details>

**Ví dụ 2 (Tổng các số lẻ đầu tiên)**

Đặt $$T_0=0$$ và $$T_{n+1}=T_n+(2n+1)$$. Ta chứng minh $$T_n=n^2$$ bằng quy nạp. Cơ sở là $$T_0=0^2$$. Nếu $$T_n=n^2$$ thì

$$
T_{n+1}=n^2+(2n+1)=(n+1)^2.
$$

Do đó tổng $$n$$ số lẻ dương đầu tiên bằng $$n^2$$.

## 3. Thứ tự trên tập số tự nhiên {#natural-order}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Thứ tự xác định bằng phép cộng)</p>

Với $$a,b\in\mathbb N$$, viết $$a\le b$$ nếu có thể cộng vào $$a$$ một số tự nhiên để được $$b$$. Viết $$a<b$$ nếu $$a\le b$$ và $$a\ne b$$.

$$
\begin{aligned}
a\le b&\quad\Longleftrightarrow\quad \exists d\in\mathbb N,\ b=a+d,\\
a<b&\quad\Longleftrightarrow\quad \exists d\in\mathbb N_{>0},\ b=a+d.
\end{aligned}
$$

Luật giản ước cho biết $$d$$ duy nhất nếu tồn tại. Khi đó ta ký hiệu $$d=b-a$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thứ tự trên số tự nhiên là toàn phần) (total order)</p>

Quan hệ $$\le$$ trên $$\mathbb N$$ là phản xạ, phản đối xứng, bắc cầu, và mọi cặp phần tử đều so sánh được. Số $$0$$ là phần tử nhỏ nhất và $$\mathbb N$$ không có phần tử lớn nhất. Hơn nữa,

$$
a<b\quad\Longleftrightarrow\quad a+1\le b.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phản xạ theo $$a=a+0$$. Nếu $$b=a+d$$ và $$c=b+e$$ thì $$c=a+(d+e)$$, cho tính bắc cầu. Nếu thêm $$a=b+e$$ thì $$a=a+(d+e)$$, nên giản ước cho $$d+e=0$$. Do đó $$d=e=0$$ và $$a=b$$, cho tính phản đối xứng.

Để chứng minh tính toàn phần, trước hết lưu ý $$a\le b$$ tương đương $$a+1\le b+1$$. Thật vậy, $$b=a+d$$ tương đương $$b+1=(a+1)+d$$ bằng tính chất phép cộng và luật giản ước. Bây giờ quy nạp theo $$a$$ cho mệnh đề “$$a$$ so sánh được với mọi $$b$$”. Trường hợp $$a=0$$ theo $$b=0+b$$. Ở bước tiếp theo, $$a+1$$ so sánh được với $$0$$. Nếu $$b\ne0$$, viết $$b=b'+1$$. Giả thiết quy nạp cho phép so sánh $$a$$ với $$b'$$, rồi cộng $$1$$ để so sánh $$a+1$$ với $$b$$.

Cuối cùng, $$a<b$$ đúng khi $$b=a+d$$ với $$d\ne0$$. Viết $$d=k+1$$, ta được $$b=(a+1)+k$$, tức $$a+1\le b$$. Ngược lại, $$b=(a+1)+k$$ cho $$b=a+(k+1)$$ với số hạng bù khác $$0$$. Đặc biệt $$a<a+1$$ với mọi $$a$$, nên không có phần tử lớn nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tương thích với phép cộng và phép nhân)</p>

Với $$a,b,c\in\mathbb N$$, nếu $$a\le b$$ thì $$a+c\le b+c$$ và $$ac\le bc$$. Nếu $$a<b$$ thì $$a+c<b+c$$, và khi $$c>0$$ ta cũng có $$ac<bc$$. Do đó $$ac=bc$$ với $$c>0$$ suy ra $$a=b$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Viết $$b=a+d$$. Khi đó $$b+c=(a+c)+d$$ và $$bc=ac+dc$$. Nếu $$a<b$$ thì $$d\ne0$$. Khi $$c>0$$, tích $$dc$$ cũng khác $$0$$ theo tính chất phép nhân. Cuối cùng, nếu $$a\ne b$$ thì tính toàn phần cho $$a<b$$ hoặc $$b<a$$. Nhân với $$c>0$$ giữ bất đẳng thức nghiêm ngặt, nên hai tích khác nhau.

</details>

### Phần tử nhỏ nhất, lớn nhất và các đoạn nguyên {#least-and-greatest-elements}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nguyên lý phần tử nhỏ nhất) (least-element principle)</p>

Mọi tập con khác rỗng của $$\mathbb N$$ đều có phần tử nhỏ nhất theo thứ tự tự nhiên.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$A\subseteq\mathbb N$$ khác rỗng. Gọi $$L$$ là tập các chặn dưới của $$A$$ trong $$\mathbb N$$. Ta có $$0\in L$$. Nếu $$a\in A$$ thì $$a+1\notin L$$, nên $$L\ne\mathbb N$$. Theo tiên đề quy nạp, $$L$$ không thể đóng dưới phép lấy số kế tiếp. Vậy có $$m\in L$$ sao cho $$m+1\notin L$$.

Nếu $$m\notin A$$ thì đối với mọi $$a\in A$$, bao hàm $$m\in L$$ cho $$m\le a$$ và $$m\ne a$$. Vậy $$m<a$$, tức $$m+1\le a$$, kéo theo $$m+1\in L$$, mâu thuẫn. Suy ra $$m$$ vừa thuộc $$A$$ vừa là chặn dưới của $$A$$, nên $$m=\min A$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phần tử lớn nhất của tập bị chặn trên)</p>

Mọi tập con khác rỗng và bị chặn trên của $$\mathbb N$$ đều có phần tử lớn nhất.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tập các chặn trên của $$A$$ khác rỗng, nên có số nhỏ nhất $$M$$. Nếu $$M=0$$ thì $$A=\{0\}$$. Nếu $$M>0$$ thì $$M-1$$ không là chặn trên. Do đó có $$a\in A$$ với $$M-1<a\le M$$. Tính rời rạc của thứ tự cho $$M\le a$$, nên $$a=M$$. Vậy $$M\in A$$ và là phần tử lớn nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đoạn nguyên (integer interval) và tia (ray))</p>

Một tập $$I\subseteq\mathbb N$$ là một khoảng trong thứ tự nếu $$a,b\in I$$ và $$a\le n\le b$$ kéo theo $$n\in I$$. Ký hiệu

$$
[a,b]_{\mathbb N}=\{n\in\mathbb N\mid a\le n\le b\},
\qquad
[a,\infty)_{\mathbb N}=\{n\in\mathbb N\mid a\le n\}.
$$

Mỗi khoảng khác rỗng có phần tử nhỏ nhất $$a$$. Nếu nó bị chặn trên thì có phần tử lớn nhất $$b$$ và bằng $$[a,b]_{\mathbb N}$$. Nếu nó không bị chặn trên thì với mỗi $$n\ge a$$ ta tìm được $$b\in I$$ thỏa $$b\ge n$$. Do đó $$n\in I$$ và $$I=[a,\infty)_{\mathbb N}$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Quy nạp mạnh (strong induction) và nguyên lý phản ví dụ nhỏ nhất)</p>

Nếu với mọi $$n\in\mathbb N$$, việc $$P(k)$$ đúng cho tất cả $$k<n$$ kéo theo $$P(n)$$, thì $$P(n)$$ đúng với mọi $$n\in\mathbb N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu tồn tại phản ví dụ, chọn phản ví dụ nhỏ nhất (least counterexample) $$n$$. Mọi $$k<n$$ đều thỏa $$P(k)$$, nên giả thiết cho $$P(n)$$, mâu thuẫn. Tại $$n=0$$, điều kiện trên mọi $$k<0$$ tự động đúng.

</details>

**Nhận xét 2 (Quy nạp theo đoạn và nguyên lý xuống vô hạn)**

Muốn quy nạp từ $$a$$ trở đi, có thể áp dụng quy nạp thông thường cho mệnh đề $$P(a+n)$$. Trên đoạn $$[a,b]_{\mathbb N}$$, chỉ cần $$P(a)$$ và bước $$P(n)\Rightarrow P(n+1)$$ với $$a\le n<b$$. Thật vậy, phản ví dụ nhỏ nhất, nếu có, phải lớn hơn $$a$$ và sẽ bị loại bằng bước quy nạp từ số đứng ngay trước nó. Nếu bắt đầu tại $$b$$ và dùng bước $$P(n)\Rightarrow P(n-1)$$ với $$a<n\le b$$, ta lập luận tương tự với phản ví dụ lớn nhất.

Cũng vì mọi tập con khác rỗng có phần tử nhỏ nhất, không thể có dãy giảm nghiêm ngặt vô hạn $$u_0>u_1>\cdots$$ trong $$\mathbb N$$. Nếu $$u_j$$ là giá trị nhỏ nhất của dãy thì $$u_{j+1}<u_j$$.

### Phép chia hết và phép chia Euclid {#euclidean-division}

Cho $$a\in\mathbb N$$ và $$b\in\mathbb N_{>0}$$. Ta nói $$a$$ chia hết cho $$b$$, ký hiệu $$b\mid a$$, nếu tồn tại $$q\in\mathbb N$$ sao cho $$a=bq$$. Khi tồn tại, thương chính xác $$q$$ là duy nhất theo luật giản ước của phép nhân.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép chia Euclid) (Euclidean division)</p>

Với mỗi $$a\in\mathbb N$$ và $$b\in\mathbb N_{>0}$$, tồn tại duy nhất một cặp $$(q,r)\in\mathbb N\times\mathbb N$$ thỏa

$$
a=bq+r,\qquad 0\le r<b.
$$

Số $$q$$ là thương nguyên và $$r$$ là số dư.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Tồn tại.** Vì $$b\ge1$$ nên $$b(a+1)\ge a+1>a$$. Tập $$\{m\in\mathbb N\mid bm>a\}$$ khác rỗng, do đó có phần tử nhỏ nhất $$m_0$$. Ta có $$m_0>0$$ vì $$b\cdot0=0\le a$$. Đặt $$q=m_0-1$$. Từ tính nhỏ nhất của $$m_0$$ suy ra

$$
bq\le a<b(q+1)=bq+b.
$$

Bất đẳng thức thứ nhất cho phép đặt $$r=a-bq$$. Bất đẳng thức thứ hai trở thành $$bq+r<bq+b$$, nên $$r<b$$ theo tính toàn phần và tính tương thích với phép cộng.

**Tính duy nhất.** Giả sử $$(q,r)$$ và $$(q',r')$$ cùng thỏa điều kiện. Nếu $$q<q'$$ thì $$q+1\le q'$$ và

$$
a=bq+r<b(q+1)\le bq'\le bq'+r'=a,
$$

mâu thuẫn. Đổi hai cặp cho thấy $$q'<q$$ cũng không thể xảy ra. Do đó $$q=q'$$, và giản ước $$bq$$ trong đẳng thức $$bq+r=bq+r'$$ cho $$r=r'$$.

</details>

**Ví dụ 3 (Đọc thương và số dư (quotient and remainder) từ hai bội liên tiếp)**

Ta có $$6\cdot4=24\le29<30=6\cdot5$$, nên khi chia $$29$$ cho $$6$$, thương là $$4$$ và số dư là $$29-24=5$$. Phép chia hết xảy ra đúng khi số dư bằng $$0$$.

## 4. Tập hữu hạn, vô hạn và đếm được {#finite-infinite-countable}

### Tập hữu hạn và số phần tử {#finite-cardinality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập hữu hạn và tập vô hạn)</p>

Với $$n\in\mathbb N$$, đặt $$[n]=\{k\in\mathbb N\mid 1\le k\le n\}$$, nên $$[0]=\varnothing$$. Một tập $$A$$ là **hữu hạn** (finite) nếu tồn tại một song ánh $$[n]\to A$$ với một $$n\in\mathbb N$$. Nếu không tồn tại số $$n$$ như vậy thì $$A$$ là **vô hạn** (infinite).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (So sánh hai đoạn đầu hữu hạn)</p>

Tồn tại đơn ánh $$[p]\to[q]$$ khi và chỉ khi $$p\le q$$. Vì vậy $$[p]$$ và $$[q]$$ song ánh với nhau khi và chỉ khi $$p=q$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nếu $$p\le q$$ thì phép nhúng $$[p]\subseteq[q]$$ là một đơn ánh. Với chiều còn lại, quy nạp theo $$p$$. Trường hợp $$p=0$$ đúng vì $$0\le q$$ với mọi $$q$$.

Giả sử $$f\colon[p+1]\to[q]$$ là đơn ánh. Khi đó $$q\ge1$$. Nếu $$f(p+1)\ne q$$, hoán đổi hai phần tử $$f(p+1)$$ và $$q$$ trong tập đích, giữ nguyên các phần tử còn lại. Hợp thành với hoán vị này cho một đơn ánh gửi $$p+1$$ đến $$q$$. Nếu $$f(p+1)=q$$, dùng chính $$f$$.

Khi hạn chế đơn ánh đó xuống $$[p]$$, không phần tử nào có ảnh là $$q$$, nên ta được đơn ánh $$[p]\to[q-1]$$. Giả thiết quy nạp cho $$p\le q-1$$, tức $$p+1\le q$$. Nếu có một song ánh giữa hai đoạn, dùng đơn ánh theo cả hai chiều để suy ra $$p=q$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Số phần tử của một tập hữu hạn)</p>

Nếu $$A$$ hữu hạn thì số $$n$$ sao cho $$[n]$$ song ánh với $$A$$ là duy nhất. Ta gọi $$n$$ là số phần tử (cardinality) của $$A$$ và ký hiệu $$\lvert A\rvert=n$$. Đặc biệt $$\lvert\varnothing\rvert=0$$.

Thật vậy, nếu có hai cách đánh số $$[p]\to A$$ và $$[q]\to A$$, hợp thành song ánh thứ nhất với nghịch đảo của song ánh thứ hai cho một song ánh $$[p]\to[q]$$. Định lý vừa chứng minh cho $$p=q$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Đơn ánh, toàn ánh và song ánh giữa hai tập hữu hạn)</p>

Cho $$A,B$$ hữu hạn, với $$\lvert A\rvert=p$$ và $$\lvert B\rvert=q$$. Có đơn ánh $$A\to B$$ khi và chỉ khi $$p\le q$$. Nếu $$B\ne\varnothing$$, có toàn ánh $$A\to B$$ khi và chỉ khi $$p\ge q$$. Có song ánh $$A\to B$$ khi và chỉ khi $$p=q$$. Với ánh xạ từ một tập hữu hạn vào chính nó, đơn ánh, toàn ánh và song ánh là ba điều kiện tương đương.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Dùng các song ánh đánh số để đưa hai tập về $$[p]$$ và $$[q]$$. Hai khẳng định về đơn ánh và song ánh theo định lý so sánh. Nếu $$f\colon[p]\to[q]$$ toàn ánh thì mỗi thớ khác rỗng. Lấy phần tử nhỏ nhất trong mỗi thớ cho đơn ánh $$[q]\to[p]$$, vì hai thớ khác nhau rời nhau. Do đó $$q\le p$$. Ngược lại, nếu $$1\le q\le p$$ thì ánh xạ $$k\mapsto\min\{k,q\}$$ là toàn ánh lên $$[q]$$.

Một đơn ánh từ $$[p]$$ vào chính nó mà bỏ sót một phần tử sẽ cho đơn ánh $$[p]\to[p-1]$$ bằng cách đánh số lại tập đích sau khi bỏ phần tử ấy. Điều này mâu thuẫn với định lý so sánh. Với toàn ánh từ $$[p]$$ vào chính nó, nếu hai phần tử khác nhau có cùng ảnh thì bỏ một trong hai phần tử đó vẫn cho toàn ánh. Sau khi đánh số lại nguồn, ta sẽ có toàn ánh $$[p-1]\to[p]$$, cũng mâu thuẫn. Trường hợp $$p=0$$ chỉ có ánh xạ rỗng, vốn song ánh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tập con của một tập hữu hạn)</p>

Nếu $$C\subseteq A$$ và $$A$$ hữu hạn thì $$C$$ hữu hạn, $$\lvert C\rvert\le\lvert A\rvert$$, và đẳng thức xảy ra đúng khi $$C=A$$. Đặc biệt, một tập con của $$\mathbb N$$ hữu hạn khi và chỉ khi nó bị chặn trên trong $$\mathbb N$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Để chứng minh mọi tập con của $$[p]$$ hữu hạn, quy nạp theo $$p$$. Với $$p=0$$, tập con duy nhất là tập rỗng. Một tập con của $$[p+1]$$ hoặc nằm trong $$[p]$$, hoặc nhận được bằng cách thêm $$p+1$$ vào một tập con của $$[p]$$. Trong trường hợp sau, kéo dài cách đánh số bằng một chỉ số mới. Do đó mọi tập con của $$[p+1]$$ hữu hạn. Qua một song ánh $$[p]\to A$$, kết quả áp dụng cho $$C$$.

Phép nhúng $$C\hookrightarrow A$$ cho bất đẳng thức về số phần tử. Nếu số phần tử bằng nhau, phép nhúng là một đơn ánh giữa hai tập hữu hạn cùng kích thước nên toàn ánh, cho $$C=A$$. Một tập con của $$\mathbb N$$ bị chặn trên bởi $$M$$ nằm trong $$\{0,1,\ldots,M\}$$, tập hữu hạn nhờ song ánh $$k\mapsto k-1$$ từ $$[M+1]$$. Ngược lại, một danh sách hữu hạn các số tự nhiên khác rỗng có chặn trên, chẳng hạn tổng của các số được liệt kê. Tập rỗng cũng bị chặn trên.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Số phần tử của hợp và tích)</p>

Với hai tập hữu hạn $$A,B$$, cả $$A\cup B$$ và $$A\times B$$ đều hữu hạn, và

$$
\begin{aligned}
\lvert A\cup B\rvert&=\lvert A\rvert+\lvert B\rvert-\lvert A\cap B\rvert,\\
\lvert A\times B\rvert&=\lvert A\rvert\lvert B\rvert.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với hai tập rời nhau, đánh số toàn bộ $$A$$ trước, rồi đánh số các phần tử của $$B$$ bằng cách cộng $$\lvert A\rvert$$ vào chỉ số cũ. Đây là một song ánh lên $$[\lvert A\rvert+\lvert B\rvert]$$. Với hai tập bất kỳ, chia hợp thành ba phần rời nhau $$A\setminus B$$, $$B\setminus A$$ và $$A\cap B$$. Trong tổng $$\lvert A\rvert+\lvert B\rvert$$, phần giao được tính hai lần, nên phải trừ một lần.

Với tích, đặt $$p=\lvert A\rvert$$ và $$q=\lvert B\rvert$$. Nếu $$p=0$$ hoặc $$q=0$$ thì tích rỗng. Nếu cả hai dương, đánh số $$A,B$$ bằng $$[p],[q]$$. Gửi $$(i,j)$$ đến $$q(i-1)+j\in[pq]$$. Với mỗi $$k\in[pq]$$, chia $$k-1$$ cho $$q$$ để có thương $$t<p$$ và số dư $$r<q$$. Cặp duy nhất cho ra $$k$$ là $$(t+1,r+1)$$. Do đó ánh xạ trên là song ánh.

</details>

**Ví dụ 4 (Nguyên lý Dirichlet trong một bài toán đếm)**

Nếu xếp $$q+1$$ vật vào $$q$$ ngăn với $$q\ge1$$, ít nhất một ngăn chứa hai vật trở lên. Nếu mỗi ngăn chỉ chứa nhiều nhất một vật, ánh xạ gửi mỗi vật đến ngăn của nó sẽ là đơn ánh $$[q+1]\to[q]$$, điều mà định lý so sánh loại trừ.

### Đếm được và cách liệt kê {#countability}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập đồng lực, đếm được và nhiều nhất đếm được)</p>

Hai tập $$A,B$$ gọi là **đồng lực** (equinumerous) nếu tồn tại song ánh $$A\to B$$. Một tập gọi là **đếm được** (countably infinite) nếu đồng lực với $$\mathbb N$$. Một tập gọi là **nhiều nhất đếm được** (at most countable) nếu hữu hạn hoặc đếm được.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính vô hạn của tập số tự nhiên)</p>

Tập $$\mathbb N$$ là vô hạn. Với tiên đề chọn, một tập $$A$$ là vô hạn khi và chỉ khi tồn tại một đơn ánh $$\mathbb N\to A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ánh xạ $$S\colon\mathbb N\to\mathbb N$$ đơn ánh và bỏ sót $$0$$. Nếu $$\mathbb N$$ hữu hạn thì mọi ánh xạ đơn ánh từ nó vào chính nó phải toàn ánh, mâu thuẫn. Nếu $$\mathbb N$$ đơn ánh vào một tập $$A$$ hữu hạn thì ảnh là một tập con hữu hạn song ánh với $$\mathbb N$$, cũng mâu thuẫn.

Với chiều còn lại, dùng tiên đề chọn để có hàm chọn $$c$$ trên các tập con khác rỗng của $$A$$. Bắt đầu với $$D_0=\varnothing$$. Ở bước $$n$$, đặt $$x_n=c(A\setminus D_n)$$ và $$D_{n+1}=D_n\cup\{x_n\}$$. Mỗi $$D_n$$ hữu hạn nên $$A\setminus D_n$$ khác rỗng. Có thể áp dụng định lý đệ quy trên tập các tập con hữu hạn của $$A$$ để dựng dãy $$D_n$$. Theo cách chọn, $$x_n$$ khác mọi $$x_k$$ với $$k<n$$. Vậy $$n\mapsto x_n$$ là đơn ánh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Liệt kê tăng dần một tập con vô hạn của tập số tự nhiên)</p>

Nếu $$A\subseteq\mathbb N$$ là vô hạn thì tồn tại duy nhất một song ánh tăng nghiêm ngặt $$u\colon\mathbb N\to A$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tập $$A$$ không bị chặn trên, vì tập con bị chặn trên của $$\mathbb N$$ luôn hữu hạn. Vì thế ta định nghĩa được

$$
u(0)=\min A,\qquad u(n+1)=\min\{a\in A\mid a>u(n)\}.
$$

Ánh xạ $$u$$ tăng nghiêm ngặt theo cách dựng. Vì $$u(0)\ge0$$ và $$u(n+1)\ge u(n)+1$$, quy nạp cho $$u(n)\ge n$$. Giả sử $$a\in A$$ không thuộc ảnh của $$u$$. Do $$u(n)\ge n$$, có chỉ số $$n$$ với $$u(n)>a$$. Lấy chỉ số nhỏ nhất như vậy. Ta có $$n>0$$ vì $$u(0)=\min A$$, và $$u(n-1)<a<u(n)$$. Điều này mâu thuẫn với việc $$u(n)$$ là phần tử nhỏ nhất của $$A$$ lớn hơn $$u(n-1)$$.

Mọi song ánh tăng nghiêm ngặt lên $$A$$ phải gửi $$0$$ đến $$\min A$$. Sau khi đã liệt kê đến $$u(n)$$, nó phải gửi $$n+1$$ đến phần tử nhỏ nhất còn lại. Vì vậy mọi song ánh như thế đều thỏa cùng công thức đệ quy, cho tính duy nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Nhận biết tập nhiều nhất đếm được)</p>

Một tập $$A$$ nhiều nhất đếm được khi và chỉ khi tồn tại đơn ánh $$A\to\mathbb N$$. Do đó tập con và ảnh của một tập nhiều nhất đếm được cũng nhiều nhất đếm được.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Một tập hữu hạn có song ánh với $$[n]\subseteq\mathbb N$$, còn tập đếm được có song ánh với $$\mathbb N$$. Ngược lại, đơn ánh từ $$A$$ vào $$\mathbb N$$ làm cho $$A$$ đồng lực với ảnh của nó. Ảnh ấy hoặc hữu hạn, hoặc đếm được theo định lý liệt kê tăng dần.

Đối với tập con, chỉ cần hạn chế đơn ánh. Đối với ảnh, cho $$f\colon A\to B$$ và một đơn ánh $$i\colon A\to\mathbb N$$. Với mỗi $$y\in f(A)$$, gán cho $$y$$ giá trị nhỏ nhất của tập $$\{i(a)\mid f(a)=y\}$$. Hai giá trị $$y$$ khác nhau có các tập chỉ số rời nhau, nên cách gán này là một đơn ánh vào $$\mathbb N$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích và hợp của các tập nhiều nhất đếm được)</p>

Tích $$\mathbb N\times\mathbb N$$ đếm được. Mọi tích hữu hạn của các tập nhiều nhất đếm được cũng nhiều nhất đếm được. Với một họ nhiều nhất đếm được các tập nhiều nhất đếm được, hợp của họ cũng nhiều nhất đếm được nếu đã chọn được một đơn ánh vào $$\mathbb N$$ cho mỗi tập trong họ.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Xét ánh xạ $$\pi(a,b)=2^a(2b+1)$$ từ $$\mathbb N\times\mathbb N$$ vào $$\mathbb N_{>0}$$. Với mỗi $$m>0$$, chọn số mũ $$a$$ lớn nhất sao cho $$2^a\mid m$$. Số mũ đó tồn tại vì $$2^0=1$$ và $$2^a\ge a+1$$ theo quy nạp, nên $$2^a\mid m$$ kéo theo $$a\le m-1$$. Thương $$m/2^a$$ phải lẻ, vì nếu chẵn thì $$2^{a+1}\mid m$$. Do đó $$m=2^a(2b+1)$$ với một $$b\in\mathbb N$$.

Nếu hai biểu diễn có số mũ khác nhau, giản ước lũy thừa của $$2$$ có số mũ nhỏ hơn sẽ cho một số lẻ bằng một số chẵn. Vì vậy số mũ phải bằng nhau, rồi hai thừa số lẻ và hai giá trị $$b$$ cũng bằng nhau. Vậy $$\pi$$ là song ánh. Ánh xạ $$m\mapsto m-1$$ cho song ánh từ $$\mathbb N_{>0}$$ lên $$\mathbb N$$.

Với tích của hai tập nhiều nhất đếm được, dùng một đơn ánh vào $$\mathbb N$$ ở mỗi tọa độ để nhúng tích vào $$\mathbb N\times\mathbb N$$. Lặp lại lập luận cho tích hữu hạn. Với hợp, đánh chỉ số họ bằng $$I\subseteq\mathbb N$$ và viết $$i_j\colon A_j\to\mathbb N$$ cho đơn ánh đã chọn. Với mỗi $$x\in\bigcup_{j\in I}A_j$$, đặt $$j_x=\min\{j\in I\mid x\in A_j\}$$. Ánh xạ

$$
x\longmapsto (j_x,i_{j_x}(x))
$$

là đơn ánh vào $$\mathbb N\times\mathbb N$$. Hai phần tử có cùng ảnh thuộc cùng tập $$A_{j_x}$$ và có cùng ảnh qua một đơn ánh, nên chúng bằng nhau.

</details>

**Nhận xét 3 (Vai trò của phép chọn trong hợp đếm được)**

Khi mỗi tập trong họ đã đi kèm một cách đánh số, chứng minh dùng trực tiếp các cách đánh số đó. Nếu chỉ biết từng tập nhiều nhất đếm được, có thể dùng tiên đề chọn đếm được để chọn đồng thời các đơn ánh cần thiết.

**Ví dụ 5 (Mã hóa một cặp số tự nhiên)**

Cặp $$(3,2)$$ được gửi đến $$2^3(2\cdot2+1)=40$$. Để đọc ngược, chia $$40$$ cho $$2$$ liên tục cho đến khi gặp số lẻ $$5$$. Có ba lần chia, cho tọa độ đầu là $$3$$. Tọa độ thứ hai là $$(5-1)/2=2$$.

### So sánh kích thước vô hạn {#infinite-cardinality}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cantor–Schröder–Bernstein)</p>

Nếu có đơn ánh $$f\colon A\to B$$ và đơn ánh $$g\colon B\to A$$ thì có một song ánh $$A\to B$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$A_0=A\setminus g(B)$$, $$A_{n+1}=g(f(A_n))$$ và $$U=\bigcup_{n\in\mathbb N}A_n$$. Ta có $$g(f(U))=\bigcup_{n\in\mathbb N}A_{n+1}$$, nên

$$
U=A_0\cup g(f(U)).
$$

Trên $$U$$ dùng $$f$$. Trên $$A\setminus U$$, vì $$A_0\subseteq U$$ nên mọi $$x$$ thuộc $$g(B)$$ và có tạo ảnh duy nhất qua $$g$$. Do đó ta định nghĩa được

$$
h(x)=
\begin{cases}
f(x),&x\in U,\\
g^{-1}(x),&x\in A\setminus U,
\end{cases}
$$

trong đó $$g^{-1}$$ là nghịch đảo của song ánh $$g\colon B\to g(B)$$. Mỗi nhánh của $$h$$ là đơn ánh. Nếu $$y=f(x)$$ với $$x\in U$$ thì $$g(y)\in U$$, nên $$y$$ không thể là ảnh của phần tử ở nhánh thứ hai. Vậy $$h$$ đơn ánh.

Với $$y\in B$$, nếu $$g(y)\notin U$$ thì $$h(g(y))=y$$. Nếu $$g(y)\in U$$, nó không thuộc $$A_0$$, nên $$g(y)\in g(f(U))$$. Khi đó $$g(y)=g(f(x))$$ với một $$x\in U$$, và tính đơn ánh của $$g$$ cho $$y=f(x)=h(x)$$. Vậy $$h$$ toàn ánh.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đường chéo Cantor (Cantor’s diagonal argument) và tập lũy thừa)</p>

Với mọi tập $$A$$, không có toàn ánh $$A\to\mathcal P(A)$$. Đặc biệt, $$\mathcal P(\mathbb N)$$ vô hạn và không đếm được.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cho $$f\colon A\to\mathcal P(A)$$. Đặt $$D=\{a\in A\mid a\notin f(a)\}$$. Rõ ràng $$D\in\mathcal P(A)$$. Nếu $$D=f(d)$$ với một $$d\in A$$ thì

$$
d\in D\quad\Longleftrightarrow\quad d\notin f(d)
\quad\Longleftrightarrow\quad d\notin D,
$$

mâu thuẫn. Vậy $$D$$ ở ngoài ảnh của $$f$$. Với $$A=\mathbb N$$, có đơn ánh $$n\mapsto\{n\}$$ vào $$\mathcal P(\mathbb N)$$, nên tập lũy thừa (power set) vô hạn. Kết quả vừa chứng minh loại trừ mọi song ánh từ $$\mathbb N$$ lên nó.

</details>

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992, bản in lại). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương II, § II.1 *Axiomes de Peano. Récurrence*, § II.2 *Ordre naturel dans* $$\mathbb N$$ và § II.3 *Ensembles finis, ensembles infinis. Ensembles dénombrables*, tr. 41–61. ISBN 978-2-04-016450-8.
