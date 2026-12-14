---
title: "Phân phối đều"
slug: uniform-distribution
topics: [statistics]
order: 10
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Phân phối đều gán cùng xác suất cho các tập có cùng độ lớn. Khái niệm độ lớn phụ thuộc vào độ đo tham chiếu. Trên một khoảng, đó là độ dài. Trên một tập hữu hạn, đó là số kết quả. Trên một miền trong mặt phẳng, đó là diện tích. Cả ba trường hợp đều có thể được xây dựng theo cùng một cách.

## Xây dựng phân phối đều từ độ đo tham chiếu {#uniform-laws-from-a-reference-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đều trên một tập đo được)</p>

Cho không gian độ đo $$(S,\mathcal S,\nu)$$ và lấy $$A\in\mathcal S$$ thỏa mãn $$0<\nu(A)<\infty$$. **Phân phối đều trên $$A$$ theo độ đo $$\nu$$** là độ đo xác suất

$$
\mathbb P_A(B)=\frac{\nu(A\cap B)}{\nu(A)},\qquad B\in\mathcal S.
$$

Mật độ của phân phối này đối với $$\nu$$ là

$$

f(x) = \frac{\mathbf 1_A (x)}{\nu(A)}
$$

</div>

Đối với bộ đo lường rời nhau $$B_1,B_2,\ldots$$, giao cắt của chúng với $$A$$ là rời nhau và đáp ứng $$A\cap\bigcup_j B_j=\bigcup_j(A\cap B_j)$$. Do đó, tính thêm đáng kể của $$\nu$$ và chia bằng $$\nu(A)$$ cho ra $$\mathbb P_A(\bigcup_j B_j)=\sum_j\mathbb P_A(B_j)$$. Phương pháp này không âm tính và $$\mathbb P_A(S)=\nu(A)/\nu(A)=1$$. Đối với mỗi loại đo $$B$$, tích hợp mật độ trên $$B$$ sẽ tạo ra $$\int_B\mathbf 1_A/\nu(A)\,d\nu=\nu(A\cap B)/\nu(A)$$.

Với độ đo Lebesgue, cách xây dựng này cho mật độ không đổi trên miền đang xét. Với độ đo đếm, mọi điểm có cùng khối xác suất. Xem bài [Phân phối]{{ '/vi/writing/probability/distribution/' | relative_url }} để phân biệt mật độ và khối xác suất tại một điểm.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy điều kiện và phân phối tích của các luật đều)</p>

1. Nếu $$X$$ có phân phối đều trên $$A$$ và $$C$$ có thể đo bằng $$\nu(A\cap C)>0$$, thì luật của $$X$$ cho $$X\in C$$ là có phân phối đều trên $$A\cap C$$ so với $$\nu$$.
2. Hãy để $$A_1,A_2$$ có biện pháp tích cực hữu hạn theo các độ đo tham chiếu $$\sigma$$ hữu hạn $$\nu_1,\nu_2$$, tương ứng. Một cặp có phân phối đều trên $$A_1\times A_2$$ so với $$\nu_1\otimes\nu_2$$ chính xác khi các phối hợp của nó độc lập và riêng lẻ có phân phối đều trên $$A_1$$ và $$A_2$$ theo các biện pháp tương ứng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự kiện $$\{X\in C\}$$ có khả năng $$\nu(A\cap C)/\nu(A)>0$$. Đối với mỗi loại đo $$B$$, giao điểm của $$\{X\in B\}$$ với sự kiện này là $$\{X\in B\cap C\}$$. Vì vậy

$$
\mathbb P(X\in B\mid X\in C)
=\frac{\nu(A\cap B\cap C)/\nu(A)}{\nu(A\cap C)/\nu(A)}
=\frac{\nu((A\cap C)\cap B)}{\nu(A\cap C)}.
$$

Kể từ năm $$0<\nu(A\cap C)\le\nu(A)<\infty$$, đây chính xác là phân phối đều trên $$A\cap C$$.

Đối với tuyên bố sản phẩm, hãy để $$\rho$$ là phân phối đều trên $$A_1\times A_2$$. Điểm giao với một hình chữ nhật đo được $$B_1\times B_2$$ là $$(A_1\cap B_1)\times(A_2\cap B_2)$$. Công thức hình chữ nhật cho độ đo tham chiếu sản phẩm cho

