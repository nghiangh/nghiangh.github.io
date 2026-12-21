---
title: "Lý thuyết ước lượng - Phương pháp hợp lý cực đại"
slug: maximum-likelihood
topics: [statistics]
order: 80
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Sau khi quan sát một mẫu, ta có thể đánh giá từng giá trị tham số bằng xác suất hoặc mật độ mà mô hình gán cho mẫu đó. Phương pháp **ước lượng hợp lý cực đại** (maximum likelihood estimation, MLE) chọn giá trị làm đại lượng này lớn nhất. Các ví dụ dưới đây đi từ cách lập likelihood đến kiểm tra nghiệm, kể cả khi nghiệm nằm ở biên, có nhiều nghiệm hoặc supremum không đạt được.

## Hàm likelihood và log-likelihood {#likelihood-and-log-likelihood}

Cho $$\boldsymbol X$$ là vector dữ liệu có hàm khối xác suất hoặc mật độ đồng thời $$f_{\boldsymbol\theta}$$, với $$\boldsymbol\theta\in\Theta$$. Các hàm này được viết trên cùng một không gian dữ liệu, theo cùng độ đo đếm hoặc độ đo Lebesgue. Khi dữ liệu quan sát được là $$\boldsymbol x$$, giữ $$\boldsymbol x$$ cố định và xem $$f_{\boldsymbol\theta}(\boldsymbol x)$$ là hàm theo $$\boldsymbol\theta$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm likelihood và ước lượng hợp lý cực đại)</p>

Hàm likelihood và log-likelihood của tham số tại mẫu $$\boldsymbol x$$ là

$$
L_{\boldsymbol x}(\boldsymbol\theta)=f_{\boldsymbol\theta}(\boldsymbol x),
\qquad
\ell_{\boldsymbol x}(\boldsymbol\theta)=\log L_{\boldsymbol x}(\boldsymbol\theta),
\quad \log 0=-\infty.
$$

Một giá trị ước lượng hợp lý cực đại là một phần tử của tập $$\operatorname*{arg\,max}_{\boldsymbol\theta\in\Theta}L_{\boldsymbol x}(\boldsymbol\theta)$$. Nếu tồn tại một quy tắc đo được $$\widehat{\boldsymbol\theta}(\boldsymbol x)$$ chọn phần tử của tập này, thống kê $$\widehat{\boldsymbol\theta}(\boldsymbol X)$$ là bộ ước lượng hợp lý cực đại.

</div>

Ở mô hình rời rạc, $$L_{\boldsymbol x}(\boldsymbol\theta)$$ là xác suất của đúng mẫu $$\boldsymbol x$$ dưới tham số đang xét. Ở mô hình liên tục, đó là mật độ tại mẫu. Với tham số biến thiên và mẫu cố định, hàm likelihood có thể có tích phân khác $$1$$. Ví dụ, quan sát một kết quả Bernoulli $$x=1$$ cho $$L_x(p)=p$$ và $$\int_0^1L_x(p)\,dp=1/2$$.

Giả sử có ít nhất một giá trị tham số cho likelihood dương. Vì logarit tăng nghiêm ngặt và biến $$0$$ thành $$-\infty$$ theo quy ước trên, $$L$$ và $$\ell$$ có cùng tập điểm cực đại. Nhân $$L$$ với một hệ số dương chỉ phụ thuộc dữ liệu cũng giữ nguyên tập này. Trên thang logarit, thao tác tương đương với cộng hoặc trừ một hằng số theo tham số.

Nếu $$X_1,\ldots,X_n$$ độc lập cùng phân phối với hàm khối xác suất hoặc mật độ $$g_{\boldsymbol\theta}$$, thì

$$
L_{\boldsymbol x}(\boldsymbol\theta)=\prod_{i=1}^n g_{\boldsymbol\theta}(x_i),
\qquad
\ell_{\boldsymbol x}(\boldsymbol\theta)=\sum_{i=1}^n\log g_{\boldsymbol\theta}(x_i).
$$

Phép lấy logarit biến tích thành tổng, nên đạo hàm thường đơn giản hơn. Với mẫu phụ thuộc, ta lập hàm likelihood từ phân phối đồng thời, như trong ví dụ siêu bội ở cuối bài.

## Tìm và kiểm tra điểm cực đại {#maximizing-the-likelihood}

