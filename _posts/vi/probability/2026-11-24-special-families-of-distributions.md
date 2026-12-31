---
title: "Các họ phân phối đặc biệt"
slug: special-families
topics: [probability]
order: 89
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Bài này khảo sát các họ phân phối thường gặp qua phép biến đổi một biến ngẫu nhiên (random variable), phép cộng các biến độc lập và cách biểu diễn xác suất bằng chuỗi lũy thừa. Ta bắt đầu với phép tịnh tiến và đổi tỉ lệ, rồi dùng cách nhìn đó để nghiên cứu phân phối ổn định và phân phối khả phân vô hạn. Phần cuối trình bày các họ phân phối rời rạc (discrete distribution) có hàm chuẩn hóa là một chuỗi lũy thừa.

## Họ phân phối vị trí–tỉ lệ (location–scale family) {#location-scale-families}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Họ phân phối vị trí–tỉ lệ)</p>

Cố định một biến ngẫu nhiên $$Z$$ nhận giá trị thực với hàm phân phối tích lũy (cumulative distribution function, CDF) $$G$$. Xét các biến ngẫu nhiên có dạng

$$
X=a+bZ,\qquad a\in\mathbb R,\quad b>0.
$$

Phân phối của các biến $$X$$ này tạo thành **họ vị trí–tỉ lệ** (location–scale family) sinh bởi phân phối của $$Z$$. Tham số $$a$$ gọi là **tham số vị trí** (location parameter), còn $$b$$ là **tham số tỉ lệ** (scale parameter). Cố định $$b=1$$ cho họ vị trí. Cố định $$a=0$$ cho họ tỉ lệ.

</div>

Cộng $$a$$ làm mọi giá trị dịch đi cùng một lượng. Nhân với $$b$$ làm khoảng cách giữa hai giá trị thay đổi theo cùng một hệ số. Chẳng hạn, nếu $$Z$$ là nhiệt độ tính bằng độ Celsius thì nhiệt độ tính bằng độ Fahrenheit là $$X=32+(9/5)Z$$. Điều kiện $$b>0$$ bảo toàn thứ tự giữa các giá trị. Khi kỳ vọng (expectation) tồn tại, tham số vị trí $$a$$ bằng kỳ vọng của biến sau phép biến đổi khi và chỉ khi $$Z$$ có kỳ vọng bằng không.

### Hàm phân phối, mật độ, hàm khối xác suất và phân vị {#cdf-density-mass-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối sau phép biến đổi vị trí–tỉ lệ)</p>

Đặt $$X=a+bZ$$ với $$b>0$$. Khi đó, CDF của $$X$$ là $$F_X(x)=G((x-a)/b)$$. Nếu $$Z$$ có mật độ $$g$$ theo độ đo Lebesgue (Lebesgue measure) thì mật độ của $$X$$ được cho bởi

$$
f_X(x)=\frac{1}{b}g\!\left(\frac{x-a}{b}\right).
$$

Nếu $$Z$$ có phân phối rời rạc với hàm khối xác suất (probability mass function, PMF) $$p_Z(z)=\mathbb P(Z=z)$$ thì $$p_X(x)=p_Z((x-a)/b)$$. Với phân vị suy rộng $$Q_W(p)=\inf\{x:F_W(x)\ge p\}$$, trong đó $$0<p<1$$, ta có

$$
Q_X(p)=a+bQ_Z(p).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$b>0$$, biến cố (event) $$a+bZ\le x$$ tương đương với $$Z\le(x-a)/b$$. Lấy xác suất hai biến cố cho công thức CDF. Thay dấu $$\le$$ bằng dấu $$=$$ trong hai điều kiện, ta được công thức PMF.

Nếu $$Z$$ có mật độ, xác suất trên một khoảng của $$X$$ được viết thành

$$
\mathbb P(u<X\le v)=\int_{(u-a)/b}^{(v-a)/b}g(z)\,dz.
$$

Đổi biến $$z=(x-a)/b$$, ta thu được tích phân của $$f_X$$ trên $$(u,v]$$. Phép đổi biến này cũng cho thấy tích phân của mật độ trên toàn bộ đường thẳng bằng một. Các xác suất trên khoảng xác định duy nhất phân phối. Xem phần [Biến đổi một biến ngẫu nhiên]({{ '/vi/writing/probability/random-variable/#transforming-a-random-variable' | relative_url }}).

Để tính phân vị, xét tập $$\{x:F_X(x)\ge p\}$$. Tập này gồm các giá trị $$a+bz$$ ứng với những $$z$$ thỏa $$G(z)\ge p$$. Vì phép biến đổi affine có hệ số góc dương, nó biến cận dưới đúng của tập các giá trị $$z$$ thành $$a+bQ_Z(p)$$. Lập luận này cũng đúng khi CDF có bước nhảy.

</details>

Trên đồ thị mật độ, khi $$b>1$$, trục ngang giãn theo hệ số $$b$$, còn chiều cao của đồ thị được nhân với $$1/b$$. Vì vậy, diện tích dưới đồ thị được bảo toàn. Trong trường hợp rời rạc, công thức PMF giữ nguyên xác suất tại từng cặp giá trị tương ứng.

### Moment và phép chuẩn hóa {#moments-and-standardization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment sau phép biến đổi vị trí–tỉ lệ)</p>

Cho $$X=a+bZ$$ với $$b>0$$. Khi các moment tương ứng hữu hạn, ta có

$$
\mathbb E[X]=a+b\mathbb E[Z],\qquad
\operatorname{Var}(X)=b^2\operatorname{Var}(Z),\qquad
\operatorname{sd}(X)=b\operatorname{sd}(Z).
$$

Với số nguyên $$k\ge1$$ thỏa $$\mathbb E[\lvert Z\rvert^k]<\infty$$, ta có

$$
\begin{aligned}
\mathbb E[X^k]&=\sum_{j=0}^k\binom{k}{j}a^{k-j}b^j\mathbb E[Z^j],\\
\mathbb E[(X-\mathbb E[X])^k]&=b^k\mathbb E[(Z-\mathbb E[Z])^k].
\end{aligned}
$$

Nếu $$0<\operatorname{Var}(Z)<\infty$$, hai biến sau khi chuẩn hóa bằng nhau tại từng điểm trong không gian mẫu (sample space).

