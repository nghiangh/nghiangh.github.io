---
title: "Phương trình đại số"
slug: algebraic-equations
topics: [algebra]
order: 120
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

## 1. Dẫn nhập {#introduction}

Các hệ số của một đa thức cho ta tổng và tích của các nghiệm mà chưa cần tìm từng nghiệm. Muốn tính tổng bình phương của các nghiệm, nhận biết nghiệm bội hay tìm một phương trình bậc thấp hơn để giải, ta cần biết cách xử lý những biểu thức không đổi khi đổi thứ tự các nghiệm. Bài viết bắt đầu từ đa thức nhiều biến, xây dựng các đa thức đối xứng và công thức Newton, rồi dùng chúng để nghiên cứu phương trình bậc ba, bậc bốn và các phương trình thuận nghịch.

## 2. Đa thức nhiều biến và hàm đa thức {#multivariate-polynomials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đơn thức, đa chỉ số và bậc)</p>

Cho $$K$$ là trường và $$n\ge1$$. Với **đa chỉ số** (multi-index) $$\alpha=(\alpha_1,\ldots,\alpha_n)\in\mathbb N^n$$, đặt

$$
X^\alpha=X_1^{\alpha_1}\cdots X_n^{\alpha_n},\qquad
\lvert\alpha\rvert=\alpha_1+\cdots+\alpha_n.
$$

**Đa thức $$n$$ biến** (multivariate polynomial) là tổng hữu hạn $$F=\sum_\alpha c_\alpha X^\alpha$$, với $$c_\alpha\in K$$. Các $$X^\alpha$$ là các **đơn thức** (monomials). Hai đa thức bằng nhau khi mọi hệ số tương ứng bằng nhau. Ta cộng theo hệ số và nhân bằng quy tắc $$X^\alpha X^\beta=X^{\alpha+\beta}$$. Các phép toán này xác định $$K[X_1,\ldots,X_n]$$.

Với $$F\ne0$$, **bậc toàn phần** (total degree) và **bậc theo biến** $$X_i$$ (degree in $$X_i$$) lần lượt là

$$
\deg F=\max_{c_\alpha\ne0}\lvert\alpha\rvert,\qquad
\deg_{X_i}F=\max_{c_\alpha\ne0}\alpha_i.
$$

Đa thức khác $$0$$ là **thuần nhất bậc** $$d$$ (homogeneous of degree $$d$$) nếu mọi đơn thức có hệ số khác $$0$$ đều thỏa $$\lvert\alpha\rvert=d$$.

</div>

**Ví dụ 1 (Bậc toàn phần và các thành phần thuần nhất)**

Xét $$F=2X_1^3X_2-X_1X_2^2+4X_2+1$$ trên $$\mathbb Q$$. Các đơn thức lần lượt có bậc toàn phần $$4,3,1,0$$. Do đó $$\deg F=4$$, trong khi $$\deg_{X_1}F=3$$ và $$\deg_{X_2}F=2$$. Gom các hạng tử theo bậc cho phân tích duy nhất của $$F$$ thành tổng các thành phần thuần nhất.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phép thế và tính duy nhất trên một lưới điểm)</p>

Thế $$X_i=x_i$$ vào mỗi đơn thức của $$F$$ xác định một hàm đa thức $$\widehat F:K^n\to K$$. Cho $$E_i\subseteq K$$ sao cho $$\lvert E_i\rvert>\deg_{X_i} F$$ với mọi $$i$$ nếu $$F\ne0$$. Nếu $$F$$ triệt tiêu tại mọi điểm của $$E_1\times\cdots\times E_n$$, thì $$F=0$$. Đặc biệt, trên trường vô hạn, hai đa thức cho cùng một hàm trên $$K^n$$ khi và chỉ khi chúng bằng nhau.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$n=1$$, đây là chặn số nghiệm của đa thức một biến. Giả sử kết quả đúng cho $$n-1$$ biến. Viết $$F=\sum_{j=0}^d F_j(X_1,\ldots,X_{n-1})X_n^j$$, với $$d=\deg_{X_n}F$$ nếu $$F\ne0$$. Cố định một điểm của $$E_1\times\cdots\times E_{n-1}$$. Đa thức một biến còn lại triệt tiêu tại mọi điểm của $$E_n$$ và có bậc không quá $$d$$. Vì vậy tất cả các hệ số $$F_j$$ đều triệt tiêu tại điểm đã cố định. Điều này đúng với mọi điểm trên lưới $$n-1$$ chiều, và bậc của $$F_j$$ theo từng biến không vượt quá bậc tương ứng của $$F$$. Giả thiết quy nạp cho mọi $$F_j=0$$.

