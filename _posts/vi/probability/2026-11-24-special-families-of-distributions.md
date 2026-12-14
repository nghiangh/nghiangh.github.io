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

Bài này đi sâu vào các họ phân phối để thuận tiện cho việc phân tích các phân phối thường gặp và các quá trình ngẫu nhiên trong những bài sau. Sinh viên có thể bỏ qua bài này ở lượt đọc đầu tiên.

## Họ phân phối vị trí–tỉ lệ {#location-scale-families}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Họ phân phối vị trí–tỉ lệ)</p>

Xác định biến ngẫu nhiên giá trị thực $$Z$$ với CDF $$G$$. Các phân phối của

$$
X=a+bZ,\qquad a\in\mathbb R,\quad b>0,
$$

hình thức **địa điểm – scale family** được tạo ra bởi phân phối $$Z$$. Các tham số $$a$$ là **vị trí** và $$b$$ là **quy mô**. Việc sửa chữa $$b=1$$ cho ra một họ vị trí. Việc sửa $$a=0$$ cho ra một họ quy mô.

</div>

Thêm $$a$$ thay đổi tất cả các giá trị bằng cùng một số tiền. Tăng bằng $$b$$ kéo dài mọi khoảng cách giữa các giá trị bằng cùng một nhân tố. Ví dụ, chuyển đổi một thước đo Celsius $$Z$$ thành Fahrenheit sử dụng $$X=32+(9/5)Z$$. Yêu cầu $$b>0$$ giữ lại trật tự của các giá trị. Địa điểm $$a$$ chỉ bằng với trung bình khi $$Z$$ có trung bình bằng không.

### Hàm phân phối, mật độ, khối xác suất và phân vị {#cdf-density-mass-and-quantiles}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối qua phép biến đổi vị trí–tỉ lệ)</p>

Để $$X=a+bZ$$ với $$b>0$$. CDF của nó là $$F_X(x)=G((x-a)/b)$$. Nếu $$Z$$ có mật độ Lebesgue $$g$$, thì $$X$$ có mật độ

$$
f_X(x)=\frac{1}{b}g\!\left(\frac{x-a}{b}\right).
$$

Nếu $$Z$$ có một phân phối riêng biệt với PMF $$p_Z(z)=\mathbb P(Z=z)$$, thì $$p_X(x)=p_Z((x-a)/b)$$. Với số lượng $$Q_W(p)=\inf\{x:F_W(x)\ge p\}$$ tổng quát cho $$0<p<1$$,

$$
Q_X(p)=a+bQ_Z(p).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Bởi vì $$b>0$$, sự kiện $$a+bZ\le x$$ tương đương với $$Z\le(x-a)/b$$. Lấy xác suất cho CDF. Sự bình đẳng tương tự của các biến cố với $$=$$ thay vì $$\le$$ cho ra PMF.

Nếu $$Z$$ có mật độ, bắt đầu với $$\mathbb P(u<X\le v)=\int_{(u-a)/b}^{(v-a)/b}g(z)\,dz$$. Thay thế $$z=(x-a)/b$$ cho phần tích của $$f_X$$ trên $$(u,v]$$. Sự thay thế tương tự tạo ra một tổng tích hợp, vì vậy các xác suất khoảng cách xác định phân phối. Xem [Variable ngẫu nhiên · Chuyển đổi một biến ngẫu nhiên]({{ '/vi/writing/probability/random-variable/#transforming-a-random-variable' | relative_url }}).

Đối với các quantile, bộ $$\{x:F_X(x)\ge p\}$$ bao gồm các giá trị $$a+bz$$, trong đó $$G(z)\ge p$$. Một ánh xạ có liên quan tích cực đưa số lượng tối thiểu của tập hợp giá trị $$z$$ này lên $$a+bQ_Z(p)$$. Chứng minh này cũng áp dụng cho CDF với nhảy.

</details>

Trên biểu đồ mật độ, $$b>1$$ kéo dài trục ngang bằng $$b$$ và giảm chiều cao bằng $$1/b$$, bảo tồn tổng diện tích. Công thức PMF bảo tồn khối lượng tại mỗi điểm tương ứng.

