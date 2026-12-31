---
title: "Phân phối"
slug: distribution
topics: [probability]
order: 87
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Cùng một cặp phân phối biên có thể cho nhiều phân phối đồng thời khác nhau. Để thấy điều đó, ta ôn lại cách đọc xác suất từ hàm phân phối tích lũy, rồi xét các phân phối rời rạc, liên tục tuyệt đối và hỗn hợp trước khi chuyển sang phân phối đồng thời. Khái niệm phân phối của một biến ngẫu nhiên (random variable) được giới thiệu trong bài [Biến ngẫu nhiên]({{ '/vi/writing/probability/random-variable/' | relative_url }}).

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất (probability space). Ta dùng $$\lambda$$ cho độ đo Lebesgue (Lebesgue measure) trên $$\mathbb R$$ và $$\lambda_d$$ cho độ đo Lebesgue trên $$\mathbb R^d$$.

## Phân phối và hàm phân phối tích lũy {#distribution-and-cumulative-distribution-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối và hàm phân phối tích lũy)</p>

Nếu $$X:(\Omega,\mathcal F)\to(S,\mathcal S)$$ là ánh xạ đo được (measurable map) thì **phân phối** (distribution) của $$X$$ là độ đo ảnh (pushforward measure) $$\mu_X=X_*\mathbb P$$ của $$\mathbb P$$ qua $$X$$. Với mỗi $$A\in\mathcal S$$,

$$
\mu_X(A)=\mathbb P(X\in A)=\mathbb P(X^{-1}(A)).
$$

Với biến ngẫu nhiên $$X$$ nhận giá trị thực, **hàm phân phối tích lũy** (cumulative distribution function, CDF) tại ngưỡng $$x$$ là

$$
F_X(x)=\mu_X((-\infty,x])=\mathbb P(X\le x).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính xác suất từ hàm phân phối tích lũy)</p>

CDF không giảm và liên tục phải, có giới hạn $$0$$ tại $$-\infty$$ và $$1$$ tại $$+\infty$$. Với $$a<b$$ và $$x\in\mathbb R$$, hai công thức sau lần lượt cho xác suất trên khoảng $$(a,b]$$ và xác suất tại điểm $$x$$.

$$
\mathbb P(a<X\le b)=F_X(b)-F_X(a),\qquad
\mathbb P(X=x)=F_X(x)-F_X(x^-).
$$

Ở đây, $$F_X(x^-)=\lim_{t\uparrow x}F_X(t)$$ là giới hạn trái của CDF tại $$x$$. Biết CDF là đủ để xác định xác suất của mọi tập Borel (Borel set).

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khi $$x$$ tăng, các biến cố (event) $$\{X\le x\}$$ tăng theo, nên CDF không giảm. Nếu $$x_n\downarrow x$$, các biến cố tương ứng giảm dần về $$\{X\le x\}$$. Tính liên tục từ trên (continuity from above) của xác suất cho thấy CDF liên tục phải. Nếu $$t_n\uparrow x$$ với $$t_n<x$$, các biến cố tương ứng tăng dần đến $$\{X<x\}$$. Do đó, xác suất tại $$x$$ bằng hiệu giữa CDF và giới hạn trái của nó tại $$x$$. Tương tự, biến cố $$\{a<X\le b\}$$ là hiệu của $$\{X\le b\}$$ và $$\{X\le a\}$$, nên xác suất của nó bằng hiệu hai giá trị CDF.

Các giới hạn tại vô hạn cũng suy ra từ tính liên tục của xác suất. Cuối cùng, họ các nửa đường thẳng $$(-\infty,x]$$ là một $$\pi$$-system sinh ra $$\mathcal B(\mathbb R)$$. Hai độ đo xác suất (probability measure) có cùng CDF trùng nhau trên họ này, nên trùng nhau trên mọi tập Borel.

</details>

Ngược lại, mọi hàm không giảm, liên tục phải và có các giới hạn tại vô hạn như trên đều là CDF của một độ đo xác suất Borel duy nhất. Để xây dựng độ đo đó từ $$F$$, trước hết gán $$\mu((a,b])=F(b)-F(a)$$ trên các khoảng nửa mở, rồi áp dụng định lý mở rộng độ đo.