</details>

## 3. Đa thức đối xứng {#symmetric-polynomials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đa thức đối xứng và đa thức đối xứng sơ cấp)</p>

Đa thức $$F\in K[X_1,\ldots,X_n]$$ là **đối xứng** (symmetric) nếu đổi thứ tự các biến theo bất kỳ hoán vị $$\sigma\in S_n$$ nào cũng cho cùng một đa thức.

$$
F(X_{\sigma(1)},\ldots,X_{\sigma(n)})=F(X_1,\ldots,X_n).
$$

Đặt $$e_0=1$$. **Đa thức đối xứng sơ cấp** (elementary symmetric polynomial) thứ $$j$$ là tổng các tích của $$j$$ biến có chỉ số phân biệt.

$$
e_j=\sum_{1\le i_1<\cdots<i_j\le n}X_{i_1}\cdots X_{i_j},
\qquad 1\le j\le n .
$$

</div>

**Nhận xét 1 (Cơ sở từ các tổng đơn thức đối xứng)**

Tác động hoán vị các tọa độ chia $$\mathbb N^n$$ thành các quỹ đạo (orbits). Đa thức đối xứng có hệ số bằng nhau trên mọi đơn thức thuộc cùng một quỹ đạo. Vì vậy, lấy tổng các đơn thức phân biệt trong từng quỹ đạo cho một cơ sở của không gian các đa thức đối xứng trên $$K$$. Các tổng này sinh vì ta có thể gom theo quỹ đạo, và độc lập tuyến tính vì các quỹ đạo không có đơn thức chung.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Định lý cơ bản về đa thức đối xứng)</p>

Mỗi đa thức đối xứng $$F\in K[X_1,\ldots,X_n]$$ viết được duy nhất dưới dạng

$$
F=H(e_1,\ldots,e_n),\qquad H\in K[T_1,\ldots,T_n].
$$

Đặc biệt, $$e_1,\ldots,e_n$$ độc lập đại số (algebraically independent) trên $$K$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

So sánh các đa chỉ số theo thứ tự từ điển (lexicographic order), xét tọa độ đầu tiên mà chúng khác nhau. Đơn thức đầu của một đa thức khác $$0$$ là đơn thức có đa chỉ số lớn nhất trong thứ tự này. Vì thứ tự được bảo toàn khi cộng cùng một đa chỉ số, đơn thức đầu của một tích là tích của các đơn thức đầu. Cụ thể, nếu $$\alpha,\beta$$ là các chỉ số đầu của hai thừa số thì chỉ cặp $$(\alpha,\beta)$$ cho chỉ số $$\alpha+\beta$$ lớn nhất.

Giả sử đơn thức đầu của $$F$$ là $$X^\alpha$$ với hệ số $$c$$. Tính đối xứng buộc $$\alpha_1\ge\cdots\ge\alpha_n$$. Thật vậy, nếu $$i<j$$ mà $$\alpha_i<\alpha_j$$, đổi chỗ $$X_i,X_j$$ sẽ tạo một đơn thức có chỉ số lớn hơn và vẫn có hệ số $$c$$. Đơn thức đầu của $$e_j$$ là $$X_1\cdots X_j$$, có hệ số $$1$$. Đặt $$\alpha_{n+1}=0$$. Tích

$$
e_1^{\alpha_1-\alpha_2}e_2^{\alpha_2-\alpha_3}\cdots e_n^{\alpha_n}
$$

có đơn thức đầu $$X^\alpha$$ vì số mũ tại vị trí $$i$$ là $$\sum_{j=i}^n(\alpha_j-\alpha_{j+1})=\alpha_i$$. Trừ $$c$$ lần tích này khỏi $$F$$ để triệt tiêu đơn thức đầu. Tích thuần nhất bậc $$\lvert\alpha\rvert$$ nên bước trừ không làm tăng bậc toàn phần. Có hữu hạn đơn thức dưới chặn bậc ban đầu, còn đơn thức đầu giảm nghiêm ngặt sau mỗi bước. Quá trình dừng và cho biểu diễn cần tìm.

Để chứng minh duy nhất, với $$\gamma\in\mathbb N^n$$, đơn thức đầu của $$e_1^{\gamma_1}\cdots e_n^{\gamma_n}$$ có số mũ $$\alpha_i=\sum_{j=i}^n\gamma_j$$. Các bộ $$\gamma$$ khác nhau cho các bộ $$\alpha$$ khác nhau vì $$\gamma_i=\alpha_i-\alpha_{i+1}$$. Trong một tổ hợp tuyến tính khác $$0$$ của các tích này, đơn thức đầu lớn nhất vì thế không thể bị triệt tiêu. Suy ra $$H(e_1,\ldots,e_n)=0$$ chỉ khi $$H=0$$.

