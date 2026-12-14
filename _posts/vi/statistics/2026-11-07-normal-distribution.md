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

Phân phối chuẩn là một họ phân phối vị trí–tỉ lệ trên đường thẳng thực. Mở rộng sang nhiều biến, ta dùng vectơ kỳ vọng và ma trận hiệp phương sai để mô tả phân phối đồng thời. Ta bắt đầu từ mật độ chuẩn tắc rồi suy ra các quy tắc cho phép biến đổi tuyến tính, tổng và phân phối có điều kiện.

Trong ký hiệu $$\mathcal N(\mu,\sigma^2)$$, tham số thứ hai là phương sai. Xem các bài [Phân phối]{{ '/vi/writing/probability/distribution/' | relative_url }} và [Kỳ vọng]{{ '/vi/writing/probability/expectation/' | relative_url }} để ôn lại định nghĩa của mật độ, hàm phân phối tích lũy và hiệp phương sai.

## Phân phối chuẩn tắc {#the-standard-normal-distribution}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuẩn tắc)</p>

Biến ngẫu nhiên $$Z$$ có **phân phối chuẩn tắc**, ký hiệu $$Z\sim\mathcal N(0,1)$$, nếu mật độ của nó là

$$
\phi(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2},\qquad z\in\mathbb R.
$$

Hàm phân phối tích lũy (CDF) của nó là

$$
\Phi(z)=\mathbb P(Z\le z)=\int_{-\infty}^z\phi(u)\,du.
$$

</div>

Để $$I=\int_{\mathbb R}e^{-z^2/2}\,dz$$ Việc bình phương phần tích hợp cho phép ta sử dụng các tọa độ cực trên $$\mathbb R^2$$. Tonelli biện minh cho phần tích hợp sản phẩm vì integrand không âm.

$$
\begin{aligned}
I^2
&=\int_{\mathbb R^2}e^{-(x^2+y^2)/2}\,dx\,dy\\
&=\int_0^{2\pi}\int_0^\infty e^{-r^2/2}r\,dr\,d\theta\\
&=2\pi\left[-e^{-r^2/2}\right]_{r=0}^{\infty}
=2\pi.
\end{aligned}
$$

Như $$I>0$$, ta nhận được $$I=\sqrt{2\pi}$$. Điều này cho ra các định lượng chuẩn hóa trong $$\phi$$.

Mật độ là thậm chí, vì vậy thay đổi biến từ $$u$$ đến $$-u$$ sẽ đưa ra $$\Phi(-z)=1-\Phi(z)$$ và $$\Phi(0)=1/2$$. Do đó,

$$
\mathbb P(a<Z\le b)=\Phi(b)-\Phi(a),\qquad
\mathbb P(\lvert Z\rvert\le c)=2\Phi(c)-1\quad(c\ge0).
$$

Kể từ khi $$\phi>0$$ ở khắp mọi nơi, $$\Phi$$ là liên tục và tăng chặt chẽ. Đối với $$0<p<1$$, số lượng $$z_p=\Phi^{-1}(p)$$ là số duy nhất đáp ứng $$\mathbb P(Z\le z_p)=p$$. Sự đối xứng cho ra $$z_{1-p}=-z_p$$. Các phần tích hợp CDF được đánh giá theo số, ví dụ khi tìm thấy $$z_{0.975}\approx1.96$$.

Các dẫn xuất $$\phi'(z)=-z\phi(z)$$ cho chế độ độc đáo tại $$0$$. Sự đối xứng cho thấy trung bình là $$0$$. Kể từ $$\phi''(z)=(z^2-1)\phi(z)$$, các điểm xoay là ở $$-1$$ và $$1$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mômen và các phép biến đổi của phân phối chuẩn tắc)</p>

Tất cả những khoảnh khắc tuyệt đối đều hữu hạn. Những khoảnh khắc kỳ lạ biến mất, và cho $$k\ge1$$ những khoảnh khắc đôi là

$$
\mathbb E[Z^{2k}]=(2k-1)(2k-3)\cdots1=\frac{(2k)!}{2^k k!}.
$$

Chức năng tạo thời điểm và hàm đặc trưng là

