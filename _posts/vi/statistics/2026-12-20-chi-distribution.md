---
title: "Phân phối Chi và Chi bình phương"
slug: chi-distribution
topics: [statistics]
order: 55
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Bài này trình bày phân phối chi bình phương $$\chi^2$$, phân phối $$\chi$$ và các phiên bản lệch tâm. Ta bắt đầu từ tổng các bình phương chuẩn tắc độc lập, rồi xét độ dài của vector chuẩn bằng cách lấy căn bậc hai. Khi vector chuẩn có kỳ vọng khác $$\boldsymbol 0$$, khoảng cách đến gốc phụ thuộc thêm vào độ dài của vector kỳ vọng.

## Phân phối chi bình phương trung tâm {#central-chi-square-distribution}

### Định nghĩa và tổng bình phương các biến chuẩn {#chi-square-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chi bình phương)</p>

Với số thực $$\nu>0$$, biến $$V$$ có phân phối **chi bình phương với $$\nu$$ bậc tự do** nếu

$$
V\sim\chi_\nu^2
\quad\Longleftrightarrow\quad
V\sim\operatorname{Gamma}\!\left(\frac{\nu}{2},2\right).
$$

Tham số thứ hai của phân phối Gamma là tỷ lệ, theo quy ước trong bài [Phân phối Gamma]({{ '/vi/writing/statistics/gamma-distribution/#gamma-density-and-distribution-function' | relative_url }}).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tổng bình phương các biến chuẩn tắc)</p>

Với số nguyên $$d\ge1$$, nếu $$Z_1,\ldots,Z_d$$ độc lập và cùng có phân phối $$\mathcal N(0,1)$$ thì $$\sum_{j=1}^d Z_j^2\sim\chi_d^2$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$Z\sim\mathcal N(0,1)$$ và $$x>0$$, tính đối xứng của hàm phân phối chuẩn tắc $$\Phi$$ cho

$$
\mathbb P(Z^2\le x)
=\mathbb P(-\sqrt x\le Z\le\sqrt x)
=\Phi(\sqrt x)-\Phi(-\sqrt x)
=2\Phi(\sqrt x)-1.
$$

Lấy đạo hàm theo $$x$$, với $$\phi=\Phi'$$ là mật độ chuẩn tắc.

$$
f_{Z^2}(x)=\frac{\phi(\sqrt x)}{\sqrt x}
=\frac{x^{-1/2}e^{-x/2}}{\sqrt{2\pi}}.
$$

Vì $$\Gamma(1/2)=\sqrt\pi$$, đây là mật độ của $$\operatorname{Gamma}(1/2,2)$$. Các bình phương $$Z_j^2$$ độc lập. Cộng các biến Gamma có cùng tỷ lệ $$2$$ cho phân phối Gamma có hình dạng $$d/2$$, tức $$\chi_d^2$$.

</details>

Khi số bậc tự do là số nguyên, nó đếm số tọa độ chuẩn tắc độc lập trong tổng bình phương. Công thức Gamma mở rộng phân phối cho mọi $$\nu>0$$. Hai trường hợp thường gặp là $$\chi_1^2$$, phân phối của bình phương một biến chuẩn tắc, và $$\chi_2^2=\operatorname{Gamma}(1,2)$$, phân phối mũ có tốc độ $$1/2$$.

### Mật độ, xác suất đuôi, phân vị và hình dạng {#chi-square-density-cdf-and-shape}

Ký hiệu $$f_\nu,F_\nu,\overline F_\nu$$ lần lượt là mật độ, hàm phân phối và xác suất đuôi trên của $$\chi_\nu^2$$. Thế hình dạng $$\nu/2$$ và tỷ lệ $$2$$ vào công thức Gamma cho, với $$x>0$$,

$$
\begin{aligned}
f_\nu(x)&=\frac{x^{\nu/2-1}e^{-x/2}}
 {2^{\nu/2}\Gamma(\nu/2)},\\
F_\nu(x)&=\frac{\gamma(\nu/2,x/2)}{\Gamma(\nu/2)},\\
\overline F_\nu(x)&=\frac{\Gamma(\nu/2,x/2)}{\Gamma(\nu/2)}.
\end{aligned}
$$

Với $$x\le0$$, $$F_\nu(x)=0$$ và $$\overline F_\nu(x)=1$$. Giá trị của mật độ tại đúng $$0$$ không ảnh hưởng đến xác suất. Phân vị mức $$u\in(0,1)$$ là nghiệm duy nhất của $$F_\nu(x)=u$$. Với bậc tự do chẵn $$\nu=2m$$, hệ thức truy hồi của hàm Gamma không đầy đủ cho biểu thức hữu hạn

$$
\overline F_{2m}(x)=e^{-x/2}\sum_{j=0}^{m-1}\frac{(x/2)^j}{j!},
\qquad x\ge0.
$$

**Ví dụ.** Với $$V\sim\chi_4^2$$, ta có $$\mathbb P(V>8)=e^{-4}(1+4)\approx0.09158$$. Ở phần về phân phối $$\chi$$, cùng xác suất này xuất hiện khi xét một ngưỡng khoảng cách bằng $$\sqrt 8$$.

Để đọc hình dạng mật độ, đặt $$a=\nu/2-1$$. Với $$x>0$$, đạo hàm logarit là $$a/x-1/2$$, nên

