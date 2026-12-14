---
title: "Kỳ vọng có điều kiện"
slug: conditional-expectation
topics: [probability]
order: 86
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong bài [Kỳ vọng]{{ '/vi/writing/probability/expectation/' | relative_url }}, kỳ vọng lấy trung bình một biến ngẫu nhiên trên toàn bộ không gian xác suất. Kỳ vọng có điều kiện lấy trung bình dựa trên thông tin có được sau một quan sát. Chẳng hạn, nếu gieo hai con xúc xắc và biết số chấm của con thứ nhất, kỳ vọng của tổng sẽ thay đổi theo số chấm đó. Trước khi biết kết quả của con thứ nhất, kỳ vọng có điều kiện này tự nó là một biến ngẫu nhiên.

Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất, và $$Y$$ ký hiệu một biến ngẫu nhiên giá trị thực khả tích nếu không có lưu ý khác.

## Lấy điều kiện theo biến cố hoặc phân hoạch {#conditioning-on-an-event-or-a-partition}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng có điều kiện theo một biến cố)</p>

Đối với một sự kiện $$A\in\mathcal F$$ với $$\mathbb P(A)>0$$, kỳ vọng có điều kiện của $$Y$$ cho $$A$$ là số

$$
\mathbb E[Y\mid A]
=\frac{\mathbb E[Y\mathbf 1_A]}{\mathbb P(A)}.
$$

Đó là kỳ vọng theo độ đo xác suất điều kiện $$B\mapsto\mathbb P(B\cap A)/\mathbb P(A)$$.

</div>

Máy số tích hợp $$Y$$ trên $$A$$. Chia bằng $$\mathbb P(A)$$ chuẩn hóa xác suất về sự kiện đó lên một. Đặc biệt là $$\mathbb E[\mathbf 1_B\mid A]=\mathbb P(B\mid A)$$.

Bây giờ hãy để $$A_1,A_2,\ldots$$ là một phân hoạch hữu hạn hoặc đếm được của $$\Omega$$ thành các biến cố đo được. Nếu quan sát cho ta biết tế bào nào xảy ra, trung bình điều kiện trên mỗi tế bào xác suất tích cực $$A_j$$ là $$\mathbb E[Y\mid A_j]$$. Đặt các phương tiện này lại với nhau thành một biến ngẫu nhiên,

$$
Z=\sum_{j:\,\mathbb P(A_j)>0}\mathbb E[Y\mid A_j]\mathbf 1_{A_j}.
$$

Giá trị 0 trên các tế bào không là lựa chọn phiên bản. Đường $$\mathbb E[\lvert Z\rvert]\le\mathbb E[\lvert Y\rvert]$$ tiếp theo là nhân trung bình tuyệt đối trên mỗi tế bào bằng xác suất và tổng số của nó. Ở mỗi tế bào, $$\mathbb E[Z\mathbf 1_{A_j}]=\mathbb E[Y\mathbf 1_{A_j}]$$. Sự bình đẳng tương tự được giữ trên bất kỳ sự kết hợp của các tế bào bằng cách tính thêm số lượng của phần nguyên tố. Tính chất trung bình này mở rộng đến thông tin chung.

## Lấy điều kiện theo một sigma-đại số {#conditioning-on-a-sigma-algebra}

Một số số đại số $$\mathcal G\subseteq\mathcal F$$ của sub-$$\sigma$$ đại diện cho các biến cố có kết quả được biết đến từ thông tin có sẵn. Đối với phân hoạch trên, $$\mathcal G$$ bao gồm tất cả các hiệp hội của tế bào, và một biến $$\mathcal G$$ có thể đo là liên tục trên mỗi tế bào.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Kỳ vọng có điều kiện theo thông tin đã biết)</p>

Một **kỳ vọng có điều kiện** của $$Y$$ theo $$\mathcal G$$ là biến ngẫu nhiên khả tích $$\mathcal G$$, đo được đối với $$Z$$, thỏa mãn

$$
\int_A Z\,d\mathbb P=\int_A Y\,d\mathbb P
\qquad\text{for every }A\in\mathcal G.
$$

Ta viết $$Z=\mathbb E[Y\mid\mathcal G]$$.

</div>

Tính đo lường có nghĩa là giá trị của $$Z$$ có thể được xác định từ các thông tin có sẵn. Điều kiện tích hợp có nghĩa là $$Z$$ giữ lại trung bình của $$Y$$ cho mọi sự kiện được quan sát từ thông tin đó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính duy nhất hầu chắc chắn)</p>

