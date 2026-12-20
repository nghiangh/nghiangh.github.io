---
title: "Phân phối chuẩn"
slug: normal-distribution
topics: [statistics]
order: 40
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

<!-- Phân phối chuẩn trên $$\mathbb R$$ được xác định bởi kỳ vọng và phương sai. Với nhiều biến, vector kỳ vọng và ma trận hiệp phương sai xác định phân phối chuẩn đồng thời. Từ mật độ chuẩn tắc, ta có thể suy ra cách tính xác suất, cách biến đổi và cộng các biến chuẩn, cũng như cách tính phân phối có điều kiện.

Trong ký hiệu $$\mathcal N(\mu,\sigma^2)$$, $$\mu$$ là kỳ vọng và $$\sigma^2$$ là phương sai. Các khái niệm mật độ và hàm phân phối được trình bày trong bài [Phân phối]({{ '/vi/writing/probability/distribution/' | relative_url }}). Xem thêm cách tính moment và hiệp phương sai trong bài [Kỳ vọng]({{ '/vi/writing/probability/expectation/' | relative_url }}). -->

## Phân phối chuẩn tắc {#the-standard-normal-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuẩn tắc)</p>

Biến ngẫu nhiên $$Z$$ có **phân phối chuẩn tắc**, ký hiệu $$Z\sim\mathcal N(0,1)$$, nếu mật độ của nó là

$$
\phi(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2},\qquad z\in\mathbb R.
$$

Hàm phân phối (CDF) của $$Z$$ là

$$
\Phi(z)=\mathbb P(Z\le z)=\int_{-\infty}^z\phi(u)\,du.
$$

</div>

Để kiểm tra mật độ $$\phi$$ có tích phân bằng $$1$$, đặt $$I=\int_{\mathbb R}e^{-z^2/2}\,dz$$. Định lý Tonelli cho phép viết $$I^2$$ thành tích phân trên $$\mathbb R^2$$ vì hàm dưới dấu tích phân không âm. Sau đó đổi sang tọa độ cực $$x=r\cos\theta$$, $$y=r\sin\theta$$, với định thức Jacobi có giá trị tuyệt đối bằng $$r$$.

$$
\begin{aligned}
I^2
&=\int_{\mathbb R^2}e^{-(x^2+y^2)/2}\,dx\,dy\\
&=\int_0^{2\pi}\int_0^\infty e^{-r^2/2}r\,dr\,d\theta\\
&=2\pi\left[-e^{-r^2/2}\right]_{r=0}^{\infty}
=2\pi.
\end{aligned}
$$

Vì $$I>0$$, ta được $$I=\sqrt{2\pi}$$. Chia cho hằng số này để mật độ $$\phi$$ có tích phân bằng $$1$$.

Mật độ $$\phi$$ là hàm chẵn. Đổi biến $$u\mapsto-u$$ trong tích phân cho $$\Phi(-z)=1-\Phi(z)$$ và $$\Phi(0)=1/2$$. Từ đó,

$$
\mathbb P(a<Z\le b)=\Phi(b)-\Phi(a),\qquad
\mathbb P(\lvert Z\rvert\le c)=2\Phi(c)-1\quad(c\ge0).
$$

Vì $$\phi(z)>0$$ với mọi $$z\in\mathbb R$$, hàm $$\Phi$$ liên tục và tăng nghiêm ngặt. Với $$0<p<1$$, phân vị $$z_p=\Phi^{-1}(p)$$ là nghiệm duy nhất của $$\Phi(z_p)=p$$. Tính đối xứng cho $$z_{1-p}=-z_p$$. Có thể tính phân vị bằng phương pháp số, chẳng hạn $$z_{0.975}\approx1.96$$.

Đạo hàm $$\phi'(z)=-z\phi(z)$$ dương khi $$z<0$$ và âm khi $$z>0$$, nên $$0$$ là mode duy nhất. Vì $$\Phi(0)=1/2$$, $$0$$ cũng là trung vị. Đạo hàm bậc hai $$\phi''(z)=(z^2-1)\phi(z)$$ đổi dấu tại $$-1$$ và $$1$$, nên đây là hai điểm uốn của đồ thị mật độ.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Moment, hàm sinh moment và hàm đặc trưng của phân phối chuẩn tắc)</p>

Mọi moment tuyệt đối của $$Z$$ đều hữu hạn. Các moment bậc lẻ bằng $$0$$. Với mỗi số nguyên $$k\ge1$$, moment bậc chẵn là

$$
\mathbb E[Z^{2k}]=(2k-1)(2k-3)\cdots1=\frac{(2k)!}{2^k k!}.
$$

Hàm sinh moment và hàm đặc trưng của $$Z$$ lần lượt là