### Mômen và phép chuẩn hóa {#moments-and-standardization}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen dưới một biến đổi quy mô vị trí)</p>

Để $$X=a+bZ$$ với $$b>0$$. Bất cứ khi nào những mômen tương ứng là hữu hạn,

$$
\mathbb E[X]=a+b\mathbb E[Z],\qquad
\operatorname{Var}(X)=b^2\operatorname{Var}(Z),\qquad
\operatorname{sd}(X)=b\operatorname{sd}(Z).
$$

Đối với số nguyên $$k\ge1$$ với $$\mathbb E[\lvert Z\rvert^k]<\infty$$,

$$
\begin{aligned}
\mathbb E[X^k]&=\sum_{j=0}^k\binom{k}{j}a^{k-j}b^j\mathbb E[Z^j],\\
\mathbb E[(X-\mathbb E[X])^k]&=b^k\mathbb E[(Z-\mathbb E[Z])^k].
\end{aligned}
$$

Nếu $$0<\operatorname{Var}(Z)<\infty$$, các biến tiêu chuẩn được đồng ý về điểm,

$$
\frac{X-\mathbb E[X]}{\operatorname{sd}(X)}
=\frac{Z-\mathbb E[Z]}{\operatorname{sd}(Z)}.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự tuyến tính của kỳ vọng cho phép trung bình. Khi trừ trung bình đó, ta sẽ có $$X-\mathbb E[X]=b(Z-\mathbb E[Z])$$. Tăng cả hai bên lên lực $$k$$ và đưa ra kỳ vọng cho ra công thức mômen trung tâm, bao gồm sự khác biệt khi $$k=2$$. Lấy gốc vuông tích cực của nó sẽ đưa ra sự lệch tiêu chuẩn. Chia danh tính trung tâm bằng $$b\operatorname{sd}(Z)$$ cho phép bình đẳng các biến tiêu chuẩn hóa. Đối với mômen thô, mở rộng $$(a+bZ)^k$$ bằng định lý binomial và lấy kỳ vọng từ từ.

</details>

Do đó, sự ngơ và kurtosis, khi hữu hạn và được định nghĩa, vẫn giống nhau trong một họ quy mô địa điểm. Quy tắc afine cho hàm đặc trưng là $$\varphi_X(t)=e^{ita}\varphi_Z(bt)$$, và quy tắc MGF tương tự là $$M_X(t)=e^{ta}M_Z(bt)$$ bất cứ khi nào $$M_Z(bt)$$ là hữu hạn. Cả hai đều theo sau bằng cách lấy yếu tố tăng trưởng liên tục bên ngoài kỳ vọng. Xem [kỳ vọng · Các hàm đặc trưng]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

### Các phân phối cùng kiểu {#distributions-of-the-same-type}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính tương đương qua biến đổi vị trí–tỉ lệ)</p>

Hai phân phối là cùng loại nếu một là phân phối $$a+bZ$$ cho biến $$Z$$ với phân phối khác và khoảng $$a\in\mathbb R$$, $$b>0$$. Đây là một mối quan hệ tương đương, và các lớp tương đương của nó là các gia đình quy mô vị trí.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Việc chuyển đổi danh tính sử dụng $$a=0$$ và $$b=1$$. Phản ngược của $$z\mapsto a+bz$$ là $$x\mapsto-a/b+x/b$$, cũng có nghiêng tích cực. Tạo ra $$z\mapsto c+dz$$ tiếp theo là $$x\mapsto a+bx$$ đưa ra $$z\mapsto(a+bc)+(bd)z$$ với $$bd>0$$. Ba sự kiện này cho phản xạ, đối xứng và chuyển động, tương ứng.

</details>

### Ví dụ {#examples}

