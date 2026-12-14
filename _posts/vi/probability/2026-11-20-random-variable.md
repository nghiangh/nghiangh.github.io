---
title: "Biến ngẫu nhiên"
slug: random-variable
topics: [probability]
order: 80
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Giả sử ta tung đồng xu hai lần và chỉ ghi số lần xuất hiện mặt ngửa. Hai kết quả $$HT$$ và $$TH$$ cho cùng một số, nên xác suất của chúng cùng đóng góp vào xác suất của giá trị đó. Biến ngẫu nhiên xác định đại lượng được ghi nhận, còn phân phối của nó mô tả cách gán xác suất cho các giá trị. Sự phân biệt này cũng giải thích điều xảy ra khi ta áp dụng một hàm lên biến ngẫu nhiên.

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất, $$\mathcal B(\mathbb R)$$ là $$\sigma$$-đại số Borel và $$\lambda$$ là độ đo Lebesgue trên $$\mathbb R$$.

## Biến ngẫu nhiên và phân phối của chúng {#random-variables-and-their-laws}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Biến ngẫu nhiên giá trị thực)</p>

Một **biến ngẫu nhiên giá trị thực** là một ánh xạ đo được $$X:(\Omega,\mathcal F)\to(\mathbb R,\mathcal B(\mathbb R))$$. Viết bằng ký hiệu, ta có

$$
X^{-1}(B)=\{\omega\in\Omega:X(\omega)\in B\}\in\mathcal F
\qquad\text{for every } B\in\mathcal B(\mathbb R).
$$

Ta viết $$\{X\in B\}$$ cho hình ảnh ngược này.

</div>

Sự đo lường đảm bảo rằng các biến cố như $$\{X\le x\}$$ và $$\{a<X\le b\}$$ có thể được gán xác suất. Trên thực tế, nó là đủ để kiểm tra rằng $$\{X\le t\}\in\mathcal F$$ cho mỗi lý tưởng $$t$$. Các nửa đường $$(-\infty,t]$$ với các điểm cuối hợp lý tạo ra $$\mathcal B(\mathbb R)$$. Các tập hợp có hình ảnh ngược nằm trong $$\mathcal F$$ tạo thành một đại số $$\sigma$$, bởi vì hình ảnh ngược bảo tồn bổ sung và hợp đếm được. Thử nghiệm máy phát điện sau đó cho phép đo lường. Xem [Không gian đo được]({{ '/vi/writing/probability/measurable-space/#measurable-functions' | relative_url }}).

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối)</p>

**phân phối** của $$X$$ là độ đo xác suất ảnh $$\mu_X=X_*\mathbb P$$ trên $$\mathcal B(\mathbb R)$$, được đưa ra bởi

$$
\mu_X(B)=\mathbb P(X\in B),\qquad B\in\mathcal B(\mathbb R).
$$

Ta viết $$X\stackrel d=Y$$ nếu là $$\mu_X=\mu_Y$$.

</div>

Phân phối là một thước đo xác suất vì hình ảnh ngược của $$\mathbb R$$ là $$\Omega$$ và hình ảnh ngược giữ cho các hợp rời nhau. Định nghĩa của nó cũng tách biệt sự bình đẳng trong phân phối từ sự bình đẳng về kết quả. Trong một cú ném công bằng, chỉ số đầu và chỉ số đuôi đều gán xác suất $$1/2$$ cho mỗi lần $$0$$ và $$1$$, mặc dù giá trị của chúng khác nhau trên mọi kết quả.

Trong hai lần ném công bằng độc lập, bốn kết quả đều có khả năng tương tự. Nếu $$X$$ đếm đầu, thì $$\mu_X(\{0\})=1/4$$, $$\mu_X(\{1\})=1/2$$ và $$\mu_X(\{2\})=1/4$$. Ví dụ: $$\mathbb P(0<X\le2)=3/4$$.

## Hàm phân phối tích lũy {#cumulative-distribution-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hàm phân phối tích lũy)</p>

Số **hàm phân phối tích lũy** (CDF) của $$X$$ là

$$
F_X(x)=\mathbb P(X\le x)=\mu_X((-\infty,x]),\qquad x\in\mathbb R.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các đặc tính và tính duy nhất của CDF)</p>

Các hàm $$F_X$$ là không giảm và liên tục bên phải, với giới hạn $$0$$ ở $$-\infty$$ và $$1$$ tại $$+\infty$$. Viết $$F_X(x^-)=\lim_{t\uparrow x}F_X(t)$$, ta có

$$
\mathbb P(a<X\le b)=F_X(b)-F_X(a),\qquad
\mathbb P(X=x)=F_X(x)-F_X(x^-)
$$