$$
\frac{f_\nu'(x)}{f_\nu(x)}=\frac{a-x/2}{x},\qquad
\frac{f_\nu''(x)}{f_\nu(x)}=\frac{(x/2-a)^2-a}{x^2}.
$$

- Nếu $$0<\nu<2$$, mật độ giảm nghiêm ngặt và tiến đến $$+\infty$$ khi $$x\downarrow0$$. Với $$\nu=2$$, giới hạn phải bằng $$1/2$$ và mật độ vẫn giảm nghiêm ngặt. Trong cả hai trường hợp mật độ lồi trên $$(0,\infty)$$ vì tử số của $$f_\nu''/f_\nu$$ dương.
- Nếu $$\nu>2$$, mật độ tăng đến mode $$\nu-2$$ rồi giảm. Nghiệm của $$f_\nu''(x)=0$$ là $$\nu-2\pm\sqrt{2\nu-4}$$. Khi $$2<\nu\le4$$ chỉ nghiệm lớn hơn là dương. Khi $$\nu>4$$ cả hai nghiệm đều dương và mật độ đổi từ lồi sang lõm rồi trở lại lồi.

### Moment, hàm sinh moment và tính cộng {#chi-square-moments-and-additivity}

Với $$V\sim\chi_\nu^2$$, công thức moment Gamma cho

$$
\begin{aligned}
\mathbb E[V^s]
&=2^s\frac{\Gamma(\nu/2+s)}{\Gamma(\nu/2)}
&& (s>-\nu/2),\\
\mathbb E[V]&=\nu,\qquad
\operatorname{Var}(V)=2\nu,\\
M_V(t)&=(1-2t)^{-\nu/2}
&& (t<1/2).
\end{aligned}
$$

Moment bằng $$+\infty$$ nếu $$s\le-\nu/2$$ do tích phân phân kỳ tại $$0$$. Với số nguyên $$m\ge1$$, lặp hệ thức truy hồi Gamma cho

$$
\mathbb E[V^m]=\prod_{j=0}^{m-1}(\nu+2j).
$$

Hàm sinh moment phân kỳ khi $$t\ge1/2$$. Khai triển logarit $$\log M_V(t)=-(\nu/2)\log(1-2t)$$ quanh $$0$$ cho cumulant bậc $$r$$ bằng $$2^{r-1}(r-1)!\nu$$. Chia cumulant bậc ba và bậc tư lần lượt cho $$(2\nu)^{3/2}$$ và $$(2\nu)^2$$ cho hệ số bất đối xứng và độ nhọn dư

$$
\gamma_1=\sqrt{\frac{8}{\nu}},\qquad
\gamma_2=\frac{12}{\nu}.
$$

Với $$V_1\sim\chi_{\nu_1}^2$$ và $$V_2\sim\chi_{\nu_2}^2$$ độc lập, ta có $$V_1+V_2\sim\chi_{\nu_1+\nu_2}^2$$ vì hai biến Gamma cùng tỷ lệ $$2$$ có tham số hình dạng cộng được. Do đó, với mỗi số nguyên $$m\ge1$$, $$\chi_\nu^2$$ là phân phối của tổng $$m$$ biến IID có phân phối $$\chi_{\nu/m}^2$$. Ngược lại, nếu $$X\sim\operatorname{Gamma}(k,b)$$ thì $$2X/b\sim\chi_{2k}^2$$ do hệ số $$2/b$$ đưa tỷ lệ về $$2$$.

### Ví dụ về phương sai mẫu {#normal-sample-variance}

Cho $$X_1,\ldots,X_n$$ IID theo $$\mathcal N(\mu,\sigma^2)$$ với $$n\ge2$$ và $$\sigma>0$$. Đặt $$S^2=(n-1)^{-1}\sum_{j=1}^n(X_j-\overline X)^2$$. Khi đó,

$$
\frac{(n-1)S^2}{\sigma^2}\sim\chi_{n-1}^2.
$$

Đặt $$Z_j=(X_j-\mu)/\sigma$$. Vector $$\boldsymbol Z$$ có các tọa độ chuẩn tắc độc lập. Chọn cơ sở trực chuẩn có vector đầu tiên là $$(1,\ldots,1)^\top/\sqrt n$$. Sau khi đổi cơ sở, các tọa độ vẫn chuẩn tắc độc lập vì phép biến đổi trực giao bảo toàn ma trận hiệp phương sai đơn vị và tính chuẩn đồng thời. Tọa độ đầu tiên bằng $$\sqrt n\,\overline Z$$. Trừ $$\overline Z$$ khỏi mỗi tọa độ ban đầu là phép chiếu vuông góc lên không gian bù của hướng này, nên $$\sum_j(Z_j-\overline Z)^2$$ là tổng bình phương của đúng $$n-1$$ tọa độ còn lại. Đó là lý do xuất hiện $$n-1$$ bậc tự do.

## Phân phối Chi trung tâm {#central-chi-distribution}

### Định nghĩa và liên hệ với phân phối chuẩn {#definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối \(\chi\))</p>

Cho $$\nu>0$$. Nếu $$V\sim\chi_\nu^2$$, tức là $$V\sim\operatorname{Gamma}(\nu/2,2)$$ theo quy ước hình dạng–tỷ lệ của bài [Phân phối Gamma]({{ '/vi/writing/statistics/gamma-distribution/#gamma-density-and-distribution-function' | relative_url }}), thì

$$
R=\sqrt V\sim\chi_\nu.
$$

Ta gọi $$\nu$$ là số bậc tự do. Biến $$R$$ nhận giá trị dương a.s.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Chuẩn Euclid của vector chuẩn tắc)</p>

