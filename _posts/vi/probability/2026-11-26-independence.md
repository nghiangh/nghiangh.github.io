---
title: "Tính độc lập"
slug: independence
topics: [probability]
order: 88
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Biết kết quả của một lần tung đồng xu cân đối không làm thay đổi xác suất xuất hiện mặt ngửa ở một lần tung độc lập khác. Ngược lại, khi rút một lá bài và giữ lá đó ngoài bộ bài, thành phần của bộ bài thay đổi trước lần rút tiếp theo. Tính độc lập diễn đạt chính xác sự khác biệt này bằng quy tắc nhân xác suất. Trong toàn bài, $$(\Omega,\mathcal F,\mathbb P)$$ là một không gian xác suất (probability space).

## Tính độc lập (independence) của các biến cố (event) {#independence-of-events}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính độc lập của hai biến cố)</p>

Các biến cố $$A,B\in\mathcal F$$ là độc lập nếu

$$
\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B).
$$

</div>

Nếu $$\mathbb P(B)>0$$, chia danh tính này bằng $$\mathbb P(B)$$ cho thấy sự độc lập tương đương với $$\mathbb P(A\mid B)=\mathbb P(A)$$. Các vai trò có thể được trao đổi khi $$\mathbb P(A)>0$$. Định nghĩa sản phẩm cũng áp dụng cho các biến cố có xác suất không.

Các biến cố có xác suất bằng không liên quan với xác suất tích cực phụ thuộc. Sự giao nhau của chúng có xác suất bằng không, trong khi sản phẩm của xác suất của chúng là tích cực. Ngược lại, độc lập tương thích với sự chồng chéo: các biến cố độc lập có xác suất tích cực có giao của xác suất tích cực.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Phần bù và các biến cố có xác suất bằng không hoặc một)</p>

Nếu $$A$$ và $$B$$ là độc lập, thì $$A^c$$ và $$B$$, $$A$$ và $$B^c$$, và $$A^c$$ và $$B^c$$ là độc lập. Nếu $$\mathbb P(A)\in\{0,1\}$$, thì $$A$$ là độc lập với mọi sự kiện. Một sự kiện độc lập với chính nó khi xác suất của nó là 0 hoặc 1.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự phân hủy không hợp nhất của $$B$$ thành $$A\cap B$$ và $$A^c\cap B$$ cho ra

$$
\mathbb P(A^c\cap B)=\mathbb P(B)-\mathbb P(A\cap B)
=(1-\mathbb P(A))\mathbb P(B)=\mathbb P(A^c)\mathbb P(B).
$$

Việc trao đổi vai trò của các biến cố cho thấy khẳng định cho $$A$$ và $$B^c$$. Việc áp dụng cùng một lập luận cho một trong những cặp này mang lại sự độc lập của cả hai bổ sung.

Nếu $$\mathbb P(A)=0$$, cả hai bên của quy tắc sản phẩm biến mất cho bất kỳ $$B$$. Nếu $$\mathbb P(A)=1$$, thì $$A^c$$ có xác suất bằng không, vì vậy $$\mathbb P(A\cap B)=\mathbb P(B)$$. Cuối cùng, việc lấy $$B=A$$ làm cho bản sắc độc lập $$\mathbb P(A)=\mathbb P(A)^2$$, với các giải pháp duy nhất trong $$[0,1]$$ là không và một.

</details>

### Tính độc lập từng đôi và tính độc lập đồng thời {#pairwise-and-mutual-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính độc lập của một họ biến cố)</p>

Một họ chỉ mục $$(A_i)_{i\in I}$$ là **độc lập đồng thời** (mutually independent) nếu cho mỗi khác rỗng hữu hạn $$J\subseteq I$$,

$$
\mathbb P\!\left(\bigcap_{j\in J}A_j\right)
=\prod_{j\in J}\mathbb P(A_j).
$$

Nó là **độc lập đôi** (pairwise independent) nếu danh tính này duy trì bất cứ khi nào $$J$$ có chính xác hai chỉ số khác nhau.

</div>