Đối với mỗi $$Y$$ khả tích và mỗi đại số sub-$$\sigma$$ $$\mathcal G\subseteq\mathcal F$$, kỳ vọng có điều kiện $$\mathbb E[Y\mid\mathcal G]$$ tồn tại và độc đáo cho đến khi hầu chắc chắn bằng nhau.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Ở $$(\Omega,\mathcal G)$$, đặt $$\nu_+(A)=\int_A Y^+\,d\mathbb P$$ và $$\nu_-(A)=\int_A Y^-\,d\mathbb P$$. Sự cộng thêm của tích phân không âm trên các tập hợp rời nhau làm cho các độ đo dương hữu hạn này, và thuộc tính tập hợp nulli làm cho cả hai hoàn toàn liên tục đối với $$\mathbb P$$ giới hạn ở $$\mathcal G$$. Định lý Radon – Nikodym cho sự mật độ đo được không âm $$\mathcal G$$ $$Z_+$$ và $$Z_-$$. Mỗi loại đều khả tích, vì tổng số của nó trên $$\Omega$$ bằng với khối lượng tổng của biện pháp tương ứng. Do đó, sự khác biệt $$Z=Z_+-Z_-$$ đáp ứng điều kiện xác định.

Nếu $$Z_1$$ và $$Z_2$$ đều đáp ứng điều kiện, thì $$A=\{Z_1>Z_2\}\in\mathcal G$$ và $$\int_A(Z_1-Z_2)\,d\mathbb P=0$$ Integrand là tích cực trên $$A$$, do đó $$\mathbb P(A)=0$$. Việc trao đổi $$Z_1$$ và $$Z_2$$ cũng mang lại $$\mathbb P(Z_2>Z_1)=0$$.

</details>

Mỗi đại diện đáp ứng định nghĩa được gọi là **phiên bản**. Tất cả các bản sắc giữa những kỳ vọng có điều kiện dưới đây được hiểu hầu chắc chắn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Kiểm tra đối với các biến quan sát được)</p>

Một biến $$\mathcal G$$ có thể khả tích và $$Z$$ là phiên bản của $$\mathbb E[Y\mid\mathcal G]$$ nếu và chỉ khi

$$
\mathbb E[HZ]=\mathbb E[HY]
$$

cho mỗi biến ngẫu nhiên $$\mathcal G$$ có thể đo được với giới hạn $$H$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy $$H=\mathbf 1_A$$ lấy lại danh tính xác định cho mỗi $$A\in\mathcal G$$. Ngược lại, danh tính đó mở rộng bằng đường thẳng đến đơn giản $$H$$. Khoảng một đường biên $$H$$ theo hướng điểm bằng các hàm đo $$\mathcal G$$ đơn giản với đường biên chung trong giá trị tuyệt đối. Các sản phẩm được thống trị bởi một số lần liên tục $$\lvert Y\rvert$$ hoặc $$\lvert Z\rvert$$, vì vậy sự hội tụ bị chặn trội cho đẳng thức.

</details>

## Lấy điều kiện theo một biến ngẫu nhiên {#conditioning-on-a-random-variable}

Đối với quan sát giá trị thực $$X$$, các biến cố có sẵn là dạng $$\sigma(X)=\{X^{-1}(B):B\in\mathcal B(\mathbb R)\}$$. Hãy viết $$\mathbb E[Y\mid X]=\mathbb E[Y\mid\sigma(X)]$$. Bằng phương pháp yếu tố hóa Doob – Dynkin, một biến giá trị thực $$\sigma(X)$$ có thể được đo lường có thể được viết như một hàm Borel của $$X$$. Vì vậy, ta có thể chọn một chức năng Borel $$m$$ với

$$
\mathbb E[Y\mid X]=m(X),\qquad m(x)=\mathbb E[Y\mid X=x].
$$

Phụng chức năng $$m$$ được gọi là **hàm hồi quy** của $$Y$$ trên $$X$$. Để xem tính nhân tố hóa, hãy để $$Z$$ là một biến giá trị thực $$\sigma(X)$$. Đối với mỗi $$q$$ hợp lý, chọn một bộ Borel $$B_q$$ với $$\{Z\le q\}=X^{-1}(B_q)$$. Các hàm $$x\mapsto\inf\{q\in\mathbb Q:x\in B_q\}$$ đo được bởi vì các bộ cấp dưới nghiêm ngặt của nó là các hợp đếm được của $$B_q$$. Ở $$x=X(\omega)$$, nó sẽ là $$Z(\omega)$$. Thay thế bất kỳ giá trị vô hạn bằng không cho ra một hàm Borel giá trị thực với cùng thành phần với $$X$$.

Các giá trị của $$m$$ được xác định lên đến các tập hợp xác suất bằng không theo phân phối $$X$$. Đặc biệt, khi $$X$$ có mật độ, xác suất của mỗi singleton là không. Một mật độ điều kiện sau đó cung cấp một cách để chọn một phiên bản của $$m(x)$$ mà không chia bằng $$\mathbb P(X=x)$$.

## Phân phối có điều kiện {#conditional-distributions}