$$
M_Z(t)=e^{t^2/2},
\qquad
\varphi_Z(t)=e^{-t^2/2},
\qquad t\in\mathbb R.
$$

Đặc biệt là $$\mathbb E[Z]=0$$ và $$\operatorname{Var}(Z)=1$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

1. Vỏ biểu thức của $$\phi$$ làm cho mọi năng lượng của $$\lvert Z\rvert$$ có thể tích hợp. Những khoảnh khắc kỳ lạ biến mất bởi sự đối xứng. Đối với $$n\ge2$$, việc tích hợp bằng các bộ phận với $$\phi'(z)=-z\phi(z)$$ cho ra

   $$
   \begin{aligned}
   \mathbb E[Z^n]
   &=-\int_{\mathbb R}z^{n-1}\phi'(z)\,dz\\
   &=-\left[z^{n-1}\phi(z)\right]_{-\infty}^{\infty}
     +(n-1)\int_{\mathbb R}z^{n-2}\phi(z)\,dz\\
   &=(n-1)\mathbb E[Z^{n-2}].
   \end{aligned}
   $$

   Các thuật ngữ biên biến mất vì đuôi Gaussian phân hủy nhanh hơn bất kỳ đa nôn nào. Bắt đầu từ $$\mathbb E[Z^0]=1$$ cho các khoảnh khắc bình đẳng.
2. Cấp đầy hình vuông trong phần tích hợp MGF.

   $$
   M_Z(t)
   =\frac{1}{\sqrt{2\pi}}\int_{\mathbb R} e^{tz-z^2/2}\,dz
   =e^{t^2/2}\int_{\mathbb R}\phi(z-t)\,dz
   =e^{t^2/2}.
   $$

3. Vì tất cả các khoảnh khắc biểu diễn tồn tại, sự mở rộng phức tạp của MGF là phân tích trên toàn bộ trình độ phức tạp. Nó đồng ý với $$e^{t^2/2}$$ cho $$t$$ thực. Các lý thuyết và đánh giá danh tính tại $$it$$ cho ra $$\varphi_Z(t)=e^{-t^2/2}$$.

</details>

Ví dụ, $$\mathbb E[Z^4]=3$$, vì vậy bình thường tiêu chuẩn có kurtosis $$3$$ và quá curtosis $$0$$.

## Họ phân phối chuẩn vị trí–tỉ lệ {#the-normal-locationscale-family}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuẩn)</p>

Đối với $$\mu\in\mathbb R$$ và $$\sigma>0$$, luật của $$X=\mu+\sigma Z$$ với $$Z\sim\mathcal N(0,1)$$ được đánh dấu bằng $$\mathcal N(\mu,\sigma^2)$$. Nó có trung bình $$\mu$$, biến thể $$\sigma^2$$, và mật độ

$$
f_X(x)=\frac{1}{\sigma}\phi\!\left(\frac{x-\mu}{\sigma}\right)
=\frac{1}{\sigma\sqrt{2\pi}}
 \exp\!\left[-\frac{(x-\mu)^2}{2\sigma^2}\right].
$$

Khi $$\sigma^2=0$$, ta giải thích $$\mathcal N(\mu,0)$$ như khối lượng điểm ở $$\mu$$.

</div>

Công thức mật độ tiếp theo bằng cách phân biệt $$F_X(x)=\Phi((x-\mu)/\sigma)$$. Cùng một tiêu chuẩn hóa cho

$$
\mathbb P(a<X\le b)
=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right),
\qquad
F_X^{-1}(p)=\mu+\sigma z_p.
$$

Ví dụ, nếu $$X\sim\mathcal N(70,8^2)$$, thì $$\mathbb P(62<X\le78)=2\Phi(1)-1\approx0.683$$. Thi suất bên trong $$\mu\pm2\sigma$$ là khoảng $$0.9545$$, và xác suất bên trong $$\mu\pm3\sigma$$ là khoảng $$0.9973$$. Các giá trị này đến từ cùng công thức $$2\Phi(c)-1$$.

### Biến đổi affine và tổng các biến độc lập {#affine-transformations-and-independent-sums}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính đóng đối với ánh xạ affine và tổng độc lập)</p>