cho $$a<b$$ và $$x\in\mathbb R$$. CDF xác định phân phối $$\mu_X$$ một cách độc đáo.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với $$a<b$$, sự kiện $$\{X\le a\}$$ được chứa trong $$\{X\le b\}$$. Điều này cho ra sự đơn điệu và, bằng cách trừ khả năng của sự kiện nhỏ hơn, công thức cho $$\{a<X\le b\}$$.

Nếu $$x_n\downarrow x$$, các biến cố $$\{X\le x_n\}$$ giảm xuống còn $$\{X\le x\}$$. Sự liên tục từ trên cho phép sự liên tục đúng đắn. Nếu $$t_n\uparrow x$$ với $$t_n<x$$, các biến cố $$\{X\le t_n\}$$ tăng lên $$\{X<x\}$$. Do đó $$F_X(x^-)=\mathbb P(X<x)$$, và trừ điều này từ $$F_X(x)$$ cho ra khối lượng điểm.

Các biến cố $$\{X\le n\}$$ tăng lên $$\Omega$$ và các biến cố $$\{X\le -n\}$$ giảm xuống còn trống bởi vì $$X$$ được đánh giá thực. Sự liên tục của xác suất và tính đơn giản của $$F_X$$ đưa ra hai giới hạn.

Nếu hai phân phối có cùng một CDF, họ đồng ý về mỗi nửa đường $$(-\infty,x]$$. Những nửa đường này được đóng đối với giao hữu hạn và tạo ra đại số Borel $$\sigma$$. Tiến lý độc đáo cho các biện pháp hữu hạn trên một hệ thống tạo ra $$\pi$$ cung cấp sự bình đẳng trên mỗi tập hợp Borel.

</details>

Ví dụ về hai cú ném,

$$
F_X(x)=
\begin{cases}
0,& x<0,\\
1/4,& 0\le x<1,\\
3/4,& 1\le x<2,\\
1,& x\ge2.
\end{cases}
$$

Sự nhảy vọt ở $$x=1$$ là $$3/4-1/4=1/2$$, xác suất chính xác của một đầu.

## Mật độ và độ đo tham chiếu {#densities-and-reference-measures}

Một phân phối chỉ định xác suất trực tiếp cho các tập hợp. Một mật độ đại diện cho phân phối đó bằng cách tích hợp một hàm với một độ đo tham chiếu được chọn. Lượng đo Lebesgue sử dụng chiều dài như là tham chiếu, trong khi số đo sử dụng số điểm.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục tuyệt đối và mật độ)</p>

Trên một không gian đo $$(S,\mathcal S)$$, biện pháp $$\nu$$ là **hoàn toàn liên tục** đối với biện pháp tham chiếu $$m$$, viết là $$\nu\ll m$$, nếu:

$$
m(A)=0\implies\nu(A)=0
\qquad\text{for every }A\in\mathcal S.
$$

Một **mật độ** của $$\nu$$ đối với $$m$$ là một hàm đo không âm $$f$$ như vậy

$$
\nu(A)=\int_A f\,dm
\qquad\text{for every } A\in\mathcal S.
$$

Khi $$\nu$$ là phân phối của một biến ngẫu nhiên giá trị thực và $$m=\lambda$$, ta gọi $$f_X$$ là **hàm mật độ xác suất** (PDF). Khi phân phối được tập trung vào một bộ tính $$D$$, mật độ trên $$D$$ đối với biện pháp tính là **hàm khối xác suất** (PMF) $$p_X(t)=\mathbb P(X=t)$$.

</div>

Đối với một bộ đếm $$D$$ với $$\mathbb P(X\in D)=1$$, tính thêm đếm là $$\mathbb P(X\in B)=\sum_{t\in D\cap B}p_X(t)$$. Đặc biệt là $$F_X(x)=\sum_{t\in D,\ t\le x}p_X(t)$$. Với biện pháp Lebesgue thay vì độ đo đếm, một PDF phải đáp ứng $$f_X\ge0$$ và $$\int_{\mathbb R}f_X\,d\lambda=1$$. Ngược lại, mỗi phép đo không âm $$f$$ với phần integral $$1$$ xác định một thước đo xác suất bằng $$B\mapsto\int_B f\,d\lambda$$. Sự gia tăng tính toán được phát sinh từ sự gia tăng của bộ tích hợp trên các bộ rời nhau.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính duy nhất của mật độ xác suất)</p>