Cho $$d$$ là số nguyên dương và $$Z_1,\ldots,Z_d$$ là các biến [chuẩn tắc]({{ '/vi/writing/statistics/normal-distribution/#the-standard-normal-distribution' | relative_url }}) độc lập. Khi đó,

$$
\lVert\boldsymbol Z\rVert_2
=\sqrt{\sum_{j=1}^d Z_j^2}
\sim\chi_d.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Mỗi $$Z_j^2$$ có phân phối $$\operatorname{Gamma}(1/2,2)$$. Các bình phương độc lập vì chúng là các hàm của những biến độc lập. Khi cộng các biến Gamma độc lập cùng tỷ lệ, các tham số hình dạng cộng lại. Do đó,

$$
\sum_{j=1}^d Z_j^2
\sim\operatorname{Gamma}(d/2,2)
=\chi_d^2
$$

theo nghĩa phân phối. Lấy căn bậc hai cho kết quả.

</details>

Khi $$\nu$$ nguyên dương, số bậc tự do đếm số tọa độ chuẩn tắc độc lập trong biểu diễn này. Với $$\nu$$ thực dương, định nghĩa theo phân phối Gamma vẫn dùng được.

### Mật độ, hàm phân phối và phân vị {#density-cdf-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mật độ và xác suất đuôi của phân phối \(\chi\))</p>

Với $$R\sim\chi_\nu$$ và $$r>0$$,

$$
\begin{aligned}
f_R(r)&=\frac{2^{1-\nu/2}}{\Gamma(\nu/2)}\,r^{\nu-1}e^{-r^2/2},\\
F_R(r)&=\frac{\gamma(\nu/2,r^2/2)}{\Gamma(\nu/2)},\\
\mathbb P(R>r)&=\frac{\Gamma(\nu/2,r^2/2)}{\Gamma(\nu/2)}.
\end{aligned}
$$

Ở đây $$\gamma(a,z)$$ và $$\Gamma(a,z)$$ là [hàm Gamma không đầy đủ dưới và trên]({{ '/vi/writing/statistics/gamma-distribution/#incomplete-gamma-functions' | relative_url }}). Với $$r\le0$$, ta có $$F_R(r)=0$$. Có thể chọn một phiên bản mật độ bằng $$0$$ trên $$(-\infty,0]$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$V=R^2$$. Vì $$R\ge0$$, với $$r>0$$ ta có $$\{R\le r\}=\{V\le r^2\}$$. Do đó $$F_R(r)=F_V(r^2)$$, và xác suất đuôi cũng được tính tại ngưỡng $$r^2$$ của $$V$$. Áp dụng công thức hàm phân phối và xác suất đuôi Gamma với hình dạng $$\nu/2$$, tỷ lệ $$2$$, ta được hai tỷ số trên.

Lấy đạo hàm của $$F_V(r^2)$$ theo $$r$$. Hệ số $$2r$$ đến từ đạo hàm của phép đổi biến $$v=r^2$$.

$$
\begin{aligned}
f_R(r)
&=2r f_V(r^2)\\
&=2r\,\frac{(r^2)^{\nu/2-1}e^{-r^2/2}}{2^{\nu/2}\Gamma(\nu/2)}\\
&=\frac{2^{1-\nu/2}}{\Gamma(\nu/2)}\,r^{\nu-1}e^{-r^2/2}.
\end{aligned}
$$

</details>

Với $$0<u<1$$, đặt $$Q_V(u)$$ là phân vị mức $$u$$ của $$V\sim\chi_\nu^2$$. Vì phép căn bậc hai tăng nghiêm ngặt trên miền dương, phân vị của $$R$$ là $$Q_R(u)=\sqrt{Q_V(u)}$$. Tương tự, xác suất trên khoảng $$0\le a<b$$ thỏa

$$
\mathbb P(a<R\le b)=F_V(b^2)-F_V(a^2).
$$

**Ví dụ.** Cho vector có bốn tọa độ chuẩn tắc độc lập. Bình phương độ dài có phân phối $$\operatorname{Gamma}(2,2)$$. Dùng xác suất đuôi Erlang với ngưỡng bình phương bằng $$8$$, ta được

$$
\mathbb P(\lVert\boldsymbol Z\rVert_2>\sqrt 8)
=e^{-4}(1+4)\approx0.09158.
$$

### Hình dạng mật độ và mode {#density-shape-and-mode}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Mode của phân phối \(\chi\))</p>

- Với $$0<\nu<1$$, mật độ giảm nghiêm ngặt và $$f_R(r)\to+\infty$$ khi $$r\downarrow0$$.
- Với $$\nu=1$$, mật độ giảm nghiêm ngặt và có giới hạn phải tại $$0$$ bằng $$\sqrt{2/\pi}$$.
- Với $$\nu>1$$, mật độ tăng đến mode $$\sqrt{\nu-1}$$ rồi giảm.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh và xác định điểm uốn</summary>

Lấy đạo hàm logarit của mật độ trên $$(0,\infty)$$ rồi nhân với $$f_R(r)$$ để thu được $$f_R'(r)$$. Lấy đạo hàm lần nữa cho

$$
\begin{aligned}
f_R'(r)
&=\frac{f_R(r)}{r}\bigl(\nu-1-r^2\bigr),\\
f_R''(r)
&=\frac{f_R(r)}{r^2}
\left[r^4-(2\nu-1)r^2+(\nu-1)(\nu-2)\right].
\end{aligned}
$$