</details>

## 4. Tổng lũy thừa và công thức Newton {#newton-identities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức Newton)</p>

Đặt $$s_k=\sum_{i=1}^n X_i^k$$ với $$k\ge1$$, gọi là **tổng lũy thừa** (power sum) bậc $$k$$. Với các đa thức đối xứng sơ cấp $$e_j$$, công thức Newton cho

$$
\begin{aligned}
s_k+\sum_{j=1}^{k-1}(-1)^je_j s_{k-j}+(-1)^kk e_k &= 0
&& (1\le k\le n),\\
s_k+\sum_{j=1}^{n}(-1)^je_j s_{k-j}&=0
&& (k>n).
\end{aligned}
$$

Vì vậy, biết $$e_1,\ldots,e_n$$ thì tính được mọi $$s_k$$. Theo chiều ngược lại, trong đặc số không, $$s_1,\ldots,s_n$$ xác định lần lượt $$e_1,\ldots,e_n$$ vì bước thứ $$k$$ chỉ cần chia cho $$k$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Làm việc theo từng hệ số của biến hình thức $$t$$. Đặt $$E(t)=\prod_i(1-X_i t)=\sum_{j=0}^{n}(-1)^j e_j t^j$$. Từ công thức chuỗi hình học $$\sum_{k\ge1}X_i^k t^k=X_i t/(1-X_i t)$$, ta được

$$
E(t)\sum_{k\ge1}s_k t^k
=\sum_{i=1}^n X_it\prod_{j\ne i}(1-X_jt).
$$

Ở vế phải, một tích của $$k$$ biến khác chỉ số xuất hiện đúng $$k$$ lần, ứng với cách chọn một biến trong tích làm thừa số đứng ngoài $$X_it$$. Mỗi lần có dấu $$(-1)^{k-1}$$. Vì vậy hệ số của $$t^k$$ ở vế phải là $$(-1)^{k-1}ke_k$$ khi $$k\le n$$, và bằng $$0$$ khi $$k>n$$. Ở vế trái, hệ số là $$\sum_{j=0}^{\min(n,k-1)}(-1)^je_j s_{k-j}$$. So hai vế cho hai công thức.

</details>

**Nhận xét 2 (Hai hệ sinh trong đặc số không)**

Trong đặc số không, ba trường hợp đầu cho $$e_1=s_1$$, $$e_2=(s_1^2-s_2)/2$$ và $$e_3=(s_1^3-3s_1s_2+2s_3)/6$$ khi có ít nhất ba biến. Nói chung, công thức Newton đổi qua lại giữa $$e_1,\ldots,e_n$$ và $$s_1,\ldots,s_n$$ theo từng bậc. Do đó đa thức đối xứng có thể biểu diễn duy nhất theo $$s_1,\ldots,s_n$$. Các công thức không chia cho $$k$$ vẫn có nghĩa trong đặc số dương.

**Ví dụ 2 (Tính tổng lũy thừa bậc cao bằng truy hồi)**

Với ba giá trị có $$e_1=4$$, $$e_2=1$$ và $$e_3=-6$$, ta lần lượt có

$$
\begin{aligned}
s_1&=4,\\
s_2&=e_1s_1-2e_2=16-2=14,\\
s_3&=e_1s_2-e_2s_1+3e_3=56-4-18=34,\\
s_4&=e_1s_3-e_2s_2+e_3s_1=136-14-24=98.
\end{aligned}
$$

Từ bậc $$4$$ trở đi, mỗi tổng lũy thừa chỉ cần ba tổng đứng ngay trước nó.

## 5. Phương trình đại số và phương trình bậc ba {#algebraic-equations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phương trình đại số và nghiệm)</p>

Cho $$P(T)\in K[T]$$ có bậc $$n\ge1$$. Một **phương trình đại số** (algebraic equation) là phương trình $$P(x)=0$$. Khi chỉ định một trường mở rộng $$L/K$$, ta tìm các nghiệm $$x\in L$$ của phương trình. Trên $$\mathbb C$$, đa thức có đúng $$n$$ nghiệm tính theo bội. Chia cho hệ số đầu để viết phương trình dưới dạng monic.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Hệ thức Viète và biểu thức đối xứng của các nghiệm)</p>

Nếu $$P(T)=T^n+a_1T^{n-1}+\cdots+a_n=\prod_{i=1}^n(T-x_i)$$ trong một trường mở rộng của $$K$$, thì

$$
e_j(x_1,\ldots,x_n)=(-1)^ja_j,\qquad 1\le j\le n.
$$