Nếu $$\nu$$ là một thước đo xác suất và $$m$$ là một thước đo tham chiếu hữu hạn $$\sigma$$ trên cùng không gian độ đo, thì $$\nu$$ có mật độ so với $$m$$ nếu và chỉ khi $$\nu\ll m$$. Hai phiên bản của mật độ đều đồng ý $$m$$ gần như ở mọi nơi. Đặc biệt, $$X$$ có một Lebesgue PDF nếu và chỉ khi $$\mu_X\ll\lambda$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$f$$ đại diện cho $$\nu$$ và $$m(A)=0$$, thì $$\nu(A)=\int_A f\,dm=0$$ bằng thuộc tính tích hợp set null.

Nếu $$\nu\ll m$$, định lý Radon – Nikodym cho ra dẫn xả có thể đo không âm $$d\nu/dm$$ đại diện cho $$\nu$$. Các giả thuyết của nó áp dụng bởi vì $$m$$ là $$\sigma$$ kết thúc và $$\nu$$ là hữu hạn. Xem [Dịch vụ ngẫu nhiên · Cụ thể liên tục và mật độ chức năng](https://randomservices.org/random/foundations/Density.html).

Nếu $$f,g$$ là hai mật độ, cả hai đều khả tích vì mỗi chúng đều có phần integral $$1$$. Đối với $$A=\{f>g\}$$, ta có $$\int_A(f-g)\,dm=\nu(A)-\nu(A)=0$$. Integrand là tích cực trên $$A$$, vì vậy tiêu chí không khả tích mang lại $$m(A)=0$$. Thay đổi $$f$$ và $$g$$ sẽ mang lại $$m(\{g>f\})=0$$. Như vậy $$f=g$$ hầu khắp nơi.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Khôi phục xác suất từ độ dày đặc)</p>

Nếu $$X$$ có PDF $$f_X$$, thì

$$
F_X(x)=\int_{-\infty}^{x}f_X(t)\,dt,\qquad
F_X(b)-F_X(a)=\int_a^b f_X(t)\,dt
$$

cho $$a<b$$. Các hàm $$F_X$$ là hoàn toàn liên tục trên mọi khoảng giới hạn và $$F_X'=f_X$$ Lebesgue - hầu như ở khắp mọi nơi. Ở một điểm mà phiên bản được chọn của $$f_X$$ là liên tục, $$F_X'(x)=f_X(x)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đưa biểu hiện mật độ vào $$(-\infty,x]$$ và $$(a,b]$$. Điểm cuối có thước Lebesgue bằng không, vì vậy việc bao gồm chúng không ảnh hưởng đến các tích hợp.

Trên bất kỳ khoảng nào có giới hạn, $$F_X$$ là một liên tục cộng với một phần không xác định của Lebesgue của hàm khả tích $$f_X$$. Các định lý cơ bản cho tích phân Lebesgue cung cấp sự liên tục tuyệt đối và bình đẳng của phái sinh với $$f_X$$ gần như ở mọi nơi.

Nếu $$f_X$$ là liên tục ở $$x$$, thì đối với $$h\ne0$$, tỷ lệ $$(F_X(x+h)-F_X(x))/h$$ là trung bình của $$f_X$$ trong khoảng giữa $$x$$ và $$x+h$$. Sự khác biệt tuyệt đối giữa trung bình này và $$f_X(x)$$ bị chặn bởi mức tối cao của $$\lvert f_X(t)-f_X(x)\rvert$$ trên khoảng đó, có xu hướng đến 0 như $$h\to0$$.

</details>

Đối với $$U\sim\operatorname{Unif}(0,1)$$, mật độ là $$\mathbf 1_{(0,1)}$$. Kết hợp cho $$F_U(x)=0$$ cho $$x\le0$$, $$F_U(x)=x$$ cho $$0<x<1$$, và $$F_U(x)=1$$ cho $$x\ge1$$. Ví dụ, $$\mathbb P(1/4<U\le3/4)=1/2$$, trong khi $$\mathbb P(U=1/2)=0$$. Một giá trị mật độ mô tả xác suất cho mỗi đơn vị chiều dài. Nó có thể vượt quá $$1$$, như nó làm cho phân phối đồng nhất về $$(0,1/2)$$ với mật độ $$2$$ trong khoảng đó.

Một bước nhảy trong CDF loại trừ mật độ Lebesgue, vì một đơn vị có thước Lebesgue bằng không. Một CDF liên tục cũng có thể không có mật độ. Ví dụ, phân phối Cantor, gán xác suất $$1$$ cho tập hợp Cantor của Lebesgue đo bằng không và gán xác suất bằng không cho mỗi đơn vị. Sự liên tục tuyệt đối của phân phối là điều kiện đảm bảo một PDF.

