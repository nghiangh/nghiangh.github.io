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

Phân phối đều được xác định bằng cách lấy phần độ đo của biến cố nằm trong miền đang xét rồi chia cho độ đo của toàn miền. Trên một khoảng, tỷ số này được tính theo độ dài. Trên một tập hữu hạn, ta đếm số phần tử. Trên một miền phẳng, ta dùng diện tích.

## Xây dựng phân phối đều từ độ đo tham chiếu {#uniform-laws-from-a-reference-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đều trên một tập đo được)</p>

Cho không gian đo $$(S,\mathcal S,\nu)$$ và tập $$A\in\mathcal S$$ thỏa $$0<\nu(A)<\infty$$. **Phân phối đều trên $$A$$ theo độ đo tham chiếu $$\nu$$** là độ đo xác suất

$$
\mathbb P_A(B)=\frac{\nu(A\cap B)}{\nu(A)},\qquad B\in\mathcal S.
$$

Hàm mật độ của $$\mathbb P_A$$ đối với $$\nu$$ là

$$
f_A(x)=\frac{\mathbf 1_A(x)}{\nu(A)},\qquad x\in S.
$$

</div>

Với các tập đo được đôi một rời nhau $$B_1,B_2,\ldots$$, các giao $$A\cap B_j$$ cũng đôi một rời nhau. Tính cộng đếm được của $$\nu$$ cho

$$
\mathbb P_A\left(\bigcup_j B_j\right)
=\frac{\sum_j\nu(A\cap B_j)}{\nu(A)}
=\sum_j\mathbb P_A(B_j).
$$

Ngoài ra, $$\mathbb P_A(B)\ge0$$ với mọi tập đo được $$B$$ và $$\mathbb P_A(S)=1$$. Tích phân của $$f_A$$ trên $$B$$ bằng $$\nu(A\cap B)/\nu(A)=\mathbb P_A(B)$$, nên $$f_A$$ là mật độ cần tìm.

Với độ đo Lebesgue, mật độ không đổi trên miền $$A$$. Với độ đo đếm, mỗi điểm trong $$A$$ có cùng xác suất. Xem bài [Phân phối]({{ '/vi/writing/probability/distribution/' | relative_url }}) để phân biệt hàm mật độ và hàm khối xác suất.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối có điều kiện và phân phối tích của các biến đều)</p>

1. Giả sử $$X$$ có phân phối đều trên $$A$$ theo $$\nu$$. Nếu $$C$$ đo được và $$\nu(A\cap C)>0$$ thì phân phối của $$X$$ với điều kiện $$X\in C$$ là phân phối đều trên $$A\cap C$$ theo $$\nu$$.
2. Cho các độ đo tham chiếu $$\nu_1,\nu_2$$ là $$\sigma$$-hữu hạn và $$0<\nu_i(A_i)<\infty$$ với $$i=1,2$$. Cặp $$(X_1,X_2)$$ có phân phối đều trên $$A_1\times A_2$$ theo độ đo tích $$\nu_1\otimes\nu_2$$ khi và chỉ khi $$X_1,X_2$$ độc lập và mỗi $$X_i$$ có phân phối đều trên $$A_i$$ theo $$\nu_i$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Phân phối có điều kiện.** Biến cố $$\{X\in C\}$$ có xác suất $$\nu(A\cap C)/\nu(A)>0$$. Với mọi tập đo được $$B$$, giao của $$\{X\in B\}$$ và $$\{X\in C\}$$ là $$\{X\in B\cap C\}$$. Theo công thức xác suất có điều kiện,

$$
\mathbb P(X\in B\mid X\in C)
=\frac{\nu(A\cap B\cap C)/\nu(A)}{\nu(A\cap C)/\nu(A)}
=\frac{\nu((A\cap C)\cap B)}{\nu(A\cap C)}.
$$

Vì $$0<\nu(A\cap C)\le\nu(A)<\infty$$, vế phải là xác suất của $$B$$ theo phân phối đều trên $$A\cap C$$.

