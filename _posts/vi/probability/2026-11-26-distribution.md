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


Bài này ôn lại khái niệm phân phối từ bài [Biến ngẫu nhiên]{{ '/vi/writing/probability/random-variable/' | relative_url }} rồi mở rộng sang phân phối đồng thời và phân phối hỗn hợp. Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất, $$\lambda$$ là độ đo Lebesgue trên $$\mathbb R$$ và $$\lambda_d$$ là độ đo Lebesgue trên $$\mathbb R^d$$.

## Phân phối và hàm phân phối tích lũy {#distribution-and-cumulative-distribution-function}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối)</p>

Nếu $$X:(\Omega,\mathcal F)\to(S,\mathcal S)$$ đo được, **phân phối** của nó là độ đo xác suất ảnh $$\mu_X=X_*\mathbb P$$. Với $$A\in\mathcal S$$,

$$
\mu_X(A)=\mathbb P(X\in A)=\mathbb P(X^{-1}(A)).
$$

Đối với giá trị thực $$X$$, giá trị **hàm phân phối tích lũy** (CDF) là

$$
F_X(x)=\mu_X((-\infty,x])=\mathbb P(X\le x).
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Cách xác định xác suất từ hàm phân phối)</p>

Hàm phân phối không giảm và liên tục phải, có giới hạn $$0$$ tại $$-\infty$$ và giới hạn $$1$$ tại $$+\infty$$. Với $$a<b$$,

$$
\mathbb P(a<X\le b)=F_X(b)-F_X(a),\qquad
\mathbb P(X=x)=F_X(x)-F_X(x^-),
$$

ở đây là $$F_X(x^-)=\lim_{t\uparrow x}F_X(t)$$. CDF xác định phân phối về mọi tập Borel.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các biến cố $$\{X\le x\}$$ tăng lên với $$x$$, tạo ra sự đơn thuần. Nếu $$x_n\downarrow x$$ các biến cố tương ứng giảm xuống còn $$\{X\le x\}$$, cho phép tính liên tục đúng. Nếu $$t_n\uparrow x$$ với $$t_n<x$$, các biến cố đó tăng lên $$\{X<x\}$$. Khi trừ xác suất, ta có thể tìm ra công thức nhảy. Công thức khoảng cách tiếp theo là loại bỏ $$\{X\le a\}$$ từ $$\{X\le b\}$$. Các giới hạn ở vô hạn theo sau từ các tính chất liên tục tương tự của xác suất. Cuối cùng, các đường nửa $$(-\infty,x]$$ tạo ra một hệ thống sản xuất $$\pi$$ cho $$\mathcal B(\mathbb R)$$, do đó sự đồng thuận về tất cả chúng có nghĩa là sự đồng thuận về các độ đo xác suất.

</details>

Ngược lại, mỗi hàm liên tục không giảm, phải với giới hạn được nêu ở vô tận là CDF của một thước đo xác suất Borel độc đáo. Đoạn được lấy từ phân bổ khoảng $$\mu((a,b])=F(b)-F(a)$$ bằng định lý mở rộng đo lường.

## Phân phối rời rạc {#discrete-distributions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối rời rạc và hàm khối xác suất)</p>

Một phân phối trên $$\mathbb R$$ là **rời rạc** nếu $$\mathbb P(X\in D)=1$$ với một tập $$D$$ hữu hạn hoặc vô hạn đếm được. **Hàm khối xác suất** (PMF) được cho bởi $$p_X(x)=\mathbb P(X=x)$$. Ta đặt $$p_X(x)=0$$ ở ngoài $$D$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khôi phục một phân phối riêng biệt từ khối lượng của nó)</p>

Một hàm $$p:D\to[0,\infty)$$ là một PMF trên tập đếm được $$D$$ chính xác khi $$\sum_{x\in D}p(x)=1$$. Phân phối pháp và CDF của nó là

$$
\mu(A)=\sum_{x\in A\cap D}p(x),
\qquad
F(t)=\sum_{\substack{x\in D\\x\le t}}p(x).
$$

