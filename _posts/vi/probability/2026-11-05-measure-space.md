---
title: "Nền tảng – Không gian độ đo"
slug: measure-space
topics: [probability]
order: 40
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong bài [Không gian đo được]{{ '/vi/writing/probability/measurable-space/' | relative_url }}, cặp $$(E,\mathcal F)$$ xác định những tập hợp có thể xem là biến cố. Một **độ đo** gán cho mỗi tập đó một giá trị biểu thị độ lớn. Tùy mô hình, giá trị này có thể là số phần tử, độ dài hoặc xác suất. Điều kiện then chốt là tính cộng đếm được khi chia một tập thành các phần đôi một rời nhau.

Trong toàn bài, đặt $$\mathbb N=\{1,2,\ldots\}$$. Mọi phần bù được lấy theo không gian nền $$E$$, và $$[0,\infty]$$ bao gồm $$+\infty$$. Tổng của một chuỗi số không âm là supremum của các tổng riêng hữu hạn và có thể bằng $$+\infty$$.

## Độ đo dương {#positive-measures}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo dương và không gian độ đo)</p>

Cho $$(E,\mathcal F)$$ là một không gian đo được. Một **độ đo dương** là một hàm $$\mu:\mathcal F\to[0,\infty]$$ thỏa mãn hai tiên đề sau.

1. **Tập rỗng.** $$\mu(\varnothing)=0$$.
2. **Tính cộng đếm được.** Với mỗi dãy $$(A_n)_{n\ge1}$$ gồm các tập đôi một rời nhau trong $$\mathcal F$$, ta có

   $$
   \mu\left(\bigcup_{n=1}^{\infty}A_n\right)
   =\sum_{n=1}^{\infty}\mu(A_n).
   $$

Bộ ba $$(E,\mathcal F,\mu)$$ được gọi là **không gian độ đo**.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo hữu hạn và độ đo xác suất)</p>

Độ đo được gọi là **hữu hạn** nếu $$\mu(E)<\infty$$. **Độ đo xác suất** là độ đo $$\mathbb P$$ thỏa mãn $$\mathbb P(E)=1$$. Bộ ba $$(E,\mathcal F,\mathbb P)$$ được gọi là **không gian xác suất**.

</div>

Khi gieo một con xúc xắc, lấy $$E=\{1,\ldots,6\}$$ và $$\mathcal F=\mathcal P(E)$$. Độ đo đếm gán cho biến cố $$\{2,4,6\}$$ giá trị $$3$$. Với xúc xắc cân đối, độ đo xác suất gán cho cùng biến cố đó giá trị $$3/6=1/2$$. Hai độ đo có cùng họ tập đo được nhưng gán các giá trị khác nhau cho chúng.

## Các tính chất cơ bản của độ đo {#basic-properties-of-a-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính cộng hữu hạn, sự phân rã và tính đơn điệu)</p>

Cho $$(E,\mathcal F,\mu)$$ là không gian đo.

1. **Tính cộng hữu hạn.** Nếu $$A_1,\ldots,A_m\in\mathcal F$$ là đôi rời nhau, thì $$\mu(\bigcup_{i=1}^m A_i)=\sum_{i=1}^m\mu(A_i)$$.
2. **Sự phân rã.** Đối với $$A,B\in\mathcal F$$, $$\mu(B)=\mu(A\cap B)+\mu(B\setminus A)$$.
3. **Tính đơn điệu.** Nếu là $$A\subseteq B$$, thì là $$\mu(B)=\mu(A)+\mu(B\setminus A)$$ và $$\mu(A)\le\mu(B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Thêm các tập rỗng sau $$A_m$$. Lấy tính toán tính phụ vào chuỗi kết quả. Các điều khoản phụ gia có kích thước bằng không, để lại tổng số hữu hạn.

Mỗi điểm của $$B$$ hoặc thuộc về $$A$$ hoặc nằm bên ngoài $$A$$. Do đó $$B=(A\cap B)\cup(B\setminus A)$$, và hai bộ là tách rời và đo được. Lấy thêm hữu hạn.

Nếu là $$A\subseteq B$$, thì là $$A\cap B=A$$. Thay thế bằng công thức phân hủy rời nhau và sử dụng $$\mu(B\setminus A)\ge0$$. Nguyên lý cũng hoạt động nếu $$\mu(B)=\infty$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Quy tắc lấy hiệu và phần bù)</p>

Nếu $$A,B\in\mathcal F$$ và $$\mu(B)<\infty$$, thì

$$
\mu(B\setminus A)=\mu(B)-\mu(A\cap B).
$$

Nếu cũng là $$A\subseteq B$$, đây sẽ là $$\mu(B\setminus A)=\mu(B)-\mu(A)$$. Đối với một độ đo hữu hạn, lấy $$B=E$$ sẽ mang lại $$\mu(A^c)=\mu(E)-\mu(A)$$. Đối với một phép đo xác suất, $$\mathbb P(A^c)=1-\mathbb P(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Monotonicity đưa ra $$\mu(A\cap B)\le\mu(B)<\infty$$. Do đó, ta có thể trừ $$\mu(A\cap B)$$ từ danh tính phân hủy bằng cách sử dụng toán học thực thông thường. Đối với các biện pháp vô hạn, hình thức phụ gia vẫn còn hợp lệ ngay cả trong trường hợp sự khác biệt là $$\infty-\infty$$, không xác định.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính dưới cộng đếm được)</p>

Đối với bất kỳ chuỗi $$(A_n)_{n\ge1}$$ của tập đo được,

$$
\mu\left(\bigcup_{n=1}^{\infty}A_n\right)
\le \sum_{n=1}^{\infty}\mu(A_n).
$$

Đối với các phép đo xác suất, đây là **hợp**, còn được gọi là **Sự bất đẳng thức của Boole**.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus\bigcup_{k<n}A_k$$ cho $$n\ge2$$. Các bộ $$D_n$$ đo được và tách đôi. Một điểm trong hợp thuộc về $$D_n$$ ở chỉ số đầu tiên nơi nó thuộc về $$A_n$$, do đó hai chuỗi có cùng một hợp. Kể từ $$D_n\subseteq A_n$$, tính đơn vị cho ra $$\mu(D_n)\le\mu(A_n)$$. Số lượng phụ gia hiện nay cho

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(D_n)\le\sum_n\mu(A_n).
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nguyên lý bao hàm–loại trừ)</p>