$$
\frac{X-\mathbb E[X]}{\operatorname{sd}(X)}
=\frac{Z-\mathbb E[Z]}{\operatorname{sd}(Z)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tính tuyến tính của kỳ vọng cho công thức tính giá trị trung bình. Trừ kỳ vọng ở hai vế, ta có

$$
X-\mathbb E[X]=b(Z-\mathbb E[Z]).
$$

Nâng hai vế lên lũy thừa bậc $$k$$ rồi lấy kỳ vọng để được công thức moment trung tâm (central moment). Trường hợp $$k=2$$ cho công thức phương sai (variance). Lấy căn bậc hai cho công thức độ lệch chuẩn (standard deviation). Chia đẳng thức trên cho $$b\operatorname{sd}(Z)$$, ta được đẳng thức giữa hai biến chuẩn hóa. Đối với moment thô (raw moment), khai triển $$(a+bZ)^k$$ theo công thức nhị thức rồi lấy kỳ vọng từng số hạng.

</details>

Vì vậy, hệ số bất đối xứng (skewness) và độ nhọn (kurtosis) có cùng giá trị trong một họ vị trí–tỉ lệ, miễn là các đại lượng này xác định và hữu hạn. Với phép biến đổi affine đang xét, hàm đặc trưng thỏa $$\varphi_X(t)=e^{ita}\varphi_Z(bt)$$. Hàm sinh moment (moment generating function, MGF) thỏa $$M_X(t)=e^{ta}M_Z(bt)$$ tại các điểm mà $$M_Z(bt)$$ hữu hạn. Cả hai công thức đều suy ra bằng cách đưa thừa số mũ không chứa biến ngẫu nhiên ra ngoài dấu kỳ vọng. Xem phần [Hàm đặc trưng và cách xác định phân phối]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

### Các phân phối cùng kiểu {#distributions-of-the-same-type}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tương đương qua phép biến đổi vị trí–tỉ lệ)</p>

Hai phân phối được gọi là **cùng kiểu** nếu một phân phối là phân phối của $$a+bZ$$, trong đó $$Z$$ có phân phối còn lại và $$a\in\mathbb R$$, $$b>0$$. Đây là một quan hệ tương đương. Mỗi lớp tương đương là một họ phân phối vị trí–tỉ lệ.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Phép biến đổi đồng nhất ứng với $$a=0$$ và $$b=1$$. Phép ngược của $$z\mapsto a+bz$$ là $$x\mapsto-a/b+x/b$$, cũng có hệ số góc dương. Thực hiện $$z\mapsto c+dz$$ rồi $$x\mapsto a+bx$$ cho phép hợp thành $$z\mapsto(a+bc)+(bd)z$$ với $$bd>0$$. Ba tính chất này lần lượt cho tính phản xạ, đối xứng và bắc cầu.

</details>

### Ví dụ {#examples}

- **Phân phối chuẩn (normal distribution).** Nếu $$Z\sim\mathcal N(0,1)$$ thì theo công thức mật độ, $$a+bZ\sim\mathcal N(a,b^2)$$. Tham số vị trí là kỳ vọng, còn tham số tỉ lệ là độ lệch chuẩn.
- **Phân phối đều trên một khoảng.** Nếu $$Z\sim\operatorname{Unif}(0,1)$$ và $$u<v$$ thì $$X=u+(v-u)Z$$ có mật độ $$1/(v-u)$$ trên $$(u,v)$$ và bằng không ở ngoài khoảng. Tham số vị trí là đầu mút trái $$u$$, còn tham số tỉ lệ là độ dài khoảng $$v-u$$.
- **Phân phối mũ (exponential distribution).** Nếu $$Z$$ có mật độ $$e^{-z}$$ khi $$z>0$$ thì $$X=bZ$$ có mật độ $$b^{-1}e^{-x/b}$$ khi $$x>0$$. Đây là họ tỉ lệ, với tham số tỉ lệ $$b$$ hay tương đương, tham số tốc độ $$1/b$$.

## Họ phân phối vị trí–tỉ lệ trên thang logarit {#location-scale-families-on-the-log-scale}

Với biến ngẫu nhiên dương $$T$$, ta có thể áp dụng mô hình vị trí–tỉ lệ cho $$\log T$$, trong đó $$\log$$ là logarit tự nhiên. Cố định phân phối tham chiếu của $$Z$$, ta viết

$$
\log T=a+bZ,\qquad T=e^{a+bZ}=e^a e^{bZ},\qquad a\in\mathbb R,\ b>0.
$$

Khi giữ $$b$$ cố định, thay đổi $$a$$ tương ứng với việc nhân $$T$$ với một hằng số dương. Thay đổi $$b$$ làm phân phối của $$\log T$$ giãn ra hoặc co lại quanh $$a$$. Trên thang đo ban đầu, sự thay đổi của $$b$$ còn có thể làm đổi hình dạng phân phối.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (CDF, mật độ và phân vị khi áp dụng mô hình trên thang logarit)</p>

Cho $$T=e^{a+bZ}$$, trong đó $$Z$$ có CDF $$G$$. Với $$x>0$$, ta có

$$
F_T(x)=G\!\left(\frac{\log x-a}{b}\right),\qquad
Q_T(p)=\exp\bigl(a+bQ_Z(p)\bigr)\quad(0<p<1).
$$

Nếu $$Z$$ còn có mật độ $$g$$ thì

$$
f_T(x)=\frac{1}{bx}g\!\left(\frac{\log x-a}{b}\right),\qquad x>0.
$$

CDF của $$T$$ bằng không khi $$x\le0$$. Nếu có mật độ, ta cũng chọn mật độ bằng không trên miền này.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với $$x>0$$, lấy logarit trong điều kiện $$T\le x$$ rồi chia cho $$b>0$$, ta thu được biến cố $$Z\le(\log x-a)/b$$. Lấy xác suất cho công thức CDF.

Để tính mật độ, viết phép biến đổi ngược từ giá trị $$x$$ của $$T$$ về giá trị của $$Z$$. Phép ngược là $$x\mapsto(\log x-a)/b$$ và có đạo hàm $$1/(bx)$$. Thay vào công thức đổi biến một chiều cho mật độ, ta được kết quả.

Ánh xạ $$z\mapsto e^{a+bz}$$ tăng nghiêm ngặt và liên tục. Vì vậy, nó biến cận dưới đúng xác định phân vị mức $$p$$ của $$Z$$ thành cận dưới đúng xác định phân vị mức $$p$$ của $$T$$.

</details>

### Ví dụ về phân phối log-chuẩn {#example-the-lognormal-distribution}

Chọn $$Z\sim\mathcal N(0,1)$$, khi đó $$\log T=a+bZ\sim\mathcal N(a,b^2)$$. Biến $$T$$ có **phân phối log-chuẩn** (log-normal distribution) với mật độ

$$
f_T(x)=\frac{1}{bx\sqrt{2\pi}}
\exp\!\left(-\frac{(\log x-a)^2}{2b^2}\right),\qquad x>0.
$$

Trung vị của phân phối chuẩn tắc bằng không, nên trung vị của $$T$$ là $$e^a$$. Từ hàm sinh moment chuẩn $$\mathbb E[e^{tZ}]=e^{t^2/2}$$, ta suy ra $$\mathbb E[T^k]=e^{ka+k^2b^2/2}$$ với mọi $$k$$ thực. Chọn $$k=1,2$$ để tính kỳ vọng và phương sai.

$$
\mathbb E[T]=e^{a+b^2/2},\qquad
\operatorname{Var}(T)=e^{2a+b^2}(e^{b^2}-1).
$$

Tham số $$a$$ là kỳ vọng của $$\log T$$, còn $$b$$ là độ lệch chuẩn của biến logarit này. Trên thang đo ban đầu, $$e^a$$ là hệ số tỉ lệ theo phép nhân, còn $$b$$ quyết định hình dạng phân phối.

## Phân phối ổn định (stable distribution) {#stable-distributions}

Một phân phối gọi là **ổn định** nếu tổng của bất kỳ số hữu hạn các biến độc lập có cùng phân phối đó vẫn thuộc họ vị trí–tỉ lệ của phân phối gốc. Vì vậy, ta có thể chọn cách dịch chuyển và đổi tỉ lệ theo số lượng số hạng để đưa phân phối của tổng về phân phối ban đầu.

### Tính ổn định qua phép cộng {#stability-under-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối ổn định và phân phối ổn định nghiêm ngặt)</p>

Cho $$X$$ nhận giá trị thực và không suy biến, nghĩa là phân phối của nó không tập trung tại một điểm. Lấy $$X_1,X_2,\ldots$$ độc lập và cùng phân phối (independent and identically distributed, IID) với $$X$$ rồi đặt $$S_n=X_1+\cdots+X_n$$. Phân phối của $$X$$ gọi là **ổn định** nếu với mỗi $$n\ge1$$, tồn tại các hằng số $$a_n\in\mathbb R$$ và $$b_n>0$$ sao cho

$$
S_n\stackrel d=a_n+b_nX,
\qquad\Longleftrightarrow\qquad
\frac{S_n-a_n}{b_n}\stackrel d=X.
$$

Ký hiệu $$\stackrel d=$$ nghĩa là hai biến có cùng phân phối. Hai hằng số $$a_n$$ và $$b_n$$ lần lượt là **hằng số dịch chuyển** và **hệ số tỉ lệ** của tổng. Phân phối gọi là **ổn định nghiêm ngặt** nếu $$a_n=0$$ với mọi $$n$$.

</div>

Hai hằng số này được xác định duy nhất. Vì phân phối không suy biến, ta có thể chọn $$0<p<q<1$$ sao cho $$Q_X(p)<Q_X(q)$$. Công thức phân vị cho

$$
Q_{S_n}(q)-Q_{S_n}(p)=b_n(Q_X(q)-Q_X(p)).
$$

Do hiệu hai phân vị ở vế phải dương, đẳng thức xác định được $$b_n$$. Sau đó, từ $$Q_{S_n}(p)=a_n+b_nQ_X(p)$$ ta xác định được $$a_n$$.

### Hàm đặc trưng (characteristic function) và chỉ số ổn định {#characteristic-function-and-the-stability-index}

Hàm đặc trưng $$\varphi_X(t)=\mathbb E[e^{itX}]$$ xác định duy nhất phân phối của $$X$$. Với tổng các biến độc lập, hàm đặc trưng của tổng là tích các hàm đặc trưng thành phần. Do đó, đẳng thức trong định nghĩa tính ổn định tương đương với đẳng thức dưới đây. Xem phần [Hàm đặc trưng]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

$$
\varphi_X(t)^n=e^{ita_n}\varphi_X(b_nt)
\qquad\forall t\in\mathbb R,\ n\ge1.
$$

Để đi từ đẳng thức của tổng đến dạng tường minh của hàm đặc trưng, ta dùng định lý Lévy–Khintchine. Một phân phối gọi là **khả phân vô hạn** nếu với mỗi số nguyên dương $$n$$, nó là phân phối của tổng $$n$$ biến độc lập cùng phân phối. Phân phối chung của các số hạng có thể phụ thuộc vào $$n$$.

<div id="levy-khintchine-theorem" class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lévy–Khintchine)</p>

Một phân phối xác suất trên $$\mathbb R$$ là khả phân vô hạn khi và chỉ khi hàm đặc trưng của nó có dạng

$$
\begin{aligned}
\varphi_X(t)&=\exp\bigl(\Psi(t)\bigr),\\
\Psi(t)&=i\ell t-\frac{v}{2}t^2+
\int_{\mathbb R\setminus\{0\}}
\left(e^{itx}-1-itx\mathbf 1_{\{\lvert x\rvert\le1\}}\right)\,\nu(dx),
\qquad t\in\mathbb R.
\end{aligned}
$$

Ở đây, $$\ell\in\mathbb R$$ là hệ số tuyến tính, $$v\ge0$$ là hệ số Gauss và $$\nu$$ là một độ đo dương (positive measure) trên $$\mathbb R\setminus\{0\}$$ thỏa mãn

$$
\int_{\mathbb R\setminus\{0\}}\min\{1,x^2\}\,\nu(dx)<\infty.
$$

Độ đo $$\nu$$ được gọi là **độ đo Lévy** (Lévy measure). Với quy ước cắt tại $$\lvert x\rvert\le1$$ trong công thức trên, bộ ba $$(\ell,v,\nu)$$ được xác định duy nhất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Biểu diễn Lévy–Khintchine (Lévy–Khintchine representation) và tính khả phân vô hạn (infinite divisibility)**