Nếu $$X\sim\mathcal N(\mu,\sigma^2)$$ và $$a,b$$ là các định vị, thì $$aX+b\sim\mathcal N(a\mu+b,a^2\sigma^2)$$. Nếu $$X_1,\ldots,X_n$$ độc lập với $$X_j\sim\mathcal N(\mu_j,\sigma_j^2)$$, thì

$$
\sum_{j=1}^n a_jX_j
\sim\mathcal N\left(\sum_{j=1}^n a_j\mu_j,\ \sum_{j=1}^n a_j^2\sigma_j^2\right).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một biến bình thường duy nhất, quy tắc chuyển đổi affine cho MGF là $$M_X(t)=e^{\mu t+\sigma^2t^2/2}$$. Việc áp dụng lại quy tắc với $$aX+b$$ thay đổi hai hệ số thành $$a\mu+b$$ và $$a^2\sigma^2$$. Đối với tổng số, độc lập cho

$$
M_{\sum_j a_jX_j}(t)
=\prod_{j=1}^n e^{a_j\mu_jt+a_j^2\sigma_j^2t^2/2}
=\exp\left(t\sum_{j=1}^n a_j\mu_j+\frac{t^2}{2}\sum_{j=1}^n a_j^2\sigma_j^2\right).
$$

Đây là MGF của luật bình thường. Sự độc đáo của MGF xác định sự phân phối.

</details>

Đặc biệt, trung bình mẫu của một mẫu bình thường IID có quy luật chính xác $$\overline X_n\sim\mathcal N(\mu,\sigma^2/n)$$ cho mỗi $$n\ge1$$. Đối với các mẫu IID chung hơn với sự biến đổi tích cực hữu hạn, [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/' | relative_url }}) cho ra một giới hạn bình thường sau khi tập trung và quy mô. Ngoài ra, $$Z^2$$ có phân phối chi-quad với một mức độ tự do. CDF của nó ở $$x\ge0$$ là $$\mathbb P(-\sqrt x\le Z\le\sqrt x)=2\Phi(\sqrt x)-1$$.

## Xấp xỉ phân phối nhị thức bằng phân phối chuẩn {#normal-approximation-to-the-binomial}

Hãy để $$S_n$$ có [phân phối nhị thức]({{ '/vi/writing/statistics/binomial-distribution/' | relative_url }}) với các tham số $$n$$ và $$p$$, và viết $$q=1-p$$. Đối với cố định $$0<p<1$$, [Định lý giới hạn trung tâm]({{ '/vi/writing/probability/central-limit-theorem/#binomial-approximation-and-continuity-correction' | relative_url }}) cho

$$
\frac{S_n-np}{\sqrt{npq}}\xrightarrow{d}\mathcal N(0,1).
$$

Đối với khoảng thời gian số nguyên $$a\le S_n\le b$$, sự điều chỉnh liên tục thay thế các điểm cuối bằng $$a-\tfrac12$$ và $$b+\tfrac12$$ trước khi chuẩn hóa.

$$
\mathbb P(a\le S_n\le b)\ \approx\
\Phi\!\left(\frac{b+\tfrac12-np}{\sqrt{npq}}\right)
-\Phi\!\left(\frac{a-\tfrac12-np}{\sqrt{npq}}\right).
$$

Khoảng thời gian được sửa chữa bao gồm các tế bào chiều rộng đơn vị tập trung vào số nguyên từ $$a$$ đến $$b$$. Sự gần gũi là hữu ích khi cả số thành công dự kiến $$np$$ và số thất bại dự kiến $$nq$$ đủ lớn để có độ chính xác mong muốn.

**Một ví dụ đã được thực hiện.** Đối với $$S_{60}\sim\operatorname{Bin}(60,0.4)$$, xác suất chính xác của $$20\le S_{60}\le28$$ là tổng của chín khối lượng nhị phân, khoảng $$0.76466$$. Sự gần gũi bình thường có trung bình $$24$$ và biến thể $$14.4$$. Các điểm cuối được sửa là $$19.5$$ và $$28.5$$, cho

$$
\Phi\left(\frac{28.5-24}{\sqrt{14.4}}\right)
-\Phi\left(\frac{19.5-24}{\sqrt{14.4}}\right)
\approx0.76432.
$$

Về tỷ lệ, sự kiện là $$20/60\le\widehat p_{60}\le28/60$$. Việc nhân điểm cuối bằng kích thước mẫu sẽ thu hồi giới hạn số nguyên trước khi chỉnh sửa liên tục.

## Phân phối chuẩn đa biến {#the-multivariate-normal-distribution}

Một vectơ có thể có các phối hợp bình thường trong khi luật chung của nó phụ thuộc vào cách các phối hợp đó liên quan. định nghĩa bình thường đa biến đòi hỏi bình thường của mỗi kết hợp tuyến tính, điều này cũng kiểm soát các mối quan hệ đó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối chuẩn đa biến)</p>