Tương đương, $$\mu=\sum_{x\in D}p(x)\delta_x$$, nơi $$\delta_x(A)=\mathbf 1_A(x)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nếu $$\mu$$ được hỗ trợ trên $$D$$, ghi $$A\cap D$$ như một hợp đếm được rời nhau của các đơn vị và áp dụng tính phụ gia đếm. Lấy $$A=D$$ cho thấy khối lượng tổng cộng là một. Ngược lại, một tổng số không âm của khối lượng điểm xác định một thước đo, và khối lượng tổng của nó là một bởi giả định chuẩn hóa. Lấy $$A=(-\infty,t]$$ cho ra công thức CDF.

</details>

Nếu $$X$$ là giá trị nguyên số, thì $$p_X(k)=F_X(k)-F_X(k-1)$$. Đối với một số tính chung $$D$$, sử dụng $$F_X(x)-F_X(x^-)$$. Các tập hợp số lượng các điểm khối có thể có điểm tích lũy hoặc thậm chí là dày đặc, vì vậy công thức nhảy chung không yêu cầu một điểm trước trong hỗ trợ.

Đối với hàm không âm hoặc khả tích $$g(X)$$, khả tích đối với PMF sẽ tạo ra $$\mathbb E[g(X)]=\sum_{x\in D}g(x)p_X(x)$$. **chế độ** là điểm tối đa hóa PMF. Nếu chế độ được gắn kết, nhiều điểm đạt cùng khối lượng lớn nhất. Để xây dựng PMF từ các trọng lượng không âm $$w(x)$$ với $$0<\sum_{x\in D}w(x)<\infty$$, chia mỗi trọng lượng bằng tổng của chúng.

**Ví dụ.** Nếu $$X$$ đếm đầu trong hai cú ném công bằng độc lập, PMF của nó là $$p_X(0)=1/4$$, $$p_X(1)=1/2$$ và $$p_X(2)=1/4$$. Do đó $$F_X(1)=3/4$$ và $$\mathbb P(0<X\le2)=p_X(1)+p_X(2)=3/4$$. Đi đến $$1$$ là $$F_X(1)-F_X(1^-)=1/2$$.

## Phân phối liên tục tuyệt đối {#absolutely-continuous-distributions}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính liên tục tuyệt đối và hàm mật độ xác suất)</p>

Một phân phối là **hoàn toàn liên tục** đối với biện pháp Lebesgue, viết là $$\mu_X\ll\lambda$$, nếu $$\lambda(A)=0$$ có nghĩa là $$\mu_X(A)=0$$ cho mỗi bộ Borel $$A$$. **hàm mật độ xác suất** (PDF) của nó là một dẫn xuất Radon – Nikodym $$f_X=d\mu_X/d\lambda$$, do đó

$$
\mathbb P(X\in A)=\int_A f_X(x)\,dx.
$$

Trong phần này, một phân phối liên tục với PDF có nghĩa là một phân phối hoàn toàn liên tục.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khôi phục một phân phối từ mật độ của nó)</p>

Một hàm đo không âm $$f$$ là một PDF trên $$\mathbb R$$ nếu và chỉ khi $$\int_{\mathbb R}f(x)\,dx=1$$. Đối với phân phối tương ứng,

$$
F_X(x)=\int_{-\infty}^x f(t)\,dt,\qquad
\mathbb P(a<X\le b)=\int_a^b f(t)\,dt.
$$

CDF là hoàn toàn liên tục và $$F_X'(x)=f(x)$$ cho Lebesgue - gần như mỗi $$x$$. Hai PDF đại diện cho cùng một phân phối chính xác khi họ đồng ý với Lebesgue - hầu như ở khắp mọi nơi.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Các tích hợp trên mỗi bộ đo được xác định một thước đo không âm bằng tính phụ gia đếm được của tích hợp Lebesgue. Tổng khối lượng của nó là một chính xác khi $$f$$ được chuẩn hóa. CDF và xác suất khoảng cách đến từ tích hợp trên các tập hợp tương ứng của họ. Các định lý cơ bản cho các tích Lebesgue cung cấp sự liên tục tuyệt đối của CDF và xác định dẫn xuất gần như ở mọi nơi. Sự độc đáo gần như ở mọi nơi là sự độc đáo của dẫn xuất Radon – Nikodym.