Nếu $$A_1,\ldots,A_m\in\mathcal F$$ và mỗi $$\mu(A_i)$$ là hữu hạn, thì

$$
\mu\left(\bigcup_{i=1}^m A_i\right)
=\sum_{\varnothing\ne J\subseteq\{1,\ldots,m\}}
(-1)^{\lvert J\rvert-1}\mu\left(\bigcap_{j\in J}A_j\right).
$$

Đối với hai bộ, đây là $$\mu(A\cup B)=\mu(A)+\mu(B)-\mu(A\cap B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Công thức hai tập hợp bắt nguồn từ phân chia rời nhau $$A\cup B=A\cup(B\setminus A)$$ và quy tắc khác biệt cho $$B\setminus A$$. Các giả thuyết đo lường hữu hạn làm cho tất cả các thuật ngữ hữu hạn.

Giả sử công thức có thể xác định cho $$m$$ bộ và xác định $$U=\bigcup_{i=1}^m A_i$$. Subadditivity là $$\mu(U)<\infty$$, vì vậy công thức hai set cho

$$
\mu(U\cup A_{m+1})=\mu(U)+\mu(A_{m+1})-\mu(U\cap A_{m+1}).
$$

Thúc $$\mu(U)$$ bằng giả thuyết induction. Ngoài ra, $$U\cap A_{m+1}=\bigcup_{i=1}^{m}(A_i\cap A_{m+1})$$, và tất cả các tập hợp trong hợp này có thước hữu hạn. Sự mở rộng tương tự được áp dụng cho hợp này đưa ra các giao liên quan đến $$A_{m+1}$$ và ít nhất một tập hợp khác. Vì sự mở rộng này được trừ đi, một giao cắt $$k$$ của các tập hợp cũ cùng với $$A_{m+1}$$ có hệ số $$-(-1)^{k-1}=(-1)^k$$. Thuật ngữ đơn $$\mu(A_{m+1})$$ có hệ số $$1$$. Do đó, tất cả các thuật ngữ có hệ số cần thiết cho bộ $$m+1$$.

</details>

### Tính liên tục theo giới hạn tập hợp đơn điệu {#continuity-under-monotone-set-limits}

Hãy viết $$A_n\uparrow A$$ nếu là $$A_n\subseteq A_{n+1}$$ cho mỗi $$n$$ và $$\bigcup_n A_n=A$$. Hãy viết $$A_n\downarrow A$$ nếu là $$A_{n+1}\subseteq A_n$$ cho mỗi $$n$$ và $$\bigcap_n A_n=A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục từ dưới và từ trên)</p>

Đối với bộ đo $$A_n$$,

$$
\begin{aligned}
A_n\uparrow A
&\quad\Longrightarrow\quad \mu(A_n)\uparrow\mu(A),\\
A_n\downarrow A,\ \mu(A_1)<\infty
&\quad\Longrightarrow\quad \mu(A_n)\downarrow\mu(A).
\end{aligned}
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử là $$A_n\uparrow A$$. Bộ $$A_0=\varnothing$$ và $$D_n=A_n\setminus A_{n-1}$$. Các $$D_n$$ là cặp rời nhau, và sự hợp nhất của họ là $$A$$. $$m$$ người đầu tiên trong số họ có hợp $$A_m$$. Vì vậy

$$
\mu(A)=\sum_{n=1}^\infty\mu(D_n)
=\lim_{m\to\infty}\sum_{n=1}^m\mu(D_n)
=\lim_{m\to\infty}\mu(A_m).
$$

Nguyên lý này không sử dụng trừ và vẫn còn hợp lệ khi giới hạn là vô hạn.

Bây giờ giả sử là $$A_n\downarrow A$$. Để $$B_n=A_1\setminus A_n$$ Rồi $$B_n\uparrow A_1\setminus A$$. Theo tính liên tục từ dưới, $$\mu(B_n)\to\mu(A_1\setminus A)$$. Kể từ $$\mu(A_1)<\infty$$, quy tắc khác biệt cho ra $$\mu(A_n)=\mu(A_1)-\mu(B_n)$$ và $$\mu(A)=\mu(A_1)-\mu(A_1\setminus A)$$. Việc đặt ra giới hạn chứng minh kết quả. Bằng tính đơn giản, nó đủ là khoảng $$A_k$$ có thước hữu hạn, vì chuỗi từ $$A_k$$ trở đi có cùng một giao cắt và cùng một giới hạn của các biện pháp.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ứng: Tiếp tục từ trên với các biện pháp vô hạn</summary>

Đối với độ đo đếm trên $$\mathbb N$$, hãy cho $$A_n=\{n,n+1,\ldots\}$$. Các tập hợp giảm xuống còn tập hợp trống vì mỗi số nguyên được loại trừ khi $$n$$ vượt quá nó. Tuy nhiên, mỗi $$A_n$$ có một thước đo vô hạn. Do đó $$\mu(\bigcap_n A_n)=0$$ trong khi $$\lim_n\mu(A_n)=\infty$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tính cộng khi các phần giao có độ đo không)</p>

Nếu $$A_n\in\mathcal F$$ và $$\mu(A_m\cap A_n)=0$$ bất cứ khi nào $$m\ne n$$, thì

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(A_n).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tắt nối chuỗi như trong phụ gia tính toán. Đối với mỗi $$n$$, phần $$A_n\setminus D_n$$ được loại bỏ là một hợp hữu hạn của các giao cắt không $$A_n\cap A_k$$ cho $$k<n$$. Mức đo của nó là 0 bằng tính phụ gia. Sử dụng tính phụ gia hữu hạn cho $$A_n=D_n\cup(A_n\setminus D_n)$$ sẽ đưa ra $$\mu(A_n)=\mu(D_n)$$, ngay cả khi giá trị chung là vô hạn. $$D_n$$ rời nhau và có cùng hợp với $$A_n$$, vì vậy tính thêm tính toán cho ra công thức.