Chức năng hồi quy ghi lại một số cho mỗi quan sát. Một phân phối có điều kiện ghi lại toàn bộ phân phối của $$Y$$ sau khi quan sát $$X=x$$. Nếu $$\mathbb P(X=x)>0$$, khả năng của nó về một tập hợp Borel $$B$$ là $$\mathbb P(Y\in B,X=x)/\mathbb P(X=x)$$. Đối với một quan sát liên tục, bản sắc xác định sử dụng các bộ quan sát có thể và sau đó lấy lại phân phối như một chức năng của $$x$$.

### Phân phối và hàm phân phối tích lũy có điều kiện {#conditional-law-and-conditional-cdf}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phân phối có điều kiện theo một biến ngẫu nhiên)</p>

Viết $$\mu_X$$ cho phân phối của giá trị thực $$X$$. Một **phân phối theo điều kiện chính quy** của giá trị thực $$Y$$ được cho là $$X$$ là hạt nhân xác suất $$K$$. Điều này có nghĩa là $$K(x,\cdot)$$ là một thước đo xác suất trên $$\mathcal B(\mathbb R)$$ cho mỗi $$x$$, và $$x\mapsto K(x,B)$$ là Borel đo được cho mỗi bộ Borel $$B$$. Nó phải thỏa mãn

$$
\mathbb P(X\in A,Y\in B)=\int_A K(x,B)\,\mu_X(dx)
\qquad\text{for all Borel }A,B.
$$

Ta viết $$K(x,B)=\mathbb P(Y\in B\mid X=x)$$. Hàm phân phối tích lũy có điều kiện của nó là $$F_{Y\mid X}(y\mid x)=K(x,(-\infty,y])$$.

</div>

Đối với một cố định $$B$$, danh tính xác định nói rằng $$K(X,B)$$ là phiên bản của $$\mathbb E[\mathbf 1_{\{Y\in B\}}\mid X]$$. Nếu $$x$$ là một nguyên tử của $$\mu_X$$, đặt $$A=\{x\}$$ cho tỷ lệ bình thường ở trên. Nói chung, thay đổi hạt nhân trên một bộ quan sát $$\mu_X$$ không giữ lại danh tính xác định.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Sự tồn tại và tính duy nhất của phân phối có điều kiện)</p>

Đối với giá trị thực $$X$$ và $$Y$$, một phân phối điều kiện chính quy của $$Y$$ cho $$X$$ tồn tại. Nếu $$K_1,K_2$$ là hai phiên bản, thì $$K_1(x,\cdot)=K_2(x,\cdot)$$ ngoài một bộ số không có $$\mu_X$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi tính hợp lý $$q$$, chọn một hàm Borel $$u_q$$ như vậy là $$u_q(X)=\mathbb E[\mathbf 1_{\{Y\le q\}}\mid X]$$ hầu chắc chắn. Những kỳ vọng có điều kiện duy trì trật tự và đi lại với giới hạn đơn giản của các chỉ số. Đối với một chuỗi các biến cố ngày càng tăng, điều này theo sau bằng cách lấy giới hạn ngày càng tăng của xác suất có điều kiện và áp dụng sự hội tụ đơn sắc cho mỗi sự kiện quan sát được. Các chuỗi giảm đi theo sau đó là việc bổ sung. Do đó, bên ngoài một bộ Borel đơn $$\mu_X$$-không, các hàm $$u_q(x)$$ nằm trong $$[0,1]$$, không giảm ở số lý $$q$$, có xu hướng đến $$0$$ và $$1$$ ở hai đầu, và thỏa mãn $$u_q(x)=\lim_{n\to\infty}u_{q+1/n}(x)$$ cho mỗi số lý $$q$$. Mức hợp ngoại lệ là một hợp đếm được vì các điều kiện chỉ sử dụng ngưỡng hợp lý và chuỗi được chỉ định.

Đối với mỗi bộ $$x$$ bên ngoài bộ đó, định nghĩa là $$F_x(y)=\inf\{u_q(x):q\in\mathbb Q,\ q>y\}$$. Điều này không giảm và liên tục: nếu $$y_n\downarrow y$$, mỗi số lý tưởng $$q>y$$ cuối cùng sẽ thỏa mãn $$q>y_n$$, điều này giới hạn mức $$F_x(y_n)$$ trên bằng $$u_q(x)$$. Lấy con số infimum sẽ cho phép tiếp tục đúng. Các giới hạn điểm cuối là $$0$$ và $$1$$, và mối quan hệ sử dụng $$q+1/n$$ mang lại $$F_x(q)=u_q(x)$$ tại mỗi điểm hợp lý $$q$$. Do đó, $$F_x$$ xác định một độ đo xác suất $$K(x,\cdot)$$. Trong tập hợp đặc biệt lấy khối lượng điểm ở 0