Do đó, mọi biểu thức đa thức đối xứng $$F=H(e_1,\ldots,e_n)$$ có hệ số trong $$K$$ nhận giá trị $$H(-a_1,a_2,\ldots,(-1)^na_n)$$ tại danh sách nghiệm. Hệ thức theo từ việc so hệ số của $$T^{n-j}$$ trong tích, nơi mỗi hạng tử chọn $$-x_i$$ ở đúng $$j$$ thừa số.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Biệt thức của đa thức monic)</p>

Với các nghiệm $$x_1,\ldots,x_n$$ kể theo bội, **biệt thức** (discriminant) của $$P$$ monic là

$$
\operatorname{disc}(P)=\prod_{1\le i<j\le n}(x_i-x_j)^2 .
$$

Tích này là bình phương của tích Vandermonde. Nó đối xứng vì hoán vị chỉ đổi thứ tự các cặp và có thể đổi dấu từng hiệu trước khi bình phương. Do đó biệt thức là một đa thức theo các hệ số của $$P$$. Tích bằng $$0$$ đúng khi có hai vị trí trong danh sách nghiệm mang cùng một giá trị, tức khi $$P$$ có nghiệm bội.

</div>

### 5.1. Công thức Cardano {#cardano}

Từ đây ta giải phương trình trong $$\mathbb C$$. Một phương trình **giải được bằng căn thức** (solvable by radicals) nếu các nghiệm biểu diễn được từ các hệ số và các số hữu tỷ bằng hữu hạn phép cộng, trừ, nhân, chia và khai căn. Để áp dụng công thức Cardano, trước hết đưa phương trình bậc ba về dạng khuyết hạng tử bậc hai.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Đưa phương trình bậc ba về dạng khuyết)</p>

Với phương trình monic $$x^3+ax^2+bx+c=0$$, phép đặt $$x=y-a/3$$ cho $$y^3+py+q=0$$, trong đó

$$
p=b-\frac{a^2}{3},\qquad
q=\frac{2a^3}{27}-\frac{ab}{3}+c .
$$

Khi khai triển, hệ số của $$y^2$$ là $$-a+a=0$$, hệ số của $$y$$ là $$a^2/3-2a^2/3+b$$, còn hằng số là $$-a^3/27+a^3/9-ab/3+c$$. Sau khi tìm $$y$$, lấy lại $$x=y-a/3$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức Cardano và điều kiện ghép căn bậc ba)</p>

Với phương trình $$y^3+py+q=0$$, đặt

$$
D_C=\left(\frac q2\right)^2+\left(\frac p3\right)^3,\qquad
U=-\frac q2+\sqrt{D_C},\qquad V=-\frac q2-\sqrt{D_C}.
$$

Chọn $$u,v\in\mathbb C$$ sao cho $$u^3=U$$, $$v^3=V$$ và $$uv=-p/3$$. Với $$\omega=e^{2\pi i/3}$$, danh sách ba nghiệm kể theo bội là

$$
y_j=\omega^j u+\omega^{-j}v,\qquad j=0,1,2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$y=u+v$$. Ta có

$$
(u+v)^3+p(u+v)+q=u^3+v^3+q+(3uv+p)(u+v).
$$

Để vế phải triệt tiêu, yêu cầu $$u^3+v^3=-q$$ và $$uv=-p/3$$. Do đó $$u^3,v^3$$ là hai nghiệm của $$Z^2+qZ+(-p/3)^3=0$$. Giải phương trình bậc hai cho $$U,V$$ như trên.

Nếu $$U\ne0$$, chọn một căn bậc ba $$u$$ của $$U$$ và đặt $$v=-p/(3u)$$. Vì $$UV=(-p/3)^3$$ nên $$v^3=V$$. Nếu $$U=0$$ và $$V\ne0$$, đổi vai trò của $$U,V$$. Nếu cả hai bằng $$0$$ thì $$p=q=0$$, ta lấy $$u=v=0$$. Phép nhân $$u$$ với $$\omega^j$$ và $$v$$ với $$\omega^{-j}$$ giữ nguyên các lập phương và tích.

Để kiểm tra cả bội nghiệm, dùng $$1+\omega+\omega^2=0$$. Tổng các $$y_j$$ bằng $$0$$, tổng bình phương của chúng bằng $$6uv$$, nên tổng các tích đôi bằng $$-3uv=p$$. Tích ba số là $$u^3+v^3=-q$$ vì $$(u+\omega v)(u+\omega^2v)=u^2-uv+v^2$$. Vậy $$\prod_{j=0}^2(Y-y_j)=Y^3+pY+q$$, kể cả khi có các giá trị trùng nhau.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Biệt thức và số nghiệm thực của phương trình bậc ba)</p>

