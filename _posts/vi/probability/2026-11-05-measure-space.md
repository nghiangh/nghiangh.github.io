---
title: "Nền tảng – Không gian đo"
slug: measure-space
topics: [probability]
order: 40
lang: vi
math: true
authors: [nghia-hieu-nguyen]
published: true
---

Trong bài [Không gian đo được]({{ '/vi/writing/probability/measurable-space/' | relative_url }}), cặp $$(E,\mathcal F)$$ cho biết những tập nào có thể xem là biến cố (event). Một **độ đo** (measure) gán cho mỗi tập đo được (measurable set) một giá trị biểu thị độ lớn của nó. Tùy theo mô hình, giá trị đó có thể là số phần tử, độ dài, khối lượng hoặc xác suất. Khi chia một tập đo được thành một họ đếm được các phần đo được đôi một rời nhau, độ đo của cả tập bằng tổng độ đo của các phần.

Trong bài này, ta quy ước $$\mathbb N=\{1,2,\ldots\}$$. Phần bù luôn được lấy trong không gian nền $$E$$, và $$[0,\infty]$$ bao gồm cả $$+\infty$$. Tổng của một dãy số không âm là cận trên đúng của các tổng riêng (partial sum) hữu hạn và có thể bằng $$+\infty$$.

## Độ đo dương {#positive-measures}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo dương và không gian đo)</p>

Cho $$(E,\mathcal F)$$ là một không gian đo được (measurable space). Một **độ đo dương** (positive measure) là một hàm $$\mu:\mathcal F\to[0,\infty]$$ thỏa mãn hai tiên đề sau.

1. **Tập rỗng.** $$\mu(\varnothing)=0$$.
2. **Tính cộng đếm được (countable additivity).** Với mỗi dãy $$(A_n)_{n\ge1}$$ gồm các tập đôi một rời nhau trong $$\mathcal F$$, ta có

   $$
   \mu\left(\bigcup_{n=1}^{\infty}A_n\right)
   =\sum_{n=1}^{\infty}\mu(A_n).
   $$

Bộ ba $$(E,\mathcal F,\mu)$$ được gọi là **không gian đo** (measure space).

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo hữu hạn và độ đo xác suất)</p>

Một **độ đo hữu hạn** (finite measure) thỏa mãn $$\mu(E)<\infty$$. **Độ đo xác suất** (probability measure) là độ đo $$\mathbb P$$ thỏa mãn $$\mathbb P(E)=1$$. Bộ ba $$(E,\mathcal F,\mathbb P)$$ được gọi là **không gian xác suất** (probability space).

</div>

Khi gieo một con xúc xắc, lấy $$E=\{1,\ldots,6\}$$ và $$\mathcal F=\mathcal P(E)$$. Độ đo đếm (counting measure) gán cho biến cố $$\{2,4,6\}$$ giá trị $$3$$. Với xúc xắc cân đối, độ đo xác suất gán cho cùng biến cố giá trị $$3/6=1/2$$. Cả hai độ đo được xác định trên cùng một họ tập, nhưng mỗi độ đo diễn tả một cách đo khác nhau.

## Các tính chất cơ bản của độ đo {#basic-properties-of-a-measure}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính cộng hữu hạn, sự phân rã và tính đơn điệu)</p>

Cho $$(E,\mathcal F,\mu)$$ là một không gian đo.

1. **Tính cộng hữu hạn (finite additivity).** Nếu $$A_1,\ldots,A_m\in\mathcal F$$ đôi một rời nhau thì $$\mu(\bigcup_{i=1}^m A_i)=\sum_{i=1}^m\mu(A_i)$$.
2. **Tách thành hai phần rời nhau.** Với $$A,B\in\mathcal F$$, ta có $$\mu(B)=\mu(A\cap B)+\mu(B\setminus A)$$.
3. **Tính đơn điệu (monotonicity).** Nếu $$A\subseteq B$$ thì $$\mu(B)=\mu(A)+\mu(B\setminus A)$$ và $$\mu(A)\le\mu(B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Thêm các tập rỗng sau $$A_m$$ rồi áp dụng tính cộng đếm được cho dãy thu được. Các số hạng bổ sung đều bằng 0, nên chỉ còn tổng hữu hạn ban đầu.

Mỗi điểm của $$B$$ hoặc thuộc $$A$$ hoặc nằm ngoài $$A$$. Do đó $$B=(A\cap B)\cup(B\setminus A)$$, trong đó hai tập ở vế phải đo được và rời nhau. Áp dụng tính cộng hữu hạn, ta được đẳng thức cần chứng minh.

Nếu $$A\subseteq B$$ thì $$A\cap B=A$$. Thay vào công thức tách thành hai phần rời nhau và dùng $$\mu(B\setminus A)\ge0$$, ta được bất đẳng thức cần chứng minh. Lập luận vẫn đúng khi $$\mu(B)=\infty$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Quy tắc lấy hiệu và phần bù)</p>

Nếu $$A,B\in\mathcal F$$ và $$\mu(B)<\infty$$ thì

$$
\mu(B\setminus A)=\mu(B)-\mu(A\cap B).
$$

Nếu thêm điều kiện $$A\subseteq B$$ thì công thức trở thành $$\mu(B\setminus A)=\mu(B)-\mu(A)$$. Với một độ đo hữu hạn (finite measure), lấy $$B=E$$ cho ta $$\mu(A^c)=\mu(E)-\mu(A)$$. Riêng với độ đo xác suất, ta có $$\mathbb P(A^c)=1-\mathbb P(A)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Theo tính đơn điệu, $$\mu(A\cap B)\le\mu(B)<\infty$$. Vì vậy, ta có thể trừ $$\mu(A\cap B)$$ ở hai vế của công thức tách thành hai phần rời nhau. Công thức dạng tổng vẫn đúng với các độ đo vô hạn, kể cả khi phép trừ dẫn đến $$\infty-\infty$$ và không xác định.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính dưới cộng đếm được)</p>

Với mọi dãy $$(A_n)_{n\ge1}$$ gồm các tập đo được, ta có

$$
\mu\left(\bigcup_{n=1}^{\infty}A_n\right)
\le \sum_{n=1}^{\infty}\mu(A_n).
$$