Đối với nửa đường hợp lý $$B=(-\infty,q]$$, ánh xạ $$x\mapsto K(x,B)$$ đo được và danh tính tích hợp cần thiết được giữ bởi cấu trúc. Các bộ $$B$$ mà ánh xạ đo được chứa những nửa đường và được đóng đối với các sự bổ sung và hợp rời nhau đếm được, do đó tính đo lường mở rộng đến mọi tập Borel bằng định lý $$\pi$$ – $$\lambda$$. Đối với mỗi cố định $$A$$, hai mặt của danh tính tích hợp là các biện pháp hữu hạn trong $$B$$ đồng ý về nửa đường hợp lý. Do đó, họ đồng ý về mọi tập Borel.

Để độc đáo, mỗi trong hai hạt nhân cho một phiên bản xác suất điều kiện tương tự trên mỗi nửa đường hợp lý. Xóa hợp đếm được của các tập có độ đo không hạn xích ứng. Đối với mỗi $$x$$ còn lại, hai phép đo xác suất đồng ý trên tất cả các đường nửa hợp lý, do đó trên tất cả các tập hợp Borel.

</details>

### Các hàm khối xác suất và mật độ có điều kiện {#conditional-masses-and-densities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính mật độ có điều kiện từ mật độ đồng thời)</p>

Giả sử $$(X,Y)$$ có mật độ chung $$f(x,y)$$ đối với một sản phẩm $$\nu\otimes\eta$$ của các biện pháp Borel hoàn chỉnh $$\sigma$$. Hãy viết $$f_X(x)=\int_{\mathbb R}f(x,y)\,\eta(dy)$$. Ở mỗi $$x$$ với $$0<f_X(x)<\infty$$, mật độ điều kiện của $$Y$$ so với $$\eta$$ là

$$
f_{Y\mid X}(y\mid x)=\frac{f(x,y)}{f_X(x)},\qquad
K(x,B)=\int_B f_{Y\mid X}(y\mid x)\,\eta(dy).
$$

Điều này bao gồm PDF có điều kiện cho các biện pháp tham chiếu Lebesgue và PMF có điều kiện khi các biến lấy giá trị trong tập hợp tính toán với phép tính.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi tỷ lệ $$x$$ được định nghĩa, mật độ điều kiện là không âm và tích hợp với một theo định nghĩa của $$f_X$$. Ở nơi khác chọn một thước đo xác suất cố định cho $$K(x,\cdot)$$. Những quan sát đó có khối lượng không dưới $$\mu_X$$, vì $$f_X$$ là mật độ biên với một tích phân. Ánh xạ $$x\mapsto K(x,B)$$ có thể đo bằng định lý của Tonelli. Từ năm $$\mu_X(dx)=f_X(x)\nu(dx)$$, ta có

$$
\int_A K(x,B)\,\mu_X(dx)
=\int_A\int_B f(x,y)\,\eta(dy)\,\nu(dx)
=\mathbb P(X\in A,Y\in B).
$$

Sự bình đẳng đầu tiên cũng giữ vững trên bộ bỏ qua bởi vì nó đóng góp không cho cả hai bên của Tonelli. Do đó hạt nhân có các tích phân xác định của một phân phối điều kiện.

</details>

Trong trường hợp riêng biệt, công thức là $$p_{Y\mid X}(y\mid x)=p_{X,Y}(x,y)/p_X(x)$$ cho $$p_X(x)>0$$. Đối với cố định $$x$$, cộng khối lượng có điều kiện lên giá trị tối đa là $$y$$ tạo ra CDF có điều kiện. Với một PDF có điều kiện, tích hợp mật độ trên $$(-\infty,y]$$.

### Xác suất toàn phần, công thức Bayes và tính độc lập {#total-probability-bayes-rule-and-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Trộn các phân phối có điều kiện và đảo ngược điều kiện)</p>

Phân phối $$Y$$ là hỗn hợp

$$
\mu_Y(B)=\int_{\mathbb R}K(x,B)\,\mu_X(dx).
$$

Nếu mật độ điều kiện $$f_{Y\mid X}$$ có sẵn như ở trên, người ta có thể chọn mật độ biên và mật độ điều kiện ngược như

$$
\begin{aligned}
f_Y(y)&=\int_{\mathbb R} f_{Y\mid X}(y\mid u) f_X(u)\,\nu(du),\\
f_{X\mid Y}(x\mid y)&=
\frac{f_{Y\mid X}(y\mid x)f_X(x)}{f_Y(y)}
\qquad\text{when }0<f_Y(y)<\infty.
\end{aligned}
$$

Trong danh tính đầu tiên, integrand được coi là không khi tỷ lệ mật độ điều kiện ban đầu không được xác định.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Lấy $$A=\mathbb R$$ trong bản sắc hạt nhân đưa ra công thức hỗn hợp, đó là phân phối xác suất tổng thể. Trong thiết lập với mật độ, thay thế mật độ điều kiện vào công thức này và sử dụng Tonelli để xác định $$f_Y$$. Số nhân của công thức thứ hai là mật độ khớp ban đầu gần như ở mọi nơi dưới $$\nu\otimes\eta$$. Tiêu chuẩn hóa nó ở $$x$$ tại một cố định $$y$$ cung cấp mật độ điều kiện ngược bằng cách áp dụng cùng định lý mật độ điều kiện với $$X$$ và $$Y$$ được trao đổi.