- **- Thường thì vậy.** Nếu là $$Z\sim\mathcal N(0,1)$$, thì là $$a+bZ\sim\mathcal N(a,b^2)$$ theo công thức mật độ. Ở đây vị trí là trung bình và quy mô là lệch chuẩn.
- **Giống đồng phục trong khoảng.** Nếu $$Z\sim\operatorname{Unif}(0,1)$$ và $$u<v$$, thì $$X=u+(v-u)Z$$ có mật độ $$1/(v-u)$$ trên $$(u,v)$$ và không ở nơi khác. Các tham số vị trí của nó là điểm cuối dưới $$u$$ và thang đo của nó là độ dài khoảng cách $$v-u$$.
- **Tự phát triển.** Nếu $$Z$$ có mật độ $$e^{-z}$$ cho $$z>0$$, thì $$X=bZ$$ có mật độ $$b^{-1}e^{-x/b}$$ cho $$x>0$$. Điều này cho ra một họ thang với thang $$b$$, hoặc tỷ lệ $$1/b$$.

## Họ phân phối vị trí–tỉ lệ trên thang logarit {#location-scale-families-on-the-log-scale}

Đối với một biến tích cực $$T$$, ta có thể đặt mô hình quy mô vị trí trên $$\log T$$, nơi $$\log$$ biểu thị logaritm tự nhiên. Với một phân phối tham chiếu cố định cho $$Z$$, điều này có nghĩa là

$$
\log T=a+bZ,\qquad T=e^{a+bZ}=e^a e^{bZ},\qquad a\in\mathbb R,\ b>0.
$$

Đối với cố định $$b$$, thay đổi $$a$$ nhân $$T$$ bằng một liên tục. Thay đổi $$b$$ kéo dài hoặc nén phân phối của $$\log T$$ xung quanh $$a$$. Trên quy mô ban đầu, thay đổi $$b$$ có thể thay đổi hình dạng phân phối.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (CDF, mật độ và lượng trên thang log)</p>

Nếu $$T=e^{a+bZ}$$ và $$Z$$ có CDF $$G$$, thì đối với $$x>0$$,

$$
F_T(x)=G\!\left(\frac{\log x-a}{b}\right),\qquad
Q_T(p)=\exp\bigl(a+bQ_Z(p)\bigr)\quad(0<p<1).
$$

Nếu $$Z$$ cũng có một PDF $$g$$, thì

$$
f_T(x)=\frac{1}{bx}g\!\left(\frac{\log x-a}{b}\right),\qquad x>0.
$$

Cả CDF và PDF, khi nó tồn tại, đều là không cho $$x\le0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$x>0$$, lấy logarithm trong $$T\le x$$ và chia bằng $$b>0$$ sẽ tạo ra sự kiện $$Z\le(\log x-a)/b$$. Lấy xác suất cho CDF.

Ánh xạ ngược từ $$x$$ đến $$Z$$ là $$x\mapsto(\log x-a)/b$$ và dẫn xuất của nó là $$1/(bx)$$. Thay thế ngược này thành công thức chuyển đổi mật độ một chiều.

Ánh xạ $$z\mapsto e^{a+bz}$$ đang tăng lên và liên tục, vì vậy nó đưa ra infimum xác định $$p$$ quantile của $$Z$$ đến infimum xác định $$p$$ quantile của $$T$$.

</details>

### Ví dụ về phân phối log-chuẩn {#example-the-lognormal-distribution}

Hãy lấy $$Z\sim\mathcal N(0,1)$$, nghĩa là $$\log T=a+bZ\sim\mathcal N(a,b^2)$$. Vậy $$T$$ có **phân phối lognormal** với mật độ

$$
f_T(x)=\frac{1}{bx\sqrt{2\pi}}
\exp\!\left(-\frac{(\log x-a)^2}{2b^2}\right),\qquad x>0.
$$

Vì trung bình bình bình thường tiêu chuẩn là không, trung bình của $$T$$ là $$e^a$$. MGF $$\mathbb E[e^{tZ}]=e^{t^2/2}$$ bình thường cho ra $$\mathbb E[T^k]=e^{ka+k^2b^2/2}$$ cho $$k$$ thực. Thu nhập $$k=1,2$$