## Phân phối rời rạc (discrete distribution) {#discrete-distributions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối rời rạc và hàm khối xác suất)</p>

Phân phối của $$X$$ trên $$\mathbb R$$ là **rời rạc** nếu $$\mathbb P(X\in D)=1$$ với một tập $$D$$ hữu hạn hoặc đếm được vô hạn. **Hàm khối xác suất** (probability mass function, PMF) của $$X$$ là $$p_X(x)=\mathbb P(X=x)$$. Ngoài $$D$$, ta có $$p_X(x)=0$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xác định phân phối rời rạc từ hàm khối xác suất)</p>

Hàm $$p:D\to[0,\infty)$$ là một PMF trên tập đếm được $$D$$ khi và chỉ khi $$\sum_{x\in D}p(x)=1$$. Phân phối và CDF tương ứng được tính bởi

$$
\mu(A)=\sum_{x\in A\cap D}p(x),
\qquad
F(t)=\sum_{\substack{x\in D\\x\le t}}p(x).
$$

Có thể viết tương đương $$\mu=\sum_{x\in D}p(x)\delta_x$$, trong đó $$\delta_x(A)=\mathbf 1_A(x)$$ xác định độ đo Dirac (Dirac measure) tại $$x$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$\mu$$ tập trung trên $$D$$, viết $$A\cap D$$ thành hợp đếm được của các tập một phần tử (singleton) đôi một rời nhau rồi áp dụng tính cộng đếm được (countable additivity). Chọn $$A=D$$ cho thấy tổng xác suất tại các điểm bằng một. Ngược lại, tổng có trọng số không âm của các độ đo Dirac là một độ đo. Điều kiện chuẩn hóa bảo đảm khối lượng toàn phần bằng một. Chọn $$A=(-\infty,t]$$ thì được công thức CDF.

</details>

Nếu $$X$$ nhận giá trị nguyên thì $$p_X(k)=F_X(k)-F_X(k-1)$$. Với tập đếm được $$D$$ bất kỳ, ta tính xác suất tại $$x$$ bằng bước nhảy $$F_X(x)-F_X(x^-)$$. Các điểm có xác suất dương có thể có điểm tụ (accumulation point) hoặc tạo thành một tập trù mật. Công thức dùng giới hạn trái vì có thể không tồn tại giá trị nào đứng ngay trước $$x$$ trong tập đang xét.

Nếu $$g(X)$$ không âm hoặc khả tích thì lấy kỳ vọng (expectation) bằng cách tính tổng theo PMF.

$$
\mathbb E[g(X)]=\sum_{x\in D}g(x)p_X(x).
$$

**Mốt** (mode) là một điểm tại đó PMF đạt giá trị lớn nhất. Có thể có nhiều điểm cùng đạt giá trị này. Nếu bắt đầu từ các trọng số không âm $$w(x)$$ thỏa $$0<\sum_{x\in D}w(x)<\infty$$, chia từng trọng số cho tổng các trọng số để thu được một PMF.

**Ví dụ.** Cho $$X$$ là số mặt ngửa trong hai lần tung đồng xu cân đối độc lập. Ta có $$p_X(0)=1/4$$, $$p_X(1)=1/2$$ và $$p_X(2)=1/4$$. Do đó, $$F_X(1)=3/4$$ và $$\mathbb P(0<X\le2)=p_X(1)+p_X(2)=3/4$$. Bước nhảy của CDF tại $$1$$ là $$F_X(1)-F_X(1^-)=1/2$$.

## Phân phối liên tục tuyệt đối (absolutely continuous distribution) {#absolutely-continuous-distributions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục tuyệt đối và hàm mật độ xác suất)</p>

Phân phối của $$X$$ **liên tục tuyệt đối** (absolutely continuous) đối với độ đo Lebesgue, ký hiệu $$\mu_X\ll\lambda$$, nếu $$\lambda(A)=0$$ kéo theo $$\mu_X(A)=0$$ với mọi tập Borel $$A$$. Khi đó, **hàm mật độ xác suất** (probability density function, PDF) là đạo hàm Radon–Nikodym (Radon–Nikodym derivative) $$f_X=d\mu_X/d\lambda$$, thỏa mãn