## Kỳ vọng, mômen và phương sai {#expectation-moments-and-variance}

Phân phối mô tả tất cả các xác suất của một biến ngẫu nhiên. Sự mong đợi và mômen của nó tóm tắt phân phối bằng cách trung bình các giá trị của các hàm được chọn, chẳng hạn như $$x$$, $$x^2$$ và các quyền cao hơn là $$x$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng)</p>

**kỳ vọng** của $$X$$ là phần integral Lebesgue của nó về khả năng,

$$
\mathbb E[X]=\int_\Omega X\,d\mathbb P.
$$

Đối với $$X\ge0$$, kỳ vọng được định nghĩa trong $$[0,\infty]$$. Đối với một biến ngẫu nhiên có dấu $$X$$, nó là $$\mathbb E[X^+]-\mathbb E[X^-]$$ khi ít nhất một số hạng là hữu hạn, nơi $$X^+=\max(X,0)$$ và $$X^-=\max(-X,0)$$. Nếu cả hai số hạng là vô hạn, kỳ vọng là không xác định. Sự kỳ vọng là hoàn chỉnh chính xác khi $$\mathbb E[\lvert X\rvert]<\infty$$. Trong trường hợp đó $$X$$ là **hợp nhất**, và $$\mathbb E[X]$$ là **trung bình**.

</div>

Độ tuyến tính của khả tích Lebesgue cho ra $$\mathbb E[aX+bY]=a\mathbb E[X]+b\mathbb E[Y]$$ cho các biến ngẫu nhiên khả tích $$X,Y$$ trên cùng không gian xác suất và các định vị $$a,b\in\mathbb R$$. Monotonicity đưa ra $$\mathbb E[X]\le\mathbb E[Y]$$ nếu $$X\le Y$$ hầu chắc chắn và cả hai đều khả tích. Đặc biệt, $$\mathbb E[c]=c$$ đối với một liên tục $$c$$, và $$\mathbb E[\mathbf 1_A]=\mathbb P(A)$$ đối với một sự kiện $$A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính kỳ vọng từ phân phối)</p>

Đối với một Borel có thể đo $$h:\mathbb R\to\mathbb R$$, nếu $$h(X)\ge0$$ hầu chắc chắn hoặc $$\mathbb E[\lvert h(X)\rvert]<\infty$$, thì

$$
\mathbb E[h(X)]=\int_{\mathbb R} h(t)\,d\mu_X(t).
$$

Đặc biệt, trong trường hợp riêng biệt với $$\mathbb P(X\in D)=1$$ cho một số $$D$$, hoặc trong trường hợp với PDF $$f_X$$, tương ứng,

$$
\mathbb E[h(X)]=\sum_{t\in D}h(t)p_X(t),
\qquad
\mathbb E[h(X)]=\int_{\mathbb R}h(t)f_X(t)\,dt.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo định nghĩa, $$\mathbb E[h(X)]=\int_\Omega h\circ X\,d\mathbb P$$. Phân phối là đẩy về phía trước $$X_*\mathbb P$$, vì vậy [Công thức đẩy về phía trước cho tích hợp Lebesgue]({{ '/vi/writing/probability/lebesgue-integral/#change-of-variables-under-a-pushforward' | relative_url }}) cho tích phân chống lại $$\mu_X$$.

Đối với chỉ số $$h=\mathbf 1_B$$, tổng phân biệt và phần tích PDF giảm xuống thành công thức tương ứng cho $$\mu_X(B)$$. Độ tuyến tính hữu hạn mở rộng mỗi công thức đến các hàm đơn giản không âm. Gần gần một hàm đo không âm từ dưới bằng các hàm đơn giản và áp dụng sự hội tụ đơn điệu đưa ra trường hợp không âm.

Nếu $$h(X)\ge0$$ hầu chắc chắn, phần âm của nó đóng góp bằng không. Đối với $$h(X)$$ khả tích, áp dụng các danh tính không âm cho $$h^+$$ và $$h^-$$ và trừ giá trị hữu hạn của chúng. Lấy $$h(t)=t$$ cho ra công thức cho trung bình khi $$X$$ là hợp nhất.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Những mômen)</p>

Đối với một số nguyên $$k\ge1$$, **Mômen tuyệt đối của lệnh $$k$$** là $$\mathbb E[\lvert X\rvert^k]\in[0,\infty]$$. Khi số lượng này là hữu hạn, **thời gian thô của trật tự $$k$$** là $$m_k=\mathbb E[X^k]$$. **Khoảng thời gian trung tâm của lệnh $$k$$** là $$c_k=\mathbb E[(X-m_1)^k]$$. Nó đo một sức mạnh của sự lệch từ trung bình.