**Phân phối tích.** Gọi $$\rho$$ là phân phối đều trên $$A_1\times A_2$$ theo $$\nu_1\otimes\nu_2$$. Giao của $$A_1\times A_2$$ với hình chữ nhật đo được $$B_1\times B_2$$ là $$(A_1\cap B_1)\times(A_2\cap B_2)$$. Công thức tính độ đo tích trên hình chữ nhật cho

$$
\rho(B_1\times B_2)
=\frac{\nu_1(A_1\cap B_1)\nu_2(A_2\cap B_2)}{\nu_1(A_1)\nu_2(A_2)}
=\mathbb P_{A_1}(B_1)\mathbb P_{A_2}(B_2).
$$

Lấy $$B_2$$ là toàn bộ không gian thứ hai, ta thu được phân phối biên $$\mathbb P_{A_1}$$. Tương tự, lấy $$B_1$$ là toàn bộ không gian thứ nhất cho phân phối biên $$\mathbb P_{A_2}$$. Đẳng thức trên cho thấy hai tọa độ độc lập.

Ngược lại, nếu hai tọa độ độc lập và có các phân phối biên này thì phân phối đồng thời trùng với $$\rho$$ trên mọi hình chữ nhật đo được. Các hình chữ nhật tạo thành một $$\pi$$-system sinh ra $$\sigma$$-đại số tích. Theo tính duy nhất của độ đo xác suất trên một $$\pi$$-system sinh, hai phân phối trùng nhau trên toàn bộ $$\sigma$$-đại số tích.

</details>

## Phân phối đều liên tục {#continuous-uniform-distribution}

### Mật độ, hàm phân phối tích lũy và phân vị {#density-cumulative-distribution-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đều liên tục)</p>

Với hai số thực $$a<b$$, ta viết $$X\sim\operatorname{Unif}(a,b)$$ khi $$X$$ có phân phối đều trên $$[a,b]$$ theo độ đo Lebesgue. Hàm mật độ $$f_X$$ và hàm phân phối $$F_X$$ được cho bởi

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

Trường hợp $$a=0$$ và $$b=1$$ được gọi là phân phối đều liên tục chuẩn.

</div>

Để tính $$F_X(x)=\mathbb P(X\le x)$$, xét phần của $$[a,b]$$ nằm trong $$(-\infty,x]$$. Độ dài phần giao bằng $$0$$ nếu $$x<a$$, bằng $$x-a$$ nếu $$a\le x<b$$, và bằng $$b-a$$ nếu $$x\ge b$$. Chia cho $$b-a$$, ta được ba trường hợp của $$F_X$$. Với $$a\le c<d\le b$$, xác suất trên khoảng bằng $$F_X(d)-F_X(c)$$. Giải phương trình $$F_X(x)=p$$ trên $$[a,b]$$ cho ta phân vị mức $$p$$.

$$
\mathbb P(c<X\le d)=\frac{d-c}{b-a},
\qquad
F_X^{-1}(p)=a+p(b-a)\quad(0<p<1).
$$

Với $$0<p<1$$, hàm $$F_X$$ tăng nghiêm ngặt trên $$[a,b]$$, nên $$a+p(b-a)$$ là điểm nhỏ nhất tại đó $$F_X(x)\ge p$$. Mỗi đầu mút có xác suất bằng $$0$$, vì vậy các phiên bản mở và đóng của khoảng cho cùng một phân phối.

**Ví dụ.** Giả sử thời gian chờ xe buýt, tính bằng phút, có phân phối đều trên $$[0,12]$$. Xác suất chờ từ $$3$$ đến $$6$$ phút là $$(6-3)/12=1/4$$. Nếu biết thời gian chờ nằm trong $$[2,8]$$, ta dùng khoảng này làm miền tham chiếu mới. Xác suất có điều kiện lúc đó bằng $$(6-3)/(8-2)=1/2$$.

### Biến đổi affine, moment và hàm sinh moment {#affine-transformations-moments-and-the-mgf}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đổi thang đo và moment của phân phối đều liên tục)</p>