Một vectơ ngẫu nhiên $$\boldsymbol X\in\mathbb R^d$$ là **đa biến số bình thường**, hoặc **cùng với Gaussian**, nếu $$a^\top\boldsymbol X$$ có một định luật bình thường một chiều cho mỗi $$a\in\mathbb R^d$$. Các kết hợp tuyến tính liên tục được phép. Ta viết $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$ cho trung bình vectơ $$\boldsymbol\mu$$ và matrix covariance $$\Sigma$$.

</div>

### Cách xây dựng và hàm đặc trưng {#construction-and-characteristic-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xây dựng và xác định phân phối Gauss)</p>

Cho $$\Sigma$$ là một matrix bán xác định tích cực đối xứng $$d\times d$$ và để $$\boldsymbol\mu\in\mathbb R^d$$. Chọn một matrix $$B$$ với $$BB^\top=\Sigma$$ và để $$\boldsymbol Z$$ có các phối hợp chuẩn bình thường độc lập của chiều kích cần thiết. Vậy $$\boldsymbol\mu+B\boldsymbol Z$$ có luật $$\mathcal N_d(\boldsymbol\mu,\Sigma)$$. Hàm đặc trưng của nó là

$$
\varphi_{\boldsymbol X}(t)
=\mathbb E[e^{it^\top\boldsymbol X}]
=\exp\!\left(it^\top\boldsymbol\mu-\frac12 t^\top\Sigma t\right),
\qquad t\in\mathbb R^d.
$$

Mỗi vectơ Gaussian chung với trung bình và tính hợp biến này đều có cùng một luật.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Một gốc vuông matrix tồn tại bằng cách châm ngọc $$\Sigma$$ và lấy gốc vuông của mỗi giá trị bản thân không âm. Trong cấu trúc, $$a^\top\boldsymbol X=a^\top\boldsymbol\mu+(B^\top a)^\top\boldsymbol Z$$ là một tổng số cân nặng của các biến bình thường độc lập. Tỷ lệ trung bình của nó là $$a^\top\boldsymbol\mu$$ và sự biến động của nó là $$\lVert B^\top a\rVert^2=a^\top\Sigma a$$. Do đó, vectơ được xây dựng là cùng nhau Gaussian.

Đối với bất kỳ vectơ Gaussian chung nào, trung bình và biến số của $$t^\top\boldsymbol X$$ là $$t^\top\boldsymbol\mu$$ và $$t^\top\Sigma t$$. Tận dụng hàm đặc trưng bình thường một chiều cho biến này tại lập luận $$1$$. Điều này tạo ra công thức được hiển thị. Sự độc đáo của các hàm đặc trưng chung sau đó xác định luật.

</details>

MGF đa biến tương tự là $$M_{\boldsymbol X}(t)=\mathbb E[e^{t^\top\boldsymbol X}]=\exp(t^\top\boldsymbol\mu+\tfrac12t^\top\Sigma t)$$. Nếu $$\Sigma$$ là đơn vị, thì $$\boldsymbol X-\boldsymbol\mu$$ nằm hầu chắc chắn trong phạm vi $$B$$, một không gian phụ tuyến tính thích hợp của $$\mathbb R^d$$.

### Mật độ đồng thời và hình học của hiệp phương sai {#joint-density-and-covariance-geometry}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Mật độ của vectơ Gauss không suy biến)</p>

Nếu $$\Sigma$$ là xác định tích cực, thì $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$ có mật độ liên kết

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