$$
\mathbb P(X\in A)=\int_A f_X(x)\,dx.
$$

Các công thức trong mục này áp dụng cho những phân phối có mật độ theo độ đo Lebesgue.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Xác định phân phối từ mật độ)</p>

Hàm đo được không âm (nonnegative measurable function) $$f$$ là một PDF trên $$\mathbb R$$ khi và chỉ khi $$\int_{\mathbb R}f(x)\,dx=1$$. Phân phối tương ứng có

$$
F_X(x)=\int_{-\infty}^x f(t)\,dt,\qquad
\mathbb P(a<X\le b)=\int_a^b f(t)\,dt.
$$

CDF liên tục tuyệt đối và $$F_X'(x)=f(x)$$ tại mọi $$x$$ ngoài một tập có độ đo Lebesgue bằng không. Hai PDF biểu diễn cùng một phân phối khi và chỉ khi chúng bằng nhau ngoài một tập có độ đo Lebesgue bằng không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tích phân của $$f$$ trên mỗi tập đo được (measurable set) xác định một độ đo không âm nhờ tính cộng đếm được của tích phân Lebesgue (Lebesgue integral). Độ đo này có khối lượng toàn phần bằng một đúng khi mật độ đã được chuẩn hóa. Tích phân trên các nửa đường thẳng và các khoảng tương ứng cho CDF và xác suất trên khoảng. Định lý cơ bản của tích phân Lebesgue cho thấy CDF liên tục tuyệt đối và đạo hàm của nó bằng mật độ ngoài một tập có độ đo Lebesgue bằng không. Tính duy nhất của mật độ theo nghĩa này suy ra từ tính duy nhất của đạo hàm Radon–Nikodym.

</details>

Với phân phối liên tục tuyệt đối, $$\mathbb P(X=x)=0$$ tại mọi $$x$$ vì tập một phần tử có độ đo Lebesgue bằng không. Giá trị $$f_X(x)$$ biểu thị mật độ xác suất trên mỗi đơn vị độ dài. Tại điểm $$x$$ mà mật độ $$f_X$$ liên tục, ta có

$$
\lim_{h\downarrow0}\frac{\mathbb P(x<X\le x+h)}{h}=f_X(x).
$$

Vế trái là giới hạn của giá trị trung bình của mật độ trên $$(x,x+h]$$. Mật độ có thể lớn hơn một, chẳng hạn với phân phối đều trên một khoảng có độ dài nhỏ hơn một. Xác suất của một khoảng được tính bằng tích phân mật độ trên khoảng đó. Tổng quát hơn, nếu $$g(X)$$ không âm hoặc khả tích thì

$$
\mathbb E[g(X)]=\int_{\mathbb R}g(x)f_X(x)\,dx.
$$

**Ví dụ.** Để chuẩn hóa hàm $$x\mathbf 1_{(0,1)}(x)$$ thành mật độ, ta chia cho tích phân $$\int_0^1 x\,dx=1/2$$. Kết quả là $$f_X(x)=2x\mathbf 1_{(0,1)}(x)$$. CDF bằng $$0$$ khi $$x\le0$$, bằng $$x^2$$ khi $$0<x<1$$ và bằng $$1$$ khi $$x\ge1$$. Do đó,

$$
\mathbb P(1/2<X\le3/4)=(3/4)^2-(1/2)^2=5/16.
$$

### Hàm phân phối liên tục (continuous cumulative distribution function) và phân phối kỳ dị (singular distribution) {#continuous-cdfs-and-singular-laws}

Theo công thức bước nhảy, CDF liên tục khi và chỉ khi từng điểm riêng lẻ có xác suất bằng không. Một CDF liên tục có thể đến từ một **phân phối kỳ dị liên tục** (singular continuous distribution). Chẳng hạn, phân phối Cantor gán xác suất một cho tập Cantor, vốn có độ đo Lebesgue bằng không, nhưng gán xác suất bằng không cho từng điểm. Vì vậy, CDF của nó liên tục, trong khi độ đo xác suất kỳ dị đối với độ đo Lebesgue.

## Phân phối hỗn hợp {#mixed-distributions}