Cho $$U\sim\operatorname{Unif}(0,1)$$ và $$a<b$$. Khi đó $$X=a+(b-a)U$$ có phân phối $$\operatorname{Unif}(a,b)$$. Với mọi số thực $$r>-1$$, ta có $$\mathbb E[U^r]=1/(r+1)$$. Đặt $$m=(a+b)/2$$. Kỳ vọng, moment bậc hai và phương sai của $$X$$ lần lượt là

$$
\mathbb E[X]=m,\qquad
\mathbb E[X^2]=\frac{a^2+ab+b^2}{3},\qquad
\operatorname{Var}(X)=\frac{(b-a)^2}{12}.
$$

Với mỗi số nguyên $$k\ge0$$, các moment quanh kỳ vọng thỏa

$$
\mathbb E[(X-m)^{2k+1}]=0,\qquad
\mathbb E[(X-m)^{2k}]
=\frac{(b-a)^{2k}}{2^{2k}(2k+1)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Đổi thang đo.** Đặt $$L=b-a>0$$. Với $$a\le x<b$$, bất đẳng thức $$a+LU\le x$$ tương đương với $$U\le(x-a)/L$$. Ngưỡng $$(x-a)/L$$ thuộc $$[0,1)$$, nên xác suất này bằng $$(x-a)/L$$ theo hàm phân phối của $$U$$. Vì $$X\in[a,b]$$ a.s., hàm phân phối của $$X$$ bằng $$0$$ dưới $$a$$ và bằng $$1$$ từ $$b$$ trở lên. Do đó $$X\sim\operatorname{Unif}(a,b)$$.

**Moment của biến đều chuẩn.** Mật độ của $$U$$ bằng $$1$$ trên $$(0,1)$$. Để tính moment bậc thực $$r>-1$$, trước hết tích phân trên $$[\varepsilon,1]$$, sau đó cho $$\varepsilon\downarrow0$$.

$$
\mathbb E[U^r]
=\lim_{\varepsilon\downarrow0}\int_\varepsilon^1 u^r\,du
=\lim_{\varepsilon\downarrow0}\frac{1-\varepsilon^{r+1}}{r+1}
=\frac{1}{r+1}.
$$

Phép lấy giới hạn trong tích phân được bảo đảm bởi định lý hội tụ đơn điệu, vì hàm $$u^r\mathbf 1_{[\varepsilon,1]}(u)$$ không âm và tăng dần trên $$(0,1)$$ khi $$\varepsilon$$ giảm. Lấy $$r=1$$ và $$r=2$$, ta được $$\mathbb E[U]=1/2$$ và $$\mathbb E[U^2]=1/3$$.

**Moment của $$X$$.** Từ $$X=a+LU$$ suy ra $$\mathbb E[X]=a+L/2=m$$ và $$X-m=L(U-1/2)$$. Bình phương đẳng thức sau rồi lấy kỳ vọng, ta có

$$
\operatorname{Var}(X)
=L^2\left(\mathbb E[U^2]-\mathbb E[U]+\tfrac14\right)
=\frac{L^2}{12}.
$$

Từ $$\operatorname{Var}(X)=\mathbb E[X^2]-m^2$$, suy ra $$\mathbb E[X^2]=m^2+L^2/12$$. Thay $$m=(a+b)/2$$ và $$L=b-a$$, biểu thức rút gọn thành $$(a^2+ab+b^2)/3$$.

Trong tích phân tính moment quanh $$m$$, đặt $$u=x-m$$. Moment bậc $$j$$ bằng $$L^{-1}\int_{-L/2}^{L/2}u^j\,du$$. Khi $$j=2k+1$$, hàm dưới dấu tích phân là hàm lẻ nên tích phân bằng $$0$$. Khi $$j=2k$$, hàm dưới dấu tích phân là hàm chẵn nên hai nửa của khoảng đóng góp bằng nhau.

$$
\mathbb E[(X-m)^{2k}]
=\frac2L\int_0^{L/2}u^{2k}\,du
=\frac2L\frac{(L/2)^{2k+1}}{2k+1}
=\frac{L^{2k}}{2^{2k}(2k+1)}.
$$

</details>

Với $$s\ne0$$, gọi $$I$$ là khoảng có hai đầu mút $$sa+t$$ và $$sb+t$$. Với mọi tập Borel $$B$$, đổi biến $$y=sx+t$$ trong tích phân xác suất, ta được

$$
\mathbb P(sX+t\in B)
=\frac{1}{b-a}\int_a^b \mathbf 1_B(sx+t)\,dx
=\frac{\lambda(B\cap I)}{\lvert s\rvert(b-a)}.
$$

Độ dài của $$I$$ là $$\lvert s\rvert(b-a)$$. Dấu giá trị tuyệt đối xử lý trường hợp hai đầu mút đổi thứ tự khi $$s<0$$. Do đó $$sX+t$$ có phân phối đều trên $$I$$. Với $$s=0$$, biến $$sX+t$$ nhận giá trị $$t$$ với xác suất $$1$$.

Từ $$F_X(m)=1/2$$, ta thấy $$m$$ cũng là trung vị. Moment trung tâm bậc ba bằng $$0$$, nên hệ số bất đối xứng bằng $$0$$. Hệ số độ nhọn (kurtosis) bằng moment trung tâm bậc tư $$L^4/80$$ chia cho bình phương phương sai $$(L^2/12)^2$$, tức $$9/5$$.

[Hàm sinh moment]({{ '/vi/writing/probability/expectation/#moment-generating-function' | relative_url }}) của $$X$$ được tính bằng cách tích phân $$e^{tx}$$ theo mật độ đều.

$$
M_X(t)=
\begin{cases}
\dfrac{e^{bt}-e^{at}}{(b-a)t},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

Cụ thể, $$M_X(t)=(b-a)^{-1}\int_a^b e^{tx}\,dx$$. Với $$t\ne0$$, thế hai đầu mút vào nguyên hàm $$e^{tx}/t$$ để được dòng thứ nhất. Với $$t=0$$, ta có $$M_X(0)=\mathbb E[1]=1$$. Hàm sinh moment hữu hạn với mọi $$t\in\mathbb R$$ vì $$X$$ bị chặn.

<!-- ### Mô phỏng các phân phối từ biến đều chuẩn

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy mẫu bằng biến đổi ngược)</p>