</details>

Đối với một phân phối như vậy, $$\mathbb P(X=x)=0$$ cho mỗi $$x$$ bởi vì các đơn vị có Lebesgue đo bằng không. Giá trị $$f_X(x)$$ là mật độ cho mỗi đơn vị chiều dài. Khi $$f_X$$ là liên tục ở $$x$$,

$$
\lim_{h\downarrow0}\frac{\mathbb P(x<X\le x+h)}{h}=f_X(x).
$$

Điều này theo sau bằng cách trung bình mật độ trên $$(x,x+h]$$. Một PDF có thể vượt quá một, như xảy ra với một phân phối thống nhất trên khoảng dài hơn một. Thêm vào PDF trong một khoảng cho khả năng của nó. Nói chung hơn, $$\mathbb E[g(X)]=\int_{\mathbb R}g(x)f_X(x)\,dx$$ khi integrand không âm hoặc khả tích.

**Ví dụ.** Để chuẩn hóa mật độ tương xứng với $$x\mathbf 1_{(0,1)}(x)$$, chia bằng $$\int_0^1 x\,dx=1/2$$. Đây là $$f_X(x)=2x\mathbf 1_{(0,1)}(x)$$. CDF của nó bằng $$0$$ cho $$x\le0$$, $$x^2$$ cho $$0<x<1$$, và $$1$$ cho $$x\ge1$$. Do đó $$\mathbb P(1/2<X\le3/4)=(3/4)^2-(1/2)^2=5/16$$.

### Hàm phân phối liên tục và phân phối kỳ dị {#continuous-cdfs-and-singular-laws}

Một phân phối có một CDF liên tục chính xác khi mỗi đơn vị có xác suất bằng không, theo công thức nhảy. Một CDF liên tục cũng có thể phát sinh từ một phân phối **đơn vị liên tục**. Sự phân phối Cantor cho xác suất một cho một tập hợp của Lebesgue đo bằng không và xác suất bằng không cho mỗi đơn vị. CDF của nó là liên tục, trong khi phân phối của nó là độc đáo đối với biện pháp Lebesgue.

## Phân phối hỗn hợp {#mixed-distributions}

Mỗi phân phối thực sự có thể được chia thành khối lượng điểm và một phần còn lại không có khối lượng điểm. Thật vậy, cho mỗi số nguyên $$m\ge1$$, có tối đa $$m$$ điểm khối ít nhất là $$1/m$$. Do đó, tập hợp tất cả các điểm khối lượng tích cực là đếm được. Việc giới hạn phân phối cho những điểm đó cung cấp một phần riêng biệt. Phần còn lại có thể tự chia thành phần liên tục tuyệt đối và đơn lẻ liên tục bằng định lý phân hủy Lebesgue. Các công thức mật độ dưới đây áp dụng khi phần còn lại là hoàn toàn liên tục.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối hỗn hợp rời rạc–liên tục)</p>

Cho $$D\subseteq\mathbb R$$ là đếm, để $$p_d\ge0$$ cho mỗi $$d\in D$$, và để $$f\ge0$$ được đo. Một **phân phối hỗn hợp** với các bộ phận riêng biệt và hoàn toàn liên tục có đại diện

$$
\mu_X(A)=\sum_{d\in A\cap D}p_d+\int_A f(x)\,dx,
\qquad
\sum_{d\in D}p_d+\int_{\mathbb R} f(x)\,dx=1.
$$

Cả hai thành phần đều có khối lượng tích cực cho một phân phối hỗn hợp thực sự. Phụng chức năng $$f$$ là mật độ của phần hoàn toàn liên tục và tích hợp với khối lượng của nó.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Bước nhảy và mật độ của một phân phối hỗn hợp)</p>

Vì phân phối ở trên,

$$
F_X(x)=\sum_{\substack{d\in D\\d\le x}}p_d+\int_{-\infty}^x f(t)\,dt,
\qquad
p_d=F_X(d)-F_X(d^-).
$$