Mọi phân phối trên đường thẳng thực đều tách được thành phần khối lượng tại các điểm và phần còn lại không có khối lượng tại từng điểm. Thật vậy, với mỗi số nguyên $$m\ge1$$, có nhiều nhất $$m$$ điểm mang xác suất ít nhất $$1/m$$. Lấy hợp theo $$m$$, ta thấy tập các điểm có xác suất dương là đếm được. Hạn chế độ đo vào tập này cho phần rời rạc. Theo định lý phân rã Lebesgue, phần còn lại có thể tách tiếp thành phần liên tục tuyệt đối và phần kỳ dị liên tục. Dưới đây, ta xét các công thức mật độ khi phần còn lại liên tục tuyệt đối.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối hỗn hợp có phần rời rạc và phần liên tục tuyệt đối)</p>

Cho $$D\subseteq\mathbb R$$ đếm được, $$p_d\ge0$$ với mỗi $$d\in D$$ và hàm đo được (measurable function) $$f\ge0$$. Một **phân phối hỗn hợp** (mixed distribution) gồm phần rời rạc và phần liên tục tuyệt đối có dạng

$$
\mu_X(A)=\sum_{d\in A\cap D}p_d+\int_A f(x)\,dx,
\qquad
\sum_{d\in D}p_d+\int_{\mathbb R} f(x)\,dx=1.
$$

Trong trường hợp hỗn hợp rời rạc và liên tục tuyệt đối, cả hai thành phần đều có khối lượng dương. Hàm $$f$$ là mật độ của phần liên tục tuyệt đối và có tích phân bằng khối lượng của riêng phần đó.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bước nhảy của CDF và mật độ của phần liên tục)</p>

Với phân phối hỗn hợp trên, ta có

$$
F_X(x)=\sum_{\substack{d\in D\\d\le x}}p_d+\int_{-\infty}^x f(t)\,dt,
\qquad
p_d=F_X(d)-F_X(d^-).
$$

Các xác suất tại từng điểm được xác định duy nhất. Mật độ của phần liên tục tuyệt đối cũng duy nhất ngoài một tập có độ đo Lebesgue bằng không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Chọn $$A=(-\infty,x]$$ trong biểu diễn của phân phối hỗn hợp, ta có công thức CDF. Chọn $$A=\{d\}$$, tích phân mật độ trên tập này bằng không, nên bước nhảy tại $$d$$ bằng $$p_d$$. Tách các khối lượng điểm ra khỏi phân phối, phần còn lại là độ đo có mật độ $$f$$. Tính duy nhất của đạo hàm Radon–Nikodym cho thấy $$f$$ được xác định duy nhất ngoài một tập có độ đo Lebesgue bằng không.

</details>

Đặt $$w=\sum_{d\in D}p_d$$. Khi $$0<w<1$$, ta chuẩn hóa hai thành phần để viết $$\mu_X=w\mu_{\mathrm d}+(1-w)\mu_{\mathrm c}$$. Khi đó, $$\mu_{\mathrm d}$$ có xác suất $$p_d/w$$ tại điểm $$d$$, còn $$\mu_{\mathrm c}$$ có PDF $$f/(1-w)$$. Trong cách biểu diễn này, $$w$$ là xác suất chọn thành phần rời rạc. Cũng có thể trộn các phân phối cùng loại. Chẳng hạn, khi trộn hai phân phối có mật độ, mật độ của hỗn hợp là tổng có trọng số của hai mật độ thành phần.

Ta cũng có thể biểu diễn phân phối hỗn hợp bằng một mật độ duy nhất nếu độ đo tham chiếu (reference measure) tính cả độ dài lẫn khối lượng điểm. Cụ thể, đặt $$\nu=\lambda+\sum_{d\in D}\delta_d$$. Mật độ đối với $$\nu$$ bằng $$p_d$$ tại mỗi $$d\in D$$ và bằng $$f(x)$$ ngoài $$D$$. Tích phân theo hai thành phần của $$\nu$$ cho lại hai số hạng trong công thức phân phối hỗn hợp. Với $$g(X)$$ không âm hoặc khả tích, ta được

$$
\mathbb E[g(X)]=\sum_{d\in D}g(d)p_d+\int_{\mathbb R}g(x)f(x)\,dx.
$$