Với độ đo xác suất, đây là **chặn trên cho xác suất của hợp**, còn gọi là **bất đẳng thức Boole** (Boole's inequality).

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Đặt $$D_1=A_1$$ và $$D_n=A_n\setminus\bigcup_{k<n}A_k$$ với $$n\ge2$$. Các tập $$D_n$$ đo được và đôi một rời nhau. Mỗi điểm trong hợp thuộc $$D_n$$ ứng với chỉ số đầu tiên mà nó nằm trong $$A_n$$, nên hai dãy có cùng hợp. Vì $$D_n\subseteq A_n$$, tính đơn điệu cho $$\mu(D_n)\le\mu(A_n)$$. Áp dụng tính cộng đếm được, ta có

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(D_n)\le\sum_n\mu(A_n).
$$

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Nguyên lý bao hàm–loại trừ)</p>

Nếu $$A_1,\ldots,A_m\in\mathcal F$$ và mỗi $$\mu(A_i)$$ hữu hạn thì

$$
\mu\left(\bigcup_{i=1}^m A_i\right)
=\sum_{\varnothing\ne J\subseteq\{1,\ldots,m\}}
(-1)^{\lvert J\rvert-1}\mu\left(\bigcap_{j\in J}A_j\right).
$$

Với hai tập, công thức trở thành $$\mu(A\cup B)=\mu(A)+\mu(B)-\mu(A\cap B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Công thức cho hai tập suy ra từ phép tách rời nhau $$A\cup B=A\cup(B\setminus A)$$ và quy tắc lấy hiệu áp dụng cho $$B\setminus A$$. Giả thiết về độ đo hữu hạn bảo đảm mọi số hạng đều hữu hạn.

Giả sử công thức đúng với $$m$$ tập và đặt $$U=\bigcup_{i=1}^m A_i$$. Theo tính dưới cộng, $$\mu(U)<\infty$$, nên áp dụng được công thức hai tập để viết

$$
\mu(U\cup A_{m+1})=\mu(U)+\mu(A_{m+1})-\mu(U\cap A_{m+1}).
$$

Khai triển $$\mu(U)$$ theo giả thiết quy nạp. Mặt khác, $$U\cap A_{m+1}=\bigcup_{i=1}^{m}(A_i\cap A_{m+1})$$, và mỗi tập trong hợp này có độ đo hữu hạn. Áp dụng giả thiết quy nạp lần nữa cho hợp này, ta được các số hạng ứng với các giao chứa $$A_{m+1}$$ và ít nhất một tập khác. Vì khai triển này bị trừ, giao của $$k$$ tập cũ với $$A_{m+1}$$ có hệ số $$-(-1)^{k-1}=(-1)^k$$. Số hạng $$\mu(A_{m+1})$$ có hệ số $$1$$. Vậy mọi số hạng đều có hệ số đúng cho trường hợp $$m+1$$ tập.

</details>

### Tính liên tục theo giới hạn tập hợp đơn điệu {#continuity-under-monotone-set-limits}

Viết $$A_n\uparrow A$$ nếu $$A_n\subseteq A_{n+1}$$ với mọi $$n$$ và $$\bigcup_n A_n=A$$. Viết $$A_n\downarrow A$$ nếu $$A_{n+1}\subseteq A_n$$ với mọi $$n$$ và $$\bigcap_n A_n=A$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính liên tục từ dưới và từ trên)</p>

Với các tập đo được $$A_n$$, ta có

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

Giả sử $$A_n\uparrow A$$. Đặt $$A_0=\varnothing$$ và $$D_n=A_n\setminus A_{n-1}$$. Các tập $$D_n$$ đôi một rời nhau và có hợp bằng $$A$$. Hợp của $$m$$ tập đầu tiên bằng $$A_m$$. Vì vậy

$$
\mu(A)=\sum_{n=1}^\infty\mu(D_n)
=\lim_{m\to\infty}\sum_{n=1}^m\mu(D_n)
=\lim_{m\to\infty}\mu(A_m).
$$

Lập luận chỉ dùng phép cộng, nên vẫn đúng khi giới hạn là vô hạn.

Bây giờ giả sử $$A_n\downarrow A$$. Đặt $$B_n=A_1\setminus A_n$$, khi đó $$B_n\uparrow A_1\setminus A$$. Theo tính liên tục từ dưới (continuity from below), $$\mu(B_n)\to\mu(A_1\setminus A)$$. Vì $$\mu(A_1)<\infty$$, quy tắc lấy hiệu cho $$\mu(A_n)=\mu(A_1)-\mu(B_n)$$ và $$\mu(A)=\mu(A_1)-\mu(A_1\setminus A)$$. Lấy giới hạn ở hai vế cho ta kết quả. Theo tính đơn điệu, chỉ cần có một tập $$A_k$$ có độ đo hữu hạn, vì dãy từ $$A_k$$ trở đi vẫn giảm về cùng một giao.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về tính liên tục từ trên khi mọi tập đều có độ đo vô hạn</summary>

Với độ đo đếm trên $$\mathbb N$$, đặt $$A_n=\{n,n+1,\ldots\}$$. Các tập này giảm về tập rỗng vì mỗi số tự nhiên bị loại khi $$n$$ vượt quá nó. Tuy vậy, mỗi $$A_n$$ có độ đo vô hạn. Do đó $$\mu(\bigcap_n A_n)=0$$, trong khi $$\lim_n\mu(A_n)=\infty$$.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="corollary">Hệ quả</span> (Tính cộng khi các phần giao có độ đo không)</p>

Nếu $$A_n\in\mathcal F$$ và $$\mu(A_m\cap A_n)=0$$ mỗi khi $$m\ne n$$ thì

$$
\mu\left(\bigcup_n A_n\right)=\sum_n\mu(A_n).
$$

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Rời hóa dãy như trong chứng minh tính dưới cộng đếm được (countable subadditivity). Với mỗi $$n$$, phần bị bỏ đi $$A_n\setminus D_n$$ là hợp hữu hạn của các giao có độ đo không $$A_n\cap A_k$$ với $$k<n$$. Theo tính dưới cộng, phần này có độ đo 0. Áp dụng tính cộng hữu hạn cho $$A_n=D_n\cup(A_n\setminus D_n)$$, ta được $$\mu(A_n)=\mu(D_n)$$, kể cả khi độ đo là vô hạn. Áp dụng tính cộng đếm được cho các tập $$D_n$$ rồi thay bằng độ đo của các tập $$A_n$$ tương ứng, ta có kết quả.

</details>

## Tính $$\sigma$$-hữu hạn và tập atomic {#sigma-finiteness-and-atoms}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo \(\sigma\)-hữu hạn)</p>