</details>

## Tính sigma-hữu hạn và nguyên tử {#sigma-finiteness-and-atoms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (\(\sigma\) - biện pháp hữu hạn)</p>

Một độ đo $$\mu$$ trên $$(E,\mathcal F)$$ là **$$\sigma$$ kết thúc** nếu có các bộ đo $$E_n$$ với

$$
E=\bigcup_{n=1}^{\infty}E_n,
\qquad
\mu(E_n)<\infty\quad\text{for every }n.
$$

Một độ đo hữu hạn là $$\sigma$$-finite bằng cách lấy $$E_n=E$$. Đo lường đếm trên $$\mathbb N$$ là $$\sigma$$ kết thúc bởi vì các đơn vị hình thành một lớp phủ đếm được và mỗi người có đo $$1$$, trong khi toàn bộ không gian có đo vô hạn.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phủ bằng dãy tăng hoặc bằng các tập rời nhau có độ đo hữu hạn)</p>

Một không gian $$\sigma$$ hữu hạn cho phép cả một lớp phủ $$B_n\uparrow E$$ tăng lên và một lớp phủ $$(D_n)_{n\ge1}$$ tách đôi, với mỗi $$B_n$$ và $$D_n$$ của thước đo hữu hạn. Cả hai loại lớp phủ đều có nghĩa là $$\sigma$$ hoàn thành.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với một lớp phủ đếm được bởi tập đo được hữu hạn $$E_n$$, xác định $$B_n=\bigcup_{k=1}^n E_k$$. Dòng tăng lên $$E$$, và $$\mu(B_n)\le\sum_{k=1}^n\mu(E_k)<\infty$$. Sau đó lấy $$D_1=B_1$$ và $$D_n=B_n\setminus B_{n-1}$$ cho $$n\ge2$$. Chúng tách đôi và bao gồm $$E$$. Kể từ $$D_n\subseteq B_n$$, mỗi người đều có thước đo hữu hạn. Cả hai gia đình được xây dựng đều đáp ứng định nghĩa ban đầu.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Nguyên tử)</p>

Một bộ đo $$A$$ là **Atom** nếu $$\mu(A)>0$$ và mỗi phân chia đo được của $$A$$ có một phần của phép đo bằng không.

$$
\forall B\in\mathcal F,\quad
B\subseteq A\ \Longrightarrow\
\bigl(\mu(B)=0\ \lor\ \mu(A\setminus B)=0\bigr).
$$

Đối với một nguyên tử đo lường hữu hạn, điều này tương đương với điều kiện $$\mu(B)\in\{0,\mu(A)\}$$ cho mỗi $$B\subseteq A$$ đo được, theo quy tắc khác biệt. Sự xây dựng chia làm cho một quy ước cũng áp dụng cho các tập hợp đo lường vô hạn. Một thước đo là **Không có nguyên tử** nếu nó không có nguyên tử.

</div>

Một đơn vị đo được là một nguyên tử chính xác khi đo của nó tích cực. Các nguyên tử cũng có thể chứa một số điểm. Nếu kết quả duy nhất được ghi nhận của hai cú ném là số đầu, sự kiện $$\{HT,TH\}$$ là một tế bào đo lường đơn. Với các cú ném công bằng nó có thước $$1/2$$, và các tập con đo được duy nhất trong quan sát $$\sigma$$-tự do và tập rỗng. Do đó, nó là một nguyên tử.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Một nguyên tử đo lường vô hạn ngăn chặn sự hoàn thiện của \(\sigma\))</p>

Nếu không gian đo chứa một nguyên tử đo vô hạn, thì đo không phải là $$\sigma$$-sự hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$A$$ là một nguyên tử với $$\mu(A)=\infty$$ và $$E=\bigcup_n E_n$$ với $$\mu(E_n)<\infty$$. Mỗi $$A\cap E_n$$ có thước đo hữu hạn. Nếu một trong những giao này có thước tích cực, điều kiện nguyên tử sẽ buộc $$\mu(A\setminus E_n)=0$$. Additivity sau đó sẽ đưa ra $$\mu(A)=\mu(A\cap E_n)<\infty$$, một mâu thuẫn. Do đó tất cả các giao đều có kích thước bằng không. Chúng bao gồm $$A$$, vì vậy sự phụ gia sẽ cho $$\mu(A)=0$$, một lần nữa là một mâu thuẫn.

</details>

## Xây dựng độ đo {#constructing-measures}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giới hạn và quy mô)</p>

Nếu $$R\in\mathcal F$$, thì $$\mu_R(B)=\mu(B)$$ cho $$B\in\mathcal F_R$$ xác định một độ đo trên không gian dấu vết $$(R,\mathcal F_R)$$. Các biện pháp hữu hạn và $$\sigma$$-finite giữ lại các tính chất này theo giới hạn này. Đối với $$c>0$$, hàm $$(c\mu)(A)=c\,\mu(A)$$ cũng là một thước đo, và nó là hữu hạn hoặc $$\sigma$$- hữu hạn chính xác khi $$\mu$$ có thuộc tính tương ứng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$R$$ đo được, mỗi bộ dấu vết là một yếu tố của $$\mathcal F$$. Do đó $$\mu_R$$ được định nghĩa rõ ràng, và tính thêm có thể được tính theo bằng cách áp dụng số $$\mu$$ cho cùng một bộ rời nhau trong $$R$$. Nếu $$\mu$$ là hữu hạn, $$\mu_R(R)\le\mu(E)<\infty$$. Nếu $$E=\bigcup_n E_n$$ với $$\mu(E_n)<\infty$$, thì bộ $$R\cap E_n$$ bao gồm $$R$$ và có đo lường hữu hạn bằng tính đơn vị.

Scaling đưa ra số 0 trên tập rỗng và đi lại với tổng hợp các thuật ngữ không âm. Đối với $$c>0$$, một tập hợp có mức đo $$c\mu$$ hữu hạn chính xác khi nó có mức đo $$\mu$$ hữu hạn. Điều này chứng minh cả hai tuyên bố về sự hữu hạn.