Các khối lượng là duy nhất, và mật độ của phần hoàn toàn liên tục là duy nhất cho đến các bộ Lebesgue-null.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Công thức CDF được phát hiện từ việc dùng $$A=(-\infty,x]$$. Đối với $$A=\{d\}$$, tích tích mật độ là không, vì vậy công thức nhảy phục hồi $$p_d$$. Khi loại bỏ khối lượng điểm khỏi phân phối để lại một thước đo với mật độ $$f$$. Sự độc đáo của Radon – Nikodym sau đó mang lại sự độc đáo của $$f$$ gần như ở mọi nơi.

</details>

Hãy viết $$w=\sum_{d\in D}p_d$$. Khi $$0<w<1$$, người ta có thể chuẩn hóa các thành phần để đạt được $$\mu_X=w\mu_{\mathrm d}+(1-w)\mu_{\mathrm c}$$, với khối lượng phân biệt $$p_d/w$$ cho $$\mu_{\mathrm d}$$ và PDF $$f/(1-w)$$ cho $$\mu_{\mathrm c}$$. Tín tích $$w$$ là khả năng chọn thành phần phân biệt trong đại diện hỗn hợp này. Các hỗn hợp hữu hạn cũng có thể kết hợp các quy phân phối cùng loại. Ví dụ, một hỗn hợp hai phân phối với PDF có một PDF bằng với tổng trọng lượng của các PDF đó.

Phân phối hỗn hợp cũng có mật độ duy nhất nếu biện pháp tham chiếu bao gồm cả hai loại khối lượng. Hãy lấy $$\nu=\lambda+\sum_{d\in D}\delta_d$$. Độ dày đặc đối với $$\nu$$ bằng $$p_d$$ ở mỗi $$d\in D$$ và $$f(x)$$ trên $$D$$. Kết hợp với hai phần của $$\nu$$ thu hồi hai thuật ngữ trong công thức hỗn hợp. Đối với $$g(X)$$ không âm hoặc khả tích, nó sẽ

$$
\mathbb E[g(X)]=\sum_{d\in D}g(d)p_d+\int_{\mathbb R}g(x)f(x)\,dx.
$$

**Ví dụ.** Giả sử $$X=0$$ với xác suất $$1/4$$ và nếu không theo phân phối số tử của tỷ lệ $$2$$. khối lượng ở không là $$1/4$$ và phần mật độ là $$f(x)=\tfrac32 e^{-2x}\mathbf 1_{\{x>0\}}$$, tích hợp đến $$3/4$$. Vì vậy

$$
F_X(x)=
\begin{cases}
0,& x<0,\\
1-\tfrac34 e^{-2x},& x\ge0.
\end{cases}
$$

Ví dụ, $$\mathbb P(X\le1)=1-\tfrac34e^{-2}$$ bao gồm nguyên tử ở mức không, trong khi $$\mathbb P(0<X\le1)=\tfrac34(1-e^{-2})$$ hoàn toàn xuất phát từ phần mật độ.

## Phân phối đồng thời {#joint-distributions}

Một phân phối đồng thời mô tả một vectơ của các biến ngẫu nhiên. Nó có thể riêng biệt, hoàn toàn liên tục, hoặc có hình thức chung hơn. Loại của mỗi phân phối biên không chỉ xác định loại phân phối đồng thời.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối đồng thời và phân phối biên)</p>

Đối với giá trị thực $$X,Y$$ được xác định trên không gian xác suất tương tự, **phân phối đồng thời** là $$\mu_{X,Y}(A)=\mathbb P((X,Y)\in A)$$ cho Borel $$A\subseteq\mathbb R^2$$. **CDF chung** là

$$
F_{X,Y}(x,y)=\mathbb P(X\le x,\ Y\le y).
$$

**Phân phối biên** là các phân phối của các tọa độ, được lấy bằng cách chiếu. Đặc biệt,

$$
\mu_X(B)=\mu_{X,Y}(B\times\mathbb R),\qquad
\mu_Y(C)=\mu_{X,Y}(\mathbb R\times C).
$$

</div>

### Hàm phân phối đồng thời và xác suất trên hình chữ nhật {#joint-cdf-and-rectangle-probabilities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hình độ xác suất chữ nhật và CDF biên)</p>