</div>

Ví dụ:

$$
m_1=\mathbb E[X],\qquad m_2=\mathbb E[X^2],\qquad
c_1=0,\qquad c_2=\mathbb E[(X-m_1)^2].
$$

Nếu $$\mathbb E[\lvert X\rvert^k]<\infty$$ và $$1\le j\le k$$, thì $$\mathbb E[\lvert X\rvert^j]<\infty$$. Thật vậy, cho $$\lvert x\rvert\le1$$ ta có $$\lvert x\rvert^j\le1$$, và cho $$\lvert x\rvert>1$$ ta có $$\lvert x\rvert^j\le\lvert x\rvert^k$$. Việc đưa ra kỳ vọng trong $$\lvert X\rvert^j\le1+\lvert X\rvert^k$$ chứng minh tuyên bố. Đặc biệt là $$m_1$$ tồn tại, và đường dẫn $$\lvert X-m_1\rvert^k\le 2^{k-1}(\lvert X\rvert^k+\lvert m_1\rvert^k)$$ cũng cho phép tính kết thúc của mômen trung tâm. Những mômen nguyên chất cung cấp sức mạnh được đo từ 0 trong khi những mômen trung tâm cung cấp sức mạnh được đo từ trung bình.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Sự biến động và lệch chuẩn)</p>

Đối với một $$X$$ khả tích với trung bình $$m_1$$, **sự khác biệt** là sự lệch bình quân bình phương từ trung bình,

$$
\operatorname{Var}(X)=\mathbb E[(X-m_1)^2].
$$

Nó là mômen trung tâm thứ hai, với giá trị $$+\infty$$ được phép nếu sự lệch vuông có phần tích cực vô hạn. **Phản độ chuẩn** là $$\sigma_X=\sqrt{\operatorname{Var}(X)}$$. Lấy gốc vuông đặt nó vào các đơn vị giống như $$X$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất cơ bản của phương sai)</p>

Nếu $$\mathbb E[X^2]<\infty$$, thì

$$
\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2,\qquad
\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)
$$

cho bất kỳ $$a,b\in\mathbb R$$ nào. Hơn nữa, $$\operatorname{Var}(X)=0$$ nếu và chỉ khi $$X=\mathbb E[X]$$ hầu chắc chắn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Một mômen bậc hai hữu hạn đảm bảo rằng $$X$$ và $$(X-m_1)^2$$ khả tích bởi giới hạn giây ở trên. Nổi rộng vuông và sử dụng tính tuyến tính cho

$$
\begin{aligned}
\mathbb E[(X-m_1)^2]
&=\mathbb E[X^2]-2m_1\mathbb E[X]+m_1^2\\
&=\mathbb E[X^2]-m_1^2.
\end{aligned}
$$

Đối với $$Y=aX+b$$, tính tuyến tính là $$\mathbb E[Y]=am_1+b$$. Do đó là $$Y-\mathbb E[Y]=a(X-m_1)$$. Phép hai bên và lấy kỳ vọng để có được công thức quy mô.

Sự lệch vuông không âm. Sự mong đợi của nó là không chính xác khi nó biến mất hầu chắc chắn bởi tiêu chí không tích hợp. Điều này tương đương với $$X=m_1$$ hầu chắc chắn.

</details>

Nếu $$0<\sigma_X<\infty$$, biến tiêu chuẩn hóa $$Z=(X-m_1)/\sigma_X$$ có trung bình bằng không và sự biến đổi là một. Mômen của nó $$\mathbb E[Z^k]=c_k/\sigma_X^k$$, khi hữu hạn, là **mômen chuẩn hóa** của $$X$$. Đặc biệt, $$c_3/\sigma_X^3$$ là **Tâm lý**, và $$c_4/\sigma_X^4$$ là **cục**.

<details class="math-proof" markdown="block">
<summary>Ví dụ: Khoảng thời gian của một biến đồng nhất</summary>

Đối với $$U\sim\operatorname{Unif}(0,1)$$, PDF bằng $$1$$ trên $$(0,1)$$. Đối với mỗi số nguyên $$k\ge1$$,

$$
m_k=\mathbb E[U^k]=\int_0^1 u^k\,du=\frac1{k+1}.
$$

Đặc biệt là $$m_1=1/2$$ và $$m_2=1/3$$, do đó là $$\operatorname{Var}(U)=1/3-(1/2)^2=1/12$$. Đối với các mômen trung tâm cao hơn, thay thế $$v=u-1/2$$ để có được $$c_k=\int_{-1/2}^{1/2}v^k\,dv$$. Các tích hợp không giống nhau hủy bỏ ở khoảng cách đối xứng này, do đó $$c_3=0$$. Trong giây thứ tư, integrand là bằng nhau, vì vậy $$c_4=2\int_0^{1/2}v^4\,dv=1/80$$.