</details>

Một hạn chế cho một số đại số nhỏ hơn $$\sigma$$ trên **cùng một bộ** cũng xác định một thước đo. Sự phân biệt là quan trọng đối với sự hoàn thành của $$\sigma$$. Tỷ lệ đếm trên $$\mathbb N$$ là $$\sigma$$ kết thúc trên $$\mathcal P(\mathbb N)$$. Trên số $$\sigma$$ nhỏ hơn là $$\{\varnothing,\mathbb N\}$$, bộ chỉ có một số đo hữu hạn là $$\varnothing$$, vì vậy phép đo bị hạn chế không phải là $$\sigma$$.

Nếu $$0<\mu(R)<\infty$$, hạn chế sau là chuẩn hóa cung cấp một thước đo xác suất trên $$R$$. Giá trị của nó tại $$R\cap A$$ là $$\mu(R\cap A)/\mu(R)$$. Trong không gian xác suất đây là xác suất thông thường của $$A$$ tùy thuộc vào một sự kiện $$R$$ xác suất tích cực.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tổng số các biện pháp)</p>

Nếu $$(\mu_k)$$ là một họ đo lường hữu hạn hoặc vô hạn trong cùng một không gian độ đo, thì

$$
\nu(A)=\sum_k\mu_k(A),\qquad A\in\mathcal F,
$$

là một độ đo. Một số lượng hữu hạn của các biện pháp hữu hạn là hữu hạn, và một số lượng hữu hạn của $$\sigma$$ - hữu hạn là $$\sigma$$ - hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tổng biến mất ở $$\varnothing$$. Đối với bộ phận tách đôi đo được $$A_j$$,

$$
\nu\left(\bigcup_j A_j\right)
=\sum_k\sum_j\mu_k(A_j)
=\sum_j\sum_k\mu_k(A_j)
=\sum_j\nu(A_j).
$$

Hai thứ tự tổng hợp đồng thuận bởi vì mỗi thuật ngữ là không âm. Cả hai tổng lặp lại là tối cao của tổng trên hình chữ nhật hữu hạn của các chỉ số.

Nếu có vô số số kết thúc và mỗi $$\mu_k(E)$$ là hữu hạn, tổng số của chúng là hữu hạn.

Giả sử có $$m$$ số tổng hợp và tất cả đều là $$\sigma$$ kết thúc. Đối với mỗi $$k$$, chọn một bảo hiểm tăng $$E_{k,n}\uparrow E$$ với $$\mu_k(E_{k,n})<\infty$$. Đặt $$B_n=\bigcap_{k=1}^m E_{k,n}$$. Đối với mỗi $$x\in E$$, lấy chỉ số lớn nhất trong số nhiều chỉ số hữu hạn mà $$x$$ vào các trang bìa. Sau đó là $$x\in B_n$$ ở chỉ số đó và tất cả các chỉ số sau đó. Do đó $$B_n\uparrow E$$ và $$\nu(B_n)\le\sum_{k=1}^m\mu_k(E_{k,n})<\infty$$.

</details>

<details class="math-proof" markdown="block">
<summary>Trước ví dụ: Một số lượng có thể tính toán các biện pháp hữu hạn</summary>

Hãy để $$E=\{a\}$$ và để mỗi $$\mu_k$$ cho khối lượng $$1$$ đến $$a$$. Mỗi lệnh gọi là hữu hạn. Tổng cộng chỉ định $$\nu(\{a\})=\infty$$, do đó, tập đo được hữu hạn duy nhất là trống. Do đó, tổng số không phải là $$\sigma$$-finite.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Động thái đẩy mạnh)</p>

Cho $$(E,\mathcal F,\mu)$$ là không gian đo và $$f:(E,\mathcal F)\to(S,\mathcal G)$$ có thể đo. **đẩy về phía trước** của $$\mu$$ dưới $$f$$ là

$$
(f_*\mu)(B)=\mu\bigl(f^{-1}(B)\bigr),\qquad B\in\mathcal G.
$$

Đối với một thước đo xác suất $$\mathbb P$$ và biến ngẫu nhiên $$X$$, đẩy về phía trước $$X_*\mathbb P$$ là **phân phối** của $$X$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nhấn về phía trước bảo tồn khối lượng tổng thể)</p>

Tăng tiến là một độ đo trên $$(S,\mathcal G)$$ và đáp ứng $$(f_*\mu)(S)=\mu(E)$$. Đặc biệt, nó giữ lại tính hữu hạn và gửi một thước đo xác suất cho một thước đo xác suất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự đo lường của $$f$$ đảm bảo rằng mỗi hình ảnh ngược trong công thức là trong $$\mathcal F$$. Hình ngược của $$\varnothing$$ là $$\varnothing$$. Nếu $$B_n$$ rời nhau đôi, hình ảnh ngược của chúng rời nhau đôi và hình ảnh ngược của sự hợp nhất của chúng là sự hợp nhất của các hình ảnh ngược của chúng. Do đó, tính thêm đáng kể của $$\mu$$ cho phép tính thêm đáng kể của $$f_*\mu$$. Cuối cùng, $$f^{-1}(S)=E$$ cho ra công thức khối lượng tổng.

</details>

Cho hai lần ném tiền xu, hãy cho $$X$$ là số đầu. Các sợi ở $$0,1,2$$ có tương ứng một, hai và một kết quả trong số bốn khả năng tương đương. Do đó, đẩy về phía trước phân bổ khối lượng $$1/4,1/2,1/4$$ tại $$0,1,2$$.

Một cú đẩy trước có thể mất $$\sigma$$ hoàn thành. Ví dụ, gửi tất cả các số nguyên trong $$\mathbb N$$ đến một điểm $$a$$ và bắt đầu với phép tính. Chuyển về phía trước mang lại khối lượng vô hạn $$\{a\}$$. Ngay cả việc tiêm đơn độc cũng không đảm bảo bảo sự hoàn thiện của $$\sigma$$. Sự đồng hóa từ $$\mathbb N$$ với sức mạnh được thiết lập lên $$\mathbb N$$ với đại số tầm thường $$\sigma$$ là đo được và tiêm. Sự đẩy mạnh của nó là hạn chế đo đếm đến đại số $$\sigma$$ tầm thường, không phải là $$\sigma$$ hữu hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các biện pháp trên một phần)</p>

