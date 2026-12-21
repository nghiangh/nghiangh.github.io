---
title: "Phân phối Gamma"
slug: gamma-distribution
topics: [statistics]
order: 50
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

<!-- Phân phối Gamma mô tả các đại lượng dương như thời gian chờ đến một số lần xuất hiện của biến cố. Chẳng hạn, nếu các lượt đến tuân theo một quá trình Poisson, thời gian đến lượt thứ ba có phân phối Gamma. Ta bắt đầu từ hàm Gamma vì chính tích phân định nghĩa hàm này cung cấp hằng số chuẩn hóa của mật độ. -->

## Hàm Gamma {#the-gamma-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm Gamma)</p>

Với số thực $$a>0$$, định nghĩa

$$
\Gamma(a)=\int_0^\infty t^{a-1}e^{-t}\,dt.
$$

</div>

Tích phân hội tụ vì hai đầu mút đặt ra hai điều kiện khác nhau. Trên $$(0,1]$$, hàm dưới dấu tích phân không vượt quá $$t^{a-1}$$, có tích phân bằng $$1/a$$. Trên $$[1,\infty)$$, hàm $$t^{a-1}e^{-t/2}$$ bị chặn vì hàm mũ giảm nhanh hơn lũy thừa. Do đó $$t^{a-1}e^{-t}$$ bị chặn trên bởi một bội của $$e^{-t/2}$$ trên đuôi. Tích phân dương vì hàm dưới dấu tích phân dương trên $$(0,\infty)$$. Với $$a\le0$$, tích phân Euler ở trên phân kỳ tại $$0$$ vì $$e^{-t}\ge e^{-1}$$ trên $$(0,1]$$ và $$\int_0^1t^{a-1}\,dt=+\infty$$.

Một phép đổi biến sẽ được dùng nhiều lần. Với $$a,c>0$$, đặt $$u=cx$$ và $$dx=du/c$$. Khi đó

$$
\int_0^\infty x^{a-1}e^{-cx}\,dx
=c^{-a}\int_0^\infty u^{a-1}e^{-u}\,du
=\frac{\Gamma(a)}{c^a}.
$$

### Hệ thức truy hồi và các giá trị đặc biệt {#recurrence-and-special-values}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hệ thức truy hồi và giá trị của hàm Gamma)</p>

Với mọi $$a>0$$, ta có $$\Gamma(a+1)=a\Gamma(a)$$. Với mỗi số nguyên $$m\ge0$$,

$$
\Gamma(m+1)=m!,\qquad
\Gamma\!\left(m+\tfrac12\right)
=\frac{(2m)!}{4^m m!}\sqrt{\pi}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

**Hệ thức truy hồi.** Áp dụng tích phân từng phần cho $$\Gamma(a+1)$$, với $$u=t^a$$ và $$dv=e^{-t}\,dt$$.

$$
\begin{aligned}
\Gamma(a+1)
&=\int_0^\infty t^a e^{-t}\,dt\\
&=\bigl[-t^a e^{-t}\bigr]_0^\infty
  +a\int_0^\infty t^{a-1}e^{-t}\,dt\\
&=a\Gamma(a).
\end{aligned}
$$

Số hạng biên bằng $$0$$ vì $$t^a\to0$$ tại $$0$$ và $$t^a e^{-t}\to0$$ tại vô hạn. Tính trực tiếp cho $$\Gamma(1)=\int_0^\infty e^{-t}\,dt=1$$. Lặp hệ thức truy hồi từ giá trị này cho $$\Gamma(m+1)=m!$$, kể cả $$m=0$$.

**Tham số nửa nguyên.** Với $$a=1/2$$, đặt $$t=u^2/2$$, nên $$dt=u\,du$$. Mật độ [chuẩn tắc]({{ '/vi/writing/statistics/normal-distribution/#the-standard-normal-distribution' | relative_url }}) có tích phân trên nửa trục dương bằng $$1/2$$, nên

$$
\Gamma\!\left(\tfrac12\right)
=\sqrt2\int_0^\infty e^{-u^2/2}\,du
=\sqrt2\,\frac{\sqrt{2\pi}}{2}
=\sqrt\pi.
$$

Lặp hệ thức truy hồi cho $$\Gamma(m+\tfrac12)=\sqrt\pi\,\prod_{j=0}^{m-1}(j+\tfrac12)$$. Tích này bằng tích các số lẻ từ $$1$$ đến $$2m-1$$ chia cho $$2^m$$. Tách các số chẵn ra khỏi $$(2m)!$$ cho công thức cần tìm.

