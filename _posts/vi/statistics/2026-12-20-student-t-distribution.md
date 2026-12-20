---
title: "Phân phối t-Student và t-Student lệch tâm"
slug: student-t-distribution
topics: [statistics]
order: 60
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Khi lấy mẫu từ một tổng thể chuẩn có độ lệch chuẩn $$\sigma$$ chưa biết, ta có thể thay $$\sigma$$ bằng độ lệch chuẩn mẫu $$S$$ để chuẩn hóa trung bình mẫu. Vì $$S$$ thay đổi theo mẫu, tỷ số thu được có phân phối khác với phân phối chuẩn tắc. Nếu chuẩn hóa quanh trung bình thật, tỷ số có phân phối $$t$$-Student. Nếu chuẩn hóa quanh một giá trị giả thuyết khác trung bình thật, tỷ số có phân phối $$t$$-Student lệch tâm. Hai trường hợp này lần lượt cho ta ngưỡng bác bỏ và xác suất bác bỏ dưới một phương án đối cụ thể.

## Phân phối t-Student {#student-t-distribution}

### Định nghĩa và cách biểu diễn {#student-t-definition}

Ký hiệu $$\phi$$ và $$\Phi$$ lần lượt là mật độ và hàm phân phối của chuẩn tắc. Số bậc tự do được ký hiệu là $$\nu$$. Trong bài này, $$V$$ có [phân phối chi bình phương]({{ '/vi/writing/statistics/chi-distribution/#central-chi-square-distribution' | relative_url }}) với $$\nu$$ bậc tự do, còn $$g_\nu$$ là mật độ của $$V$$.

$$
g_\nu(v)=\frac{v^{\nu/2-1}e^{-v/2}}{2^{\nu/2}\Gamma(\nu/2)},
\qquad v>0.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối t-Student)</p>

Cho $$\nu>0$$ và hai biến độc lập $$Z\sim\mathcal N(0,1)$$, $$V\sim\chi_\nu^2$$. Khi đó biến

$$
T_\nu=\frac{Z}{\sqrt{V/\nu}}
$$

có **phân phối $$t$$-Student với $$\nu$$ bậc tự do**, ký hiệu $$T_\nu\sim t_\nu$$.

</div>

Tên Student là bút danh của William Sealy Gosset. Định nghĩa áp dụng cho mọi $$\nu>0$$. Trong mẫu chuẩn có kích thước $$n$$, bậc tự do thường là $$\nu=n-1$$ vì các độ lệch khỏi trung bình mẫu có tổng bằng $$0$$.

### Mật độ và hình dạng {#student-t-density}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mật độ của phân phối t-Student)</p>

Nếu $$T_\nu\sim t_\nu$$ thì mật độ $$f_\nu$$ của $$T_\nu$$ là

$$
f_\nu(x)=
\frac{\Gamma((\nu+1)/2)}{\sqrt{\nu\pi}\,\Gamma(\nu/2)}
\left(1+\frac{x^2}{\nu}\right)^{-(\nu+1)/2},
\qquad x\in\mathbb R.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Khi biết $$V=v>0$$, biến $$T_\nu$$ bằng $$Z$$ nhân với hằng số $$\sqrt{\nu/v}$$. Công thức đổi biến $$z=x\sqrt{v/\nu}$$ cho mật độ có điều kiện

$$
f_{T_\nu\mid V=v}(x)
=\sqrt{\frac v\nu}\,\phi\!\left(x\sqrt{\frac v\nu}\right)
=\sqrt{\frac{v}{2\pi\nu}}\,e^{-vx^2/(2\nu)}.
$$

Nhân mật độ có điều kiện với $$g_\nu(v)$$ rồi tích phân theo $$v$$.

$$
\begin{aligned}
f_\nu(x)
&=\int_0^\infty f_{T_\nu\mid V=v}(x)\,g_\nu(v)\,dv\\
&=\frac{1}{2^{(\nu+1)/2}\sqrt{\pi\nu}\,\Gamma(\nu/2)}
  \int_0^\infty v^{(\nu+1)/2-1}
  \exp\!\left[-\frac{1+x^2/\nu}{2}v\right]\,dv.
\end{aligned}
$$