**Ví dụ.** Giả sử $$X=0$$ với xác suất $$1/4$$. Với xác suất còn lại, ta lấy giá trị của $$X$$ theo phân phối mũ (exponential distribution) có tham số tốc độ $$2$$. Điểm không có khối lượng $$1/4$$, còn phần liên tục tuyệt đối có mật độ $$f(x)=\tfrac32 e^{-2x}\mathbf 1_{\{x>0\}}$$ và tích phân bằng $$3/4$$. Do đó,

$$
F_X(x)=
\begin{cases}
0,& x<0,\\
1-\tfrac34 e^{-2x},& x\ge0.
\end{cases}
$$

Xác suất $$\mathbb P(X\le1)=1-\tfrac34e^{-2}$$ tính cả khối lượng tập trung tại điểm không. Trong khi đó, $$\mathbb P(0<X\le1)=\tfrac34(1-e^{-2})$$ chỉ tính phần liên tục tuyệt đối.

## Phân phối đồng thời {#joint-distributions}

Phân phối đồng thời mô tả cách các tọa độ của một vectơ ngẫu nhiên (random vector) nhận giá trị cùng nhau. Phân phối này có thể rời rạc, liên tục tuyệt đối hoặc có dạng tổng quát hơn. Chỉ biết dạng của từng phân phối biên chưa đủ để kết luận về dạng của phân phối đồng thời.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đồng thời và phân phối biên)</p>

Cho $$X,Y$$ là hai biến ngẫu nhiên nhận giá trị thực (real-valued random variable) trên cùng một không gian xác suất. **Phân phối đồng thời** (joint distribution) của chúng là $$\mu_{X,Y}(A)=\mathbb P((X,Y)\in A)$$, với tập Borel $$A\subseteq\mathbb R^2$$. **Hàm phân phối tích lũy đồng thời** (joint cumulative distribution function) được định nghĩa bởi

$$
F_{X,Y}(x,y)=\mathbb P(X\le x,\ Y\le y).
$$

**Các phân phối biên** là phân phối của từng tọa độ. Ta thu được chúng bằng cách chiếu phân phối đồng thời lên từng trục. Cụ thể,

$$
\mu_X(B)=\mu_{X,Y}(B\times\mathbb R),\qquad
\mu_Y(C)=\mu_{X,Y}(\mathbb R\times C).
$$

</div>

### Hàm phân phối đồng thời và xác suất trên hình chữ nhật {#joint-cdf-and-rectangle-probabilities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính xác suất trên hình chữ nhật và tính CDF biên)</p>

Với $$a<b$$ và $$c<d$$, xác suất trên hình chữ nhật được tính bởi

$$
\begin{aligned}
\mathbb P(a<X\le b,\ c<Y\le d)
&=F_{X,Y}(b,d)-F_{X,Y}(a,d)\\
&\quad-F_{X,Y}(b,c)+F_{X,Y}(a,c).
\end{aligned}
$$

Các CDF biên được tính bằng cách cho ngưỡng của tọa độ còn lại tiến tới dương vô hạn.

$$
F_X(x)=\lim_{y\to\infty}F_{X,Y}(x,y),
\qquad
F_Y(y)=\lim_{x\to\infty}F_{X,Y}(x,y).
$$

CDF đồng thời xác định duy nhất phân phối đồng thời.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nhân hai hiệu hàm chỉ thị (indicator function) $$\mathbf 1_{\{X\le b\}}-\mathbf 1_{\{X\le a\}}$$ và $$\mathbf 1_{\{Y\le d\}}-\mathbf 1_{\{Y\le c\}}$$ rồi khai triển và lấy kỳ vọng. Bốn số hạng thu được cho xác suất trên hình chữ nhật. Để tính CDF biên, giữ nguyên ngưỡng của một tọa độ và cho ngưỡng còn lại tiến tới dương vô hạn. Khi đó, các biến cố dùng trong CDF đồng thời tăng dần tới biến cố tương ứng của tọa độ đang xét. Họ các hình chữ nhật $$(-\infty,x]\times(-\infty,y]$$ là một $$\pi$$-system sinh ra $$\mathcal B(\mathbb R^2)$$. Do đó, xác suất của các hình chữ nhật này xác định duy nhất độ đo.

</details>