</details>

Nói chung, với số nguyên $$r\ge0$$, hệ thức truy hồi cho tỷ số Gamma

$$
\frac{\Gamma(a+r)}{\Gamma(a)}
=a^{\overline r}
=\prod_{j=0}^{r-1}(a+j),\qquad a^{\overline 0}=1.
$$

Ký hiệu $$a^{\overline r}$$ là **giai thừa tăng** (*rising factorial*). Chẳng hạn, $$a^{\overline 3}=a(a+1)(a+2)$$. Tỷ số này sẽ xuất hiện trong công thức tính moment.

### Tính lồi logarit và xấp xỉ Stirling {#log-convexity-and-stirling-approximation}

Hàm Gamma có **tính lồi logarit** trên $$(0,\infty)$$, tức $$\log\Gamma$$ là hàm lồi. Với $$a,b>0$$ và $$0<\eta<1$$, viết hàm dưới dấu tích phân tại $$\eta a+(1-\eta)b$$ thành tích của $$(t^{a-1}e^{-t})^\eta$$ và $$(t^{b-1}e^{-t})^{1-\eta}$$. Áp dụng bất đẳng thức Hölder với hai số mũ $$1/\eta$$ và $$1/(1-\eta)$$, ta được

$$
\Gamma(\eta a+(1-\eta)b)
\le\Gamma(a)^\eta\Gamma(b)^{1-\eta}.
$$

Lấy logarit hai vế cho bất đẳng thức định nghĩa tính lồi. Khi đối số lớn, công thức Stirling cho

$$
\Gamma(x+1)\sim \sqrt{2\pi x}\left(\frac{x}{e}\right)^x,
\qquad x\to\infty.
$$

Ký hiệu $$\sim$$ ở đây nghĩa là tỷ số giữa hai vế tiến về $$1$$. Lấy $$x=m$$ nguyên dương và dùng $$\Gamma(m+1)=m!$$, ta thu được xấp xỉ Stirling cho giai thừa.

### Hàm Gamma không đầy đủ {#incomplete-gamma-functions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm Gamma không đầy đủ dưới và trên)</p>

Với $$a>0$$ và $$z\ge0$$, tách tích phân Euler tại $$z$$ để định nghĩa

$$
\gamma(a,z)=\int_0^z t^{a-1}e^{-t}\,dt,\qquad
\Gamma(a,z)=\int_z^\infty t^{a-1}e^{-t}\,dt.
$$

Hàm $$\gamma(a,z)$$ là hàm Gamma không đầy đủ dưới, còn $$\Gamma(a,z)$$ là hàm Gamma không đầy đủ trên. Ta có $$\gamma(a,z)+\Gamma(a,z)=\Gamma(a)$$.

</div>

Tích phân từng phần trên $$[z,\infty)$$ cho $$\Gamma(a+1,z)=a\Gamma(a,z)+z^a e^{-z}$$. Số hạng $$z^a e^{-z}$$ là giá trị biên tại $$z$$. Kết hợp với $$\Gamma(a+1)=a\Gamma(a)$$ cho $$\gamma(a+1,z)=a\gamma(a,z)-z^a e^{-z}$$. Chuẩn hóa hai tích phân bằng cách chia cho $$\Gamma(a)$$ sẽ cho hai xác suất bù nhau trong phân phối Gamma.

## Phân phối Gamma chuẩn và phép đổi tỷ lệ {#gamma-density-and-distribution-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối Gamma)</p>

Cho $$k>0$$ và $$b>0$$. Biến ngẫu nhiên $$X$$ có phân phối Gamma, ký hiệu $$X\sim\operatorname{Gamma}(k,b)$$, nếu mật độ của $$X$$ là

$$
f_X(x)=\frac{x^{k-1}e^{-x/b}}{\Gamma(k)b^k},
\qquad x>0.
$$

Có thể lấy $$f_X(x)=0$$ khi $$x\le0$$. Tham số $$k$$ là **tham số hình dạng** (*shape*) và $$b$$ là **tham số tỷ lệ** (*scale*). Trường hợp $$b=1$$ được gọi là phân phối Gamma chuẩn.

</div>