Cho $$F$$ là một hàm phân phối và đặt $$Q(u)=\inf\{x:F(x)\ge u\}$$ với $$0<u<1$$. Nếu $$U\sim\operatorname{Unif}(0,1)$$ thì biến $$Q(U)$$ có hàm phân phối $$F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$0<u<1$$ và đặt $$C_u=\{x:F(x)\ge u\}$$. Các giới hạn của $$F$$ tại $$-\infty$$ và $$+\infty$$ bảo đảm $$C_u$$ khác rỗng và bị chặn dưới. Đặt $$q=\inf C_u$$. Với mỗi số nguyên $$j\ge1$$, có một điểm của $$C_u$$ nhỏ hơn $$q+1/j$$, nên $$F(q+1/j)\ge u$$ theo tính đơn điệu. Tính liên tục phải cho $$F(q)\ge u$$, tức $$q\in C_u$$.

Nếu $$F(x)\ge u$$ thì $$x\in C_u$$, nên $$Q(u)\le x$$. Ngược lại, nếu $$Q(u)\le x$$ thì tính đơn điệu cho $$F(x)\ge F(Q(u))\ge u$$. Do đó,

$$
\{u\in(0,1):Q(u)\le x\}=\{u\in(0,1):u\le F(x)\}.
$$

Vế phải là tập Borel với mỗi $$x$$, nên $$Q$$ đo được. Có thể mở rộng $$Q$$ tùy ý tại hai đầu mút $$0$$ và $$1$$ vì chúng có xác suất $$0$$. Từ đẳng thức biến cố trên và hàm phân phối của $$U$$, ta có $$\mathbb P(Q(U)\le x)=\mathbb P(U\le F(x))=F(x)$$.

</details>