Độ đo $$\mu$$ trên $$(E,\mathcal F)$$ là **$$\sigma$$-hữu hạn** ($$\sigma$$-finite) nếu tồn tại các tập đo được $$E_n$$ sao cho

$$
E=\bigcup_{n=1}^{\infty}E_n,
\qquad
\mu(E_n)<\infty\quad\text{với mọi }n.
$$

Mọi độ đo hữu hạn đều $$\sigma$$-hữu hạn vì ta có thể lấy $$E_n=E$$. Độ đo đếm trên $$\mathbb N$$ cũng $$\sigma$$-hữu hạn vì các tập một phần tử (singleton) tạo thành một phủ đếm được và mỗi tập có độ đo $$1$$, dù toàn bộ không gian có độ đo vô hạn.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Phủ bằng dãy tăng hoặc bằng các tập rời nhau có độ đo hữu hạn)</p>

Một không gian $$\sigma$$-hữu hạn có cả một phủ bằng dãy tăng $$B_n\uparrow E$$ và một phủ $$(D_n)_{n\ge1}$$ gồm các tập đôi một rời nhau, trong đó mỗi $$B_n$$ và $$D_n$$ đều có độ đo hữu hạn. Ngược lại, chỉ cần có một trong hai loại phủ là đủ để suy ra tính $$\sigma$$-hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Từ một phủ đếm được gồm các tập $$E_n$$ có độ đo hữu hạn, đặt $$B_n=\bigcup_{k=1}^n E_k$$. Dãy này tăng đến $$E$$ và thỏa mãn $$\mu(B_n)\le\sum_{k=1}^n\mu(E_k)<\infty$$. Tiếp theo, đặt $$D_1=B_1$$ và $$D_n=B_n\setminus B_{n-1}$$ với $$n\ge2$$. Các tập thu được đôi một rời nhau và phủ $$E$$. Vì $$D_n\subseteq B_n$$, mỗi tập có độ đo hữu hạn. Cả hai phủ đều thỏa mãn định nghĩa ban đầu.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập atomic)</p>

Một tập đo được $$A$$ là **tập atomic** (atom) nếu $$\mu(A)>0$$ và mỗi khi tách $$A$$ thành hai phần đo được, ít nhất một phần có độ đo không.

$$
\forall B\in\mathcal F,\quad
B\subseteq A\ \Longrightarrow\
\bigl(\mu(B)=0\ \lor\ \mu(A\setminus B)=0\bigr).
$$

Nếu tập atomic có độ đo hữu hạn, quy tắc lấy hiệu cho thấy điều kiện này tương đương với $$\mu(B)\in\{0,\mu(A)\}$$ đối với mọi tập đo được $$B\subseteq A$$. Cách phát biểu qua phép tách còn áp dụng được cho các tập có độ đo vô hạn. Một độ đo **không có tập atomic** nếu không có tập đo được nào là tập atomic.

</div>

Một tập một phần tử đo được là tập atomic nếu và chỉ nếu nó có độ đo dương. Một tập atomic cũng có thể gồm nhiều điểm. Chẳng hạn, khi tung đồng xu hai lần và chỉ ghi số mặt ngửa, biến cố $$\{HT,TH\}$$ là một ô của phân hoạch quan sát. Với đồng xu cân đối, ô này có xác suất $$1/2$$. Trong $$\sigma-\text{algebra}$$ quan sát, các tập con đo được của ô chỉ gồm chính nó và tập rỗng, nên đây là một tập atomic.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tập atomic có độ đo vô hạn cản trở tính \(\sigma\)-hữu hạn)</p>

Nếu một không gian đo chứa một tập atomic có độ đo vô hạn thì độ đo đó không $$\sigma$$-hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Giả sử $$A$$ là một tập atomic với $$\mu(A)=\infty$$ và có một phủ $$E=\bigcup_n E_n$$ thỏa $$\mu(E_n)<\infty$$. Mỗi $$A\cap E_n$$ có độ đo hữu hạn. Nếu một giao trong số đó có độ đo dương thì tính chất của tập atomic cho $$\mu(A\setminus E_n)=0$$. Tính cộng sẽ cho $$\mu(A)=\mu(A\cap E_n)<\infty$$, mâu thuẫn. Vậy mọi giao đều có độ đo không. Vì chúng phủ $$A$$, tính dưới cộng cho $$\mu(A)=0$$, lại mâu thuẫn.

</details>

## Xây dựng độ đo {#constructing-measures}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Thu hẹp độ đo và nhân độ đo với một hằng số)</p>

Nếu $$R\in\mathcal F$$, đặt $$\mathcal F_R=\{R\cap A:A\in\mathcal F\}$$. Công thức $$\mu_R(B)=\mu(B)$$ với $$B\in\mathcal F_R$$ xác định độ đo thu hẹp vào $$R$$ trên không gian đo được $$(R,\mathcal F_R)$$. Phép thu hẹp này giữ tính hữu hạn và tính $$\sigma$$-hữu hạn. Với $$c>0$$, công thức $$(c\mu)(A)=c\,\mu(A)$$ cũng xác định một độ đo. Độ đo mới hữu hạn hoặc $$\sigma$$-hữu hạn nếu và chỉ nếu $$\mu$$ có tính chất tương ứng.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$R$$ đo được, mọi tập trong họ dấu vết (trace) đều thuộc $$\mathcal F$$. Do đó, $$\mu_R$$ được xác định rõ. Tính cộng đếm được suy ra bằng cách áp dụng $$\mu$$ cho cùng dãy tập đo được đôi một rời nhau trong $$R$$. Nếu $$\mu$$ hữu hạn thì $$\mu_R(R)\le\mu(E)<\infty$$. Nếu $$E=\bigcup_n E_n$$ với $$\mu(E_n)<\infty$$, các tập $$R\cap E_n$$ phủ $$R$$ và có độ đo hữu hạn theo tính đơn điệu.

Nhân với một hằng số dương giữ giá trị 0 trên tập rỗng và có thể đưa ra ngoài tổng các số hạng không âm. Với $$c>0$$, một tập có độ đo $$c\mu$$ hữu hạn nếu và chỉ nếu nó có độ đo $$\mu$$ hữu hạn. Điều này chứng minh cả hai khẳng định về tính hữu hạn.

</details>