Dấu của đạo hàm bậc nhất quyết định các khoảng tăng giảm. Giới hạn tại $$0$$ được xác định bởi $$r^{\nu-1}$$, vì $$e^{-r^2/2}\to1$$. Với $$\nu=1$$, dùng $$\Gamma(1/2)=\sqrt{\pi}$$ để tính giới hạn phải.

Để xét điểm uốn, đặt $$y=r^2>0$$. Biểu thức trong ngoặc vuông là tam thức bậc hai theo $$y$$, có biệt thức $$8\nu-7$$. Khi có hai nghiệm thực, chúng là

$$
y_\pm=\frac{2\nu-1\pm\sqrt{8\nu-7}}{2}.
$$

Một nghiệm dương đơn cho điểm uốn tại $$r=\sqrt y$$ vì tam thức đổi dấu tại nghiệm đó. Khi $$0<\nu<7/8$$, tam thức không có nghiệm thực và mật độ lồi trên $$(0,\infty)$$. Tại $$\nu=7/8$$, nghiệm kép không làm đổi dấu đạo hàm bậc hai. Khi $$7/8<\nu<1$$ hoặc $$\nu>2$$, cả hai nghiệm đều dương, nên có hai điểm uốn. Khi $$1\le\nu\le2$$, chỉ $$y_+$$ dương, nên có một điểm uốn.

</details>

### Moment, kỳ vọng và phương sai {#moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment của phân phối \(\chi\))</p>

Cho $$R\sim\chi_\nu$$. Với mọi số thực $$s>-\nu$$,

$$
\mathbb E[R^s]
=2^{s/2}\frac{\Gamma((\nu+s)/2)}{\Gamma(\nu/2)}.
$$

Với $$s\le-\nu$$, moment bằng $$+\infty$$. Cụ thể, kỳ vọng, moment bậc hai và phương sai là

$$
\begin{aligned}
\mathbb E[R]
&=\sqrt{2}\frac{\Gamma((\nu+1)/2)}{\Gamma(\nu/2)},\\
\mathbb E[R^2]&=\nu,\\
\operatorname{Var}(R)
&=\nu-2\left(\frac{\Gamma((\nu+1)/2)}{\Gamma(\nu/2)}\right)^2.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Tính moment từ mật độ rồi đặt $$u=r^2/2$$. Khi đó $$du=r\,dr$$ và $$r^{\nu+s-1}dr=(2u)^{(\nu+s)/2-1}du$$. Với $$s>-\nu$$, ta được

$$
\begin{aligned}
\mathbb E[R^s]
&=\frac{2^{1-\nu/2}}{\Gamma(\nu/2)}
  \int_0^\infty r^{\nu+s-1}e^{-r^2/2}\,dr\\
&=\frac{2^{s/2}}{\Gamma(\nu/2)}
  \int_0^\infty u^{(\nu+s)/2-1}e^{-u}\,du\\
&=2^{s/2}\frac{\Gamma((\nu+s)/2)}{\Gamma(\nu/2)}.
\end{aligned}
$$

Nếu $$s\le-\nu$$, tích phân theo $$r$$ phân kỳ tại $$0$$ vì số mũ $$\nu+s-1\le-1$$ và thừa số mũ tiến về $$1$$. Lấy $$s=1$$ cho kỳ vọng. Với $$s=2$$, dùng hệ thức truy hồi Gamma để rút gọn

$$
\mathbb E[R^2]
=2\frac{\Gamma(\nu/2+1)}{\Gamma(\nu/2)}
=2\frac{(\nu/2)\Gamma(\nu/2)}{\Gamma(\nu/2)}
=\nu.
$$

Cuối cùng, lấy $$\mathbb E[R^2]-(\mathbb E[R])^2$$ cho công thức phương sai.

</details>

Cũng có thể suy ra công thức moment từ $$R^s=V^{s/2}$$. Moment bậc $$s$$ của $$R$$ là moment bậc $$s/2$$ của $$V\sim\operatorname{Gamma}(\nu/2,2)$$. Điều kiện tồn tại $$s/2>-\nu/2$$ chính là $$s>-\nu$$.

Từ công thức moment và hệ thức truy hồi Gamma, với $$s>-\nu$$,

$$
\mathbb E[R^{s+2}]=(\nu+s)\mathbb E[R^s].
$$

Chẳng hạn, lấy $$s=2$$ cho $$\mathbb E[R^4]=(\nu+2)\nu$$. Trong khi đó, $$\operatorname{Var}(R^2)=2\nu$$ vì $$R^2$$ có phân phối $$\chi_\nu^2$$.

### Nửa chuẩn, Rayleigh và Maxwell {#half-normal-rayleigh-and-maxwell}

Với các số bậc tự do $$1,2,3$$, công thức mật độ cho ba phân phối quen thuộc.

| Số bậc tự do | Biến có phân phối $$\chi_\nu$$ | Tên phân phối | Mật độ với $$r>0$$ |
| --- | --- | --- | --- |
| $$1$$ | $$\lvert Z_1\rvert$$ | Nửa chuẩn tắc (*standard half-normal*) | $$\sqrt{2/\pi}\,e^{-r^2/2}$$ |
| $$2$$ | $$\sqrt{Z_1^2+Z_2^2}$$ | Rayleigh với tỷ lệ $$1$$ | $$r e^{-r^2/2}$$ |
| $$3$$ | $$\sqrt{Z_1^2+Z_2^2+Z_3^2}$$ | Maxwell với tỷ lệ $$1$$ | $$\sqrt{2/\pi}\,r^2 e^{-r^2/2}$$ |