$$
\rho(B_1\times B_2)
=\frac{\nu_1(A_1\cap B_1)\nu_2(A_2\cap B_2)}{\nu_1(A_1)\nu_2(A_2)}
=\mathbb P_{A_1}(B_1)\mathbb P_{A_2}(B_2).
$$

Khi lấy một tập hợp phối ngạch là toàn bộ không gian phối ngạch, ta sẽ có được biên trong các phối ngạch khác. Với cả hai biên được xác định, sự phân tích nhân tố được hiển thị mang lại độc lập. Ngược lại, các phối hợp độc lập với hai biên đồng đều này có cùng xác suất chung như $$\rho$$ trên mỗi hình chữ nhật đo được. Các hình chữ nhật tạo thành một hệ thống tạo ra $$\pi$$, vì vậy sự độc đáo của các biện pháp hữu hạn mang lại sự bình đẳng trên toàn bộ sản phẩm $$\sigma$$ đại số.

</details>

## Phân phối đều liên tục {#continuous-uniform-distribution}

### Mật độ, hàm phân phối tích lũy và phân vị {#density-cumulative-distribution-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đều liên tục)</p>

Đối với $$a<b$$ thực, ghi $$X\sim\operatorname{Unif}(a,b)$$ nếu $$X$$ là có phân phối đều trên $$[a,b]$$ so với độ đo Lebesgue. PDF và CDF là

$$
f_X(x)=\frac{\mathbf 1_{[a,b]}(x)}{b-a},
\qquad
F_X(x)=
\begin{cases}
0,&x<a,\\
\dfrac{x-a}{b-a},&a\le x<b,\\
1,&x\ge b.
\end{cases}
$$

Phân phối đều liên tục tiêu chuẩn là $$a=0$$ và $$b=1$$.

</div>

Đối với CDF, giao lộ $$[a,b]\cap(-\infty,x]$$ trống khi $$x<a$$, có chiều dài $$x-a$$ khi $$a\le x<b$$, và có chiều dài $$b-a$$ khi $$x\ge b$$. Chia các chiều dài này bằng $$b-a$$ tạo ra ba trường hợp. Đặc biệt, đối với $$a\le c<d\le b$$,

$$
\mathbb P(c<X\le d)=\frac{d-c}{b-a},
\qquad
F_X^{-1}(p)=a+p(b-a)\quad(0<p<1).
$$

Tín hiệu khoảng cách là $$F_X(d)-F_X(c)$$. Đối với $$0<p<1$$, CDF tăng chặt chẽ ở $$[a,b]$$, và $$a+p(b-a)$$ là điểm đầu tiên khi nó đạt $$p$$, vì vậy nó bằng với quànti số tổng hợp. Một điểm cuối có xác suất bằng không, vì vậy các phiên bản mở và đóng của khoảng cách cho ra cùng một luật. Ví dụ, nếu một cánh cửa xe buýt mở vào một thời điểm phân phối đồng đều giữa $$0$$ và $$12$$ phút từ bây giờ, khả năng nó mở giữa phút $$3$$ và phút $$6$$ là $$(6-3)/12=1/4$$. Vì nó mở ra giữa phút $$2$$ và $$8$$, khả năng điều kiện cho phút $$3$$ đến $$6$$ là $$3/6=1/2$$.

### Biến đổi affine, mômen và hàm sinh mômen {#affine-transformations-moments-and-the-mgf}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đổi thang đo và mômen của biến có phân phối đều liên tục)</p>

Để $$U\sim\operatorname{Unif}(0,1)$$ Vậy $$X=a+(b-a)U$$ có luật $$\operatorname{Unif}(a,b)$$. Đối với $$r>-1$$, $$\mathbb E[U^r]=1/(r+1)$$. Nếu $$m=(a+b)/2$$, thì

$$
\mathbb E[X]=m,\qquad
\mathbb E[X^2]=\frac{a^2+ab+b^2}{3},\qquad
\operatorname{Var}(X)=\frac{(b-a)^2}{12}.
$$

Đối với bất kỳ số nguyên nào $$k\ge0$$,