Ta cũng có thể thu hẹp miền xác định của độ đo vào một $$\sigma-\text{algebra}$$ nhỏ hơn trên cùng một tập nền. Phép thu hẹp này có thể làm mất tính $$\sigma$$-hữu hạn. Chẳng hạn, độ đo đếm trên $$\mathbb N$$ là $$\sigma$$-hữu hạn khi xét trên $$\mathcal P(\mathbb N)$$. Trong $$\sigma-\text{algebra}$$ nhỏ hơn $$\{\varnothing,\mathbb N\}$$, tập duy nhất có độ đo hữu hạn là $$\varnothing$$, nên độ đo thu hẹp không $$\sigma$$-hữu hạn.

Nếu $$0<\mu(R)<\infty$$, ta thu hẹp độ đo vào tập này rồi chia cho tổng khối lượng để được một độ đo xác suất trên $$R$$. Giá trị của nó tại $$R\cap A$$ là $$\mu(R\cap A)/\mu(R)$$. Trong không gian xác suất, đây là xác suất có điều kiện (conditional probability) của $$A$$ khi biết biến cố $$R$$ có xác suất dương đã xảy ra.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tổng của các độ đo)</p>

Nếu $$(\mu_k)$$ là một họ hữu hạn hoặc vô hạn đếm được gồm các độ đo trên cùng một không gian đo được, thì

$$
\nu(A)=\sum_k\mu_k(A),\qquad A\in\mathcal F,
$$

là một độ đo. Tổng hữu hạn của các độ đo hữu hạn là một độ đo hữu hạn. Tổng hữu hạn của các độ đo $$\sigma$$-hữu hạn là một độ đo $$\sigma$$-hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tổng bằng 0 tại $$\varnothing$$. Với các tập đo được đôi một rời nhau $$A_j$$, ta có

$$
\nu\left(\bigcup_j A_j\right)
=\sum_k\sum_j\mu_k(A_j)
=\sum_j\sum_k\mu_k(A_j)
=\sum_j\nu(A_j).
$$

Ta có thể đổi thứ tự lấy tổng vì mọi số hạng đều không âm. Cả hai tổng lặp đều bằng cận trên đúng của các tổng lấy trên những hình chữ nhật hữu hạn trong tập chỉ số.

Nếu chỉ có hữu hạn độ đo và mỗi $$\mu_k(E)$$ đều hữu hạn thì tổng của chúng hữu hạn.

Giả sử có $$m$$ độ đo và tất cả đều $$\sigma$$-hữu hạn. Với mỗi $$k$$, chọn một phủ tăng $$E_{k,n}\uparrow E$$ sao cho $$\mu_k(E_{k,n})<\infty$$. Đặt $$B_n=\bigcap_{k=1}^m E_{k,n}$$. Với mỗi $$x\in E$$, lấy chỉ số lớn nhất trong các chỉ số mà tại đó $$x$$ lần đầu thuộc từng dãy phủ. Khi ấy $$x\in B_n$$ tại chỉ số đó và mọi chỉ số sau nó. Vì vậy $$B_n\uparrow E$$ và $$\nu(B_n)\le\sum_{k=1}^m\mu_k(E_{k,n})<\infty$$.

</details>

<details class="math-proof" markdown="block">
<summary>Phản ví dụ về tổng đếm được của các độ đo hữu hạn</summary>

Lấy $$E=\{a\}$$ và cho mỗi $$\mu_k$$ gán khối lượng $$1$$ cho $$a$$. Mỗi độ đo đều hữu hạn. Tuy nhiên, tổng cho $$\nu(\{a\})=\infty$$, nên tập duy nhất có độ đo hữu hạn là tập rỗng. Vì vậy, độ đo tổng không $$\sigma$$-hữu hạn.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo ảnh)</p>

Cho $$(E,\mathcal F,\mu)$$ là một không gian đo và $$f:(E,\mathcal F)\to(S,\mathcal G)$$ là một ánh xạ đo được (measurable map). **Độ đo ảnh** (pushforward measure) của $$\mu$$ qua $$f$$ được xác định bởi

$$
(f_*\mu)(B)=\mu\bigl(f^{-1}(B)\bigr),\qquad B\in\mathcal G.
$$

Với độ đo xác suất $$\mathbb P$$ và biến ngẫu nhiên (random variable) $$X$$, độ đo ảnh $$X_*\mathbb P$$ được gọi là **phân phối** (distribution) của $$X$$.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Độ đo ảnh giữ nguyên tổng khối lượng)</p>

Độ đo ảnh là một độ đo trên $$(S,\mathcal G)$$ và thỏa mãn $$(f_*\mu)(S)=\mu(E)$$. Đặc biệt, ảnh của một độ đo hữu hạn vẫn hữu hạn, và ảnh của một độ đo xác suất vẫn là độ đo xác suất.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Vì $$f$$ đo được nên mọi ảnh ngược trong công thức đều thuộc $$\mathcal F$$. Ảnh ngược của $$\varnothing$$ là $$\varnothing$$. Nếu các tập $$B_n$$ đôi một rời nhau thì các ảnh ngược cũng đôi một rời nhau, và ảnh ngược của hợp bằng hợp của các ảnh ngược. Vì vậy, tính cộng đếm được của $$\mu$$ cho ta tính cộng đếm được của $$f_*\mu$$. Cuối cùng, $$f^{-1}(S)=E$$ cho công thức về tổng khối lượng.

</details>

Khi tung đồng xu cân đối hai lần, gọi $$X$$ là số mặt ngửa. Trong bốn kết quả đồng khả năng, số mặt ngửa $$0,1,2$$ tương ứng với một, hai và một kết quả. Do đó, độ đo ảnh lần lượt gán khối lượng $$1/4,1/2,1/4$$ tại $$0,1,2$$.

Phép lấy độ đo ảnh có thể làm mất tính $$\sigma$$-hữu hạn. Chẳng hạn, với độ đo đếm trên $$\mathbb N$$, gửi mọi số tự nhiên đến cùng một điểm $$a$$. Độ đo ảnh gán khối lượng vô hạn cho $$\{a\}$$. Tính đơn ánh cũng không đủ để giữ tính $$\sigma$$-hữu hạn. Ánh xạ đồng nhất từ $$\mathbb N$$ mang tập lũy thừa (power set) vào $$\mathbb N$$ mang $$\sigma-\text{algebra}$$ tầm thường là đo được và đơn ánh. Độ đo ảnh của nó là độ đo đếm thu hẹp vào $$\sigma-\text{algebra}$$ tầm thường, nên không $$\sigma$$-hữu hạn.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Độ đo trên một phân hoạch)</p>