Trong bảng, các $$Z_j$$ độc lập và có phân phối chuẩn tắc. Để tính các hệ số mật độ, lần lượt dùng $$\Gamma(1/2)=\sqrt\pi$$, $$\Gamma(1)=1$$ và $$\Gamma(3/2)=\sqrt\pi/2$$. Đặc biệt, độ dài của vector chuẩn tắc ba chiều có phân phối Maxwell.

**Ví dụ về bán kính trong mặt phẳng.** Cho $$X,Y$$ độc lập và cùng có phân phối $$\mathcal N(0,\sigma^2)$$ với $$\sigma>0$$. Khoảng cách đến gốc là $$D=\sqrt{X^2+Y^2}$$. Vì $$X/\sigma,Y/\sigma$$ là chuẩn tắc độc lập, $$D/\sigma\sim\chi_2$$. Hàm phân phối Rayleigh cho

$$
\mathbb P(D\le r)=1-\exp\!\left(-\frac{r^2}{2\sigma^2}\right),
\qquad r\ge0.
$$

Bán kính chứa $$95\%$$ xác suất là $$\sigma\sqrt{-2\log(0.05)}\approx2.448\sigma$$, tính bằng cách giải $$\mathbb P(D\le r)=0.95$$.

### Cộng bình phương và mô phỏng {#squared-sums-and-simulation}

Nếu $$R_1\sim\chi_{\nu_1}$$ và $$R_2\sim\chi_{\nu_2}$$ độc lập thì $$R_1^2$$ và $$R_2^2$$ là các biến Gamma độc lập với cùng tỷ lệ $$2$$. Cộng các tham số hình dạng rồi lấy căn bậc hai cho

$$
\sqrt{R_1^2+R_2^2}\sim\chi_{\nu_1+\nu_2}.
$$

Để mô phỏng $$R\sim\chi_\nu$$ với mọi $$\nu>0$$, lấy một mẫu $$V$$ từ $$\operatorname{Gamma}(\nu/2,2)$$ rồi đặt $$R=\sqrt V$$. Khi $$\nu$$ là số nguyên dương, cũng có thể lấy $$\nu$$ biến chuẩn tắc độc lập rồi tính chuẩn Euclid của vector thu được.

### Xấp xỉ chuẩn khi số bậc tự do lớn {#normal-approximation}

Cho $$R_\nu\sim\chi_\nu$$ và $$V_\nu=R_\nu^2$$. Đặt $$a=\nu/2$$. Từ [hàm đặc trưng của phân phối Gamma]({{ '/vi/writing/statistics/gamma-distribution/#moments-and-transforms' | relative_url }}), biến chuẩn hóa $$(V_\nu-\nu)/\sqrt{2\nu}$$ có hàm đặc trưng $$e^{-it\sqrt a}(1-it/\sqrt a)^{-a}$$. Với $$t$$ cố định, khai triển $$-\log(1-z)=z+z^2/2+O(\lvert z\rvert^3)$$ tại $$z=it/\sqrt a$$ cho số mũ $$-t^2/2+O(a^{-1/2})$$. Vậy hàm đặc trưng hội tụ về $$e^{-t^2/2}$$ và, theo định lý liên tục Lévy,

$$
\frac{V_\nu-\nu}{\sqrt{2\nu}}\xrightarrow{d}\mathcal N(0,1)
\qquad(\nu\to\infty).
$$

Vì $$\mathbb E[V_\nu/\nu]=1$$ và $$\operatorname{Var}(V_\nu/\nu)=2/\nu\to0$$, bất đẳng thức Chebyshev cho $$V_\nu/\nu\xrightarrow{\mathbb P}1$$. Tính liên tục của căn bậc hai cho $$R_\nu/\sqrt\nu\xrightarrow{\mathbb P}1$$. Dùng phép nhân liên hợp,

$$
\sqrt2\,(R_\nu-\sqrt\nu)
=\frac{V_\nu-\nu}{\sqrt{2\nu}}\,
\frac{2}{R_\nu/\sqrt\nu+1}
\xrightarrow{d}\mathcal N(0,1).
$$

Bước cuối dùng định lý Slutsky vì thừa số thứ hai hội tụ theo xác suất về $$1$$. Do đó, khi $$\nu$$ lớn, có thể dùng $$\mathcal N(\sqrt\nu,1/2)$$ để xấp xỉ phân phối của $$R_\nu$$.

## Phân phối chi bình phương lệch tâm {#noncentral-chi-square-distribution}

### Tổng bình phương khi vector chuẩn có kỳ vọng khác không {#gaussian-shift}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tổng bình phương và tham số lệch tâm)</p>

Cho $$X_1,\ldots,X_d$$ độc lập với $$X_j\sim\mathcal N(\mu_j,1)$$. Đặt

$$
Y=\sum_{j=1}^d X_j^2,\qquad
\lambda=\sum_{j=1}^d\mu_j^2=\lVert\boldsymbol\mu\rVert_2^2.
$$

Khi đó $$Y$$ có **phân phối chi bình phương lệch tâm**, ký hiệu $$Y\sim\chi_d^2(\lambda)$$. Tham số $$\lambda$$ là bình phương khoảng cách từ vector kỳ vọng đến gốc tọa độ. Hàm sinh moment của $$Y$$ là

$$
M_Y(t)=(1-2t)^{-d/2}
\exp\!\left(\frac{\lambda t}{1-2t}\right),\qquad t<\tfrac12.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh bằng hàm sinh moment</summary>

Với một biến $$X\sim\mathcal N(\mu,1)$$, nhân mật độ của $$X$$ với $$e^{tx^2}$$. Khi $$t<1/2$$, hoàn thành bình phương trong số mũ.