Cho $$(C_i)_{i\in I}$$ là một phân hoạch hữu hạn hoặc vô hạn của $$E$$ vào các tế bào khác rỗng và để $$\mathcal F=\sigma(\{C_i:i\in I\})$$. Mỗi phân bổ trọng lượng $$w_i\in[0,\infty]$$ xác định một thước đo độc đáo trên $$\mathcal F$$ qua

$$
\mu\left(\bigcup_{i\in J}C_i\right)=\sum_{i\in J}w_i,\qquad J\subseteq I.
$$

Đo lường này là hữu hạn chính xác khi $$\sum_i w_i<\infty$$, và nó là $$\sigma$$- hữu hạn chính xác khi mỗi $$w_i$$ là hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi tập đo được có một đại diện độc đáo như là một hợp của các tế bào, vì vậy công thức được định nghĩa rõ ràng. Sự lựa chọn trống có tổng số 0. Các tập đo được rời nhau tương ứng với các lựa chọn tế bào rời nhau. Tổng cộng trên sự hợp nhất của họ là tổng số trọng lượng của các lựa chọn, chứng minh tính phụ gia đáng kể.

Mỗi phép đo với giá trị tế bào $$w_i$$ phải phù hợp với công thức bằng tính thêm đếm được, tạo ra sự độc đáo. Tổng khối lượng là tổng số trọng lượng.

Nếu tất cả trọng lượng tế bào đều hữu hạn, các tế bào tự tạo thành một lớp phủ đếm được. Nếu khoảng $$w_i$$ là vô hạn, bất kỳ bộ đo được gặp phải tế bào đó chứa toàn bộ tế bào và có thước đo vô hạn. Do đó, các tập đo được hữu hạn không thể bao gồm tế bào đó.

</details>

Trong cấu trúc này một bộ đo được là một nguyên tử chính xác khi nó chứa chính xác một tế bào có trọng lượng tích cực. Với hai tế bào có trọng lượng tích cực nó có thể được chia thành hai phần tích cực. Với chính xác một, một phân chia đo được đặt tế bào đó vào một phần và để lại phần khác với thước 0. Lấy các tế bào đơn tạo ra các độ đo đếm trọng lượng. trọng lượng $$1$$ trên mỗi đơn vị cung cấp số đo trên một bộ đếm. trọng lượng $$1$$ ở điểm cố định $$a$$ và không ở nơi khác cho ra **Đường Dirac**, giá trị trên một tập đo được là $$1$$ chính xác khi nó chứa $$a$$.

## Độ đo Borel và giá của độ đo {#borel-measures-and-support}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo Borel)</p>

Đối với không gian topological $$(E,\mathcal T)$$, một **Độ đo Borel** là một thước đo trên số liệu Borel $$\sigma$$-đại số $$\mathcal B(E)=\sigma(\mathcal T)$$. Trong bài viết này thuật ngữ mô tả lĩnh vực của biện pháp. Sự kết thúc trên bộ nhỏ compact được nêu riêng khi cần thiết.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hỗ trợ)</p>

Các **hỗ trợ** của một độ đo Borel bao gồm các điểm mà mỗi lân cận mở có một thước đo tích cực.

$$
\operatorname{supp}(\mu)
=\{x\in E\mid \forall U\in\mathcal T,\ x\in U\Longrightarrow\mu(U)>0\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giá đóng và sự tập trung của độ đo)</p>

Sự hỗ trợ của biện pháp Borel đã bị đóng. Nếu $$E$$ có một cơ sở đếm được, thì $$\mu(E\setminus\operatorname{supp}(\mu))=0$$, và hỗ trợ là tập hợp đóng nhỏ nhất với bổ sung không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đối với bất kỳ $$x\notin\operatorname{supp}(\mu)$$, có một khu vực mở $$U$$ của $$x$$ với $$\mu(U)=0$$. Mỗi điểm của $$U$$ có cùng một lân cận không, vì vậy $$U$$ nằm bên ngoài hỗ trợ. Do đó, sự bổ sung của hỗ trợ là mở.

Nếu không gian có một cơ sở đếm được, hãy chọn trong mỗi lân cận mở không như vậy một tập mở cơ bản chứa $$x$$. Bằng sự đơn điệu, bộ cơ bản đó là không. Do đó, sự bổ sung của hỗ trợ là một hiệp hội các thành viên của cơ sở tính toán có mức giá không. Sự phụ gia tính toán cho phép đo lường không cho hợp.

Nếu $$F$$ đóng và $$\mu(E\setminus F)=0$$, mỗi điểm của $$E\setminus F$$ có tập mở này như một lân cận không. Do đó $$\operatorname{supp}(\mu)\subseteq F$$. Khi không gian có một cơ sở đếm được, chính hỗ trợ có thước đo đầy đủ bằng lập luận trước đó, vì vậy điều này chứng minh sự tối thiểu.

</details>

Viết $$\lambda$$ cho chiều dài Lebesgue trên các bộ tiểu tập Borel của $$\mathbb R$$, mỗi khoảng khác rỗng mở có chiều dài tích cực, do đó $$\operatorname{supp}(\lambda)=\mathbb R$$. Ngược lại, trên $$\mathbb R$$ biện pháp Dirac ở $$a$$ có hỗ trợ $$\{a\}$$. Mỗi lân cận của $$a$$ có khối lượng $$1$$, và mỗi điểm khác biệt với $$a$$ có một lân cận tránh nó.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Khối khối hữu hạn trên bộ nhỏ compact và hoàn thiện \(\sigma\))</p>