Với $$x>0$$, mật độ không âm. Đổi biến $$u=x/b$$ trong tích phân của tử số cho $$\int_0^\infty x^{k-1}e^{-x/b}\,dx=b^k\Gamma(k)$$, nên mật độ tích phân bằng $$1$$. Phép đổi biến này cũng cho thấy $$X/b\sim\operatorname{Gamma}(k,1)$$. Tổng quát, với $$c>0$$,

$$
X\sim\operatorname{Gamma}(k,b)
\quad\Longrightarrow\quad
cX\sim\operatorname{Gamma}(k,cb).
$$

Đặt $$\lambda=1/b$$ là **tham số tốc độ** (*rate*). Nếu viết mật độ theo tốc độ thì $$f_X(x)=\lambda^k x^{k-1}e^{-\lambda x}/\Gamma(k)$$ với $$x>0$$. Ví dụ, nếu $$X$$ đo thời gian, $$b$$ có đơn vị thời gian và $$\lambda$$ có đơn vị nghịch đảo của thời gian. Trong bài này, đối số thứ hai của $$\operatorname{Gamma}(k,b)$$ luôn là tỷ lệ $$b$$.

### Hàm phân phối, xác suất đuôi và phân vị {#gamma-cdf-and-quantiles}

Với $$x>0$$, tích phân mật độ trên $$(0,x]$$ và $$(x,\infty)$$, rồi đổi biến $$u=t/b$$ trong từng tích phân, cho

$$
F_X(x)=\frac{\gamma(k,x/b)}{\Gamma(k)},\qquad
\mathbb P(X>x)=\frac{\Gamma(k,x/b)}{\Gamma(k)}.
$$

Với $$x\le0$$, hàm phân phối bằng $$0$$. Ký hiệu $$P(k,z)=\gamma(k,z)/\Gamma(k)$$ là hàm Gamma dưới đã chuẩn hóa. Với $$0<u<1$$, phân vị mức $$u$$ của $$X$$ bằng $$b\,P^{-1}(k,u)$$, trong đó phép nghịch đảo thực hiện theo đối số $$z$$ khi giữ $$k$$ cố định. Công thức này xác định duy nhất phân vị vì mật độ dương trên $$(0,\infty)$$. Với $$k$$ tổng quát, ta tính phân vị bằng số.

### Hình dạng mật độ và mode {#density-shape-and-mode}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Hình dạng của mật độ Gamma)</p>

- Với $$0<k<1$$, mật độ giảm nghiêm ngặt trên $$(0,\infty)$$ và tiến ra vô hạn khi $$x\downarrow0$$.
- Với $$k=1$$, mật độ giảm nghiêm ngặt và có giới hạn phải $$1/b$$ tại $$0$$.
- Với $$k>1$$, mật độ tăng đến mode $$b(k-1)$$ rồi giảm.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$x>0$$, lấy đạo hàm của $$\log f_X(x)$$ rồi nhân với $$f_X(x)$$. Lấy đạo hàm thêm một lần để xét độ cong.

$$
\begin{aligned}
f_X'(x)
&=\frac{f_X(x)}{x}\left(k-1-\frac{x}{b}\right),\\
f_X''(x)
&=\frac{f_X(x)}{x^2}
\left[\left(\frac{x}{b}-(k-1)\right)^2-(k-1)\right].
\end{aligned}
$$

Vì $$f_X(x)/x>0$$, dấu của đạo hàm bậc nhất do $$k-1-x/b$$ quyết định. Khi $$k\le1$$, dấu này luôn âm. Khi $$k>1$$, dấu đổi từ dương sang âm tại $$x=b(k-1)$$. Tại biên $$0$$, thừa số $$x^{k-1}$$ quyết định giới hạn vì $$e^{-x/b}\to1$$.

Đạo hàm bậc hai cho biết các điểm uốn trên $$(0,\infty)$$. Nếu $$0<k\le1$$ thì $$f_X''(x)>0$$ trên toàn khoảng. Nếu $$1<k\le2$$ thì chỉ nghiệm $$b(k-1+\sqrt{k-1})$$ nằm trong khoảng dương. Nếu $$k>2$$ thì cả hai nghiệm $$b(k-1\pm\sqrt{k-1})$$ đều dương. Dấu của đạo hàm bậc hai dương ở ngoài hai nghiệm và âm ở giữa.

</details>

## Moment và hàm sinh moment {#moments-and-transforms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment của phân phối Gamma)</p>

Cho $$X\sim\operatorname{Gamma}(k,b)$$. Với mọi số thực $$r>-k$$,