$$
tx^2-\frac{(x-\mu)^2}{2}
=-\frac{1-2t}{2}\left(x-\frac{\mu}{1-2t}\right)^2
+\frac{\mu^2t}{1-2t}.
$$

Phần phụ thuộc vào $$x$$ có dạng hạt nhân mật độ chuẩn với phương sai $$1/(1-2t)$$. Tích phân trên $$\mathbb R$$ cho

$$
M_{X^2}(t)=(1-2t)^{-1/2}
\exp\!\left(\frac{\mu^2t}{1-2t}\right).
$$

Các bình phương $$X_j^2$$ độc lập. Nhân $$d$$ hàm sinh trên làm các bình phương kỳ vọng $$\mu_j^2$$ cộng lại thành $$\lambda$$. Hàm sinh moment hữu hạn trong một lân cận của $$0$$, nên nó xác định phân phối duy nhất. Điều đó cũng cho thấy phân phối chỉ phụ thuộc vào vector kỳ vọng qua $$\lVert\boldsymbol\mu\rVert_2^2$$.

</details>

Khi $$\lambda=0$$, mọi $$\mu_j=0$$ trong biểu diễn trên và ta thu lại $$\chi_d^2$$. Trong ký hiệu $$\chi_\nu^2(\lambda)$$, $$\lambda$$ luôn là **tham số lệch tâm dạng bình phương**. Khi học phân phối $$\chi$$ lệch tâm, ta sẽ dùng $$\delta=\sqrt\lambda$$ để biểu diễn độ dài của vector kỳ vọng.

### Hỗn hợp Poisson và công thức xác suất {#poisson-mixture}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Biểu diễn hỗn hợp Poisson của \(\chi^2\) lệch tâm)</p>

Cho $$\nu>0$$, $$\lambda\ge0$$ và $$J\sim\operatorname{Pois}(\lambda/2)$$. Với điều kiện $$J=j$$, lấy $$Y\mid J=j\sim\chi^2_{\nu+2j}$$. Khi đó $$Y\sim\chi^2_\nu(\lambda)$$. Cách xây dựng này định nghĩa phân phối cho cả số bậc tự do thực dương, và khớp với tổng bình phương các biến chuẩn dịch tâm khi $$\nu$$ nguyên dương.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$t<1/2$$, tính kỳ vọng có điều kiện trước theo $$J$$. Hàm sinh xác suất của $$J$$ là $$\mathbb E[z^J]=\exp((\lambda/2)(z-1))$$ với $$z>0$$. Áp dụng tại $$z=(1-2t)^{-1}$$, ta được

$$
\begin{aligned}
\mathbb E[e^{tY}]
&=\mathbb E[(1-2t)^{-(\nu+2J)/2}]\\
&=(1-2t)^{-\nu/2}\,
  \mathbb E[((1-2t)^{-1})^J]\\
&=(1-2t)^{-\nu/2}
 \exp\!\left[\frac{\lambda}{2}\bigl((1-2t)^{-1}-1\bigr)\right]\\
&=(1-2t)^{-\nu/2}\exp\!\left(\frac{\lambda t}{1-2t}\right).
\end{aligned}
$$

Khi $$\nu=d$$ nguyên dương, hàm sinh moment này trùng với hàm đã tính từ tổng bình phương các biến chuẩn dịch tâm. Khi $$\nu$$ là số thực dương bất kỳ, hỗn hợp đã xác định một phân phối xác suất vì các trọng số Poisson không âm và có tổng bằng $$1$$.

</details>

Đặt $$w_j=e^{-\lambda/2}(\lambda/2)^j/j!$$. Khi $$\lambda=0$$, hiểu $$w_0=1$$ và $$w_j=0$$ với $$j>0$$. Lấy trung bình theo $$J$$, với mọi $$y>0$$ ta có

$$
\begin{aligned}
f_Y(y)&=\sum_{j=0}^{\infty} w_j f_{\nu+2j}(y),\\
F_Y(y)&=\sum_{j=0}^{\infty} w_j F_{\nu+2j}(y),\\
\mathbb P(Y>y)&=\sum_{j=0}^{\infty} w_j \overline F_{\nu+2j}(y).
\end{aligned}
$$

Công thức hàm phân phối và xác suất đuôi đến từ xác suất toàn phần. Công thức mật độ theo sau bằng cách đổi thứ tự tổng và tích phân cho các số hạng không âm. Để tính một trong hai xác suất bằng cách dừng tổng tại $$j=M$$, sai số tuyệt đối không vượt quá $$\mathbb P(J>M)$$ vì mỗi xác suất có điều kiện nằm trong $$[0,1]$$.

### Kỳ vọng, phương sai và cumulant {#noncentral-chi-square-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kỳ vọng và phương sai của \(\chi^2\) lệch tâm)</p>

Nếu $$Y\sim\chi_\nu^2(\lambda)$$ thì

$$
\mathbb E[Y]=\nu+\lambda,\qquad
\operatorname{Var}(Y)=2(\nu+2\lambda).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh bằng kỳ vọng và phương sai toàn phần</summary>

Với $$J\sim\operatorname{Pois}(\lambda/2)$$ như trên, ta có $$\mathbb E[Y\mid J]=\nu+2J$$ và $$\operatorname{Var}(Y\mid J)=2(\nu+2J)$$. Dùng $$\mathbb E[J]=\operatorname{Var}(J)=\lambda/2$$, ta được