$$
\mathbb E[T]=e^{a+b^2/2},\qquad
\operatorname{Var}(T)=e^{2a+b^2}(e^{b^2}-1).
$$

Các tham số $$a$$ là trung bình của $$\log T$$. Các tham số $$b$$ là lệch tiêu chuẩn của nó. Trên thang điểm ban đầu, $$e^a$$ là thang điểm nhân và $$b$$ kiểm soát hình dạng.

## Phân phối ổn định {#stable-distributions}

Gia đình quy mô vị trí của một phân phối bao gồm các phiên bản chuyển đổi và quy mô lại. Một phân phối là **ổn định** nếu thêm bản sao độc lập cho một thành viên khác của cùng một họ. Đây là một danh tính chính xác trong phân phối cho mỗi kích thước mẫu.

### Tính ổn định qua phép cộng {#stability-under-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối ổn định và nghiêm ngặt)</p>

Hãy để $$X$$ giá trị thực và không suy thoái, nghĩa là phân phối của nó không tập trung vào một điểm. Cho $$X_1,X_2,\ldots$$ là bản sao độc lập của $$X$$ và đặt $$S_n=X_1+\cdots+X_n$$. Phân phối $$X$$ là **ổn định** nếu cho mỗi $$n\ge1$$ có các định vị $$a_n\in\mathbb R$$ và $$b_n>0$$ như vậy

$$
S_n\stackrel d=a_n+b_nX,
\qquad\text{equivalently}\qquad
\frac{S_n-a_n}{b_n}\stackrel d=X.
$$

Các định vị $$a_n$$ và $$b_n$$ là các định vị **tập trung** và **quy mô**. Phân phối là **ổn định nghiêm ngặt** nếu $$a_n=0$$ cho tất cả $$n$$.

</div>

Những định vị này là duy nhất. Chọn $$0<p<q<1$$ như là $$Q_X(p)<Q_X(q)$$, điều này có thể bởi vì phân phối không bị suy thoái. Công thức số lượng trên cho $$Q_{S_n}(q)-Q_{S_n}(p)=b_n(Q_X(q)-Q_X(p))$$, xác định $$b_n$$. Sau đó $$Q_{S_n}(p)=a_n+b_nQ_X(p)$$ xác định $$a_n$$.

### Hàm đặc trưng và chỉ số ổn định {#characteristic-function-and-the-stability-index}

Hãy nhớ lại từ [Kỳ vọng]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}) rằng $$\varphi_X(t)=\mathbb E[e^{itX}]$$ xác định phân phối của $$X$$, và hàm đặc trưng của một số lượng các biến độc lập là sản phẩm của các hàm đặc trưng của chúng. Do đó, danh tính xác định cho sự ổn định tương đương với

$$
\varphi_X(t)^n=e^{ita_n}\varphi_X(b_nt)
\qquad\text{for every }t\in\mathbb R\text{ and }n\ge1.
$$

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hình thức hàm đặc trưng của một phân phối ổn định)</p>

Một phân phối thực không suy thoái ổn định nếu và chỉ khi, trong các tham số $$S_1$$, hàm đặc trưng của nó có hình thức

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

Ở đây $$0<\alpha\le2$$ là **Chỉ số ổn định**, $$-1\le\beta\le1$$ là tham số độ lệch, $$\gamma>0$$ là quy mô, và $$\delta\in\mathbb R$$ là vị trí trong tham số này. Tại $$t=0$$ hàm bằng $$1$$, sử dụng $$t\log\lvert t\rvert=0$$ ở đó. Ở $$\alpha=2$$, các tham số sự khuyết điểm giảm.

</div>