Trước hết, xác định miền tham số mà mẫu có likelihood dương. Bước này đặc biệt quan trọng khi miền giá trị của dữ liệu phụ thuộc tham số, như với phân phối đều. Một hàm chỉ báo trong mật độ có thể trở thành ràng buộc của bài toán tối ưu.

Với $$\boldsymbol\theta\in\mathbb R^k$$ ở miền trong và log-likelihood khả vi, hàm score là $$\boldsymbol U(\boldsymbol\theta)=\nabla_{\boldsymbol\theta}\ell_{\boldsymbol x}(\boldsymbol\theta)$$. Điểm cực đại nằm trong miền trong phải thỏa $$\boldsymbol U(\boldsymbol\theta)=\boldsymbol 0$$. Sau khi giải phương trình:

- Nếu log-likelihood lõm nghiêm ngặt trên một miền lồi, nghiệm score trong miền trong là điểm cực đại toàn cục duy nhất. Với hàm khả vi lõm, tiếp tuyến tại nghiệm nằm bên trên đồ thị và có độ dốc bằng $$0$$.
- Nếu chỉ biết Hessian xác định âm tại nghiệm, kết luận trực tiếp là cực đại địa phương nghiêm ngặt. Cực đại toàn cục có thể kiểm tra bằng tính đơn điệu, phép phân rã hoặc so sánh các nghiệm và giá trị ở biên.
- Nếu tham số rời rạc, có thể so sánh trực tiếp các giá trị likelihood hoặc xét tỷ số giữa hai giá trị tham số kề nhau.
- Nếu giá trị lớn nhất chỉ đạt được ở một điểm nằm ngoài miền tham số, hoặc likelihood tăng vô hạn khi tiến về biên, mẫu đó không có MLE hữu hạn trong mô hình đã chọn.

## Tính bất biến và profile likelihood {#invariance-and-profile-likelihood}

Khi quan tâm đến $$\lambda=h(\boldsymbol\theta)$$, nhiều giá trị của $$\boldsymbol\theta$$ có thể cho cùng một $$\lambda$$. Ví dụ, $$p$$ và $$1-p$$ cho cùng phương sai Bernoulli $$p(1-p)$$. **Profile likelihood** tại $$\lambda$$ là likelihood tốt nhất có thể đạt tới trên tập tham số bị ràng buộc bởi $$h(\boldsymbol\theta)=\lambda$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính bất biến của MLE)</p>

Cho $$h\colon\Theta\to h(\Theta)$$ và đặt

$$
L_{\mathrm{prof}}(\lambda)
=\sup_{\boldsymbol\theta\in\Theta:\,h(\boldsymbol\theta)=\lambda}
L_{\boldsymbol x}(\boldsymbol\theta).
$$

Nếu $$\widehat{\boldsymbol\theta}$$ là một MLE của $$\boldsymbol\theta$$, thì $$h(\widehat{\boldsymbol\theta})$$ cực đại hóa $$L_{\mathrm{prof}}$$ trên $$h(\Theta)$$.

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Đặt $$\widehat\lambda=h(\widehat{\boldsymbol\theta})$$. Tập tham số tương ứng với $$\widehat\lambda$$ chứa $$\widehat{\boldsymbol\theta}$$, nên $$L_{\mathrm{prof}}(\widehat\lambda)\ge L_{\boldsymbol x}(\widehat{\boldsymbol\theta})$$. Mặt khác, likelihood tại mọi $$\boldsymbol\theta\in\Theta$$ không vượt quá giá trị cực đại toàn cục $$L_{\boldsymbol x}(\widehat{\boldsymbol\theta})$$. Lấy supremum trên từng tập tham số cho

$$
L_{\mathrm{prof}}(\lambda)
\le L_{\boldsymbol x}(\widehat{\boldsymbol\theta})
=L_{\mathrm{prof}}(\widehat\lambda)
\qquad(\lambda\in h(\Theta)).
$$

</details>

Nếu $$h$$ một-một, mỗi tập ràng buộc chỉ có một phần tử và ta dùng trực tiếp $$L_{\mathrm{prof}}(\lambda)=L_{\boldsymbol x}(h^{-1}(\lambda))$$. Chẳng hạn đổi tham số tỷ lệ $$b>0$$ sang tốc độ $$1/b$$ biến nghiệm $$\widehat b$$ thành $$1/\widehat b$$. Khi giữ cố định một tham số trong vector và tối ưu theo phần còn lại, ta cũng đang tính profile likelihood.