$$
M_Z(t)=e^{t^2/2},
\qquad
\varphi_Z(t)=e^{-t^2/2},
\qquad t\in\mathbb R.
$$

Cụ thể, $$\mathbb E[Z]=0$$ và $$\operatorname{Var}(Z)=1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

1. **Moment.** Mật độ giảm theo $$e^{-z^2/2}$$ ở hai đuôi, nên mọi lũy thừa không âm của $$\lvert Z\rvert$$ đều khả tích. Moment bậc lẻ bằng $$0$$ vì hàm dưới dấu tích phân là hàm lẻ. Với số nguyên $$n\ge2$$, dùng $$\phi'(z)=-z\phi(z)$$ rồi lấy tích phân từng phần.

   $$
   \begin{aligned}
   \mathbb E[Z^n]
   &=-\int_{\mathbb R}z^{n-1}\phi'(z)\,dz\\
   &=-\left[z^{n-1}\phi(z)\right]_{-\infty}^{\infty}
     +(n-1)\int_{\mathbb R}z^{n-2}\phi(z)\,dz\\
   &=(n-1)\mathbb E[Z^{n-2}].
   \end{aligned}
   $$

   Số hạng biên bằng $$0$$ vì $$z^{n-1}\phi(z)\to0$$ khi $$\lvert z\rvert\to\infty$$. Áp dụng hệ thức truy hồi cho $$n=2k,2k-2,\ldots,2$$ và dùng $$\mathbb E[Z^0]=1$$, ta được tích $$(2k-1)(2k-3)\cdots1$$. Đây là $$(2k)!$$ sau khi chia cho tích các số chẵn $$2\cdot4\cdots(2k)=2^k k!$$.
2. **Hàm sinh moment.** Hoàn thành bình phương $$tz-z^2/2=t^2/2-(z-t)^2/2$$ trong tích phân.

   $$
   M_Z(t)
   =\frac{1}{\sqrt{2\pi}}\int_{\mathbb R} e^{tz-z^2/2}\,dz
   =e^{t^2/2}\int_{\mathbb R}\phi(z-t)\,dz
   =e^{t^2/2}.
   $$

3. **Hàm đặc trưng.** Vì $$\mathbb E[\lvert Z\rvert]<\infty$$, có thể lấy đạo hàm theo $$t$$ dưới dấu tích phân. Dùng $$z\phi(z)=-\phi'(z)$$ rồi lấy tích phân từng phần, ta được

   $$
   \begin{aligned}
   \varphi_Z'(t)
   &=i\int_{\mathbb R}z e^{itz}\phi(z)\,dz\\
   &=-i\left[e^{itz}\phi(z)\right]_{-\infty}^{\infty}
      +i(it)\int_{\mathbb R}e^{itz}\phi(z)\,dz\\
   &=-t\,\varphi_Z(t).
   \end{aligned}
   $$

   Số hạng biên bằng $$0$$ vì $$\lvert e^{itz}\rvert=1$$ và $$\phi(z)\to0$$. Từ phương trình trên, đạo hàm của $$e^{t^2/2}\varphi_Z(t)$$ bằng $$0$$. Dùng $$\varphi_Z(0)=1$$, suy ra $$\varphi_Z(t)=e^{-t^2/2}$$.

</details>

Chẳng hạn, $$\mathbb E[Z^4]=3$$ và $$\operatorname{Var}(Z)=1$$. Vì vậy hệ số độ nhọn (kurtosis) bằng $$3$$ và độ nhọn dư bằng $$0$$.

## Họ phân phối chuẩn vị trí–tỷ lệ {#the-normal-locationscale-family}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuẩn)</p>

Cho $$\mu\in\mathbb R$$, $$\sigma>0$$ và $$Z\sim\mathcal N(0,1)$$. Biến $$X=\mu+\sigma Z$$ có **phân phối chuẩn** $$\mathcal N(\mu,\sigma^2)$$ với kỳ vọng $$\mu$$, phương sai $$\sigma^2$$ và mật độ

$$
f_X(x)=\frac{1}{\sigma}\phi\!\left(\frac{x-\mu}{\sigma}\right)
=\frac{1}{\sigma\sqrt{2\pi}}
 \exp\!\left[-\frac{(x-\mu)^2}{2\sigma^2}\right].
$$

Với $$\sigma^2=0$$, quy ước $$\mathcal N(\mu,0)$$ là phân phối của biến hằng bằng $$\mu$$ a.s.

</div>

Vì $$\sigma>0$$, biến cố $$\{X\le x\}$$ tương đương với $$\{Z\le(x-\mu)/\sigma\}$$. Do đó $$F_X(x)=\Phi((x-\mu)/\sigma)$$. Lấy đạo hàm theo $$x$$ cho mật độ $$f_X$$. Cùng phép chuẩn hóa này cho xác suất trên khoảng $$a<b$$ và phân vị mức $$p\in(0,1)$$.