$$
\mathbb E[X^r]=b^r\frac{\Gamma(k+r)}{\Gamma(k)}.
$$

Nếu $$r\le-k$$ thì $$\mathbb E[X^r]=+\infty$$. Với các số nguyên $$m\ge0$$, $$\mathbb E[X^m]=b^m k^{\overline m}$$. Cụ thể,

$$
\mathbb E[X]=kb,\qquad
\mathbb E[X^2]=k(k+1)b^2,\qquad
\operatorname{Var}(X)=kb^2.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Nhân mật độ với $$x^r$$ rồi đặt $$u=x/b$$. Khi $$r>-k$$, đối số $$k+r$$ của hàm Gamma dương, nên

$$
\begin{aligned}
\mathbb E[X^r]
&=\frac{1}{b^k\Gamma(k)}\int_0^\infty x^{k+r-1}e^{-x/b}\,dx\\
&=\frac{b^r}{\Gamma(k)}\int_0^\infty u^{k+r-1}e^{-u}\,du
=b^r\frac{\Gamma(k+r)}{\Gamma(k)}.
\end{aligned}
$$

Nếu $$r\le-k$$, hàm dưới dấu tích phân trên $$(0,b]$$ bị chặn dưới bởi một bội dương của $$x^{k+r-1}$$, có tích phân phân kỳ tại $$0$$. Khi $$r=m$$ nguyên không âm, áp dụng hệ thức truy hồi cho tỷ số Gamma. Thế $$m=1$$ và $$m=2$$, rồi lấy $$\mathbb E[X^2]-(\mathbb E[X])^2$$ để tính phương sai.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh moment và hàm đặc trưng của phân phối Gamma)</p>

Với $$X\sim\operatorname{Gamma}(k,b)$$, hàm sinh moment hữu hạn khi $$t<1/b$$ và được cho bởi

$$
M_X(t)=(1-bt)^{-k}.
$$

Với $$t\ge1/b$$, kỳ vọng $$\mathbb E[e^{tX}]$$ bằng $$+\infty$$. Hàm đặc trưng xác định với mọi $$s\in\mathbb R$$ và bằng

$$
\varphi_X(s)=(1-ibs)^{-k}.
$$

Lũy thừa phức được hiểu theo nhánh chính của logarit, vì $$1-ibs$$ luôn có phần thực bằng $$1$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$t<1/b$$, đặt $$c=1/b-t>0$$. Khi nhân mật độ với $$e^{tx}$$, số mũ trở thành $$-cx$$. Áp dụng phép đổi biến $$u=cx$$,

$$
M_X(t)
=\frac{1}{b^k\Gamma(k)}\int_0^\infty x^{k-1}e^{-cx}\,dx
=\frac{c^{-k}}{b^k}
=(1-bt)^{-k}.
$$

Nếu $$t=1/b$$, tích phân ở đuôi tỷ lệ với $$\int_1^\infty x^{k-1}\,dx$$ và phân kỳ. Nếu $$t>1/b$$, hàm dưới dấu tích phân còn lớn hơn. Để tính hàm đặc trưng, xét $$\mathbb E[e^{zX}]$$ với $$\operatorname{Re}z<1/b$$. Trên mỗi tập compact của nửa mặt phẳng này, có thể khống chế hàm dưới dấu tích phân và các đạo hàm theo $$z$$ bằng một lũy thừa của $$x$$ nhân với một hàm mũ giảm ở đuôi. Do đó tích phân là hàm giải tích theo $$z$$. Công thức $$(1-bz)^{-k}$$ cũng giải tích trên miền này và trùng với tích phân khi $$z$$ thực. Định lý đồng nhất cho phép thay $$z=is$$ để thu được $$\varphi_X(s)$$.

</details>

### Hệ số bất đối xứng và độ nhọn {#skewness-and-kurtosis}

Đặt $$K_X(t)=\log M_X(t)=-k\log(1-bt)$$. Đạo hàm bậc $$r$$ tại $$t=0$$ cho cumulant $$\kappa_r=k(r-1)!b^r$$. Cumulant bậc ba bằng moment trung tâm bậc ba. Cumulant bậc tư bằng moment trung tâm bậc tư trừ ba lần bình phương phương sai. Do đó hệ số bất đối xứng $$\gamma_1$$ và độ nhọn dư $$\gamma_2$$ là

$$
\gamma_1=\frac{2kb^3}{(kb^2)^{3/2}}=\frac{2}{\sqrt k},\qquad
\gamma_2=\frac{6kb^4}{(kb^2)^2}=\frac{6}{k}.
$$