## Ví dụ với các phân phối rời rạc {#discrete-examples}

### Bernoulli {#bernoulli-mle}

Cho $$X_i\sim\operatorname{Bernoulli}(p)$$ độc lập, với $$p\in[0,1]$$. Với mẫu nhị phân $$\boldsymbol x$$, đặt $$s=\sum_i x_i$$. Có $$s$$ thừa số $$p$$ và $$n-s$$ thừa số $$1-p$$ trong likelihood. Với $$0<p<1$$,

$$
\begin{aligned}
L(p)&=p^s(1-p)^{n-s},\qquad
\ell(p)=s\log p+(n-s)\log(1-p),\\
\ell'(p)&=\frac{s}{p}-\frac{n-s}{1-p}=\frac{s-np}{p(1-p)},\\
\ell''(p)&=-\frac{s}{p^2}-\frac{n-s}{(1-p)^2}<0.
\end{aligned}
$$

Nếu $$0<s<n$$, tử số của score đổi từ dương sang âm tại $$p=s/n$$. Nếu $$s=0$$, likelihood $$(1-p)^n$$ giảm và đạt cực đại tại $$0$$. Nếu $$s=n$$, likelihood $$p^n$$ tăng và đạt cực đại tại $$1$$. Vậy $$\widehat p=s/n$$ trên $$[0,1]$$. Nếu chọn miền mở $$(0,1)$$ thì hai mẫu đồng nhất này chỉ cho supremum ở biên. Dùng tổng số thành công làm dữ liệu cho thêm hệ số $$\binom ns$$ không phụ thuộc $$p$$, nên vẫn cho cùng MLE.

**Ví dụ với hai miền tham số.** Mẫu $$(1,0,1,1,0,1)$$ có $$s=4,n=6$$, nên score bằng $$0$$ tại $$\widehat p=2/3$$. Theo tính bất biến, MLE của phương sai $$p(1-p)$$ là $$(2/3)(1/3)=2/9$$. Nếu mô hình chỉ cho phép $$p\in\{1/2,1\}$$, cùng mẫu cho $$L(1/2)=2^{-6}=1/64$$ và $$L(1)=0$$, nên MLE trên miền mới là $$1/2$$.

Trên miền rời rạc này, viết bộ ước lượng là $$U=1/2+(1/2)\mathbf1_{\{S=n\}}$$, với $$S=\sum_iX_i$$. Khi $$p=1/2$$, xác suất mọi lần thử thành công bằng $$2^{-n}$$, và sai số bằng $$1/2$$ đúng trên biến cố đó. Do đó $$\mathbb E[U]=1/2+2^{-n-1}$$ và $$\operatorname{MSE}(U)=2^{-n-2}$$. Khi $$p=1$$, sai số bằng $$0$$ a.s. Bộ ước lượng vì thế nhất quán theo trung bình bình phương. [Phân phối Bernoulli]({{ '/vi/writing/statistics/bernoulli-distribution/' | relative_url }})

### Hình học và nhị thức âm {#geometric-and-negative-binomial-mle}

Với phân phối hình học đếm số lần thử đến thành công đầu tiên, $$\mathbb P_p(X=x)=p(1-p)^{x-1}$$ với $$x\ge1$$ nguyên. Đặt $$d=\sum_i(x_i-1)$$ là tổng số thất bại. Likelihood bằng $$p^n(1-p)^d$$. Từ $$\ell'(p)=n/p-d/(1-p)$$, phương trình score là $$n(1-p)=dp$$. Nếu $$d>0$$, nghiệm $$\widehat p=n/(n+d)=1/\bar x$$ là cực đại duy nhất bởi $$\ell''(p)=-n/p^2-d/(1-p)^2<0$$. Nếu đếm số lần thất bại $$F=X-1$$, cùng công thức viết thành $$\widehat p=1/(1+\bar f)$$. Với $$d=0$$, supremum ở $$p=1$$ và chỉ đạt được nếu mô hình cho phép thành công chắc chắn.

**Ví dụ hình học.** Lần thành công đầu tiên xuất hiện ở các lượt $$(1,2,4,3)$$. Có $$n=4$$ chuỗi và $$d=0+1+3+2=6$$ lần thất bại. Likelihood là $$p^4(1-p)^6$$. Giải $$4(1-p)=6p$$ cho $$\widehat p=2/5$$, đúng với $$1/(10/4)$$ khi dùng số lượt thử. [Phân phối hình học]({{ '/vi/writing/statistics/geometric-distribution/' | relative_url }})