$$
\mathbb P(a<X\le b)
=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right),
\qquad
F_X^{-1}(p)=\mu+\sigma z_p.
$$

**Ví dụ.** Nếu $$X\sim\mathcal N(70,8^2)$$, hai đầu mút $$62$$ và $$78$$ chuyển thành $$-1$$ và $$1$$ sau khi chuẩn hóa. Vậy $$\mathbb P(62<X\le78)=2\Phi(1)-1\approx0.683$$. Tương tự, xác suất nằm trong hai và ba độ lệch chuẩn quanh kỳ vọng lần lượt là $$2\Phi(2)-1\approx0.9545$$ và $$2\Phi(3)-1\approx0.9973$$.

### Biến đổi affine và tổng các biến độc lập {#affine-transformations-and-independent-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đóng đối với ánh xạ affine và tổng độc lập)</p>

Nếu $$X\sim\mathcal N(\mu,\sigma^2)$$ thì với mọi hằng số thực $$a,b$$, ta có $$aX+b\sim\mathcal N(a\mu+b,a^2\sigma^2)$$. Nếu $$X_1,\ldots,X_n$$ độc lập với $$X_j\sim\mathcal N(\mu_j,\sigma_j^2)$$ và $$a_1,\ldots,a_n$$ là các hằng số thực thì

$$
\sum_{j=1}^n a_jX_j
\sim\mathcal N\left(\sum_{j=1}^n a_j\mu_j,\ \sum_{j=1}^n a_j^2\sigma_j^2\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ $$X=\mu+\sigma Z$$, hàm sinh moment là $$M_X(t)=e^{\mu t}M_Z(\sigma t)=e^{\mu t+\sigma^2t^2/2}$$. Tương tự, $$M_{aX+b}(t)=e^{bt}M_X(at)=e^{(a\mu+b)t+a^2\sigma^2t^2/2}$$, nên $$aX+b$$ có phân phối chuẩn với hai tham số đã nêu. Đối với tổng, tính độc lập cho phép tách kỳ vọng của tích thành tích các kỳ vọng.

$$
M_{\sum_j a_jX_j}(t)
=\prod_{j=1}^n e^{a_j\mu_jt+a_j^2\sigma_j^2t^2/2}
=\exp\left(t\sum_{j=1}^n a_j\mu_j+\frac{t^2}{2}\sum_{j=1}^n a_j^2\sigma_j^2\right).
$$

Biểu thức thu được là hàm sinh moment của phân phối chuẩn có kỳ vọng $$\sum_{j=1}^n a_j\mu_j$$ và phương sai $$\sum_{j=1}^n a_j^2\sigma_j^2$$. Vì hàm sinh moment hữu hạn trong một lân cận của $$0$$, nó xác định duy nhất phân phối.

</details>

Với mẫu IID từ $$\mathcal N(\mu,\sigma^2)$$, đặt $$a_j=1/n$$ cho mọi $$j$$ để được $$\overline X_n\sim\mathcal N(\mu,\sigma^2/n)$$ với mỗi $$n\ge1$$. Với mẫu IID có phân phối tổng quát hơn và phương sai hữu hạn, dương, [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}) cho giới hạn chuẩn sau khi trừ kỳ vọng và chuẩn hóa độ lệch chuẩn của trung bình mẫu.

Nếu $$Z\sim\mathcal N(0,1)$$ thì $$Z^2$$ có phân phối chi bình phương với một bậc tự do. Với $$x\ge0$$, hàm phân phối của $$Z^2$$ là $$\mathbb P(-\sqrt x\le Z\le\sqrt x)=2\Phi(\sqrt x)-1$$.

## Xấp xỉ phân phối nhị thức bằng phân phối chuẩn {#normal-approximation-to-the-binomial}