Hãy lấy một gốc vuông đảo ngược $$B$$ với $$BB^\top=\Sigma$$. Các phối hợp chuẩn bình thường độc lập cho $$\boldsymbol Z$$ mật độ chung $$(2\pi)^{-d/2}\exp(-z^\top z/2)$$. Trong sự thay đổi của biến $$x=\boldsymbol\mu+Bz$$, ngược là $$z=B^{-1}(x-\boldsymbol\mu)$$ và Jacobian của nó có định số tuyệt đối $$1/\sqrt{\det\Sigma}$$, kể từ khi $$(\det B)^2=\det\Sigma$$. Hơn nữa,

$$
z^\top z=(x-\boldsymbol\mu)^\top B^{-\top}B^{-1}(x-\boldsymbol\mu)
=(x-\boldsymbol\mu)^\top\Sigma^{-1}(x-\boldsymbol\mu).
$$

Thay thế hai biểu hiện này vào mật độ biến đổi.

</details>

Hình thức vuông trong nhân là vuông **Khoảng cách của Mahalanobis** từ trung bình. Trong một cơ sở riêng cho $$\Sigma$$, nó là $$\sum_{j=1}^d u_j^2/\lambda_j$$, nơi $$u_j$$ là các phối hợp trung tâm và $$\lambda_j$$ là các giá trị riêng của sự đa dạng. Do đó, đường nét mật độ liên tục là hình elipsoid với các hướng chính được cung cấp bởi các vectơ tự và chiều dài trục tương xứng với $$\sqrt{\lambda_j}$$. Trắng bằng $$\Sigma^{-1/2}(\boldsymbol X-\boldsymbol\mu)$$ tạo ra một vectơ Gaussian tiêu chuẩn. Quy tắc Euclidean vuông của nó, và do đó khoảng cách Mahalanobis vuông $$\boldsymbol X$$, có một luật chi vuông với $$d$$ độ tự do.

### Ánh xạ affine, phân phối biên và tính độc lập {#affine-maps-marginals-and-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Ánh xạ affine và các khối biến Gauss độc lập)</p>

Nếu $$\boldsymbol X\sim\mathcal N_d(\boldsymbol\mu,\Sigma)$$, thì đối với một số liệu xác định $$m\times d$$ là $$A$$ và $$b\in\mathbb R^m$$,

$$
A\boldsymbol X+b\sim\mathcal N_m(A\boldsymbol\mu+b,A\Sigma A^\top).
$$

Đặc biệt, các subvector là Gaussian, với các mục tương ứng của $$\boldsymbol\mu$$ và các submatrix của $$\Sigma$$. Nếu $$\boldsymbol U,\boldsymbol V$$ là chung Gaussian, hai khối độc lập chính xác khi matrix cross-covariance của họ là không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với bất kỳ $$a\in\mathbb R^m$$ nào, dự đoán $$a^\top(A\boldsymbol X+b)=(A^\top a)^\top\boldsymbol X+a^\top b$$ là bình thường. Độ tuyến tính của kỳ vọng và danh tính tính hợp tác cho các tham số được hiển thị. Việc chọn các tọa độ là một trường hợp đặc biệt của bản đồ liên kết.

Nếu các khối độc lập, tất cả các tính chất chéo là không. Về hướng khác, không tính chéo làm cho hình thức vuông trong hàm đặc trưng chung của chúng là tổng hợp một thuật ngữ trong mỗi khối. Thuật ngữ trung bình cũng tách biệt. Do đó, hàm đặc trưng chung là sản phẩm của hai hàm đặc trưng biên, đó là sự chuyển đổi của luật sản phẩm. Sự độc đáo mang lại sự độc lập.

</details>

Nếu các vectơ Gaussian độc lập cùng chiều có trung bình $$\mu_1,\mu_2$$ và tính hợp $$\Sigma_1,\Sigma_2$$, tổng của chúng có trung bình $$\mu_1+\mu_2$$ và tính hợp $$\Sigma_1+\Sigma_2$$ và là Gaussian. Thật vậy, mỗi dự đoán của tổng số là tổng của các dự đoán bình thường độc lập.