Với phân phối nhị thức âm đếm thất bại trước khi đạt $$k$$ lần thành công và biết $$k>0$$, xác suất tại $$x_i$$ tỷ lệ với $$p^k(1-p)^{x_i}$$ theo $$p$$. Các hệ số tổ hợp chỉ phụ thuộc vào mẫu và $$k$$ đã biết. Đặt $$s=\sum_i x_i$$. Khi đó

$$
\begin{aligned}
\ell(p)&=nk\log p+s\log(1-p)+C,\\
\ell'(p)&=\frac{nk}{p}-\frac{s}{1-p},&
\ell''(p)&=-\frac{nk}{p^2}-\frac{s}{(1-p)^2}<0,\\
nk(1-\widehat p)&=s\widehat p
&\Longrightarrow\qquad \widehat p&=\frac{nk}{nk+s}=\frac{k}{k+\bar x}.
\end{aligned}
$$

Công thức cho nghiệm trong miền mở khi $$s>0$$. Với $$s=0$$, likelihood tăng đến biên $$p=1$$. Nếu $$k$$ cũng chưa biết, hệ số tổ hợp còn phụ thuộc vào $$k$$ và phải giữ trong likelihood.

**Ví dụ nhị thức âm.** Biết $$k=2$$ và quan sát số lần thất bại $$(0,0,6)$$. Ta có $$nk=6$$ và $$s=6$$, nên $$\ell(p)=6\log p+6\log(1-p)+C$$. Giải $$6(1-p)=6p$$ cho $$\widehat p=1/2$$. Thế vào kỳ vọng phân phối cho $$k(1-\widehat p)/\widehat p=2$$, đúng bằng trung bình mẫu. [Phân phối nhị thức âm]({{ '/vi/writing/statistics/negative-binomial-distribution/' | relative_url }})

## Ví dụ với các phân phối liên tục {#continuous-examples}

### Chuẩn với kỳ vọng và phương sai chưa biết {#normal-mle}

Cho $$X_i\sim\mathcal N(\mu,v)$$ độc lập, trong đó $$v=\sigma^2>0$$. Đặt $$Q(\mu)=\sum_i(x_i-\mu)^2$$. Tích các mật độ chuẩn và các đạo hàm riêng cho

$$
\begin{aligned}
\ell(\mu,v)&=-\frac n2\log(2\pi)-\frac n2\log v-\frac{Q(\mu)}{2v},\\
\partial_\mu\ell(\mu,v)&=\frac{\sum_i(x_i-\mu)}{v}
=\frac{n(\bar x-\mu)}{v},\\
\partial_v\ell(\mu,v)&=-\frac{n}{2v}+\frac{Q(\mu)}{2v^2}.
\end{aligned}
$$

Để kiểm tra cực đại toàn cục, trước tiên giữ $$v$$ cố định. Đồng nhất thức $$Q(\mu)=Q(\bar x)+n(\bar x-\mu)^2$$ cho thấy $$\bar x$$ là nghiệm duy nhất làm $$Q(\mu)$$ nhỏ nhất. Vì hệ số của $$Q(\mu)$$ trong log-likelihood âm, đây cũng là nghiệm làm likelihood lớn nhất với mọi $$v>0$$. Thế $$\mu=\bar x$$ rồi viết đạo hàm theo $$v$$ thành $$(Q(\bar x)-nv)/(2v^2)$$. Khi $$Q(\bar x)>0$$, đạo hàm dương trước $$v=Q(\bar x)/n$$ và âm sau đó. Suy ra

$$
\widehat\mu=\bar x,\qquad
\widehat v=\frac1n\sum_i(x_i-\bar x)^2,\qquad
\widehat\sigma=\sqrt{\widehat v}.
$$

Nếu mọi quan sát bằng nhau, $$Q(\bar x)=0$$ và $$\ell(\bar x,v)\to+\infty$$ khi $$v\downarrow0$$. Do đó mô hình $$v>0$$ không có MLE cho mẫu này. Nếu $$\mu=\mu_0$$ đã biết, giữ $$\mu_0$$ cố định và tối ưu theo $$v$$ cho $$\widehat v=Q(\mu_0)/n$$ khi $$Q(\mu_0)>0$$.