Với phân phối mũ có tham số tốc độ $$\lambda>0$$, hàm phân phối trên $$[0,\infty)$$ là $$1-e^{-\lambda x}$$. Giải phương trình $$1-e^{-\lambda x}=u$$ cho $$Q(u)=-\log(1-u)/\lambda$$. Vì $$1-U$$ cũng có phân phối đều chuẩn, $$-\log U/\lambda$$ có cùng phân phối mũ. Để mô phỏng một biến chuẩn tắc, có thể dùng $$\Phi^{-1}(U)$$ hoặc [phép biến đổi Box–Muller]({{ '/vi/writing/statistics/normal-distribution/#simulation-by-the-boxmuller-transform' | relative_url }}).

Nếu $$F$$ liên tục, ta cũng có thể biến đổi theo chiều ngược lại. Ta đã có $$F(Q(u))\ge u$$. Vì mọi $$x<Q(u)$$ đều thỏa $$F(x)<u$$, cho $$x\uparrow Q(u)$$ và dùng tính liên tục cho $$F(Q(u))\le u$$. Vậy $$F(Q(u))=u$$, kể cả khi $$F$$ có khoảng không đổi. Nếu $$X$$ có hàm phân phối $$F$$ thì $$X\stackrel{d}{=}Q(U)$$, nên $$F(X)\stackrel{d}{=}F(Q(U))=U$$. Kết quả này được gọi là **phép biến đổi tích phân xác suất**.

Phân phối đều liên tục chuẩn là $$\operatorname{Beta}(1,1)$$ vì mật độ beta với hai tham số này bằng $$1$$ trên $$(0,1)$$. Nếu $$U,V$$ là hai biến đều chuẩn độc lập, tổng của chúng có phân phối Irwin–Hall với hai số hạng. Tính tích chập hai mật độ, ta được

$$
f_{U+V}(s)=\int_0^1 \mathbf 1_{\{0<s-u<1\}}\,du
=\begin{cases}
s,&0<s\le1,\\
2-s,&1<s<2,\\
0,&\text{các trường hợp còn lại}.
\end{cases}
$$

Với $$0<s\le1$$, giao $$(0,1)\cap(s-1,s)$$ là $$(0,s)$$, có độ dài $$s$$. Với $$1<s<2$$, giao là $$(s-1,1)$$, có độ dài $$2-s$$. Ngoài khoảng $$0<s<2$$, giao có độ dài bằng $$0$$. -->

## Phân phối đều rời rạc {#discrete-uniform-distribution}

### Phân phối đều trên một tập hữu hạn {#a-finite-set-of-outcomes}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đều rời rạc)</p>

Cho tập hữu hạn $$D$$ có $$n=\lvert D\rvert\ge1$$ phần tử. Biến ngẫu nhiên $$X$$ có **phân phối đều trên $$D$$** nếu mỗi phần tử của $$D$$ có xác suất $$1/n$$. Hàm khối xác suất và xác suất của tập $$B$$ được cho bởi

$$
p_X(x)=\frac{\mathbf 1_D(x)}{n},
\qquad
\mathbb P(X\in B)=\frac{\lvert B\cap D\rvert}{n}.
$$

</div>

Đây là trường hợp chọn độ đo đếm làm độ đo tham chiếu. Nếu $$C$$ là tập con khác rỗng của $$D$$ thì phân phối của $$X$$ với điều kiện $$X\in C$$ là phân phối đều trên $$C$$. Trên tập vô hạn đếm được, nếu mỗi điểm có cùng xác suất $$p>0$$ thì tổng các xác suất bằng vô hạn. Nếu $$p=0$$ thì tổng bằng $$0$$. Cả hai trường hợp đều không thể cho một phân phối xác suất.

Nếu $$D=\{x_1,\ldots,x_n\}\subset\mathbb R$$ với $$x_1<\cdots<x_n$$, hàm phân phối và hàm phân vị được cho bởi

$$
F_X(t)=\frac{1}{n}\sum_{j=1}^n\mathbf 1_{\{x_j\le t\}},
\qquad
Q_X(p)=x_{\lceil np\rceil}\quad(0<p\le1).
$$