Với $$P(Y)=Y^3+pY+q$$, ta có $$\operatorname{disc}(P)=-4p^3-27q^2=-108D_C$$. Nếu $$p,q\in\mathbb R$$, dấu của $$D_C$$ phân loại nghiệm như sau.

- $$D_C>0$$ cho một nghiệm thực và hai nghiệm phức liên hợp không thực.
- $$D_C=0$$ cho ít nhất một nghiệm bội. Nếu $$p=q=0$$, nghiệm $$0$$ có bội ba. Nếu không, các nghiệm là $$-3q/(2p)$$ có bội hai và $$3q/p$$ có bội một.
- $$D_C<0$$ cho ba nghiệm thực phân biệt.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Gọi hai trong ba nghiệm là $$y_1,y_2$$ và đặt $$r=y_1+y_2$$, $$s=y_1y_2$$. Nghiệm còn lại bằng $$-r$$. Hệ thức Viète cho $$p=s-r^2$$ và $$q=rs$$. Khi đó

$$
\begin{aligned}
\operatorname{disc}(P)
&=(y_1-y_2)^2(y_1+r)^2(y_2+r)^2\\
&=(r^2-4s)(2r^2+s)^2\\
&=4(r^2-s)^3-27r^2s^2=-4p^3-27q^2.
\end{aligned}
$$

Với hệ số thực, nghiệm không thực đi theo cặp liên hợp. Nếu cả ba nghiệm thực và phân biệt, tích các bình phương hiệu dương. Nếu có một nghiệm thực $$z$$ và cặp liên hợp không thực $$w,\overline w$$, tích $$(z-w)^2(z-\overline w)^2=\lvert z-w\rvert^4$$ dương, còn $$(w-\overline w)^2<0$$. Vì vậy biệt thức âm. Trường hợp biệt thức bằng $$0$$ có nghiệm bội. Nếu $$p\ne0$$, đặt $$t=-3q/(2p)$$. Từ $$4p^3+27q^2=0$$ suy ra $$p=-3t^2$$ và $$q=2t^3$$. Do đó $$P(Y)=(Y-t)^2(Y+2t)$$, trong đó nghiệm đơn là $$-2t$$.

</details>

**Ví dụ 3 (Giải một phương trình bậc ba từ dạng tổng quát)**

Cho $$x^3-3x^2-3x-4=0$$. Đặt $$x=y+1$$ thì phương trình trở thành $$y^3-6y-9=0$$. Các đại lượng của Cardano là

$$
D_C=\frac{81}{4}-8=\frac{49}{4},\qquad
U=8,\qquad V=1.
$$

Chọn $$u=2$$ và $$v=1$$, đúng điều kiện $$uv=2=-p/3$$. Do đó các nghiệm theo $$y$$ là $$3,2\omega+\omega^2,2\omega^2+\omega$$. Cộng $$1$$ và dùng $$1+\omega+\omega^2=0$$ cho ba nghiệm $$x=4,\omega,\omega^2$$. Quả thật, đa thức ban đầu bằng $$(X-4)(X^2+X+1)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Công thức lượng giác khi có ba nghiệm thực)</p>

Giả sử $$p,q\in\mathbb R$$ và $$D_C<0$$. Khi đó $$p<0$$. Đặt $$d=\sqrt{-p/3}>0$$ và $$\theta=\tfrac13\arccos(-q/(2d^3))$$. Ba nghiệm là

$$
y_j=2d\cos\left(\theta+\frac{2j\pi}{3}\right),\qquad j=0,1,2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Từ $$D_C<0$$ suy ra $$\lvert q\rvert<2d^3$$, nên $$0<\theta<\pi/3$$. Đặt $$y=2d\cos t$$ và dùng $$p=-3d^2$$. Khi đó

$$
y^3+py+q=2d^3(4\cos^3t-3\cos t)+q=2d^3\cos(3t)+q.
$$

Với $$t=\theta+2j\pi/3$$, vế phải bằng $$0$$. Các giá trị cosin tương ứng nằm lần lượt trong $$(1/2,1)$$, $$(-1,-1/2)$$ và $$(-1/2,1/2)$$, nên cho ba nghiệm phân biệt.

</details>

## 6. Phương trình bậc bốn {#quartic-equations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Dạng khuyết của phương trình bậc bốn)</p>

Đặt $$x=y-a/4$$ trong phương trình monic $$x^4+ax^3+bx^2+cx+d=0$$. Khai triển và gom theo lũy thừa của $$y$$ cho $$y^4+py^2+qy+r=0$$, với