**Ví dụ.** Với mẫu $$(2,4,4,6)$$, ta có $$\bar x=4$$ và $$Q(4)=4+0+0+4=8$$. Score theo $$v$$ là $$(8-4v)/(2v^2)$$, nên $$\widehat v=2$$ và $$\widehat\sigma=\sqrt2$$. Phương sai mẫu hiệu chỉnh là $$8/3$$. Mẫu số của MLE là $$n=4$$ vì đó là hệ số của $$\log v$$ trong likelihood sau khi lấy đạo hàm. Theo tính bất biến, MLE của $$\mathbb E[X^2]=\mu^2+v$$ là $$4^2+2=18$$, đúng bằng trung bình các bình phương quan sát. [So sánh với phương pháp moment]({{ '/vi/writing/statistics/method-of-moments/#normal-worked-example' | relative_url }})

## Phân phối đều và nghiệm trên biên {#uniform-mle}

Trong phần này dùng mật độ dương trên khoảng đóng của mô hình. Ký hiệu $$x_{(1)}=\min_i x_i$$ và $$x_{(n)}=\max_i x_i$$.

### Biết đầu mút trái, chưa biết độ dài {#uniform-known-left-endpoint}

Cho $$X_i$$ IID đều trên $$[0,h]$$ với $$h>0$$. Nếu mẫu gồm các số không âm và $$x_{(n)}>0$$ thì

$$
L(h)=h^{-n}\mathbf1_{\{h\ge x_{(n)}\}}.
$$

Trên miền likelihood dương, $$h^{-n}$$ giảm nghiêm ngặt. Do đó cực đại đạt ở độ dài khả dĩ nhỏ nhất, $$\widehat h=x_{(n)}$$. Nếu tất cả quan sát bằng $$0$$, likelihood tăng vô hạn khi $$h\downarrow0$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Độ chệch và MSE của cực đại mẫu)</p>

Đặt $$B=X_{(n)}$$. Dưới mô hình đều trên $$[0,h]$$,

$$
\operatorname{Bias}(B)=-\frac{h}{n+1},\qquad
\operatorname{Var}(B)=\frac{nh^2}{(n+1)^2(n+2)},\qquad
\operatorname{MSE}(B)=\frac{2h^2}{(n+1)(n+2)}.
$$

</div>

<details class="math-proof" markdown="block">

<summary>Chứng minh</summary>

Với $$0\le t\le1$$, biến cố $$B/h\le t$$ xảy ra đúng khi mọi $$X_i\le ht$$. Do độc lập, xác suất là $$t^n$$, cho mật độ $$nt^{n-1}$$. Lấy tích phân với $$t^j$$ cho $$\mathbb E[B^j]=h^j n/(n+j)$$ khi $$j\ge1$$. Thế $$j=1,2$$ rồi rút gọn.

$$
\begin{aligned}
\mathbb E[B]-h&=\frac{nh}{n+1}-h=-\frac{h}{n+1},\\
\operatorname{Var}(B)&=h^2\left[\frac{n}{n+2}-\frac{n^2}{(n+1)^2}\right],\\
\operatorname{MSE}(B)&=h^2\left[\frac{n}{n+2}-2\frac{n}{n+1}+1\right].
\end{aligned}
$$

</details>

Nhân $$B$$ với $$(n+1)/n$$ cho bộ ước lượng không chệch có phương sai $$h^2/[n(n+2)]$$. Bộ ước lượng moment $$2\bar X_n$$ cũng không chệch, với phương sai $$h^2/(3n)$$. Hai quy tắc do đó có tốc độ giảm MSE lần lượt theo bậc $$n^{-2}$$ và $$n^{-1}$$. Riêng với MLE $$B$$, có thể thấy trực tiếp tốc độ hội tụ từ xác suất đuôi

$$
\mathbb P\!\left(n(1-B/h)>t\right)
=\left(1-\frac tn\right)^n\longrightarrow e^{-t}
\qquad(t\ge0,\ n>t).
$$

Vì vậy $$n(1-B/h)$$ hội tụ theo phân phối về luật mũ tốc độ $$1$$.