Hàm phân phối tăng thêm $$1/n$$ tại mỗi giá trị $$x_j$$ vì các biến cố $$\{X=x_j\}$$ đôi một rời nhau và đều có xác suất $$1/n$$. Với $$0<p\le1$$, đặt $$j=\lceil np\rceil$$. Khi đó $$(j-1)/n<p\le j/n$$. Tại $$x_j$$, hàm phân phối đạt $$j/n$$, còn tại mọi điểm nhỏ hơn $$x_j$$, giá trị của hàm không vượt quá $$(j-1)/n$$. Vì vậy, $$x_j$$ là phân vị mức $$p$$.

Với hàm bất kỳ $$g:D\to\mathbb R$$, ta có $$\mathbb E[g(X)]=n^{-1}\sum_{j=1}^n g(x_j)$$. Lấy $$g(x)=x$$ cho kỳ vọng bằng trung bình cộng của các phần tử trong $$D$$. Lấy $$g(x)=(x-\mathbb E[X])^2$$ cho phương sai.

**Ví dụ.** Gieo một con xúc xắc cân đối sáu mặt và gọi $$X$$ là số chấm xuất hiện. Ba kết quả $$4,5,6$$ thỏa $$X\ge4$$, nên $$\mathbb P(X\ge4)=3/6=1/2$$. Nếu biết $$X$$ chẵn thì ba kết quả $$2,4,6$$ có cùng xác suất có điều kiện. Hai trong số đó thỏa $$X\ge4$$, nên $$\mathbb P(X\ge4\mid X\text{ chẵn})=2/3$$.

### Phân phối đều trên một lưới cách đều {#an-evenly-spaced-grid}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment của phân phối đều trên lưới rời rạc)</p>

Cho số nguyên $$n\ge1$$ và biến $$Z$$ có phân phối đều trên $$\{0,1,\ldots,n-1\}$$. Đặt $$X=a+hZ$$ với $$h>0$$. Khi đó $$X$$ có phân phối đều trên lưới $$\{a,a+h,\ldots,b\}$$ với $$b=a+h(n-1)$$. Kỳ vọng và phương sai của $$X$$ là

$$
\mathbb E[X]=\frac{a+b}{2},
\qquad
\operatorname{Var}(X)=\frac{h^2(n^2-1)}{12}.
$$

Với lưới các số nguyên liên tiếp $$a,\ldots,b$$, ta có $$h=1$$ và $$n=b-a+1$$. Phương sai khi đó bằng $$((b-a+1)^2-1)/12$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$h>0$$, ánh xạ $$j\mapsto a+hj$$ là đơn ánh trên $$\{0,\ldots,n-1\}$$. Với mỗi $$j$$ trong tập này, biến cố $$\{X=a+hj\}$$ trùng với $$\{Z=j\}$$ và có xác suất $$1/n$$. Vậy $$X$$ có phân phối đều trên lưới.

Để tính các moment của $$Z$$, cộng hai đẳng thức $$(j+1)^2-j^2=2j+1$$ và $$(j+1)^3-j^3=3j^2+3j+1$$ theo $$j=0,\ldots,n-1$$. Ở vế trái, các số hạng ở giữa triệt tiêu từng cặp.

$$
n^2=2\sum_{j=0}^{n-1}j+n,
\qquad
n^3=3\sum_{j=0}^{n-1}j^2+3\sum_{j=0}^{n-1}j+n.
$$

Từ đẳng thức thứ nhất, $$\sum_{j=0}^{n-1}j=n(n-1)/2$$. Thay vào đẳng thức thứ hai, ta được $$\sum_{j=0}^{n-1}j^2=n(n-1)(2n-1)/6$$. Vì mỗi giá trị của $$Z$$ có xác suất $$1/n$$, ta chia mỗi tổng cho $$n$$ để tính moment tương ứng.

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