Đối với ba sự kiện, độc lập đồng thời đòi hỏi ba cặp danh tính và danh tính ba. Nói chung hơn, đối với $$n$$ sự kiện có $$2^n-n-1$$ danh tính liên quan đến ít nhất hai chỉ số khác nhau. Điều này tính các điều kiện trong định nghĩa sau khi loại bỏ giao của họ rỗng và các trường hợp đơn.

<details class="math-proof" markdown="block">
<summary>Phản ứng ví dụ · Tự độc lập từng đôi và một phần ba phụ thuộc</summary>

Hãy lấy hai phần độc lập. Cho $$A$$ là sự kiện mà bit đầu tiên là một, $$B$$ là sự kiện mà bit thứ hai là một, và $$C$$ là sự kiện mà các bit đồng ý. Mỗi sự kiện có khả năng $$1/2$$. Mỗi cặp có xác suất giao cắt $$1/4$$, vì vậy các biến cố là độc lập đôi. Tuy nhiên, $$A\cap B\cap C$$ xảy ra tại kết quả $$(1,1)$$ và có khả năng $$1/4$$, trong khi $$\mathbb P(A)\mathbb P(B)\mathbb P(C)=1/8$$. Do đó, ba là phụ thuộc.

</details>

Việc kiểm tra chỉ là giao đầy đủ cũng loại trừ các điều kiện. Ví dụ, trong tám kết quả tương đương có thể lấy $$A=\{1,2,3,4\}$$, $$B=\{1,2,3,5\}$$ và $$C=\{1,4,6,7\}$$. Sự giao đầy đủ có xác suất $$1/8$$, bằng với nhân của ba xác suất biên, nhưng $$\mathbb P(A\cap B)=3/8$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Lấy phần bù của các phần tử trong một họ độc lập)</p>

Giả sử $$(A_i)_{i\in I}$$ là độc lập, và cho mỗi $$i$$ để $$B_i$$ là hoặc $$A_i$$ hoặc $$A_i^c$$. Vậy $$(B_i)_{i\in I}$$ là độc lập. Đặc biệt, đối với rất nhiều sự kiện độc lập,

$$
\mathbb P\!\left(\bigcup_{i=1}^n A_i\right)
=1-\prod_{i=1}^n(1-\mathbb P(A_i)).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Nó đủ để làm việc với bất kỳ họ con hữu hạn. Hãy xem xét thay thế $$A_k$$ bằng $$A_k^c$$. Đối với một tập hợp hữu hạn của các chỉ số khác $$J$$, hãy đặt $$D=\bigcap_{j\in J} A_j$$, cho phép $$D=\Omega$$ khi $$J$$ trống. Theo độc lập, $$\mathbb P(D\cap A_k)=\mathbb P(D)\mathbb P(A_k)$$. Khi trừ khỏi $$\mathbb P(D)$$ sẽ là $$\mathbb P(D\cap A_k^c)=\mathbb P(D)\mathbb P(A_k^c)$$. Tất cả các sản phẩm bỏ qua $$k$$ đều không thay đổi, vì vậy việc thay thế vẫn giữ được sự độc lập. Lặp lại cho mỗi thành viên bổ sung của họ con hữu hạn.

Theo định luật De Morgan, sự kiện không xảy ra bất kỳ $$A_1,\ldots,A_n$$ nào là giao của các bổ sung của chúng. Thi suất của nó là sản phẩm của các xác suất bổ sung của chúng bởi kết quả đầu tiên. Giảm từ một tạo ra công thức hợp.

</details>

## Các $$\sigma-\text{algebra}$$ độc lập {#independent-sigma-algebras}

Một đại số $$\sigma$$ đại diện cho một tập hợp các biến cố có thể quan sát được. Sự độc lập của hai bộ sưu tập như vậy có nghĩa là mỗi sự kiện từ một vượt qua thử nghiệm sản phẩm với mọi sự kiện từ người khác.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính độc lập của các \(\sigma-\text{algebra}\))</p>