Ta sử dụng mô tả cổ điển ở đây. Để chứng minh, xem [Phân phối ổn định, Phần 2.1](https://www.uni-ulm.de/fileadmin/website_uni_ulm/allgemein/Stable_Distributions.pdf). Công thức dưới đây cho thấy cách đặc trưng cung cấp sự trung tâm và quy mô chính xác của một tổng.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tăng quy mô và tập trung tổng các biến ổn định)</p>

Đối với một phân phối ổn định trong các tham số trên,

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

Trong cả hai trường hợp, $$\lvert\varphi_X(t)\rvert=\exp(-\gamma^\alpha\lvert t\rvert^\alpha)$$. Lấy các giá trị tuyệt đối trong danh tính cho tổng các biến ổn định sẽ đưa ra $$b_n^\alpha=n$$, vì là $$b_n>0$$.

Khi $$\alpha\ne1$$, thay thế $$t$$ bằng $$b_nt$$ nhân thời gian thứ tự $$\lvert t\rvert^\alpha$$ trong nhân tố bằng $$n$$. Thuật ngữ vị trí trở thành $$i\delta b_nt$$, trong khi ở $$\varphi_X(t)^n$$ nó là $$in\delta t$$. Do đó, yếu tố trung tâm là $$e^{it(n-b_n)\delta}$$.

Khi $$\alpha=1$$, ta có $$b_n=n$$ và $$\log\lvert nt\rvert=\log\lvert t\rvert+\log n$$ cho $$t\ne0$$. Trong nhân số $$\varphi_X(nt)$$, điều này thêm thuật ngữ $$-i(2/\pi)\beta\gamma nt\log n$$ tương đối với nhân số $$\varphi_X(t)^n$$. Bội nhân bằng $$e^{it(2/\pi)\beta\gamma n\log n}$$ phục hồi bình đẳng. Ở 0 cả hai hàm đặc trưng đều bằng một.

</details>

Ví dụ, một phân phối ổn định đối xứng với không có $$\varphi_X(t)=e^{-\gamma^\alpha\lvert t\rvert^\alpha}$$ và là rất ổn định. Đối với trọng lượng tích cực $$u,v$$ và bản sao độc lập $$X_1,X_2$$, nhân các hàm đặc trưng quy mô của chúng sẽ là $$uX_1+vX_2\stackrel d=(u^\alpha+v^\alpha)^{1/\alpha}X$$.

### Ví dụ về phân phối Gauss, Cauchy và Lévy {#gaussian-cauchy-and-lévy-examples}

- **Gaussian.** Đối với $$X\sim\mathcal N(0,1)$$, hàm đặc trưng là $$e^{-t^2/2}$$, dẫn đến $$\alpha=2$$ và $$S_n\stackrel d=\sqrt n\,X$$. Đối với $$X\sim\mathcal N(\mu,\sigma^2)$$, tính toán tương tự sẽ đưa ra $$S_n\stackrel d=(n-\sqrt n)\mu+\sqrt n\,X$$.
- **- Thậm chí là thằng nhóc.** Độ dày đặc Cauchy tiêu chuẩn là $$1/(\pi(1+x^2))$$ và hàm đặc trưng của nó là $$e^{-\lvert t\rvert}$$. Tăng nó lên $$n$$th năng lượng sẽ là $$\varphi_X(nt)$$, do đó $$S_n\stackrel d=nX$$ và $$\alpha=1$$. Do đó, trung bình mẫu $$S_n/n$$ có phân phối Cauchy tiêu chuẩn cho mỗi $$n$$. Cả $$\mathbb E[X^+]$$ và $$\mathbb E[X^-]$$ đều khác nhau, kể từ năm $$\int_0^\infty x/(1+x^2)\,dx=\infty$$.
- **Lévy.** Độ dày đặc Lévy tiêu chuẩn trên $$x>0$$ là $$e^{-1/(2x)}/(\sqrt{2\pi}\,x^{3/2})$$. Hàm đặc trưng của nó là $$\exp[-\sqrt{\lvert t\rvert}(1-i\operatorname{sgn}(t))]$$, tương ứng với $$\alpha=1/2$$, $$\beta=1$$, $$\delta=0$$ và $$\gamma=1$$. Tăng nó lên $$n$$th năng lượng sẽ là $$\varphi_X(n^2t)$$, do đó $$S_n\stackrel d=n^2X$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Một phân phối ổn định của sự biến đổi hữu hạn là Gaussian)</p>