$$
\mathbb E[(X-m)^{2k+1}]=0,\qquad
\mathbb E[(X-m)^{2k}]
=\frac{(b-a)^{2k}}{2^{2k}(2k+1)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$L=b-a>0$$. Đối với $$a\le x<b$$, bất đẳng thức $$a+LU\le x$$ tương đương với $$U\le(x-a)/L$$, nơi ngưỡng nằm ở $$[0,1)$$. Tín suất của nó là $$(x-a)/L$$ theo CDF thống nhất tiêu chuẩn. Vì $$X\in[a,b]$$ hầu chắc chắn, CDF là 0 dưới $$a$$ và một ở hoặc trên $$b$$. Do đó, luật $$X$$ là $$\operatorname{Unif}(a,b)$$.

Mật độ đặc của $$U$$ bằng một trên $$(0,1)$$, và các điểm cuối của nó có xác suất bằng không. Đối với bất kỳ $$r>-1$$ thực nào, tính thời gian bằng cách tích hợp ra khỏi 0 và sau đó để giới hạn dưới có xu hướng đến 0:

$$
\mathbb E[U^r]
=\lim_{\varepsilon\downarrow0}\int_\varepsilon^1 u^r\,du
=\lim_{\varepsilon\downarrow0}\frac{1-\varepsilon^{r+1}}{r+1}
=\frac{1}{r+1}.
$$

Giới hạn tiếp theo là sự hội tụ đơn tông đối với integer không âm. Đặc biệt là $$\mathbb E[U]=1/2$$ và $$\mathbb E[U^2]=1/3$$. Do đó $$\mathbb E[X]=a+L/2=m$$ và $$X-m=L(U-1/2)$$. Phân bằng và nhận kỳ vọng cho

$$
\operatorname{Var}(X)
=L^2\left(\mathbb E[U^2]-\mathbb E[U]+\tfrac14\right)
=\frac{L^2}{12}.
$$

Khoảnh khắc nguyên liệu thứ hai là $$m^2+L^2/12$$. Về điểm cuối, đây là $$\bigl(3(a+b)^2+(b-a)^2\bigr)/12=(a^2+ab+b^2)/3$$.

Thay đổi biến từ $$x$$ đến $$u=x-m$$ trong phần tích hợp cho các khoảnh khắc trung tâm sẽ đưa ra $$L^{-1}\int_{-L/2}^{L/2}u^j\,du$$ theo thứ tự $$j$$. Đối với $$j=2k+1$$, sự thay đổi của dấu hiệu $$u\mapsto-u$$ thay đổi phần tích hợp thành âm, vì vậy nó là không. Đối với $$j=2k$$, hai nửa đóng góp bằng nhau, cho

$$
\mathbb E[(X-m)^{2k}]
=\frac2L\int_0^{L/2}u^{2k}\,du
=\frac2L\frac{(L/2)^{2k+1}}{2k+1}
=\frac{L^{2k}}{2^{2k}(2k+1)}.
$$

</details>

Đối với $$s\ne0$$, hãy cho $$I$$ là khoảng thời gian với các điểm cuối $$sa+t$$ và $$sb+t$$ theo thứ tự tăng lên. Đối với bất kỳ bộ Borel $$B$$ nào, thay thế cho $$y=sx+t$$ trong tích tích hợp xác suất sẽ

$$
\mathbb P(sX+t\in B)
=\frac{1}{b-a}\int_a^b \mathbf 1_B(sx+t)\,dx
=\frac{\lambda(B\cap I)}{\lvert s\rvert(b-a)}.
$$

Giá trị tuyệt đối tính toán sự đảo ngược của các điểm cuối khi $$s<0$$ và $$\lvert s\rvert(b-a)$$ là độ dài $$I$$. Đối với $$s=0$$, toàn bộ khối lượng là $$t$$. CDF cho trung bình là $$m$$, và khoảnh khắc trung tâm thứ ba cho điểm ngập 0. Chia khoảnh khắc trung tâm thứ tư $$L^4/80$$ bằng sự biến đổi vuông $$(L^2/12)^2$$ tạo ra kurtosis $$9/5$$.

Đối với [chức năng tạo thời gian]({{ '/vi/writing/probability/expectation/#moment-generating-function' | relative_url }}), tích hợp trực tiếp cho

$$
M_X(t)=
\begin{cases}
\dfrac{e^{bt}-e^{at}}{(b-a)t},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

Thật vậy, $$M_X(t)=(b-a)^{-1}\int_a^b e^{tx}\,dx$$. Đối với $$t\ne0$$, chất chống dẫn xuất là $$e^{tx}/t$$, do đó đánh giá ở cả hai điểm cuối đưa ra trường hợp đầu tiên. Ở mức $$t=0$$, kỳ vọng là $$\mathbb E[1]=1$$. Đối với bất kỳ thực số cố định $$t$$, đường dây $$e^{tX}\le e^{\lvert t\rvert\max\{\lvert a\rvert,\lvert b\rvert\}}$$ cho kết thúc.

<!-- ### Từ một biến đồng nhất đến các luật khác

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy mẫu bằng biến đổi ngược)</p>