Cho $$(C_i)_{i\in I}$$ là một phân hoạch hữu hạn hoặc vô hạn đếm được của $$E$$ thành các ô khác rỗng và đặt $$\mathcal F=\sigma(\{C_i:i\in I\})$$. Mỗi cách gán trọng số $$w_i\in[0,\infty]$$ xác định duy nhất một độ đo trên $$\mathcal F$$ theo công thức

$$
\mu\left(\bigcup_{i\in J}C_i\right)=\sum_{i\in J}w_i,\qquad J\subseteq I.
$$

Độ đo này hữu hạn nếu và chỉ nếu $$\sum_i w_i<\infty$$, và $$\sigma$$-hữu hạn nếu và chỉ nếu mọi $$w_i$$ đều hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi tập đo được biểu diễn duy nhất thành hợp của các ô, nên công thức xác định một giá trị duy nhất. Tập rỗng tương ứng với tổng rỗng, bằng 0. Các tập đo được đôi một rời nhau tương ứng với các họ ô không có ô nào chung. Tổng trọng số trên hợp bằng tổng trọng số của từng họ, nên độ đo có tính cộng đếm được.

Theo tính cộng đếm được, mọi độ đo gán giá trị $$w_i$$ cho ô tương ứng đều phải thỏa mãn công thức trên. Vậy độ đo là duy nhất. Tổng khối lượng bằng tổng các trọng số.

Nếu mọi trọng số đều hữu hạn thì chính các ô tạo thành một phủ đếm được bằng các tập có độ đo hữu hạn. Nếu một trọng số $$w_i$$ vô hạn, mọi tập đo được giao với ô tương ứng đều chứa trọn ô đó và có độ đo vô hạn. Vì vậy, các tập đo được có độ đo hữu hạn không thể phủ ô này.

</details>

Trong cách xây dựng này, một tập đo được là tập atomic nếu và chỉ nếu nó chứa đúng một ô có trọng số dương. Nếu chứa ít nhất hai ô như vậy, ta có thể tách tập thành hai phần có độ đo dương. Nếu chỉ chứa một ô có trọng số dương thì trong mọi cách tách đo được, phần chứa ô đó có độ đo dương và phần kia có độ đo không. Nếu mỗi ô chỉ có một phần tử, ta thu được độ đo đếm có trọng số. Gán trọng số $$1$$ cho mỗi tập một phần tử cho ta độ đo đếm trên một tập đếm được. Gán trọng số $$1$$ tại điểm cố định $$a$$ và 0 ở mọi điểm khác cho ta **độ đo Dirac** (Dirac measure), nhận giá trị $$1$$ trên tập đo được nếu tập chứa $$a$$ và bằng 0 nếu tập không chứa điểm đó.

## Độ đo Borel và giá của độ đo (support of a measure) {#borel-measures-and-support}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Độ đo Borel)</p>

Với không gian tôpô (topological space) $$(E,\mathcal T)$$, một **độ đo Borel** (Borel measure) là một độ đo trên $$\sigma-\text{algebra}$$ Borel $$\mathcal B(E)=\sigma(\mathcal T)$$. Trong bài này, thuật ngữ chỉ rõ họ tập mà độ đo được xác định trên đó. Điều kiện hữu hạn trên các tập compact (compact set) sẽ được nêu riêng khi cần.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Giá của độ đo)</p>

**Giá** của một độ đo Borel gồm những điểm mà mọi lân cận (neighborhood) mở đều có độ đo dương.

$$
\operatorname{supp}(\mu)
=\{x\in E\mid \forall U\in\mathcal T,\ x\in U\Longrightarrow\mu(U)>0\}.
$$

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Giá đóng và sự tập trung của độ đo)</p>

Giá của một độ đo Borel là tập đóng (closed set). Nếu $$E$$ có cơ sở đếm được (countable basis) thì $$\mu(E\setminus\operatorname{supp}(\mu))=0$$, và giá là tập đóng nhỏ nhất có phần bù mang độ đo không.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Với mỗi $$x\notin\operatorname{supp}(\mu)$$, tồn tại một lân cận mở $$U$$ của $$x$$ sao cho $$\mu(U)=0$$. Cùng tập mở (open set) $$U$$ là lân cận có độ đo không của mọi điểm thuộc nó, nên $$U$$ nằm ngoài giá. Vậy phần bù của giá là tập mở.

Nếu không gian có cơ sở đếm được, trong mỗi lân cận mở có độ đo không như trên, chọn một phần tử cơ sở chứa $$x$$. Theo tính đơn điệu, phần tử đó cũng có độ đo không. Vì vậy, phần bù của giá là hợp đếm được của các phần tử cơ sở có độ đo không. Tính dưới cộng cho thấy phần bù này có độ đo không.

Nếu $$F$$ đóng và $$\mu(E\setminus F)=0$$ thì mỗi điểm của $$E\setminus F$$ có chính tập mở đó làm lân cận có độ đo không. Do đó $$\operatorname{supp}(\mu)\subseteq F$$. Khi không gian có cơ sở đếm được, phần bù của giá có độ đo không theo lập luận ở trên. Vậy giá là tập đóng nhỏ nhất có tính chất này.

</details>

Gọi $$\lambda$$ là độ đo Lebesgue (Lebesgue measure) trên các tập Borel (Borel set) của $$\mathbb R$$. Mọi khoảng mở khác rỗng đều có độ dài dương, nên $$\operatorname{supp}(\lambda)=\mathbb R$$. Còn trên $$\mathbb R$$, độ đo Dirac tại $$a$$ có giá $$\{a\}$$. Mọi lân cận của $$a$$ có khối lượng $$1$$, và mỗi điểm khác điểm đó có một lân cận không chứa $$a$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Hữu hạn trên các tập compact và tính \(\sigma\)-hữu hạn)</p>

Giả sử $$E$$ là không gian Hausdorff (Hausdorff space), compact địa phương và có cơ sở đếm được. Nếu một độ đo Borel trên $$E$$ hữu hạn trên mỗi tập compact thì nó $$\sigma$$-hữu hạn.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Gọi $$\mathcal U$$ là một cơ sở đếm được. Mỗi điểm có một lân cận compact, nên thuộc một phần tử cơ sở nằm trong tập compact đó. Với mỗi phần tử cơ sở như vậy, chọn một tập compact chứa nó. Ta thu được một phủ đếm được của $$E$$ bằng các tập compact. Vì $$E$$ là Hausdorff, các tập này đóng, nên là tập Borel. Theo giả thiết, mỗi tập có độ đo hữu hạn, nên phủ này chứng minh tính $$\sigma$$-hữu hạn. Xem [Tính compact và tính compact địa phương]({{ '/vi/writing/probability/topo-space/#compactness-and-local-compactness' | relative_url }}) trong bài Không gian tôpô.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính chính quy trong và ngoài)</p>