</details>

Một trung bình hữu hạn đơn độc cho phép sự khác biệt vô hạn. Ví dụ, mật độ $$f_X(x)=\alpha x^{-\alpha-1}\mathbf 1_{[1,\infty)}(x)$$ với $$\alpha>1$$ tích hợp thành một. Mômen hoàn toàn của nó $$k$$ là $$\alpha\int_1^\infty x^{k-\alpha-1}\,dx$$. Các tích điện là hữu hạn chính xác khi $$k<\alpha$$. Nếu $$1<\alpha\le2$$, trung bình là hữu hạn và mômen thứ hai là vô hạn. Trong trường hợp đó sự khác biệt cũng là vô hạn, vì tính hữu hạn của $$\mathbb E[(X-m_1)^2]$$ sẽ làm cho $$\mathbb E[X^2]$$ hữu hạn bằng $$X^2\le2(X-m_1)^2+2m_1^2$$.

## Biến đổi một biến ngẫu nhiên {#transforming-a-random-variable}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân phối của biến sau phép biến đổi)</p>

Cho $$g:\mathbb R\to\mathbb R$$ là Borel đo được và đặt $$Y=g(X)$$. Vậy $$Y$$ là một biến ngẫu nhiên với phân phối $$\mu_Y=g_*\mu_X$$. Đặc biệt, đối với tất cả bộ Borel $$B$$ và tất cả bộ $$y\in\mathbb R$$,

$$
\mu_Y(B)=\mu_X(g^{-1}(B)),\qquad
F_Y(y)=\mathbb P(g(X)\le y).
$$

Nếu $$X$$ có Lebesgue PDF $$f_X$$, thì

$$
F_Y(y)=\int_{\{x:g(x)\le y\}}f_X(x)\,dx.
$$

Nếu phân phối $$X$$ tập trung vào một tập đếm được $$D$$ với PMF $$p_X$$, thì

$$
p_Y(y)=\sum_{\substack{x\in D\\ g(x)=y}}p_X(x).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Hình ngược $$Y^{-1}(B)=X^{-1}(g^{-1}(B))$$ là ở $$\mathcal F$$ bởi vì cả hai ánh xạ đều đo được. Thi suất của nó là $$\mu_X(g^{-1}(B))$$ theo định nghĩa của $$\mu_X$$, chứng minh công thức đẩy về phía trước.

Để $$B=(-\infty,y]$$ Hình ngược của nó là $$\{x:g(x)\le y\}$$. Nếu $$X$$ có một PDF, sử dụng đại diện mật độ của nó trên bộ đó.

Trong trường hợp đếm được, lấy $$B=\{y\}$$. Sự kiện $$\{Y=y\}$$ bao gồm, cho đến một sự kiện không có giá trị, các biến cố rời nhau $$\{X=x\}$$ trên các chỉ số được hiển thị. Thêm các xác suất của chúng để có được công thức PMF.

</details>

Ví dụ, để $$X$$ đếm đầu trong hai cú ném công bằng và để $$Y=(X-1)^2$$. Một đầu chính xác cho $$Y=0$$ với xác suất $$1/2$$. Cả hai đầu 0 và hai đầu đều là $$Y=1$$, do đó là $$\mathbb P(Y=1)=1/4+1/4=1/2$$.

Các dấu hiệu $$g^{-1}(B)$$ ở đây chỉ định một hình ảnh ngược, do đó phương pháp này áp dụng cho bất kỳ loại đo $$g$$. Nếu $$g$$ là một âm thanh đơn giản trong khoảng chứa $$X$$ hầu chắc chắn, và $$y$$ là trong hình ảnh của nó, đặt $$x_y=g^{-1}(y)$$. Đối với một khoảng tăng $$g$$, sự bất đẳng thức $$g(X)\le y$$ tương đương với $$X\le x_y$$ trong khoảng đó. Đối với $$g$$ giảm, nó tương đương với $$X\ge x_y$$. Do đó các công thức CDF trên hình ảnh là

$$
F_Y(y)=
\begin{cases}
F_X(x_y),&g\text{ increasing},\\
1-F_X(x_y^-),&g\text{ decreasing}.
\end{cases}
$$