Đặt $$\chi(x)=x\mathbf 1_{\{\lvert x\rvert\le1\}}$$. Với $$\varepsilon>0$$, gọi $$\nu_\varepsilon$$ là hạn chế của $$\nu$$ lên tập $$\{\lvert x\rvert>\varepsilon\}$$. Điều kiện khả tích của $$\nu$$ bảo đảm $$\nu_\varepsilon$$ là độ đo hữu hạn (finite measure). Xét số mũ đã cắt

$$
\Psi_\varepsilon(t)
=i t\left(\ell-\int\chi(x)\,\nu_\varepsilon(dx)\right)
-\frac{v}{2}t^2
+\int(e^{itx}-1)\,\nu_\varepsilon(dx).
$$

Hai số hạng đầu là số mũ đặc trưng của một biến Gauss có phương sai $$v$$ và kỳ vọng $$\ell-\int\chi\,d\nu_\varepsilon$$. Nếu $$v=0$$, biến này là một hằng số. Số hạng cuối là số mũ đặc trưng của một tổng Poisson hợp chất. Thật vậy, đặt $$\lambda_\varepsilon=\nu_\varepsilon(\mathbb R)$$. Khi $$\lambda_\varepsilon>0$$, lấy $$N\sim\operatorname{Poisson}(\lambda_\varepsilon)$$ và một dãy biến độc lập cùng phân phối $$\nu_\varepsilon/\lambda_\varepsilon$$, độc lập với $$N$$. Gọi $$\eta_\varepsilon(t)$$ là hàm đặc trưng của mỗi số hạng. Lấy kỳ vọng theo $$N$$ cho hàm đặc trưng của tổng

$$
\mathbb E[\eta_\varepsilon(t)^N]
=\exp\bigl(\lambda_\varepsilon(\eta_\varepsilon(t)-1)\bigr)
=\exp\left(\int(e^{itx}-1)\,\nu_\varepsilon(dx)\right).
$$

Khi $$\lambda_\varepsilon=0$$, lấy tổng bằng không. Cộng tổng này với một biến Gauss độc lập cho hàm đặc trưng $$e^{\Psi_\varepsilon(t)}$$.

Trên miền $$\lvert x\rvert\le1$$, tử số đã bù tuyến tính thỏa $$\lvert e^{itx}-1-itx\rvert\le t^2x^2/2$$. Trên miền $$\lvert x\rvert>1$$, trị tuyệt đối của $$e^{itx}-1$$ không vượt quá $$2$$. Hai cận này khả tích theo $$\nu$$ và có thể chọn chung khi $$t$$ nằm trong một khoảng bị chặn. Theo định lý hội tụ bị chặn trội (dominated convergence theorem), $$\Psi_\varepsilon(t)\to\Psi(t)$$ khi $$\varepsilon\downarrow0$$ và $$\Psi$$ liên tục tại không. Theo [định lý liên tục Lévy]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}), $$e^{\Psi(t)}$$ là một hàm đặc trưng.

Với mỗi số nguyên $$n\ge1$$, áp dụng cùng lập luận cho bộ ba $$(\ell/n,v/n,\nu/n)$$. Ta được một phân phối có hàm đặc trưng $$e^{\Psi(t)/n}$$. Tổng $$n$$ biến độc lập có phân phối này có hàm đặc trưng $$e^{\Psi(t)}$$. Tính duy nhất của phân phối từ hàm đặc trưng cho thấy phân phối cần xét khả phân vô hạn.

**Xây dựng bộ ba từ các căn tích chập (convolution root)**

Gọi $$\varphi$$ là hàm đặc trưng của một phân phối khả phân vô hạn. Với mỗi $$n\ge1$$, chọn một căn tích chập $$\mu_n$$ có hàm đặc trưng $$\varphi_n$$, sao cho $$\varphi_n^n=\varphi$$. Trước hết, ta chứng minh $$\varphi$$ không có điểm không. Hàm $$\lvert\varphi_n(t)\rvert^2$$ là hàm đặc trưng của hiệu hai biến độc lập cùng có phân phối $$\mu_n$$ và

$$
\lvert\varphi_n(t)\rvert^2=\lvert\varphi(t)\rvert^{2/n}.
$$

Khi $$n\to\infty$$, vế phải tiến tới hàm nhận giá trị $$1$$ tại những $$t$$ có $$\varphi(t)\ne0$$ và nhận giá trị $$0$$ tại các điểm còn lại. Hàm giới hạn này bằng $$1$$ trong một lân cận (neighborhood) của không, vì $$\varphi(0)=1$$ và $$\varphi$$ liên tục. Theo định lý liên tục Lévy, hàm giới hạn là một hàm đặc trưng, do đó liên tục trên $$\mathbb R$$. Một hàm liên tục (continuous function) chỉ nhận hai giá trị $$0$$ và $$1$$ trên $$\mathbb R$$ phải là hàm hằng. Vậy hàm giới hạn bằng $$1$$ khắp nơi và $$\varphi(t)\ne0$$ với mọi $$t$$.

Ta chọn logarit liên tục $$\Psi$$ của $$\varphi$$ với $$\Psi(0)=0$$. Logarit này tồn tại vì có thể chọn các nhánh logarit cục bộ dọc theo đường thẳng thực rồi ghép chúng, bắt đầu tại $$0$$. Tương tự, $$\varphi_n$$ có logarit liên tục $$\Psi_n$$ với $$\Psi_n(0)=0$$. Hiệu $$n\Psi_n-\Psi$$ liên tục và chỉ nhận giá trị trong $$2\pi i\mathbb Z$$, nên bằng không khắp nơi. Vì vậy, $$\varphi_n=e^{\Psi/n}$$ và

$$
n\bigl(\varphi_n(t)-1\bigr)\longrightarrow\Psi(t)
$$

đều trên mỗi khoảng compact theo khai triển hàm mũ.

Để mô tả giới hạn, đặt

$$
w(x)=\frac{x^2}{1+x^2},\qquad
h(x)=\frac{x}{1+x^2},\qquad
M_n(dx)=n w(x)\,\mu_n(dx).
$$

Các $$M_n$$ là độ đo hữu hạn. Ta cần chứng minh chúng có khối lượng bị chặn đều và có tính chặt, nghĩa là khối lượng bên ngoài các khoảng đủ lớn nhỏ đều theo $$n$$. Với $$r>0$$, đặt

$$
D_r(x)=1-\frac{\sin(rx)}{rx},\qquad D_r(0)=0.
$$

Tích phân phần thực của $$n(1-\varphi_n)$$ trên $$[-r,r]$$ và dùng Fubini, ta được

$$
n\int_{\mathbb R}D_r(x)\,\mu_n(dx)
=\frac{1}{2r}\int_{-r}^r n\bigl(1-\operatorname{Re}\varphi_n(t)\bigr)\,dt.
$$

Với $$r=1$$, tỉ số $$D_1(x)/w(x)$$ dương và liên tục khi $$x\ne0$$, tiến đến $$1/6$$ khi $$x\to0$$ và tiến đến $$1$$ khi $$\lvert x\rvert\to\infty$$. Do đó, có hằng số $$c>0$$ sao cho $$D_1(x)\ge c w(x)$$ với mọi $$x$$. Vế phải của đẳng thức trên bị chặn đều theo $$n$$ vì $$n(\varphi_n-1)$$ hội tụ đều (uniform convergence) trên $$[-1,1]$$. Suy ra khối lượng toàn phần của $$M_n$$ bị chặn đều.

Nếu $$\lvert x\rvert\ge2/r$$ thì $$D_r(x)\ge1/2$$. Do $$0\le w\le1$$, ta có

$$
M_n(\{\lvert x\rvert\ge2/r\})
\le 2n\int_{\mathbb R}D_r(x)\,\mu_n(dx)
\le 2\sup_{\lvert t\rvert\le r}\lvert n(\varphi_n(t)-1)\rvert.
$$

Vì $$\varphi_n=e^{\Psi/n}$$, với mọi $$n\ge1$$ ta có

$$
\lvert n(\varphi_n(t)-1)\rvert
\le \lvert\Psi(t)\rvert e^{\lvert\Psi(t)\rvert}.
$$

Vế phải tiến đều về không trên $$\lvert t\rvert\le r$$ khi $$r\downarrow0$$, vì $$\Psi$$ liên tục và $$\Psi(0)=0$$. Do đó, dãy $$M_n$$ có tính chặt. Chọn một dãy con mà khối lượng toàn phần hội tụ. Nếu giới hạn khối lượng bằng không, dãy con hội tụ yếu (weak convergence) về độ đo không. Nếu giới hạn dương, chuẩn hóa các độ đo thành độ đo xác suất (probability measure) rồi áp dụng định lý chọn Helly để trích tiếp một dãy con hội tụ yếu. Nhân lại với khối lượng toàn phần tương ứng, ta có hội tụ yếu của các độ đo ban đầu. Trong cả hai trường hợp, ta thu được một dãy con, vẫn ký hiệu là $$M_n$$, hội tụ yếu đến độ đo hữu hạn $$M$$.

Đặt $$d_n=n\int h(x)\,\mu_n(dx)$$. Với mỗi $$t\in\mathbb R$$, dùng hàm

$$
K_t(x)=
\begin{cases}
\dfrac{e^{itx}-1-it h(x)}{w(x)},&x\ne0,\\[6pt]
-\dfrac{t^2}{2},&x=0.
\end{cases}
$$

Khai triển tại không cho thấy giá trị tại $$x=0$$ làm $$K_t$$ liên tục. Hàm này cũng bị chặn, vì $$w$$ được chặn dưới bởi một hằng số dương trên $$\{\lvert x\rvert\ge1\}$$. Theo các định nghĩa,