Một họ $$(\mathcal G_i)_{i\in I}$$ của các đại số sub-$$\sigma$$ của $$\mathcal F$$ là độc lập nếu

$$
\mathbb P\!\left(\bigcap_{j\in J} B_j\right)=\prod_{j\in J}\mathbb P(B_j)
$$

cho mỗi khác rỗng hữu hạn $$J\subseteq I$$ và mỗi lựa chọn của $$B_j\in\mathcal G_j$$ cho $$j\in J$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Kiểm tra tính độc lập trên các hệ sinh)</p>

Đối với mỗi $$i\in I$$, hãy cho $$\mathcal P_i$$ là một hệ thống $$\pi$$ chứa $$\Omega$$ và tạo ra $$\mathcal G_i$$. Nếu đẳng thức tích là đúng cho tất cả các lựa chọn hữu hạn với $$B_j\in\mathcal P_j$$, sau đó là $$\sigma-\text{algebra}$$ $$\mathcal G_i$$ là độc lập.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xây dựng một số chỉ số hữu hạn. Giữ các biến cố được chọn ở tất cả trừ một phối hợp đều ổn định, và để $$D$$ biểu thị giao của chúng. Trong phối hợp tự do, so sánh các biện pháp hữu hạn $$B\mapsto\mathbb P(B\cap D)$$ và $$B\mapsto \mathbb P(B)\prod_{j\ne i}\mathbb P(B_j)$$. Trên hệ thống sản xuất ở phối hợp đó, bình đẳng chính xác là giả định sản phẩm. Sự bình đẳng này cũng giữ ở $$\Omega$$, do đó các biện pháp có khối lượng tổng tương đương. [$$\pi$$ – $$\lambda$$ lập luận độc đáo]({{ '/vi/writing/probability/positive-measure/#λ-systems' | relative_url }}) mở rộng sự bình đẳng đến các tạo ra $$\sigma-\text{algebra}$$.

Bây giờ giữ sự kiện đầu tiên được cố định ở bất kỳ giá trị nào trong đại số $$\sigma$$ đầy đủ của nó trong khi mở rộng các điều phối tiếp theo. Sự bình đẳng trên hệ thống sản xuất tiếp theo đến từ việc mở rộng đã được chứng minh. Lặp lại hoạt động này trên các phối hợp vô số cho phép xác định các lựa chọn tùy tiện từ các đại số $$\sigma$$.

</details>

Đối với sự kiện $$A_i$$, bộ sưu tập $$\{\Omega,A_i\}$$ là hệ thống tạo ra $$\pi$$ cho $$\sigma(A_i)$$. Do đó, sự độc lập đồng thời của các biến cố tương đương với sự độc lập của các đại số $$\sigma$$ được tạo ra.

### Gộp các nguồn thông tin độc lập {#grouping-independent-information}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính độc lập của các khối rời nhau)</p>

Hãy để $$(\mathcal G_i)_{i\in I}$$ độc lập và để $$(I_k)_{k\in K}$$ là cặp đôi phân phối các tập con của $$I$$. Sau đó khối $$\sigma-\text{algebra}$$ $$\mathcal H_k=\sigma(\bigcup_{i\in I_k}\mathcal G_i)$$ là độc lập.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trong mỗi khối, các giao hữu hạn của các biến cố từ các lập trình $$\sigma$$ của nó, bao gồm cả giao cắt trống $$\Omega$$, tạo ra một hệ thống tạo ra $$\pi$$. Bất kỳ điều phối lặp lại nào trong một giao có thể được hợp nhất bởi vì đại số $$\sigma$$ của nó bị đóng bên dưới giao. Chọn một sự kiện như vậy từ mỗi khối vô số cho ra một giao liên quan đến các phối hợp khác nhau trên các khối. Sự độc lập của $$\mathcal G_i$$ gốc nhân tố khả năng của nó vào xác suất phối hợp. Việc tính toán trong mỗi khối xác định sản phẩm này với sản phẩm của xác suất sự kiện khối. Các hệ thống sản xuất hiện cung cấp độc lập của $$\mathcal H_k$$.

</details>