Hệ số độ nhọn là $$3+\gamma_2=3+6/k$$. Cả hệ số bất đối xứng và độ nhọn dư chỉ phụ thuộc vào $$k$$. Khi $$k$$ tăng, cả hai tiến về $$0$$.

## Tổng độc lập và tính khả phân vô hạn {#independent-sums-and-divisibility}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tổng các biến Gamma độc lập cùng tham số tỷ lệ)</p>

Cho $$X_1,\ldots,X_m$$ độc lập, với $$X_j\sim\operatorname{Gamma}(k_j,b)$$ và cùng tham số tỷ lệ $$b$$. Khi đó

$$
\sum_{j=1}^{m}X_j
\sim\operatorname{Gamma}\left(\sum_{j=1}^{m}k_j,b\right).
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$t<1/b$$, dùng tính độc lập để nhân các hàm sinh moment.

$$
M_{\sum_{j=1}^m X_j}(t)
=\prod_{j=1}^m (1-bt)^{-k_j}
=(1-bt)^{-\sum_{j=1}^m k_j}.
$$

Đây là hàm sinh moment của phân phối Gamma với hình dạng bằng tổng các $$k_j$$. Hàm sinh moment hữu hạn trong một lân cận của $$0$$ nên xác định duy nhất phân phối.

</details>

Với mọi số nguyên $$m\ge1$$, chọn $$m$$ biến IID có phân phối $$\operatorname{Gamma}(k/m,b)$$. Tổng của chúng có phân phối $$\operatorname{Gamma}(k,b)$$. Vì phép tách này thực hiện được với mọi $$m$$, họ Gamma có [tính khả phân vô hạn]({{ '/vi/writing/probability/special-families/#infinitely-divisible-distributions' | relative_url }}).

<!-- ## Phân phối mũ, Erlang và chi bình phương {#exponential-erlang-and-chi-square}

### Trường hợp mũ và thời gian đến trong quá trình Poisson {#erlang-and-poisson-arrivals}

Thế $$k=1$$ và $$\Gamma(1)=1$$ vào mật độ, ta được $$f_X(x)=b^{-1}e^{-x/b}$$ với $$x>0$$. Do đó $$\operatorname{Gamma}(1,b)$$ chính là phân phối mũ với tốc độ $$\lambda=1/b$$. Khi $$k=m$$ là số nguyên dương, phân phối $$\operatorname{Gamma}(m,b)$$, còn gọi là **phân phối Erlang**, là phân phối của tổng $$m$$ biến mũ độc lập có cùng tốc độ $$\lambda$$.

Trong một quá trình Poisson tốc độ $$\lambda$$, gọi $$N(t)$$ là số lượt đến tính đến thời điểm $$t$$ và $$T_m$$ là thời điểm của lượt đến thứ $$m$$. Vì $$N(t)\sim\operatorname{Pois}(\lambda t)$$ và $$\{T_m>t\}=\{N(t)<m\}$$, ta có

$$
\mathbb P(T_m>t)
=e^{-\lambda t}\sum_{j=0}^{m-1}\frac{(\lambda t)^j}{j!},
\qquad t\ge0.
$$

Đây cũng là công thức xác suất đuôi của phân phối $$\operatorname{Gamma}(m,b)$$ với $$b=1/\lambda$$. Thật vậy, $$\Gamma(1,z)=e^{-z}$$. Chia hệ thức $$\Gamma(m+1,z)=m\Gamma(m,z)+z^m e^{-z}$$ cho $$\Gamma(m+1)=m\Gamma(m)$$ cho

$$
\frac{\Gamma(m+1,z)}{\Gamma(m+1)}
=\frac{\Gamma(m,z)}{\Gamma(m)}
+e^{-z}\frac{z^m}{m!}.
$$

Suy ra bằng quy nạp rằng $$\Gamma(m,z)/\Gamma(m)=e^{-z}\sum_{j=0}^{m-1}z^j/j!$$. Thế $$z=\lambda t$$ cho xác suất đuôi của $$T_m$$, nên $$T_m\sim\operatorname{Gamma}(m,1/\lambda)$$.

**Ví dụ.** Một hệ thống nhận trung bình một lượt đến mỗi hai phút theo mô hình Poisson. Thời gian đến lượt thứ ba có phân phối $$\operatorname{Gamma}(3,2)$$, kỳ vọng $$6$$ phút và độ lệch chuẩn $$\sqrt{12}$$ phút. Xác suất phải chờ quá tám phút là