$$
n(\varphi_n(t)-1)=itd_n+\int_{\mathbb R}K_t(x)\,M_n(dx).
$$

Với $$t=1$$, vế trái và tích phân đều hội tụ theo dãy con. Vì vậy, $$d_n$$ hội tụ đến một số thực $$d$$. Bây giờ lấy giới hạn với $$t$$ bất kỳ. Đặt $$v=M(\{0\})$$ và $$\nu(dx)=w(x)^{-1}M(dx)$$ trên $$\mathbb R\setminus\{0\}$$, ta được

$$
\Psi(t)=idt-\frac{v}{2}t^2
+\int_{\mathbb R\setminus\{0\}}(e^{itx}-1-it h(x))\,\nu(dx).
$$

Hệ số Gauss đến từ khối lượng mà độ đo giới hạn $$M$$ gán cho điểm không. Trên phần còn lại, điều kiện của độ đo Lévy được bảo đảm vì $$\min\{1,x^2\}\le2w(x)$$, nên

$$
\int_{\mathbb R\setminus\{0\}}\min\{1,x^2\}\,\nu(dx)
\le 2M(\mathbb R)<\infty.
$$

Cuối cùng, để dùng quy ước cắt của định lý, thay $$h$$ bằng $$\chi$$ và đặt $$\ell=d+\int(\chi-h)\,d\nu$$. Tích phân hiệu này hữu hạn vì gần không, $$\lvert\chi(x)-h(x)\rvert=\lvert x\rvert^3/(1+x^2)\le x^2$$, còn trên $$\lvert x\rvert>1$$, hiệu bị chặn và $$\nu$$ hữu hạn. Như vậy, ta thu được đúng biểu diễn cần chứng minh.

**Tính duy nhất của bộ ba**

Số mũ $$\Psi$$ là logarit liên tục duy nhất của $$\varphi$$ thỏa $$\Psi(0)=0$$. Để tách riêng phần Gauss và độ đo Lévy, xét sai phân bậc hai của $$\Psi$$. Số hạng tuyến tính triệt tiêu và

$$
-\bigl(\Psi(t+s)+\Psi(t-s)-2\Psi(t)\bigr)
=vs^2+2\int_{\mathbb R\setminus\{0\}}e^{itx}(1-\cos(sx))\,\nu(dx).
$$

Tích phân theo $$s$$ trên $$[0,1]$$. Ta được biến đổi Fourier của độ đo hữu hạn

$$
\frac v3\,\delta_0(dx)+2\left(1-\frac{\sin x}{x}\right)\nu(dx),
$$

trong đó $$\delta_0$$ là độ đo Dirac (Dirac measure) tại không và số hạng chứa $$\nu$$ được hiểu trên $$\mathbb R\setminus\{0\}$$. Đổi thứ tự tích phân hợp lệ vì $$1-\cos(sx)\le\min\{x^2/2,2\}$$ khi $$0\le s\le1$$. Hai bộ ba cho cùng $$\Psi$$ thì cho cùng biến đổi Fourier của độ đo hữu hạn này. Theo tính duy nhất của hàm đặc trưng, áp dụng sau khi chuẩn hóa nếu khối lượng toàn phần dương (positive part), hai độ đo hữu hạn phải bằng nhau. Khối lượng tại không xác định $$v$$. Ngoài điểm không, hệ số $$2(1-\sin x/x)$$ luôn dương, nên ta khôi phục được $$\nu$$. Thế lại vào biểu diễn của $$\Psi$$ cho hệ số còn lại $$\ell$$. Vậy bộ ba $$(\ell,v,\nu)$$ là duy nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dạng hàm đặc trưng của phân phối ổn định)</p>

Một phân phối không suy biến trên đường thẳng thực là ổn định khi và chỉ khi hàm đặc trưng của nó có dạng sau trong cách tham số hóa $$S_1$$.

$$
\varphi_X(t)=
\begin{cases}
\exp\!\left(i\delta t-\gamma^\alpha\lvert t\rvert^\alpha
\left[1-i\beta\operatorname{sgn}(t)\tan\!\left(\dfrac{\pi\alpha}{2}\right)\right]\right),
& \alpha\ne1,\\[6pt]
\exp\!\left(i\delta t-\gamma\lvert t\rvert
\left[1+i\beta\dfrac{2}{\pi}\operatorname{sgn}(t)\log\lvert t\rvert\right]\right),
& \alpha=1.
\end{cases}
$$

Ở đây, $$0<\alpha\le2$$ là **chỉ số ổn định** (stability index), $$-1\le\beta\le1$$ là tham số bất đối xứng, $$\gamma>0$$ là tham số tỉ lệ và $$\delta\in\mathbb R$$ là tham số vị trí trong cách tham số hóa này. Tại $$t=0$$, hàm đặc trưng bằng $$1$$, với quy ước $$t\log\lvert t\rvert=0$$ tại điểm đó. Khi $$\alpha=2$$, tham số bất đối xứng không còn xuất hiện trong công thức.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Từ tính ổn định đến biểu diễn Lévy–Khintchine**

Giả sử $$X$$ có phân phối ổn định. Với mỗi $$n$$, từ $$S_n\stackrel d=a_n+b_nX$$ suy ra

$$
X\stackrel d=\sum_{j=1}^n\frac{X_j-a_n/n}{b_n}.
$$

