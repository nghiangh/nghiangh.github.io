---
title: "Phân phối Fisher và Fisher lệch tâm"
slug: fisher-distribution
topics: [statistics]
order: 65
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Phân phối Fisher, ký hiệu $$F$$, xuất hiện khi lấy tỷ số của hai tổng bình phương độc lập, mỗi tổng được chia cho số bậc tự do tương ứng. Trong phân tích phương sai, tỷ số này so sánh mức biến thiên giữa các nhóm với mức biến thiên trong từng nhóm. Khi các trung bình nhóm khác nhau, tử số có phân phối chi bình phương lệch tâm. Từ đó ta có phân phối Fisher lệch tâm để tính công suất kiểm định.

## Phân phối Fisher trung tâm {#central-fisher-distribution}

### Định nghĩa {#fisher-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối Fisher)</p>

Cho $$\nu_1,\nu_2>0$$ và hai biến độc lập $$U\sim\chi_{\nu_1}^2$$, $$V\sim\chi_{\nu_2}^2$$. Khi đó

$$
X=\frac{U/\nu_1}{V/\nu_2}
$$

có **phân phối Fisher**, ký hiệu $$X\sim F_{\nu_1,\nu_2}$$. Tham số $$\nu_1$$ là số bậc tự do của tử số, còn $$\nu_2$$ là số bậc tự do của mẫu số.

</div>

Thứ tự hai tham số đi theo thứ tự của tỷ số. Định nghĩa áp dụng cho mọi bậc tự do dương nhờ [cách xây dựng phân phối chi bình phương từ phân phối Gamma]({{ '/vi/writing/statistics/chi-distribution/#central-chi-square-distribution' | relative_url }}). Trong bài, đặt

$$
a=\frac{\nu_1}{2},\qquad b=\frac{\nu_2}{2},\qquad c=\frac{\nu_1}{\nu_2}.
$$

### Mật độ xác suất {#fisher-density}

Với $$a,b>0$$, hàm beta là $$B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$$. Ta sẽ dùng cả biểu diễn tích phân của hàm này khi tính hàm phân phối.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mật độ của phân phối Fisher)</p>

Nếu $$X\sim F_{\nu_1,\nu_2}$$, mật độ của $$X$$ trên $$(0,\infty)$$ là

$$
f_{\nu_1,\nu_2}(x)
=\frac{c^a}{B(a,b)}
 \frac{x^{a-1}}{(1+cx)^{a+b}}.
$$

Ngoài $$(0,\infty)$$ có thể đặt mật độ bằng $$0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$V=v>0$$. Khi đó $$U=cvX$$, nên đạo hàm của $$u=cvx$$ theo $$x$$ là $$cv$$. Dùng mật độ chi bình phương của $$U$$ và tính độc lập, ta được

$$
f_{X\mid V=v}(x)
=cv\,\frac{(cvx)^{a-1}e^{-cvx/2}}{2^a\Gamma(a)}
=\frac{c^av^ax^{a-1}e^{-cvx/2}}{2^a\Gamma(a)}.
$$

Nhân với mật độ của $$V$$ và tích phân theo $$v$$.

$$
\begin{aligned}
f_{\nu_1,\nu_2}(x)
&=\int_0^\infty f_{X\mid V=v}(x)\,
  \frac{v^{b-1}e^{-v/2}}{2^b\Gamma(b)}\,dv\\
&=\frac{c^ax^{a-1}}{2^{a+b}\Gamma(a)\Gamma(b)}
  \int_0^\infty v^{a+b-1}e^{-v(1+cx)/2}\,dv\\
&=\frac{c^ax^{a-1}}{2^{a+b}\Gamma(a)\Gamma(b)}
  \left(\frac{2}{1+cx}\right)^{a+b}\Gamma(a+b).
\end{aligned}
$$

Dòng cuối dùng phép thế $$t=v(1+cx)/2$$ trong [tích phân Gamma]({{ '/vi/writing/statistics/gamma-distribution/#the-gamma-function' | relative_url }}). Rút gọn các lũy thừa của $$2$$ rồi thay công thức của $$B(a,b)$$.

</details>

### Hình dạng, mode và điểm uốn {#fisher-density-shape}

Đặt $$L(x)=\log f_{\nu_1,\nu_2}(x)$$. Vì mật độ dương với $$x>0$$, đạo hàm của mật độ cùng dấu với

$$
L'(x)=\frac{a-1}{x}-\frac{(a+b)c}{1+cx}
=\frac{(a-1)-(b+1)cx}{x(1+cx)}.
$$