Hiệu bốn giá trị CDF ở các góc của hình chữ nhật luôn không âm. Đây là tính **2-increasing**, một điều kiện mạnh hơn tính không giảm theo từng tọa độ. CDF đồng thời liên tục phải theo nghĩa $$F_{X,Y}(x_n,y_n)\to F_{X,Y}(x,y)$$ mỗi khi $$x_n\downarrow x$$ và $$y_n\downarrow y$$. Nếu giữ một tọa độ cố định và cho tọa độ kia tiến tới $$-\infty$$, CDF tiến về không. Khi cả hai tọa độ tiến tới $$+\infty$$, CDF tiến về một. Các tính chất này đều suy ra bằng cách lấy giới hạn của những biến cố trong định nghĩa.

### Hàm khối xác suất đồng thời và các phân phối biên rời rạc (discrete marginal distributions) {#joint-pmf-and-discrete-marginals}

Giả sử hai tọa độ lần lượt nhận giá trị trong các tập đếm được $$D_X,D_Y$$ với xác suất một. **Hàm khối xác suất đồng thời** (joint probability mass function) là $$p_{X,Y}(x,y)=\mathbb P(X=x,Y=y)$$. Các giá trị của hàm này không âm và có tổng bằng một. Với tập Borel $$A\subseteq\mathbb R^2$$, ta có

$$
\begin{aligned}
\mathbb P((X,Y)\in A)
&=\sum_{(x,y)\in A\cap(D_X\times D_Y)}p_{X,Y}(x,y),\\
p_X(x)&=\sum_{y\in D_Y}p_{X,Y}(x,y),\\
p_Y(y)&=\sum_{x\in D_X}p_{X,Y}(x,y).
\end{aligned}
$$

Để tính xác suất biên tại một giá trị của một tọa độ, ta cộng xác suất đồng thời theo mọi giá trị của tọa độ còn lại. Khi $$p_X(x)>0$$, điều kiện hóa theo biến cố $$X=x$$ cho $$p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$$. Tổng các xác suất có điều kiện (conditional probability) theo $$y$$ bằng một.

**Ví dụ.** Bảng sau cho xác suất của từng cặp giá trị. Cột cuối và hàng cuối lần lượt cho xác suất biên của $$X$$ và $$Y$$.

| Giá trị của $$X$$ | $$Y=0$$ | $$Y=1$$ | $$p_X(x)$$ |
|---|---:|---:|---:|
| $$0$$ | $$0.3$$ | $$0.2$$ | $$0.5$$ |
| $$1$$ | $$0.1$$ | $$0.4$$ | $$0.5$$ |
| $$p_Y(y)$$ | $$0.4$$ | $$0.6$$ | $$1$$ |

Trong bảng, $$\mathbb P(Y=1\mid X=1)=0.4/0.5=0.8$$ còn $$\mathbb P(Y=1)=0.6$$. Việc xác suất thay đổi sau khi biết giá trị của $$X$$ cho thấy hai biến phụ thuộc.

### Mật độ đồng thời và các phân phối biên liên tục {#joint-pdf-and-continuous-marginals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mật độ biên từ mật độ đồng thời)</p>

Giả sử $$\mu_{X,Y}\ll\lambda_2$$ và gọi $$f_{X,Y}$$ là PDF đồng thời. Ta có $$f_{X,Y}\ge0$$ ngoài một tập có độ đo Lebesgue bằng không, tích phân của mật độ trên $$\mathbb R^2$$ bằng một, và