Nếu $$X$$ có một phân phối ổn định không suy thoái với trung bình $$\mu$$ và biến số hữu hạn $$\sigma^2$$, thì $$X\sim\mathcal N(\mu,\sigma^2)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Kể từ $$S_n\stackrel d=a_n+b_nX$$, so sánh các biến thể mang lại $$n\sigma^2=b_n^2\sigma^2$$. Đây là $$\sigma^2>0$$ theo nondegeneration, do đó $$b_n=\sqrt n$$. Các phương tiện so sánh sau đó đưa ra $$n\mu=a_n+\sqrt n\,\mu$$, hoặc $$a_n=(n-\sqrt n)\mu$$.

Do đó, $$\frac{S_n-n\mu}{\sigma\sqrt n}\stackrel d=\frac{X-\mu}{\sigma}$$ cho mỗi $$n$$. [CLT cổ điển]({{ '/vi/writing/probability/central-limit-theorem/#the-classical-central-limit-theorem' | relative_url }}) nói rằng phân phối bên trái hội tụ với $$\mathcal N(0,1)$$. Vì nó giống nhau cho mỗi $$n$$, tính duy nhất của giới hạn xác định $$(X-\mu)/\sigma$$ là tiêu chuẩn bình thường.

</details>

Nói chung hơn, **định lý giới hạn trung tâm tổng quát** nói rằng một giới hạn không suy biến trong phân phối các tổng IID trung tâm và quy mô phải ổn định. Ngược lại, bất kỳ phân phối ổn định không suy thoái nào cũng có thể xuất hiện như một giới hạn như vậy. Đối với ngược lại, chỉ cần lấy bản sao IID từ chính phân phối ổn định. Vậy $$(S_n-a_n)/b_n$$ đã có phân phối đó ở mỗi $$n$$. Khu vực thu hút của một phân phối ổn định là bộ sưu tập các phân phối ban đầu mà một số tập trung và quy mô cho phép phân phối hạn chế đó.

## Phân phối khả phân vô hạn {#infinitely-divisible-distributions}

Sự ổn định bắt đầu với các bản sao độc lập của một phân phối nhất định và hỏi liệu tổng số của chúng có thuộc về cùng một họ quy mô địa điểm không. Sự chia cắt vô hạn bắt đầu với phân phối tổng và hỏi liệu nó có thể được lấy lại từ bất kỳ số lượng quy định của các tập hợp độc lập với một phân phối đồng thời không.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối khả phân vô hạn)</p>

Một phân phối xác suất $$\mu$$ trên $$\mathbb R$$ là **không bao giờ phân chia** nếu cho mỗi số nguyên $$n\ge1$$ có một phân phối xác suất $$\mu_n$$ trên $$\mathbb R$$ như vậy

$$
\mu=\mu_n^{*n}.
$$

Ở đây $$\mu_n^{*n}$$ là sự xoay quanh $$n$$ lần của $$\mu_n$$ với chính nó, hoặc tương đương với phân phối tổng của $$n$$ biến ngẫu nhiên độc lập với phân phối đồng thời $$\mu_n$$. Phân phối $$\mu_n$$ có thể phụ thuộc vào $$n$$ và được gọi là **$$n$$th convolutions root** của $$\mu$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Nguy cơ hàm đặc trưng)</p>

Một phân phối với hàm đặc trưng $$\varphi$$ là không thể chia bất tận nếu và chỉ khi cho mỗi $$n\ge1$$ có một hàm đặc trưng $$\psi_n$$ như vậy

$$
\varphi(t)=\bigl[\psi_n(t)\bigr]^n\qquad\text{for every }t\in\mathbb R.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$\mu=\mu_n^{*n}$$, hãy tính rằng $$\psi_n$$ là hàm đặc trưng của $$\mu_n$$. Quy tắc sản phẩm cho tổng các biến độc lập cho thấy danh tính được hiển thị. Ngược lại, chọn $$n$$ biến ngẫu nhiên độc lập với phân phối đồng thời được đại diện bởi $$\psi_n$$. Hàm đặc trưng của tổng số của chúng là $$\psi_n^n=\varphi$$, vì vậy tính duy nhất của các hàm đặc trưng xác định tổng số đó với phân phối $$\mu$$. Xem [kỳ vọng · Các hàm đặc trưng]({{ '/vi/writing/probability/expectation/#characteristic-functions-and-identification-of-laws' | relative_url }}).

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Tính đóng đối với ánh xạ affine và tổng độc lập)</p>