Cho $$F$$ là một CDF và xác định $$Q(u)=\inf\{x:F(x)\ge u\}$$ cho $$0<u<1$$. Nếu $$U\sim\operatorname{Unif}(0,1)$$, thì $$Q(U)$$ có CDF $$F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$0<u<1$$, để cho $$C_u=\{x:F(x)\ge u\}$$. Các giới hạn của một CDF ở $$-\infty$$ và $$+\infty$$ có nghĩa là $$C_u$$ khác rỗng và được giới hạn bên dưới, do đó $$q=\inf C_u$$ là hữu hạn. Đối với mỗi số nguyên dương $$j$$, định nghĩa của infimum đưa ra điểm $$C_u$$ dưới $$q+1/j$$. Monotonicity sau đó tạo ra $$F(q+1/j)\ge u$$. Sự liên tục phải là $$F(q)\ge u$$, do đó là $$q\in C_u$$.

Nếu $$F(x)\ge u$$, định nghĩa của infimum là $$Q(u)\le x$$. Ngược lại, nếu $$Q(u)\le x$$, thì sự đơn vị và $$F(Q(u))\ge u$$ sẽ là $$F(x)\ge u$$. Do đó

$$
\{u\in(0,1):Q(u)\le x\}=\{u\in(0,1):u\le F(x)\}.
$$

Bên phải là Borel cho mỗi $$x$$, vì vậy $$Q$$ có thể đo được. Định nghĩa $$Q(U)$$ tùy tiện tại hai điểm cuối không của $$U$$ nếu cần thiết. Sử dụng danh tính sự kiện cho $$\mathbb P(Q(U)\le x)=\mathbb P(U\le F(x))=F(x)$$, vì CDF thống nhất tiêu chuẩn là danh tính trên $$[0,1]$$.

</details>

Đối với phân phối mũ có tốc độ $$\lambda>0$$, CDF trên $$[0,\infty)$$ là $$1-e^{-\lambda x}$$. Giải quyết $$1-e^{-\lambda x}=u$$ cho ra $$Q(u)=-\log(1-u)/\lambda$$. Vì $$1-U$$ cũng đồng nhất, $$-\log U/\lambda$$ có cùng một luật biểu diễn. Đối với một mẫu bình thường tiêu chuẩn, sử dụng $$Q(U)=\Phi^{-1}(U)$$ hoặc cấu trúc Box – Muller ở [Phân phối chuẩn]({{ '/vi/writing/statistics/normal-distribution/#simulation-by-the-boxmuller-transform' | relative_url }}).

Sự chuyển đổi cũng hoạt động theo hướng khác khi $$F$$ là liên tục. Đối với $$0<u<1$$, ta đã có $$F(Q(u))\ge u$$. Mỗi $$x<Q(u)$$ đáp ứng $$F(x)<u$$, do đó để cho $$x$$ tăng lên $$Q(u)$$ sẽ mang lại $$F(Q(u))\le u$$ theo tính liên tục. Do đó $$F(Q(u))=u$$ ngay cả khi $$F$$ có khoảng cách phẳng. Nếu $$X$$ có CDF $$F$$, định lý cho ra $$X\stackrel d=Q(U)$$. Sử dụng cùng bản đồ Borel $$F$$ cho các biến với cùng một luật sẽ mang lại $$F(X)\stackrel d=F(Q(U))=U$$. Đây là **biến đổi tích tích hợp xác suất**.

Luật chuẩn thống nhất là $$\operatorname{Beta}(1,1)$$ bởi vì mật độ beta với các tham số đó là không đổi trên $$(0,1)$$. Đối với đồng phục tiêu chuẩn độc lập $$U,V$$, tổng số của chúng có phân phối Irwin – Hall hai tổng. Sự xoay chuyển cho

$$
f_{U+V}(s)=\int_0^1 \mathbf 1_{\{0<s-u<1\}}\,du
=\begin{cases}
s,&0<s\le1,\\
2-s,&1<s<2,\\
0,&\text{otherwise}.
\end{cases}
$$