$$
\begin{aligned}
\mathbb E[Y]
&=\mathbb E[\nu+2J]=\nu+\lambda,\\
\operatorname{Var}(Y)
&=\mathbb E[2(\nu+2J)]+\operatorname{Var}(\nu+2J)\\
&=2\nu+2\lambda+4\operatorname{Var}(J)
=2\nu+4\lambda.
\end{aligned}
$$

</details>

Với $$t\ge1/2$$, hàm sinh moment phân kỳ vì riêng thành phần $$J=0$$ có trọng số dương và có hàm sinh moment phân kỳ. Để tính các cumulant, khai triển

$$
\begin{aligned}
\log M_Y(t)
&=-\frac{\nu}{2}\log(1-2t)+\frac{\lambda t}{1-2t}\\
&=\sum_{r=1}^\infty
 2^{r-1}\left(\frac{\nu}{r}+\lambda\right)t^r,
 \qquad \lvert t\rvert<\tfrac12.
\end{aligned}
$$

Nhân hệ số của $$t^r$$ với $$r!$$ cho cumulant bậc $$r$$ là $$2^{r-1}(r-1)!(\nu+r\lambda)$$. Hai cumulant đầu cho lại kỳ vọng và phương sai. Chuẩn hóa hai cumulant tiếp theo cho hệ số bất đối xứng và độ nhọn dư

$$
\gamma_1=\frac{2^{3/2}(\nu+3\lambda)}{(\nu+2\lambda)^{3/2}},
\qquad
\gamma_2=\frac{12(\nu+4\lambda)}{(\nu+2\lambda)^2}.
$$

### Tổng độc lập, mô phỏng và giới hạn chuẩn {#noncentral-chi-square-additivity-and-limit}

Nếu $$Y_1,Y_2$$ độc lập và $$Y_i\sim\chi_{\nu_i}^2(\lambda_i)$$ thì $$Y_1+Y_2\sim\chi_{\nu_1+\nu_2}^2(\lambda_1+\lambda_2)$$. Nhân hai hàm sinh moment làm số bậc tự do cộng ở thừa số lũy thừa, còn tham số lệch tâm cộng ở số mũ. Để mô phỏng, có thể rút $$J\sim\operatorname{Pois}(\lambda/2)$$ rồi rút $$Y\sim\operatorname{Gamma}((\nu+2J)/2,2)$$ theo giá trị $$J$$ vừa nhận được.

Khi $$\nu$$ hoặc $$\lambda$$ tăng ra vô hạn, chuẩn hóa theo kỳ vọng và phương sai cho

$$
\frac{Y-(\nu+\lambda)}{\sqrt{2(\nu+2\lambda)}}
\xrightarrow{d}\mathcal N(0,1).
$$

<details class="math-proof" markdown="block">

<summary>Chứng minh giới hạn chuẩn</summary>

Đặt $$m=\nu+\lambda$$, $$\sigma^2=2(\nu+2\lambda)$$ và gọi $$W=(Y-m)/\sigma$$. Khai triển số mũ của hàm đặc trưng theo $$z=it/\sigma$$ với $$t$$ cố định, ta có

$$
\begin{aligned}
\log\varphi_W(t)
&=-mz-\tfrac{\nu}{2}\log(1-2z)
  +\frac{\lambda z}{1-2z}\\
&=-mz+(\nu+\lambda)z+(\nu+2\lambda)z^2
  +O\bigl((\nu+\lambda)\lvert z\rvert^3\bigr)\\
&=-t^2/2+O\!\left(\frac{\nu+\lambda}{(\nu+2\lambda)^{3/2}}\right).
\end{aligned}
$$

Ở đây logarit là số mũ giải tích bằng $$0$$ tại $$t=0$$. Phần dư tiến về $$0$$ khi $$\nu+2\lambda\to\infty$$. Do đó $$\varphi_W(t)\to e^{-t^2/2}$$ với mọi $$t$$ thực. Định lý liên tục Lévy cho hội tụ đã nêu.

</details>

## Phân phối Chi lệch tâm {#noncentral-chi-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối \(\chi\) lệch tâm)</p>

Cho $$\nu>0$$ và $$\delta\ge0$$. Nếu $$Y\sim\chi_\nu^2(\delta^2)$$ thì $$R=\sqrt Y$$ có **phân phối $$\chi$$ lệch tâm** với số bậc tự do $$\nu$$ và tham số lệch tâm $$\delta$$. Trong bài này, ký hiệu phân phối của $$R$$ là $$\chi_\nu(\delta)$$.

</div>

Khi $$\nu=d$$ nguyên dương, $$R$$ là độ dài Euclid $$\lVert\boldsymbol Z+\boldsymbol\mu\rVert_2$$, trong đó các tọa độ của $$\boldsymbol Z$$ là chuẩn tắc độc lập và $$\lVert\boldsymbol\mu\rVert_2=\delta$$. Độ dài bình phương $$R^2$$ có tham số lệch tâm $$\lambda=\delta^2$$. Khi $$\delta=0$$, $$R$$ có phân phối $$\chi_\nu$$ trung tâm.

### Mật độ, hàm phân phối, phân vị và mô phỏng {#noncentral-chi-density-and-quantiles}

Với $$r>0$$, phép đổi biến $$y=r^2$$ cho

$$
f_R(r)=2r f_Y(r^2),\qquad
F_R(r)=F_Y(r^2),\qquad
\mathbb P(R>r)=\mathbb P(Y>r^2).
$$