</details>

Quy tắc Bayes cũng áp dụng khi quan sát là một sự kiện $$E\in\mathcal F$$ với $$\mathbb P(E)>0$$. Chọn hàm Borel $$\ell_E$$ như là $$\ell_E(X)=\mathbb E[\mathbf 1_E\mid X]$$. Phân phối điều kiện của $$X$$ cho $$E$$ sau đó là

$$
\mathbb P(X\in A\mid E)
=\frac{\int_A \ell_E(x)\,\mu_X(dx)}
       {\int_{\mathbb R} \ell_E(x)\,\mu_X(dx)}.
$$

Định nghĩa danh tính cho $$\mathbb P(E,X\in A)$$ trong số và $$\mathbb P(E)$$ trong tên gọi. Do đó, phân phối sau được đạt bằng cách cân nặng phân phối trước $$\mu_X$$ bằng khả năng $$\ell_E$$ và tái chuẩn hóa.

Sự độc lập là đúng khi $$K(x,\cdot)=\mu_Y$$ cho $$\mu_X$$ - gần như mỗi $$x$$. Nếu $$X$$ và $$Y$$ là độc lập, hạt nhân liên tục $$K(x,\cdot)=\mu_Y$$ đáp ứng với bản sắc xác định, vì vậy mọi phiên bản đều đồng ý với nó hầu khắp nơi. Ngược lại, thay thế hạt nhân này vào danh tính tạo ra $$\mathbb P(X\in A,Y\in B)=\mu_X(A)\mu_Y(B)$$ cho tất cả các hình chữ nhật Borel, đó là độc lập.

### Tính kỳ vọng từ phân phối có điều kiện {#computing-expectation-from-the-conditional-law}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tích phân có điều kiện và hàm hồi quy)</p>

Đối với một hàm Borel $$h:\mathbb R^2\to\mathbb R$$ với $$h(X,Y)$$ khả tích, một phiên bản của kỳ vọng có điều kiện được lấy bằng cách đánh giá tại $$X$$ hàm

$$
m_h(x)=\int_{\mathbb R}h(x,y)\,K(x,dy).
$$

Các tích hợp hoàn toàn hội tụ cho $$\mu_X$$-hầu như mỗi $$x$$, và $$m_h$$ có thể được đặt lên không ở nơi khác. Đặc biệt, đối với $$h(x,y)=y$$, điều này đưa ra hàm hồi quy $$m(x)$$. Với PMF điều kiện, $$m(x)=\sum_y y\,p_{Y\mid X}(y\mid x)$$. Với một giấy tờ có điều kiện Lebesgue PDF, $$m(x)=\int_{\mathbb R}y f_{Y\mid X}(y\mid x)\,dy$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với một chỉ số của hình chữ nhật Borel, bản sắc phân phối có điều kiện cung cấp công thức tích hợp có điều kiện trực tiếp. Bộ sưu tập của bộ Borel $$D\subseteq\mathbb R^2$$ mà $$x\mapsto\int\mathbf 1_D(x,y)K(x,dy)$$ có thể đo là một hệ thống Dynkin chứa các hình chữ nhật, vì vậy nó chứa mọi tập Borel. Đối với mỗi Borel $$A$$, tích hợp hàm này trên $$A$$ xác định một thước đo hữu hạn trong $$D$$ bằng sự hội tụ đơn điệu. Nó đồng ý với hình chữ nhật với $$D\mapsto\mathbb P((X,Y)\in D,X\in A)$$, vì vậy hai thước đo đồng ý trên mỗi bộ Borel.

Điều này chứng minh sự xác định toàn diện của các chỉ số. Sự hội tụ tuyến tính và đơn tông mở rộng nó đến các hàm không âm. Việc áp dụng nó cho $$\lvert h\rvert$$ mang lại khả năng khả tích tuyệt đối cho gần như mỗi $$x$$ và khả năng khả tích của $$m_h(X)$$. Khi trừ các danh tính cho các phần tích cực và âm của $$h$$ sau đó đưa ra $$\mathbb E[m_h(X)\mathbf 1_{\{X\in A\}}]=\mathbb E[h(X,Y)\mathbf 1_{\{X\in A\}}]$$ cho mỗi Borel $$A$$, theo yêu cầu.

</details>

Khi $$\mathbb P(X=x)>0$$, quy tắc tích hợp này phù hợp với công thức sự kiện $$m(x)=\mathbb E[Y\mathbf 1_{\{X=x\}}]/\mathbb P(X=x)$$.

Với hai xúc xích tự do, hãy để $$X$$ là điểm đầu tiên và $$Y$$ tổng số của chúng. Với $$X=x$$, điểm thứ hai vẫn có trung bình $$7/2$$, do đó $$m(x)=x+7/2$$ cho $$x=1,\ldots,6$$.