$$
p=b-\frac{3a^2}{8},\qquad
q=c-\frac{ab}{2}+\frac{a^3}{8},\qquad
r=d-\frac{ac}{4}+\frac{a^2b}{16}-\frac{3a^4}{256}.
$$

Hệ số của $$y^3$$ bằng $$-a+a=0$$. Nếu $$q=0$$, ta được **phương trình trùng phương** (biquadratic equation), giải bằng cách đặt $$z=y^2$$ để có $$z^2+pz+r=0$$. Mỗi nghiệm $$z$$ cho các nghiệm của $$y^2=z$$. Nếu $$r=0$$, có thể tách ngay nhân tử $$y$$ để hạ bậc.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phương pháp Ferrari)</p>

Giả sử $$q\ne0$$ trong phương trình $$y^4+py^2+qy+r=0$$. Chọn một nghiệm $$m$$ của **phương trình phụ bậc ba** (resolvent cubic)

$$
R(M)=M^3+2pM^2+(p^2-4r)M-q^2=0.
$$

Vì $$R(0)=-q^2\ne0$$, chọn được $$s$$ sao cho $$s^2=m$$ và $$s\ne0$$. Đặt $$t=-q/(2s)$$. Khi đó phương trình bậc bốn phân thành hai phương trình bậc hai

$$
y^2-sy+\frac{p+m}{2}-t=0,\qquad
y^2+sy+\frac{p+m}{2}+t=0.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Ý tưởng là thêm một hạng tử bậc hai và một hằng số vào mỗi vế để tạo bình phương. Cụ thể, phương trình đã cho tương đương với

$$
\left(y^2+\frac{p+m}{2}\right)^2=my^2-qy+\frac{(p+m)^2}{4}-r.
$$

Yêu cầu vế phải bằng $$(sy+t)^2$$. So hệ số của $$y^2$$ và $$y$$ cho $$s^2=m$$ và $$2st=-q$$. Khi đó hệ số tự do của bình phương là $$t^2=q^2/(4m)$$. Để bằng hệ số tự do ở vế phải, cần $$q^2=m\bigl((p+m)^2-4r\bigr)$$, chính là $$R(m)=0$$. Lấy hiệu hai bình phương rồi đặt từng nhân tử bằng $$0$$ cho hai phương trình đã nêu.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Cách nhìn của Euler về cùng phương trình phụ)</p>

Cho $$y_1,y_2,y_3,y_4$$ là danh sách nghiệm của $$Y^4+pY^2+qY+r$$. Đặt $$u=y_1+y_2$$, $$v=y_1+y_3$$, $$w=y_1+y_4$$. Khi đó $$u^2,v^2,w^2$$ là ba nghiệm của $$R$$. Ngược lại, chọn căn bậc hai $$u,v,w$$ của ba nghiệm $$R$$ theo điều kiện $$uvw=-q$$. Bốn nghiệm của phương trình bậc bốn là

$$
\frac{u+v+w}{2},\qquad
\frac{u-v-w}{2},\qquad
\frac{-u+v-w}{2},\qquad
\frac{-u-v+w}{2}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$\sum_i y_i=0$$, cộng các định nghĩa của $$u,v,w$$ cho $$u+v+w=2y_1$$, rồi suy ra ba biểu thức còn lại. Đặt $$S_1=u^2+v^2+w^2$$, $$S_2=u^2v^2+u^2w^2+v^2w^2$$. Ghép hai nghiệm đầu và hai nghiệm cuối, ta được tích

$$
\left(Y^2-uY+\frac{u^2-(v+w)^2}{4}\right)
\left(Y^2+uY+\frac{u^2-(v-w)^2}{4}\right).
$$

Hệ số bậc hai là $$-S_1/2$$, hệ số bậc nhất là $$-uvw$$, và hằng số là $$(S_1^2-4S_2)/16$$. Thật vậy, nếu hai hằng số của các thừa số là $$A,B$$ thì các hệ số đó lần lượt bằng $$A+B-u^2$$, $$u(A-B)$$ và $$AB$$. Thay các biểu thức của $$A,B$$ cho các công thức trên. So với $$p,q,r$$ được

$$
S_1=-2p,\qquad S_2=p^2-4r,\qquad u^2v^2w^2=q^2.
$$

Đây là các hệ thức Viète của $$R$$. Ngược lại, Viète cho tích của ba nghiệm $$R$$ bằng $$q^2$$, nên có thể chọn dấu các căn để $$uvw=-q$$. Khi $$q=0$$, ít nhất một căn bằng $$0$$ và điều kiện tích tự động đúng. Thay ngược vào tích hai tam thức cho đúng đa thức bậc bốn, nên các công thức cũng bảo toàn bội nghiệm.

</details>