Với một độ đo Borel $$\mu$$ trên không gian Hausdorff, **tính chính quy trong** (inner regularity) cho phép xấp xỉ độ đo từ bên trong bằng các tập compact. **Tính chính quy ngoài** (outer regularity) cho phép xấp xỉ độ đo từ bên ngoài bằng các tập mở. Cụ thể, với mỗi tập Borel $$A$$, ta có các điều kiện tương ứng sau.

$$
\begin{aligned}
\text{Chính quy trong}\qquad
&\mu(A)=\sup\{\mu(K)\mid K\subseteq A,\ K\text{ compact}\},\\
\text{Chính quy ngoài}\qquad
&\mu(A)=\inf\{\mu(U)\mid A\subseteq U,\ U\text{ mở}\}.
\end{aligned}
$$

Một độ đo đáp ứng cả hai điều kiện là **chính quy**.

</div>

Theo tính đơn điệu, một tập compact nằm trong tập đang xét cho cận dưới, còn một tập mở chứa tập đó cho cận trên. Tính chính quy cho phép chọn các cận sát với độ đo của tập tùy ý khi độ đo hữu hạn. Khi độ đo vô hạn, tính chính quy trong cho phép tìm các tập compact bên trong có độ đo lớn tùy ý.

## Tập có độ đo không (null set) và sự tương đương hầu chắc {#null-sets-and-almost-everywhere-equivalence}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tập có độ đo không, tập có phần bù độ đo không và tính chất hầu chắc)</p>

Tập đo được $$N$$ **có độ đo không** nếu $$\mu(N)=0$$. Tập đo được $$A$$ **có phần bù độ đo không** nếu $$\mu(E\setminus A)=0$$. Một tính chất đúng **hầu chắc** (a.e.) nếu nó đúng ở mọi điểm bên ngoài một tập đo được có độ đo không.

</div>

Theo tính đơn điệu, mỗi tập con đo được của một tập có độ đo không cũng có độ đo không. Theo tính dưới cộng đếm được, hợp đếm được của các tập có độ đo không vẫn có độ đo không. Trong không gian xác suất, điều này có nghĩa là tính chất đúng với xác suất 1, thường viết tắt là **a.s.**

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (\(\sigma-\text{algebra}\) các tập có độ đo không hoặc có phần bù độ đo không)</p>

Họ $$\{A\in\mathcal F:\mu(A)=0\text{ hoặc }\mu(A^c)=0\}$$ là một $$\sigma-\text{algebra}$$ con của $$\mathcal F$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Toàn bộ không gian thuộc họ này vì phần bù của nó có độ đo không. Phép lấy phần bù hoán đổi hai loại tập. Với một hợp đếm được, nếu mọi thành viên đều có độ đo không thì hợp có độ đo không. Nếu một thành viên $$A_j$$ có phần bù độ đo không thì phần bù của hợp là một tập con đo được của $$A_j^c$$, nên có độ đo không. Vậy hợp thuộc họ đã cho.

</details>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Tính tương đương của các tập đo được)</p>

Hai tập đo được $$A,B$$ **tương đương sai khác một tập có độ đo không**, ký hiệu $$A\sim_\mu B$$, nếu hiệu đối xứng (symmetric difference) của chúng có độ đo không.

$$
A\sim_\mu B
\quad\Longleftrightarrow\quad
\mu(A\triangle B)=0.
$$

Ta có $$A\triangle B=(A\setminus B)\cup(B\setminus A)$$. Do đó, hai tập tương đương nếu ngoài một tập có độ đo không, mỗi điểm hoặc thuộc cả $$A$$ lẫn $$B$$, hoặc nằm ngoài cả hai.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Tính chất của quan hệ tương đương giữa các tập đo được)</p>

Quan hệ $$\sim_\mu$$ là một quan hệ tương đương và được bảo toàn qua phép lấy phần bù, hợp đếm được và giao đếm được. Nếu $$A\sim_\mu B$$ thì $$\mu(A)=\mu(B)$$.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tính phản xạ suy ra từ $$A\triangle A=\varnothing$$, còn tính đối xứng suy ra từ $$A\triangle B=B\triangle A$$. Với tính bắc cầu, ta dùng bao hàm

$$
A\triangle C\subseteq(A\triangle B)\cup(B\triangle C).
$$

Nếu một điểm thuộc đúng một trong hai tập $$A$$ và $$C$$ thì nó phải thuộc đúng một trong hai tập $$A$$ và $$B$$ hoặc đúng một trong hai tập $$B$$ và $$C$$. Khi $$A\sim_\mu B$$ và $$B\sim_\mu C$$, hợp ở vế phải có độ đo không. Điều này chứng minh tính bắc cầu.

Đẳng thức $$A^c\triangle B^c=A\triangle B$$ cho thấy quan hệ được bảo toàn khi lấy phần bù. Nếu $$A_n\sim_\mu B_n$$ với mọi $$n$$ thì

$$
\left(\bigcup_n A_n\right)\triangle\left(\bigcup_n B_n\right)
\subseteq\bigcup_n(A_n\triangle B_n).
$$

Một điểm thuộc hợp thứ nhất mà không thuộc hợp thứ hai phải thuộc một tập $$A_n$$ và không thuộc $$B_n$$ tương ứng. Đổi vai trò của hai họ tập cho trường hợp còn lại. Vế phải có độ đo không nên hai hợp tương đương. Tính bảo toàn qua phép lấy giao suy ra từ định luật De Morgan và kết quả về phần bù.

Hai tập $$A\setminus B$$ và $$B\setminus A$$ có độ đo không theo tính đơn điệu. Tách $$A$$ và $$B$$ thành phần giao chung và phần riêng tương ứng, ta được $$\mu(A)=\mu(A\cap B)=\mu(B)$$. Lập luận vẫn đúng khi độ đo là vô hạn.

</details>

Hai tập có thể có cùng độ đo nhưng không tương đương. Với độ đo đếm trên $$\mathbb N$$, hai tập một phần tử $$\{1\}$$ và $$\{2\}$$ đều có độ đo $$1$$, còn hiệu đối xứng có độ đo $$2$$. Các tập có độ đo không tạo thành lớp tương đương của $$\varnothing$$, còn các tập có phần bù độ đo không (conull set) tạo thành lớp tương đương của $$E$$.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Hai hàm bằng nhau hầu chắc)</p>