**Ví dụ.** Mẫu $$(0.2,0.6,0.9)$$ cho $$\widehat h_{\mathrm{MLE}}=0.9$$. Mọi $$h<0.9$$ gán likelihood bằng $$0$$ cho mẫu, còn mọi $$h>0.9$$ làm $$h^{-3}$$ nhỏ hơn. Ước lượng moment là $$2(1.7/3)\approx1.133$$ và ước lượng hiệu chỉnh từ cực đại mẫu là $$(4/3)(0.9)=1.2$$.

### Biết độ dài hoặc chưa biết cả hai đầu mút {#uniform-location-and-width}

Nếu độ dài $$h_0>0$$ đã biết và chỉ cần ước lượng $$a$$ trong $$[a,a+h_0]$$, các ràng buộc là $$a\le x_{(1)}$$ và $$a+h_0\ge x_{(n)}$$. Với một mẫu khả thi,

$$
\operatorname*{arg\,max}_a L(a)=[x_{(n)}-h_0,\ x_{(1)}].
$$

Likelihood bằng cùng hằng số $$h_0^{-n}$$ trên toàn khoảng này. Chẳng hạn mẫu $$(0.2,0.7,0.8)$$ với $$h_0=1$$ cho tập nghiệm $$[-0.2,0.2]$$. Chọn trung điểm $$0$$ là một quy tắc hợp lệ.

Nếu cả $$a,h$$ chưa biết, mọi khoảng khả thi phải có $$h\ge x_{(n)}-x_{(1)}$$. Likelihood trên miền này bằng $$h^{-n}$$, nên cực đại ứng với khoảng khả thi ngắn nhất. Khi khoảng biến thiên của mẫu dương,

$$
\widehat a=x_{(1)},\qquad \widehat h=x_{(n)}-x_{(1)}.
$$

Nếu mẫu có khoảng biến thiên bằng $$0$$, ta có thể thu khoảng chứa mẫu đến độ dài dương nhỏ tùy ý và likelihood không bị chặn.

Với $$n\ge2$$, hai moment đầu của cực tiểu chuẩn hóa $$(X_{(1)}-a)/h$$ lần lượt là $$1/(n+1)$$ và $$2/[(n+1)(n+2)]$$. Chúng có thể tính bằng phản xạ từ hai moment của cực đại. Để tính các moment của độ dài ước lượng, chuẩn hóa mẫu về $$[0,1]$$ và gọi $$u,v$$ là cực tiểu và cực đại chuẩn hóa. Mật độ đồng thời là $$n(n-1)(v-u)^{n-2}$$ với $$0<u<v<1$$. Hệ số $$n(n-1)$$ đếm cách chọn hai vị trí của cực trị, còn $$v-u$$ là xác suất một quan sát còn lại nằm giữa chúng. Với $$r=v-u$$, tích phân theo $$u$$ từ $$0$$ đến $$1-r$$ cho mật độ $$n(n-1)r^{n-2}(1-r)$$ của độ dài chuẩn hóa. Từ hai moment của mỗi mật độ suy ra

$$
\begin{aligned}
\mathbb E[\widehat a]&=a+\frac{h}{n+1},
&\operatorname{Var}(\widehat a)&=\frac{nh^2}{(n+1)^2(n+2)},\\
\mathbb E[\widehat h]&=\frac{n-1}{n+1}h,
&\operatorname{Var}(\widehat h)&=\frac{2(n-1)h^2}{(n+1)^2(n+2)}.
\end{aligned}
$$

Với mẫu $$(0,0.02,0.04,0.06,1)$$, MLE cho khoảng $$[0,1]$$. Khoảng moment tính từ cùng mẫu có đầu mút phải xấp xỉ $$0.897$$, nên nếu dùng nó làm tham số của mô hình đều thì likelihood của mẫu bằng $$0$$. [Ví dụ ước lượng khoảng đều bằng moment]({{ '/vi/writing/statistics/method-of-moments/#uniform-worked-example' | relative_url }})

## Mô hình siêu bội với tham số nguyên {#hypergeometric-mle}

Lấy ngẫu nhiên $$n$$ phần tử không hoàn lại từ tổng thể $$N$$ phần tử, trong đó $$r$$ phần tử được đánh dấu. Nếu quan sát được $$y$$ phần tử đánh dấu, likelihood là

$$
L(N,r)=\frac{\binom{r}{y}\binom{N-r}{n-y}}{\binom{N}{n}},
\qquad r\ge y,\quad N-r\ge n-y.
$$