**Nhận xét 3 (Biệt thức của phương trình phụ)**

Với cách đặt của Euler, ba hiệu giữa các nghiệm của $$R$$ là

$$
\begin{aligned}
u^2-v^2&=(y_2-y_3)(y_1-y_4),\\
u^2-w^2&=(y_2-y_4)(y_1-y_3),\\
v^2-w^2&=(y_3-y_4)(y_1-y_2).
\end{aligned}
$$

Mỗi đẳng thức theo từ phép phân tích hiệu hai bình phương và $$\sum_i y_i=0$$. Nhân bình phương của ba hiệu này cho đúng sáu bình phương hiệu giữa các nghiệm bậc bốn. Do đó $$\operatorname{disc}(R)=\operatorname{disc}(P)$$ với $$P(Y)=Y^4+pY^2+qY+r$$.

**Ví dụ 4 (Giải phương trình bậc bốn bằng Ferrari)**

Xét $$y^4-15y^2+10y+24=0$$. Ở đây $$p=-15$$, $$q=10$$, $$r=24$$, nên

$$
R(M)=M^3-30M^2+129M-100=(M-1)(M-4)(M-25).
$$

Chọn $$m=25$$, $$s=5$$ và $$t=-1$$. Khi đó phương trình trở thành $$(y^2+5)^2=(5y-1)^2$$. Lấy hiệu hai bình phương cho

$$
(y^2-5y+6)(y^2+5y+4)
=(y-2)(y-3)(y+1)(y+4)=0.
$$

Bốn nghiệm là $$2,3,-1,-4$$. Cũng có thể lấy $$u=-5,v=-2,w=-1$$ từ các nghiệm của $$R$$ để kiểm tra công thức Euler, vì $$uvw=-10=-q$$.

## 7. Phương trình thuận nghịch và biến đổi nghiệm {#special-equations}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Đa thức thuận nghịch và phản thuận nghịch)</p>

Cho $$P(X)=a_0X^n+a_1X^{n-1}+\cdots+a_n$$ có bậc $$n\ge1$$. Ta gọi $$P$$ là **thuận nghịch** (reciprocal) nếu $$a_j=a_{n-j}$$ với mọi $$j$$. Ta gọi $$P$$ là **phản thuận nghịch** (anti-reciprocal) nếu $$a_j=-a_{n-j}$$ với mọi $$j$$. Hai điều kiện tương đương với các đẳng thức tương ứng

$$
X^nP(1/X)=P(X),\qquad X^nP(1/X)=-P(X).
$$

Nếu $$P$$ thuộc một trong hai dạng thì $$a_n=\pm a_0\ne0$$, nên nghiệm nào cũng khác $$0$$. Từ đẳng thức trên, nếu $$x$$ là nghiệm thì $$1/x$$ cũng là nghiệm. Nếu $$P$$ phản thuận nghịch thì $$P(1)=0$$ và sau khi chia cho $$X-1$$ ta được một đa thức thuận nghịch. Nếu $$P$$ thuận nghịch bậc lẻ, $$P(-1)=0$$ và sau khi chia cho $$X+1$$ ta được một đa thức thuận nghịch bậc chẵn.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Thế $$1$$ vào đẳng thức phản thuận nghịch cho $$P(1)=-P(1)$$. Viết $$P=(X-1)Q$$ và thế vào cùng đẳng thức cho $$(1-X)X^{n-1}Q(1/X)=-(X-1)Q(X)$$. Khử $$X-1$$ cho tính thuận nghịch của $$Q$$. Nếu $$P$$ thuận nghịch bậc lẻ, thế $$-1$$ cho $$-P(-1)=P(-1)$$. Tách $$X+1$$ rồi dùng $$X(1/X+1)=X+1$$ để khử nhân tử này khỏi hai vế và thu được tính thuận nghịch của thương.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hạ bậc phương trình thuận nghịch bằng phép thế)</p>

Cho $$P$$ thuận nghịch bậc $$2m$$, viết $$P(X)=\sum_{j=0}^{2m}a_jX^{2m-j}$$. Đặt $$U=X+X^{-1}$$. Khi đó

$$
\begin{aligned}
X^{-m}P(X)&=Q(U),&
Q(U)&=a_m+\sum_{k=1}^m a_{m-k}S_k(U),\\
S_0(U)&=2,&S_1(U)&=U,&
S_k(U)&=US_{k-1}(U)-S_{k-2}(U)\qquad(k\ge2).
\end{aligned}
$$