Từ $$X-\mathbb E[X]=h(Z-\mathbb E[Z])$$, suy ra $$\operatorname{Var}(X)=h^2\operatorname{Var}(Z)$$. Theo tính tuyến tính của kỳ vọng, $$\mathbb E[X]=a+h(n-1)/2=(a+b)/2$$. Khi $$n=1$$, lưới chỉ chứa $$a$$ và công thức cho phương sai bằng $$0$$.

</details>

Với $$a\le x<b$$, các điểm lưới không vượt quá $$x$$ có chỉ số từ $$0$$ đến $$\lfloor(x-a)/h\rfloor$$. Do đó $$F_X(x)=(\lfloor(x-a)/h\rfloor+1)/n$$ trên khoảng này, bằng $$0$$ dưới $$a$$ và bằng $$1$$ từ $$b$$ trở lên. Điểm lưới thứ $$\lceil np\rceil$$ có chỉ số $$\lceil np\rceil-1$$, nên phân vị mức $$p$$ là $$a+h(\lceil np\rceil-1)$$ với $$0<p\le1$$.

Hàm sinh xác suất (PGF) của $$Z$$ là trung bình cộng của các lũy thừa $$z^j$$.

$$
G_Z(z)=\frac1n\sum_{j=0}^{n-1}z^j
=\begin{cases}
\dfrac{1-z^n}{n(1-z)},&z\ne1,\\[6pt]
1,&z=1.
\end{cases}
$$

Khi $$z\ne1$$, nhân tổng cấp số nhân với $$1-z$$ làm các số hạng ở giữa triệt tiêu, chỉ còn $$1-z^n$$. Khi $$z=1$$, cả $$n$$ số hạng đều bằng $$1$$. Từ $$e^{tX}=e^{at}(e^{ht})^Z$$, lấy kỳ vọng hai vế cho $$M_X(t)=e^{at}G_Z(e^{ht})$$. Hàm sinh moment của $$X$$ là

$$
M_X(t)=
\begin{cases}
e^{at}\dfrac{e^{nht}-1}{n(e^{ht}-1)},&t\ne0,\\[6pt]
1,&t=0.
\end{cases}
$$

Có thể mô phỏng phân phối đều trên $$\{0,\ldots,n-1\}$$ từ một biến $$U\sim\operatorname{Unif}(0,1)$$ bằng cách đặt $$Z_n=\lfloor nU\rfloor$$. Với $$0\le j<n$$, biến cố $$\{Z_n=j\}$$ trùng với $$\{j/n\le U<(j+1)/n\}$$ và có xác suất $$1/n$$. Trên biến cố $$\{0<U<1\}$$ có xác suất $$1$$, ta có $$0\le U-Z_n/n<1/n$$ với mọi $$n$$. Vì vậy $$Z_n/n\xrightarrow{\mathrm{a.s.}}U$$, suy ra $$Z_n/n\xrightarrow{d}U$$.

## Phân phối đều trên các miền {#uniform-distributions-on-regions}

Theo định lý về phân phối tích, hai tọa độ của một điểm lấy đều trên hình chữ nhật độc lập và có phân phối đều trên các khoảng tương ứng. Với một miền Borel $$R$$ có diện tích $$0<\lambda_2(R)<\infty$$, đặt $$R_x=\{y:(x,y)\in R\}$$ là lát cắt theo phương thẳng đứng tại $$x$$. Tích phân mật độ đồng thời $$\mathbf 1_R(x,y)/\lambda_2(R)$$ theo $$y$$ cho mật độ biên của tọa độ thứ nhất là $$f_X(x)=\lambda(R_x)/\lambda_2(R)$$. Tương tự, tích phân theo $$x$$ cho mật độ biên của tọa độ thứ hai.

**Ví dụ.** Cho $$(X,Y)$$ có phân phối đều trên tam giác $$T=\{(x,y):0<y<x<1\}$$. Diện tích tam giác là $$\int_0^1 x\,dx=1/2$$, nên mật độ đồng thời bằng $$2\mathbf 1_T(x,y)$$. Với $$x\in(0,1)$$, lát cắt theo $$y$$ là $$(0,x)$$. Với $$y\in(0,1)$$, lát cắt theo $$x$$ là $$(y,1)$$. Lấy tích phân theo các lát cắt này, ta được