Cho $$S_n$$ có [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}) với tham số $$n,p$$, và đặt $$q=1-p$$. Vì $$S_n$$ là tổng của $$n$$ biến Bernoulli IID, khi $$0<p<1$$ cố định, [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/#binomial-approximation-and-continuity-correction' | relative_url }}) cho

$$
\frac{S_n-np}{\sqrt{npq}}\xrightarrow{d}\mathcal N(0,1).
$$

Với hai số nguyên $$a\le b$$, biến cố $$\{a\le S_n\le b\}$$ trùng với $$\{a-\tfrac12<S_n<b+\tfrac12\}$$ vì $$S_n$$ nhận giá trị nguyên. **Hiệu chỉnh liên tục** dùng hai đầu mút đã dịch để tính xác suất xấp xỉ bằng phân phối chuẩn $$\mathcal N(np,npq)$$.

$$
\mathbb P(a\le S_n\le b)\ \approx\
\Phi\!\left(\frac{b+\tfrac12-np}{\sqrt{npq}}\right)
-\Phi\!\left(\frac{a-\tfrac12-np}{\sqrt{npq}}\right).
$$

Khoảng đã hiệu chỉnh bao trọn các khoảng độ rộng $$1$$ có tâm tại từng số nguyên từ $$a$$ đến $$b$$. Độ chính xác ở cỡ mẫu hữu hạn phụ thuộc vào $$np$$, $$nq$$ và khoảng xác suất đang xét.

**Ví dụ.** Cho $$S_{60}\sim\operatorname{Bin}(60,0.4)$$. Cộng chín xác suất nhị thức từ $$20$$ đến $$28$$ cho kết quả $$\mathbb P(20\le S_{60}\le28)\approx0.76466$$. Phân phối chuẩn dùng để xấp xỉ có kỳ vọng $$24$$ và phương sai $$14.4$$. Hai đầu mút sau khi hiệu chỉnh là $$19.5$$ và $$28.5$$, nên

$$
\Phi\left(\frac{28.5-24}{\sqrt{14.4}}\right)
-\Phi\left(\frac{19.5-24}{\sqrt{14.4}}\right)
\approx0.76432.
$$

Nếu xét tỷ lệ thành công $$\widehat p_{60}=S_{60}/60$$ thì biến cố trên tương đương với $$20/60\le\widehat p_{60}\le28/60$$. Để áp dụng hiệu chỉnh liên tục, nhân hai đầu mút với $$60$$ để đưa về số lần thành công.

## Phân phối chuẩn đa biến {#the-multivariate-normal-distribution}

Để xác định một phân phối chuẩn đa biến, ta xét phân phối của mọi tổ hợp tuyến tính của các tọa độ. Điều kiện này chi phối cả phân phối biên của từng tọa độ và cách các tọa độ biến thiên cùng nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuẩn đa biến)</p>

Một vector ngẫu nhiên $$\boldsymbol X\in\mathbb R^d$$ có **phân phối chuẩn đa biến** (còn gọi là **phân phối Gauss đa biến**) nếu $$a^\top\boldsymbol X$$ có phân phối chuẩn một chiều với mọi $$a\in\mathbb R^d$$. Tổ hợp tuyến tính là biến hằng được xem là phân phối chuẩn có phương sai $$0$$. Ta viết $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$, với vector kỳ vọng $$\boldsymbol\mu=\mathbb E[\boldsymbol X]$$ và ma trận hiệp phương sai $$\Sigma=\operatorname{Cov}(\boldsymbol X)$$.

</div>

### Cách xây dựng và hàm đặc trưng {#construction-and-characteristic-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xây dựng và xác định phân phối Gauss)</p>

Cho ma trận đối xứng nửa xác định dương $$\Sigma\in\mathbb R^{d\times d}$$ và vector $$\boldsymbol\mu\in\mathbb R^d$$. Chọn $$B\in\mathbb R^{d\times m}$$ sao cho $$BB^\top=\Sigma$$. Gọi $$\boldsymbol Z\in\mathbb R^m$$ là vector gồm các tọa độ chuẩn tắc độc lập. Khi đó $$\boldsymbol X=\boldsymbol\mu+B\boldsymbol Z$$ có phân phối $$\mathcal N_d(\boldsymbol\mu,\Sigma)$$ với hàm đặc trưng

$$
\varphi_{\boldsymbol X}(t)
=\mathbb E[e^{it^\top\boldsymbol X}]
=\exp\!\left(it^\top\boldsymbol\mu-\frac12 t^\top\Sigma t\right),
\qquad t\in\mathbb R^d.
$$

Vector kỳ vọng $$\boldsymbol\mu$$ và ma trận hiệp phương sai $$\Sigma$$ xác định duy nhất phân phối chuẩn đa biến.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

**Xây dựng vector chuẩn.** Chéo hóa $$\Sigma=Q\Lambda Q^\top$$ với $$Q$$ trực giao và $$\Lambda$$ chứa các giá trị riêng không âm trên đường chéo. Lấy căn bậc hai từng giá trị riêng, ta có thể chọn $$B=Q\Lambda^{1/2}$$ sao cho $$BB^\top=\Sigma$$. Với mỗi $$a\in\mathbb R^d$$, tổ hợp tuyến tính $$a^\top\boldsymbol X=a^\top\boldsymbol\mu+(B^\top a)^\top\boldsymbol Z$$ là một tổng có trọng số của các biến chuẩn độc lập cộng với hằng số. Kỳ vọng bằng $$a^\top\boldsymbol\mu$$, còn phương sai bằng $$\lVert B^\top a\rVert^2=a^\top\Sigma a$$. Điều này cho thấy $$\boldsymbol X$$ có phân phối chuẩn đa biến với các tham số đã nêu.