Cho $$f,g:E\to S$$ là hai ánh xạ đo được. Giả sử đường chéo $$\Delta_S=\{(y,y):y\in S\}$$ thuộc $$\sigma-\text{algebra}$$ tích trên $$S\times S$$. Ta viết $$f=g$$ hầu chắc nếu

$$
\mu(\{x\in E:f(x)\ne g(x)\})=0.
$$

Tập trong công thức đo được. Thật vậy, theo tiêu chuẩn qua các hàm tọa độ, ánh xạ $$x\mapsto(f(x),g(x))$$ đo được. Ảnh ngược của đường chéo qua ánh xạ này là tập các điểm mà hai hàm bằng nhau, nên phần bù của nó cũng đo được. Giả thiết về đường chéo đúng với hàm nhận giá trị thực, vì đường chéo đóng trong $$\mathbb R^2$$ và $$\sigma-\text{algebra}$$ Borel của mặt phẳng trùng với tích hai $$\sigma-\text{algebra}$$ Borel của đường thẳng thực. Xem [Không gian đo được tích]({{ '/vi/writing/probability/measurable-space/#product-measurable-spaces' | relative_url }}) trong bài Không gian đo được.

</div>

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Các hệ quả của sự bằng nhau hầu chắc)</p>

Bằng nhau hầu chắc là một quan hệ tương đương. Nếu $$f=g$$ hầu chắc thì ảnh ngược của mọi tập đo được qua hai ánh xạ là hai tập tương đương và $$f_*\mu=g_*\mu$$. Quan hệ này được bảo toàn khi hợp thành cả hai ánh xạ với cùng một ánh xạ đo được, miễn là đường chéo trong tập đích mới đo được.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Tính phản xạ và đối xứng suy ra từ tính chất của đẳng thức. Với tính bắc cầu, dùng $$\{f\ne h\}\subseteq\{f\ne g\}\cup\{g\ne h\}$$. Nếu cả hai tập ở vế phải có độ đo không thì hợp của chúng cũng có độ đo không.

Với mỗi tập đo được $$B\subseteq S$$, ta có

$$
f^{-1}(B)\triangle g^{-1}(B)\subseteq\{x:f(x)\ne g(x)\}.
$$

Tại điểm mà hai hàm có cùng giá trị, hai giá trị ấy hoặc cùng thuộc $$B$$, hoặc cùng nằm ngoài tập này. Do đó ta có bao hàm trên. Vậy hai ảnh ngược tương đương và có cùng độ đo, nên hai độ đo ảnh bằng nhau. Tương tự, $$\{h\circ f\ne h\circ g\}\subseteq\{f\ne g\}$$, cho kết quả về hợp thành.

</details>

Quan hệ tương đương của các tập có thể viết qua hàm chỉ báo vì $$\{\mathbf 1_A\ne\mathbf 1_B\}=A\triangle B$$. Với hàm nhận giá trị thực, phép cộng và phép nhân vô hướng được xác định trên các lớp hàm bằng nhau hầu chắc. Nếu $$f=f'$$ và $$g=g'$$ hầu chắc thì hai tổng bằng nhau bên ngoài hợp của hai tập ngoại lệ có độ đo không. Khi nhân với một vô hướng, hai bội bằng nhau ngoài tập ngoại lệ ban đầu. Do đó, các lớp này tạo thành một không gian vectơ thực với $$[f]+[g]=[f+g]$$ và $$c[f]=[cf]$$.

Hai hàm có thể có cùng độ đo ảnh mà không bằng nhau hầu chắc. Với một lần tung đồng xu cân đối, đặt $$X=\mathbf 1_{\{H\}}$$ và $$Y=\mathbf 1_{\{T\}}$$. Mỗi hàm nhận giá trị $$0$$ và $$1$$ với xác suất $$1/2$$, nhưng tại cả hai kết quả, giá trị của hai hàm đều khác nhau.

## Độ đo đầy đủ và phép đầy đủ hóa {#complete-measures-and-completion}

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind" data-kind="definition">Định nghĩa</span> (Không gian đo đầy đủ)</p>

Một không gian đo **đầy đủ** nếu mọi tập con của một tập đo được có độ đo không đều đo được.

$$
N\in\mathcal F,\quad \mu(N)=0,\quad A\subseteq N
\quad\Longrightarrow\quad A\in\mathcal F.
$$

Khi đó, theo tính đơn điệu, $$\mu(A)=0$$.

</div>

Chẳng hạn, lấy $$E=\{a,b,c\}$$ với $$\sigma-\text{algebra}$$ sinh bởi phân hoạch $$\{\{a\},\{b,c\}\}$$. Gán cho ô $$\{a\}$$ khối lượng $$1$$ và cho ô $$\{b,c\}$$ khối lượng $$0$$. Tập con $$\{b\}$$ nằm trong một tập đo được có độ đo không, nhưng không thuộc $$\sigma-\text{algebra}$$ ban đầu vì không phải là hợp của các ô.

<div class="math-statement" markdown="block">

<p class="math-statement-title"><span class="math-statement-kind">Định lý</span> (Đầy đủ hóa không gian đo)</p>

Mỗi không gian đo $$(E,\mathcal F,\mu)$$ có một **phép đầy đủ hóa** (completion) $$(E,\widehat{\mathcal F},\widehat\mu)$$. Ta xác định $$\sigma-\text{algebra}$$ mở rộng và độ đo mở rộng như sau.

$$
\begin{aligned}
\widehat{\mathcal F}
&=\{A\subseteq E\mid
  \exists B,N\in\mathcal F,\ \mu(N)=0,\ A\triangle B\subseteq N\},\\
\widehat\mu(A)&=\mu(B)
\quad\text{khi }B\in\mathcal F\text{ và }A\triangle B\subseteq N
  \text{ với một tập đo được }N\text{ có độ đo không}.
\end{aligned}
$$

Đây là mở rộng đầy đủ nhỏ nhất theo nghĩa mọi mở rộng đầy đủ của $$\mu$$ đều chứa $$\widehat{\mathcal F}$$ và trùng với $$\widehat\mu$$ trên họ tập đó.

</div>

<details class="math-proof" markdown="block">
<summary>Chứng minh</summary>