Đối với $$a<b$$ và $$c<d$$,

$$
\begin{aligned}
\mathbb P(a<X\le b,\ c<Y\le d)
&=F_{X,Y}(b,d)-F_{X,Y}(a,d)\\
&\quad-F_{X,Y}(b,c)+F_{X,Y}(a,c).
\end{aligned}
$$

Và...

$$
F_X(x)=\lim_{y\to\infty}F_{X,Y}(x,y),
\qquad
F_Y(y)=\lim_{x\to\infty}F_{X,Y}(x,y).
$$

CDF chung xác định phân phối đồng thời.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nổi rộng sản phẩm của các chỉ số $$\mathbf 1_{\{X\le b\}}-\mathbf 1_{\{X\le a\}}$$ và $$\mathbf 1_{\{Y\le d\}}-\mathbf 1_{\{Y\le c\}}$$ và có được kỳ vọng. Điều này tạo ra bốn thuật ngữ cho một hình chữ nhật. Đối với các công thức biên, các biến cố trong CDF chung tăng lên sự kiện phối hợp tương ứng khi ngưỡng khác có xu hướng vô hạn. Các hình chữ nhật thấp hơn $$(-\infty,x]\times(-\infty,y]$$ tạo ra một hệ thống tạo ra $$\pi$$ cho $$\mathcal B(\mathbb R^2)$$, vì vậy xác suất của chúng xác định đo lường.

</details>

Sự gia tăng hình chữ nhật luôn không âm. Cất tính này được gọi là **2 tăng** và mạnh hơn yêu cầu sự đơn điệu trong mỗi tọa độ. CDF chung là liên tục ngay trong nghĩa là $$F_{X,Y}(x_n,y_n)\to F_{X,Y}(x,y)$$ bất cứ khi nào $$x_n\downarrow x$$ và $$y_n\downarrow y$$. Một tọa độ có xu hướng đến $$-\infty$$ gửi CDF đến không với các tọa độ khác cố định, và CDF có xu hướng đến một khi cả hai tọa độ có xu hướng đến $$+\infty$$. Mỗi thuộc tính theo sau bằng cách đưa ra giới hạn của các biến cố xác định CDF.

### Hàm khối xác suất đồng thời và các phân phối biên rời rạc {#joint-pmf-and-discrete-marginals}

Đối với các hỗ trợ có tính $$D_X,D_Y$$, xác định PMF chung $$p_{X,Y}(x,y)=\mathbb P(X=x,Y=y)$$. Các mục của nó là không âm và tổng cộng đến một. Đối với Borel $$A\subseteq\mathbb R^2$$,

$$
\begin{aligned}
\mathbb P((X,Y)\in A)
&=\sum_{(x,y)\in A\cap(D_X\times D_Y)}p_{X,Y}(x,y),\\
p_X(x)&=\sum_{y\in D_Y}p_{X,Y}(x,y),\\
p_Y(y)&=\sum_{x\in D_X}p_{X,Y}(x,y).
\end{aligned}
$$

Mỗi công thức biên tổng hợp trên các cách khác nhau để thực hiện các phối hợp được giữ lại. Đối với $$p_X(x)>0$$, điều kiện trên $$X=x$$ cho ra $$p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$$. Tổng trên $$y$$ là một.

**Ví dụ.** Các khối lượng chung này cho ra hai xác suất biên tích cực ở mỗi phối ngẫu.

| Giá trị $$X$$ | $$Y=0$$ | $$Y=1$$ | $$p_X(x)$$ |
|---|---:|---:|---:|
| $$0$$ | $$0.3$$ | $$0.2$$ | $$0.5$$ |
| $$1$$ | $$0.1$$ | $$0.4$$ | $$0.5$$ |
| $$p_Y(y)$$ | $$0.4$$ | $$0.6$$ | $$1$$ |

Đây là $$\mathbb P(Y=1\mid X=1)=0.4/0.5=0.8$$, còn đây là $$\mathbb P(Y=1)=0.6$$. Phân phối đồng thời nắm bắt sự phụ thuộc này.

### Mật độ đồng thời và các phân phối biên liên tục {#joint-pdf-and-continuous-marginals}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mật độ biên từ mật độ đồng thời)</p>