**Xác định phân phối.** Với bất kỳ vector chuẩn đa biến nào có tham số $$\boldsymbol\mu,\Sigma$$, tổ hợp $$t^\top\boldsymbol X$$ có phân phối chuẩn một chiều với kỳ vọng $$t^\top\boldsymbol\mu$$ và phương sai $$t^\top\Sigma t$$. Tính hàm đặc trưng của tổ hợp này tại đối số $$1$$ cho công thức trong định lý. Tính duy nhất của hàm đặc trưng đồng thời xác định phân phối của $$\boldsymbol X$$.

</details>

Tính hàm sinh moment của $$t^\top\boldsymbol X$$ tại đối số $$1$$ cũng cho $$M_{\boldsymbol X}(t)=\exp(t^\top\boldsymbol\mu+\tfrac12t^\top\Sigma t)$$. Nếu $$\Sigma$$ suy biến thì $$\boldsymbol X-\boldsymbol\mu=B\boldsymbol Z$$ nằm a.s. trong không gian ảnh của $$B$$. Vì $$\operatorname{rank}(B)=\operatorname{rank}(\Sigma)<d$$, đây là một không gian con thực sự của $$\mathbb R^d$$. Phân phối khi đó tập trung trên một không gian affine có số chiều nhỏ hơn $$d$$.

### Mật độ đồng thời và hình học của hiệp phương sai {#joint-density-and-covariance-geometry}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mật độ của vector Gauss không suy biến)</p>

Nếu $$\Sigma$$ xác định dương thì $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$ có mật độ đồng thời

$$
f_{\boldsymbol X}(x)=
\frac{\exp\!\left[-\tfrac12(x-\boldsymbol\mu)^\top
       \Sigma^{-1}(x-\boldsymbol\mu)\right]}
     {(2\pi)^{d/2}\sqrt{\det\Sigma}},
\qquad x\in\mathbb R^d.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn ma trận khả nghịch $$B$$ sao cho $$BB^\top=\Sigma$$. Vì các tọa độ của $$\boldsymbol Z$$ là chuẩn tắc độc lập, mật độ đồng thời là tích các mật độ biên, bằng $$(2\pi)^{-d/2}\exp(-z^\top z/2)$$. Phép đổi biến $$x=\boldsymbol\mu+Bz$$ có ánh xạ ngược $$z=B^{-1}(x-\boldsymbol\mu)$$. Định thức Jacobi của ánh xạ ngược có giá trị tuyệt đối $$1/\lvert\det B\rvert=1/\sqrt{\det\Sigma}$$ vì $$(\det B)^2=\det\Sigma$$. Số hạng $$z^\top z$$ trong mật độ đổi thành

$$
z^\top z=(x-\boldsymbol\mu)^\top B^{-\top}B^{-1}(x-\boldsymbol\mu)
=(x-\boldsymbol\mu)^\top\Sigma^{-1}(x-\boldsymbol\mu).
$$

Thay biểu thức của $$z^\top z$$ vào mật độ của $$\boldsymbol Z$$ rồi nhân với $$1/\sqrt{\det\Sigma}$$, ta được mật độ của $$\boldsymbol X$$.

</details>

Dạng toàn phương trong số mũ là bình phương **khoảng cách Mahalanobis** từ $$x$$ đến $$\boldsymbol\mu$$. Trong cơ sở trực chuẩn gồm các vector riêng của $$\Sigma$$, dạng này bằng $$\sum_{j=1}^d u_j^2/\lambda_j$$, với $$u_j$$ là các tọa độ của $$x-\boldsymbol\mu$$ và $$\lambda_j$$ là các giá trị riêng. Vì vậy, các mặt đồng mức mật độ là các ellipsoid có phương trục chính theo các vector riêng và độ dài bán trục tỷ lệ với $$\sqrt{\lambda_j}$$.

Chọn $$B=\Sigma^{1/2}$$ trong cách biểu diễn $$\boldsymbol X=\boldsymbol\mu+B\boldsymbol Z$$. Phép làm trắng $$\Sigma^{-1/2}(\boldsymbol X-\boldsymbol\mu)$$ cho lại $$\boldsymbol Z$$, có các tọa độ chuẩn tắc độc lập. Tổng bình phương của chúng, cũng là bình phương khoảng cách Mahalanobis từ $$\boldsymbol X$$ đến $$\boldsymbol\mu$$, có phân phối chi bình phương với $$d$$ bậc tự do.

### Ánh xạ affine, phân phối biên và tính độc lập {#affine-maps-marginals-and-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ affine và các khối biến Gauss độc lập)</p>