Thuyết Gaussian chung là vấn đề cho sự độc lập. Hãy lấy $$Z\sim\mathcal N(0,1)$$ và một dấu hiệu công bằng độc lập $$S$$ lấy các giá trị $$-1$$ và $$1$$. Đặt $$X=Z$$ và $$Y=SZ$$. Cả hai biên đều là chuẩn bình thường theo đối xứng, và $$\operatorname{Cov}(X,Y)=\mathbb E[S]\mathbb E[Z^2]=0$$. Nhưng $$\lvert X\rvert=\lvert Y\rvert$$ hầu chắc chắn. Hơn nữa, $$X+Y=(1+S)Z$$ có nguyên tử ở 0 khối $$1/2$$ và không liên tục, vì vậy nó không phải là một khối lượng bình thường liên tục hoặc khối lượng điểm. Do đó cặp đôi không chung là Gaussian.

## Phân phối chuẩn hai biến {#the-bivariate-normal-distribution}

Cho $$Z,W$$ là các tiêu chuẩn tự do. Đối với $$\sigma_X,\sigma_Y>0$$ và $$-1\le\rho\le1$$, cấu trúc

$$
X=\mu_X+\sigma_X Z,\qquad
Y=\mu_Y+\sigma_Y\bigl(\rho Z+\sqrt{1-\rho^2}\,W\bigr).
$$

Mỗi phối hợp có trung bình và biến thể được nêu, và $$\operatorname{Cov}(X,Y)=\rho\sigma_X\sigma_Y$$ bởi vì các thuật ngữ liên quan đến $$ZW$$ có kỳ vọng bằng không. Do đó $$\rho$$ là tương quan của chúng. Đối với $$\lvert\rho\rvert<1$$, các matrix covariance là đảo ngược. Với $$u=(x-\mu_X)/\sigma_X$$ và $$v=(y-\mu_Y)/\sigma_Y$$, mật độ liên kết từ công thức đa biến trở thành