Các số hạng ở vế phải độc lập và cùng phân phối. Vì cách biểu diễn này tồn tại với mọi $$n$$, phân phối của $$X$$ khả phân vô hạn. Do đó, ta có thể viết $$\varphi_X(t)=\exp(\Psi(t))$$ với bộ ba duy nhất $$(\ell,v,\nu)$$ theo [định lý Lévy–Khintchine](#levy-khintchine-theorem).

Với tổng $$S_n$$, số mũ đặc trưng là $$n\Psi(t)$$, nên hệ số Gauss và độ đo Lévy lần lượt là $$nv$$ và $$n\nu$$. Với biến $$a_n+b_nX$$, số mũ đặc trưng là $$ia_nt+\Psi(b_nt)$$. Hệ số Gauss là $$b_n^2v$$ và độ đo Lévy là ảnh của $$\nu$$ qua $$x\mapsto b_nx$$. Thật vậy, đổi biến $$u=b_nx$$ trong tích phân làm ngưỡng cắt ở số hạng tuyến tính chuyển từ $$1$$ thành $$b_n$$. Đưa ngưỡng cắt về $$1$$ chỉ thay đổi hệ số tuyến tính, vì hai hàm chỉ thị (indicator function) chỉ chênh nhau ở những $$u$$ có trị tuyệt đối nằm giữa hai ngưỡng dương hữu hạn. Tính duy nhất của bộ ba cho

$$
nv=b_n^2v,\qquad n\nu(B)=\nu(B/b_n),
\qquad B/b_n=\{x:b_nx\in B\}.
$$

**Xác định hệ số tỉ lệ và dạng của độ đo Lévy**

Chia tổng $$S_{mn}$$ thành $$m$$ nhóm độc lập, mỗi nhóm có $$n$$ số hạng. Dùng tính ổn định cho từng nhóm rồi cho tổng của $$m$$ biến, ta được

$$
S_{mn}\stackrel d=m a_n+b_n a_m+b_n b_m X.
$$

Vì hệ số tỉ lệ được xác định duy nhất, $$b_{mn}=b_mb_n$$ và $$b_1=1$$. Nếu $$v>0$$ thì $$nv=b_n^2v$$ cho $$b_n=\sqrt n$$. Nếu $$v=0$$, tính không suy biến buộc $$\nu\ne0$$. Đặt $$H(r)=\nu(\{x:\lvert x\rvert>r\})$$ với $$r>0$$. Hàm $$H$$ hữu hạn, không tăng và dương với ít nhất một $$r$$. Tại một $$r$$ như vậy,

$$
H(r/b_n)=nH(r).
$$

Với $$n>m$$, vế phải lớn hơn $$mH(r)$$, nên $$b_n>b_m$$. Như vậy, trong cả hai trường hợp, $$b_n$$ tăng nghiêm ngặt và có tính nhân. Đặt $$\rho=\log b_2/\log 2>0$$. Cho $$k\ge1$$ và $$j=\lfloor k\log_2 n\rfloor$$. Từ $$2^j\le n^k<2^{j+1}$$ suy ra

$$
b_2^j\le b_n^k<b_2^{j+1}.
$$

Lấy logarit, chia cho $$k$$ rồi cho $$k\to\infty$$, ta được $$\log b_n=\rho\log n$$. Đặt $$\alpha=1/\rho$$ thì $$b_n=n^{1/\alpha}$$.

Bây giờ xét hai đuôi của $$\nu$$,

$$
H_+(r)=\nu((r,\infty)),\qquad H_-(r)=\nu((-\infty,-r)).
$$

Với mỗi đuôi, quy luật đổi tỉ lệ cho $$H_\pm(b_nr)=H_\pm(r)/n$$. Áp dụng cho hai số nguyên dương $$m,n$$, ta có

$$
H_\pm\bigl((m/n)^{1/\alpha}r\bigr)=\frac{n}{m}H_\pm(r).
$$

Các hệ số $$(m/n)^{1/\alpha}$$ trù mật trong $$(0,\infty)$$. Vì $$H_\pm$$ không tăng, kẹp một hệ số dương bất kỳ giữa hai dãy hệ số dạng trên cho thấy

$$
H_\pm(sr)=s^{-\alpha}H_\pm(r)\qquad (s,r>0).
$$

Đặt $$C_\pm=H_\pm(1)$$ và $$c_\pm=\alpha C_\pm$$. Khi đó $$H_\pm(r)=C_\pm r^{-\alpha}$$. Lấy hiệu các giá trị đuôi ở hai đầu mỗi khoảng, ta thấy độ đo Lévy có mật độ

$$
\nu(dx)=
\frac{c_+\mathbf 1_{\{x>0\}}+c_-\mathbf 1_{\{x<0\}}}
     {\lvert x\rvert^{1+\alpha}}\,dx.
$$

Nếu $$\nu\ne0$$, điều kiện khả tích gần không của độ đo Lévy yêu cầu $$\int_0^1 x^{1-\alpha}\,dx<\infty$$, tức là $$\alpha<2$$. Khi đó $$nv=b_n^2v$$ buộc $$v=0$$. Nếu $$\nu=0$$, tính không suy biến cho $$v>0$$ và $$\alpha=2$$. Trong trường hợp này, $$\Psi(t)=i\ell t-vt^2/2$$. Đặt $$\delta=\ell$$ và $$\gamma=\sqrt{v/2}$$, ta được công thức của định lý ở $$\alpha=2$$.

**Tính số mũ đặc trưng khi $$0<\alpha<2$$ và $$\alpha\ne1$$**

Với $$\alpha<1$$, ta có thể bỏ số hạng bù tuyến tính vì $$\int_{\lvert x\rvert\le1}\lvert x\rvert\,\nu(dx)<\infty$$. Với $$\alpha>1$$, có thể bù tuyến tính trên toàn trục vì $$\int_{\lvert x\rvert>1}\lvert x\rvert\,\nu(dx)<\infty$$. Cả hai thay đổi chỉ cộng một số hạng tuyến tính thuần ảo vào số mũ. Gộp hệ số này vào tham số vị trí $$\delta$$, ta được

$$
\begin{aligned}
\Psi(t)&=i\delta t+c_+J_\alpha(t)+c_-J_\alpha(-t),\\
J_\alpha(t)&=\int_0^\infty
\frac{e^{itx}-1-itx\mathbf 1_{\{\alpha>1\}}}{x^{1+\alpha}}\,dx.
\end{aligned}
$$

Để tính tích phân này, trước hết thay $$it$$ bằng $$-z$$ với $$z>0$$. Tích phân từng phần một lần khi $$\alpha<1$$ và hai lần khi $$\alpha>1$$ cho

$$
\begin{aligned}
\int_0^\infty (e^{-zx}-1)x^{-1-\alpha}\,dx
&=-\frac{z}{\alpha}\int_0^\infty e^{-zx}x^{-\alpha}\,dx
=\Gamma(-\alpha)z^\alpha,
&&0<\alpha<1,\\
\int_0^\infty (e^{-zx}-1+zx)x^{-1-\alpha}\,dx
&=\frac{z^2}{\alpha(\alpha-1)}\int_0^\infty e^{-zx}x^{1-\alpha}\,dx
=\Gamma(-\alpha)z^\alpha,
&&1<\alpha<2.
\end{aligned}
$$

Ở đây dùng tích phân Gamma và công thức truy hồi của nó. Các biểu thức trên giải tích theo $$z$$ trong nửa mặt phẳng $$\operatorname{Re}z>0$$, nên đẳng thức mở rộng sang nửa mặt phẳng đó theo định lý đồng nhất. Cho $$z=\varepsilon-it$$ với $$\varepsilon\downarrow0$$. Gần $$x=0$$, tử số được chặn lần lượt theo bậc $$x$$ và $$x^2$$, đều cho cận khả tích sau khi chia cho $$x^{1+\alpha}$$ trong khoảng $$\alpha$$ tương ứng. Khi $$x\ge1$$, tử số bị chặn theo bậc $$1$$ hoặc $$1+x$$. Vì vậy có thể lấy giới hạn dưới (limit inferior) dấu tích phân. Dùng nhánh chính của lũy thừa phức, với $$t\ne0$$ ta được

$$
J_\alpha(t)=\Gamma(-\alpha)\lvert t\rvert^\alpha
\left(\cos\frac{\pi\alpha}{2}
-i\operatorname{sgn}(t)\sin\frac{\pi\alpha}{2}\right).
$$

Đặt

$$
\beta=\frac{c_+-c_-}{c_++c_-},
\qquad
\gamma^\alpha=-\Gamma(-\alpha)\cos\frac{\pi\alpha}{2}\,(c_++c_-).
$$

Hệ số $$-\Gamma(-\alpha)\cos(\pi\alpha/2)$$ dương trên cả hai khoảng đang xét, nên $$\gamma>0$$. Thay vào $$\Psi$$, gộp phần thực và phần ảo rồi lấy hàm mũ, ta được công thức của định lý khi $$\alpha\ne1$$.

**Vì sao xuất hiện logarit khi $$\alpha=1$$**

Lúc này giữ số hạng bù tuyến tính trên $$0<x\le1$$ và đặt

$$
J_1(t)=\int_0^\infty
\frac{e^{itx}-1-itx\mathbf 1_{\{x\le1\}}}{x^2}\,dx.
$$

Với $$t\ne0$$, đổi biến $$u=\lvert t\rvert x$$. Ngưỡng cắt của số hạng bù chuyển từ $$1$$ thành $$\lvert t\rvert$$. Chuyển ngưỡng về $$1$$ cho

$$
J_1(t)=\lvert t\rvert J_1(\operatorname{sgn}t)
-it\int_0^\infty
\frac{\mathbf 1_{\{u\le\lvert t\rvert\}}-\mathbf 1_{\{u\le1\}}}{u}\,du
=\lvert t\rvert J_1(\operatorname{sgn}t)-it\log\lvert t\rvert.
$$

Phần thực tại $$t=1$$ bằng $$-\pi/2$$. Cụ thể, dùng $$u^{-2}=\int_0^\infty s e^{-su}\,ds$$ và định lý Tonelli (Tonelli's theorem), ta có

$$
\int_0^\infty\frac{1-\cos u}{u^2}\,du
=\int_0^\infty s\left(\frac1s-\frac{s}{s^2+1}\right)\,ds
=\int_0^\infty\frac{ds}{1+s^2}
=\frac{\pi}{2}.
$$

Đặt $$\kappa=\operatorname{Im}J_1(1)$$. Vì $$J_1(-1)=\overline{J_1(1)}$$, ta có

$$
J_1(t)=-\frac{\pi}{2}\lvert t\rvert+i\kappa t-it\log\lvert t\rvert.
$$

Thế $$c_+J_1(t)+c_-J_1(-t)$$ vào số mũ Lévy–Khintchine rồi gộp phần tuyến tính vào $$\delta=\ell+\kappa(c_+-c_-)$$. Với $$\gamma=\pi(c_++c_-)/2$$ và $$\beta=(c_+-c_-)/(c_++c_-)$$, số mũ trở thành

$$
\Psi(t)=i\delta t-\gamma\lvert t\rvert
-i\frac{2}{\pi}\beta\gamma\,t\log\lvert t\rvert.
$$

Đây là công thức ở $$\alpha=1$$. Số hạng logarit xuất hiện chính từ sự thay đổi ngưỡng cắt khi đổi biến.

**Chiều ngược lại**

Giả sử hàm đặc trưng có dạng trong định lý và ký hiệu số mũ trong công thức đó là $$\Psi(t)$$. Chọn $$b_n=n^{1/\alpha}$$. Khi $$\alpha\ne1$$, phần chứa $$\lvert t\rvert^\alpha$$ trong $$\Psi(b_nt)$$ bằng $$n$$ lần phần tương ứng trong $$\Psi(t)$$. Khi $$\alpha=1$$, dùng $$b_n=n$$ và $$\log\lvert nt\rvert=\log n+\log\lvert t\rvert$$ với $$t\ne0$$. Trong hai trường hợp, ta lần lượt thu được

$$
n\Psi(t)-\Psi(b_nt)=
\begin{cases}
it(n-b_n)\delta,&\alpha\ne1,\\[4pt]
it\,\dfrac{2}{\pi}\beta\gamma n\log n,&\alpha=1.
\end{cases}
$$

Các đẳng thức cũng đúng tại $$t=0$$. Ký hiệu hệ số của $$it$$ ở vế phải là $$a_n$$. Lấy hàm mũ hai vế cho $$\varphi_X(t)^n=e^{ita_n}\varphi_X(b_nt)$$. Hai vế lần lượt là hàm đặc trưng của $$S_n$$ và $$a_n+b_nX$$, nên hai biến cùng phân phối. Vậy phân phối của $$X$$ ổn định.

</details>

<details class="math-proof" markdown="block">
<summary>Cách chứng minh khác bằng giới hạn xác suất đuôi</summary>

Cách này xác định độ đo Lévy từ xác suất để một số hạng đã chuẩn hóa vượt quá một ngưỡng cố định. Ý tưởng theo dõi xác suất đuôi (tail probability) của từng số hạng trong dãy tổng đã chuẩn hóa được trình bày trong [bài giảng của Spodarev, mục 2.1](https://www.uni-ulm.de/fileadmin/website_uni_ulm/allgemein/Stable_Distributions.pdf#page=9). Ở đây, tổng chuẩn hóa có đúng phân phối của $$X$$ với mọi $$n$$. Ta suy ra giới hạn đuôi từ các độ đo hữu hạn đã xây dựng trong chứng minh Lévy–Khintchine ở trên.

**Xác định hệ số chuẩn hóa từ môđun của hàm đặc trưng**

Giả sử $$X$$ ổn định và không suy biến. Nhóm tổng $$S_{mn}$$ thành $$m$$ nhóm, mỗi nhóm gồm $$n$$ số hạng. Tính ổn định và tính duy nhất của hệ số tỉ lệ cho $$b_{mn}=b_m b_n$$. Để chứng minh $$b_n$$ tăng theo $$n$$, đặt

$$
L(t)=-\log\lvert\varphi_X(t)\rvert=-\operatorname{Re}\Psi(t),
\qquad
A(r)=\max_{\lvert t\rvert\le r}L(t).
$$

Logarit này xác định vì phân phối ổn định khả phân vô hạn, nên hàm đặc trưng không có điểm không. Nếu $$L$$ đồng nhất bằng không thì với $$X'$$ độc lập và cùng phân phối với $$X$$, hàm đặc trưng của $$X-X'$$ đồng nhất bằng một. Khi đó, $$X=X'$$ a.s. Do tính độc lập (independence), với mọi $$x$$ ta có $$F_X(x)(1-F_X(x))=0$$, nên phân phối của $$X$$ suy biến. Vậy tồn tại $$r>0$$ sao cho $$A(r)>0$$.

Lấy môđun trong đẳng thức của tổng ổn định cho $$L(b_n t)=nL(t)$$. Lấy giá trị lớn nhất trên $$\lvert t\rvert\le r$$, ta có $$A(b_n r)=nA(r)$$. Vì $$A$$ không giảm và $$A(r)>0$$ với một $$r$$, suy ra $$b_n>b_m$$ khi $$n>m$$. Do đó, $$b_n$$ là một dãy tăng nghiêm ngặt và có tính nhân. Cụ thể, đặt $$\rho=\log b_2/\log 2>0$$. Với mỗi $$n$$, so sánh $$n^k$$ với hai lũy thừa liên tiếp của $$2$$ cho

$$
b_2^{\lfloor k\log_2 n\rfloor}\le b_n^k
<b_2^{\lfloor k\log_2 n\rfloor+1}.
$$

Lấy logarit, chia cho $$k$$ rồi cho $$k\to\infty$$, ta được $$b_n=n^\rho$$. Đặt $$\alpha=1/\rho$$, khi đó $$b_n=n^{1/\alpha}$$ và $$b_n\to\infty$$.

**Thu lại các đuôi của độ đo Lévy từ xác suất đuôi**

Đặt

$$
Y_{n,j}=\frac{X_j-a_n/n}{b_n}.
$$

Với mỗi $$n$$, tổng của $$n$$ biến $$Y_{n,j}$$ cùng phân phối với $$X$$. Nếu $$\mu_n$$ là phân phối của $$Y_{n,1}$$ thì hàm đặc trưng của $$\mu_n$$ là $$e^{\Psi/n}$$. Theo định lý liên tục Lévy, $$Y_{n,1}$$ hội tụ theo phân phối (convergence in distribution) về hằng số không, do đó cũng hội tụ theo xác suất (convergence in probability) về không. Mặt khác, $$X_1/b_n\to0$$ a.s. Từ

$$
\frac{a_n}{n b_n}=\frac{X_1}{b_n}-Y_{n,1},
$$

suy ra dãy hằng số $$a_n/(n b_n)$$ tiến về không.

Nhắc lại độ đo hữu hạn $$M_n(dx)=n w(x)\mu_n(dx)$$ với $$w(x)=x^2/(1+x^2)$$. Chứng minh Lévy–Khintchine ở trên cho thấy dãy này chặt và có khối lượng bị chặn đều. Mỗi giới hạn yếu của một dãy con đều phải bằng

$$
M=v\delta_0+w\nu,
$$

vì nó cho cùng bộ ba Lévy–Khintchine duy nhất của $$X$$. Do đó, cả dãy $$M_n$$ hội tụ yếu đến $$M$$. Thật vậy, nếu tích phân của một hàm liên tục bị chặn không hội tụ đến tích phân theo $$M$$, ta có thể trích một dãy con vi phạm rồi trích tiếp một dãy con hội tụ yếu đến $$M$$, dẫn đến mâu thuẫn.

Với mỗi dấu $$+$$ hoặc $$-$$, đặt

$$
H_\pm(r)=\nu(\{x:\pm x>r\}),\qquad
T_\pm(u)=\mathbb P(\pm X>u),\qquad r,u>0.
$$

Tại mỗi điểm liên tục $$r$$ của $$H_\pm$$, ta có

$$
n\mathbb P(\pm Y_{n,1}>r)
=\int_{\{\pm x>r\}}\frac{1}{w(x)}\,M_n(dx)
\longrightarrow H_\pm(r).
$$

Lý do là hàm dưới dấu tích phân bằng không gần $$x=0$$, bị chặn, và chỉ có thể gián đoạn tại biên $$x=\pm r$$. Điểm liên tục của $$H_\pm$$ bảo đảm biên này có độ đo $$M$$ bằng không. Có thể áp dụng tiêu chuẩn hội tụ yếu bằng cách kẹp hàm chỉ thị của nửa đường thẳng giữa hai hàm liên tục, chuyển tuyến tính từ không lên một trong các khoảng nhỏ quanh biên.

Để chuyển từ $$Y_{n,1}$$ sang $$X_1/b_n$$, chọn $$\varepsilon>0$$ sao cho $$r-\varepsilon>0$$ và cả $$r-\varepsilon,r+\varepsilon$$ là điểm liên tục của $$H_\pm$$. Vì $$a_n/(n b_n)\to0$$, với $$n$$ đủ lớn,

$$
n\mathbb P(\pm Y_{n,1}>r+\varepsilon)
\le nT_\pm(b_n r)
\le n\mathbb P(\pm Y_{n,1}>r-\varepsilon).
$$

Cho $$n\to\infty$$ rồi cho $$\varepsilon\downarrow0$$. Tại mỗi điểm liên tục $$r$$, ta được

$$
nT_\pm(b_n r)\longrightarrow H_\pm(r).
$$

**Từ giới hạn đuôi đến quy luật lũy thừa**

Xét riêng một dấu và chọn một điểm liên tục $$r_0>0$$ của $$H_\pm$$. Với $$u$$ đủ lớn, lấy $$n$$ sao cho $$b_n r_0\le u<b_{n+1}r_0$$. Do $$b_n^\alpha=n$$ và $$T_\pm$$ không tăng,

$$
n r_0^\alpha T_\pm(b_{n+1}r_0)
\le u^\alpha T_\pm(u)
\le (n+1)r_0^\alpha T_\pm(b_n r_0).
$$

Hai cận cùng tiến đến $$C_\pm=r_0^\alpha H_\pm(r_0)$$ khi $$u\to\infty$$. Vì vậy, $$u^\alpha T_\pm(u)\to C_\pm$$. Xét tiếp dãy $$u=b_nr$$ tại một điểm liên tục bất kỳ của $$H_\pm$$. Giới hạn vừa tìm được cùng với $$nT_\pm(b_n r)\to H_\pm(r)$$ cho

$$
r^\alpha H_\pm(r)=C_\pm.
$$

Hai vế của $$H_\pm(r)=C_\pm r^{-\alpha}$$ đều liên tục phải, nên đẳng thức đúng với mọi $$r>0$$. Lấy hiệu các giá trị đuôi ở hai đầu mỗi khoảng, ta thu được

$$
\nu(dx)=
\frac{\alpha C_+\mathbf 1_{\{x>0\}}+\alpha C_-\mathbf 1_{\{x<0\}}}
     {\lvert x\rvert^{1+\alpha}}\,dx.
$$

Nếu $$C_++C_->0$$, điều kiện khả tích của độ đo Lévy gần không đòi hỏi $$\int_0^1 x^{1-\alpha}\,dx<\infty$$, nên $$\alpha<2$$. Trong trường hợp này, thành phần Gauss bằng không. Để thấy điều đó, lấy phần thực của công thức Lévy–Khintchine,

$$
\frac{L(t)}{t^2}=\frac v2+
\int_{\mathbb R\setminus\{0\}}\frac{1-\cos(tx)}{t^2}\,\nu(dx).
$$

Khi $$\lvert t\rvert\ge1$$, hàm dưới dấu tích phân bị chặn bởi $$\min\{x^2/2,2\}$$ và hội tụ về không tại mỗi $$x\ne0$$ khi $$\lvert t\rvert\to\infty$$. Vậy $$L(t)/t^2\to v/2$$. Mặt khác, dọc theo $$t=b_n$$, tính ổn định cho $$L(b_n)/b_n^2=n^{1-2/\alpha}L(1)\to0$$, nên $$v=0$$. Nếu $$C_+=C_-=0$$ thì $$\nu=0$$ và $$v>0$$ vì phân phối không suy biến. Khi đó, $$L(t)=vt^2/2$$, nên $$L(b_n)=nL(1)$$ cho $$b_n=\sqrt n$$ và $$\alpha=2$$.

**Thu được dạng hàm đặc trưng và kiểm tra chiều ngược lại**

Khi $$\alpha=2$$, số mũ chỉ gồm số hạng tuyến tính và số hạng Gauss, đúng với công thức của định lý. Với $$0<\alpha<2$$, thay mật độ vừa tìm được vào công thức Lévy–Khintchine. Hai tích phân trên nửa trục có đúng dạng đã tính ở bước 3 và bước 4 của cách chứng minh thứ nhất, với $$c_\pm=\alpha C_\pm$$. Suy ra công thức $$S_1$$, trong đó tham số bất đối xứng được xác định trực tiếp bởi hai đuôi

$$
\beta=\frac{C_+-C_-}{C_++C_-}.
$$

Ở chiều ngược lại, với số mũ $$\Psi$$ có dạng $$S_1$$, chọn $$b_n=n^{1/\alpha}$$. Khi $$\alpha\ne1$$, số hạng bậc $$\lvert t\rvert^\alpha$$ triệt tiêu trong hiệu $$n\Psi(t)-\Psi(b_nt)$$. Khi $$\alpha=1$$, dùng $$\log\lvert nt\rvert=\log n+\log\lvert t\rvert$$ để thấy hiệu cũng chỉ còn một số hạng tuyến tính thuần ảo. Cụ thể,

$$
n\Psi(t)-\Psi(b_nt)=
\begin{cases}
it(n-b_n)\delta,&\alpha\ne1,\\[4pt]
it\,\dfrac{2}{\pi}\beta\gamma n\log n,&\alpha=1.
\end{cases}
$$

Lấy hàm mũ và dùng tính duy nhất của hàm đặc trưng cho $$S_n\stackrel d=a_n+b_nX$$, trong đó $$a_n$$ là hệ số của $$it$$ trong công thức trên. Vì vậy, phân phối là ổn định.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Hệ số tỉ lệ và hằng số dịch chuyển của tổng các biến ổn định)</p>

Với phân phối ổn định theo cách tham số hóa trên, ta có

$$
b_n=n^{1/\alpha},\qquad
a_n=
\begin{cases}
(n-n^{1/\alpha})\delta, & \alpha\ne1,\\[4pt]
\dfrac{2}{\pi}\beta\gamma n\log n, & \alpha=1.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong cả hai trường hợp của công thức hàm đặc trưng, ta có $$\lvert\varphi_X(t)\rvert=\exp(-\gamma^\alpha\lvert t\rvert^\alpha)$$. Lấy môđun hai vế của đẳng thức đặc trưng cho tổng các biến ổn định, ta suy ra $$b_n^\alpha=n$$ vì $$b_n>0$$.

Khi $$\alpha\ne1$$, thay $$t$$ bằng $$b_nt$$ làm số hạng bậc $$\lvert t\rvert^\alpha$$ trong số mũ được nhân với $$n$$. Số hạng vị trí trở thành $$i\delta b_nt$$, trong khi số hạng tương ứng của $$\varphi_X(t)^n$$ là $$in\delta t$$. Vì vậy, thừa số hiệu chỉnh dịch chuyển là $$e^{it(n-b_n)\delta}$$.

Khi $$\alpha=1$$, ta có $$b_n=n$$ và $$\log\lvert nt\rvert=\log\lvert t\rvert+\log n$$ với $$t\ne0$$. So với số mũ của $$\varphi_X(t)^n$$, số mũ của $$\varphi_X(nt)$$ có thêm số hạng $$-i(2/\pi)\beta\gamma nt\log n$$. Nhân $$\varphi_X(nt)$$ với $$e^{it(2/\pi)\beta\gamma n\log n}$$ để bù lại phần chênh lệch, ta được đẳng thức cần chứng minh. Tại không, các hàm đặc trưng đều bằng một.

</details>

Chẳng hạn, phân phối ổn định đối xứng quanh không có hàm đặc trưng $$\varphi_X(t)=e^{-\gamma^\alpha\lvert t\rvert^\alpha}$$ và là phân phối ổn định nghiêm ngặt (strictly stable distribution). Với hệ số dương $$u,v$$ và hai biến độc lập $$X_1,X_2$$ cùng phân phối với $$X$$, nhân hai hàm đặc trưng sau khi đổi tỉ lệ cho

$$
uX_1+vX_2\stackrel d=(u^\alpha+v^\alpha)^{1/\alpha}X.
$$

### Ví dụ về phân phối Gauss, Cauchy và Lévy {#gaussian-cauchy-and-lévy-examples}

- **Gauss.** Nếu $$X\sim\mathcal N(0,1)$$, hàm đặc trưng là $$e^{-t^2/2}$$, ứng với $$\alpha=2$$. Do đó, $$S_n\stackrel d=\sqrt n\,X$$. Nếu $$X\sim\mathcal N(\mu,\sigma^2)$$, tính tương tự cho $$S_n\stackrel d=(n-\sqrt n)\mu+\sqrt n\,X$$.
- **Cauchy.** Mật độ Cauchy chuẩn là $$1/(\pi(1+x^2))$$ và hàm đặc trưng là $$e^{-\lvert t\rvert}$$. Nâng hàm đặc trưng lên lũy thừa bậc $$n$$ cho $$\varphi_X(nt)$$, nên $$S_n\stackrel d=nX$$ và $$\alpha=1$$. Vì vậy, trung bình mẫu (sample mean) $$S_n/n$$ có phân phối Cauchy chuẩn với mọi $$n$$. Cả $$\mathbb E[X^+]$$ và $$\mathbb E[X^-]$$ đều vô hạn vì $$\int_0^\infty x/(1+x^2)\,dx=\infty$$.
- **Lévy.** Trên $$x>0$$, mật độ Lévy chuẩn là $$e^{-1/(2x)}/(\sqrt{2\pi}\,x^{3/2})$$. Hàm đặc trưng của phân phối này là $$\exp[-\sqrt{\lvert t\rvert}(1-i\operatorname{sgn}(t))]$$, ứng với $$\alpha=1/2$$, $$\beta=1$$, $$\delta=0$$ và $$\gamma=1$$. Nâng hàm đặc trưng lên lũy thừa bậc $$n$$ cho $$\varphi_X(n^2t)$$, nên $$S_n\stackrel d=n^2X$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối ổn định có phương sai hữu hạn là phân phối Gauss)</p>

Nếu $$X$$ có phân phối ổn định không suy biến với kỳ vọng $$\mu$$ và phương sai hữu hạn $$\sigma^2$$ thì $$X\sim\mathcal N(\mu,\sigma^2)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ $$S_n\stackrel d=a_n+b_nX$$, so sánh phương sai hai vế cho $$n\sigma^2=b_n^2\sigma^2$$. Vì phân phối không suy biến nên $$\sigma^2>0$$, do đó $$b_n=\sqrt n$$. So sánh kỳ vọng hai vế, ta được $$n\mu=a_n+\sqrt n\,\mu$$, hay $$a_n=(n-\sqrt n)\mu$$.

Suy ra $$\frac{S_n-n\mu}{\sigma\sqrt n}\stackrel d=\frac{X-\mu}{\sigma}$$ với mọi $$n$$. Theo định lý giới hạn trung tâm (central limit theorem), phân phối của vế trái hội tụ đến $$\mathcal N(0,1)$$. Vì phân phối này giống nhau với mọi $$n$$, tính duy nhất của giới hạn cho thấy $$(X-\mu)/\sigma$$ có phân phối chuẩn tắc. Xem [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/#the-classical-central-limit-theorem' | relative_url }}).

</details>

Tổng quát hơn, **định lý giới hạn trung tâm tổng quát** (generalized central limit theorem) phát biểu rằng nếu tổng các biến độc lập cùng phân phối, sau khi dịch chuyển và đổi tỉ lệ, hội tụ theo phân phối đến một giới hạn không suy biến thì giới hạn đó có phân phối ổn định. Ngược lại, mỗi phân phối ổn định không suy biến đều có thể là một giới hạn như vậy. Chỉ cần chọn các số hạng độc lập cùng có phân phối ổn định đang xét thì $$(S_n-a_n)/b_n$$ đã có đúng phân phối đó với mọi $$n$$. **Miền hấp dẫn** (domain of attraction) của một phân phối ổn định là họ những phân phối ban đầu mà các tổng tương ứng hội tụ về phân phối ổn định ấy sau khi chọn cách dịch chuyển và đổi tỉ lệ phù hợp.

## Phân phối khả phân vô hạn (infinitely divisible distribution) {#infinitely-divisible-distributions}

Tính khả phân vô hạn bắt đầu từ một phân phối cho trước của tổng. Với mỗi số lượng số hạng, ta tìm một phân phối chung sao cho tổng các biến độc lập có đúng phân phối đã cho.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối khả phân vô hạn)</p>

Một độ đo xác suất $$\mu$$ trên $$\mathbb R$$ gọi là **khả phân vô hạn** nếu với mỗi số nguyên $$n\ge1$$, tồn tại một độ đo xác suất $$\mu_n$$ trên $$\mathbb R$$ sao cho

$$
\mu=\mu_n^{*n}.
$$

Ký hiệu $$\mu_n^{*n}$$ chỉ tích chập $$n$$ lần của $$\mu_n$$ với chính nó. Đây là phân phối của tổng $$n$$ biến ngẫu nhiên độc lập cùng có phân phối $$\mu_n$$. Phân phối $$\mu_n$$ có thể phụ thuộc vào $$n$$ và được gọi là **căn tích chập bậc** $$n$$ của $$\mu$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tiêu chuẩn theo hàm đặc trưng)</p>