Giả sử $$E$$ là Hausdorff, nhỏ compact và thứ hai đếm được. Nếu một phép đo Borel trên $$E$$ là hữu hạn trên mỗi tập hợp nhỏ compact, thì nó là $$\sigma$$- hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Cho $$\mathcal U$$ là một cơ sở đáng tính. Mỗi điểm có một lân cận nhỏ compact, vì vậy nó nằm trong một tập mở cơ bản chứa trong một bộ nhỏ compact. Đối với mỗi bộ cơ bản của loại này, chọn một bộ nhỏ compact chứa nó. Điều này tạo ra rất nhiều bộ nhỏ compact bao gồm $$E$$. Chúng đóng vì $$E$$ là Hausdorff, nên chúng là Borel. Mỗi chúng đều có thước đo hữu hạn theo giả thuyết, cung cấp sự bảo hiểm đếm được cần thiết. [Không gian top học · Sự nhỏ compact và sự nhỏ compact địa phương]({{ '/vi/writing/probability/topo-space/#compactness-and-local-compactness' | relative_url }})

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính chính quy trong và ngoài)</p>

Đối với một độ đo Borel $$\mu$$ trên không gian Hausdorff, **tính chính quy bên trong** có nghĩa là sự gần gũi từ bên trong bằng các tập hợp nhỏ compact và **sự chính quy bên ngoài** có nghĩa là sự gần gũi từ bên ngoài bằng các tập hợp mở. Cụ thể hơn, cho mỗi bộ Borel $$A$$,

$$
\begin{aligned}
\text{Inner regularity}\qquad
&\mu(A)=\sup\{\mu(K)\mid K\subseteq A,\ K\text{ compact}\},\\
\text{Outer regularity}\qquad
&\mu(A)=\inf\{\mu(U)\mid A\subseteq U,\ U\text{ open}\}.
\end{aligned}
$$

Một độ đo đáp ứng cả hai điều kiện là **chính quy**.

</div>

Sự đơn điệu luôn cho hai giới hạn tương ứng. Sự chính quy nói rằng các ranh giới có thể được làm gần tùy ý khi thước đo là hữu hạn, hoặc tùy ý lớn cho sự xấp xỉ bên trong khi thước đo là vô hạn.

## Tập có độ đo không và sự tương đương hầu khắp nơi {#null-sets-and-almost-everywhere-equivalence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không, không, và hầu như ở khắp mọi nơi)</p>

Một bộ đo $$N$$ là **null** nếu $$\mu(N)=0$$. Một bộ đo $$A$$ là **conull** nếu $$\mu(E\setminus A)=0$$. Một thuộc tính có hàm **hầu khắp nơi**, viết tắt là **a.e.**, nếu có một tập có độ đo không có đo bên ngoài đó nó giữ.

</div>

Một tập con đo của một tập hợp null là null bởi tính đơn vị. Một hợp được đếm của các tập có độ đo không là không bằng tính phụ gia được đếm. Trong không gian xác suất, một tài sản nắm giữ hầu khắp nơi được cho là chứa **hầu chắc chắn**.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Null và conull tập hợp tạo thành một \(\sigma\)-đại số)</p>

Gia đình $$\{A\in\mathcal F:\mu(A)=0\text{ or }\mu(A^c)=0\}$$ là một đại số sub-$$\sigma$$ của $$\mathcal F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Toàn bộ không gian thuộc về gia đình vì bổ sung của nó là null, và lấy bổ sung trao đổi các tập hợp null và conull. Đối với một hợp đếm được có hai trường hợp. Nếu tất cả các thành viên là không, hợp của họ là không. Nếu khoảng $$A_j$$ là conull, bổ sung của hợp là một tập con có thể đo được của $$A_j^c$$ và có thước 0. Do đó, hợp là conull.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính tương đương của các tập đo được)</p>

Các bộ đo $$A,B$$ là **Modulo null set tương đương**, viết là $$A\sim_\mu B$$, nếu hiệu đối xứng của chúng có số đo bằng không.

$$
A\sim_\mu B
\quad\Longleftrightarrow\quad
\mu(A\triangle B)=0.
$$

Đây là $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. Do đó, sự tương đương có nghĩa là thành viên trong $$A$$ và thành viên trong $$B$$ được đồng ý hầu như ở mọi nơi.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các tính chất của các tập hợp tương đương modulo null)</p>

Quan hệ $$\sim_\mu$$ là quan hệ tương đương. Nó được bảo tồn bởi các bổ sung, liên đoàn và giao thông. Nếu là $$A\sim_\mu B$$, thì là $$\mu(A)=\mu(B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự phản xạ theo sau từ $$A\triangle A=\varnothing$$ và đối xứng từ $$A\triangle B=B\triangle A$$. Đối với tính chuyển tiếp,

$$
A\triangle C\subseteq(A\triangle B)\cup(B\triangle C).
$$

Nếu thành viên khác nhau giữa $$A$$ và $$C$$, nó phải khác nhau giữa $$A$$ và $$B$$ hoặc giữa $$B$$ và $$C$$. Hợp tay phải là không hiệu lực khi $$A\sim_\mu B$$ và $$B\sim_\mu C$$, chứng minh tính chuyển tiếp.

Bản sắc $$A^c\triangle B^c=A\triangle B$$ cho phép bảo tồn bằng các bổ sung. Nếu $$A_n\sim_\mu B_n$$ cho mỗi $$n$$, thì

$$
\left(\bigcup_n A_n\right)\triangle\left(\bigcup_n B_n\right)
\subseteq\bigcup_n(A_n\triangle B_n).
$$

Ví dụ, một điểm thuộc về hợp bên trái nhưng không phải bên phải thuộc về khoảng $$A_n$$ và không thuộc về $$B_n$$. Khía hướng khác là đối xứng. Bên phải là không, vì vậy các hợp là tương đương. Định luật De Morgan và bảo tồn bằng bổ sung cho kết quả cho giao.

Hai phần $$A\setminus B$$ và $$B\setminus A$$ của hiệu đối xứng là không bằng tính đơn vị. Việc phân hủy $$A$$ và $$B$$ thành điểm giao nhau và sự khác biệt tương ứng của chúng sẽ đưa ra $$\mu(A)=\mu(A\cap B)=\mu(B)$$. Việc tính toán cũng có thể áp dụng cho các biện pháp vô hạn.

</details>

Có mức độ bằng nhau có thể xảy ra mà không có sự tương đương. Với phép tính trên $$\mathbb N$$, các đơn vị $$\{1\}$$ và $$\{2\}$$ đều có phép đo $$1$$, nhưng hiệu đối xứng của chúng có phép đo $$2$$. Các tập hợp null tạo thành lớp tương đương của $$\varnothing$$, và các tập hợp conull tạo thành lớp tương đương của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hai hàm bằng nhau hầu khắp nơi)</p>