## Tính độc lập của các biến ngẫu nhiên (random variable) {#independence-of-random-variables}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Các biến ngẫu nhiên độc lập)</p>

Cho $$X_i:\Omega\to S_i$$ là đo bằng $$(S_i,\mathcal S_i)$$. Gia đình $$(X_i)_{i\in I}$$ là độc lập nếu $$\sigma-\text{algebra}$$ $$\sigma(X_i)$$ là độc lập. Tương đương, đối với mỗi khác rỗng hữu hạn $$J\subseteq I$$ và mỗi lựa chọn của $$B_j\in\mathcal S_j$$,

$$
\mathbb P\!\left(\bigcap_{j\in J}\{X_j\in B_j\}\right)
=\prod_{j\in J}\mathbb P(X_j\in B_j).
$$

</div>

Đặc biệt, sự độc lập của các biến cố $$A_i$$ chính xác là sự độc lập của các biến chỉ số $$\mathbf 1_{A_i}$$ của chúng, vì chúng tạo ra các đại số $$\sigma$$ tương tự. Một biến đổi có thể đo được áp dụng cho mỗi biến độc lập riêng biệt duy trì sự độc lập: mọi sự kiện trong biểu mẫu $$\{g_i(X_i)\in B_i\}$$ đã ở trong $$\sigma(X_i)$$. Nói chung hơn, các chức năng đo lường của các khối rời nhau của các biến độc lập là độc lập bởi định lý khối. Ví dụ, nếu $$X_1,X_2,X_3$$ là độc lập, thì $$X_1+X_2$$ và $$X_3^2$$ là độc lập.

### Phân phối tích (product distribution), hàm phân phối và mật độ {#product-laws-cdfs-and-densities}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính độc lập và phân phối tích)</p>

Các biến $$X_1,\ldots,X_n$$ độc lập nếu và chỉ khi phân phối đồng thời (joint distribution) của chúng bằng $$\mu_{X_1}\otimes\cdots\otimes\mu_{X_n}$$ trên số liệu $$\sigma$$. Đối với các phối hợp giá trị thực, điều này tương đương với tính toán CDF chung

$$
F_{X_1,\ldots,X_n}(x_1,\ldots,x_n)=\prod_{j=1}^n F_{X_j}(x_j)
\qquad\text{for all }(x_1,\ldots,x_n)\in\mathbb R^n.
$$

Khi phân phối đồng thời có mật độ đối với một sản phẩm của các biện pháp tham chiếu $$\sigma$$, độc lập tương đương với mật độ đó gần như ở mọi nơi đồng ý với sản phẩm của mật độ biên. Trong trường hợp riêng biệt, các yếu tố PMF chung ở mỗi tuple.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Trên một hình chữ nhật đo được, phân phối đồng thời cho khả năng giao tương ứng của các biến cố phối hợp. Phân phối tích cho phép sản phẩm của xác suất biên. Các hình chữ nhật tạo thành một hệ thống tạo ra $$\pi$$, vì vậy sự bình đẳng trên hình chữ nhật mang lại sự bình đẳng của hai độ đo xác suất (probability measure) trên số toán sản phẩm $$\sigma$$. Ngược lại, sự bình đẳng của các biện pháp có nghĩa là các đẳng thức tích trên tất cả các hình chữ nhật. Sử dụng toàn bộ không gian phối hợp cho một phối hợp bị bỏ qua phục hồi danh tính cho mỗi họ con.

Đối với các phối hợp giá trị thực, hình chữ nhật $$\prod_j(-\infty,x_j]$$ tạo ra một hệ thống $$\pi$$ tạo ra các tập hợp Borel của $$\mathbb R^n$$. Sự bình đẳng trên các hình chữ nhật này chính xác là tính nhân tố CDF, và một lần nữa xác định phân phối. Đối với mật độ, định lý của Tonelli cho thấy rằng sản phẩm của mật độ biên đại diện cho phân phối tích. Sự độc đáo của mật độ cho phép tiêu chí gần như ở mọi nơi. Đối với các phân phối phân biệt, lấy một hình chữ nhật bao gồm một điểm duy nhất trong mỗi tọa độ.