## Các tính chất cơ bản {#basic-properties}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính tuyến tính, thứ tự và kỳ vọng toàn phần)</p>

Đối với các định vị khả tích $$Y,W$$ và số cố định thực $$a,b$$,

$$
\begin{aligned}
\mathbb E[aY+bW\mid\mathcal G]&=a\mathbb E[Y\mid\mathcal G]+b\mathbb E[W\mid\mathcal G],\\
Y\le W\ \text{a.s.}&\implies\mathbb E[Y\mid\mathcal G]\le\mathbb E[W\mid\mathcal G]\ \text{a.s.},\\
\bigl\lvert\mathbb E[Y\mid\mathcal G]\bigr\rvert&\le\mathbb E[\lvert Y\rvert\mid\mathcal G],\\
\mathbb E\bigl[\mathbb E[Y\mid\mathcal G]\bigr]&=\mathbb E[Y].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự tuyến tính tiếp theo là kiểm tra các tích hợp xác định cho sự kết hợp tuyến tính và sử dụng độc đáo. Nếu $$Y\ge0$$, một kỳ vọng có điều kiện ứng cử viên âm tính đối với một tập hợp xác suất tích cực sẽ có phần integral âm tính đối với tập hợp âm tính đo được $$\mathcal G$$, mâu thuẫn với bản sắc định nghĩa. Đưa số tích cực vào $$W-Y$$ để lấy tính chất đặt hàng. Việc áp dụng thứ tự và tính tuyến tính cho $$-\lvert Y\rvert\le Y\le\lvert Y\rvert$$ đưa ra giá trị tuyệt đối bị giới hạn.

Lấy $$A=\Omega$$ trong danh tính xác định cho ra luật kỳ vọng tổng thể.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nhân tử đã biết và thông tin độc lập)</p>

Nếu $$H$$ là $$\mathcal G$$ đo được và $$HY$$ khả tích, thì

$$
\mathbb E[HY\mid\mathcal G]=H\mathbb E[Y\mid\mathcal G].
$$

Đặc biệt, $$\mathbb E[Y\mid\mathcal G]=Y$$ nếu $$Y$$ là $$\mathcal G$$ đo được. Nếu $$Y$$ độc lập với $$\mathcal G$$, nghĩa là $$\sigma(Y)$$ và $$\mathcal G$$ độc lập, thì $$\mathbb E[Y\mid\mathcal G]=\mathbb E[Y]$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với giới hạn $$H$$, áp dụng danh tính thử nghiệm có thể quan sát được với $$H\mathbf 1_A$$. Điều này cho thấy rằng $$H\mathbb E[Y\mid\mathcal G]$$ có các tích hợp cần thiết trên mỗi $$A\in\mathcal G$$.

Đối với một chiếc $$H$$ không giới hạn, áp dụng danh tính thử nghiệm đó cho $$\lvert H\rvert\wedge n$$ và biến $$\lvert Y\rvert$$. Giá trị tuyệt đối bị ràng buộc và sự hội tụ đơn điệu là $$\mathbb E[\lvert H\mathbb E[Y\mid\mathcal G]\rvert]\le\mathbb E[\lvert HY\rvert]<\infty$$. Bây giờ cắt giảm $$H$$ giữa $$-n$$ và $$n$$ và đi đến giới hạn trong các tích hợp xác định bằng cách hội tụ bị chặn trội.

Một $$\mathcal G$$ đo được $$Y$$ đã đáp ứng các tích tích tự xác định của nó. Trong trường hợp độc lập, $$\mathbb E[Y\mathbf 1_A]=\mathbb E[Y]\mathbb P(A)$$ cho mỗi $$A\in\mathcal G$$, vì vậy định vị $$\mathbb E[Y]$$ đáp ứng được định nghĩa.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tài sản tháp)</p>

Nếu $$\mathcal H\subseteq\mathcal G\subseteq\mathcal F$$ là $$\sigma$$-đại số, thì

$$
\begin{aligned}
\mathbb E\bigl[\mathbb E[Y\mid\mathcal G]\mid\mathcal H\bigr]&=\mathbb E[Y\mid\mathcal H],\\
\mathbb E\bigl[\mathbb E[Y\mid\mathcal H]\mid\mathcal G\bigr]&=\mathbb E[Y\mid\mathcal H].
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với mỗi $$A\in\mathcal H$$, tích hợp của $$\mathbb E[Y\mid\mathcal G]$$ trên $$A$$ bằng với $$Y$$ bởi vì $$A$$ cũng thuộc về $$\mathcal G$$. Do đó, việc điều kiện biến bên trong trên $$\mathcal H$$ tạo ra một biến $$\mathcal H$$ đo được với các tích hợp xác định của $$\mathbb E[Y\mid\mathcal H]$$. Sự xác định khác xảy ra bởi vì một biến $$\mathcal H$$ có thể đo được đã là $$\mathcal G$$.