Một phân phối có hàm đặc trưng $$\varphi$$ là khả phân vô hạn khi và chỉ khi với mọi $$n\ge1$$, tồn tại một hàm đặc trưng $$\psi_n$$ thỏa mãn

$$
\varphi(t)=\bigl[\psi_n(t)\bigr]^n\qquad\forall t\in\mathbb R.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$\mu=\mu_n^{*n}$$, chọn $$\psi_n$$ là hàm đặc trưng của $$\mu_n$$. Công thức tích cho hàm đặc trưng của tổng các biến độc lập cho đẳng thức cần chứng minh. Ngược lại, lấy $$n$$ biến độc lập cùng có phân phối xác định bởi $$\psi_n$$. Tổng của chúng có hàm đặc trưng $$\psi_n^n=\varphi$$. Tính duy nhất của hàm đặc trưng cho thấy tổng có phân phối $$\mu$$. Xem phần [Hàm đặc trưng và cách xác định phân phối]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính đóng dưới phép biến đổi affine và phép cộng các biến độc lập)</p>

Nếu $$X$$ có phân phối khả phân vô hạn thì $$a+bX$$ cũng có tính chất này với mọi hằng số thực $$a,b$$. Nếu $$X$$ và $$Y$$ độc lập và đều có phân phối khả phân vô hạn thì $$X+Y$$ cũng có phân phối khả phân vô hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$n$$ và viết $$X\stackrel d=X_{n,1}+\cdots+X_{n,n}$$ với các số hạng độc lập cùng phân phối. Khi đó,