</details>

Đối với hai biến giá trị thực, phân phối tích cũng cho ra [tiêu chí phân phối có điều kiện cho sự độc lập]({{ '/vi/writing/probability/conditional-expectation/#total-probability-bayes-rule-and-independence' | relative_url }}): phân phối của $$Y$$ được đưa ra $$X=x$$ là phân phối biên (marginal distribution) của nó đối với gần như mỗi $$x$$ theo phân phối $$X$$. Thật vậy, hạt nhân liên tục $$K(x,\cdot)=\mu_Y$$ tái tạo phân phối đồng thời chính xác khi xác suất của tất cả các hình chữ nhật nhân.

### Kỳ vọng (expectation) và hiệp phương sai (covariance) {#expectations-and-covariance}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Hệ quả</span> (Phân tích kỳ vọng thành tích)</p>

Nếu $$X_1,\ldots,X_n$$ là độc lập và mỗi $$g_i(X_i)$$ là khả tích, thì sản phẩm của họ là khả tích và

$$
\mathbb E\!\left[\prod_{i=1}^n g_i(X_i)\right]
=\prod_{i=1}^n\mathbb E[g_i(X_i)].
$$

Đặc biệt, các biến khả tích vuông độc lập có tính đồng biến không. Đối với cặp tự do khả tích vuông $$X_1,\ldots,X_n$$, $$\operatorname{Var}(\sum_i X_i)=\sum_i\operatorname{Var}(X_i)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo định lý phân phối tích, kỳ vọng của sản phẩm tuyệt đối là phần chính của nó so với sản phẩm của các phân phối biên. Định lý của Tonelli đánh giá nó như là sản phẩm của các tích tích cực tuyệt đối, đó là hữu hạn. Các định lý của Fubini sau đó đánh giá tích có dấu như là sản phẩm của kỳ vọng. Đối với hai biến khả tích vuông, điều này đưa ra $$\mathbb E[XY]=\mathbb E[X]\mathbb E[Y]$$, do đó sự tương thích của chúng biến mất. Việc mở rộng sự khác biệt của một tổng để lại sự khác biệt cá nhân và các thuật ngữ sự khác biệt đôi, tất cả đều biến mất dưới sự độc lập đôi.

</details>

<details class="math-proof" markdown="block">
<summary>Trước ví dụ: Không có sự khác biệt với sự phụ thuộc</summary>

Để $$X\sim\operatorname{Unif}(-1,1)$$ và $$Y=X^2$$. Sự đối xứng cho ra $$\mathbb E[X]=\mathbb E[X^3]=0$$, tức là $$\operatorname{Cov}(X,Y)=0$$. Nhưng các biến cố $$\{\lvert X\rvert\le1/2\}$$ và $$\{Y\le1/4\}$$ trùng hợp và mỗi sự kiện có khả năng $$1/2$$. Do đó, sự giao nhau của chúng có khả năng $$1/2$$ thay vì sản phẩm $$1/4$$. Do đó $$X$$ và $$Y$$ phụ thuộc.

</details>

## Tính độc lập có điều kiện (conditional independence) {#conditional-independence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính độc lập có điều kiện)</p>

Với một sự kiện $$D$$ với $$\mathbb P(D)>0$$, một họ $$(A_i)_{i\in I}$$ là **độc lập theo điều kiện cho $$D$$** nếu nó độc lập theo độ đo xác suất $$\mathbb P(\cdot\mid D)$$. Vì vậy, cho mỗi khác rỗng hữu hạn $$J\subseteq I$$,

$$
\mathbb P\!\left(\bigcap_{j\in J}A_j\mid D\right)
=\prod_{j\in J}\mathbb P(A_j\mid D).
$$

Hai biến ngẫu nhiên là **độc lập theo điều kiện với một số toán $$\mathcal H$$ sub-$$\sigma$$** nếu cho mỗi cặp tập đo được (measurable set) $$A,B$$ trong không gian giá trị tương ứng của chúng,