Đa thức $$Q$$ có bậc $$m$$. Mỗi nghiệm $$u$$ của $$Q$$ cho các nghiệm của $$P$$ qua phương trình $$x^2-ux+1=0$$. Nếu $$Q(U)=a_0\prod_{j=1}^m(U-u_j)$$, kể theo bội, thì $$P(X)=a_0\prod_{j=1}^m(X^2-u_jX+1)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Chia $$P(X)$$ cho $$X^m$$ rồi ghép các số hạng có lũy thừa $$k$$ và $$-k$$. Vì hệ số ở hai vị trí bằng nhau, cặp thứ $$k$$ cho $$a_{m-k}(X^k+X^{-k})$$. Với $$k\ge2$$,

$$
(X+X^{-1})(X^{k-1}+X^{-(k-1)})
=(X^k+X^{-k})+(X^{k-2}+X^{-(k-2)}).
$$

Công thức truy hồi cho $$X^k+X^{-k}=S_k(U)$$. Từ $$S_1(U)=U$$ và công thức truy hồi, mỗi $$S_k$$ với $$k\ge1$$ có bậc $$k$$ và hệ số đầu $$1$$. Vì vậy $$Q$$ có bậc $$m$$ và hệ số đầu $$a_0$$. Cuối cùng, thế $$U=X+X^{-1}$$ vào phân tích của $$Q$$ rồi nhân với $$X^m$$ cho công thức tích các nhân tử bậc hai.

</details>

**Ví dụ 5 (Hạ bậc một phương trình thuận nghịch bậc bốn)**

Xét $$P(X)=X^4-3X^3+2X^2-3X+1$$. Chia phương trình cho $$x^2$$ vì $$x=0$$ không là nghiệm. Đặt $$u=x+1/x$$ và dùng $$x^2+1/x^2=u^2-2$$. Phương trình trở thành

$$
u^2-2-3u+2=u(u-3)=0.
$$

Với $$u=0$$, ta được $$x^2+1=0$$ và hai nghiệm $$\pm i$$. Với $$u=3$$, ta được $$x^2-3x+1=0$$ và hai nghiệm $$(3\pm\sqrt5)/2$$. Mỗi cặp có tích bằng $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Biến đổi phương trình bằng đa thức của nghiệm)</p>

Cho $$P\in K[X]$$ monic có danh sách nghiệm $$x_1,\ldots,x_n$$ trong một trường phân rã và cho $$G\in K[X]$$. Khi đó đa thức

$$
Q(Y)=\prod_{i=1}^n\bigl(Y-G(x_i)\bigr)
$$

có hệ số trong $$K$$. Khi đã tìm một nghiệm $$u$$ của $$Q$$, các nghiệm tương ứng của $$P$$ được xác định bởi $$P(x)=0$$ và $$G(x)=u$$. Trên trường đã chứa $$u$$, chúng là các nghiệm của $$\gcd(P(X),G(X)-u)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi hệ số của $$Q$$ là một đa thức đối xứng theo $$x_1,\ldots,x_n$$ vì hoán vị chỉ đổi thứ tự các thừa số trong tích. Định lý cơ bản về đa thức đối xứng biểu diễn hệ số đó theo $$e_1(x),\ldots,e_n(x)$$. Các giá trị này thuộc $$K$$ theo Viète, nên $$Q\in K[Y]$$. Điều kiện về ƯCLN theo từ việc giao hai tập nghiệm đúng bằng tập nghiệm của ƯCLN, do chia hết theo một chiều và đẳng thức Bézout theo chiều kia.

</details>

**Ví dụ 6 (Dựng phương trình có nghiệm là bình phương của các nghiệm cũ)**

Xét $$P(X)=X^3-4X^2+X+6$$ và đặt $$G(X)=X^2$$. Từ Viète, $$e_1=4$$, $$e_2=1$$, $$e_3=-6$$. Các tổng lũy thừa ở Mục 4 cho $$s_2=14$$ và $$s_4=98$$. Do đó các nghiệm mới $$x_i^2$$ có các tổng đối xứng sơ cấp

$$
e_1(x_1^2,x_2^2,x_3^2)=14,\qquad
e_2(x_1^2,x_2^2,x_3^2)=\frac{14^2-98}{2}=49,\qquad
e_3(x_1^2,x_2^2,x_3^2)=(-6)^2=36 .
$$

Vậy $$Q(Y)=Y^3-14Y^2+49Y-36=(Y-1)(Y-4)(Y-9)$$. Phép bình phương làm mất thông tin về dấu. Thế các căn tương ứng vào $$P$$ cho các nghiệm $$-1,2,3$$.

## Tài liệu tham khảo {#references}

- Arnaudiès, J.-M., & Fraysse, H. (1992). *Cours de mathématiques, tome 1. Algèbre*. Dunod. Chương X, tr. 405–452.