$$
f_X(x)=2x\mathbf 1_{(0,1)}(x),
\qquad
f_Y(y)=2(1-y)\mathbf 1_{(0,1)}(y).
$$

Với $$x\in(0,1)$$, chia mật độ đồng thời cho $$f_X(x)=2x>0$$, ta được

$$
f_{Y\mid X=x}(y)
=\frac{f_{X,Y}(x,y)}{f_X(x)}
=\frac{\mathbf 1_{(0,x)}(y)}{x}.
$$

Do đó, $$Y$$ với điều kiện $$X=x$$ có phân phối đều trên $$(0,x)$$. Mật độ biên $$f_X(x)$$ tăng theo $$x$$ trên $$(0,1)$$ vì lát cắt theo phương thẳng đứng dài hơn khi $$x$$ tăng.

### Lấy mẫu chấp nhận–loại bỏ {#rejection-sampling}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mô phỏng phân phối đều bằng lấy mẫu chấp nhận–loại bỏ)</p>

Cho hai tập đo được $$C\subseteq A$$ thỏa $$0<\nu(C)\le\nu(A)<\infty$$. Lấy dãy mẫu IID $$X_1,X_2,\ldots$$ từ phân phối đều trên $$A$$ và gọi $$T$$ là chỉ số đầu tiên sao cho $$X_T\in C$$. Khi đó $$X_T$$ có phân phối đều trên $$C$$. Xác suất chấp nhận ở mỗi lần lấy mẫu là $$p=\nu(C)/\nu(A)$$ và số lần lấy mẫu trung bình là $$\mathbb E[T]=1/p$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi lần lấy mẫu được chấp nhận với xác suất $$p=\nu(C)/\nu(A)>0$$. Biến cố $$\{T>k\}$$ xảy ra khi cả $$k$$ mẫu đầu đều nằm ngoài $$C$$. Theo tính độc lập, $$\mathbb P(T>k)=(1-p)^k$$ với $$k\ge1$$. Tính liên tục từ trên cho $$\mathbb P(T=\infty)=0$$, nên $$T$$ hữu hạn a.s.

Với mọi tập đo được $$B$$, biến cố $$\{T=k,\ X_T\in B\}$$ xảy ra khi $$k-1$$ mẫu đầu nằm ngoài $$C$$ và mẫu thứ $$k$$ nằm trong $$B\cap C$$. Tính độc lập cho

$$
\mathbb P(T=k,\ X_T\in B)
=(1-p)^{k-1}\frac{\nu(B\cap C)}{\nu(A)}.
$$

Khi $$k=1$$, chưa có lần loại bỏ nào nên thừa số tương ứng bằng $$1$$. Cộng theo các thời điểm chấp nhận có thể xảy ra, ta được

$$
\mathbb P(X_T\in B)
=\frac{\nu(B\cap C)}{\nu(A)}\sum_{k=1}^\infty(1-p)^{k-1}
=\frac{\nu(B\cap C)}{\nu(C)}.
$$

Vế phải là xác suất của $$B$$ theo phân phối đều trên $$C$$. Để tính thời gian chờ trung bình, viết $$T=\sum_{k=0}^{\infty}\mathbf 1_{\{T>k\}}$$ vì với mỗi $$T$$ hữu hạn, đúng $$T$$ số hạng bằng $$1$$. Áp dụng định lý hội tụ đơn điệu rồi tính tổng cấp số nhân, ta được $$\mathbb E[T]=\sum_{k=0}^{\infty}(1-p)^k=1/p$$.

</details>

Với tam giác ở ví dụ trên, lấy hai biến đều chuẩn độc lập $$X,Y$$ rồi giữ lại cặp thỏa $$0<Y<X<1$$. Tam giác chiếm một nửa diện tích hình vuông đơn vị, nên xác suất chấp nhận là $$1/2$$ và số cặp cần lấy trung bình để có một điểm được chấp nhận là $$2$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