Cho $$f,g:E\to S$$ là các ánh xạ đo được. Giả sử đường chọc $$\Delta_S=\{(y,y):y\in S\}$$ thuộc về số nhân $$\sigma$$-tập toán trên $$S\times S$$. Viết $$f=g$$, tức là nếu

$$
\mu(\{x\in E:f(x)\ne g(x)\})=0.
$$

Bộ ở bên trái đo được được. Ánh xạ $$x\mapsto(f(x),g(x))$$ có thể đo bằng thử nghiệm phối hợp, và hình ảnh ngược của đường vạch là bộ bình đẳng. Hipoteis đường vạch giữ cho các hàm giá trị thực bởi vì đường vạch thực được đóng vào $$\mathbb R^2$$ và đại số Borel $$\sigma$$ của Euclide bằng với đại số Borel $$\sigma$$. [Không gian đo · Không gian đo sản phẩm]({{ '/vi/writing/probability/measurable-space/#product-measurable-spaces' | relative_url }})

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hệ quả của sự bằng nhau hầu khắp nơi)</p>

Hầu như ở mọi nơi, bình đẳng là một mối quan hệ tương đương. Nếu $$f=g$$ nghĩa là, hình ảnh ngược của mỗi tập đo được là các bộ modulo null tương đương và $$f_*\mu=g_*\mu$$. Việc tạo ra cả hai ánh xạ với cùng một ánh xạ đo được hầu như ở mọi nơi vẫn giữ được sự bình đẳng khi mối quan hệ bình đẳng trong codomain mới đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Sự phản xạ và đối xứng là kết quả của sự bình đẳng về giá trị. Đối với tính chuyển tiếp, $$\{f\ne h\}\subseteq\{f\ne g\}\cup\{g\ne h\}$$. Hợp là không hiệu lực nếu mỗi tập hợp bên phải là không hiệu quả.

Đối với bất kỳ loại đo $$B\subseteq S$$ nào,

$$
f^{-1}(B)\triangle g^{-1}(B)\subseteq\{x:f(x)\ne g(x)\}.
$$

Hai giá trị hàm bằng nhau có cùng thành viên trong $$B$$, chứng minh sự bao gồm. Do đó, các hình ảnh ngược lại tương đương và có cùng thước đo. Điều này chứng minh sự bình đẳng của những người đẩy mạnh. Tương tự, $$\{h\circ f\ne h\circ g\}\subseteq\{f\ne g\}$$, đưa ra yêu cầu về thành phần.

</details>

Mối quan hệ được thiết lập được thu hồi bằng các chỉ số, kể từ $$\{\mathbf 1_A\ne\mathbf 1_B\}=A\triangle B$$. Đối với các hàm giá trị thực, cộng và nhân đúc quy mô cũng có ý nghĩa trên lớp modulo, tức là bình đẳng. Nếu $$f=f'$$ và $$g=g'$$ v.v., tổng đồng ý bên ngoài sự kết hợp của hai tập có độ đo không ngoại lệ của họ. Các nhân số quy mô đồng ý bên ngoài tập hợp đặc biệt ban đầu. Do đó, các lớp tạo thành một không gian vectơ thực với $$[f]+[g]=[f+g]$$ và $$c[f]=[cf]$$.

Sự đẩy mạnh tương đương có thể xảy ra mà không có sự bình đẳng ở hầu hết mọi nơi. Trong một khoảng tiền xu công bằng, hãy cho $$X=\mathbf 1_{\{H\}}$$ và $$Y=\mathbf 1_{\{T\}}$$. Mỗi người lấy các giá trị $$0$$ và $$1$$ với xác suất $$1/2$$, nhưng họ không đồng ý về mọi kết quả.

## Độ đo đầy đủ và phép đầy đủ hóa {#complete-measures-and-completion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian độ đo đầy đủ)</p>

Một không gian đo là **hoàn chỉnh** nếu mỗi tập con của mỗi bộ null có thể đo được có thể đo được.

$$
N\in\mathcal F,\quad \mu(N)=0,\quad A\subseteq N
\quad\Longrightarrow\quad A\in\mathcal F.
$$

Trong trường hợp đó $$\mu(A)=0$$ phát sinh từ sự đơn thuần.

</div>

Ví dụ, lấy $$E=\{a,b,c\}$$ với đại số $$\sigma$$ được tạo ra bởi phân hoạch $$\{\{a\},\{b,c\}\}$$. Đưa cho tế bào $$\{a\}$$ khối lượng $$1$$ và tế bào $$\{b,c\}$$ khối lượng $$0$$. tập con $$\{b\}$$ được chứa trong một bộ null đo được, nhưng nó không phải là một hiệp nhất của các tế bào và do đó nằm ngoài số liệu $$\sigma$$ ban đầu. Không gian xác suất này không đầy đủ.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đầy đủ hóa không gian độ đo)</p>

Mỗi không gian đo $$(E,\mathcal F,\mu)$$ có hoàn thành $$(E,\widehat{\mathcal F},\widehat\mu)$$. Gia đình mở rộng và biện pháp mở rộng được xác định bởi:

$$
\begin{aligned}
\widehat{\mathcal F}
&=\{A\subseteq E\mid
  \exists B,N\in\mathcal F,\ \mu(N)=0,\ A\triangle B\subseteq N\},\\
\widehat\mu(A)&=\mu(B)
\quad\text{when }B\in\mathcal F\text{ and }A\triangle B\subseteq N
  \text{ for some measurable null }N.
\end{aligned}
$$