$$
\mathbb P(X\in A,Y\in B\mid\mathcal H)
=\mathbb P(X\in A\mid\mathcal H)\mathbb P(Y\in B\mid\mathcal H)
\quad\text{almost surely}.
$$

Các xác suất có điều kiện (conditional probability) ở đây là kỳ vọng có điều kiện (conditional expectation) của các chỉ số. Điều kiện trên biến $$Z$$ nghĩa là điều kiện trên $$\sigma(Z)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Điều kiện có thể tạo ra sự phụ thuộc</summary>

Hãy lấy hai bit độc lập, và để $$D$$ là sự kiện chính xác một bit là một. Với $$D$$, kết quả $$(1,0)$$ và $$(0,1)$$ mỗi có xác suất điều kiện $$1/2$$. Mỗi bit riêng biệt vẫn có xác suất điều kiện $$1/2$$ là một, nhưng xác suất điều kiện rằng cả hai đều là một là không. Do đó, các bit phụ thuộc vào $$\mathbb P(\cdot\mid D)$$.

</details>

## Các phép thử lặp độc lập {#independent-repetitions}

Một chuỗi **IID** biến ngẫu nhiên là cả hai độc lập và phân phối giống nhau. Sự độc lập kiểm soát phân phối đồng thời, trong khi phân phối giống nhau nói rằng các phân phối biên đồng ý. Việc vẽ độc lập với một dân số cố định với sự thay thế cho ra một mô hình như vậy. Nếu không thay thế, ngay cả khi mỗi số rút đều có cùng một phân phối biên, kết quả có thể phụ thuộc. Ví dụ, với một hình cầu đỏ và một hình cầu xanh, cả hai trận đấu đều có màu sắc riêng biệt, nhưng một khi màu sắc đầu tiên được biết đến thì màu thứ hai được xác định.

### Các phép thử Bernoulli (Bernoulli trial) {#bernoulli-trials}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Thành công trong các thử nghiệm độc lập)</p>

Cho $$X_1,\ldots,X_n$$ là các biến Bernoulli độc lập với xác suất thành công chung $$0<p<1$$. Vậy $$S_n=\sum_{i=1}^n X_i$$ có phân phối nhị phân

$$
\mathbb P(S_n=k)=\binom nk p^k(1-p)^{n-k},
\qquad k=0,\ldots,n.
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Xây dựng một bộ chỉ số thử nghiệm $$k$$. Sự độc lập cho khả năng $$p^k(1-p)^{n-k}$$ chính xác những thử nghiệm thành công. Các bộ chỉ số thành công khác nhau tương ứng với các biến cố có xác suất bằng không liên quan. Có $$\binom nk$$ bộ như vậy, và tổng hợp xác suất của chúng cho ra công thức.

</details>

### Lặp lại phép thử cho đến khi biến cố xảy ra {#repeating-until-an-event-occurs}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Mệnh đề</span> (Kết quả được chấp nhận đầu tiên)</p>

Cho $$X_1,X_2,\ldots$$ là một bộ IID với phân phối đồng thời $$\mu$$, và hãy để $$D$$ là một tập hợp đo được với $$\mu(D)>0$$. Nếu $$T=\inf\{n\ge1:X_n\in D\}$$, thì $$T$$ hầu chắc chắn là hữu hạn, và giá trị được chấp nhận $$X_T$$ có phân phối $$\mu(\cdot\mid D)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tự do là $$\mathbb P(T>n)=(1-\mu(D))^n\to0$$. Đối với bất kỳ bộ đo $$A$$ nào, sự kiện $$\{T=n,X_T\in A\}$$ bao gồm $$n-1$$ quan sát bên ngoài $$D$$ tiếp theo là một trong $$A\cap D$$, với xác suất $$(1-\mu(D))^{n-1}\mu(A\cap D)$$. Thêm những xác suất rời nhau trên $$n\ge1$$ cho ra $$\mathbb P(X_T\in A)=\mu(A\cap D)/\mu(D)$$ bởi chuỗi hình học.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