Cho $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$, ma trận cố định $$A\in\mathbb R^{m\times d}$$ và vector $$b\in\mathbb R^m$$. Khi đó,

$$
A\boldsymbol X+b\sim\mathcal N_m(A\boldsymbol\mu+b,A\Sigma A^\top).
$$

Chọn một số tọa độ của $$\boldsymbol X$$ cho một vector con có phân phối chuẩn, với kỳ vọng và ma trận hiệp phương sai lấy theo đúng các chỉ số đã chọn. Nếu $$(\boldsymbol U,\boldsymbol V)$$ có phân phối chuẩn đồng thời thì hai khối $$\boldsymbol U,\boldsymbol V$$ độc lập khi và chỉ khi $$\operatorname{Cov}(\boldsymbol U,\boldsymbol V)=0$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mọi $$a\in\mathbb R^m$$, ta có $$a^\top(A\boldsymbol X+b)=(A^\top a)^\top\boldsymbol X+a^\top b$$. Đây là một biến chuẩn vì $$(A^\top a)^\top\boldsymbol X$$ là tổ hợp tuyến tính của $$\boldsymbol X$$. Kỳ vọng và ma trận hiệp phương sai của $$A\boldsymbol X+b$$ lần lượt là $$A\boldsymbol\mu+b$$ và $$A\Sigma A^\top$$. Khi $$A$$ là ma trận chọn tọa độ và $$b=0$$, ta thu được kết quả về phân phối biên.

Nếu hai khối độc lập thì mọi hiệp phương sai giữa một tọa độ của $$\boldsymbol U$$ và một tọa độ của $$\boldsymbol V$$ đều bằng $$0$$. Ngược lại, nếu khối hiệp phương sai chéo bằng $$0$$, số mũ trong hàm đặc trưng đồng thời tách thành hai số hạng, mỗi số hạng chỉ phụ thuộc vào một khối. Do đó hàm đặc trưng đồng thời bằng tích hai hàm đặc trưng biên. Theo tính duy nhất của hàm đặc trưng, phân phối đồng thời bằng tích hai phân phối biên, nên hai khối độc lập.

</details>

Với hai vector chuẩn độc lập cùng chiều, mọi tổ hợp tuyến tính của tổng là tổng hai biến chuẩn độc lập. Vì vậy tổng cũng có phân phối chuẩn đa biến. Nếu hai vector có kỳ vọng $$\boldsymbol\mu_1,\boldsymbol\mu_2$$ và ma trận hiệp phương sai $$\Sigma_1,\Sigma_2$$, tổng có kỳ vọng $$\boldsymbol\mu_1+\boldsymbol\mu_2$$ và ma trận hiệp phương sai $$\Sigma_1+\Sigma_2$$.

**Ví dụ về vai trò của giả thiết chuẩn đồng thời.** Lấy $$Z\sim\mathcal N(0,1)$$ và biến $$S$$ độc lập với $$Z$$, nhận $$-1$$ và $$1$$ với xác suất $$1/2$$ mỗi giá trị. Đặt $$X=Z$$ và $$Y=SZ$$. Do phân phối của $$Z$$ đối xứng, cả $$X$$ và $$Y$$ đều có phân phối chuẩn tắc. Hiệp phương sai bằng $$\mathbb E[S]\mathbb E[Z^2]=0$$. Hai biến vẫn phụ thuộc vì $$\lvert X\rvert=\lvert Y\rvert$$ a.s. và $$\lvert X\rvert$$ có phân phối liên tục. Ngoài ra, $$X+Y=(1+S)Z$$ nhận giá trị $$0$$ với xác suất $$1/2$$ và nhận giá trị khác $$0$$ với xác suất $$1/2$$. Tổng này không có phân phối chuẩn, nên cặp $$(X,Y)$$ không có phân phối chuẩn đồng thời.

## Phân phối chuẩn hai biến {#the-bivariate-normal-distribution}

Cho $$Z,W$$ là hai biến chuẩn tắc độc lập. Với $$\sigma_X,\sigma_Y>0$$ và $$-1\le\rho\le1$$, xây dựng cặp $$(X,Y)$$ bởi

$$
X=\mu_X+\sigma_X Z,\qquad
Y=\mu_Y+\sigma_Y\bigl(\rho Z+\sqrt{1-\rho^2}\,W\bigr).
$$

Từ biểu diễn trên, $$X$$ có kỳ vọng $$\mu_X$$ và phương sai $$\sigma_X^2$$. Biến $$Y$$ có kỳ vọng $$\mu_Y$$ và phương sai $$\sigma_Y^2(\rho^2+1-\rho^2)=\sigma_Y^2$$. Vì $$\mathbb E[ZW]=0$$, hiệp phương sai bằng $$\rho\sigma_X\sigma_Y$$, nên hệ số tương quan là $$\rho$$. Khi $$\lvert\rho\rvert<1$$, ma trận hiệp phương sai khả nghịch. Đặt $$u=(x-\mu_X)/\sigma_X$$ và $$v=(y-\mu_Y)/\sigma_Y$$. Áp dụng công thức mật độ chuẩn đa biến, ta được