Với $$a,b>0$$, phép thế $$u=bv$$ trong định nghĩa [hàm Gamma]({{ '/vi/writing/statistics/gamma-distribution/#the-gamma-function' | relative_url }}) cho

$$
\int_0^\infty v^{a-1}e^{-bv}\,dv=b^{-a}\Gamma(a).
$$

Lấy $$a=(\nu+1)/2$$ và $$b=(1+x^2/\nu)/2$$, rồi rút gọn các lũy thừa của $$2$$ để được công thức mật độ.

</details>

Vì $$f_\nu(-x)=f_\nu(x)$$ và mật độ dương trên toàn trục số, trung vị duy nhất là $$0$$. Để tìm mode và các điểm uốn, đặt $$L(x)=\log f_\nu(x)$$.

$$
\begin{aligned}
L'(x)&=-\frac{(\nu+1)x}{\nu+x^2},\\
L''(x)&=-\frac{(\nu+1)(\nu-x^2)}{(\nu+x^2)^2},\\
\frac{f_\nu''(x)}{f_\nu(x)}
&=L''(x)+[L'(x)]^2
=\frac{(\nu+1)\bigl((\nu+2)x^2-\nu\bigr)}{(\nu+x^2)^2}.
\end{aligned}
$$

Từ dấu của $$L'(x)$$, mật độ tăng khi $$x<0$$ và giảm khi $$x>0$$, nên mode là $$0$$. Đạo hàm bậc hai đổi dấu tại $$x=\pm\sqrt{\nu/(\nu+2)}$$. Mật độ lõm giữa hai điểm uốn và lồi ở bên ngoài.

Đặt $$c_\nu=\Gamma((\nu+1)/2)/(\sqrt{\nu\pi}\,\Gamma(\nu/2))$$. Khi $$\lvert x\rvert\to\infty$$,

$$
\lvert x\rvert^{\nu+1}f_\nu(x)
=c_\nu\left(\frac{x^2}{1+x^2/\nu}\right)^{(\nu+1)/2}
\longrightarrow c_\nu\nu^{(\nu+1)/2}.
$$

Mật độ giảm theo lũy thừa nên đuôi nặng hơn chuẩn tắc, có mật độ giảm theo $$e^{-x^2/2}$$. Từ cách biểu diễn tỷ số, điều này có thể xảy ra khi $$V$$ gần $$0$$, làm mẫu số nhỏ và khuếch đại độ lớn của $$Z$$.

### Hàm phân phối và phân vị {#student-t-cdf-and-quantiles}

Ký hiệu $$F_\nu(x)=\mathbb P(T_\nu\le x)$$. Nhờ đối xứng, $$F_\nu(-x)=1-F_\nu(x)$$. Để tính xác suất đuôi cho $$x\ge0$$, xét **hàm beta không đầy đủ chuẩn hóa**. Với $$a,b>0$$ và $$0\le z\le1$$, đặt

$$
I_z(a,b)=\frac{\displaystyle\int_0^z u^{a-1}(1-u)^{b-1}\,du}
{\displaystyle\int_0^1 u^{a-1}(1-u)^{b-1}\,du}.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Xác suất đuôi của phân phối t-Student)</p>

Với $$x\ge0$$,