Giả sử $$\mu_{X,Y}\ll\lambda_2$$ với PDF chung $$f_{X,Y}$$. Sau đó $$f_{X,Y}\ge0$$ hầu khắp nơi, tích phân của nó trên $$\mathbb R^2$$ là một, và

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

Bản sắc đầu tiên là định nghĩa của tập hợp PDF. Các tích tích trên $$\mathbb R^2$$ là một bởi vì phân phối là một thước đo xác suất. Đối với bất kỳ bộ Borel $$B$$ nào, áp dụng danh tính đầu tiên cho $$B\times\mathbb R$$. Tonelli đưa ra $$\mu_X(B)=\int_B[\int_{\mathbb R} f_{X,Y}(x,y)\,dy]\,dx$$, chứng minh công thức cho $$f_X$$. Công thức khác tiếp theo bằng cách tích hợp trên các phối hợp đầu tiên thay vào đó.

</details>

Đối với hàm có thể đo $$g(X,Y)$$, khả tích $$g(x,y)$$ với phân phối đồng thời. Trong trường hợp mật độ, đây là $$\iint g(x,y)f_{X,Y}(x,y)\,dx\,dy$$ bất cứ khi nào $$g$$ không âm hoặc khả tích. Để tính toán CDF chung, khả tích mật độ trên $$(-\infty,x]\times(-\infty,y]$$.

Đối với hầu hết $$x$$ với $$0<f_X(x)<\infty$$, một phiên bản của mật độ điều kiện là

$$
f_{Y\mid X}(y\mid x)=\frac{f_{X,Y}(x,y)}{f_X(x)}.
$$

Nó tích hợp với một trong $$y$$ bằng công thức biên. Đối với bất kỳ bộ Borel $$B,C$$ nào, tích hợp $$\int_C f_{Y\mid X}(y\mid x)\,dy$$ so với $$f_X(x)\,dx$$ trên $$B$$ tái tạo $$\mathbb P(X\in B,Y\in C)$$. Sự xác định này xác định phân phối điều kiện thông qua các tích hợp mặc dù $$\mathbb P(X=x)=0$$. Độ dày đặc có thể được chọn tùy ý như là độ dày đặc xác suất trên bất kỳ bộ đặc biệt nào của $$x$$ với khả năng biên bằng không.

**Ví dụ.** Let $$f_{X,Y}(x,y)=2\mathbf 1_{\{0<y<x<1\}}$$. Đầu tiên tích hợp $$2$$ trên $$0<y<x$$ để có được $$f_X(x)=2x$$ cho $$0<x<1$$. Thêm vào đó, tích hợp trên $$y<x<1$$ sẽ tạo ra $$f_Y(y)=2(1-y)$$ cho $$0<y<1$$. Cả hai mật độ biến mất bên ngoài $$(0,1)$$. Đối với cố định $$x\in(0,1)$$, mật độ điều kiện là $$1/x$$ trên $$(0,x)$$, do đó $$Y\mid X=x$$ có phân phối thống nhất về khoảng đó.

### Một tọa độ rời rạc và một tọa độ liên tục {#a-discrete-coordinate-and-a-continuous-coordinate}

Một phân phối đồng thời có thể sử dụng các biện pháp tham chiếu khác nhau cho các phối hợp khác nhau. Giả sử $$X$$ được hỗ trợ trên một bộ đếm $$D$$ và, cho mỗi $$x$$ với $$p_X(x)>0$$, phân phối điều kiện của $$Y$$ được đưa ra $$X=x$$ có một PDF $$f_{Y\mid X}(\cdot\mid x)$$. Đặt $$q(x,y)=p_X(x)f_{Y\mid X}(y\mid x)$$ cho số $$x$$ và đặt nó lên 0 cho số $$x$$ còn lại. Sau đó $$q$$ là mật độ chung đối với phép tính trên $$D$$ lần đo Lebesgue. Đối với bất kỳ bộ Borel $$B,C$$, điều kiện trên các giá trị đếm được của $$X$$ cho