$$
f_{X,Y}(x,y)=
\frac{1}{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\exp\!\left[-\frac{u^2-2\rho uv+v^2}{2(1-\rho^2)}\right].
$$

Ma trận hiệp phương sai của $$(X,Y)$$ có định thức $$\sigma_X^2\sigma_Y^2(1-\rho^2)$$. Sau khi chuẩn hóa theo hai độ lệch chuẩn, ma trận hiệp phương sai của các tọa độ chuẩn hóa có đường chéo bằng $$1$$ và hai phần tử ngoài đường chéo bằng $$\rho$$. Ma trận nghịch đảo của nó cho dạng toàn phương $$(u^2-2\rho uv+v^2)/(1-\rho^2)$$.

Khi $$\rho=0$$, mật độ đồng thời bằng tích hai mật độ biên, nên $$X,Y$$ độc lập. Khi $$\rho=\pm1$$, hệ số của $$W$$ bằng $$0$$. Cặp $$(X,Y)$$ nằm a.s. trên đường thẳng $$Y=\mu_Y+\rho(\sigma_Y/\sigma_X)(X-\mu_X)$$.

### Phân phối có điều kiện trong trường hợp hai biến {#conditional-distribution-in-the-bivariate-case}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của một biến chuẩn có điều kiện theo biến chuẩn khác)</p>

Với cặp biến chuẩn hai chiều ở trên, một phiên bản của phân phối có điều kiện của $$Y$$ khi biết $$X=x$$ là

$$
Y\mid X=x\ \sim\
\mathcal N\left(
\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(x-\mu_X),
\ \sigma_Y^2(1-\rho^2)
\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ biểu diễn của $$X$$, ta có $$Z=(X-\mu_X)/\sigma_X$$. Thay vào biểu thức của $$Y$$.

$$
Y=\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(X-\mu_X)
  +\sigma_Y\sqrt{1-\rho^2}\,W.
$$

Vì $$X$$ là hàm của $$Z$$ và $$W$$ độc lập với $$Z$$, nên $$W$$ độc lập với $$X$$. Khi biết $$X=x$$, hai số hạng đầu xác định kỳ vọng có điều kiện. Số hạng chứa $$W$$ vẫn có kỳ vọng $$0$$ và phương sai $$\sigma_Y^2(1-\rho^2)$$. Kết quả là phân phối chuẩn trong định lý. Khi $$\rho=\pm1$$, phương sai có điều kiện bằng $$0$$ và phân phối có điều kiện tập trung tại kỳ vọng.

</details>

**Ví dụ.** Cho $$\mu_X=10$$, $$\mu_Y=20$$, $$\sigma_X=2$$, $$\sigma_Y=4$$ và $$\rho=0.75$$. Tại $$X=12$$, kỳ vọng có điều kiện bằng $$20+0.75(4/2)(12-10)=23$$. Phương sai có điều kiện bằng $$16(1-0.75^2)=7$$. Vậy $$Y\mid X=12\sim\mathcal N(23,7)$$. Trong mô hình này, thay đổi giá trị $$x$$ làm thay đổi kỳ vọng có điều kiện, còn phương sai luôn bằng $$7$$.

### Phân phối có điều kiện của các khối biến Gauss {#conditional-distribution-of-gaussian-blocks}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy điều kiện trong phân phối chuẩn đa biến)</p>

Giả sử $$(\boldsymbol X,\boldsymbol Y)$$ có phân phối chuẩn đồng thời, với các vector kỳ vọng $$\boldsymbol\mu_X,\boldsymbol\mu_Y$$ và ma trận hiệp phương sai dạng khối

$$
\Sigma=
\begin{pmatrix}
\Sigma_{XX}&\Sigma_{XY}\\
\Sigma_{YX}&\Sigma_{YY}
\end{pmatrix},
\qquad \Sigma_{YY}\ \text{khả nghịch}.
$$

Một phiên bản của phân phối có điều kiện của $$\boldsymbol X$$ khi biết $$\boldsymbol Y=y$$ là phân phối chuẩn có vector kỳ vọng và ma trận hiệp phương sai

$$
\begin{aligned}
\boldsymbol\mu_{X\mid y}
&=\boldsymbol\mu_X+\Sigma_{XY}\Sigma_{YY}^{-1}(y-\boldsymbol\mu_Y),\\
\Sigma_{X\mid Y}
&=\Sigma_{XX}-\Sigma_{XY}\Sigma_{YY}^{-1}\Sigma_{YX}.
\end{aligned}
$$

Ma trận hiệp phương sai có điều kiện là **phần bù Schur** của khối $$\Sigma_{YY}$$ trong $$\Sigma$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$C=\Sigma_{XY}\Sigma_{YY}^{-1}$$ và $$R=\boldsymbol X-\boldsymbol\mu_X-C(\boldsymbol Y-\boldsymbol\mu_Y)$$. Đây là phần dư sau khi trừ đi hạng affine theo $$\boldsymbol Y$$. Cặp $$(R,\boldsymbol Y)$$ có phân phối chuẩn đồng thời vì là ảnh của $$(\boldsymbol X,\boldsymbol Y)$$ qua một ánh xạ affine. Ma trận hiệp phương sai chéo của cặp này là

$$
\operatorname{Cov}(R,\boldsymbol Y)
=\Sigma_{XY}-C\Sigma_{YY}=0,
$$

Do hai khối chuẩn đồng thời có hiệp phương sai chéo bằng $$0$$, $$R$$ độc lập với $$\boldsymbol Y$$. Khai triển phương sai của phần dư, rồi dùng $$C\Sigma_{YY}=\Sigma_{XY}$$ để rút gọn, ta được

$$
\operatorname{Cov}(R)
=\Sigma_{XX}-C\Sigma_{YX}-\Sigma_{XY}C^\top+C\Sigma_{YY}C^\top
=\Sigma_{XX}-\Sigma_{XY}\Sigma_{YY}^{-1}\Sigma_{YX}.
$$

Viết lại $$\boldsymbol X=\boldsymbol\mu_X+C(\boldsymbol Y-\boldsymbol\mu_Y)+R$$. Khi biết $$\boldsymbol Y=y$$, hạng affine trở thành vector cố định $$\boldsymbol\mu_X+C(y-\boldsymbol\mu_Y)$$. Phần dư $$R$$ độc lập với $$\boldsymbol Y$$ và có kỳ vọng $$\boldsymbol 0$$, nên giữ nguyên phân phối chuẩn cùng ma trận hiệp phương sai vừa tính. Cộng vector cố định vào phần dư cho phân phối có điều kiện trong định lý.

</details>

## Mô phỏng bằng phép biến đổi Box–Muller {#simulation-by-the-boxmuller-transform}

Phép đổi sang tọa độ cực cũng cho một cách mô phỏng hai biến chuẩn tắc độc lập. Giả sử $$Z,W\sim\mathcal N(0,1)$$ độc lập. Viết $$(Z,W)=(R\cos\Theta,R\sin\Theta)$$, ta được mật độ đồng thời của bán kính và góc

$$
f_{R,\Theta}(r,\theta)=\frac1{2\pi} r e^{-r^2/2},
\qquad r>0,\quad 0\le\theta<2\pi.
$$

Thừa số $$r$$ đến từ định thức Jacobi. Mật độ đồng thời tách thành tích của mật độ góc đều trên $$[0,2\pi)$$ và mật độ bán kính $$r e^{-r^2/2}$$ trên $$(0,\infty)$$. Vì vậy $$R$$ và $$\Theta$$ độc lập, với $$F_R(r)=1-e^{-r^2/2}$$ khi $$r>0$$. Dùng phép biến đổi ngược, nếu $$U,V$$ độc lập và cùng có phân phối đều trên $$(0,1)$$ thì

$$
R=\sqrt{-2\log U},\qquad \Theta=2\pi V
$$

lần lượt có phân phối của bán kính và góc cần thiết. Trong công thức của $$R$$, dùng $$U$$ thay cho $$1-U$$ vì chúng có cùng phân phối đều. Từ đó, $$R\cos\Theta$$ và $$R\sin\Theta$$ là hai biến chuẩn tắc độc lập. Sau khi mô phỏng vector $$\boldsymbol Z$$ gồm các biến chuẩn tắc độc lập, phép biến đổi $$\boldsymbol\mu+B\boldsymbol Z$$ cho vector Gauss có kỳ vọng $$\boldsymbol\mu$$ và ma trận hiệp phương sai $$BB^\top$$.

## Tài liệu tham khảo {#references}

- Bertsekas, D. P., & Tsitsiklis, J. N. (2008). [*Introduction to Probability*](https://books.google.com/books/about/Introduction_to_Probability.html?id=-oNZEAAAQBAJ) (2nd ed.). Athena Scientific.
- Forbes, C., Evans, M., Hastings, N., & Peacock, B. (2011). [*Statistical Distributions*](https://www.wiley.com/en-us/shop/general-introductory-statistics/statistical-distributions-4th-edition-p-9780470627242) (4th ed.). John Wiley & Sons.
- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