Đối với $$0<s\le1$$, giao lộ $$(0,1)\cap(s-1,s)$$ là $$(0,s)$$ và có chiều dài $$s$$. Đối với $$1<s<2$$, nó là $$(s-1,1)$$ và có chiều dài $$2-s$$. Bên ngoài $$0<s<2$$ giao lộ có chiều dài bằng không. -->

## Phân phối đều rời rạc {#discrete-uniform-distribution}

### Một tập hữu hạn các kết quả {#a-finite-set-of-outcomes}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đều rời rạc)</p>

Nếu $$D$$ là một tập hợp hữu hạn với $$n=\#D\ge1$$, biến $$X$$ là **đồng phục trên $$D$$** nếu

$$
p_X(x)=\frac{\mathbf 1_D(x)}{n},
\qquad
\mathbb P(X\in B)=\frac{\#(B\cap D)}{n}.
$$

</div>

Đây là phân phối đều với độ đo đếm. Đối với một tập con khác rỗng $$C\subseteq D$$, điều kiện trên $$X\in C$$ đưa ra phân phối đều về $$C$$. Một luật thống nhất trên một tập hợp đếm vô hạn không thể cho mọi điểm cùng khối lượng: một khối lượng chung tích cực sẽ cộng đến vô hạn, và một khối lượng chung không sẽ cộng đến không.

Nếu $$D=\{x_1,\ldots,x_n\}\subset\mathbb R$$ với $$x_1<\cdots<x_n$$, thì

$$
F_X(t)=\frac{1}{n}\sum_{j=1}^n\mathbf 1_{\{x_j\le t\}},
\qquad
Q_X(p)=x_{\lceil np\rceil}\quad(0<p\le1).
$$

CDF tăng $$1/n$$ tại mỗi giá trị hỗ trợ vì các biến cố $$\{X=x_j\}$$ rời nhau và mỗi sự kiện có xác suất $$1/n$$. Đối với $$0<p\le1$$, đặt $$j=\lceil np\rceil$$. Rồi $$(j-1)/n<p\le j/n$$. Ở $$x_j$$, CDF là $$j/n$$, trong khi ở mỗi điểm nhỏ hơn nó là tối đa $$(j-1)/n$$. Điều này xác minh công thức lượng tử. Đối với mỗi hàm $$g:D\to\mathbb R$$, mở rộng kỳ vọng trên những sự kiện tương tự sẽ đưa ra $$\mathbb E[g(X)]=n^{-1}\sum_{j=1}^n g(x_j)$$. Lấy $$g(x)=x$$ cho phép trung bình toán học thông thường, và lấy $$g(x)=(x-\mathbb E[X])^2$$ cho phép sự khác biệt của một số rút ra từ tập hợp.

**Ví dụ.** Đối với một số 6 bên công bằng, $$\mathbb P(X\ge4)=3/6=1/2$$. Với việc cuộn là bằng nhau, khả năng là $$2,4,6$$ với xác suất tương đương, vì vậy $$\mathbb P(X\ge4\mid X\text{ is even})=2/3$$.

### Một lưới cách đều {#an-evenly-spaced-grid}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen của phân phối đều trên lưới rời rạc)</p>

Cho $$n\ge1$$ là một số nguyên, để $$Z$$ là có phân phối đều trên $$\{0,1,\ldots,n-1\}$$, và để $$X=a+hZ$$ với $$h>0$$. Vậy $$X$$ là có phân phối đều trên lưới $$\{a,a+h,\ldots,b\}$$ với $$b=a+h(n-1)$$. Tỷ lệ trung bình và sự khác biệt của nó là

$$
\mathbb E[X]=\frac{a+b}{2},
\qquad
\operatorname{Var}(X)=\frac{h^2(n^2-1)}{12}.
$$

Đặc biệt, đối với số nguyên liên tiếp $$a,\ldots,b$$, có $$n=b-a+1$$ giá trị có thể và sự khác biệt là $$((b-a+1)^2-1)/12$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Kể từ $$h>0$$, bản đồ $$j\mapsto a+hj$$ là một-một trên $$\{0,\ldots,n-1\}$$. Do đó, sự kiện $$\{X=a+hj\}$$ chính xác là $$\{Z=j\}$$, với khả năng $$1/n$$. Lưới lưới này chiếm tất cả các khối lượng này.

Để tính toán thời điểm của $$Z$$, cộng các danh tính $$(j+1)^2-j^2=2j+1$$ và $$(j+1)^3-j^3=3j^2+3j+1$$ trên $$j=0,\ldots,n-1$$. Kính viễn vọng bên trái:

$$
n^2=2\sum_{j=0}^{n-1}j+n,
\qquad
n^3=3\sum_{j=0}^{n-1}j^2+3\sum_{j=0}^{n-1}j+n.
$$

Sự bình đẳng đầu tiên là $$\sum_j j=n(n-1)/2$$. Thay thế này vào thứ hai sẽ là $$\sum_j j^2=n(n-1)(2n-1)/6$$, với cả hai số tiền trên cùng một phạm vi. Bội nhân bằng khối lượng điểm chung $$1/n$$ cho ra những khoảnh khắc đầu tiên và thứ hai. Đặc biệt,

$$
\begin{aligned}
\mathbb E[Z]
&=\frac1n\sum_{j=0}^{n-1}j=\frac{n-1}{2},\\
\mathbb E[Z^2]
&=\frac1n\sum_{j=0}^{n-1}j^2=\frac{(n-1)(2n-1)}{6},\\
\operatorname{Var}(Z)
&=\frac{(n-1)(2n-1)}{6}-\frac{(n-1)^2}{4}
=\frac{n^2-1}{12}.
\end{aligned}
$$

Kể từ $$X-\mathbb E[X]=h(Z-\mathbb E[Z])$$, các tỷ lệ biến động tăng lên $$h^2$$. Tỷ lệ trung bình là $$a+h(n-1)/2=(a+b)/2$$. Khi $$n=1$$, công thức cho sự biến đổi bằng không, vì lưới chỉ chứa $$a$$.

</details>

Trong khoảng thời gian $$a\le x<b$$, số điểm lưới ở hoặc dưới $$x$$ là $$\lfloor(x-a)/h\rfloor+1$$, vì vậy CDF ở đó là $$\bigl(\lfloor(x-a)/h\rfloor+1\bigr)/n$$. Nó bằng với 0 dưới $$a$$ và 1 ở hoặc trên $$b$$. Phân vị là $$a+h(\lceil np\rceil-1)$$ cho $$0<p\le1$$.

Đối với số lượng tiêu chuẩn $$Z$$, PGF là một tổng số hình học hữu hạn:

$$
G_Z(z)=\frac1n\sum_{j=0}^{n-1}z^j
=\begin{cases}
\dfrac{1-z^n}{n(1-z)},&z\ne1,\\[6pt]
1,&z=1.
\end{cases}
$$

Đối với $$z\ne1$$, nhân số hữu hạn bằng $$1-z$$ hủy bỏ tất cả các thuật ngữ ngoại trừ $$1-z^n$$. Tại $$z=1$$ tổng số có $$n$$ điều khoản bằng một. Từ $$e^{tX}=e^{at}(e^{ht})^Z$$, tính toán kỳ vọng cho ra $$M_X(t)=e^{at}G_Z(e^{ht})$$. Điều này tạo ra MGF

$$
M_X(t)=
\begin{cases}
e^{at}\dfrac{e^{nht}-1}{n(e^{ht}-1)},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

Một biến có phân phối đều $$U$$ trên $$(0,1)$$ cũng mô phỏng lưới tiêu chuẩn thông qua $$Z_n=\lfloor nU\rfloor$$. Đối với $$0\le j<n$$, sự kiện $$\{Z_n=j\}$$ là $$\{j/n\le U<(j+1)/n\}$$ và có khả năng $$1/n$$. Trong sự kiện xác suất duy nhất-một $$\{0<U<1\}$$, bất đẳng thức tầng cho $$0\le U-Z_n/n<1/n$$ cho mỗi $$n$$. Vì vậy $$Z_n/n\to U$$ hầu chắc chắn, và hầu chắc chắn sự hội tụ liên quan đến sự hội tụ trong phân phối cho luật liên tục đồng nhất.

## Phân phối đều trên các miền {#uniform-distributions-on-regions}

Một điểm có phân phối đều trên hình chữ nhật có các tọa độ đồng nhất độc lập bởi định lý sản phẩm. Đối với vùng Borel $$R$$ của vùng tích cực hữu hạn $$\lambda_2(R)$$, định lý Tonelli cho mật độ biên của phối hợp đầu tiên là $$\lambda(R_x)/\lambda_2(R)$$, nơi $$R_x=\{y:(x,y)\in R\}$$. Thật vậy, tích hợp mật độ khớp $$\mathbf 1_R(x,y)/\lambda_2(R)$$ trên $$y$$ cho ra chiều dài cắt ngang chia bằng tổng diện tích. Thêm vào đó, tích hợp trên $$x$$ cho ra phần biên thứ hai.

Ví dụ, để $$(X,Y)$$ là có phân phối đều trên tam giác $$T=\{(x,y):0<y<x<1\}$$. Diện tích của miền này là $$\int_0^1 x\,dx=1/2$$, vì vậy tập hợp PDF của nó là $$2\mathbf 1_T(x,y)$$. Kết hợp trên mảnh $$0<y<x$$ hoặc trên $$y<x<1$$ cho

$$
f_X(x)=2x\mathbf 1_{(0,1)}(x),
\qquad
f_Y(y)=2(1-y)\mathbf 1_{(0,1)}(y).
$$

Ở một cố định $$x\in(0,1)$$, mật độ điều kiện của $$Y$$ là $$1/x$$ trên $$(0,x)$$, vì vậy $$Y\mid X=x\sim\operatorname{Unif}(0,x)$$. Mật độ của khớp là không đổi trên tam giác, trong khi mật độ biên khác nhau vì chiều dài của miếng cắt khác nhau.

### Lấy mẫu loại bỏ {#rejection-sampling}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mô phỏng phân phối đều bằng lấy mẫu loại bỏ)</p>

Giả sử $$C\subseteq A$$ với $$0<\nu(C)\le\nu(A)<\infty$$. Lấy mẫu IID từ phân phối đều trên $$A$$ và để $$T$$ là chỉ số đầu tiên với $$X_T\in C$$. Vậy $$X_T$$ là có phân phối đều trên $$C$$. Tỷ lệ chấp nhận cho mỗi rút thăm là $$p=\nu(C)/\nu(A)$$ và $$\mathbb E[T]=1/p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi thử nghiệm chấp nhận với xác suất $$p=\nu(C)/\nu(A)>0$$. Sự kiện $$\{T>k\}$$ là mỗi lần rút thăm $$k$$ đầu tiên nằm bên ngoài $$C$$. Sự độc lập mang lại $$\mathbb P(T>k)=(1-p)^k$$ cho $$k\ge1$$, và liên tục từ trên mang lại $$\mathbb P(T=\infty)=0$$. Giá trị được chấp nhận có thể được gán bất kỳ giá trị cố định nào trên sự kiện không hiệu quả này.

Đối với bất kỳ $$B$$ đo lường nào, sự kiện $$\{T=k,\ X_T\in B\}$$ xảy ra khi lần rút $$k-1$$ đầu tiên nằm bên ngoài $$C$$ và lần rút $$k$$ nằm trong $$B\cap C$$. Vì vậy

$$
\mathbb P(T=k,\ X_T\in B)
=(1-p)^{k-1}\frac{\nu(B\cap C)}{\nu(A)}.
$$

Đối với $$k=1$$ không có số rút trước đó và nhân tố cho họ là một. Kết hợp qua các thời gian chấp nhận có thể rời nhau cho

$$
\mathbb P(X_T\in B)
=\frac{\nu(B\cap C)}{\nu(A)}\sum_{k=1}^\infty(1-p)^{k-1}
=\frac{\nu(B\cap C)}{\nu(C)}.
$$

Đây là phân phối đều trên $$C$$. Cuối cùng, cho một thời gian chờ có giá trị nguyên số, $$T=\sum_{k=0}^\infty\mathbf 1_{\{T>k\}}$$ bởi vì chính xác là $$T$$ chỉ số đóng góp khi $$T$$ là hữu hạn. Sự hội tụ monotone cho phép kỳ vọng vượt qua số tiền không âm này, tạo ra $$\mathbb E[T]=\sum_{k=0}^\infty(1-p)^k=1/p$$.

</details>

Đối với tam giác trên, vẽ hai đồng phục tiêu chuẩn độc lập và giữ cặp khi $$0<Y<X<1$$. Diện tích của miền này là một nửa diện tích của khối lượng vuông, vì vậy số lượng cặp được dự kiến được vẽ cho mỗi điểm được chấp nhận là hai.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