Nếu $$Q_Y(u)$$ là phân vị mức $$u\in(0,1)$$ của $$\chi_\nu^2(\delta^2)$$, thì phân vị tương ứng của $$R$$ là $$\sqrt{Q_Y(u)}$$.

Cũng có thể tính trực tiếp theo hỗn hợp. Đặt $$J\sim\operatorname{Pois}(\delta^2/2)$$. Vì $$Y\mid J=j\sim\chi^2_{\nu+2j}$$, lấy căn bậc hai cho $$R\mid J=j\sim\chi_{\nu+2j}$$. Nếu $$f_{\chi_a},F_{\chi_a}$$ lần lượt là mật độ và hàm phân phối của $$\chi_a$$ trung tâm thì

$$
\begin{aligned}
f_R(r)&=\sum_{j=0}^\infty
 e^{-\delta^2/2}\frac{(\delta^2/2)^j}{j!}\,f_{\chi_{\nu+2j}}(r),\\
F_R(r)&=\sum_{j=0}^\infty
 e^{-\delta^2/2}\frac{(\delta^2/2)^j}{j!}\,F_{\chi_{\nu+2j}}(r).
\end{aligned}
$$

Để mô phỏng với $$\nu>0$$ bất kỳ, rút $$J$$ từ Poisson, rút $$Y$$ theo phân phối Gamma có điều kiện, rồi lấy $$R=\sqrt Y$$. Với $$\nu=d$$ nguyên dương, cũng có thể rút $$d$$ tọa độ chuẩn tắc độc lập, cộng một vector cố định có độ dài $$\delta$$, rồi tính chuẩn Euclid.

### Moment của bán kính lệch tâm {#noncentral-chi-moments}

Với $$s>-\nu$$, dùng moment của phân phối $$\chi$$ trung tâm với $$\nu+2j$$ bậc tự do để tính kỳ vọng có điều kiện, sau đó lấy trung bình theo $$J$$.

$$
\mathbb E[R^s]
=2^{s/2}\sum_{j=0}^\infty
 e^{-\delta^2/2}\frac{(\delta^2/2)^j}{j!}
 \frac{\Gamma((\nu+2j+s)/2)}{\Gamma((\nu+2j)/2)}.
$$

Với $$s\le-\nu$$, thành phần $$J=0$$ đã có moment vô hạn và có trọng số dương. Với $$s>-\nu$$, mặt khác, xấp xỉ Stirling cho thấy tỷ số Gamma trong tổng có bậc $j^{s/2}$ khi $j\to\infty$ và trọng số Poisson bảo đảm tổng hội tụ. Thế $$s=1$$ cho kỳ vọng của $$R$$. Với $$s=2$$, ta có thể dùng trực tiếp $$R^2=Y$$, nên

$$
\mathbb E[R^2]=\nu+\delta^2,\qquad
\operatorname{Var}(R)=\nu+\delta^2-\bigl(\mathbb E[R]\bigr)^2.
$$

### Ví dụ một chiều {#folded-normal-example}

Cho $$X\sim\mathcal N(2,1)$$. Khi đó $$Y=X^2\sim\chi_1^2(4)$$ và $$R=\lvert X\rvert\sim\chi_1(2)$$. Phân phối của $$\lvert X\rvert$$ được gọi là **phân phối chuẩn gấp** (*folded normal*). Để tính $$\mathbb P(R\le2)$$, đổi về xác suất trên khoảng đối xứng của $$X$$.

$$
\mathbb P(R\le2)
=\mathbb P(-2\le X\le2)
=\Phi(0)-\Phi(-4)
\approx0.49997.
$$

Đây cũng là $$\mathbb P(Y\le4)$$. Ví dụ cho thấy ngưỡng bán kính $$2$$ chuyển thành ngưỡng bình phương $$4$$, còn tham số lệch tâm $$\delta=2$$ chuyển thành $$\lambda=4$$.

**Ví dụ hai chiều.** Cho $$X_1\sim\mathcal N(1,1)$$ và $$X_2\sim\mathcal N(0,1)$$ độc lập. Bán kính $$R=\sqrt{X_1^2+X_2^2}$$ có phân phối $$\chi_2(1)$$. Để tính $$\mathbb P(R\le2)$$, dùng hỗn hợp Poisson với $$\lambda/2=1/2$$ và lấy ngưỡng $$y=4$$ của $$Y=R^2$$. Mỗi xác suất $$F_{2+2j}(4)$$ được tính bằng tổng Erlang hữu hạn. Cộng các số hạng từ $$j=0$$ đến $$11$$ cho $$\mathbb P(R\le2)\approx0.73099$$. Xác suất Poisson bị bỏ qua nhỏ hơn $$3.3\times10^{-13}$$.

## Tóm tắt các mối liên hệ {#summary}

| Phân phối | Đại lượng trong biểu diễn vector chuẩn |
| --- | --- |
| $$\chi_d^2$$ | Bình phương độ dài $$\lVert\boldsymbol Z\rVert_2^2$$ |
| $$\chi_d$$ | Độ dài $$\lVert\boldsymbol Z\rVert_2$$ |
| $$\chi_d^2(\lambda)$$ | Bình phương độ dài $$\lVert\boldsymbol Z+\boldsymbol\mu\rVert_2^2$$, với $$\lambda=\lVert\boldsymbol\mu\rVert_2^2$$ |
| $$\chi_d(\delta)$$ | Độ dài $$\lVert\boldsymbol Z+\boldsymbol\mu\rVert_2$$, với $$\delta=\lVert\boldsymbol\mu\rVert_2$$ |

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.