</details>

### Xác suất có điều kiện {#conditional-probability}

Đối với $$A\in\mathcal F$$, định nghĩa là $$\mathbb P(A\mid\mathcal G)=\mathbb E[\mathbf 1_A\mid\mathcal G]$$. Tính chất thứ tự đặt biến này giữa 0 và 1 hầu chắc chắn. Tổng kỳ vọng cho

$$
\mathbb P(A)=\mathbb E[\mathbb P(A\mid\mathcal G)].
$$

Đối với một họ rời nhau đếm được cố định $$(A_j)$$, xác suất điều kiện tăng hầu chắc chắn. Thật vậy, số lượng phần hữu hạn tăng lên bằng tích cực, và sự hội tụ đơn điệu cho thấy giới hạn của chúng có các tích hợp xác định của $$\mathbb P(\bigcup_j A_j\mid\mathcal G)$$ trên tất cả các biến cố trong $$\mathcal G$$.

## Kỳ vọng có điều kiện dùng để dự đoán {#conditional-expectation-as-a-predictor}

Khi $$Y\in L^2$$, kỳ vọng có điều kiện kết nối với [không gian của các hàm khả tích vuông]({{ '/vi/writing/probability/normed-space/' | relative_url }}). Ta đo lường lỗi của một dự đoán $$U$$ bằng $$\mathbb E[(Y-U)^2]$$, và hạn chế sự chú ý đến các dự đoán có thể được tính từ $$\mathcal G$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Dự đoán tốt nhất theo sai số bình phương trung bình)</p>

Giả sử $$Y\in L^2$$ và đặt $$Z=\mathbb E[Y\mid\mathcal G]$$. Sau đó là $$Z\in L^2$$, và cho mỗi $$\mathcal G$$ đo được $$U\in L^2$$,

$$
\mathbb E[(Y-Z)U]=0,\qquad
\mathbb E[(Y-U)^2]=\mathbb E[(Y-Z)^2]+\mathbb E[(Z-U)^2].
$$

Do đó $$Z$$ tối thiểu hóa sai số bình phương trung bình một cách độc đáo đến gần như bằng nhau chắc chắn. Tương đương, nó là sự chiếu thẳng thắn của $$Y$$ lên các biến có thể đo bằng khả tích vuông $$\mathcal G$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Để xác minh khả năng khả tích vuông của $$Z$$, thử nghiệm với biến có giới hạn $$H_n=Z\mathbf 1_{\{\lvert Z\rvert\le n\}}$$. Các nhận dạng kiểm tra quan sát và Cauchy  –  Schwarz cho

$$
\mathbb E[Z^2\mathbf 1_{\{\lvert Z\rvert\le n\}}]
=\mathbb E[YH_n]
\le\sqrt{\mathbb E[Y^2]}\,
   \sqrt{\mathbb E[Z^2\mathbf 1_{\{\lvert Z\rvert\le n\}}]}.
$$

Nếu mômen thứ hai bị cắt ngắn là tích cực, chia bằng gốc vuông của nó và vuông kết quả. Nếu nó là không, cùng một ranh giới trên giữ trực tiếp. Sự hội tụ đơn điệu mang lại $$\mathbb E[Z^2]\le\mathbb E[Y^2]$$.

Đối với bất kỳ $$\mathcal G$$ nào có thể đo được là $$U\in L^2$$, Cauchy – Schwarz đảm bảo rằng $$UY$$ và $$UZ$$ khả tích. Quy tắc yếu tố được biết và tổng kỳ vọng cho ra $$\mathbb E[UY]=\mathbb E[UZ]$$. Do đó, số dư $$Y-Z$$ là thẳng thắn với tất cả các $$U$$ như vậy, bao gồm $$Z-U$$. Việc mở rộng $$Y-U=(Y-Z)+(Z-U)$$ và đưa ra kỳ vọng cho phép sự phân hủy lỗi bởi vì thời gian chéo của nó biến mất. Tiêu đề cuối cùng biến mất chính xác khi $$U=Z$$ hầu chắc chắn.

</details>

Khi $$\mathcal G=\sigma(X)$$, các dự đoán được phép là hàm của $$X$$. Nếu $$X,Y\in L^2$$ và $$\operatorname{Var}(X)>0$$, các dự báo tốt nhất trong số các hàm afine của $$X$$ là

$$
\mathbb E[Y]+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}(X-\mathbb E[X]).
$$

Thật vậy, đối với một độ nghiêng cố định $$b$$, việc chặn tối ưu làm cho lỗi trung bình là không. Hầm lẫn vuông trung bình kết quả là $$\operatorname{Var}(Y)-2b\operatorname{Cov}(X,Y)+b^2\operatorname{Var}(X)$$, được giảm thiểu ở độ nghiêng hiển thị. Nếu hàm hồi quy là tương tự, nó trùng với dự đoán tốt nhất tương tự.