Mỗi tập đo được ban đầu đại diện cho chính nó, với tập ngoại lệ $$\varnothing$$. Nếu $$A\triangle B\subseteq N$$ thì $$A^c\triangle B^c=A\triangle B\subseteq N$$, nên $$\widehat{\mathcal F}$$ đóng đối với phép lấy phần bù. Nếu $$A_n\triangle B_n\subseteq N_n$$ với mọi $$n$$ thì

$$
\left(\bigcup_n A_n\right)\triangle\left(\bigcup_n B_n\right)
\subseteq\bigcup_n N_n.
$$

Hợp của các tập $$B_n$$ đo được, còn hợp của các tập $$N_n$$ đo được và có độ đo không. Vì vậy, hợp của các tập $$A_n$$ thuộc $$\widehat{\mathcal F}$$.

Nếu $$A$$ có hai đại diện $$B_1,B_2$$ với các tập ngoại lệ tương ứng $$N_1,N_2$$ thì $$B_1\triangle B_2\subseteq N_1\cup N_2$$. Cả hai đại diện thuộc $$\mathcal F$$ và tương đương, nên có cùng độ đo. Do đó, định nghĩa cho một giá trị duy nhất cho $$A$$. Giá trị này trùng với $$\mu$$ trên $$\mathcal F$$, vì với mỗi tập trong họ đó ta có thể chọn $$B=A$$.

Xét các tập $$A_n$$ đôi một rời nhau trong họ đã đầy đủ hóa. Chọn các đại diện đo được ban đầu $$B_n$$ và các tập ngoại lệ có độ đo không $$N_n$$ tương ứng. Đặt $$N=\bigcup_n N_n$$ và $$C_n=B_n\setminus N$$. Mỗi điểm ngoài $$N$$ thuộc $$B_n$$ nếu và chỉ nếu nó thuộc $$A_n$$, nên các tập $$C_n$$ đôi một rời nhau. Mỗi $$C_n$$ chỉ sai khác với $$A_n$$ bên trong $$N$$. Vì vậy, hợp của các tập $$C_n$$ đại diện cho hợp của các tập $$A_n$$, và ta có

$$
\widehat\mu\left(\bigcup_n A_n\right)
=\mu\left(\bigcup_n C_n\right)
=\sum_n\mu(C_n)
=\sum_n\widehat\mu(A_n).
$$

Ngoài ra, $$\widehat\mu(\varnothing)=0$$ vì độ đo mới trùng với $$\mu$$ trên $$\sigma-\text{algebra}$$ ban đầu. Chứng minh áp dụng cho mọi độ đo dương, kể cả độ đo không $$\sigma$$-hữu hạn.

Nếu $$A\in\widehat{\mathcal F}$$ và $$\widehat\mu(A)=0$$, chọn một đại diện $$B$$ và một tập đo được có độ đo không $$N$$ sao cho $$A\triangle B\subseteq N$$. Khi đó $$\mu(B)=0$$ và $$A\subseteq B\cup N$$, trong đó tập ở vế phải đo được trong họ ban đầu và có độ đo không. Mọi tập con của $$A$$ chỉ sai khác với $$\varnothing$$ bên trong $$B\cup N$$, nên thuộc $$\widehat{\mathcal F}$$ và có độ đo không.

Nếu $$A\triangle B\subseteq N$$ thì $$A=(B\setminus N)\cup(A\cap N)$$. Mọi mở rộng đầy đủ đều chứa tập đo được ban đầu $$B\setminus N$$ và tập con $$A\cap N$$ của tập có độ đo không $$N$$. Do đó, mở rộng ấy chứa $$A$$. Hơn nữa, từ $$B\setminus N\subseteq A\subseteq B\cup N$$, tính đơn điệu buộc độ đo của $$A$$ bằng $$\mu(B)$$, vì hai tập ở hai đầu đều có độ đo đó. Vậy mọi mở rộng đầy đủ đều trùng với $$\widehat\mu$$ trên $$\widehat{\mathcal F}$$.

</details>

Trong ví dụ ba điểm, phép đầy đủ hóa thêm hai tập con $$\{b\}$$ và $$\{c\}$$ của ô có độ đo không. $$\sigma-\text{algebra}$$ sau khi đầy đủ hóa là tập lũy thừa. Mọi tập con của $$\{b,c\}$$ có khối lượng 0, còn mỗi tập chứa $$a$$ vẫn có khối lượng $$1$$.

<details class="math-proof" markdown="block">
<summary>Ví dụ: Các biến cố chồng chéo trong một độ đo hữu hạn</summary>

Giả sử $$\mu(E)=12$$, $$\mu(A)=5$$, $$\mu(B)=7$$ và $$\mu(A\cap B)=3$$. Theo quy tắc lấy hiệu, ta có

$$
\mu(A\setminus B)=5-3=2,\qquad
\mu(B\setminus A)=7-3=4.
$$

Hợp là hợp rời nhau của hai hiệu vừa tính và phần giao. Vì vậy

$$
\mu(A\cup B)=2+4+3=9,
\qquad
\mu(A^c\cap B^c)=\mu((A\cup B)^c)=12-9=3.
$$

Nếu cộng trực tiếp $$\mu(A)+\mu(B)$$ thì phần giao sẽ bị tính hai lần.

</details>

<details class="math-proof" markdown="block">
<summary>Ví dụ về phủ tăng và phủ rời nhau của các số nguyên</summary>

Với độ đo đếm trên $$\mathbb Z$$, các tập $$E_n=\{-n,\ldots,n\}$$ tăng đến $$\mathbb Z$$ và có độ đo $$2n+1$$. Đặt $$D_1=E_1$$ và $$D_n=E_n\setminus E_{n-1}=\{-n,n\}$$ với $$n\ge2$$. Các tập này đôi một rời nhau và phủ cùng không gian. Đếm theo các phần rời nhau, ta được

$$
\mu(\mathbb Z)=3+\sum_{n=2}^{\infty}2=\infty,
$$

Theo tính liên tục từ dưới, ta thu được $$\mu(\mathbb Z)=\lim_n(2n+1)=\infty$$.

</details>

## Tài liệu tham khảo {#references}

- Klenke, A. (2020). [*Probability Theory: A Comprehensive Course*](https://link.springer.com/book/10.1007/978-3-030-56402-5) (3rd ed.). Springer.
- Le Gall, J.-F. (2022). [*Measure Theory, Probability, and Stochastic Processes*](https://link.springer.com/book/10.1007/978-3-031-14205-5). Springer.