$$
e^{-4}\left(1+4+\frac{4^2}{2!}\right)=13e^{-4}\approx0.2381.
$$

### Phân phối chi bình phương {#chi-square-as-gamma}

Nếu $$Z\sim\mathcal N(0,1)$$, thì với $$x>0$$,

$$
\mathbb P(Z^2\le x)=2\Phi(\sqrt x)-1,\qquad
f_{Z^2}(x)=\frac{\phi(\sqrt x)}{\sqrt x}
=\frac{x^{-1/2}e^{-x/2}}{\sqrt{2\pi}}.
$$

So sánh với mật độ Gamma và dùng $$\Gamma(1/2)=\sqrt\pi$$, ta được $$Z^2\sim\operatorname{Gamma}(1/2,2)$$. Tổng bình phương của $$\nu$$ biến chuẩn tắc độc lập, với $$\nu$$ nguyên dương, có phân phối chi bình phương với $$\nu$$ bậc tự do. Theo định lý về tổng độc lập cùng tỷ lệ,

$$
W\sim\chi_\nu^2
\quad\Longleftrightarrow\quad
W\sim\operatorname{Gamma}\!\left(\frac{\nu}{2},2\right).
$$

Vế phải cũng định nghĩa được phân phối chi bình phương cho mọi số thực $$\nu>0$$.

## Xấp xỉ chuẩn khi tham số hình dạng lớn {#normal-approximation}

Cho $$X_k\sim\operatorname{Gamma}(k,b)$$ với $$b>0$$ cố định. Đặt

$$
Z_k=\frac{X_k-kb}{b\sqrt{k}}.
$$

Khi $$k\to\infty$$, ta có $$Z_k\xrightarrow{d}\mathcal N(0,1)$$. Với $$k$$ nguyên dương, kết quả theo [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}) vì $$X_k$$ là tổng của $$k$$ biến mũ IID. Với $$k$$ thực, ta có thể dùng hàm đặc trưng trực tiếp.

<details class="math-proof" markdown="block">

<summary>Chứng minh với tham số hình dạng thực</summary>

Với $$s\in\mathbb R$$ cố định, phép chuẩn hóa cho $$\varphi_{Z_k}(s)=e^{-is\sqrt{k}}(1-is/\sqrt{k})^{-k}$$. Đặt $$u=is/\sqrt{k}$$ trong khai triển $$-\log(1-u)=u+u^2/2+O(\lvert u\rvert^3)$$ tại $$u=0$$. Số mũ của hàm đặc trưng trở thành

$$
-is\sqrt{k}-k\log(1-is/\sqrt{k})
=-\frac{s^2}{2}+O(k^{-1/2}).
$$

Do đó $$\varphi_{Z_k}(s)\to e^{-s^2/2}$$, là hàm đặc trưng của phân phối chuẩn tắc. Định lý liên tục Lévy cho hội tụ theo phân phối.

</details>

**Ví dụ.** Với $$X\sim\operatorname{Gamma}(25,2)$$, kỳ vọng là $$50$$ và độ lệch chuẩn là $$10$$. Xấp xỉ chuẩn cho $$\mathbb P(X\le60)\approx\Phi(1)\approx0.84134$$. Tính bằng tổng hữu hạn Erlang cho $$1-e^{-30}\sum_{j=0}^{24}30^j/j!\approx0.84276$$. -->

## Phân phối Gamma dưới dạng họ mũ {#exponential-family-form}

Trên $$x>0$$, có thể viết mật độ dưới dạng

$$
f_X(x)=\exp\!\left[(k-1)\log x-\frac{x}{b}
-\bigl(\log\Gamma(k)+k\log b\bigr)\right].
$$

Vì vậy, Gamma là một họ mũ hai tham số với vector thống kê tự nhiên $$(\log x,x)^\top$$ và vector tham số tự nhiên $$(k-1,-1/b)^\top$$. Số hạng $$\log\Gamma(k)+k\log b$$ là logarit của hằng số chuẩn hóa.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Stein, E. M., & Shakarchi, R. (2003). [*Complex Analysis*](https://press.princeton.edu/books/hardcover/9780691113852/complex-analysis). Princeton Lectures in Analysis, tập II. Princeton University Press. Chương 6, §1 về hàm Gamma và Phụ lục A, §2 về công thức Stirling.