$$
1-F_\nu(x)
=\frac12I_{\nu/(\nu+x^2)}\!\left(\frac{\nu}{2},\frac12\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Trong tích phân $$\int_x^\infty f_\nu(t)\,dt$$ với $$x\ge0$$, đặt $$u=\nu/(\nu+t^2)$$. Khi $$t>0$$,

$$
1+\frac{t^2}{\nu}=\frac1u,\qquad
t=\sqrt{\nu}\sqrt{\frac{1-u}{u}},\qquad
dt=-\frac{\sqrt{\nu}}{2u^{3/2}\sqrt{1-u}}\,du.
$$

Khi $$t$$ tăng từ $$x$$ đến $$+\infty$$, biến $$u$$ giảm từ $$z=\nu/(\nu+x^2)$$ về $$0$$. Đổi thứ tự hai cận cho

$$
1-F_\nu(x)
=\frac{c_\nu\sqrt{\nu}}{2}
\int_0^z u^{\nu/2-1}(1-u)^{-1/2}\,du.
$$

Tại $$x=0$$, đối xứng cho $$1-F_\nu(0)=1/2$$ và cận $$z=1$$. Lấy tỷ số giữa hai xác suất đuôi để triệt tiêu hằng số, thu được biểu thức theo $$I_z$$.

</details>

Vì $$f_\nu(x)>0$$, với mỗi $$p\in(0,1)$$ có một phân vị $$q_{\nu,p}$$ duy nhất thỏa $$F_\nu(q_{\nu,p})=p$$. Tính đối xứng cho $$q_{\nu,1-p}=-q_{\nu,p}$$, nên khoảng từ $$-q_{\nu,1-\alpha/2}$$ đến $$q_{\nu,1-\alpha/2}$$ chứa xác suất $$1-\alpha$$.

### Điều kiện tồn tại moment {#student-t-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment tuyệt đối của phân phối t-Student)</p>

Với $$q\ge0$$, moment $$\mathbb E[\lvert T_\nu\rvert^q]$$ hữu hạn khi và chỉ khi $$q<\nu$$. Khi đó

$$
\mathbb E[\lvert T_\nu\rvert^q]
=\frac{\nu^{q/2}\Gamma((q+1)/2)\,\Gamma((\nu-q)/2)}
       {\sqrt{\pi}\,\Gamma(\nu/2)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Do $$Z$$ và $$V$$ độc lập, ta có thể tách kỳ vọng của tích không âm.

$$
\mathbb E[\lvert T_\nu\rvert^q]
=\nu^{q/2}\mathbb E[\lvert Z\rvert^q]\,\mathbb E[V^{-q/2}].
$$

Tính moment của tử số bằng đối xứng của mật độ chuẩn và phép thế $$u=z^2/2$$.

$$
\begin{aligned}
\mathbb E[\lvert Z\rvert^q]
&=\frac{2}{\sqrt{2\pi}}\int_0^\infty z^q e^{-z^2/2}\,dz\\
&=\frac{2^{q/2}}{\sqrt{\pi}}\int_0^\infty
u^{(q+1)/2-1}e^{-u}\,du\\
&=\frac{2^{q/2}\Gamma((q+1)/2)}{\sqrt{\pi}}.
\end{aligned}
$$

Với mẫu số, nhân $$v^{-q/2}$$ vào mật độ chi bình phương.

$$
\mathbb E[V^{-q/2}]
=\frac{1}{2^{\nu/2}\Gamma(\nu/2)}
\int_0^\infty v^{(\nu-q)/2-1}e^{-v/2}\,dv.
$$

Nhân tử mũ bảo đảm tích phân hội tụ ở $$+\infty$$. Gần $$0$$, tích phân hội tụ đúng khi số mũ của $$v$$ lớn hơn $$-1$$, tức là $$q<\nu$$. Trong trường hợp đó, thế $$v=2u$$ cho

$$
\mathbb E[V^{-q/2}]
=2^{-q/2}\frac{\Gamma((\nu-q)/2)}{\Gamma(\nu/2)}.
$$

Thay hai moment vào tích ban đầu để được kết quả.

</details>

**Kỳ vọng và phương sai.** Khi $$\nu>1$$, tính khả tích và đối xứng cho $$\mathbb E[T_\nu]=0$$. Khi $$0<\nu\le1$$, hai phần dương và âm đều có kỳ vọng vô hạn nên kỳ vọng của $$T_\nu$$ không xác định. Với $$\nu>2$$, dùng $$\Gamma(a+1)=a\Gamma(a)$$ cho

$$
\operatorname{Var}(T_\nu)=\mathbb E[T_\nu^2]
=\frac{\nu}{2}\frac{\Gamma((\nu-2)/2)}{\Gamma(\nu/2)}
=\frac{\nu}{\nu-2}.
$$

Khi $$1<\nu\le2$$, kỳ vọng bằng $$0$$ nhưng phương sai vô hạn. Khi $$0<\nu\le1$$, phương sai không xác định vì kỳ vọng không xác định.

**Moment bậc cao.** Với $$k\ge1$$ nguyên và $$2k<\nu$$, áp dụng hệ thức truy hồi Gamma $$k$$ lần cho mỗi tỷ số Gamma trong moment bậc $$2k$$.

$$
\begin{aligned}
\frac{\Gamma(k+1/2)}{\Gamma(1/2)}
&=2^{-k}\prod_{j=1}^k (2j-1),\\
\frac{\Gamma(\nu/2-k)}{\Gamma(\nu/2)}
&=\frac{2^k}{\prod_{j=1}^k(\nu-2j)},\\
\mathbb E[T_\nu^{2k}]
&=\nu^k\prod_{j=1}^k\frac{2j-1}{\nu-2j}.
\end{aligned}
$$

Moment bậc lẻ bằng $$0$$ nếu bậc nhỏ hơn $$\nu$$. Nếu bậc lẻ lớn hơn hoặc bằng $$\nu$$, hai phần dương và âm đều có kỳ vọng vô hạn. Với $$\nu>3$$, hệ số bất đối xứng bằng $$0$$. Với $$\nu>4$$, lấy moment bậc bốn chia cho bình phương phương sai rồi trừ $$3$$ để được độ nhọn dư.

$$
\frac{\mathbb E[T_\nu^4]}{\operatorname{Var}(T_\nu)^2}-3
=\frac{3\nu^2}{(\nu-2)(\nu-4)}
  \frac{(\nu-2)^2}{\nu^2}-3
=\frac{6}{\nu-4}.
$$

### Trường hợp Cauchy và giới hạn chuẩn {#student-t-special-cases-and-limit}

Khi $$\nu=1$$, thay $$\Gamma(1)=1$$ và $$\Gamma(1/2)=\sqrt\pi$$ vào mật độ để được $$f_1(x)=1/(\pi(1+x^2))$$. Đây là mật độ Cauchy chuẩn, có hàm phân phối $$F_1(x)=1/2+\arctan(x)/\pi$$.

Ở đầu kia, khi $$\nu\to\infty$$, $$T_\nu$$ hội tụ theo phân phối về $$\mathcal N(0,1)$$. Thật vậy, với $$V_\nu\sim\chi_\nu^2$$, ta có $$\mathbb E[V_\nu/\nu]=1$$ và $$\operatorname{Var}(V_\nu/\nu)=2/\nu$$. Với mọi $$\varepsilon>0$$, bất đẳng thức Chebyshev cho

$$
\mathbb P\!\left(\left\lvert\frac{V_\nu}{\nu}-1\right\rvert>\varepsilon\right)
\le \frac{2}{\nu\varepsilon^2}\longrightarrow 0.
$$

Do đó $$V_\nu/\nu\to1$$ theo xác suất. Lấy căn rồi áp dụng định lý Slutsky cho tỷ số với tử số chuẩn tắc, suy ra $$T_\nu\xrightarrow{d}\mathcal N(0,1)$$. Vì hàm phân phối chuẩn tắc liên tục và tăng nghiêm ngặt, $$q_{\nu,p}\to\Phi^{-1}(p)$$ với mỗi $$p\in(0,1)$$.

Nếu $$\nu$$ nguyên, có thể xây dựng mọi $$V_\nu$$ trên cùng một không gian xác suất bằng $$V_\nu=\sum_{j=1}^\nu Z_j^2$$, trong đó các $$Z_j$$ chuẩn tắc độc lập với nhau và với $$Z$$. Luật mạnh số lớn cho $$V_\nu/\nu\to1$$ a.s., vì $$\mathbb E[Z_j^2]=1$$. Trên cách xây dựng này, $$Z/\sqrt{V_\nu/\nu}\to Z$$ a.s.

## Phân phối t-Student lệch tâm {#noncentral-t-distribution}

### Định nghĩa và vai trò của tham số lệch tâm {#noncentral-t-definition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối t-Student lệch tâm)</p>

Cho $$\nu>0$$, $$\delta\in\mathbb R$$ và hai biến độc lập $$Z\sim\mathcal N(0,1)$$, $$V\sim\chi_\nu^2$$. Khi đó biến

$$
T_{\nu,\delta}=\frac{Z+\delta}{\sqrt{V/\nu}}
$$

có **phân phối $$t$$-Student lệch tâm với $$\nu$$ bậc tự do và tham số lệch tâm $$\delta$$**, ký hiệu $$t_\nu(\delta)$$.

</div>

Tham số $$\delta$$ là kỳ vọng của tử số và có thể âm, bằng $$0$$ hoặc dương. Khi dùng chung $$Z$$ và $$V$$, thay đổi $$\delta$$ tạo ra độ dịch chuyển ngẫu nhiên

$$
T_{\nu,\delta}-T_{\nu,0}=\frac{\delta}{\sqrt{V/\nu}}.
$$

Với $$\delta_2>\delta_1$$, cách xây dựng này cho $$T_{\nu,\delta_2}>T_{\nu,\delta_1}$$ a.s., nên $$F_{\nu,\delta_2}(x)\le F_{\nu,\delta_1}(x)$$ với mọi $$x$$. Đổi $$Z$$ thành $$-Z$$ và dùng tính đối xứng của chuẩn tắc cho $$-T_{\nu,\delta}\overset{d}=T_{\nu,-\delta}$$, do đó $$F_{\nu,-\delta}(x)=1-F_{\nu,\delta}(-x)$$. Tại $$0$$, vì mẫu số dương a.s.,

$$
F_{\nu,\delta}(0)=\mathbb P(Z+\delta\le0)=\Phi(-\delta).
$$

Chẳng hạn, với $$\delta=1$$, xác suất để tỷ số dương xấp xỉ $$0.8413$$ với mọi $$\nu>0$$. Xác suất vượt một ngưỡng dương còn phụ thuộc vào $$\nu$$.

### Hàm phân phối, mật độ và phân vị {#noncentral-t-cdf-and-density}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm phân phối và mật độ của t-Student lệch tâm)</p>

$$
\begin{aligned}
F_{\nu,\delta}(x)
&=\int_0^\infty
\Phi\!\left(x\sqrt{\frac v\nu}-\delta\right)g_\nu(v)\,dv,\\
f_{\nu,\delta}(x)
&=\int_0^\infty
\sqrt{\frac v\nu}\,
\phi\!\left(x\sqrt{\frac v\nu}-\delta\right)g_\nu(v)\,dv,
\qquad x\in\mathbb R.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Cố định $$V=v>0$$. Vì $$Z$$ độc lập với $$V$$ và $$\sqrt{v/\nu}>0$$,

$$
\begin{aligned}
\mathbb P(T_{\nu,\delta}\le x\mid V=v)
&=\mathbb P\!\left(Z+\delta\le x\sqrt{v/\nu}\right)\\
&=\Phi\!\left(x\sqrt{v/\nu}-\delta\right).
\end{aligned}
$$

Lấy kỳ vọng theo $$V$$ cho công thức hàm phân phối. Đạo hàm của hàm phân phối có điều kiện theo $$x$$ bằng $$\sqrt{v/\nu}\,\phi(x\sqrt{v/\nu}-\delta)$$. Biểu thức này bị chặn bởi $$\sqrt{v/(2\pi\nu)}$$, có kỳ vọng hữu hạn vì $$\mathbb E[\sqrt V]\le\sqrt{\mathbb E[V]}=\sqrt\nu$$. Vì vậy có thể chuyển đạo hàm vào trong tích phân để được mật độ.

</details>

Mật độ dương trên toàn bộ $$\mathbb R$$, nên phân vị mức $$p\in(0,1)$$ là nghiệm duy nhất của $$F_{\nu,\delta}(x)=p$$. Có thể tìm phân vị bằng cách tích phân số theo $$v$$ rồi giải phương trình một biến theo $$x$$. Khi cần xác suất đuôi trên rất nhỏ, có thể tích phân $$\Phi(\delta-x\sqrt{v/\nu})$$ theo $$g_\nu(v)$$ để tính trực tiếp xác suất vượt ngưỡng.

### Moment, kỳ vọng và phương sai {#noncentral-t-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment của t-Student lệch tâm)</p>

Với $$q\ge0$$, $$\mathbb E[\lvert T_{\nu,\delta}\rvert^q]<\infty$$ khi và chỉ khi $$q<\nu$$. Đặt $$A_\nu=\sqrt{\nu/2}\,\Gamma((\nu-1)/2)/\Gamma(\nu/2)$$ khi $$\nu>1$$. Khi đó

$$
\begin{aligned}
\mathbb E[T_{\nu,\delta}]
&=\delta A_\nu &&(\nu>1),\\
\mathbb E[T_{\nu,\delta}^2]
&=(1+\delta^2)\frac{\nu}{\nu-2} &&(\nu>2),\\
\operatorname{Var}(T_{\nu,\delta})
&=(1+\delta^2)\frac{\nu}{\nu-2}-\delta^2 A_\nu^2 &&(\nu>2).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Giống trường hợp trung tâm, tính độc lập cho

$$
\mathbb E[\lvert T_{\nu,\delta}\rvert^q]
=\nu^{q/2}\mathbb E[\lvert Z+\delta\rvert^q]\,\mathbb E[V^{-q/2}].
$$

Moment tuyệt đối của tử số hữu hạn và dương với mọi $$q\ge0$$. Thừa số $$\mathbb E[V^{-q/2}]$$ hữu hạn đúng khi $$q<\nu$$. Vì $$\mathbb E[Z+\delta]=\delta$$ và $$\mathbb E[(Z+\delta)^2]=1+\delta^2$$, thế lần lượt $$q=1$$ và $$q=2$$ vào công thức moment của $$V^{-q/2}$$ cho

$$
\begin{aligned}
\mathbb E[T_{\nu,\delta}]
&=\sqrt\nu\,\delta\,\mathbb E[V^{-1/2}]
 =\delta\sqrt{\frac{\nu}{2}}\,\frac{\Gamma((\nu-1)/2)}{\Gamma(\nu/2)},\\
\mathbb E[T_{\nu,\delta}^2]
&=\nu(1+\delta^2)\mathbb E[V^{-1}]
 =\frac{\nu}{2}(1+\delta^2)\frac{\Gamma(\nu/2-1)}{\Gamma(\nu/2)}
 =(1+\delta^2)\frac{\nu}{\nu-2}.
\end{aligned}
$$

Lấy moment bậc hai trừ bình phương kỳ vọng để được phương sai.

</details>

Khi $$0<\nu\le1$$, kỳ vọng không xác định. Hai phần dương và âm của $$Z+\delta$$ đều có kỳ vọng hữu hạn và dương. Sau khi nhân với $$\sqrt{\nu/V}$$, kỳ vọng của cả hai phần đều vô hạn vì $$\mathbb E[V^{-1/2}]=+\infty$$. Khi $$1<\nu\le2$$, kỳ vọng hữu hạn và phương sai vô hạn.

Với bậc nguyên $$1\le m<\nu$$, ta cũng có thể tính moment bậc $$m$$. Khai triển $$(Z+\delta)^m$$ theo công thức nhị thức. Moment lẻ của $$Z$$ bằng $$0$$, còn moment chẵn là $$\mathbb E[Z^{2j}]=(2j)!/(2^j j!)$$. Do đó

$$
\begin{aligned}
\mathbb E[T_{\nu,\delta}^{m}]
&=\nu^{m/2}\mathbb E[V^{-m/2}]\mathbb E[(Z+\delta)^m]\\
&=\left(\frac{\nu}{2}\right)^{m/2}
  \frac{\Gamma((\nu-m)/2)}{\Gamma(\nu/2)}
  \sum_{j=0}^{\lfloor m/2\rfloor}
  \binom{m}{2j}\delta^{m-2j}\frac{(2j)!}{2^j j!}.
\end{aligned}
$$

### Hàm sinh moment, giới hạn chuẩn và liên hệ với phân phối F {#noncentral-t-transforms-and-related-laws}

Cả họ trung tâm lẫn lệch tâm đều không có hàm sinh moment hữu hạn trên lân cận của $$0$$. Để thấy vì sao, với $$s\in\mathbb R$$, dùng hàm sinh moment của phân phối chuẩn có điều kiện khi $$V=v$$.

$$
\mathbb E[e^{sT_{\nu,\delta}}\mid V=v]
=\exp\!\left(s\delta\sqrt{\frac\nu v}+\frac{s^2\nu}{2v}\right).
$$

Nếu $$s\ne0$$, khi $$v\downarrow0$$, số hạng $$s^2\nu/(2v)$$ tăng nhanh hơn độ lớn của số hạng chứa $$\delta$$. Với $$v$$ đủ nhỏ, tổng hai số hạng lớn hơn hoặc bằng $$s^2\nu/(4v)$$. Nhân $$\exp(s^2\nu/(4v))$$ với $$g_\nu(v)$$ rồi tích phân gần $$0$$ cho $$+\infty$$, vì hàm mũ này tăng nhanh hơn mọi lũy thừa của $$1/v$$. Hàm đặc trưng vẫn tồn tại với mọi $$s\in\mathbb R$$. Lấy kỳ vọng của hàm đặc trưng có điều kiện cho

$$
\mathbb E[e^{isT_{\nu,\delta}}]
=\int_0^\infty
\exp\!\left(is\delta\sqrt{\frac\nu v}-\frac{s^2\nu}{2v}\right)g_\nu(v)\,dv.
$$

**Giới hạn chuẩn.** Với $$\delta$$ cố định, do $$V_\nu/\nu\to1$$ theo xác suất, định lý Slutsky cho $$T_{\nu,\delta}\xrightarrow{d}\mathcal N(\delta,1)$$ khi $$\nu\to\infty$$.

**Bình phương tỷ số.** Vì $$(Z+\delta)^2\sim\chi_1^2(\delta^2)$$ và độc lập với $$V$$, ta có

$$
T_{\nu,\delta}^2=\frac{(Z+\delta)^2/1}{V/\nu}.
$$

Đây là phân phối $$F$$ lệch tâm với hai bậc tự do lần lượt là $$1,\nu$$ và tham số lệch tâm $$\delta^2$$. Khi $$\delta=0$$, bình phương của biến $$t_\nu$$ có phân phối $$F_{1,\nu}$$ trung tâm.

## Từ mẫu chuẩn đến khoảng tin cậy và kiểm định t {#normal-sample-and-t-tests}

### Tỷ số từ trung bình và phương sai mẫu {#normal-sample-t-statistic}

Cho $$X_1,\ldots,X_n$$ là mẫu độc lập cùng phân phối $$\mathcal N(\mu,\sigma^2)$$, với $$n\ge2$$ và $$\sigma>0$$. Đặt

$$
\bar X=\frac1n\sum_{i=1}^n X_i,\qquad
S^2=\frac1{n-1}\sum_{i=1}^n(X_i-\bar X)^2.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của thống kê t một mẫu)</p>

Với giá trị tham chiếu $$\mu_0\in\mathbb R$$, thống kê $$T_0=\sqrt n(\bar X-\mu_0)/S$$ thỏa

$$
T_0\sim t_{n-1}(\delta),
\qquad
\delta=\frac{\sqrt n(\mu-\mu_0)}{\sigma}.
$$

Đặc biệt, nếu $$\mu=\mu_0$$ thì $$T_0\sim t_{n-1}$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$Y_i=(X_i-\mu)/\sigma$$ và $$\boldsymbol Y=(Y_1,\ldots,Y_n)^\top$$. Chọn một cơ sở trực chuẩn với vector đầu tiên $$\boldsymbol u_1=n^{-1/2}(1,\ldots,1)^\top$$, và gọi $$U_j=\boldsymbol u_j^\top\boldsymbol Y$$ là tọa độ thứ $$j$$. Phép đổi cơ sở trực chuẩn giữ nguyên phân phối $$\mathcal N_n(\boldsymbol 0,I_n)$$, nên các tọa độ $$U_j$$ chuẩn tắc và độc lập. Tọa độ đầu tiên bằng

$$
U_1=\frac{1}{\sqrt n}\sum_{i=1}^nY_i
=\frac{\sqrt n(\bar X-\mu)}{\sigma}.
$$

Phép chiếu lên $$\boldsymbol u_1$$ có mỗi thành phần bằng $$\bar Y=(\bar X-\mu)/\sigma$$. Tổng bình phương của phần dư bằng tổng bình phương các tọa độ còn lại, như trong [kết quả về phương sai mẫu chuẩn]({{ '/vi/writing/statistics/chi-distribution/#normal-sample-variance' | relative_url }}).

$$
V=\sum_{j=2}^n U_j^2
=\sum_{i=1}^n(Y_i-\bar Y)^2
=\frac{(n-1)S^2}{\sigma^2}
\sim\chi_{n-1}^2.
$$

Vì chỉ phụ thuộc vào $$U_2,\ldots,U_n$$, biến $$V$$ độc lập với $$U_1$$. Tách $$\bar X-\mu_0=(\bar X-\mu)+(\mu-\mu_0)$$ để được

$$
T_0
=\frac{\sqrt n(\bar X-\mu)/\sigma+\sqrt n(\mu-\mu_0)/\sigma}{S/\sigma}
=\frac{U_1+\delta}{\sqrt{V/(n-1)}}.
$$

Đây là tỷ số trong định nghĩa phân phối $$t$$-Student lệch tâm.

</details>

### Khoảng tin cậy hai phía cho trung bình {#student-t-confidence-interval}

Với $$0<\alpha<1$$, đặt $$c=q_{n-1,1-\alpha/2}$$. Thay giá trị tham chiếu bằng trung bình thật trong tỷ số, rồi dùng tính đối xứng của phân phối trung tâm.

$$
\begin{aligned}
1-\alpha
&=\mathbb P\!\left(-c\le\frac{\sqrt n(\bar X-\mu)}{S}\le c\right)\\
&=\mathbb P\!\left(\bar X-c\frac{S}{\sqrt n}\le\mu
                      \le\bar X+c\frac{S}{\sqrt n}\right).
\end{aligned}
$$

Bước thứ hai nhân bất đẳng thức với $$S/\sqrt n>0$$ rồi giải theo $$\mu$$. Do đó hai đầu mút $$\bar X\pm cS/\sqrt n$$ cho khoảng tin cậy có xác suất bao phủ $$1-\alpha$$ khi lặp lại việc lấy mẫu.

**Ví dụ.** Nếu $$n=10$$, trung bình mẫu quan sát được là $$12$$ và độ lệch chuẩn mẫu là $$3$$, thì khoảng tin cậy $$95\%$$ dùng $$q_{9,0.975}\approx2.2622$$. Biên sai số là $$2.2622(3/\sqrt{10})\approx2.1461$$, cho khoảng xấp xỉ $$[9.854,14.146]$$.

### Ngưỡng bác bỏ và công suất kiểm định {#student-t-test-power}

Xét kiểm định phía phải $$H_0\colon\mu=\mu_0$$ so với $$H_1\colon\mu>\mu_0$$, với mức ý nghĩa $$\alpha$$. Dưới $$H_0$$, ta có $$\delta=0$$, nên chọn ngưỡng $$c=q_{\nu,1-\alpha}$$ với $$\nu=n-1$$. Khi đó xác suất bác bỏ $$\mathbb P_{\mu_0,\sigma}(T_0>c)$$ bằng $$\alpha$$ với mọi $$\sigma>0$$.

Để tính công suất tại một cặp giá trị cụ thể $$(\mu,\sigma)$$ với $$\mu>\mu_0$$, dùng chính ngưỡng $$c$$ đó và tính xác suất dưới phân phối lệch tâm.

$$
\operatorname{Power}(\mu,\sigma)
=\mathbb P_{\mu,\sigma}(T_0>c)
=1-F_{\nu,\delta}(c),
\qquad
\delta=\frac{\sqrt n(\mu-\mu_0)}{\sigma}.
$$

Với kiểm định hai phía, chọn $$c=q_{\nu,1-\alpha/2}$$. Miền bác bỏ gồm hai khoảng rời nhau $$T_0<-c$$ và $$T_0>c$$, nên công suất bằng

$$
F_{\nu,\delta}(-c)+1-F_{\nu,\delta}(c).
$$

**Ví dụ.** Cho $$n=10$$, $$\mu_0=0$$, $$\alpha=0.05$$ và xét kiểm định phía phải. Từ phân phối trung tâm, ngưỡng bác bỏ là $$q_{9,0.95}\approx1.8331$$. Nếu trung bình và độ lệch chuẩn thật lần lượt là $$1$$ và $$2$$, thì $$\delta=\sqrt{10}/2\approx1.5811$$. Tính xác suất đuôi trên theo phân phối lệch tâm cho công suất xấp xỉ $$0.4273$$. Nghĩa là trong các mẫu lặp lại từ tổng thể này, khoảng $$42.73\%$$ số mẫu dẫn đến bác bỏ $$H_0$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