Việc hoàn thành là sự mở rộng hoàn chỉnh nhỏ nhất trong ý nghĩa rằng mỗi việc mở rộng hoàn chỉnh của $$\mu$$ bao gồm $$\widehat{\mathcal F}$$ và đồng ý với $$\widehat\mu$$ ở đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi bộ đo nguyên bản được đại diện riêng với bộ đặc biệt $$\varnothing$$. Nếu $$A\triangle B\subseteq N$$, thì là $$A^c\triangle B^c=A\triangle B\subseteq N$$, vì vậy bổ sung ở lại trong $$\widehat{\mathcal F}$$. Nếu $$A_n\triangle B_n\subseteq N_n$$ cho tất cả $$n$$, thì

$$
\left(\bigcup_n A_n\right)\triangle\left(\bigcup_n B_n\right)
\subseteq\bigcup_n N_n.
$$

Sự hợp nhất của $$B_n$$ là đo lường, và sự hợp nhất của $$N_n$$ là đo lường và không. Do đó, hợp của $$A_n$$ thuộc về $$\widehat{\mathcal F}$$.

Nếu $$A$$ có đại diện $$B_1,B_2$$ và các bộ đặc biệt $$N_1,N_2$$, thì $$B_1\triangle B_2\subseteq N_1\cup N_2$$. Cả hai đại diện đều ở $$\mathcal F$$, vì vậy họ có cùng một thước đo bằng các tập hợp tương đương modulo null. Do đó, định nghĩa cho một giá trị cho $$A$$. Nó đồng ý với $$\mu$$ trên $$\mathcal F$$ bởi vì ở đó ta có thể lấy $$B=A$$.

Để bộ đo được hoàn thành $$A_n$$ được tách đôi. Chọn đại diện đo nguyên bản $$B_n$$ và bộ nulli $$N_n$$ cho chúng. Để $$N=\bigcup_n N_n$$ và $$C_n=B_n\setminus N$$. Ngoài $$N$$, thành viên trong $$B_n$$ đồng ý với thành viên trong $$A_n$$, vì vậy $$C_n$$ là cặp rời nhau. Mỗi $$C_n$$ chỉ khác với $$A_n$$ bên trong $$N$$. Do đó, hợp của $$C_n$$ đại diện cho hợp của $$A_n$$, và

$$
\widehat\mu\left(\bigcup_n A_n\right)
=\mu\left(\bigcup_n C_n\right)
=\sum_n\mu(C_n)
=\sum_n\widehat\mu(A_n).
$$

Cũng $$\widehat\mu(\varnothing)=0$$ bởi vì nó phù hợp với $$\mu$$ trên số $$\sigma$$ ban đầu. Chứng minh này áp dụng cho bất kỳ độ đo dương nào, bao gồm cả những biện pháp không phải là $$\sigma$$-finite.

Nếu $$A\in\widehat{\mathcal F}$$ có $$\widehat\mu(A)=0$$, hãy chọn đại diện $$B$$ và một tập có độ đo không thể đo được $$N$$ với $$A\triangle B\subseteq N$$. Sau đó là $$\mu(B)=0$$ và $$A\subseteq B\cup N$$, đó là một tập hợp null đo được ban đầu. Mỗi tập con của $$A$$ chỉ khác với $$\varnothing$$ bên trong $$B\cup N$$ và do đó nằm trong $$\widehat{\mathcal F}$$ với thước 0 .

Nếu là $$A\triangle B\subseteq N$$, thì là $$A=(B\setminus N)\cup(A\cap N)$$. Bất kỳ mở rộng hoàn chỉnh nào có chứa $$B\setminus N$$ và tập con $$A\cap N$$ của bộ không có giá trị ban đầu $$N$$. Do đó, nó chứa $$A$$. Hơn nữa, bánh sandwich có thể đo $$B\setminus N\subseteq A\subseteq B\cup N$$ buộc phép đo của $$A$$ là $$\mu(B)$$ bởi vì cả hai ranh giới đều có phép đo đó. Do đó, mỗi mở rộng hoàn chỉnh đồng ý với $$\widehat\mu$$ trên $$\widehat{\mathcal F}$$.

</details>

Trong ví dụ ba điểm, hoàn thành thêm cả hai bộ tiểu tập $$\{b\}$$ và $$\{c\}$$ của tế bào không. Các $$\sigma$$ hoàn thành đại số là tập lũy thừa. Nó cho khối lượng không cho các tập con của $$\{b,c\}$$, trong khi mỗi bộ chứa $$a$$ vẫn có khối lượng $$1$$.

<details class="math-proof" markdown="block">
<summary>Ví dụ: Các biến cố chồng chéo trong một độ đo hữu hạn</summary>

Giả sử $$\mu(E)=12$$, $$\mu(A)=5$$, $$\mu(B)=7$$ và $$\mu(A\cap B)=3$$. Theo quy tắc khác biệt,

$$
\mu(A\setminus B)=5-3=2,\qquad
\mu(B\setminus A)=7-3=4.
$$

Liên đoàn chia thành hai sự khác biệt này và giao, vì vậy

$$
\mu(A\cup B)=2+4+3=9,
\qquad
\mu(A^c\cap B^c)=\mu((A\cup B)^c)=12-9=3.
$$

Điều này cũng minh họa lý do tại sao việc trực tiếp thêm $$\mu(A)+\mu(B)$$ sẽ đếm giao hai lần.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ: Chất tách và tăng các lớp phủ của số nguyên</summary>

Đối với độ đo đếm trên $$\mathbb Z$$, các bộ $$E_n=\{-n,\ldots,n\}$$ tăng lên $$\mathbb Z$$ và có biện pháp $$2n+1$$. Định nghĩa $$D_1=E_1$$ và $$D_n=E_n\setminus E_{n-1}=\{-n,n\}$$ cho $$n\ge2$$. Chúng rời nhau và bao gồm cùng một không gian, do đó đếm bằng các mảnh rời nhau sẽ cho

$$
\mu(\mathbb Z)=3+\sum_{n=2}^{\infty}2=\infty,
$$

theo sự liên tục từ dưới, cho $$\mu(\mathbb Z)=\lim_n(2n+1)=\infty$$.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