$$
a+bX\stackrel d=\sum_{j=1}^n(a/n+bX_{n,j}).
$$

Các số hạng sau biến đổi vẫn độc lập và cùng phân phối.

Để xét tổng, chọn hai dãy $$X_{n,1},\ldots,X_{n,n}$$ và $$Y_{n,1},\ldots,Y_{n,n}$$. Trong mỗi dãy, các số hạng độc lập và cùng phân phối. Chọn sao cho hai tổng có phân phối tương ứng của $$X$$ và $$Y$$, đồng thời hai dãy độc lập với nhau. Khi đó, cặp tổng của hai dãy có cùng phân phối với $$(X,Y)$$. Ghép các số hạng có cùng chỉ số, ta được

$$
X+Y\stackrel d=\sum_{j=1}^n(X_{n,j}+Y_{n,j}).
$$

Các tổng theo cặp là các biến độc lập cùng phân phối. Phân phối chung của chúng là căn tích chập cần tìm với mỗi $$n$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Phân phối ổn định là khả phân vô hạn)</p>

Mọi phân phối ổn định đều khả phân vô hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cố định $$n$$ và lấy $$X_1,\ldots,X_n$$ độc lập cùng phân phối với biến ổn định $$X$$. Theo tính ổn định, $$\sum_{j=1}^n X_j\stackrel d=a_n+b_nX$$ với $$b_n>0$$. Đặt $$Y_{n,j}=(X_j-a_n/n)/b_n$$. Các biến mới độc lập, cùng phân phối và thỏa mãn