$$
f_{X,Y}(x,y)=
\frac{1}{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\exp\!\left[-\frac{u^2-2\rho uv+v^2}{2(1-\rho^2)}\right].
$$

Các định đo của matrix covariance là $$\sigma_X^2\sigma_Y^2(1-\rho^2)$$. Sự ngược lại của nó tạo ra hình thức vuông ở $$u,v$$ được hiển thị ở trên. Tại $$\rho=0$$, mật độ phân tích thành tích vào sản phẩm của mật độ biên. Tại $$\rho=1$$ hoặc $$\rho=-1$$, hệ số của $$W$$ là không, vì vậy cặp nằm trên đường $$Y=\mu_Y+\rho(\sigma_Y/\sigma_X)(X-\mu_X)$$.

### Phân phối có điều kiện trong trường hợp hai biến {#conditional-distribution-in-the-bivariate-case}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của một biến chuẩn có điều kiện theo biến chuẩn khác)</p>

Đối với cặp bình thường đa dạng trên, một phiên bản của phân phối có điều kiện là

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

Phương trình đầu tiên trong đại diện cho $$Z=(X-\mu_X)/\sigma_X$$, vì vậy

$$
Y=\mu_Y+\rho\frac{\sigma_Y}{\sigma_X}(X-\mu_X)
  +\sigma_Y\sqrt{1-\rho^2}\,W.
$$

Vì $$W$$ độc lập với $$Z$$, nó độc lập với $$X$$. Do đó, điều kiện $$X=x$$ thay thế thuật ngữ có liên quan bằng giá trị của nó ở $$x$$ và không thay đổi luật $$W$$. Tỷ lệ trung bình và sự biến đổi được tạo ra chính xác là hai tham số trên.

</details>

Ví dụ, lấy $$\mu_X=10$$, $$\mu_Y=20$$, $$\sigma_X=2$$, $$\sigma_Y=4$$ và $$\rho=0.75$$. Sau đó, trung bình điều kiện tại $$X=12$$ là $$20+0.75(4/2)(12-10)=23$$ và sự biến động điều kiện là $$16(1-0.75^2)=7$$. Do đó là $$Y\mid X=12\sim\mathcal N(23,7)$$. Sự biến động là tương tự cho mỗi giá trị điều kiện của $$x$$.

### Phân phối có điều kiện của các khối biến Gauss {#conditional-distribution-of-gaussian-blocks}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy điều kiện trong phân phối chuẩn đa biến)</p>

Giả sử $$(\boldsymbol X,\boldsymbol Y)$$ là hợp tác Gaussian với trung bình $$\boldsymbol\mu_X,\boldsymbol\mu_Y$$ và khối covariance

$$
\Sigma=
\begin{pmatrix}
\Sigma_{XX}&\Sigma_{XY}\\
\Sigma_{YX}&\Sigma_{YY}
\end{pmatrix},
\qquad \Sigma_{YY}\ \text{invertible}.
$$

Một phiên bản của phân phối có điều kiện $$\boldsymbol X$$ được đưa ra $$\boldsymbol Y=y$$ là Gaussian với

$$
\begin{aligned}
\boldsymbol\mu_{X\mid y}
&=\boldsymbol\mu_X+\Sigma_{XY}\Sigma_{YY}^{-1}(y-\boldsymbol\mu_Y),\\
\Sigma_{X\mid Y}
&=\Sigma_{XX}-\Sigma_{XY}\Sigma_{YY}^{-1}\Sigma_{YX}.
\end{aligned}
$$

Sự đồng hóa là bổ sung Schur của $$\Sigma_{YY}$$ trong $$\Sigma$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$C=\Sigma_{XY}\Sigma_{YY}^{-1}$$ và tạo thành phần còn lại $$R=\boldsymbol X-\boldsymbol\mu_X-C(\boldsymbol Y-\boldsymbol\mu_Y)$$. Cặp $$(R,\boldsymbol Y)$$ là hợp tác Gaussian bởi định lý đồ họa affine. Sự đa dạng của nó là

$$
\operatorname{Cov}(R,\boldsymbol Y)
=\Sigma_{XY}-C\Sigma_{YY}=0,
$$

Vì vậy $$R$$ là độc lập với $$\boldsymbol Y$$. Nổi rộng sự đa dạng của số dư

$$
\operatorname{Cov}(R)
=\Sigma_{XX}-C\Sigma_{YX}-\Sigma_{XY}C^\top+C\Sigma_{YY}C^\top
=\Sigma_{XX}-\Sigma_{XY}\Sigma_{YY}^{-1}\Sigma_{YX}.
$$

Giờ hãy viết $$\boldsymbol X=\boldsymbol\mu_X+C(\boldsymbol Y-\boldsymbol\mu_Y)+R$$. Với $$\boldsymbol Y=y$$ hai thuật ngữ đầu tiên được xác định và phần còn lại độc lập vẫn giữ nguyên luật Gaussian tập trung của nó. Điều này cho ra trung bình điều kiện và sự đồng biến được nêu.

</details>

## Mô phỏng bằng phép biến đổi Box–Muller {#simulation-by-the-boxmuller-transform}

Nguyên lý phối hợp cực được sử dụng để chuẩn hóa mật độ Gaussian cũng mang lại một cách để mô phỏng hai chuẩn tiêu chuẩn độc lập. Nếu $$Z,W$$ là các chuẩn tiêu chuẩn độc lập, viết $$(Z,W)=(R\cos\Theta,R\sin\Theta)$$ cho mật độ cực

$$
f_{R,\Theta}(r,\theta)=\frac1{2\pi} r e^{-r^2/2},
\qquad r>0,\quad 0\le\theta<2\pi.
$$

Các yếu tố $$r$$ là Jacobian. Mật độ phân tích thành tích thành một góc có phân phối đều trên $$[0,2\pi)$$ và bán kính với CDF $$1-e^{-r^2/2}$$. Do đó, nếu $$U,V$$ là đồng phục độc lập trên $$(0,1)$$, thì

$$
R=\sqrt{-2\log U},\qquad \Theta=2\pi V
$$

có bán kính và góc độc lập cần thiết. Các sản lượng $$R\cos\Theta$$ và $$R\sin\Theta$$ là các tiêu chuẩn tiêu chuẩn độc lập. Lấy $$\boldsymbol\mu+B\boldsymbol Z$$ vào một vectơ của các chuẩn tự do sau đó mô phỏng một vectơ Gaussian với tính hợp lệ $$BB^\top$$.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