Biên bên trái trong trường hợp giảm giữ bất kỳ xác suất nào ở $$X=x_y$$. Nếu $$X$$ có một Lebesgue PDF, thì $$F_X(x_y^-)=F_X(x_y)$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thay đổi biến một chiều cho PDF)</p>

Giả sử $$X$$ có PDF $$f_X$$ và $$\mathbb P(X\in I)=1$$ cho khoảng mở $$I$$. Giả sử $$g:I\to J$$ là một đợt phân biệt liên tục trên khoảng trống mở $$J$$ và $$g'(x)\ne0$$ trên $$I$$. Đặt $$Y=g(X)$$ vào $$\{X\in I\}$$ và $$Y=0$$ ở nơi khác, và viết $$h=g^{-1}$$ vào $$J$$. Một PDF của $$Y$$ là

$$
f_Y(y)=
\begin{cases}
f_X(h(y))\,\lvert h'(y)\rvert
=\dfrac{f_X(h(y))}{\lvert g'(h(y))\rvert},& y\in J,\\[6pt]
0,&y\notin J.
\end{cases}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các định lý hàm ngược cho $$h'(y)=1/g'(h(y))$$. Các dẫn xuất $$g'$$ có dấu hiệu liên tục trên khoảng $$I$$, do đó $$g$$ và $$h$$ là một âm thanh nghiêm ngặt.

Đối với bất kỳ bộ Borel $$B$$, bắt đầu từ $$\mathbb P(Y\in B)=\int_{g^{-1}(B\cap J)} f_X(x)\,dx$$. Thay thế $$x=h(y)$$ trong tích phân này. Để rõ ràng hơn, nhân tố $$\lvert h'(y)\rvert$$ đến từ độ dài khoảng cách. Nếu $$c<d$$ là trong $$J$$, hình ảnh dưới $$h$$ của $$(c,d]$$ có chiều dài $$\lvert h(d)-h(c)\rvert=\int_c^d\lvert h'(y)\rvert\,dy$$. Giá trị tuyệt đối tính toán cho cả hai thứ tự của hai điểm cuối.

Do đó, biện pháp $$A\mapsto\lambda(h(A))$$ đối với $$J$$ và biện pháp $$A\mapsto\int_A\lvert h'(y)\rvert\,dy$$ đồng ý về những khoảng bán mở này. Cả hai đều có kết thúc trên các khoảng nhỏ của $$J$$ và đồng ý về một sự kiệt sức đếm được bằng khoảng mở nửa. Sự độc đáo của các biện pháp trên một hệ thống sản xuất $$\pi$$ cho phép bình đẳng cho mỗi Borel $$A\subseteq J$$.

Sử dụng sự bình đẳng này trước tiên cho các chỉ số của tập hợp Borel và sau đó cho các hàm không âm bằng cách gần gũi đơn giản. Được áp dụng cho $$y\mapsto\mathbf 1_{B\cap J}(y)f_X(h(y))$$, nó cho

$$
\mathbb P(Y\in B)
=\int_{B\cap J} f_X(h(y))\,\lvert h'(y)\rvert\,dy.
$$

Điều này chứng minh công thức mật độ trên mọi tập Borel.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ: Một sự chuyển đổi affine</summary>

Đối với $$Y=a+bX$$ với $$b\ne0$$, ngược lại là $$h(y)=(y-a)/b$$ và $$\lvert h'(y)\rvert=1/\lvert b\rvert$$. Vì vậy

$$
f_Y(y)=\frac1{\lvert b\rvert}\,f_X\!\left(\frac{y-a}{b}\right)
$$

Ví dụ, lấy $$X\sim\operatorname{Unif}(0,1)$$ và $$Y=3-2X$$. Khoảng mới là $$(1,3)$$. Độ dày là bằng với $$1/2$$ ở đó và tích hợp với $$1$$. Ta có thể kiểm tra biển bằng phương pháp CDF. Đối với $$1<y<3$$,

$$
F_Y(y)=\mathbb P\!\left(X\ge\frac{3-y}{2}\right)
=1-\frac{3-y}{2}=\frac{y-1}{2}.
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mật độ từ nhiều nhánh nghịch đảo)</p>

Giả sử $$X$$ có một PDF và hầu chắc chắn thuộc về sự hợp của các khoảng trống không nối đôi $$I_j$$, với số chỉ số hữu hạn hoặc đếm được nhiều $$j$$. Cho $$g$$ là Borel đo lường. Trên mỗi $$I_j$$ giả định rằng hạn chế của nó $$g_j$$ liên tục phân biệt và lập ánh xạ bijectively trên một khoảng trống mở $$J_j$$, với phái sinh không bao giờ biến mất ở đó. Hãy viết $$h_j=g_j^{-1}$$. Đối với $$Y=g(X)$$, một PDF là