Các ràng buộc bảo đảm đủ phần tử đánh dấu và không đánh dấu để quan sát được mẫu. Nếu biết thứ tự các lần lấy, ta bỏ hệ số $$\binom ny$$ khỏi xác suất của số đếm. Hệ số này không phụ thuộc vào $$N,r$$, nên hai cách ghi dữ liệu cho cùng tập MLE.

### Biết kích thước tổng thể, ước lượng số phần tử đánh dấu {#hypergeometric-known-population}

Khi $$N$$ đã biết, xét các số nguyên $$r\in[y,N-n+y]$$. Với hai giá trị kề nhau khả thi, ký hiệu likelihood theo $$r$$ là $$L(r)$$. Từ công thức tổ hợp,

$$
\begin{aligned}
\frac{L(r)}{L(r-1)}
&=\frac{r}{r-y}\,\frac{N-r-n+y+1}{N-r+1},\\
\frac{L(r)}{L(r-1)}-1
&=\frac{y(N+1)-nr}{(r-y)(N-r+1)}.
\end{aligned}
$$

Mẫu số dương trên các cặp kề nhau khả thi. Do đó likelihood tăng khi $$r<(N+1)y/n$$ và giảm khi $$r>(N+1)y/n$$. Đặt $$t=(N+1)y/n$$. Nếu $$t$$ không nguyên, nghiệm là $$\lfloor t\rfloor$$ sau khi giới hạn vào khoảng khả thi. Nếu $$t$$ nguyên và cả $$t-1,t$$ đều khả thi, hai giá trị này cùng cực đại. Nếu điểm đổi dấu nằm ngoài khoảng khả thi, chọn đầu mút gần điểm đó. Các mẫu toàn thất bại $$y=0$$ và toàn thành công $$y=n$$ cho nghiệm biên tương ứng $$r=0$$ và $$r=N$$.

**Ví dụ.** Với $$N=13,n=5,y=3$$, miền khả thi là $$3\le r\le11$$ và ngưỡng là $$t=14(3/5)=8.4$$. Kiểm tra hai tỷ số quanh điểm đổi dấu.

$$
\frac{L(8)}{L(7)}=\frac85\frac46=\frac{16}{15}>1,\qquad
\frac{L(9)}{L(8)}=\frac96\frac35=\frac9{10}<1.
$$

Vậy MLE là $$r=8$$. Phương trình moment cho $$Ny/n=7.8$$, nên lấy phần nguyên của nghiệm moment sẽ cho $$7$$, có likelihood thấp hơn.

### Biết số phần tử đánh dấu, ước lượng kích thước tổng thể {#hypergeometric-known-marked-count}

Giả sử biết $$r>0$$ và $$y\le r$$. Miền khả thi là các số nguyên $$N\ge r+n-y$$. Trên hai giá trị kề nhau khả thi, likelihood theo $$N$$ thỏa

$$
\begin{aligned}
\frac{L(N)}{L(N-1)}
&=\frac{N-r}{N-r-n+y}\,\frac{N-n}{N},\\
\frac{L(N)}{L(N-1)}-1
&=\frac{rn-Ny}{N(N-r-n+y)}.
\end{aligned}
$$

Nếu $$y>0$$, ngưỡng đổi dấu là $$t=rn/y$$. Giá trị $$\lfloor t\rfloor$$ là MLE. Khi $$t$$ nguyên và $$t-1$$ khả thi, cả $$t-1$$ và $$t$$ đều là MLE. Nếu $$y=0$$, likelihood tăng theo $$N$$ và tiến về $$1$$, vì xác suất quan sát ít nhất một phần tử đánh dấu bị chặn bởi $$nr/N$$. Khi $$r>0$$ và $$n\ge1$$, likelihood luôn nhỏ hơn $$1$$ ở mỗi $$N$$ hữu hạn, nên supremum không đạt được.

**Ví dụ.** Nếu $$r=60,n=25,y=6$$ thì $$N\ge79$$ và ngưỡng là $$t=250$$. Tỷ số tại $$N=250$$ bằng $$1$$, nên $$N=249$$ và $$N=250$$ cùng cực đại. Với mẫu này, phương trình moment chỉ trả về $$rn/y=250$$. [Phân phối siêu bội]({{ '/vi/writing/statistics/hypergeometric-distribution/' | relative_url }})

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