Nếu $$X$$ có một phân phối phân chia vô hạn, thì $$a+bX$$ cũng như cho bất kỳ định vị thực nào là $$a,b$$. Nếu $$X$$ và $$Y$$ là độc lập và cả hai đều có phân phối phân chia vô hạn, thì $$X+Y$$ cũng có phân phối phân chia vô hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$n$$ và viết $$X\stackrel d=X_{n,1}+\cdots+X_{n,n}$$ với số lệnh IID. Rồi $$a+bX\stackrel d=\sum_{j=1}^n(a/n+bX_{n,j})$$. Các bản gọi đã được biến đổi vẫn còn là IID.

Đối với tổng số, chọn một hàng IID của các số tổng số cho $$X$$ và một hàng IID khác cho $$Y$$, với hai hàng độc lập. Hai dòng tiền số có phân phối đồng thời của $$(X,Y)$$. Kết hợp các số tổng kết theo cột sẽ mang lại $$X+Y\stackrel d=\sum_{j=1}^n(X_{n,j}+Y_{n,j})$$. Các các tổng theo cặp là IID, cho ra một con đường xoắn cho mỗi $$n$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Các phân phối ổn định là vô hạn không thể chia)</p>

Mỗi phân phối ổn định đều không thể chia.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xác định $$n$$ và lấy bản sao độc lập $$X_1,\ldots,X_n$$ của biến ổn định $$X$$. Theo ổn định, $$\sum_{j=1}^n X_j\stackrel d=a_n+b_nX$$ cho khoảng $$b_n>0$$. Đặt $$Y_{n,j}=(X_j-a_n/n)/b_n$$. Những biến này là IID và

$$
\sum_{j=1}^nY_{n,j}
=\frac{\sum_{j=1}^nX_j-a_n}{b_n}\stackrel d=X.
$$

Do đó, phân phối $$Y_{n,1}$$ là một gốc biến đổi thứ $$n$$ của phân phối $$X$$.

</details>



## Phân phối chuỗi lũy thừa {#power-series-distributions}

Một họ power series bắt đầu với một chuỗi cố định của các hệ số không âm. Các tham số thay đổi trọng lượng tại mỗi số nguyên, và giá trị của chuỗi cung cấp các thường xuyên bình thường.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối dòng điện)</p>

Cho $$a_0,a_1,\ldots$$ là các hệ số không âm, với ít nhất một tích cực, và giả sử chuỗi năng lượng

$$
g(t)=\sum_{n=0}^{\infty}a_nt^n
$$

có bán kính hội tụ $$r>0$$. Đối với $$0<\theta<r$$, **phân phối dòng điện** với chức năng chuẩn hóa $$g$$ và tham số $$\theta$$ có hàm khối xác suất

$$
p_\theta(n)=\mathbb P_\theta(N=n)=\frac{a_n\theta^n}{g(\theta)},
\qquad n\in\mathbb N_0=\{0,1,\ldots\}.
$$

Ta cũng có thể lấy $$\theta=0$$ khi $$a_0>0$$, với thuật ngữ liên tục được giải thích là $$a_0$$.

</div>

Đối với $$0<\theta<r$$, chuỗi hội tụ và ít nhất một tổng hợp là tích cực, do đó $$0<g(\theta)<\infty$$. Các khối lượng không âm và tổng cộng lên một. Đối với số tích cực $$\theta$$, hỗ trợ là bộ chỉ số với $$a_n>0$$. Ở $$\theta=0$$, khi được phép, toàn bộ khối lượng là ở 0 . CDF ở một số nguyên $$m\ge0$$ là tổng số phần bình thường,