$$
\begin{aligned}
\mathbb P((X,Y)\in A)&=\iint_A f_{X,Y}(x,y)\,dx\,dy,\\
f_X(x)&=\int_{\mathbb R}f_{X,Y}(x,y)\,dy,\\
f_Y(y)&=\int_{\mathbb R}f_{X,Y}(x,y)\,dx.
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đẳng thức thứ nhất là định nghĩa mật độ đồng thời. Tích phân trên $$\mathbb R^2$$ bằng một vì phân phối đồng thời là một độ đo xác suất. Với tập Borel $$B$$, áp dụng đẳng thức thứ nhất cho $$B\times\mathbb R$$. Theo định lý Tonelli (Tonelli's theorem),

$$
\mu_X(B)=\int_B\left[\int_{\mathbb R} f_{X,Y}(x,y)\,dy\right]\,dx.
$$

Đẳng thức đúng với mọi tập Borel $$B$$, nên biểu thức trong ngoặc là mật độ biên $$f_X$$. Công thức còn lại thu được bằng cách lấy tích phân theo tọa độ thứ nhất.

</details>

Để tính kỳ vọng của biến ngẫu nhiên đo được $$g(X,Y)$$, ta tích phân $$g(x,y)$$ theo phân phối đồng thời. Khi có mật độ, biểu thức là $$\iint g(x,y)f_{X,Y}(x,y)\,dx\,dy$$, với điều kiện $$g$$ không âm hoặc khả tích theo phân phối đồng thời. Để tính CDF đồng thời tại $$(x,y)$$, ta tích phân mật độ trên $$(-\infty,x]\times(-\infty,y]$$.

Tại các $$x$$ thỏa $$0<f_X(x)<\infty$$, ta có thể chọn mật độ có điều kiện theo công thức

$$
f_{Y\mid X}(y\mid x)=\frac{f_{X,Y}(x,y)}{f_X(x)}.
$$

Theo công thức mật độ biên, tích phân mật độ có điều kiện theo $$y$$ bằng một. Với các tập Borel $$B,C$$, lấy $$\int_C f_{Y\mid X}(y\mid x)\,dy$$ rồi tích phân theo $$f_X(x)\,dx$$ trên $$B$$, ta thu được $$\mathbb P(X\in B,Y\in C)$$. Đẳng thức tích phân này đặc trưng cho phân phối có điều kiện (conditional distribution) ngay cả khi $$\mathbb P(X=x)=0$$. Tại các điểm thuộc một tập ngoại lệ có độ đo $$\mu_X$$ bằng không, ta có thể chọn một mật độ xác suất bất kỳ.

**Ví dụ.** Cho $$f_{X,Y}(x,y)=2\mathbf 1_{\{0<y<x<1\}}$$. Với $$0<x<1$$, tích phân $$2$$ theo $$y$$ trên $$0<y<x$$ cho $$f_X(x)=2x$$. Với $$0<y<1$$, tích phân theo $$x$$ trên $$y<x<1$$ cho $$f_Y(y)=2(1-y)$$. Cả hai mật độ đều bằng không ngoài $$(0,1)$$. Cố định $$x\in(0,1)$$. Mật độ có điều kiện bằng $$1/x$$ trên $$(0,x)$$, nên $$Y\mid X=x$$ có phân phối đều trên khoảng này.

### Một tọa độ rời rạc và một tọa độ liên tục {#a-discrete-coordinate-and-a-continuous-coordinate}

Khi hai tọa độ có dạng phân phối khác nhau, ta có thể chọn độ đo tham chiếu riêng cho từng tọa độ. Giả sử $$X$$ nhận giá trị trong tập đếm được $$D$$ với xác suất một. Với mỗi $$x$$ thỏa $$p_X(x)>0$$, giả sử phân phối của $$Y$$ khi biết $$X=x$$ có mật độ $$f_{Y\mid X}(\cdot\mid x)$$. Đặt $$q(x,y)=p_X(x)f_{Y\mid X}(y\mid x)$$ tại các $$x$$ như vậy và đặt bằng không tại các $$x$$ còn lại. Khi đó, $$q$$ là mật độ đồng thời đối với tích của độ đo đếm (counting measure) trên $$D$$ và độ đo Lebesgue. Với các tập Borel $$B,C$$, lấy điều kiện theo từng giá trị của $$X$$, ta được

$$
\begin{aligned}
\mathbb P(X\in B,\ Y\in C)&=\sum_{x\in B\cap D}\int_C q(x,y)\,dy,\\
p_X(x)&=\int_{\mathbb R}q(x,y)\,dy,\\
f_Y(y)&=\sum_{x\in D}q(x,y).
\end{aligned}
$$

Chẳng hạn, cho $$\mathbb P(X=0)=1/3$$ và $$\mathbb P(X=1)=2/3$$. Giả sử $$Y\mid X=0$$ có phân phối đều trên $$(0,1)$$, còn $$Y\mid X=1$$ có phân phối đều trên $$(1,2)$$. Khi đó,

$$
f_Y(y)=\tfrac13\mathbf 1_{(0,1)}(y)+\tfrac23\mathbf 1_{(1,2)}(y).
$$

Cặp $$(X,Y)$$ tập trung trên hai đường thẳng đứng, là một tập có độ đo Lebesgue hai chiều bằng không.

Hai phân phối biên đều có mật độ mà phân phối đồng thời vẫn có thể không có mật độ theo độ đo Lebesgue hai chiều. Chẳng hạn, nếu $$U\sim\operatorname{Unif}(0,1)$$ và $$(X,Y)=(U,U)$$ thì từng tọa độ có phân phối đều, còn cặp $$(X,Y)$$ nằm trên đường chéo với xác suất một. Mỗi lát cắt (section) dọc của đường chéo chỉ có một điểm, nên theo Fubini, đường chéo có độ đo Lebesgue hai chiều bằng không. Dù vậy, CDF đồng thời $$F_{X,Y}(x,y)=F_U(\min\{x,y\})$$ vẫn xác định duy nhất phân phối đồng thời.

### Tính độc lập (independence) và biểu diễn dưới dạng tích {#factorization-and-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đặc trưng của tính độc lập qua phân phối đồng thời)</p>

Hai biến $$X$$ và $$Y$$ độc lập khi và chỉ khi $$\mu_{X,Y}=\mu_X\otimes\mu_Y$$. Điều này tương đương với

$$
F_{X,Y}(x,y)=F_X(x)F_Y(y)
\qquad\forall x,y\in\mathbb R.
$$

Trong trường hợp rời rạc, điều kiện tương đương là $$p_{X,Y}(x,y)=p_X(x)p_Y(y)$$ tại mọi cặp giá trị. Khi phân phối đồng thời liên tục tuyệt đối, điều kiện tương đương là $$f_{X,Y}(x,y)=f_X(x)f_Y(y)$$ ngoài một tập có độ đo Lebesgue hai chiều bằng không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Khi hai biến độc lập, xác suất trên mỗi hình chữ nhật đo được bằng tích hai xác suất biên tương ứng. Họ các hình chữ nhật là một $$\pi$$-system sinh ra $$\sigma-\text{algebra}$$ Borel, nên phân phối đồng thời bằng tích hai phân phối biên. Áp dụng đẳng thức độ đo cho các hình chữ nhật trong định nghĩa CDF đồng thời, ta có tiêu chuẩn theo CDF. Các hình chữ nhật này cũng xác định duy nhất phân phối đồng thời, nên suy luận đúng theo chiều ngược lại.

Trong trường hợp rời rạc, tính độ đo tích (product measure) tại từng cặp giá trị cho công thức PMF. Ngược lại, cộng các xác suất điểm cho thấy công thức PMF xác định độ đo tích. Trong trường hợp liên tục tuyệt đối, định lý Tonelli cho thấy tích hai mật độ biên là mật độ của độ đo tích. Theo tính duy nhất của mật độ ngoài tập có độ đo Lebesgue bằng không, điều kiện tích hai mật độ biên tương đương với đẳng thức giữa hai độ đo.

</details>

Cùng hai phân phối biên đều trên khoảng $$(0,1)$$ có thể cho hai phân phối đồng thời khác nhau. Nếu $$X=Y=U$$ thì $$\mathbb P(X=Y)=1$$. Nếu $$X$$ và $$Y$$ độc lập thì $$\mathbb P(X=Y)=0$$, vì phân phối đồng thời có mật độ bằng một trên hình vuông đơn vị, còn đường chéo có độ đo Lebesgue hai chiều bằng không. Xem thêm bài [Tính độc lập]({{ '/vi/writing/probability/independence/' | relative_url }}) và phần [Phân phối có điều kiện]({{ '/vi/writing/probability/conditional-expectation/#conditional-distributions' | relative_url }}).

Với vectơ $$(X_1,\ldots,X_d)$$, ta dùng các hình hộp dạng tích của những nửa đường thẳng trong $$\mathbb R^d$$ để định nghĩa CDF đồng thời. Để lấy phân phối biên, ta cộng hoặc tích phân theo các tọa độ bị loại. Nếu các tọa độ độc lập đồng thời (mutually independent) thì phân phối của vectơ là tích các phân phối biên.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