$$
\begin{aligned}
\mathbb P(X\in B,\ Y\in C)&=\sum_{x\in B\cap D}\int_C q(x,y)\,dy,\\
p_X(x)&=\int_{\mathbb R}q(x,y)\,dy,\\
f_Y(y)&=\sum_{x\in D}q(x,y).
\end{aligned}
$$

Ví dụ, lấy $$\mathbb P(X=0)=1/3$$ và $$\mathbb P(X=1)=2/3$$. Hãy để $$Y\mid X=0$$ đồng bộ trên $$(0,1)$$ và $$Y\mid X=1$$ đồng bộ trên $$(1,2)$$. Rồi $$f_Y(y)=\tfrac13\mathbf 1_{(0,1)}(y)+\tfrac23\mathbf 1_{(1,2)}(y)$$. Cặp này gán tất cả xác suất của nó cho hai đường thẳng đứng, có thước Lebesgue bằng không.

Ngay cả khi **cả hai** marginal có PDF, mật độ liên kết có thể không tồn tại. Nếu $$U\sim\operatorname{Unif}(0,1)$$ và $$(X,Y)=(U,U)$$, thì cả hai tọa độ đều đồng nhất nhưng phân phối đồng thời gán xác suất một cho đường vạch. Fubini cho thấy rằng đường vạch có thước Lebesgue bằng phẳng bằng không vì mỗi phần dọc là một đơn vị. Trong trường hợp này, CDF chung là $$F_{X,Y}(x,y)=F_U(\min\{x,y\})$$ và vẫn xác định phân phối.

### Sự phân tích thành tích và tính độc lập {#factorization-and-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phân tích phân phối đồng thời của các biến độc lập)</p>

Các biến $$X$$ và $$Y$$ là độc lập nếu và chỉ khi $$\mu_{X,Y}=\mu_X\otimes\mu_Y$$. Tương đương,

$$
F_{X,Y}(x,y)=F_X(x)F_Y(y)
\qquad\text{for all }x,y\in\mathbb R.
$$

Đối với các biến phân biệt, tiêu chí tương đương là $$p_{X,Y}(x,y)=p_X(x)p_Y(y)$$ cho mỗi cặp giá trị. Đối với một phân phối đồng thời hoàn toàn liên tục là $$f_{X,Y}(x,y)=f_X(x)f_Y(y)$$ cho Lebesgue - hầu như mọi cặp.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự độc lập nói rằng xác suất trên hình chữ nhật đo được nhân tố. Bằng cách độc đáo của các độ đo xác suất trên một hệ thống tạo $$\pi$$, điều này đưa ra phân phối tích. Nguyên tắc CDF theo sau là hạn chế đẳng thức tích với hình chữ nhật thấp hơn, cũng xác định phân phối. Trong trường hợp riêng biệt, đánh giá phân phối tích cho mỗi đơn vị và tổng số lượng để có được ngược lại. Trong trường hợp hoàn toàn liên tục, Tonelli cho thấy rằng sản phẩm của mật độ biên là mật độ của phân phối tích. Hầu như ở mọi nơi sự độc đáo của mật độ cung cấp tiêu chí được nêu.

</details>

Các phân phối biên có thể vẫn không thay đổi trong khi phân phối đồng thời thay đổi. Lấy $$X=Y=U$$ sẽ là $$\mathbb P(X=Y)=1$$. Lấy đồng phục độc lập mang lại hai phân phối biên tương tự và $$\mathbb P(X=Y)=0$$, vì phân phối đồng thời của họ có mật độ một trên hình vuông đơn vị. Xem [Tính độc lập]({{ '/vi/writing/probability/independence/' | relative_url }}) cho các công thức chung và [Kỳ vọng có điều kiện]({{ '/vi/writing/probability/conditional-expectation/#conditional-distributions' | relative_url }}) cho phân phối theo điều kiện.

Đối với một vectơ $$(X_1,\ldots,X_d)$$, các định nghĩa tương tự sử dụng hình chữ nhật thấp hơn trong $$\mathbb R^d$$. Sự phân tán tổng hợp hoặc tích hợp các phối hợp bị bỏ qua. Sự độc lập đồng thời tạo ra sản phẩm của tất cả các phân phối phối hợp.

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