- Nếu $$0<\nu_1<2$$, mật độ giảm trên $$(0,\infty)$$ và tiến đến $$+\infty$$ khi $$x\downarrow0$$.
- Nếu $$\nu_1=2$$, mật độ cũng giảm và giới hạn khi $$x\downarrow0$$ bằng $$1$$. Khi mở rộng mật độ liên tục đến $$0$$, mode nằm ở biên $$0$$.
- Nếu $$\nu_1>2$$, mật độ tăng trước nghiệm của $$L'(x)=0$$ rồi giảm. Mode là $$x_{\mathrm{mode}}=\nu_2(\nu_1-2)/[\nu_1(\nu_2+2)]$$.

Để tìm điểm uốn, lấy thêm một đạo hàm rồi dùng $$f''/f=L''+(L')^2$$. Với $$z=cx$$, quy đồng mẫu số cho

$$
\begin{aligned}
L''(x)&=-\frac{a-1}{x^2}+\frac{(a+b)c^2}{(1+cx)^2},\\
x^2(1+cx)^2\,\frac{f''(x)}{f(x)}
&=-(a-1)(1+z)^2+(a+b)z^2+\big[(a-1)-(b+1)z\big]^2\\
&=(a-1)(a-2)-2(a-1)(b+2)z+(b+1)(b+2)z^2.
\end{aligned}
$$

Khi $$a\le1$$, đa thức ở dòng cuối dương với mọi $$z>0$$. Khi $$1<a\le2$$, nó âm với $$z>0$$ đủ nhỏ rồi đổi dấu đúng một lần. Khi $$a>2$$, nó có hai nghiệm dương, nên mật độ lần lượt lồi, lõm rồi lồi. Các điểm uốn là những giá trị dương trong công thức

$$
x_\pm=\frac{(a-1)(b+2)\pm\sqrt{(a-1)(b+2)(a+b)}}{c(b+1)(b+2)},
\qquad a>1.
$$

Khi $$x\to\infty$$, ta có $$x^{b+1}f_{\nu_1,\nu_2}(x)\to c^{-b}/B(a,b)$$. Do đó mật độ đuôi giảm theo lũy thừa với số mũ $$b+1=\nu_2/2+1$$. Đây là lý do bậc tự do ở mẫu số quyết định moment dương nào hữu hạn.

### Hàm phân phối, xác suất đuôi và phân vị {#fisher-cdf-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phép biến đổi Fisher–Beta)</p>

Nếu $$X\sim F_{\nu_1,\nu_2}$$ thì $$Y=cX/(1+cX)$$ có phân phối $$\operatorname{Beta}(a,b)$$. Ngược lại, nếu $$Y\sim\operatorname{Beta}(a,b)$$ thì $$X=Y/[c(1-Y)]$$ có phân phối $$F_{2a,2b}$$ với $$c=a/b$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Phép biến đổi tăng nghiêm ngặt từ $$(0,\infty)$$ lên $$(0,1)$$. Viết $$y=cx/(1+cx)$$, giải theo $$x$$ rồi lấy đạo hàm.

$$
x=\frac{y}{c(1-y)},\qquad
\frac{dx}{dy}=\frac{1}{c(1-y)^2},\qquad
1+cx=\frac{1}{1-y}.
$$

Thay vào công thức đổi biến của mật độ.

$$
\begin{aligned}
f_Y(y)
&=\frac{c^a}{B(a,b)}
  \left(\frac{y}{c(1-y)}\right)^{a-1}
  (1-y)^{a+b}\frac{1}{c(1-y)^2}\\
&=\frac{y^{a-1}(1-y)^{b-1}}{B(a,b)},\qquad 0<y<1.
\end{aligned}
$$

Đây là mật độ Beta. Tích phân mật độ bằng $$1$$ cũng cho $$B(a,b)=\int_0^1 u^{a-1}(1-u)^{b-1}\,du$$. Tính một–một của phép đổi biến cho chiều ngược lại.

</details>

Ký hiệu $$F_{\nu_1,\nu_2}(x)$$ là hàm phân phối và đặt $$z(x)=\nu_1x/(\nu_1x+\nu_2)$$ khi $$x\ge0$$. Dùng hàm beta không đầy đủ chuẩn hóa

$$
I_z(a,b)=\frac{1}{B(a,b)}\int_0^z u^{a-1}(1-u)^{b-1}\,du,
\qquad 0\le z\le1.
$$

Vì phép biến đổi tăng, $$\mathbb P(X\le x)=\mathbb P(Y\le z(x))$$. Với đuôi trên, thế $$u=1-w$$ trong tích phân từ $$z(x)$$ đến $$1$$. Do đó

$$
F_{\nu_1,\nu_2}(x)=I_{z(x)}(a,b),\qquad
\mathbb P(X>x)=I_{1-z(x)}(b,a),\qquad x\ge0.
$$

Với $$x<0$$, hàm phân phối bằng $$0$$. Nếu $$u_p$$ là phân vị mức $$p\in(0,1)$$ của $$\operatorname{Beta}(a,b)$$, phân vị tương ứng của Fisher là $$q_{\nu_1,\nu_2;p}=u_p/[c(1-u_p)]$$. Cũng có thể tìm trực tiếp bằng cách giải $$F_{\nu_1,\nu_2}(q)=p$$.

### Moment, kỳ vọng và phương sai {#fisher-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment lũy thừa của phân phối Fisher)</p>

Với $$X\sim F_{\nu_1,\nu_2}$$ và $$r\in\mathbb R$$, moment $$\mathbb E[X^r]$$ hữu hạn khi và chỉ khi $$-a<r<b$$. Trong khoảng này,

$$
\mathbb E[X^r]
=\left(\frac{\nu_2}{\nu_1}\right)^r
\frac{\Gamma(a+r)\Gamma(b-r)}{\Gamma(a)\Gamma(b)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Vì $$U,V$$ độc lập và các lũy thừa đều không âm, kỳ vọng tách thành

$$
\mathbb E[X^r]
=\left(\frac{\nu_2}{\nu_1}\right)^r\mathbb E[U^r]\,\mathbb E[V^{-r}].
$$

Trong tích phân của $$U^r$$, lũy thừa gần $$0$$ là $$u^{a+r-1}$$. Do đó tích phân hội tụ khi $$r>-a$$ và phép thế $$u=2t$$ cho $$\mathbb E[U^r]=2^r\Gamma(a+r)/\Gamma(a)$$. Tương tự, tích phân của $$V^{-r}$$ hội tụ khi $$r<b$$ và bằng $$2^{-r}\Gamma(b-r)/\Gamma(b)$$. Hai điều kiện phải cùng thỏa. Các lũy thừa của $$2$$ triệt tiêu trong tích.

</details>

Với số nguyên $$k\ge1$$ thỏa $$2k<\nu_2$$, lặp hệ thức $$\Gamma(s+1)=s\Gamma(s)$$ cho

$$
\mathbb E[X^k]
=\left(\frac{\nu_2}{\nu_1}\right)^k
\prod_{j=0}^{k-1}\frac{\nu_1+2j}{\nu_2-2(j+1)}.
$$

Lấy $$k=1$$ và $$k=2$$, rồi tính phương sai bằng hiệu giữa moment bậc hai và bình phương kỳ vọng.

$$
\begin{aligned}
\mathbb E[X]&=\frac{\nu_2}{\nu_2-2}
&&(\nu_2>2),\\
\mathbb E[X^2]&=\frac{\nu_2^2(\nu_1+2)}
 {\nu_1(\nu_2-2)(\nu_2-4)}
&&(\nu_2>4),\\
\operatorname{Var}(X)
&=\frac{\nu_2^2}{(\nu_2-2)^2}
 \left(\frac{(\nu_1+2)(\nu_2-2)}{\nu_1(\nu_2-4)}-1\right)\\
&=\frac{2\nu_2^2(\nu_1+\nu_2-2)}
        {\nu_1(\nu_2-2)^2(\nu_2-4)}
&&(\nu_2>4).
\end{aligned}
$$

Khi $$0<\nu_2\le2$$, kỳ vọng bằng $$+\infty$$ và phương sai không xác định. Khi $$2<\nu_2\le4$$, kỳ vọng hữu hạn nhưng phương sai vô hạn.

Đặt $$m_j=\mathbb E[X^j]$$ và $$s^2=m_2-m_1^2$$ khi phương sai hữu hạn. Khai triển $$(X-m_1)^3$$ và $$(X-m_1)^4$$ cho hệ số bất đối xứng $$\gamma_1$$ và độ nhọn dư $$\gamma_2$$.

$$
\begin{aligned}
\gamma_1
&=\frac{m_3-3m_1m_2+2m_1^3}{s^3}
=\frac{(2\nu_1+\nu_2-2)\sqrt{8(\nu_2-4)}}
 {(\nu_2-6)\sqrt{\nu_1(\nu_1+\nu_2-2)}}
 &&(\nu_2>6),\\
\gamma_2
&=\frac{m_4-4m_1m_3+6m_1^2m_2-3m_1^4}{s^4}-3\\
&=12\frac{\nu_1(5\nu_2-22)(\nu_1+\nu_2-2)+(\nu_2-4)(\nu_2-2)^2}
 {\nu_1(\nu_2-6)(\nu_2-8)(\nu_1+\nu_2-2)}
 &&(\nu_2>8).
\end{aligned}
$$

Dạng theo hai bậc tự do thu được bằng cách thế công thức moment nguyên. Độ nhọn là $$3+\gamma_2$$. Vì mật độ chỉ giảm theo lũy thừa ở đuôi phải, $$\mathbb E[e^{tX}]=+\infty$$ với mọi $$t>0$$, mặc dù kỳ vọng này hữu hạn với $$t\le0$$. Do đó hàm sinh moment không hữu hạn trên một lân cận của $$0$$.

### Phân phối liên quan và các trường hợp đặc biệt {#fisher-related-distributions}

**Nghịch đảo.** Nếu $$X\sim F_{\nu_1,\nu_2}$$ thì $$1/X\sim F_{\nu_2,\nu_1}$$, vì lấy nghịch đảo hoán đổi hai biến chi bình phương đã chuẩn hóa. Do mật độ liên tục, hệ thức phân vị là

$$
q_{\nu_1,\nu_2;p}=\frac{1}{q_{\nu_2,\nu_1;1-p}},
\qquad 0<p<1.
$$

**Bình phương của t-Student.** Nếu $$T_\nu=Z/\sqrt{V/\nu}$$ với $$Z\sim\mathcal N(0,1)$$ độc lập với $$V\sim\chi_\nu^2$$, thì $$Z^2\sim\chi_1^2$$ và $$T_\nu^2\sim F_{1,\nu}$$. Vì $$\{T_\nu^2>x\}=\{\lvert T_\nu\rvert>\sqrt x\}$$ với $$x>0$$, kiểm định $$t$$ hai phía có thể viết thành kiểm định $$F$$ đuôi phải với một bậc tự do ở tử số. Xem [bài về t-Student]({{ '/vi/writing/statistics/student-t-distribution/#student-t-definition' | relative_url }}).

**Beta prime.** Biến $$Y=cX$$ có mật độ $$y^{a-1}/[B(a,b)(1+y)^{a+b}]$$ với $$y>0$$, do $$f_Y(y)=f_X(y/c)/c$$. Đây là mật độ beta prime với tham số $$a,b$$. Nếu hai bậc tự do bằng nhau, $$c=1$$ nên phân phối Fisher cũng chính là beta prime với hai tham số bằng nhau.

**Hai bậc tự do ở tử số.** Khi $$\nu_1=2$$, ta có $$a=1$$ và $$B(1,b)=1/b$$, nên công thức xác suất đuôi rút gọn thành

$$
\mathbb P(X>x)=(1+2x/\nu_2)^{-\nu_2/2},\qquad x\ge0.
$$

Với $$\nu_2=2$$, ta được $$F_{2,2}(x)=x/(1+x)$$. Phân phối này cũng là phân phối của tỷ số hai biến mũ độc lập cùng tốc độ, vì $$\chi_2^2$$ có phân phối mũ với tốc độ $$1/2$$ và hệ số chuẩn hóa ở hai vế triệt tiêu nhau.

**Giới hạn khi bậc tự do mẫu số tăng.** Với $$\nu_1$$ cố định, kỳ vọng của $$V/\nu_2$$ bằng $$1$$ và phương sai bằng $$2/\nu_2$$. Từ bất đẳng thức Chebyshev, $$V/\nu_2\to1$$ theo xác suất. Định lý Slutsky cho $$X\xrightarrow{d}U/\nu_1$$ khi $$\nu_2\to\infty$$. Nếu cả $$\nu_1$$ và $$\nu_2$$ cùng tăng đến vô hạn, hai biến đã chuẩn hóa cùng hội tụ theo xác suất về $$1$$, nên $$X\to1$$ theo xác suất.

## Phân phối Fisher lệch tâm {#noncentral-fisher-distribution}

### Định nghĩa {#noncentral-fisher-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối Fisher lệch tâm)</p>

Cho $$\nu_1,\nu_2>0$$, $$\lambda\ge0$$ và hai biến độc lập $$U\sim\chi_{\nu_1}^2(\lambda)$$, $$V\sim\chi_{\nu_2}^2$$. Khi đó

$$
X=\frac{U/\nu_1}{V/\nu_2}
$$

có **phân phối Fisher lệch tâm**, ký hiệu $$X\sim F_{\nu_1,\nu_2}(\lambda)$$. Hai số bậc tự do thuộc về tử số và mẫu số theo thứ tự này. Tham số lệch tâm $$\lambda$$ thuộc về biến chi bình phương ở tử số.

</div>

Khi $$\nu_1$$ nguyên dương, có thể viết $$U=\sum_{i=1}^{\nu_1}(Z_i+\eta_i)^2$$ với các $$Z_i$$ chuẩn tắc độc lập và $$\lambda=\sum_{i=1}^{\nu_1}\eta_i^2$$. Với $$\lambda=0$$, phân phối rút về $$F_{\nu_1,\nu_2}$$ trung tâm. Đặc biệt, nếu $$T\sim t_\nu(\delta)$$ thì $$T^2\sim F_{1,\nu}(\delta^2)$$ vì tử số bình phương là $$(Z+\delta)^2\sim\chi_1^2(\delta^2)$$.

### Hỗn hợp Poisson, mật độ và xác suất đuôi {#noncentral-fisher-poisson-mixture}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Biểu diễn hỗn hợp Poisson của phân phối Fisher lệch tâm)</p>

Đặt $$J\sim\operatorname{Pois}(\lambda/2)$$. Có thể xây dựng $$X\sim F_{\nu_1,\nu_2}(\lambda)$$ sao cho, với mỗi $$j$$ được lấy từ phân phối của $$J$$,

$$
\left.
\frac{\nu_1}{\nu_1+2j}\,X
\ \right|\ (J=j)
\ \sim\ F_{\nu_1+2j,\nu_2}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Dùng [hỗn hợp Poisson của chi bình phương lệch tâm]({{ '/vi/writing/statistics/chi-distribution/#poisson-mixture' | relative_url }}). Sau khi lấy $$J=j$$, rút $$U$$ theo $$\chi_{\nu_1+2j}^2$$ và rút $$V\sim\chi_{\nu_2}^2$$ độc lập với cả cặp $$(J,U)$$. Khi lấy trung bình theo $$J$$, biến $$U$$ có đúng phân phối chi bình phương lệch tâm cần dùng. Trong mỗi thành phần, chuẩn hóa $$U$$ theo bậc tự do của thành phần rồi viết lại tỷ số.

$$
X=\frac{U/\nu_1}{V/\nu_2}
=\frac{\nu_1+2j}{\nu_1}
  \frac{U/(\nu_1+2j)}{V/\nu_2}.
$$

Tỷ số cuối có phân phối $$F_{\nu_1+2j,\nu_2}$$ khi biết $$J=j$$. Hệ số đứng trước xuất hiện vì định nghĩa $$X$$ chia tử số cho $$\nu_1$$ cố định trong mọi thành phần.

</details>

Đặt $$k_j=(\nu_1+2j)/\nu_1$$ và $$w_j=\mathbb P(J=j)$$. Khi $$\lambda>0$$, $$w_j=e^{-\lambda/2}(\lambda/2)^j/j!$$. Với $$\lambda=0$$, $$w_0=1$$ và các trọng số còn lại bằng $$0$$. Ký hiệu $$G_\lambda,g_\lambda$$ lần lượt là hàm phân phối và mật độ của $$X$$, khi giữ nguyên hai bậc tự do. Lấy tổng theo $$J$$, với $$x>0$$,

$$
\begin{aligned}
G_\lambda(x)&=\sum_{j=0}^\infty w_j F_{\nu_1+2j,\nu_2}(x/k_j),\\
g_\lambda(x)&=\sum_{j=0}^\infty \frac{w_j}{k_j} f_{\nu_1+2j,\nu_2}(x/k_j).
\end{aligned}
$$

Để tính bằng hàm beta, xét đối số của mỗi thành phần sau khi đã chia $$x$$ cho $$k_j$$.

$$
\frac{(\nu_1+2j)(x/k_j)}{(\nu_1+2j)(x/k_j)+\nu_2}
=\frac{\nu_1x}{\nu_1x+\nu_2}=z(x).
$$

Như vậy, đối số $$z(x)$$ giữ nguyên trong tất cả các thành phần, còn tham số ở tử số đổi từ $$a$$ thành $$a+j$$. Dùng hàm beta không đầy đủ cho xác suất và nhân mật độ Beta với $$z'(x)=c/(1+cx)^2$$, ta được

$$
\begin{aligned}
G_\lambda(x)&=\sum_{j=0}^\infty w_j I_{z(x)}(a+j,b),\\
\mathbb P(X>x)&=\sum_{j=0}^\infty w_j I_{1-z(x)}(b,a+j),\\
g_\lambda(x)&=\frac{c}{(1+cx)^2}
 \sum_{j=0}^\infty w_j\frac{z(x)^{a+j-1}[1-z(x)]^{b-1}}{B(a+j,b)}.
\end{aligned}
$$

Nếu tính xác suất bằng tổng hữu hạn đến $$j=M$$, sai số tuyệt đối không quá $$\mathbb P(J>M)$$, vì mỗi số hạng xác suất có hệ số beta nằm trong $$[0,1]$$. Để mô phỏng, có thể rút $$J$$, rút một biến Fisher trung tâm với bậc tự do $$\nu_1+2J,\nu_2$$, rồi nhân kết quả với $$k_J$$.

**Ví dụ.** Với $$X\sim F_{5,10}(4)$$, lấy $$J\sim\operatorname{Pois}(2)$$. Tại $$x=2$$, ta có $$z(2)=1/2$$. Dùng các số hạng từ $$j=0$$ đến $$15$$ trong tổng $$G_4(2)$$ cho $$\mathbb P(X\le2)\approx0.5764$$. Phần trọng số bị bỏ qua nhỏ hơn $$5\times10^{-10}$$.

### Moment, kỳ vọng và phương sai {#noncentral-fisher-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment lũy thừa của phân phối Fisher lệch tâm)</p>

Với $$X\sim F_{\nu_1,\nu_2}(\lambda)$$, moment $$\mathbb E[X^r]$$ hữu hạn khi và chỉ khi $$-a<r<b$$. Trong khoảng này,

$$
\mathbb E[X^r]
=\left(\frac{\nu_2}{\nu_1}\right)^r
  \frac{\Gamma(b-r)}{\Gamma(b)}
  \sum_{j=0}^\infty w_j\,\frac{\Gamma(a+j+r)}{\Gamma(a+j)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khi $$J=j$$, ta có $$U\sim\chi_{\nu_1+2j}^2$$, nên $$\mathbb E[U^r\mid J=j]=2^r\Gamma(a+j+r)/\Gamma(a+j)$$ nếu $$r>-(a+j)$$. Thành phần $$j=0$$ có trọng số dương và đặt ra điều kiện $$r>-a$$. Khi điều kiện này thỏa, tỷ số Gamma tăng hoặc giảm theo bậc $$j^r$$ khi $$j\to\infty$$, theo công thức Stirling. Trọng số Poisson giảm đủ nhanh để tổng hội tụ. Mặt khác, $$\mathbb E[V^{-r}]=2^{-r}\Gamma(b-r)/\Gamma(b)$$ khi $$r<b$$ và vô hạn khi $$r\ge b$$. Nhân hai kỳ vọng và hệ số $$(\nu_2/\nu_1)^r$$ để được kết quả.

</details>

Để tính hai moment đầu, dùng $$\mathbb E[U]=\nu_1+\lambda$$ và $$\operatorname{Var}(U)=2(\nu_1+2\lambda)$$ của chi bình phương lệch tâm. Đặt $$A=\nu_1+\lambda$$ và $$D=\nu_1+2\lambda$$. Khi đó $$\mathbb E[U^2]=A^2+2D$$. Do $$U$$ và $$V$$ độc lập,

$$
\begin{aligned}
\mathbb E[X]
&=\frac{\nu_2}{\nu_1}\frac{A}{\nu_2-2}
&&(\nu_2>2),\\
\mathbb E[X^2]
&=\left(\frac{\nu_2}{\nu_1}\right)^2
\frac{A^2+2D}{(\nu_2-2)(\nu_2-4)}
&&(\nu_2>4),\\
\operatorname{Var}(X)
&=\left(\frac{\nu_2}{\nu_1}\right)^2
  \left[\frac{A^2+2D}{(\nu_2-2)(\nu_2-4)}
        -\frac{A^2}{(\nu_2-2)^2}\right]\\
&=\left(\frac{\nu_2}{\nu_1}\right)^2
  \frac{2[A^2+(\nu_2-2)D]}{(\nu_2-2)^2(\nu_2-4)}
&&(\nu_2>4).
\end{aligned}
$$

Với $$0<\nu_2\le2$$, kỳ vọng bằng $$+\infty$$ và phương sai không xác định. Với $$2<\nu_2\le4$$, phương sai vô hạn. Hỗn hợp luôn chứa thành phần trung tâm $$j=0$$ với trọng số dương. Vì hàm sinh moment của thành phần này phân kỳ tại mọi $$t>0$$, hàm sinh moment của Fisher lệch tâm cũng phân kỳ tại các giá trị đó.

### Vai trò của tham số lệch tâm {#noncentral-fisher-stochastic-order}

Với $$\lambda_2\ge\lambda_1$$, lấy $$J_1\sim\operatorname{Pois}(\lambda_1/2)$$ và $$K\sim\operatorname{Pois}((\lambda_2-\lambda_1)/2)$$ độc lập. Khi đó $$J_2=J_1+K$$ có phân phối $$\operatorname{Pois}(\lambda_2/2)$$. Có thể xây dựng hai tử số từ cùng biến $$U_0\sim\chi_{\nu_1}^2$$ bằng cách cộng lần lượt $$J_1$$ và $$J_2$$ số hạng trong cùng một dãy các biến $$\chi_2^2$$ độc lập. Chọn dãy này và $$U_0$$ độc lập với nhau và với $$(J_1,K)$$. Điều này dùng tính cộng của các biến chi bình phương độc lập. Nếu dùng chung biến $$V$$, tỷ số ứng với $$\lambda_2$$ luôn lớn hơn hoặc bằng tỷ số ứng với $$\lambda_1$$ a.s. Vì vậy,

$$
G_{\lambda_2}(x)\le G_{\lambda_1}(x),\qquad x\in\mathbb R.
$$

Với ngưỡng bác bỏ cố định ở đuôi phải, tăng $$\lambda$$ làm xác suất bác bỏ tăng hoặc giữ nguyên.

## Ứng dụng trong thống kê {#fisher-applications}

### Tỷ số phương sai của hai mẫu chuẩn {#fisher-variance-ratio}

Cho hai mẫu chuẩn độc lập có kích thước $$n_1,n_2\ge2$$, phương sai tổng thể $$\sigma_1^2,\sigma_2^2>0$$ và phương sai mẫu $$S_1^2,S_2^2$$ tính với mẫu số $$n_i-1$$. Đặt $$\nu_i=n_i-1$$. Từ phân phối của phương sai mẫu chuẩn,

$$
U=\frac{\nu_1 S_1^2}{\sigma_1^2}\sim\chi_{\nu_1}^2,\qquad
V=\frac{\nu_2 S_2^2}{\sigma_2^2}\sim\chi_{\nu_2}^2,\qquad
\frac{U/\nu_1}{V/\nu_2}=\frac{S_1^2/S_2^2}{\sigma_1^2/\sigma_2^2}
\sim F_{\nu_1,\nu_2}.
$$

Đặt $$R=S_1^2/S_2^2$$ và $$\theta=\sigma_1^2/\sigma_2^2$$. Dưới giả thuyết $$H_0\colon\theta=1$$, thống kê $$R$$ có phân phối Fisher trung tâm. Với $$H_1\colon\theta>1$$, dùng xác suất đuôi phải tại giá trị quan sát của $$R$$. Để lập khoảng tin cậy hai phía mức $$1-\alpha$$ cho $$\theta$$, đặt $$q_L=q_{\nu_1,\nu_2;\alpha/2}$$ và $$q_U=q_{\nu_1,\nu_2;1-\alpha/2}$$. Vì $$R,\theta,q_L,q_U$$ đều dương,

$$
1-\alpha
=\mathbb P\!\left(q_L\le\frac{R}{\theta}\le q_U\right)
=\mathbb P\!\left(\frac{R}{q_U}\le\theta\le\frac{R}{q_L}\right).
$$

**Ví dụ.** Với $$n_1=8$$, $$n_2=10$$, $$S_1^2=9$$ và $$S_2^2=4$$, tỷ số quan sát là $$2.25$$. Với $$X\sim F_{7,9}$$, giá trị $$p$$ cho kiểm định đuôi phải là $$\mathbb P(X>2.25)\approx0.1278$$.

### ANOVA một yếu tố và công suất kiểm định {#fisher-anova-power}

Xét $$k\ge2$$ nhóm độc lập. Trong nhóm $$i$$, các quan sát $$X_{ij}$$ độc lập, cùng có phân phối $$\mathcal N(\mu_i,\sigma^2)$$ với $$\sigma^2>0$$ chung cho các nhóm và $$j=1,\ldots,n_i$$. Đặt $$N=\sum_i n_i>k$$. Gọi $$\bar X_i$$ là trung bình mẫu nhóm $$i$$, $$\bar X=\sum_i n_i\bar X_i/N$$ là trung bình mẫu chung và $$\mu_*=\sum_i n_i\mu_i/N$$ là trung bình tổng thể có trọng số theo kích thước nhóm. Hai tổng bình phương là

$$
SS_{\mathrm{B}}=\sum_{i=1}^k n_i(\bar X_i-\bar X)^2,\qquad
SS_{\mathrm{W}}=\sum_{i=1}^k\sum_{j=1}^{n_i}(X_{ij}-\bar X_i)^2.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của thống kê Fisher trong ANOVA một yếu tố)</p>

Trong mô hình trên,

$$
F_{\mathrm{ANOVA}}=\frac{SS_{\mathrm{B}}/(k-1)}{SS_{\mathrm{W}}/(N-k)}
\ \sim\ F_{k-1,N-k}(\lambda),
\qquad
\lambda=\frac{1}{\sigma^2}\sum_{i=1}^k n_i(\mu_i-\mu_*)^2.
$$

Dưới giả thuyết $$H_0\colon\mu_1=\cdots=\mu_k$$, ta có $$\lambda=0$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Gộp các quan sát đã chia cho $$\sigma$$ thành vector $$\boldsymbol Y\in\mathbb R^N$$. Vector này có ma trận hiệp phương sai $$I_N$$. Gọi $$\mathcal G$$ là không gian con gồm các vector hằng trong từng nhóm, có số chiều $$k$$. Không gian $$\mathcal C$$ gồm các vector hằng trên toàn bộ $$N$$ quan sát có số chiều $$1$$ và nằm trong $$\mathcal G$$.

Chiếu $$\boldsymbol Y$$ lên $$\mathcal G$$ thay mỗi quan sát bằng trung bình nhóm đã chia cho $$\sigma$$. Chiếu lên $$\mathcal C$$ thay mỗi quan sát bằng trung bình chung đã chia cho $$\sigma$$. Vì thế, $$SS_{\mathrm{B}}/\sigma^2$$ là bình phương độ dài của hình chiếu lên $$\mathcal G\cap\mathcal C^\perp$$, còn $$SS_{\mathrm{W}}/\sigma^2$$ tương ứng với hình chiếu lên $$\mathcal G^\perp$$. Số chiều của hai không gian này lần lượt là $$k-1$$ và $$N-k$$.

Chọn cơ sở trực chuẩn thích nghi với hai không gian trực giao đó. Trong cơ sở này, các tọa độ của $$\boldsymbol Y$$ là các biến chuẩn độc lập có phương sai $$1$$, vì hiệp phương sai vẫn là $$I_N$$. Kỳ vọng của $$\boldsymbol Y$$ thuộc $$\mathcal G$$, nên hình chiếu của kỳ vọng lên $$\mathcal G^\perp$$ bằng $$\boldsymbol 0$$. Trong $$\mathcal G\cap\mathcal C^\perp$$, hình chiếu của kỳ vọng có giá trị $$(\mu_i-\mu_*)/\sigma$$ lặp lại $$n_i$$ lần ở nhóm $$i$$. Bình phương độ dài của vector này bằng $$\lambda$$. Do đó,

$$
\frac{SS_{\mathrm{B}}}{\sigma^2}\sim\chi_{k-1}^2(\lambda),\qquad
\frac{SS_{\mathrm{W}}}{\sigma^2}\sim\chi_{N-k}^2.
$$

Hai tổng bình phương độc lập vì được tính từ hai nhóm tọa độ độc lập. Lấy tỷ số sau khi chia từng tổng cho số bậc tự do tương ứng cho kết quả. Dưới $$H_0$$, mọi hiệu $$\mu_i-\mu_*$$ bằng $$0$$.

</details>

Với mức ý nghĩa $$\alpha$$, ngưỡng bác bỏ là phân vị $$q_{k-1,N-k;1-\alpha}$$ của phân phối trung tâm. Tại một phương án đối cụ thể với các trung bình nhóm và phương sai đã cho, công suất bằng

$$
\mathbb P_\lambda\!\left(F_{\mathrm{ANOVA}}>q_{k-1,N-k;1-\alpha}\right)
=1-G_\lambda\!\left(q_{k-1,N-k;1-\alpha}\right),
$$

trong đó $$G_\lambda$$ là hàm phân phối Fisher lệch tâm với bậc tự do $$k-1,N-k$$.

**Ví dụ.** Ba nhóm có cùng kích thước $$5$$, phương sai chung $$1$$ và các trung bình thật lần lượt là $$-\sqrt{3/5}$$, $$0$$, $$\sqrt{3/5}$$. Khi đó $$\mu_*=0$$, $$\lambda=5(3/5+0+3/5)=6$$ và hai bậc tự do là $$2,12$$. Với $$\alpha=0.05$$, ngưỡng trung tâm là $$q_{2,12;0.95}\approx3.8853$$. Tính xác suất vượt ngưỡng theo $$F_{2,12}(6)$$ cho công suất xấp xỉ $$0.4745$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- NIST/SEMATECH. [*F Distribution*](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3665.htm) and [*The ANOVA Table and Tests of Hypotheses About Means*](https://www.itl.nist.gov/div898/handbook/prc/section4/prc433.htm). e-Handbook of Statistical Methods.