$$
F_\theta(m)=\frac{\sum_{n=0}^m a_n\theta^n}{g(\theta)}.
$$

### Hàm sinh và mômen giai thừa {#generating-functions-and-factorial-moments}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hàm sinh, kỳ vọng và phương sai)</p>

Đối với $$0<\theta<r$$, hàm sinh xác suất là

$$
P_\theta(s)=\mathbb E_\theta[s^N]=\frac{g(\theta s)}{g(\theta)}
\qquad\text{for real }s\text{ with }\lvert\theta s\rvert<r.
$$

Viết $$(N)_k=N(N-1)\cdots(N-k+1)$$ cho số nhân tố giảm của thứ tự $$k\ge1$$. Vậy thì

$$
\mathbb E_\theta[(N)_k]=\frac{\theta^k g^{(k)}(\theta)}{g(\theta)}.
$$

Đặc biệt,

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

Bội mỗi xác suất $$p_\theta(n)$$ bằng $$s^n$$ và cộng. Số liệu kết quả là chuỗi cho $$g(\theta s)$$, vốn hội tụ hoàn toàn theo điều kiện được nêu.

Vì $$s=1$$ nằm trong bán kính hội tụ của $$P_\theta$$, ta có thể phân biệt các thuật ngữ của chuỗi theo thuật ngữ ở đó. Các dẫn xuất thứ $$k$$ của nó ở mức $$1$$ là $$\sum_{n\ge k}(n)_k p_\theta(n)=\mathbb E_\theta[(N)_k]$$. Sự phân biệt $$g(\theta s)/g(\theta)$$ đưa ra công thức được nêu. Xem [Dự kiến · chức năng tạo khả năng]({{ '/vi/writing/probability/expectation/#probability-generating-function' | relative_url }}).

Đối với $$k=1$$, đây là trung bình. Để $$k=2$$, hãy sử dụng $$N^2=N(N-1)+N$$ để lấy $$\mathbb E_\theta[N^2]=\theta^2g''(\theta)/g(\theta)+\mathbb E_\theta[N]$$. Giảm lảng của trung bình cho ra sự khác biệt.

</details>

Chức năng tạo thời gian là $$M_\theta(u)=g(\theta e^u)/g(\theta)$$ bất cứ khi nào $$\theta e^u<r$$. Đặc biệt, nó là hữu hạn trong một khu vực của không, vì vậy tất cả các mômen thông thường đều hữu hạn. Trường hợp $$\theta=0$$, khi được phép, có hàm tạo $$1$$ và mỗi mômen thứ tự tích cực bằng không.

### Tổng có chung tham số {#sums-with-a-common-parameter}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kết thúc theo tổng các biến độc lập với tham số chung)</p>

Giả sử $$N_1$$ và $$N_2$$ là các biến tự do của chuỗi năng lượng với chức năng chuẩn hóa $$g_1,g_2$$ của bán kính $$r_1,r_2$$ và một tham số chung $$0<\theta<\min\{r_1,r_2\}$$. Sau đó $$N_1+N_2$$ có phân phối chuỗi năng lượng với chức năng chuẩn hóa $$g_1g_2$$ và tham số $$\theta$$. Đặc biệt, tổng số $$m$$ bản sao độc lập từ cùng một họ có hàm chuẩn hóa $$g^m$$ ở cùng một tham số.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sản phẩm $$g_1g_2$$ có hệ số không âm theo công thức sản phẩm Cauchy và là hữu hạn và tích cực ở mức $$\theta$$. Tự do và công thức hàm tạo cho, cho $$0\le s\le1$$,

$$
\mathbb E[s^{N_1+N_2}]
=\frac{g_1(\theta s)}{g_1(\theta)}
 \frac{g_2(\theta s)}{g_2(\theta)}
=\frac{(g_1g_2)(\theta s)}{(g_1g_2)(\theta)}.
$$

PGF này xác định phân phối và đồng ý với quy định phân phối dòng điện với chức năng chuẩn hóa $$g_1g_2$$. Việc lặp lại lập luận chứng minh tuyên bố về $$m$$ bản.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