$$
f_Y(y)=\sum_{j:\,y\in J_j} f_X(h_j(y))\,\lvert h_j'(y)\rvert,
$$

với tổng trống bằng không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Phân hủy $$\{Y\in B\}$$ bằng các biến cố rời nhau $$\{X\in I_j\}$$. Vì sự hợp nhất của họ có xác suất một, xác suất $$\{Y\in B\}$$ là tổng của $$\int_{g_j^{-1}(B\cap J_j)} f_X(x)\,dx$$ trên các chi nhánh.

Nguyên lý thay thế cho một giao dịch trơn tru đơn lẻ áp dụng riêng cho mỗi nhánh, đưa ra $$\int_{B\cap J_j} f_X(h_j(y))\lvert h_j'(y)\rvert\,dy$$. Mỗi chi nhánh đóng góp phần xác suất của mình trên $$B$$.

Những đóng góp này không âm tính và có thể được tổng hợp dưới tích phân bằng sự hội tụ đơn điệu. Điều này mang lại mật độ được nêu, ngay cả khi một số hình ảnh nhánh chồng chéo.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ: Phân tính một biến đồng nhất trên khoảng không đối xứng</summary>

Để $$X\sim\operatorname{Unif}(-1,2)$$ và $$Y=X^2$$. Độ dày của $$X$$ là $$1/3$$ trên $$(-1,2)$$. Sự kiện $$X=0$$ là không hiệu quả, vì vậy ta có thể sử dụng các chi nhánh trên $$(-1,0)$$ và $$(0,2)$$. Các ngược của chúng là $$-\sqrt y$$ cho $$0<y<1$$ và $$\sqrt y$$ cho $$0<y<4$$, tương ứng. Trên cả hai nhánh, độ lớn dẫn xuất là $$1/(2\sqrt y)$$. Vì vậy, một phiên bản của PDF là

$$
f_Y(y)=
\begin{cases}
1/(3\sqrt y),&0<y<1,\\
1/(6\sqrt y),&1<y<4,\\
0,&\text{otherwise}.
\end{cases}
$$

Đối với $$0<y<1$$ cả hai hình ảnh trước đều đóng góp, trong khi đối với $$1<y<4$$ chỉ có hình ảnh trước tích cực nằm trong khoảng ban đầu. Để kiểm tra, đối với $$y\ge0$$, phương pháp CDF giao nhau $$[-\sqrt y,\sqrt y]$$ và $$(-1,2)$$ và chia chiều dài kết quả bằng $$3$$. Điều này cho $$2\sqrt y/3$$ cho $$0<y<1$$ và $$(1+\sqrt y)/3$$ cho $$1\le y<4$$, với $$F_Y(y)=0$$ cho $$y\le0$$ và $$F_Y(y)=1$$ cho $$y\ge4$$. Các công thức gặp nhau liên tục tại các điểm cuối. Các dẫn xuất của chúng phục hồi PDF trên cả hai khoảng mở.

</details>

Để $$X\sim\operatorname{Unif}(-1,1)$$ và $$Y=\max\{0,X\}$$. Toàn bộ khoảng $$(-1,0]$$ được gửi đến không, do đó $$\mathbb P(Y=0)=1/2$$. Trên $$(0,1)$$ ánh xạ là danh tính và phân phối có mật độ $$1/2$$. Đối với bất kỳ bộ Borel $$B$$ nào,

$$
\mu_Y(B)=\tfrac12\mathbf 1_B(0)+\tfrac12\lambda(B\cap(0,1)).
$$

CDF là $$0$$ cho $$y<0$$, $$(1+y)/2$$ cho $$0\le y<1$$, và $$1$$ cho $$y\ge1$$. Các dẫn xuất trên $$(0,1)$$ phục hồi phần liên tục, trong khi nhảy ở không chiếm khối lượng còn lại. Công thức đẩy mạnh chung nắm bắt cả hai đóng góp. Phân phối đầy đủ không có PDF về biện pháp Lebesgue vì nó gán khối lượng tích cực cho một đơn vị.

## Đọc thêm {#further-reading}

[Kỳ vọng]({{ '/vi/writing/probability/expectation/' | relative_url }}) phát triển các tính chất tích hợp của hàm trung bình, tính tương quan, tương quan và tạo ra. Phần [Các bất đẳng thức xác suất]({{ '/vi/writing/probability/expectation/#probability-inequalities' | relative_url }}) của nó chứng minh ranh giới Markov, Chebyshev và Hoeffding và kết nối chúng với sự hội tụ của các biến ngẫu nhiên.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