$$
\sum_{j=1}^nY_{n,j}
=\frac{\sum_{j=1}^nX_j-a_n}{b_n}\stackrel d=X.
$$

Do đó, phân phối của $$Y_{n,1}$$ là căn tích chập bậc $$n$$ của phân phối của $$X$$.

</details>



## Phân phối chuỗi lũy thừa {#power-series-distributions}

Một họ phân phối chuỗi lũy thừa được xây dựng từ một dãy hệ số không âm cố định. Tham số điều chỉnh trọng số tại từng số nguyên, còn tổng của chuỗi cho hằng số dùng để chuẩn hóa các trọng số thành xác suất.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuỗi lũy thừa)</p>

Cho $$a_0,a_1,\ldots$$ là các hệ số không âm, trong đó có ít nhất một hệ số dương. Giả sử chuỗi lũy thừa

$$
g(t)=\sum_{n=0}^{\infty}a_nt^n
$$

có bán kính hội tụ $$r>0$$. Với $$0<\theta<r$$, **phân phối chuỗi lũy thừa** (power series distribution) có hàm chuẩn hóa $$g$$ và tham số $$\theta$$ được xác định bởi hàm khối xác suất

$$
p_\theta(n)=\mathbb P_\theta(N=n)=\frac{a_n\theta^n}{g(\theta)},
\qquad n\in\mathbb N_0=\{0,1,\ldots\}.
$$

Ta cũng có thể chọn $$\theta=0$$ khi $$a_0>0$$. Trong trường hợp này, số hạng hằng của chuỗi được lấy bằng $$a_0$$.

</div>

Với $$0<\theta<r$$, chuỗi hội tụ và có ít nhất một số hạng dương, nên $$0<g(\theta)<\infty$$. Các xác suất không âm và có tổng bằng một. Khi $$\theta$$ dương, tập các giá trị có xác suất dương gồm những chỉ số thỏa $$a_n>0$$. Khi có thể chọn $$\theta=0$$, toàn bộ xác suất tập trung tại điểm không. Tại mỗi số nguyên $$m\ge0$$, CDF là tổng riêng (partial sum) sau khi chuẩn hóa.

$$
F_\theta(m)=\frac{\sum_{n=0}^m a_n\theta^n}{g(\theta)}.
$$

### Hàm sinh và moment giai thừa (factorial moment) {#generating-functions-and-factorial-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh xác suất, kỳ vọng và phương sai)</p>

Với $$0<\theta<r$$, hàm sinh xác suất (probability generating function, PGF) được cho bởi

$$
P_\theta(s)=\mathbb E_\theta[s^N]=\frac{g(\theta s)}{g(\theta)}
\qquad s\in\mathbb R,\ \lvert\theta s\rvert<r.
$$

Ký hiệu $$(N)_k=N(N-1)\cdots(N-k+1)$$ là **giai thừa giảm** (falling factorial) bậc $$k\ge1$$. Khi đó, moment giai thừa được tính bởi

$$
\mathbb E_\theta[(N)_k]=\frac{\theta^k g^{(k)}(\theta)}{g(\theta)}.
$$

Đặc biệt, ta có các công thức kỳ vọng và phương sai sau.

$$
\begin{aligned}
\mathbb E_\theta[N]
&=\theta\frac{g'(\theta)}{g(\theta)},\\
\operatorname{Var}_\theta(N)
&=\theta\frac{g'(\theta)}{g(\theta)}
+\theta^2\left[
\frac{g''(\theta)}{g(\theta)}
-\left(\frac{g'(\theta)}{g(\theta)}\right)^2
\right].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nhân từng xác suất $$p_\theta(n)$$ với $$s^n$$ rồi cộng theo $$n$$. Tử số thu được chính là chuỗi của $$g(\theta s)$$, hội tụ tuyệt đối dưới điều kiện đã nêu.

Vì $$s=1$$ nằm trong miền hội tụ của chuỗi $$P_\theta$$, ta có thể lấy đạo hàm từng số hạng tại điểm này. Đạo hàm bậc $$k$$ tại $$1$$ bằng $$\sum_{n\ge k}(n)_k p_\theta(n)=\mathbb E_\theta[(N)_k]$$. Mặt khác, lấy đạo hàm của $$g(\theta s)/g(\theta)$$ cho biểu thức đóng của moment giai thừa. Xem phần [Hàm sinh xác suất]({{ '/vi/writing/probability/expectation/#probability-generating-function' | relative_url }}).

Với $$k=1$$, công thức cho kỳ vọng. Với $$k=2$$, dùng $$N^2=N(N-1)+N$$ để suy ra $$\mathbb E_\theta[N^2]=\theta^2g''(\theta)/g(\theta)+\mathbb E_\theta[N]$$. Lấy moment bậc hai trừ bình phương kỳ vọng, ta được phương sai.

</details>

Hàm sinh moment là $$M_\theta(u)=g(\theta e^u)/g(\theta)$$ khi $$\theta e^u<r$$. Hàm hữu hạn trong một lân cận của không, nên mọi moment thô đều hữu hạn. Khi có thể chọn $$\theta=0$$, biến ngẫu nhiên bằng không với xác suất một. Các hàm sinh khi đó đều bằng $$1$$ và mọi moment bậc dương đều bằng không.

### Tổng các biến có cùng tham số {#sums-with-a-common-parameter}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đóng dưới phép cộng các biến độc lập có cùng tham số)</p>

Giả sử $$N_1$$ và $$N_2$$ độc lập, có phân phối chuỗi lũy thừa với các hàm chuẩn hóa tương ứng $$g_1,g_2$$, các bán kính hội tụ $$r_1,r_2$$ và cùng tham số $$0<\theta<\min\{r_1,r_2\}$$. Khi đó, $$N_1+N_2$$ có phân phối chuỗi lũy thừa với hàm chuẩn hóa $$g_1g_2$$ và tham số $$\theta$$. Đặc biệt, tổng của $$m$$ biến độc lập cùng có một phân phối trong họ này có hàm chuẩn hóa $$g^m$$ tại cùng giá trị tham số.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo công thức tích Cauchy, chuỗi của tích $$g_1g_2$$ có các hệ số không âm, đồng thời cho giá trị hữu hạn và dương tại $$\theta$$. Với $$0\le s\le1$$, tính độc lập và công thức hàm sinh xác suất cho

$$
\mathbb E[s^{N_1+N_2}]
=\frac{g_1(\theta s)}{g_1(\theta)}
 \frac{g_2(\theta s)}{g_2(\theta)}
=\frac{(g_1g_2)(\theta s)}{(g_1g_2)(\theta)}.
$$

Hàm sinh xác suất này trùng với hàm sinh của phân phối chuỗi lũy thừa có hàm chuẩn hóa $$g_1g_2$$. Vì hàm sinh xác suất xác định duy nhất phân phối, ta được kết luận cho tổng hai biến. Lặp lại lập luận cho tổng $$m$$ biến.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