## Phương sai và hiệp phương sai có điều kiện {#conditional-variance-and-covariance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Phương sai và hiệp phương sai có điều kiện)</p>

Đối với $$Y,W\in L^2$$, hãy cho $$m_Y=\mathbb E[Y\mid\mathcal G]$$ và $$m_W=\mathbb E[W\mid\mathcal G]$$. Định nghĩa

$$
\begin{aligned}
\operatorname{Var}(Y\mid\mathcal G)
&=\mathbb E[(Y-m_Y)^2\mid\mathcal G],\\
\operatorname{Cov}(Y,W\mid\mathcal G)
&=\mathbb E[(Y-m_Y)(W-m_W)\mid\mathcal G].
\end{aligned}
$$

Đây là $$\mathcal G$$ biến ngẫu nhiên đo được.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Công thức phương sai và hiệp phương sai toàn phần)</p>

Đối với $$Y,W\in L^2$$,

$$
\begin{aligned}
\operatorname{Var}(Y\mid\mathcal G)
&=\mathbb E[Y^2\mid\mathcal G]-m_Y^2,\\
\operatorname{Cov}(Y,W\mid\mathcal G)
&=\mathbb E[YW\mid\mathcal G]-m_Ym_W,\\
\operatorname{Var}(Y)
&=\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]
  +\operatorname{Var}(m_Y),\\
\operatorname{Cov}(Y,W)
&=\mathbb E[\operatorname{Cov}(Y,W\mid\mathcal G)]
  +\operatorname{Cov}(m_Y,m_W).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tăng sản phẩm trong định nghĩa của sự hợp tác điều kiện. Tất cả các thuật ngữ khả tích bởi Cauchy Schwarz và khả năng khả tích vuông của các phương tiện điều kiện. Quy tắc yếu tố được biết là $$\mathbb E[Ym_W\mid\mathcal G]=m_Ym_W$$ và $$\mathbb E[Wm_Y\mid\mathcal G]=m_Ym_W$$. Khóa còn lại $$m_Ym_W$$ đã được quan sát, vì vậy sự mở rộng giảm xuống còn $$\mathbb E[YW\mid\mathcal G]-m_Ym_W$$. Lấy $$W=Y$$ cho ra công thức biến thể có điều kiện.

Việc đưa ra kỳ vọng sẽ cho ra $$\mathbb E[\operatorname{Cov}(Y,W\mid\mathcal G)]=\mathbb E[YW]-\mathbb E[m_Ym_W]$$. Vì $$\mathbb E[m_Y]=\mathbb E[Y]$$ và $$\mathbb E[m_W]=\mathbb E[W]$$, trừ các sản phẩm của phương tiện biến sự khác biệt này thành $$\operatorname{Cov}(Y,W)-\operatorname{Cov}(m_Y,m_W)$$. Lấy $$W=Y$$ cho ra công thức sự biến đổi tổng thể.

</details>

Sự khác biệt tổng thể tách biệt sự khác biệt trong các luật điều kiện từ sự khác biệt của các phương tiện của chúng. Hầm lẫn vuông trung bình tối thiểu ở trên là sự biến đổi điều kiện dự kiến, $$\mathbb E[\operatorname{Var}(Y\mid\mathcal G)]$$.

### Một ví dụ liên tục {#a-continuous-example}

Giả sử mật độ chung của $$(X,Y)$$ bằng $$2$$ trên $$0<y<x<1$$ và không ở nơi khác. Thêm vào $$y$$ sẽ tạo ra $$f_X(x)=2x$$ cho $$0<x<1$$. Độ dày đặc điều kiện của $$Y$$ cho $$X=x$$ sau đó là $$1/x$$ trên $$(0,x)$$. Công thức hỗn hợp phục hồi $$f_Y(y)=\int_y^1 (1/x)(2x)\,dx=2(1-y)$$ cho $$0<y<1$$. Quy tắc Bayes cho $$f_{X\mid Y}(x\mid y)=1/(1-y)$$ trên $$(y,1)$$.

Sử dụng phân phối định thống nhất điều kiện của $$Y$$ về $$(0,x)$$ cho

$$
\mathbb E[Y\mid X]=\frac X2,\qquad
\operatorname{Var}(Y\mid X)=\frac{X^2}{12}.
$$

Các mômen biên là $$\mathbb E[X]=\int_0^1 2x^2\,dx=2/3$$ và $$\mathbb E[X^2]=\int_0^1 2x^3\,dx=1/2$$, tạo ra $$\operatorname{Var}(X)=1/18$$. Tổng dự kiến là $$\mathbb E[Y]=1/3$$. Sự phân hủy biến thể cho

$$
\operatorname{Var}(Y)
=\frac{\mathbb E[X^2]}{12}+\frac{\operatorname{Var}(X)}4
=\frac1{24}+\frac1{72}
=\frac1{18}.
$$

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
